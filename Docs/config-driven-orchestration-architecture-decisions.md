# Config-driven orchestration: the nine architecture decisions

These are the decisions to lock down before the AI coding tool writes any engine code. Each one should become its own architecture decision record (ADR) in the spec.

## Core principle

A small, generic engine runs everything; everything that changes lives in config. Config describes which agents exist, how they connect and what rules they follow. The engine only decides how to run it. Anything that needs real logic goes into a plugin, never into config or the engine.

## The nine decisions

### 1. Execution model

- Choose whether a workflow is a DAG or a cyclic state machine that can loop back.
- Choose whether routing is deterministic (rules) or chosen by an LLM planner.
- Fix a small, closed set of node types: **agent, tool, router, parallel/map, human approval, sub-workflow**. Every workflow is built only from these, so a new workflow never needs new engine code.

### 2. Config schema as the contract

- JSON Schema or Pydantic is the single source of truth.
- Version it with semver, validate every config when it loads, and write migrations between versions.

### 3. State and context contract

- One typed shared state per run.
- Each node declares what it reads and what it writes; reducers define how results from parallel steps merge.
- The real-time knowledge/context graph plugs in here, as a declared source of state.

### 4. Declarative agents

- Each agent is a config entry: model, prompt template reference, allowed tools, output schema, memory scope and budget.
- No agent gets its own class in code.

### 5. Plugin registry

- Custom tools and logic are written in code behind one standard interface and registered by ID.
- Config refers to plugins only by ID. This is the escape hatch that keeps special cases out of the engine.

### 6. Condition language

- Routing conditions use a safe, bounded expression language such as CEL or JSONLogic.
- No arbitrary code in config.

### 7. Durability

- Checkpointing, retries, timeouts and idempotent steps.
- A run can resume after a crash from its last checkpoint.

### 8. Policy and guardrails

- Token and cost budgets.
- Per-agent tool permissions.
- Human-approval gates.

### 9. Observability

- Every step is traced and tagged with the config version hash, so any run can be replayed.
- Traces record route, tool calls, turn count, cost, latency and human handoffs. This trace contract is also what the eval framework reads.

## What to hand the AI coding tool

- One ADR per decision above
- The config schema itself
- Interface specs for the engine and the plugin SDK
- Two or three real workflows from the current system, rewritten as config, used as acceptance tests
- Explicit non-goals, such as "the engine never contains workflow-specific logic"

See also: [Team do's and don'ts](config-driven-orchestration-dos-and-donts.md) and [Sample config and ADK mapping](config-driven-orchestration-adk-example.md).
