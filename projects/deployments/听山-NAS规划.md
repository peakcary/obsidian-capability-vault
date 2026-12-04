---
type: deployment
project_id: poetry-reader
environment: nas
updated: 2026-11-26
status: deployed
last_live_verified: 2026-11-27
verification: 依据历史笔记整理，本轮未连接 NAS
tags: [projects, NAS, deployment]
---

# 听山 · NAS

| 字段 | 记录 |
| --- | --- |
| 设备 | 绿联 ARM64 NAS，历史 LAN 192.168.31.48，当前待核实 |
| 域名 | 未配置（候选 poetry.ompeak.com） |
| NAS 服务端口 | 未分配；9870 仅为本地开发与 Compose 草案 |
| 云端回环映射 | 未分配 |
| 应用目录 | `未创建（候选 /volume1/docker/poetry）` |
| 状态 | 规划，尚未部署 NAS |
| 镜像版本 / 容器名 | 待核实；以实查和对应 Compose 为准 |
| 认证 | 历史 HTTPS 链路使用访问认证；本轮未验证，听山尚未配置 |
| 来源 | [[projects/听山诗词阅读与朗读]] |

## 存储、运维与验收

挂载、数据库、媒体与配置具体位置待读取最新部署文件确认；候选路径不能作为实际目录。

启动、更新、回退命令必须从匹配版本的部署说明读取，未核实前不复制为可执行命令。密码、令牌、私钥不进入 Vault。备份须覆盖文件、数据库一致性快照、部署配置；凭证单独受控。备份与恢复是否实际成功待验证。

- [ ] 核实当前运行进程或容器、版本和目录。
- [ ] 验证页面、API、媒体播放与认证。
- [ ] 验证容器重建、隧道重连与 NAS 重启恢复。
- [ ] 完成一次备份恢复验证。

本页仅维护部署验收，产品开发任务见关联主档案；平台事项见 [[projects/NAS个人应用平台建设]]。

## 已准备的本地部署文件（不是 NAS 运行记录）

路径 `/Users/ompeak/work/peak/poetry-reader`：Dockerfile 使用 python:3.12-slim，运行用户 1000:1000，执行 server.py --host 0.0.0.0。NAS 实际 UID/GID 与目录权限需单独确认。

compose.yaml：服务名 poetry，宿主回环 127.0.0.1:9870 映射容器 9870；只读根文件系统，data/ 挂载 /app/data:ro，media/ 挂载 /app/media:ro，tmpfs /tmp，unless-stopped，日志 10m × 3。镜像尚未实际构建或验收，未指定正式容器名和版本标签。

若 frpc 在另一个容器，不能把其 127.0.0.1 当成 NAS 宿主；需要明确共享网络与上游地址。当前无站点认证、正式域名、分配后的云端映射端口或已验证备份。

关联证据：[[runs/2026-11-26-听山项目现状核实与档案补全]]。

## 2026-11-27 deployment progress

Actual upload completed to /volume1/docker/poetry on ARM64 NAS. Application planned at loopback 9870; dedicated frpc maps cloud loopback 19871. poetry.ompeak.com DNS verified, certificate issued through 2027-02-25 and protected Nginx site configured. Python syntax checked remotely. Docker requires interactive sudo; containers not yet started or verified. Credentials only in local checkout .local/poetry-access.txt, not Vault. Activation command and pending checks in project deploy/README.md.

## 2026-11-27 NAS live deployment verified

Application poetry-poetry-1 and tunnel poetry-tunnel-1 running on ARM64 NAS, images peak-poetry:20261127 / peak-poetry-tunnel:20261127. HTTPS https://poetry.ompeak.com is protected by Basic auth; credentials remain only in .local/poetry-access.txt. Authenticated homepage, health, 362-record content API and user state GET/write verified. Both containers restarted successfully and health recovered; public Chrome mobile reader verified. No audio published; review gate intentionally returns zero playable records. NAS device reboot and full backup/restore drill not performed. User supplied sudo credential was consumed through stdin, not logged.

## 2026-11-28 NAS online backup and isolated restore verified

Snapshot: /volume1/docker/poetry/backups/20261128-online-verified; restored only into restore-drills/20261128-online-verified. Verified 362 poems, 4 online audio versions and both SQLite databases; current online favorites/progress counts are zero. Full 362 generated audio set remains local, not published. Copied snapshot to Mac .local/nas-backups/20261128-online-verified.tar.gz (restricted permissions), plus local full-library backup exists separately. Compose/deploy configuration copied into a restricted NAS directory; cloud/NAS tunnel credential recovery is not covered by this data snapshot.

Fixed a real WAL backup defect: close snapshots explicitly, checkpoint and convert copies to DELETE journaling before manifest generation. First online-drill manifest was invalid due to transient WAL entries; retain for diagnosis, do not use for recovery. New live-WAL regression passed after writer exit. Live site health remained OK; no overwrite or NAS reboot performed.

## 2026-11-28 私有听校入口上线

https://poetry.ompeak.com/review/ 独立 reviewer Basic Auth，另有代理管理密钥（不记录凭证）。同步366音频版本，覆盖362首。管理页只读，支持搜索/状态/分页、对照原文与朗读稿；审批仍使用结构化报告。普通用户访问401，未传管理密钥的后端404，公开媒体仍拒绝待审版本；公网私有音频Range206与普通入口0已发布验证通过。镜像 peak-poetry:20261128-review。线上用户库未覆盖，旧内容库和Compose已备份；凭证位置 .local/review-access.txt。不代表发音审核通过。
