---
title: Agnes Harness（AGH）：为"前场交付"（FDE）造的开源 Agent 运行时，把每个客户的差异做成插件
date: 2026-11-30
discovery_source:
  type: 群聊线索
  title: 打捞处群内分享的 Agnes Harness 开源地址
  url: https://github.com/AgnesAI-Labs/agnes-harness/tree/main
primary_object:
  type: open_source_project
  name: AgnesAI-Labs/agnes-harness (AGH)
  url: https://github.com/AgnesAI-Labs/agnes-harness
object_type: [open_source_project, methodology]
source_type: [GitHub, 官网/官方文档]
business_tags: [产品, 交付/实施, ITBP, AI 工程化]
problem_tags: [流程提效, 知识沉淀, 组织协同]
method_tags: [Agent, Harness, 插件化, 证据链, 审批与沙箱]
tool_tags: [TypeScript, Node.js 24.10, MCP, Skills, App Server]
value_stage: 学习理解
risk_tags: [pre-alpha, 无沙箱隔离, 国内可用性未验证, 厂商自报基准, 成本/性能未独立复测]
public_level: public
updated: 2026-12-01
revision_note: 补 Superagent 归属与移植时间线（DeepSeek 原版 vs AGH 增量）
---

# Agnes Harness（AGH）：为"前场交付"（FDE）造的开源 Agent 运行时，把每个客户的差异做成插件

## 1. 这是什么

AgnesAI Labs 于 2026-09-22 开源的 Agent 运行时（Apache-2.0，TypeScript 单体仓库），自述定位是 **FDE（Forward Deployed Engineering，前场交付工程）**：不是做一个通用聊天壳，而是让工程人员进入客户环境，把"业务系统对接 + 可用的界面 + 持续迭代"做成可交付的软件。

核心主张一句话：**模型推理之外的差异都放进插件，由 harness 负责执行、记录与治理，一次交付验证过的能力可以带到下一次交付。**

四层自我比喻（官方架构口径）：

| 角色 | AGH 里的东西 | 状态 |
| --- | --- | --- |
| 大脑 | LLM + 模型适配器插件 | 可用 |
| 小脑 | Agnes Sys1（自家的结构化判断模型，专答"这轮判断对不对"类问题） | 可选插件 |
| 记忆 | Harness 本身：会话历史、任务状态、执行记录、Skills | 可用 |
| 身体 | MHS（自家设备协议，非 MCP），接机器人/工控设备 | 接入中 |

## 2. 原始来源

- 发现入口：许晶晶在打捞处群分享的 GitHub 地址
- 资料本体：https://github.com/AgnesAI-Labs/agnes-harness （README + `docs/guide/why-agh.md` + `docs/reference/limitations.md` 逐份读过）
- 相关：插件市场索引 https://github.com/AgnesAI-Labs/agh-plugin-market ；公开基准 https://agents-last-exam.org/leaderboard ；第三方报道 https://alphasignal.ai/news/agnesai-opens-agnes-harness-to-deploy-ai-agents-in-customer-environments

仓库客观数据（2026-11-30 通过 GitHub API 拉取）：3517 star、360 fork、5 个 open issue、TypeScript 约 5800 万字节；贡献者以中文拼音 ID 为主（`lookfree` 1063、`Onetaway` 724 等），另有 `george-agnes`、`Larryzhang-S`，**判断为国内团队立项**；无任何 release/tag 发布，README 自标 `developer preview (pre-alpha)`。

## 3. 核心观点 / 核心能力

挑出真正有设计含量的七点（其余是常规 Web/CLI/语音能力，不展开）：

1. **一个 App Server 管所有端**：Web、CLI、终端 UI、SDK 共用同一个后端会话。Web 上开的活，终端 `/resume <id>` 接着干，历史、工具记录、结果表都在。这是"人机工作不因端而断"的工程实现。
2. **会话绑定插件版本（pinned code）**：升级插件时，新会话用新代码，**已经在跑的会话继续用旧代码快照**，不打断在途工作；MCP 与 Skills 这类"活资源"则下一轮生效。
3. **外部副作用不承诺 exactly-once**：文档明确写"不确定的外部效果需要先对账（reconciliation）再派发下一次"。这是极少见地在一手文档里承认分布式现实的诚实度。
4. **Trace + 执行证据（fact chain）**：每条模型调用、工具调用、审批动作都进时间线；证据面板只读，且**明确把"外部完成"标为"无真实回执即未知，模型自述不足为证"**；缺失历史显示为 gap，不拿推测填空。
5. **Agent 自造能力 + 人工审核发布**：Agent 起草 Skill/插件 → 自测 → 提交候选 → 人看文件、权限、来源 → 批准发布；provenance 保留"哪个会话起草的、谁审的"。
6. **按角色给界面**：插件可以带前端面板/全栈插件，客服主管和仓管看到的不是同一个屏。
7. **安装即审查**：安装插件前先展示版本、来源、完整性摘要、所需能力、许可证，确认后装载。

## 3.5 关键事实：它是"组装"出来的，内核来自 DeepSeek 的 Superagent

查 `NOTICE` 和 `packages/superagent/README.md` 得到的血缘（这部分决定了怎么评价它）：

| 搬来的东西 | 来源 | 许可 |
| --- | --- | --- |
| `@agnes/superagent`（218 个 TS 文件，默认安装启用） | `deepseek-ai/dsh-superagent-prototype` commit `8c32a9d`，Copyright 2026 **DeepSeek Harness Team** | MIT |
| Cordis / Cosmokit（插件框架内核，`packages/cordis`） | Shigma（Koishi 生态作者）；AGH 实际取的是 **DeepSeek 打过补丁的 `@deepseek-ai/cordis@4.0.2`**，不是 npm 上游 | MIT |
| Computer Use 适配 | **Nous Research**（2025） | MIT |
| Windows ACL / 受限进程启动、tools-web 部分 | DeepSeek | MIT |
| Jev agent loop（`packages/loop-jev`） | JevLoop（parkavenue9639/jevloop） | Apache-2.0 |

`dsh-superagent` 本身是 DeepSeek 今年 10-31 开的研究原型（24.8k star），README 自称"仅供研究参考，非 DeepSeek 官方产品、可能仍有 bug"。它的定位是**一个 GitHub 仓库的主动型编码 agent**：监听 GitHub 与（可选）飞书 → 校验请求人权限 → 每张工单开独立会话与工作目录 → 完成后回原对话（例如提 PR）→ 面板列出"等人处理"的事项。它的工作原则写在 `docs/000-philosophy.md`：**拿最少的人类注意力、给最多的价值；只在被请求或团队规则允许时动手，只在有人必须行动或能用到结果时开口。**

**归属与时间线（2026-12-01 补，GitHub API + NOTICE 一手核实）**：Superagent 是 DeepSeek 的，不是 Agnes 的。AGH 只是把它当默认插件装进来。可核对的三条硬证据：

- AGH `NOTICE` 原文：`Superagent in packages/superagent: ported from dsh-superagent (…commit 8c32a9d…). Copyright (c) 2026 DeepSeek Harness Team. MIT License.`，且每个拷贝文件头带 `Adapted from dsh-superagent (MIT)`。
- 仓库创建时间：AGH `2026-09-22`，dsh-superagent `2026-10-31`（GitHub API `created_at`）。
- 底座 Cordis 的专项考证见同仓 `notes/2026-12/2026-12-01-cordis-plugin-kernel.md`（含 DeepSeek 18 条补丁、AGH 为何不用 npm 上游的原因）。
- 移植提交：`0950793 feat(superagent): port core, policy and store from dsh-superagent`，提交时间 `2026-11-14 06:44Z`——**比 DeepSeek 开源晚两周**。也就是说 AGH 9 月开源时根本没有 Superagent，是看到 DeepSeek 开源后才搬进主干的。对外讲"AGH 有 Superagent 能力"必须带这个时间前提。

对 AGH 的三个判断因此成立：① 它不是原创架构，是把几个开源 harness 组件快速装进一个产品壳；② 功能面铺得比成熟度快得多，pre-alpha 是必然；③ 飞书接入那段是**源码级移植**（同名文件一一对应），不是"原样继承"：AGH 版明显增厚（`feishu.ts` 139→391 行，`feishu-loops.ts` 267→394 行），并额外拆出 `feishu-client.ts` / `feishu-io.ts` / `feishu-setup.ts` / `app/feishu-stream.ts` 和 e2e 测试。

Superagent 的飞书接入（`src/sources/feishu*.ts`）值得单独看：出站消息用稳定幂等键 + 持久化投递标记，崩溃/超时后不重发而是挂起等人工对账；幂等去重挂在"由 message id 派生的 trigger id"上（AGH 版注释原文：`Dedupes by the existing message-derived Trigger id`）；判定"消息已被撤回/群已解散"只接受接口结构化拒绝（code `230011`），不靠文本匹配；回复前先用同一 bot 校验目标会话与消息。**这套设计的作者是 DeepSeek，AGH 是搬运+增厚**——抄的时候去读原版，别把 AGH 的包装当原创。

## 4. 我学到了什么

- **"差异入插件"是交付型 AI 的第一性设计**。做客户化项目的通病是为了一个客户 fork 整个 agent，第二个客户再 fork 一次，能力永远不沉淀。AGH 的做法是把工具、循环、模型适配器、界面、Skills、连接器全部做成可安装单元，站点地址/凭据/策略留配置。这是把"项目制交付"改造成"资产化交付"的具体机制。
- **版本钉住（pinned generation）比"热更新"更贴近现实**。业务方要的是"我这条流程别在我眼皮底下变"，而不是"永远最新"。
- **对账（reconciliation）这个概念可以直接搬到 CRM 回写场景**。写外部系统天然可能"发出去了但不知道成没成"，正确姿势不是重试，而是先查状态再决定。
- **证据链的诚实边界值得抄**：能证明什么、不能证明什么，逐条列在表里（例如"产物引用只证明某次调用返回了这个引用，不证明谁创建了这个可变文件"）。这比"全链路可观测"这类口号有用得多。
- **"小脑"分层**：把"回答结构化判断题"（标题是否还贴题、上一步承诺的动作有没有做）交给一个小模型专管，主模型专注做事。这是很省钱的工程分工。

## 5. 它是否可信，哪些需要验证

- **可信的部分**：仓库真实、活跃（近三月持续提交、issue 有人管）、许可清晰（Apache-2.0，第三方例外在 NOTICE）、文档异常坦白（`limitations.md` 主动列平台差异、Windows 无 L1 沙箱、无像素级验收等）。这种"自己先说缺点"的文档质量本身就是可信度信号。
- **需要打折的部分**：
  - **基准数字是厂商自报**。README 称 ALE（Agents' Last Exam）总通过率 21.7%、总分 42.7。我打开 ALE v1.1 榜单（2026-11-18 更新）Top20 逐行核对，**没有 Agnes 条目**；第 20 名是 Codex + gpt-5-6-luna（30.3% / 50.2%），21.7% 按分数应排在更后面。可能位于榜尾或已归档的 v1.0 榜，**不能作为选型依据**，也未见独立复测。
  - **"不是沙箱"**：普通后端插件是受信任的进程内代码，审批与命令沙箱只覆盖受支持的执行路径。安装第三方插件 = 交出自己的机器。
  - **技术报告写的比代码多（已独立验证）**：issue #677 指出 11 月技术报告 §8.5 称"受治理的 RSI 流水线已实现且有离线测试"，作者在全新副本（8432 blob / 70 包）里搜不到。我把仓库 clone 到本地复核：`playbook` 一词**只出现在 `packages/web-foundation/src/locales/settings.ts` 的界面文案里**，报告引用的 `config-v1.json`、`playbook.json` 全仓库都不存在。这条要在任何引用它的场合提醒。
  - **真实用户反馈集中在踩坑类 bug**（17 个 issue，多数已被内部人修掉，报告质量很高，附版本号、commit、源码行号）：`~/.agh` 权限 0755 就存不了 API Key 且 `agh doctor` 八个检查项全查不出（#421，用户自己读源码定位）；墙上时钟回拨导致 `durationMs` 为负、step 直接失败（#437，同仓库别处已钳位）；`--standalone` 加载不了快照安装的包而 daemon 可以（#434）；daemon 启动失败吞掉子进程 stderr、不写审计（#435）；Windows 私有目录检查要求 `SE_DACL_PROTECTED` 但报错不说人话（#436）；E_ENVELOPE 校验失败丢字段路径导致无法定位（#431）。另有用户尝试在 Android 上跑，结论是无 arm64 预编译、沙箱拒绝 execve、需手工链接 libnode。
  - **pre-alpha**：无 npm 发布、无安装包、明确"不承诺升级"，且新旧版本数据不迁移。唯一例外是 Superagent 这块：它带 `upgrade.ts`，升级时补默认包、保留用户配置、历史损坏则拒绝自动补入——所以"无迁移"只对 AGH 本体成立，别一句话概括整个仓库。
  - **Windows 端到端未验收**；Web 侧只验证过本地回环，未验证公网反向代理部署。
- **已确认的一条**：AGH 内置的 Superagent 带飞书接入（`packages/superagent/src/sources/feishu*.ts`，通过 `lark-cli` 收发，含幂等与回执处理），来源是 DeepSeek 原型；但这条链路属于 Superagent 插件，不是 AGH 核心能力，也没见它对外宣称支持飞书。

## 6. 对个人能力有什么价值

对照自己已经在做的事，这次的价值不是"换一个工具"，而是**拿到别人踩过的设计约束**：

- 我自己那套"贵模型动脑、便宜模型动手"的双 harness + 文档当总线，本质就是 FDE 的低配版。AGH 把缺的那几块补齐了：会话跨端共享、插件版本钉住、能力沉淀后的人工审核发布。
- 它给的"证据链边界表"，正好可以拿来给内部 AI 交付定验收话术：谁能证明什么，什么算 gap，什么必须等外部回执。
- 反面教材同样重要：**一个不做沙箱、不给安装包、不承诺迁移的 harness，无论架构多漂亮都不能进生产**。这条判断标准比任何架构图都值钱。

## 7. 对企业 AI 落地有什么价值

对实施交付这条线，映射关系几乎是照着写的：

| AGH 概念 | 对应到我们现在的痛点 |
| --- | --- |
| 差异入插件 | 每个客户的字段、流程、审批差异，现在靠改配置/写规则散落在实例里，无法复用也无法版本化 |
| 插件版本钉住 | 客户在跑的流程不能因为一次公共能力升级而变行为 |
| 对账后再派发 | CRM/NC 回写失败后的重试策略，现在多半是"报错了再人工补" |
| Trace + 证据面板 | "AI 到底改了什么、谁批的、结果对不对"目前靠人盯，缺可查一手记录 |
| 候选审核发布 | 与成长闭环同构：低风险自动固化、高风险人工过审 |
| 按角色出界面 | 销管、业务员、仓管不该看到同一块屏 |

但要清醒：**它当下是给"会写 TypeScript 插件的交付工程师"用的**，不是给业务人员用的成品。真要用，代价是先有插件开发能力，而不是先有 Agent。

## 8. 可做的小实验

1. **（低成本，先做）写一份"对账优先"的重试规范**：把 AGH 的 reconciliation 口径翻译成 CRM 回写/AI 自动执行的通用规则——不确定成没成，先查状态，禁止盲目重试。不需要装任何东西。
2. **（中成本）插件化颗粒度盘点**：拿一个真实客户需求，试着把"工具、界面、Skills、配置"四类拆开，看在现有平台上哪些能复用、哪些必然客户特有。产出是评估"资产化交付"可行性的物料，不必真写代码。
3. **（高成本，观望）源码跑通**：Node 24.10 + pnpm 10.34.5 + mise，克隆后跑 `examples/fde` 五个教学例子，只看 Tool/审批/Trace 三条链路，验证"证据链"是否真如其文档。**当前不建议投入**，等它出第一个 release。

## 9. 风险和边界

- **安全**：插件非沙箱、进程内受信执行；给生产环境装第三方插件等于开后门。
- **成熟度**：pre-alpha、无 release、不承诺升级与数据迁移；旧环境不能平滑带过来。
- **国内可用性**：文档与生态以英文为主；AGH 本体没有国内 IM 连接器，钉钉/企微均未见。唯一的飞书接入在 Superagent 插件里（移植自 DeepSeek 原型，经 `lark-cli` 收发），属插件能力而非主仓能力，官方也没把"支持飞书"写进卖点。模型侧默认自家 Agnes 模型；国内网络与合规路径未验证。
- **基准可信度**：ALE 分数厂商自报，公开榜单 Top20 未见，未经独立复测。
- **许可证**：主仓 Apache-2.0，但第三方组件与部分示例保留各自条款，商用前需读 NOTICE。
- **公开边界**：本条只涉及公开开源项目与公开榜单，无客户数据与内部信息，`public_level: public`。

## 10. 当前结论

值得学、暂不上手。它是目前看到的、把"客户化交付的可复用性"讲得最具体的一套开源实现——插件化颗粒度、会话版本钉住、证据链边界、候选审核发布这四点，可以直接借到我们的交付方法与验收口径里；但作为运行时它太早（pre-alpha、无沙箱、无发布），而且基准数字尚未被公开榜单证实。**价值在方法论，不在这个仓库本身。**
