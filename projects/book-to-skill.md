---
type: software-project
project_id: book-to-skill
project_kind: 开源项目本地维护
status: collected
created: 2026-11-27
updated: 2026-11-27
repository: https://github.com/pikecode/book-to-skill
local_path: /Users/ompeak/work/peak/book-to-skill
verification: 本地仓库与架构文档已核实，运行效果未验收
tags: [projects, agent-skills, documents]
---

# book-to-skill

## 定位与使用场景

把书籍、文档和资料集合转换为结构化 Agent Skills，供 Agent 按主题加载章节与参考资料。登记依据为用户要求添加当前项目；具体开发目标与采用范围待确认。

## 代码与运行

- 本地目录：`/Users/ompeak/work/peak/book-to-skill`。
- Git 档案：[[projects/repositories/book-to-skill]]。
- 文档所述使用入口：`/book-to-skill ./my-book.pdf`，需要支持 Skill 的 Agent 环境；本次未执行转换。
- 部署与安装状态：待核实，没有新增部署实例。

## 已做内容与验证

2026-11-27 本地核实：仓库存在，当前为 `master`，工作区干净；阅读 README 与架构文档完成项目登记。尚未运行测试、提取器或生成流程，不能据此判断功能验收或用户历史开发进度。

## 架构与数据

- 确定性 Python 提取器：`scripts/extract.py` 入口转交 `book_to_skill/`，负责解析与提取。
- 规范驱动生成器：Agent 按 `SKILL.md` 执行，生成章节、术语表、模式与速查等内容。
- 两部分职责独立；架构文档还描述 Search & Read 模式的离线载荷与会话处理。
- 维护约束：实现 PR 需获批 issue；改动需有验证证据；不得提交原始版权书籍文本。

## 下一步与阻塞

- [ ] 明确本地维护目标、当前开发阶段及与其他项目的关系。
- [ ] 按实际需求选择合法样本文档，验证提取与 Skill 生成流程。

## 参考价值与采用决定

已登记并初读架构。可参考“确定性提取 + Agent 生成”分工及按需加载结构；尚未记录采用到其他项目的决定。

## 相关记录与来源

- [[runs/2026-11-27-book-to-skill项目登记]]
- [本地 README](/Users/ompeak/work/peak/book-to-skill/README.md)
- [架构文档](/Users/ompeak/work/peak/book-to-skill/docs/architecture.md)
- [仓库执行约定](/Users/ompeak/work/peak/book-to-skill/AGENTS.md)
