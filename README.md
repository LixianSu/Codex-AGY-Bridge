# Codex-AGY Bridge

[English](README.md) · [简体中文](README.zh-CN.md)

**Keep Gemini (Antigravity) and Codex aligned on one shared project memory alongside [Codex Castor](https://github.com/JAY201368/codex-castor).** Gemini plans and reviews while Codex implements—and across Castor rounds, fresh chats, solo sessions, or a second computer synced via GitHub, both agents work from the exact same decisions, dead ends, and next step. Mid-project handover between the two agents is supported out of the box.

> **Direction of control.** The default automated dispatch path runs one way (**`Antigravity / Gemini → Codex` via Codex Castor**). Shared memory and file-based handovers work **both ways (`Antigravity ↔ Codex`)**. For reverse delegation (`Codex → Antigravity`), choose a compatible reverse bridge from the post-setup optional plugins table and use an authenticated local `agy` CLI.

## 💡 Example 1: Keep both agents on the same page through Castor

A pipeline keeps hitting its 20-minute timeout. You and Gemini rule out one giant join (Approach A) and choose incremental batches by partition (Approach B). Gemini dispatches the refactor through Castor. Codex fixes an empty-partition crash and passes local regression tests.

**❌ Without Codex-AGY Bridge:** A fresh Codex session tries to “simplify” the query back into one join. Gemini sees the diff but can’t tell what failed or what still needs testing.

**✅ With Codex-AGY Bridge:** Both agents follow `AGENTS.md` and `GEMINI.md` to read and update one `AI-Memory/`. `02_DECISIONS.md` explains the switch to batches, `05_ISSUES.md` captures the crash and fix, `03_VALIDATION.md` separates passing local tests from pending checks, and `07_HANDOFF.md` sets up the next round. Each Castor review carries those facts forward.

## 💡 Example 2: Pick up on another laptop or switch agents midstream

Local regression tests passed on your main machine. The pipeline still needs a full-cluster timing run against the 20-minute limit. After you pull from GitHub on a second laptop with `git pull`, or switch from Codex to Antigravity midstream, the fresh session reads `07_HANDOFF.md` and `03_VALIDATION.md` and checks `git status`. It can verify where work stopped and pick up the timing check without making you retell the story.

## ✨ Key traits

- **Does not invoke Codex by default (configurable):** Gemini works solo by default and invokes Codex via `codex-castor` **only when your prompt explicitly requests or authorizes it**. Prefer automatic delegation? Change that rule anytime in your global or project `GEMINI.md` (or host delegation settings).
- **English shared memory, any chat language:** `AI-Memory/` and both shared rule blocks stay in English for consistent cross-agent alignment, while you can chat in any language.
- **Verify reality first, never commit silently:** Every session cross-checks `git status`, the active branch, and actual code before trusting notes. Agents never commit or push to GitHub without your explicit authorization.
- **Modular, file-first design:** Plain Markdown `AI-Memory/` works on its own; `Codex Castor`, `AOCI-CODE`, and `GitHub` layer on delegation, semantic code indexing, and cross-machine sync without lock-in.
- **Read-only dependency preflight & prompt-confirmed install.** Stage 1 checks core dependencies and gives official links and brief setup steps for gaps. Once the core dependencies for your workflow are ready, Stage 2 shows an optional plugins table for forward and reverse delegation and semantic code indexing. Select items by ID in one prompt or skip them and use plain Markdown memory.
- **Built-in Markdown and Mermaid standards:** Keep headings in order, use tables for comparisons, label entries with dates, status and evidence, and use GitHub-compatible Mermaid syntax for structural diagrams.

## 🧠 How it works & what lives in your repo

```mermaid
flowchart LR
    G["Gemini · Antigravity"] -->|Delegate when authorized| B["Codex Castor"]
    B -->|Execute| C["Codex CLI (Castor worker)"]
    C -->|Report via Castor| G
    G <-->|GEMINI.md| M[("AI-Memory/")]
    D["Codex Desktop / CLI"] <-->|AGENTS.md| M
    C -->|Worker handoff| M
```

Project context is split cleanly between what travels with the repo via **Git / GitHub** and what stays machine-local:

```text
your-project/
├── AGENTS.md                  # Codex rules (AOCI + shared memory block)    ─┐
├── GEMINI.md                  # Antigravity rules (shared memory block)      │ Sync via Git / GitHub
├── AI-Memory/                 # English decisions, issues, progress, handoff │ (with your approval)
├── aoci*.txt & .aoci/         # Optional AOCI index, config, baseline       ─┘
├── .codex/config.toml         # Machine-local Codex MCP binding (ignored)   ─┐ Keep local only
└── .agents/plugins/aoci/      # Machine-local AGY MCP plugin (ignored)      ─┘ (never commit)
```

- **`AI-Memory/`** stores the *why* and *where we are* (decisions, failed attempts, validation boundaries, tasks, latest handoff).
- **`AOCI-CODE`** (optional) handles searchable *code structure and dependencies*, so Markdown notes stay lean.
- **`Codex Castor` + `Git / GitHub`** keep execution and state aligned—Castor coordinates dispatch/review and parallel Git worktrees, Git checks local revisions/diffs, and GitHub (or another Git remote) syncs shareable files across machines.

## 🧩 Components & dependencies

| Type | Component | Role and notes |
| --- | --- | --- |
| Bundled skills | [codex-project-memory](codex-project-memory/SKILL.md) and [agy-project-memory](agy-project-memory/SKILL.md) | Both hosts can set up, maintain and hand over shared memory. |
| Versioning & cross-machine sync | [Git](https://git-scm.com/downloads) + [GitHub](https://github.com) (or another Git remote) | Git is recommended and required for revision checks and parallel worktrees. A remote is required for cross-machine sync and optional for local use. Keep machine-local bindings and credentials out of Git. |
| Forward delegation (AGY → Codex, pick one) | [Codex Castor](https://github.com/JAY201368/codex-castor) (recommended) or [antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp) (lightweight alternative) | An [authenticated Codex CLI](https://developers.openai.com/codex/) is required for Codex use and forward delegation. Castor also requires Python 3 and integrates with `codex-orchestrator` for routing, monitoring, parallel worktrees and review. |
| Reverse delegation (Codex → AGY, optional, pick one) | [cc-gemini-plugin](https://github.com/thepushkarp/cc-gemini-plugin) (recommended) or [codex-antigravity-bridge](https://github.com/Common-ka/codex-antigravity-bridge) (alternative) | Both require an authenticated local `agy` CLI. |
| Optional code index | [AOCI-CODE](https://github.com/aoci-spec/aoci-code) (recommended) + [aocicode-skill](https://github.com/cxw668/aocicode-skill) (purely optional) | AOCI-CODE provides semantic indexing and per-host MCP. Check version compatibility before adding the query helper. |

## 📦 Install

Copy both skill folders into `.agents/skills/` inside your target repository (commit or add to `.gitignore` as you prefer), or install once into your user-level `~/.agents/skills/` to make them available across all repositories.

Replace `<path-to-Codex-AGY-Bridge>` and run in the **target project root** (existing copies are skipped):

**Windows PowerShell**

```powershell
$source = '<path-to-Codex-AGY-Bridge>'
$skills = Join-Path (Get-Location) '.agents/skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
foreach ($name in 'codex-project-memory','agy-project-memory') {
    $target = Join-Path $skills $name
    if (Test-Path -LiteralPath $target) { Write-Warning "Already present: $target"; continue }
    Copy-Item -LiteralPath (Join-Path $source $name) -Destination $target -Recurse
}
```

**macOS / Linux (Bash)**

```bash
source_dir='<path-to-Codex-AGY-Bridge>'
skills_dir='.agents/skills'
mkdir -p "$skills_dir"
for name in codex-project-memory agy-project-memory; do
    if [ -e "$skills_dir/$name" ]; then
        printf 'Already present: %s\n' "$skills_dir/$name"
        continue
    fi
    cp -R "$source_dir/$name" "$skills_dir/$name"
done
```

Reopen the project in each host if skill discovery needs refreshing. If a global install in `~/.agents/skills/` is not picked up by Codex, copy `codex-project-memory` into `~/.codex/skills/`. Copying files alone does not initialize memory. [Codex Skills](https://developers.openai.com/codex/skills/) · [Antigravity Skills](https://antigravity.google/docs/skills)

## 🚀 Daily workflow with Codex Castor

For setup and resuming, either host works solo (`$codex-project-memory` in Codex, `agy-project-memory` in Antigravity).

1. **Initialize once per repository**
   > Use `agy-project-memory` (or `$codex-project-memory` in Codex) to initialize English `AI-Memory/` for this checkout and merge the shared rules into `AGENTS.md` and `GEMINI.md`. Record the current revision, key decisions, validation status, and next task. Set up or reuse `AOCI-CODE` if requested and authorized.

2. **Delegate, verify, and keep both agents aligned (in Antigravity)**
   > Use `agy-project-memory` and Codex Castor to delegate the next approved task in `AI-Memory/06_TODO.md` to Codex. Pass the relevant `AI-Memory/` paths and acceptance criteria. Have Codex implement the change and report the diff, test evidence, and proposed memory updates. Verify independently, accept, and update `AI-Memory/` (plus affected AOCI entries if enabled).

3. **Resume in a new chat or on another computer via GitHub** *(run `git pull` first on a second machine)*
   > Use `agy-project-memory` (or `$codex-project-memory`). Read `AI-Memory/07_HANDOFF.md`, `AI-Memory/04_PROGRESS.md`, and `AI-Memory/06_TODO.md`, verify `git status` and the current revision against the handoff, and continue if everything matches. Flag any discrepancy before making changes.

## 🔄 Also supported: mid-project handover & two-way migration

Already deep into a project in one agent without shared memory yet? The same skills can package a verified handoff so the other agent takes over cleanly without moving the repository.

```mermaid
flowchart TD
    A["Codex → AGY or AGY → Codex"] --> B["Check revision, local edits and active jobs"]
    B --> C["Write English handoff in AI-Memory/"]
    C --> D{"Destination verifies checkout?"}
    D -->|Yes| E["Record takeover & resume"]
    D -->|Gaps found| F["Flag discrepancies & preserve source"]
```

Run step 1 in the source host and step 2 in a fresh session of the destination host on the same checkout:

- **Codex → Antigravity**
  1. **Codex:** `Use $codex-project-memory to migrate this project to AGY. Preserve local edits and prepare an English handoff. Do not start the next task.`
  2. **AGY:** `Use agy-project-memory to verify the Codex handoff against this checkout. Cite the goal, last verified result, and next task. Record takeover only if they match.`
- **Antigravity → Codex**
  1. **AGY:** `Use agy-project-memory to prepare this project for Codex. Include pending reviews and active jobs. Preserve GEMINI.md.`
  2. **Codex:** `Use $codex-project-memory to verify the AGY handoff, check uncommitted work, and record takeover only after verification.`

If only the destination host is available, ask it to reconstruct the handoff from accessible project files and flag missing context. Private chat logs, credentials, and host permissions never transfer; non-English working notes are backed up before translation.

## 🌐 Optional Clash Verge routing for Codex and Antigravity

Choose **Option 1** to proxy Codex and keep Google, Antigravity, and everything else direct. Choose **Option 2** to proxy the Codex and Antigravity (Google/Gemini) domains listed below and keep everything else direct. In Clash Verge, back up your existing **Global Extension Script**, paste your chosen script into that editor, save, and reload the profile. Select **Rule** mode and make sure the relevant traffic reaches Clash Verge.

> **Both scripts replace the entire `rules` list** for each profile using the script, including existing block and routing rules. With the optional rules commented out, only the listed domain families use the selected proxy group(s). All unmatched traffic goes `DIRECT`. Domain rules apply regardless of which app made the request.

### Option 1: Route Codex only

```javascript
// Use the exact proxy group name shown in your profile.
function main(config, profileName) {
  const targetGroup = "节点选择";
  const groups = config["proxy-groups"] || [];
  const hasTargetGroup = groups.some((g) => g.name === targetGroup);
  const proxyGroup = hasTargetGroup ? targetGroup : (groups[0]?.name || "DIRECT");

  config["rules"] = [
    `DOMAIN-SUFFIX,openai.com,${proxyGroup}`,
    `DOMAIN-SUFFIX,chatgpt.com,${proxyGroup}`,
    `DOMAIN-SUFFIX,oaistatic.com,${proxyGroup}`,
    `DOMAIN-SUFFIX,oaiusercontent.com,${proxyGroup}`,
    // Optional: uncomment if GitHub also requires a proxy in your network.
    // `DOMAIN-SUFFIX,github.com,${proxyGroup}`,
    // Optional Windows process rule for additional Codex traffic.
    // `PROCESS-NAME,codex.exe,${proxyGroup}`,
    "MATCH,DIRECT",
  ];

  return config;
}
```

### Option 2: Route both Antigravity and Codex only

```javascript
function main(config, profileName) {
  const groups = config["proxy-groups"] || [];

  function resolveGroup(name) {
    return groups.some((group) => group.name === name) ? name : (groups[0]?.name || "DIRECT");
  }

  // Use the same group for both, or set separate names for different regions or nodes.
  const codexGroup = resolveGroup("节点选择");
  const agyGroup = resolveGroup("节点选择");

  config["rules"] = [
    // Codex / OpenAI
    `DOMAIN-SUFFIX,openai.com,${codexGroup}`,
    `DOMAIN-SUFFIX,chatgpt.com,${codexGroup}`,
    `DOMAIN-SUFFIX,oaistatic.com,${codexGroup}`,
    `DOMAIN-SUFFIX,oaiusercontent.com,${codexGroup}`,

    // Antigravity / Google / Gemini
    `DOMAIN-SUFFIX,antigravity.google,${agyGroup}`,
    `DOMAIN-SUFFIX,googleapis.com,${agyGroup}`,
    `DOMAIN-SUFFIX,gstatic.com,${agyGroup}`,
    `DOMAIN-SUFFIX,googleusercontent.com,${agyGroup}`,
    `DOMAIN-SUFFIX,google.com,${agyGroup}`,
    `DOMAIN-SUFFIX,gvt1.com,${agyGroup}`,
    `DOMAIN-SUFFIX,gvt2.com,${agyGroup}`,

    // Optional GitHub rule.
    // `DOMAIN-SUFFIX,github.com,${codexGroup}`,
    // Optional Windows process rules for TUN mode. Verify exact names in Clash Verge Connections.
    // `PROCESS-NAME,codex.exe,${codexGroup}`,
    // `PROCESS-NAME,Antigravity.exe,${agyGroup}`,
    "MATCH,DIRECT",
  ];

  return config;
}
```

- **Proxy group** — In Option 1, set `targetGroup` to the exact group name in your profile. In Option 2, pass the same group name to both `resolveGroup` calls to share a group, or set `codexGroup` and `agyGroup` to use different groups for different regions or nodes. Both default to `节点选择`. Each missing group name falls back to the first group, or to `DIRECT` if the profile has no groups. Select a working proxy in each group and recheck after switching profiles.
- **Process matching** — On Windows, enable TUN and verify the exact executable names in Clash Verge Connections before uncommenting the relevant `PROCESS-NAME` rules. Option 1 includes a rule for `codex.exe`. Option 2 also includes one for `Antigravity.exe`. These rules can proxy requests from those processes to other domains when no earlier domain rule matches.
- **Check** — In Connections, start fresh requests and check the matched rule and actual outbound node. With Option 1, `chatgpt.com` should use the proxy and `google.com` should go direct. With Option 2, `chatgpt.com` and `antigravity.google` or `googleapis.com` should use their configured proxies, and an unrelated site such as `example.com` should go direct. Option 2 also proxies regular browser requests to `google.com` and `googleapis.com` because domain rules apply to every app.

### Restore the previous routing policy

Restore your backup. If you previously had no custom script, replace the entire script with the following function and reload. It leaves the profile unchanged. To proxy all traffic, select **Global** mode separately in Clash Verge.

```javascript
function main(config, profileName) {
  return config;
}
```

[Mihomo routing rules](https://wiki.metacubex.one/config/rules/) · [Proxy modes](https://wiki.metacubex.one/config/general/)

## Contributing & license

Keep the five modular references byte-for-byte identical between `agy-project-memory/references/` and `codex-project-memory/references/` (`core-memory.md`, `setup-preflight.md`, `aoci-integration.md`, `migration.md`, `markdown-standards.md`). [AGY references](agy-project-memory/references/core-memory.md) · [Codex references](codex-project-memory/references/core-memory.md) · [MIT License](LICENSE)
