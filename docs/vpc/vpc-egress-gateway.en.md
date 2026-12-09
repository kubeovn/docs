# VPC Egress Gateway

!!! note

    Subnets under custom VPCs do not support distributed gateways and centralized gateways under default VPCs.

    Currently, custom VPCs support three solutions for external network connectivity: VPC NAT Gateway, OVN Gateway, and Egress Gateway. A VPC NAT Gateway creates a multi-NIC Pod for each gateway. One NIC joins the custom VPC, and the other joins an additional network. iptables in the Pod handles outbound and inbound traffic. The additional network comes from a NetworkAttachmentDefinition and its subnet. The default is one replica. When `replicas` is greater than 1 and BFD is enabled, traffic on a failed replica moves to the remaining replicas. This method supports the most features and has been used the longest, and its configuration is more involved.

    OVN Gateway uses various NAT capabilities natively supported within OVN to implement ingress/egress, which can improve performance through hardware acceleration and achieve failover through OVN's built-in BFD. Since it exposes OVN's native concepts, users need to be fairly familiar with OVN's application.

    Egress Gateway forwards through multiple replicas at the same time and fails over when a replica is unavailable. It currently provides outbound traffic only, not inbound traffic.

**VPC Egress Gateway** is used to control external network access for Pods within a VPC (including the default VPC) with a group of static addresses and has the following features:

- Achieves Active-Active high availability through ECMP, enabling horizontal throughput scaling
- Moves traffic to the remaining replicas after a gateway replica fails. Detection time is about `(multiplier + 1) * max(minRX, minTX)`. The default 1000/1000/3 is about 4 seconds. The check only watches the gateway replicas, so an external switch failure does not move the traffic
- Supports IPv6 and dual-stack
- Enables granular routing control through `NamespaceSelector` and `PodSelector`
- Allows flexible scheduling of Egress Gateway through `NodeSelector`

VPC Egress Gateway also supports establishing dynamic routing with external networks through BGP and EVPN/VXLAN. For details, refer to [Egress Gateway BGP/EVPN Support](./vpc-egress-gateway-bgp-evpn.en.md).

For interface metrics, conntrack NAT metrics, and JSON flow logs, refer to [VPC Egress Gateway Observability](./vpc-egress-gateway-observability.en.md).

At the same time, VPC Egress Gateway has the following limitations:

- The external NIC joins an additional network. The additional network comes from a NetworkAttachmentDefinition and its subnet. If the plugin uses a custom MAC, the underlying network must allow that MAC, and the address must not overlap an existing node address. The gateway handles outbound traffic that enters the VPC network from Pods in that VPC. Traffic that leaves directly from a Pod's own additional NIC does not pass through this gateway
- In multi-instance Gateway mode, multiple Egress IPs are required
- Currently only SNAT is supported. EIP and DNAT are not supported
- The gateway status does not store source address translation records. Enable the observability sidecar conntrack flow log to inspect them

## Implementation Details

Each Egress Gateway runs as one or more Pods with two network interfaces. One interface joins the VPC, and the other joins an additional network. Selected outbound traffic is delivered to a gateway Pod and leaves through the external interface. When SNAT is enabled, the outside sees the gateway external address. When it is not, the outside still sees the original Pod address.

![](../static/vpc-eg-1.png)

With the default `trafficPolicy: Cluster`, OVN uses the internal IP addresses of the available gateway Pods as equal-cost multipath (ECMP) next hops. With the standard Kube-OVN images and multiple next hops, OVN hashes the source and destination IP addresses for both IPv4 and IPv6. While the next-hop set is stable, packets with the same source and destination IPs select the same gateway Pod, regardless of transport ports. Changing the destination IP can select a different Pod. All fragments of an IP packet use the same gateway Pod.

![](../static/vpc-eg-2.png)

BFD checks whether each gateway replica can still forward traffic. After a replica fails, outbound traffic moves to the remaining healthy replicas. The check does not pass through the external switch, so an external switch or gateway failure does not move the traffic.

If BFD is disabled and no replica is available, selected traffic on the default VPC still leaves from the node, and the outside sees the node IP. A custom VPC has no such fallback. If BFD is enabled and no replica is available, selected traffic is dropped.

![](../static/vpc-eg-3.png)

## Requirements

The VPC Egress Gateway is the same as the VPC NAT Gateway in that it requires [Multus-CNI](https://github.com/k8snetworkplumbingwg/multus-cni/blob/master/docs/quickstart.md){: target="_blank" }.

> No ConfigMap needs to be configured to use VPC Egress Gateway.

When Kube-OVN runs in [non-primary CNI mode](../start/non-primary-mode.en.md), configure the internal subnet as a Kube-OVN network provided by a NetworkAttachmentDefinition. The internal subnet provider must use the format `<nad-name>.<nad-namespace>.ovn`, and the referenced NetworkAttachmentDefinition must already exist. For example:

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

Reference this subnet with `internalSubnet` in the VPC Egress Gateway. In this special case, Multus uses the internal NetworkAttachmentDefinition as the Pod's default network, so the gateway Pod's internal tenant network is `eth0`; the external NetworkAttachmentDefinition referenced by `externalSubnet` is attached as `net1` and provides the default route. The usual primary-CNI `eth0` layout does not apply to this gateway Pod. Use `policies` to select traffic sources in this mode; `selectors` are not supported when non-primary CNI mode is enabled. If the provider format is invalid or the NetworkAttachmentDefinition is missing, the gateway workload cannot be reconciled.

## Usage

### Creating a Network Attachment Definition

The VPC Egress Gateway uses multiple NICs to access both the VPC and the external network, so you need to create a Network Attachment Definition to connect to the external network. An example of using the `macvlan` plugin with IPAM provided by Kube-OVN is shown below:

> Replace `master`, `cidrBlock`, and `gateway` with a real external Layer 2 network on the node. It must not overlap docker0 or any other existing prefix. Do not copy `eth1` or `172.17.0.0/16` as-is.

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

> You can create a Network Attachment Definition with any CNI plugin to access the corresponding network.

For details on how to use multi-nic, please refer to [Manage Multiple Interface](../advance/multi-nic.en.md).

### Creating a VPC Egress Gateway

Create a VPC Egress Gateway resource as shown in the example below:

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

The resource above creates a single-replica VPC Egress Gateway named gateway1 for VPC `ovn-cluster` in the default namespace. Pods in the `ovn-default` subnet reach the external network through gateway1. Because `snat` is true, the external network sees the gateway external IP, and the traffic leaves through `macvlan1`.

For the non-primary CNI example above, create the gateway with the internal subnet explicitly selected and use a policy instead of selectors:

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

After the creation is complete, check out the VPC Egress Gateway resource:

```shell
$ kubectl get veg gateway1
NAME       VPC           REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   AGE
gateway1   ovn-cluster   1          false         macvlan1          Completed   true    13s
```

To view more informations:

```shell
kubectl get veg gateway1 -o wide
NAME       VPC           REPLICAS   BFD ENABLED   EXTERNAL SUBNET   PHASE       READY   INTERNAL IPS     EXTERNAL IPS      WORKING NODES         AGE
gateway1   ovn-cluster   1          false         macvlan1          Completed   true    ["10.16.0.12"]   ["172.17.0.11"]   ["kube-ovn-worker"]   82s
```

To view the workload:

```shell
$ kubectl get deployment -l ovn.kubernetes.io/vpc-egress-gateway=gateway1
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
gateway1   1/1     1            1           4m40s

$ kubectl get pod -l ovn.kubernetes.io/vpc-egress-gateway=gateway1 -o wide
NAME                       READY   STATUS    RESTARTS   AGE     IP           NODE              NOMINATED NODE   READINESS GATES
gateway1-b9f8b4448-76lhm   1/1     Running   0          4m48s   10.16.0.12   kube-ovn-worker   <none>           <none>
```

To view IP addresses, routes, and iptables rules in the Pod:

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

> SNAT rules are in the `VEG-MASQUERADE` chain. Sources with `snat: false` get a `RETURN` rule before that chain. `READY=true` means the gateway replicas have addresses and reconciliation finished.

Capture packets in the Gateway Pod to verify network traffic:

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

Routing policies are automatically created on the OVN Logical Router:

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

> In this example `snat` is true, so the source address seen outside is `status.externalIPs`. Unselected default-VPC traffic still leaves from the node, and the outside sees the node IP.

If you need to enable load balancing, modify `.spec.replicas` as shown in the following example:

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

### Using PrimaryCNI Mode

In a non-primary CNI deployment where nodes do not have a shared Layer 2 underlay, set the external network mode to `PrimaryCNI`. This mode requires Kube-OVN v1.17 or later and [non-primary CNI mode](../start/non-primary-mode.en.md) to be enabled (`cni_conf.NON_PRIMARY_CNI=true` for chart v1 or `cni.nonPrimaryCNI=true` for chart v2). It uses the Pod's primary `eth0` interface for the external network and connects the internal Kube-OVN network through a Multus attachment. The internal attachment must use a NetworkAttachmentDefinition and its corresponding Kube-OVN subnet; it carries VPC traffic without replacing the primary CNI network.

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

PrimaryCNI mode uses the Pod primary NIC to reach the external network. `status.internalIPs` is the address inside the VPC that delivers traffic to the gateway, and `status.externalIPs` is the address on the gateway external NIC. When SNAT is enabled, the outside sees `status.externalIPs`. Only traffic that enters through the internal NIC and leaves through the primary NIC passes through this gateway.

When `snat` is set to `false` in a policy, the external network must have a route that returns traffic to the VPC prefix. PrimaryCNI mode does not support `externalSubnet`, `externalIPs`, `externalIPPool`, BGP, EVPN, selectors, bandwidth, or observability configuration. When `externalNetworkMode` is omitted, the default `Attachment` mode is used and requires `externalSubnet`.

### Specifying Egress Gateway IP and Deployment Nodes

You can use the `externalIPs` and `nodeSelector` fields to specify the Egress IPs used by Egress Gateway Pods and the nodes they are deployed on:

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

> `podAntiAffinity` defaults to `Required`. The selector above allows only one node, so the second replica stays Pending. For multiple replicas, select at least `replicas` nodes or set `podAntiAffinity` to `Preferred`.

Instead of listing literal addresses, you can reference named `IPPool`
resources with `internalIPPool` and `externalIPPool`. Each pool must belong to
the corresponding subnet, and the pool fields are mutually exclusive with
`internalIPs` and `externalIPs` respectively:

```yaml
spec:
  internalIPPool: veg-internal
  externalIPPool: veg-external
```

### Enabling BFD-based High Availability

BFD-based high availability relies on the VPC BFD LRP function, so you need to modify the VPC resource to enable BFD Port. Here is an example:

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

After the BFD Port is enabled, an LRP dedicated to BFD is automatically created on the corresponding OVN LR:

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

After that, set `.spec.bfd.enabled` to `true` in VPC Egress Gateway. An example is shown below:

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

To view VPC Egress Gateway information:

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

To view BFD connections:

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

### Configuration Parameters

#### VPC BFD Port

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | Yes | `false` | After this is enabled, the gateway can move traffic away from a failed replica. Existing Pod networks and the current egress path stay unchanged. | `true` |
| `ip` | `string` | No | - | Address used for the probe. It must not conflict with an existing address. IPv4, IPv6, and dual-stack are supported. | `169.255.255.255` / `fdff::1` / `169.255.255.255,fdff::1` |
| `nodeSelector` | `object` | Yes | - | Nodes that run the probe. Only one selected node probes at a time; the others stay on standby. When omitted, Kube-OVN selects up to three nodes. | - |
| `nodeSelector.matchLabels` | `dict/map` | Yes | - | A map of {key,value} pairs. | - |
| `nodeSelector.matchExpressions` | `object array` | Yes | - | A list of label selector requirements. The requirements are ANDed. | - |

#### VPC Egress Gateway

Spec:

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vpc` | `string` | Yes | Name of the default VPC (ovn-cluster) | VPC name. | `vpc1` |
| `replicas` | `integer/int32` | Yes | `1` | Replicas. | `2` |
| `prefix` | `string` | Yes | - | Prefix of the workload deployment name. This field is immutable. | `veg-` |
| `image` | `string` | Yes | - | The image used by the workload deployment. | `docker.io/kubeovn/kube-ovn:v1.14.0-debug` |
| `internalSubnet` | `string` | Yes | Name of the default subnet within the VPC. | Subnet used by the gateway Pods inside the VPC. Uses the VPC default subnet when omitted. | `subnet1` |
| `externalSubnet` | `string` | No | - | Subnet of the gateway external NIC. Required in `Attachment` mode. When SNAT is enabled, the source address seen outside is allocated from this subnet. | `ext1` |
| `externalNetworkMode` | `string` | Yes | `Attachment` | External network mode. `Attachment` (default) uses the externalSubnet for the external network; `PrimaryCNI` uses the pod's primary network as the external network. Immutable after creation. PrimaryCNI mode does not support externalIP/externalIPPool/BGP/EVPN/selectors/bandwidth/observability. Only available in non-primary CNI mode. | `PrimaryCNI` |
| `internalIPs` | `string array` | Yes | - | Addresses used by the gateway Pods inside the VPC. IPv4, IPv6, and dual-stack are supported. Provide at least `replicas` addresses. Reserve `<replicas> + 1` so a replacement Pod can still get an address. | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `externalIPs` | `string array` | Yes | - | Addresses used by the gateway external NIC. IPv4, IPv6, and dual-stack are supported. Traffic selected by `selectors`, and policies with `snat: true`, is seen outside from these addresses. With `snat: false`, the outside still sees the original Pod address. Provide at least `replicas` addresses. Reserve `<replicas> + 1` so a replacement Pod can still get an address. | `10.16.0.101` / `fd00::11` / `10.16.0.101,fd00::11` |
| `internalIPPool` | `string` | Yes | - | Name of an `IPPool` used to allocate internal addresses. The pool subnet must match `internalSubnet`; mutually exclusive with `internalIPs`. | `veg-internal` |
| `externalIPPool` | `string` | Yes | - | Name of an `IPPool` used to allocate external addresses. The pool subnet must match `externalSubnet`; mutually exclusive with `externalIPs`. | `veg-external` |
| `bfd` | `object` | Yes | - | BFD Configuration. | - |
| `policies` | `object array` | Yes | - | Select outbound traffic by subnet or source address range. Can be used alone or together with `selectors`. At least one of the two is required. | - |
| `selectors` | `object array` | Yes | - | Select Pods by namespace and Pod labels. Selected Pods leave through this gateway, and the outside sees the gateway external IP. A selector entry with neither `namespaceSelector` nor `podSelector` selects every allocated non-host-network Pod in the VPC. Omitting `selectors` does not select Pods by label. Can be used alone. | - |
| `nodeSelector` | `object array` | Yes | - | Node selector applied to the workload. The workload (Deployment/Pod) will run on the selected nodes. | - |
| `trafficPolicy` | `string` | Yes | `Cluster` | `Cluster` spreads selected traffic across healthy replicas. `Local` prefers the replica on the Pod's node and uses another replica when that one is unavailable. `Local` applies only to the default VPC. | `Local` |
| `podAntiAffinity` | `string` | Yes | `Required` | Pod anti-affinity mode. `Required` (default) spreads replicas across nodes for node-level HA; `Preferred` allows co-located replicas without node-level HA. Changing from `Preferred` to `Required` only takes effect after pod recreation. | `Preferred` |
| `priorityClassName` | `string` | Yes | - | PriorityClass name for the workload pods. Falls back to the cluster default Pod priority when unset. | `high-priority` |
| `bandwidth` | `object` | Yes | - | Per-replica ingress and egress bandwidth limits. | - |
| `bandwidth.ingress` | `integer or string` | Yes | - | Limit for traffic returning to this gateway from the external network. | `1024` / `1Gi` |
| `bandwidth.egress` | `integer or string` | Yes | - | Limit for traffic leaving this gateway for the external network. | `1024` / `1Gi` |

##### Bandwidth Limits

An integer or a numeric string specifies an integer Mbps value. A quantity string with an `M`, `Mi`, `G`, or `Gi` suffix specifies bits per second and is rounded up to a whole Mbps value. For example, `100M`, `100Mi`, `1G`, and `1Gi` become 100, 105, 1000, and 1074 Mbps, respectively.

Values must be non-negative and must not exceed 9223372036854 Mbps. Empty strings, other suffixes, exponent notation, negative values, whitespace-padded values, and decimals without a suffix are rejected. Omit `ingress` or `egress` to leave that direction unlimited; an empty string is not equivalent to an omitted field.

```yaml
spec:
  bandwidth:
    ingress: 1024
    egress: 1Gi
```

!!! warning "Upgrade and downgrade compatibility"

    Existing integer values from 0 through 9223372036854 retain their Mbps meaning after an upgrade. Keep using integer values until every Kube-OVN component has been upgraded and the `vpc-egress-gateways.kubeovn.io` CRD contains `x-kubernetes-int-or-string: true` for both bandwidth fields.

    Helm does not update CRDs stored in a chart's `crds/` directory. When upgrading with the `kube-ovn-v2` chart, set `KUBE_OVN_VERSION` to the exact Kube-OVN release tag being installed and explicitly apply its matching CRD bundle before using string values:

    ```shell
    kubectl apply -f "https://raw.githubusercontent.com/kubeovn/kube-ovn/${KUBE_OVN_VERSION}/charts/kube-ovn-v2/crds/kube-ovn-crd.yaml"
    ```

    Before downgrading to a version that only accepts integer bandwidth fields, convert every numeric or quantity string back to its integer Mbps value.

BFD Configuration:

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | Yes | `false` | Moves traffic from a failed replica to the remaining replicas. Detection time is about `(multiplier + 1) * max(minRX, minTX)`. Enable `bfdPort` on the VPC first. The check only watches the gateway replicas. | `true` |
| `minRX` | `integer/int32` | Yes | `1000` | BFD minRX in milliseconds. | `500` |
| `minTX` | `integer/int32` | Yes | `1000` | BFD minTX in milliseconds. | `500` |
| `multiplier` | `integer/int32` | Yes | `3` | BFD multiplier. | `1` |

Egress Policies:

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `snat` | `boolean` | Yes | `false` | Whether the outside sees the gateway external IP. `true` shows the gateway external IP. `false` keeps the original Pod IP, so the external network must be able to return traffic to that address. | `true` |
| `ipBlocks` | `string array` | Yes | - | Source address ranges whose outbound traffic leaves through this gateway. With `snat` set to true, the external network sees the gateway external IP. With `snat` set to false, it still sees the original Pod IP. | `192.168.0.0/24` |
| `subnets` | `string array` | Yes | - | Subnet names whose Pods leave through this gateway. The result is the same as writing that subnet's current CIDR in `ipBlocks`. The address seen outside follows this policy's `snat` setting. If the subnet does not exist or is not ready, the gateway does not become ready. | `subnet1` |

Selectors:

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `namespaceSelector` | `object` | Yes | - | Namespace selector. An empty label selector matches all namespaces. | - |
| `namespaceSelector.matchLabels` | `dict/map` | Yes | - | A map of {key,value} pairs. | - |
| `namespaceSelector.matchExpressions` | `object array` | Yes | - | A list of label selector requirements. The requirements are ANDed. | - |
| `podSelector` | `object` | Yes | - | Pod selector. An empty label selector matches all Pods. | - |
| `podSelector.matchLabels` | `dict/map` | Yes | - | A map of {key,value} pairs. | - |
| `podSelector.matchExpressions` | `object array` | Yes | - | A list of label selector requirements. The requirements are ANDed. | - |

Node selector:

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `matchLabels` | `dict/map` | Yes | - | A map of {key,value} pairs. | - |
| `matchExpressions` | `object array` | Yes | - | A list of label selector requirements. The requirements are ANDed. | - |
| `matchFields` | `object array` | Yes | - | A list of field selector requirements. The requirements are ANDed. | - |

Status:

| Fields | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `ready` | `boolean` | The gateway replicas have addresses and reconciliation finished. To confirm selected traffic uses the gateway, check the source address seen outside: it equals `externalIPs` when SNAT is enabled, and remains the original Pod address when SNAT is not enabled. | `true` |
| `phase` | `string` | The gateway processing phase. | `Pending` / `Processing` / `Completed` |
| `internalIPs` | `string array` | Addresses of the gateway Pods inside the VPC. Selected outbound traffic is delivered to these addresses. | - |
| `externalIPs` | `string array` | Addresses on the gateway external NIC. When SNAT is enabled, the outside sees these addresses. | - |
| `workload` | `object` | Workload information. | - |
| `workload.apiVersion` | `string` | Workload API version. | `apps/v1` |
| `workload.kind` | `string` | Workload kind. | `Deployment` |
| `workload.name` | `string` | Workload name. | `gateway1` |
| `workload.nodes` | `string array` | Names of the nodes where the workload resides. | - |
| `conditions` | `object array` | - | - |
