# Retry-setting editorial alignment — 2026-11-30

## Current direction and scope

Keep explicit `retryWrites=false` values (including driver-specific spelling) in examples and
preserve service-returned endpoint/authentication settings. Remove the universal requirement,
optionality, support-status and no-deduplication explanation rather than substituting another
blanket claim. Do not claim that true is harmless or that it alone causes connection errors.
When explanatory text is needed: “This example uses the connection settings returned for the
selected endpoint.” Application retry, idempotency, ambiguous-write outcomes, whole-transaction
retry, TLS, credential handling and authorization safeguards remain independent.

[DECISIONS.md](DECISIONS.md#current-editorial-override--2026-11-30) supersedes the old editorial
conclusion while preserving dated source/version observations. Issue #767 is source/issue-scoped
evidence, not a universal managed-service guarantee. The [SME question index](SME-QUESTIONS.md)
closes only the editorial dispute; detailed runtime guarantees and unrelated questions remain.

This revision changes **22 of 44 active filing bodies**: 19 substantive wording changes and
three small cleanups. IDs, statuses, holds, member drafts, sample counts and question counts
remain unchanged. The other 22 active bodies, 135 historical drafts, `filings/merged/` archive,
`runs/`, engine-test reports and source/harness code remain unchanged. A filename ending in
`-merged.md` in the active directory denotes a consolidated proposal, not an upstream merge.

## Active-body disposition

| ID | Editorial revision | Independent work retained |
|---|---|---|
| H01 | Small cleanup of irrelevant resolved boilerplate | MCP privileges, experiment intent and owner hold |
| H05 | Sample contract keeps false without support/deduplication rationale | Idempotent retries, prompt/schema and security contract |
| H07 | Configuration mismatch separate from observed runtime failure; no required-keyword reward | Source relevance, deduplication of audit findings, owner hold |
| H12 | Placeholder retains false and returned settings | Lockfiles, offline tests, issued-string observations |
| K01 | Delete rationale; sample-consistency comments and CI framing | Endpoint selection, false values, TLS and host fixes |
| K03 | Small cleanup of resolved boilerplate only | Entra/OIDC, credentials, authorization and sensitive-data rules |
| K04 | Remove retry-setting mechanism claim from checkpoint explanation | Durable outbox/checkpoints, replay and idempotency |
| K07 | Factory/table/comments describe sample configuration; qualify retry mechanisms | Constructor false-option tests, normalizer, bounded helpers, transaction guards |
| K10 | Sample-scaffold comment and consistency contract | URI, environment and README consistency, secrets |
| K11 | Do not import draft 102's obsolete opening rationale | Atomic writes, schemas, Decimal128 and idempotency |
| K23 | Remove setting rationale from seed guidance/comment | Bounded idempotent bulk retries, failed-operation accounting, local/managed separation |
| K27 | Sample options only; local behavior remains a separate question | Password handling, MCP provenance/gates and local target distinction |
| K34 | Delete planned rationale replacement | IaC author-only mode, CLI and tooling work |
| L01 | No request to declare a universal platform requirement | Tested driver matrix, explicit options, scoped runtime questions |
| L02 | Small cleanup: standard string retained, support rationale removed | Vector-search recipe and index work |
| L03 | Separate sample configuration from runtime semantics | Transactions, concurrency, bounded retry and ambiguous outcomes |
| L04 | No mandatory-setting explanation or never-retries claim | Idempotency, bulk accounting and bounded retries |
| L05 | Remove requirement rationale and retry option from auth troubleshooting | False examples and actual auth/ALLOWED_HOSTS diagnostics |
| L06 | Remove mandated rationale paragraph entirely | Product/resource/host disambiguation and connection settings |
| L07 | Table and override guidance use sample consistency | URI, explicit false variants, credentials and evidence-scoped behavior |
| L08 | Remove copied requirement explanation | Transaction, TTL and window-function reference work |
| L11 | Fixed declared test configuration, not requirement rationale | Offline/local/managed tiers, no toggling options to conceal flakes |

The small cleanups are H01, K03 and L02. No other active proposal is included merely because
it mentions generic retries, deduplication or a security requirement. All twelve H01–H12
harness filings remain under their original owner hold, even when their metadata says ready.

## Publication ledger — separate from original proposal scope

These six Kit/MCP PRs already exist; this planning revision does not create, modify, merge or
claim release of them. The links identify the public review boundary, not proof that the full
original consolidated proposal is implemented. Open PRs can change after this dated snapshot.

| Original filing | Existing public PR | Narrower published scope / residual plan |
|---|---|---|
| K01 | [Agent Kit #56](https://github.com/Azure/documentdb-agent-kit/pull/56) | Connection guidance and sample settings; a separate in-place editorial revision is under review. Do not copy the full historical K01 body or its rationale. |
| K34 | [Agent Kit #57](https://github.com/Azure/documentdb-agent-kit/pull/57) | Author-only versus deployment mode; the broader original CLI/restore proposal is not wholly shipped. Restore recipe was left out. |
| K10 | [Agent Kit #58](https://github.com/Azure/documentdb-agent-kit/pull/58) | Configuration/README consistency and secret-safe initialization, not every original scaffold/model default. |
| K25 | [Agent Kit #59](https://github.com/Azure/documentdb-agent-kit/pull/59) | Installation/provenance versus MCP readiness, not a future marketplace or automatic-update implementation. K25 body is outside this editorial edit set. |
| K36 | [Agent Kit #60](https://github.com/Azure/documentdb-agent-kit/pull/60) | Scoped, relevant, authorized MCP verification; no permission relaxation or denial bypass. K36 body is unchanged here. |
| M01 | [DocumentDB MCP #115](https://github.com/microsoft/documentdb-mcp/pull/115) | Capability/refusal descriptions and authorization boundaries; merged 2026-11-30, commit `99e93f4a9e12fed70c89fc72e6e253fdef36a728`. Merge does not establish release or installed-client availability. M01 body is unchanged here. |

Existing false-setting corrections in NoSQL docs #1001/#1005, Azure-Samples #96 and Agent Kit
#53 remain historical inputs, not new wins from this planning revision. Existing Kit #51/#52
URI/claim cleanups are not reverted. The six open framework-docs PRs
[#1028](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1028),
[#1030](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1030),
[#1031](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1031),
[#1032](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1032),
[#1033](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1033) and
[#1034](https://github.com/MicrosoftDocs/nosql-docs-pr/pull/1034) are separate editorial work,
not implementations of all L01–L11 proposals. Their current revisions and checks are owned by
their reviewers; this branch makes no claim that they have completed.

## Preservation and future execution

This is a planning-only branch from `samples-loop` at
`67607341c133b973e5e2d3a51ad11e317fbf859c`, targeting `samples-loop`, not default branch `main`.
Historical scores and transcripts are not regraded or overwritten. The
[future impact protocol](../../loop/RETRY-IMPACT-PLAN.md) applies the same corrected evaluator
to baseline A and treatment B, with fresh outputs and equal prompts, model settings and budgets.
No paid/model/cloud run is authorized by this document.

`FILINGS.md` and the appended `PLAN.md` note were patched manually. Their generators
`loop/phase4_filings.py` and `loop/phase4_plan.py` do not preserve these annotations; neither
was run or changed. Preserve/reconcile the annotations before any later regeneration.
