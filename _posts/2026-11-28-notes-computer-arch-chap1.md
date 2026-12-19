---
title: "Introduction"
date: 2026-11-28 19:31:42 +0800
categories: ["Notes", "Computer-Arch"]
math: true
published: true
media_subpath: /assets/img/posts/notes-computer-arch
---

## 计算机

图灵机(1936) -> 冯诺伊曼架构(1940) -> ENIAC(1946)

## 设备分类

- PMD 个人移动设备
- 桌面计算机（笔记本）
- 服务器
- 集群/仓库级别电脑
- 嵌入式设备

## 两个定律

- Moore's Law: 摩尔定律：经验定律。在计算硬件的发展历史中，密集集成电路中的晶体管数量大约每两年翻一番。持续了50年，但已经失效。
- Dennard's scaling: 即使晶体管数量增加，每个晶体管的尺寸更小，功率密度在一定面积的硅内保持恒定。2004 年定律失效，因为电流和电压不可能一直下降，同时又能保持集成电路的可靠性。
  - 失效主要原因可能是在小尺寸芯片上，漏电流会带来更大的挑战，并导致芯片发热，从而引发热失控的风险，进而进一步增加能耗。
- Amdahl's Law: 多处理器带来的性能收益受限于任务的并行能力。

## 处理器性能增长速度的放缓

- 摩尔定律的放缓与丹纳德缩放定律的终结->晶体管性能不再提升；
- 微处理器的功耗开销；
- 单一性能要求高的处理器被多个低功耗处理器替代；
- 多处理器受到阿姆达尔定律的限制。

## Flynn Taxonomy

- 应用中的主要并行策略：
  - 数据层面的并行
  - 任务层面的并行
- 计算机体系结构细分成 4 个主要的并行策略：
  - SISD（指令级并行, ILP）
  - SIMD（数据级并行, DLP）
  - MISD
  - MIMD（线程级并行/请求级别并行, TLP/RLP）

> 很多人认为 TPU 是 MISD 的代表——数据二维流动，激励与权重流经每一个 MAC 单元，相当于执行单一的指令运算（乘累加），多条数据流。但是笔者认为 TPU 应该是 SIMD 架构 或者 MIMD 架构。对于脉动阵列，唯一的指令就是对多条数据流进行乘累加。

![img](3143301-20261120143959729-1583346557.png)


## 编程语言层级

- 高级语言/汇编语言/二进制（机器语言）

## 指令集架构 ISA

- 计算机体系结构=ISA+机器组织+硬件
- ISA是"指令集架构(Instruction Set Architecture)"的简称，是软件与硬件的桥梁。
  - 相同的 ISA 有着不同的硬件实现方式——微体系结构(microarchitecture)

### 分类

- 内存取址模式/是否要求内存对齐。RISCV 采用字节取址方式。
- 寻址模式。RISCV 包括了：寄存器/立即数/寄存器+立即数（偏移）的寻址方式。
- 类型与操作数的大小。RISCV支持 8/16/32/64 bit 操作数以及 IEEE 754 浮点数（32/64位）。
- 操作类型：数据传输/算术与逻辑运算/控制/浮点数等。RISCV 有 R/I/S/J/B/U 6 种指令类型。
- 控制流指令。通过 PC 相对寻址的方式，利用条件指令实现跳转。
- 指令长度。RISCV 采用32 bit定长指令长度。

### 常用术语

- CISC: Complex Instruction Set Computer
- RISC: Reduced Instruction Set Computer
- VLIW: Very Long Instruction Word
- EPIC: Explicitly Long Instruction Word
- Vector Processor

## 技术趋势对ISA的影响

- 集成电路逻辑技术。
- 半导体DRAM（动态随机访问存储器）。
- 半导体闪存（可上电擦写的可编程只读存储器）。
- 磁盘技术。
- 网络技术。

## 性能趋势

### 带宽与延迟

- 带宽：在给定时间内完成工作的数量。
- 延迟：一项工作从开始到结束所需要的时间。

### 晶体管/线网的性能

- 通过特征大小来衡量，决定了晶体管/线网在 x 或者 y 维度上的最小间距。
- 缩小特征尺寸将提升晶体管性能。
- 线网的性能不会因为特征尺寸的减小而提升。

### 功耗

- 顶峰功耗(peak power)
- 热设计功率(Thermal Design Power)
  - 决定了冷却的要求。
  - 电源需要高于热设计功率。
  - 冷却系统也需要匹配甚至超过热设计功率。
- 能量效率：逐任务功耗(Energy per task)

#### 【公式】动态能耗

- 对于晶体管来说，最常用的是动态能耗。一个周期（0->1->0 或者 1->0->1）所消耗的能量与电容负载和电压的平方乘积成正比。

$$
\textrm{Energy}_{\textrm{dynamic}}\propto \textrm{Capacitive Load}\times \textrm{Voltage}^2
$$

- 这样单次转换我们就有：

$$
\textrm{Energy}_{\textrm{dynamic}}\propto \dfrac{1}{2}\times\textrm{Capacitive Load}\times \textrm{Voltage}^2
$$

- 动态功率则为：

$$
\textrm{Energy}_{\textrm{dynamic}}\propto \dfrac{1}{2}\times\textrm{Capacitive Load}\times \textrm{Voltage}^2\times \textrm{Frequency switched}
$$

#### 降低动态能耗

- 什么都不做：关闭不活跃的单元的时钟激励。对于 idle 的模块，关闭他们。
- 动态电压-频率调节 (DVFS)。根据公式，模块根据自身工作负载调节电压与时钟频率。
- 低功耗模式。
- 关闭其余模块，让单一模块超频。
- 异构核心。在笔者的 Mac 上就具有 2 能效 + 6 性能 的CPU核心。长时间需要运行的应用就调度到能效核心上，短时间高性能的应用就在高性能核心上使用。

#### 【公式】静态能耗

$$
\textrm{Power}_{\textrm{static}} \propto \textrm{Current}_{\textrm{static}}\times \textrm{Voltage}
$$

- 静态功耗与设备数量相关。
- power gating：关闭设备。

### 开销

- IC 开销 = (芯片开销 + 测试芯片开销 + 封装与最终测试开销) / 最终测试收获
- 芯片开销 = 晶圆开销 / (晶圆上的芯片数目 x 良率) = 晶圆面积 / 良好芯片面积

### 模块依赖度

- 失败平均时间 MTTF
- 修复平均时间 MTTR
- 失败间隔平均时间 MTBF = MTTF + MTTR
- 可用性：MTTF / MTBF
- FIT：在 10^9 小时内的失败次数
- AFR：年失败率：

$$
\textrm{AFR} = 1 - e^{-365\times 24 / MTBF}\approx 365\times 24 / MTBF
$$

### 安全

- 指令投机攻击
- 缓存攻击
- 多线程调度攻击


### 性能

- 反应时间/执行时间
- 吞吐

#### 提速比

- A 方案相对于 B 方案的 speedup：time_b / time_a
- 可以从实际墙钟或者 CPU 周期数来衡量执行时间。

#### 指标总结

- 算数平均时间
- 加权平均时间
- SPEC加速比（就是增加了一个参考执行时间，实现归一化）：time_a / time_ref
- 几何平均

$$
G_m = \sqrt[n]{\prod_{i = 1}^{n}sample_{i}}\\
sample_{i} = \text{SPECRatio}
$$

## 计算机设计的一些准则

- 利用并行性：数据级并行，线程级并行，请求/任务级并行。
- 利用流水线：指令级并行；
- 利用预测/投机：分支预测，投机解码（AI）
- 利用局部性：缓存/预取/时空重排
- 提供可靠性与冗余性
- 根据常见情况与极端情况进行权衡

### 【公式】Amdahl 定律

$$
\begin{aligned}
\textrm{Execute time}_{\textrm{new}} &= \textrm{Execute time}_{\textrm{old}}\times \left((1 - \textrm{Fraction}_{\textrm{enhanced}} + \dfrac{\textrm{Fraction}_{\textrm{enhanced}}}{\textrm{Speedup}_{\textrm{enhanced}}}\right)\\
\textrm{Speedup}_{\textrm{overall}} &= \dfrac{\textrm{Execute time}_{\textrm{old}}}{\textrm{Execute time}_{\textrm{new}}} = \dfrac{1}{1 - \textrm{Fraction}_{\textrm{enhanced}} + \dfrac{\textrm{Fraction}_{\textrm{enhanced}}}{\textrm{Speedup}_{\textrm{enhanced}}}}
\end{aligned}
$$

### 【公式】处理器性能衡量

- CPU 时间计算

$$
\begin{aligned}
\textrm{CPU time} &= \textrm{CPU clock cycles for a program} \times \textrm{Clock cycle time}\\
\textrm{CPU time} &= \dfrac{\textrm{CPU clock cycles for a program}}{\textrm{Clock rate}}\\
\textrm{CPU time} &= \textrm{Instruction count} \times \textrm{CPI}\times \textrm{Clock cycle time}
\end{aligned}
$$

- CPI: 每个指令需要的时钟周期。

$$
\textrm{CPI} = \dfrac{\textrm{CPU clock cycles for a program}}{\textrm{Instruction count}}
$$


## 常见误区

- 指数定律一定会放缓。✅
- 工艺上的线宽不再和晶体管宽度相互绑定。✅
- 多处理器是银弹（可以解决一切）❌，Amdahl定律已经告诉我们无法加速串行任务。
- 单点错误率是系统可靠性的瓶颈。✅
- 提升性能的硬件增强同时提升能源效率，或者在最坏情况下是能源中和的。❌
- 基准benchmark永远有效。❌
- 平均故障时间很长意味着几乎不会故障。❌
- 峰值性能可以代表系统性能。❌
- 错误检测可以降低可靠性。✅
  - 要求我们需要添加一定的错误恢复机制（重试、降级、容灾...）
  - 检测错误->提供修复方法，否则不要检测（尤其是那些不影响重要功能的错误）
