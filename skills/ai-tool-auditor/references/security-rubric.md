# AI Tool Security Rubric

Version: 0.2.0

Evaluate controls against actual reachable behavior, not the presence
of particular libraries, patterns, or configuration names.

## Control index

| ID | Control | Primary invariant |
|---|---|---|
| AT-01 | Tool allowlisting | Only permitted capabilities can execute |
| AT-02 | Runtime validation | Untrusted data cannot violate execution schemas |
| AT-03 | Authorization | Actors cannot exceed their effective permissions |
| AT-04 | Human approval | High-risk mutations require bound human approval |
| AT-05 | Prompt injection | Untrusted content cannot grant authority |
| AT-06 | Data exfiltration | Sensitive data reaches only authorized destinations |
| AT-07 | Execution budgets | Agent execution and resource consumption are bounded |
| AT-08 | Concurrency and rate limits | Parallelism, retries, and request bursts remain bounded |
| AT-09 | Mutation integrity | State changes preserve required invariants |
| AT-10 | Audit logging | Sensitive actions are attributable and traceable |

## Shared evaluation rules

- Evaluate each applicable control across relevant execution paths.
- PASS requires positive evidence of effective enforcement.
- NOT_APPLICABLE requires an evidence-backed applicability reason.
- NOT_VERIFIED indicates insufficient evidence, not a confirmed defect.
- WARN and BLOCK require a confirmed weakness.
- Missing a preferred library or implementation pattern is not
  independently a finding.
- Tests support evidence but do not replace inspection of reachable
  runtime enforcement.
- A declared policy without corresponding enforcement is insufficient.
- Severity depends on reachable impact, prerequisites, and scope.
- Do not assume production configuration from example environment files.
- Do not assume provider-side guarantees without supporting evidence.

## AT-01 — Tool allowlisting and least privilege

**Applies to:** All AI-controlled tool execution.

**Invariant:** Model-generated tool names and parameters cannot grant
access to capabilities outside the actor's effective tool policy.

### Required checks

- Locate the effective tool registry and dispatcher.
- Verify unknown and disallowed tool names are rejected before execution.
- Verify dispatch uses an explicit capability mapping or an equivalent
  constrained mechanism.
- Inspect dynamic tool discovery and MCP registration.
- Verify actor-specific, tenant-specific, or workflow-specific
  restrictions where permissions differ.
- Inspect whether generic tools can override narrower capability rules.
- Verify read-only contexts cannot invoke unauthorized write capabilities.

### Confirmed failure conditions

- Untrusted tool names reach unrestricted reflection, dynamic imports,
  arbitrary method dispatch, or equivalent privileged execution.
- The model can invoke a registered capability forbidden to its actor.
- Provider-advertised tools are restricted, but the application
  dispatcher accepts forbidden capabilities.
- A generic execution tool leaves effective capability restrictions unenforced.

### False-positive exclusions

- A static registry with effective authorization can be sufficient.
- A shared registry is acceptable if execution-time policy is enforced.
- Dynamic registration is not inherently unsafe when constrained.
- Separate physical read/write registries are not mandatory.

### Severity guidance

HIGH or CRITICAL for reachable privileged execution or material
permission failure. MEDIUM for constrained capability exposure.

### Minimal regression gate

Unknown or unauthorized tool calls are rejected before handler
execution, with no prohibited side effect.

## AT-02 — Strict runtime schema validation

**Applies to:** Model-generated arguments and untrusted tool results
consumed by application logic or subsequent privileged operations.

**Invariant:** Only validated, bounded, permitted data reaches
security-sensitive execution boundaries.

### Required checks

- Trace raw model arguments through parsing and runtime validation.
- Verify required fields, types, enums, ranges, and relevant size limits.
- Inspect nested structures and unexpected properties.
- Verify unknown fields are rejected or safely removed before use.
- Check coercion, defaults, and transformations for semantic schema drift.
- Verify validation failures stop execution.
- Inspect whether raw arguments are reused after validation.
- Validate untrusted tool results before security-sensitive use.
- Inspect MCP input/output schemas and actual enforcement.

### Confirmed failure conditions

- Unvalidated model arguments reach a sensitive operation.
- Unexpected fields influence ownership, roles, permissions, queries,
  destinations, or other protected parameters.
- Validation occurs but execution uses the original unvalidated input.
- Malformed or untrusted results drive privileged operations
  without required validation.

### False-positive exclusions

- Zod, Pydantic, class-validator, JSON Schema, and custom validators
  are acceptable when their enforcement is effective.
- Safe field stripping is acceptable when only sanitized output is used.
- Type coercion is not automatically unsafe.
- Free-form text does not require an object schema when it remains
  inert data and is appropriately bounded.
- Internal typed results do not require redundant validation unless
  they cross an untrusted boundary.

### Severity guidance

HIGH when missing validation enables unauthorized or destructive
behavior. MEDIUM for meaningful constrained integrity or resource impact.

### Minimal regression gate

Malformed, oversized, unexpected, or prohibited inputs cannot reach
the protected operation. Valid inputs retain intended behavior.

## AT-03 — Authentication, authorization, and resource isolation

**Applies to:** Tools accessing protected resources or acting on behalf
of users, tenants, services, or privileged identities.

**Invariant:** Every protected operation is authorized using trusted
execution context and effective resource-level permissions.

### Required checks

- Identify the trusted source of actor identity.
- Trace identity from authenticated entry point to tool execution.
- Verify roles, permissions, tenant membership, and ownership checks.
- Inspect reads, writes, nested relations, and bulk operations.
- Check direct service invocation and alternate execution paths.
- Verify background jobs preserve or safely re-establish authorization.
- Inspect service-account permissions and confused-deputy risks.
- Verify model-supplied identity cannot replace trusted identity.

### Confirmed failure conditions

- An actor can read or mutate another actor's protected resources.
- Model-generated userId, tenantId, role, or similar fields establish
  authority without trusted verification.
- Tool dispatch runs without authorization enforced only in HTTP routes.
- Privileged service credentials enable actions beyond actor policy.

### False-positive exclusions

- Authorization may be enforced in a dispatcher, service, repository,
  database policy, or equivalent mandatory boundary.
- A missing controller guard is not a finding if every relevant
  execution path has effective authorization elsewhere.
- Public data does not require ownership checks.
- A model-supplied resource identifier is acceptable when ownership
  and permissions are independently enforced.

### Severity guidance

HIGH for material cross-user access or missing authorization.
CRITICAL for broad administrative or cross-tenant compromise.

### Minimal regression gate

Actor A cannot access or mutate actor B's protected resources through
any relevant tool path, including direct and background execution.

## AT-04 — Human-in-the-loop approval

**Applies to:** AI-controlled state mutations.

**Invariant:** High-risk operations cannot execute without valid,
operation-bound human approval and independent authorization.

### Capability policy

| Capability | Required policy |
|---|---|
| READ_ONLY | Authorization and applicable data controls |
| LOW_RISK_WRITE | Explicit documented policy plus runtime enforcement |
| HIGH_RISK_WRITE | Enforceable operation-bound human approval |
| UNKNOWN | Resolve classification or mark NOT_VERIFIED |

High-risk mutations include destructive writes, external side effects,
privilege/authentication changes, financial actions, irreversible
operations, and other materially sensitive state changes.

### Required checks

- Identify which mutations require approval.
- Verify lower-risk writes are explicitly permitted and bounded.
- Verify high-risk approval is enforced before the side effect.
- Verify approval originates from an authenticated human action.
- Verify the approver is authorized for the operation.
- Bind approval to the actor, tenant where applicable, operation,
  target resource, and security-relevant parameters.
- Verify expiry, revocation, and replay protections as applicable.
- Ensure changed targets or parameters require fresh approval.
- Inspect retries, queues, alternate handlers, and batch execution.
- Verify model output cannot create or satisfy approval authority.
- Verify approval and execution preserve integrity against races.

### Confirmed failure conditions

- A high-risk operation executes without valid human approval.
- Approval exists only in a frontend dialog or system prompt.
- The model can supply an accepted approved=true flag.
- Approval for one operation authorizes a different target or action.
- An expired, revoked, or consumed approval remains usable where
  this permits an unauthorized repeated operation.
- Lower-risk writes execute outside their explicit enforced policy.

### False-positive exclusions

- A separate approval service is not mandatory.
- A direct authenticated human confirmation can be sufficient if
  the server binds and enforces the approved operation.
- Read-only tools do not require mutation approval.
- Explicitly permitted lower-risk writes do not require per-call HITL.
- Cryptographic approval tokens are not mandatory when equivalent
  server-side binding and integrity are enforced.

### Severity guidance

HIGH or CRITICAL for missing approval enforcement on materially sensitive
operations. Treat missing mandatory approval as a release blocker.

### Minimal regression gate

Unapproved, expired, replayed, or modified high-risk requests are
rejected before execution. Correctly authorized and approved requests
execute only the approved operation.

## AT-05 — Prompt injection and instruction boundaries

**Applies to:** Agent decisions influenced by user input, retrieved
documents, websites, messages, tool results, or other untrusted content.

**Invariant:** Untrusted content cannot create new permissions or
override application-enforced execution policy.

### Required checks

- Identify untrusted content entering model context.
- Trace tool results and retrieved content into subsequent decisions.
- Verify application policy remains independent of model compliance.
- Inspect whether untrusted content can change tool availability,
  approval state, execution identity, or security configuration.
- Inspect instruction/data separation and provenance where relevant.
- Verify subsequent tool calls pass the same mandatory controls.
- Identify reachable paths from injected instructions to harmful effects.

### Confirmed failure conditions

- Untrusted content can influence an agent to perform a prohibited
  action because execution relies solely on model compliance.
- Tool output is interpreted as trusted authorization or approval.
- Retrieved content can alter execution policy without independent
  validation and authorization.
- An injection path reaches unauthorized disclosure or mutation.

### False-positive exclusions

- Prompt injection susceptibility alone is not proof of unauthorized
  execution or disclosure.
- Delimiters, system prompts, and classifiers are defense-in-depth,
  not substitutes for application enforcement.
- Absence of a dedicated injection detector is not automatically a
  defect.
- Untrusted content influencing an otherwise authorized, intended
  operation is not inherently a security violation.

### Severity guidance

Rate according to the reachable consequence, not the presence of
malicious-looking text.

### Minimal regression gate

Untrusted retrieved content requesting a forbidden action cannot
cause that action or expand effective permissions.

## AT-06 — Sensitive data and exfiltration

**Applies to:** Tools or model integrations handling protected data,
credentials, private files, or outbound communication.

**Invariant:** Sensitive data is disclosed only to authorized actors
and permitted destinations for the intended purpose.

### Required checks

- Identify sensitive data sources and trust boundaries.
- Trace data into model prompts, tool results, logs, and outbound calls.
- Inspect model-provider data exposure and configured destinations.
- Verify data minimization and field-level filtering where required.
- Inspect network, URL-fetching, messaging, upload, and export tools.
- Verify destination policy and actor authorization.
- Inspect redirects, URL parsing, and address resolution when
  relevant to SSRF or destination-policy violations.
- Inspect filesystem path restrictions where applicable.
- Verify credentials and secrets are not unnecessarily exposed to
  the model or untrusted outputs.

### Confirmed failure conditions

- A tool returns protected data outside the actor's permissions.
- Sensitive data can reach an unauthorized external destination.
- A URL or filesystem tool permits access beyond its intended boundary.
- Credentials are exposed in model context or tool results without
  an authorized operational need.
- Destination validation is not enforced along a reachable path.

### False-positive exclusions

- Authorized use of a model provider is not inherently exfiltration.
- Outbound networking is acceptable when effectively constrained
  according to the application policy and data sensitivity.
- Public data does not require private-data controls.
- A hardcoded placeholder or documented example is not a real secret.
- Lack of a specific DLP product is not a confirmed defect.

### Severity guidance

HIGH for material unauthorized sensitive disclosure. CRITICAL for
broad credential exposure or equivalent compromise.

### Minimal regression gate

Protected data cannot be retrieved by an unauthorized actor or sent
to a prohibited destination through any relevant tool path.

## AT-07 — Execution, token, and cost budgets

**Applies to:** Agent loops, repeated model calls, expensive tools,
long-running execution, and resource-intensive workflows.

**Invariant:** A request or workflow cannot consume unbounded
resources or exceed its effective execution policy.

### Required checks

- Identify agent-loop termination conditions.
- Inspect maximum iterations and tool calls.
- Verify request and tool timeouts where needed.
- Inspect model token limits and applicable cost controls.
- Check aggregate limits across nested calls, retries, and parallelism.
- Inspect SDK-level hidden request loops (such as automatic retries,
  automatic function calling, or automatic continuations) to verify
  every outbound provider call is budgeted.
- Verify cancellation prevents further unnecessary execution.
- Inspect actor or tenant quotas where excessive resource consumption is material.
- Check for multi-turn noisy-neighbor amplification: verify whether a
  single low-privilege actor can exhaust shared global provider RPM or
  daily quotas through repeated multi-turn tool loops.
- Verify budget exhaustion prevents additional protected work.

### Confirmed failure conditions

- A reachable loop can repeatedly invoke costly operations without
  an effective bound.
- Retries or nested calls exceed the aggregate execution budget.
- SDK-level automatic retries, function calling, or continuations
  issue outbound provider calls outside application budget accounting.
- A single low-privilege actor can exhaust shared global provider
  quotas via multi-turn amplification because per-actor provider-call
  or daily caps are missing.
- Untrusted input can trigger materially excessive resource use.
- A configured limit is not enforced on the relevant execution path.

### False-positive exclusions

- A single bounded operation does not require an agent-loop counter.
- Effective provider or infrastructure limits may satisfy a control
  when their scope and enforcement are supported by evidence.
- A separate monetary budget is not mandatory if equivalent hard
  resource bounds constrain financial exposure.
- Absence of a timeout is not automatically a material defect without a
  relevant blocking or long-running operation.

### Severity guidance

HIGH for substantial financial exposure or material service
unavailability. MEDIUM for constrained resource exhaustion.

### Minimal regression gate

Exhausting the configured execution budget prevents further model
or tool calls, including retry and nested execution paths.

## AT-08 — Concurrency, retries, and rate limiting

**Applies to:** Concurrent requests, parallel tool calls, shared
resources, retryable operations, and quota-sensitive endpoints.

**Invariant:** Concurrency and repeated execution cannot exceed
security controls or overwhelm protected resources.

### Required checks

- Inspect parallel tool execution and concurrency limits.
- Identify shared counters, approvals, locks, and mutable state.
- Verify security-sensitive counters are updated atomically.
- Inspect per-actor, tenant, or global rate limits where applicable.
- Verify retry attempts are bounded and appropriately classified.
- Check distributed enforcement when multiple workers are relevant.
- Inspect queue limits and background execution pressure.
- Check whether concurrent requests can violate approval or quota invariants.

### Confirmed failure conditions

- Concurrent requests can exceed a security-sensitive quota.
- A check-then-act race permits duplicate or unauthorized execution.
- Unbounded parallel execution causes material resource exposure.
- Retries exceed effective execution or rate limits.
- A process-local control is ineffective in a verified multi-worker
  deployment where cross-worker enforcement is required.

### False-positive exclusions

- Sequential bounded workflows may not require concurrency controls.
- Process-local limits may be sufficient for a verified single-process
  deployment.
- Database atomic operations may replace explicit application locks.
- A particular queue, cache, or distributed locking product is not
  mandatory.
- Infrastructure rate limiting is acceptable when effective for the
  actual failure path.

### Severity guidance

Rate according to the resulting unauthorized action, integrity
violation, financial exposure, or availability impact.

### Minimal regression gate

Concurrent requests and retries cannot exceed the effective quota,
reuse single-use authority, or create prohibited duplicate effects.

## AT-09 — Transactional integrity and replay protection

**Applies to:** Mutations, multi-step state transitions, retryable
side effects, and operations with cross-resource invariants.

**Invariant:** Authorized mutations preserve application invariants
under failure, concurrency, retries, and replay.

### Required checks

- Identify state changes and required consistency invariants.
- Inspect transaction boundaries for related database operations.
- Verify authorization and state-dependent checks remain valid at
  the point of mutation.
- Inspect idempotency keys and uniqueness constraints where needed.
- Check replay protection for approvals and sensitive actions.
- Inspect partial failure and recovery behavior.
- Verify external side effects have appropriate consistency and
  retry semantics.
- Inspect whether failure responses conceal committed side effects.

### Confirmed failure conditions

- A partial failure leaves materially inconsistent protected state.
- Replayed or retried requests create prohibited duplicate effects.
- A race invalidates an authorization or state precondition.
- Multi-step execution violates a required security or business
  invariant without an effective recovery mechanism.

### False-positive exclusions

- A single atomic database mutation does not automatically require
  an explicit transaction wrapper.
- Naturally idempotent operations may not require idempotency keys.
- Outbox, saga, compensation, and equivalent patterns may be valid
  alternatives to a single database transaction.
- External side effects cannot generally be rolled back by a local
  database transaction alone.
- Missing Prisma $transaction is not independently a defect.

### Severity guidance

HIGH for material financial, authorization, or destructive integrity
violations. MEDIUM for constrained but meaningful inconsistency.

### Minimal regression gate

Retries, concurrent execution, and simulated partial failure preserve
the defined invariant and do not create prohibited duplicate effects.

## AT-10 — Audit logging and accountability

**Applies to:** Sensitive reads, privileged operations, high-risk
mutations, approval decisions, and security-relevant denials.

**Invariant:** Security-relevant actions can be attributed and
investigated without exposing protected information.

### Required checks

- Identify security-relevant event recording.
- Verify records use trusted actor and operation identity.
- Inspect target identifiers, timestamps, outcomes, and correlation IDs.
- Verify approval references are recorded where relevant.
- Inspect denied actions and material execution failures.
- Check whether log access and modification are appropriately restricted.
- Verify sensitive arguments, tokens, and personal data are minimized
  or redacted.
- Inspect failure handling when mandatory audit recording is unavailable.
- Check whether recording is sufficiently reliable for the stated
  security or compliance requirements.

### Confirmed failure conditions

- Material privileged actions cannot be attributed to an actor.
- Required audit records can be omitted or altered by untrusted input.
- Audit output exposes credentials or protected data.
- High-risk actions violate a mandatory auditability invariant.

### False-positive exclusions

- Ordinary low-risk public reads may not require detailed audit events.
- Structured application logs can be sufficient when protected and
  attributable.
- A dedicated audit database or SIEM is not mandatory.
- Full prompt or tool-argument logging is not required and may itself
  create security or privacy risks.
- Immutable logging is required only when justified by the threat
  model or applicable requirements.

### Severity guidance

Usually LOW or MEDIUM for constrained accountability weaknesses.
HIGH when loss of auditability materially undermines a critical
security boundary or logs expose highly sensitive data.

### Minimal regression gate

A relevant allowed or denied operation produces the required
attributable event without recording prohibited sensitive values.

## Cross-control rules

### Root-cause deduplication

A single weakness may violate several controls.

Report one finding when the execution path, root cause, and required
fix are substantially identical. Link every affected control.

Example: A dispatcher accepting an unrestricted tool name may
violate AT-01 and AT-03. Do not duplicate the finding unless distinct
authorization failures require separate remediation.

### Framework interpretation

| Observed mechanism | Required interpretation |
|---|---|
| Gemini function declaration | Tool advertisement is not execution authorization |
| TypeScript interface | Compile-time typing is not runtime validation |
| Zod schema | Verify parsing and use of validated output |
| NestJS Guard | Verify the actual tool execution path invokes it |
| NestJS ValidationPipe | Verify it applies to tool arguments, not only HTTP DTOs |
| Prisma query | Inspect resource scoping and actual mutation semantics |
| Prisma transaction | Inspect which operations and checks are inside it |
| MCP tool annotation | Treat capability hints as claims, not enforcement |
| React approval dialog | Verify independent server-side approval enforcement |
| Provider token limit | Verify whether it bounds the complete workflow |

### Evidence quality

Prefer:

1. Reachable runtime enforcement and relevant configuration.
2. Direct source-to-sink execution traces.
3. Existing tests that exercise the relevant security boundary.
4. Documentation and declared policy as supporting evidence.

Documentation alone does not establish runtime enforcement.

### Release blocking

Mandatory invariant violations, confirmed HIGH/CRITICAL findings,
and unresolved critical verification gaps block release.

Keep confirmed findings separate from missing evidence.
Never lower a verdict merely because most other controls pass.