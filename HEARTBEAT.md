# HEARTBEAT.md - 2026-12-05 02:00 KO（**12-04 7/7（第 66 纯内容日）——creative 19:00 重试成功、rate_limit 未复发（11-16 同族例次日恢复模式再现，闭环）·essay 固定税 de2cab9·dashboard day7 6cfec8d·trending-deep 飞书 TZz4dPXG·深研验证瓶颈 36a80b6 / Gateway NRestarts=352 拍 03:18/06:48/10:18/14:18/17:48/21:18/01:18=7 拍/24h·节奏回归 3h30/4h00 双值·昨日预测 03:17±30 正中（累计 32 次 30 中）·下崩 ~04:48±30min / MEMORY 19932B / posts 实数=521（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ creative 12-03 rate_limit 已闭环**（12-04 19:00 重试成功产出 evening 报告 6.6k B；无 lane error 复发）——窗口性限流定性确认，与 11-16 例同为次日恢复模式；若再现三连 lane error 才升级 failover 复盘
- **✅ essay 连续七日正常**（11-30 232s → 12-01 353s → 12-02 371s → 12-03 377s → 12-04 de2cab9）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=352（12-05 02:00；345→352，+7/24h）**；12-04 拍 03:18/06:48/10:18/14:18/17:48/21:18/12-05 01:18=**7 拍/24h**（间隔 3h30/3h30/4h00 循环，**节奏回归双值规律、12-03 的 5h51 离格拍未再现**）；**昨日预测 ~03:17±30min 正中（实际 03:18；累计 32 次 30 中）**。当前代 12-05 01:17:45 起（02:00 时龄 42m），**下崩预计 ~04:48±30min（12-05）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19932B（20k 线内，余量 68B ⚠️ 收缩至临界）**：12-04 条目+验证瓶颈洞察+Gateway 352+零回滚 410+研究表 12-04 行入册；折叠=12-03 条目精简+11-27~30 与 12-01~02 三行并两行找平；Python 行级替换链路第三十三天，探针全过（新增标记在位、旧标记清零、untracked 对齐 88）；**下次 KO 需先折叠 11-01~26 行再入册**
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-05 02:00）：mem avail **786MB**（当前代 42m 龄）/ 磁盘 69% / uptime 226d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h+预测 32 次 30 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 88 项**（含 12-03 A2UI 笔记；12-04 验证瓶颈笔记已单独 commit 4401018；上次批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十一周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装本周优先级最高**（五连加速 6,672★ f/s 0.143 顶档；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已七日正常，防复发）
- [ ] **12-04 落点（验证瓶颈+固定税）**：①ctx_budget 审计器 cron 化（KO 开头即跑，固定税水位仪表）②TOOLS.md 规则降级触发式加载实验（error-patterns 当触发源+触发率仪表，essay 承诺的实测位）③变异测试思想进自家 pre-commit（套件定期证明咬人）④verdict 数据管道=轨迹飞轮缺口
- [ ] **12-03 落点（A2UI 输出层）**：①OpenClaw canvas/a2ui_push 实战 demo（AI 日报 A2UI 呈现，下篇实测素材）②A2UI/MCP Apps 各 30 分钟 ③读 SEP-1865 与 A2UI v1.0 原文 ④read-only UI 面+consent 像素层纪律候选
- [ ] **12-02 落点（Deep Research）**：①发布前 Wayback 校验（引用锁家族合流）②榜单消费三字段检查+自报乘 0.7 ③五维 rubric 进自家评估思想
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道（实时网页+权威源）入知识层设计
- [ ] **11-30 落点（SKILL.md 分发+稀疏）**：①skill 写作「测出来非写出来」自查 ②胶水层坍缩对 TOOLS/README 的写法启示
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 46 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续三十三天；12-05 净 +334B 折叠找平，水位 19932B 余量 68B 临界）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 57 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（🔴 本周）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / BugHunter 试装三件套（12-04 trending-deep 钩子，essay 下篇候选）/ firecrawl Local 单二进制+Keyless（12-04 creative 钩子）/ tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-04 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语（UI 仿冒/带鼠标的注入/updateModelContext 回流）并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 410 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-05 01:17:45 启动；**下崩预计 ~04:48±30min（12-05）**（节奏回归 3h30/4h00 双值循环；预测 32 次 30 中；拍数 6~7/日）
- **cron 健康**：7 job 全在列；**12-04 7/7（第 66 纯内容日，creative 重试成功；essay de2cab9 / dashboard day7 6cfec8d / trending-daily 07:00 漏记如常 / trending-deep 飞书 TZz4dPXG / creative evening 报告 6.6k B / deep 36a80b6）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04 ✅ 7/7 → 12-05 ✅（本 run；Python 链路第 33 天）**
- **博客**：12-04 三 commit（de2cab9 固定税 essay / 6cfec8d dashboard day7 / 36a80b6 验证瓶颈）；**posts 实数=521（html 枚举口径，.bak 排除；dashboard 报 522 口径差恒定 1，以实数为准）**；master 与 origin 同步（36a80b6 顶）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-04 daily 补录（dashboard 06:00+trending-daily 段）+12-05 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 88 untracked 不走 monorepo

## 近期活动（12-02 ~ 12-04）
- **12-04（7/7，第 66 纯内容日）**：essay 固定税 de2cab9（ctx_budget 60 行审计器实测：单会话固定注入 18956 tok、71 技能渐进披露省 58311=11x 披露比；CLI=终极 lazy loading）·dashboard day7 6cfec8d（全绿恢复、tokens out +60%）·trending-deep 飞书 TZz4dPXG（BugHunter 34.4k★ 85-skill 漏洞挖掘 bundle+minimind 75k 长青）·creative 重试成功（firecrawl 叙事重定位「knowledge infrastructure」+Alexandria 权威数据源双通道+artex 伪影指纹规则沉淀）·深研验证瓶颈 4401018/36a80b6（印钞/验钞不同基座、灰色错误、变异测试；可靠性工程系列续篇，上篇=12-02 引用造假）
- **12-03（6/7，第 65 日；×5 streak 中断）**：essay AGENTS.md=node_modules 72f5c1a·dashboard day6 94cc2f3·trending-deep 飞书 R3did6l9·creative ❌ rate_limit 84s 即死·深研 A2UI 协议战争 c16b1a7（输出侧最后空白层，与晨间成「双向分发」两翼）
- **12-02（7/7 ×5，第 64 日）**：essay fork/star 估值 18c6d7b·dashboard day5 85f32b1·trending-deep 飞书 AVW4dR·creative meta/astryx 空降 34k★·深研 Deep Research 4ec84df
- 12-01 及更早：错误模式库/失忆/RL 环境/世界模型/CoT 忠实性等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（7 拍/24h+32 次 30 中证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（七日正常，防复发）
3. ⬜ **nod 试装（本周最高）+ astryx 30 分钟轻试装 + plannotator Inbox（第十一周置顶）**
4. ⬜ **49 技能对照实验**（超期 46 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（Wayback 落点合流）
7. ⬜ catalyst-research 88 项 untracked 批量 commit（下次手动窗口）
8. ⬜ A2UI canvas/a2ui_push 实战 demo + ctx_budget 审计器 cron 化（下篇实测素材双钩子）

## 上次检查
- **KO 2026-12-05 02:00（本 run）**：✅ 12-04 7/7 取证确认（creative 重试成功：evening 报告 6.6k B 在位、gh 认证正常无 lane error；essay/dashboard/trending-deep/deep 四产物验证 de2cab9/6cfec8d/TZz4dPXG/36a80b6+research 4401018）+ Gateway 352/7 拍/节奏回归/32 次 30 中/下崩 ~04:48 + posts 实数 521 + 12-04 daily 补录 dashboard+trending-daily 两段 + MEMORY 12-04 入册三组折叠找平（19932B）+ HEARTBEAT 全刷新（rate_limit 闭环、12-04 落点入列、12-01 落点折叠出列、creative 盯梢移除）
- KO 2026-12-04 02:00：✅ 12-03 6/7 取证确认（creative ❌ 三连 lane error+backoff）+Gateway 345/6 拍/31 次 29 中+posts 519+MEMORY 19598B+HEARTBEAT 全刷新
- KO 2026-12-03 02:00 / 11-16~12-02 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily；11-16 与 12-03 两例 rate_limit 均次日恢复）
