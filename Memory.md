# Memory

**Memory** helps the model keep the right context.

A model has a limited context window.

The context window is like its working memory.

It can hold a limited amount of information at once.

When the conversation ends, that working memory is usually wiped.

The harness helps with this.

```mermaid
flowchart TD
  Context["Context Window"] --> Model["Model"]
  Instruction["AGENTS.md or project rules"] --> Context
  Search["Grep, semantic search, code index"] --> Context
  Compact["Compaction and summarization"] --> Context
```

## The memory problem

Models are not naturally persistent.

They may struggle with:

- very long conversations
- large codebases
- old tool outputs
- forgotten instructions
- context window overflow
- losing track of the goal

The harness solves this with several techniques.

## 1. Instruction files

The harness can load persistent instruction files at the start of a session.

A common example is:

```txt
AGENTS.md
```

or:

```txt
agents.md
```

This file may live in a project folder and contain things like:

- project conventions
- coding style
- preferred libraries
- testing rules
- architecture notes
- things the agent should avoid

```mermaid
flowchart LR
  File["AGENTS.md"] --> Load["Loaded at session start"]
  Load --> Context["Model context"]
  Context --> Model["Model"]
```

This helps the model understand the project without the user repeating everything every time.

## 2. Compaction

When the context window starts filling up, the harness may compact it.

Compaction means summarizing what has already happened.

For example:

```txt
Earlier, the agent explored the project, found the authentication module, edited the login form, and ran the tests. The tests failed because of a missing field. The agent fixed the field and is now rerunning the tests.
```

This keeps the important parts.

It prunes away less useful details, such as:

- redundant tool outputs
- repeated logs
- old intermediate results
- noisy search results

```mermaid
flowchart LR
  LongHistory["Long conversation and tool outputs"] --> Summarize["Summarize / compact"]
  Summarize --> CompressedContext["Smaller context window"]
  CompressedContext --> Model["Model"]
```

## 3. Search instead of loading everything

A harness should not dump an entire codebase into the model at once.

Instead, it lets the model search for only what it needs.

Common search methods:

| Method | What it is good for |
| --- | --- |
| Text search | Finding exact strings, function names, errors, file names |
| Grep-like search | Searching patterns across files |
| Semantic search | Finding related code by meaning |
| Code indexes | Quickly understanding structure, symbols, references |
| Embeddings | Retrieving conceptually similar code or documentation |

```mermaid
flowchart TD
  Codebase["Large codebase"] --> Search["Search system"]
  Search --> Relevant["Relevant files and snippets"]
  Relevant --> Context["Context window"]
  Context --> Model["Model"]
```

This is much more efficient than loading everything.

## Memory in practice

A good memory system helps the agent:

- remember project conventions
- avoid repeating failed steps
- keep important constraints
- retrieve the right code at the right time
- stay grounded in the current task
- continue long-running work

## Why memory matters

A model with poor memory may repeat itself, forget the goal, or use the wrong file.

A model with good harness memory can stay focused and complete longer tasks.

```mermaid
flowchart LR
  WeakMemory["Weak memory"] --> Confusion["Forgets context, repeats work"]
  StrongMemory["Strong memory"] --> Focus["Stays focused, completes task"]
```

## Next

[[Agentic-Loop\|Agentic Loop]]

**Back:** [[Agentic-Harness\|Agentic Harness]]
