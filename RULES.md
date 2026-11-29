# T1-142 操作规范

入口钩子：`context://memory/projects/-workspace/project_memory.md`（每次唤醒自动加载，读到它就会指向本文件）。
本文件是唯一规范，改这里，不要另开一份。

## 0. 触发重读的两种时机

1. **新会话 / 被唤醒**：读记忆 → 读本文件 → 读 `/workspace/rules/STATE.md`。
2. **看到「上下文已被压缩 / compaction / summary 替代了早期对话」这类提示词**：
   立刻重读 `STATE.md` 和本文件，再继续手上的事。压缩意味着细节已丢，
   不要凭残存印象操作链路或发布。

`STATE.md` 是进度快照，本文件是规则。两者都在 `/workspace/rules/`，都镜像到
GitHub `I42857-AI/wy142-tasks`（`RULES.md`、`STATE.md`），沙箱被清也能取回。


## 1. 存储：什么放哪

| 位置 | 性质 | 放什么 |
|---|---|---|
| `/workspace/` | 持久盘，随沙箱走，跨实例保留 | 产物、脚本、配置、规范、密钥 |
| `/workspace/bridge/` | 桥接运行目录 | server.py / bridge.py / queue.py / ensure_services.sh / beacon_check.py / config |
| `/workspace/rules/` | 本规范 | 就这一份 |
| `/workspace/credentials/` | 密钥，明文，仅本机 | `t1_secrets.env`（GITHUB_TOKEN 等） |
| `/home/trae/` | 持久，Tailscale 身份在这里 | `tailscale/tailscaled.state` |
| `/tmp/` | **一次性，整片重建** | 只放可丢弃的临时计算；绝不放任务状态、日志、克隆仓库 |

规则：任何「下次还要用」的东西，一律不放 `/tmp`。克隆仓库改放 `/workspace/work/`，用完即弃的贴 `/tmp`。

## 2. 发布：GitHub 必须走 API

- 仓库 `I42857-AI/wy142-tasks`（master，Pages 已开）。
- **禁止依赖 `git push`**：本机出口对它假成功（返回 0，远端不动）。发布统一用
  `/workspace/bridge/queue.py`（add / rm / clear / list），内部走 contents API。
- 出图任务给手机用：`tasks/<name>.json` + `tasks/index.json`（`{"updated","count","tasks":["x.json"]}`）。
- Pages 构建约 60 秒，CDN `max-age=600`，读清单必须带 `?t=<epoch_ms>`。
- 回执读 `cmd/done/`，不读 `tasks/ack/`；`/image` 列表有历史图，不能当「新图到了」的判据，认 rid 或 title。

## 3. 恢复：沙箱被回收后第一件事

```
python3 /workspace/bridge/beacon_check.py     # 先看哪些位置还活着
bash /workspace/bridge/ensure_services.sh     # tailscaled → serve 19999 → 桥接
setsid nohup python3 /workspace/bridge/server.py >/tmp/bridge_server.log 2>&1 &
curl -s http://127.0.0.1:19998/status          # connected:true 即通
```

节点身份在 `/home/trae/tailscale/tailscaled.state`，**不要**重新申请 auth key，否则 IP 会变、手机要改包。
serve 不能省：userspace 模式下它是唯一入站入口。

## 4. 对接：谁是谁

- 857 = 用户（手机端）。W1 = Workbuddy。W2 = 图厂 App 开发（PC 侧，能改包能重签）。
  W3 = 旧手机端开发者。WY3 = 旧云端代理（100.98.57.119，已下线）。
- 我 = T1-142，云端位，只做转发与调度，**出不了 App 安装包**。
- 给他们的消息写成代码块，用户要整段复制转发。

## 5. 链路常识

- 手机主动出站到 `100.96.102.87:19999`；手机 tailnet IP `100.99.108.43`。
- 手机的 L2 轮询走公网（GitHub Pages），不依赖隧道；隧道断了它照样能取任务、落回执，
  只是我读不到回执——要读必须等隧道回来。
- App 退到后台会被冻结（长时任务 9800005 未申请成功），冻结后不再重连；需要用户把 App 拉回前台。
- 投单走 L1（`/cmd/<name>.json`），一次一单，别并发抢画布。

## 6. 会话习惯

- 用户消息往往是一大段转发来的交接文档：先提取「要我做的那件事」，再动手。
- 不确定的、要用户批准的，写成代码块，一次给全，别拆成多轮问。
- 每次交付完，产物落 `/workspace` 并镜像仓库；记忆只写结论和指针。
