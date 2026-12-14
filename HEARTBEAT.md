# HEARTBEAT.md - 2026-12-15 02:00 KO（**12-14 6/7 ⚠️（第 76 纯内容日；产出实质 7/7，essay cron 600s timeout 但 post 9a1a2d4 无损落地）——essay BM25/FTS5 复活 9a1a2d4（agent 检索时也在复读=SuffixDecoding 镜像/identifier=IDF 甜点区/换述沉默=两条腿/k1b 焊死=不给你辩护的机会/trigram 57×）·dashboard day10 44ec4b3 全绿纪录中断（🔴rate_limit 真实回归 37 事件/9 run 00:47→06:00 三模型全中破六连零；深夜档集体变慢与风暴重合）·trending-deep 飞书 Yb5XdygE…（context-mode 39k★ 99.4% 节省+沙箱 Code Mode；security-audit-skill 87k★ baseline 增量 13% 单位；⚠️飞书成对 $=LaTeX 内容蒸发新坑）·creative ✅ 第十一日（openai/skills 折旧上榜=skill→plugin 官方闭环；hyperframes 复燃 102.5k★；榜外加速>榜内加速新方法论）·深研 HNSW 398b739 24 源线上 200（Kleinberg 相变/跳表彩票/DiskANN 三明治/图连通性=无人维护的隐式不变量；FTS5+RRF+HNSW 三件套收官）/ Gateway NRestarts=420 拍 02:48（死中心正中）/06:35（异常+17.9min，连续两日晨间异常拍与 rate_limit 时段重叠）/09:48/13:18/16:48/20:18/23:48=7 拍/24h（后 5 拍纯 :18/:48 网格 3h30）·昨日预测 02:48±30 死中心（实际 02:48:13；累计 42 次 40 中）·下崩 ~03:18±30min（12-15）· MEMORY 16280→15404B（本 KO 净-876B：12-14 条目入+12-11/12 与 12-04~08 条目合并+12 月上中旬洞察 9 条归档 archive-insights-2026-12-early.md；红线余量 ~4.6k 恢复）·posts 实数=541（+2 BM25 9a1a2d4+HNSW 398b739；dashboard 口径 542 差恒定 1）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- 🔴 **rate_limit 真实回归（12-14 晨）后已平息**：37 事件/9 run 00:47→06:00 三模型全中，破六连零纪录（事件聚心跳拍点+job 启动，essay×15 最重，KO×4）；12-15 00:00~02:00 复查 0 命中=风暴过；升级条件不变=三连 lane error 才 failover 复盘；观察下次心跳窗口是否复发
- ⚠️ essay 产出连续 17 日（11-28~12-14 post 全落地）但 12-14 cron 600s timeout（announce 未发；根因三连：glm-5.1 rate_limit×15+exec preflight 拒 python3 demo×2+edit 并行块失败×1）——产出无损但 cron 层中断；11-27 timeout 成因仍开放
- **✅ out 计数器口径漂移已恢复**（12-10 dashboard：essay 38.3k/deep 40.3k/KO 46.5k 完整计数，out 对比恢复可用）
- **⚠️ dashboard 观察口径弱点（第 6 晚误报后口径自愈）**：12-11 06:00 ed357d6 首次判对（报「creative 产出恢复 319s ok 11.7KB 落盘 挂起项解除」）；但根因未修（按 cron 时长/out 计数推断产物、未查 memory/ 落盘文件、两种命名 github-creative-*.md / github-trending-analysis-*-evening.md），**提示词修复（「查两种命名的落盘文件再判」）仍未落地，已挂 10 个 KO 窗口（口径自愈 7 晚）**；「人工处理」标志本身可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=420（12-15 02:00；413→420，+7/24h）**；12-14 拍 02:48/06:35/09:48/13:18/16:48/20:18/23:48=**7 拍/24h**（02:48 死中心；06:35 异常拍 +17.9min 后 5 拍纯 :18/:48 网格 3h30；**连续两日晨间各一异常拍（05:35/06:35）与 rate_limit 风暴时段重叠，待观察**）；**昨日预测 ~02:48±30min 正中（实际 02:48:13 死中心；累计 42 次 40 中）**。当前代 12-14 23:47:47 起（02:00 时龄 ~2h13m），**下崩预计 ~03:18±30min（12-15，本 KO 窗口后）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 15404B（红线 20k 余量 ~4.6k 恢复）**：本 KO 净-876B 主动压缩——12-14 条目入、12-11/12 与 12-04~08 条目合并、12 月上中旬洞察 9 条（12-03~12）全量迁 memory/archive-insights-2026-12-early.md 留压缩版；Python 行级替换链路第 43 天
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-15 02:00）：mem avail **697MB**（当前代 2h13m 龄）/ 磁盘 69% / uptime 236d / load 0.20

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h 主干 3h30+预测 40 次 38 中+5s 自愈证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（含 12-09~13 笔记；12-14 HNSW 笔记已单独 commit 73adcac（submodule gitlink 已 bump）；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第十八周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-13 落点（投机解码+trending+creative）**：①**全量标题扫描法入深研选题纪律**（ls -t posts/*.html 全量过目>关键词猜测；MoE 调研做完才发现 12-11 同主题覆盖、全量放弃的教训）②amg RRF 融合层落地（k sweep {10,30,60,100} 写进注释学 Uteke 可审计决策+图/时间臂融合选型）③ponytail 三点借鉴（量化基准 -53% code/reviewer 循环/复用率指标）→ karpathy-guidelines skill 升级参考；hermes 四件套（技能自创/自改进/nudge 持久化/Honcho 用户建模）→ OpenClaw 对标速查 ④openui（23.1k★ Generative UI 开放标准+@openuidev/a2ui 兼容包）追更=11 月 A2UI 协议战续集素材 ⑤acs PostToolUse 原型优先级再确认（context-mode 38.3k★ +1,274/日未衰减）
- [ ] **12-12 落点（sleep-time+trending+creative）**：①**copy-verify-swap 三步写入纪律补进 AGENTS.md 心跳记忆维护**（梦中纠错论文核心：判断归模型、结构归代码；心跳=朴素 dreaming 缺防写坏一步）+ amg 夜间 sleep-time 整固 cron 与论文对表（amg next 已有候选）②hindsight（70,794★ LME SOTA）vs amg 对标排期（先核判分口径）+ amg full-500 加 3-5 种子 sweep 报告模式（种子方差=审计）③agent-context-store PostToolUse 拦截原型（context-mode fail-open hook+「拒绝即引导」）④worldmonitor MCP 试玩（93k★ 零 key Ollama）⑤sf-skills plugin 格式跟进（skill→plugin 封装跃迁；Claude Code marketplace.json 协议=企业事实标准）
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控——HNSW 笔记 next actions 1/2 直转，配合 12-13 RRF k sweep）②acs PostToolUse 原型参考 context-mode（PreToolUse deny+回填正确调用模板+沙箱 Code Mode 只放 stdout≤16KB+per-project SQLite FTS5）③healthcheck skill 加 JSON 产物+baseline.json 增量模式（对照 security-audit-skill 13% 单位；对照 11-12 codex-security 笔记）④博客候选「AI 审计的基线与增量」（需查重）⑤「榜外加速>榜内加速」观察窗口（近期落榜高日增名单，ponytail +1,658/d 案例）入 trending 纪律 ⑥hyperframes 复燃追更（102.5k★，10-24 首挖 11 月 Studio 驱动）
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
- [ ] **dashboard creative 误报提示词修复（查两种命名落盘文件再判）**——12-11 起口径自愈（连续三日判对+day9 ✅creative 第三晚产出），根因未修，修复项已挂 10 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 420 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-14 23:47:47 启动；**下崩预计 ~03:18±30min（12-15，KO 窗口后）**（7 拍/日；06:35 异常拍后纯 3h30 网格；预测 42 次 40 中）
- **cron 健康**：7 job 全在列；**12-14 6/7 ⚠️（第 76 纯内容日；essay cron 600s timeout 但 post 9a1a2d4 05:05 落地线上 200 产出无损/trending-daily 07:00 59s ok 漏记如常/dashboard 44ec4b3 day10/trending-deep 飞书 Yb5XdygE…（三投递幂等零重做）/creative 第十一日 8.7KB/deep 398b739 HNSW post 线上 200）**；今日 05:00 essay 常规盯哨（rate_limit 风暴后首晨，重点观察）
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15 ✅（本 run；Python 链路第 43 天）
- **博客**：12-14 四 commit（9a1a2d4 BM25/44ec4b3 dashboard day10/73adcac 笔记/398b739 HNSW 深研）；**posts 实数=541（html 枚举 +2：BM25+HNSW；dashboard 口径 542 差恒定 1）**；master 与 origin 同步（398b739 顶）；两新文线上 200 验证过；essay 三投递+trending-deep 三投递均幂等零重做
- **workspace monorepo**：昨晚 20:07 两 commit（46f4504 submodule bump+ca69dbb 晚间闭环）漏推，本 KO 先补 push 后再提交本窗改动（MEMORY 16280→15404B+HEARTBEAT+12-15 daily 新建+洞察归档新文件；TOOLS $ 坑规则更新=本地不入库）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule），其 96 untracked 不走 monorepo

## 近期活动（12-12 ~ 12-14）
- **12-13（7/7，第 75 纯内容日，streak ×10）**：essay RRF 融合 cadebc2（rank=唯一共同语言：cosine/BM25/图激活分数不可通约→RRF 只留可通约=聪明降级；k=60 六引擎默认共识压倒权威 rank1/2 差 1.6%；hindsight boost 外挂=融合层中立可审计；AgentDB 0.630→0.789 BM25 单路 0.702>dense；「常量不是原罪，无声的常量才是」；代码 demo 数字全实测）·dashboard 全绿 day9 6b69903（rate_limit 连六清真实零命中；OOM day58 网格重相位 05:35 迟到 +17min 后 09:18 起纯 3h30×5）·trending-deep 飞书 N3Nfdo…（openui 23.1k★ Generative UI 开放标准 OpenUI Lang 省 52% token+A2UI 兼容包=11 月协议战续集；magnitude 18.4k★ MoE 引擎一键连 OpenClaw；单日 4 本地推理引擎同榜=算力本地化+UI 协议标准化两翼同日爆发）·creative ✅ 第十日 11184B（hermes-agent 271k★ 四件套技能自创/自改进/nudge/Honcho；ponytail 211k★ -53% code 98% 覆盖=Karpathy 哲学产品化；orca 178k★ bot 舰队；skill 即产品品类确立）·深研投机解码 90f0da3（17 源：免费午餐物理学算术强度 1→k；agent=天选客户 SuffixDecoding SWE-Bench 5.3×；EAGLE 1/2/3 谱系；批量悖论+短视界定律；**选题防撞教训：MoE 调研做完才发现 12-11 同主题，全量放弃改投机解码**）
- **12-12（7/7，第 74 纯内容日，streak ×9）**：essay gpui 确定性 UI 3311a27（gpui 0.3 无 VDOM 声明式：声明树+直画 GPU 状态=保留vs立即二十年战争第三答案；TestScheduler 可播种时钟=把对冲升级成定位，与 amg 未播种 random、node --test 重跑教训两面共振；明码 patch 表=fork 钉 rev 供应链透明；Delta ACP 桌面地基选原生 Rust）·dashboard 全绿 day8 b031ee1（rate_limit 连五清；OOM day57 7/7 全中网格；creative 连续第二晚产出挂起项关闭）·trending-deep 飞书 BU2xdxtn…（hindsight 70,794★ LME SOTA=amg 同基准直接竞品；context-mode 36,772★ 省 99.4% 上下文字节=acs 对标；RRF 双仓共同融合算法）·creative ✅ 第九日 14391B（worldmonitor 93k★ 开源 Palantir 全端分发/sf-skills 官方 plugin 捆绑=skill→plugin 第二次封装跃迁/PraisonAI handover 四件套；方法论层反加速 vs 品类层减速分化）·深研 sleep-time compute 507dec0（18 源：梦中纠错 Pokémon 悬崖/记忆 ROI Opus+0.27 vs Sonnet+0.034/copy-verify-swap 写入纪律/诚实账 wiki 膨胀 1.77x 无生产级受控证据；AGENTS.md 心跳维护=朴素 dreaming 缺 copy-verify-swap）
- **12-14（6/7 ⚠️，第 76 纯内容日；产出实质 7/7）**：essay BM25/FTS5 复活 9a1a2d4（cron 600s timeout 但 post 无损落地；agent 检索时也在复读=SuffixDecoding 镜像；换述沉默=词法/语义两条腿；k1/b 焊死=不给你辩护的机会；trigram 57×）·dashboard day10 44ec4b3 6/7（全绿纪录中断；rate_limit 真实回归 37 事件破六连零后平息；深夜档集体变慢）·trending-deep 飞书 Yb5XdygE…（context-mode 39k★ 99.4% 节省+沙箱 Code Mode；security-audit-skill 87k★ baseline 增量 13%；飞书成对 $=LaTeX 新坑）·creative ✅ 第十一日 8.7KB（openai/skills 折旧上榜=skill→plugin 官方闭环；hyperframes 复燃 102.5k★；榜外加速>榜内加速）·深研 HNSW 398b739+73adcac（Kleinberg 相变/跳表彩票/DiskANN 三明治/图连通性四案；FTS5+RRF+HNSW 三件套收官）
- 12-11 及更早：MoE/技能库/凭证托管/全双工/ETH 验证上移/TTT/双通道/模型路由/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
