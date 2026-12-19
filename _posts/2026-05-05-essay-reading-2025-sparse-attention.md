---
title: "混合注意力(2): 稀疏注意力"
date: 2026-05-05 15:51:44 +0800
categories: ["Essay-Reading", "2025"]
math: true
published: true
media_subpath: /assets/img/posts/essay-reading-2025
---

[Toc]

## 稀疏注意力机制

### SWA架构

SWA是一种很常见和经典的稀疏注意力架构，在LongFormers[^1]中，讲述了SWA，dilated SWA和global+SWA机制。这里我们就简单讲一下SWA。论文中给出了原本的稠密Attention计算和其余的稀疏注意力计算机制。

![img](3143301-20260426211240427-1737951194.png)

SWA机制的原理很简单：每个token只关注其前后 $\dfrac{w}{2}$ 个token的Key和Value值。这样，为了简化计算，我们设 $d_k=d_v=d$。这样就有 $\mathbf{q}_j\in\mathbb{R}^{d}, \mathbf{K}_j\in\mathbb{R}^{w\times d}, \mathbf{V}_j\in\mathbb{R}^{w\times d}$. $\mathbf{K}_j$ 和 $\mathbf{V}_j$ 都是从 $\mathbf{K}\in\mathbb{R}^{n\times d}$ 中挑选 $j$ 的前 $\dfrac{w}{2}$ 与后 $\dfrac{w}{2}$，以及自己一行形成的子矩阵。这样我们每一层Transformer Block的计算复杂度就是 $O(nwd)$, 空间复杂度在训练/prefill情况下为 $O(nwd)$，在decode的场景下则为 $O(wd)$。

[^1]:[Longformer: The Long-Document Transformer](https://arxiv.org/abs/2004.05150)
