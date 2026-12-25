面板的网页完全通过下面这些接口工作，你也可以用脚本调用它们。所有路径以 `/api/v1` 开头。实现在 `internal/httpapi`，每个接口要的权限登记在 `permissions.go`。

> 接口为网页服务，不承诺对外稳定。字段可能随版本增加；结构有不兼容的变化时才会提高 `schemaVersion` 或路径版本。

## 通用约定

- **版本**：响应带 `"schemaVersion": 1`。前端遇到别的值会拒绝显示。
- **错误**：`{"error": "camelCaseCode"}`，有时附带 `detail` 或 `message`。例如 `loginRequired`、`forbidden`、`elevationRequired`、`agentOff`。
- **登录入口**：没带入口 Cookie `owohost_entry` 的请求一律 404，先打开一次 `https://地址:端口/<入口>` 拿到它，见[安全模型](安全模型#登录入口)。
- **登录**：除 `GET /session`、`POST /login`、`GET /title` 外，所有接口都要带会话 Cookie `owohost_session`（HttpOnly、SameSite=Strict，HTTPS 下带 Secure），否则 401。
- **权限**：按权限组检查，不够时 403 `forbidden`。没登记的接口只给超级管理员。
- **主机名**：请求的 `Host` 必须是面板认识的地址或 `-host` 加入的域名，否则 421。
- **跨站保护**：所有写请求经过 Go 标准库的跨源保护，浏览器里来自别的网站的请求会被拒绝；WebSocket 核对 `Origin`。
- **长操作**：克隆、快照等返回 202，前端再轮询进度；已开始的修改不会因为关闭页面而中断。

表中“权限”一栏：

- **登录**：任何登录的账户。
- **板块·级别**：例如“虚拟机·操作”，见[安全模型](安全模型#登录与权限)的权限表。超级管理员总是够。
- **超级**：只给超级管理员。

“其他”一栏：

- **验证**：需要先 `POST /elevate` 再输一次自己的密码，否则 403 `elevationRequired`；5 分钟有效。
- **确认名**：对受保护的虚拟机，请求体里要带 `confirm` 字段，值为虚拟机名称。

## 会话与设置

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /session` | 是否已登录；登录后带 `user`（`name`、`groups`、`super`）和各板块的级别 | 不需要登录 | |
| `POST /login` | `{"user","password"}` 登录。失败为 401 `wrongPassword`、403 `notAllowed`（不是超级管理员也不在权限组里）、429 `locked`、503 `authUnavailable`（登录服务没运行） | 不需要登录 | |
| `POST /logout` | 退出 | 登录 | |
| `POST /elevate` | 再输一次自己的密码，开启 5 分钟的高权限操作 | 登录 | |
| `GET /settings` | 设置页需要的信息 | 登录 | |
| `GET /components` | 页面要用的程序是否已安装：`{"components":[{"id","installed","canInstall","packages"}]}`。`vmware` 只检测不安装；其余由特权服务报告，安装见下面的“组件” | 登录 | |
| `GET /guide`、`PUT /guide` | 当前账户自己的等级和看过的提示（v0.13 起）：`{"tier":"basic\|standard\|full","done","ignoreVmware","lookSeen"}`。`done` 是看过新手引导，`ignoreVmware` 是不再提醒没装 VMware（v0.17 起），`lookSeen` 是看过新界面说明（v0.18 起）。`PUT` 只改带上的字段。错误码 `invalid`、`saveFailed`。只影响界面，不影响接口权限 | 登录 | 不写操作记录 |
| `GET /overview` | 当前账户自己的概览（v0.19 起）：`{"widgets":null 或 [{"id","size"}],"devices":[{"name","mac"}]}`。`widgets` 为 `null` 表示默认布局；`size` 是 `narrow`、`half` 或 `full`。v0.20 起还可能有 `look`、`lookAt`（同步的外观和改动时间）、`from`（布局来自哪台面板）；超级管理员另有 `nodes`（已配对的面板和同步状态：`id`、`name`、`online`、`auto`、`look`、`devices`、`problem`、`at`）和 `previous`（可以换回的内容：`from`、`at`，v0.21 起还有 `layout`、`devices`，表示会换回哪些） | 登录 | |
| `PUT /overview/layout` | `{"widgets":null 或 […]}`，最多 40 个，空列表是空页面。返回同 `GET /overview`；错误码 `invalid`、`saveFailed` | 登录 | 不写操作记录 |
| `PUT /overview/devices` | `{"devices":[…]}`，概览里的唤醒设备，最多 50 台。返回和错误码同上 | 登录 | 不写操作记录 |
| `PUT /overview/look` | `{"theme","style","lang","adapter"}`，要同步的外观（v0.20 起） | 登录 | 不写操作记录 |
| `POST /overview/sync` | 马上和已同步的面板比较一次，最多等 4 秒（v0.20 起）。返回同 `GET /overview` | 超级 | 不写操作记录 |
| `PUT /overview/sync/{id}` | 打开和一台面板的自动同步，或修改同步的内容（v0.20 起）：`{"look","devices","use"}`，`use` 为空、`mine` 或 `theirs`。两边不同而没写 `use` 时 409 `differs`，带 `mineAt`、`theirsAt` | 超级 | |
| `DELETE /overview/sync/{id}` | 关闭自动同步，两边都停（v0.20 起） | 超级 | |
| `POST /overview/sync/{id}` | 只复制一次（v0.20 起）：`{"look","devices","to"}`，`to` 为 `true` 时复制到对方，否则从对方复制 | 超级 | |
| `POST /overview/undo` | 换回被对方替换的布局（v0.20 起），以及唤醒设备（v0.21 起） | 超级 | 不写操作记录 |
| `GET /title`、`PUT /title` | 面板标题（读取不需要登录） | 修改：系统·管理 | |
| `GET /settings/entry`、`PUT /settings/entry` | 查看、更换登录入口；换后所有会话结束 | 系统·查看；更换：系统·管理 | 更换需验证 |
| `GET /settings/listen` | `{"current":[地址…],"port","waiting":[还打不开的地址…],"options":[{"ip","interface"}],"max","pending"}`；只列本机和局域网地址 | 系统·查看 | |
| `POST /settings/listen` | `{"addresses":[地址…],"port"}`：换监听地址（1 到 4 个本机或局域网地址，公网地址返回 400 `invalid`）或端口，进入 90 秒试用 | 系统·管理 | 验证 |
| `POST /settings/listen/confirm`、`…/revert` | 保留或撤销新地址。面板还没换到新地址时，保留返回 409 `notYet`；没有在试用时，撤销不做任何事（v0.21.1 起） | 系统·管理 | |
| `GET /settings/vmrest`、`POST /settings/vmrest` | 查看、设置 vmrest 账号 | 系统·查看；设置：系统·管理 | 设置需验证 |
| `GET /access`、`PUT /access` | 权限组，以及可选的用户和用户组。`GET` 返回 `revision`；`PUT` 带上它时，别人已经改过就返回 409 `changed`（v0.21.1 起） | 超级 | 修改需验证 |

同步概览的错误码：`noAccount`（对方没有同名的超级管理员）、`outdated`（对方版本太旧）、`unreached`（没有应答）、`notLinked`、`notFound`、`differs`、`syncInvalid`、`saveFailed`；v0.21 起还有 `clockAhead`（两台主机的时间相差太多）和 `tooFast`（请求太多）。

## 虚拟机

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /inventory` | 虚拟机清单快照：来源、状态、更新时间、每台虚拟机 | 虚拟机·查看 | |
| `GET /vms/{id}/network` | 网卡、VMnet、MAC、客户机 IP | 虚拟机·查看 | |
| `GET /vms/usage`、`GET /vms/{id}/usage` | CPU、内存、磁盘、网络用量 | 虚拟机·查看 | |
| `POST /vms/{id}/power` | 电源操作。正常关机、重启时 VMware Tools 没在运行返回 409 `noTools`（v0.22 起） | 虚拟机·操作 | 确认名 |
| `GET /vms/{id}/prompt` | 虚拟机关机途中在等的提示（v0.22 起）：`{"prompt"}`，没有时为空 | 虚拟机·查看 | |
| `POST /vms/{id}/release` | 释放卡住的虚拟机（v0.22 起）：`{"action":"release"}` 重启 vmrest，`{"action":"end","confirm"}` 结束虚拟机进程（仅 Linux）。错误码：`notStuck`、`stillStuck`、`vmrestUnmanaged`、`confirmRequired` | 虚拟机·操作 | 受保护的结束进程要确认名 |
| `GET /vms/{id}/console` | `{"enabled","running","pointer"}`：控制台是否开启、虚拟机是否在运行、鼠标设置是否齐全（`pointer` 为 v0.22 起） | 虚拟机·操作 | |
| `GET /vms/{id}/console/ws` | 控制台的 WebSocket，二进制帧是 VNC 数据。打不开时 409 `consoleOff`、`notRunning`，或 502 `unreachable`、`authFailed` | 虚拟机·操作 | |
| `PUT /vms/{id}/console/size` | 改客户机的分辨率（v0.16 起）：`{"width","height"}`，宽 320–7680、高 200–4320。错误码：400 `invalidSize`，409 `noTools`（客户机没有 VMware Tools 或还没启动）、`notRunning`，501 `unsupported`（没有 `vmcli`），502 `screenFailed` | 虚拟机·操作 | 不写操作记录 |
| `PUT /vms/{id}/note` | 写备注 | 虚拟机·操作 | |
| `PUT /vms/{id}/group` | 把虚拟机移到某个分类 | 虚拟机·操作 | |
| `POST /groups`、`PUT/DELETE /groups/{id}` | 新建、改名、删除分类 | 虚拟机·操作 | |
| `GET /manage` | 能否新建、虚拟机目录、镜像目录 | 虚拟机·查看 | |
| `POST /vms` | 新建虚拟机。Windows 11 必须带 `"acknowledged":true`，表示用户已了解没有 TPM 的影响，否则 400 `limitsNotAccepted`；再带 `"windows":{"edition","user"}` 就自动安装（v0.16 起）。虚拟机已创建但没能开机时，回应里有 `startError` | 虚拟机·管理 | |
| `DELETE /vms/{id}` | 删除虚拟机。还有链接克隆在用时 409 `hasClones`，`clones` 是它们的名称 | 虚拟机·管理 | 确认名 |
| `GET/POST /vms/{id}/clone` | 克隆进度、开始克隆（202） | 虚拟机·查看；开始：虚拟机·管理 | |
| `GET/POST /vms/{id}/maintenance` | 维护的进度；开始维护（升级虚拟硬件、安装 VMware Tools、整理或压缩磁盘）。整理和压缩返回 202，在后台进行（v0.17 起）。安装 VMware Tools 在光盘放进光驱后就返回，不等客户机里装完 | 虚拟机·查看；开始：虚拟机·管理 | 确认名 |
| `POST /vms/register` | 登记已有虚拟机。`.vmx` 必须在虚拟机目录里；Linux 上文件要属于运行面板的用户，文件夹属于它或 root，否则 409 `notOwned`（v0.21 起） | 虚拟机·管理 | |
| `GET/POST /vms/{id}/config` | 读取、修改硬件配置（包括网页控制台开关）。含磁盘扩容时返回 202，进度见 `…/maintenance` | 虚拟机·查看；修改：虚拟机·管理 | 确认名 |
| `GET /vms/{id}/snapshots` | 快照列表 | 虚拟机·查看 | |
| `POST /vms/{id}/snapshots`、`…/snapshots/revert`、`…/snapshots/delete` | 拍快照、恢复、删除（202）。还有链接克隆在用的快照不能删除：409 `hasClones` | 虚拟机·管理 | 恢复、删除要确认名 |

## 镜像、目录与虚拟网络

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /images`、`PUT /images/{name}`、`DELETE /images/{name}` | 系统镜像列表、上传、删除。上传的错误码（v0.21 起）：429 `tooManyUploads`（已有 3 个在传）、507 `noSpace`（磁盘放不下）、400 `stalled`（60 秒没有新数据） | 虚拟机·查看；上传、删除：虚拟机·管理 | |
| `GET /images/{name}/windows` | 镜像里的 Windows 11 版本（v0.16 起）：`editions`（`index`、`name`、`id`）、`language`、`build`。不是 x64 的 Windows 11 时 422 `notWindows11` | 虚拟机·管理 | |
| `GET /places`、`PUT /places` | 新虚拟机存放位置 | 虚拟机·查看；修改：超级（v0.21 之前是虚拟机·管理） | 修改需验证 |
| `GET /networks` | VMnet 列表 | 虚拟机·查看 | |
| `PUT/DELETE /networks/{vmnet}/forwards/{protocol}/{port}` | NAT 网络的端口转发。端口已有转发时 409 `exists`，带 `"replace":true` 才替换（v0.17 起） | 虚拟机·管理 | |

## 宿主机

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /host`、`GET /host/events` | 宿主机快照；后者是 SSE，每次变化推送完整快照 | 监控·查看 | |
| `GET /devices`、`GET /devices/events` | USB、PCI 设备；后者是 SSE | 监控·查看 | |
| `GET /devices/usb-changes?after=<编号>` | 编号之后的 USB 接入和移除，最多留最近 50 条；`after=0` 只返回最新编号 | 监控·查看 | |
| `GET /hardware` | 硬件概况（主板、处理器、显卡、内存条） | 监控·查看 | |
| `GET /host/drives` | 硬盘健康、温度和详情（全部计数、SMART 属性表、自检记录） | 监控·查看 | |
| `GET /host/processes` | 占用最高的进程 | 监控·查看 | |
| `GET /cockpit` | `{"url"}`：本机 Cockpit 的地址，没有时为空 | 监控·查看 | |
| `GET /cli` | 命令行手册 | 登录 | |

## 灯光、蜂鸣器、计划任务与节点

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /rgb` | 灯光设备和当前颜色；OpenRGB 不在时 `available` 为 false | 监控·查看 | |
| `PUT /rgb/{id}` | `{"action":"off"}`、`{"action":"color","color":"#rrggbb"}` 或 `{"action":"mode","mode":"名称"}` | 主机访问·管理 | 验证 |
| `PUT /rgb/alert` | 告警联动：`{"enabled","color","level"}`，`level` 是 `critical` 或 `warning` | 主机访问·管理 | 验证 |
| `GET /buzzer`、`PUT /buzzer`、`POST /buzzer/test` | 蜂鸣器设置、保存、试听 | 系统·查看；写入：系统·管理 | 写入需验证 |
| `GET /schedules` | 计划任务和上次运行的结果：`{"tasks":[…],"now","next":{"<任务 ID>":"<时间>"}}`。`next` 是下次开始的时间，暂停的任务没有；`now` 和 `next` 带宿主机的时区（v0.19 起） | 虚拟机·查看 | |
| `POST /schedules`、`PUT/DELETE /schedules/{id}` | 任务：`name`、`kind`（`vm` 或 `wol`）、`vmId` 和 `action`，或 `mac`；`at`、`days`、`enabled`；受保护的虚拟机带 `confirm` | 虚拟机·管理 | 验证 |
| `POST /schedules/wake` | `{"mac"}`，立即发送唤醒包 | 虚拟机·管理 | 验证 |
| `GET /peers` | 本面板、已配对的节点和状态、留言、发现的面板 | 系统·查看 | |
| `POST /peers/code`、`DELETE /peers/{id}` | 生成配对码、取消配对 | 系统·管理 | 验证 |
| `POST /peers/check` | 配对第一步（v0.21 起）：`{"url","fingerprint"}` → `{"url","fingerprint"}`，读取那个地址的证书指纹，不发送配对码。请求里的 `fingerprint` 可省略，是对方广播的指纹；不同时 409 `certMismatch` | 系统·管理 | 验证 |
| `POST /peers` | 配对第二步：`{"url","fingerprint","code"}`。`fingerprint` 是核对过的指纹，从 v0.21 起必填；对方出示别的证书时 409 `certChanged`，配对码不会发出 | 系统·管理 | 验证 |
| `POST /peers/{id}/certificate` | 接受节点的新证书（v0.17 起）：`{"fingerprint","password"}`；不是正在等待确认的证书时 409 `certChanged` | 系统·管理 | 每次都要密码 |
| `POST /peers/{id}/messages`、`POST /peers/read` | 留言、标为已读 | 系统·管理 | |
| `POST /backups/delete` | 删除面板的一份备份：`{"id","password"}` | 系统·管理 | 每次都要密码 |

节点之间互相调用的接口在 `/peer/v1/` 下（`pair`、`status`、`messages`，v0.20 起还有 `overview`），用配对时交换的令牌，不走浏览器的登录；没有有效令牌时一律 404。

## 记录、告警与更新

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /operations?vm=&limit=` | 操作记录，`limit` 最大 500、默认 100，`vm` 只看一台；每条带 `user` | 虚拟机·查看 | |
| `GET /alerts` | 当前告警、渠道状态、历史 | 监控·查看 | |
| `POST /alerts/test` | 向所有渠道发测试消息 | 系统·管理 | |
| `GET /alerts/thresholds`、`PUT /alerts/thresholds` | 性能阈值，整体读取和替换：`{"schemaVersion","host","vms"}`，每条规则 `{"enabled","value","duration","severity"}` | 系统·查看；修改：系统·管理 | |
| `GET /alerts/notices`、`PUT /alerts/notices` | 哪些通知也发到告警渠道（USB 接入和移除） | 系统·查看；修改：系统·管理 | |
| `GET /alerts/email`、`PUT /alerts/email`、`POST /alerts/email/test` | 邮件设置、保存、试发。`password` 留空表示沿用已保存的；服务器、端口、加密方式或用户名改了却没带密码时，400 `passwordNeeded`（v0.21 起） | 系统·查看；写入：系统·管理 | |
| `GET /update` | 版本信息 | 系统·查看 | |
| `POST /update/check`、`POST /update/install`、`POST /update/restart` | 立即检查、下载安装、重启 | 系统·管理 | |

## 网页终端（需要 `terminal` 开启）

全部只给超级管理员。

| 方法和路径 | 说明 | 其他 |
|---|---|---|
| `GET /terminal/targets` | 可打开的 shell 和 SSH 目标 | |
| `POST /terminal/sessions` | 打开终端 | 验证 |
| `GET /terminal/sessions/{id}/io` | 终端的 WebSocket | |
| `DELETE /terminal/sessions/{id}` | 关闭终端 | |
| `POST /connections`、`PUT/DELETE /connections/{id}` | 保存的 SSH 连接 | 验证 |
| `GET /keys`、`POST /keys`、`DELETE /keys/{id}`、`POST /keys/authorized`、`POST /keys/authorized/remove` | 密钥对和 `authorized_keys` | 修改需验证 |

## 端口转发与动态域名

| 方法和路径 | 说明 | 权限 | 其他 |
|---|---|---|---|
| `GET /forwards` | 转发列表和状态 | 主机访问·查看 | |
| `POST /forwards/{id}/probe` | 立即探测一条转发 | 主机访问·管理 | |
| `POST /forwards/check`、`POST /forwards`、`PUT/DELETE /forwards/{id}` | 预检、添加、修改、删除 | 主机访问·管理 | 验证 |
| `GET /ddns`、`GET /ddns/zones` | 状态、可选域名 | 主机访问·查看 | |
| `POST /ddns/check` | 立即检查公网地址 | 主机访问·管理 | |
| `GET /wireguard/endpoints` | WireGuard 对外地址的候选：`{"choices":[{"address","public","interface","router"}],"default"}`；本机没有公网 IPv4 时会向外查询路由器的公网 IPv4 | 主机访问·查看 | |
| `PUT/DELETE /ddns/token`、`PUT /ddns/interval`、`POST /ddns/records`、`PUT/DELETE /ddns/records/{id}` | Cloudflare 令牌、检查间隔、记录 | 主机访问·管理 | 验证 |

## 主机访问（转发给特权服务）

`GET /admin` 返回特权服务是否在运行、当前账户能打开哪些页面。下面的路径都以 `/api/v1/admin` 开头，原样转发给 `owohost admin-agent` 的 `/v1/...`。主机访问管理没开时返回 503 `agentOff`；特权服务比面板旧时返回 `agentOld`。所有写操作都需要**验证**，并写入操作记录。

| 区域 | 路径 | 权限 |
|---|---|---|
| WireGuard | `GET /wireguard`；`POST /wireguard/interfaces`（可带 `address6`，网关可带 `lanCidr6`）；`PUT/DELETE /wireguard/interfaces/{name}`（`PUT` 可带 `address6`、`lanCidr6`，空字符串表示去掉）；`POST …/{name}/service`；`POST …/{name}/peers`；`PUT/DELETE …/{name}/peers/{id}`；`POST …/peers/{id}/config`、`…/rotate`；`GET/POST …/{name}/adopt`；`GET …/{name}/diagnose`；`POST …/{name}/repair` | 主机访问·查看；修改：主机访问·管理 |
| WireGuard 客户端（v0.12 起） | `GET /wireguard` 多了 `clients` 和 `resolvconf`；`POST /wireguard/clients`（手动填写的设置）和 `POST /wireguard/clients/import`（`{"name","config"}`）返回 `{"name","publicKey"}`；`PUT/DELETE /wireguard/clients/{name}`；`POST …/clients/{name}/service`（`{"action":"start"\|"stop"\|"enable"\|"disable"}`）；`POST …/clients/{name}/adopt`；`GET …/clients/{name}/diagnose`。配置里有不接受的字段时 400 `configKey`，`detail` 是字段名；全局隧道 20 秒内没握手 502 `noHandshake`，断开也失败时 `noHandshakeStillUp` | 同上 |
| 内网 DNS（Linux，v0.14 起） | `GET /dns`（设置、记录和状态）；`PUT /dns`（`{"enabled","interfaces":[{"name","clientDns"}],"suffix","upstreams"}`，停用只需 `{"enabled":false}`）；`POST /dns/records`（`{"records":[…]}`，一条或多条，每条 `name`、`address`、`address6`、`below`、`comment`、`group`、`enabled`）；`PUT/DELETE /dns/records/{name}`；`GET /dns/diagnose`，带 `?name=` 时只查询一个域名。53 端口被占用时 `dnsPortTaken`，改动后不能工作并已恢复时 `dnsFailed` | 同上 |
| 内网 DNS 分组（v0.15 起） | `POST /dns/groups`（`{"name","names"}`）；`PUT /dns/groups/{name}`（`name` 改名，`names` 是组内全部记录，`enabled` 整组启停，没写的不变）；`DELETE /dns/groups/{name}`（解散，记录保留） | 同上 |
| 系统日志（Linux） | `GET /logs/{kind}`，`kind` 是 `ssh`、`sudo`、`sessions`、`system`、`kernel`、`packages`、`boots`；查询参数 `range`、`priority`、`unit`、`q` | 主机访问·查看 |
| 存储清理（Linux） | `GET /cleanup`；`POST /cleanup/{id}` 清理一类 | 主机访问·查看；清理：主机访问·管理 |
| Cockpit（Linux） | `GET /cockpit`；`POST /cockpit/install` | 同上 |
| 备份（Linux） | `GET /backups`；删除走上面的 `POST /api/v1/backups/delete` | 系统·查看 |
| 组件（Linux） | `POST /components/{id}/install`（`id`：`wireguard`、`dnsmasq`、`nftables`、`smartmontools`）；用 apt 安装，已装时不做事。未知组件 404 `notFound`，没有 apt 501 `noApt`，已有别的软件包任务 409 `packagesBusy` | 主机访问·管理 |
| 账户 | `GET /accounts`；`POST /accounts/users`；`DELETE /accounts/users/{name}`；`PUT …/{name}/ssh`、`…/password`；`GET/PUT …/{name}/keys`；`POST /accounts/groups`；`DELETE /accounts/groups/{name}`；`POST /accounts/groups/{name}/members`。改能取得 root 权限的账户（`GET /accounts` 里 `privileged` 为 `true`）要带 `current`（它自己的当前密码；sudo 从 v0.17 起，docker 等组从 v0.21 起），否则返回 `sudoPassword`、`sudoWrongPassword`、`sudoNoPassword` 或 `sudoLocked`；签发证书同样。非超级管理员改面板的运行用户或权限组里别人的密码、公钥，或为他们签发证书，返回 403 `superOnly`。v0.21.1 起：新建用户时宿主机上还有同名主目录，返回 409 `homeExists`，确认要接着用就带 `keepHome: true`；公钥的 `GET` 返回 `revision`，`PUT` 带上它时，别人已经改过就返回 409 `changed` | 同上 |
| SSH 证书 | `GET /certs`；`POST /certs/ca`；`POST /certs`；`POST /certs/{serial}/revoke`。列表里 `promoted` 为 `true` 的是[待核对](主机访问#ssh-证书linux)的证书（v0.21.1 起） | 同上 |
| 防火墙 | `GET /firewall`；`PUT /firewall`（开始 90 秒试用）；`POST /firewall/confirm`、`/firewall/revert`。`GET` 返回 `revision`，`PUT` 带上它时，别人已经改过就返回 409 `changed`（v0.21.1 起） | 同上 |
| USB 存储（Linux） | `GET /usb`；`POST /usb/mount`、`/usb/unmount`、`/usb/eject` | 监控·查看；挂载、卸载、弹出：监控·操作 |
| 硬盘 | `GET /disks` | 监控·查看 |
| 系统事件 | `GET /events` | 监控·查看 |
| 系统服务 | `GET /services`；`GET /services/{name}/logs`；`POST /services/{name}`（启停，只限名单内的服务） | 监控·查看；启停：监控·操作 |

## 用脚本调用的例子

```sh
base=https://192.168.1.10:8780
curl -sk -c jar -o /dev/null $base/<登录入口>           # 拿入口 Cookie
curl -sk -b jar -c jar -H "Content-Type: application/json" \
  -d '{"user":"你的用户名","password":"你的密码"}' $base/api/v1/login
curl -sk -b jar $base/api/v1/inventory
```

`-k` 跳过自签证书校验，只在你确认地址无误时使用；更好的做法是让 curl 信任面板的证书（`--cacert`）。写请求还需要通过跨站保护：从脚本发起时不要带 `Origin` 头，或让它和面板地址一致。密码会留在命令历史里，正式用时从文件或环境变量读。
