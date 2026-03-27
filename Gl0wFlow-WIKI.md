# GlowFlow Wiki

GlowFlow is the product and runtime surface for GlowScript, a scripting language for AI automation.

This page is the high-value technical overview for the whole project. It is written to work as a GitHub Wiki home page and to explain the language, runtime, CLI, packaging, architecture, capabilities, and current boundaries in one place.

---

## 1. What GlowFlow Is

GlowFlow is built for readable AI automation.

GlowScript is the language inside GlowFlow.

The project is designed for:

- agents
- workflows
- webhook handlers
- approvals
- MCP-style tools
- API-driven automations
- business process orchestration

GlowFlow is not trying to replace Python or JavaScript as a general-purpose ecosystem.

Its purpose is narrower and more focused:

- keep automation logic readable
- keep AI workflow behavior explicit
- keep orchestration inside one language surface

---

## 2. What Problem It Solves

Most modern automations get split across too many layers:

- Python or JavaScript glue
- shell scripts
- YAML workflow files
- prompt text
- webhook handlers
- API integration code

That works at first, then becomes difficult to read and harder to maintain.

GlowFlow exists to bring that workflow logic back into one place.

Instead of spreading the behavior across multiple systems, GlowScript lets the workflow itself become the source of truth.

---

## 3. Product Split

The project uses a clear naming split:

- **GlowFlow** = product, runtime, docs, packaging, CLI distribution
- **GlowScript** = the language
- **glow** = the CLI command

That means:

- users install and run `glow`
- they write `.glow` files in GlowScript
- they experience the full system as GlowFlow

---

## 4. Current Release Line

Current documented release line:

- `GlowFlow v1.1.2`
- `GlowScript v1.1.2`

This release line includes:

- HTTPS webhook serving
- first-class `try` / `catch` / `throw` / `recover`
- `build agent`
- first-class `compress ... into ...`
- safe auto-targeted context control
- Gemini CLI MCP integration
- list indexing
- explicit list append semantics
- const reassignment enforcement
- branded REPL with bare `glow` startup

---

## 5. Language Philosophy

GlowScript is designed around a few strong principles:

- plain-English syntax
- indentation-based blocks
- explicit behavior over clever syntax
- deterministic execution wherever possible
- minimal runtime surprises

It tries to feel like a scripting language, not a framework DSL.

That is why the syntax emphasizes statements like:

- `set`
- `if`
- `for each`
- `when webhook`
- `use mcp`
- `build agent`
- `compress`

---

## 6. Core Language Surface

GlowScript currently supports:

### Values

- strings
- numbers
- booleans
- lists
- objects
- `null`

### Variables and Constants

- `set name to value`
- `const name to value`

`const` is enforced both in:

- semantic checking
- runtime execution

That means reassignment is rejected even if someone skips `glow check`.

### Control Flow

- `if`
- `else`
- `repeat`
- `retry`
- `for each`
- `parallel`
- `wait`

### Reusable Units

- `task`
- `run task`
- `function`
- `tool`
- `export mcp tool`

### Webhook and Scheduling

- `when webhook "/path"`
- `every 1 hour`

### AI-Native Forms

- `ask ai`
- `extract from ...`
- `classify ... as:`
- `summarize ... into ...`
- `rewrite ...`
- `decide ... from ...`

### Files and Data

- `read file`
- `save`
- `save json`
- `save csv`
- `load json`
- `load csv`

### HTTP

- `get`
- `post`
- `put`
- `delete`

### Tooling and MCP

- `use mcp filesystem`
- `call tool`
- `list tools`
- built-in MCP stdio bridge for Gemini CLI

---

## 7. Important Expression Features

GlowScript now includes several important expression forms that make it usable as a real scripting language.

### Property Access

```glow
set email to body.email
```

### List Index Access

Zero-based indexing is supported:

```glow
set first to items[0]
set first_email to leads[0].email
```

The language contract for indexes is:

- zero-based
- integer

Semantic checking now rejects obvious invalid cases like:

- indexing non-lists
- fractional numeric indexes such as `items[1.5]`

### Explicit List Growth

List growth is not hidden behind overloaded `+`.

Use:

```glow
set tags to append tags with "new-item"
set all to append list_a with list_b
```

This is the official list-building mechanism in the language.

### Collection Pattern

A key endorsed pattern is:

```glow
set emails to []
for each lead in leads
  set emails to append emails with lead.email
```

That pattern covers a large percentage of real scripting needs.

### Recovery

GlowScript supports:

- `try`
- `catch`
- `throw`
- postfix `recover`

Example shape:

```glow
set value to read file "missing.txt" recover "fallback"
```

---

## 8. Build Agent

One of the major language additions in the current line is `build agent`.

Example shape:

```glow
build agent support_bot
  on webhook "/support"
  use mcp filesystem
  memory session
  system "You are a helpful support assistant"
  user body.message
  reply result
```

This gives GlowScript a compact way to define a webhook-driven AI agent with:

- trigger
- memory model
- system prompt
- user prompt expression
- reply expression
- MCP tool activation

Current supported trigger:

- `on webhook "/path"`

Current memory option:

- `memory session`

Session memory persists per session key and survives across requests using the local runtime persistence path.

---

## 9. Context Control and Compression

GlowScript includes a first-class compression and context-control surface.

Manual target shape:

```glow
compress report into brief
  target 0.45
  mode semantic
  preserve:
    summary
    action items
  require:
    summary
```

Safe auto-target shape:

```glow
compress report into brief
  auto target
  w_j 1.618
  gain 3.0
  mode agent-safe
  preserve:
    summary
  require:
    summary
```

What this feature guarantees today:

- explicit compression blocks
- safe required-content checks
- mode-specific retention floors
- deterministic structural compression behavior

What it does not claim:

- full semantic summarization in all cases
- provider-accurate tokenizer parity for every model

The public documentation intentionally describes this feature in terms of safe context control and deterministic compression behavior rather than exposing all internal heuristics.

---

## 10. Runtime Model

GlowFlow has a real execution stack:

- lexer
- parser
- AST
- semantic analyzer
- interpreter runtime
- native build path

That matters because GlowScript is not just a template format or YAML dialect.

It has:

- syntax
- diagnostics
- type-ish semantic validation
- execution semantics
- packaging

---

## 11. Execution Modes

GlowFlow currently supports several execution modes.

### 1. Interpreter

Run directly:

```bash
glow run file.glow
```

### 2. Static Checking

```bash
glow check file.glow
```

This runs semantic analysis and catches many real script errors before execution.

### 3. Formatting

```bash
glow format file.glow
```

### 4. AST/Inspect

```bash
glow inspect file.glow
```

### 5. Native Build

```bash
glow build file.glow
```

GlowFlow builds a native runner binary for the script.

### 6. REPL

```bash
glow
```

or explicitly:

```bash
glow repl
```

Current REPL prompt:

```text
G*>
```

### 7. Webhook Serving

```bash
glow serve file.glow 3000
```

HTTPS is also supported:

```bash
glow serve file.glow 3443 --https --cert cert.pem --key key.pem
```

---

## 12. CLI Surface

Current CLI commands:

- `glow`
- `glow help`
- `glow run file.glow`
- `glow build file.glow`
- `glow check file.glow`
- `glow format file.glow`
- `glow inspect file.glow`
- `glow repl`
- `glow new project`
- `glow serve file.glow [port] [--https --cert cert.pem --key key.pem]`
- `glow mcp-serve`

Important current behavior:

- bare `glow` starts the REPL by default
- help flags still show command help
- `glow mcp-serve` starts the stdio MCP server

---

## 13. MCP and Gemini CLI

GlowFlow includes a built-in stdio MCP server so Gemini CLI can launch GlowFlow as an MCP tool provider.

Current exposed MCP tools include:

- `glow_check`
- `glow_run`
- `glow_format`
- `glow_inspect`
- `glow_build`
- `glow_new`

Repository assets for Gemini CLI:

- `gemini-cli/install-glowflow-mcp.sh`
- `gemini-cli/settings.example.json`
- `docs/gemini-cli.md`

The release packages now bundle the `gemini-cli/` helper directory as well.

---

## 14. Packaging and Distribution

GlowFlow is written in Rust, but packaged so end users do not need to think about Rust directly.

Current packaged targets:

- macOS ARM: `.pkg`
- Linux x64: `.tar.gz`
- Windows x64 GNU: `.zip`

Additional Windows MSI support is documented for Windows-runner/CI packaging.

Release bundles now include:

- binary
- README
- LICENSE
- CHANGELOG
- docs
- examples
- Gemini CLI helper files

That means the shipped package is useful as a standalone product bundle, not just a bare executable.

---

## 15. FastAPI Telemetry Companion

There is an optional companion service for telemetry in:

- `telemetry/fastapi_proxy.py`

This is not required to use GlowFlow, but it provides a path for:

- telemetry forwarding
- external request tracking
- API-side instrumentation experiments

It is optional and outside the core Rust runtime.

---

## 16. Architecture Summary

At a high level:

1. source text is tokenized by the lexer  
2. tokens are parsed into AST nodes  
3. semantic analysis validates references and major misuse cases  
4. the interpreter executes the program  
5. optional build mode produces a native runner  

Important design choices:

- simple AST
- limited dependency surface
- explicit execution semantics
- readable statement-level language forms
- local-first workflow runtime

---

## 17. Testing and Proof Surface

Current verified state:

- `41 passing tests`

Breakdown:

- `3` library/runtime regression tests
- `1` mother end-to-end test
- `37` focused `v1.1.2` feature and regression tests

The test surface currently covers:

- parser and formatter behavior
- HTTPS webhook setup
- error recovery
- compression blocks
- auto-targeted context control
- `build agent`
- Gemini CLI MCP integration
- list indexing
- explicit append semantics
- `for each` collection patterns
- const reassignment protection
- const shadowing safety
- integer index enforcement
- branded REPL startup
- EOF-safe bare-CLI behavior

The test strategy is intentionally compact:

- one large end-to-end proof script
- several focused regressions around real bugs and language additions

---

## 18. Current Strengths

GlowFlow is strongest where these things matter at once:

- readable workflow logic
- real scripting behavior
- webhook and API orchestration
- AI-native automation
- deterministic runtime behavior
- deployment through packaged binaries

It is especially well-positioned for:

- support automation
- triage agents
- internal workflow tools
- agent orchestration layers
- MCP-connected tool workflows

---

## 19. Current Boundaries

GlowFlow is not claiming:

- a full general-purpose language ecosystem
- complete production-hardening across every environment
- a complete MCP ecosystem
- full enterprise orchestration platform scope

Current limitations still include:

- bounded ecosystem surface
- evolving runtime edge handling
- local/CI differences in some packaging paths
- intentionally small core rather than broad framework scope

That is a product choice, not an accident.

---

## 20. Recommended Mental Model

The best way to think about GlowFlow is:

> GlowScript is the language for writing readable AI automation behavior. GlowFlow is the runtime, tooling, docs, and packaging surface that makes that language usable as a real product.

Or even shorter:

> GlowFlow ships the system. GlowScript defines the behavior.

---

## 21. Practical Example Use Cases

Good fits for GlowFlow right now:

- customer support intake agent
- webhook-based lead qualification
- internal approval workflow
- API orchestration for operations teams
- AI-assisted report reduction and routing
- file-to-decision workflow automation

Common pattern:

1. receive a payload  
2. extract fields  
3. classify or decide  
4. compress context if needed  
5. call tools or APIs  
6. save artifacts  
7. reply or escalate  

That pattern is exactly where GlowScript is strongest.

---

## 22. Quick Start

Run a script:

```bash
glow run examples/investor_demo.glow
```

Check a script:

```bash
glow check examples/chained_new_features.glow
```

Build a native runner:

```bash
glow build examples/mother_of_all.glow
```

Start the REPL:

```bash
glow
```

Serve a webhook:

```bash
glow serve examples/support_bot_agent.glow 3000
```

---

## 23. Key Repository Paths

Important places in this repository:

- `src/` — language implementation
- `examples/` — runnable GlowScript examples
- `docs/` — public docs pages and references
- `tests/` — focused regression and end-to-end tests
- `scripts/` — packaging and install scripts
- `gemini-cli/` — Gemini MCP helper files
- `telemetry/` — optional FastAPI telemetry companion
- `dist/` — packaged build outputs

---

## 24. Final Summary

GlowFlow is already beyond toy status.

It has:

- a real language
- a real runtime
- a real CLI
- webhook serving
- native build output
- packaged distribution
- structured AI workflow forms
- MCP integration
- a growing regression surface protecting real language behavior

The project is intentionally focused:

- readable AI automation first
- minimal but serious scripting language second
- broad ecosystem ambitions later

That focus is what gives GlowFlow its identity.

