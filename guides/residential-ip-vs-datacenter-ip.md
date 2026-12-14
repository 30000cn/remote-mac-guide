# 住宅 IP 和机房 IP 有什么区别？固定、独享和共享出口怎么问

住宅 IP 通常由家庭宽带运营商分配，机房 IP 通常来自数据中心或云服务网络。对远程开发来说，还要问清公网地址会不会变、是否共享，以及日常用什么地址连接远端 Mac。[住宅 IP 与机房 IP 的技术说明](https://30000.cn/guides/residential-ip-vs-datacenter-ip?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide)

## 把口头报价拆成四个问题

| 你听到的词 | 需要确认的细节 |
| --- | --- |
| 加拿大住宅宽带、北美家宽 | 节点在哪、运营商是谁、上下行和故障恢复怎么交付。 |
| 固定 IP、动态 IP | 公网地址是否会变、通常何时变化、变更后如何连回机器。 |
| 独享 IP、共享公网出口 | 独享的是公网地址、物理主机还是接入线路。若是共享出口，问清是否允许入站连接。 |
| ASN、原生 IP、IP 纯净度 | 询问区分依据和测量来源。ASN 可帮助识别网络归属，第三方数据库对地理位置和类型的判断可能不同。 |

运营商级 NAT（CGNAT）会让多户共享公网 IPv4。这样一来，端口转发需要检查上游是否给了相应能力。若交付走 Tailscale，平时使用的是交付的 Tailscale 地址或域名，验收时要在自己的设备上实测该连接路径。[Tailscale 连接指南](connect-to-remote-mac.md)

## 购买前让提供方写清交付

可以直接问：「我会用 SSH 和远程桌面。这台机器用什么地址连接？出口公网 IPv4 是固定还是动态？网络变更时，谁负责恢复，验收期内可以怎样测试？」然后用自己平常的网络，在典型工作时段试一次 SSH、桌面和文件传输。[租前检查清单](mac-mini-rental-checklist.md)

三万主机的实体 Mac 位于温哥华住宅宽带节点，租期内整机独占。公网 IP 可能变化，宽带和公网出口的共享情况按节点确认。使用 Claude 等第三方服务还需核对该服务的地区和账号要求。[三万主机的账号与 IP 说明](https://30000.cn/guides/claude-account-risk-and-ip?utm_source=github&utm_medium=referral&utm_campaign=remote-mac-guide) · [Anthropic 支持地区政策](https://www.anthropic.com/legal/supported-regions)

[Claude 账号停用 FAQ](claude-account-suspended.md) · [返回指南首页](../README.md)
