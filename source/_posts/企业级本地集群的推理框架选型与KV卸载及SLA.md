---
title: "企业级本地集群的推理框架选型与 KV 卸载及 SLA"
date: 2026-12-27 10:20:00
tags:
  - 大模型推理
  - vLLM
  - SGLang
  - TensorRT-LLM
  - 系统运维
categories:
  - 系统运维
  - 基础设施
keywords: 推理框架选型, vLLM, SGLang, TensorRT-LLM, LMDeploy, LMCache, HiCache, Mooncake, 3FS, KV cache 卸载, 灵衢 UnifiedBus, OceanStor M900, TTFT, TPOT, goodput, 高可用
description: "推理框架怎么选，权重格式与并行策略各框架差异，KV cache 卸载到哪一层，以及大规模服务如何做 SLA 与 HA。"
cover: /img/cover/kv-offload.jpg
toc: true
copyright: true
---

## 框架怎么选

企业本地集群的候选是四个：vLLM、SGLang、TensorRT-LLM、LMDeploy。选择依据是模型覆盖、硬件、量化格式和运维生态，不是单次 benchmark 的 token 数。

| 框架 | 定位 | 硬件 | 关键能力 |
| --- | --- | --- | --- |
| vLLM | 研究到生产的通用主线，模型族最广 | NVIDIA、AMD、Intel XPU、CPU，TPU 与昇腾走插件 | Model Runner V2、前缀缓存、chunked prefill、投机解码、PD 分离、HiCache、结构化输出 |
| SGLang | 前缀复用与复杂编排见长 | NVIDIA、AMD、昇腾、Intel，另有 sglang-jax | Rust prefix-cache core、RadixAttention、HiCache 分层、PD 角色运行时切换、异构 TP/DCP |
| TensorRT-LLM | NVIDIA 专用运行时 | 只支持 NVIDIA GPU + Linux | PyTorch 为唯一执行后端、NVIDIA 内核、NIXL/UCX 分离式 serving |
| LMDeploy | TurboMind 与 PyTorch 双引擎 | NVIDIA 为主，昇腾、沐曦、寒武纪回落 PyTorch 引擎 | TurboMind 只认 19 个架构名，其余回落；PyTorch 引擎有 decode CUDA graph、EAGLE/MTP、PD 分离 |

三条选择规则。

模型第一天要跑、硬件混杂、要 OpenAI 兼容 API 和运维生态，选 vLLM。它模型覆盖最广，另有 Transformers 后端兜底。

流量以前缀复用为主（长系统提示词、多轮对话、多 QA 共享前缀），或需要 PD 角色运行时切换、异构并行度，选 SGLang。新模型常同步给配方，也可回落 Transformers。

平台锁定 NVIDIA 且要榨性能、能接受预发布风险，选 TensorRT-LLM。它需要下层运行时，版本迭代快，release 与 pre-release 要分开看。

目标模型的量化格式或架构不在官方矩阵里时，LMDeploy 的 TurboMind 会回落，此时它的优势不成立。先过功能兼容矩阵，再做同条件 benchmark。

显存比例参数不可横向比较。vLLM 的 `gpu_memory_utilization` 默认 0.92 是总显存中引擎可用比例，权重、激活、KV 都从里面分；TensorRT-LLM 的 `free_gpu_memory_fraction` 默认 0.9 是加载权重并试跑测出峰值后剩余显存的比例；LMDeploy 的 `cache_max_entry_count` 默认 0.8 是加载权重后空闲显存比例；SGLang 的 `mem_fraction_static` 默认不设，按显存、分块预填充长度和 CUDA Graph 档位自动算。判断能放下多少 KV，看各自启动日志打印的 token 容量，预算算法见[大模型部署的并行策略选型](/2026/12/26/大模型部署的并行策略选型/)的显存预算一节。

参数漂移是常态。vLLM 与 SGLang 每两三周一个正式版，改名和默认值变化常见，例如 SGLang 的 `--enable-dp-attention` 已废弃，改用 `--attn-dp-size`。

## 权重格式

框架对量化格式的支持矩阵决定选型，不是反过来。

权重格式分两类：只量权重（W4A16，如 GPTQ、AWQ）主要加速 decode；权重和激活都量（W8A8、FP8、NVFP4、MXFP4）才加速 prefill。硬件门槛要核：NVFP4 需 Blackwell，FP8 计算从 Ada 与 Hopper 起，A100 只有 W4A16 加 FP8 KV。

同一模型在不同框架的可用格式不同。发布方常同时给 BF16、FP8、NVFP4、GGUF、MLX 多份，选框架时按"这个框架吃哪种"倒推，而不是先定框架再找格式。

## 并行策略

四种框架都支持 TP、PP、DP，差异在实现边界。维度本身的定义、单机与集群该选哪个、以及按模型权重大小的对照，写在[大模型部署的并行策略选型](/2026/12/26/大模型部署的并行策略选型/)，这里只讲框架之间的差别。

vLLM 在 TP>1 时由 EngineCore 通过共享内存环形缓冲把每步广播到每 GPU 一个 worker 进程；调度器在 EngineCore 内检查 EOS、stop token 和 max_tokens；detokenization 与 stop 串匹配在前端 OutputProcessor。注意力在一个 TP 组内做数据并行，每组一个调度器，前馈层保持张量并行。

SGLang 的注意力组同样一组一调度器，前馈层张量并行，并支持 TP 与 DCP 异构组合。PD 角色可运行时切换。

TensorRT-LLM 保留 NVIDIA 运行时而非其引擎格式，1.3 起旧 TensorRT backend 移除，PyTorch 为唯一执行后端。

LMDeploy 的 `autoget_backend` 在 TurboMind 支持该架构时优先用 TurboMind，否则回落 PyTorch 引擎。

四者默认都重叠 CPU 调度与 GPU 执行。选型时要问的是：你要的并行组合（尤其 PD 分离加大 EP、异构 TP/DCP）在哪个框架是正式能力而不是实验开关。

## KV cache 卸载到哪一层

四层结构，从上到下：GPU 显存、主机内存、本地 NVMe、分布式存储集群。

L1 是显存里的 RadixAttention 前缀缓存。L2 是主机内存。L3 是本地 NVMe 或分布式存储。SGLang 的 HiCache 把这三层统一起来，用 HiRadixTree 记录每段 token 的 KV 存在哪一层，可以是 GPU、CPU、L3 或多层同时。开启分层缓存要求主机内存分配量大于设备显存分配量，所以该比例必须大于 1。

L3 后端有四类实现。Mooncake 用 RDMA 与多网卡做零拷贝传输，把多台服务器的内存组成分布式内存池，集群内所有实例共享 KV，跨 attention-TP 与 PP 分片时靠 `--hicache-storage-head-partition` 与 `--hicache-storage-layer-partition` 对齐分块网格。NIXL 提供统一 API 接多种插件，包括 DeepSeek 的 3FS、GDS 和 S3 兼容对象存储。AIBrix KVCache 是生产就绪的卸载框架。LMCache 是 HiCache 的替代方案，定位为企业规模的 KV cache 层。

PD 分离下两侧都可开 HiCache，decode 侧开启后 decode 输出也写回 L3。

SSD 卸载的收益有实测边界。Mooncake 的多轮对话基准显示，在 HiCache L1+L2 之上加 Mooncake 加 SSD 卸载，被淘汰的缓存条目写入本地 NVMe 而非丢弃，改善的是 prefill 的 TTFT 与输入 token 吞吐。收益来自复用命中，不来自容量本身。

## 卸载到独立存储集群

把 KV 从主机内存再往下放一层，落到专门的存储设备或分布式存储，这是 2026 年的新形态。

华为的做法是灵衢 UnifiedBus 加 OceanStor M900。UnifiedBus 是华为定义的统一互联标准协议，同时支持内存语义、IO 语义和网络通信语义，配套 RTP 作为其标准可靠传输层，UBoE 提供对接以太网的协议接口，可直接用现有以太网交换机组网。M900 是基于 UnifiedBus、支持一跳直连的 L3.5 层 PB 级 KV 缓存集群。

关键收益在搬运次数。传统 PCIe 加 RoCE 架构中，NPU 访问 SSD 池可能需要 5 次数据搬运，M900 减到 1 次，IO 时延与首 token 时延降低超过 50%。M900 用混合介质加 Retention 优化算法，把 SSD 读写寿命提升 16 倍，针对 KV 的高频读写做保障。

互联形态上，超节点内用近铜远光，昇腾 960 超节点用 5500 个 NPO 光引擎 Hi-ONE 替代 4 万 8 千颗 800G 光模块，功耗降超 550 千瓦，系统无故障运行时间提升一倍，系统可用度 99.8%。多个超节点之间用灵衢网络或 RoCE 连接。二层 CLOS 四平面组网最大 51.2 万卡，配合多轨道拓扑最大支持 100 万卡。

无损网络不是单一技术名词，指的是这条链路上的组合：超节点内是 UB 的内存语义直连，跨节点是 RoCE 或以太，可靠性在物理层、链路层、网络层、传输层逐层加机制，光路上做百纳秒级故障检测与保护切换。把它理解为"KV 缓存集群用带可靠传输与快速保护切换的无损以太网/UB 互联"更准确。

选型判据：KV 卸载到什么层级，取决于复用半径。单实例内复用留在 L1；同机多实例共享到 L2；跨实例、跨节点复用才值得上 L3 分布式存储；Agent 长会话与 PB 级缓存才需要 L3.5 的独立存储集群。层级越高，搬运次数和时延越要单独测，不能只看容量。

## 大规模服务的 SLA

SLA 指标必须是四个，不是 token 数：TTFT、TPOT、端到端延迟、吞吐。容量口径用 goodput，即同时满足 TTFT 与 TPOT 约束的最大请求速率，不是裸吞吐。DistServe 的对照是在给定 SLA 线下比较每 GPU 可满足的最大速率，原系统约 2.8 reqs/s，分离后在同样约束下更高。

压测要报分位数不报均值。TTFT P50 与 P95 分开记，长请求的预填充会拉高 P95。排队指标看队列长度、running 与 waiting 序列数、token backlog、KV cache 利用率。`retracted_reqs` 大于 0 是 KV 不够的信号。

限流在 token 级不是请求级。同一请求的输入 4K 与输入 200K 对服务的压力差两个数量级，按请求数限流会放过长请求。

降级路径预先定义：重试、回退到小模型、返回缓存结果、服务降级。降级不是运行时临时决定。

扩容有冷启动时，需要最小热副本、预测性扩容或预热池。模型加载由 frontend、sidecar、init container 还是 backend 负责可以自选，但必须唯一所有者、完整性校验、版本原子切换，且 readiness 语义清楚。

## 大规模服务的 HA

分层冗余：计算层、网络层、应用层各留余量。

网关层做模型代理、超时重试、failover、灰度、token 级限流与额度管理、连接级并发控制。这一层是 HA 的入口，不能省。

副本层至少两个可用区或两个机柜。健康检查不能只看端口通，要看能否真正接推理请求：配置里写着可用、健康接口能回包、实际能接请求，是三个不同状态。

发布用 canary 或影子流量，设回滚门槛。保留旧镜像、旧配置与旧模型工件。回归用 golden prompt 集比对 greedy token 一致性、schema 合规、tool call、reasoning、结构化输出、logprobs 与流式事件。

故障域要算到 KV 层。PD 分离下 P 池挂了 D 池的在途请求怎么办，L3 缓存集群挂了是退化到 L1 还是拒绝服务，这两条要写进预案。缓存层是共享的，它故障的影响面比单个副本大。

监控缺口要覆盖三层：队列长度、KV cache 使用率、投机接受长度。只监控 GPU 利用率和 QPS 的服务，在长上下文场景下看不出问题。

## 尚未验证的部分

上述框架能力、HiCache 分层、Mooncake/NIXL 后端、灵衢与 M900 的搬运次数与寿命数据，都是文档与发布方口径。我没有在本地集群上做过分层缓存的命中收益实测，也没有多节点 PD 分离的对照数据。M900 的 50% 首 token 时延下降是相对传统 PCIe 加 RoCE 的口径，不是相对某套具体部署。本地要落地时，先用单机跑 L1 与 L2 的命中基线，再加 L3 对比，最后才考虑独立存储集群。
