---
type: knowledge
knowledge_type: git-network
created: 2026-11-25
verification: 本机会话实测，完整克隆完成与推送未验收
tags: [Git, GitHub, SSH, proxy]
---
# GitHub 多账号与下载加速的原理和排障

## 本次结论
Mac 系统代理开启并不保证 Git SSH 使用代理。身份选择与传输路径是两件事：SSH 别名决定密钥，ProxyCommand 决定连接路径，Git insteadOf 决定输入 URL 如何转为该别名。

本次最终路径：Git 原始 pikecode URL → insteadOf → github.com-pikecode → 自有 peak-cloud SSH 中转 → GitHub。GitHub 私钥留在 Mac，不上传服务器，不启用 agent forwarding。中转服务器转发 SSH 字节流，不作为仓库认证账号。

## 证据与限制
- 默认 github.com 认证为 peakcary，github.com-pikecode 认证为 pikecode。
- 本地代理 127.0.0.1:7890 已生效时，word-atlas 下载短窗约 38.4 KiB/s；代理策略实际走日本节点。HTTPS archive 测试发生 TLS 错误，直连 archive 约 27 KiB/s。
- 自有服务器下载 GitHub archive 10 秒约 84.8 MB，约 8.5 MB/s；该测试按时间限制退出，不是完整下载失败。
- 服务器到 Mac 的 4 MiB 读取测试约 424 KiB/s；此前 12 MiB 测试 30 秒超时，说明链路有波动。
- 切换后实际 word-atlas 完整 clone 进程通过云端转发，8 秒采样 pack 增长约 406.8 KiB/s，约为此前 10.6 倍；采样时 pack 136.5 MiB，进程约 5 分 40 秒。
- 这些是不同时间、不同负载的样本，不能当作严格对照或长期保证。最终瓶颈可能在云服务器出口及 Mac 链路，不能仅凭分段测试排除其他因素。
- 未确认完整 clone 完成、所有文件校验、LFS、子模块及 push；云端中转会消耗带宽并依赖服务器可用性。

## 常见误区
浅克隆 --depth 1 保留默认分支最新快照，减少提交历史；它不保证仓库最新快照本身体积小。LFS 和子模块仍需另行处理。可用 git fetch --unshallow 补历史；其他分支获取策略需单独配置。

GitHub API size 是仓库大小指标，不等于此次网络传输字节数。SSH -T 成功通常退出码为 1，因为 GitHub 不提供交互 shell；应结合欢迎信息判断。握手快不代表批量传输快。系统代理、HTTPS 代理与 SSH ProxyCommand 不能混为一谈。

公开仓库使用不同账号也可能读取成功，不能据此认定密钥配置正确。Git 提交作者配置也不决定 SSH 身份。

见 [[capabilities/Mac通过自有云服务器加速GitHub SSH下载]] 与 [[runs/2026-11-25-GitHub多账号下载加速排障]]。
