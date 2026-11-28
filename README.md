# wy142-tasks

T1-142 ↔ WY142 任务传输队列。只有 json，不放任何密钥。

- `tasks/index.json` 云端写，手机读
- `tasks/<name>.json` 单条任务
- `tasks/ack/` 手机写回执（可选，需 fine-grained token）

拉取请带 cache buster：`?t=<epoch_ms>`（CDN 缓存 max-age=600）。
