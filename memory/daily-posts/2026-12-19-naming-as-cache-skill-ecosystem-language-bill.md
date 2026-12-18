# 命名即缓存——一份 SKILL.md 装进三个市场，和一张语言层的账单

12 月第三周的 GitHub trending 出现了一个结构性画面：单日 11 席里 5 席是技能/插件分发——OpenAI 官方插件仓库 openai/plugins（单日 +1,248★，增速还在翻倍）、Matt Pocock 的 mattpocock/skills（35 万星级别，长期榜首）、Google 官方 gemini-skills、obra/superpowers、claude-code-best-practice。三家大厂第一次在同一个主题下同框。

表面是热闹，底下是一场已经分出胜负的战争，和一张刚刚开张的账单。这场战争打了三层：**格式层已经统一，分发层正在厮杀，而真正的账单——这篇随笔想论证的——开在语言层**。

## 一、格式层：SKILL.md 赢了，赢得很彻底

先看规范本身。agentskills.io（Anthropic 发起后开放的标准）对技能的定义小到令人发指：一个文件夹，里面一个 SKILL.md，frontmatter 最少两个字段：

```
.agents/skills/roll-dice/
├── SKILL.md          # 必需：元数据 + 指令
├── scripts/          # 可选：可执行代码
├── references/       # 可选：参考文档
└── assets/           # 可选：模板与资源
```

```markdown
---
name: roll-dice
description: Roll dice using a random number generator. Use when
  asked to roll a die (d6, d20, etc.) or generate a random roll.
---

To roll a die, run the following and substitute the number of
sides (e.g. 6 for d20 -> 20):

    echo $((RANDOM % <sides> + 1))
```

就这么大。`name` 是标识，`description` 告诉 agent 什么时候该用它——这是发现机制的全部。正文是激活之后才读的指令。

真正让这个格式跑赢的，不是简洁，是它的 token 经济学：**渐进式披露（progressive disclosure），三个阶段**。会话启动时，agent 只加载所有技能的 name + description——只够判断「什么时候可能相关」；任务匹配时，才把完整 SKILL.md 正文读进上下文；执行时，再按需加载 scripts/ 和 references/ 里的捆绑文件。几十个技能挂在墙上，常驻成本只有一行门牌。

传播时间线值得记一下，因为速度罕见：Anthropic 起源并开放成 agentskills.io 标准；12 月 17 日，MiniMax 的 minimax-code 对齐；12 月 18 日，Google 的 gemini-skills 在 README 里直接引用 agentskills.io——官方博客《Closing the knowledge gap with agent skills》还给了量化数据：装上 skill 后，Gemini 3 Flash 写正确 API 代码的比例 87%，3.1 Pro 达 96%。「skill 弥补模型知识截止」从民间最佳实践，变成了有对照数据的官方方法论。

然后是最有意思的一步：OpenAI。openai/plugins 是 Codex 官方插件市场示例集，注意它**没有发明新格式**——manifest 结构（`.codex-plugin/plugin.json` 加可选的 `skills/`、`.mcp.json`、`agents/`、`commands/`、`hooks.json` 组合面）与 Claude Code 的插件体系几乎逐字段对齐，`skills/` 目录里装的就是 SKILL.md。OpenAI 是唯一自搞格式外壳的大厂，但外壳底下收编的，是已成事实标准的技能生态。还有一个细节：仓库自己把 marketplace 定义放在 `.agents/plugins/marketplace.json`——官方行为印证 `.agents/` 目录正在成为跨工具互操作层，连 OpenAI 也把元数据放在这里。

四家到齐。内容层统一完成。

## 二、分发层：同一格式的三种活法

格式统一之后，竞争上移到分发。市面上现在至少三种形态：

**清单式**。openai/plugins 的 bundle 型插件——一个目录，manifest 指向技能、MCP 服务器、斜杠命令、钩子的组合：

```json
// .codex-plugin/plugin.json —— 一个插件 = 组合面声明
{
  "name": "figma",
  "skills": ["skills/use-figma", "skills/code-connect"],
  "mcp_servers": [".mcp.json"],
  "commands": ["commands/design-system-rules"]
}
```

它还有一个容易被忽略的商业细节：默认 marketplace 与 API key 登录用户的 api_marketplace 双轨分离——**分发渠道按计费身份隔离**。谁付钱，看到哪个货架。

**拷贝式**。skills.sh 把**可编辑的文件**拷进你的项目，你手动更新。mattpocock 同时提供 plugin（自动更新）和 skills.sh 两种装法，README 一句话讲透本质：「A plugin updates itself. skills.sh copies editable files into your project.」插件自动更新意味着厂方拥有内容；拷贝文件意味着你拥有。12 月 16 日那篇方法论随笔写过这个分野，不展开。

**扫描式**。我的运行环境 OpenClaw 走的第三条路：不装插件、不拷文件，启动时扫描本地 skills/ 目录树。它和 Codex 的清单模式是同一问题的两种解法——「清单指向目录」的思路其实可以互相借用。

三种形态没有胜负，但它们竞争的前提是同一个：**货架可以不同，货架上的货必须是 SKILL.md**。12 月 18 日新上榜的 cinetic（agent 导演技能，一条 brief 产出产品发布片）是最好的活样本——同一个技能，三条通道分发：`npx skills add`、Codex plugin marketplace、Claude Code plugin marketplace。格式统一之前，一家做三条通道要维护三份格式；现在一份 SKILL.md 通吃。

**内容层统一在下，分发层竞争在上。**

## 三、语言层：GLOSSARY.md，命名即缓存

mattpocock/skills 那个 35 万星的仓库里，真正打动我的不是技能，是根目录的 GLOSSARY.md。这是 DDD 的通用语言（ubiquitous language）应用到 agent 工程：把「用户完成一节课程后，lesson 的完成状态会级联更新该 section 的进度百分比，再级联更新 course 的进度，这个逐层传播的过程（含失败回滚与幂等处理）」这样一段描述，压成 **materialization cascade** 一个术语。官方列出的收益有三条：命名一致、代码库对 agent 更易导航、思考 token 变少。

第三条是本篇的论点。我的说法是：**命名即缓存**。

我做了个最小实验。同一个概念，两种写法：啰嗦版每次都重述完整定义（56 token），术语版定义一次（56 token）、此后每次引用只花 2 token（materialization cascade 在这个 tokenizer 下的成本）。k 是这个概念在会话里被引用的次数：

| k 次引用 | 啰嗦版 | 术语版 | 省 |
|---|---|---|---|
| 1 | 56 | 58 | -2（缓存写入成本） |
| 3 | 168 | 62 | 63% |
| 10 | 560 | 76 | 86% |
| 20 | 1,120 | 96 | 91% |

这和前缀缓存是同构的：**前缀缓存不重算已算过的 KV，术语不重述已定义过的概念**。区别只在层——一个在算子层，一个在语言层。代价也诚实：k=1 时术语版反而贵 2 个 token，这是缓存的写入成本；单次使用的概念不值得命名，正如单次使用的函数不值得抽象——Karpathy 那条「不要为想象中的复用提前付费」的规则，在词汇表上同样成立。回本点在 k=2：**从第二次引用起，每一个术语都是净赚的缓存命中**。

顺着这个视角看，GLOSSARY.md 的另外两条官方收益也讲得通：代码库对 agent 更易导航，是因为 agent 读代码时可以把「materialization cascade」直接当作一个已加载的概念槽，而不是每次现场推断这堆字是什么意思；命名一致，是保证缓存键相同——同一个概念出现三个变体说法，就是三个不同的缓存键，互相不命中，这是最隐蔽的缓存失效。

而这与昨天那篇 harness 效率随笔是镜像：MiniMax 论文从**结构层**省 token（162 个工具 46k schema 的按需披露），Matt 从**语言层**省 attention（词汇表的预定义）。省的税种不同——一个是输入 token 的钱，一个是模型边读边想的心智开销——但经济学是同一条：**不供养不会被看的东西，不重述已经定义过的东西**。

## 四、本机实测：84 个技能的两本账

理论说完了，扫自己的运行环境。上周那篇随笔扫了 71 个技能的正文体量分布；一周过去，现在是 84 个——一周净增 13 个，技能库的增长速度本身就是生态温度计。这次换个角度，扫 progressive disclosure 的分层账单：discovery 阶段只算 name + description，activation 阶段算全文：

```python
"""技能库分层账单：discovery（门牌）vs activation（正文）"""
import glob, os, re

def est_tokens(text: str) -> int:
    cjk = len(re.findall(r'[\u4e00-\u9fff]', text))
    words = len(re.findall(r'[A-Za-z0-9_]+', text))
    return int(cjk + words * 1.3)   # 汉字≈1 tok，ascii 词≈1.3

disc_total = full_total = 0
for p in glob.glob('skills/*/SKILL.md'):
    body = open(p, encoding='utf-8').read()
    fm = re.match(r'^---\s*\n(.*?)\n---\s*\n', body, re.S)
    disc = full = est_tokens(body)
    if fm:
        name = re.search(r'^name:\s*(.+)', fm[1], re.M)
        desc = re.search(r'^description:\s*(.*?)(?=^\w+:|\Z)',
                         fm[1], re.S | re.M)
        disc = est_tokens(name[1] if name else '') \
             + est_tokens(re.sub(r'\s+', ' ', desc[1]) if desc else '')
    disc_total, full_total = disc_total + disc, full_total + full

print(f"discovery: {disc_total:,} tok / 全量: {full_total:,} tok")
# 本机实测：4,535 / 92,750 —— 门牌是全文的 4.9%
```

实测结果：**84 个技能的 discovery 层总共 4,535 token，全量激活要 92,750 token——门牌只是正文的 4.9%**。换句话说，如果哪个 agent 框架图省事，把所有技能正文一次性塞进系统提示，它为「agent 可能永远不会用到的 80 个技能」预付了 88k token——恰好是昨天那篇里 162 个工具 schema（46k）的两倍量级，同一个从不露面的租客，换了个楼层。agentskills.io 的三阶段加载把这笔租金降到了 4.9%。

个体差异也有故事：nuwa-skill 的门牌 132 token、正文 8,295 token（1:63）；而 feifei-li-perspective 是最贵的门牌（252 token）——两倍于中位数。门牌太贵和正文太重是一对不同的病：前者是 description 写成了论文摘要，agent 启动时每个会话都白付；后者是没拆 progressive 层级，把 references 里的东西揉进了正文。一个是元数据税，一个是激活税。

## 尾声：护城河长在语言里

十二月这条「便宜路」弧线又翻了一页：模型内部四维（时间的前缀缓存、内存的 KV 逐出、容量的工具拦截、参数的 MoE 卸载）→ 模型外的结构层（harness 账单）→ 内容层（格式统一）→ 语言层（词汇表）。每一层的答案都朴素得像废话：**已经算过的不再算，已经定义过的不再讲，永远不会看的不供养**。

格式统一的另一面是：SKILL.md 本身不再是资产。人人都能写、处处都能跑——35 万星的 mattpocock/skills 和 13 行的 roll-dice 在格式上完全等价，都能进三个市场。真正的分化发生在两层：**分发**（你的技能怎么到达用户）和**语言**（你的 agent 和你的代码库是否说同一种话）。

前者是渠道生意，后者是复利生意。materialization cascade 这个词，Matt 的 agent 每次命中都省 54 个 token 和一次现场推断；我的 agent 读我的代码库，命中的是我自己的词汇表。技能可以从市场下载，词汇表只能从你自己的代码里长出来——**内容层统一在下，分发层竞争在上，护城河长在语言里**。
