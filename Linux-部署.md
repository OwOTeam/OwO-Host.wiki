本页从零开始，把 OwO! Host 装到一台 Linux 宿主机上，并让它管理这台机器上的 VMware Workstation 虚拟机。Windows 用户请看 [Windows 部署](Windows-部署)。

适用系统：Debian、Ubuntu 等使用 systemd 的 x64 发行版。下文命令都在宿主机的终端里运行。

## 装好后是什么样子

| 组件 | 说明 |
|---|---|
| `owohost` 服务 | 面板本身，以“虚拟机所属用户”运行，开机自启 |
| `owohost-vmrest` 服务 | 以同一用户运行 VMware 的 REST 接口 vmrest，只开 Unix 套接字，不开 TCP 端口。没装 Workstation 时被跳过，面板照常运行 |
| `owohost-guests` 服务 | 关机钩子：宿主机关机或重启前，把仍在运行的虚拟机同时正常关机，没有运行 VMware Tools 的改为挂起（最多等 10 分钟） |
| `owohost-update.path` | 面板下载并验证过更新后，由它以 root 身份安装，网页里不用输 root 密码 |
| `owohost-admin` 服务 | root 服务，一直运行：核对登录密码；`admin on` 后还做主机访问管理（账户、SSH、WireGuard、内网 DNS、防火墙）和 USB 存储 |
| `/usr/local/bin/owohostctl` | 管理工具，安装、启停、配置、体检、更新都用它 |

面板默认端口 8780，只监听局域网地址（可在“设置”页另选，最多 4 个，从不监听公网地址）并强制 HTTPS，藏在登录入口后面。用这台主机的账户登录。

## 1. 准备

1. **可选：装好 VMware Workstation**，管理虚拟机才需要。确认 `vmrest` 和 `vmrun` 能找到：

   ```sh
   command -v vmrest vmrun
   ```

   没装也能照常安装面板：安装时不写 `-vm-dir`，也不用设 vmrest 账号，虚拟机相关页面会隐藏，其余功能正常。面板不会替你装 Workstation，请到博通支持门户下载（[下载说明](https://knowledge.broadcom.com/external/article/344595/downloading-vmware-workstation-pro.html)），自己同意许可后安装，再运行一次 `sudo owohostctl install -vm-dir <虚拟机所在目录>` 补全，然后设置 vmrest 账号。
2. **确认能用 sudo。**
3. **想好虚拟机归谁、放在哪。**
   - 虚拟机所属用户：创建、运行虚拟机的那个 Linux 用户，通常就是你自己。面板和 vmrest 都以这个用户运行，这样才能读写虚拟机文件。
   - 虚拟机目录：存放 `.vmx` 的目录，可以有多个。关机钩子会等这些目录挂载好才启动，宿主机关机时也会在卸载它们之前先关虚拟机。

## 2. 安装

两种方式二选一，装出来的结果完全一样。

### 方式 A：用发布包（推荐）

1. 从 [发布页](https://github.com/OwOTeam/OwO-Host/releases) 下载 `owo-host-<版本>-linux-x64.tar.gz` 和同一页的 `SHA256SUMS.txt`，放在同一目录。
2. 校验并解压：

   ```sh
   sha256sum -c SHA256SUMS.txt --ignore-missing
   tar xzf owo-host-<版本>-linux-x64.tar.gz
   cd owo-host-<版本>-linux-x64
   ```

   校验输出应为 `OK`。不是的话不要继续，重新下载。
3. 安装：

   ```sh
   sudo ./owohostctl install -vm-user <虚拟机所属用户> -vm-dir <虚拟机目录>
   ```

   - `-vm-dir` 可以写多次，例如 `-vm-dir /srv/vms -vm-dir /data/vms`；没装 Workstation 就不写。
   - 省略 `-vm-user` 时用执行 `sudo` 的那个用户。
   - 装了 Workstation 时会问“需要输入名称确认才能关机的虚拟机”，可以直接回车，以后再加。
   - 最后启动面板并打印带登录入口的地址，例如 `https://192.168.1.10:8780/k3f9x2ab`。

### 方式 B：从源码一键部署

适合自己改过代码，或想跟着主分支走的情况。需要 Go 1.26+、Node.js 22.12+、npm 和 git：

```sh
git clone https://github.com/OwOTeam/OwO-Host.git
cd OwO-Host
scripts/deploy-linux.sh -vm-dir /srv/vms
```

用普通用户运行，脚本会在需要时调用 `sudo`。它依次：

1. 检查系统和工具（拒绝以 root 运行）；
2. 用锁文件安装前端依赖并构建网页；
3. 构建 `owohost` 和 `owohostctl`，版本号记为“最近的发布 + 提交号”，例如 `v0.6.0+97d812e`，工作区有未提交的改动时再加 `.dirty`；
4. 运行 `sudo owohostctl install`，脚本后面的参数原样传给它；
5. 运行 `sudo owohostctl doctor` 体检。

以后更新只需 `git pull` 再运行 `scripts/deploy-linux.sh`，不用再带参数：重新安装会沿用上次的用户、目录和自启设置，配置和数据都保留，正在运行的面板会重启。

> 如果终端提示“缺少 npm”，说明当前 shell 的 `PATH` 里没有 npm。装好 Node.js，或把 npm 所在目录加进 `PATH` 再运行。

## 3. 设置 vmrest 账号

面板通过 vmrest 读取和操作虚拟机，vmrest 要求账号密码：

```sh
sudo owohostctl vmrest-setup
```

它会：

1. 询问账号（默认为虚拟机所属用户名）和密码，密码输两次；
2. 检查是否符合 vmrest 的规则：**8 到 12 位，含大写字母、小写字母、数字和符号**，不符合会让你重输，最多三次；
3. 以虚拟机所属用户把账号写进 vmrest；
4. 把同一个账号保存到面板配置；
5. 重启 `owohost-vmrest` 和 `owohost`，运行中的虚拟机不受影响。

也可以登录面板后，在“设置 → 危险区域”的“vmrest 账号”里完成同样的事（要用“完整”等级）。

## 4. 让面板列出虚拟机

vmrest 只报告**登记过**的虚拟机。

- 在 Workstation 图形界面里打开过的虚拟机已经登记。
- 没有桌面的服务器：先设置虚拟机目录，再在面板的“虚拟机”页点**登记已有虚拟机**，填 `.vmx` 的完整路径：

  ```sh
  sudo owohostctl config set vm-dir /srv/vms
  ```

  只能登记这个目录里的 `.vmx`，文件要属于运行面板的用户；从别处拷来的先运行 `sudo chown -R <用户>: <虚拟机文件夹>`。设置了它之后，面板也能在这里新建和克隆虚拟机。

## 5. 打开面板并体检

```sh
sudo owohostctl url
sudo owohostctl doctor
```

`url` 打印登录地址，形如 `https://192.168.1.10:8780/k3f9x2ab`：最后一段是登录入口，不带它打开任何路径都是 404。

`doctor` 逐项检查程序、服务、登录服务、面板响应和 vmrest 登录。在终端里运行时，能自动修的问题会问你“现在修复吗”，修完再检查一次。全部 `[正常]` 就可以用浏览器打开面板了。证书是自签的，浏览器第一次会警告，确认即可（想换成自己的证书见[安全模型](安全模型)）。

用这台主机的账户登录，和 SSH 登录的用户名、密码相同：设了密码的 root，或 sudo（wheel）组的成员。其他用户要在“访问控制”页加进权限组，见[安全模型](安全模型#登录与权限)。

接下来看[首次配置](首次配置)：保护重要的虚拟机、给面板起名字、配置告警。

## 日常管理

Linux 上面板配置 `/etc/owohost/env` 只有 root 能读，所以 `owohostctl` 都要加 `sudo`。

| 要做的事 | 命令 |
|---|---|
| 看状态 | `sudo owohostctl status` |
| 启动、停止、重启面板 | `sudo owohostctl start`、`stop`、`restart` |
| 看日志 | `sudo owohostctl logs -n 200`，持续看加 `-f` |
| 改配置 | `sudo owohostctl config set <项> <值>`，见[命令参考](owohostctl-命令参考) |
| 查看或更换登录入口 | `sudo owohostctl entry`，`entry reset` 换一个随机入口 |
| 开关开机自启 | `sudo owohostctl autostart on\|off` |
| 交互菜单 | `sudo owohostctl` |

停止、重启面板都**不会**影响运行中的虚拟机：服务设置了 `KillMode=process`，面板退出时不会带走它启动的 `vmrun` 或虚拟机进程。

## 卸载

```sh
sudo owohostctl uninstall            # 保留数据，以后重装可以接着用
sudo owohostctl uninstall -purge     # 连登录入口、权限组、记录、备注和配置一起删除，会再确认一次
```

> **`-purge` 会永久删除 `/var/lib/owohost-admin`**，里面有 SSH 证书颁发机构的密钥、签发记录和面板的 WireGuard 记录。还要用它们时，先[备份](备份与恢复)。不带 `-purge` 时，这个目录会保留。

两种情况都不删除 `/etc/wireguard`；WireGuard、防火墙和内网 DNS 按现有设置继续运行。

卸载会停用并删除面板的服务和程序。`owohost-guests` 只停用、**不停止**：停止它会立即把所有运行中的虚拟机关机。

## 下一步

- [首次配置](首次配置)
- [虚拟机管理](虚拟机管理)
- [主机访问](主机访问)：账户、SSH 证书、WireGuard、内网 DNS、防火墙、端口转发、动态域名
- [升级、回退与迁移](升级回退与迁移)
- [常见问题](常见问题)
