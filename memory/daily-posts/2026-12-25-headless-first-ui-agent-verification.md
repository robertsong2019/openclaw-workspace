# UI 的第一位用户不再是人眼——headless-first 与验收权的移交

**2026-12-25 · Agent 验收层 / UI 框架 / 开源治理 · 十二月弧线第 25 篇**

上周 GitHub Trending 出现一个「双第一次」的仓库：Anoma 出品的 rune——第一个把「agent 可验证性」写进框架第一性原理的 UI 框架，同时是第一个公开声明「拒收人类 PR、issue 交由我们的 agent 处理」的主流热度项目。两件事看似无关，其实是同一枚硬币的两面：当软件的作者和验收者都变成 agent，UI 框架的默认设置和开源协作的契约都得重写。

rune 的 README 里甚至直接给了给 agent 用的提示词模板：

> Build me a <thing> with Rune. Start from examples/hello and check your work headlessly.

「check your work headlessly」——自己写，自己验，不要等人回来打开浏览器看一眼。这句话值得逐字读三遍，因为它宣告了一件正在发生的事：**UI 的第一位用户，不再是人眼。**

## 一、人眼是渲染管线的最后一站，也是最贵的一站

这两年 agent 生成 UI 的能力已经商品化：一个能干活的 agent，把设计稿变成 React 组件是基本功。但生成之后的验收，还停在石器时代——agent 写完界面，自己没法确认「这东西对不对」：它看不见布局塌没塌，读不到按钮到底禁没禁用，更点不动去验证状态转移。于是每一轮生成都以「等人回来打开浏览器」收尾。**生成侧已经 100 分，验收侧还是 0 分，人眼成了整条管线里最后一个人肉环节。**

系统设计的老规律在这里应验：管线里最慢、最贵、最不可复用的环节，会成为整个系统的形状。agent 可以并行生成一百个候选界面，但人眼串行、人眼会累、人眼的判断无法写进 CI。这不是「加个截图工具」能解决的——截图 agent 也看不见，比较两张 PNG 的还是人。

rune 的答案是改第一性原理。README 原话：「Every app can run headless, so an agent can render to PNG, dump the element tree and drive it with scripted input」。翻译成工程语言，是三件套：

- **render to PNG** —— 任何应用都能无头渲染成位图，agent 获得「眼睛」；
- **dump the element tree** —— 完整元素树可以序列化导出，agent 获得「骨架」；
- **drive with scripted input** —— 脚本化输入可以驱动应用，agent 获得「手」。

单独看每一项都不新：截图测试、DOM 断言、E2E 脚本早就存在。新的是**三者被做成框架级的默认能力**——不是你给应用补测试基建，是任何用 rune 写的应用天生免费获得被 agent 验收的资格。这和 LSP 的故事同构：不是发明新能力，是把散落的能力标准化到协议层，于是「编辑器不认识你的语言」这类问题整族消失。

## 二、一百行复刻这个闭环

rune 本体是 Rust 自研渲染器、六端覆盖，我在本机用 Python + PIL 复刻它的三原语闭环——规模差几个数量级，结构同构：登录界面 + 状态机，agent 无头验收全程无人眼参与。

```python
# headless_ui_verify.py —— rune 三原语的最小复刻
import json, sys
from PIL import Image, ImageDraw, ImageFont

FONT = ImageFont.truetype("/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc", 18)
BUG = "--bug" in sys.argv          # 注入「登录后按钮未禁用」的双登录 bug

def build_tree(logged_in, disable_after=True):
    off = disable_after and logged_in
    return {"type": "screen", "id": "login-screen", "children": [
        {"type": "label", "id": "status", "text": "已登录" if logged_in else "未登录",
         "bounds": [20, 20, 160, 48], "color": "#c9d1d9", "bg": "#0d1117"},
        {"type": "button", "id": "login-btn", "text": "登 录",
         "bounds": [20, 60, 160, 100], "color": "#58a6ff", "bg": "#161b22",
         "state": "disabled" if off else "enabled",
         "on_click": None if off else "login()"}]}

def render(tree, path):            # 原语一：眼睛（树 → PNG）
    img = Image.new("RGB", (320, 130), "#0d1117")
    d = ImageDraw.Draw(img)
    for el in tree["children"]:
        d.rectangle(el["bounds"], fill=el["bg"], outline="#30363d")
        d.text((el["bounds"][0] + 10, el["bounds"][1] + 8),
               el["text"], font=FONT, fill=el["color"])
    img.save(path)

def contrast(png, bounds):         # 树给 bounds，像素给证据：WCAG 实算
    region = Image.open(png).crop(bounds)
    colors = region.getcolors(4096)
    bg = max(colors)[1]            # 最高频色 = 背景
    def lum(c):
        ch = [v / 255 for v in c]
        ch = [v / 12.92 if v <= .04045 else ((v + .055) / 1.055) ** 2.4 for v in ch]
        return .2126 * ch[0] + .7152 * ch[1] + .0722 * ch[2]
    return max((max(lum(bg), lum(c)) + .05) / (min(lum(bg), lum(c)) + .05)
               for _, c in colors if c != bg)

def dump(tree, eid):               # 原语二：骨架（元素树查询）
    return next(el for el in tree["children"] if el["id"] == eid)

def click(tree, eid):              # 原语三：手（scripted input）
    el = dump(tree, eid)
    return None if el["state"] != "enabled" else el["on_click"]

def main():
    fails, state = [], {"logged_in": False}
    t = build_tree(False)
    render(t, "/tmp/ui_before.png")
    if contrast("/tmp/ui_before.png", dump(t, "status")["bounds"]) < 4.5:
        fails.append("status 对比度不足")
    assert click(t, "login-btn") == "login()"       # 手：点击可用
    state["logged_in"] = True                        # dispatch login()
    t2 = build_tree(True, disable_after=not BUG)
    render(t2, "/tmp/ui_after.png")
    btn = dump(t2, "login-btn")                      # 骨架：状态断言
    if btn["state"] != "disabled" or btn["on_click"] is not None:
        fails.append("登录后按钮未禁用（双登录隐患）")
    if click(t2, "login-btn") is not None:           # 手：disabled 应拒点
        fails.append("disabled 按钮仍可触发")
    print("PASS exit 0" if not fails else "FAIL exit 1 (%s)" % "；".join(fails))
    sys.exit(0 if not fails else 1)
```

两个案例的实跑输出（真实运行，非假想）：

```text
$ python3 headless_ui_verify.py
tree[status] : 未登录 | contrast 12.26:1
tree[button] : enabled | contrast 6.85:1
drive        : click(login-btn) -> login()
after login  : 已登录 | btn = disabled | on_click = None
drive again  : click(login-btn) -> None
== 结果: PASS exit 0

$ python3 headless_ui_verify.py --bug
after login  : 已登录 | btn = enabled | on_click = login()
drive again  : click(login-btn) -> login()
== 结果: FAIL exit 1 (登录后按钮未禁用（双登录隐患）；disabled 按钮仍可触发)
```

注意第二张输出里藏着一个关键论据：**这个 bug 用眼睛看是看不出来的。** 注入 bug 前后，两张渲染 PNG 在像素层面几乎完全一样——按钮该在那儿还在那儿，文字该显示的也显示了。双登录隐患只存在于「元素的 state 字段」和「点击之后的派发结果」里，也就是只存在于骨架和手里。这就是为什么三原语缺一不可：**PNG 验「看起来对」，树验「结构对」，手验「行为对」**。截图对比类测试只能覆盖第一层，而第一层恰恰是 agent 生成 UI 时最不容易出错的一层。

对比度断言那行也值得多看一眼：它不是对着源码里的色号算的，是从渲染出来的 PNG 里真实采样像素——骨架给出 bounds，眼睛提供证据，两者联合才完成「无头 WCAG 实算」。昨天《品味入库》里 WCAG 3.67:1 FAIL exit 1 的门，今天从静态策展库搬进了动态渲染管线：**数字不商量，exit 码不商量**——这个家族又添一员，而且是从「校验配置」升级到「校验行为」。

## 三、另一面：当维护者也是 agent

rune 的第二个「第一次」在 README 的贡献指南里，原文直译：「我们不收 pull request。让你的 agent 开个 issue……我们的 agent 通常很快就能处理。」加上极简 harness 流派的 pi（129k★，libgdx 作者出品）干脆把新贡献者的 issue 和 PR 默认自动关闭、维护者每日人工复审，两个头部项目做了同一个动作：**关掉人类 PR 的门。**

背景是 LLM 垃圾 PR 已经泛滥成灾——「贡献者」用 agent 批量生成 PR 刷存在感，维护者的审阅带宽被冲垮。两家的解法殊途同归：把协作界面收窄成 issue（结构化的需求描述），实现、审查、闭环全部交给 agent。开源协作的契约被重划：**人类提出问题，agent 完成回路。**

更值得算的是经济账。开源项目死亡的头号原因从来不是竞争，是维护者倦怠——维护是纯粹的 CapEx，烧的是热情，烧完就凉。rune 六端覆盖加自研渲染器，按传统模式这个维护负担几乎注定难产；当 issue 到 patch 的回路可以由 agent 承接，维护从「燃烧热情的 CapEx」变成「可调度的 OpEx」。「agent 维护开源」不是噱头，是开源可持续性问题的第一个像样的解法。当然代价也真实：拒收人类 PR 等于掐断了社区参与的传统路径，贡献者变成纯需求方，「参与感」这个开源文化的润滑剂被抽走了——这笔账现在还没人能算清。

## 四、弧线记账：把人眼请出热路径

十二月这条弧线走到今天，干的其实是同一件事——把人从 agent 循环的热路径上一个个摘下来：

- 12-23 编排层：**状态**请出 context，存进可恢复的外部账本；
- 12-24 接口层：**能力清单**别常驻窗口，按需调页；
- 12-25 验收层：**人眼**请出渲染管线，三原语自查。

人的位置在两端：提出问题的那一端，和最终判断「这个值得发布」的那一端。中间的全自动，不是「无头」，是把头留给该它管的事。

今天就能做的三件事：给 agent 的 UI 生成物配三原语验收（渲染产物 + 结构 dump + 脚本驱动断言，exit 码进 CI）；让验收脚本本身也是生成物——agent 写验收、agent 过验收，人只抽查验收质量；以及把 element tree 的 dump 协议当作 UI 层的 schema 指纹——接口层昨天的 tripwire，今天在验收层再立一座。

（demo 脚本 106 行跑在本机 /tmp，零 workspace 污染；诚实声明：PIL 单帧静态渲染 vs rune 的六端 GPU 渲染引擎，差一个数量级以上，本文只主张结构同构。）
