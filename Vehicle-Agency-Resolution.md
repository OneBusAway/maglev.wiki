# Vehicle Agency Resolution

Shared rules for attributing realtime vehicles, resolving vehicle IDs, selecting vehicles for trips, and preserving their identities in responses. Applies to [[trip-for-vehicle]], [[trip-details]], [[arrival-and-departure-for-stop]], [[vehicles-for-agency]], and [[vehicle-positions-for-agency]]. Arrivals and other trip-status responses use the same identity rules.

[[Vehicle-Identifiers]] covers ID syntax, producer namespaces, anonymous trip-update placeholders, and client round-tripping. This page covers how those identities are resolved, not a new ID format.

## Status and scope

Java behavior is the default contract unless an explicitly documented Maglev decision overrides it. A difference observed in Maglev code is not evidence of an approved deviation. The implementation gaps below are not additional Implementation Decisions, and this page does not approve the unattributed lookup fallback.

Java citations are pinned to `095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a`, matching the endpoint specs. They were verified by source inspection, not a new live-server replay.

## Terms

- **Vehicle namespace:** the first component of an OBA `AgencyAndId`. It conventionally identifies an agency, but a producer-supplied combined ID can carry a different namespace.
- **Ingestion attribution:** the agency assigned to an incoming vehicle for internal indexing or per-agency export. This is not necessarily identical to its producer-supplied namespace.
- **Trip/route agency:** the agency of the scheduled trip's route. It must not automatically replace an already-established vehicle namespace.
- **Unattributed vehicle:** a Maglev record for which ingestion found no agency. This is not a wildcard identity in Java.

## Legacy Java behavior

### 1. Establishing a tracked vehicle's identity

For a matched block update, Java sets the record's block ID from the matched block. If a named vehicle ID parses as a combined ID, Java preserves it. Otherwise it qualifies the raw ID with the matched block's agency. If no vehicle ID is available, it uses the qualified block ID. See [[Vehicle-Identifiers]] for examples and producer-namespace caveats.

Sources: [`GtfsRealtimeTripLibrary.java#L531-L558`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L531-L558), [`#L591-L600`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L591-L600).

This is distinct from Java's raw-position cache: `GtfsRealtimeSource.cacheVehicleLocations` keys raw positions using the source's first configured agency plus the supplied vehicle ID. Do not generalize the block-derived namespace rule to every Java vehicle store, or infer that a cached raw position necessarily has a matched block. Maglev's separately documented ingestion/export attribution differs; see [Implementation Decisions](#implementation-decisions).

Source: [`GtfsRealtimeSource.java#L656-L668`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L656-L668).

### 2. Resolving an explicit vehicle ID

The full namespaced vehicle ID is the lookup key. Java's tracked-vehicle cache performs an exact `AgencyAndId` lookup and returns no record on a miss. The historical database path uses the same full ID. Neither retries with an empty namespace or searches other agencies for the same raw ID.

Sources: [`VehicleLocationRecordCacheImpl.java#L129-L135`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/VehicleLocationRecordCacheImpl.java#L129-L135), [`BlockLocationServiceImpl.java#L755-L780`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/BlockLocationServiceImpl.java#L755-L780), [`BlockLocationRecordDaoImpl.hibernate.xml#L24-L26`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/resources/org/onebusaway/transit_data_federation/impl/realtime/BlockLocationRecordDaoImpl.hibernate.xml#L24-L26).

Consequences for an explicit lookup:

| Available tracked identities | Requested identity | Identity result |
|---|---|---|
| `A_1234`, `B_1234` | `A_1234` | Only A's identity is eligible. |
| `B_1234` | `A_1234` | No match; B is not a fallback. |
| No `A_1234`; Maglev retains an unattributed raw `1234` | `A_1234` | Java has no corresponding empty-agency retry. |

This table concerns identity, not freshness or trip/block availability. It does not prescribe a universal HTTP response: [[trip-for-vehicle]] requires a tracked block/active trip, while a vehicle filter on another endpoint has that endpoint's own no-match and schedule behavior. In particular, absence of a matching vehicle must not by itself be interpreted as absence of the requested scheduled trip or arrival. For an otherwise eligible block instance, [[trip-details]] returns HTTP 200 with trip/schedule data according to the inclusion flags and no `status` (Extension 2c); [[arrival-and-departure-for-stop]] can return the scheduled arrival without vehicle-derived data (Extensions 4a and 6b). A vehicle under the wrong namespace is a no-match, not a reason on its own to return 404.

A vehicle namespace need not equal the requested trip's agency: existing producer-qualified IDs are preserved. Validate the vehicle's association with the requested trip/block rather than imposing namespace equality solely because an ID conventionally begins with an agency. See [[Vehicle-Identifiers]].

### 3. Selecting a vehicle through a trip or block

With no explicit vehicle filter, Java considers the block's locations. With a filter, it compares the complete vehicle identity to each location's vehicle ID. Interlining can make the active trip differ from the requested trip; that does not change the vehicle identity. Multiple matching locations and scheduled fallback remain endpoint-specific. Maglev's existing live-versus-retained selection decision remains documented in [[trip-details]] § Implementation Decisions.

Source: [`BlockStatusServiceImpl.java#L277-L310`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/blocks/BlockStatusServiceImpl.java#L277-L310).

For trip-for-vehicle, Java builds the trip response from the block location resolved for that vehicle. A subsequent trip-only lookup must not silently substitute a different vehicle when constructing its status.

Source: [`TripStatusBeanServiceImpl.java#L210-L218`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L210-L218).

### 4. Returning a vehicle identity

Java's trip status serializes the selected block location's vehicle ID. It does not replace that namespace with the caller's trip or route agency. Clients preserve and return the opaque value unchanged, as specified in [[Vehicle-Identifiers]]. GTFS-RT export prefix removal and list membership are separate endpoint rules; an export's bare `vehicle.id` is not itself an OBA REST lookup ID.

Source: [`TripStatusBeanServiceImpl.java#L362-L364`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/TripStatusBeanServiceImpl.java#L362-L364).

## Implementation Decisions

### Existing ingestion attribution for per-agency GTFS-RT export (PRs #1636 and #1637)

This consolidates the decision previously documented in [[vehicle-positions-for-agency]]; it does not extend that decision to arbitrary-prefix REST lookups or resolve the separate [[vehicles-for-agency]] trip-less inclusion question.

Maglev attributes each ingested vehicle to exactly one agency in this order:

1. The agency of the reported `route_id`, when known; otherwise the agency of the static trip's route when `trip_id` resolves.
2. Otherwise, the first entry in the feed's configured `agency-ids`.
3. Otherwise, leave the vehicle unattributed; it does not appear in a per-agency GTFS-RT export.

A missing or unknown reported route is filled from the static trip ([PR #1716](https://github.com/OneBusAway/maglev/pull/1716)). A known but conflicting route remains a separate issue ([#1729](https://github.com/OneBusAway/maglev/issues/1729)). Attribution is computed at ingestion and retained in derived indexes, rather than recalculated independently by each export request.

**Difference from Java:** Maglev's export attribution prefers the route's agency; Java's raw-position cache uses the source's first configured agency. Java's matched-block vehicle identity is a separate path, described above.

**Rationale and trade-off:** route attribution files a known vehicle under the agency operating its route. A trip-less vehicle with no resolvable route uses the first configured agency rather than appearing under every configured agency, avoiding duplicate vehicles for consumers that merge exports. That fallback can misattribute a vehicle from a multi-agency source when no stronger signal exists. Reconsidering it requires an explicit change to this decision, not independent handler-specific rules.

## Unresolved implementation gaps and decisions

The following observations come from [PR #2062](https://github.com/OneBusAway/maglev/pull/2062) at `cc491bc5ef8295a9a26ea28611a1f83f0b82e922`, inspected on 2026-11-20. They describe implementation coverage and review questions, not approved exceptions to the Java baseline:

- **Unattributed lookup fallback:** `GetVehicleByID(A, id)` retries `("", id)` after an exact miss. Java does not. No approval for that lookup deviation has been established. The existing export-attribution decision does not authorize it. Removing it would make previously tolerated arbitrary-prefix requests fail; retaining it requires an explicit deviation decision and rationale.
- **Selection and response consistency:** trip-for-vehicle resolves a vehicle but later builds status by trip ID; trip-details retains the explicitly selected vehicle but additionally requires its prefix to equal the trip agency; single-arrival lookup does not impose that same prefix check. Shared status construction and single-arrival response construction can prefix vehicle IDs with the caller's or route's agency instead of preserving a selected namespace. Concrete failures and endpoint-specific fixes require regression tests; these differences are not ratified by their presence in code.
- **List versus lookup attribution:** `VehiclesForAgencyID` selects through the agency's routes, whereas the protobuf export uses ingestion attribution. Existing endpoint decisions remain in force; neither path proves that every handler uses one consistent attribution policy.
- **Within-feed collisions:** ingestion attribution keyed only by raw vehicle ID can lose the distinction between same-ID vehicles of different agencies within one feed. PR #2062's agency-aware merged lookup addresses separate-feed collisions but does not recover attribution already lost during ingestion. A follow-up or explicit scope resolution is needed; this is not an intentional deviation.
- **Trip-less membership:** [[vehicles-for-agency]] discusses attributing a trip-less vehicle to all configured agencies if its deferred inclusion is revisited, while the export decision above uses only the first. That endpoint question remains unresolved; this page does not silently unify their membership rules.

## Conformance checks

Regression coverage should distinguish identity from endpoint result handling:

- Two feeds, two agencies, the same raw vehicle ID: explicit lookups must not select the other agency's vehicle.
- One multi-agency feed containing that same collision: verify attribution is preserved before building merged indexes.
- Exact and unattributed records with the same raw ID: an unrelated unattributed record must not replace a valid exact identity. A request with no exact identity tests the unresolved fallback separately.
- Multiple vehicles on a trip/block: an explicitly selected vehicle must remain the one supplying its response status.
- A producer-qualified vehicle namespace different from the trip agency: preserve the opaque ID and test round trips without inventing a new prefix.
- Unknown vehicle, missing attribution, trip-less vehicle, and interlining: assert each endpoint's documented outcome, not one shared 404 rule.

These are validation targets, not a claim that the current Maglev implementation passes them all.
