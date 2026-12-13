# Egress Gateway BGP and EVPN Support

!!! warning "Experimental Feature"

    BGP and EVPN support is currently an experimental feature and may change in future releases. We welcome more usage and feedback to help improve this feature.

    The following limitations currently apply:

    - Only L3VPN is implemented; L2VPN is not yet supported
    - FRR hot reload is not supported (configuration changes require Pod restart)
    - BFD for BGP is not supported

## Overview

[VPC Egress Gateway](./vpc-egress-gateway.en.md) supports establishing dynamic routing with external networks through BGP and EVPN/VXLAN. The main architecture involves running an FRR (Free Range Routing) container within the Egress Gateway Pod to handle the BGP and EVPN control and data planes. The gateway init container automatically renders FRR configuration from BgpConf and EvpnConf resources.

When BGP is enabled, the Egress Gateway establishes BGP neighbor relationships with external routers to advertise and learn routes. When EVPN is enabled, the init script creates Linux VRF, bridge, and VXLAN devices within the Pod, using the L2VPN EVPN address family for route exchange. VXLAN encapsulation only takes place in the Egress Gateway Pod; the network between Kubernetes nodes still uses Geneve.

> This feature is different from the [BGP Support](../advance/with-bgp.en.md) in advanced features, which uses kube-ovn-speaker for Pod/Subnet/Service route advertisement.

## Requirements

Before using BGP/EVPN, ensure that the [VPC Egress Gateway](./vpc-egress-gateway.en.md) requirements are met, including the deployment of [Multus-CNI](https://github.com/k8snetworkplumbingwg/multus-cni/blob/master/docs/quickstart.md){: target="_blank" }.

Additionally, an external router or network device that supports BGP (and optionally EVPN) is required as a BGP neighbor.

## Usage

### Creating a BgpConf Resource

BgpConf is a cluster-scoped resource used to define BGP configuration. Example:

```yaml
apiVersion: kubeovn.io/v1
kind: BgpConf
metadata:
  name: bgp-conf-6502
spec:
  localASN: 65002
  peerASN: 65001
  neighbours:
    - 10.0.1.1
  holdTime: 90s
  keepaliveTime: 30s
  connectTime: 10s
  ebgpMultiHop: true
```

The above resource defines a BGP configuration with local AS number 65002, peer AS number 65001, neighbor address 10.0.1.1, and EBGP Multi-Hop enabled.

### Creating an EvpnConf Resource

EvpnConf is a cluster-scoped resource used to define EVPN configuration. EvpnConf must be used together with BgpConf and cannot be used standalone. Example:

```yaml
apiVersion: kubeovn.io/v1
kind: EvpnConf
metadata:
  name: evpn-conf-1016
spec:
  vni: 1016
  routeTargets:
    - "65000:1016"
```

The above resource defines an EVPN configuration with VNI 1016 and Route Target `65000:1016`.

### Creating a VPC Egress Gateway with BGP/EVPN

First, create the NetworkAttachmentDefinition and corresponding subnet following the [VPC Egress Gateway](./vpc-egress-gateway.en.md) documentation.

Then reference the corresponding configuration resources via the `bgpConf` and `evpnConf` fields in the VpcEgressGateway `.spec`. Example:

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway1
  namespace: default
spec:
  vpc: ovn-cluster
  replicas: 1
  externalIPs:
    - 10.0.1.13
  internalIPs:
    - 10.16.0.13
  externalSubnet: macvlan1
  bgpConf: bgp-conf-6502
  evpnConf: evpn-conf-1016
  policies:
    - snat: false
      subnets:
        - ovn-default
    - snat: false
      ipBlocks:
        - 10.17.0.0/16
```

The above resource creates a VPC Egress Gateway with BGP and EVPN enabled. An FRR container runs inside the Gateway Pod, exchanging routing information with external routers via BGP EVPN and forwarding traffic through VXLAN tunnels. Since routing is managed by BGP/EVPN, `snat` in the policies is set to `false`.

### Using BGP Only (Without EVPN)

If you only need BGP for route advertisement without EVPN/VXLAN, set only the `bgpConf` field without setting `evpnConf`. In this mode, FRR runs pure BGP with the IPv4 Unicast address family. Example:

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: gateway-bgp-only
  namespace: default
spec:
  vpc: ovn-cluster
  replicas: 1
  externalSubnet: macvlan1
  bgpConf: bgp-conf-6502
  policies:
    - snat: true
      subnets:
        - ovn-default
```

### Stateful ActiveActive forwarding with conntrack synchronization

Set `spec.conntrackSync.enabled` to `true` to replicate forwarding state across ActiveActive replicas of an L3 BGP VPC Egress Gateway. Each replica uses its own internal and external addresses. OVN continues to select egress next hops, and every replica advertises the configured non-SNAT source prefixes as return routes through BGP. Configure BGP multipath or ECMP on the upstream router if it should use multiple return next hops.

```yaml
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: routed-egress
  namespace: tenant-a
spec:
  replicas: 2
  internalSubnet: tenant-a-gateway
  externalSubnet: underlay
  bgpConf: upstream-routers
  policies:
    - snat: false
      subnets:
        - tenant-a-workloads
  conntrackSync:
    enabled: true
```

This feature requires at least two replicas and L3 BGP in Attachment mode. It does not support `evpnConf`, `selectors`, SNAT policies, or the PrimaryCNI external network mode. The standard Kube-OVN image includes `conntrackd` and its startup script. A custom workload image must include both as well.

Synchronization traffic uses a multicast group on the internal subnet. The internal network must carry multicast between gateway Pods, including across nodes, and allow the configured UDP port. Enable multicast forwarding or snooping on the CNI and underlay where required. The channel is unauthenticated, so restrict the internal gateway network to trusted workloads. The default group is derived from the gateway UID. IPv4 uses the `239.0.0.0/8` range, while an IPv6-only subnet uses transient site-scoped multicast in `ff15::/16`. The default UDP port is `3780`.

When `multicastGroup` is set, its address family selects the transport and must be available on the internal subnet. IPv4-only or dual-stack internal subnets can use an IPv4 multicast group. An IPv6-only internal subnet should use a transient IPv6 multicast group with a scope larger than link-local. Use a unique multicast group and port for each gateway on the same internal network.

Each source address family in the policies requires a matching internal gateway, external gateway, and upstream BGP neighbour. FRR advertises the CIDRs from the policies and the CIDRs of referenced subnets. The feature synchronizes IPv4 and IPv6 TCP, UDP, and ICMP conntrack entries.

After startup, a new replica requests state from its peers and continues requesting state after multicast traffic is received. During a rolling update, the Deployment keeps an old replica available for some time so that the replacement can request state. Synchronization is best-effort. Route convergence can happen before a flow entry reaches the replica, so zero packet loss and complete real-time synchronization are not guaranteed. If an outage lasts through a rolling update, a flow can remain without a surviving copy.

The `ConntrackSyncReady` condition indicates that `conntrackd` is running and every replica has recently received multicast traffic from a peer. It does not attest to a complete conntrack table or check BGP convergence. A multicast outage degrades synchronization while the gateway continues forwarding new flows.

Use the following commands to inspect the configuration, condition, and conntrack table on a replica:

```bash
kubectl get veg routed-egress
kubectl describe veg routed-egress
kubectl exec deploy/routed-egress -c conntrackd -- conntrack -L
```

## Configuration Parameters

### BgpConf

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `localASN` | `uint32` | No | - | Local AS number. | `65002` |
| `peerASN` | `uint32` | No | - | Peer AS number. | `65001` |
| `routerId` | `string` | Yes | Pod IP | BGP Router ID. | `10.0.1.13` |
| `neighbours` | `string array` | No | - | List of BGP neighbor IP addresses. | `10.0.1.1` |
| `password` | `string` | Yes | - | BGP authentication password. | `secret` |
| `holdTime` | `string (duration)` | Yes | - | BGP Hold time. | `90s` |
| `keepaliveTime` | `string (duration)` | Yes | - | BGP Keepalive time. | `30s` |
| `connectTime` | `string (duration)` | Yes | - | BGP connect timer. | `10s` |
| `ebgpMultiHop` | `boolean` | Yes | `false` | Whether to enable EBGP Multi-Hop. | `true` |

### EvpnConf

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vni` | `uint32` | No | - | VXLAN Network Identifier. | `1016` |
| `routeTargets` | `string array` | No | - | List of Route Targets for import and export. | `65000:1016` |

### New VpcEgressGateway Fields

The following fields are BGP/EVPN-related additions to the VpcEgressGateway `.spec`. For the complete VpcEgressGateway configuration parameters, refer to [Egress Gateway Configuration Parameters](./vpc-egress-gateway.en.md#configuration-parameters).

| Fields | Type | Optional | Default Value | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `bgpConf` | `string` | Yes | - | Name of the referenced BgpConf resource. Enables BGP in the Egress Gateway. | `bgp-conf-6502` |
| `evpnConf` | `string` | Yes | - | Name of the referenced EvpnConf resource. Requires `bgpConf` to be set. Enables EVPN/VXLAN in the Egress Gateway. | `evpn-conf-1016` |
