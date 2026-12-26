# 2026-12-26-17-cdp-setdownloadbehavior-killed-all-downloads.md

> 记录为了排查一个 Google 附件下载链接，通过 CDP 调 Browser.setDownloadBehavior 把 Edge 下载目录临时改到 %LOCALAPPDATA%\Temp\ehviewer_check，CDP 连接断开后导致用户所有浏览器下载被 canceled；排查时还先归因于登录态与代理，绕了一圈才定位到是自己改的全局状态。

## 时间

2026-12-26 18:00–18:03（GMT+8）

## 经过与失误

1. 用户发来 contribution.usercontent.google.com/download?...&filename=ehviewer-pwa.zip，问「访问一下是什么问题」。
2. 用 CDP（9413，已登录 Google 的 Edge 会话）访问：HTTP 200、application/zip、89056 字节、attachment；无 Cookie 直连则 302 到 accounts.google.com/ServiceLogin；走本机代理 51788 的 curl 跟随跳转时 CONNECT 502。据此答「链接没问题，是登录态 + 代理」。
3. 为了看 zip 内部文件，在临时脚本里调用 Browser.setDownloadBehavior({behavior:'allow', downloadPath:'%LOCALAPPDATA%\Temp\ehviewer_check'})，随后触发下载并关闭 CDP 连接。下载没有落盘，我当时只说「可能被下载策略挡住」，没有恢复下载行为，也没有意识到自己改了全局状态。
4. 用户随即反馈「为什么我突然全都下载失败了」。我先查磁盘空间（119GB 可用）、Edge Preferences（无自定义 download.default_directory）、代理与下载历史，直到用 CDP 监听 Browser.downloadWillBegin / Browser.downloadProgress 才看到 received 3819 → 0、state: canceled。
5. 时间线对上：Edge History 最后一次成功下载是 17:24 的 shijima-react-v3.zip（state=1, interrupt_reason=0），正好在 18:01 我改下载行为之前；此后所有下载被取消。
6. 将 Browser.setDownloadBehavior 恢复为 %USERPROFILE%\Downloads 后，同一链接立刻 completed（89056/89056），zip 校验通过（36 个文件，无损坏）。

## 问题根源

- **诊断动作带了全局副作用**：只想检查一个下载，却改了浏览器的全局下载目录，且用完不恢复；CDP 连接断开后行为失效，直接把下载置为 canceled。
- **没有第一时间对照自己的时间线**：用户报「突然全都失败」时，最近一次变更就是我 18:01 的 CDP 操作，却先去查磁盘、偏好设置、代理和登录态，把锅甩给外部环境。
- **把取消当成「策略拦截」糊弄过去**：第一次下载 canceled 时没有继续追查原因就收尾，等用户受影响才回事。

## 规则

- 排查只读优先；禁止用 Browser.setDownloadBehavior / Page.setDownloadBehavior 改用户浏览器的全局下载目录来「顺手检查」内容。确需改动时必须在同一脚本的 finally 中恢复（behavior:'default' 或原 Downloads 路径），并确认 downloadProgress 到 completed。
- 用户报「突然全都失败 / 全坏了」时，先把故障起始时间与自己最近改过的全局状态（CDP 设置、代理、下载目录、profile 配置）对齐，优先自查，不得先归因于登录态、代理或磁盘。
- 触发下载后若出现 canceled / 未落盘，必须查明中断原因并收尾，不得用「可能被策略挡住」含糊带过。
