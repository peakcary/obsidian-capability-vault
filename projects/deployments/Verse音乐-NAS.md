---
type: deployment
project_id: songloft
environment: nas
updated: 2026-11-26
status: pending-verification
last_live_verified:
verification: 依据历史笔记整理，本轮未连接 NAS
tags: [projects, NAS, deployment]
---

# Verse 音乐 · NAS

| 字段 | 记录 |
| --- | --- |
| 设备 | 绿联 ARM64 NAS，历史 LAN 192.168.31.48，当前待核实 |
| 域名 | music.ompeak.com |
| NAS 服务端口 | 9866 |
| 云端回环映射 | 19866 |
| 应用目录 | `待从原部署文件核实` |
| 状态 | 历史记录曾验证 Docker 与音乐播放；容器重启恢复待验收，项目与 songloft 代码的对应待核实 |
| 镜像版本 / 容器名 | 待核实；以实查和对应 Compose 为准 |
| 认证 | 历史 HTTPS 链路使用访问认证；本轮未验证，听山尚未配置 |
| 来源 | [[knowledge/NAS个人应用平台建设全流程与知识总览]] |

## 存储、运维与验收

挂载、数据库、媒体与配置具体位置待读取最新部署文件确认；候选路径不能作为实际目录。

启动、更新、回退命令必须从匹配版本的部署说明读取，未核实前不复制为可执行命令。密码、令牌、私钥不进入 Vault。备份须覆盖文件、数据库一致性快照、部署配置；凭证单独受控。备份与恢复是否实际成功待验证。

- [ ] 核实当前运行进程或容器、版本和目录。
- [ ] 验证页面、API、媒体播放与认证。
- [ ] 验证容器重建、隧道重连与 NAS 重启恢复。
- [ ] 完成一次备份恢复验证。

本页仅维护部署验收，产品开发任务见关联主档案；平台事项见 [[projects/NAS个人应用平台建设]]。
