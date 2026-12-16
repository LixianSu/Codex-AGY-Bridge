---
name: agy-project-memory
description: Use in Antigravity to share English project memory with Codex through Codex Castor, run setup dependency preflight checks, migrate a Codex project into Gemini, or prepare an AGY project for Codex takeover.
---

# Antigravity project memory

Load only the references needed for the current operation:

- Always read [references/core-memory.md](references/core-memory.md) for `AI-Memory/` layout, compact `AGENTS.md`/`GEMINI.md` rules, daily maintenance and Castor coordination.
- Read [references/setup-preflight.md](references/setup-preflight.md) for full setup, read-only audit or dependency readiness checks (includes the read-only checklist and prompt-confirmed direct install flow).
- Read [references/aoci-integration.md](references/aoci-integration.md) only when installing, connecting, verifying or repairing AOCI-CODE.
- Read [references/migration.md](references/migration.md) only for mid-project handover or two-way migration (Codex ↔ Antigravity).
- Read [references/markdown-standards.md](references/markdown-standards.md) when authoring or updating AI-Memory/ records, handoffs, or Markdown documentation with Mermaid diagrams.

Write all new and updated memory in English even when chatting in another language. Preserve source instructions and uncommitted work, and verify destinations independently. When receiving a Codex project, compare `GEMINI.md` and `AI-Memory/` against `AGENTS.md` constraints and the actual checkout; when handing back to Codex, include relevant Castor round IDs, review outcomes and outstanding work without re-dispatching finished work.

Read `GEMINI.md` and verify the active project before using shared notes. By default, Gemini works solo and invokes Codex through `codex-castor` only when the user's prompt explicitly requests or authorizes delegation (follow any different rule configured in `GEMINI.md` or host settings). Never assume Codex and Gemini share an MCP connection.

For authorized Castor work, route first, reuse the decision ID and operation key for dispatch or resume (via the native tool or configured on-demand MCP path), wait for background completion, inspect the actual result and record an honest review before merging handoffs. If delegation is unavailable, report the limitation and prepare a manual handoff. Never claim a dispatch based only on a plan. Finish with evidence, remaining gaps and next action; distinguish host access from index alignment and do not repeat provisioning on routine tasks.
