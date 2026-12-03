# Architecture (draft)

Draft written at setup. Each stage firms up its part; when the code differs from this file,
update this file in the same change.

## The parts

```mermaid
flowchart LR
    subgraph outside["Outside the instance"]
        agent["AI agent<br/>Claude, or any MCP client"]
        rules["Rules-only agent<br/>(no model)"]
        bridge["MCP bridge<br/>one OAuth identity per agent"]
        factory["Agent factory<br/>scenarios + runner"]
        gh["GitHub<br/>Fluent source, ATF, CI"]
    end
    subgraph pdi["ServiceNow developer instance · scoped app"]
        gw["Agent gateway<br/>Scripted REST API v1"]
        policy["Policy check<br/>allow · ask · deny"]
        proc["Process tools<br/>coverage, incident triage"]
        gov["Governance records<br/>registry, catalog, ledger,<br/>approvals, kill switch"]
        ws["Approver workspace"]
        portal["Portal: report an absence"]
    end
    agent --> bridge
    rules --> bridge
    factory --> bridge
    bridge --> gw
    gw --> policy
    policy -- allow --> proc
    policy -- ask --> gov
    portal --> proc
    ws --> gov
    gh -- build and install --> pdi
```

The gateway is trusted code; agents are not. Agent users can only call the gateway. The gateway
checks who is calling and what policy says, then does the work itself and writes the ledger.

## One call, step by step

```mermaid
sequenceDiagram
    participant A as Agent (via MCP bridge)
    participant G as Gateway
    participant P as Policy
    participant T as Tool (script include / subflow)
    participant L as Ledger
    participant H as Approver
    A->>G: POST /v1/tools/{tool} + idempotency key (OAuth token)
    G->>G: who is this agent? kill switch? status active?
    G->>P: decide(agent, tool, input)
    alt allow
        P-->>G: allow + reason
        G->>T: run
        T-->>G: result
        G->>L: insert (decision allow, outcome, euros)
        G-->>A: 200 result
    else ask
        P-->>G: ask + reason
        G->>L: insert (decision ask, held)
        G->>H: approval request
        G-->>A: 202 waiting for approval (ticket)
        H-->>G: approve / reject
        G->>T: run held action (on approve)
        G->>L: insert (outcome)
    else deny
        P-->>G: deny + reason
        G->>L: insert (decision deny)
        G-->>A: 403 + reason
    end
```

## Data model (stage 1 and 3)

Table names get the app's scope prefix, decided at `now-sdk init`.

| Table | Extends | Key fields | Stage |
| --- | --- | --- | --- |
| Site | | name, area, key access, familiar workers | 1 |
| Worker | | person (sys_user), area, weekly max hours, active | 1 |
| Visit | task | site, worker, date, start, duration, price, previous worker | 1 |
| Absence | | worker, date, reason, cancelled | 1 |
| Coverage case | task | visit, absence, ranked candidates (JSON), outcome, euros at risk | 1 |
| Agent | | name, owner, purpose, status, user, OAuth client, allowed tools, version, latest score | 3 |
| Tool | | name, gateway resource, risk level, euro limit, approval rule, process | 3 |
| Action | | agent, tool, idempotency key, input summary, decision, reason, outcome, euros, duration, approval | 3 |
| Test run / case result | | agent, version, model, scenario, passed, notes | 4 |

## Gateway tools (stage 2 draft)

| Tool | Does | Risk (stage 3) |
| --- | --- | --- |
| `list_open_cases` | Today's open coverage cases | read |
| `get_case` | One case with the visit, site and history | read |
| `rank_substitutes` | Runs SubstituteRanker for a case | read |
| `reassign_visit` | Gives the visit to a substitute | reversible |
| `draft_customer_message` | Fills the message template for a case | read |
| `send_customer_message` | Sends (simulated) the message to the customer | customer-facing |
| `flag_for_call` | Marks the case "needs a call" with the reason | reversible |

## Policy (stage 3 draft)

Checked in this order; the first rule that matches decides.

| # | Condition | Decision |
| --- | --- | --- |
| 1 | Global or agent kill switch on | deny: "paused" |
| 2 | Agent not active | deny: "agent not active" |
| 3 | Tool not in the agent's allowed tools | deny: "tool not allowed" |
| 4 | Idempotency key seen before | return the earlier result, act nothing |
| 5 | Risk is irreversible | ask |
| 6 | Risk is customer-facing | ask (until stage 15 earns more) |
| 7 | Euros involved over the tool's limit | ask |
| 8 | Otherwise | allow |

## Identity and access

- One integration user and one OAuth client (client credentials grant) per agent. The token says
  which agent is calling; no shared accounts.
- Agent users hold one role, which only lets them call the gateway API. ACLs deny everything
  else, including the Table API. ATF tests prove it by impersonating them.
- People: process owner, approver, AI steward (agent owner), admin. Roles in
  advisor/OPERATING-MODEL.md.
- Ledger rows: insert by the gateway only; no update or delete for anyone.

## What runs where

| Part | Runs on | Cost |
| --- | --- | --- |
| Scoped app (tables, flows, gateway, policy, ledger, workspace) | The free PDI | Free |
| MCP bridge, rules-only agent, scenario runner | Onni's computer | Free |
| AI agent | Claude Desktop or Claude Code on Onni's subscription | No extra cost |
| Source, CI | GitHub | Free |
