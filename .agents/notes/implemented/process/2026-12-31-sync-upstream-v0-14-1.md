# Agent Note: 同步上游 v0.14.1（题材包收官批与百章升阶桥段）并发布插件 0.2.13

Status: implemented

对应任务：2026-12-31，作者要求「仓库中的源头 oh-story-claudecode 有更新了，帮我同步到插件。」
上一轮停在 `origin/main` 的 `1997a66`（`v0.14.0` 之后，插件 0.2.12，DSH 0.4.0-rc.1），见
[2026-12-28-sync-upstream-post-v0-14-0-and-dsh-0-4-0-rc-1.md](2026-12-28-sync-upstream-post-v0-14-0-and-dsh-0-4-0-rc-1.md)。

## Problem

上游 `1997a66..21c5048` 推进了 6 个提交（`v0.14.1`，2026-12-29 发行）：

1. `aee4a9d` 长篇题材包收官批 12 份（L05/L14/L22/L24/L27/L28/L29/L30/L31/L33/L34/L37）；
   `fa3226f` / `558cf53` / `21c5048` 给都市高武异能、历史架空权谋、女频年代军婚补第 51–100 章升阶桥段，
   并精修传统玄幻仙侠、古言宅斗重生百章标杆；
2. `31cd891` release 0.14.1（`skills/story/VERSION`、各端 plugin/marketplace 清单、CHANGELOG、`scripts/doc-budget.json`）；
3. `1ac122d` 修 ClawHub 的 `story` 配套技能说明改指当前版本（`story` 1.0.92，`story-long-write` 1.2.50 /
   `story-setup` 1.2.54 / `story-short-write` 1.2.63）。

`scripts/current-contract.json` 未变（`setup_skill_version: 1.3.19` / `agents_version: 51` / `progress_schema_version: 2`）。
全量差异 43 个文件全部为修改（+609/−607）：34 份题材包 reference 副本（`story-long-write/references/genre-styles/`
与 `story-setup/references/agent-references/genre-styles/` 各 17）、`skills/story/VERSION`、CHANGELOG、
`scripts/doc-budget.json`、`.clawhub/publish.json`、`.claude-plugin/{marketplace,plugin}.json`、
`.zcode-plugin/plugin.json`、`marketplace.json`、`reasonix-plugin.json`。无新增/删除文件，不碰本地 Windows 平台补丁的 10 个文件。

## Decision

1. **按 1997a66..origin/main 的变更清单 checkout 白名单文件**（等价白名单 15 项全量同步的结果，
   但没有动 10 个平台补丁文件）。`git -c core.quotePath=false diff --name-only -z 1997a66 origin/main |
   xargs -0 git checkout origin/main --`，共 43 个文件。
2. **重新 vendored：** `node packages/dsh-plugin/scripts/sync-skills.mjs` → 355 个文件已就位，
   `check-parity.mjs` → 355 个文件逐字节相同。
3. **插件版本 0.2.12 → 0.2.13：** `packages/dsh-plugin/package.json`、`lib/index.js`（VERSION + 头注）、
   `README.md`（状态行、v0.2.13 段、tgz 示例、收尾全绿行）。**DSH 兼容范围与执行链不变**
   （peer `^0.2.0-rc.2 || ^0.3.0-rc.2 || ^0.4.0-rc.1`，7 个基线；本轮未收到 DSH 版本更新要求，
   宿主契约无变化）。
4. **验收（2026-12-31，本机 Windows）：** 插件 `check-manifest.mjs` 通过、`test-manifest-guard.mjs` 14 项 0 失败、
   `check-parity.mjs` 355 一致、`test-tools.mjs` 35 项 0 失败；根级 `python scripts/lint-repo.py` → PASS；
   `node scripts/check-doc-budget.mjs` 通过；`python scripts/check-plugin-packaging.py` →
   `plugin packaging OK: oh-story 0.14.1 (14 skills)`；7 条适配器守卫（claude / codex / antigravity / opencode /
   openclaw / zcode / reasonix）与 `check-story-setup-deployment.sh` 全过（需临时 `/tmp/pyshim` 的 `python3`、`chmod`
   垫片与 `PYTHONUTF8=1`，环境事实不入库）；`test-doc-budget.py` 18 项 OK、`test-shared-references.py` PASS。
5. **未提交的既有改动不动：** `docs/research/dsh-0.2.1-plugin-contract-delta.md` 保持未暂存原状。

## Alternatives considered

- **只更新 `packages/dsh-plugin/skills` 不更新根级白名单文件。** 最强理由：范围最小。
  为何不用：根级 `skills/` 是唯一源头，不更新会让下一轮 parity 前就要先追平，而且 CHANGELOG / publish.json /
  plugin 清单的版本 0.14.0 会与 `VERSION=0.14.1` 不一致。
- **把插件版本停留在 0.2.12。** 最强理由：功能代码（lib/）一行未改，只是内容刷新。
  为何不用：vendored skills 内容和上游版本号（0.14.1）变了，按前几轮惯例每次同步都递增插件修订号，
  用户与 profile 能据此判断已装载的是含 0.14.1 题材包的那份。

## Consequences

收益：

- 上游 v0.14.1 的 6 个提交全部落地：长篇题材包收官批 12 份、3 份题材包第 51–100 章升阶桥段、
  2 份百章标杆精修、ClawHub `story` 安装说明修正；随包 skills 仍与上游 **355 个文件逐字节相同**。
- 插件 0.2.13 通过清单守卫、14 项变异回归、parity、35 项工具测试、lint、预算、打包检查、7 条适配器守卫与部署守卫。

代价与风险：

- 题材包是写作产品文档，本轮无行为代码改动；8 个工具的执行链与上轮相同，未重跑全部 Python/Node 测试套
  （只跑了 doc-budget 与 shared-references 两条相关测试）。
- 10 处 Windows 平台补丁本轮未被触发（上游没改这些文件），但下轮同步仍要按上一轮笔记的清单重贴。
