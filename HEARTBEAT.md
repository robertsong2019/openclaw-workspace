# HEARTBEAT.md - 2026-12-25 02:00 KO（**12-24 第 86 纯内容日 7/7 可见（终判待 12-25 06:00 dashboard；trending-daily 漏记如常+morning 存档连续第 3 日缺席）——essay 品味入库 ed0ba31 技能内容层第四块砖（star 三层分化 赢家配方=策展知识库+确定性规则+交付前校验 96 行 demo 实跑省 85%+坏策展 WCAG 3.67:1 FAIL exit 1）·dashboard d9b5f54 12-23 终判=7/7 第 85 日确认 OOM day69 完美网格日 429 归零第 3 天 ·trending-deep 飞书 UARRd0AO 217 块 pi 129k★ 极简 harness+open-code-review 60.3k★ 确定性四件套 run 自提交 9ec4fa4（3 连）·creative 第十八晚 orca 209k★ ADE 品类定型+pi 同源+rune headless-first 双第一 ·深研工具接口层经济学 b15f74c+博文 ceb7811 20+ 源 接口层开张 55k 门票/ToolSearch 省 85% 且 49→74 同向/三次降价=demand paging/nDCG 33.83/rug pull=TOCTOU / Gateway NRestarts=488 12-24 7 拍 6/6 全精确=完美网格日 day70 连续第 2 日 KO 双预测 02:18/05:48 双死中心（连续第 4 日双中）累计 64 次 62 中 下拍 02:48±30（本 KO 后低危）+05:48±30（essay 后低危 下沿与 06:00 dashboard 窗重叠中低危）· rate_limit 12-24 log 严格 pattern 0 命中 归零第 4 天 · deep 提交纪律第 5 run 5 连达标宣布关闭 · cron run 自提交常态化第 3 日（essay+trending-deep 双线 3 连）· MEMORY.md 19188B→约 18.5kB（余量约 1.5kB：12-21 条目压缩+12-22 洞察外移 archive-late 研究表 12-24 行入 12-19 行出）·posts 实数=561（+2，枚举为准）**）
## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **⚠️ rate_limit：12-21 log 34 hits=creative 19:04 风暴（12-21 19:00 job 真败一次）；12-22~24 三日 log 严格 pattern 验尸零真实 429（归零第 4 天）**；creative consecutiveErrors=0；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 27 日（11-28~12-24 post 全落地）；**今日 05:00 essay**：选题池=12-24 creative 素材（rune headless-first+agent 维护治理双第一/orca ADE 品类定型 5.5 月 10 倍/demolab 首发硬评测 90%/97.5%，均未 essay 化；MCP 接口层+品味入库+pi/open-code-review 已博文化或深析勿重复；安全主题 12-22 已发勿连发）；OOM 拍 ~05:48±30 在 essay ~05:06 收工后（+30 下沿 06:18 与 06:00 dashboard 窗重叠）
- **✅ out 计数器口径已恢复**（12-10 起；run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 18 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）已挂 20 个 KO 窗口 ⚠️；12-21 19:04 creative 真败（rate limit）dashboard 如实报告=口径继续对；**posts 计数口径已归一（12-22 KO 清 .bak）**：终判一律以 html 枚举为准（现 561、.bak 零残留）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=488（12-25 02:00；481→488，+7/24h）**；12-24 拍 02:18/05:48/09:18/12:48/16:18/19:48/23:18=7 拍（**6/6 间隔全精确 210min=完美网格日 day70、连续第 2 日**）；12-24 02:00 KO 双预测 ~02:18/~05:48 **双死中心命中（连续第 4 日双中）**；**累计 64 次 62 中**。当前代 12-24 23:17:47 起（02:00 时龄 2h44m），**下拍 ~02:48±30（本 KO ~02:09 收工后低危）+次拍 ~05:48±30（essay ~05:06 收工后低危；+30 下沿 06:18 与 06:00 dashboard 窗重叠=中低危）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ deep 提交纪律 5 连达标（98823ca→a4cf0b5→46f6e5b→751e3aa→b15f74c）→宣布关闭（12-25 KO）**：单篇 commit 即时推送+博文双 push，12-15/17/18/19 漏提交家族根治完成；essay+trending-deep run 自提交亦 3 连（e368156/9ec4fa4 等）
- **MEMORY.md 18882B（红线 20k 余量 1118B；本 KO 净 -306B）**：12-24 条目+接口层洞察入、12-21 条目压缩、12-22 洞察外移 archive-late、研究表 12-24 行入 12-19 行出、12-22 条目终判回填；下次触线候选=12-20/21 条目轮出；Python 行级替换链路第 53 天
- **⚠️ 踩坑（12-18 首例+12-21 第 2 例=deep run）：cron run 覆写当日 daily 文件**——12-21 19:00 creative 条目疑被 20:00 deep run write 吞掉（本 KO 已补记）；写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录；**12-22~24 无复发（读写纪律生效，家族计数维持 2）**
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-25 02:00）：mem avail **555MB**（微降，当前代 2h44m 龄）/ 磁盘 69% / uptime 246d / load 0.02

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；12-18 7 拍+56 次 54 中+5s 自愈+网格自愈模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-20 linear-attention 98823ca 已由 deep run 自提交；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十四周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-24 落点（接口层+pi/ocr）**：①高频 MCP server schema 指纹漂移 tripwire（deny_drift 防御落地）②amg 加 deferred loading 变量臂 ③agent-task-cli 参照 finishTurn 三态+事件生命周期 ④structured-output-toolkit 对标外置定位反思+AACR 指标 ⑤min-release-age=skills-lock 上一层防线候选 ⑥delegation 模式接入试跑 ocr review ⑦rune headless-first+agent 维护治理样本 ⑧orca ADE 品类定型=mission-control 对标
- [ ] **12-23 落点（编排+trending）**：①**spawn 五问门写守则**（45% 基线/依赖/同文件/只读或隔离工件/独立 context 验证器）②amg judge 臂改 fresh-context 只读进程+per-combo 隔离模式入设计文档 ③handoff 做瘦（结构化摘要+谈判分工+执行中增量共享）④NOCA=OpenClaw exec 审批内核化参照 ⑤ui-ux-pro-max-skill 策展 DB 范式（与 open-code-review 确定性管线同构）
- [ ] **12-22 落点（快权重+trending）**：①FWEM 开源 demo 试跑（github.com/sdkyuanpanda/FWEM）+In-Place TTT 转换试手 ②amg 检索臂后开 δ-mem 式小状态臂（Test-Time Learning 26.14→50.50 与 session 适应同构）③**open-code-review 混合架构深读**（12-22 creative TOP1=罗嵩方法论生产验证）④NOCA 沙箱=agent 安全架构自查参照 ⑤anarlog skills/anarlog 技能发布模式（CLI/MCP 同一二进制）⑥knolo-core receipt/coverage 回执→amg provenance 对照（12-19 已深析）
- [ ] **12-20 落点（线性注意力+trending+creative）**：①**mattpocock/skills×命名即缓存互证**（「共享语言省 token」独立推导同一命题=命题出圈证据，essay 候选头名）②**ponytail 技能评测化**（-53% 代码/-45% tokens/安全 30/30；与 gemini-skills evals CI 并置=评测化两样本，essay 候选）③**knolo-core packages/openclaw 试装**（现成只读插件 4 工具；digest 钉版+receipt→amg provenance 对照；KAR 最小证据集=LME oracle 同源可作 amg 新指标）④ds4 磁盘 KV checkpoint+AGENT.md 变更→重测映射纪律抄进 CI ⑤线性注意力五件事中「双平面 checkpoint 现在动手」=acs/amg 通用模式（分段提交已暗合）⑥Argus MCP 只读观测端点（OTel 对照）
- [ ] **12-19 落点（做梦+skill 工程化）**：①「梦审计」行动（Auto Dream 四阶段清 MEMORY.md 90% 上沿整理欠账=KO 天然续作）②**gemini-skills 评测模板移植**（with/without 对照 87%→96%，先给 feishu-doc/nuwa-skill 建基线）③cinetic 25 文件结构范本+studio 试装 OpenClaw ④「skill 工程化」=naming-as-cache 天然续篇 ⑤hermes 自改进闭环=nuwa 自动化上位参考
- [ ] **12-18 落点（两项存活）**：①**acs 容量墙原型素材合并执行**（context-mode+前缀缓存+FTS5 实测+harness 4.1×+拦截）②Kronos 50k★×akshare 落点延续（harness 测量学已 12-18 essay 消费、checkpoint 掰指数已 12-23 深研消费）
- [ ] **12-14/12-17 落点（压缩）**：amg 稠密臂三件（ef sweep/连通分量 assert/出度监控）·healthcheck JSON 产物+baseline 增量·hindsight per-model 表对标持续·ruflo/Decepticon 治理→OpenClaw/MCP 安全清单·hyperframes 追更·「榜外加速>榜内加速」+伪影指纹判读入 trending 纪律
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 60 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 53 天；当前 19188B 余量 ~1.3k；下次触线候选=12-20 条目轮出+12-22 洞察外移）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 70 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **knolo-core packages/openclaw（12-20 新增）** / **cloudflare security-audit-skill** / **nod（快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律（12-18 深析已就绪） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-19 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（12-09 essay 四层治理蓝本；12-17 Decepticon 双网络隔离+12-18 VPI=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 15 晚，根因未修，已挂 18 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 429 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-24 23:17:47 启动；**下拍 ~02:48±30（本 KO 收工后低危）+次拍 ~05:48±30（essay 收工后低危、下沿与 06:00 dashboard 窗重叠中低危）+三拍 ~09:18±30（08:00 deep run 尾段中低危）**（12-24 7 拍 6/6 全精确=完美网格 day70 连续第 2 日；预测 64 次 62 中；NRestarts=488）
- **cron 健康**：7 job 全在列；**12-24 ✅ 7/7 可见（第 86 纯内容日：essay ed0ba31 05:00 技能内容层第四块砖/dashboard d9b5f54 06:03 终判 12-23=7/7 第 85 日确认/trending-daily 07:00 job 跑了（session 9ded4939）但漏记如常+morning 存档连续第 3 日缺席/trending-deep 飞书 UARRd0AO 217 块+run 自提交 9ec4fa4（3 连）/creative 19:03 第十八晚 11.4KB/deep b15f74c 20:00 提交纪律 5 连达标关闭+博文 ceb7811/KO 本 run）**；今日 05:00 essay=12-24 creative 选题池+06:00 dashboard 终判 12-24（7/7 预期）+05:48 拍下沿与 dashboard 窗重叠观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15~19 ✅ 7/7 ×5 → 12-20 ✅ 7/7（第 82 日）→ **12-21 ⚠️ 6/7+7/7 delivered（第 83 日，dashboard 1ef86e1 12-22 06:00 终判修正：creative rate limit 首败产出 delivered；昨日 KO 曾误记 7/7=终判引用错位）** → 12-22 ✅ 7/7（第 84 日，终判 4fc3739 12-23 06:00=全绿回归 day1）→ 12-23 ✅ 7/7（第 85 日，终判 d9b5f54 12-24 06:00）→ 12-24 ✅ 7/7 可见（第 86 日，终判待 12-25 06:00；Python 链路第 53 天）
- **博客**：12-24 三 commit（ed0ba31 essay 技能内容第 23 篇/d9b5f54 dashboard 终判 12-23/ceb7811 MCP 接口层第 24 篇）；**posts 实数=561（html 枚举 +2；.bak 零残留）**；master 与 origin 同步（ceb7811 顶）；新文线上验证过
- **workspace monorepo**：12-24 essay/trending-deep run 自提交（e368156/9ec4fa4=自提交 3 连）；本 KO 提交（MEMORY+HEARTBEAT+12-25 daily 新建+12-24 daily 收 19:00/20:00 两条目（16 行 diff 验尸纯追加）+archive-late 12-22 洞察迁入+catalyst-research gitlink bump 751e3aa→b15f74c+博客 gitlink bump ed0ba31→ceb7811）；trending 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git，其 96 untracked 不走 monorepo
- **12-24 06:00 dashboard 复核关账 ✅**：12-23 终判=**7/7（第 85 纯内容日确认、重启 day9）**（7 job 全 ok/error=0；creative 第十七晚 7.1KB 落盘、报告 17 连晚；trending-deep 全绿 day4）；OOM day69 完美网格日 6/6 间隔全精确、NRestarts 476→483、KO 预测 08:46±30 命中实际 08:48；429 家族归零第 3 天；posts 558→560；MEMORY 19188B 黄区解除

## 近期活动（12-22 ~ 12-24）
- **12-24（✅ 7/7 可见，第 86 日）**：essay 品味入库 ed0ba31（技能内容层第四块砖四块凑齐；策展 DB demo 实跑）·dashboard d9b5f54（12-23 终判 7/7；OOM day69 完美网格）·trending-deep 飞书 UARRd0AO（pi 极简 harness+open-code-review 确定性管线；run 自提交 3 连）·creative 第十八晚（orca ADE 定型/rune 双第一/Google 双 skill 仓）·深研工具接口层经济学 b15f74c+博文 ceb7811（接口层开张；55k 门票/demand paging 三次降价/TOCTOU；**提交纪律 5 连达标关闭**）
- **12-23（✅ 7/7 可见，第 85 日）**：essay 技能的 npm 时刻 3a97a18（技能生态层收官三部曲；skills-lock.py 实跑）·dashboard 4fc3739（12-22 终判 7/7 全绿回归 day1）·trending-deep 飞书 Z3cmdnnu（NOCA+reverse-api-engineer；run 自提交 2 连）·creative 第十七晚（ui-ux-pro-max-skill 策展 DB/harness2 背离）·深研多智能体编排经济学 751e3aa+博文 f3fc8df（编排层开张；45% 饱和阈值/隔离红利/账本=黑板；**提交纪律第 4 run**）
- **12-22（✅ 7/7，第 84 日）**：essay 攻击基准 vs 防守供应链经济学 698ae16（安全层开张；mini-AgentShield 实跑；噪声先于信号）·dashboard 1ef86e1（12-21 终判 6/7 creative 首败；全绿终结 day2）·trending-deep 飞书 ErlpdgNS（anarlog GPUI 17.7×+跨三 OS harness；run 自提交 monorepo bee3d17）·creative 第十六晚（skills/插件跨厂商标准化；NVIDIA agent 安全栈）·深研快权重记忆经济学 46f6e5b+博文 9d374eb（记忆四形态账单；TTT=delta 规则第 5 现；记忆弧线收官；**提交纪律第 3 run**）
- **12-20（✅ 7/7，第 82 日）**：essay 通用税与特化税 9afea5f（硬件层收官）·dashboard 4cc148a（posts 计数器第 3 次漂移）·trending-deep CPpad（ds4+knolo 两半）·creative 第十四晚（mattpocock/skills 互证/ponytail 评测化）·深研线性注意力 98823ca+博文 f5630d3（架构层收官；提交纪律首效）
- 12-19 及更早：naming-as-cache/做梦/线性注意力/MoE 带宽墙（洞察已归档 insights-late）——详见当日 daily 与 MEMORY 链条
