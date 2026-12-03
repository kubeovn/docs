# Kube-OVN API Reference

Based on the latest version of Kube-OVN, we have compiled a list of CRD resources supported by Kube-OVN, listing the types and meanings of each field of CRD definition for reference.

## Generic Condition Definition

| Property Name | Type | Description |
| --- | --- | --- |
| type | String | Type of status |
| status | String | The value of status, in the range of `True`, `False` or `Unknown` |
| reason | String | The reason for the status change |
| message | String | The specific message of the status change |
| observedGeneration | Int64 | The observed generation of the resource |
| lastUpdateTime | Time | The last time the status was updated |
| lastTransitionTime | Time | Time of last status type change |

In each CRD definition, the Condition field in Status follows the above format, so we explain it in advance.

## Core Network Resources

### Subnet Definition

#### Subnet

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `Subnet` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | SubnetSpec | Subnet specific configuration information |
| status | SubnetStatus | Subnet status information |

##### SubnetSpec

| Property Name | Type | Description |
| --- | --- | --- |
| default | Bool | Whether this subnet is the default subnet |
| vpc | String | The vpc which the subnet belongs to, default is ovn-cluster |
| protocol | String | IP protocol: `IPv4`, `IPv6`, `Dual`, or `Mac` for an Underlay Subnet that allocates only MAC addresses |
| namespaces | []String | The list of namespaces bound to this subnet |
| cidrBlock | String | The range of the subnet, e.g. 10.16.0.0/16 |
| gateway | String | The gateway address of the subnet, the default value is the first available address under the CIDRBlock of the subnet |
| excludeIps | []String | The range of addresses under this subnet that will not be automatically assigned |
| provider | String | Default value is `OVN`. In the case of multiple NICs, the value is `<name>.<namespace>` of the NetworkAttachmentDefinition, Kube-OVN will use this information to find the corresponding subnet resource |
| gatewayType | String | The gateway type in overlay mode, either `distributed` or `centralized` |
| gatewayNode | String | The gateway node when the gateway mode is centralized, node names can be comma-separated |
| gatewayNodeSelectors | []LabelSelector | Selectors to choose gateway nodes |
| natOutgoing | Bool | Whether the outgoing traffic is NAT |
| externalEgressGateway | String | The address of the external gateway. This parameter and the natOutgoing parameter cannot be set at the same time |
| policyRoutingPriority | Uint32 | Policy route priority. Used to control the forwarding of traffic to the external gateway address after the subnet gateway |
| policyRoutingTableID | Uint32 | The TableID of the local policy routing table, should be different for each subnet to avoid conflicts |
| mtu | Uint32 | The MTU size of the subnet |
| private | Bool | Whether the subnet is a private subnet, which denies access to addresses inside the subnet if the subnet is private |
| routed | Bool | Whether to enable routed-subnet mode. Pods use `/32` (IPv4) or `/128` (IPv6) addresses and access the subnet through its gateway; an OVN logical router port is required |
| allowSubnets | []String | If the subnet is a private subnet, the set of addresses that are allowed to access the subnet |
| vlan | String | The name of vlan to which the subnet is bound |
| vips | []String | The virtual-ip parameter information for virtual type lsp on the subnet |
| logicalGateway | Bool | Whether to enable logical gateway |
| disableGatewayCheck | Bool | Whether to skip the gateway connectivity check when creating a pod |
| disableInterConnection | Bool | Whether to enable subnet interconnection across clusters |
| enableDHCP | Bool | Whether to configure dhcp configuration options for lsps belong this subnet |
| dhcpV4Options | String | The DHCP_Options record associated with lsp dhcpv4_options on the subnet |
| dhcpV6Options | String | The DHCP_Options record associated with lsp dhcpv6_options on the subnet |
| enableIPv6RA | Bool | Whether to configure the ipv6_ra_configs parameter for the lrp port of the router connected to the subnet |
| ipv6RAConfigs | String | The ipv6_ra_configs parameter configuration for the lrp port of the router connected to the subnet |
| acls | []Acl | The acls record associated with the logical-switch of the subnet |
| allowEWTraffic | Bool | Whether to allow east-west traffic |
| natOutgoingPolicyRules | []NatOutgoingPolicyRule | NAT outgoing policy rules |
| u2oInterconnectionIP | String | The IP address used for Underlay/Overlay interconnection |
| u2oInterconnection | Bool | Whether to enable interconnection mode for Overlay/Underlay |
| u2oFeatures | U2OFeatures | Feature configurations for underlay to overlay interconnection |
| enableLb | *Bool | Whether the logical-switch of the subnet is associated with load-balancer records |
| enableEcmp | Bool | Centralized subnet, whether to enable ECMP routing |
| enableMulticastSnoop | Bool | Whether to enable multicast snooping |
| enableExternalLBAddress | Bool | Whether to enable external load balancer addresses |
| routeTable | String | Route table name |
| namespaceSelectors | []LabelSelector | Namespace selectors |
| nodeNetwork | String | Node network name for underlay |

###### U2OFeatures

| Property Name | Type | Description |
| --- | --- | --- |
| overlayOnlyRouting | Bool | Whether only overlay CIDRs use U2O routing |

###### Acl

| Property Name | Type | Description |
| --- | --- | --- |
| direction | String | Restrict the direction of acl, which value is `from-lport` or `to-lport` |
| priority | Int | Acl priority, in the range 0 to 32767 |
| match | String | Acl rule match expression |
| action | String | The action of the rule, which value is in the range of `allow-related`, `allow-stateless`, `allow`, `drop`, `reject` |

###### NatOutgoingPolicyRule

| Property Name | Type | Description |
| --- | --- | --- |
| match | NatOutGoingPolicyMatch | Match conditions |
| action | String | Action |

###### NatOutGoingPolicyMatch

| Property Name | Type | Description |
| --- | --- | --- |
| srcIPs | String | Source IP address range |
| dstIPs | String | Destination IP address range |

##### SubnetStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []SubnetCondition | Subnet status change information, refer to the beginning of the document for the definition of Condition |
| v4availableIPs | BigInt | Number of available IPv4 IPs (big integer; supports counts that exceed float64 precision under large IPv6 ranges) |
| v4availableIPrange | String | The available range of IPv4 addresses on the subnet |
| v4usingIPs | BigInt | Number of used IPv4 IPs |
| v4usingIPrange | String | Used IPv4 address ranges on the subnet |
| v6availableIPs | BigInt | Number of available IPv6 IPs |
| v6availableIPrange | String | The available range of IPv6 addresses on the subnet |
| v6usingIPs | BigInt | Number of used IPv6 IPs |
| v6usingIPrange | String | Used IPv6 address ranges on the subnet |
| activateGateway | String | The currently working gateway node in centralized subnet of master-backup mode |
| dhcpV4OptionsUUID | String | The DHCP_Options record identifier associated with the lsp dhcpv4_options on the subnet |
| dhcpV6OptionsUUID | String | The DHCP_Options record identifier associated with the lsp dhcpv6_options on the subnet |
| u2oInterconnectionIP | String | The IP address used for interconnection when Overlay/Underlay interconnection mode is enabled |
| u2oInterconnectionMAC | String | The MAC address used for interconnection when Overlay/Underlay interconnection mode is enabled |
| u2oInterconnectionVPC | String | The associated VPC when Overlay/Underlay interconnection mode is enabled |
| natOutgoingPolicyRules | []NatOutgoingPolicyRuleStatus | NAT outgoing policy rules status |
| gatewayMAC | String | The MAC address of the subnet's logical router port |
| mcastQuerierIP | String | The IP address of the multicast querier |
| mcastQuerierMAC | String | The MAC address of the multicast querier |

### IP Definition

#### IP

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources are kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource have the value `IP` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IPSpec | IP specific configuration information |

##### IPSpec

| Property Name | Type | Description |
| --- | --- | --- |
| podName | String | Pod name which assigned with this IP |
| namespace | String | The name of the namespace where the pod is bound |
| subnet | String | The subnet which the ip belongs to |
| attachSubnets | []String | The name of the other subnets attached to this primary IP (field deprecated) |
| nodeName | String | The name of the node where the pod is bound |
| ipAddress | String | IP address, in `v4IP,v6IP` format for dual-stack cases |
| v4IpAddress | String | IPv4 IP address |
| v6IpAddress | String | IPv6 IP address |
| attachIps | []String | Other IP addresses attached to this primary IP (field is deprecated) |
| macAddress | String | The MAC address of the bound pod |
| attachMacs | []String | Other MAC addresses attached to this primary IP (field deprecated) |
| containerID | String | The Container ID corresponding to the bound pod |
| podType | String | Special workload pod, can be `StatefulSet`, `VirtualMachine` or empty |

### Vpc Definition

#### Vpc

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `Vpc` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VpcSpec | Vpc specific configuration information |
| status | VpcStatus | Vpc status information |

##### VpcSpec

| Property Name | Type | Description |
| --- | --- | --- |
| defaultSubnet | String | Default subnet name |
| namespaces | []String | List of namespaces bound by Vpc |
| staticRoutes | []StaticRoute | Static route configuration |
| policyRoutes | []PolicyRoute | Policy route configuration |
| vpcPeerings | []VpcPeering | VPC peering configuration |
| enableExternal | Bool | Whether to enable external connection |
| extraExternalSubnets | []String | Extra external subnets |
| enableBfd | Bool | Whether to enable BFD (Bidirectional Forwarding Detection) |
| bfdPort | BFDPort | BFD port configuration |

###### StaticRoute

| Property Name | Type | Description |
| --- | --- | --- |
| policy | String | Route policy |
| cidr | String | Destination CIDR |
| nextHopIP | String | Next hop IP address |
| ecmpMode | String | ECMP mode |
| bfdId | String | BFD ID |
| routeTable | String | Route table name |

###### PolicyRoute

| Property Name | Type | Description |
| --- | --- | --- |
| priority | Int | Policy route priority |
| match | String | Match conditions |
| action | String | Action, can be `allow`, `drop`, `reroute` |
| nextHopIP | String | Next hop IP address for rerouting (required only when action is reroute) |

###### VpcPeering

| Property Name | Type | Description |
| --- | --- | --- |
| remoteVpc | String | Remote VPC name |
| localConnectIP | String | Required. One or more local peering endpoint IP addresses with CIDRs, separated by commas, for example `169.254.0.1/30` or `169.254.0.1/30,fd00::1/64`; each endpoint CIDR should match the corresponding remote endpoint and should not overlap an existing subnet. |

###### BFDPort

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Bool | Whether BFD is enabled |
| ip | String | IP address of the BFD port |
| nodeSelector | LabelSelector | Node selector for selecting nodes to host the BFD LRP |

###### BFDPortStatus

| Property Name | Type | Description |
| --- | --- | --- |
| name | String | BFD port name |
| ip | String | BFD port IP address |
| nodes | []String | Nodes where BFD port is deployed |

##### VpcStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []VpcCondition | Vpc status change information, refer to the beginning of the document for the definition of Condition |
| standby | Bool | Whether this is a standby VPC |
| default | Bool | Whether this is the default VPC |
| defaultLogicalSwitch | String | Default logical switch name |
| router | String | Associated router name |
| tcpLoadBalancer | String | TCP load balancer name |
| udpLoadBalancer | String | UDP load balancer name |
| sctpLoadBalancer | String | SCTP load balancer name |
| tcpSessionLoadBalancer | String | TCP session load balancer name |
| udpSessionLoadBalancer | String | UDP session load balancer name |
| sctpSessionLoadBalancer | String | SCTP session load balancer name |
| subnets | []String | List of subnets under the VPC |
| vpcPeerings | []String | List of VPC peerings |
| enableExternal | Bool | Whether external connection is enabled |
| extraExternalSubnets | []String | Extra external subnets |
| enableBfd | Bool | Whether BFD is enabled |
| bfdPort | BFDPortStatus | BFD port status |

## Underlay Network Configuration

### Vlan

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all instances of this resource will be kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `Vlan` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VlanSpec | Vlan specific configuration information |
| status | VlanStatus | Vlan status information |

#### VlanSpec

| Property Name | Type | Description |
| --- | --- | --- |
| vlanId | Int | Deprecated, use id instead |
| providerInterfaceName | String | Deprecated, use provider instead |
| id | Int | Vlan tag number, in the range of 0~4095, immutable after creation |
| provider | String | The name of the ProviderNetwork to which the vlan is bound, immutable after creation |

#### VlanStatus

| Property Name | Type | Description |
| --- | --- | --- |
| subnets | []String | The list of subnets to which the vlan is bound |
| conflict | Bool | Whether there is a conflict |
| conditions | []VlanCondition | Vlan status change information, refer to the beginning of the document for the definition of Condition |

### ProviderNetwork

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources are kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `ProviderNetwork` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | ProviderNetworkSpec | ProviderNetwork specific configuration information |
| status | ProviderNetworkStatus | ProviderNetwork status information |

#### ProviderNetworkSpec

| Property Name | Type | Description |
| --- | --- | --- |
| defaultInterface | String | The name of the NIC interface used by default for this bridge network |
| customInterfaces | []CustomInterface | The special NIC configuration used by this bridge network |
| nodeSelector | LabelSelector | Select nodes for creating OVS bridges based on node labels, supports matchLabels and matchExpressions (once nodeSelector is used, excludeNodes will no longer take effect) |
| excludeNodes | []String | The names of the nodes that will not be bound to this bridge network |
| exchangeLinkName | Bool | Whether to exchange the bridge NIC and the corresponding OVS bridge name |
| autoCreateVlanSubinterfaces | Bool | Whether to automatically create VLAN subinterfaces |

##### CustomInterface

| Property Name | Type | Description |
| --- | --- | --- |
| interface | String | NIC interface name used for underlay |
| nodes | []String | List of nodes using the custom NIC interface |

#### ProviderNetworkStatus

| Property Name | Type | Description |
| --- | --- | --- |
| ready | Bool | Whether the current bridge network is in the ready state |
| readyNodes | []String | The name of the node whose bridge network is ready |
| notReadyNodes | []String | The name of the node whose bridge network is not ready |
| vlans | []String | The name of the vlan to which the bridge network is bound |
| conditions | []ProviderNetworkCondition | ProviderNetwork status change information, refer to the beginning of the document for the definition of Condition |

## Security Configuration

### SecurityGroup

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `SecurityGroup` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | SecurityGroupSpec | SecurityGroup specific configuration information |
| status | SecurityGroupStatus | SecurityGroup status information |

#### SecurityGroupSpec

| Property Name | Type | Description |
| --- | --- | --- |
| ingressRules | []SecurityGroupRule | Ingress security group rules |
| egressRules | []SecurityGroupRule | Egress security group rules |
| allowSameGroupTraffic | Bool | Whether to allow traffic within the same security group |
| tier | Int | ACL tier to which the rules are added |

##### SecurityGroupRule

| Property Name | Type | Description |
| --- | --- | --- |
| ipVersion | String | IP version, can be `ipv4` or `ipv6` |
| protocol | SgProtocol | Protocol type, can be `all`, `icmp`, `tcp` or `udp` |
| priority | Int | Rule priority, range 1-16384, smaller value means higher priority |
| remoteType | SgRemoteType | Remote type, can be `address` or `securityGroup` |
| remoteAddress | String | Remote address |
| remoteSecurityGroup | String | Remote security group name |
| portRangeMin | Int | Port range minimum value, minimum value is 1 |
| portRangeMax | Int | Port range maximum value, maximum value is 65535 |
| localAddress | String | Local address or CIDR |
| sourcePortRangeMin | Int | Source port range minimum value, minimum value is 1 |
| sourcePortRangeMax | Int | Source port range maximum value, maximum value is 65535 |
| policy | SgPolicy | Policy action, can be `allow`, `pass` or `drop` |

#### SecurityGroupStatus

| Property Name | Type | Description |
| --- | --- | --- |
| portGroup | String | Associated port group |
| allowSameGroupTraffic | Bool | Whether traffic within the same security group is allowed |
| ingressMd5 | String | MD5 value of ingress rules |
| egressMd5 | String | MD5 value of egress rules |
| ingressLastSyncSuccess | Bool | Whether the last sync of ingress rules was successful |
| egressLastSyncSuccess | Bool | Whether the last sync of egress rules was successful |

## Load Balancing and Virtual IP

### Vip

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `Vip` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VipSpec | Vip specific configuration information |
| status | VipStatus | Vip status information |

#### VipSpec

| Property Name | Type | Description |
| --- | --- | --- |
| namespace | String | The namespace to which the VIP belongs |
| subnet | String | The subnet to which the VIP belongs |
| type | String | VIP type |
| v4ip | String | IPv4 address |
| v6ip | String | IPv6 address |
| macAddress | String | MAC address |
| selector | []String | Selector |
| attachSubnets | []String | List of attached subnets |

#### VipStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []VipCondition | VIP status change information, refer to the beginning of the document for the definition of Condition |
| type | String | VIP type |
| v4ip | String | IPv4 address |
| v6ip | String | IPv6 address |
| mac | String | MAC address |
| selector | []String | Selected Pod names |

### SwitchLBRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `SwitchLBRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | SwitchLBRuleSpec | SwitchLBRule specific configuration information |
| status | SwitchLBRuleStatus | SwitchLBRule status information |

#### SwitchLBRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| vip | String | Virtual IP address |
| namespace | String | Namespace |
| selector | []String | Backend selector |
| endpoints | []String | List of backend endpoints |
| sessionAffinity | String | Session affinity |
| ports | []SwitchLBRulePort | Port configuration |

##### SwitchLBRulePort

| Property Name | Type | Description |
| --- | --- | --- |
| name | String | Port name |
| port | Int32 | Port number |
| targetPort | Int32 | Target port number |
| protocol | String | Protocol type |

#### SwitchLBRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []SwitchLBRuleCondition | SwitchLBRule status change information, refer to the beginning of the document for the definition of Condition |
| ports | String | SwitchLBRule port information |
| service | String | SwitchLBRule service name |

### RouterLBRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `RouterLBRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | RouterLBRuleSpec | RouterLBRule specific configuration information |
| status | RouterLBRuleStatus | RouterLBRule status information |

#### RouterLBRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| ovnEip | String | Associated OVN EIP name |
| vpc | String | VPC |
| namespace | String | Namespace |
| selector | []String | Backend selector |
| endpoints | []String | Backend endpoint list |
| sessionAffinity | String | Session affinity |
| ports | []RouterLBRulePort | Port configuration |

##### RouterLBRulePort

| Property Name | Type | Description |
| --- | --- | --- |
| name | String | Port name |
| port | Int32 | Port number |
| targetPort | Int32 | Target port number |
| protocol | String | Protocol type |

#### RouterLBRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []RouterLBRuleCondition | RouterLBRule status change information, refer to the beginning of the document for the definition of Condition |
| ports | String | RouterLBRule port information |
| service | String | RouterLBRule service name |

## QoS and IP Pool Management

### QoSPolicy

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `QoSPolicy` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | QoSPolicySpec | QoSPolicy specific configuration information |

#### QoSPolicySpec

| Property Name | Type | Description |
| --- | --- | --- |
| bandwidthLimitRules | QoSPolicyBandwidthLimitRules | Bandwidth limit rules |
| shared | Bool | Whether it is a shared policy |
| bindingType | QoSPolicyBindingType | Binding type, can be `EIP` or `NATGW` |

##### QoSPolicyBandwidthLimitRule

| Property Name | Type | Description |
| --- | --- | --- |
| name | String | Rule name |
| interface | String | Interface name |
| rateMax | String | Maximum rate in Mbps (e.g., `100` or `0.5` for 500Kbps) |
| burstMax | String | Maximum burst in MB (e.g., `10` or `0.5` for 500KB) |
| priority | Int | Rule priority |
| direction | QoSPolicyRuleDirection | Traffic direction, can be `ingress` or `egress` |
| matchType | QoSPolicyRuleMatchType | Match type, currently `ip` |
| matchValue | String | Match value |

#### QoSPolicyStatus

| Property Name | Type | Description |
| --- | --- | --- |
| bandwidthLimitRules | QoSPolicyBandwidthLimitRules | Active bandwidth limit rules |
| shared | Bool | Whether the QoS policy is shared |
| bindingType | QoSPolicyBindingType | Binding type |
| conditions | []Condition | QoSPolicy status change information |

### IPPool

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `IPPool` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IPPoolSpec | IPPool specific configuration information |
| status | IPPoolStatus | IPPool status information |

#### IPPoolSpec

| Property Name | Type | Description |
| --- | --- | --- |
| subnet | String | Subnet |
| namespaces | []String | Namespaces where the IPPool is eligible for automatic selection; does not restrict Pods that explicitly name the IPPool |
| ips | []String | IP addresses or CIDR ranges in the pool; mutually exclusive with ipCount |
| ipCount | Int32 | Number of addresses to pick automatically from the subnet's free addresses (a dual-stack subnet yields ipCount IPv4 plus ipCount IPv6 addresses); range 1-32; mutually exclusive with ips |
| enableAddressSet | Bool | Whether to create an AddressSet for policy-based routing and ACL |

#### IPPoolStatus

| Property Name | Type | Description |
| --- | --- | --- |
| v4AvailableIPs | BigInt | Number of available IPv4 addresses |
| v4AvailableIPRange | String | Available IPv4 address range |
| v4UsingIPs | BigInt | Number of used IPv4 addresses |
| v4UsingIPRange | String | Used IPv4 address range |
| v6AvailableIPs | BigInt | Number of available IPv6 addresses |
| v6AvailableIPRange | String | Available IPv6 address range |
| v6UsingIPs | BigInt | Number of used IPv6 addresses |
| v6UsingIPRange | String | Used IPv6 address range |
| ips | []String | IP addresses the pool currently consists of, in allocation order |
| conditions | []IPPoolCondition | IP pool status change information, refer to the beginning of the document for the definition of Condition |

## NAT and Elastic IP Management

### IptablesEIP

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `IptablesEIP` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IptablesEIPSpec | IptablesEIP specific configuration information |
| status | IptablesEIPStatus | IptablesEIP status information |

#### IptablesEIPSpec

| Property Name | Type | Description |
| --- | --- | --- |
| v4ip | String | IPv4 address |
| v6ip | String | IPv6 address |
| macAddress | String | MAC address |
| natGwDp | String | NAT gateway data path |
| qosPolicy | String | QoS policy |
| externalSubnet | String | External subnet |
| namespace | String | Namespace of the NAT gateway workload (Deployment or StatefulSet) and Pod; when empty, inferred from the referenced VpcNatGateway or the controller Namespace; when set, it must match the gateway's effective Namespace |

#### IptablesEIPStatus

| Property Name | Type | Description |
| --- | --- | --- |
| ready | Bool | Whether IptablesEIP is configured successfully |
| ip | String | IP address used by IptablesEIP, currently only supports IPv4 address |
| redo | String | IptablesEIP CRD creation or update time |
| nat | String | IptablesEIP usage type, can be `fip`, `snat` or `dnat` |
| qosPolicy | String | QoS policy name |
| conditions | []IptablesEIPCondition | IptablesEIP status change information, refer to the beginning of the document for the definition of Condition |

### OvnEip

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `OvnEip` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | OvnEipSpec | OvnEip specific configuration information |
| status | OvnEipStatus | OvnEip status information |

#### OvnEipSpec

| Property Name | Type | Description |
| --- | --- | --- |
| externalSubnet | String | External subnet |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |
| macAddress | String | MAC address |
| type | String | Type, can be lrp, lsp or nat |

#### OvnEipStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []OvnEipCondition | OvnEip status change information |
| type | String | OVN EIP type |
| nat | String | NAT configuration status |
| ready | Bool | Whether the EIP is ready |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |
| macAddress | String | MAC address |

### IptablesFIPRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `IptablesFIPRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IptablesFIPRuleSpec | IptablesFIPRule specific configuration information |

#### IptablesFIPRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| eip | String | Elastic IP address |
| internalIP | String | Internal IP address |

#### IptablesFIPRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []IptablesFIPRuleCondition | IptablesFIPRule status change information |
| ready | Bool | Whether the FIP rule is ready |
| v4ip | String | IPv4 EIP address |
| v6ip | String | IPv6 EIP address |
| natGwDp | String | NAT gateway data path |
| redo | String | IptablesFIPRule redo status |
| internalIP | String | Internal IP address |

### OvnFip

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `OvnFip` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | OvnFipSpec | OvnFip specific configuration information |
| status | OvnFipStatus | OvnFip status information |

#### OvnFipSpec

| Property Name | Type | Description |
| --- | --- | --- |
| ovnEip | String | Associated OVN EIP |
| ipType | String | IP type, can be vip or ip |
| ipName | String | IP name |
| vpc | String | VPC |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |
| type | String | Type, can be distributed or centralized |

#### OvnFipStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []OvnFipCondition | OvnFip status change information |
| ready | Bool | Whether the FIP rule is ready |
| vpc | String | VPC |
| v4Eip | String | IPv4 EIP address |
| v6Eip | String | IPv6 EIP address |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |
| macAddress | String | MAC address |

### IptablesDnatRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `IptablesDnatRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IptablesDnatRuleSpec | IptablesDnatRule specific configuration information |

#### IptablesDnatRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| eip | String | Elastic IP address; optional when clusterIP is set |
| clusterIP | String | Kubernetes Service ClusterIP for traffic from within the VPC |
| externalPort | String | External port |
| protocol | String | Protocol type |
| internalIP | String | Internal IP address |
| internalPort | String | Internal port |
| type | String | DNAT rule type, `exclusive` (default) or `share` (load-balanced) |
| sessionAffinity | String | Session affinity, only for share type, can be `""` (none) or `ClientIP` |
| sessionAffinityTimeoutSeconds | Int32 | ClientIP session affinity timeout in seconds, default 10800 (3h) |

#### IptablesDnatRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []IptablesDnatRuleCondition | IptablesDnatRule status change information |
| ready | Bool | Whether the DNAT rule is ready |
| v4ip | String | IPv4 EIP address |
| v6ip | String | IPv6 EIP address |
| natGwDp | String | NAT gateway data path |
| redo | String | IptablesDnatRule redo status |
| protocol | String | Protocol type |
| internalIP | String | Internal IP address |
| internalPort | String | Internal port |
| externalPort | String | External port |

### OvnDnatRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `OvnDnatRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | OvnDnatRuleSpec | OvnDnatRule specific configuration information |
| status | OvnDnatRuleStatus | OvnDnatRule status information |

#### OvnDnatRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| ovnEip | String | Associated OVN EIP |
| ipType | String | IP type, can be vip or ip |
| ipName | String | IP name |
| internalPort | String | Internal port |
| externalPort | String | External port |
| protocol | String | Protocol type |
| vpc | String | VPC |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |

#### OvnDnatRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| vpc | String | VPC |
| v4Eip | String | IPv4 EIP address |
| v6Eip | String | IPv6 EIP address |
| externalPort | String | External port |
| v4Ip | String | IPv4 address |
| v6Ip | String | IPv6 address |
| internalPort | String | Internal port |
| protocol | String | Protocol type |
| ipName | String | IP name |
| ready | Bool | Whether DNAT rule is configured successfully |
| conditions | []OvnDnatRuleCondition | OVN DNAT rule status change information, refer to the beginning of the document for the definition of Condition |

### IptablesSnatRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `IptablesSnatRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | IptablesSnatRuleSpec | IptablesSnatRule specific configuration information |

#### IptablesSnatRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| eip | String | Elastic IP address |
| internalCIDR | String | Internal CIDR range |

#### IptablesSnatRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []IptablesSnatRuleCondition | IptablesSnatRule status change information |
| ready | Bool | Whether the SNAT rule is ready |
| v4ip | String | IPv4 EIP address |
| v6ip | String | IPv6 EIP address |
| natGwDp | String | NAT gateway data path |
| redo | String | IptablesSnatRule redo status |
| internalCIDR | String | Internal CIDR range |

### OvnSnatRule

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `OvnSnatRule` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | OvnSnatRuleSpec | OvnSnatRule specific configuration information |
| status | OvnSnatRuleStatus | OvnSnatRule status information |

#### OvnSnatRuleSpec

| Property Name | Type | Description |
| --- | --- | --- |
| ovnEip | String | Associated OVN EIP |
| vpcSubnet | String | VPC subnet |
| ipName | String | IP name |
| vpc | String | VPC |
| v4IpCidr | String | IPv4 CIDR range |
| v6IpCidr | String | IPv6 CIDR range |

#### OvnSnatRuleStatus

| Property Name | Type | Description |
| --- | --- | --- |
| conditions | []OvnSnatRuleCondition | OvnSnatRule status change information |
| ready | Bool | Whether the SNAT rule is ready |
| vpc | String | VPC |
| v4Eip | String | IPv4 EIP address |
| v6Eip | String | IPv6 EIP address |
| v4IpCidr | String | IPv4 CIDR range |
| v6IpCidr | String | IPv6 CIDR range |

## VPC Advanced Features

### VpcNatGateway

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `VpcNatGateway` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VpcNatGatewaySpec | VpcNatGateway specific configuration information |
| status | VpcNatGatewayStatus | VpcNatGateway status information |

#### VpcNatGatewaySpec

| Property Name | Type | Description |
| --- | --- | --- |
| vpc | String | VPC name where the VPC gateway Pod is located |
| subnet | String | Subnet name where the VPC gateway Pod belongs |
| namespace | String | Namespace where the VPC gateway workload (Deployment or StatefulSet) and Pod are created; defaults to the controller Namespace when empty; immutable after creation |
| externalSubnets | []String | List of external subnets |
| lanIp | String | Optional LAN IP. In non-HA mode, leave empty for dynamic allocation; the observed address is persisted here. Ignored in HA mode. |
| replicas | Int32 | Number of gateway replicas. Defaults to 1 when omitted; values greater than 1 use a Deployment for high availability. |
| selector | []String | Standard Kubernetes Selector matching information |
| tolerations | []Toleration | Standard Kubernetes toleration information |
| affinity | Affinity | Standard Kubernetes affinity configuration |
| qosPolicy | String | QoS policy name |
| bgpSpeaker | VpcBgpSpeaker | BGP speaker configuration |
| bfd | VpcNatGatewayBFDConfig | BFD health monitoring configuration (HA mode) |
| internalSubnets | []String | Internal subnets by name for OVN route injection |
| internalCIDRs | []String | Internal CIDRs for OVN route injection |
| routes | []Route | Route configuration list |
| noDefaultEIP | Bool | Whether to disable default EIP assignment |
| annotations | map[String]String | User-defined annotations for the StatefulSet Pod template (only effective at creation time) |

##### VpcBgpSpeaker

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Bool | Whether to enable BGP speaker |
| asn | Uint32 | Local autonomous system number |
| remoteAsn | Uint32 | Remote autonomous system number |
| neighbors | []String | BGP neighbor list |
| holdTime | Duration | BGP hold time |
| routerId | String | BGP router ID |
| password | String | BGP authentication password |
| enableGracefulRestart | Bool | Whether to enable graceful restart |
| extraArgs | []String | Additional arguments list |

##### VpcNatGatewayBFDConfig

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Bool | Whether to enable BFD health monitoring. Enable `spec.bfdPort.enabled` on the VPC |
| minRX | Int32 | BFD minimum receive interval in milliseconds, default 1000 |
| minTX | Int32 | BFD minimum transmit interval in milliseconds, default 1000 |
| multiplier | Int32 | BFD detection multiplier, default 3 |

##### Route

| Property Name | Type | Description |
| --- | --- | --- |
| cidr | String | Route destination CIDR |
| nextHopIP | String | Next hop IP address |

#### VpcNatGatewayStatus

| Property Name | Type | Description |
| --- | --- | --- |
| qosPolicy | String | QoS policy name |
| externalSubnets | []String | List of external subnets |
| selector | []String | Standard Kubernetes Selector matching information |
| tolerations | []Toleration | Standard Kubernetes toleration information |
| affinity | Affinity | Standard Kubernetes affinity configuration |
| lanIp | String | Observed LAN address. In HA mode, observed addresses are sorted and joined with commas. |
| replicas | Int32 | Configured `spec.replicas` value. When `spec.replicas` is omitted, the workload uses one effective replica while this status field may remain 0. |
| ready | Bool | Whether the gateway workload is ready. |
| workload | VpcNatWorkload | Associated workload information |
| internalSubnets | []String | Configured internal subnets |
| internalCIDRs | []String | Configured internal CIDRs |

##### VpcNatWorkload

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | API version of the workload |
| kind | String | Kind of the workload, e.g. `Deployment` or `StatefulSet` |
| name | String | Workload name |
| nodes | []String | Nodes currently hosting the gateway instances |

`VpcNatGateway.spec.lanIp` may be left empty. In single-replica mode, the controller allocates an address dynamically and persists the observed value to `spec.lanIp`; the field is immutable after persistence. When `spec.replicas` is greater than 1, each replica allocates its own address and `spec.lanIp` cannot pin an address. `status.lanIp` records the observed addresses as one address in single-replica mode or a sorted comma-separated list in HA mode; `status.replicas` reflects the configured `spec.replicas` value, while `status.ready` reports whether the gateway workload is ready. When `spec.replicas` is omitted, the workload uses one effective replica but `status.replicas` may remain 0.

### VpcEgressGateway

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `VpcEgressGateway` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VpcEgressGatewaySpec | VpcEgressGateway specific configuration information |
| status | VpcEgressGatewayStatus | VpcEgressGateway status information |

#### VpcEgressGatewaySpec

| Property Name | Type | Description |
| --- | --- | --- |
| vpc | String | Optional. The VPC the gateway belongs to. The default VPC is used when unspecified |
| bgpConf | String | Optional. Name of a cluster-scoped `BgpConf` resource used to advertise egress routes |
| evpnConf | String | Optional. Name of a cluster-scoped `EvpnConf` resource used in EVPN scenarios |
| replicas | Int32 | Number of gateway replicas. Defaults to 1 |
| prefix | String | Optional. Name prefix for the workload. The final name is `<prefix><veg-name>` |
| image | String | Optional. Image used by the workload. Falls back to the kube-ovn-controller default when unspecified |
| internalSubnet | String | Subnet used by the gateway Pods inside the VPC. Uses the VPC default subnet when omitted. In non-primary CNI mode, its provider must be `<nad-name>.<nad-namespace>.ovn`, and the referenced NetworkAttachmentDefinition must exist |
| externalSubnet | String | Subnet of the gateway external NIC. Required in `Attachment` mode. When SNAT is enabled, the source address seen outside is allocated from this subnet |
| externalNetworkMode | String | External network mode, `Attachment` (default, uses externalSubnet) or `PrimaryCNI` (uses pod's primary network); immutable after creation |
| internalIPs | []String | Addresses used by the gateway Pods inside the VPC. Provide at least as many as the replica count. In dual-stack mode, each entry takes the form `v4,v6` |
| externalIPs | []String | Addresses used by the gateway external NIC. Traffic selected by `selectors`, and policies with `snat: true`, is seen outside from these addresses. With `snat: false`, the outside still sees the original Pod address. Provide at least as many as the replica count. In dual-stack mode, each entry takes the form `v4,v6` |
| internalIPPool | String | Optional. Name of an `IPPool` used to allocate internal addresses. Its subnet must match `internalSubnet`; mutually exclusive with `internalIPs` |
| externalIPPool | String | Optional. Name of an `IPPool` used to allocate external addresses. Its subnet must match `externalSubnet`; mutually exclusive with `externalIPs` |
| selectors | []VpcEgressGatewaySelector | Pods that leave through this gateway. The outside sees the gateway external IP. A selector entry with neither `namespaceSelector` nor `podSelector` selects every allocated non-host-network Pod in the VPC. Omitting `selectors` does not select Pods by label. Use `policies` in non-primary CNI mode |
| trafficPolicy | String | `Cluster` spreads selected traffic across healthy replicas. `Local` prefers the replica on the Pod's node and applies only to the default VPC |
| podAntiAffinity | String | Pod anti-affinity mode, `Required` (default, spread across nodes) or `Preferred` (allow co-location) |
| bfd | VpcEgressGatewayBFDConfig | Settings for moving traffic away from a failed gateway replica |
| policies | []VpcEgressGatewayPolicy | Select outbound traffic by subnet or source address range. At least one of `policies` or `selectors` is required; either can be used alone |
| nodeSelector | []VpcEgressGatewayNodeSelector | Optional. Node selector for the workload |
| tolerations | []Toleration | Optional. Standard Kubernetes tolerations |
| priorityClassName | String | Optional. PriorityClass name applied to the workload pods |
| resources | ResourceRequirements | Optional. Container resource limits; the controller uses defaults when unspecified |
| bandwidth | BandwidthLimit | Optional. Per-replica ingress/egress bandwidth limit, expressed as integer Mbps or a supported bit-rate quantity |
| observability | VpcEgressGatewayObservability | Optional. Native interface metrics, conntrack metrics, JSON flow logs, and ServiceMonitor metadata. All capabilities default to disabled |

##### VpcEgressGatewaySelector

| Property Name | Type | Description |
| --- | --- | --- |
| namespaceSelector | LabelSelector | Namespace label selector |
| podSelector | LabelSelector | Pod label selector |

##### VpcEgressGatewayBFDConfig

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Boolean | Moves traffic from a failed replica to the remaining replicas. Enable `bfdPort` on the VPC first. The check only watches the gateway replicas. Defaults to false |
| minRX | Int32 | Minimum BFD receive interval (ms). Defaults to 1000 |
| minTX | Int32 | Minimum BFD transmit interval (ms). Defaults to 1000 |
| multiplier | Int32 | BFD detection multiplier. Defaults to 3 |

##### VpcEgressGatewayPolicy

| Property Name | Type | Description |
| --- | --- | --- |
| snat | Boolean | Whether the outside sees the gateway external IP. `true` shows the gateway external IP. `false` keeps the original Pod IP. Defaults to false |
| ipBlocks | []String | Source address ranges whose outbound traffic leaves through this gateway. With `snat` set to true, the external network sees the gateway external IP. With `snat` set to false, it still sees the original Pod IP |
| subnets | []String | Subnet names whose Pods leave through this gateway. The result is the same as writing that subnet's current CIDR in `ipBlocks`. The address seen outside follows this policy's `snat` setting. If the subnet does not exist or is not ready, the gateway does not become ready |

##### VpcEgressGatewayNodeSelector

| Property Name | Type | Description |
| --- | --- | --- |
| matchLabels | map[String]String | Label match map |
| matchExpressions | []NodeSelectorRequirement | Label match expressions |
| matchFields | []NodeSelectorRequirement | Field match expressions |

##### BandwidthLimit

| Property Name | Type | Description |
| --- | --- | --- |
| ingress | Int64 or String | Limit for traffic entering the VPC from the external network. Integers and numeric strings are Mbps; quantities use `M`, `Mi`, `G`, or `Gi` bits per second |
| egress | Int64 or String | Limit for traffic leaving the VPC for the external network. Integers and numeric strings are Mbps; quantities use `M`, `Mi`, `G`, or `Gi` bits per second |

##### VpcEgressGatewayObservability

Kubernetes 1.29 or later is required. For runtime behavior, metrics, flow-log schema, and operational limits, see [VPC Egress Gateway Observability](../vpc/vpc-egress-gateway-observability.en.md).

| Property Name | Type | Description |
| --- | --- | --- |
| resources | ResourceRequirements | Optional. Observer sidecar resources. Defaults to requests of `20m` CPU and `64Mi` memory and limits of `200m` CPU and `256Mi` memory |
| interfaceMetrics | VpcEgressGatewayObservabilityFeature | Interface metrics collector configuration |
| conntrack | VpcEgressGatewayConntrackObservability | Conntrack metrics and flow-log configuration |
| serviceMonitor | VpcEgressGatewayServiceMonitor | Metadata merged into the per-gateway ServiceMonitor |

##### VpcEgressGatewayObservabilityFeature

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Boolean | Whether the feature is enabled. Defaults to false |

##### VpcEgressGatewayConntrackObservability

| Property Name | Type | Description |
| --- | --- | --- |
| metrics | VpcEgressGatewayObservabilityFeature | Low-cardinality NAT conntrack metrics configuration |
| log | VpcEgressGatewayConntrackLog | JSON Lines NAT flow-log configuration |

##### VpcEgressGatewayConntrackLog

| Property Name | Type | Description |
| --- | --- | --- |
| enabled | Boolean | Whether JSON flow logging to the observer container standard output is enabled. Defaults to false |
| events | []String | Optional. Lifecycle events to emit: `start` and/or `end`. Both are emitted when omitted |
| rateLimit | VpcEgressGatewayConntrackLogRateLimit | Per-Pod flow-log rate limit |
| filters | VpcEgressGatewayConntrackLogFilters | Optional include and exclude rules |

##### VpcEgressGatewayConntrackLogRateLimit

| Property Name | Type | Description |
| --- | --- | --- |
| recordsPerSecond | Int32 | Sustained records per second, from 1 through 100000. Defaults to 100 |
| burst | Int32 | Maximum burst, from 1 through 1000000. Defaults to 1000 |

##### VpcEgressGatewayConntrackLogFilters

| Property Name | Type | Description |
| --- | --- | --- |
| include | []VpcEgressGatewayConntrackLogFilter | Optional include rules, with at most 64 entries. An empty list includes every NAT flow |
| exclude | []VpcEgressGatewayConntrackLogFilter | Optional exclude rules, with at most 64 entries. Exclude matches take precedence |

##### VpcEgressGatewayConntrackLogFilter

Configured fields in one rule are ANDed; values within a field and rules within one list are ORed.

| Property Name | Type | Description |
| --- | --- | --- |
| addressFamilies | []String | Optional. `ipv4` and/or `ipv6` |
| protocols | []String | Optional. `tcp`, `udp`, `sctp`, `icmp`, `icmpv6`, and/or `other` |
| natTypes | []String | Optional. `snat`, `dnat`, and/or `snat_dnat` |
| original | VpcEgressGatewayConntrackTupleFilter | Original tuple match |
| translated | VpcEgressGatewayConntrackTupleFilter | Translated tuple match |

##### VpcEgressGatewayConntrackTupleFilter

| Property Name | Type | Description |
| --- | --- | --- |
| sourceCIDRs | []String | Optional source CIDRs, with at most 64 entries |
| destinationCIDRs | []String | Optional destination CIDRs, with at most 64 entries |
| sourcePorts | []VpcEgressGatewayPortRange | Optional inclusive source-port ranges, with at most 64 entries |
| destinationPorts | []VpcEgressGatewayPortRange | Optional inclusive destination-port ranges, with at most 64 entries |

##### VpcEgressGatewayPortRange

| Property Name | Type | Description |
| --- | --- | --- |
| start | Int32 | Inclusive first port, from 0 through 65535 |
| end | Int32 | Inclusive last port, from `start` through 65535 |

##### VpcEgressGatewayServiceMonitor

| Property Name | Type | Description |
| --- | --- | --- |
| labels | map[String]String | Optional ServiceMonitor labels. Controller-required selector labels cannot be overridden |
| annotations | map[String]String | Optional ServiceMonitor annotations |

#### VpcEgressGatewayStatus

| Property Name | Type | Description |
| --- | --- | --- |
| replicas | Int32 | Current replica count (used by the scale subresource) |
| labelSelector | String | Workload selector for the gateway (used by the scale subresource) |
| ready | Boolean | Whether the gateway is ready |
| phase | String | Current phase, one of `Pending`, `Processing`, or `Completed` |
| internalIPs | []String | Internal IPs actually in use |
| externalIPs | []String | External IPs actually in use |
| conditions | []Condition | Latest observations of the current state transitions |
| workload | VpcEgressWorkload | Information about the associated workload |

##### VpcEgressWorkload

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | API version of the workload |
| kind | String | Workload kind, e.g. `Deployment` |
| name | String | Workload name |
| nodes | []String | Nodes currently hosting the workload |

### BgpConf

A cluster-scoped resource referenced by `VpcEgressGateway.spec.bgpConf` to advertise egress prefixes.

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `BgpConf` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | BgpConfSpec | BgpConf specific configuration information |

#### BgpConfSpec

| Property Name | Type | Description |
| --- | --- | --- |
| localASN | UInt32 | Local BGP AS number |
| peerASN | UInt32 | Peer BGP AS number |
| routerId | String | Optional. BGP Router ID |
| neighbours | []String | List of BGP neighbour IP addresses |
| password | String | Optional. TCP MD5 authentication password |
| holdTime | Duration | Optional. BGP hold time |
| keepaliveTime | Duration | Optional. BGP keepalive interval |
| connectTime | Duration | Optional. BGP connect interval |
| ebgpMultiHop | Boolean | Optional. Whether to enable eBGP MultiHop |
| gracefulRestart | Boolean | Optional. Whether to enable BGP Graceful Restart |

### EvpnConf

A cluster-scoped resource referenced by `VpcEgressGateway.spec.evpnConf` to declare the VNI and Route Targets for EVPN scenarios.

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `EvpnConf` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | EvpnConfSpec | EvpnConf specific configuration information |

#### EvpnConfSpec

| Property Name | Type | Description |
| --- | --- | --- |
| vni | UInt32 | EVPN VNI |
| routeTargets | []String | List of Route Targets |

### DNSNameResolver

A cluster-scoped resource used by ANP/CNP domain-name matching when `enable-dns-name-resolver` is enabled. It stores DNS resolution results.

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `DNSNameResolver` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | DNSNameResolverSpec | DNSNameResolver specific configuration information |
| status | DNSNameResolverStatus | DNSNameResolver status information |

#### DNSNameResolverSpec

| Property Name | Type | Description |
| --- | --- | --- |
| name | String | The DNS name to resolve (a regular name or a wildcard name starting with `*.`). Immutable after creation |

#### DNSNameResolverStatus

| Property Name | Type | Description |
| --- | --- | --- |
| resolvedNames | []DNSNameResolverResolvedName | Actual resolved DNS names and the IP details for each |

##### DNSNameResolverResolvedName

| Property Name | Type | Description |
| --- | --- | --- |
| dnsName | String | The actual DNS name resolved |
| resolvedAddresses | []DNSNameResolverResolvedAddress | Resolved IP addresses, with TTL and most recent lookup time |
| conditions | []Condition | Status conditions; the known type `Degraded` indicates the most recent resolution failed |
| resolutionFailures | Int32 | Number of consecutive resolution failures; reset to zero after a successful lookup. The entry is removed once it exceeds 5 and all TTLs have expired |

##### DNSNameResolverResolvedAddress

| Property Name | Type | Description |
| --- | --- | --- |
| ip | String | The resolved IP address |
| ttlSeconds | Int32 | TTL in seconds; the entry expires after `lastLookupTime + ttlSeconds` |
| lastLookupTime | Time | Timestamp of the most recent successful resolution |

### VpcDns

| Property Name | Type | Description |
| --- | --- | --- |
| apiVersion | String | Standard Kubernetes version information field, all custom resources have this value as kubeovn.io/v1 |
| kind | String | Standard Kubernetes resource type field, all instances of this resource will have the value `VpcDns` |
| metadata | ObjectMeta | Standard Kubernetes resource metadata information |
| spec | VpcDNSSpec | VpcDns specific configuration information |
| status | VpcDNSStatus | VpcDns status information |

#### VpcDNSSpec

| Property Name | Type | Description |
| --- | --- | --- |
| replicas | Int32 | Number of replicas |
| vpc | String | VPC |
| subnet | String | Subnet |
