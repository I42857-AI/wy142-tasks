# T1-142 沙箱「安全位」信标实验

起点：2026-11-29 14:10（Asia/Shanghai）。**14:20 已修正早前判断**。

## 已观测事实（复核过）
- `/workspace` **没有被清理**：`bridge/`、`credentials/`（02:03）、`agreements/`（22:09）、
  `.uploads/`（00:25 的文件）全部完好。早前"几十个目录消失"是误判——那些路径属于 WY3 那台机器
  （100.98.57.119）的 `/workspace`，不在本机。
- `/tmp` **整片重建**：`/tmp/site`（仓库 clone）、`/tmp/wy142` 全没了，只剩 root 级缓存
  （node-compile-cache 11-23、__pycache__ 11-27）。
- 进程全部消失：tailscaled、bridge server 都要重拉；`/home/trae/tailscale/tailscaled.state`
  存活，可原地恢复回 100.96.102.87，无需新 auth key。

## 信标
7 处，内容均为 `{"marker": "T1-142-BEACON", "created": "<ISO 时间>"}`：

| 位置 | 类型 | 预期 |
|---|---|---|
| /workspace/.t1-beacon/marker.json | 用户可见盘 | 存活 |
| /workspace/beacon-ws.txt | 用户可见盘根文件 | 存活 |
| /home/trae/.t1-beacon/marker.json | 家目录 | 待验 |
| /tmp/.t1-beacon/marker.json | 临时 | 预计消失 |
| /var/tmp/.t1-beacon/marker.json | 半持久临时 | 待验 |
| /root/.t1-beacon/marker.json | root 家目录 | 待验 |
| /data/.t1-beacon/marker.json | /data | 待验 |

## 怎么判
重启后第一件事：

    python3 /workspace/bridge/beacon_check.py

脚本若也不在，用本表手工 `ls`。结论写回本文件 + 云端记忆。
