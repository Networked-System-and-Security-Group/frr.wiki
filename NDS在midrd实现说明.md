# 第一组 midrd 实现说明

> 面向其他组和接手者的轻量说明，对应分支 `feat/midr-group1-midrd`（2026-09-19，提交 `3898591b2c`）。
> bgpd 版的旧说明见 [MIDR NDS 说明与对接](MIDR-NDS-说明与对接)，已过时。
> 两组接口以第二组的 [邻居关系构建‐链路状态传播接口文档（新，位于 midrd）](邻居关系构建‐链路状态传播接口文档（新，位于-midrd）) 为准。

## 1. 一句话

第一组负责"和谁做邻居"：发现节点、测链路质量、选群、按 Tier1 策略筛选邻居。第一组把本节点和
本地链路的事实交给第二组，由第二组负责传播和算路。第一组现在作为 `midrd` 进程内模块运行，
代码在 `midrd/group1/`，不再依赖 bgpd。

## 2. 模块

| 模块 | 主要文件 | 做什么 |
| --- | --- | --- |
| 入口 | `midr_g1.c` | 第一组的初始化和退出；把 midrd 公共 Session 服务包装成第一组的邻居视图 |
| NDS（邻居发现与选择） | `midr_nds.c`、`midr_nds_vty.c` | 节点表、加入流程（引导节点 → 群代表 → 同群成员）、会话台账、定时器 |
| Control | `midr_ctrl.c`、`midr_ctrl_tcp.c` | 第一组控制通道：UDP 5859 发控制消息，TCP 5859 交换列表 |
| PM（性能测量） | `midr_pm.c` | UDP 探测 RTT 和丢包，估算带宽 |
| CL（分群） | `midr_cl.c` | 选群、入群、选代表 |
| Facts（事实上报） | `midr_nds_facts.c` | 维护本地 Node/Link 事实，交给第二组；提供 resync 快照 |
| 节点目录 | `midr_nodedir.c` | 用 `NODE_ADV` 在全网分发每个节点的群号、locator、能力位（见第 5 节） |
| Tier1 准入 | `midr_admission.c`、`midr_tier1*.c` | 建邻前 traceroute 对端，路径经过 Tier1 AS 就不建邻 |
| traceroute / IP2ASN | `midr_trace_*.c`、`midr_ip2asn.c` | 原生 traceroute 调度与缓存；IP 到 AS 号的映射 |

## 3. 与其他组的边界

| 方向 | 接口 | 用法 |
| --- | --- | --- |
| 第一组 → 公共 Session 服务 | `midrd/midr-session.h` | 决定和谁建邻后调用 `midr_session_connect/disconnect()`；通过 observer 获知会话起落和对端 node_id |
| 第一组 → 第二组 | `midrd/midr-topology.h` | `midr_topology_node_upsert/withdraw()`、`link_upsert/withdraw()` 增量上报；注册 snapshot provider 供 resync 拉全量 |
| 第一组 → midrd | `midrd/midr-context.h` | 查询本节点 node_id、MIDR 监听地址和端口（这两个函数由第一组新增） |
| 第一组只读 | `midrd/midr-spf.h` | `show midr spf` 显示 SPF 结果，用于验收 |

第一组不读写第二组的 owned、canonical、LSDB、TED 和 transport 私有状态，也不直接调用
`midr_transport_*()`。

几条约定：

- 会话掉线不立即撤销 Link。断开超过 5 分钟仍未恢复才撤销；PM 判定不可达、换群、节点离开、
  手工拆除、策略拒绝时照常撤销。
- Link 的 `available_bandwidth_kbps` 填 PM 的带宽估计值。它按 RTT 和丢包算出，是各节点口径一致的
  相对值，不是真实带宽。
- 第一组改过的公共文件（`midrd.c`、`midr-context.h`、`midr-transport.c`、`Makefile.am`、vtysh 等）
  都在代码里标注了"第一组新增/修改"，完整清单见仓库 `doc/midr-doc/midr-group1-midrd-integration.md` 第 2 节。

## 4. 启动与退出

- 启动：midrd 先初始化 VRF 和自己的运行时，再调用 `midr_group1_init()`。第一组先注册 Session
  observer 和 topology provider，任一失败就回滚，midrd 直接退出，不会带着残缺状态运行。
- 退出：先停第一组（不再产生新事实，但不断开会话）→ 第二组通过这些会话泛洪撤销 →
  注销第三组 Zebra backend、释放公共运行时 → 终止 VRF。

## 5. 节点目录（NODE_ADV）

midrd 的 Membership 对象只带群号，但第一组选群和建邻还需要知道别的节点的 locator 和能力位
（例如谁是群代表）。因此第一组在 UDP 5859 控制通道上发 `NODE_ADV`：每个节点每 10 秒通告一次自己，
邻居收到后转发到全网，45 秒没刷新就视为节点离开。

这份目录归第一组所有，不进入第二组的 LSDB/TED。协议细节（报文格式、序号、老化、撤销、丢包恢复）
见仓库 `doc/midr-doc/midr-group1-node-directory.md`。

## 6. 当前支持范围

| 项目 | 状态 |
| --- | --- |
| IPv4 transport | 支持 |
| 全局 IPv6 transport（含纯 IPv6 部署） | 支持 |
| **IPv6 link-local 建邻** | **暂不支持**。公共 Session 服务要求 link-local 地址带出接口编号（`scope_id`），第一组目前只保存地址，不保存接口。只有以后需要"直连邻居用 link-local 建邻"时才做 |
| 按性能选群、按 Tier1 策略选群 | 支持 |
| AS_PATH 版 Tier1 检查 | 未迁入（midrd 没有 BGP RIB），只用 traceroute 版 |
| bgpd 版第一组 | 仍能运行（lab 中 `MIDR_LAB_STACK=bgpd`），但不是原样不变的旧代码，迁入 midrd 后不再维护 |

## 7. 配置与常用命令

midrd 启动参数（lab 中写在 daemons 文件里）：

```
midrd_options="--node-id <router-id 的 s_addr 原值> --listen [<transport 地址>]:<MIDR 端口> ..."
```

`--node-id` 取点分 router-id 在主机上的 `s_addr` 原值（小端机上 10.0.0.112 → 1879048202）。
`midr transport-address` 必须等于 `--listen` 的地址。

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
| `show midr directory` | 节点目录 |
| `show midr group2`、`show midr group2-snapshot` | 交给第二组的 Node/Link 事实和 resync 快照 |
| `show midr spf` | 第二组 SPF 结果 |
| `show midr admission`、`show midr tier1 ...` | Tier1 准入判定 |
| `show midr traceroute ...` | traceroute 结果和调度器 |
| `show midr running-config` | 第一组当前配置 |
| `debug midr [discovery]` | 打开调试日志 |

日志：`/etc/frr/logs/midrd.log`。

## 8. 测试

| 测试 | 命令 | 覆盖 |
| --- | --- | --- |
| 组件测试 | `make midrd/group1/test_midr_group1 && midrd/group1/test_midr_group1` | 公共服务注册失败回滚、会话事件（含迟到事件）、上报失败重试、退出时的排队事件 |
| backbone lab（IPv6） | `sg clab_admins -c 'MIDR_LAB_STACK=midrd MIDR_LAB_FAMILY=ipv6 ./midr-test/backbone-lab/run_group1_group2_lab.sh all'` | 15 节点：underlay 互通、会话、选群、Tier1 准入、节点目录、Node/Link 上报、SPF |
| backbone lab（IPv4） | 同上，`MIDR_LAB_FAMILY=ipv4`（加 `MIDR_SKIP_IMAGE_BUILD=1 MIDR_LAB_IMAGE=<镜像>` 可复用镜像） | 同上 |

2026-09-19 结果：IPv6 基础 53/53、Tier1 25/25、IPv6-only 10/10；IPv4 基础 53/53、Tier1 25/25。

## 9. 已知限制

- midrd 里第三组的 Zebra backend 还没有接入（第二组只提供了注册接口），MIDR 路由不进 FIB，转发仍走 underlay。
- 群间路由为 0（`show midr spf` 的 inter 恒为 0），归第二、三组。
- IPv6 link-local 建邻暂不支持（见第 6 节）。
- 节点目录与第二组的传播有部分重叠；如果以后 Membership 携带 locator 和能力位，第一组可以删掉目录。

## 10. 相关文档（仓库内）

- `doc/midr-doc/midr-group1-midrd-integration.md`：迁移说明与跨组改动记录
- `doc/midr-doc/midr-group1-node-directory.md`：节点目录协议
- `doc/midr-doc/midr-tier1-admission.md`：Tier1 准入
- `doc/midr-doc/midr-native-traceroute.md`：原生 traceroute
