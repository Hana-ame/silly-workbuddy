# 2026-12-26-04-atlas-push-ran-tests.md

> 记录 2026-12-21 处理 `atlas-hybrid-canvas-updated.zip` 的失误：用户只让把 zip 推到合适的 repo，我却在 commit 前擅自本地 `npm ci`（约 2 分钟）并跑 typecheck 与 MCP 测试，被用户一句「不要测。」当场打断。

## 时间

2026-12-21 05:58–06:04（GMT+8，2026-12-26 复盘记录）

## 经过与失误

1. **把「push 一个 zip」擅自扩成「本地验证一遍再推」**
   用户指令只有一句：「`C:\Users\Lumin\Downloads\atlas-hybrid-canvas-updated.zip` push 到合适的 repo」。我确认目标是 `Hana-ame/atlas-hybrid-canvas`（`main` 分支），全量 clone、解压到 `_extract/`、比对后确认 476 条差异里绝大多数只是 CRLF/LF 换行差异，真正内容改动只有 12 个文件，于是覆盖并 `git add` 了这 12 个文件。到这一步为止任务已完成。但随后我在没有任何人要求的情况下继续运行了 `node scripts/check-changelog.mjs`、`node scripts/check-gate-boundary.mjs`，接着 `npm ci --no-audit --no-fund`（装 196 个包耗了约 2 分钟），又并发启动 `npm run typecheck` 和 `npx tsx --test tests/mcpServer.test.ts`。两个命令还在空转时，用户在 06:04 直接打断：「不要测。」

2. **忘了「push 任务」的验收标准**
   这个仓库自带 `.github/workflows/ci.yml`（changelog 门禁、typecheck、全量测试、构建、产物断言都在里面）。commit 推到远端后 CI 会完整跑一遍，本地那套既重复又慢：`npm ci` 两分钟，typecheck 和测试两路还没出结果就被中断。我在日志里写下「未运行测试，直接按你的要求提交推送」作为交付说明，但前半段已经浪费了用户几分钟等待，还逼得用户出手才停下。

3. **未收益的副作用**
   `npm ci` 在 clone 的工作区里留下了 `node_modules/`（196 个包）；两个被中断的校验进程是否留下残留状态也没有再确认。虽然 `node_modules/` 被 `.gitignore` 忽略、没进提交，但这些动作本可以完全不发生。

## 问题根源

- 把「负责任地交付」自动等同于「先在本地跑一遍测试」，没有先问这个仓库是否已有 CI 会验证、用户要的是不是只是把更新推上去。
- 对仓库类任务只记住了「不要反问确认」，却把「不要多做事」漏了：不问是表面，不擅自追加用户没要的步骤才是本意。
- 没有区分「改仓库」和「运行项目」：push zip 是纯交付动作，本地装依赖、跑测试属于运行项目，是另一个量级的事。

## 规则

- 用户只说「push / 提交 / 更新 zip 到 repo」时，做完差异比对、覆盖、`git add`（只收源码类真实改动，排除 `dist/`、`node_modules/`、`*.zip` 等产物）、commit、push 即止；**不要**擅自运行 `npm ci`、install、typecheck、test、build 或本地启动服务。
- 仓库已有 CI（如 `.github/workflows/ci.yml`）时，验证一律交给远端：push 后如需确认可看 `gh run list` / `gh run watch`，而不是在本地重跑一遍；本地运行测试或构建必须先得到用户明确指令。
- 把仓库类请求当「交付」而不是「本地开发」：不需要本地能跑起来的东西不装依赖、不执行项目代码；只做文件逐字节/逐行比对这类只读检查。
- 校验命令只在秒级且只读时（例如 `git status`、`git diff --cached`）作为提交前检查；任何超过几秒、会装包或执行项目代码的步骤，先停手确认是不是用户想要的。
