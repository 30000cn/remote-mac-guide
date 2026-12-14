# Claude Code 与 Codex 后台运行：SSH 断开、Mac 休眠和重启怎么处理

在远端 `tmux` 中启动程序后，本地 SSH 客户端可以退出或合盖。远端主机、`tmux` 服务和任务进程需要继续运行。第一次可以用首页的计时示例验证，重连后看断开期间是否仍有输出。[断线重连演示](../README.md#快速试一次断线重连) · [tmux 手册](https://man.openbsd.org/tmux)

## 让任务待在同一个远程会话中

SSH 登录远端后运行 `tmux new -s ai-work`。在新会话中进入项目根目录，启动 `claude` 或 `codex`。离开时按 `Ctrl+b`，松开后按 `d`，回到外层 shell，再断开 SSH。

回到同一台机器和同一个 macOS 用户后，用下面的命令接回。`tmux list-clients` 可以在有会话时检查是否还有其他终端附着。

```sh
hostname
whoami
tmux ls
tmux attach -t ai-work
```

## 防止任务执行期间的空闲休眠

如果你管理远端 Mac，可在 `tmux` 的项目目录中给工具加上 `caffeinate -i`。选择你在用的那条命令。`-i` 在工具进程存续期间阻止系统因空闲而睡眠。远端电源策略和重启后的登录方式，按主机交付条件确认。可以在 macOS 终端用 `man caffeinate` 查看本机手册。[三万主机后台运行指南](https://30000.cn/guides/ai-coding-agent-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

```sh
caffeinate -i claude
# 或者运行
# caffeinate -i codex
```

## 接不回来时，查哪一层？

| 看到的情况 | 处理方法 |
| --- | --- |
| SSH 连不上 | 查看远端主机是否在线、是否休眠，以及当前连接地址和端口。 |
| SSH 正常，`tmux ls` 找不到会话 | 核对 macOS 用户和会话名，询问主机是否重启。若会话已经结束，重新创建。 |
| 能接回，屏幕在等确认 | 检查要批准的命令或文件变更，按需要继续。 |
| 能接回，工具提示额度、授权或网络错误 | 保留原始提示，排查工具本身的授权、用量或服务状态。 |
| 远端主机已重启 | 从上次保存的文件、Git 分支和任务记录恢复，重新创建 `tmux` 会话并重跑必要步骤。 |

[SSH 与远程桌面排查](connect-to-remote-mac.md) · [Claude Code 报错排查](claude-code-login-errors.md) · [返回指南首页](../README.md)
