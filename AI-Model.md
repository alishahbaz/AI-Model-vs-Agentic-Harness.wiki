# AI Model

The **AI model** is the neural network itself.

Examples:

- ChatGPT
- Claude
- GPT models
- Llama models
- Other large language models

The model is often described as the **brain**.

It can:

- understand prompts
- reason
- generate text
- propose code
- plan next steps
- respond to user messages
- suggest tool calls

But the model cannot usually do things in the world by itself.

```mermaid
flowchart LR
  Prompt["Prompt or context"] --> Model["AI Model"]
  Model --> Output["Text, code, plans, tool calls"]
```

## The model is like a brain in a jar

A model can think and respond, but it is limited to the context it receives.

By itself, it cannot usually:

- open a real file
- edit files on disk
- run code
- execute terminal commands
- browse the web
- move a mouse cursor
- click buttons in an app
- interact with external databases

```mermaid
flowchart TD
  Model["AI Model"] --> Text["Produces text"]
  Model -. "cannot do natively" .- File["Open or edit a real file"]
  Model -. "cannot do natively" .- Code["Run code"]
  Model -. "cannot do natively" .- Web["Browse the web"]
  Model -. "cannot do natively" .- Screen["Move cursor or use apps"]
```

## What the model can do versus what it needs help with

| The model can do | The model usually needs help with |
| --- | --- |
| Generate text | Reading a file from disk |
| Explain code | Writing the file back to disk |
| Suggest a command | Running the command in a terminal |
| Propose a plan | Executing the plan step by step |
| Request a tool call | Safely calling the tool |
| Evaluate results | Taking screenshots or running tests |

## Important takeaway

The model provides intelligence.

But if you want the model to actually get work done in the real world, you need an **agentic harness**.

```mermaid
flowchart LR
  Model["AI Model"] --> Decision["Decides what to do next"]
  Harness["Agentic Harness"] --> Action["Actually performs the action"]
  Action --> Result["Result"]
  Result --> Model
```

## Next

[[Agentic-Harness\|Agentic Harness]]

**Back:** [[Home]]