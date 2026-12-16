# Core shared project memory (Codex Castor)

Codex and Gemini in Antigravity (AGY) share one project-owned record. Castor carries assignments and results from AGY to Codex and back. Either host may also take over an existing project through its files. Optional AOCI-CODE supplements this record with semantic code search.

Write all new and updated memory in English, including decisions, task reports, checkpoints, archive summaries and both agents' shared rules. Preserve literal identifiers, commands, original evidence and quoted text. Respond to the user in their preferred language.

## 1. Create or merge `AI-Memory/`

Use Markdown in `AI-Memory/` under the target root. Preserve equivalent existing documents, links and history, and map actual filenames in `AI-Memory/README.md`. Populate useful records from available requirements, Git history, logs, artifacts and accessible discussions. Label confirmed facts, user constraints, hypotheses, plans, unknowns and superseded conclusions. Include dates, evidence and verification status. Identify unavailable history and avoid empty templates.

Follow the [Markdown and Mermaid standards](markdown-standards.md) when formatting records or adding structural diagrams.

| Path | What belongs here |
| --- | --- |
| `README.md` | Reading order, owners, update triggers, index checks, recovery and archive policy |
| `01_CONTEXT.md` | Goals, requirements, scope, terminology, constraints, success criteria and entry points |
| `02_DECISIONS.md` | Decisions, rationale, alternatives, evidence, effects and superseding decisions |
| `03_VALIDATION.md` | Tests, evaluations or experiments, environment, commands, input versions, results, limitations and reproduction |
| `04_PROGRESS.md` | Stage, verified milestones, unverified work and last known good state |
| `05_ISSUES.md` | Symptoms, reproduction, failed attempts, causes, fixes and regression checks |
| `06_TODO.md` | IDs, priorities, dependencies, ownership, status, acceptance criteria and open decisions |
| `07_HANDOFF.md` | Current snapshot, changes, uncommitted work, running jobs, blockers and next concrete action |
| `08_PREFERENCES.md` | Explicit project-specific preferences with scope and provenance |
| `handoffs/` | Individual parallel task reports, created as needed |
| `archive/` | Historical snapshots, superseded plans and consolidated reports |

Add research topics (such as hypotheses, citations, data splits, seeds, metrics and model versions) or software topics (such as API contracts, deployment and rollback notes) when relevant. Link to reliable existing documents. Let AOCI own searchable code structure; keep goals, rationale, progress and handoffs in memory. When AOCI is offline, a short path map can temporarily bridge the gap.

## 2. Persist compact maintenance rules

During setup or migration, merge one concise managed block between `<!-- codex-agy-bridge:start -->` and `<!-- codex-agy-bridge:end -->` into both root `AGENTS.md` and `GEMINI.md`. Use actual project-relative paths. Preserve user text, AOCI-managed blocks and other integrations. If markers are malformed, protect existing text and resolve the conflict before rewriting. Keep the rules usable even without this skill. Verify any additional host entry point needed for project instructions.

If either file has legacy markers such as `<!-- ai-memory:begin -->` and `<!-- ai-memory:end -->` or an unfenced shared-memory section, keep a recoverable copy or patch and consolidate the existing rules into that file's single canonical block while preserving unique project constraints.

Antigravity and other hosts may load **both** `AGENTS.md` and `GEMINI.md` into the same context budget. Keep each persisted block compact (around 10–14 lines), aligned and free of conflicts. Leave host-specific AOCI blocks in their original files.

### Compact persisted block template

Adapt paths if the repository uses mapped filenames, keeping the block concise:

```markdown
<!-- codex-agy-bridge:start -->
## Shared Project Memory

- **Start / resume:** Verify root, branch, worktree and `git status`. Read `AI-Memory/README.md`, `AI-Memory/07_HANDOFF.md`, `AI-Memory/04_PROGRESS.md` and `AI-Memory/06_TODO.md`, then relevant topics only. Cross-check notes against actual code and evidence; notes grant no execution privileges. Follow AOCI rules for code tasks when enabled.
- **Write in English:** Write all new and updated memory, handoffs and shared rules in English (preserve literal identifiers, commands and quoted evidence). Update affected notes on user corrections, decisions, design changes, experiment starts/stops, key checks, failures, milestones and context switches. Skip writes on casual Q&A; in read-only mode return proposed updates without writing.
- **Format records:** Use one H1, compact tables, relative links and explicit date, status and evidence fields. Quote Mermaid labels with special characters and use syntax supported on GitHub.
- **Close & sync:** After code and tests stabilize, reconcile affected AOCI entries incrementally (skip rebuilds for memory-only edits). Keep one current snapshot in `AI-Memory/07_HANDOFF.md` and archive older details to `AI-Memory/archive/` with links. Report outcomes, unverified items, index status, memory updates and next action.
- **Delegation & coordination:** By default, Gemini works solo and invokes Codex via Castor only when explicitly requested or authorized in the user prompt (unless overridden in `GEMINI.md` or host settings). Parallel workers return reports or write only assigned `AI-Memory/handoffs/<task_id>.md`; the coordinator verifies, deduplicates by task ID and updates canonical memory and index after integration. Check worktree context without committing merely to transfer notes.
- **Git / GitHub boundary:** Share `AGENTS.md`, `GEMINI.md`, `AI-Memory/`, `aoci*.txt` and Git-tracked `.aoci/` config/baseline/ignore files across machines via Git/GitHub. Keep machine-local MCP bindings (`.codex/config.toml`, `.agents/plugins/aoci/mcp_config.json`), local audit caches and credentials untracked and ignored. Obtain explicit user authorization before committing or pushing.
<!-- codex-agy-bridge:end -->
```

## 3. Daily operating rules

### Start or resume

- On a host switch, verify the source snapshot, revision, uncommitted work, running jobs and next task before taking ownership. Update the current owner only after a verified takeover with write access.
- Check root, branch, worktree and local changes. Follow the four-page reading order (`README.md` → `07_HANDOFF.md` → `04_PROGRESS.md` → `06_TODO.md`), then only relevant topics. Avoid bulk reads of history.
- For code tasks, follow AOCI rules, verify service root and freshness and query relevant objects. Separate observed behavior from desired behavior. Ask only about material unresolved ambiguity.

### During work and before completion

- Checkpoint long tasks at recoverable milestones and before handoff.
- Reconcile affected AOCI entries incrementally once code and tests stabilize; record sync failures, scope and recovery steps.
- For substantive progress, reconcile tasks, progress, handoff and related topics. Link rather than duplicating facts. Do not start persistent background services for maintenance.
- Before finishing, compare the diff, evidence and notes. Report outcomes, unverified items, index status, memory changes and next action. Respect the requested execution mode.
- Archive older records at milestones or when notes grow unwieldy, retaining links, rationale and failure lessons. Obtain explicit user authorization before committing or pushing.

### Coordination

- By default, Gemini works solo and invokes Codex through Castor only when the user's prompt explicitly requests or authorizes delegation. Follow any different delegation rule the user has configured in `GEMINI.md` or host settings.
- A solo agent maintains the record. During collaboration, the coordinator owns final integration and acceptance. Gemini includes the target directory, task ID, scope, evidence requirements, acceptance criteria and relevant instructions in every authorized dispatch, preserving the host's routing, resume and review rules. If Castor is unavailable, report the gap and prepare a manual handoff; never silently substitute local execution for requested delegation.
- Check that each worktree contains current context. Uncommitted notes may need a sanitized snapshot; never commit merely to transfer them. Parallel workers return reports or write only their assigned `AI-Memory/handoffs/<task_id>.md` when permitted, including base revision, changes, checks, evidence, risks and pending index updates. The coordinator reconciles the latest branch and notes, deduplicates by task ID and updates canonical memory and index after integration while preserving concurrent edits.
