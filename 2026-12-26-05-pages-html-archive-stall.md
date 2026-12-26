# 2026-12-26-05-pages-html-archive-stall.md

> 记录 2026-12-21 凌晨的一次任务中断：用户要求把 Downloads 的 HTML 推到 `hana-ame.github.io` 然后删除这些 HTML，我只 clone 了仓库、翻了几下目录就停住，既没有 push 也没有删除，连一句回复都没留下；同一天傍晚另一轮会话才把这批页面归档完。

## 时间

2026-12-21 03:43（GMT+8，任务开始后即中断；2026-12-26 13:45 复盘记录）

## 经过与失误

1. **收到明确的两步指令，却只做了前置检查就中止**
   2026-12-21 03:43 用户要求「push 到 hana-ame.github.io 然后删除这些 html」。我先 clone 了 `Hana-ame/hana-ame.github.io`（含 209 篇 `html/` 页面，连同 `.git` 约 210 MB）到工作区 `pages/`，接着列了 `html/` 目录、读了 `.archive-manifest.json` 和 `index.html`、在 `html/` 里 grep 了相关标题、看了最近几条 git log。之后这一轮就再没有任何输出：没有决定文件放哪、没有改名归档、没有更新 `html/index.html`、没有 commit/push，也没有删除 Downloads 里的 HTML，更没有告知用户「还没开始做」。用户直到 12-26 13:45 回到这个会话，只留下一句「记录到 silly workbuddy 这个 repo」。

2. **把一个「归档 + 删除」任务做成只有只读勘察**
   `html/` 下已有 209 篇按语义命名的 kebab-case 页面，`html/index.html` 是索引，最近提交已给出成熟套路：把 Downloads 的原始文件名改成语义 slug 放进 `html/`、在索引里加行、更新计数、commit、push，再清理源文件。我读完这些信息后没有形成映射清单、没有动手复制，只是在会话里来回看文件列表和 log。`.archive-manifest.json` 里 `count` 仍写着 36（实际已 209 篇），明显过期，我也没有判断出应以 `git ls-files html/` 为准。

3. **同一天傍晚的会话证明这活并不难**
   17:10 前后另一轮先只归档了 `1m_eco_6.html` 一篇（另见 `2026-12-21-02-html-archive-only-one-file.md`），被用户指出「我有很多html文件，不止这一个」后，一次扫描归档了「Downloads 中剩余 25 篇 HTML」（提交 `8b14ca9`，17:50），其中就包含本次 03:43 未处理的 11 篇：`noita.html`→`noita-eye-puzzle-algorithm-lab.html`、`3d (1).html`→`hakimi-cyber-culture-museum-3d-tour.html`、`code_artifact (1).html`→`hakimi-honey-water-cyber-drift.html`、`code_artifact.html`→`neuron-interpretability-to-compute-in-memory-notes.html`、`codex_blender_ai_skills (1).html`→`codex-blender-ai-modeling-skills-handbook.html`、`nvidia_gpu (2).html`→`nvidia-gpu-lineup-vram-flops-comparison.html`、`3d.html`→`limestone-castle-medieval-3d-tour.html`、`1958_3d.html`→`hongchang-1958-industrial-site-3d-tour.html`、`2026_looped_transformer*.html`→`2026-looped-transformer-brain-like-evolution.html`、`token_embedding_dna.html`→`dirty-token-embedding-dna-lineage.html`、`mla_q_k.html`→`mla-why-no-explicit-q-k-decompress.html`；`paper_1_paper_2.html` 按此前「Paper 1/2 工作台系列不归档」的决定保留在 Downloads（相关索引清理见提交 `90231c0`，12-21 04:00）。核心工作只是「读标题→定 slug→复制→更新索引→提交→删除」，一轮就能做完。

## 问题根源

- 只读勘察没有出口：收集了足够信息（目录结构、索引格式、历史提交模式）之后没有切换到执行，也没有阶段性给用户一句「已 clone，接下来按 slug 归档」。
- 多步任务没有拆成可勾销的清单（映射 / 复制 / 索引 / 提交 / 推送 / 删除 / 清理），上下文耗尽或会话被截断后整轮零产出，连失败都不算。
- 对过期元数据（`.archive-manifest.json` 的 `count: 36`）没有质疑和校正，仍在无关材料上花读取轮次。
- 没有把上一轮已经确认过的 13 个文件列表直接当作输入生成映射，而是每次现场重新 regex 搜索标题。

## 规则

- 收到明确的多步指令（「push 到 X 然后删除这些」）时，先写出文件映射表和步骤清单，再立即执行复制、索引更新、提交与推送；禁止只做 clone / ls / grep / cat 多轮只读勘察而没有写操作就结束整轮。
- 归档任务的输入以用户点名的那批文件为准，先一次性提取 `title`→候选 slug 并生成映射，再按内容哈希去重，不靠临时 grep 反复找。
- 仓库里过期的 manifest / count 不可作为现状依据，以 `git ls-files` 或实际目录统计为准。
- 会话若因上下文、超时或工具中断而停止，必须留下明确状态（哪些做了、哪些没做）；不得让用户面对一个从未回复过的空会话。
- 「归档 + 删除源文件」类请求，删除 Downloads 前先确认远端已有对应文件；不能先删后推。
