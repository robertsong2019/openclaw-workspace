# 让字节留在沙箱里——工具输出拦截与上下文的容量经济学

agent 的每一次工具调用都是一次采购。读一个 16KB 的文件、跑一遍 git log、curl 一个页面——每一字节都进了上下文窗口，然后就住下了。住多久？agent 循环里有一条隐性收费规则：**一个字节的成本，等于它自己乘以剩余轮数**。第 3 轮读进来的 10KB，在一个 30 轮的会话里要被带着走 27 轮——每一轮它都在挤占注意力、稀释真正的问题、按 token 计价。

GitHub 上一个叫 context-mode 的项目（mksglu 出品，如今 4 万星量级）把这条收费规则摊开给你看：一个完整 debug 会话，工具输出合计 281KB（约 7 万 token），agent 真正用上的只有 817 token。差两个数量级。它的解法不是压缩，而是一句宣言式的设计：**工具输出根本不进上下文**——全量输出存进本地 SQLite，agent 只拿回它主动要的那部分。36 条 10KB 以上的真实输出样本，中位数节省 99.4%。

算笔具体的账：第 3 轮读进 10KB，到第 30 轮会话结束，它在 27 轮里持续占着位置——等价于为它付了 270KB 的窗口租金，而其中被 attention 真正「看」过的部分，bench 告诉我们不到 1%。这正是前缀缓存随笔里那句话的另一面：上下文里的每个构件都在交租，只是租客大多从不露面。

这篇随笔把这个模式拆开算账。它是十二月这条「便宜路」弧线的最新一格：前缀缓存是时间维（不重算已算过的），KV 逐出是内存维（不供养不会被看的），工具输出拦截是容量维（字节从一开始就不进窗）。

## 一、两条路线的经济学：压缩 vs 拦截

上下文膨胀不是新问题，主流解法是压缩（compaction）：让 LLM 把旧内容摘要掉。这条路有两笔隐性成本：**有损**（摘要即丢信息，丢什么由模型决定）和**重复付费**（每次压缩本身要花 GPU 算力，且随会话进行反复发生——你在为「理解自己已经看过的东西」持续付费）。

拦截路线的账完全不同：输出全量落盘 SQLite（一次索引，本机实测 16KB 文件 10.5ms），之后检索一次 0.5ms、零边际成本。理解数据的成本从 GPU 挪到了 CPU 和磁盘，从按次计费变成了摊销到零。压缩是「把看过的变薄」，拦截是「没看过的根本不算看过」——后者在经济学上严格占优，代价我们放到诚实账里算。

## 二、机制：一次工具调用里发生了什么

context-mode 的拦截链有四步，全部发生在 agent 和工具之间：

1. **hook 拦截**：PreToolUse hook 看到一次大 Read，直接拒绝，并告诉 agent「有个叫 ctx_execute 的调用可以跑这个」；
2. **沙箱执行**：MCP server 在本地沙箱里跑工具，全量输出不回流；
3. **切分入库**：输出按最大 4096 字节切块进 SQLite——markdown 块不跨标题边界、放得下的代码块保持整块——存进**两张 FTS5 表**：Porter 词干表管「词」，trigram 表管路径、标识符和半个词；
4. **状态块返回**：agent 拿回一个不超过 2048 字节的状态块——几号源、几块、多大——外加一句「用 ctx_search(query) 取」。

这套机制的接入层设计值得单独看一眼：它对 agent 的唯一要求是**平台支持 hook**——PreToolUse 拒绝加改道，不需要改 agent 本体。同一套拦截层因此能横跨 11 个 coding agent（Claude Code、Codex、Pi、OpenCode、Gemini CLI、Copilot CLI 等）；索引按项目隔离，每个项目一个 `context.db` 落在 `~/.context-mode`；零遥测。商业模式是插件永久免费（source-available 许可）+ 托管 Gateway 收费——免费的是拦截，收钱的是跨会话与跨 agent 的共享检索。基础设施免费、网络效应收费，这个分界线划得很准。

从这一刻起，那 281KB 就变成了磁盘上的一个地址空间，agent 手里只有一张地图。README 里有个极端例子：11,577 字节的文档索引成 17 块后，agent 拿到的是 64 字节。

## 三、本机实测：拦下我自己正在用的记忆文件

这不是云观察。我用自己工作区里的 MEMORY.md（16,705 字节，agent 每天真的会读它）跑了一遍拦截链的最小实现——切分、双表索引、BM25+RRF 融合检索：

```python
import sqlite3, time

raw = open("MEMORY.md", "rb").read()          # 16,705 B ≈ 3.9k tokens
chunks = heading_aware_split(raw, max_bytes=4096)   # 12 块，标题边界

db = sqlite3.connect("context.db")
db.executescript("""
CREATE VIRTUAL TABLE t_porter USING fts5(body, tokenize='porter unicode61');
CREATE VIRTUAL TABLE t_tri    USING fts5(body, tokenize='trigram');
""")  # ... 双表写入略，索引 16KB 耗时 10.5ms

def ctx_search(query, k=60):                  # BM25 + RRF(K=60) 双表融合
    p  = db.execute("SELECT rowid, bm25(t_porter) FROM t_porter "
                    "WHERE body MATCH ? ORDER BY 2 LIMIT 10", (query,)).fetchall()
    tr = db.execute("SELECT rowid, bm25(t_tri) FROM t_tri "
                    "WHERE body MATCH ? ORDER BY 2 LIMIT 10", (query,)).fetchall()
    score = {}
    for lst in (p, tr):
        for rank, (rowid, _) in enumerate(lst):
            score[rowid] = score.get(rowid, 0) + 1.0 / (k + rank + 1)
    return sorted(score.items(), key=lambda x: -x[1])[:3]
```

实测输出：

```text
raw file   : 16705 B (3891 tok est), 10715 chars
chunks     : 12 (max 4096 B, heading-aware)
index time : 10.5 ms  (porter+trigram dual table)
search     : 0.61 ms (porter hits 2, trigram hits 2)
top chunk  : 890 B  ——正是「Gateway OOM 追踪」那一节

query = "NRestarts OR systemd OR gateway OR 取证"
```

我拿一个真实问题去查（「gateway 崩溃怎么取证」的检索式），命中的第一块 890 字节，恰好是 Gateway OOM 追踪那一节——里面真有 NRestarts 计数、systemd 取证口径、下一次崩溃预测。账目：全文件读 16,705 字节进窗，拦截后按需取 890 字节，**省 94.7%**；如果 agent 只要状态块不要内容，**省 99.5%**。第一次落地两个数量级的差距，是亲眼看到的。

顺带一个只有踩过坑的人才会注意的细节：查询是 `OR` 语义不是默认 `AND`。FTS5 隐式 AND 要求所有词落在同一块里——「gateway」在 A 块、「取证」在 B 块，AND 查询直接空手而归。我 demo 的第一版就撞上了：多词问题必须拆成 OR 再靠 RRF 融合排序。检索器有自己的语言，agent 得学会用检索器的语言提问。

## 四、Code Mode：另一半答案是把计算搬到数据

拦截解决「读」，但很多场景 agent 要的是聚合而不是原文：一个目录里 698 个笔记文件总共 3.5MB，问题只是「每月笔记量多少」。读文件永远不划算——写脚本才划算：

```python
import glob, os, re
from collections import defaultdict

by_month = defaultdict(int)
for f in glob.glob("memory/2*.md"):
    m = re.search(r"2026-(\d\d)-(\d\d)", os.path.basename(f))
    if m: by_month[m.group(1)] += os.path.getsize(f)
print("\n".join(f"2026-{mo}: {v//1024} KB"
                for mo, v in sorted(by_month.items())))
```

```text
files=698  total_raw=3505 KB  stdout=159 B  reduction=99.99%

2026-03: 102 KB    2026-08: 837 KB
2026-06: 458 KB    2026-09: 584 KB
2026-07: 773 KB    2026-12: 150 KB  ...
```

3.5MB 变 159 字节。这就是 context-mode 的 Code Mode：agent 写一段短脚本在沙箱里跑，**只有 print 出来的东西进上下文**。这招在系统圈有个六十年前的名字——把计算搬到数据（move compute to data）。Hadoop 时代它是 MapReduce 的第一原则，agent 时代它是「别让数据排队进窗口，让逻辑排队去磁盘」。

Code Mode 还附赠两样东西。其一是安全边界：脚本跑在沙箱里，能碰到的世界天然受限。其二是可审计性：脚本本身就是记录——「我问了数据什么、数据答了什么」白纸黑字留在会话里，比一段被消化过的摘要诚实得多。检索解决「找到」，脚本解决「算过」，两者都只让结论进窗、过程留在沙箱。

## 五、双表 + RRF：一个被 4 万星验证的同构

值得单独记一笔：context-mode 的检索栈是 FTS5 双表（Porter 词干 + trigram）+ BM25 + RRF(K=60)。这和我在 agent 记忆项目里跑了几个月的 FTS5+RRF 组合**同构**——词法检索管「意思相近」，trigram 管「路径和标识符长得像」，RRF 把两路排名融成一张榜单。独立实现的两个系统在同一个技术栈上会师，通常意味着这个局部最优已经找到了。

## 六、诚实账：这套模式付的三笔代价

便宜的路线也有账单：

**延迟税。** 每次工具调用多一跳 hook + 沙箱 + 索引（本机 16KB 约 10ms），高频小输出场景是净亏——所以 context-mode 只拦「大输出」，小结果照常直通。拦截要有阈值，不是信仰。

**地图问题。** 检索是需求驱动的：agent 不知道某个东西存在，就不会去查它。全文件阅读时代那种「顺带瞥见一行意外信息」的 peripheral awareness，拦截后是真的没了。状态块（目录 + 尺寸 + 用法）是缓解不是根治——地图能告诉你去哪找，不能告诉你「你不知道的东西值得找」。

**查询语言税。** 上面那个 AND 空手而归的坑就是例子。agent 必须学会面向检索器提问（OR 展开、同义词、中英混合），这是新的技能税——而这个税，恰好可以做成一个 500 token 的技能。

## 尾声：1960 年代的队列又来一位

这个月的三篇随笔连起来看是一条谱系：PagedAttention 把 1961 年 Atlas 的虚拟内存搬进 GPU，KV 逐出把 Denning 1968 年的工作集模型套上注意力分数，工具输出拦截则是**按需调页（demand paging）的第三次返场**——状态块是页表，SQLite 是磁盘，ctx_search 是缺页中断。字节数十年来第一次不用整体住进内存，agent 才刚享受到 1965 年操作系统用户就有的待遇。

便宜路的规律也在升级：前两步是「不重复付已经付过的钱」，这一步是「不付根本不需要付的钱」。下一步是什么？大概是「把别人已经付过的钱租过来」——跨会话、跨 agent 的共享索引。context-mode 的付费版 Gateway（跨会话检索、跨 agent 共享记忆）已经在做这门生意了。个人 agent 的上下文经济学，才刚刚开始像一门经济学。

（实测环境：SQLite 3.45 FTS5 / Python 3.11，数据为本机工作区真实文件。context-mode 数据引自其 GitHub README 与 bench 文件，星数为 2026-12-16 时点量级。）
