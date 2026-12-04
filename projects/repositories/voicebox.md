---
type: git-repository
project_id: voicebox
checked_at: 2026-12-04
verification: 本地 Git 与 SSH 上游抓取已验证，未推送
tags: [projects, git]
---

# voicebox · Git

| 字段 | 最近核验 |
| --- | --- |
| 项目 | [[projects/Voicebox本地配音]] |
| 本地目录 | `/Users/ompeak/work/peak/voicebox` |
| origin | `git@github.com-pikecode:pikecode/voicebox.git` |
| upstream | `https://github.com/jamiepine/voicebox.git`；通过已有 SSH 别名成功抓取 |
| 自用分支 / HEAD | `peak/main` / `f49166a` |
| 本地镜像 | `main` / `92112c1`，跟踪 `upstream/main` |
| 功能分支 | `feat/voxcpm2` / `cc689b4`，独立目录 `voicebox-voxcpm` |
| 同步分支 | `sync/upstream-20261204` / `4f64318` |
| 备份 | `backup/pre-fork-layout-20261204` / `16716e8` |
| 工作区 | 主目录与功能目录干净；运行环境和试听数据为忽略文件 |
| 远程写入 | 未推送；`origin/main` 保留原有定制提交 `16716e8` |

主、功能分支当前内容一致；后续开发继续在短期分支开展。不要把本地 main 的镜像化误写为远程 main 已迁移。

## 历史边界

2026-11-26 记录：main=16716e8，upstream 未配置，有未提交修改。12月4日先保存既有 MLX 与研究修改，再完成分支迁移和上游整合。

证据：[[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]。规则：[[knowledge/Git Fork独立开发与上游同步管理]]。
