---
type: deployment
project_id: procurex
environment: cloud-production
status: deployed
updated: 2026-11-26
last_live_verified:
verification: 仓库部署文档历史记录，本轮未连接生产复核
tags: [projects, deployment]
---

# ProcureX · 云服务器

主项目：[[projects/ProcureX采购协同]]。不是NAS部署。

| 项目 | 历史记录与核验边界 |
| --- | --- |
| 设备 | 云服务器，架构本轮待核实 |
| 入口 | `https://pr.moshuo.fun`，API前缀`/api/v1` |
| 运行方式 | Docker Compose，API/admin/PostgreSQL；Nginx HTTPS入口与其他项目共机 |
| 目录 | `/opt/procurex/releases/`、`/opt/procurex/current`、`/opt/procurex/shared/` |
| 容器 | `procurex-api-1`、`procurex-admin-1`、`procurex-postgres-1`；本轮未检查运行状态 |
| 最近记录版本 | `20261112-cash-disabled`；2026-11-14已开启现结规则，目录名不代表当前开关值 |
| 网络 | 历史Compose API容器3100，后台宿主8080及HTTPS反代；当前绑定和公网映射待核实，不推断数据库公网开放 |
| 数据 | PostgreSQL独立卷；私有附件`/opt/procurex/shared/private-files`；实际卷名待核实 |
| 登录 | SSH公钥及应用角色账号，不保存任何凭据 |
| 备份 | `/opt/procurex/backups`数据库逻辑备份和附件归档；存在离机临时副本记录，不等于长期异地恢复方案 |
| 回退 | 历史release/镜像及shared内rollback配置；保留迁移和付款事实，不直接恢复整库抹除真实交易 |
| 微信小程序 | 服务器源码留档不等于上传、审核或正式发布；当前微信版本待核实 |

## 更新与验收边界

启停/更新方式以仓库`infra/deploy/compose.yaml`及`docs/server-deployment.md`为准；修改现结配置需重建API才能进入运行环境。关闭新单规则不应放行已经固化规则的存量订单。本记录不授权执行任何部署操作。

历史已记录HTTPS、容器健康及部分页面/接口核验。完整恢复演练、当前容器重启状态、11月26日在线状态均未在本轮验证，`last_live_verified`留空。

历史root入侵后的干净系统重建无完成证据，不能把运行正常视为安全恢复完成。后续先核实安全恢复与备份，再维护部署状态。

来源：仓库`docs/server-deployment.md`、`docs/server-security-incident-20261024.md`；[[runs/2026-11-26-ProcureX采购项目登记]]。
