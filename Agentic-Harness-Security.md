# Agentic Harness Security

The agentic harness is where security becomes operational.

The model proposes actions. The harness decides whether those actions are allowed, how they are executed, and what is logged.

```mermaid
flowchart TD
  Model["Model proposes action"] --> Policy["Policy engine"]
  Policy --> |Allowed| Sandbox["Sandbox or tool runner"]
  Policy --> |Blocked| Deny["Deny and log"]
  Sandbox --> Observability["Observability"]
  Observability --> Memory["Memory"]
  Observability --> Policy
```

## Core principle

The model should not be trusted to enforce its own safety.

The harness must enforce policy.

```text
Model = intelligence
Harness = authority
```

## Security by component

### 1. Model input

Untrusted input can influence the model.

Sources of untrusted input include:

- user prompts
- web pages
- emails
- files
- database records
- tool outputs
- MCP server responses

Security controls:

- mark untrusted content clearly
- separate system instructions from untrusted data
- redact secrets before input
- detect prompt injection patterns
- avoid embedding secrets in prompts
- use input validation where possible

```mermaid
flowchart LR
  Web["Web content"] --> Mark["Mark as untrusted"]
  File["File contents"] --> Mark
  ToolOut["Tool output"] --> Mark
  Mark --> Context["Model context"]
```

### 2. Model output

Model output may be used to drive actions.

Security concerns:

- model asks for the wrong tool
- model includes prompt text in output
- model leaks internal context
- model generates malicious code or commands
- model is tricked into revealing instructions

Security controls:

- use structured tool calls where possible
- validate tool arguments
- schema-check actions
- block unknown tools
- filter sensitive data from output
- treat model output as untrusted until validated

### 3. Tools

Tools are the most direct path from model to real-world impact.

Common tool risks:

| Tool | Risk | Control |
| --- | --- | --- |
| File read/write | Path traversal, secret exposure, data deletion | Path allowlists, sandboxing, read-only mode |
| Shell access | Command injection, destructive commands | Allowlisted commands, sandbox, no root |
| Network access | Data exfiltration, malicious API calls | Egress allowlists, proxy, DLP |
| Database access | Over-broad queries, data leakage | Scoped roles, row-level security, audit |
| Browser/computer use | UI-based injection, unintended clicks | Trusted app allowlists, human approval |
| MCP tools | Malicious or over-permissive external tools | Vendor review, signed tools, scoped permissions |

### 4. Memory

Memory can become a persistent attack surface.

Risks:

- malicious instructions stored in memory
- sensitive data retained longer than needed
- poisoned summaries influence later sessions
- secrets accidentally compacted into memory
- cross-user context contamination

Security controls:

- encrypt memory at rest
- scope memory by user, project, or tenant
- add provenance labels to stored data
- limit retention time
- sanitize before summarizing
- avoid storing raw secrets in memory
- review what compaction preserves

```mermaid
flowchart TD
  Raw["Raw session data"] --> Sanitize["Sanitize and classify"]
  Sanitize --> Store["Encrypted scoped memory"]
  Store --> Retrieve["Controlled retrieval"]
  Retrieve --> Context["Model context"]
```

### 5. Agentic loop

The loop can cause damage if it runs away.

Risks:

- infinite retries
- excessive API calls
- high compute cost
- repeated writes
- escalation from small mistakes
- resource exhaustion

Security controls:

- maximum iterations
- time limits
- token and cost budgets
- rate limits
- anomaly detection
- kill switch
- pause on repeated failures
- human approval for continuing high-risk work

### 6. MCP and external integrations

MCP can be very useful, but it also expands the supply chain.

Risks:

- malicious MCP server
- over-broad tool permissions
- hidden data access
- unmonitored outbound calls
- inconsistent logging

Security controls:

- vendor review
- signed or versioned tools
- least-privilege permissions
- sandboxed execution
- egress monitoring
- audit logs for all MCP calls
- disable unused tools by default

## Prompt injection defense in depth

Prompt injection should not be solved by one filter.

Use multiple layers.

```mermaid
flowchart LR
  In["Untrusted content"] --> Guard1["Input guard"]
  Guard1 --> Ctx["Context with provenance labels"]
  Ctx --> Model["Model"]
  Model --> Plan["Structured tool call"]
  Plan --> Auth["Authorization check"]
  Auth --> Exec["Sandboxed execution"]
  Exec --> OutGuard["Output guard"]
  OutGuard --> Result["Result"]
```

Recommended layers:

1. Classify input sources.
2. Label untrusted data.
3. Restrict tools available for sensitive content.
4. Validate tool calls against policy.
5. Execute in isolation.
6. Monitor outputs for leakage.
7. Require human approval for high-risk actions.

## Human-in-the-loop

Some actions should never be fully autonomous.

Examples:

- deleting data
- production deployments
- financial transactions
- privileged access changes
- sending sensitive data externally
- running destructive shell commands
- changing authentication or authorization settings

Recommended approval model:

| Risk level | Action |
| --- | --- |
| Low | Autonomous with logging |
| Medium | Autonomous with alerts and limits |
| High | Human approval required |
| Critical | Dual approval or manual process |

## Sandbox design

For code execution and file access, use isolation.

Good sandbox properties:

- no access to host credentials by default
- controlled filesystem
- controlled network egress
- limited runtime
- resource limits
- per-session isolation
- audit logging
- ability to snapshot and roll back

## Observability and explainability

Security depends on visibility.

Every agent action should be traceable.

Useful log fields:

```txt
- session_id
- user_id
- model_version
- harness_version
- requested_action
- tool_name
- tool_arguments
- policy_decision
- execution_result
- correlation_id
- cost
- duration
```

This helps answer:

- What did the model ask for?
- Why was it allowed?
- What actually happened?
- Who was affected?
- What evidence do we have?

## Key security posture

A secure agentic harness should feel like:

```text
The model can reason.
The harness can decide.
The tools can act.
The policy can block.
The logs can explain.
The humans can stop it.
```

## Next

- [[Security-Controls|Security Controls]]
- [[Incident-Response|Incident Response]]
- [[Security-Checklist|Security Checklist]]

**Back:** [[Threat-Modeling|Threat Modeling]]
