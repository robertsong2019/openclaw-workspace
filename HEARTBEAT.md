# HEARTBEAT.md - 2026-12-12 02:00 KO（**12-11 7/7（第 73 纯内容日，streak ×8）——essay MoE 分层推理 ab9e120（magnitude 三日追踪收口：MoE 每 token ~5% 激活把「装不下」变局部性问题=OS 虚拟内存答卷复用；agent-first 反转=接入清单全 harness 客户从聊天者换成跑 agent 的人；mrig 成本阶梯=验证预算工程化）·dashboard 全绿 day7 ed357d6（rate_limit 连四清，12-10 日志 5 条 429 全为毫秒时间戳假阳性；creative 产出恢复挂起项解除）·trending-deep 飞书 CcVldO…（gpui +948/d=crates.io 0.3.0+workspace 拆 17 crate+Delta ACP forge/locally-uncensored 应用层升维；新方法论=tavily 快照滞后 1-2 天 canonical 必须直连 curl）·creative ✅ 第八日 13509B（ponytail 208k★ 懒惰纪律 skill -53% code 覆盖率 98% vs 68%/cloudflare security-audit-skill 84k★ 企业官方明码 17-51 美元/审计/OpenCLI 33k★ JSON command contract；skill 经济学三级谱系成型）/ Gateway NRestarts=400 拍 04:18/07:48/11:18/14:48/18:18/21:48/01:18(12-12)=7 拍/24h 纯 3h30×7 零离格 ·昨日预测 04:17±30 正中（实际 04:18:13；累计 39 次 37 中）·下崩 ~04:48±30min（12-12）/ MEMORY 11548→13331B（本 KO 净+1783B：12-11 条目+MoE/技能库洞察+研究表 12-11 行；红线 20k 余量 ~6669B）·posts 实数=535（html；dashboard 口径 536 差恒定 1）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 连续四日全清**（12-08 首清→12-11 四清，12-10 日志 5 条 429 全为毫秒时间戳假阳性）；升级条件不变=三连 lane error 才 failover 复盘
- **✅ essay 连续十四日正常**（11-28~12-11 全产出；12-11 334s）；11-27 timeout 成因仍开放（transcript 回放定位挂死点），降级中优先
- **✅ out 计数器口径漂移已恢复**（12-10 dashboard：essay 38.3k/deep 40.3k/KO 46.5k 完整计数，out 对比恢复可用）
- **⚠️ dashboard 观察口径弱点（第 6 晚误报后口径自愈）**：12-11 06:00 ed357d6 首次判对（报「creative 产出恢复 319s ok 11.7KB 落盘 挂起项解除」）；但根因未修（按 cron 时长/out 计数推断产物、未查 memory/ 落盘文件、两种命名 github-creative-*.md / github-trending-analysis-*-evening.md），**提示词修复（「查两种命名的落盘文件再判」）仍未落地，已挂 7 个 KO 窗口**；「人工处理」标志本身可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=400（12-12 02:00；393→400，+7/24h）**；12-11 拍 04:18/07:48/11:18/14:48/18:18/21:48/01:18（12-12）=**7 拍/24h 纯 3h30×7 零离格**；**昨日预测 ~04:17±30min 正中（实际 04:18:13；累计 39 次 37 中）**。当前代 12-12 01:17:47 起（02:00 时龄 42m），**下崩预计 ~04:48±30min（12-12，本 KO 窗口后）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 13331B（红线 20k 余量 ~6669B）**：本 KO 加入 12-11 条目+MoE/技能库洞察+研究表 12-11 行（净 +1783B，折叠后连续两日绿区缓增）；再次触线时复用「归档溢出」方案（当月洞察+3 个月日常条目整体迁出）；Python 行级替换链路第 40 天
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-12 02:00）：mem avail **880MB**（当前代 42m 龄）/ 磁盘 70% / uptime 233d

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 主干 3h30+预测 38 次 36 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 93 项**（含 12-09~12-11 笔记；12-07 全双工笔记已单独 commit e58e2b4；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十八周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-11 落点（MoE+技能库+trending）**：①**magnitude 一键 connect openclaw 试用**（Mac 侧动作，官方集成页实证）+AGENTS.md 四军规（Widest first/Minimal entropy/Correct by construction/Strict upgrade）与 mrig 成本阶梯抄进工程宪法 ②**canonical 榜直连 curl+API 交叉验证入 trending 纪律**（tavily 快照滞后 1-2 天实证：Decepticon 快照 9,202★ vs API 实测 10,633★）③ponytail 懒惰纪律 skill 试装（208k★；39 任务 benchmark：-53% code/覆盖率 98% vs 68%）④cloudflare/security-audit-skill 试装（84k★ 企业官方；小仓审计窗口）⑤gpui hello_world+Delta 观望（DeltaDB vs mission-control 台账）⑥skill 经济学三级谱系（个人方法论→企业官方→创作者合集）=博客候选（需查重）⑦locally-uncensored computer control 红线设计参照
- [ ] **12-10 落点（dLLM+ICM+trending）**：①dLLM 三跟踪（OpenRouter 试用 Mercury 低并发 agent 循环/LLaDA2.2-mini+DiffusionGemma 权重落地/SGLang dLLM 支持）②**icm-architect 落地三件（CONTEXT.md 契约模板+check.md fail-即停+walk test 引入 workspace 验收——连续三源佐证：12-07 落点①/12-09 trending-deep/12-10 essay 全文）**③magnitude 官方一键支持 OpenClaw=本地 Mac 跑本地模型第一候选（Mac 侧动作）④minimax-code 试跑（Bunny 多工作线/SQLite 台账/QuickJS PTC/ACP 与本机栈四要素全共振）⑤laravel/rust durable workflows 内建首例=续篇候选（需查重）⑥cursor 官方 continual-learning 插件=memory-manager 同款（对标信号）
- [ ] **12-09 落点（记忆效用危机+hindsight）**：①amg 官方 run 加 3-5 种子 sweep 报告模式（DejaVuBench 启示：种子方差=审计，跨 run 差异归因才作数）②记忆写入打观察/结论类型标签+supersede-ready 墓碑（STALE 隐式冲突 55.2%+硬删反噬）③跟踪 DejaVuBench 代码发布接入评测矩阵④**hindsight vs amg 对标实验**（12-09 creative 已给罗嵩对照表；先核判分口径再比数字；hindsight 69k★ LongMemEval SOTA+独立复现=直接竞品参照）⑤orca 168k★ 官方 SOUL.md/MEMORY.md 文件式约定=博客候选（需查重）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 53 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 39 天；当前 11548B 余量 ~8.5KB；下次触线复用「归档溢出」方案）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 64 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（12-11 新，懒惰纪律 skill 208k★）** / **cloudflare security-audit-skill（12-11 新，企业官方 84k★）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（12-10 新，四要素共振）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律 / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-10 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（openworker 同款；12-09 essay 四层治理可作蓝本）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（第 6 例后必须落地：查两种命名落盘文件再判）**——已连续六晚假警报，修复项本身连续 6 日未动 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 416 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-12 01:17:47 启动；**下崩预计 ~04:48±30min（12-12，KO 窗口后）**（7 拍/日纯 3h30×7 零离格；预测 39 次 37 中）
- **cron 健康**：7 job 全在列；**12-11 7/7（第 73 纯内容日，streak ×8；essay 334s ab9e120 MoE post/dashboard ed357d6 day7 全绿 rate_limit 连四清/trending-daily 07:00 漏记如常/trending-deep 飞书 CcVldO…（write 后 read 验证 revision 4）/creative 19:00 报告 13509B 在位（第八日）/deep 20:00 ef829c5 技能库 post 线上 200）**；今日 05:00 essay 常规盯梢
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~11 ✅ 7/7 ×8** → 12-12 ✅（本 run；Python 链路第 40 天）
- **博客**：12-11 三 commit（ab9e120 MoE essay/ed357d6 dashboard day7/ef829c5 技能库深研）；**posts 实数=535（html 枚举复核；dashboard 口径 536 差恒定 1）**；master 与 origin 同步（ef829c5 顶）；两新文线上 200 验证过
- **workspace monorepo**：本 KO 提交 MEMORY（11548→13331B）+HEARTBEAT+12-11 daily（四段）+12-12 daily（新）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（gitlink），其 93 untracked 不走 monorepo

## 近期活动（12-09 ~ 12-11）
- **12-11（7/7，第 73 纯内容日，streak ×8）**：essay MoE 分层推理 ab9e120（magnitude 8GB 显存跑 671B=推翻「装不下」判定；VRAM/RAM/SSD 三层+每 token 预取；agent-first 反转=接入清单全 harness 零 chat UI；AGENTS.md 四军规+mrig 成本阶梯）·dashboard 全绿 day7 ed357d6（rate_limit 连四清；creative 产出恢复挂起项解除；OOM day56 7/7 全中网格）·trending-deep 飞书 CcVldO…（gpui +948/d 三线实锤；locally-uncensored 引擎层→应用层升维；tavily 快照滞后 1-2 天新方法论）·creative ✅ 第八日 13509B（ponytail/security-audit-skill/OpenCLI 三新面孔；LangBot 1.9×；hindsight 首次减速=收敛期确认；skill 经济学三级谱系）·深研 agent 技能库 ef829c5（13 源：Voyager→Anthropic 开放标准→市场三段；SkillsBench +16.6pp 均值掩盖方差 SWE+4.5 vs 医疗+51.9；HarmfulSkillBench 4.93% 有害+skill-reading exploit 0.27→0.76；记忆三分类情景/语义/程序自此收口）
- **12-10（7/7，第 72 纯内容日，streak ×7）**：essay ICM 文件夹架构 9653744（icm-architect 10k★ 全榜第一；三原语 Sequence/Shelf/Catalog+CONTEXT.md 契约；十大不变量最值钱三条=入口只路由/check.md fail-即停/Prevent don't compress 单步 8k；walk test 验尸 MEMORY 溢出=「折叠是人工做 ICM 用脚本做的事」；裁决=上下文是有毒资源结构是解毒剂）·dashboard 全绿 day6 05ee286（rate_limit 连三清；MEMORY 红线解除 10496B；out 计数器恢复；creative 误报第 6 晚）·trending-deep 飞书 JDbjdB…（icm-architect +1,709/日+magnitude +1,409★ Rust MoE 分层推理；CONTEXT.md+walk test 可引入；magnitude 官方一键支持 OpenClaw）·creative ✅ 第七日（minimax-code harness 四要素共振/laravel rust durable workflows 首例/hindsight +2,071/d 收敛/hermes 自改进四件套/cursor continual-learning 插件=memory-manager 同款）·深研 dLLM 869d77b（16 源；ParallelBench/RePara 证伪并行强形式；LLaDA2.2 Levenshtein 消融 SWE-bench +8.6 全来自编辑；从头训练→AR 初始化收编史；顺序性从公理降级为预算资源）
- **12-09（7/7，第 71 日）**：essay openworker 治理 d34b3ed（吴恩达 21k★ 亲验 1846 行权限引擎；问责栈四把锁收口；reviewer 三铁律）·dashboard 全绿 day5 3e7eced（rate_limit 连二清；MEMORY 破线🔴🔴→KO 折叠）·trending-deep 飞书 EYZndC…（icm+Decepticon）·creative ✅ 第六日（hindsight LongMemEval SOTA 同基准竞品+orca 168k★ SOUL.md 文件式约定）·深研记忆效用危机 1e2ec16（DejaVuBench 13 源：41 分种子方差/毒便签/硬删反噬）
- 12-08 及更早：formal-math/OTel/凭证托管/全双工/ETH 验证上移/TTT/双通道/模型路由/固定税/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
