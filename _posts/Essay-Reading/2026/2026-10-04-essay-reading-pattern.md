---
title: "(ISCA'26) Patterns behind Chaos: Forecasting Data Movement for Efficient Large-Scale MoE LLM Inference"
date: 2026-10-04 15:44:31 +0800
categories: ["Essay-Reading", "2026"]
math: true
published: true
---

![img](/assets/img/posts/essay-reading/3143301-20260921224805607-2103910113.png)

## 总结

- 对 SOTA MoE 模型中的**数据搬运**在**时间和空间**方面进行了分析。
- 基于性能分析提炼出了针对 MoE 服务系统设计的 6 点洞察。
- 在 wafer-scale GPU 架构和现有 GPU 系统上进行了验证，实现了吞吐和速度的提升。
- 将采集到的数据进行了[开源](https://huggingface.co/datasets/core12345/MoE_expert_selection_trace)。
- 论文核心数据规模：4 个 2025 年 SOTA MoE 模型，超过 24,000 个请求，>2000 GPU hours，>150 GB JSON trace，>70,000 条专家选择 trace。
- 模型：
  - DeepSeek V3：671B，256 experts。
  - Llama4-Maverick128E：402B。
  - Qwen3-235B：235B。
  - Kimi K2：1000B。
- 结论：
  - wafer-scale GPU 上，轻量架构修改带来平均 **6.6×** MoE serving 吞吐提升。
  - 现有 8×H100 多 GPU 系统上，prefill-aware expert placement 带来最高 **1.25×** 加速。

### 存在的问题

- 对现有 SOTA MoE 模型的数据搬运特征分析将会提供更多优化的机会。
- 在时间层面的数据搬运特征将提供**预取、缓存、复制专家权重**的优化能力。
- 在空间层面的数据搬运特征将提供**负载均衡、提升硬件使用率**的优化能力。
- 针对时间/空间层面特征，论文提出三个疑问：
  - 先前被选中的专家与后面被选中的专家是否具有相关性？
  - 观察到的专家选择偏差背后有明显的规则吗？
  - 不同的任务是否会激活不同的专家？

### 背景补充：为什么 MoE 数据搬运重要

- MoE 每层有多个 expert，每个 token 只路由到少量 expert。
- 与 dense LLM 不同，MoE 的 expert 选择在 gating 完成前未知，带来动态随机性。
- 论文图 2 显示：以 DeepSeek V3 4K 序列为例，MoE 相关数据搬运（MoE All-to-All 与 MoE Weight）占不同服务配置总延迟的 **60%–90%**。
- 已有系统多采用 system-centric 优化，例如 CPU offload、多 GPU 通信优化、PIM 等；本文反过来采用 model-centric、system-agnostic 的 profiling，提炼跨平台洞察。

## MoE 系统的性能采集与系统性洞察

- 在四个 MoE 模型上进行了**以数据搬运为中心**的性能采集，分析**专家选择行为**。
  - Deepseek V3 (671B)
  - Llama4-Maverick128E (402B)
  - Qwen3-235B (235B)
  - Kimi K2 (1000B)
- 数据来自 SGLang 部署在 8×H100 DGX 与 8×H200 AWS 实例，覆盖 MMLU、MMLU Pro、ChineseSimpleQA、LiveCodeBench 等任务。

### 分类方式：时间与空间关系

![img](/assets/img/posts/essay-reading/3143301-20260921231706452-1178154607.png)

- **时间关系**：分析当前专家选择模式对未来专家选择模式的影响。
  - 效果：根据相关模式，通过**预取、缓存、数据迁移**实现单元级优化策略。
    - 例如在 multi-chiplet / 多 GPU 系统中，预先缓存专家权重在本地 DRAM 中将大幅减少 GPU 之间的通信量。
  - 方法：分析**层间、token 间与 prefill-decode 间**的相关性。
- **空间关系**：分析在一定时间窗口内专家在多个计算单元间的激活分布。
  - 效果：根据相关模式，通过**优化专家放置、工作负载均衡**来减少负载不均，降低数据搬运并提升硬件利用率。
  - 方法：分析**单专家激活不均**与**专家对之间的协同激活关联**。

#### 时间关系

##### 层间关系（论文 Ob1）

- 主要关注：在**前一层选择专家 $i$** 的情况下，**当前层选择专家 $j$** 的条件概率。
  - 相关性模式受**模型架构**影响；**相同模型不同层间**与**不同模型**之间都有所不同。
  - 结合空间关系中的单专家激活情况，可以分析出激活较多的专家。
- 方法：通过条件 CDF 衡量给定当前层激活专家 $e_i$ 时，下一层激活专家 $e_j$ 的条件概率 $P(e_j \mid e_i)$ 的累积和。

![img](/assets/img/posts/essay-reading/3143301-20260920175205930-1936510290.png)

- 论文结果：关注下一层排名前 20% 的候选专家，就能捕获：
  - DeepSeek V3：50%
  - Qwen3：65%
  - Llama4：77%
  - Kimi K2：56%
- 说明下一层专家选择高度集中且可预测；Llama4 最强，DeepSeek V3 最弱。
- 热力图中还有白色点和亮竖线：白点表示特定专家对跨层共激活概率显著更高；亮竖线表示某些专家无论上一层选什么都常被选，是“普遍热门专家”。

##### token 间关系（论文 Ob2）

- 研究相同层内，相邻两个 token 选择专家的关系。
  - 对角模式说明：同层内**相邻 token 更倾向于选择相同专家**。
  - 浅层时对角现象不明显，深层更明显。
- 方法：同样用条件 CDF 分析 $P(e_j \mid e_i)$。

![img](/assets/img/posts/essay-reading/3143301-20260921201504262-1198406069.png)

- 论文结果：关注下一个 token 排名前 20% 的专家可捕获：
  - DeepSeek V3：47%
  - Qwen3：62%
  - Llama4：80%
  - Kimi K2：53%
- 说明相邻 token 专家选择也比较集中；Llama4 最强，DeepSeek V3 最弱。

##### Prefill-Decode 层的相关性（论文 Ob3）

![img](/assets/img/posts/essay-reading/3143301-20260921201944012-1287774385.png)

- prefill 和 decode 在前后层激活的专家对模式高度相近。
- 意味着可以在 prefill 阶段收集信息，提高最初 decode 效率，直到 decode 阶段收到足够信息。
- 方法：通过 Spearman 比例研究整个模型各层，比较 prefill 和 decode 热力图。
  - $|\rho| > 0.7$：强相关。
  - $0.4 \le |\rho| \le 0.7$：中等相关。
  - $|\rho| \le 0.4$：弱相关。
- 论文结果：大多数层强相关，少数中等相关。
- 单专家层面：
  - prefill 阶段选中频率 top-5 的专家，覆盖 decode 阶段 top-5 专家的约 **60%**。
  - top-10 时约 **75%**。
  - top-20 时约 **90%**。
- 这意味着 prefill 阶段信息可以用于预测 decode 阶段专家。

![img](/assets/img/posts/essay-reading/3143301-20260921225240195-1655319414.png)

#### 系统层面对时间关系的洞察

- 时间关系提供在**单个计算单元**上实现**细粒度、动态**策略来降低数据搬运。
  - 例如读取远程内存中的专家权重时，通过缓存、迁移与预取降低数据搬运开销。
- 层间关系与 token 间关系复用距离不同，适合不同内存层级：
  - 层间关系：连续 MoE 层紧邻执行，reuse distance 短，适合 LLC / 快而小的内存。
  - token 间关系：新 token 需经过所有层后才生成，reuse distance 长，适合本地 DRAM / 慢而大的内存。
- 可推广到：
  - multi-chiplet：LLC + 本地 DRAM。
  - CXL：本地 DRAM + 远程 CXL 内存。
  - SSD offload：DRAM + flash。
  - PIM：本地与远程 DRAM die。

<a id="Ob1"></a>
**Insight 1（论文对应 Ob3）：Prefill 数据驱动预测**

- 利用 prefill 阶段收集到的专家选择 trace 预测 decode 阶段的专家选择。
- 对 PD 分离架构非常重要：prefill 和 decode 可在不同机器执行。
- 在 decode 初期历史上下文稀缺时尤其有价值。

<a id="Ob2"></a>
**Insight 2（论文时间关系延伸）：跨层级内存管理**

- 层间关系与 token 间关系允许通过动态专家预取和各层级内存缓存提高效率。
- 例如 multi-chiplet 中每个 die 有 LLC 和本地 DRAM，形成二级内存层级：
  - 快速较小的 LLC 存放短期使用的专家，即层间关系预测的专家。
  - 较大且长期使用的专家，即 token 间关系预测的专家，存放在 DRAM。
- 也可指导其他架构：
  - 基于 CXL 的本地 DRAM + 远程 CXL 内存系统。
  - 采用 SSD 卸载的 DRAM + flash 存储系统。
  - PIM 本地/远程 DRAM die。

#### 空间关系

论文研究专家选择的空间关系：
- 单个专家激活的不均衡情况；
- 专家对选择的亲和性分析。

##### 单个专家激活的不均衡情况（论文 Ob4）

- 研究每一层专家选择频率，发现一部分专家比其他专家激活次数超过 **16×** 的显著偏移。
- 进一步研究不同任务下选择模式变化，发现工作任务特征不同会显著影响专家激活不均衡。
- 论文用 Llama4 layer 7 展示：
  - 专家激活分布非均匀。
  - 专家选择与任务类型强相关。
  - 语言变化时，即使内容相同，专家激活模式也显著变化。
- 工作负载不均衡要求服务系统：
  - 对经常使用的专家**复制**或**去中心化**。
  - 根据任务特征优化专家分布，减少数据搬运。

![img](/assets/img/posts/essay-reading/3143301-20260922101419862-926231494.png)

##### 专家对之间激活的亲和性（论文 Ob5）

- 研究同层下特定专家对共同激活的情况，发现某些专家对共同激活倾向明显。
- 通过 CDF 发现，前 10% 激活频繁的专家对覆盖了 **60%–80%** 的专家激活情况，偏移性明显。
- 注意：Llama 在每一个 MoE 层上只选择一个专家；DeepSeek 和 Qwen 才会在一层选择多个专家，因此才有专家对共激活关系。
- DeepSeek 热力图中频繁激活专家对沿红线分布，反映其路由限制到相邻节点以减少通信开销。
- 这要求将共同激活的专家分散到不同节点上，实现负载均衡。

#### 系统层面对空间关系的洞察

- 空间关系允许实现**粗粒度、静态**策略，解决跨系统**工作负载不均衡**问题。
- 可以在系统启动时或周期性重新分布时采用，例如每 10 分钟。

<a id="Ob3"></a>
**Insight 3（论文对应 Ob4, Ob5）：专家放置感知的工作负载策略**

- 通过专家放置信息设计工作负载均衡的任务分布策略。
- 工作负载分配给系统单元时，专家放置需要从**负载均衡**方向考虑。
- 传统多 GPU 系统尝试将专家分配给本地 GPU，避免跨单元通信。
- 在多阵列 GPU 下可考虑将任务分配给远程芯片，因为跨单元通信更快，工作负载更均衡。

<a id="Ob4"></a>
**Insight 4（论文对应 Ob4）：热点专家的去中心化**

- 对经常使用的专家实现**复制/去中心化**，实现负载均衡。
- 专家偏斜导致工作负载不均衡和资源利用率次优。
- 复制热门专家到多个计算单元可分散负载。
- 避免同一单元内共置多个热门专家，可进一步均衡负载。

<a id="Ob5"></a>
**Insight 5（论文对应 Ob5）：专家对的分离**

- 分离常见的成对激活专家，提升并行度。
- 某些专家频繁同时激活，共同激活模式强。
- 将共激活专家分配到不同计算单元可最大化硬件并行，避免工作负载集中。
- 但分离也引入跨单元通信开销，需要在并行度与通信开销之间 tradeoff。
- 可考虑在通信库层面对共同激活专家预测，进而优化逻辑拓扑。

<a id="Ob6"></a>
**Insight 6（论文对应 Ob4）：工作负载感知的服务系统**

- 充分利用工作负载信息，例如任务类型/语言，让专家迁移在服务开始时完成。
- 例如任务元数据可以帮助系统主动调整专家放置，降低通信并实现负载均衡。
- 英文查询和中文查询会激活不同专家子集。
- 任务到专家映射只需要每个模型一次性离线 profiling，部署期间可复用。

### 本节的一些类似延伸工作

有很多工作已经直接通过训练一个轻量的 pre-router 的方式，在软件层面实现专家缓存/预取/负载均衡：
- DAC'26 的 [ExpertFlow](https://arxiv.org/html/2410.17954v2#bib.bib8)
- AAAI'26 的 [CommitMoe](https://ojs.aaai.org/index.php/AAAI/article/view/39454/43415)

论文 Related Work 还提到：
- MoE 行为研究：Mixtral、OLMoE、SGLang blog 等。
- 数据搬运优化：Lina、SmartMoE、LYNX、Pre-gate MoE、Sida、MoE-Lightning、Eliseev & Mazur 等。
- Wafer-scale / chiplet：WSC-LLM、MoEntwine、WaferLLM、HDPAT、Hecaton 等。

## Case Study I: 晶元规模（wafer-scale）GPU 架构上 MoE 服务系统的设计

这一部分是笔者陌生区，所以多记录一些。

- 文章通过**任务分配算法**与利用时间关系，构建了一个数据驱动的预测器。
- 对架构进行了一些修改来支持这些策略。

### 概念

- wafer（晶圆）：薄、圆形半导体材料片，通常是硅，上面制造集成电路。
- die（晶粒）：晶圆上蚀刻或印刷的单个集成电路。
- chip（芯片）：经过封装后的晶粒，封装提供保护、电气连接和安装点。

![img](/assets/img/posts/essay-reading/3143301-20260927205243489-820026031.png)

![img](/assets/img/posts/essay-reading/3143301-20260927205809723-1688076392.png)

### 未来 GPU 架构的趋势

以下术语可能混用“芯片”与“芯粒”，因为我们不考虑封装技术。

- Multi-Chiplet 多芯粒设计用于克服摩尔定律与光掩膜维度限制，成为目前 GPU 主流架构模式。
  - 封装技术：TSMC CoWoS、三星 X-Cube、Intel EMIB。
  - AMD MI300 集成 8 个 compute chiplets。
  - NVIDIA Blackwell 采用 2 chiplets。
  - 论文写作时预计 Rubin 可能采用 4 chiplets；后续新闻称 Rubin 已确认采用 2 chiplets，主要原因可能是良率与 CoWoS-L 封装工艺。
- 目前正在趋向 wafer scale 晶圆级系统。
  - TSMC System-on-Wafer（SoW）可能在单个晶圆上有 24 个计算芯片与 96 个 HBM 芯片，集成在超过 200,000 mm² 的晶圆上。
  - 典型晶圆级多芯粒 GPU 包含多个单元，每个单元有 GPU 芯片与多个 HBM 芯片，通过 Mesh 拓扑互联。
  - 这样的系统有超过 3TB HBM，以及 PFLOPS 级计算能力。
- GPU 芯片与本地 HBM 芯片通过 Local-Silicon-Interconnects（LSI）连接。
  - 相邻 GPU 芯片通过 LSI 垂直通信，或 XSR SerDes 链路水平通信。
  - 即使提供 Tera 级通信带宽，GPU 片间仍是最主要瓶颈。
  - 远程数据访问跨芯片间链路多跳实现，导致更高延迟。
  - 多个芯片同时远程 HBM 访问导致带宽冲突与流量拥塞，进一步降低表现。

![img](/assets/img/posts/essay-reading/3143301-20260922143419462-618890738.png)

#### 晶圆级别 GPU 编程模型的背景

- 开放性问题，但有两个可预见的主要方向：
  - **类似多 GPU 的编程模型**：
    - 2D Mesh 拓扑限制每个 die 只有相邻 die 能直接通信。
    - 提供对单芯片细粒度控制，但偏离工业界趋势：Blackwell 和 Rubin 集成两个芯片，但 MIG 相对隔离，无法通过 MIG 使用 D2D 通信，芯片之间只能通过 10–100× 更慢的 NVLink 或 PCIe 通信，降低多芯片封装优势。
    - 发展多 GPU、晶圆级芯片需要大量架构改变，重新设计 D2D/C2C 控制器工作流，以及 LLC 结构分布。
  - **类似单 GPU 的编程模型**：
    - 本篇工作采用单 GPU 编程模型：将整个晶圆抽象成统一 GPU，从软件中抽象多芯片拓扑、数据搬运，对用户就是一张完整芯片。
    - 原因：
      - 与现有主流 GPU 编程模型相同。
      - 消除显式通过 NCCL/NVSHMEM 等跨芯片通信复杂度。
    - 缺点：所有优化负担交给硬件，软件无法显式管理跨芯片数据搬运，架构层面优化非常重要。

### 对未来 GPU 芯片的挑战，以及提出的方案

未来晶圆级 GPU 已可以装下整个 MoE 模型，但带来两个挑战：

- **任务分配方式过于简单。**
  - 现有 GPU 集成一个 CPU 在 SoC 上作为命令处理器，分配任务给 SM。
  - 传统处理器均等看待每一个 SM，没有考虑物理位置与数据放置。
  - 状态无关的分配方式导致**大量 D2D 流量**，忽略 MoE 专家选择偏斜性，导致硬件低应用率。
- **本地 HBM 管理不足。**
  - 现有 GPU 将所有 HBM 芯片看作统一内存空间。
  - 但晶圆级 GPU 访问远程 HBM 的时间远大于访问本地 HBM。
  - 被频繁访问的远程 HBM 中的专家权重可以缓存在本地 HBM，但现有 GPU 无法区分。

因此：
- 基于 [观察 3](#Ob3)，本文提出**任务分配算法**与**多层级、数据搬运感知的命令处理器架构**。
  - 显著降低专家放置与跨芯片选择偏移带来的**工作负载不均**，降低 **D2D 流量**。
- 基于 [观察 1](#Ob1)、[观察 2](#Ob2)，本文提出**数据驱动预测器**与**硬件管理的 HBM 架构**。
  - 本地 HBM 缓存经常访问的远程专家权重。
  - 预测器分析与预测选择模式，通过预取缓存远程专家到本地，降低 D2D 流量。

### 框架设计

![img](/assets/img/posts/essay-reading/3143301-20260922143419462-618890738.png)

结合代码：
- [wafer_scale_gpu_moe_sim](https://github.com/zhongkaiyu/waferscale_gpu_moe_sim)
- [moe_exp_placement](https://github.com/zhongkaiyu/moe_exp_placement)

代码中大部分细节与原文对应，但也有需要澄清的地方。

#### 概览

- 如图中粉色部分所示。
- 重新设计命令处理器 CP：
  - 全局 CP：管理系统级别的专家选择与放置信息，用于资源管理。
  - 本地 CP：放置在芯片中，负责任务分配。
- 扩展 D2D 控制器：
  - 地址翻译单元 ATU：远程数据复制后，将远程 HBM 地址翻译到本地地址。
  - 预测单元 PDU：预测重要的需要复制的远程数据。
- 全局与本地 CP 调度逻辑实现在 `Simulator._schedule_next_request` 中，构造事件放入模拟器事件队列。
- `resource_manager.py` 和 `events.py` 中，`resource` 通过 `resource_type` 抽象不同资源类型，`event` 抽象工作任务，`ResourceManager` 管理资源，并在资源忙碌时将任务放入事件队列等待。
- ATU 通过 `address.py` 中的 `Addr_expert` 与 `Addr_chip` 实现：
  - `Addr_expert` 用于专家切片的逻辑地址。
  - `Addr_chip` 用于 chiplet 的本地地址。
- PDU 通过 `simulator.py` 中的 `_pred_next_token` 实现。

> `simulator.py` 要是能抽象一点，分成多个类就好了，读起来太累。

#### 关键数据结构

- 全局 CP 数据与 PDU 预测表。

![img](/assets/img/posts/essay-reading/3143301-20260927213915590-427505221.png)

- 全局 CP 数据：
  - 专家分布表存储**专家的初始所在芯片 ID 与分布状况**。分布状况用 n 位二进制码表示，1 表示专家出现在对应位的芯片上。
  - 跨 token 热力图记录专家随时间的激活模式，提供预测生成的历史数据。

![img](/assets/img/posts/essay-reading/3143301-20260927214157956-1061388799.png)

- PDU 预测表：
  - `cp_en`：代表“专家是否需要缓存到本地”。由全局 CP 计算并传递到每个芯片。
  - `is_local`：跟踪专家是否已经缓存到本地。

#### kernel 启动时的工作流

![img](/assets/img/posts/essay-reading/3143301-20260927214942944-1689895313.png)

- (1) kernel 启动。
  - CP 执行**任务分配算法**，将 MoE kernel 分解成**每个芯片的子 kernel**。
  - 执行预测器，预测需要进行的**远程数据复制**。
- (2) 全局 CP 将子 kernel 和预测信息发送给本地 CP。
- (3) 本地 CP 分配任务给 SM。
- (4) 配置 D2D 控制器的预测表，管理本地 HBM。
- 计算完成后，本地 CP 收集专家复制信息，发送给全局 CP，更新专家分布信息。

#### 远程数据访问与本地数据访问的数据流

![img](/assets/img/posts/essay-reading/3143301-20260927215522100-253960991.png)

远程数据访问，关注图中**绿色**数字与箭头：

- (1) SM 读取不存在本地 HBM 的数据。
- (2) D2D 控制器按惯例路由请求。
- (3) 数据返回前，PDU 检查预测表。无论是否需要复制，远程数据都发送给 SM。
- (4,5) 如果数据需要复制，PDU 将数据写入 LLC(4) 和本地 HBM(5)，在 ATU 中更新地址，并将预测表中的 `is_local` 设置为 1。

本地数据访问，关注图中**蓝色**数字与箭头：

- (1) SM 读取已经缓存在本地 HBM 中的远程数据。
- (2) ATU 翻译远程地址到本地地址，并将需求重定向给 LLC。
- (3) LLC 和内存控制器读取数据并提供给 SM。

### 算法设计

主要介绍**任务分配算法**和**数据驱动预测器**。

#### 任务分配算法

- 初始化获取每个芯片的工作负载。
- 根据每个专家的请求数进行升序排序。
- 遍历每一个（专家，请求数）：
  - 根据需要的专家在不同芯片上的分布情况，获取其对应的邻居。邻居是能够直接通过 D2D 链路快速访问的芯片，形成候选表。
  - 根据工作负载进行排序。
  - 将请求分配给候选芯片：
    - 每次都根据代价模型选择代价最小的芯片，并生成工作请求等待后续下放。
    - 代价模型包括：(1) DRAM 读取；(2) 计算；(3) D2D 通信开销。
    - 随后更新每个芯片的工作负载。
- 最后合并同一 die 的块，生成最终分配计划。

论文算法 1：

- 输入：`expert_reqs_dict`，`expert_die_map`。
- 输出：`allo_plan`。
- 候选列表：存储专家权重的 die + 相邻 die。
- 限制候选总数：论文中块大小为 50；开源仿真器中实现为 512。
- 代价模型：计算延迟 + DRAM 数据访问延迟 + D2D 通信延迟的线性加和。

> 一些思考：这里其实能做的还有很多，例如：
> (1) 每个芯片的工作负载是否可以轻量化、无侵入获取？还是通过理想建模实现？在线/离线区别，以及 eBPF 等 profile 工具。
> (2) 任务不是立刻下放，而是在完成所有请求分配后才下放。因此更新模型应怎样更新每个芯片工作负载？进一步，修改成“下放 + 轻量化获取新工作负载”会出现怎样影响？

#### 数据驱动预测器

- 全局 CP 根据当前 MoE 专家选择信息，在每个芯片上预测下一个 token 选择的专家信息。
- 预测结果传输给本地 CP，配置 PDU 并指导本地 HBM。
  - 首先，基于当前选择的专家信息选择对应行。
  - 然后，从对应行中根据 TopK 选择预测专家；仿真中为 20%。
  - 最后，将这些专家作为预测下一个 token 选择的预测结果。
- 专家权重复制：选取当前选择专家、远程专家与预测选择专家的交集。
- 例子：某 die 当前计算专家 1 和 4，预测下一 token 使用专家 2、4、6；由于当前只读专家 1 和 4，只复制专家 4 到本地 DRAM。

### 评估

- 方法：事件驱动仿真器与实际部署匹配。
- 模拟器：Python 自研 multi-chiplet GPU 模拟器，建模 LLC、HBM、计算单元、D2D 链路，中央资源管理器捕捉竞争与拥塞。
- 验证：8×H100 DGX 与 8×H200 AWS，误差 <5%。
- 指标：decode 阶段 MoE 层吞吐。
- 硬件配置：
  - Dojo：5×5 2D mesh。
  - TSMC SoW：8×3 2D mesh。
  - 每个 chiplet H100-like：1000 TFLOPs FP16，80GB HBM，3.35TB/s 本地 HBM 带宽，1.7TB/s inter-die 带宽。
  - Dojo-Enhanced：每 die B300-like，8TB/s DRAM BW，2TB/s D2D BW，180GB，4500 TFLOPs。
  - ![img](/assets/img/posts/essay-reading/3143301-20261004152641474-959058597.png)
- Baseline：
  - Base：EP-like 数据放置，每个 die 等量专家，但不考虑专家放置，所有 die 处理相同专家计算。
  - EP：每个专家计算分配到其所在 die，消除 D2D 通信，但可能严重负载不均。
  - Allo Only：只用任务分配。
  - Pred Only：只用数据驱动预测器。
  - Allo+Pred：两者结合。
- 模型与工作负载：Qwen3 与 DeepSeek V3 真实 trace，MMLU、MMLU Pro、ChineseSimpleQA、LiveCodeBench，>24,000 请求/模型。
- 结果：
  - Allo+Pred 吞吐提升：Allo 为本文的分配策略，pred 为本文的预测策略。
    - ![img](/assets/img/posts/essay-reading/3143301-20261004152848561-1694518954.png)
  - 芯片架构：
    - Dojo：6.0×
    - TSMC：7.5×
  - 与 EP 比较：小 batch 4096 时接近 EP；batch 16,384 时达到 1.44×。
  - Hop reduction：
    - Pred Only 降低 4.5×。
    - Allo Only 降低 142×。
    - Allo+Pred 降低 213×。
    - ![img](/assets/img/posts/essay-reading/3143301-20261004152900458-1255457205.png)
  - DRAM 访问分解。：
    - 分解成本地读，远程读和本地写。
    - 多数远程读转为本地读。
    - ![img](/assets/img/posts/essay-reading/3143301-20261004153133329-1882676774.png)
  - Host CPU 实现开销：
    - Dojo：DeepSeek 5.2%–6.4%，Qwen3 11.1%–14.2%。
    - Dojo-Enhanced：DeepSeek 19.3%–23.8%，Qwen3 42.0%–51.6%。
    - ![img](/assets/img/posts/essay-reading/3143301-20261004153217373-1064852251.png)
  - 面积与功耗：总开销 <0.04%。

## Case Study II: 真实 GPU 集群上的 Prefill-Guided Decode 专家放置

### 动机

- 大规模 MoE 服务（200+ GPU）中，工作负载不均衡是最大挑战之一。
- EPLB 动态调整专家放置，但每 3000+ steps 触发，依赖周期性 profiling。
- 初始约 1000 个 decode token 没有 profiling 数据，如何设置专家放置？
- 短输出请求尤其严重，EPLB 来不及收集足够数据。
- 基于 Insight 1：prefill 与 decode 阶段专家选择有时间相关性，可用 prefill 信息指导初始 decode 专家放置。

### 算法 2：Prefill-Guided Expert Placement

- **Remap-based 算法**：
  - 保持每 GPU 专家数不变。
  - 按 roofline cost 降序排序专家。
  - 贪心将每个专家分配到负载最低的 GPU，容量约束为每 GPU $E/G$ 个专家。
- **Duplication-based 算法**：
  - 每 GPU 预留额外专家槽 $R$。
  - 从默认连续布局开始，例如 GPU-0 放专家 0–15，GPU-1 放 16–31。
  - 贪心添加最多 $R$ 个额外副本/GPU，每步选择能最大程度降低瓶颈负载 $\max_g \text{load}_g$ 的 (expert, GPU) 对。
  - 被复制专家的 token 在所有副本间均匀分配。
- 两个算法都用 roofline-based cost model 估计每 GPU 负载。

### 方法

- 部署 Qwen3-235B + SGLang，8×H100，NVLink。
- 分布式 profiler：在 SGLang 插入 `cuda.Event` 计时，分别测 attention、top-k、all-to-all、MoE。
- 通过 SGLang `init_expert_location` 接口操作专家放置。
- MoE 后端：DeepEP。
- `ep_dispatch_algorithm` 设为 `dynamic`，使 token 均匀分配到复制专家副本。
- 指标：MoE 计算时间，即三个 expert linear layers，排除 attention、all-to-all、top-k。
- 模型：Qwen3-235B，94 MoE 层，128 experts/层，选 8。
- 数据集：MMLU 与 Global-MMLU，batch size 64–16,384。
- Baseline：
  - Default：Qwen/SGLang 标准连续放置。
  - Best：oracle decode 选择下的理论最优。
  - Worst：理论最差。
  - Remap：本文 prefill-guided。
  - Dup：本文 prefill-guided，每 GPU 一个额外槽，128+8=136 experts/层。

### 结果

![img](/assets/img/posts/essay-reading/3143301-20261004153633307-1954826543.png)

- Remap 与 Dup 相对 Default 分别加速 **15.5%** 和 **12.5%**。
- 相对 Worst 超过 **2×**。
- 两者都在 Best 的 **10%** 以内，而 Best 使用实际不可得的 oracle decode 信息。
- 8-GPU EP 规模下，每 GPU 每层 16 experts，默认布局下 max/min 执行时间比仅约 1.3×，因此提升受限；更大 EP 规模下负载不均更明显，预期加速更大。
