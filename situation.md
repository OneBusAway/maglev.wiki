# `GET /api/where/situation/{id}`

## Goal in Context

A rider's client app follows a `situationIds` value from another response and fetches the full service alert. The app then shows the rider the alert's summary, description, and affected routes and stops.

## Scope

OneBusAway REST API.

## Level

User goal.

## Primary Actor

Rider.

## Preconditions

- The server has at least one GTFS-RT feed that publishes service alerts.
- The caller supplies a valid API key.

## Minimal Guarantees

- The response is well-formed JSON with `code`, `text`, `version`, and `currentTime` fields.
- On failure the `data` field is absent from the response body.

## Success Guarantees

- `data.entry` is the situation whose ID was requested.
- `data.references` is present and all its arrays are empty. The situation is the primary entry, so it is not a reference-block member (see [[Situation-References]]).

## Trigger

The client sends `GET /api/where/situation/{id}.json?key={key}`.

## Main Success Scenario

1. The client sends `GET /api/where/situation/{id}.json?key={key}`. `{id}` is a combined situation ID, `{agencyId}_{alertId}`, as it appears in `situationIds` and `references.situations` in other responses.
2. The system converts the ID to an agency-and-ID pair and looks up the service alert ([`SituationAction.show()`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-api-webapp/src/main/java/org/onebusaway/api/actions/api/where/SituationAction.java), [`TransitDataServiceTemplateImpl.getServiceAlertForId`](https://github.com/OneBusAway/onebusaway-application-modules/blob/095bf1ac3aeb7009b9f78e7f1cb4c65bd38b988a/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/federated/TransitDataServiceTemplateImpl.java#L591-L595)).
3. The system returns HTTP 200. `data.entry` is the situation built by `BeanFactoryV2.getSituation`. `data.references` contains empty arrays.

## Extensions

- **1a. The ID has no underscore** (for example `situation/1110.json`).
  - Legacy Java: `AgencyAndIdLibrary.convertFromString` fails and the server returns HTTP 200 with the literal body `null`.
  - Maglev returns HTTP 400. See [Implementation Decisions](#implementation-decisions).
- **2a. No alert has the given ID.** This includes an ID with an empty agency part or an empty alert part, such as `1_` or `_x`.
  - 2a1. The system returns HTTP 404. `code` is `404`, `text` is `"resource not found"`. The `data` field is absent.

## Request Parameters

**`id`**: path parameter. The combined situation ID. Maglev forms situation IDs as described in [Situation-References § Situation ID formation](Situation-References.md#situation-id-formation). Maglev also accepts an alert's raw feed ID when that ID is already in combined form. Maglev matches a published ID first, so a raw ID never hides another alert's published ID.

**`key`**: API key. Required.

## Response Structure

The response uses the standard entry envelope. `data.entry` uses the same situation object as `references.situations` in other responses: `id`, `creationTime`, `activeWindows`, `publicationWindows`, `allAffects`, `consequences`, `consequenceMessage`, `reason`, `severity`, `summary`, `description`, `url`.

Some situation fields differ from Java (`allAffects` IDs, `creationTime`, `consequences`). OneBusAway/maglev#1824 tracks these differences.

The response is real-time data, so it uses the short cache tier (`Cache-Control: public, max-age=30`). Error responses are not cached.

## Implementation Decisions

The entries below record where Maglev deliberately differs from the legacy Java server.

**A situation ID with no underscore returns 400 (deviates from legacy).**

Legacy Java passes the ID straight to `AgencyAndIdLibrary.convertFromString`, which cannot split an ID with no underscore. The server then answers HTTP 200 with the literal body `null`. For example, `situation/1110.json` on the Puget Sound server returns 200 `null`. Maglev returns HTTP 400 with the standard validation error envelope (`code: 400`, field error on `id`, `invalid format: 1110`). The other combined-ID endpoints do the same. This follows Maglev's policy: reject malformed input, and do not copy Java's lenient handling. An ID that is well formed but unknown still returns 404. Introduced in OneBusAway/maglev#1651.

**Two feeds that reuse one raw alert ID stay distinct.**

Two GTFS-RT feeds can publish different alerts with the same raw ID. Maglev keeps both alerts. Each alert has its own agency-qualified situation ID. Introduced in OneBusAway/maglev#1651.

**An alert that names no agency resolves under any agency prefix (known difference).**

When an alert's informed entities name only a route, stop, or trip, Maglev uses the requested agency as the prefix. Other endpoints use the same fallback when they publish `situationIds`. Thus `situation/25_detour` and `situation/zzz_detour` both return the same alert, even if no agency `zzz` exists. Java gives each alert one ID and returns 404 for a wrong prefix. OneBusAway/maglev#1823 tracks a fix.
