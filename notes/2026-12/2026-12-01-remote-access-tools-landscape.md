---
title: 远程控制/远程访问工具全景（2026-12 现状）：商业 SaaS、开源自托管、串流、零信任、手机看电脑
date: 2026-12-01
discovery_source:
  type: 群聊线索
  title: 打捞处｜Airhand 能否平替 UU 远程 → 要求横向调研其他远程工具
  url: https://github.com/sqlpxc/airhand
primary_object:
  type: trend_signal
  name: 远程控制工具生态
  url: https://github.com/topics/remote-desktop
object_type: [open_source_project, commercial_product, trend_signal]
source_type: [GitHub, 官网/仓库文档, 二手横评文章]
business_tags: [ITBP, 运营]
problem_tags: [流程提效, 降风险, 成本]
method_tags: [自托管, 远程运维, 零信任组网]
tool_tags: [RustDesk, CrossDesk, Airhand, Guacamole, MeshCentral, Sunshine, Snug, UU远程, ToDesk, 向日葵, ScreenConnect]
value_stage: 学习理解
risk_tags: [数据安全, 权限, 成本, 稳定性, 软文失真]
public_level: sanitized
---

# 远程工具全景：先分清"你要的是哪一种远程"

所有 star / 许可证 / 最近提交时间为 **2026-12-01 用 GitHub API 实测**；价格和性能数字凡出自中文横评的，一律标为二手口径（这批文章基本是软文，结论互相对立、各自推自己代理的产品）。

## 1. 五类东西常被混成"远程工具"

1. **商业 SaaS 远控**：向日葵、ToDesk、UU 远程、TeamViewer、AnyDesk、Parsec、Splashtop、ConnectWise ScreenConnect。装了就用的账号+验证码模式。
2. **开源自托管远控**：RustDesk、CrossDesk、Airhand、1Remote、Apache Guacamole、MeshCentral、Tactical RMM、neko。链路和账号自己拿。
3. **串流/低延迟游戏向**：Sunshine + Moonlight、Apollo、Parsec。目标是帧率和手柄，不是办公。
4. **零信任 / 组网 / 隧道**：Tailscale、Firezone、Lantunnel、Pangolin。它们不给你界面，只负责"能通"。
5. **移动端体验增强**：Snug / SnugWin、sill、OpenScreens。不自己做远控传输，专门解决"手机上看着像原生"，或者只做 Mac↔iPhone 这一条线。

## 2. 开源/自托管阵营实测数据

| 项目 | Stars | 建仓 | 最近提交 | 语言 | 许可 | 定位 |
|---|---|---|---|---|---|---|
| rustdesk/rustdesk | 132,307 | 2020-09 | 2026-11-30 | Rust | AGPL-3.0 | 自托管远控的事实标准，客户端 + hbbs/hbbr 中继，另有 Pro 付费版 |
| SunshineStream/Sunshine | 44,155 | 2021-12 | 2026-12-01 | C++ | GPL-3.0 | 游戏串流被控端，配 Moonlight 客户端 |
| m1k1o/neko | 22,738 | 2020-03 | 2026-11-30 | Go | Apache-2.0 | 容器里的虚拟浏览器/桌面，WebRTC，适合多人共看同屏 |
| Termix-SSH/Termix | 16,161 | 2024-11 | 2026-12-01 | TypeScript | Apache-2.0 | 自托管服务器管理台（SSH/终端为主，不是画面远控） |
| ClassicOldSong/Apollo | 11,783 | 2024-07 | 2026-05-21 | C++ | GPL-3.0 | Sunshine fork，按客户端原生分辨率串流；近半年没动 |
| kunkundi/crossdesk | 9,890 | 2023-11 | 2026-12-01 | C++ | LGPL-3.0 | MiniRTC/WebRTC，支持 Web 客户端、局域网直连、MCP |
| Ylianst/MeshCentral | 7,795 | 2017-08 | 2026-11-30 | JS | Apache-2.0 | 浏览器版 RMM：远程桌面+终端+文件+唤醒+设备清单 |
| 1Remote/1Remote | 6,170 | 2020-03 | 2026-12-01 | C# | GPL-3.0 | 只是连接管理器/壳，底层还是 RDP/VNC/SSH |
| Saffsanity/sill | 5,223 | 2026-09 | 2026-11-30 | Swift | Apache-2.0 | Mac 的任意窗口实时到 iPhone/iPad，触控+手写笔，无服务器 |
| amidaware/tacticalrmm | 4,576 | 2019-10 | 2026-11-05 | Python | 自定义 | 自托管 RMM 套件（资产/脚本/告警+远控） |
| apache/guacamole-server | 4,063 | 2016-03 | 2026-11-30 | C | Apache-2.0 | 无客户端网关：浏览器直接开 RDP/VNC/SSH，被控零安装 |
| sqlpxc/airhand | 2,025 | 2026-10-31 | 2026-11-29 | Rust | MIT | QUIC + GPU 硬编，最高 120fps，需自建 relay |
| zephyr4123/snug | 1,675 | 2026-11-13 | 2026-11-30 | Swift | MIT | 给 UU/CrossDesk/连连控/向日葵 增强"手机控 Mac"的原生屏 |
| nicocart/snug-win | 145 | 2026-11-17 | 2026-11-29 | C# | MIT | 同上，Windows 版 |

> RustDesk 的数据只作为生态参照列出，**不进入任何推荐**，原因见第 6 节。

补充：`yetone/alma-relay`（612 stars，MIT，给 Alma Remote 自托管中继，手机控桌面）、`burakgon/OpenScreens`（484，MIT，Mac/iPhone/iPad 远控）、`nekohasekai/open-screen-sharing`（486，Kotlin）、`miroslavpejic85/p2p`（4,103，MIT，免安装 P2P 小工具，但 2024-06 后没动）、`firezone/firezone`（9,206，Apache-2.0，零信任访问，不是远控界面）。

## 3. 商业阵营的口径（二手，需以官网为准）

- **UU 远程**：12/1 起免费版 1080P/30 帧/8Mbps，不限时长次数、不排队无广告；4K144、HDR、多屏/虚拟屏/无线副屏归 VIP（年卡 238，老用户五折 119）；SVIP 758 只多全球节点。文件传输、远程开机、麦克风、常规隐私屏、端口映射、终端/CLI 留在免费。
- **ToDesk**：免费版被多家口径写成 80 小时/200 次每月（2026-02 从 120h/300 次下调），付费 158/298/638 三档。
- **向日葵**：免费版不限时长次数，付费 158/298/898-1288 三档，主打信创生态和远程开机硬件。
- 这批数字出自中文横评软文，同一张表在不同文章里互相矛盾，**只能当趋势**：免费额度在系统性收紧，画质档位被切进付费墙。

## 4. 按场景怎么选（结论）

| 场景 | 首选 | 次选 | 别用 |
|---|---|---|---|
| 出门用手机看/控 Mac（跑 Agent、改东西） | Snug + CrossDesk | UU + Snug（Snug 官方适配） | Airhand（macOS 13+ 且 Mac 端短板多） |
| 给业务用户做远程支持（Windows 为主，要留痕） | ScreenConnect | MeshCentral 自建 | Airhand、p2p 这类无账号无审计的；RustDesk（见第 6 节） |
| 内网/合规环境机器互控 | CrossDesk 局域网直连 | Guacamole（浏览器，被控零安装） | 商业 SaaS（链路出网）；RustDesk（见第 6 节） |
| 只在浏览器里协助一次，对方不装东西 | Guacamole | Airhand web console / CrossDesk Web | RDP 直连（要开端口） |
| 高帧游戏/视频串流 | Sunshine + Moonlight | UU VIP / Parsec | 办公向远控（帧率上不去） |
| 只要终端、不要画面 | Termix 自建 | SSH + Tailscale | 任何"远程桌面" |
| 多地办公网打通 | Tailscale / Firezone | Pangolin / Lantunnel | 把远控当组网用 |

## 5. 判断要点（比参数更重要）

1. **分清"传输"和"接入"**：远控软件自己解决穿透和中继；组网工具只解决"能连到"，还要再配 RDP/VNC。两者成本结构完全不同。
2. **自托管的隐性成本是运维**：一台中继机 + 证书 + 放行端口 + 客户端/服务端版本锁死（Airhand 明确协议不兼容）+ 没有客服兜底。省的是订阅费，花的是人力。
3. **企业可用的门槛不在画质**：账号体系、设备分组、审计日志、权限分级、安全认证（ISO27001 之类）、离职回收。开源新项目普遍缺这块，老牌的 MeshCentral / Guacamole / ScreenConnect 才齐。
4. **免费额度收紧是长期趋势**：三家都在 2026 年动手了。所以真正该决策的是"自建中继的能力要不要现在就建起来"，而不是"换哪个免费软件"。
5. **中文横评文章基本是软文**：同一组产品，文章 A 说 ToDesk 第一、文章 B 说向日葵第一，价格表还互相打架。要看只能看官方价目页和官方公告。

## 9. 远程到海外电脑（跨境场景，2026-12-01 补）

**先看物理底线，别信任何"跨境 46ms"的宣传。** WonderNetwork 全球 ping 实测（2026-12-01 抓取，数据每日更新）：

| 线路 | 实测平均 RTT | 距离 |
|---|---|---|
| 上海 → 温哥华 | 177ms | 9,031km |
| 上海 → 美西（Boise／Albuquerque） | 165～168ms | 约 9,800～11,100km |
| 上海 → 美东（波士顿／亚特兰大） | 225～233ms | 约 11,700～12,300km |
| 上海 → 柏林／维也纳 | 168～182ms | 约 8,400km |
| 上海 → 阿姆斯特丹／华沙 | 258～260ms | 约 8,000～8,900km |
| 上海 → 曼谷 | 258ms | 2,893km |
| 上海 → 万象 | 138ms | 2,402km |
| 上海 → 张家口（对照，国内） | 27ms | 1,218km |
| 新加坡 → 北美 | 190～235ms | 约 14,000～16,000km |
| 新加坡 → 曼谷／班加罗尔 | 23ms／38ms | 1,423／3,156km |

两个结论：① 跨境 RTT 的物理下限就在 150～200ms，100ms 是"手感接近本地"的门槛，跨洲永远过不去；② **路由比距离重要**——上海到曼谷（2,893km）要 258ms，比到巴塞尔（9,061km，203ms）还差，说明走的是绕行线路而不是最短路径。所以跨境优化卖的是"线路"，不是"压缩算法"。

**因此跨境选型标准和国内完全不同：**

| 候选 | 跨境适用性 | 说明 |
|---|---|---|
| 海外同区部署 Apache Guacamole | 最推荐 | 国内只开浏览器 443，穿透企业网/防火墙最容易，不依赖 UDP 打洞；被控端零安装 |
| RDP/VNC + Tailscale（DERP 节点放海外） | 推荐 | 区域更新协议，200ms 下敲代码还能忍；组网一次搞定，客户端全平台 |
| 商业带全球节点的（ToDesk 全球节点 / 向日葵全球加速 / UU SVIP 758 / TeamViewer） | 省事但要付钱 | 卖的是打洞 + 骨干线路；数据过第三方，需过公司安全评审 |
| CrossDesk 自建 server 放海外 | 可用 | LGPL 可商用、有 Web 端，但没有跨境线路优化，体验完全取决于你的出口 |
| Airhand | 不适用跨境 | 依赖自建 relay + UDP 4433，跨境 UDP 常被限速/丢弃 |
| RustDesk | 禁用（见第 6 节） | 反诈风控 |
| Chrome 远程桌面 | 不建议 | 依赖 Google 服务，国内可达性不稳 |

**真正的最优解通常不是"选哪个远控软件"**：如果目标是控海外基地（越南、马来西亚）或海外子公司的固定电脑，先走公司已有的 SD-WAN/专线到那个站点，再在专线上跑 RDP 或 Guacamole——链路质量由专线保证，远控软件只负责画面。纯公网 SaaS 跨境只适合临时救急，不适合当日常办公通道。跨境还涉及数据出境合规，企业内使用要走安全审批，不能用个人账号。

**识别软文的快速方法**：凡声称"国内连美西 46ms""跨境延迟 60ms 以内"的，物理上不可能——光纤里光速 20 万 km/s，单程 1 万公里就 50ms，往返 100ms 起步。这类数字基本都是把"中继节点之间的延迟"或者"国内跨省延迟"写成了跨境端到端延迟。

## 6. 合规红线：别碰 RustDesk（2026-12-01 晶晶口径）

晶晶明确要求：不要用 RustDesk，"会被👮找上门"。这条不是口碑问题，是**反诈风控**问题：

- 国内电信诈骗里，"冒充公检法 / 客服 / 杀猪盘"最常用的手法就是让受害人装一款远程控制软件、打开共享屏幕，骗子在另一头直接操作受害人的网银。RustDesk 因为免费、可自建、无需备案、装完就能用，成了这条链里被高频使用的工具之一，于是它在反诈侧被当成了特征。
- 后果是双向的：个人或公司装它，容易被风控标记、被要求说明用途，甚至被上门核查；反过来，凡有人让你"装个远控软件共享一下屏幕"，基本可以直接判定为诈骗。
- 所以本仓库此前"自建 RustDesk 中继"的建议作废：企业远程支持不要走这条路，个人也不要用它当日常工具。

替代路径（按上一节场景表）：企业远程支持走 ScreenConnect 或自建 MeshCentral；内网机器互控走 CrossDesk 局域网直连；对方零安装走 Guacamole。这几条同样要过公司安全评审，别默认合规。

## 7. 待验证

- UU 免费版 30 帧是否在局域网 P2P 下也生效（二手口径，需实测）。
- CrossDesk 的 MCP 实际能做什么程度（官网只说"自然语言让 AI 操作远程设备"，没给工具清单）。
- MeshCentral / Guacamole 在我们网络环境（UDP 受限）下的实际延迟。
- CrossDesk / Airhand 自建中继在跨境链路上的实际延迟（公开资料里没有可信第三方数据）。

## 8. 下一步可做的小实验

1. 一台 VPS 上同时起 CrossDesk server 和 Airhand relay（RustDesk 不测，见第 6 节），同一台被控机、同一个网络，测"装好到能连"各花多久、延迟各多少。
2. 用 Guacamole 做一次"对方什么都不装、浏览器直接进"的协助，记录体验和权限配置成本。
3. 在 Mac 上用 Snug + CrossDesk 复现"手机看 Mac"的完整流程，与 UU + Snug 对比手感。
