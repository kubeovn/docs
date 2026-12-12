# VPC NAT 网关有状态高可用

当 `spec.replicas` 大于 1 时，VPC NAT 网关会运行多个副本，OVN 将 VPC 流量路由到这些副本。基础用法见[动态 LAN IP 与高可用](./vpc.md#lan-ip)和 [BFD 健康检测与故障切换](./vpc.md#bfd)。本文介绍两项增强：

- **Conntrack 同步**（`spec.conntrackSync`）：副本之间共享连接跟踪表项，一个副本 NAT 过的连接在被另一个副本接管后依然可用。
- **高可用模式**（`spec.haMode`）：`ActiveActive` 将流量分担到所有副本；`ActiveBackup` 只将流量发往选举出的一个副本，并且只有该副本持有 EIP。

该功能从 Kube-OVN v1.18 开始支持。

## 实现原理

### Conntrack 同步

开启 conntrack 同步后，每个网关 Pod 会运行一个 `conntrackd` sidecar 容器。它与 `vpc-nat-gw` 容器共享网络命名空间，因此也共享 conntrack 表。

- 守护进程运行在 FTFW 模式，通过网关子网网卡（`eth0`）将本副本的 IPv4 TCP、UDP 和 ICMP 表项组播给其他副本，丢失的消息会被重传。
- 从其他副本收到的表项直接写入内核 conntrack 表（`DisableExternalCache`），因此任一副本都可以转换任一连接。
- 新 Pod 启动时会向其他副本请求完整的表（`StartupResync`），因此替换的副本可以恢复被替换副本的连接。
- sidecar 会在 Pod 内设置 `net.netfilter.nf_conntrack_tcp_be_liberal=1` 和 `net.netfilter.nf_conntrack_tcp_loose=1`。否则内核会将从其他副本接管的连接的报文标记为 INVALID。
- 只同步 IPv4 表项。网关只对 IPv4 做 NAT，IPv6 流量只做路由，不需要状态。在双栈子网中，同步通道绑定 `eth0` 的 IPv4 地址。
- `multicastGroup` 为空时，组播组根据网关 UID 在 `239.0.0.0/8` 中生成，因此同一子网中的两个网关不会交换状态。默认 UDP 端口为 `3780`。

### ActiveActive

`ActiveActive` 是默认模式，与之前的行为一致。每个副本都是 OVN 策略路由的下一跳，并持有所有 EIP。开启 conntrack 同步后，当某个副本故障、流量切换到其他副本时，连接依然可用。

### ActiveBackup

在 `ActiveBackup` 模式下，`kube-ovn-controller` 选举出唯一的主副本：

- 候选副本必须处于 Ready 状态、已完成初始化、未处于删除中；开启 BFD 时，还必须在 OVN 中 BFD 状态为 up。
- 当前主副本健康时保持不变，恢复的副本不会抢回流量。
- 否则选择创建时间最早的健康副本。

主副本：

- 是 OVN 策略路由（优先级 `29200`）的唯一下一跳；
- 唯一持有 EIP，因此 ARP 和 BGP 只从一处通告 EIP；
- 带有注解 `ovn.kubernetes.io/vpc_nat_gw_active: "true"` 和 `controller.kubernetes.io/pod-deletion-cost: "100"`，滚动更新和缩容时优先删除备副本；
- 记录在 `status.activeInstance` 中。

备副本保留所有 NAT 规则，开启 conntrack 同步时还保留同步过来的 conntrack 表，带有注解 `ovn.kubernetes.io/vpc_nat_gw_active: "false"`。

开启 BFD 时，备副本会作为一条额外 reroute 策略（优先级 `29180`）的下一跳。该策略低于匹配条件相同的 drop 策略（`29190`），因此不会承载流量。它的作用只是让 OVN 通过 BFD 探测备副本，故障切换时切到一条已确认可达的路径。

故障切换按以下顺序进行：

1. 新的主副本添加 EIP 并发送免费 ARP。
2. OVN 策略路由切换到新的主副本。
3. 降级原主副本：删除其 EIP。
4. 主副本再次发送免费 ARP。

由于降级放在最后，节点宕机不会拖慢故障切换。无法降级的原主副本会被隔离：以 0 宽限期删除其 Pod，并在网关上记录 `ActiveInstanceFenced` 事件。

## 前提条件

- 高可用网关：`spec.replicas` 大于 1。高可用网关的副本不会调度到同一节点，因此集群中可调度的节点数至少要等于副本数。
- 使用 conntrack 同步时，网关子网需为 IPv4 或双栈。
- 网关子网上副本之间的 UDP 组播流量必须放通，请检查作用于网关 Pod 的安全组或网络策略。
- 强烈建议开启 BFD。未开启 BFD 时，故障切换要等待 Kubernetes 将 Pod 标记为 NotReady，节点故障后约 40 秒。开启 BFD 后约 1 秒。
- 使用 BGP 时，`ovn-vpc-nat-config` ConfigMap 中的 `bgpSpeakerImage` 必须指向该版本或更新版本的 `kube-ovn` 镜像。旧版 speaker 会从每个副本通告所有 EIP，导致 `ActiveBackup` 失效。控制器会根据该 ConfigMap 重新生成网关 Deployment，请不要直接修改 Deployment 中的镜像。

## 配置参考

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `haMode` | string | `ActiveActive` | `ActiveActive` 或 `ActiveBackup`。`ActiveBackup` 要求 `replicas > 1`。可在网关运行中修改，不会重启 Pod。 |
| `conntrackSync.enabled` | boolean | `false` | 是否在副本之间同步 conntrack 表项。要求 `replicas > 1`。修改该字段会重建网关 Pod。 |
| `conntrackSync.multicastGroup` | string | 根据网关 UID 生成 | IPv4 组播组，建议使用 `239.0.0.0/8`。不允许使用 `224.0.0.0/24`。 |
| `conntrackSync.port` | int32 | `3780` | 同步通道的 UDP 端口。 |

| 状态字段 | 说明 |
| :--- | :--- |
| `status.activeInstance` | `ActiveBackup` 模式下主副本 Pod 的名称；其他模式或未选出主副本时为空。 |
| `status.conntrackSync.enabled` | 是否配置了 conntrack 同步。 |
| `status.conntrackSync.multicastGroup` | 实际使用的组播组，包括自动生成的组播组。 |
| `status.conntrackSync.port` | 实际使用的 UDP 端口。 |
| `status.conntrackSync.ready` | 所有副本的 `conntrackd` 容器是否都已就绪。 |

Webhook 会拒绝以下配置：

- `replicas` 为 1 或未设置时开启 `conntrackSync.enabled` 或设置 `haMode: ActiveBackup`；
- 在纯 IPv6 网关子网上开启 conntrack 同步；
- `multicastGroup` 不是 IPv4 组播地址，或位于 `224.0.0.0/24`；
- 同一子网中两个网关使用相同的组播组和端口进行同步；
- `haMode: ActiveBackup` 同时开启 BGP graceful restart（通过 `bgpSpeaker.enableGracefulRestart` 或 `bgpSpeaker.extraArgs` 中的 `--graceful-restart`）。否则 BGP 对端会在重启时间内保留已故障主副本的路由。

## 示例

以下示例使用[配置外部网络](./vpc.md#_2)中的外部网络 `ovn-vpc-external-network`，并已按[开启 VPC 网关功能](./vpc.md#vpc_3)开启 VPC NAT 网关功能。

### VPC 和网关子网

网关开启 BFD 需要 VPC 开启 `enableBfd` 并配置 BFD 端口：

```yaml
apiVersion: kubeovn.io/v1
kind: Vpc
metadata:
  name: vpc1
spec:
  namespaces:
    - ns1
  enableBfd: true
  bfdPort:
    enabled: true
    ip: 10.0.1.250
---
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: vpc1-subnet1
spec:
  vpc: vpc1
  protocol: IPv4
  cidrBlock: 10.0.1.0/24
  gateway: 10.0.1.1
  namespaces:
    - ns1
```

### ActiveActive 并开启 conntrack 同步

```yaml
apiVersion: kubeovn.io/v1
kind: VpcNatGateway
metadata:
  name: gw-aa
spec:
  vpc: vpc1
  subnet: vpc1-subnet1
  externalSubnets:
    - ovn-vpc-external-network
  replicas: 2
  haMode: ActiveActive
  internalSubnets:
    - vpc1-subnet1
  bfd:
    enabled: true
    minRX: 300
    minTX: 300
    multiplier: 3
  conntrackSync:
    enabled: true
    # multicastGroup: 239.1.2.3
    # port: 3780
```

### ActiveBackup 并开启 conntrack 同步、BFD 和 BGP

```yaml
apiVersion: kubeovn.io/v1
kind: VpcNatGateway
metadata:
  name: gw-ab
spec:
  vpc: vpc1
  subnet: vpc1-subnet1
  externalSubnets:
    - ovn-vpc-external-network
  replicas: 3
  haMode: ActiveBackup
  internalSubnets:
    - vpc1-subnet1
  bfd:
    enabled: true
    minRX: 300
    minTX: 300
    multiplier: 3
  conntrackSync:
    enabled: true
  bgpSpeaker:
    enabled: true
    asn: 65500
    remoteAsn: 65000
    neighbors:
      - 192.168.100.1
    holdTime: 5s
    enableGracefulRestart: false
```

`holdTime` 应尽量短：它决定了已故障的主副本在 BGP 对端保持通告的最长时间。

### EIP 和 NAT 规则

两种模式下 EIP 和 NAT 规则的配置方式相同。注解 `ovn.kubernetes.io/bgp: "true"` 表示由网关的 BGP speaker 通告该 EIP：

```yaml
apiVersion: kubeovn.io/v1
kind: IptablesEIP
metadata:
  name: eip-snat
  annotations:
    ovn.kubernetes.io/bgp: "true"
spec:
  natGwDp: gw-ab
  externalSubnet: ovn-vpc-external-network
---
apiVersion: kubeovn.io/v1
kind: IptablesSnatRule
metadata:
  name: snat-subnet1
spec:
  eip: eip-snat
  internalCIDR: 10.0.1.0/24
---
apiVersion: kubeovn.io/v1
kind: IptablesEIP
metadata:
  name: eip-dnat
  annotations:
    ovn.kubernetes.io/bgp: "true"
spec:
  natGwDp: gw-ab
  externalSubnet: ovn-vpc-external-network
---
apiVersion: kubeovn.io/v1
kind: IptablesDnatRule
metadata:
  name: dnat-web
spec:
  eip: eip-dnat
  protocol: tcp
  externalPort: "80"
  internalIp: 10.0.1.10
  internalPort: "8080"
```

### 切换高可用模式

可以在网关运行中切换高可用模式，不会重启 Pod：

```bash
kubectl patch vpc-nat-gw gw-ab --type merge -p '{"spec":{"haMode":"ActiveActive"}}'
```

- `ActiveActive` 切换到 `ActiveBackup`：控制器选举一个已持有 EIP 的副本为主副本，将路由收敛到该副本，然后删除其他副本上的 EIP。
- `ActiveBackup` 切换到 `ActiveActive`：控制器将 EIP 恢复到所有副本，将流量路由到所有副本，并清除角色注解。

而开启或关闭 conntrack 同步会重建网关 Pod：

```bash
kubectl patch vpc-nat-gw gw-aa --type merge -p '{"spec":{"conntrackSync":{"enabled":true}}}'
```

## 验证与排障

以下命令使用这些变量。除非设置了 `spec.namespace`，网关 Pod 创建在 `kube-ovn-controller` 所在的 Namespace（通常为 `kube-system`）：

```bash
GW=gw-ab
NS=kube-system
POD=$(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o jsonpath='{.items[0].metadata.name}')
```

### 网关状态

`ConntrackSync` 列默认显示，`Active` 列需要 `-o wide`：

```bash
# kubectl get vpc-nat-gw $GW -o wide
NAME    NAMESPACE   VPC    SUBNET         IPS                              REPLICAS   READY   BFD    CONNTRACKSYNC   ACTIVE                              AGE
gw-ab               vpc1   vpc1-subnet1   10.0.1.2,10.0.1.3,10.0.1.4       3          true    true   true            vpc-nat-gw-gw-ab-6f8b7d9c4-x2k8p   12m
```

查看模式、主副本和同步状态：

```bash
kubectl get vpc-nat-gw $GW -o jsonpath='{.spec.haMode}{"\n"}{.status.activeInstance}{"\n"}{.status.conntrackSync}{"\n"}'
```

查看每个副本的角色、节点和就绪状态。`ActiveBackup` 模式下应只有一个副本为 `true`；`ActiveActive` 模式下该列为空：

```bash
kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o custom-columns='NAME:.metadata.name,NODE:.spec.nodeName,ACTIVE:.metadata.annotations.ovn\.kubernetes\.io/vpc_nat_gw_active,COST:.metadata.annotations.controller\.kubernetes\.io/pod-deletion-cost,READY:.status.containerStatuses[*].ready'
```

选举和隔离会以事件形式记录在网关上：

```bash
kubectl get events -A --field-selector involvedObject.kind=VpcNatGateway,involvedObject.name=$GW
```

查看控制器的决策日志：

```bash
kubectl -n kube-system logs deploy/kube-ovn-controller | grep -E "nat gw $GW|NAT gateway $GW"
```

### OVN 路由和 BFD

列出网关的策略路由。`29200` 承载流量：`ActiveBackup` 模式下只包含主副本，`ActiveActive` 模式下包含所有副本。`29190` 在没有可用副本时丢弃流量。`29180` 只在 `ActiveBackup` 模式且开启 BFD 时存在，包含所有备副本：

```bash
kubectl ko nbctl --columns=priority,match,action,nexthops,bfd_sessions find Logical_Router_Policy external_ids:vpc-nat-gateway=$GW
```

每个副本（包括备副本）都应有一个状态为 `up` 的 BFD 会话。状态为 `admin_down` 的备副本无法被选举：

```bash
kubectl ko nbctl --columns=dst_ip,status find BFD external_ids:vpc-nat-gateway=$GW
```

检查副本的 BFD 守护进程：

```bash
kubectl -n $NS exec $POD -c bfdd -- bfdd-control status
```

### EIP 和 ARP

`ActiveBackup` 模式下只有主副本在 `net1` 上持有 EIP。对比各副本：

```bash
for p in $(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o name); do
  echo "== $p"
  kubectl -n $NS exec $p -c vpc-nat-gw -- ip -4 addr show dev net1
done
```

观察故障切换时发送的免费 ARP：

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- tcpdump -nni net1 arp
```

如果上游路由器仍将流量发往原主副本，请对比路由器上该 EIP 对应的 MAC 地址与主副本 `net1` 的 MAC 地址：

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- ip link show net1
```

### BGP 通告

每个 speaker 只通告本副本持有的 EIP。`ActiveBackup` 模式下只有主副本的 speaker 应通告 EIP。speaker 会立即响应地址变化，并每 5 秒做一次兜底同步：

```bash
kubectl -n $NS logs $POD -c vpc-nat-gw-speaker --tail=50
```

在 BGP 对端上检查每个 EIP 只有一个下一跳，即主副本 `net1` 的地址。

### Conntrack 同步

检查 sidecar 是否以预期的组播组和端口启动。第一行日志为 `synchronizing conntrack entries from <ip> over <group>:<port> on eth0`：

```bash
kubectl -n $NS logs $POD -c conntrackd
```

查看守护进程统计。每个副本 `multicast traffic` 部分的 `bytes sent` 和 `bytes recv` 应持续增长，`msg lost` 和 `msg malformed` 应很少或为 0：

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -s
```

查看本副本导出给其他副本的表项：

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -i
```

检查副本之间是否共享内核表。在每个副本上执行相同查询，一条经过 NAT 的连接（例如访问 `1.1.1.1`）应出现在所有副本上：

```bash
for p in $(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o name); do
  echo "== $p"
  kubectl -n $NS exec $p -c vpc-nat-gw -- conntrack -L -d 1.1.1.1 2>/dev/null
done
```

对比表项数量和插入错误。某个副本上 `insert_failed` 或 `drop` 持续增长，说明有表项无法插入，例如两个 `ActiveActive` 副本 SNAT 到同一 EIP 时发生端口冲突：

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- conntrack -C
kubectl -n $NS exec $POD -c vpc-nat-gw -- conntrack -S
```

检查 `eth0` 是否已加入组播组，以及副本之间是否有同步报文：

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- ip maddr show dev eth0
kubectl -n $NS exec $POD -c vpc-nat-gw -- tcpdump -nni eth0 udp port 3780
```

检查 sidecar 配置的 iptables 规则和 sysctl：

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- sh -c 'iptables-save | grep 3780'
kubectl -n $NS exec $POD -c vpc-nat-gw -- sysctl net.netfilter.nf_conntrack_tcp_be_liberal net.netfilter.nf_conntrack_tcp_loose
```

强制重新同步：先从内核表重建内部缓存，再向其他副本请求完整的表：

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -R
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -n
```

### 测试故障切换

从 VPC 内的 Pod 向外部地址发起一个持续的连接，然后删除主副本：

```bash
kubectl -n ns1 exec -it <vpc-pod> -- ping <external-ip>
```

```bash
ACTIVE=$(kubectl get vpc-nat-gw $GW -o jsonpath='{.status.activeInstance}')
kubectl -n $NS delete pod $ACTIVE
kubectl get vpc-nat-gw $GW -o jsonpath='{.status.activeInstance}{"\n"}' -w
```

开启 BFD 时，`status.activeInstance` 应在约 1 秒内切换到另一个副本。开启 conntrack 同步时，已建立的 TCP 连接不受影响。如需模拟节点故障而非 Pod 删除，可停止主副本所在节点的 kubelet 或关闭该节点。

### 常见问题

| 现象 | 可能原因 | 检查项 |
| :--- | :--- | :--- |
| `status.conntrackSync.ready` 为 `false` | 某个 `conntrackd` 容器未就绪，或副本数不足 | `conntrackd` 容器日志和就绪状态 |
| `conntrackd` 退出并报 `no IPv4 address on sync interface` | 网关子网为纯 IPv6 | 子网的 `protocol` |
| `conntrackd -s` 中 `bytes recv` 一直为 0 | 副本之间的组播被阻断 | 网关 Pod 上的安全组和网络策略，在 `eth0` 上 `tcpdump` |
| 没有主副本，`status.activeInstance` 为空 | 没有健康副本：未就绪、未初始化或 BFD 不为 `up` | Pod 状态、`find BFD` 输出、控制器日志 |
| 备副本 BFD 会话一直为 `admin_down` | 缺少 `29180` 策略 | `find Logical_Router_Policy` 输出、网关的 `bfd.enabled` |
| `ActiveBackup` 模式下 EIP 被多个副本通告 | `bgpSpeakerImage` 版本过旧 | `vpc-nat-gw-speaker` 容器的镜像 |
| 网关被拒绝并报 `cannot be used with bgpSpeaker.enableGracefulRestart` | 开启了 graceful restart | 设置 `enableGracefulRestart: false` 并从 `extraArgs` 中移除 `--graceful-restart` |
| 故障切换后已建立的连接被重置 | 未开启 conntrack 同步，或连接不是 IPv4 TCP、UDP、ICMP | `spec.conntrackSync.enabled`、新主副本上的 `conntrack -L` |

## 使用限制

- conntrackd 面向故障切换设计，而非主副本之间的实时共享。`ActiveActive` 模式下，如果连接的第一个回包在表项同步之前到达另一个副本，该回包可能被丢弃。TCP 会重传，但单包的 UDP 交互可能失败。对此敏感的场景建议使用 `ActiveBackup`。
- `ActiveActive` 模式下回程路径不对称时，ICMP echo 可能失败：同步的 ICMP ID 可能与发起请求的副本上 `--random-fully` 随机化后的 ID 不一致。
- 与 API Server 断开但仍可被路由器访问的原主副本，会一直持有 EIP，直到其节点恢复后被隔离。较短的 BGP hold time 可以降低影响。
- 未开启 BFD 时，故障切换需要等待 Kubernetes 将 Pod 标记为 NotReady，节点故障后约 40 秒。
- 只同步 IPv4 TCP、UDP 和 ICMP 表项。其他协议（例如 SCTP）的表项只保留在本副本。
