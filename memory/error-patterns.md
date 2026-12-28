# Error Patterns

### 2026-07-06 Duplicate class name silently shadowing tests (Occurrence: 1)
- **场景:** test_memory_graph.py had two `class TestBiTemporalValidity` definitions
- **错误:** 88 test methods in the first class never ran — Python class shadowing is silent
- **根因:** No linting check for duplicate class names; copy-paste of class header without renaming
- **修正:** Renamed first instance to `TestAdaptiveRetrieval`
- **出现次数:** 1
- **Prevention:** Add to pre-commit hook: `grep -c "^class TestBiTemporalValidity" test_*.py` uniqueness check

### 2026-07-07 Phantom commits — entire evening's work lost (Occurrence: 1, ESCALATED)
- **场景:** Code lab + evening cron (21:00-22:25) committed 6 APIs claiming +63 tests (1975→2038)
- **错误:** Commits modified test files but NOT memory_graph.py. Test classes were shadowed, so pytest reported inflated counts. Key-dev-1 (23:00) discovered source unchanged at 1975.
- **根因:** No verification that source files were actually modified in commit. TDD assumes tests reflect real code — shadowed classes break this assumption.
- **修正:** Key-dev-1 started fresh from real baseline 1975. 6 APIs need reimplementation.
- **出现次数:** 1 (但影响 6 个 API + 整晚工作)
- **Lost APIs:** Memory Maturation (sigmoid activation), RecurrenceDetector, ConsolidationRouter (FAST/SMART), Recall with Activation, confidence_score, forgetting_curve
- **Prevention:** 
  1. Pre-commit: verify `git diff --name-only` includes source file (not just test file)
  2. Post-test: `pytest --co -q | tail -1` vs claimed count in commit message
  3. Consider: `grep -c "^class Test" test_*.py` vs actual pytest collection count

### [2026-08-15] 多副本项目打包了过期代码
- **场景:** amg PyPI 打包研究（Research #066），需对 memory_graph.py 构建 wheel
- **错误:** 直接对 `code-lab/agent-memory-graph`（08-10/C424 过期副本）构建；冒烟时 `extract_from_text(mode=...)` 签名对不上才暴露。真身在 `projects/agent-memory-graph`（08-15/C440，54k 行）
- **根因:** workspace 有三处同名项目目录，未先按 mtime/内容认主就动手
- **修正:** `find -name <file> -printf "%T@ %p\n" | sort -rn` 认主后重建；两副本 API 面已漂移（类导出、chunk_text 位置）
- **出现次数:** 1（关联既有教训: 2026-08-13 GitHub 周报文档源目录误判）

### [2026-08-15] 大文件类边界盲插（"选仓先验真身"家族变体）
- **场景:** amg Cycle 446，向 55k 行 memory_graph.py 的 MemoryGraph 类插入 telemetry 方法
- **错误:** 锚点选文件尾部 is_healthy 之后插入，但 is_healthy 属于 FastAppendQueue 类。`grep "class.*Graph"` 只匹配含 "Graph" 的类名，漏掉 TemporalEntropyTracker/FastAppendQueue
- **根因:** 假设"文件尾=目标类尾"；grep 模式过窄（只搜 Graph 类名）
- **修正:** git restore 回退；`grep -n "^class "` 列全类边界后插到 graphrag_coverage_report（MemoryGraph 真正末方法）之后
- **出现次数:** 1（同家族: 选仓先验真身 ×N，nano-agent 嵌套 git ×1）

### 2026-08-18 git checkout 在 workspace-monorepo 下销毁未提交跨-cycle 代码
- **场景:** amg C469 revert（`git checkout -- amg_bench_quality.py`）
- **错误:** 项目目录 /projects/agent-memory-graph 无独立 .git，toplevel=workspace 根；C468 改动未提交 → checkout 直接恢复到 C467 提交态，C468 实现全丢（test 文件幸存因之前被误暂存进 0865b03）
- **根因:** 误以为项目=独立仓库；revert 前未确认 git 上下文与未提交内容；跨 cycle 依赖工作树存续
- **修正:** 从昨晚 cron 会话 transcript jsonl 提取 edit 工具 arguments 里的 12 块 oldText/newText payload，回放到 C467 态文件，19/19 测试复活
- **出现次数:** 1
- **永久规则:** amg 每个 cycle keep 时必须同命令 `git add <具体文件> && git commit`；任何 revert/checkout 前先 `git status` 确认目标文件没有跨 cycle 未提交改动；会话 transcript jsonl 是最后救援线（edit/write 工具调用的 arguments 含完整代码）

### [2026-08-20] regex 大小写类（第 2 次）
- **场景:** order_proto v2 sport 名词 alternation 小写 `triathlon` 不匹配大写 `Triathlon`
- **错误:** regex alternation 默认大小写敏感，语料大小写混合
- **根因:** 未加 re.I 或显式 [Tt] 类
- **修正:** 名词 alternation 写 [Gg]ame|[Tt]ournament 形式
- **出现次数:** 2

### [2026-08-20] kw-子集合并过合并（新）
- **场景:** "Museum of History" {museum,history} ⊆ "Natural History Museum" {natural,history,museum} 被吞并
- **错误:** 用关键词集合包含做实体合并，专名短语不是词袋
- **根因:** 集合语义 ≠ 标签语义
- **修正:** 子串包含（大小写不敏感、剥所有格/动词前缀后）
- **出现次数:** 1

### [2026-08-20] 子句粒度假设（新）
- **场景:** 同一行混 planning 子句（"next game"）与证据子句（NFL playoffs）；Alex 的 "who graduated" 在逗号后关系从句
- **错误:** 行级统一判 planning/fresh——NFL 被误杀（planning 同行）、Alex 被误杀（eventive 在相邻子句）
- **根因:** "today" 是话语级时间戳但 planning 是子句级意图，粒度不同
- **修正:** fresh 行级判 + planning/eventive 子句级判 + 关系子句窗口 [c, c+next]
- **出现次数:** 1

### [2026-08-22] tie-break 字母序伪影（基准评测）
- **场景：** Research #083 嵌入原型第一跑，turn 字典被展开成垃圾文本致所有嵌入相同
- **错误：** sorted(key=(-score, sid)) 全同分时退化为 sid 字典序排序；LME 的 answer_* sid 恰好字母序靠前 → 伪造 12/30 @1 命中率
- **根因：** 隐藏第二键（tie-break）在"分数全同"时成为唯一排序器；数据集 id 命名前缀与字母序相关
- **修正：** 修 as_text 后重跑；语义真实性抽查 3 题确认
- **出现次数：** 1
- **规律：** 好得可疑的数字先查 tie-break；每臂独立 sanity 基线（词法臂 0/86 反常）是最好的伪影检测器

### [2026-08-24] append-only 台账被 trivial 会话整文件覆写（607→2 行）
- **场景:** KO 例行核查发现 amg experiments.tsv 只剩 8 行
- **错误:** 08-23 19:04 "C501 删除demo函数" 会话（6ef39db）用自己的 2 行新文件整文件覆写了 607 行实验台账（Cycle 1 2026-05-12 → C501/e703ddd 全史），而非追加。同晚 21:27 会话又用 stale base 编辑 MEMORY.md 冲掉 02:00 KO 的表格数字/insights #250-#251/日期
- **根因:** ①琐碎自动化会话对共享台账做写-整-文件而非 append；写前无行数校验 ②长文件并发编辑未先重读目标区域（08-18 checkout 事故同族的第三案）
- **修正:** git show 6ef39db^ 恢复 + 7 行重放（20071f7）；MEMORY 冲掉内容全部补回；insight #252 固化规则
- **出现次数:** 1（同类：git 拓扑事故 08-18 = 第 2 案同根因家族）

### [2026-08-25] 比率分母用平行常量制造假异常
- **场景:** Research #088 写时嵌入原型——A/B 一致率打印 `agree/{Q}`，Q=20 全局常量而 queries 实为 18 条
- **错误:** 输出 "18/20" 读作两臂有分歧，把位级确定性引擎当可疑对象排查三轮（同批组成性→跨实例→才到列表长度）；实际 18/18 全一致
- **根因:** 分母用了与集合平行的常量而非 len(实际集合)——显示层 bug 伪装成数据异常家族第 3 案（#083 tie-break 伪影 / 08-24 stale-base 台账 / 本次分母）
- **修正:** 所有比率/均值打印改用 len(集合)；规则升入 TOOLS.md（家族第 3 次触发永久规则）
- **出现次数:** 1（家族 3 → 已升级永久规则）

### [2026-08-26] cron 双触发（重复执行已完成的定时任务）第 4 例 → 已升级 TOOLS.md 规则
- **场景:** knowledge-organization-morning 02:00 与 02:05 双触发（前例：2026-08-22 essay 02:04/05:02、2026-08-25 essay 05:00/05:03 等，笔记记为第 3 例）
- **错误风险:** 第二次触发若盲目重做会重复发布博客/重复写文档/覆盖并发会话工作
- **根因:** cron 调度层重复投递（间隔 1-5 分钟）；任务入口无幂等检查
- **修正:** 核实产物已存在（MEMORY/HEARTBEAT 时间戳+内容、commit hash、发布状态）→ 不重做，只补增量（本轮补 AI×Neuro #22 漏记）；记录触发事件
- **出现次数:** 4（08-22 essay / 更早 ×1 / 08-25 essay / 08-26 KO）
- **Prevention:** 已按 Error Escalation Protocol 第 3+ 次升级为 TOOLS.md 永久规则（cron 幂等三查）

### [2026-08-26] ConcurrencyManager 测试假设不存在的 API（重犯）
- **场景：** agent-task-cli Round 63 waterfall 测试
- **错误：** afterEach 调 cm.destroy()，但 ConcurrencyManager 没有 destroy 方法（Round 59 已踩过并记录在 experiments.tsv）
- **根因：** 写测试时凭其他类（Cache.destroy 存在）的模式惯性外推，未查目标类实际 API
- **修正：** 删除 afterEach 调用
- **出现次数：** 2（Round 59 一次，Round 63 一次）⚠️ 第 3 次将升级为 TOOLS.md 永久规则

### [2026-08-28] node --test runner IPC corruption（环境级第 3 例 → 已升级 TOOLS.md 规则）
- **场景：** context-forge 测试循环基线，`npm test`（node --test 80 个测试文件）
- **错误：** 5 跑 2 红，file 级 `ERR_TEST_FAILURE: Unable to deserialize cloned data due to invalid or unsupported version`，stack 全在 `node:internal/test_runner/runner` 的 `FileTest.parseMessage`（父进程侧）
- **根因：** Node test runner 上游 IPC 竞态 bug（nodejs/node#44526 家族），多子进程套件偶发消息帧损坏；已排除 OOM（dmesg 的 kill 是 76 天前旧事件）
- **修正：** 不在项目层修（不可修）。重跑 2 次定性为 flake 再继续工作
- **出现次数：** 3（8/18 afm、8/21 afm、8/28 context-forge）→ Prevention 已升 TOOLS.md 永久规则

### [2026-08-28] 重复实现的 bug 修复漏网（prompt-mgr render 反斜杠，家族再犯）
- **场景：** prompt-mgr morning 测试循环，红验证 `--vars "p=C:\Users\test"` → CLI exit 1（re.error bad-escape）
- **错误：** `utils.substitute_variables()` 把值当 re.sub replacement 字符串；同款 bug 在 models.Template.render() 已于 08-17（b21d0ee）修掉，但 utils 重复实现漏修——而 CLI 实际走 manager→utils 路径
- **根因：** 修 bug 时只修当前报错路径，未 grep 同 pattern 的其他实现点；重复代码 = 每个实例都是独立病灶
- **修正：** utils 用同样的 lambda replacement 修复 + 3 个红验证回归测试（324→327）
- **出现次数：** 家族第 2 次明确记录（08-27 essay 系统化过该家族）；修 bug 后应 `grep -n "re.sub("` 全仓扫同 pattern

### [2026-08-29] 重复实现孪生家族第 7 例：孪生长进测试层（acs rename_key + TestRenameKey 遮蔽）
- **场景：** acs morning 测试循环，覆盖率扫描发现 rename_key 区块 100% 未覆盖，红验证 xref rename 行为
- **错误：** src 层 `rename_key` 双 def（贫血版遮蔽完整版）；tests 层 `TestRenameKey` 双 class（后定义遮蔽前定义）——`test_preserves_versions` 必 FAIL 却显示 2898 全绿
- **根因：** Python 模块级/class 内后定义静默覆盖前定义，无任何告警；套件"绿"只说明收集到的测试通过，不说明该测的都在
- **修正：** 删贫血孪生 + 四角索引重写；shadow class 改名去遮蔽；红验证 4 回归
- **出现次数：** 家族第 7 次；**新变体**：前 6 次都在实现层，这次测试层也长孪生 → 检查规则升级：测 bug 前 `grep -c "def <name>" file` 和 `grep -c "^class <Name>" tests/`，>1 先去重再修

### [2026-08-30] 静默空扫描伪装满分 / 幻影 API 家族（context-forge）
- **场景：** documentation cron 给 context-forge 补文档，需验证分析器用法
- **错误：** （项目侧）F53-F82 分析器传目录字符串时静默返回 grade A + 0 issues，不报错；（文档侧）README F31 幻影章节、parseImports 等不存在的 API、F59-F67 目录式示例——均系从 feature 一行摘要想象编写、未实跑
- **根因：** 分析器不校验输入类型/扫描数 >0；文档编写未执行示例
- **修正：** CLI TDZ 修复 + 文档全量实测重写（8e5e627）；记录"可执行示例纪律"与"A 且 0 issues 查 scanned 数"检查法
- **出现次数：** 1（家族：显示层 bug 伪装数据异常 / amg TS-7349 幻影）

### [2026-09-03] A/B overlay 截断伪装基线回归（显示层家族第 4 例）
- **场景：** amg C540 full-500 A/B，banked(HEAD) 读出 254 而 C539 记账 255，疑似前序 commit 被回退
- **错误：** ab500.py（C539 起）dump 用 `str(ans)[:200]`，overlay 链把截断 pred 当有效基线喂 judge_semantic；87f22b4a 长 pred 尾部携带判分关键内容，截断后 CORRECT→NEEDS_JUDGE，基线静默缩水 1 分
- **根因：** 为日志可读而截断存储字段，字段同时被复用为回放数据源——显示层截断污染数据层（同 tie-break 伪影/stale-base/分母常量家族）
- **修正：** 本轮以「overlay 已生效 + live 逐字节复现 + 记账自洽 255+1=256」三证伪回归；后续 ab 脚本 new_pred/old_pred 存全文（截断只放打印行）
- **出现次数：** 家族第 4 次；检查规则：A/B 基线异常先验「存储字段是否被展示层转换过（截断/舍入/格式化）」再怀疑代码

### [2026-09-03] A/B 双臂 exact 字段不同源伪装 NET-NEGATIVE（显示层家族第 5 例）
- **场景：** amg C542 judge-only A/B（face_ab.py），首跑报 banked 259→257（-2 NET-NEGATIVE），3 个 "KILL"
- **错误：** baseline 臂用 frozen `correct_exact`（live500_head.py 写入 r["banked"] 的公式），new 臂却用 live `exact_judge` 结果（r["exact"]）——两个 exact 源在 3 行上不一致，verdict 明明不变（NEEDS_JUDGE→NEEDS_JUDGE）banked 却翻转
- **根因：** A/B 双臂公式未逐字段同源；翻转打印救了一命（"KILL" 行 verdict 不变即露馅）
- **修正：** 双臂统一 frozen correct_exact + 每行 `assert ok_old == r["banked"]`（基线漂移 tripwire）；修正后 259→260 +1/0 kill。同周期 chain_vs_live.py 尾部又犯同族（live 总数 +18 双计）——已修未采用
- **出现次数：** 家族第 5 次（本周期连犯 2 例）→ TOOLS.md 规则升级：A/B 双臂必须逐字段同源 + baseline 逐行 assert

### [2026-09-04] 覆盖已存在文件未先检查（experiments.tsv 历史被 clobber）
- **场景：** 测试循环记录实验结果，直接 write 到 projects/agent-memory-service/experiments.tsv
- **错误：** 未检查文件是否已存在，write 工具整体覆盖，77 行 4-8 月实验历史丢失（提交 28b2d0b）
- **根因：** 假设文件不存在（find 命令当时只列了 lab/ 下的同名文件，误导了我）；write 前没做存在性检查
- **修正：** git show HEAD~1 恢复全部历史 + 追加新行（ed54b8b）
- **规则：** 任何"记录/新建"类 write 前，先 `[ -f file ] || ls 同名文件`；对带历史的台账文件一律 append 而非 overwrite
- **出现次数：** 1

### [2026-09-05] 脚本内 os.environ.setdefault("PYTHONHASHSEED") 是 no-op（钉种子假阳性）
- **场景：** amg C549 kd 循环，exec preflight 拒绝 `PYTHONHASHSEED=7 python3 ...` env 前缀形式，改用脚本内 `os.environ.setdefault` 兜底
- **错误：** hash 随机化在解释器启动时固化，运行中 setdefault 完全无效——step2 全量普查在未播种状态下跑，与 C548 seeded 产物（ab500.json）并排比较时存在 tie-jitter 风险（e61a7584 分类漂移疑似同源）
- **根因：** 把「设置环境变量」当成即时生效的开关；C548 期 ab500.py/census_user.py 等脚本同样带此模式（靠外部 env 前缀救了，但脚本本身是假钉）
- **修正：** 脚本顶部 self-re-exec：`if os.environ.get("PYTHONHASHSEED") != "7": os.execve(sys.executable, [sys.executable, __file__], {**os.environ, "PYTHONHASHSEED": "7"})`（step3 起）；ledger assert 270 双跑一致，结论未受污染
- **出现次数：** 1；规则：任何「钉种子」脚本用 env 前缀或 self-re-exec，脚本内 setdefault 视为假钉；跨 run 比对前先验两侧播种方式一致

### [2026-09-08] git add 卷入外来 worktree 改动（全文件标点转换事故）
- **场景：** documentation-morning cron 给 amg README 补 C555-557 文档，`git add README.md` 提交（07ca9c3）
- **错误：** worktree 里躺着一个非本会话的全文件 fullwidth→halfwidth 标点转换（175 hunks，来源不明，早于本次编辑）；edit 工具模糊匹配让含全角标点的 oldText 照样命中，掩盖了 worktree 已被换血的事实；提交后才发现 diff stat 1040+/963- 远超预期的 ~35 行
- **根因：** ①提交前没核对 staged diff 与预期改动规模 ②edit 成功 ≠ worktree 干净（模糊匹配可跨过外来改动）③初始 `git status` 只看了 head -20 截断输出，没确认目标文件状态
- **修正：** `git show 65b7ee4:README.md` 恢复全角基底 → Python 脚本字节级重放 3 处内容编辑（assert count==1）→ fd71bf8 已 push；净效果 = 只有内容编辑 + 排版还原
- **规则：** TOOLS.md 新增「git add 前必查 staged diff」——commit 前 `git diff --cached --stat` 与预期规模核对，超预期 = 逐块过目；恢复时勿再用 edit 工具（同会被模糊匹配坑）
- **出现次数：** 1

### [2026-09-18] 博客选题/文件名与既有博文撞车（晚间研究 cron）
- **场景：** 晚间深度研究 cron：选「自进化 Agent」主题 + 文件名 self-evolving-agents-2026-09.html
- **错误：** write 直接覆盖了 09-10 已发布同名博文（e154c1d），index 插入重复卡片
- **根因：** 幂等检查只查当日笔记 + 近 8 条 commit；同月同主题旧文在窗口外。且 09-13~17 笔记目录里没有 09-10 的探索笔记（该日笔记缺失），目录线索也失灵
- **修正：** staged diff 验尸（TOOLS.md 既有规则）拦下——新文件显示 M 而非 ??；checkout HEAD 恢复，重构为独立文件名续篇发布
- **出现次数：** 1
- **预防：** 选题前 `ls posts/*.html | grep -i <关键词>` + `grep -i <关键词> index.html`；撞车即换文件名并续篇化；新文件 add 前确认 diff 是 create（A）不是 modify（M）

### [2026-09-20] C591: 渲染表面只对 exact_judge 验证，漏了 judge_semantic
- **场景：** C591 event-count face（60159905/a3838d2b），渲染设计成 'three (3)' 双形式
- **错误：** 只用 exact_judge（containment）验证渲染会入账；replay 实跑 banked 不涨（339≠341）
- **根因：** live500 harness 的 ok 公式 = `judge_semantic CORRECT or (frozen correct_exact AND v≠WRONG)`；目标行 frozen correct_exact=False 时 ok 完全由 judge_semantic 决定。'three (3)' 经 _sem_norm 变 '3 3'（重复 token），词法梯子 → NEEDS_JUDGE → fail。exact_judge 是另一套 normalize（无数词折叠），两 judge 不等价
- **修正：** 渲染改纯词形 'three'/'four'（_sem_norm 数词折叠天然覆盖 digit GT '4'）；face/replay 通过
- **规则：** 新 face 的 pred/GT 对在 replay 前必须双 judge 探针：`judge_semantic(q,pred,gt)` 与 `exact_judge(q,gt,pred)` 都要跑，且要知道目标行 frozen correct_exact 的值
- **出现次数：** 1

### [2026-09-20] staging 顺序失误：多逻辑单元已 staged 后无 pathspec commit
- **场景：** doc cron 收尾提交，计划 amg docs 与 memory 分两笔 commit
- **错误：** 第一笔 commit 未带 pathspec，把已 staged 的 memory 文件一并收进 amg commit；第二笔空提交 exit 1，链上的 push 未执行
- **根因：** 验尸 staged diff 时只 add 了 2 文件，验完后又 add 第 3 个逻辑单元，然后才 commit——staged 集合在验尸之后变了
- **修正：** 本次无损失（3 文件全是自己的编辑，76d3387 内容正确，补 push 即可）；规则升级——**多逻辑单元待提交时，每笔 commit 必须带 pathspec**（`git commit -m ... -- <paths>`），验尸针对"即将提交的 pathspec 集合"而非"当前 staged 集合"
- **出现次数：** 1

### [2026-09-21] 并发检测假阴性：把存活的 cron 会话当孤儿，险些双写台账（near-miss）
- **场景：** kd-2 00:00 cron 启动，kd-1（23:00 cron）会话看似已死：无 commit/tsv/memory，但工作树有完整 acquire face + /tmp/c592 工件（replay 已 PASS）
- **错误：** sessions_list activeMinutes=120 只返回自己 → 判定 kd-1 死亡 → 决定接管并代写 tsv/memory/commit；00:19 我的 tsv_append.py 与 kd-1 苏醒后的同名文件写入竞争（我的 edit 落在它的版本上产生语法碎片）
- **根因：** sessions_list 对 exec 长轮询中的会话不可见（或活跃语义不同）；工件 mtime 仅 1-4 min 新鲜——本该是"可能存活"信号却被读成"刚死"；kd-1 此前被 exec timeout 坑过一次（C591 教训 3）且确实还在跑
- **修正：** 语法错误阻止了我的脚本执行 + 我的 add 链因 py_compile 失败中止（staged 区干净）+ kd-1 脚本行内幂等断言（C592 存在/703 行）三重挡板，零损失；kd-1 自行完成 commit 6f6c781/f856f94 + memory + TOOLS.md + push
- **规则：** 幂等三查加第四查——transcript mtime 或 /tmp 任务工件 <15 min 新鲜 = 假定作者存活，接管前先复查进程表/等一个轮询周期，或把接管意图写进共享工件让作者可见；绝不与疑似存活的会话竞争同一写路径
- **出现次数：** 1

### [2026-09-21] write 覆盖当日 memory 文件（近失误，git 挽回）
- **场景：** 晚间深研 cron 收尾，写 memory/2026-09-21.md 日常记录
- **错误：** 直接 `write` 整文件，覆盖了当天已有的 KO/测试/docs 三节（02:00-04:00 的丰富内容）
- **根因：** write 工具默认覆盖；写 daily note 前没检查文件是否已存在——cron 场景下当天几乎必然已有晨间记录
- **修正：** `git show HEAD:file > file` 恢复 + 扫描当日全部会话 transcript 确认 HEAD 后无未提交增量（零丢失）+ 追加写入
- **出现次数：** 1
- **规则（立即生效）：** daily memory 只准追加（cat >> 或 edit 定位尾部锚点），write 仅限确认文件不存在/确认要整体重写时

### [2026-09-26] pytest.main() 进程内静默 exit-0（C592 家族变体 #2）
- **场景：** kd C609 amg 套件，runner 脚本里 pytest.main()（非 python3 -m）
- **错误：** rc=0 + 零输出 + 秒退，focused/full 套件实际一个测试都没跑
- **根因：** amg 测试文件顶部有 `os.execve` PYTHONHASHSEED=7 自重执行守卫；env 未预置时守卫在 pytest.main 的 in-process collection 中触发重执行，二次进程又静默退出——runner 脚本化挡不住这个变体
- **修正：** shell env 前缀 `PYTHONHASHSEED=7 python3 runner.py`（TOOLS.md 钉法两有效方式之一）；跑完必验 log 非空 + 测试数与预期核对（11224）
- **出现次数：** 1

### [2026-09-27] 新 handler 正则前缀与既有家族撞名（C610，suite 拦截）
- **场景：** kd C610 sports_competitive face，往 amg_bench_quality.py 加 5 个模块级 `_SPT_*` 正则
- **错误：** `_SPT_HEAD_RE` 已被 C600 species 家族占用（species claim + handler guard 都引用它）；我的重定义在模块级 shadow，species 路由断崖（claim 落到 enum_count、guard 返 None），全量 suite 7 红
- **根因：** 我把 `_SPT_` 臆断成 "SPortS" 缩写——它是既有的 species 家族前缀；focused 测试全绿（我的名字是幸存定义），只有全量 suite 能暴露跨 face 冲突
- **修正：** 全部改 `_SPORT_` 前缀（预先 grep 确认无占用），suite 复跑 11246 全绿
- **规则：** 在 amg_bench_quality.py 加模块级名字前必须 `grep -n "_<PREFIX>_"` 查前缀级冲突（不是只查全名）；新 handler 家族前缀选显式全词（`_SPORT_`）避开既有缩写命名空间；face-only 绿 ≠ 安全，跨 face 影响只有全量 suite 能证伪
- **出现次数：** 1

### [2026-09-27] write 覆盖已跟踪文件（ls|head 截断误判"文件不存在"）
- **场景：** a2a-trust-prototype 循环，为 trust-engine-v2 建"首个"测试文件
- **错误：** 首轮 `ls tests/ | head -8` 截断（恰好 8 行）漏掉 trust-engine-v2.test.ts → 误判不存在 → write 整文件覆盖上一个 cycle 的 26 个 pins → 套件 102→97 倒退，commit message 谎称 "first test file"
- **根因：** ① 截断的列表输出当存在性证明；② write 新文件前没跑 `git ls-files <path>` 验证；③ 靠 staged diff 验尸才抓到（86 行删除出现在"新"文件里=不可能）
- **修正：** git show parent:file 恢复旧内容 → 合并（旧 26 pins + 新 6 guards）→ 108/108 ×2 → amend + force-with-lease（3am solo repo 自有提交，安全）
- **规则升级（第 2 次同族，新形态）：** 任何 write 创建测试/源文件前必须 `git ls-files <path>` 确认不存在；`ls | head -N` 输出永远不作存在性依据。与 09-08 "add 前验尸" 同族不同形态：那个是 edit 卷入他人改动，这个是 write 摧毁既有 pins
- **出现次数：** 1（本形态）

### [2026-09-27] edit 工具本体会做全文件标点归一化（标点家族第 2 例，新变体）
- **场景：** documentation-morning cron 给 TUTORIAL-ANSWER-FACES.md 一次 7 处多块编辑（§5.57-62 + 速查表 + 原则 + footer），worktree 事前验证干净
- **错误：** edit 工具调用本身把全文件 ：，；（） 等全角标点归一化为半角（372-/415+，单 hunk 全文件重写）；与 09-08 不同——这次不是外来 worktree 污染，是工具本次调用自身所为；同批 README 调用未中招
- **根因：** edit 模糊匹配的归一化写回路径在 CJK 标点密集 + 多块大编辑下被触发；staged diff 验尸（+444/-373 vs 预期 ~40）当场拦下，未进 commit
- **修正：** `git show HEAD:` 恢复 → Python 字节级重放 7 处编辑（锚点 assert count==1）→ 净 diff +48/-5；另抓到自己的 heredoc 非 raw 字符串 \b 变退格符（0x08），字节级修复
- **规则升级：** CJK 标点密集文件的多块编辑，首轮就直接走 git-show+Python 重放，不用 edit 工具（edit 只留给单点小编辑）；diff --stat 与预期规模核对是最后的闸门，每轮必过
- **出现次数：** 2（家族：07ca9c3 + 本次）

### [2026-10-09] edit 工具模糊匹配吸收 oldText 笔误（家族第 3 变体）
- **场景：** cron 报告后更新当日 memory 文件，追加条目时复制的锚点行里 URL 打错（install.cmem.ai 打成 install.cmem.sh）
- **错误：** oldText 含笔误仍被模糊匹配成功，newText 把错 URL 写进文件——静默数据损坏
- **根因：** edit 工具的模糊匹配容错是双向的：既容忍 worktree 漂移，也容忍我的锚点错误；笔误锚点 + 模糊命中 = 损坏无告警
- **修正：** grep 验证发现后单点修正恢复；根治：**编辑后对关键字符串（URL/路径/数字）grep 复核**，锚点尽量从终端复制而非凭记忆重打
- **出现次数：** 1（家族：07ca9c3 全文件标点 / 09-27 标点归一化 / 本次笔误吸收）

### [2026-10-18] commit message 含 $ 被 shell 位置参数展开
- **场景：** deep-exploration cron 提交博文，message 含 `$586.7→$70.8`
- **错误：** 双引号 heredoc/-m 内 `$5`/`$7` 被 shell 展开成位置参数 → message 变 `$86.7→$0.8`（数字错但看不出来）
- **根因：** commit message 用双引号包裹含 `$数字` 文本；文件内容本身无恙，纯 message 层
- **修正：** commit message 含 `$` 一律单引号或 `\$` 转义
- **出现次数：** 1

### [2026-10-28] commit message 中 $ 被 shell 展开
- **场景：** 晚间 essay push，commit -m 双引号内含 `$0.5`（监督定价）
- **错误：** `$0.5` 展开为 `/usr/bin/bash.5`（$0=shell 路径）写进 commit message；HTML 正文无恙
- **根因：** heredoc 外的双引号 commit -m，$ 未转义
- **修正：** 已推送不改写历史；教训=含 $ 的 commit message 一律单引号或 heredoc 传 -F
- **出现次数：** 1

### [2026-12-18] essay cron run 覆写当日 daily 文件致 KO 条目丢失
- **场景：** 12-17 05:00 essay cron 写 memory/2026-12-17.md；该文件已有 02:00 KO 已提交条目（b0fa8b3）
- **错误：** essay run 用 write 重建整文件，只含自己 05:00 段，把 02:00 KO 条目整段抹掉（12-16 同 run 是含旧内容的追加，12-17 变覆写；工作树丢失但 git 已提交可恢复）
- **根因：** 写 daily 前未读现文件；write 工具覆写不警告（TOOLS.md「write 创建文件前必 ls-files 验证」规则只防覆写已跟踪文件于 monorepo 层，未防 cron run 间覆写）
- **修正：** 12-18 02:00 KO 从 b0fa8b3 字节级恢复（/tmp/ko_1218_edit.py，锚点断言）；后续 KO 应检查当日 daily 是否含 02:00 KO 段
- **出现次数：** 1（家族：12-16 creative 漏记 daily / 本次覆写=写 daily 无读改写纪律第 2 形态）

### [2026-12-21] deep cron run 疑覆写当日 daily 致 19:00 creative 条目丢失
- **场景：** 12-21 20:00 deep run 写 memory/2026-12-21.md；该文件当时应含 19:02 creative 第十五晚条目（报告文件 15KB 落盘完好，12-20 同位置有条目）
- **错误：** deep run 后 daily 只剩 02:00/05:00/08:00/20:00 段，19:00 段消失（mtime 20:08=deep run 时间）
- **根因：** 同 12-18 首例——写 daily 前未读现文件，write 覆写不警告
- **修正：** 12-22 02:00 KO 补记 19:00 条目（从 evening 报告提取）；**出现次数：2（家族第 2 例，升级=KO 复核必须检查当日 daily 是否缺 19:00/其他 cron 段）**

### [2026-12-26] feishu write 吞 markdown 字面星号（特殊字符家族第 4 形态）
- **场景：** trending 深度分析 cron 写飞书文档，正文含「cli.*」「mcp_server.*」文件名通配写法
- **错误：** 两个星号被 markdown 解析器配对成斜体 run，字面星号消失，read 验证发现「cli.（每操作…）与 mcp_server.（…）」错位斜体
- **根因：** feishu write 按 markdown 解析成对 \* 为强调定界符（同「\$ 数字」家族的 LaTeX 定界问题，定界符家族换形态）
- **修正：** get_block 定位后 update_block 改写为「cli 脚本」「mcp server 脚本」文字表述
- **预防：** 正文文件名通配一律不用 \*，写中文全称；read 验证时留意斜体 run 错位（italic:true 出现在非预期片段=定界符被吞的信号）
- **出现次数：** 1

### [2026-12-28] deep cron run 覆写当日 daily 致 KO 段全灭（家族第 3 例，升级至 TOOLS.md）
- **场景：** 12-28 20:05 deep run 写 memory/2026-12-28.md；该文件含 02:00 KO 已提交段（8a0e627，11 行）
- **错误：** deep run 用 write 全文件重建，只含「晚间深研」一段，KO 段整段摧毁且无告警；其余 5 个 cron 段（05/06/07/08/19:00）当日漏记
- **根因：** 同 12-18/12-21——写 daily 前未读现文件；「先读后追加」规则只存在于 HEARTBEAT/本文，未进 TOOLS.md 永久层，deep run 的 system prompt 不加载 HEARTBEAT 纪律
- **修正：** 12-29 02:00 KO 从 HEAD（8a0e627）git show 字节级恢复+Python 合并（diff 纯追加验尸 +46/-0）；回填 5 段漏记
- **升级（第 3 次规则）：** 已写入 TOOLS.md 永久规则「cron 任务写 daily 一律先 read 后 append，禁 write 覆写」；07:00 prompt 另加落盘硬要求
- **出现次数：** 3（家族：12-18 essay 覆写 / 12-21 deep 覆写 / 12-28 deep 覆写；12-22~27 六天无复发后复发=文档层约束对 cron run 无效，靠 TOOLS.md 加载才可达）
