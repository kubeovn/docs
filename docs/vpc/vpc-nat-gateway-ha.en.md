# VPC NAT Gateway Stateful High Availability

A VPC NAT gateway with `spec.replicas` greater than 1 runs several replicas, and OVN routes the VPC traffic to them. See [Dynamic LAN IP and high availability](./vpc.en.md#dynamic-lan-ip-and-high-availability) and [BFD Health Monitoring and Failover](./vpc.en.md#bfd-health-monitoring-and-failover) for the basics. This page covers two additions:

- **Conntrack synchronization** (`spec.conntrackSync`): the replicas share their connection tracking entries, so a flow NATed by one replica keeps working when another replica takes it over.
- **HA modes** (`spec.haMode`): `ActiveActive` spreads the traffic over every replica, and `ActiveBackup` sends it to one elected replica that alone holds the EIPs.

This feature is available since Kube-OVN v1.18.

## How it works

### Conntrack synchronization

When conntrack synchronization is enabled, each gateway Pod runs a `conntrackd` sidecar container. It shares the network namespace, and therefore the conntrack table, with the `vpc-nat-gw` container.

- The daemon runs in FTFW mode. It multicasts the IPv4 TCP, UDP and ICMP entries of its replica to the other replicas over the gateway subnet interface (`eth0`). Lost messages are resent.
- Entries received from peers are written straight into the kernel conntrack table (`DisableExternalCache`), so every replica can translate every flow.
- A new Pod asks its peers for their full table when it starts (`StartupResync`). A replacement replica therefore gets back the flows of the replica it replaces.
- The sidecar sets `net.netfilter.nf_conntrack_tcp_be_liberal=1` and `net.netfilter.nf_conntrack_tcp_loose=1` in the Pod. Without them, the kernel marks the packets of a flow taken over from a peer as INVALID.
- Only IPv4 entries are synchronized. The gateway only NATs IPv4, so IPv6 flows are routed and need no state. On a dual-stack subnet the channel binds to the IPv4 address of `eth0`.
- When `multicastGroup` is empty, the group is derived from the gateway UID, in `239.0.0.0/8`. Two gateways on the same subnet therefore do not exchange state. The default UDP port is `3780`.

### ActiveActive

`ActiveActive` is the default and the existing behavior. Every replica is a next hop of the OVN policy routes and holds every EIP. With conntrack synchronization, a flow survives when its replica fails and the traffic moves to another one.

### ActiveBackup

In `ActiveBackup` mode, `kube-ovn-controller` elects a single active replica:

- A candidate must be Ready, initialized, not terminating, and, when BFD is enabled, seen up by OVN over BFD.
- The current active replica stays active while it is healthy. A replica that recovers does not take the traffic back.
- Otherwise, the oldest healthy replica wins.

The active replica:

- is the only next hop of the OVN policy routes (priority `29200`);
- alone holds the EIPs, so ARP and BGP announce them from one place only;
- carries the annotation `ovn.kubernetes.io/vpc_nat_gw_active: "true"` and `controller.kubernetes.io/pod-deletion-cost: "100"`, so rollouts and scale-downs remove standbys first;
- is reported in `status.activeInstance`.

Standby replicas keep every NAT rule and, with conntrack synchronization, the synchronized conntrack table. They are annotated `ovn.kubernetes.io/vpc_nat_gw_active: "false"`.

When BFD is enabled, the standbys are the next hops of an extra reroute policy at priority `29180`. It sits below the drop policy (`29190`), which has the same matches, so it never carries traffic. It only makes OVN probe the standbys over BFD, so a failover goes to a replica whose path is known to work.

A failover runs in this order:

1. The new active replica adds the EIPs and sends gratuitous ARPs.
2. The OVN policy routes move to the new active replica.
3. The former active replica is demoted: its EIPs are removed.
4. The active replica sends gratuitous ARPs again.

A dead node never delays the failover, since the demotion comes last. A former active replica that cannot be demoted is fenced: its Pod is deleted with a grace period of 0, and an `ActiveInstanceFenced` event is recorded on the gateway.

## Prerequisites

- An HA gateway: `spec.replicas` greater than 1. Replicas of an HA gateway never share a node, so the cluster needs at least as many eligible nodes as replicas.
- An IPv4 or dual-stack gateway subnet for conntrack synchronization.
- The UDP multicast traffic between the replicas must be allowed on the gateway subnet. Check security groups or network policies applied to the gateway Pods.
- BFD is strongly recommended. Without BFD, a failover waits for Kubernetes to mark the Pod NotReady, about 40 seconds after a node failure. With BFD, it takes about one second.
- With BGP, `bgpSpeakerImage` in the `ovn-vpc-nat-config` ConfigMap must point to a `kube-ovn` image of this version or later. An older speaker announces every EIP from every replica, which breaks `ActiveBackup`. The controller regenerates the gateway Deployment from this ConfigMap, so do not edit the image on the Deployment.

## Configuration reference

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `haMode` | string | `ActiveActive` | `ActiveActive` or `ActiveBackup`. `ActiveBackup` requires `replicas > 1`. Can be changed on a live gateway without restarting its Pods. |
| `conntrackSync.enabled` | boolean | `false` | Synchronize conntrack entries between replicas. Requires `replicas > 1`. Changing it recreates the gateway Pods. |
| `conntrackSync.multicastGroup` | string | derived from the gateway UID | IPv4 multicast group, preferably in `239.0.0.0/8`. `224.0.0.0/24` is rejected. |
| `conntrackSync.port` | int32 | `3780` | UDP port of the synchronization channel. |

| Status field | Description |
| :--- | :--- |
| `status.activeInstance` | Name of the active Pod in `ActiveBackup` mode, empty otherwise or when none is elected. |
| `status.conntrackSync.enabled` | Whether conntrack synchronization is configured. |
| `status.conntrackSync.multicastGroup` | Multicast group in use, including a derived one. |
| `status.conntrackSync.port` | UDP port in use. |
| `status.conntrackSync.ready` | Whether the `conntrackd` container is ready on every replica. |

The webhook rejects:

- `conntrackSync.enabled` or `haMode: ActiveBackup` with `replicas` 1 or unset;
- conntrack synchronization on an IPv6-only gateway subnet;
- a `multicastGroup` that is not an IPv4 multicast address, or that is in `224.0.0.0/24`;
- two gateways on the same subnet synchronizing over the same group and port;
- `haMode: ActiveBackup` with BGP graceful restart, through `bgpSpeaker.enableGracefulRestart` or `--graceful-restart` in `bgpSpeaker.extraArgs`. BGP peers would keep the routes of a dead active replica for the restart time.

## Examples

The examples below use the external network `ovn-vpc-external-network` described in [Configuring the External Network](./vpc.en.md#configuring-the-external-network), with VPC NAT gateway support enabled as described in [Enabling the VPC Gateway](./vpc.en.md#enabling-the-vpc-gateway).

### VPC and gateway subnet

BFD on the gateway requires `enableBfd` and a BFD port on the VPC:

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

### ActiveActive with conntrack synchronization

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

### ActiveBackup with conntrack synchronization, BFD and BGP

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

Keep `holdTime` short: it bounds how long a dead active replica stays announced to the BGP peers.

### EIP and NAT rules

EIPs and NAT rules are configured the same way in both modes. The annotation `ovn.kubernetes.io/bgp: "true"` makes the gateway BGP speaker announce the EIP:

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

### Switching the HA mode

The HA mode can be changed on a live gateway without restarting its Pods:

```bash
kubectl patch vpc-nat-gw gw-ab --type merge -p '{"spec":{"haMode":"ActiveActive"}}'
```

- `ActiveActive` to `ActiveBackup`: the controller elects a replica that already holds the EIPs, narrows the routes to it, then removes the EIPs from the other replicas.
- `ActiveBackup` to `ActiveActive`: the controller gives the EIPs back to every replica, routes the traffic to all of them and clears the roles.

Enabling or disabling conntrack synchronization, on the other hand, recreates the gateway Pods:

```bash
kubectl patch vpc-nat-gw gw-aa --type merge -p '{"spec":{"conntrackSync":{"enabled":true}}}'
```

## Verify and debug

The commands below use these variables. Gateway Pods are created in the Namespace of `kube-ovn-controller` (usually `kube-system`) unless `spec.namespace` is set:

```bash
GW=gw-ab
NS=kube-system
POD=$(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o jsonpath='{.items[0].metadata.name}')
```

### Gateway state

The `ConntrackSync` column is shown by default, and `Active` with `-o wide`:

```bash
# kubectl get vpc-nat-gw $GW -o wide
NAME    NAMESPACE   VPC    SUBNET         IPS                              REPLICAS   READY   BFD    CONNTRACKSYNC   ACTIVE                              AGE
gw-ab               vpc1   vpc1-subnet1   10.0.1.2,10.0.1.3,10.0.1.4       3          true    true   true            vpc-nat-gw-gw-ab-6f8b7d9c4-x2k8p   12m
```

Show the mode, the active replica and the synchronization state:

```bash
kubectl get vpc-nat-gw $GW -o jsonpath='{.spec.haMode}{"\n"}{.status.activeInstance}{"\n"}{.status.conntrackSync}{"\n"}'
```

Show the role, node and readiness of each replica. In `ActiveBackup` mode, exactly one replica should be `true`. In `ActiveActive` mode the column is empty:

```bash
kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o custom-columns='NAME:.metadata.name,NODE:.spec.nodeName,ACTIVE:.metadata.annotations.ovn\.kubernetes\.io/vpc_nat_gw_active,COST:.metadata.annotations.controller\.kubernetes\.io/pod-deletion-cost,READY:.status.containerStatuses[*].ready'
```

Elections and fencing are recorded as events on the gateway:

```bash
kubectl get events -A --field-selector involvedObject.kind=VpcNatGateway,involvedObject.name=$GW
```

Follow the controller decisions:

```bash
kubectl -n kube-system logs deploy/kube-ovn-controller | grep -E "nat gw $GW|NAT gateway $GW"
```

### OVN routes and BFD

List the policy routes of the gateway. `29200` carries the traffic and must list the active replica only in `ActiveBackup` mode, or every replica in `ActiveActive` mode. `29190` drops the traffic when no replica is up. `29180` exists only in `ActiveBackup` mode with BFD and lists the standbys:

```bash
kubectl ko nbctl --columns=priority,match,action,nexthops,bfd_sessions find Logical_Router_Policy external_ids:vpc-nat-gateway=$GW
```

Every replica must have a BFD session with status `up`, standbys included. A standby with status `admin_down` cannot be elected:

```bash
kubectl ko nbctl --columns=dst_ip,status find BFD external_ids:vpc-nat-gateway=$GW
```

Check the BFD daemon of a replica:

```bash
kubectl -n $NS exec $POD -c bfdd -- bfdd-control status
```

### EIPs and ARP

In `ActiveBackup` mode, only the active replica holds the EIPs on `net1`. Compare the replicas:

```bash
for p in $(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o name); do
  echo "== $p"
  kubectl -n $NS exec $p -c vpc-nat-gw -- ip -4 addr show dev net1
done
```

Watch the gratuitous ARPs sent during a failover:

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- tcpdump -nni net1 arp
```

If the upstream router still sends traffic to a former active replica, compare the MAC address it has for the EIP with the one of `net1` on the active replica:

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- ip link show net1
```

### BGP announcements

Each speaker announces only the EIPs its replica holds. In `ActiveBackup` mode, only the active replica's speaker must announce them. The speaker reacts to address changes at once, with a periodic reconcile every 5 seconds as a fallback:

```bash
kubectl -n $NS logs $POD -c vpc-nat-gw-speaker --tail=50
```

Check on the BGP peer that each EIP has a single next hop, the `net1` address of the active replica.

### Conntrack synchronization

Check that the sidecar started with the expected group and port. The first log line reads `synchronizing conntrack entries from <ip> over <group>:<port> on eth0`:

```bash
kubectl -n $NS logs $POD -c conntrackd
```

Show the daemon statistics. The `multicast traffic` section should show increasing `bytes sent` and `bytes recv` on each replica, and few or no `msg lost` and `msg malformed`:

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -s
```

Show the entries this replica exports to its peers:

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -i
```

Check that the replicas share the kernel table. Run the same query on every replica: a NATed flow, for example to `1.1.1.1`, must be listed on all of them:

```bash
for p in $(kubectl -n $NS get pod -l app=vpc-nat-gw-$GW -o name); do
  echo "== $p"
  kubectl -n $NS exec $p -c vpc-nat-gw -- conntrack -L -d 1.1.1.1 2>/dev/null
done
```

Compare the table size and the insertion errors. `insert_failed` or `drop` growing on one replica points to entries that cannot be inserted, for example port collisions between two `ActiveActive` replicas SNATing to the same EIP:

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- conntrack -C
kubectl -n $NS exec $POD -c vpc-nat-gw -- conntrack -S
```

Check that `eth0` has joined the multicast group and that synchronization messages flow between the replicas:

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- ip maddr show dev eth0
kubectl -n $NS exec $POD -c vpc-nat-gw -- tcpdump -nni eth0 udp port 3780
```

Check the iptables rules and sysctls that the sidecar installs:

```bash
kubectl -n $NS exec $POD -c vpc-nat-gw -- sh -c 'iptables-save | grep 3780'
kubectl -n $NS exec $POD -c vpc-nat-gw -- sysctl net.netfilter.nf_conntrack_tcp_be_liberal net.netfilter.nf_conntrack_tcp_loose
```

Force a resynchronization: rebuild the internal cache from the kernel table, then ask the peers for their table:

```bash
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -R
kubectl -n $NS exec $POD -c conntrackd -- conntrackd -n
```

### Test a failover

Start a long-lived flow from a VPC Pod to an external address, then delete the active replica:

```bash
kubectl -n ns1 exec -it <vpc-pod> -- ping <external-ip>
```

```bash
ACTIVE=$(kubectl get vpc-nat-gw $GW -o jsonpath='{.status.activeInstance}')
kubectl -n $NS delete pod $ACTIVE
kubectl get vpc-nat-gw $GW -o jsonpath='{.status.activeInstance}{"\n"}' -w
```

`status.activeInstance` should change to another replica within about a second when BFD is enabled. With conntrack synchronization, established TCP connections keep working. To simulate a node failure rather than a Pod deletion, stop the kubelet or power off the node that runs the active replica.

### Common problems

| Symptom | Likely cause | Check |
| :--- | :--- | :--- |
| `status.conntrackSync.ready` is `false` | A `conntrackd` container is not ready, or a replica is missing | `conntrackd` container logs and readiness |
| `conntrackd` exits with `no IPv4 address on sync interface` | The gateway subnet is IPv6 only | Subnet `protocol` |
| `bytes recv` stays at 0 in `conntrackd -s` | Multicast is blocked between the replicas | Security groups and network policies on the gateway Pods, `tcpdump` on `eth0` |
| No active replica, `status.activeInstance` empty | No replica is healthy: not Ready, not initialized, or BFD not `up` | Pod status, `find BFD` output, controller logs |
| Standby BFD sessions stay `admin_down` | The `29180` policy is missing | `find Logical_Router_Policy` output, gateway `bfd.enabled` |
| EIP announced from several replicas in `ActiveBackup` | `bgpSpeakerImage` is older than this feature | Image of the `vpc-nat-gw-speaker` container |
| Gateway rejected with `cannot be used with bgpSpeaker.enableGracefulRestart` | Graceful restart is enabled | Set `enableGracefulRestart: false` and remove `--graceful-restart` from `extraArgs` |
| Established flows reset after a failover | Conntrack synchronization is disabled, or the flow is not IPv4 TCP, UDP or ICMP | `spec.conntrackSync.enabled`, `conntrack -L` on the new active replica |

## Limitations

- conntrackd is built for failover, not for real-time sharing between active replicas. In `ActiveActive` mode, the first reply packet of a flow can be dropped if it reaches a replica before the entry does. TCP retransmits, but single-packet UDP exchanges may fail. Prefer `ActiveBackup` when this matters.
- In `ActiveActive` mode with asymmetric return paths, ICMP echo may fail: the synchronized ICMP ID can differ from the one randomized by `--random-fully` on the replica that NATed the request.
- A former active replica cut off from the API server but still reachable by the routers keeps its EIPs until it is fenced when its node comes back. A short BGP hold time limits the impact.
- Without BFD, a failover waits for Kubernetes to mark the Pod NotReady, about 40 seconds after a node failure.
- Only IPv4 TCP, UDP and ICMP entries are synchronized. Entries of other protocols, such as SCTP, stay local to their replica.
