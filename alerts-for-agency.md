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
- Key-validation failures return HTTP 401 or 429, and malformed parameters return a validation error ([`GtfsRealtimeActionSupport.java#L107-L111`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L107-L111)). That holds only when the request reaches the server. See Extension 1b for a cache in front of it.

## Success Guarantees

- The feed contains one `FeedEntity` per alert attributed to the agency, each carrying an `alert` and no `trip_update` or `vehicle`.
- Each entity's `id` is the alert's combined situation ID (`{agencyId}_{alertId}`, e.g. `1_96180`), the same value that appears in `situationIds` and `references.situations[].id` in the JSON API ([[Situation-References]]).
- Header, description and URL translations, active periods and informed entities are carried through from the ingested alert.

## Trigger

The client issues `GET /api/gtfs_realtime/alerts-for-agency/{id}.pb?key=…`. iOS does this, concurrently for every agency returned by `agencies-with-coverage`, when:

- the app becomes active (`OBAKit/Orchestration/Application.swift`, `alertsStore.checkForUpdates()`);
- the selected region changes (`AgencyAlertsStore.regionsService(_:updatedRegion:)`);
- the user reloads the alerts screen (`AgencyAlertsViewModel.reloadServerData()`).

## Main Success Scenario

1. The client supplies the agency ID as the `{id}` path segment. It is a plain agency ID such as `1` or `40`, not a combined ID.
2. The server determines the reference time: `time` if supplied, otherwise the server clock ([`GtfsRealtimeActionSupport.java#L113-L115`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L113-L115)).
3. The server builds a `FeedHeader` with `gtfs_realtime_version = "2.0"` and `timestamp` = reference time in seconds ([`#L117-L120`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L117-L120)). `incrementality` is left unset, which means `FULL_DATASET`.
4. The server collects every alert whose *service-alert agency* is `{id}` ([`AlertsForAgencyAction.java#L37`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L37)). In Java, that is the agency the alert ID was prefixed with at ingestion: the first agency configured on the GTFS-RT source, regardless of the alert's informed entities ([[Situation-References]] § Situation ID formation). No active-period or publication-window filtering is applied. Expired alerts remain until the upstream feed drops them, and the client is expected to apply `active_period` itself, as GTFS-RT consumers normally do.
5. For each alert, the server emits a `FeedEntity` ([`ServiceAlertBuilderHelper.java#L43-L95`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L43-L95)):
   - `id` — the alert's combined ID.
   - `alert.header_text`, `alert.description_text`, `alert.url` — every translation, with its language. Java always sets all three fields, so a field the source alert lacks is present as an empty `TranslatedString` rather than absent ([`#L54-L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L54-L59)).
   - `alert.active_period[]` — one `TimeRange` per active window, in seconds. `start` and `end` are omitted when zero.
   - `alert.informed_entity[]` — one `EntitySelector` per affected-entity clause. `agency_id` is copied as is. `route_id`, `trip.trip_id` and `stop_id` have their agency prefix removed: everything up to the first `_` is stripped, unconditionally, because `REMOVE_AGENCY_ID` is hard-coded to `true` ([`#L38`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L38), [`#L294-L302`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-alerts-persistence/src/main/java/org/onebusaway/alerts/impl/ServiceAlertBuilderHelper.java#L294-L302)). A `stop_id` belonging to an agency other than `{id}` is dropped from its selector.
6. The server returns HTTP 200 with the serialized `FeedMessage`.

## Extensions

**1a. `.pbtext` instead of `.pb`:**
- Java returns the same `FeedMessage` in protobuf text format with `Content-Type: text/plain`. The format is useful for debugging; no client depends on it.

**1b. A caching proxy sits in front of the server:**
- Puget Sound production serves this endpoint from CloudFront for about 15 s per agency (`X-Cache: Hit from cloudfront`, `Age` up to about 14 s, observed 2026-10-14). The edge cache key ignores `key`, `app_uid` and `app_ver`. As a result, a request with an invalid API key receives a cached `200` feed, while `current-time.json` with the same key returns `401`. This is deployment configuration, not server behaviour, but it means the key-validation guarantee does not hold at that edge.

**2a. `time` is supplied:**
- `time` changes only `header.timestamp`. It does **not** select alerts as of that time. See Suspected Defects.

**4a. `routeFilterId` is supplied:**
- Only alerts with at least one informed entity matching the filter are returned ([`AlertsForAgencyAction.java#L38-L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/AlertsForAgencyAction.java#L38-L59)). The filter is compared with the alert's route ID after its agency prefix is stripped, or with the raw route ID when that ID cannot be parsed as a combined ID. A combined filter value such as `1_100` therefore never matches; callers must pass the bare route ID. No first-party client uses this parameter.

**4b. Unknown agency, or an agency with no alerts feed:**
- The header-only feed is returned with HTTP 200. On 2026-10-14, 8 of Puget Sound's 12 agencies returned exactly this.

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

None of the decisions below is implemented yet. Maglev has no `/api/gtfs_realtime/` routes today (`internal/restapi/routes.go`). They define the intended contract.

**The endpoint is served for compatibility with existing iOS releases and is not extended.**

Maglev serves `alerts-for-agency/{id}.pb` so shipped iOS builds keep working, with the same request shape and the same `FeedMessage` content as Java except where noted below.

**Each alert is attributed to exactly one agency, once, at ingestion.**

Java files every alert under the first agency configured on its GTFS-RT source (step 4). Maglev attributes each alert when its feed is ingested, in this order:

1. the first non-empty `agency_id` among the alert's informed entities;
2. otherwise, the first entry in the feed's configured `agency-ids`;
3. otherwise, the alert is unattributed and does not appear in any per-agency feed.

The attribution is stored alongside the alert in the merged realtime snapshot, in a new per-agency index. The existing `alertIndex.byAgency` holds only alerts with an agency-only selector, so King County Metro's route-specific alerts are not in it, and it cannot serve this endpoint. Query-time attribution is ruled out for the reasons recorded under [[vehicles-for-agency]] § Implementation Decisions: the snapshot does not record which feed an alert came from, and `agencyIDForAlert` falls back to the *caller's* agency, which would list an alert with no `agency_id` under every agency queried. Rule 1 matches the agency [[Situation-References]] uses to form the situation ID whenever the alert names one.

*Client impact:* iOS's `AgencyAlert.init(feedEntity:agency:)` throws unless the alert's first `agency_id` equals the agency it requested. Under Java, an alert filed under the feed's first agency but naming a different agency is therefore dropped by iOS. Under rule 1, it is listed under the agency it names and iOS keeps it.

**Alerts with the same combined ID are deduplicated.**

If two configured feeds publish an alert with the same combined situation ID, the copy from the feed listed first in configuration is kept. This keeps entity IDs unique within the feed.

**`header.timestamp` is the time the agency's alert set last changed.**

This deviates from Java (step 3). The realtime snapshot is rebuilt after every feed refresh, including trip-update-only and vehicle-only refreshes, so neither the request time nor the rebuild time is stable. Instead, at each rebuild Maglev serializes each agency's entities in ascending `id` order. If the bytes differ from the previous snapshot's, it records the rebuild time as that agency's change time, and otherwise keeps the old one. The serialized bytes and their ETag are kept in the snapshot, so a request only copies bytes. `time`, if supplied, is validated and otherwise ignored; no client uses it, and Java's behaviour for it is a defect.

**Absent text fields are omitted, not emitted empty.**

Java emits empty `description_text` and `url` when the source alert has none (step 5). Maglev omits them. iOS checks `hasURL` and `hasDescriptionText`, so this deviation is visible: under Java those checks pass and iOS gets empty strings; under Maglev they fail. Check iOS's handling of both cases before shipping.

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

## Open Questions

1. **Selectors without an agency.** Java strips agency prefixes from route, trip and stop IDs, so a selector without `agency_id` is ambiguous outside the per-agency URL. Should Maglev add the alert's attributed agency to such selectors? Doing so changes iOS output: `AgencyAlert.isAgencyWideAlert` keeps only alerts with some `agency_id` selector, so route-only alerts that iOS drops today would start appearing. Separately, iOS treats an empty `agency_id` as a region-wide bulletin, so a source feed that sends `agency_id: ""` must not be passed through unchanged.
2. **Edge key enforcement.** Should deployments that put a CDN in front of Maglev include `key` in the cache key for this endpoint (Extension 1b)? The alerts are public data, but operators may expect invalid keys to be rejected.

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
| `timestamp` | Java: request reference time, in seconds. Maglev: time the agency's alert set last changed, in seconds (see Implementation Decisions). |

### FeedMessage.entity[]

| Field | Value |
|---|---|
| `id` | Combined situation ID, `{agencyId}_{alertId}` ([[Situation-References]]). Unique within the feed in Maglev; Java can repeat it under `routeFilterId`. |
| `alert` | Always present. `trip_update` and `vehicle` are never set. |

### FeedMessage.entity[].alert

| Field | Value |
|---|---|
| `header_text` | `TranslatedString`, one translation per language the source alert supplied. |
| `description_text` | `TranslatedString`, as above. Java: empty when the source has none. Maglev: absent. |
| `url` | `TranslatedString`, as above. Java: empty when the source has none. Maglev: absent. |
| `active_period[]` | `start`/`end` in POSIX seconds. Either bound is omitted when unbounded. |
| `informed_entity[]` | See below. |

Fields the endpoint does not populate: `cause`, `effect`, `severity_level`, `tts_header_text`, `tts_description_text`, `image`, `image_alternative_text`, `cause_detail`, `effect_detail`. Java's `ServiceAlertBuilderHelper` does not copy them. Maglev matches Java and omits them.

### FeedMessage.entity[].alert.informed_entity[]

| Field | Value |
|---|---|
| `agency_id` | As ingested. |
| `route_id` | Raw route ID, agency prefix removed. |
| `trip.trip_id` | Raw trip ID, agency prefix removed. |
| `stop_id` | Raw stop ID, agency prefix removed. Java omits stops belonging to other agencies, which can leave a selector empty (see Suspected Defects). |

### HTTP headers

Java sends an unquoted `ETag` and a malformed `Last-Modified`, and nothing else listed here. Maglev sends the headers in the Implementation Decisions table.
