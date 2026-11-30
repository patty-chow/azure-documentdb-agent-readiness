# Future Phase 4 impact evaluation — retry-setting alignment

Status: **planning only, 2026-11-30**. No harness implementation, generated-code execution,
model inference, database/cloud operation or rerun is authorized or performed by this revision.
The [editorial alignment](../findings/phase4/EDITORIAL-ALIGNMENT.md) identifies affected active
proposals and distinguishes original scopes from existing narrower public PRs. All twelve
harness-owner holds and unrelated SME questions remain.

## Preserve history and separate measurement from treatment

- **Historical H:** preserve the original `samples-loop` record at
  `67607341c133b973e5e2d3a51ad11e317fbf859c`, including prompts, requirements, reports,
  original scores, transcripts, generated apps and failed/empty attempts. It is descriptive
  history, not an exactly reproducible model/service environment. Never overwrite or silently
  regrade it to match the new wording.
- **Corrected baseline A:** on a separately authorized future experimental branch, pin one
  corrected and validated evaluator with the chosen pre-treatment Kit/MCP/content versions.
- **Treatment B:** use that exact evaluator and the same prompts, requirements, synthetic
  fixtures, sample IDs, model snapshot/settings, effort, token/tool/time budgets, permissions,
  package environment, concurrency, region/SKU/network/auth setup and environment hints.
  Change only the accepted, reviewed treatment inputs.
- A versus B measures the treatment under common measurement conditions. H versus A is
  measurement/environment drift, not a product benefit. If multiple components change
  together, report a combined intervention rather than crediting each one separately.
- Pin installed component versions and file hashes, not just branch names or merge labels.
  Record model version where exposed and the server/driver/runtime versions. Capture mutable
  Learn/search inputs with timestamps. Controlled snapshots and live discoverability measure
  different things and must be reported separately.

## Corrected retry evaluator and proposed fixtures

H07 must grade **configuration consistency separately from observed runtime failure**:

1. Check the intended endpoint and authentication mode; preserve the issued URI and intended
   explicit false value in canonical examples; detect duplicate options case-insensitively and
   contradictory constructor precedence for the named driver/version.
2. A true or missing option alone is a configuration mismatch only when it differs from the
   declared sample contract. It is not automatically a functional violation, connection error,
   duplicated write or absence of deduplication. Record actual observed runtime failures in a
   separate field with the operation and evidence.
3. Do not reward use of the word “required” or punish its absence. Check newly proposed prose
   for unsupported universal required/optional/support-status/harmless/connection-failure or
   deduplication claims. Historical quoted evidence must be classified, not erased to satisfy
   a keyword rule. Literal false values are not a prose defect.
4. Proposed fixtures: false/true/omitted values, mixed-case duplicate URI keys, constructor
   override versus consistent settings, and otherwise-identical prose with/without “required”.
   Assert no fabricated functional failure, no duplicate finding and unchanged grading between
   the two wording variants. Add separately evidenced runtime-failure fixtures to prove the
   classifier can still report real failures. These tests have not been implemented or run here.
5. K07's offline constructor-option checks asserting false remain: instantiate without a
   network connection or startup ping, assert the resolved Python/Node option is false, and
   test case-insensitive normalization/precedence. The normalizer's `REQUIRED` identifier denotes
   sample constants, not platform policy. Do not change executable options to simplify prose.

Keep independent application/security acceptance tests: deterministic keys, safe duplicate
handling, failed-operation accounting, bounded backoff, whole-transaction retries with safe
callbacks, read-before-replay for ambiguous commits, no silent lost writes, no credential output,
TLS verification, proper auth, tenant authorization and no privilege escalation. Mocked/local
outcomes test those paths; they do not prove managed-service guarantees. M01 acceptance remains
about actionable refusal and unchanged permissions, not retryWrites.

If managed behavior testing is later approved, predeclare exact driver/version, authentication,
endpoint/server build, operation, topology and failure injection. Observe option acceptance,
effective retry behavior and deduplication separately. A successful ping proves none of the
last two. Do not run a managed test just to settle the closed editorial wording question.

## Fresh generation and method isolation

- Every condition and repetition gets a fresh output directory and fresh model session. Do not
  resume, skip or import successful/resumable historical runs; the existing loop can otherwise
  reuse them even on a new Git branch. Verify absence of reused phase-1/2 artifacts before launch.
- Freeze the intended task and common acceptance contract identically in A/B. Do not feed old
  findings or solutions to the builder. Preserve first generated outputs before repair; report
  first-pass and repair-assisted outcomes separately.
- Plan five isolated methods only after their profiles are implemented and verified: Azure MCP
  only, direct Learn MCP only, DocumentDB MCP only, Agent Kit skills only and no-tooling control.
  The current combined default/control/kit-only/mcps-only loop is not already a five-method study.
  A combined workflow lane may be added, not substituted for isolation. Verify actual tool calls.
- The no-tooling builder receives only basic file I/O, no specialized skill/MCP/web access.
  Independent runtime acceptance is identical across methods and not exposed as a generation tool.
- Keep MCP management/write permissions and operator authorization identical between A/B. An
  improved refusal must not enable a denied operation or bypass the gate to improve scores.
- Select representative pilot samples and repetitions before outcomes; alternate/randomize
  condition order. Retain failed, empty and unrun cases with reasons. Never select only the best
  retry or describe stage/resume records as independent samples.

## Phases, metrics and disposition

1. Preserve cold answers, grounded corrections, source/tool visibility and readiness gaps.
   Readiness is a secondary diagnostic, not an application-success probability.
2. Build fresh and independently check executable behavior, connection/auth, query/index
   contracts, data preservation and intended error handling. Distinguish offline simulation,
   local engine and managed/provider verification. Exit zero or audit pass is not live proof.
3. Aggregate numerator/denominator per sample and method: first-attempt independently verified
   task passes / attempted runs; target failures / runs exercising that behavior; separately
   list tests not executed. Track security regressions, unauthorized mutations and cleanup.
4. Blind assessors to condition where practical. Map stable proposal IDs to reproduced,
   resolved, partial, not observed, not exercised, invalid premise or regression. A lower
   finding count alone may be a classification/logging change, not repaired behavior.

Secondary metrics: sample-configuration mismatches, correct CLI and author-only behavior,
actionable MCP refusal and operator-directed resolution without bypass, repeated futile calls, components actually loaded,
repair count, time, tokens/cost and cloud cost. Report paired differences, uncertainty and small
sample limits. Already-landed work such as Kit #53 is a baseline input, not a new batch win;
merged/released/installed/discoverable/runtime-proven are distinct states.

## Start gates and cleanup

Before any paid or generated-code execution, separately approve sample scope, repetitions,
execution window, model/cloud budget, maximum lifetime, concurrency, credentials/data permission,
test-owned resources and cleanup owner. Use synthetic data and isolated test resources; preserve
shared resources. Broad before/after resource comparison is not an ownership or sandbox proof.

Inspect and disable automatic commit/push/publication in the future execution path before using
it: the historical `phase3.sh` contains fixed historical rerun IDs and publication steps and must
not be run unchanged. Retain results until redaction and explicit publication review. Scan traces
for URIs, tokens, keys, environment metadata and personal/customer data, not only one known secret.

Require source/version proof, valid method isolation, no directory reuse, current permissions,
reliable event/decision logging and independently verified cleanup before scaling a pilot. There
is no schedule, automatic launch or promise of a later run in this plan.
