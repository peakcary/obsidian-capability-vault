---
type: deployment
project_id: word-atlas
environment: nas
updated: 2026-11-26
status: deployed
last_live_verified: 2026-11-26
verification: 本会话实际 SSH、HTTP、Chrome 与缓存头核验；整机重启未验收
tags: [projects, NAS, deployment]
---

# 见词 · NAS

关联主档案：[[projects/word-atlas]]。产品任务以主档案为准。

| 字段 | 已核实记录 |
| --- | --- |
| NAS | 绿联 DH4300 Plus，ARM64，192.168.31.48 |
| HTTPS | https://words.ompeak.com |
| NAS 端口 / 云端回环 | 9880 / 19880 |
| 宿主目录 | `/volume1/docker/word-atlas` |
| 容器 | `word-atlas-word-atlas-1` |
| 镜像 | `nginxinc/nginx-unprivileged:stable-alpine`，ARM64，本机拉取后离线导入 |
| 镜像 digest | `sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03`（拉取时记录） |
| 卷 | `./site:/usr/share/nginx/html:ro`、`./nginx.conf:/etc/nginx/conf.d/default.conf:ro` |
| 身份与恢复策略 | `1000:10` 匹配 NAS ACL；`restart: unless-stopped` |
| 隧道 | 既有 `peak-frpc` 新增 `word-atlas`，NAS 127.0.0.1:9880 → 云端回环 19880 |
| 访问认证 | 当前公开静态词库，无用户登录；学习进度不上传 |
| 证书 | Let’s Encrypt，初次证书到期 2027-02-24，已启用自动续期 |

## 缓存与更新

云端 `/etc/nginx/conf.d/word-atlas-cache.conf` 定义独立 1GB 缓存，只缓存 assets/atlas/brand，cache lock 防重复回源，Range 绕过。HTML 与 sw 不进入云缓存。带哈希 assets 一年 immutable，词库/图片一小时；紧急内容更新应换 URL 或清理对应缓存。NAS 停机时不能保证整站可用。

## 验收

- 37,640 个初次上传文件哈希一致；后续前端更新按构建产物部署。
- 首页、索引、分块、图片、音频、Range 206、HTTPS、Service Worker 注册通过。
- 容器重启恢复通过，NAS 整机重启和备份恢复未验证。
- 云缓存 HIT、gzip 索引约 220,578 bytes 已核实。
- 既有 music/math 返回 401、english 返回 200，保留其认证与入口。

## 运维与备份

启动、更新、回退以 [本机部署说明](/Users/ompeak/work/peak/word-atlas/deploy/nas/README.md) 和对应 Compose 为准。NAS nginx.conf 和云站点配置已保留 before-performance 备份；frp 已保留 before-word-atlas 备份。回退共享 frp 前必须核对其他应用的最新配置，不直接覆盖。

备份范围：site、Compose、Nginx、隧道配置与浏览器进度分别处理。学习数据不在 NAS；不要把密码、令牌、私钥写入 Vault。SSH 会自动关闭，执行维护前确认其开启状态。

证据：[[runs/2026-11-26-拾词改编部署与性能优化]]。

2026-11-26 品牌更新：已发布“见词 / Jianci”，公网标题、页面品牌、安装清单核验通过；历史文件名保留以维持链接。
