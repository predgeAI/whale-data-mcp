# Changelog

## 0.3.1 — unreleased

### Fixed
- Signed records in signature version `predge-attest-v2` now verify. The API has signed
  with it since 26 November 2026, so 0.3.0 reports `valid: false` for every current
  record, in `predge_verify_record` and in the `verification` field of the other tools.
  The records themselves were fine.
- The version is read from the envelope and enforced: a v1 signature never passes as v2
  or the reverse, and an unknown version fails.
- A record signed by a key the registry lists as `retired` verifies again (0.3.0 accepted
  `active` keys only). A `revoked` key still fails, with the revocation date in the detail.

## 0.3.0 — 2026-10-20

### Added
- `PREDGE_KEY` (optional): sent as `x-predge-key` on every request. A pilot key
  from https://predge.io/start makes the settlement estimate and delivery verdicts
  free for 30 days; a Desk key from https://predge.io/desk opens the Desk routes.
  The key goes first, so a covered call never pays. Never logged; an API error that
  echoes it is redacted. Declared (secret) in server.json, manifest.json, smithery.yaml.
- `predge_verdict`: signed delivery verdict ("was the paid job delivered?").
  `POST /v1/verdicts` ($0.05) when `payment.amount_usd` < 1, `POST /v1/verdicts/large`
  ($0.50) when >= 1. Input mirrors the OpenAPI schema (job, delivery, payment,
  buyer_id, merchant_id, agent, provider_agent). Returns `{ verification, record }`.
- `predge_get_verdict` (free): `GET /v1/verdicts/:id`, re-verified.
- `predge_verdict_report` (free, needs `PREDGE_KEY`): `GET /v1/verdicts/report?month=YYYY-MM`.
- `predge_key_status` (free, needs `PREDGE_KEY`): `GET /v1/me`.
- `predge_desk_config` (free, needs a Desk key): `GET /v1/desk/config`.
- Tests against a mocked API (`test/tools.test.ts`): key header, verdict tier routing,
  402 explanation, key redaction, key-only tools.

### Changed
- A 402 that nothing paid for now returns the API's explanation (price, networks, how
  to pay, pilot key link, `X-Predge-Pilot`) as a readable tool error. Paid tools no
  longer refuse locally when no buyer key is set: the request goes out (a key may
  cover it) and a 402 is explained.
- Upstream errors carry the API's JSON error body in `structuredContent.error`.
- Results include `predge_key` (pilot status, quota) when the API reports it.

### Removed
- `predge_wallet_attest`: `/v1/wallets/:address/attest` is paused
  (503 `signed_wallet_outputs_paused`). 25 tools (7 free + 18 paid).

## 0.2.2 — 2026-10-18

### Removed
- `predge_kalshi_attest`: Kalshi was dropped from Predge and `/v1/kalshi/attest`
  now returns 404. Tool, docs and manifest/server.json mentions removed (21 tools).

## 0.2.1 — 2026-10-16

### Changed
- `settlement_estimate` moved out of the free settlement-risk record (API change
  16.10). The free record now carries `settlement_estimate_available`;
  `predge_settlement_risk` description and README updated.

### Added
- `predge_settlement_estimate` (paid, ~$0.02): `GET /v1/settlement-risk/:market/estimate`,
  the signed record with `settlement_estimate`. The tool verifies the record and
  returns `{ verification, record }`.

## 0.2.0 — 2026-10-14

### Fixed
- Default API host is `https://api.predge.io`. 0.1.10 and older defaulted to a
  decommissioned host and every call returned 404. `.env.example` still named
  the old host; it now names `api.predge.io`.

### Added
- `predge_settlement_risk` (free): `GET /v1/settlement-risk/:market`, signed live
  UMA settlement risk for one Polymarket market. The tool verifies the record and
  returns `{ verification, record }`.
- `predge_verify_record` (free): offline check of any Predge `predge-attest-v1`
  record (payload re-canonicalisation, `content_hash`, ed25519 signature,
  `envelope_signature`, signer in `/.well-known/predge-keys.json`).
- `src/verify.ts`: dependency-free verifier (`node:crypto`).
- `PREDGE_API_URL` accepted as an alias of `PREDGE_BASE_URL`.
- `npm test` (node:test via tsx): verifier against a real production record,
  tamper cases, version sync across package.json / server.json / manifest.json,
  default host, and the tool list.

### Changed
- All 18 paid tools checked against the live route list (`/`, `/openapi.json`):
  every route exists and answers 402. No tool called `/v1/signal` (paused, 503).
- Free-route errors now include the API's error body (e.g. `unknown_market`).
- The server reports the package version; the default User-Agent is
  `predge-whale-data-mcp/<version>`.
- Leaderboard description: ranked by edge, not raw win rate.
- `prepublishOnly` runs typecheck and tests before the build.

## 0.1.11
- Default API host switched to `https://api.predge.io`.

## 0.1.10 and older
- Defaulted to the old Railway host, now decommissioned (404).
