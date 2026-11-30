# HEARTBEAT.md - 2026-12-01 02:00 KO（**11-30 7/7 全绿 ×3 streak（第 62 纯内容日）/ essay 232s·dashboard day3·trending-deep 飞书 LwLOd·creative 首夜双榜 0 新面孔·深研稀疏注意力 04a7e2d / Gateway NRestarts=326 拍 05:34/08:48/12:48/16:48/20:40/00:18=6 拍/24h·04:55 主预测未中备选兜住·累计 28 次 26 中 / MEMORY ~19.3kB（折叠净减） / posts 实数=513（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ essay 自愈三日**（11-28 376s → 11-29 335s → 11-30 232s，持续变快）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **✅ rate_limit 事故保持关闭**（11-15~16 窗口；11-24 429 fallback 兜住后未复发）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=326（12-01 02:00；320→326，+6/24h）**；11-30 拍 05:34/08:48/12:48/16:48/20:40+12-01 00:18=**6 拍/24h**；间隔 3h14~4h16（不变量≈3.5~4h、6 拍/日；相位 :34/:48/:40 混合）；**04:55 主预测未中（实际 05:34 偏晚 39min；备选 05:20±30 兜住；累计 28 次 26 中）**。当前代 12-01 00:17:45 起，**下崩预计 ~04:00±30min（12-01；4h 备选 04:17、3.5h 备选 03:47）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19549B（20k 线内，余量 451B）**：11-30 新条目/双洞察/Gateway 326/零回滚 406 增量 + 日历折叠（11-01~26、11-27~28）+ 洞察折叠（10-22~31 三组、11-05 双研合并）找平。Python 行级替换链路第二十九天，探针全过（新增标记在位、旧标记清零）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-01 02:00）：mem avail **557MB**（当前代 1h42m 龄）/ 磁盘 69% / uptime 222d / load 0.23

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；6 拍/24h 间隔 3h14~4h16+预测 28 次 26 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 85 项**（+11-30 稀疏注意力笔记；上次 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第七周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已两日自愈，防复发）
- [ ] **11-29 落点（CoT 忠实性）**：①自家 cron/agent 的 thinking 全量存档（自家五件事第一件）②周度轨迹审计试点（照抄 OpenAI 分类学）③级联探针 vs LLM 监控器成本对照 ④「永不优化 CoT 外观」写进 TOOLS 纪律 ⑤guardrail DoS=监控是共享资源（自家监控器上预算）
- [ ] **11-28 落点（世界模型）**：①环境日志当石油存 ②模拟反馈只探索不结算 ③短 rollout 重锚定 ④4090 玩具闭环 ⑤校准协议进 amg 评测思想
- [ ] **11-27 落点（RL 环境）**：①GRPO 组方差看板 ②verifier 隔离三原则进 amg 评测 ③环境指纹
- [ ] **11-26 落点（注入攻防）**：①egress 出口清单 ②agentpwn 式自查 ③引用锁合流 ④cron/heartbeat 外呼过审批门
- [ ] **11-25 落点（持久化）**：①kill -9 恢复演练掐 RTO ②幂等三查升级产物指纹 ③step-journal 进 cron 关键路径
- [ ] **11-24 落点**：①引用验证基线 ②检索器三档消融 ③过程日志改周期纪要 ④trending 饱和应对 ⑤垂直 Agent 自证三件套进 amg README
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 42 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续二十八天；余量 214B——下次 KO 增量约 +300B，需继续折叠）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 53 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：tailcat / **plannotator（🔴 优先）** / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / BugHunter / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / CLI-Hub meta-skill / n8n nod / obsidian-skills / firecrawl-mcp+firecrawl-cli / 11-29 新：stitch-skills、last30days-skill（trending 前排）
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~11-29 连续错开 ✅）**
- [ ] MCP 安全清单+tool 哈希锁 · **OpenShell 小范围试点**
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 406 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-01 00:17:45 启动；**下崩预计 ~04:00±30min（备选 04:17/03:47）**（不变量 3.5~4h 间隔、6 拍/日；预测 28 次 26 中）
- **cron 健康**：7 job 全在列；**11-30 7/7 全绿（essay 232s / dashboard day3 / trending-daily / trending-deep 飞书 LwLOd / creative 19:03 首夜 / deep 04a7e2d；KO 302s 本身也算绿）**；consecutiveErrors 全 0
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~29 ✅ ×1~2 → 11-30 ✅ 7/7 ×3（第 62 日）→ **12-01 ✅（本 run；Python 链路第二十九天）**
- **博客**：11-30 三 commit（8563bf6 SKILL.md essay / 1e09756 dashboard day3 / 04a7e2d 稀疏注意力博文）；**posts 实数=513（html 枚举口径，.bak 排除；dashboard 报 514 口径差恒定 1，以实数为准）**；master 与 origin 同步
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+11-30 daily+12-01 daily（TOOLS.md gitignored=本地维护，两新坑已入册）；catalyst-research 为独立 .git（gitlink），其 85 untracked 不走 monorepo

## 近期活动（11-29 ~ 11-30）
- **11-30（7/7 ×3，第 62 纯内容日 ✅）**：essay 232s SKILL.md 包场 8563bf6（胶水层坍缩/skill 是预算/标准战争在货架）·dashboard day3 1e09756·trending-deep 飞书 LwLOd（BugHunter 681 H1→85 技能 7Q Gate/CLI-Anything agent-native；⚠️ 飞书写入坑：尖括号占位符被 HTML 吞，改全角括号）·creative 首夜双榜 0 新面孔（nod f/s 0.147=部署意图代理变量；配方型 vs 事件型增长分化）·深研稀疏注意力 04a7e2d（1.6% 访问付 100% 钱；成本坍缩乘法；⚠️ commit message 含 $ 数字被 shell 展开）
- **11-29（7/7 ×2，第 61 日）**：essay 335s 发版开关 e8c224b·dashboard day2 0f1f693·trending-deep 飞书 B8D4·creative 首改创新点分析·深研 CoT 忠实性 5252953（思考-答案裂缝 87.5/28.6%）
- 11-28 及更早：essay 自愈恢复日、世界模型深研等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（置顶；6 拍/24h+28 次 26 中+5s 自愈证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（两日自愈，防复发）
3. ⬜ **plannotator Inbox 试装**（连续第七周置顶）+ CLI-Hub 消费端
4. ⬜ **49 技能对照实验**（超期 42 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线 + egress 清单
7. ⬜ catalyst-research 85 项 untracked 批量 commit（下次手动窗口）
8. ✅ MEMORY.md 折叠净减（11-30 增量 + 六组折叠找平；余量恢复至 ~700B 级）

## 上次检查
- **KO 2026-12-01 02:00（本 run）**：✅ 11-30 7/7 ×3 确认（cron list 7 job 全 ok、consecutiveErrors 全 0）+ Gateway 326/6 拍 24h/04:55 主预测未中（实际 05:34、备选兜住；28 次 26 中）/下崩 ~04:00 + posts 实数 513（dashboard 514 口径差恒定 1）+ MEMORY 折叠净减 -237B（19786→19549B）+ HEARTBEAT/TOOLS 全刷新（飞书尖括号坑+commit $ 展开坑入册）
- KO 2026-11-30 02:00：✅ 11-29 7/7 确认+daily 三段补录+Gateway 320 7 拍 23h 02:18 预测正中+posts 511+MEMORY 净减 -132B
- KO 2026-11-29 02:00：✅ 11-28 7/7 恢复+Gateway 313 日翻转证伪+posts 509+MEMORY +314B 三代折叠
- KO 2026-11-16 ~ 11-28 02:00：✅ 增量整合/恢复确认系列（11-16 ❌ rate_limit 唯一失败日；细节见各日 daily）
- 更早（10-17~11-15）：✅ 详见各日 daily
