# Agent Engineering Skills

Reusable, evidence-driven **Agent Skills** for AI coding assistants (**Codex CLI**, **Claude Code**, **OpenCode**, and **Cursor**).

Each skill is designed to enforce strict engineering workflows, avoid generic fluff or false positives, and produce verifiable, file-and-line-cited outputs.

---

## Available Skills

### `ai-tool-auditor` (`v1.0.0`)

A strict, **read-only static control-verification skill** for auditing the boundary between untrusted LLM/agent decisions and privileged application operations (function calling, tool dispatchers, approval pipelines, and MCP integrations).

**Core guarantees:**
- **Strictly read-only:** Never modifies files, installs packages, runs tests, executes application code, or calls external services.
- **Evidence-backed:** Separates confirmed control gaps from `NOT_VERIFIED` gaps, citing exact repository-relative file paths, line ranges, and symbols.
- **Calibrated verdicts:** Prevents static-audit false positives by distinguishing code-level enforcement failures (`BLOCK`) from uninspectable runtime/deployment settings (`WARN`).
- **Defensive phrasing:** Written in control-verification terminology to run reliably across Codex and Claude safety classifiers without partial-review refusals.

#### Audited Controls (`AT-01` – `AT-10`)

| ID | Control | Core Invariant |
|---|---|---|
| `AT-01` | Tool allowlisting | Only explicitly registered, least-privilege capabilities can execute |
| `AT-02` | Runtime validation | Untrusted arguments and replies cannot violate strict execution schemas |
| `AT-03` | Authentication & authorization | Identity, role, and ownership are enforced server-side independently of prompts |
| `AT-04` | Human-in-the-loop approval | High-risk mutations require separate, operation-bound human confirmation |
| `AT-05` | Prompt injection boundaries | Model output and retrieved data cannot confer execution authority |
| `AT-06` | Data handling & destinations | Sensitive data exposure and code-level outbound destinations stay bounded |
| `AT-07` | Execution, token & cost budgets | Loops, SDK hidden requests (e.g., auto-continuation/retries), and per-actor quotas are bounded |
| `AT-08` | Concurrency & rate limits | Parallelism, reservations, and request bursts remain controlled |
| `AT-09` | Mutation integrity | Writes enforce transactions, locking, concurrency checks, and replay safety |
| `AT-10` | Audit logging | Tool attempts, denials, proposals, and mutations are attributable without leaking secrets |

---

## Quick Installation

Clone the repository once:

```bash
git clone [https://github.com/hassan-developer-7/agent-engineering-skills.git](https://github.com/hassan-developer-7/agent-engineering-skills.git)
```

Then symlink `ai-tool-auditor` into your agent's skills directory:

- **Codex CLI**
  ```bash
  mkdir -p ~/.codex/skills
  ln -sfn "$(pwd)/agent-engineering-skills/skills/ai-tool-auditor" ~/.codex/skills/ai-tool-auditor
  ```
- **Claude Code**
  ```bash
  mkdir -p ~/.claude/skills
  ln -sfn "$(pwd)/agent-engineering-skills/skills/ai-tool-auditor" ~/.claude/skills/ai-tool-auditor
  ```
- **OpenCode / Cursor**
  Reference `skills/ai-tool-auditor/SKILL.md` (along with `references/security-rubric.md` and `references/report-template.md`) directly from your agent workspace or rules config.

---

## Example Prompt (Full-Repository Audit)

Run your coding agent inside the target repository and send:

```text
Load and follow the Agent Skill `ai-tool-auditor` (`SKILL.md` and both files in `references/`).

Perform a defensive, pre-release control verification review of this repository's AI-controlled tool execution.
Verify the actual implementation across backend, shared schemas, frontend, persistence/migrations, and tests rather than assuming controls from the stack.

Operate strictly in read-only mode. Do not modify files, install dependencies, run tests, execute application code, or invoke external services.
Document positive control evidence alongside any confirmed control gaps and separate verification gaps with exact file paths, line ranges, and symbols, then issue the final release verdict.
```

---

## Evaluation & Calibration

`ai-tool-auditor` was empirically calibrated on a production-style full-stack TypeScript monorepo (`NestJS` + `Next.js` + `Prisma` + `@google/genai`) using Codex CLI. Evaluation logs live under `evals/ai-tool-auditor/`:

- Caught hidden SDK-level continuation requests (`@google/genai` `shouldEnableAutomaticContinuation()` defaulting to `true` even when `automaticFunctionCalling` is disabled).
- Caught multi-turn noisy-neighbor amplification against shared global provider quotas.
- Verified `0` false positives across well-enforced controls (`AT-01`–`AT-05`) and strict read-only compliance (`git status --short` clean).

---

## Repository Structure

```text
agent-engineering-skills/
├── skills/
│   └── ai-tool-auditor/
│       ├── SKILL.md
│       └── references/
│           ├── security-rubric.md
│           └── report-template.md
├── evals/
│   └── ai-tool-auditor/
│       ├── test-prompts.md
│       ├── e01-baseline.md
│       └── e01-v0.2-pass.md
├── LICENSE
└── README.md
```

## Roadmap

- `ai-tool-auditor` — Released (`v1.0.0`)
- `spec-to-slices` — Planned (decomposing technical specs into verifiable vertical implementation slices)

## License

MIT — see [LICENSE](./LICENSE).
