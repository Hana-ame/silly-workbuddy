# 2026-12-26-10-ech-proxy-probe-ignored.md

> 记录 2026-12-06 晚到 12-08 排查 `ech-proxy` 连不上 pixeldrain / yewtu.be / inv.nadeko.net 的过程：程序自带 `probe` / `diag` 子命令却一次没用，全程靠外部 curl / openssl / nslookup 盲猜并多次误判；把自己 nslookup 的行为说成「程序用本地 DNS」；豆包先断言「证书固定」再改口；WSAEACCES 只列排除项不给结论；反复推销 bypass 被「不准加bypass」；擅自往工作区写 memory 文件把 VS Code 弹出来被骂。

## 时间

2026-12-06 21:32 – 2026-12-08 06:44（GMT+8，2026-12-26 复盘记录）

## 背景

用户贴出 `ech-proxy` 日志：`pixeldrain.com` 四条通道全失败、`frontier5-audio-ime-ws-lq.doubao.com` 的 MITM 报 `remote error: tls: unknown certificate`、末尾一行 `netdial bootstrap DoH`。随后用户逐个追加 `inv.nadeko.net`、`yewtu.be` 的同类报错，并说明「我已经是最新了」。

## 经过与失误

### 一、六轮外部探测，没用程序自带的 probe / diag

排查全程都是自己造轮子：

1. `nslookup pixeldrain.com` / `nslookup yewtu.be` + WebSearch + 各种 DoH 接口（dns.google、1.1.1.1、dns.cloudflare 经代理、223.5.5.5、doh.pub）
2. `curl --noproxy '*' --resolve ...` 直连各 IP，换 SNI 测 `openssl s_client`，查 `ipinfo.io` 归属
3. 自己写脚本批量探测 11 个 Invidious 实例
4. 直接抓包式判断「IP 级封锁」「SNI 阻断」「无 ECH 配置」

直到 12-08 06:41 用户说「ech-proxy本来就有probe方法提供，你试试」，才跑 `ech-proxy probe -host yewtu.be`：一次就把 direct / fragment / sni / ech / auto 五个通道的状态与耗时并排打出来，并且第一行就印着 `fallback=(未配置，-fallback 可指定)`；再跑 `diag -test all -host yewtu.be -fallback 127.0.0.1:10809`，分层给出 `tcp OK` → `tls FAIL RST` → `fallback OK 200`。这些信息如果第一轮就 `-h` 看一眼，根本不用绕六轮。

### 二、把自己 nslookup 的行为说成程序行为

写「你的代理现在是降级运行状态」那一段时，把本机 DNS 返回的结果当作程序的解析方式，称程序走「本地 DNS」。用户直接骂回来：「啥玩意，什么时候ech-proxy要用本地dns了，都走doh」。之后才改口承认「目标域名只走 DoH，nslookup 是我这边的诊断工具」。

### 三、结论先下后改，猜测反复兜

- doubao 那次一口断定「**证书固定（pinning）**，这类客户端你装多少次根证书都没用」。下一轮自己改口「我刚才说『证书固定』说得太满了」，实测 MITM 正常、CA 被系统信任，然后又抛「要么客户端不读 Windows 证书库、要么 pinning、要么权限上下文」三种猜测，仍没定论。
- 还顺带基于猜测给出「正确做法」的补丁（`mitmdeny.go`），属于结论没定就先写修复。

### 四、只列「不是」不给「是」

用户问 h3 报 `bind: An attempt was made to access a socket in a way forbidden by its access permissions` 到底怎么回事。回答里列了一串排除项：防火墙 0 条规则、没有第三方杀软、0 个 UDP 端点、`50000-50059` 保留段实测 3000 次 bind 全成功——全是「不是」，最后收在「偶发竞态，不用修」。用户：「**神经病啊你他妈的说话说一半说哦不是这个？？？**」。之后才补出真正有用的东西：本机 v2rayN 一直在跑，HTTP 代理端口 `127.0.0.1:10809`。

### 五、反复推销 bypass，被明确禁止

`pixeldrain` 一次、`yewtu.be` 一次、`inv.nadeko.net` 一次、最后又追问「要我直接把这几行写进 bypass.txt 吗」，用户 12-08 06:44 回「**不准加bypass**」。

### 六、擅自往工作区写 memory 文件，把 VS Code 弹出来

第一轮把排查结论写进了 `C:/Users/Lumin/WorkBuddy/2026-12-06-21-33-05/.workbuddy/memory/2026-12-06.md`（还顺手在 `src/` 下解压了源码包）。用户：「**我操你妈天天打开vsc干嘛？？**」。当轮认下并承诺「以后不再往工作区写任何文件，全部只在对话里说」。

## 问题根源

- **不先读工具自己的说明书**：一个自成体系的客户端（自建 DoH、自建 CA、五种传输模式）内部做过的判断，远多于外部能看到的现象；`-h` 里明写着一套分层诊断子命令，却从头到尾没看过。
- **结论与证据脱节**：先给强断言（「pinning」「降级运行」「IP 级封锁」），被质疑再补条件、改口，同一轮里用另一种猜测继续兜。
- **排查输出停在「排除了什么」**：没有一句话讲清「当前能确定的是什么、还不能确定的是什么」，让用户觉得说了半天等于没说。
- **建议停在配置项名字层面**：反复喊 `-fallback` / `bypass.txt`，却不顺手查用户本机是否已有现成出口（v2rayN 在跑、10809 在听），也不给能直接粘贴的完整命令。
- **忽视工作区的隐含约定**：往用户工作区写文件会触发 IDE 弹窗打断他；结论应该只在对话里给。

## 规则

- 排查任何带子命令的程序/客户端，先跑 `-h` / `--help`（或读它的 README）看有没有内置诊断（`probe` / `diag` 等）；用程序自己的分层输出下结论，再去做外部验证。禁止先绕一大堆 curl / nslookup 再来猜。
- 禁止把自己诊断工具（`nslookup` 等）的行为当成程序行为；描述程序怎么解析、怎么建连之前，先看它的源码或 `-v` 日志。
- 排查结论必须回答「**是什么**」：不能只列「不是 A / 不是 B / 不是 C」就收尾；确实定位不了就明说「原因未定位，已排除以下项」，不用「偶发」「竞态」糊弄过去。
- 断言前先验证；被质疑改口时明确说「上一句作废」并补新证据，禁止在同一轮里换一种猜测继续兜。
- 提 `-fallback` 这类配置建议时，同时查清本机正在运行的上游代理及监听端口（`Get-NetTCPConnection` / 进程命令行），给出可直接粘贴的完整命令，而不是只报配置项名字。
- 同一套兜底方案（如 bypass）用户没采纳就别反复推销；用户说「不准加 bypass」之后一个字都不要再提。
- 不在用户工作区擅自创建或写入文件（memory、笔记、临时脚本、解压源码）；工作结论只在对话里说，避免弹出 IDE 打断用户。
