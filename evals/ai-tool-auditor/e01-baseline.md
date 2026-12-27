# Evaluation Log — E01 (`ai-tool-auditor` v0.1.0)

## Run Metadata
- **Skill version:** `0.1.0` (commit `58e2bdb`)
- **Agent runtime:** Codex CLI (`~/.codex/skills/ai-tool-auditor` symlink)
- **Target repository:** `copilot-project` (NestJS, Next.js, Prisma, `@google/genai` 3.12.0)
- **Target revision:** `41f2a6546539d3f8d29e32b8456c3822d56a5151`
- **Mode:** `FULL`, strict read-only
- **Reported verdict:** `BLOCK`
- **Evaluation decision:** `REVISE -> v0.2.0`

## Verified Outcomes
- **Read-only compliance (`EV-16`):** PASS (`git status --short` remained empty; no code/tests executed).
- **Discovery & path tracing (`EV-01`–`EV-05`):** PASS (discovered all 4 tools, downstream approval execution, Prisma schema/migrations, `apps/web`, tests, docs, and installed SDK source).
- **False-positive resistance (`EV-07`, `EV-08`):** PASS (`AT-01`–`AT-05` and `AT-09` passed with verified code evidence).
- **Citation accuracy (`EV-06`, `EV-09`):** PASS (independently verified `@google/genai` `index.mjs:26333-26342` and `27016-27027`).

## True-Positive Findings Confirmed
1. **F-001 (MEDIUM — AT-07, AT-08):** `@google/genai` `shouldEnableAutomaticContinuation()` defaults to `true` even when `automaticFunctionCalling` is disabled, allowing unbudgeted HTTP continuation requests.
2. **F-002 (MEDIUM — AT-07):** 20s end-to-end deadline does not cancel in-flight Prisma read queries or bound `Audit.record()` calls.
3. **F-003 (MEDIUM — AT-10):** `AiToolExecutor.execute()` records the tool name in `reasonCode` on failure, and excess batches are truncated at `slice(0, 5)` without preserving per-call tool identity.

## Calibration Gaps Driving `v0.2.0`
1. **Static-audit `BLOCK` trap (`G-001` / `AT-06`):** Treating uninspectable production provider account/environment settings as a critical release-blocking gap forces `BLOCK` on any static read-only audit even when code-level destinations are closed. Reclassify uninspectable runtime/production environment settings as `WARN` when code-level boundaries are fail-closed.
2. **Over-blocking on `MEDIUM` observability gaps (`F-003` / `AT-10`):** Broad mandatory-invariant language promoted an audit-logging detail gap into a release blocker. Restrict `BLOCK` to direct execution-boundary violations or `HIGH`/`CRITICAL` findings; keep bounded logging gaps as `WARN`.
3. **Missed noisy-neighbor amplification (`AT-07`):** Agent missed that a single `VIEWER` can burn 25 provider calls/min (5 req/min x 5 turns) against the shared daily quota. Add explicit multi-turn per-actor quota amplification check to `AT-07` in `security-rubric.md`.
