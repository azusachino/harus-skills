# Changelog

All notable changes to this project are documented here. The version tracks the plugin/marketplace version in `.claude-plugin/marketplace.json`; individual skills carry their own `metadata.version`.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.4.0] - 2026-12-22

### Changed

- **revise** (1.3.0): lessons go to files in the owning repository only: its named lesson home, its existing convention, or `docs/lessons/`. The Asobi graph steps are gone, because Asobi was retired on 2026-12-03.
- **toolbelt** (2.4.2): names `harus-nix`, not the former `harus-config`, as the place to add a tool used repeatedly.

## [4.3.1] - 2026-12-09

### Changed

- **toolbelt** (2.4.1): recipes call `ast-grep`, not `sg`. ast-grep 0.51 deprecates the `sg` alias and prints a warning on every call, and on Linux `sg` is also the setgroups command.

## [4.3.0] - 2026-12-09

### Changed

- **toolbelt** (2.4.0): edits go through the agent's edit tool, not `sd` or `sed -i`. Both exit `0` when a pattern matches nothing, and in the harus-workstation a revert check built on `sd` passed against unchanged code. An edit tool fails when its text is missing; a scripted edit now shows its diff before anything trusts it. `sed` stays for stream edits in a pipeline.

## [4.2.1] - 2026-09-30

### Fixed

- **playwright-verify** (1.0.1): the probe captured client-rendered apps before they painted. On the harus-workstation KB (Rspress dev server) it returned an empty ARIA snapshot and a blank screenshot, because the page renders after the load event. It now waits with a web-first assertion until the body shows visible text (`innerText`, so inline scripts do not count), as Playwright's docs advise instead of `networkidle`. The template tests missed it because their app served plain HTML.

## [4.2.0] - 2026-09-30

### Added

- **playwright-verify** (1.0.0): verifies a web app in headless Chromium with Playwright, keeping everything in source rather than one-off commands. A project copies its config, smoke and probe specs, and `e2e.mk`, gaining `make e2e`, `make e2e-probe ROUTE=/path` and `make e2e-install`; the config starts the app itself, or defers to a project script that exports `E2E_BASE_URL`, and refuses a port already in use. It follows Playwright's best practices: the documented locator priority, web-first assertions with no sleeps or `networkidle` waits, isolated tests with `page.route` for third-party services, ARIA snapshots (the probe prints one to write locators from), and the recommended CI settings (`forbidOnly`, retries with `failOnFlakyTests`, one worker); it departs from them on Chromium-only runs, the `list` reporter and `retain-on-failure` traces, and says why. Checked through those targets on harus-macmini over SSH with no console session: a passing run with the probe excluded, a console error failing with its screenshot, error context and trace, the probe printing a route's ARIA snapshot and errors with a screenshot, an external server, a busy port, and `CI=1` rejecting a committed `test.only`.

## [4.1.0] - 2026-09-30

### Changed

- **revise** (1.2.0): writes a lesson to the lesson home the owning repository's instructions name, such as harus-workstation's `docs/runbooks/pitfalls/`, and uses the Asobi graph only when none is named. harus-workstation keeps its graph for live work.

## [4.0.0] - 2026-09-29

### Removed

- **asobi**: Removed the skill now that the `asobi` repository owns and distributes it. Install it with `npx skills add https://github.com/azusachino/asobi --skill asobi --agent universal`.

Tracks asobi 0.8.0, which removes session entities and `asobi skills` and adds a shared graph server.

### Changed

- **asobi** (3.0.0, breaking): requires Asobi 0.8+. There is no session protocol: work starts from `asobi tasks list` plus the project and preferences, and ends with `tasks sync` notes and `branch`/`commit` truths on the tasks actually worked; work without a task gets a standalone `[project]:task:[name]`. Graph scope covers remote mode (`remote`/`graph`, `ASOBI_REMOTE`/`ASOBI_GRAPH`), confirming the graph with `asobi stats`, the nested-repository inheritance trap, and what the offline-fallback warning means. Dispatch covers a lead assigning named workers on a shared board across machines. The lifecycle section covers automatic abandonment (`abandon_days`) and server-side backup. The `asobi skills` section is removed: skills are installed with the `skills` CLI.
- **revise** (1.1.2): refers to task notes instead of session closeout.

## [3.5.3] - 2026-09-13

### Fixed

- **asobi** (2.7.2): session closeout now anchors `branch`/`commit` truths to the owner repository the work actually happened in, rather than the process's working directory -- one graph can serve several repositories, so the two are not always the same. The skill-install section is corrected to describe asobi 0.7.3's `shared_markdown` mechanism; it previously said Asobi never creates a shared references directory, written hours before 0.7.3 shipped exactly that.

## [3.5.2] - 2026-09-09

### Fixed

- **toolbelt** (2.3.3): 3.5.1 added the rule that `command -v <tool>` is the check, against a drifting tool inventory. Auditing `harus-nix/scripts/tools` with exactly that rule then produced three false positives, so the rule now carries its own limit: `command -v` sees binaries on `PATH` and nothing else. A fish function (`cprune`, `gbs`, `zf`) is real in an interactive shell and invisible to it, as is anything run through `uvx`, `bunx` or `comma` — and a package's binary can differ from its name, since `tailspin` installs `tspin`.

  The audit's one true finding is fixed upstream: `hx` was advertised on the strength of a `packages.nix` comment pointing at a `users/haru/helix.nix` that exists in neither repository, so Helix was never provisioned.

## [3.5.1] - 2026-09-09

Tracks asobi 0.7.1 and re-grounds the toolbelt in what is actually installed.

### Changed

- **asobi** (2.7.1): Retention is automatic — finished sessions and terminal tasks older than `retention_days` (7 by default) are deleted once per process before the first write — so the skill states that as current behaviour and tells agents to treat it as already done. `purge` is documented with the two flags it has. Backup is `cp` of the database file, and moving one entity between graphs is `new`/`truth`/`obs` against the target.

  The section is shorter than what it replaced. The previous text described a `purge --type`/`--status` invocation and an `export --scope` handoff that no longer exist, and the first pass at correcting it narrated the removals instead of stating the current shape. A skill is loaded into context on every use, so it carries what the tool *is*; `CHANGELOG.md` carries what changed.

  `.asobi-skills.json`: commit it where the workspace pins with `rev`, gitignore it where the workspace always takes the latest, since `asobi.toml` and the tracked `SKILL.md` files already carry everything else it holds.

- **toolbelt** (2.3.2): `delta` is the git pager, wired in by `programs.delta`, so `git diff`/`log`/`show`/`blame` already render side-by-side with `n`/`N` hunk navigation — the table previously sent `git diff` to `difftastic`. `difft` stays as the opt-in structural diff, which compares ASTs rather than highlighting a line diff. Notes `git --no-pager diff` for raw unified text.

  Adds `comma` (`, <cmd>`), which runs any nixpkgs binary on demand and so changes this skill's own fallback rule for a missing tool. Adds `nix-tree`, `nix-locate`, `git-cliff`. Corrects `psql`, which arrives per project through `.mise.toml` rather than globally.

  Adds one rule: `command -v <tool>` is the check. Tool inventories drift — `scripts/tools` is hand-maintained help text, `packages.nix` declares intent a machine may not have switched to, and this skill's own table is a third copy.

## [3.5.0] - 2026-09-08

Everything below shipped together in one pull request; the intermediate 3.4.0 bump never became a release, and the skills' intermediate versions (`asobi` 2.5.0/2.6.0) never shipped either.

### Changed

- **asobi** (2.7.0): Became the single installable skill for the Asobi CLI. The `asobi` repository dropped its own competing `SKILL.md`, so this skill absorbs the interface facts workflow guidance alone cannot supply: the entity-type table and what `compact` and `purge` each accept, hierarchical naming and relation verbs, batched `new`/`link` with `--obs` seeding, and the stdout/stderr stream contract (mutations confirm on stderr and leave stdout empty — branch on the exit code).
- **asobi** (2.7.0): Tracks Asobi 0.7, which moved skills out of the graph onto the filesystem. Skills no longer appear in `graph`/`search`/`show`, so `rg` over the skills directory is how you search one; the section leads with the declarative `sync` path and notes that imperative `install` is the only option under a plain `asobi init`, which writes no `asobi.toml`. Also covers `tasks list` as the cross-project "what is open" read (where an all-`DONE` epic nobody closed surfaces on its own), comparing the recorded `commit` truth against `git log` instead of judging staleness by eye, `rev` pinning, bundled skill resources, and `export` carrying the truth change trail. Corrected four places that still described skills as graph entities.
- **asobi** (2.7.0): Net thinner despite the additions, 265 → 248 lines. Dropped the pitfall-writing recipe, which duplicated the revise skill that owns it, and shell-completion trivia that belongs in the CLI's own reference.

### Fixed

- **revise** (1.1.1) and **toolbelt** (2.3.1): Dropped `user-invokable` and `disable-auto-invoke` from frontmatter. Neither is in the Agent Skills specification, which allows only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools` — and neither did anything: the field agent hosts actually honour is `disable-model-invocation`, and `revise` was model-invocable regardless of its declaration. All three skills now pass the spec's reference validator.
- **revise** (1.1.1): Replaced references to `/asobi start`, `/asobi end` and `/asobi recall` — slash commands that no longer exist — with the Asobi skill's session sections.
- README no longer describes the skill library as a pillar of the graph; skills live on the filesystem as of Asobi 0.7.
- `CLAUDE.md` cited two harus-kb documents that were never written; replaced with the spec-validator requirement, which is checkable.

### Added

- Contributor guidance records the skill/CLI ownership split: the `asobi` repository owns the interface reference, this skill owns the workflow. Four copies of the session protocol had drifted into disagreeing about `compact` as a closeout step and about whether the next action is a truth or an observation.

## [3.3.0] - 2026-09-07

### Changed

- **asobi** (2.4.0): Correct ancestor graph discovery and dispatch semantics; document declarative skill sync, explicit task selection, scoped delegation, and requested maintenance. Continue independent work when persistence is unavailable.
- **revise** (1.1.0): Confirm graph ownership, inspect dedup matches, preserve evidence limits, and correct the claim that dispatch automatically loads pitfalls.
- **toolbelt** (2.3.0): Replace blanket stop-and-ask and Nix-first defaults with evidence-driven troubleshooting and Mise project pinning; respect existing toolchains and verify tool availability.
- Pruned duplicated skill descriptions, obsolete MCP mandates, nonexistent file listings, stale seed claims, and blanket permission rules from contributor guidance. Documented the existing hook and validation limitations.

## [3.2.1] - 2026-07-17

### Changed

- **asobi** (2.3.0): Consolidated current Asobi 0.6.1 guidance around the favored session, task-dispatcher, recall, skill, retention, and recovery workflows; removed duplicated and obsolete instructions.
- **toolbelt** (2.2.0): Added provider-native `gh` and `glab` guidance for repository, PR/MR, release, workflow, and API operations.
- Bumped the universal plugin version to 3.2.1 across all manifests.

## [3.2.0] - 2026-07-12

### Removed

- **init-project** skill dropped entirely (superseded — no longer maintained). Removed from `skills/`, manifests, README, and CLAUDE.md.
- **Stale `docs/`** cleared — the entire pre-asobi legacy tree (`architecture`/`status`/`setup`/`plan`/`todo`/`requirements`/`project-design` + 17 dated `docs/plans/` design archives, all describing the retired `session`/`.agents`/MCP model). The still-true decisions were salvaged into ADRs first.

### Added

- **`docs/adr/`** — Architecture Decision Records capturing the durable, non-obvious choices: pure-markdown skills (0001), single plugin + auto-discovery (0002), Agent Skills Standard with parallel agent manifests (0003).

### Changed

- **asobi** (2.2.0): Updated for the `asobi 0.5.2` CLI API.
  - Added `--json` on mutating commands (skip the follow-up `show`), batched `new`/`link` and `new --obs` seeding, `rm-obs --prefix`.
  - Added `history <name> [key]` (valid-time truth audit trail) and the **Handoff & archival** path: `export --scope`/`import` (portable JSON) and `backup`/`restore` (physical libSQL snapshots).
  - **Preference reversal**: worktrees and sub-agents are now **opt-in** (inline work by default); **emojis are welcome**. Added the `mise x -- <tool>` idiom.
  - **Seed principles curated** — distilled the gist of popular OSS agent skills ([ponytail](https://github.com/DietrichGebert/ponytail), [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills)) into the core context every agent/session loads, named for recall and deduped:
    - `UserPreferences`: canonical **think-first / stop-and-ask (fail-fast)** rule (toolbelt now points to it) and **goal-driven** (verifiable check, loop until green).
    - `CodingStyle`: **KISS + YAGNI as the lazy ladder** (reuse → stdlib/native → installed dep → one line), **understand-before-you-change** + safety carve-out, **surgical changes**, **bug fix = root cause**, **mark cut corners**, plus **atomic commits / SemVer / Keep a Changelog**.
- **toolbelt** (2.1.0): Reconciled with the actual `harus-config` nix tool set — dropped tools not installed (`yq`, `awscli2`, `ffmpeg`, `unar`, `minikube`-as-installed, `colima`), fixed archives to `ouch`. Added `ast-grep` (structural search/rewrite), `typos` (spell-check), `difftastic` (syntax-aware diffs), and the `mise x -- <tool>` discipline. Emojis welcome.

## [3.1.2] - 2026-07-02

### Changed

- **asobi** (2.1.2): Updated for the `asobi 0.3.0` CLI API, verified against the live binary:
  - Default observation cap raised **50 → 200** (overridable via `ASOBI_OBSERVATION_LIMIT` / `observation_limit`).
  - Documented sequential integer **observation IDs**: `show --with-ids`, atomic `update-obs <name> <id> "…" --id`, and `rm-obs <name> <id> --id`.
  - Added `show --expand <relation_type>` (load an epic + its task children in one payload) to `/asobi start` and `tasks list`.
  - Added `stats --per-entity` to the pruning guidance for finding near-cap entities.
  - Corrected `compact` behavior: it syncs **durable-knowledge entities only** (session/task/skill excluded) and is idempotent.
- **toolbelt** (2.0.2): Dropped `zellij` (haru uses `tmux`); added a **Domain & infra tools** table for the specialised tools harus-nix provisions (k8s, cloud, containers, secrets, lint/format, media); added a **stop-and-ask hard-stop rule** — halt and ask on any ambiguous situation instead of improvising a fallback.

## [3.1.1] - 2026-06-29

### Changed

- Removed stale RTK references across the skills and docs.

## [3.1.0] - 2026-06-24

### Added

- **revise** (1.0.0): New `/revise` skill that persists project lessons, findings, and wrong approaches — positive lessons on the project entity, rejected approaches as active `[project]:pitfall:<slug>` warnings, with a `docs/lessons/` fallback when asobi is unavailable.

### Changed

- **asobi** (2.1.0): Documented the pitfall log and surfaced active pitfalls at `/asobi start` and during task dispatch.

## [3.0.0] - 2026-06-18

### Added

- **toolbelt** (2.0.0): Added modern CLI tools (`yq`, `tokei`, `grex`, `zellij`).

### Changed

- **asobi** (2.0.0): Upgraded to the new v0.2 command API:
  - Switched `create-entities` $\rightarrow$ `new`
  - Switched `add-observations` $\rightarrow$ `obs`
  - Switched `create-relations` $\rightarrow$ `link`
  - Switched `add-truth` $\rightarrow$ `truth`
  - Switched `delete-truth` $\rightarrow$ `rm-truth`
  - Switched `delete-entities` $\rightarrow$ `rm`
  - Switched `delete-observations` $\rightarrow$ `rm-obs`
  - Switched `delete-relations` $\rightarrow$ `unlink`
  - Switched `search-nodes` $\rightarrow$ `search`
  - Switched `open-nodes` $\rightarrow$ `show`
  - Switched `read-graph` $\rightarrow$ `graph`
  - Added a Table of Contents and step-by-step observations pruning guide.
- **init-project** (2.0.0): Updated to use the new `asobi` v0.2 commands, implemented dynamic loading of global preference entities (`asobi show`), and added automatic allowed permissions for Nix-first project commands in `settings.json`.
- Root `README.md` and `CLAUDE.md`: Replaced all legacy Gemini references with Antigravity (`agy`) CLI plugin commands.

### Removed

- **session**: Completely dropped the deprecated MCP-primary `session` skill.

## [2.6.0] - 2026-06-11

### Changed

- **rosemary → asobi**: the underlying CLI was published to crates.io and renamed; the binary, command, and crate are all now `asobi`. The skill is renamed to match (`/asobi`, `skills/asobi/`), every CLI invocation switches `rosemary` → `asobi`, the config file becomes `asobi.toml`, and the project-local cache moves to `.asobi/`. No features changed — same session continuity, task dispatcher, knowledge tier, and skill library.
- **asobi** (1.5.0): install instructions now use crates.io (`cargo install asobi`, `cargo binstall asobi`, or `--features documents`) instead of `cargo install --git`.
- Docs (`CLAUDE.md`, `README.md`), the deprecated `session` skill, and `init-project` updated to reference `asobi`.

## [2.3.0] - 2026-06-04

### Added

- **rosemary** (1.2.0): task dispatcher (`/rosemary tasks plan|list|dispatch|sync|close`) backed by epic + task entities with `part_of` relations and an append-only status lifecycle (`READY_TO_DISPATCH → DISPATCHED → REVIEW → AWAITING_VERIFY → DONE`) — a durable replacement for ephemeral TodoWrite/local jsonl that sub-agents and the lead coordinate through.
- **rosemary** (1.2.0): knowledge tier (`/rosemary recall`) with `ingest`/`query` over docs and an ADR-style decision log (`<project>:decision:<slug>` concept entities with `supersedes`/`depends_on` relations).
- **rosemary** (1.2.0): `:`-hierarchical naming convention (`<project>:<epic>:task-N`), a "Real-World Practices" checklist distilled from production use, and an instruction-file index guardrail (index `CLAUDE.md`/`AGENTS.md` via `ingest`, never duplicate into entities).

### Changed

- **init-project** (1.3.0): refreshed around the rosemary + mise + make stack. Tool provisioning is now mise-first (nix opt-in for repos with an existing flake); memory seeds and reads the rosemary graph with `.agents/` files as fallback.
- **rosemary** (1.2.0): trimmed for clarity — merged Entity Reference subsections, condensed practices, replaced the status ASCII diagram with a one-liner.
- Root `README.md`: documents all three skills, rosemary prerequisites, and the now-optional MCP section.

### Removed

- **init-project** (1.3.0): Gemini and Codex bootstrap (`GEMINI.md`, `.gemini/`, `CODEX.md`, `.codex-plugin/`), project-specific MCP `.mcp.json` scaffolding, and the macOS notification hook. Deleted the orphaned `configs/gemini-infra.md` and `configs/codex-infra.md`.

### Deprecated

- **session** (1.6.1): superseded by **rosemary**. Retained only for environments still on `@modelcontextprotocol/server-memory`; new projects should use `/rosemary`.

## [2.2.0] - earlier

### Added

- **rosemary** (1.0.0): CLI-native session management as a drop-in alternative to the MCP-based `session` skill; prioritizes shared XDG state with project-local opt-in.

## [2.0.2] - earlier

### Changed

- Removed bundled `.mcp.json` and auto-loaded `mcpServers` to fix a plugin conflict; overhauled the `session` skill and expanded `init-project` infrastructure.

[3.0.0]: https://github.com/azusachino/harus-skills/releases/tag/v3.0.0
[2.3.0]: https://github.com/azusachino/harus-skills/releases/tag/v2.3.0
[2.2.0]: https://github.com/azusachino/harus-skills/releases/tag/v2.2.0
[2.0.2]: https://github.com/azusachino/harus-skills/releases/tag/v2.0.2
