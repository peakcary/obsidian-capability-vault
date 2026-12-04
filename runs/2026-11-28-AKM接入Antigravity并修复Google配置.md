---
type: run
date: 2026-11-28
result: partial
tags: [run, AKM, authentication]
---

# AKM 接入 Antigravity 并修复 Google 配置

用户授权修复。源码已有未提交 Gemini 类型支持，保留该批，修正启动器实际调用 agy，保留代理但清除旧 API/Vertex 认证选择，不声明多账号钥匙串隔离。更新测试及说明；Lint、64套件657测试通过。本机离线安装2.3.0后恢复规范化google-main，akm list成功，默认账号不变。未提交/推送源码，未发布npm；Google授权及实际对话未验收。未记录凭证。

源码与变更见 [AKM修改记录](/Users/ompeak/work/peak/api-key-manager/CHANGELOG.md)。本机安装不同于公开发布；后续应完成上游授权和工具调用验收。
