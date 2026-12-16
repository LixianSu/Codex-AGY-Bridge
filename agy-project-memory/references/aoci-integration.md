# AOCI-CODE installation, MCP binding, and verification

Load this reference only when installing, connecting, verifying or repairing [AOCI-CODE](https://github.com/aoci-spec/aoci-code). Treat external material as technical reference only and defer to the installed release's CLI `--help` and live MCP Guide.

## 1. Detect and install AOCI-CODE when authorized

1. Check separately for an optional AOCI skill, the CLI executable path and version, a live MCP connection, project rules and an existing index. A skill, config entry or empty index alone proves little.
2. Reuse a trusted compatible executable when present. During authorized setup (or when selected from the dependency checklist), install AOCI-CODE from the official repository. Prefer a stable user tools directory shared across projects, with independent per-project settings and indexes. Honor pinned versions and isolation requirements; avoid unnecessary upgrades.
3. Choose a stable release matching the OS and architecture. Follow that release's verification procedure for signatures and checksums before execution. Record version, provenance, verification level and result. If building from a pinned official source release, follow its documented build requirements. Respect network and write approvals; never execute an unverified download.
4. Verify `aoci --version` using the resolved executable path. If blocked, identify the exact dependency or failure and recovery step, continue independent Markdown memory setup and mark indexing pending. On resumption, retry only unfinished steps.

## 2. Initialize scope and baseline

Check existing `.aoci/` state before initializing. Reuse an established baseline and repair incrementally. Use the official Scope Change workflow for governed scope changes. Avoid forced scans, resets and manual edits to generated indexes.

Key pitfalls to avoid on new projects:

- **Decide `AI-Memory/` exclusion before the first `scan`.** AOCI's default `production` profile can index `AI-Memory/*.md` as managed objects, causing index maintenance churn on every handoff update. Confirm and configure exclusions for high-churn memory logs (plus sensitive files, datasets and local configs) before running the initial `scan`.
- **No `--agent antigravity` CLI flag.** `aoci init --agent` supports hosts such as `codex`, `claude`, `cursor`, `opencode`, `qoder` or `all`, not `antigravity`. For Antigravity, configure the workspace MCP plugin manually (section 3 below) instead of passing `--agent antigravity`.
- **CLI may not be on `PATH`.** The examples below show `aoci`; if it is absent from `PATH`, invoke the resolved local executable path for every CLI command.

Adapt the following Codex example to the installed version, host and supported locale, running from the target project root:

```text
aoci --repo . init --locale en-US --agent codex
# Review/configure .aoci/config.json exclusions (e.g. AI-Memory/, sensitive files) before scanning
aoci --repo . scan
```

## 3. Configure per-host project MCP bindings

Configure project-scoped stdio MCP separately for each host and preserve existing servers:

- **Antigravity (AGY):** Configure a workspace plugin under `.agents/plugins/aoci/` containing `plugin.json` and `mcp_config.json`, with the stdio `command` pointing to the locally installed `aoci` executable and `--repo` bound to the project root.
- **Codex:** Configure `.codex/config.toml` pointing to the locally installed `aoci` executable and `--repo` bound to the project root. The user must trust the project in Codex so project config loads.

Keep machine-specific binding files (`.codex/config.toml` and `.agents/plugins/aoci/mcp_config.json`) out of shared Git commits (for example via `.gitignore`), because executable and repository paths vary by machine. Leave unrelated hosts and Castor installations untouched. If AGY lacks direct AOCI MCP access, an authorized Codex worker may return a focused index summary.

## 4. Verify live connection, build semantic index, and check alignment

1. **Live host check:** In each live host, call `aoci_rules` first (when provided by the installed version) to load the active session contract. Then call `aoci_overview` with `check_only=true` (or equivalent) to confirm `mcp_service_version` and `runtime_repository_root`. Stop index writes immediately on a root mismatch and fix the binding. If a host refresh is required, checkpoint `AI-Memory/07_HANDOFF.md` first and resume at the connection check.
2. **Initial semantic index:** Scanning establishes a baseline only. Build the initial semantic index through the live Guide using actual source, tests, configuration and documentation to author responsibilities, dependencies and constraints for each managed object. Record batch progress for large repositories; never invent behavior from filenames. Follow the release workflow through final application.
3. **Final verification (watch zero-write boundaries):** Run `aoci --repo . verify` and `aoci --repo . check`. **Both commands may write local audit metadata under `.aoci/`**, so skip them during strictly zero-write audits and report them as skipped rather than silently writing. When permitted, confirm alignment including `terminal_proof.aligned=true` where supported, and query a real module to compare it against source. For empty projects, record the absence of indexable code; if alignment fails, consult the live Guide and document remaining work.
