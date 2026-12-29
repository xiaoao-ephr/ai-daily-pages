---
layout: brief
title: "AI 前沿简报 · 2026-12-29"
date: 2026-12-29
lang: zh
---

{% raw %}
## 今日精选

### [1. testee 用 AI 完成候选人首轮结构化面试](https://x.com/programmerneeds/status/2136656653747683374) · 产品动态 · X · 12/26

据 testee 介绍，其 AI 可承担候选人首轮结构化面试，根据回答追问、支持在线编程，并输出有证据支撑的报告，最终由人决策。

**对我的启发** 可让双方通过结构化问答和在线编程展示技能，由 AI 根据回答追问并整理带证据的报告，供人复核后再决定。

### [2. Go 面试练习平台公开 30+挑战](https://github.com/RezaSi/go-interview-practice) · AI 招聘 · GitHub · 12/28 · 2,522 Star · 建库 713 天

招聘可用 Go 编程挑战作技能证明，仓库公开 30 多道题、即时反馈和自动测试。

**对我的启发** 给技术岗面试加一道 Go 编程挑战，用自动测试结果与人工评价的一致性做小样本验证。

### [3. Transformers.js 4.4 响应解析](https://www.youtube.com/watch?v=9P0eQm-Jxcc) · 其他 AI 进展 · YouTube · Hugging Face · 12/29

Hugging Face 通过视频简介公布 Transformers.js 4.4：可分离推理、答案和工具调用，支持结构化输出及公私有模型加载。

**对我的启发** 借鉴响应字段拆分，将技能、作品证据和待追问项分开展示，再逐条对照原始材料验证。

### [4. AutoPilot Jobs 推出 AI 模拟面试](https://x.com/ChaituGangired1/status/2137668075369484671) · 产品动态 · X · 12/29

据该推文介绍，候选人可在面试前使用 AutoPilot Jobs 与 AI 面试官 Sarah 进行一轮模拟面试，并在结束后获得反馈。

**对我的启发** 在正式面试前开放随时可用的 AI 模拟面试，结束后即时反馈，让候选人在上场前先练一轮。

### [5. FastAPI 经 FastMCP 支持 MCP](https://fastapi.tiangolo.com/tutorial/mcp/) · 其他 AI 进展 · hackernews · 12/28

FastAPI 官方公布通过 FastMCP 将 API 端点暴露为 MCP 工具，评论区提示依赖注入不会自动保护工具且鉴权参数可能由客户端提供。

**对我的启发** 把岗位检索接口经 FastMCP 暴露成 MCP 工具，验证智能体能按技能取岗，并确认鉴权依赖不会被绕过或变成客户端参数。

### [6. iCIMS 报告建议招聘团队消除候选人等待点](https://techrseries.com/guest-posts/what-decembers-labor-data-tells-chros-to-fix-before-2027-budgets-lock/) · 产品动态 · HRTech Series · 招聘 · 12/28

据 iCIMS 嘉宾文章介绍，其引用的 12 月劳动力报告显示，11 月平台上美国职位空缺同比增 16%、申请仅增 1%、录用增 6%，并建议 CHRO 在 2027 预算锁定前梳理从投递到签 offer 的等待与重复信息触点，采用自动状态更新、对话式申请和面试自助排期。

**对我的启发** 可把投递到签 offer 的触点标出等待与重复填写处，用自动进度更新、对话式申请和面试自助排期减卡顿，并让自学者用课程、证书和项目展示能力。

### [7. HF 本地模型榜：量化与显存取舍](https://x.com/TeksEdge/status/2135527053596491941) · 小模型、端侧与本地 AI · X · 12/23

HF 本地模型榜按 DeepSWE 和 Terminal-Bench 2.1 各半评测，帖称 Muse Glimmer 1.5 的 NVFP4 量化用 21GB 内存得 70 分。

**对我的启发** 选同一模型两种量化在本机跑相同编码题，记录内存、单题耗时与正确率，核对榜单筛选值。

### [8. Gemini 企业智能体与 MCP 治理审计](https://www.youtube.com/watch?v=T0K1a-Cr0_8) · 其他 AI 进展 · YouTube · Google Cloud Tech · 12/29

Google Cloud Tech 在官方视频简介中介绍 Gemini for business 的六项企业演示，涉及可复用多步工作流、合同 playbook、SOP 测验及自带 MCP 的治理审计。

**对我的启发** 借鉴 SOP 转互动测验与按 playbook 追问：让候选人在模拟工单中作答，再由面试官智能体追问，并用审计日志核对过程。

<details markdown="1">
<summary>更多动态 · 5 条</summary>

### [9. Muse-Glimmer-1.5-30B 量化版显存 13.5GB](https://x.com/oracomputing/status/2137472767003943020) · 小模型、端侧与本地 AI · X · 12/28

作者称 Muse-Glimmer-1.5-30B 的 2.5bpw 量化版在 Local LLM Leaderboard 得 73.1 分、占 13.5GB 显存；任务与硬件未注明。

**对我的启发** 试用 2.5bpw 量化模型做本地短问答，记录显存占用与准确率，并与原版逐题对照。

### [10. ChatGPT 输入框可预测用户回复](https://www.ifanr.com/1704900?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) · 其他 AI 进展 · 爱范儿 · 12/28

爱范儿报道，OpenAI 为 ChatGPT 推出 Composer Predictions（输入框预测），可在用户作答前预测其下一条消息，目前覆盖 Codex 桌面端等场景。

**对我的启发** 在模拟招聘对话中开启输入框预测，看它能否依据上一条消息给出有效追问，并记录建议被采纳的比例来验证。

### [11. Edge0 跨平台流式 MoE 推理框架](https://github.com/Edge0-AI/Edge0) · 小模型、端侧与本地 AI · GitHub · 12/24 · 10,469 Star · 建库 111 天

开源流式 MoE 推理框架，README 提供跨平台支持与 145B-Q3\_K、NVFP4 权重；笔记本 145B、手机 35B 为项目自述，未给硬件或延迟实测。

**对我的启发** 在具备足够内存与 SSD 的本机试用 Edge0 流式加载 145B-Q3\_K，记录内存峰值、首 token 延迟和磁盘读取量。

### [12. SpaceXSI 招聘初级工程师：逐行讲作品](https://x.com/MrClicker_1/status/2137346746175082677) · 产品动态 · X · 12/28

据作者帖文，SpaceXSI 仍向能力突出的初级工程师开放招聘，作者建议在招聘筛选中让候选人展示作品、逐行解释各部分，并说明故障与修复。

**对我的启发** 让候选人先展示作品运行，再逐行说明每部分为何存在、哪里出过故障及如何修复，并谈谈下一步会重建什么。

### [13. Firebase AI Logic 统一调用移动端与云端模型](https://www.youtube.com/watch?v=5wCuS-UCZ18) · 小模型、端侧与本地 AI · YouTube · Google Cloud Tech · 12/27

视频介绍 Firebase AI Logic 以单一 SDK 在 Android 调用 Gemini Nano、iOS 调用 Apple Foundation Models，并衔接云端 Gemini 做混合推理。

**对我的启发** 试用 Firebase AI Logic：Android 用 Gemini Nano 处理离线任务，复杂请求转云端，断网对照检查路由与输出。

</details>
{% endraw %}
