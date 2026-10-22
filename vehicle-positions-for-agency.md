# Use Case: Get Vehicle Positions for Agency (GTFS-RT)

## Goal in Context

A consumer retrieves the current position of every vehicle the server is tracking for one agency, encoded as a GTFS Realtime `FeedMessage`, so it can place vehicles on a map or feed them into its own realtime pipeline with stock GTFS-RT tooling.

## Scope

GTFS Realtime protobuf API — `GET /api/gtfs_realtime/vehicle-positions-for-agency/{id}.pb`

This endpoint is in scope for Maglev 1.0 ([[Maglev-1.0-Endpoint-Scope]]). It is not part of the OBA REST JSON API and is not described in the OpenAPI spec. It is a sibling of [[alerts-for-agency]] and [[trip-updates-for-agency]], and shares their request handling.

## Level

User goal

## Primary Actor

Third-party GTFS-RT consumers. OBA servers are published as the realtime source for agencies that have no feed of their own. For example, Transitland's [`f-piercetransit~rt`](https://www.transit.land/feeds/f-piercetransit~rt) points at `api.pugetsound.onebusaway.org/api/gtfs_realtime/vehicle-positions-for-agency/3.pb`, `trip-updates-for-agency/3.pb` and `alerts-for-agency/3.pb`, with the key requested through Sound Transit's open-data program.

No shipping first-party client calls this endpoint. OneBusAway for iOS contains a proof-of-concept vehicle map (`OBAKit/Vehicles/VehiclesViewModel.swift`) that fetches it for every agency in `agencies-with-coverage` every 30 s. As of iOS `02f90413` (2026-10-15), nothing constructs `VehiclesViewController`, so riders can't reach it. Android and Wayfinder don't call it.

## Stakeholders and Interests

- **Third-party consumer** — wants a valid, complete feed with stable entity IDs. Wants every field the agency supplied, not a reduced copy.
- **Rider** (indirectly, through those consumers) — wants to see where their bus is and which way it is heading.
- **Server operator** — wants the feed to be cheap to serve and cacheable, because consumers poll it continuously.
- **Agency** — wants its realtime data republished faithfully. Where the OBA server is the agency's public realtime source, it wants that copy to be correct.

## Preconditions

- The client supplies a valid API key.
- At least one configured GTFS-RT feed supplies a `vehicle-positions-url` covering the agency. Otherwise the feed is valid but empty.

## Minimal Guarantees

- A request with a valid key and well-formed parameters returns HTTP 200 with a parseable `FeedMessage` whose header declares GTFS-RT version `2.0`.
- An unknown agency ID is not an error: the response is a header-only feed with no entities.
- Key-validation failures return HTTP 401 or 429, and malformed parameters return a validation error ([`GtfsRealtimeActionSupport.java#L107-L111`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L107-L111)). That holds only when the request reaches the server. See Extension 1b.

## Success Guarantees

- The feed contains one `FeedEntity` per vehicle attributed to the agency that has a known position and has reported within the last 10 minutes. Each entity carries a `vehicle` and no `trip_update` or `alert`.
- A vehicle assigned to a trip carries that trip's `trip_id` and `route_id`. A vehicle with no trip assignment is still included, without `trip`.

## Trigger

The consumer issues `GET /api/gtfs_realtime/vehicle-positions-for-agency/{id}.pb?key=…`, typically on a fixed polling interval.

## Main Success Scenario

1. The client supplies the agency ID as the `{id}` path segment. It is a plain agency ID such as `3` or `40`, not a combined ID.
2. The server determines the reference time: `time` if supplied, otherwise the server clock ([`GtfsRealtimeActionSupport.java#L113-L115`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L113-L115)).
3. The server builds a `FeedHeader` with `gtfs_realtime_version = "2.0"` and `timestamp` = reference time in seconds ([`#L117-L120`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L117-L120)). `incrementality` is left unset, which means `FULL_DATASET`.
4. The server collects every vehicle whose vehicle ID is prefixed with `{id}` ([`VehiclePositionsForAgencyAction.java#L45-L46`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L45-L46), [`VehicleStatusBeanServiceImpl.java#L108-L127`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/VehicleStatusBeanServiceImpl.java#L108-L127)). In Java, that prefix is the first agency configured on the GTFS-RT source the vehicle came from, whatever route it is serving ([[vehicles-for-agency]] § Implementation Decisions).
5. The server drops vehicles with no location, and vehicles whose last update is 600 s or more before the reference time ([`VehiclePositionsForAgencyAction.java#L48-L53`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L48-L53)). The code comment says 60 minutes; the code uses 10.
6. For each remaining vehicle, the server emits a `FeedEntity` ([`#L55-L94`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L55-L94)):
   - `id` — the entity's 1-based position in the feed: `"1"`, `"2"`, … ([`#L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L59)).
   - `vehicle.trip.trip_id`, `vehicle.trip.route_id` — the active trip and its route, as OBA's block assignment has resolved them, only when the vehicle has a trip status. No other `TripDescriptor` field is set.
   - `vehicle.vehicle.id` — the vehicle ID.
   - `vehicle.position.latitude`, `vehicle.position.longitude` — the last reported location.
   - `vehicle.timestamp` — the vehicle's last update time, in seconds.

   Every ID has its agency prefix removed: everything up to the first `_` is stripped ([`GtfsRealtimeActionSupport.java#L148-L156`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L148-L156)).
7. The server returns HTTP 200 with the serialized `FeedMessage`.

## Extensions

**1a. `.pbtext` instead of `.pb`:**
- As [[alerts-for-agency]] Extension 1a.

**1b. A caching proxy sits in front of the server:**
- As [[alerts-for-agency]] Extension 1b. On 2026-10-15, Puget Sound responses for this endpoint carried `X-Cache: Hit from cloudfront` and `Age` up to 13 s.

**2a. `time` is supplied:**
- `time` sets `header.timestamp` and moves the 10-minute freshness window (step 5). Vehicle state is still the current state, not the state as of `time`.

**4a. `routeFilterId` is supplied:**
- Only vehicles whose active route's bare ID equals the filter are returned ([`VehiclePositionsForAgencyAction.java#L67-L77`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L67-L77)). Vehicles without a trip are dropped. A combined filter value such as `3_1` never matches. No known client uses this parameter.

**4b. Unknown agency, or an agency with no vehicle feed:**
- The header-only feed is returned with HTTP 200.

**6a. `removeAgencyIds=false`:**
- IDs keep their agency prefix (`3_261` instead of `261`) ([`GtfsRealtimeActionSupport.java#L102-L104`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L102-L104)).

## Observed Behavior

Puget Sound production, 2026-10-15 22:12 PDT (a late-evening sample):

| Agency | Entities | Without trip | Older than 2 min | Oldest | Bytes | Gzipped |
|---|---|---|---|---|---|---|
| 1 (King County Metro) | 301 | 21 | 41 | 595 s | 16,323 | 6,026 |
| 3 (Pierce Transit) | 21 | 2 | 3 | 575 s | 1,003 | 592 |
| 40 (Sound Transit) | 66 | 7 | 7 | 566 s | 5,267 | 1,833 |

None of the 388 positions carried `bearing`. The responses had no `Content-Type` or `Content-Encoding`. They had an unquoted `ETag` and a `Last-Modified` in the year 58760, the same header defects as [[alerts-for-agency]].

## Suspected Defects

### Defects that affect the use case

**Entity IDs are list positions.**
[`VehiclePositionsForAgencyAction.java#L59`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L59)

Entity `"1"` is whichever vehicle happens to come first in this response, so an ID names a different vehicle from one fetch to the next. Every agency's feed also starts at `"1"`, so consumers that merge several agencies' feeds get colliding IDs. The iOS proof of concept uses `entity.id` as the SwiftUI identity of each vehicle annotation (`RealtimeVehicle.swift`), so it would show both problems if it shipped.

**Upstream vehicle fields are dropped.**
[`VehiclePositionsForAgencyAction.java#L72-L90`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L72-L90)

Only trip ID, route ID, vehicle ID, latitude, longitude and timestamp survive. Bearing, speed, `vehicle.label`, `current_status`, `stop_id`, `current_stop_sequence`, occupancy, and the trip's `start_date` and `direction_id` are lost. Where the OBA server is an agency's public realtime source, consumers can't show which way a bus is heading or how full it is, even when the agency supplied both.

**The `Last-Modified`, `ETag` and missing-header defects of [[alerts-for-agency]] apply here too.**
The action calls the same `setLastModifiedHeader` with milliseconds ([`#L95`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L95)).

### Implementation defects only

**The freshness comment contradicts the code.**
[`VehiclePositionsForAgencyAction.java#L48-L50`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L48-L50)

The comment says "< 60'"; the code compares against 600 s. The location check at [`#L84`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/VehiclePositionsForAgencyAction.java#L84) is dead, because step 5 already removed vehicles without a location.

## Implementation Decisions

Implemented in PRs #1636 (agency attribution at ingestion) and #1637 (the `/api/gtfs_realtime/vehicle-positions-for-agency/{id}.pb` route).

**Maglev republishes the ingested vehicle positions. It does not rebuild them from derived state.**

Java builds each entity from its own vehicle status, so the feed carries OBA's block assignment and only six fields (step 6). Maglev keeps the `gtfs.Vehicle` records it ingested, and emits each one with every field go-gtfs retains:

- `trip`: `trip_id`, `route_id`, `direction_id`, `start_time`, `start_date`, `schedule_relationship`
- `vehicle`: `id`, `label`, `license_plate`
- `position`: `latitude`, `longitude`, `bearing`, `odometer`, `speed`
- `current_stop_sequence`, `stop_id`, `current_status`, `timestamp`, `congestion_level`, `occupancy_status`, `occupancy_percentage`

When the upstream trip descriptor has a `trip_id` and a missing or unknown `route_id`, Maglev uses the static trip's route ([#1716](https://github.com/OneBusAway/maglev/pull/1716)), the same lookup it uses for attribution below. Java resolves scheduled trips by `trip_id` alone, so this matches it. A known `route_id` that differs from the static trip's route is still kept as sent ([#1729](https://github.com/OneBusAway/maglev/issues/1729)). IDs are emitted as ingested, without an agency prefix, which matches Java's default output.

*Client impact:* the feed is a superset of Java's. Consumers that read only Java's six fields see the same values, except that the trip is the one the agency reported. Java reports the trip its own block matching resolved, which can differ.

**Each vehicle is attributed to exactly one agency, once, at ingestion.**

When a feed is ingested, Maglev attributes each vehicle in this order:

1. the agency of its trip's route: the upstream `route_id` if it is known, otherwise the route of the static trip with the same `trip_id` (the resolution `tripAgencyIDs` already performs in `internal/gtfs/realtime.go`);
2. otherwise (no trip, or a trip that resolves to no route), the first entry in the feed's configured `agency-ids`;
3. otherwise, the vehicle is unattributed and does not appear in any per-agency feed.

The attribution is stored in a new per-agency index in the merged realtime snapshot. `vehiclesByRoute` can't serve this endpoint, because it holds only vehicles whose trip carries a `route_id`. Ingestion must also stop dropping trip-less vehicles: `filterVehiclesByAgency` currently discards any vehicle without a trip whenever the feed has `agency-ids`. Rule 2 matches Java for trip-less vehicles. Rule 1 differs from Java when one source feeds several agencies: Java files every vehicle under whichever agency the source lists first, and Maglev files it under the agency that runs its route.

[[vehicles-for-agency]] § Implementation Decisions suggests attributing a trip-less vehicle in a multi-agency feed to *every* configured agency. This endpoint doesn't, because consumers that merge per-agency GTFS-RT feeds would then count the same vehicle more than once. See Open Questions.

**Only fresh vehicles with a position are published.**

A vehicle is included when it has both latitude and longitude, and its `timestamp` is less than 600 s before the snapshot's build time. When the vehicle has no `timestamp`, the time Maglev last saw it in a feed is used instead. This matches Java's window (step 5). It also stops Maglev from republishing vehicles the agency has already dropped: Maglev keeps a vehicle for up to 15 minutes after it leaves its feed (`staleVehicleTimeout`).

**Entity IDs are vehicle IDs, unique and in ascending order.**

The entity `id` is the vehicle's `vehicle.id`. Vehicles without one are omitted, because Java keys vehicle status by vehicle ID and never emits such a vehicle either. If two feeds report the same vehicle ID for the same agency, the record with the newer `timestamp` is kept. On a tie, the feed listed first in configuration wins. Entities are serialized in ascending `id` order, so unchanged content produces identical bytes.

**`header.timestamp` is the data's time, not the request time.**

This deviates from Java (step 3). `header.timestamp` is the newest source-feed header timestamp among the feeds that contributed an entity to this agency's feed. Where a source feed has no header timestamp, its fetch time is used. When no feed contributed, the snapshot's build time is used. The vehicle list is built at each snapshot rebuild and encoded per request, so every request within one snapshot gets identical bytes and ETag. For an agency with fresh vehicles, a rebuild triggered by an unrelated feed leaves its bytes and ETag unchanged. An agency with no fresh vehicles gets the build time, so its header keeps advancing and its ETag changes on each rebuild. `time`, if supplied, is validated and otherwise ignored.

**Caching headers.**

As [[alerts-for-agency]] § Implementation Decisions: `Content-Type: application/x-protobuf`, `Cache-Control: public, max-age=30` (`models.CacheDurationShort`, the same tier as `vehicles-for-agency`), a weak quoted ETag with `If-None-Match` → `304`, no `Last-Modified`, and gzip through the standard compression middleware.

**Not implemented: `.pbtext`, `routeFilterId` and `removeAgencyIds=false`.**

None has a known caller. Maglev does not validate unknown query parameters, so a request that supplies `routeFilterId` receives the unfiltered feed, and one that supplies `removeAgencyIds=false` receives unprefixed IDs.

**`time` is validated more strictly than in Java (deviates from legacy).**

Java converts `time` with `DateTimeConverter`: digits only, or a lenient `SimpleDateFormat("yyyy-MM-dd_HH-mm-ss")` that accepts out-of-range fields (`2026-13-45_99-99-99`) and trailing text. Maglev accepts non-negative epoch milliseconds or an exact `yyyy-MM-dd_HH-mm-ss`. Anything else returns 400 with `time must be epoch milliseconds or yyyy-MM-dd_HH-mm-ss`. The value is otherwise ignored. Introduced in PR #1637.

**Malformed agency IDs return HTTP 400 (deviates from legacy).**

Java returns a header-only feed with 200 for any ID, such as `%3Cx%3E.pb`. Maglev runs `utils.ValidateID` first and returns 400 for IDs it rejects. An empty ID (`/.pb`) returns 400 in Maglev and 404 in Java. Introduced in PR #1637.

**Paths without `.pb` return HTTP 404 (deviates from legacy).**

Java returns 200 with an empty body for `/vehicle-positions-for-agency/40`. Maglev returns 404 for any suffix other than `.pb`. Introduced in PR #1637.

## Open Questions

1. **Trip-less vehicles in multi-agency feeds.** This page attributes them to the feed's first configured agency, as Java does. [[vehicles-for-agency]] suggests all configured agencies. The two pages should agree before either is implemented.
2. **Edge key enforcement.** As [[alerts-for-agency]] Open Question 2. Here it matters more, because third parties are told to register for a key.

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
      "description": "Legacy only. Unix milliseconds or yyyy-MM-dd_HH-mm-ss. Changes header.timestamp and the freshness window. Validated and otherwise ignored by Maglev."
    },
    "routeFilterId": {
      "type": "string",
      "description": "Legacy only. Restricts the feed to vehicles on this bare route ID. Not implemented by Maglev."
    },
    "removeAgencyIds": {
      "type": "boolean",
      "description": "Legacy only. Default true. false keeps agency prefixes on IDs. Not implemented by Maglev."
    }
  }
}
```

**`id`** — The plain agency ID (e.g., `3` or `40`), as returned in `agencies-with-coverage`. Supplied as the path segment before the `.pb` extension.

**`key`** — API authentication key. Required for all requests.

**`time`** — See Main Success Scenario step 2, Extension 2a and Implementation Decisions.

**`routeFilterId`**, **`removeAgencyIds`** — See Extensions 4a and 6a, and Implementation Decisions.

---

## Response Structure

The body is a binary-serialized [GTFS Realtime](https://gtfs.org/documentation/realtime/reference/) `FeedMessage`.

### FeedMessage.header

| Field | Value |
|---|---|
| `gtfs_realtime_version` | `"2.0"` |
| `incrementality` | Unset (`FULL_DATASET`) |
| `timestamp` | Java: request reference time, in seconds. Maglev: newest contributing source-feed timestamp, in seconds (see Implementation Decisions). |

### FeedMessage.entity[]

| Field | Value |
|---|---|
| `id` | Java: 1-based position in the feed. Maglev: the vehicle ID. |
| `vehicle` | Always present. `trip_update` and `alert` are never set. |

### FeedMessage.entity[].vehicle

| Field | Java | Maglev |
|---|---|---|
| `trip.trip_id` | OBA's active trip, unprefixed | As ingested |
| `trip.route_id` | Active trip's route, unprefixed | As ingested, or from the static trip |
| `trip.direction_id`, `start_time`, `start_date`, `schedule_relationship` | Not set | As ingested |
| `vehicle.id` | Unprefixed vehicle ID | As ingested |
| `vehicle.label`, `vehicle.license_plate` | Not set | As ingested |
| `position.latitude`, `position.longitude` | Last reported location | As ingested |
| `position.bearing`, `odometer`, `speed` | Not set | As ingested |
| `current_stop_sequence`, `stop_id`, `current_status` | Not set | As ingested |
| `timestamp` | Last update time, seconds | As ingested |
| `congestion_level`, `occupancy_status`, `occupancy_percentage` | Not set | As ingested |

GTFS-RT fields that go-gtfs does not retain (`multi_carriage_details`, `VehicleDescriptor.wheelchair_accessible`, extensions) are not emitted.

### HTTP headers

Java sends an unquoted `ETag` and a malformed `Last-Modified`, and nothing else listed here. Maglev sends the headers in Implementation Decisions.
