# Vahtimestari

A governed digital workforce on ServiceNow: AI agents do real service work (first, covering a
sick cleaner's visits, ported from Vuorovahti; later, incident triage) only through one gateway
that checks identity, policy and a kill switch, asks people to approve risky actions, and writes
everything to an insert-only ledger priced in euros. Built on a free developer instance (PDI);
the agent runs outside it (Claude through MCP). Portfolio project for Sofigate's Generation AI
team (Junior AI Advisor) and similar roles, and meant to be a reusable kit.

# Working agreement
- Onni must be able to explain every line in an interview. Work in small steps; after each step
  explain briefly what changed and why, plus one alternative you didn't choose.
- Every behaviour change gets a test: ATF on the platform, unit tests in `bridge/` and `evals/`.
  Tick the checkbox in docs/PLAN.md when an item is done.
- Don't commit or push. Onni reviews the diff and commits himself. Onni creates every account
  (ServiceNow, GitHub) and types every credential himself.
- Ask before adding a dependency.
- Fictional data only: an invented company and people with Finnish names; no real companies,
  customers, systems, or employers Onni has applied to.
- Zero cost: no paid APIs, nothing that needs a card. The only model is Claude through Onni's
  subscription (Claude Desktop or Claude Code).
- Secrets live in `.env`; never read it, never commit it. `.env.example` holds placeholders.
- ServiceNow facts come from official docs. Don't guess an API: look it up, then add it with its
  link to docs/SERVICENOW.md.
- Be honest about AI help in write-ups.

# The plan and the agenda
@docs/PLAN.md
@docs/AGENDA.md

PLAN.md holds the principles, stages 0-15, each stage's checklist and "done when", and the
coverage rules ported from Vuorovahti. AGENDA.md says what's happening now. When code and the
plan disagree, follow the plan or ask Onni; when the plan changes, update it and log it in the
agenda.

# Workflow for each plan item
`/next-step` (add `coach` for Onni to write the core himself) → `/check` → `/review` → `/quiz`
→ Onni commits → `/agenda` at the end of the session. Before a release: `/writeup`.

Definition of done: works on the PDI, has tests (including the failure case), the source in
`servicenow/` matches the instance, the plan box is ticked, and Onni can explain it.

# Principles that shape code
- The gateway is the only door. Agent users get one role that only calls the gateway; ACLs deny
  them everything else, including the Table API.
- The gateway is trusted code and agents are not: it checks kill switch, agent status, allowed
  tools and policy, then acts itself and writes the ledger.
- Rules decide, the model proposes. Eligibility, ranking and policy are deterministic script
  includes with ATF tests.
- Governance code knows nothing about any process. A new process adds tools, catalog rows and
  scenarios only.
- Every write takes an idempotency key. The ledger is insert-only.
- A rules-only agent must always be able to do what the AI agent does.

# Layout
- `servicenow/` scoped app (SDK + Fluent) · `bridge/` MCP bridge and rules-only agent ·
  `evals/` scenarios and runner · `docs/` plan, agenda, architecture, decisions, platform notes,
  advisor pack.

# Commands
Filled in during stage 0 with what actually worked (SDK auth, build, install; bridge tests).
The SDK is pinned: `npx @servicenow/sdk@4.14.0 <command>` (Node 20+).
- Auth (Onni, in his own terminal: the prompts don't work through `!`):
  `npx @servicenow/sdk@4.14.0 auth --add https://dev495448.service-now.com --type basic --alias pdi`
- Check: `npx @servicenow/sdk@4.14.0 auth --list`, then a read that proves the login works:
  `npx @servicenow/sdk@4.14.0 query sys_properties -q "name=sn_appauthor.all_company_keys" -f name,value --auth pdi`

# Conventions
- Scope prefix: decided at `now-sdk init`; record it here. The PDI's company code is `2327751`
  (`sn_appauthor.all_company_keys`), so the scope is `x_2327751_...`, at most 18 characters.
- English for code, comments, docs and the UI (DECISIONS 008); Finnish names in demo data.
- Times: the instance runs in Europe/Helsinki; visits use local wall-clock time as in Vuorovahti.
- Anything changed on the instance by hand is synced back into `servicenow/` before a commit.

# Gotchas
- The PDI hibernates and is reclaimed after 10 days without a login (if older than 90 days).
  Nothing may exist only on the instance.
- Now Assist, AI Agent Studio and the MCP Server Console aren't available on a PDI.
- `GlideRecord` ignores ACLs and `GlideRecordSecure` applies them: the gateway uses GlideRecord
  on purpose after its own checks; code acting for a person uses Secure.
- ATF doesn't test UI Builder pages; test workspace logic on the server side.
