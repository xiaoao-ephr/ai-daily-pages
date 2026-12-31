---
layout: brief
title: "AI 前沿简报 · 2026-12-31"
date: 2026-12-31
lang: zh
---

{% raw %}
## 今日精选

### [1. Firstwork 发布一线招聘核验调查](https://www.onrec.com/news/talent-acquisition/frontline-hiring-fraud-often-surfaces-after-workers-start-firstwork-finds) · 产品动态 · Onrec · 12/30

据 Firstwork 介绍，其对美英 935 名一线招聘与管理决策者的调查发现，52%的雇主在人员上岗后才发现招聘欺诈，60%在招聘旺季至少削减了一道核验。

**对我的启发** 把一次性事前核验改为申请时识别重复账户等异常关联，并设置上岗后的持续复核与旺季不可跳过的关键核验。

### [2. LiteRT-LM 新增 Qwen4 与 ARM64 支持](https://github.com/google-ai-edge/LiteRT-LM) · 小模型、端侧与本地 AI · GitHub · 12/31 · 7,316 Star · 建库 625 天

LiteRT-LM v0.21.0 新增 Qwen4（含视觉/视频）与 EmbeddingGemma 支持，并提供 Windows ARM64 构建；未附实测数据。

**对我的启发** 试用 LiteRT-LM 的 EmbeddingGemma 本地嵌入检索，用标注样本核对 Top-1 命中率。

### [3. JadeAI：试用模拟面试与简历解析](https://github.com/LingyiChen-AI/JadeAI) · AI 招聘 · GitHub · 12/28 · 2,068 Star · 建库 323 天

把 PDF/图片简历解析、JD 匹配与 ATS 评分作为初筛前试用；README 自述支持这些功能，但未给准确率验证。

**对我的启发** 在初筛前加 ATS 评分人工复核，用同一批简历和 JD 测评分一致性与排序稳定性。

### [4. MiniCPM-o 5.5 iPad 本地全双工](https://www.ifanr.com/1705424?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) · 小模型、端侧与本地 AI · 爱范儿 · 12/30

面壁智能开源 MiniCPM-o 5.5，35B 总参数、3B 激活，文章称可在 iPad 本地全双工看听说并调用工具。

**对我的启发** 先在本机试用全双工视频看护，指定目标出现即提醒，再用回放视频对照人工标注统计漏报。

### [5. FEVER 证据检索的融合重排与候选上限评估](https://arxiv.org/abs/2612.46836) · 论文速读 · arXiv · 12/29

作者在 13332 条带证据的 FEVER 开发主张上发现，对前 50 条融合候选做交叉编码器重排可使成功数由 5705 升至 7924，但部分剩余失败受候选集缺失限制；该结果并非招聘实证。

**对我的启发** 收集一批带可核对作品或代码的候选人样本，并为每条资质陈述标注完整证据集。让 BM25 与语义检索各召回前 50 条证据，用 RRF 融合后交由交叉编码器重排。按“前 50 缺失”和“重排遗漏”分别统计失败，再用扩充候选验证召回上限。仅把能由作品或代码直接支持的内容展示为可核验技能，否则提示补充样本。
{% endraw %}
