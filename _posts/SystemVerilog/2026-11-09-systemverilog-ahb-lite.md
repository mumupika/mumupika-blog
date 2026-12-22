---
title: "AHB Lite 协议：简单的单 master 多 slave 总线协议学习"
date: 2026-11-09 21:20:05 +0800
categories: ["SystemVerilog"]
math: true
published: false
---

[Arm AMBA 3 AHB-Lite Protocol Specification](https://support.arm.com/documentation/ihi0033/a)

尝试通过 systemVerilog 实现总线协议 AHB Lite。

- 总线接口：一般是单 master 多 slave。
- 高性能可综合，高时钟频率系统：
  - 爆发传输；
  - 单时钟边缘操作；
  - 无三态实现；
  - 宽总线配置：64/128/256/512/1024.
- 场景：从者出现在：
  - 内部内存设备；
  - 外部内存接口；
  - 高带宽外周设备；

![img](/assets/img/posts/systemverilog/3143301-20261029160718940-1713682769.png)

接下来关注各个部分的结构。

## 信号描述，接口

### 全局信号

| 信号名 | 来源 | 描述 |
|---|---|---|
| `HCLK` | 时钟源 | 总线时钟，为所有总线传输定时。所有信号时序均与 `HCLK` 的上升沿相关。 |
| `HRESETn` | 复位控制器 | 总线复位信号，低有效，用于复位系统和总线。这是 AHB-Lite 中唯一的低有效信号。 |


### Master 信号

![img](/assets/img/posts/systemverilog/3143301-20261029163056435-455587547.png)

- **`HADDR[31:0]`**
  - 目的地：Slave 和译码器
  - 描述：
    - 32 位系统地址总线。

- **`HBURST[2:0]`**
  - 目的地：Slave
  - 描述：
    - burst 类型，指示传输是单次传输还是 burst 的一部分。
    - 支持固定长度 4、8、16 拍的 burst。burst 可以是递增或回绕的。也支持未定义长度的递增 burst。

- **`HMASTLOCK`**
  - 目的地：Slave
  - 描述：
    - 当为高时，表示当前传输属于一个锁定序列。它与地址和控制信号具有相同时序。

- **`HPROT[3:0]`**
  - 目的地：Slave
  - 描述：
    - 保护控制信号，提供关于总线访问的附加信息，主要供希望实现某种保护级别的模块使用。
    - 这些信号指示传输是取指还是数据访问，以及传输是特权模式访问还是用户模式访问。对于带内存管理单元的 master，这些信号还指示当前访问是否可缓存或可缓冲。

- **`HSIZE[2:0]`**
  - 目的地：Slave
  - 描述：
    - 指示传输大小，通常是字节、半字或字。协议允许更大的传输大小，最大为 1024 位。

- **`HTRANS[1:0]`**
  - 目的地：Slave
  - 描述：指示当前传输的传输类型。可以是：
    - `IDLE`
    - `BUSY`
    - `NONSEQUENTIAL`
    - `SEQUENTIAL`

- **`HWDATA[31:0]`ᵃ**
  - 目的地：Slave
  - 描述：
    - 写操作期间，写数据总线将数据从 master 传输到 slave。
    - 推荐最小数据总线宽度为 32 位。但可以扩展以支持更高带宽操作。

- **`HWRITE`**
  - 目的地：Slave
  - 描述：
    - 指示传输方向。
      - 为高时表示写传输；
      - 为低时表示读传输。
    - 它与地址信号具有相同时序，但在整个 burst 传输期间必须保持不变。

- 写数据总线宽度不限于 32 位。

### Slave 信号

![img](/assets/img/posts/systemverilog/3143301-20261029163112014-960754819.png)

- **`HRDATA[31:0]`ᵃ**
  - 目的地：多路选择器
  - 描述：
    - 读操作期间，读数据总线将数据从被选中的 slave 传输到多路选择器。然后多路选择器将数据传送给 master。
    - 推荐最小数据总线宽度为 32 位。但可以扩展以支持更高带宽操作。

- **`HREADYOUT`**
  - 目的地：多路选择器
  - 描述：
    - 当为高时，`HREADYOUT` 表示总线上的传输已完成。
    - 该信号可被拉低以延长传输。

- **`HRESP`**
  - 目的地：多路选择器
  - 描述：传输响应，经过多路选择器后向 master 提供关于传输状态的附加信息。
    - 当为低时，`HRESP` 表示传输状态为 `OKAY`。
    - 当为高时，`HRESP` 表示传输状态为 `ERROR`。

- 读数据总线宽度不限于 32 位。


### 解码器信号

- **名称**：HSELx
  - **目标**：从机 (Slave)
  - **描述**：每个 AHB-Lite 从机都有其自己的从机选择信号 HSELx，该信号表示当前传输是面向所选从机的。当从机最初被选中时，它还必须在响应当前传输之前监控 HREADY 的状态，以确保前一个总线传输已经完成。
    - HSELx 信号是地址总线的组合逻辑解码。

- **脚注**：
  - **a.** HSELx 中使用的字母 x 必须更改为系统中每个 AHB-Lite 从机的唯一标识符。例如，HSEL_S1、HSEL_S2 和 HSEL_Memory。

> **注意**
>
> 通常，解码器还会向多路复用器提供 HSELx 信号，或者从 HSELx 信号派生的信号/总线，以使多路复用器能够将适当的信号从选定的从机路由到主机。重要的是，这些额外的多路复用器控制信号必须重新定时到数据阶段 (data phase)。

![img](/assets/img/posts/systemverilog/3143301-20261102100944315-997505638.png)

### 多路复用器信号

- **名称**：HRDATA[31:0]
  - **目标**：主机 (Master)
  - **描述**：读数据总线，由解码器选择。

- **名称**：HREADY
  - **目标**：主机和从机 (Master and slave)
  - **描述**：当为高电平 (HIGH) 时，HREADY 信号向主机和所有从机指示先前的传输已完成。

- **名称**：HRESP
  - **目标**：主机 (Master)
  - **描述**：传输响应，由解码器选择。

![img](/assets/img/posts/systemverilog/3143301-20261102100956602-1980005501.png)

## 传输

这应该是最重要的一部分。我们需要仔细地了解。

### 基础传输

- **地址传输相位**：持续一个 `HCLK` 周期，除非被前序传输延长。
- **数据传输相位**：可能被要求持续多个 `HCLK` 周期。`HREADY` 信号来表明需要传输多少个时钟周期。

- **`HWRITE`**：控制信号，表明传输方向。
  - HIGH, master->[HWDATA]->slave;
  - LOW, slave->[HRDATA]->master

![img](/assets/img/posts/systemverilog/3143301-20261029164724972-2083717194.png)

1. HCLK上升沿 #1：驱动地址与控制信号到总线；
2. HCLK上升沿 #2：slave采样地址与控制信号。
3. 驱动 HREADY 信号。在 HCLK上升沿 #3，master 采样该信号。

通过 HREADY 信号可以实现等待周期。

![img](/assets/img/posts/systemverilog/3143301-20261029165421569-2085734385.png)

### 传输类型

- 传输可由 `HTRANS[1:0]` 控制分为以下四种类型之一。

- **`HTRANS[1:0] = b00`，类型：`IDLE`**
  - 表示不需要进行数据传送。
  - 当 Master 不想执行数据传送时，使用 `IDLE` 传输。
  - 建议 Master 使用 `IDLE` 传输来终止锁定传输。
  - Slave 必须始终对 `IDLE` 传输提供零等待状态的 `OKAY` 响应，并且必须忽略该传输。

- **`HTRANS[1:0] = b01`，类型：`BUSY`**
  - `BUSY` 传输类型使 Master 能够在 burst 中间插入空闲周期。
  - 该传输类型表示 Master 正在继续一个 burst，但下一个传输不能立即进行。
  - 当 Master 使用 `BUSY` 传输类型时，地址和控制信号必须反映 burst 中的下一个传输。
  - 只有未定义长度的 burst 才能将 `BUSY` 传输作为 burst 的最后一个周期。更多信息见第 3-10 页“BUSY 传输后的 burst 终止”。
  - Slave 必须始终对 `BUSY` 传输提供零等待状态的 `OKAY` 响应，并且必须忽略该传输。

- **`HTRANS[1:0] = b10`，类型：`NONSEQ`**
  - 表示单次传输或 burst 的第一个传输。
  - 地址和控制信号与前一个传输无关。
  - 总线上的单次传输被视为长度为 1 的 burst，因此传输类型为 `NONSEQUENTIAL`。

- **`HTRANS[1:0] = b11`，类型：`SEQ`**
  - burst 中剩余的传输是 `SEQUENTIAL`，其地址与前一个传输相关。
  - 控制信息与前一个传输完全相同。
  - 地址等于前一个传输的地址加上以字节计的传输大小；传输大小由 `HSIZE[2:0]` 信号指示。
  - 对于回绕 burst，传输地址在地址边界处回绕。

![img](/assets/img/posts/systemverilog/3143301-20261030103620492-348036222.png)

### 锁传输 (Locked transfers)

- 锁定访问：需要 `HMASTLOCK = 1.`
- slave 不可分割当前传输序列，必须在其他任务之前处理。
- 用于维护信号量完整性。
- 建议在锁传输后插入 `IDLE`。

### 传输大小

- `HSIZE` 用于表明传输数据的大小。
  - Byte: 8 bits, HSIZE[2:0] = 000;
  - Halfword: 16 bits, HSIZE[2:0] = 001;
  - Word: 32 bits, HSIZE[2:0] = 010;
  - DoubleWord: 64 bits, HSIZE[2:0] = 011;
  - 4-word line: 128 bits, HSIZE[2:0] = 100;
  - 8-word line: 256 bits, HSIZE[2:0] = 101;
  - 512 bits, HSIZE[2:0] = 110;
  - 1024 bits, HSIZE[2:0] = 111;
- HSIZE <= 总线宽度。
- HSIZE + HBURST 来决定地址的回卷边缘。
- HSIZE与地址总线时许相同，但是突发传输中需要保持恒定。

### 爆发操作

包括了如下的操作：

- HBURST[2:0]: 类型 描述
  - 000 SINGLE 单次爆发
  - 001 INCR 增加不定长的爆发
  - 010 WRAP4 4拍回卷爆发
  - 011 INCR4 4拍增加爆发
  - 100 WRAP8 8拍回卷爆发
  - 101 INCR8 8拍增加爆发
  - 110 WRAP16 16拍回卷爆发
  - 111 INCR16 16拍增加爆发

- master 不能发起超过 1KB 地址边界的递增爆发。
- master 通过以下两个操作来实现单次传输：
  - 单次爆发
  - 为定义长度的爆发，但是爆发次数为1
- 爆发大小=拍数(beats)。传输大小=拍数xHSIZE
- 需要注意内存对齐。

#### 爆发传输过程中的中止

- BUSY 状态表明在爆发过程中，master 需要准备时间来准备下一次传输。
- 在不定长传输中，BUSY+NONSEQ/IDLE用于终止不定长突发。
- 不允许使用BUSY来处理固定长度突发的中止。
- 不允许在单次爆发后立刻使用BUSY。
  - 单次爆发必须跟随一次IDLE传输/NONSEQ传输。

#### 早期爆发的中止

- Slave 的错误提示
- 多层级互联中止

##### Slave 错误回复

- Master可以停止爆发传输，也可以继续。

#### 爆发传输的例子

这里大部分都是很重要的波形图了。

![img](/assets/img/posts/systemverilog/3143301-20261102100616851-540005760.png)
![img](/assets/img/posts/systemverilog/3143301-20261102100626438-1586184612.png)
![img](/assets/img/posts/systemverilog/3143301-20261102100634225-2016674232.png)
![img](/assets/img/posts/systemverilog/3143301-20261102100642865-2115147055.png)
![img](/assets/img/posts/systemverilog/3143301-20261102100651144-528042226.png)

- wrap4 的例子：可以看到 HSIZE 是 word (32 bits)，wrap4 就需要在 4x4 = 16 Byte 边界进行回卷。这样对于0x38:
  - 0x38 & ~(0x10 - 1) = 0x30
  - 因此边界是 [0x30, 0x40)
  - 这样需要在越界的时候实现回卷。

#### 为什么 HBURST 需要输出给 slave？

- 8年前，有人给了答案：[Why does an AHB slave require HBURST signal?](https://community.arm.com/forums/f/soc-design-and-simulation-forum/12885/why-does-an-ahb-slave-require-hburst-signal)
  - 更复杂的 slave 可能会使用 HBURST 信息来预取更长已知长度突发的数据，或者在将写入数据写入慢速内存之前将其缓冲。
  - DRAM slave 控制器就是一个常见的例子。在解码“行”和“列”地址时，初始访问延迟较高；但之后对已打开的“行”的访问可以减少等待状态。如果 DRAM 控制器将每次访问都视为与前一次访问无关，则每次访问都需要解码“行”和“列”，因此延迟可能会更高。

### 等待传输

- Slave 通过 HREADY 拉低的方式来插入等待状态。
- 在等待阶段，Master将会收到限制。
  - 传输类型改变的限制
  - 地址改变的限制

#### 等待阶段的传输类型改变限制

- 等待阶段**禁止改变传输类型**，除了以下状态：
  - IDLE/BUSY+定长爆发/BUSY+不定长爆发

##### IDLE 传输

- 允许从 IDLE->NONSEQ。转变后必须在等待周期内保持不变，直到 HREADY 拉高（等待周期结束）。

![img](/assets/img/posts/systemverilog/3143301-20261102103821769-586638269.png)

##### BUSY 传输，定长爆发

- 允许从BUSY->SEQ。转变后必须在等待周期内保持不变。
- 注意只有在 INCR4/8/16 与 WRAP4/8/16 中才有 BUSY。因此不适用于 single。

![img](/assets/img/posts/systemverilog/3143301-20261102104607069-1635906885.png)

##### BUSY 传输，不定长爆发

- 允许从 BUSY->NONSEQ。转变后必须在等待周期内保持不变，直到 HREADY 拉高。

![img](/assets/img/posts/systemverilog/3143301-20261102104709421-2006684809.png)
