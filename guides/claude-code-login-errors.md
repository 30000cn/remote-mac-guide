# Claude Code 登录失败、403 或 429，怎么排查？

从报错出现的位置开始。SSH 登录远程 Mac、启动 `claude`、在浏览器完成授权、向模型发请求，是四个不同的步骤。先记下失败的是哪一步，再检查该步骤的账号、网络或权限。

## 按错误原文定位

| 症状 | 先查什么 |
| --- | --- |
| `claude: command not found` | 在实际运行命令的远端账户下，确认已安装 Claude Code、可执行文件所在目录已加入 `PATH`。 |
| 登录循环、一次性授权码过期或浏览器没打开 | 重新发起官方登录流程。远端终端给出登录链接时，按官方 SSH 登录说明在自己的浏览器完成授权。 |
| 登录后出现 `403 Forbidden` | 个人订阅用户检查订阅是否有效。Console 用户检查账号角色。企业用户让管理员核对 Claude Code 权限。保留完整错误说明。 |
| `App unavailable in region` | 按官方地区政策核对用户与组织的使用资格。 |
| `429` 或达到用量上限 | 查清用的是订阅还是 API。订阅看用量提示和重置时间，API 看错误类型、速率限制和重试提示。 |
| `500`、`529 Overloaded` 或连接超时 | 对照 Claude 状态页的同一时段。若故障只出现在某台机器，检查那台机器的网络、DNS 或受管企业代理。 |
| 账号被停用或组织被限制 | 按收到的通知进入账户复核或联系组织管理员。 |

[Claude Code 官方安装与登录排查](https://code.claude.com/docs/en/troubleshoot-install) · [Claude API 错误说明](https://platform.claude.com/docs/en/api/errors) · [服务状态](https://status.claude.com/) · [支持地区政策](https://www.anthropic.com/legal/supported-regions)

## 在远程 Mac 上做一次最小检查

先 SSH 登录目标机器，再执行下面四行。有其他登录会话时，比较 `hostname`、`whoami` 和版本输出可以快速发现是否切错了终端。若 `command -v claude` 没有输出，先查安装和 `PATH`。

```sh
hostname
whoami
command -v claude
claude --version
```

CLI 能启动时，可以运行 `claude doctor` 看安装诊断。如果浏览器能登录、CLI 持续报错，记录 CLI 版本、账号类型、错误原文和时间，再向对应支持渠道求助。分享日志前检查其中是否有授权链接、令牌、邮箱或内部项目地址。[Claude Code 官方诊断说明](https://code.claude.com/docs/en/troubleshoot-install)

[账号停用与申诉](claude-account-suspended.md) · [远程 Mac 连接排查](connect-to-remote-mac.md) · [返回指南首页](../README.md)
