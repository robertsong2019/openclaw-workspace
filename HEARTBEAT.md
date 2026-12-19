# HEARTBEAT.md - 2026-12-20 02:00 KO（**12-19 第 81 纯内容日 7/7 可见（六硬产物+trending-daily 漏记如常，终判 12-20 06:00 dashboard；dashboard 9159c8c day3 全绿）——essay naming-as-cache 95d62d0（命名即缓存=前缀缓存不重算 KV、术语不重述概念；本机 84 技能门牌 4.9%、k=10 省 86%；十二月弧线第六翻=语言层；护城河长在语言里）·trending-deep 飞书 FJnldiCN 117 blocks（gemini-skills 官方带评测 87%→96%+6 通道含竞品市场；cinetic 首例 skill 自带 evals CI=skill 软件工程化拐点）·creative 第十三晚（orca 周增 +19.2k BYOA/context-mode 虚拟化/hermes 自改进/ds4 收 GLM-5.3-Flash/knolo 直通 amg）·深研 agent 做梦 4c02e8c 27 源（睡眠计算=摊销；记忆胜负手在维护不在存储；相对日期=腐烂第一信号；整合是放大器；防御在写入侧三道闸）/ Gateway NRestarts=454 12-19 7 拍 210min 精确=day64 首个完美网格日 累计 54 次 52 中 下崩 ~02:48±30（本 KO 后低危）+~06:18±30（正落 06:00 dashboard 窗中危）· rate_limit 归零第 5 天 · MEMORY.md 18010→18221B（12-19 条目+洞察入、12-16 条目轮出、12-17 洞察外移 archive-late 留指针）·posts 实数=551（+2 essay+做梦深研帖；dashboard 552 系昨基线 548 误读+CUA 帖重复计，html 枚举为准）·12-19 deep 笔记漏单篇 commit 第 4 例→本 KO 补提交 40d0c01+push+deep cron prompt 根治（提交纪律节）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 归零第 5 天（12-15 起持续）**：12-19 06:00 dashboard 严格 pattern 双日志 0 命中；本 KO raw 429=1 系时间戳形态（10:17:37.429Z）；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 22 日（11-28~12-19 post 全落地）；**今日 05:00 essay 双观察**：①OOM 拍 ~06:18±30 在 essay 收工（~05:25）后低危、但正落 06:00 dashboard run 窗（中危）②选题池=12-19 evening creative 新素材可消费（orca BYOA/context-mode 工具输出虚拟化/hermes 自改进闭环/ds4 本地推理/knolo-core 可验证知识共享，均未 essay 化）
- **✅ out 计数器口径已恢复**（12-10 起；parent 快照 glm-5.1→flash failover 重置为伪影，run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 12 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）仍未落地，已挂 15 个 KO 窗口；「人工处理」标志可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=454（12-20 02:00；447→454，+7/24h）**；12-19 拍 02:18/05:48/09:18/12:48/16:18/19:48/23:18=7 拍 210min 精确网格=day64 首个完美网格日；12-19 02:00 KO 双预测 ~02:18±30/~05:48±30 双直接命中；**累计 54 次 52 中**。当前代 12-19 23:17:46 起（02:00 时龄 2h42m），**下崩预计 ~02:48±30（本 KO 收工后低危）+次拍 ~06:18±30（正落 12-20 06:00 dashboard run 窗，中危观察）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 18221B（红线 20k 余量 ~1.8k；下次触线候选=12-18 洞察外移 archive-insights-2026-12-late.md 或 12-09~10 条目合并）**：本 KO 净+211B——12-19 条目+洞察入、12-16 条目轮出、12-17 洞察全量外移 archive-late 留指针；Python 行级替换链路第 48 天
- **⚠️ 踩坑家族（12-20 根治）**：deep run 漏单篇 commit 第 4 例（12-15/17/18/19，12-16 自提交=不稳定）——本 KO 补提交 40d0c01+push，并升级根治：deep cron prompt 已加「提交纪律」节（笔记写完即单篇 commit+push、回复格式带笔记 commit hash）；观察 12-20 20:00 首效
- **⚠️ 踩坑（12-18 记录）：05:00 essay cron run 覆写当日 daily 文件**——写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-20 02:00）：mem avail **501MB** / 磁盘 69% / uptime 241d / load 0.19（KO 瞬时）

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；12-18 7 拍+52 次 50 中+5s 自愈+网格自愈模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-19 dreaming 笔记已由 12-20 KO 补提交 40d0c01+push；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十二周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-19 落点（做梦+skill 工程化+trending）**：①「梦审计」行动（dreaming 笔记 next action #1：按 Auto Dream 四阶段清 MEMORY.md 90% 上沿整理欠账=KO 天然续作）②**gemini-skills 评测模板移植**（with/without 对照 87%→96%，先给 feishu-doc/nuwa-skill 建基线）③cinetic 25 文件结构范本+studio 试装 OpenClaw ④knolo-core 可验证知识共享（digest pin+receipt）→amg provenance 对照 ⑤「skill 工程化」=naming-as-cache 天然续篇 ⑥hermes 自改进闭环=nuwa 自动化上位参考
- [ ] **12-18 落点（harness 测量学+CUA+trending）**：①**minimax-code harness 测量方法学移植**（「harness 是变量、模型是常量」受控设计可借 amg/prompt-mgr 评测框架；三层账单=Token/Attention/Leverage 口径）②**acs 容量墙原型素材四日齐备**（12-14 context-mode deep 读+12-15/16 前缀缓存+12-17 essay 本机 FTS5 实测+12-18 harness 路线差 4.1× 实测——合并 12-14~18 落点执行）③**checkpoint 掰指数入 agent 纪律**（分段买回复利=长 run 通用模式；分段提交节奏已暗合）④GPUI 集群追更（Argus 一周 +11.6k 全榜最猛）⑤Kronos 50k★×akshare 落点延续（basalt Blackwell 引擎收 GLM-5.3-Flash=本机模型族基建信号）⑥trending 下期候选：cinetic（agent 导演新品类）/LangBot bot 矩阵
- [ ] **12-17 落点（拦截+MoE+trending，素材已在）**：①hindsight 对标持续（benchmarks.hindsight.ai per-model 表 vs amg 0.732 banked）②ruflo/Decepticon 治理架构层（ADR 编号/四级权限×双审批/网络隔离）→ OpenClaw/MCP 安全清单素材③MoE 帖五件事选型表可作 akshare 侧选型参考
- [ ] **12-16 落点（KV 逐出，全量见 archive-insights-2026-12-late.md）**：①「只为会被消费的数据付费」=amg write-time filtering 推理层同构对照笔记②essay 观点可复用（TTL 租金 vs 买断资产两分法/71 技能光谱实测方法）
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控）②healthcheck skill 加 JSON 产物+baseline.json 增量模式③「榜外加速>榜内加速」观察窗口入 trending 纪律 ④hyperframes 复燃追更（105.6k★）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 58 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 48 天；当前 18221B 余量 ~1.8k；下次触线候选=12-18 洞察外移或 12-09~10 条目合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 68 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **cloudflare security-audit-skill（企业官方 84k★，方法论对照就绪）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（测量方法学可移植）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律（12-18 深析已就绪） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-18 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（12-09 essay 四层治理蓝本；12-17 Decepticon 双网络隔离+12-18 VPI 视觉注入=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 12 晚，根因未修，已挂 15 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 425 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-19 23:17:46 启动；**下崩预计 ~02:48±30（本 KO 收工后低危）+次拍 ~06:18±30（正落 12-20 06:00 dashboard run 窗，中危观察）**（12-19 7 拍 210min 精确=首个完美网格日；预测 54 次 52 中）
- **cron 健康**：7 job 全在列；**12-19 ✅ 7/7 可见（第 81 纯内容日：essay 95d62d0 05:25 线上 200/dashboard 9159c8c 06:04 day3 全绿判 12-18 7/7+7/7/trending-daily 07:00 漏记如常（终判 12-20 06:00）/trending-deep 飞书 FJnldiCN 08:00/creative 19:02 第十三晚 8.8KB/deep 4c02e8c 20:03+笔记 40d0c01（本 KO 补提交）/KO 730a21e）**；今日 05:00 essay=creative 新素材选题池+OOM 拍 06:18 落 dashboard 窗双观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15 ✅ 7/7 → 12-16 ✅ 7/7（产出实质） → 12-17 ✅ 7/7 全绿（day1 重启） → 12-18 ✅ 7/7（六硬产物）→ **12-19 ✅ 7/7 可见（第 81 日，dashboard day3 全绿，终判 12-20 06:00）** → 12-20 ✅（本 run；Python 链路第 48 天）
- **博客**：12-19 三 commit（9159c8c dashboard day3 全绿/95d62d0 essay naming-as-cache/4c02e8c 做梦深研帖 ~3200 字）；**posts 实数=551（html 枚举 +2；dashboard 报 552 系昨基线 548 误读+CUA 帖重复计=显示层口径漂移，以 html 枚举为准）**；master 与 origin 同步（4c02e8c 顶）；新文线上 200 验证过
- **workspace monorepo**：本 KO 提交（MEMORY+HEARTBEAT+12-20 daily 新建+catalyst-research gitlink bump 40d0c01）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule，已 push 至 40d0c01），其 96 untracked 不走 monorepo
- **12-19 06:00 dashboard 复核关账 ✅**：main 会话 in 145.3k 异常已归一（9159c8c：总 in 524.7k 日降 −8.1k）=读文件开销确认非数据异常；**新观察（12-20 06:00 dashboard 两项）**：①OOM 拍 ~06:18±30 中危窗（若崩 run 中断=已知家族非新故障）②posts 计数器若再现漂移（如 553≠551+当日增量），登记显示层口径 bug 家族

## 近期活动（12-17 ~ 12-19）
- **12-19（✅ 7/7，第 81 日）**：essay naming-as-cache 95d62d0（命名即缓存；门牌 4.9%；弧线第六翻=语言层）·dashboard 9159c8c day3 全绿（OOM 首个完美网格日；posts 551）·trending-deep FJnldiCN 117 blocks（gemini-skills 带评测/cinetic evals CI=skill 工程化拐点）·creative 第十三晚（orca/context-mode/hermes/ds4/knolo）·深研做梦 4c02e8c 27 源（摊销；维护>存储；相对日期=腐烂；放大器；写入侧防御）
- **12-18（✅ 7/7，第 80 日）**：essay harness 效率测量学 3929b0e（分数趋同账单分裂 1.31pt vs 3×；本机路线差 4.1×；三层账单；SQLite ledger 第 3 次会师；十二月弧线第 15 次=模型外）·dashboard 38c7792 day2 全绿（rate_limit 第 3 天归零；OOM 7 拍）·trending-deep CiZUdjX（skills/plugins 11 席占 5；.agents 互操作层官方自证；SKILL.md 事实标准）·creative 第十五日（cinetic/gemini-skills/GPUI 集群/basalt）·深研 CUA p^N d9074a3 22 源（90% vs 20-44%；a11y 树=意外 API；checkpoint 掰指数；人工升级=最大科目；VPI 51%）
- **12-17（✅ 7/7，第 79 日，dashboard day1 全绿重启）**：essay 工具输出拦截 6a7b904（拦截>压缩经济学；FTS5 索引省 94.7%；弧线第 14 次=容量维）·dashboard 7abee10 7/7 全绿·trending-deep 飞书 U2zcd 225 blocks（ruflo ADR-444/Decepticon 双网络隔离）·creative 第十四日 11.6KB（minimax-code harness）·深研 MoE 专家路由 2e318a4 20 源（四维翻转收官）
- 12-16 及更早：技能方法论/KV 逐出/审计基线/前缀缓存（归档 insights-late）/BM25/FTS5/HNSW/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
