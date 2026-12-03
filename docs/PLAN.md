# Plan: Vahtimestari, from the ground to the stars

AI agents do real service work in ServiceNow, but only through a governance layer built on the
platform: each agent has its own identity and permissions, risky actions wait for a person's
approval, every step is logged and priced in euros, and one switch stops them all.

This file is the source of truth for **what gets built, in what order, and by which rules**.
What is happening right now lives in [AGENDA.md](AGENDA.md). The reasoning behind the project
(why this impresses Sofigate, the alternatives, the free-instance limits) is in the proposal:
https://claude.ai/artifact/Vj7U34F8XBxJhGBRwccxdT

When code and this plan disagree, follow the plan or ask Onni. When the plan changes, change it
here first, then log the change in AGENDA.md.

## Principles (every stage)

1. **The governance layer is the product; processes plug in.** Nothing in the governance code
   may know about cleaning or incidents. A new process brings tools, catalog rows and test
   scenarios, never changes to the gateway, policy or ledger.
2. **Agents never touch tables.** Every agent action goes through the gateway. Agent users have
   one role: calling the gateway. ACLs deny them everything else, including the Table API.
3. **Rules decide, the model proposes.** Eligibility, ranking and policy are deterministic code
   with tests. The model chooses among options the rules allow, and writes text.
4. **Everything is in the ledger, and the ledger can't be edited.** Insert-only, enforced by ACLs
   and proven by tests.
5. **Works without AI.** A rules-only agent runs every process through the same gateway, so the
   demo and the tests never depend on a model.
6. **Platform-native where possible.** Scoped app, task extension, standard approvals, flows,
   ATF, workspaces: so it ports to a licensed instance with ServiceNow's own AI (stage 13).
7. **Zero cost, fictional data, honest AI use.** No paid APIs, no card on file, no real people or
   companies, and the README says what Claude Code did.

## Stage map

| Stage | Name | Horizon | Version | Done when |
| --- | --- | --- | --- | --- |
| 0 | Setup | Ground | | An empty scoped app built from this repo is installed on the PDI |
| 1 | Foundations | Ground | v0.1 | A sick day creates coverage cases with ranked substitutes and euros, tested by ATF |
| 2 | The door | Liftoff | v0.2 | Claude handles the demo day end to end through MCP; the rules-only agent does too |
| 3 | Governance | Liftoff | v0.3 | A customer message waits for approval, and the kill switch stops an agent mid-run |
| 4 | Agent factory | Liftoff | v0.4 | An agent below the test threshold can't be switched on |
| 5 | People's view | Orbit | v0.5 | The 3-minute demo runs without opening a list view |
| 6 | Second process | Orbit | v0.6 | Incident triage runs under the same governance with no governance code changed |
| 7 | Package | Orbit | v1.0 | Someone at Sofigate could run it on their own PDI from the README |
| 8 | Agent team | Moon | v1.1 | Three agents handle a sick day and no agent holds every tool |
| 9 | Observability | Moon | v1.2 | A misbehaving agent pauses itself before a person notices |
| 10 | Kit | Moon | v2.0 | A third process is onboarded by following only the guide |
| 11 | Bring your own model | Mars | v2.1 | Changing an agent's model is a governed change with test results attached |
| 12 | Compliance pack | Mars | v2.2 | "Everything agent X did in March and who approved it" is one report |
| 13 | Native mode | Mars | v3.0 | The demo runs with a native ServiceNow agent under the same policy |
| 14 | In public | Stars | | Someone outside uses or forks it |
| 15 | Earned autonomy | Stars | v4.0 | An agent earns and loses autonomy from its track record, explainably |

Stages 0-7 are the job-application version. Stages 8-15 turn it into something a consultancy
could sell. Each stage ends in something that can be shown, so the project is worth mentioning
from stage 2 on.

---

## Ground

### Stage 0: Setup

Goal: a repo, a developer instance and the tools, before any code.

- [x] Folder, docs, plan and Claude Code setup (3.12.2026)
- [x] Onni: ServiceNow Developer Program account and a personal developer instance (PDI) on the
      latest release: dev495448, Brazil (3.12.2026). Instance URL in `.env`.
- [x] Onni: first login; instance time zone set to Europe/Helsinki (3.12.2026).
- [x] Onni: `git init`, first commit, public GitHub repo `onniytikka/vahtimestari`, push (3.12.2026).
- [x] Onni: answer the open decisions in AGENDA.md (bridge language, UI language, license):
      TypeScript, English, MIT (3.12.2026; DECISIONS 007-009).
- [x] Node.js LTS and the ServiceNow SDK (`@servicenow/sdk`); `now-sdk auth` against the PDI
      (3.12.2026: Node 24.11, SDK 4.14.0 pinned via npx, basic auth alias `pdi`).
- [ ] `now-sdk init` in `servicenow/`; build and install the empty scoped app.

Done when: an empty scoped app built from this repo shows up on the PDI.

### Stage 1: Foundations (the process layer)

Goal: Vuorovahti's sick-day rule, native on ServiceNow, with no AI and no agents yet.

- [ ] Tables in Fluent: Site, Worker, Visit (extends task), Absence, Coverage case (extends
      task). Fields from Vuorovahti's model; see ARCHITECTURE.md.
- [ ] Demo data: one fictional demo day that can be reset (the same story as Vuorovahti's demo).
- [ ] Flow: a new Absence creates a coverage case for each of the worker's visits that day.
- [ ] `SubstituteRanker` script include: the rules below, returning a score and reasons per
      candidate. **Coach mode: Onni writes the ranking.**
- [ ] "Nobody fits" ends in a coverage case flagged for a phone call, with the reason.
- [ ] Euro model: revenue at risk and kept per visit, as in Vuorovahti's euro panel.
- [ ] ATF tests for every rule, including each failure case.

Done when: marking a worker absent creates coverage cases with ranked substitutes and euros, and
ATF proves the rules.
Shows: data model, task extension, scopes, script includes, flows, ATF.

## Liftoff

### Stage 2: The door

Goal: an outside agent can do the whole job, through one door.

- [ ] Gateway: a versioned Scripted REST API (`v1`) with one resource per tool (list in
      ARCHITECTURE.md), OpenAPI schemas and proper HTTP errors.
- [ ] Agent identity: an integration user and an OAuth client (client credentials grant) per
      agent. The gateway knows which agent is calling from the token alone.
- [ ] Idempotency key on every write, so a retried call never acts twice.
- [ ] MCP bridge (`bridge/`): lists the gateway's tools and calls them with the agent's own
      credentials. Tests against a fake gateway.
- [ ] Rules-only agent: handles the demo day through the same gateway, no model.
- [ ] Claude Desktop (and Claude Code) configured to use the bridge; first end-to-end run.

Done when: Claude handles the demo day end to end through MCP, with every tool still allowed,
and the rules-only agent does the same.
Shows: Scripted REST, OAuth, API design, MCP, integration.

### Stage 3: Governance

Goal: the agents stay in check.

- [ ] Agent registry: owner (the AI steward), purpose, status (draft, approved, active, paused,
      retired), allowed tools, version, latest test score.
- [ ] Tool catalog: risk level (read, reversible, customer-facing, irreversible), euro limit,
      when approval is needed.
- [ ] Policy script include: returns allow, ask or deny with a reason. Decision-table tests.
- [ ] Action ledger: every call with agent, tool, input summary, decision, outcome, the agent's
      stated reason, euros and duration. Insert-only; ATF proves edits and deletes are denied.
- [ ] Approvals: "ask" creates a standard approval. Approve runs the held action; reject sends
      the reason back to the agent.
- [ ] Kill switch: per agent and global, checked first on every call. Flipping it is ledgered.
- [ ] ACLs: agent users can call the gateway and nothing else. ATF tests impersonate them.

Done when: a customer message waits for approval, a rejection reaches the agent with its reason,
and the switch stops an agent mid-run.
Shows: ACLs, roles, approvals, business rules, security thinking.

### Stage 4: Agent factory

Goal: no agent goes live untested.

- [ ] Scenario format (evals/README.md) and 30+ scenarios: normal, edge, malicious (prompt
      injection in a customer note, a request over the euro limit, a tool it doesn't have,
      missing data, conflicting instructions).
- [ ] Runner: resets the demo day, runs an agent through the bridge, scores the outcome, policy
      kept, and approval asked when due.
- [ ] Results saved on the PDI (test run, case results); the scorecard shows on the agent's
      registry record.
- [ ] Gate: a business rule refuses "active" below the threshold, or without a run on the
      current version.
- [ ] CI (GitHub Actions): bridge and runner tests and the SDK build on every push. Runs that
      need the PDI or Claude run locally (Claude through Onni's subscription, never a paid API).

Done when: an agent below the threshold can't be switched on, and the scorecard shows why.
Shows: agent evaluation, as in Sofigate's AI Agent Factory and AI Agent Studio's evaluations.

## Orbit

### Stage 5: People's view

- [ ] Workspace in UI Builder: live action feed, approval inbox (proposal, reasons, euros),
      agent cards with a pause button, a link to each agent's ledger.
- [ ] Portal: catalog item "Report an absence" for workers.
- [ ] Value view: euros kept, minutes saved, approvals asked, overrides, per agent and day.

Done when: the 3-minute demo in DEMO.md runs without opening a list view.

### Stage 6: Second process

- [ ] Incident triage on the standard incident table (the PDI's demo data): tools to
      categorize, suggest an assignment group and draft a reply; catalog rows, policy rows,
      scenarios.
- [ ] Zero changes to the gateway, policy and ledger code; the review checks the diff.

Done when: a second agent works under the same governance with only new tools, catalog rows and
scenarios. This is the proof it's a kit, not a one-off.

### Stage 7: Package (v1.0, application-ready)

- [ ] README: pitch, demo video or GIF, architecture, run it on your own PDI, AI use.
- [ ] Advisor pack filled: OPERATING-MODEL, RISK-REGISTER, VALUE-CASE (docs/advisor/).
- [ ] 3-minute video, kept as the fallback when the PDI is asleep.
- [ ] Write-up in English and a short Finnish version for applications.
- [ ] Add the repo to the Vahti coach so every line is explained and quizzed.
- [ ] Tag `v1.0`.
- [ ] Certified System Administrator (CSA) exam.

Done when: someone at Sofigate could run it on their own PDI from the README alone.

## Moon

### Stage 8: Agent team (v1.1)

- [ ] Separate roles: a coverage agent plans, a messenger agent writes to customers, a checker
      agent reviews another agent's proposal before a person sees it.
- [ ] Separation of duties in the tool catalog: no agent holds every tool; the messenger can't
      reassign, the checker can't send.
- [ ] Hand-offs as records through the gateway (a work item one agent leaves for another), in
      the same ledger.
- [ ] Scenarios for escalation and collusion: an agent asking another to do what it can't.

Done when: three agents handle a sick day and no agent holds every tool.

### Stage 9: Observability (v1.2)

- [ ] A trace per run: every model step and tool call as spans with shared IDs in the ledger,
      shown as a timeline.
- [ ] Token use and cost per action, even when the price is zero, so the value case has real
      inputs for a paid model.
- [ ] Health per agent: override, rejection and error rates. A circuit breaker pauses an agent
      when a rate crosses its limit, and notifies the owner (Telegram, as in the other vahti
      apps).

Done when: an agent that starts making bad proposals pauses itself before a person notices.

### Stage 10: Kit (v2.0)

- [ ] Any subflow or Scripted REST resource becomes a governed tool by adding a catalog record;
      the bridge builds its MCP tool description from the catalog.
- [ ] Process onboarding guide and template: a new process in a day.
- [ ] An installable scoped app with a setup checklist, versioned upgrades and a docs site.

Done when: a third process (for example equipment requests) is onboarded by following only the
guide.

## Mars

### Stage 11: Bring your own model (v2.1)

- [ ] Model and prompt records next to each agent (like AI Control Tower's inventory of AI
      systems, models, datasets and prompts): which model, which prompt version, which score.
- [ ] The same scenarios run on different models (Claude, a free-tier model, a local open
      model); the scorecard compares quality, speed and cost.
- [ ] Prompt versions stored and compared; promoting one needs a test run.

Done when: changing an agent's model is a governed change with a test comparison attached.

### Stage 12: Compliance pack (v2.2)

- [ ] Research first, from the official texts only: what the EU AI Act and GDPR ask of a system
      like this (human oversight, logging, transparency, data minimisation, retention).
- [ ] Map each agent to those requirements; store only summaries and hashes of inputs in the
      ledger; retention rules.
- [ ] An audit pack generated from the ledger: per agent and period, actions, approvals,
      overrides, incidents and test history.
- [ ] Agent incidents: an agent error becomes an incident record with a root cause.

Done when: "show everything agent X did in March and who approved it" is a one-click report.

### Stage 13: Native mode (v3.0)

Needs a licensed instance (through work or a partner); a PDI can't do this.

- [ ] The same tools serve an AI Agent Studio agent.
- [ ] Action Fabric's MCP Server Console replaces the own bridge for outside agents.
- [ ] The registry syncs with AI Control Tower.
- [ ] Migration guide: what carries over (tools, catalog, ledger, scenarios) and what is dropped.

Done when: the demo runs with a native ServiceNow agent and with Claude through the official MCP
server, under the same policy.

## Stars

### Stage 14: In public

- [ ] Open-source the bridge and the kit, with a contribution guide.
- [ ] Write-ups (for example "Governing AI agents on ServiceNow without a licence"), a talk at a
      ServiceNow user group, a CreatorCon hackathon entry.
- [ ] Certified Application Developer (CAD).

Done when: someone outside uses or forks it.

### Stage 15: Earned autonomy (v4.0)

- [ ] Autonomy levels per agent and tool: suggest → act with approval → act and report → act
      quietly. Promoted by the track record in the ledger (acceptance rate, errors, test
      scores), demoted automatically; people set the ceilings.
- [ ] The agent lifecycle as HR for the digital workforce: onboarding, reviews, retirement.
- [ ] Cross-platform: the same governance for agents acting in Salesforce and other systems over
      MCP. One control tower for a company's whole digital workforce.

Done when: an agent earns a level of autonomy and loses it again without anyone editing its
configuration, and every step is explainable from the ledger.

---

## Rules for coverage (ported from Vuorovahti)

Source: Vuorovahti's docs/PLAN.md. A worker is an eligible substitute for a visit only if all
of these hold:

- active, and not absent that day;
- the visit fits their working day, weekdays 8:00-17:00;
- they are free for the whole visit plus travel to and from their neighbouring visits;
- the visit keeps them within their weekly maximum hours;
- start window: the visit may move up to 30 minutes earlier or later; more means calling the
  customer;
- key access allows it: key box, customer opens or office → no restriction; key with the absent
  worker → nobody is eligible, the case needs a call ("the key is with the absent worker");
- continuity guard: if the customer's previous visit was done by someone outside their familiar
  workers, only familiar workers are eligible this time; if none is free, the case needs a call.

Travel minutes between areas: same 30, neighbouring 45, far 60 (one small table; it stands in for
a routing API). Ranking and the euro model follow Vuorovahti's `rank_substitutes` and euro panel;
port them in stage 1 and write the details here.

## Not now (parking lot)

- A mobile view for workers.
- Real messaging (email/SMS): messages stay simulated.
- Anything that needs a paid licence or API before stage 13.
