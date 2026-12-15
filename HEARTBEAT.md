# HEARTBEAT.md - 2026-12-16 02:00 KO（**12-15 ✅ 7/7（第 77 纯内容日，全绿纪录重启 day1）——essay 审计基线与增量 a2d7f91（审计是状态不是函数 state×diff→审计第一次拥有复利；ID 锚内容不锚位置=行号漂指纹稳 SARIF 同构；多轮=采样 2000 次模拟 51% 正中 Cloudflare 实测；基线=审计的便宜腿=十二月弧线第九次；12-14 KO 挂账候选兑现）·dashboard 9f1ed8a 全绿重启 day1（essay 533s 恢复 7/7；rate_limit 回升 66 事件/24h 早间簇 56/66 无失败后日间回落）·trending-deep 飞书 CpqMd0…（magnitude 19.6k★ MoE 三级存储=acs 容量墙同构；hindsight 73,254★ 四路召回+RRF=amg 三件套被外部验证；mental models≈MEMORY.md 自动化）·creative ✅ 第十二日 12.9KB（superpowers 338k★ vs mattpocock 347.7k★ 方法论两极首次同台=竞争升级哲学层；openai/plugins 独立仓上榜=折旧迁移收官官方实证；Kronos 复燃=akshare 相关已主动告知）·深研前缀缓存 b0bfe61 18 源线上 200（PagedAttention=1961 虚拟内存 96.3%；RadixAttention+DFS 调度最优；Mooncake；1h TTL N=2 倒亏；hit rate=uptime SEV）/ Gateway NRestarts=427 12-15 7 拍纯网格无异常拍（晨间异常拍随 rate_limit 平息消失=重叠假设获正支持）·预测 43 次 41 中（03:18 死中心两连）·下崩 ~03:48±30min（12-16）· MEMORY.md 15404→16797B（12-15 条目+洞察入、12-11/12 条目轮出；红线余量 ~3.2k）·posts 实数=543（+2 审计基线+前缀缓存；html 枚举为准）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- ⚠️ **rate_limit 波动期（回落后趋稳）**：12-14 晨 37 事件→12-15 回升 66 事件/24h（早间簇 06-08h 56/66，无 run 失败）→日间回落，12-16 00:00~02:00 零命中=平息确认；升级条件不变=三连 lane error 才 failover 复盘；早间簇与 OOM 晨间异常拍同段（两日观察支持重叠假设）
- ✅ essay 产出连续 18 日（11-28~12-15 post 全落地）；12-15 533s ok 完全恢复（12-14 单发 600s timeout 产出无损）；11-27 timeout 成因仍开放
- **✅ out 计数器口径漂移已恢复**（12-10 起 essay 38.3k/deep 40.3k/KO 46.5k 完整计数，out 对比恢复可用）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 8 晚）**：12-11 起 dashboard 连续判对 creative 产出（12-15 第十二日 12.9KB 落盘 19:03）；根因未修（按 cron 时长/out 计数推断产物、未查 memory/ 落盘文件、两种命名 github-creative-*.md / github-trending-analysis-*-evening.md），**提示词修复（「查两种命名的落盘文件再判」）仍未落地，已挂 11 个 KO 窗口**；「人工处理」标志本身可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=427（12-16 02:00；420→427，+7/24h）**；12-15 拍 03:18/06:48/10:18/13:48/17:18/20:48+12-16 00:18=**7 拍/24h 纯 :18/:48 网格 3h30 无异常拍**（前两日晨间异常拍（05:35/06:35）随 rate_limit 风暴平息而消失=「异常拍与风暴时段重叠」假设获正支持）；**昨日预测 ~03:18±30min 正中（实际 03:18:14 死中心两连；累计 43 次 41 中）**。当前代 12-16 00:17:46 起（02:00 时龄 ~1h42m），**下崩预计 ~03:48±30min（12-16，本 KO 窗口后）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 16797B（红线 20k 余量 ~3.2k ⚠️ 增速回升）**：本 KO 净+1393B——12-15 条目+洞察入、12-11/12 条目轮出；下次 KO 视增速启动压缩（候选=12-13/14 洞察归档 archive-insights-2026-12-mid.md）；Python 行级替换链路第 44 天
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-16 02:00）：mem avail **665MB**（当前代 1h42m 龄）/ 磁盘 69% / uptime 237d / load 0.57（KO 瞬时）

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 主干 3h30+预测 43 次 41 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（含 12-09~13 笔记；12-14 HNSW 73adcac+12-15 前缀缓存（本 KO）已单独 commit，gitlink 已 bump；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十九周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-15 落点（审计基线+前缀缓存+trending）**：①**hindsight vs amg 对标排期升级**（四路召回+RRF 同构被外部验证；proof count→置信度可审计化；先核判分口径）②**Kronos 金融 K 线基础模型**（AAAI 2026，49.3k★ 复燃 +321/d）结合 akshare-finance 评估=Kronos-mini 原型待办激活③superpowers（338k★ 完整方法论+subagent 自主开发）vs mattpocock/skills（347.7k★ 反方法论小而可组合）=skill 哲学层素材，karpathy-guidelines 升级参考④openai/plugins 官方多表面结构（manifest+skills/+agents/+hooks+双 marketplace）→ plugin 格式跟进（并入 12-12 sf-skills 项）⑤「API 层记忆=TTL 租金」对照 OpenClaw/amg：cache-safe prompt 设计（静态前缀在前可变在后）可作 essay 候选
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控——HNSW 笔记 next actions 1/2 直转，配合 12-13 RRF k sweep）②acs PostToolUse 原型参考 context-mode（PreToolUse deny+回填正确调用模板+沙箱 Code Mode 只放 stdout≤16KB+per-project SQLite FTS5）③healthcheck skill 加 JSON 产物+baseline.json 增量模式（对照 security-audit-skill 13% 单位；12-15 审计基线帖方法论已就绪）④「榜外加速>榜内加速」观察窗口入 trending 纪律 ⑤hyperframes 复燃追更（105.6k★，日增降温 2,731→1,514）
- [ ] **12-13 落点（投机解码+trending+creative）**：①**全量标题扫描法入深研选题纪律**（ls -t posts/*.html 全量过目>关键词猜测；MoE 调研做完才发现 12-11 同主题覆盖、全量放弃的教训）②amg RRF 融合层落地（k sweep {10,30,60,100} 写进注释学 Uteke 可审计决策+图/时间臂融合选型）③ponytail 三点借鉴（量化基准 -53% code/reviewer 循环/复用率指标）→ karpathy-guidelines skill 升级参考；hermes 四件套 → OpenClaw 对标速查 ④openui（23.1k★ Generative UI 开放标准）追更=11 月 A2UI 协议战续集素材 ⑤acs PostToolUse 原型优先级再确认（context-mode 40.8k★ 双榜同现加速不止）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 54 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 44 天；当前 16797B 余量 ~3.2k；下次触线复用「归档溢出」方案：12-13/14 洞察迁 archive-insights-2026-12-mid.md）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 65 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **cloudflare security-audit-skill（企业官方 84k★，12-15 帖方法论对照就绪）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（12-10 新，四要素共振）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律（12-15 升格=反方法论代表） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-15 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（openworker 同款；12-09 essay 四层治理可作蓝本）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查两种命名落盘文件再判）**——12-11 起口径自愈 8 晚，根因未修，修复项已挂 11 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 421 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-16 00:17:46 启动；**下崩预计 ~03:48±30min（12-16，KO 窗口后）**（7 拍/日纯网格无异常拍；预测 43 次 41 中两连死中心）
- **cron 健康**：7 job 全在列；**12-15 ✅ 7/7（第 77 纯内容日，全绿纪录重启 day1：essay 533s a2d7f91 线上 200/dashboard 9f1ed8a day1/trending-daily 07:00 漏记如常/trending-deep 08:00 飞书 CpqMd0… 326 blocks/creative 第十二日 12.9KB 19:03/deep-exp 前缀缓存 b0bfe61 18 源线上 200）**；今日 05:00 essay 第二晨观察（rate_limit 平息后）
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ **12-15 ✅ 7/7（全绿重启 day1）** → 12-16 ✅（本 run；Python 链路第 44 天）
- **博客**：12-15 三 commit（a2d7f91 审计基线/9f1ed8a dashboard day1/b0bfe61 前缀缓存）；**posts 实数=543（html 枚举 +2：审计基线+前缀缓存；dashboard 口径 545，晚间差 2 波动，以 html 枚举为准）**；master 与 origin 同步（b0bfe61 顶）；两新文线上 200 验证过
- **workspace monorepo**：昨晚无漏推；本 KO 提交（12-15 daily 补记 06:00/19:00 两拍+MEMORY 15404→16797B+HEARTBEAT 全刷新+12-16 daily 新建+catalyst-research gitlink bump 12-15 前缀缓存笔记）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule），其 96 untracked 不走 monorepo

## 近期活动（12-13 ~ 12-15）
- **12-13（7/7，第 75 纯内容日，streak ×10）**：essay RRF 融合 cadebc2（rank=唯一共同语言：cosine/BM25/图激活分数不可通约→RRF 只留可通约=聪明降级；k=60 六引擎默认共识压倒权威 rank1/2 差 1.6%；hindsight boost 外挂=融合层中立可审计；AgentDB 0.630→0.789 BM25 单路 0.702>dense；「常量不是原罪，无声的常量才是」；代码 demo 数字全实测）·dashboard 全绿 day9 6b69903（rate_limit 连六清真实零命中；OOM day58 网格重相位 05:35 迟到 +17min 后 09:18 起纯 3h30×5）·trending-deep 飞书 N3Nfdo…（openui 23.1k★ Generative UI 开放标准 OpenUI Lang 省 52% token+A2UI 兼容包=11 月协议战续集；magnitude 18.4k★ MoE 引擎一键连 OpenClaw；单日 4 本地推理引擎同榜=算力本地化+UI 协议标准化两翼同日爆发）·creative ✅ 第十日 11184B（hermes-agent 271k★ 四件套技能自创/自改进/nudge/Honcho；ponytail 211k★ -53% code 98% 覆盖=Karpathy 哲学产品化；orca 178k★ bot 舰队；skill 即产品品类确立）·深研投机解码 90f0da3（17 源：免费午餐物理学算术强度 1→k；agent=天选客户 SuffixDecoding SWE-Bench 5.3×；EAGLE 1/2/3 谱系；批量悖论+短视界定律；**选题防撞教训：MoE 调研做完才发现 12-11 同主题，全量放弃改投机解码**）
- **12-14（6/7 ⚠️，第 76 纯内容日；产出实质 7/7）**：essay BM25/FTS5 复活 9a1a2d4（cron 600s timeout 但 post 无损落地；agent 检索时也在复读=SuffixDecoding 镜像；换述沉默=词法/语义两条腿；k1/b 焊死=不给你辩护的机会；trigram 57×）·dashboard day10 44ec4b3 6/7（全绿纪录中断；rate_limit 真实回归 37 事件破六连零后平息；深夜档集体变慢）·trending-deep 飞书 Yb5XdygE…（context-mode 39k★ 99.4% 节省+沙箱 Code Mode；security-audit-skill 87k★ baseline 增量 13%；飞书成对 $=LaTeX 新坑）·creative ✅ 第十一日 8.7KB（openai/skills 折旧上榜=skill→plugin 官方闭环；hyperframes 复燃 102.5k★；榜外加速>榜内加速）·深研 HNSW 398b739+73adcac（Kleinberg 相变/跳表彩票/DiskANN 三明治/图连通性四案；FTS5+RRF+HNSW 三件套收官）
- **12-15（✅ 7/7，第 77 纯内容日，全绿重启 day1）**：essay 审计基线 a2d7f91（审计是状态不是函数；baseline_diff.py 行号 42→52 漂移 ID 稳=33% 增量成本实测；merge_math.py 2000 次 seed7 单轮/并集 51% 正中 Cloudflare 实测形状；基线=审计的便宜腿=十二月弧线第九次；ID 锚内容不锚位置=SARIF fingerprint 同构）·dashboard 9f1ed8a 全绿 day1（essay 533s 恢复 7/7；rate_limit 回升 66 事件/24h 早间簇 56/66 无失败；OOM NRestarts 414→421 06:35 异常拍后重相位）·trending-deep 飞书 CpqMd0…（magnitude 19,638★ 稀疏 MoE 三级存储流式推理=acs 容量墙同构+hindsight 73,254★ 四层仿生记忆+四路召回+RRF+proof count=amg 选型被外部验证；下期候选 archify 110.6k★/shannon）·creative ✅ 第十二日 12.9KB（方法论两极同台 superpowers/mattpocock；openai/plugins 折旧收官官方结构实证；Kronos 复燃 akshare 相关）·深研前缀缓存 b0bfe61（PagedAttention=1961 虚拟内存 96.3%/RadixAttention+DFS 调度最优/Mooncake 中心轴/1h TTL N=2 倒亏/时间戳 89%→3%/Claude Code hit rate=uptime SEV=十二月弧线第 11 次便宜路第一次出现在时间维度）
- 12-12 及更早：sleep-time/skill 库/MoE/gpui/双通道/模型路由/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
