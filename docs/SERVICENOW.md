# ServiceNow notes

The platform facts this project relies on, each with the official page it came from. Claude Code
adds to this file instead of guessing APIs; anything not backed by a source is marked
[check]. The Vahti coach's ServiceNow page teaches the same concepts with quiz questions.

## Where each concept is used

| Concept | Used for | Stage | Source |
| --- | --- | --- | --- |
| Scoped application | The whole app, with its own namespace | 0 | [Application scope](https://www.servicenow.com/docs/r/application-development/c_ApplicationScope.html) |
| ServiceNow SDK and Fluent | Tables, rules and scripts as TypeScript in Git; `now-sdk auth`, `init`, `build`, `install`, `transform` | 0 | [Fluent tutorial](https://www.servicenow.com/docs/r/zUlSbxoxKPAWFDGUdAoSCw/wjLHWwJ7Zl4~Jh_OiIaLnQ) |
| Table extension | Visit and Coverage case extend task | 1 | [Table extension and classes](https://www.servicenow.com/docs/bundle/yokohama-platform-administration/page/administer/table-administration/concept/table-extension-and-classes.html) |
| Script includes | SubstituteRanker, Policy | 1, 3 | [Script includes](https://www.servicenow.com/docs/r/api-reference/scripts/c_ScriptIncludes.html) |
| Flows | Absence → coverage cases | 1 | [Workflow Studio](https://www.servicenow.com/docs/r/build-workflows/workflow-studio/flow-designer-arch-overview.html) |
| GlideRecord | Server-side reads and writes | 1 | [GlideRecord API](https://www.servicenow.com/docs/r/api-reference/server-api-reference/c_GlideRecordAPI.html) |
| ATF | Tests for rules, policy and ACLs | 1-4 | [Automated Test Framework](https://www.servicenow.com/docs/r/zurich/application-development/automated-test-framework-atf/automated-test-framework.html) |
| Scripted REST APIs | The gateway | 2 | [Scripted REST APIs](https://www.servicenow.com/docs/r/api-reference/rest-api-explorer/c_CustomWebServices.html) |
| OAuth client credentials | One identity per agent | 2 | [Client credentials grant](https://www.servicenow.com/docs/r/platform-security/authentication/client-credential-grant.html) |
| ACLs | Agents only reach the gateway; insert-only ledger | 3 | [Access control lists](https://www.servicenow.com/docs/r/platform-security/access-control/exploring-access-control-list.html) |
| Business rules | The switch-on gate | 4 | [Business rules](https://www.servicenow.com/docs/r/api-reference/business-rules-classic/c_BusinessRules.html) |
| Workspaces and UI Builder | Approver workspace | 5 | [UI Builder and workspaces](https://www.servicenow.com/docs/r/zUlSbxoxKPAWFDGUdAoSCw/PkULfqbtMIrdOlmQUzBdoQ) |
| AI Control Tower, Action Fabric | What stages 3, 11 and 13 model and later adopt | 13 | [AI Control Tower](https://www.servicenow.com/docs/r/intelligent-experiences/ai-control-tower/exploring-ai-control-tower.html), [Action Fabric explained](https://www.servicenow.com/community/now-assist-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) |

## ServiceNow SDK

Sources: [SDK docs](https://servicenow.github.io/sdk/), [getting started](https://servicenow.github.io/sdk/getting-started),
[CLI reference](https://servicenow.github.io/sdk/cli). Checked against `--help` of 4.14.0.

- Version 4.14.0, pinned. Needs Node.js 20+ and npm. Run with `npx @servicenow/sdk@4.14.0`, no
  global install; after `init` the SDK is a dev dependency of `servicenow/`.
- `auth --add <instance-url> --type basic|oauth --alias <alias>` stores a credential; `--list`,
  `--use <alias>` (default), `--delete <alias>`. Basic prompts for username and password; oauth
  uses a browser code grant. Credentials are encrypted (AES-256-GCM) in
  `~/.now-sdk/credentials.enc`; only the key is in the OS credential manager. Override the folder
  with `SN_SDK_CREDENTIALS_DIR`. Nothing goes in the repo.
- `init --app-name --package-name --scope-name`: a new app needs no auth (only `--from` does).
  The scope must start with the instance's company code (`x_<code>_...`, system property
  `sn_appauthor.all_company_keys`) or `install` fails, and is at most 18 characters.
- `build` compiles the app; `install --auth <alias>` installs it. `install` doesn't rebuild, so
  always build first.
- `query <table> -q <encoded query> -f <fields>` reads records over the Table API (SDK 4.8+).

## Limits of the free instance

- No Now Assist or AI Agent Studio: they can't be activated on PDIs
  ([community answer, June 2026](https://www.servicenow.com/community/creatorcon-lab-support/individual-developer-access-to-now-assist-and-ai-agent-studio/m-p/3554966)).
- No MCP Server Console or ready-made MCP servers: they need Now Assist licences.
- Hibernates when idle. A PDI older than 90 days with no explicit login in 10 days is reclaimed
  and wiped ([announcement](https://www.servicenow.com/community/developer-blog/keeping-pdis-available-for-active-builders-upcoming-pdi/ba-p/3572058)).
  Outages happen ([July 2026](https://www.servicenow.com/community/developer-blog/incident-developer-site-restored-and-pdi-availability-issues/bc-p/3592521)).
  So: everything in Git, log in weekly, record the demo.
- The Build Agent trial is available on PDIs and its skills work in Claude Code. If it's used,
  say so in the README's AI section.

## Gotchas to remember

- `GlideRecord` ignores ACLs; `GlideRecordSecure` applies them. The gateway uses plain
  GlideRecord on purpose, after its own checks; anything acting for a person uses Secure.
- An invalid encoded query drops its invalid part and matches more records: check counts before
  updating many.
- The Table API's `sysparm_limit` is applied before ACLs, so a page can come back short.
- ATF rolls test data back after each run, but doesn't test UI Builder pages yet.
- Update sets are the classic way to move changes; this project moves them with the SDK and Git.
