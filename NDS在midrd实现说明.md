# 第一组 midrd 实现说明

> 面向其他组和接手者的轻量说明。
> 对应分支 `feat/midr-group1-midrd` 提交 `e506fe9ffc`（2026-09-30：三方集成分支 `3ab3e1c592` 加第一组
> 虚链路两个提交）。
> bgpd 版的旧说明见 [MIDR NDS 说明与对接](MIDR-NDS-说明与对接)，已过时。
> 两组接口以第二组的 [邻居关系构建‐链路状态传播接口文档（新，位于 midrd）](邻居关系构建‐链路状态传播接口文档（新，位于-midrd）) 为准；
> 虚链路设备接口以第三组的 `doc/midr-doc/dp-doc/midr-virtual-link-api.md` 为准。

## 1. 一句话

第一组负责"和谁做邻居"：发现节点、测链路质量、选群、按 Tier1 策略筛选邻居，并为每条邻接向第三组
申请一条 GRE 虚链路。第一组把本节点和本地链路的事实交给第二组，由第二组负责传播和算路，第三组把
路由经 GRE 装进内核。第一组作为 `midrd` 进程内模块运行，代码在 `midrd/group1/`，不依赖 bgpd。

## 2. 模块

| 模块 | 主要文件 | 做什么 |
| --- | --- | --- |
| 入口 | `midr_g1.c` | 第一组的初始化和退出；把 midrd 公共 Session 服务包装成第一组的邻居视图 |
| NDS（邻居发现与选择） | `midr_nds.c`、`midr_nds_vty.c` | 节点表、加入流程（引导节点 → 群代表 → 同群成员）、会话台账、定时器 |
| Control | `midr_ctrl.c`、`midr_ctrl_tcp.c` | 第一组控制通道：UDP 5859 发控制消息，TCP 5859 交换列表 |
| PM（性能测量） | `midr_pm.c` | UDP 探测 RTT 和丢包，估算带宽 |
| CL（分群） | `midr_cl.c` | 选群、入群、选代表 |
| Facts（事实上报） | `midr_nds_facts.c` | 维护本地 Node/Link 事实，交给第二组；提供 resync 快照 |
| 虚链路 | `midr_vlink.c` | 为每条邻接向第三组申请 GRE 隧道、探测对端、决定 Link 何时可报（见第 6 节） |
| 节点目录 | `midr_nodedir.c` | 用 `NODE_ADV` 在全网分发每个节点的群号、locator、能力位（见第 5 节） |
| Tier1 准入 | `midr_admission.c`、`midr_tier1*.c` | 建邻前 traceroute 对端，路径经过 Tier1 AS 就不建邻 |
| traceroute / IP2ASN | `midr_trace_*.c`、`midr_ip2asn.c` | 原生 traceroute 调度与缓存；IP 到 AS 号的映射 |

## 3. 与其他组的边界

| 方向 | 接口 | 用法 |
| --- | --- | --- |
| 第一组 → 公共 Session 服务 | `midrd/midr-session.h` | 决定和谁建邻后调用 `midr_session_connect/disconnect()`；通过 observer 获知会话起落和对端 node_id |
| 第一组 → 第二组 | `midrd/midr-topology.h` | `midr_topology_node_upsert/withdraw()`、`link_upsert/withdraw()` 增量上报；注册 snapshot provider 供 resync 拉全量 |
| 第一组 → 第三组 | `midrd/midr-virtual-link.h` | `midr_virtual_link_add/del()` 建删隧道；注册通知回调获知 `DEVICE_UP/READY/FAILED/DOWN` |
| 第一组 → midrd | `midrd/midr-context.h` | 查询本节点 node_id、MIDR 监听地址和端口（这两个函数由第一组新增） |
| 第一组只读 | `midrd/midr-spf.h`、`midrd/midr-dp-backend.h` | `show midr spf` 显示 SPF 结果；用 `midr_dp_backend_get()` 判断 midrd 是否连着 zebra |

第一组不读写第二组的 owned、canonical、LSDB、TED 和 transport 私有状态，也不直接调用
`midr_transport_*()`；不直接操作 netlink，也不调用 `ip` 命令。

几条约定：

- **会话掉线不立即撤销 Link**（第二组交接文档第二版）。断开超过 5 分钟仍未恢复才撤销；PM 判定
  不可达、换群、节点离开、手工拆除、策略拒绝，以及**虚链路失效**（见第 6 节）时立即撤销。
  会话走 underlay，掉线时隧道仍可转发，Link 仍是有效事实。
- **`link_id` 恒为 0**。目前两个节点之间只有一条链路（一条虚链路）。`link_id` 由第一组分配，第二组
  以（本端 node_id，对端 node_id，`link_id`）识别 Link；同一条逻辑链路的 ID 必须永远不变，所以不用
  运行时计数器。以后若同一对节点间出现多条链路（物理链路与虚链路并存、并行隧道），按“链路类型 +
  稳定序号”分配，例如虚链路固定 0、物理链路按配置或接口给固定编号，改动集中在
  `midr_nds_facts_link_id()`。
- Link 的 `available_bandwidth_kbps` 填 PM 的带宽估计值。它按 RTT 和丢包算出，是各节点口径一致的
  相对值，不是真实带宽。
- 第一组改过的公共文件（`midrd.c`、`midr-context.h`、`midr-transport.c`、`Makefile.am`、vtysh 等）
  都在代码里标注了"第一组新增/修改"，完整清单见仓库 `doc/midr-doc/midr-group1-midrd-integration.md` 第 2 节。
  虚链路没有改其他组的文件。

## 4. 启动与退出

- 启动：midrd 先初始化 VRF、自己的运行时和第三组数据面（连 zebra 时），再调用 `midr_group1_init()`。
  第一组先注册 Session observer 和 topology provider，任一失败就回滚，midrd 直接退出，不会带着残缺
  状态运行。连着 zebra 时再注册虚链路通知并打开 ICMPv6 探测 socket。
- 退出：先停第一组（不再产生新事实，但不断开会话；删除自己建的隧道）→ 第二组通过会话泛洪撤销 →
  注销第三组 Zebra backend、释放公共运行时 → 终止 VRF。

## 5. 节点目录（NODE_ADV）

midrd 的 Membership 对象只带群号，但第一组选群和建邻还需要知道别的节点的 locator 和能力位
（例如谁是群代表）。因此第一组在 UDP 5859 控制通道上发 `NODE_ADV`：每个节点每 10 秒通告一次自己，
邻居收到后转发到全网，45 秒没刷新就视为节点离开。

这份目录归第一组所有，不进入第二组的 LSDB/TED。协议细节（报文格式、序号、老化、撤销、丢包恢复）
见仓库 `doc/midr-doc/midr-group1-node-directory.md`。

## 6. 虚链路

### 为什么需要

第一组的邻接是跨 BGP-only 区域的多跳会话。若 Link 报两端 locator、ifindex 0，第三组 SPF 会拿多跳外的
locator 当下一跳，zebra 解析不了（`inactive`），MIDR 路由进不了内核。因此每条要上报的邻接都由第一组
请第三组建一条 GRE/ip6gre 隧道，Link 报隧道的 ifindex 和内层地址，路由装成
“内层对端 fe80 + GRE 出接口”，业务流量沿 MIDR 算出的路径封装穿过 BGP 区域。

Session 仍走 underlay 的 locator，隧道只承载数据面。

**不区分直连：所有邻接一律走 GRE。**两个节点即使网线直连，也照样按 locator 建隧道，外层报文自然走
那根网线。这样上报给第二组的 Link 只有一种（GRE ifindex + 内层 fe80），处理统一；代价是直连时多一层
封装（每包 24/44 字节开销、MTU 相应变小），功能不受影响。lab 中没有 MIDR 节点直连，此场景未实测。

### 何时建、建成什么样

在 Link 上报出口（`midr_nds_report_link()`）里，其他条件都满足（已入群、非引导/保底边、会话
Established）后才申请隧道；midrd 不连 zebra 时不建隧道，Link 照旧报 locator 和 ifindex 0。

| 项目 | 取值 |
| --- | --- |
| 外层地址 | 本端 locator → 对端 locator |
| 内层地址 | `fe80::<本端 node_id><对端 node_id>/64`，对端是镜像（见下） |
| 设备名 | `mgre-<对端 node_id 十六进制>`，如 `mgre-0a00006f` |
| 上报的 Link | `local_ifindex` = GRE ifindex，两端地址 = 内层 fe80，`link_id` = 0 |

内层地址的接口标识（后 64 位）依次放本端和对端 node_id（按点分形式的字节顺序）：

| | A = `10.0.0.11` 上 | B = `10.0.0.22` 上 |
| --- | --- | --- |
| `overlay_local` | `fe80::a00:b:a00:16/64` | `fe80::a00:16:a00:b/64` |
| `overlay_remote` | `fe80::a00:16:a00:b` | `fe80::a00:b:a00:16` |

两端各算各的，结果天然配对，不需要协商；fe80 只要求在同一链路上唯一，不存在全网去重问题；
从地址能看出是哪两个节点之间的链路。第三组要求对端地址落在本端前缀内，`/64` 满足。前缀长度不交给
第二组：装路由只用“下一跳 + 出接口”，connected 路由由内核生成。

### 何时可以上报 Link

三个条件同时满足：

1. 第三组报告 `READY`（设备存在、内层地址已配、接口 UP；`DEVICE_UP` 不算）；
2. **对端在内层可达**：第一组用 ICMPv6 echo 从这条 GRE 口 ping 对端的内层 fe80 地址，收到回复才算。
   这同时证明对端也建好了隧道、外层指回本端、配了镜像地址。READY 后每 1 秒探一次直到收到回复，
   之后每 5 秒一次；
3. 会话 Established、PM 已有测量值（原有条件）。

### 失效与恢复

| 事件 | 处理 |
| --- | --- |
| 第三组报告 `FAILED`（设备消失、地址丢失、接口 DOWN，含第三组 1 秒对账发现的） | 立即撤 Link；5 秒后重新申请，第三组先拆旧设备再重建 |
| 对端连续 3 次不回内层探测 | 撤 Link，隧道保留、继续每秒探测；收到回复后重报 |
| 重建成功 | 新 ifindex、同一 `link_id`、更高 version 重报 |
| 对端 locator 变化 | 以 `MIDR_VLINK_F_REBIND` 按新外层地址重建，期间撤 Link |
| 会话掉线 | 不撤 Link、不删隧道（见第 3 节约定），会话恢复后复用 |
| 邻接拆除（换群、节点离开、断开满 5 分钟等） | 先撤 Link，再删隧道 |

resync 快照同样只收“隧道仍 READY 且对端可达、外层仍是当前 locator、事实里的 ifindex 和内层地址与
隧道一致”的虚链路 Link；带 ifindex 的 Link 允许 fe80 地址。

## 7. 当前支持范围

| 项目 | 状态 |
| --- | --- |
| IPv4 transport | 支持（外层 IPv4 GRE，内层 fe80） |
| 全局 IPv6 transport（含纯 IPv6 部署） | 支持（外层 ip6gre，内层 fe80） |
| 虚链路（跨 BGP-only 区域的邻接） | 支持；每条上报的邻接一条 GRE |
| IPv6 业务前缀经 GRE 转发 | 支持（lab 验证） |
| IPv4 业务前缀经 GRE 转发 | **暂不支持，原因不在隧道**。见下方说明 |
| 一跳物理 MIDR 邻接 | **按设计不单独处理**：直连也建 GRE（见第 6 节），不上报物理接口 Link，没有链路类型（物理/虚拟）描述 |
| 同一对节点多条并行链路 | 未实现（`link_id` 恒 0，见第 3 节） |
| Session 走隧道 | 不做；Session 走 underlay |
| IPv6 link-local 建邻（Session） | 暂不支持。公共 Session 服务要求 link-local 地址带出接口编号（`scope_id`），第一组目前只保存地址 |
| 按性能选群、按 Tier1 策略选群 | 支持 |
| AS_PATH 版 Tier1 检查 | 未迁入（midrd 没有 BGP RIB），只用 traceroute 版 |
| bgpd 版第一组 | 仍能运行（lab 中 `MIDR_LAB_STACK=bgpd`），迁入 midrd 后不再维护 |

**IPv4 业务流量为什么暂不支持**

隧道的内层 fe80 地址只用来写路由表的下一跳（GRE 是点到点接口，内核实际只看出接口），不出现在业务
报文里。用户报文原样装进 GRE（外层是两端 locator，GRE 直接跑在 IP 上，没有 UDP），和隧道配什么地址
无关，IPv4、IPv6 都能承载。

卡住 IPv4 的是算路代码里的两处同族限制，不是隧道：

1. `midrd/midr-spf.c` 的 `route_add_ted_nexthop()`：`if (link->family != route->family) return 0;`，
   Link 地址族与前缀不同就不当下一跳；虚链路 Link 是 IPv6（fe80），IPv4 前缀因此没有下一跳；
2. `midrd/midr-spf-install.c` 下发前的检查：`route->nexthops[i].family != route->family` 时整条路由
   不下发。

放开“IPv4 前缀用 IPv6 下一跳”即可（反方向“IPv6 前缀用 IPv4 下一跳”内核不支持，应保留限制）。下发层
`midr-dp-backend.c` 的 `dp_path_fill_zapi_nh()` 按下一跳自身地址族编码为 `NEXTHOP_TYPE_IPV6_IFINDEX`，
已经支持。2026-09-30 在 IPv4 lab 中手工验证：m1a、r1 临时加
`198.18.0.111/32 via inet6 fe80::a00:6f:a00:70 dev mgre-0a00006f` 及反向路由后，业务地址 5/5 ping 通、
两端 GRE 口发包计数增长；不加时 100% 丢包（underlay 不承载业务前缀）。测试路由已删除。

## 8. 配置与常用命令

midrd 启动参数（lab 中写在 daemons 文件里）：

```
midrd_options="--node-id <router-id 的 s_addr 原值> --listen [<transport 地址>]:<MIDR 端口> ..."
```

`--node-id` 取点分 router-id 在主机上的 `s_addr` 原值（小端机上 10.0.0.112 → 1879048202）。
`midr transport-address` 必须等于 `--listen` 的地址。midrd 默认连 zebra（虚链路随之启用），
`--no-zebra` 时不建隧道。

配置写在 `configure` 顶层（不在 `router bgp` 下）：

```
midr transport-address fd00:99::112
midr group-id 1
midr bootstrap fd00:99::101 remote-as 65101 router-id 10.0.0.101
midr avoid-tier1
```

查询要用 root，并指定 midrd：`vtysh -d midrd -c '<命令>'`。

| 命令 | 看什么 |
| --- | --- |
| `show midr self` | 本节点身份、群号、角色 |
| `show midr neighbors [json]` | 邻居会话状态、建立和掉线次数、最近关闭原因 |
| `show midr nodes`、`show midr reps` | 节点表、群代表目录 |
| `show midr links` | PM 测得的链路指标 |
| `show midr virtual-links` | 每条隧道：设备名、对端、状态、ifindex、内层是否可达、外层/内层地址、失败次数 |
| `show midr directory` | 节点目录 |
| `show midr group2`、`show midr group2-snapshot` | 交给第二组的 Node/Link 事实（含 ifindex）和 resync 快照 |
| `show midr spf` | 第二组 SPF 结果 |
| `show midr admission`、`show midr tier1 ...` | Tier1 准入判定 |
| `show midr traceroute ...` | traceroute 结果和调度器 |
| `show midr running-config` | 第一组当前配置 |
| `debug midr [discovery]` | 打开调试日志 |

内核侧：`ip -6 route show proto 199` 看 MIDR 路由（应为 `via fe80::… dev mgre-…`），
`ip -d link show type ip6gre` / `type gre` 看隧道。日志：`/etc/frr/logs/midrd.log`。

## 9. 测试

| 测试 | 命令 | 覆盖 |
| --- | --- | --- |
| 组件测试 | `make midrd/group1/test_midr_group1 && midrd/group1/test_midr_group1` | 公共服务注册失败回滚、会话事件（含迟到事件）、上报失败重试、退出时的排队事件；虚链路地址推算，隧道申请/READY/探测/失效/重建/换 locator/删除 |
| backbone lab（IPv6） | `sg clab_admins -c 'MIDR_LAB_STACK=midrd MIDR_LAB_FAMILY=ipv6 ./midr-test/backbone-lab/run_group1_group2_lab.sh all'` | 15 节点：underlay 互通、会话、选群、Tier1 准入、节点目录、Node/Link 上报、SPF、虚链路 |
| backbone lab（IPv4） | 同上，`MIDR_LAB_FAMILY=ipv4`（加 `MIDR_SKIP_IMAGE_BUILD=1 MIDR_LAB_IMAGE=<镜像>` 可复用镜像） | 同上 |
| 只跑虚链路检查 | 同上，最后的参数换成 `vlink-check` | 见下 |

虚链路相关的 lab 检查：

- `check_midrd_lab.sh` 第 7 节（只读）：每条上报的 Link 都挂在 READY 的隧道上（fe80 + GRE ifindex）；
  内核里的 GRE 设备存在、ifindex 一致、UP；IPv6 同群业务前缀的出口是 `mgre-*`。
- `check_virtual_links.sh`（会改动 lab 并复原）：
  1. transit 路由器上没有业务前缀的路由，underlay 承载不了业务流量，只能靠隧道；
  2. 每条隧道内层 fe80 互 ping；同群业务前缀两两 ping，出口是 GRE 且 GRE 口发包计数增长；
  3. 删掉 m1a→r1 的 GRE：Link 被撤、路由离开该设备；隧道重建后 ifindex 变化、`link_id` 仍为 0、
     version 至少加 2，流量恢复；
  4. r1 用 ip6tables 丢弃发往 m1a 的内层 echo 回复：m1a 撤 Link、保留隧道；去掉规则后 Link 以更高
     version 回来。

2026-09-30 结果（与提交 `90da4984af`、`e506fe9ffc` 相同的代码，镜像 `frr-midr-g12:3ab3e1c592c0`）：

| | 基础 | Tier1 | IPv6-only | 虚链路 |
| --- | --- | --- | --- | --- |
| IPv6 | 85/0 | 25/0 | 10/0 | 34/0 |
| IPv4 | 67/0 | 25/0 | — | 15/0（业务前缀 ping 记为 INFO） |

IPv6 中 18 对同群业务前缀两两 ping 通且都经 GRE 发出；删 GRE 后 ifindex 8→11、version 14→16；
对端不回内层探测时 Link 被撤、隧道保留，恢复后重报。

## 10. 已知限制与待办

- IPv4 业务前缀不经 GRE（见第 7 节）：需删除/放宽 `midr-spf.c`、`midr-spf-install.c` 中的同族限制，
  第一组无需改动。
- 直连邻接也走 GRE、不上报物理 Link（第一组的设计决定），与虚链路交接文档 §1 第 1 条、§6.2、§11.1
  “一跳物理邻接上报物理接口”的要求不同，需在交接时向第二组说明；并行链路未实现（见第 7 节）。
- 虚链路交接文档 §9.1 把“Session 断开”列为撤 Link 的情况，与第二组交接文档第二版冲突；第一组按
  第二组文档执行，待第二组确认。§11.2、§11.3 中按“Session 走隧道”写的验收项（Session 的源/目的
  地址与选路、删 GRE 后 Session DOWN）因设计选择不适用。
- 群间路由为 0（`show midr spf` 的 inter 恒为 0），归第二、三组。
- 节点目录与第二组的传播有部分重叠；如果以后 Membership 携带 locator 和能力位，第一组可以删掉目录。

## 11. 相关文档（仓库内）

- `doc/midr-doc/midr-group1-midrd-integration.md`：迁移说明与跨组改动记录
- `doc/midr-doc/midr-group1-node-directory.md`：节点目录协议
- `doc/midr-doc/midr-tier1-admission.md`：Tier1 准入
- `doc/midr-doc/midr-native-traceroute.md`：原生 traceroute
- `doc/midr-doc/dp-doc/midr-virtual-link-api.md`：第三组虚链路设备接口契约
