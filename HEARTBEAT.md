# HEARTBEAT.md - 2026-12-07 02:00 KO（**12-06 7/7（第 68 纯内容日，streak ×3）——essay ETH 验证上移 e928dce（Claude 署名 15 万行 Lean 亲验）·dashboard day2 全绿 30c6d75（rate_limit 回流 5 行+creative 无产物误报已证伪）·trending-deep 飞书 TMCpd6Q（openui+infisical Agent Vault）·creative ✅ 连续三日（openworker 21k⭐）·深研 TTT 8258c50 / Gateway NRestarts=365 拍 05:36/08:48/12:18/15:48/19:33/22:48=6 拍/24h 散带 3h12~3h48·昨日预测 05:18±30 正中（实际 05:36；累计 34 次 32 中）·下崩 ~02:18±30min（本 KO 窗口内） / MEMORY 19695B（净 -191B）·余量 305B / posts 实数=525（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **⚠️ rate_limit 回流（12-05 日间 5 行，打破两日零命中；20:09 拍落 deep-exp 窗口与其 740s 变慢吻合）**——但 12-06 全线 7/7 ok（creative 180s 产出在位）；升级条件不变=三连 lane error 才 failover 复盘
- **✅ essay 连续九日正常**（12-01~06 全产出；12-06 e928dce 344s）；11-27 timeout 成因仍开放（transcript 回放定位挂死点），降级中优先
- **dashboard 观察口径弱点（12-07 KO 证伪）**：12-06 报「creative 12-05 100s 无产物落盘」为误报（报告实存 github-creative-2026-12-05.md 8816B / 12-06 9560B）；成因=按 cron 时长短推断产物、未查 memory/ 文件；提示词可补「查 memory/github-creative-*.md 再判」
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=365（12-07 02:00；359→365，+6/24h）**；12-06 拍 05:36/08:48/12:18/15:48/19:33/22:48=**6 拍/24h**（**间隔 3h12~3h48 散带，纯 3h30 节奏松动——昨「纯 3h30×6」是窗口巧合**）；**昨日预测 ~05:18±30min 正中（实际 05:36；累计 34 次 32 中）**。当前代 12-06 22:47:46 起（02:00 时龄 1h12m），**下崩预计 ~02:18±30min（12-07，恰在本 KO 运行窗口）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19695B（20k 线内，余量 305B 恢复）**：12-06 条目+ETH/TTT 洞察+Gateway 365+零回滚 412+研究表 12-06 行入册；折叠=12-05/04/03 条目压缩+验证瓶颈/双通道两行并一行+11-27/28/A2UI/多智能体修剪+研究表两行并一行，**净 -191B**；Python 行级替换链路第 35 天，探针全过
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-07 02:00）：mem avail **534MB**（当前代 1h12m 龄）/ 磁盘 69% / uptime 228d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；6 拍/24h+预测 34 次 32 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 90 项**（含 12-06 TTT 笔记；12-04 验证瓶颈笔记已单独 commit 4401018；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十三周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装本周优先级最高**（五连加速 6,672★ f/s 0.143 顶档；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已九日正常，防复发）
- [ ] **12-06 落点（ETH+TTT+trending-deep）**：①Agent Vault 代理式凭证=「谁给 agent 发钱包」安全姊妹篇（OpenClaw 外部动作凭证收代理=可排期安全加固项）②OpenUI Lang 流式 DSL+@openuidev/a2ui+openclaw-os-plugin（canvas a2ui_push 参考实现）③博客素材两条（生成式 UI 语言设计/agent 凭证托管范式反转）④openworker harness SDK 借鉴（吴恩达背书，四层治理）
- [ ] **12-05 落点（双通道+路由）**：①harness 两级规则路由实测（主会话强模型+cron flash）②「谁给 agent 发钱包」（与 Agent Vault 合流）③编排型 skill 仅用户唤起+GLOSSARY.md 共享语言
- [ ] **12-04 落点（验证瓶颈+固定税）**：①ctx_budget 审计器 cron 化（KO 开头即跑）②TOOLS.md 规则降级触发式加载实验 ③变异测试思想进自家 pre-commit ④verdict 数据管道=轨迹飞轮缺口
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 48 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 35 天；12-07 净 -191B，水位 19695B 余量 305B）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 59 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（🔴 本周）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / BugHunter 试装三件套 / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律 / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-06 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语（UI 仿冒/带鼠标的注入/updateModelContext 回流）并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 412 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-06 22:47:46 启动；**下崩预计 ~02:18±30min（12-07，KO 窗口内）**（散带 3h12~3h48；预测 34 次 32 中；拍数 6/日）
- **cron 健康**：7 job 全在列；**12-06 7/7（第 68 纯内容日，streak ×3；essay e928dce 344s / dashboard day2 全绿 30c6d75 / trending-daily 07:00 漏记如常 / trending-deep 飞书 TMCpd6Q / creative 180s 报告在位 / deep 338s 8258c50）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ 12-04~06 ✅ 7/7 ×3 → **12-07 ✅（本 run；Python 链路第 35 天）**
- **博客**：12-06 三 commit（e928dce ETH essay / 30c6d75 dashboard day2 / 8258c50 TTT 深研）；**posts 实数=525（html 枚举口径，.bak 排除；dashboard 报 526 口径差恒定 1，以实数为准）**；master 与 origin 同步（8258c50 顶）；两新文线上 200 验证过
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-06 daily 补录（dashboard 06:00+creative 误报证伪+trending-daily 段）+12-07 daily 新建（TOOLS.md gitignored=本地维护，本日无新坑）；catalyst-research 为独立 .git（gitlink），其 90 untracked 不走 monorepo

## 近期活动（12-04 ~ 12-06）
- **12-06（7/7，第 68 纯内容日，streak ×3）**：essay ETH 验证上移 e928dce（Claude 署名 15 万行 Lean 亲验+CI 双内核+验证上移定律）·dashboard day2 全绿 30c6d75·trending-deep 飞书 TMCpd6Q（openui 流式 DSL+infisical Agent Vault）·creative ✅（openworker 21k⭐ harness 最强背书）·深研 TTT 8258c50（16 源；注意力≡一步 GD、KV cache 经济驱动、MEMORY.md=快权重）
- **12-05（7/7，第 67 日）**：essay 双通道 dedd271+互链修复 346df5b·dashboard 56fad74·trending-deep STiIdFcI·creative ✅·深研模型路由 e19f464（价差 3000×）
- **12-04（7/7，第 66 日）**：essay 固定税 de2cab9·dashboard 6cfec8d·trending-deep TZz4dPXG·creative 重试成功·深研验证瓶颈 36a80b6
- 12-03 及更早：A2UI 协议战争/fork-star 估值/失忆/RL 环境等——详见当日 daily 与 MEMORY 链条

## 本周关键路径（12-07 周一起）
1. ⬜ openclaw 上游 issue 报告（6 拍/24h+34 次 32 中证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（九日正常，防复发）
3. ⬜ **nod 试装（本周最高）+ plannotator Inbox（第十三周置顶）**
4. ⬜ **49 技能对照实验**（超期 48 天 ⚠️）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线（Wayback 落点合流）
7. ⬜ catalyst-research 90 项 untracked 批量 commit（下次手动窗口）
8. ⬜ A2UI canvas/a2ui_push 实战 demo + ctx_budget 审计器 cron 化 + harness 两级路由实测 + Agent Vault 凭证收代理调研（四钩子）

## 上次检查
- **KO 2026-12-07 02:00（本 run）**：✅ 12-06 7/7 取证确认（三产物 e928dce/30c6d75/8258c50+TMCpd6Q 飞书+creative 报告 9560B 在位、两新文线上 200）+ Gateway 365/6 拍散带/34 次 32 中/下崩 ~02:18 + posts 实数 525 + 12-06 daily 补录 dashboard（含 creative 无产物误报证伪）+trending-daily 两段 + MEMORY 12-06 入册七组折叠（净 -191B、19695B、余量 305B；探针字符串笔误一次修正后全过）+ HEARTBEAT 全刷新（12-06 落点入列、12-03 落点折叠出列、stale 计数推进）
- KO 2026-12-06 02:00：✅ 12-05 7/7 取证确认+Gateway 359/7 拍纯 3h30/33 次 31 中+posts 523+MEMORY 19886B（首版 size 断言拦截后加大折叠）+HEARTBEAT 全刷新
- KO 2026-12-05 02:00 / 12-04 02:00 / 11-16~12-03 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily）
