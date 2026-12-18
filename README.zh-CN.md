# Codex-AGY Bridge

[English](README.md) · [简体中文](README.zh-CN.md)

**配合 [Codex Castor](https://github.com/JAY201368/codex-castor)，让 Antigravity（Gemini）与 Codex 始终对齐同一份项目记忆。** 一个负责规划与验收，一个负责编码落地——无论是多轮 Castor 派发、新开会话、单开任意一端，还是经 GitHub 换电脑继续，两个 Agent 看到的决策、踩坑和下一步永远一致；同时也支持已有项目在两端之间中途交接。

> **控制方向说明。** 默认的自动派发路径为**单向（`Antigravity / Gemini → Codex`，经由 Codex Castor）**。共享记忆与基于文件的交接支持**双向（`Antigravity ↔ Codex`）**。如需反向委派（`Codex → Antigravity`），可从初始化后的可选插件表中选择兼容的反向桥接插件，并使用已登录的本机 `agy` CLI。

## 💡 示例 1：通过 Castor 协作，让两个 Agent 掌握同一份进展

一条数据流水线总是跑到 20 分钟就超时。你和 Gemini 排除了一次做完的大 Join（方案 A），决定按分区分批增量处理（方案 B）。Gemini 通过 Castor 派发重构任务。Codex 修复了空分区导致的崩溃，本地回归测试也通过了。

**❌ 没有 Codex-AGY Bridge：** 新开的 Codex 会话可能把查询“简化”回一个大 Join。Gemini 看得到代码差异，却不知道哪里出过错，也不知道还有哪些检查没做。

**✅ 有了 Codex-AGY Bridge：** 两个 Agent 按 `AGENTS.md` 和 `GEMINI.md` 的规则读写同一份 `AI-Memory/`。`02_DECISIONS.md` 说清为什么改用分批处理，`05_ISSUES.md` 记录崩溃及其修复，`03_VALIDATION.md` 区分已通过的本地测试和待做的检查，`07_HANDOFF.md` 指明下一轮要做什么。每轮 Castor 验收都会把这些信息留给下一轮。

## 💡 示例 2：换台电脑继续，或中途换 Agent 接手

主力电脑上的本地回归测试已经通过，接下来还要跑一次全量集群，确认耗时能否控制在 20 分钟内。换到另一台笔记本从 GitHub 执行 `git pull`，或做到一半从 Codex 切到 Antigravity，新会话会读 `07_HANDOFF.md` 和 `03_VALIDATION.md`，再检查 `git status`。核对进度后就能接着测耗时，不用你重讲来龙去脉。

## ✨ 核心使用特性

- **默认不主动调用 Codex（可随时修改）：** Gemini 默认独立工作，**只有在你的 prompt 明确要求或授权时**，才会通过 `codex-castor` 调用 Codex。如果你更习惯自动派发，随时可以在全局或项目级 `GEMINI.md`（或宿主委派设置）中改掉这条规则。
- **共享记忆全英文，对话语言不限：** `AI-Memory/` 和共享规则区块统一使用英文沉淀，减少双端理解偏差；平时和 Agent 对话可以使用任何语言。
- **先核验现状再动手，不擅自提交：** 每次接续都会先对照 `git status`、当前分支和真实代码，不盲信旧笔记；向 GitHub 提交或推送前必须获得你的明确授权。
- **文件优先，按需组合：** 纯 Markdown 的 `AI-Memory/` 单独就能跑通；`Codex Castor`、`AOCI-CODE` 和 `GitHub` 按需叠加自动派发、代码语义索引与跨机同步，没有强绑定。
- **依赖只读预检与提示确认安装。** 第一阶段核查核心依赖，并为缺项提供官方链接与简短配置步骤。当前工作流程所需的核心依赖就绪后，第二阶段会主动展示可选插件表，涵盖正向委派、反向委派与代码语义索引。你可以在一条提示词中按编号选择，也可以跳过并使用纯 Markdown 记忆。
- **内置 Markdown 与 Mermaid 规范：** 标题逐级组织，对比内容优先用表格，每条实质记录标注日期、状态和证据，结构图采用 GitHub 支持的 Mermaid 语法。

## 🧠 协同架构与仓库里的文件分工

```mermaid
flowchart LR
    G["Gemini · Antigravity"] -->|获授权后派发| B["Codex Castor"]
    B -->|执行| C["Codex CLI（Castor 派发）"]
    C -->|通过 Castor 返回结果| G
    G <-->|GEMINI.md| M[("AI-Memory/")]
    D["Codex Desktop / CLI"] <-->|AGENTS.md| M
    C -->|任务交接| M
```

仓库内清晰区分“随 Git / GitHub 跨机同步的共享记忆”和“只留在本机的配置”：

```text
your-project/
├── AGENTS.md                  # Codex 入口（AOCI + 共享记忆规则）        ─┐
├── GEMINI.md                  # Antigravity 入口（共享记忆规则）          │ 经 Git / GitHub 同步
├── AI-Memory/                 # 英文决策、踩坑、验证、进度与交接          │（需经用户授权提交）
├── aoci*.txt & .aoci/         # 可选 AOCI 语义索引、配置与基线           ─┘
├── .codex/config.toml         # 本机 Codex MCP 绑定（Git 忽略）          ─┐ 仅留本机
└── .agents/plugins/aoci/      # 本机 AGY MCP 插件绑定（Git 忽略）        ─┘（不提交）
```

- **`AI-Memory/`** 负责记录**为什么这么做、做到哪一步**（决策、失败尝试、验证边界、待办与最新交接）。
- **`AOCI-CODE`**（可选）负责可检索的**代码结构与依赖关系**，避免把整份代码清单塞进 Markdown 笔记。
- **`Codex Castor` + `Git / GitHub`** 负责把执行与状态锁在一起：Castor 串联 Gemini 派单、并行工作树与独立验收，Git 负责本地版本与差异核验，GitHub（或其他 Git 远程仓库）负责跨机同步与备份。

## 🧩 组件与依赖

| 类型 | 组件 | 作用与说明 |
| --- | --- | --- |
| 自带 Skill | [codex-project-memory](codex-project-memory/SKILL.md) 和 [agy-project-memory](agy-project-memory/SKILL.md) | 两端均可初始化、维护和交接共享记忆。 |
| 版本核验与跨机同步 | [Git](https://git-scm.com/downloads) + [GitHub](https://github.com)（或其他 Git 远程仓库） | 推荐使用 Git，版本核验与并行工作树需要 Git。跨机同步需要远程仓库，仅在本地使用时可选。本机绑定与凭据应留在 Git 之外。 |
| 正向委派（AGY → Codex，二选一） | [Codex Castor](https://github.com/JAY201368/codex-castor)（推荐）或 [antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp)（轻量替代） | 使用 Codex 及正向委派均需[已登录的 Codex CLI](https://developers.openai.com/codex/)。Castor 还需要 Python 3，并与 `codex-orchestrator` 集成，支持路由、监控、并行工作树和验收。 |
| 反向委派（Codex → AGY，可选，二选一） | [cc-gemini-plugin](https://github.com/thepushkarp/cc-gemini-plugin)（推荐）或 [codex-antigravity-bridge](https://github.com/Common-ka/codex-antigravity-bridge)（替代） | 两者均需已登录的本机 `agy` CLI。 |
| 可选代码语义索引 | [AOCI-CODE](https://github.com/aoci-spec/aoci-code)（推荐）+ [aocicode-skill](https://github.com/cxw668/aocicode-skill)（完全可选） | AOCI-CODE 提供代码语义索引和各宿主端的 MCP。添加检索辅助 Skill 前请确认版本兼容。 |

## 📦 安装

将两个完整的 Skill 文件夹复制到目标仓库的 `.agents/skills/`（按需提交或加入 `.gitignore`）；若希望所有仓库通用，可把下方的目标路径改成用户级 `~/.agents/skills/`，只需安装一次。

将 `<path-to-Codex-AGY-Bridge>` 替换为本仓库路径，在**目标项目根目录**运行（已有副本会自动跳过）：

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

**macOS / Linux（Bash）**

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

若客户端未刷新发现新 Skill，重新打开项目即可；若全局安装到 `~/.agents/skills/` 后 Codex 未识别，可将 `codex-project-memory` 放入 `~/.codex/skills/`。仅复制文件不会自动建记忆。 [Codex Skills](https://developers.openai.com/codex/skills/) · [Antigravity Skills](https://antigravity.google/docs/skills)

## 🚀 日常怎么用（配合 Codex Castor）

初始化和恢复工作两端均可独立完成（Codex 用 `$codex-project-memory`，Antigravity 用 `agy-project-memory`）。

1. **首次初始化（每个仓库做一次）**
   > 使用 `agy-project-memory`（或在 Codex 中使用 `$codex-project-memory`）为当前工程初始化英文 `AI-Memory/`，并将共享规则合并到 `AGENTS.md` 和 `GEMINI.md`。记录当前版本、已有决策、验证状态和下一项任务；如已授权则同时配置或复用 `AOCI-CODE`。

2. **在 Antigravity 中经 Castor 派单、验收并同步记忆**
   > 使用 `agy-project-memory` 和 Codex Castor，将 `AI-Memory/06_TODO.md` 中下一项已批准的任务派发给 Codex，附上相关 `AI-Memory/` 路径和验收标准。让 Codex 实施并汇报 diff、测试证据和建议更新的记忆；独立验收通过后统一更新 `AI-Memory/`（如启用 AOCI 则顺带增量同步受影响条目）。

3. **新开会话或经 GitHub 换电脑续接** *（换电脑先执行 `git pull`）*
   > 使用 `agy-project-memory`（或 `$codex-project-memory`）。依次读 `AI-Memory/07_HANDOFF.md`、`AI-Memory/04_PROGRESS.md` 和 `AI-Memory/06_TODO.md`，核对 `git status` 和当前版本是否与交接一致；一致则继续下一项任务，有差异先指出再动手。

## 🔄 附带支持：已有项目中途接手与双向迁移

如果项目早就已经在某一端做了很久、还没建共享记忆，同样可以用这套 Skill 生成经核验的交接记录，让另一端原地接手，不用搬仓库。

```mermaid
flowchart TD
    A["Codex → AGY 或 AGY → Codex"] --> B["核对版本、本地修改与运行中任务"]
    B --> C["在 AI-Memory/ 生成英文交接快照"]
    C --> D{"目标端核验工程一致？"}
    D -->|一致| E["记录接手并继续"]
    D -->|有缺口| F["标明差异并保留原端状态"]
```

第 1 条在原客户端执行，第 2 条在目标客户端的新会话中对同一份工程目录执行：

- **Codex → Antigravity**
  1. **Codex：** `用 $codex-project-memory 把当前项目迁移给 AGY。保留本地修改，生成英文交接记录，暂不执行下一项任务。`
  2. **AGY：** `用 agy-project-memory 对照当前工程核验 Codex 的交接记录。引用项目目标、最近验证结果和下一项任务的依据，一致后再记录接手。`
- **Antigravity → Codex**
  1. **AGY：** `用 agy-project-memory 将项目交接给 Codex。记录待验收事项和运行中的任务，保留 GEMINI.md。`
  2. **Codex：** `用 $codex-project-memory 核验 AGY 交接内容和未提交修改，通过后记录接手。`

如果只剩目标端可用，可让它根据项目文件重建交接并标明缺失信息。私人聊天、凭据和权限不会迁移；已有的非英文工作记忆会先留备份再翻译。

## 🌐 可选配置 · Clash Verge 梯子分流

选择**方案 1**，仅代理 Codex，Google、Antigravity 和其他流量均直连。选择**方案 2**，代理下方列出的 Codex 和 Antigravity（Google/Gemini）相关域名，其余流量均直连。在 Clash Verge 中备份现有的**全局扩展脚本**，将所选脚本粘贴到该编辑器，保存并重新加载配置。选择**规则模式（Rule）**，确保需要分流的流量已由 Clash Verge 接管。

> **两个脚本都会替换使用该脚本的配置中的整个 `rules` 列表**，包括原有的拦截和分流规则。保留可选规则的注释时，仅列出的域名及其子域名使用所选策略组。所有未匹配的流量均走 `DIRECT`。域名规则与发起请求的应用无关。

### 方案 1：仅代理 Codex（其余直连）

```javascript
// 与当前订阅中显示的策略组名称保持一致。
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
    // 可选：若所在网络访问 GitHub 也需要代理，可取消下一行注释。
    // `DOMAIN-SUFFIX,github.com,${proxyGroup}`,
    // 可选 Windows 进程规则，用于覆盖 Codex 的其他请求。
    // `PROCESS-NAME,codex.exe,${proxyGroup}`,
    "MATCH,DIRECT",
  ];

  return config;
}
```

### 方案 2：仅代理 Antigravity 与 Codex（其余直连）

```javascript
function main(config, profileName) {
  const groups = config["proxy-groups"] || [];

  function resolveGroup(name) {
    return groups.some((group) => group.name === name) ? name : (groups[0]?.name || "DIRECT");
  }

  // 可以共用一个策略组；需要不同地区或节点时，可分别填写组名。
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

    // 可选的 GitHub 规则。
    // `DOMAIN-SUFFIX,github.com,${codexGroup}`,
    // TUN 模式下可选的 Windows 进程规则。请在 Clash Verge 的「连接」中确认准确的进程名。
    // `PROCESS-NAME,codex.exe,${codexGroup}`,
    // `PROCESS-NAME,Antigravity.exe,${agyGroup}`,
    "MATCH,DIRECT",
  ];

  return config;
}
```

- **策略组** — 方案 1 中，将 `targetGroup` 设为配置中的准确组名。方案 2 中，可为两次 `resolveGroup` 调用填写相同的组名，让两个客户端共用一个策略组，也可让 `codexGroup` 和 `agyGroup` 使用不同地区或节点的策略组。两者默认使用 `节点选择`。找不到指定组时会使用第一个策略组，配置中没有策略组时则回退到 `DIRECT`。请在各组内选用可用的代理节点，切换配置后重新检查。
- **进程匹配** — 在 Windows 上开启 TUN 模式，并在 Clash Verge 的「连接」中确认准确的可执行文件名，再取消相应 `PROCESS-NAME` 规则的注释。方案 1 提供 `codex.exe` 规则，方案 2 还提供 `Antigravity.exe` 规则。若未命中前面的域名规则，进程规则也可代理这些进程访问其他域名的请求。
- **验证** — 发起新请求，在「连接」中查看命中的规则和实际出口节点。方案 1 中，`chatgpt.com` 应走代理，`google.com` 应直连。方案 2 中，`chatgpt.com` 以及 `antigravity.google` 或 `googleapis.com` 应走各自配置的代理，`example.com` 等无关网站应直连。域名规则对所有应用生效，因此方案 2 也会代理浏览器对 `google.com` 和 `googleapis.com` 的普通请求。

### 恢复原来的分流策略

优先恢复备份。若之前没有自定义脚本，可用以下函数替换整个脚本，保存并重新加载。它会保留订阅原有配置。如需所有流量走代理，还要在 Clash Verge 中单独切换到**全局模式（Global）**。

```javascript
function main(config, profileName) {
  return config;
}
```

[Mihomo 路由规则](https://wiki.metacubex.one/config/rules/) · [代理模式](https://wiki.metacubex.one/config/general/)

## 维护说明与开源协议

编辑随附的 5 份模块化参考文档（`core-memory.md`、`setup-preflight.md`、`aoci-integration.md`、`migration.md`、`markdown-standards.md`）时，请保持 `agy-project-memory/references/` 与 `codex-project-memory/references/` 逐字节一致。[AGY 参考文档](agy-project-memory/references/core-memory.md) · [Codex 参考文档](codex-project-memory/references/core-memory.md) · [MIT 协议](LICENSE)
