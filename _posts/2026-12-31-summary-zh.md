---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 22 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [NIST 发布面向后量子密码学的加密算法过渡时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [美国政府发布后量子密码学过渡联合声明](#item-tech-news-2) ⭐️ 8.0/10
3. [Ladybird 浏览器现已推出 Windows 阿尔法版](#item-tech-news-3) ⭐️ 8.0/10
4. [直观且可视的大语言模型工作原理指南](#item-tech-news-4) ⭐️ 7.0/10
5. [指纹识别深度在线者：终端仿真器的隐蔽辨识技术](#item-tech-news-5) ⭐️ 7.0/10
6. [摩尔线程发布首片国产 GPU 晶圆“庐山”，并推出十余款新品](#item-tech-news-6) ⭐️ 7.0/10
7. [英伟达推出 PhySpark 后训练方法，16B 世界模型物理预测追平 64B](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达资助的 AI 新云服务商面临市场风险](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 发布面向后量子密码学的加密算法过渡时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家标准与技术研究院（NIST）更新了加密算法过渡指南，设定了从传统加密算法向后量子密码学过渡的全新且更积极的时间表。根据规划，RSA 以及 P-384 及更大曲线的椭圆曲线密码学等量子脆弱公钥算法将在 2028 年 12 月 31 日之后被弃用，并计划在 2032 年 12 月 31 日之后全面禁止使用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 此前持续推进后量子密码学标准制定与过渡项目，旨在防范未来量子计算机对现有公钥密码体系构成的安全威胁。历史经验表明，从算法标准化到在信息系统中完全集成通常需要 10 到 20 年的时间。

**「社区讨论」** 评论者指出，此次更新引入了更为激进的过渡时间表，要求在较短期限内彻底转向后量子算法。部分用户对在快速变化的环境中提前数年设定严格期限的做法表示质疑，亦有观点猜测相关机构可能正准备在 1 月中旬发布更具体的说明。

<details><summary>参考链接</summary>
<ul>
<li>Cryptographic Algorithm Transition Timelines | CSRC</li>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Transition to Post-Quantum Cryptography Standards</li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#post-quantum`, `#standards`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [美国政府发布后量子密码学过渡联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国政府发布了关于后量子密码学过渡的更新联合声明，提供了针对特定算法类别和具体算法的明确指导意见。该声明细化了算法偏好，并对过渡要求赋予了更高的紧迫性。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 此前，美国国家安全局（NSA）等机构曾指导国家安全系统所有者向商业国家安全算法（CNSA）2.0 或过渡期内的 CNSA 1.0 迁移，并要求根据 NSA、NIST 及网络安全和基础设施安全局（CISA）的指导快速过渡椭圆曲线密码学。

**「影响」** 该声明给出了更具体的算法指引，预计将直接影响各组织在合规性审查、密码系统架构设计及 FIPS 加密要求应对方面的规划节奏。

**「社区讨论」** 社区成员指出，相比以往的公告，此次声明不仅是简单的重申，更包含了针对特定算法类别和具体算法的明确指导，并表现出更强烈的过渡紧迫感。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | CISA</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#cryptography`, `#compliance`, `#nsa`

---

<a id="item-tech-news-3"></a>
### [Ladybird 浏览器现已推出 Windows 阿尔法版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

<img src="https://ladybird.org/assets/img/logo-new.webp" alt="Ladybird 浏览器现已推出 Windows 阿尔法版" style="max-width:100%;height:auto;" />

完全独立的 Ladybird 浏览器引擎现已推出面向 Windows 系统的阿尔法（alpha）版本。该项目采用从零开始构建的非 Chromium 引擎，不依赖现有的主流浏览器内核，为 Windows 用户和开发者提供了一个全新的替代选择。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 最初作为 SerenityOS 操作系统的配套浏览器开发，随后独立为一个跨平台的通用网页浏览器项目，旨在打破由少数几家引擎主导的浏览器市场格局。

**「社区讨论」** 社区用户测试发现该版本启动内存占用较低且能随页面关闭快速释放，同时在性能和无外发请求的隐私表现上获得了积极评价。不过也有用户指出，其在运行高强度 Canvas 渲染或 WebAssembly 应用时仍落后于 Chrome，并且部分用户对未来是否能正常使用类似 uBlock Origin 的广告拦截插件表示关注。

**标签**: `#browsers`, `#software engineering`, `#open source`, `#windows`, `#web engines`

---

<a id="item-tech-news-4"></a>
### [直观且可视的大语言模型工作原理指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang 发布了一篇题为《大语言模型如何工作：直观与视觉指南》的文章，通过图文并茂的方式解释了大型语言模型的内部运作机制。该指南旨在帮助读者直观理解模型背后的核心概念，并引发了黑客新闻社区关于分词、推理模型以及模型底层原理的讨论。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 大语言模型基于深度学习架构，通过处理海量文本数据来预测下一个词或标记。理解这些模型的内部机制通常需要掌握分词、注意力机制以及神经网络的基础知识。

**「社区讨论」** 社区读者对文章的视觉呈现形式给予了高度评价，但也指出了部分局限性。有评论指出，文章主要介绍了模型的运行步骤，却缺乏对模型参数如何通过梯度下降进行学习的解释；另有讨论探讨了分词机制的细节以及推理模型对提示词技巧的影响。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#education`

---

<a id="item-tech-news-5"></a>
### [指纹识别深度在线者：终端仿真器的隐蔽辨识技术](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

<img src="https://static.media.ccc.de/media/congress/2026/3767-ff1a9559-8855-5db4-a1ea-d4742e2df11a_preview.jpg" alt="指纹识别深度在线者：终端仿真器的隐蔽辨识技术" style="max-width:100%;height:auto;" />

该会议演讲与社区讨论分析了如何通过转义序列和延迟指标对终端仿真器进行指纹识别。讨论展示了利用终端的自动响应特征以及精心构造的转义序列来识别客户端软件的方法，引发了对隐私侵入和自动检测可靠性的关注。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端仿真器通常通过转义序列（如光标位置报告）与应用程序进行交互，其响应特征和处理延迟在不同软件实现中存在差异，这为客户端环境辨识提供了潜在的技术途径。

**「社区讨论」** 评论者指出可以通过 Unicode 宽度测量或光标位置报告的自动响应延迟来唯一标识终端；同时也有观点认为依靠不确定启发式算法的自动检测可能构成隐私侵入，建议采用向用户呈现输出并由其手动确认的方式。

**标签**: `#terminal-emulators`, `#security`, `#privacy`, `#networking`

---

<a id="item-tech-news-6"></a>
### [摩尔线程发布首片国产 GPU 晶圆“庐山”，并推出十余款新品](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247974299&amp;idx=1&amp;sn=ff7b8d7dd3cbdc2882dbbf8fb8609901) ⭐️ 7.0/10

在 2026 年 12 月 30 日的 MUSA 开发者大会（MDC 2026）上，摩尔线程创始人兼 CEO 张建中展示了首片全国产 GPU 晶圆，并正式揭晓了历时三年联合数百家上下游合作伙伴打通全链条国产化的“庐山”工程。会上发布了新一代旗舰级 GPU S6000、智算服务器、C256 超节点以及十万卡级智算集群方案，其 S6000 的 AI 算力达到上一代的 3 倍，并支持最高 10 万亿参数大模型训练。此外，摩尔线程还推出了配备 96GB 显存的本地大模型消费级显卡等十余款新品，宣布 MUSA 生态开发者规模突破 100 万。

rss · 量子位 · 12月30日 08:33

**「背景介绍」** 随着前沿大模型参数规模向数万亿甚至十万亿级别演进，国内对大规模智能算力的需求急剧增长。此前，高性能 GPU 的芯片设计、PDK 工艺开发、晶圆制造、先进封装及集群组装等环节高度依赖全球供应链，自主可控的高性能算力基础设施成为行业面临的关键挑战。

**「影响与兼容性」** 京东等大客户已开始基于摩尔线程国产 GPU 部署万卡级集群，并计划在次年推进至十万卡规模，为国内大模型厂商开展大规模训练提供了全国产化的算力基础设施备选项。

**标签**: `#GPU`, `#Hardware`, `#Semiconductors`, `#China Tech`, `#AI Infrastructure`

---

<a id="item-tech-news-7"></a>
### [英伟达推出 PhySpark 后训练方法，16B 世界模型物理预测追平 64B](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652753303&amp;idx=3&amp;sn=5b38bd998cd96b80b7f1a36b55fbf227) ⭐️ 7.0/10

英伟达联合多所高校推出名为 PhySpark 的视频世界模型后训练方法，通过受控仿真实验让模型同时预测视频画面与三维运动状态。在 Physics-IQ 的固体力学子集测试中，采用该方法训练的 160 亿参数 Cosmos 3 Nano 模型，其预测性能追平了 640 亿参数的预训练版 Cosmos 3 Super 模型。此外，基于 Nano 训练的机器人策略在七项仿真任务中的平均成功率由 81.6%提升至 89.9%。

rss · 新智元 · 12月30日 06:19

**「背景介绍」** 传统的视频世界模型主要通过大规模实拍或通用仿真视频进行生成式训练，往往缺乏底层的物理规律约束，在处理复杂物体碰撞、运动轨迹等物理交互时容易产生违反常识的伪影。物理学中的“思想实验”通过设定理想化和受控的物理边界条件，为研究核心动力学规律提供了简洁有效的路径。

**「影响与兼容性」** 该研究表明通过引入三维运动状态和物理约束进行后训练，可以大幅提升较小规模世界模型的物理推理与预测能力，有助于降低高性能具身智能和机器人控制系统对超大规模模型的算力依赖。

**标签**: `#Artificial Intelligence`, `#Machine Learning`, `#World Models`, `#Solid Mechanics`, `#NVIDIA`

---

<a id="item-tech-news-8"></a>
### [英伟达资助的 AI 新云服务商面临市场风险](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) ⭐️ 7.0/10

<img src="https://platform.theverge.com/wp-content/uploads/sites/2/2026/11/STKS521_AI_BUBBLE_2.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200" alt="英伟达资助的 AI 新云服务商面临市场风险" style="max-width:100%;height:auto;" />

随着 2027 年的临近，大量购买英伟达芯片并向 AI 模型开发商出租算力的新云服务商（Neoclouds）正面临动荡的市场前景。根据 Pitchbook 数据显示，英伟达曾向 CoreWeave、Crusoe、Lambda、Nebius、Nscale、GMI Cloud、Volta 和 IREN 等多家新云公司提供资金支持。这些企业不仅采购英伟达芯片，还严重依赖英伟达的资本支持与深度绑定，例如英伟达曾作为 CoreWeave 的主要客户并在其首次公开募股（IPO）面临失败风险时出手拯救。

rss · The Verge AI · 12月30日 13:00

**「背景」** 在生成式人工智能浪潮爆发后，专注于大规模 GPU 算力租赁的新云服务商快速崛起，成为承接 AI 芯片需求和提供云端算力的重要力量。

**「影响」** 如果英伟达减少支持或这些新云服务商的融资及客户需求发生变化，高度依赖英伟达资本与订单的 AI 基础设施生态可能面临严重的财务脆弱性和市场调整压力。

**标签**: `#artificial intelligence`, `#hardware`, `#industry analysis`, `#cloud computing`

---
{% endraw %}
