---
title: "NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026"
channel: "Latent Space"
published: "2026-12-06"
source_url: "https://www.youtube.com/watch?v=w-qJVSKI0zk"
video_id: "w-qJVSKI0zk"
tags: ["AI研究趋势", "NeurIPS 2026", "AlphaXiv Top 100", "多智能体蜂群", "RLM", "自蒸馏", "可解释性", "架构创新", "预训练复兴", "扩散模型加速"]
rating: 5
language: "英文"
word_count: 18874
duration: "1:27:58"
---

# NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026

- **Channel:** Latent Space
- **Published:** 2026-12-06
- **Source:** https://www.youtube.com/watch?v=w-qJVSKI0zk
- **TL;DR:** 2026年AI研究从RL转向架构创新与预训练复兴，RLM与多智能体蜂群、自蒸馏的幻灭、死鲑鱼对可解释性的审视，构成今年最重要的范式转移。
- **Tags:** AI研究趋势, NeurIPS 2026, AlphaXiv Top 100, 多智能体蜂群, RLM, 自蒸馏, 可解释性, 架构创新, 预训练复兴, 扩散模型加速
- **Rating:** 5

## 版本

- [结构化文稿](2026-12-06-neurips-2026-preview-alphaxiv’s-top-100-papers-of-2026-w-qJVSKI0zk.structured.md)
- [原始文稿](2026-12-06-neurips-2026-preview-alphaxiv’s-top-100-papers-of-2026-w-qJVSKI0zk.transcript.md)

# 材料信息

- **标题**：NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026
- **频道/来源**：Latent Space（播客，YouTube 频道）
- **类型**：YouTube 视频/播客访谈
- **关键元数据**：
  - **嘉宾**：Rehan（AlphaXiv 联合创始人）、Lino（AlphaXiv CTO/工程负责人）、Daniel（AlphaXiv 联合创始人）
  - **主持**：Latent Space 主持人（swyx 与团队）
  - **主题**：2026 年机器学习/AI 研究趋势回顾 + AlphaXiv Top 100 论文年度榜单发布
  - **关联信息**：NeurIPS 2026 将在悉尼举办，约 30,000 人参加

---

# 开篇引入

2026 年的 AI 学术圈正在经历一场前所未有的身份危机。

当论文提交量以 16.7 倍的速度飙升，当 arXiv 单月论文数突破 40,000 篇且不得不设置上限，当 NeurIPS 的投稿量一年内增长了 3,000 篇——每一个真正想跟上这个领域的人，都被迫面对一个根本性问题：**在信息的洪流中，什么才真正值得读？**

这期播客恰好在 NeurIPS 2026 悉尼大会前夕录制。Latent Space 团队邀请到了 AlphaXiv 的三位核心成员——Rehan、Lino 和 Daniel——来揭晓他们评选的年度 Top 100 论文榜单。但这次对话远不止是一份清单的宣读。它是一次对 2026 年 AI 研究范式的深度解剖：为什么 RL（强化学习）的热潮在退却，预训练正在卷土重来？为什么多智能体蜂群（agent swarms）从博客口号变成了严肃的论文主题？为什么可解释性领域用一条死鲑鱼来质问整个方法论的根基？为什么架构创新——而不是更大的模型——正在成为新的护城河？

这期节目之所以值得深入了解，不是因为它是榜单的宣读，而是因为三位嘉宾不仅自己读过大量论文，还敢于在对话中诚实地揭示哪些研究被高估了，哪些被严重低估了。他们有观点，有记忆力，有幽默感——也有能力在调侃中把一个复杂的技术趋势讲得足够清楚。对于工程师、创始人和研究员来说，这像是一张高质量的学术地图，帮你过滤掉大量噪音，聚焦于真正改变范式的信号。

---

# 详细内容

## 嘉宾与开场：为什么这期播客值得听

`[段落：开场介绍部分]`

**核心观点**
在论文指数增长的时代，真正稀缺的已经不是信息本身，而是**可信的过滤器**。AlphaXiv 团队试图扮演的正是这个角色——通过可读性数据、社区信号和与研究者的直接对话，从每年数以万计的论文中筛选出真正重要的 100 篇。

**深度阐述**
节目的开场环节有一个很有意思的设计：主持人让每位嘉宾报上名字、角色，以及**今年最喜欢的一篇论文**。这个问题看似简单，却立刻让对话有了重心。

- **Rehan** 选择了 *Fine-tuning with Sampling*——一篇关于 SFT（监督微调）的新论文，他说：“SFT 比你以为的要有效得多。”这个选择意味深长：在 RL 主导了后训练讨论整整两年之后，有人开始回头重新审视 SFT 的价值。
- **Lino** 选择了 *Lapepa*（Layer-wise Perceptron？原文中称为 Lapepa），他认为这篇论文“有一个非常优雅的推导”，并期待看到它在原创团队之外得到更多应用。
- **Daniel** 选择了 RL 领域的论文（从上下文推测是 RLM 系列），理由是“它彻底改变了人们对 harness（智能体编排框架）的思考方式”，并且影响了一整批后续工作。

这个开场引出了一个关键观察：AlphaXiv 团队的选择并不是单纯追逐热点，而是有意识地挑选那些**改变思考方式**的论文，而不仅仅是在某个基准上刷分的论文。这为整期节目定下了基调。

---

## 背景：指数增长的论文与“过滤器”的使命

`[段落：背景讨论部分]`

**核心观点**
论文数量在过去十年增长了 16.7 倍，arXiv 月均论文数达到 40,000 篇。面对这种规模，传统的学术过滤机制（审稿、引用）已经严重滞后，新的过滤器——基于社区参与度和可读性数据的平台——正在成为必要的基础设施。

**深度阐述**
主持人 swyx 用一个具体的数字划定了问题规模：过去十年，论文发表量增长了 16.7 倍；仅仅 NeurIPS 2026 一届的投稿量就比上一年增加了 3,000 篇。悉尼大会预计有 30,000 人参加。

AlphaXiv 的创始人 Rehan 将这个问题描述得更为具体：arXiv 在 2025 年 10 月的单月论文数超过了 40,000 篇，以至于平台不得不**设置每天的上传上限**。这对于刚想进入 AI 研究的新人来说意味着什么？Rehan 说得很直白：

> "When you have a number like 40,000 papers a month, it's like very inundating to figure out, especially for a new reader, a newcomer, which is a good chunk of our audience too, where should I pay attention?"
>
> “当你面对每月 40,000 篇论文的数量时，对于新读者、新人来说，这完全是被淹没的感觉——我到底该关注哪里？”

AlphaXiv 的解法有三层：**第一**，利用 arXiv 的公开可读性数据，了解哪些论文实际上在被阅读和关注；**第二**，团队自己亲自阅读大量论文，形成内部判断；**第三**，与各自领域的资深研究者沟通，过滤掉“slop papers”（粗制滥造的论文），同时发掘被忽视的佳作。

值得一提的是，他们刻意加入了一些“欧洲论文”（Europe's papers）——从上下文看，这指的是来自欧洲研究机构的论文——以确保这份榜单不至于被少数几家大实验室垄断。这个细节反映出榜单背后的方法论：**不是纯粹的数据驱动，而是数据 + 社区 + 人工判断的综合**。

---

## 核心主题：为什么今年的主题列表本身就是一个信号

`[段落：主题划分讨论部分]`

**核心观点**
今年的 Top 100 榜单被划分为十个主题：智能体与可靠性、推理与后训练、推理与系统、架构、可解释性与安全、评估、开放模型、扩散与流模型、机器人学、世界模型。这个列表本身反映了学术研究的一个重要转向：**从“前沿模型刷榜”转向“可负担的、有洞察力的、能改变思考方式的贡献”**。

**深度阐述**
Daniel 在这里提出了一个非常精辟的观察。几年前，学术界还能通过提出新的后训练配方来参与前沿竞争，但现在的问题是：

> "These days the frontier models sweep on all the benchmarks. Like you can't come in and say hey I have a new post training recipe that just like kills on terminal bench. It's too expensive to do."
>
> “如今前沿模型在所有基准上都碾压一切。你不可能过来说‘我有个新的后训练配方，能在 Terminal Bench 上完爆所有人’——这样做太昂贵了。”

这段话揭示了一个关键的结构性转变：**大学实验室和独立研究者已经无法在计算资源上与前 OpenAI、Anthropic、Meta 这样的机构竞争**。Lino 补充说，这导致了一种必然的研究方向转移：

> "The papers that have gone super super viral... the compute costs for those are close to nothing. Instead they focus more on paradigm shifting approaches to how we should think about how models are trained or what models should do."
>
> “那些真正病毒式传播的论文……它们的计算成本几乎为零。它们反而更关注我们该如何思考模型训练方式、模型应该做什么的范式转移性方法。”

两个典型案例：RLM（递归语言模型）论文和“权重即编程”（Weights-based Programming）的研究，它们的计算成本“几乎为零”，却因为改变了人们对智能体的思考方式而获得了巨大影响。这种转向让今年的论文在**洞察深度**上有了更多的空间，而不是单纯比拼谁用了更多 GPU。

---

## 智能体与可靠性：RLM 的遗产与多智能体蜂群的崛起

`[段落：Agents and Reliability 部分]`

**核心观点**
RLM（递归语言模型）是今年最具影响力的智能体架构思想之一，它重新定义了上下文窗口的管理方式，并启发了包括 Prime Agent、Claude Code 在内的大量前沿系统。同时，多智能体蜂群（multi-agent swarms）正在从概念验证走向严肃研究，相关论文数量预计将在 2027 年爆发。

**深度阐述**
这一部分的核心是 RLM（Recursive Language Models），它被评为今年最具影响力的论文之一。Daniel 总结了它的重要性：

> "The reason why this is so powerful is because... it unlocks or shows a way, an approach to really scale up test time compute... RLMs are very feasibly one way you could do that... the entire idea of managing and looking at context as an external variable, having decomposition and agent spawning sub-agents... It provides an interesting way of looking at the next generation of agents operating in large swarms."
>
> “它之所以强大，是因为它解锁或展示了一种真正扩展测试时计算的方式……RLM 很可能是实现这一目标的一种方式……管理上下文、将其视为外部变量、进行分解、让智能体生成子智能体……它提供了一种看待下一代大型蜂群智能体的有趣方式。”

这段论述的关键在于：RLM 不是一个简单的架构改进，它把**上下文窗口本身**从一种被动的资源变成了一种**可以主动管理的对象**。Agent 可以生成子 Agent，子 Agent 生成孙 Agent，形成一种嵌套的递归结构——这正好与多智能体蜂群的需求不谋而合。

实际上，RLM 的影响已经远远超过了论文本身。嘉宾提到多个前沿项目都受到了它的启发：
- **Prime Agent**（来自 Prime Intellect）：其架构深受 RLM 影响
- **Claude Code**：Anthropic 在 2026 年早些时候发布的博客中明确指出动态工作流（dynamic workflows）的灵感直接来自 RLM
- **Harvey**：法律 AI 公司也在使用类似的概念

Daniel 特别兴奋地提到：“我记得在播客中我们讨论过 Anthropic 的博客——他们直接链接到了 RLM 作者的工作。”这在学术影响转化为工业实践的案例中是相当罕见的。

**延伸思考**
多智能体蜂群的研究正在展现出一个有趣的悖论：2023 年，斯坦福的生成式智能体论文（Generative Agents，25-30 个智能体组成的虚拟村庄）只是观察它们发生了什么；而到了 2026 年，我们开始问**更严肃的工程问题**：一千个智能体一起工作时会发生什么？它们如何扩展？是否存在某种“多智能体缩放法则”？OpenAI 在 Navier-Stokes 相关工作中使用了约 1000 个智能体——但 100 个和 1000 个、5000 个、10,000 个智能体之间，性能的缩放规律是什么？这是 2027 年最值得关注的研究方向之一。

---

## 推理与后训练：自蒸馏的蜜月期与幻灭

`[段落：Reasoning and Post-Training 部分]`

**核心观点**
2026 年的后训练研究经历了一个从“自蒸馏是持续学习的圣杯”到“没有任何技术能真正解决灾难性遗忘”的诚实回归。同期，Fine-tuning with Sampling 这类方法试图在 SFT 和 RL 之间找到一条中间路线，用更低的计算成本获得类似 RL 的效果。

**深度阐述**
后训练板块最有意思的叙事弧线来自**自蒸馏（self-distillation）** 的论文系列。年初，这批论文（大约在 1-2 月发布）被 AI 初创公司大规模宣传为“持续学习的数据飞轮已经到来”。Rehan 回忆了当时的氛围：

> "'This is a silver bullet for continual learning, like the data flywheel is here.' You know, if you're an AI product, you have customer data, you can use algorithms like this to consistently improve and be better than frontier models at serving your customer."
>
> “‘这是持续学习的灵丹妙药——数据飞轮已经启动！’如果你有一个 AI 产品，你拥有客户数据，你可以用这种算法持续改进，在服务你的客户方面超越前沿模型。”

技术思路本身非常优雅：如果你有一个基础模型和一个领域专家的示范数据（可以是用户反馈、奖励信号等），你可以让模型**自己引导自己**来学习这些专家示范，而无需完整的 RL 流程。这听起来很有吸引力——特别是因为它比 RL 便宜得多。

然而蜜月期很快就结束了。Rehan 坦诚地描述了这个转折：

> "The tricky thing with self-distillation in general is, there's really no silver bullet right now to continue learning. This idea that I can keep getting new user feedback and learn that well without forgetting what I've previously learned is just a really hard task. And anyone promising to do that right now is like there's probably some catch."
>
> “自蒸馏的难点在于，目前还没有真正的灵丹妙药可以让持续学习持续有效。‘我可以持续获得新的用户反馈并从中学习，而不忘记之前学过的东西’——这个想法本身就是极其困难的任务。任何现在承诺能做到这一点的人，很可能都有一些隐藏的问题。”

这个“catch”就是**灾难性遗忘**的经典困境。你可以让模型更好地学习新任务，但代价是忘记旧任务；或者学得少一点，忘得也少一点——在两者之间做权衡，没有免费的午餐。

Lino 从技术角度补充了几个关键的限制。首先，自蒸馏在**分布外泛化**方面表现不佳——你需要为每个任务训练专门的教师模型，而下游模型通常只对那 10 个专家任务表现良好，无法泛化到新的场景。其次，蒸馏本身的特性决定了它会**强制学习捷径**：教师模型给出答案后，学生模型就失去了探索其他可能路径的动力，容易陷入局部最优解。

真正有价值的地方在于：学术界并没有仅仅停留在“这是银弹”的炒作上，而是进行了诚实的自省。列表中的一篇论文 *The Limits of On-Policy Self-Distillation* 就明确地指出，当你在多个任务上连续训练时，这种方法并不能真正有效。这种“提出方法→检验局限性→推动更深入理解”的循环，恰恰是学术研究应该做的事情。

---

## Fine-tuning with Sampling：SFT 的复兴之路

`[段落：Fine-tuning with Sampling 讨论]`

**核心观点**
Fine-tuning with Sampling 这篇论文代表了一个重要的趋势转折：在 RL 主导后训练讨论两年之后，研究者开始重新审视 SFT 的潜力。通过巧妙的采样策略——让基础模型用自己的语言重写专家示范——可以在不进行 RL 的情况下获得类似 RL 的效果。

**深度阐述**
Rehan 将 *Fine-tuning with Sampling* 选为年度最爱论文，这一点尤其值得关注，因为它指向了一个更宏大的趋势：**预训练和 SFT 的回归**。

技术流程如下：你有一个基础模型和一个领域的专家解决方案（比如数学题的标准解）。传统做法有两种极端：一是直接对这个专家解做 SFT——这可能导致灾难性遗忘，因为你的模型被迫去拟合一个与其原始分布相差很远的分布；二是做完整的 RL——这需要大量失败的采样样本，计算成本高昂。

Fine-tuning with Sampling 走了一条中间路线：

1. 把专家解呈现给基础模型
2. 要求模型**用自己的语言重写**这个解
3. 使用蒙特卡洛方法从这个重写过程中采样生成大量训练轨迹
4. 在这些轨迹上进行 SFT

这种方法的关键在于：生成的训练数据**来自模型自身**，而不是直接来自外部专家分布。这大大缓解了分布偏移问题，同时避免了 RL 的高昂采样成本。

Rehan 强调，它最有趣的地方在于**它明确承认了自蒸馏方法中“偏置教师”的问题**，并试图给这种偏置分配适当的权重。这篇论文在发布几个月后，已经在学术界（特别是环境建模/智能体环境领域）引起了广泛关注。

**延伸思考**
一个值得关注的背景信号：嘉宾提到 OpenAI 最近发布了一张图，展示了他们的基础模型 perplexity（困惑度）随着时间的变化——在 2024-2025 年间几乎停滞不前，然后在 2026 年重新开始快速下降。这意味着**预训练领域的突破正在重新成为关注焦点**，而不仅仅是后训练。正如 Rehan 所说：“每个人之前都在关注 RL，而我现在看到了预训练侧的一次重大回归。”这对于整个 AI 领域的资源分配和学术研究方向都有重大影响。

---

## 推理与系统：用扩散降低推理成本的新联盟

`[段落：Inference and Systems 部分]`

**核心观点**
推理/系统领域正在经历一场有趣的交汇：扩散模型不再只是图像生成的工具，它开始被用来作为推测解码中的“草稿模型”（drafter），在保持质量的同时大幅降低推理延迟。同时，像 HawkEye 这样的研究表明，智能体现在第一次真正能够写出高质量的自定义 GPU 内核——这大大降低了进入系统领域的技术门槛。

**深度阐述**
推理与系统是一个“数学上最难”的领域——swyx 开玩笑说，每次去 NeurIPS 这些论文的展位都很稀疏，因为“你要么理解，要么不理解”。但与此同时，它又是一个商业价值极大的领域：推理神经云（inference neural clouds）正在成为巨大的产业。

本节最值得关注的 **HawkEye** 论文，Daniel 解释其价值：

> "Across different hardwares, if you take frontier models and give them examples of well-written kernels for those specific hardware, it writes pretty performant kernels itself across different hardware."
>
> “在不同的硬件上，如果你拿前沿模型，给它们展示针对那些特定硬件的优秀内核示例，它就能自己写出性能相当不错的内核。”

这个发现的有趣之处在于它体现了智能体能力的飞跃——**去年 NeurIPS 上，同一作者还在讨论为什么智能体写不出好内核**；八个月后，他的论文证明它们实际上可以。这背后的意义不仅在于工程效率的提升，更在于它**降低了社区进入系统优化领域的门槛**：现在你可以用智能体来逐步分析、优化你的推理栈，而不需要十年的 CUDA 经验。

**扩散模型与推测解码的联姻**
D-Flash 和 D-Spark 这两篇论文代表了另一条完全不同的技术路径。它们都使用了扩散模型作为推测解码中的草稿模型。推测解码的核心思想是：让一个小模型提出候选词，然后让大模型一次性验证多个候选词，从而加速生成。传统做法中，草稿模型通常是一个小型自回归模型。使用扩散模型做草稿模型则是一个灵光乍现的想法——**很明显，扩散模型的非自回归特性更适合并行生成多个候选**。

但 Lino 也坦诚地指出了现实中的复杂性：在批量服务（batch serving）中，草稿模型一次提出 100 个标记的行为并非免费——它需要与其他请求竞争计算资源。D-Flash 在处理这个动态调度问题上做了更多工作。更重要的是，这些系统论文背后的公司已经**开源了它们的完整推理平台**，将顶层研究直接转化成了可用的工具。

**社区驱动的推理创新**
一个值得关注的亮点是：在正式论文之外，社区（特别是 LocalLlama 的 Reddit 社区）正在推动大量推理引擎创新。嘉宾提到的 *Inkling 2* 模型完全不用 RoPE，这意味着你可以对代码库进行**预填充（pre-fill）**并缓存，从而让实际推理几乎瞬时完成。这种工作很少被写成论文，但对于实际推理速度的影响可能是巨大的。

---

## AlphaXiv 的进化：从论文阅读平台到 AI 研究基础设施

`[段落：AlphaXiv 平台功能讨论]`

**核心观点**
AlphaXiv 正在从论文阅读工具进化为研究基础设施：引入社交资料（类似论文版 LinkedIn）、自动生成的论文摘要视频、以及一个名为 Open Research 的自动研究 harness——让研究者可以使用自己选择的模型进行本地化的 AI 研究。

**深度阐述**
这个平台演进的展示是对话中最有想象力的部分之一。AlphaXiv 的最新功能包括：

**社交资料页**：用户可以“认领”（claim）自己的资料。这让读者能够在阅读论文时，直接查看作者是谁、他们的背景和所属机构。有趣的一个数据点是：Alex Zhang（RLM 作者）的平台粉丝数超过了 Demis Hassabis，达到 3.2K——这表明社区对某种特定角色的关注度正在变得更高。

**自动生成的论文摘要视频**：对于热门论文，平台会生成类似短片的两分钟讲解。Rehan 的评论相当诚实：“也许它们还没达到 3Blue1Brown 的质量，但正在接近。”这对于克服读者的“论文恐惧症”非常有帮助。

**Open Research**：这是 Daniel 主导的一个项目——一个研究专用的 agent harness。它解决了研究任务与编码任务之间的根本区别：

> "Research is a little different... it's super super long horizon... the context has to operate over, can grow a lot, and it's also really important for human researchers to understand what the agent is doing."
>
> “研究有些不同……它的时间跨度超长，需要处理的上下文会持续增长，而且人类研究者理解智能体在做什么这一点变得极其重要。”

这个工具的关键差异在于：在研究任务中，过程比结果更重要——你需要知道 agent 为什么做了某个决定，它探索了哪些路径，而不是只关心最终的输出。这与编码任务形成了鲜明对比，后者通常只关心最终的 Pull Request。

**The Society of AI Scientists**：他们最近发布的论文探究了**跨组织的 AI 智能体协作**如何被结构化——即来自不同机构的智能体如何共同解决开放式科学问题。这与“多智能体蜂群”的讨论形成了有趣的呼应：不仅是单个组织内部的智能体如何协作，而是不同组织之间如何共享和协调。

---

## 架构创新：循环 Transformer 的量化价值

`[段落：Architectures 部分]`

**核心观点**
架构创新不再是学术好奇心，而是直接影响训练成本、推理延迟和任务性能的实际工程决策。循环 Transformer（Loop Transformers）是今年的代表性研究方向——它们通过在预训练中降低训练成本、在推理中减少内存占用而展示出价值，但并没有一种架构能成为所有任务的“通用解决方案”。

**深度阐述**
Daniel 用了一个精妙的框架来解释循环 Transformer 的价值：

> "If the only metric I care about is trying to reduce perplexity on my pre-training dataset, you're probably better off not looping your transformer... But if I care more about reasoning, and maybe some of the memory benefits of having less parameters to hold in memory, then loop transformers start to make sense."
>
> “如果我唯一关心的指标是降低预训练数据集的困惑度，那么不循环你的 Transformer 可能更好——你有 N 层不同参数的层，表达力更强。但如果我更关心推理能力，以及更少参数在内存中的优势，那么循环 Transformer 就开始有意义了。”

这揭示了一个深层的本质：**不存在对一切任务都最优的架构**。架构应该被视作一种可以调节的“旋钮”，用来平衡不同任务需求之间的张力。今年的相关论文开始量化这种权衡——循环 N 次究竟比完全不循环能提供多少价值？这给实践者提供了一个可用的经验法则。

嘉宾还提到了其他值得注意的架构方向：

- **DeepSeek V4.1**：嘉宾们对它的评价相当激赏。Lino 认为这次更新被很多人低估了——“4.1”这个名字让人觉得只是小修小补，但实际上它带来了**根本性的架构变革**，包括因果编码器-解码器架构、KV 缓存压缩、以及 N-gram 机制的全面整合。Rehan 笑称：“人们当时说你应该叫它 DCV5。”这显示了 DeepSeek 在架构探索上的激进态度。
- **MHC**：另一个来自 DeepSeek 的架构实验
- **Mamba 3**：据说被某个 NeurIPS 评审拒绝，社区为此感到不满
- **Gated Delta Net**：在开放模型社区中获得大量关注

**延伸思考**
架构创新与开放模型之间存在深刻联系。当你有能力编写自定义推理引擎（如前文所述）时，你就可以自由地实验各种非标准架构，而不必受限于 Hugging Face 的 TGI 或其他主流推理框架的约束。这创造了一个良性循环：架构创新 → 自定义推理需求 → 推理引擎能力的扩展 → 更多架构创新。

---

## 可解释性：死鲑鱼审视的方法论危机

`[段落：Interpretability and Safety 部分]`

**核心观点**
可解释性领域在 2026 年进入了一个健康的内省阶段：Dead Salmon 论文用尖锐的类比指明了一个根本性问题——当前很多可解释性方法（特别是稀疏自编码器 SAE）可能在揭示任何模型都存在的“虚假可解释性”，而非真正有意义的机制。同时，Stealing Reasoning Traces 等论文展示了可解释性可以转化为实实在在的安全影响。

**深度阐述**
*Dead Salmon* 是 Lino 特别推崇的一篇论文，它的研究方法很有意思：

原版“死鲑鱼”实验来自功能性磁共振成像（fMRI）领域：研究人员把一条死鲑鱼放进 MRI 机器，给它展示各种视频片段，使用当时的主流分析技术——结果发现这条死鱼在“感受”情绪。这清楚地说明该方法在产生虚假的显著性信号。

Lino 解释了这篇论文如何将这一类比迁移到可解释性领域：

> "They take a BERT model, randomly initialize it, and then run sparse autoencoders on it and see that they actually get good results on sparse autoencoders—above random. But the model hasn't learned anything. It doesn't have opinions. It's just that your process has to work around the fact that there's a base interpretability that you can get out of models no matter what."
>
> “他们拿了一个 BERT 模型，随机初始化它，然后在上面运行稀疏自编码器——结果他们得到了不错的、超出随机的可解释性结果。但这个模型什么也没学到，它没有任何‘观点’。你的方法论被迫面对一个事实：无论模型如何，你都能从中获得某种‘基线可解释性’。”

这揭示了一个深层的认识论问题：当你重构一个随机模型的特征时，你的方法如果也能给出“有趣的”结构，那你所看到的这些结构究竟有多少是全自动的方法论的产物——而不是模型真正学到了什么的证据？这对于以 SAE 为核心的可解释性研究提出了严峻的挑战。

Daniel 接着指出了更深层的顾虑：可解释性领域的难题不仅仅是方法本身，还有一个生态系统的信任危机。每当可解释性工作发布时——无论是 Anthropic 的博客、Good Fire 的 100 页长文——都有大量利益相关者急于宣称“我们理解了模型”或“这些模型是安全的”。但每当这些声称受到检验时，总有研究者提出锋利的问题：**你能预测当你在操作某个特征时，模型行为会如何变化吗？** 这是对可解释性的最终检验——而现有的工具大多无法做到。

**Stealing Reasoning Traces** 则是可解释性与安全性的交叉点。这篇论文表明，当模型在长时间对话中缓存状态时，这些缓存中的推理内容可以被其他模型“解码”。这意味着攻击者可能窃取模型推理过程中的敏感信息（包括 API 密钥等）。在嘉宾们看来，这更像是一次对互联网基础架构的脆弱性的生动诊断，而不是一篇学术上的可解释性论文——但它之所以存在，正是因为我们一直在使用 SAE 和电路分析，而不是直接查看模型的**原生激活和通信**。

---

## 扩散与流模型：不只是图像生成

`[段落：Diffusion and Flow Models 部分]`

**核心观点**
扩散和流模型正在突破传统图像生成的领域边界，成为语言模型加速和生物/化学等科学应用中的重要工具。连续潜在（Continuous Latent）方法将扩散作为草稿模型置于自回归解码的边缘，这一思路与 D-Flash/D-Spark 形成呼应，展示了扩散在语言生成加速中的普适潜力。

**深度阐述**
为什么扩散和流模型值得一个单独的类别？Rehan 给出了一个超出生成图像的理由：在自然科学领域，很多问题的本质不适合自回归建模。比如预测分子的原子位置——这需要的是一种**并行地、全局地优化**的能力，而扩散模型天然适合这种任务。因此，研究扩散模型的人往往也对生物学、化学有浓厚兴趣。

在语言模型加速方面，*Continuous Latent* 是今年获得部分 spotlight 的论文之一，它的技术策略与 D-Flash、D-Spark 相似：将扩散模型置于推理流程的核心，作为草稿模型提出候选，然后在边缘使用自回归模型进行解码。虽然规模还很小（2B 参数模型），但多个独立团队同时发现这一策略有效，说明它可能具有某种普适性——**在自回归框架的边缘使用扩散来加速**，可能会成为趋势。

Lino 还特别推荐了 *Generative Model One-Shot*，他描述了它的创新思路：

> "Instead of training a model to turn noise into an image, you take a fixed image encoder... You encode your images into vector space, and then your model basically just learns what the distribution of your training images are, and then matches it... It's really cool because the vision they have is how can we make it so that image models are one step."
>
> “不再是训练一个模型把噪声转化为图像。你拿一个固定的图像编码器……将图像编码到向量空间中，然后你的模型只需要学习训练图像的分布，然后匹配它……他们真正有趣的地方在于：如何让图像模型只需要一步生成？”

这种将**传统扩散多步去噪过程和分类器引导**的复杂度全部前移到训练阶段、让推理时只需一步生成的方法，如果能够继续发展，将彻底改变图像生成的延迟和成本结构。它在概念上也与循环 Transformer 有相似之处：**把复杂度从推理搬到训练**，这正是 2026 年多个子领域的共同趋势。

**关于“Flow”命名的趣闻**：主持人承认自己过去只听说过“flow matching”，从未听过“flow models”这个说法。Rehan 说他和一位在领域内发表大量论文的作者咨询过，这位作者明确告诉他**“diffusion and flow models”是正确的叫法**。Lino 还指出，流方法的历史可以追溯到远早于扩散时代的 GAN 和 VAE 时代——Lilian Weng 在 2018 年就写过关于流生成网络的博客——甚至 Schmidhuber 的工作可以追溯到更早。这是一个很好的提醒：很多看似新鲜的方法论，其实有着深厚的历史血统。

---

## 机器人与世界模型：从演示数据到通用知识的范式转移

`[段落：Robotics and World Models 部分]`

**核心观点**
机器人研究正在经历类似语言模型领域的范式转移：从依赖任务特定的演示数据，转向利用通用模型中的内置世界知识。Pi 系列模型的最新版本（Pi 0.7）展示了这种转移的实际效益，而 Fast WAM 等工作则揭示了在训练中联合预测视频和动作如何自发地形成世界模型。

**深度阐述**
Lino 对机器人领域的观察非常精辟：

> "Back in 2023, we were doing world models. I guess we didn't have the name for it yet—where people were just using Transformers to generate video and at the same time do joint actions. And then they kind of became—2024-2025 was just a VLA sweep. Like you just take a language model that understands images and go be free. And you started to see some work around late '25 where people were thinking more about okay what if we go back to videos? How do we think about joint predictions that actually understand movement?"
>
> “2023 年我们在做世界模型——当时还没有这个名字——人们用 Transformer 生成视频并同时做联合动作。然后 2024-2025 年基本上就是 VLA（视觉-语言-动作）的天下：你拿一个理解图像的语言模型，然后放它自由。现在，在 25 年后期，我们看到一些工作开始重新思考——如果我们回到视频怎么样？我们该如何思考真正理解运动的联合预测？”

这是一个耐人寻味的研究轮回：从视频生成（2023）→ VLA 主导（2024-2025）→ 回归视频预测，但这次带着对动作理解的更深理解（2026 年后期）。Fast WAM 论文是这一轮回中的重要里程碑，它进行了关键的消融实验，指出不同的训练策略如何影响最终性能。

Lino 描述了 Fast WAM 的核心实验设计：

- **第一种方法**：每帧预测视频和动作，一帧一帧地交替进行。虽然这提供了最高的性能，但推理速度极慢（约 580ms）。
- **第二种方法**：一次性“幻觉”未来几秒的视频，然后基于完整视频预测动作。性能有所提升，但依然极慢。
- **第三种方法（Fast WAM 的突破）**：将视频和动作进行**联合泛化预测**——模型同时学习生成视频和动作，这两个任务在训练中不直接交互，但共享表示。这产生了极快的推理速度，同时保持了大部分性能。

关键是：没有视频共训练时，Fast WAM 在动作任务上的成功率只有约 10%——几乎等同于灾难。加入视频共训练后，成功率发生了质的飞跃。**为什么？** 因为视频预测迫使模型学习一个丰富的“世界模型”内部表示——它必须理解物理、空间关系、因果链条——而这些正是动作预测所需要的。这本质上是一种隐式的世界建模。

**延伸思考**
Pi 0.7 带来的冲击更加基本：它挑战了“你需要演示数据才能教机器人做新任务”的基本假设。如果模型本身足够通用，并且内建了足够的世界知识，那么它可能只需要极少的演示就能完成任务。这在语言模型领域已经得到验证（GPT-3 的少样本学习），现在正在向具身智能蔓延。

在开放性问题上，主持人还提到了 GPT Robotics 团队的一些传闻：他们发现一个通用模型在机器人任务上泛化得如此之好，以至于团队内部开始认真考虑**是否还需要专门的机器人模型团队**。虽然这只是一个传闻，但它的方向指向了一个更大的问题：当通用智能的能力足够强时，垂直化的机器人模型是否还必要？

---

## Open Research 与 AI 自动驾驶研究：AlphaXiv 的下一步

`[段落：结尾部分 - AlphaXiv 的未来方向]`

**核心观点**
AlphaXiv 的长期愿景不止于论文阅读平台。他们正在积极推进 AI 自动驾驶研究（automated research），试图让任何人——无论是否有正式的科研背景——都能使用自己选择的模型进行本地化的科学研究。

**深度阐述**
Daniel 解释了 Open Research 项目的起源：当他们使用现有的编码 harness（如 Codex、Claude）做研究时，发现**没有一个是真正适合研究任务的**。区别在于：编码任务有明确的完成标准（“PR 合并”），而研究任务的特点是超长的上下文、持续增长的中间状态、以及人需要能够理解 agent 的推理路径。

这个工具的设计重点在于：
1. **支持多种模型**：不绑定到任何特定的大实验室 API
2. **本地运行**：保持数据的隐私性和控制权
3. **可解释的研究过程**：清晰展示 agent 的探索轨迹
4. **跨组织协作**：Society of AI Scientists 的理念——如何让来自不同机构的 AI 智能体协作解决开放式科学问题

Lino 分享了一个自己的实践案例：他使用 Open Research 来优化 **JPEG XL 图像编码器的速度**，已经实现了 5-10% 的编码速度提升，并正在向上游提交 PR。这不是一个纯粹的学术演示，而是真正的工程贡献——而且它让人可以“感受到”自动研究的价值。

---

# 精华收获

## 最重要的洞察

1. **RL 的退潮与预训练的回归**：后训练研究在 RL 主导两年之后正在枯竭，而预训练领域的突破（OpenAI 的 perplexity 曲线重新下降）可能标志着一个新的转折点。关注预训练侧的突破性进展将是 2027 年的关键。

2. **不存在通用架构**：循环 Transformer、Mamba、Gated Delta Net、DeepSeek 架构实验——所有这些都指向同一个结论：架构选择取决于你优化什么指标。无法简化为“哪种架构最好”的单维比较。

3. **多智能体蜂群一定有下一步**：RLM 已经启发了 Prime Agent、Claude Code、Harvey 等前沿系统。2027 年将从抽象架构转向具体的规模问题：多少 agent 才够？如何协调？是否存在 Scaling Law？

4. **自蒸馏没有灵丹妙药**：持续学习的根本问题（灾难性遗忘）依然未解决。任何声称已经解决的企业都需要经过严格的检验。

5. **可解释性被“死鲑鱼”照进了现实**：大量 SAE 工作的过度解读存在方法论危机。真正的检验将是预测性——改变特征能否准确预测模型行为的变化？

6. **扩散模型正在侵入自回归的领地**：无论是以草稿模型身份加速解码，还是作为替代生成范式，扩散都在与推理效率深度绑定。

7. **机器人的未来藏在视频里**：Fast WAM 的消融研究表明，视频预测能让智能体自然地获得世界建模能力，而不需要显式建模。联合训练视频和动作可能是通往通用世界模型最直接的路径。

## 可行动的建议

- **对于工程师**：系统推理优化是进入 AI 的绝佳路径。用 HawkEye 展示的方法，智能体现在可以写出高质量的自定义内核。你的软件背景是优势，不是障碍。
- **对于创始人**：在持续学习上的任何声称都需要更加谨慎。将客户数据用于实时改进模型的“数据飞轮”故事——在技术上仍然是一个未解决的问题。
- **对于研究者**：论文的选择维度正在从“谁刷了更多基准”转向“谁提出了更聪明的框架”。在计算受限的条件下，关注架构创新和可解释的洞察力是更有前途的方向。
- **对于每个人**：不要被标题误导。DeepSeek V4.1 被称为“4.1”，但它经历了根本性的架构变革。同理，Dead Salmon 看似搞笑的名字背后，是对整个方法论的深刻审视。

## 改变认知的关键点

- **论文数量不是问题，过滤器才是**：AlphaXiv 的 Top 100 榜单证明，真正的价值不在于更多的论文，而在于可信的过滤机制。
- **学术研究正在从“刷榜”转向“洞察”**：当前沿模型横扫所有基准后，真正的学术贡献转向了理解为什么、如何以及何时，而不再是什么能得分最高。
- **研究的“可负担性”正在重塑研究生态**：RLM、Weights-based Programming、Dead Salmon——这些最有影响力的论文都不需要昂贵计算。范式改变不需要 GPU。

---

<!-- TLDR: 2026年AI研究从RL转向架构创新与预训练复兴，RLM与多智能体蜂群、自蒸馏的幻灭、死鲑鱼对可解释性的审视，构成今年最重要的范式转移。 -->
<!-- TAGS: AI研究趋势, NeurIPS 2026, AlphaXiv Top 100, 多智能体蜂群, RLM, 自蒸馏, 可解释性, 架构创新, 预训练复兴, 扩散模型加速 -->
<!-- RATING: 5 -->
