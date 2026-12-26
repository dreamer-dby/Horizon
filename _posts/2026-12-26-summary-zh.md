---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 20 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM 发布 v0.36.0 版本，带来广泛的模型与硬件优化](#item-tech-news-1) ⭐️ 9.0/10
2. [《Grug 脑开发者》：反思软件复杂性与推崇极简主义的讽刺性散文](#item-tech-news-2) ⭐️ 7.0/10
3. [NixOS 论坛讨论伪装成更新服务的发现后门事件](#item-tech-news-3) ⭐️ 7.0/10
4. [六所高校联合修复 PyTorch 长期存在的 KL 散度计算错误漏洞](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM 发布 v0.36.0 版本，带来广泛的模型与硬件优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 9.0/10

<img src="https://opengraph.githubassets.com/d20496694cb96e47b6e0a822852b09fa1d47f3b0672d7f43bcbf58cfb34bdc63/vllm-project/vllm/releases/tag/v0.36.0" alt="vLLM 发布 v0.36.0 版本，带来广泛的模型与硬件优化" style="max-width:100%;height:auto;" />

vLLM 项目于 2026 年 12 月 25 日发布 v0.36.0 版本，该版本包含来自 427 位贡献者的 1,055 次提交。新版本扩展了对多种新模型与多模态架构的支持（如 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 等），并在 NVIDIA、AMD ROCm 和 Intel XPU 硬件上实现了注意力机制、KV 缓存及推理性能的深度优化。同时，该版本升级了 Rust 前端与 API 功能，并调整了 Python 轮子包（wheel）与 Docker 镜像的分发支持。

github · khluu · 12月25日 10:21

**「背景介绍」** vLLM 是一个开源的高吞吐量、低延迟大语言模型（LLM）推理与服务引擎，广泛用于生产环境中的大模型部署。其核心通过 PagedAttention 等技术优化显存管理并提升并发吞吐能力。

**标签**: `#vllm`, `#artificial intelligence`, `#machine learning`, `#open source`, `#performance optimization`

---

<a id="item-tech-news-2"></a>
### [《Grug 脑开发者》：反思软件复杂性与推崇极简主义的讽刺性散文](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug 脑开发者》是一篇于 2022 年发布并广受关注的讽刺性软件工程散文，其核心观点是警示不必要复杂性的危害，并极力倡导软件开发中的极端简单性。文章采用幽默的类原始人视角，剖析了过度设计对可维护性造成的负面影响，在开发者群体中引发了强烈共鸣。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 在现代软件工程中，随着技术栈和分布式系统的日益庞大，代码库往往会陷入过度抽象与架构膨胀的困境，这促使了对轻量、可维护和简单设计的反思。此类开发者文化作品旨在用直白戏谑的方式直面行业痛点，对抗长期困扰团队的维护难题。

**「社区讨论」** 社区读者普遍对该文推崇备至，评论者指出程序员应当优先考虑未来维护者的处境，尽量编写简单显式且易于调试的代码。不过，也有评论者指出，实际中的乱七八糟代码往往是因为缺乏足够的抽象和架构，反而源于过多简单增量修改的盲目堆砌。

**标签**: `#software engineering`, `#developer culture`, `#code quality`, `#complexity management`

---

<a id="item-tech-news-3"></a>
### [NixOS 论坛讨论伪装成更新服务的发现后门事件](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

<img src="https://discourse.nixos.org/uploads/default/original/3X/a/5/a5e0d7873e3d34aecf874c577c91a1c06490f436.svg" alt="NixOS 论坛讨论伪装成更新服务的发现后门事件" style="max-width:100%;height:auto;" />

NixOS 官方论坛上的一则用户讨论引发了对系统安全的关注，该用户在笔记本电脑上发现了一个伪装成“nix-update”服务的后门程序。此次讨论聚焦于现代软件安装习惯与潜在的供应链风险，引发了社区对自执行脚本和第三方软件安全性的审视。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 是一个基于 Nix 包管理器的 Linux 发行版，主打可重现的声明式配置和高度的系统隔离性。

**「社区讨论」** 社区成员指出，该后门可能源于运行不可信的安装脚本或第三方软件包，其本质并非 NixOS 系统本身存在漏洞，而是突显了在 Linux 系统中随意执行未知脚本的安全隐患。

**标签**: `#security`, `#nixos`, `#supply-chain`, `#linux`, `#malware`

---

<a id="item-tech-news-4"></a>
### [六所高校联合修复 PyTorch 长期存在的 KL 散度计算错误漏洞](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2) ⭐️ 7.0/10

来自耶鲁大学、牛津大学、剑桥大学、复旦大学、维克森林大学和香港城市大学（东莞校区）的研究团队发现，PyTorch 在计算 KL 散度时存在严重数值错误，当两个分布接近时不仅会出现数学上不可能的负数值，还会在数值、梯度及梯度符号上大面积出错。研究人员通过高精度参考值对 850 万组输入进行了系统测量，修复了 PyTorch 两个 KL 接口中的全部实现缺陷。修复后的代码目前已开源，相关问题已向 PyTorch 官方提交 issue。

rss · 量子位 · 12月25日 03:06

**「背景」** KL 散度（Kullback-Leibler divergence）在数学上用于衡量两个概率分布的差异，其值恒大于或等于零。此前用户在 PyTorch 中遇到计算结果为负数的情况时，通常被归咎为浮点误差并建议直接截断到 0。

**「影响」** 由于该问题广泛存在于知识蒸馏、强化学习人类反馈（RLHF）和模型量化等常需处理相近分布的场景中，修复该实现错误有助于避免模型训练过程中受到错误梯度和数值偏差的负面影响。

**标签**: `#PyTorch`, `#Machine Learning`, `#Bug Fix`, `#Deep Learning`

---
{% endraw %}
