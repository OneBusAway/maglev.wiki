# Use Case: Get Service Alerts for Agency (GTFS-RT)

## Goal in Context

A rider's client application retrieves every service alert currently held for one agency, encoded as a GTFS Realtime `FeedMessage`, so it can show agency-wide bulletins (detours, system disruptions, holiday service) outside the context of any particular stop or trip.

## Scope

GTFS Realtime protobuf API — `GET /api/gtfs_realtime/alerts-for-agency/{id}.pb`

This endpoint is in scope for Maglev 1.0 ([[Maglev-1.0-Endpoint-Scope]]). It is not part of the OBA REST JSON API and is not described in the OpenAPI spec. Its siblings are [[vehicle-positions-for-agency]] and [[trip-updates-for-agency]].

## Level

User goal

## Primary Actor

Rider (via a client application). Today the only first-party caller is OneBusAway for iOS (`OBAKitCore/Network/RESTAPIService/RESTAPIService+GetAgencyAlerts.swift`). OneBusAway for Android and Wayfinder do not call it.

## Stakeholders and Interests

- **Rider** — wants to learn about disruptions that affect their whole agency without first opening a stop or trip that the alert happens to touch.
- **Client application** — wants a compact, standards-based payload it can parse with stock GTFS-RT bindings, and wants to avoid re-downloading alerts that have not changed.
- **Server operator** — wants alert polling to be cheap and cacheable. iOS calls this endpoint once per agency, in parallel, every time the app comes to the foreground. [ADR-0003: Regional Service Alerts Feed](/OneBusAway/maglev/wiki/ADR%E2%80%900003:-Regional-Service-Alerts-Feed) covers what that costs and what to do about it.
- **Third-party GTFS-RT consumers** — want a feed they can point standard tooling at.

## Preconditions

- The client supplies a valid API key.
- At least one configured GTFS-RT feed supplies a `service-alerts-url` for the agency. Otherwise the feed is valid but empty.

## Minimal Guarantees

- A request with a valid key and well-formed parameters returns HTTP 200 with a parseable `FeedMessage` whose header declares GTFS-RT version `2.0`.
- An unknown agency ID is not an error: the response is a header-only feed with no entities (13 bytes on the Java server).
- Maglev's exact path, ID and `time` validation is specified under [Implementation Decisions](#implementation-decisions).
- Key-validation failures return HTTP 401 or 429, and malformed parameters return a validation error ([`GtfsRealtimeActionSupport.java#L107-L111`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L107-L111)). That holds only when the request reaches the server. See Extension 1b for a cache in front of it.

## Success Guarantees

- The feed contains one `FeedEntity` per alert attributed to the agency, each carrying an `alert` and no `trip_update` or `vehicle`.
- Each entity's `id` is the alert's combined situation ID (`{agencyId}_{alertId}`, e.g. `1_96180`), also used by the JSON API ([[Situation-References]]). Maglev's fallback prefix can differ from the JSON API when the alert has no `agency_id`; see [Implementation Decisions](#implementation-decisions).
- Header, description and URL translations, active periods and informed entities are carried through from the ingested alert.

## Trigger

The client issues `GET /api/gtfs_realtime/alerts-for-agency/{id}.pb?key=…`. iOS does this, concurrently for every agency returned by `agencies-with-coverage`, when:

- the app becomes active (`OBAKit/Orchestration/Application.swift`, `alertsStore.checkForUpdates()`);
- the selected region changes (`AgencyAlertsStore.regionsService(_:updatedRegion:)`);
- the user reloads the alerts screen (`AgencyAlertsViewModel.reloadServerData()`).

## Main Success Scenario

1. The client supplies the agency ID as the `{id}` path segment. It is a plain agency ID such as `1` or `40`, not a combined ID.
2. The server determines the reference time: `time` if supplied, otherwise the server clock ([`GtfsRealtimeActionSupport.java#L113-L115`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L113-L115)).
3. The server builds a `FeedHeader` with `gtfs_realtime_version = "2.0"` and `timestamp` = reference time in seconds ([`#L117-L120`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L117-L120)). `incrementality` is left unset, which means `FULL_DATASET`. Maglev uses alert-change time instead; see [Implementation Decisions](#implementation-decisions).
4. The server collects every alert whose *service-alert agency* is `{id}` ([`AlertsForAgencyAction.java#L37`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L37)). In Java, that is the agency the alert ID was prefixed with at ingestion: the first agency configured on the GTFS-RT source, regardless of the alert's informed entities ([[Situation-References]] § Situation ID formation). Maglev uses different agency attribution rules; see [Implementation Decisions](#implementation-decisions). No active-period or publication-window filtering is applied. Expired alerts remain until the upstream feed drops them, and the client is expected to apply `active_period` itself, as GTFS-RT consumers normally do.
5. For each alert, the server emits a `FeedEntity` ([`ServiceAlertBuilderHelper.java#L43-L95`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L43-L95)):
   - `id` — the alert's combined ID.
   - `alert.header_text`, `alert.description_text`, `alert.url` — every translation, with its language. Java always sets all three fields, so a field the source alert lacks is present as an empty `TranslatedString` rather than absent ([`#L54-L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L54-L59)). Maglev omits fields with no translations; see [Implementation Decisions](#implementation-decisions).
   - `alert.active_period[]` — one `TimeRange` per active window, in seconds. `start` and `end` are omitted when zero. A window with neither bound is retained as an empty `TimeRange`: it means always active, and an alert is active during the union of its windows. Maglev preserves this behavior, including the source order of periods.
   - `alert.informed_entity[]` — one `EntitySelector` per affected-entity clause. `agency_id` is copied as is. `route_id`, `trip.trip_id` and `stop_id` have their agency prefix removed: everything up to the first `_` is stripped, unconditionally, because `REMOVE_AGENCY_ID` is hard-coded to `true` ([`#L38`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L38), [`#L294-L302`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L294-L302)). A `stop_id` belonging to an agency other than `{id}` is dropped from its selector. Maglev intentionally retains it and normalizes selectors differently; see [Implementation Decisions](#implementation-decisions).
6. The server returns HTTP 200 with the serialized `FeedMessage`.

## Extensions

**1a. `.pbtext` instead of `.pb`:**
- Java returns the same `FeedMessage` in protobuf text format with `Content-Type: text/plain`. The format is useful for debugging; no client depends on it.

**1b. A caching proxy sits in front of the server:**
- Puget Sound production serves this endpoint from CloudFront for about 15 s per agency (`X-Cache: Hit from cloudfront`, `Age` up to about 14 s, observed 2026-10-14). The edge cache key ignores `key`, `app_uid` and `app_ver`. As a result, a request with an invalid API key receives a cached `200` feed, while `current-time.json` with the same key returns `401`. This is deployment configuration, not server behaviour, but it means the key-validation guarantee does not hold at that edge.

**2a. `time` is supplied:**
- In Java, `time` changes only `header.timestamp`. It does **not** select alerts as of that time. See Suspected Defects. Maglev validates and otherwise ignores it; see [Implementation Decisions](#implementation-decisions).

**4a. `routeFilterId` is supplied:**
- Only alerts with at least one informed entity matching the filter are returned ([`AlertsForAgencyAction.java#L38-L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L38-L59)). The filter is compared with the alert's route ID after its agency prefix is stripped, or with the raw route ID when that ID cannot be parsed as a combined ID. A combined filter value such as `1_100` therefore never matches; callers must pass the bare route ID. No first-party client uses this parameter.

**4b. Unknown agency, or an agency with no alerts feed:**
- The header-only feed is returned with HTTP 200. On 2026-10-14, 8 of Puget Sound's 12 agencies returned exactly this. Maglev's empty-feed timestamp rules differ from Java's request-time header; see [Implementation Decisions](#implementation-decisions).

## Suspected Defects

### Defects that affect the use case

**`Last-Modified` is tens of thousands of years in the future.**
[`AlertsForAgencyAction.java#L63`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L63), [`GtfsRealtimeActionSupport.java#L138-L146`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L138-L146)

`setLastModifiedHeader` expects seconds and multiplies by 1000, but the action passes milliseconds. Puget Sound production returned `Last-Modified: Mon, 08 Jul 58757 01:39:18 GMT` on 2026-10-14. Heuristic freshness is computed from `Date − Last-Modified`, which is negative here, so a standards-following cache gets no freshness from the header and treats the response as stale. Even with the units fixed, the value would be the request time rather than the time the alerts last changed, so it carries no information. The formatter it uses is a shared static `SimpleDateFormat`, which is not thread-safe.

**The origin's ETag changes on every request, so conditional requests to the origin almost never hit.**
The feed header carries the request time (step 3), so the serialized body changes every second even when no alert has changed, and the ETag changes with it. `If-None-Match` returns `304` only within the same second. The ETag is also sent unquoted (`ETag: 1649995531`), which RFC 9110 does not allow. An edge cache (Extension 1b) hides this for as long as it holds a copy.

**`time` is accepted but does not filter.**
A caller supplying `time` reasonably expects the alerts active at that time. Instead it gets every currently held alert with a back-dated header timestamp.

### Implementation defects only

**An informed-entity selector can be emitted empty.**
[`ServiceAlertBuilderHelper.java#L75-L92`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L75-L92)

The `EntitySelector` is added before its fields are set. When the only field is a `stop_id` from another agency (step 5), the selector is left with no fields set. The GTFS-RT spec requires at least one field per selector.

**`routeFilterId` can return the same alert more than once.**
[`AlertsForAgencyAction.java#L40-L55`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L40-L55)

The loop adds the alert once per matching selector and never breaks, so an alert that names the route twice (for example, route plus route-and-stop) appears twice in the feed under the same entity ID. GTFS-RT requires entity IDs to be unique within a feed.

**No `Content-Type`, no `Cache-Control`, no compression.**
Live Puget Sound responses carry none of these headers, even with `Accept-Encoding: gzip`. The `pb` handler declares `application/x-google-protobuf`, but the header did not appear on the wire. King County Metro's feed is sent as 41,139 bytes; gzipped, it would be about 9,500.

**`removeAgencyIds` has no effect on this endpoint.**
`GtfsRealtimeActionSupport` accepts `removeAgencyIds`, but alert IDs are normalized by `ServiceAlertBuilderHelper`, which ignores it (step 5).

## Implementation Decisions

These decisions define Maglev's intended contract, not a statement of released implementation coverage. [PR #1711](https://github.com/OneBusAway/maglev/pull/1711) implements the alerts export; its reviews on 2026-10-22 and 2026-10-25 approve the selector, timestamp, validation and ID choices below. Java remains the baseline in the scenarios above; Maglev-specific differences are recorded here.

**The endpoint is served for compatibility with existing iOS releases and is not extended.**

Maglev serves `alerts-for-agency/{id}.pb` so shipped iOS builds keep working, with the same request shape and the same `FeedMessage` content as Java except where noted below.

**Each alert is attributed to exactly one agency when the export snapshot is built.**

Java files every alert under the first agency configured on its GTFS-RT source (step 4). Maglev attributes each ingested alert while building its per-agency export feeds, in this order:

1. the first non-empty `agency_id` among the alert's informed entities;
2. otherwise, the first entry in the feed's configured `agency-ids`;
3. otherwise, the alert is unattributed and does not appear in any per-agency feed.

The resulting per-agency feeds are stored in the merged realtime snapshot. The existing `alertIndex.byAgency` holds only alerts with an agency-only selector, so King County Metro's route-specific alerts are not in it, and it cannot serve this endpoint. Query-time attribution is ruled out for the reasons recorded under [[vehicles-for-agency]] § Implementation Decisions: the snapshot does not record which feed an alert came from, and `agencyIDForAlert` falls back to the *caller's* agency, which would list an alert with no `agency_id` under every agency queried. Rule 1 matches the agency [[Situation-References]] uses to form the situation ID whenever the alert names one.

`entity.id` uses the attributed agency with the same situation-ID helper as the JSON API (an ID already prefixed with that agency is not prefixed again). When no selector names an agency, the export therefore uses the feed's first configured agency, whereas the JSON API falls back to the caller's agency. This is an accepted limitation, not a guarantee of cross-endpoint ID equality for agency-less alerts. It keeps export IDs independent of who requests them. iOS drops alerts without an agency selector anyway; if cross-endpoint identity is revisited, both paths should share a stored attribution rather than introducing caller-dependent export IDs.

*Client impact:* iOS's `AgencyAlert.init(feedEntity:agency:)` throws unless the alert's first `agency_id` equals the agency it requested. Under Java, an alert filed under the feed's first agency but naming a different agency is therefore dropped by iOS. Under rule 1, it is listed under the agency it names and iOS keeps it.

**Alerts with the same combined ID are deduplicated.**

If two configured feeds publish an alert with the same combined situation ID, the copy from the feed listed first in configuration is kept. This keeps entity IDs unique within the feed.

**`header.timestamp` is the time the agency's alert set last changed.**

This deviates from Java (step 3). The realtime snapshot is rebuilt after every feed refresh, including trip-update-only and vehicle-only refreshes, so neither the request time nor the rebuild time is stable. Instead, at each rebuild Maglev serializes each agency's entities in ascending `id` order. If the bytes differ from the previous snapshot's, it records the rebuild time as that agency's change time, and otherwise keeps the old one. The serialized bytes and change time are kept in the snapshot. The HTTP helper hashes those bytes per request to derive the ETag; it is not stored in the snapshot. `time`, if supplied, is validated and otherwise ignored; no client uses it, and Java's behaviour for it is a defect.

An agency that has never had alerts is dated at the first realtime snapshot, so its header-only feed remains stable across rebuilds. If an agency loses its last alert, its empty feed is dated at that change and retained. When no realtime snapshot exists (for example, no realtime feeds are configured), the header instead uses request time; in that case bytes and ETags can change between seconds. This accepted fallback does not provide the normal stable-empty-feed guarantee. Java uses request reference time in all these cases (step 3). A stable startup or epoch fallback could replace the no-snapshot exception if reconsidered.

**Absent text fields are omitted, not emitted empty.**

Java emits empty `description_text` and `url` when the source alert has none (step 5). Maglev omits text fields with no translations, avoiding empty protobuf messages. This is a wire-format difference, but not a displayed-text difference in iOS: `AgencyAlert.url(language:)` and `body(language:)` return `nil` both when the field is absent and when its translation list is empty. The presence checks alone do not produce an empty string. See [`AgencyAlert.swift`](https://github.com/OneBusAway/onebusaway-ios/blob/0aa9ff273c240180ba7bad630b25fafbd10bb831/OBAKitCore/Models/REST/AgencyAlert.swift#L168-L214). The iOS compatibility question is resolved; consumers that inspect protobuf presence can still distinguish the two encodings. Emitting Java's empty fields remains the fallback if such a consumer requires it.

**Selectors preserve useful IDs without introducing agency selectors.**

Java builds one selector per affected-entity clause, copies a non-null `agency_id`, and can leave an empty selector after dropping a foreign-agency stop (step 5 and Suspected Defects). Maglev instead:

- Omits empty IDs, including `agency_id: ""`, and drops a selector if none of `agency_id`, `route_id`, `trip.trip_id` or `stop_id` remains. An empty agency ID is not passed through as an iOS region-wide bulletin.
- Retains a non-empty raw `stop_id` even where Java would discard it as another agency's. This preserves upstream targeting rather than silently losing a stop constraint. Without an agency qualifier, raw stop IDs can be ambiguous to consumers merging agencies; this choice does not solve that namespace problem.
- Keeps selector order except for the trailing run after the last selector with an `agency_id`. That run is sorted by route ID, trip ID, then stop ID. go-gtfs can append route-only selectors in map order; sorting prevents unchanged alerts from churning bytes and ETags. Java's collection order is not a stable wire-order contract.
- Does not synthesize an `agency_id` for an agency-less selector. Trip selectors contain only `trip.trip_id`, as Java does.
- Keeps `direction_id` on a selector that has a `route_id`, including direction 0. Java drops it, which widens a one-direction alert to the whole route.

The partial sort never moves the first agency selector that iOS uses to accept an alert. Dropping empty selectors satisfies GTFS-RT's requirement that a selector have at least one field. These are accepted export normalization choices, not a request to reproduce Java's empty-selector defect. If selector normalization is moved into go-gtfs later, preserve this ordering and agency-presence contract.

**Paths and parameters are validated explicitly.**

Java requires `id` and delegates `time` parsing to its date converter ([`GtfsRealtimeActionSupport.java#L83-L101`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L83-L101)). Maglev uses the shared GTFS-RT export validation contract:

- Only a path ending in `.pb` is served; `.pbtext`, `.json` and an omitted suffix return HTTP 404.
- The agency ID before `.pb` must be non-empty, at most 100 characters, and contain only ASCII letters, digits, `_`, `-`, `.`, `:`, or spaces. Invalid IDs return HTTP 400; a well-formed but unknown agency still gets an empty HTTP 200 feed.
- Absent or empty `time` is accepted. Otherwise it must parse as a non-negative signed-64-bit epoch-millisecond integer or a valid `yyyy-MM-dd_HH-mm-ss` date/time. Invalid values return HTTP 400. Valid values do not alter the header or select historical alerts.

This deliberately uses Maglev's ID validator and explicit time formats rather than promising Java's full conversion behavior. No known first-party caller depends on broader inputs; widening validation can be considered if a real feed ID or client requires it.

**Caching headers.**

| Header | Value |
|---|---|
| `Content-Type` | `application/x-protobuf` |
| `Cache-Control` | `public, max-age=30` (`models.CacheDurationShort`) |
| `ETag` | Weak and quoted (`W/"…"`), derived from the serialized feed. It is weak because the compression middleware does not vary the ETag between gzip and identity encodings. `If-None-Match` returns `304`. |
| `Last-Modified` | Omitted. The ETag supersedes it, and Java's value is wrong. |
| `Content-Encoding` | `gzip` via the standard compression middleware when the client accepts it. `gzhttp`'s default filter compresses `application/x-protobuf`. |

iOS fetches through `URLSession.shared` with the default cache policy, so these headers alone let shipped iOS builds answer repeat requests within 30 s from their local cache, and revalidate with `If-None-Match` after that, with no app change.

**Not implemented: `.pbtext`, `routeFilterId` and `removeAgencyIds`.**

None has a known caller. Maglev does not validate unknown query parameters, so a request that supplies `routeFilterId` receives the unfiltered feed.

## Known Maglev Limitations

These are tracked implementation defects, not deliberate deviations to preserve:

- [#1725](https://github.com/OneBusAway/maglev/issues/1725): agency-filtered feeds can drop stop-only alerts at ingestion, before this export sees them. Java can attribute them to the feed's first agency. The attribution rules above apply to alerts that survive ingestion.
- [#1664](https://github.com/OneBusAway/maglev/issues/1664): deleted alerts are not consistently removed at ingestion. The export inherits this shared alert-path limitation; it is not an accepted exception to deletion semantics.

## Open Questions

1. **Edge key enforcement.** Should deployments that put a CDN in front of Maglev include `key` in the cache key for this endpoint (Extension 1b)? The alerts are public data, but operators may expect invalid keys to be rejected.

---

## Request Parameters

```json
{
  "type": "object",
  "required": ["id", "key"],
  "properties": {
    "id": {
      "type": "string",
      "description": "Agency ID — supplied as the {id} path segment. Plain agency ID; not in combined agencyId_entityId form."
    },
    "key": {
      "type": "string",
      "description": "API authentication key."
    },
    "time": {
      "type": "string",
      "description": "Legacy only. Unix milliseconds or yyyy-MM-dd_HH-mm-ss. Changes header.timestamp; does not filter alerts. Validated and otherwise ignored by Maglev."
    },
    "routeFilterId": {
      "type": "string",
      "description": "Legacy only. Restricts the feed to alerts affecting this bare route ID. Not implemented by Maglev."
    }
  }
}
```

**`id`** — The plain agency ID (e.g., `1` or `40`), as returned in `agencies-with-coverage`. Supplied as the path segment before the `.pb` extension.

**`key`** — API authentication key. Required for all requests.

**`time`** — See Main Success Scenario step 2, Extension 2a and Implementation Decisions.

**`routeFilterId`** — See Extension 4a and Implementation Decisions.

---

## Response Structure

The body is a binary-serialized [GTFS Realtime](https://gtfs.org/documentation/realtime/reference/) `FeedMessage`. Only the fields this endpoint populates are listed.

### FeedMessage.header

| Field | Value |
|---|---|
| `gtfs_realtime_version` | `"2.0"` |
| `incrementality` | Unset (`FULL_DATASET`) |
| `timestamp` | Java: request reference time, in seconds. Maglev: time the agency's alert set last changed, in seconds, with special rules for empty feeds and no realtime snapshot (see Implementation Decisions). |

### FeedMessage.entity[]

| Field | Value |
|---|---|
| `id` | Combined situation ID, `{agencyId}_{alertId}` ([[Situation-References]]). Unique within the feed in Maglev; Java can repeat it under `routeFilterId`. For Maglev's agency-less fallback prefix, see Implementation Decisions. |
| `alert` | Always present. `trip_update` and `vehicle` are never set. |

### FeedMessage.entity[].alert

| Field | Value |
|---|---|
| `header_text` | `TranslatedString`, one translation per language the source alert supplied. |
| `description_text` | `TranslatedString`, as above. Java: empty when the source has none. Maglev: absent. |
| `url` | `TranslatedString`, as above. Java: empty when the source has none. Maglev: absent. |
| `active_period[]` | `start`/`end` in POSIX seconds. Either bound is omitted when unbounded; a range with neither bound is retained, meaning always active. |
| `informed_entity[]` | See below. |

Fields the endpoint does not populate: `cause`, `effect`, `severity_level`, `tts_header_text`, `tts_description_text`, `image`, `image_alternative_text`, `cause_detail`, `effect_detail`. Java's `ServiceAlertBuilderHelper` does not copy them. Maglev matches Java and omits them.

### FeedMessage.entity[].alert.informed_entity[]

| Field | Value |
|---|---|
| `agency_id` | Java: as ingested. Maglev omits empty IDs and does not synthesize missing ones; see Implementation Decisions. |
| `route_id` | Raw route ID, agency prefix removed. |
| `direction_id` | Java: omitted. Maglev: copied when the selector has a `route_id`. |
| `trip.trip_id` | Raw trip ID, agency prefix removed. |
| `stop_id` | Raw stop ID, agency prefix removed. Java omits stops belonging to other agencies, which can leave a selector empty (see Suspected Defects). Maglev retains non-empty foreign stop IDs and drops empty selectors; see Implementation Decisions. |

For Maglev's stable trailing-selector ordering, see [Implementation Decisions](#implementation-decisions).

### HTTP headers

Java sends an unquoted `ETag` and a malformed `Last-Modified`, and nothing else listed here. Maglev sends the headers in the Implementation Decisions table.
