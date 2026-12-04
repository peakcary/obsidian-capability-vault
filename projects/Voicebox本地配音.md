---
type: software-project
project_kind: 外部项目本地集成
status: testing
created: 2026-11-26
updated: 2026-11-26
verification: 见正文验证边界
tags: [projects, software]
---

# Voicebox本地配音

## 定位

为诗词与其他中文内容提供本地语音生成，不承担网站在线播放。

## 已完成与证据

- 本地源码 `/Users/ompeak/work/peak/voicebox`，分支 main，远程 `git@github.com-pikecode:pikecode/voicebox.git`。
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
