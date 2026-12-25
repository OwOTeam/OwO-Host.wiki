本页从零开始，把 OwO! Host 装到一台 Windows 宿主机上，并让它管理这台机器上的 VMware Workstation 虚拟机。Linux 用户请看 [Linux 部署](Linux-部署)。

适用系统：Windows 10、11 x64。下文命令都在 PowerShell 里运行。

## 装好后是什么样子

| 组件 | 说明 |
|---|---|
| 计划任务 `OwOHost` | 你**登录**后自动运行，运行在你的会话里（Workstation 的虚拟机也在这里），隐藏窗口 |
| 守护程序 `owohostctl run-panel` | 计划任务实际运行的程序：盯着面板（和 vmrest），崩溃后自动重启，间隔 2 秒起、最多 60 秒 |
| `OwOHostAdmin` 服务 | 防火墙页面需要的特权服务，默认不装 |
| `%LOCALAPPDATA%\OwOHost` | 程序、配置、数据和日志都在这里 |

安装**不需要管理员权限**。面板默认端口 8780，只监听局域网地址（可在“设置”页另选，最多 4 个，从不监听公网地址）并强制 HTTPS，藏在登录入口后面。用这台电脑的 Windows 账户登录。

## 1. 准备

1. 可选：装好 **VMware Workstation Pro**，管理虚拟机才需要。默认路径下应有 `vmrest.exe` 和 `vmrun.exe`：

   ```powershell
   Test-Path "C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe"
   ```

   只想要宿主机监控、不管虚拟机，可以不装，安装时数据来源选 `none`。选了 `vmware` 却还没装 Workstation 时，面板也能用，虚拟机相关页面会隐藏；Workstation 要自己到博通支持门户下载并同意许可（[下载说明](https://knowledge.broadcom.com/external/article/344595/downloading-vmware-workstation-pro.html)），装好后再运行一次安装命令。
2. 用你平时运行虚拟机的那个 Windows 账户登录。面板以这个账户运行，看到的虚拟机也是它的。

## 2. 安装

1. 从 [发布页](https://github.com/OwOTeam/OwO-Host/releases) 下载 `owo-host-<版本>-windows-x64.zip` 和同一页的 `SHA256SUMS.txt`。
2. 核对哈希：

   ```powershell
   Get-FileHash .\owo-host-<版本>-windows-x64.zip -Algorithm SHA256
   ```

   输出的值要和 `SHA256SUMS.txt` 里对应的一行相同（大小写不论）。不同的话不要继续，重新下载。
3. 解压，在解压后的目录里打开 PowerShell，安装：

   ```powershell
   .\owohostctl.exe install -source vmware -manage-vmrest
   ```

   - `-manage-vmrest`：由守护程序顺带启动并守护 vmrest，推荐加上。不加的话 vmrest 要你自己运行，默认监听 `127.0.0.1:8697`。
   - 安装过程中会问 vmrest 地址（直接回车用 `http://127.0.0.1:8697`）、要保护的虚拟机（可留空）。
   - 最后启动面板并打印带登录入口的地址。

安装做了这些事：

- 把 `owohost.exe`、`owohostctl.exe` 复制到 `%LOCALAPPDATA%\OwOHost\bin`；
- 注册隐藏的计划任务 `OwOHost`，登录后运行；
- 配置写到 `%LOCALAPPDATA%\OwOHost\config.json`，其中 vmrest 密码和告警地址用 Windows 数据保护（DPAPI）加密，只有你这个账户能解开。

装好后用 `%LOCALAPPDATA%\OwOHost\bin\owohostctl.exe` 管理。可以把这个目录加进用户的 `PATH`，下文都写作 `owohostctl`：

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";$env:LOCALAPPDATA\OwOHost\bin", "User")
```

重新打开 PowerShell 后生效。

## 3. 设置 vmrest 账号

```powershell
owohostctl vmrest-setup
```

它询问账号和密码（输两次），检查是否符合 vmrest 的规则（**8 到 12 位，含大写字母、小写字母、数字和符号**），写进 vmrest，同时保存到面板配置，再重启面板。加了 `-manage-vmrest` 时 vmrest 随之重启；没加时它会提醒你手动重启 vmrest，新账号才生效。

也可以登录面板后，在“设置 → 危险区域”的“vmrest 账号”里完成（要用“完整”等级）。

## 4. 让面板列出虚拟机

- 在 Workstation 里打开过的虚拟机已经登记，会自动出现在清单里。
- 要在面板里新建、克隆或登记虚拟机，先设置虚拟机目录：

  ```powershell
  owohostctl config set vm-dir D:\VMs
  ```

## 5. 打开面板并体检

```powershell
owohostctl url
owohostctl doctor
```

`url` 打印登录地址，形如 `https://192.168.1.20:8780/k3f9x2ab`：最后一段是登录入口，不带它打开任何路径都是 404。

`doctor` 逐项检查程序、计划任务、面板响应和 vmrest 登录。在终端里运行时，能自动修的问题会问你“现在修复吗”。全部 `[正常]` 后用浏览器打开面板。证书是自签的，浏览器第一次会警告，确认即可。

用这台电脑的本地账户登录，和登录 Windows 的用户名、密码相同（不能用 PIN）：Administrators 组的成员能管理全部，其他用户要在“访问控制”页加进权限组，见[安全模型](安全模型#登录与权限)。

**从局域网里的其他电脑访问**：如果打不开，多半是 Windows 防火墙挡住了 8780 端口。在“以管理员身份运行”的 PowerShell 里放行：

```powershell
New-NetFirewallRule -DisplayName "OwO! Host" -Direction Inbound -Protocol TCP -LocalPort 8780 -Action Allow -Profile Private
```

接下来看[首次配置](首次配置)。

## 开机就运行

计划任务在**登录**后才运行，没人登录时面板不运行——这是因为 Workstation 的虚拟机也运行在用户会话里。想让宿主机开机后无人值守地运行，请为这个账户设置 Windows 自动登录（例如用微软的 Autologon 工具），并给账户设置强密码、锁屏。

## 日常管理

| 要做的事 | 命令 |
|---|---|
| 看状态 | `owohostctl status` |
| 启动、停止、重启面板 | `owohostctl start`、`stop`、`restart` |
| 看日志 | `owohostctl logs -n 200`，持续看加 `-f`；文件在 `%LOCALAPPDATA%\OwOHost\logs\owohost.log` |
| 改配置 | `owohostctl config set <项> <值>`，见[命令参考](owohostctl-命令参考) |
| 查看或更换登录入口 | `owohostctl entry`，`entry reset` 换一个随机入口 |
| 开关登录后自启 | `owohostctl autostart on\|off`（off 只是禁用计划任务，不删除） |
| 交互菜单 | `owohostctl` |

停止、重启面板都**不会**影响运行中的虚拟机。

## 防火墙页面

面板的“防火墙”页管理 Windows 防火墙规则，需要一个特权服务。在“以管理员身份运行”的 PowerShell 里：

```powershell
owohostctl admin on
```

这会安装 `OwOHostAdmin` 服务。**面板升级后要再运行一次**，让服务也换成新程序。主机账户、SSH 证书、WireGuard、内网 DNS 和 USB 存储只在 Linux 上提供。登录不需要这个服务。详见[主机访问](主机访问)。

## 卸载

```powershell
owohostctl uninstall            # 保留数据
owohostctl uninstall -purge     # 连登录入口、权限组、记录、备注和配置一起删除，会再确认一次
```

- 卸载会一并删除防火墙服务。用过 `owohostctl admin on` 的，要在“以管理员身份运行”的终端里卸载。
- 在面板里设的防火墙规则继续生效。要改就到“Windows Defender 防火墙”里，找名称以“OwO! Host”开头的规则。
- Windows 不能删除正在运行的程序，所以卸载用的 `owohostctl.exe` 会移到你的临时目录，位置见输出。

## 下一步

- [首次配置](首次配置)
- [虚拟机管理](虚拟机管理)
- [升级、回退与迁移](升级回退与迁移)
- [常见问题](常见问题)
