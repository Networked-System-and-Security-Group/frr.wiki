# MIDR 说明与对接文档

> 面向组员（PM / CL / ④ 洪泛控制 owner、将来接手者）的说明。
> 想跑起来看 §1+§6；接手填 PM/CL 看 §4+§5；做其他大模块看 §3+§4。

---

## §0 总览

MIDR 状态整体挂在 `bgp->midr_info`（`struct bgp_midr`），与 BGP-LS 的 `bgp->ls_info` 平级。按 **NDS / PM / CL 三模块 + E-1 出口** 划分：

```mermaid
flowchart TB
    subgraph MIDR["MIDR（bgp 实例的 midr_info）"]
        NDS["NDS 邻居发现与选择<br/>bgp_midr.c — 节点表 / 全局视图 / 编排 / 定时器"]
        PM["PM 性能测量<br/>bgp_midr_pm.c — 真实 UDP 探测"]
        CL["CL 节点分群<br/>bgp_midr_cl.c — 聚类决策（真算法，稳态分支待补）"]
        CTRL["控制层<br/>bgp_midr_ctrl.c + _tcp.c — 5859 通道"]
        VTY["VTY / CLI<br/>bgp_midr_vty.c"]
    end
    LS["BGP-LS 承载层<br/>bgp_ls*.c（RFC 9552）"]
    PEERS["远端 MIDR 节点"]
    NDS <-->|"I-1 / I-2 / I-5"| PM
    NDS <-->|"I-3 / I-7"| CL
    NDS -->|"E-1"| LS
    LS -->|"BGP Update（NLRI + 自定义 TLV）"| PEERS
```

- **NDS**（中枢）：维护节点表/链路/分群的"全局视图"，编排新节点加入，驱动定时器，是唯一对接 BGP-LS 的出口。
- **PM**：测链路质量（RTT / 丢包 / 带宽），经 I-5 把指标回灌给 NDS。
- **CL**：拿全局视图做聚类决策（选代表 / 入群 / 建群），经 I-7 回给 NDS。
- **E-1**：NDS 把短期指标按自定义 TLV 写进 BGP-LS，借 BGP Update 跨节点传播。

### 新增文件

凡 `bgp_midr*` 都是本项目新增：

| 文件 | 职责 |
|---|---|
| `bgp_midr.{c,h}` | NDS 核心：节点表、全局视图、本地身份、定时器、加入编排 |
| `bgp_midr_pm.{c,h}` | PM：UDP 探测 / EWMA / 丢包 / 带宽 |
| `bgp_midr_cl.{c,h}` | CL：聚类决策 |
| `bgp_midr_tlv.{c,h}` | TLV setter：填 `bgp_ls_attr` 字段 + 置 present 位（不含 wire 编解码） |
| `bgp_midr_ctrl.{c,h}` + `bgp_midr_ctrl_tcp.c` | 控制层：5859 双传输通道（UDP=PEER_REQUEST / TCP 短连接=列表交换）+ 自动建/拆会话 |
| `bgp_midr_vty.{c,h}` | CLI：`midr ...` / `show midr ...` |
| `bgp_midr_store.{c,h}` | SQLite 持久化：bootstrap 种子表，供重启后自举 |

对**原始 FRR 文件**的改动见 §7 之外的合并说明（挂接点在 `bgpd.c` / `bgp_ls.c` / `bgp_ls_nlri.c`）。

### 落地边界

| 状态 | 内容 |
|---|---|
| ✅ 能用 | NDS 节点表 + 自通告/老化；BGP-LS 收发包 + 自定义 TLV；分层发现（引导目录 + 群代表成员表）；PM 真实 UDP 探测（EWMA/丢包/带宽）；CL 选群/入群真算法；E-1 链路指标端到端传播；指标去抖 |
| ⚠️ 占位 | CL 稳态三分支（CAPABILITY_UPDATE / PERIODIC_SYNC / NODE_CHANGE）；SPLIT/换届；I-7 LEAVE 分支 |
| 🔶 能跑但不完整 | CREATE 自建群：判定与执行侧清理/置代表位已可用，但新群节点此刻与全网零 BGP-LS 会话、自我通告泛洪不出去，引导节点看不见它（需 CREATE 后建一条会话补齐） |

---

## §1 快速上手

### 构建（autotools，在 `frr/` 下）

```bash
cd frr
./bootstrap.sh && ./configure <选项> && make     # 首次完整构建
make -j$(nproc) bgpd/bgpd                         # 之后仅重建 bgpd
```

两个易忽略点：

1. **新增/改动 `bgpd/*.c`、`bgpd/*.h` 必须同步登记进 `bgpd/subdir.am`**（`*_SOURCES` 与 `noinst_HEADERS` 两处）；漏登记则新文件不参与编译。
2. **改了 CLI（`DEFUN`）要重新生成 vtysh 命令表**，否则 `vtysh` 里看不到新命令（`make` 会触发重生成）。

### 搭实验环境（containerlab）

实验拓扑用 [containerlab](https://containerlab.dev) 管理。**完整的从零部署步骤（装依赖、构建镜像、部署、换二进制、验证、坑速查）见随拓扑包一起分发的《containerlab 部署手册》**（拓扑包网盘链接：`https://pan.baidu.com/s/11m5r0xabB_aKtqk2gsFZvA?pwd=erb3 提取码: erb3`）。这里只列最小命令：

```bash
bash -c "$(curl -sL https://get.containerlab.dev)"          # 装 containerlab
cd frr && sudo docker build -t frr-ubuntu20:latest \        # 构建镜像
    --build-arg=UBUNTU_VERSION=20.04 -f docker/ubuntu-ci/Dockerfile .
sudo clab deploy -t containerlab/midr-join.clab.yaml        # 12 节点主场景
docker exec -it clab-midr-join-newnode vtysh
```

> ⚠ 部署后**必须把自己编的 bgpd + vtysh 拷进每个容器**（镜像自带的是旧版），否则新 MIDR 命令灌不进去——两个都要拷，详见部署手册 §3。

进 `vtysh` 后常用：

| 命令 | 作用 |
|---|---|
| `show midr nodes` | 学到的所有 MIDR 节点（router-id / group-id / 能力 / transport） |
| `show midr reps` / `show midr bootstraps` | 按能力位过滤的群代表 / 引导节点视图 |
| `show midr join` | 新节点加入流程进度 |
| `midr help [plain]` | MIDR 命令一览（⚠ 部分命令说明尚未更新到最新，以本文档 §6 命令表为准） |
| `debug bgp midr [discovery]` | 打开 MIDR 大流程 / 分层发现调试频道（用法见下） |

**看调试日志的三步**（`debug` 只是打开频道，日志默认进 log 文件，要在终端实时看需 `terminal monitor`）：

```bash
docker exec -it clab-midr-join-newnode vtysh   # ① 进 vtysh
  debug bgp midr discovery                       # ② 打开频道（enable 模式直接敲）
  terminal monitor                               # ③ 让日志实时打到当前终端
```

日志也会落进 `containerlab/logs-midr/<节点>/frr.log`（bind 挂载，宿主可直接 tail，不必进容器）。

---

## §2 数据结构（契约层）

### 身份 / 定位解耦（重要前提）

MIDR 把"节点身份"和"可达地址"分开：

- **身份 = router-id**（作节点表哈希键）。原因：BGP-LS 的 WITHDRAW 只带 NLRI、不带属性，撤销时拿不到 transport，所以键必须是 NLRI 自带的 router-id。
- **可达地址 = transport-address**（TLV 1188，实际填 loopback）：用于建连 / 探测 / 展示。它可变，与身份解耦——地址变了身份不变。未通告时回落到 router-id。

### 核心结构（均在 `bgp_midr.h`）

> 约定：结构表只列跨模块要用的字段；凡省略了内部字段的结构，末尾都标一行 `/* … 从略 */`。

```c
struct midr_link_metrics {           /* 单条链路指标（短期或长期） */
    uint32_t rtt_us;                 /* RTT（微秒），EWMA 平滑 */
    double   loss_rate;              /* 丢包率 0.0~1.0 */
    uint32_t bw_score;              /* 带宽分数 */
    /* … rtt_min/max 等从略 */
};

struct midr_link_entry {             /* 全局视图里的一条已探测链路 */
    struct prefix remote_node_id;
    enum midr_link_status status;    /* UP / DEGRADED / DOWN */
    struct midr_link_metrics short_term;  /* 秒级 */
    struct midr_link_metrics long_term;   /* 天/周级，供分群决策 */
    /* … 去抖用的内部快照字段（sent_metrics 等）从略，见 §5 */
};

struct midr_node_entry {             /* 全局视图里的一个节点（哈希键 = node_id） */
    struct prefix node_id;           /* = router-id（NLRI 身份） */
    as_t     asn;
    uint32_t group_id;               /* TLV 1185 */
    uint32_t capabilities;           /* TLV 1187 能力位 */
    struct in_addr transport_addr;   /* TLV 1188：建连/探测/展示地址 */
    bool is_adjacent;                /* 仅泛洪收到=false；已纳入为邻居=true。CL/PM 只看 true 子集 */
    /* … cap_seqno / has_transport_addr / last_seen / is_self / hash_item 等从略 */
};

struct midr_global_view {            /* NDS 维护的完整质量全图 */
    struct midr_node_hash_head nodes;  /* 节点表（按 node_id 哈希） */
    struct list *links;                /* struct midr_link_entry 链表 */
    struct hash *groups;               /* group_id -> list of prefix* */
};
```

- **节点能力位**（`capabilities`，TLV 1187）：`MIDR_CAP_SRV6` / `MIDR_CAP_ROUTING` / `MIDR_CAP_BOOTSTRAP`（引导节点）/ `MIDR_CAP_GROUP_REP`（群代表）。判某节点是不是群代表统一用内联 `midr_node_is_group_rep(entry)`（= `capabilities & MIDR_CAP_GROUP_REP`）。

---

## §3 新节点加入流程（核心机制）

### 三层角色

| 角色 | 做什么 | 配置 |
|---|---|---|
| **引导节点**（bootstrap） | 持一份群代表目录（自动从全网 GROUP_REP 能力位推导），经 TCP 短连接告诉新节点"哪些群、各群代表在哪" | `midr role bootstrap` |
| **群代表**（group-rep） | 持本群成员表，回应新节点索要的成员列表 | `midr role group-rep` |
| **新节点**（newnode） | 先问引导拿目录、再问群代表拿成员，探测后决定入哪个群（而非全量倒 BGP-LS 表） | `midr bootstrap <IP> remote-as <ASN>` |

### 端到端时序

```mermaid
sequenceDiagram
    participant NEW as newnode (NDS)
    participant BOOT as 引导节点 (目录)
    participant PM as 性能测量 PM
    participant CL as 节点分群 CL
    participant REP as 目标群代表
    participant MEM as 本群成员

    Note over NEW: midr bootstrap <引导节点> remote-as <ASN>
    NEW->>BOOT: REP_LIST_REQ (TCP 5859)
    BOOT-->>NEW: REP_LIST_RESP（各群代表 rep_rid+transport+ASN，协议 v2）

    Note over NEW: 第一段：探群代表 → CL 选群
    loop 每个群代表
        NEW->>PM: I-1 启动探测
        PM-->>NEW: I-5 链路指标（真实 UDP 探测）
    end
    NEW->>CL: I-3 全局视图（REP_PROBE_DONE，60s 热身后）
    CL-->>NEW: I-7 RECOMMEND（按 RTT/loss/bw 评分选最优代表）

    NEW->>REP: MEMBER_LIST_REQ（目标群）
    REP-->>NEW: MEMBER_LIST_RESP（本群成员，含代表）

    Note over NEW: 第二段：成员入表/探测 → CL 评估（只探不连）
    loop 每个成员
        NEW->>NEW: 灌入 global_view (is_adjacent=1) + I-1 探测
    end
    NEW->>CL: I-3 全局视图（MEMBER_PROBE_DONE，60s 热身后）

    alt 好链路 ≥5（RTT<20ms/loss<5%）
        CL-->>NEW: I-7 JOIN group=X
        NEW->>NEW: 通告群号 (TLV1185=X) + 与本群成员建连
        loop 每个成员
            NEW->>MEM: connect_group（多跳 eBGP + PEER_REQUEST）
        end
    else 好链路不足
        CL-->>NEW: I-7 CREATE（自建新群）
        NEW->>NEW: 改群号 + 置 GROUP_REP 位 + 清评估期残留/停落选代表探测
    end
    NEW->>NEW: join_phase = IDLE（回稳态）
```

主线一句话：**问引导拿目录 →（探代表→CL 选群）→ 问代表拿成员 →（探成员→CL 判入群）→ JOIN 建连 / CREATE 自建**。选群、入群都由 CL 读全局视图决策，NDS 只做编排与执行。

---

## §4 模块对接接缝 ★（本文档重头）

### 调用图

```mermaid
graph LR
    NDS["NDS（节点表/全局视图/编排）"]
    PM["PM（真实 UDP 探测）"]
    CL["CL（选代表 + 入群判定）"]
    NDS -->|"I-1 启动探测 / I-2 停止"| PM
    PM -->|"I-5 短期+长期链路状态"| NDS
    NDS -->|"I-3 全局视图（带 trigger）"| CL
    CL -->|"I-7 分群推荐与决策"| NDS
    NDS -->|"E-1 写短期指标 TLV"| LS["BGP-LS（Node/Link NLRI）"]
    LS -->|"BGP Update 泛洪"| PEERS["远端 MIDR 节点"]
```

### PM 接缝（`bgp_midr_pm.c`）

双向：

- **NDS → PM（入口）**：`midr_pm_add_target(bgp, node_id, source, caps)`（I-1，开始探）、`midr_pm_remove_target(bgp, node_id, reason)`（I-2，停止）。`add_target` 调用来源三处：稳态发现、join 探代表、join 探成员——PM 只管"给地址、回指标"，不关心是代表还是成员。
- **PM → NDS（出口）**：`midr_nds_on_link_update(bgp, node_id, status, failures, short_term, long_term)`（I-5），把指标回灌。
- 稳态周期探测挂在 `midr_pm_probe_timer`，每轮对已建连邻居探测并经 I-5 回灌。

### CL 接缝（`bgp_midr_cl.c`）

I-3 是**一对**，归属分清别写重：

- **NDS 侧（NDS 提供，不用 CL 实现）**：`midr_nds_notify_cl(bgp, trigger)` 是发送端，决定"何时推、推什么"，内部触发 `mi->cl_callback`。
- **CL 侧（需填充）**：注册进 `cl_callback` 的 `midr_cl_on_global_view(bgp, trigger, gv)` 是接收端、CL 真正入口。回调拿到全局视图，按 `trigger` switch 分支：

| trigger | 含义 | 现状 |
|---|---|---|
| `REP_PROBE_DONE` | 群代表探测完成 | ✅ 真算法：按 RTT/loss/bw 评分选最优代表 → I-7 RECOMMEND |
| `MEMBER_PROBE_DONE` | 目标群成员探测完成 | ✅ 真算法：好链路（RTT<20ms/loss<5%）≥5 则 JOIN、否则 CREATE |
| `CAPABILITY_UPDATE` | 收到能力更新 | 占位（stub） |
| `PERIODIC_SYNC` | 周期同步（30s） | 占位（稳态留群体检待填） |
| `NODE_CHANGE` | 节点加入/离开/失效/**链路质量显著变化** | 占位；但去抖落地后稳态链路突变也会经此通知（见 §5） |

判定结果填 `struct midr_cluster_decision`，调 `midr_nds_on_cluster_decision(bgp, decision)` 回灌。**仍待 CL owner**：稳态三分支、SPLIT/换届、次优代表回退、LEAVE。

### E-1 / BGP-LS 接缝

- **发包出口**：`bgp_ls_originate_bgp_node()`（`bgp_ls.c`）——keepalive 及能力/组变更时重发本地 Node NLRI，经 `midr_tlv_set_*` 填 TLV 1185/1187/1188。
- **收包入口**：`midr_nds_on_node_nlri()`（远端 Node NLRI 进节点表）/ `midr_nds_on_node_withdraw()`（撤销即删表）。
- **链路指标出口**：`midr_e1_write_to_bgpls()` 把短期指标写进 Link NLRI（wire 编码归 BGP-LS 层，此处只讲接缝）。

### 给 ④ 洪泛控制等的只读 getter

其他模块关心 NDS 的输出，不是内部 I-x。三个 getter 已可用：

- `midr_get_global_view(bgp)` —— 返回全局视图指针
- `midr_local_group_id(bgp)` —— 查本节点群号
- `midr_node_group_id(bgp, node_id, &out)` —— 按 node_id 查某节点群号

---

## §5 关键实现机制

### 事件如何通知 CL

I-3 / I-5 整条链路已通、数据为真实探测/判定。通知策略：

| 事件来源 | 触发 | 通路 |
|---|---|---|
| 节点表变更（新增/撤销/过期/能力变更） | `notify_cl(NODE_CHANGE)` | I-3 |
| join 探完一整批 rep / member | 编排层显式 `notify_cl(REP_/MEMBER_PROBE_DONE)`（一批一次） | I-3 |
| 周期同步定时器（30s） | `notify_cl(PERIODIC_SYNC)` | I-3 |

**I-5 的去抖**：PM 每秒回灌一次，但 `on_link_update` 只在"指标真变化 ∧ 处于稳态"时才发一条 `NODE_CHANGE`——RTT 高频微小抖动不值得惊动 CL。比较基准是**上次发出的快照**（`link->sent_metrics`），阈值集中在 `bgp_midr.h` 的 `MIDR_DEBOUNCE_*`。周期兜底重发那一档不发通知（那是保传播、不是链路变了）；join 期一律不发（指标正爬坡）。**对 CL owner 的意义**：稳态下除了节点增删的 NODE_CHANGE 与 30s PERIODIC_SYNC，现在还会收到"某条链路质量显著变化"这一路事件（改前完全没有）。

### 两个节点如何连接

```mermaid
sequenceDiagram
    participant A as 节点A (NDS)
    participant U as UDP:5859 控制通道
    participant B as 节点B
    Note over A: 节点表新增 B
    A->>U: PEER_REQUEST（我的 transport / ASN）
    U->>B: 投递
    Note over B: 建立指向 A 的多跳 eBGP<br/>（update-source = loopback）
    B->>A: BGP OPEN（eBGP multihop，激活 BGP-LS）
    A->>B: BGP OPEN
    Note over A,B: Established → 互发 Node NLRI
```

- **多跳 eBGP + loopback**：节点间用各自 loopback（= transport）建 eBGP，**必须设 `update-source <loopback>`**，否则源地址不匹配卡在 Active。
- **5859 双传输控制通道**（UDP/TCP 同号并存，端口空间独立）：UDP 承载 `PEER_REQUEST`（反向建连，解决"谁先连"碰撞）；TCP 短连接承载 REP_LIST / MEMBER_LIST 列表交换（连上→请求→响应→立即关，客户端绑源 transport 保多跳回程）。

> **⚠️ 部署契约：transport /32 双向路由必须互通。** 建连、PM 探测、PEER_REQUEST、列表交换全部以对端 transport 地址寻址，因此每个节点到其余各节点 transport /32 的双向可达是硬前提。**违约是静默失败**：UDP 变黑洞、TCP 连不上而不报因，但 BGP-LS 泛洪不依赖 IPv4 单播路由、节点表照样学全——"看得见、够不着"。生产部署须由真实 IGP/underlay 保证；实验拓扑靠 `redistribute connected` + 引导链路静态路由提供（见 §6）。排查：`show midr neighbors` 卡 Active 的会话标 `(no route)`、`show midr join` 未应答请求带 `[no BGP route]`。

---

## §6 实验拓扑与命令速查

### 两套拓扑

- **3 节点** `topo.clab.yaml`：BGP-LS 基础验证（router1–3）。
- **12 节点** `midr-join.clab.yaml`：新节点加入主场景。群 1 五台（g1a–g1e，`g1a` 兼引导节点+群1代表）、群 2/群 3 各三台、外加 `newnode`。g2a/g3a 挂 netem 25/45ms 使选群确定。

地址规范：transport（loopback）`10.99.0.<X>`、router-id `10.0.0.<X>`、ASN `650<X>`（X：g1a-e=11..15、g2a-c=21..23、g3a-c=31..33、newnode=99）。每个 MIDR 节点一个独立 AS、跑 eBGP。

### 关键命令

| 命令 | 含义 |
|---|---|
| `midr transport-address <IP>` | 声明本节点可达地址（→ TLV 1188，填 loopback） |
| `midr group-id <N>` | 本节点属群 N（→ TLV 1185）；改群号触发重收敛 |
| `midr role bootstrap` / `group-rep` | 设引导节点 / 群代表能力位（→ TLV 1187） |
| `midr bootstrap <IP> remote-as <ASN>` | 指向引导节点发起加入（可配多个，失败自动 failover） |
| `midr session <IP> remote-as <ASN>` / `no midr session <IP>` | 手动造/拆一条 MIDR 会话（旧名 `midr neighbor` 保留为隐藏别名） |
| `show midr nodes / reps / bootstraps / join` | 各类视图 |

新节点 `frr.conf` 关键行：`bgp router-id`（身份）+ `midr transport-address`（loopback）+ `address-family link-state link-state` 下 `distribute bgp-fabric-link-state`（BGP-LS 收发总开关）+ `midr bootstrap ...`。引导链路侧需一条静态路由破解"先有鸡先有蛋"（新节点入网前双方 loopback 尚无 IGP 路由）。

---

## §7 相对接口 spec 的结构差异

与组内官方接口设计文档对照，供读代码时参考：

- **一致（逐字相同，可放心引用）**：`enum midr_trigger_type`（5 个 trigger）、`enum midr_decision_type`（RECOMMEND/JOIN/LEAVE/SPLIT/CREATE）、`struct midr_cluster_decision`、`struct midr_node_evidence`。
- **`struct bgp_midr` 相对 spec 精简版多出的字段**（读代码定位用）：`local_capabilities` / `rep_dir`（替 spec 的 `group_reps`）/ `cl_callback` / `local_transport_addr` + `transport_addr_set` + `shutdown` / `join_in_progress` + `join_phase`；`struct midr_node_entry` 多出 `is_adjacent`（邻居标记）。
