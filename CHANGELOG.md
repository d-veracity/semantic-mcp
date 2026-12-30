# Changelog

All notable changes to `@dveracity/semantic-mcp`. The package is a stdio
wrapper over the dVeracity REST API and is also mounted by the backend at
`https://api.dveracity.com/mcp`; a response-shape change is made in the backend
and documented here because this package is where agents read the contract.

## 0.9.2 — 2026-12-08

### Changed
- `ofp_search_entities`: the description now states the modeling fact agents
  were missing — gases and pollutants (methane/CH4, CO2, N2O) are reference
  members of `common-entities/emission-component` linked from
  `emission-statement` and `global-warming-potential`, not separate
  gas-specific entities.
- `compliance_policy_register`: `schema_gaps` entries whose field references
  an `fgas/*` entity carry a `note` naming it as the F-gas analogue
  (Reg (EU) 2024/573): CH4 quantification is already covered by
  EmissionComponent + EmissionStatement; only operational workflow entities
  (LDAR, venting/flaring, inactive-well plans) are missing.
- `validate_data`: the canonical PACT path is documented in the tool contract.
  `standard: "pact"` with `version: "3.0.3"` accepts raw WBCSD PACT
  ProductFootprint wire JSON — a single object or `{"data":[...]}` — and the
  backend returns wire-schema, Open Footprint and active-policy verdicts
  together in one call. The tool description now says so; agents previously
  had to discover the path by trial.

### Added
- `ofp_search_entities`: reference-member indexing (backend response shape).
  Queries match the vendored `referenceMembers.keys` with a gas alias map
  (methane ↔ CH4, carbon dioxide ↔ CO2, nitrous oxide ↔ N2O, sulfur
  hexafluoride ↔ SF6). A vocabulary hit adds `matchedReferenceMembers`
  (`{vocabulary, key, entity, related}`) and surfaces the defining entities in
  `entities` — `q=methane` no longer answers `total:0`. A zero-hit operational
  term (LDAR, fugitive, flaring, venting) returns a `hint` separating supported
  CH4 quantification from the missing workflow entities. The canonical Open
  Footprint model files are unchanged; this reads the vendored index only.
- `ofp_models`: `modelingPatterns.pollutantQuantification` — the
  EmissionStatement → EmissionComponent (keyed by gas, e.g. CH4) join path with
  EmissionActivity, UnitOfMeasure and GlobalWarmingPotential, derived from the
  vendored relationships.
- `validate_data`: `options.asOf` (RFC 3339) overrides the wall clock for
  deterministic future-date tests (causal-date and reporting-period mandates).
  The options object is `.strict()`: an unknown option key is a schema error,
  not a silently ignored parameter.

### Fixed
- `ofp_validate`: the caveat no longer lists unit coherence under "Not
  checked". It has run since 0.9.1 (#605); the README table was corrected then
  but this caveat was missed.
- `validate_data`: the lead no longer says "non-Open-Footprint standard" —
  PACT is OFP-aligned and now validated here.
- `compliance_policy_register`: the lead now states the read intent first — it
  reads the published release register of one approved policy and registers,
  creates or approves nothing. The annotations (`readOnlyHint: true`,
  `idempotentHint: true`, `compliance:read`, a `GET`) were already correct.

Catalogue copy was trimmed to stay inside the directory's 20 KB tools/list
budget (the options schema, the PACT caveat, the longer register lead and the
gas-modeling sentence spend it): the semantic_query example clause, the
ofp_model_provenance field list, the duplicated billing_status caveat, the
credits_balance parenthetical and smaller caveat redundancies on the ofp_*
tools. Titles, price text and the restricted surface are unchanged;
package copy tests 77/77 and the hosted contract fixture pass.

This publishes nothing. Per PUBLISHING.md the version bump and the vendored
archive are a reviewed monorepo PR; tagging the mirror and the registry publish
stay founder-only.

## 0.9.1 — 2026-11-23

Documentation only. No tool, schema or response shape changed in this package;
the behaviour described below is the backend's, and it is recorded here because
this file and the README are where agents read the contract.

### Changed
- `ofp_validate`: `unit_coherence` **runs**. It was documented in the catalogue
  table as `not run` / `not_implemented`, which stopped being true when dVE #605
  deployed on 2026-11-23, so the table said the opposite of what the service
  does. The check is the composite foreign key
  `(Unit Of Measure ID, Physical Quantity Type ID)` that the OFP schema declares
  on the parent Unit Of Measure and that no database constraint enforces. It
  reports a unit that does not measure the declared quantity, a base unit of
  another dimension, and — as a warning, not a violation — conversion parameters
  that disagree with the published dictionary. The parameter comparison is made
  on the converted value, never on the quadruple, because `(A,B,C,D)` and
  `(kA,kB,kC,kD)` are the same conversion.

  It is narrow, and the table now says how. A record that refers to a unit by a
  deployment-local reference-data key (`…UnitOfMeasure:mrv01-h:…`) is reported
  `unit_key_not_dereferenceable`, never coherent: resolving that key against the
  record it names needs a data plane, the same wall `referential_integrity`
  reports as `no_data_plane`. A record that states its own unit code and
  quantity type — a `Unit Of Measure` record — is judged in full. Ten reasons
  are published for the cases it cannot judge, and an unpublished quantity type
  is silence, not permission.

  Verified live on 2026-11-23 by the GHGP conformance suite's `UOM-COH-01`..`07`
  against `api.dveracity.com`; `factor_provenance` and `materiality` remain the
  two catalogue entries that report `not_implemented`.



### Added
- `ofp_convert` (free): pass-through to `POST /api/v1/ofp/convert`. Answers the
  execution contract's shape `{success, value, unit, provenance}` at the top
  level, not the `withSource` envelope. A refused conversion (422:
  `unresolved_unit`, `incompatible_dimension`, `assumption_required`,
  `invalid_conversion_parameters`) is returned as normal tool result data —
  the body is the answer, not a transport error. Cross-dimensional conversions
  (volume→energy, volume→mass) require a declared assumption; the service does
  not do CO2e. An optional `dictionary` pin (`[<dictionary>@]<version>`) is
  honoured or refused, never silently ignored.
- `ofp_units` (free): pass-through to `GET /api/v1/ofp/units`. Quantity-first
  discovery: no arguments lists quantity types, `quantity` lists its units
  (`detail=full` for conversion factors, `limit`/`offset` to page), `code`
  resolves one symbol or alias. Unambiguous case/notation variants resolve;
  unresolved codes answer 422 with candidates, also passed through as data.
- Both tools use the existing `ofp:read` scope; no OAuth consent change. The
  catalogue grows from 25 to 27 tools.

### Changed
- Tool card copy trimmed to keep `tools/list` under the 20 KB directory budget
  with 27 tools (leads and caveats tightened across the catalogue; every
  pinned guardrail fragment kept). Long-form units guidance lives in the
  README's new "Units of measure" section.
- `ofp_model_provenance` lead now describes the extension packs the snapshot
  publishes (synced from the monorepo).
- `credits_balance` removal promise reworded to 0.9.x; the tool still works.

## 0.8.3 — 2026-11-02

### Changed
- Tool descriptions fit the Claude Connectors Directory token budget: no
  description is over 1,000 characters and the hosted `tools/list` is under
  20 KB. The long "what it checks / does not check" prose moved to the fields
  that already report it per call (`checked`, `checks_not_run`,
  `schema.coverage`), and the lead sentence and every caveat remain.
- Catalogue metadata is advertised once: the human title at the tool's top
  level (not repeated in `annotations.title`), `securitySchemes` at the top
  level (not repeated in `_meta`), and no `$schema` dialect on each input
  schema. Argument descriptions keep only what the argument name cannot say.
- Tests enforce the limits on both surfaces: the package catalogue and the
  hosted `tools/list` envelope (billing tools, `_meta.pricing` and idempotency
  hints included).

## 0.8.2 — 2026-11-01

### Security
- `GET /authorize` no longer mints an authorization code before the user signs
  in. It stores a pending request server-side and redirects with an opaque
  `request` handle; the code is minted only after the user authenticates and
  approves consent, and denying consent returns `error=access_denied` with the
  state. The handle is rejected by `/token`, and no consent URL, template or
  log line contains a code.

### Added
- Every tool carries a human-readable `title` (also `annotations.title`) and a
  description that begins "Use this when…", keeping the existing caveats. The
  registry description is now the 98-character summary of Open Footprint
  validation, EU CBAM records and verified methane data.
- Every offer in `billing_plans` and in 401/402 bodies carries
  `approvalRequired` and `approvalReason`. Credit packs and memberships need a
  human checkout; Explorer does not.
- `billing_plans` lists certification (500 credits / $5, charged when a
  certification succeeds) and VaaS as an admin-granted plan with no price or
  checkout: `selfServe: false`, `howToObtain`, `contactUrl` and `unlocks`.
  Credit packs now state that buying credits does not change the account tier.
- Plan-gated tools add `_meta.pricing.plan_required_ref: "billing_plans#vaas"`;
  the VaaS 403 carries `selfServe`, `howToObtain`, `contactUrl`, `unlocks` and
  the approval fields from the same entry.

### Changed
- The server card, `initialize` `serverInfo` and commerce-restricted clients
  each get an app description written for that surface, and the instructions
  begin with a paragraph on when to use dVeracity. The web llms.txt and agent
  manifest match.
- `credits_balance` is deprecated in favour of `billing_status`; it keeps
  working until 0.9.

## 0.8.1 — 2026-10-31

### Added
- `_meta.pricing.plan_required` on plan-gated tools (`compliance_policies`,
  `compliance_policy`, `compliance_policy_register`, `compliance_evaluation`,
  `compliance_evaluate`). Their `amount` is 0 because calls are included in the
  plan, not because any account may call them; the field names the minimum tier.
- A certification price in the REST manifest: `POST /api/v1/vaas/certify`
  costs 500 credits ($5), charged in full only when certification succeeds.
- `params._meta.idempotencyKey` on a `tools/call`, as an alternative to the
  `Idempotency-Key` header on the hosted `/mcp` request. Both reach the metered
  REST call; when both are sent they must match, and a mismatch is refused with
  a JSON-RPC `-32602` error before the tool runs. Metered tools advertise
  `_meta.idempotency` (`{ header, parameter, maxLength }`).
### Changed
- Tool descriptions name plans that exist on the pricing page (Explorer, VaaS,
  API, Enterprise) and point a `payment_required` caller at `offers[]` /
  `checkoutUrl` instead of telling it to "top up credits".
- `offers[]` no longer lists VaaS as a membership. The tier still exists
  (compliance tools still carry `plan_required: "vaas"`, and credit packs and
  certification are unchanged); VaaS is granted by administration or paid per
  call, so naming it as a purchasable membership pointed agents at a checkout
  most deployments cannot open. `billing_subscribe` accepts `api` or
  `enterprise` only.
- An offer whose price is not configured omits `usd` instead of sending
  `null`, so a client never renders a blank price or a checkout for a plan the
  deployment cannot sell.
- `billing_purchase` no longer promises a `paymentLink`: it always returns
  `checkoutUrl` and adds `paymentLink` only when the deployment configures one.

## 0.8.0 — 2026-10-31

Discovery-to-payment: an agent can read the catalogue and its prices before it
has a credential, then send a human to the right checkout when a call needs
one. It can also step up its OAuth grant for a tool that needs a scope it has
not approved yet. Validation semantics and verdict wording are unchanged.

### Added
- `_meta.pricing` on every tool definition:
  `{ unit: "credit", amount, usd }`, where `amount` is 0 for a free tool.
  The hosted endpoint substitutes the deployment's billing values; the stdio
  package uses the same defaults and environment overrides as the backend.
- `billing_plans` (anonymous on the hosted endpoint), `billing_status`,
  `billing_purchase` and `billing_subscribe`. The two checkout tools return a
  URL for a human; nothing charges until that page is completed, and a
  subscription is always marked `approvalRequired`.
- `Idempotency-Key` support on the metered REST routes: a retried call with the
  same key is charged once and replays the original result. A different body
  under the same key is refused. The hosted `/mcp` endpoint forwards the header
  from the JSON-RPC request to the loop-back call.
- Every tool declares OAuth `securitySchemes` at the top level and in `_meta`,
  generated from one `TOOL_SCOPES` map shared with the hosted scope gate.
- Hosted OAuth callers missing a tool scope receive an HTTP 200 tool error
  with `_meta["mcp/www_authenticate"]` and the HTTP challenge header. Mixed
  batches retain allowed results; missing/invalid credentials still get 401.
- Explicit reauthorization displays and approves the union of the requested
  scopes and the same user's active grants for that client. Existing grants
  are never upgraded automatically. `id_token_hint` is ignored (no ID tokens).

### Changed
- `initialize` and `tools/list` succeed without credentials on the hosted
  endpoint. Every account-scoped `tools/call` still requires OAuth or
  `X-Api-Key`; the 401 now also carries `checkoutUrl` and `offers[]`.
- A 402 now carries `checkoutUrl` and `offers[]` alongside the existing
  `balance`, `needed` and `purchaseUrl`.
- An OAuth authorize request with no `scope` issues the Explorer set
  (`ofp:read`, `semantic:templates`, `compliance:read`) rather than every
  scope. Clients that need a metered tool request its scope explicitly, and
  the step-up challenge names it.

### Fixed
- Refresh requests cannot expand the stored grant: escalation returns
  `invalid_scope`, omitted scopes retain the grant, and subsets narrow it.

### Release
- Founder publication only. The backend installs the bundled 0.8.0 npm
  archive so hosted tools/list does not depend on prior npm publication.

## 0.7.0 — 2026-10-21

The CBAM release: an agent can now execute a named, approved compliance
policy and read the audit record back. Until this version the surface could
read a policy and its Rego but had no operation that ran *that* policy — the
generic OFP validator was not proof that the regulation-derived rules ran.

### Added
- `compliance_evaluate` — executes one approved policy (`policy_id` is
  required; the tool never fans out over frameworks and never falls back to
  the OFP validator) against one record and returns a four-valued decision
  (`passed`, `denied`, `unevaluable`, `error`), the per-check outcomes with
  the rule reference and verdict, `missing_inputs`, `remediation`, the policy
  version/approved hash/loaded module hash, and a `coverage` block naming the
  provisions the policy does not encode. `allow` is true only for `passed`.
  The result is persisted as an audit record. A policy that cannot load, has
  a hash mismatch or yields zero checks answers HTTP 422 with
  `decision: "error"` — the tool returns that body as `isError` so an agent
  sees why instead of retrying a transport failure. Requires the
  `compliance:evaluate` scope; paid plans only.
- `compliance_evaluation` — reads one stored evaluation by id. Scoped to the
  caller: another account's id answers "not found" exactly like an unknown
  one. Requires `compliance:read`.
- `compliance_policy_register` — the published release register: every
  extracted provision with its legal reference, review verdict, disposition,
  rendered treatment, status (`enforced`, `attested`, `unsupported`,
  `informational`) and the approved hash/version/effective date. Requires
  `compliance:read`.
- OAuth scope `compliance:evaluate`, with its consent-screen description.
  Connectors authorised before this version must be re-authorised to call
  `compliance_evaluate`.

### Changed
- `compliance_evaluate` is the first tool that is not read-only: it executes
  a policy and stores the audit record (`readOnlyHint: false`,
  `idempotentHint: false`, `destructiveHint: false`). Every other tool keeps
  its existing annotations.

## 0.6.4 — 2026-10-19

One new check in the `ofp_validate` response, from the external adversarial
evaluation of the hosted connector: of the defects planted in a synthetic
refinery record, a wrong calculation was the one that needed no data plane, no
registry and no policy to catch, and nothing on this surface caught it.

### Added
- `calculation_reproducibility` — where a record carries a quantity, an emission
  factor value and a stated CO2e result, `quantity × factor = result` is
  reproduced within 1% and a record that contradicts itself is rejected as a
  `calculation_reproducibility` violation carrying `expected`, `received`,
  `tolerance` and the three `inputs` it read. Inputs resolve from the model
  (the emission-measure role, a `… Factor Value`, a `… CO2e …` result) or from
  the e-ledger vocabulary the guardrails read (`quantity_value`,
  `emission_factor_value`, `co2e_kg`). The tolerance is the one
  `CalculationAccuracy` and the ISO 14064 quantification policy already use.
- Four skip reasons for it: `no_calculation_inputs`, `calculation_inputs_incomplete`
  (naming which of the three are absent), `ambiguous_calculation_inputs` (the
  record fills one slot more than once, so the check declines rather than picks)
  and `calculation_inputs_unparseable`.

### Fixed
- **A structurally valid emission-ledger record was impossible to express.**
  Every identifier pattern in the v5 Emission Ledger block of the vendored model
  carried one escape level too many: the compiled regex asked for a literal
  backslash where the identifier alphabet meant a word character, so all 35 of
  them matched nothing at all, and a well-formed `Direct Emission ID` drew a
  `pattern_mismatch` however correct it was. Fixed upstream in openfootprint
  (commit `5280d83`) and re-vendored here. `schemaValid` is now reachable as
  `true` on a carbon-measure record, and the red-team corpus asserts it on three
  of them.
- **The `value_range` description stopped naming a count.** The same re-vendor
  brought openfootprint#90, which bounds 32 numerics across the Circularity and
  product-life-cycle surfaces, so `value_range` now runs on those entities and
  `assuranceLevel` can reach `schema-and-value` there. The description says the
  check runs where the model declares a bound and points at `checked` — which
  stays true when the next model release moves the number again. The pinned
  count had already gone stale once and been corrected once.

### Notes
- The check is self-referential and says so. It catches a record whose own
  numbers do not multiply out; `factor_provenance` and `referential_integrity`
  still report themselves as not run, because a reproduced calculation is a
  self-consistent record, not a verified one.
- `assuranceLevel` is unchanged in meaning: the ladder stays gated on
  `value_range`, so a record that reproduced its arithmetic without a declared
  bound still reads `schema-only`. `checked` is the precise list.
- The vendored Open Footprint snapshot moves from `f8b20dd` to `5280d83` —
  eleven upstream commits, of which two change responses: the pattern fix above,
  and #90 (Circularity bounds, and the reporting period re-paired as
  `period_start`/`period_end` so `temporal_consistency` reads it). The ref and
  commit are recorded in `ofp-source.json` and served by `GET /api/v1/ofp/meta`.

## 0.6.3 — 2026-10-14

Descriptions only; no tool, argument or response-shape change
(d-veracity/dVE#375).

### Fixed
- `ofp_validate` no longer hard-codes "one field in the model declares a bound
  today, so this check runs only there". That was true at openfootprint 8f48698,
  where `Emission Statement.Quantity` was the only bounded field. Since
  openfootprint#90 the served snapshot declares bounds across the Circularity
  surfaces and their canonical mirrors, so `value_range` runs on many entities —
  confirmed firing on `Circular Flow Statement`. The stale card understated the
  tool: an agent reading it concluded range checks almost never run. How many
  fields declare a bound moves with the snapshot, so the description now points at
  `checked` and `schema.coverage.constraintsDeclared` on each response instead of
  naming a number — the same move 0.6.1 and 0.6.2 made for the domain, entity and
  ambiguous-name counts.
- `ofp_validate` no longer enumerates the `checks_not_run` reason vocabulary. The
  card listed twelve reasons; the validator can emit eighteen, and
  `validity_pair_incomplete` was observed in a real response. An agent matching on
  the documented list would read a genuine reason as unknown. That vocabulary
  belongs to the validator and grows with it, so the card now says to read
  `reason` and `detail` off the response.
- README's semantic-code paragraph no longer hard-codes "660 of 813 canonical
  fields", "one generic code covers 255 fields" or "only about 16%". The served
  snapshot reports 1268 of 1421 annotated fields, a largest `fieldCount` of 31 and
  `preciseShareOfAnnotated` 0.793 — the skew that paragraph described no longer
  exists, and it now points at `summary.precision`. README is in the npm `files`
  whitelist, so this was the `ofp_validate` defect verbatim in a second shipped
  place.
- README's check table completes its reason column (`validity_pair_incomplete`,
  `validity_values_unparseable`, `reference_ids_unparseable`,
  `policy_source_missing`, `policy_package_unparseable`) and drops the
  "Status in 0.5.7" column header, which made a table describing current
  behaviour read as historical.
- `lib/tools.js` comments no longer say "16 tool definitions", "all 16" and "the
  four no-argument tools". There are 18 tools and 6 of them take no arguments —
  `test/tools.test.js` had been asserting 18 all along.
- `ofp_semantic_code`'s example is no longer `ofp-sustainability:5.1_3.1`, which
  the served snapshot does not carry at all — an agent copying the example got an
  empty result. Ported verbatim from d-veracity/semantic-mcp#30, which fixed this
  on the mirror on 2026-10-08 while the monorepo copy still held the dead code;
  without the port, this release's monorepo→mirror sync would have reverted it.
  Note for whoever picks the next example: the replacement `9.102_1.102` now
  reports `fieldCount: 12` against a served `preciseFieldThreshold` of 10, so it
  sits above the threshold and draws the generic-code caution that
  `ofp_semantic_code` itself warns about. The text claims nothing about precision,
  so it is accurate as written and is left alone here.

### Added
- A unit test that fails when any tool or argument description matches a
  hard-coded model census: a digit or a spelled-out number attached to *fields*,
  *entities* or *domains*, plus the exact "one field" phrasing. It catches all
  four occurrences of this bug class ("eight domains", "239 entities", "48 entity
  names", "one field … today") and leaves alone the legitimate numbers a card also
  carries — argument limits, a default page size, version strings, and the
  `ofp_semantic_code` threshold, which is fixed in the backend rather than read
  off the snapshot.

### Checked against the served snapshot and left alone
- `ofp_entity`'s "`Country` is in four" and README's "only seven publish policy
  guardrails" are both still true (`Country` appears in Common Entities, Facility
  Structure, Organizational Structure and Product Life Cycle; the sector index
  reports `sectorsWithPolicies: 7`). Both already point at a served value for the
  real count, so neither is stale — rewording true text is not this release's job.
- `advisories` still carries only `deprecated_field`; `valid` is still served and
  still `removalNotBefore: 0.6.0`; `ofp_semantic_code`'s "more than ten fields"
  still matches the backend's `fieldCount > 10` caution threshold; `didYouMean`'s
  "up to three canonical candidates" still matches `MAX_SUGGESTIONS`.

## 0.6.2 — 2026-09-30

Descriptions only, from the external recheck of 0.6.1.

### Fixed
- `ofp_entity` no longer hard-codes "48 entity names are defined in more than
  one domain" (the served model reports 49; it moves with the snapshot). The
  description now points at `ambiguousNameCount` in the `ofp_models` summary.
- `compliance_policy` says that a row which never went through approval (a
  retired seeded stub) answers "not found" like a draft — matching the backend,
  which now applies one eligibility predicate to the catalog and the detail
  lookup.

## 0.6.1 — 2026-09-30

Descriptions only; no tool, argument or response-shape change except one
argument narrowed to the values the server actually accepts. From an external
health check of the hosted endpoint (d-veracity/semantic-mcp#26).

### Fixed
- `ofp_models` and `ofp_search_entities` no longer hard-code "eight domains" and
  "239 entities". The served snapshot has reported nine domains and 262 entity
  entries since OSDU Common was vendored; the counts live in the `ofp_models`
  summary and follow `ofp_model_provenance`.
- `validate_data.schemaCategory` is now an enum of the two categories the server
  serves, `masterData` (default) and `referenceData`, instead of free text that
  had to be guessed (`reference-data` fails to resolve).
- `compliance_policy` no longer says a policy returned without retained Rego has
  "rules still enforced by the platform". It is not loaded into the policy
  engine; the backend response now carries `enforcement` saying whether its
  structured validation rules are still evaluated (d-veracity/dVE#296).

## 0.6.0 — 2026-09-15

Two new tools, and the first tool scope that is not on the free plan.

### Added

- **`compliance_policies` / `compliance_policy`** — the regulation-derived
  corpus: rules AI-extracted from a regulation (EU Green Bonds, CSRD/ESRS, …)
  and approved by a dVeracity admin. Until now the only Rego an agent could
  reach was the Open Footprint sector guardrails (`ofp_policies`), which cite
  no regulation by design — an agent asked "which regulation does this rule
  implement" could only answer *none*. Now it can read the corpus that does.
  - Approved policies only. Drafts and rejected policies are never returned;
    a draft id answers "not found" exactly like an unknown id.
  - Paid plans only (VaaS and above). A free account gets an actionable
    "plan required" error naming the plan, not data. Tier-gated, not
    credit-metered.
  - Rego is served from the durable approved copy, never from a draft. A
    policy approved before its source was retained comes back without Rego
    and `rego_unavailable: source_not_retained`.
  - `compliance_policy` carries `extracted_rules`, `inputs` (record types and
    fields the Rego reads) and `provenance` (source regulation document,
    extraction model/confidence, approval time, policy hash).
- **Scope `compliance:read`.** New OAuth scope; the consent screen describes
  it as a paid-plan scope. **An existing connector authorisation does not
  carry it** — remove and re-add the connector (Claude) or re-authorise
  (ChatGPT) once to pick it up. The other 16 tools are unaffected.
- The client now turns a plan-gate 403 (`requiredTier`) into an actionable
  error for the agent, the same way it already does for 401/402/scope.

Backend counterpart: dVE #260 (admin-only policy API, durable Rego) and
dVE #261 (`/api/v1/compliance`, scope, tier). Design and decisions: dVE #258.

## 0.5.7 — 2026-09-13

No runtime change: `index.js` and the three files under `lib/` are
byte-identical to 0.5.6, sha256-checked against the published tarball. This
release exists because the previous one could not have been published again the
same way.

`scripts.test` was `node --test test/`, and Node's test runner only recurses
into a directory argument on Node 20. On Node 24 it treats it as a module path,
looks for `test/index.js`, and fails with `MODULE_NOT_FOUND`. The mirror's CI
pins Node 20, so the script stayed green across five releases — while
`publish.yml` has to run Node 24, the only LTS line whose bundled npm clears
the OIDC floor of 11.5.1. The break surfaced in a dry run of npm's OIDC
trusted publishing rather than mid-release, which is what the dry run is for:
dispatching `publish.yml` at a version already on the registry makes
`npm publish` fail with E403 on the duplicate, after the workflow has already
proved it can reach the registry.

### Changed

- **`scripts.test` is now `node --test test/*.test.js`.** The shell expands the
  glob, so one script works on Node 20 and Node 24 alike. Same five files, same
  35 tests, all passing. `test/conformance/` holds only `.md`, `.json` and
  `.py`, so the narrower glob skips nothing.
- **First release published through npm trusted publishing (OIDC),** replacing
  an automation token typed into a pseudo-terminal. Provenance is now recorded
  automatically, and there is no long-lived token left to leak, expire, or
  demand a browser 2FA challenge in CI.
- **README's check-catalogue heading is stamped 0.5.7.** The table underneath
  is unchanged, because the behaviour it describes is unchanged; it is shipped
  in the tarball, and a superseded release number in a heading is exactly the
  kind of claim that reads as stale the moment the version is bumped.

## 0.5.6 — 2026-09-11

The `ofp_validate` description went stale the same way, and in the same
sentence, as the one 0.5.5 fixed — one release later. dVE #238 made
`value_range` run for the first time, because openfootprint#53 gave the model
its first declared numeric bound. The description still told agents the
opposite: "WHAT IT DOES NOT CHECK in this release: value ranges (the model
declares none, so a negative quantity passes)". A negative quantity is now
rejected. That is worse than a merely outdated sentence, because the example it
gave is the first thing an agent would try.

### Changed

- **`ofp_validate` description now matches the deployed checks.** Value ranges
  move out of "what it does not check" into "what it checks", scoped to where
  they actually run: a bound is enforced where the model declares one, and
  exactly one field in the model declares one today. The "does not check" half
  keeps the residue that is still true — a field whose model declares no bound
  still passes an out-of-range quantity, reported per call as
  `no_range_declared` or `no_numeric_fields`. Neither half claims more than the
  response reports, so the instruction to read `checked` stays load-bearing.
- The README check table follows, and its `value_range` row now reads like the
  rows for the other checks that run. `value_range` also joins the rule-id
  list: a breach is reported as `rule: "value_range"` with `bound` as the
  discriminator (`minimum` | `maximum`), not under two private rule names of
  its own — which is what made it unmatchable before.

### Server-side changes this description now reflects

These are live in the API (`POST /api/v1/ofp/validate`); this package carries no
logic of its own for them.

- `value_range` runs where the vendored model declares a bound. The bound is
  the model's own, declared in
  [openfootprint#53](https://github.com/d-veracity/openfootprint/pull/53) and
  vendored here as `8f48698`; dVE
  [#238](https://github.com/d-veracity/dVE/pull/238) made the validator emit it
  under the catalogue's own name. Reported as defect 1 of
  [openfootprint#48](https://github.com/d-veracity/openfootprint/issues/48),
  probe E1. The sealed conformance suite went from `6/7 detected` to `7/7
  detected` against the deployed endpoint, with the 44/44 mismapped and 8/8
  corpus tiers unchanged.
- `assuranceLevel` is no longer pinned to `schema-only`. Every level above it
  requires `value_range` in `checked`, which never happened before, so
  `schema-and-value` and `schema-value-and-policy` were both unreachable.
  `schema-and-value` is confirmed returned on an `Emission Statement`. No level
  changed meaning.
- `deprecated_field` advisories read the model's own `deprecated` /
  `supersededBy` markers wherever the index carries them, and say which they
  used via `basis` (`model_marker` | `model_description`). Scanning the
  description prose remains the fallback for an index that predates the marker.
  The advisory set did not change: across the 29 entities that carry a
  deprecated field, the marker yields the same fields prose did — zero
  symmetric difference over all 813 of their fields — and it resolves 18
  successors where prose resolved 16: 12 the same, 4 more, none lost.

### Fixed

- `PUBLISHING.md` told the next publisher to expect `13/13`. The suite has been
  35 tests since `test/tools.test.js` was ported in 0.5.5. It also omitted the
  `npm install` this package needs inside the monorepo, without which six tests
  fail on Zod/SDK internals and look like real breakage. Both corrected, with
  the failure signatures written down so they are recognisable next time.
- Two CHANGELOG headings still read "unreleased" for versions npm published on
  2026-09-07 (0.5.3) and 2026-09-10 (0.5.5). Dated from npm's own publish
  times.

## 0.5.5 — 2026-09-10

The `ofp_validate` tool description had gone stale: it still told agents that
temporal consistency was not checked, three releases after it was. A tool
description is the only thing an agent reads before deciding what a result
means, so a stale one understates the product to exactly the audience the
product is for. This release resynchronises the description, the README and the
package with what the validator actually does, in one bump rather than three.

### Changed

- **`ofp_validate` description now matches the deployed checks.** It moves
  `temporal_consistency` and `enum_membership` out of "what it does not check"
  and into "what it checks", narrows the `referential_integrity` caveat to what
  is still true (keys are pattern- and member-checked, never resolved against
  live records), and lists the full `checks_not_run` reason vocabulary:
  `not_implemented`, `no_data_plane`, `no_range_declared`, `no_numeric_fields`,
  `no_validity_pair`, `no_members_published`, `no_reference_field_supplied`,
  `schema_not_run`, `no_sector_supplied`, `no_policy_published`,
  `not_applicable`, `unevaluable`.
- The description and README now also cover `didYouMean` on `unknown_field`
  warnings, `schema.normalisations`, and the `advisories` array. None of these
  are new in this release; all three shipped without the description following.

### Server-side changes this description now reflects

These landed in the API (`POST /api/v1/ofp/validate`) and are live; the package
carries no logic of its own for them.

- `temporal_consistency` — a validity period whose end precedes its start is
  rejected, and datetime granularity is compared across the pair
  ([semantic-mcp#7](https://github.com/d-veracity/semantic-mcp/issues/7), probe E3/E4).
- `enum_membership` — a foreign key into a vocabulary that publishes its members
  is checked against that set, so a well-formed identifier for a referent that
  does not exist is caught (semantic-mcp#7, probe E6).
- `didYouMean` and `schema.normalisations` on unknown fields
  ([semantic-mcp#6](https://github.com/d-veracity/semantic-mcp/issues/6)).
- `advisories` with `deprecated_field`, severity `warning`, naming a `successor`
  only where the model names one
  ([semantic-mcp#8](https://github.com/d-veracity/semantic-mcp/issues/8), probe E7).

### Fixed

- `test/tools.test.js` was on the public mirror only. Its `lib/tools.js` change
  shipped here as 0.5.4, but the test that guards it did not come with it, so
  the next monorepo→mirror sync would have deleted it. Ported, per the drift
  check in `PUBLISHING.md`.

## 0.5.4 — 2026-09-08

### Fixed
- Unknown tool arguments are rejected instead of silently stripped. Every tool is
  now registered from `z.object(shape).strict()` via `registerTool`, so a mistyped
  key answers `-32602` naming the key rather than running the tool with `{}` —
  which had inverted answers (`ofp_search_entities {"query": …}` returned the same
  unfiltered listing as no argument) and could misreport a mistyped `sectorId` on
  `ofp_validate` as `no_sector_supplied`, a provenance defect in an assurance chain.
  All 16 published `inputSchema`s now carry `additionalProperties: false`, including
  the four no-argument tools. Top-level `title` is set natively by `registerTool`.
  Ported from d-veracity/semantic-mcp#13 (external QA: #11).

## 0.5.3 — 2026-09-07

Response contract for `ofp_validate` ([semantic-mcp#5](https://github.com/d-veracity/semantic-mcp/issues/5), FR-2 + FR-5).
Absence of a check must never read as a pass.

### Changed

- **`valid` → `schemaValid`.** `schemaValid` is the structural verdict
  (`null` when the structural check could not run). `valid` is **deprecated**:
  it keeps its 0.5.0 meaning unchanged and ships alongside `schemaValid` for the
  rest of the 0.5.x line, with a `deprecations` entry in every response
  (`key: "valid"`, `severity: "warning"`, `replacement: "schemaValid"`,
  `removalNotBefore: "0.6.0"`). Removal no earlier than **0.6.0**. Decided in
  [#1](https://github.com/d-veracity/semantic-mcp/issues/1), option A — no clean break.
- `checked` names the guardrail check `sector_policy` (was `policy`), so the
  same name appears whether it ran or not.

### Added

- `checks_not_run`: every catalogued check that did not run, with a `reason`
  and usually a `detail`. The catalogue is `schema`, `value_range`,
  `unit_coherence`, `temporal_consistency`, `referential_integrity`,
  `factor_provenance`, `materiality`, `sector_policy`; each is in exactly one of
  `checked` / `checks_not_run`. Reasons: `not_implemented`, `no_data_plane`,
  `no_range_declared`, `no_numeric_fields`, `schema_not_run`,
  `no_sector_supplied`, `no_policy_published` (detail names the sector status,
  e.g. `planned`), `not_applicable`, `unevaluable`. This generalises the
  existing `policy.ran` / `reason` / `message` pattern; the policy block itself
  is unchanged.
- `assuranceLevel`: `schema-only` | `schema-and-value` |
  `schema-value-and-policy` | `full`. Each level requires every check beneath
  it to have run. `none` is emitted in the one case outside the four, when the
  structural check itself could not run.
- `severity` on every violation (`error`) and warning (`warning`).
- The `ofp_validate` tool description and README now state what the check does
  and does **not** cover in this release.

### Unchanged

- Every violation rule id and field string from 0.5.0
  (`required_field_missing`, `pattern_mismatch`, `format_mismatch`,
  `type_mismatch`, `primary_key_missing`, `enum_violation`, …).
- `unknown_field` stays a per-field **warning** with its round-trip message
  ([#3](https://github.com/d-veracity/semantic-mcp/issues/3), closed as moot).
- `schema.*`, `policy.*` and `credits_charged`.

## 0.5.2

- Top-level `title` on every tool (Claude Connectors review criteria).

## 0.5.1

- MCP tool annotations on all 16 tools; `repository` points at the public mirror.

## 0.5.0

- Public mirror of `@dveracity/semantic-mcp`.
