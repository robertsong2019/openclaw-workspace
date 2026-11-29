# HEARTBEAT.md - 2026-11-30 02:00 KO（**11-29 7/7 全绿 ×2 streak（第 61 纯内容日）/ essay 335s·dashboard day2·trending-deep 飞书 B8D4·creative 首改创新点分析·深研 CoT 忠实性 5252953 / Gateway NRestarts=320 拍 02:18/06:35/09:48/13:48/17:48/21:18/01:18=7 拍/23h·02:18 预测正中·累计 27 次 26 中 / MEMORY 19786B（净减 -132）余量 214B / posts 实数=511（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（11-29 起变体=GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ essay 保持自愈**（11-28 376s → 11-29 335s，两日稳定）；**11-27 timeout 成因仍开放**（transcript 回放定位挂死点），降级中优先
- **✅ rate_limit 事故保持关闭**（11-15~16 窗口；11-24 429 fallback 兜住后未复发）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=320（11-30 02:00；313→320，+7/24h）**；11-29 拍 02:18/06:35/09:48/13:48/17:48/21:18+11-30 01:18=**7 拍/23h**；间隔 3h13~4h17、相位混合（:18/:35/:48 交错，日翻转模型已证伪；不变量≈间隔 3.5~4h、6~7 拍/日）；**02:18 预测正中（实际 02:18:13；累计 27 次 26 中）**。当前代 11-30 01:17:46 起，**下崩预计 ~04:55±30min（11-30；4h 备选 05:20、3.5h 备选 04:45）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19786B**（20k 线内，余量 214B）：本 run **净减 -132B**（11-29 新行/CoT 洞察/研究行/Gateway 320 + 六代折叠+归档索引压缩找平；预览净 +250 实测折叠超额达成）。Python 行级替换链路第二十八天，探针全过（新增 7 标记在位、6 旧标记清零）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（11-30 02:00）：mem avail **841MB**（当前代 42min 龄）/ 磁盘 69% / uptime 221d / load 0.23

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/23h+间隔 3h13~4h17 拓宽+预测 27 次 26 中；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 84 项**（+11-29 CoT 忠实性笔记；上次 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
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
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 405 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 11-30 01:17:46 启动；**下崩预计 ~04:55±30min（备选 05:20/04:45）**（不变量 3.5~4h 间隔、6~7 拍/日；预测 27 次 26 中）
- **cron 健康**：7 job 全在列；**11-29 7/7 全绿（essay 335s / dashboard 191s 级 / trending-daily / trending-deep / creative 首次变体 / deep 400s 级；daily 原漏记 05:00/06:00/07:00 三段已补录）**；consecutiveErrors 全 0
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28 ✅ 7/7 → 11-29 ✅ 7/7 → **11-30 ✅（本 run；Python 链路第二十八天）**
- **博客**：11-29 三 commit（e8c224b 发版开关 essay / 0f1f693 dashboard day2 / 5252953 CoT 忠实性博文）；**posts 实数=511（html 枚举口径，.bak 排除；dashboard 报 512 口径差 1，以实数为准）**；master 与 origin 同步
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+11-29 daily（05:00/06:00/07:00 三段补录）；catalyst-research 为独立 .git（gitlink），其 84 untracked 不走 monorepo

## 近期活动（11-28 ~ 11-29）
- **11-29（7/7 ×2，第 61 纯内容日 ✅）**：essay 335s 发版开关 e8c224b（obsidian-skills vs univer 发版节奏实证）·dashboard 全绿 day2 0f1f693·trending-deep 飞书 B8D4（BugHunter 27.3k★/CLI-Anything；trending 前排 SKILL.md 生态包场）·creative 首改创新点分析（plannotator 监督层/nod 消费级竞品；已飞书推送罗嵩）·深研 CoT 忠实性 5252953（思考-答案裂缝 87.5/28.6%；博客 512 篇选题防撞通过）
- **11-28（7/7 ×1，第 60 日恢复）**：essay 376s 自愈+补发 aabaa49·dashboard 全绿 03e65f0·trending-deep 飞书 Froqd（Alexandria/TLS 指纹）·creative（obsidian-skills 发版开关）·深研世界模型 17ff0ee
- 11-27 及更早：essay timeout 6/7、RL 环境深研 09024f8 等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（置顶；7 拍/23h 新料+27 次 26 中）
2. ⬜ essay 11-27 timeout 根因回放（两日自愈，防复发）
3. ⬜ **plannotator Inbox 试装**（连续第七周置顶）+ CLI-Hub 消费端
4. ⬜ **49 技能对照实验**（超期 42 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线 + egress 清单
7. ⬜ catalyst-research 84 项 untracked 批量 commit（下次手动窗口）
8. ✅ MEMORY.md 净减达成（19918→19786B，-132B，余量 214B）

## 上次检查
- **KO 2026-11-30 02:00（本 run）**：✅ 11-29 7/7 确认（cron list 取证；daily 漏记 05:00/06:00/07:00 三段→补录）+ Gateway 320/7 拍 23h/02:18 预测正中（27 次 26 中）/下崩 ~04:55 + posts 实数 511（vs dashboard 512 口径差标注）+ MEMORY 净减 -132B（探针全过）+ HEARTBEAT 全刷新
- KO 2026-11-29 02:00：✅ 11-28 7/7 恢复确认+Gateway 313/日翻转证伪+03:48 预测正中+posts 509+MEMORY +314B（三代折叠）
- KO 2026-11-28 02:00：✅ essay 补发兑现+log _t=UTC 口径钉死+posts 507+MEMORY 净 +12B
- KO 2026-11-27 / 11-26 / 11-25 / 11-24 02:00：✅ posts 口径三次修正/净蒸馏/增量整合/恢复确认
- KO 2026-11-23 ~ 11-17 02:00：✅ 增量整合/事故关闭/恢复确认系列
- **KO 2026-11-16 02:00：❌ rate_limit（68.9s 后失败，无产物）**
- 更早（10-17~11-15）：✅ 详见各日 daily
