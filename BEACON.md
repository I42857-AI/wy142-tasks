# T1-142 沙箱「安全位」实验 · 结果

实验：2026-11-29 14:10 铺 7 个信标 → 2026-11-30 23:07 复核（间隔约 33 小时，其间沙箱重启过）。

## 结果 3/7 存活

| 位置 | 状态 |
|---|---|
| /workspace/.t1-beacon/marker.json | ALIVE（mtime 仍 11-29） |
| /workspace/beacon-ws.txt | ALIVE |
| /home/trae/.t1-beacon/marker.json | ALIVE |
| /tmp/.t1-beacon/marker.json | gone（整片重建） |
| /var/tmp/.t1-beacon/marker.json | gone |
| /root/.t1-beacon/marker.json | gone |
| /data/.t1-beacon/marker.json | gone |

## 结论
持久卷只有 `/workspace` 和 `/home/trae`。`/root`、`/data`、`/var/tmp`、`/tmp` 都在容器层，
实例一换即清。进程同样不保留（tailscaled、bridge server 均需重拉）。

副作用确认：`/home/trae/tailscale/tailscaled.state` 跨重启存活 → 节点身份可原地恢复，
不需要新 auth key，手机端零改动。

## 规矩
- 长期数据：`/workspace`（产物、代码、配置）或 `/home/trae`（进程身份类）。
- 一次性数据：其余任何路径。
- 每次重启先跑 `ensure_services.sh`，再 `setsid nohup python3 server.py`。
