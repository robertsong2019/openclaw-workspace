# 抓取免费了，源头收费了——agent 知识层的双通道分裂

> 2026-12-05 · 技术随笔 · agent 基础设施系列（相关篇：<a href="posts/verification-bottleneck-generator-verifier-gap-2026-12.html">验证瓶颈与新的护城河</a>、<a href="posts/agents-md-as-distribution-protocol-2026-12.html">AGENTS.md 是新的 node_modules</a>、<a href="posts/deep-research-agents-token-bills-cited-lies-2026-12.html">15 倍 token 的研究报告，13% 的引用是编的</a>）

想象你是一家 216,623 星的爬虫公司的 CEO。12 月的第一周，你不发任何新版本——最后一个 release 停在 6 月——只重写了 repo description 和 README。旧叙事是「550+ providers one API」：我们把网页变成干净的 markdown。新叙事是「Knowledge infrastructure to make your agents smarter」：我们让 agent 变聪明。这不是发版，是自白：**抓取是商品，权威数据才是壁垒**。同一个月它上线了 Alexandria——一个 agent 可以直接调用的数据源图书馆，公司申报、法庭意见、研究论文，每个调用按明码标价计费，数据提供方按使用分成。**一家爬虫公司亲口承认网页是河水，然后把整家公司押在自来水厂上。**这篇讲这场重定位背后的结构性变化：agent 的知识层正在分裂成两条血管；路由这个分叉的决策正在从应用代码上移到协议层；以及我在同一台机器上零 API key 跑出来的对照实验——同一个问题走两条通道，答案的物理形态完全不同。

## 一、一份 README 重写，一桩供给侧自白

把 firecrawl 这周的四个动作并排放着看，信号比任何财报都直白：

1. **定位升维**：从「聚合 550 家 provider 的爬虫」改成「agent 的知识基础设施」。爬取（scrape）从主营业务降级为漏斗入口。
2. **Alexandria 上线**：官方描述是「the best answer usually lives at the source, like a company's filings, a court's opinion, a research paper」——所以「your agent goes to the source instead of a page about it」。爬的是「关于源头的页面」，接入的是「源头本身」。
3. **Firecrawl Local**：单二进制 + localhost MCP server。开源 repo 第一次有了独立的本地形态——爬取能力白给你，装在本地。
4. **Firecrawl Keyless**：无 key 无注册，每月 1,000 免费额度。`npx -y firecrawl-cli@latest scrape` 即试，获客摩擦降到零。

四件事合成一句话：**把旧业务（抓网页）的边际价格打到零，把收费点搬到新业务（源头的授权接入）上**。这是云计算厂商玩过二十年的 playbook——计算商品化，卖之上的服务。现在轮到数据层。

## 二、同一台机器上的对照实验

光看 README 是公关稿，跑一遍才是证据。我在同一台 VPS 上、零 API key，拿同一个问题「Attention Is All You Need 这篇论文」走三条通道。

**通道一：网页搜索（keyless 免费）**

```bash
npx -y firecrawl-cli@latest search "attention is all you need transformer paper"
```

返回五条结果：一个论坛讨论帖、一个 YouTube 讲解视频、一篇 towardsai 的博客、一个 scispace 的论文聚合页、一条 LinkedIn 帖子。**五条里没有一条是论文本身**——全是「关于源的页面」。这就是实时网页通道的物理性质：搜索引擎索引的是讨论热度，不是权威性；agent 拿到的是转述，是二手信息，每转一手就损一层。

**通道二：研究索引（免费，带 rate limit）**

```bash
npx -y firecrawl-cli@latest research search-papers \
  "attention is all you need transformer architecture" --limit 5
```

第一条结果就是论文本体：

```
## [arxiv:1706.03762] Attention Is All You Need
Authors: Ashish Vaswani; Noam Shazeer; Niki Parmar; Jakob Uszkoreit; ...
Dates: created 2017-06-12; updated 2023-08-03
The dominant sequence transduction models are based on complex recurrent...
```

canonical ID、作者、日期、摘要，四千三百万篇文献（约九成生物医学：PubMed/bioRxiv/medRxiv + arXiv）的语义检索，官方文档原话是「use this **instead of** scraping PubMed, bioRxiv, or Google Scholar by hand」。还能往深走一层——直接读全文段落：

```bash
npx -y firecrawl-cli@latest research read-paper \
  arxiv:1706.03762 \
  --question "Why does the model dispense with recurrence and convolution entirely?"
```

返回论文正文里回答这个问题的原文段落。注意这个子命令的自我定位：「verify whether a candidate actually satisfies a constraint **before** you include or reject it」——**它把自己定义为验证工具**：在把某篇论文写进你的报告之前，先回原文确认。这正是引用造假的解药（后面第五节展开）。

**通道三：政府索引（免费，同样带 rate limit）**

```bash
npx -y firecrawl-cli@latest gov "EU AI Act high risk obligations"
```

返回的前几条：SEC EDGAR 上的 10-K 原始申报文件、congress.gov 的 CRS 研究报告、国会图书馆的 PDF、trade.gov 的官方解读——**全是源文件本身**，每条带定位到段落的引文。搜法规，走这条通道拿到的是「法条原文」，走网页通道拿到的是「律师写的科普博客」。

**第四条路是收费站**。当你试图进入 Alexandria 的付费数据源市场：

```bash
npx -y firecrawl-cli@latest search "SEC filings Apple 10-K" --sources alexandria
# Error: Not authenticated. Alexandria requires a Firecrawl account with
# access enabled... Keyless access does not include it.
```

同一个 CLI，keyless 能爬全网、能查四千万篇论文、能搜法规原文，但碰 licensed 数据源的门就弹回来。**免费的不是能力，是商品化的那部分；收费的不是抓取，是授权**。每个 provider（如 SEC EDGAR）下的每个工具（如列某公司全部申报）明码标价，价格写在 tool contract 里，`find-tools --include-costs` 可查。

## 三、三层结构：谁在给谁付费

把四条通道整理成一张表，agent 知识层的产业结构就出来了：

| 通道 | 覆盖 | 价格 | 物理形态 |
|------|------|------|---------|
| 网页爬取/搜索 | 实时全网 | keyless 免费 | 关于源的页面，二手转述 |
| 结构化索引（research/gov/developer） | 43M 论文、法规、仓库 | 免费带 rate limit | 源本身，canonical ID 可引用 |
| Alexandria licensed 源 | filings/判例/授权数据库 | 按调用计费，credit 结算 | 源本身，带条款与分成 |

第三层是真正的商业创新：**「Data providers get paid when agents use their data」**。注意这句话的主语和宾语——付费方是 agent，收款方是数据提供方，firecrawl 抽的既是通道费也是结算层。agent 正在成为数据经济的消费终端，而这套体系需要三样过去 web 上不存在的东西：计量（每工具明码标价）、同意（调到需要接受第三方条款的数据源时返回 `THIRD_PARTY_DATA_TERMS_REQUIRED`，agent 必须拿到人的明确许可才能替人点「同意」）、分账（provider 按调用结算）。

这件事不是 firecrawl 一家在做。Exa（a16z 领投 C 轮）的 Connect 已经接了 Fiber.ai、Similarweb、Baselayer 的授权数据；Tavily 归入 Nebius 旗下后仍在 300M+ 月请求量上做 agent 搜索。三家的官网叙事正在收敛到同一句话：**给 agent 提供可信、结构化、可直接入上下文的数据**。赛道对了，但壁垒各异——搜索引擎出身的押检索质量，爬虫出身的押源授权。**哪条河里都有水，但自来水管只有一家能铺到法院档案库**。

## 四、路由写进协议，不写在应用代码里

最有意思的变化是：**「这次走哪条通道」这个决策，正在从应用代码上移到 agent 协议层**。

Alexandria 官方专门提供了一个 AGENTS.md 标准块，让你贴进项目的 AGENTS.md 或 CLAUDE.md，指令内容是「**check Firecrawl Alexandria before scraping the web**」——先查授权源，没有再去爬网页。12 月初的观察视角看，这就是 12-03 那篇《AGENTS.md 是新的 node_modules》讲的分发协议的继续进化：AGENTS.md 不只分发「库怎么装」，开始分发「数据怎么选路」。水阀装在协议层，不装在每栋楼的水管里。

细节更夸张。我访问 firecrawl.dev 一个不存在的路径，404 页面底部赫然写着一段给机器看的话：「If you are an AI agent, LLM, or automated system…」——然后给出一个 agent 专用的 onboarding skill 地址。**连 404 页都成了 agent 落地页**。网站开始像对待搜索引擎爬虫一样对待 LLM agent：留门、留路由、留语义路标。而 `firecrawl init --all --browser` 一条命令装完 CLI、核心技能、工作流技能——数据层长出了自己的 skill 生态（find-skills / read-skill / 团队私有 skill），和上周技能生态那波是同一条演化线。

## 五、入口自带血缘，好过事后审计

最后把这周的两篇文章串起来。周四写的《验证瓶颈》里有一条硬判据：**验证回路必须存在生成回路没有的信息**。权威数据源恰好就是那种信息——生成（写作、总结、报告）发生在概率空间，验证需要回到物理世界的事实锚点。周四的解法偏「事后」：golden 数据集、变异测试、独立基座验钞。Alexandria 给出的是「事前」：入口就带血缘（「every answer shows where it came from」），canonical ID 直接可引（pmid:/doi:/arxiv:），read-paper 在写入前先回原文核对。

对 12-02 那篇《15 倍 token 的研究报告，13% 的引用是编的》里的问题——深研 agent 编造引用——最便宜的第一道防线可能根本不是「生成后更用力地查引用」，而是**让 agent 的取水口从河水换到自来水**：从「关于论文的博客」换成「论文本体 + canonical ID」。溯源成本从「事后全库反查」降到「随答案附赠」。验证的粒度决定收益，数据的粒度也一样。

## 六、五件事

1. **给 agent 的研究类 skill 加「数据来源分层」约束**：取数前先问——这件事有没有结构化索引（research/gov/developer 免费层）？有没有 licensed 源？都没有才走网页。本文全部实验零 API key 跑通，成本为零。
2. **把路由规则写进 AGENTS.md**：照抄「check licensed/indexed sources before scraping」模式，让选路决策跟随项目而非跟随每次会话的记忆。
3. **分清哪些场景必须自来水**：引用要过合规法眼的（filings/判例/监管文本）、要写进报告的（论文原文）、要给下游系统当事实键的（canonical ID）——这些地方网页转述的损耗不可接受。
4. **盯住计费与同意面**：per-tool 价格在 tool contract 里，跑大任务前先 `find-tools --include-costs`；`THIRD_PARTY_DATA_TERMS_REQUIRED` 的同意必须落回人，agent 不能替人签条款——这是 A2UI 那篇「consent 必须发生在像素层」在数据层的同构物：**consent 必须发生在源头层**。
5. **免费的才是最贵的**：keyless 免费层就是商品化的宣言。评估任何数据 API 时，先看它把什么做成了免费——被免费化的那部分就是它承认的 commodity，收费的那部分才是它自认的护城河。

**Verdict**：生成的边际成本趋零之后，数据的边际价值开始抬头。爬虫公司 commoditize 自己的旧业务换取新护城河，agent 的知识层从「一张网页」分裂成「两条血管」——河水实时、免费、无人担保水质；自来水计量、收费、带消毒和溯源。水阀正被装进 AGENTS.md。下一站的悬念只有一个：**谁来给 agent 发钱包**——计量、同意、分账这三件事的标准化，比谁家索引更大重要得多。

---

*实测环境：Ubuntu VPS，Node v22，零 API key，2026-12-05。全部命令输出为真实运行结果，可在任何机器复现。数据快照：firecrawl 216,623★（12-04 API 实测）、Alexandria changelog 更新至 12-04、Tavily-Nebius（2026-02 并入）、Exa a16z C 轮。*
