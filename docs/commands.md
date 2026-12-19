# Commands

48 CLI commands for setup, sources, catalog search and use, routing, remote sources, safety and promotion, profiles, foundry, automatic learning, and memory.

| Group | Entries |
| --- | --- |
| [Setup and status](#setup-and-status) | 7 |
| [Sources and catalog](#sources-and-catalog) | 6 |
| [Search and routing](#search-and-routing) | 7 |
| [Remote sources](#remote-sources) | 3 |
| [Safety and promotion](#safety-and-promotion) | 6 |
| [Profiles and foundry](#profiles-and-foundry) | 3 |
| [Learning](#learning) | 15 |
| [Memory](#memory) | 1 |

## Setup and status

| Command | Purpose |
| --- | --- |
| `ajia init` | Create `~/.ajia` and the default `sources.yaml`. |
| `ajia mcp` | Run the stdio MCP server. |
| `ajia setup <host>` | Print the MCP registration command with the host id. |
| `ajia policy` | Print the 2-line trigger policy. |
| `ajia status` | Show sources, skills, and trials. |
| `ajia doctor` | Check the local setup. |
| `ajia update [--check] [--json]` | Check the npm registry, apply an upgrade, and re-index. |

## Sources and catalog

| Command | Purpose |
| --- | --- |
| `ajia source list` | Show sources and their on/off state. |
| `ajia source add <id> <path-or-url>` | Add a local or git source. |
| `ajia source enable/disable <id>` | Toggle a source. |
| `ajia source sync [id...]` | Fetch sources and rebuild the catalog. |
| `ajia catalog build` | Rebuild the catalog from enabled sources. |
| `ajia catalog stats` | Show skill counts and catalog digest. |

## Search and routing

| Command | Purpose |
| --- | --- |
| `ajia search "<query>" --json` | Search the local catalog. |
| `ajia search "<query>" --all` | Return the full de-duplicated menu, ranked by trust. |
| `ajia use <id> --json` | Use a skill without installing it. |
| `ajia route "<task>" --json` | Route a message to one skill, with native-first decisions. |
| `ajia route "<task>" --gate` | Apply the optional 0-2 LLM gate after retrieval. |
| `ajia route "<task>" --multi 3` | Compose up to three skills from task clauses. |
| `ajia generated [--json]` | List generated and foundry candidates. |

## Remote sources

| Command | Purpose |
| --- | --- |
| `ajia remote search "<query>"` | Search skills.sh. |
| `ajia remote add <source> --skill <skill>` | Add a skills.sh source, sync it, and find the skill. |
| `ajia remote install ...` | Print or run the npx skills installer. |

## Safety and promotion

| Command | Purpose |
| --- | --- |
| `ajia scan <id> --json` | Run SkillEvaluator security, PII, and lint, plus SkillSpector and the tripwire. |
| `ajia promote <id> --dry-run` | Show the promotion plan. |
| `ajia promote <id> --yes` | Apply the promotion. |
| `ajia uninstall <id>` | Remove an owned promoted copy. |
| `ajia rollback <id>` | Restore a promoted skill from its backup. |
| `ajia sandbox <id> --run '<cmd>'` | Print or run a Docker sandbox command. |

## Profiles and foundry

| Command | Purpose |
| --- | --- |
| `ajia profile list/show/use` | Inspect or switch local profiles. |
| `ajia foundry init/sync/list` | Manage the cross-agent foundry. |
| `ajia native [--host]` | List native and ajia-owned skills per host. |

## Learning

| Command | Purpose |
| --- | --- |
| `ajia learn '<source>'` | Print the Hermes `/learn` path and the foundry path. |
| `ajia learn --new "<idea>"` | Start a guided user-authored skill draft; prints the brief when non-interactive. |
| `ajia learn --new ... --name <slug> --description <text> --body <file>` | Write a user-owned foundry candidate, scan it, and print the promote plan. |
| `ajia learn --edit <slug> --body <file>` | Show a diff for a user-owned skill; add `--yes` to back up, apply, and re-scan. |
| `ajia learn --queue` | List proposed review lessons. |
| `ajia learn --from-lesson <id> --plan <json>` | Author one lesson into a skill; `--approve` overrides the patch cap. |
| `ajia learn --audit` | Report learned skill quality, use, and patch churn. |
| `ajia review --transcript <file> [--plan <json>]` | Review a transcript and queue a lesson; never writes or installs a skill. |
| `ajia learning status/pause/resume` | Inspect or pause automatic learning. |
| `ajia learning quarantine list/show/release` | Inspect or release quarantined learned skills. |
| `ajia learning budget` | Show review, lesson, and authoring budgets. |
| `ajia learning suggest` | Suggest repeated tasks from local routing/search logs. |
| `ajia learning ledger/rollback/adopt/pin` | Inspect, restore, or protect learned skills. |
| `ajia learning approve/reject <slug>` | Install or reject a pending learned skill. |
| `ajia learning archive/restore/prune` | Curate learned skills without deleting them. |

## Memory

| Command | Purpose |
| --- | --- |
| `ajia memory show/add/context` | Read, append, or inject durable user or project memory. |
