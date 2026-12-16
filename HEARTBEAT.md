# HEARTBEAT.md - 2026-12-17 02:00 KO（**12-16 第 78 纯内容日，7 条 cron 全执行产出实质 7/7（dashboard 口径 day2 6/7 系 12-15 trending-deep edit 失败回溯）——essay 技能方法论战争 39b0dca（协议战争收官才是哲学战争开幕；TTL 租金 vs 买断资产两分法；工具技能 500 tok/视角技能 3-8k tok=光谱是使用频率筛出来的；71 技能实测中位 473 tok；十二月弧线第 12 次=便宜路在知识层）·dashboard fca8dea day2 6/7（rate_limit 归零=风暴结束；口径发现=parent 快照 failover 后重置伪影 run-entry 才是真口径）·trending-deep 飞书 JxlId1d8（context-mode 41.5k★ 字节不进窗口+hindsight 73.9k★ LongMemEval SOTA=amg 直接对标）·creative ✅ 第十三日 8.5KB 新命名第三形态 2026-12-16-github-trending.md·深研 KV 逐出 849d795 18 源（sink 驻留 22.2x/Quest 查询感知 100% vs 3%/Denning 1968 工作集/前缀缓存+逐出+外置索引三维拼图完整）/ Gateway NRestarts=434 12-16 7 拍：03:48 死中心+4 网格+21:47 与 01:17 两拍 +29.7min 互锁 3h29:54=相位 +30min 重锁（day58 模式第二例）·预测 50 次 48 中·下崩 ~04:47±30min（12-17 正卡 essay 05:00 窗口）· rate_limit 归零确认 · MEMORY.md 16797→16705B（12-16 条目+洞察入、12-13 条目轮出、12-13/14 洞察迁 archive-insights-2026-12-mid.md=归档溢出方案首次执行）·posts 实数=545（+2 技能方法论+KV 逐出；html 枚举为准）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（GitHub 创新点晚间分析）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ rate_limit 风暴结束（12-16 全日归零确认）**：12-14 晨 37 事件→12-15 口径 66 事件（存疑：12-14 log 已轮转无法复验，broad grep 命中均系 edit-failed payload 假阳性）→12-16 0 真实事件+12-17 00:00~02:00 零命中；升级条件不变=三连 lane error 才 failover 复盘
- ✅ essay 产出连续 19 日（11-28~12-16 post 全落地）；**⚠️ 今日 05:00 essay 风险窗：下崩预计 ~04:47±30min 正卡 essay 窗口（参照 11-27/12-14 timeout 案例），如 timeout 先查 Gateway 代龄再归因 rate_limit**
- **✅ out 计数器口径已恢复**（12-10 起；12-16 新发现=parent 快照在 glm-5.1→flash failover 后重置为伪影，run-entry 口径为准）
- **⚠️ dashboard 观察口径弱点（根因未修，口径自愈 9 晚）**：12-11 起连续判对 creative；**12-16 起 creative 落盘出现第三种命名（2026-12-16-github-trending.md，此前两种 github-creative-*.md / github-trending-analysis-*-evening.md）**；提示词修复（「查三种命名的落盘文件再判」）仍未落地，已挂 12 个 KO 窗口；「人工处理」标志可能是假警报，勿据此调度
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=434（12-17 02:00；427→434，+7/24h）**；12-16 拍 03:48（死中心命中昨日预测）/07:18/10:48/14:18/17:48 纯网格→**21:47:41 与 12-17 01:17:41 连续两拍 +29.7min 迟到且互锁 3h29:54=网格相位 +30min 重锁（day58 重相位模式第二例，非随机异常）**；**累计 50 次 48 中**（死中心 1+网格 4+边缘 2）。当前代 12-17 01:17:47 起（02:00 时龄 ~42min），**下崩预计 ~04:47±30min（12-17 早晨，正卡 essay 05:00 窗口）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（log `time` 字段已是 CST 但 `_meta.date` 为 UTC，跨文件以 `time` 为准；详见 TOOLS.md 永久规则）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因 V8 堆）
- **MEMORY.md 16705B（红线 20k 余量 ~3.3k ✅ 归档溢出方案生效）**：本 KO 净-92B——12-16 条目+洞察入、12-13 条目轮出、12-13/14 洞察全量迁 archive-insights-2026-12-mid.md（该方案首次执行，下次触线候选=12-15/16 洞察外移）；Python 行级替换链路第 45 天
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（12-17 02:00）：mem avail **931MB**（当前代 42m 龄）/ 磁盘 69% / uptime 238d / load 0.18（KO 瞬时）

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；7 拍/24h+预测 50 次 48 中+5s 自愈+相位重锁模式证据链完整；essay 50f3658/5252953 取证博文可引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 96 项**（exploration-notes 95+code 1；单篇最新 12-16 KV 逐出 8e4c943 已 commit+gitlink bump 53e766c；批量 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第二十周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计；**nod 试装（掉出周榜 12-07）→按 12-06 快照评估或降档**（6,672★ f/s 0.143；审批门粒度 vs OpenClaw ask-before-external-action）

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **12-16 落点（KV 逐出+trending-deep+creative）**：①**hindsight 对标排期再强化**（73.9k★ LME SOTA，benchmarks.hindsight.ai per-model 表 vs amg 0.732 banked；trigram 双表分工+reflect/mental-models 概念入 amg roadmap）②**acs 容量墙第二解法=字节不进窗口**（输出层拦截：沙箱 Code Mode+per-project SQLite FTS5；与前缀缓存互补=热路径缓存/冷数据外置索引——与 12-14 落点②合并执行）③**KV 三维拼图对照笔记**（前缀缓存=时间/逐出=内存/外置索引=容量，「只为会被消费的数据付费」=amg write-time filtering 推理层同构）④creative 命名第三形态入 dashboard 误报修复（升级为查三种命名）⑤essay 观点可复用（TTL 租金 vs 买断资产两分法/71 技能光谱实测方法）
- [ ] **12-15 落点（审计基线+前缀缓存+trending）**：①hindsight vs amg 对标排期（四路召回+RRF 同构被外部验证；proof count→置信度可审计化；先核判分口径）②Kronos 金融 K 线基础模型×akshare 评估=Kronos-mini 原型待办激活③superpowers vs mattpocock=skill 哲学层素材，karpathy-guidelines 升级参考④openai/plugins 官方多表面结构→plugin 格式跟进（并入 12-12 sf-skills 项）⑤「API 层记忆=TTL 租金」对照 OpenClaw/amg：cache-safe prompt 设计（静态前缀在前可变在后）可作 essay 候选
- [ ] **12-14 落点（HNSW+trending+creative）**：①**amg 稠密臂落地三件**（ef sweep 五行脚本/连通分量 assert 进测试/出度监控——HNSW 笔记 next actions 1/2 直转，配合 12-13 RRF k sweep）②acs PostToolUse 原型参考 context-mode（deny+回填模板+沙箱+FTS5）③healthcheck skill 加 JSON 产物+baseline.json 增量模式（对照 security-audit-skill 13% 单位；12-15 审计基线帖方法论已就绪）④「榜外加速>榜内加速」观察窗口入 trending 纪律 ⑤hyperframes 复燃追更（105.6k★）
- [ ] **12-04 creative 规则**：伪影指纹判读（f/s>0.3 且 pushed>7d=信号作废待翻案）并入 trending 纪律；「数据从源头来」双通道入知识层设计
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 55 天 ⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续 45 天；当前 16705B 余量 ~3.3k；归档溢出方案已验证可行，下次触线候选=12-15/16 洞察外移或 12-09~10 条目合并）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 66 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：**ponytail（懒惰纪律 skill 213k★ 方法论第三极）** / **cloudflare security-audit-skill（企业官方 84k★，12-15 帖方法论对照就绪）** / **nod（掉出周榜，快照评估）** / **plannotator（🔴）** / **astryx 30 分钟轻试装** / **minimax-code harness 试跑（12-10 新，四要素共振）** / BugHunter 试装三件套（681 patterns 标杆） / firecrawl Local 单二进制+Keyless（12-04 钩子）/ mattpocock/skills 编排纪律（12-15 升格=反方法论代表） / tailcat / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / CLI-Hub meta-skill / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / n8n nod / obsidian-skills / stitch-skills / meta/astryx
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~12-16 连续错开 ✅）**
- [ ] **MCP 安全清单+tool 哈希锁** · **OpenShell 小范围试点**（openworker 同款；12-09 essay 四层治理可作蓝本）；A2UI 安全三新原语并入 MCP 安全清单
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）
- [ ] **dashboard creative 误报提示词修复（查三种命名落盘文件再判）**——口径自愈 9 晚，根因未修，已挂 12 个 KO 窗口 ⚠️

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 422 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 12-17 01:17:47 启动；**下崩预计 ~04:47±30min（12-17，正卡 essay 05:00 窗口）**（7 拍/日：死中心 1+网格 4+相位重锁 2；预测 50 次 48 中）
- **cron 健康**：7 job 全在列；**12-16 ✅ 7 条全执行（第 78 纯内容日：essay 39b0dca 05:07 线上 200/dashboard fca8dea 06:07 day2 6/7/trending-daily 07:00 漏记如常（判读留给 12-17 06:00 dashboard）/trending-deep 飞书 JxlId1d8 196 blocks/creative 第十三日 8.5KB 19:02 新命名第三形态/deep 849d795+笔记 8e4c943 20:06/KO 074d199）**；今日 05:00 essay=归零后第二晨+OOM 风险窗双观察
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ 11-28~12-02 ✅×5 → 12-03 6/7（creative ❌ rate_limit）→ **12-04~13 ✅ 7/7 ×10** → 12-14 ⚠️ 6/7（essay timeout 产出无损）→ 12-15 ✅ 7/7 → **12-16 ✅ 7 条全执行（产出实质 7/7；dashboard 口径 day2 6/7）** → 12-17 ✅（本 run；Python 链路第 45 天）
- **博客**：12-16 三 commit（39b0dca 技能方法论/fca8dea dashboard/849d795 KV 逐出）；**posts 实数=545（html 枚举 +2）**；master 与 origin 同步（849d795 顶）；新文线上 200 验证过
- **workspace monorepo**：昨晚 53e766c 已推无漏推；本 KO 提交（MEMORY+HEARTBEAT+12-17 daily 新建+12-16 daily 补记 19:00 creative 拍与既有 16 行未提交增量+archive-insights-2026-12-mid.md 新归档）；trending evening 报告与 daily-posts 草稿按惯例保持 untracked；catalyst-research 为独立 .git（submodule），其 96 untracked 不走 monorepo

## 近期活动（12-14 ~ 12-16）
- **12-16（✅ 7 条全执行，第 78 纯内容日）**：essay 技能方法论战争 39b0dca（superpowers 338k★ 完整方法论 vs mattpocock 347.7k★ 反方法论首次同台；71 技能光谱实测中位 473 tok 61%<600；摊销回本 4 次；TTL 租金 vs 买断资产；十二月弧线第 12 次）·dashboard fca8dea day2 6/7（rate_limit 归零；parent 快照 failover 重置伪影发现）·trending-deep 飞书 JxlId1d8 196 blocks（context-mode 41.5k★ 输出层拦截 99.4%+Code Mode；hindsight 73.9k★ LME SOTA=amg 对标；瓶颈移到上下文与记忆经济学）·creative 第十三日 8.5KB 新命名第三形态（context-mode 产品化/hindsight/LangBot）·深研 KV 逐出 849d795（sink 驻留 22.2x/H2O 20%≈全量/Quest 100% vs 3%/KIVI 2-bit/MLA -93.3% 拆账/Denning 1968；三维拼图完整）
- **12-15（✅ 7/7，第 77 日，全绿重启 day1）**：essay 审计基线 a2d7f91（审计是状态不是函数 state×diff→复利；ID 锚内容不锚位置=SARIF 同构；多轮=采样 2000 次 51% 正中 Cloudflare）·dashboard 9f1ed8a day1（essay 533s 恢复）·trending-deep 飞书 CpqMd0（magnitude MoE 三级存储/hindsight 四路召回+RRF=amg 外部验证）·creative 第十二日 12.9KB（方法论两极同台/openai-plugins 折旧收官/Kronos 复燃）·深研前缀缓存 b0bfe61（PagedAttention/RadixAttention/Mooncake/TTL=租金）
- **12-14（6/7 ⚠️，第 76 日；产出实质 7/7）**：essay BM25/FTS5 9a1a2d4（cron timeout 产出无损；词法/语义两条腿；trigram 57×）·dashboard day10 6/7（rate_limit 回归 37 事件后平息）·trending-deep 飞书 Yb5XdygE（context-mode/security-audit-skill；飞书成对 $=LaTeX 新坑）·creative 第十一日 8.7KB（openai/skills 折旧上榜/榜外加速>榜内加速）·深研 HNSW 398b739（Kleinberg 相变/DiskANN/连通性四案）
- 12-13 及更早：RRF/投机解码/sleep-time/skill 库/MoE/gpui/双通道/模型路由/A2UI 协议战争等——详见当日 daily 与 MEMORY 链条
