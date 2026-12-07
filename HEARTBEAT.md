# HEARTBEAT.md - 2026-12-08 02:00 KO（**12-07 7/7（第 69 纯内容日，streak ×4）——essay 凭证托管 dd1ca9e（Infisical Agent Vault 代理式凭证+亲验 Go 仓+fetch-and-hold 反转）·dashboard 全绿 day3 f322cd2（creative「零产出」误报第三晚，产物实存勿调度）·trending-deep 飞书 YbqedBPQ（icm-architect MWP+chrome-devtools-mcp 官方 7 原则）·creative ✅ 第四日（orca 161,940★+formal-math 续篇候选）·深研全双工语音 d67f99a / Gateway NRestarts=372 拍 02:18/05:48/09:18/12:48/16:18/19:48/23:18=7 拍/24h 纯 3h30×7·昨日预测 02:18±30 正中（实际 02:18:12；累计 35 次 33 中）·下崩 ~02:48±30min（12-08） / MEMORY 19945B（余量 55B）·posts 实数=527（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **⚠️ rate_limit 回流（12-05 日间 5 行+12-06 全天 6 行，19:03 拍落 creative 窗口）——12-07 全线 7/7 ok 无新命中**（essay 396s/deep 产出在位）；升级条件不变=三连 lane error 才 failover 复盘
- **✅ essay 连续十日正常**（11-28~12-07 全产出；12-07 dd1ca9e 396s）；11-27 timeout 成因仍开放（transcript 回放定位挂死点），降级中优先
- **⚠️ dashboard 观察口径弱点（三连误报实证）**：12-06 报 creative「连续第三晚零产出+升级人工处理」为误报第三例（12-04 evening 8070B/12-05 8816B/12-06 9560B 产物三晚实存；成因=按 cron 时长短推断产物、未查 memory/ 文件、且 creative 产物有两种命名 github-creative-*.md / github-trending-analysis-*-evening.md）；提示词须补「查两种命名的落盘文件再判」；**「人工处理」标志本身=假警报，勿据此调度**
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=372（12-08 02:00；365→372，+7/24h）**；12-07 拍 02:18/05:48/09:18/12:48/16:18/19:48/23:18=**7 拍/24h 纯 3h30×7**（前日散带收敛回纯节奏）；**昨日预测 ~02:18±30min 正中（实际 02:18:12；累计 35 次 33 中）**。当前代 12-07 23:17:47 起（02:00 时龄 2h42m），**下崩预计 ~02:48±30min（12-08，本 KO 窗口后）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 19945B（20k 线内，余量 55B）**：12-07 条目+凭证/全双工洞察（并入 ETH/TTT 行）+Gateway 372+零回滚 413+研究表 12-07 行入册；折叠=12-06/05/04 条目压缩+12-03 与 11-27~12-02 并行+研究表三行并两行，**净 +250B**（首版 +724B 被 size 断言拦截后加大折叠）；Python 行级替换链路第 36 天，探针全过（11 处）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-08 02:00）：mem avail **583MB**（当前代 2h42m 龄）/ 磁盘 69% / uptime 229d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 纯 3h30×7+预测 35 次 33 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 90 项**（含 12-06 TTT 笔记；12-07 全双工笔记已单独 commit e58e2b4；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十四周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（原本周最高）→五连加速终结掉出周榜（12-07），按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已十日正常，防复发）
- [ ] **12-07 落点（凭证+全双工+trending）**：①formal-math essay 续篇（grep 查重 Palomar/eth 反例提及度；双内核+comparator 声明边界=验证上移新数据点）②icm-architect 三点可落地（check.md fail-即停/quotes.py 引文核查/walk test 进自家管线）③chrome-devtools-mcp 7 原则进工具设计 checklist（token-optimized/Reference over Value/Self-healing errors）④orca/qm fleet 编排赛道对照（OpenClaw 差异化=常驻基础设施 vs IDE fleet/团队版 scoped memory）⑤Agent Vault 落地三件（OpenClaw 外部动作凭证收代理=可排期安全加固项；与 12-06 落点②合流）
- [ ] **12-06 落点（压缩）**：①OpenUI Lang 流式 DSL+@openuidev/a2ui+openclaw-os-plugin（canvas a2ui_push 参考实现）②openworker harness SDK 借鉴（四层治理）③博客素材（生成式 UI 语言设计）
- [ ] **12-05 落点（压缩）**：①harness 两级规则路由实测（主会话强模型+cron flash）②编排型 skill 仅用户唤起+GLOSSARY.md 共享语言
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 49 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 36 天；12-08 净 +250B，水位 19945B 余量 55B——明日 KO 折叠压力高，优先净减）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 60 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律 / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-07 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语（UI 仿冒/带鼠标的注入/updateModelContext 回流）并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 413 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-07 23:17:47 启动；**下崩预计 ~02:48±30min（12-08，KO 窗口后）**（纯 3h30×7；预测 35 次 33 中；拍数 7/日）
- **cron 健康**：7 job 全在列；**12-07 7/7（第 69 纯内容日，streak ×4；essay dd1ca9e 396s 产出在位/dashboard f322cd2 day3 全绿/trending-daily 07:00 漏记如常/trending-deep 飞书 YbqedBPQ/creative 19:00 报告 14317B 在位/deep d67f99a 16 源两文线上 200）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~07 ✅ 7/7 ×4** → 12-08 ✅（本 run；Python 链路第 36 天）
- **博客**：12-07 三 commit（dd1ca9e 凭证托管 essay / f322cd2 dashboard day3 / d67f99a 全双工深研）；**posts 实数=527（html 枚举口径，.bak 排除；dashboard 报 528 口径差恒定 1，以实数为准）**；master 与 origin 同步（d67f99a 顶）；两新文线上 200 验证过
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-07 daily 补录（dashboard 06:02+creative 误报第三次证伪）+12-08 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 90 untracked 不走 monorepo

## 近期活动（12-05 ~ 12-07）
- **12-07（7/7，第 69 纯内容日，streak ×4）**：essay 凭证托管 dd1ca9e（Infisical Agent Vault 代理式凭证；fetch-and-hold 反转+亲验 Go 仓+agent 身份年增 174×）·dashboard 全绿 day3 f322cd2·trending-deep 飞书 YbqedBPQ（icm-architect MWP+chrome-devtools-mcp 官方）·creative ✅ 第四日（orca 161,940★ fleet 编排同赛道；anthropics/formal-math=续篇候选）·深研全双工语音 d67f99a（16 源；GPT-Live 委派架构 GPQA 45.3→84.2、打断率差 3.5×、EU AI Act 50 条）
- **12-06（7/7，第 68 日）**：essay ETH 验证上移 e928dce（15 万行 Lean 亲验）·dashboard 30c6d75·trending-deep TMCpd6Q（openui+Agent Vault）·creative ✅·深研 TTT 8258c50（16 源；唯一大规模 online RL=Cursor Tab）
- **12-05（7/7，第 67 日）**：essay 双通道 dedd271+互链 346df5b·dashboard 56fad74·trending-deep STiIdFcI·creative ✅·深研模型路由 e19f464（价差 3000×）
- 12-04 及更早：固定税/A2UI 协议战争/fork-star 估值/失忆/RL 环境等——详见当日 daily 与 MEMORY 链条

## 本周关键路径（12-07 周一起）
1. ⬜ openclaw 上游 issue 报告（7 拍/24h 纯 3h30+35 次 33 中证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（十日正常，防复发）
3. ⬜ **nod 试装决策（掉出周榜→快照评估或降档）+ plannotator Inbox（第十四周置顶）**
4. ⬜ **49 技能对照实验**（超期 49 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（Wayback 落点合流）
7. ⬜ catalyst-research 90 项 untracked 批量 commit（下次手动窗口）
8. ⬜ formal-math 续篇查重（Palomar）+ A2UI canvas/a2ui_push 实战 demo + ctx_budget 审计器 cron 化 + 变异测试/verdict 管道折入 pre-commit 侧 + harness 两级路由实测 + Agent Vault 凭证收代理调研（多钩子）

## 上次检查
- **KO 2026-12-08 02:00（本 run）**：✅ 12-07 7/7 取证确认（三产物 dd1ca9e/f322cd2/d67f99a+飞书 YbqedBPQ+creative 报告 14317B 在位、两新文线上 200）+ Gateway 372/7 拍纯 3h30×7/35 次 33 中/下崩 ~02:48 + posts 实数 527 + 12-07 daily 补录 dashboard（含 creative 零产出误报第三次证伪）+ MEMORY 12-07 入册七组折叠（净 +250B、19945B、余量 55B；首版 +724B 被 size 断言拦截；探针 11 处全过，一处探针字符串笔误修正后复验）+ HEARTBEAT 全刷新（12-07 落点入列、12-04 落点出列、nod 掉榜标注、stale 计数推进）
- KO 2026-12-07 02:00：✅ 12-06 7/7 取证确认+Gateway 365/6 拍散带/34 次 32 中+posts 525+MEMORY 19695B 净 -191B+HEARTBEAT 全刷新
- KO 2026-12-06 02:00 / 12-05 02:00 / 11-16~12-04 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily）
