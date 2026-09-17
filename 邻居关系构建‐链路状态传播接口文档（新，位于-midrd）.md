# 第一组与第二组正式接口文档

## 1. 接口范围

第一组和第二组共同运行在独立 `midrd` 进程内，主路径采用进程内 C 调用：

```text
第一组 discovery / Membership / Link-NDS / measurement
  -> midr_peer_session_*() / midr_topology_*()
  -> 第二组 owned / canonical / flood / LSDB / TED / SPF
```

已交付的 topology/SPF 接口实现提交为：

```text
7ea4038c4d midrd: expose native group integration APIs
```

Topology 调用方当前只包含：

```c
#include "midrd/midr-context.h"
#include "midrd/midr-topology.h"
```

动态邻居接口实现后增加：

```c
#include "midrd/midr-peer.h"
```

接口复用 FRR 通用 `struct ipaddr` 和 `ifindex_t`，不使用 `struct bgp`、`struct peer`、BGP Router-ID、AFI/SAFI、BGP FSM、BGP RIB 或 selected path。MIDR `node_id` 是独立的非零 32 位节点标识，由 `midrd` 配置和持有。

当前交付状态必须区分如下：

| 接口范围 | 状态 | 代码基线 |
| --- | --- | --- |
| Node/Membership、Link/NDS、measurement、snapshot/resync | 已实现并验证 | `7ea4038c4d` |
| 原生 MIDR TCP listener、静态 `--peer`、Session FSM | 已在第二组内部实现并验证 | `30cb477c2f` 及后续提交 |
| 第一组动态邻居 request/release、状态查询与通知 | 本文已冻结契约，代码待补 | F5.1 |

在 F5.1 完成前，静态 `--peer` 可用于 containerlab 和独立运行验证，但不得据此声明第一组 discovery 已完成动态建邻接线。

## 2. 职责边界

第一组负责：

- 发现本节点及邻接关系；
- 决定本机期望建立或释放哪些 MIDR 邻居，并提交邻居意图；
- 维护本节点 Membership；
- 维护本节点发出的有向 Link；
- 产生 RTT、loss、available bandwidth 和测量序号；
- 维护每个对象的单调 `version`；
- 提供当前本地事实表的完整一致 snapshot；
- Provider 重启、版本丢失或状态异常时发起 resync。

第二组负责：

- 维护邻居 registry，并将第一组的邻居意图转换为实际 MIDR TCP Session；
- 负责 listener/connect/accept、HELLO、KEEPALIVE、Hold Timer、连接碰撞、自动重连和 Session generation；
- 校验本地 ownership、字段和值域；
- 对增量和完整 snapshot 做原子事务提交；
- 维护 version floor，拒绝旧版本和同版本冲突；
- 生成并维护 owned Link-State Object；
- 负责 canonical、生命周期、scope、洪泛、LSDB、TED 和 SPF；
- 失败时保留上一个完整一致视图。

第一组不得直接调用 `midr_transport_*()`，不得直接操作第二组的 peer registry、owned、canonical、transport、LSDB、TED 或 SPF 私有结构，也不直接构造第二组 wire frame。

## 3. Runtime Context

```c
struct midr_context;

struct midr_context *midr_context_get_default(void);
```

`midr_context` 由 `midrd` 创建和销毁，第一组只持有 opaque 指针。默认 context 在 daemon runtime 初始化完成后可用；未初始化或退出阶段返回 `NULL`。

本文件中的所有接口必须在 `midrd` event thread 调用。Topology 写接口是同步事务：返回 `0` 时提交已经完成；返回错误时本次输入未成为新的正式视图。提交期间同步重入另一个 topology 写接口返回 `-EBUSY`。

## 4. 邻居意图与原生 MIDR Session

### 4.1 责任模型

第一组负责建邻决策，第二组负责 Session 机制：

```text
第一组 discovery
  -> request/release 本机期望邻居
  -> 第二组 peer registry
  -> MIDR TCP connect/accept
  -> HELLO 身份校验
  -> MIDR Session Established
  -> snapshot/EOR、增量洪泛和自动重连
```

`request()` 只登记本机意图，不负责通知对端。v1 要求第一组通过自己的 discovery 机制使两端分别提交对称意图。TCP 只提供可靠有序字节流，MIDR 自己维护 HELLO、KEEPALIVE、Hold Timer、Session generation、snapshot/EOR、对象 sequence、withdraw 和 lifetime。

### 4.2 公开结构与函数

为尽量降低第一组从旧 `bgpd` 实现迁移的改动，保留旧函数名，替换已经失效的 BGP 参数：

```c
struct midr_peer_endpoint {
    struct ipaddr address;
    uint16_t port;       /* host byte order */
    uint32_t scope_id;   /* IPv6 link-local interface scope; otherwise 0 */
};

struct midr_peer_session_request_info {
    struct midr_peer_endpoint remote;
    uint32_t expected_node_id;
};

enum midr_peer_release_reason {
    MIDR_PEER_RELEASE_ADMIN = 0,
    MIDR_PEER_RELEASE_NODE_DOWN,
    MIDR_PEER_RELEASE_POLICY,
};

int midr_peer_session_request(
    struct midr_context *ctx,
    const struct midr_peer_session_request_info *request);

int midr_peer_session_release(
    struct midr_context *ctx,
    const struct midr_peer_endpoint *remote,
    enum midr_peer_release_reason reason);
```

`address` 支持 IPv4 和 IPv6，`port` 必须非零。IPv6 link-local 地址必须提供有效 `scope_id`；IPv4 和非 link-local IPv6 的 `scope_id` 必须为零。第一组动态 discovery 提交的 `expected_node_id` 必须非零，并应与它用于 Link `remote_node_id` 的稳定标识一致。

旧接口的以下字段不进入新接口：

| 旧 `bgpd` 字段 | 新语义 |
| --- | --- |
| `remote_as` | 删除；MIDR Session 没有 BGP AS 语义 |
| `afi` / `safi` | 删除；该连接只承载 MIDR frame |
| `update_source` | 不作为 v1 的 per-peer 公开参数；本地 listener/source 由 `midrd` 配置和内核选路决定 |
| `ebgp_multihop` | 删除；MIDR 不区分 iBGP/eBGP |
| `password` | 当前未实现，不得被静默忽略；后续认证另行扩展 transport 配置 |
| `policy_tags` | 删除；邻居准入由第一组 discovery/policy 决定 |

### 4.3 Request 与 Release 语义

`midr_peer_session_request()` 的语义为：

```text
不存在该 discovery intent：
  创建 peer registry 条目，记录 endpoint 与 expected_node_id，开始连接。

已存在且 endpoint/node_id 相同：
  幂等成功，不重复创建 Session，也不重置当前 generation。

相同 endpoint 但 expected_node_id 冲突：
  返回 -EEXIST，保留原意图和现有 Session。

容量或参数非法：
  返回对应错误，不产生半个 registry 条目。
```

返回 `0` 只表示期望邻居已经登记且连接流程已启动，不表示 Session 已经 Established。远端暂时不可达不要求第一组周期重试；第二组保持 desired intent 并按 transport 策略自动重连。

`midr_peer_session_release()` 只撤销第一组 discovery 来源的本机意图。重复 release 和释放已经不存在的 discovery intent 均幂等返回 `0`。若同一 endpoint 仍由静态配置需要，实际 Session 保留；否则停止重连并关闭连接。Release 不隐式撤销第一组提交的 Membership 或 Link，也不直接删除 canonical、LSDB 或 TED 对象。

### 4.4 HELLO 身份与状态通知

TCP connect/accept 完成不等于 MIDR Session Established。第二组必须先发送并校验 MIDR HELLO；只有 HELLO 中的远端 node ID 与 `expected_node_id` 相等后，Session 才进入 Established，随后才允许发送本机 snapshot/EOR 和普通洪泛对象。身份不匹配时关闭连接，不把该连接加入正式洪泛邻居集合，并通过状态接口报告错误。

第一组通过只读状态接口观察结果，不接管 Session FSM：

```c
enum midr_peer_session_state {
    MIDR_PEER_SESSION_DOWN = 0,
    MIDR_PEER_SESSION_CONNECTING,
    MIDR_PEER_SESSION_ESTABLISHED,
    MIDR_PEER_SESSION_IDENTITY_MISMATCH,
};

struct midr_peer_session_status {
    struct midr_peer_endpoint remote;
    uint32_t expected_node_id;
    uint32_t remote_node_id;
    enum midr_peer_session_state state;
    uint64_t generation;
    int last_error;
};

struct midr_peer_session_observer {
    void (*state_changed)(
        struct midr_context *ctx,
        const struct midr_peer_session_status *status,
        void *arg);
};

int midr_peer_session_status_get(
    struct midr_context *ctx,
    const struct midr_peer_endpoint *remote,
    struct midr_peer_session_status *status);

int midr_peer_session_observer_register(
    struct midr_context *ctx,
    const struct midr_peer_session_observer *observer,
    void *arg);

void midr_peer_session_observer_unregister(struct midr_context *ctx);
```

一个 context 只注册一个第一组 observer。状态回调在 `midrd` event thread 执行，参数只在回调期间有效。回调发生时内部状态已经提交；回调内可以查询状态，但不得同步调用 request/release 或 topology 写接口，需要变更时应投递新的 FRR event。

`generation` 由第二组分配，每次成功建立新的 MIDR Session 时递增。迟到的旧 generation frame、write completion 或 close 事件不得污染新 Session。第一组不得生成、保存或比较 generation 来驱动重连。

### 4.5 断连、重连与拓扑关系

Session 非预期断开时，第二组负责：

1. 丢弃该 Session 尚未提交的 snapshot staging 和发送完成状态；
2. 清理该邻居的 advertisement/session 关系；
3. 保留最后 committed canonical、LSDB、TED 和 SPF 旧一致视图；
4. 只要 desired intent 仍存在，就自动重连并在新 generation 完成 HELLO、snapshot/EOR 和增量重同步；
5. 远端对象按现有 lifetime/floor 规则到期，不因一次 Session 闪断立即删除。

第一组不得仅因 Session Down 就撤销仍然有效的本地 Membership 或 Link。只有 discovery、NDS、measurement 或 policy 已经判定本地事实失效时，才提交相应 topology withdraw。

第一组主动取消邻居时，推荐顺序为：

```text
提交已经失效的本地 Link withdraw
-> 确认 topology 接口返回 0
-> midr_peer_session_release()
```

Topology withdraw 与 Session release 是两个独立动作；没有 Link 并不自动禁止控制面邻居，释放控制面邻居也不等同于 Link-State Object 撤销。

### 4.6 静态配置与入站连接

静态 `--peer` 和第一组 discovery 是两个独立 intent 来源。相同 endpoint 可以合并到同一个 peer registry/Session；第一组 release 不得删除仍由静态配置持有的 intent。`midrd` shutdown 由第二组统一停止重连、执行 owned withdrawal、完成有界写出并销毁 transport，第一组不直接 stop/destroy transport。

入站 TCP 连接只有在匹配静态或 discovery intent，并通过 HELLO node ID 校验后，才能成为正式 MIDR 邻居。匹配允许按远端地址关联已配置的 endpoint，以支持 simultaneous-open 时入站 socket 使用临时源端口；最终身份以 HELLO 的 node ID 为准。未匹配 intent 的任意入站连接不得参与洪泛、定时 HELLO/KEEPALIVE、peer node ID 映射或 snapshot/EOR。

### 4.7 当前实现差距

当前 `midr_transport` 已实现 TCP connect/accept、连接碰撞、HELLO/KEEPALIVE 承载、Hold Timer、自动重连、generation、partial I/O、背压以及 written/dropped completion，但 daemon peer registry 仍只由静态 `--peer` 填充。transport 能接受未配置的 inbound socket，而该连接不会完整进入 daemon 的 peer node ID、周期发送和洪泛遍历。

F5.1 必须在公开 `midr_peer_session_*` 层同时维护 daemon peer registry 和 transport registry，不能把 `midr_transport_connect/disconnect()` 直接暴露给第一组。完成代码、定向测试和双栈动态建邻 smoke 前，本节属于冻结接口而非已交付实现。

## 5. 数据结构

### 5.1 Policy

```c
enum midr_policy_state {
    MIDR_POLICY_ALLOWED = 0,
    MIDR_POLICY_BLOCKED,
};
```

`BLOCKED` 按该对象撤销处理，不作为可传播对象提交。

### 5.2 Node / Membership

```c
struct midr_node_update {
    uint32_t node_id;
    uint32_t group_id;
    bool has_transport_address;
    struct ipaddr transport_address;
    uint64_t cap_flags;
    enum midr_policy_state policy_state;
    uint64_t policy_tags;
    uint64_t version;
};
```

`node_id` 必须等于本地 `midrd` node ID，`group_id` 和 `version` 必须非零。当前第二组模型将 Node 映射为本地 Membership。`transport_address`、`cap_flags` 和 `policy_tags` 作为旧调用方兼容字段保留，但当前不编码进第二组 LSDB/TED。

### 5.3 Link

```c
struct midr_link_key {
    uint32_t local_node_id;
    uint32_t remote_node_id;
    uint64_t link_id;
};

struct midr_link_metrics {
    bool has_rtt_us;
    uint32_t rtt_us;
    bool has_loss_ppm;
    uint32_t loss_ppm;
    bool has_available_bandwidth_kbps;
    uint32_t available_bandwidth_kbps;
    uint64_t measurement_seqno;
    uint64_t measurement_timestamp_ms;
};

struct midr_link_update {
    struct midr_link_key key;
    ifindex_t local_ifindex;
    struct ipaddr link_local_address;
    struct ipaddr link_remote_address;
    struct midr_link_metrics metrics;
    enum midr_policy_state policy_state;
    uint64_t policy_tags;
    uint64_t version;
};
```

Link 是有向边。`local_node_id` 必须等于本地 node ID；`remote_node_id` 必须非零且不同于本地节点；两端地址必须同为 IPv4 或同为 IPv6。三个 metric 的 `has_*` 必须为 true，RTT 和 available bandwidth 必须非零，loss 必须小于 1,000,000 ppm。`local_ifindex` 只作为本地 TED/SPF nexthop 元数据，不随远端对象复用。`policy_tags` 当前为兼容字段，不进入 LSDB/TED。

### 5.4 Snapshot

```c
struct midr_topology_snapshot {
    const struct midr_node_update *nodes;
    size_t node_count;
    const struct midr_link_update *links;
    size_t link_count;
    uint64_t snapshot_version;
};
```

Snapshot 只包含本节点拥有的事实，Node 最多一条，Link 最多为第二组配置容量。`snapshot_version` 在当前 Provider epoch 内严格递增且非零。Provider 重启并通过 resync 建立新 epoch 后可以重新从 `1` 开始。

## 6. 增量接口

```c
int midr_topology_node_upsert(struct midr_context *ctx,
                              const struct midr_node_update *node);

int midr_topology_node_withdraw(struct midr_context *ctx,
                                uint32_t node_id,
                                uint64_t version);

int midr_topology_link_upsert(struct midr_context *ctx,
                              const struct midr_link_update *link);

int midr_topology_link_withdraw(struct midr_context *ctx,
                                const struct midr_link_key *key,
                                uint64_t version);
```

新增与更新统一使用 upsert，删除与失效使用 withdraw。Version 规则为：

```text
高版本：提交新状态
同版本同内容：幂等成功
同版本不同内容：-EEXIST
低版本：-ESTALE
```

第一组只有在调用返回 `0` 后才能认为第二组已经接受该状态。错误返回后不得自行假定对象已被部分提交。

## 7. Provider 注册与 Resync

```c
typedef int (*midr_topology_snapshot_get_cb)(
    struct midr_context *ctx,
    struct midr_topology_snapshot *snapshot);

typedef void (*midr_topology_snapshot_release_cb)(
    struct midr_context *ctx,
    struct midr_topology_snapshot *snapshot);

int midr_topology_provider_register(
    struct midr_context *ctx,
    midr_topology_snapshot_get_cb snapshot_get,
    midr_topology_snapshot_release_cb snapshot_release);

void midr_topology_provider_unregister(struct midr_context *ctx);
```

一个 context 只能注册一个 topology provider。重复注册返回 `-EALREADY`。第一组完成事实表初始化后注册，退出前注销。

```c
enum midr_topology_resync_reason {
    MIDR_TOPOLOGY_RESYNC_VERSION_LOST = 0,
    MIDR_TOPOLOGY_RESYNC_PROVIDER_RESTART,
    MIDR_TOPOLOGY_RESYNC_STATE_INCONSISTENT,
};

int midr_topology_resync_begin(
    struct midr_context *ctx,
    enum midr_topology_resync_reason reason);
```

Resync 是同步拉取和提交过程：

```text
建立 resync-required barrier
-> 调用 snapshot_get()
-> 校验整个 snapshot
-> 在 staging 中生成完整候选状态
-> 原子提交
-> 调用 snapshot_release()
-> 清除 barrier
```

`snapshot_get()` 返回错误时不调用 `snapshot_release()`。成功取得 snapshot 后，即使校验或提交失败，也会调用一次 `snapshot_release()`。

任何失败都保留上一个 committed owned/canonical/TED/SPF 视图。Barrier 只有在完整 snapshot 成功提交后清除；期间普通增量返回 `-EAGAIN`。第一组继续维护自己的事实表，修复后重新调用 resync。完整 snapshot 中缺失的旧对象视为撤销，但只有整批成功时才生效。

`midr_topology_snapshot_apply()` 也作为公开的同步 snapshot 提交入口保留；常规第一组接线应优先注册 provider 并通过 `midr_topology_resync_begin()` 处理 epoch 切换。

## 8. 返回值

| 返回值 | 含义 |
| --- | --- |
| `0` | 成功或幂等重复 |
| `-EINVAL` | 参数、ownership、地址族、metric 或枚举非法 |
| `-ENOENT` | 必要 runtime 对象不存在 |
| `-ENOSYS` | resync 时尚未注册 snapshot provider |
| `-EALREADY` | provider 已注册 |
| `-ESTALE` | version 或 snapshot generation 过旧 |
| `-EEXIST` | 同版本内容冲突 |
| `-EAGAIN` | resync barrier 尚未清除 |
| `-EBUSY` | topology 写事务重入 |
| `-ENOSPC`/`-ENOMEM` | 容量或分配失败 |

## 9. Prefix 与 IPC 边界

Prefix 不由第一组 topology 接口重复提交。外部 `bgpd` Prefix adapter 使用独立 Prefix IPC；不运行 `bgpd` 时，MIDR 的 Membership、Link-State 洪泛、LSDB/TED 和 SPF 仍独立工作。

Local Fact IPC 继续用于外部 Provider和测试，不是第一组迁入 `midrd` 后的正式主路径。进程内 topology API 与 Local Fact IPC 不得同时管理同一个本地事实集合。

## 10. 验收条件

- 第一组只包含 `midr-context.h`、`midr-topology.h` 和所需 FRR 通用头，不包含 `bgpd` 私有头；
- Node、IPv4 Link、IPv6 Link 的 upsert、withdraw 和 version 冲突行为正确；
- Provider 重启后可以用低版本完整 snapshot 建立新 epoch；
- snapshot 获取失败、非法对象、容量失败和提交失败均保留旧一致视图；
- resync 失败期间增量明确返回 `-EAGAIN`，恢复后可继续提交；
- 不启动 `bgpd` 时，第一组输入仍能形成 owned/canonical 对象并完成独立洪泛。

动态邻居接口的追加验收条件为：

- request/release 幂等，静态与 discovery intent 相互独立；
- IPv4、IPv6 global 和 IPv6 link-local endpoint 校验正确；
- request 返回成功不冒充 Established，状态查询和通知与实际 FSM 一致；
- 未通过 HELLO node ID 校验的连接不发送 snapshot、不进入洪泛集合；
- desired 邻居断连后自动重连，release 后不再重连；
- simultaneous-open 只保留一条 Session，generation 单调且旧事件无副作用；
- 任意 inbound socket 不能绕过 peer registry 成为正式邻居；
- Session 闪断只清理该邻居的临时状态，旧 committed canonical/TED 保持一致；
- 第一组不包含 `midr-transport.h`，不直接调用 `midr_transport_*()`；
- 不启动 `bgpd` 时，第一组 discovery 可动态建立 IPv4/IPv6 MIDR Session 并完成 snapshot/EOR。
