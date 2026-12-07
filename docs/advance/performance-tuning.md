# 性能调优

为了保持安装的简单和功能的完备，Kube-OVN 的默认安装脚本并没有对性能针对性的优化。如果应用对延迟和吞吐量敏感，
管理员可以通过本文档对性能进行针对性优化。

社区会不断迭代控制平面和数据平面的性能，部分通用性能优化已经集成到最新版本，建议使用最新版本获得更好的默认性能。

更多关于性能优化的过程和方法论，可以观看视频分享：[Kube-OVN 容器性能优化之旅](https://www.bilibili.com/video/BV1zS4y1T73m?share_source=copy_web){: target="_blank" }。

## 网络性能的常见误解

性能调优和对比是令人兴奋的话题，不同配置下的性能数据对比也会让人着迷，但是这一切在实际应用场景下产生的效果可能微乎其微，下面列出一些常见的网络性能的误区，帮你更好的判断是否需要进行网络调优。

1. CNI 带来的延迟大约为每个数据包数十纳秒，如果你的应用本身请求处理在数十毫秒，即使 CNI 完全没有延迟，对应用的延迟性能影响也不大。
2. 常见的网络性能测试为发包测试，此时如果一个网络插件需要 10ns 处理每个数据包，而另一个需要 20ns，性能会有一倍的差距，但是对于真实数十毫秒的应用来说差距并不明显。
3. 与第一印象相反，影响网络性能的瓶颈通常在 CPU，更好、更多的 CPU 带来的性能提升幅度会更明显。
4. 如果需要极限的网络性能，最好使用 Macvlan 或 SR-IOV 这类采用超轻量或硬件虚拟化技术的网络方案。

## 基准测试

> 由于软硬件环境的差异极大，这里提供的性能测试数据只能作为参考，实际测试结果会和本文档中的结果存在较大差异。
> 建议比较优化前后的性能测试结果，和宿主机网络和容器网络的性能比较。

### Overlay 优化前后性能对比

*环境信息：*

- Kubernetes: 1.22.0
- OS: CentOS 7
- Kube-OVN: 1.8.0 *Overlay* 模式
- CPU: Intel(R) Xeon(R) E-2278G
- Network: 2*10Gbps, xmit_hash_policy=layer3+4

我们使用 `qperf -t 60 <server ip> -ub -oo msg_size:1 -vu tcp_lat tcp_bw udp_lat udp_bw` 测试
 1 字节小包下 tcp/udp 的带宽和延迟，分别测试优化前，优化后以及宿主机网络的性能：

| Type               | tcp_lat (us) | udp_lat (us) | tcp_bw (Mb/s) | udp_bw(Mb/s) |
| ------------------ | -------------| -------------| --------------| -------------|
| Kube-OVN Default   | 25.7         | 22.9         | 27.1          | 1.59         |
| Kube-OVN Optimized | 13.9         | 12.9         | 27.6          | 5.57         |
| HOST Network       | 13.1         | 12.4         | 28.2          | 6.02         |

### Overlay， Underlay 模式性能对比

下面我们会比较优化后 Kube-OVN 在不同包大小下的 Overlay 和 Underlay 性能，并和宿主机网络做比较。

*Environment*:

- Kubernetes: 1.22.0
- OS: CentOS 7
- Kube-OVN: 1.8.0
- CPU: AMD EPYC 7402P 24-Core Processor
- Network: Intel Corporation Ethernet Controller XXV710 for 25GbE SFP28

`qperf -t 60 <server ip> -ub -oo msg_size:1 -vu tcp_lat tcp_bw udp_lat udp_bw`

| Type               | tcp_lat (us) | udp_lat (us) | tcp_bw (Mb/s) | udp_bw(Mb/s) |
| ------------------ | -------------| -------------| --------------| -------------|
| Kube-OVN Overlay   | 15.2         | 14.6         | 23.6          | 2.65         |
| Kube-OVN Underlay  | 14.3         | 13.8         | 24.2          | 3.46         |
| HOST Network       | 16.6         | 15.4         | 24.8          | 2.64         |

`qperf -t 60 <server ip> -ub -oo msg_size:1K -vu tcp_lat tcp_bw udp_lat udp_bw`

| Type               | tcp_lat (us) | udp_lat (us) | tcp_bw (Gb/s) | udp_bw(Gb/s) |
| ------------------ | -------------| -------------| --------------| -------------|
| Kube-OVN Overlay   | 16.5         | 15.8         | 10.2          | 2.77         |
| Kube-OVN Underlay  | 15.9         | 14.5         | 9.6           | 3.22         |
| HOST Network       | 18.1         | 16.6         | 9.32          | 2.66         |

`qperf -t 60 <server ip> -ub -oo msg_size:4K -vu tcp_lat tcp_bw udp_lat udp_bw`

| Type               | tcp_lat (us) | udp_lat (us) | tcp_bw (Gb/s) | udp_bw(Gb/s) |
| ------------------ | -------------| -------------| --------------| -------------|
| Kube-OVN Overlay   | 34.7         | 41.6         | 16.0          | 9.23         |
| Kube-OVN Underlay  | 32.6         | 44           | 15.1          | 6.71         |
| HOST Network       | 35.9         | 45.9         | 14.6          | 5.59         |

> 在部分情况下容器网络的性能会优于宿主机网络，这是由于经过优化后容器网络路径完全绕过了 netfilter，
> 而宿主机网络由于 `kube-proxy` 的存在所有数据包均需经过 netfilter，会导致在一些环境下容器网络
> 的消耗相对更小，因此会有更好的性能表现。

## 数据平面性能优化方法

这里介绍的优化方法和软硬件环境以及所需要的功能相关，请仔细了解优化的前提条件再进行尝试。

### Overlay 和 Underlay 的适用范围

CPU 性能模式、网卡硬件队列、`tuned` 和中断绑定属于主机或 OVS 数据面的通用优化，Overlay 和 Underlay 均可评估使用。实际效果需要在目标网络模式和业务流量下分别测试。

Overlay 和 Underlay 的路径差异会影响以下优化措施：

| 优化措施 | Overlay | Underlay |
| --- | --- | --- |
| 关闭 OVN LB | 在不需要 OVN Service 转发时，可以使用 `kube-proxy` 替代，以减少 Pod-to-Pod 流量的开销。 | `kube-proxy` 无法使用 iptables 或 ipvs 控制容器网络流量。只有确认不需要 Service 功能时，才可以关闭 OVN LB。 |
| MTU 和隧道 offload | 需要考虑 Geneve 或 Vxlan 的封装开销，以及网卡对隧道的 offload 支持。 | 通常使用物理网络的 MTU，不涉及 Overlay 隧道封装。 |

Underlay 通过直接使用物理网络减少封装路径，适合对延迟和吞吐量敏感且能够接受 Underlay 功能限制的场景。它不支持 Overlay 下的 SNAT/EIP、分布式或集中式网关等部分 L3 功能，选择该模式前需要确认业务依赖。

### 检查和自定义 Overlay MTU

默认情况下，Kube-OVN 会根据承载隧道的节点网卡 MTU 和 Overlay 隧道类型自动计算 Pod MTU，通常不需要手动设置。只有在实际网络路径或业务需求要求覆盖默认值时，才需要自定义 MTU，并保留 Geneve 或 Vxlan 封装以及隧道 IP 版本对应的开销。

调整全局或 Subnet MTU 后，需要重建受影响的 Pod，使 Pod 网卡、`ovn0`、OVS 和节点隧道路径使用兼容的 MTU。应通过跨节点测试确认调整后的吞吐量、延迟和分片情况。

### 检查 Geneve TX checksum offload

部分 Kube-OVN 版本会在 `kube-ovn-daemon` 启动时对 `genev_sys_6081` 执行 `ethtool -K genev_sys_6081 tx off`，以规避特定网卡或内核的 Geneve checksum offload 兼容问题。关闭该 offload 可能显著降低 Overlay 跨节点，尤其是 TCP 大包流量的吞吐量。

在每个 Overlay 节点上检查 Geneve 和承载隧道的物理网卡设置：

```bash
ethtool -k genev_sys_6081 | grep -E 'tx-checksumming|tx-checksum|tso|gso|gro'
ethtool -k <tunnel-interface> | grep -E 'tx-checksumming|tx-checksum|tso|gso|gro'
```

如果当前硬件、内核和 OVS 组合支持 Geneve TX checksum offload，并且测试表明开启后性能更好，可以在节点上恢复：

```bash
ethtool -K genev_sys_6081 tx on
ethtool -k genev_sys_6081 | grep -E 'tx-checksumming|tx-checksum'
```

支持 `SET_GENEVE_TX_OFF` 的版本需要同时关闭 Kube-OVN 的启动时设置，否则重启 daemon 或重新创建 Geneve 网卡后可能再次变为 `tx off`：

```bash
# install.sh
SET_GENEVE_TX_OFF=false

# classic chart
func:
  SET_GENEVE_TX_OFF: false

# v2 chart
features:
  SET_GENEVE_TX_OFF: false
```

修改该参数不会自动恢复已经关闭的网卡 offload。恢复参数后仍需在节点上执行 `ethtool -K genev_sys_6081 tx on`，并在 daemon 重启或节点重启后重新检查。是否启用应通过跨节点 `qperf` 或 `iperf3` 测试确认，不能只依据配置值判断。

### 节点和虚拟机的 Overlay 性能路径

每个 Kube-OVN 节点都会使用 OVS 作为数据面的一部分。普通 Pod 通常经过 veth pair、OVS 端口和 Geneve 隧道，Kube-OVN 不会为普通 Pod 创建 tap 或 vhost 接口。KubeVirt 虚拟机根据所选网络绑定和虚拟化配置，可能增加 Guest virtio 网卡以及 tap 或 vhost 路径。

承载 Kubernetes 流量的节点网卡，在裸金属节点上可能是物理网卡，在虚拟化节点上可能是虚拟网卡。这里不假设具体的虚拟化平台，应分别为节点路径和 Guest VM 路径建立基线。

#### 节点和 OVS 检查

- 检查节点网卡的队列数量、RSS、Ring、中断绑定，以及 checksum、TSO、GSO、GRO 和 Geneve offload。
- 分别检查 OVS、`genev_sys_6081` 和节点网卡。某个接口的设置不能代表其他接口的实际状态。
- 将 OVS、网卡中断和网卡所在 NUMA 节点保持合理的 CPU 亲和性。虚拟化节点还需要检查虚拟化平台或云平台对节点虚拟网卡的网络配置。
- 当节点网卡、内核、虚拟化平台和 Kube-OVN 版本支持时，可使用 OVS 硬件卸载或 SR-IOV。

#### Guest VM 检查

- 在虚拟机内使用 `ethtool -l <vm-interface>` 和 `ethtool -k <vm-interface>` 检查 Guest 网卡。
- 当虚拟机有足够的 vCPU 和并行流量时启用 virtio 多队列。队列数量应匹配 vCPU 和流量并发度，不要直接设置为最大值。
- 保持 Guest 网卡、虚拟化路径、节点网卡和 `genev_sys_6081` 的 checksum、TSO、GSO 和 GRO offload 配置一致。
- 在虚拟化平台支持时，为 vCPU、QEMU emulator 和 vhost 线程预留或绑定 CPU，使其靠近节点网卡所在 NUMA 节点，并避免过度超分。
- 只有在虚拟化平台和网卡支持相应模式时，才考虑 vhost-user、DPDK 或 SR-IOV，并与普通 virtio 路径进行对比测试。

可以使用以下命令收集两类环境的关键设置：

```bash
ethtool -l <physical-interface>
ethtool -g <physical-interface>
ethtool -k <physical-interface>
ethtool -k genev_sys_6081
ip -details link show genev_sys_6081
```

虚拟机内还应执行 Guest 网卡检查命令。启用多队列或 offload 后，需要重新执行跨节点测试，对比 Guest VM、节点和节点网卡的吞吐量、延迟和 CPU 消耗。

### CPU 性能模式调整

部分环境下 CPU 运行在节能模式，该模式下性能表现将会不稳定，延迟会出现明显增加，建议使用 CPU 的性能模式获得更稳定的性能表现：

```bash
cpupower frequency-set -g performance
```

### 网卡硬件队列调整

在流量增大的情况下，缓冲队列过短可能导致较高的丢包率导致性能显著下降，需要进行调整

检查当前网卡队列长度：

```bash
# ethtool -g eno1
 Ring parameters for eno1:
 Pre-set maximums:
 RX:             4096
 RX Mini:        0
 RX Jumbo:       0
 TX:             4096
 Current hardware settings:
 RX:             255
 RX Mini:        0
 RX Jumbo:       0
 TX:             255
```

增加队列长度至最大值：

```bash
ethtool -G eno1 rx 4096
ethtool -G eno1 tx 4096
```

### 使用 tuned 优化系统参数

`tuned` 是可选的软件包，`tuned-adm` 不是所有 OS 默认自带。它只有在安装 `tuned` 后才可用，profile 名称也可能随发行版和软件包版本变化。

先检查当前系统是否已安装，以及目标 profile 是否可用：

```bash
command -v tuned-adm
tuned-adm list
tuned-adm active
```

如果命令不存在，请按发行版安装 `tuned`，例如：

```bash
# RHEL、CentOS、Fedora
sudo dnf install -y tuned
# CentOS 7 等使用 yum 的系统
sudo yum install -y tuned

# Debian、Ubuntu
sudo apt install -y tuned

sudo systemctl enable --now tuned
```

确认 `network-latency` 或 `network-throughput` 出现在 `tuned-adm list` 中后，再按业务目标选择一个 profile：

```bash
tuned-adm profile network-latency
tuned-adm profile network-throughput
```

### 中断绑定

我们推荐禁用 `irqbalance` 并将网卡中断和特定 CPU 进行绑定，来避免在多个 CPU 之间切换导致的性能波动。

### 关闭 OVN LB

OVN 的 L2 LB 实现过程中需要调用内核的 `conntrack` 模块并进行 recirculate 导致大量的 CPU 开销，经测试该功能会带来 20% 左右的 CPU 开销，
在 Overlay 网络模式下可以使用 `kube-proxy` 完成 Service 转发功能，获得更好的 Pod-to-Pod 性能。可以在 `kube-ovn-controller` 中关闭该功能：

```yaml
command:
- /kube-ovn/start-controller.sh
args:
...
- --enable-lb=false
...
```

> Underlay 模式下 `kube-proxy` 无法使用 iptables 或 ipvs 控制容器网络流量，如需关闭 LB 功能需要确认是否不需要 Service 功能。

### 特定目标地址跳过 conntrack 处理

在部分场景下如果必须使用 OVN LB 来实现 Service 转发功能，但是提前知道访问特定目标地址不需要经过 Service 和 NetworkPolicy 处理，例如 Subnet A 内的 Pod 直接访问 Subnet B 的地址，中间无需网络策略也不依赖 Service。则可以通过配置 kube-ovn-controller 的 `--skip-conntrack-dst-cidrs` 参数跳过特定网段的 conntrack 处理，实现加速：

```yaml
    --skip-conntrack-dst-cidrs="10.17.0.0/16,169.254.169.245/32"
```

### 内核 FastPath 模块

由于容器网络和宿主机网络在不同的 network ns，数据包在跨宿主机传输时会多次经过 netfilter 模块，会带来近 20% 的 CPU 开销。由于大部分情况下
容器网络内应用无须使用 netfilter 模块的功能，`FastPath` 模块可以绕过 netfilter 降低 CPU 开销。

> 如容器网络内需要使用 netfilter 提供的功能如 iptables，ipvs，nftables 等，该模块会使相关功能失效。

由于内核模块和内核版本相关，无法提供一个单一适应所有内核的内核模块制品。

用户需要手动进行编译，方法参考[手动编译 FastPath 模块](./fastpath.md)

获得内核模块后可在每个节点使用 `insmod kube_ovn_fastpath.ko` 加载 `FastPath` 模块，并使用 `dmesg` 验证模块加载成功：

```bash
# dmesg
...
[619631.323788] init_module,kube_ovn_fastpath_local_out
[619631.323798] init_module,kube_ovn_fastpath_post_routing
[619631.323800] init_module,kube_ovn_fastpath_pre_routing
[619631.323801] init_module,kube_ovn_fastpath_local_in
...
```

### OVS 内核模块优化

OVS 的 flow 处理包括哈希计算，匹配等操作会消耗大约 10% 左右的 CPU 资源。现代 x86 CPU 上的一些指令集例如 `popcnt` 和 `sse4.2` 可以
加速相关计算过程，但内核默认编译未开启相关选项。经测试在开启相应指令集优化后，flow 相关操作 CPU 消耗将会降至 5% 左右。

和 `FastPath` 模块的编译类似，由于内核模块和内核版本相关，无法提供一个单一适应所有内核的内核模块制品，用户需要手动编译。

使用该内核模块前请先确认 CPU 是否支持相关指令集：

```bash
cat /proc/cpuinfo  | grep popcnt
cat /proc/cpuinfo  | grep sse4_2
```

#### CentOS 下编译安装

安装相关编译依赖和内核头文件：

```bash
yum install -y gcc kernel-devel-$(uname -r) python3 autoconf automake libtool rpm-build openssl-devel
```

编译 OVS 内核模块并生成对应 RPM 文件:

```bash
git clone -b branch-3.5 --depth=1 https://github.com/openvswitch/ovs.git
cd ovs
curl -s  https://github.com/kubeovn/ovs/commit/2d2c83c26d4217446918f39d5cd5838e9ac27b32.patch |  git apply
./boot.sh
./configure --with-linux=/lib/modules/$(uname -r)/build CFLAGS="-g -O2 -mpopcnt -msse4.2"
make rpm-fedora-kmod
cd rpm/rpmbuild/RPMS/x86_64/
```

复制 RPM 到每个节点并进行安装：

```bash
rpm -i openvswitch-kmod-3.5.1-1.el7.x86_64.rpm
```

若之前已经启动过 Kube-OVN，旧版本 OVS 模块已加载至内核，建议重启机器重新加载新版内核模块。

#### Ubuntu 下编译安装

安装相关编译依赖和内核头文件：

```bash
apt install -y autoconf automake libtool gcc build-essential libssl-dev
```

编译 OVS 内核模块并安装：

```bash
apt install -y autoconf automake libtool gcc build-essential libssl-dev

git clone -b branch-3.5 --depth=1 https://github.com/openvswitch/ovs.git
cd ovs
curl -s  https://github.com/kubeovn/ovs/commit/2d2c83c26d4217446918f39d5cd5838e9ac27b32.patch |  git apply
./boot.sh
./configure --prefix=/usr/ --localstatedir=/var --enable-ssl --with-linux=/lib/modules/$(uname -r)/build
make -j `nproc`
make install
make modules_install

cat > /etc/depmod.d/openvswitch.conf << EOF
override openvswitch * extra
override vport-* * extra
EOF

depmod -a
cp debian/openvswitch-switch.init /etc/init.d/openvswitch-switch
/etc/init.d/openvswitch-switch force-reload-kmod
```

若之前已经启动过 Kube-OVN，旧版本 OVS 模块已加载至内核，建议重启机器重新加载新版内核模块。

### 使用 STT 类型隧道

!!! warning

    OpenVswitch 上游在 3.6 版本[移除对 STT 类型 Tunnel 的支持](https://github.com/openvswitch/ovs/commit/19b89416203f3b3b212fb01c30c81ea1b77624eb){: target="_blank" }，该方案未来将无法得到上游支持。

常见的隧道封装协议例如 Geneve 和 Vxlan 使用 UDP 协议对数据包进行封装，在内核中有良好的支持。但是当使用 UDP 封装 TCP 数据包时，
现代操作系统和网卡针对 TCP 协议的优化和 offload 功能将无法顺利工作，导致 TCP 的吞吐量出现显著下降。在虚拟化场景下由于 CPU 的限制，
TCP 大包的吞吐量甚至可能只有宿主机网络的十分之一。

STT 提供了一种创新式的使用 TCP 格式数据包进行封装的隧道协议，该封装只是模拟了 TCP 协议的头部格式，并没有真正建立 TCP 连接，但是可以
充分利用现代操作系统和网卡的 TCP 优化能力。在我们的测试中 TCP 大包的吞吐量能有数倍的提升，达到接近宿主机网络的性能水平。

STT 隧道并没有预安装在内核内，需要通过编译 OVS 内核模块来安装，OVS 内核模块的编译方法可以参考上一节。

STT 隧道开启：

```bash
kubectl set env daemonset/ovs-ovn -n kube-system TUNNEL_TYPE=stt

kubectl delete pod -n kube-system -lapp=ovs
```
