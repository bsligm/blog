---
title: "AIDC 交付的无损网络两种方案与可调项"
date: 2026-12-28 09:40:00
tags:
  - 无损网络
  - InfiniBand
  - RoCE
  - AIDC 交付
  - 系统运维
categories:
  - 系统运维
  - 基础设施
keywords: 无损网络, InfiniBand, RoCE v2, RDMA, PFC, ECN, DCBX, ETS, MTU, 迈洛斯, 锐捷, 华为, 新华三, 思科, spine leaf, NCCL, bond, 哈希, 厂商锁定
description: "IB 与 RoCE v2 两条无损网络的实现路径，各自能配什么、不能配什么，以及 spine-leaf 组网、bond 与哈希、NCCL 参数与验收口径。"
cover: /img/cover/lossless-network.jpg
toc: true
copyright: true
---

无损网络有两条实现路径：InfiniBand 与 RoCE v2。前者是整套自有链路层与网络层，后者跑在以太网上靠 PFC 与 ECN 造出无损。选择的第一判据不是性能，是谁能改。厂商限定越多的方案，个人和小团队能调的越少。

## IB：迈洛斯这一套

迈洛斯（MyloSys）给的是整机方案，交换机加 HCA 加子网管理器一起交付。它的价值在于开箱即可跑，代价是可调面被产品化封装掉一部分。

### IB 是二层还是三层

两层都说得通，看问的是哪一层。

IB 网络本身分两级：第一级是 End Node 与 Switch 组成的 Subnet，同一个 Subnet 内用 LID 转发，这是二层概念；第二级是用 Router 连接的多个 Subnet，跨 Subnet 走 GRH 里的路由，这是三层概念。同一个二层内按地址转发，三层之间按 IP 转发，与以太网的 L2/L3 分工对应。

所以纯 IB  fabrics 内部没有 IP，转发靠 LID 加转发表，转发表本质是 LID 到端口号的映射，由 Subnet Manager 扫描拓扑后计算下发。IP 是后来通过 IPoIB 加上去的：RFC 4391 定义 IPoIB，允许在 IB 上跑 IP，默认必须支持 2044 字节的 IPoIB-link MTU，底层 IB MTU 可取 256、512、1024、2048、4096 字节。

结论：问"IB 是几层"要答"Subnet 内二层、跨 Subnet 三层、IP 是叠加"。把 IPoIB 当默认路径是错的，它是兼容层，默认 MTU 只有 2044，性能低于原生 RDMA。

### IB 能配什么

个人和小型交付能碰的：

- Subnet Manager 的运行位置与优先级（主备 SM、优先级数值）。SM 负责扫描拓扑、分配 LID、计算转发表，没有 SM 就没有网络。
- LID 路径记录与路由：静态路由时的路径选择、跨 Subnet 的 `rtr_pr_mtu` 与 `rtr_pr_rate`。`rtr_pr_mtu` 默认 255 表示按端到端最小公共 MTU 自动计算，可显式设 1/2/3/4/5 对应 256/512/1024/2048/4096。
- 端口速率与宽度：每端口 1x/2x/4x 与 SDR/DDR/QDR/FDR/EDR/HDR/NDR 档位。
- QoS：服务等级与虚拟通道划分，把 RDMA 与普通流量分虚通道。
- IPoIB 接口：MTU 可提到 4092 或 65520，用标准 `ip`/`ifconfig` 管理。
- 设备参数：`mlxconfig` 一类工具改网卡侧行为，如 PCIe 相关与 RoCE 使能位。
- 诊断：`ibnetdiscover` 看拓扑与连接、`ibstatus` 看链路、计数器看误码与丢包。

个人调不了的，即厂商刷进去或产品封装掉的部分：交换机固件里的转发 ASIC 行为、缓冲分配策略、SM 的默认算法与计时器、链路层的编码与流控细节、以及迈洛斯这类整机方案预置的拓扑与分区策略。这些不是"没文档"，是没有开放接口。判断办法：能在 CLI 里改并有回读的算你可调，只能在交付报告里看到结果的算厂商侧。

### 怎么连、每节点接几个

标准做法是 rail-optimized：一台机器有几张网卡就接几条独立的交换平面，第 n 张网卡固定接第 n 台交换机，节点之间同 rail 通信不跨交换机。这样 NCCL 可以按 rail 建环，避免流量交叉。

单机常见配置是 8 卡配 8 张 400G 网卡，每卡一张，一卡一口接一台 leaf。小规模可以两卡共享一张交换机，但会让 rail 对齐变复杂。跨机柜时用 spine 收口，leaf 上行按 1:1 无收敛是 AI 集群的常规选择；存储网可以放宽到收敛比。

IB 不支持 bonding 做负载均衡，只能做 failover 冗余，这是与以太网的硬差别。所以 IB 侧的"bond 几"这个问题没有答案，答案是每卡独立、由 NCCL 按 rail 选网卡。

## RoCE v2：以太网上的 RDMA

RoCE v2 把 RDMA 报文封在 UDP 加 IP 里，可路由，但丢了就重传，代价大，所以要造无损。造无损的三件套是 PFC、ECN、可选的 DCBX 与 ETS。

必选是 PFC 与 ECN。PFC 逐跳按优先级流控，某优先级队列收不下时向上游发 PAUSE 帧，上游停发该优先级，收到 XON 或老化后恢复。ECN 是端到端拥塞管理：设备在 IP 头 ECN 域打标，接收端回 CNP 让发送端降速。DCBX 建议开，用 LLDP 自动协商 PFC 与 ETS 能力，一般用在交换机连服务器的接入端口。ETS 可选，按服务类型分组给最小带宽保证。

缓冲区分三类：接收缓冲区、发送缓冲区、Headroom。前两者用尽后才用 Headroom 兜底，所以 Headroom 尺寸要按链路长度与速率算，配小了 PFC 来不及刹住就丢包。

优先级必须全程一致。配置 PFC 时要设 `qos trust { dot1p | dscp }`，并且转发路径上所有端口的 802.1p 与本地优先级映射、DSCP 与 802.1p 映射必须一致，否则 PFC 不生效。这是最常见的哑火原因：只有部分交换机改了信任模式。

### MTU 配多少

以太网侧建议 9216 巨帧，最低不要低于 9000。两端与路径上所有交换机都要一致，任何一跳小了就分片或丢弃。IB 侧的对应值是 4096，与以太网的 9216 不是一个量级，不要混谈。IPoIB 的默认 2044 要主动调高。

### PFC 与 ECN 的优先级怎么定

常规做法是给 RDMA 流量单独一个优先级，通常是 3 或 4，其余流量留在默认队列。该优先级在 PFC 里单独开、在 ETS 里给带宽保证、在 ECN 里单独设门限。PFC 只对 RDMA 优先级开，不要八级全开，全开会放大 PAUSE 风暴与死锁风险。

ECN 门限按缓冲能力设，太早标记会压死吞吐，太晚标记等于没有。华为的 iLossless 把这套做成算法自动调，同时带 PFC 死锁预防（识别易死锁的业务流并改队列优先级）和 ECN Overlay（把 ECN 带进 VXLAN）。新华三侧对应的能力是 NetAnalysis 先分析流量特征，再配 AI ECN。

### 四家厂商各自能配什么

华为 CloudEngine：可调 PFC 优先级与队列映射、ECN 门限、iLossless 开关与算法档位、PFC 死锁预防、ECN Overlay、NSLB 负载均衡（解决大象流冲突，优于传统 ECMP 等价路由）、缓冲区调整、Telemetry 上报、ZTP 免现场配置。控制器侧是 iMaster NCE-Fabric 与 FabricInsight。不可调的是 ASIC 缓冲的物理划分粒度与算法内部参数。

新华三：可调 `qos trust`、PFC 与 ETS、缓冲区管理与监控（可 gRPC 上报缓冲使用）、NetAnalysis 与 AI ECN、iNOF 存储融合。组网形态上给了明确口径：端口不超 512 可用单框单盒，规模大且要 cell 级均衡、无 HASH 极化、credit 确定性拥塞控制时用框盒组网；端口超 2048、服务器超 256 用二级框盒的 Leaf-Spine，但框式内部转发时延较高。服务器侧可用多 IP 非 bond 模式，leaf 侧也不做跨设备 bond。

锐捷：可调 PFC/ECN/优先级映射、缓冲区、负载均衡与拥塞算法开关。它的 AI Fabric 一类特性把调参收敛成一键模板，代价是同 IB 侧一样，模板内部的门限与算法参数不开放。

思科 Nexus：可调 QoS 策略、PFC 与 ECN、buffer 与 MTU、以及 NCCL 侧的 plugin 接入。思科的特色是把拥塞控制做成可插拔（如 DCQCN 类算法与自研拥塞算法并存），以及升级流程约束更硬。

四家的共同点：PFC/ECN/优先级/缓冲/MTU 这些是开放给你配的；缓冲的物理划分、拥塞算法内部参数、以及各家"智能无损"品牌的自动调参逻辑，是厂商侧。

## spine-leaf 与拥堵优化

无损网络在以太模式下遵循 IDC 的 spine-leaf。关键选择是无损域是独立 leaf 还是与业务共用一个 spine。

独立 leaf（参数面与业务面物理分离）：PFC 域干净，PAUSE 不会传到业务侧，排障边界清楚，代价是交换机数量翻倍。统一 spine（一张物理网跑参数面与业务面）：省设备，但必须用队列与优先级把两类流量隔开，且 PFC 域扩展到 spine，一处拥塞会沿 PAUSE 反向传播。

统一 spine 时要调的拥堵项：

- 队列与优先级：参数面独占队列，业务面另一队列，ETS 给带宽下限。
- ECN 门限按 spine 的缓冲重新算，不能沿用 leaf 的值。
- 负载均衡：等价 ECMP 会有 HASH 极化与大象流冲突，要用流级或 cell 级均衡，华为侧对应 NSLB，框盒组网侧对应 cell 级均衡。
- 上行收敛比：参数面 1:1，存储面可放宽。
- PFC 死锁预防：统一 spine 时 spine 与 leaf 互相等待的风险上升，必须开。
- Headroom：spine 的链路更长、速率更高，Headroom 要按最长链路重算。

## bond 与哈希

以太网侧的服务器网卡可以 bond。三种模式的选择：

- 多 IP 非 bond：每卡独立 IP，NCCL 按卡选，交换机侧不做跨设备 bond。这是新华三 RoCE 开局给的推荐形态，也是 rail 对齐最干净的形态。
- LACP bond：做冗余不做均衡，或按哈希分流。哈希字段决定同一流是否落到同一链路。
- 交换机侧跨设备 bond（M-LAG 一类）：把两台交换机对服务器呈现为一台，服务器侧 bond 到两台。

哈希字段是关键。四层哈希（源目 IP 加端口）在 RDMA 少量连接下极易极化，因为 QP 数量少、五元组变化不足；三层哈希同理。要均衡就得让哈希包含 QP 或流标识，或者干脆用多 IP 非 bond 让 NCCL 自己分。这就是"基于 IP 还是 MAC 还是 MPIO"的答案：MAC 哈希最差，IP 哈希一般，按 QP/多路径（MPIO 一类）最好，最稳的是不 bond 交给上层。

节点绑定端口的模式：一卡一口一 rail，节点内第 n 张卡固定接第 n 台 leaf。绑定关系写进布线表与交换机端口描述，否则后期换线就破坏 rail 对齐。

## NCCL 测试与验收

测试用 nccl-tests 的 all_reduce_perf，报 busbw 不报 algbw。必须设的变量：

- `NCCL_IB_HCA`：指定用哪些 RDMA 网卡，按机型填，如 8 卡机型填 `mlx5_1:1` 到 `mlx5_8:1`。
- `NCCL_IB_DISABLE=0`：走 RDMA；设 1 会退回 TCP。
- `NCCL_SOCKET_IFNAME`：建连用的 IP 接口，填错会导致建连失败，华为文档给的是 `bond0,eth0` 这类。
- `NCCL_IB_GID_INDEX`：RoCE 下的 GID 索引，用 `show_gids` 查。
- `NCCL_IB_QPS_PER_CONNECTION`：每连接 QP 数，适当增加提升吞吐。
- `NCCL_DEBUG=INFO`：调试期开，验收后关。

rail 相关：NCCL 默认尽量让同一 ring/tree 用同一张网卡，避免跨网络 rail；显式写法可指定 port、rail、plane。多网卡机型要让每张卡接不同交换机，就是这个设计。

验收口径四条：全对全 busbw 达标、误码计数为零、PFC PAUSE 帧计数在满载下可控、长时间跑不出现丢包重传。只看一次峰值不算通过。

## 交付与玩具的分界

个人玩具能做的：单机两张卡跑 rail 对齐的简化版、或用 IPoIB 起 IB、或单交换机跑 RoCE 并把 PFC/ECN 优先级配通。可调面就是上面列的 CLI 项。

交付才碰得到的：多平面 spine-leaf 布线、跨设备 bond 与 M-LAG、缓冲与 Headroom 的按链路计算、拥塞算法档位、控制器与 Telemetry、以及验收基线的建立。

分界的判据始终是"有没有开放接口"。有 CLI 能改能回读的归你，只能在交付报告里看结果的归厂商。这一条决定你能不能自己排障，也决定你要不要在采购时就要求开放缓冲与门限的可读接口。

## 未验证部分

以上是文档与厂商公开材料口径。我没有在迈洛斯整机上做过 SM 参数与 QoS 的对照实验，也没有四家交换机的横向 busbw 数据。锐捷与思科的可调项按公开文档归纳，具体到型号与固件版本会有出入。Headroom 与 ECN 门限的数值我给的是原则不是数字，要按链路长度与速率算。
