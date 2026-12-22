**OwO! Host** 是装在宿主机上的网页管理面板（原名 OwO! VM）。用浏览器查看这台机器的 CPU、内存、磁盘、网卡和硬件，管理 VMware Workstation 虚拟机，管理主机访问（账户、SSH 证书、WireGuard、内网 DNS、防火墙、端口转发、动态域名），记录谁做过什么操作，并能安全地从 GitHub 更新自己。

![虚拟机清单](https://raw.githubusercontent.com/OwOTeam/OwO-Host/main/docs/images/vms.png)

- 支持 **Linux**（systemd）和 **Windows** x64，单个程序，网页已内嵌。
- 没有 VMware 也能用：宿主机监控独立工作。
- 用宿主机的账户登录，权限组按板块授权；面板藏在登录入口后面，局域网访问强制 HTTPS。
- 面板停止、升级都不影响运行中的虚拟机。
- 以 [AGPL-3.0](https://github.com/OwOTeam/OwO-Host/blob/main/LICENSE) 开源。

## 从哪里开始

| 我想… | 看这里 |
|---|---|
| 了解它能做什么 | [功能总览](功能总览) |
| 先试一下，不安装 | [不安装试用](不安装试用) |
| 在 Linux 上部署 | [Linux 部署](Linux-部署) |
| 在 Windows 上部署 | [Windows 部署](Windows-部署) |
| 装好以后该做什么 | [首次配置](首次配置) |
| 遇到问题 | [常见问题](常见问题) |

## 使用者

- [功能总览](功能总览)：页面一览、Linux 与 Windows 的差别
- [界面导览](界面导览)：布局、登录、键盘操作
- [首次配置](首次配置)：登录、登录入口、vmrest、受保护名单、局域网访问
- [虚拟机管理](虚拟机管理)：清单、电源、控制台、新建、自动安装 Windows 11、编辑、快照、克隆、镜像、虚拟网络
- [宿主机监控](宿主机监控)：概览、设备、USB 存储、系统健康、进程与服务
- [主机访问](主机访问)：账户、SSH 证书、WireGuard、内网 DNS、防火墙、端口转发、动态域名
- [告警与通知](告警与通知)：告警种类、webhook、邮件
- [网页终端](网页终端)：浏览器里的 shell 和 SSH
- [owohostctl 命令参考](owohostctl-命令参考)
- [面板程序参数](面板程序参数)
- [常见问题](常见问题)

## 运维与安全

- [安全模型](安全模型)：登录、HTTPS、特权服务、更新签名、机密保存
- [加固清单](加固清单)：上线前逐项核对
- [备份与恢复](备份与恢复)
- [升级、回退与迁移](升级回退与迁移)：包括从 OwO! VM 迁移
- [日志与审计](日志与审计)

## 开发者

- [架构](架构)：组成、后台循环、数据流
- [目录结构](目录结构)
- [HTTP API](HTTP-API)
- [开发环境与测试](开发环境与测试)
- [打包与发布](打包与发布)
- [贡献指南](贡献指南)

## 当前状态

功能齐全。虚拟机管理已在 Windows（Workstation 17.6.3）和 Debian 13（Workstation 26）真机上验证；Debian 宿主机上的整机重启、systemd 安装和局域网访问还在验收中，主机访问的部分功能只用替身程序测过。详见仓库里的 [开发计划](https://github.com/OwOTeam/OwO-Host/blob/main/docs/PLAN.md) 和 [更新记录](https://github.com/OwOTeam/OwO-Host/blob/main/docs/CHANGELOG.md)。**电源操作请先在测试虚拟机上试用。**
