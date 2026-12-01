---
type: run
date: 2026-12-01
capability: iTerm2 与 zsh 终端配置
result: success
reusable: true
validation: partial
tags:
  - run
  - iterm2
  - zsh
  - powerlevel10k
---

# iTerm2 与 Powerlevel10k 终端配置整理

## 请求与范围

用户希望把 iTerm2、Oh My Zsh 与当前 Powerlevel10k 主题的配置经验整理到 Obsidian，便于后续复用。

## 环境与前提

- 活动 Obsidian Vault：`/Users/peakom/work/obsidian-capability-vault`
- Shell：zsh；Oh My Zsh 加载 `powerlevel10k/powerlevel10k`
- iTerm2 Shell Integration 已由 `~/.zshrc` 加载。

## 执行摘要

- 检查活动 Vault 的目录、知识条目模板、索引与执行记录约定。
- 汇总 iTerm2 Profile/Badge、zsh 启动流程、Oh My Zsh 与 P10k 的职责关系。
- 记录 `vcs` 段被注释会导致 Git 分支消失，以及状态符号自定义和 zsh 通配符误用的排查经验。
- 关联 iTerm2 与 Powerlevel10k 官方文档。

## 结果与产物

- [[knowledge/iTerm2与OhMyZsh的Powerlevel10k终端配置]]
- 更新 [[knowledge/知识索引]]
- 更新 [[runs/执行记录索引]]

## 验证

- Vault 中目标文件此前不存在，未覆盖已有笔记。
- 本机 `~/.zshrc`、`~/.p10k.zsh` 曾通过 `zsh -n` 语法检查。
- Obsidian 视觉渲染和每个 pane 的最终角标显示未逐一截图验证。

## 问题与失败

- iTerm2 运行中继续使用旧 Badge 的情况说明，直接写偏好 plist 不保证运行时立即重新载入。
- Git 状态符号被误当作命令输入时，zsh 会把 `?` 解释为通配符。

## 可复用经验

- 先分辨终端模拟器、Shell、框架、主题和 Shell Integration 的职责，再定位设置文件。
- P10k 的 Git 段需要在 `POWERLEVEL9K_LEFT_PROMPT_ELEMENTS` 或 `RIGHT_PROMPT_ELEMENTS` 中启用 `vcs`，且当前目录必须是 Git 工作树。
- 改主题配置后执行 `p10k reload`；涉及 iTerm2 运行时状态时优先使用应用设置或会话控制序列，并避免强制退出正在执行任务的终端。

## 后续动作

- [ ] 在实际 pane 中确认 `✎`、`+` 字符字体呈现
- [ ] 若角标仍有旧值，检查 iTerm2 是否有其他 Profile 或会话启动脚本覆盖
