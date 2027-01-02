# Config-driven harness: giving agents real-time context

How the harness connects agents to the knowledge and context graph, in both directions. What the graph contains is covered in [Knowledge and context graph](knowledge-and-context-graph.md).

YAML, field names and thresholds here are illustrative. Items under [Proposed additions](#proposed-additions) have not been discussed yet.

## Core idea

- The **graph is its own service.** It isn't built into any agent.
- The **harness owns how agents reach it:** what is loaded before a step, what an agent may query during a step, and what is saved afterwards.
- **Config says what, the harness does the how.** Changing what an agent knows is a config edit, not a code change.

This is decision 3 of the [nine architecture decisions](config-driven-orchestration-architecture-decisions.md) in practice: the graph plugs in as a declared source of state.

## The step lifecycle

```mermaid
flowchart LR
  O[Orchestrator picks next step] --> PRE[Pre-step: context loader]
  PRE --> A[Agent runs]
  A --> POST[Post-step: episode hook]
  POST --> N[Next step]
  G[(Graph service)]
  G -- push --> PRE
  A <-- pull: graph tool --> G
  POST -- write-back --> G
```

| Path | When | Who starts it | Good for |
|---|---|---|---|
| **Push** | Before the agent runs | Harness, from config | Context you know the agent will need. Fast and predictable |
| **Pull** | While the agent runs | The agent, through a tool | Things nobody could predict. Flexible, but slower |
| **Write-back** | After the agent finishes | Harness, from config | Keeping the graph current |

Use both push and pull. Build push first, because it covers most needs and is easier to test.

## Push: loading context before a step

1. The agent's config declares the context it needs, such as the user's profile, their role and related deals.
2. Before the step, the harness turns each declaration into a graph query.
3. It runs the queries and puts the results into the agent's prompt.
4. The agent runs. It doesn't know a graph was involved.

## Pull: a graph tool during a step

Expose the graph as a tool, for example through an MCP server. When an agent meets something the preloaded context doesn't cover, it queries the graph itself. Config decides which agents get the tool and what they may ask.

## Write-back: saving what happened

When an agent finishes, a post-step hook decides whether anything is worth remembering. If so, it writes an **episode** to the same graph store. Agents never write to the graph directly.

### Deciding what is worth saving

Recording every step would bury the useful material. Use two filters, in order:

1. **Rules in config.** Each agent lists what always counts, such as decisions and preference changes, and what never does, such as small talk and retries.
2. **A small, cheap model** for anything the rules don't settle. It answers one question: *is there anything new here that someone would want later?* Yes writes an episode; no drops it.

| Save | Skip |
|---|---|
| A decision | Small talk |
| A new fact | Retries |
| A user preference | Steps that added nothing new |
| An open question | |

Start strict, then loosen the rules when you see what is missing.

## Sample config

```yaml
agents:
  desk_assistant:
    model: gemini-2.5-pro
    prompt: prompts/desk_assistant.md

    context:                       # push
      - id: user_profile
        query: get_user_profile    # a registered query, by ID
        params: {user: "state.user_id"}
      - id: related_deals
        query: neighbours
        params: {start: "state.user_id", types: [Deal, Client], max_hops: 2}
      - id: recent_episodes
        query: recent_episodes
        params: {about: "state.entities", limit: 3}

    tools:                         # pull
      - id: graph_query
        allowed_queries: [neighbours, recent_episodes]
        max_calls: 3

    episodes:                      # write-back
      always: [decision, preference_change, new_fact, open_question]
      never: [small_talk, retry]
      otherwise: ask_model         # the cheap yes/no check
      judge_model: gemini-2.5-flash
```

Config names registered queries rather than containing raw query text. That follows the existing rule that real logic lives in plugins and config refers to it by ID.

## What goes where

| Piece | Lives in |
|---|---|
| Which context an agent gets, and how many hops | Config |
| Whether an agent can query mid-step | Config |
| What counts as worth saving | Config |
| Context loader and episode hook | Harness (generic, one of each) |
| Graph queries and entity extraction | Plugins, registered by ID |
| Nodes, edges and episodes | Graph service |

## Proposed additions

Suggestions to accept or reject before the spec goes to Devin:

- **Token budget per agent.** Cap the preloaded context and say what gets cut first.
- **Failure behaviour.** Mark each context item required or optional. If the graph is slow or down, a missing required item stops the step; a missing optional one is logged and skipped.
- **Permissions in the graph service.** Filter every read by what the *user* may see. Don't rely on the prompt for this, especially for client activity and positions.
- **Write-back off the main path.** Write episodes asynchronously so users don't wait, with an ID per step so a retry doesn't save twice.
- **Trace it.** Record which context was loaded, which queries ran and why an episode was saved or dropped, alongside the config version.

## Build order

1. Graph service with two or three registered read queries.
2. Push: the context loader, for one agent.
3. Write-back: the episode hook, with rules only.
4. The cheap-model filter for unclear cases.
5. Pull: the graph tool, for agents that turn out to need it.

## Open questions

- Which existing workflow goes first as the test case?
- How quickly must an episode be visible to the next agent?
- Which agents need pull at all?
