# What it does

17 capabilities for cataloging, searching, and using agent skills locally across six agent hosts, with MCP-based selection, safety gates, remote sources, and automatic learning.

- **Automatic skill detection:** the user states the task or feature, not a skill name. The host reads it; native descriptions, the MCP trigger policy, and `ajia_search` / `ajia_use` select the skill. `ajia route --gate` adds an optional 0-2 model gate; a hook can make the choice deterministic.
- **Unified personal settings:** one `~/.ajia` home and one profile control sources, hosts, routing thresholds, and safety policy across all six hosts. Core skills are the shared baseline; switching profiles does not reinstall them.
- **Catalog:** indexes `SKILL.md` files from local and git sources.
- **Search:** ranks by name, description, path, and use count, then reranks the top candidates with a full-body BM25 pass and RRF. Duplicate names keep the core copy.
- **Use:** copies the exact bytes to a read-only store and returns the full `SKILL.md` to the agent. Use it in place; copying it into a host skill directory is installation.
- **MCP (default):** the `ajiaskill` server exposes `ajia_search` and `ajia_use` as tools. The agent calls them when no native or core skill fits.
- **Router (optional):** `ajia route` maps a message to one skill with rules and metadata. `ajia-router` is the fallback skill. Host hooks are reference-only.
- **Remote search:** queries `skills.sh`.
- **Remote source path:** `ajia remote add` turns a skills.sh result into a pinned git source, syncs it, and finds the skill in the catalog.
- **Remote install:** wraps `npx skills add` when you explicitly want the upstream installer.
- **Scan:** NVIDIA SkillEvaluator and SkillSpector plus a built-in tripwire.
- **Promote:** manual, gated, backed up, and recorded in a lock file.
- **Sandbox:** prints a no-network, read-only Docker command for source scripts.
- **Foundry:** writes cross-agent candidates under `~/.ajia/foundry`, and indexes Hermes `/learn` skills as candidates.
- **Profiles:** one personal profile controls sources, hosts, routing thresholds, and safety policy across every host.
- **Generated metadata:** Hermes `created_by` and curator state, plus foundry candidates, appear in the catalog.
- **Automatic learning:** `ajia review` and the host integrations review a finished turn and queue an evidence-backed lesson. `ajia learn` is the only author: it scores the lesson against a rubric, deduplicates against the catalog, writes a learn-owned foundry candidate, scans it, and either stages approval or installs it. Durable memory is injected on later turns.
