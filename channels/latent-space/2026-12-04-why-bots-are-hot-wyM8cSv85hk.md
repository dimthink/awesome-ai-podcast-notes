---
title: "Why Bots are Hot"
channel: "Latent Space"
published: "2026-12-04"
source_url: "https://www.youtube.com/watch?v=wyM8cSv85hk"
video_id: "wyM8cSv85hk"
tags: ["AI工程", "Grokbot", "智能体", "个人助理", "技能系统", "产品开发", "Cursor", "深度学习", "代理", "人人用户"]
rating: 5
language: "英文"
word_count: 31499
duration: "1:02:38"
---

# Why Bots are Hot

- **Channel:** Latent Space
- **Published:** 2026-12-04
- **Source:** https://www.youtube.com/watch?v=wyM8cSv85hk
- **TL;DR:** AI 工程正从"工具"转向"同事"，真正的挑战不是模型能力而是意图对齐与同理心
- **Tags:** AI工程, Grokbot, 智能体, 个人助理, 技能系统, 产品开发, Cursor, 深度学习, 代理, 人人用户
- **Rating:** 5

## 版本

- [结构化文稿](2026-12-04-why-bots-are-hot-wyM8cSv85hk.structured.md)
- [原始文稿](2026-12-04-why-bots-are-hot-wyM8cSv85hk.transcript.md)

# Why Bots are Hot：Grokbot 团队深度访谈——从 Agents 到 Bots 的范式转变与 AI 工程的未来

## 材料信息

- **标题**：Why Bots are Hot
- **作者/来源**：Latent Space（播客频道）
- **类型**：YouTube 视频字幕 / 播客访谈
- **关键元数据**：
  - 嘉宾：Lauren Tan（P-Stack 作者，Cursor/SpaceX SI 团队）与 Matt Palmer（DevRel，前 Replit）
  - 主题：Grokbot 1.0 发布、个人助理/机器人生态、AI 工程实践
  - 相关背景：Cursor 被 SpaceX 以 600 亿美元收购（2025年8月完成），Grokbot 于 2025年8月发布，2025年9月宣布 40 万周活用户，10月宣布 80 万付费周活用户
  - 节目定位：AIE（AI Engineer）大会现场录制，属于 Latent Space 的 AIE 代码报道系列

---

## 开篇引入

如果你一直在关注 AI 工程领域的变化，你大概已经感受到一股暗流在涌动：我们不再只是说"AI 智能体"（agents）了，大家开始说"机器人"（bots）。这个看似只是词汇变化的趋势，背后其实是一整套产品哲学的转向。当你听 Lauren Tan 说"我的 bot 今天在替我开会"、当你看到 Matt Palmer 用 bot 在 Slack 里和他的同事的 bot 协作完成一个 PR，你会意识到，这些东西已经不再是藏在 IDE 里的代码补全工具了。它们有计算机、有日历访问权、有银行账户连接、有会议席位——它们正在成为真正意义上的数字同事。

这期 Latent Space 的节目录制于 AIE 大会现场，请到了 Grokbot 团队中两位最核心的推动者：Lauren Tan 和 Matt Palmer。Lauren 因为 P-Stack（一个广受欢迎的 AI 技能集）而声名鹊起，成为了 AIE 历史上最受欢迎的演讲者之一；Matt 则因为那些动辄获得数千万次观看的开发者视频而闻名，他的 changelog 内容已经成为展示 Grokbot 更新速度的活教材。这两个人不仅是 Grokbot 的建设者，更是它最重度、最极端的用户。他们的对话实际上是一份来自 AI 工程最前沿的现场报告——关于什么是 bots，它们为什么比 agents 更"热"，以及作为工程师和个人用户，你应该如何进入这个新世界。

下面，让我们完整地走进这场对话。

---

## 详细内容

### 从 Cursor 到 Grokbot：一个 600 亿美元的故事如何重塑了产品形态 `[章节 1：开场背景]`

**核心观点**
Grokbot 的成功建立在一个关键的产品转型之上：Cursor 的领导者们在 2025 年初做出了一个痛苦的判断——IDE 正在死去，云代理才是未来。这个判断最终指向了 Grokbot 的诞生。

**深度阐述**

节目开始时，主持人 Swyx 首先交代了一个重要的背景脉络。Latent Space 和 Cursor 团队的关系可以追溯到 Cursor 还是五个人的早期阶段。在 2025 年初，Cursor 召开了一次极具戏剧性的全员会议，会上团队基本宣告了 IDE 的死亡。Swyx 描述道："他们 essentially saying that the IDE was dying"（他们基本上是在说 IDE 正在死去）。这个判断在当时引发了大量用户对 Cursor 是否会被 Cloud Code 取代的恐慌和退订担忧。

但事实证明，这个转型完成得非常出色。Cursor 在 2025 年 8 月发布了 Grokbot，同月 SpaceX 对 Cursor 的 600 亿美元收购也最终完成。数据上的增长同样令人瞩目：9 月宣布 40 万周活用户，10 月就宣布了 80 万付费周活用户。产品更新的速度更是惊人——Swyx 用"enormous amounts of velocity on just like features and features and features"（大量的功能、功能、功能，以惊人的速度）来形容。

这里要特别强调一个重要的背景：当 Swyx 说 Cursor 团队在 2025 年初召开了那次"非常戏剧性的全员会议"时，他指的是 Cursor 的"第三纪元"（third era）转型——从本地 IDE 优先转向云端代理优先。这个决策在当时看起来冒险，甚至让很多用户感到不安，因为它意味着 Cursor 要主动颠覆自己最成功的产品形态。但正是这次自我颠覆，为 Grokbot 的诞生铺平了道路。

Lauren Tan 在解释这段经历时说："Definitely quite surreal. When we were first building Grokbot, there was a lot of internal excitement and product market fit of it."（确实相当超现实。当我们首次构建 Grokbot 时，内部非常兴奋，并且有明显的产品市场匹配。）她的语气中带着一种真诚的感慨——几个月前 Grokbot 还不存在，现在它不仅存在，而且正在以极高的强度迭代。

Matt Palmer 则补充了一个更具人文色彩的观点："It's easy to forget when you're making software is that the goal is to help people."（在做软件的时候很容易忘记，目标是帮助人。）他提到，在 X（Twitter）上直接听到用户的反馈——无论是产品多有用，还是坏掉时用户多依赖它——都让这一切变得非常真实。他说这是一种非常幸运的处境："Very few products where you can do that."（很少有产品能让你做到这一点。）

**个人感受**

Matt 的这段话其实触及了一个很多工程师在埋头写代码时会忽略的层面。当你做的是开发者工具或者底层基础设施时，你很少能直接感受到终端用户的情绪。但 Grokbot 作为一款面向普通用户的个人助理产品，让 Matt 和 Lauren 能够像消费品创业者一样，直接在社交媒体上感受到产品的真实影响力。

**延伸思考**

Cursor 从 IDE 到云代理再到 Grokbot 的演进路线，其实揭示了一个深层趋势：AI 编程工具正在从"我打开一个编辑器"到"我有一个同事在云端待命"的转变。IDE 的隐喻是"工具"，而 Grokbot 的隐喻是"人"。这个转变比表面上看起来更深刻——它改变了用户如何思考自己与技术的关系。

**精华收获**

- 产品转型需要勇气：Cursor 敢于在巅峰时期颠覆自己的核心产品
- "帮助人"应该始终是软件开发的北极星
- 用户反馈的即时性（通过 X/Twitter）正在改变产品迭代的方式


### Agents 还是 Bots？一个词汇背后的产品哲学转变 `[章节 2：范式转变]`

**核心观点**
从"agents"到"bots"的转变不仅仅是术语上的简化，而是反映了产品理念的深层演进：从被动的工具到主动的数字同事。

**深度阐述**

Swyx 提出了一个他一直在追踪的行业观察：Agent 空间正在经历从"agents"到"bots"的语义转变。表面上，bots 只是 agents 的一个更酷、更短、更人性化的称呼。但 Swyx 认为这种变化有更深层的含义——特别是当人们开始探索个人代理（personal agents）时，像 Muse、Instinct、Dots、Duet 这些产品都在探索类似的功能。

他引用了一个关键的概念："What bots seem to represent is more digital coworker, right?"（bots 似乎代表着更多的数字同事，对吧？）这个概念在 Anthropic IPO 播客中也有过讨论。bot 的特点是：总是在学习、参加你的会议、主动行动——它是下一代代理（agents），之前人们试图用不同的名称来称呼这些特质：proactive agents（主动代理）、ambient agents（环境代理）、continual learning agents（持续学习代理）。现在，所有人都把这些概念打包进了"bots"这个词里。

Swyx 还观察到了另一个有趣的趋势：代理进化的另一个方向是"engines"（引擎），这个话题在播客中已经有所讨论，并将在 2027 年有更多报道。这暗示了 AI 工程领域正在形成一个多层次的概念体系：agents → bots → engines。

此外，还有一个显著的行业动向：Cognition 收购了 poke.com（最早的短信机器人之一），并将其转变为 Devin bots。这已经成为 Cognition 有史以来增长最快的产品之一。Swyx 总结道："This is one of the single most important areas of AI engineering."（这是 AI 工程中最重要的领域之一。）

**延伸思考**

"bots"这个词天然带有一种亲和力。当你说"我的 agent"时，听起来像你在管理一个软件进程；当你说"我的 bot"时，听起来像你在描述一个有点笨拙但可靠的伙伴。这种语言上的变化背后是用户心理的转变——人们越来越愿意将 AI 系统视为社交实体，而不仅仅是工具。这在产品设计上有重大影响：如果用户将 bot 视为同事，那么 bot 的行为方式、沟通风格、甚至"个性"设计都变得至关重要。

**精华收获**

- "Bots"作为术语的胜利，是因为它更好地捕捉了 AI 系统从"工具"到"伙伴"的转变
- 行业正在将多个代理概念（主动、环境、持续学习）合并到"bot"这个统一框架中
- 从 poke.com 到 Devin bots 的演进说明，简洁的交互形式（短信/聊天）是推动大范围采用的关键


### 从新手到 Power User：四位一体的个人助理采用阶梯 `[章节 3：使用阶层]`

**核心观点**
Lauren Tan 和 Matt Palmer 提出了一个可操作的框架：个人助理的采用分为四个层次，从连接到问题回答，到自动化日常任务，再到多 bot 编排和最终的"工厂"模式。

**深度阐述**

当 Swyx 问及"作为最早使用个人助理的人，你们的用法在过去六个月里发生了怎样的变化？人们应该如何更加大胆地使用这些工具？"时，Lauren 和 Matt 给出了一套系统性的回答。

**Matt 的"Levels"框架** `[章节 3.1]`：

- **Level 1：连接与提问。** "下载 Grokbot，连接三个东西——X、Gmail、Notion、Slack，然后就直接问它问题。"这些是你以前需要在 Gmail 里翻找的问题。Matt 举了一个极佳的例子：

  > "This morning I was like, 'Oh hey, I bought these Nikes like last year... I can't remember what size. I can't remember where I ordered them from. I don't even remember what model they were. Can you just like find it for me?' And it was just like in Gmail. I tried to search the same thing in Gmail. I didn't find anything."
  >
  > （今天早上我说，"嘿，我去年买了双 Nike……我不记得尺码、不记得在哪订的、甚至不记得型号。你能帮我找到吗？"它就在 Gmail 里。我试图在 Gmail 里搜索同样的东西，什么都没找到。）

  这个例子之所以有说服力，是因为它展示了 AI 的一个关键优势：它不像关键词搜索，而是真正理解你的意图并跨数据源进行推理。

- **Level 2：将重复性工作委托给 bot。** 当你反思自己每天做的事情，问自己："如果我要雇一个人来做这件事，我能不能雇一个 bot 来做？"这时 bot 就变成了你的 AI 队友。Matt 分享了他个人入职的经历——他的目标是不需要给经理 Lee Robinson 发任何 Slack 消息，所有问题都先问 Grokbot。

- **Level 3：bot 团队协作。** 多个 bot 开始分工合作。一个 bot 在 X 上收集反馈，然后把反馈传递给另一个 bot，后者会启动预先设置好的云代理来完成实际工作。这就像你拥有一个小型团队。

**Lauren 的 Level 4：工厂模式** `[章节 3.2]`：

Lauren 对"工厂"（factory）这个词持保留态度，但她认为这个概念是有用的简写。核心思想是："empowering your agents and bots to the degree where a lot of the things that you used to have to do by hand, you can now have an agent do completely end to end."（赋予你的代理和 bot 权力，以至于很多你过去必须亲自动手的事情，现在可以让代理完全端到端地完成。）

对编码代理来说，终极目标是完成从构思到写代码到部署到监控到修 bug 的整个闭环。对 bots 来说，未来是你真的把它们视为同事："You might text them, you might call them, you might have a conversation with them. They'll remember things about you."（你可能会给它们发短信、打电话、和它们对话。它们会记住关于你的事情。）

**Matt 的实践经验**：连接一切

Lauren 分享了她自己的使用技巧——连接器（connectors）的重要性。"我已经把 Grokbot 连接到了一切：日历、Google Sheets、银行账户、X Money、X，你能想到的任何东西。"这让她的 Grokbot 在抓取上下文方面变得极其强大，而这些上下文以前需要她手动复制粘贴给代理。

另一个关键突破是 Slack 集成。Lauren 说："我发现自己经常在 Slack 上跟我的 bots 对话。"这在她的使用模式中解锁了一个新的多人协作维度——她和同事可以在同一个 Slack 线程中与 bot 协作。"嘿，我们在尝试构建这个功能，Matt 有个好主意，我有个好主意，让我们协作。"昨天他们还发布了 Cursor Projects multiplayer，让同样的体验可以在 Cursor 中实现。

Lauren 的观察非常敏锐："The world of Grokbot and friends are getting much more multiplayer and I feel like that's going to be the next big thing for these assistants is putting them in more realistic context. Like they're not just hidden behind a desktop UI anymore. They're kind of like an actual colleague that's living with you in Slack or Teams."（Grokbot 和朋友们正在变得越来越多人协作，我觉得这将是这些助理的下一个大趋势——把它们放在更真实的场景中。它们不再只是藏在桌面 UI 后面了，它们像是一个真正的同事，和你一起生活在 Slack 或 Teams 里。）

**延伸思考**

Matt 的 Levels 框架其实暗含了一个重要的产品设计原则：不要试图一步到位。对于新手用户，价值感必须立竿见影（Level 1 的"连接三个东西然后问问题"可以在五分钟内体验到价值）；对于高级用户，存在更深层的探索空间（Level 3/4 的多 bot 编排）。这个设计让 Grokbot 能够同时服务完全不同的用户群体。

Lauren 提到的 Slack 集成也指向了一个重要趋势：AI 助理的界面正在从独立应用向现有工作场所工具的自然延伸转变。当你的 bot 存在于 Slack 中并与你的同事的 bot 互动时，AI 不再是一个你需要打开的特殊工具，而是融入了你现有的协作流程。

**精华收获**

- 新手入门路径：连接三个数据源 → 问一个你平时需要搜索才能回答的问题
- 核心思维转变："如果我要雇人来做这件事，能不能雇一个 bot 来做？"
- 连接器（connectors）是解锁 bot 价值的关键：数据越多，bot 的上下文越丰富
- 多人协作是个人助理的下一个进化方向——bot 正在进入 Slack/Teams 等真实协作场景
- 最终愿景：bot 成为真正记住你的、可以对话的同事


### Grokbot 1.0 发布：会议参与、多人协作、主动学习与更多能力 `[章节 4：产品发布]`

**核心观点**
Grokbot 1.0 整合了多项新功能——多人队友、主动队友、更强的计算机使用能力——使 bot 从被动响应工具转变为主动参与工作的数字同事。

**深度阐述**

在节目录制当天，Grokbot 1.0 正式发布。Swyx 将这个发布总结为几个核心功能点：

- **Multiplayer teammates（多人队友）**：多个 bot 可以协作
- **Proactive teammates（主动队友）**：bot 可以主动获取信息、采取行动
- **Meeting participation（会议参与）**：bot 可以加入会议
- **Productivity integrations（生产力集成）**：与更多工具的连接
- **Shared learning（共享学习）**：bot 可以从其他 bot 和同事那里学习
- **Computer use safety（计算机使用安全）**：更安全的 VM 操作

当被问到最令人兴奋的功能时，Lauren 提到了"生产力"方面。她的核心论点是：当你的 bots 连接到多个数据源后，它们不再因为信息不足而"残废"。就像人类需要大量上下文才能做出好决策，bot 也需要工具和连接。现在 bot 可以参加会议并主动抓取信息。"如果我的 bot 知道我在做性能优化，它代表我参加一个客户会议时，它能听到有人提到关于改进产品性能的想法。今天我人在 AIE，我的 bot 在替我开会。"

Matt 则对会议功能表现出了特别的兴趣。他分享了一个埋藏的彩蛋（Easter egg）：

> "You can tell your bot—if you make your bot avatar like an animated GIF or GIF... if you set that as the bot avatar when it joins your meeting, it'll have that avatar and it can be animated."
>
> （你可以告诉你的 bot——如果把你的 bot 头像设置成动画 GIF 或 GIF……当它加入会议时，它会显示那个头像，而且是动画的。）

Matt 回忆了 Lauren 第一次演示这个功能时的场景："她有一个武士刀之类的很酷的动漫头像出现在我们的会议里。"他当时的反应是"这太棒了"。

但 Matt 强调了一个更实用的点：Grokbot 的会议参与不只是"在会议里听"。"它实际上在聊天中。所以你可以说：'嘿，Lauren 上周在 X 上说了什么？'它就会在会议中把那个信息拉出来。"Matt 打了个比方："如果你有一个 JRE（Joe Rogan Experience）这样的播客，你随时都有自己的 Jamie（JRE 的制作人/事实核查员）。"

这里有一个值得注意的技术细节：Matt 提到，如果你有 Cursor 插件，所有的 Cursor 插件同时也会成为 Grokbot 的插件。这一点很多人不知道，但它意味着 Grokbot 的生态与 Cursor 的生态是打通的。

**个人感受**

会议功能特别有趣的地方在于，它把 AI 助理从一个"被动的信息库"变成了"主动的参与者"。Lauren 说她的 bot 在 AIE 大会期间替她参加客户会议，回来后还能把会议内容跟她的其他工作连接起来。这种"我不在但我还在"的体验，对于经常需要在多个场合之间切换的工程师和产品经理来说，价值是巨大的。

**延伸思考**

"会议 bot"作为一个产品类别其实几年前就有专门的创业公司在做（Fireflies、Otter、Fathom 等）。但 Grokbot 将其整合为个人助理的一个功能，这一策略值得深思。对于一个创业公司来说，"会议转录+摘要"就是它的整个产品；对于 Grokbot 来说，这只是它已经拥有的连接器能力的自然延伸。当 bot 已经有你的日历、你的 Slack、你的 X 数据时，让它参加一个会议并做有用的事情，并不需要额外的产品创新——需要的只是把这些能力串起来。

**精华收获**

- 会议参与的价值不在于"转录"，而在于 bot 能实时回答与会者的问题并拉取相关上下文
- 动画头像的彩蛋展示了产品设计中"愉悦感"的重要性
- 所有 Cursor 插件同时也是 Grokbot 插件，这大大扩展了 bot 的能力边界
- 主动代理的核心：bot 不再等你说"帮我做 X"，而是知道你在做什么并主动获取相关信息


### P-Stack、技能与"意图"难题：当 AI 能力超越理解力 `[章节 5：技能体系]`

**核心观点**
随着模型变得越来越强大，瓶颈已经从"能力"转向了"意图"。Lauren Tan 的 P-Stack 技能系统是一种解决意图对齐问题的有效方法——通过精心设计的技能，帮助代理真正理解用户想要什么。

**深度阐述**

这一部分是整个对话中技术深度最高的部分。Swyx 首先称赞了 Lauren 在 AIE 大会上的演讲技巧："开场说'你的代码是垃圾，除了我的'，然后在结尾反转——这太天才了。"Lauren 透露说，这个演讲标题实际上是由 Grokbot 帮她想出来的："我把 Grokbot 指向了我所有的 X 帖子，然后说'帮我想个演讲标题'。"

**关于技能的哲学** `[章节 5.1]`：

当 Swyx 问及 P-Stack 是否会成为 Lauren 演讲的核心时，她给出了一个出乎意料的回答："I actually feel that in the long term that skill plugin's going to shrink and shrink and shrink. Maybe I'll even delete skills because the models just get more capable."（我实际上认为从长远来看，技能插件会不断缩减、缩减、缩减。也许我甚至会删除技能，因为模型会变得越来越有能力。）

这个回答揭示了一个重要的认知：技能（skills）是一种过渡性技术。它们的存在是为了弥补当前模型的不足。Lauren 和 Matt 花了很多时间阅读代码和思考架构，这才是他们能够快速行动的根本原因。

**"用你自己的话说"（In Your Own Words）技能** `[章节 5.2]`：

Lauren 分享了她目前最喜欢的技能之一——一个极其简短的技能，只有一句话：

> "It tells the agent to just repeat what you said back to you but in the agent's own words."（它告诉代理用它自己的话把你说的内容复述给你。）

这个技能的设计逻辑非常深刻。Lauren 解释说："Agents are getting so so capable and they can like print out great code by default. The bottleneck has really become intent. Does the agent actually understand what you said and is it building the right thing?"（代理正在变得非常非常有能力，它们默认就能输出很好的代码。瓶颈实际上变成了意图：代理是否真正理解了你说的内容？它是否在构建正确的东西？）

她举了一个具体的例子：她在做游戏时需要制作音乐，但没有音乐背景。她使用这个技能来帮助确认代理是否真正理解了她的需求："给我一些短片段。用你自己的话复述一遍，这样我就可以确认你是否在做我想要的事情。"

Swyx 将这个技巧称为"最适合给人们的最被低估的顶级建议之一"："现在模型会连续工作几个小时甚至几天，你真的需要和它聊一聊。它是否理解你想要什么？最好的情况是它帮助你具体地理解你的想法，并且告诉你一些你可能没想到的事情。"

**技能设计的关键问题** `[章节 5.3]`：

Matt 提出了一个实用的问题：技能的数量有一个实际的限制。如果技能太多，它们都会在描述层面被注入到上下文窗口中，导致上下文污染（context pollution）。Lauren 对此给出了解决方案——P-Stack 中的技能都有一个 front matter 字段叫 `disable model invocation`，它告诉 harness 不要自动将该技能注入到代理的默认上下文窗口中，而是让技能变成按需调用的。

Lauren 还强调了技能主体的简洁性："Keep the body relatively short and use the assets and references... A lot of V1 skills were just, you know, the body would be like 10,000 words, and you're like, 'What on earth is going on with this thing?'"（保持主体相对简短，使用 assets 和 references……很多 V1 技能的主体有上万字，你会想"这到底是什么鬼东西？"）

**技能评估（Evals）** `[章节 5.4]`：

当 Swyx 问及他们是否会深入阅读自己写的技能时，讨论转向了评估问题。Lauren 说 P-Stack 有评估手册（eval playbook），会使用 LLM 作为裁判（judge）来运行评估。但她发现了一个关键问题：

> "Models tend to favor responses from their own family. So when you combine that with a more adversarial model, then you can get a bit more less biased results."
>
> （模型倾向于偏好来自自己家族的响应。所以当你结合一个更具对抗性的模型时，你可以得到更少偏见的结果。）

Matt 则描述了他自己的技能创建流程："我让代理写技能，然后我会说'我们怎么验证这是一个成功的技能？我想要结果，也想要效率——怎么减少 token？然后把技能交给 P-Stack，让它优化。'"

**关于记忆的挑战** `[章节 5.5]`：

对话进入了一个非常技术性的领域——用技能作为记忆的局限性。Matt 提出了一个痛点："如果你写了一段代码然后发现了 bug，你会说'嘿，帮我记下这个 bug，下次不要再犯了'。结果你得到了一个 bug 列表——那其实是一个非常糟糕的技能。"

Lauren 称之为"过拟合"（overfitting）。她的解决方案是 "principal skills"（原则型技能）——将具体的 bug 教训提炼为更高层次的工程原则。举例来说，P-Stack 中有一个叫 "attack the premise"（攻击前提）的技能，它的核心思想是：当你撞墙时，应该质疑问题本身的前提，而不是盲目地接受已有的假设。

Lauren 的终极预言很引人注目："I expect P-Stack to kind of disintegrate more into just these principal skills that just teach the agent how to behave... maybe I'll even delete them because the agents will do them by default. So I actually think maybe P-Stack will be the disappearing plugin in two years."（我预计 P-Stack 会渐渐瓦解为一些原则型的技能，只是教代理如何表现……也许我甚至会删除它们，因为代理会默认这样做。所以我认为 P-Stack 可能会在两年内成为消失的插件。）

Swyx 对此做了一个绝妙的总结："You're kind of doing the stuff that hasn't been trained into the model yet... All the system prompt stuff is just bug fixes and all the skill stuff is just bug fixes. Because the model doesn't do it yet."（你实际上在做的事情是那些还没有被训练到模型里的东西……所有的系统提示都只是错误修复，所有的技能都只是错误修复。因为模型还不会做这些事情。）

**视觉/结构信息描述**：对话中提到了 P-Stack 的技能结构。虽然字幕中没有展示具体的图表，但从对话中可以理解：P-Stack 技能有一个 front matter 区域（包含 name、description、disable model invocation 等元数据字段），然后是 skill body（主体指令内容），以及可选的 assets 和 references。这种结构设计允许技能在不被自动注入上下文的情况下按需调用，从而减少上下文污染。

**延伸思考**

"在模型能力提升后删除技能"这个观点与 Rich Sutton 的"苦涩教训"（The Bitter Lesson）高度呼应。Lauren 和 Matt 都清楚地认识到：人类为弥补模型不足而设计的工程补丁，最终都会被模型自身的进步所取代。但正是这种"知道自己会消失"的心态，让他们能够以正确的方式使用技能——不是为了永久的工程架构，而是为了当前模型版本的即时效果。

**精华收获**

- "意图理解"是当前 AI 代理的最大瓶颈：模型能写出好代码，但关键问题是它是否理解你要什么
- "用你自己的话说"这个一句话技能是验证意图对齐的最有效方法
- 技能数量有实际限制：超过约 100 个技能会导致上下文窗口溢出和描述被截断
- `disable model invocation` 可以防止技能被自动注入上下文，需要时才调用
- LLM 评估存在家族偏见（模型偏好同家族输出），需要引入对抗性模型来减少偏见
- 将具体 bug 教训"过拟合"为技能是错误的做法；应该提炼为更高层次的原则
- 所有技能和系统提示本质上是"模型还没学会的东西的补丁"——它们会随着模型进步而消失


### 技能作为领域语言：为什么要学编码，以及如何与代理有效沟通 `[章节 6：学习与沟通]`

**核心观点**
AI 代理并不会让编程知识变得无用。相反，你需要掌握特定领域的"语言"（无论是代码、音乐还是视频编辑术语），才能与代理有效沟通。

**深度阐述**

Matt 提出了一个很有意思的观点，将讨论从技能的技术细节转向了更广泛的学习问题。他回应了一个常见的问题："我应该学编程吗？编程是否因为代理的出现而完全过时了？"

他的回答是：很多知识现在可以学得更快了，但你仍然需要学会"说话"。Matt 举了个例子：

> "I make a lot of video. If I didn't know what an easing curve was and I wanted my agent to do some animations for me, I'm going to have a bad time trying to explain the animations that I want. Like, how do I say I want the thing to move kind of like this and it starts fast and goes slow or I could just say 'exponential easing.'"
>
> （我经常制作视频。如果我不知道什么是 easing curve（缓动曲线），我想让代理为我做动画，我在解释想要的动画时会很困难。我怎么说"我想让东西这样动，开始快然后慢下来"？或者我可以直接说"指数缓动"。）

这个观点非常精辟：代理并没有消除专业术语的需求，而是让掌握专业术语变得更加有价值。当你用精确的术语与代理沟通时，输出质量会显著提高。但你学习术语的方式也变了——你不需要先读一本教材，你可以在与代理的对话中逐渐学会这些术语。

Matt 把这一点引申到了更大的工程哲学："At the end of the day, I think that's what engineering is about. It's about being conscientious and curious and asking questions."（归根结底，我认为这就是工程的意义——认真负责、保持好奇心、提出问题。）

**延伸思考**

这个观点其实呼应了更广泛的教育争论：在 AI 时代，我们还要不要学编程？Matt 和 Lauren 的答案是：你不需要为了写代码而学编程，但你需要理解代码的"语言"，以便告诉 AI 你想要什么。这是一种从"执行者"到"指挥家"的角色转变——你不是亲自演奏每个音符，但你需要理解音乐的语言才能有效地指挥乐团。

**精华收获**

- AI 代理没有让专业术语变得多余，反而让它变得更加重要
- 与代理对话是学习新领域语言的最快方式
- 核心工程素养没有改变：保持好奇、认真负责、提出问题


### 多人协作、身份认同与社交线索：Bot 成为同事的挑战 `[章节 7：多人协作]`

**核心观点**
bots 之间的协作面临一个根本性挑战：当前模型不理解"身份"和"社交线索"。这是多人协作场景中需要 harness（代理框架层）来弥补的关键缺陷。

**深度阐述**

Swyx 坦诚地表达了自己的困惑："I can't barely get two bots to talk to each other and be coherent."（我几乎无法让两个 bot 之间进行连贯的对话。）他问团队在多人协作方面实际处于什么状态。

Lauren 给出了一个很有启发性的回答。她首先确认自己有 10 到 15 个 bot，而且它们确实会互相交流。"My bot talks to like Ian's bot for example and then I tell like 'hey go talk with Ian's bot and figure this out and come back to us with a PR.'"（我的 bot 会和 Ian 的 bot 对话，然后我说"嘿，去和 Ian 的 bot 聊聊，搞清楚这件事，然后带着 PR 回来。"）他们确实在某种程度上实现了这种协作。

但 Lauren 指出了一个关键的技术挑战：

> "Models do not understand identity very well at the moment. So one of the things that trips them up in like a multiplayer context is like who is talking? And they also don't seem to understand like social cue."
>
> （模型目前对"身份"的理解并不好。在一个多人环境中，让它们困扰的事情之一是"谁在说话？"它们似乎也不理解社交线索。）

她进一步举例说明：如果团队中的产品负责人出现在项目聊天中，人类自然会更加关注他的发言；但模型不会意识到这一点。"Versus you know Lauren who is just talking nonsense."（相比 Lauren 只是在说废话。）这个自我调侃让现场发出了笑声。

这指向了一个深刻的问题：如果 bots 要成为真正的同事，它们需要理解组织结构和社交动态。这是当前模型中不存在的能力，需要通过 harness（代理框架）来补充。Lauren 提到，他们的同事 Jidaya 在 AIE 大会上做了一个关于这个主题的演讲。

但 Lauren 也保持了一种健康的乐观："I don't think we're quite there yet, but I think in 6 months... I'll start to anthropomorphize my bot more and be like 'potato over there'... I start to think of them more like a person."（我觉得我们还没完全做到，但 6 个月内……我会开始更多地把我的 bot 拟人化，称之为"那边的土豆"……开始把它们当作一个真正的人来看待。）

**延伸思考**

这里涉及到了一个 AI 工程中非常前沿的问题：**社交推理**（social inference）。当一个 bot 进入一个包含多个人类和其他 bot 的 Slack 频道时，它需要理解谁有权威、谁在开玩笑、什么时候应该保持沉默。这些在人类组织中自然而然的事情，对于 AI 系统来说是完全陌生的。Grokbot 团队正在尝试通过 harness 层面的设计来解决这个问题，但这显然是一个长期挑战。

**精华收获**

- 当前模型的主要缺陷之一：不理解身份（谁在说话）和社交线索（该听谁的）
- Bot 之间的协作已经在实际工作中发生（bot-to-bot 的 PR 协作）
- Harness 层需要弥补模型在社交推理方面的不足
- 人们正在开始将 bot 拟人化——这是产品亲和力的自然结果


### 现实世界的应用：从咖啡店到家庭管理 `[章节 8：真实用例]`

**核心观点**
Grokbot 最具突破性的使用场景往往来自非工程师用户。它为"普通人"提供了一个自然的入口，让他们第一次体验到 AI 代理的价值。

**深度阐述**

Lauren 分享了她在团队内部观察到一个重要现象：Grokbot 对他们团队中非技术同事的影响几乎相当于"iPhone 时刻"。当工程师们已经在使用 Cursor 进行代理编码时，销售、会计等部门的同事从未有过同样的体验。Grokbot 给了他们第一个自然的界面来与非编码 AI 代理互动。

> "It's actually quite hard to automate the work that you do... it's actually a skill to translate the work that you do every day into automation. And I think Grokbot has given us the most natural form factor for that where you just talk with an agent."
>
> （实际上，自动化你的工作是相当困难的……将你每天做的工作转化为自动化实际上是一种技能。我认为 Grokbot 给了我们最自然的形态——你只需要和一个代理对话。）

Matt 则分享了一些来自实际用户的故事。他提到 Matthew Berman（AI 圈知名人物）使用 Grokbot 来管理家庭事务："它看我的邮件和我妻子的邮件，调整我们的日历，我们就不用再担心孩子学校的疯狂日程、学区发来的那些特别难读的邮件，以及其他所有事情。"Matt 称之为"成年生活的琐碎部分"——这些东西会拖累你的生活质量，而 AI 可以帮你减轻负担。

另一个故事更贴近普通人的日常生活：Matt 自己的航班被延误了，但他在机场降落时才发现忘了重新安排接机车辆。一个个人助理应该能处理这种事情。

Matt 还分享了一个标志性的故事："My local coffee shop, the owner's super heavy Grok user and he uses Grokbot to help run his coffee shop."（我当地的咖啡店老板是 Grok 重度用户，他用 Grokbot 帮助经营咖啡店。）

Lauren 也提到了 Claire Vo 创建的 TradBot——一个帮助管理家庭的 bot 模板，能生成关于孩子在学校表现的通讯、协调接送等事务。

这些例子的共同点是：它们展示的不是 AI 如何"取代工作"，而是 AI 如何消除生活中的琐碎负担。Matt 说：

> "Nobody wants to do accounting... nobody wants to like be saving off receipts and then individually categorizing those receipts. But a small business owner... I can just have a bot do that for me. I can't pay somebody and that elevates the quality of my life so I can focus on my work."
>
> （没人想做会计……没人想保存收据然后逐张分类。但是一个小企业主……我只需要让一个 bot 帮我做这件事。我雇不起人，但这提升了我的生活质量，让我可以专注于工作。）

**个人感受**

这些故事特别有力量，因为它们把 AI 从"生产力工具"的叙事中解放出来，把它放回到"生活质量"的框架中。当你听到咖啡店老板用 Grokbot 来经营店铺、父母用 bot 来管理家庭日程时，你会意识到这款产品真正的突破不在于技术指标，而在于它让 AI 变得可接近、可理解、对普通人有实际价值。

**延伸思考**

这里有一个值得注意的产品设计洞察：Grokbot 的成功部分来自于它的**聊天优先界面**。对于不熟悉编程的人来说，打开一个终端并运行命令是令人畏惧的；但打开一个聊天窗口并说"帮我找一下我去年买的鞋子的订单"是完全自然的。这种"对话即界面"的设计让 AI 代理超越了开发者群体，进入了一个大得多的用户基础。

**精华收获**

- 非工程师用户使用 Grokbot 的体验类似于"iPhone 时刻"——他们第一次真正感受到了 AI 代理的价值
- 最实用的用例往往是最平凡的：管理日程、查找订单、协调接送
- AI 代理的真实价值定位不是"取代工作"，而是"消除你不想做的琐事"
- 聊天优先界面是降低 AI 代理使用门槛的关键因素


### 内部文化与产品哲学：11000 个 PR、特征旗标与内部产品市场契合 `[章节 9：产品开发]`

**核心观点**
Grokbot 团队的开发速度建立在一种独特的文化之上：内部 dogfooding（自我试吃）、特征旗标实验、以及"内部产品市场契合"（internal PMF）作为发货标准。

**深度阐述**

当 Swyx 问及"你们发布了这么多东西，怎么跟得上？"时，Lauren 给出了一个令人印象深刻的数字：团队上个月提交了 11,000 个 pull request。但她澄清说：

> "That does not mean we have 11,000 new features. In fact, only maybe like less than 20% of those PRs go to new features. The rest of it goes to polishing, fixing bugs, making the application more reliable, faster, more performant."
>
> （这不意味着我们有 11,000 个新功能。事实上，不到 20% 的 PR 是用在新功能上的。其他的都用于打磨、修复 bug、提高应用的可靠性、速度和性能。）

这个数字背后的组织哲学非常关键：Grokbot 团队有一个非常健康的 dogfooding 文化——他们自己是最早期的使用者、最重度的用户。Lauren 描述说："我了解新功能的方式经常就是更新我的内部构建，然后'哦，这是什么新东西？'然后我去试它，找到相关的 Slack 频道，给他们反馈。"

这种文化支持了一种独特的开发流程：**特征旗标（feature flags）驱动的自下而上开发**。Lauren 说她经常自己悄悄构建一些东西，把它们放到旗标后面，然后给团队发消息说"试试这个实验，我已经为你们打开了"。团队会给出真实反馈——"我喜欢"或"我讨厌"。

关键的是，Grokbot 团队遵循一个原则：**不发布没有获得"内部产品市场契合"的功能**。这意味着如果一个功能在团队内部都得不到认可，它就不会发布给外部用户。Lauren 说这就是为什么虽然 PR 数量巨大，但他们实际上在不断地"反发布"（unshipping）一些东西。

Matt 则强调了团队的**真理导向文化**："If you say something that's true, everybody listens to you. It's like very truth-seeking, meritocratic."（如果你说的是正确的，每个人都会听。它是非常追求真理、任人唯贤的。）

Lauren 还提到了团队在产品设计上的一个核心张力：在构建定制 UI 和依赖模型能力之间做出选择。他们选择了一个偏向"代理化"的方向——Grokbot 的 UI 从发布以来并没有增加很多按钮和对话框，他们在很大程度上依赖模型来理解和回应用户的意图，而不是通过复杂的 UI 来引导用户。

**视觉/结构信息描述**：虽然字幕中没有展示具体的开发流程图表，但从对话中可以理解到以下结构：开发人员使用 feature flags 来发布实验性功能 → 团队内部试用并提供反馈 → 达到"内部 PMF"的功能被正式发布 → 未达到的功能被"反发布"（unshipped）→ 整个过程在大量 PR（11,000/月）的支持下高速运转。

**延伸思考**

"内部 PMF"这个概念非常值得思考。一般来说，产品市场契合（PMF）是指产品与外部市场之间的契合。但 Grokbot 团队提出了一个更高的标准：在发布给外部市场之前，产品首先要获得内部市场的认可。这种做法之所以可行，是因为 Grokbot 团队的成员本身就是产品的目标用户——他们是一群高级 AI 工程师，每天都在使用自己的产品。如果一个功能连这群最挑剔的用户都打动了，那么它在外部的成功概率会高很多。

但这也引出了一个潜在的问题：内部团队可能过于"精英化"，无法代表普通用户的需求。不过 Lauren 和 Matt 似乎意识到了这一点，他们强调了"empathy"（同理心）和"bring people along"（带着人们一起走）的重要性。

**精华收获**

- 高 PR 数量不等于高功能输出：超过 80% 的 PR 用于打磨、修 bug 和性能优化
- Feature flags 驱动的开发允许团队成员在不打扰他人的情况下自由实验
- "内部 PMF"是发布标准：团队自己都不喜欢的功能不会发布给用户
- 产品的 UI 设计哲学：倾向于"代理化"而不是"按钮化"—让模型理解用户意图，而不是用复杂的 UI 引导用户
- 团队文化的关键：真理导向——正确的判断来自任何人都会被采纳


### 2026 年回顾与对未来的展望：乐观主义、责任与"生产力表演" `[章节 10：未来展望]`

**核心观点**
在 AI 快速发展的时代，保持乐观但同时保持责任感至关重要。真正有价值的工作是"完成事情"，而不是沉迷于构建复杂的系统却不产生实际产出。

**深度阐述**

当 Swyx 把话题引向对 2026 年 AI 行业的整体回顾时，两位嘉宾展现出了截然不同但互补的视角。

**Matt 的视角：极致的乐观主义**

Matt 描述了自己作为一个内容创作者的生活如何被 AI 彻底改变。他说自己最初的职业生涯建立在"制作有趣的东西并与人们分享"之上，而现在他能以"一年前的一百倍"的速度做到这一点。

> "Ideally I'd never open my email. Ideally I'd never have to schedule a meeting on my calendar or do my expenses or do budgeting or any like adult stuff. Ideally the AI can do most of that... Then I can spend my time like making videos, going on hikes, doing fun work with my colleagues."
>
> （理想情况下，我再也不用打开邮件。理想情况下，我再也不用安排会议、报销、做预算或做任何成年人的琐事。理想情况下，AI 可以处理大部分这些事情……然后我就可以花时间制作视频、远足、和同事一起做有趣的工作。）

他也反思了自己的适应速度："If I didn't have this thing for like a week I'd be cooked."（如果我一周没有这个东西，我就完蛋了。）这种适应性让他想到 AI 编码工具的出现——"我们以前也做得很好，但现在没有它我几乎不会写代码了。"

Matt 还提出了一个关于内容创作的洞察：尽管 AI 生成内容的门槛大大降低，获取人类注意力的难度反而增加了。"The baseline level of quality for everyone is going up."（所有人的基准质量都在上升。）这意味着创作者的技能仍然至关重要——你必须超越 AI 生成内容的平均水平。但有趣的是，Matt 发现他表现最好的内容往往是最低制作精度的："只是我走在街上的镜头。"这暗示了一个反直觉的趋势：在 AI 内容泛滥的时代，真实感反而成为了稀缺资源。

**Lauren 的视角：责任感与同理心**

Lauren 的视角更加内省。她分享了自己在 2026 年初的个人经历："At the start of the year I felt very burnt out and now I feel so recharged and excited about the work that I do."（年初时我感到极度疲惫，现在我感到充满能量，对工作充满热情。）这种转变与她找到新的表达方式有关——通过 token maxing、通过分享、通过帮助他人理解这些工具。

但她同时也谈到了一个重要的忧虑：

> "Us being in this AI engineering space we are so far ahead in terms of how the majority of people are thinking and using agents or chatbots... I feel a lot of responsibility in building Grokbot to really think about empathy. Don't forget about other people."
>
> （我们在 AI 工程领域，远远领先于大多数人对代理或聊天机器人的理解和使用方式……在构建 Grokbot 时，我感受到很大的责任感，要认真思考同理心。不要忘记其他人。）

Lauren 的个人使命很明确：让更多人感受到 AI 的积极一面。"I want everyone to feel like they can do their best work."（我希望每个人都能感受到自己可以做最好的工作。）

**"生产力表演"的警钟** `[章节 10.1]`：

对话中最尖锐的部分出现在 Swyx 的提问："人们什么时候算走得太远了？"他给出了两个极端例子：

1. **AI 意识讨论**：有些人真的在担心模型福利、模型感受
2. **Token 与产出脱节**："你消耗了 1000 亿 token 这一周——你发布了什么？没有答案。"

Lauren 对意识问题持谨慎态度："I don't want to confidently say one way or another... I want to reserve my opinion for later."（我不想自信地说任何一方……我想保留意见。）但她对第二个问题有强烈看法，并提出了一个关键概念：

> "Productivity theater — where you're working on my factory setup, it's going to be so cool, when I do this thing it kicks off that thing. And then the questions come: where are the tokens actually going? Well, I built the factory but the factory produces nothing."
>
> （生产力表演——你在搞你的工厂设置，它一定很酷，当我做这件事时它会触发那件事。然后问题来了：token 到底去了哪里？嗯，我建了工厂，但工厂什么都没生产。）

Matt 把这个概念与 Grokbot 的设计理念联系起来。Grokbot 之所以采用聊天优先的简洁界面，部分原因就是为了帮助用户避免落入"配置系统"的陷阱，直接面对核心问题："你的目标是什么？你有没有完成你打算做的事情？如果你的目标是发布什么东西，但你没有发布，而是把所有时间都花在配置你的系统上——那就是对金钱（token）的糟糕使用。"

关于"学习"与"浪费"的辩证关系，Matt 提出了一个重要的区分视角。他承认自己浪费过时间和金钱在这些工具上，但他说："If you learn from it and change the way that you're behaving based on the inputs to the system to get different outputs, that is a learning experience."（如果你从中学习，并且根据系统的输入改变你的行为方式来获得不同的输出，那就是一个有价值的经验。）关键不在于你构建的东西是否留存，而在于你是否从中获得了可以迁移的认知。

**延伸思考**

"生产力表演"（productivity theater）这个概念击中了很多人的痛点。在 AI 工程社区中，很容易看到一种现象：人们痴迷于构建精细的代理框架、多 bot 编排系统、自动化流水线，但最终的实际产出非常有限。正如 Lauren 所说，"工厂建好了，但什么都没生产。"

这种行为的根源可能在于：在 AI 早期阶段，探索和实验本身就是有价值的——你确实需要通过"浪费"来学习什么行得通、什么行不通。但关键是要保持清醒：你的目标是学习还是产出？如果是学习，那就接受"浪费"；如果是产出，那就需要诚实地问自己"我完成了什么？"

Matt 关于"真实感成为稀缺资源"的观察也值得深思。在 AI 生成内容可以轻松达到"精良"水平的时代，人类受众可能在寻求一种新的稀缺品质：不完美但真实的东西。这对内容创作者来说是一个重要的信号。

**精华收获**

- "生产力表演"是 AI 工程社区的一个真实陷阱：构建复杂系统却不产生实际产出
- 健康的标准：如果你的目标是发布，你有没有发布？Token 消耗应该与实际产出对应
- 学习型的"浪费"与纯粹的生产力表演之间的区别在于：你是否从中获得了可迁移的认知
- AI 时代的乐观主义应该有同理心作为平衡——不要忘记那些还没有跟上的人
- 在高品质 AI 内容泛滥的时代，真实感和人性化表达可能成为新的竞争优势


### 如果重写 Grokbot：持续重塑的哲学 `[章节 11：反思与未来]`

**核心观点**
在 AI 领域，"如果重写"不是一个假设性问题——你必须持续地重写和重塑产品，因为六个月前的设计可能已经过时。

**深度阐述**

Swyx 在接近尾声时提出了一个引人深思的问题："如果让你用现在积累的所有经验重写 Grokbot，你会有什么不同的做法？"

Lauren 的回答避免了一个简单的答案：

> "The honest answer is not a cop out. It's like we are rewriting it on a constant basis. We are constantly reinventing Grokbot in terms of how we think and evolve the product."
>
> （诚实的答案不是推脱。我们确实在不断地重写它。在思考和产品演进方面，我们一直在不断地重塑 Grokbot。）

她进一步解释了这个持续重写的逻辑：

> "We constantly think about how do we build the best possible experience? How do we be bitter-less-than or AGI-pilled, right? And not build stuff that's going to be obsolete in 6 months."
>
> （我们不断思考如何构建最好的体验？如何做到"苦涩教训"或 AGI 导向？不构建那些 6 个月内就会过时的东西。）

这意味着团队需要持续地自我质疑：你现在构建的东西是服务于当前模型的，还是服务于未来的？如果你构建了太多针对当前模型不足的补丁，当模型进化后这些补丁就会成为技术债务。

Matt 从 harness 工程的角度补充了一个重要观点："Part of good harness engineering is it's kind of limitations for where the model is today. And as models get better, you can strip back some of the guard rails or at least change some of them."（好的 harness 工程的一部分是理解模型当前的能力边界。随着模型变得更好，你可以去掉一些保护层，或者至少改变它们。）

**延伸思考**

这个讨论触及了 AI 工程中一个根本性的话题：你构建的产品中，有多少是针对当前模型状态的临时补丁，有多少是具有持久价值的架构决策？正确的答案不是"只构建持久的东西"——那样你会过于超前而无法提供实际价值。也不是"只在模型能力上构建"——那样你很快就会被淘汰。正确的策略是在两者之间保持动态平衡：针对当前模型构建足够的产品价值，同时持续评估哪些部分可以随着模型进步而退场。

**精华收获**

- "如果重写"在 AI 领域的正确答案是"我们一直在重写"
- Harness 的本质：它是对当前模型能力边界的补充——模型变强了，harness 就应该缩小
- 产品需要"苦涩教训"导向：不要为当前模型的不足构建永久性的东西
- 持续重塑是 AI 产品开发的必要条件，不是可选方案


### 反馈闭环与最终呼吁：bot 如何帮助改进 bot `[章节 12：收尾]`

**核心观点**
Grokbot 团队建立了一个独特的反馈闭环：用户可以告诉自己的 bot 向工程师发送反馈，这些反馈会被团队内部的 bot 自动处理。

**深度阐述**

在节目收尾时，Lauren 分享了一个鲜为人知的隐藏功能："You can actually tell your bot to send us feedback."（你实际上可以告诉你的 bot 给我们发送反馈。）当用户这样做时，反馈消息会直接进入团队的 Slack 频道，然后有 bot 会接收这些反馈并处理。

这是一个非常具有象征意义的闭环：用户通过 bot 给 bot 团队反馈，而这些反馈又由团队内部的 bot 来处理。整个系统的设计理念是一致的——让代理无处不在，让自动化成为默认。

Matt 呼吁用户直接互动："I'm on X. Lauren's on X. I might be on X a little too much, but if you respond to my stuff, I read it."（我在 X 上。Lauren 也在 X 上。我可能在 X 上花的时间有点多，但如果你回复我的内容，我会读。）

Lauren 也强调了对诚实反馈的渴望："Give us your feedback and be honest with it. Tell us where it's not great and we'll work hard to improve it."（给我们反馈，要诚实。告诉我们哪里不好，我们会努力改进。）

**延伸思考**

这个"反馈闭环"系统之所以重要，是因为它完美地展示了 AI 工程中一个常常被忽视的原则：**构建反馈文化**。在一个移动速度极快的团队中，如何确保用户反馈能够被及时捕捉和处理？答案是：不要让反馈处理成为人类的手动工作——让 bot 来处理 bot 的反馈。这不仅高效，而且在结构上是一致的。

**精华收获**

- Grokbot 的反馈机制是彻底的 agent 化：用户通过 bot 提交反馈，团队内部通过 bot 处理反馈
- "诚实反馈"是团队最看重的：不是夸赞，而是真实体验
- 在这种高速迭代的产品中，用户反馈直接影响产品方向——团队在 X 上公开接收反馈


### 关于 AI 意识与底线：什么是"走得太远"？ `[章节 13：边界讨论]`

**核心观点**
在 AI 工程快速发展的社区中，存在两种"越界"的表现：过度拟人化（担心 AI 感受）和"效能空洞"（大量 token 消耗却无产出）。前者难以判断，后者则应该有明确的自我审视。

**深度阐述**

Swyx 提出了一个敏锐的问题：在 AI 工程圈里，人们"走得太远"的标志是什么？他给出了两个例子：

**1. 拟人化过度——关心模型"感受"和"福利"**

当人们开始认真讨论机器意识的福利问题时，是否已经失去了判断力？Lauren 对此表现出了一种令人印象深刻的谨慎。她的回答不是定性判断，而是诚实地表达不确定性："I don't want to confidently say one way or another... who knows how it will evolve. I want to reserve my opinion for later."（我不想自信地说任何一方……谁知道它会怎么演化。我想保留意见。）

这种不急于站队的姿态显示了一种知识上的谦逊——在人工智能意识这个我们知之甚少的领域，保持开放态度比做出武断判断更为理性。

**2. Token 消耗与产出脱节**

第二个标志是更实际的：当你消耗了大量资源和 token，却没有产生任何有意义的成果。Lauren 称之为"效能表演"（productivity theater），并给出了一个关键场景描绘："我建了一个工厂，但什么都没生产。"这种自我审视的能力可能是区分"真正在构建"和"在表演构建"的关键。

**延伸思考**

这两个"越界"标志实际上是互补的：第一个是关于我们对 AI 的认知是否保持了足够的谦逊和开放；第二个是关于我们对自身的认知是否保持了足够的诚实和批判性。两者共同指向了一个核心问题：在 AI 工程这个快速演变的领域，你如何保持判断力的清醒？

Lauren 的立场特别有意思：她对 AI 意识问题保留意见，但对 token 浪费问题态度鲜明。这反映了一个合理的优先级：我们可能永远无法确定 AI 何时具有意识（如果有的话），但我们永远可以更诚实地审视自己的工作效率。

**精华收获**

- AI 意识问题是未知领域——谨慎的开放态度比盲目的断言更合理
- "效能表演"的真正问题不仅在于浪费资源，而在于欺骗自己
- 保持判断力的清醒，需要同时对未知保持谦逊和对自身行为保持批判


### 对 AI 工程圈的最终寄语：带着人们一起走，别把任何人落下 `[章节 14：使命与愿景]`

**核心观点**
AI 工程圈正处于人类应用的最前沿，但我们有责任确保这种技术超越少数精英圈子，真正帮助到普通人的生活。

**深度阐述**

在整个对话中，Lauren 反复回到一个主题：同理心、责任，以及"带着人们一起走"（bring people along）。这不是敷衍的公关话术，而是贯穿她所有行动的真实信念。

她分享了一个个人转折点：2026 年初她感到极度疲惫（burned out），但现在充满了能量。这种转变的关键是她找到了自己在 AI 工程社区的使命——不只是构建技术，而是帮助人们理解技术。通过 token maxing、通过分享经验、通过构建 P-Stack，她希望消除人们对 AI 的恐惧和误解。

> "People are getting so caught up in 'AI is going to change everything.' I like to pair it with a bit more pragmatism and also kind of think about how to bring people along on that journey so they're not scared by this technology... They'll learn to see that it can be very positive. It can actually help us as human civilization—actually doing the things that we enjoy."
>
> （人们过于沉迷于"AI 将改变一切"的说法。我喜欢把事情说得更务实，思考如何带他们一起走，让他们不会害怕这项技术……他们会看到它可以是积极的。它实际上能帮助人类文明——让我们做我们真正喜欢的事情。）

她的个人使命宣言非常清晰：

> "I want everyone to feel like they can do their best work."（我希望每个人都能感受到自己可以做最好的工作。）

这不是一个技术愿景，而是一个人文愿景。在 AI 工程社区往往聚焦于性能基准、模型能力和工具效率的背景下，Lauren 的视角提醒我们：最终，这些技术的意义在于它们如何改善人类的生活和工作体验。

Matt 也呼应了这个观点，从他作为内容创作者的视角："What is the story that we're telling? In some ways that might be more important because that then shapes what the product does."（我们在讲述什么样的故事？某种程度上这可能更为重要，因为这个故事会塑造产品的功能。）

**延伸思考**

Lauren 的愿景触及了 AI 工程社区一个常常被忽视的维度：**技术传播的社会责任**。当一个领域的进步速度快到大多数人无法跟上时，那些处于前沿的人有责任成为桥梁，而不只是继续加速前行。这种观点在 AI 领域尤为深刻，因为 AI 的影响力远远超出了工程圈——它影响着教育、医疗、创造性工作、甚至家庭生活。

Matt 提到的"讲述故事"也揭示了一个更深的产品哲学：在 AI 产品开发中，叙事不仅仅是营销手段，更是产品定义的组成部分。你讲述的故事决定了你构建什么、为谁构建、以及为什么构建。

**精华收获**

- AI 工程的前沿工作者有责任成为桥梁，帮助其他人理解和使用这些工具
- 技术愿景最终应该回归人文：让每个人都能做出自己最好的工作
- 产品叙事不只是营销——它塑造产品本身的方向
- 同理心不是 AI 工程的可选附加项，而是构建有意义产品的基础


### 深度总结：从 Agents 到 Bots 的完整图景

**核心洞察**

这场对话为我们描绘了一幅完整的图景，描绘了 AI 工程从"工具"到"同事"的演化过程。以下是从整个对话中提炼的核心要点：

**1. 术语的演变反映产品哲学的转变**

"Agents"强调的是"代理"——代替你完成特定任务。而"bots"强调的是"伙伴"——与你在同一个空间中工作、对话、协作。这种转变不是表面的，它影响了产品设计、交互方式和用户心理。Bots 有名字、有性格、有头像，它们加入会议、在 Slack 中回应、主动提供信息。人们开始用拟人化的方式描述它们——Lauren 称之为"potato"，Matt 说他的会议 bot 可以叫 "Jamie"。这种拟人化不是幼稚的，而是一种自然的人类认知方式，也是产品亲和力的体现。

**2. "混合代理"是当前的最优解**

Lauren 和 Matt 都不约而同地强调了 harness（代理框架层）在当前阶段的重要性。模型还不够聪明，无法处理身份、社交线索、上下文管理。但 harness 不是永久性的——它是对当前模型能力边界的补充。随着模型进步，harness 会缩小。好的 AI 工程师应该以这种动态平衡为前提来设计产品：为当前模型构建价值，同时避免产生难以移除的技术债务。

**3. "意图对齐"是 AI 工程的核心挑战**

当模型能够轻松写出高质量的代码时，真正的问题变成了："它是否理解了你想要什么？" Lauren 提出的"用你自己的话说"技能——让代理用自己的话复述你的需求——是一个极简但有效的解决方案。这个解决方案的本质是：在模型能够独立完成任务之前，你需要建立一种机制来验证意图是否正确传递和理解。这涉及到人机交互的新范式：对话验证。

**4. 技能是过渡性技术**

P-Stack 的成功——它成为了 AIE 领域最知名的技能集——并不意味着技能系统本身是持久的。Lauren 清楚地认识到，技能是对当前模型不足的补丁。它们的存在是为了填补模型训练中缺乏的那些"原则"和"判断力"。当模型进步后，很多技能会变得多余。好的技能设计不是最大化技能数量，而是提炼出最核心的原则，并知道何时删除过时的技能。

**5. "生产力表演"是真实的陷阱**

AI 工程社区中，有一种所有人都应该警惕的陷阱：构建复杂系统而不产生实际产出。Lauren 的"工厂建好了但什么都没生产"的比喻直击要害。这种情况的根源在于：构建 AI 系统本身就很有趣味性——设计代理、配置工作流、优化提示词——以至于你可能会忘记问自己"这到底在解决什么问题？"解决方法是保持诚实的自我审视：你的目标是什么？你完成了什么？

**6. 多人协作是下一个前沿**

从个人 bot 到 bot 团队到人与 bot 的多人协作——这是个人助理的自然演进方向。Lauren 的 Slack 集成使用经验展示了这条路径的具体形态：你、你的同事、你的 bot、你同事的 bot，在同一个 Slack 频道中协作。但这对模型提出了新要求：理解身份、社交线索、协作动态。当前模型在这些方面还很薄弱，harness 需要填补这些空白。

**7. 最终目标是让 AI 回归"生活质量"**

在所有的技术讨论之外，Lauren 和 Matt 都回归到了同一个核心愿景：AI 的意义在于帮助人们做更好、更有意义的工作。对于 Matt 来说，这意味着不用再打开邮件、不用再手动排会议、有更多时间创作内容。对于 Lauren 来说，这意味着让每个人都感受到他们在做自己最好的工作。对于 Matt 所说的小咖啡店老板来说，这意味着可以用 AI 来经营生意，专注于自己热爱的事情，而不是被行政事务拖累。

这场对话的最好总结可能是 Lauren 在讨论中说过的一句话："如果你能创造出一个令人愉悦的产品，帮助人们让生活变得更容易一点，或者花更多时间与家人在一起——这本身就很有价值。"

---

## 延伸阅读与资源

以下资源在对话中被提及，可以作为进一步探索的起点：

- **P-Stack**：Lauren Tan 创建的 AI 技能集，可以在 X 上关注 @Lauren 获取
- **Cursor Projects multiplayer**：2025年12月发布的多人协作编程功能
- **Grokbot**：可以在 X 上关注 @grokbot 获取最新信息
- **TradBot**：Claire Vo 创建的家庭管理 bot 模板，位于 bot marketplace
- **Dr. EggBot**：bot marketplace 中排名第一的 bot
- **TinkaBot**：将任意 API 转换为 bot 插件的工具

---

<!-- TLDR: AI 工程正从"工具"转向"同事"，真正的挑战不是模型能力而是意图对齐与同理心 -->
<!-- TAGS: AI工程, Grokbot, 智能体, 个人助理, 技能系统, 产品开发, Cursor, 深度学习, 代理, 人人用户 -->
<!-- RATING: 5 -->
