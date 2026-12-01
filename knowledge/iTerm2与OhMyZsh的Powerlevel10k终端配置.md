---
type: knowledge
knowledge_type: 终端与 Shell 配置
verification: partially-verified
created: 2026-12-01
updated: 2026-12-01
tags:
  - knowledge
  - iterm2
  - zsh
  - oh-my-zsh
  - powerlevel10k
---

# iTerm2 与 Oh My Zsh 的 Powerlevel10k 终端配置

## 定义

这套终端由几层组成：

| 层 | 工具 | 作用 |
| --- | --- | --- |
| 终端模拟器 | iTerm2 | 管理窗口、标签页、分屏、Profile、标题和角标 |
| Shell | zsh | 解释命令并加载用户启动配置 |
| Shell 框架 | Oh My Zsh | 管理 zsh 主题与插件 |
| 提示符主题 | Powerlevel10k（P10k） | 显示目录、Git 分支、Git 状态和命令状态 |
| Shell 集成 | iTerm2 Shell Integration | 向 iTerm2 提供当前目录、主机等会话信息 |

当前配置使用 `powerlevel10k/powerlevel10k`；P10k 的个人配置位于 `~/.p10k.zsh`，由 `~/.zshrc` 加载。iTerm2 的 Shell Integration 也在 `~/.zshrc` 中加载。

## 已核验事实

### 多窗口识别

- iTerm2 Profile 可设置 tab/window 标题和 Badge（分屏角标）。标题适合显示当前路径；Badge 可通过 iTerm2 变量显示会话信息。
- Badge 文本可以被会话中的 OSC 控制序列覆盖。只编辑偏好设置文件时，运行中的 iTerm2 可能继续使用内存中的旧 Profile 值。
- 本机默认 Profile 的 Badge 文本已清空，tab 和 window 标题设置为当前路径。`~/.zshrc` 在 iTerm2 Shell Integration 加载后发送清空 Badge 的 OSC 序列，让新启动的 zsh 会话清除旧角标；当前已打开的 pane 也曾通过终端控制序列清除。

### Powerlevel10k 与 Git 提示符

- `POWERLEVEL9K_LEFT_PROMPT_ELEMENTS` 中必须启用 `vcs`，P10k 才会显示 Git 分支和状态；它只在 Git 工作树中显示。
- 本机自定义 formatter 中，未暂存变更数量原来显示为 `!N`，未跟踪文件数量显示为 `?N`。现已改成 `✎N` 和 `+N`。
- 例如 `main ✎91 +5` 表示当前分支为 `main`，91 个已跟踪但未暂存的变更，5 个未跟踪文件。使用 `git status --short` 查看文件清单；确认当前目录是否属于仓库可运行 `git rev-parse --show-toplevel`。
- `?` 在 zsh 命令行中是通配符。不要把提示符里的 `?N` 当作命令直接输入；若要查看状态，应执行 `git status --short`。

### 修改与刷新

- 修改主题、Git 段和状态符号：编辑 `~/.p10k.zsh`，执行 `p10k reload` 刷新当前提示符。
- 修改 Shell 启动逻辑：编辑 `~/.zshrc`，在新 Shell 中自动生效；当前交互式 zsh 可运行 `source ~/.zshrc`。
- 修改 iTerm2 Profile 时，优先在 iTerm2 设置界面保存。直接编辑 plist 可能不会即时刷新运行中应用缓存的 Profile。
- 本次 `~/.p10k.zsh` 与 `~/.zshrc` 的修改都经过 `zsh -n` 语法检查；角标和字体符号的最终显示效果仍应在实际 pane 中观察。

## 常见误区与故障判断

1. **Git 分支消失**：先检查 `~/.p10k.zsh` 的 `vcs` 是否被注释，再确认当前路径属于 Git 工作树。`vcs` 注释掉时，仓库状态和分支都不会显示。
2. **角标仍显示旧电脑名**：iTerm2 运行中可能保留已有 Badge 状态或旧 Profile 缓存。核对 Profile 的 Badge 文本，并在 shell 启动时清空旧 Badge；不要为了刷新配置直接强制退出仍有任务运行的终端。
3. **`!N`、`?N` 被误认为图标缺失**：它们可能是 P10k formatter 主动输出的普通字符和状态计数，并不意味着 Nerd Font 缺失。只有在符号变成方框或乱码时才检查字体。
4. **把 `?N` 当命令执行**：zsh 会把 `?` 当作文件名通配符，可能报 `no matches found`。这是命令输入错误，不代表 Git 文件被修改。

## 来源

- [iTerm2 Badges 官方文档](https://iterm2.com/documentation-badges.html)（访问日期：2026-12-01）
- [iTerm2 Shell Integration 官方文档](https://iterm2.com/documentation-shell-integration.html)（访问日期：2026-12-01）
- [Powerlevel10k 官方示例配置：p10k-lean.zsh](https://github.com/romkatv/powerlevel10k/blob/master/config/p10k-lean.zsh)（访问日期：2026-12-01）
- [[runs/2026-12-01 iTerm2与Powerlevel10k终端配置整理]]

## 被哪些能力使用

- 暂无独立能力卡；这是当前机器的配置知识与故障排查记录。
