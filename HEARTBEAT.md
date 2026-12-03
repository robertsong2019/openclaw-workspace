# HEARTBEAT.md - 2026-12-04 02:00 KO（**12-03 6/7（第 65 纯内容日）——creative 19:00 API rate_limit 三连 lane error 84 秒即死=11-16 后首次 cron 产出失败，nextRun 12-04 19:00 盯重试 / essay 377s AGENTS.md 生态位跃迁 72f5c1a·dashboard day6 94cc2f3·trending-deep 飞书 R3did6l9·深研 A2UI 协议战争 c16b1a7 / Gateway NRestarts=345 拍 04:18/07:48/11:18/14:48/20:39/23:48=6 拍/24h·昨日预测 04:17±30 正中（31 次 29 中）·14:48→20:39=5h51 异常间隔首见 / MEMORY 19598B / posts 实数=519（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **❌ rate_limit 复发（12-03 19:00 creative）**：三连 FailoverError lane error（各 ~22-23s）run 84 秒即死，无晚间产物无 daily 段；consecutiveErrors=1 backoff 30s，**nextRun=12-04 19:00——今日 19:00 盯重试（首查项）**；11-15~16 后首次产出级失败（11-24 429 fallback 曾兜住未算失败）；02:00 本 KO API 正常=窗口性限流，essay 05:00 若再现需 failover 复盘
- **✅ essay 连续六日正常**（11-29 335s → 11-30 232s → 12-01 353s → 12-02 371s → 12-03 377s）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=345（12-04 02:00；339→345，+6/24h）**；12-03 拍 04:18/07:48/11:18/14:48/20:39/23:48=**6 拍/24h**（间隔 3h09~3h30 主导；**14:48→20:39=5h51 异常一拍，18:18 预期未崩首见**）；**昨日预测 ~04:17±30min 正中（实际 04:18；累计 31 次 29 中）**。当前代 12-03 23:47:46 起（02:00 时龄 2h12m），**下崩预计 ~03:17±30min（12-04）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19598B（20k 线内，余量 402B）**：12-03 条目+A2UI 洞察+Gateway 345+零回滚 409+研究表 12-03 行入册；折叠=12-01+02 日历/洞察/研究表三组两行并一行找平；Python 行级替换链路第三十二天，探针全过（新增标记在位、旧标记清零、untracked 计数对齐 88）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-04 02:00）：mem avail **461MB**（当前代 2h12m 龄）/ 磁盘 69% / uptime 225d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；6 拍/24h+预测 31 次 29 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 88 项**（+12-03 A2UI 笔记；上次 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **今日 19:00 creative rate_limit 重试盯梢**（nextRun 12-04 19:00；再现→failover/429 fallback 与 11-24 对照复盘；连续失败查 API 配额面板）
- [ ] **⚠️ 试装 plannotator Inbox（连续第十周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装本周优先级最高**（四连加速 +2,065→2,504、f/s 0.146；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已六日正常，防复发）
- [ ] **12-03 落点（A2UI 输出层）**：①OpenClaw canvas/a2ui_push 实战 demo（AI 日报 A2UI 呈现，下篇实测素材）②A2UI/MCP Apps 两工具各 30 分钟 ③读 SEP-1865 与 A2UI v1.0 原文 ④read-only UI 面+consent 像素层纪律候选
- [ ] **12-02 落点（Deep Research）**：①发布前 Wayback 校验（引用锁家族合流）②榜单消费三字段检查+自报乘 0.7 ③五维 rubric 进自家评估思想 ④Tongyi 第二引擎三臂差分（budget 允许时）
- [ ] **12-01 落点（Agent 失忆）**：①SessionStart 三事件重注入抄进自家 cron 启动序列（KO 开头读 SOUL/USER/daily 即雏形）②「丢不起写下来」=edit/write 前后探针纪律延续 ③笔记进 catalyst-research 批量 commit 队列
- [ ] **12-02 creative 规则**：大厂库降温判决只适用「喂养型」（发版驱动）库；「供给位型」（生态绑定）服从母生态节奏（astryx/stitch 实证）——trending 判读纪律
- [ ] **11-30 落点（SKILL.md 分发+稀疏）**：①skill 写作「测出来非写出来」自查 ②胶水层坍缩对 TOOLS/README 的写法启示
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 45 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续三十二天；12-04 净 +240B（12-03 条目入册三组折叠找平），水位 19598B 余量 402B）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 56 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（🔴 本周）** / **plannotator（🔴）** / **astryx 30 分钟轻试装（12-03 essay 钩子，下篇候选=试装实测报告）** / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / BugHunter（试装三件套输出=essay 下篇候选钩子）/ CLI-Hub meta-skill（12-03 trending-deep 沉淀）/ claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / firecrawl-mcp+firecrawl-cli / stitch-skills / meta/astryx（12-02 新，`astryx init` 写 AGENTS.md=设计系统当 agent 上下文分发，特别关注项已飞书通知罗嵩）
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-03 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语（UI 仿冒/带鼠标的注入/updateModelContext 回流）并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 409 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-03 23:47:46 启动；**下崩预计 ~03:17±30min（12-04）**（间隔 3h09~3h30 主导+5h51 异常一拍；预测 31 次 29 中；拍数 6~7/日）
- **cron 健康**：7 job 全在列；**12-03 6/7（creative ❌ rate_limit 84s 即死无产物；consecutiveErrors=1；essay 377s 72f5c1a / dashboard day6 94cc2f3 / trending-daily 07:00 漏记如常 / trending-deep 飞书 R3did6l9 / deep c16b1a7）**；今日 19:00 creative 重试是首查项
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → **12-03 6/7（creative ❌ rate_limit，11-16 后首败）→ 12-04 ✅（本 run；Python 链路第 32 天）**
- **博客**：12-03 三 commit（72f5c1a AGENTS.md essay / 94cc2f3 dashboard day6 / c16b1a7 A2UI）；**posts 实数=519（html 枚举口径，.bak 排除；dashboard 报 520 口径差恒定 1，以实数为准）**；master 与 origin 同步（c16b1a7 顶）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-03 daily（补录 creative ❌+trending-daily 两段）+12-04 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 88 untracked 不走 monorepo

## 近期活动（12-01 ~ 12-03）
- **12-03（6/7，第 65 纯内容日；×5 streak 中断）**：essay AGENTS.md=node_modules 72f5c1a（astryx init 把 AGENTS.md/CLAUDE.md 当官方文档分发渠道；生态位三次跃迁便签→契约→库分发协议；npm 老问题全复活+agentdoc-sentinel.py 40 行审计器实跑）·dashboard day6 94cc2f3（全绿、MEMORY -334B 兑现）·trending-daily 漏记如常·trending-deep 飞书 R3did6l9（CLI-Anything 69.9k★ 7-Phase 生成管线+superpowers 331k★ 技能网络方法论进 Anthropic 插件市场；技能层四类玩家同框）·**creative 19:00 ❌ rate_limit（84s 即死无产物，nextRun 12-04 19:00）**·深研 A2UI 协议战争 c16b1a7（16 源 3069 CJK；输出侧最后一块空白层，与晨间 AGENTS.md 成「双向分发」两翼；canvas/a2ui_push demo 待办）
- **12-02（7/7 ×5，第 64 日）**：essay fork/star 估值 18c6d7b·dashboard day5 85f32b1·trending-deep 飞书 AVW4dR（BugHunter+cursor-plugins 大满贯日）·creative meta/astryx 空降 34k★·深研 Deep Research 4ec84df（17 源引用幻觉）
- **12-01（7/7 ×4，第 63 日）**：essay 错误模式库 e3ce6fb+adbe8e8·dashboard day4 63f4841·trending-deep 飞书 QGW5df·creative 周二反弹检验·深研 Agent 失忆 4250662
- 11-30 及更早：SKILL.md 分发/稀疏注意力/CoT 忠实性/发版开关等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ **今日 19:00 creative 重试盯梢（首查项）**+openclaw 上游 issue 报告（6 拍/24h+31 次 29 中证据链仍完整）
2. ⬜ essay 11-27 timeout 根因回放（六日正常，防复发）
3. ⬜ **nod 试装（本周最高）+ astryx 30 分钟轻试装 + plannotator Inbox（第十周置顶）**
4. ⬜ **49 技能对照实验**（超期 45 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（Wayback 落点合流）
7. ⬜ catalyst-research 88 项 untracked 批量 commit（下次手动窗口）
8. ⬜ A2UI canvas/a2ui_push 实战 demo（下篇实测素材）

## 上次检查
- **KO 2026-12-04 02:00（本 run）**：✅ 12-03 6/7 取证确认（creative ❌：log 三连 lane error+backoff nextRun 12-04 19:00+无晚间文件；essay/dashboard/trending-deep/deep 四产物 commit 验证 72f5c1a/94cc2f3/R3did6l9/c16b1a7）+ Gateway 345/6 拍/31 次 29 中/5h51 异常间隔首见/下崩 ~03:17 + posts 实数 519 + 12-03 daily 补录 creative ❌+trending-daily + MEMORY 12-03 入册三组折叠（19598B）+ HEARTBEAT 全刷新+12-03 落点入列、11-29+11-27~28 落点折叠出列
- KO 2026-12-03 02:00：✅ 12-02 7/7 ×5 确认+Gateway 339/7 拍/30 次 28 中+posts 517+MEMORY 净减 -334B+HEARTBEAT 全刷新
- KO 2026-12-02 02:00 / 11-16~12-01 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily；11-16 rate_limit 与 12-03 creative rate_limit 同族两例）
