# 第一组与第二组正式接口文档

## 1. 接口范围

第一组和第二组共同运行在独立 `midrd` 进程内，主路径采用进程内 C 调用：

```text
第一组 discovery / Membership / Link-NDS / measurement
  -> midr_topology_*()
  -> 第二组 owned / canonical / flood / LSDB / TED / SPF
```

正式接口实现提交为：

```text
7ea4038c4d midrd: expose native group integration APIs
```

调用方只包含：

```c
#include "midrd/midr-context.h"
#include "midrd/midr-topology.h"
```

接口复用 FRR 通用 `struct ipaddr` 和 `ifindex_t`，不使用 `struct bgp`、`struct peer`、BGP Router-ID、AFI/SAFI、BGP FSM、BGP RIB 或 selected path。MIDR `node_id` 是独立的非零 32 位节点标识，由 `midrd` 配置和持有。

## 2. 职责边界

第一组负责：

- 发现本节点及邻接关系；
- 维护本节点 Membership；
- 维护本节点发出的有向 Link；
- 产生 RTT、loss、available bandwidth 和测量序号；
- 维护每个对象的单调 `version`；
- 提供当前本地事实表的完整一致 snapshot；
- Provider 重启、版本丢失或状态异常时发起 resync。

第二组负责：

- 校验本地 ownership、字段和值域；
- 对增量和完整 snapshot 做原子事务提交；
- 维护 version floor，拒绝旧版本和同版本冲突；
- 生成并维护 owned Link-State Object；
- 负责 canonical、生命周期、scope、洪泛、LSDB、TED 和 SPF；
- 失败时保留上一个完整一致视图。

第一组不得直接操作第二组的 owned、canonical、transport、LSDB、TED 或 SPF 私有结构，也不直接构造第二组 wire frame。

## 3. Runtime Context

```c
struct midr_context;

struct midr_context *midr_context_get_default(void);
```

`midr_context` 由 `midrd` 创建和销毁，第一组只持有 opaque 指针。默认 context 在 daemon runtime 初始化完成后可用；未初始化或退出阶段返回 `NULL`。

本文件中的所有接口必须在 `midrd` event thread 调用。Topology 写接口是同步事务：返回 `0` 时提交已经完成；返回错误时本次输入未成为新的正式视图。提交期间同步重入另一个 topology 写接口返回 `-EBUSY`。

## 4. 数据结构

### 4.1 Policy

```c
enum midr_policy_state {
    MIDR_POLICY_ALLOWED = 0,
    MIDR_POLICY_BLOCKED,
};
```

`BLOCKED` 按该对象撤销处理，不作为可传播对象提交。

### 4.2 Node / Membership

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

### 4.3 Link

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

### 4.4 Snapshot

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

## 5. 增量接口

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

## 6. Provider 注册与 Resync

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

## 7. 返回值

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

## 8. Prefix 与 IPC 边界

Prefix 不由第一组 topology 接口重复提交。外部 `bgpd` Prefix adapter 使用独立 Prefix IPC；不运行 `bgpd` 时，MIDR 的 Membership、Link-State 洪泛、LSDB/TED 和 SPF 仍独立工作。

Local Fact IPC 继续用于外部 Provider和测试，不是第一组迁入 `midrd` 后的正式主路径。进程内 topology API 与 Local Fact IPC 不得同时管理同一个本地事实集合。

## 9. 验收条件

- 第一组只包含 `midr-context.h`、`midr-topology.h` 和所需 FRR 通用头，不包含 `bgpd` 私有头；
- Node、IPv4 Link、IPv6 Link 的 upsert、withdraw 和 version 冲突行为正确；
- Provider 重启后可以用低版本完整 snapshot 建立新 epoch；
- snapshot 获取失败、非法对象、容量失败和提交失败均保留旧一致视图；
- resync 失败期间增量明确返回 `-EAGAIN`，恢复后可继续提交；
- 不启动 `bgpd` 时，第一组输入仍能形成 owned/canonical 对象并完成独立洪泛。
