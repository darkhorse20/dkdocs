# Config-driven orchestration: team do's and don'ts

Dec 14, 2026 · @darkhorse

## Core principle

A small, generic engine runs everything; everything that changes lives in config. Config describes which agents exist, how they connect and what rules they follow. The engine only decides how to run it.

The main risk is real logic creeping into config until YAML becomes a clumsy programming language. Anything that needs real logic goes into a plugin.

## Do

- **Keep the engine small and generic.** It only runs what the config describes.
- **Put everything that changes into config:** agents, workflows, routing, prompts, budgets and permissions.
- **Treat the config schema as the contract.** Version it and validate every config when it loads.
- **Build workflows only from the approved node types:** agent, tool, router, parallel step, human approval and sub-workflow.
- **Put custom logic in plugins.** Write it behind the standard interface, register it by name and reference that name from config.
- **Declare what each step reads and writes** in the shared state.
- **Use the approved condition language** (CEL or JSONLogic) for routing.
- **Tag every trace with the config version,** plus route, tool calls, cost, latency and human handoffs.
- **Update the spec before the code:** ADRs, schema and example configs.
- **Migrate one workflow at a time.** Check it against recorded runs from the old system, then delete the old code.
- **Run the eval suite on every change** to config, spec or plugins.
- **Add every reviewed production failure to the golden set.**

## Don't

- **Don't put workflow-specific logic in the engine.** No special cases, ever.
- **Don't write code-like logic in config.** If YAML starts acting like a programming language, move it to a plugin.
- **Don't give an agent its own class in code.** Agents are config entries.
- **Don't patch code to fix a behavior problem.** Find the cause, fix the spec, then the code.
- **Don't merge when an eval gate fails,** including golden-case regressions or drops in quality, cost or latency.
- **Don't rewrite the old system all at once.**
- **Don't trust the LLM judge until it's calibrated** against human grades.
- **Don't let Devin, or anyone, add code beyond what the spec defines.**

## The one rule

Every new feature is either a config change or a new plugin. If it's neither, the schema is missing something: fix the spec first, then the code.
