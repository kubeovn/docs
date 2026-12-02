# VPC Egress Gateway

!!! note

    自定义 VPC 下的子网不支持默认 VPC 下的分布式网关和集中式网关。

    目前自定义 VPC 支持三种和外网互通的方案：VPC NAT 网关，OVN 网关和 Egress Gateway。其中 VPC NAT 网关为 Kube-OVN 最早支持的出网方式，为每个 VPC NAT 网关创建一个多网卡 Pod，一个网卡接入自定义 VPC 网络，另一个网卡通过 Macvlan 接入底层物理网络，通过 Pod 内的 iptables 实现各类出网和入网操作。该方式目前支持最多的功能，被使用的时间也最长，但也存在单点故障和使用复杂的缺点。

    OVN 网关使用了 OVN 内部原生支持的各类 NAT 能力实现出网和入网，可通过硬件加速提升性能，通过 OVN 内置的 BFD 实现故障切换，由于暴露的是 OVN 原生的概念，需要用户对 OVN 的使用较为熟悉。

    Egress Gateway 是针对 VPC NAT 网关的单点问题的改进，实现了水平扩展和故障快速切换，但是目前只实现了出网能力，没有入网能力。

VPC Egress Gateway 用于控制 VPC（包括默认 VPC）内 Pod 使用一组固定地址访问外部网络，并具有以下特点：

- 通过 ECMP 实现 Active-Active 高可用，可实现吞吐量横向扩展
- 通过 BFD 探测网关副本到 VPC BFD Port 的连通性，并在副本失效后切换。BFD 不探测外部交换机或外部网关。检测时间约为 `(multiplier + 1) * max(minRX, minTX)`；默认 1000/1000/3 约 4 秒，不是小于 1 秒
- 支持 IPv6 及双栈
- 可通过 Namespace 选择器和 Pod 选择器实现细粒度路由控制
- 可通过 Node 选择器，实现 Egress Gateway 灵活调度

VPC Egress Gateway 还支持通过 BGP 和 EVPN/VXLAN 与外部网络建立动态路由，详情请参考 [Egress Gateway BGP/EVPN 支持](./vpc-egress-gateway-bgp-evpn.md)。

如需使用网卡指标、conntrack NAT 指标和 JSON 流日志，请参考 [VPC Egress Gateway 可观测性](./vpc-egress-gateway-observability.md)。

同时 VPC Egress Gateway 具有如下限制：

- 外部网卡通过 Macvlan 接入物理网络。该网络必须允许自定义 MAC，且不能与节点已有地址冲突。不要据此把集群默认子网改成 Underlay；出口网关只匹配进入该 VPC 逻辑路由器的源地址
- Gateway 多实例模式下需要占用多个 Egress IP
- 目前只支持 SNAT，不支持 EIP 和 DNAT
- 目前不支持记录源地址转换关系

## 实现原理

每个 Egress Gateway 由多个多网卡的 Pod 组成，每个 Pod 两块网卡，一个网卡加入虚拟网络用于和 VPC 内地址通信，另一个网卡通过 Macvlan 接入底层物理网络，用于和外部网络通信。虚拟网络流量最终在 Egress Gateway 实例内通过 NAT 访问外部网络。

![](../static/vpc-eg-1.png)

每个 Egress Gateway 实例会将自己的地址注册到 OVN 路由表内，当 VPC 内 Pod 需要访问外部网络时，OVN 会使用源地址哈希将流量转发到多个 Egress Gateway 实例地址，从而实现负载均衡，随着 Egress Gateway 实例数量的增加，吞吐量也可以实现横向扩展。

![](../static/vpc-eg-2.png)

OVN 通过 BFD 协议探测网关副本的内部地址到 VPC BFD Port 的连通性。某个副本失效后，OVN 会把对应下一跳标为不可用。这条会话不经过外部交换机，因此外部网关或交换机中断不会让副本变为 Down。

未开启 BFD 且没有可用下一跳时，不会安装 drop 策略。默认 VPC 上未命中的流量仍走优先级 29000 的节点分布式网关，源地址是节点 IP。自定义 VPC 没有这条退路。开启 BFD 后，如果没有可用副本，匹配流量会被优先级 29090 的策略丢弃。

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

上述资源会在 default 命名空间下为 VPC `ovn-cluster` 创建一个名为 gateway1 的单副本 VPC Egress Gateway，`ovn-cluster` 下 `ovn-default` 子网（10.16.0.0/16）下的所有 Pod 将通过 `macvlan1` 子网以 SNAT 的方式访问外部网络。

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

> 不要再查找 `-s 10.16.0.0/16 -j MASQUERADE`。当前实现把 SNAT 放在 `VEG-MASQUERADE` 链中。`snat: false` 的源地址会在这条链之前插入 `RETURN`。`READY=true` 只表示网关副本已经拿到地址并完成协调，不表示外部网络已经接受该源地址。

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
     29100                  ip4.src == $VEG.<hash>.ipv4         reroute                10.16.0.12
     29000 ip4.src == $ovn.default.kube.ovn.control.plane_ip4         reroute                100.64.0.2
     29000       ip4.src == $ovn.default.kube.ovn.worker2_ip4         reroute                100.64.0.4
     29000        ip4.src == $ovn.default.kube.ovn.worker_ip4         reroute                100.64.0.3
```

> 地址集名称由网关命名空间和名称生成，上面的 `$VEG.<hash>.ipv4` 只表示形式。生效标准是：优先级 29100 策略的下一跳等于 `status.internalIPs`，业务 Pod 出网时外部网卡上的源地址等于 `status.externalIPs`。优先级 29000 仍是默认 VPC 未命中流量的节点出口。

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
     29100                  ip4.src == $VEG.<hash>.ipv4         reroute                10.16.0.12, 10.16.0.13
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

PrimaryCNI 模式会保留主 CNI 的默认路由以及已有的 NAT 和 raw 表规则。OVN 使用内部 attachment 的 IP 作为重定向下一跳，并将其写入 `status.internalIPs`；主 CNI Pod IP 用作外部地址，并写入 `status.externalIPs`。IPv4 SNAT 或 IPv6 NAT66 只作用于从内部 attachment 进入、经 `eth0` 发出的流量。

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
     29100                  ip4.src == $VEG.<hash>.ipv4         reroute                192.168.0.2, 192.168.0.3
     29090                  ip4.src == $VEG.<hash>.ipv4            drop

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
| `enabled` | `boolean` | 是 | `false` | 是否开启 BFD Port。 | `true` |
| `ip` | `string` | 否 | - | BFD Port 使用的 IP 地址，不可与其它地址冲突。支持 IPv6 及双栈。 | `169.255.255.255` / `fdff::1` / `169.255.255.255,fdff::1` |
| `nodeSelector` | `object` | 是 | - | 用于选择承载 BFD Port 工作节点的标签选择器。BFD Port 会绑定一个由选择出来的节点组成的 OVN HA Chassis Group，并以 Active/Backup 的模式工作在 Active 节点上。如果未指定 nodeSelector，Kube-OVN 会自动选择至多三个节点。您可以通过 `kubectl ko nbctl list ha_chassis_group` 查看当前所有的 OVN HA Chassis Group 资源。 | - |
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
| `externalNetworkMode` | `string` | 是 | `Attachment` | 外部网络模式。`Attachment` 使用 `externalSubnet` 提供外部网络；`PrimaryCNI` 使用 Pod 主 CNI 网卡 `eth0`，并通过 Multus attachment 接入内部 Kube-OVN 网络。 | `PrimaryCNI` |
| `internalSubnet` | `string` | 是 | VPC 默认子网名称 | 接入 VPC 网络的子网名称。 | `subnet1` |
| `externalSubnet` | `string` | 否 | - | 接入外部网络的子网名称。 | `ext1` |
| `externalNetworkMode` | `string` | 是 | `Attachment` | 外部网络模式。`Attachment`（默认）使用 externalSubnet 指定的外部网络；`PrimaryCNI` 使用 Pod 主网络作为外部网络。创建后不可修改。PrimaryCNI 模式下不支持 externalIP/externalIPPool/BGP/EVPN/selectors/bandwidth/observability。仅在非主 CNI 模式下可用。 | `PrimaryCNI` |
| `internalIPs` | `string array` | 是 | - | 接入 VPC 网络使用的 IP 地址，支持 IPv6 及双栈。指定的 IP 数量不得小于副本数。建议将数量设置为 `<replicas> + 1` 以避免某些极端情况下 Pod 无法正常创建的问题。 | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `externalIPs` | `string array` | 是 | - | 接入外部网络使用的 IP 地址，支持 IPv6 及双栈。指定的 IP 数量不得小于副本数。建议将数量设置为 `<replicas> + 1` 以避免某些极端情况下 Pod 无法正常创建的问题。 | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `internalIPPool` | `string` | 是 | - | 用于分配内部地址的 `IPPool` 名称。IPPool 子网必须与 `internalSubnet` 匹配，且不能与 `internalIPs` 同时设置。 | `veg-internal` |
| `externalIPPool` | `string` | 是 | - | 用于分配外部地址的 `IPPool` 名称。IPPool 子网必须与 `externalSubnet` 匹配，且不能与 `externalIPs` 同时设置。 | `veg-external` |
| `bfd` | `object` | 是 | - | BFD 配置。 | - |
| `policies` | `object array` | 是 | - | Egress 策略。可单独使用，也可与 `selectors` 同时配置。二者至少配置一项。 | - |
| `selectors` | `object array` | 是 | - | 通过 Namespace Selector 以及 Pod Selector 选择流量来源。匹配到的 Pod 会做 SNAT/MASQUERADE。可单独使用。不要写入空 selector；空 selector 会选中该 VPC 中所有已分配地址的 Pod 并强制 SNAT。 | - |
| `nodeSelector` | `object array` | 是 | - | 工作负载的节点选择器，工作负载（Deployment/Pod）将运行在被选择的节点上。 | - |
| `trafficPolicy` | `string` | 是 | `Cluster` | 可选值：`Cluster`/`Local`。`Local` 不依赖 BFD，且只对默认 VPC 中能匹配节点本地端口组的源地址生效。自定义 VPC 的 Pod 仍走集群级策略。设置为 `Local` 时，匹配流量优先导向同节点上的实例；该实例故障后再导向其他实例。 | `Local` |
| `podAntiAffinity` | `string` | 是 | `Required` | Pod 反亲和模式。`Required`（默认）将副本分散到不同节点，确保节点级高可用；`Preferred` 允许副本共存但节点级高可用性降低。从 `Preferred` 改为 `Required` 仅在 Pod 重建后生效。 | `Preferred` |
| `priorityClassName` | `string` | 是 | - | 工作负载 Pod 的 PriorityClass 名称。不指定时使用集群默认 Pod 优先级。 | `high-priority` |
| `bandwidth` | `object` | 是 | - | 每个网关副本的入向和出向带宽限制。 | - |
| `bandwidth.ingress` | `integer 或 string` | 是 | - | 从外部网络进入 VPC 的流量限制。 | `1024` / `1Gi` |
| `bandwidth.egress` | `integer 或 string` | 是 | - | 从 VPC 发往外部网络的流量限制。 | `1024` / `1Gi` |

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
| `enabled` | `boolean` | 是 | `false` | 是否开启 BFD。 | `true` |
| `minRX` | `integer/int32` | 是 | `1000` | BFD minRX 值（ms）。 | `500` |
| `minTX` | `integer/int32` | 是 | `1000` | BFD minTX 值（ms）。 | `500` |
| `multiplier` | `integer/int32` | 是 | `3` | BFD multiplier 值。 | `1` |

Egress 策略：

| 字段 | 类型 | 可选 | 默认值 | 说明 | 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `snat` | `boolean` | 是 | `false` | 是否对匹配的源地址做 SNAT/MASQUERADE。默认 `false` 时，外网必须能把该源网段路由回来，否则 `READY` 仍可为 `true` 但回程失败。 | `true` |
| `ipBlocks` | `string array` | 是 | - | 进入该 VPC 逻辑路由器的源 CIDR，不是访问目标。填成外网目标网段不会命中，`READY` 仍可为 `true`。未进入该逻辑路由器的流量，例如 Pod 从 Underlay 网卡直接发出，也不会命中。 | `192.168.0.0/24` |
| `subnets` | `string array` | 是 | - | 作为流量来源的 VPC 子网名称。控制器使用子网 CIDR 匹配进入该 VPC 逻辑路由器的源地址，不是按子网名称过滤 Pod。 | `subnet1` |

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
| `ready` | `boolean` | Gateway 是否就绪。 | `true` |
| `phase` | `string` | Gateway 处理阶段。 | `Pending` / `Processing` / `Completed` |
| `internalIPs` | `string array` | 接入 VPC 网络使用的 IP 地址。 | - |
| `externalIPs` | `string array` | 接入外部网络使用的 IP 地址。 | - |
| `workload` | `object` | 工作负载信息。 | - |
| `workload.apiVersion` | `string` | 工作负载 API 版本。 | `apps/v1` |
| `workload.kind` | `string` | 工作负载类型。 | `Deployment` |
| `workload.name` | `string` | 工作负载名称。 | `gateway1` |
| `workload.nodes` | `string array` | 工作负载所在的节点名称。 | - |
| `conditions` | `object array` | - | - |
