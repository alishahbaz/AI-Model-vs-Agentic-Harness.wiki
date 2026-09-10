# Security Checklist for Agentic Harness Integration

This checklist can be used before launch, during operations, and after incidents.

The goal is simple:

> Make sure the agent can only do what it should do, only to what it should touch, and only in ways we can see and stop.

## Pre-launch checklist

### Scope and threat model

| Item | Done? |
| --- | --- |
| Agent purpose is clearly defined | ☐ |
| Allowed tools are listed | ☐ |
| Prohibited actions are listed | ☐ |
| Trust boundaries are documented | ☐ |
| Data flow diagram exists | ☐ |
| Threat model completed | ☐ |
| High-risk actions identified | ☐ |
| Human approval requirements defined | ☐ |

### Model and input security

| Item | Done? |
| --- | --- |
| Untrusted sources are labeled | ☐ |
| Prompt injection tests performed | ☐ |
| Input validation exists | ☐ |
| Sensitive data redaction exists | ☐ |
| Model output is validated | ☐ |
| Structured tool calls are used | ☐ |

### Harness and tool security

| Item | Done? |
| --- | --- |
| Least privilege enforced | ☐ |
| File access is scoped | ☐ |
| Shell commands are allowlisted or restricted | ☐ |
| Network egress is controlled | ☐ |
| Sandboxing exists for code execution | ☐ |
| Secrets are not in prompts or context | ☐ |
| Tool permissions are documented | ☐ |
| Kill switch exists | ☐ |

### Memory and data security

| Item | Done? |
| --- | --- |
| Memory is encrypted at rest | ☐ |
| Memory is scoped by user or tenant | ☐ |
| Retention limits exist | ☐ |
| Compaction preserves provenance | ☐ |
| Secrets are not stored in memory | ☐ |
| PII is handled per policy | ☐ |

### MCP and external integrations

| Item | Done? |
| --- | --- |
| MCP servers are vetted | ☐ |
| MCP tools are signed or versioned | ☐ |
| MCP permissions are scoped | ☐ |
| MCP calls are logged | ☐ |
| External dependencies are monitored | ☐ |

### Observability and response

| Item | Done? |
| --- | --- |
| Full action logging exists | ☐ |
| Alerts for high-risk actions exist | ☐ |
| Incident response runbook exists | ☐ |
| Red team test results reviewed | ☐ |
| Postmortem process defined | ☐ |

## Operational checklist

Use this regularly.

| Item | Frequency |
| --- | --- |
| Review agent action logs | Weekly |
| Review high-risk tool usage | Weekly |
| Check for permission drift | Monthly |
| Review MCP server changes | Monthly |
| Re-run red team scenarios | Quarterly |
| Review kill switch and alerts | Quarterly |
| Update threat model after major changes | As needed |
| Audit retention and deletion | Monthly |

## Risk-based launch gates

### Minimum gate

Do not launch if:

- there is no kill switch
- there is no audit logging
- there is no least privilege model
- there is no sandbox for code execution
- there is no incident response plan

### Strong gate

Do not launch high-risk agents if:

- prompt injection testing has not been done
- human approval is missing for high-risk actions
- network egress is not controlled
- memory poisoning risk has not been reviewed
- MCP supply chain review is missing

## Quick “can we ship this?” questions

Ask these before enabling a new capability:

1. What can the agent read?
2. What can the agent write?
3. What can the agent execute?
4. What can the agent access over the network?
5. What happens if the model is tricked?
6. What happens if a tool returns malicious data?
7. What happens if the loop runs away?
8. How would we stop it?
9. How would we know it happened?
10. What evidence would we have?

## Example sign-off record

```txt
Capability: Developer code assistant
Date: 2026-06-16
Reviewer: Security team
Threat model reviewed: Yes
Red team results: Passed with findings
High-risk tools: Restricted
Kill switch: Verified
Logging: Verified
Decision: Approved for internal use
```

## Final security principle

A good agentic security posture is not about making the model perfectly safe.

It is about making the system safe even when the model makes a mistake.

```text
Model can reason.
Harness can enforce.
Tools can act.
Policy can block.
Logs can explain.
Humans can stop it.
```

## Back

- [[Security-Overview|Security Overview]]
- [[Threat-Modeling|Threat Modeling]]
- [[Agentic-Harness-Security|Agentic Harness Security]]