---
title: "Deepseek V3 技术报告"
date: 2025-09-19 23:19:05 +0800
categories: ["Essay-Reading", "2025"]
math: true
published: true
---

[文章来源](https://arxiv.org/pdf/2412.19437)
文章为自行阅读理解，如有纰漏敬请各位读者指点批评！

## 主要关注

**架构方面**：

- MoE模型，671B，每个token将有37B激活参数。
- MLA（Multi-head latent attention, 多头潜在注意力机制），DeepSeekMoe架构。
- 无辅助损失函数(auxiliary loss function) -> 负载均衡
- MTP(multi-token prediction, 多token预测)。

**训练层面**：

- 预训练：14.8万亿不同的，高质量的token。
- 后训练：SFT+强化学习。

**基础设施**：

- 计算集群？训练框架？调优？
- FP8（8位浮点数）训练。
- prefill-decode。
- 对硬件设施的相关建议

## 基础架构

### MLA: Multi-latent Attention 多头潜在注意力机制

![img](/assets/img/posts/essay-reading-2025/3143301-20250919090030469-1097306748.png)

基本的deepseek仍然是transformer架构的。也就是我们熟悉的(MHA)-(Add-Norm)-(FFN)-(Add-Norm)。通过MLA和deepseekMoe架构来增强模型训练速度和表现。同时引入了无辅助函数负载均衡的方式来减轻由于**负载均衡**而导致的表现下降。

对于MLA架构，首先做好符号约定。

- $d$: 词嵌入维度。
- $n_h$: 注意力头的数目。
- $d_h$: 每个头的维度。
- $h_t\in\mathbb{R}^d$: 代表了第 $t$ 个token在输入Attention前的隐状态向量。

MLA的核心其实就是对注意力KV进行**低秩联合压缩**，从而减少推理过程中的KVCache。这样我们其实有：

- 首先，对输入的隐向量进行一次低秩投影：

$$
c_t^{KV}=W^{DKV}h_t\in\mathbb{R}^{d_c}, W^{DKV}\in\mathbb{R}^{d_c\times d}
$$

- 接着，利用升维将其还原成所需要的KV。这一步替代了MHA原先的直接通过 $W_K\in\mathbb{R}^{d_k\times d}$ 直接将 $x\in\mathbb{R}^{d}$ 线性变换成 $K$ 的步骤。（同样与V相同，$W_V\in\mathbb{R}^{d_v\times d}$.）

$$
\begin{aligned}
[k_{t,1}^c;k_{t,2}^{c};\ldots,k_{t,n_h}^c]=k_t^{c}=W^{UK}c^{KV}_t\\
[v_{t,1}^c;v_{t,2}^{c};\ldots,v_{t,n_h}^c]=v_t^{c}=W^{UV}c^{KV}_t
\end{aligned}
$$

在这里，$W^{UK}, W^{UV}\in\mathbb{R}^{d_hn_h\times d_c}$。通过这样的方式，我们可以以计算换空间，不再存储 $\mathbb{R}^{d_hn_h\times d}$ 的K和V向量，而仅仅存储 $\mathbb{R}^{d_h\times d_c}$ 的 $c$ 向量，从而固定住多个投影（升降维矩阵），既保留了MHA的表达性质，也实现了MQA的减少KVCache的能力。

- 在这篇笔记中，[科学空间](https://kexue.fm/archives/10091) 详细介绍了为什么需要对RoPE单独进行变换和解耦。对于RoPE旋转位置编码，我们计算出来的投影矩阵会出现与token顺序有关的项，这样就无法形成固定的投影矩阵。因此我们需要单独进行处理和储存。因此我们储存的仅有 $c_t$ 和 $K_t^R$ 向量。

$$
\begin{aligned}
k_t^R &=\text{RoPE}(W^{KR}h_t)\\
k_{t,i} &= [k_{t,i}^c;k_t^R]
\end{aligned}
$$

- 同时对于输入的查询向量 $Q$，我们也进行低秩分解，同时将旋转位置编码解耦合。注意这里和 $K$ 的处理不同。这里采用的是进行了低秩投影变换后的 $c_t^q$ 进行的，而不是对输入向量进行处理。

$$
\begin{aligned}
c_t^{Q}&=W^{DQ}h_t\\
[q_{t,1}^c;q_{t,2}^{c};\ldots,q_{t,n_h}^c]&=q_t^{c}=W^{UQ}c^{Q}_t\\
q_t^R &=\text{RoPE}(W^{QR}c_t^Q)\\
q_{t,i}&= [q_{t,i}^c;q_{t,i}^R]
\end{aligned}
$$

- 最终通过softmax的方式，将多个头的输出计算出来，拼接并投影出最终的结果。

$$
\begin{aligned}
o_{t,i}&=\sum_{j=1}^t\text{Softmax}_j(\dfrac{q^T_{t,i}k_{j,i}}{\sqrt{d_h+d_h^R}})v_{j,i}^c\\
u_t&=W^o\text{concat}(o_{t,i})
\end{aligned}
$$

![img](/assets/img/posts/essay-reading-2025/3143301-20250919093414089-1126982522.png)

如上图所示，我们就完成了 MHA -> MLA -> RoPE+MLA 的变换。

### Deepseek Moe

对于Moe架构，我个人还是需要一些base知识。因此我需要在这里记录一下Moe的相关介绍。

#### Basic: What is Moe(Mixture of Experts)?

什么是混合专家？在Transformer中，混合专家模型主要有两部分：**稀疏混合专家层**和**门网络/路由**。

- 稀疏的混合专家层：用于替代稠密的FFN网络。其中，我们将会有多个**专家**，每个专家都是一个FFN网络（也可以是更加复杂的神经网络，甚至是Moe本身！）
- 一个门网络或者路由：用来判断和决定，当前的token**应该被传递给哪一个专家模型**。这样，对于路由来说，其参数的学习和预训练将会非常重要，会决定了我们模型的最终表现效果。

![img](/assets/img/posts/essay-reading-2025/3143301-20250919231302009-1633514498.png)

这样，我们就将传统的FFN替换成了MoE层，包括了一个路由和一定数量的专家。但是，专家模型也曾经遭遇以下的困难。

- 微调的时候，泛化性很低，导致过拟合。
- 推理的时候，对内存的要求非常高。
