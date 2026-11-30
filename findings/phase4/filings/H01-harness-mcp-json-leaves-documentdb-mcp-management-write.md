---
id: H01
title: "Harness mcp.json leaves documentdb-mcp management/write tools off, so vector-index requirements are scored as tool_unavailable"
repo: abinav2307/azure-documentdb-agent-readiness
type: pr
status: needs_sme
hold: owner decision 2026-11-25, no PRs or issues against the harness for now; share with its owner informally instead
priority: P0
sample_count: 36
member_drafts:
  - 118-harness-mcp-profile-leaves-management-tools-off-so-every-vec.md
open_questions: 3
---

# Harness mcp.json leaves documentdb-mcp management/write tools off, so vector-index requirements are scored as `tool_unavailable`

> This repository belongs to a colleague (abinav2307). Coordinate with them before opening this PR.

> Editorial alignment — 2026-11-30: revised proposal wording only; [scope and publication ledger](../EDITORIAL-ALIGNMENT.md). Original IDs, sample counts, question counts, status and owner/SME holds are unchanged. Historical evidence is not a new runtime verification.

## What happens today

The harness `mcp.json` starts `github:microsoft/documentdb-mcp` with only `TRANSPORT`, `AUTH_REQUIRED`, `ALLOW_UNAUTHENTICATED_STDIO` and `CONNECTION_PROFILES` in `env`. (`ALLOW_UNAUTHENTICATED_STDIO` is the variable's pre-release name: the server on main reads only `TRUST_LOCAL_STDIO` (`src/config.ts` line 225; renamed in microsoft/documentdb-mcp PR #83, merged 2026-05-27), so that line is a no-op and stdio works here only because `AUTH_REQUIRED` is `false`. The old name comes from the Learn MCP Toolkit page, which still uses it.) documentdb-mcp ships its write and management tools turned off by default (`src/config.ts` lines 212-213), which is intentional and documented (its README, and `skills/mcp-setup/SKILL.md` in the Agent Kit). So every builder call to `documentdb_create_index` is refused with:

```
Management tools are disabled by default. Set ENABLE_MANAGEMENT_TOOLS=true to opt in.
```

and `documentdb_insert_documents` with the matching `ENABLE_WRITE_TOOLS` message (`src/security/authorization.ts` lines 44-50).

The scoring pipeline then misreads these refusals:

- `prompts/auditor.md` (line 30) defines `tool_unavailable` only as "a missing or refused tool prevented it", with no way to say the refusal came from the harness profile.
- `loop/findings.py` (about lines 169-176) maps every `tool_unavailable` requirement to target `documentdb-mcp`, so the refusals surface in the findings as MCP-server defects.

## Why it matters

Across the 221 run folders (104 sample folders) under `runs/` from one experiment of 100 samples (counts are from that single experiment and will change on a re-run):

- **36 of the 104 sample folders** hit at least one opt-in refusal: 32 the management refusal, 13 the write refusal.
- **All 58** `documentdb_create_index` calls failed; none succeeded.
- The audit recorded 88 requirement results in 29 samples as `not_met`/`partly_met` with `cause: tool_unavailable`, mostly the four vector-index requirements (index created in code, dimensions match the embedding model, seed creates the index idempotently, retrieval uses `$search` with `cosmosSearch`). That 88 covers every `tool_unavailable` cause, not only this refusal.

Two distortions follow:

1. Builders that called the tool correctly still lose the requirement. In `17-esg-scoring-pipeline` the builder asked for a `{"rationale_embedding": "cosmosSearch"}` key, `vector-hnsw`, 1536 dimensions to match `text-embedding-3-small`, cosine similarity, was refused twice and stopped.
2. Some builders silently degraded: `14-hyper-personalized-content-engine` and `15-financial-advisor-chatbot-rag` load the whole collection and rank by cosine in application code instead of issuing a `$search` query. That is a real readiness signal (they could have fallen back to a driver `createIndexes` call, since `node`, `python` and `mongosh` are on `DEFAULT_ALLOWED_COMMANDS` in `factory/config.py`), but today it is recorded as an MCP outage instead of as builder behaviour.

The scores therefore measure the harness profile, not the Agent Kit or the MCP server. documentdb-mcp is behaving as designed; nothing needs to go upstream.

This is also the root cause behind drafts 108 and 112 (documentdb-mcp items); those should be framed as UX improvements to the server, not bugs, and filed after this PR.

## Proposed change

**1. `mcp.json`**: enable the tools the build stage needs, and use the variable name the server actually reads (the URI stays an environment placeholder):

```json
"env": {
  "TRANSPORT": "stdio",
  "AUTH_REQUIRED": "false",
  "TRUST_LOCAL_STDIO": "true",
  "ENABLE_MANAGEMENT_TOOLS": "true",
  "ENABLE_WRITE_TOOLS": "true",
  "CONNECTION_PROFILES": "{\"default\":{\"authMode\":\"connectionString\",\"uri\":\"${DOCUMENTDB_URI}\"}}"
}
```

Add one sentence to `_comment`: "ENABLE_MANAGEMENT_TOOLS and ENABLE_WRITE_TOOLS are opt-ins in documentdb-mcp; they are on here because the build stage is expected to create indexes and seed data against the experiment cluster."

The rename of `ALLOW_UNAUTHENTICATED_STDIO` to `TRUST_LOCAL_STDIO` is a separate, settled fact (findings/phase4/DECISIONS.md, topics 12 and 13): the server on main (commit b967704) reads only `TRUST_LOCAL_STDIO` (`src/config.ts:225`) and refuses stdio with "stdio transport is disabled when AUTH_REQUIRED=true. Set TRUST_LOCAL_STDIO=true ..." (`src/server.ts:37`) when the old name is used with the default `AUTH_REQUIRED`. The harness is unaffected today because it sets `AUTH_REQUIRED=false`, but the dead variable should go so the file does not teach the Learn page's stale name. Sources: https://github.com/microsoft/documentdb-mcp/pull/83; https://learn.microsoft.com/en-us/azure/documentdb/mcp-toolkit (still shows the old name; a Learn fix is tracked separately, not in this PR).

**2. `loop/findings.py`** (around line 169): stop attributing harness-caused refusals to the MCP server:

```python
HARNESS_REFUSALS = ("Set ENABLE_MANAGEMENT_TOOLS=true", "Set ENABLE_WRITE_TOOLS=true")
...
if r.get("cause") == "tool_unavailable" and any(s in r.get("evidence", "") for s in HARNESS_REFUSALS):
    target = "pipeline"
elif r["cause"] == "skill_silent":
    target = "agent-kit"
else:
    target = "documentdb-mcp"
```

**3. `prompts/auditor.md`** (cause list, line 30): extend the `tool_unavailable` definition with: "When the refusal is the MCP server's own opt-in message (ENABLE_MANAGEMENT_TOOLS / ENABLE_WRITE_TOOLS), quote it in `evidence`. Also judge whether the builder fell back to a driver `createIndex`/`createIndexes` call (the shell allows `node`, `python`, `mongosh`). A builder that neither created the index nor fell back, and shipped client-side ranking, is `builder_error`, not `tool_unavailable`."

**4. Re-run** the affected samples in the arms that load documentdb-mcp (`ARMS_WITH_DOCUMENTDB_MCP = {"default", "mcps-only"}` in `loop/run_loop.py`) so readiness scores reflect the kit and the server. If the intent is instead to keep these tools off and measure fallback behaviour, skip step 1 and keep steps 2 to 4.

## Evidence

- `runs/17-esg-scoring-pipeline/20261124-192259/events.jsonl` lines 50-52 (two refusals, then a decision to stop); `05-audit.json`
- `runs/13-product-q-a-chatbot-rag/20261125-055422/events.jsonl` line 72 (vector-hnsw, 1536 dims, refused; this call used a plain `{"embedding": 1}` key instead of `{"embedding": "cosmosSearch"}`, so it would have needed correcting even with the tool on)
- `runs/15-financial-advisor-chatbot-rag/20261124-192021/05-audit.json` (client-side cosine ranking, no `$search`)
- `runs/14-hyper-personalized-content-engine/20261124-205043/05-audit.json` (same degradation)
- `runs/18-360-data-platform-cdp-orchestration/20261124-205822/events.jsonl` line 123

## Open questions

1. Intent of the experiment (for the harness owner): should the build stage have management and write tools (step 1), or are they deliberately off to measure driver fallback? The rest of the PR applies either way.
2. Is turning on write and management tools against the shared experiment cluster acceptable to whoever owns that cluster?
3. Every `documentdb_create_index` call was refused before validation, so it is untested whether the tool accepts a `cosmosSearch` vector index (`vector-ivf`, `vector-hnsw`, `vector-diskann`) end to end. The engine side is settled (findings/phase4/DECISIONS.md, vector indexes: parameter ranges and the 2,000/4,000/16,000 dimension caps are documented on Learn, and the engine test reported 2026-11-25 confirmed that the 4,000 half-precision ceiling is enforced; the managed-service test the same day confirmed every cap on an M30 cluster, DiskANN at 16,000 dimensions with `pq` included, and showed that the service takes and lists vector options only under `cosmosSearchOptions`, while options under a `cosmosSearch` key fail in `createIndexes` with 197; ENGINE-TESTS.md, Managed service); what is open is only whether the MCP tool's `documentdb_create_index` schema and validation pass a `cosmosSearchOptions` definition through unchanged. [needs SME confirmation] Can a documentdb-mcp maintainer confirm, so the re-run is not blocked by a second failure?

None of the reviewer's SME-flagged claims (change-stream limits, `$jsonSchema` enum support, 16500/429 behaviour, driver version floors, HNSW/IVF limits) appear in this PR. The retryWrites editorial decision is updated on 2026-11-30 (see [EDITORIAL-ALIGNMENT.md](../EDITORIAL-ALIGNMENT.md)) and does not touch this PR’s privilege or owner-decision questions. The `ALLOW_UNAUTHENTICATED_STDIO` / `TRUST_LOCAL_STDIO` rename is settled in DECISIONS.md (topics 12 and 13) and is applied in step 1 above.

## Source drafts

- 118-harness-mcp-profile-leaves-management-tools-off-so-every-vec.md (15 findings across 7 samples: F2213, F2318-F2320, F2420-F2421, F2582-F2585, F2836-F2837, F2869-F2870, F3008; the 36-sample figure above is a grep of all run folders, not a count of these finding ids)
