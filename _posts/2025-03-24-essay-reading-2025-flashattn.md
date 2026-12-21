---
title: "Flash Attention论文阅读"
date: 2025-03-24 12:27:34 +0800
categories: ["Essay-Reading", "2025"]
math: true
published: true
---

## Abstract

---

- Transformers对于时间和空间的复杂度要求为 $O(n^2)$，要求大量空间和时间。
- 近似算法牺牲模型精度来换取计算复杂度的下降效果不佳。
- 缺失在GPU各个层级的读取策略，算法应该关注IO效率

---

- 提出了一个注意到IO的算法，采用 **tiling（条状化）** 方式来减少内存在HBM和GPU片上SRAM的读取数量。
- 计算了FlashAttn的IO复杂度，较标准Attn减少了对于HBM的读取次数。对于SRAM也达到了较优的范围。
- 拓展FlashAttn到块稀疏化注意力，达到了一个目前最优的attn近似算法。

---

## 介绍

---

- 近似算法目的是为了减少注意力机制的计算和内存要求。
- 主要包括稀疏近似和低秩近似，以及他们的组合。
- 计算复杂度实现了线性或近线性（相对于输入序列的长度），但没有实现系统时间的优化，因为他们只关注FLOPS的减少而没有关注内存读取开销(overhead)造成的问题。

---

- 提出对于attention 算法的IO-注意准则，说明在每一层快速/低速内存的读写情况。
- 在现代GPU，读写速度显著低于计算速度，大量的transformer运算受限于内存读取。
- 现存的编程界面和深度学习界面没有对内存读取的精细化管理。

---

- 提出了Flash Attention，在很少的内存读取的情况下计算了准确的注意力。
- 主要目标是**避免注意力矩阵对HBM的读取和写入**。
  - 在没有读取所有输入的情况下计算softmax。
  - 在反向传播时不存储中间注意力矩阵。
- 采用了以下的策略来解决上述挑战。
  - 重构了注意力运算，将输入分块，并多次扫描输入，不断计算和增加softmax的结果。（？）(tiling)
  - 将前向传播的softmax归一化因子储存，快速计算反向片上的注意力矩阵，比传统的从HBM中读取中间值矩阵计算的方法快。
  - 即使FLOPS因为重复计算增加了，我们也实现了算法的加速。

---

- IO复杂度的计算如下：
  - HBM读取： $O(N^2d^2M^{-1})$, d为注意力头数，M为SRAM的数量，原先的读取复杂度为 $O(N^2+Nd)$，并提供了一个下界表明其在任意算法上都有改进。
- 我们提供了flash attn对其他近似注意力算法的改进，通过克服其他近似算法对于内存读取的缺点。
- 块稀疏flash attn，较基础的flash attn提升2-4倍。并且其对IO复杂度的优化与稀疏比例关于某个因数成正比。
- 对于其他算子的拓展（多GPU注意力，核回归，块稀疏矩阵乘法。
- 经验性地验证了flashattn对模型的加速，并且在更长的上下文下提升模型质量。
  - 更快的训练速度。
  - 更高的模型质量。
  - 成为Benchmark。

## 背景介绍

### 硬件表现

我们主要关注GPU。其他硬件加速器也是相似的。

---

- **GPU内存层级**。自上而下主要有
  - GPU SRAM。速度最快但是内存很小。
  - GPU HBM(High Bandwidth Memory)。中等速度，中等大小内存。
  - 主要内存。CPU的DRAM。内存最大但是速度最低。
- 计算速度的提升使得**内存读写**成为最为严重的瓶颈，因此对于SRAM的探索是必须的。
- **执行模型**。GPU具有大量的线程执行一个运算操作（成为一个核）。每个核从HBM中读取输入，存在SRAM的寄存器中，计算后将结果存回HBM。
- **表现特点**。取决于对于内存读取和运算的平衡，可以分为**计算受限**和**内存受限**，通过**运算强度**进行衡量，也就是**每字节读取内存的运算数量**。
  - **运算受限**：运算消耗时间远大于读取HBM消耗的实现。典型例子是具有很大内在维度的矩阵乘法，或者是大量频道数目的卷积。（矩阵(N,M)*(M,N),M很大，或者是(N,C,H,W)进行卷积时C很大）
  - **内存受限**：该运算操作的时间取决于读取内存的次数，计算时间相对很少。例如逐个元素运算(激活，dropout)，以及规约操作(reduction)(例如求和，softmax，批量归一化，层归一化)
- **核融合**：加速内存受限运算的基础方式是核融合：如果有**多个运算应用到相同的输入**，可以只从HBM中**加载一次**，而不是多次加载。**编译器**可以自动融合许多逐元素的运算。但是，在模型训练的语境下，中间值仍然需要写回HBM用于反向传递，减少了核融合的效率。

---

### 标准的注意力机制部署

给定输入序列 $\mathbf{Q,K,V}\in\mathbb{R}^{N\times d}$, N是序列的长度，d是头的维度。采用多头注意力，我们有输出 $\mathbf{O}\in\mathbb{R}^{N\times d}$:

$$
\mathbf{S}=\mathbf{QK}^T\in\mathbb{R}^{N\times N}~~~~~\mathbf{P}=\text{softmax}\left(\dfrac{S}{\sqrt{d}}\mathbb{R}\right)~~~~~\mathbf{O}=\mathbf{PV}\in\mathbb{R}^{N\times d}
$$

- 标准形式的注意力机制需要将矩阵 $\mathbf{S}$ 和 $\mathbf{P}$ 存储在HBM中，这样我们就需要消耗 $O(N^2)$ 的内存。
- 一般来说，$N>>d$.

一般的注意力机制算法如下：

> 标准注意力机制
**要求**：矩阵 **$Q,K,V\in\mathbb{R}^{N\times d}$** 储存在HBM中。
>
> - 将 $Q,K$ 按块从HBM中加载(load)。计算 $S=QK^T$. 并将 $S$ 再写入HBM中。
> - 将 $S$ 从HBM中读取，计算softmax。 $P=\text{softmax}(S)$。将 $S$ 写入HBM中。
> - 将 $P,V$ 按块从HBM加载(load)。计算 $O=PV$。将 $O$ 写入HBM。
> - 返回 $O$。

- 内存读写问题将会被其他**逐元素**的操作加剧，例如对S的掩码操作，或者对P的dropout操作。这些操作带来的问题可以通过**融合运算**来减轻，例如将掩码操作融合到softmax。


---

### Flash Attention：算法，分析和扩展

#### 条块化和重复运算

- 目标：对于给定的位于HBM中的 $Q,K,V\in\mathbb{R}^{N\times d}$， 我们的目标是：减少对HBM的读写和计算出 $O\in\mathbb{R}^{N\times d}$。（至少是次N平方复杂度）
- 方法：条块化和重计算。

先列出改进后的算法。

> Flash Attention
> 前置：矩阵 $Q,K,V\in\mathbb{R}^{N\times d}$ 位于HBM，SRAM的大小为 $M$。
> 在softmax操作中，我们有：$P_{ij}=\dfrac{\exp(S_{ij}-m_i)}{\sum_j\exp(S_{ij}-m_i)}$, $m_i=\max_j\{S_{ij}\}$。所以我们用两个额外的矩阵 $m$ 和 $l$，分别储存**最大值**和**softmax的分母部分**。
>
> - 1.设置块大小 $B_c=\lceil\frac{M}{4d}\rceil$, $B_r=\min\left(\lceil\frac{M}{4d}\rceil,d\right)$
> - 2.在HBM初始化全零矩阵 $O_{N\times d}$，全零向量 $l\in\mathbb{R}^{N}$, 负无穷向量 $m\in\mathbb{R}^N$
> - 3.分裂成块操作：将Q矩阵分裂成大小为 $\mathbb{R}^{B_r\times d}$ 的，具有 $T_r$ 块的分块矩阵。可以写成： $Q=[Q_1,\ldots,Q_{T_r}]^T\in\mathbb{R}^{N\times d}$。同样的操作也应用于K和V，分裂成大小为 $\mathbb{R}^{B_c\times d}$ 的，具有 $T_c$ 块的分块矩阵。可以写成： $K=[K_1,\ldots,K_{T_c}]^T\in\mathbb{R}^{N\times d}, V=[V_1,\ldots,V_{T_c}]^T\in\mathbb{R}^{N\times d}$.
> - 4.对 $O,l,m$ 进行分块操作。其中将O矩阵分裂成大小为 $\mathbb{R}^{B_r\times d}$ 的，具有 $T_r$ 块的分块矩阵。可以写成： $O=[O_1,\ldots,O_{T_r}]^T\in\mathbb{R}^{N\times d}$。$l,m$ 矩阵分裂成 $l=[l_1,\ldots,l_{T_r}]^T\in\mathbb{R}^{N}, m=[m_1,\ldots,m_{T_r}]^T\in\mathbb{R}^{N}$.
> - 5.$j:=1 \to T_c$ 从HBM加载 $K_j,V_j\in\mathbb{R}^{B_c\times d}$。
>   - 6.$i:=1\to T_r$ 进行如下操作：
>   - 6.1 从HBM加载 $Q_i\in\mathbb{R}^{B_r\times d},m_i,l_i$
>   - 6.2 计算 $S_{ij}=Q_iK^T_j\in\mathbb{R}^{B_r\times B_c}$
>   - 6.3 $\tilde{m}_{ij}=\max_j(S_{ij})\in\mathbb{R}^{B_r}, \tilde{P}_{ij}=\exp(S_{ij}-\tilde{m}_{ij})\in\mathbb{R}^{B_r\times B_c},\tilde{l}_{ij}=\sum_{j}P_{ij}\in\mathbb{R}^{B_r}$
>   - 6.4 将计算出来的新值用于更新。$m^{\text{new}}_i\leftarrow\max(m_i,\tilde{m}_{ij})\in\mathbb{R}^{B_r}$. $l_i^{\text{new}}\leftarrow e^{m_{i}-m_i^{\text{new}}}l_i+e^{\tilde{m}_{ij}-m_i^{\text{new}}}\tilde{l}_{ij}$
> (Why?) ![img](/assets/img/posts/essay-reading-2025/3143301-20250309220254815-306827671.jpg)
>   - 6.5 $O_i\leftarrow \text{diag}(l_i^{\text{new}})^{-1}\left(\text{diag}(l_i)e^{m_i-m_i^{\text{new}}}O_i+e^{\tilde{m}_{ij}-m_i^{\text{new}}}\tilde{P}_{ij}V_j\right)$，将 $O_i,l_i,m_i$ 写回HBM。
> ![img](/assets/img/posts/essay-reading-2025/3143301-20250310154210305-940722124.jpg)

### 分析IO的复杂度

- 根据分析我们得到，进行矩阵乘法，会带来 $O(N^2d)$ 的操作。并且需要额外的空间储存 $m_i,l_i$。因此我们(额外)的空间复杂度即为 $O(n)$。
- 接下来我们需要分析的是对于**HBM的读写**复杂度。对于原始的标准注意力机制，我们需要有 $\Theta(Nd+N^2)$，分别存储矩阵和中间值 $S,P$。对于flash attention, 首先外循环每次都会载入 $\Theta(M)$ 的 $KV$ 元素。这样内循环每次都应该载入 $\Theta(Nd/M)$ 次来进行中间值运算。随后，为了中间值的更新和存取($m$,$l$)，每次都需要存取 $\Theta(Nd)$ 个元素。这样总共的读写复杂度为 $\Theta(N^2d^2/M)$。可以证明这样比原先的具有渐进复杂度的优化。

未完待续。
