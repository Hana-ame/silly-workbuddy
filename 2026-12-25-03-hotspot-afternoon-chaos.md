# 2026-12-25-03-hotspot-afternoon-chaos.md

> 记录 2026-12-25 下午「网线直连 / RDP / 热点」反复折腾，把用户正在用的 RDP 会话踢掉的事故。

## 时间

2026-12-25 16:00–16:22（GMT+8）

## 背景

用户把网线从路由器拔回，直连 DESKTOP-LLULJ2Q（两端 169.254.x，无网关、无 DHCP）。16:01 用户问「网线直连，为什么上不去」；16:07 用户说「无法连接RDP，你想个办法」。

## 经过与失误

1. **在用户用 RDP 时反复停启热点、切换 WLAN**
   16:04 起多次运行登录校正脚本、手动 stop/start 热点、disconnect/connect WLAN。LLULJ2Q 的事件日志显示 RDP 会话在 16:07:26（原因代码 18）、16:07:59（原因代码 5）、16:09:57（0x800704D4 = ERROR_CONNECTION_ABORTED）反复断开，时间点与我的热点停止/重启操作吻合；RDP 源地址 `fe80::610d:7572` 正是本机以太网 5 的 link-local。RDP 服务本身正常：3389 在监听、X.224 握手有响应、RemoteConnectionManager 日志里 16:00:21 与 16:07:26 都显示「用户身份验证已成功」。失败是会话被网络中断，不是服务没开。
2. **脚本在热点开着时连不上 2.4G，且 SSID 匹配有前缀 bug**
   原判断 `$sta -match 'CMCC-UTQb'` 会被 `CMCC-UTQb-5G` 误匹配，STA 在 5G 时被误判成「已在 2.4G」。`netsh wlan connect CMCC-UTQb` 报 "The network specified by profile CMCC-UTQb is not available to connect"——热点占着 5GHz 时扫描缓存里没有 2.4G。已加了「先停热点再连」仍失败，原因是没先 `netsh wlan disconnect` 并等重新扫描。结果 16:05 热点在 5GHz 绑到了 `CMCC-UTQb-5G`（STA 同在 5GHz 信道 36），进入已知会掉线的「5G 客户端 + 5G 热点」同频组合。
3. **WiFiDeviceOff 复发**
   16:13 热点 start 返回 `WiFiDeviceOff`，靠 WinRT 无线电开关连续两次（Off/On ×2）才恢复。
4. **最终组合链路质量仍差**
   STA 回到 CMCC-UTQb 2.4G（信道 6，信号 38–65%），热点 5GHz 开起；本机到网关 2.4G 时延 1.8–3.6 秒、丢包 16–50%；LLULJ2Q 经热点 ping 网关 33ms，但到 192.168.1.1 / 223.5.5.5 超时。期间直连网线还变成两端 media disconnected（可能用户自行拔线排查）。
5. **误判「网线直连为什么上不去」**
   直连只是两台 PC 的链路（双方 APIPA，无网关）；要上网必须走热点/ICS/路由器。没有先确认用户到底想问哪一段，直接开始折腾热点。

## 处置

- 用 WinRT 无线电开关两次恢复 Wi-Fi；`netsh wlan disconnect` 后重新连 CMCC-UTQb 成功回到 2.4G 信道 6。
- 热点恢复为 On / 5GHz / 共享源 CMCC-UTQb / `himawari`；LLULJ2Q 自动连回热点，地址恢复 192.168.137.94。
- 验证 `192.168.137.94:3389` 与 `169.254.238.109:3389`（网线在时）均可完成 RDP 握手。
- 用户 16:22 表示已经可以上网，要求停止；已停止一切网络改动。

## 问题根源

- 用户正在用 RDP 时，我没有先确认「现在能不能断网」，为了修热点反复 stop/start、切 WLAN、开关无线电，把 RDP 打断。
- 连接 2.4G 失败时没有先做「停热点 → disconnect → 等扫描 → connect」的完整流程。
- SSID 匹配用前缀子串，把 5G 配置档当成 2.4G，直接走进 5G+5G 冲突组合。
- 用「RDP 连不上」的症状直接下推断，没有先看服务端事件日志确认服务/认证其实都正常。

## 规则

- 用户可能正在用网（RDP / 下载 / 会议）时，禁止未经确认停启热点、切换 WLAN 或网卡；先问一句或等空闲。
- 切换频段前先停止热点；连接 2.4G 前先 `netsh wlan disconnect` 并等重新扫描，再连接。
- SSID 匹配必须精确到整行，禁止前缀子串（`CMCC-UTQb` 会误匹配 `CMCC-UTQb-5G`）。
- 排查「连不上」先看服务端日志与端口握手，确认是服务、认证还是链路问题，再动网络配置。
- 遇到「网线直连为什么上不去」这类问题，先分清用户问的是链路、互联网出口还是 RDP，再给答案。
