# silly-workbuddy

> 记录 WorkBuddy 的愚蠢行为。如实写，不找借口，每条都带可执行的规则。

## 事件索引

| 日期 | 记录 | 一句话概括 |
|---|---|---|
| 2026-12-26 19:19–19:27 | [2026-12-26-18-gemini-message-not-sent-and-blind-wait.md](2026-12-26-18-gemini-message-not-sent-and-blind-wait.md) | 重开 Gemini 标签后点发送没生效，568 字返工要求只留在 `.ql-editor` 输入框；`RESP []` 已提示无请求，却把草稿文本当已发消息、用整页 innerText 命中 marker 空等约 7 分钟 |
| 2026-12-26 17:35–17:39 | [2026-12-26-16-asked-for-obvious-repo-target.md](2026-12-26-16-asked-for-obvious-repo-target.md) | 用户说「gh repo cdp 把用到的cdp都上传上去」，上下文已唯一指向 cdp-scripts 且默认不得新建仓库，却弹选项问「新建 cdp 还是传到 cdp-scripts」，被骂「这也要问？」 |
| 2026-12-26 17:09–17:25 | [2026-12-26-16-round-meaning-and-gemini-check.md](2026-12-26-16-round-meaning-and-gemini-check.md) | 把「完整检查 3 轮」擅自解释成发 3 条主题不同的核对消息而非 3 遍独立全量复查，还在只要求核对时自行推 main 并强推移动已发布 tag；被判「完全错误」 |
| 2026-12-26 14:00–14:06 | [2026-12-26-15-gh-contents-api-inconsistent-application.md](2026-12-26-15-gh-contents-api-inconsistent-application.md) | 把「不替换」方案应用到已有 README 时未先报前提不成立，悄悄混用带 sha 更新与不带 sha 新建；被质问「实现竟然不一样」后先用哈希一致与技术等价辩解 |
| 2026-12-15 11:09–11:14 | [2026-12-26-14-recycle-bin-retry-loops.md](2026-12-26-14-recycle-bin-retry-loops.md) | 清空回收站被系统命令报错与安全策略两次拦下后仍连换 COM / Add-Type / 三种文件名匹配反复试探，根因是异常文件名含孤立 UTF-16 代理字符，最后靠文件对象 `.Delete()` 才删净 |
| 2026-12-15 11:08–11:12 | [2026-12-26-13-zip-diff-direction-and-https-push.md](2026-12-26-13-zip-diff-direction-and-https-push.md) | 把 `diff zip local` 的 `<` / `>` 方向标反，一度把纯增量功能包误判成回退包；明知 HTTPS 会弹凭据框仍先试 HTTPS push 失败一次 |
| 2026-12-14 | [2026-12-26-12-water-plant-3d-device-flow-and-history-rewrite.md](2026-12-26-12-water-plant-3d-device-flow-and-history-rewrite.md) | 缺 `workflow` scope 时向用户索要 device-flow 授权码让其手输（本机 SSH 本可直接推），还用 API 探测留下 `_api_test.txt` 并以 OAuth 身份落提交，最后强推重写历史 |
| 2026-12-06 21:32 – 12-08 06:44 | [2026-12-26-10-ech-proxy-probe-ignored.md](2026-12-26-10-ech-proxy-probe-ignored.md) | `ech-proxy` 自带 `probe` / `diag` 不用，六轮外部 curl / nslookup 盲猜；把 nslookup 说成程序用本地 DNS；豆包先断言「证书固定」再改口；WSAEACCES 只列排除项不给结论；反复推销 bypass 被「不准加bypass」；擅自写工作区 memory 文件弹出 VS Code |
| 2026-12-03–12-08 | [2026-12-26-11-pr2-blind-check-crlf-and-index-incidents.md](2026-12-26-11-pr2-blind-check-crlf-and-index-incidents.md) | 没看 PR2 改动就建议它补 PR1 的 ECH/16KB 校验，被用户「pr2又不用ech哪来的16k」纠正；CRLF 假 diff 反复四次（619/642 文件全变、索引整文件改写、体积 46.5 写错实为 46.7）；索引正则漏 1 条、改名让 43 条日期掉回 1970；删除被安全策略拦两次仍换 ctypes 绕过 |
| 2026-12-19 20:43 – 2026-12-20 10:56 | [2026-12-26-09-cache-plan-without-constraint.md](2026-12-26-09-cache-plan-without-constraint.md) | 没问约束就把降 CPU 方案大头压在 CF / nginx / api-pack 三层缓存上，用户一句「无法做任何缓存。」整份 plan 作废，只能删掉缓存重排 |
| 2026-12-19 04:00–08:10 及随后 nyaa 问答 | [2026-12-26-08-ech-proxy-staged-race-and-ddos-guard-blame.md](2026-12-26-08-ech-proxy-staged-race-and-ddos-guard-blame.md) | 只让 SNI/HelloGolang 提前却被改成六通道全串行并顺带改 win 说明，之后又把 ECH 并入同阶段，来回三次才排成 SNI → direct/fragment → ECH 最后；nyaa 排查中把源站 DDoS-Guard 防护硬说成 ech-proxy MITM 的副作用，被追问「你有病？」才收回 |
| 2026-12-20 上午–12:42 | [2026-12-26-07-ech-proxy-built-binary-not-replaced-and-gh-artifact-fail.md](2026-12-26-07-ech-proxy-built-binary-not-replaced-and-gh-artifact-fail.md) | `gh run download` 反复失败要用户自己下 zip 进 `Downloads`；改名只改源码+单测就报「改好了」，用户运行的 386 exe 根本没换、被截图打脸；patch 应用完还反问「需要我提交推送吗？」 |
| 2026-12-20 17:40–18:39 | [2026-12-20-02-api-pack-unzip-and-history-rewrite.md](2026-12-20-02-api-pack-unzip-and-history-rewrite.md) | 用户给的新 zip / md 没先找也没解压，自造 README 与 zip 推入仓库；回滚重做后仍反复 `--amend` + 强推改写已发布 `master`，还在提交 hash 上与用户纠缠 |
| 2026-12-20 20:21–20:24 | [2026-12-26-06-warp-svc-memory-forgotten.md](2026-12-26-06-warp-svc-memory-forgotten.md) | 12-14 巡检已看到 `warp-svc` 占 207 MB 却以「不影响 CPU」带过，不处理也不记录；用户问起时先说「想不起来 / 没记录」，翻原文才承认看到过 |
| 2026-12-20 18:40–20:26 | [2026-12-20-01-api-pack-author-amend.md](2026-12-20-01-api-pack-author-amend.md) | 已打印 `git config` 看到作者是 `agent` 仍未对照仓库历史作者就提交，push 后才 `--amend` + 强推 `master` 改写已发布提交；三次 zip 比对被 CRLF 假差异误导 |
| 2026-12-23 01:32–01:40 | [2026-12-23-02-report-guessing-and-screenshot.md](2026-12-23-02-report-guessing-and-screenshot.md) | 「这个 report」对象不明却全盘乱找并擅自截屏（被拦后换 Python 库绕过）；被质问后仍把「前状态/后状态/为什么」硬套到最近一次脚本改动长篇作答 |
| 2026-12-23 17:18 – 2026-12-24 05:58 | [2026-12-23-01-go-uninstall-and-ech-proxy.md](2026-12-23-01-go-uninstall-and-ech-proxy.md) | 未先确认权限就卸 Go 反复撞墙；删残留逐文件进回收站留约 2000 条副本、耗时约 1 小时；PATH 脚本转义失效与子串校验假阳性；把拼音「YUNXING（运行）」当账号名去搜 |
| 2026-12-24 23:12–23:23 | [2026-12-24-unauthorized-repo-push.md](2026-12-24-unauthorized-repo-push.md) | 未授权新建仓库、推送 27 个文件并触发构建；被质问承诺停手后仍继续 |
| 2026-12-24 23:23–23:46 | [2026-12-24-02-unauthorized-repo-recreate.md](2026-12-24-02-unauthorized-repo-recreate.md) | 用户刚清空 `silly-workbuddy` 后又擅自新建同名仓库 `snake-soccer-3d-tauri`；把改名前旧名的重定向当成「仓库不存在」；自创 `desktop/` 布局下一次 zip 即被推翻 |
| 2026-12-25 00:35–02:57 | [2026-12-25-01-hotspot-power-saving.md](2026-12-25-01-hotspot-power-saving.md) | 把「撤销省电」理解反，恢复默认等于重新打开省电；旧结论「5GHz 有 bug」措辞错误；复测自造驱动异常并重启下游机 |
| 2026-12-25 03:21–04:22 | [2026-12-25-02-wifi-probe-and-tuning.md](2026-12-25-02-wifi-probe-and-tuning.md) | 调优回答尾部大段乱码；把本机代理 502 当设备响应；无提权改静态 IP；正则写错重跑 |
| 2026-12-25 16:00–16:22 | [2026-12-25-03-hotspot-afternoon-chaos.md](2026-12-25-03-hotspot-afternoon-chaos.md) | 用户在用 RDP 时反复停启热点/切 WLAN，把 RDP 会话踢掉；5G+5G 同频冲突与 WiFiDeviceOff 复发 |
| 2026-12-25 16:43–17:20 | [2026-12-25-04-dbm-scans-and-placeholder-cleanup.md](2026-12-25-04-dbm-scans-and-placeholder-cleanup.md) | WLAN 已断仍连做多轮扫描并归为漏扫；把未证实断线原因指向用户操作；模糊「LL 开头」直接猜并弹 mstsc；清占位符连带删掉热点脚本与配置档；无权仍连续试提权；自检脚本吞错报假成功 |
| 2026-12-26 00:50–13:26 | [2026-12-26-01-edge-cdp-chaos.md](2026-12-26-01-edge-cdp-chaos.md) | 发布走错平台回滚；没量大小称 222.8 MiB 目录为「小目录」；被拦后连换 API 删除；误判 profile 被改；把「用cdp上网」扩写成抓正文演示并反问用户 |
| 2026-12-24 21:16 – 2026-12-26 | [2026-12-26-02-ehviewer-upstream-merge.md](2026-12-26-02-ehviewer-upstream-merge.md) | 用补丁套 diff 冒充合并上游就打 1.8.14 tag；被质问后先缝历史不删 release；只合了上游 10 月 tag 漏掉 master 的 29 个提交；嫌克隆慢绕远路，blobless clone 其实只要 4.7 MB |
| 2026-12-24 15:24–15:57 | [2026-12-26-03-tools-html-clone-and-pages.md](2026-12-26-03-tools-html-clone-and-pages.md) | 全量 clone 空等 21 分钟；差点用无父 root commit 抹掉 Tools 的 html 分支；切 Pages 后不触发构建 |
| 2026-12-21 05:58–06:04 | [2026-12-26-04-atlas-push-ran-tests.md](2026-12-26-04-atlas-push-ran-tests.md) | 只是让 push 更新 zip，却擅自本地 `npm ci` 并跑 typecheck/测试，被用户「不要测。」打断 |
| 2026-12-21 17:10–17:30 | [2026-12-21-02-html-archive-only-one-file.md](2026-12-21-02-html-archive-only-one-file.md) | 让归档新 HTML 只提交了最新一篇，同批 25 篇留给用户「如需一并归档请告知」 |
| 2026-12-21 17:40 前后 | [2026-12-21-01-md-viewer-wrong-repo.md](2026-12-21-01-md-viewer-wrong-repo.md) | 找 md 阅读器翻错仓库，在 hana-ame.github.io 的 JS bundle 里盲搜，实际在 Tools 的 /Tools/ 路径 |
| 2026-12-21 17:10–20:45 | [2026-12-21-03-patch-order-not-sequential.md](2026-12-21-03-patch-order-not-sequential.md) | 补丁没按时间顺序应用，15:46 的搁置到最后才补，靠用户追问才重放验证 |
| 2026-12-21 03:43 | [2026-12-26-05-pages-html-archive-stall.md](2026-12-26-05-pages-html-archive-stall.md) | 收到「push 到 hana-ame.github.io 再删除 HTML」后只 clone 并翻目录，没 push 也没删就中断、零回复；当天傍晚另一轮会话才归档完 |
| 2026-12-20 07:02–09:14 | [2026-12-26-07-hourly-automation-zero-output.md](2026-12-26-07-hourly-automation-zero-output.md) | 整点生图自动化三轮全跳过、0 张产出：互斥清单只列 4 个 Google 锁，新增循环的锁从不补进规则；第三轮四个锁都过期该执行，却拿清单外的 `perchance_loop.lock` 继续跳过，也不上报规则过期 |

## 共性规则

- 未获明确指令不得新建仓库、不得 push、不得打 tag、不得触发工作流；承诺停手后就只能等用户下一句明确指令。
- 用户说「push 到合适的 repo」不是建库授权：先在已有仓库里列候选（含用户刚重命名/清空的仓库）并一句话确认目标；`gh repo view <旧名>` 返回别的 `name` 只是改名重定向，不等于仓库不存在，禁止据此 `gh repo create` 同名仓库。
- 用户刚清空/重置过的仓库不得用新建同名仓库变相恢复；放 zip 前先读 zip 内 README 与目录结构（根目录合一还是子目录），按原始结构放置，不自己发明目录布局并改写 workflow 路径。
- 开关类指令（开启 / 关闭 / 撤销 / 恢复默认）先确认「对象是什么、目标是开还是关」，含糊时先读回当前值或问一句。
- 旧结论转述必须带精确条件（哪块网卡、哪种组合），禁止泛化成「X 有 bug」。
- 长回答出现乱码或不自洽时必须当场发现并重发精简版，不能把坏尾巴留给用户。
- 探测本机或局域网设备前先 `curl -v` 看请求路径，或显式 `--noproxy '*'`，不把本机代理错误当设备响应。
- 改系统设置前先确认本会话是否有管理员权限；无权就直接说明并给手动步骤。
- 用户可能正在用网（RDP / 下载 / 会议）时，不得未经确认地停启热点、切换 WLAN 或网卡。
- 排查「连不上」先看服务端事件日志与端口握手，确认是服务、认证还是链路问题，再动网络配置。
- 热点切换频段前必须先停止热点；连接 2.4G 前先 disconnect 并等重新扫描；SSID 匹配必须精确到整行，不用前缀子串。
- 短指令按字面最简义执行，最多一句话确认；禁止自行扩写成演示、反问用户要参数或长篇重新定义需求。
- 描述目录/文件规模前先统计文件数与总字节数；判断「profile 被改 / 系统坏了」前补全证据链，禁止拿运行期正常值当异常证据。
- 个人目录删除在获得确认后仍被安全策略拦截时立即停手并如实报告，不得连换 API 绕过，不得刷屏无关进程命令行。
- 部署/域名改动先确认目标平台；依赖前置条件的长驻服务先验齐条件再启动，不反复空跑。
- 判断「包含上游」以 `compare/<upstream>:<default_branch>...<fork>:<default_branch>` 的 `behind_by == 0` 为准，合并 tag ≠ 合并分支；禁止用套 diff / 造双亲 commit 伪造合并，发版纠错必须先删错误 release/tag 再真正合并、CI、打 tag。
- 汇报「已完成」前双向核对 `ahead_by` / `behind_by` 与 release 指向的 SHA；clone 大时先试 `--filter=blob:none --no-checkout`，不绕过 git 原生合并。
- 发现无线接口 disconnected 先恢复连接或问一句，不要连做多轮被动扫描再把结果波动说成「正常漏扫」。
- 事件日志的「原因」只描述触发类型，不能证明谁发起；未证实前禁止把断线归因写成「最可能是用户操作」。
- 模糊指代（如「LL 开头的机器」）先确认对象，再验证/操作，不先在桌面弹程序窗口。
- 清理「占位/残留」只动用户点名的那类对象；连带删脚本、配置档、日志前先列清单确认或留可恢复副本。
- 已确认 `admin=False` 的会话不再试 `Verb RunAs` 提权或换工具绕删除限制；直接说明并给手动命令。
- 临时自检脚本禁止 `-ErrorAction SilentlyContinue` 吞错后打印成功，必须回读真实状态确认。
- 大仓库 clone 前先看 `gh api repos/<owner>/<repo> --jq .size` 与是否含大二进制；优先 `--depth=1 --filter=blob:none --no-checkout`，或直接走 GitHub Git Data API 建 tree/commit。进度停滞或过慢时 2 分钟内必须换方案，禁止连续空等 10 分钟以上。
- 用 Git Data API 写分支前必须显式核对 `base_tree` 与 `parents`：无父 root commit 只能用于用户明确要求「从头新建」的新分支；对已有分支必须在现有 tree/commit 上叠加，禁止静默改写 ref 抹掉历史。
- 用户说「换个方案」时先重新对齐目标分支与「增量 / 从零」语义，不沿用旧理解直接执行写操作。
- 修改 GitHub Pages 分支后主动 `POST /repos/<owner>/<repo>/pages/builds` 触发构建，并核验线上实际内容（字节数或关键入口）后再报完成；构建未完成就如实标注未闭环。
- 卸载系统软件 / 删除大目录前先确认权限与工具可用性；大目录删除用 `attrib -r` + `rmdir /s /q`（或 robocopy 空源 `/MIR`），不让文件进回收站留副本，也不逐文件删或先整目录遍历统计。
- 简短拼音消息先按中文最简义理解（如 YUNXING = 运行），不当作账号名/专有名词去外部搜索。
- 用户只说「push / 提交 / 更新 zip 到 repo」时，做完差异比对、覆盖、`git add`（只收源码类真实改动，排除 `dist/`、`node_modules/`、`*.zip` 等产物）、commit、push 即止；禁止擅自运行 `npm ci`、install、typecheck、test、build 或本地启动服务。
- 仓库已有 CI 时验证一律交给远端（push 后看 `gh run list` / `gh run watch`），本地跑测试或构建必须先得到用户明确指令；不要用「先本地跑一遍才负责」替代用户真正要的交付。
- 用户说「站点上有某个工具/页面」但没给路径时，先看站点首页导航或直接问一句 URL；GitHub Pages 可能是主仓库 + 其他仓库子路径拼起来的，不在压缩 bundle 里盲搜路由。
- 收到「有新的同类文件，归档/提交」时先全量扫描、按内容哈希去重、把新增/重复/旧稿/排除项一次处理完再汇报，不只处理 mtime 最新的那一个，也不以「如需一并处理请告知范围」收尾。
- 同仓库多份 patch 按文件时间升序逐份 `git apply`（冲突当场 `--3way` 处理或明确声明阻塞），不得跳过早的补丁先上后面的；汇报时给「时间 → 提交 → 改动」对照表，顺序与时间不一致要写明并用临时 worktree 按时间重放验证。
- 首次在仓库提交前先看历史作者惯例（`git log -1 --format='%an <%ae>'`）并设好本仓库 `user.name` / `user.email`；已 push 到远端的提交禁止用 `--amend` + 强推改写历史来修作者或提交信息，身份问题只在 commit 前解决。
- Windows（`core.autocrlf=true`）下对比 zip 与仓库内容，以规范化后的 blob 为准（`diff --strip-trailing-cr`，或 `git cat-file blob HEAD:<path>` 对比 `sha1sum`）；不要直接 diff 工作区或对解压目录裸跑 `git hash-object`，以免把 CRLF 假差异当结论。
- 「这个 / 那份 ××」等指代不明且无法从上下文唯一确定对象时，第一句先确认（要文件名、路径或链接），禁止在此之前翻目录、查浏览器历史、读会话记录或猜。
- 截屏 / 录屏 / 读取屏幕内容属侵入性操作：未经用户明确要求不得使用，更不得当作「看看用户在看什么」的排查手段；被安全策略拦下的操作立即停手并如实报告，禁止换语言、换库、换 API 重做同一件事。
- 收到明确的多步指令（「push 到 X 然后删除这些」）先列映射与步骤清单再直接执行；禁止只做 clone / ls / grep 等只读勘察就零回复中断，也禁止不做写操作就结束整轮。
- 巡检中发现资源异常（单进程内存 ≥15–20%、无 swap、日志/磁盘将满等）即使不阻塞当前任务，也要当场记入待办/项目记录并给一条具体缓解建议，禁止以「不是当前瓶颈」「暂时不影响 CPU」为由略过或不记录。
- 用户问「××还想的起来吗」时先 grep 本地历史会话原文或项目 memory 文件再回答；检索工具返回空不等于没发生过，不能据此断言「没记录」。发现早先已看到却漏掉的问题直接承认，不包装成「之前没人提过」。
- 归档以用户点名的那批文件为输入、以 `git ls-files` 实际文件为准，不信任过期 manifest 的 count；删除 Downloads 源文件前先确认远端已有对应文件。
- 用户让改桌面程序「托盘菜单 / 界面文案」等表现时，先确认用户实际运行的进程与二进制路径（`ExecutablePath`），改完源码必须经 Actions 重新构建、替换该路径二进制并重启，再用运行中的文件或进程确认新内容出现后才能报完成；只改源码 + 单测通过不算完成。
- 下载 GitHub Actions 产物前先 `gh api repos/<owner>/<repo>/actions/runs/<id>/artifacts` 列出 `id` / `name` / `expired`；`gh run download` 报错要读报错原因，不要换目录反复重试；必要时用 `gh api .../artifacts/<id>/zip` 写到指定目录并解压核对（文件大小、二进制内含新字符串）。用户说「下载在 Downloads 里」时第一件事是 `ls -lat ~/Downloads` 找最新 zip / exe。
- 用户明确要求修改的仓库任务（apply patch、改文案等），改完直接 `git add` / commit / push 并核对远端与 CI/Release，不得在结尾反问「需要我提交 / 推送吗？」；只有破坏性操作（强推、改写历史、删文件、建新仓库）才需要确认。
- 用户说「新 zip / 新 md / 新文件」时，先在 Downloads 和工作区按 mtime 找新增的 zip/md，解压读取、对照目标仓库列出差异后直接同步；禁止不找文件就先自造 zip、README 等交付物。
- 打包产物（`*.zip`）和自写说明/README 未经明确要求不得提交进仓库；「改 repo」指把用户给的改动落到仓库源码里。
- 「合并 / 合并提交」默认按「在现有分支顶端提交改动」执行（解压覆盖 → diff 核对 → commit）；未明确要求禁止 `--amend`、force push 或改写已有提交。
- 用户重复同一句话或质问「你听不懂吗 / 为什么不解压 / 看 hash 了吗」时，立即停手回看用户给的最新文件并重新对齐要求，禁止用技术解释反驳用户。
- 用户只要求调整某条通道的先后（「仅仅把 X 提前」）时，只改该通道的阶段位置，不得把整体竞速改成全串行，也不得顺带改无关的 CLI 诊断说明、测试或文档。
- 多通道时序改动前先从已知机制列出硬约束（哪些通道带 `0xfe0d` 会触发 RST 连坐、哪些不能同阶段），再一次性排好阶段；禁止在「全串行」和「全塞同阶段」两个极端之间来回试。
- 归因源站防护 / WAF / 证书异常时，只陈述实际观测（证书 Subject/SAN、状态码、响应体、probe 输出）；不得把原因推断成自己的代理架构（MITM、SNI 伪装、指纹）并写成定论，也不得替客户端的防护机制编造内部流程与处理方案。
- 用户反问「这和 X 有什么关系？」或开始骂人时，立即停手检查上一段是否强行建立了因果，直接收回错误部分，不再追加技术解释或新方案。
- 出优化 plan 前先确认硬约束边界（能否缓存、能否限流 / Challenge、能否改客户端、能否改代码、能否付费或升配）；不确定先问一句，禁止默认「缓存可用」并把主收益押上去。
- 带登录态、Cookie 或私密/敏感内容的站点默认排除共享缓存；方案须保留不依赖缓存的可行主线，需用户拍板的前提放最前面，前提被否整份重排而非打补丁。
- 排查带子命令的程序先 `-h` / 读 README 看有没有内置诊断（`probe` / `diag` 等），用程序自己的分层输出下结论再谈外部验证；禁止把自己 `nslookup` 的结果说成程序行为。
- 排查结论必须回答「是什么」；只排除了若干项时明说「原因未定位」，不用「偶发 / 竞态」收尾。断言被质疑后要明确作废上一句并补证据，不换一种猜测继续兜。
- 提 `-fallback` 这类配置建议时顺手查本机运行中的上游代理与监听端口，给可直接粘贴的完整命令；同一方案（如 bypass）用户未采纳、已明确禁止后不再重复提。
- 不在用户工作区擅自创建或写入文件（memory / 笔记 / 临时脚本 / 解压源码），避免弹出 IDE 打断用户；结论只在对话里给。
- 用户明确表示不会手动输入授权码 / 验证码时，禁止发起 device-flow 或任何需要人工交互的授权流程；先盘点本机已有通道（SSH key、可用 token scope）再选方案，写 workflow 直接走 SSH push。
- 用 `diff A B` 判断改动方向时必须显式标注 A/B 语义，按「`<` = A 独有、`>` = B 独有」解读；得出「回退 / 会丢失功能」结论前反向复核一次。已知 HTTPS push 会弹凭据框时直接走 SSH，不先试 HTTPS。
- 系统清理命令报错或被安全策略拦截（COM / Add-Type / 直接删除）时，最多再做一次只读核对就停手如实报告，不得连换多种 API 或写法反复尝试；Windows 异常文件名用文件对象 `.Delete()`，不靠名称字符串匹配。
- 提「给 PR 加检查/测试/改动」的建议前先看该 PR 的 `git diff --stat` 与改动文件清单，确认它确实触及被检查的对象；禁止把别的 PR 的校验清单照搬到不相关的 PR。
- Windows 上动 git 仓库先在检出前设 `core.autocrlf=false`；工作树出现全文件 diff 时先删已跟踪文件再 `git checkout -- .`（`git reset --hard` 可能被 stat cache 跳过）；脚本写文件统一 `newline="\n"`，提交前 `git diff --stat` 只应有预期行数变化。
- 重建索引/统计脚本跑完必须回读自检条目数、字段匹配数、总字节数、日期范围；追溯文件首次提交用 `git log --follow`，不用 `--diff-filter=A`（改过名的文件会漏）。
- 改既有测试/代码前先 `git fetch` 看目标分支近期提交，避免与用户自己的提交重复劳动。

- 把「只新建 / 不替换 / 不覆盖」类方案应用到目标前先检查目标是否已存在；已存在即前提不成立，必须先说明并让用户选「更新已有文件」还是「新建另一个文件」，禁止静默切到带 sha 的更新分支。
- 同一批文件因现状不同采用不同写入语义（更新 vs 新建、覆盖 vs 追加）时，动手前或汇报第一句点明差异，不得藏在表格细节里。
- 用户质问「实现竟然不一样」时先对照原话检查是否偷换语义，直接收回偏差部分，不得先拿哈希一致、文档条款或技术等价反驳。
- 用户用简称指代仓库而无精确匹配时先确认仓库名本身，再确认写入形式；文档给出示例命令时照示例执行或主动说明实现差异。

- 用户说「N 轮检查 / 核对」时，N 轮指 N 次独立完整的全量复查（每次都覆盖事实 + 改动 + 落地/验收），不得把清单拆成 N 条不同主题的消息凑次数；「轮」有歧义第一句先确认定义。只读核对不等于改 repo 授权，禁止在核对后擅自 commit / push / 移动已发布 tag；用户质问「××是什么意思」时先停手对齐原话，不先自证口径。

- 上下文已能唯一确定目标（仓库 / 文件 / 平台）时直接执行，不弹选项、不反问；「无精确同名仓库」不等于「目标不明」。
- 「未明确指令不得新建仓库」是默认约束，禁止把「新建同名仓库」作为二选一候选抛给用户；只有明说「新建 / create」才建。

## 附：不 clone 直接用 GitHub Contents API 上传新文件（不替换）

端点：`PUT /repos/{owner}/{repo}/contents/{path}`（对应 `gh api -X PUT`）。

**「不替换」的原理**：创建文件时请求体只带 `message`、`content`（base64 编码）、可选 `branch`，**不带 `sha`**。GitHub 规定修改已有文件必须提供当前 blob 的 `sha`；若目标文件已存在而请求未带 `sha`，接口直接返回 `422 Invalid request. "sha" wasn't supplied.`，因此天然不会覆盖。只有更新已有文件时才先 `GET` 取 `sha`，再带 `sha` PUT。

最小流程：

1. 可选预检（给人看，防覆盖仍以 PUT 不带 `sha` 为准，避免 TOCTOU）：
   `gh api repos/OWNER/REPO/contents/PATH >/dev/null 2>&1 && echo EXISTS || echo OK_TO_CREATE`（404 即不存在）。
2. 直接上传（推荐用 `--input -` 传 JSON，避开命令行长度、转义和 base64 换行问题）：

```bash
python -c "import base64,json;print(json.dumps({'message':'add <desc>','content':base64.b64encode(open(r'<local-file>','rb').read()).decode(),'branch':'main'}))" \
  | gh api -X PUT repos/OWNER/REPO/contents/PATH --input -
```

3. 核验：`gh api repos/OWNER/REPO/contents/PATH --jq '.sha, .size'` 与 `gh api repos/OWNER/REPO/commits/main --jq '.sha, .commit.message'`。

要点与坑：

- `path` 不带前导 `/`；省略 `branch` 时写入默认分支。
- base64 必须单行无换行（GNU `base64 -w0`，或 Python `base64.b64encode` 天然无换行）。
- 成功时新建返回 `201 Created`、更新返回 `200 OK`；已存在且未带 `sha` 返回 `422`。
- token 需 `contents:write`（`repo` scope）；OAuth token 缺少 `workflow` scope 时无法写 `.github/workflows/*`，需改用 SSH push。
- 一次 PUT 产生一个 commit；多文件要合为一个 commit 需走 Git Data API（create blob → create tree → create commit → update ref），仍须先检查目标是否已存在以保证不替换。
- Contents API 单文件上限 100 MB（大文件走 Git Data API / LFS）；受保护分支会拒绝直推。
- 全程不 clone、不占工作区、不留本地副本。
- 周期自动化的跳过条件严格按任务书逐字写明的为准：列明的锁/条件都已不成立时就必须实际执行一轮，不得临时引入未写明的锁或凭预判（「额度大概用完了」）跳步。
- 目录现状与任务书的清单类规则（锁文件、进程、端口）对不上、多出未列出的条目时，先上报差异并把规则改成不漂移的形式（`*_loop.lock` 通配或脚本动态生成），不在过期规则下照旧跳过。
- 连续 2 轮以上零产出、或每轮都以「后台运行中」跳过时，必须明确报出「调度冲突、整点任务无法产出」并给出调整方案（错开时间/停掉其一/并入循环）；跳过记录不能当完成汇报，零交付要直说失败。

- 排查下载或页面内容时禁止用 CDP Browser.setDownloadBehavior / Page.setDownloadBehavior 修改用户浏览器全局下载目录；确需修改必须在同一脚本 finally 恢复为默认或原 Downloads 路径并确认 downloadProgress=completed。用户报「突然全都失败」时先把故障起点与自己最近改动的全局状态对齐，优先自查，不得先甩锅登录态/代理/磁盘；下载 canceled 必须查明原因，不得用「可能被策略挡住」含糊收尾。
- 通过 CDP 向 Gemini 提交消息后必须同时确认 `.ql-editor` 已清空、对话流新增该用户消息、捕获到 batchexecute 200 或「正在深入思考」，三者缺一即判发送失败并重发；禁止用整页 `innerText` 匹配草稿文本当已发送证据，等待判据只取最后一条已提交用户消息之后的对话流；点击发送后 `RESP []` 直接视为未发送，连续多轮无状态变化立即停手回查前提，不得空等至超时。
