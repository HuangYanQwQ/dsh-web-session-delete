# DSH 删除会话

在 DeepSeek Harness Web 侧栏打开目标会话的 `⋯` 菜单，选择「删除此会话」，再选择「永久删除」。删除范围是目标会话及其 DSH 子代理会话的本地日志。会话分叉拥有独立记录。

## 安装

适用于 DSH `0.2.2-rc.1` 的 `web` 配置和 JSONL 会话存储。在 DSH 的「插件」页面添加包名 `dsh-web-session-delete`，或运行以下命令。

```sh
dsh plugin --profile web add dsh-web-session-delete
```

如果此前通过本地包或 Git 安装过同一插件，从「插件」页面移除旧的本地或 Git 版本后再添加 npm 版。这两个来源使用同一个 DSH 插件 ID。

在 DSH 启用「自定义插件索引」后，也可将此链接添加到「发现」的索引源。[会话删除插件索引](https://cdn.jsdelivr.net/npm/dsh-web-session-delete@1.0.0/dsh-index.json)

## 删除行为

删除请求只接受 DSH 主机所有者的连接。确认后，插件会停止目标会话的轮次、后台任务和计划任务，关闭附属会话，获取 JSONL 写锁，再移除目标日志的所有格式版本。由其他进程持有的写锁会使请求失败。

本版本通过 Cordis 的会话生命周期效果关闭指定 Agent，因此安装版本固定。换用不同的 DSH 版本前需要重新验证该生命周期接口。

## 许可证

[MIT](LICENSE)。
