# Setup, dependency preflight, and verification

Use this reference for **Full setup**, **Audit**, or whenever the user asks to check readiness or install dependencies. Routine resume and maintenance tasks should skip this file unless a required dependency fails.

## 1. Choose the operation

- **Full setup.** Run Stage 1 core dependency preflight and resolve confirmed gaps, then present the Stage 2 optional plugins table. Establish scope, initialize shared memory and host rules (`core-memory.md`), provision and verify AOCI if selected and authorized (`aoci-integration.md`), then verify. If prior work exists, include `migration.md`.
- **Migrate.** Follow `migration.md` and `core-memory.md`. Reuse working integrations; only provision AOCI during full setup or when requested. Keep the existing project in place.
- **Resume or maintain.** Follow `core-memory.md` only. Never rerun provisioning just because the host changed.
- **Audit.** Report both dependency stages and inspect scope in read-only mode. Skip all installs, writes, dispatches and setup commands; return findings and proposed changes.

## 2. Dependency preflight checklist (read-only first)

Run this strictly **read-only** check before installing anything or editing project files. Inspect the intended checkout and redact tokens, credentials and private remote details from the report.

Assign one status per dependency (add a brief qualifier when sub-parts differ, such as CLI ready and project MCP unverified):

- **Installed & ready**: present and verified ready for the requested use.
- **Installed, needs setup**: present, but missing a required binding, login, remote, index or trust step.
- **Missing**: confirmed absent and needed for the intended use.
- **Unverified from this host**: current host access cannot prove readiness or absence.
- **Optional (not installed)**: confirmed absent and unnecessary for the intended use.

### Stage 1 — Core dependencies (check and install first)

| # | Dependency | Level | What it does | Read-only check |
| --- | --- | --- | --- | --- |
| 1 | Bundled skills (`codex-project-memory` + `agy-project-memory`) | Core required | Gives both hosts entry points for shared memory and handover. | Check target repo `.agents/skills/` and user-level `~/.agents/skills/` (plus `~/.codex/skills/` for Codex if needed). Report discovery only where observable. |
| 2 | [Git](https://git-scm.com/downloads) | Recommended (required for revision checks and parallel worktrees) | Tracks branch, HEAD and diffs and isolates parallel worktrees. | Run `git --version` and `git rev-parse --is-inside-work-tree`. Never run `git init` automatically. |
| 3 | [GitHub](https://github.com) or another Git remote | Required for cross-machine sync (optional locally) | Syncs shareable `AI-Memory/`, `AGENTS.md`, `GEMINI.md` and tracked AOCI files across machines. | Run `git remote -v` to check configuration. Redact private details and leave credentials and the remote untouched. |
| 4 | [Authenticated Codex CLI](https://developers.openai.com/codex/) | Required for Codex and forward delegation | Runs Codex locally and supports forward delegation from Antigravity. | Run `codex --version` or check the configured binary path. Check login separately via a supported read-only status check if available. Never expose tokens or infer login from version. |

First report **# | Dependency | Level | Status | What it does**. Expand the link and give two or three brief setup sentences only for **Missing**, **Installed, needs setup** or **Unverified from this host**. For unverified items, explain what to check in the other host before suggesting an install.

1. **Bundled skills.** Follow the README to copy both complete skill folders into the target repo's `.agents/skills/` or user-level `~/.agents/skills/`. If Codex does not discover the user-level copy, use `~/.codex/skills/` for `codex-project-memory`. Reopen the project in both hosts.
2. **Git.** Install Git for your OS and verify with `git --version`. Open an existing checkout or get authorization before initializing one.
3. **Git remote.** Create or choose a remote and link it with `git remote add origin <url>` if `origin` is unused. Use SSH or a credential helper. Never embed personal access tokens (PATs) or passwords in Git remote URLs. Commit or push only with explicit user approval.
4. **Codex CLI.** Install from OpenAI's official docs and complete interactive login. Trust the project folder when prompted so Codex can load its project config.

In Full setup, ask which core gaps to address in one prompt (for example, `Install 2 and 4` or `Skip and initialize Markdown memory only`). Follow the confirmation rules below and verify readiness before moving on to Stage 2.

### Stage 2 — Optional plugins and semantic code indexing

Once the Stage 1 dependencies needed for the chosen workflow are ready, proactively present a compact post-setup table using the entries below. Present it during Audit and readiness checks as well, even if Stage 1 has gaps. Add a **Status** column and use the five statuses above so the user can see what's installed, available to add, or still unverified. Include each item's purpose, prerequisites and official project link.

| ID | Plugin | What it does | Prerequisites |
| --- | --- | --- | --- |
| **Group A** | **Forward delegation (Antigravity / Gemini → Codex)** | Pick one to avoid MCP conflicts. | |
| A1 | [Codex-Castor](https://github.com/JAY201368/codex-castor) (primary recommendation) | Integrates with `codex-orchestrator` for model × effort routing, the Monitor UI, parallel Git worktrees and the review loop. | Antigravity, Python 3 and an authenticated Codex CLI. Git for parallel worktrees. |
| A2 | [antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp) (lightweight alternative) | Bridges Antigravity to local Codex via MCP in the same repository (`AGENTS.md` + `AI-Memory/`). | Antigravity with MCP and an authenticated local Codex CLI. |
| **Group B** | **Reverse delegation (Codex → Antigravity)** | Pick one to avoid MCP conflicts. | Local `agy` CLI installed and authenticated. |
| B1 | [cc-gemini-plugin](https://github.com/thepushkarp/cc-gemini-plugin) (primary recommendation) | Lets Codex invoke local `agy` in the same repository (`GEMINI.md` + `AI-Memory/`). | Codex and the authenticated local `agy` CLI. |
| B2 | [codex-antigravity-bridge](https://github.com/Common-ka/codex-antigravity-bridge) (alternative) | Dedicated Codex-to-`agy` CLI MCP bridge with Windows ConPTY support. | Codex with MCP and the authenticated local `agy` CLI. |
| **Group C** | **Semantic code indexing (dual-layer memory)** | Add a code index alongside shared Markdown memory. | |
| C1 | [AOCI-CODE](https://github.com/aoci-spec/aoci-code) (recommended optional) | Incremental semantic code index CLI and per-host project MCP. See [AOCI integration](aoci-integration.md). | Verified CLI release for the host OS and architecture, plus per-host MCP configuration for live queries. |
| C2 | [aocicode-skill](https://github.com/cxw668/aocicode-skill) (purely optional) | Third-party AOCI query helper. AOCI-CODE already provides `aoci_rules` and live MCP guidance. | Verify compatibility with the installed AOCI-CODE version. |

- **Check delegation from the host that initiates it.** In Antigravity, inspect the configured forward bridge and its live MCP tools. For A1, also check the `codex-orchestrator` skill and `python --version`. In Codex, inspect the reverse bridge and check local `agy` installation and authentication separately using supported read-only checks. Mark Group B **Unverified from this host** from Antigravity alone and Group A **Unverified from this host** from Codex alone. Do not dispatch a trial during preflight.
- **Check indexing read-only.** For C1, check `aoci --version`, `.codex/config.toml`, `.agents/plugins/aoci/{plugin.json,mcp_config.json}`, live MCP (`aoci_rules` then `aoci_overview(check_only=true)` when safe in read-only mode) and the existing index separately. Skip write-capable checks and mark those items unverified. For C2, inspect skill directories. If confirmed absent and unnecessary, report **Optional (not installed)**.
- **Check compatibility and permissions.** Verify third-party community bridges against the host and CLI versions and inspect their requested permissions before installation. Install at most one plugin per direction across the existing and proposed configuration. If the user selects a conflicting option, confirm how to resolve the conflict before changing either bridge.
- **Ask once by ID.** Invite the user to choose in a single confirmation prompt, for example `Install A1, B1 and C1` or `Skip optional plugins`. During Audit or a read-only readiness check, offer the same choices for a separate setup run and keep the current operation read-only.

### Prompt-confirmed installation in either stage

- **Never install anything implicitly.** Only execute installations for items the user explicitly confirms in their reply.
- **Preview before running.** Before executing any system-level installer, package manager command, global config edit or file download, preview the exact commands, target paths and whether elevated privileges or a host restart will be needed.
- **Use official verified sources only.** Follow published checksum/signature checks where provided. Never execute unverified downloads.
- **Pause cleanly at human-only steps.** Finish the automatable steps, then state the exact action needed for interactive login, GitHub repo creation or authentication, project trust in Codex, or an Antigravity restart after MCP registration. Resume once the user confirms.
- **Non-blocking fallback.** During Full setup, if the user skips optional or missing dependencies, proceed immediately with plain Markdown `AI-Memory/` plus `AGENTS.md` and `GEMINI.md`. Record pending items in `AI-Memory/07_HANDOFF.md`.

## 3. Establish scope and safety boundaries

Read applicable instructions, project documentation, existing memory and Git status. Identify the actual project root, branch, worktree, uncommitted work and writable boundaries. Distinguish the target from the skill package, AOCI source checkout and nested repositories. Ask only when the target remains ambiguous.

During setup or migration, limit changes to **user-confirmed dependency installation**, AOCI integration, indexing, memory, project instructions and non-destructive checks. Preserve local edits and existing conventions. Keep recoverable copies or patches of modified configuration, keeping sensitive backups outside version control.

Leave application code, data, weights and results untouched. Avoid training, deployment, expensive jobs, commits, pushes and changes to permission policies. Do not run `git init` without user authorization; for non-Git projects check compatibility first.

Review exclusions before scanning. Keep credentials, personal information and sensitive raw data out of indexes and notes. Exclude virtual environments, caches, vendored dependencies, build outputs, large datasets and weights as appropriate. Cite relative paths, versions, checksums or sanitized summaries. Do not upload project content to additional external services.

### Check Castor

In AGY, inspect the configured `codex-orchestrator` skill and live `codex-castor` MCP tools through a direct tool or configured on-demand interface. Record whether routing, dispatch and review are available; a connected monitor alone does not verify dispatch. Use an authorized read-only trial if requested. In Codex alone, report AGY access as unverified unless there is actual host evidence. Never install Castor or grant permissions implicitly. If absent and not selected for installation, continue file-based setup and report what is missing for automated coordination.

## 4. Verify and report

1. List the confirmed root and created, merged or reused files. Identify any changes outside the project (such as user-level tool installs) and recovery steps.
2. Report CLI, optional skill, MCP and index separately. Distinguish installed, connected, scanned, built, aligned, pending and not applicable, with evidence.
3. Report actual instruction and memory access separately for Codex and Gemini. When available and authorized, ask a fresh session in each host to identify the goal, last verified result, top task and next action from project files alone and verify the cited paths. Mark untested hosts explicitly and provide a read-only test prompt.
4. Check migration direction (if applicable), English working memory, source preservation, links, duplicate rule blocks, sensitive content and unexpected changes. Use the real setup event to reconcile progress, tasks and handoff; never invent experiments or completed development.
5. Record any remaining restart, login, authorization or pending dependency in `AI-Memory/07_HANDOFF.md` with precise resume instructions.
