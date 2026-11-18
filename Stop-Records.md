# Shared Stop Records

## Scope

This page defines intended Maglev stop-record behavior across every supported OBA endpoint that returns a stop object, whether in `data.entry`, `data.list`, or `data.references.stops`. It is a normative contract, not a record of which handlers currently implement it or which PR completes it.

Applicable endpoint pages include [[stop]], [[stops-for-agency]], [[stops-for-location]], [[stops-for-route]], [[search-stop]], [[schedule-for-stop]], [[schedule-for-route]], [[arrival-and-departure-for-stop]], [[arrivals-and-departures-for-stop]], [[trip-details]], [[trip-for-vehicle]], [[trips-for-route]], [[trips-for-location]], and [[vehicles-for-agency]]. ID-only responses do not contain stop records. The retiring `block` endpoint is outside this scope.

## Shared contract

### Stop code

Every returned stop record includes `code` as a string:

- Preserve a supplied, non-empty GTFS `stop_code` unchanged.
- If the code is missing, null, or the empty string, use the raw stop entity ID instead.
- Use the entity ID, not the agency-prefixed combined ID: a stop with `id: "25_S1"` and no code has `code: "S1"`.
- Apply the same rule to primary records, queried-stop references, nearby stops, schedule/status references, and parent-station references. A valid stop with a non-empty entity ID must not have `code: ""` solely because the feed omits its code.

This is response construction, not a change to stop identity. A fallback code need not appear on physical signage. It does not imply that the fallback ID is indexed or searchable as a stop code; endpoint-specific search rules remain separate.

### Route order

A stop's `routeIds` lists its routes ordered by route name: the short name, or the long name when the route has no short name, compared in natural order, so digit runs compare as numbers (`2` before `10`). Ties keep a fixed order; see SD-STOP-03. The rule is the same in every response position, including references and parent stations, and applies after any endpoint-specific route filtering.

### Full records and parent stations

A stop has the same field semantics whether it is a primary result or a reference. Reference records are full stop records, not reduced copies with different code/default rules. In particular, parent-station records include their own serving-route and static-route lists, even when those lists are empty.

When a returned stop has a parent station, its `parent` field identifies that station. When references are enabled, that ID resolves to a full record in `references.stops`; parent records follow the same shared rules. When no parent exists, `parent` is the empty string. Endpoint-specific suppression of references still applies; this rule does not populate references when they are disabled.

Endpoint pages retain their rules for which stops are selected, agency namespace resolution, route membership/time filtering, reference inclusion, and the ordering of the stops themselves. Direction inference remains specified by [[Stop-Direction-Calculation]]. Standardized field construction must not accidentally change those endpoint-specific rules. The contract does not require a particular Go helper or database representation, but separate builders must not produce different stop-code semantics.

## Legacy Java behavior

Java's [`StopBeanServiceImpl.fillStopBean`](https://github.com/OneBusAway/onebusaway-application-modules/blob/fed9494e4b3ff345efabcd17b9b21fbf2a9dab7e/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/StopBeanServiceImpl.java#L192-L203) obtains `code` through `StringLibrary.getBestName(narrative.getCode(), stop.getId().getId())`. [`StringLibrary.getBestName`](https://github.com/OneBusAway/onebusaway-application-modules/blob/fed9494e4b3ff345efabcd17b9b21fbf2a9dab7e/onebusaway-core/src/main/java/org/onebusaway/utility/text/StringLibrary.java#L20-L28) skips null candidates, trims each candidate, and returns the first non-empty result. Missing and empty codes therefore fall back to the raw entity ID. That fallback is legacy behavior, not a Maglev deviation.

Every stop bean gets its routes from [`StopBeanServiceImpl.fillRoutesForStopBean`](https://github.com/OneBusAway/onebusaway-application-modules/blob/fed9494e4b3ff345efabcd17b9b21fbf2a9dab7e/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/StopBeanServiceImpl.java#L162-L180), which sorts them with [`RouteBeanComparator`](https://github.com/OneBusAway/onebusaway-application-modules/blob/fed9494e4b3ff345efabcd17b9b21fbf2a9dab7e/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/StopBeanServiceImpl.java#L206-L217): `NaturalStringOrder.compareNatural` on the short name, or the long name when the short name is null. The stop, stops-for-* and search endpoints all build stops through this method, so the order is the same everywhere. Routes with equal names keep the iteration order of the route-collection set they came from, which Java does not define.

[`BeanFactoryV2.getStop`](https://github.com/OneBusAway/onebusaway-application-modules/blob/fed9494e4b3ff345efabcd17b9b21fbf2a9dab7e/onebusaway-api-core/src/main/java/org/onebusaway/api/model/transit/BeanFactoryV2.java#L461-L505) copies the stop code into the V2 record and adds route references. For a parent station it constructs a reduced reference containing scalar fields but does not populate the parent's `routeIds` or `staticRouteIds`. Maglev intentionally differs for parent records; see Implementation Decisions.

## Implementation Decisions

### SD-STOP-01 — Full, standardized stop records in all response positions

Maglev uses the shared contract above for all primary and reference stop records, including parent stations. Unlike Java's reduced parent reference, a Maglev parent reference includes its own route lists and follows the same field-construction rules as other stops. This generalizes the full-parent-record decision already documented in [[stops-for-agency]] rather than creating endpoint-specific exceptions.

Rationale: clients should not have to interpret the same stop differently depending on which endpoint or response position supplied it. Resolving `parent` to a full record also avoids dangling parent IDs when references are enabled.

Client impact: fuller parent records can add route associations and related reference objects; existing fields and types remain compatible. Empty-code fallback changes displayed values but not string decoding. The inspected Wayfinder/JS SDK, iOS, and Android consumers accept string codes; no decoding incompatibility was identified. These are observable value/content changes, not a claim that every client is unaffected.

If reconsidered, reduced parent references would need an explicit exception here and on the affected endpoint pages; incidental differences between handlers are not the contract.

### SD-STOP-02 — Preserve non-empty feed codes rather than Java's trimming

Maglev preserves a non-empty supplied code verbatim. Java trims it before deciding whether to use it. Consequently, a code such as `" S1 "` remains `" S1 "` in Maglev rather than becoming `"S1"`; a whitespace-only but non-empty code is preserved rather than triggering fallback. Missing, null, and zero-length codes still fall back in both implementations.

Rationale: the common rule preserves published non-empty feed values and confines fallback to absent/empty codes, without silently rewriting identifiers. Trade-off: unusual whitespace-bearing feed values differ from Java and may display poorly. If this choice is reconsidered, adopt Java-compatible trimming as a coordinated change to this shared contract, not an endpoint-specific workaround.

### SD-STOP-03: Fixed tie-break for routes with the same name

Maglev orders `routeIds` by name like Java, then breaks ties by agency ID and then route ID. Java leaves tied routes in set iteration order, which is unspecified.

Rationale: the same request should return the same order every time, and a deterministic order makes responses comparable across servers. Trade-off: for two routes that share a name, Maglev's order can differ from a given Java server's. Only the relative order of same-named routes is affected.
