# HEARTBEAT.md - 2026-12-06 02:00 KO（**12-05 7/7（第 67 纯内容日，streak ×2）——essay 双通道 dedd271+互链 404 修复 346df5b·dashboard day1 全绿 56fad74·trending-deep 飞书 STiIdFcI·creative ✅ 连续两日·深研模型路由 e19f464 / Gateway NRestarts=359 拍 04:48/08:18/11:48/15:18/18:48/22:18/01:48=7 拍/24h 纯 3h30 节奏·昨日预测 04:48±30 正中（累计 33 次 31 中）·下崩 ~05:18±30min / MEMORY 19886B（净 -46B 首次收缩）·余量 114B / posts 实数=523（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ creative rate_limit 闭环（连续两日零 lane error）**（12-04+12-05 双确认，11-16 同族例次日恢复模式）；若再现三连 lane error 才升级 failover 复盘
- **✅ essay 连续八日正常**（11-30 232s → 12-01~03 353/371/377s → 12-04 de2cab9 → 12-05 dedd271）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=359（12-06 02:00；352→359，+7/24h）**；12-05 拍 04:48/08:18/11:48/15:18/18:48/22:18/12-06 01:48=**7 拍/24h**（**间隔纯 3h30×6 连续、4h00 档本窗口消失**）；**昨日预测 ~04:48±30min 正中（实际 04:48:13；累计 33 次 31 中）**。当前代 12-06 01:47:47 起（02:00 时龄 12m），**下崩预计 ~05:18±30min（12-06）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19886B（20k 线内，余量 114B 恢复）**：12-05 条目+双通道/路由洞察+Gateway 359+零回滚 411+研究表 12-05 行入册；折叠=11-01~26 行（上届承诺兑现）+11-27~12-02 精简+insight 两行并一行+A2UI 行精简+12-04 条目精简+研究表 12-03 行折叠，**净 -46B（连续两日净增后首次收缩）**；Python 行级替换链路第三十四天，探针全过（新增标记在位、旧标记清零、untracked 对齐 89）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-06 02:00）：mem avail **806MB**（当前代 12m 龄）/ 磁盘 69% / uptime 227d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h+预测 33 次 31 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 89 项**（含 12-05 路由笔记；12-04 验证瓶颈笔记已单独 commit 4401018；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十二周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装本周优先级最高**（五连加速 6,672★ f/s 0.143 顶档；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已八日正常，防复发）
- [ ] **12-05 落点（双通道+模型路由）**：①harness 两级规则路由实测（主会话强模型+cron flash 自曝模式写进纪律；「harness 里能写的两级路由大概率全光谱性价比最高」）②「谁给 agent 发钱包」（计量/同意/分账标准化）系列钩子 ③heretic 已 ARCHIVED 勿跟进 ④编排型 skill 仅用户唤起标记+GLOSSARY.md 共享语言（mattpocock/skills 借鉴）
- [ ] **12-04 落点（验证瓶颈+固定税）**：①ctx_budget 审计器 cron 化（KO 开头即跑，固定税水位仪表）②TOOLS.md 规则降级触发式加载实验（error-patterns 当触发源+触发率仪表，essay 承诺的实测位）③变异测试思想进自家 pre-commit ④verdict 数据管道=轨迹飞轮缺口
- [ ] **12-03 落点（A2UI 输出层）**：①OpenClaw canvas/a2ui_push 实战 demo（AI 日报 A2UI 呈现，下篇实测素材）②A2UI/MCP Apps 各 30 分钟 ③读 SEP-1865 与 A2UI v1.0 原文 ④read-only UI 面+consent 像素层纪律候选
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道（实时网页+权威源）入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 47 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续三十四天；12-06 五组折叠净 -46B，水位 19886B 余量 114B）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 58 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（🔴 本周）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / BugHunter 试装三件套 / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律（12-05 trending-deep 钩子）/ tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-05 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语（UI 仿冒/带鼠标的注入/updateModelContext 回流）并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 411 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-06 01:47:47 启动；**下崩预计 ~05:18±30min（12-06）**（纯 3h30 节奏；预测 33 次 31 中；拍数 7/日）
- **cron 健康**：7 job 全在列；**12-05 7/7（第 67 纯内容日，streak ×2；essay dedd271 / dashboard day1 全绿 56fad74 / trending-daily 07:00 漏记如常 / trending-deep 飞书 STiIdFcI / creative evening 报告在位 / deep e19f464）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ 12-04 ✅ 7/7 → **12-05 ✅ 7/7 → 12-06 ✅（本 run；Python 链路第 34 天）**
- **博客**：12-05 四 commit（dedd271 双通道 essay / 56fad74 dashboard day1 / 346df5b 互链 404 修复 18 文件 24 处 / e19f464 路由深研）；**posts 实数=523（html 枚举口径，.bak 排除；dashboard 报 524 口径差恒定 1，以实数为准）**；master 与 origin 同步（e19f464 顶）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-05 daily 补录（dashboard 06:00+trending-daily 段）+12-06 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 89 untracked 不走 monorepo

## 近期活动（12-03 ~ 12-05）
- **12-05（7/7，第 67 纯内容日，streak ×2）**：essay 双通道 dedd271（firecrawl/Alexandria 重定位+同 VPS 零 key 五工具实测+互链 404 修复 346df5b）·dashboard day1 全绿 56fad74（tokens in 546.7k +6.4%）·trending-deep 飞书 STiIdFcI（mattpocock/skills 339,511★ 两层调用模型+OpenWorker 四层治理）·creative ✅（Agent Skills 生态爆发 6 项目周增 27k+★、orca BYOS、heretic ARCHIVED）·深研模型路由 e19f464（18 源；OpenRouter 471 模型零 key 实测价差 3000×、RouterArena 同行评审、路由搬进模型内部）
- **12-04（7/7，第 66 日）**：essay 固定税 de2cab9（ctx_budget 实测 18956 tok/11x 披露比）·dashboard day7 6cfec8d·trending-deep 飞书 TZz4dPXG·creative 重试成功（firecrawl 重定位+artex 伪影指纹规则）·深研验证瓶颈 4401018/36a80b6
- **12-03（6/7，第 65 日；×5 streak 中断）**：essay AGENTS.md=node_modules 72f5c1a·dashboard day6 94cc2f3·trending-deep 飞书 R3did6l9·creative ❌ rate_limit 84s 即死·深研 A2UI 协议战争 c16b1a7
- 12-02 及更早：fork-star 估值/失忆/RL 环境/世界模型/CoT 忠实性等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（7 拍/24h+33 次 31 中证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（八日正常，防复发）
3. ⬜ **nod 试装（本周最高）+ astryx 30 分钟轻试装 + plannotator Inbox（第十二周置顶）**
4. ⬜ **49 技能对照实验**（超期 47 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（Wayback 落点合流）
7. ⬜ catalyst-research 89 项 untracked 批量 commit（下次手动窗口）
8. ⬜ A2UI canvas/a2ui_push 实战 demo + ctx_budget 审计器 cron 化 + harness 两级路由实测（三钩子）

## 上次检查
- **KO 2026-12-06 02:00（本 run）**：✅ 12-05 7/7 取证确认（四产物验证 dedd271/56fad74/STiIdFcI/e19f464+creative 报告在位；346df5b 互链修复 18 文件 24 处）+ Gateway 359/7 拍纯 3h30/33 次 31 中/下崩 ~05:18 + posts 实数 523 + 12-05 daily 补录 dashboard+trending-daily 两段 + MEMORY 12-05 入册五组折叠找平（净 -46B、19886B、首版脚本 size 断言拦截后加大折叠）+ HEARTBEAT 全刷新（12-05 落点入列、11-30 落点折叠出列、stale 计数推进）
- KO 2026-12-05 02:00：✅ 12-04 7/7 取证确认（creative 重试成功：evening 报告在位）+Gateway 352/7 拍/32 次 30 中+posts 521+MEMORY 19932B+HEARTBEAT 全刷新
- KO 2026-12-04 02:00 / 11-16~12-03 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily；11-16 与 12-03 两例 rate_limit 均次日恢复）
