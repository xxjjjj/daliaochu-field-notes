---
title: Cordis：DeepSeek Harness 底下那颗插件内核，论文很漂亮，工程坑要买家自己补
date: 2026-12-01
discovery_source:
  type: 群聊线索
  title: 打捞处群内讨论 Agnes Harness 的拼装血缘，追问真正的底座 Cordis
  url: https://github.com/cordiverse/cordis
primary_object:
  type: open_source_project
  name: cordiverse/cordis
  url: https://github.com/cordiverse/cordis
object_type: [open_source_project, methodology]
source_type: [GitHub, 论文, 官网/官方文档]
business_tags: [产品, ITBP, AI 工程化]
problem_tags: [流程提效, 知识沉淀, 组织协同]
method_tags: [插件化, Agent, Harness, 依赖注入, 生命周期治理]
tool_tags: [TypeScript, Node.js, Koishi, DeepSeek Harness]
value_stage: 学习理解
risk_tags: [rc 阶段 API 不稳, 单点维护, 上游与 vendor 分叉, 生态偏机器人场景]
public_level: public
updated: 2026-12-01
revision_note: 首版；一手核验 GitHub API、npm、vendor 补丁清单、arXiv 与源码行数
---

# Cordis：DeepSeek Harness 底下那颗插件内核，论文很漂亮，工程坑要买家自己补

## 1. 这是什么

一句话：**它是一个管"插件装满之后还能干净卸掉"的 TypeScript 内核**，本身不做业务，只提供三样原语 —— 依赖声明、可逆副作用、配置即插件树。名字取自拉丁语 cor（心）。

出处链条（这条链是理解它价值的前提）：

- 2019 年在聊天机器人框架 **Koishi** 里长出来（当时的需求很土：机器人连着 Telegram/Discord 的长连接，装个插件不能重启进程）；
- 2022-05 独立成库、MIT 开源（`cordiverse/cordis`）；
- 2026-08 DeepSeek 发布 Harness 时把它**以源码 vendor 的方式搬进主仓**（不是 npm 依赖），并和作者合作发了一篇形式化论文《A Programming Paradigm for Spatiotemporal Composability》；
- 2026-09 起又顺着 DeepSeek 的补丁版被 Agnes Harness 二次搬家（见 §5）。

所以"DeepSeek 发明了插件化 harness"这个说法不准：**架构是别人四年前做的，DeepSeek 是最大买家 + 补丁贡献者 + 论文合作方。**

## 2. 原始来源

- 发现入口：打捞处群讨论 AGH 的拼装血缘，追问"真正的底座是谁"
- 资料本体：https://github.com/cordiverse/cordis （`clone` 到本地逐文件读过 `packages/core/src`）
- 官方文档：https://deepseek-harness.github.io/deepseek-harness/reference/cordis-primer （注明"official documentation is still under construction"）
- 论文：https://arxiv.org/abs/2608.25512（2026-08-26 提交，作者 Shi Yifan / Zhang Wei / Cui Tianyi），代码在 https://github.com/cordiverse/paper
- 一手对照物：DeepSeek Harness 的 `vendor/README.md`（补丁清单）、Agnes Harness 的 `packages/cordis/VENDORED.md`（二次搬运说明）

仓库客观数据（2026-12-01 用 GitHub API + npm registry 拉取）：

| 指标 | 值 |
| --- | --- |
| star / fork / open issue | 10,098 / 646 / 70 |
| 创建 / 最后推送 | 2022-05-17 / 2026-11-30 |
| 最新 release | `v4.0.0-rc.14`（2026-11-25），**全部是 rc 系列，无正式版** |
| npm `cordis` 近 30 天下载 | 271,063（同期 `koishi` 24,379） |
| 核心代码量 | `packages/core/src` 9 个文件 **2,397 行** |
| 核心运行时依赖 | 只有 `@standard-schema/spec` + `cosmokit`，无 Node 专有模块 |
| 贡献者分布 | `shigma` 640 commits，第二名 17 |

README 原话：**"Cordis is under active development. The API is not yet stable and may change without notice."**

## 3. 核心能力（翻成人话）

它只解决三个具体问题，每个都能对着源码指出来：

1. **插件声明"我需要什么"，框架自己算加载顺序。**
   插件写 `inject: ['tools', 'llm']`，服务没起来它就停在 `PENDING` 等着（`FiberState` 有 `PENDING / LOADING / ACTIVE / FAILED / DISPOSED / UNLOADING` 六态）；被依赖的服务被卸掉，依赖它的插件自动跟着卸；服务实现被换掉，只重启真正声明了它的那些插件，别的不动。
   → 效果是：**启动顺序从"写死在启动脚本里的清单"变成"运行时按依赖图求解"**，新增插件不用去改别人的编排代码。

2. **所有副作用必须成对交出来，卸载才能真收干净。**
   注册类动作一律走 `ctx.effect(() => { 干正事; return 清理函数 })`，清理函数进该插件的处置栈，卸载/热重载时**倒序**执行。忘了返回清理函数 = 资源泄漏，且框架不管兜底。这是它区别于普通依赖注入框架（NestJS/InversifyJS 那类装饰器路线）的地方：那边管"怎么把对象递给你"，这边管"撤销的时候怎么还回去"。

3. **配置文件就是插件树。**
   `@cordisjs/loader` 把配置解释成 entry 树（每个 entry 有稳定 `id`、`disabled` 开关、`config`、可嵌套 group），运行时可增删改挂载；代码热替换交给 `@cordisjs/hmr`（依赖 Node 私有模块缓存实现，非标准机制）。

设计目标叫**路径无关性**：系统的最终状态只取决于"当前启用了哪些插件"，跟这些插件以什么顺序、经历几轮装卸到达这个状态无关。论文把它形式化成"可逆效果（revertible effects）+ 反应式余效果（reactive coeffects）"，两个维度分别对应"卸载能收回"和"依赖能自动响应"。

## 4. 关键一手发现：两个大买家在同一个文件上打补丁

这是本次调研最有信息量的一点，比论文本身有价值。

**DeepSeek 侧**（`vendor/README.md`，共 18 条 `P` 类补丁，pin 在 `4.0.0-rc.12`，上游此时已到 rc.14）：

> **P2 · `cordis/src/fiber.ts` lifecycle hardening**: locally closes **three reentrant disposal gaps**. An effect's owner-list wrapper is registered before its setup body runs… Effect creation is rejected while the owner is `UNLOADING`… Child fibers register and receive their parent-owned disposer before `internal/plugin` publication…

后面 P7/P8 又改了配置访问与 volatile config（涉及 core、cosmokit、schemastery、loader 四层），P9–P13 改 loader 的模块标识与解析，P14–P18 改 http 与 fetch-file。

**Agnes 侧**（`packages/cordis/VENDORED.md`）写得更直白：它**不用 npm 上的 `cordis`**，取的是 npm `@deepseek-ai/cordis@4.0.2`（即上面那份打过补丁的 DeepSeek 版），理由原文是——

> 源版本包含已在生产浏览器端验证过的 **fiber 重入卸载修补**

并且自己在此之上又叠了 10 条修改（带 Host-only 子路径、mounting 窗口、provide waterfall 等）。

**这说明什么**：论文把"可逆副作用 + 路径无关"证明得很干净，但**实现层的"卸载过程中又被卸载/又在注册"这类重入时序问题，上游 rc 版没闭合，得大买家自己补**。两个团队都动了 `fiber.ts` 同一个文件，还各自维护一份分叉 —— 换句话说，今天真实在生产里跑的"cordis"，至少有三个版本（上游 rc.14、DeepSeek 的 rc.12+18 补丁、Agnes 的 DeepSeek 版+10 修改）。

顺带纠正一个容易被二手文章带偏的点：网上说 Shigma 现任职 DeepSeek-AI，arXiv 上并没有列单位，论文作者名单只能证明"合作"；**团队归属属二手信息，不外推。**

## 5. 我学到了什么

- **评价插件框架的标准要换。** 不看 API 好不好看、插件多不多，看三件事：卸载能不能真收回、依赖变化能不能只重载受影响的、配置能不能当数据存和回放。这三条决定了它能不能撑"会自我改造的 Agent"。
- **"声明需求"和"接收注入"不是风格差异，是失败模式差异。** 传统 DI 在启动那一刻把对象递给你就完事；服务后来被换掉，你手里还是一个旧引用。声明式依赖让插件在被依赖项变化时跟着重建，这是长期运行系统必须要的。
- **版本钉住 + 补丁日志，比"永远跟最新"专业。** DeepSeek 宁可维护 18 条补丁也要钉住一个自己审计过的 commit，这就是"生产级"和"尝鲜级"的分界线。
- **论文漂亮 ≠ 代码干净。** 形式化证明的是模型层的性质，工程层的时序 bug 照样要人肉补。看一个开源项目时，"谁在用自己的 fork"比 "star 多少"更能说明问题。

## 6. 对个人能力有什么价值

- 这套"副作用必须成对"的纪律，可以直接搬到我做的任何自动化上：**没有撤销动作的写操作，不允许自动化执行**。这比事后审日志有效得多（审的时候错已经发生了）。
- "配置即插件树"给了我一个现成的思考工具：把客户化差异写成可开关的 entry，而不是散在各处的 if 分支。
- 反面教训同样有用：一个核心 2,400 行、单作者 640 commits、还在 rc.14 的框架，能被两家公司选作底座 —— 说明**时代选底座看的不是成熟度证书，是设计对不对**。但反过来说，选它的人也都做好了"自己养 fork"的准备。

## 7. 对企业 AI 落地有什么价值

| Cordis 的机制 | 我们现在的对应痛点 |
| --- | --- |
| 依赖声明 + 自动启停 | 客户个性化需求现在是改配置/加规则/写脚本，没有"装载"概念，改一处不知道影响谁 |
| 可逆副作用（effect + disposer） | AI 自动执行的动作（回写 CRM、发消息、改单据）没有配套撤销动作，出错只能人工补 |
| entry 树 + 环境 overlay | 同一套能力在不同客户/不同环境下的差异，没有版本化、可回放的表达方式 |
| vendor + 补丁日志 | 我们引第三方组件时多数没有"改了哪几行、为什么改、升级时怎么重放"的记录 |

但要清醒：**它服务的是"会写 TypeScript 插件的工程师"**。我们的载体是销售易、飞书、RPA，短期不可能换成这套运行时。可迁移的是**纪律**（可逆、依赖声明、配置即数据），不是代码。

## 8. 可做的小实验

1. **（低成本，先做）写一条"可逆写操作"规范**：任何 AI 自动写外部系统的动作，必须同时定义撤销/对账动作；没有的一律降级为"生成建议，人点执行"。不需要装任何东西。
2. **（低成本）半小时手感验证**：`npm create cordis` 起一个空项目，只验证两件事 —— 缺依赖时插件是否真停在 PENDING、停掉提供方后消费方是否自动卸载。验证完即弃，不进任何生产环境。
3. **（中成本）最小三方实验**：一个假 CRM 服务插件 + 两个消费插件，替换服务实现，观察是否只有依赖者被重载。产出是"依赖驱动重载到底值不值"的判断材料。
4. **（不做）生产评估**：现在没有理由把任何内部系统往 rc 框架上搬。

## 9. 风险和边界

- **单点维护**：`shigma` 640 commits，第二名 17。项目健康度高度依赖一个人。
- **API 不稳**：全部是 `4.0.0-rc.*`，三个多月出了 14 个 rc，README 自己写"可能无预警变更"。
- **上游与买家分叉**：社区实际在跑的多半是 DeepSeek 打补丁的那份（Agnes 明确说它不用 npm 上游）。意味着"文档说的行为"和"生产跑的行为"可能对不上，排查问题要先确认是哪一份。
- **热替换机制非标准**：`@cordisjs/hmr` 依赖 Node 私有模块缓存，换个运行时（Bun/Deno/浏览器）语义要重新验证。
- **生态错位**：主要存量生态是 Koishi 的聊天机器人插件，不是 Agent 工具链。"4000+ 社区插件"这个数字来自论文自述，本次未独立核验，只能当参考。
- **论文与实现的鸿沟**：重入卸载问题需要买家自己补（§4），这是最实际的采用成本。
- **公开边界**：全部是公开开源项目、公开论文与公开仓库文件，不含客户数据或内部信息，`public_level: public`。

## 10. 当前结论

**它是一个设计正确、工程还在补的内核，值得学它的三条纪律，不值得现在选它做底座。**

- 值得学的：依赖声明代替顺序编排、副作用必须可逆、配置即插件树、版本钉住 + 补丁日志。
- 值得警惕的：rc 阶段、单作者、上游与买家三分叉、重入时序坑要自己补。
- 对 AGH 那条线的意义：现在能明确说清 AGH 的地基是**别人四年前的框架 + DeepSeek 的补丁版**，它自己重写的是会话与执行层。这个血缘判断，比争论"谁抄谁"有用。
