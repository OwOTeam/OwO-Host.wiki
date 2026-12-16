面板的网页完全通过下面这些接口工作，你也可以用脚本调用它们。所有路径以 `/api/v1` 开头。实现在 `internal/httpapi`。

> 接口为网页服务，不承诺对外稳定。字段可能随版本增加；结构有不兼容的变化时才会提高 `schemaVersion` 或路径版本。

## 通用约定

- **版本**：响应带 `"schemaVersion": 1`。前端遇到别的值会拒绝显示。
- **错误**：`{"error": "camelCaseCode"}`，有时附带 `detail` 或 `message`。例如 `loginRequired`、`elevationRequired`、`agentOff`。
- **登录**：设了管理员密码后，除 `GET /session`、`POST /login`、`GET /title` 外，所有接口都要带会话 Cookie `owohost_session`（HttpOnly、SameSite=Strict，HTTPS 下带 Secure），否则 401。
- **主机名**：请求的 `Host` 必须是面板认识的地址或 `-host` 加入的域名，否则 421。
- **跨站保护**：所有写请求经过 Go 标准库的跨源保护，浏览器里来自别的网站的请求会被拒绝。
- **长操作**：克隆、快照等返回 202，前端再轮询进度；已开始的修改不会因为关闭页面而中断。

表中标记：

- **密码**：只有设置了管理员密码才注册这个接口。
- **验证**：需要先 `POST /elevate` 重新输入管理员密码，否则 403 `elevationRequired`。
- **确认名**：对受保护的虚拟机，请求体里要带 `confirm` 字段，值为虚拟机名称。

## 会话与设置

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /session` | 是否需要登录、是否已登录 | |
| `POST /login`、`POST /logout` | 登录、退出 | 密码 |
| `POST /elevate` | 重新输入管理员密码，开启一段时间的高权限操作 | 密码 |
| `GET /settings` | 设置页需要的信息 | |
| `POST /settings/password` | 改管理员密码，请求体带当前密码 | 密码 |
| `GET /title`、`PUT /title` | 面板标题（读取不需要登录） | |
| `GET /settings/listen` | 当前和可选的监听地址 | 密码 |
| `POST /settings/listen` | 换监听地址，进入 90 秒试用 | 密码、验证 |
| `POST /settings/listen/confirm`、`…/revert` | 保留或撤销新地址 | 密码 |
| `GET /settings/vmrest`、`POST /settings/vmrest` | 查看、设置 vmrest 账号 | 密码；设置需验证 |

## 虚拟机

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /inventory` | 虚拟机清单快照：来源、状态、更新时间、每台虚拟机 | |
| `GET /vms/{id}/network` | 网卡、VMnet、MAC、客户机 IP | |
| `GET /vms/usage`、`GET /vms/{id}/usage` | CPU、内存、磁盘、网络用量 | |
| `POST /vms/{id}/power` | 电源操作 | 密码、确认名 |
| `PUT /vms/{id}/note` | 写备注 | 密码 |
| `POST /groups`、`PUT/DELETE /groups/{id}`、`PUT /vms/{id}/group` | 分类管理 | 密码 |
| `GET /manage` | 能否新建、虚拟机目录、镜像目录 | 密码 |
| `POST /vms` | 新建虚拟机 | 密码 |
| `DELETE /vms/{id}` | 删除虚拟机 | 密码、确认名 |
| `GET/POST /vms/{id}/clone` | 克隆进度、开始克隆（202） | 密码 |
| `POST /vms/{id}/maintenance` | 维护操作（升级虚拟硬件、安装 VMware Tools、整理磁盘等） | 密码、确认名 |
| `POST /vms/register` | 登记已有虚拟机（`.vmx` 必须在虚拟机目录里） | 密码 |
| `GET/POST /vms/{id}/config` | 读取、修改硬件配置 | 密码、确认名 |
| `GET /vms/{id}/snapshots` | 快照列表 | 密码 |
| `POST /vms/{id}/snapshots`、`…/snapshots/revert`、`…/snapshots/delete` | 拍快照、恢复、删除（202） | 密码 |

## 镜像、目录与虚拟网络

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /images`、`PUT /images/{name}`、`DELETE /images/{name}` | 系统镜像列表、上传、删除 | 密码 |
| `GET /places`、`PUT /places` | 新虚拟机存放位置 | 密码；修改需验证 |
| `GET /networks` | VMnet 列表 | 密码 |
| `PUT/DELETE /networks/{vmnet}/forwards/{protocol}/{port}` | NAT 网络的端口转发 | 密码 |

## 宿主机

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /host`、`GET /host/events` | 宿主机快照；后者是 SSE，每次变化推送完整快照 | |
| `GET /devices`、`GET /devices/events` | USB、PCI 设备；后者是 SSE | |
| `GET /hardware` | 硬件概况（主板、处理器、显卡、内存条） | |
| `GET /host/drives` | 硬盘健康和温度 | 密码 |
| `GET /host/processes` | 占用最高的进程 | 密码 |
| `GET /cli` | 命令行手册 | |

## 记录、告警与更新

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /operations?vm=&limit=` | 操作记录，`limit` 最大 500、默认 100，`vm` 只看一台 | |
| `GET /alerts` | 当前告警、渠道状态、历史 | |
| `POST /alerts/test` | 向所有渠道发测试消息 | 密码 |
| `GET /alerts/email`、`PUT /alerts/email`、`POST /alerts/email/test` | 邮件设置、保存、试发 | 写入需密码 |
| `GET /update`、`POST /update/check` | 版本信息、立即检查 | |
| `POST /update/install`、`POST /update/restart` | 下载安装、重启 | 密码 |

## 网页终端（需要 `terminal` 开启）

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /terminal/targets` | 可打开的 shell 和 SSH 目标 | 密码 |
| `POST /terminal/sessions` | 打开终端 | 密码、验证 |
| `GET /terminal/sessions/{id}/io` | 终端的 WebSocket | 密码 |
| `DELETE /terminal/sessions/{id}` | 关闭终端 | 密码 |
| `POST /connections`、`PUT/DELETE /connections/{id}` | 保存的 SSH 连接 | 密码、验证 |
| `GET /keys`、`POST /keys`、`DELETE /keys/{id}`、`POST /keys/authorized`、`POST /keys/authorized/remove` | 密钥对和 `authorized_keys` | 密码；修改需验证 |

## 端口转发与动态域名

| 方法和路径 | 说明 | 标记 |
|---|---|---|
| `GET /forwards`、`POST /forwards/{id}/probe` | 转发列表和状态、探测一条 | 密码 |
| `POST /forwards/check`、`POST /forwards`、`PUT/DELETE /forwards/{id}` | 预检、添加、修改、删除 | 密码、验证 |
| `GET /ddns`、`POST /ddns/check`、`GET /ddns/zones` | 状态、立即检查、可选域名 | 密码 |
| `PUT/DELETE /ddns/token`、`PUT /ddns/interval`、`POST /ddns/records`、`PUT/DELETE /ddns/records/{id}` | Cloudflare 令牌、检查间隔、记录 | 密码、验证 |

## 主机访问（转发给特权服务）

`GET /admin` 返回特权服务是否在运行、提供哪些功能。下面的路径都以 `/api/v1/admin` 开头，原样转发给 `owohost admin-agent` 的 `/v1/...`。特权服务没开时返回 503 `agentOff`。所有写操作都需要**密码、验证**，并写入操作记录。

| 区域 | 路径 |
|---|---|
| WireGuard | `GET /wireguard`；`POST /wireguard/install`；`POST /wireguard/interfaces`；`PUT/DELETE /wireguard/interfaces/{name}`；`POST …/{name}/service`；`POST …/{name}/peers`；`PUT/DELETE …/{name}/peers/{id}`；`POST …/peers/{id}/config`、`…/rotate`；`GET/POST …/{name}/adopt`；`GET …/{name}/diagnose`；`POST …/{name}/repair` |
| 账户 | `GET /accounts`；`POST /accounts/users`；`DELETE /accounts/users/{name}`；`PUT …/{name}/ssh`、`…/password`；`GET/PUT …/{name}/keys`；`POST /accounts/groups`；`DELETE /accounts/groups/{name}`；`POST /accounts/groups/{name}/members` |
| SSH 证书 | `GET /certs`；`POST /certs/ca`；`POST /certs`；`POST /certs/{serial}/revoke` |
| 防火墙 | `GET /firewall`；`PUT /firewall`（开始 90 秒试用）；`POST /firewall/confirm`、`/firewall/revert` |
| 系统事件 | `GET /events` |
| 系统服务 | `GET /services`；`GET /services/{name}/logs`；`POST /services/{name}`（启停，只限名单内的服务） |

## 用脚本调用的例子

```sh
base=https://192.168.1.10:8780
curl -sk -c jar -H "Content-Type: application/json" \
  -d '{"password":"你的管理员密码"}' $base/api/v1/login
curl -sk -b jar $base/api/v1/inventory
```

`-k` 跳过自签证书校验，只在你确认地址无误时使用；更好的做法是让 curl 信任面板的证书（`--cacert`）。写请求还需要通过跨站保护：从脚本发起时不要带 `Origin` 头，或让它和面板地址一致。
