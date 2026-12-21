---
title: "Data Parallel, Distributed Data Parallel with Collective Communication inside"
date: 2025-04-15 15:33:56 +0800
categories: ["Essay-Reading", "2025"]
math: true
published: true
---

- 数据并行，分布式数据并行和集合通信

## 常见的集合通信原语

- pytorch DDP.
- ![img](/assets/img/posts/essay-reading-2025/3143301-20250413141240883-702475544.png)
- NCCL: 我们只需要再关注一个Reduce-scatter。
- ![img](/assets/img/posts/essay-reading-2025/reducescatter.png)

## DP 和 DDP 分别是怎么工作的？

Data Parallel数据并行存在主节点和工作节点。主要的工作方式：

1. 从锁存中获取数据到GPU-1中。GPU-1将会具有最新的模型和新的mini-batch数据。
2. GPU-1 向其他GPU发送数据，将自己获得的mini-batch数据分成多份，分布到对应的GPU进行计算。(scatter)
3. GPU-1向其他GPU复制模型。(broadcast)
4. （并行）进行前向传播计算。分别在各自的数据上计算出输出和损失。
5. 输出规约到GPU-1（master）上。(all-gather)
6. master计算出loss。
7. loss将会被传播到各个GPU上（scatter）
8. （并行）随后反向传播来计算参数梯度。
9. 将梯度规约到主节点上。（Reduce）
10. 主节点更新模型。

![img](/assets/img/posts/essay-reading-2025/3143301-20250413144744279-2033229842.png)

### 很明显，代价是什么呢？

- 数据冗余。数据先复制了一份，再进行传播。
- 模型复制。每个模型的参数都需要再GPU-1上重新同步。
- 负载不均衡。主GPU开销很大，并且导致无法使得其他GPU充份利用。

## DDP 分布式数据并行

每个GPU都具有自己的一个模型的copy，因此不需要拥有master节点来拷贝模型。每个进程中的模型具有相同的初始值。只需要在初始化时刻，由一个模型初始化参数，并将初始化好的参数传播到各个GPU即可。(broadcast)

- 加载数据。（并行地）从锁页内存中加载数据。保证每个GPU加载到的数据均有不同。（boost算法即可）
- 前向传播。(并行地)前向传播计算，输出并计算损失。
- **反向传播**。饭向传播过程中不仅计算梯度，也要对梯度进行**all-reduce**操作。

![img](/assets/img/posts/essay-reading-2025/3143301-20250413145755575-215993256.png)

- 并行地更新梯度。因为每个GPU上具有相同的模型初始参数，具有相同的梯度和更新策略，因此不需要进行同步。

## All-Reduce 应该怎么执行？

### Ring 算法：基本形式

![img](/assets/img/posts/essay-reading-2025/3143301-20250415152853242-768232964.png)
![img](/assets/img/posts/essay-reading-2025/3143301-20250415152938347-1147353950.png)

- Step1: 针对于rank=r的worker：
  - 发送block r给rank=r+1的worker
  - 从rank=r-1的worker接收block r-1.
- Step2:
  - 发送block r-1给r。
  - 接收block r-2给r。
- 持续上述步骤K-1次。K为具有的worker数量。
- 最后将rank统一减去1，进行ring-allgather操作。
