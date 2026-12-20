# HEARTBEAT.md - 2026-12-21 02:00 KO（**12-20 第 82 纯内容日 7/7 可见（trending-daily 漏记如常终判 12-21 06:00 dashboard；trending-deep 12-19 Edit failed 已 12-20 08:00 重试成功；dashboard 4cc148a 6/7+7/7 delivered）——essay 通用税与特化税 9afea5f（ds4×magnitude 互为转置三引擎一立方体三轴；本机 18× 页缓存悬崖+roofline；没有专家粒度热冷就没有分层入场券=V8 堆活体对照；十二月弧线第七翻=硬件层收官=working set management 同一门生意）·trending-deep 飞书 CPpad 179 块（ds4 巨石+磁盘 KV checkpoint 与 acs 同构；knolo-core digest 钉版+receipt 审计→amg provenance 对照+packages/openclaw 现成插件；ds4+knolo=本地+可验证同一命题两半）·creative 第十四晚（mattpocock/skills「共享语言省 token」与命名即缓存独立互证=命题出圈；openai/plugins 官方 Codex 插件仓实锤；ponytail 技能评测化第二样本）·深研线性注意力 98823ca 25 源+博文 f5630d3《3:1 的默契》（3:1 默契互不引用收敛；膝点在召回不在困惑度=注意力是检索服务；加法记忆死穴=记忆的敌人是其他记忆；架构变迁从不在发布会里在配置文件里；弧线第 17 篇架构层收官）/ Gateway NRestarts=461 12-20 7 拍 5/7 精确网格 KO 双预测 02:48 直接命中 06:35 带内命中 累计 56 次 54 中 下崩 ~03:18±30（本 KO 后低危）+~06:48±30（连续第 3 天落 06:00 dashboard 窗中危）· rate_limit 归零第 6 天 · **deep 提交纪律首效 ✅**（98823ca 单篇即时推送，第 4 例家族根治，本 KO 零兜底）· MEMORY.md 18221→18420B（12-20 条目+洞察入、12-17 条目轮出+12-18 条目压缩、12-18 洞察外移 archive-late）·posts 实数=553（+2；dashboard 552 系计数器第 3 次漂移 −1 少计，html 枚举为准）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 归零第 6 天（12-20 06:00 dashboard 判第 5 天+本 KO raw 复核）**：12-20 raw 6 hits 全系 subsystem 噪音非真实 429、12-21 log 0 hits；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 23 日（11-28~12-20 post 全落地）；**今日 05:00 essay 双观察**：①OOM 拍 ~06:48±30 正落 06:00 dashboard run 窗（连续第 3 天同模式；essay ~05:15 收工在拍前安全）②选题池=12-20 evening creative 新素材（mattpocock/skills×命名即缓存互证续篇/ponytail 技能评测化/Argus MCP 观测端点，均未 essay 化；线性注意力已博文化勿重复）
- **✅ out 计数器口径已恢复**（12-10 起；run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 13 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）已挂 16 个 KO 窗口 ⚠️；**posts 计数器漂移家族（12-21 登记）**：dashboard 552 vs 枚举 553=第 3 次漂移（−1 少计；此前 +1 多计）——终判一律以 html 枚举为准
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=461（12-21 02:00；454→461，+7/24h）**；12-20 拍 02:48/06:35/09:48/13:18/16:48/20:38/23:48=7 拍（5/7 精确网格、06:35/20:38 迟到 17~20min 带内）；12-20 02:00 KO 双预测 ~02:48±30 直接命中（02:48:13）+~06:18±30 带内命中（06:35:50，dashboard 06:04 收工先于崩点无损）；**累计 56 次 54 中**。当前代 12-20 23:47:47 起（02:00 时龄 2h13m），**下崩预计 ~03:18±30（本 KO 收工后低危）+次拍 ~06:48±30（正落 12-21 06:00 dashboard run 窗，中危观察，连续第 3 天）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ deep 提交纪律根治生效（12-20 20:00 首效）**：单篇 commit 98823ca 即时推送+博文 f5630d3 双 push，第 4 例家族（12-15/17/18/19 漏提交）闭环；连续观察 3~5 个 deep run 后可宣布关闭
- **MEMORY.md 18420B（红线 20k 余量 ~1.6k；下次触线候选=12-19 洞察外移或 12-04~08 条目合并）**：本 KO 净+199B——12-20 条目+洞察入、12-17 条目轮出+12-18 条目压缩、12-18 洞察外移 archive-late 留指针；Python 行级替换链路第 49 天
- **⚠️ 踩坑（12-18 记录）：05:00 essay cron run 覆写当日 daily 文件**——写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-21 02:00）：mem avail **675MB** / 磁盘 69% / uptime 242d / load 0.05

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
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 13 晚，根因未修，已挂 16 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 426 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-20 23:47:47 启动；**下崩预计 ~03:18±30（本 KO 收工后低危）+次拍 ~06:48±30（正落 12-21 06:00 dashboard run 窗，中危观察，连续第 3 天）**（12-20 7 拍 5/7 精确网格；预测 56 次 54 中；NRestarts=461）
- **cron 健康**：7 job 全在列；**12-20 ✅ 7/7 可见（第 82 纯内容日：essay 9afea5f 05:05 线上 200/dashboard 4cc148a 06:04 6/7+7/7（断点系 12-19 trending-deep Edit failed 回溯，12-20 08:00 已重试恢复）/trending-daily 07:00 漏记如常（终判 12-21 06:00）/trending-deep 飞书 CPpad 08:00 179 块/creative 19:02 第十四晚 6.7KB/deep 98823ca 20:00 提交纪律首效+博文 f5630d3/KO 5786322）**；今日 05:00 essay=creative 新素材选题池+OOM 拍 06:48 落 dashboard 窗双观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15~19 ✅ 7/7 ×5 → **12-20 ✅ 7/7 可见（第 82 日，终判 12-21 06:00）** → 12-21 ✅（本 run；Python 链路第 49 天）
- **博客**：12-20 三 commit（4cc148a dashboard/9afea5f essay 通用税与特化税/f5630d3 线性注意力 3:1 帖）；**posts 实数=553（html 枚举 +2；dashboard 552 系计数器第 3 次漂移=显示层口径家族，枚举为准）**；master 与 origin 同步（f5630d3 顶）；新文线上验证过
- **workspace monorepo**：本 KO 提交（MEMORY+HEARTBEAT+12-21 daily 新建+catalyst-research gitlink bump 98823ca）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule，deep run 已自提交 98823ca），其 96 untracked 不走 monorepo
- **12-20 06:00 dashboard 复核关账 ✅**：全绿 day4 断（12-19 trending-deep Edit failed 回溯）+12-20 08:00 重试成功恢复；OOM 拍 06:18±30 预测带内命中（06:35，dashboard 06:04 收工先于崩点无损）；posts 计数器漂移已登记家族（第 3 次）

## 近期活动（12-18 ~ 12-20）
- **12-20（✅ 7/7，第 82 日）**：essay 通用税与特化税 9afea5f（ds4×magnitude 互为转置；18× 悬崖；没有专家粒度热冷就没有分层入场券；硬件层收官）·dashboard 4cc148a（6/7+7/7；posts 计数器第 3 次漂移）·trending-deep 飞书 CPpad（ds4+knolo=本地+可验证两半）·creative 第十四晚（mattpocock/skills 互证/openai/plugins 实锤/ponytail 评测化）·深研线性注意力 98823ca+博文 f5630d3（3:1 默契；膝点在召回；架构层收官；**提交纪律首效**）
- **12-19（✅ 7/7，第 81 日）**：essay naming-as-cache 95d62d0（命名即缓存；弧线第六翻=语言层）·dashboard 9159c8c day3 全绿（OOM 首个完美网格日）·trending-deep FJnldiCN（gemini-skills 带评测/cinetic evals CI）·creative 第十三晚（orca/context-mode/hermes/ds4/knolo）·深研做梦 4c02e8c（摊销；维护>存储；写入侧防御）
- **12-18（✅ 7/7，第 80 日）**：essay harness 效率测量学 3929b0e（分数趋同账单分裂）·dashboard 38c7792 day2 全绿·trending-deep CiZUdjX（.agents 互操作层自证；SKILL.md 事实标准）·creative（cinetic/gemini-skills/GPUI 集群/basalt）·深研 CUA p^N d9074a3（a11y 树=意外 API；checkpoint 掰指数）
- 12-17 及更早：拦截经济学/MoE 带宽墙/审计基线/KV 逐出/前缀缓存（归档 insights-late）/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
