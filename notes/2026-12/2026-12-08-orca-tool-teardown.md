---
title: Orca 工具拆解——它到底是个什么东西、怎么跑起来、能接到我们哪一层
date: 2026-12-08
discovery_source:
  type: 群聊线索
  title: 打捞处群关键词 "orca"
  url: https://orca.dev
primary_object:
  type: open_source_project
  name: Orca (Stably AI)
  url: https://github.com/stablyai/orca
object_type: [open_source_project, tool_evaluation]
source_type: [官方文档, GitHub API, 官网]
business_tags: [ITBP, 个人能力, 管理]
problem_tags: [流程提效, 组织协同, 知识沉淀]
method_tags: [Agent, Agent 编排, 自动化, Vibe Coding]
tool_tags: [Orca, Claude Code, Codex, Hermes Agent, OpenClaw, Feishu]
value_stage: 学习理解
risk_tags: [数据安全, 权限, 成本, 国内可用性, 热度≠稳定]
public_level: public
---

# Orca：把“任务”和“终端窗口”解耦的那一层

> 本文只用官方文档 + GitHub API 实测（2026-12-08）。上一张卡（`2026-12-08-orca-400-tasks-operating-method.md`）讲的是梁津晶的个人工作方法，本文只讲工具本身。

## 1. 形态与版本

- 桌面应用（Electron，TypeScript，MIT），不是 SaaS。仓库 `stablyai/orca`，2026-03-17 建，163,082 ⭐ / 10,482 fork。
- 当前稳定版 **v1.4.299**，发布 2026-12-08 10:23 UTC——确实日更。macOS dmg 约 267 MB，另有 Windows 安装包、Linux AppImage/deb/rpm、`orca serve` 服务端包、iOS/Android companion。
- 平台要求：**macOS 13.4+**、Windows 10/11 x64、Linux。装法：`brew install --cask stablyai/orca/orca`。
- 首次启动会：要家目录访问权限、问是否导入 `~/.claude` / `~/.codex` / Ghostty 配置、落到空白首页让你加第一个仓库。

## 2. 核心模型：一个任务 = 一个 git worktree

不是“一个大聊天框”，而是把 git worktree 变成界面上的基本单位：

- 每个任务有自己的 worktree（磁盘上的独立 checkout）、自己的分支、自己的 agent 终端、自己的浏览器标签。
- 生命周期固定五段：**Create**（任务名 + from ref + 可选关联 GitHub/Linear/Jira/GitLab）→ **Work** → **Review**（对 from ref 的 diff、带批注的 AI diff、归属追踪）→ **Ship**（commit/push/开 PR/等 checks，全在界面内）→ **Archive/Delete**（连 worktree 带分支一起清）。
- worktree 创建在后台跑，不阻塞；支持父子 worktree（一个顶层任务下挂 N 个子任务，这是“20 个 PR 同时 review”的实现方式）。
- 项目级配置 `orca.yaml`：setup 脚本、默认标签页、共享目录（`node_modules`、`.cache`）、`environmentRecipes`；`.worktreeinclude` 负责把 `.env` 这类被 ignore 的文件拷进新 worktree。这两份文件提交进仓库，团队共享同一套规则。

## 3. 支持的 agent（这是它最大卖点，也是最大风险）

- 内置选择器预配了 40+ 个 CLI agent：Claude Code、Codex、Cursor CLI、OpenCode、Pi、Kimi、Qwen Code、CodeBuddy、Antigravity、DeepSeek Harness、ZCode、Gemini、Copilot CLI、Aider、Goose、Amp、Cline、Devin、Droid、**Hermes**、**OpenClaw**……原则上“任何 CLI agent 都能跑”，选择器只是替你起进程。
- 状态钩子（working / waiting / done）对 Claude Code、Codex、Muse、Pi、OMP、ZCode、Antigravity、Qoder 等有深度集成，其余靠终端状态推断。
- **默认权限是 Yolo**：新启动会给每个 CLI 预填绕过确认的开关（Claude 的 `--dangerously-skip-permissions`、Codex 的 `--dangerously-bypass-approvals-and-sandbox`、Hermes 等的 `--yolo`）。官方理由是“worktree 是一次性的”，可在 **Settings → Agents → Agent Permissions** 改回 Manual。

## 4. 能被脚本调起来（CLI 与自动化）

`orca` CLI 随桌面应用安装，能力远超“开窗口”：

| 域 | 命令示例 | 用途 |
|---|---|---|
| worktree | `orca worktree create --repo id: --name fix-login --issue 123 --json` | 用脚本/Agent 建任务 |
| terminal | `orca terminal send/wait --for tui-idle` | 给正在跑的 agent 追加指令 |
| orchestration | `orca orchestration run-create / task-create / worker-start --agent codex` | 结构化多 agent：Run（命名空间+收件箱）、Task（pending/ready/dispatched/completed/failed/blocked）、Dispatch、Message、Decision gate；支持嵌套 worker（默认深度 4） |
| automations | `orca automations create --trigger weekdays --time 09:00 --prompt "..." --precheck "gh pr list ..."` | 定时任务，带前置探针、错过宽限、运行历史 |
| browser / emulator | `orca goto / snapshot / click`、`orca emulator tap` | 让 agent 自己开浏览器、开 iOS 模拟器验页面 |
| artifacts | `orca artifacts share` | 把 HTML/Markdown 发成可看链接（默认关闭，需 opt-in） |

另外 `npx skills add https://github.com/stablyai/orca --skill orca-cli` 能把这套命令装成 agent 的 skill，让 agent 自己调度自己。

## 5. 跑在哪（不是只能跑在笔记本上）

| 模式 | 谁拥有机器 | 适合 |
|---|---|---|
| 本地 | 你 | 日常迭代 |
| SSH target | 你/团队 | 已有开发机、GPU 机、VPS |
| Remote Orca Server（`orca serve` + Tailscale 配对） | 你/团队 | 常开运行时，手机/浏览器/自动化共用；笔记本睡了 agent 还在跑 |
| Cloud VM / per-workspace 环境 | 你自己的云账号（BYO） | 每个任务一个一次性沙箱 |

官方明确：不卖托管 VPS，远程模式永远用你自己的机器和云账号。

## 6. 它和 Hermes 的接口（对我们最关键）

- Orca 的 **Chat 视图通过 `hermes acp`** 与 Hermes 通信，要求 Hermes **≥ 0.23.0**。也就是说小马可以被 Orca 当成一等公民 agent 调起来，不是当成黑盒终端。
- 权限三档映射到 Hermes 自己的审批：Ask for approval / Accept edits / Full access；Orca 从不给 Hermes 加 `--yolo`。
- `/compact` 映射 Hermes 的 `/compress`；`/clear` 开新会话。
- Gateway 注意：一个 profile 的 gateway 被所有 chat 共用，Orca 会把每个 chat 的 Orca 身份注入给工具（`orca bot`、`orca slack` 等按发起 chat 的身份执行），需要 Hermes ≥0.23.1 + 打开 Orca 的 Hermes 状态钩子；换 profile 后要重启 Orca 或开关钩子。
- 已知限制：Hermes 的提问工具不能过 ACP（不能弹多选）、`delegate_task` 子 agent 只显示调用不显示卡片、Session History 还不列 Hermes 0.23 的会话。

## 7. 飞书怎么接（两条路，一条已能用）

1. **社区插件（当下可用）**：`orca-community-plugins` 里已有至少 4 个飞书桥——`yakwu/orca-feishu-bots`（Feishu Bots）、`aliuda/orca-lark-bot`（Lark Bot Bridge）、`evanbiz08/feishu-agent-bridge`、`williamscohen/feishu-bridge`。前两个的做法是**用 WebSocket 长连接把飞书自建应用的 bot 桥到本地 Orca Bot**，需要 Orca ≥ 1.4.248；装法是在 Settings → Plugins 添加社区 marketplace 后搜索安装。插件权限声明为“普通程序：可读文件、联网、执行其他程序”，Orca 安装前会询问，但官方明说**没有人工审核**。
2. **原生连接器（在途未发布）**：issue #45103、draft PR #45283、待评审 PR #49809（群聊路由 + 流式卡片），都还没合。

## 8. 限制与风险清单

- **默认 Yolo 权限**：装完不改设置，agent 在你的机器上执行命令不问。团队推广前必须先锁 Manual + 限定仓库。
- **Bot 走 Orca 云**：Slack/GitHub/Linear/webhook 的请求经 Orca Cloud 中转（请求文本最多留 1 天、webhook body 最多 7 天）；遥测走美国 PostHog（可用 `DO_NOT_TRACK` / `ORCA_TELEMETRY_DISABLED` 关）。
- **MCP / 命令服务器的环境变量明文存放**。
- **只擅长代码仓库**：核心抽象是 git worktree。CRM 配置、表单、审批流这类不在 git 里的工作，用不上它的隔离与 diff。
- **平台门槛**：macOS 13.4+。本机（macOS 12.7.6）装不了；要试得换机器。
- **热度 ≠ 稳定**：日更、issue/PR 各数千，企业版 SOC 2 只是 readiness。

## 9. 判断

- 值得装一台试：它是目前把“多个编程 agent + 任务状态 + 会话恢复 + 可脚本化”做得最完整的一个，正好补“驾驶舱”缺的那层。
- 不适合直接给实施组当日常工具：组里的活主要在 CRM 后台和多维表格，不在 git 仓库里。
- 最小验证路径（约 30 分钟）：装 → 锁 Manual 权限 → 导入一个小仓库 → 建 2 个 worktree 跑 Claude Code 和 Codex → 看状态是否真的能一眼分清“在跑/卡住/做完” → 再用 `orca orchestration` 跑一个两 worker 的小任务 → 最后才考虑飞书插件桥。
