# Config-Driven Agent Orchestration: Sample Config and ADK Mapping

## Overview

The workflow is a state machine. Nodes are agents or check groups, and edges are labelled with outcomes. All behaviour lives in YAML that is checked against a versioned schema. A loader turns the YAML into Google ADK agents when the system starts.

## Sample config (workflow.yaml)

```yaml
schema_version: "1.0"

runtime:
  max_steps: 25            # whole-run step budget, so loops always end
  default_timeout_s: 20

agents:
  input_checker:
    model: gemini-2.5-flash
    prompt: prompts/input_checker.md
  follow_up:
    model: gemini-2.5-flash
    prompt: prompts/follow_up.md
  router:
    model: gemini-2.5-flash
    prompt: prompts/router.md
    outputs: [data, no_data]
  param_query:
    type: deterministic     # pandas-style plan -> SQL
    templates: queries/templates.yaml
  llm_sql:
    model: gemini-2.5-pro
    prompt: prompts/llm_sql.md
    constraints: {read_only: true, allowed_tables: [trades, positions, clients]}
  responder:
    model: gemini-2.5-pro
    prompt: prompts/responder.md
  direct_answer:
    model: gemini-2.5-flash
    prompt: prompts/direct_answer.md

check_groups:
  input_guardrails:
    policy: fail_fast
    checks:
      - {name: safety,       prompt: checks/safety.md}
      - {name: pii,          prompt: checks/pii.md}
      - {name: scope,        prompt: checks/scope.md}
  response_validation:
    policy: weighted_early_exit
    fail_threshold: 0.5       # stop once failed weight is more than this
    checks:                   # weights must add up to 1.0
      - {name: hallucination,  weight: 0.30, reads: [response, data]}
      - {name: relevance,      weight: 0.20, reads: [question, response]}
      - {name: data_relevance, weight: 0.15, reads: [question, data]}
      - {name: injection,      weight: 0.15, reads: [data, response]}
      - {name: numeric_match,  weight: 0.10, reads: [data, response]}
      - {name: completeness,   weight: 0.05, reads: [question, response]}
      - {name: tone,           weight: 0.05, reads: [response]}

races:
  query_race:
    members: [param_query, llm_sql]
    prefer: param_query
    prefer_wait_s: 5          # keep param_query if it succeeds within 5 s
    fallback: llm_sql

workflow:
  start: input_guardrails
  nodes:
    input_guardrails: {on: {pass: input_checker, fail: END_REJECT}}
    input_checker:    {on: {ok: router, unclear: follow_up}}
    follow_up:        {max_visits: 2, on: {answered: input_checker, gave_up: END_REJECT}}
    router:           {on: {data: query_race, no_data: direct_answer}}
    query_race:       {on: {ok: responder, failed: follow_up}}
    direct_answer:    {on: {ok: response_validation}}
    responder:        {on: {ok: response_validation}}
    response_validation:
      max_visits: 2
      on: {pass: END_ANSWER, fail: responder, exhausted: END_REJECT}

terminals:
  END_ANSWER: {return: response}
  END_REJECT: {return: failure_reasons}
```

Things to notice:

- **Going back a step is just an edge.** For example, a failed validation goes back to the responder, and a failed query race goes back to the follow-up agent.
- **Loops are capped** by `max_visits` on each node and by `max_steps` for the whole run.
- **Check groups, races and agents are separate building blocks**, so you can add a validator or swap a model without touching code.

## Schema rules the validator script should enforce

- `schema_version` is present and supported.
- Every edge target is a defined node or terminal, and every node can be reached from `start`.
- For each `weighted_early_exit` group, the weights add up to 1.0 and `fail_threshold` is between 0 and 1.
- Each agent's `outputs` match the outcome keys on its node's `on:` map.
- Every loop has `max_visits` set.

## How this maps onto Google ADK

- **Agents:** each entry in `agents` becomes an ADK `LlmAgent` with its own instruction, model and `output_key`, so results are written to session state. The deterministic `param_query` is a custom agent that subclasses `BaseAgent`.
- **Shared state:** ADK session state is the shared context. Agents write keys such as `question`, `data`, `response` and `failure_reasons`, and the workflow reads them to decide outcomes.
- **fail\_fast group:** a custom `BaseAgent` that starts the checks together, returns on the first failure and cancels the rest. A plain `ParallelAgent` waits for all checks to finish, so the custom version is what gives you fail-fast.
- **weighted\_early\_exit group:** a custom `BaseAgent` that runs the validators concurrently, adds up the weights of failed checks as each result arrives, and cancels the remaining checks once the total passes `fail_threshold`.
- **query\_race:** a custom `BaseAgent` that starts both query agents, waits up to `prefer_wait_s` for the parameterized result and otherwise takes the LLM SQL result.
- **The workflow graph:** this is the key piece. ADK's built-in Sequential, Parallel and Loop agents don't express labelled edges that can point backwards. Write one custom `GraphOrchestrator` agent that holds the node table from YAML, runs the current node, reads its outcome from state, follows the matching edge, and enforces `max_visits` and `max_steps`.
- **Guardrails at the model level:** ADK `before_model_callback` and `after_model_callback` are good places for cheap checks such as PII redaction, in addition to the guardrail group.
- **Loader:** at startup, parse the YAML, check it against the schema, build the agents and pass the node table to the `GraphOrchestrator`. Changing behaviour then means editing YAML only.

## Suggested build order

1. Write the schema and validator script, and check this sample YAML against them.
2. Build the loader and the `GraphOrchestrator` with simple placeholder agents.
3. Add the custom fail\_fast, weighted\_early\_exit and race agents.
4. Connect the real prompts and query templates.
5. Package the templates and scripts as a Copilot skill so future changes follow the same rules.
