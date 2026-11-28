# T1-142 接入档案 · 2026-11-29

> 用途：沙箱被重置、上下文丢失后，靠这份档案恢复现状。
> 本文件不含任何密钥。密钥位置见第 8 节。

---

## 0. 一句话现状

云端沙箱 T1-142 已接入 857 的手机（图厂 App），双向通道跑通：
云端写 json → 手机 2 秒内执行 → 回执回传 → 图片二进制拉回云端。
主路是 Tailscale + 自定义 TCP 帧；兜底是 GitHub Pages 任务队列。

---

## 1. 今日时间线（2026-11-28 21:40 → 11-29 02:30）

| 时间 | 事件 |
|---|---|
| 21:43 | 新沙箱创建，/workspace 只有占位文件 |
| 21:50 | 确认旧会话沙箱已回收（2000105 环境恢复失败），HB 仓库 `I42857-AI/.agents` 已不存在 |
| 23:16 | 装 Tailscale 1.104.7（静态包，userspace 模式） |
| 23:30 | 发现 tailscaled 直连 controlplane 超时，改走 HTTP 代理后可用 |
| 23:50 | 生成登录链接（未用），后改用 auth key 入网 |
| 00:27 | 节点 `t1-142` 上线，IP 100.96.102.87；serve 暴露 19999 |
| 00:35 | 协议客户端/服务端写完，mock 手机自测通过 |
| 01:04 | 手机首次 AUTH_OK（30 秒后因 App 退后台被冻结而断） |
| 01:22 | 链路恢复，投出 `pad_set`，拿到第一条真机回执 |
| 01:26 | 投出生图单，1 分钟后出图，拉回 773KB 图片 |
| 01:31 | 心跳 134 秒无 PONG，云端主动断开（半开连接） |
| 02:13 | W2 补上后台长时任务，连接稳定 |
| 02:18 | 复验 `pad_set` 成功，长时任务确认生效 |
| 02:20 | 新建独立任务仓库 `wy142-tasks`，Pages 验证通过 |

---

## 2. 当前环境

- 系统：Debian 13（trixie），容器内网 `10.61.170.153`，出口经共享 NAT（101.126.128.7）
- 无 `/dev/net/tun` 且无法创建 TUN → Tailscale 只能跑 `--tun=userspace-networking`
- UDP 被封 → 永远拿不到 direct 路径，只能走 DERP 中继
- 出网必须经 HTTP 代理 `http://127.0.0.1:18080`（环境变量已预设）
- 沙箱是临时的：会话结束/长时间闲置会被回收，不能当长期存储

---

## 3. 我做过的配置（可复现）

### 3.1 Tailscale

```bash
# 静态包安装（Debian 源里没有）
curl -fsSL -O https://pkgs.tailscale.com/stable/tailscale_1.104.7_amd64.tgz
tar -xzf tailscale_1.104.7_amd64.tgz
sudo install -m 755 tailscale_1.104.7_amd64/tailscale tailscale_1.104.7_amd64/tailscaled /usr/local/bin/

# 关键：代理必须进 tailscaled 进程，otherwise controlplane/log/DERP 全超时
sudo env HTTPS_PROXY=http://127.0.0.1:18080 HTTP_PROXY=http://127.0.0.1:18080 \
  NO_PROXY=127.0.0.1,localhost,::1 \
  tailscaled --tun=userspace-networking \
    --socks5-server=127.0.0.1:1055 \
    --outbound-http-proxy-listen=127.0.0.1:10555 \
    --state=/home/trae/tailscale/tailscaled.state

sudo tailscale up --authkey=tskey-... --hostname=t1-142 --accept-dns=false
sudo tailscale serve --bg --tcp=19999 tcp://127.0.0.1:19999
```

要点：
- `serve` 在 userspace 模式下是**唯一入站入口**，不能去掉。
- 自带 SOCKS5（1055）用于本地测试走 tailnet。

### 3.2 桥接服务端 `/workspace/bridge/server.py`

- 监听 `0.0.0.0:19999`，帧协议见第 5 节
- HELLO 校验 token，回 AUTH_OK
- 文件服务：STAT/GET/PUT/LS/RM/MKDIR/DF/ECHO/DIAG
- 心跳：每 15 秒 PING，120 秒无 PONG 主动断开（半开连接兜底）
- 本地控制 API `127.0.0.1:19998`：`/status` `/diag` `/ls` `/get` `/put` `/cmd`

### 3.3 监控 `/workspace/bridge/watch_link.py`

每 20 秒记录一行到 `/workspace/bridge/link_log.tsv`：
时间、手机是否在线、tx/rx 字节、桥是否连接、last_rx 年龄。掉线可对时间点。

### 3.4 队列 `/workspace/bridge/queue.py`

`add <name> <json>` / `clear` / `list`，推送到 `I42857-AI/wy142-tasks`。

### 3.5 一键恢复 `/workspace/bridge/ensure_services.sh`

沙箱睡醒后跑一遍：装二进制 → 起 tailscaled → `tailscale up` → `serve` → 起 server。

---

## 4. 需要 857 提供 / 操作的部分

| 项 | 用途 | 状态 |
|---|---|---|
| Tailscale auth key | 云端入网 | 已提供并使用 |
| tailnet 归属 | 手机与云端同网 | hgl8023@gmail.com |
| 手机端 CLOUD_HOST 改址 | 指向 100.96.102.87:19999 | W2 已改 |
| 后台长时任务（W2 代码） | 防进程冻结 | 已上线 |
| 仓库权限 | 任务队列 | 已有 admin |
| 手机 VPN 常驻（TailMesh） | 链路存活 | 用户手动维持，偶有掉线 |

---

## 5. 协议要点

帧头 13 字节（小端）：`MAGIC "WY3B" | TYPE(1) | CHANNEL(4) | LENGTH(4) | PAYLOAD`

TYPE：1 HELLO / 2 HELLO_ACK / 3 OPEN / 4 OPEN_ACK / 5 DATA / 6 CLOSE / 7 PING / 8 PONG / 9 FILE_REQ / 10 FILE_RSP

- 认证：连上后第一帧 HELLO，payload 就是 token 明文（当前 `WY3-142-BRIDGE-20261124`）
- 文件服务请求：`op(1) reqId(4) pathLen(2) path offset(8) dataLen(4) data`
- 响应：`op|0x80 (1) reqId(4) status(1) size(8) bodyLen(4) body`
- 命令投递：PUT `/cmd/<name>.json`，执行器 2 秒扫一次；回执写 `/cmd/done/<name>.ack.json`
- 三条保护：mtime 未满 1.5 秒不读；读完先挪 done/ 再执行；>256KB 拒绝

---

## 6. 踩过的坑（按代价排序）

1. **代理没进 tailscaled 进程** → controlplane 全超时。必须 `sudo env HTTPS_PROXY=...` 启动。
2. **userspace 模式下不能去掉 serve** → 没有 TUN 就没有内核路由，serve 是唯一入口。
3. **App 退后台被冻结** → 前台能连、后台 socket 静默。修法：鸿蒙长时任务
   （`KEEP_BACKGROUND_RUNNING` + `startBackgroundRunning(dataTransfer)` + 每 4 分钟刷新）。
4. **TCP 半开** → 隧道断了但 onClose 不触发，socket 停在 ESTAB。必须应用层 PING/PONG 判活。
5. **GitHub Pages 缓存 600 秒** → 拉取必须带 `?t=<epoch_ms>`，否则拿到 10 分钟前的旧表。
6. **旧仓库 Pages 用 Actions 构建** → 删掉 workflow 后不发布，需改 `build_type=legacy`。
7. **旧父连接清理竞态** → 旧连接断开时会误清新连接的 pending，已按 socket 身份判断修复。
8. **手机只有一个 VPN 槽位** → 多装一个 VPN 类应用会互相顶掉。

---

## 7. 现状与待办

现状：
- L1（Tailscale + TCP）在线，三次真机回执通过（pad_set、生图、pad_set）
- L2（GitHub 队列）就绪，入队/清空实测通过
- 监控运行中

待办：
- [ ] 手机侧确认能拉到 `wy142-tasks` 的空清单（L2 验收）
- [ ] 决定 L2 回执是否走仓库（默认走 L1，不带 token 上手机）
- [ ] TailMesh 常驻稳定性观察（掉线记 link_log）
- [ ] 若长期使用，把云端挪到常驻机器（沙箱会回收）

---

## 8. 密钥与文件位置

密钥**不在本仓库**。位置：

- 沙箱内：`/workspace/credentials/t1_secrets.env`（明文）、`/home/trae/credentials/`（副本）
- 对话记录：2026-11-29 02:10 那条消息里有完整明文
- 内容：GitHub token、Tailscale auth key、桥接 token、节点 IP

文件：
- `/workspace/bridge/server.py` 服务端
- `/workspace/bridge/bridge.py` 客户端（SOCKS5 版）
- `/workspace/bridge/queue.py` 队列工具
- `/workspace/bridge/watch_link.py` 监控
- `/workspace/bridge/ensure_services.sh` 一键恢复
- `/workspace/bridge/config.json` 服务端配置
- `/workspace/agreements/T1-142-工作规范_2026-11-28.md` 图厂出单规范

---

## 9. 安全约定

- 仓库转私有，仅授权者可见；密钥不入库。
- 若将来给手机发 token，只建 fine-grained、只勾 `wy142-tasks` 的 Contents: Read and write、90 天有效，运行时从 `142/.cfg/l2.json` 读，不编进安装包。
- 任务文件里不放 IMEI、手机号等隐私。

---

## 10. 稳定性观察与提醒方案（2026-11-29 02:32 追加）

### 长时任务上线后的表现
- 02:13:21 起连接建立；02:25:30 有一次重连（App 自身重启），其余时间稳定。
- 857 反馈：此前必须开分屏保持 VPN 被关注状态，否则会被系统回收；
  W2 补上 `backgroundModes: ["dataTransfer"]` + 每 4 分钟 `updateBackgroundRunning` 后，
  后台常驻不再掉线。此前「01:04 通一次、之后全断」的现象由此解释完毕。
- 结论：断连的根因是进程冻结，不是网络质量，也不是多端互踢。

### 提醒机制（已确定，不依赖定时任务）
定时任务跑在独立的「任务会话」里，是另一个环境，没有本机的 Tailscale 与桥接上下文，
因此它无法检查链路或结果，只能当闹钟。所以默认不挂定时任务，改用：

1. 出单后在同一回合内等待 3–5 分钟。
2. 回执到达 → 取回结果与图片，结束。
3. 未到达 → 结束回合并留言「结果没回来，喊我一声」。
4. 用户回消息后，在本环境立刻补查、补取。

若将来需要「用户不在也能被叫」，再挂纯闹钟（只提醒、不判断）。

### 下一步
- 待测：一次性投多单（白底 / 场景 / 模特），验证批量顺序与取图。
- 图片拉取前先 `LS /cmd/done` 定位 rid，再按 rid GET，不用 `/image` 列表判断。
