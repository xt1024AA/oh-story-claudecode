# Agent Note: 同步上游 21 个提交（题材包 v2.1 实证升级 + Dashboard 草稿/编码修复）并把插件兼容基线扩到 DSH 0.4.0-rc.1（插件 0.2.12）

Status: implemented

对应任务：2026-12-28，作者要求「仓库中的源头 oh-story-claudecode 有更新了，帮我同步到插件。DSH 有版本更新，同时帮我把插件进行兼容性更新。」
上一轮停在 `origin/main` 的 `808b521`（`v0.14.0`，插件 0.2.11，DSH 0.3.0-rc.5），见
[2026-12-24-sync-upstream-v0-14-0-and-dsh-0-3-0-rc-5.md](2026-12-24-sync-upstream-v0-14-0-and-dsh-0-3-0-rc-5.md)。

## Problem

1. **上游在 `808b521` 之后又推进了 21 个提交（`808b521..origin/main` = `1997a66`，2026-12-28）。**
   没有新的 release tag；`skills/story/VERSION` 仍是 `0.14.0`；`scripts/current-contract.json` 仍是
   `setup_skill_version: 1.3.19` / `agents_version: 51` / `progress_schema_version: 2`。
   全量 73 个文件 +1744/−1492（2 A / 71 M，2 个新增的是不在白名单的 `.agents/notes`），
   白名单内 71 个文件 +1699/−1492。
2. **主体是题材包 v2.1 实证升级**：短篇 22 份收官（S01/S02/S03/S04/S06/S07/S13 等）、长篇首批 10 份
   （L07/L10/L11/L12/L13/L15/L17/L18/L32/L35）+ 第二批 10 份（L02/L03/L09/L16/L19/L20/L21/L23/L25/L26）
   + 旗舰 4 份 + L36 都市高武异能样板（首个长篇实证样板）。对应 skills 66 个文件：
   `story-long-write/references/genre-styles/` 24、`story-setup/references/agent-references/genre-styles/` 24、
   `story-short-write/references/genre-styles/` 16、`skills/story/assets/app.js`、`skills/story/scripts/dashboard-server.mjs`。
3. **`d708d2c`（#649）修 Dashboard**：保护切稿和保存时的草稿并校验文稿编码（非 UTF-8 文稿提示检查编码、
   文稿大小按 UTF-8 实际字节计、手机端切稿/保存的草稿保护）；附带 `tests/dashboard-server.test.mjs`、
   新增 `tests/e2e/dashboard-edit-safety.spec.mjs`、`scripts/doc-budget.json`、`.clawhub/publish.json`、`CHANGELOG.md`。
4. **DSH 本机已升到 `0.4.0-rc.1`**（`app.asar/dsh/package.json` 的 `@deepseek-ai/dsh-desktop-runtime`，
   394 个 `@deepseek-ai` 包；Electron 44.11.5 与宿主 Node 24.22.3 未变）。上一轮 peer 是
   `^0.2.0-rc.2 || ^0.3.0-rc.2`，caret 对 0.x 只到 `<0.4.0-0`，**0.4.0-rc.1 不在范围内**；
   宿主 `evaluatePluginCompatibility` 对旧范围实测返回不兼容对象（插件会被跳过装载）。

## Decision

1. **仍走白名单同步到 `origin/main`（`1997a66`），不 merge。** 白名单 15 项不变（含 `docs` 与 `tests`）。
   抓取时用 `git fetch --no-tags https://github.com/zenstory-ai/oh-story.git main:refs/remotes/origin/main`
   （refspec 写成 `main:origin/main` 会新建本地分支 `origin/main`）。
   比对白名单文件时必须 `git -c core.quotePath=false ls-tree` / `ls-files`——默认 `core.quotePath` 会把中文路径
   输出成带引号的八进制转义，字符串比较会误判成「差集 12 个」而乱删。本轮按上游树与本地文件的差集：上游有本地缺 0、
   本地多出 0（没有要删的文件），`git checkout origin/main -- $WL` 落地 71 个白名单文件。
   fork 独有 7 份文档保持不动：`docs/agents/{domain,issue-tracker,triage-labels}.md`、
   `docs/research/{dsh-0.2.1-plugin-contract-delta,dsh-plugin-spec,story-script-contracts}.md`、
   `docs/bug-reports/2026-10-04-dsh-tool-result-pruner-orphaned-tool-use.md`。
2. **平台补丁：** 10 个 Windows 补丁文件上游 `808b521..origin/main` 未改动（diff 为空），checkout 覆盖后用
   `git checkout HEAD -- <10 路径>` 整批还原（清单与上一轮相同：`scripts/check-doc-budget.mjs`、
   `scripts/test-shared-assets.py`、`scripts/check-codex-adapter.sh`、`scripts/check-antigravity-adapter.sh`、
   `scripts/check-opencode-adapter.sh`、`scripts/test-antigravity-hook-merge.py`、`scripts/test-antigravity-skills-deploy.py`、
   `scripts/test-writer-pipeline.py`、`skills/story-short-write/scripts/recall_short_benchmark.js`、
   `tests/pipeline-analyze-write.test.mjs`）。之后 `node packages/dsh-plugin/scripts/sync-skills.mjs` →
   **355 个文件已就位**，`check-parity.mjs` → **355 个文件逐字节相同**。
3. **兼容性只动 peer 范围与基线：**
   - `packages/dsh-plugin/package.json`：`version` 0.2.11 → 0.2.12；
     `peerDependencies.@deepseek-ai/dsh-skill-filesystem` → `^0.2.0-rc.2 || ^0.3.0-rc.2 || ^0.4.0-rc.1`。
   - `packages/dsh-plugin/scripts/check-manifest.mjs`：`SUPPORTED_RUNTIMES` 加 `"0.4.0-rc.1"`（现 7 个基线：
     `0.2.0-rc.2` / `0.2.1-rc.2` / `0.2.1-rc.5` / `0.2.2-rc.5` / `0.3.0-rc.2` / `0.3.0-rc.5` / `0.4.0-rc.1`），头注同步。
   - `packages/dsh-plugin/lib/index.js`：`VERSION = "0.2.12"`，头注加 0.2.12 一行。
   - `packages/dsh-plugin/README.md`：状态行 v0.2.12、新增 v0.2.12 段（peer 扩展理由、宿主判定、升级指南核对结论、
     上游 21 提交、白名单 71 文件、parity 355）、DSH 行、tgz 示例 0.2.12、实测环境行、「v0.2.12 收尾时全绿」。
   - `engines.node` 仍 `^24.22.3 || >=26.13.1`（宿主 Node 24.22.3，未改）。
4. **DSH 0.4.0-rc.1 契约核对结论（8 个工具执行链零改动）：**
   - 升级指南 `v0.3.0-rc.3`、`v0.3.0-rc.4`、`v0.4.0-alpha.1/2/3` 新条目逐条读过：涉及 `cordis-associate-colon`
     （关联服务键改成 `:`、`associate` 改 `provide`，本插件只 `ctx.inject(["tools"])` / 注入 `skills` 普通服务）、
     `cordis-event-options`（`ctx.on/once` 第三参数对象，本插件未用）、`tool-registry-selector`
     （替换 `dsh-agent-tool-presentation`，未用）、`session-directory-readers`、`subagent-parent-options`、
     `workspace-session-stop-session-ids`、`llm-type-map-declarations` 等，均不涉及本插件。
   - 读 `app.asar` 内源码确认：`dsh-tools/src/registry.ts` 的 `register(tool: ToolDefinition): () => void`、
     `get(name: string, scope?: ScopeKey): ToolDefinition | undefined` 未变；`contracts.ts` 的
     `execute(args: unknown, exec: ToolRunContext): Promise<unknown>` 与 exec 字段（agent/toolStep/parent/signal）未变；
     `dsh-user-approval/src/types.ts` 的 `ApprovalRequestEvent` 字段（agent/toolName/callId?/reason?/displayReason?/signal?）
     与 `ApprovalOutcome = 'allowed-once'|'rejected'|'cancelled'|'unavailable'` 未变；`dsh-skill-filesystem/src/index.ts`
     的 Config（providerName/includeDefaultRoots/customSkillDirs/watch/bundledSkillDir）未变。
     插件源码实际用到：`ctx.tools.register/get`、`ctx.approval.request`（`lib/runtime/approval.js` 传
     `{agent, toolName, callId: exec.callId, reason, signal: exec.signal}`）、`ctx.get`、`ctx.inject`、`ctx.plugin`、
     `ctx.effect`、`exec.agent.session.header.cwd`、`exec.signal`、`exec.callId`。
   - 宿主实测（Electron-as-Node 从 `app.asar/dsh/node_modules/@deepseek-ai/dsh-app-boot/lib/index.js` 导入
     `evaluatePluginCompatibility(pkg,{},v)`）：新 `package.json` 对 `0.2.0-rc.2` / `0.2.2-rc.5` / `0.3.0-rc.2` /
     `0.3.0-rc.5` / `0.4.0-rc.1` / `0.4.0` / `0.4.1` 均 `undefined`（compatible）；`0.4.0-alpha.3` 与 `0.5.0` 返回不兼容对象（预期）。
5. **验收（本机 Windows，2026-12-28）：**
   - 插件：`node packages/dsh-plugin/scripts/check-manifest.mjs` 全部通过（基线 7 个，版本一致 0.2.12）；
     `test-manifest-guard.mjs` 14 项 0 失败；`check-parity.mjs` 355 一致；`test-tools.mjs` 35 项 0 失败。
   - 根级：`python scripts/lint-repo.py` → `LINT REPO PASS: static, contracts, shared, numbering`；
     `node scripts/check-doc-budget.mjs` 通过（仅可选预算提示）；`python scripts/check-plugin-packaging.py` →
     `plugin packaging OK: oh-story 0.14.0 (14 skills)`；`check-story-setup-deployment.sh` 全过（TS1…TS12）；
     7 条适配器守卫全过（claude / codex / antigravity / opencode / openclaw / zcode / reasonix）。
   - Python 测试：test-static-check / test-current-skill-contracts / test-handoff-contracts / test-doc-budget(18) /
     test-shared-assets / test-shared-references / test-agent-permissions / test-plugin-packaging /
     test-publish-format(19) / test-writer-pipeline(79, 43.9s) / test-style-precedence(7) / test-tracking-commit(63) /
     test-storyctl(28) / test-chapter-completion-lifecycle(11) / test-author-memory-commit / test-long-analyze-runtime /
     test-scan-aggregate / test-antigravity-hook-merge / test-antigravity-skills-deploy / test-codex-hook-merge /
     test-zcode-agents 全过。
   - Node 测试：test-ai-patterns / test-degeneration / test-outline-copy、test-story-hook-core / test-claude-hooks /
     test-codex-hooks / test-antigravity-hooks / test-zcode-hooks、test-phase2-contract / test-delivery-contract /
     test-outline-contract / test-normalize-punctuation / test-scan-runtime 全过；`test-opencode-plugin.mjs` 1/1；
     `tests/dashboard-server.test.mjs` 38（32 pass / 6 skip / 0 fail）、`tests/long-analyze-contract.test.mjs` 8/8、
     `tests/short-analyze-pipeline.test.mjs` 2/2、`tests/pipeline-analyze-write.test.mjs` 5/5。
   - **运行中的 DSH 已装载 0.2.12**：`oh_story_probe` 返回「插件 dsh-oh-story-claudecode v0.2.12 已装载」、
     「随包 skills 挂载：成功（提供方 oh-story-bundled）」「装配 8 个 / register 成功 8 个 / 此刻在册 8 个」；
     `oh_story_env` → Node v24.20.0 可用、6 个随包脚本全部 exists。
6. **本机环境事实（不入库）：** winuxcmd `/usr/bin` 无 `chmod`（`command -v chmod` 指向 Git 的 usr/bin），
   在 `/tmp/pyshim/` 放了 `python3`（`exec python "$@"`）与 `chmod`（转调 Git chmod.exe）两个垫片；
   Python 打印中文到管道走 GBK，必须带 `PYTHONUTF8=1`，否则 `check-story-setup-deployment.sh` 的
   `run_bash_guard` 生成 JSON 命令文本变成乱码，TS11 假红（`FAIL: Claude Bash write bypassed prose pre-guard`）。
   另外 win_bash 是持久 shell，`export PATH=...` 会跨调用累积；前置 Git `usr/bin` 会让 `mktemp` 换一套 `/tmp` 映射
   报 `Permission denied`，故只用命令前缀 `PATH="/tmp/pyshim:$PATH"` 不 export。
7. **未提交的既有改动不动：** `docs/research/dsh-0.2.1-plugin-contract-delta.md` 开工前就是未暂存修改，保留原状。

## Alternatives considered

- **把 peer 收窄成只支持 `^0.4.0-rc.1`。** 最强理由：范围最短，不用维护多个 `||` 段。
  为何不用：老用户停在 0.2.x / 0.3.x 会被宿主判不兼容；保留 `^0.2.0-rc.2 || ^0.3.0-rc.2 || ^0.4.0-rc.1`
  让 7 个基线共用同一份清单，守卫实测每段都不重叠也不误导。
- **写 `engines.dsh: ">=0.4.0-rc.1"`。** 最强理由：直接声明宿主下限。
  为何不用：宿主看到 `engines.dsh` 会忽略 `peerDependencies`，上一轮建立的 peer 防线失效，`check-manifest.mjs` 判红。
- **为 0.4.0-rc.1 重写工具注册 / 审批调用。** 最强理由：紧跟宿主最新 API 更稳。
  为何不用：rc.3~0.4.0-rc.1 的升级条目与 app.asar 源码契约均未变，重写无依据只增风险。
- **只同步 `skills/`，跳过 `tests` / `.clawhub` / `CHANGELOG.md` / `scripts/doc-budget.json`。**
  最强理由：范围最小，插件只吃 skills。
  为何不用：白名单（v0.13.2 起含 docs、tests）是上一轮定的口径；本轮 `tests/dashboard-server.test.mjs` 与
  `dashboard-edit-safety.spec.mjs` 配套 dashboard-server 修复，`scripts/doc-budget.json` 是文档预算守卫输入，
  `publish.json` 是发布元数据，漏同步会让守卫与测试漂移。
- **把 `docs/research/dsh-0.2.1-plugin-contract-delta.md` 的作者改动一起提交。** 最强理由：工作区干净。
  为何不用：属作者开工前的未暂存修改，不在本次同步范围。

## Consequences

收益：

- 上游 21 个提交全部落地：题材包 v2.1（短篇 22 份收官 + 长篇多批实证升级）、Dashboard 草稿与编码修复；
  skills 66 个文件更新，随包 skills 仍与上游 **355 个文件逐字节相同**。
- 插件 0.2.12 的 peer 范围覆盖 DSH `0.2.0-rc.2` ~ `0.4.x`（含 `0.4.0-rc.1`、`0.4.0`、`0.4.1`），
  宿主 `evaluatePluginCompatibility` 实测 compatible；运行中的 DSH 已实际装载 0.2.12 并注册 8 个工具。
- 清单守卫、14 项变异回归、parity、35 项工具测试、仓库四类 lint、文档预算、7 条适配器守卫、部署守卫与全部 Python/Node 测试全绿。

代价与风险：

- 每跨一个次版本（如 0.5）要在 peer 范围里追加一段 `|| ^0.5.0-...` 并把新版本加进 `SUPPORTED_RUNTIMES`。
- 10 处 Windows 补丁每轮同步都要重贴，其中 `recall_short_benchmark.js` 的 `split(/\r?\n/)` 落在 `skills/` 里，
  会被上游覆盖后随 vendored 分发；上游若改同几行需要手工对账。
- 本机验证依赖 `/tmp/pyshim` 两个垫片与 `PYTHONUTF8=1`，属于环境事实、不在仓库内；换机器要重建。
- 兼容性结论基于宿主安装包源码 + `evaluatePluginCompatibility` 实测 + 守卫/测试；虽已见 `oh_story_probe` 报告
  0.2.12 在册 8 工具，但工具行为尚未在真实书目录上做端到端冒烟。
