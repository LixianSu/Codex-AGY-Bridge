# Setup, dependency preflight, and verification

Use this reference for **Full setup**, **Audit**, or whenever the user asks to check readiness or install dependencies. Routine resume and maintenance tasks should skip this file unless a required dependency fails.

## 1. Choose the operation

- **Full setup.** Run the read-only dependency preflight first, offer prompt-confirmed installation for missing items, establish scope, initialize shared memory and host rules (`core-memory.md`), provision and verify AOCI if selected and authorized (`aoci-integration.md`), then verify. If prior work exists, include `migration.md`.
- **Migrate.** Follow `migration.md` and `core-memory.md`. Reuse working integrations; only provision AOCI during full setup or when requested. Keep the existing project in place.
- **Resume or maintain.** Follow `core-memory.md` only. Never rerun provisioning just because the host changed.
- **Audit.** Run the read-only dependency preflight and scope inspection. Skip all installs, writes, dispatches and setup commands; return findings and proposed changes.

## 2. Dependency preflight checklist (read-only first)

Run this strictly **read-only** check before installing anything or editing project files. Inspect the intended checkout and redact tokens, credentials and private remote details from the report.

Assign one status per dependency (add a brief qualifier when sub-parts differ, such as CLI ready and project MCP unverified):

- **Installed & ready**: present and verified ready for the requested use.
- **Installed, needs setup**: present, but missing a required binding, login, remote, index or trust step.
- **Missing**: confirmed absent and needed for the intended use.
- **Unverified from this host**: current host access cannot prove readiness or absence.
- **Optional (not installed)**: confirmed absent and unnecessary for the intended use.

| # | Dependency | Level | What it does | Read-only check |
| --- | --- | --- | --- | --- |
| 1 | Bundled skills (`codex-project-memory` + `agy-project-memory`) | Core required | Gives both hosts entry points for shared memory and handover. | Check target repo `.agents/skills/` and user-level `~/.agents/skills/` (plus `~/.codex/skills/` for Codex if needed). Report discovery only where observable. |
| 2 | Git | Recommended (required for revision checks & parallel worktrees) | Tracks branch, HEAD and diff and isolates parallel worktrees. | Run `git --version` and `git rev-parse --is-inside-work-tree`. Never run `git init` automatically. |
| 3 | GitHub or another Git remote | Required for cross-machine sync (optional locally) | Syncs shareable `AI-Memory/`, `AGENTS.md`, `GEMINI.md` and tracked AOCI files across machines. | Run `git remote -v`. Confirms configuration only; never touch credentials or push. |
| 4 | Authenticated Codex CLI | Required for Codex & Castor execution | Runs Codex locally and backs Castor workers. | Run `codex --version` or check the configured binary path. Check login separately via a supported read-only status check if available; never expose tokens or infer login from version. |
| 5 | Codex Castor + `codex-orchestrator` + Python 3 | Required for AGY → Codex auto-delegation (optional for manual handoff) | Routes Gemini dispatches to Codex for background execution, worktrees and review. | In AGY, inspect `codex-orchestrator` skill, live `codex-castor` MCP tools and `python --version`. From Codex alone, mark AGY-side Castor **Unverified from this host**. Do not dispatch a trial during preflight. |
| 6 | AOCI-CODE CLI + per-host project MCP | Optional, recommended for semantic code indexing | Incrementally indexes code architecture and dependencies so Markdown stays focused on memory. | Check resolved `aoci --version`, `.codex/config.toml`, `.agents/plugins/aoci/{plugin.json,mcp_config.json}`, live MCP (`aoci_rules` then `aoci_overview(check_only=true)` when safe in read-only mode) and existing index separately. Skip write-capable checks and mark them unverified. |
| 7 | `aocicode-skill` | Purely optional | Third-party query helper; AOCI-CODE already provides `aoci_rules` and live MCP guidance. | Inspect skills directories. If absent, mark **Optional (not installed)** and continue. |

### Present the checklist and install guides

1. First output a compact table: **# | Dependency | Level | Status | What it does**.
2. Expand the official link and 2–3 brief setup sentences **only** for items marked **Missing**, **Installed, needs setup** or **Unverified from this host** (for unverified items, state what to check in the other host before suggesting an install):
   - **1. Bundled skills.** Follow this repository's README and copy both complete skill folders into `.agents/skills/` in the target repo or user-level `~/.agents/skills/` (if Codex does not discover `~/.agents/skills/`, copy `codex-project-memory` into `~/.codex/skills/`). Reopen the project in both hosts.
   - **2. Git.** Install Git for your OS and verify with `git --version`. Open an existing checkout or authorize initializing one before relying on revision or worktree checks. [Git downloads](https://git-scm.com/downloads)
   - **3. Git remote.** Create or choose a repository on GitHub or another Git host and link it with `git remote add origin <url>` if `origin` is unused. Use SSH or a credential helper—never embed Personal Access Tokens or passwords in remote URLs. Commit or push only with explicit user approval. [GitHub](https://github.com)
   - **4. Codex CLI.** Install Codex CLI from OpenAI's official docs, complete interactive login and trust the project folder when prompted so Codex loads project config. [Codex](https://developers.openai.com/codex/)
   - **5. Codex Castor.** Ensure Python 3 and an authenticated Codex CLI are ready. Follow the Castor README to install and register `codex-castor` and `codex-orchestrator`, then restart Antigravity and verify the live MCP server there. [Codex Castor](https://github.com/JAY201368/codex-castor)
   - **6. AOCI-CODE.** Download a verified release for your OS/architecture into a stable user tools folder (verifying checksums), then follow `aoci-integration.md` to configure exclusions, run `init` and `scan`, and bind per-host project MCP. [AOCI-CODE](https://github.com/aoci-spec/aoci-code)
   - **7. `aocicode-skill` (optional).** Only add if desired; check compatibility with your installed `aoci` version before copying into `.agents/skills/`. [aocicode-skill](https://github.com/cxw668/aocicode-skill)

### Prompt-confirmed direct installation

At the end of the checklist, invite the user to select what to install or proceed with using a single short reply (for example: `"Install 2, 6"`, `"Install all missing"`, or `"Skip missing and initialize Markdown memory only"`):

- **Never install anything implicitly.** Only execute installations for items the user explicitly confirms in their reply.
- **Preview before running.** Before executing any system-level installer, package manager command, global config edit or file download, preview the exact commands, target paths and whether elevated privileges or a host restart will be needed.
- **Use official verified sources only.** Follow published checksum/signature checks where provided; never execute unverified downloads.
- **Pause cleanly at human-only steps.** Interactive logins (`codex login`, GitHub repo creation/auth), trusting a project folder in Codex, or restarting Antigravity after MCP registration cannot be automated silently. Finish the automatable steps, pause with the exact action needed from the user, and resume once they confirm.
- **Non-blocking fallback.** If the user skips optional or missing dependencies, proceed immediately with plain Markdown `AI-Memory/` plus `AGENTS.md` and `GEMINI.md`, and record pending items in `AI-Memory/07_HANDOFF.md`.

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
