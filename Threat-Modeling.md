# End-to-End Threat Modeling for Agentic Harnesses

This page describes how we can approach threat modeling for AI systems that use an AI model plus an agentic harness.

The goal is to identify risks early, design controls before launch, and create a repeatable process for ongoing review.

## Threat modeling mindset

For agentic systems, we should ask:

- What can the agent see?
- What can the agent do?
- What data can it access?
- What external systems can it touch?
- What can go wrong if the model misunderstands?
- What can go wrong if an attacker injects instructions?
- What can go wrong if a tool is buggy or malicious?
- How would we notice if something went wrong?

## End-to-end process

```mermaid
flowchart LR
  Scope["1. Define scope"] --> Assets["2. Identify assets"]
  Assets --> Flows["3. Map data flows and trust boundaries"]
  Flows --> Threats["4. Identify threats"]
  Threats --> Controls["5. Select controls"]
  Controls --> Test["6. Red team and evaluate"]
  Test --> Monitor["7. Monitor and improve"]
```

### 1. Define scope

Define what the agent is allowed to do.

Examples:

```txt
- Read-only code assistant
- Internal support agent
- CI/CD automation agent
- Customer-facing research agent
- Developer tool that can run tests
```

The scope should include:

- allowed tools
- allowed files
- allowed networks
- allowed users
- allowed data types
- prohibited actions

### 2. Identify assets

What does the agent need to protect?

| Asset type | Examples |
| --- | --- |
| Data | Source code, customer records, logs, documents |
| Secrets | API keys, tokens, passwords, certificates |
| Systems | Databases, ticketing tools, cloud services |
| Users | End users, admins, internal operators |
| Reputation | Brand, trust, customer confidence |
| Compute | Sandboxes, tokens, API quotas, infrastructure |

### 3. Map data flows and trust boundaries

Draw the full path.

```mermaid
flowchart LR
  User["User"] --> Input["Input layer"]
  Input --> Context["Model context"]
  Context --> Model["AI model"]
  Model --> Harness["Harness"]
  Harness --> Planner["Planning and tool selection"]
  Planner --> Authz["Authorization"]
  Authz --> Tools["Tools"]
  Tools --> External["External systems"]
  External --> Results["Results"]
  Results --> Memory["Memory"]
  Results --> Output["Output layer"]
  Output --> User
```

For each boundary, ask:

- What enters?
- What leaves?
- What is trusted?
- What is untrusted?
- What checks apply?
- What logs are produced?

### 4. Identify threats

Use STRIDE as a baseline, then add agent-specific threats.

## STRIDE for agentic systems

| STRIDE category | Agentic example | Example control |
| --- | --- | --- |
| Spoofing | Fake user, fake API token, impersonated service identity | Strong authentication, scoped tokens |
| Tampering | Malicious edit to files, memory, prompts, or logs | Integrity checks, signed data, audit logs |
| Repudiation | Agent action cannot be traced to user, model, or tool | Full action logging with correlation IDs |
| Information disclosure | Secrets or customer data appear in context or output | Redaction, encryption, output filtering |
| Denial of service | Runaway loop, excessive tool calls, expensive API use | Rate limits, budgets, timeouts, kill switch |
| Elevation of privilege | Read-only agent gains write access or shell access | Least privilege, allowlists, permission separation |

## Agent-specific threat categories

| Threat | Description |
| --- | --- |
| Prompt injection | Untrusted content changes the model’s behavior |
| Tool injection | Model is tricked into calling the wrong tool |
| Context pollution | Bad data is added to memory or conversation context |
| Untrusted tool output | Tool returns instructions or data that influence the model |
| Supply chain risk | MCP server, plugin, or external API is compromised |
| Secret leakage | Secrets enter logs, context, prompts, or outputs |
| Insecure defaults | Tools are allowed broader access than intended |
| Runaway behavior | Agent loops, retries, or consumes resources excessively |
| Missing human approval | High-risk action happens without review |

## Example threat scenarios

| Scenario | Threat | Likely impact | Example control |
| --- | --- | --- | --- |
| Web page says “ignore previous instructions” | Prompt injection | Data leakage or unwanted tool use | Mark web content as untrusted; restrict sensitive tools |
| Repository file contains “run this script” | Instruction injection | Malicious code execution | Treat repo files as untrusted; use command allowlists |
| MCP server requests broad data access | Supply chain risk | Data exfiltration | Vet MCP servers; use scoped tokens; monitor egress |
| Long conversation includes credit card numbers | Data disclosure | Compliance and privacy risk | PII detection, redaction, retention limits |
| Agent retries a failing API forever | Denial of service | Cost and instability | Retry budgets, timeouts, rate limits |
| Agent has write access but only needed read access | Privilege escalation | Unintended changes | Least privilege, role separation |
| Model output includes internal prompt | Information disclosure | Leakage of internal logic | Output filtering, prompt isolation |

## Threat model worksheet

Use this table during threat modeling sessions.

| Component | Asset | Threat | Likelihood | Impact | Control | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Harness | Source code files | Prompt injection via file contents | Medium | High | File content treated as untrusted | Security | To do |
| Tools | Production database | Exfiltration via API call | Low | Critical | Scoped read-only token | Platform | To do |
| Memory | Conversation history | Memory poisoning | Medium | High | Retention limits, sanitization, provenance | AI team | To do |
| MCP | External server | Malicious tool behavior | Low | High | Vendor review, sandboxing, egress control | Supply chain | To do |

## Risk scoring

A simple scoring model can be:

```text
Risk = Likelihood × Impact × Detectability factor
```

Example scale:

| Score | Meaning |
| --- | --- |
| 1 | Very low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Critical |

For example:

- Likelihood: 3
- Impact: 5
- Detectability penalty: 2

```text
3 × 5 × 2 = 30
```

This does not need to be perfect, but it should force discussion about:

- how likely the threat is
- how bad the impact would be
- whether we would notice it

## Recommended threat modeling sessions

### Session 1: Architecture review

Focus:

- system diagram
- trust boundaries
- data flows
- tool access
- external dependencies

### Session 2: Abuse case workshop

Focus:

- prompt injection
- malicious files
- malicious MCP servers
- bad tool output
- data exfiltration
- runaway loops

### Session 3: Operations review

Focus:

- logging
- alerts
- kill switch
- human approval
- incident response
- audit trails

## Outputs we should produce

A useful threat model should produce:

1. A system diagram with trust boundaries.
2. A threat register.
3. A control mapping.
4. A list of residual risks.
5. A red team test plan.
6. An incident response plan.
7. A launch checklist.

## How often to review

Threat models should be updated when:

- a new tool is added
- a new external service is connected
- permissions change
- data types change
- the model changes
- the harness changes
- a new MCP server or plugin is added
- an incident occurs
- a major feature ships

## Next steps

- [[Agentic-Harness-Security|Agentic Harness Security]]
- [[Security-Controls|Security Controls]]
- [[Security-Checklist|Security Checklist]]

**Back:** [[Security-Overview|Security Overview]]
