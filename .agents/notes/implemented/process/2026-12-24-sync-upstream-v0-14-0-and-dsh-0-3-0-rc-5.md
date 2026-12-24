# Agent Note: 同步上游 v0.14.0 并把插件兼容基线扩到 DSH 0.3.0-rc.5（插件 0.2.11）

Status: implemented

对应任务：2026-12-24，作者要求「仓库中的源头 oh-story-claudecode 有更新了，帮我同步到插件。DSH 有版本更新，同时帮我把插件进行兼容性更新。」
上一轮停在 `origin/main` 的 `6eae52d`（`v0.13.2` 之后的 3 个提交，插件 0.2.10，DSH 0.3.0-rc.2），见
[2026-12-15-sync-upstream-post-v0-13-2-and-dsh-0-3-0-rc-2.md](2026-12-15-sync-upstream-post-v0-13-2-and-dsh-0-3-0-rc-2.md)。

## Problem

1. **上游在 `6eae52d` 之后又推进了 22 个提交（`6eae52d..origin/main` = `808b521`，2026-12-24）。**
   `v0.13.3` / `v0.13.4` / `v0.13.5` / `v0.14.0` 四个发行提交；`skills/story/VERSION` = `0.14.0`；
   `scripts/current-contract.json` 为 `setup_skill_version: 1.3.19`、`agents_version: 51`、
   `progress_schema_version: 2`。`6eae52d..origin/main` 共 304 个文件 +12873/−10371（32 A / 10 D / 260 M / 2 R083）。
2. **v0.14.0 改了仓库名。** GitHub 仓库从 `zenstory-ai/oh-story-claudecode` 更名为 `zenstory-ai/oh-story`，
   安装命令改为 `npx skills add zenstory-ai/oh-story -y -g`，源码包名改为 `oh-story-0.14.0.tar.gz`；
   skill 名、插件名 `oh-story`、ClawHub 名不变，`update-check` 跟随 GitHub 301 更新为规范地址。
3. **题材包 v2 + 代码按篇幅物理拆离。** 长篇 `genre-styles/` 现 38 份、短篇 24 份（共 62 份）全部按实证重写并清洗，
   删除「常见毒点 / 劝退点」小节；`story-review` 与 `story-deslop` 解耦（评审只诊、去味默认改稿）；
   `check-ai-patterns.js` 拆出 `ai-patterns-long.js` / `ai-patterns-short.js` 两个配置并新增
   `--mode=auto|long|short`；dashboard 改版并增加 SSE 实时重载。
4. **DSH 本机已升到 `0.3.0-rc.5`。** 上一轮兼容基线只到 `0.3.0-rc.2`；需要确认 0.3.0-rc.3 ~ rc.5 是否引了
   新的插件升级条目或 API 变化，并让清单守卫覆盖到本机版本。

## Decision

1. **仍走白名单同步到 `origin/main`（`808b521`），不 merge。** 白名单 15 项不变（含 `docs` 与 `tests`）。
   `git checkout origin/main -- $WL` 后按上游树与本地文件的差集删除 12 个残留，另保留 7 份 fork 独有文档
   （`docs/agents/*` 3 份、`docs/research/*` 3 份、`docs/bug-reports/*` 1 份，不在上游树中，白名单差集删除时
   必须排除）。`git diff --cached HEAD` 计 299 个文件 +12529/−10476（24 A / 10 D / 263 M / 2 R083）。
   再次 `sync-skills` → **355 个文件已就位**，`check-parity` → **355 个文件逐字节相同**。
2. **兼容性只扩基线，不改 peer 范围与执行链：**
   - `packages/dsh-plugin/scripts/check-manifest.mjs`：`SUPPORTED_RUNTIMES` 加 `"0.3.0-rc.5"`（现 6 个基线：
     `0.2.0-rc.2` / `0.2.1-rc.2` / `0.2.1-rc.5` / `0.2.2-rc.5` / `0.3.0-rc.2` / `0.3.0-rc.5`）。
   - `packages/dsh-plugin/package.json`：`version` 0.2.10 → 0.2.11；`peerDependencies` 仍
     `^0.2.0-rc.2 || ^0.3.0-rc.2`（caret 覆盖整个 0.3.0 预发布线到 `<0.4.0-0`，includesPrerelease 下
     `0.3.0-rc.5` 已满足，无需改）；`engines.node` 仍 `^24.22.3 || >=26.13.1`（与宿主 Node 要求一致）。
   - `packages/dsh-plugin/lib/index.js`：`VERSION = "0.2.11"`，头注加 0.2.11 一行。
   - `packages/dsh-plugin/README.md`：状态行 v0.2.11、新增 v0.2.11 兼容说明段、tgz 名 0.2.11、
     DSH 行 / 实测环境行 / parity 文件数 355 / 「v0.2.11 收尾时全绿」同步。
3. **DSH 0.3.0-rc.5 契约核对结论：** 宿主 `@deepseek-ai/dsh-desktop-runtime` 包版本即 `0.3.0-rc.5`
   （从 `app.asar` 内 `dsh/package.json` 读到；app.asar 是文件，需用 Electron-as-Node 的 `fs` 读）。
   升级指南目录最高一节仍是 `v0.3.0-rc.2`，`v0.3.0-rc.3` ~ `rc.5` **没有新的升级条目**；上一轮已按
   app.asar 源码核对 `evaluatePluginCompatibility` 对 `0.3.0-rc.2` ~ `0.3.0` 均 COMPATIBLE，
   `ctx.tools.register` / `ToolDefinition` / `ToolRunContext` / `ctx.approval.request` /
   `skill-filesystem.bundledSkillDir` / `session.header.cwd` 契约同前，因此**8 个工具执行链零改动**。
4. **上游 0.14.0 变化对 8 个工具无破坏：** 插件 `runtime/paths.js` 的 6 个脚本落点全部仍存在；
   `check-ai-patterns.js` 新增的 `--mode` 是可选参数，插件 `--check --json` 调用方式仍被接受；
   `test-tools.mjs` 35 项全过（A7 ai-patterns 改前.md 命中 7 处 / 2 review_required、A13 零副作用、
   A16 commit 完整链路、B1 Python 不可用不挡路等）。
5. **本轮 Windows 平台补丁 10 处（根级，`MM` 即相对上游工作树有本机补丁），下轮同步仍需重贴：**
   1. `scripts/check-doc-budget.mjs`：`weigh()` 读文件 `.replace(/\r\n?/g, "\n")`（CRLF 下小节锚点匹配）。
   2. `scripts/test-shared-assets.py`：`import os`；`run()` 输出反斜杠归一；`posix_exec_bits()` 探测，
      exec-bit 断言条件化，POSIX 不可用时 SKIP。
   3. `scripts/check-codex-adapter.sh`：`.agents/skills` 文本桩（内容 `../skills`）时 `DISCOVERY_ROOT="skills"`，
      `assert_file "$DISCOVERY_ROOT/$name/SKILL.md"`，生成器回归走 `$REPO_ROOT/$DISCOVERY_ROOT/...`。
   4. `scripts/check-antigravity-adapter.sh`：`ln -s` 包 `if ... else SKIP managed-agent symlink fixture ...`，
      两分支都跑生成器与断言。
   5. `scripts/check-opencode-adapter.sh`：JS heredoc 里 `symlinkSync` try/catch → `symlinkFixture = false` + SKIP。
   6. `scripts/test-antigravity-hook-merge.py`：`import os`；`if os.name != "nt":` 才断言 `0o640` 权限位。
   7. `scripts/test-antigravity-skills-deploy.py`：`symlinks_supported()` 探测，不可用则 SKIP 符号链接夹具。
   8. `scripts/test-writer-pipeline.py:896`：`report_body.replace('\\', '/')`（Windows 反斜杠路径）。
   9. `skills/story-short-write/scripts/recall_short_benchmark.js`：`extractSection` 的
      `text.split(/\r?\n/)`（唯一落在随包 skills 里的产品级补丁，会被上游覆盖；已随本轮写入 vendored 355 文件）。
   10. `tests/pipeline-analyze-write.test.mjs`：`pathToFileURL(path.join(REPO_ROOT, 'skills/story-long-write/scripts/storyctl.js')).href`
       （Windows 下 `await import(绝对路径)` 报 `ERR_UNSUPPORTED_ESM_URL_SCHEME`）。
6. **验收（本机 Windows，2026-12-24）：** `node packages/dsh-plugin/scripts/check-manifest.mjs` 全部通过；
   `test-manifest-guard.mjs` 14 项 0 失败；`check-parity.mjs` 355 个文件逐字节相同；
   `test-tools.mjs` 35 项 0 失败；根级 `python scripts/lint-repo.py` → `LINT REPO PASS: static, contracts, shared, numbering`；
   `node scripts/check-doc-budget.mjs` 通过；`python scripts/check-plugin-packaging.py` OK（oh-story 0.14.0，14 skills）；
   8 条适配器守卫（claude / codex / antigravity / opencode / zcode / reasonix / openclaw，含 4 条 JS 守卫）
   + `check-story-setup-deployment.sh`（带 `python3` 垫片）全过。
   Python 测试：test-static-check / test-current-skill-contracts / test-handoff-contracts / test-doc-budget(18) /
   test-shared-assets / test-shared-references / test-agent-permissions / test-plugin-packaging / test-publish-format /
   test-writer-pipeline(79 tests, 50.9s) / test-style-precedence / test-tracking-commit / test-storyctl /
   test-chapter-completion-lifecycle / test-author-memory-commit / test-long-analyze-runtime / test-scan-aggregate /
   test-codex-hook-merge / test-zcode-agents 全过；`test-claude-plugin-lifecycle.py` 因本机未装 `claude` CLI
   （`FileNotFoundError: [WinError 2]`，需 `CLAUDE_REAL_CHECK=1`）未跑，非 CI 默认步骤。
   Node 测试：test-ai-patterns / test-degeneration / test-outline-copy、test-story-hook-core / test-claude-hooks /
   test-codex-hooks / test-antigravity-hooks / test-zcode-hooks、test-phase2-contract / test-delivery-contract /
   test-outline-contract / test-normalize-punctuation / test-scan-runtime 通过；`test-opencode-plugin.mjs` 1/1；
   `tests/dashboard-server.test.mjs` 36（30 pass / 6 skip / 0 fail）；`tests/long-analyze-contract.test.mjs` 8/8；
   `tests/short-analyze-pipeline.test.mjs` 2/2；`tests/pipeline-analyze-write.test.mjs` 5/5。
   **未重启 DSH GUI**，实际装载待重启后由 `oh_story_probe` 的「此刻在册 8 个」确认。
7. **未提交的既有改动不动：** `docs/research/dsh-0.2.1-plugin-contract-delta.md` 开工前有一行未暂存删除，
   属于作者工作区状态，不纳入本次提交。

## Alternatives considered

- **为 0.3.0-rc.5 把 peer 改成 `^0.2.0-rc.2 || ^0.3.0-rc.2 || ^0.3.0-rc.5`。**
  最强理由：显式写出刚验证过的 rc.5，避免依赖 caret 对 0.x 预发布的推导。
  为何不用：`^0.3.0-rc.2` 本身已覆盖到 `<0.4.0-0`，宿主 `semver.satisfies("0.3.0-rc.5", "... || ^0.3.0-rc.2", {includePrerelease:true})`
  为 true，宿主 `evaluatePluginCompatibility` 判定 COMPATIBLE；多写一段只增维护面，不改行为。
- **写 `engines.dsh: ">=0.3.0-rc.5"`。**
  最强理由：直接声明对宿主版本的下限。
  为何不用：宿主看到 `engines.dsh` 会忽略 `peerDependencies`，上一轮建立的 peer 防线失效，`check-manifest.mjs` 判红。
- **为 0.3.0-rc.5 重写工具注册 / 审批调用。**
  最强理由：紧跟宿主新 API 更稳。
  为何不用：rc.3~rc.5 无升级指南条目，app.asar 源码契约未变，重写没有依据只增风险。
- **跳过 `docs` 与 `tests`，只同步 `skills/`。**
  最强理由：插件只需要 skills，范围最小。
  为何不用：白名单自 v0.13.2 起含 docs 与 tests，上游 22 个提交里有 README 链接、README 截图、
  `tests/pipeline-analyze-write.test.mjs` 等配套改动；不同步会让 README 死链与测试漂移。
- **把 `docs/research/dsh-0.2.1-plugin-contract-delta.md` 的作者改动一起提交。**
  最强理由：工作区干净。
  为何不用：这是作者开工前未暂存的删除，不属本次同步范围；保留原状。

## Consequences

收益：

- 上游 v0.14.0（含 0.13.3 / 0.13.4 / 0.13.5）22 个提交全部落地：题材包 v2 与清洗、长短篇拆离、
  `ai-patterns-long/short.js` 拆分与 `--mode`、review/deslop 解耦、dashboard 改版；
  随包 skills 与上游 **355 个文件逐字节相同**。
- 插件 0.2.11 的兼容基线覆盖到 DSH **0.3.0-rc.5**；peer 范围未变，共用同一区间兼容全部 6 个基线。
- 清单守卫、14 项变异回归、parity、35 项工具测试、仓库四类 lint、文档预算、8 条适配器守卫与部署守卫全绿。

代价与风险：

- 10 处 Windows 补丁每轮同步都要重贴，其中 `recall_short_benchmark.js` 的 `split(/\r?\n/)` 落在 `skills/` 里，
  会被上游覆盖后由 vendored 分发；上游若改同几行脚本需要手工对账。
- `SUPPORTED_RUNTIMES` 每加一个 DSH 预发布基线要手工加一行；peer 范围未变，但下一轮若 DSH 进 0.4.x
  需再扩 `|| ^0.4.0-...`。
- 兼容性结论基于宿主安装包源码与 `evaluatePluginCompatibility` 静态核对 + 守卫/测试，**尚未在重启后的
  DSH 0.3.0-rc.5 真机做装载冒烟**；重启后应跑 `oh_story_probe` 确认 8 个工具在册。
- 本机验证适配器守卫需要临时 `python3` 垫片（Windows 无真实 python3，`python3` 是应用商店占位程序）；
  垫片不在仓库内，属于本机环境事实。
