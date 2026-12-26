# 2026-12-26-13-zip-diff-direction-and-https-push.md

> 记录 12-15 新 zip 落地中的两处低级错误：把 `diff zip local` 的 `<` / `>` 方向标反，一度把纯增量功能包误判成「回退包」，多花三轮才纠正；以及明知 HTTPS 会触发 credential 弹窗、记忆里已写明 push 走 SSH，仍先按默认 HTTPS 推送失败一次。

## 时间

2026-12-15 11:08–11:12（GMT+8）

## 背景

新 zip `atlas-workshop-suite-fixed-all.zip`（与 12-14 同名的新包）。版本号与本地 HEAD 一致，changelog 无新增文件，需要逐文件归一化 blob 比对确定实际差异。用户明确要求「不改未点名内容、改完直接 commit + push、验证交 GitHub Actions」。

## 经过与失误

1. **diff 方向标签标反，险些错误定性整包**
   逐文件比对得出 canvas 有 1 新增 + 5 改动，其余四仓无差异。随后用 `diff "/tmp/newzip/.../$f" "repo/$f" | grep -c '^>'` 统计增删行，却把 `^>` 标成「zip新增」、`^<` 标成「本地独有」，与 `diff A B` 的实际语义完全相反（`<` 才是 A 即 zip 独有，`>` 是 B 即本地独有）。
   按错误标签读 changelog diff（`73,74d72` 加 `<` 的悬停高亮描述）与各行数对比，一度把包解读成「zip 删掉了本地已有的悬停高亮功能、属于回退」。随后重新分方向核对，才发现真实情况是 zip 新增 `computeNodeHoverHighlight` / `getNodeHoverRole` / `hoverHighlighted` / `hoverDimmed` 与 `tests/hoverHighlight.test.ts`（86 行），本地那十来行旧视觉实现被新逻辑吸收，是纯增量。前后多耗了三轮核对才敢覆盖。

2. **已知 HTTPS 凭据会弹窗，仍先试 HTTPS push**
   覆盖 6 个文件并提交 `3e8c7b2`（身份 `agent`）后，直接执行 `git push origin main`，触发认证弹窗并报 `fatal: User cancelled dialog. fatal: could not read Username for 'https://github.com': terminal prompts disabled`。而 MEMORY.md 与仓库既有规则已明确「GitHub push 可走 SSH（`git@github.com:Hana-ame/...`）」，且上一轮 12-14 刚因同样问题改走 SSH 成功。改跑 `git push git@github.com:Hana-ame/atlas-hybrid-canvas.git main` 后立刻成功。

## 问题根源

- **写统计命令前没有固定 A/B 语义**：`diff zip local` 里谁是 A、谁是 B 没写进变量名或注释，凭印象给 `<` / `>` 贴标签，导致整个「增量 vs 回退」判断反向。
- **对已验证的环境结论没有直接套用**：记忆和前一 session 都记录了 HTTPS fallback 会失败、SSH 可用，却仍按默认 remote 先撞一次墙。

## 规则

- 用 `diff A B` 判断改动方向时必须显式标注 A/B 各自代表什么，按「`<` = A 独有、`>` = B 独有」解读；得出「整包回退 / 会丢失功能」这类结论前，至少反向复核一次方向（或直接对比 git blob 哈希）。
- 已知 HTTPS push 会触发 credential 弹窗或 token 缺 scope 时，直接走 `git push git@github.com:Hana-ame/<repo>.git main`，不先试 HTTPS 再回退。
