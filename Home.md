# AI Model vs Agentic Harness

**The core idea:**

An AI product is not just the AI model. It is usually an **AI model** plus an **agentic harness**.

```mermaid
flowchart LR
  Product["AI Product"] --> Agent["AI Agent"]
  Agent --> Model["AI Model - the brain"]
  Agent --> Harness["Agentic Harness - the wrapper"]
  Harness --> World["World actions: files, code, web, terminal, screen"]
  Model -. "cannot act alone" .- World
```

## Why two AI products can feel different

The same model may feel like a simple chatbot in one product and like a powerful developer assistant in another.

The difference is often not only the model. It is also the harness around it.

| Situation | What the user sees | What is doing the work |
| --- | --- | --- |
| Basic chatbot | Quick text back-and-forth | Mostly the AI model |
| Developer tool | Reads files, edits code, runs tests, works for hours | AI model + agentic harness |
| Browser or computer assistant | Clicks screens, opens apps, completes tasks | AI model + computer-use tools in harness |

## The three main parts of a harness

```mermaid
flowchart TD
  Harness["Agentic Harness"] --> Tools["Tools - act on the world"]
  Harness --> Memory["Memory - remember useful context"]
  Harness --> Loop["Agentic Loop - plan, act, observe, repeat"]
```

## Quick map of this wiki

| Page | What it explains |
| --- | --- |
| [[AI-Model\|AI Model]] | What the model is, and what it cannot do by itself |
| [[Agentic-Harness\|Agentic Harness]] | The wrapper that gives the model action, memory, and a loop |
| [[Tools]] | Files, code execution, web, terminal, computer use, MCP |
| [[Memory]] | Context window, instruction files, compaction, search |
| [[Agentic-Loop\|Agentic Loop]] | Plan, act, observe, verify, repeat |
| [[Why-It-Matters\|Why It Matters]] | Why the model/harness distinction matters in practice |

## One-paragraph summary

The AI model is the brain. It can reason, generate text, propose code, and suggest next steps. But by itself, it cannot usually open files, run commands, browse the web, or control a computer screen.

The agentic harness is the jar, tools, memory system, and loop that connect the model to the world. It lets the model act, remember, verify, and keep working toward a goal.

That is why the same model can behave differently inside different AI products.