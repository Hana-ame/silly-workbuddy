# 2026-12-21-01-md-viewer-wrong-repo.md

> 记录 2026-12-21 用户让把新 md 提交到 hana-ame.github.io 并用站点上的 md 阅读器打开时的失误：把「放 md 的仓库」当成「阅读器所在的仓库」，在 `Hana-ame/Hana-ame.github.io` 里翻了几轮 JS bundle 和路由都没找到，最后被用户纠正阅读器在 `/Tools/` 路径。

## 时间

2026-12-21 17:40 前后（GMT+8，2026-12-26 复盘记录）

## 经过与失误

1. **在错误的仓库里大海捞针找阅读器**
   用户说「有新的md文件，hana-ame.github.io上有个md阅读器。用这个链接，提交到hana-ame.github.io」。我先在 Downloads 里找到 17:41 的 `vllm_kv_offload_pd_manual.md` 和 `sglang_kv_offload_pd_manual.md`，然后开始找「阅读器」：在 `Hana-ame/Hana-ame.github.io` 仓库里 `ls html | grep -iE 'md|markdown|reader|viewer'`、`grep -rliE 'md[-_]?reader|md-viewer|markdown-viewer|marked\.min|markdown-it'`、把所有 `static/js/*.js` 里的 `path:"..."`、`"/xxx"` 路由和 URL 都抽出来搜、追到 `path:"markdown-parser"`，又用 `curl` 去探测 `https://hana-ame.github.io/markdown-parser` 是否 200，还翻 `gh repo list Hana-ame` 找名字带 `md/doc/reader/wiki` 的仓库。整个过程没有问过用户「阅读器链接是什么」，也没有去访问站点首页看导航——而首页本来就链着 `/Tools/`。

2. **用户纠正后才知道在 Tools 仓库**
   用户回：「你找错地方了是 /Tools/ 这个path」。阅读器实际在 `Hana-ame/Tools` 仓库的 `md-viewer/`，线上地址 `https://hana-ame.github.io/Tools/md-viewer/`，用法是 `?url=<md 文件的 URL>`，`curl` 读源码才看到参数名。之后我把两个 md 放到 `Hana-ame.github.io` 仓库的 `md/` 下，提交 `c4b9582` 推送，并给出「`/Tools/md-viewer/?url=...`」的链接、验证 md 源文件 200，交付本身没问题；浪费的是前面那一串错误方向的排查。

## 问题根源

- 默认「阅读器就在 `Hana-ame.github.io` 这个仓库里」，忽略了 GitHub Pages 组织站点可以是多仓库拼起来的：主仓库是 `*.github.io`，`/Tools/` 是 `Hana-ame/Tools` 仓库（`Tools-html-overlay.zip` 的 `html-v2` 分支等）贡献的子路径。工具页和文档存放仓库本就不是同一个。
- 排查顺序搞反了：先假设「在某个仓库里」然后 grep 压缩过的 bundle，而不是先拿最省的一手证据——直接问一句链接，或者 `curl https://hana-ame.github.io/` 看首页有没有入口。

## 规则

- 用户说「站点上有某个工具/阅读器/页面」但没给路径时，先访问站点根地址看导航，或直接问一句 URL；不在仓库的压缩 bundle 里盲搜路由。
- GitHub Pages 站点可能是「`<owner>.github.io` 主仓库 + 其他仓库的 `/子路径/`」拼起来的；找页面先定位线上 URL 前缀，再判断属于哪个仓库。
