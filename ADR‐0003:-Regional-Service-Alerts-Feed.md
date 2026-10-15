**Status:** Proposed

**Owner:** Aaron Brethorst

---

## Context

OneBusAway for iOS shows agency-wide service alerts. To get them, it calls `GET /api/gtfs_realtime/alerts-for-agency/{id}.pb` once for every agency in `agencies-with-coverage`, in parallel. It does this every time the app comes to the foreground, when the region changes, and when the user reloads the alerts screen. Android and Wayfinder do not call the endpoint. See [[alerts-for-agency]] for the endpoint itself.

**How much traffic this is.** The OBACloud load model (`obacloud/loadtest/oba-api/README.md`) was calibrated from one weekday of Tampa production logs (2026-10-09):

- `alerts-for-agency` was 8.7% of rider requests in the 12:00–17:00 peak, from a region with only 2 agencies.
- iOS sessions made 6.07 alert requests each, about 3 bursts per session.
- iOS was 38% of sessions.

Puget Sound listed 12 agencies on 2026-10-14. The load model's `ALERT_AGENCIES` default lists 11 and predates the twelfth. Applying Tampa's per-session behaviour to 12 agencies gives:

| Per iOS session | Requests |
|---|---|
| Alerts (≈3 bursts × 12 agencies) | ≈36 |
| Everything else | ≈15 |
| Share of all rider requests sent by clients (iOS and Android) that are alerts requests | ≈34% |

Treat that share as an estimate. The endpoint mix comes from peak hours and the per-session counts from the whole day. Rebuilding Tampa's own share from the per-session counts gives 7.9%, against the measured 8.7%. And Puget Sound's iOS share may not be 38%.

**What a burst returns.** Measured against Puget Sound production on 2026-10-14:

- 8 of the 12 agencies return an empty 13-byte feed.
- The whole burst is 50,748 bytes, sent uncompressed. It would be about 13,400 bytes gzipped.
- The origin's ETag changes every second, so revalidating with the origin almost never saves anything.

**Where the cost actually lands.**

- **Clients.** Every app open costs 12 parallel requests on what is often a cellular connection, most of them for nothing.
- **Origin servers, only where nothing caches the response.** Puget Sound's Java server sits behind CloudFront, which caches each agency's feed for about 15 s regardless of `key`, `app_uid` or `app_ver`. So that origin sees about one request per agency per 15 s, however many riders open the app. That's about 0.8 requests/s in total, which is negligible. A deployment without a CDN, such as Tampa on Render today, serves every request itself. Each one is cheap to compute, but each still costs key validation, rate limiting, logging and a connection.

So this is mainly a client-efficiency problem, and an origin-load problem only for deployments without an edge cache.

**What is already decided.** [[alerts-for-agency]] § Implementation Decisions gives Maglev's per-agency endpoint `Cache-Control: public, max-age=30`, a weak ETag that changes only when that agency's alerts change, and gzip. iOS uses `URLSession.shared` with the default cache policy. So shipped iOS builds will then answer repeat bursts within 30 s from their local cache, and revalidate after that, receiving `304` with no body when nothing changed. Bursts are usually minutes apart, so this mostly saves bytes, not requests: a burst after 30 s is still 12 requests.

## Decision

We will add one Maglev extension endpoint and ask the iOS app to adopt it.

**`GET /api/gtfs_realtime/alerts.pb?key=…`** returns a single GTFS-RT `FeedMessage` containing every alert the server holds:

- **Content.** Entities are built exactly as in the per-agency feed, under the same Implementation Decisions:
  - one entity per alert, deduplicated by combined situation ID;
  - attributed at ingestion;
  - absent text fields omitted.
  Alerts attributed to no agency are included here, though they appear in no per-agency feed.
- **Order and timestamp.** Entities are in ascending `id` order. `header.timestamp` is the last time any alert in the region changed. The serialized bytes and ETag are computed at snapshot rebuild only when the alert set changed, so a request copies bytes.
- **Headers.** The same as the per-agency endpoint: `Content-Type: application/x-protobuf`, `Cache-Control: public, max-age=30`, a weak quoted ETag, `If-None-Match` → `304`, and gzip.
- **Parameters.** `key` only. Agency filtering is trivial on the client and would fragment caches.
- **Rate limiting and key validation.** Unchanged.

**iOS adoption.** `RESTAPIService.getAlerts(agencies:)` fetches `alerts.pb` once and builds each `AgencyAlert` with `AgencyAlert(feedEntity:agencies:)`. That initializer already resolves the agency from the entity's `agency_id`; the Obaco regional-alerts path uses it today. iOS learns whether a region's server supports the endpoint from a one-time probe per region:
- A `404` means a Java server. iOS remembers that until the region's API URL or the app version changes, and falls back to the per-agency fan-out.
- A capability flag in the regions API would avoid the probe, and can replace it later.

**Measurement.** Before and after iOS adoption, compare the count of `alerts-for-agency` and `alerts.pb` requests per iOS session in OBACloud's request logs, split by `app_ver`.

### Alternatives considered

*Caching headers only (already decided).* This removes nearly all repeat bytes, and needs no app change. It does not reduce the number of requests for bursts more than 30 s apart, which is most of them. We are doing it anyway; this ADR builds on it.

*Throttle the burst in iOS* (skip it if the last successful fetch was less than N minutes ago). This cuts requests on every server, Java included, with no server change, but it delays new alerts by up to N minutes. It complements this decision rather than replacing it, and is the iOS team's call.

*Skip agencies whose last feed was empty.* Rejected: a rider would never see the first alert an agency publishes.

*Have Obaco aggregate agency alerts.* iOS already fetches a region-wide feed from Obaco (`/api/v1/regions/{id}/alerts`) in the same burst. But that feed holds alerts authored in OBACloud, not the agencies' GTFS-RT alerts. Aggregating them there would make OBACloud poll every OBA server, and would not help deployments that don't use OBACloud. Rejected.

*Batch requests generically (GraphQL or a multi-ID endpoint).* Rejected. This is the only fan-out in the API large enough to matter, and a purpose-built feed is simpler, cacheable and already in a format iOS parses.

## Consequences

**Positive**

- On Maglev regions, an iOS app-open costs one alerts request instead of one per agency. In Puget Sound that is ≈36 → ≈3 requests per iOS session, and ≈34% → ≈4% of client-sent rider requests. When nothing changed, the request is answered from the iOS cache or with a `304`.
- Deployments without a CDN shed most alert requests at the origin.
- The response is identical for every caller, so it caches well at any layer.
- Third-party GTFS-RT consumers get the whole region in one feed.

**Negative**

- It is a Maglev-only endpoint. Java regions see no change unless the endpoint is also proposed upstream. iOS keeps the per-agency path and gains probe logic.
- Savings arrive only as iOS updates spread. The figures above are steady-state.
- On deployments behind a CDN, the origin saving is small. The benefit there is mostly to clients.
- The figures are extrapolated from Tampa's per-session behaviour, not measured in Puget Sound. The measurement above is how we find out whether the endpoint earned its keep.
- One more endpoint to specify, test and keep in sync with the per-agency feed's semantics. Maglev tests must cover:
  - an ETag that stays stable across non-alert snapshot rebuilds;
  - the attribution order;
  - deduplication;
  - the unattributed-alert case.
- If a CDN caches the feed without `key` in its cache key, as Puget Sound's CloudFront does today for the per-agency feed, invalid keys receive alerts. That is an operator choice, documented in [[alerts-for-agency]].
