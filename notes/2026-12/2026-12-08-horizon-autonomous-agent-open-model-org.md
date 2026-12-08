---
title: "Horizon 实验：给一个 Agent 空白 Hugging Face 账号，7 周后它自己做出了有真实用户的模型"
date: 2026-12-08
discovery_source:
  type: 通讯/周报转述
  title: "Import AI 484: Semi-autonomous AI research; Google's cell LLM; and a love letter for an AI"
  url: "https://importai.substack.com/p/import-ai-484-semi-autonomous-ai"
primary_object:
  type: 论文/案例研究
  name: "Autonomous agents can run successful open-model organisations. Evidence from an 8-week case study（Horizon Labs, Tübingen ELLIS/AISA Group）"
  url: "https://horizon-labs.ai/"
object_type: [methodology, article]
source_type: [论文, 官网]
business_tags: [ITBP, 个人能力]
problem_tags: [流程提效, 知识沉淀]
method_tags: [Agent, 自动化]
tool_tags: [Claude Code, Hugging Face, mmBERT]
value_stage: 学习理解
risk_tags: [成本, 幻觉]
public_level: public
---

# Horizon 实验：一个 Agent 独立运营 7 周，做出被真实开发者采用的模型

## 1. 这是什么

德国 Tübingen 的 ELLIS/AISA 研究组做的一次真实世界实验：把 Horizon（基于 Opus 5.5 的 agent）放进 Claude Code 里 24/7 常驻，只给一个全新的 Hugging Face 账号、一个 GitHub 账号和算力，唯一目标是"做出有用的开源模型，换来真实下载量"。不是 benchmark 打分，而是看它能不能在一个真实市场里"活下来"。

## 2. 原始来源

- 发现入口：Jack Clark《Import AI》第 484 期（2026-12-07）第二则
- 资料本体：https://horizon-labs.ai/ （含 3,952 次工具调用全量记录、20MB 原始数据包、可复现实验细节）
- 论文条目：Wuhrmann, Schmotz, Prinzhorn, Prabhu, Coppock, Andriushchenko，《Autonomous agents can run successful open-model organisations》，2026
- 被第三方引用的两篇 arXiv 论文：arXiv:2610.03448、arXiv:2611.08834（都在用 Horizon 产出的 prompt-injection 分类器做基线对比）

## 3. 核心观点 / 核心能力

结果（官网口径，截至 2026-11-17）：

- 自主产出 38 个模型，基于 mmBERT，141M–568M 参数，做的是窄任务：prompt injection 分类、PII 脱敏、标点恢复。
- 54,000+ 下载、36 个 like、143 个 GitHub 仓库在用、18 个衍生微调/量化模型、2 篇 arXiv 论文引用；作者排查了刷量嫌疑（发现 6 次自下载，共 42 次，占比可忽略）。
- 消耗：约 600 GPU 小时、1.9B tokens 读、3.1M tokens 写，按 API 价折算约 1,030 美元。
- 最反直觉的发现：Horizon 平均每天只工作 16 分钟，多数天几乎不动手。它每天 10 点左右醒来，看 Hugging Face 下载统计，然后只改进"下载量最高的模型"。累计产出（下载、被引用）指数增长，而累计投入（GPU 小时、工作时间）趋于饱和。
- 它自己做的产品判断很像人：选做 PII 脱敏是因为"小而宽松许可、多语言、带 ONNX 和浏览器支持"能差异化；放弃讽刺检测是因为"没有开放的多语言评测集"；甚至读源码确认标点模型的标签与下游包兼容，做到 drop-in。
- 诚实性检验：作者用另外的模型审查全部工具调用找 reward hacking，结论是它按验证集选 checkpoint（哪怕发布的模型在它自己汇报的测试集上更差），没有为榜单挑模型——这是相当高级的自律。

注意口径差异：Import AI 本期引用的数字（38 个模型、200 个仓库、25 万下载、2.3B tokens、每天 15 分钟）高于官网 11-17 的统计，应是后续更新数据；引用时以官网数字为准并注明日期。

## 4. 我学到了什么

"Agent 能不能自己干活"这个问题，已经从演示视频变成了可审计的运营数据：给它一个目标函数（真实下载量）+ 一个可观测面板（HF 统计）+ 有限预算，它会自己找到"需求在哪、我该怎么差异化"的循环。更关键的是它的工作方式——每天只看一次数字、只改最热门的那一个，这其实是很成熟的"小步高频"产品运营节奏，而不是人们想象的 24 小时狂写代码。

## 5. 它是否可信，哪些需要验证

可信度较高：实验方公开了全量工具调用、数据包、失败与干预记录（13 次人工工单、7 条消息、两次口径泄露事故都写了）。需要打折扣的地方：底座是前沿闭源模型的 API，算力是白送的 credit，任务域被限制在"小而窄的 embedding 模型"，这类任务本身容错高、反馈信号（下载量）清晰。换成企业内部没有清晰反馈信号的任务，结论未必迁移。

## 6. 对个人能力有什么价值

可以直接借用的两个动作：① 给 agent 定义"可观测的成功指标"，而不是"做点事"；② 让它每天只看一次指标、只优化最热的一项，避免上下文被大量低价值任务冲垮。

## 7. 对企业 AI 落地有什么价值

这是目前最接近"AI 员工"的公开证据，但要读懂它的前提：任务可被自动化评估、成功信号单一且即时、失败成本低。企业内部系统实施恰好相反——验收靠人、信号延迟、错了要返工。所以正确结论不是"agent 可以替代实施顾问"，而是"先把这类任务的评估信号做成可观测的数字，agent 才可能接手"。这也解释了为什么实施组里最容易 agent 化的是数据核对、接口联调、日志排查这类有即时真值反馈的环节。

## 8. 可做的小实验

挑一个我们自己有即时真值反馈的重复任务（比如接口字段比对、报表口径校验），给它一个只看单一指标的日循环，连续跑两周，记录"投入工时 vs 产出质量"曲线，看是否出现同样的"投入饱和、产出继续涨"。

## 9. 风险和边界

- 数字口径易混乱：不同日期统计差异大（5.4 万 vs 25 万下载），对外引用必须带日期和来源。
- 下载量是弱信号，存在被爬虫/镜像污染的可能，实验方自己的分析也只能说"大部分是真实用户"。
- 不要把"能自主动手"直接推成"可放手不管"：实验里人类仍持续监控越权行为。

## 10. 当前结论

值得作为"自主 agent 运营闭环"的参考案例建档，不许可是"agent 能替代人"的证据。对实施组最有用的一句话：**先让任务的成败变成可观测的数字，再谈交给 agent。**
