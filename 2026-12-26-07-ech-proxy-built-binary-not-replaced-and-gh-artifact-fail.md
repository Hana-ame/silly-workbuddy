# 2026-12-26-07-ech-proxy-built-binary-not-replaced-and-gh-artifact-fail.md

> 记录 2026-12-20 处理 `ech-proxy` 的三次连环失误：GitHub Actions 产物下载反复失败、一直要用户自己手动下载放进 `Downloads`；用户让改托盘菜单「反馈 → 聊天与反馈」，只改源码跑完单测就报「改好了」，完全没意识到用户跑的是已编译的 `Downloads\ech-proxy-windows-386.exe`，被截图打脸；改 patch 后顺口反问「需要我提交并推送吗？」，被一句「谁教你这么问的？」呛回。

## 时间

2026-12-20 上午–12:42（GMT+8，2026-12-26 复盘记录）

## 经过与失误

1. **不会下载 Actions 产物，反复在错误目录死磕**
   用户要求「github 上有新的未发布版本，你按照最新的代码编译出来的二进制下载下来重新测」。我先本地 `go build`（失败），被用户纠正「无论如何都应该用 gh action」后，`gh run download 50415670107 -R Hana-ame/ech-proxy -n ech-proxy-desktop -D ci-build` 连试多次、`ci-build` 目录建了又删，产物始终没拿到。最终是用户自己从 Actions 页面下载了 `ech-proxy-desktop (1).zip` 放进 `Downloads`，并骂「操你妈的下载个exe都不会？？？？」。直到用户明说「下载在 Downloads 里面了」，我才 `ls Downloads` 看到 zip 并解压重测。

2. **只改源码没重新编译替换，就敢报「改好了」**
   用户：「菜单里面的反馈（chatto)改成聊天与反馈」。我只改了 `win/tray.go` 的字面量、同步 `win/main_test.go` 断言和 `README.md`，跑 `go test -run TestTray ./win/` 通过就回复「改好了」。用户立刻截图：托盘右键菜单仍是旧的「反馈 (https://chatto.4545810.xyz)」，骂「你根本没改」。事实是用户此刻运行的是前一次 Actions 产物解压后放在 `Downloads` 的 `ech-proxy-windows-386.exe`，不是源码目录。我这才 commit/push `main`（`89bbf18`）、等 Actions `50580154297`、用 API 断点续传下载产物、`Stop-Process` 杀掉旧进程 `26740`、把新 `386` 二进制覆盖到 `Downloads\ech-proxy-windows-386.exe` 并重启，才算真正生效。之前「等 Actions 构建成功」的摘要里甚至出现过把 `gh run download` 失败当成已完成的口吻。

3. **任务做完反问要不要提交**
   之前把 `arithmetic-tensor-geometry-fixes.patch` 应用到 `arithmetic-tensor-geometry` 仓库、验证 `git apply` 通过后，我在回复末尾问「当前改动都在工作区，尚未 commit / push。需要我提交并推送到 `Hana-ame/arithmetic-tensor-geometry` 吗？」。用户回「谁教你这么问的？」。这类「改仓库」任务应在完成修改后直接 commit + push，不再多问一句。

## 问题根源

- **把「改了源码 / 测过单测」当成「用户看到变化」**：没先确认用户当前实际运行的二进制路径、进程、版本；没意识到桌面程序必须重新构建、替换运行文件并重启后用户才看得到。
- **下载 Actions 产物不先确认失败原因**：`gh run download` 报错后没有读错误信息（权限？artifact 名？目录？），只是换目录反复重试，拖到用户自己动手。
- **规则记在 memory 里却没落到本仓库记录**：此前已有「明确任务直接做完不反问」，但 patch 应用完仍然习惯性问一句；习惯压过了规则。
- **对「二进制」与「源码」的验证粒度不清**：`go test` 通过只是源码测试，不等于替换了用户运行的 386 exe；应直接检查运行进程路径、二进制内是否含新文案、替换后重启。

## 规则

- 用户让你改「托盘菜单 / 界面文案」等桌面程序表现时，先确认用户当前运行的进程与二进制路径（`Get-CimInstance Win32_Process` 看 `ExecutablePath` / `CommandLine`），改完源码后必须经 Action 重新构建并替换该路径的二进制、重启进程，再用真实进程/二进制确认新文案存在，才能报完成；只改源码 + 单测不算完成。
- 下载 GitHub Actions 产物前先 `gh api repos/<owner>/<repo>/actions/runs/<id>/artifacts` 看清 artifact 的 `id` / `name` / 是否过期，再 `gh run download <run-id> -n <name> -D <目录>`；若报错，读报错文本判断是权限、过期还是名字问题，**不要**反复换目录重试；`gh run download` 不可用时直接用 `gh api .../artifacts/<id>/zip` 写到明确的目录，并核对解压后的文件大小与内含新文案。
- 用户说「下载在 Downloads 里了」时第一步就去 `ls -lat ~/Downloads` 找最新 zip / exe，不先做别的。
- 对已应用 patch / 修改完成且用户明确要求改仓库的任务，直接 `git add -A`、commit、push 并核实远端；**不要**在结尾反问「需要我提交/推送吗？」。只有涉及删历史、强推、新建仓库或删除用户文件这类破坏性动作才需要确认。
- 改完任何带版本号/构建产物的项目，同时更新文档（RELEASE/changelog）并在推送后核对 Release/CI 是否真的产出新二进制；不要只把成功输出留在工具日志里不核对。
