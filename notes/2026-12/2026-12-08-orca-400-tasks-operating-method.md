---
title: “一个人管 400 个任务”的 Orca 到底是怎么跑的——梁津晶访谈的一手拆解
date: 2026-12-08
discovery_source:
  type: 群聊线索
  title: 打捞处群“一个人能跑 400 个任务的那个 Orca”
  url: https://www.youtube.com/watch?v=LZlbXApG60E
primary_object:
  type: practitioner_method
  name: 梁津晶（Jinjing Liang）/ Stably AI Orca 的个人 Agent 调度方法
  url: https://www.superlinear.academy/c/recording/orca
object_type: [practitioner_method, open_source_project, trend_signal]
source_type: [一手访谈视频, 访谈主办方整理稿, GitHub]
business_tags: [ITBP, 个人能力, 管理]
problem_tags: [流程提效, 组织协同, 知识沉淀]
method_tags: [Agent, Agent 编排, 自动化, SOP 化, 人机协作]
tool_tags: [Orca, Claude Code, Codex, OpenCode, Linear, Slack]
value_stage: 学习理解
risk_tags: [成本, 数据安全, 供应商条款, 热度≠稳定]
public_level: public
---

# “一个人管 400 个任务”的 Orca：数字先掰正，再谈方法

> 这不是产品介绍，是这个数字背后的工作方式。证据：访谈视频原始中文音轨（67.6K 字，2026-12-08 抓取）+ 主办方 Superlinear Academy 的带时间戳整理稿。二手短视频标题里的“一个人管 400 个 AI 任务”有放大，先纠正口径。

## 1. 对象与出处

- 人物：**梁津晶（Jinjing Liang）**，Stably AI 联合创始人/CEO，前 Google Chrome 工程师，Cornell，YC W22。
- 出处一：课代表立正访谈《Orca CEO，分享硅谷 AI 高手们，如何管理数百 AI 为自己工作？》YouTube `LZlbXApG60E`。
- 出处二：Superlinear Academy《Orca CEO：当 AI 同时做二十件事，人该在哪里出手？》（主办方整理，含时间戳与原话引用）。
- 录制时点：GitHub 约 49,000 ⭐（2026-12-08 实测已 163,082 ⭐），团队 **4 人**，每天发一个 stable 版本、每版上百个 PR。

## 2. 数字口径纠正（重要）

| 传播说法 | 一手事实 |
|---|---|
| “一个人管 400 多个 AI 任务” | 她有 **400 多个 worktree**（每项任务一个独立代码工作区），是**累积存量**，不是同时盯 400 个在跑的 agent |
| “400 个 agent 一起跑” | 其中 **200 多个已经固化成自动 SOP**，定时跑（release agent 每小时一次等），人不在场 |
| “用户都跑几百个 agent” | 原话：用户通常 10–20 个 feature，每个 feature 里 4–5 个 agent 协作，所以是“几百个 agent”的量级——不是单人同时监看几百个 |

一句话：400 是**资产存量 + 自动化覆盖率**的结果，不是注意力上限。

## 3. 她凭什么管得过来（六条机制，按重要性）

1. **三态状态聚合，跨 worktree、跨 harness。** 全部 session 的 agent status 集成到一处，只有三种要看的：`working` / `blocked，需要你马上回答` / `done，需要你马上验收`。Claude Code、Codex、OpenCode 混跑也统一呈现。这个 status 还开成了 API，用户能自己写管理视图。她自陈第一版被放在界面角落、几乎没人用，换了几版位置和呈现才变成管理界面的中心。
2. **搜索按“工作现场”建索引，不按聊天记录。** session 标题、worktree 名、关联 Linear ticket 的关键词一起索引。“三天前那个登录问题”这种模糊记忆能回到原终端。
3. **让 agent 管 agent。** 典型 recipe：一条 Linear ticket → 收集需求 → 写 design doc → 多轮 review → 实现 → 用内置浏览器/mobile emulator 做 QA → 交 PR + HTML report + artifacts。原话是“Claude Code 驾驭着 Codex”。
4. **提前设计“人何时出手”。** 人只在两处出现：开工前写清目标与验收标准；遇到重大歧义停下。而且**不给一句问题，给一个能看能批注的 HTML 页面**（几个方案、界面效果、疑问点），人看完批注或选择即可。
5. **把跑通的流程固化成 SOP。** 200+ 自动化：release agent 每小时检查发布进度、收集 Linear/Slack 内测 bug、能自己处理的自己处理、需要她时发 Slack；Discord/微信/X 的社区信息 triage 也全自动。这些跑在团队共享的 remote host 上。
6. **会话可恢复，才敢日更。** 每个终端是 PTY，更新做 snapshot/restore，连正在跑的 dev server 都不 kill；几百个 terminal 的内存、缓存、状态追踪才是难点。没有这条，用户不敢更新，产品拿不到一致反馈。

## 4. 一个具体的规模化样本

Cloudflare 工程师：每天 20 个 PR 要 review，用 1 个 master agent 在顶层 worktree 下开 20 个 nested sub-worktree 并行检查，进度回写任务线，下班前收结果。

## 5. 成本与模型选择（两条反直觉结论）

- **成本结构靠订阅而不是 API。** 她按 provider 各买一两个 $200/月订阅（Claude Code、Codex、OpenCode、Grok、Antigravity），靠订阅补贴跑重度自动化；她自己估算纯按 API 折算每月是**数万美元**。额度撞墙时用 Orca 的 handoff 一键把上下文交给另一家继续，工作不中断。
- **不再无脑选最强模型。** 她见过最强模型沿错误方向跑了两天两夜。衡量标准改成“从任务开始到人真正看过并确认可用”的总时长——需要人频繁参与的任务，**延迟本身就是能力的一部分**。

## 6. 对本人/本组可迁移的部分

她的场景和我们的差别：她用 Orca 的 UI + 本地 worktree；我们的总线是飞书 + Hermes + Claude Code/Codex。可迁移的是**方法**，不是软件：

1. **状态只留三种**：在跑 / 卡住要人答 / 做完待人验。多一个状态就多一份没人看的看板。
2. **介入物必须是可验收的成品**：不要“我做完了”这句话，要 diff + 测试 + 页面/截图 + 一段 HTML 报告。
3. **重复流程先固化再谈并行**：一周重复三次以上的事，写清“何时自己继续 / 何时必须问人 / 拿什么验收”，再交给定时任务。
4. **现场可恢复**优先级高于“多开窗口”：会话丢了，等于并行全废。
5. **最小起步**：挑一件每周重复的事跑通闭环，别一上来开 20 个任务。这是她自己在结尾说的。

## 7. 证据状态与待验证

- 已核实（一手/官方）：400+ worktree、200+ SOP、4 人团队、日更、20 PR 案例、订阅成本结构、PTY 恢复机制、handoff 功能。
- 待验证：她说的“纯 API 折算每月数万美元”是自估；200+ SOP 的具体构成、remote host 的隔离方式未公开。
- 风险：①多 provider 订阅跑自动化属平台条款灰区（Anthropic/OpenAI 对多账号、代跑有约束，企业采购视角要单独评估）；②4 人团队、日更、无 SLA、默认 Full access，不适合直接承载内部客户数据；③热度不等于稳定（star 从 49k→163k 只用了几个月，同时开着 6,828 issue / 4,836 PR）。

## 8. 下一步

- 若要用于本组：先拿“周五项目催办”这条已有 SOP 做对照，看它是否满足“何时继续/何时问人/交什么验收”三问，缺哪一环补哪一环。
- 若要落地工具层：等飞书连接器 PR 合入，或用 webhook 桥先做只读提醒（不接客户数据）。
