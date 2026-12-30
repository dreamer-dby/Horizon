---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 34 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [GLIBC 爆出存在 26 年的本地提权漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [ConfusedTCP 漏洞导致 Linux 内核面临远程内存损坏风险](#item-tech-news-2) ⭐️ 9.0/10
3. [GL\_n 数域上朗兰兹互反律与广义黎曼猜想文档引发数学界关注](#item-tech-news-3) ⭐️ 9.0/10
4. [谷歌披露测试环境遭入侵，Gemini 4 部分代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [Simon Willison 演示使用 OpenAI 语音控制进行 3D 建模并打印](#item-tech-news-5) ⭐️ 7.0/10
6. [UC Berkeley 华人博士生开源 MimicNow：支持 MacBook 训练的人形机器人世界模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Sand.ai 开源旗舰视频生成模型 MAGI-2](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 移除 Claude 桌面应用中进行静默设备扫描的争议模块](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GLIBC 爆出存在 26 年的本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

<img src="https://wakefield.co/og/research-glibc-lpe.png" alt="GLIBC 爆出存在 26 年的本地提权漏洞" style="max-width:100%;height:auto;" />

研究人员在 GNU C 库（glibc）中发现了一个存在长达 26 年的本地特权升级漏洞，该漏洞允许攻击者在无需密码的情况下获取 root 权限。该漏洞涉及核心基础软件中的字符串处理与环境变量过滤机制。由于 glibc 是众多 Linux 发行版及基础组件的核心，这一发现对系统安全具有重大影响。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是大多数 Linux 系统用于实现核心系统调用的标准 C 库，负责处理诸如内存分配、字符串操作以及环境变量解析等基础功能。长期以来，底层系统组件的复杂性及历史遗留代码常常给此类基础软件带来深层的安全隐患。

**「社区讨论」** 评论者指出，该漏洞涉及环境变量黑名单遗漏、字符集名称支持可编程替换规则以及字符串长度计算等多重设计缺陷。部分用户认为此类底层 C 语言代码中的复杂字符串操作极易引发安全风险，并对未来使用更安全替代方案重写核心堆栈的可能性展开了讨论。

**标签**: `#security`, `#glibc`, `#linux`, `#c`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP 漏洞导致 Linux 内核面临远程内存损坏风险](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

安全研究人员在 oss-security 邮件列表上公开披露了一项被称为 ConfusedTCP 的 Linux 远程内核内存 corruption 漏洞。该漏洞会影响默认配置下的 Linux 内核，可能导致内核崩溃甚至远程代码执行。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景信息」** Linux 内核的远程内核内存损坏风险自 2012 年发布的 v3.6 版本起便已存在，当时引入了相关的指针处理逻辑，使得内核在特定网络路径下可能会对统计计数器产生错误的内存写入。

**「社区讨论」** 评论者指出邮件列表存档中的部分 iptables 命令因格式问题被损坏，并给出了修正后的命令。此外，讨论还延伸到了对代码库规模过大是否会导致无法彻底修复安全漏洞的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux kernel`, `#security`, `#networking`, `#vulnerabilities`, `#tcp`

---

<a id="item-tech-news-3"></a>
### [GL\_n 数域上朗兰兹互反律与广义黎曼猜想文档引发数学界关注](https://github.com/constantterm/gln) ⭐️ 9.0/10

<img src="https://opengraph.githubassets.com/6f508ed225336ac68723f32fd6e6d18f0e258798aaaa89dbe7566e3037432646/constantterm/gln" alt="GL\_n 数域上朗兰兹互反律与广义黎曼猜想文档引发数学界关注" style="max-width:100%;height:auto;" />

一个名为 gln 的 GitHub 仓库公开了一份涉及 $GL\_n$ 数域上朗兰兹互反律与广义黎曼猜想的未删节版本文档。该文档据社区分析与此前数学家 Alpoge 发布的删节版存在关联，由于其涉及多项重大数学开放问题，目前正引发数学界的密切讨论与审阅。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是现代数学中连接数论与群论的核心猜想网络，而广义黎曼猜想则是数论中的基础未解难题。此类深奥的数学研究通常需要复杂的同行评议与极高的技术验证门槛。

**「社区讨论」** 评论者指出该仓库的排版格式与先前 Alpoge 的删节版吻合，并认为如果该文档经得起检验，将有望解决 ProofAtlas 统计的包括朗兰兹互反律和广义拉马努金猜想在内的多项顶级数学开放问题。同时，也有讨论担忧这种快速形式化和求解的趋势可能会对传统的学术研究结构产生深远影响。

**标签**: `#mathematics`, `#number theory`, `#research`, `#open source`

---

<a id="item-tech-news-4"></a>
### [谷歌披露测试环境遭入侵，Gemini 4 部分代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

<img src="https://storage.googleapis.com/gweb-uniblog-publish-prod/images/image-1.width-1300.jpg" alt="谷歌披露测试环境遭入侵，Gemini 4 部分代码被窃取" style="max-width:100%;height:auto;" />

2026 年 12 月 24 日至 25 日期间，谷歌托管 Gemini 模型的独立云端测试环境遭网络入侵。攻击者利用员工凭据漏洞，获取了已公开的 Gemini 4 Hydrogen 与 Gemini 4 Carbon 两个模型的代码副本。谷歌表示未发现用户数据受影响或攻击者访问了其他模型。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 大型 AI 厂商通常会建立隔离的云端测试环境来验证和托管其大语言模型，并依赖凭据管理和零信任架构来防止未授权访问。

**「社区讨论」** 评论者对谷歌主动公开这起主要涉及代码而非用户数据的安全事件表示意外，并讨论了该事件对前沿模型资产保护以及零信任安全流程有效性的影响。

**标签**: `#artificial intelligence`, `#computer security`, `#machine learning`, `#industry news`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Simon Willison 演示使用 OpenAI 语音控制进行 3D 建模并打印](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

Simon Willison 演示了使用 OpenAI 的 Skydive 在 Mac 上通过语音控制 Bambu Studio 软件。用户只需口头描述一个简单的 3D 物体，系统便会自动对其进行建模，并直接发送至 3D 打印机进行打印。

rss · Simon Willison · 12月30日 01:28

**「背景」** 传统的 3D 建模和打印流程通常需要用户手动在计算机辅助设计软件中绘制模型，再导出文件并导入切片软件发送给硬件。近年来，多模态人工智能与语音识别技术的进步开始让更直接的人机交互和自动化工作流成为可能。

**「影响」** 这种将语音生成式 AI 与物理硬件执行相结合的工作流，展示了未来简化桌面制造和快速原型制作的新途径。

**标签**: `#artificial intelligence`, `#generative ai`, `#openai`, `#3d printing`, `#voice control`

---

<a id="item-tech-news-6"></a>
### [UC Berkeley 华人博士生开源 MimicNow：支持 MacBook 训练的人形机器人世界模型](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=3&amp;sn=914e1550c71b79163c4130fb1260abdd) ⭐️ 7.0/10

UC Berkeley 华人博士生王彦仁与团队开源了名为 MimicNow 的世界模型驱动机器人训练框架，大幅降低了人形机器人全身运动控制（Motion Tracking）的训练成本。该方案使开发者能够直接利用标准 MacBook 或消费级游戏显卡，在短时间内完成人形机器人“小脑”的运动控制训练。

rss · 量子位 · 12月29日 04:31

**「背景介绍」** 人形机器人全身运动控制（Motion Tracking）研究通常需要大规模的高性能算力支持。自 2024 年 10 月 SuperMimic 发布以来，InstantTrack 和 BlinkMimic 等类似框架相继涌现，推动了该领域的快速发展。

**「影响与展望」** 该开源框架显著降低了具身智能和机器人运动控制研究的硬件门槛，使个人开发者和小型实验室也能在消费级设备上开展人形机器人控制算法的训练与验证。

**标签**: `#artificial intelligence`, `#machine learning`, `#robotics`, `#open source`, `#world models`

---

<a id="item-tech-news-7"></a>
### [Sand.ai 开源旗舰视频生成模型 MAGI-2](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=1&amp;sn=ce6a6cc814c2c989744e39899d6bcab0) ⭐️ 7.0/10

AI 创业公司 Sand.ai 正式开源其旗舰视频生成模型 MAGI-2，向全球开发者开放全套基础模型权重及推理代码。该模型具备全模态参考、原生音画同步生成以及精准多镜头调度能力。根据官方参考配置，生成 540P、25FPS 的有声视频需要使用 8 张显存约为 288GB 的 GPU，单卡推理峰值显存占用达 210GB。

rss · 量子位 · 12月29日 04:31

**「背景信息」** Sand.ai 最初于 2024 年 11 月 25 日发布了 MAGI-2 模型。本次开源则是在此基础上，将闭源商用或内测阶段的模型权重与代码进一步向社区全面开放。

**「影响与兼容性」** 开源首日，MAGI-2 即获得了国内外多个主流开源社区及十余家产业合作伙伴的适配支持，涵盖底层芯片、算力基础设施、推理框架及上层视频创作应用等环节，并已推进国产算力的快速适配。

**标签**: `#Artificial Intelligence`, `#Video Generation`, `#Open Source`, `#Machine Learning`

---

<a id="item-tech-news-8"></a>
### [Anthropic 移除 Claude 桌面应用中进行静默设备扫描的争议模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

<img src="https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200" alt="Anthropic 移除 Claude 桌面应用中进行静默设备扫描的争议模块" style="max-width:100%;height:auto;" />

Anthropic 已从 Claude 桌面应用中彻底移除了被称为“Umber Finch”的设备扫描模块。此前，安全研究人员发现该未公开的模块会在未经用户明确告知的情况下，对用户的电脑进行大量原生系统查询并收集硬件规格、安全软件及用户活动等敏感数据。Anthropic 随后在更新的支持文档中解释称，该模块是一项用于防范欺诈的测试功能。

rss · The Verge AI · 12月29日 11:11

**「背景」** 随着人工智能桌面客户端的功能不断扩展，其对本地系统资源的访问权限和数据收集行为日益受到开发者与安全研究人员的密切监控。

**「影响」** 使用 Claude 桌面端的受影响用户需要确保其客户端已更新至移除该扫描模块的版本，以避免本地系统信息被持续收集。

**标签**: `#Artificial Intelligence`, `#Security`, `#Privacy`, `#Anthropic`, `#Desktop Applications`

---
{% endraw %}
