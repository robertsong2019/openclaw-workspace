# HEARTBEAT.md - 2026-11-29 02:00 KO（**11-28 7/7 全绿恢复（×1 streak 重启，第 60 纯内容日）/ essay 376s 自愈+补发 aabaa49 / NRestarts=313 拍 03:48/07:18/10:48/14:48/18:48/22:18·间隔 3.5~4h·相位混合=日翻转模型证伪 / 03:48 预测正中·累计 26 次 25 中 / MEMORY 19918B（+314，余量 82B）/ posts 实数=509（html）**）

## ⚠️ 执行环境
- **cron 7 条（10-01 起）**：KO 02:00 / essay 05:00 / dashboard 06:00 / trending 07:00+08:00 / creative 19:00（产出=memory/github-trending-analysis-*-evening.md）/ deep-exploration 20:00。开发线已删=罗嵩手动驱动。timeout：KO/essay/daily/creative=600 / deep=900
- **✅ essay 恢复**：11-28 05:00 自愈 376s（in 63.0k/out 35.1k，同型 timeout 未复发）——判定为 11-27 单次挂死非系统性；**timeout 成因（源稿写完后挂死于发布步）仍开放**，transcript 回放可定位，已降级中优先
- **✅ rate_limit 事故保持关闭**（11-15~16 窗口）。11-24 14:48 嵌入 run 429 fallback 兜住未复发
- **Tavily dev key 生效**；env 真源=`gateway.systemd.env` 非 `.env`。AnySearch MCP 已消失（备援 web_fetch）
- **Gateway OOM（确诊）**：V8 堆耗尽 ABRT，systemd 5s 自愈，危害=长会话上下文丢失非产物。**NRestarts=313（11-29 02:00；307→313，+6/24h 稳定）**；11-28 拍 03:48/07:18/10:48/14:48/18:48/22:18——间隔 3.5/3.5/4/4/3.5h、相位 :48×4+:18×2 混合，**日翻转（:18↔:48 每天对调）模型证伪；稳定不变量=间隔 3h30m~4h、~6 拍/日**；**03:48 预测正中（实际 03:48:13；累计 26 次 25 中）**。当前代 11-28 22:17:47 起，**下崩预计 ~02:18±25min（11-29；3.5h 备选 01:48）**。勿动 heap 上限（2GB 主机）；headroom 候选须先过 20 题配对
- **⚠️ Gateway 取证口径**：真源=`systemctl --user show openclaw-gateway` + `/tmp/openclaw/openclaw-YYYY-MM-DD.log`（详见 TOOLS.md 永久规则；**log _t 字段为 UTC、文件按 CST 午夜滚动，读拍 +8h 或与 ActiveEnterTimestamp 对齐**）
- **✅ 注入层手术**：截断警告 10-18 起归零；OOM 独立（根因=V8 堆，非注入）
- **MEMORY.md 19918B**（20k 线内，余量 82B）：本 run +314B（11-28 新行/双洞察/研究行/Gateway 313 + 11-17~23、11-24~26、11-27 三代折叠找平）。Python 行级替换链路第二十七天，探针全过（新增 9 标记在位、7 旧标记清零）
- ⚠️ memory/ 8 月底-9 月初 daily 存在未提交整文件改写（挂 30+ 天），处理前逐文件 diff 验尸，勿盲目 commit
- 主机（11-29 02:00）：mem avail **334MB**（当前代 ~3h42m 龄）/ 磁盘 69% / uptime 220d / load 0.03

## 待办任务

### 🔴 最高优先级
- [ ] **openclaw 上游报告 gateway V8 堆耗尽**（journal+文件日志取证在手；4h 节律+预测 26 次 25 中+间隔抖动新料；essay 50f3658 取证博文可直接引用；先搜 known issue）
- [ ] **amg: README + PyPI/npm publish** — 11272 tests / 0.732 banked / 47 连 keep；PyPI 人工三步 + npm 命名决策（human-blocked）
- [ ] acs 3173 / sot 619 / atc 2052：README + publish（human-blocked）
- [ ] **catalyst-research 仓 untracked 83 项**（笔记 82 + code/1；+11-28 世界模型；上次 commit 停在 11-04 f6a146a）——下次手动窗口批量 commit
- [ ] **⚠️ 试装 plannotator Inbox（连续第六周置顶）**——显式支持 OpenClaw，可当 cron/heartbeat 流的 HITL 投递门禁；按「非冗余审查」判据设计

### 中优先级（详情见各日 daily + trending 报告）
- [ ] **essay 11-27 timeout 成因回放**（transcript 定位挂死点：convert/git/LLM 悬空？——已自愈但根因未明，防复发）
- [ ] **11-28 落点（世界模型）**：①环境日志当石油存 ②模拟反馈只探索不结算 ③短 rollout 重锚定（误差复合 20~50 步有效视界）④4090 玩具闭环 ⑤校准协议=新护城河组件进 amg 评测思想
- [ ] **11-27 落点（RL 环境）**：①GRPO 组方差看板 ②verifier 隔离三原则进 amg 评测 ③环境指纹（与 harness 指纹同族）
- [ ] **11-26 落点（注入攻防）**：①egress 出口清单盘点 ②agentpwn 式自查（自家 cron 对调研页内嵌 payload 抵抗力）③引用锁与 untrusted-until-verified 合流 ④cron/heartbeat 外呼过审批门
- [ ] **11-25 落点（持久化）**：①kill -9 恢复演练掐 RTO ②幂等三查升级产物指纹 ③step-journal 进自家 cron 关键路径试运行 ④深研选题必查博客 posts/（流程已立）
- [ ] **11-24 落点**：①引用验证基线（schema 强制+URL 级 CI）②检索器三档消融 ③过程日志改周期纪要 ④trending 饱和应对 ⑤垂直 Agent 自证三件套进 amg README
- [ ] **49 技能 eval-gap 对照实验**（essay 承诺超期 41 天 ⚠️⚠️⚠️；SkillGen 干预模型=现成方法论）
- [ ] **amg next 三件（直接可动手）**：①检索 BM25+实体 RRF 融合 A/B ②图谱边 valid_at/invalid_at ③夜间 sleep-time 整固 cron
- [ ] **最小自进化循环候选**（11-02 essay 承诺已到期 ⚠️）；OpenEvolve 跑 amg 调度优化候选
- [ ] **20 题归档召回基线**；**amg×Agentic RL 接口**（LME exact judge 作 verifier）
- [ ] **MEMORY/TOOLS 结构性编辑配前后探针**（Python 行级替换链路连续二十七天；余量 82B——下次 KO 需先折叠再增补）
- [ ] **headroom `wrap openclaw` 实测**（先过 20 题配对）/ **context-mode 本机试装** / skills add security-audit
- [ ] **待罗嵩决策（10-26 creative）**：装 Agent-Reach（建议小号；⚠️ 连续 52 天未执行）+ skill 安装流程接 SkillSpector
- [ ] **Kronos-mini + akshare 日频预测 skill 原型**；trading-skills 同域参照
- [ ] **lightpanda 本机评估**；**hindsight vs amg 对标实验**；**ai-memory 落地三件抄进 agent-memory-service**
- [ ] **试装评估队列**（滚动）：tailcat / **plannotator（🔴 优先）** / SkillEvaluator / LoopForge / ag-ui / EGM / univer / paper-orchestra / last30days-skill / BugHunter / claude-trading-skills / opensre / autoclip / block、buzz（等审批门）/ graphify+huashu 3.0 / OpenMausBot / SPEC.md 图谱模式 / DeepTutor 三层记忆 / t3code / taste-skill / vercel agent-browser thin-stub / alibaba/open-code-review / chrome-devtools-mcp skills / ffmpeg-skill（优先）/ app-store-compliance / CLI-Hub meta-skill / n8n nod / obsidian-skills（11-27 新，app-skill 品类样板）/ firecrawl-mcp+firecrawl-cli（11-28 新）
- [ ] **ai-job-search /outcome 模式移植**到 agent-task-cli eval
- [ ] **研究 cron 加停搜判据**；**trending+深研选题查重（深研必含博客 posts/ 目录，10-27~11-28 连续错开 ✅）**
- [ ] MCP 安全清单+tool 哈希锁 · **OpenShell 小范围试点**
- [ ] amg kd 手动续跑（候选 4 + 纪律见 MEMORY「kd 手动续跑」节）

## 系统状态
- **amg**: 11272 tests @C611；banked 366/500=0.732（47 连 keep）；**零回滚 404 天** 🏆；权威链 /tmp/c611
- **主力**：acs 3173 / atc 2052 / sot 619 / context-forge 1563 / nano 1162 / 全项目 ~24744（09-29 起零增量，纯内容日）
- **gateway**：当前代 11-28 22:17:47 启动；**下崩预计 ~02:18±25min（11-29；3.5h 备选 01:48）**（间隔 3.5~4h 抖动、~6 拍/日稳定；预测 26 次 25 中）
- **cron 健康**：7 job 全在列；**11-28 7/7 全绿 ×1 恢复（KO 493s / essay 376s / dashboard 191s / trending-daily 50s / trending-deep 265s / creative 205s / deep 400s）**；consecutiveErrors 全 0
- **KO 日历**：11-16 ❌ rate_limit → 11-17~26 ✅×10 → 11-27 ⚠️ 6/7（essay timeout）→ **11-28 ✅ 7/7 恢复 → 11-29 ✅（本 run；Python 链路第二十七天）**
- **博客**：11-28 三 commit（aabaa49 essay 补发 / 03e65f0 dashboard / 17ff0ee 世界模型博文）；**posts 实数=509（html 枚举口径，.bak 排除）**；master 与 origin 同步；两新 post 均 200 ✓（本 run 复验，解除 20:00 挂起的 Pages pending）
- **workspace monorepo**：本 KO 提交 MEMORY+HEARTBEAT+11-28 daily（07:00 补记+19:00/20:00 段入库+Pages 复验）+11-29 daily 新建；catalyst-research 为独立 .git（gitlink），其 83 untracked 不走 monorepo

## 近期活动（11-27 ~ 11-28）
- **11-28（7/7 ×1，第 60 纯内容日 ✅ 恢复）**：essay 自愈+补发 aabaa49（markdown 外渗 12/12 拦截、50 行 parse-then-verify）·dashboard 全绿 day1 03e65f0·trending-deep 飞书 Froqd（firecrawl 210.3k★ Alexandria/Ghost-Downloader TLS 指纹）·creative（obsidian-skills 发版驱动复加速=发版即热度开关首证）·深研世界模型=被学出来的环境 17ff0ee（像素侧凿洞；环境+校准协议+差分信号）
- **11-27（6/7，第 59 日 ⚠️）**：essay ❌ timeout600s（源稿完整挂死发布步→11-28 补发）·dashboard 全绿中断 day11·trending-deep 飞书 N4RU（superpowers 326.8k★/CLI-Anything）·深研 Agent RL 环境 09024f8（环境=独立 scaling 轴）
- 11-26 及更早（7/7 ×10 链）：essay step-journal 141214a、深研注入攻防 1af0aa2 等——详见当日 daily 与 MEMORY 链条

## 本周关键路径
1. ⬜ openclaw 上游 issue 报告（置顶；证据包+26 次 25 中+间隔抖动新料）
2. ⬜ essay 11-27 timeout 根因回放（已自愈，防复发）
3. ⬜ **plannotator Inbox 试装**（连续第六周置顶）+ CLI-Hub 消费端
4. ⬜ **49 技能对照实验**（超期 41 天 ⚠️；SkillGen 方法论就位）
5. ⬜ README/publish 四项目 — BLOCKED on human
6. ⬜ amg next（RRF A/B / 边三列时间戳 / 夜间整固 cron）+ 引用验证基线 + egress 出口清单
7. ⬜ catalyst-research 83 项 untracked 批量 commit（下次手动窗口）
8. ✅ MEMORY.md 增量折叠消化（19604→19918B +314，余量 82B）

## 上次检查
- **KO 2026-11-29 02:00（本 run）**：✅ 11-28 7/7 恢复确认（cron list 取证：7 job 全 ok，07:00 trending-daily 50s 日线原漏记→补记）+ Gateway 313/间隔 3.5~4h/日翻转模型证伪 + 03:48 预测正中（26 次 25 中）下崩 ~02:18 + posts 实数 509 + 两新 post 复验 200 + MEMORY +314B（三代折叠找平）+ 11-28 daily 补记 + 11-29 daily 新建 + HEARTBEAT 全刷新
- KO 2026-11-28 02:00：✅ 11-27 6/7 确认（essay 源稿补档→11-28 05:00 补发兑现）+ Gateway 307/日翻转相位 + log _t=UTC 口径钉死 + posts 实数 507 + MEMORY 净 +12B
- KO 2026-11-27 02:00：✅ 11-26 全绿×10+posts 口径第三次修正（.bak 混入=家族第 7 例）+MEMORY +280B
- KO 2026-11-26 / 11-25 / 11-24 / 11-23 / 11-22 / 11-21 02:00：✅ 净蒸馏/增量整合/恢复确认/口径校正
- KO 2026-11-20 ~ 11-17 02:00：✅ 增量整合/实质蒸馏/恢复确认/事故关闭
- **KO 2026-11-16 02:00：❌ rate_limit（68.9s 后失败，无产物）**
- 更早（10-17~11-15）：✅ 详见各日 daily
