# Agent Note: 同步上游 v0.12.0–v0.13.2（跨三个版本），插件升 0.2.9

Status: implemented

对应任务：2026-12-13，作者第四次要求「仓库中的源头 oh-story-claudecode 有更新了，帮我同步到插件」。上一轮停在 v0.11.0（插件 0.2.8，2026-11-23）；本轮上游连发 v0.12.0 / v0.12.1 / v0.13.0 / v0.13.1 / **v0.13.2**（`e0b7f2d7ec55802f31f2c1a7597eac22cece936c`，2026-12-05T06:56:07Z，「题材包真语料校准、核心场面展开与多端部署减重」，`agents_version: 47` / `setup_skill_version: 1.3.15`）。

## Problem

1. **跨版本一次性落地，规模是历轮最大的一次。** `v0.11.0..v0.13.2` 共 614 个文件、+42846/−40822，白名单内 604 项（87 A / 230 D / 287 M）。删除集中在 `skills/story-setup` 91、`skills/story-long-write` 67、`docs/evidence` 23、`skills/story-short-write` 17；新增集中在 `skills/story-setup` 31、`skills/story-long-write` 29、`skills/story-short-write` 8。`skills/story/VERSION` 从 0.11.0 跳到 0.13.2，随包 skills 需要整棵重换（333 文件）。
2. **题材包语义变了。** `story-short-write/references/genre-styles/` 从 16 个收到 14 个（上游删掉「民俗怪谈」「沙雕脑洞」），`story-setup/references/agent-references/genre-prose-cards/` 整棵子树撤掉，改为单文件 + 各 skill 自带 `genre-prose-cards/`。本地有两处跨轮残留：第三轮从 v0.10.x 带进来的 2 个题材包、以及上一轮留下的 `agent-references/genre-prose-cards/`，它们会让 `lint-repo.py --only static`（broken-inline-path）、`--only shared`（UNMANAGED EXACT REFERENCE COPY）和三处测试计数（`16 !== 14`）同时报红。
3. **标点判定语义变了，插件测试的硬编码期望跟着作废。** v0.13.2 起叙述里的标准 `——` 与 `……` 不再算标点问题（`normalize-punctuation.js` 只统一非标准写法：单个 `—`、`---`、`--`、`...`），em-dash 密度改由 `check-ai-patterns.js` 管。于是 `demo/去AI味对照/改前.md` 从「8 处命中 / 3 review_required」变成「7 处 / 2 review_required」，且用它做标点夹具的 A10/A11 变成「clean」——插件测试硬编码的 8/3 与「改前.md 必有标点问题」两处前提全部失效。
4. **守卫脚本继续合并。** 新增 `scripts/_test_helpers.py`；删除 `check-python-invocation.sh`、`check-scan-runtime-policy.sh`、`generate-codex-agents.py`、`sync-opencode.py`、`test-charcount-portable.sh`、`test-scan-runtime-policy.py`。CI 现在跑 `python3 scripts/lint-repo.py`、`node scripts/check-doc-budget.mjs`、7 个 `test-*.py`、`check-story-setup-deployment.sh`、7 条适配器、scraper 语法检查；Windows/macOS 的 matrix 只跑跨平台子集（`test-writer-pipeline.py` 等只在 ubuntu 跑）。
5. **Windows 平台差异仍在，而且换了个位置。** `.agents/skills` 在本机检出是 9 字节文本桩（内容 `../skills`），两个适配器里「通过 symlink 路径调用生成器」的回归守卫直接 `Cannot find module ...\.agents\skills\story-setup\scripts\generate-codex-agents.mjs`；Python 的 `Path.write_text` 在 Windows 写 CRLF，导致 JS 侧 `split('\n')` + `/^…$/` 的标题匹配全部落空（`recall_short_benchmark.js` 的 `extractSection` 解析不到 `#### 核心场面信息展开`，`parseSceneProgression` 返回 0 条）。

## Decision

1. **仍走白名单同步，不用 merge。** 白名单 15 项不变（`skills scripts demo .claude-plugin .zcode-plugin .clawhub marketplace.json reasonix-plugin.json .github README.md README_EN.md CHANGELOG.md CONTRIBUTING.md docs tests`）；`git checkout v0.13.2 -- $WL` 后用 `git ls-tree` 与 `git ls-files` 求差集删除，显式 KEEP 7 份 fork 专属文档（`docs/agents/{domain,issue-tracker,triage-labels}.md`、`docs/research/{dsh-0.2.1-plugin-contract-delta,dsh-plugin-spec,story-script-contracts}.md`、`docs/bug-reports/2026-10-04-dsh-tool-result-pruner-orphaned-tool-use.md`）。理由与前三轮相同：fork 的 `packages/`、`.agents/` 在上游从不存在，merge 会把插件本体和全部决策笔记判成「上游已删除」。最终 87 A / 160 D / 289 M，`上游有本地缺: 0`。
2. **两处跨轮残留用「整目录重置」清掉，不用 pathspec 逐个删。** 中文与方括号路径在 MSYS 下传给 `git checkout` 会被当成 pathspec 通配符/引号问题反复失败，改为先 `rm -rf <目录>` 再 `git checkout v0.13.2 -- <目录>`：`genre-styles` 回到 14 个文件，`agent-references/genre-prose-cards` 整棵消失。清完后 `lint-repo.py` 的 static / shared 两个子检查立刻转绿，三处 `16 !== 14` 一并消失。
3. **平台补丁按「能回贴就回贴、测试皮层优先」处理。** 重贴：`check-doc-budget.mjs`（`weigh()` 里 CRLF 归一；CRLF 文件实测「小节找不到」从 24 条降到 0）、`test-shared-assets.py`（路径反斜杠归一 + POSIX 可执行位用例按能力跳过）、`check-antigravity-adapter.sh`（`ln -s` 夹具包 if/else SKIP）、`test-antigravity-hook-merge.py`（权限位断言包 `os.name != "nt"`）、`test-antigravity-skills-deploy.py`（`symlinks_supported()` 探测后跳过）、`test-opencode-plugin.mjs`（`compactText` 归一）、`check-opencode-adapter.sh`（JS heredoc 里 `fs.symlinkSync` 包 `try/catch`）。**新增 3 处**：`check-codex-adapter.sh` 与 `check-opencode-adapter.sh` 的 symlink 回归守卫加文本桩回退（`SYM_ROOT` 不是目录时退回 `$REPO_ROOT/skills` 并打印 SKIP，POSIX CI 仍走真 symlink）；`skills/story-short-write/scripts/recall_short_benchmark.js` 的 `extractSection` 改 `text.split(/\r?\n/)`（CRLF 下 `$` 不匹配行尾 `\r`，整节解析不到——这是真实产品缺陷，不是测试夹具问题）；`test-writer-pipeline.py` 的一处路径断言改成 `report_body.replace('\\', '/')`（报告里给的是本机绝对路径，POSIX 下反斜杠断言天然成立，Windows 下不成立）。
4. **插件升 0.2.9，执行链一句代码没改。** 8 个工具指向的 7 个脚本（`storyctl.js`、`wordcount_core.js`、`tracking_commit.js`、`check-ai-patterns.js`、`check-degeneration.js`、`normalize-punctuation.js`、`style-whitelist.js`）与 hook 三件套在 v0.13.2 全部仍在，`check-parity` 为 **333 个文件逐字节相同**。改动只在测试皮层：A7 期望 8/3 → 7/2，`copyBodyFile` 在 demo 副本后自补一行非标准标点（`...` 与单个 `—`），不再依赖 demo 措辞；A10/A11 因此恢复真实语义（--check 只读检出、fix 改写 1 个文件且二次 noop），doc 注释里的「8 处命中 / 7 blocking」同步改成「7 处 / 2 review_required」。
5. **版本三处一致 + 兼容基线不动。** `package.json`、`lib/index.js` 的 `VERSION` 与变更注释、`README.md` 的状态行/版本段/打包文件名四处同步到 0.2.9；peer 范围与 `SUPPORTED_RUNTIMES` 未动（本轮不需要新运行时）。
6. **README 里失效的守卫清单就地改正。** 原文写 `bash scripts/check-python-invocation.sh`，该脚本在 v0.13.2 已删，替换为现存四类：`lint-repo.py`、`check-doc-budget.mjs`、`check-plugin-packaging.py`、`check-story-setup-deployment.sh`。

## Alternatives considered

- **改用 `git merge v0.13.2`。**
  最强理由：跨 116 个提交、604 项变化，merge 是唯一能自动算准「上游删了哪些文件」的机制；差集删除已经连续三轮需要手工排除 fork 文档，白名单维护成本在涨。
  为何不用：`packages/` 与 `.agents/` 在上游从来不存在，merge 会把它们判成「上游已删除」；上一轮实测冲突面 537 个文件，默认解会抹掉插件本体与全部决策笔记。用 `-s ours` 保住它们，等于把「哪些路径属于 fork」从显式白名单换成隐式策略参数，更难审。代价（每次同步手工排除 7 份文档）写进 Consequences。

- **保留 16 个题材包，把上游删掉的「民俗怪谈」「沙雕脑洞」留住。**
  最强理由：这两个题材包是本地写作项目可能真在用的素材，删掉对已部署项目是能力损失。
  为何不用：它们不是「本地新增」，是第三轮从 v0.10.x 带进来后上游已删的残留——`git diff --diff-filter=A v0.13.2` 显示为新增正是这个原因。留着会让上游的 14 个题材包计数与三处测试（`16 !== 14`）持续冲突，且 `shared-references.json` 不登记它们。要保留作者自用素材，应该放进用户的写作项目，不是塞回 vendored skills。

- **把 A10/A11 的夹具改成用仓库里另找一个「有标点问题」的 demo 文件。**
  最强理由：不伪造夹具，直接复用上游产物，最贴近真实。
  为何不用：v0.13.2 之后 demo 里已经没有非标准标点（`——`/`……` 都转正了），再找一个等于把测试绑死在「某个 demo 文件恰好有 bug」这种脆弱前提上。自补一行非标准标点只依赖产品语义（`...`、单个 `—` 必须被统一），不依赖上游措辞。

- **跳过 `test-writer-pipeline.py`（CI 只在 ubuntu 跑它）。**
  最强理由：Windows 下它带来两处平台差异（CRLF 与反斜杠断言），收益看起来只是「让本地全绿」。
  为何不用：它跑起来才暴露出 `extractSection` 在 CRLF 文件上整节解析失败——这是真实产品缺陷（Windows 用户手改的 Markdown 完全可能是 CRLF），不是测试噪音。跳过等于把缺陷留在随包 skill 里。

- **顺手修 `check-ai-patterns.js` 里叙述 `——` 的密度阈值**（v0.13.2 把叙述破折号交给它管）。
  最强理由：标点检查不再管 `——`，如果 ai-patterns 的阈值偏松，相当于这条规则没人管。
  为何不用：这是上游的设计决定（帮助文本明确写「narration —— density is governed by check-ai-patterns.js」），阈值属于产品口径，不该在同步提交里改。已记进 Consequences 作为观察项。

## Consequences

收益：

- 上游 v0.12.0–v0.13.2 的全部内容落地：题材包真语料校准、核心场面信息展开、多端部署减重、`docs/evidence` 清理，以及 230 个被删的旧 skill 文件不再占位。
- 随包 skills 与上游 **333 个文件逐字节相同**；插件 8 个工具的执行链零改动即通过 35 项工具面测试（含 A7 新期望、A10/A11 新夹具）。
- 本地守卫全绿：`lint-repo.py`（static / contracts / shared / numbering / agent-refs）、`check-doc-budget.mjs`、7 个 `test-*.py`、部署检查、**8 条适配器/技能守卫**、5 个 Node hook 测试（core / claude / codex / zcode / antigravity）、12 个 Node/Python 运行时测试，以及插件 4 项（manifest / 14 项变异回归 / parity 333 / 35 项工具面）——0 失败。
- 平台补丁从 8 处增到 11 处，但新增的 3 处都落在「测试皮层 + 一个真实 CRLF 缺陷」，下次同步的冲突面是可控的（都集中在已知文件）。

代价与风险：

- `recall_short_benchmark.js` 的 `split(/\r?\n/)` 是与上游不同的一行改动，下次同步 `git checkout` 会覆盖掉，必须记得重贴（已列入本笔记的补丁清单）。
- 插件测试的命中数（7/2）与 demo 内容耦合，上游下一次改 `demo/去AI味对照/改前.md` 时还会再红一次；这是「用真实产物做夹具」的固有代价，缓解办法是断言只锁 `kinds` 与 exit code，不再锁绝对条数——本轮先按上游 README 锁死，留作后续简化项。
- `docs/evidence` 23 个文件随上游删除；仓库里不再有那批实测取证留档（需要时回 `git log` 取）。
- `test-writer-pipeline.py` 只在 ubuntu 的 CI 全量跑，本轮在 Windows 上手工跑通（73 项），但 CI 不会替我们盯 Windows 侧的新回归。

## 补丁清单（下次同步按此逐条核对）

1. `scripts/check-doc-budget.mjs`：`weigh()` 读文件后 `.replace(/\r\n?/g, "\n")`。
2. `scripts/test-shared-assets.py`：`run()` 输出路径按 `/` 归一；POSIX 可执行位用例按能力跳过。
3. `scripts/check-codex-adapter.sh`：symlink 回归守卫用 `$DISCOVERY_ROOT`，文本桩时退回 `skills/`。
4. `scripts/check-opencode-adapter.sh`：`SYM_ROOT` 文本桩回退 + `fs.symlinkSync` 的 `try/catch`。
5. `scripts/check-antigravity-adapter.sh`：`ln -s` 夹具 if/else SKIP。
6. `scripts/test-antigravity-hook-merge.py`：权限位断言包 `os.name != "nt"`。
7. `scripts/test-antigravity-skills-deploy.py`：`symlinks_supported()` 探测后跳过。
8. `scripts/test-opencode-plugin.mjs`：`compactText` 反斜杠归一。
9. `skills/story-short-write/scripts/recall_short_benchmark.js`：`extractSection` 用 `split(/\r?\n/)`。
10. `scripts/test-writer-pipeline.py`：绝对路径断言先 `replace('\\', '/')`。
11. `packages/dsh-plugin/scripts/test-tools.mjs`：A7 命中数与 `copyBodyFile` 的非标准标点补充（插件侧，不随上游）。
