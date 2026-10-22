## Goal in Context

Tell a load balancer, orchestrator or monitoring system whether this Maglev instance can serve traffic, and whether the static GTFS it serves has run past its last day of service. This endpoint exists only in Maglev. The Java server has no equivalent.

## Scope

Maglev operational endpoint. Not part of the OBA REST API.

## Level

Sub-function.

## Primary Actor

Load balancer, container orchestrator or monitoring system, acting for a server operator.

## Stakeholders and Interests

- **Operator** — wants to keep traffic away from an instance that is still indexing or has lost its database, and to know before riders do when the static feed is about to expire.
- **Load balancer / orchestrator** — wants a cheap, unauthenticated check whose HTTP status alone says ready or not.

## Preconditions

- The server process is running.

## Minimal Guarantees

- Every response is JSON with a `status` field.
- No API key is required.

## Success Guarantees

- HTTP 200 means the GTFS manager is initialized, its data is indexed, and the database answered a ping.
- When the feed has any active service date, `feed_expires_at` is present and is in UTC regardless of the host's timezone.

## Trigger

A client issues `GET /healthz`.

## Main Success Scenario

1. The server checks that the GTFS manager and database are initialized.
2. The server checks that the static data has finished indexing.
3. The server pings the database.
4. If `verbose=true`, the server adds `dataFreshness` with the static and per-feed real-time update times.
5. The server reads the stored feed expiry and, if one exists, sets `feed_expires_at` and `data_expired`.
6. The server returns HTTP 200 with `status: "ok"`.

## Extensions

**1a. Manager or database not initialized:** HTTP 503, `status: "unavailable"`, `detail: "manager or database not initialized"`.

**2a. Data still indexing:** HTTP 503, `status: "starting"`, `detail: "GTFS data is being indexed and initialized"`.

**3a. Database ping fails:** HTTP 503, `status: "unavailable"`, `detail: "database connection failed"`.

**5a. Feed has no active service dates:** `feed_expires_at` and `data_expired` are omitted.

## Feed Expiry

Feed expiry is surfaced in three places, all derived from one stored value (`import_metadata.feed_expires_at`):

- **`/healthz`** — `feed_expires_at` (RFC 3339, UTC) and `data_expired` (`true` once the current time is past expiry; omitted while false).
- **`X-Data-Expired: true`** — set on every `/api/...` response once the feed has expired. Not set on other paths.
- **`maglev_gtfs_feed_expires_at`** — Prometheus gauge holding the expiry as a Unix timestamp, or `-1` when no expiry is known. The server also logs a warning when the feed has expired or expires within a day.

### How expiry is computed

1. The last service date is the later of the latest `calendar.end_date` and the latest `calendar_dates.date` with `exception_type = 1`.
2. For each distinct agency timezone in the feed, expiry is 23:59:59 local time on that date. The local end of day is built directly, so daylight-saving transition dates come out right.
3. The latest of those instants is stored. In a multi-agency feed, the data expires when the last agency's service day ends.

For example, a feed whose last service date is 2027-03-13 for an `America/New_York` agency expires at `2027-03-14T04:59:59Z`.

Expiry is recomputed on every static import, and also when a reload finds the feed unchanged, so a corrected calculation reaches existing databases without a full reimport. If an agency has an empty or invalid timezone, the computation fails and the stored expiry is left as it was. In practice the importer rejects such feeds earlier.

## Implementation Decisions

**Expiry uses each agency's timezone (fixed in [#1691](https://github.com/OneBusAway/maglev/pull/1691)).**

Before #1691, Maglev computed expiry as 23:59:59 UTC on the last service date, and `FeedExpiresAt` returned it in the host's local timezone. A New York feed therefore showed as expired about five hours early, and `/healthz` output differed between hosts. Expiry is now the end of the last service day in the latest-expiring agency timezone, always reported in UTC.

## Request Parameters

**`verbose`** — When `true`, the response includes `dataFreshness`. Any other value, or none, omits it.

## Response Structure

```json
{
  "type": "object",
  "properties": {
    "status":          { "type": "string", "enum": ["ok", "starting", "unavailable"] },
    "detail":          { "type": "string" },
    "feed_expires_at": { "type": "string", "format": "date-time", "description": "UTC" },
    "data_expired":    { "type": "boolean" },
    "dataFreshness": {
      "type": "object",
      "properties": {
        "staticGtfsLastUpdated": { "type": "string", "format": "date-time" },
        "realtimeFeeds": {
          "type": "object",
          "additionalProperties": { "type": "string", "format": "date-time" },
          "description": "Last update time per feed ID"
        }
      }
    }
  },
  "required": ["status"]
}
```

Example:

```json
{
  "status": "ok",
  "feed_expires_at": "2027-03-14T04:59:59Z"
}
```
