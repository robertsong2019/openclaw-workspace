# HEARTBEAT.md - 2026-12-10 02:00 KO（**12-09 7/7（第 71 纯内容日，streak ×6）——essay openworker 治理 d34b3ed（问责栈第四把锁=行动锁收口；四篇弧线完整）·dashboard 全绿 day5 3e7eced（rate_limit 连续第二日零命中）·trending-deep 飞书 EYZndC…（icm-architect+Decepticon；icm walk test 直击 MEMORY 溢出）·creative ✅ 第六日（hindsight LongMemEval SOTA=同基准族竞品/orca 168k★/agent-beacon；晚间产物 9104B 实存，dashboard「零产出」误报第 5 晚=假警报）·深研记忆效用危机 1e2ec16（DejaVuBench 41 分种子方差；记忆五部曲第五锁=复盘锁）/ Gateway NRestarts=386 拍 03:18/06:48/10:18/13:48/17:18/20:48/00:18(12-10)=7 拍/24h 纯 3h30×7 零离格 ·昨日预测 03:18±30 正中（实际 03:18:14；累计 37 次 35 中）·下崩 ~03:48±30min（12-10）/ **MEMORY 10496B（本 KO 溢出折叠：20345→10496，10~11 月洞察 34 条归档 memory/archive-insights-2026-10-11.md）**·posts 实数=531（html；dashboard 口径差恒定 1）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 连续两日全清**（12-08 首清、12-09 连续第二日零命中）；升级条件不变=三连 lane error 才 failover 复盘
- **✅ essay 连续十二日正常**（11-28~12-09 全产出；12-09 293s）；11-27 timeout 成因仍开放（transcript 回放定位挂死点），降级中优先
- **⚠️ dashboard 观察口径弱点（第 5 晚误报实证）**：12-09 06:00 3e7eced 报 creative「连续第五晚零产出且 256→434s 连续第三晚变慢」为误报第 5 例（12-04~08 五晚产物全实存，12-09 晚产物 9104B 亦在位；成因=按 cron 时长/out 计数推断产物、未查 memory/ 落盘文件、creative 产物有两种命名 github-creative-*.md / github-trending-analysis-*-evening.md）；**提示词修复（「查两种命名的落盘文件再判」）仍未落地，已挂 5 例**；「人工处理」标志本身=假警报，勿据此调度。另 12-09 dashboard 新观察「essay/deep-exp out 0.2k 计数器漂移」＝同族口径问题，本轮 out 对比不可靠
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=386（12-10 02:00；379→386，+7/24h）**；12-09 拍 03:18/06:48/10:18/13:48/17:18/20:48/00:18（12-10）=**7 拍/24h 纯 3h30×7 零离格**；**昨日预测 ~03:18±30min 正中（实际 03:18:14；累计 37 次 35 中）**。当前代 12-10 00:17:47 起（02:00 时龄 1h42m），**下崩预计 ~03:48±30min（12-10，本 KO 窗口后）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ MEMORY.md 10496B（本 KO 溢出折叠落地）**：12-09 dashboard 连续第二日报🔴🔴（20345B 破 20k 线）后执行结构性方案——10~11 月洞察 34 条整体归档至 memory/archive-insights-2026-10-11.md（10982B 逐字保全）+12-03~12-08 日常条目压缩合并+研究表更新，20345→10496B（净 -9849B，余量 9.5KB≈3 周）；Python 行级替换链路第 38 天（首版一锚点断言拦截前缀缺 `-` 后修正，未污染）；insights 段现为「12 月新增洞察」+归档指针双引用（正文+索引表）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-10 02:00）：mem avail **826MB**（当前代 1h42m 龄）/ 磁盘 70% / uptime 231d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 主干 3h30+预测 37 次 35 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 92 项**（含 12-09 效用危机笔记；12-07 全双工笔记已单独 commit e58e2b4；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十六周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点；已十二日正常，防复发）
- [ ] **12-09 落点（记忆效用危机+hindsight）**：①amg 官方 run 加 3-5 种子 sweep 报告模式（DejaVuBench 启示：种子方差=审计，跨 run 差异归因才作数）②记忆写入打观察/结论类型标签+supersede-ready 墓碑（STALE 隐式冲突 55.2%+硬删反噬）③跟踪 DejaVuBench 代码发布接入评测矩阵④**hindsight vs amg 对标实验**（12-09 creative 已给罗嵩对照表；先核判分口径再比数字；hindsight 45.3k★ LongMemEval SOTA+独立复现=直接竞品参照）⑤orca 168k★ 官方 SOUL.md/MEMORY.md 文件式约定=博客候选（需查重）
- [ ] **12-08 落点（OTel+trending）**：①OTel 三件落地（自家 cron 管线 span 思路，traces≠evals 警示；钉版本三查；接 Claude Code OTel 输出做 agent 行为账本）②Infisical 33,277★ weekly 与 agent-vault essay 共振=续篇候选（换「AI Agents 文档/生态」角度，需查重）③creative 主线「确定性边界」三层=博客素材候选④chrome-devtools-mcp 7 原则进工具设计 checklist⑤magnitude 内存分层×Strata 硬件切片=整合层两轴全景素材
- [ ] **12-07 落点（压缩）**：①icm-architect 三点可落地（check.md fail-即停/quotes.py 引文核查/walk test 进自家管线——12-09 trending-deep 二次佐证：icm walk test 直击 MEMORY 溢出）②orca/qm fleet 编排赛道对照（OpenClaw 差异化=常驻基础设施 vs IDE fleet）③Agent Vault 落地三件（与 12-08 落点②合流）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 51 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 38 天；本 KO 溢出折叠后水位 10496B 余量 9.5KB；下次触线直接复制本次「归档溢出」方案：当月洞察+3 个月日常条目整体迁出）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 62 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律 / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-09 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（openworker 同款；12-09 essay 四层治理可作蓝本）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（第 5 例后必须落地：查两种命名落盘文件再判）**——已连续五晚假警报，修复项本身连续 5 日未动 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 415 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-10 00:17:47 启动；**下崩预计 ~03:48±30min（12-10，KO 窗口后）**（7 拍/日纯 3h30×7 零离格；预测 37 次 35 中）
- **cron 健康**：7 job 全在列；**12-09 7/7（第 71 纯内容日，streak ×6；essay d34b3ed 293s/dashboard 3e7eced day5 全绿 rate_limit 连二清/trending-daily 07:00 漏记如常/trending-deep 飞书 EYZndC…（write 151 blocks+read 验证 152）/creative 19:00 报告 9104B 在位/deep 1e2ec16 产出记忆效用 post 线上 200）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~09 ✅ 7/7 ×6** → 12-10 ✅（本 run；Python 链路第 38 天）
- **博客**：12-09 三 commit（d34b3ed openworker 治理 essay / 3e7eced dashboard day5 / 1e2ec16 记忆效用危机深研）；**posts 实数=531（html 枚举复核；dashboard 口径 532 差恒定 1）**；master 与 origin 同步（1e2ec16 顶）；两新文线上 200 验证过（d34b3ed/1e2ec16）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+12-09 daily（essay/trending-deep/creative/deep 四段待入库——dashboard 段已被 f11daa1 提交）+12-10 daily 新建+归档文件 memory/archive-insights-2026-10-11.md 入库；catalyst-research 为独立 .git（gitlink），其 92 untracked 不走 monorepo

## 近期活动（12-07 ~ 12-09）
- **12-09（7/7，第 71 纯内容日，streak ×6）**：essay openworker 治理 d34b3ed（吴恩达 21k★ 亲验 1846 行权限引擎；问责栈四把锁收口=凭证/OTel/formal-math/治理；reviewer 三铁律）·dashboard 全绿 day5 3e7eced（rate_limit 连二清；MEMORY 破线🔴🔴→本 KO 折叠；creative 误报第 5 晚）·trending-deep 飞书 EYZndC…（icm-architect+1,709/日 全榜第一+Decepticon 自治红队；icm walk test 直击 MEMORY 溢出；主题「上下文纪律即架构」）·creative ✅ 第六日（hindsight LongMemEval SOTA 同基准竞品+agent-beacon 跨 harness 会话捕获+orca 168k★ SOUL.md 文件式约定+context-mode；主题「agent 记忆层三线会战」）·深研记忆效用危机 1e2ec16（DejaVuBench 13 源：41 分种子方差/0-98-100 三种子/毒便签路径依赖/硬删反噬/自报基准无人重跑；与 12-01 失忆篇=记忆五部曲）
- **12-08（7/7，第 70 日）**：essay formal-math 注册表 6e934a8（zeta23 黄金样本+五道闸）·dashboard 全绿 day4 c1d2b65（rate_limit 首清）·trending-deep 飞书 YLo6dtVG（OpenCLI session-lease+openui DSL 省 52.8%）·creative ✅（openworker/magnitude/Decepticon；主线「确定性边界」三层）·深研 OTel GenAI faa3916（16 源；gen_ai span 树/问责栈三件套）
- **12-07（7/7，第 69 日）**：essay 凭证托管 dd1ca9e（Infisical Agent Vault；fetch-and-hold 反转）·trending-deep 飞书 YbqedBPQ（icm-architect+chrome-devtools-mcp 官方）·深研全双工语音 d67f99a（GPT-Live 委派架构/打断率差 3.5×）
- 12-06 及更早：ETH 验证上移/TTT/双通道/模型路由/固定税/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条

## 本周关键路径（12-07 周一起）
1. ⬜ openclaw 上游 issue 报告（7 拍/24h 纯 3h30+37 次 35 中证据链完整）
2. ⬜ essay 11-27 timeout 根因回放（十二日正常，防复发）
3. ⬜ **dashboard creative 误报提示词修复（第 5 例；查两种命名落盘文件再判）**
4. ⬜ **hindsight vs amg 对标启动（12-09 落点④：先核判分口径）**
5. ⬜ **nod 试装决策 + plannotator Inbox（第十六周置顶）**
6. ⬜ **49 技能对照实验**（超期 51 天 ⚠️）
7. ⬜ README/publish 四项目 — BLOCKED on human
8. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ amg 种子 sweep 报告模式（12-09 落点①）
9. ⬜ catalyst-research 92 项 untracked 批量 commit（下次手动窗口）
10. ⬜ 12-08/12-09 落点（OTel 三件/Infisical 续篇查重/种子 sweep/墓碑标签/DejaVuBench 跟踪）

## 上次检查
- **KO 2026-12-10 02:00（本 run）**：✅ 12-09 7/7 取证确认（三 commit d34b3ed/3e7eced/1e2ec16+飞书 EYZndC…+creative 报告 9104B 在位+两新文线上 200）+ Gateway 386/7 拍纯 3h30×7 零离格/37 次 35 中/下崩 ~03:48 + posts 实数 531 复核 + **MEMORY 溢出折叠落地（20345→10496B：10~11 月洞察 34 条归档 archive-insights-2026-10-11.md+日常条目压缩；锚点断言拦截一次后通过）** + HEARTBEAT 全刷新（12-09 落点入列、12-06 落点出列、stale 计数推进 51 天/第十六周/62 天、误报第 5 例记录、溢出方案已执行转正）
- KO 2026-12-09 02:00：✅ 12-08 7/7 取证确认+Gateway 379/7 拍/36 次 34 中+posts 529+MEMORY 净 +400B（20345B 破线预警）+HEARTBEAT 全刷新
- KO 2026-12-08 02:00 / 12-07 02:00 / 12-06 02:00 / 11-16~12-05 / 10-17~11-15：✅ 增量整合/恢复确认系列（细节见各日 daily）
