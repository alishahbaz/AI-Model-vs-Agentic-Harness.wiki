# Incident Response for Agentic AI Systems

Incident response for agentic AI is different from traditional software response because the system can take actions on its own.

We need to be able to detect, stop, and understand not only bad code behavior, but also bad model behavior, bad tool use, and bad data flow.

## Incident response phases

```mermaid
flowchart LR
  Prepare["Prepare"] --> Detect["Detect"]
  Detect --> Contain["Contain"]
  Contain --> Analyze["Analyze"]
  Analyze --> Eradicate["Eradicate"]
  Eradicate --> Recover["Recover"]
  Recover --> Postmortem["Postmortem"]
```

## 1. Prepare

Before launch, we should have:

- a list of high-risk tools
- a kill switch
- alert rules
- access revocation steps
- log storage
- escalation contacts
- an incident runbook
- a red team test plan

## 2. Detect

Detection signals may include:

| Signal | What it may mean |
| --- | --- |
| Unexpected network destination | Possible exfiltration |
| Access to sensitive file | Data leakage risk |
| Repeated failed tool calls | Loop or bad instruction |
| Privileged action requested | Privilege escalation |
| Secret pattern in output | Data disclosure |
| High token or cost spike | Runaway loop |
| MCP server error spike | Supply chain issue |
| Large data query | Over-broad access |
| Disabled guardrail alert | Configuration drift |
| Prompt injection pattern detected | Active injection attempt |

## 3. Contain

Containment should be fast and reversible where possible.

Actions may include:

- pause the agent session
- disable specific tools
- revoke scoped tokens
- isolate the sandbox
- block network egress
- freeze memory writes
- stop the loop
- disable MCP integrations
- alert security and product owners

### Containment priority

```text
Stop active harm first.
Collect evidence second.
Do not assume the incident is fully contained.
```

## 4. Analyze

During analysis, answer:

- What user or process started the agent?
- What model version was used?
- What harness version was used?
- What tools were called?
- What permissions were granted?
- What data was accessed?
- What external services were contacted?
- What policy checks were triggered?
- Was there prompt injection?
- Was there memory poisoning?
- Was there a supply chain issue?

### Useful evidence

- full session transcript
- tool call logs
- policy decisions
- network logs
- sandbox snapshots
- MCP server logs
- model input and output hashes
- affected file list
- affected API list

## 5. Eradicate

Depending on root cause, eradication may include:

- removing malicious file content
- disabling compromised MCP server
- rotating leaked secrets
- purging poisoned memory
- reverting bad code changes
- revoking over-broad permissions
- patching a harness vulnerability
- removing a malicious prompt template

## 6. Recover

Recovery should be controlled.

- validate the fix
- run regression tests
- verify permissions are correct
- confirm alerts are working
- monitor for recurrence
- gradually re-enable capabilities

## Example incident scenarios

### Scenario 1: Agent exfiltrates data via network

Detection:

- egress to unknown domain
- large outbound payload

Response:

- stop agent
- block egress
- capture payload
- identify tool responsible
- rotate exposed credentials
- review network allowlist

### Scenario 2: Prompt injection causes file deletion

Detection:

- deleted file outside allowed path
- alert for destructive command

Response:

- stop agent
- isolate sandbox
- restore from backup
- inspect source file
- add policy for destructive operations
- require approval for delete actions

### Scenario 3: MCP server behaves maliciously

Detection:

- unexpected API calls
- data access outside scope

Response:

- disable MCP server
- revoke token
- inspect server version
- review supply chain
- add monitoring for MCP tool calls

### Scenario 4: Runaway loop

Detection:

- high token usage
- repeated retries
- no meaningful progress

Response:

- pause session
- apply iteration limit
- review prompt and tool feedback
- add circuit breaker for repeated failures

### Scenario 5: Secret appears in logs or output

Detection:

- secret scanner alert
- PII or token pattern found

Response:

- remove from accessible logs if possible
- rotate secret
- identify source
- add redaction before context
- audit who accessed the data

## Postmortem template

Use this structure after every serious incident.

```txt
1. Summary
   - What happened?
   - When did it happen?
   - How was it detected?

2. Impact
   - Data affected
   - users affected
   - systems affected
   - business impact

3. Timeline
   - detection
   - containment
   - analysis
   - recovery

4. Root cause
   - model issue?
   - harness issue?
   - tool issue?
   - configuration issue?
   - human error?

5. Why controls failed or did not exist
   - missing policy
   - missing log
   - missing alert
   - missing approval

6. Corrective actions
   - immediate
   - short term
   - long term

7. Follow-up
   - owner
   - due date
   - verification
```

## Next

- [[Security-Checklist|Security Checklist]]
- [[Security-Overview|Security Overview]]

**Back:** [[Security-Controls|Security Controls]]
