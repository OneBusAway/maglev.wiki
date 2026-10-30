## Goal in Context

Report, per agency, how many blocks are active right now and how healthy the GTFS-RT feeds covering that agency are: how many records the last poll produced, how many trip and stop IDs resolved against the static schedule, and how long ago the feed last updated. Monitoring tools such as the OBA watchdog scrape this endpoint to alert on dead feeds and on static/real-time mismatches.

## Scope

OBA REST API — this endpoint only.

## Level

Sub-function.

## Primary Actor

Monitoring system (for example the OBA watchdog), acting for a server operator.

## Stakeholders and Interests

- **Operator** — wants to know quickly when a real-time feed stops updating, or when its trip and stop IDs stop matching the static schedule after a bundle change.
- **Monitoring system** — wants a stable, machine-readable response with one entry per agency in every map, so it can publish a sample per agency.

## Preconditions

- The API server is running and a data bundle is loaded.
- The caller holds a valid, non-rate-limited API key.

## Minimal Guarantees

- Every response includes `code` and `currentTime`.
- Key-validation failures return HTTP 401 or 429 with an explanatory message.

## Success Guarantees

- `agencyIDs` lists every agency with coverage, and every per-agency map except `timeSinceLastRealtimeUpdate` has an entry for each of them, even when the value is `0` or an empty list.
- The response is recomputed from in-memory state on every request. Nothing is persisted between requests.

## Trigger

A client issues `GET /api/where/metrics.json` with a valid API key.

## Main Success Scenario

1. The server validates the API key via its key-validation interceptor.
2. The server collects the agencies with coverage and their IDs. ([`MetricsBeanServiceImpl.populateAgencyFields`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L90-L99))
3. For each agency, the server counts the trips active right now. ([`MetricsBeanServiceImpl.getScheduledTrips`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L133-L154))
4. For each agency, the server reads the latest `MonitoredResult` of every real-time data source whose agency list includes that agency, and builds the record, trip and stop counts from them. A data source with no configured agencies covers every agency. ([`GtfsRealtimeSource.start`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L518-L528), [`MetricsBeanServiceImpl.getMetrics`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L67-L84))
5. For each agency, the server computes seconds since the covering data sources last updated. ([`MetricsBeanServiceImpl.getLastUpdateDelta`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L499-L523))
6. The server returns HTTP 200 with the metrics in a standard JSON envelope. ([`MetricsAction.index`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/where/MetricsAction.java#L38-L49))

## Extensions

**1a. Key absent or invalid:**
The key-validation interceptor returns HTTP 401 with `{"code":401,"text":"permission denied","version":1}`. The `data` field is absent from the response.

**1b. Key rate limit exceeded:**
The key-validation interceptor returns HTTP 429 with `{"code":429,"text":"rate limit exceeded","version":1}`. The `data` field is absent from the response.

**4a. No real-time data sources configured:**
Every real-time count is `0`, every ID list is empty, and `timeSinceLastRealtimeUpdate` is the current Unix time in seconds for every agency (see Suspected Defects). The server logs `no configured data sources` at error level several times per agency on every request.

**4b. A data source has not produced a result yet:**
That data source is skipped, as if it did not cover any agency.

## Suspected Defects

### Defects that affect the use case

**`timeSinceLastRealtimeUpdate` is the current Unix time when nothing has updated.**

[`MetricsBeanServiceImpl.java` lines 499–523](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L499-L523)

`lastUpdate` starts at `0`, and `MonitoredResult._lastUpdate` also defaults to `0`. When no data source covers the agency, when no data sources are configured, or when a covering source has never matched a vehicle, the method returns `(now - 0) / 1000`: the current Unix time in seconds, about 56 years. The watchdog's `validRealtimeAge` rejects that value, so the agency gets no freshness sample. *Maglev deviates from this — see [Implementation Decisions](#implementation-decisions).*

**`timeSinceLastRealtimeUpdate` adds up timestamps when several feeds cover one agency.**

[`MetricsBeanServiceImpl.java` line 513](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L513)

`lastUpdate += result.getLastUpdate()` sums the epoch-millisecond timestamps of every covering feed before subtracting from now. With two healthy feeds the sum is about twice the current time, so the result is a large negative number. *Maglev deviates from this — see [Implementation Decisions](#implementation-decisions).*

**Stop and unmatched-trip IDs are counted once per feed, not once per agency.**

[`getUnmatchedTripIds` line 193](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L193), [`getUnmatchedStopIds` line 312](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L312), [`getUnmatchedStopsCount` line 362](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L362), [`getMatchedStopIdsList` line 467](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L467)

Each feed's ID sets are appended to one list per agency and the counts are list sizes. When two feeds cover one agency and report the same stop or trip ID, that ID appears twice in the list and counts twice. Only matched trip IDs are collected into a set ([`getValidRealtimeTripIds`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L397-L431)). *Maglev deviates from this — see [Implementation Decisions](#implementation-decisions).*

### Implementation defects only

**`no configured data sources` is logged at error level on every request.**

[`MetricsBeanServiceImpl.java` line 182](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L182) and the same check in four other methods

A server with no real-time feeds is a valid configuration, but each `metrics.json` request logs this error several times per agency.

## Implementation Decisions

**`scheduledTripsCount` counts blocks active at this instant.**

A block is active from its first trip's start to its last trip's end, so a block that is laying over between two trips counts. There is no running-late or running-early tolerance. Trips with no `block_id` count as their own block. Maglev runs one query, `GetActiveBlockIDsForAgency` (`gtfsdb/query.sql`), for today's service and again for yesterday's service at the same instant shifted +24h, to catch trips past midnight. "Today" is computed in each agency's own timezone. The `block_layover` table is not used: it only records layovers where consecutive trips share a stop, while Java's layover index counts every gap between a block's trips.

**`realtimeRecordsTotal` counts block-grouped records.**

Trip updates in one poll are grouped by their static `block_id`, falling back to the trip itself when it has no block. A block's current trip and a look-ahead update for its next trip are one record. Java groups by vehicle ID first and then by block, and also correlates the vehicle-positions feed, so it can merge a few more vehicle-less updates than Maglev. On a live feed the difference was about one record in seventy.

**`realtimeTripCountsMatched` counts active, statically resolved records.**

A record is matched when one of its trips resolves against the static schedule and **any** trip in the record is active: its first predicted stop time is less than an hour away and its last predicted stop time hasn't passed. A resolved record that isn't active counts toward neither matched nor unmatched. Each matched record goes to the agency of its first resolved trip, among the agencies the feed covers. This differs from Java in three ways:

- Java judges activity from the first trip update in the record, in feed order. Maglev's parser doesn't keep feed order, and checking any trip avoids missing a block whose first-listed leg has just finished.
- Java counts ADDED and DUPLICATED trips as matched ([`getValidRealtimeTripIds`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/beans/MetricsBeanServiceImpl.java#L412-L427)). Maglev resolves by static trip ID, so an ADDED trip whose ID is not in the static schedule counts as unmatched.
- Java runs its full block-matching engine and marks a record unmatched when its schedule deviation is over an hour or its location is invalid ([`GtfsRealtimeSource.java` lines 728–737](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L728-L737)). Maglev only checks that the trip ID exists in the static schedule.

**`realtimeTripCountsUnmatched` and `realtimeTripIDsUnmatched` list trip IDs missing from the static schedule.**

This check is per trip, not per record, and is not time-gated.

**IDs reported by several feeds count once per agency.**

When several feeds cover one agency, Maglev dedupes matched and unmatched stop IDs and unmatched trip IDs across them, as well as matched trips. Java concatenates the lists and sums their sizes (see [Suspected Defects](#suspected-defects)).

**Feeds are attributed to agencies by their `agency-ids` filter.**

A feed with `agency-ids` covers those agencies; one without covers every static agency, matching `GtfsRealtimeSource.start`. Filter entries that are not in the static GTFS are ignored. For a filtered feed, trips that can't be attributed to any agency (no route ID, or a route or trip ID that doesn't resolve) are kept out of the served real-time data but still count toward the feed's records and unmatched IDs. This keeps the classic outage visible: after a static bundle change, a feed whose trip IDs no longer resolve reports them as unmatched instead of silently reporting nothing. Trips that resolve to an agency outside the filter are left out of the feed's metrics.

**`timeSinceLastRealtimeUpdate` measures time since Maglev last fetched the feed.**

- The value is seconds since Maglev last fetched a feed successfully (at least one of its trip-updates, vehicle-positions or alerts URLs), measured against the real wall clock. Java uses the newest vehicle timestamp inside the feed ([`GtfsRealtimeSource.java` lines 764–780](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java#L764-L780)). A feed that fetches fine but keeps serving old data can look fresh in Maglev and stale in Java. Since PR [#1530](https://github.com/OneBusAway/maglev/pull/1530), an unchanged vehicle-positions header does not count as a successful fetch. A frozen vehicle feed therefore ages normally, unless the same feed's trip-updates or alerts URL still fetches successfully. After 5 minutes the frozen feed is cleared and the value becomes `-1` (see [[vehicles-for-agency]] Implementation Decisions).
- When several feeds cover one agency, Maglev reports the most-stale feed's age, so a healthy feed can't hide a dead one. Java adds up the feeds' timestamps (see [Suspected Defects](#suspected-defects)).
- When a covering feed has never updated, or its data was cleared after 5 minutes of failed fetches, the value is `-1`. Java returns the current Unix time in seconds. Either way the watchdog drops the sample.
- An agency that no feed covers is left out of `timeSinceLastRealtimeUpdate`. Java returns the current Unix time in seconds. The watchdog drops the sample in both cases, but logs a warning for Java's value and nothing for a missing key. Returning `0` here, as Maglev did before [#1556](https://github.com/OneBusAway/maglev/pull/1556), made the watchdog publish the agency as just updated.

## Open Questions

- Java builds `agencyIDs` from `getAgenciesWithCoverage()`. Maglev lists every agency in the static GTFS. These should match for normal bundles, but it hasn't been checked for an agency with no stops.
- `metrics.json` is not in the upstream OpenAPI spec ([OneBusAway/sdk-config](https://github.com/OneBusAway/sdk-config/blob/main/stainless/openapi.yml), tracked in [sdk-config#29](https://github.com/OneBusAway/sdk-config/issues/29)) or in [[Maglev-1.0-Endpoint-Scope]].

---

## Request Parameters

```json
{
  "type": "object",
  "properties": {
    "key":     { "type": "string" },
    "version": { "type": "integer", "default": 2 }
  },
  "required": ["key"]
}
```

**`key`** — API key. All requests without a valid key are rejected before the action runs.

**`version`** — Protocol version. Java accepts only `2` and returns its unknown-version response for anything else.

---

## Response Structure

### Envelope

```json
{
  "type": "object",
  "properties": {
    "code":        { "type": "integer" },
    "currentTime": { "type": "integer", "description": "Unix ms" },
    "text":        { "type": "string" },
    "version":     { "type": "integer" },
    "data": {
      "type": "object",
      "properties": {
        "entry":      { "type": "object" },
        "references": { "type": "object" }
      }
    }
  }
}
```

**`data.entry`** — Metrics object; see schema below. It has no `id` field.

**`data.references`** — Always present and empty. This endpoint does not reference any transit entities.

### data.entry

```json
{
  "type": "object",
  "properties": {
    "agenciesWithCoverageCount":   { "type": "integer" },
    "agencyIDs":                   { "type": "array", "items": { "type": "string" } },
    "scheduledTripsCount":         { "type": "object", "additionalProperties": { "type": "integer" } },
    "realtimeRecordsTotal":        { "type": "object", "additionalProperties": { "type": "integer" } },
    "realtimeTripCountsMatched":   { "type": "object", "additionalProperties": { "type": "integer" } },
    "realtimeTripCountsUnmatched": { "type": "object", "additionalProperties": { "type": "integer" } },
    "realtimeTripIDsUnmatched":    { "type": "object", "additionalProperties": { "type": "array", "items": { "type": "string" } } },
    "stopIDsMatchedCount":         { "type": "object", "additionalProperties": { "type": "integer" } },
    "stopIDsUnmatchedCount":       { "type": "object", "additionalProperties": { "type": "integer" } },
    "stopIDsUnmatched":            { "type": "object", "additionalProperties": { "type": "array", "items": { "type": "string" } } },
    "timeSinceLastRealtimeUpdate": { "type": "object", "additionalProperties": { "type": "integer" } }
  }
}
```

Example, with agency `2` not covered by any real-time feed:

```json
{
  "agenciesWithCoverageCount": 2,
  "agencyIDs": ["1", "2"],
  "scheduledTripsCount": { "1": 69, "2": 2 },
  "realtimeRecordsTotal": { "1": 69, "2": 0 },
  "realtimeTripCountsMatched": { "1": 57, "2": 0 },
  "realtimeTripCountsUnmatched": { "1": 0, "2": 0 },
  "realtimeTripIDsUnmatched": { "1": [], "2": [] },
  "stopIDsMatchedCount": { "1": 1701, "2": 0 },
  "stopIDsUnmatchedCount": { "1": 0, "2": 0 },
  "stopIDsUnmatched": { "1": [], "2": [] },
  "timeSinceLastRealtimeUpdate": { "1": 1 }
}
```

Every map is keyed by agency ID.

**`agenciesWithCoverageCount`** — Number of agencies in `agencyIDs`.

**`agencyIDs`** — The agencies this response reports on.

**`scheduledTripsCount`** — Blocks active at the request time, per agency. Despite the name, this is not a count of scheduled trips (see [Implementation Decisions](#implementation-decisions)).

**`realtimeRecordsTotal`** — Block-grouped records in the latest poll of every feed covering the agency.

**`realtimeTripCountsMatched`** — Active records whose trips resolve against the static schedule.

**`realtimeTripCountsUnmatched`** — Number of entries in `realtimeTripIDsUnmatched`.

**`realtimeTripIDsUnmatched`** — Real-time trip IDs that don't resolve against the static schedule, sorted.

**`stopIDsMatchedCount`** — Distinct stop IDs referenced by `stop_time_update`s that resolve against the static schedule.

**`stopIDsUnmatchedCount`** — Number of entries in `stopIDsUnmatched`.

**`stopIDsUnmatched`** — Distinct stop IDs referenced by `stop_time_update`s that don't resolve, sorted.

**`timeSinceLastRealtimeUpdate`** — Seconds since the most-stale covering feed was last fetched successfully. `-1` when a covering feed has never updated or was cleared as stale. Agencies that no feed covers are left out of this map (see [Implementation Decisions](#implementation-decisions)).
