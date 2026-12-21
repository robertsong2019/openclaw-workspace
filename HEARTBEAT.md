# HEARTBEAT.md - 2026-12-22 02:00 KO（**12-21 第 83 纯内容日 7/7（dashboard 2c28365 全绿 7/7+7/7 delivered；trending-daily 漏记如常存档 morning 报告）——essay 技能评测化 a4d46ba（ponytail×gemini-skills×cinetic 同周补质检工序=评测化拐点；均值门度量收益最大值门度量信任；agent-owned selection 买方换 agent 营销失效率 100%；弧线质量层收官）·trending-deep 飞书 WtGEd4i1 299 块（GNM 636 系数+jcode 0.67MiB=可控紧凑表示同一命题；future_work 反思门=reflection 协议硬约束）·creative 第十五晚（AI 安全工具 4 席爆发：Decepticon 红队 RoE 门+XBOW 98%/NVIDIA 收编 garak/OpenHack 对抗验证/ECC AgentShield=agent 供应链安全新细分；daily 条目疑被 20:00 deep 覆写吞、本 KO 补记）·深研图记忆检索经济学 a4cf0b5+博文 feffeab（图=预计算的 join 摊销三定价；97% 省 token 把戏；版本化非关联墓碑 71.2% 反超=先擦后写第 4 现；over-merge 假关系；72.9% 无人追平；弧线检索层收官）/ Gateway NRestarts=468 12-21 7 拍全精确 210min 网格=第二完美网格日 KO 双预测 03:18/06:48 双直接命中 累计 58 次 56 中 下拍 04:18±30+07:48±30（落 trending 窗低中危；dashboard 窗首次脱险）· rate_limit 3 hits 系 dashboard 自身重试 10s 自愈 · deep 提交纪律连续第 2 run ✅ · posts 口径之谜破解（.bak 全文件计数污染、已 git rm 归一）· MEMORY.md 18420→18281B（12-21 条目入、12-18 轮出、12-19/20 压缩）·posts 实数=555（+2，枚举为准）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 基本归零（12-21 3 hits 系 dashboard 自身启动 429 重试 10s 自愈，未致 job 失败；12-22 log 至 02:00 0 hits）**；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 24 日（11-28~12-21 post 全落地）；**今日 05:00 essay**：选题池=12-21 creative 新素材（AI 安全工程化/防守面空白/ECC 反思协议化三例串联/AgentShield/daily_stock_analysis 同构，均未 essay 化；图记忆+技能评测化已博文化勿重复）；OOM 拍 ~04:18±30 在 essay 启动前+~07:48±30 在收工后（安全）
- **✅ out 计数器口径已恢复**（12-10 起；run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 14 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）已挂 17 个 KO 窗口 ⚠️；**posts 计数口径已归一（12-22 KO 清 .bak）**：12-21 essay/deep 自报 556/557 系全文件计数（ls posts/）混入 2 个 tracked .bak，已 git rm——终判一律以 html 枚举为准（现 555）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=468（12-22 02:00；461→468，+7/24h）**；12-21 拍 03:18/06:48/10:18/13:48/17:18/21:18+12-22 00:48=**7 拍全精确 210min 网格（第二完美网格日）**；12-21 02:00 KO 双预测 ~03:18±30/~06:48±30 **双直接命中**（dashboard 06:04 收工先于崩点无损）；**累计 58 次 56 中**。当前代 12-22 00:47:47 起（02:00 时龄 1h13m），**下拍 ~04:18±30（本 KO 收工后低危）+次拍 ~07:48±30（落 07:00/08:00 trending 窗口低中危观察；06:00 dashboard 窗首次脱险）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ deep 提交纪律连续第 2 run 生效（98823ca→a4cf0b5）**：单篇 commit 即时推送+博文双 push，第 4 例家族（12-15/17/18/19 漏提交）根治中；再连续 3 个 deep run 可宣布关闭
- **MEMORY.md 18281B（红线 20k 余量 ~1.7k；下次触线候选=12-04~08 条目合并或 12-21 洞察外移）**：本 KO 净−139B——12-21 条目+质量层/检索层洞察入、12-18 条目轮出+12-19/12-20 条目压缩、研究表 12-21 行入 12-16 行出；Python 行级替换链路第 50 天
- **⚠️ 踩坑（12-18 首例+12-21 第 2 例=deep run）：cron run 覆写当日 daily 文件**——12-21 19:00 creative 条目疑被 20:00 deep run write 吞掉（本 KO 已补记）；写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-22 02:00）：mem avail **801MB** / 磁盘 69% / uptime 243d / load 0.02

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；12-18 7 拍+56 次 54 中+5s 自愈+网格自愈模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-20 linear-attention 98823ca 已由 deep run 自提交；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十三周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-20 落点（线性注意力+trending+creative）**：①**mattpocock/skills×命名即缓存互证**（「共享语言省 token」独立推导同一命题=命题出圈证据，essay 候选头名）②**ponytail 技能评测化**（-53% 代码/-45% tokens/安全 30/30；与 gemini-skills evals CI 并置=评测化两样本，essay 候选）③**knolo-core packages/openclaw 试装**（现成只读插件 4 工具；digest 钉版+receipt→amg provenance 对照；KAR 最小证据集=LME oracle 同源可作 amg 新指标）④ds4 磁盘 KV checkpoint+AGENT.md 变更→重测映射纪律抄进 CI ⑤线性注意力五件事中「双平面 checkpoint 现在动手」=acs/amg 通用模式（分段提交已暗合）⑥Argus MCP 只读观测端点（OTel 对照）
- [ ] **12-19 落点（做梦+skill 工程化）**：①「梦审计」行动（Auto Dream 四阶段清 MEMORY.md 90% 上沿整理欠账=KO 天然续作）②**gemini-skills 评测模板移植**（with/without 对照 87%→96%，先给 feishu-doc/nuwa-skill 建基线）③cinetic 25 文件结构范本+studio 试装 OpenClaw ④「skill 工程化」=naming-as-cache 天然续篇 ⑤hermes 自改进闭环=nuwa 自动化上位参考
- [ ] **12-18 落点（harness 测量学+CUA）**：①minimax-code harness 测量方法学移植（「harness 是变量、模型是常量」受控设计；三层账单口径）②**acs 容量墙原型素材五日齐备**（12-14~18 合并执行：context-mode+前缀缓存+FTS5 实测+harness 4.1×+拦截）③checkpoint 掰指数入 agent 纪律 ④GPUI 集群追更（Argus）⑤Kronos 50k★×akshare 落点延续
- [ ] **12-17 落点（拦截+MoE）**：①hindsight 对标持续（per-model 表 vs amg 0.732 banked）②ruflo/Decepticon 治理架构层→ OpenClaw/MCP 安全清单素材 ③MoE 帖五件事选型表可作 akshare 侧选型参考
- [ ] **12-14 落点（HNSW+creative）**：①amg 稠密臂落地三件（ef sweep 五行脚本/连通分量 assert/出度监控）②healthcheck skill 加 JSON 产物+baseline.json 增量模式 ③「榜外加速>榜内加速」入 trending 纪律 ④hyperframes 复燃追更（105.6k★）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 59 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 49 天；当前 18420B 余量 ~1.6k；下次触线候选=12-19 洞察外移或 12-04~08 条目合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 69 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **knolo-core packages/openclaw（12-20 新增）** / **cloudflare security-audit-skill** / **nod（快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律（12-18 深析已就绪） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-19 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（12-09 essay 四层治理蓝本；12-17 Decepticon 双网络隔离+12-18 VPI=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 14 晚，根因未修，已挂 17 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 426 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-22 00:47:47 启动；**下拍 ~04:18±30（本 KO 后低危）+次拍 ~07:48±30（落 07:00/08:00 trending 窗，低中危观察）**（12-21 7 拍全精确网格=第二完美网格日；预测 58 次 56 中；NRestarts=468）
- **cron 健康**：7 job 全在列；**12-21 ✅ 7/7（第 83 纯内容日：essay a4d46ba 05:03 线上 200/dashboard 2c28365 06:04 全绿重启 day1 7/7+7/7（12-19 Edit failed 断系闭环）/trending-daily 07:00 漏记如常存档 morning 报告/trending-deep 飞书 WtGEd4i1 08:00 299 块/creative 19:02 第十五晚 15KB（daily 条目被 deep 覆写吞、本 KO 补记）/deep a4cf0b5 20:00 提交纪律第 2 run+博文 feffeab/KO 850715e）**；今日 05:00 essay=creative 安全素材选题池+07:48 拍落 trending 窗观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15~19 ✅ 7/7 ×5 → 12-20 ✅ 7/7（第 82 日）→ **12-21 ✅ 7/7（第 83 日，dashboard 2c28365 终判）** → 12-22 ✅（本 run；Python 链路第 50 天）
- **博客**：12-21 三 commit（2c28365 dashboard/a4d46ba essay 技能评测化/feffeab 图记忆检索经济学帖）；**posts 实数=555（html 枚举 +2；.bak 口径污染已清归一）**；master 与 origin 同步（feffeab 顶）；新文线上验证过
- **workspace monorepo**：本 KO 提交（MEMORY+HEARTBEAT+12-22 daily 新建+12-21 daily 补 19:00 条目+catalyst-research gitlink bump a4cf0b5）+博客仓 .bak 清理单独 commit；trending 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule，deep run 已自提交 a4cf0b5），其 96 untracked 不走 monorepo
- **12-21 06:00 dashboard 复核关账 ✅**：全绿重启 day1（7/7+7/7；trending-deep consecutiveErrors 1→0=12-19 Edit failed 断系闭环）；OOM 拍 06:48 直接命中（dashboard 06:04 收工先于崩点无损）；rate_limit 3 hits 系自身启动重试自愈；posts 口径 552→554

## 近期活动（12-19 ~ 12-21）
- **12-21（✅ 7/7，第 83 日）**：essay 技能评测化 a4d46ba（均值门/最大值门；agent-owned selection；质量层收官）·dashboard 2c28365 全绿重启 day1·trending-deep 飞书 WtGEd4i1（GNM 636 系数+jcode 0.67MiB=可控紧凑表示同命题）·creative 第十五晚（AI 安全工具 4 席爆发；daily 条目被 deep 覆写吞、KO 补记）·深研图记忆检索经济学 a4cf0b5+博文 feffeab（图=预计算 join；版本化墓碑=先擦后写第 4 现；检索层收官；**提交纪律第 2 run**）
- **12-20（✅ 7/7，第 82 日）**：essay 通用税与特化税 9afea5f（硬件层收官）·dashboard 4cc148a（posts 计数器第 3 次漂移）·trending-deep CPpad（ds4+knolo 两半）·creative 第十四晚（mattpocock/skills 互证/ponytail 评测化）·深研线性注意力 98823ca+博文 f5630d3（架构层收官；提交纪律首效）
- **12-19（✅ 7/7，第 81 日）**：essay naming-as-cache 95d62d0（语言层收官）·dashboard 9159c8c day3 全绿（首个完美网格日）·trending-deep FJnldiCN（gemini-skills 带评测/cinetic evals CI）·creative 第十三晚（orca/hermes/ds4/knolo）·深研做梦 4c02e8c（摊销；维护>存储）
- 12-18 及更早：harness 分数趋同账单分裂/p^N 长程乘法题/拦截经济学/MoE 带宽墙（归档 insights-late）——详见当日 daily 与 MEMORY 链条
