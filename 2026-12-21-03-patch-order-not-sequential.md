# 2026-12-21-03-patch-order-not-sequential.md

> 记录 2026-12-21 给 `arithmetic-tensor-geometry` 应用多份补丁时的失误：没有按补丁文件的时间顺序应用，15:46 的 `appendix-a5-hardware-veto.patch` 因与先应用的 17:08 补丁冲突被搁置，等 17:08 和 19:16 的都推完了才回头补，是被用户追问「patch都按顺序patch了吗」才验证顺序的。

## 时间

2026-12-21 17:10–20:45（GMT+8，2026-12-26 复盘记录）

## 经过与失误

1. **先挑不冲突的应用，把更早的冲突补丁搁在一边**
   仓库当时 `main` 是 `7794cfc`。Downloads 里 +24 应用了三份属于该仓库的补丁：
   - `appendix-a5-hardware-veto.patch`（15:46，103 KB 级别改动：ch16 新增 `existing-tools-and-veto` 小节）
   - `fix-mathjax-errors.patch`（17:08，修 ch00a/ch05a/ch08b/ch08c/ch16 的 TeX 转义 + components.py 的 `Sha` 宏）
   - `atg-fix-and-dependency-map.patch`（19:16，ch08c 新增图 34 依赖全景 + figures.py 的 `fig_atg_dependency_map`）
   我先应用了 17:08 的 mathjax 补丁（提交 `e6113d0`），随后检查 15:46 那份时发现它在 `ch16.py`、`build-manifest.md` 上与当前基线冲突，就只在旁注里写了一句「之前未应用，可能冲突，本次未处理」，跳过它去应用 19:16 的补丁（`f105c05`）。15:46 的补丁是时间上最早的一份，却成了最后才做的一份。

2. **进程里没有把「被搁置」当阻塞**
   跳过 15:46 补丁的时候，没有当场用 `--3way` 合并掉，也没有明确标成待办；直到 20:38 用户问「patch都patch了吗」，我才重新读该补丁、用 `git apply --3way --exclude='docs/*'` 合入、重建 ch16 页面与 manifest（`ec54f43`）。其实它和 mathjax 补丁的「冲突」只是上下文行变了，三方合并零冲突。

3. **用户再问「patch都按顺序patch了吗给我汇报：yes」才去验证**
   我这时才在 `7794cfc` 上开临时 worktree，按时间顺序 `appendix → mathjax → atg-fix` 重放 `--include='src/*'`（每步 `git apply` 后先 `git add -A`），最后 `diff -rq --strip-trailing-cr` 对比当前 `src/`，确认无差异后才敢回答 yes。也就是说「按顺序重放验证」本来一开始就可以做，做了就不用事后补。

4. **过程中还混着无效劳动**：另外两份 patch 其实与该仓库无关（12-20 的 `arithmetic-tensor-geometry-fixes.patch` 内容早已在历史快照里；12-12 的 `fix-markdown-image-lightbox.patch` 改的是 `apps/frontend/.../MarkdownHtml.svelte`，是另一个仓库），也是花了几轮 grep 确认的。

## 问题根源

- 没有先按 mtime 把所有补丁排序再动手，而是「看到哪份能用就先上哪份」，结果做成了倒序回溯。
- 把「冲突 / 跳过」当成可以事后想起来的事，没有记成显式待办，也没在当轮汇报里把它摆在明面。
- 汇报「全部应用」时没说明实际应用顺序与时间顺序不一致，用户不追问就不会自己验。

## 规则

- 同一仓库有多份 patch 时，先 `ls -lt` 按文件时间升序排好，再逐份 `git apply`（冲突用 `--3way`）；遇到冲突当场处理或明确声明「阻塞在 X，暂不前进」，不得跳过它去应用后面的补丁再回头补。
- 汇报补丁状态用「文件时间 → 提交 SHA → 一句话改动」对照表；实际应用顺序与时间顺序不同时必须主动写明，并在临时 worktree 里按时间顺序重放到最小可比范围（`src/` 等），确认与最终 `main` 无差异后再写「全部应用」。
- 判断一份 patch 是否「已应用 / 不属于本仓库」用具体证据（关键标记点 grep、文件路径是否存在于本仓库），不要靠印象。
