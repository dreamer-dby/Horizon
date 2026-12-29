---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 23 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：包含大量安全修复并迈向后量子密码学](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux 手册页项目因缺乏资金停止维护](#item-tech-news-2) ⭐️ 9.0/10
3. [Ansible 官方社区注册表 Ansible Galaxy 遭重大安全漏洞入侵](#item-tech-news-3) ⭐️ 8.0/10
4. [使用 Three.js 实现的黏土动画模拟项目](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 对开源 MoE 扩散模型 MAGI-2 的首日支持解析](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：包含大量安全修复并迈向后量子密码学](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 版本现已发布，在 openssh-10.6 发布后的 2.5 个月内包含了大量错误修复和安全更新，其提交的代码量超过了整个 2025 年的总和。该版本标志着 OpenSSH 项目针对经典密码学（特别是有限域密码学和 256 位素数字段的椭圆曲线密码学）日益增长的不确定性，迈出了应对后量子密码学挑战的第一步。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是连接和管理远程服务器最广泛使用的安全外壳协议开源实现。随着量子计算的发展，传统公钥密码算法面临着未来被破解的潜在威胁，促使基础设施项目开始着手引入后量子密码学支持。

**「社区讨论」** 社区讨论主要集中在版本更新所包含的大规模修复上，并对项目开始应对后量子密码学挑战表示关注。同时，有评论者对在该层移除压缩机制表示赞赏，认为这改善了职责分离并降低了潜在的安全风险。

**标签**: `#OpenSSH`, `#Security`, `#Cryptography`, `#Networking`, `#Software Engineering`

---

<a id="item-tech-news-2"></a>
### [Linux 手册页项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

由于缺乏资金支持，Linux 手册页（man-pages）项目宣布不再继续维护。这一变化意味着这一核心操作系统文档项目失去了持续更新的保障，引发了开源基础设施可持续性方面的广泛担忧。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux 手册页项目长期以来为开发者和系统管理员提供操作系统及 C 库函数的权威参考文档，是类 Unix 系统中不可或缺的基础设施。

**「影响」** 随着该项目的停更，未来 Linux 内核与底层库更新时的官方文档同步将面临中断风险，开发人员在查阅系统接口说明时可能遭遇信息滞后。

**「社区讨论」** 社区评论对这一消息表示痛惜，并回顾了该项目历史上由维护者（如 Michael Kerrisk）长期辛勤耕耘所奠定的极高文档质量。部分评论员还探讨了当前技术环境下文档编写岗位的生存现状以及人工智能工具在文档生成中的局限性。

**标签**: `#Linux`, `#Open Source`, `#Operating Systems`, `#Documentation`

---

<a id="item-tech-news-3"></a>
### [Ansible 官方社区注册表 Ansible Galaxy 遭重大安全漏洞入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

<img src="https://www.datocms-assets.com/235501/1798470377-lava-blog-brand_gemini-3-nano-banana-pro-2026-12-28_15-06-06.png?w=1200&h=630&fit=crop&auto=format" alt="Ansible 官方社区注册表 Ansible Galaxy 遭重大安全漏洞入侵" style="max-width:100%;height:auto;" />

Ansible 官方组件注册表 Ansible Galaxy 的生产基础设施遭到严重安全妥协，任何自 12 月 7 日攻击发生以来直接或通过镜像、缓存下载过集合（collections）的组织都面临供应链风险。研究人员披露，此次攻击利用了零日漏洞，导致官方平台受损并引发长时间宕机，社区正紧急开展事件响应和完整性验证。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是一个供开发者和运维人员分享 Ansible 自动化角色与集合的免费官方社区平台。安全研究团队于 2026 年 12 月 26 日发现该平台的生产基础设施遭零日漏洞攻击而沦陷，随后社区领导层启动了应急响应程序。

**「影响」** 受影响的组织和开发者必须立即检查并验证自 12 月 7 日以来在系统上安装的所有集合与角色的完整性，以防范潜在的恶意代码投递。

**「社区讨论」** 评论者指出当前各类包管理器和官方代码仓库正面临极高的供应链安全风险，并有用户在 Ansible 论坛分享了如何排查系统上已安装集合及安装来源的方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ansible`, `#devops`, `#supply-chain`

---

<a id="item-tech-news-4"></a>
### [使用 Three.js 实现的黏土动画模拟项目](https://github.com/fournarin/claymation) ⭐️ 7.0/10

<img src="https://repository-images.githubusercontent.com/1492355998/c19f4932-8d42-43ad-aeaa-0de4e45ad043" alt="使用 Three.js 实现的黏土动画模拟项目" style="max-width:100%;height:auto;" />

Claymation with Three.js 是一个开源项目，利用 Three.js 在 Web 端实现了令人愉悦的定格黏土动画模拟效果。该项目通过数字界面重现了黏土动画的视觉风格，为用户带来独特的创作体验。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Three.js 是一个基于 JavaScript 的流行 3D 图形库，开发者能够借助它在网页浏览器中轻松创建和显示复杂的图形与动画。

**「社区讨论」** 社区用户对该项目给予了高度评价，称赞其黏土绘制界面的用户体验非常出色且充满乐趣。不过也有评论指出，由于缺乏人类手工制作时产生的材料差异，动画效果虽然呈现出黏土风格，但整体显得过于完美而带有一丝机械感。

**标签**: `#Three.js`, `#Computer Graphics`, `#Open Source`, `#Web Development`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 对开源 MoE 扩散模型 MAGI-2 的首日支持解析](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

<img src="https://vllm.ai/blog-assets/figures/2026-12-29-magi2-day0/expert-placement.png" alt="vLLM-Omni 对开源 MoE 扩散模型 MAGI-2 的首日支持解析" style="max-width:100%;height:auto;" />

rss · vLLM Blog · 12月29日 00:00

**「背景」** 为了实现视频与立体声音频的联合生成，Sand.ai 推出了包含 482B 参数的超大规模混合专家扩散模型 MAGI-2。由于该模型体量庞大且结构复杂，传统的推理框架在内存开销和专家路由上面临严峻挑战，亟需专门针对大规模 MoE 架构的 Day-0 推理优化方案。

**「方案」** vLLM-Omni 团队通过专家分片与 Ulysses 全对全（all-to-all）通信策略，将多头潜空间 MoE 的计算开销均摊到多张 GPU 上。通过集成 FlashInfer 路由，并引入 MXFP8 与 NVFP4 等低精度量化方案，峰值 GPU 内存显著下降，且生成时间保持稳定。此外，针对庞大的注意力计算开销，作者介绍了 Sol-Attn 注意力优化机制以及通过分布式层级卸载（DLO）重叠权重传输与计算的策略。多项基准测试表明，优化后的构建版本在多卡环境下大幅缩短了推理延迟，同时确保了输出结果的准确性。

**「启示」** 该工程实践表明，通过低精度量化、通信优化与分布式并行技术的有机结合，可以在不显著牺牲生成质量的前提下，成功支撑超大规模 MoE 扩散模型的高效推理。这为未来在有限硬件资源上部署复杂的生成式多模态模型提供了重要的架构参考。

**标签**: `#distributed-systems`, `#mixture-of-experts`, `#gpu-optimization`, `#diffusion-models`, `#inference-engine`

---
{% endraw %}
