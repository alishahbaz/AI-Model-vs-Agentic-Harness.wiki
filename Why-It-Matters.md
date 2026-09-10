# Why It Matters

The distinction between **AI model** and **agentic harness** matters because it helps explain why AI products perform differently.

```mermaid
flowchart LR
  Product["Product performance"] --> Model["Model quality"]
  Product --> Harness["Harness quality"]
```

A product is not just:

```txt
Which model is inside?
```

A better question is:

```txt
Which model is inside, and which harness is it using?
```

## Why the same model can behave differently

A model may be brilliant in one product and stuck in another.

The harness determines:

- what tools the model can use
- how much context it can keep
- whether it can search the codebase
- whether it can run tests
- whether it can verify its own work
- how long it can keep trying
- what safety rules apply
- how failures are handled

```mermaid
flowchart TD
  Model["Same Model"] --> WeakHarness["Weak Harness"]
  Model --> StrongHarness["Strong Harness"]

  WeakHarness --> W1["Limited tools"]
  WeakHarness --> W2["Poor memory"]
  WeakHarness --> W3["Little verification"]

  StrongHarness --> S1["Rich tools"]
  StrongHarness --> S2["Good memory"]
  StrongHarness --> S3["Continuous verification"]
```

## Why recent capability gains are exciting

Many recent improvements in AI products come from better harnesses.

This includes:

- better file tools
- better terminal access
- better code search
- better context compaction
- better planning loops
- better testing
- better screenshot verification
- better reviewer models
- better project instruction files

The models are also improving.

But the harness is improving too.

```mermaid
flowchart LR
  Improvement["Capability gains"] --> BetterModel["Better models"]
  Improvement --> BetterHarness["Better harnesses"]
```

## The line is becoming more fluid

Historically, some abilities lived mostly in the harness.

For example:

- long-horizon planning
- repeated tool use
- self-verification
- context management
- code search
- test running

But now some of these abilities are being trained directly into models.

At the same time, model behavior is still shaped heavily by harness conventions, project files, and loop design.

```mermaid
flowchart LR
  Harness["Harness capabilities"] -->|getting trained into| Model["Model capabilities"]
  Model -->|shaped by conventions| Harness
```

So the boundary between model and harness is not completely fixed.

But the distinction is still very useful.

## Better questions to ask

Instead of asking:

> Is AI good at coding?

Ask:

> Which AI model are we using?

And:

> What agentic harness is it using?

For example:

| Weak question | Stronger question |
| --- | --- |
| Is AI good at writing code? | Which model is using what file, terminal, test, and review tools? |
| Is AI good at customer support? | Does it have access to the customer database, order system, and support tools? |
| Can AI do research? | Can it search the web, read sources, summarize, and verify citations? |
| Can AI fix bugs? | Can it run tests, read logs, edit code, and repeat until tests pass? |

## Practical checklist

If you want to evaluate an AI agent, check:

```txt
1. Which model is being used?
2. What tools can it access?
3. Can it read and write files?
4. Can it run code or commands?
5. Can it search the project or web?
6. Does it have persistent instruction files?
7. Does it compact long context?
8. Does it run a plan-act-observe loop?
9. Does it verify its own work?
10. How long can it keep working without losing focus?
```

## Final takeaway

The model is getting smarter.

But the product is not just the model.

The model is the brain.

The harness is the body, tools, memory, and loop.

Together, they make the agent.

```mermaid
flowchart LR
  Model["AI Model"] --> Brain["Brain"]
  Harness["Agentic Harness"] --> Body["Body, tools, memory, loop"]
  Brain + Body --> Agent["AI Agent"]
```

## Back to start

[[Home]]
