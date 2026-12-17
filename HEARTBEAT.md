# HEARTBEAT.md - 2026-12-18 02:00 KO（**12-17 第 79 纯内容日，7 条 cron 全执行 7/7 全绿（dashboard day1 全绿重启）——essay 工具输出拦截 6a7b904（拦截>压缩经济学：没看过的根本不算看过，一次索引零边际；本机实测 MEMORY.md 16.7KB→FTS5 索引检索省 94.7%；FTS5 隐式 AND 跨块空手=多词拆 OR；十二月弧线第 14 次=容量维）·dashboard 7abee10 7/7 全绿（rate_limit 连续 2 天归零；OOM 04:47 死中心命中预测）·trending-deep 飞书 U2zcd 225 blocks（ruflo 84.5k★ ADR-444 四级权限×双审批+Decepticon 17.9k★ 双网络隔离=安全边界是网络不是提示词；治理进入架构层）·creative ✅ 第十四日 11.6KB（minimax-code 模型厂商开源 harness：同 M4×8 harness 分数趋同 token 成本差 3 倍=attention tax）·深研 MoE 专家路由 2e318a4 20 源（省 FLOPs 不省带宽 batch=1 带宽墙；专家=参数按需调页 60 年抽象第 4 次返场；Fiddler 搬激活不搬权重；便宜路四维翻转收官：时间/内存/容量/参数）/ Gateway NRestarts=441 12-17 纯网格 7 拍 04:47 死中心命中（累计 51 次 49 中）·下崩 ~05:17±30min（12-18 又正卡 essay 05:00 窗=崩在 run 中段风险）· rate_limit 归零第 3 天 · MEMORY.md 16705→17892B（12-17 条目+洞察入、12-14 条目轮出）·posts 实数=547（+2 essay+MoE；html 枚举为准）·12-17 daily 02:00 KO 条目被 05:00 essay run 覆写丢失→本 KO 从 b0fa8b3 字节级恢复+error-patterns 记录**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 归零第 3 天（12-15 起持续）**：12-16 全日 0 真实事件+12-17 dashboard 连续第 2 天归零（4+2 命中均系 .429Z 时间戳假阳性）=风暴结束确认；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 20 日（11-28~12-17 post 全落地）；**⚠️ 今日 05:00 essay 风险窗：下崩预计 ~05:17±30min 崩点落在 essay run 中段（昨日 04:47 崩在 essay 启动前 12min 反而无损；如 timeout 先查 Gateway 代龄再归因 rate_limit，参照 11-27/12-14 案例=产出大概率无损）**
- **✅ out 计数器口径已恢复**（12-10 起；parent 快照 glm-5.1→flash failover 后重置为伪影，run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 10 晚）**：12-11 起连续判对 creative；12-16 起第三种命名（2026-12-1N-github-trending.md，此前 github-creative-*.md / github-trending-analysis-*-evening.md 两种）；提示词修复（「查三种命名的落盘文件再判」）仍未落地，已挂 13 个 KO 窗口；「人工处理」标志可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=441（12-18 02:00；434→441，+7/24h）**；12-17 拍 04:48/08:18/11:48/15:18/18:48/22:18/12-18 01:48=**纯 :48/:18 网格 7 拍零异常（昨日 +30min 重锁相位仅存一日即回锁原相位）**；04:47:43 崩溃死中心命中 12-17 预测（essay 05:00 无损：重启 12min 后进 essay 窗）；**累计 51 次 49 中**。当前代 12-18 01:47:47 起（02:00 时龄 ~13min），**下崩预计 ~05:17±30min（12-18 早晨，崩点落在 essay run 中段）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 17892B（红线 20k 余量 ~2.1k ⚠️ 下次触线候选=12-15/16 洞察外移 archive-insights-2026-12-late.md 或 12-09~10 条目合并）**：本 KO 净+1187B——12-17 条目+洞察入、12-14 条目轮出（其洞察已在 12-17 迁 archive-insights-2026-12-mid.md）；Python 行级替换链路第 46 天
- **⚠️ 新增踩坑（12-18 记录）：05:00 essay cron run 覆写当日 daily 文件**——12-17 05:00 run 用 write 重建 2026-12-17.md，把 02:00 KO 已提交条目（b0fa8b3）整段抹掉（12-16 同 run 是追加/含旧内容，12-17 变覆写）；本 KO 已从 git 字节级恢复。教训=写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录（首次出现）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-18 02:00）：mem avail **920MB**（当前代 13m 龄）/ 磁盘 69% / uptime 239d / load 0.04（KO 瞬时）

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；12-17 纯网格 7 拍+预测 51 次 49 中+5s 自愈+相位重锁模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-17 MoE 笔记 c26bba6 已由 12-18 KO 补提交+push；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十一周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-17 落点（拦截+MoE+trending）**：①**minimax-code harness 测量方法学移植**（arXiv 2612.13801：同 M4×8 harness×230 任务分数趋同成本差近 3 倍——「harness 是变量、模型是常量」设计直接可借 amg/prompt-mgr 评测框架）②**acs 容量墙原型素材三日齐备**（12-14 context-mode deep 读+12-15/16 前缀缓存+12-17 essay 本机实测：FTS5 双表+2048B 状态块+RRF——合并 12-14~16 落点执行）③hindsight 对标持续（12-15/16 落点延续）④ruflo/Decepticon 治理架构层（ADR 编号/四级权限×双审批/RoE/网络隔离）→ OpenClaw/MCP 安全清单素材⑤MoE 帖五件事选型表（删激活参数换 tokens/s+总参显存账本）可作 akshare 侧选型参考⑥trending 下期候选：openui（24.2k★ +1,187/日）/passenger/production-agentic-rag-course
- [ ] **12-16 落点（KV 逐出+trending-deep+creative）**：①hindsight 对标排期再强化（benchmarks.hindsight.ai per-model 表 vs amg 0.732 banked；trigram 双表分工+reflect/mental-models 概念入 amg roadmap）②KV 三维拼图对照笔记（「只为会被消费的数据付费」=amg write-time filtering 推理层同构）③creative 命名第三形态入 dashboard 误报修复（升级为查三种命名）④essay 观点可复用（TTL 租金 vs 买断资产两分法/71 技能光谱实测方法）
- [ ] **12-15 落点（审计基线+前缀缓存+trending）**：①Kronos 金融 K 线基础模型×akshare 评估=Kronos-mini 原型待办激活②superpowers vs mattpocock=skill 哲学层素材，karpathy-guidelines 升级参考③openai/plugins 官方多表面结构→plugin 格式跟进④「API 层记忆=TTL 租金」对照 OpenClaw/amg：cache-safe prompt 设计（静态前缀在前可变在后）可作 essay 候选
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控）②healthcheck skill 加 JSON 产物+baseline.json 增量模式（12-15 审计基线帖方法论已就绪）③「榜外加速>榜内加速」观察窗口入 trending 纪律 ④hyperframes 复燃追更（105.6k★）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 56 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 46 天；当前 17892B 余量 ~2.1k；下次触线候选=12-15/16 洞察外移或 12-09~10 条目合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 67 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **cloudflare security-audit-skill（企业官方 84k★，12-15 帖方法论对照就绪）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（12-17 升格：模型厂商开源 harness，测量方法学可移植）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律（12-15 升格=反方法论代表） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-17 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（openworker 同款；12-09 essay 四层治理可作蓝本；12-17 Decepticon 双网络隔离=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 10 晚，根因未修，已挂 13 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 423 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-18 01:47:47 启动；**下崩预计 ~05:17±30min（12-18，崩点落在 essay run 中段）**（12-17 纯网格 7 拍零异常；预测 51 次 49 中）
- **cron 健康**：7 job 全在列；**12-17 ✅ 7 条全执行 7/7（第 79 纯内容日：essay 6a7b904 05:05 线上 200/dashboard 7abee10 06:03 day1 全绿 7/7+7/7 delivered/trending-daily 07:00 漏记如常（判读留给 12-18 06:00 dashboard）/trending-deep 飞书 U2zcd 225 blocks 08:00/creative 第十四日 11.6KB 19:02/deep 2e318a4+笔记 c26bba6（本 KO 补提交）20:06/KO 本 run）**；今日 05:00 essay=归零后第三晨+OOM 风险窗（崩点在 run 中段）双观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15 ✅ 7/7 → 12-16 ✅ 7/7（产出实质） → **12-17 ✅ 7/7 全绿（dashboard day1 重启）** → 12-18 ✅（本 run；Python 链路第 46 天）
- **博客**：12-17 三 commit（6a7b904 essay 拦截/7abee10 dashboard day1 全绿/2e318a4 MoE 专家路由）；**posts 实数=547（html 枚举 +2）**；master 与 origin 同步（2e318a4 顶）；新文线上 200 验证过
- **workspace monorepo**：本 KO 提交（MEMORY+HEARTBEAT+12-18 daily 新建+12-17 daily KO 条目恢复+catalyst-research gitlink bump c26bba6+error-patterns 追记）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule，已 push 至 c26bba6），其 96 untracked 不走 monorepo

## 近期活动（12-15 ~ 12-17）
- **12-17（✅ 7/7，第 79 日，dashboard day1 全绿重启）**：essay 工具输出拦截 6a7b904（拦截>压缩经济学；字节成本=自身×剩余轮数；本机实测 FTS5 索引省 94.7%；FTS5 隐式 AND 跨块空手=检索器有自己的语言；十二月弧线第 14 次=容量维）·dashboard 7abee10 7/7 全绿（trending-deep recovery；rate_limit 连续 2 天归零；OOM 04:47 死中心命中）·trending-deep 飞书 U2zcd 225 blocks（ruflo 84.5k★ meta-harness ADR-444 四级权限×双审批/Decepticon 17.9k★ 红队双网络隔离；治理进入架构层；fresh context 三源同周收敛）·creative 第十四日 11.6KB（minimax-code harness：同 M4×8 harness 分数趋同 token 成本差 3 倍=attention tax；SQLite working-state ledger 第 3 次独立发明）·深研 MoE 专家路由 2e318a4 20 源（省 FLOPs 不省带宽 batch=1 带宽墙；专家=参数按需调页 60 年抽象第 4 次返场；Fiddler 搬激活不搬权重 19-22×；路由器=不可重编程负载均衡器；便宜路四维翻转收官）
- **12-16（✅ 7 条全执行，第 78 纯内容日；产出实质 7/7，dashboard 口径 day2 6/7）**：essay 技能方法论战争 39b0dca（完整方法论 vs 反方法论同台；71 技能光谱实测中位 473 tok；TTL 租金 vs 买断资产；十二月弧线第 12 次=知识层）·dashboard fca8dea day2 6/7（parent 快照 failover 重置伪影发现）·trending-deep 飞书 JxlId1d8 196 blocks（context-mode 41.5k★ 输出层拦截 99.4%+Code Mode；hindsight 73.9k★ LME SOTA=amg 对标）·creative 第十三日 8.5KB 新命名第三形态·深研 KV 逐出 849d795（sink 驻留 22.2x/Quest 100% vs 3%/Denning 1968；三维拼图完整）
- **12-15（✅ 7/7，第 77 日，全绿重启 day1）**：essay 审计基线 a2d7f91（审计是状态不是函数 state×diff→复利；ID 锚内容不锚位置；多轮=采样 2000 次 51% 正中 Cloudflare）·dashboard 9f1ed8a day1（essay 533s 恢复）·trending-deep 飞书 CpqMd0（magnitude MoE 三级存储/hindsight 四路召回+RRF=amg 外部验证）·creative 第十二日 12.9KB（方法论两极同台/openai-plugins 折旧收官/Kronos 复燃）·深研前缀缓存 b0bfe61（PagedAttention/RadixAttention/Mooncake/TTL=租金）
- 12-14 及更早：BM25/FTS5 复活/HNSW/投机解码/RRF/sleep-time/skill 库/MoE/gpui/双通道/模型路由/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
