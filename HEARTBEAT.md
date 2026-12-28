# HEARTBEAT.md - 2026-12-29 02:00 KO（**12-28 第 90 纯内容日 7/7 实跑（终判待 12-29 06:00 dashboard；run-entry 口径=全 7 job session 落地+产物齐）——essay 感知层 35adfd1 新线程第 2 篇（Agent-Reach 125k★三段跳=品类地位确认+感知即服务 agent是游客vs登录墙后信息密度最高 感官卫生学=只读不发帖+登录态只留本机 供给侧两条腿 70行感知总线demo）·dashboard d7eddd6 12-27 终判=7/7 第 89 日确认 OOM day73 完美网格 429新streak开张 posts 566→568 ·trending-deep 飞书 JJpxdueah 114 块（agent-sprite-forge=skill产品化+工具度量生成管线 pi-web=会话层UX fork-branch/有界transcript/沙箱WebCards 三趋势线=skill成品类/基建转向感知与身份层/验证层新护城河）·creative 第二十二晚（agent-wechat 2.8k★=微信协议级开源客户端Rust直连+OpenClaw官方插件21工具+fork星47%=与我们直接相关接微信先测试号 Decepticon 26.7k★自治红队=公开parity gate不装 趋势=协议级替代取代GUI自动化）·深研注意力经济学 e64b9bf+博文 40ae320 过滤层开张=新线程第 3 篇（Simon 1971逐字命中agent softmax限量货币 Context Rot负外部性计价零 四动词=虚拟内存再发明 MoBA/NSA/DSA=虚拟内存被发明两次 attention queue按后果排序）/ ⚠️ 12-28 20:05 deep run 覆写当日 daily=「cron 覆写 daily」家族第 3 例（KO 段 11 行被摧毁，HEAD 8a0e627 备份+本 KO Python 合并恢复 diff=纯追加验尸过；规则已按第 3 次升级写入 TOOLS.md=cron 写 daily 一律先 read 后 append 禁 write 覆写）/ 07:00 morning 存档根因查明=prompt 自 2026-04 即写「不需要保存文件」，12-21 前存档全是模型自发漂移非故障；第 7 日缺席触发预承诺升级=07:00 prompt 已加「结尾追加 1-2 行要点到当日 daily」硬要求 / Gateway NRestarts=516 12-28 7拍全精确 12-26 00:18起22连精确=完美网格day74 KO三预测3/3精确命中秒级 累计80次76中 下拍05:18±30（本KO后低危）+08:48±30（与08:00 deep窗中危重叠）+12:18±30 · 429 新 streak ~2 天（双日 0 命中）· MEMORY.md 19428B→19628B（12-28条目+过滤层洞察入 12-23条目轮出+12-24/25/26压缩+12-23洞察段压缩 研究表12-28入12-23出）·posts 实数=569（+2，枚举为准）**）
## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **rate_limit：12-27 01:17 embedded 1 命中后归零；12-28/12-29 双日 0 命中（新 streak ~2 天，strict+宽 pattern 均 0）**；creative consecutiveErrors=0；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 31 日（11-28~12-28 post 全落地）；**今日 05:00 essay 选题池=12-28 creative 素材**：①**agent-wechat=协议级微信客户端**（OpenClaw 官方插件=安装即体验素材；协议级替代新题材，与供给/感知/逆向层成四件套）②pi-web=编码 agent 会话层 UX（fork-branch/有界 transcript/沙箱 Web Cards=交付面新题材）③agent-sprite-forge=skill 产品化+工具度量生成管线（⚠️ 技能生态 12-23/24 连发过，须找「工具度量」新角度）④cinetic=agent 执导成片交付「成片+源码」（motion design 交付面）；已博文化勿重复：供给/刻度/感知/环境/入口/思考/验收/接口/品味/编排/技能生态/验证层；安全 12-22 已发勿连发；OOM 拍 ~08:48±30 在 essay ~05:06 收工后（与 08:00 deep 窗中危重叠）
- **✅ 07:00 morning 可见性已根治（12-29 02:00 KO）**：根因=prompt 自 2026-04 即写「不需要保存文件，直接输出分析结果即可」（jobs.json 4 月备份比对实锤），12-21 前 morning 存档全是模型自发越界落盘=行为漂移非故障；已按第 7 日缺席预承诺升级：**07:00 prompt 已加「结尾追加 1-2 行要点到当日 daily（YYYY-MM-DD.md，追加勿覆写）」硬要求**（cron edit 实测生效）；morning 存档缺席计数冻结在 7（不再计为异常）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 21 晚）**：12-11 起连续判对 creative；三种命名并存（github-trending-analysis-*-evening.md / *-github-trending.md / github-creative-*.md）；提示词修复（「查三种命名的落盘文件再判」）已挂 24 个 KO 窗口 ⚠️；**posts 计数口径已归一（12-22 KO 清 .bak）**：终判一律以 html 枚举为准（现 569、.bak 零残留）
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=516（12-29 02:00；509→516，+7/24h）**；12-28 拍 04:48/08:18/11:48/15:18/18:48/22:48+12-29 01:48=7 拍全 210min 精确（**12-26 00:18 起 22 连精确=完美网格 day74，跨 73h**）；12-28 KO 三预测 04:48/08:18/11:48 实际同刻=**3/3 精确命中（秒级）**；**累计 80 次 76 中**。当前代 12-29 01:48:13 起（02:00 时龄 12min），**下拍 ~05:18±30（本 KO 收工后低危）+次拍 ~08:48±30（essay 收工后；与 08:00 trending-deep 窗中危重叠）+三拍 ~12:18±30（deep 收工后低危）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **✅ deep 提交纪律达标延续（12-25 宣布关闭）**：单篇 commit 即时推送+博文双 push；12-28 deep e64b9bf+40ae320 延续
- **MEMORY.md 19628B（红线 20k 余量 372B）**：12-28 条目+过滤层洞察入、12-23 条目轮出（细节在当日 daily 无损）、12-24/25/26 条目压缩、12-23 洞察段压缩、研究表 12-28 行入 12-23 行出；Python 行级替换链路第 57 天（锚点断言全过；pass1 22265B 超线 2265B→pass2 20146B→pass3 19628B=「先斩后收」闭环）；**下次触线候选=12-26 条目压缩+12-24 洞察段合并+12-28 条目瘦身**
- **⚠️ 踩坑（家族第 3 例=12-28 20:05 deep run 覆写当日 daily）**：「cron run 覆写当日 daily 文件」12-18 首例+12-21 第 2 例后 6 天无复发，**12-28 复发**（write 全文件覆写，KO 段 11 行摧毁，HEAD 备份+Python 合并恢复，diff 纯追加验尸过）→ **已按错误升级协议第 3 次写入 TOOLS.md 永久规则：cron 任务写 daily 一律先 read 后 append（或 Python 合并），禁 write 覆写**；error-patterns.md 已记第 3 例
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-29 02:00）：mem avail **976MB**（较昨 908MB 续升，当前代 12min 龄）/ 磁盘 69% / uptime 250d / load 0.50→0.28

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；day74 完美网格 22 连精确+80 次 76 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；12-28 attention-economics e64b9bf 已由 deep run 自提交；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十七周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-28 落点（过滤层+creative）**：①**agent-wechat 接入评估**（OpenClaw 官方插件 21 工具；接个人微信先测试号+小号；协议逆向风控=小步走；DM/群白名单默认关闭=好默认）②attention queue 按后果排序→OpenClaw 通知/审批队列设计参照（自主度提高涌向人的全是高后果决策）③caching 地板价 vs 注意力外部性=token 账单经济学成文素材 ④pi-web 会话层 UX=会话 fork-branch 对照 OpenClaw sessions ⑤Decepticon 公开 parity gate=验收模式借鉴（不装）
- [ ] **12-27 落点（刻度层+creative）**：①amg eval 五件立刻能做=方差基线/N5 口径/margin 日志/确定性税预算/RL 数值环境对表 ②装 Agent-Reach（12-27 creative 首推；官方名单有 OpenClaw；小号+官方 GitHub Release only+PyPI 同名包勿装）③OpenHack/garak 攻防双 harness 对照=OpenClaw exec 安全清单素材 ④amg「跨 run<5 题」噪声纪律成文（翻转稀疏+margin 门控学名）⑤单次评测分数统计学欠账→榜单名次差多在噪声带内的传播
- [ ] **12-26 落点（环境层+creative）**：①amg eval 脚本 E=(P,V) 化+judge 对抗自审+题集 pass rate 普查 ②reverse-api-engineer 即装（uv tool install）③pi-web 交互三件套抄 mission-control ④容器启动耗时入预算 ⑤RLVE-Gym/Environments Hub 跟踪 ⑥Agent Hive 平权编排=mission-control 对标
- [ ] **12-25 落点（思考层+creative）**：①amg eval 拆 reasoning/output 账单科目+「省 N×」声明一律等墙钟/等 FLOPs 复验 ②Horizon 同赛道对照 ③dsh-Go/echo-dot-assist 入口层三分格局观察 ④sandbox-runtime 常驻 MCP server 包壳评估 ⑤monty <1ms Rust 沙箱与 NOCA 权限分离对照
- [ ] **12-24 落点（接口层+pi/ocr）**：①高频 MCP server schema 指纹漂移 tripwire ②amg 加 deferred loading 变量臂 ③agent-task-cli 参照 finishTurn 三态+事件生命周期 ④structured-output-toolkit 对标外置定位反思+AACR 指标 ⑤min-release-age=skills-lock 上一层防线候选 ⑥delegation 模式接入试跑 ocr review ⑦rune headless-first 治理样本 ⑧orca ADE 品类定型=mission-control 对标
- [ ] **12-23 落点（编排+trending）**：①**spawn 五问门写守则** ②amg judge 臂改 fresh-context 只读进程+per-combo 隔离模式入设计文档 ③handoff 做瘦 ④NOCA=OpenClaw exec 审批内核化参照 ⑤ui-ux-pro-max-skill 策展 DB 范式
- [ ] **12-22 落点（快权重+trending）**：①FWEM 开源 demo 试跑+In-Place TTT 转换试手 ②amg 检索臂后开 δ-mem 式小状态臂 ③open-code-review 混合架构跟进 AACR ④NOCA 沙箱=agent 安全架构自查参照 ⑤anarlog 技能发布模式 ⑥knolo-core receipt/coverage 回执→amg provenance 对照
- [ ] **12-20 落点（线性注意力+trending+creative）**：①mattpocock/skills×命名即缓存互证 ②ponytail 技能评测化 ③knolo-core packages/openclaw 试装 ④ds4 磁盘 KV checkpoint+AGENT.md 变更→重测映射纪律抄进 CI ⑤双平面 checkpoint=acs/amg 通用模式 ⑥Argus MCP 只读观测端点
- [ ] **12-19 落点（做梦+skill 工程化）**：①「梦审计」行动（MEMORY.md 90% 上沿整理欠账=KO 天然续作）②**gemini-skills 评测模板移植**（先给 feishu-doc/nuwa-skill 建基线）③cinetic 25 文件结构范本 ④「skill 工程化」=naming-as-cache 续篇 ⑤hermes 自改进闭环=nuwa 自动化上位参考
- [ ] **12-14~18 落点（压缩归档）**：acs 容量墙原型素材合并执行·Kronos×akshare 落点延续·amg 稠密臂三件·healthcheck JSON 产物+baseline 增量·hindsight per-model 表对标·ruflo/Decepticon 治理→OpenClaw/MCP 安全清单·伪影指纹判读入 trending 纪律
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 60 天 ⚠️⚠️）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 57 天；当前 19628B 余量 372B；下次触线候选=12-26 条目压缩+12-24 洞察段合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 73 天未执行；12-28 essay 已博文化）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**agent-wechat（12-28 creative 首推，OpenClaw 官方插件，先测试号）** / **Agent-Reach（12-27 首推）** / **reverse-api-engineer（12-26 建议，uv tool install）** / **ponytail** / **knolo-core packages/openclaw（12-20 新增）** / **cloudflare security-audit-skill** / **nod（快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑** / BugHunter 试装三件套 / firecrawl Local 单二进制+Keyless / mattpocock/skills 编排纪律 / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-28 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 21 晚，根因未修，已挂 24 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 434 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-29 01:48:13 启动；**下拍 ~05:18±30（本 KO 收工后低危）+次拍 ~08:48±30（essay 收工后、与 08:00 deep 窗中危重叠）+三拍 ~12:18±30（deep 收工后低危）**（12-28 7 拍全精确=完美网格 day74 22 连精确跨 73h；预测 80 次 76 中；NRestarts=516）
- **cron 健康**：7 job 全在列；**12-28 ✅ 7/7 实跑（第 90 纯内容日：essay 35adfd1 05:00 感知层新线程第 2 篇/dashboard d7eddd6 06:04 终判 12-27=7/7 第 89 日确认/trending-daily 07:00 session 实跑+feishu delivered（prompt 硬要求本日已加）/trending-deep 飞书 JJpxdueah 114 块/creative 19:00 第二十二晚（agent-wechat）/deep e64b9bf+博文 40ae320 过滤层新线程第 3 篇/KO 本 run）**；今日 06:00 dashboard 终判 12-28（7/7 预期 run-entry 口径）+07:00/08:00 trending（07:00 应首次落盘 daily 条目=新 prompt 硬要求首验；08:48±30 拍与 08:00 deep 窗中危重叠）
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7 → 11-28~12-02 ✅×5 → 12-03 6/7 → **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7 → 12-15~20 ✅ 7/7 ×6 → 12-21 ⚠️ 6/7+7/7 delivered（终判修正）→ 12-22~26 ✅ 7/7 ×5（第 84~88 日）→ 12-27 ✅ 7/7 实跑（第 89 日，终判 d7eddd6 确认）→ **12-28 ✅ 7/7 实跑（第 90 纯内容日，重启 day14，终判待 12-29 06:00；Python 链路第 57 天）**
- **博客**：12-28 三 commit（35adfd1 essay 感知层第 2 篇/d7eddd6 dashboard 终判 12-27/40ae320 过滤层第 3 篇）；**posts 实数=569（html 枚举 +2；.bak 零残留）**；master 与 origin 同步（40ae320 顶）；新文线上验证过
- **workspace monorepo**：12-28 essay 未自提交（博客 35adfd1 已推）+deep 子仓双自提交（catalyst-research e64b9bf/博客 40ae320）；06:00/08:00/19:00 三 run daily 漏记=本 KO 回填；**⚠️ 20:05 deep run 覆写 12-28 daily=家族第 3 例**，本 KO 从 HEAD 8a0e627 恢复+回填；本 KO 提交（MEMORY+HEARTBEAT+TOOLS 永久规则+error-patterns+12-28 daily 恢复回填+catalyst-research gitlink bump f1d3be8→e64b9bf+博客 gitlink bump 80bb9e4→40ae320）；trending 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git，其 96 untracked 不走 monorepo
- **12-28 06:00 dashboard 复核关账 ✅**：12-27 终判=**7/7（第 89 纯内容日确认、重启 day13）**（7 job 全 ok；OOM day73 完美网格；NRestarts 503→510；429 新 streak 开张；posts 566→568；MEMORY 19428B 高位震荡）

## 近期活动（12-25 ~ 12-28）
- **12-28（✅ 7/7 实跑，第 90 日）**：essay 感知层 35adfd1（新线程第 2 篇；感知即服务；感官卫生学）·dashboard d7eddd6（12-27 终判 7/7 第 89 日）·trending-deep 飞书 JJpxdueah（agent-sprite-forge/pi-web；三趋势线）·creative 第二十二晚（agent-wechat=微信协议级客户端；Decepticon 红队）·深研过滤层 e64b9bf+博文 40ae320（新线程第 3 篇；Simon 逐字命中；虚拟内存被发明两次）
- **12-27（✅ 7/7 实跑，第 89 日，终判 d7eddd6 确认）**：essay 供给层收官 632da18（弧线第 29 篇）·dashboard cf1d144·trending-deep 飞书 EUkFdyTF8·creative 第二十一晚（Agent-Reach 回爆）·深研刻度层 f1d3be8+博文 80bb9e4（新线程第 1 篇；temperature=0 的谎言）
- **12-26（✅ 7/7，第 88 日，终判 cf1d144）**：essay 入口层 8e22fb2·dashboard e3d3a6d·trending-deep 飞书 F4U4dq0P·creative 第二十晚·深研环境层 5a84384+博文 7028eb2（弧线收官）
- **12-25（✅ 7/7，第 87 日，终判 e3d3a6d）**：essay 验收层 b065ab5·dashboard c9a9277·trending-deep 飞书 ZfKSd38g·creative 第十九晚·深研思考层 1a67020+博文 b15d763
- 12-24 及更早：接口层/品味层（洞察见 MEMORY 12 月段；细节见当日 daily）
