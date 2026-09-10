# Tools

**Tools** are what allow the AI model to act in the world.

The model can decide what to do.

The harness uses tools to actually do it.

```mermaid
flowchart LR
  Model["AI Model"] --> Decision["Decides: I need to read this file"]
  Harness["Agentic Harness"] --> Tool["Uses a tool"]
  Tool --> World["Reads file, runs code, calls API, moves cursor"]
  World --> Result["Result"]
  Result --> Model
```

## Types of tools

| Tool type | What it allows | Example |
| --- | --- | --- |
| File access | Read and write files | Read `main.py`, edit `index.html`, create `notes.md` |
| Code execution | Run programs or snippets | Run a Python script, execute a build step |
| Sandbox execution | Run code safely in an isolated environment | Run untrusted code without breaking the host machine |
| Web access | Fetch information from the internet | Search the web, read documentation, fetch an API response |
| Terminal access | Run installed software like a developer would | `git status`, `npm test`, `docker run` |
| Computer use | Control a screen, cursor, keyboard, or apps | Click buttons, fill forms, take screenshots |
| External services | Connect to databases or third-party apps | Query a corporate database, send a message to a SaaS tool |

## How a tool call works

```mermaid
sequenceDiagram
  participant M as AI Model
  participant H as Harness
  participant T as Tool
  participant W as World

  M->>H: Request action, for example read file
  H->>T: Execute the tool
  T->>W: Access file, API, terminal, screen
  W-->>T: Return result
  T-->>H: Return result
  H-->>M: Provide observation to model
```

The model does not usually touch the file directly.

It asks for the action.

The harness performs it safely.

Then the model sees the result.

## Command line access

Many harnesses give the model access to the command line.

This is powerful because the model can use software already installed on the machine.

Examples:

```bash
git status
npm install
pytest
docker ps
grep -R "TODO" src/
```

This is similar to how a developer works.

The model plans the command.

The harness runs it.

The model reads the output.

## Computer use

**Computer use** is when the model can operate a computer screen.

It may be able to:

- move the cursor
- click buttons
- type into fields
- scroll
- take screenshots
- use desktop applications

This is useful when there is no clean API.

For example, the agent might interact with a web form, a desktop app, or a legacy system the way a human would.

## MCP: Model Context Protocol

For connecting to external services that are not installed locally, there is a standard called **MCP**, or **Model Context Protocol**.

MCP allows tools to plug into different harnesses without being rebuilt every time.

```mermaid
flowchart LR
  Harness["Harness"] --> BuiltIn["Built-in tools"]
  BuiltIn --> Files["Files"]
  BuiltIn --> Shell["Terminal or shell"]
  BuiltIn --> Web["Web"]
  BuiltIn --> ComputerUse["Computer use"]
  Harness --> MCP["MCP server"]
  MCP --> DB["Corporate database"]
  MCP --> App["Third-party app"]
```

In simple terms:

- Built-in tools are part of the harness.
- Command-line tools use software already on the machine.
- MCP tools connect the harness to external systems.

## Why tools matter

A model without tools is mostly a text generator.

A model with tools can become a worker.

```mermaid
flowchart LR
  Model["Model"] --> Text["Text only"]
  Model + Tools["Model plus tools"] --> Work["Real work"]
```

## Next

[[Memory]]

**Back:** [[Agentic-Harness\|Agentic Harness]]
