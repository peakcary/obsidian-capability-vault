---
type: capability
domain: development-network
status: tested
success_count: 1
last_verified: 2026-11-25
inputs: [GitHub账号SSH别名, 可登录且允许转发的自有云服务器, 待下载仓库]
outputs: [账号级中转配置, 路由验证, 吞吐采样, 回退入口]
tools: [git, ssh, curl, python3]
trigger_phrases: [Git clone慢, GitHub下载加速, Git SSH多账号]
tags: [capability, Git, SSH]
---
# Mac 通过自有云服务器加速 GitHub SSH 下载

## 适用范围
本次 tested 范围仅包括路由建立、pikecode 身份验证与实际 pack 增长提速，不代表完整 clone、push 和长期稳定性验收。此方案不安装公共代理，不上传私钥；已有主机指纹校验保持启用。

## 流程
1. 查看实际 clone 进程与有效 ssh -G 配置，确认账号、HostName、ProxyCommand；不终止或删除用户下载。
2. 用 ssh -T 验证身份。系统代理不能替代 SSH 代理。
3. 分别测服务器到 GitHub 和服务器到 Mac 的批量吞吐；不以 ping/握手判断下载能力。限时测试需区分正常超时结束与连接失败。
4. 命令行临时指定 ProxyCommand 验证认证后，再备份 ~/.ssh/config 并限制备份权限 0600。
5. 为账号别名配置中转，保持已有专用密钥：

```sshconfig
Host github.com-pikecode
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_pikecode2
    IdentitiesOnly yes
    ProxyCommand /usr/bin/ssh -o BatchMode=yes -W %h:%p peak-cloud
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

peak-cloud 是已配置的自有服务器别名，其登录密钥独立于 GitHub。若没有该别名，需要先独立建立并验证，不照抄他人地址。

6. 对 pikecode 命名空间设置自动转换，使 GitHub 原始地址可直接使用：

```bash
git config --global url.'git@github.com-pikecode:pikecode/'.insteadOf 'git@github.com:pikecode/'
git ls-remote --get-url git@github.com:pikecode/word-atlas.git
```

该规则影响所有位置的这一 SSH URL 前缀，不限于 ~/work/peak；不转换 HTTPS 或其他账号。

7. 用 ssh -T、实际子进程中的 ssh -W 路由和 pack 文件 5–10 秒增长验证；只测 pack 增长的 Receiving 阶段，索引和 checkout 阶段不适用。
8. 已运行连接不会自动切换。让用户停止旧进程，保留旧目录，新目录重试。不要承诺不完整 clone 能直接 git pull 恢复。

## 回退
本机保留 github.com-pikecode-localproxy（127.0.0.1:7890）与 github.com-pikecode-direct 别名。可临时绕过代理：

```bash
GIT_SSH_COMMAND='ssh -o ProxyCommand=none' git fetch
```

更改永久路径前，先核对 ~/.ssh/config；可仅替换目标 Host 的 ProxyCommand，避免整份恢复覆盖后来新增配置。删除此次 URL 规则应只移除精确值：

```bash
git config --global --fixed-value --unset-all url.'git@github.com-pikecode:pikecode/'.insteadOf 'git@github.com:pikecode/'
```

## 失败处理与边界
云服务器无转发权限或带宽低时不强行切换；先测备用路径。既有连接复用、SSH 首个配置值和更具体的 Git URL 规则可能影响结果，应核对最终生效配置。不要关闭 TLS/主机校验，也不要将私有仓库令牌交公共加速站。

## 证据与关联
[[runs/2026-11-25-GitHub多账号下载加速排障]]、[[knowledge/GitHub多账号与下载加速的原理和排障]]、[[capabilities/使用 Git 和 Obsidian Git 同步知识库]]。
