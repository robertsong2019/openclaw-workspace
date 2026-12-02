# HEARTBEAT.md - 2026-12-03 02:00 KO（**12-02 7/7 全绿 ×5 streak（第 64 纯内容日）/ essay 371s fork/star 估值 18c6d7b·dashboard day5 85f32b1·trending-deep 飞书 AVW4dR·creative meta/astryx 空降·深研 Deep Research 4ec84df / Gateway NRestarts=339 拍 02:36/05:48/09:18/13:18/17:18/20:48/00:47=7 拍/24h·昨日预测 02:17±30 正中（累计 30 次 28 中） / MEMORY 19358B（净减 -334B） / posts 实数=517（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ essay 连续五日正常**（11-29 335s → 11-30 232s → 12-01 353s → 12-02 371s）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **✅ rate_limit 事故保持关闭**（11-15~16 窗口；11-24 429 fallback 兜住后未复发）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=339（12-03 02:00；332→339，+7/24h）**；12-02 拍 02:36/05:48/09:18/13:18/17:18/20:48/12-03 00:47=**7 拍/24h**；间隔 3h12~4h00（不变量 3.5~4h 成立；拍数 6~7 随间隔浮动，dashboard day5 同报 7 拍）；**昨日预测 ~02:17±30min 正中（实际 02:36；累计 30 次 28 中）**。当前代 12-03 00:47:46 起（02:00 时龄 1h12m），**下崩预计 ~04:17±30min（12-03）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19358B（20k 线内，余量 642B）**：12-02 dashboard 曾警告「需净减」已兑现（19692→19358，-334B）；增量=12-02 条目/Deep Research 洞察/Gateway 339/零回滚 408 + 折叠（日历 11-27~28 与 11-29~30 并一行、11-29~30 双洞察压缩、研究表两行并一行）找平。Python 行级替换链路第三十一天，探针全过（新增标记在位、旧标记清零、双处 untracked 计数对齐 87）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-03 02:00）：mem avail **652MB**（当前代 1h12m 龄，新代堆浅）/ 磁盘 69% / uptime 224d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 间隔 3h12~4h00+预测 30 次 28 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 87 项**（+12-02 Deep Research 笔记；上次 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第九周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装本周优先级最高**（四连加速 +2,065→2,504、f/s 0.146；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已五日正常，防复发）
- [ ] **12-02 落点（Deep Research）**：①发布前 Wayback 校验（引用锁家族合流）②榜单消费三字段检查+自报乘 0.7 ③五维 rubric 进自家评估思想 ④Tongyi 第二引擎三臂差分（budget 允许时）
- [ ] **12-01 落点（Agent 失忆）**：①SessionStart 三事件重注入抄进自家 cron 启动序列（KO 开头读 SOUL/USER/daily 即雏形）②「丢不起写下来」=edit/write 前后探针纪律延续 ③17 源笔记进 catalyst-research 批量 commit 队列
- [ ] **12-02 creative 规则**：大厂库降温判决只适用「喂养型」（发版驱动）库；「供给位型」（生态绑定）服从母生态节奏（astryx/stitch 实证）——trending 判读纪律
- [ ] **11-30 落点（SKILL.md 分发+稀疏）**：①skill 写作「测出来非写出来」自查 ②胶水层坍缩对 TOOLS/README 的写法启示
- [ ] **11-29 落点（CoT 忠实性）**：①自家 cron/agent 的 thinking 全量存档 ②周度轨迹审计试点 ③「永不优化 CoT 外观」写进 TOOLS 纪律
- [ ] **11-27~28 落点（RL 环境+世界模型）**：①GRPO 组方差看板 ②verifier 隔离三原则进 amg 评测 ③环境指纹 ④模拟反馈只探索不结算
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 44 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续三十一天；12-03 净减 -334B 兑现，水位 19358B 余量 642B）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 55 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（🔴 本周）** / **plannotator（🔴）** / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / BugHunter（试装三件套输出=essay 下篇候选钩子）/ claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / CLI-Hub meta-skill / n8n nod / obsidian-skills / firecrawl-mcp+firecrawl-cli / stitch-skills / **meta/astryx（12-02 新，`astryx init` 写 AGENTS.md=设计系统当 agent 上下文分发，特别关注项已飞书通知罗嵩）**
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-02 连续错开 ✅）**
- [ ] MCP 安全清单+tool 哈希锁 · **OpenShell 小范围试点**
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 408 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-03 00:47:46 启动；**下崩预计 ~04:17±30min（12-03）**（不变量 3.5~4h 间隔；预测 30 次 28 中；拍数 6~7/日）
- **cron 健康**：7 job 全在列；**12-02 7/7 全绿（essay 371s 18c6d7b / dashboard day5 85f32b1 / trending-daily 漏记如常 / trending-deep 飞书 AVW4dR / creative 19:00 / deep 4ec84df；KO 本身也算绿）**；consecutiveErrors 全 0
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-01 ✅×2~4 → **12-02 ✅ 7/7 ×5（第 64 日）→ 12-03 ✅（本 run；Python 链路第三十一天）**
- **博客**：12-02 三 commit（18c6d7b fork/star 估值 essay / 85f32b1 dashboard day5 / 4ec84df Deep Research 博文）；**posts 实数=517（html 枚举口径，.bak 排除；dashboard 报 518 口径差恒定 1，以实数为准）**；master 与 origin 同步（4ec84df 顶）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-02 daily（补录 trending-daily 一段）+12-03 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 87 untracked 不走 monorepo

## 近期活动（12-01 ~ 12-02）
- **12-02（7/7 ×5，第 64 纯内容日 ✅）**：essay fork/star 估值 18c6d7b（星数=掌声 fork=工位，f/s 三层固化）·dashboard day5 85f32b1（全绿 7/7、rate_limit 零复发 day16、⚠️ MEMORY 需净减已预告）·trending-daily 漏记如常（log 07:04 cron-reaper 轨迹）·trending-deep 飞书 AVW4dR（Claude-BugHunter 85 skills 四层认知+cursor/plugins 官方插件规范=Agent Skills 大满贯日）·creative meta/astryx 空降 34k★（AGENTS.md 生态位从记忆文件→库文档分发协议=本周最重要信号；nod 四连加速）·深研 Deep Research 4ec84df（浏览≠研究/15× token/引用幻觉 3-13%；17 源 2980 CJK）
- **12-01（7/7 ×4，第 63 日）**：essay 错误模式库 e3ce6fb+adbe8e8·dashboard day4 63f4841·trending-deep 飞书 QGW5df（superpowers 7 步管线+SessionStart 重注入/CLI-Anything 点名 OpenClaw）·creative 周二反弹检验（大厂 4 中 3 续降=真实拐点）·深研 Agent 失忆 4250662（compaction 不对称损失/五解药）
- 11-30 及更早：SKILL.md 分发/稀疏注意力/CoT 忠实性/发版开关等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（置顶；7 拍/24h+30 次 28 中+5s 自愈证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（五日正常，防复发）
3. ⬜ **nod 试装（本周最高）+ plannotator Inbox（第九周置顶）**
4. ⬜ **49 技能对照实验**（超期 44 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（12-02 Wayback 落点合流）+ egress 清单
7. ⬜ catalyst-research 87 项 untracked 批量 commit（下次手动窗口）
8. ✅ MEMORY.md 净减兑现（-334B；19358B 余量 642B）

## 上次检查
- **KO 2026-12-03 02:00（本 run）**：✅ 12-02 7/7 ×5 确认（cron list 7 job 全 ok、consecutiveErrors 全 0；dashboard 85f32b1 取证）+ Gateway 339/7 拍 24h/昨日预测正中（30 次 28 中）/当前代 00:47:46 下崩 ~04:17 + posts 实数 517 + 12-02 daily 补录 trending-daily + MEMORY 净减 -334B（日历/洞察/研究表三组折叠）+ HEARTBEAT 全刷新+12-02 落点入列、11-25 落点折叠出列
- KO 2026-12-02 02:00：✅ 12-01 7/7 ×4 确认+Gateway 332/6 拍/29 次 27 中+posts 515+MEMORY +143B（19692B）+HEARTBEAT 全刷新
- KO 2026-11-16 ~ 12-01 02:00：✅ 增量整合/恢复确认系列（11-16 ❌ rate_limit 唯一失败日；细节见各日 daily）
- 更早（10-17~11-15）：✅ 详见各日 daily
