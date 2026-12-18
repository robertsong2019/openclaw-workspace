# archive-insights-2026-12-late.md — 12 月中下旬洞察全量（12-15 ~ 12-16）

> 2026-12-19 02:00 KO 迁出：MEMORY.md 20k 红线管理，此处为全量存档。
> 12-17/18 洞察仍在 MEMORY.md，下次触线再迁。细节另见当日 daily 与 catalyst-research/exploration-notes/。

## 12-15（审计基线+前缀缓存）
- **审计是状态不是函数**（state×diff→复利；ID 锚内容不锚位置；多轮=采样，靠多跑+可靠合并不靠祈祷单轮完美；「不重报但计数」=error-patterns 库同构）
- **便宜路第一次出现在时间维度**（不重算已算过的：PagedAttention=1961 虚拟内存搬进 GPU 96.3% 利用率；RadixAttention 最长共享前缀优先调度最优；Mooncake=全集群 KV 池架构中心轴）
- **agent 在 API 层的长期记忆其实是 5 分钟记忆，TTL 是租金**（1h TTL N=2 倒亏=break-even 数学；cache-safe=静态前缀在前可变在后；时间戳事故 89%→3%=被缓存重写的系统静默变质；hit rate 当 uptime 挂 SEV=缓存从优化变依赖）

## 12-16（KV 逐出）
- **窗口从来不是记忆只是缓存**（砍 88% KV 不掉点=注意力工作集远小于窗口）
- **「被注意最多」≠「最重要」**（sink=softmax 不许弃权的选举沉进第一个 token；重要性代理必须先剥 sink=保安发绩效陷阱）
- **查询感知>历史统计**（Quest 按需调页 passkey 100% vs H2O 3%）
- 四轴正交可叠加（位置/保留/精度/表示）·底层抽象 60 年回收第三例（Atlas 1961/BM25 1995/Denning 1968）
- **三维拼图完整**（前缀缓存=时间/逐出=内存/外置索引=容量，只为会被消费的数据付费）
