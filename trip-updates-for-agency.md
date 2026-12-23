# Use Case: Get Trip Updates for Agency (GTFS-RT)

## Goal in Context

A consumer retrieves realtime predictions for every trip the server is tracking for one agency, encoded as a GTFS Realtime `FeedMessage`, so it can show riders predicted arrival and departure times, delays and cancellations with stock GTFS-RT tooling.

## Scope

GTFS Realtime protobuf API — `GET /api/gtfs_realtime/trip-updates-for-agency/{id}.pb`

This endpoint is in scope for Maglev 1.0 ([[Maglev-1.0-Endpoint-Scope]]). It is not part of the OBA REST JSON API and is not described in the OpenAPI spec. It is a sibling of [[alerts-for-agency]] and [[vehicle-positions-for-agency]], and shares their request handling.

## Level

User goal

## Primary Actor

Third-party GTFS-RT consumers. For example, Transitland's [`f-piercetransit~rt`](https://www.transit.land/feeds/f-piercetransit~rt) publishes `api.pugetsound.onebusaway.org/api/gtfs_realtime/trip-updates-for-agency/3.pb` as Pierce Transit's trip-updates feed. No first-party client (iOS, Android, Wayfinder) calls this endpoint.

## Stakeholders and Interests

- **Third-party consumer** — wants a feed that passes the GTFS-RT validator: unique, stable entity IDs; stop time updates that carry times; trips identified unambiguously.
- **Rider** (indirectly) — wants predictions from a trip planner that match what the agency and OneBusAway show.
- **Server operator** — this is the largest per-agency response the server produces (512 KB for King County Metro; see Observed Behavior). The operator wants it cacheable and compressed.
- **Agency** — where the OBA server is its public realtime source, wants its predictions republished faithfully.

## Preconditions

- The client supplies a valid API key.
- At least one configured GTFS-RT feed covers the agency. In Java, a vehicle-positions feed is enough (step 5b). In Maglev, a `trip-updates-url` is needed (Implementation Decisions). Otherwise the feed is valid but empty.

## Minimal Guarantees

- A request with a valid key and well-formed parameters returns HTTP 200 with a parseable `FeedMessage` whose header declares GTFS-RT version `2.0`. Java breaks this guarantee in one case; see Suspected Defects.
- An unknown agency ID is not an error: the response is a header-only feed with no entities.
- Key-validation failures return HTTP 401 or 429, and malformed parameters return a validation error ([`GtfsRealtimeActionSupport.java#L107-L111`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L107-L111)). That holds only when the request reaches the server. See Extension 1b.

## Success Guarantees

- The feed contains a `FeedEntity` with a `trip_update` for each trip the server holds a prediction for, plus one for each trip it knows to be canceled. No entity carries `vehicle` or `alert`.
- Each `trip_update.trip` identifies a trip in the agency's static GTFS by `trip_id`, or is an `ADDED` trip.

## Trigger

The consumer issues `GET /api/gtfs_realtime/trip-updates-for-agency/{id}.pb?key=…`, typically on a fixed polling interval.

## Main Success Scenario

Java builds this feed from its vehicle status, not from the trip updates it ingested. Each tracked vehicle contributes the trips of its block.

1. The client supplies the agency ID as the `{id}` path segment. It is a plain agency ID such as `3` or `40`, not a combined ID.
2. The server determines the reference time: `time` if supplied, otherwise the server clock ([`GtfsRealtimeActionSupport.java#L113-L115`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L113-L115)).
3. The server builds a `FeedHeader` with `gtfs_realtime_version = "2.0"` and `timestamp` = reference time in seconds ([`#L117-L120`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L117-L120)). `incrementality` is left unset, which means `FULL_DATASET`.
4. The server collects every vehicle whose vehicle ID is prefixed with `{id}`, as [[vehicle-positions-for-agency]] step 4 does, but with **no** freshness or location filter ([`TripUpdatesForAgencyAction.java#L43-L44`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L43-L44), [`VehicleStatusBeanServiceImpl.java#L349-L353`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/VehicleStatusBeanServiceImpl.java#L349-L353)). Vehicles without a trip status are skipped ([`#L47-L50`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L47-L50)).
5. For each vehicle, the server emits trip updates in one of two ways ([`#L59-L67`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L59-L67)):

   **5a. The vehicle has timepoint predictions** (the agency's trip-updates feed supplied stop times) ([`#L154-L227`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L154-L227)). One entity per distinct trip among the predictions, so a vehicle contributes its active trip and any later trips of its block that have predictions:
   - `id` — the trip's *combined* ID, `_`, and the reference time in milliseconds: `3_2358020_1792127526060` ([`#L165`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L165)).
   - `trip.trip_id`; `trip.schedule_relationship` = `ADDED` (with `start_date` and `start_time`) if the vehicle's trip status is `ADDED`, otherwise `SCHEDULED` with no `start_date`.
   - On the vehicle's active trip only: `trip.route_id`, `delay` = the vehicle's schedule deviation in seconds, and the OneBusAway extension `oba_trip_update` (field 1000) with `tripHeadsign` ([`#L179-L191`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L179-L191)).
   - One `stop_time_update` per prediction for that trip, in prediction order: `stop_id`, then `arrival.time` and `departure.time` in seconds, each only when the prediction is not `-1`. When the static stop time has a headsign, the extension `oba_stop_time_update` (field 1000) carries `stopHeadsign`. `stop_sequence` is never set.

   **5b. The vehicle has no timepoint predictions** (positions only, or a feed with no stop times) ([`#L112-L152`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L112-L152)). A single entity for the active trip, synthesized from schedule deviation:
   - `id` — as 5a.
   - `trip.trip_id`, `trip.route_id`; `schedule_relationship` as 5a, with `start_date` but no `start_time` for `ADDED`.
   - `oba_trip_update.tripHeadsign` when the trip has a headsign.
   - At most one `stop_time_update`: the next stop, with `departure.time` = reference time + the vehicle's offset to that stop. It is omitted when the next stop belongs to another agency.
   - `delay` = schedule deviation in seconds.
6. Every trip update from a vehicle gets `vehicle.id` (unprefixed) and `timestamp` = the vehicle's last update time in seconds, including trips later in the block that the vehicle hasn't started ([`#L69-L75`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L69-L75)).
7. The server appends one entity per trip of the agency whose status at the reference time is `CANCELED` ([`#L81-L105`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L81-L105)). It carries an `id` built as in 5a, `trip.trip_id`, `trip.route_id`, `trip.start_date` and `schedule_relationship = CANCELED`, and no stop time updates.
8. All trip, route, stop and vehicle IDs have their agency prefix removed, as in [[vehicle-positions-for-agency]] step 6. Stop IDs first pass through the optional `AgencyAndIdModificationStrategy` ([`GtfsRealtimeActionSupport.java#L158-L166`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L158-L166)). Entity IDs keep the prefix.
9. The server returns HTTP 200 with the serialized `FeedMessage`.

## Extensions

**1a. `.pbtext` instead of `.pb`:**
- As [[alerts-for-agency]] Extension 1a.

**1b. A caching proxy sits in front of the server:**
- As [[alerts-for-agency]] Extension 1b. On 2026-10-15, Puget Sound responses for this endpoint carried `X-Cache: Hit from cloudfront` and `Age` up to 13 s.

**2a. `time` is supplied:**
- `time` sets `header.timestamp`, the entity-ID suffix, the canceled-trip query time and, in 5b, the base of the next-stop departure time. Predictions are still the current ones.

**4a. `routeFilterId` is supplied:**
- Vehicles whose active route's bare ID differs from the filter are skipped ([`TripUpdatesForAgencyAction.java#L54-L57`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L54-L57)). The filter is applied to the vehicle's *active* route, so later trips of a matching vehicle's block are included even when they are on other routes. Canceled trips (step 7) are not filtered at all. No known client uses this parameter.

**4b. Unknown agency, or an agency with no realtime feed:**
- The header-only feed is returned with HTTP 200.

**8a. `removeAgencyIds=false`:**
- As [[vehicle-positions-for-agency]] Extension 6a.

## Observed Behavior

Puget Sound production, 2026-10-15 22:12 PDT (a late-evening sample):

| Agency | Entities | Vehicles | Stop time updates | Duplicate entity IDs | Empty stop time updates | Departure before arrival | Bytes | Gzipped |
|---|---|---|---|---|---|---|---|---|
| 1 (King County Metro) | 612 | 383 | 18,755 | 53 | 197 | 0 | 512,662 | 151,043 |
| 3 (Pierce Transit) | 61 | 20 | 633 | 1 | 77 | 509 | 17,685 | 4,868 |
| 40 (Sound Transit) | 94 | 70 | 871 | 5 | 10 | 78 | 33,624 | 10,211 |

- At least 765 of the 767 trip updates came from path 5a; the other two can't be told apart from 5a on the wire. None was canceled. No stop time update carried `stop_sequence`.
- Every "departure before arrival" case had `departure.time = 1792047599`: 23:59:59 PDT on 2026-10-14, one second before the service day began.
- King County Metro's trip-updates feed listed 383 vehicles in the same minute that [[vehicle-positions-for-agency]] listed 301.
- Headers had the same defects as [[alerts-for-agency]]: no `Content-Type`, no compression, an unquoted `ETag`, and a `Last-Modified` in the year 58760.

## Suspected Defects

### Defects that affect the use case

**Entity IDs change on every request and repeat within a feed.**
[`TripUpdatesForAgencyAction.java#L118`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L118), [`#L165`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L165), [`#L93`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L93)

The reference time in the ID makes every entity new on every fetch. When two vehicles' predictions name the same trip, the feed contains two entities with the same ID and the same `trip_id`, which GTFS-RT forbids. This happened 53 times in King County Metro's sample. A consumer that keys by entity ID, or that rejects invalid feeds, loses those trips or the whole feed.

**Departure times fall one second before the service day.**
[`TripUpdatesForAgencyAction.java#L210-L213`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L210-L213)

80% of Pierce Transit's stop time updates had a departure about 22 hours before their arrival. The value is service-day midnight minus 1 ms, truncated to seconds, so a "no departure" sentinel was converted to an absolute time before it reached this action, where only `-1` is checked. The root cause, upstream of the action, has not been traced. A consumer that honours the departure time shows the bus as having left yesterday.

**Stop time updates carry neither arrival nor departure.**
[`TripUpdatesForAgencyAction.java#L199-L213`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L199-L213)

When both predicted times are `-1`, the update is still emitted with only `stop_id`, and without `schedule_relationship = NO_DATA`. GTFS-RT requires arrival or departure unless the update is `SKIPPED` or `NO_DATA`. 284 such updates appeared across the three samples.

**Stale vehicles keep producing trip updates.**
Step 4 applies no age filter, unlike [[vehicle-positions-for-agency]] step 5. A vehicle that stopped reporting continues to publish predictions until Java's vehicle status expires, which explains the 383 vs 301 vehicles above.

**Trips are identified ambiguously.**
`SCHEDULED` trips carry no `start_date`, and no stop time update carries `stop_sequence`. A trip that runs past midnight can't be matched to its service day, and a stop visited twice on a loop can't be told apart.

**Later trips in a block carry the vehicle's descriptor and timestamp.**
[`TripUpdatesForAgencyAction.java#L69-L75`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L69-L75)

The code comment acknowledges it "may [be] wrong for downstream trips".

**The `Last-Modified`, `ETag` and missing-header defects of [[alerts-for-agency]] apply here too.**
Missing compression costs more here than anywhere else: King County Metro's feed is 512,662 bytes on the wire, and would be 151,043 gzipped.

### Implementation defects only

**A trip without a headsign fails the whole feed.**
[`TripUpdatesForAgencyAction.java#L189`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L189)

Path 5a calls `setTripHeadsign(activeTrip.getTripHeadsign())` without the null check that path 5b has ([`#L120`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L120)). Generated protobuf setters throw `NullPointerException` on `null`. `fillFeedMessage` runs outside the `try` in `show()` ([`GtfsRealtimeActionSupport.java#L121-L132`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/GtfsRealtimeActionSupport.java#L121-L132)), so one active trip with no `trip_headsign` in an agency with stop-time predictions should fail the entire request.

**`start_date` and `start_time` use the JVM's time zone.**
[`TripUpdatesForAgencyAction.java#L107-L110`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L107-L110), [`#L270-L273`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L270-L273)

`SimpleDateFormat` is created without a time zone, so it formats in the JVM's default zone, not the agency's. On a UTC JVM, an `ADDED` trip's `start_time` is the UTC clock time, and `start_date` is the previous day for agencies east of UTC. `HH:mm:ss` also can't express GTFS times past 24:00.

**The empty-predictions branch of `activeTripsIds` is dead.**
[`TripUpdatesForAgencyAction.java#L278-L279`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L278-L279)

It is only called after [`#L60`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/gtfs_realtime/TripUpdatesForAgencyAction.java#L60) has checked that predictions are non-empty.

## Implementation Decisions

None of the decisions below is implemented yet. Maglev has no `/api/gtfs_realtime/` routes today (`internal/restapi/routes.go`). They define the intended contract.

**Maglev republishes the ingested trip updates. It does not synthesize them from vehicle status.**

Maglev keeps the `gtfs.Trip` records it ingested from each trip-updates feed, and emits one entity per trip update with every field go-gtfs retains:

- `trip`: `trip_id`, `route_id`, `direction_id`, `start_time`, `start_date`, `schedule_relationship`
- `vehicle`: `id`, `label`, `license_plate`, when the upstream update named a vehicle
- `delay`
- `stop_time_update[]`, in upstream order: `stop_sequence`, `stop_id`, `arrival` and `departure` (`time`, `delay`, `uncertainty`), `schedule_relationship`

When the upstream trip descriptor has no `route_id`, Maglev fills it from the static trip. IDs are emitted as ingested, without an agency prefix. Canceled trips are the upstream `CANCELED` trip updates, passed through.

*Client impact:*
- **Positions-only agencies.** Under Java, an agency whose GTFS-RT has positions but no trip updates gets one synthesized update per vehicle (path 5b). Under Maglev, its feed is empty. See Open Questions.
- **Agencies with trip updates.** Path 5a already lists only trips the agency predicted, so Maglev publishes the same trips. It drops Java's fabricated values: the vehicle descriptor on trips the vehicle hasn't started, empty stop time updates and sentinel departures. Its `delay` is the agency's, not OBA's schedule deviation. It adds `stop_sequence`, `start_date`, and upstream delays and uncertainties.
- **OneBusAway extensions.** `oba_trip_update.tripHeadsign` and `oba_stop_time_update.stopHeadsign` are not emitted. Standard consumers ignore unknown extensions, and none is known to read these.

**Each trip update is attributed to exactly one agency, once, at ingestion.**

Ingestion already resolves each trip's agency: through its `route_id`, or through the static trip with the same `trip_id` (`tripAgencyIDs` in `internal/gtfs/realtime.go`). A trip that resolves to no agency (for example, an `ADDED` trip on an unknown route) falls back to the first entry in the feed's configured `agency-ids`. Without one, it is unattributed and appears in no per-agency feed. This is the same order as [[vehicle-positions-for-agency]] § Implementation Decisions, and attributions are stored in the same per-agency index. Trip updates without a `trip_id` are omitted.

**Only the latest fetch is published.**

Each feed's trip updates are replaced on every successful fetch (`feedTrips`), so a trip the agency stopped predicting disappears on the next refresh. Apart from the age-out below, there is no age filter, and no equivalent of Java's stale-vehicle trip updates.

**Trip updates are cleared after five minutes of failed trip-updates fetches (deviates from legacy).**

Java substitutes an empty `FeedMessage` when a GTFS-RT URL fails to load ([`GtfsRealtimeSource.java#L1266-L1269`](https://github.com/OneBusAway/onebusaway-application-modules/blob/919e6d02118c8f68bab023ca9581832667a2adf1/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L1266-L1269)). It processes that empty feed like a successful one, so it receives no trip updates from the next refresh onward. Maglev keeps a feed's last good trip updates while its trip-updates URL fails. It clears them when no trip-updates fetch has succeeded for `staleFeedThreshold` (5 minutes), even while the same feed's vehicle-positions or service-alerts URL still succeeds. A short outage does not blank predictions, and a long one can't republish old predictions forever. A trip-updates URL that keeps succeeding with an unchanged payload is not aged out ([#2022](https://github.com/OneBusAway/maglev/issues/2022)). Introduced in [#1980](https://github.com/OneBusAway/maglev/pull/1980).

**Entity IDs are stable and unique.**

The entity `id` is the `trip_id`, followed by `_{start_date}` when `start_date` is set and `_{start_time}` when `start_time` is set: `2358020`, `2358020_20261015`, `2358020_20261015_22:30:00`. The ID changes only when the trip identity changes. If two feeds publish a trip update with the same ID for the same agency, the copy from the feed listed first in configuration is kept. Entities are serialized in ascending `id` order.

**`TripUpdate.timestamp` is the trip update's own timestamp.**

Maglev exports the upstream `TripUpdate.timestamp`, converted to seconds when a feed sends milliseconds. When the source omits it or sends 0, Maglev uses the source trip-updates feed's header timestamp, or the fetch time when the source has none. Java uses the vehicle's last update time (step 6).

**`header.timestamp`, ETag and caching headers.**

As [[vehicle-positions-for-agency]] § Implementation Decisions:
- `header.timestamp` is the newest contributing source-feed timestamp.
- Bytes and a weak quoted ETag are built on first request per snapshot.
- `Content-Type: application/x-protobuf`, `Cache-Control: public, max-age=30`, `If-None-Match` → `304`, no `Last-Modified`, and gzip.

`time`, if supplied, is validated and otherwise ignored.

**Not implemented: `.pbtext`, `routeFilterId` and `removeAgencyIds=false`.**

As [[vehicle-positions-for-agency]] § Implementation Decisions.

## Open Questions

1. **Positions-only agencies.** Should Maglev synthesize trip updates for agencies without a trip-updates feed, as Java's path 5b does? Maglev's REST API already computes schedule deviation for those vehicles (`trips_helper.go`). A synthesized update would carry a trip-level `delay` and no stop times, which GTFS-RT allows. Doing it puts Maglev in the business of publishing predictions it computed rather than ones the agency supplied, and `vehicle-positions-for-agency` already serves the positions.
2. **Headsign extensions.** Is any consumer known to read `oba_trip_update.tripHeadsign`? If so, Maglev can emit it from static `trip_headsign` on every trip update.
3. **Edge key enforcement.** As [[alerts-for-agency]] Open Question 2.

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
      "description": "Legacy only. Unix milliseconds or yyyy-MM-dd_HH-mm-ss. Changes header.timestamp and entity IDs. Validated and otherwise ignored by Maglev."
    },
    "routeFilterId": {
      "type": "string",
      "description": "Legacy only. Restricts the feed to vehicles whose active route is this bare route ID. Not implemented by Maglev."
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

**`routeFilterId`**, **`removeAgencyIds`** — See Extensions 4a and 8a, and Implementation Decisions.

---

## Response Structure

The body is a binary-serialized [GTFS Realtime](https://gtfs.org/documentation/realtime/reference/) `FeedMessage`.

### FeedMessage.header

| Field | Value |
|---|---|
| `gtfs_realtime_version` | `"2.0"` |
| `incrementality` | Unset (`FULL_DATASET`) |
| `timestamp` | Java: request reference time, in seconds. Maglev: newest contributing source-feed timestamp, in seconds. |

### FeedMessage.entity[]

| Field | Value |
|---|---|
| `id` | Java: `{combinedTripId}_{referenceTimeMs}`, may repeat. Maglev: `{trip_id}[_{start_date}][_{start_time}]`, unique. |
| `trip_update` | Always present. `vehicle` and `alert` are never set. |

### FeedMessage.entity[].trip_update

| Field | Java | Maglev |
|---|---|---|
| `trip.trip_id` | Unprefixed | As ingested |
| `trip.route_id` | Active trip and canceled trips only | As ingested, or from the static trip |
| `trip.direction_id` | Not set | As ingested |
| `trip.start_date` | `ADDED` and `CANCELED` only, JVM time zone | As ingested |
| `trip.start_time` | `ADDED` in path 5a only, JVM time zone | As ingested |
| `trip.schedule_relationship` | `SCHEDULED`, `ADDED` or `CANCELED` | As ingested |
| `vehicle.id` | The vehicle whose block holds the trip | As ingested, when present |
| `vehicle.label`, `vehicle.license_plate` | Not set | As ingested |
| `timestamp` | Vehicle's last update time | Source feed's header timestamp |
| `delay` | Active trip only: schedule deviation, seconds | As ingested |
| `stop_time_update[]` | See below | As ingested |
| Extension 1000 `oba_trip_update.tripHeadsign` | Active trip, or every 5b trip with a headsign | Not set |

### FeedMessage.entity[].trip_update.stop_time_update[]

| Field | Java | Maglev |
|---|---|---|
| `stop_sequence` | Not set | As ingested |
| `stop_id` | Unprefixed, after the stop-ID modification strategy | As ingested |
| `arrival.time` | Predicted arrival, seconds; omitted when `-1` (5a only) | As ingested |
| `departure.time` | Predicted departure, seconds; omitted when `-1` | As ingested |
| `arrival.delay`, `departure.delay`, `uncertainty` | Not set | As ingested |
| `schedule_relationship` | Not set | As ingested |
| Extension 1000 `oba_stop_time_update.stopHeadsign` | When the static stop time has one (5a only) | Not set |

GTFS-RT fields that go-gtfs does not retain (`trip_properties`, `departure_occupancy_status`, `stop_time_properties`, other extensions) are not emitted.

### HTTP headers

Java sends an unquoted `ETag` and a malformed `Last-Modified`, and nothing else listed here. Maglev sends the headers in Implementation Decisions.
