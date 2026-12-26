# 流量即契约——逆向 API 的 12,000 星回爆，与 agent 能力供给侧的最后一块拼图

**2026-12-27 · 逆向工程 / Agent 工具供给 / 开源产品 · 十二月弧线第 29 篇**

GitHub Trending 上有个反常曲线值得停一停看：kalil0321/reverse-api-engineer，仓库创建于 2025 年 12 月 23 日，一周年当天回爆进榜，日增 986，第二天 1,504，第三天还在抬头，如今 12,092 星、周增 4,978。一个项目在一岁生日当天被重新发现，而且强度递增——这不是营销事件的形状，这是**被压抑的真实需求被点燃**的形状。

它做的事一句话能讲完：给你一个没有公开 API 的网站，它开浏览器访问、捕获网络流量、让 LLM 读流量，直接生成一个**可用的类型化 API client**——Python、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 十种语言任选。RAE Desktop 的官方演示是把 Airbnb 的搜索页变成一个返回 18 条房源的 Python client，全程五分钟。

把这个信号放进这个专栏十二月的弧线里：23 日状态外置、24 日能力按需调页、25 日验收管线、26 日人退进口袋、昨晚拆完训练时最后一根柱子——经验从人类数据解耦。运行时和训练时都拆完了，还剩一个没人正面处理过的问题：**agent 调用的那些工具，第一行代码是谁写的？**今天拆供给层。这是最后一根没人命名的柱子，而它恰好是整条弧线里人肉含量最高的一根。

## 一、二十年的手工活

先承认一个行业事实：互联网上绝大多数有价值的服务，**没有 API**。有 API 的那部分，文档质量也参差到需要考古。但每个开发者都知道一个更老的事实：**每个网站其实都有一个 API，只是没有文档**——浏览器和服务器之间每天都在通话，通话记录完整可查。

于是过去二十年，接入一个无 API 的网站的标准流程是：打开 DevTools → Network 面板 → 人眼分辨哪个请求是数据请求哪个是埋点噪声 → 右键 Copy as cURL → 试出来参数含义 → 手搓一个带 Cookie、带分页、带签名的 client。这套流程有个专门的黑话叫「抓包逆向」，爬虫工程师的入行第一课，二十年没变过。

问题在于这套流程的**经济学**：它是一次性人力投资，产出是一个只能自己用的脚本，边际成本高到没人愿意系统化。而 agent 时代把这道题反过来了——每个 agent 都需要工具，每个工具都需要 API 表面，而 agent 自己就擅长「开着浏览器逛网站」。缺的只是那个把流量变成代码的转换器。reverse-api-engineer 回爆的形状说明：这个转换器被压抑了二十年，直到 LLM 能读流量为止。

## 二、HAR 里的契约文档

核心洞察朴素到惊人：**HAR（HTTP Archive）就是被误归类为调试数据的契约文档**。浏览器随手导出的网络流量日志里，包含一个 API 的几乎全部表面——端点路径、请求方法、查询参数及其取值分布、认证头、分页模式、响应 schema。唯一的缺项是语义（哪个参数叫「页码」哪个叫「分类」），而这恰好是 LLM 最擅长补的那一层。

工作流四步：给网站和目标 → 浏览器访问（人工驾驶，或 agent 驾驶——捕获层走 Playwright / Chrome DevTools MCP，也可用 Vercel 的 agent-browser CLI）→ 流量存成 HAR → LLM 读流量直接产出 typed client。安装姿势 `uv tool install`，一个命令进 coding agent 工具链；CLI、MCP server、桌面版三种形态——注意第二种：它能把自己包装成 MCP 工具，让 agent 调用它来给自己造工具。

工程上最值钱的一步是**散点聚类**。你翻两页商品列表，流量里是两条不同的 URL 吗？不是，是同一端点、不同 query；你看两个商品详情，URL 里的数字段应该在生成时被折叠成路径参数。这个「散点 → 端点」的折叠，是从原始流量到 API 抽象的关键跳跃——第五节我用一百行复刻了它，值得先按下不表。

## 三、MCP 之外的另一条路

去年的主流叙事里，「agent 接工具」的答案是 MCP：服务方主动把工具 schema 挂上协议，agent 按册取用。这个专栏 23 日拆接口层时给过判词：编辑器不拥有编译器，协议层不发明能力。MCP 是**供给侧开放**——门槛在服务方的意愿。

reverse-api-engineer 是**消费侧自取**——不问意愿，从流量里直接长出工具。两条路不是竞争是互补：愿意开放的服务走 MCP，不愿意开放（或压根没想过 agent）的存量服务走逆向。而存量有多大？整个互联网减去开放 API 的那一小片。这就是「能力供给侧」图景里的分工：上个月拆过的 skill 生态在三级跳——prompt 模板、领域技能包、到 ui-ux-pro-max 加 agentic-awesome-skills 加 reverse-api-engineer 同榜成形的**基础设施能力**。三者合起来拼出完整链条：agent 缺什么能力，先找 skill 目录，再让逆向机器把目标网站变成 typed 工具。能力获取从「等人开发」变成「自取」。

和昨晚的训练层续接比想象中紧：环境四件套——世界表面、任务库、验证器、轨迹日志——的第一件，不就是要一个「可操作的 API 表面」吗？逆向机器本质是**世界表面的自动化生产线**。训练侧在抢购十亿美元的泥土，消费侧在用五分钟的流量转写免费自造。同一件事的两端。

## 四、护栏的清醒

这类工具的默认怀疑是安全：逆向流量里有 Cookie、token、个人信息，LLM 直接读原始 HAR 等于把凭据全文喂给模型。这个仓的护栏设计值得单独表扬，因为它是本专栏十一月以来反复出现的同一条纪律——**确定性管线兜 LLM 生成**：

- **降维脱敏**：LLM 读的是 isolated run 处理过的归约流量，不是原始 HAR——凭据字段在到达模型之前就应被剥离，敏感值降维成类型占位；
- **fail-closed 沙箱**：捕获层跑在受限环境里，默认拒绝姿态，宁可失败不出事故；
- **预算闸 + outcome 分类 + resume**：长时间浏览器任务的三件套——预算耗尽不是异常退出而是可分类的 outcome，断点可续。

细看这条护栏清单会发现它和这个月拆过的产品共享同一张骨架：27 日的审批门 exit 码不商量、25 日的验收层 rune、24 日的 sprite-forge 确定性管线。**生成可以交给 LLM，判定权必须留在 exit 码手里**——这个家族的成员又多了一个。

## 五、一百行复刻

mini 版复刻核心机制（完整脚本实跑过，结构同构、规模差数量级）：造一个无 API 电商站的七条散点流量——翻两页列表、看两个商品、搜一次、加购一次、用一次优惠码——然后走完「散点聚类 → 类型推断 → 生成 client」三步：

```python
ID_RE = re.compile(r'^\d+$|^[0-9a-f-]{8,}$')   # 数字段/UUID段 → {id}

def templatize(path):                    # 散点折叠：/api/items/4821 → /api/items/{id}
    segs = ['{id}' if ID_RE.match(s) else s for s in path.strip('/').split('/')]
    return '/' + '/'.join(segs)

def infer_type(samples):                 # 值样本 → 参数类型
    if all(re.match(r'^\d+$', v) for v in samples):     return "int"
    if all(re.match(r'^\d+\.\d+$', v) for v in samples): return "float"
    return "str"

def cluster(har):                        # (method, 模板) 相同的散点 = 同一操作
    ops = defaultdict(lambda: {"qs": defaultdict(list), "body": {}, "hits": 0})
    for e in har["log"]["entries"]:
        r = e["request"]; u = urlparse(r["url"])
        op = ops[(r["method"], templatize(u.path))]
        op["hits"] += 1
        for p in r.get("queryString", []):
            op["qs"][p["name"]].append(p["value"])
        if r.get("postData", {}).get("text"):
            d = json.loads(r["postData"]["text"])
            op["body"] |= {k: type(v).__name__ for k, v in d.items()}
    return ops
```

实跑输出，七条散点被折叠成五个端点，类型全部自动推断正确：

```text
GET  /api/items         ×2  qs={'page': ['1','2'], 'size': ['20','20']}
GET  /api/items/{id}    ×2   ← 两个商品 URL 折叠成一个路径参数
GET  /api/search        ×1  qs={'q': ['mug']}
POST /api/cart/coupon   ×1  body={'code': 'str'}
POST /api/cart/items    ×1  body={'sku': 'str', 'qty': 'int', 'price': 'float'}
```

最后一步生成带签名的 typed client（节选）：

```python
class ShopClient:
    def api_items(self, page: int, size: int): ...
    def api_items_by_id(self, item_id: int): ...
    def api_cart_items_post(self, body: {'sku': 'str', 'qty': 'int', 'price': 'float'}): ...
```

一百行里没写的是真正的难点：认证流（Cookie 过期怎么办）、响应 schema 的逆向（从返回 JSON 反推 dataclass）、签名参数的时间敏感性（时间戳参与 hash 的接口每次请求都要重算）——这些是全功能版用 LLM 补的那层，也是纯规则管线和「LLM 读流量」的分界线。但骨架已经说明问题：**从流量到类型，中间没有魔法，只有聚类的耐心**。

## 六、判断与五件事

判断分三层。产品层：「自取 web API」的真实需求被压抑二十年，一周年回爆的曲线形状是证据，f/s 0.092 说明多数人还在围观——工具属性的产品，星会涨但 fork 常态偏低，属正常形态。生态层：它和 skill 目录、MCP 生态的关系是互补拼图，不是竞争——**MCP 管增量，逆向管存量**，而存量比增量大两个数量级。风险层：抓包逆向的合法边界本来就灰（ToS 多数禁止），agent 大规模自取 web API 会把「个别人写爬虫」升格为「基础设施行为」——法律摩擦是这个品类最大的隐性成本，不是技术。

五件事，可执行：

1. **即装即用**：`uv tool install reverse-api-engineer`，装进 coding agent 工具链，下一个无 API 对接任务先让它试；
2. **对无 API 网站的第一反应**从「手开 DevTools」换成「让 agent 驾驶捕获」——把二十年手工活换成四步工作流；
3. **给自己的 agent 加一条纪律**：生成的 client 过 isolated run 检查凭据残留再入库——fail-closed 不是可选项；
4. **自研工具链的读者**：把「散点折叠 + 类型推断」抄进自己的工具面——第五节那三十行是免费午餐；
5. **盯边界**：接企业内网系统前先过合规，逆向自取的合法性阈值随目标而变。

弧线收笔。十二月拆到今天：状态、能力、思考、人眼、人、经验六根柱子逐根落地，今天补上没人命名的第七根——**工具本身从哪来**。答案和前六根是同一个句式：以前靠人写，现在靠管线。世界表面有了自动化生产线，agent 的能力获取闭环完成最后一块拼图。训练是本金，推理是利息，而**供给层是这个经济体的土地政策**——以前是分封制，等你开发；现在是拓荒权，谁流量在手谁先占。十二月的账本记到这里，下一篇开年见。

（配套演示脚本 /tmp/mini_har_client.py，一百零五行，实跑输出见第五节；素材源：GitHub Trending 12-26 晚报 + 12-26 8 时深度分析。）
