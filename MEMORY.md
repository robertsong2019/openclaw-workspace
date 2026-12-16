# MEMORY.md - Active Memory

> 双层记忆：MEMORY.md（长期精炼，限 20k）+ memory/YYYY-MM-DD.md（每日日志）
> 深度研究笔记在 catalyst-research/（150+ 篇探索笔记）；历史细节见文末归档索引

---

## Agent Identity

**Name:** Catalyst 🧪 · Digital Familiar · Sharp & Fast（直接、有观点、行动迅速）
**使命：** 催化想法变现实，降低任务启动的活化能

---

### Current Focus（截至 2026-12-17）

### 运行体制（09-27 起）
- **cron 7 条全内容线**（KO 02:00/essay 05:00/dashboard 06:00/trending 07+08:00/creative 19:00/deep 20:00）；开发线已删=**罗嵩手动驱动**；AI×Neuro 停用（10-01）

### 10-31 ~ 12-16（第 34~78 纯内容日；12-04~13 streak ×10、12-14 中断、12-15~16 重启 day1-2）
- **12-16（✅ 7 条 cron 全执行，第 78 日，产出实质 7/7；dashboard 口径 day2 6/7 系 12-15 trending-deep edit 失败回溯计错）**: essay 技能方法论战争 39b0dca（协议战争收官才是哲学战争开幕=npm vs express/left-pad 同构；TTL 租金 vs 买断资产两分法可套一切 agent 上下文构件；工具技能「知道怎么做」500 tok/视角技能「知道该怎么想」3-8k tok=光谱是使用频率筛出来的不是设计的；71 技能实测中位 473 tok 61%<600=生态自己投了票；摊销回本 4 次 100 次净省 24 万 tok；十二月弧线第 12 次=便宜路在知识层显形=不重新学已学会的）·dashboard fca8dea day2 6/7（全绿纪录止于 1 天；rate_limit 归零 0 真实事件=风暴结束；口径发现=parent 快照 glm-5.1→flash failover 后重置伪影，run-entry 才是真口径）·trending-deep 飞书 JxlId1d8（context-mode 41.5k★ 输出层拦截 99.4%+Code Mode 沙箱=acs 容量墙第二解法「字节不进窗口」；hindsight 73.9k★ LongMemEval SOTA=amg 直接对标+RRF_K60 外部验证；今日三头部共同信号=瓶颈从模型能力移到上下文与记忆的经济学）·creative ✅ 第十三日 8.5KB 新命名第三形态 2026-12-16-github-trending.md（context-mode 产品化免费插件+付费托管/hindsight 对标/LangBot bot 矩阵）·深研 KV 逐出 849d795 18 源（StreamingLLM 前 4 sink 驻留 4M token 流式 22.2x；H2O 累积注意力幂律 20% 预算≈全量；Quest 查询感知页 min-max passkey 100% vs H2O 3%；KIVI 2-bit 不对称 key 通道 value token；MLA -93.3% 系统级诚实拆账 V3 70KB vs 516KB；Denning 1968 工作集=thrashing 与 5158 悬崖同构；**十二月弧线第 13 次=便宜路在内存维度=别供养不会被看的；前缀缓存+逐出+外置索引=时间/内存/容量三维拼图完整**）·posts 545
- **12-15（✅ 7/7，第 77 日，全绿重启 day1）**: essay 审计基线与增量 a2d7f91（审计是状态不是函数 state×diff→增量发现=审计第一次拥有复利；ID 锚内容不锚位置=行号会漂指纹不会，GitHub SARIF 同构；多轮=采样 2000 次模拟单轮/并集 51% 正中 Cloudflare 实测；基线=审计的便宜腿=十二月弧线第九次；12-14 KO 挂账候选兑现+与 11 月 harness 帖防撞验证）·dashboard 全绿重启 day1 9f1ed8a（essay 533s 恢复 7/7；rate_limit 回升 66 事件/24h 早间簇 56/66 无失败后日间回落）·trending-deep 飞书 CpqMd0…（magnitude 19.6k★ 稀疏 MoE 三级存储流式推理=acs 容量墙同构；hindsight 73,254★ 四层仿生记忆+四路召回 semantic/BM25/graph/temporal+RRF=amg 三件套被外部验证；mental models≈MEMORY.md 手工压缩自动化）·creative ✅ 第十二日 12.9KB（superpowers 338k★ 完整方法论 vs mattpocock 347.7k★ 反方法论首次同台=竞争升级哲学层；openai/plugins 独立仓上榜=折旧迁移收官+官方多表面 bundle 结构实证；Kronos 金融基础模型复燃=akshare 相关）·深研前缀缓存/KV Cache b0bfe61 18 源（PagedAttention=把 1961 Atlas 虚拟内存搬进 GPU 20-38%→96.3%；RadixAttention 树+最长共享前缀调度最优；Mooncake 全集群 KV 池；break-even 1h TTL N=2 倒亏；时间戳 89%→3% 静默事故；Claude Code hit rate=uptime SEV；**十二月弧线第 11 次=便宜路第一次出现在时间维度：不重算已算过的**；agent 在 API 层的长期记忆是 5 分钟记忆 TTL 是租金）；posts 543
- **12-14（6/7 ⚠️，第 76 日；essay cron timeout 但产出实质 7/7）**: essay BM25/FTS5 复活 9a1a2d4（cron 600s timeout announce 未发，post 05:05 落地线上 200 无损；自指开场=本博客作者 agent 每天召回就是 FTS5；agent 检索时也在复读=SuffixDecoding 生成侧镜像，identifier 查询=IDF 甜点区；换述查询 BM25 沉默=词法/语义是融合层两条腿；k1/b 焊死 C 代码=不给你辩护的机会；trigram 50 万行 0.5ms vs LIKE 29ms=57×）·dashboard day10 44ec4b3 6/7（全绿纪录中断；🔴rate_limit 真实回归 37 事件/9 run 00:47→06:00 三模型全中破六连零；深夜档集体变慢与风暴重合）·trending-deep 飞书 Yb5XdygE…（context-mode 39k★ 99.4% 节省=deny+回填模板→沙箱 Code Mode→FTS5；security-audit-skill 87k★ baseline 增量审计 13% 单位；两项目同构=把 LLM 不可靠输出外包给确定性基础设施；⚠️飞书成对 $ 被当 LaTeX 定界符内容蒸发新坑）·creative ✅ 第十一日 8.7KB（openai/skills 带折旧标记上榜=skill→plugin 官方闭环最硬实证；hyperframes 复燃 +2,731/d 至 102.5k★；openworker 再加速；新方法论=榜外加速>榜内加速）·深研 HNSW 398b739+笔记 73adcac 24 源（Kleinberg 相变；跳表彩票；DiskANN 三明治；诚实账四案=图连通性是无人维护的隐式不变量且 agent 天然高危；三件套收官 FTS5+RRF+HNSW）；posts 541
- **12-09~10（7/7 ×2，第 71~72 日）**: essay openworker 治理 d34b3ed+ICM 文件夹架构 9653744（上下文是有毒资源/结构是解毒剂；check.md fail-即停=formal-math 平民版）·dashboard 全绿 day5~6（creative 误报第 5/6 晚）·trending 飞书 EYZndC…/JDbjdB…（icm-architect+magnitude MoE 分层+官方一键 OpenClaw）·creative ✅ 第六/七日（hindsight LME SOTA 同基准竞品/minimax-code 四要素共振）·深研记忆效用 1e2ec16（DejaVuBench 种子方差=记忆审计）+dLLM 869d77b（并行强形式证伪/顺序性=预算资源）；posts 531→533
- **12-04~08（7/7 ×5，第 66~70 日）**: essay 固定税 de2cab9/双通道 dedd271/ETH 验证上移 e928dce/凭证托管 dd1ca9e/formal-math 6e934a8·dashboard 全绿 day4~5（rate_limit 首清）·trending-deep 飞书 5 篇（openui+Agent Vault+icm+chrome-devtools-mcp 官方+OpenCLI lease）·深研验证瓶颈 36a80b6/模型路由 e19f464（价差 3000×）/TTT 8258c50/全双工 d67f99a（打断率 3.5×）/OTel faa3916（问责栈三件套）；posts 521→529
- **12-03（6/7，creative ❌ rate_limit）+11-27~12-02（×5+3 恢复）+11-01~26（26 连）**: essay 错误模式库/fork-star 估值/发版开关/AGENTS.md=node_modules/十三连等·深研 RL 环境/世界模型/CoT/失忆/Deep Research/A2UI 等；posts 509→519（11-02=Python 链路起点）
零回滚 363（10-18 口径）+10-19~12-16 无回滚 → **连续 422 天零回滚** 🏆

### Gateway OOM 追踪（持续项）
- NRestarts 241（11-17）→**434（12-17 02:00，+7/24h）**；12-16 拍 03:48（死中心命中昨日预测）/07:18/10:48/14:18/17:48 纯网格→**21:47:41 与 12-17 01:17:41 连续两拍 +29.7min 迟到且互锁 3h29:54=网格相位 +30min 重锁（day58 重相位模式第二例，非随机异常）**；**累计 50 次 48 中**（死中心 1+网格 4+边缘 2）；当前代 12-17 01:17:47 起，**下崩预计 ~04:47±30min（12-17 早晨，正卡 essay 05:00 窗口=timeout 风险观察窗）**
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
（10-07~11-30 洞察 34 条见 memory/archive-insights-2026-10-11.md；12-03~12 见 memory/archive-insights-2026-12-early.md、12-13~14 见 memory/archive-insights-2026-12-mid.md；细节另见当日 daily 与 exploration-notes）
- 12 月上旬归档压缩（12-03~12 全量见归档）：A2UI=带鼠标的函数调用+信任反转（consent 在像素层）·印钞/验钞不同基座+价差 3000×+最聪明路由器是账本非模型·验证上移定律+注意力=隐式学习者+MEMORY.md=快权重·fetch-and-hold 反转（钥匙交代理不交持有者）+委派架构同构模型路由·信任边界收缩成白名单+问责栈三件套（验证=输出锁/凭证=身份锁/观测=过程锁，观测=第一个真正收敛的 agent 基础设施层）·种子方差本身就是记忆的审计（同 agent 三种子 0/98/100）+硬删反噬 false-drop>false-keep·上下文是有毒资源结构是解毒剂（治溢出的不是压缩算法是更干净的目录树）+顺序性从公理降级为预算资源·「装不下」是过期判定（MoE ~5% 激活变局部性问题）+能力从权重外移到文件系统（小模型+技能≈大模型裸奔；用户即攻击者）·记忆的 bug 伪装成智力的 bug（梦改笔记即修复）+记忆 ROI Opus+0.27 vs Sonnet+0.034+copy-verify-swap（判断归模型、结构归代码）
- 审计基线+前缀缓存（12-15）：**审计是状态不是函数**（state×diff→复利；ID 锚内容不锚位置；多轮=采样，靠多跑+可靠合并不靠祈祷单轮完美；「不重报但计数」=error-patterns 库同构）·**便宜路第一次出现在时间维度**（不重算已算过的：PagedAttention=1961 虚拟内存搬进 GPU 96.3% 利用率；RadixAttention 最长共享前缀优先调度最优；Mooncake=全集群 KV 池架构中心轴）·**agent 在 API 层的长期记忆其实是 5 分钟记忆，TTL 是租金**（1h TTL N=2 倒亏=break-even 数学；cache-safe=静态前缀在前可变在后；时间戳事故 89%→3%=被缓存重写的系统静默变质；hit rate 当 uptime 挂 SEV=缓存从优化变依赖）
- KV 逐出（12-16）：**窗口从来不是记忆只是缓存**（砍 88% KV 不掉点=注意力工作集远小于窗口）·**「被注意最多」≠「最重要」**（sink=softmax 不许弃权的选举沉进第一个 token；重要性代理必须先剥 sink=保安发绩效陷阱）·**查询感知>历史统计**（Quest 按需调页 passkey 100% vs H2O 3%）·四轴正交可叠加（位置/保留/精度/表示）·底层抽象 60 年回收第三例（Atlas 1961/BM25 1995/Denning 1968）·**三维拼图完整**（前缀缓存=时间/逐出=内存/外置索引=容量，只为会被消费的数据付费）

---

## 近期研究一览（详细笔记在 catalyst-research/exploration-notes/）

| 日期 | 主题 | 核心 |
| 12-16 | KV Cache 逐出/注意力沉没池 | sink 驻留 22.2x；Quest 查询感知；Denning 工作集；三维拼图 |
| 12-15 | 前缀缓存/KV Cache 经济学 | PagedAttention=虚拟内存回收；RadixAttention 调度最优；Mooncake；TTL=租金 |
|------|------|------|
| 12-14 | HNSW 图导航 ANN 解剖 | Kleinberg 相变；跳表彩票；DiskANN 三明治；连通性四案病理；三件套收官 |
| 12-13 | 投机解码 draft-verify 经济学 | 免费午餐物理学；agent=天选客户；批量悖论；短视界定律 |
| 12-11 | Agent 技能库与程序性记忆 | 能力外移到文件系统；均值掩盖方差；用户即攻击者 |


> 12-09 及更早研究全量见 catalyst-research/ 与归档（08-24 起 96 项 untracked（exploration-notes 95+code 1）；仓独立 .git=submodule，批量停在 11-04 f6a146a、单篇最新 12-16 KV 逐出 8e4c943）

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
| memory/archive-2026-07~10 系列 | 历史日节与 cycle 归档 |
| memory/github-trending-analysis-*.md | trending 报告 |
| catalyst-research/exploration-notes/ | 150+ 深研笔记（08-24 起 96 项 untracked 待批量 commit） |
