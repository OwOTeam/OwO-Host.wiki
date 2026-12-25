`owohostctl` 是随发布包提供的部署和管理工具，Linux 和 Windows 各一个程序。面板停下时它也能用，所以不做成网页。本页与面板里的“命令行手册”页、`owohostctl help` 来自同一份定义，内容一致。

- **Linux：** 标了“需要 root”的命令前加 `sudo`。装好后程序在 `/usr/local/bin/owohostctl`。实际上面板配置只有 root 能读，日常命令也都建议加 `sudo`。
- **Windows：** 不需要管理员权限，除了 `admin on|off`（要在“以管理员身份运行”的终端里执行）。装好后程序在 `%LOCALAPPDATA%\OwOHost\bin\owohostctl.exe`。

在终端里不带参数运行 `owohostctl` 会打开交互菜单，常用操作都能选。

## 安装与服务

| 命令 | 作用 | 需要 root |
|---|---|---|
| `owohostctl install [参数]` | 安装并启动面板，缺少的信息逐项询问。可以重复运行：保留原有设置，你关掉的开机自启和免密更新仍然关着，正在运行的面板和辅助服务会重启。没装 VMware Workstation 也能装，以后装上了再运行一次 | 是（Linux） |
| `owohostctl uninstall [-purge] [-yes]` | 卸载，默认保留数据；`-purge` 同时删除登录入口、权限组、记录、备注和配置，需要确认，脚本里加 `-yes`。**Linux 上 `-purge` 还会永久删除 `/var/lib/owohost-admin`**，里面有 SSH 证书颁发机构的密钥和面板的 WireGuard 记录；`/etc/wireguard` 从不删除。Windows 上会一并删除防火墙服务，用过 `admin on` 的要在管理员终端里运行 | 是 |
| `owohostctl start` / `stop` / `restart` | 启动、停止、重启面板，运行中的虚拟机不受影响 | 是 |
| `owohostctl autostart on\|off\|status` | 开机自启；Windows 上是登录后启动 | 是 |
| `owohostctl status` | 是否在运行、程序版本、地址、是否需要登录 | |
| `owohostctl logs [-n 100] [-f]` | 面板日志，`-f` 持续输出 | |
| `owohostctl url` | 打印带登录入口的面板地址 | |
| `owohostctl doctor` | 体检；在终端里能修的逐项询问，修完再查一次；在脚本里只报告。能修的有：启动面板、开启自启、修复登录服务（Linux）、设置 vmrest 账号、重启 vmrest | |
| `owohostctl version` / `help` | 版本、帮助 | |

`install` 的参数：

| 参数 | 说明 |
|---|---|
| `-source none\|mock\|vmware` | 数据来源；Linux 服务只支持 `vmware` |
| `-endpoint <地址>` | vmrest 地址；Linux 默认是虚拟机所属用户的 vmrest 套接字，Windows 默认 `http://127.0.0.1:8697` |
| `-listen <IP>[,<IP>…]\|auto` | 监听的本机或局域网地址，最多 4 个，默认 `auto`；不能是公网地址 |
| `-port <端口>` | 端口，默认 8780；Linux 上为 1024 到 65535 |
| `-protect <名称>` | 受保护的虚拟机，可重复 |
| `-host <域名>` | 浏览器可用的额外域名，可重复 |
| `-vm-user <用户>` | Linux：虚拟机所属用户，默认是执行 `sudo` 的用户；重装时沿用上次的 |
| `-vm-dir <目录>` | Linux：虚拟机所在目录，可重复；重装时沿用上次的 |
| `-manage-vmrest` | Windows：由守护程序一并启动 vmrest |
| `-binary <路径>` | 要安装的 `owohost` 程序，默认是同目录的那个 |
| `-no-start` | 只安装，不启动 |
| `-autostart=false` | 不开机自启 |

## 配置

| 命令 | 作用 |
|---|---|
| `owohostctl config` | 查看当前配置；密码只显示是否已设置，告警渠道只显示格式和主机名 |
| `owohostctl config set <项> <值>` | 修改一项配置，改完提示重启面板生效 |
| `owohostctl config protect add\|rm <虚拟机名称>` | 受保护的虚拟机：关机、重启、挂起、恢复或删除快照前要输入名称，也不能从面板删除 |
| `owohostctl config host add\|rm <域名>` | 浏览器访问面板时可用的额外域名 |
| `owohostctl config alert list\|add <格式>=<地址>\|rm <序号>` | 告警推送渠道，见[告警与通知](告警与通知) |
| `owohostctl entry [reset \| set <入口>]` | 查看或更换登录入口。不带参数时显示完整的登录地址；`reset` 随机换一个，`set` 指定一个（6 到 64 个字母、数字、`-` 或 `_`，不能和面板自己的页面同名，例如 `settings`、`backups`）。换了以后面板重启，所有人从新地址重新登录。Linux 上要用 `sudo` |
| `owohostctl vmrest-setup` | 设置 vmrest 账号：写进 vmrest，同时交给面板，再重启两者 |

`config set` 可用的项：

| 项 | 说明 | 例子 |
|---|---|---|
| `source` | 数据来源：`vmware`；Windows 上还可以用 `mock` 或 `none` | `vmware` |
| `endpoint` | vmrest 地址，Linux 上可用 `unix:///` 套接字 | `http://127.0.0.1:8697` |
| `listen` | 监听的本机或局域网 IP（多个用逗号分隔），或 `auto`：这台主机的局域网 IPv4 地址，变了会跟着换；不能是公网地址；本机以外的地址都用 HTTPS | `auto` |
| `port` | 端口；Linux 上为 1024 到 65535 | `8780` |
| `update-check` | 是否每 6 小时检测新版本 | `on` / `off` |
| `vmrun` | vmrun 程序路径 | `/usr/bin/vmrun` |
| `vm-dir` | 新建、克隆、登记虚拟机的目录；不设置就不能新建 | `/srv/vms` |
| `images` | 系统镜像目录，默认在数据目录下 | `/srv/iso` |
| `vmrest-user` | vmrest 用户名；在终端里会接着问密码 | `owohost` |
| `vmrest-password` | vmrest 密码；不带值时在终端里询问，避免留在命令历史 | |
| `manage-vmrest` | Windows：由本工具一并启动 vmrest | `on` |
| `vmrest-path` | Windows：vmrest 程序路径 | `C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe` |
| `language` | 告警、邮件，以及读者没有偏好时面板提示的语言：`auto`（跟随系统）、`en` 或 `zh-CN` | `zh-CN` |
| `terminal` | 网页终端、SSH 连接和密钥管理，只给超级管理员；默认关闭 | `on` |

vmrest 的账号和密码必须一起设置：只设一半会被拒绝。最省事的是 `owohostctl vmrest-setup`。

用命令设的 `listen`、`port` 和 vmrest 账号会取代“设置”页里选的（v0.17 起）。新地址还在 90 秒试用期内时，命令会拒绝，并说明到什么时候。

## 更新与回退

| 命令 | 作用 |
|---|---|
| `owohostctl update [-yes]` | 从 GitHub 检测、下载、验签，更新面板和 `owohostctl`（v0.14 起）；Linux 用 `sudo` |
| `owohostctl autoapply on\|off\|status` | 仅 Linux：让面板里的“下载并更新”无需 root 密码完成 |
| `owohostctl upgrade <owohost 程序>` | 用本地的程序文件替换面板，旧的留作 `.previous` |
| `owohostctl rollback` | 把面板和 `owohostctl` 换回升级前的版本，并重启正在运行的服务；再运行一次换回来 |
| `owohostctl migrate [owohost 程序]` | 把改名前的 OwO! VM 安装迁移为 OwO! Host；`install`、`upgrade` 会先自动做 |

## 主机访问

| 命令 | 作用 |
|---|---|
| `owohostctl admin on\|off\|status` | 开启主机访问管理：Linux 上是账户、SSH、WireGuard、内网 DNS、防火墙和 USB 存储，Windows 上是防火墙。Linux 上特权服务一直运行、负责核对登录密码，`off` 只关掉主机访问管理，不影响登录。Windows 要在管理员终端里执行，面板升级后再运行一次。关闭不撤销已做的修改 |
| `owohostctl services list\|add <服务>\|rm <服务>` | 决定面板能启停哪些系统服务，默认一个都不能；只能在宿主机上改，面板自己的服务不能加入 |

## 面板程序 owohost

通常由服务启动，不用直接运行。直接运行时的参数见[面板程序参数](面板程序参数)。

| 命令 | 作用 |
|---|---|
| `owohost [参数]` | 启动面板 |
>>>
| `owohost version` | 打印面板版本 |
| `owohost apply-update [-data <目录>] [-auto]` | 安装面板已下载并验证的更新 |
| `owohost rollback` | 把程序和 `owohost.previous` 互换 |
| `owohost admin-agent -user <面板用户> [-access auth\|full] …` | 特权服务：`auth` 只核对登录密码，`full` 再加上主机访问管理。由 `owohost-admin.service`（Linux）或 `OwOHostAdmin` 服务（Windows）启动，`owohostctl admin on\|off` 切换，不需要手动运行（[不安装试用](不安装试用#登录)时除外） |
