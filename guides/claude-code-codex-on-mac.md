# 在远程 Mac 上安装 Claude Code 和 Codex

先确定项目和工具在哪台机器上运行。要让本地笔记本离线后任务仍能继续，就在远端 Mac 上准备代码、依赖和 CLI，再从远端 `tmux` 里启动工具。需要图形界面时，可以通过远程桌面操作远端的应用。

## 用哪种连接方式？

| 工作内容 | 从哪里开始 |
| --- | --- |
| 命令行编码、跑测试、让任务留在远端 | 用 SSH 登录远端，在项目目录里运行 CLI。 |
| 在自己的 VS Code 编辑远端项目 | 先验证普通 SSH 登录，再用 VS Code Remote-SSH 打开远端目录。 |
| 用 Xcode、模拟器、图形界面或桌面客户端 | 用远程桌面登录远端 macOS 用户，再打开所需应用。 |

[SSH、远程桌面和 VS Code 连接说明](connect-to-remote-mac.md)

## 先跑通一个小项目

1. 在远端建立自己控制的工作目录，用已有权限获取项目。把 Git、构建依赖和测试数据按项目说明准备好。正式项目先保存现有改动，再用独立工作分支。
2. 在远端账户下，按各工具的官方安装方式安装 CLI。自己持有账号并使用组织批准的登录方式。无图形界面时参考官方文档里的 SSH 或无头登录章节。
3. 在远端项目根目录检查机器、用户、工作路径和 Git 状态。第一次只让工具解释目录结构或运行已有测试，再核对输出和工作区变化。

```sh
hostname
whoami
pwd
git status --short
```

[Claude Code 安装](https://code.claude.com/docs/en/setup) · [Claude Code 认证](https://code.claude.com/docs/en/authentication) · [Codex CLI](https://learn.chatgpt.com/docs/cli) · [Codex 认证](https://learn.chatgpt.com/docs/auth?surface=cli)

## 机器承担哪些工作？

文件读写、构建和测试在启动 CLI 的机器上执行。以默认的在线模型方式使用 Claude Code 或 Codex 时，模型请求由对应服务处理。选配置时先看你自己的构建、模拟器、容器和并发任务需要多少资源，用量和订阅则按第三方服务核对。[远程 Mac 与 VPS 选型](remote-mac-vs-vps.md)

要离开电脑时，把任务放到远端 `tmux`。保持审批提示可见，回来后逐项处理。对于跨重启的工作，把进度存到文件或 Git 中，并记录下一步需要复跑的测试。[后台运行和重启恢复](tmux-background-and-sleep.md)

[Claude Code 登录排障](claude-code-login-errors.md) · [返回指南首页](../README.md)
