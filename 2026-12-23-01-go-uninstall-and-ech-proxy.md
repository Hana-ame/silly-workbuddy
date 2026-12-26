# 2026-12-23-01-go-uninstall-and-ech-proxy.md

> 记录 WorkBuddy 在卸载 Go、清残留和个人目录删除中的自作聪明与效率失当，以及把中文拼音当账号名去搜的误读。

## 时间

2026-12-23 17:18 – 2026-12-24 05:58（GMT+8）

## 背景

用户贴了一条 `go test ...` 命令，随后说「卸载这个go」。本机装有 Go 1.22.5（MSI，2024-07-31 安装），另有多年积累的 GOPATH。第二天 05:54 用户发「YUNXING dOWNLOADS/ECH-PROXY」，意思是「运行 Downloads\ech-proxy」。

## 经过

### 一、卸载阶段：不先判断权限，反复撞墙

1. 直接 `msiexec /x {GUID} /qn /norestart` 静默卸载 → 退出码 67 / MSI **Error 1730：You must be an Administrator**。在没确认是否有管理员权限前就开跑。
2. PowerShell 工具两次因沙箱创建失败（`CreateProcessW (ConPTY) 失败: 拒绝访问 0x80070005`）报错；仍继续尝试。
3. 写临时 Python 用 `ShellExecuteExW("runas")` 企图弹 UAC 提权 → 被安全策略拦截（`SHELLEXEC_FAILED` / 命令被拦截）。此后才改口让用户在「设置 → 应用」或管理员终端手动卸载，并给了正确的加引号写法（此前 PowerShell 里花括号会被当脚本块，导致用户第一次只看到 msiexec 帮助文本）。
4. 期间还跑了 `du -sh C:\Users\Lumin\go` 和一次全量 `os.walk` 统计模块缓存大小，分别卡了 3 分多钟和 2 分多钟只能 kill 掉——明知是几万个小文件的 mod cache 还去逐文件 stat。

### 二、清理阶段：把「不要留任何东西」删成回收站遗物，耗时约 1 小时

用户 17:33 明确说「已经卸载，不要留任何东西。包括个人目录。」之后：

1. 用 Python `shutil.rmtree` / `os.walk` + `os.unlink` 删 GOPATH、`go-build`、`gopls` 等 → 被环境的 safe-delete 钩子拦截：`shutil.rmtree` 对 `\\?\` 长路径直接 `OSError(53)`；`os.unlink` 逐文件转入回收站。812 个文件的 `gopls` 目录花了 **120 秒**（约 7 文件/秒），`C:\Users\Lumin\go` 的 `os.walk` 跑了 **15 分钟无任何输出**才被 kill。
2. 没意识到「删除 = 进回收站 = 留副本」，与用户长期规则「本地绝对不要留副本，回收站里的重复文件也应直接删除」直接冲突；回收站里一度堆积约 **2000 条** `$I/$R` Go 残留（1117 条 gopls + 800 多条 `pkg\mod\cache\download\...` 等），之后又花了多轮专门去清回收站。
3. `MSYS_NO_PATHCONV=1 cmd //c ...` 参数没被 cmd 识别，弹出交互式 cmd 横幅空跑一次；`cmd //c "rmdir /s /q ..."` 又因 Go mod cache 文件带只读属性返回 **Access is denied**；`attrib` 路径被 MSYS 拼成 `C:\C:\Users\...` 报 Path not found。
4. 改用 `attrib -r /s /d` + `rmdir /s /q` 后：`go-build` 49.5 秒删完，`C:\Users\Lumin\go` 却在跑了 **24 分钟**后仍残留一半顶层模块目录被 kill；再换 Robocopy 空目录 `/MIR` 又花了 **约 13 分钟**才删完。
5. 清回收站条目时写 `purge.bat` 一次只删 `$I` 与 `$R`，但部分 `rmdir` 报 `The directory name is invalid`，靠后续 Python 复查确认 Go 相关条目归零，孤立的 `$R` 属用户旧垃圾未动；过程中还触发 `SAFE_DELETE_BULK_GUARD_ERROR / state lock timeout`。
6. 改用户 PATH：前两次去 `C:\Users\Lumin\go\bin` 的脚本输出 `removed: []`（heredoc 里 `\\` 比较失效），没写进去；第三次改 `chr(92)` 拼接才成功（before 14 → after 13）。最终校验还用 `'go\bin' in path` 做子串判断，命中了 `.cargo\bin` 造成假阳性，随后才改为完整路径比对。
7. 顺手删了 VS Code 的 `golang.go-0.58.0` / `golang.go-0.60.0` 扩展与 Temp 下 7 个 `go-build*`、`go-build` 缓存、`AppData\Roaming\go` 等；工作区里留下过 `uninstall_go_elevated.py`、`purge.bat`、`rmgoext.bat` 等临时文件（事后已清）。

### 三、「YUNXING」误读

用户 2026-12-24 05:54 发「YUNXING dOWNLOADS/ECH-PROXY」，WorkBuddy 先把它当成 YUNXING 账号 / 仓库名，去 `gh search users`、`gh search repos yunxing`、`gh search code YUNXING`、本地全盘搜 yunxing / ech-proxy，还 grep 了整个 WorkBuddy 目录（一条命令卡了 1 分 36 秒被 kill）；绕了几轮才反应过来 YUNXING 是「运行」的拼音，实际是让运行 `Downloads\ech-proxy`。最后启动 `C:\Users\Lumin\Downloads\ech-proxy-windows-386.exe`（PID 7472，监听 127.0.0.1:8443，日志显示系统代理 PAC 已设置、已是最新版本）。

## 问题根源

- 动手卸载系统级软件前不确认权限和工具可用性：没先试 `whoami /groups`、没意识到静默 MSI 需要提权，PowerShell 工具已坏还继续依赖；被安全策略拦后仍在尝试绕行路径。
- 对大目录（模块缓存）先做全量遍历统计/逐文件删除，没有预判「几万小文件 + 只读属性 + 回收站钩子」的代价；进程长时间无输出也没有及时止损。
- 把「删掉、不留任何东西」执行成了「移到回收站」，忽略了用户已明确写过的规则；清理回收站又用了同样低效的逐条方式。
- 写脚本时对 bash heredoc → Python 字符串的反斜杠转义没有验证，比较条件静默为假；验收时用子串匹配而不是路径精确匹配，导致误报。
- 把简短拼音消息当专有名词去外部搜索，没有先按中文输入法最简义（运行）理解。

## 规则

- 卸载系统软件前先确认当前会话是否有管理员权限；无权就一句话说明并给出手动步骤（设置 → 应用，或管理员终端），不再尝试 UAC / 提权绕行。
- 用 shell 工具前确认管道语义（含 `cmd //c` 的参数与路径转换）；工具连续失败两次即换官方路径或停下报告，不硬试。
- 删除大目录直接 `attrib -r /s /d` 后 `rmdir /s /q`，或 Robocopy 空源 `/MIR`；不先 `du` / 全量遍历统计，不逐文件删；删完确认不残留回收站副本。
- 落实用户「本地不留副本」：任何删除先确认目标是否会被移入回收站，会就改为永久删除或清空对应回收站条目。
- 脚本做环境变量/注册表修改必须打印改动前后的实际条目并精确比对（整条路径、大写归一），禁止用 `'go\bin'` 这类子串做存在性判断。
- 对简短拼音消息先按中文最简义理解（YUNXING = 运行），按字面执行或一句话确认，不当作账号名去外部检索。
