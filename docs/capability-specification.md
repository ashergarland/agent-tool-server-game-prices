# Game prices capability specification

This is an advisory, implementation-grounded draft of the observable game-price tool behavior. It
does not establish product intent, provider rights, or end-to-end readiness. The Zod definitions in
[`src/tools/definitions.ts`](../src/tools/definitions.ts) remain the input/output schema source; this
page describes verified limits and links to the implementation and local tests instead of copying
those schemas.

## Status and revision

Lifecycle and evidence are separate:

- **Lifecycle** records an owner decision: `unassigned` (no decision recorded), `proposed`,
  `supported`, `deprecated`, or `retired`. Every rule below is **unassigned**; this repository
  names no product/domain owner. An implementation or test does not make a rule supported.
- **Evidence** records verification: `verified` (the stated local behavior is supported by source
  and tests), `partial` (some evidence exists but important claims or paths are unverified), or
  `missing` (no supporting evidence). Every rule below is **partial**: source and tests establish
  local behavior, but the provider contract is not currently verified against live documentation
  and the tests do not establish end-to-end provider behavior or intent.

The controlling code snapshot for this draft is main revision
`4462c6601c5d78777a29029f01d02d95c73ada9d`. `package.json` and `server.json` advertise version
`0.1.0`; neither separately versions the behavioral rules. Revisit this table when an owner decision
or contract revision exists.

| Rule   | Public surface                    | Owner / lifecycle       | Evidence | Controlling contract and representative evidence                                                                                                                                                                                                                        | Open gaps                                                                                                                                 |
| ------ | --------------------------------- | ----------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| GP-001 | `game_prices_get_capabilities`    | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`pricecharting.ts`](../src/provider/pricecharting.ts); [`pricecharting.test.ts`](../tests/unit/pricecharting.test.ts)                                                                                                 | Live provider terms, category coverage, condition meanings, and support intent are unverified.                                            |
| GP-002 | `game_prices_search_catalog`      | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`prices.ts`](../src/services/prices.ts), [`pricecharting.ts`](../src/provider/pricecharting.ts); [`services.test.ts`](../tests/unit/services.test.ts), [`pricecharting.test.ts`](../tests/unit/pricecharting.test.ts) | Search coverage/completeness and structured filter intent are unresolved.                                                                 |
| GP-003 | `game_prices_get_product`         | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`prices.ts`](../src/services/prices.ts), [`pricecharting.ts`](../src/provider/pricecharting.ts); [`services.test.ts`](../tests/unit/services.test.ts), [`pricecharting.test.ts`](../tests/unit/pricecharting.test.ts) | Live condition/price semantics and rights to redistribute the results remain unverified.                                                  |
| GP-004 | `game_prices_match_product`       | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`prices.ts`](../src/services/prices.ts); [`services.test.ts`](../tests/unit/services.test.ts)                                                                                                                         | Simultaneous conflicting IDs, title condition handling, weights, thresholds, and intended confidence meaning need owner decisions.        |
| GP-005 | `game_prices_compare_products`    | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`prices.ts`](../src/services/prices.ts); [`services.test.ts`](../tests/unit/services.test.ts)                                                                                                                         | Whether “condition” means any available price or a requested condition is unresolved.                                                     |
| GP-006 | `game_prices_estimate_collection` | Unassigned / unassigned | Partial  | [`definitions.ts`](../src/tools/definitions.ts), [`prices.ts`](../src/services/prices.ts), [`config/index.ts`](../src/config/index.ts); [`services.test.ts`](../tests/unit/services.test.ts), [`config.test.ts`](../tests/unit/config.test.ts)                          | Intended enablement policy, maximum supported collection size, and provider bulk/redistribution rights need owner and provider decisions. |

These are local acceptance observations, not live-provider examples. `MemoryProvider` contains one
fixed product (`Super Mario Bros.`, ID `6910`, UPC `045496630324`) with fixture prices of 1,500
cents loose and 4,500 cents complete; those values are test data, not current market quotations.
Provider adapter tests use injected mock responses. There is no live-provider or full end-to-end
evidence in these tests.

## Shared identity, condition, and price semantics

- Product identity in the normalized output is a PriceCharting provider ID plus optional UPC. UPC
  inputs are digit strings (6–18 digits), preserving leading zeroes when supplied as strings. The
  adapter accepts numeric UPC values too; any leading zero already lost upstream cannot be
  reconstructed. It currently normalizes provider ID, name, optional `console-name` as platform,
  and UPC; it does not populate the schema's optional category, edition, region, variant,
  release-date, or provider-URL fields.
- The six exposed condition keys are `loose`, `complete`, `new`, `graded`, `box-only`, and
  `manual-only`. A returned condition is only a provider-supplied field. An omitted price is
  unavailable, not zero and not an invitation to infer another condition's value. Zero is a
  permitted nonnegative integer amount.
- Amounts are integer USD cents (`amountMinor`); timestamps indicate retrieval time. They are
  provider price observations, not guaranteed resale proceeds. No history, comparable sales,
  liquidity, or realized-value claim is exposed. Fees, shipping, item quality, demand, and timing can
  change actual proceeds.
- Product and platform matching are distinct. The `platform` is presently sourced from the
  provider's console label. Search appends a requested platform to free text; it is not a structured
  platform filter. Match scoring only rewards exact normalized platform when the returned product
  has one.
- Matching detects provided-vs-returned platform, edition, and region conflicts only when both sides
  have values. Missing metadata is not evidence that values agree. Edition and region do not add
  positive score.
- The provider adapter advertises six condition fields, but
  [`docs/pricecharting-provider.md`](pricecharting-provider.md) says box-only and manual-only fields
  require reconfirmation against subscribed provider documentation before contractual reliance.
  That document also records unresolved subscription, quota, attribution, caching, and field
  coverage questions. Its cited provider guidance is a research note, not a verified live dependency.

## Rules

### GP-001 — Capabilities

**Observed behavior.** The input is `{}`. The result reports product-only search, provider ID and
UPC identifiers, provider-supplied conditions, platform as the sole structured field, current
prices, USD cents, configured upstream/search/collection bounds, attribution, and disabled caching.
Historical prices, comparable sales, pagination, category enumeration, and platform enumeration are
reported unsupported. See the [capability schema](../src/tools/definitions.ts) and
[provider implementation](../src/provider/pricecharting.ts).

- **Positive example:** `{}` returns `currentPrices: true`, `priceUnit: "USD cent"`,
  `historicalPrices: false`, and `cache.enabled: false`.
- **Negative example:** capability output must not advertise historical prices or comparable sales
  as supported; both are explicitly false.
- **Effects and recovery:** read-only metadata; no provider request is needed to construct the
  capability object. Treat unsupported features as unavailable, not as empty datasets.

### GP-002 — Catalog search

**Inputs and defaults.** `query` is required (1–200 characters); `entity`, `category`, `platform`,
`region`, and `limit` are optional. `limit` defaults to configured `maxSearchResults` (20 by
default), and is capped at that configured maximum. The application allows at most 100. The
provider marks every result partial and does not implement a cursor.

**Observed behavior.** Only product search is implemented. A non-product entity returns
`unsupported_operation`; a nonempty `category` or `region` filter also returns
`unsupported_operation`. A supplied platform is appended to the query string, not used as a
structured filter. The provider returns a bounded slice and `partial: true`. See
[`PriceService.search`](../src/services/prices.ts) and
[`PriceChartingApiProvider.search`](../src/provider/pricecharting.ts).

- **Positive example:** `{ "query": "Super Mario", "entity": "product", "platform": "NES" }`
  searches the combined text and returns a partial product list (within the configured result
  bound).
- **Negative example:** `{ "query": "Nintendo", "entity": "platform" }` is rejected as unsupported;
  `{ "query": "Mario", "category": "games" }` is not a structured category filter and is rejected.
- **Failures and recovery:** schema violations such as an empty query or `limit: 0` are bad
  requests. Unsupported filters require removing them or using product text; repeating the same
  unsupported request will not recover it. Do not treat partial results as a complete catalog.

### GP-003 — Get product and prices

**Inputs and defaults.** Requires a nonempty `providerId` of at most 100 characters. The result
contains the normalized product, zero or more available condition prices, retrieval timestamps, and
attribution.

**Observed behavior.** Only provider-supplied price fields are emitted. Amounts are nonnegative
integer USD cents. A missing product becomes `not_found`; a missing condition is omitted rather than
inferred. The provider adapter currently preserves the provider ID and UPC as strings and maps only
the provider name/platform and available price fields.

- **Positive example:** fixture request `{ "providerId": "6910" }` returns its two fixture prices:
  `loose` at 1,500 cents and `complete` at 4,500 cents.
- **Negative example:** `{ "providerId": "missing" }` returns `not_found`; the fixture's absent
  `new` price does not produce a fabricated `new` value.
- **Failures and recovery:** correct an unknown ID or use the match tool to identify the product.
  Provider authentication, invalid response, timeout, rate-limit, and upstream errors remain
  failures; see the linked provider guidance and server error response rather than treating an
  error as a zero-price observation.

### GP-004 — Product matching

**Inputs and defaults.** At least one of provider ID, UPC, or title is required. Optional inputs are
platform, edition, region, and condition. Provider ID/title/platform/edition/region lengths and UPC
digit bounds are enforced by the shared Zod schema. The matching thresholds default to `0.75` and
ambiguity margin `0.05`; both are configurable.

**Observed behavior.** With provider ID or UPC, the service makes an exact lookup; if both are
present, provider ID takes precedence and UPC is not cross-checked. A returned exact-lookup product
with platform/edition/region conflicts or a missing requested condition is `ambiguous`, not
`matched`. With title, normalized exact title adds `0.8`, partial title adds `0.55`, and exact
platform adds `0.2`; conflicts subtract `0.25` each. A top score below threshold is `unmatched`;
top conflicts or a top/second score difference at or below the margin are `ambiguous`. At most five
candidates are returned. The reported score is matching confidence only, not price confidence.

One implementation discrepancy is material: in title-based matching, the requested `condition` is
not used for scoring or filtering. Also, simultaneous provider ID and UPC are not verified against
each other. These are implementation observations requiring an owner decision, not claims that
either behavior is intended.

- **Positive example:** fixture `{ "upc": "045496630324" }` returns `matched` for provider ID
  `6910`.
- **Negative example:** fixture `{ "providerId": "6910", "platform": "SNES" }` returns `ambiguous`
  with a platform conflict; missing all of provider ID, UPC, and title is a bad request.
- **Recovery:** resolve identifier/metadata conflicts before using a candidate. Do not convert an
  ambiguous or unmatched result to a definitive identity automatically.

### GP-005 — Compare products

**Inputs and defaults.** Requires 2–10 product descriptions. Dimensions may be platform, edition,
region, or condition; omitted dimensions default to all four. Comparison is enabled by default via
configuration but can be disabled.

**Observed behavior.** Each input must produce an unambiguous match or the call fails with
`ambiguous_match`; matched products are fetched with current prices. The response includes selected
dimensions and missing dimensions. For platform/edition/region it reports absent normalized
metadata; for condition it reports missing only when the product has no prices at all, not when one
particular condition is unavailable. The comparison disclaimer distinguishes observations from
realized proceeds.

- **Positive example:** comparing two unambiguous fixture inputs returns both products and reports
  absent edition data under `missingDimensions`.
- **Negative example:** fewer than two inputs fails schema validation; an ambiguous or unmatched
  input fails the comparison rather than silently selecting a candidate. With comparison disabled,
  the call returns `unsupported_operation`.
- **Recovery:** provide better identity details or re-enable only through the supported operator
  configuration. A “condition present” comparison must not be interpreted as confirmation that a
  specific requested condition has a price.

### GP-006 — Estimate a collection

**Inputs and defaults.** Requires 1–100 entries; each needs a reference, quantity (1–10,000), and
condition, plus at least one product identifier/title. Configured maximum collection size defaults
to 25 (allowed configuration range 1–100). The tool is disabled by default; enabling it is an
operator configuration choice and is not itself proof of provider permission. Production startup
also requires the redistribution-approval attestation; see
[`README.md`](../README.md#local-development) and
[`docs/pricecharting-provider.md`](pricecharting-provider.md#permission-required).

**Observed behavior.** Entries count toward the included total only when matching is unambiguous and
the requested condition has a provider price. Other entries have `ambiguous`, `unmatched`, or
`condition-unavailable` status and contribute nothing. A priced entry reports the provider unit
amount, quantity subtotal, and coverage count. Unsafe integer multiplication or total overflow is
rejected. The total is an estimate based on current observations, not a guaranteed sale value.

- **Positive example:** with the feature enabled, fixture `{ "reference": "cart-1",
"providerId": "6910", "quantity": 2, "condition": "loose" }` is `priced` at 1,500 cents per
  unit, with a 3,000-cent subtotal included in `includedTotalMinor`.
- **Negative example:** with default configuration the same request fails with
  `unsupported_operation`; when enabled, requesting fixture condition `new` produces
  `condition-unavailable` and contributes zero to the included total.
- **Failures and recovery:** reduce an oversized request to the configured entry bound; resolve
  ambiguous identities or select a condition with an available provider price. Do not interpret
  excluded entries as zero-value items.

## Transport and configuration boundary

All six public tools use the shared registry. The registry validates both inputs and handler outputs;
its Zod schemas generate the JSON Schema surfaces. HTTP and MCP adapters use that registry rather
than independent tool definitions.

| Surface              | Observable boundary                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTTP/OpenAPI         | `GET /tools` and `POST /tools/{toolName}` require configured HTTP authentication by default and are rate-limited. `/openapi.json`, `/version`, and `/health` are public. HTTP responses are `no-store`.                                                                                                                                                                                                                               |
| Streamable HTTP MCP  | `GET`, `POST`, and `DELETE /mcp` use Streamable HTTP MCP and the same protected HTTP authentication/rate-limiting boundary.                                                                                                                                                                                                                                                                                                           |
| stdio MCP            | Uses the same registry through the MCP SDK stdio transport. Its entry point forces development mode and disables caller API-key authentication; provider requests still need provider credentials.                                                                                                                                                                                                                                    |
| Shared configuration | Search results default to 20; collection entries to 25; comparison defaults enabled; collection estimates default disabled; match threshold/margin default to 0.75/0.05; provider request rate and concurrency default to one per second and one. HTTP caller rate defaults to 120 requests per 60 seconds. Production requires API-key authentication, configured API keys, provider token, and the redistribution-approval setting. |

The HTTP and MCP behavior is defined in [`src/server/http.ts`](../src/server/http.ts),
[`src/mcp/server.ts`](../src/mcp/server.ts), and [`src/mcp/stdio.ts`](../src/mcp/stdio.ts);
configuration is defined in [`src/config/index.ts`](../src/config/index.ts). This specification does
not restate deployment procedures; see [`docs/deployment.md`](deployment.md).

## Evidence limits and metadata boundaries

Relevant local evidence is in `tests/unit/services.test.ts`, `tests/unit/registry.test.ts`,
`tests/unit/pricecharting.test.ts`, `tests/unit/config.test.ts`, `tests/unit/mcp.test.ts`, and
`tests/integration/http.test.ts`. These tests use `MemoryProvider` or mocked HTTP responses. The HTTP
tests exercise Fastify injection, not a deployed service; none access a live provider. The test
evidence therefore does not prove live catalog coverage, provider permissions, semantic intent, or
production readiness.

`npm run metadata:validate` validates this repository's `server.json` and
`examples/central-registry-entry.json` locally. That check does not submit either file to, or prove
acceptance by, the standalone
[source catalog](https://github.com/ashergarland/agent-tool-server-registry/blob/6fa7d51c1b4186688255905ac7ad3f08c0f377fa/CONTRIBUTING.md)
or the separate [Platform Registry](https://github.com/ashergarland/agent-tool-platform). The
example metadata is not a direct catalog submission; do not treat a legacy metadata wrapper as one.

## Change-review checklist (advisory)

For an observable behavior change, propose the affected rule delta and positive and negative
examples before changing behavior. Include the affected owner(s), contract/version, checks and
known gaps; then verify the behavior and synchronize this specification and any affected docs or
runbooks in that same PR. For an internal-only change, explain why it has no observable effect and
include the relevant checks. These are contributor prompts, not additional CI gates.
