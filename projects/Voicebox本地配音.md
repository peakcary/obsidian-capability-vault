---
type: software-project
project_kind: 外部项目本地集成
status: testing
created: 2026-11-26
updated: 2026-12-04
verification: 见正文验证边界
tags: [projects, software]
---

# Voicebox本地配音

## 定位

为诗词与其他中文内容提供本地语音生成，不承担网站在线播放。

## 已完成与证据

- 本地源码 `/Users/ompeak/work/peak/voicebox`，分支现为 peak/main（2026-12-04），远程 `git@github.com-pikecode:pikecode/voicebox.git`。
- 本轮成功调用中文男声和 Serena 女声生成试听。
- 修正 MLX CustomVoice 加载器：优先读取完整模型缓存，避免已缓存仍联网查询版本触发 SSL 失败。
- 生成成功和有音量已验证，读音正确未验证；用户反馈“鸛”等错音。

## 下一步

- [ ] 对繁简文本、上下文和音色做受控发音对比。
- [ ] 对缓存优先加载补适当验证，整理改动并决定是否提交。
- [ ] 将配音错误与修正纳入听山审核记录。

## 风险与验证边界

只记录已有证据，不用完成百分比推算状态。部署与本地开发分别验收；后续工作在此维护唯一待办，执行过程写入 runs 并回链。

## 位置与关联

- [[projects/听山诗词阅读与朗读]]
- [[workflows/Voicebox 使用与优化指南]]
- [[runs/2026-11-26-项目管理体系与首批建档]]

## Git 档案

- [[projects/repositories/voicebox]]

## 2026-11-26 英语应用配音增量

为 [[projects/word-atlas|见词]] 生成40条英语佳句（Kokoro Heart为主，部分Qwen Aiden重试），38条通过自动质检接入，其余2条需人工听校。MLX Whisper短音频出现结束后幻觉尾文，按实际时长过滤片段并确定性解码复核；未改服务全局配置。生成和转写检查不等于读音已人工验收。


## 2026-12-04 分支维护与 VoxCPM 规划

已建立 peak/main 与 feat/voxcpm2 独立 worktree，保存既有 MLX 与研究修改。计划将 VoxCPM2 作为 voicebox 可选引擎，模型仓库先保持独立。

- [x] 完成上游抓取与源码整合，本地 main 镜像化；远程 main 未改。
- [x] 完成 VoxCPM 依赖审计、CPU/MPS 验证及首版 backend/界面接入。
- [x] 为 peak/main 补充 CI 和 worker 协议测试；云端 CI 尚未运行。
- [ ] 安装包发布另行排期，核验自用标签和自动更新渠道。

证据：[[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]；分支规则：[[knowledge/Git Fork独立开发与上游同步管理]]。

## 2026-12-04 VoxCPM2 首版已合入

源码位于 peak/main=f49166a；44 项针对性回归、类型检查、Web 构建、真实 API 生成到导出通过。主工作目录已安装独立模型 runtime，既有应用未重启，既有音色数据未迁移。当前是源码可用里程碑，未发布安装包。

- [ ] 试听 VoxCPM2 中文样本，核验读音、自然度和音色相似度，再决定是否作为日常配音引擎。
- [ ] 继续原有繁简字/上下文/音色的受控读音对比。

使用和测试边界见项目 docs/research/voxcpm2-development.md；执行证据见 [[runs/2026-12-04-Voicebox分支隔离与VoxCPM开发准备]]。

## 模型使用分工（2026-12-04）

已将本机横向速度比较和性价比建议整合到 [[workflows/中文配音模型与音色选择参考]]，日常入口为 [[workflows/Voicebox 使用与优化指南]]。这是使用建议，未修改默认模型；人工音质验收继续保留为待办。
