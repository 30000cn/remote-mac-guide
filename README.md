# Claude Code / Codex 远程 Mac 指南

在远程 Mac 上用 `tmux` 运行 Claude Code 或 Codex。断开本地 SSH 后，只要远端机器和会话仍在运行，重新连接就能回到原来的终端，继续查看任务输出。

## 快速试一次断线重连

用一个计时任务验证会话能否接回。自有 Mac 和租用的 Mac 都可以按同样的步骤操作。

### 1. 连接远程 Mac

从本地终端通过 SSH 登录远程 Mac。使用你有权限访问的主机地址、用户名和端口。[SSH、Tailscale 与远程桌面连接指南](guides/connect-to-remote-mac.md)

接下来的命令都在远程 Mac 上执行。先确认你连到了预期的机器，再启动 `tmux`。如果已安装 `tmux`，跳过安装命令。

```sh
hostname
brew install tmux
tmux new -s remote-mac-demo
```

安装 `tmux` 这一步需要远程 Mac 已配置 [Homebrew](https://brew.sh/)。

### 2. 断开 SSH，再接回原会话

在 `tmux` 会话里启动一个持续输出时间的任务。

```sh
while true; do
  date '+%H:%M:%S'
  sleep 2
done
```

1. 按 `Ctrl+b`，松开后按 `d`，回到外层 shell。
2. 在外层 shell 输入 `exit`，断开 SSH，等几秒再用同一账户连回同一台 Mac。
3. 执行下面两行。屏幕上应能看到断开期间输出的时间。

```sh
tmux ls
tmux attach -t remote-mac-demo
```

演示结束后按 `Ctrl+C` 停止计时，再输入 `exit` 结束演示会话。[tmux 手册](https://man.openbsd.org/tmux)

### 3. 换成 Claude Code 或 Codex

在远程 Mac 上安装并登录自己有资格使用的工具，把项目准备在远端。执行 `tmux new -s ai-work`，进入项目目录，运行 `claude` 或 `codex`。第一次可以让它解释项目目录结构，确认工作路径和访问权限。

离开时同样按 `Ctrl+b`，松开后按 `d`。重新 SSH 登录后，执行 `tmux attach -t ai-work` 接回任务。任务如果停在确认或授权提示，接回后按提示处理。机器重启后需要新建会话，项目进度可从已保存的文件和 Git 提交恢复。[后台运行完整指南](guides/tmux-background-and-sleep.md)

## 按问题找指南

| 你遇到的问题 | 指南 |
| --- | --- |
| 本地合盖或 SSH 断开后，怎么继续跑任务？ | [tmux 后台运行、休眠与重启恢复](guides/tmux-background-and-sleep.md) |
| 怎么用 Tailscale、VS Code Remote-SSH 或远程桌面连 Mac？ | [远程连接与排障](guides/connect-to-remote-mac.md) |
| 想在远程 Mac 安装 Claude Code 或 Codex，从哪开始？ | [远程 Mac 搭建 AI 编程环境](guides/claude-code-codex-on-mac.md) |
| 北美住宅 IP、机房 IP、固定 IP、独享 IP 有什么区别？ | [住宅 IP、机房 IP 与公网出口](guides/residential-ip-vs-datacenter-ip.md) |
| 加拿大住宅主机、云 Mac 和 VPS 怎么选？ | [远程 Mac 与 VPS 对比](guides/remote-mac-vs-vps.md) |
| 租 Mac mini 前要问什么？交付后如何验收？ | [Mac mini 租赁与验收清单](guides/mac-mini-rental-checklist.md) |

## 重新连上后，为什么找不到会话？

先用 `hostname`、`whoami` 和 `tmux ls` 核对机器、用户和会话名。如果在原会话里执行了 `exit`，或远程 Mac 重启过，需要重新启动会话。[后台运行排查](guides/tmux-background-and-sleep.md)

## 相关项目

- [远程 Mac Skills](https://github.com/30000cn/remote-mac-skills) 提供 macOS 环境的只读诊断脚本和可安装的 Agent Skill。
- [Claude 账号排查指南](https://github.com/30000cn/claude-account-guide) 汇总账号停用、官方申诉、地区规则和 CLI 登录报错。

由三万主机维护。欢迎通过 Issue 提交步骤勘误或补充连接经验。发布日志或截图前，请隐去账号、主机地址和连接凭据。
