---
title: Orca（stablyai/orca）——从多 Agent 并行 IDE 变成“Agent 体内的 Bot”，飞书连接器在途
date: 2026-12-08
discovery_source:
  type: 群聊线索
  title: 打捞处群关键词 "orca"
  url: ""
primary_object:
  type: open_source_project
  name: Orca (Stably AI)
  url: https://github.com/stablyai/orca
object_type: [open_source_project, trend_signal]
source_type: [GitHub, 官网, 群聊线索]
business_tags: [ITBP, 个人能力, 管理]
problem_tags: [流程提效, 组织协同, 知识沉淀]
method_tags: [Agent, Vibe Coding, 自动化, 知识库]
tool_tags: [Orca, Claude Code, Codex, Hermes Agent, OpenClaw, Feishu]
value_stage: 学习理解
risk_tags: [数据安全, 权限, 国内可用性, 成本]
public_level: public
---

# Orca：从“多 Agent 并行 IDE”到“Agent 体内的 Bot”

> 关键词只有 "orca" 一个词，先做同名辨析再谈本体。本文全部数字为 2026-12-08 用 GitHub API 实测，不引用二手文章。

## 1. 这是什么

**先排除同名项**，这是最容易踩的坑：

| 名字 | 是什么 | 是否本文对象 |
|---|---|---|
| **stablyai/orca** | 开源 Agent 开发环境 / Bot 运行台（Stably AI，YC 孵化，MIT，TypeScript+Electron） | ✅ 本文对象 |
| OrcaRouter（orcarouter.ai） | 第三方模型 API 路由，卖 token | ❌ 完全不同 |
| Plotly Orca | 图表导出工具，Homebrew 里裸 `orca` 是它 | ❌ 官方 README 专门警告过 |
| 腾讯 Orcaterm | SSH/RDP 远程工具 | ❌ |
| Orca AI（orca-ai.io） | 船舶航运视觉 AI，以色列公司 | ❌ |
| ORCA（iorca.xyz） | 预测市场 AI Agent，2026-08 拿 $7M A 轮 | ❌ |
| Orca（BAAI, 2026-06） | 世界模型论文 | ❌ |

**本体一句话**：Orca 是一个桌面指挥台——每个 Agent 在独立 git worktree 里跑，互不覆盖；2026 年下半年它把重心从"并排看多个 Agent 写代码"挪到了 **Bot**：Agent + 人设/记忆文件 + 连接器，挂在 Slack / GitHub / Linear / Gmail / 日历 / webhook 上被叫起来干活，干完把 worktree 和 PR 交回来。

## 2. 原始来源

- 发现入口：打捞处群关键词（无链接、无上下文）
- 资料本体（一手）：
  - 仓库 https://github.com/stablyai/orca（API 实测：建于 2026-03-17，最近推送 2026-12-07，**163,082 ⭐ / 10,482 fork**，MIT，TypeScript）
  - 官网 https://orca.dev ，Bot 安全模型 https://orca.dev/docs/bots/security ，连接器 https://orca.dev/docs/bots/connectors
- 相关链接：2026-09 周榜卡片（notes/2026-09/2026-09-29-github-trending-agent-production-stack.md，当时 81.2k ⭐、定位 ADE）；2026-07 盘点卡片（当时约 7k ⭐）

## 3. 核心观点 / 核心能力

1. **Bot = Agent + Soul/Memory + 连接器**。`SOUL.md` / `MEMORY.md` 就是 bot 文件夹里的纯 Markdown，可读可改；夜间有"记忆整理"跑一遍。官方明说**可以从 OpenClaw 或 Hermes 把记忆迁过来**。
2. **被叫起来的地方**：Slack（每个 bot 一个自己的 Slack App，`@bot-name`）、GitHub issue/PR、Linear、Gmail/日历（邮件到、会前触发）、webhook（任何脚本一个 HTTP 请求）、定时（工作日 9 点、PR 打开、CI 失败）。
3. **干活的方式**：在你自己的机器上，用你自己的 Claude Code / Codex 订阅开 worker，每个 worker 一个 worktree，结果回到被问的那个 thread；需要你时进 tab 里接手（编辑器/终端/浏览器/computer use/PR review）。
4. **跑在哪**：本机 / SSH 主机 / 自己架的 Remote Orca Server（`orca serve`，配 Tailscale）/ 每个 worktree 一个云 VM。官方明说不卖托管 VPS，算力都是你自己的。
5. **Agent 选择面很宽**：Claude Code、Codex、Cursor CLI、Copilot CLI、Gemini、Grok、Kimi、Qwen Code、Cline、Amp、Droid、Mistral Vibe、Muse…… **列表里明确包含 Hermes Agent 与 OpenClaw**，并写了"能跑在终端里的任何 CLI agent"。
6. **飞书/Lark：还没有原生连接器，但在途**。GitHub 上 14 条相关 issue/PR：
   - #45103（2026-11-20，15 条讨论）：请求原生 Feishu + Lark 连接器，明确写了"团队已有飞书自建应用在群里，希望沿用同一个应用身份继续 @，而不是另起一个 agent 服务"——这几乎就是国内团队的标准诉求。
   - #45283（2026-11-20，**draft、未合并**）：`prepare hosted Feishu and Lark support`，作者自述是 mock 驱动的公开切片，**不是可用的生产连接**。
   - #49809（2026-11-26，**open、未合并**）：`feishu: group conversations and streaming interactive cards`，把本地 CLI 的飞书私聊扩展成群聊路由、成员权限、流式卡片、内联提问，自称 ready for review，但没承诺与 Slack 对等。
   - #51382：把"本地 lark-cli 事件源"接成标准 bot 连接器。

## 4. 我学到了什么

1. **Agent 工具正在"往下沉一层"**：不卷谁的模型强，卷"Agent 跑在哪、被谁唤起、产出怎么回到人手上"。Orca 的答案是 worktree 隔离 + 连接器 + PR 回执，这套结构比"多开几个窗口"值钱。
2. **人设/记忆写成可读文件**正在成为通行做法（SOUL.md / MEMORY.md），而且不同运行时之间开始互相搬家（OpenClaw/Hermes → Orca）。这意味着 Agent 的"人格与记忆"正在从平台资产变成可携带资产。
3. **触达面决定实际使用率**：Slack 里 @ 一句就开始干活，比打开一个新客户端低太多门槛。国内团队做同类事，触达面只能是飞书/企微，不是 Slack——这也解释了为什么飞书连接器的 issue 会堆到 14 条。
4. **"默认给满权限"是这类工具的共性风险**：Orca 官方文档写明默认 chat 权限是 **Full access**，Agent 执行命令、改文件都不问；要审批得手动改成 Ask for approval。

## 5. 它是否可信，哪些需要验证

- ✅ 仓库真实性、star/fork、创建时间、许可、最近提交：GitHub API 一手实测。
- ✅ 能力描述（Bot/连接器/权限模式/运行形态）：官方 README 与文档原文。
- ✅ 飞书未支持、PR 未合并：逐条查了 PR/issue 的 state、draft、merged 字段。
- ⚠️ **二手文章的数字已经完全失真**：中文教程里同一项目被写成 26.5k、67k、7k stars（分别对应不同月份），另有文章说"官网 onorca.dev"、"腾讯 Orcaterm 是同一软件"之类错误。引用一律以 GitHub API 为准。
- ⚠️ **热度不等于能力**：163k ⭐ 是 2026-03 建库后 9 个月冲到 163k，同期开着的 issue 6,828 条、PR 4,836 条，issue 区基本被当需求板用，真实缺陷与噪音混在一起，别把"活跃"当"稳定"。
- ⚠️ 飞书支持目前只能算**路线图状态**：一个 mock 切片 + 一个待评审 PR，没有发布时间承诺。要押它做生产链路，得自己盯合并进度或自己改。
- ⚠️ 「Bot 在 Slack 里像一个真同事」这类演示都是官方口径，缺独立第三方长期使用反馈。

## 6. 对个人能力有什么价值

- 直接对照现成实现：把"贵模型出方案、便宜模型执行、Markdown 当总线"这套自建玩法，去和 Orca 的 worktree 隔离 + 连接器 + PR 回执结构做逐项对比，能看出自己那套缺的是哪一层（大概率缺"唤起入口"和"回执"）。
- Orca 的 Agent 列表里包含 Hermes Agent，意味着可以把自己的 agent runtime 挂进它的指挥台里跑，不必二选一。
- 读它的 Bot security 文档，是一份写得很实的"给别人用的 Agent 该约束什么"清单（谁能问、能碰什么、哪些是硬约束、哪些只是提示词要求）。

## 7. 对企业 AI 落地有什么价值

- **触达面范式可搬**：业务方不会被要求"打开一个新客户端"，而是在自己天天用的 IM 里 @ 一句。Orca 用 Slack 做到的事，国内对应物是飞书——这件事现在只能自建（或用它的 webhook 兜一层）。
- **webhook 是当下唯一可用的桥**：飞书自建应用收到消息后，用脚本调 Orca 的 webhook URL 唤起 bot，bot 干完在自己的 thread 里回。可以做一个 POC，不用等原生连接器。安全前提：webhook URL 等同密码，必须加签名密钥并轮换。
- **不要把内部业务数据接进去**：Slack/GitHub/Linear/webhook 请求都过 Orca Cloud（请求最多存 1 天，webhook body 最多存 7 天），产品遥测走 PostHog 美国端点（可用 `DO_NOT_TRACK=1` / `ORCA_TELEMETRY_DISABLED=1` 关）。内部代码、客户数据、凭据类任务不能直接上。
- **可借鉴的治理设计**：Bot 的 "Who can ask" 白名单由 Cloud 侧强制执行（不是靠提示词），"定时巡视只读"、"记忆整理无工具"、"导入器拒读 key/login/会话/数据库文件"——把硬约束和软约束分开写，这一点值得照搬进我们自己的 agent 设计里。

## 8. 可做的小实验

1. **单机验证（不碰业务数据）**：装 Orca，建一个只读仓库的 bot，跑"CI 失败解释 + 写修复建议"模板，看 worktree 隔离和 PR 回执是否符合预期。
2. **飞书桥 POC**：飞书自建应用 → 转发脚本（带签名） → Orca webhook → bot 在测试仓库工作 → 结果回飞书话题。验证延迟、失败重试、权限边界三件事。
3. **记忆可携带性验证**：用一个非敏感的 SOUL/MEMORY 文件试它的导入器，确认"从 Hermes 迁记忆"到底是搬文件还是重建索引（这关系到以后 Agent 资产归属）。
4. **盯 #49809**：如果飞书群聊 + 流式卡片那个 PR 合了，就不用自己写桥；值得每周看一次状态。

## 9. 风险和边界

- **默认 Full access**：不改成 Ask for approval 就让 bot 接外部消息（邮件、issue、webhook），等于把命令执行权交给任何能触发它的人。
- **数据出域**：连接器请求过 Orca Cloud；遥测走美国 PostHog。企业内部使用前必须走数据边界评估。
- **密钥存储**：MCP 命令型 server 的环境变量密钥是**明文存**在 bot 配置里（仅本机用户可读）；web 型 MCP 的密钥才加密代填。
- **同名软件撞车**：下载只认 `github.com/stablyai/orca` 与 `orca.dev`，Homebrew 裸 `orca` 是 Plotly 的图表工具，另有腾讯 Orcaterm 等多个同名项，容易装错。
- **组织依赖风险**：163k ⭐ 的增长很猛，但项目 9 个月大、日更、issue 洪流，长期维护承诺（社区版永久免费 vs Enterprise 版）目前只有官方口头表态。

## 10. 当前结论

这次"orca"值得看的不是又一个多 Agent 工具，而是**它把"Agent 怎么被叫起来、怎么把活交回来"做成了产品**：Agent 用你自己的订阅、记忆是可读 Markdown、产出是 worktree+PR、入口是你已经在用的 IM。

对我们最直接的三个动作：① 用它的 bot 结构对照我们自建的"飞书当总线 + 多 harness"方案，看缺哪一层；② 现在就能用 webhook 做一条飞书→Orca 的最小链路；③ 飞书原生连接器有两个 PR 在途（#45283 draft、#49809 open），值得盯，但不能当成已可用。

**不建议**把内部 CRM/代码/客户数据接进去，直到把 Orca Cloud 的数据留存和 Full access 默认值这两件事评估清楚。
