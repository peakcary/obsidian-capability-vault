---
type: knowledge
knowledge_type: 工具使用
verification: partially-verified
created: 2026-12-03
updated: 2026-12-04
tags:
  - knowledge
  - AI编程
  - 前端
---

# Impeccable 安装与使用

## 定义

Impeccable 是面向 AI 编程工具的前端设计辅助工具，提供设计指导 skill、界面评审命令，以及扫描 HTML/CSS/JSX/TSX/Vue/Svelte 等代码的 UI 反模式检测 CLI。项目 README 声称检测器包含 62 条确定性规则；CLI 不需要 LLM API Key。

## 已核验事实

- 本机为 Apple Silicon macOS，Node.js v22.22.0 与 Cargo 可在 PATH 找到；Bun 当前不在 PATH，尚不能确认已安装。
- 当前 Impeccable 仓库自带 `.agents/skills/impeccable/`，可在该仓库中供 Codex 发现。仓库内 CLI 的 `help` 命令已成功运行。
- 全局 `impeccable` 命令和 `~/.agents/skills/impeccable` 未检测到；其他项目不能据此认为已经安装。
- 本机 Obsidian 当前打开的知识库为 `~/Documents/Obsidian Vault`。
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

## 2026-12-04 本机复核

- 源码目录：`/Users/ompeak/work/peak/impeccable`；工作区干净，origin 为 pikecode fork。
- npm shim 版本为 4.13.1，ENGINE_VERSION 为 0.1.35；源码、npm 包、已安装 skill 是不同交付物。
- 当前会话已发现仓库提供的 Impeccable skill，可以用 `$impeccable critique 指定组件`。其他项目需单独安装或使用全局安装。
- 项目架构：skill/ 为设计指导源文件；crates/ 为 Rust 检测与运行引擎；cli/ 为 npm 启动器；extension/ 为浏览器扩展；scripts/ 负责构建与分发。生成的 harness 目录仅随 skill 发布刷新。
- 使用发布版：在目标项目执行 `npx impeccable install --providers=codex --scope=project`，重启工具后用 `$impeccable init` 生成 PRODUCT.md，再用 document、critique、polish。Codex hook 需在 /hooks 批准。
- 扫描源码：`npx impeccable detect src/`；扫描渲染结果：`npx impeccable detect http://localhost:5173`。退出码 2 表示有发现，1 表示执行失败。
- 本地开发需 Bun；修改运行时先阅读 docs/ENGINE.md，再 `cargo build --release -p impeccable`，通过 `IMPECCABLE_BIN="$PWD/target/release/impeccable" node cli/bin/cli.js detect src/` 使用本地引擎。
- 本轮未执行安装、完整构建或检测，不将帮助命令等同于安装成功。

来源：本地 README.md、package.json、ENGINE_VERSION、cli/bin/cli.js 及 PATH/架构检查（2026-12-04）。

## 全局安装验证（2026-12-04）

- 已按 README 手动复制方式，将仓库已发布 Codex skill 4.13.1 安装到 `~/.agents/skills/impeccable`，供其他项目发现；重启 Codex 会话后生效。
- GitHub 下载失败，改从 npm 平台包取得 0.1.35 引擎，SHA-256 与仓库 engine-checksums.txt 完全一致，安装到 `~/.impeccable/bin/0.1.35/impeccable`。
- 全局 skill launcher 的 `--version` 与 CLI 的 `detect --list-rules` 均成功。未安装自动检测 hook；普通前端任务按需加载 skill，无需每次手动输入命令。

## 自动选择与项目提示词

跨电脑配置、技能选择与日常提示词见 [[knowledge/AI界面技能自动选择与项目提示词]]。
