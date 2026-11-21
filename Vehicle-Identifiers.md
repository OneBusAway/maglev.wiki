# Vehicle Identifiers

Shared vehicle-ID rules for arrivals and trip-status responses, and for vehicle IDs supplied to [[trip-for-vehicle]], [[trip-details]], and [[arrival-and-departure-for-stop]].

For ingestion attribution, exact vehicle lookup, trip/block selection, and unresolved Maglev identity gaps, see [[Vehicle-Agency-Resolution]]. Formatting rules here do not authorize an unattributed lookup fallback.

## Background

A combined ID conventionally means `{agencyId}_{vehicleId}`: bus `1234` in agency `1` becomes `1_1234`. Vehicle IDs nevertheless need to be treated as **opaque strings** by clients: preserve returned IDs and pass them back unchanged. Their prefix does not necessarily identify the trip's owning agency.

A GTFS **trip** is one scheduled journey. A **block** groups trips intended to be operated consecutively by the same vehicle. A real-time producer can identify that planned work before a physical bus is assigned or reports a position. A producer-supplied name such as `block_37462_schedBasedVehicle` can therefore identify a schedule-based placeholder rather than a physical bus. Here, `block_` is part of the producer's identifier, not an agency prefix added by Maglev. This example is reported in [Maglev PR #1947](https://github.com/OneBusAway/maglev/pull/1947); it is not a required naming convention for feeds.

## Legacy Java behavior

When building a vehicle record, Java first tries to parse a supplied vehicle ID as an existing combined ID. It prepends the block's agency only if parsing throws `IllegalStateException`. The parser splits at the first underscore without checking that the prefix names a loaded transit agency. Thus `block_37462_schedBasedVehicle` is interpreted as namespace `block` plus entity `37462_schedBasedVehicle`, and serializes back unchanged. It is syntactically combined, but not necessarily qualified by the trip's actual agency.

Sources: [`GtfsRealtimeTripLibrary.java#L591-L600`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L591-L600), [`AgencyAndIdLibrary.java#L40-L52`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-util/src/main/java/org/onebusaway/util/AgencyAndIdLibrary.java#L40-L52).

Separately, when no vehicle ID is available, Java uses the qualified block ID as the record's vehicle ID. This anonymous-update fallback is not the same as a producer explicitly supplying an identifier beginning with `block_`. Source: [`GtfsRealtimeTripLibrary.java#L554-L559`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeTripLibrary.java#L554-L559).

### reserve Java-compatible trip-update vehicle IDs

For a vehicle known only from trip updates:

- Preserve an explicitly supplied vehicle ID containing an underscore, rather than adding another agency prefix.
- Qualify an explicitly supplied ID without an underscore using the trip's agency.
- When no vehicle is named, use the block ID qualified by the trip's agency, even if the block ID itself contains underscores.

Examples for agency `1`:

| Record input | Returned `vehicleId` |
|---|---|
| Named vehicle `1234` | `1_1234` |
| Named vehicle `block_37462_schedBasedVehicle` | `block_37462_schedBasedVehicle` |
| Anonymous update on block `501` | `1_501` |
| Anonymous update on block `block_501` | `1_block_501` |

The intended contract follows `responseVehicleID` in PR #1947. This decision does not change ID construction for vehicles reporting positions, guarantee that a placeholder appears in vehicle lists, or guarantee a successful lookup after its real-time record expires.

**Rationale and client impact:** adding a prefix to an ID Java preserves would change its identity and break correlations or round trips using the returned value. Clients must not add a prefix themselves or infer the trip's agency from the vehicle ID. Obtain agency information from the referenced trip and route instead. Client implementations have not been audited as part of this decision.

**Trade-off:** preserving arbitrary producer namespaces can produce IDs whose prefixes do not correspond to transit agencies; namespace collisions remain possible. This decision does not establish a new cross-feed uniqueness scheme. Reconsidering it would require a coordinated identity/lookup migration, not merely changing response formatting.
