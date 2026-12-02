# trip-details

**GET** `/api/where/trip-details/{id}.json`

Vehicle attribution, exact namespaced filtering, and response identity follow [[Vehicle-Agency-Resolution]]; ID syntax follows [[Vehicle-Identifiers]]. A vehicle namespace need not equal the trip's agency. The shared page records unresolved Maglev validation/identity gaps without approving them as deviations; this endpoint's block, service-date, and no-match rules still apply.

---

## Goal in Context

A rider's client application needs to display the full picture for a specific scheduled trip: the complete sequence of stops and times, any current real-time vehicle position and schedule deviation, and any active service disruption notices. The client supplies a trip ID and receives a single, self-contained response that covers all three concerns.

## Scope

OneBusAway public REST API — trip-details endpoint.

## Level

User goal.

## Primary Actor

Rider (accessing the system via a client application).

## Stakeholders and Interests

**Rider** — wants accurate scheduled stop times for a trip so they can plan their journey; wants to know whether the vehicle is on time and where it currently is; wants to be informed of any service disruptions affecting this trip.

## Preconditions

- The caller holds a valid API key.
- The trip ID being requested exists in the loaded transit data.

## Minimal Guarantees

- The response envelope always contains a `code` field and a `currentTime` timestamp in Unix milliseconds.
- An error response never exposes internal stack traces; it returns a structured envelope with an appropriate HTTP status code.

## Success Guarantees

- The response contains `data.entry.tripId` matching the requested trip ID in combined `{agencyId}_{entityId}` form.
- The response contains `data.entry.serviceDate` identifying the service date for which the trip details were resolved, as Unix milliseconds.
- If `includeSchedule` is true, `data.entry.schedule` contains the complete ordered sequence of stop times for the trip.
- If `includeStatus` is true and a block location is available after applying any explicit `vehicleId` filter, `data.entry.status` contains the vehicle's real-time or schedule-derived position. An unmatched vehicle filter leaves `status` absent, not a substitute vehicle or a schedule-derived status.
- `data.references` contains full objects for every ID referenced in the entry (agencies, routes, trips, stops, situations) unless the caller suppressed references via `includeReferences=false`.

## Trigger

Client sends a GET request to `/api/where/trip-details/{id}.json` with a valid API key and a trip ID path parameter.

---

## Main Success Scenario

1. The caller provides a trip ID in the URL path. The system parses it as a combined `{agencyId}_{entityId}` identifier using the first underscore as the separator.

2. The system looks up the block that contains this trip. If `serviceDate` was supplied, only the block instance(s) operating on that service date are considered. If `vehicleId` was supplied, only block locations with that exact namespaced vehicle identity are retained. A block instance with no matching vehicle location remains eligible for trip and schedule data; see Extension 2c.

3. The system selects the block instance. If `serviceDate` was omitted, all currently active service dates for the block are eligible; when multiple instances match, the first one in iteration order is used ([`TripStatusBeanServiceImpl.java:150–153`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L150-L153)).

4. The system constructs the response entry:

   a. Sets `tripId` to the combined trip ID string and `serviceDate` to the Unix millisecond timestamp of midnight on the operating service date.

   b. If the trip is frequency-based, populates `frequency` with window start/end times (as Unix milliseconds) and the headway in seconds.

   c. If `includeTrip` is true, adds the full trip record for the *requested* trip (route ID, headsign, direction, block ID, shape ID, and service ID) to the references block. [Source: [`TripStatusBeanServiceImpl.java#L464–L468`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L464-L468)] This flag has no bearing on the *active* trip added in step e below: `getBlockLocationAsStatusBean` sets it on the status bean unconditionally, with no dependency on this flag, whenever a `status` block is built. [Source: [`TripStatusBeanServiceImpl.java#L294–L295`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L294-L295)]

   d. If `includeSchedule` is true, populates `schedule` with the trip's timezone, the complete ordered list of stop times (each with arrival and departure times expressed as seconds since midnight of the service date, the combined stop ID, the distance from the start of the trip in metres, and, when available, historical occupancy and a stop-level headsign override), and the combined IDs of the preceding and following trips in the block (if any). All stops referenced in the schedule are added to the references block.

   e. If `includeStatus` is true and the schedule places the block somewhere at the query time, populates `status` with the following. Without an explicit `vehicleId` filter, a tracking record is not required: without one, the position comes from the schedule and `predicted` is `false`. An explicit vehicle filter with no matching location instead leaves status absent (Extension 2c). [Source: [`AbstractBlockLocationServiceImpl.java#L260–L279`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/AbstractBlockLocationServiceImpl.java#L260-L279)]
      - `activeTripId`: the trip the vehicle is actively serving at the query time (may differ from the requested trip if the vehicle has begun a subsequent interlining trip on the same block)
      - `blockTripSequence`: the zero-based index of the active trip within the block
      - `serviceDate`: same value as the entry-level service date, in Unix milliseconds
      - `position`: current estimated lat/lon of the vehicle
      - `orientation`: current heading in degrees (0° = east, 90° = north, 180° = west, 270° = south)
      - `closestStop` / `closestStopTimeOffset`: combined stop ID of the stop nearest the vehicle's current position, and the time offset in seconds from that stop's scheduled time (positive = stop is ahead, negative = already passed)
      - `nextStop` / `nextStopTimeOffset`: combined stop ID and offset for the very next stop the vehicle will serve
      - `scheduledDistanceAlongTrip`: how far the vehicle should have travelled along the active trip at the query time, in metres
      - `totalDistanceAlongTrip`: the full length of the active trip in metres
      - `distanceAlongTrip`: how far the vehicle has actually travelled along the active trip, in metres (present when real-time data provides this)
      - `scheduleDeviation`: the vehicle's lateness in seconds (positive = late, negative = early); present when real-time data is available, zero otherwise
      - `predicted`: `true` if the position and deviation were derived from real-time GPS data; `false` if they are computed from the static schedule
      - `lastUpdateTime` / `lastLocationUpdateTime`: Unix millisecond timestamps of the most recent real-time update and the most recent real-time location update respectively; absent if no updates have been received (Maglev emits `0` — see [Implementation Decisions](#implementation-decisions))
      - `lastKnownLocation`: the last GPS-confirmed lat/lon (as opposed to the extrapolated `position`)
      - `lastKnownDistanceAlongTrip` / `lastKnownOrientation`: the last known real-time distance and heading values
      - `phase`: the vehicle's current operating phase (e.g., `in_progress`, `layover_during`, `deadhead_before`)
      - `status`: a status modifier string, `"default"` under normal operation, `"CANCELED"` if the trip has been cancelled; Java's shared-record propagation and Maglev's intended trip-specific rule differ (see [Implementation Decisions](#implementation-decisions))
      - `vehicleId`: opaque vehicle ID, present when a vehicle is assigned; the prefix need not be the trip's agency (see [[Vehicle-Identifiers]])
      - `occupancyStatus`: occupancy category string (e.g., `MANY_SEATS_AVAILABLE`), present when APC data is available
      - `occupancyCount` / `occupancyCapacity`: raw passenger count and vehicle capacity; `-1` when unavailable
      - `vehicleFeatures`: list of feature strings for the vehicle
      - `situationIds`: combined IDs of any service alerts that apply to the vehicle's current journey

      The active trip, closest stop, and next stop named by the status block are added to the references block independently of whether the schedule block is present. [Source: [`BeanFactoryV2.java#L533–L564`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-core/src/main/java/org/onebusaway/api/model/transit/BeanFactoryV2.java#L533-L564)]

   f. Collects all service alerts applicable to the trip at the query time. Any that are not restricted to a specific application (or whose restriction the system resolves as matching) have their IDs added to the entry-level `situationIds` and their full records added to `references.situations`. See [[Situation-References]] for the shared dereferencing and ID-formation rules.

5. The system returns HTTP 200 with the response envelope containing `data.entry` and `data.references`.

## Extensions

**1a. `id` is absent from the request.**
The system returns HTTP 400 with a validation error envelope.

**2a. The trip ID is not recognised in the transit graph.**
The system returns HTTP 404 (`resource not found`).

**2b. `serviceDate` is provided but no block instance exists for that service date.**
The system returns HTTP 404 (`resource not found`).

**2c. `vehicleId` is provided but no block location matches that exact vehicle identity.**
For an otherwise eligible block instance, the system returns HTTP 200 with trip and schedule data according to the inclusion flags, but no `status`. This includes an unknown vehicle and an existing vehicle requested under a different namespace: `A_1234` does not match `B_1234`. The server does not substitute another vehicle or a schedule-derived block location. Missing trip/block instances and schedule suppression remain separate conditions (Extensions 2a, 2b, and 3a).

[`BlockStatusServiceImpl.java#L140-L155`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/blocks/BlockStatusServiceImpl.java#L140-L155) retains block instances with empty location lists after exact vehicle filtering ([`#L277-L310`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/blocks/BlockStatusServiceImpl.java#L277-L310)). [`TripStatusBeanServiceImpl.java#L188-L205`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L188-L205) builds trip details with a null block location in that case, omitting status ([`#L476-L480`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L476-L480)).

**3a. The agency that owns this trip has schedule suppression enabled in the server configuration, and no vehicle is currently assigned to the trip.**
The system treats the trip as unavailable and returns HTTP 404. This behaviour is a per-agency server-side configuration; callers cannot influence it from the request.

**4e. `includeStatus` is false, or no block location can be resolved (for example, a scheduled lookup beyond the block's last stop).**
The `status` key is absent from the entry entirely. Without an explicit vehicle filter, a missing tracking record alone does not cause this: Java falls back to the scheduled block location and omits the status only when that is null. A supplied `vehicleId` with no matching location does not use that fallback (Extension 2c). [Source: [`AbstractBlockLocationServiceImpl.java#L260–L279`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/AbstractBlockLocationServiceImpl.java#L260-L279)] Before the block starts, Java can supply a scheduled starting location: the first stop is closest/next, the first trip is active, and offsets count to its first arrival. Pre-start is not automatically a no-location case; see [arrivals-and-departures-for-stop § extension 11b](arrivals-and-departures-for-stop.md#extensions) for the SD-04 clarification and pinned Java citations. The hold is a scheduling estimate, not proof of a physical bus at the stop. Separately recorded Maglev status-availability limitations still apply; see [Implementation Decisions](#implementation-decisions).

**4d. `includeSchedule` is false.**
The `schedule` key is absent from the entry entirely. Schedule-derived references are not added from that path: the schedule's stop-times, previous trip, and next trip are omitted along with the schedule block. Status-derived references still apply when `includeStatus` is true and a status block is present, so `status.activeTripId`, `status.closestStop`, and `status.nextStop` may still have corresponding entries in `references.trips` and `references.stops` even when `includeSchedule=false`; see step 4e.

**4c. `includeTrip` is false.**
The requested trip's own record is not added to references on that account; only the preceding and following block trips (if any, and only when `includeSchedule` is true) appear in `references.trips` from that path. This does not affect the active trip: if `includeStatus` is true and a tracking record exists, `status.activeTripId`'s full trip record is still added to `references.trips`, independent of `includeTrip` — see steps 4.c and 4.e in the Main Success Scenario. [Source: [`TripStatusBeanServiceImpl.java#L294–L295`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L294-L295)]

**4f. No service alerts apply to this trip.**
`situationIds` is an empty array `[]`.

**API key missing or invalid.**
The system returns HTTP 401 (`permission denied`) before the action logic runs.

---

## Suspected Defects

### Defects that affect the use case

**1. `TripDetailsAction` — NullPointerException when schedule suppression is active and `includeStatus=false`**

At [`TripDetailsAction.java:124–129`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/where/TripDetailsAction.java#L124-L129), the schedule-suppression check calls `trip.getStatus().getVehicleId()`. When the caller passes `includeStatus=false`, `trip.getStatus()` returns `null` (the status section was never populated), causing a NullPointerException and an HTTP 500 response. The intended behaviour is to return HTTP 404 when no vehicle is assigned. This only manifests on agencies with the schedule-suppression flag active.

**2. `BeanFactoryV2` — application-scoped service alert filtering always bypassed**

At [`BeanFactoryV2.java:1381`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-core/src/main/java/org/onebusaway/api/model/transit/BeanFactoryV2.java#L1381), the filter reads `return !_applicationKey.contains(_applicationKey)`. Because a string always contains itself, this expression is always `false` — meaning no service alert is ever excluded on the basis of application key. The intended code is `return !applicationIds.contains(_applicationKey)`. As a result, service alerts targeted at specific client applications are shown to all callers regardless of their API key, and their full details always appear in `references.situations`.

### Implementation defects only

**3. `TripStatusBeanServiceImpl` — `lastKnownLocation` assigned twice**

At [`TripStatusBeanServiceImpl.java:270–276`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L270-L276), `bean.setLastKnownLocation(blockLocation.getLastKnownLocation())` is called on line 270 and again on line 276, each time with the same value. The second call is a no-op. A clean reimplementation should set the field once.

**4. `TripStopTimesBeanServiceImpl` — historical occupancy computed and written twice per stop**

At [`TripStopTimesBeanServiceImpl.java:109–113`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStopTimesBeanServiceImpl.java#L109-L113), `getStopTimesForBlockTrip` iterates over the stop times returned by `getStopTimesForTrip` and sets historical occupancy again. `getStopTimesForTrip` already computed and set the same value at lines 155–156. Both lookups use identical parameters, so the second write overwrites the first with the same result. The work is duplicated unnecessarily.

---

## Implementation Decisions

**Trip-specific cancellation (PR #1947 / SD-02; deviates from legacy).**

Approved on 2026-11-15. This is the intended Maglev contract; implementation is still required in PR #1947 at revision `24f3626`, not verified coverage.

Java groups named trip updates by vehicle, constructs the block descriptor from the first encountered update (not necessarily the earliest scheduled trip), and copies that descriptor's schedule relationship to the shared vehicle record. A canceled first update can therefore give other trips on that record a canceled status. Sources: [`GtfsRealtimeTripLibrary.java#L316-L329`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L316-L329), [`#L1100-L1107`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L1100-L1107).

Maglev intentionally scopes cancellation to the individual trip. A `CANCELED` update for trip A must not mark scheduled trip B canceled, or suppress B's vehicle or predictions, solely because A and B share a block or vehicle. This applies to both position-reporting and trip-update-only vehicles. An arrival's cancellation concerns its own trip; an embedded active-trip status concerns `activeTripId`, which may be different. Neither inherits an unrelated first update's cancellation.

A block represents consecutive planned work, not an indivisible cancellation: the return journey can still operate after an outbound journey is canceled. This avoids misleading riders about usable service. Record-wide timing and expiry may remain shared; this decision changes cancellation scope, not those rules. No new response fields or types are required. Client implementations have not been audited for this decision.

This is deliberately not exact Java parity. Reconsidering it would mean explicitly accepting record-wide cancellation and its rider-facing consequences. SD-03 separately requires hiding genuinely canceled arrivals by default, with a normal 404 for a single canceled arrival lookup; see [arrivals-and-departures-for-stop § Implementation Decisions](arrivals-and-departures-for-stop.md#implementation-decisions). SD-03 does not change this endpoint's trip-status filtering or omission rules.

**An untracked trip gets a schedule-derived `status` only during its own scheduled span (narrower than legacy).**

This records a separate Maglev status-availability limitation; it must not be read as saying Java has no pre-start scheduled block location. SD-04 accepts Java's pre-start first-stop hold for eligible block snapshots; see [arrivals-and-departures-for-stop § extension 11b](arrivals-and-departures-for-stop.md#extensions). Acceptance of that model is not proof that every trip-details status path implements it or that this separate limitation is resolved.

Java builds the status from the block's scheduled location, so an untracked trip has a status whenever its block is running, including while the vehicle is still on an earlier trip of the block (then `activeTripId` names that earlier trip). Maglev builds an untracked status for the requested trip only, so it reports one only between the trip's first and last scheduled stop times, and omits it while an earlier or later trip of the same block is running. Within the trip's span the two agree. An earlier version of this page said the status is absent whenever no tracking record exists; that did not match Java, and it left every trip on a feed without real-time data (for example NJ Transit) with no status.

For a frequency-based trip, Maglev uses the frequency windows to find the trip's scheduled span. The trip runs from the start of each window until one run after the end of that window. The template stop times give only the length of one run. Java does not use the windows here. It compares the query time with the template stop times on the service date. [Source: [`AbstractBlockLocationServiceImpl.java#L375–L385`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/AbstractBlockLocationServiceImpl.java#L375-L385)] Thus Java can give a status when no window is open, and can give no status during a window. Maglev gives a status only when a run of the trip can be in progress.

**Standardized stop records (SD-STOP-01 / SD-STOP-02).**

Schedule, status, and parent-stop references follow [[Stop-Records]], including raw-entity-ID fallback for missing/empty codes and full parent-station references when references are enabled. Empty-code fallback matches Java; preserving non-empty codes verbatim instead of trimming and returning full parent records are deliberate shared deviations. See the shared page for citations, rationale, and client impact. This is the intended contract, not implementation coverage.

**`lastUpdateTime` and `lastLocationUpdateTime` emit `0` rather than being absent when no real-time update has been received.**

The legacy Java implementation omitted `status.lastUpdateTime` and `status.lastLocationUpdateTime` from the response when no real-time data had been received for the vehicle. Maglev emits `0` for both fields in that case.

The fields are carried on the shared `TripStatus` struct, which is reused across multiple endpoints. Adding per-endpoint omission logic to a shared struct would require either endpoint-specific wrapper types or a custom marshaler — complexity that is not warranted given that `0` is an unambiguous sentinel and no known client treats absence and `0` differently for these fields.

---

**Situation IDs use idempotent agency-prefixing, not Java's unconditional prefixing.**

In Java, `GtfsRealtimeSource.handleAlerts` prefixes every alert ID unconditionally by calling `createId(entity.getId())`, which always returns `new AgencyAndId(_agencyIds.get(0), id)` without inspecting the raw ID first. [Source: [`GtfsRealtimeSource.java#L1064-L1065`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L1064-L1065), [`#L1176-L1177`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L1176-L1177)]

Maglev's `situationID()` (`internal/restapi/reference_utils.go`) instead skips prefixing when the raw alert ID already starts with `"{agencyID}_"`. This is deliberate (PR #1313): some GTFS-RT feeds — Puget Sound among them — already export alert IDs in prefixed form (`1_92239`); prefixing unconditionally would double-prefix them to `1_1_92239`, which resolves against nothing any client has seen from upstream OBA for that alert.

Known edge case: a raw alert ID that happens to be shaped like `{agencyID}_{x}` for reasons unrelated to Maglev's prefixing is left unprefixed when it should have been prefixed.

If this is reconsidered in the future, the fallback is Java's unconditional prefixing — accepting the double-prefix regression on feeds that already export prefixed IDs.

---

**Situation ID's agency prefix is chosen from the alert's own informed entity, not the feed's first configured agency.**

In Java, `createId` always prefixes an alert ID using the feed's first configured agency — `_agencyIds.get(0)` — regardless of which agency the alert's own `informed_entity` list names. [Source: [`GtfsRealtimeSource.java#L1176-L1177`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L1176-L1177)]

Maglev's `agencyIDForAlert()` (`internal/restapi/reference_utils.go`) instead prefers the alert's own `InformedEntities[].AgencyID` over whichever agency the caller's lookup path resolved (PR #1313). This avoids a problem Java's approach doesn't guard against: the same alert can be reached two different ways within a single response — e.g. via a route belonging to agency A and a stop belonging to agency B — and scoping the ID to whichever lookup path found it first would publish that alert under two different `situationId` values in the same response.

This is invisible on any GTFS-RT feed configured with a single `agency-ids` entry, since the alert's own informed-entity agency and the feed's first configured agency are then the same value — the only configuration verified live for PR #1313. On a `gtfs-rt-feeds` entry configured with multiple `agency-ids`, an alert whose `informed_entity.agency_id` differs from that feed's first configured agency gets a different ID prefix than Java produces for the same alert.

If this is reconsidered in the future, the fallback is Java's behaviour — always prefix using the feed's first configured agency — which reintroduces the two-IDs-for-one-alert problem on cross-agency lookups that this deviation exists to avoid.

**Malformed `includeTrip`, `includeSchedule` or `includeStatus`, and loosely formatted `serviceDate` or `time`, return HTTP 400, checked before the trip lookup (deviates from legacy).**

Legacy binds these parameters to primitive `boolean` setters ([`TripDetailsAction.java#L88–L98`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/where/TripDetailsAction.java#L88)). Struts converts them with `Boolean.valueOf`, which never fails: `true` in any letter case means true, and every other value (`abc`, `1`, `yes`) means false. So legacy never records a field error for these parameters. Legacy does check field errors before looking up the trip ([`TripDetailsAction.java#L105–L106`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/where/TripDetailsAction.java#L105)), but only a `serviceDate` or `time` its converter can't parse at all fails that check, such as `serviceDate=invalid` or a negative epoch. That date parsing is lenient: it rolls out-of-range fields over (`2025-13-45` becomes 2026-02-14), ignores trailing text (`2026-09-27junk`), and accepts single-digit months and days (`2026-9-7`).

Maglev parses `serviceDate` and `time` against exact layouts (`2006-01-02` and `2006-01-02_15-04-05`, or epoch milliseconds) and returns HTTP 400 for every loosely formatted value above. It does not yet reject negative epochs, which legacy does; that is a defect, not a decision, and is tracked in [#1499](https://github.com/OneBusAway/maglev/issues/1499).

Maglev parses the three booleans with `utils.ParseBoolParam` (`internal/utils/api.go`). It accepts only case-insensitive `true`/`false` for non-empty values, rejecting other spellings (including `1`, `0`, `t`, and `f`) with HTTP 400 and the field error `must be a boolean value (true/false)`. [PR #1511](https://github.com/OneBusAway/maglev/pull/1511) makes supplied empty values false while omission retains the endpoint default; see [[Boolean-Query-Parameters]]. Since [PR #1489](https://github.com/OneBusAway/maglev/pull/1489), every query parameter is checked before the trip lookup, so a malformed value returns 400 even for an unknown trip ID, where legacy returns 404.

This follows Maglev's policy of rejecting malformed input rather than reproducing legacy's lenient parsing: silently reading a typo such as `includeStatus=ture` as `false`, or `2025-13-45` as a date in February, hides the caller's mistake. Maglev rejects Go's extra boolean spellings rather than accepting them as true or false. Applying the strict-validation policy consistently across endpoints is tracked in [#1499](https://github.com/OneBusAway/maglev/issues/1499).

---

**A trip's live vehicle takes precedence over a retained one (deviates from legacy).**

When a vehicle drops out of its GTFS-RT feed, Maglev keeps it for up to 15 minutes. If another vehicle, in the same feed or any other configured feed, reports the trip during that window, Maglev releases the retained vehicle's trip, so the trip resolves to the live vehicle regardless of feed order. The released vehicle stays listed without a trip until it expires. Legacy keeps every vehicle on a block instance with no ranking: both stay attached until the old record ages out, arrivals list the trip once per vehicle, and trip-details takes the first entry (`TripStatusBeanServiceImpl.java#L141-L155`, "Be smarter here?"). Introduced in PR #1587 (same feed) and PR #1611 (across feeds).

## Open Questions

Vehicle namespace validation, unattributed fallback, and preservation of selected identities still require the implementation/spec reconciliation tracked in [[Vehicle-Agency-Resolution]]. These are not approved deviations.

---

## Request Parameters

Boolean flags retain their listed defaults only when omitted. Supplied empty values (`?flag=` or bare `?flag`) mean false in Java and in Maglev PR #1511; malformed non-empty values differ between implementations. See [[Boolean-Query-Parameters]] and [Implementation Decisions](#implementation-decisions).

```json
{
  "type": "object",
  "properties": {
    "id": {
      "type": "string"
    },
    "serviceDate": {
      "type": "string"
    },
    "time": {
      "type": "string"
    },
    "vehicleId": {
      "type": "string"
    },
    "includeTrip": {
      "type": "boolean",
      "default": true
    },
    "includeSchedule": {
      "type": "boolean",
      "default": true
    },
    "includeStatus": {
      "type": "boolean",
      "default": true
    },
    "includeReferences": {
      "type": "boolean",
      "default": true
    },
    "key": {
      "type": "string"
    }
  },
  "required": ["id", "key"]
}
```

**`id`** — The trip to retrieve, as a combined `{agencyId}_{entityId}` string. Encoded directly in the URL path: `/api/where/trip-details/{id}.json`. The agency ID is everything before the first underscore; the entity ID is everything after it (and may itself contain underscores).

**`serviceDate`** — Restricts the lookup to a specific operating service date. Accepts either a Unix millisecond timestamp (an integer string, e.g., `1778310000000`) or a calendar date in `yyyy-MM-dd` form. When omitted, all service dates on which the trip is currently active are considered, and the first matching instance is returned. Providing this parameter is necessary to disambiguate trips that run on multiple service dates simultaneously (e.g., late-night trips straddling midnight).

**`time`** — The reference time used to compute the real-time status section and to evaluate which service alerts are currently active. Accepts a Unix millisecond timestamp or a datetime string in `yyyy-MM-dd_HH-mm-ss` format. Defaults to the server's current time. Has no effect on whether the trip is found; it only influences the content of `status` and `situationIds`.

**`vehicleId`** — Filters the result to a specific vehicle. Pass the opaque ID returned by the API unchanged; it conventionally has `{agencyId}_{entityId}` form, but the prefix need not be the trip's agency. See [[Vehicle-Identifiers]]. When omitted, any vehicle serving the trip's block is considered. When supplied, it filters block locations by the full namespaced identity, not by raw vehicle ID alone. No matching location leaves `status` absent but does not by itself prevent HTTP 200 with the trip's schedule; see Extension 2c.

**`includeTrip`** — When `true` (the default), the full trip record is included in `references.trips`. Set to `false` to suppress it and reduce response size when only the schedule or status is needed.

**`includeSchedule`** — When `true` (the default), the `schedule` block is included in the entry. Set to `false` to omit all stop time data.

**`includeStatus`** — When `true` (the default), the `status` block is included in the entry when the trip has a real-time or schedule-derived position at the query time. Set to `false` to omit it.

**`includeReferences`** — When `true` (the default), the response includes a fully populated `references` object. When `false`, the object is present but all its collections are empty, reducing response size for callers that already have the referenced entities cached.

**`key`** — API authentication key. Required on every request.

---

## Response Structure

Maglev stop references follow [[Stop-Records]], including code fallback and full parent records; see [Implementation Decisions](#implementation-decisions). Trip selection and schedule/status flags remain endpoint-specific.

### Envelope

```json
{
  "type": "object",
  "properties": {
    "code": { "type": "integer" },
    "currentTime": { "type": "integer", "description": "Unix ms" },
    "text": { "type": "string" },
    "version": { "type": "integer" },
    "data": {
      "type": "object",
      "properties": {
        "entry": { "type": "object" },
        "references": { "type": "object" }
      }
    }
  }
}
```

**`code`** — HTTP status code mirrored in the body (`200`, `400`, `401`, `404`).

**`currentTime`** — Server wall-clock time at the moment the response was generated, as Unix milliseconds.

**`text`** — Human-readable status message (e.g., `"OK"`, `"resource not found"`).

**`version`** — API version number. Always `2` for responses to requests handled by this endpoint.

**`data.entry`** — The trip details object; see below.

**`data.references`** — Shared entity objects (agencies, routes, trips, stops, situations) keyed by the IDs that appear in the entry. Situation references are included only for explicit `situationIds` values; see [[Situation-References]]. Absent when `includeReferences=false`.

---

### data.entry

```json
{
  "type": "object",
  "properties": {
    "tripId": { "type": "string" },
    "serviceDate": { "type": "integer", "description": "Unix ms" },
    "frequency": { "type": "object" },
    "schedule": { "type": "object" },
    "status": { "type": "object" },
    "situationIds": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

**`data.entry.tripId`** — The combined `{agencyId}_{entityId}` identifier of the requested trip.

**`data.entry.serviceDate`** — The Unix millisecond timestamp of midnight on the service date for which this trip instance was resolved. Use this value when constructing subsequent requests that require a service date for disambiguation.

**`data.entry.frequency`** — Present only for frequency-based (headway-operated) trips. See the `frequency` schema below.

**`data.entry.schedule`** — The trip's full stop-time sequence. Absent when `includeSchedule=false`.

**`data.entry.status`** — The vehicle's current real-time or schedule-derived status. Absent when `includeStatus=false` or no block location is available, including when an explicit `vehicleId` matches none of the block's locations (Extension 2c). Without a vehicle filter, Java may provide a schedule-derived block location; Maglev's narrower status-availability rule is described in [Implementation Decisions](#implementation-decisions).

**`data.entry.situationIds`** — Combined IDs of service alerts currently applicable to this trip. Full alert records are in `references.situations`. May be an empty array. See [[Situation-References]] for the shared dereferencing and ID-formation rules. The ID prefixing used here deviates from Java in two ways — see [Implementation Decisions](#implementation-decisions).

---

### data.entry.schedule

```json
{
  "type": "object",
  "properties": {
    "timeZone": { "type": "string" },
    "stopTimes": {
      "type": "array",
      "items": { "type": "object" }
    },
    "previousTripId": { "type": "string" },
    "nextTripId": { "type": "string" },
    "frequency": { "type": "object" }
  }
}
```

**`data.entry.schedule.timeZone`** — The IANA timezone identifier for the trip's agency (e.g., `"America/Los_Angeles"`). Use this to convert the stop-time offsets into wall-clock times.

**`data.entry.schedule.stopTimes`** — Ordered list of stop visits; see `stopTimes[]` below.

**`data.entry.schedule.previousTripId`** — Combined trip ID of the trip that immediately precedes this one in the block — i.e., the trip the vehicle was operating before pulling into the first stop of this trip. Absent if this trip is the first in its block. The referenced trip record is included in `references.trips`.

**`data.entry.schedule.nextTripId`** — Combined trip ID of the trip that immediately follows this one in the block. Absent if this trip is the last in its block. The referenced trip record is included in `references.trips`.

**`data.entry.schedule.frequency`** — Present for frequency-based trips where the schedule section inherits a frequency window. See the `frequency` schema below.

---

### data.entry.schedule.stopTimes[]

```json
{
  "type": "object",
  "properties": {
    "stopId": { "type": "string" },
    "arrivalTime": { "type": "integer" },
    "departureTime": { "type": "integer" },
    "distanceAlongTrip": { "type": "number" },
    "stopHeadsign": { "type": "string" },
    "historicalOccupancy": { "type": "string" }
  }
}
```

**`data.entry.schedule.stopTimes[].stopId`** — Combined `{agencyId}_{entityId}` identifier for the stop. The full stop record is in `references.stops`.

**`data.entry.schedule.stopTimes[].arrivalTime`** — Scheduled arrival time at this stop, expressed as seconds elapsed since midnight of the service date (i.e., `data.entry.serviceDate / 1000`). Values greater than 86 400 are valid for trips that run past midnight.

**`data.entry.schedule.stopTimes[].departureTime`** — Scheduled departure time, same semantics as `arrivalTime`.

**`data.entry.schedule.stopTimes[].distanceAlongTrip`** — Cumulative distance in metres from the first stop of the trip to this stop, as derived from the shape geometry.

**`data.entry.schedule.stopTimes[].stopHeadsign`** — A stop-level destination override for the vehicle's front sign at this specific stop, when the operator has defined one. Empty string if no override is set.

**`data.entry.schedule.stopTimes[].historicalOccupancy`** — The typical occupancy level at this stop on this trip based on historical ridership data, expressed as an occupancy category string (e.g., `"MANY_SEATS_AVAILABLE"`, `"FULL"`). Empty string when no historical data is available.

---

### data.entry.status

```json
{
  "type": "object",
  "properties": {
    "activeTripId": { "type": "string" },
    "blockTripSequence": { "type": "integer" },
    "serviceDate": { "type": "integer", "description": "Unix ms" },
    "frequency": { "type": "object" },
    "scheduledDistanceAlongTrip": { "type": "number" },
    "totalDistanceAlongTrip": { "type": "number" },
    "distanceAlongTrip": { "type": "number" },
    "position": {
      "type": "object",
      "properties": {
        "lat": { "type": "number" },
        "lon": { "type": "number" }
      }
    },
    "orientation": { "type": "number" },
    "closestStop": { "type": "string" },
    "closestStopTimeOffset": { "type": "integer" },
    "nextStop": { "type": "string" },
    "nextStopTimeOffset": { "type": "integer" },
    "phase": { "type": "string" },
    "status": { "type": "string" },
    "predicted": { "type": "boolean" },
    "lastUpdateTime": { "type": "integer", "description": "Unix ms" },
    "lastLocationUpdateTime": { "type": "integer", "description": "Unix ms" },
    "lastKnownLocation": {
      "type": "object",
      "properties": {
        "lat": { "type": "number" },
        "lon": { "type": "number" }
      }
    },
    "lastKnownDistanceAlongTrip": { "type": "number" },
    "lastKnownOrientation": { "type": "number" },
    "scheduleDeviation": { "type": "integer" },
    "vehicleId": { "type": "string" },
    "occupancyStatus": { "type": "string" },
    "occupancyCount": { "type": "integer" },
    "occupancyCapacity": { "type": "integer" },
    "vehicleFeatures": {
      "type": "array",
      "items": { "type": "string" }
    },
    "situationIds": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

**`data.entry.status.activeTripId`** — Combined trip ID of the trip the vehicle is currently executing. This matches the queried trip ID in normal operation, but will differ when the vehicle has advanced to the next trip in its block (interlining). The trip record is in `references.trips`.

**`data.entry.status.blockTripSequence`** — Zero-based position of the active trip within the block's ordered trip list.

**`data.entry.status.serviceDate`** — Unix milliseconds of midnight on the operating service date, matching `data.entry.serviceDate`.

**`data.entry.status.frequency`** — Frequency window if the active trip is headway-operated. See the `frequency` schema below.

**`data.entry.status.scheduledDistanceAlongTrip`** — How far the vehicle should have travelled along the active trip at the query time, in metres, based on the static schedule.

**`data.entry.status.totalDistanceAlongTrip`** — The total length of the active trip from first stop to last stop, in metres.

**`data.entry.status.distanceAlongTrip`** — How far the vehicle has actually travelled along the active trip, in metres. Present when the underlying real-time feed supplies it; may be extrapolated from the last known position.

**`data.entry.status.position`** — Current estimated lat/lon of the vehicle. Derived from real-time GPS when `predicted` is `true`; otherwise extrapolated from the schedule.

**`data.entry.status.orientation`** — Vehicle heading in degrees, where 0° is east, 90° is north, 180° is west, and 270° is south.

**`data.entry.status.closestStop`** — Combined stop ID of the stop nearest the vehicle's current position among the active trip's stops. The stop record is in `references.stops`.

**`data.entry.status.closestStopTimeOffset`** — Seconds between the vehicle's current position and the scheduled time at `closestStop`. Positive means the stop has not yet been reached; negative means it has already been passed.

**`data.entry.status.nextStop`** — Combined stop ID of the next stop the vehicle will serve. Absent after the vehicle has passed the last stop. The stop record is in `references.stops`.

**`data.entry.status.nextStopTimeOffset`** — Seconds until the vehicle reaches `nextStop` based on the schedule.

**`data.entry.status.phase`** — The vehicle's current phase in its block execution. Values include `in_progress` (serving a trip), `layover_before` / `layover_during` / `layover_after` (waiting at a terminal), `deadhead_before` / `deadhead_during` / `deadhead_after` (non-revenue travel), and `at_base` (at a depot).

**`data.entry.status.status`** — A status modifier. `"default"` under normal operation; `"CANCELED"` when the trip has been cancelled in real time. Java can inherit cancellation from the first update in the shared vehicle record. Maglev's intended contract instead resolves cancellation for `status.activeTripId`, not another trip sharing the block; see [Implementation Decisions](#implementation-decisions).

**`data.entry.status.predicted`** — `true` if the position and schedule deviation are derived from real-time GPS data; `false` if they are computed from the static timetable.

**`data.entry.status.lastUpdateTime`** — Unix millisecond timestamp of the most recent real-time message received from the vehicle (position, status, or any other update). Absent if no updates have ever been received (Maglev emits `0` — see [Implementation Decisions](#implementation-decisions)).

**`data.entry.status.lastLocationUpdateTime`** — Unix millisecond timestamp of the most recent real-time message that contained a location fix. Absent if no location updates have been received (Maglev emits `0` — see [Implementation Decisions](#implementation-decisions)).

**`data.entry.status.lastKnownLocation`** — The last GPS-confirmed position of the vehicle, without extrapolation. May lag behind `position` when the system has extrapolated forward.

**`data.entry.status.lastKnownDistanceAlongTrip`** — The distance along the active trip reported in the most recent real-time location update, in metres.

**`data.entry.status.lastKnownOrientation`** — The heading reported in the most recent real-time location update, in degrees.

**`data.entry.status.scheduleDeviation`** — How many seconds behind (positive) or ahead (negative) of schedule the vehicle is at the query time. Zero when `predicted` is `false`.

**`data.entry.status.vehicleId`** — Opaque identifier of the vehicle currently assigned to this block, following [[Vehicle-Identifiers]]; the prefix need not be the trip's agency. Absent when no vehicle is assigned.

**`data.entry.status.occupancyStatus`** — Current passenger load as a GTFS-RT occupancy category string (e.g., `"EMPTY"`, `"MANY_SEATS_AVAILABLE"`, `"STANDING_ROOM_ONLY"`, `"FULL"`). Empty string when no real-time occupancy data is available.

**`data.entry.status.occupancyCount`** — Raw passenger count reported by the vehicle's automatic passenger counter. `-1` when unavailable.

**`data.entry.status.occupancyCapacity`** — Reported vehicle capacity in passengers. `-1` when unavailable.

**`data.entry.status.vehicleFeatures`** — List of feature strings describing the vehicle (agency-defined; may be empty).

**`data.entry.status.situationIds`** — Combined IDs of service alerts applicable to the vehicle's current journey. Full records are in `references.situations`; see [[Situation-References]] for the shared dereferencing and ID-formation rules. The ID prefixing used here deviates from Java in two ways — see [Implementation Decisions](#implementation-decisions).

---

### data.entry.frequency (also data.entry.schedule.frequency, data.entry.status.frequency)

```json
{
  "type": "object",
  "properties": {
    "startTime": { "type": "integer", "description": "Unix ms" },
    "endTime": { "type": "integer", "description": "Unix ms" },
    "headway": { "type": "integer" },
    "exactTimes": { "type": "integer" }
  }
}
```

**`frequency.startTime`** — Unix millisecond timestamp of the start of the frequency window on this service date.

**`frequency.endTime`** — Unix millisecond timestamp of the end of the frequency window on this service date.

**`frequency.headway`** — Target interval between successive departures, in seconds.

**`frequency.exactTimes`** — `0` for headway-based service (departures are approximately every `headway` seconds, not at fixed times); `1` for schedule-based service (exact departure times are derived by repeating the trip at multiples of `headway` from `startTime`).

---

### references.trips[]

```json
{
  "type": "object",
  "properties": {
    "id": { "type": "string" },
    "routeId": { "type": "string" },
    "routeShortName": { "type": "string" },
    "tripShortName": { "type": "string" },
    "tripHeadsign": { "type": "string" },
    "serviceId": { "type": "string" },
    "shapeId": { "type": "string" },
    "directionId": { "type": "string" },
    "blockId": { "type": "string" },
    "timeZone": { "type": "string" },
    "peakOffpeak": { "type": "integer" }
  }
}
```

**`references.trips[].id`** — Combined `{agencyId}_{entityId}` trip identifier.

**`references.trips[].routeId`** — Combined ID of the route this trip belongs to.

**`references.trips[].routeShortName`** — Short route name for this specific trip, when it differs from the route-level default (e.g., a branch variation). Empty string if not set.

**`references.trips[].tripShortName`** — A short name for the trip (e.g., a train number). Empty string if not set.

**`references.trips[].tripHeadsign`** — The destination text shown on the vehicle's front display for this trip.

**`references.trips[].serviceId`** — The service calendar ID that determines on which dates this trip runs.

**`references.trips[].shapeId`** — Combined ID of the geographic shape the vehicle follows. Use the `shape` endpoint to retrieve the encoded polyline.

**`references.trips[].directionId`** — `"0"` for outbound, `"1"` for inbound; the agency defines which direction each value represents.

**`references.trips[].blockId`** — Combined ID of the block this trip belongs to. All trips in the same block are operated by the same vehicle on the same service day.

**`references.trips[].timeZone`** — A per-trip timezone override. Empty string in most feeds, which inherit the agency timezone.

**`references.trips[].peakOffpeak`** — Indicates whether the trip operates during peak hours. `1` for peak, `0` for off-peak or unspecified.
