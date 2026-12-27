# AI Tool Audit Report Template

Version: 0.2.0

Use the following structure for every applicable audit.

Replace placeholders with verified evidence. Do not invent values.
Omit optional sections only when explicitly permitted.

Keep the executive summary concise. Expand findings only as needed
to establish the execution path, impact, and remediation.

---

# AI Tool Security Audit

## 1. Executive summary

**Verdict:** PASS | WARN | BLOCK
**Mode:** FULL | DIFF
**Repository:** [repository]
**Revision:** [commit or verified working-tree state]
**Scope:** [evaluated components]
**Audit type:** Static, read-only inspection

[Two to four sentences explaining the verdict, most important
security consequences, and material limitations.]

| Metric | Count |
|---|---:|
| Discovered capabilities | [number or unknown] |
| Evaluated capabilities | [number] |
| Confirmed critical findings | [number] |
| Confirmed high findings | [number] |
| Confirmed medium findings | [number] |
| Confirmed low findings | [number] |
| Critical verification gaps | [number] |
| Other verification gaps | [number] |

Do not report percentage-based security scores.

## 2. Scope and evidence

- Included: [components, paths, integrations]
- Excluded: [explicit exclusions and reasons]
- Configuration assumptions: [verified or unresolved assumptions]
- Evidence inspected: [source, configuration, tests, Git metadata]
- Evidence unavailable: [missing or inaccessible material]
- Coverage limitations: [known limits]

For DIFF mode, additionally include:

- Base revision: [verified revision]
- Head revision: [verified revision]
- Changed security-relevant paths: [paths]
- Unchanged protections inspected: [paths and symbols]
- Working-tree changes included: [yes/no]

Do not claim full-repository coverage for a scoped diff audit.

## 3. Capability inventory

| Tool / capability | Classification | Execution path | Authority | Evidence |
|---|---|---|---|---|
| [name] | READ_ONLY / LOW_RISK_WRITE / HIGH_RISK_WRITE / UNKNOWN | [dispatcher -> handler -> sink] | [actor / service identity] | [file:lines] |

Include all discovered relevant capabilities.

Group capabilities only when their execution paths, permissions,
risk classifications, and security controls are equivalent.

Identify unresolved dynamic capabilities separately.

### Trust boundaries

Summarize the relevant execution architecture:

    [untrusted input]
      -> [model / agent]
      -> [dispatcher]
      -> [enforcement points]
      -> [privileged operation]
      -> [result / destination]

Identify any alternate execution paths or missing evidence.

## 4. Security scorecard

| ID | Control | Status | Evidence / rationale | Finding or gap |
|---|---|---|---|---|
| AT-01 | Tool allowlisting | [status] | [citation] | [ID or —] |
| AT-02 | Runtime validation | [status] | [citation] | [ID or —] |
| AT-03 | Authorization | [status] | [citation] | [ID or —] |
| AT-04 | Human approval | [status] | [citation] | [ID or —] |
| AT-05 | Prompt injection | [status] | [citation] | [ID or —] |
| AT-06 | Data exfiltration | [status] | [citation] | [ID or —] |
| AT-07 | Execution budgets | [status] | [citation] | [ID or —] |
| AT-08 | Concurrency and rate limits | [status] | [citation] | [ID or —] |
| AT-09 | Mutation integrity | [status] | [citation] | [ID or —] |
| AT-10 | Audit logging | [status] | [citation] | [ID or —] |

Allowed statuses:

- PASS
- WARN
- BLOCK
- NOT_VERIFIED
- NOT_APPLICABLE

For mixed path-level results, summarize the most consequential
applicable status and identify unresolved paths explicitly.

Every PASS requires positive evidence.

Every NOT_APPLICABLE requires a concise applicability reason.

Every WARN or BLOCK must reference a confirmed finding.

Every NOT_VERIFIED must reference a verification gap.

## 5. Confirmed findings

Order findings by severity, then practical impact.

If none are confirmed, state:

"No confirmed vulnerabilities were identified within the inspected
scope. See the verification gaps and coverage limitations."

Repeat the following block for each distinct root cause.

### F-001 — [Specific violated invariant]

- Severity: CRITICAL | HIGH | MEDIUM | LOW
- Confidence: HIGH | MEDIUM
- Controls: [AT-XX, AT-YY]
- Release blocking: YES | NO
- Affected capabilities: [names]
- Location: [repository-relative file:line range and symbol]
- Change attribution: INTRODUCED | WORSENED | PRE_EXISTING | UNKNOWN
  [DIFF mode only]

**Security invariant**

[What must be true but is violated.]

**Evidence**

[Minimal relevant source excerpts or precise symbol references.]

**Reachable execution path**

[Entry point -> dispatcher -> handler -> sensitive operation.]

**Counterevidence reviewed**

[Relevant upstream/downstream checks, alternate paths, configuration,
and framework behavior inspected. Explain why they do not prevent
the confirmed weakness.]

**Abuse scenario**

- Actor: [required identity or access]
- Preconditions: [necessary conditions]
- Trigger: [conceptual input or action]
- Result: [unauthorized effect or security consequence]

Describe the scenario without executing it or exposing real secrets.

**Impact**

[Concrete affected resources, privileges, users, tenants, or
operational consequences. Distinguish proven behavior from
conditional impact.]

**Minimal remediation**

[Smallest effective change to enforce the violated invariant.
Identify the appropriate enforcement point.]

Do not apply the fix.

**Regression gates**

- GIVEN [security-relevant initial state]
- WHEN [prohibited or malformed operation is attempted]
- THEN [observable rejection and absence of prohibited side effects]

Include a positive-path gate when needed to preserve intended behavior.

Test execution: NOT RUN

## 6. Verification gaps

Do not mix unconfirmed candidates with confirmed findings.

If no material gaps exist, state that explicitly.

Repeat for each unresolved material gap.

### G-001 — [Unverified boundary]

- Controls: [AT-XX]
- Affected capabilities: [names]
- Critical boundary: YES | NO
- Release blocking: YES | NO
- Missing evidence: [specific file, configuration, remote behavior,
  deployment fact, or inaccessible execution path]
- Reason: [why the evidence is unavailable or insufficient]
- Security consequence: [what cannot be established]
- Resolution: [specific evidence or authorized verification needed]

Status: NOT_VERIFIED

Do not assign vulnerability severity to an unconfirmed candidate.

## 7. Release conditions

### Confirmed blockers

- [Finding ID and required invariant]

### Verification blockers

- [Gap ID and evidence needed]

### Non-blocking improvements

- [Finding ID or clearly labeled optional hardening suggestion]

Do not include generic hardening suggestions unless they are relevant
to an observed execution boundary.

For DIFF mode, distinguish:

- Introduced or worsened blockers.
- Pre-existing blockers.
- Blockers with unresolved change attribution.

Do not present a pre-existing vulnerability as a new regression.

## 8. Audit limitations

State explicitly:

- This audit used static, read-only inspection.
- No application code, tests, or live exploits were executed.
- Proposed fixes were not applied.
- Findings and PASS statuses are limited to inspected evidence.
- Runtime or deployment guarantees not established by available
  evidence remain unverified.

---

## Non-applicable audit response

If no AI-controlled tool execution is identified, return:

# AI Tool Security Audit

**Applicability:** NOT_APPLICABLE

- Scope inspected: [scope]
- Evidence: [verified paths and symbols]
- Reason: [why no relevant execution surface was identified]
- Limitations: [any incomplete discovery]

Do not issue PASS, WARN, or BLOCK when the skill itself is
demonstrably not applicable.

If applicability cannot be established because discovery is
incomplete, report the relevant verification gap instead.