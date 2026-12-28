---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 22 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 推送数学手稿，宣称攻克完整强 BSD 猜想](#item-tech-news-1) ⭐️ 9.0/10
2. [Asahi Linux 发布 Linux 7.4 进展报告](#item-tech-news-2) ⭐️ 8.0/10
3. [JSON Huang：在 GPU 上解析 JSON 的并行算法](#item-tech-news-3) ⭐️ 8.0/10
4. [SHA-512 遭碰撞攻击研究进展](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1% 跃升至 6-9%](#item-tech-news-5) ⭐️ 7.0/10
6. [阿明·罗纳彻探讨智能体工程对开源与软件开发的影响](#item-tech-news-6) ⭐️ 7.0/10
7. [南洋理工等团队联合发布具身智能跨层上下文接口研究](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 推送数学手稿，宣称攻克完整强 BSD 猜想](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652752812&amp;idx=1&amp;sn=e4b4baf8d4f0c992883bf64cbeb24fdd) ⭐️ 9.0/10

OpenAI 向 GitHub 推送了 6 篇数学手稿，宣布攻克七大千禧难题之一的完整强 Birch 和 Swinnerton-Dyer（BSD）猜想。这组手稿不仅填补了弱版 BSD 中首项系数 c 的空白，还将结论从一维椭圆曲线推广至任意数域上的高维阿贝尔簇，并引入了四部曲《合成算术上同调》作为新工具。截至目前，这批圣诞入库的强版手稿在审核栏仍标着“未核查”，其形式化题面与克雷原题是否完全一致仍需人类数学家裁决。

rss · 新智元 · 12月27日 12:59

**「背景信息」** BSD 猜想是数论中的核心未解问题，关乎椭圆曲线及阿贝尔簇上有理点群的秩与 L 函数在特定点的行为。此前在 12 月 19 日，OpenAI 的相关论文曾证出弱版 BSD 猜想中关于秩 r 与沙群有限性的结论，但关键的首项系数 c 尚未解决。

**标签**: `#artificial intelligence`, `#mathematics`, `#openai`, `#research breakthrough`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 发布 Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

<img src="https://asahilinux.org/img/AsahiLinux_logomark_256px.png" alt="Asahi Linux 发布 Linux 7.4 进展报告" style="max-width:100%;height:auto;" />

Asahi Linux 项目发布了 Linux 7.4 进展报告，详细介绍了将 Linux 移植到苹果芯片硬件过程中的技术成果与上游内核贡献。报告包含了对苹果硬件的深度解析，展示了开发团队在逆向工程和驱动适配方面的持续进展。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景介绍」** Asahi Linux 长期致力于通过逆向工程为苹果芯片（Apple Silicon）Mac 设备提供原生 Linux 支持，并持续向 Linux 内核社区提交驱动与架构补丁。

**「社区讨论」** 社区读者对报告中极其详尽的苹果硬件分析（如触控板与 Taptic Engine 的工作原理）表示赞赏，认为其技术深度极高。同时，也有用户讨论了日常使用的功能支持现状及未来的硬件兼容预期。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Hardware Reverse Engineering`, `#Operating Systems`, `#Open Source`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：在 GPU 上解析 JSON 的并行算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

开发者发布了名为“JSON Huang”的技术深度解析，介绍了一种利用 GPU 并行计算技术解析 JSON 的算法。该方法结合了并行计算中的前缀和（prefix sum）与状态机设计，旨在实现高效的 GPU 端数据处理。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统的 JSON 解析通常在 CPU 上串行或通过 SIMD 指令进行，而将复杂的文本解析任务迁移到 GPU 则需要依赖并行扫描和状态机转换等底层并行算法支持。

**「影响」** 该算法及配套的开源项目“pleasant”为需要处理海量结构化数据的开发者提供了新的硬件加速思路，但对于小文件而言，GPU 传输与调度开销可能会抵消其并行性能优势。

**「社区讨论」** 社区成员认为该文章对并行计算中前缀和的解释非常清晰，但也有评论指出，在未计入数据传输开销的情况下，很难评估其在大文件或批量处理之外的实际收益。

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#hardware acceleration`, `#performance optimization`

---

<a id="item-tech-news-4"></a>
### [SHA-512 遭碰撞攻击研究进展](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

<img src="https://eprint.iacr.org/img/iacrlogo.png" alt="SHA-512 遭碰撞攻击研究进展" style="max-width:100%;height:auto;" />

近期发布的一项学术研究详细阐述了针对简化轮次 SHA-512 的加速碰撞攻击。尽管该研究展示了密码分析学在推进对 SHA-2 家族理解方面的显著进展，但完整的 80 步完整算法目前依然未被攻破。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 属于 SHA-2 密码散列函数家族，标准算法包含 80 个步骤（或称轮次）。密码学研究人员通常通过分析较少轮次的简化版本来评估其安全边界和抗碰撞能力。

**「社区讨论」** 评论区讨论指出，虽然目前的碰撞攻击已推进至 38 步且计算成本大幅下降，但由于 SHA-512 共有 80 步，该研究距离威胁完整的实际应用尚远。部分评论者认为，SHA-2 发布 25 年来表现出了极强的鲁棒性，相比早期如 MD5 和 SHA-1 的迅速沦陷，其安全性依然稳固。

**标签**: `#cryptography`, `#security`, `#sha-512`, `#research`

---

<a id="item-tech-news-5"></a>
### [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1% 跃升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

<img src="https://epoch.ai/assets/images/data-insights/nvidia-euv-capacity-share/t-nvidia-euv-capacity-share.png" alt="英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1% 跃升至 6-9%" style="max-width:100%;height:auto;" />

根据 Epoch.ai 的数据洞察，英伟达占全球极端紫外（EUV）光刻机产能的份额已从 2023 年的 1% 上升至 6-9%。这一增长突显了当前人工智能热潮中巨大的硬件规模以及供应链的高度集中。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极端紫外（EUV）光刻技术是制造最先进半导体芯片（包括高性能 AI GPU 和高带宽内存）必不可少的制造工艺。

**「社区讨论」** 评论者指出，高带宽内存（HBM）占了 EUV 产能的很大一部分，这使 AI 硬件供应链呈现出高度集中的不对称性。此外，社区还讨论了全球半导体供应链对荷兰一家关键设备制造商的依赖问题。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#supply chain`

---

<a id="item-tech-news-6"></a>
### [阿明·罗纳彻探讨智能体工程对开源与软件开发的影响](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 分享了 Armin Ronacher 的年终回顾文章，探讨了智能体工程（agentic engineering）的现状以及人工智能对软件开发生态系统和开源社区带来的深远结构性影响。Ronacher 指出，尽管开源社区赢得了自由软件的斗争，但大语言模型正在催生一个封闭生态的大环境，少数企业在利用公开数据后筑起高墙。他呼吁那些选择回避这一新技术的资深开发者重新加入讨论，共同应对即将到来的劳动力重组和道德挑战。

rss · Simon Willison · 12月27日 11:54

**「背景」** 随着大语言模型和基于 LLM 的编程智能体在软件开发中的广泛应用，开发者社区正面临着开源许可模式转变以及传统开发范式受到冲击的问题。

**标签**: `#artificial intelligence`, `#software engineering`, `#open source`, `#agentic engineering`, `#industry trends`

---

<a id="item-tech-news-7"></a>
### [南洋理工等团队联合发布具身智能跨层上下文接口研究](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652752644&amp;idx=3&amp;sn=384cef0e22fdaf922cec98e57aa8d904) ⭐️ 7.0/10

南洋理工大学 S-Lab、华盛顿大学和新加坡国立大学的研究团队针对具身智能中的双系统协作架构，对高层规划器（System 2）与底层视觉语言动作模型（VLA）执行器之间的跨层上下文接口开展了系统受控实验。研究人员在 LIBERO、RoboMME、RoboCasa365 和 LIBERO-Mem 四个基准上，跨π0.5、GR00T N1.6、Hy-VLA、X-VLA、OpenVLA-OFT 和 NEO-VLA 等六个模型家族进行了测试，累计训练并评估了 453 个策略。研究旨在弄清当机器人大脑通过文本接口调用 VLA 时应传递何种上下文及如何处理相关训练问题。

rss · 新智元 · 12月27日 07:00

**「背景」** 快慢双系统是具身智能的主流架构之一，由担任机器人大脑的高层模型配合运行时框架负责场景理解与任务拆解，底层执行器则负责高频连续控制。随着 Robot-Use Agent（RUA）范式的走热，预训练好的 VLA 和世界动作模型未来极有可能成为 RUA 按需调用的执行接口，因此明确跨层接口的性质变得至关重要。

**标签**: `#Artificial Intelligence`, `#Robotics`, `#Embodied AI`, `#Vision-Language-Action`

---
{% endraw %}
