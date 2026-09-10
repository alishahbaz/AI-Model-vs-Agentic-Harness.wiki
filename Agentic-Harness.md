# Agentic Harness

The **agentic harness** is everything wrapped around the AI model that helps it act, remember, and keep working.

If the model is the brain, the harness is the system that gives the brain access to the world.

```mermaid
flowchart LR
  Agent["AI Agent"] --> Model["AI Model"]
  Agent --> Harness["Agentic Harness"]
  Harness --> Tools["Tools"]
  Harness --> Memory["Memory"]
  Harness --> Loop["Agentic Loop"]
```

## Simple definition

An agentic harness is the software layer that connects an AI model to:

- tools
- memory
- execution environments
- safety rules
- a repeated work loop

It is what allows a model to move from:

```txt
Here is a plan.
```

to:

```txt
I read the file, made the change, ran the test, found the bug, fixed it, and verified the result.
```

## The three main components

```mermaid
flowchart TD
  Harness["Agentic Harness"] --> Tools["Tools - lets the model act"]
  Harness --> Memory["Memory - helps the model keep useful context"]
  Harness --> Loop["Agentic Loop - lets the model keep working"]
```

| Component | Purpose | Example |
| --- | --- | --- |
| Tools | Lets the model interact with files, code, web, terminal, apps, and external services | Read a file, run a test, open a browser, call an API |
| Memory | Helps the model remember important context across the session or across sessions | Load project rules, summarize long conversations, search the codebase |
| Agentic Loop | Lets the model repeat: plan, act, observe, verify, repeat | Model edits code, runs tests, reads failure, fixes bug, reruns tests |

## Why this matters

Top AI models are often close in raw benchmark performance.

So when one AI product feels much stronger than another, the difference is often not only the model.

It may be the harness.

A good harness can help a model:

- stay focused on the goal
- use the right tools
- avoid losing important context
- verify its own work
- run longer without getting stuck
- complete real software tasks

## Example: same model, different products

```mermaid
flowchart TD
  Model["Same AI Model"] --> Chatbot["Basic Chatbot"]
  Model --> DevTool["Developer Agent"]

  Chatbot --> C1["Only text chat"]
  DevTool --> D1["Reads files"]
  DevTool --> D2["Edits code"]
  DevTool --> D3["Runs commands"]
  DevTool --> D4["Checks tests"]
```

The model may be the same, but the developer agent has a much richer harness.

## Next

- [[Tools]]
- [[Memory]]
- [[Agentic-Loop\|Agentic Loop]]

**Back:** [[Home]]
