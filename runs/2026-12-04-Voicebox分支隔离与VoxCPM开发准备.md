---
type: run
date: 2026-12-04
result: success
reusable: true
validation: 本地源码合并、构建、API与回归通过；人工听校与安装包待验收
---

# Voicebox 分支隔离与 VoxCPM 开发准备

## 请求与决策

复用 [[knowledge/Git Fork独立开发与上游同步管理]]，为 Voicebox 长期定制建立独立集成与功能分支。项目主档案：[[projects/Voicebox本地配音]]。

## 实际执行

- 原始 HEAD：16716e8，已存在旁白工作台与 MLX 加速定制。
- 建立 backup/pre-fork-layout-20261204，保留原始提交引用。
- 建立 peak/main，保存原有 MLX 修改为 b638208，原有研究文件为 b98e393；这些是保存既有工作，不代表本次完成运行验收。
- 建立 feat/voxcpm2 与 /Users/ompeak/work/peak/voicebox-voxcpm worktree。
- upstream 配置为 https://github.com/jamiepine/voicebox.git（来源：仓库 README），pushDefault=origin，pull.ff=only。
- 原目录工作区已确认干净；两个 worktree 指向 b98e393。

## 边界与下一步

未推送、未重写 main、未合并上游、未修改 CI 或发布工作流、未实现 VoxCPM 引擎。上游 fetch 等待网络响应，需核实后再做同步分支。VoxCPM 实施前按仓库 .agents/skills/add-tts-engine/SKILL.md 做依赖审计，先验证生成再接界面及打包。

## 集成第一阶段增量

feat/voxcpm2 已提交 3f432f1：新增依赖审计 docs/research/voxcpm2-integration-audit.md、修改台账，并将 CI push 范围扩展到 peak/main（尚未合回，云端未运行）。建立 /tmp/voicebox-voxcpm-audit-venv，Python 3.12.14。已确认 HF 模型 API 与 PyPI API 可达、模型仓库文件清单可读取；Git 上游抓取 35 秒超时。依赖解析未完成；无模型推理、音质或打包成功证据。发现 AudioVAE JIT 源码打包需求及 V2 自动优先 MPS 的 CPU 测试约束。

随后显式使用 PyPI 的依赖 dry-run 成功解析 146 包（仅 VoxCPM + transformers/numpy 约束，非完整 Voicebox 依赖）；torch/torchaudio 被解析成不同版本，运行测试前需固定配套版本。未实际安装。

## 持续开发增量

SSH 上游抓取成功，upstream/main=92112c1；3 个本地独有、197 个上游独有提交。sync/upstream-20261204 无文本冲突合并，通过 app/web 类型检查、Web 构建、31 项针对性后端测试，保留旁白入口与 MLX 文件。功能分支已吸收同步；peak/main 尚未更新。本地 main 已镜像上游并跟踪 upstream/main，原 main 有备份，远程 origin/main 未改。

VoxCPM 兼容修复隔离在 /Users/ompeak/work/peak/VoxCPM-voicebox 的 fix/voicebox-attention-mask，修复二维 attention mask、显式 CPU 与本地加载器 device/dtype 参数。注意力等价测试通过；随机权重缩小模型 CPU/MPS 均输出有限波形，不代表预训练音质。决定用专用运行环境与独立 worker 隔离模型依赖，安装脚本从固定源码提交应用最小补丁并构建 wheel，不改原仓库工作区。完整权重下载与预训练验证仍进行中。

## 首版源码里程碑验收

- 自用主分支 peak/main=f49166a；功能分支 feat/voxcpm2=cc689b4，工作树内容一致且均干净。同步分支 sync/upstream-20261204=4f64318；本地 main=92112c1 跟踪 upstream/main。远程未推送。
- 首版已支持 VoxCPM2 模型管理、参考音频克隆、自然语言风格指令、48kHz 生成、历史与 WAV 导出。沿用既有默认引擎，不扩展设计音色和流式功能。
- 运行环境隔离于各 worktree 的 data/runtimes/voxcpm；固定源码与补丁可复现生成 2.0.2+voicebox.1 wheel。CPU override 与二维 mask 修复在独立 VoxCPM worktree db12379 保留，未改原模型主分支。
- 44 项相关后端回归通过；另在无 torch/transformers/VoxCPM 的最小环境中，6 项 worker 协议测试通过。app/web 类型检查、Web 构建、notices 输入校验通过；云端 CI 尚未执行。
- 模型两份大权重 SHA-256 与 HF LFS 元数据一致，已复用 HF 缓存。
- 完整 CPU 与 MPS 生成/克隆通过；MPS 原生短句克隆 3.04 秒音频耗时 6.67 秒。Voicebox 10-step + 风格指令适配器 2.72 秒音频耗时 11.33 秒。设置不同，不作为可比基准。
- 实际 API 创建音色、上传真人参考、排队生成、历史完成和 WAV 导出通过；冷请求总耗时 29.46 秒，输出 48kHz。
- 首次 API 验证发现 Python 可执行文件 resolve 绕过 venv 的问题，改为保留符号链接并增加回归。关闭 worker 使用 EOF 优先，避免直接终止造成资源回收警告。

### 产物与后续边界

- 使用说明：/Users/ompeak/work/peak/voicebox/docs/research/voxcpm2-development.md。
- 详细审计与实测 JSON：同目录 voxcpm2-integration-audit.md、voxcpm2-validation-results.json。
- 试听：/Users/ompeak/work/peak/voicebox-voxcpm/data/validation/voxcpm2-20261204/voicebox-api.wav；同目录保留 CPU/MPS 及适配器试听。
- 未重新启动现有应用，未更新用户已有音色数据库，未打包/发布，未运行所有旧引擎的真实模型回归。主工作目录已配置可用的独立模型 runtime。
- 下一步由人工听校读音、自然度与音色相似度；此前不能宣称音质已验收。源码接入与产品安装包发布分别验收。

## M4 速度专项实测

完成首次生成加 12 次预热后样本（3种长度 × 2种步数 × 2次）。模型加载14.74秒；首次生成42.98秒，需与预热生成区分。10步：13字/2.72秒音频耗时8.33秒，45字/8.48秒耗时24.93秒，114字/18.40秒耗时51.88秒。5步对应耗时7.83、22.06、49.89秒，音频时长2.72、8.96、19.20秒。配置为MPS bfloat16、同一真人参考与风格前缀、固定种子42、未编译、非流式；计时包含参考编码和解码。5步音质未听校。

脚本、原始数据、汇总和每次试听保存在 /Users/ompeak/work/peak/voicebox/data/validation/voxcpm2-speed-20261204/。没有改默认10步，也没有改源码或运行服务。

## 本机模型对比

同一45字中文，无风格指令，预热后各两次。Kokoro CPU（Xiaoxiao预设）平均1.99秒生成8.20秒音频；Qwen CustomVoice MLX 1.7B（Serena预设）12.84秒/8.96秒；VoxCPM2 MPS 10步22.82秒/8.00秒；Qwen Base MLX 1.7B克隆54.07秒/9.44秒。克隆模型使用同一自生成中文参考；预设模型不是克隆，不能据速度推断质量。VoxCPM中等文本独立补跑，排除Kokoro同时测试的竞争。原Kokoro Xiaobei未缓存，改为已有Xiaoxiao后成功。

原始输出、试听和 comparison-summary.json：/Users/ompeak/work/peak/voicebox/data/validation/model-comparison-20261204/；补跑分别位于 model-comparison-kokoro-20261204 和 model-comparison-voxcpm-20261204。未改源码或现有运行服务。

## 使用策略知识归档

按用户要求，将速度与性价比结论整合进既有 [[workflows/中文配音模型与音色选择参考]]，在 [[workflows/Voicebox 使用与优化指南]] 增加入口摘要，并补充 [[decisions/2026-11-25 中文配音模型选择策略]] 与项目主档案。保留 Ming 历史用户偏好，区分源码可用与现有安装版/运行服务，未修改全局默认或推送笔记。
