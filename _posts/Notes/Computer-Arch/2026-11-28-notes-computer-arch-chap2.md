---
title: "内存架构设计"
date: 2026-11-28 19:29:14 +0800
categories: ["Notes", "Computer-Arch"]
math: true
published: true
order: 2
---

**Memory Hierarchy Design.**

本篇笔记将覆盖原书第二章和附录B的相关内容。过时的内容笔者自己替换了。

## 引入

- 程序员们想要无限大的高速内存，但天下没有免费的午餐。
- 我们必须在**开销**与**性能**之间进行权衡。
  - 快的内存贵，慢的内存便宜。
  - 设计的目的：降低对**高速内存的每字节访问开销**，同时提供**访问慢的内存与访问高速内存的速度相同**的假象。
- 现代处理器对**带宽**的极高要求与DRAM技术的带宽受限
  - AMD Ryzen 9 9950X3D 每周期可以发起 6 次数据内存引用（4 次读 + 2 次写）。16 cores + 5.7 GHz + 每周期 32 字节的取指 = 11.7 TB/s 峰值吞吐。[^8]
  - DDR5-6400 主存的峰值带宽只有 102.4 GB/s. HBM 也仅有 3.3 TB/s 的峰值带宽。因此出现了错配。
- 内存架构设计就出现了。
  - 利用**局部性**：进程不可能在一个时候访问所有的数据。
  - 局部性包括：**时间(temporal)** 和 **空间(spatial)**
  - 自上而下：**访问速度递减，内存大小递增，内存造价降低。**

![img](/assets/img/posts/notes-computer-arch/3143301-20261121164603714-725673611.png)

- 传统设计**优化内存访问时间**，考虑**缓存读写时间**、**命中率**、**未命中惩罚**。
- 现代设计也需要考虑**功耗问题**
  - 一个很大的 L2、L3 缓存的功耗会很大，在不工作情况下具有**静态功耗**，在工作时需要考虑静态功耗+**动态功耗**。
  - 个人移动设备，CPU并不激进，但是缓存会带来较大的功耗。

## 缓存

- 缓存缺失：当一个字（word）不在缓存时，需要从**下一级缓存或者主存**中取回。
  - 多个字称为块/行（block/line）。**空间局部性**建议我们取回整个块，因为可能程序很快就会访问这里面的字。
  - 决策：块/行应该如何放置在缓存中。

### 块/行放置策略

#### 组关联策略 (set associative)

- 组（set）是在缓存中的一组块/行。
- 块首先映射到组，然后可以放在组内的任意一个地方。
- 寻找这个块/行的时候
  - 映射地址->组
  - （并行地）搜索这个组找到块/行
  - 如下图所示：
    - index 帮助我们找到对应的组；（全关联策略没有index）
    - Tag 帮助我们找到对应组内的块；
    - offset 找到具体的数据在块内的地址。

![img](/assets/img/posts/notes-computer-arch/3143301-20261121194335823-1245508825.png)

![img](/assets/img/posts/notes-computer-arch/3143301-20261121194618388-905360492.png)

- 组通过取模方式寻找。每组有 n 个块/行 -> n 路组关联策略。
  - 只有一个组：全关联策略。
  - 每组只有一路：直接映射策略。

$$
\text{(Block Address)}~MOD~\text{(Num of sets in Cache)}
$$

![img](/assets/img/posts/notes-computer-arch/3143301-20261121194028120-1771572676.png)

### Cache Miss: 需要替换缓存块/行

- 发生缺失的时候，我们需要替换缓存块。
- 直接映射策略非常简单，就直接替换对应的块就好了，但是对于组关联策略就需要其他的一些策略，这些策略**决定将组内的哪一块换掉**。我们有如下的策略：
  - 随机策略：随机选择组内的一块。部署简单。
  - LRU策略：采用**时间局部性**进行预测，降低换出后面可能需要用到的缓存块的概率。将最久没使用过的缓存块换出。
  - FIFO策略：利用队列进行模拟，降低**记录访问时间的复杂性**，先记录的缓存块先被换掉。
- 在 ARM Cortex-A 芯片中，一般采用 RR (时间片轮转) 或者 伪随机算法。有些 ARM 芯片也会提供 LRU 算法。[^1]
- Intel Celeron 的相关芯片中则采用 LRU 算法。[^2]
- 除此之外还有很多 Cache Replacement 算法，见 Wikipedia[^3]。
- 下图是每1000条指令的数据缓存在**不同关联策略+不同替换策略**下未命中次数。

![img](/assets/img/posts/notes-computer-arch/3143301-20261121203304345-120907165.png)

### 写策略

- 读取数据很容易，因为他们不更改数据。缓存与内存一致。
- **写入数据**就会导致缓存一致性问题。需要以下的策略：
  - **写直达(Write through)**：更新缓存+更新内存。
    - 问题：很慢。写缓存很快，但是写会内存需要很长时间。
  - **写回(write back)**：只更新缓存。当对应的块将被换出时，再写回内存。
- **写缓冲区(Write buffer)**：可用于一起加速两个策略。
  - 将数据直接放置在缓冲区中，缓存可以继续执行其他指令，不需要等待写回内存。
  - **写合并(Write Merge)**：进一步检查缓冲区中的其他块地址，如果匹配，合并它们。

#### 减少写回次数

- 为了进一步减少在换出时的写回阻塞，我们采用 **脏位(dirty bits)**。
- 脏位表示**当前的块是否是脏的（在缓存中修改过）或者干净（没有修改）**。
  - 如果干净，则**不需要**在缓存未命中的时候写回内存。

#### 写策略的对比

- 写回的优势：
  - 提速：写速度几乎等同于缓存速度。
  - 减少带宽：写合并与脏位减少通信量。
  - 降低功耗：内存互联量低于写直达。
- 写直达的优势：
  - 一致性：缓存未命中的惩罚没有写回高。
  - 简单：简化了一致性的实现要求。
  - 多层缓存：写直达更加可行，因为只需写直达下一层缓存，不需要直通主存。

#### 写直达过程中，写缺失的两种做法

- 写分配：在写缺失的时候，先分配一个块，再执行写命中后的写直达。
- 不分配：写缺失不影响缓存。只在下一层缓存/内存中执行写。

#### 进一步降低 stall：区分数据缓存与指令缓存

- load/store指令在单一缓存下会出现结构冒险，导致 stall。
- 因此最简单的方法就是分开数据缓存和指令缓存。

### 缓存缺失分类

3C原则可以讲缓存缺失进行分类：

- 必要性 Compulsory: 首次访问，必然缺失。
- 容量 Capacity: 缓存无法兜底所有指令需要访问内存的总量，必然发生缺失。
- 冲突 Conflict: 缓存不是全关联策略，会因为换出策略导致在缓存内将被访问的缓存行被换出，造成冲突缺失。
- 一致性 Coherent: 多线程/多核心处理器造成的一致性缺失。后续会有所体现。

### 性能衡量

- 缺失率：缓存访问导致缺失的比例。

$$
\text{Miss Rate} = \dfrac{\text{Number of Miss}}{\text{Number of Memory Access}}
$$

- 单纯的缺失率具有**误导性**，因此还有另一个指标成为“每指令缺失数”，或者“每千指令缺失数”。

$$
\dfrac{\text{Miss}}{\text{Instruction}} = \dfrac{\text{Miss rate}\times \text{Memory access}}{\text{Instruction Count}}
$$

- 上述指标仍然没有反应缓存缺失的**惩罚**。因此还有如下的指标“平均内存访问时间”：
  - Hit time 是缓存命中时的访问时间
  - Miss Penalty 是缓存未命中时换出缓存行的时间。

$$
\text{Average memory access time} = \text{Hit time} + \text{Miss rate}\times \text{Miss penalty}
$$

> 假设如下情况：前者为一个 ICache（指令缓存） 和 一个 DCache（数据缓存），后者为一个 UCache（统一缓存）。一个 16 KiB 的 ICache 的每千指令缺失数是 3.82。一个 16 KiB 的 DCache 的每千指令缺失数是 40.9. 一个 32 KiB 的 UCache 的每千指令缺失数是 43.3。 假设一个程序中有 36% 的指令是数据传输指令。对于分离 ICache 与 DCache 的系统，假设指令访存占比为 74%, 数据访存占比为 26%。一次命中需要 1 个时钟周期，一次未命中惩罚是 100 个时钟周期。load/store 指令在统一缓存上需要 1 周期的 stall 来解决结构冒险。请问谁的**缺失率**更低？**平均内存访问时间**在两者间的差别是多少？假设采用写直达+写缓冲策略，忽略写直达过程中的 stall，因为我们有写缓冲区。

**解**：首先我们计算缺失率。这样我们有：

$$
\begin{aligned}
\text{Miss Rate}_{\text{16KiB ICache}} &= \dfrac{\text{Number of Miss}}{\text{Number of Memory Access}} \\
&= \dfrac{3.82}{1000} = 0.0038 \\
\text{Miss Rate}_{\text{16KiB DCache}} &= \dfrac{\text{Number of Miss}}{\text{Number of Memory Access}} \\
&= \dfrac{40.9}{1000 \times 36\%} = 0.1136 \\
\text{Miss Rate}_{\text{32KiB UCache}} &= \dfrac{\text{Number of Miss}}{\text{Number of Memory Access}} \\
&= \dfrac{43.3}{1000 + 1000\times 36\%} = 0.0318
\end{aligned}
$$

对于分离 I/DCache 的系统，指令缺失率为 74%，数据缺失率为 26%。因此整体的缺失率为：

$$
\begin{aligned}
\text{Miss Rate}_{\text{I/DCache}} &= \text{\%Instruction}_{I}\times \text{Miss Rate}_{\text{16KiB DCache}} \\ &+ \text{\%Instruction}_{D}\times \text{Miss Rate}_{\text{16KiB ICache}} \\
&= 74\% \times 0.0038 + 26\% \times 0.1136 = 0.0323
\end{aligned}
$$

这样我们可以发现：UCache 的缺失率稍微低于 I/DCache 缺失率。

我们接着计算平均内存访问时间 AMAT。笔者感觉这道题的解答从第五版开始就有问题，怎么到第七版都没有人发现呢？缺失惩罚是 100 而不是 200。很奇怪。

$$
\begin{aligned}
AMAT_{\text{I/DCache}} &= \text{Miss Rate}_{I}\times (\text{Hit time} + \text{Miss Rate}_{\text{16KiB ICache}}\times \text{Miss Penalty})\\
&+ \text{Miss Rate}_{D}\times (\text{Hit time} + \text{Miss Rate}_{\text{16KiB DCache}}\times \text{Miss Penalty}) \\
&= 74\%\times(1 + 100\times 0.0038) + 26\%\times(1 + 100\times 0.1136)\\
&= 4.2348\\
AMAT_{\text{UCache}} &= \text{Miss Rate}_{I}\times (\text{Hit time}_{I} + \text{Miss Rate}_{\text{32KiB UCache}}\times \text{Miss Penalty}) \\
&+ \text{Miss Rate}_{D}\times (\text{Hit time}_{D} + \text{Miss Rate}_{\text{32KiB UCache}}\times \text{Miss Penalty}) \\
&=  74\%\times(1 + 100\times 0.0318) + 26\%\times(2 + 100\times 0.0318) \\
&= 4.44
\end{aligned}
$$

这样平均内存访问时间反而提示我们 UCache 更高。因此低命中率不代表内存访问时间更快。

> 这一点在 AI 上也是一样的：KV Cache 受限于通信瓶颈的影响，命中 KV Cache 不代表 TTFT 更快——因此出现了激活重计算技术。[^4]

后面的例题涉及到乱序执行处理器与流水线，我们在后面再看。

### 六种缓存优化方式

- 更大的块——降低必要缺失率
- 更大的缓存——降低容量缺失率
- 更大的关联度（减少组的数目，增加组内block的数目）——降低冲突缺失率
- 多层级缓存——降低缺失惩罚
- 优先考虑读缺失而不是写缺失——降低缺失惩罚
  - 例如写后读情况：首先检查写缓冲区。如果命中（写A读A），则直接将缓冲转发出来。否则优先将读请求发送到主存，这样就降低了延迟。（原先的延迟是 写 + 读，现在只有 读）。
- 缓存索引不要使用地址翻译——降低命中时间。
  - 使用偏移来索引。

| 技术 (Technique) | 命中时间 (Hit time) | 缺失代价 (Miss penalty) | 缺失率 (Miss rate) | 硬件复杂度 (Hardware complexity) | 备注 (Comment) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 增大块大小 (Larger block size) | | - | + | 0 | 微不足道；Pentium 4 L2 使用了 128 字节 |
| 增大缓存容量 (Larger cache size) | - | | + | 1 | 广泛使用，尤其是对于 L2 缓存 |
| 提高相联度 (Higher associativity) | - | | + | 1 | 广泛使用 |
| 多级缓存 (Multilevel caches) | | + | | 2 | 硬件成本高；如果 L1 块大小 \(\neq\) L2 块大小会更困难；广泛使用 |
| 读优先于写 (Read priority over writes) | | + | | 1 | 广泛使用 |
| 在缓存索引期间避免地址转换 (Avoiding address translation during cache indexing) | + | | | 1 | 广泛使用 |


- 上表是基本缓存优化总结，展示了本附录中各项技术对缓存性能和复杂度的影响。通常一项技术只能改善一个因素。**+** 表示该技术改善（提高）了该因素，**-** 表示该技术损害（降低）了该因素，空白表示没有影响。复杂度衡量是主观的，0 代表最容易，3 代表具有挑战性。

### 补充阅读

缓存的相关介绍有一篇系列文章写的非常非常全面，来自 Ulrich Drepper 的 “What every programmer should know about memory, Part 2: CPU caches”。感兴趣的读者可以阅读。[^5]

## 内存技术与优化

- SRAM 静态随机访问内存
- DRAM 动态随机访问内存
- Flash 非易失存储，作为硬盘的替代
- HBM 高带宽内存，用于搬运数据。

![img](/assets/img/posts/notes-computer-arch/3143301-20261126125504816-911162964.png)

### 相关技术指标

- 延迟：访问时间与周期时间
  - 访问时间：读请求 -> 期待的字到达的时间
  - 周期时间：相互独立请求到达内存的最短时间

图片来自于 What every programmer should know about memory, Part 1. [^6]

### SRAM

![img](/assets/img/posts/notes-computer-arch/3143301-20261126160936347-456646819.png)

- 6T 形成一个单元，这样可以防止信息在读取的时候被干扰。
- 需要一定的功耗来维持数据。
- 读的时候 $WL$ 升高，$BL$ 和 $\overline{BL}$ 将立刻读取出单元的状态。
- 写的时候先设置 $BL$ 和 $\overline{BL}$，然后就可以拉高 $WL$ 写入。

### DRAM

![img](/assets/img/posts/notes-computer-arch/3143301-20261122182255328-279935685.png)

- 1T 形成一块，作为一个电容来存储数据。一个 DRAM 阵列如下图所示：

![img](/assets/img/posts/notes-computer-arch/3143301-20261126160927867-840078098.png)

- 地址将分解成两部分：行地址选择与列地址选择。
  - 首先先根据行的解码器选择对应的行
  - 再根据对应的列解码器选择对应的列
  - 我们可以从下面的简单时序图中了解到这一点。图中 tRCD 表明了打开行以后，多久才能打开一列。CL 表示打开列之后，多久才能读写数据。

![img](/assets/img/posts/notes-computer-arch/3143301-20261122184739510-1617389398.png)

- 打开行是破坏性操作，因此在关闭行的时候，我们需要进行 precharge（重新上电）操作，因此在打开下一行前需要有 tRP 上电时间。如下图所示。

![img](/assets/img/posts/notes-computer-arch/3143301-20261122191445200-1761227509.png)

- 同时，在打开了当前bank的行后，想要打开相邻bank的行也需要 tRRD 时间。[^7]

![img](/assets/img/posts/notes-computer-arch/3143301-20261122191712757-1092638638.png)

- 因为存在**行选择->下一行选择**的时间延迟，因此利用**局部性**能够降低访存开销。

#### 提升性能：SDRAM 与 DDR 技术

- 传统的 DRAM 采用缓冲区实现对一行的多列访问，但是这是异步的接口，存在同步开销。因此，SDRAM 诞生了。
- 采用时钟信号降低重复传输时的同步负担。
  - 更进一步，采用**BURST传输**允许多次传输，无需指定新的列地址。
- 并且，DDR 技术在**时钟上升沿和下降沿**都可以传输数据——这样传输速率就翻倍了。
- 除此之外，先进的堆叠/嵌入DRAM/SRAM封装技术页提升了两者的性能。将 DRAM 和处理器放在同一封装中可以降低访问延迟（通过缩短 DRAM 与处理器之间的延迟），并有可能通过允许处理器与 DRAM 之间更多更快的连接来增加带宽。这项技术被称为高带宽内存（HBM）。

## 优化内存层次的10个优化

- 这十个优化可以分成五个类别，分别优化如下的指标：
  - 降低命中时间与功耗开销；
  - 增加缓存带宽；
  - 降低缺失惩罚；
  - 降低缺失率；
  - 并行策略降低缺失率/缺失惩罚。

### 优化1: 通过虚拟索引与组关联将 L1 缓存流水化

- 允许时钟频率上升，稍微降低延迟
- 但是也导致分支预测失败会带来更大的惩罚
- 流水化后组关联策略将更容易部署，降低命中时间并且增加命中率
- 可能的四级缓存流水线：
  - 地址解码->选择缓存行
  - 读取 I/DCache
  - 将每个元素的 Tag 与来自 TLB 的物理地址中的 tag 进行比较，决定是否命中。
  - 选出合适的缓存行，对齐字与缓存行，发送给处理器。
- 效果：降低命中时间+降低功耗。
- 除此之外还可以组合以下的优化方法：
  - 路预测：维持关联度的同时降低命中时间与功耗。（几乎等同于单一映射策略的 hit  time 了）
    - 采用 1 个 bit 来预测对应的路（也就是组内对应的块）
    - 多路复用器根据这个 bit，提前选择需要的 block。这样在一个时钟周期内只有一次 tag 的比较。
    - 缺失时，在下一个时钟周期将检查其他 block 的 tag。
  - 换出缓冲(Victim Buffer): 将一些被换出的缓存行放在其中，维持关联度的同时降低缺失率。

### 优化2: 多 Bank + 多端口增加 L1 DCache 的带宽

- 一个周期内执行多次读写指令（前文的AMD Ryzen 9 9950X3D每周期 4 load + 2 store）导致我们需要 Cache 能够在一个周期内进行多次读写。因此需要增加多个读写端口。
- 但是读写端口太贵 -> 折中方法时采用多内存组(bank)的方式。如下图所示：

![img](/assets/img/posts/notes-computer-arch/3143301-20261122205902172-953248697.png)

- 当单周期内的多次读写需要访问同一个bank的时候，我们就遇到了 bank conflict （组冲突）。根据**空间局部性**，如果相邻的 block 放在同一个 bank 中，这样的问题将大大增加。因此将它们分散开来时一种很好的选择。例如上图的取模分布：也称为顺序交叠。
- 实际上CPU不会遇到很严重的 Cache bank conflict:
  - CPU 很少需要一周期内执行多次load/store；
  - 空间局部性告诉我们数据很有可能会落在相同的缓存行中，最终形成单一bank访问。

> 但是这一问题在 GPU 上就会尤其严重—— NVIDIA GPU 的共享缓存就是通过 multi bank 设计，为一个 warp 中的 32 个线程提供高速的数据访问。当 32 个线程同时访问一个 bank 中的不同 block 的时候，32 个线程就不能并行执行，从而造成严重的 bank conflict[^11]，严重降低执行速率。因此，采用 Morton Ordering 重新排布数据实现 Memory Swizzling[^9]，甚至硬件自行实现重排(Hopper 及以上的GPU 卡的 TMA 引擎可以自动 swizzle/unswizzle 数据内存拍布，避免 bank conflict)[^10].
>
> 我知道读者会想问：是否有 CPU 需要注意 Bank Conflict 呢？有的。在这篇回答[^12]下介绍了 Cray-2。
>
> 这很明显告诉我们，体系结构的思想在不同架构下其实是**贯通**的，但也是需要**权衡**的。在不同的设计下，需要考虑问题的侧重点就不相同。

### 优化3: 更好的缓存换出策略——降低缺失率

- L1 Cache 的占空比更高，因此通常采用**随机换出**策略。
- L2/L3 Cache 的占空比更低，惩罚高，因此采用更加复杂的换出策略。
- 理论最优：MIN 换出策略。❌（难以预测未来）
- LRU 策略：换出最近一次使用时刻离当前时刻最远的块。
  - 理想LRU策略要求维护集合顺序，部署困难。
- 伪LRU/近似LRU策略：NRU（Not Recently Used）
  - NRU 维护一个 bit 表明缓存块最近未使用，当被使用时设置为 off。
  - 替换掉设置为 on 的缓存块。
  - 多个缓存块被设置为 on 时，随机换出它们。
- NRU扩展：多个bit作为计数器。例如设置两位计数器时：
  - 换出策略：计数器为 3 说明最近未被使用，因此换出。
  - 换入的新块：新进入缓存的块，计数器为 2，表明最近并没有被使用。
  - 命中策略：缓存命中，设置计数器为 0
  - 没有块到达3：所有块的计数器不断增加 1，直到有一个块计数器为 3 时，换出它。

### 优化4: 多组的 L2/L3 缓存，降低功耗/延迟，增加带宽

### 优化5: 非阻塞缓存增加缓存带宽

- ooo处理器不应该在数据缓存缺失时暂停（stall）
- 非阻塞Cache/无锁Cache通过**允许数据缓存在缺失时提供命中假象**的方式来实现，被称为**Hit Under Miss**，降低了未命中惩罚。
- 还可以通过**重叠多次miss**的方式：被称为 **Hit under multiple miss** 或者 **miss under miss** 的方式来进一步降低未命中惩罚。但是要求内存系统可以**处理多次未命中**。
- 衡量方式：非阻塞缓存**不能简单衡量**AMAT，也不能衡量一次未命中的惩罚，而是**处理器未重叠stall**的时间。
- 带来的收益，取决于**缺失惩罚**，**访问内存模式**，以及缺失状态下**处理器能处理多少指令**。
- 非阻塞缓存在上层缓存缺失，下层命中时有比较好的收益，但是对下层缓存的收益有限。

#### 实现一个非阻塞缓存

- 难点：仲裁冲突（命中与未命中冲突，多个未命中的冲突）以及跟踪缺失（决定什么时候继续执行load/store）。
  - 对于难点一：多层缓存都是非阻塞的情况下，很有可能出现冲突。一般优先执行命中，再执行缺失，并对缺失进行一定的排序。
  - 对于难点二：多层缓存都是非阻塞的情况下，缺失请求返回将会乱序。
    - 上层缺失/下层命中返回快，都缺失则返回慢。允许 Hit Under Multiple Miss 的情况下将彻底乱序。
    - 同时，多处理器系统存在“非一致缓存访问时间”。
    - 处理器需要知道**缺失对应什么请求**，并且知道**数据应该放置在哪里**。
    - **解决方法**：采用 **Miss Status Handling Registers(MSHRs)**。
      - 允许 n 次缺失则需要 n 个 MSHR，存储数据的 Tag 信息，对应的请求等。
      - 发生缺失的时候，分配一个 MSHR，处理未命中情况。

### 优化6: 关键字优先+提前重启——降低缺失惩罚

- 为什么：处理器一般一次只需要**块中的一个字**。
- 怎么做：**在发送请求字，并且重启处理器前，不等待整个block都被加载**。
- 关键的两种策略：
  - 关键字优先：首先从内存请求缺失的字，在该字到达后立刻发送给处理器；处理器继续执行的同时填充块内剩余的其他字。(交叠处理器执行与缓存块填充)
  - 提早重启：正常地按序取回字来填充缓存。但是当对应的请求的字到达时，立刻发送给处理器，让处理器继续执行。(降低处理器的等待时间)
- 一般在较大缓存上才有效。（小的缓存可能几个周期就填满了），也取决于空间局部性（程序可能很快会请求同一缓存块的其他字）。

### 优化7: 编译器优化——降低缺失率

- 最喜欢的优化：对软件进行优化～
- 分为两种方向：**对指令缺失进行优化** 以及 **对数据缺失进行优化**。

#### 循环交换

- 嵌套交换：交换内外循环实现连续访存，增加空间局部性。

```c++
/* Before */ 
for (j = 0; j < 100; j = j + 1)  
  for (i = 0; i < 5000; i = i + 1)  
    x[i][j] = 2 * x[i][j]; 

/* After */ 
for (i = 0; i < 5000; i = i + 1)  
  for (j = 0; j < 100; j = j + 1)  
    x[i][j] = 2 * x[i][j];
```

#### 分块

- 提升时间局部性来降低缺失。
- 看下面的 N 方阵矩阵乘法：

```c++
/* Before */
for (i = 0; i < N; i = i + 1) {
    for (j = 0; j < N; j = j + 1) {
        r = 0;
        for (k = 0; k < N; k = k + 1)
            r = r + y[i][k] * z[k][j];
        x[i][j] = r;
    }
}
```

- N 足够小的时候，缓存行能够装下三个 $N\times N$ 矩阵时，没有什么优化效果。
- 但是当缓存很小的时候，就会出现大量的缺失。
  - 假设缓存行只能装下 1 个 $N\times N$ 矩阵+1 行（N 个元素）。
  - 这样我们就需要进行 $2N^3$ 次的内存访问：
    - 第一次加载：z 矩阵的 $N^2$ 个元素
    - 后面每一行都需要：加载 $z$ 的第一个元素+加载 $x$ 的一行：$1 + N$，后面 z 的 $N-1$ 个元素。因此一行需要 $2N$ 内存访问。
    - 总共需要进行 $2N^3$ 次内存访问。
  - 对于最差情况（所有的都 Miss），则需要 $2N^3 + N^2$ 次内存访问。
- 为了保证所有的元素都能够在缓存内，我们执行分块矩阵乘法：缓存能装下 $3\times B\times B$ 的矩阵大小。
- 这样，发生缺失的次数就是 $2\left(\dfrac{N}{B}\right)^3 + \left(\dfrac{N}{B}\right)^2$，每次需要加载 $B^2$ 个内存引用。因此缺失数为 $\dfrac{2N^3}{B}+N^2$.

这样分块就会变成：

```c++
/* After */
for (jj = 0; jj < N; jj = jj + B) {
    for (kk = 0; kk < N; kk = kk + B) {
        for (i = 0; i < N; i = i + 1) {
            for (j = jj; j < min(jj + B, N); j = j + 1) {
                r = 0;
                for (k = kk; k < min(kk + B, N); k = k + 1) {
                    r = r + y[i][k] * z[k][j];
                }
                x[i][j] = x[i][j] + r;
            }
        }
    }
}
```

当然分块也可以定义矩阵块。这里不再赘述了。

### 优化8: 对指令和数据进行硬件预取，以降低缺失惩罚或缺失率

- 前面提到：非阻塞缓存可以通过**交叠执行与内存访问**降低惩罚。
- 另一种方式是**在处理器要求数据前预取它们**。
  - 指令与数据都可以预取，直接放入缓存/一个外部的缓冲区，这样它们就可以降低访问时间。
- 指令预取经常在**缓存之外的硬件中**完成：
  - 每次缺失的时候，将取回两个块：一个请求块，以及与请求块相邻的下一个块。
  - 请求块放入 ICache 中，另一个块放入指令流缓冲区。
  - 当请求块在指令流缓冲区中时，取消开始的缓冲请求，直接读指令流缓冲并且发射下一轮的预取请求。
- **权衡**：低缺失率情况下预取可能不会提供很多性能提升。即使高缺失率情况下，也需要**谨慎预取**，因为不当的预取可能会**替换掉有用的缓存块**，造成带宽/缓存的更高开销。

> GPGPU 中也有对指令的预取。例如在 MICRO'25[^15] 以及更早的研究中都指出，指令流中的预取器与预取缓冲都有一定的性能提升。在 Nvidia 的 GPGPU 中, [^15]通过逆向方法预测 Nvidia 的GPGPU 中采用的是一个和我们上面所说的非常相似的**指令流缓冲区**，每次缺失的时候，将取回两个块：一个请求块，以及与请求块相邻的下一个块，预计大小是 8。

### 优化9: 编译器实现预取降低缺失惩罚

- 另一种方式是通过编译器优化，在处理器需要数据前，**插入预取指令**请求数据。
- 两种方式：
  - 寄存器预取。将值提前加载到寄存器中。
  - 缓存预取。将值提前加载到缓存，而不是处理器中。
- 预取可以是 有异常(faulting) 或者 无异常(nonfaulting) 的
  - 区别在于是否会造成虚拟地址异常/保护异常。
  - 无异常预取->出现异常->转换成无操作(no-ops)
- 最有效的预取需要做到对用户程序**语义不可见**：
  - 不能改变寄存器/内存的内容；
  - 不能导致虚拟地址异常。
- 同样，预取只有在**不停顿处理器**下有效，因此缓冲一般都需要是无阻塞缓冲，实现交叠数据预取与执行。
  - 当缺失惩罚比较小的时候，我们展开一到两次循环，调度预取与执行。
  - 缺失惩罚很大的时候，我们采用软件流水线/展开很多次来预取数据。
- 软件流水线：一种循环优化技术，它将来自不同循环迭代的指令重叠，以便它们同时执行。我们可以看以下的例子：

```c++
for (int i = 0; i < 3; i++) {
    A(i);   // 3 cycles;
    B(i);   // 3 cycles;
    C(i);   // 3 cycles;
}
```

正常的程序需要这么执行，需要注意 B(i) 必须在 A(i) 执行完后才能执行。这样需要 27 周期。

```txt
A(1) B(1) C(1) ... A(3) B(3) C(3)
```

但是编译器可以乱序排序它们：

```c++
A(1) A(2) A(3)
     B(1) B(2) B(3)
          C(1) C(2) C(3)
```

这样既满足了 A(i) -> B(i) -> C(i) 的执行顺序，又将执行时间压缩到了 15 周期。

> 在AI软件方面预取技术也有广泛的使用。例如 Fully Sharded Data Parallel[^13]，通过预取下一层的参数实现下一层 All Gather 通信与 Layer 计算的交叠；再例如 ISCA 26 的 Pattern Behind Chaos[^14] 中详细研究了专家的时间关系，从层间/token间/PD之间的关系，说明了预取专家权重能够降低 MoE 的通信开销等。

照例找一道题做一下。

---

对于下面的代码：

1. 决定哪些访问会导致 DCache 缺失；
2. 决定在哪里插入预取指令，降低缺失；
3. 决定预取指令执行多少次，避免多少次缺失。

假设的条件如下：

1. 8-KiB 直接映射 DCache 与 16-字节 缓存块；
2. 写回 + 写分配；
3. a/b 数组的元素 8 字节长（双精度浮点数）
4. a 为 3 行，100 列；b 为 101 行 3 列；
5. 一开始没有缓存。

代码如下：

```c++
for (int i = 0; i < 3; i++) {
  for (int j = 0; j < 100; j++) {
    a[i][j] = b[j][0] * b[j + 1][0];
  }
}
```

假设的时间如下：

1. 一次循环消耗 7 个时钟周期。
2. 第一次预取后的循环，每次消耗 9 个时钟周期。
3. 后面的预取后的循环，每次消耗 8 个时钟周期。
4. 缺失消耗 100 个时钟周期。

**解**：我们先来分析一下固定 $i$ 的情况下，编译器不采用优化时的缺失情况。

我们首先计算缓存块的数目：$\dfrac{8\times 1024}{16} = 512$。

对于每次 $j$（偶数），$a$ 能够因为空间局部性同时存储 $a[i][j]$ 与 $a[i][j+1]$，因此每次循环，$a$ 会缺失 50 次。因此总共 $a$ 会缺失 150 次，消耗 150 个缓存块。

对于 $b$，访问仅和 $j$ 有关。因此每次缺失都会加载两个元素 $b[j][0]$ 与 $b[j][1]$，随后每次 $j$ 都加载一次。总共加载 101 次，占用 101 缓存块。

这样我们总共就出现了 251 次缓存缺失，占用 251 个缓存块，没有超出缓存块的边界。

接下来我们需要设计我们的预取策略。假设我们一次能够预取 8 个元素，因此我们首先应该预取 $b$ 的相关元素来进行计算 $a[0][j]$，再通过预取 $a$ 的相关元素来计算剩余的情况（因为 b 留在缓存中，不需要变化）这样相关的代码是：

```c++
for (int j = 0; j < 100; j = j + 1) {
  prefetch(b[j:][0], 8);
  prefetch(a[0][j:], 8);
  a[0][j] = b[j][0] * b[j + 1][0];
}
for (int i = 0; i < 3; i++) {
  for (int j = 0; j < 100; j++) {
    prefetch(a[i][j:], 8);
    a[i][j] = b[j][0] * b[j + 1][0];
  }
}
```

这样我们来计算一下我们的缺失率。

- 对于 $i = 0$：第一次缺失 8 个元素 b 和 4 个元素 a，随后**交叠预取与计算**，不再发生任何缺失。
- 对于 $i > 0$：每次都只在开始缺失 4 个元素 a。

这样我们的缺失就下降到了 $8 + 4 \times 3 = 20$ 次预取缺失，降低了 $231$ 次的缺失。

最后我们计算一下消耗的时钟周期。在不存在预取策略的情况下，我们需要执行 300 次循环，出现 251 次缺失。这样总时钟周期为 $300\times 7 + 251 \times 100 = 27200$。

接下来计算我们插入预取后的情况。

- 对于 $i = 0$: 第一次预取 b 和 a 消耗 9 个时间周期，因此消耗的时钟周期为 $9\times 100 + 12 \times 100 = 2100$ 时钟周期。
- 对于 $i > 0$: 消耗的时钟周期为 $8\times 200 + 8\times 100 = 2400$ 时钟周期。
- 因此整体为 $4500$ 时钟周期，加速比为 $27200/4500 = 6.04$。

---

### 优化10: 多内存总线/内存模块增加带宽

- 多内存通路->增加内存可用带宽
- 多内存带宽允许独立的内存访问，防止内存访问相互影响导致停顿，降低了缺失的惩罚。
- 多内存通路实现了 NUMA（非一致性内存架构）。对于 DSP（领域专用处理器）来说，可以使用 DSL（领域专用语言）知道软件在不同的内存中移动数据。
- HBM Cache 太大了，怎么办？
  - 再分离访问 Tag 和 数据会导致矛盾：高命中率+高延迟/低延迟+低命中率。Hit Time 和 Hit Rate 优化出现了矛盾。
  - **解决**：L-H Scheme: Tag 和数据放置在同一行。打开行后寻找 Tag，再根据命中 Tag 寻找 data。
  - 利用的是前面我们说过的：访问一行内不同列的时间只需要 $tRCD$，而访问其他行则需要 $tRCD+tRP+tRCD$，差不多是 1/3 的时间差。

![img](/assets/img/posts/notes-computer-arch/3143301-20261126111119514-1699747284.png)

- 更进一步：采用 **alloy Cache**。将 Tag 和 数据放在一个缓存块内，如下图所示。这样不仅降低了访问次数，也保住了命中率。

![img](/assets/img/posts/notes-computer-arch/3143301-20261126111229184-890877094.png)

- 当然，**权衡**一直存在。命中情况下的 Hit Time 减少了，Miss 的时候带来的惩罚也提升了。为了解决缺失时的两次访问的惩罚，加入了一个小型的**缺失预测**来实现在**预测缺失**情况下，第一次的 HBM 访问。

### 优化技术的总结

| 技术 | 命中时间 | 带宽 | 缺失代价 | 缺失率 | 功耗 | 硬件成本/复杂度 | 备注 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 小而简单的缓存 | + | | − | | + | 0 | 简单；广泛使用 |
| 路预测缓存 (Way-predicting caches) | + | | | | + | 1 | 用于 Pentium 4 |
| 流水线与分体缓存 (Pipelined & banked caches) | − | + | | | | 1 | 广泛使用 |
| 非阻塞缓存 (Nonblocking caches) | | + | + | | | 3 | 广泛使用 |
| 关键字优先与尽早重启 (Critical word first and early restart) | | | + | | | 2 | 广泛使用 |
| 合并写缓冲区 (Merging write buffer) | | | + | | | 1 | 广泛用于写直达 (write through) |
| 减少缓存缺失的编译器技术 | | | | + | | 0 | 软件方面是一个挑战，但许多编译器能处理常见的线性代数计算 |
| 指令和数据的硬件预取 | | + | + | | − | 指令: 2, 数据: 3 | 大多数提供预取指令；现代高端处理器也会在硬件中自动预取 |
| 编译器控制的预取 | | + | + | | | 3 | 需要非阻塞缓存；可能有指令开销；在许多 CPU 中使用 |
| HBM 作为额外的缓存层级 | +/− | − | + | + | | 3 | 取决于新的封装技术。效果严重依赖于命中率的提升 |

上表是十个缓存优化总结，展示了其对缓存性能、功耗和复杂度的影响。 尽管通常一种技术只改善一个因素，但如果执行得足够早，预取可以减少缺失；如果不够早，它可以减少缺失代价。+ 表示该技术改善了该因素，− 表示它损害了该因素，空白表示它没有影响。复杂度度量是主观的，0 表示最容易，3 表示具有挑战性。

## 虚拟内存

- 多个进程都拥有自己的地址空间，给进程提供一个自己拥有**全部物理内存的抽象**
- 但是我们不能把整个内存都给它们。因此我们采用**虚拟内存**。
- **虚拟内存**：将物理内存分成不同的块，并分配给不同的进程。
  - 隐式提供了保护机制：限制进程只能在对应块内。
  - 实际上是首先为了帮助程序员将程序划分成互斥的部分，在执行过程中加载/卸载这些层。
  - 通过**重定位**简化在执行过程中加载程序的流程。

### 虚拟内存 vs 缓存

- 两者非常相似，对应的术语也有对照如下：
  - 页(page)/段(segment) -> 块(block)
  - 页故障(page fault)/地址故障(address fault) -> 缺失(miss)
- 地址映射/翻译：处理器生成虚拟地址 -> 软硬件共同翻译 -> 真实物理地址
- 下表是一个 顶层Cache 与 虚拟内存 的对照。

| 参数 | 一级缓存 | 虚拟内存 |
| :--- | :--- | :--- |
| 块（页）大小 | 16–128 字节 | 4096–65,536 字节 |
| 命中时间 | 1–3 个时钟周期 | 100–200 个时钟周期 |
| 缺失代价 | 8–200 个时钟周期 | 1,000,000–10,000,000 个时钟周期 |
| （访问时间） | （6–160 个时钟周期） | （800,000–8,000,000 个时钟周期） |
| （传输时间） | （2–40 个时钟周期） | （200,000–2,000,000 个时钟周期） |
| 缺失率 | 0.1%–10% | 0.00001%–0.001% |
| 地址映射 | 25–45 位物理地址到 14–20 位缓存地址 | 32–64 位虚拟地址到 25–45 位物理地址 |

- 两者的机制对比如下：
  - 缺失时的替换策略
    - 缓存缺失的替换策略：一般为硬件控制。
    - 虚拟内存的页故障替换策略：一般为操作系统控制。
    - 从上表知道虚拟内存的缺失将导致更严重的惩罚；同时操作系统能够完成更复杂的替换操作。因此会倾向于实现更复杂的降低缺失率的方法。
  - 对应的地址空间大小：
    - 缓存大小与处理器地址空间大小无关。
    - 处理器地址空间大小决定了虚拟内存的地址空间大小。

### 虚拟内存相关技术

#### 分类

- 定长块 -> 页
  - 寻址方式：单一定长地址（页序号+页偏移）
- 变长块 -> 段
  - 寻址方式：需要两个字：一个段编码；一个段偏移。
- 对应的优缺点如下表所示：

以下是该图片的中文翻译，已转换为 Markdown 格式：

| 特性 | 页 | 段 |
| :--- | :--- | :--- |
| 每地址字数 | 一个 | 两个（段和偏移量） |
| 对程序员可见？ | 对应用程序员不可见 | 对应用程序员可能可见 |
| 替换块 | 简单（所有块大小相同） | 困难（必须找到主存中连续的、可变大小的未使用部分） |
| 内存使用的低效 | 内部碎片（页中未使用的部分） | 外部碎片（主存中未使用的碎片） |
| 高效的磁盘传输 | 是（调整页大小以平衡访问时间和传输时间） | 不一定（小段可能只传输几个字节） |

- 段存在严重的替换问题。
- 因此现有的操作系统一般都不再使用段，而是采用 **分页段(paged segments)** 的方式来进行，一个段具有整数个页。

> 例如linux中采用 VMA 的方式提供段抽象（不定长虚拟地址内存），实际底下仍然是页对齐的（mmap 等将向上取整对齐）。

- 同样，**多级页表**中提供**不同粒度的页块大小**来进一步实现长度的多样性。

> Arm Cortex A725 系列芯片支持 4KB, 16KB, 64KB, or 2MB

### 虚拟内存的相关问题

#### 1. 块可以在主存的任意地方放置

- 因为操作系统将尽可能优化替换算法来降低缺失率。

#### 2. 怎么找到主存中的块？

![img](/assets/img/posts/notes-computer-arch/3143301-20261126185854977-113513612.png)

- 虚拟地址的组成：虚拟页号 + 页偏移。
- 存储**下一级页表地址**或者**物理块起始地址**
- 虚拟地址通过**虚拟页号**进入页表逐级寻找到对应的**物理块起始地址**后，与页偏移拼在一起->形成物理地址。
  - 页表存储在对应的**页表基地址寄存器**中。
  - 加速地址翻译过程——TLB

#### 3. 虚拟内存缺失——替换策略

- 最常用的策略是 LRU 策略。在 Linux 操作系统中，通过两个双链表 `active` 和 `inactive` 来实现。通过标记位来实现页表在不同链表间的移动。

![img](/assets/img/posts/notes-computer-arch/3143301-20261128103539870-1069794853.png)[^17]

- 但是最新的 Linux 系统已经采用了 MGLRU[^16] 的方式。我们这里不做过多的介绍。

#### 4. 写的时候会发生什么？

- 几乎全部都是**写回**策略。因为磁盘读写速度很慢。
- 虚拟内存系统都采用**脏位**，当缓存块将被替换的时候才会写回磁盘。

### 地址翻译

- 虚拟内存利用页表，甚至多级页表的方式，先获取物理地址，再获取对应的数据。
- 进一步提升：将**VA->PA**的映射放置在特殊的缓存中，降低地址查找翻译的开销。这个缓存被称作**翻译查找缓存(Translation look aside buffer, TLB)**。也被称为**翻译缓存(Translation Buffer)**。
- 类似其他的缓存，TLB的缓存项：
  - 包含一个 Tag，对应了虚拟地址的查找；
  - 包含一个 Data，对应了翻译后的物理页号，保护域，使用位和脏位。
- 下面是虚拟地址翻译->缓存结构的一张流程图[^18]。

![img](/assets/img/posts/notes-computer-arch/3143301-20261128130611940-1079208683.png)

- 下面是采用了 VA->PA，以及 TLB 与 Page Table 的一张示意图。

![img](/assets/img/posts/notes-computer-arch/3143301-20261128133002864-244485893.png)

### 权衡页面大小

- 以下的情况适合选择大页：
  - **节约页表/内存映射记录大小**：页表大小与页面大小成反比。
  - **降低命中时间**：页面越大，命中时间越低。
  - **传输效率提升**：将一个大页通过网络/二级存储传输比传输小页更有效。
  - **降低TLB缺失率**：TLB大小有限，更大的页面->更多的地址可以共享一个映射项，降低TLB项数目，进而降低缺失率。
- 选择小页：
  - **虚拟地址指定的大小不是页表整数倍**：灵活性。
    - 没有使用的部分称为“内部段”。
  - **降低程序启动时间**：一些小程序不需要很多的内存空间，大页会导致启动时间降低。

## 内存的保护与共享

- 多进程技术需要**共享**计算机上的资源；
- 操作系统为了实现**时分复用**，需要将程序的状态与数据保存在同一个**物理内存空间**中，来实现低开销的**进程切换**或者**上下文切换**。
- 因此，操作系统需要实现**分割物理内存**并实现**保护功能**，不允许进程修改不属于它的内存。
- 在Linux等主流操作系统中采用 **能力组(capabilities)** 来进行权限管理。

### Armv9 是怎么做的

书中 Pentium 的例子实在是太老了，Intel 自己都已经在 2023 年淘汰了 Pentium 了。我们还是去看看新一点的吧。参考来自[^19]。**这部分利用了 AI 整理**。

#### 三个维度的保护

- 特权级别 + 安全状态。
  - 规定了四个特权级别：EL0~EL3，特权级别分别是：User Space, Kernel Space, Hypervisor 和 Secure Monitor. 权限级别由低到高。
  - 规定了四个安全状态：Secure, Non-secure, Realm, Root。

![img](/assets/img/posts/notes-computer-arch/3143301-20261128160812243-1585689482.png)

- 翻译阶段。从阶段一的 VA->IPA/PA，到阶段二的 IPA->PA，形成交集权限。
- 物理页的归属。翻译完成后，粒度保护检查(Granule Protection Check, GPC)再按照PA检查粒度保护表(Granule Protection Table, GPT)，判断粒度是否属于本次访问的物理地址空间，

总结机制如下：

| 维度 | Armv9 AArch64 |
|---|---|
| 保护单位 | 页（4/16/64 KiB）+ 块（2 MiB–512 GiB）；MTE 到 16 B |
| 特权级 | EL0–EL3；描述符只区分 EL0/特权 |
| 描述符 | OA / AP[2:1] / UXN,PXN / AF / nG / SH / AttrIndx / DBM / Contiguous / GP / NS / PBHA |
| 检查 | 翻译 walk（无效/越界/AF/权限）+ stage 2 + GPC |
| 共享 | 同一 PA 映射到多个页表；ASID/VMID 区分上下文 |
| 特权转移 | 异常（SVC/HVC/SMC）+ 向量表 + SP_ELx；软件 ABI 传参 |
| 防"内核代用户访问" | PAN + UAO + 非特权 load/store |
| 可执行性 | UXN/PXN + WXN + BTI + GCS |
| 虚拟化 | stage 2（IPA→PA）+ VMID + VHE + 嵌套虚拟化 |
| 物理归属 | RME PAS + GPT + GPC |
| 故障 | Translation/Address size/Access flag/Permission/Alignment/TLB conflict/GPC + ESR/FAR |

#### Entry 中的一些关键标记位

和传统的 Pentium 与 IA32 类似，通过在页表中的数据部分的一些位域来体现权限控制。总结如下。

| 字段 | 作用 |
|---|---|
| Output address | 物理页框号（IPA 或 PA） |
| `AP[2:1]` | 读/写 + EL0 是否可访问 |
| `UXN` / `PXN` / `XN` | 非特权/特权/单级 不可执行 |
| `AF` | 是否被访问过（可硬件置位） |
| `nG` | 是否进程私有（TLB 按 ASID 区分） |
| `SH[1:0]` | shareability |
| `AttrIndx` | 索引 MAIR，得到内存类型/cacheability |
| `DBM` / `nDirty` | 脏页硬件管理 |
| `Contiguous` | 一组连续表项可合并 TLB |
| `GP` | BTI guarded page |
| `NS` / `NSTable` | 输出到 Secure 还是 Non-secure 空间 |
| `PBHA` / `POIndex` / `PIIndex` | 硬件属性 / overlay / indirection 索引 |

#### 总结与对比 IA32(Pentium) 和 Armv9 (现有的常用 Cortex A 系列芯片的对比)

| 要解决的问题 | IA-32 的答案 | Armv9 的答案 | 评价 |
|---|---|---|---|
| 进程间隔离 | 段 + 页 + 4 ring | 页 + EL + ASID | Arm 更简单，x86 更"对象化" |
| 内核/用户分离 | ring 0/3 + U/S | EL0/EL1 + AP[1] | 等价 |
| 内核不误用用户指针 | RPL（仅参数） | PAN + UAO | Arm 更彻底（覆盖所有数据访问） |
| 内核不执行用户代码 | 段 DPL（后 SMEP） | UXN/PXN | 等价 |
| W^X | 无（后加 NX） | XN/UXN/PXN/WXN | Arm 原生 |
| 对象内越界 | 段 limit（粗） | MTE（16 B） | Armv9 补上了页表做不到的粒度（x86 的 MPX 未成） |
| 返回地址完整性 | 无 | GCS + PAC | Armv9 原生（x86 有 CET） |
| 虚拟化 | 无（后 EPT） | stage 2 + VMID | Arm 原生 |
| 物理页归属 | 无（SMRAM 平台相关） | RME PAS + GPT + GPC | Armv9 新增（x86 靠 TDX/SEV 近似） |
| 权限批量变更 | 改 PTE + INVLPG | PIE/PIR、POE/POR | 都在向"间接层"演化 |
| 页表自身保护 | CR0.WP | MRO + FEAT_THE + RCW/RCWS | Arm 更细 |
| A/D 位 | 硬件置位 | AF/DBM 可选硬件 | 取舍不同 |

#### Arm Cortex A720 分页虚拟内存例子

![img](/assets/img/posts/notes-computer-arch/3143301-20261128170516893-2015376274.svg)

图中展示的是 4KB 页大小的情况下，Arm v9 架构确定的阶段一 VA->PA 的五级页表的一个翻译过程。PA 支持 48 位或者 52 位，每级页表有 512 个表项，因此每层 L{n} 都有 9 位。VA 的 63～48 位指定了储存第一级初始页表的页表基地址的页表基地址寄存器 TTBR。

##### 页表项的相关性质

- ARMv9 规定页表项分为三种：
  - 实际物理页起始地址；（只在最后一级页表中）
  - 下一层页表的起始地址；（中间索引下一级页表）
  - 大物理页块的起始地址；（本层页表直接找到对应的物理页，不再向下）

- 上述 4KB 页大小 PA 48 位的情况下的**下一级页表项**如下：

![img](/assets/img/posts/notes-computer-arch/3143301-20261128172957148-1622917342.png)

- 大物理页块项如下：

![img](/assets/img/posts/notes-computer-arch/3143301-20261128173159780-1947433007.png)

- 最后一级页表中的实际物理页项如下：

![img](/assets/img/posts/notes-computer-arch/3143301-20261128173943816-811442969.png)

Armv8-64 的表项描述符也通过 Upper 和 Lower Attributes 给出了不同的信息。主要包括（这部分通过文档表述，AI总结如下）：

| 属性 | Armv9 Block/Page 描述符 | 说明 |
|---|---|---|
| Present | Valid（bit[0]） | 都表示表项有效 |
| Read/write | AP[2]（bit[7]） | 1 = 只读，0 = 读写 |
| User/supervisor | AP[1]（bit[6]） | 1 = EL0 可访问，0 = 仅特权 |
| Dirty | DBM（bit[51]）/ nDirty | 硬件置 dirty，或软件通过 fault 维护 |
| Accessed | AF（bit[10]） | 可硬件置位，也可软件置位 |
| Page size | 无对应位 | 由 granule + level 决定（4 KB/2 MB/1 GB/512 GB） |
| No execute | UXN/PXN（bits[54:53]） | 分非特权/特权，单 EL 时只有 XN |
| Page level cache disabled | AttrIndx → MAIR | 用 Device/Non-cacheable 属性表达 |
| Page level write through | AttrIndx → MAIR | 用 Write-Through 属性表达 |

![img](/assets/img/posts/notes-computer-arch/3143301-20261128174153451-886781427.png)

#### 总结：Arm Cortex A725 相关内存架构

![img](/assets/img/posts/notes-computer-arch/3143301-20261128164142050-1733618069.png)

数据来自[^20]

| 参数 | 描述 |
|:---:|:---:|
| 块大小 | 4KB, 2MB, 1GB, 512GB|
| L1 命中时间 | 1 周期 |
| L2 命中时间 | 5 周期 |
| L1 TLB 大小 | 指令32个表项，数据48个表项，允许 4KB/16KB/64KB/2MB 映射粒度 |
| L2 TLB 大小 | 小页分为 3 种映射: 4KB/16KB/64KB，最多1536个表项，中页分为 2MB/32MB/512MB，256个表项 |
| L1 块策略 | 伪LRU策略 |
| L2 块策略 | 动态偏置替换策略* |
| 写策略 | 多种，支持写回，写直达，读分配 |
| L1 TLB 布局 | 全关联策略 |
| L2 TLB 布局 | 六路组关联（小页）或者四路组关联（大页）|

- (*) Dynamic biased cache replacement policy, 我不知道这是什么。但是[^21] 中说到 eLRU 是一种动态偏置替换策略：每个集合、路各 2 bits，跟踪并预测缓存行预计多久会再次使用(类似[NRU扩展中的计数器](#优化3-更好的缓存换出策略降低缺失率))。扩展就在“动态运行的偏置参数”这里，我们就不清楚这里是什么了。

## 总结：陷阱与经验

- **地址空间不能太小**。
- **不能忽视操作系统对内存架构性能的影响**。
- **依赖操作系统随时间变化改变页大小**。
- **不能从一个程序的缓存表现，来预测另一个程序的缓存性能**。
- **模拟足够多的指令，不能获得准确的内存层级性能指标**。
  - 小规模的采样无法完整预测整个系统的缓存表现。
  - 程序的局部性在运行期间并不一致。
  - 输入会影响程序的局部性行为。
- **缓存系统中，高带宽非常重要**。
- **引入新的内存技术时，应考虑速度和价格优势，而不是是否契合现有技术**。
  - 闪存就是一个例子：非易失+速度比硬盘块+开销在长时间下可控制。

## 最后：跨章节的部分

- 自动取指单元
- 特殊的指令缓存：超标量处理器，提升指令带宽。
- 内存访问预测：分支预测结合访存预测，以及预测异常处理。
- 缓存数据一致性：共享缓存，IO缓存
- 虚拟机保护

这样我们终于学完了第二章。

[^1]: [Replacement policy](https://support.arm.com/documentation/den0013/0400/Caches/Cache-policies/Replacement-policy?lang=en)
[^2]: [Volume 7 Programmer's Reference Manual - Memory Cache](https://www.intel.com/content/www/us/en/content-details/703061/volume-7-programmer-s-reference-manual-memory-cache.html)
[^3]: [Cache Replacement Algorithm](https://en.wikipedia.org/wiki/Cache_replacement_policies)
[^4]: [Activation Recomputation](https://docs.nvidia.com/nemo/megatron-bridge/latest/training/activation-recomputation.html)
[^5]: [What every programmer should know about memory, Part 2: CPU caches](https://lwn.net/Articles/252125/)
[^6]: [What every programmer should know about memory, Part 1](https://lwn.net/Articles/250967/)
[^7]: [JEDEC STANDARD Double Data Rate (DDR) SDRAM JESD79F (Revision of JESD79E, May 2005)](http://tzirechnoy.info/dl/JESD79F.pdf)
[^8]: [AMD Ryzen 9 9950X3D Review - Great for Gaming and Productivity](https://www.techpowerup.com/review/amd-ryzen-9-9950x3d/2.html)
[^9]: [Memory Swizzling with Morton Ordering](https://rocm.docs.amd.com/projects/composable_kernel/en/latest/conceptual/ck_tile/swizzling_example.html)
[^10]: [Shared-Memory Bank Swizzling](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/async-copies.html#shared-memory-bank-swizzling)
[^11]: [https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#writing-cuda-kernels-shared-memory-access-patterns]
[^12]: [Do bank conflicts occur on non-GPU hardware?](https://stackoverflow.com/a/24891757)
[^13]: [Getting Started with Fully Sharded Data Parallel (FSDP2)](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html#getting-started-with-fully-sharded-data-parallel-fsdp2)
[^14]: [Patterns behind Chaos: Forecasting Data Movement for Efficient Large-Scale MoE LLM Inference](https://arxiv.org/abs/2510.05497)
[^15]: [Dissecting and Modeling the Architecture of Modern GPU Cores](https://dl.acm.org/doi/epdf/10.1145/3725843.3756041)
[^16]: [Multi-Gen LRU](https://docs.kernel.org/mm/multigen_lru.html)
[^17]: [Understanding the Linux Kernel, Page 693](https://www.cs.utexas.edu/~rossbach/cs380p/papers/ulk3.pdf)
[^18]:  Computer-Organization-and-Design-The-Hardware-Software-Interface-RISC-V-Edition, P434
[^19]: [Arm® Architecture Reference Manual for A-profile architecture](https://support.arm.com/documentation/ddi0487/latest/)
[^20]: [Arm® Cortex®-A725 Core Software Optimization Guide](https://support.arm.com/documentation/109824/0002/?lang=en)
[^21]: [Arm® Neoverse™ CMN‑700 Coherent Mesh Network Technical Reference Manual](https://documentation-service.arm.com/static/64c001a8df6cd61d528c8a55)
