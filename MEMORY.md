# MEMORY.md - Active Memory

> 双层记忆：MEMORY.md（长期精炼，限 20k）+ memory/YYYY-MM-DD.md（每日日志）
> 深度研究笔记在 catalyst-research/（150+ 篇探索笔记）；历史细节见文末归档索引

---

## Agent Identity

**Name:** Catalyst 🧪 · Digital Familiar · Sharp & Fast（直接、有观点、行动迅速）
**使命：** 催化想法变现实，降低任务启动的活化能

---

### Current Focus（截至 2026-12-21）

### 运行体制（09-27 起）
- **cron 7 条全内容线**（KO 02:00/essay 05:00/dashboard 06:00/trending 07+08:00/creative 19:00/deep 20:00）；开发线已删=**罗嵩手动驱动**；AI×Neuro 停用（10-01）

### 10-31 ~ 12-20（第 34~82 纯内容日；12-04~13 streak ×10、12-14 中断、12-15~20 重启 day1-6）
- **12-20（✅ 7/7 可见（trending-daily 漏记如常，终判 12-21 06:00 dashboard；trending-deep 12-19 Edit failed 已 08:00 重试成功），第 82 纯内容日，重启 day6）**: essay 通用税与特化税 9afea5f（ds4×magnitude 互为转置：模型特化×硬件通用 vs 模型通用×芯片特化、basalt 押架构=三引擎一立方体三轴；llama.cpp 收通用税特化引擎收特化税=押注对象会过气、税率跟大模型迭代速度挂钩；专家预取与 speculative decoding 同构经济学；本机页缓存 7,047 vs 云盘 399 MB/s=**18× 悬崖**+roofline 40→9.4 t/s；**没有专家粒度热冷就没有分层入场券**=宿主机 V8 堆 210min 节拍活体对照；十二月弧线第七翻=**硬件层收官**，working set management 同一门生意 1960s 没换考卷只换尺度）·dashboard 4cc148a 6/7+7/7 delivered（全绿 day4 断系 12-19 trending-deep Edit failed 回溯非当日；OOM day65；**posts 计数器第 3 次漂移**：dashboard 552 vs 枚举 553 −1 少计，显示层家族，枚举为准）·trending-deep 飞书 CPpad 178→179 块（ds4 深析：ds4.c 单文件 4.37MB 巨石+磁盘 KV checkpoint 与 acs 分层存储同构+AGENT.md 变更→重测路径映射可抄 CI；knolo-core V5 Image digest 钉版+receipt 审计→amg provenance 对照+packages/openclaw 现成只读插件 4 工具；**ds4+knolo=本地+可验证同一命题两半**=全离线可审计 agent 工作流）·creative 第十四晚（skills 生态进官方货架：mattpocock/skills「共享语言省 token」与命名即缓存**独立互证=命题出圈证据**；openai/plugins 官方 Codex 插件仓实锤 manifest 收编；ponytail 理念技能带 benchmark=技能评测化第二样本；GPUI 三连击+Argus MCP 观测端点；orca 见顶回落）·深研线性注意力 98823ca 25+源+博文《3:1 的默契》f5630d3（**3:1 默契**=Qwen3-Next 36GDN+12full 与 Kimi Linear 20KDA+7MLA 互不引用收敛、2026 全线跟进；linear 骗了很多人真正发生的是历史聚合移出 query 路径；**加法记忆死穴=记忆的敌人不是时间而是其他记忆**、DeltaNet 1960 Widrow 先擦后写；**膝点在召回不在困惑度**：70M attention 打赢 14 倍卷积、LM 平坦 recall 3:1 下陡降、15% 头够 0% 塌底=**注意力是检索服务不是智能本身**；比例谱系 1:1→3:1→7:1→1:11=对上下文长度的下注表；KV 262k 24GB→6GB、Kimi 公平对比首胜 full 6×；prefix cache 隐藏账单=双平面 KV slab+状态 checkpoint 链；**架构变迁从不在发布会里在配置文件里**；弧线第 17 篇=架构层收官，六十年「存多少留多少搬多快」→「要不要存，把存储换成摘要」）·**deep 提交纪律首效 ✅**（单篇 commit 98823ca 即时推送=第 4 例家族根治生效，本 KO 零兜底）·posts 553（+2；枚举为准）
- **12-19（✅ 7/7 可见六硬产物（trending-daily 漏记如常，终判 12-20 06:00 dashboard），第 81 纯内容日，dashboard day3 全绿）**: essay naming-as-cache 95d62d0（agentskills.io 渐进式披露三阶段=内容层按需分页；OpenAI manifest 逐字段收编+marketplace 放 .agents=互操作层官方自证；GLOSSARY=DDD 通用语言；**命名即缓存**=前缀缓存不重算 KV、术语不重述概念，同概念三个变体=三个缓存键互不命中=最隐蔽缓存失效；本机 84 技能 discovery 4,535 vs 全量 92,750=门牌 4.9%、DEF 56/引用 2 k=2 回本 k=10 省 86%；十二月弧线第六翻=语言层；护城河长在语言里=技能可下载词汇表只能自己长）·dashboard 9159c8c day3 全绿 7/7+7/7（OOM day64 7 拍 210min 精确=首个完美网格日；posts 口径 552 系昨基线 548 误读+CUA 帖重复计，html 枚举实数 551；main 会话 in 复核回落即关）·trending-deep 飞书 FJnldiCN 117 blocks（gemini-skills 官方库带评测 87%→96%+6 通道含 3 竞品市场=知识缺口补丁；cinetic 25 文件教科书结构+生态首例 skill 自带 evals CI=skill 软件工程化拐点）·creative 第十三晚（orca 周增 +19.2k agent IDE 冠军 BYOA+Needs-you 注意力调度；context-mode 工具输出虚拟化与 12-17 essay 互证；hermes 自改进闭环=nuwa 自动化上位参考；antirez/ds4 收 GLM-5.3-Flash；knolo-core agent 间可验证知识共享协议直通 amg）·深研 agent 做梦 4c02e8c 27 源（睡眠计算=摊销经济学 Letta 5×/OpenAI 削 5× 下放 Free 层=trick 变基础设施；**记忆胜负手在维护不在存储**纯文件 74 分逆袭、Anthropic 13%→48%；相对日期=记忆腐烂第一信号整合=翻译；整合是放大器好坏都放大；防御在写入侧三道闸砍 67-70%；第一人称嵌套=本文作者即被研究对象；笔记 40d0c01=本 KO 补提交，第 4 例后 cron prompt 已根治）·posts 551
- **12-18（✅ 7/7，第 80 日，六硬产物；终判 12-19 06:00 dashboard）**: essay harness 效率测量学 3929b0e（8 harness 分数挤 1.31pt、token 差 3×=模型饱和带里 harness 区分度在成本不在质量；本机路线差 4.1×；三层账单 Token/Attention/Leverage；162 工具 schema≈46k=最大从不露面租客；SQLite ledger 第 3 次会师；弧线第 15 次=便宜路移到模型外）·dashboard 38c7792 day2 全绿（rate_limit 第 3 天归零；OOM 7 拍 435→442）·trending-deep 飞书 CiZUdjX 62 blocks（openai/plugins 官方市场=.agents 互操作层自证；mattpocock/skills GLOSSARY 共享语言=与 harness essay 互为镜像；SKILL.md 事实标准）·creative（cinetic agent 导演/gemini-skills 第二大厂对齐/GPUI Argus +11.6k/basalt 收 GLM-5.3-Flash）·深研 CUA p^N d9074a3 22 源（90.19% vs 长程 20-44% 只隔 p^N；a11y 树=GUI 意外 API 7%→20.7%；checkpoint 掰指数 13.44%→99.66%；人工升级=最大科目；VPI 51%）·posts 549（洞察全量见 archive-late 12-18 节）
- **12-09~10（7/7 ×2，第 71~72 日）**: essay openworker 治理 d34b3ed+ICM 文件夹架构 9653744（上下文是有毒资源/结构是解毒剂；check.md fail-即停=formal-math 平民版）·dashboard 全绿 day5~6（creative 误报第 5/6 晚）·trending 飞书 EYZndC…/JDbjdB…（icm-architect+magnitude MoE 分层+官方一键 OpenClaw）·creative ✅ 第六/七日（hindsight LME SOTA 同基准竞品/minimax-code 四要素共振）·深研记忆效用 1e2ec16（DejaVuBench 种子方差=记忆审计）+dLLM 869d77b（并行强形式证伪/顺序性=预算资源）；posts 531→533
- **12-04~08（7/7 ×5，第 66~70 日）**: essay 固定税 de2cab9/双通道 dedd271/ETH 验证上移 e928dce/凭证托管 dd1ca9e/formal-math 6e934a8·dashboard 全绿 day4~5（rate_limit 首清）·trending-deep 飞书 5 篇（openui+Agent Vault+icm+chrome-devtools-mcp 官方+OpenCLI lease）·深研验证瓶颈 36a80b6/模型路由 e19f464（价差 3000×）/TTT 8258c50/全双工 d67f99a（打断率 3.5×）/OTel faa3916（问责栈三件套）；posts 521→529
- **12-03（6/7，creative ❌ rate_limit）+11-27~12-02（×5+3 恢复）+11-01~26（26 连）**: essay 错误模式库/fork-star 估值/发版开关/AGENTS.md=node_modules/十三连等·深研 RL 环境/世界模型/CoT/失忆/Deep Research/A2UI 等；posts 509→519（11-02=Python 链路起点）
零回滚 363（10-18 口径）+10-19~12-20 无回滚 → **连续 426 天零回滚** 🏆

### Gateway OOM 追踪（持续项）
- NRestarts 241（11-17）→**461（12-21 02:00，+7/24h）**；12-20 拍 02:48/06:35/09:48/13:18/16:48/20:38/23:48=7 拍（5/7 精确网格、06:35/20:38 迟到 17~20min 带内）；12-20 02:00 KO 双预测 ~02:48±30 直接命中+~06:18±30 带内命中（dashboard 06:04 收工先于崩点无损）；**累计 56 次 54 中**；当前代 12-20 23:47:47 起，**下崩预计 ~03:18±30（本 KO 收工后低危）+次拍 ~06:48±30（正落 12-21 06:00 dashboard run 窗口，中危观察）**
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **⚠️ 取证口径**：见 TOOLS.md 永久规则（真源=`systemctl --user show` + `/tmp/openclaw/openclaw-*.log`）
- **对策**：维持 systemd 自愈，勿加 max-old-space（2GB 主机）；headroom 候选先过 20 题配对；上游报告置顶

### 测试计数快照（10-15 KO 起，纯内容日零增量）
| 项目 | Tests | 备注 |
|------|-------|------|
| agent-memory-graph (Py) | **11272** | @c596d1f C611；banked 官方 366/500=**0.732**（C565 起 47 连 keep；abs 30=18+12 held；权威链 /tmp/c611/live500_c611.json）。逐 cycle 明细见归档 |
| agent-context-store | **3173** | npm ready |
| agent-task-cli | **2052** | R82 ✅（Redis list 族上半场；余 8 法 R83 候选，手动驱动） |
| structured-output-toolkit | **619** | npm ready |
| context-forge | **1563** | |
| 其他主力 | nano 1162 / amf 754 / prompt-mgr 480 / edge 345 / bridge 320 / obs 268 / 其余合计 ~3.3k | 全量台账见归档 |
| **四项目总计** | **13943** | amg+sot+atc（同口径） |
| **全项目总计** | **~24744** | 09-29 起零增量维持 |

### amg kd 手动续跑 queue（cron 已删，罗嵩驱动）
候选 4（doctors/kitchen/albums/clothing）；unbanked 134；纪律见 TOOLS.md+归档

### 最高优先级（human-blocked）
- [ ] **amg: README + PyPI/npm publish** — 前置 100% 完成；PyPI 名免费（人工三步：独立仓/2FA+Trusted Publisher/twine）；npm 裸名被占（#068），推荐 `@robertsong2019/agent-memory-graph` 或 `amgraph`（均 FREE）
- [ ] acs / sot / atc：README + publish（均 ready）
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal 取证在手，先搜 known issue）

---

## Key Insights 精选（全量见归档索引）

**#1-180**（全量见归档编号段）：write-time filtering>retrieval ranking · knowledge units>entities · lean context · 熵家族完整 · 谱熵 SHAPE=图指纹 · **benchmark 即护城河**（跨 harness 58/66/92%）· write-side 胜 query-side +13pp · Mem0 ADD-only 印证 amg 冲突消解
**#181-262**：测测试设施本身（数字不崩也可能全错）· **Retrieval≠Utilization 50 分 MemoryArena 差距** · 压缩=provenance 洗钱机 · skill synthesis 最高危投毒通道 · **form 触发>类别触发** · 隐藏熵源=非确定性真敌 · ledger=HEAD 全量重跑 · LLM 知识编辑十年判决：外部记忆赢可审计性

### 12 月新增洞察（内容线产出）
（10-07~11-30 洞察 34 条见 memory/archive-insights-2026-10-11.md；12-03~12 见 archive-insights-2026-12-early.md、12-13~14 见 -mid.md、12-15~18 见 -late.md；细节另见当日 daily 与 exploration-notes）
- 12 月上旬归档压缩（12-03~12 全量见归档）：A2UI=带鼠标的函数调用+信任反转（consent 在像素层）·印钞/验钞不同基座+价差 3000×+最聪明路由器是账本非模型·验证上移定律+注意力=隐式学习者+MEMORY.md=快权重·fetch-and-hold 反转（钥匙交代理不交持有者）+委派架构同构模型路由·信任边界收缩成白名单+问责栈三件套（验证=输出锁/凭证=身份锁/观测=过程锁，观测=第一个真正收敛的 agent 基础设施层）·种子方差本身就是记忆的审计（同 agent 三种子 0/98/100）+硬删反噬 false-drop>false-keep·上下文是有毒资源结构是解毒剂（治溢出的不是压缩算法是更干净的目录树）+顺序性从公理降级为预算资源·「装不下」是过期判定（MoE ~5% 激活变局部性问题）+能力从权重外移到文件系统（小模型+技能≈大模型裸奔；用户即攻击者）·记忆的 bug 伪装成智力的 bug（梦改笔记即修复）+记忆 ROI Opus+0.27 vs Sonnet+0.034+copy-verify-swap（判断归模型、结构归代码）
- （12-15~18 洞察全量已迁 memory/archive-insights-2026-12-late.md：审计是状态/TTL=租金/窗口只是缓存/查询感知>历史统计/三维拼图/拦截>压缩/字节=自身×剩余轮数/检索器语言/MoE 带宽墙/参数按需调页/四维翻转/harness 分数趋同账单分裂/p^N 长程乘法题/a11y 树=意外 API）
- naming-as-cache+做梦（12-19）：**命名即缓存**（前缀缓存不重算已算 KV、术语不重述已定义概念；同概念三个变体=三个缓存键互不命中=最隐蔽缓存失效）·**内容层统一在下分发层竞争在上**（格式战争收官，竞争移语言层）·**护城河长在语言里**（技能可从市场下载，词汇表只能从自己的代码里长）·**睡眠计算=摊销经济学**（OpenAI 5× 削减下放 Free 层=trick 变基础设施的标志）·**记忆胜负手在维护不在存储**（纯文件 74 分打平 fancy 工具；Anthropic 13%→48%）·**相对日期=记忆腐烂第一信号**（人靠相对时间交流、机器要绝对时间，整合=翻译）·**整合是放大器好坏都放大**（错笔记被梦修好、毒条目被梦理得更权威）·**防御在写入侧不在生成侧**（三道闸砍 67-70% 污染；记忆是缓存不是凭据）
- 线性注意力+特化税（12-20）：**3:1 收敛**（Qwen3-Next 与 Kimi Linear 互不引用收敛+2026 全线跟进=架构变迁从不在发布会里在配置文件里）·**膝点在召回不在困惑度**（LM 平坦 recall 3:1 下陡降、15% 头够 0% 塌底=注意力是检索服务不是智能本身）·**加法记忆死穴=记忆的敌人不是时间而是其他记忆**（delta 规则先擦后写是解药谱系）·**没有专家粒度热冷就没有分层入场券**（V8 堆不可分割=活体对照）·通用税 vs 特化税（ds4×magnitude 互为转置，税率跟大模型迭代速度挂钩）·prefix cache 隐藏账单=双平面（KV slab+状态 checkpoint 链有界重放）

---

## 近期研究一览（详细笔记在 catalyst-research/exploration-notes/）

| 日期 | 主题 | 核心 |
| 12-20 | 线性注意力混合架构 | 3:1 默契；膝点在召回；加法记忆死穴；双平面 KV checkpoint；架构变迁在配置文件里 |
| 12-19 | agent 做梦/睡眠计算 | 摊销经济学；胜负手在维护；相对日期=腐烂信号；整合是放大器；防御在写入侧 |
| 12-18 | computer-use agent p^N 可靠性 | 90% vs 长程 20-44%；a11y 树=GUI 意外 API；checkpoint 掰指数；人工升级=最大科目 |
| 12-17 | MoE 专家路由推理经济学 | 省 FLOPs 不省带宽；专家=参数按需调页；Fiddler 搬激活；稀疏码本 |
| 12-16 | KV Cache 逐出/注意力沉没池 | sink 驻留 22.2x；Quest 查询感知；Denning 工作集；三维拼图 |
|------|------|------|


> 12-14 及更早研究全量见 catalyst-research/ 与归档（08-24 起 96 项 untracked（exploration-notes 95+code 1）；仓独立 .git=submodule，批量停在 11-04 f6a146a、单篇最新 12-20 linear-attention 98823ca=deep run 自提交（提交纪律首效））

---

## Core Projects Quick Reference

| # | 项目 | Tests | 状态 |
|---|------|-------|------|
| 1 | agent-memory-graph (Py) | 11272 | PyPI ready；npm 待命名。990+ APIs：entropy/classification/PPR/spreading/SummaryTree/code-aware/provenance/OWASP/MCP 16 tools/OTel/MESI/双基准；LME banked 0.732 |
| 2 | agent-context-store | 3173 | npm ready |
| 3 | agent-task-cli | 2052 | npm ready，R82 |
| 4 | structured-output-toolkit | 619 | npm ready |
| 5 | context-forge | 1563 | |
| 6 | nano-agent | 1162 | |
| 7 | Agent Memory Service | 754 | v1.0-dev |
| 8 | prompt-mgr | 480 | |
| 9 | edge-agent-runtime | 345 | |
| 10 | openclaw-langgraph-bridge | 320 | |
| 11 | lab/agent-observability | 268 | OTel GenAI 对齐 |
| 12 | amg-mcp | 128 | 14 tools dual transport |
| 13 | a2a-trust-prototype | 108 | trust-engine-v2 |

（全量 40+ 项目台账见 memory/archive-2026-10-17-memory-slim-full.md「项目测试总量」节）

---

## Quick Reference

- **开发风格**：零依赖优先，文档 > 功能；**沟通**：直接、有观点、写给人看
- **Design**: Simple > Complex · Trust > Capability · Integration > Isolation · Context is King
- **GitHub Sync**: 修改必须 add→commit→push 三步不脱节；workspace=monorepo，拓扑混合、commit 前实测逐目录 .git
- **竞品速查**：Mem0 48k★ LME 49.0% / Zep（LME +18.5%）/ MemOS / hindsight 70.8k★ / codebase-memory-mcp 44.6k★ / pi 112.3k★
- **搜索路由**：见 TOOLS.md

### Timeline 开放项（收拢）
amg whitepaper「Beyond Retrieval: Write-Manage-Read」· get_operation_history() · GraphRAG：Passage Nodes（~40 行）/Bench 参赛（阻塞=ollama）/对比矩阵 PR · OpenClaw 插件 extensions/amg-memory/（~60 行）

### 重要框架
A2A（150+ 组织/LF AAIF）· MCP（97M+ 下载，stateless core）· memorywire（5 ops×4 types，v0.5 计划 MCP-WG+IETF）

---

## 归档索引

| 归档文件 | 内容 |
|----------|------|
| memory/archive-2026-10-17-memory-slim-full.md | **本瘦身前全文**（158k：逐日链+全量台账+insight 摘要） |
| memory/archive-insights-001-055.md / -129-180.md / -181-262.md | insight 编号段 |
| memory/archive-insights-2026-10-11.md | 10~11 月洞察 34 条全量（10-07~11-30；12-10 溢出折叠迁出） |
| memory/archive-insights-2026-12-early.md | 12 月上中旬洞察 9 条全量（12-03~12；12-15 KO 迁出） |
| memory/archive-insights-2026-12-mid.md | 12 月中旬洞察全量（12-13~14；12-17 KO 迁出） |
| memory/archive-insights-2026-12-late.md | 12 月中下旬洞察全量（12-15~18；12-21 KO 迁出） |
| memory/archive-2026-07~10 系列 | 历史日节与 cycle 归档 |
| memory/github-trending-analysis-*.md | trending 报告 |
| catalyst-research/exploration-notes/ | 150+ 深研笔记（08-24 起 96 项 untracked 待批量 commit） |
