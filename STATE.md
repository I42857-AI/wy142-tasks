# T1-142 当前状态快照

最后更新：2026-11-30 23:08（Asia/Shanghai）。每次重要进展后更新本文件，别等压缩。
读法：先读本文件，再看 `/workspace/rules/T1-142-规范.md` 决定怎么做。

## 一句话现状

桥接通了，队列是空的，下一步是跑三单真生图验收（白底 1:1 / 场景 3:4 / 模特 3:4）。

## 链路

- 云节点 `t1-142` = 100.96.102.87，serve 19999 → 127.0.0.1:19999，桥接 API 在 19998。
- 手机 tailnet `100.99.108.43`，App 前台时才连；退后台会被冻结（长时任务 9800005 未成功）。
- 手机连上后 `curl -s http://127.0.0.1:19998/status` 应返回 connected:true。
- 沙箱当天被回收过一次：进程全没、`/tmp` 清空、`/workspace` 无损，靠 tailscaled.state 原地恢复。

## 已经验证通过的能力

- L1 投单：写 `/cmd/<name>.json` → 2 秒内执行 → `cmd/done/<name>.ack.json`。实际出过图并取回。
- L1 直接调参：`{"tool":"pad_set","model":"5.5","ratio":"9:16"}` → 回执 ok。
- L2 队列：GitHub `wy142-tasks` → Pages → App 60 秒轮询 → 写 `/cmd/` → 同一执行器。t1_902 端到端通过。
- 图片取回：`/image/<rid>.jpg`，按 title 或 rid 认领；`/image` 列表不能当新图判据。

## 沙箱回收实验结论（11-30 23:07 出结果，间隔约 33 小时）

| 位置 | 结果 |
|---|---|
| `/workspace`（子目录、根文件） | **存活**，mtime 仍是 11-29 |
| `/home/trae` | **存活**（tailscaled.state 还在，11-29 13:59） |
| `/tmp` | 整片重建 |
| `/var/tmp` | 清空 |
| `/root` | 清空 |
| `/data` | 清空 |

结论：只有 `/workspace` 和 `/home/trae` 是持久卷；`/root`、`/data`、`/var/tmp`、`/tmp`
都在容器层，实例一换就没了。进程同样不保留，恢复靠 `ensure_services.sh`。
**所有「下次还要用」的东西只放 `/workspace` 或 `/home/trae`，其余一律视为一次性。**

## 待办

1. 三单真生图验收（等用户把 App 拉回前台，W2 可能随时重启 App）。
2. 等 W2 出包带：ack 里加 rid/文件名、l2_status 加 boot/pid、修长时任务申请失败。
3. ~~明天第一次唤醒跑 beacon_check~~ → 11-30 23:07 已跑，结论见上表。信标本身留着不再维护。
4. **等用户装 PC 端后，接收他本地的文件规范/技能库，按沙箱环境改造本规范与目录结构**；
   另一条路：他把技能库放进手机沙箱 `142/` 下，我通过 L1 文件服务直接读（需 App 在前台）。
   两条路都不急，用户主动发起。

## 关键路径

- 规范 `/workspace/rules/T1-142-规范.md`（镜像 `RULES.md`）
- 桥接代码 `/workspace/bridge/`（server.py、bridge.py、queue.py、ensure_services.sh、beacon_check.py）
- 密钥 `/workspace/credentials/t1_secrets.env`
- Tailscale 身份 `/home/trae/tailscale/tailscaled.state`
- 仓库 `I42857-AI/wy142-tasks`：`RULES.md`、`ARCHIVE-T1-142.md`、`BEACON.md`、`tasks/`

## 坑（踩过的）

- `git push` 假成功 → 只能走 API。
- Pages 缓存 600 秒 → 读清单必须带 `?t=<epoch_ms>`。
- 沙箱回收后 `ensure_services.sh` 里的 nohup 可能跟着会话一起被收 → 必须 `setsid` 再起一次 server.py。
- 手机 App 后台冻结 → 连不上不是网络问题。
