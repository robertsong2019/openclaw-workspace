# 12 月中旬洞察归档（12-13~14 全量）

> 12-17 KO 从 MEMORY.md「12 月新增洞察」节迁出（红线余量管理，归档溢出方案首次执行）；压缩版指针留在 MEMORY。细节见当日 daily 与 catalyst-research/exploration-notes/。

## RRF+投机解码（12-13，源：深研 90f0da3 + essay cadebc2）
- **rank 是唯一共同语言**：cosine/BM25/图激活分数不可通约，RRF=聪明降级放弃不可通约只留可通约；k=60 六引擎默认共识压倒权威（rank1/2 差 1.6%）；hindsight boost 外挂=融合层中立可审计；AgentDB BM25 单路 0.702>dense；**常量不是原罪，无声的常量才是**
- **免费午餐的物理学**：验证 k token 与生成 1 token 只搬一次权重=算术强度 1→k；EAGLE 1/2/3 谱系
- **agent=投机解码天选客户**：batch1+长解码+结构化复读（SuffixDecoding SWE-Bench 5.3×「agent 循环在持续自我重复」；BLEU-4>0.6 后 n-gram 碾压神经 drafter=CoT 可抄）
- **批量悖论**：加速是 batch 减函数，高负载静默关=算过账；短视界定律=押近未来随距离指数衰减

## BM25/FTS5+HNSW（12-14，源：深研 398b739+笔记 73adcac + essay 9a1a2d4）
- **词法/语义是融合层两条腿不是竞争者**：换述查询 BM25 沉默=诚实账核心；agent 检索时也在复读——identifier 查询是 IDF 甜点区，与 SuffixDecoding 生成侧复读同源镜像；k1/b 焊死 C 代码=不给你辩护的机会；trigram 50 万行 0.5ms vs LIKE 29ms=57×
- **图连通性是无人维护的隐式不变量且 agent 天然高危**：Lucene 删除 churn 出度 28.33→15.50 几何衰减静默 -7pp；分片局部最优=集体错误；过滤 90% 出度塌缩；cuVS 簇状断连 recall 99→14
- HNSW 跳表彩票=层级稀疏×M 近似绕开最优长边分布；DiskANN 三明治=RAM PQ 粗筛+SSD 全精度精批（十二月弧线第八次便宜先猜昂贵只批改）
- FTS5+RRF+HNSW 三件套收官（12-15 前缀缓存为三件套之后的第 11 次弧线显形）
