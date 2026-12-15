# Agent Note: 同步上游 v0.13.2 之后的 3 个提交并把插件兼容到 DSH 0.3.0-rc.2（插件 0.2.10）

Status: implemented

对应任务：2026-12-15，作者要求「仓库中的源头 oh-story-claudecode 有更新了，帮我同步到插件。DSH 有版本更新，同时帮我把插件进行兼容性更新。」
上一轮停在 v0.13.2（插件 0.2.9，2026-12-13，见 [2026-12-13-sync-upstream-v0-13-2.md](2026-12-13-sync-upstream-v0-13-2.md)）。

## Problem

1. **上游 v0.13.2 之后又有 3 个提交，但没有新 tag。** `origin/main` 到 `6eae52d`（`305561a` 改 README、
   `dd5c68c` 补平静比喻腔检测、`6eae52d` 题材包扩容至 62 份），`v0.13.2..origin/main` 共 116 个文件
   +6054/−257，其中 `skills/` 105 个文件 +5588/−169（42 A / 33 D / 63 M），`skills/story/VERSION` 仍是 0.13.2，
   `agents_version: 47` / `setup_skill_version: 1.3.15` 未再变。
2. **题材包目录改名重建。** 长篇的 `skills/story-long-write/references/genre-prose-cards/`（33 份）随上游删除，
   改为 `references/genre-styles/`（38 份）；`story-setup/references/agent-references/genre-prose-cards/` 也改成
   `genre-styles/`（38 份）；短篇 `story-short-write/references/genre-styles/` 从 14 份增到 24 份。
   合计 62 份（38 长篇 + 24 短篇）。旧目录若残留，`lint-repo.py` 的 shared/static 与随包副本都会报红。
3. **DSH 升到 0.3.0-rc.2 后插件会整包被跳过。** 插件 `peerDependencies["@deepseek-ai/dsh-skill-filesystem"]`
   还是 `^0.2.0-rc.2`——按 semver 规则（含预发布）它只覆盖 `0.2.x`。宿主 `dsh-app-boot/lib/index.js` 的
   `unmetRequirements` 遇到不满足的 peer 就返回要求清单，`evaluatePluginCompatibility` 据此把整个 bundle 放进
   skipped；此时 npm 安装、parity、工具测试全绿，插件却「像没装过」。`engines.node ">=24.0.0"` 也落后于宿主
   新要求（Node 24.x 线 ≥ 24.22.3，或 ≥ 26.13.1）。
4. **0.3.0 的 API 面是否还兼容需要核对**，不能只改版本号：`ctx.tools.register` 的入参/返回值、`ToolRunContext`、
   `ctx.approval.request`、`ctx.inject(["skills"], …)` + `dsh-skill-filesystem` 的配置键、`session.header.cwd`。

## Decision

1. **仍走白名单同步到 `origin/main`（`6eae52d`），不 merge。** 白名单 15 项不变（含 `docs` 与 `tests`）。
   `git checkout origin/main -- $WL` 后按 `git ls-tree` / `git ls-files` 求差集删除 33 个旧 `genre-prose-cards` 文件，
   并清掉 2 个 fork 残留 `demo/短篇-曾将爱意私藏.txt`、`demo/长篇-让你管账号，你高燃混剪炸全网.txt`（上游已无）。
   `skills/` 最终 42 A / 33 D / 63 M；再次 `sync-skills` 后 `check-parity` 报 **342 个文件逐字节相同**。
2. **兼容性改法（三处 + 守卫基线）：**
   - `packages/dsh-plugin/package.json`：`peerDependencies` 改 `^0.2.0-rc.2 || ^0.3.0-rc.2`；
     `engines.node` 改 `^24.22.3 || >=26.13.1`；`version` 0.2.9 → 0.2.10。
   - `lib/index.js`：`VERSION = "0.2.10"`，头注加 0.2.10 一行；README 状态行加 v0.2.10 段，DSH 行 / Node 行 /
     tgz 文件名 / parity 文件数 / 实测环境行一并更新。
   - `scripts/check-manifest.mjs`：`SUPPORTED_RUNTIMES` 加 `"0.3.0-rc.2"`（头注同步）。原来的 `^0.2.0-rc.2`
     在 0.2.x 四个基线与 0.3.0 上都仍匹配，两个范围用 `||` 并联同时覆盖 5 个基线；不写 `engines.dsh`。
3. **变异回归测试不再写死历史基线。** `scripts/test-manifest-guard.mjs` 事故 12 原来把 peer「还原」成硬编码的
   `^0.2.0-rc.2`，基线加入 0.3.0 后该用例必然变红——改为从真实 `package.json` 读取 `REAL_PEER_RANGE` 再还原，
   以后再扩基线不需要再改这行。
4. **宿主 0.3.0-rc.2 契约逐项核对，执行链零改动。**
   - 直接 `require(".../dsh-app-boot")` 调 `evaluatePluginCompatibility(pluginManifest, {}, "0.3.0-rc.2")` → `undefined`
     （兼容，无 unmet requirements）；用宿主自带 `semver.satisfies(v, "^0.2.0-rc.2 || ^0.3.0-rc.2", {includePrerelease:true})`
     复核 5 个基线全 `true`、`0.4.0-rc.1` 与 `0.1.9` 为 `false`，与守卫内置解析器结果一致。
   - `unmetRequirements` 规则未变（有 `engines.dsh` 只看它；否则逐个检查 `@deepseek-ai/dsh*` peer）。
   - `dsh-tools`：`register(tool)` 仍接收 `ToolDefinition` 并返回 disposer；`output {schema, render}` 与
     `execute(args, exec)` 仍是硬要求，`ToolRunContext` 的 `agent` / `signal` 仍在；`dsh-tools` 的 `ToolDefinition`
     形状与插件手写定义一致。
   - `dsh-user-approval`：`async request(req)` 仍在（内部要求 turn 已开启），`ApprovalRequestEvent` 仍带
     `agent / toolName / callId / reason / signal`。
   - `dsh-skill/lib/index.js`：`SkillRegistry extends Service` `super(ctx, "skills")` → `ctx.inject(["skills"], …)` 有效；
     `dsh-skill-filesystem` 的 Config 仍有 `providerName`、`includeDefaultRoots`、`bundledSkillDir`。
   - `Agent.session.header.cwd` 仍在（`dsh-session`）。
5. **验收（本机 Windows，2026-12-15）：** `node scripts/check-manifest.mjs` 全部通过（5 个基线）；
   `test-manifest-guard.mjs` 14 项 0 失败；`check-parity.mjs` 342 个文件逐字节相同；`test-tools.mjs` 35 项 0 失败；
   根级 `python scripts/lint-repo.py` PASS（static / contracts / shared / numbering）、`node scripts/check-doc-budget.mjs`
   通过、`python scripts/check-plugin-packaging.py` OK（oh-story 0.13.2，14 skills）；7 条适配器守卫 +
   `check-story-setup-deployment.sh` 全过（需要 `python3` 垫片，见下）。**未重启 DSH GUI**，实际装载待重启后由
   `oh_story_probe` 的「此刻在册 8 个」确认。
6. **本地 Windows 平台补丁 10 处全部重贴**（清单与上一轮相同，逐条见
   [2026-12-13-sync-upstream-v0-13-2.md](2026-12-13-sync-upstream-v0-13-2.md) 的「补丁清单」第 1–10 条；
   本轮 `git diff origin/main` 可见的根级差异正是这 10 个文件）。`recall_short_benchmark.js` 的
   `split(/\r?\n/)` 是唯一落在随包 skills 里的产品级补丁，下次同步同样会被覆盖。
7. **未提交的既有改动不动：** `docs/research/dsh-0.2.1-plugin-contract-delta.md` 在开工前就有一行未暂存删除
   （表格里删掉 `dsh-our-free-model` 那一行），属于作者工作区状态，不纳入本次提交。

## Alternatives considered

- **写 `engines.dsh: ">=0.3.0-rc.2"` 来适配。**
  最强理由：一行字段就能精确表达当前支持的宿主范围，不用维护 OR 的 caret 范围。
  为何不用：宿主看到 `engines.dsh` 就完全忽略 `peerDependencies`，0.2.1 事故的防线（peer 是范围）会失效，
  而且 `check-manifest.mjs` 会直接判红。README 已把「不写 engines.dsh」写成规则。
- **只加版本豁免（`dsh plugin` 的 exempt），不改 peer 范围。**
  最强理由：不动包内容即可让本机 0.3.0-rc.2 装载，最快。
  为何不用：豁免只对精确 `name@version` + 精确运行时生效，插件每次发版、DSH 每次升级都不继承，是隐性状态；
  发出去的包在别人机器上依旧被跳过。同行规则明确拒绝用豁免代替范围。
- **把 peer 写成 `>=0.2.0-rc.2 <0.4.0`。**
  最强理由：不用想 caret 对 0.x 的锁 minor 规则。
  为何不用：守卫支持的子集里空格串联可行，但 `^0.2.0-rc.2 || ^0.3.0-rc.2` 沿用本包既有写法且与 npm 语义一致，
  两个区间也明确标出「只承诺 0.2.x 与 0.3.x」；与守卫内置解析器、宿主 semver 双向核对通过。
- **为 0.3.0 重写工具注册（改用 `defineTool` / 新字段）。**
  最强理由：紧跟宿主新 API 看起来更安全。
  为何不用：源码核对显示手写 `ToolDefinition` 仍是合法入参、`output` 与 `execute` 形状未变、`register` 仍返回
  disposer；无依据的重写只增加风险。升级后真机用 `oh_story_probe` 复核即可。
- **在事故 12 里把新 peer 范围也写死。**
  最强理由：测试更显式。
  为何不用：这个用例测的是「还原后复绿」，不是「当前声明恰好等于某串文本」；写死会让每次加兼容基线都多一处机械改动，
  也曾在本次直接导致测试与基线冲突。改为读真实 manifest 后才测得住守卫本身。

## Consequences

收益：

- 上游 3 个提交全部落地：题材包 62 份（38 长篇 + 24 短篇）与路由对齐、平静比喻腔检测、README 改写；
  随包 skills 与上游 **342 个文件逐字节相同**。
- 插件在 DSH 0.3.0-rc.2 上重新具备可装载性（宿主自身兼容函数直接返回兼容），0.2.0-rc.2 ~ 0.2.2-rc.5 四个
  旧基线仍被同一范围覆盖；`engines.node` 与宿主 Node 要求一致。
- 清单守卫、14 项变异回归、parity、35 项工具测试、仓库四类守卫与 8 条适配器/部署守卫全绿。

代价与风险：

- `peer` 范围与 `SUPPORTED_RUNTIMES` 每次 DSH 升 minor/预发布都要手工扩一次（本轮 `^0.2.0-rc.2` 原本不覆盖 0.3，
  这正是问题 3 的根因）；`engines.node` 也需与宿主升级保持同步。
- 兼容性结论来自宿主源码 + 宿主 `evaluatePluginCompatibility` 函数 + 守卫/测试，**尚未在重启后的真机上做
  装载冒烟**；宿主若在 0.3.0 后续 rc 调整 `ctx.inject` / `skill-filesystem` 行为，本轮的静态核对不会自动发现。
- 10 处 Windows 补丁仍需每轮重贴，其中 `recall_short_benchmark.js` 在 `skills/` 内，会被上游覆盖。
- 本机验证 7 条适配器守卫时 `python3` 不可用（Windows 应用商店占位程序 / exit 9009），本轮用临时 `python3` 垫片
  指向 `python` 后才全绿；垫片不在仓库内，属于本机环境事实。
