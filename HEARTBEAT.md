# HEARTBEAT.md - 2026-12-28 02:00 KO（**12-27 第 89 纯内容日 7/7 实跑（终判待 12-28 06:00 dashboard；run-entry 口径 7/7 预期：全 7 job session 可见；07:00 trending session 实跑 f5ea4161 in39k/out8k 但 daily 漏记+morning 存档第 6 日缺席=观察升级，第 7 日缺席即在 07:00 prompt 加「落盘 daily 条目」硬要求）——essay 供给层收官 632da18 十二月弧线第 29 篇（HAR=被误归类的契约文档 缺项只有语义恰是LLM最擅长补的层 MCP供给侧管增量vs逆向消费侧管存量存量大两个数量级 护栏三件套=exit码不商量家族第四员 供给层=土地政策）·dashboard cf1d144 12-26 终判=7/7 第 88 日确认 OOM day72 完美网格 429宽口径扫出01:17 embedded命中=streak断在第6天门口 ·trending-deep 飞书 EUkFdyTF8 218 块（Horizon=profile即编辑方针 AI新闻雷达产品化；future-agi=五环闭环+OTel零侵入 Epoch修复纪律与amg「跨run<5题」同源 amg eval三输入）·creative 第二十一晚（Agent-Reach存量回爆125k★=信息供给侧第二条腿+商业化四赞助商 OpenHack=AI pentest harness攻防双harness同榜 everything=复刻矩阵 lusor=真机定型 ui-ux-pro-max首次掉出双榜 行动首推=装Agent-Reach）·深研确定性 f1d3be8+博文 80bb9e4 刻度层开张=弧线后新线程第 1 篇（temperature=0的谎言 真凶是邻居=浮点非结合律×reduction树随batch变×连续批处理按负载组批 seed固定的是logits之后的RNG 翻转稀疏0.3-1.3%且margin可预测 确定性被定价成可选SKU全局税-34~80%→按需计费 两个确定性实现彼此不bitwise相等=环境清单非布尔值 on-policy被暗中变off-policy=正确性事故 单次评测分数=统计学欠账正解bootstrap CI+多run amg跨run<5题纪律找到学名）/ Gateway NRestarts=509 12-27 7拍全精确 12-26 00:18起15连精确=完美网格day73 KO三预测3/3边界命中+30×3 累计73次69中 下拍04:48±30（本KO后低危）+08:18±30（与08:00 deep窗中危重叠）+11:48±30 · 429断点后新streak约1天 · MEMORY.md 19486B→19428B（12-27条目+刻度层洞察入 12-24/25/26条目压缩 12-20~22轮出归档daily双备份 研究表12-27入12-22出 12-26终判回填）·posts 实数=567（+2，枚举为准）**）
## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **⚠️ rate_limit：12-27 01:17:47 embedded run（glm-5）真实命中 1 次（WARN+failoverReason rate_limit，failover 吸收，cron 7 run 全 ok 未受影响）=归零 streak 断在第 6 天门口（12-27 06:00 dashboard 宽口径扫出，窄 pattern 漏检）**；此后至 12-28 02:00 零新命中（新 streak ~1 天，strict pattern 双日 0）；creative consecutiveErrors=0；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 30 日（11-28~12-27 post 全落地）；**今日 05:00 essay**：选题池=12-27 creative 素材（①Agent-Reach=agent 全网感知层 125k★ 回爆+商业化四赞助商含腾讯云 OpenClaw 专区=安装即体验素材 ②OpenHack=AI pentest harness 攻防双 harness 同榜 ③everything=复刻经济从单品到矩阵 ④lusor=agent 操作真机 AndroidWorld 116/116 定型，均未 essay 化；供给/刻度/环境/入口/思考/验收/接口/品味层已博文化勿重复；安全 12-22 已发勿连发）；OOM 拍 ~08:18±30 在 essay ~05:06 收工后（与 08:00 deep 窗中危重叠）
- **✅ out 计数器口径已恢复（12-10 起；run-entry 口径为准）**——12-27 07:00 trending session 实跑（f5ea4161 in39k/out8k）按 run-entry 计 ok，但 daily 漏记+morning 存档第 6 日缺席（12-22…27）=观察升级：第 7 日缺席即在 07:00 prompt 加「落盘 daily 条目」硬要求
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 20 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）已挂 23 个 KO 窗口 ⚠️；**posts 计数口径已归一（12-22 KO 清 .bak）**：终判一律以 html 枚举为准（现 567、.bak 零残留）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=509（12-28 02:00；502→509，+7/24h）**；12-27 拍 04:18/07:48/11:18/14:48/18:18/21:48+12-28 01:18=7 拍全 210min 精确（**12-26 00:18 起 15 连精确=完美网格 day73，跨 47h**）；12-27 KO 三预测 03:48/07:18/10:48 实际 04:18/07:48/11:18=**3/3 边界命中（各 +30）**；**累计 73 次 69 中**。当前代 12-28 01:17:47 起（02:00 时龄 45min），**下拍 ~04:48±30（本 KO 收工后低危）+次拍 ~08:18±30（essay 收工后；与 08:00 trending-deep 窗中危重叠）+三拍 ~11:48±30（deep 收工后低危）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ deep 提交纪律 5 连达标→宣布关闭（12-25 KO）**：单篇 commit 即时推送+博文双 push；12-27 deep f1d3be8+80bb9e4 延续
- **MEMORY.md 19428B（红线 20k 余量 572B）**：12-27 条目+刻度层洞察入、12-24/25/26 条目压缩、12-20~22 条目轮出（细节在归档-late+当日 daily 双备份无损）、研究表 12-27 行入 12-22 行出、12-26 条目终判回填、12 月上旬归档段再压缩；Python 行级替换链路第 56 天（锚点断言全过；pass1 20003B 超线 3B 立即 pass2/3 回收至 19428B=「先斩后收」闭环）；**下次触线候选=12-25 条目压缩+技能生态/编排层（12-23）洞察段合并**
- **⚠️ 踩坑（12-18 首例+12-21 第 2 例=deep run）：cron run 覆写当日 daily 文件**——写 daily 前必须先读现文件追加而非覆写；error-patterns.md 已记录；**12-22~27 无复发（读写纪律生效，家族计数维持 2）**
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-28 02:00）：mem avail **908MB**（较昨 872MB 续升，当前代 45min 龄）/ 磁盘 69% / uptime 249d / load 0.03

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；day73 完美网格 15 连精确+73 次 69 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-27 nondeterminism f1d3be8 已由 deep run 自提交；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十六周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-27 落点（刻度层+creative）**：①amg eval 五件立刻能做=方差基线/N5 口径/margin 日志/确定性税预算/RL 数值环境对表（刻度层博文五件）②装 Agent-Reach（12-27 creative 首推；官方名单有 OpenClaw；小号+官方 GitHub Release only+PyPI 同名包勿装）③OpenHack/garak 攻防双 harness 对照=OpenClaw exec 安全清单素材 ④amg「跨 run<5 题」噪声纪律成文（翻转稀疏+margin 门控学名）⑤单次评测分数统计学欠账→榜单名次差多在噪声带内的传播
- [ ] **12-26 落点（环境层+creative）**：①amg eval 脚本 E=(P,V) 化+judge 对抗自审（accepted errors 率）+题集 pass rate 普查 ②reverse-api-engineer 即装（uv tool install）③pi-web 交互三件套抄 mission-control ④容器启动耗时入预算（吞吐墙教训）⑤RLVE-Gym/Environments Hub 跟踪 ⑥Agent Hive 平权编排=mission-control 对标
- [ ] **12-25 落点（思考层+creative）**：①amg eval 拆 reasoning/output 账单科目+「省 N×」声明一律等墙钟/等 FLOPs 复验（judge 只看行为=潜思考兼容验收记档）②Horizon 同赛道对照（topic_dedup+飞书/微信投递 vs AI×Neuro cron 设计）③dsh-Go/echo-dot-assist 入口层三分格局观察 ④sandbox-runtime 常驻 MCP server 包壳评估（srt）⑤monty <1ms Rust 沙箱与 NOCA 权限分离对照
- [ ] **12-24 落点（接口层+pi/ocr）**：①高频 MCP server schema 指纹漂移 tripwire（deny_drift 防御落地）②amg 加 deferred loading 变量臂 ③agent-task-cli 参照 finishTurn 三态+事件生命周期 ④structured-output-toolkit 对标外置定位反思+AACR 指标 ⑤min-release-age=skills-lock 上一层防线候选 ⑥delegation 模式接入试跑 ocr review ⑦rune headless-first+agent 维护治理样本 ⑧orca ADE 品类定型=mission-control 对标
- [ ] **12-23 落点（编排+trending）**：①**spawn 五问门写守则**（45% 基线/依赖/同文件/只读或隔离工件/独立 context 验证器）②amg judge 臂改 fresh-context 只读进程+per-combo 隔离模式入设计文档 ③handoff 做瘦（结构化摘要+谈判分工+执行中增量共享）④NOCA=OpenClaw exec 审批内核化参照 ⑤ui-ux-pro-max-skill 策展 DB 范式（与 open-code-review 确定性管线同构）
- [ ] **12-22 落点（快权重+trending）**：①FWEM 开源 demo 试跑（github.com/sdkyuanpanda/FWEM）+In-Place TTT 转换试手 ②amg 检索臂后开 δ-mem 式小状态臂（Test-Time Learning 26.14→50.50 与 session 适应同构）③open-code-review 混合架构跟进 AACR 基准 ④NOCA 沙箱=agent 安全架构自查参照 ⑤anarlog 技能发布模式（CLI/MCP 同一二进制）⑥knolo-core receipt/coverage 回执→amg provenance 对照
- [ ] **12-20 落点（线性注意力+trending+creative）**：①**mattpocock/skills×命名即缓存互证**（essay 候选头名）②**ponytail 技能评测化**（essay 候选）③**knolo-core packages/openclaw 试装**（KAR 最小证据集=LME oracle 同源可作 amg 新指标）④ds4 磁盘 KV checkpoint+AGENT.md 变更→重测映射纪律抄进 CI ⑤双平面 checkpoint=acs/amg 通用模式 ⑥Argus MCP 只读观测端点（OTel 对照）
- [ ] **12-19 落点（做梦+skill 工程化）**：①「梦审计」行动（Auto Dream 四阶段清 MEMORY.md 90% 上沿整理欠账=KO 天然续作）②**gemini-skills 评测模板移植**（with/without 对照，先给 feishu-doc/nuwa-skill 建基线）③cinetic 25 文件结构范本+studio 试装 OpenClaw ④「skill 工程化」=naming-as-cache 天然续篇 ⑤hermes 自改进闭环=nuwa 自动化上位参考
- [ ] **12-14~18 落点（压缩归档）**：acs 容量墙原型素材合并执行（context-mode+前缀缓存+FTS5 实测+harness 4.1×+拦截）·Kronos×akshare 落点延续·amg 稠密臂三件·healthcheck JSON 产物+baseline 增量·hindsight per-model 表对标·ruflo/Decepticon 治理→OpenClaw/MCP 安全清单·伪影指纹判读入 trending 纪律（f/s>0.3 且 pushed>7d=信号作废待翻案）
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 60 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 56 天；当前 19428B 余量 572B；下次触线候选=12-25 条目压缩+12-23 洞察段合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 72 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**Agent-Reach（12-27 creative 首推）** / **reverse-api-engineer（12-26 建议，uv tool install）** / **ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **knolo-core packages/openclaw（12-20 新增）** / **cloudflare security-audit-skill** / **nod（快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律（12-18 深析已就绪） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review（12-26 已深析）/ chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-27 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（12-09 essay 四层治理蓝本；12-17 Decepticon 双网络隔离+12-18 VPI=最新素材）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 20 晚，根因未修，已挂 23 个 KO 窗口 ⚠️
- [ ] **07:00 trending-daily 产出可见性**（12-27 session 实跑但 daily 漏记+morning 存档第 6 日缺席=连续 6 日）——**升级：第 7 日缺席即在 07:00 prompt 加「落盘 daily 条目」硬要求**

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 433 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-28 01:17:47 启动；**下拍 ~04:48±30（本 KO 收工后低危）+次拍 ~08:18±30（essay 收工后、与 08:00 deep 窗中危重叠）+三拍 ~11:48±30（deep 收工后低危）**（12-27 7 拍全精确=完美网格 day73 15 连精确跨 47h；预测 73 次 69 中；NRestarts=509）
- **cron 健康**：7 job 全在列；**12-27 ✅ 7/7 实跑（第 89 纯内容日：essay 632da18 05:00 供给层第 29 篇收官/dashboard cf1d144 06:05 终判 12-26=7/7 第 88 日确认/trending-daily 07:00 session 实跑 in39k/out8k 但 daily 漏记+morning 存档第 6 日缺席/trending-deep 飞书 EUkFdyTF8 218 块/creative 19:00 第二十一晚/deep f1d3be8+博文 80bb9e4 刻度层开张=新线程第 1 篇/KO 本 run）**；今日 06:00 dashboard 终判 12-27（7/7 预期 run-entry 口径）+07:00/08:00 trending（morning 存档是否第 7 日缺席=触发 prompt 硬要求；08:18±30 拍与 08:00 deep 窗中危重叠）
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15~19 ✅ 7/7 ×5 → 12-20 ✅ 7/7（第 82 日）→ **12-21 ⚠️ 6/7+7/7 delivered（第 83 日，终判修正）** → 12-22 ✅ 7/7（第 84 日，终判 4fc3739）→ 12-23 ✅ 7/7（第 85 日，终判 d9b5f54）→ 12-24 ✅ 7/7（第 86 日，终判 c9a9277）→ 12-25 ✅ 7/7（第 87 日，终判 e3d3a6d）→ 12-26 ✅ 7/7（第 88 日，终判 cf1d144）→ 12-27 ✅ 7/7 实跑（第 89 日，终判待 12-28 06:00；Python 链路第 56 天）
- **博客**：12-27 三 commit（632da18 essay 供给层第 29 篇/cf1d144 dashboard 终判 12-26/80bb9e4 刻度层新线程第 1 篇）；**posts 实数=567（html 枚举 +2；.bak 零残留）**；master 与 origin 同步（80bb9e4 顶）；新文线上验证过
- **workspace monorepo**：12-27 essay 自提交（1963146）+deep 子仓双自提交（catalyst-research f1d3be8/博客 80bb9e4）；06:00/08:00/19:00/20:00 四 run 追加 daily 条目未自提交=本 KO 收拢；本 KO 提交（MEMORY+HEARTBEAT+12-28 daily 新建+12-27 daily 补 07:00 条目+收拢+catalyst-research gitlink bump 5a84384→f1d3be8+博客 gitlink bump 632da18→80bb9e4）；trending 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git，其 96 untracked 不走 monorepo
- **12-27 06:00 dashboard 复核关账 ✅**：12-26 终判=**7/7（第 88 纯内容日确认、重启 day12）**（7 job 全 ok；OOM day72 完美网格延续 13 拍 12 连精确；NRestarts 496→503；429 streak 断在第 6 天门口=宽口径 1 命中 embedded 吸收；posts 564→566；MEMORY 19486B 逼近红线提示本 KO 压缩→已执行）

## 近期活动（12-24 ~ 12-27）
- **12-27（✅ 7/7 实跑，第 89 日）**：essay 供给层收官 632da18（HAR=契约文档；护栏三件套=exit 码家族第四员；供给层=土地政策）·dashboard cf1d144（12-26 终判 7/7 第 88 日；429 streak 断门口）·trending-deep 飞书 EUkFdyTF8（Horizon+future-agi；amg eval 三输入）·creative 第二十一晚（Agent-Reach 回爆 125k★；OpenHack/everything/lusor）·深研确定性 f1d3be8+博文 80bb9e4（刻度层开张=新线程第 1 篇；真凶是邻居；确定性=可选 SKU；amg 噪声纪律找到学名）
- **12-26（✅ 7/7，第 88 日，终判 cf1d144）**：essay agent 管理面三分与口袋审批 8e22fb2（入口层第 27 篇；审批队列=流量入口）·dashboard e3d3a6d（12-25 终判 7/7 第 87 日）·trending-deep 飞书 F4U4dq0P（open-code-review+reverse-api-engineer 回爆）·creative 第二十晚·深研环境工程经济学 5a84384+博文 7028eb2（环境层第 28 篇=弧线收官）
- **12-25（✅ 7/7，第 87 日，终判 e3d3a6d）**：essay headless-first 与验收权移交 b065ab5（验收层第 25 篇）·dashboard c9a9277·trending-deep 飞书 ZfKSd38g（sandbox-runtime+NOCA）·creative 第十九晚·深研潜空间思考经济学 1a67020+博文 b15d763（思考层第 26 篇）
- **12-24（✅ 7/7，第 86 日）**：essay 品味入库 ed0ba31（技能内容层第四块砖）·dashboard d9b5f54·trending-deep 飞书 UARRd0AO（pi+open-code-review）·creative 第十八晚·深研工具接口层 b15f74c+博文 ceb7811（接口层开张）
- 12-23 及更早：编排层/技能生态（洞察见 MEMORY 12-23 段+归档-late；细节见当日 daily）
