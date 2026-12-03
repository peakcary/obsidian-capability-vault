---
type: knowledge
knowledge_type: 工具使用
verification: partially-verified
created: 2026-12-03
updated: 2026-12-03
tags:
  - knowledge
  - AI编程
  - 前端
---

# Impeccable 安装与使用

## 定义

Impeccable 是面向 AI 编程工具的前端设计辅助工具，提供设计指导 skill、界面评审命令，以及扫描 HTML/CSS/JSX/TSX/Vue/Svelte 等代码的 UI 反模式检测 CLI。项目 README 声称检测器包含 62 条确定性规则；CLI 不需要 LLM API Key。

## 已核验事实

- 本机为 Apple Silicon macOS，Node.js 22 与 Bun 已安装；本次未检测到 Rust/Cargo。
- 当前 Impeccable 仓库自带 `.agents/skills/impeccable/`，可在该仓库中供 Codex 发现。仓库内 CLI 的 `help` 命令已成功运行。
- 全局 `impeccable` 命令和 `~/.agents/skills/impeccable` 未检测到；其他项目不能据此认为已经安装。
- 本机 Obsidian 当前打开的知识库为 `~/work/obsidian-capability-vault`。
- 官方 README 的 npm 安装方式是 `npx impeccable install`。面向 Codex 的全局安装示例：

  ```bash
  npx impeccable install -y --providers=codex --scope=global
  ```

- 在 AI 编程工具中，初始化项目可输入 `$impeccable init`；可用 `$impeccable critique 主页` 评审界面、`$impeccable polish 设置页面` 指导打磨。CLI 扫描示例：

  ```bash
  npx impeccable detect src/
  npx impeccable detect --json src/
  npx impeccable detect --sarif src/ > impeccable.sarif
  ```

- `npx impeccable` 使用 npm 发布版，不保证采用本地 fork 的未发布改动。要运行 fork 自身，应使用其 checkout 的源码 CLI/发布构建；需先确认本地引擎版本与安装方式，不能把 npm 安装等同于 fork 安装。

## 不确定或有争议的信息

- 尚未在另一项目实际执行安装，也未验证 Codex 重启后的 skill 加载。
- 当前 fork 的 remote 指向 `pikecode/impeccable`，本地未配置 upstream remote；尚未核对它与官方仓库的完整差异。
- 仓库内 CLI 曾有一次运行未在 10 秒内返回；之后运行 `help` 成功。首次安装或首次引擎下载的耗时、网络限制尚未验证。

## 来源

- [Impeccable 仓库 README](https://github.com/pbakaus/impeccable)：安装、能力和命令说明；查阅日期 2026-12-03。
- 本机仓库 `README.md`、`README.npm.md`、`cli/bin/cli.js`；查阅日期 2026-12-03。
- 本机命令检查：Codex 仓库内 CLI `help` 成功；全局命令和全局 skill 路径未发现；日期 2026-12-03。

## 被哪些能力使用

- 暂无。
