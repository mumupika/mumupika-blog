---
title: "gem5 ×《Computer Architecture: A Quantitative Approach》学习表"
date: 2026-11-21 09:59:45 +0800
categories: ["Notes", "Computer-Arch"]
math: true
published: true
media_subpath: /assets/img/posts/notes-computer-arch
---

> 教材：**第 7 版**（Hennessy / Patterson / Kozyrakis，2026，ISBN 978-0-443-15406-5）
> gem5 路径基于 `stable` 分支源码树；更新于 2026-11-21，新增第 4/5/6 章资源与扩展模块 E1–E5。
> 页码为书内印刷页码，跳转请用 PDF 书签或直接搜节号。

---

## 0. 取舍：1563 页里主路径约 280 页

| 处置 | 内容 | 页数（约） | 说明 |
|---|---|---|---|
| **精读** | 1.9–1.10、1.12；2.1–2.4；3.4–3.8；3.11；5.2–5.6；附录 B.1–B.4、C.2–C.4、L | ~280 | 与 gem5 有一一对应的实现 |
| **选读（gem5 可做）** | 2.5–2.6、3.12、3.13、5.7–5.8、附录 A.9、F | ~120 | 建立直觉，部分可实验 |
| **选读（需换工具）** | **第 4 章**（DLP/向量/GPU）、**第 6 章**（WSC） | ~200 | gem5 只能覆盖一小部分，用 E1–E5 的替代工具 |
| **跳过** | 第 7 章（DSA）、附录 D/E/G/H/I/J/K/M | ~700 | 与当前目标无关；G 建议在 E1 时回看 |

> 第 4 章的 GPU 部分和第 6 章整体，**都不是 gem5 的主场**。硬用 gem5 会得出“模拟器跑不动/结果不可信”的结论，然后误以为是自己没学懂。正确做法是换工具（见第 2.2、2.4 节）。

---

## 1. 主线：12 周节奏

| 周 | 主题 | 精读（节 · 页） | gem5 入口 | 本周核心问题 | 验收产出 |
|---|---|---|---|---|---|
| 1 | 模拟框架与度量 | 1.9–1.10（p47–57）、1.12（p69–76）；B.2（B-15–B-22） | `src/sim/eventq.cc`、`src/sim/sim_object.cc`、`src/mem/packet.hh`、`src/base/statistics.hh` | 一个 tick 里事件、端口、统计如何协作？CPI 分解对应哪些 stats 字段？ | `stats.txt` 字段 ↔ 书概念对照表（≥30 项） |
| 2 | 缓存组织与索引 | B.1、B.3（B-2–B-15、B-22–B-41）；2.1（p94–101） | `src/mem/cache/tags/base_set_assoc.{hh,cc}`、`tags/indexing_policies/`、`cache_blk.hh` | tag/set/offset 如何切分？索引函数为何要与相联度解耦？ | 三视图一页；"B.3 六种优化 ↔ gem5 参数"映射表 |
| 3 | 替换与写策略 | B.3；2.3（p111–135） | `src/mem/cache/replacement_policies/`、`write_queue.*`、`cache.cc` | LRU 不用栈如何实现？BRRIP/SHiP 的插入 RRPV 差在哪？ | 100 行 Python 重实现，命中率与 gem5 逐条对齐 |
| 4 | Miss 处理与预取 | B.2；2.3 | `src/mem/cache/mshr.*`、`mshr_queue.*`、`prefetch/{base,stride,tagged}.cc` | 同块多次 miss 如何合并？MSHR 满时阻塞谁？ | MSHR 状态机 + 一次 miss 时序图 |
| 5 | 虚拟内存与 TLB | 2.4（p135–139）；B.4–B.5（B-41–B-58）；**附录 L** | `src/arch/generic/tlb.hh`、`src/arch/x86/tlb.cc`、`src/arch/x86/X86TLB.py`、`src/arch/arm/tlb.cc` | 多级 TLB 如何嵌套？大页/ASID 如何编码？x86 与 ARM 差异说明什么？ | 附录 L 概念 ↔ 代码字段对照表 |
| 6 | 页表遍历 | 附录 L；2.4 | `src/arch/x86/pagetable_walker.{hh,cc}`、`mmu.hh`、`page_size.hh`、`faults.cc` | 4 级遍历每级发什么请求？走不走 cache？缺页如何变 fault？ | 遍历状态机 + walk 延迟的定量说明 |
| 7 | DRAM 与内存控制器 | 2.2（p101–111） | `src/mem/mem_ctrl.cc`、`dram_interface.{hh,cc}`、`simple_mem.cc` | 地址如何映射到 bank/row/col？读写如何调度？ | 地址映射 + 调度伪代码 |
| 8 | 分支预测 | 3.4（p198–215） | `src/cpu/pred/{bpred_unit,btb,ras,loop_predictor}.cc`、`tage_base.*`、`ltage.cc`、`it_tage.cc` | TAGE 的 provider/altpred 如何选？commit 更新与 squash 回滚？ | TAGE 伪代码 + 与论文差异表（≥5 条） |
| 9 | 乱序核心 | 3.5–3.8（p215–240）；C.2–C.4（C-10–C-46） | `src/cpu/o3/{fetch,decode,rename,iew,commit}.cc`、`rob.*`、`inst_queue.*`、`lsq_unit.*`、`mem_dep_unit.*` | 物理寄存器如何分配回收？ROB 与 IQ 分离的意义？ | 一条指令 fetch→commit 时序图 |
| 10 | 多线程与 SMT | 3.11（p246–253） | `src/cpu/o3/fetch.hh`（`FetchPolicy`）、`commit.hh`（`CommitPolicy`）、`cpu.cc` | 取指带宽如何在硬件线程间分配？ | 4 种 `FetchPolicy` 伪代码对比 |
| 11 | 一致性与互连 | 5.2–5.6（p388–433）；附录 F | `src/mem/ruby/protocol/*.sm`、`src/mem/ruby/slicc_interface/`、`network/garnet/` | SLICC 如何对应书上状态表？目录如何记录 sharer？ | 5.3 表格改写成 `.sm` 片段 |
| 12 | 方法学收尾 | 回读 1.9–1.10；3.12 选读（p253–256） | `src/base/statistics.hh`、`tests/gem5/`、`util/` | 结论对 warmup、采样、配置有多敏感？ | 一页敏感性分析 + 可复现实验包 |

每周 6–8 小时，拆成：读书 1h + 读码画图 2h + 差分/决定性实验并写一页 2h。可放慢为两周一个模块。

---

## 2. 资源表

### 2.1 第 1–3 章（已有主线，仅列关键补充）

| 编号 | 资源 | 类型 | 怎么用 |
|---|---|---|---|
| C1-1 | *The Art of Computer Systems Performance Analysis*（Jain）第 1–8 章 | 书 | 补上第 1 章没讲透的统计：置信区间、方差、实验设计 |
| C1-2 | *Scientific Benchmarking of Parallel Computing Systems*（Hoefler & Belli, SC'15） | 论文 | 第 12 周敏感性分析的直接依据 |
| C3-1 | *A Survey of Techniques for Dynamic Branch Prediction*（Mittal） | 综述 | 第 8 周前快速建立预测器全景 |
| C3-2 | *Modern Processor Design*（Shen & Lipasti）第 4–5 章 | 书 | 乱序核的教科书级展开，比 H&P 细 |

### 2.2 第 4 章：DLP（向量 / SIMD / GPU）

**先说清工具边界**：gem5 的 GPU 模型只覆盖 **AMD GCN3 / Vega**（`src/gpu-compute/`、`src/arch/amdGPU/{gcn3,vega}`），SE 模式最成熟；**不建模 NVIDIA**。学 NVIDIA 架构请用 Accel-Sim。gem5 对 ARM SVE、RISC-V V 有部分支持，x86 AVX 支持有限。

| 编号 | 资源 | 类型 | 怎么用 |
|---|---|---|---|
| C4-1 | `src/gpu-compute/`、`src/arch/amdGPU/gcn3/` | 代码 | 对应 4.4 的结构：CU、wavefront、LDS、SQC/TCP/TCC 三级 GPU 缓存 |
| C4-2 | [gem5 HPCA'23 GPU Tutorial](https://www.gem5.org/assets/files/hpca2023-tutorial/gem5-tutorial-hpca23-gpu.pdf) | 教程 | 跑通 gem5 GPU 模型的唯一靠谱入口（SE + GPUFS） |
| C4-3 | [Accel-Sim Framework](https://github.com/accel-sim/accel-sim-framework) | 模拟器 | NVIDIA SASS 级、trace-driven，已对真实 GPU 校准；学 Volta/Turing/Ampere 用它 |
| C4-4 | [GPGPU-Sim 4.0](https://github.com/accel-sim/gpgpu-sim_distribution) | 模拟器 | Accel-Sim 的底层执行模型，适合看“一个 warp 怎么被调度” |
| C4-5 | [Vortex](https://github.com/vortexgpgpu/vortex) | 模拟器 + RTL | RISC-V GPGPU，simx + Verilog + FPGA 三层一致，适合“想改硬件”的人 |
| C4-6 | [MGPUSim](https://github.com/sarchlab/mgpusim) | 模拟器 | AMD GCN3、多 GPU；与 gem5 的 GCN3 模型可交叉验证 |
| C4-7 | *Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking*（Jia et al., 2018, arXiv:1804.06826） | 论文 | 把 4.4 的结构描述落到实测数字上，**本章最值得配读的一篇** |
| C4-8 | *Roofline: An Insightful Visual Performance Model*（Williams, Waterman, Patterson, CACM 2009） | 论文 | 4.4–4.6 的性能分析语言；配 gem5/Accel-Sim 出图 |
| C4-9 | *Programming Massively Parallel Processors*（Hwu, Kirk, El Hajj，第 4 版） | 书 | 4.4 的软件侧补充：occupancy、bank conflict、tiling |
| C4-10 | NVIDIA Nsight Compute（`ncu`） | 工具 | 在真 GPU 上取 achieved occupancy / L1 命中 / warp stall，和模拟器趋势对照 |
| C4-11 | PolyBench-GPU、gem5 `tests/` 里的 GPU 用例 | 基准 | 避免用玩具 kernel 得出普适结论 |
| C4-12 | LLVM Polly、Pluto | 工具 | 4.5 循环级并行：看依赖分析如何真的决定向量化 |

**4.2 向量**的专门路径：4.2 + 附录 G（Vector Processors in More Depth，选读）→ 用 gem5 ARM SVE 或 RISC-V V 跑同一 kernel 的两种向量长度 → 用 Roofline 预测、再实测。x86 上不要指望 gem5 给你可信的 AVX 结论。

**本章的验证动作**：同一个 kernel 在 gem5(GCN3) 与 Accel-Sim(NVIDIA) 上各跑一次，只比较**趋势**（occupancy 与 IPC 的单调性），不比较绝对值。能解释“为什么两者趋势一致/不一致”，4.4 就算学懂了。

### 2.3 第 5 章：TLP（一致性 / 同步 / 内存模型）

gem5 的主场。第 11 周只够覆盖一致性协议，5.5–5.6 需要额外两周（E4）。

| 编号 | 资源 | 类型 | 怎么用 |
|---|---|---|---|
| C5-1 | *A Primer on Memory Consistency and Cache Coherence*, 2nd ed（Nagarajan, Sorin, Hill, Wood, 2020）[开放获取](https://library.oapen.org/handle/20.500.12657/61248) | 书 | **第 5 章的标准补充教材**；新增 GPU 一致性章节，正好接第 4 章 |
| C5-2 | `src/mem/ruby/protocol/MESI_Two_Level.sm`、`MI_example.sm`、`MOESI_CMP_directory.sm` | 代码 | 与书 5.3/5.4 的状态表逐格对照 |
| C5-3 | gem5 文档：Ruby / SLICC 章节（`learning_gem5` 第三部分） | 文档 | 先跑通一个 Ruby 配置，再读 `.sm` |
| C5-4 | [herdtools7](https://github.com/herd/herdtools7)（herd7 / litmus7 / diy7） | 工具 | 5.6 的**唯一正确打开方式**：写 litmus test，在真机与模型下各跑一遍 |
| C5-5 | *Is Parallel Programming Hard…*（McKenney，perfbook，[免费](https://www.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html)） | 书 | 5.5 同步的工程视角：锁、RCU、内存屏障到底怎么用 |
| C5-6 | *The Art of Multiprocessor Programming*, 2nd ed（Herlihy & Shavit） | 书 | 5.5 的算法侧：LL/SC、CAS、无锁数据结构 |
| C5-7 | *x86-TSO: A Rigorous and Usable Programmer's Model*（Sewell et al., CACM 2010） | 论文 | 5.6 的 x86 侧；与 herd7 的 x86 模型对照 |
| C5-8 | *Modelling the ARMv8 Architecture, Operationally*（Alglave et al., TOPLAS 2016） | 论文 | 5.6 的弱内存模型侧；ARM 与 x86 的差异根源 |
| C5-9 | *What Every Programmer Should Know About Memory*（Drepper, 2007） | 报告 | NUMA、缓存行、伪共享的工程细节 |
| C5-10 | `src/mem/ruby/network/garnet/` | 代码 | 附录 F 的落地：拓扑、路由、流控；与 5.7 的互连议题衔接 |

**E4 实验设计（重要）**：写 3 个 litmus test（SB、MP、LB），先在真机上用 `litmus7` 跑出允许的结果集，再用 `herd7` 在 x86-TSO / ARMv8 模型下跑同一测试。你会亲眼看到“同一个程序在不同模型下允许不同结果”——这是 5.6 唯一能建立直觉的方法。

### 2.4 第 6 章：WSC（仓库级计算机）

**必须承认**：gem5 基本无法建模 WSC。能沾边的只有 6.3（虚拟化，靠 KVM + 页表/VM exit 机制）。第 6 章的正确学法是“读书 + 解析模型 + 追踪/测量”，不是跑模拟器。

| 编号 | 资源 | 类型 | 怎么用 |
|---|---|---|---|
| C6-1 | *The Datacenter as a Computer*, 3rd ed（Barroso, Hölzle, Ranganathan, 2018）[免费 PDF](https://archive.org/details/oapen-20.500.12657-61844) | 书 | **第 6 章的原书**，209 页，读它比读 H&P 第 6 章更值 |
| C6-2 | *The Tail at Scale*（Dean & Barroso, CACM 2013） | 论文 | 6.1–6.2 的核心：为什么 WSC 优化的是尾延迟不是均值 |
| C6-3 | *Attack of the Killer Microseconds*（Dean & Barroso, CACM 2017） | 论文 | 6.8 的当代版本：μs 级 I/O 与调度 |
| C6-4 | *Power Provisioning for a Warehouse-Sized Computer*（Fan, Weber, Barroso, ISCA 2007） | 论文 | 6.6 功耗/散热：超额配置（oversubscription）的定量依据 |
| C6-5 | [Google SRE Book](https://sre.google/sre-book/table-of-contents/)（免费） | 书 | 6.7 的运维视角：SLO、错误预算——WSC 的“性能”定义 |
| C6-6 | 6.3 虚拟化 → gem5 的 KVM 模式 + `src/arch/x86/{mmu,interrupts}.cc` | 代码 | 硬件虚拟化（VT-x/EPT）在 gem5 里能观测到的部分 |
| C6-7 | CloudSim / CloudSimPlus、SimGrid | 模拟器 | 只用于调度/拓扑层，**不是体系结构级模拟器**，别拿它当 gem5 用 |
| C6-8 | 6.4 互连 → 附录 F + 论文 *Slim Fly* / *Firebox*（机架级拓扑） | 论文 | 6.4 的网络部分：为什么 WSC 用 Clos 而不是胖树以外的结构 |
| C6-9 | 公开的云实例规格与价格表（AWS/GCP/Azure） | 数据 | 6.7 成本模型的真实输入；自己算一次 TCO |

**E5 的做法**：不写模拟器，写一个 **10 行的 TCO/功耗模型**（实例单价、PUE、利用率、尾延迟达标率），用真实价格表代入，回答“为什么云厂商愿意为 1% 的利用率付 10% 的硬件溢价”。这是第 6 章的正确产出形态。

---

## 3. 扩展模块（12 周之后，按需插入）

| 模块 | 对应 | 建议周 | 内容 | 产出 |
|---|---|---|---|---|
| E1 | 4.2 + 附录 G | 13 | 向量长度 / 通道数 → IPC 与利用率；Roofline 预测 vs 实测 | 一张 roofline 图 + 预测误差解释 |
| E2 | 4.4 | 14 | gem5 GCN3（SE）跑通一个 OpenCL kernel；读 `src/gpu-compute/` | 一次完整 GPU 实验的可复现包 |
| E3 | 4.4 + 4.6 | 15 | Accel-Sim 跑同一 kernel；与 `ncu` 真机指标对照 | gem5 vs Accel-Sim vs 真机 三方趋势对比 |
| E4 | 5.5–5.6 | 16 | 3 个 litmus test × (真机, herd7 模型) | “同一程序、不同模型、不同允许结果”的对照表 |
| E5 | 6.1–6.7 | 17 | Datacenter as a Computer + TCO/功耗解析模型 | 一页 TCO 模型 + 三条反直觉结论 |

每个扩展模块仍按“一页纸”产出，不要读完整本书的第 4/6 章。

---

## 4. 四条提醒

1. **第 4 章的 GPU 部分不是 gem5 的主场**：gem5 只有 AMD GCN3/Vega，SE 模式最稳。要 NVIDIA 就用 Accel-Sim，要改硬件就看 Vortex，要多 GPU 看 MGPUSim。选错工具是这一章最大的时间黑洞。
2. **第 6 章不要试图用模拟器**：WSC 是“系统 + 运维 + 成本”问题，产出应该是解析模型和真实数据，不是 `stats.txt`。
3. **5.6 内存模型必须动手**：只读书会以为“内存模型”是抽象定义；跑一次 `herd7` 才知道它是可枚举的结果集合。
4. **三个模拟器之间只比趋势，不比绝对值**：gem5 / Accel-Sim / 真机 的绝对 IPC 差 2 倍很正常，趋势不一致才是问题。
