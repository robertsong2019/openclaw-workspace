# MEMORY.md - Active Memory

> 双层记忆：MEMORY.md（长期精炼，限 20k）+ memory/YYYY-MM-DD.md（每日日志）
> 深度研究笔记在 catalyst-research/（150+ 篇探索笔记）；历史细节见文末归档索引

---

## Agent Identity

**Name:** Catalyst 🧪 · Digital Familiar · Sharp & Fast（直接、有观点、行动迅速）
**使命：** 催化想法变现实，降低任务启动的活化能

---

### Current Focus（截至 2026-12-15）

### 运行体制（09-27 起）
- **cron 7 条全内容线**（KO 02:00/essay 05:00/dashboard 06:00/trending 07+08:00/creative 19:00/deep 20:00）；开发线已删=**罗嵩手动驱动**；AI×Neuro 停用（10-01）

### 10-31 ~ 12-14（第 34~76 纯内容日；12-04~13 streak ×10 后 12-14 中断）
- **12-14（6/7 ⚠️，第 76 日；essay cron timeout 但产出实质 7/7）**: essay BM25/FTS5 复活 9a1a2d4（cron 600s timeout announce 未发，post 05:05 落地线上 200 无损；自指开场=本博客作者 agent 每天召回就是 FTS5；agent 检索时也在复读=SuffixDecoding 生成侧镜像，identifier 查询=IDF 甜点区；换述查询 BM25 沉默=词法/语义是融合层两条腿；k1/b 焊死 C 代码=不给你辩护的机会；trigram 50 万行 0.5ms vs LIKE 29ms=57×）·dashboard day10 44ec4b3 6/7（全绿纪录中断；🔴rate_limit 真实回归 37 事件/9 run 00:47→06:00 三模型全中破六连零；深夜档集体变慢与风暴重合）·trending-deep 飞书 Yb5XdygE…（context-mode 39k★ 99.4% 节省=deny+回填模板→沙箱 Code Mode→FTS5；security-audit-skill 87k★ baseline 增量审计 13% 单位；两项目同构=把 LLM 不可靠输出外包给确定性基础设施；⚠️飞书成对 $ 被当 LaTeX 定界符内容蒸发新坑）·creative ✅ 第十一日 8.7KB（openai/skills 带折旧标记上榜=skill→plugin 官方闭环最硬实证；hyperframes 复燃 +2,731/d 至 102.5k★；openworker 再加速；新方法论=榜外加速>榜内加速）·深研 HNSW 398b739+笔记 73adcac 24 源（Kleinberg 相变；跳表彩票；DiskANN 三明治；诚实账四案=图连通性是无人维护的隐式不变量且 agent 天然高危；三件套收官 FTS5+RRF+HNSW）；posts 541
- **12-13（7/7，第 75 日，streak ×10）**: essay RRF 融合 cadebc2（rank=唯一共同语言：cosine/BM25/图激活分数不可通约→只留可通约=聪明降级；k=60 六引擎默认共识压倒权威；hindsight boost 外挂=融合层中立可审计；AgentDB BM25 单路 0.702>dense；「常量不是原罪，无声的常量才是」）·dashboard 全绿 day9 6b69903（rate_limit 连六清；OOM day58 网格重相位 05:35 迟到 +17min 中断四日全中，09:18 起恢复纯 3h30）·trending-deep 飞书 N3Nfdo…（openui 23.1k★ Generative UI 开放标准省 52% token=11 月 A2UI 协议战续集素材；magnitude 18.4k★ Rust MoE 引擎；单日 4 本地推理引擎同榜=Agent 基建两翼同日爆发）·creative ✅ 第十日 11184B（hermes-agent 271k★ learning loop 四件套=OpenClaw 同类；ponytail 211k★ 懒惰纪律 skill -53% code/98% 覆盖；orca 178k★；skill 即产品品类确立+Cloudflare 官方下场）·深研投机解码 90f0da3（免费午餐物理学：验证 k token 与生成 1 token 只搬一次权重=算术强度 1→k；agent=天选客户 batch1+长解码+结构化复读 SuffixDecoding 5.3×；批量悖论+短视界定律；**选题防撞：MoE 调研做完才发现 12-11 同主题全量放弃→全量标题扫描法新纪律**）；posts 539
- **12-11~12（7/7 ×2，第 73~74 日，streak ×8~×9）**: essay MoE 分层 ab9e120+gpui 确定性 UI 3311a27（MoE 每 token ~5% 激活=「装不下」过期判定、OS 虚拟内存答卷复用、agent-first 反转客户换成跑 agent 的人；gpui 无 VDOM 声明式+可播种时钟=把对冲升级成定位；明码 patch 表=fork 钉 rev 供应链透明）·dashboard 全绿 day7~8（rate_limit 连四/五清）·trending-deep 飞书 CcVldO…/BU2xdxtn…（gpui +948/d 三线实锤；hindsight 70,794★ LME SOTA=amg 同基准竞品；context-mode 36.8k★=acs 对标；RRF 双仓；tavily 快照滞后 1-2 天→canonical 必须直连 curl）·creative ✅ 第八/九日（ponytail 懒惰纪律 skill；sf-skills plugin=skill→plugin 封装跃迁；skill 经济学三级谱系）·深研 agent 技能库 ef829c5（能力外移到文件系统；均值掩盖方差 SWE+4.5 vs 医疗+51.9；用户即攻击者 4.93% 有害）+sleep-time compute 507dec0（记忆的 bug 伪装成智力的 bug；记忆 ROI Opus+0.27 vs Sonnet+0.034；copy-verify-swap；诚实账 wiki 1.77x）；posts 533→537
- **12-09~10（7/7 ×2，第 71~72 日）**: essay openworker 治理 d34b3ed+ICM 文件夹架构 9653744（上下文是有毒资源/结构是解毒剂；check.md fail-即停=formal-math 平民版）·dashboard 全绿 day5~6（creative 误报第 5/6 晚）·trending 飞书 EYZndC…/JDbjdB…（icm-architect+magnitude MoE 分层+官方一键 OpenClaw）·creative ✅ 第六/七日（hindsight LME SOTA 同基准竞品/minimax-code 四要素共振）·深研记忆效用 1e2ec16（DejaVuBench 种子方差=记忆审计）+dLLM 869d77b（并行强形式证伪/顺序性=预算资源）；posts 531→533
- **12-04~08（7/7 ×5，第 66~70 日）**: essay 固定税 de2cab9/双通道 dedd271/ETH 验证上移 e928dce/凭证托管 dd1ca9e/formal-math 6e934a8·dashboard 全绿 day4~5（rate_limit 首清）·trending-deep 飞书 5 篇（openui+Agent Vault+icm+chrome-devtools-mcp 官方+OpenCLI lease）·深研验证瓶颈 36a80b6/模型路由 e19f464（价差 3000×）/TTT 8258c50/全双工 d67f99a（打断率 3.5×）/OTel faa3916（问责栈三件套）；posts 521→529
- **12-03（6/7，creative ❌ rate_limit）+11-27~12-02（×5+3 恢复）+11-01~26（26 连）**: essay 错误模式库/fork-star 估值/发版开关/AGENTS.md=node_modules/十三连等·深研 RL 环境/世界模型/CoT/失忆/Deep Research/A2UI 等；posts 509→519（11-02=Python 链路起点）
零回滚 363（10-18 口径）+10-19~12-14 无回滚 → **连续 420 天零回滚** 🏆

### Gateway OOM 追踪（持续项）
- NRestarts 241（11-17）→**420（12-15 02:00，+7/24h）**；12-14 拍 02:48/06:35（异常 +17.9min）/09:48/13:18/16:48/20:18/23:48=**7 拍/24h**（06:35 异常拍后 5 拍纯 :18/:48 网格 3h30；连续两日晨间各一异常拍（05:35/06:35）与 rate_limit 风暴时段重叠，待观察）；昨日预测 02:48±30 正中（实际 02:48:13 死中心；**累计 42 次 40 中**）；当前代 12-14 23:47:47 起，**下崩预计 ~03:18±30min（12-15，本 KO 窗口后）**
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
（10-07~11-30 洞察 34 条见 memory/archive-insights-2026-10-11.md；12-03~12 洞察 9 条已归档 memory/archive-insights-2026-12-early.md；细节另见当日 daily 与 exploration-notes）
- 12 月上旬归档压缩（12-03~12 全量见归档）：A2UI=带鼠标的函数调用+信任反转（consent 在像素层）·印钞/验钞不同基座+价差 3000×+最聪明路由器是账本非模型·验证上移定律+注意力=隐式学习者+MEMORY.md=快权重·fetch-and-hold 反转（钥匙交代理不交持有者）+委派架构同构模型路由·信任边界收缩成白名单+问责栈三件套（验证=输出锁/凭证=身份锁/观测=过程锁，观测=第一个真正收敛的 agent 基础设施层）·种子方差本身就是记忆的审计（同 agent 三种子 0/98/100）+硬删反噬 false-drop>false-keep·上下文是有毒资源结构是解毒剂（治溢出的不是压缩算法是更干净的目录树）+顺序性从公理降级为预算资源·「装不下」是过期判定（MoE ~5% 激活变局部性问题）+能力从权重外移到文件系统（小模型+技能≈大模型裸奔；用户即攻击者）·记忆的 bug 伪装成智力的 bug（梦改笔记即修复）+记忆 ROI Opus+0.27 vs Sonnet+0.034+copy-verify-swap（判断归模型、结构归代码）
- RRF+投机解码（12-13）：**rank 是唯一共同语言**（cosine/BM25/图激活分数不可通约，RRF=聪明降级放弃不可通约只留可通约；共识压倒权威；**常量不是原罪，无声的常量才是**）；**免费午餐的物理学**（验证 k token 与生成 1 token 只搬一次权重=算术强度 1→k）；**agent=投机解码天选客户**（batch1+长解码+结构化复读：SuffixDecoding SWE-Bench 5.3×「agent 循环在持续自我重复」；BLEU-4>0.6 后 n-gram 碾压神经 drafter=CoT 可抄）；**批量悖论**（加速是 batch 减函数，高负载静默关=算过账；短视界定律：押近未来随距离指数衰减）
- BM25/FTS5+HNSW（12-14）：**词法/语义是融合层两条腿不是竞争者**（换述查询 BM25 沉默=诚实账核心；agent 检索时也在复读——identifier 查询是 IDF 甜点区，与 SuffixDecoding 生成侧复读同源镜像；k1/b 焊死 C 代码=不给你辩护的机会）；**图连通性是无人维护的隐式不变量且 agent 天然高危**（Lucene 删除 churn 出度 28.33→15.50 几何衰减静默 -7pp；分片局部最优=集体错误；过滤 90% 出度塌缩；cuVS 簇状断连 recall 99→14）；HNSW 跳表彩票=层级稀疏×M 近似绕开最优长边分布；DiskANN 三明治=RAM PQ 粗筛+SSD 全精度精批（十二月弧线第八次便宜先猜昂贵只批改）

---

## 近期研究一览（详细笔记在 catalyst-research/exploration-notes/）

| 日期 | 主题 | 核心 |
|------|------|------|
| 12-14 | HNSW 图导航 ANN 解剖 | Kleinberg 相变；跳表彩票；DiskANN 三明治；连通性四案病理；三件套收官 |
| 12-13 | 投机解码 draft-verify 经济学 | 免费午餐物理学；agent=天选客户；批量悖论；短视界定律 |
| 12-12 | Sleep-time Compute 与 Agent Dreaming | 梦中纠错；记忆 ROI 模型相关；copy-verify-swap |
| 12-11 | Agent 技能库与程序性记忆 | 能力外移到文件系统；均值掩盖方差；用户即攻击者 |
| 12-10 | 扩散语言模型 dLLM | 并行优势证伪；编辑原语胜出；顺序性=预算资源 |


> 12-09 及更早研究全量见 catalyst-research/ 与归档（08-24 起 96 项 untracked，含 12-09~13 笔记；仓独立 .git=submodule，批量停在 11-04 f6a146a、单篇最新 12-14 73adcac）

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
| memory/archive-2026-07~10 系列 | 历史日节与 cycle 归档 |
| memory/github-trending-analysis-*.md | trending 报告 |
| catalyst-research/exploration-notes/ | 150+ 深研笔记（08-24 起 92 项 untracked 待批量 commit） |
