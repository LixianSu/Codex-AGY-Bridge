---
name: codex-project-memory
description: Use in Codex to maintain English project memory for Codex Castor, run setup dependency preflight checks, migrate a Codex project to Antigravity, or take over an existing Gemini project.
---

# Codex project memory

Load only the references needed for the current operation:

- Always read [references/core-memory.md](references/core-memory.md) for `AI-Memory/` layout, compact `AGENTS.md`/`GEMINI.md` rules, daily maintenance and worker reporting.
- Read [references/setup-preflight.md](references/setup-preflight.md) for full setup, read-only audit or dependency readiness checks (includes the read-only checklist and prompt-confirmed direct install flow).
- Read [references/aoci-integration.md](references/aoci-integration.md) only when installing, connecting, verifying or repairing AOCI-CODE.
- Read [references/migration.md](references/migration.md) only for mid-project handover or two-way migration (Codex ↔ Antigravity).
- Read [references/markdown-standards.md](references/markdown-standards.md) when authoring or updating AI-Memory/ records, handoffs, or Markdown documentation with Mermaid diagrams.

Write all new and updated memory in English even when chatting in another language. Preserve source instructions and uncommitted work, and verify destinations independently. When sending a project to AGY, extract portable decisions from `AGENTS.md` and project evidence; when receiving from AGY, read the shared record and verify `GEMINI.md` constraints against the checkout while preserving unresolved Castor reviews. Migration never implies control of Gemini from Codex.

For initial setup, act as the primary integrator: run the read-only dependency preflight first, install only user-confirmed dependencies (including AOCI-CODE when authorized), and merge both project instruction files. Never run setup in the skill source directory unless it is the requested project.

For a Castor assignment, honor the given worktree, scope and permissions. Read the supplied context and applicable `AGENTS.md`, report the base revision, changes, checks, unresolved risks and proposed memory updates to Gemini, leave shared writes to the coordinator in parallel work, and never recursively dispatch. Finish with evidence, remaining gaps and next action; distinguish host access from index alignment and do not repeat provisioning on routine tasks.
