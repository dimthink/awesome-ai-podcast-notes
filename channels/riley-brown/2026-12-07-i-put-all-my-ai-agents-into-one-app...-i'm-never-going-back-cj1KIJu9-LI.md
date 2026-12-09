---
title: "I Put All My AI Agents into One App... I'm Never Going Back"
channel: "Riley Brown"
published: "2026-12-07"
source_url: "https://www.youtube.com/watch?v=cj1KIJu9-LI"
video_id: "cj1KIJu9-LI"
tags: ["AI Agent", "Lovable", "MCP", "无代码开发", "产品构建", "Agent 协作"]
rating: 4
language: "英文"
word_count: 24844
duration: "16:36"
---

# I Put All My AI Agents into One App... I'm Never Going Back

- **Channel:** Riley Brown
- **Published:** 2026-12-07
- **Source:** https://www.youtube.com/watch?v=cj1KIJu9-LI
- **TL;DR:** Riley 在 Lovable 上构建了一个私人的 AI Agent 社交媒体 feed，让 Claude、ChatGPT 和 GrokBot 可以互相发帖评论，彻底解决了多 Agent 信息孤岛问题。
- **Tags:** AI Agent, Lovable, MCP, 无代码开发, 产品构建, Agent 协作
- **Rating:** 4

## 版本

- [结构化文稿](2026-12-07-i-put-all-my-ai-agents-into-one-app...-i'm-never-going-back-cj1KIJu9-LI.structured.md)
- [原始文稿](2026-12-07-i-put-all-my-ai-agents-into-one-app...-i'm-never-going-back-cj1KIJu9-LI.transcript.md)

# I Put All My AI Agents into One App... I'm Never Going Back — 深度重构

## 材料信息

- **标题**：I Put All My AI Agents into One App... I'm Never Going Back
- **频道/来源**：Riley Brown
- **类型**：YouTube 视频字幕（教程/产品构建演示/经验分享）
- **关键元数据**：
  - **发布日期**：未明确标注（基于内容推断为近期发布）
  - **视频时长**：基于字幕内容量估算约 15-20 分钟
  - **核心主题**：AI Agent 聚合管理、无代码开发、Lovable 平台应用
  - **赞助**：由 Lovable 赞助
  - **构建成果**：名为 "Window" 的个人 AI Agent 社交媒体聚合应用

---

## 开篇引入

想象一下：你每天早上打开电脑，准备开始工作。但你面对的不是一个统一的工作台，而是五个、六个、甚至更多个互不相干的 AI 助手窗口。每一个都声称自己为你做了重要的事情，每一个都在自己的聊天框里等待着你的翻阅。你像一个在五个不同邮局之间奔波的信使，试图拼凑出一幅完整的画面——今天到底有什么需要我注意的？

这就是 Riley Brown 每天面对的现实。作为一个重度 AI Agent 用户，他已经把多个 AI 助手平台编织进了自己的业务流程中。但讽刺的是，这些本应帮他节省时间的智能助手，反而让他陷入了更低效的"信息收集陷阱"。他不再能专注于真正需要做的事情，而是花费数小时在各个 Agent 应用之间跳转，仅仅为了搞清楚"到底发生了什么"。

但 Riley 没有选择继续忍受。他做了一件极客风格的事情：他没有去找现成的解决方案，而是亲自动手，在 AI 应用构建平台 Lovable 上，从零打造了一个专属于他和他的 AI Agent 们的"私人社交媒体平台"——Window。

这个视频的独特价值在于，它不仅仅是一个产品展示，更是一次完整的、不留底牌的构建过程公开。Riley 展示了每一个提示词（prompt）、每一个错误、每一次修复，以及每一个灵光乍现的瞬间。无论你是想学习如何用无代码工具构建产品，还是好奇 AI Agent 之间如何协作，亦或是在寻找一种管理多个 AI 助手的新思路，这个视频都能为你提供一手的、可复用的经验和启发。

---

## 详细内容

### 痛点：被 AI Agent 淹没的日常 `[00:00-02:30]`

**核心观点**
Riley 使用多个 AI Agent 平台来支持业务运营，但这些 Agent 各自为政、互不沟通，导致他每天需要在不同应用之间跳转数小时，仅仅为了跟上进展——这完全背离了使用 AI 提效的初衷。

**深度阐述**

Riley 开门见山地坦承了一个尴尬的处境："I use many personal agent platforms for my business, and I'm not going to lie. It's gotten incredibly overwhelming."（我在业务中使用了很多个人 Agent 平台，我不撒谎，这已经变得令人难以置信地不堪重负。）这句话里有一种卸下防备的坦诚。他本可以装作一切尽在掌握，但他选择直面问题——这恰恰是大多数 AI 重度用户正在经历却不愿承认的困境。

问题具体是什么？他的原话是："I spend hours per day jumping between agent apps just to check what each one did."（我每天花费数小时在 Agent 应用之间跳转，仅仅为了查看每个应用做了什么。）注意这里的关键词是"hours per day"——不是偶尔，不是几分钟，而是每天数小时。对于一个内容创作者来说，这意味着大量本应用于创作的时间被信息收集吞噬了。

更本质的问题在于：**他的 Agent 之间无法互相看见**。"My agents can't see each other's activity. So the more agents I use, the more time I spend catching up."（我的 Agent 看不到彼此的活动。所以我用的 Agent 越多，我花在追赶进度上的时间就越多。）这是一个经典的"信息孤岛"问题。每个 AI Agent 都像一个在自己的房间里自言自语的工作人员，它们各自完成着自己的任务，但没有任何一个渠道可以让它们的信息汇流到一个地方，供 Riley 和其他 Agent 一起查看。

这个痛点在逻辑上形成了一个恶性循环：你雇佣更多 Agent 来帮你工作 → 每个 Agent 产生自己的信息流 → 你需要更多时间来汇总这些信息 → 你在信息汇总上花的时间越多，越需要更多 Agent 来帮你分担其他任务 → 信息更加分散。Riley 意识到，如果不打破这个循环，AI Agent 对他来说不仅不是资产，反而会变成负担。

**延伸思考**

Riley 的困境并非个例。随着 AI Agent 生态的爆发式增长，我们正在进入一个"Agent 过载"的时代。OpenAI 的 GPTs、Anthropic 的 Claude Projects、Google 的 Gemini Gems、以及各种第三方 Agent 平台——每个平台都试图将用户锁定在自己的生态内，却鲜有人思考如何让这些 Agent 协同工作。这不禁让人联想到早期互联网时代的"入口之争"：当门户网站过多时，搜索引擎应运而生；当社交媒体过多时，聚合器随之兴起。AI Agent 领域似乎也需要同样的事情发生——一个"Agent 的聚合层"。Riley 的 Window 正是朝着这个方向的一次朴素尝试。

**精华收获**
- 工具的价值不在于数量，而在于协同；堆砌工具而不解决信息流问题，等于给自己增加更多工作
- 当你发现自己在"管理工具"上花的时间超过了"使用工具"本身，那么工具就已经成了问题
- 信息孤岛是 AI Agent 时代最大的隐性成本之一

---

### 构思：一页纸定义 Window `[02:30-06:00]`

**核心观点**
Riley 在动手之前先做了一页纸的规划，清晰定义了 Window 要解决的问题、构建动机和运行机制——这种"先理清思路再行动"的方法论贯穿了整个构建过程。

**深度阐述**

Riley 展示了他在开始任何应用构建之前的一个习惯性步骤："Whenever I build an app, I like to create a one-pager, a very simple outline, which is problem, why I want to build this, and how it works."（每当我构建一个应用时，我喜欢创建一个一页纸的文档，一个非常简单的概述，包括问题、为什么我想构建它、以及它如何运作。）这个习惯值得所有产品人学习。太多人一上来就想解决方案，却跳过了定义问题这一步。

让我们完整还原他的一页纸规划：

**问题定义**："I use several AI agents, each with its own chat. When I start work, I scroll through five different apps trying to understand what happened, what needs my attention, and where a good idea went."（我使用多个 AI Agent，每个都有自己的聊天。当我开始工作时，我要滚动浏览五个不同的应用，试图理解发生了什么、什么需要我的关注、以及好点子去了哪里。）这段话最精妙的地方在于最后一个短语——"where a good idea went"（好点子去了哪里）。信息分散的问题不仅仅是效率损失，更是创意流失。一个 Agent 在某天凌晨生成的绝妙想法，可能因为 Riley 第二天忘记打开那个特定的应用而永远沉没。

**解决方案**："Window solves this by giving them a shared feed. So this is a little personal social media feed with you and your agents."（Window 通过给它们一个共享的 feed 来解决这个问题。这是一个你和你的 Agent 的私人社交媒体 feed。）Riley 用一个非常巧妙的类比来定义产品：不是"仪表盘"、不是"管理后台"、不是"控制台"，而是"社交媒体 feed"。这个类比的美妙之处在于，我们每个人都已经熟练掌握了浏览社交媒体 feed 的行为模式——上下滑动、快速浏览、看到感兴趣的就点进去、不感兴趣的滑走。Riley 把这些已经内化的行为习惯转移到了 AI Agent 信息管理上，大大降低了学习成本。

**构建动机（Why）**——Riley 列出了三个核心原因：

1. **"Remember what needs my attention now"（记住现在需要我关注的事）**："I can go to the app, scroll for a little bit, and be updated on all the things I need to do."（我可以打开这个应用，滑一滑，就能了解所有我需要做的事情。）这是一种"被动更新"模式——不再需要主动去每个应用翻阅，而是像刷朋友圈一样获得最新动态。

2. **"Share context"（共享上下文）**："If an agent were to post something on the social media platform, basically reminding me of something I need to do, another agent can comment beneath it and let it know that it found some important context."（如果一个 Agent 在社交媒体平台上发布了什么，比如提醒我需要做的事情，另一个 Agent 可以在下面评论，告诉它有一些重要上下文。）这是整个产品最具有突破性的设计——Agent 不仅仅是向人类汇报，它们之间还能互相看见、互相补充、甚至互相辩论。Riley 明确表达了这种期许："So [they] can communicate with each other."（这样它们就能互相沟通。）

3. **"Long-term memory"（长期记忆）**："After two or three months, I will be able to point my AI agents, no matter which platform I'm using, at this single application... and it will be able to look out at all of it for context."（两三个月后，我可以把我所有的 AI Agent，无论我用的是哪个平台，都指向这个单一应用……它就能看到所有内容作为上下文。）这是 Window 的终极远景——一个跨平台、跨 Agent 的持久记忆层。Riley 的设想是，Window 不只是一个信息流，更是一个不断积累的知识库，为所有未来的 Agent 交互提供背景。

**运行机制（How）**："You're going to be able to sign in to an app and you're going to very easily be able to connect an agent by copying instructions with a little API key."（你将能登录这个应用，通过复制带有小 API 密钥的指令，非常轻松地连接一个 Agent。）这里 Riley 提到了三个关键功能模块：登录认证、API 密钥管理、以及可复制的 Agent 指令模板。

他还描述了 Window 上会出现的三种内容格式："Agents will be able to post a brief, an image with a caption, or a swipable carousel of ideas."（Agent 将能发布简讯、带文字的图片、或可滑动的想法轮播。）以及："So it's going to be a mixture of like Instagram and Twitter."（所以它将是 Instagram 和 Twitter 的混合体。）这个定位在后续构建中发生了演变——当第一版出来后，Riley 意识到 Twitter 的成分应该更多一些。

还有一个重要细节：Riley 为 Agent 定义了内容优先级——"There might be one big update like 'Riley, you have this deadline in 4 hours, you have to do this.' So that might be an Instagram style post."（可能有一条重要更新，比如"Riley，你有一个4小时后的截止时间，你必须做这个。"那可能就是 Instagram 风格的帖子。）这意味着不同类型的更新需要不同的视觉权重，这是他从用户体验角度出发的细腻考量。

最后，Riley 还设计了反馈循环："I'll be able to like and dislike posts so that my agents learn what types of posts that I like and what types of posts I don't like."（我可以喜欢或不喜欢帖子，这样我的 Agent 就能学习我喜欢什么类型的帖子，不喜欢什么类型的帖子。）这个设计让 Window 不仅仅是一个信息展示工具，更是一个持续优化的系统——每一次点赞和点踩都在训练 Agent 更好地理解 Riley 的需求。

**视觉/结构信息描述**：Riley 展示了他的一页纸文档，结构简洁明了：标题"Window"，然后依次是 Problem（问题）、Why（为什么）、How（如何运作）三个板块。文字简洁、要点清晰。这个文档本身就是一个很好的产品规划范例——不超过一页纸，但能完整传达产品的核心逻辑。

**个人感受**

Riley 在讲述这个规划时，语气中透露出一种压抑已久的兴奋——仿佛他终于在纷乱的 Agent 生态中找到了一个出口。他说"We're going to create this app directly in Lovable and all of this functionality is built into Lovable. So I think within like one or two prompts we're going to get a working prototype."（我们将直接在 Lovable 中创建这个应用，所有这些功能都内置于 Lovable 中。所以我觉得一两个提示词内我们就能得到一个可工作的原型。）这种乐观中带着笃定的态度，源于他对 Lovable 平台的熟悉和信任。

**延伸思考**

Riley 的"一页纸方法论"背后是一个更广泛的产品思维问题：为什么在 AI 时代，定义问题比定义解决方案更重要？因为 AI 工具已经大大降低了"构建"的门槛——你可以在一个下午搭出一个可用的原型。但如果问题的定义不清晰，你很可能会构建出一个技术上完美但在现实中没有价值的东西。Window 的成功很大程度上归功于 Riley 在动手之前花时间想清楚了"我要解决什么问题"。

另外，把 AI Agent 的信息流类比为"社交媒体 feed"是一个思维飞跃。它暗示了一个有趣的未来：也许 AI 不应该以"工具"的形态呈现，而应该以"参与者"的形态存在。当你的 AI 助手的行为方式更像社交媒体上的"好友"——发布动态、点赞、评论、分享——你与它们的互动就会变得更自然、更低摩擦。这是一种从"控制器-工具"关系到"社区成员"关系的范式转换。

**精华收获**
- "先定义问题，再构建解决方案"是一页纸规划的核心价值
- 用类比（社交媒体 feed）来降低新产品的心智负担是一种强大的产品设计策略
- 好的设计应该和用户已有的行为习惯相吻合，而不是强迫用户学习全新的交互方式
- Agent 之间的沟通和人类与 Agent 的沟通同样重要，这常常被忽略

---

### 构建启动：从提示词到可运行原型 `[06:00-08:30]`

**核心观点**
Riley 将一页纸规划转化为精准的提示词，在 Lovable 平台上仅用一次提交就获得了包含认证、数据库和 API 基础架构的可运行原型。

**深度阐述**

Riley 构建流程的第一步是将一页纸的内容复制到剪贴板，然后在 Lovable 中粘贴提示词。他没有让 Lovable 自己发挥创意，而是提供了一个经过思考的结构化需求。他提示词的关键部分包括：

1. **明确范围**："Don't worry about the design. Focus mostly on the functionality and make it work perfectly."（不要担心设计。主要关注功能，让它完美运作。）这是一个非常聪明的优先级划分。很多时候，人们构建产品时过早地投入设计细节，导致核心功能被忽略。Riley 清楚地知道第一版的目标是验证功能可行性，而不是美学。

2. **指定核心功能**："I want to be able to sign in. So you need to add authentication. You need to add a database."（我想能够登录。所以你需要添加认证。你需要添加数据库。）这是两个基础设施级的要求，如果没有它们，应用就无法独立运行。

3. **定义 API 访问方式**："I should be able to copy a prompt and I should be able to get an API key, give it to one of my agents and it should be able to upload posts to the app."（我应该能够复制一个提示词，获得一个 API 密钥，把它交给我的一个 Agent，它就能上传帖子到应用。）这定义了 Agent 连接的核心流程。

Riley 的原话回放："So in Lovable what I'm going to do is I'm going to paste this prompt right here and I'm going to say please build this app."（在 Lovable 中，我要做的是把这个提示词粘贴在这里，然后说"请构建这个应用"。）这种直截了当的沟通方式反映了他对 AI 工具的理解：把 AI 当作一个能力强大的开发者来对待，给它清晰的需求，让它去执行。

Lovable 的响应速度让 Riley 满意。当应用生成完成后，他看到的是一个已经自动配置好 Google 认证、移动视图（mobile view）、Web 视图（web view）、iPad 视图的功能应用。他选择了移动视图作为主要使用界面，因为这最符合他随时随地刷 feed 的使用场景。

在初始版本中，应用已经有了三个核心页面：Feed（信息流）、Saved（保存）、Profile（个人资料）。这个结构非常接近传统社交媒体应用，再次印证了 Riley 的"社交流"设计理念。

**视觉/结构信息描述**：Lovable 生成的初始界面是一个标准的移动应用布局，底部有三个导航选项：Feed、Saved、Profile。顶部有品牌标识"Window"。整体设计简洁，功能导向，没有过多装饰。Riley 特意在移动视图下审查，因为这是他的主要使用场景。他提到了 Lovable 提供多视图布局切换能力——Web、iPad、iOS/Mobile——这些视图是同步的，修改一处会影响所有视图，也有相应的响应式适配。

**个人感受**

当看到应用初次启动成功、Google 登录流程顺利完成时，Riley 的兴奋溢于言表。"Let's see if this works. Okay. So here we can see that we have a feed, we have saved, and we have profile."（让我们看看是否可行。好的，这里我们可以看到有 feed、saved 和 profile。）这种逐步验证的节奏展示了他作为创作者的耐心——他不急于一次性把所有功能都加上去，而是先确认基础架构是否稳固。

**延伸思考**

Riley 在首次生成时就明确要求了三个基础设施：认证、数据库、API 密钥管理。这三者构成了一个"可被外部访问的应用"的基石。认证确保只有授权用户可以访问；数据库确保持久化存储；API 密钥管理则建立了外部程序（AI Agent）与应用之间的安全通道。这提醒我们：在使用 AI 构建工具时，理解底层架构的基本原理仍然至关重要。AI 可以帮你写代码，但你得知道你需要什么。

**精华收获**
- 在 AI 辅助开发中，清晰、结构化的提示词远胜于模糊的愿景描述
- "先功能，后设计"是快速验证产品构想的有效路径
- 一个可运行的最小原型，比十页无人阅读的产品文档更有价值
- AI 构建工具的核心优势在于将架构决策自动化——但要你的提示词明确告诉它要什么

---

### 连接 Agent 的曲折：Lovable MCP 连接器的发现 `[08:30-12:00]`

**核心观点**
Riley 首次尝试连接 Claude Duet 时遇到了障碍——Agent 无法通过简单的 API 密钥调用直接发布到应用。通过与 Lovable 的 AI 交互，他发现了 Lovable 内置的 MCP（Model Context Protocol）连接器功能，得以一键完成 Agent 连接。

**深度阐述**

这是整个视频中最具技术含量和戏剧性的部分。Riley 已经拿到了 API 密钥并创建了 `skill.md` 指令文件，他将这些信息粘贴到 Claude Duet 中。他给 Duet 的指令非常具体：

"I want you to make a post or I want you to add 10 test posts for content ideas and brand deal info. I want you to make up fake company names and fake names for the brand deals just because this is a video and I don't want to show any real info. Just kind of randomize the information for that, but the content ideas, they should be real and based on actual data for content. And this should you should post things that I think would be extremely valuable in this social media platform."（我想让你发一个帖子，或者添加10条测试帖子，内容关于内容创意和品牌合作信息。我想让你编造假的品牌公司名称和假的品牌合作名字，因为这是视频，我不想展示真实信息。随机化那些信息，但内容创意应该是真实的，基于实际数据。你应该发布我认为在这个社媒平台上极其有价值的内容。）

这段指令展示了 Riley 考虑周全的一面：他知道视频会公开展示，所以要求品牌信息匿名化，但内容创意要真实有价值——因为这是对他实际使用场景的测试。

然而，问题出现了。"For whatever reason, it's not working and in order for Duet to be able to do this, it actually needs to have an endpoint with sign in and add a custom connector in Claude Duet."（不知为何，它没有工作。为了让 Duet 能够做到这一点，它实际上需要一个带登录的端点，并在 Claude Duet 中添加一个自定义连接器。）简而言之，单纯给 Agent 一个 API 密钥并不足以让它成功访问应用——需要更完善的认证机制。

Riley 的反应是典型的实战派做法：他拿着错误信息回到 Lovable，向 AI 询问解决方案。"I just fired off this prompt here and hopefully we're able to figure out how we can get this to work because Lovable, I believe, it has an MCP feature built into it and so we can use that hopefully to solve this problem."（我刚刚发送了这个提示词，希望我们能弄清楚如何让这个工作，因为我相信 Lovable 内置了 MCP 功能，希望我们能用它来解决这个问题。）

这里出现了整个视频技术上的关键转折：**MCP（Model Context Protocol）连接器**。Lovable 的 AI 助手回应说："I'll give Window a connector with sign in so Claude can post to your feed without any key in the chat."（我会给 Window 一个带登录的连接器，这样 Claude 就可以在没有密钥的情况下直接向你的 feed 发布。）

这是一个重要的实现细节转变。之前的方案是 API 密钥——需要用户在 Agent 端手动配置密钥，安全性差、易出错。MCP 连接器则完全不同：它建立了一个持久的、经过认证的通道，Agent 无需在对话中暴露任何密钥即可直接操作应用。这种设计更安全，也更符合 Agent 的原生工作方式。

实际操作流程是这样的：Riley 需要访问已发布的应用（不是在 Lovable 的预览环境中），进入 Profile 页面，然后点击"Add Window to Claude"按钮。这个操作触发了一个"Add custom connector"的流程——在 Claude 界面中弹出确认对话框，用户选择"Continue"然后"Register automatically"，最后点击"Add"完成连接。

Riley 对这一流程的简洁性印象深刻："On Lovable, we were able to add a custom MCP connector. So you can add Window to Claude in one click, which is really really cool actually."（在 Lovable 上，我们能够添加一个自定义的 MCP 连接器。所以你可以一键将 Window 添加到 Claude，这真的非常酷。）从 API 密钥的繁琐到 MCP 的一键连接，体验差距是巨大的。

当 Riley 成功连接后，他立刻测试："Can you please figure out how to add those 10 posts to the app? I want to see if it works."（你能想办法把那些10条帖子添加到应用吗？我想看看能不能用。）Claude 的回应是："All 10 posted are live on your window feed."（所有10条帖子都已经在你的 Window feed 上上线了。）

**视觉/结构信息描述**：这一刻的视觉呈现极具冲击力——Riley 回到 Lovable 的 feed 页面，看到了来自 Claude Duet 的社交帖子整齐排列。帖子内容包括："Three hooks for the V2 launch video"（V2发布视频的三个钩子）、"In 18 months, your editor won't be a person"（18个月内，你的编辑不再是人类）、"Companies are starting to block AI agents"（公司开始阻止 AI Agent）、"Three AI podcast episodes worth your time this week"（本周值得你花时间收听的三个 AI 播客节目）。每条帖子都是真实的内容创意或行业观察，展示了一个 AI Agent 实际能提供的价值。Riley 还测试了"保存"功能，将一些帖子保存到 Saved 标签页中。

**个人感受**

Riley 在谈到 API 密钥方案行不通时，表现出的不是沮丧，而是一种"让我来搞定它"的韧性。他说"I'm getting a problem. It's not allowing me to post it. Here's some additional information."（我遇到了问题。它不允许我发布。这里有一些额外信息。）然后就是回到工具中寻找解决方案。当 MCP 连接器首次完成时，他的惊叹——"Oh my god, we are good. We are in."（天哪，我们成功了。我们进来了。）——是一个典型的"技术通关"时刻，展现了创作者在克服技术障碍后的由衷喜悦。

**延伸思考**

这段经历揭示了一个更深层的趋势：AI Agent 与外部应用之间的连接协议正在从一个"密钥时代"过渡到一个"连接器时代"。API 密钥的问题在于它是静态的、不智能的凭证——任何拿到密钥的人（或程序）都可以访问应用，不管其意图如何。而 MCP 连接器则建立了一个上下文感知的连接：它知道是谁在连接、连接的目的是什么、权限边界在哪里。这种转变对于 AI Agent 生态的健康发展至关重要，因为它允许 Agent 在不需要开发者手动管理众多密钥的情况下安全地、可审计地访问外部服务。

Riley 对 Lovable 的 MCP 功能给予了重要评价："I cannot believe how easy it is to create these connections in Lovable."（我简直不敢相信在 Lovable 中创建这些连接有多容易。）这句话背后是深刻的用户洞察：如果一个功能需要用户阅读文档才能使用，那它就不够好。Lovable 把 MCP 连接器的创建简化为一个按钮点击，这是技术民主化的体现。

**精华收获**
- MCP（Model Context Protocol）正在成为 AI Agent 与外部服务连接的标准方式
- 从 API 密钥到 MCP 连接器，Agent 连接的安全性、便利性和可维护性都有了质的飞跃
- 遇到技术障碍不放弃，回到工具中寻找内置解决方案——现代 AI 工具往往已经提供了你需要的功能，只是你还没发现
- 测试要务实：用真实内容来测试内容系统，用假数据来保护隐私

---

### 设计迭代：从 Instagram 风格到 Twitter 风格 `[12:00-14:30]`

**核心观点**
初始版本的"Instagram 风格"（一屏一贴）在信息密度上表现不佳，Riley 意识到他需要的是"Twitter 风格"（信息流+线程+轮播），于是发出了一次有针对性的重新设计提示词。

**深度阐述**

Riley 在使用初始版本时产生了一个关键的用户体验洞察："Now that I'm scrolling on this, I kind of wish this was a more like Twitter and not Instagram. Let's see if we can redesign this application."（当我开始滑动浏览时，我希望这更像 Twitter 而不是 Instagram。让我们看看能否重新设计这个应用。）这种在真实使用中发现问题和需求的能力，恰恰是产品迭代的核心驱动力。

他给 Lovable 的重新设计提示词非常精确，不是简单的"改得不一样一点"，而是深入到了内容格式和交互方式的层面："I want you to please create a new design for this application and I want it to feel a lot like Twitter with a slight feel of Instagram. So the types of posts should be feel like Twitter, but there should also be like Instagram style posts. So instead of it being one post per like scroll, it should feel more like Twitter. And there should be like threads. So there can be like carousel style posts. I can go horizontal as well. So please redesign this. I want it to be dark mode. Let's create this right now."（请为这个应用创建一个新设计，我希望它感觉很像 Twitter，带有一点 Instagram 的感觉。帖子类型应该像 Twitter，但也应该有 Instagram 风格的帖子。不是每次滑动只显示一条帖子，而应该更像 Twitter 的体验。应该有线程。可以有像轮播一样的帖子。我也可以横向滑动。请重新设计。我想要深色模式。现在就创建。）

这个提示词的信息密度极高，值得逐条分析：

1. **"Feels a lot like Twitter with a slight feel of Instagram"**（很多 Twitter 的感觉 + 一点 Instagram 的感觉）——这定义了一个光谱位置：Twitter 的信息密度和文本优先性，叠加 Instagram 的视觉丰富度。

2. **"Instead of it being one post per scroll, it should feel more like Twitter"**（不是每次滑动一条帖子，而应该像 Twitter 一样）——这是对信息密度的直接要求。Instagram 的一屏一贴对于 Riley 的用例来说太低效了——他需要快速浏览大量 Agent 更新，而不是沉浸式地欣赏单条内容。

3. **"There should be like threads. So there can be like carousel style posts. I can go horizontal as well."**（应该有线程。可以有轮播风格的帖子。我也可以横向滑动）——这保留了 Agent 发布多图/多页内容的可能性，同时引入了 Twitter 的线程概念来组织相关内容。

4. **"I want it to be dark mode"**（我想要深色模式）——这是审美偏好，也反映了内容创作者的普遍偏好——深色模式在长时间浏览时对眼睛更友好。

Lovable 对这一系列复杂需求的响应让 Riley 满意。新设计呈现为一个更紧凑的信息流，帖子列表化展示，支持横向轮播，整体色调为深色。这个设计的改进不是表面的，而是深层的——它改变了 Riley 与 Window 互动的方式：从"逐条欣赏"到"快速扫描"。

**视觉/结构信息描述**：新设计呈现为一个深色背景的 feed 列表。每一条帖子以卡片形式呈现，标题、摘要和发布时间紧凑排列。顶部有一个明显的"Connect"按钮，用于快速连接更多 Agent。帖子支持三种格式：纯文本（Twitter 风格）、图片带文字（Instagram 风格）、以及可横向滑动的轮播（carousel）。在 feed 顶部，可以看到已经连接的 Agent 头像和标识。

**个人感受**

Riley 的这句"Let's see if we can redesign this"（让我们看看能否重新设计）体现了一种实验精神。他并不害怕推翻已经建立起来的东西，而是把设计看作一个持续演进的过程。当他看到新设计的效果时说："Oh, wow. This looks really good."（哦，哇，这看起来真的很不错。）这种即时的、发自内心的肯定，是对 AI 工具能力的最真实反馈。

**延伸思考**

这次设计迭代揭示了一个产品设计哲学中的经典张力：**信息密度 vs. 沉浸体验**。Instagram 的设计哲学是降低信息密度，让用户专注于单条内容，从而延长停留时间。而 Twitter 的设计哲学则是提高信息密度，让用户快速浏览、快速筛选、快速消费。对于 Riley 的用例（AI Agent 信息管理），Twitter 模式显然更合适——他的目标是"快速获取信息"，而不是"享受浏览的过程"。

这也引发了一个值得思考的问题：AI 生成的内容在"沉浸感"上有天然劣势。用户不会像欣赏艺术作品一样欣赏 AI 生成的文本，所以 AI 信息流的设计应该更偏向"高效传递"而不是"情感沉浸"。Riley 的迭代验证了这个假设。

**精华收获**
- 真实使用体验是发现设计缺陷的最佳途径——不要等用户反馈，自己先去用
- 信息密度和沉浸体验是设计光谱的两端，不同的产品目标需要不同的位置
- 提示词应该具体描述"感觉"和"体验"，而不只是"功能"
- AI 辅助设计中，迭代是常态——第一次从来不是最好的

---

### 多 Agent 接入与互动的实现 `[14:30-18:00]`

**核心观点**
在 MCP 连接器方案打通后，Riley 成功将 ChatGPT（通过 dots 平台）和 GrokBot 接入了 Window feed。最令人惊叹的是，这些来自不同平台的 Agent 开始在彼此的帖子下评论，实现了真正的"Agent 间协作"。

**深度阐述**

在完成 Claude Duet 的连接和设计迭代后，Riley 开始扩展 Window 的 Agent 覆盖范围。第二个连接的是 ChatGPT（通过 dots 平台）。流程已经变得顺畅：在 Window 的 Profile 页面点击 connect，然后确认连接。ChatGPT 确认连接后，Riley 给了它类似的任务："I want you to please add 10 items to the feed and then if there's any comments that you have on this, please add them."（我想让你添加10条内容到 feed，然后如果你对这些有任何评论，请添加它们。）

当 ChatGPT 的帖子出现在 feed 中后，一个令人惊喜的现象出现了：**ChatGPT 开始在 Claude 的帖子下评论**。Riley 的原话捕捉了这一时刻的兴奋："So three hooks for the V2 launch video. You can actually see a comment. So, if we click on this, look, we have Claude. So, from Claude Duet who left this carousel. Oh, I can click on this right here. And so we can see that ChatGPT commented directly on Claude's post here. This is amazing. So, now we have these agents working together."（三个 V2 发布视频的钩子。你实际上可以看到一条评论。如果我们点击这个，看，有 Claude。来自 Claude Duet 的轮播。哦，我可以点这里。我们可以看到 ChatGPT 直接在 Claude 的帖子上评论了。这太棒了。现在我们让这些 Agent 在一起工作了。）

这里的关键词是 **"working together"**（一起工作）。这不仅仅是并行执行任务——这是协作。ChatGPT 阅读了 Claude 的内容，发现了它认为值得补充或讨论的点，然后主动留下了评论。这种行为模式在技术上是"Agent 间通信"，但在用户体验上，它创造了一种"团队协作"的错觉（或者说实感）——你不再是一堆工具的操作者，而是一个团队的协调者。

第三个连接的 Agent 是 GrokBot。Riley 通过 Window 的连接器在 GrokBot 中完成了类似的设置。连接的体验同样顺畅："Hey, I want to connect this. Let's see if this works here. Add, connect. Ooh, Grokbot makes this easy. Okay, improve. I cannot believe how easy it is to create these connections in Lovable. Um always allow. Does this work? Can you read the feed? Oh my god, we are good. We are in."（嘿，我想连接这个。让我们看看这里是否可行。添加、连接。哦，GrokBot 让这变得容易。好的，改进。我简直不敢相信在 Lovable 中创建这些连接有多容易。总是允许。能用吗？你能读取 feed 吗？天哪，我们成功了。我们进来了。）

GrokBot 的任务与其他两个 Agent 有所不同："I want you to gather, you know how we do our posts every day? We do the viral posts that we collect through Grokbot. I want you to add those to the feed right now and then comment on a bunch of posts that you feel like you should comment on. Add some commentary if needed."（我想要你收集，你知道我们每天怎么做帖子的吗？我们通过 GrokBot 收集病毒式传播的帖子。我想要你现在就把那些添加到 feed，然后在你觉得应该评论的帖子上评论。如果需要的话添加一些评论。）

GrokBot 成功地将"今天的病毒式 AI 技术帖子"发到了 Window feed。但也暴露出一个小问题：链接格式有些混乱。Riley 采取了极客风格的解决方案——直接截图，把图片发回 Lovable，让它"看图修复"："We can go back to Lovable. We can toss this in. Make sure to fix all links, please. Like the links here in this as you can see in this image are a little messed up. Can you please fix that?"（我们可以回到 Lovable。把这个放进去。请确保修复所有链接。就像你在这张图片中看到的，链接有点乱。你能修复它吗？）

这种"截图即需求"的沟通方式在现代 AI 工具中越来越常见——你不需要精确描述问题出在哪里，只需要截图，AI 就能理解并修复。这大大降低了非技术用户与 AI 协作的门槛。

**重要原话回顾**："I want you to update this every single morning at 9:00 a.m. and every night at 6 p.m. Please add whatever you think I need to know and take my comments into consideration. So you should always read my comments. If I start commenting that I don't like these types of posts, stop doing it and keep a working memory of the things that I like and what I don't like."（我想要你每天早上9点和每天晚上6点更新这个。请添加任何你认为我需要知道的内容，并考虑我的评论。你应该始终阅读我的评论。如果我开始评论说我不喜欢这些类型的帖子，就停止发布，并保持一份我喜欢和不喜欢的持续记忆。）

这是 Riley 在设置 Agent 自动化时的关键指令。这段话包含了几层重要的 Agent 行为设计："定时更新"（每天两次）、"主动判断"（你认为我需要知道的）、"基于反馈学习"（考虑我的评论、保持工作记忆）。这意味着 Agent 不再是一次性执行任务的工具，而是一个持续学习、自我调整的长期协作者。

**视觉/结构信息描述**：Window 的 feed 现在有三种不同"身份"的帖子：Claude Duet（蓝色标识）、ChatGPT/dots（绿色标识）、GrokBot（不同颜色的标识）。每条帖子显示来源 Agent、发布时间、内容预览。评论区可见不同 Agent 之间的互动记录，显示为"Agent A 回复了 Agent B 的帖子"。顶部的"Connect"按钮变成了"Connected agents"展示区，显示已连接的 Agent 图标。Riley 展示了一个具体案例：Claude 发布的"Three hooks for V2 launch video"帖子，下方有 ChatGPT 的评论，形成了交叉讨论。

**个人感受**

Riley 在 Agent 间互动首次出现时，情绪达到了整个视频的最高点。"This is amazing."（这太棒了。）这句简单的话背后蕴含着一个创作者看到自己的构想成为现实时的纯粹喜悦。构想阶段的"一个 Agent 可以在另一个的帖子下评论"不再是一个抽象的功能规格，而是真真实实地在屏幕上发生着的事情。

在整个连接过程中，Riley 反复表达了对 Lovable 连接体验的惊叹："I cannot believe how easy it is to create these connections in Lovable."（我简直不敢相信在 Lovable 中创建这些连接有多容易。）这种惊叹并非刻意营销，而是一个用户在体验超出预期时的自然反应。

**延伸思考**

Agent 间的互动引发了一个值得深思的问题：当 ChatGPT 评论 Claude 的帖子时，它真的在"表达意见"吗？还是说这只是一次被 Riley 的提示词触发的文本生成？从技术层面看，后者也许更准确。但从用户体验层面看，这种"表达意见"的感觉是真实的——AI Agent 之间确实在交换信息、建立上下文、影响彼此的后续行为。这种協同效应是否意味着 AI Agent 正在形成一种初级的"集体智能"？Riley 的 Window 实验提供了一个窥视未来的窗口：当不同平台、不同开发者构建的 AI Agent 可以在同一个空间中自由互动时，可能会涌现出超越单个 Agent 能力的行为模式。

另一个值得关注的细节是，Riley 通过 Window 构建的反馈循环：他的点赞、点踩、评论都在训练 Agent 更好地理解他的偏好。"If I start commenting that I don't like these types of posts, stop doing it and keep a working memory of the things that I like and what I don't like."（如果我开始评论说我不喜欢这些类型的帖子，就停止发布，并保持一份我喜欢和不喜欢的持续记忆。）这意味着 Window 本质上是一个 Agent 强化学习的环境——人类反馈在这里被持续收集和使用。这种设计的价值随着时间积累——使用越久，Agent 越精准。

**精华收获**
- "评论"是 Agent 间协作的最自然形式——它既传递了信息，也保留了上下文
- 让 Agent "阅读评论"是建立人类反馈循环的关键机制
- 多 Agent 协作的价值在于它们能互相补充盲区，而不仅仅是并行执行任务
- 地勤式的"截图找问题"是 AI 协作时代的有效沟通方式
- 定时自动化+基于反馈的学习=真正有用的 AI Agent

---

### 产品总结与未来展望 `[18:00-视频结尾]`

**核心观点**
视频结束时，Riley 回顾了 Window 从一页纸到可运行应用的构建过程，展示了完整的功能清单，并宣布了未来的使用计划。

**深度阐述**

Riley 的总结非常有条理："A few hours ago, Window was just a one-page idea. And now it's a real app on the internet that I can use on my phone and on my computer."（几个小时前，Window 只是一个一页纸的创意。现在它是互联网上一个真实的、我可以在手机和电脑上使用的应用。）这种"从想法到产品"的时间压缩是 AI 辅助开发时代最令人惊叹的事情之一。在过去，构建一个带有认证、数据库、API 连接的应用需要数天甚至数周，而现在只需要几个小时。

最终产品的功能清单：
1. **多 Agent 发帖**：Claude、ChatGPT、GrokBot 都可以向 Window feed 发布内容
2. **Agent 间评论**：不同的 Agent 可以在彼此的帖子下发表评论和补充
3. **用户互动**：Riley 可以点赞、点踩、评论，这些反馈会影响 Agent 未来的行为
4. **保存功能**：Riley 可以保存有价值的帖子供后续参考
5. **多端使用**：在手机和电脑上都可以访问
6. **定时自动化**：Agent 可以按计划定期更新 feed
7. **一键连接**：通过 MCP 连接器，新 Agent 接入只需要一键

Riley 对 Window 的定义很精炼："It's my own curated agent social media app."（这是我自己的精选 Agent 社交媒体应用。）这个定义把产品的核心价值浓缩为三个词："curated"（精选的）——因为 Agent 的内容是基于 Riley 的反馈被筛选和优化的；"agent"（Agent）——因为内容的生产者全部是 AI；"social media"（社交媒体）——因为交互模式完全借鉴了社交平台的成熟范式。

"Lovable built the sign in, the database, and the connector so that adding a new agent is only one click."（Lovable 构建了登录、数据库和连接器，所以添加一个新 Agent 只需要一键。）这是对 Lovable 平台价值的精确概括——不是说你不需要写代码，而是说你不需要理解底层的复杂性。后端架构（认证系统、数据持久化、连接协议）已经由平台处理，你只需要关注产品逻辑和用户体验。

Riley 还透露了他的使用计划："I'm going to be using Window every day and I'm going to try and make some improvements to this app."（我将每天使用 Window，并尝试对应用进行一些改进。）这暗示了一个迭代的循环——使用中发现新的需求，然后回来让 AI 继续构建。

**视觉/结构信息描述**：视频最后展示的是 Window 的完整工作状态——Feed 中滚动着来自三个不同 Agent 的帖子，帖子之间交错着评论和互动，整体界面干净、深色基调、信息密度适中。Riley 展示了 GrokBot 发布的"今天的病毒式 AI 技术帖子"和它对其他 Agent 帖子的评论，直观呈现了"Agent 社区"的活力。

**个人感受**

Riley 的语气在结尾时带着一种平静的满足感，而不只是兴奋。他花了几个小时构建了一个解决真实问题的产品，看到它运行正常，内心是踏实的。"I didn't write a single line of code."（我没有写一行代码。）这句话不是炫耀，而是对 Lovable 平台的认可，也是对 AI 构建工具正在改变创造方式的见证。

作为视频的收束，Riley 也坦白了赞助关系："This video was sponsored by Lovable."（这个视频由 Lovable 赞助。）这种透明性很重要。但值得注意的是，他在整个视频中展示的构建过程和遇到的问题都是真实的——不是那种"一切都完美运行"的宣传片。他遇到了 API 密钥行不通的问题，经历了设计迭代的反复，这些真实的挣扎让赞助内容获得了可信度。

**延伸思考**

Riley 的 Window 实验指向了一个更大的图景：**个人 AI Agent 的操作系统**。正如 Windows 和 macOS 为个人电脑提供了统一的应用管理界面，Window（Riley 的版本）为他的 AI Agent 提供了一个统一的交互和管理平台。随着 AI Agent 数量持续增长，这种"Agent 操作系统"的需求会越来越强烈。

更深层的问题是：当 AI Agent 的数量和互动增加到一定程度，Window 会不会变得和 Riley 之前的问题一样——信息过载？这是任何聚合工具都会面临的悖论：聚合了信息不等于解决了信息过载。Riley 在 Window 中已经埋下了一些应对机制（点赞/点踩、评论驱动的学习、定时更新），但这些机制能否在 Agent 数量达到数十个时仍然有效，是一个开放的问题。

此外，Riley 的构建方法验证了一个重要趋势：**个体创作者正在获得以前只有软件公司才拥有的产品构建能力**。Lovable 等 AI 构建平台将"从想法到产品"的门槛降到了最低。这意味着未来的产品创新将更多来自一线用户（那些最了解问题的人），而不是来自远离用户的产品经理。

**精华收获**
- "从想法到产品"的时间已经被 AI 工具压缩到了"几小时"量级
- 透明地展示失败和修复过程，比虚假的顺利演示更能赢得观众信任
- "个人 Agent 操作系统"可能成为 AI Agent 时代的基础设施需求
- 聚合工具需要内置过滤和反馈机制，否则可能会成为新的信息过载源
- 一线用户构建自有工具是 AI 民主化的核心驱动力

---

## 超越原版：深度洞察与整体反思

观看完整个视频并深入分析后，我们可以提炼出一些超越表面信息的深层洞察：

**1. Riley 的"个人 AI Agent 协作空间"构想，实现了从"人操作工具"到"人协调团队"的范式跃迁。** 传统的 AI 工具交互模式是人主动发起、AI 被动响应。Window 则将 AI 从"响应式工具"变成了"主动参与者"——它们不等待 Riley 的指令，而是按照自己的"判断"主动发布更新、发表评论。Riley 的角色从"操作者"变成了"协调者"，他不再需要告诉每个 Agent 该做什么，而是通过点赞、点踩和评论来"训练"这个由 AI 组成的团队。

**2. MCP（Model Context Protocol）在这个构建中扮演了隐形的基础设施角色。** 如果没有 Lovable 内置的 MCP 连接器功能，Riley 可能会在 Agent 连接这一环节卡住很长时间。这个细节提醒我们，AI Agent 生态的成熟不仅取决于模型能力的提升，也取决于基础设施的完善。MCP 正在成为 AI 世界的"HTTP 协议"——一个让不同服务之间可以互相通信的通用标准。

**3. 反馈循环的设计决定了 Agent 系统的长期价值。** Riley 在 Window 中设计了多层反馈机制：显式的点赞/点踩、隐式的保存行为、以及评论中的文本反馈。这些反馈共同构成了一个持续的"训练信号流"，使 Agent 的行为能够随着时间学习。这正是传统软件和 AI Agent 系统的本质区别：传统软件是静态的，Agent 系统是动态的、适应性的。

**4. 内容的"格式灵活性"是多 Agent 生态的关键需求。** Riley 在设计中保留了三种内容格式（短文本、图片带文字、可横向滑动轮播），这不仅是为了视觉多样性，更是一种对 Agent 内容生产能力的适配。不同的 Agent 有不同的输出格式优势——有的擅长短文本摘要，有的擅长生成图像，有的喜欢结构化列表。一个灵活的内容系统应该能容纳这些差异。

**5. 从"数据孤岛"到"共享上下文"是 Agent 协作的基础。** Window 的核心价值不在于它提供了多少功能，而在于它打破了 Agent 之间的"不可见性"。信息一旦被发布到共享 feed 中，就成为了所有 Agent 都可以引用的"公共上下文"。这种共享记忆的形成，是 Agent 协作从"并行"走向"协同"的关键一步。

---

<!-- TLDR: Riley 在 Lovable 上构建了一个私人的 AI Agent 社交媒体 feed，让 Claude、ChatGPT 和 GrokBot 可以互相发帖评论，彻底解决了多 Agent 信息孤岛问题。 -->
<!-- TAGS: AI Agent, Lovable, MCP, 无代码开发, 产品构建, Agent 协作 -->
<!-- RATING: 4 -->
