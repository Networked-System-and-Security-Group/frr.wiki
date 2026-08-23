# MIDR 合栈分支：部署与实验说明

分支 `feat/jyf-group1-group2-integrated` = 第一组（邻居发现）+ 第二组（链路状态传播）合在一起的可运行版本。两组是同一个 bgpd 进程里的函数调用，不走 IPC，必须编成同一个二进制才跑得起来。基线是第二组的 `c344e40ba1`。

> ⚠ **先说最要紧的：别做退网（`midr shutdown`）相关的实验，会让 bgpd 崩掉。** 详见第 9 节。

## 1. 两组怎么分工

```mermaid
graph LR
  A["第一组 NDS<br/>发现邻居、选群、测链路质量"]
  B["第二组 传播链<br/>编码成协议对象、在网里散出去"]
  A -- "报事实：我是谁 / 我到邻居多快多稳" --> B
  B -- "回调：别人是谁 / 别人的链路什么样" --> A
```

- **第一组报事实**：本节点身份、群号、到邻居的链路质量 → 调 `midr_topology_node_upsert` / `link_upsert`
- **第二组管传播**：把事实编码、经 `(4,9) MIDR-LS` 通告出去，再把远端对象回调给第一组
- **第一组不再自己收发拓扑报文**（原先那套 BGP-LS TLV 已整条删除），节点表变成第二组视图的消费者

## 2. 台子长什么样

15 个容器（containerlab），连线如下（就是 `midr-backbone.clab.yaml` 的真实拓扑）：

```mermaid
graph TB
  subgraph G1["群 1（静态群号 1）"]
    r1["r1 代表"]; m1a; m1b
  end
  subgraph B["专职引导 b1–b5（群号 0，彼此手工直连）"]
    b1; b2; b3; b4; b5
  end
  subgraph G2["群 2（静态群号 2）"]
    r2["r2 代表"]; m2a
  end
  subgraph Z["新节点（不配群号，靠引导入网）"]
    z1; z2
  end
  subgraph T["纯过境 t1–t3（不跑 MIDR，只转发）"]
    t1; t2; t3
  end
  t1 --- t2
  t2 --- t3
  t1 --- t3
  b1 --- t1
  b2 --- t1
  b3 --- t2
  b4 --- t3
  b5 --- t3
  r1 --- t1
  m1a --- t1
  m1b --- t2
  r2 --- t2
  m2a --- t3
  z1 --- t3
  z2 --- t1
```

| 角色 | 节点 | conf 要点 |
|---|---|---|
| 过境 | t1 t2 t3 | 一个 `midr` 关键字都没有，只做 underlay 转发 |
| 引导 | b1–b5 | `midr role bootstrap`，**不配** `midr group-id` |
| 代表 | r1 r2 | `midr role group-rep` + `midr group-id` |
| 成员 | m1a m1b m2a | `midr group-id` + 5 条 `midr bootstrap` |
| 新节点 | z1 z2 | **只有** `midr bootstrap`，群号靠 join 拿 |

地址规范：transport（loopback）`10.99.0.<X>`、router-id `10.0.0.<X>`、ASN `65<X>`。X 取值：b1–b5 = 101–105、r1/r2 = 111/121、m1a/m1b = 112/113、m2a = 122、z1/z2 = 191/192、t1–t3 = 201–203。

这个台子有三个特点，实验结论能不能推广取决于它们：**成员之间没有直连**，全靠过境节点转发（真多跳）；**静态邻居走链路地址且不载 LS，MIDR 会话走 transport 载 LS**（两层分离）；**引导之间是手工配的边**（运维手配边的真实样本）。

## 3. 编译

```bash
./bootstrap.sh
./configure --prefix=/usr --sbindir=/usr/lib/frr --libdir=/usr/lib/frr \
  --libexecdir=/usr/lib/frr --localstatedir=/var/run/frr --sysconfdir=/etc/frr \
  --enable-multipath=64 --enable-user=frr --enable-group=frr --enable-vty-group=frrvty \
  --enable-config-rollbacks --disable-doc
make -j$(nproc)
```

三条必知：

- **`--enable-config-rollbacks` 不能省**——它触发 sqlite3 检测，第一组的种子持久化（重启后自举）靠它才链得上。
- **真二进制在 `bgpd/.libs/bgpd`**，`bgpd/bgpd` 只是 libtool 包装脚本，拷错了不生效。
- 改过 `DEFUN` / `DEFPY` / `install_element` 就必须**全量 make**，否则 vtysh 的命令表不重新生成。

## 4. 部署到容器

### 4.0 先把台子建起来

拓扑和 15 个节点的 conf 都在分支里：

```bash
cd midr-test/backbone-lab
sudo clab deploy -t midr-backbone.clab.yaml     # 首次；重建用 sudo clab destroy -t ... 再 deploy
```

`clab.yaml` 里 bind 的是相对路径，所以**整个 `backbone-lab/` 目录拷到哪都能用**，不必放在固定位置。改拓扑的话，节点 conf 可以用同目录的 `gen-backbone-configs.py` 重新生成。

台子起来之后容器名是 `clab-midr-backbone-<节点>`（判据脚本认的就是这个前缀）。**接着往下走 4.1**——容器里自带的是镜像版 FRR，要换成自己编的。

### 4.1 必须换整套，不能只换 bgpd

镜像自带的 `libfrr` 是旧的，新 bgpd 引用了它没有的符号，直接起不来；而只换 libfrr 又轮到镜像自带的 zebra 起不来（它要 22 个 `frrscript_*` 符号，宿主编译没开 Lua）。**解法是整套换成自己编的产物，不混用**：

```bash
for n in t1 t2 t3 b1 b2 b3 b4 b5 r1 r2 m1a m1b m2a z1 z2; do
  C=clab-midr-backbone-$n
  # 宿主 libfrr 依赖、镜像里没有或版本不对的两个库
  docker cp /usr/lib/x86_64-linux-gnu/libunwind.so.8.0.1 $C:/lib/x86_64-linux-gnu/
  docker cp /usr/lib/x86_64-linux-gnu/libyang.so.2.41.0  $C:/lib/x86_64-linux-gnu/
  docker cp lib/.libs/libfrr.so.0.0.0 $C:/lib/libfrr.so.0.0.0
  docker exec -u root $C sh -c \
    'ln -sf libunwind.so.8.0.1 /lib/x86_64-linux-gnu/libunwind.so.8;
     ln -sf libyang.so.2.41.0  /lib/x86_64-linux-gnu/libyang.so.2; ldconfig'
  for d in zebra bgpd staticd mgmtd watchfrr; do
    docker cp $d/.libs/$d $C:/usr/lib/frr/$d
  done
  docker cp vtysh/.libs/vtysh $C:/usr/bin/vtysh     # 理由见 4.3
  docker exec $C sh -c "> /etc/frr/logs/frr.log"     # 日志是 append 的，必清
done
```

**症状对照**：只换了 bgpd → 全网 bgpd 起不来、报 `undefined symbol: frr_daemon_state_load_status`；只换了 libfrr → 轮到 zebra 起不来、报 `undefined symbol: frrscript_names_config_write`。

### 4.2 停机要强杀，检查要覆盖五个 daemon

```bash
docker exec -u root $C sh -c \
  'pkill -9 -x watchfrr; pkill -9 -x bgpd; pkill -9 -x zebra; pkill -9 -x staticd; pkill -9 -x mgmtd;
   rm -f /var/run/frr/*.pid /var/run/frr/*.vty'
for d in watchfrr bgpd zebra staticd mgmtd; do          # 五个都要查
  docker exec $C pgrep -x $d >/dev/null && echo "⚠ $C/$d 还活着"
done
```

**不这么做的症状很迷惑**：`frrinit.sh stop` 之后 watchfrr 可能残留、占着 pid 锁，而它恰好在二进制被替换的窗口里试过拉 bgpd、失败后就不再重试。于是 zebra / staticd / mgmtd 全在，**单单 bgpd 一个不在**，看着像新代码有问题，其实手动跑 `bgpd -d` 好好的。

### 4.3 vtysh 必须一起拷（哪怕没改 CLI）

容器启动时是 vtysh 把 `frr.conf` 灌进各 daemon，它只认自己编译期生成的命令表。旧 vtysh 遇到不认识的新 MIDR 命令会当语法错误丢掉。

**症状**：bgpd 跑得好好的、BGP 会话也正常，**只有 MIDR 那部分静默没配上**（目录空、角色位全无），很难往这上面想。拷它就一行，别去判断"这次改没改 CLI"。

### 4.4 启动顺序 `t → b → r → m → z`，且分两阶段

按依赖链：underlay 先通 → 引导能被找到 → 代表先在位 → 成员才问得到群友 → 新节点最后加入。

```bash
# 阶段一：13 台底座
for n in t1 t2 t3 b1 b2 b3 b4 b5 r1 r2 m1a m1b m2a; do
  docker exec -u root clab-midr-backbone-$n /usr/lib/frr/frrinit.sh start; sleep 2
done
# 等底座收敛（判据：群 2 代表 r2 已经认识成员 m2a）
until docker exec clab-midr-backbone-r2 vtysh -c "show midr nodes" | grep -q 10.0.0.122; do sleep 10; done
# 阶段二：两个新节点
for n in z1 z2; do
  docker exec -u root clab-midr-backbone-$n /usr/lib/frr/frrinit.sh start; sleep 2
done
```

⚠ **千万别用 `sort` 排容器名**。字母序会把 **m**ember 排在 **r**ep 前面，成员先起 → 问引导要代表目录时群里还没有代表 → 直接自任代表建新群，整个视图畸形（群 1 会冒出三个代表）。这与代码无关，老代码同样中招。

⚠ **新节点为什么要等**：新节点的跨群锚点评估要先问对面群的代表要成员名单，而 15 台一起冷启动时那个成员自己还在 join，名单是空的，锚点边就建不出来。

收敛时间：一次 join 要熬两段 60 秒热身，两阶段合计约 4–5 分钟。

## 5. 怎么看它跑起来没有

```bash
V="docker exec clab-midr-backbone-m1a vtysh -c"
$V "show midr self"            # 我是谁：router-id / transport / 群号 / 能力位
$V "show midr nodes"           # 我知道谁：节点表（Age 列 = 距上次收到它的消息多久）
$V "show midr neighbors"       # 我连了谁：会话台账，Origin 列写明这条边为什么建
$V "show midr reps"            # 各群代表目录（新节点入网靠它）
$V "show midr group2"          # 两组之间的接口状态：上报了多少、回调收了多少
$V "show midr group2-remote"   # 拉第二组的远端视图，与我方节点表逐条对账
$V "show midr topology links"  # 第二组视图里的链路（含 rtt / loss）
```

**健康的三个信号**：`show midr self` 群号非 0；`show midr neighbors` 里同群的边都是 Established；`show midr group2` 里 `回调注册: 已注册` 且 node 的 `pending=0`。

## 6. 看日志

### 6.1 日志在哪

两个地方看的是同一份（bind mount）：

```bash
# 宿主上直接看（推荐，不用进容器）
tail -f midr-test/backbone-lab/logs-backbone/m1a/frr.log
# 容器里
docker exec clab-midr-backbone-m1a tail -f /etc/frr/logs/frr.log
```

⚠ **日志是 append 的**，容器重启不会清。实验前先清，否则上一轮的记录会被当成这一轮的（实测出现过 bgpd 根本没起来、判据却报通过）：

```bash
docker exec clab-midr-backbone-m1a sh -c "> /etc/frr/logs/frr.log"
```

不想清的话就先记基线行号，之后只看新增的部分：

```bash
BASE=$(docker exec clab-midr-backbone-m1a sh -c "wc -l < /etc/frr/logs/frr.log")
# …做实验…
docker exec clab-midr-backbone-m1a sh -c "awk 'NR>$BASE' /etc/frr/logs/frr.log"
```

### 6.2 debug 日志要手动开，而且重启就没

`info` / `warn` / `error` 三档一直都输出；**`debug` 档要开频道，且进程一重启就失效**（不写进 conf），每轮实验都得重开：

```bash
docker exec clab-midr-backbone-m1a vtysh -c "configure terminal" \
  -c "log file /etc/frr/logs/frr.log debugging" \
  -c "debug bgp midr" -c "debug bgp midr discovery"
```

两个频道分工：`debug bgp midr` 是通用（节点表增删、被过滤的请求）；`debug bgp midr discovery` 单管入网流程（要名单、挑代表、建连），一次 join 几十条，排查入网卡住时开它。

⚠ **一条写错会静默吞掉后面所有命令**：`vtysh -c A -c B -c C` 里 B 若是未知命令，vtysh 报错中断而 **C 不执行、且提示不明显**。开完查一眼：`vtysh -c "show running-config" | grep ^debug`。

### 6.3 怎么 grep

MIDR 的日志都带中文前缀，按前缀捞即可：

| 想看什么 | grep 什么 |
|---|---|
| 这个节点入网的全过程 | `grep -E "MIDR 加入\|MIDR ctrl\|REP_LIST\|MEMBER_LIST"` |
| 某条边为什么建、为什么拆 | `grep "MIDR 台账"`（每条都写明原因：SAME_GROUP / ATTACH / CL_ANCHOR / MANUAL…） |
| 和第二组的交互 | `grep -E "MIDR facts\|MIDR 远端视图"`（前者是我方上报，后者是对方回调） |
| 探测与链路质量 | `grep "MIDR PM"`（I-1 起探 / I-2 停探 / I-5 指标回灌） |
| 分群决策 | `grep "MIDR CL"` |
| 出问题时先看这个 | `grep -E "MIDR.*(失败\|错误\|拒\|丢弃\|抑制)"` |

⚠ **PM 的日志会淹掉一切**——它每秒对每个邻居打两条（`PM: reply from` 和 `PM I-5:`）。看别的东西时先滤掉：

```bash
grep -vE "PM: reply|PM I-5" frr.log | grep MIDR
```

举个实际的例子，看一条会话断了之后发生了什么：

```bash
grep -vE "PM: reply|PM I-5" logs-backbone/m1a/frr.log | grep -E "10.99.0.113|10.0.0.113"
```

会依次看到台账起计时 → 拆边清账 → 销账 → 停探 → 撤销上报 → 通知分群模块，一条链下来就知道清干净没有。

## 7. 判据脚本

脚本在 `midr-test/` 下。**先看清依赖再决定怎么用**：

- **依赖**：只要 bash + `docker exec`，没有别的。
- **但它写死了这个台子**：容器名前缀 `clab-midr-backbone-*`、15 个节点各自的角色和地址（比如认定 z1 是新节点、r1 是群 1 代表）。**换个环境直接跑会失败**。
- **没有这套台子的两条路**：① 照 4.0 起一套（拓扑和 conf 都在 `midr-test/backbone-lab/`）；② 只读脚本、照它的判据在自己环境里手动核——每条判据都会打印"验的是什么"，照着核即可。
- **跑之前台子必须已冷启动并收敛**，否则判据会因为"场景没造出来"而误报。

| 脚本 | 验什么 | 期望 |
|---|---|---|
| `backbone-discovery/run_backbone_discovery.sh` | 发现链全套：新节点入网、老成员回配、起探、挂靠边、锚点边、死锁自愈、稳态无误触发 | 18 通过 / 0 失败 |
| `backbone-group2/run_dual_source_check.sh` | 两组之间这条数据通道：回调注册、上报无欠账、引导不上报自己、两侧条数一致 | 6 通过 / 0 失败 / 1 没造出场景 |
| `backbone-shutdown/run_backbone_shutdown.sh` | 退网语义 | ⚠ **别跑**，见第 8 节 |

结果分三档：`✓ 通过` / `✗ 失败` / `⚠ 没造出场景`。**第三档不算通过**——它表示这轮没能制造出该判据要验的场景，不能当成功记账。

`midr-test/cl-test/` 和 `pm-test/` 是更早的 netns 测试（星形两跳拓扑），**合栈之后没有再跑过**，结果不可参考。

## 8. 做对照实验的规矩

换代码前后要比结果时：

- **必须全停 → 确认零存活 → 清日志 → 冷启动**，不能挨个 restart。滚动重启会被上一轮的残留污染：先重启的节点会从**还没重启的老状态节点**那里学到过期身份，整轮作废（实测踩过，现象完全像新代码的 bug）。
- **两轮的启动顺序必须一样**（`t → b → r → m → z` + 新节点分阶段）。顺序不同结论就不可比——曾据此误判过"某现象是新代码引入的"，换成同顺序冷启动后发现老代码同样中招。
- **日志是 append 的，实验前必清**。否则上一轮的记录会匹配上判据造成假阳性（实测出现过 bgpd 根本没起来、判据却报通过）。
- **判据要认机制不认结果**。某个状态"对了"老代码也可能凑出来，得连"是谁干的"那条日志一起认。

## 9. 别碰的七件

| # | 别碰 | 后果 / 现象 |
|---|---|---|
| 1 | **退网实验**（手敲 `midr shutdown`、或跑 `backbone-shutdown` 脚本） | 网络有抖动时执行会让 **bgpd abort**。已知缺陷，修好之前别做 |
| 2 | 指望跨群的锚点边断了自愈 | 同群边有 30 秒一拍的扫描会自动重建，**跨群锚点边不会**——掉一条就永久少一条 |
| 3 | 用 `midr keepalive-suppress` 模拟节点下线 | 该命令**已删除**。要模拟下线就停进程（`frrinit.sh stop` 或 `kill -9`），那才是现网形态 |
| 4 | 运行时把普通节点转成引导（`midr role bootstrap`） | 不测不保：转引导本该连带清理挂靠边和手配边，现在没有这套操作。**引导要开机就是引导**（conf 里配好） |
| 5 | 运行时改 `router-id` 或 `midr transport-address` | 不支持。router-id 是对象的键，运行时换等于换身份，旧键的对象会悬在对端视图里；transport 只在配置期生效 |
| 6 | 在宿主上直接用编辑器改容器的 `frr.conf` | 那是 bind mount，编辑器会换掉 inode，**容器里看到的还是旧文件**。要么在容器内截断写，要么重新 deploy |
| 7 | 宿主重启后直接开跑 | containerlab 建的 veth 不随宿主重启恢复。先 `ip -br addr` 确认接口和地址都在，否则会把"线没了"误诊成协议问题 |
