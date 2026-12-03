# Vahtimestari

**A governed digital workforce on ServiceNow.** AI agents do real service work, such as covering
a sick cleaner's visits or triaging IT incidents, but only through a governance layer built on
the platform:

- each agent has its own identity and permissions;
- risky actions wait for a person's approval;
- every step is logged in a ledger nobody can edit, and priced in euros;
- one switch stops them all.

It runs on a free ServiceNow developer instance. ServiceNow's own AI products (Now Assist, AI
Agent Studio, the MCP Server Console, AI Control Tower) aren't available there, so the agent
(Claude, or any MCP client) runs outside and comes in through one checked door. Part of the
*vahti* family, after Vuorovahti, Sähkövahti and Monivahti: the *vahtimestari* (caretaker)
keeps watch over the agents.

> **Status: stage 0, setup.** Nothing is built yet. The plan runs from stage 0 to stage 15;
> see [docs/PLAN.md](docs/PLAN.md) and what's happening now in [docs/AGENDA.md](docs/AGENDA.md).

## How it works

```mermaid
flowchart LR
    agent["AI agent (Claude)"] --> bridge["MCP bridge"] --> gw["Gateway API"]
    gw --> policy{"Policy"}
    policy -- allow --> tools["Process tools"]
    policy -- ask --> approver["Approver"]
    policy -- deny --> ledger["Ledger"]
    tools --> ledger
    approver --> ledger
```

More in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md); the demo story is in
[docs/DEMO.md](docs/DEMO.md).

## Repository layout

| Path | What |
| --- | --- |
| `servicenow/` | The scoped app (ServiceNow SDK and Fluent): tables, rules, flows, the gateway, ACLs, ATF tests |
| `bridge/` | The MCP bridge and the rules-only agent |
| `evals/` | The agent factory: test scenarios and their runner |
| `docs/PLAN.md` | Stages 0-15, principles and rules: the source of truth |
| `docs/AGENDA.md` | Now, next, waiting, open decisions, log |
| `docs/ARCHITECTURE.md` | Parts, data model, gateway tools, policy, identities |
| `docs/DECISIONS.md` | Why things are the way they are |
| `docs/SERVICENOW.md` | Platform facts with their sources |
| `docs/advisor/` | Operating model, risk register, value case |
| `CLAUDE.md`, `.claude/` | How Claude Code works in this repo |

## Running it

Written in stage 0 once the PDI and the SDK project exist: you'll need your own free ServiceNow
developer instance, Node.js and the ServiceNow SDK.

## AI use

Built with Claude Code as a pair programmer and coach. Onni decides the design, writes the core
rules himself (coach mode) and reviews every change; each stage's write-up says what Claude did.
Claude is also the demo's agent, through Onni's own subscription.

## Data and cost

All data is fictional. No paid APIs; it runs on a free developer instance.

## License

To be decided (see docs/AGENDA.md).
