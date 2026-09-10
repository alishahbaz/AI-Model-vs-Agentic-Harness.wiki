# README - AI Model vs Agentic Harness Wiki

This wiki explains the difference between an **AI model** and an **agentic harness**.

The main question it answers is:

> Why can two AI products using the same model feel completely different?

## Short answer

Because an AI product is not just a model.

It is usually:

```txt
AI Agent = AI Model + Agentic Harness
```

The **AI model** is the reasoning brain.

The **agentic harness** is the system around the model that gives it tools, memory, and a loop.

## Recommended reading order

1. [[Home]]
2. [[AI-Model\|AI Model]]
3. [[Agentic-Harness\|Agentic Harness]]
4. [[Tools]]
5. [[Memory]]
6. [[Agentic-Loop\|Agentic Loop]]
7. [[Why-It-Matters\|Why It Matters]]

## Core diagram

```mermaid
flowchart LR
  Agent["AI Agent"] --> Model["AI Model"]
  Agent --> Harness["Agentic Harness"]
  Harness --> Tools["Tools"]
  Harness --> Memory["Memory"]
  Harness --> Loop["Agentic Loop"]
```

## Main ideas

- The model is the brain.
- The harness is the body, tools, memory, and control loop.
- Tools let the model act on the world.
- Memory helps the model keep useful context.
- The agentic loop lets the model plan, act, observe, and repeat.
- Better harnesses can make the same model much more capable.
