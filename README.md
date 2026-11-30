# github-console 公开状态镜像

只放两份文件：

- `services.json`：由主仓库 `mirror.yml` 在状态变化时自动同步，两个 Worker 从这里读。
- `index.html`：终端页面镜像，供 GitHub Pages 使用。

主仓库：`rainbowcrr-sys/github-console`。这里不含任何令牌、口令或快照数据。
