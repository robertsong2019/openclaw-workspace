# HEARTBEAT.md - 2026-12-19 02:00 KO（**12-18 第 80 纯内容日 7/7（六硬产物+trending-daily 漏记如常，终判 12-19 06:00 dashboard）——essay harness 效率测量学 3929b0e（同 M4×8 harness×230 任务分数挤 1.31pt、token 差 3×=模型饱和带里 harness 区分度在成本；本机 24 轮实测路线差 4.1×；三层账单 Token/Attention/Leverage；十二月弧线第 15 次=便宜路移到模型外）·dashboard 38c7792 day2 全绿 7/7+7/7（rate_limit 第 3 天归零；OOM 7 拍 435→442）·trending-deep 飞书 CiZUdjX 62 blocks（skills/plugins 11 席占 5：openai/plugins 官方市场 manifest 逐字段对齐 Claude Code=.agents 互操作层自证；mattpocock/skills 344.7k★ 两层调用拓扑+GLOSSARY.md=语言层 attention 税减免；SKILL.md 成事实标准）·creative 第十五日（cinetic agent 导演新品类/gemini-skills 官方引 agentskills.io/GPUI 集群 Argus +11.6k 全榜最猛/basalt 收 GLM-5.3-Flash）·深研 computer-use p^N 可靠性 d9074a3 22 源（OSWorld-Verified 90.19% vs 长程 20-44% 只隔 p^N；a11y 树=GUI 意外 API 7%→20.7%；checkpoint 掰指数 $53.57→$1.62；人工升级 $6=最大科目；VPI 51%）/ Gateway NRestarts=447 12-18 7 拍（05:36 +18min 单拍漂移即自愈）累计 52 次 50 中 下崩 ~02:18±30（本 KO 尾段）+05:48±30（essay 收工后低危）· rate_limit 归零第 4 天 · MEMORY.md 17892→18010B（12-18 条目+洞察入、12-15 条目轮出+12-15/16 洞察外移 archive-insights-2026-12-late.md）·posts 实数=549（+2 harness essay+CUA deep 帖；html 枚举为准）·12-18 deep 笔记漏单篇 commit→本 KO 补提交 65d8c85（间歇复发第 3 例：12-15/17/18）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 归零第 4 天（12-15 起持续）**：12-18 06:00 dashboard 严格 pattern 0 命中（15 raw 全假阳性）；本 KO raw 429=6 均时间戳形态；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 21 日（11-28~12-18 post 全落地）；**今日 05:00 essay 双观察**：①OOM 低危窗（预测拍 ~05:48±30 在 essay 通常收工之后）②**选题池空**——12-15~18 深研笔记均已发帖消费，essay 需新角度（trending 席位复用/旧题复测/方法学复写）
- **✅ out 计数器口径已恢复**（12-10 起；parent 快照 glm-5.1→flash failover 重置为伪影，run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 11 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）仍未落地，已挂 14 个 KO 窗口；「人工处理」标志可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=447（12-19 02:00；441→447，+6/24h）**；12-18 拍 01:48/05:36/08:48/12:18/15:48/19:18/22:48=7 拍（05:36 系 +18min 单拍漂移、08:48 即回锁 x:48/:18 原相位=网格二次自愈，昨日 dashboard 预判的 x:36 重对齐未成立）；~05:17±30 预测命中（实际 05:35，essay 05:04 已完成=带内无损又一案）；**累计 52 次 50 中**。当前代 12-18 22:47:48 起（02:00 时龄 3h13m），**下崩预计 ~02:18±30min（12-19，正落本 KO run 尾段）+次拍 ~05:48±30（essay 通常 05:10 前收工，低危）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 18010B（红线 20k 余量 ~2.0k；下次触线候选=12-17/18 洞察外移 archive-insights-2026-12-late.md 或 12-09~10 条目合并）**：本 KO 净+118B——12-18 条目+洞察入、12-15 条目轮出、12-15/16 洞察全量外移 archive-insights-2026-12-late.md 留指针；Python 行级替换链路第 47 天
- **⚠️ 踩坑家族（12-19 记录）：deep run 漏单篇 commit 间歇复发**——12-15/17/18 三例均 KO 兜底补提交（12-16 系 deep run 自提交=行为不稳定）；deep prompt 候选补「笔记写完即单篇 commit+push」纪律
- **⚠️ 踩坑（12-18 记录）：05:00 essay cron run 覆写当日 daily 文件**——写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-19 02:00）：mem avail **490MB**（当前代 3h13m 龄，V8 堆已涨）/ 磁盘 69% / uptime 240d / load 0.04（KO 瞬时）

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；12-18 7 拍+52 次 50 中+5s 自愈+网格自愈模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-18 computer-use 笔记已由 12-19 KO 补提交 65d8c85+push；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十二周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-18 落点（harness 测量学+CUA+trending）**：①**minimax-code harness 测量方法学移植**（「harness 是变量、模型是常量」受控设计可借 amg/prompt-mgr 评测框架；三层账单=Token/Attention/Leverage 口径）②**acs 容量墙原型素材四日齐备**（12-14 context-mode deep 读+12-15/16 前缀缓存+12-17 essay 本机 FTS5 实测+12-18 harness 路线差 4.1× 实测——合并 12-14~18 落点执行）③**checkpoint 掰指数入 agent 纪律**（分段买回复利=长 run 通用模式；分段提交节奏已暗合）④GPUI 集群追更（Argus 一周 +11.6k 全榜最猛）⑤Kronos 50k★×akshare 落点延续（basalt Blackwell 引擎收 GLM-5.3-Flash=本机模型族基建信号）⑥trending 下期候选：cinetic（agent 导演新品类）/LangBot bot 矩阵
- [ ] **12-17 落点（拦截+MoE+trending，素材已在）**：①hindsight 对标持续（benchmarks.hindsight.ai per-model 表 vs amg 0.732 banked）②ruflo/Decepticon 治理架构层（ADR 编号/四级权限×双审批/网络隔离）→ OpenClaw/MCP 安全清单素材③MoE 帖五件事选型表可作 akshare 侧选型参考
- [ ] **12-16 落点（KV 逐出，全量见 archive-insights-2026-12-late.md）**：①「只为会被消费的数据付费」=amg write-time filtering 推理层同构对照笔记②essay 观点可复用（TTL 租金 vs 买断资产两分法/71 技能光谱实测方法）
- [ ] **12-15 落点（全量见 archive-insights-2026-12-late.md）**：①Kronos-mini×akshare 原型待办激活②superpowers vs mattpocock=skill 哲学层素材③openai/plugins 官方多表面结构→plugin 格式跟进
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控）②healthcheck skill 加 JSON 产物+baseline.json 增量模式③「榜外加速>榜内加速」观察窗口入 trending 纪律 ④hyperframes 复燃追更（105.6k★）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 57 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 47 天；当前 18010B 余量 ~2.0k；下次触线候选=12-17/18 洞察外移或 12-09~10 条目合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 68 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **cloudflare security-audit-skill（企业官方 84k★，方法论对照就绪）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（测量方法学可移植）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律（12-18 深析已就绪） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-18 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（12-09 essay 四层治理蓝本；12-17 Decepticon 双网络隔离+12-18 VPI 视觉注入=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 11 晚，根因未修，已挂 14 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 424 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-18 22:47:48 启动；**下崩预计 ~02:18±30min（12-19，正落本 KO run 尾段）+次拍 ~05:48±30（essay 收工后低危）**（12-18 7 拍 05:36 单拍漂移自愈；预测 52 次 50 中）
- **cron 健康**：7 job 全在列；**12-18 ✅ 7/7（第 80 纯内容日：essay 3929b0e 05:04 线上 200/dashboard 38c7792 06:04 day2 全绿/trending-daily 07:00 漏记如常（终判 12-19 06:00）/trending-deep 飞书 CiZUdjX 08:00/creative 19:02/deep d9074a3 20:03+笔记 65d8c85（本 KO 补提交）/KO bc3bbf9）**；今日 05:00 essay=选题池空窗+OOM 低危窗双观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15 ✅ 7/7 → 12-16 ✅ 7/7（产出实质） → 12-17 ✅ 7/7 全绿（day1 重启） → **12-18 ✅ 7/7（六硬产物，终判 12-19 06:00）** → 12-19 ✅（本 run；Python 链路第 47 天）
- **博客**：12-18 三 commit（3929b0e essay harness 效率/38c7792 dashboard/d9074a3 CUA p^N 帖）；**posts 实数=549（html 枚举 +2）**；master 与 origin 同步（d9074a3 顶）；新文线上 200 验证过
- **workspace monorepo**：本 KO 提交（MEMORY+HEARTBEAT+12-19 daily 新建+archive-insights-2026-12-late.md 新建+catalyst-research gitlink bump 65d8c85）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule，已 push 至 65d8c85），其 96 untracked 不走 monorepo
- **12-18 06:00 dashboard 观察项**：main 会话 in 0.8k→145.3k 异常增量——初判=KO/essay 读大文件注入开销非数据异常，12-19 06:00 复核归一即关

## 近期活动（12-16 ~ 12-18）
- **12-18（✅ 7/7，第 80 日）**：essay harness 效率测量学 3929b0e（分数趋同账单分裂 1.31pt vs 3×；本机路线差 4.1×；三层账单；SQLite ledger 第 3 次会师；十二月弧线第 15 次=模型外）·dashboard 38c7792 day2 全绿（rate_limit 第 3 天归零；OOM 7 拍）·trending-deep CiZUdjX（skills/plugins 11 席占 5；.agents 互操作层官方自证；SKILL.md 事实标准）·creative 第十五日（cinetic/gemini-skills/GPUI 集群/basalt）·深研 CUA p^N d9074a3 22 源（90% vs 20-44%；a11y 树=意外 API；checkpoint 掰指数；人工升级=最大科目；VPI 51%）
- **12-17（✅ 7/7，第 79 日，dashboard day1 全绿重启）**：essay 工具输出拦截 6a7b904（拦截>压缩经济学；FTS5 索引省 94.7%；弧线第 14 次=容量维）·dashboard 7abee10 7/7 全绿·trending-deep 飞书 U2zcd 225 blocks（ruflo ADR-444/Decepticon 双网络隔离）·creative 第十四日 11.6KB（minimax-code harness）·深研 MoE 专家路由 2e318a4 20 源（四维翻转收官）
- **12-16（✅ 7 条全执行，第 78 日；产出实质 7/7，dashboard 口径 day2 6/7）**：essay 技能方法论战争 39b0dca（71 技能光谱实测；TTL 租金 vs 买断）·dashboard fca8dea day2 6/7（parent 快照 failover 伪影发现）·trending-deep 飞书 JxlId1d8（context-mode 输出层拦截/hindsight LME SOTA）·creative 第十三日 8.5KB 新命名第三形态·深研 KV 逐出 849d795（sink 驻留 22.2x/Quest/Denning；三维拼图完整）
- 12-15 及更早：审计基线/前缀缓存（归档 insights-late）/BM25/FTS5/HNSW/投机解码/RRF/sleep-time/MoE/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
