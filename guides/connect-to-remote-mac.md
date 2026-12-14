# Tailscale、SSH、VS Code 和远程桌面怎么连接 Mac？

自有或租用的 Mac 都可以按自己的交付方式连接。先拿到远端地址、SSH 端口和 macOS 用户名，再按工作需要选择终端、代码编辑器或远程桌面。三万主机用户在「我的机器」查看这一单的连接信息。[三万主机连接指南](https://30000.cn/guides/tailscale-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

## 先把普通 SSH 连通

如果主机通过 Tailscale 交付，先用被授权的 Tailscale 账号接受邀请并连接。用共享给你的设备地址或完整域名测试。从本地终端运行下列命令，把 `remote-mac.example`、`mac-user` 和端口替换为交付信息。首次连接时，可向提供方核对 SSH 主机指纹。

```sh
tailscale status
tailscale ping remote-mac.example
ssh -p 22 mac-user@remote-mac.example
```

前两行需要本地安装并可调用 Tailscale CLI。`tailscale ping` 能帮助确认设备间的连接路径。SSH 是否可登录还取决于对应的端口、远端服务和用户权限。[Tailscale CLI 文档](https://tailscale.com/docs/reference/tailscale-cli)

## 需要在本地 VS Code 打开远端项目

先验证刚才的 SSH 命令。再把连接配置写到本地的 `~/.ssh/config`，在 VS Code 的 Remote-SSH 扩展里选择 `my-remote-mac`，连接后打开远端项目目录。[VS Code Remote-SSH 文档](https://code.visualstudio.com/docs/remote/ssh)

```ssh-config
Host my-remote-mac
  HostName remote-mac.example
  User mac-user
  Port 22
```

## 需要 macOS 图形界面

本地是 Mac 时，可以打开系统的「屏幕共享」，输入远端地址，然后用获授权的 macOS 账户登录。Windows 用户按交付说明选择支持该协议的 VNC 客户端或供应商提供的桌面客户端。屏幕共享、SSH 和 Tailscale 访问的账号及权限需要分别核对。[Apple 屏幕共享说明](https://support.apple.com/en-sg/guide/mac-help/mh14066/mac) · [不同系统的连接步骤](https://30000.cn/guides/tailscale-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

## 从国内连海外 Mac 时，怎么判断卡在哪里？

| 观察结果 | 先检查 |
| --- | --- |
| Tailscale 找不到设备 | 当前登录账号、邀请是否接受、远端设备是否在线。 |
| Tailscale 有响应，SSH 超时 | SSH 地址和端口、访问权限和远端 SSH 服务状态。 |
| SSH 提示 `Permission denied` | 对应的 macOS 用户名、授权方式和密钥。 |
| SSH 流畅，桌面明显卡顿 | 同时段的网络与桌面客户端，试调低分辨率，再观察常用操作是否改善。 |

要比较在家、办公室和移动网络的体验，在平常工作的时段分别测试相同的 SSH 操作、桌面操作和文件传输。记录当地时间、网络类型、症状和错误原文，按实际工作的容忍程度决定是否合适。[远程桌面与网络说明](https://30000.cn/guides/remote-desktop-mac-from-china?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

[连接后的 AI 工具配置](claude-code-codex-on-mac.md) · [租赁验收清单](mac-mini-rental-checklist.md) · [返回指南首页](../README.md)
