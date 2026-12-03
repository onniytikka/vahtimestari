# Agenda

The living list of what's happening now. Claude updates it at the end of every session with
`/agenda`; Onni edits it whenever he likes. The build order and rules are in [PLAN.md](PLAN.md).

Last updated: 3.12.2026, after the SDK setup.

## Now

Stage 0, setup. PDI, GitHub repo, decisions and SDK auth are done (SDK 4.14.0, alias `pdi`).
Last item: `now-sdk init` in `servicenow/`, then build and install the empty scoped app.

## Next

1. `now-sdk init` with scope `x_2327751_vahti`; build and install; record the commands in
   CLAUDE.md.
2. Stage 1: tables in Fluent, starting with Visit (extends task).
3. Stage 1: demo data for the demo day.

## Before the Sofigate interview (Wed 9.12, 13:45)

Optional, if there are two free evenings: build the Visit table extending task and
one record-triggered flow. Then "I've started building it" is true, and you can talk about the
platform from your own hands. In the interview, present Vahtimestari as what you're building
next, never as finished (the 30-second Finnish pitch is in the proposal doc).

## Waiting on Onni

- [x] Unzip `vahtimestari-claude-setup.zip` (from the chat) into this folder, so `.claude/`
      (settings and the skills) sits next to CLAUDE.md. Remote tools can't write `.claude`.
- [x] ServiceNow Developer Program account and a PDI: dev495448, Brazil release; URL in `.env`.
- [x] First login to the PDI; time zone set to Europe/Helsinki.
- [ ] Keep the PDI's admin password in your password manager (never in the repo), and log in at
      least weekly so the instance isn't reclaimed.
- [x] `git init`, first commit, public repo `onniytikka/vahtimestari`, push.
- [x] Answer the open decisions: TypeScript, English UI, MIT.
- [x] SDK login: `auth --add` in your own terminal, alias `pdi`.
- [ ] Put your surname in `LICENSE` (`git commit --amend --no-edit` while unpushed), then push
      the SDK-setup commit.

## Open decisions

| Decision | Options | Recommendation |
| --- | --- | --- |
| App scope name (max 18 chars, must start `x_2327751_`) | `x_2327751_vahti`, `x_2327751_vahtimes`, other | `x_2327751_vahti`: short, readable in table names like `x_2327751_vahti_visit`. |

Settled 3.12.2026: TypeScript, English UI, MIT ([DECISIONS.md](DECISIONS.md) 007-009).

## Log

- 3.12.2026: Proposal written (Claude doc). Repo skeleton, plan to stage 15 and Claude Code
  setup created in Personal projects.
- 3.12.2026: PDI dev495448 provisioned on the Brazil release (the current one; Australia is
  still offered). Build Agent, ServiceNow Studio and App Engine Studio come installed.
- 3.12.2026: First login; instance time zone Europe/Helsinki.
- 3.12.2026: Repo pushed to github.com/onniytikka/vahtimestari; default branch renamed master → main.
- 3.12.2026: Decisions 007-009 accepted: TypeScript bridge and runner, English UI, MIT license.
- 3.12.2026: SDK 4.14.0 pinned via npx; `now-sdk auth` alias `pdi` works (query read the
  company code 2327751). SDK facts in SERVICENOW.md, commands in CLAUDE.md.
