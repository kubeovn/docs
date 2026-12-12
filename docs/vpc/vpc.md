# VPC 使用

Kube-OVN 支持多租户隔离级别的 VPC 网络。不同 VPC 网络相互独立，可以分别配置 Subnet 网段，
路由策略，安全策略、出网网关，EIP 等配置。

> VPC 主要用于有多租户网络强隔离的场景，部分 Kubernetes 网络功能在多租户网络下存在冲突。
> 例如节点和 Pod 互访，NodePort 功能，基于网络访问的健康检查和 DNS 能力在多租户网络场景暂不支持。
> 为了方便常见 Kubernetes 的使用场景，Kube-OVN 默认 VPC 做了特殊设计，该 VPC 下的 Subnet
> 可以满足 Kubernetes 规范。用户自定义 VPC 支持本文档介绍的静态路由，EIP 和 NAT 网关等功能。
> 常见隔离需求可通过默认 VPC 下的网络策略和子网 ACL 实现，在使用自定义 VPC 前请明确是否需要
> VPC 级别的隔离，并了解自定义 VPC 下的限制。
> 在 Underlay 网络下，物理交换机负责数据面转发，VPC 无法对 Underlay 子网进行隔离。

![](../static/network-topology.png)

## 实现原理

在 Kube-OVN 中，每个 VPC 会映射到 OVN 中的一个[逻辑路由器](https://man7.org/linux/man-pages/man5/ovn-nb.5.html#Logical_Router_TABLE){: target="_blank" }。多个逻辑路由器之间是相互独立的网络单元，每个逻辑路由器下可以关联各自的[逻辑交换机](https://man7.org/linux/man-pages/man5/ovn-nb.5.html#Logical_Switch_TABLE){: target="_blank" }，进而有独立的网络端口和 IP 地址空间。不同 VPC 下的流量在经过隧道时 OVN 会通过不同的 Datapath ID 进行区分和隔离，并通过 Datapath ID 进行转发，从而可以做到 IP 地址空间相互隔离，不同 VPC 下可以使用相同的 IP 地址而不会冲突。隧道封装格式请参考[OVN Architecture Design Decisions](https://man7.org/linux/man-pages/man7/ovn-architecture.7.html#DESIGN_DECISIONS){: target="_blank" }。

## 创建自定义 VPC

创建两个 VPC：

```yaml
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test-vpc-1
spec:
  namespaces:
  - ns1
---
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test-vpc-2
spec:
  namespaces:
  - ns2
```

- `namespaces` 可以限定只有哪些 Namespace 可以使用当前 VPC，若为空则不限定。

创建两个子网，分属两个不同的 VPC 并有相同的 CIDR:

```yaml
kind: Subnet
apiVersion: kubeovn.io/v1
metadata:
  name: net1
spec:
  vpc: test-vpc-1
  cidrBlock: 10.0.1.0/24
  protocol: IPv4
  namespaces:
    - ns1
---
kind: Subnet
apiVersion: kubeovn.io/v1
metadata:
  name: net2
spec:
  vpc: test-vpc-2
  cidrBlock: 10.0.1.0/24
  protocol: IPv4
  namespaces:
    - ns2
```

分别在两个 Namespace 下创建 Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  namespace: ns1
  name: vpc1-pod
spec:
  containers:
    - name: vpc1-pod
      image: docker.io/library/nginx:alpine
---
apiVersion: v1
kind: Pod
metadata:
  namespace: ns2
  name: vpc2-pod
spec:
  containers:
    - name: vpc2-pod
      image: docker.io/library/nginx:alpine
```

运行成功后可观察两个 Pod 地址属于同一个 CIDR，但由于运行在不同的租户 VPC，两个 Pod 无法相互访问。

## 创建 VPC 网关

VPC 内容器访问外部网络需要通过 VPC 网关，VPC 网关可以打通物理网络和租户网络，并提供
浮动 IP，SNAT 和 DNAT 功能。

VPC 网关功能依赖 Multus-CNI 的多网卡功能，安装请参考 [multus-cni](https://github.com/k8snetworkplumbingwg/multus-cni/blob/master/docs/quickstart.md){: target = "_blank" }。

!!! note

    自定义 VPC 下的子网不支持默认 VPC 下的分布式网关和集中式网关。

    目前自定义 VPC 支持三种和外网互通的方案：VPC NAT 网关、OVN 网关和 Egress Gateway。VPC NAT 网关为每个网关创建一个多网卡 Pod。一个网卡接入自定义 VPC，另一个网卡接入附加网络，Pod 内的 iptables 负责出网和入网。附加网络由 NetworkAttachmentDefinition 和对应子网决定。默认是单副本。`replicas` 大于 1 并开启 BFD 后，失效副本上的流量会切到其余副本。该方式支持的功能最多，使用时间也最长，配置也更复杂。

    OVN 网关使用了 OVN 内部原生支持的各类 NAT 能力实现出网和入网，可通过硬件加速提升性能，通过 OVN 内置的 BFD 实现故障切换，由于暴露的是 OVN 原生的概念，需要用户对 OVN 的使用较为熟悉。

    Egress Gateway 支持多副本同时转发和故障切换，目前只做出网，不做入网。

### 配置外部网络

```yaml
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: ovn-vpc-external-network
spec:
  protocol: IPv4
  provider: ovn-vpc-external-network.kube-system
  cidrBlock: 192.168.0.0/24
  gateway: 192.168.0.1  # IP address of the physical gateway
  excludeIps:
  - 192.168.0.1..192.168.0.10
---
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: ovn-vpc-external-network
  namespace: kube-system
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "macvlan",
      "master": "eth1",
      "mode": "bridge",
      "ipam": {
        "type": "kube-ovn",
        "server_socket": "/run/openvswitch/kube-ovn-daemon.sock",
        "provider": "ovn-vpc-external-network.kube-system"
      }
    }'

你也可以通过不指定 `ipam` 字段，来避免 VPC 网关的 net1 网卡从 Kube-OVN 获取 IP 地址：
---
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: ovn-vpc-external-network
  namespace: kube-system
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "macvlan",
      "master": "eth1",
      "mode": "bridge"
    }'
```

!!! warning

    当前实现中，`noDefaultEIP: true` 时外部 NAD 必须不配置 `ipam` 字段。该模式下不要配置 `ipam.type: kube-ovn`：控制器会将外部网卡标记为已分配但不写入 IP 地址，而 Kube-OVN IPAM 会持续等待该地址，导致 VPC 网关 Pod 一直处于 `ContainerCreating`。如果需要由 Kube-OVN IPAM 为 `net1` 分配地址，请将 `noDefaultEIP` 保持为 `false`。

- 该 Subnet 用来管理可用的外部地址，网段内的地址会分配给 VPC 网关，请和网络管理员沟通给出可用的外部网段。
- VPC 网关通过 NetworkAttachmentDefinition 和对应子网接入外部网络。下面示例使用 Macvlan，`master` 为对应物理网卡名。也可以使用其他能让外部访问网关地址的 CNI 插件。
- `name` 外部网络名称。

在 Macvlan 模式下，附属网卡会将数据包直接通过该节点网卡对外发送，L2/L3 层面的转发能力需要依赖底层网络设备。
需要预先在底层网络设备配置对应的网关、Vlan 和安全策略等配置。

1. 对于 OpenStack 的 VM 环境，需要将对应网络端口的 `PortSecurity` 关闭。
2. 对于 VMware 的 vSwitch 网络，需要将 `MAC Address Changes`, `Forged Transmits` 和 `Promiscuous Mode Operation` 设置为 `allow`。
3. 对于 Hyper-V 虚拟化，需要开启虚拟机网卡高级功能中的 `MAC Address Spoofing`。
4. 公有云，例如 AWS、GCE、阿里云等由于不支持用户自定义 Mac 无法支持 Macvlan 模式网络。
5. 由于 Macvlan 本身的限制，Macvlan 子接口无法访问父接口地址，也就意味着无法在 VpcNATGateway Pod 所在的宿主机上通过网络访问该 Pod。
6. 如果物理网卡对应交换机接口为 Trunk 模式，需要在该网卡上创建子接口再提供给 Macvlan 使用。

### 开启 VPC 网关功能

VPC 网关功能需要通过 `kube-system` 命名空间下的 `ovn-vpc-nat-gw-config` 配置开启。同时，`ovn-vpc-nat-config` ConfigMap 中可以配置 `image`（网关 Pod 所使用的镜像）、`imagePullSecret`（私有镜像仓库凭据）以及 `nodeSelector`（注意：此 `nodeSelector` 仅用于 `LoadBalancer` 类型 Service 的 lb-svc 部署，VpcNATGateway Pod 的调度由 `VpcNatGateway.spec.selector` 字段决定）。如果网关镜像位于私有仓库，需要先在 NAT 网关 workload 所在的命名空间创建 Docker registry Secret，再在该 ConfigMap 中填写 Secret 名称。默认 workload 命名空间为 `kube-system`；如果设置了 `spec.namespace`，则需要使用对应的命名空间：

```yaml
---
kind: ConfigMap
apiVersion: v1
metadata:
  name: ovn-vpc-nat-config
  namespace: kube-system
data:
  image: 'docker.io/kubeovn/vpc-nat-gateway:{{ variables.version }}'
  imagePullSecret: vpc-nat-registry
  nodeSelector: |
    kubernetes.io/hostname: kube-ovn-control-plane
---
kind: ConfigMap
apiVersion: v1
metadata:
  name: ovn-vpc-nat-gw-config
  namespace: kube-system
data:
  enable-vpc-nat-gw: 'true'
```

- `image`: 网关 Pod 所使用的镜像。
- `imagePullSecret`：可选的 Docker registry Secret 名称。Secret 必须已存在于 NAT 网关 workload 所在的命名空间，网关 StatefulSet/Deployment 会将其用于拉取私有镜像。
- `enable-vpc-nat-gw`：控制是否启用 VPC 网关功能。

例如，使用私有仓库时可以执行以下命令创建凭据（请替换为实际仓库信息）：

```bash
kubectl create secret docker-registry vpc-nat-registry \
  --namespace kube-system \
  --docker-server=registry.example.com \
  --docker-username='<username>' \
  --docker-password='<password>'
```

### 创建 VPC 网关

```yaml
kind: VpcNatGateway
apiVersion: kubeovn.io/v1
metadata:
  name: gw1
spec:
  vpc: test-vpc-1
  subnet: net1
  lanIp: 10.0.1.254
  selector:
    - "kubernetes.io/hostname: kube-ovn-worker"
    - "kubernetes.io/os: linux"
  externalSubnets:
    - ovn-vpc-external-network
  noDefaultEIP: false
```

- `vpc`：该 VpcNatGateway 所属的 VPC。
- `subnet`：为 VPC 内某个 Subnet 名，VPC 网关 Pod 会在该子网下用 `lanIp` 来连接租户网络。
- `namespace`：可选，VPC 网关工作负载（Deployment 或 StatefulSet）及其 Pod 所在的 Namespace。未设置时使用 kube-ovn-controller 所在的 Namespace（通常为 `kube-system`）。`VpcNatGateway` 创建后该字段不可修改。`VpcNatGateway` 本身是集群级资源，因此该字段位于 `spec` 而不是 `metadata.namespace`。
- `lanIp`：`subnet` 内某个未被使用的 IP，VPC 网关 Pod 最终会使用该 IP。当 VPC 配置路由需要指向当前 VpcNatGateway 时 `nextHopIP` 需要设置为这个 `lanIp`。
- `selector`：VpcNatGateway Pod 的节点选择器，格式和 Kubernetes 中的 NodeSelector 格式相同。
- `externalSubnets`：VPC 网关使用的外部网络，如果不配置则默认使用 `ovn-vpc-external-network`，当前版本只支持配置一个外部网络。
- `noDefaultEIP`：VPC 网关的附属网卡是否绑定默认 EIP，默认为 `false` 兼容 v1.15 前行为模式，在非 BGP 网关模式下推荐设置为 `true` 来节省 Underlay 地址。

其他可配参数：

- `tolerations`：为 VPC 网关配置容忍度，具体配置参考 [污点和容忍度](https://kubernetes.io/zh-cn/docs/concepts/scheduling-eviction/taint-and-toleration/)。
- `affinity`：为 VPC 网关 Pod 或节点配置亲和性，具体设置参考 [亲和性与反亲和性](https://kubernetes.io/zh-cn/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity)。

需要将 VPC 网关 Pod 放入自定义 Namespace 时，在 `spec.namespace` 中指定已存在的 Namespace：

```yaml
kind: VpcNatGateway
apiVersion: kubeovn.io/v1
metadata:
  name: gw1
spec:
  namespace: tenant-network
  vpc: test-vpc-1
  subnet: net1
  externalSubnets:
    - ovn-vpc-external-network
```

在使用 VPC-NAT-GW 时需要注意：

1. nat gw pod 创建之后，net1 arp 是关闭的，ping 不通物理网关，创建 eip 后会自动打开 arp，可以 ping 通。

### 动态 LAN IP 与高可用

`spec.lanIp` 可以留空。单副本模式（`replicas` 为 1 或未设置）下，controller 会从子网动态分配 LAN IP，将实际地址写回 `spec.lanIp`；写回后该字段不可变。单副本模式使用 StatefulSet。

当 `spec.replicas` 大于 1 时，网关使用 Deployment 运行高可用副本，每个 Pod 动态分配自己的 LAN IP，此时 `spec.lanIp` 不用于固定地址。controller 会在副本替换后重新指向 OVN 策略路由和 BFD 会话。`status.lanIp` 记录实际观察到的地址：单副本为单个地址，高可用模式为按排序排列、逗号分隔的地址列表；`status.replicas` 反映配置的 `spec.replicas` 值，`status.ready` 单独表示网关 workload 是否就绪。未设置 `spec.replicas` 时 workload 实际使用 1 个副本，但 `status.replicas` 可能仍为 0。

下面的配置启用两个高可用副本并让每个副本自动分配 LAN IP：

```yaml
spec:
  replicas: 2
  # lanIp 留空，由 controller 为每个副本动态分配
```

### BFD 健康检测与故障切换

VPC NAT 网关支持通过 BFD（Bidirectional Forwarding Detection）实现快速故障检测和自动切换。同时需要 VPC 的 `spec.enableBfd` 为 `true`，并开启 `spec.bfdPort`。

```yaml
spec:
  vpc: test-vpc-1
  subnet: net1
  replicas: 2
  bfd:
    enabled: true
    minRX: 500
    minTX: 500
    multiplier: 3
```

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `bfd.enabled` | boolean | false | 是否启用 BFD 健康检测 |
| `bfd.minRX` | int32 | 1000 | BFD 最小接收间隔（ms） |
| `bfd.minTX` | int32 | 1000 | BFD 最小发送间隔（ms） |
| `bfd.multiplier` | int32 | 3 | BFD 检测倍数，检测时间 = minRX × multiplier |

副本之间的 conntrack 同步以及 `ActiveActive`、`ActiveBackup` 高可用模式见 [VPC NAT 网关有状态高可用](./vpc-nat-gateway-ha.md)。

### 内部流量子网

通过 `internalSubnets`（子网名称）或 `internalCIDRs`（CIDR 网段）指定需要经由 NAT 网关出网的内部流量来源。两者可同时使用：

```yaml
spec:
  vpc: test-vpc-1
  subnet: net1
  internalSubnets:
  - subnet-a
  - subnet-b
  internalCIDRs:
  - 10.0.2.0/24
```

### 创建 EIP

EIP 为外部网络段的某个 IP 分配给 VPC 网关后可进行 DNAT，SNAT 和浮动 IP 操作。

随机分配一个地址给 EIP：

```yaml
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eip-random
spec:
  natGwDp: gw1

```

固定 EIP 地址分配：

```yaml
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eip-static
spec:
  natGwDp: gw1
  v4ip: 192.168.0.100
```

指定 EIP 所在的外部网络：

```yaml
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eip-random
spec:
  natGwDp: gw1
  externalSubnet: ovn-vpc-external-network
```

- `externalSubnet`：EIP 所在外部网络名称，如果不指定则默认为 `ovn-vpc-external-network`。IptablesEIP 的外部网络和 VpcNatGateway 的 `externalSubnets` 是完全独立的，EIP 可以使用任意有效的外部子网，无需和网关的外部网络保持一致。
- `namespace`：可选，EIP 所引用的 NAT 网关工作负载及 Pod 所在 Namespace。未设置时从 `natGwDp` 引用的 VpcNatGateway 推导（网关的 `spec.namespace` 为空时使用 controller 所在的 Namespace）；显式设置时必须与该网关的有效 Namespace 一致。`IptablesEIP` 是集群级资源，该字段位于 `spec` 而不是 `metadata.namespace`。

需要显式指定 EIP 的 NAT 网关工作负载 Namespace 时，在 `spec.namespace` 中填写与所引用 VpcNatGateway 相同的 Namespace：

```yaml
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eip-tenant
spec:
  natGwDp: gw1
  namespace: tenant-network
```

### 创建 DNAT 规则

通过 DNAT 规则，外部可以通过一个 EIP 加端口的方式来访问 VPC 内的一个 IP 和端口。

```yaml
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eipd01
spec:
  natGwDp: gw1

---
kind: IptablesDnatRule
apiVersion: kubeovn.io/v1
metadata:
  name: dnat01
spec:
  eip: eipd01
  externalPort: '8888'
  internalIp: 10.0.1.10
  internalPort: '80'
  protocol: tcp
```

#### DNAT 共享负载均衡（share 类型）

`type: share` 用于 **VPC NAT 网关接管 Kubernetes Service** 场景：网关将流量负载均衡分发到多个后端 Pod。

**share 类型的 IptablesDnatRule 由控制器自动管理，不支持手动创建。** 使用方式见下方「VPC NAT 网关接管 Kubernetes Service」章节。

字段说明：

- `type`：`exclusive`（默认）为独占模式，一个 EIP:Port 只能被一个 DNAT 规则使用；`share` 由控制器在 Service 接管场景下自动生成，允许多个后端共享同一个 EIP:Port。
- `sessionAffinity`：仅 `share` 类型支持。设置为 `ClientIP` 后，同一客户端 IP 的连接会被固定到同一个后端，默认超时 10800 秒（3 小时），可通过 `sessionAffinityTimeoutSeconds` 指定。

### 创建 SNAT 规则

通过 SNAT 规则，VPC 内的 Pod 访问外部的地址时将会通过对应 EIP 进行 SNAT。

```yaml
---
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eips01
spec:
  natGwDp: gw1
---
kind: IptablesSnatRule
apiVersion: kubeovn.io/v1
metadata:
  name: snat01
spec:
  eip: eips01
  internalCIDR: 10.0.1.0/24
```

### 创建浮动 IP

通过浮动 IP 规则，VPC 内的一个 IP 会和 EIP 进行完全映射，外部可以通过这个 EIP 访问 VPC 内的 IP，VPC 内的这个 IP 访问外部地址时也会 SNAT 成这个 EIP。

```yaml
---
kind: IptablesEIP
apiVersion: kubeovn.io/v1
metadata:
  name: eipf01
spec:
  natGwDp: gw1

---
kind: IptablesFIPRule
apiVersion: kubeovn.io/v1
metadata:
  name: fip01
spec:
  eip: eipf01
  internalIp: 10.0.1.5
```

### VPC NAT 网关接管 Kubernetes Service

该功能涉及以下控制器启动参数：

| 参数 | 默认值 | 功能 |
| :--- | :--- | :--- |
| `--enable-lb` | true | OVN 负载均衡器，负责 ClusterIP / NodePort / LoadBalancer 类型 Service 的流量转发 |
| `--enable-gw-nftable-lb-svc` | false | VPC NAT 网关接管 LoadBalancer 类型 Service，通过网关 nftables 实现负载均衡，需配合 `ovn.kubernetes.io/eip` annotation |
| `--enable-gw-nftable-svc-cluster-ip` | false | 将 Service ClusterIP 同步到网关 nftables，实现网关侧 ClusterIP 负载均衡 |
| `--enable-lb-svc` | false | Pod 模式 LoadBalancer：每个 LoadBalancer Service 启动专用 Pod，DNAT EIP 到 ClusterIP。与 `--enable-gw-nftable-lb-svc` 互斥。需搭配 `--enable-lb` 或 `--enable-gw-nftable-svc-cluster-ip` 作为 ClusterIP 数据面 |

**参数组合说明：**

| 组合 | 适用场景 |
| :--- | :--- |
| 仅 `--enable-lb`（默认） | OVN 负载均衡器处理所有 Service 流量 |
| `--enable-lb` + `--enable-gw-nftable-lb-svc` | OVN 处理 ClusterIP，网关处理 LoadBalancer 的 EIP 入口流量 |
| `--enable-gw-nftable-lb-svc` + `--enable-gw-nftable-svc-cluster-ip` | 网关同时处理 EIP 和 ClusterIP，OVN LB 可关闭 |
| 仅 `--enable-gw-nftable-svc-cluster-ip` | 网关仅处理 ClusterIP（无 EIP），可与 `--enable-lb` 共存 |
| `--enable-lb-svc` + `--enable-lb` | Pod 模式处理 EIP，OVN 负载均衡器处理 ClusterIP |
| `--enable-lb-svc` + `--enable-gw-nftable-svc-cluster-ip` | Pod 模式处理 EIP，网关处理 ClusterIP |

**互斥关系：**

- `--enable-lb-svc` 与 `--enable-gw-nftable-lb-svc` 互斥（都处理 LoadBalancer Service 的 EIP 入口）。
- 同一 Service 不能同时使用 `ovn.kubernetes.io/vpc-nat-gw` 和 `ovn.kubernetes.io/service_external_ip_from_subnet` annotation（webhook 拒绝），避免两个数据面争抢 LoadBalancer ingress IP。

**使用方式：** 为 Service 添加 annotation `ovn.kubernetes.io/vpc-nat-gw` 指定网关名称，LoadBalancer 类型的 Service 还需通过 `ovn.kubernetes.io/eip` 指定 EIP 作为入口地址。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
  annotations:
    ovn.kubernetes.io/vpc-nat-gw: gw1
    ovn.kubernetes.io/eip: eipd01
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
```

控制器会自动为每个 Service 端口和后端组合创建对应的 `IptablesDnatRule`（`type: share`），并在网关 Pod 上编程 nftables 规则。Service 删除时自动清理。

**特性说明：**

- 同时支持 `LoadBalancer` 和 `ClusterIP` 类型的 Service
- 集群内流量（ClusterIP）和外部流量（EIP）均由网关负载均衡
- 只支持 `ExternalTrafficPolicy: Cluster`，不支持 Local 模式
- share DNAT 仅支持 IPv4
- 后端变化通过 EndpointSlice 自动感知

## 自定义路由

在自定义 VPC 内，用户可以自定义网络内部的路由规则，结合网关实现更灵活的转发。
Kube-OVN 支持静态路由和更为灵活的策略路由。

### 静态路由

```yaml
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test-vpc-1
spec:
  staticRoutes:
    - cidr: 0.0.0.0/0
      nextHopIP: 10.0.1.254
      policy: policyDst
    - cidr: 172.31.0.0/24
      nextHopIP: 10.0.1.253
      policy: policySrc
      routeTable: "rtb1"
```

- `policy`: 支持目的地址路由 `policyDst` 和源地址路由 `policySrc`。
- 当路由规则存在重叠时，CIDR 掩码较长的规则优先级更高，若掩码长度相同则目的地址路由优先于源地址路由。
- `routeTable`: 可指定静态路由所在的路由表，默认在主路由表。子网关联路由表请参考[创建子网](../guide/subnet.md)

### 策略路由

针对静态路由匹配的流量，可通过策略路由进行更细粒度的控制。策略路由提供了更精确的匹配规则，优先级控制
和更多的转发动作。该功能为 OVN 内部逻辑路由器策略功能的一个对外暴露，更多使用信息请参考 [Logical Router Policy](https://man7.org/linux/man-pages/man5/ovn-nb.5.html#Logical_Router_Policy_TABLE){: target = "_blank" }。

简单示例如下：

```yaml
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test-vpc-1
spec:
  policyRoutes:
    - action: drop
      match: ip4.src==10.0.1.0/24 && ip4.dst==10.0.1.250
      priority: 11
    - action: reroute
      match: ip4.src==10.0.1.0/24
      nextHopIP: 10.0.1.252
      priority: 10
```

## 自定义内部负载均衡规则

Kubernetes 本身提供的 Service 能力可以完成内部负载均衡的功能，但是受限于 Kubernetes 实现，
Service 的 IP 地址是全局分配且不能重复。对于 VPC 的使用场景，用户希望能自定义内部负载均衡的地址
范围，不同 VPC 下的负载均衡地址可能重叠，Kubernetes 内置的 Service 功能无法完全满足。

针对这类场景，Kube-OVN 提供了 `SwitchLBRule` 资源，用户可以自定义内部负载均衡的地址范围。

一个 `SwitchLBRule` 例子如下：

```yaml
apiVersion: kubeovn.io/v1
kind: SwitchLBRule
metadata:
  name:  cjh-slr-nginx
spec:
  vip: 1.1.1.1
  sessionAffinity: ClientIP
  namespace: default
  selector:
    - app: nginx
  ports:
  - name: dns
    port: 8888
    targetPort: 80
    protocol: TCP
```

- `vip`：自定义内部负载均衡的地址。
- `namespace`：负载均衡器后端 Pod 所在的 Namespace。
- `sessionAffinity`：和 Service 的 `sessionAffinity` 功能相同。
- `selector`：和 Service 的 `selector` 功能相同。
- `ports`：和 Service 的 `port` 功能相同。

查看部署的内部负载均衡器规则：

```bash
# kubectl get slr
NAME                VIP         PORT(S)                  SERVICE                             AGE
vpc-dns-test-cjh2   10.96.0.3   53/UDP,53/TCP,9153/TCP   kube-system/slr-vpc-dns-test-cjh2   88m
```

## 自定义 vpc-dns

由于自定义 VPC 和默认 VPC 网络相互隔离，VPC 内 Pod 无法使用默认的 coredns 服务进行域名解析。
如果希望在自定义 VPC 内使用 CoreDNS 解析集群内 Service 域名，可以通过 Kube-OVN 提供的 vpc-dns 资源来实现。

### 创建附加网卡

```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: ovn-nad
  namespace: default
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "kube-ovn",
      "server_socket": "/run/openvswitch/kube-ovn-daemon.sock",
      "provider": "ovn-nad.default.ovn"
    }'
```

### 配置 vpc-dns 的 ConfigMap

在 kube-system 命名空间下创建 configmap，配置 vpc-dns 使用参数，用于后面启动 vpc-dns 功能：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: vpc-dns-config
  namespace: kube-system
data:
  coredns-vip: 10.96.0.3
  enable-vpc-dns: "true"
  nad-name: ovn-nad
  nad-provider: ovn-nad.default.ovn
```

- `enable-vpc-dns`：（可缺省）`true` 启用功能，`false` 关闭功能。默认 `true`。
- `coredns-image`：（可省略）：dns 部署镜像。默认为集群 coredns 部署版本。
- `coredns-vip`：为 coredns 提供 lb 服务的 vip。
- `nad-name`：配置的 `network-attachment-definitions` 资源名称。
- `nad-provider`：使用的 provider 名称。
- `k8s-service-host`：（可缺省）用于 coredns 访问 k8s apiserver 服务的 ip。
- `k8s-service-port`：（可缺省）用于 coredns 访问 k8s apiserver 服务的 port。

### 部署 vpc-dns 依赖资源

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:vpc-dns
rules:
  - apiGroups:
    - ""
    resources:
    - endpoints
    - services
    - pods
    - namespaces
    verbs:
    - list
    - watch
  - apiGroups:
    - discovery.k8s.io
    resources:
    - endpointslices
    verbs:
    - list
    - watch
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: vpc-dns
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:vpc-dns
subjects:
- kind: ServiceAccount
  name: vpc-dns
  namespace: kube-system
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vpc-dns
  namespace: kube-system
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: vpc-dns-corefile
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health {
          lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
        }
        prometheus :9153
        forward . /etc/resolv.conf {
          prefer_udp
        }
        cache 30
        loop
        reload
        loadbalance
    }
```

### 部署 vpc-dns

```yaml
kind: VpcDns
apiVersion: kubeovn.io/v1
metadata:
  name: test-cjh1
spec:
  vpc: cjh-vpc-1
  subnet: cjh-subnet-1
```

- `vpc`：用于部署 dns 组件的 vpc 名称。
- `subnet`：用于部署 dns 组件的子网名称。

查看资源信息：

```bash
[root@hci-dev-mst-1 kubeovn]# kubectl get vpc-dns
NAME        ACTIVE   VPC         SUBNET
test-cjh1   false    cjh-vpc-1   cjh-subnet-1
test-cjh2   true     cjh-vpc-1   cjh-subnet-2
```

- `ACTIVE`: `true` 成功部署了自定义 dns 组件，`false` 无部署

### 限制

- 一个 VPC 下只会部署一个自定义 DNS 组件；
- 当一个 VPC 下配置多个 vpc-dns 资源（即同一个 VPC 不同的 subnet），只有一个 vpc-dns 资源状态为 `true`，其他为 `false`；
- 当 `true` 的 vpc-dns 被删除掉，会获取其他 `false` 的 vpc-dns 进行部署。

## 默认子网

如果自定义 VPC 下存在多个子网，用户可以指定其中一个作为 VPC 下的默认子网。

```yaml
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test-vpc-1
spec:
  namespaces:
  - ns1
  defaultSubnet: test
```

- `defaultSubnet`：VPC 下默认子网的名称。

默认子网会给所有未指定子网的 Namespace 增加 `ovn.kubernetes.io/logical_switch` 注解，所有没有显式使用 `ovn.kubernetes.io/logical_switch` 注解的 Pod 都会自动从默认子网分配地址。

### 自定义 VPC Pod 支持 livenessProbe 和 readinessProbe

由于常规配置下自定义 VPC 下的 Pod 和节点的网络之间并不互通，所以 kubelet 发送的探测报文无法到达自定 VPC 内的 Pod。Kube-OVN 通过 TProxy 将 kubelet 发送的探测报文重定向到自定义 VPC 内的 Pod，从而实现这一功能。

配置方法如下，在 DaemonSet `kube-ovn-cni` 中增加参数 `--enable-tproxy=true`：

```yaml
spec:
  template:
    spec:
      containers:
      - args:
        - --enable-tproxy=true
```

该功能限制条件：

1. 当同一个节点下出现不同 VPC 下的 Pod 具有相同的 IP，探测功能失效。
2. 目前暂时只支持 `tcpSocket` 和 `httpGet` 两种探测方式。
