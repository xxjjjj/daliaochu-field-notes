---
title: "ARC Prize 2026 结果：ARC-AGI-2 首次有人跨过 85%（91.25%），但真正的新信号是「符号建模」"
date: 2026-12-08
discovery_source:
  type: 官方发布
  title: "ARC Prize 2026 Results & Analysis"
  url: "https://arcprize.org/blog/arc-prize-2026-results-analysis"
primary_object:
  type: 基准评测结果与方法论综述
  name: "ARC Prize 2026 Results & Analysis（Year of Symbolic Modeling）"
  url: "https://arcprize.org/blog/arc-prize-2026-results-analysis"
object_type: [methodology, trend_signal]
source_type: [官网, 论文]
business_tags: [ITBP, 个人能力]
problem_tags: [流程提效, 知识沉淀]
method_tags: [Agent, 知识库, 自动化]
tool_tags: [ARC-AGI-2, ARC-AGI-3]
value_stage: 已沉淀
risk_tags: [幻觉, 成本]
public_level: public
---

# ARC Prize 2026：分数跨线只是结果，方法论才是信号

## 1. 这是什么

ARC Prize 基金会 2026 年度结果与分析（2026-12-04 发布，Chollet 与 Mike Knoop 共同创办）。ARC-AGI 是刻意设计成"人容易、AI 很难"的抽象推理基准，跑分低不代表没用，跑分突然上来通常意味着某个能力真的长出来了。

## 2. 原始来源

- 资料本体：https://arcprize.org/blog/arc-prize-2026-results-analysis
- 榜首方案（全部开源，可离线跑）：ARC-AGI-2 第一名 Kaggle notebook 与 writeup；第二名 Tufa Labs writeup
- 相关：ARC-AGI-4 计划 2027 Q1 发布；NeurIPS 2026（亚特兰大，12/22）有 ARC Prize 聚会

## 3. 核心观点 / 核心能力

硬数据：

- ARC-AGI-2 私有集：Yi-Chia Chen @ Fields Model 91.25%（去年冠军 24.03%），Tufa Labs 90.00%，第三 87.22%，第四 85.56%。四个队过 85% 且全部开源，$275k 大奖首次发出。
- ARC-AGI-3（交互式，不给规则和目标）：Tufa Labs 72.56% 第一，Fields Model 71.16% 第二，第三 59.30%。衡量的是"相对人类玩家的通关效率"，$700k 大奖仍未拿下。
- 规模：ARC-AGI-2 3,543 队、ARC-AGI-3 4,923 队，合计 98,208 次提交；论文赛道 708 篇（去年 90 篇）。
- 最值得记的一组对比：GPT-6.2 Astra 裸模型在 ARC-AGI-3 拿 56%，加一个"能在步与步之间携带推理状态"的适配层后拿到 100%。同一模型，换了外挂，翻倍还多。
- 组织者的解释："符号建模"——学习活动越来越多发生在权重之外。赢家方案普遍是让 agent 维护一份游戏历史记录、用代码去检索/推演、甚至自己写一个模拟器先跑一遍再落子（Tufa Labs）。
- 官方判断：今年三次"相变"（ARC-AGI-1 靠测试时推理、ARC-AGI-2 靠可验证奖励的 RL、ARC-AGI-3 靠符号建模）之后，Chollet 把预期改成"默认 AGI 会继续进步"，除非出现新的反证。

## 4. 我学到了什么

"模型能力"和"系统能力"的分界线又清楚了一次：56% → 100% 的差距不在模型，在状态管理。对做企业系统的人，这几乎是明示——决定效果上限的往往不是选哪个模型，而是外面那层有没有把状态、历史、校验放对地方。

## 5. 它是否可信，哪些需要验证

可信度高：基金会官方发布，全部数据、代码、writeup 公开，Canary 私有集 + Kaggle 算力限制 + 断网，作弊空间小。需要保持怀疑的是叙事层面：把 2026 定性为"科学新范式元年"属于组织者的判断而非测量结果；另外 ARC-AGI-3 的分数是"相对人类通关效率"，不等于任务完成率，读榜时别混。

## 6. 对个人能力有什么价值

遇到"模型答不对"的场景，先问三件事：有没有给它可检索的历史记录？有没有让它用代码验证而不是凭语言猜？有没有在提交前先"试跑"一遍？这三个动作今年被反复证明比换更大的模型更有效。

## 7. 对企业 AI 落地有什么价值

两条可直接用的落地判断：① 别只比模型榜单，比"模型 + harness"的整体效果，同一模型加状态管理能翻倍；② 越是需要探索、试错、规则未知的任务（新系统排查、异常定位），越应该把"记录—检索—模拟验证"做成固定套路，而不是指望模型一次答对。

## 8. 可做的小实验

在现有 agent 流程里加一个最小"符号层"：把每步操作与观察写成结构化日志（JSONL），要求模型每步先用代码查日志再回答。对比加与不加在同一个排查任务上的成功率。

## 9. 风险和边界

- ARC 分数高≠通用能力强，基准只测流体推理，且一旦饱和就要换版本（官方已明确转向 ARC-AGI-4）。
- 开源方案多为竞赛级工程，直接搬进生产要先评估算力与可维护性。

## 10. 当前结论

作为"模型能力边界 + 方法论演进"的年度坐标建档。对我们最有价值的一句：**同一模型，外挂决定成败；先把状态和验证做对，再谈换模型。**
