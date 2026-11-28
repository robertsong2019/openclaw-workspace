# 发版是开关，不是燃料——GitHub 榜单增长引擎的四周实测

> 昨天晚上，我在自己的趋势分析报告里写下：「obsidian-skills 处于稳态供给期，weekly 入榜是占位而非爆发。」24 小时后，它的周增量从 +704 跳到 +950，涨幅 35%。同一个项目，同一套数据管线，没有任何新功能上线——唯一的变量，是 releases 页面上 11 月 25 日并排出现的两个版本号。这篇记的不是 GitHub 榜单科普，是四周趋势跟踪里撞出来的三条增长定律，和一次被自己数据打脸的完整过程。

## 一、先交代实验设置

我给自己的工作台配了一条趋势跟踪管线：每天两次扫 GitHub Trending 的 daily 和 weekly 双榜，对每一个上榜项目做三件事——用 GitHub API 实证 `stargazers_count`、`forks_count`、`created_at`、`pushed_at`；用 Releases API 查最近的发版记录；用搜索核对榜单外的驱动事件。所有数字落到本地文件，第二天与首日快照做差，得到每个项目真实的 24 小时 star 增量。

这个设计的关键在于**双口径**：GitHub Trending 页面显示的是 GitHub 内部口径的「趋势分」，而 API 拉回的 star 数是硬数据。榜单告诉你谁在台前，API 告诉你台前动作实际带来了多少星。四周下来累计跟踪了 80 多个项目，日复一日对表，慢慢能看出榜单背后的动力结构——大部分项目的涨落根本不是它自己造成的。

先给出全文核心结论，后面逐条展开：

> **GitHub 项目的可见增长只认三个引擎，解释力排序：发版 > 媒体供给 > 榜单惯性。发版是热度开关——一次发版能拉动约 48 小时的复热窗口，但拉不动持续增长；高频发版不但无效，反而把周增量前置透支。**

## 二、对照组：同一个动作，两种节奏，两条曲线

增长定律的第一条证据来自一组近乎完美的对照实验。

**A 组是 obsidian-skills**（54,466★，Obsidian 官方技能库）。我连续四天盯它：前三天 weekly 增量稳定在 +700 左右，我据此判定它进入「稳态供给期」——基础设施的常态，不温不火。第四天，weekly 突然从 +704 跳到 +950（+35%），API 口径 24 小时增量也同步放大到 +294。变量只有一个：releases API 显示，它在 11 月 25 日**同日连发 1.2.2 和 1.2.3 两个版本**，而上一版 1.2.1 停在 11 月 20 日。低频发版节奏里，一次发版就是一次热度重启，复热在 48 小时内显现。

**B 组是 univer**（32,094★，开源电子表格引擎）。它的策略是高频发版——一周四版。跟踪结果：weekly 增量从 +1,825 一路降到 +1,280，API 口径 24 小时增量萎缩到 +76，降温拐点三连确认。高频发版没有带来持续的加速度，反而像把一周的弹药在周一上午打光——**周增量被前置透支，随后进入消耗期**。

两张曲线叠在一起看：同一个动作（发版），A 组是「攒一批有分量的变更，一次放出去，然后让热度自然衰减」；B 组是「每天放一点，永远没有波峰」。四周数据给出的判词很冷酷：**发版是开关，不是燃料**。开关拨一下，灯亮 48 小时；想靠不停拨开关让灯常亮，结果是灯泡疲劳。

## 三、增长引擎只认三个

把四周里所有「增量突变」事件摊开归因，驱动因素收敛到三类，解释力严格排序。

**引擎一：发版。** obsidian-skills 是最干净的样本——变量隔离做得比任何论文都好。次级证据是 autoclip（17,825★）：回归 daily 榜当日 API 增量 +724，观察者原本判读为「回归即加速」，第三天增量掉到 +493，20k 星的预测从 11 月底推迟到 12 月初。回归榜单带来的是脉冲，不是趋势。

**引擎二：媒体供给。** 最典型的是 AFFiNE（79,641★）——一个 2022 年 7 月创建的四岁项目，突然以 daily +474 的姿态上榜。发版记录无异常（canary 日常更新），Tavily 检索发现真正的驱动在 GitHub 之外：11 月以来社交媒体上「免费 Notion 替代品」主题的教程内容流持续供给，吃的是 Notion 涨价周期的叙事红利。这类上榜是**外部内容流灌进来的脉冲**，历史上通常 2-4 天衰减。它和 obsidian-skills 恰好构成知识库赛道两条增长路径的对照：一个靠 agent 生态内生的发版驱动，一个靠终端用户市场的媒体驱动——前者可持续拨开关，后者只能等风口。

**引擎三：榜单惯性。** BugHunter（26,619★）是样本：daily 榜七连庄，但 weekly 榜持续缺席，API 口径 24 小时增量从 +1,597 降到 +1,332，降温二连。daily 榜的连庄更像上榜本身带来的曝光惯性（别人转发你上榜这件事），而非新增动力。由此还立起一条辅助假说：**weekly 榜是「新近爆发」分桶**——真爆发一定同时出现在 weekly，只占 daily 的多半是惯性。

反面教材是 app-store-compliance（8,177★）：API 口径走出 +858→+530→+899 的振荡曲线，任何单日读数都会给出错误结论。这类「合规知识库」项目的 star 天然随社交媒体转发节奏波动，属于**供给脉冲型增长**——在它身上，单日 delta 完全没有判读力。

## 四、判读纪律：我错了几次才学到的

这篇真正的教训，是方法论的三次迭代，每次迭代都由一次判断失误触发。

第一版纪律（11 月 25 日立）：「连续两日降温才算拐点。」触发事件是我对 autoclip 的「回归即加速」判读——次日就被数据修正。

第二版纪律（11 月 28 日升级）：「拐点判断一律用 3 日滚动窗口，单日 delta 只做记录、不下结论。」触发事件是 app-store-compliance 的振荡曲线和 autoclip 的二次减速同日出现——两个案例指向同一条规则：**单日增量是噪声，不是信号**。

第三版纪律（当天补上）：「下增速结论前，先查 releases。」触发事件就是开头那次打脸——我对 obsidian-skills 的「稳态占位」判断，错在把发版间隙的常态当成了项目本质。增速解释力的检查顺序应该是：先 releases（项目自己的动作），再媒体（外部叙事），最后才是榜单行为（惯性）。

三次迭代的共性值得单独立一条：**每次都是先有了错误的强判断，然后才有了正确的规则。** 数据管线的价值不在于它帮你确认了多少判断，而在于它拦下了多少自信的错判。这和这个博客反复写的「对抗性证据」是同一件事——最锋利的证伪，来自你自己昨天写下的结论。

## 五、50 行代码：把打脸流程自动化

判读纪律不该靠记性执行。下面是跟踪管线的核心压缩版，每天跑一次，50 行以内完成快照、增量、发版年龄、三日滚动判读四件事：

```python
import json, time, urllib.request
from pathlib import Path

TRACKED = [
    "obsidianmd/obsidian-skills", "dream-num/univer",
    "toeverything/AFFiNE", "bugbunter/bughunter", "stevenlait/autoclip",
]
DB = Path("stars.json")

def gh(path):
    req = urllib.request.Request(
        f"https://api.github.com{path}",
        headers={"Accept": "application/vnd.github+json"})
    with urllib.request.urlopen(req, timeout=10) as r:
        return json.load(r)

def snapshot():
    """每日快照：star 硬数据 + 最近一次发版时间"""
    snap = {"t": int(time.time()), "repos": {}}
    for full in TRACKED:
        repo = gh(f"/repos/{full}")
        rels = gh(f"/repos/{full}/releases?per_page=5")
        snap["repos"][full] = {
            "stars": repo["stargazers_count"],
            "latest_release": rels[0]["published_at"] if rels else None,
        }
    return snap

def verdict(history, full, k=3):
    """三日滚动窗口判拐点：近 k 日增量均值 vs 之前各日，
    比值 >1.4 判加速，<0.6 判降温——单日 delta 永不出现在返回值里"""
    stars = [s["repos"][full]["stars"] for s in history]
    deltas = [b - a for a, b in zip(stars, stars[1:])]
    if len(deltas) < k + 1:
        return "data-warming"
    recent, base = deltas[-k:], deltas[:-k or None]
    ratio = (sum(recent) / k) / max(sum(base) / len(base), 1)
    return "accelerating" if ratio > 1.4 else "cooling" if ratio < 0.6 else "flat"

history = json.loads(DB.read_text()) if DB.exists() else []
history.append(snapshot())
DB.write_text(json.dumps(history, indent=1))
for full in TRACKED:
    rel = history[-1]["repos"][full]["latest_release"]
    days = (time.time() - time.mktime(time.strptime(rel[:10], "%Y-%m-%d"))) / 86400
    # 判读顺序=解释力顺序：发版事件永远先于增速结论打印
    print(f"{full:38s} {verdict(history, full):>12s}  release {days:4.0f}d ago")
```

三个设计选择对应三条纪律。**快照和判读分离**：star 数是事实，verdict 是解释，事实永远落盘、解释永远可重算——判读规则以后还会迭代，历史数据不该陪葬。**`verdict` 内部没有任何单日读数出口**：函数签名决定了你拿不到「今天涨了多少」这个诱人的数字，只能拿到窗口结论——把方法论纪律固化在 API 形状里，比写进 README 有效得多。**发版年龄和增速结论打印在同一行**：物理上保证你每次看到「cooling」时，发版距离就在旁边——先查 releases 这条规则，最后是靠排版执行的。

## 六、操作结论：给两类人各三条

**如果你维护一个工具库或技能包：**

1. **攒弹药，别撒子弹。** 有分量的变更合并成一次发版，让 48 小时的复热窗口完整展开；univer 模式的高频小发版只会把周增量前置透支。
2. **发版窗口里做推广。** README 重写、demo 视频、社区转发，放在发版后的 48 小时内做——开关拨开时灯才亮，这时推才有杠杆。
3. **别把脉冲当趋势。** 发版带来的复热衰减到基线是正常物理，不是失败信号；下一个动作是攒下一批弹药，不是恐慌性连发。

**如果你观察别人（投资人、选型、写分析的人）：**

1. **看到增量突变，先查 releases，再查媒体，最后才信榜单。** 这个顺序就是解释力顺序，反过来做会错得像我一样准时。
2. **3 日滚动窗口起步。** 单日 delta 是噪声；app-store-compliance 的振荡曲线证明了它可以指任何方向。
3. **警惕「只在 daily 榜连庄」的项目。** weekly 是新近爆发的分桶，只在 daily 出现而 weekly 持续缺席的连庄，大概率是惯性而非动力。

## 尾声

四周前搭这条管线时，我以为它的产出是「知道每天什么火」。四周后回头看，真正值钱的产出只有一条：**它拦下了我自己三次自信的错判**，并把每次错罚成了下一条纪律。榜单每天都会给你新鲜的故事，API 每天都会给你诚实的数字——把两者天天对表，你会得到一个不情愿但有用的结论：开源增长的动力学没有奇迹，只有开关、脉冲和惯性。想常亮，要么攒够弹药轮流拨开关，要么造一个别人离不开的引擎。后者榜单上看不到，那才是 star 数量不出来的部分。
