---
type: knowledge
knowledge_type: 软件工程
verification: 配置、抓取和本地合并已验证，远程发布待验证
status: draft
created: 2026-11-16
tags:
  - Git
  - fork
  - 软件维护
---

# Git Fork 独立开发与上游同步管理

维护 Fork 时，用 origin 指向自己的仓库，用 upstream 指向原作者；自己的稳定分支保留产品修改，功能分支负责开发，同步分支负责整合上游。上游更新通过 fetch 查看，通过显式 merge 整合。配置、抓取和本地提交已在 OlibTauri 执行，完整上游冲突合并与远程推送尚未验收。


## 通用规则：Fork 项目的本地开发与上游同步

适用：长期保留自有功能，同时持续吸收原作者更新的 Fork。小规模一次性贡献可以简化分支，不机械增加分支层级。

### 开始开发前

1. 检查 origin、upstream、默认分支、当前分支、跟踪关系、工作区及本地独有提交。origin 是自有 Fork，upstream 是经来源核实的原作者仓库，不能仅凭目录名猜测。
2. 已有定制提交或未提交文件时，先建立备份引用并审查保存现有工作。备份分支只保护提交，不保护未跟踪文件；原始研究资料单独保存，不批量格式化。
3. 检查项目 AGENTS.md、构建、测试及发布约定。不要为统一命名而直接重置已有 main/master，不强推覆盖现有历史。

### 分支职责

| 分支 | 规则 |
| --- | --- |
| upstream/<默认分支> | 原作者远程跟踪引用，由 fetch 更新 |
| main/master | 可选的纯上游镜像分支，不放自有功能；已含定制时先迁移，不能直接覆盖 |
| <自用前缀>/main | 自有稳定集成分支，包含已验证的定制和上游更新 |
| feat/*、fix/* | 从自有集成分支创建，按单一目的开发和提交 |
| sync/upstream-YYYYMMDD | 从自有集成分支创建，专门整合上游并验证 |
| backup/* | 关键迁移前保存原始提交引用 |

自用分支名按项目选择，例如 peak/main。共享或已发布的集成分支使用 merge 吸收上游，不反复 rebase；未共享的短期分支可整理提交。

### 日常开发

- 开发前先确认分支和工作区，功能开发不直接落在上游镜像分支。
- 同时维护稳定使用和新功能时，优先使用 git worktree；各目录分别管理环境、端口和测试数据，不能假设依赖会自动复制。
- 自有逻辑集中在独立模块、适配器或配置入口，减少对上游公共代码的大范围改写。
- 功能、依赖、研究和机械格式修改按目的拆分提交；保持每项变化可审查和可回退。
- 仅完成相关验证的功能才合回自有集成分支；保存既有修改的提交不等于该修改已经通过运行验收。

### 同步上游

1. 在计划升级、依赖更新或开工前按需执行 fetch；fetch 不等于 merge，也不等于工作区已更新。默认使用 --no-tags，避免混入上游发布标签。
2. 查看双方独有提交、共同祖先和变更范围。三点 diff 表示共同祖先到一侧的变化，不能当作双方当前内容的完整差异。
3. 从自有集成分支创建 sync 分支，显式 merge upstream/<默认分支>。
4. 按业务行为处理冲突，不能统一选 ours/theirs。重点审查依赖、注册入口、配置、数据库、构建与发布脚本。
5. 运行受影响测试、构建及关键自有功能回归，通过后再合回集成分支。失败时保留诊断证据，不把同步分支当稳定版本。
6. 上游镜像分支只有在确认关系后才快进更新。网络失败、未抓取或未运行测试时，明确标注同步未完成。

### 推送、发布与回退

- 配置 remote.pushDefault=origin、pull.ff=only，减少误操作；这些配置不构成禁止推送上游的权限保障。
- 本地开发授权不自动等于推送、强推、发布或开启后台同步；按当前会话授权执行。
- CI 覆盖自有集成分支与 PR；发布标签、产物名、签名、自动更新地址与原作者发布渠道分别核实。
- 已发布问题优先 revert 对应变更；丢弃工作区、reset、clean、删除分支与强推前先确认数据保护和授权。
- 不默认开启自动合并或后台同步。上游更新频率与项目验证成本决定同步节奏。

### 每次结束的记录

记录来源与日期、分支和提交、保存的本地改动、上游抓取与合并状态、实际验证、未验证事项和下一步。项目档案维护当前状态，runs 保存执行证据，通用知识只沉淀可复用规则。

验证边界：上述是维护规范；本地配置、提交保护与 worktree 有 Voicebox 实证，完整冲突合并、多平台构建和远程发布仍需逐项目验收。证据：[[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]。

## 为什么选择合并上游

| 方案 | 适用场景 | 取舍 |
| --- | --- | --- |
| merge，推荐 | 长期独立开发、共享分支、自己的改动较多 | 保留双方提交历史；需要处理冲突 |
| rebase | 少量本地补丁、仅个人使用的未共享分支 | 历史更线性；重写提交，后续协作成本较高 |

OlibTauri 已补齐公开兼容客户端，与上游私有依赖存在持续差异，因此选 merge。KISS/YAGNI：沿用标准 Git，不增加自动同步服务；DRY：复用项目验证命令；SOLID：开发、整合与发布分别完成。

## 远程与本地配置

```sh
# 只在尚无 upstream 时执行，地址替换为真实原作者仓库
git remote add upstream https://github.com/shiyi-0x7f/OlibTauri.git
git config remote.pushDefault origin
git config pull.ff only
git remote -v
```

remote.pushDefault 控制默认推送远程，不是禁止推送上游的权限机制；明确指定 git push upstream 仍可能触发上游推送。pull.ff=only 让普通 pull 在历史分叉时停止；它不阻止显式 merge。

本例默认分支名为 master，无需为了统一命名改成 main。复用于其他仓库时，先确认真实默认分支名、远程地址和当前分支跟踪关系。

## 日常开发

先确认 git status，保存现有改动，再切分支。不要 reset、clean 或整份覆盖来处理已有成果。

```sh
git switch master
git switch -c feat/任务名称
# 修改并验证，按独立目的提交
git add 文件路径
git commit -m "说明本次修改"
git switch master
git merge --no-ff feat/任务名称
```

提交代码与研究档案可以分开，方便后续定位冲突与回退。研究原始证据保留字节，不因格式工具提示而批量重排。

## 查看原作者更新

```sh
git fetch upstream --no-tags
git log --oneline master..upstream/master
git diff --stat master...upstream/master
git rev-list --left-right --count master...upstream/master
```

fetch 不合并到当前分支，也不覆盖工作区。log 列出上游尚未进入自己分支的提交；三点 diff 展示共同祖先到上游的变化，不能当成双方当前树的完整差异。rev-list 两个计数依次是本地独有和上游独有提交数。

## 独立分支整合上游

仅在上游有新提交且工作区干净时执行；以下步骤为维护方案，本次未发生实际整合。

```sh
git switch master
git switch -c sync/upstream-YYYYMMDD
git merge upstream/master
# 处理冲突，检查差异，完成项目验证
git switch master
git merge --no-ff sync/upstream-YYYYMMDD
# 确认需要推送时执行
git push origin master
```

冲突要按行为处理，不能统一选择 ours 或 theirs。对 OlibTauri，重点检查 Cargo 私有依赖、API 调用、下载逻辑和 CI；上游可能仍需要私有模块，本地兼容实现不能被直接覆盖。只有目标平台构建与相应测试支持，才能宣称该平台可用。

## 本次项目记录

项目路径：`/Users/peakom/peak/OlibTauri`。

- origin：`git@github.com:pikecode/OlibTauri.git`。
- upstream：`https://github.com/shiyi-0x7f/OlibTauri.git`。
- 抓取时上游 master 与本地原始基线同为 e5754f5，没有新更新需要合并。
- 本地代码提交：92eb8ea；文档与研究归档提交：5614951。
- Rust 单元测试 87 项通过、1 项真实会话诊断忽略；另 1 项 LAN/OPDS 集成测试通过。
- 未推送、未重新打包；研究归档自身存在原有空白格式提示，保留原始字节。

私有模块是基于逆向证据的兼容实现，尚未完整还原。历史 3.4.0 原指令证据、当前 3.5.0 实现、本地模拟测试、真实服务验收必须分开表述。

## 来源与验证边界

- [[runs/2026-11-16-OlibTauri-Fork维护配置与验证]]：本次实际配置、提交与检查证据。
- 项目文档：`/Users/peakom/peak/OlibTauri/docs/fork维护.md`。
- 项目交接：`/Users/peakom/peak/OlibTauri/docs/交接与接续.md`。
- GitHub Fork 元数据：<https://api.github.com/repos/pikecode/OlibTauri>，2026-11-16 查询，parent 为 shiyi-0x7f/OlibTauri。

这是一份经本项目配置与抓取验证的维护知识，不代表合并冲突、远程推送、云端 CI、真实账号与多平台发布均已通过。

## 项目案例延伸

- [[knowledge/OlibTauri的技术架构与业务产品思路]]。


## Voicebox 长期定制案例（2026-12-04）

沿用 origin 指向自有 fork、upstream 指向原作者的约定。对长期产品定制，新增以下分工：

| 分支 | 用途 |
| --- | --- |
| main | 目标为纯上游镜像；迁移前先保留已有定制历史 |
| peak/main | 自用稳定集成分支，不反复 rebase |
| feat/voxcpm2 | 从 peak/main 创建的短期功能分支 |
| sync/upstream-YYYYMMDD | 合入上游、验证通过后再合回 peak/main |

使用 git worktree 隔离日常目录和功能开发目录；分别维护虚拟环境、服务端口和测试数据。新 worktree 不会自动复制依赖环境。

现有 main 已有定制提交时，不直接覆盖或强推。先创建备份分支，保存未提交文件，再建立自用集成分支。远程 main 的镜像化迁移单独处理。同步使用显式 merge，功能改动按模型适配、界面、依赖与打包拆分提交。CI 应覆盖自用集成分支；自用发布需检查标签和自动更新地址。

执行证据：[[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]。已验证本地提交、分支与 worktree；上游网络抓取及冲突合并仍需验收。此案例不提升整套流程为 stable。

## 从 Voicebox 验证补充的规则

- 上游抓取失败时，区分网络通道和仓库状态。Voicebox 的 HTTPS 两次超时，已有 SSH 账户别名抓取成功；不能由超时断言上游没有更新。
- 本地镜像 main 和远程 origin/main 分别记录。此次只调整本地 main；远程分支保持原样。
- 外部模型也需要兼容修复时，补丁放入独立模型功能分支，并在应用仓库保存固定源码版本、最小补丁与可复现安装脚本。不要依赖未记录的本地包手工修改。
- 对模型依赖和源码补丁，独立 worker 是可选隔离方式。测试应同时覆盖正常生成和协议取消、超时、异常退出及环境边界；本次最小 host 环境不安装 torch/模型包也通过了 6 项协议测试。
- 同步分支无文本冲突不等于行为正确。此次另验证了旁白入口、MLX 注册保留、类型检查、构建和针对性后端回归，再将源码合回自用分支；没有据此宣称全部旧模型和安装包已验收。

证据：[[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]。这些是本次实证，不替代其他平台、发布与人工音质验收。
