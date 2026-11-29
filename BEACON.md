# T1-142 沙箱「安全位」信标实验

起点：2026-11-29 14:10（Asia/Shanghai），沙箱刚被回收过一次。

## 已观测事实
- `/workspace` 未整体保留：11-29 重置后只剩 `bridge/`、`credentials/`、`agreements/`，
  之前几十个目录（WY3 交付包、协议文档等）全部消失。
- `/home/trae/tailscale/tailscaled.state` 存活 → 本节点身份未丢，可原地恢复回 100.96.102.87。
- 外部永存位：本仓库、云端记忆 `context://memory/projects/-workspace/`。

## 信标
7 处，内容均为 `{"marker": "T1-142-BEACON", "created": "<ISO 时间>"}`：

| 位置 | 类型 |
|---|---|
| /workspace/.t1-beacon/marker.json | 用户可见盘，子目录 |
| /workspace/beacon-ws.txt | 用户可见盘，根文件 |
| /home/trae/.t1-beacon/marker.json | 家目录 |
| /tmp/.t1-beacon/marker.json | 临时 |
| /var/tmp/.t1-beacon/marker.json | 半持久临时 |
| /root/.t1-beacon/marker.json | root 家目录（sudo 读） |
| /data/.t1-beacon/marker.json | /data（sudo 读） |

## 怎么判
重启后第一件事：

    python3 /workspace/bridge/beacon_check.py

脚本若也随 `/workspace` 消失，用本文件表格手工 `ls` 一遍即可。

结论写回本文件 + 云端记忆，据此决定以后数据落点。
