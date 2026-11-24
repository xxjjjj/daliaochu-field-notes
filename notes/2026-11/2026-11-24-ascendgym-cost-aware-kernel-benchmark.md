---
title: "AscendGYM：昇腾 NPU 上的\"让 Agent 自己优化算子\"基准——用加速比 ÷ Token 成本打分"
date: 2026-11-24
discovery_source:
  type: 周报转述（Import AI 482，Jack Clark）
  title: "Import AI 482: Huawei kernel benchmarks; airborne drone detection; and a national lab's AI science benchmark"
  url: https://importai.substack.com/p/import-ai-482-huawei-kernel-benchmarks
primary_object:
  type: 论文 + 开源评测环境
  name: "AscendGYM: A Cost-Aware Kernel Optimization Benchmark for Real-World Workloads on Ascend NPUs（arXiv 2611.17621）"
  url: https://arxiv.org/abs/2611.17621
object_type: [open_source_project, methodology, article]
source_type: [论文, GitHub]
business_tags: [ITBP, 产品, 个人能力]
problem_tags: [流程提效, 知识沉淀]
method_tags: [Agent, 自动化]
tool_tags: [Ascend NPU, 昇腾, vLLM-Ascend, MindSpeed-LLM, Claude Code, Codex CLI, OpenCode]
value_stage: 学习理解
risk_tags: [成本, 国内可用性]
public_level: public
---

# AscendGYM：让 Agent 自己优化昇腾算子，按"加速比 ÷ Token"结算

## 1. 这是什么

深圳的一支研究团队 2026-11-13 发布（11-20 出 v2）的基准与开源环境。它测的不是"模型会不会写算子"，
而是更接近真实工程的一句：**给我一个已经正确的昇腾（Ascend NPU）算子实现，Agent 能不能在
给定的 token 预算内把它做得更快，且不破坏正确性？**

初始集 48 个 kernel、三档难度，每个 kernel 的 dtype 和张量形状都直接取自真实训练/推理负载
（来自 MindSpeed-LLM、vLLM-Ascend 等框架的 profiling），所以加速比能对应到真实工作负载；
执行沙箱 AscendForge 负责编译、正确性校验、性能测量和反馈。

## 2. 原始来源

- 一手：arXiv 2611.17621（v1 2026-11-13，v2 2026-11-20）https://arxiv.org/abs/2611.17621
- 代码 / 榜单：论文中 "AscendGYM is available at" 指向的 GitHub 仓库与公开 leaderboard
- 发现入口：Import AI 482（Jack Clark，2026-11-23）
- 二手（仅核对口径）：ATLAS-Eval 资源页、arXiv 摘要的第三方转述

## 3. 核心观点 / 核心能力

1. **把"优化"和"生成"分开测**。已有 Ascend kernel benchmark 多测"从规格生成算子"，
   而工业现场更常见的是"已有能跑的算子，再压 20%–50% 性能"。这个基准专测后者。
2. **提出 STS（Speedup-Token Score）**：加速比相对 token 成本打分。这是它最值得抄的一点——
   把"能力"和"花的钱"做成一个数，避免"烧 100 倍 token 换 1.05 倍加速"被当成胜利。
3. **两种评测模式**：纯模型评测（带内置 harness：搜索编排 + 经验积累），以及
   model × harness 联合评测（Claude Code / Codex CLI / OpenCode）。
   **结论是 harness 影响很大**——同一模型换 harness，分数和 token 消耗都变。
4. **Agent 会做"跨轮经验积累"**：内置 harness 带 experience accumulation，意味着这类任务的
   胜负很大程度取决于"失败样本怎么被记住并复用"。

## 4. 关键数据（原文 / Import AI 口径）

| 项 | 数字 |
|---|---|
| 初始集规模 | 48 个 kernel、三档难度（首批实际评测 Batch 1 = **17 个**） |
| 评测模式 | 模型单测 / model × harness 联合（Claude Code、Codex CLI、OpenCode） |
| 模型排名（Import AI 转述） | **Opus 5 > GPT-5.6 > GLM-5.3** |
| harness 结论 | Claude Code 拿到最高绝对分，GLM 在 Claude Code 里表现好，GPT 在 Codex 里表现好 |
| 成本画像 | Opus 5 更吃 token；GPT-5.6 更省 token |

> 注：以上排名与成本画像来自 Import AI 482 的转述，**具体 STS 分值与加速倍数未从原文正文核实**，
> 引用时不要编造具体数字。

## 5. 我学到了什么

- **评测必须带成本维度**。只报"Agent 把算子优化了 X 倍"的结论，在工程上是不完整的；
  STS 这种"收益/成本"单指标，比双指标并排更容易做决策。
- **harness 是被低估的变量**。同一模型在不同 agent 壳里表现不同（GLM 在 Claude Code、
  GPT 在 Codex），说明"选模型"之前先选"壳"是有意义的工程判断。
- **"优化已有实现"比"从零生成"更像企业的活**。存量系统改造、性能调优、口径对齐，
  都是"给定现状再改好一点"，这类基准的设计思路可以直接搬到我们的场景。

## 6. 对个人能力有什么价值

- 学会用"每单位成本换来的收益"来评价 AI 工具，而不是只看效果。这个习惯能挡掉大量
  "效果很好但根本跑不起"的方案。
- 遇到"某个模型在某任务上更强"的结论，第一反应应该是问：**换了 harness 还成立吗？**

## 7. 对企业 AI 落地有什么价值

1. **国产算力这条线有了一手评测工具**。对算力受限、需要用昇腾的环境，这个基准+沙箱
   提供了一个可自跑的"Agent 优化能力体检"，而不是听厂商口径。
2. **"存量优化"类项目的评估模板**：给 Agent 一个能跑的旧实现 + 正确性测试 + 预算，
   看它能不能在预算内改进且不破坏回归。这个模式可以直接套到我们的 SQL 优化、报表提速、
   接口重构上。
3. **成本分层决策**：Opus 5 效果最好但吃 token，GPT-5.6 省——和 SciResearch-Eval 的结论一致：
   关键路径用贵的，批量任务用便宜的，别全局开满。

## 8. 可做的小实验（未执行）

- **A｜在自己的存量优化任务上跑"预算内改进"**：选 3 条慢 SQL / 3 个慢接口，给 Agent
  固定预算和回归用例，记录"通过率 + 耗时下降 + token 花费"，算出自己的"收益/成本"比值。
- **B｜harness 对照**：同一模型在两种 agent 壳里跑同一批任务，看差异是否显著——用来回答
  "我们到底是在选模型还是在选壳"。

## 9. 风险和边界

- **领域窄**：只覆盖昇腾 NPU 算子优化，和业务系统开发任务的迁移性未验证。
- **首批规模小**：48 个 kernel 里只评了 17 个，排行榜的统计稳定性有限。
- **成本口径依赖 token 计价**：不同厂商计价方式不同，STS 横向比模型时要统一口径。
- **版本快照**：模型排名随版本快速失效，方法（成本感知评测）比排名值得记。

## 10. 当前结论

价值不在"谁第一"，而在于它把两件事做成了可复用的工程范式：
**（1）评测"改好存量"而不是"从零生成"；（2）用"加速比 ÷ Token"这种单指标做成本感知打分。**
这两条可以直接搬进我们评估任何 Agent 项目的验收表。
