---
title: Reveric（幻界）：Agent 原生的创作工作台 —— 把专业软件变成 agent 的手脚
date: 2026-11-30
discovery_source:
  type: 群内资料线索
  title: Reveric（幻界）Agent 原生的创作工作台
  url: https://github.com/looplj/reveric
primary_object:
  type: 开源桌面应用 + Agent 运行时
  name: Reveric（幻界）
  url: https://github.com/looplj/reveric
object_type: [open_source_project, commercial_product]
source_type: [GitHub, 官网, 群聊线索]
business_tags: [市场, ITBP, 个人能力]
problem_tags: [内容生产提效, 知识沉淀, 流程提效]
method_tags: [Agent, 多模态生成, Skill, MCP]
tool_tags: [Reveric, Flutter, AGPL]
value_stage: 可小实验
risk_tags: [版权, 数据安全, 成本, 合规, 国内可用性]
public_level: sanitized
---

# Reveric（幻界）：Agent 原生的创作工作台

## 1. 这是什么

一个本地优先、以 Agent 为核心的桌面创作工作台，一条链路打通「长篇小说 → 剧本改编 → 分镜画布 → 3D 导演台 → 6 轨剪辑 → 成片导出」。作品数据存在本机 SQLite，模型用你自己的 Key（BYOK）。

**先纠正一个常见误传：它是 Flutter/Dart 做的，不是 Electron。** 仓库语言统计 Dart 占 41.4 MB（绝对主体），另有 Rust 1.3 MB（cargokit 原生插件）、JS 3.6 MB（网站/插件 SDK）。发布物是 macOS arm64 `.dmg`、Windows `.exe`、Android `.apk`，AGENTS.md 里声明支持 Windows/macOS/Linux/Android 四平台。

## 2. 原始来源

- 发现入口：学习资料群贴的 GitHub 链接
- 仓库本体：https://github.com/looplj/reveric （AGPL-3.0，默认分支 `unstable`）
- 官网 / 作品展映：https://reveric.app ，https://reveric.app/#gallery
- 实查数据（2026-11-30 通过 GitHub API）：创建于 2026-10-22，1080 star / 259 fork / 4 open issue，最后推送 2026-11-27，最新版 v0.10.7（2026-11-27），近一周内连发 v0.10.3–v0.10.7 五个版本
- 贡献结构：仓库创建者 looplj 一人 267 commits，其余 4 人合计 11 commits —— **实质是单人主导项目**
- 许可证：AGPL-3.0 + Section 7 附加条款（衍生版本必须保留 "Based on Reveric by looplj." 署名与原始项目链接、并标注改动），另提供商业授权通道（NOTICES 内邮箱）

## 3. 核心能力（读代码核到的部分）

工作台五块，都同时向人和 agent 开放：

| 模块 | 人的用法 | agent 的用法 |
|---|---|---|
| 小说 | 树状大纲、自动保存、历史快照、专业排版 | 读前文与设定写/改章节、建人物势力伏笔、核连续性 |
| 剧本 | 影视标准排版（场次/动作/角色/对话/转场/字幕），左原著右剧本对照 | 跨作品读原著、拆剧集场次、写台词与动作 |
| 无限画布 | 分镜节点、定妆照、生成素材集中管理 | 按剧本铺分镜、写提示词、批量调图像/视频模型 |
| 3D 导演台 | 布景摆位、机位运镜、时间轴预演 | 布置机位切镜、抽帧检查构图 |
| 剪辑台 | 6 轨时间线（视频/叠加/对白/音效/音乐/字幕）、分割修剪、导出成片 | 素材上轨、分割修剪、加字幕、分离音频、调画幅、渲染预览 |

运行时实现（`lib/shared/agent/`，全部实存）：

- `agent.dart`（84 KB）+ `agent_orchestrator.dart` + `round_assembler.dart`：多轮工具调用循环与任务编排
- `agent_tool_dispatcher.dart`：工具定义与调度抽象（ToolDef 含 name/description/inputSchema），运行时只依赖接口不依赖实现
- `tool_approval.dart` + `tool_permission_gate`：**按会话冻结工具入参**的一次性审批，可「保存为规则」，一条 tool call 内多个操作各自独立排队审批
- `loop_detector.dart`：死循环检测；`token_estimator.dart`：上下文预算
- `agent_context_manager.dart`：按需检索整部作品，而不是把设定塞进对话框
- `agent_hook.dart` / `hooks/`：运行前后钩子；`surrogate_carry.dart`：字符兼容（CJK 场景细节）
- 工具寻址规则写在自己的 `.agents/rules/tools_path.md`：**所有持久化实体统一返回自身 id，path 只用于寻址、id 用于身份**；字段级读取必须只返回该字段原始值，不许打包

扩展能力：Skill（`assets/official_skills/` 里是写作方法论：世界观设定、人设设计、黄金三章、章节节奏、长篇连续性、去AI味；`assets/bundled_skills/` 里是工具型：canvas-composition、media-editing、story-continuity 等）+ MCP + 插件（`plugins/`，SDK 开源在宿主仓，插件本身在独立的 `reveric-plugins` 仓）。

## 4. 我学到了什么

1. **Agent-native 的产品形态不是「聊天框旁边挂编辑器」，而是「每个专业模块都以工具形式开放给 agent」**。人用的面板和 agent 调的工具是同一套，因此 agent 做的每一步人随时可以接过来。这句话听起来像营销，代码里是真成立的设计。
2. **把「一致性资产」做成显式数据层**：人物、势力、伏笔、地图、关系图谱是独立实体并带 id，agent 通过路径去查。这是长篇连续性和短剧角色一致性的工程解法 —— 一致性不靠更长 prompt，靠可寻址的资产库。
3. **审批模型值得抄**：入参冻结 + 一次性放行 + 可存规则 + 单次调用内多操作独立排队。比「弹一个确认框问你要不要继续」严谨一档。
4. **方法论以 Skill 形式常驻**：文风、视角、禁忌写成规则让 agent 长期遵守。「黄金三章」「去AI味」这类写作经验落成文件而不是 prompt 片段，这和我们的 Skill 路子同源，可以直接对照它的目录结构与触发描述写法。
5. **工程侧也值得看**：仓库自带 `.agents/`（rules 路由表 + 24 个工程方法论 skill：tdd / grill-me / handoff / worktree / debug / patrol）+ `.agents/postmortem/index.md` 事故复盘归档。把「怎么和 AI 一起维护这个代码库」的约定写成仓内文件，是同类项目里少见的完整度。

## 5. 它是否可信，哪些需要验证

一手核到、可以当事实用的：
- 项目真实活跃：5 周内从 0 到 0.10.7，单周 5 个 release，4 个 open issue 说明维护响应跟得上
- README 宣称的五大模块与 agent 工具化，在代码目录、agent 运行时文件、工具寻址规则里都能对上，不是纯 PPT 项目
- 本地优先 + BYOK 属实：无云端作品存储，模型直连官方或自建网关

需要打折的：
- 官网首页仍写「免费下载 v0.7.0」，仓库已 0.10.7 —— 官网更新滞后，版本信息以 Releases 为准
- README 的模型清单（Seedream/Seedance/Wan/Kling/GPT Image 等）是「协议可接」的宣称，不等于每个渠道都实测过；实际能力取决于你手里的 Key 和渠道
- 「一句话从原著走到成片」是营销表达。真实交付质量取决于模型，且第 6 步「抽帧检查画面」仍需要人验收
- 1080 star / 5 周属高增速，但项目只有 5 周、单人主导 267 commits，**长期维护与 bus factor 未知**
- 插件生态在独立仓库，外部看不到实现，宣称的扩展能力暂无法核

## 6. 对个人能力有什么价值

- 这是目前少见的「agent 真的能操作专业软件」的完整开源样本：工具抽象、审批、循环检测、上下文预算、子 agent、hook 全都摆在明面上，比读框架文档直观。
- Skill 分层思路可复用：把「领域方法论」（写作/制片）和「工具用法」（画布/剪辑）分成两套 skill 目录，不要混在一层。
- 可以照它的 `tools_path.md` 思路审视我们自己的 agent 工具设计：实体 id 与寻址 path 分离、字段级读取不许打包，这两条直接治「agent 读回来一堆冗余字段」的老毛病。

## 7. 对企业 AI 落地有什么价值

真正可搬的是**拓扑**，不是这个 App：

1. **业务模块工具化**：把「写剧本 / 铺分镜 / 上轨剪辑」换成我们自己的「出报价 / 建档 / 走审批 / 生成报告」，每个动作都有 schema、有执行结果、有回滚，agent 才有手脚。这是 agent 落地最容易被跳过的一层。
2. **一致性资产库**：短剧要角色一致，我们要客户/产品/口径一致 —— 都是同一件事：把易漂移的事实做成可寻址实体，而不是每次重新灌进上下文。
3. **审批与改动可见**：入参冻结 + 可存规则 + 改动记录可回滚，是让业务方敢把真实数据交给 agent 的前提。

市场/内容生产侧：短剧、漫剧、产品视频这类「高频、模板化、要求角色与品牌调性一致」的内容，正是这类工作台的最佳靶区。但要分清「雷达观察」和「待试点」—— 目前只到「值得跑一次端到端压测」的阶段。

## 8. 可做的小实验

- **端到端压测（1 人 1 天）**：装 v0.10.7（macOS arm64），接自建 OpenAI 兼容网关，跑一条 30 秒产品短视频：写 1 场剧本 → 拆 4 个分镜 → 生图 4 张 → 生成 2 段视频 → 上剪辑轨导出。记录每步耗时、失败重试次数、token/视频生成费用、成片可用率。
- **Skill 对照（半天）**：把 `assets/official_skills/` 里「黄金三章」「去AI味」「长篇连续性」三份抽出来，对照我们现有 skill 的写法，看方法论类 skill 的触发描述与约束表达有什么可借的。
- **工具设计自查（半天）**：拿它 `tools_path.md` 的 id/path 分离规则，过一遍我们自有 agent 工具，找出还在返回冗余字段或不稳定寻址的地方。

## 9. 风险和边界

- **许可证是最硬的限制**：AGPL-3.0 + Section 7 附加条款，衍生版本必须保留署名与原始链接、标注改动。企业内部自用问题不大；**嵌进自有产品或对外分发必须走商业授权**，不能当「免费开源随便改」。
- **「本地优先」不等于零外联**：代码里 `app_activity_reporter` 会上报 app 启动与供应商链接点击到 `https://anonymous-api.reveric.app`，带 device_id，且**首次使用默认开启**（`anonymous_reporting_providers.dart` 注释：首次使用默认开启）。公司机器上用之前先关掉匿名上报。
- **联盟返佣是它的变现方式**：README 与设置页的供应商入口带返佣参数（88api `aff=5q8X`、infistar `aff=FQHYXMMS`、apikey.fun `aff=axonhub` 等）。这些聚合渠道的意思是作品正文会经过第三方网关 —— **产品未发布内容、IP 素材不要走聚合渠道**，走官方直连。
- **内容合规**：短剧/漫剧涉及真人形象、版权 IP、平台审核规则，AI 生成的定妆与视频片段对外发布需过市场部与法务口径，别默认可直接发。
- **成本不可控点**：视频生成按秒计费，一次「铺分镜 + 批量生成」很容易几十上百次调用；试用时先给额度上限。
- **项目阶段**：5 周新项目、单人主导，别把它当生产级基础设施。

## 10. 当前结论

**value_stage：可小实验。**

值得关注的不是「AI 写小说/短剧」这个题材，而是它把 agent 做成专业软件操作者的一整套工程实现：模块工具化、一致性资产可寻址、入参冻结审批、改动可回滚、方法论以 skill 常驻。这套拓扑对内部 agent 建设有直接参考价值。

企业侧动作建议：先做单条产品短视频的端到端压测（含成本与可用率），拿到真实数据再谈是否扩大；**不建议现在采购或做嵌入式改造**（AGPL + 附加条款 + 单人维护 + 项目仅 5 周）。
