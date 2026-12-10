# VPC Egress Gateway

!!! note

    自定义 VPC 下的子网不支持默认 VPC 下的分布式网关和集中式网关。

    目前自定义 VPC 支持三种和外网互通的方案：VPC NAT 网关、OVN 网关和 Egress Gateway。VPC NAT 网关为每个网关创建一个多网卡 Pod。一个网卡接入自定义 VPC，另一个网卡接入附加网络，Pod 内的 iptables 负责出网和入网。附加网络由 NetworkAttachmentDefinition 和对应子网决定。默认是单副本。`replicas` 大于 1 并开启 BFD 后，失效副本上的流量会切到其余副本。该方式支持的功能最多，使用时间也最长，配置也更复杂。

    OVN 网关使用了 OVN 内部原生支持的各类 NAT 能力实现出网和入网，可通过硬件加速提升性能，通过 OVN 内置的 BFD 实现故障切换，由于暴露的是 OVN 原生的概念，需要用户对 OVN 的使用较为熟悉。

    Egress Gateway 支持多副本同时转发和故障切换，目前只做出网，不做入网。

VPC Egress Gateway 用于控制 VPC（包括默认 VPC）内 Pod 使用一组固定地址访问外部网络，并具有以下特点：

- 通过 ECMP 实现 Active-Active 高可用，可实现吞吐量横向扩展
- 通过 BFD 在网关副本失效后把流量切到其余副本。检测时间约为 `(multiplier + 1) * max(minRX, minTX)`，默认 1000/1000/3 约为 4 秒。这项检查只看网关副本，外部交换机中断不会因此切换
- 支持 IPv6 及双栈
- 可通过 Namespace 选择器和 Pod 选择器实现细粒度路由控制
- 可通过 Node 选择器，实现 Egress Gateway 灵活调度

VPC Egress Gateway 还支持通过 BGP 和 EVPN/VXLAN 与外部网络建立动态路由，详情请参考 [Egress Gateway BGP/EVPN 支持](./vpc-egress-gateway-bgp-evpn.md)。

如需使用网卡指标、conntrack NAT 指标和 JSON 流日志，请参考 [VPC Egress Gateway 可观测性](./vpc-egress-gateway-observability.md)。

同时 VPC Egress Gateway 具有如下限制：

- 外部网卡接入附加网络。附加网络由 NetworkAttachmentDefinition 和对应子网决定。若插件使用自定义 MAC，底层网络必须允许该 MAC，且地址不能与节点已有地址冲突。网关只处理从该 VPC 内 Pod 进入 VPC 网络后发出的出网流量。Pod 从自己的附加网卡直接出网时，不会经过这个网关
- Gateway 多实例模式下需要占用多个 Egress IP
- 目前只支持 SNAT，不支持 EIP 和 DNAT
- 网关状态里不保存源地址转换关系。需要查看时，开启可观测性 sidecar 的 conntrack 流日志

## 实现原理

每个 Egress Gateway 由一个或多个多网卡 Pod 组成。一个网卡接入 VPC，另一个网卡接入附加网络。选中的出网流量先送到网关 Pod，再从外部网卡发出。开启 SNAT 时，外部看到网关外部地址；未开启时，外部仍看到原来的 Pod 地址。

![](../static/vpc-eg-1.png)

默认使用 `trafficPolicy: Cluster` 时，OVN 将可用网关 Pod 的内部 IP 地址作为等价多路径（ECMP）下一跳。使用 Kube-OVN 标准镜像且存在多个下一跳时，OVN 对 IPv4 或 IPv6 报文的源 IP 和目的 IP 进行哈希。下一跳集合稳定时，源 IP 和目的 IP 相同的报文会选择同一个网关 Pod，传输层端口不参与选择。目的 IP 变化时，可能选中其他网关 Pod。同一个 IP 报文的所有分片会经过同一个网关 Pod。

![](../static/vpc-eg-2.png)

BFD 检查每个网关副本是否还能转发流量。某个副本失效后，出网流量改走其余正常副本。这项检查不经过外部交换机，外部交换机或外部网关中断时，流量不会因此切走。

未开启 BFD 且没有可用副本时，默认 VPC 上已选中的流量仍从节点发出，外部看到节点 IP。自定义 VPC 没有这条退路。开启 BFD 后，如果没有可用副本，已选中的流量会被丢弃。

![](../static/vpc-eg-3.png)

## 使用要求

VPC Egress Gateway 与 VPC NAT Gateway 相同，都需要先在集群中 [部署 Multus-CNI](https://github.com/k8snetworkplumbingwg/multus-cni/blob/master/docs/quickstart.md){: target = "_blank" }。

> 使用 VPC Egress Gateway 无需配置任何 ConfigMap。

当 Kube-OVN 运行在[非主 CNI 模式](../start/non-primary-mode.md)下时，需要将内部子网配置为由 NetworkAttachmentDefinition 提供的 Kube-OVN 网络。内部子网的 provider 必须使用 `<nad-name>.<nad-namespace>.ovn` 格式，且引用的 NetworkAttachmentDefinition 必须已经存在。例如：

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: veg-internal
  namespace: default
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "kube-ovn",
      "server_socket": "/run/openvswitch/kube-ovn-daemon.sock",
      "provider": "veg-internal.default.ovn"
    }
---
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: veg-internal-subnet
spec:
  vpc: vpc1
  provider: veg-internal.default.ovn
  protocol: IPv4
  cidrBlock: 192.168.0.0/24
  gateway: 192.168.0.1
```

在 VPC Egress Gateway 中通过 `internalSubnet` 引用该子网。在此特殊场景中，Multus 会将内部 NetworkAttachmentDefinition 作为 Pod 的默认网络，因此网关 Pod 的内部租户网络接口为 `eth0`；`externalSubnet` 引用的外部 NetworkAttachmentDefinition 作为 `net1` 附加并提供默认路由。通用的主 CNI `eth0` 布局不适用于该网关 Pod。在此模式下请使用 `policies` 选择流量来源；启用非主 CNI 模式时不支持 `selectors`。如果 provider 格式无效或找不到 NetworkAttachmentDefinition，网关工作负载将无法完成 reconcile。

## 使用方法

### 创建 NetworkAttachmentDefinition

VPC Egress Gateway 使用多网卡来同时接入 VPC 及外部网络，因此需要先创建 NetworkAttachmentDefinition 用于连接外部网络。使用 `macvlan` 插件并由 Kube-OVN 提供 IPAM 的示例如下：

> `master`、`cidrBlock` 和 `gateway` 必须换成节点上真实存在、且不与 docker0 或其他网段重叠的外部二层网络。示例里的 `eth1` 和 `172.17.0.0/16` 不能直接照抄。

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: eth1
  namespace: default
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "macvlan",
      "master": "eth1",
      "mode": "bridge",
      "ipam": {
        "type": "kube-ovn",
        "server_socket": "/run/openvswitch/kube-ovn-daemon.sock",
        "provider": "eth1.default"
      }
    }'
---
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: macvlan1
spec:
  protocol: IPv4
  provider: eth1.default
  cidrBlock: 172.17.0.0/16
  gateway: 172.17.0.1
  excludeIps:
    - 172.17.0.0..172.17.0.10
```

> 您可使用任意 CNI 插件创建 NetworkAttachmentDefinition 使 VPC Egress Gateway 接入相应的网络中。

关于多网卡的具体使用方法，请参考 [多网卡管理](../advance/multi-nic.md)。

### 创建 VPC Egress Gateway

创建 VPC Egress Gateway 资源，示例如下：

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway1
  namespace: default
spec:
  vpc: ovn-cluster
  replicas: 1
  externalSubnet: macvlan1
  policies:
    - snat: true
      subnets:
        - ovn-default
```

上述资源会在 default 命名空间下为 VPC `ovn-cluster` 创建一个名为 gateway1 的单副本 VPC Egress Gateway。`ovn-default` 子网里的 Pod 访问外部网络时会经过 gateway1。因为 `snat` 为 true，外部看到的源地址是网关外部地址，流量从 `macvlan1` 发出。

对于上面的非主 CNI 示例，请显式指定内部子网，并使用策略而不是选择器创建网关：

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway-nonprimary
  namespace: default
spec:
  vpc: vpc1
  replicas: 1
  internalSubnet: veg-internal-subnet
  externalSubnet: macvlan1
  policies:
    - snat: true
      subnets:
        - veg-internal-subnet
```

创建完成后，查看 VPC Egress Gateway：

```shell
$ kubectl get veg gateway1
NAME       VPC           REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   AGE
gateway1   ovn-cluster   1          false         macvlan1          Completed   true    13s
```

查看更多信息：

```shell
kubectl get veg gateway1 -o wide
NAME       VPC           REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   INTERNAL IPS     EXTERNAL IPS      WORKING NODES         AGE
gateway1   ovn-cluster   1          false         macvlan1          Completed   true    ["10.16.0.12"]   ["172.17.0.11"]   ["kube-ovn-worker"]   82s
```

查看工作负载：

```shell
$ kubectl get deployment -l ovn.kubernetes.io/vpc-egress-gateway=gateway1
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
gateway1   1/1     1            1           4m40s

$ kubectl get pod -l ovn.kubernetes.io/vpc-egress-gateway=gateway1 -o wide
NAME                       READY   STATUS    RESTARTS   AGE     IP           NODE              NOMINATED NODE   READINESS GATES
gateway1-b9f8b4448-76lhm   1/1     Running   0          4m48s   10.16.0.12   kube-ovn-worker   <none>           <none>
```

查看 Pod 中的 IP、路由及 iptables 规则：

```shell
$ kubectl exec gateway1-b9f8b4448-76lhm -c gateway -- ip address show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: net1@if13: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 62:d8:71:90:7b:86 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 172.17.0.11/16 brd 172.17.255.255 scope global net1
       valid_lft forever preferred_lft forever
    inet6 fe80::60d8:71ff:fe90:7b86/64 scope link
       valid_lft forever preferred_lft forever
17: eth0@if18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1400 qdisc noqueue state UP group default
    link/ether 36:7c:6b:c7:82:6b brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 10.16.0.12/16 brd 10.16.255.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::347c:6bff:fec7:826b/64 scope link
       valid_lft forever preferred_lft forever

$ kubectl exec gateway1-b9f8b4448-76lhm -c gateway -- ip route show
default via 172.17.0.1 dev net1
10.16.0.0/16 dev eth0 proto kernel scope link src 10.16.0.12
172.17.0.0/16 dev net1 proto kernel scope link src 172.17.0.11

$ kubectl exec gateway1-b9f8b4448-76lhm -c gateway -- iptables -t nat -S
-P PREROUTING ACCEPT
-P INPUT ACCEPT
-P OUTPUT ACCEPT
-P POSTROUTING ACCEPT
-A PREROUTING -i eth0 -j MARK --set-xmark 0x4000/0x4000
-A POSTROUTING -j VEG-MASQUERADE
-A VEG-MASQUERADE -j MARK --set-xmark 0x0/0xffffffff
-A VEG-MASQUERADE -j MASQUERADE --random-fully
```

> SNAT 规则位于 `VEG-MASQUERADE` 链。`snat: false` 的源地址会在这条链之前插入 `RETURN`。`READY=true` 表示网关副本已经拿到地址并完成协调。

在 Gateway Pod 中抓包验证网络流量：

```shell
$ kubectl exec -ti gateway1-b9f8b4448-76lhm -c gateway -- bash
nobody@gateway1-b9f8b4448-76lhm:/kube-ovn$ tcpdump -i any -nnve icmp and host 172.17.0.1
tcpdump: data link type LINUX_SLL2
tcpdump: listening on any, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144 bytes
06:50:58.936528 eth0  In  ifindex 17 92:26:b8:9e:f2:1c ethertype IPv4 (0x0800), length 104: (tos 0x0, ttl 63, id 30481, offset 0, flags [DF], proto ICMP (1), length 84)
    10.16.0.9 > 172.17.0.1: ICMP echo request, id 37989, seq 0, length 64
06:50:58.936574 net1  Out ifindex 2 62:d8:71:90:7b:86 ethertype IPv4 (0x0800), length 104: (tos 0x0, ttl 62, id 30481, offset 0, flags [DF], proto ICMP (1), length 84)
    172.17.0.11 > 172.17.0.1: ICMP echo request, id 39449, seq 0, length 64
06:50:58.936613 net1  In  ifindex 2 02:42:39:79:7f:08 ethertype IPv4 (0x0800), length 104: (tos 0x0, ttl 64, id 26701, offset 0, flags [none], proto ICMP (1), length 84)
    172.17.0.1 > 172.17.0.11: ICMP echo reply, id 39449, seq 0, length 64
06:50:58.936621 eth0  Out ifindex 17 36:7c:6b:c7:82:6b ethertype IPv4 (0x0800), length 104: (tos 0x0, ttl 63, id 26701, offset 0, flags [none], proto ICMP (1), length 84)
    172.17.0.1 > 10.16.0.9: ICMP echo reply, id 37989, seq 0, length 64
```

OVN Logical Router 中会自动创建路由策略：

```shell
$ kubectl ko nbctl lr-policy-list ovn-cluster
Routing Policies
     31000                            ip4.dst == 10.16.0.0/16           allow
     31000                           ip4.dst == 100.64.0.0/16           allow
     30000                              ip4.dst == 172.18.0.2         reroute                100.64.0.3
     30000                              ip4.dst == 172.18.0.3         reroute                100.64.0.2
     30000                              ip4.dst == 172.18.0.4         reroute                100.64.0.4
     29100                        ip4.src == $VEG.<hash>.ipv4         reroute                10.16.0.12
     29000 ip4.src == $ovn.default.kube.ovn.control.plane_ip4         reroute                100.64.0.2
     29000       ip4.src == $ovn.default.kube.ovn.worker2_ip4         reroute                100.64.0.4
     29000        ip4.src == $ovn.default.kube.ovn.worker_ip4         reroute                100.64.0.3
```

> 这个示例里 `snat` 为 true，外部看到的源地址是 `status.externalIPs`。未选中的默认 VPC 流量仍从节点发出，外部看到节点 IP。

如果您需要开启多副本负载均衡，修改 `.spec.replicas` 即可，示例如下：

```shell
$ kubectl scale veg gateway1 --replicas=2
vpcegressgateway.kubeovn.io/gateway1 scaled

$ kubectl get veg gateway1
NAME       VPC           REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   AGE
gateway1   ovn-cluster   2          false         macvlan1          Completed   true    39m

$ kubectl get pod -l ovn.kubernetes.io/vpc-egress-gateway=gateway1 -o wide
NAME                       READY   STATUS    RESTARTS   AGE   IP           NODE               NOMINATED NODE   READINESS GATES
gateway1-b9f8b4448-76lhm   1/1     Running   0          40m   10.16.0.12   kube-ovn-worker    <none>           <none>
gateway1-b9f8b4448-zd4dl   1/1     Running   0          64s   10.16.0.13   kube-ovn-worker2   <none>           <none>

$ kubectl ko nbctl lr-policy-list ovn-cluster
Routing Policies
     31000                            ip4.dst == 10.16.0.0/16           allow
     31000                           ip4.dst == 100.64.0.0/16           allow
     30000                              ip4.dst == 172.18.0.2         reroute                100.64.0.3
     30000                              ip4.dst == 172.18.0.3         reroute                100.64.0.2
     30000                              ip4.dst == 172.18.0.4         reroute                100.64.0.4
     29100                        ip4.src == $VEG.<hash>.ipv4         reroute                10.16.0.12, 10.16.0.13
     29000 ip4.src == $ovn.default.kube.ovn.control.plane_ip4         reroute                100.64.0.2
     29000       ip4.src == $ovn.default.kube.ovn.worker2_ip4         reroute                100.64.0.4
     29000        ip4.src == $ovn.default.kube.ovn.worker_ip4         reroute                100.64.0.3
```

### 使用 PrimaryCNI 模式

在非主 CNI 部署中，如果节点之间没有共享的二层 Underlay，可以将外部网络模式设置为 `PrimaryCNI`。此模式需要 Kube-OVN v1.17 或更高版本，并且必须启用 [非主 CNI 模式](../start/non-primary-mode.md)（v1 chart 使用 `cni_conf.NON_PRIMARY_CNI=true`，v2 chart 使用 `cni.nonPrimaryCNI=true`）。它使用 Pod 主网卡 `eth0` 连接外部网络，并通过 Multus attachment 接入 VPC 内部的 Kube-OVN 网络。内部网络 attachment 需要使用 NetworkAttachmentDefinition 和对应的 Kube-OVN 子网；该 attachment 只用于 VPC 内部流量，不会替换主 CNI 网络。

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway-primary-cni
  namespace: default
spec:
  vpc: ovn-cluster
  replicas: 1
  externalNetworkMode: PrimaryCNI
  internalSubnet: gateway-internal
  policies:
    - subnets:
        - workload-subnet
      snat: true
```

PrimaryCNI 模式使用 Pod 主网卡连接外部网络。`status.internalIPs` 是 VPC 内把流量送到网关的地址，`status.externalIPs` 是网关外部网卡上的地址。开启 SNAT 时，外部看到 `status.externalIPs`。只有从内部网卡进入、再从主网卡发出的流量会经过这个网关。

当策略中的 `snat` 设置为 `false` 时，外部网络必须配置能够返回 VPC 网段的路由。PrimaryCNI 模式不支持 `externalSubnet`、`externalIPs`、`externalIPPool`、BGP、EVPN、selectors、bandwidth 和 observability 配置。未设置 `externalNetworkMode` 时仍使用默认的 `Attachment` 模式，该模式必须配置 `externalSubnet`。

### 指定 Egress Gateway IP 和部署节点

可以通过 `externalIPs` 和 `nodeSelector` 字段选择 Egress Gateway Pods 所使用的 Egress IP 和所部署的节点：

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway1
  namespace: default
spec:
  vpc: ovn-cluster
  replicas: 2
  externalSubnet: macvlan1
  policies:
    - snat: true
      subnets:
        - ovn-default
  externalIPs:
    - 172.17.0.10
    - 172.17.0.11
  nodeSelector:
    - matchLabels:
        kubernetes.io/hostname: kube-ovn-worker
```

> `podAntiAffinity` 默认是 `Required`。上面的选择器只允许一个节点，第二个副本会一直 Pending。多副本要么选择至少 `replicas` 个节点，要么把 `podAntiAffinity` 改为 `Preferred`。

除了直接填写 IP 地址外，也可以通过 `internalIPPool` 和
`externalIPPool` 引用命名的 `IPPool` 资源。IPPool 的子网必须分别与
`internalSubnet` 和 `externalSubnet` 匹配，且两个字段分别不能与
`internalIPs` 和 `externalIPs` 同时设置：

```yaml
spec:
  internalIPPool: veg-internal
  externalIPPool: veg-external
```

### 开启 BFD 高可用

BFD 高可用依赖 VPC 的 BFD LRP 功能，因此需要先修改 VPC 资源，开启 BFD Port。示例如下：

```yaml
apiVersion: kubeovn.io/v1
kind: Vpc
metadata:
  name: vpc1
spec:
  bfdPort:
    enabled: true
    ip: 10.255.255.255
---
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: subnet1
spec:
  vpc: vpc1
  protocol: IPv4
  cidrBlock: 192.168.0.0/24
```

开启 BFD Port 后，对应的 OVN LR 上会自动创建一个专用于 BFD 的 LRP：

```shell
$ kubectl ko nbctl show vpc1
router 0c1d1e8f-4c86-4d96-88b2-c4171c7ff824 (vpc1)
    port bfd@vpc1
        mac: "8e:51:4b:16:3c:90"
        networks: ["10.255.255.255"]
    port vpc1-subnet1
        mac: "de:c9:5c:38:7a:61"
        networks: ["192.168.0.1/24"]
```

完成后，将 VPC Egress Gateway 的 `.spec.bfd.enabled` 设置为 `true` 即可。示例如下：

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway2
  namespace: default
spec:
  vpc: vpc1
  replicas: 2
  internalSubnet: subnet1
  externalSubnet: macvlan1
  bfd:
    enabled: true
  policies:
    - snat: true
      ipBlocks:
        - 192.168.0.0/24
```

查看 VPC Egress Gateway 信息：

```shell
$ kubectl get veg gateway2 -o wide
NAME       VPC    REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   INTERNAL IPS                    EXTERNAL IPS                    WORKING NODES                            AGE
gateway2   vpc1   2          true          macvlan1          Completed   true    ["192.168.0.2","192.168.0.3"]   ["172.17.0.13","172.17.0.14"]   ["kube-ovn-worker","kube-ovn-worker2"]   58s

$ kubectl get pod -l ovn.kubernetes.io/vpc-egress-gateway=gateway2 -o wide
NAME                       READY   STATUS    RESTARTS   AGE     IP            NODE               NOMINATED NODE   READINESS GATES
gateway2-fcc6b8b87-8lgvx   1/1     Running   0          2m18s   192.168.0.3   kube-ovn-worker2   <none>           <none>
gateway2-fcc6b8b87-wmww6   1/1     Running   0          2m18s   192.168.0.2   kube-ovn-worker    <none>           <none>

$ kubectl ko nbctl lr-policy-list vpc1
Routing Policies
     29100                        ip4.src == $VEG.<hash>.ipv4         reroute                192.168.0.2, 192.168.0.3
     29090                        ip4.src == $VEG.<hash>.ipv4            drop

$ kubectl ko nbctl list bfd
_uuid               : 223ede10-9169-4c7d-9524-a546e24bfab5
detect_mult         : 3
dst_ip              : "192.168.0.2"
external_ids        : {af="4", vendor=kube-ovn, vpc-egress-gateway="default/gateway2"}
logical_port        : "bfd@vpc1"
min_rx              : 1000
min_tx              : 1000
options             : {}
status              : up

_uuid               : b050c75e-2462-470b-b89c-7bd38889b758
detect_mult         : 3
dst_ip              : "192.168.0.3"
external_ids        : {af="4", vendor=kube-ovn, vpc-egress-gateway="default/gateway2"}
logical_port        : "bfd@vpc1"
min_rx              : 1000
min_tx              : 1000
options             : {}
status              : up
```

进入 Pod 查看 BFD 连接：

```shell
$ kubectl exec gateway2-fcc6b8b87-8lgvx -c bfdd -- bfdd-control status
There are 1 sessions:
Session 1
 id=1 local=192.168.0.3 (p) remote=10.255.255.255 state=Up

$ kubectl exec gateway2-fcc6b8b87-wmww6 -c bfdd -- bfdd-control status
There are 1 sessions:
Session 1
 id=1 local=192.168.0.2 (p) remote=10.255.255.255 state=Up
```

### 配置参数

#### VPC BFD Port

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | 是 | `false` | 开启后，网关才能在副本失效时把流量切走。已有 Pod 网段和当前出口不变。 | `true` |
| `ip` | `string` | 否 | - | 探测使用的地址，不能和集群里已有地址冲突。支持 IPv6 及双栈。 | `169.255.255.255` / `fdff::1` / `169.255.255.255,fdff::1` |
| `nodeSelector` | `object` | 是 | - | 选择运行探测的节点。同一时间只有一个节点实际探测，其余节点待命。未填写时最多自动选择三个节点。 | - |
| `nodeSelector.matchLabels` | `dict/map` | 是 | - | 键值对形式的标签选择器。 | - |
| `nodeSelector.matchExpressions` | `object array` | 是 | - | 表达式形式的标签选择器。 | - |

#### VPC Egress Gateway

Spec：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vpc` | `string` | 是 | 默认 VPC 名称（ovn-cluster） | VPC 名称。 | `vpc1` |
| `replicas` | `integer/int32` | 是 | `1` | 副本数。 | `2` |
| `prefix` | `string` | 是 | - | 工作负载 Deployment 名称前缀。不可修改。 | `veg-` |
| `image` | `string` | 是 | - | 工作负载 Deployment 使用的镜像。 | `docker.io/kubeovn/kube-ovn:v1.14.0-debug` |
| `internalSubnet` | `string` | 是 | VPC 默认子网名称 | 网关 Pod 在 VPC 内使用的子网。未填写时使用该 VPC 的默认子网。 | `subnet1` |
| `externalSubnet` | `string` | 否 | - | 网关外部网卡所在的子网。`Attachment` 模式必填。开启 SNAT 时，外部看到的源地址从这里分配。 | `ext1` |
| `externalNetworkMode` | `string` | 是 | `Attachment` | 外部网络模式。`Attachment`（默认）使用 externalSubnet 指定的外部网络；`PrimaryCNI` 使用 Pod 主网络作为外部网络。创建后不可修改。PrimaryCNI 模式下不支持 externalIP/externalIPPool/BGP/EVPN/selectors/bandwidth/observability。仅在非主 CNI 模式下可用。 | `PrimaryCNI` |
| `internalIPs` | `string array` | 是 | - | 网关 Pod 在 VPC 内使用的地址，支持 IPv6 及双栈。数量不能少于副本数。建议准备 `<replicas> + 1` 个，避免副本重建时暂时没有可用地址。 | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `externalIPs` | `string array` | 是 | - | 网关外部网卡使用的地址，支持 IPv6 及双栈。`selectors` 选中的流量，以及 `snat` 为 true 的策略，出网后外部看到这些地址。`snat` 为 false 时，外部仍看到原来的 Pod 地址。数量不能少于副本数。建议准备 `<replicas> + 1` 个，避免副本重建时暂时没有可用地址。 | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `internalIPPool` | `string` | 是 | - | 用于分配内部地址的 `IPPool` 名称。IPPool 子网必须与 `internalSubnet` 匹配，且不能与 `internalIPs` 同时设置。 | `veg-internal` |
| `externalIPPool` | `string` | 是 | - | 用于分配外部地址的 `IPPool` 名称。IPPool 子网必须与 `externalSubnet` 匹配，且不能与 `externalIPs` 同时设置。 | `veg-external` |
| `bfd` | `object` | 是 | - | BFD 配置。 | - |
| `policies` | `object array` | 是 | - | 按子网或源地址范围选择要经过这个网关出网的流量。可以单独使用，也可以和 `selectors` 一起使用。二者至少配置一项。 | - |
| `selectors` | `object array` | 是 | - | 按命名空间和 Pod 标签选择要经过这个网关出网的 Pod。选中的 Pod 出网时，外部看到网关外部地址。一条选择器不写 `namespaceSelector` 和 `podSelector` 时，会选中该 VPC 中所有已分配地址、且不是主机网络的 Pod。不配置 `selectors` 时，不会按 Pod 标签选中任何 Pod。可以单独使用。 | - |
| `nodeSelector` | `object array` | 是 | - | 工作负载的节点选择器，工作负载（Deployment/Pod）将运行在被选择的节点上。 | - |
| `trafficPolicy` | `string` | 是 | `Cluster` | `Cluster` 把选中流量分到所有正常副本。`Local` 优先发给 Pod 所在节点上的副本，该副本不可用时再发给其他副本。`Local` 只对默认 VPC 生效。 | `Local` |
| `podAntiAffinity` | `string` | 是 | `Required` | Pod 反亲和模式。`Required`（默认）将副本分散到不同节点，确保节点级高可用；`Preferred` 允许副本共存但节点级高可用性降低。从 `Preferred` 改为 `Required` 仅在 Pod 重建后生效。 | `Preferred` |
| `priorityClassName` | `string` | 是 | - | 工作负载 Pod 的 PriorityClass 名称。不指定时使用集群默认 Pod 优先级。 | `high-priority` |
| `bandwidth` | `object` | 是 | - | 每个网关副本的入向和出向带宽限制。 | - |
| `bandwidth.ingress` | `integer 或 string` | 是 | - | 从外部网络回到这个网关的流量上限。 | `1024` / `1Gi` |
| `bandwidth.egress` | `integer 或 string` | 是 | - | 从这个网关发往外部网络的流量上限。 | `1024` / `1Gi` |

##### 带宽限制

整数或纯数字字符串表示整数 Mbps 值。带有 `M`、`Mi`、`G` 或 `Gi` 后缀的 quantity 字符串表示 bit/s，并向上取整为整数 Mbps。例如，`100M`、`100Mi`、`1G` 和 `1Gi` 分别转换为 100、105、1000 和 1074 Mbps。

带宽值必须为非负数，且不得超过 9223372036854 Mbps。空字符串、其它单位后缀、指数格式、负数、首尾含空白的值，以及没有单位后缀的小数均会被拒绝。省略 `ingress` 或 `egress` 表示对应方向不限速；空字符串不等同于省略字段。

```yaml
spec:
  bandwidth:
    ingress: 1024
    egress: 1Gi
```

!!! warning "升级与降级兼容性"

    升级后，0 到 9223372036854 范围内的现有整数值仍保持原有 Mbps 语义。在所有 Kube-OVN 组件完成升级，并确认 `vpc-egress-gateways.kubeovn.io` CRD 的两个带宽字段均包含 `x-kubernetes-int-or-string: true` 之前，请继续使用整数值。

    Helm 不会更新 Chart 的 `crds/` 目录中的 CRD。使用 `kube-ovn-v2` Chart 升级时，请将 `KUBE_OVN_VERSION` 设置为待安装的准确 Kube-OVN 版本标签，并在使用字符串值之前显式应用匹配的 CRD bundle：

    ```shell
    kubectl apply -f "https://raw.githubusercontent.com/kubeovn/kube-ovn/${KUBE_OVN_VERSION}/charts/kube-ovn-v2/crds/kube-ovn-crd.yaml"
    ```

    降级到仅接受整数带宽字段的版本前，请将所有纯数字字符串或 quantity 字符串转换回对应的整数 Mbps 值。

BFD 配置：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | 是 | `false` | 开启后，失效副本上的流量会切到其余副本。检测时间约为 `(multiplier + 1) * max(minRX, minTX)`。使用前先在 VPC 上开启 `bfdPort`。这项检查只看网关副本。 | `true` |
| `minRX` | `integer/int32` | 是 | `1000` | BFD minRX 值（ms）。 | `500` |
| `minTX` | `integer/int32` | 是 | `1000` | BFD minTX 值（ms）。 | `500` |
| `multiplier` | `integer/int32` | 是 | `3` | BFD multiplier 值。 | `1` |

Egress 策略：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `snat` | `boolean` | 是 | `false` | 外部是否看到网关外部地址。为 true 时看到网关外部地址；为 false 时仍看到原来的 Pod 地址，外部网络需要能把回包送到该地址。 | `true` |
| `ipBlocks` | `string array` | 是 | - | 要经过这个网关访问外部网络的源地址范围。`snat` 为 true 时，外部看到网关外部地址；为 false 时，外部仍看到原来的 Pod 地址。 | `192.168.0.0/24` |
| `subnets` | `string array` | 是 | - | 要经过这个网关访问外部网络的子网名称。效果与把该子网当前网段写入 `ipBlocks` 相同。外部看到的地址由同一条策略的 `snat` 决定。子网不存在或未就绪时，网关不会就绪。 | `subnet1` |

Selectors：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `namespaceSelector` | `object` | 是 | - | Namespace 选择器。空值时将匹配所有 Namespace。 | - |
| `namespaceSelector.matchLabels` | `dict/map` | 是 | - | 键值对形式的标签选择器。 | - |
| `namespaceSelector.matchExpressions` | `object array` | 是 | - | 表达式形式的标签选择器。 | - |
| `podSelector` | `object` | 是 | - | Pod 选择器。空值时将匹配所有 Pod。 | - |
| `podSelector.matchLabels` | `dict/map` | 是 | - | 键值对形式的标签选择器。 | - |
| `podSelector.matchExpressions` | `object array` | 是 | - | 表达式形式的标签选择器。 | - |

节点选择器：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `matchLabels` | `dict/map` | 是 | - | 键值对形式的标签选择器。 | - |
| `matchExpressions` | `object array` | 是 | - | 表达式形式的标签选择器。 | - |
| `matchFields` | `object array` | 是 | - | 表达式形式的字段选择器。 | - |

Status：

| 字段 | 类型 | 说明 | 示例 |
| :--- | :--- | :--- | :--- |
| `ready` | `boolean` | 网关副本已拿到地址并完成协调。业务流量是否经过网关，要看选中流量的外部源地址：开启 SNAT 时应等于 `externalIPs`，未开启 SNAT 时仍是原来的 Pod 地址。 | `true` |
| `phase` | `string` | Gateway 处理阶段。 | `Pending` / `Processing` / `Completed` |
| `internalIPs` | `string array` | 网关 Pod 在 VPC 内的地址。选中的出网流量会送到这些地址。 | - |
| `externalIPs` | `string array` | 网关外部网卡上的地址。开启 SNAT 时，外部看到这些地址。 | - |
| `workload` | `object` | 工作负载信息。 | - |
| `workload.apiVersion` | `string` | 工作负载 API 版本。 | `apps/v1` |
| `workload.kind` | `string` | 工作负载类型。 | `Deployment` |
| `workload.name` | `string` | 工作负载名称。 | `gateway1` |
| `workload.nodes` | `string array` | 工作负载所在的节点名称。 | - |
| `conditions` | `object array` | - | - |
