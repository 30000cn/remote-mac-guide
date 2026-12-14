# Claude Code / Codex 远程 Mac 指南

在远程 Mac 上用 `tmux` 运行 Claude Code 或 Codex。断开本地 SSH 后，只要远端机器和会话仍在运行，重新连接就能回到原来的终端，继续查看任务输出。

下面先用一个计时任务验证断线重连。自有 Mac 和租用的 Mac 都可以按同样的步骤操作。

## 1. 连接远程 Mac

从本地终端通过 SSH 登录远程 Mac。使用交付方提供的地址、用户名和端口。三万主机租客可以在「我的机器」查看连接信息。[Tailscale 与 SSH 连接指南](https://30000.cn/guides/tailscale-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

接下来的命令都在远程 Mac 上执行。先确认你连到了预期的机器，再启动 `tmux`。如果已安装 `tmux`，跳过安装命令。

```sh
hostname
brew install tmux
tmux new -s remote-mac-demo
```

安装 `tmux` 这一步需要远程 Mac 已配置 [Homebrew](https://brew.sh/)。

## 2. 断开 SSH，再接回原会话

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

## 3. 换成 Claude Code 或 Codex

在远程 Mac 上安装并登录自己有资格使用的工具，把项目准备在远端。执行 `tmux new -s ai-work`，进入项目目录，运行 `claude` 或 `codex`。第一次可以让它解释项目目录结构，确认工作路径和访问权限。

离开时同样按 `Ctrl+b`，松开后按 `d`。重新 SSH 登录后，执行 `tmux attach -t ai-work` 接回任务。任务如果停在确认或授权提示，接回后按提示处理。机器重启后需要新建会话，项目进度可从已保存的文件和 Git 提交恢复。[后台运行完整指南](https://30000.cn/guides/ai-coding-agent-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

## 常见问题

### 重新连上后，为什么找不到会话？

先用 `hostname`、`whoami` 和 `tmux ls` 核对机器、用户和会话名。如果在原会话里执行了 `exit`，或远程 Mac 重启过，需要重新启动会话。

### 北美住宅 IP 能防止 Claude 封号吗？

住宅 IP 只说明网络接入类型。Claude 的使用资格和账号停用由 Anthropic 按官方规则处理。三万主机目前缺少可验证的封号率对照数据。若账户已停用，可以通过 Claude 官方流程申请复核。[账号警告与申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [住宅 IP 与账号问题详解](https://30000.cn/guides/claude-account-risk-and-ip?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

## 需要一台远程 Mac？

三万主机在加拿大温哥华提供接入住宅宽带的实体 Mac，租期内整机独占，交付 macOS 管理员账户。选机前可用清单核对权限、网络、计费和退租数据处理。[租前检查清单](https://30000.cn/guides/mac-mini-rental-checklist?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide) · [查看配置和月租](https://30000.cn/pricing?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

由三万主机维护。欢迎通过 Issue 提交步骤勘误或补充连接经验。发布日志或截图前，请隐去账号、主机地址和连接凭据。
