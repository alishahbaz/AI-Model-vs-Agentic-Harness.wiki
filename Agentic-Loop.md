# Agentic Loop

The **agentic loop** is the cycle that lets the model and harness work together to achieve a goal.

The basic loop is:

```txt
Plan → Act → Observe → Repeat
```

A modern harness also adds **verification** throughout the loop.

```mermaid
flowchart TD
  Goal["Goal"] --> Plan["1. Model plans next step"]
  Plan --> Act["2. Harness performs action"]
  Act --> Result["3. Result or observation"]
  Result --> Verify["4. Verification: tests, screenshots, reviewer"]
  Verify --> Observe["5. Model observes and updates"]
  Observe --> Done{"Goal complete?"}
  Done --> |No| Plan
  Done --> |Yes| Finish["Final answer or artifact"]
```

## The stages

| Stage | Who is doing it? | What happens |
| --- | --- | --- |
| Plan | AI model | The model decides what to do next |
| Act | Harness | The harness runs the action using tools |
| Observe | Model | The model reads the result |
| Verify | Harness or model | Tests, screenshots, logs, or reviewer checks happen |
| Repeat | Model and harness | The loop continues until the goal is reached |

## Simple example

Goal:

```txt
Fix the failing login test.
```

Loop:

```mermaid
flowchart LR
  A["Read test file"] --> B["Run failing test"]
  B --> C["Read error message"]
  C --> D["Find relevant source file"]
  D --> E["Edit code"]
  E --> F["Run test again"]
  F --> G{"Pass?"}
  G --> |No| C
  G --> |Yes| H["Done"]
```

## Why the loop matters

A single model response is limited.

A loop allows repeated improvement.

The model can:

- make a small change
- check the result
- notice what did not work
- try another approach
- continue until the task is complete

This is what allows agents to work for minutes or even hours.

```mermaid
flowchart LR
  OneShot["One model call"] --> Answer["Single answer"]
  Loop["Agentic loop"] --> Work["Iterative work"]
```

## Verification

Modern harnesses do not only ask the model to act.

They also check the work.

Verification can include:

- running unit tests
- running linting or type checks
- taking screenshots of a built UI
- checking error logs
- validating output files
- asking a separate model to review the work

```mermaid
flowchart TD
  Action["Agent takes action"] --> Test["Run tests"]
  Action --> Screenshot["Take screenshot"]
  Action --> Reviewer["Reviewer model checks output"]
  Test --> Feedback["Feedback"]
  Screenshot --> Feedback
  Reviewer --> Feedback
  Feedback --> Next["Model decides next step"]
```

## Why verification is powerful

A model that double-checks itself is less likely to drift.

Verification helps with:

- catching broken code early
- noticing visual bugs
- preventing hallucinated success
- keeping long tasks stable
- reducing the need for human intervention

```mermaid
flowchart LR
  NoCheck["No verification"] --> Risk["May fail silently"]
  WithCheck["Continuous verification"] --> Trust["More reliable long-running work"]
```

## The full picture

```mermaid
flowchart LR
  Model["AI Model"] --> Harness["Agentic Harness"]
  Harness --> Tools["Tools"]
  Harness --> Memory["Memory"]
  Harness --> Loop["Agentic Loop"]
  Harness --> Verify["Verification"]
  Loop --> Model
  Verify --> Model
```

The model provides the decisions.

The harness provides the action, memory, and checking.

Together, they form the agent.

## Next

[[Why-It-Matters\|Why It Matters]]

**Back:** [[Agentic-Harness\|Agentic Harness]]
