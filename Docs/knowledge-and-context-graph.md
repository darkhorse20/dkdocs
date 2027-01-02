# Knowledge and context graph, with a municipal desk example

What goes in the graph, how context attaches to it, and what it could look like for a municipal products business. How agents read and write it is covered in [Harness context wiring](config-driven-harness-context-wiring.md).

Entity and field names are a starting point to review with the desk. Items under [Proposed additions](#proposed-additions) have not been discussed yet.

## One graph, two layers

| | Knowledge layer | Context layer |
|---|---|---|
| **Holds** | Things that are true: who a client is, what a bond is | Things that happened: what was asked, decided or observed |
| **Node type** | Entities | Episodes |
| **Changes** | Slowly | Constantly |
| **Written by** | Ingestion from source systems | The harness, after agent steps, and extraction from desk communications |

Both live in the same store. That is what makes it useful: ask about a deal and you get the deal, plus what was asked last week, what the agent concluded and what is still open.

## Episodes

An episode records something that happened. Each one holds:

| Field | Meaning |
|---|---|
| `summary` | Short account of what happened, so an agent can read it quickly |
| `timestamp` | When it happened |
| `state` | Where things stand, for example open or resolved |
| `source` | Which agent or person it came from |
| `confidence` | Confirmed, or only a staged insight |

Source and confidence tell an agent how far to trust it.

### How an episode connects

Nothing floats loose:

1. Every episode links to at least the **user** and the **session** it came from.
2. Entity extraction finds what it was about, such as "Acme".
3. If that entity exists, the episode links to it. If not, a new node is created and linked.

```mermaid
flowchart LR
  E([Episode<br/>summary, timestamp, state,<br/>source, confidence])
  E -- BY --> U[User]
  E -- IN --> S[Session]
  E -- ABOUT --> D[Deal: Acme]
  E -- ABOUT --> C[Client]
  C -- INVOLVED_IN --> D
  U -- COVERS --> C
```

## Building it

1. **Schema first, technology second.** Write down the entities and how they link. Keep it to about ten types to start.
2. **Pick a store.** Neo4j is a sensible default.
3. **Build ingestion** from the source systems, driven by events where possible so the graph stays live.
4. **Add episodes** through the harness's post-step hook.
5. **Promote patterns.** When episodes keep showing the same thing, move it into the knowledge layer.

## Example: the municipal products business

Four clusters, with desk colour sitting on top as episodes.

```mermaid
flowchart TB
  subgraph I[1. Instruments]
    ISS[Issuer] --> ISU[Issue] --> CU[CUSIP]
    OB[Obligor] --> ISU
  end
  subgraph M[2. Market]
    TR[MSRB trade]
    CV[Yield curve]
    CAL[New-issue calendar]
  end
  subgraph B[3. Our book]
    POS[Position]
    RSK[Risk]
  end
  subgraph P[4. People]
    T[Trader]
    ST[Sales trader]
    CL[Client]
  end
  TR --> CU
  CAL --> ISU
  CV -. prices .-> CU
  POS --> CU
  RSK --> POS
  T --> POS
  ST --> CL
  CL -. interested in .-> ISS
  EP([Episodes: desk colour]) -.-> I
  EP -.-> M
  EP -.-> P
```

### 1. Instruments

| Entity | Notes |
|---|---|
| Issuer | A state, city, school district or authority |
| Issue | One bond sale by an issuer |
| CUSIP | Each individual bond within an issue |
| Obligor | Who actually pays. For a hospital bond that is the hospital, not the issuing authority |

Details to capture: general obligation or revenue, revenue source, tax status, call schedule, ratings and insurer. Sector and state are worth making nodes, because people search and trade by them.

### 2. Market

| Entity | Notes |
|---|---|
| Trade | MSRB-reported trades, linked to the CUSIP |
| Yield curve | Benchmark curves such as MMD |
| New-issue calendar | What is coming, when and how large |
| Fund flows | Money moving in and out of muni funds |

### 3. Our book

Positions, inventory, risk and P&L, tied to the CUSIP and to the trader who owns them.

### 4. People and relationships

Traders, sales traders and clients, plus:

- which states, sectors and durations each account cares about
- which funds each client runs, and what each fund is allowed to buy
- who showed what to whom, who bid and who passed

This is where sales traders come in. Their knowledge is mostly relationships, which suits a graph.

### Useful links

| From | Link | To |
|---|---|---|
| Issuer | ISSUED | Issue |
| Issue | CONTAINS | CUSIP |
| Obligor | PAYS | Issue |
| Trade | OF | CUSIP |
| Trader | OWNS | Position |
| Position | IN | CUSIP |
| Sales trader | COVERS | Client |
| Client | MANAGES | Fund |
| Fund | HAS | Mandate |
| Fund | HOLDS | CUSIP |
| Client | INTERESTED_IN | State, Sector, Duration band |
| Client | BID_ON / PASSED_ON | CUSIP |
| Episode | ABOUT | Any entity |

## Capturing what traders know

Capture it where it already happens. Nobody on a desk will fill out forms.

**1. Use what they already write.** Run extraction over Bloomberg chats, morning call notes, desk colour emails and sales recaps. For example:

> "Texas school paper is heavy, no one's bidding the long end."

```yaml
episode:
  summary: Texas school bonds are heavy, with no bids at the long end
  timestamp: 2027-01-04T09:12:00-05:00
  state: open
  source: {type: trader, channel: chat}
  confidence: staged
  about:
    - {type: State, name: Texas}
    - {type: Sector, name: School district}
    - {type: DurationBand, name: Long end}
```

**2. Ask one question in the flow.** When a trader passes on a bid or moves a level, ask "Why?" and accept a one-line answer. Those reasons are the real market read.

**3. Interview the best traders.** Spend an hour each with two or three. Ask how they read a new issue and what they check first. Write the answers up as rules of thumb in the knowledge layer.

## How it all ties together

A sales trader asks: *"Who might want this Texas school bond?"*

1. **Push.** The harness loads the sales trader's profile and the clients they cover.
2. **Knowledge.** The graph goes from the CUSIP to its issue, issuer, state and sector, then to clients interested in that state, sector and duration.
3. **Context.** Recent episodes add that the long end has been heavy, and that one of those clients passed on a similar bond last week, and why.
4. **Pull.** The agent queries for recent trades in the CUSIP.
5. **Answer.** It suggests clients, with reasons.
6. **Write-back.** If the sales trader decides to show the bond to one of them, that decision is saved as an episode for next time.

## Proposed additions

Suggestions to accept or reject before building:

- **Keep high-volume data out of the graph.** Leave raw trades, prices and risk history in their existing databases. Put the entities, latest values and a reference in the graph.
- **Match identifiers exactly.** Resolve CUSIPs by exact match, never by a model's guess. Mark nodes created from text as provisional until someone confirms them, or duplicates will build up.
- **Let market colour expire.** "Heavy" may be wrong by tomorrow. Give colour a shelf life and rank recent episodes first.
- **Clear chats and client data with compliance first.** Extraction from Bloomberg chats, and who can see client activity, both need sign-off and access controls.
- **Check data licences.** Benchmark curves and CUSIP data usually come with terms on storage and redistribution.

## First use case: what is this client looking for?

The desk thinks from the client's side, so the first question to answer is:

> "What would this client be interested in right now?"

That makes the **client node the hub** of the first version.

```mermaid
flowchart LR
  F[Fund] --> C((Client))
  MA[Mandate] --> F
  H[Holdings] --> F
  A[Activity with us<br/>bought, sold, passed] --> C
  E([Episodes from<br/>sales conversations]) -.-> C
  C --> MT{Match}
  INV[Our inventory] --> MT
  CAL[New-issue calendar] --> MT
  MT --> R[Ranked bonds,<br/>each with a reason]
```

### What hangs off the client

| Piece | What it tells you | Where it comes from |
|---|---|---|
| Funds and mandates | A high-yield muni fund and a New York fund at the same client want different bonds | Client records, fund documents |
| Holdings | What each fund already owns | Public fund filings |
| Activity with us | What they bought, sold or passed on, and why | Our trade and inquiry records |
| Preferences | The states, sectors, maturities and credit quality they lean toward | Derived from holdings and activity |
| Episodes | What they said lately, such as "looking for California hospital paper, 20 years out" | Sales chats and calls |

Two limits on the data:

- **MSRB trade data doesn't name the customer.** Use it for prices and market activity, not to work out what a client traded.
- **Public holdings are delayed.** Treat them as background. Recent conversations and activity say more about today.

### How the answer is built

1. Load the client's funds, mandates, holdings and recent activity.
2. Add recent episodes, newest first.
3. Match that profile against inventory and the new-issue calendar.
4. Return a short list with the reason for each bond.

An example answer: *"Five bonds we hold fit what they've been asking for, plus the Texas deal pricing Tuesday. They are light on New York and want longer duration."*

### The same graph, asked the other way

"Who should I call about this bond?" uses the same nodes, starting from the bond: who bought that state, sector and maturity, who passed and why, and who has been asking. Once the client version works, this one needs little extra.

## First version

Build in this order:

1. **Client, Fund and Mandate**, with State, Sector and Duration band for preferences.
2. **Episodes** from sales conversations. They matter most early on.
3. **Issuer, Issue and CUSIP**, then activity with us and holdings.
4. **Matching** against inventory and the new-issue calendar.

Add risk, P&L and yield curves later.

## Open questions

- Which client should be the pilot?
- Where are client mandates and inquiries recorded today?
- Which source systems hold inventory and the new-issue calendar?
- Who on the desk confirms staged insights?
