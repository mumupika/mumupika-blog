---
title: "MOS 晶体管理论"
date: 2026-12-17 12:38:04 +0800
categories: ["Notes", "Digital-IC"]
math: true
published: true
order: 2
---

## 引入

### 晶体管符号

- 晶体管之前都被认为是**理想开关**。
- 但是本章我们需要建立一些理想的 MOS 晶体管的特征模型。
- 一些经典的MOS晶体管的符号如下：
  - (a): 展示了栅极电压在什么条件下导通。NMOS 在栅极为 1 导通，PMOS 在栅极为 0 时导通，因此加了一个小`o`。
  - (b): 展示了基底的连接方式。我们可以通过基底中电荷的分布来记忆：从空穴指向电子。对于 NMOS，沟道载流子为电子。对于 PMOS，沟道载流子为空穴。
  - (c): 通过电流的流向来记忆。对于 NMOS：上方一般为源极（高电压），因此从漏极流出。对于 PMOS：下方一般为源极（低电压），因此从源极流入。

![img](/assets/img/posts/notes-digital-ic/3143301-20261128203208192-972770112.png)

### 多数载流子器件

- MOS晶体管是多数载流子器件：
  - NMOS 的多数载流子是**自由电子**；
  - PMOS 的多数载流子是**空穴**。
- 电流在沟道中的大小取决于**栅极的电压大小**。
- 如下图所示：MOS晶体管的栅极是**良好的导体**，中间有一层很薄的二氧化硅层；基底则是参杂硅。这是一个NMOS，因此基底为 p 参杂。
  - 栅极和基底形成了一个电容。

![img](/assets/img/posts/notes-digital-ic/3143301-20261130225653181-1034058066.png)

### 不同电压下的基底表现

- 在不同电压下，MOS基底形成不同的区域和模式：
  - Accumulation（累积区）：$V_{g} < 0$。此时栅极带负电，基底中的空穴被吸引到了二氧化硅层下。
  - Depletion（耗尽区）：$0 < V_{g} < V_{t}$。此时栅极带一定的正电，空穴被驱逐到基底底部，形成一个几乎不带电荷的耗尽区。
  - Inversion（反相区）：$V_{g} > V_{t}$。此时基底里的自由电子被吸引到二氧化硅层底下，形成一个导电区域称为反相区。耗尽区下是一个几乎不带电荷的耗尽区。
  - $V_{t}$: 阈值电压。一般取决于载流子数目+氧化层厚度。

### 不同的工作模式：以NMOS为例子

- NMOS 的工作模式，取决于栅极电压 $V_g$，源极电压 $V_s$ 与漏极电压 $V_d$。
  - $V_{ab} = V_{a} - V_{b}$。

![img](/assets/img/posts/notes-digital-ic/3143301-20261130230941040-140413135.png)

- 存在三种工作模式：关断(Cutoff)，线性(linear) 和饱和(Saturation)。
  - 关断模式：$V_{gs} < V_{t}$。
    - 当基底接地时，栅极电压小于阈值电压，NMOS 处于关断状态。
    - 此时基底和源极或者漏极都处于零偏(zero biased)或者反偏(reverse biased)状态，没有电源流动。
    - 相对于开启的晶体管来说，关断的晶体管存在很小的电流，可以近似成零。但是在成百万甚至数十亿的晶体管下，电流将非常大。这样的电流称为**漏电流(leakage current)**。
  - 线性模式：$V_{gs} > V_{t}$，并且 $V_{ds} < V_{gs} - V_{t}$。
    - 栅极电压大于阈值电压。
    - 此时基底靠近栅极的一侧形成多数载流子为自由电子的反相区，称为沟道(channel)，连接源/漏极，形成可以导电的区域。
    - 随着栅极电压的增加，载流子数目和导电能力也会增加。
    - 源极和漏极形成电势差 $v_{ds} = v_{gs} - v_{gd}$。此时 $V_{gd} > V_{t}$。
  - 饱和模式：$V_{gs} > V_{t}$，$V_{ds} > V_{gs} - V{t}$
    - 此时沟道会如图所示**截断(pinched off)**，不会在漏极附近形成反相区。
    - 此时电子仍然会受到正电荷的吸引，注入耗尽区后加速前往漏极。
    - 电流大小 $I_{ds}$ 不再受到漏极控制，只受到栅极控制，后面我们会建模。
- 总结一下如下表所示。

| 工作模式 | $V_{gs}$ | $V_{ds}$ | $V_{gd}$ |
|:---:|:---:|:---:|:---:|
| 关断(cutoff) | $V_{gs} < V_{tn}$ | / | / |
| 线性(linear) | $V_{gs} > V_{tn}$ | $V_{ds} < V_{gs} - V_{tn}$ | $V_{gs} > V_{gd} > V_{tn}$ |
| 饱和(saturation) | $V_{gs} > V_{tn}$ | $V_{ds} > V_{gs} - V_{tn}$ | $V_{gd} < V_{tn}$ |

- 对于 PMOS，情况正好反过来。
  - 沟道多数载流子为空穴——栅极电压需要低于基底电压。也需要通过 $V_{tp}$ 阈限电呀的要求。

| 工作模式 | $V_{gs}$ | $V_{ds}$ | $V_{gd}$ |
|:---:|:---:|:---:|:---:|
| 关断(cutoff) | $V_{gs} > V_{tp}$ | / | / |
| 线性(linear) | $V_{gs} < V_{tp}$ | $V_{ds} > V_{gs} - V_{tp}$ | $V_{gs} < V_{gd} < V_{tp}$ |
| 饱和(saturation) | $V_{gs} < V_{tp}$ | $V_{ds} < V_{gs} - V_{tp}$ | $V_{gd} > V_{tp}$ |

### 其他建模理论

不同的建模方式，需要根据实际工程需要进行权衡。后面还会需要：

- 长沟道理想 IV 模型：单个MOS的理想建模，用于理解晶体管行为
  - 缺乏定量分析价值
  - 忽视短沟道效应
- MOS 电路延迟：电容重放电时间。估算延迟。
  - 晶体管电容模型
  - 源极和漏极与基底形成的**寄生电容**
  - 晶体管互连线的电容
- 电路仿真器 SPICE 仿真模型：BSIM，复杂仿真。
- 进一步简化理想 IV 模型用于估计。

## 长沟道理想 IV 特性

长沟道，理想，一阶 Schokley 模型。

- 模型假设
  - 沟道足够长->源极，漏极之间的潜在电场非常小，足以在 nm 级别设备中忽视。
  - 假设关断晶体管的 $I_{ds} = 0$。

首先我们给出该模型对应的三个工作模式下的模型，再学习其推导过程。

其中：

- $\beta = \mu C_{ox}\dfrac{W}{L}$
  - $\mu$ 为低电场下 nMOS 晶体管中的移动能力(mobility)，单位为 $cm^{2}/V\cdot s$。
  - $C_{ox}$ 为栅极氧化层单位面积的电容。
  - $W, L$ 分别为栅极的宽度和长度。
- $V_{GT} = V_{gs} - V_{t}$。

| 工作模式 | $I_{ds}$ |
|:---:|:---:|
| 关断 | 0 |
| 线性 | $\beta(V_{GT} - V_{ds}/2)V_{ds}$ |
| 饱和 | $\dfrac{\beta}{2}V_{GT}^2$ |

接下来我们来学习推导。

### 观察一：电流大小与载流子数目(电荷量)与载流子的移动能力(源漏极电压差)

整个理想模型都建立在 $Q_{channel}$ 与 $v$ 上。我们可以从这两个部分开始逐步进行推导。

#### 核心一：$Q=CV, C\propto \dfrac{S}{d}$

沟道的电荷量取决于**栅极电容**与**沟道电压**。因此我们在 MOS 的开启状态下有：

$$
\mathcal{Q}_{\text{channel}} = C_{g}(V_{gc} - V_{t})
$$

其中：

- $V_{gc} - V_{t}$ 是沟道电压。
  - 因为我们在超过 $V_{t}$ 后才能将累积区反转成反相区。
- $V_{gc} = V_{gs} - V_{ds} / 2$
  - 采用 1/2 中点估算 $V_{c} = \dfrac{1}{2}(V_{s} + V_{d}) = V_{s} + V_{ds} / 2$。
  - 这样 $V_{gc} = V_{gs} - V_{ds} / 2$。

![img](/assets/img/posts/notes-digital-ic/3143301-20261203165346722-982584853.png)

- $C_{g}$ 是栅极电容。我们利用平行板电容模型来进行建模。我们有：
  - $C_{g} = \varepsilon_{ox}\dfrac{WL}{t_{ox}} = C_{ox}WL$
  - $\varepsilon_{ox}$ 就是下图中间二氧化硅的介电常数。$C_{ox}$ 就是单位面积电容。
  - 同时我们有基础公式：$C = \varepsilon\dfrac{S}{d}$。这样我们很快就能理解栅极电容是怎么计算得来的了。

![img](/assets/img/posts/notes-digital-ic/3143301-20261203165414510-2056151035.png)

整理一下我们可以得到：

$$
Q_{\text{channel}} = C_{ox}WL(V_{gs} - V_{t} - \dfrac{V_{ds}}{2})
$$

#### 核心二：$v = \mu E$, $E = \dfrac{U}{d}$, $I = \dfrac{Q}{t}$

电流的大小也与电子的迁移速度有关。因此我们有：

$$
v = \mu E
$$

对于一个区域内的匀强电场，我们有：

$$
E = \dfrac{U}{d}
$$

- $\mu$ 是载流子的迁移能力(mobility)。在 nMOS 的低电场下约为 $500-700cm^{2}/V\cdot s$.
- $E$ 我们建模为匀强电场。因此有公式：
  - $E_{\text{channel}} = \dfrac{V_{ds}}{L}$。
- 对于 $t$，我们可以假设电子匀速运动：
  - $t = \dfrac{L}{v}$
- 这样我们就能够计算出电流了：

$$
\begin{aligned}
I_{ds} &= \dfrac{Q_{\text{channel}}}{t} \\
&= \dfrac{C_{ox}WL(V_{gs} - V_{t} - \dfrac{V_{ds}}{2})}{\dfrac{L}{\mu \dfrac{V_{ds}}{L}}} \\
&= \mu C_{ox}\dfrac{W}{L}(V_{gs} - V_{t} - \dfrac{V_{ds}}{2})V_{ds} \\
&= \beta(V_{GT} - \dfrac{V_{ds}}{2})V_{ds}
\end{aligned}
$$

我们有两个很重要的参数：

- $\beta = \mu C_{ox}\dfrac{W}{L}$
- $V_{GT} = V_{gs} - V_{t}$，要求 $V_{GT} > 0$

### 观察二：电压足够高的时候

- 当 $V_{ds} > V_{gs} - V_{t}$ 的时候，就会进入饱和状态。
- 截断效应(pinched off): 沟道会在漏极附近截断。
- 因此我们可以直接设饱和电压 $V_{dsat} = V_{ds} = V_{GT}$。这样代入可以得到：

$$
I_{ds} = \dfrac{\beta}{2}V_{GT}^2
$$

- 模型没有考虑在强电场下的 **移动率的下降** 与 **速度饱和**，因此 $I_{ds}$ 过高。

### 总结

| 工作模式 | $V_{gs}$ | $V_{ds}$ | $V_{gd}$ | $I_{ds}$ |
|:---:|:---:|:---:|:---:|:---:|
| 关断(cutoff) | $V_{gs} < V_{tn}$ | / | / | 0 |
| 线性(linear) | $V_{gs} > V_{tn}$ | $V_{ds} < V_{gs} - V_{tn}$ | $V_{gs} > V_{gd} > V_{tn}$ | $\beta(V_{GT} - V_{ds}/2)V_{ds}$ |
| 饱和(saturation) | $V_{gs} > V_{tn}$ | $V_{ds} > V_{gs} - V_{tn}$ | $V_{gd} < V_{tn}$ | $\dfrac{\beta}{2}V_{GT}^2$ |

对于 PMOS 只需要将电流与电压全部反向即可。我们可以看下图：NMOS 的 I-V 曲线在第一象限。PMOS 则在第三象限。

![img](/assets/img/posts/notes-digital-ic/3143301-20261204151317028-1081150801.png)

- 我们可以发现，在 $|V_{gs}|$ 相同的情况下，$|I_{ds}|$ 在饱和状态下， PMOS 要小于 NMOS。
- 这是因为空穴在硅中的移动能力要小于自由电子。
- 因此在相同的尺寸下， PMOS 提供电流的能力要小于 NMOS 晶体管，并且更慢。
- 我们有：$\mu_{n}/\mu_{p} \approx 2\thicksim 3$。估算的时候我们采用 $2$。
  - 这样 $\beta_{n}$ 和 $\beta_{p}$ 也会有所不同。

## CV 特性

- 任意的端与其他端之间都存在电容。
  - 栅极->沟道的电容，中间有氧化层分离。主要影响到晶体管的工作。
  - 源极/漏极->基底的电容，中间有耗尽层分离。影响到电路的性能，是寄生电容。

### 栅极电容

- 影响晶体管工作的主要因素。更高的电容 -> 更多的载流子 -> 更强的 $I_{ds}$。
- 我们前面已经介绍过了：这是栅极与沟道之间形成的电容。
  - 形成平行板电容器，上平面为栅极的道题，下平面为沟道，中间的介质是硅氧化物。

$$
C_{g} = \varepsilon_{ox}\dfrac{WL}{t_{ox}} = C_{ox}WL = C_{\text{permicron}}W
$$

- 晶体管制造工艺中采用**最小制造长度**，这样能够实现 **最高的速度** 与 **最低的动态能耗**。因此我们定义了 $C_{\text{permicron}} = C_{ox}L$。
- $C_{permicron} \approx 1\thicksim 2 \text{fF/} \mu \text{m}$，较小的一般为先进工艺(90nm，65nm 工艺节点)

### 源/漏极电容

- 并非主要的影响因素，但是也会影响电路性能。称为“寄生电容”(parasitic capacitors)。
- 主要是源极/漏极与基底形成 **扩散电容(diffusion capacitance)**。我们记为 $C_{sb}$ 和 $C_{db}$
  - 耗尽区作为绝缘层，形成了p与n区域的电容。
  - 电容的大小取决于源极/漏极扩散区域的面积和周长，参杂水平，以及电压。
  - 扩散区存在**高电阻，高电容**的情况，因此在布局中尽可能地小。
- 扩散区电容主要有以下的三种形式：

![img](/assets/img/posts/notes-digital-ic/3143301-20261206192902787-922068796.png)

- (a): 独立类型；(b) 共享类型；(c) 合并类型
- (a)/(b) 类型与 $C_{g}$ 类似，(c) 偏小。与工艺相关，需要查表。
- 估算：有接触点的 $C_{sb}, C_{db}$ 大小与 $C_{g}$ 类似：$1\thicksim 2 \text{fF/} \mu \text{m}$
  - 没有接触点的电容将略小一些。

### (Optional) 详细的MOS栅极电容模型

这里主要讨论的是 $C_{g}$ 栅极电容模型。

$$
C_{g}
\begin{cases}
C_{gc}
\begin{cases}
C_{gb}  \\
C_{gs}  \\
C_{gd}
\end{cases}
\\
C_{gol}
\end{cases}
$$

#### 两种分类：本征电容(Intrinsic)与重叠电容(Overlap)

- $C_{g}$: 栅极电容
- $C_{gc}$: 栅极到沟道的电容，也就是本征电容，也存在与基底，源极与漏极的电容 $C_{gb}, C_{gs}, C_{gd}$。
- $C_{gol}$: 栅极与源极、漏极重叠部分的电容，也就是重叠电容

#### 本征电容的相关讨论

- 对于栅极与沟道的相关电容，前面已经介绍过：

$$
C_{gc} = \varepsilon_{ox}\dfrac{WL}{t_{ox}}= C_{ox}WL = C_{permicron}W = C_{0}
$$

- 然而，上述的建模过于简化。采用平行板模型时，我们需要注意到：下层的平行板其实是会随着**栅极/源极/漏极电压**变化的。因此我们按照工作状态进行讨论，得到下表：

| 参数 | 关断 | 线性 | 饱和 |
|:---:|:---:|:---:|:----:|
| $C_{gb}$ | $\leqslant C_{0}$ | 0 | 0 |
| $C_{gs}$ | 0 | $\dfrac{1}{2}C_{0}$ | $\dfrac{2}{3}C_{0}$ |
| $C_{gd}$ | 0 | $\dfrac{1}{2}C_{0}$ | 0 |
| $C_{gc} = C_{gs} + C_{gd} + C_{gb}$ | $C_{0}$ | $C_{0}$ | $\dfrac{2}{3}C_{0}$ |

- 首先是关断区。晶体管存在三种情况：
  - $V_{gs} < 0$，此时是累积模式(accumulation)。此时栅极带负电，基底中的空穴被吸引到了二氧化硅层下，因此此时形成电容的是 $C_{gb} = C_{0}$。
  - 随着 $0 < V_{gs} < V_{t}$ 逐渐增大，对空穴的吸引力越来越小，逐渐进入耗尽(deplete)状态。此时耗尽区+氧化层导致平行板之间的间隔增大。由于 $C\propto \dfrac{S}{d}$，因此 $C_{gb}$ 逐渐减小。
  - 最终 $V_{gs} > V_{t}$ 形成沟道连接源极与漏极，$C_{gb}$ 不再存在电容，进入线性区域。
  - 具体变化曲线类似下图所示。

![img](/assets/img/posts/notes-digital-ic/3143301-20261207092749973-1767878413.png)

- 接着进入线性区。
  - $V_{gs} > V_{t}$，沟道反转并且形成一个新的具有良好导电性能的下平板，连接源/漏极，$C_{gb}$ 不存在电容。
  - $V_{ds}$ 较小的时候，电荷均匀地分布在源极与漏极附近，因此有 $C_{gs} = C_{gd} = C_{0}/2$。
  - 然而，随着 $V_{ds}$ 的不断增加，漏极的反相效果降低，电荷减少，因此 $V_{gd}$ 逐渐下降到 $0$。
- 最后是饱和区。
  - $V_{ds} > V_{dsat} = V_{gs} - V_{t}$ 的时候，晶体管饱和，沟道截断导致 $C_{gs} = 2/3 C_{0}$。

![img](/assets/img/posts/notes-digital-ic/3143301-20261207093551051-1589111284.png)

#### 重叠电容的相关讨论

- 在真实设备中，栅极与源极、漏极之间都有所重叠。
- 并且，存在栅极与源极、漏极的 “边缘场(fringing fields)” 效应。
- 对应的电容与晶体管的宽度有关。

![img](/assets/img/posts/notes-digital-ic/3143301-20261207101515993-71578301.png)

$$
C_{gsol\text{(overlap)}} = C_{gsol}W
$$

$$
C_{gdol\text{(overlap)}} = C_{gdol}W
$$

- $C_{gol} = C_{gsol} = C_{gdol} = 0.2-0.4 \text{fF/} \mu \text{m}$。

> $C_{g}, C_{sb}, C_{db} = 1-2\text{fF/} \mu \text{m}$。

#### 其他的电容模型

- 上述都将电容视为仅受到栅极影响的单端电容，但实际上源极与漏极形成了第二个端口，在不同的开关状态下会影响不同的 $C_{g}$，例如[Bailey98]。
- 除此之外还有基于充放电的模型[Cheng99]。
- 以及从仿真中提取的有效电容[Nose00b]。这里就不赘述了。

#### 当前模型的总结

| 参数 | 关断 | 线性 | 饱和 |
|:---:|:---:|:---:|:----:|
| $C_{gb}$ | $\leqslant C_{0}$ | 0 | 0 |
| $C_{gs}$ | 0 | $\dfrac{1}{2}C_{0}$ | $\dfrac{2}{3}C_{0}$ |
| $C_{gd}$ | 0 | $\dfrac{1}{2}C_{0}$ | 0 |
| $C_{gc} = C_{gs} + C_{gd} + C_{gb}$ | $C_{0}$ | $C_{0}$ | $\dfrac{2}{3}C_{0}$ |

$$
C_{g} = \underbrace{C_{gs} + C_{gd} + C_{gb}}_{\text{intrinsic}} + \underbrace{C_{gdol} + C_{gsol}}_{\text{overlap}}
$$

$$
C_{gsol} = C_{gdol} = C_{gol}W
$$

$$
C_{0} = C_{permicron}W\quad C_{permicron} = 1-2\text{fF/} \mu \text{m}
$$

$$
C_{gol} = C_{gsol} = C_{gdol} = 0.2-0.4 \text{fF/} \mu \text{m}\quad C_{g}, C_{sb}, C_{db} = 1-2\text{fF/} \mu \text{m}
$$

### (Optional) 详细的 MOS 扩散电容模型

这里主要讨论的是扩散区电容模型 $C_{sb}$ 和 $C_{db}$。

#### 源极、漏极与基底之间的电容 $C_{sb}, C_{db}$ 建模

我们建模几何模型如下所示：

![img](/assets/img/posts/notes-digital-ic/3143301-20261207101434688-943539390.png)

$$
C_{sb} = AS \times C_{jbs} + PS \times C_{jbssw}
$$

- $AS$: 面积，我们有 $AS = WD$。
- $PS$: 周长。我们有 $PS = 2(W + D)$。
  - 有一条边 $W$ 与沟道相邻。
- $C_{jbs}$: 基底与源极底部形成的电容，与面积有关。单位是“电容/面积”。
- $C_{jbssw}$: 基底与源极侧壁形成的电容，与长度有关。单位是“电容/长度”。

接着我们需要了解衬底电容 $C_{jbs}$ 与侧壁电容 $C_{jbssw}$，因为他们并不是简单的线性模型。

$$
C_{jbs} = C_{J}\left(1+\dfrac{V_{sb}}{\varPsi_{0}}\right)^{-M_{J}}
$$

- $C_{J}$: 零偏置下的结电容，与工艺高度相关。
- $M_{J}$: 结梯度系数(Junction grading coefficient), 一般在 0.5~0.33 之间，取决于扩散区结中参杂子分布的突变情况。
- $\varPsi_{0}$ 是内置电势(built-in potential)，取决于参杂层级。

$$
\varPsi_{0} = v_{T}\ln{\dfrac{N_{A}N_{D}}{n_{i}^{2}}}
$$

- $v_{T}$: 热动力学中的<a id="热电压">热电压</a>; (Thermal voltage from thermodynamics)。可以从 $v_{T}=\dfrac{kT}{q}$ 得到。
  - 其中 $k = 1.380\times 10^{-23}J/K$ 是玻尔兹曼常数，
  - $T$ 是绝对温度(室温为 300K)，
  - $q = 1.602\times 10^{-19} C$ 是电子的电荷量。
  - $N_{A}, N_{D}$ 是基底和源扩散区的参杂子数量。
  - $n_{i}$ 是本征载流子浓度，在未参杂的硅中，300K 室温下一般为 $1.45\times 10^{10}cm^{-3}$。

最后是边缘墙效应，公式类似但是更换了一些参数。

$$
C_{jbssw} = C_{JSW}\left(1+\dfrac{V_{sb}}{\varPsi_{SW}}\right)^{-M_{JSW}}
$$

> 在 350nm 以下的工业节点采用了 STI 技术(浅沟槽隔离, Shallow Trench Isolation)，将晶体管用 SiO2 进行隔离后，与非导电沟槽的侧壁电容将减小，而与沟道之间的侧壁电容将变得更加显著。
>
> ![img](/assets/img/posts/notes-digital-ic/3143301-20261207110809426-1599139961.png)
>

$$
C_{jbsswg} = C_{JSW}\left(1+\dfrac{V_{sb}}{\varPsi_{SWG}}\right)^{-M_{JSWG}}
$$

- 在开关节点上，扩散区域需要**尽可能地小**，因为扩散电阻与电容都很大。

### CV 特性总结

我们探索了晶体管的电容特性，主要包括：

- 栅极电容：包括本征电容与重叠电容。

| 参数 | 关断 | 线性 | 饱和 |
|:---:|:---:|:---:|:----:|
| $C_{gb}$ | $\leqslant C_{0}$ | 0 | 0 |
| $C_{gs}$ | 0 | $\dfrac{1}{2}C_{0}$ | $\dfrac{2}{3}C_{0}$ |
| $C_{gd}$ | 0 | $\dfrac{1}{2}C_{0}$ | 0 |
| $C_{gc} = C_{gs} + C_{gd} + C_{gb}$ | $C_{0}$ | $C_{0}$ | $\dfrac{2}{3}C_{0}$ |

$$
C_{g} = \underbrace{C_{gs} + C_{gd} + C_{gb}}_{\text{intrinsic}} + \underbrace{C_{gdol} + C_{gsol}}_{\text{overlap}}
$$

$$
C_{gsol} = C_{gdol} = C_{gol}W
$$

$$
C_{0} = C_{permicron}W\quad C_{permicron} = 1-2\text{fF/} \mu \text{m}
$$

$$
C_{gol} = C_{gsol} = C_{gdol} = 0.2-0.4 \text{fF/} \mu \text{m}\quad C_{g}, C_{sb}, C_{db} = 1-2\text{fF/} \mu \text{m}
$$

- 扩散电容：源极/漏极与基底之间的电容。分为衬底电容（与面积有关）和侧壁电容（与周长有关）。扩散区与沟道之间的侧壁电容相对于其余侧壁电容中较为显著。

![img](/assets/img/posts/notes-digital-ic/3143301-20261207111508216-1207238288.png)

## 非理想 IV 特性

[理想的IV模型](#长沟道理想-iv-特性)中忽视了很多短沟道(小于 $1\mu m$)的重要效应。主要有：

- **饱和电流** 实际增长速度并不随着 $V_{gs}$ 平方增长：**速度饱和** 与 **移动能力下降** 效应。
  - **速度饱和(Velocity Saturation)**：潜在电场强度 ($E_{lat} = \dfrac{V_{ds}}{L}$) 很高的时候，载流子速度不会随着电场强度的增加而线性增加。
  - **移动能力下降(Mobility Degradation)**：垂直电场强度 ($\dfrac{V_{gs}}{t_{ox}}$) 很高的时候，载流子倾向于向氧化层散射，降低其移动能力。
- **饱和电流** 会随着 $V_{ds}$ 的增长而进一步增长：**通道长度调变效应**。
  - **通道长度调变效应(Channel Length Modulation)**: 更高的 $V_{ds}$ 会增加漏极附近耗尽区的大小，更有效地降低沟道的长度。

![img](/assets/img/posts/notes-digital-ic/3143301-20261207191034773-1382396966.png)

- **阈值电压** 的变化：阈值电压会受到晶体管内其他场的影响。
  - **基底效应(body effect)**：$V_{sb}\uparrow,V_{t}\uparrow$。
  - **漏致势垒降低效应(drain-induced barrier lowering)**：$V_{d}\uparrow,V_{t}\downarrow$。
  - **短沟道效应(short barrier lowering)**：$L\uparrow,V_{t}\uparrow$。
- 关断状态下晶体管中的 **漏电流**。
  - **亚阈值导通(subthreshold conduction)**：$V_{gs} < V_{t}$ 的时候，电流指数级别下降，而不是变为 0.
  - **栅极漏电流(gate leakage current)**：栅极氧化层很薄，电子隧穿过栅极形成。
  - **结漏电流(junction leakage)**：源极和漏极是反偏二极管，出现结漏电流流入基底或者阱。
- **温度** 上升，降低 **移动能力** 与 **阈值电压**。
  - ON 晶体管：移动能力效应主导 -> 高温降低 $I_{ds}$。
  - OFF 晶体管：阈值效应主导 -> 高温升高了漏电流。
  - 总结：高温导致MOS性能下降。

- 为什么要了解非理想模型？
  - 预测他们对电路行为的影响；
  - 预测设备随着工艺迭代的变化。

### 非理想 IV 特性对 $I_{ds}$ 饱和电流的影响

- 移动能力下降与速度饱和：降低 $I_{ds}$ 在线性区的增长速度 -> 修正线性区平方律；
- 沟道长度调制：让 $I_{ds}$ 在饱和区随着 $V_{ds}$ 电压上升而缓慢上升 -> 修正饱和区；

### 移动能力下降与速度饱和

- 潜在电场 $V_{ds}$ 提高到一定程度后，将不再继续加速->**速度饱和**。
- 纵向电场 $V{gs}$ 提高到一定程度后，电子将更容易与氧化层碰撞/从硅晶格上散射->**移动能力下降**.

#### 移动能力 $\mu\to\mu_{\text{eff}}$

- 对于 NMOS 和 PMOS，我们可以改写移动能力 $\mu$ 为 $\mu_{\text{eff}-n}$ 与 $\mu_{\text{eff}-p}$ 如下：

$$
\mu_{\text{eff}-n}=\dfrac{540\dfrac{\text{cm}^{2}}{\text{V}\cdot \text{s}}}{1 + \left(\dfrac{V_{gs} + V_{t}}{0.54\dfrac{\text{V}}{\text{nm}}t_{\text{ox}}}\right)^{1.85}}\quad\quad
\mu_{\text{eff}-p}=\dfrac{185\dfrac{\text{cm}^{2}}{\text{V}\cdot \text{s}}}{1 + \dfrac{\left|V_{gs} + 1.5 V_{t}\right|}{0.338\dfrac{\text{V}}{\text{nm}}t_{\text{ox}}}}
$$

#### 速度饱和：$v$ 的变化

- 在低电场下，速度随着电场强度接近线性增加。
- 到达饱和点 $E_{c}$ 后，在 $v_{sat}$ 持平。对电子(NMOS)来说，$v_{sat} \approx 10^7\text{cm/s}$，对于空穴(PMOS)有 $v_{sat} \approx 8\times 10^{6}\text{cm/s}$.

$$
v = \begin{cases}
\dfrac{\mu_{\text{eff}}E}{1 + \dfrac{E}{E_{c}}}~ &E < E_{c}  \\
v_{sat}~ &E\geqslant E_{c}
\end{cases}
$$

- 利用连续性反解得到临界电场 $E_{c}$，再根据匀强电场模型得到源漏极之间的临界电压 $V_{c}$.

$$
\begin{aligned}
E_{c} &= \dfrac{2v_{\text{sat}}}{\mu_{\text{eff}}} \\
V_{c} &= E_{c}L  \\
E &\propto V_{ds}
\end{aligned}
$$

#### 综合考虑上述因素写出修正后的 $I_{ds}$

- 首先，我们根据 $v$ 的模型代入迁移率关系式 $v = \mu E$ 中可以得到新的 $\mu'$：

$$
\begin{aligned}
\mu' &= \dfrac{v}{E} = \dfrac{\mu_{\text{eff}}}{1 + \dfrac{E / L}{E_{c} / L}} = \dfrac{\mu_{\text{eff}}}{1 + \dfrac{V_{ds}}{V_{c}}}
\end{aligned}
$$

将新的 $\mu'$ 代入到理想 IV 模型线性区中得到：

$$
I_{ds} = \dfrac{\mu_{\text{eff}}}{1 + \dfrac{V_{ds}}{V_{c}}}C_{\text{ox}}\dfrac{W}{L}(V_{GT}-\dfrac{V_{ds}}{2})V_{ds},\quad V_{ds} < V_{dsat}
$$

- 接着，我们代入 $V_{dsat}$。$V_{dsat}$ 代表的是 **载流子在漏极附近达到饱和速度** 的电压。这样我们可以 **只考虑漏极附近的情况**。利用 $Q = CV$ 和 $I = Q/t$ 可以得到：

沟道内的总体电荷量：

$$
Q = C_{ox}WL(V_{GT} - V_{dsat})
$$

计算得到电流：

$$
I = \dfrac{Q}{t} = \dfrac{Qv_{sat}}{L}
$$

整理一下得到：

$$
I_{ds} = C_{ox}W(V_{GT} - V_{dsat})v_{sat},\quad V_{ds} > V_{dsat}
$$

> 注意上面只能用于记忆，并不是严格的推导。严格的推导需要积分，请自行阅读[Sodini'84](https://sci-hub.jp/10.1109/t-ed.1984.21721)。
>

<details>
<summary>大致的推导可以点击展开</summary>

在 $x$ 处我们有速度和电流：

$$
v(x) = \dfrac{\mu_{\text{eff}}E(x)}{1 + \dfrac{E(x)}{E_{c}}}
$$

$$
\begin{aligned}
I(x) = C_{ox}W(V_{GT} - V(x))v(x)
\end{aligned}
$$

这样整理一下，注意到沟道内可以建模成串联电路，因此电流恒定。

$$
\begin{aligned}
&E(x) = \dfrac{I_{ds}}{\mu_{\text{eff}}WC_{ox}(V_{GT} - V(x))-\dfrac{I_{ds}}{E_c}} = \dfrac{d(V(x))}{dx}  \\
&\Rightarrow I_{ds}dx = -\mu_{\text{eff}}WC_{ox}V(x)d(V(x))+\mu_{\text{eff}}WC_{ox}V_{GT}d(V(x)) - \dfrac{I_{ds}}{E_{c}}d(V(x))
\end{aligned}
$$

两边积分，则有 $x: 0\to L$, $V(x): 0\to V_{ds}$，再整理一下可以得到：

$$
\begin{aligned}
\int_{0}^{L}I_{ds}dx &= \int_{0}^{V_{ds}}-\mu_{\text{eff}}WC_{ox}V(x)d(V(x))+\mu_{\text{eff}}WC_{ox}V_{GT}d(V(x)) - \dfrac{I_{ds}}{E_{c}}d(V(x))  \\
I_{ds}L &= -\dfrac{1}{2}\mu_{\text{eff}}WC_{ox}V_{ds}^2 + \mu_{\text{eff}}WC_{ox}V_{GT}V_{ds} - \dfrac{I_{ds}V_{ds}L}{V_{c}}\\
I_{ds} &= \dfrac{\mu_{\text{eff}}}{1 + \dfrac{V_{ds}}{V_{c}}}C_{\text{ox}}\dfrac{W}{L}(V_{GT}-\dfrac{V_{ds}}{2})V_{ds}
\end{aligned}
$$

在饱和状态下我们只关注漏极附近的电流，我们有：

$$
I_{ds} = C_{ox}W(V_{GT} - V_{dsat})v_{sat}
$$

同样也是利用连续性可以得到对应的 $V_{dsat}$:

$$
V_{dsat} = \dfrac{V_{GT}V_{c}}{V_{GT} + V_{c}}
$$

</details>

#### 总结修正后的电流

$$
I_{ds} = \begin{cases}
\dfrac{\mu_{\text{eff}}}{1 + \dfrac{V_{ds}}{V_{c}}}C_{\text{ox}}\dfrac{W}{L}(V_{GT}-\dfrac{V_{ds}}{2})V_{ds} ~ & V_{ds} < V_{dsat} ~ & \text{Linear}  \\
C_{ox}W(V_{GT} - V_{dsat})v_{sat} ~ & V_{ds} > V_{dsat} ~ & \text{Saturation}
\end{cases}
$$

- 一些要点：
  - $\mu_{\text{eff}}$ 会随着 $V_{gs}\uparrow$，散射作用增强而降低。
  - 同时 $V_{ds}$ 在线性区时逐渐降低移动能力的线性增长能力。
  - 高电场下达到与载流子最大速度相关的饱和电流。

#### 饱和电压 $V_{dsat}$

利用方程的连续性来得到 $V_{dsat}$，我们有：

$$
V_{dsat} = \dfrac{V_{GT}V_{c}}{V_{GT} + V_{c}}
$$

这样我们可以代入 $V_{dsat}$ 进入到饱和电流中可以得到:

$$
I_{\text{dsat}} = WC_{\text{ox}}v_{\text{sat}}\dfrac{V_{GT}^2}{V_{GT} + V_{c}}\quad V_{ds} > V_{dsat}
$$

- 临界电压 $V_{c} >> V_{GT}$ 的时候 -> $I_{dsat}\propto V_{GT}^2$，也就是长沟道情况。
- 当临界电压 $V_{c} << V_{GT}$ 的时候，我们就可以进一步近似：

$$
I_{\text{dsat}} = WC_{\text{ox}}v_{\text{sat}}V_{GT}\quad V_{ds} > V_{dsat}
$$

#### $\alpha$ 指数规律($\alpha$-power law)

- $\alpha$ 被称为是“速度饱和指数”。
- $\alpha$ 取决于 I-V 曲线拟合得到的结果。
  - 长沟道/低 $V_{DD}$ 情况下，$I_{dsat}\propto V_{GT}^2\to \alpha = 2$。
  - 速度接近饱和的时候 -> $V_{gs}$ 增大效果有限 -> $\alpha\downarrow$。
  - 速度饱和时 -> $\alpha = 1$。
  - 在简化模型中，线性区可以采用直线 -> $\alpha = 1$。
- 整体公式建模如下：

$$
\begin{aligned}
I_{ds} = \begin{cases}
0~ &V_{gs} < V_{t} ~ &\text{Cutoff} \\
I_{dsat}\dfrac{V_{ds}}{V_{dsat}}~ &V_{ds}<V_{dsat}~ &\text{Linear}  \\
I_{dsat}~ &V_{ds} > V_{dsat}~&\text{Saturation}
\end{cases} \\
I_{dsat} = P_{c}\dfrac{\beta}{2}V_{GT}^{\alpha}\quad V_{dsat} = P_{v}V_{GT}^{\frac{\alpha}{2}}
\end{aligned}
$$

- 三个参数 $\alpha$, $\beta P_{c}$, $P_{v}$ 都是经验参数。
- 空穴的移动能力更低 -> 在更高的电场下才会饱和 -> $\alpha$ 在 PMOS 上的值高于 NMOS。
- 进一步简化：在饱和区，$I_{ds}$ 线性增长。因从可以简化，$V_{t}^{*}$ 为 x 的截距。

$$
I_{ds} = k(V_{gs} - V_{t}^{*})
$$

#### 总结：移动能力下降+速度饱和，以及 $\alpha$ 指数定律

| 工作区域 | 理想IV模型 | $\mu_{\text{eff}}$, $v_{dsat}$ 修正模型 | $\alpha$ 定律 |
|:------:|:------:|:------:|:------:|
| 关断 | 0 | 0 | 0 |
| 线性区 | $\mu C_{ox}\dfrac{W}{L}(V_{GT} - V_{ds}/2) V_{ds}$ | $\dfrac{\mu_{\text{eff}}}{1 + \dfrac{V_{ds}}{V_{c}}}C_{ox}\dfrac{W}{L}(V_{GT} - V_{ds}/2)V_{ds}$ | $I_{dsat}\dfrac{V_{ds}}{V_{dsat}}$ |
| 饱和区 | $\dfrac{1}{2}\mu C_{ox}\dfrac{W}{L}V_{GT}^{2}$ | <br>$C_{ox}W(V_{GT} - V_{dsat})v_{sat}$</br><br>$WC_{\text{ox}}v_{\text{sat}}\dfrac{V_{GT}^2}{V_{GT} + V_{c}}$</br> | $I_{dsat}$ |
| P.S. | I-V 平方律 | $V_{dsat}$ 根据连续性解出 | <br>$I_{dsat} = P_{c}\dfrac{\beta}{2}V_{GT}^{\alpha}\quad V_{dsat} = P_{v}V_{GT}^{\frac{\alpha}{2}}$</br><br>长沟道非饱和： $\alpha = 2$；$v\uparrow, \alpha\downarrow$，饱和时为 $\alpha = 1$</br> |

### 通道长度调变效应

- 理想状态下的 $I_{ds}$ 独立于 $V_{ds}$，这样晶体管看起来就像是一个理想的电流源。
- 但是实际情况下，在电压 $V_{db}$ 足够高的时候，会在漏区形成一个耗尽区，降低沟道的长度。

![img](/assets/img/posts/notes-digital-ic/2.png)

- 这样，$V_{ds}\uparrow,~L\downarrow$
- 同时 $L\downarrow,~I_{ds}\uparrow$

这样我们在饱和区就有修正公式：

$$
I_{ds} = \dfrac{\beta}{2}V_{GT}^{2}(1 + \dfrac{V_{ds}}{V_{A}})
$$

- $V_{A}$: 早期电压(early voltage)。
- $V_{A}\propto L$。随着沟道长度越短，其调变效应就更加明显。
- 这样，即使在饱和区内增大 $V_{ds}$，晶体管的饱和电流也会微弱地增大。

### 阈值电压效应

- 基底效应(Body Effect): $V_{sb}\uparrow, V_{t}\uparrow$。
  - $V_{s}\uparrow, V_{t}\uparrow$
  - $V_{b}\uparrow, V_{t}\downarrow$
- 漏致势垒降低效应(Drain-Induced Barrier Lowering): $V_{d}\uparrow, V_{t}\downarrow$。
- 短沟道效应(Short Channel effect): $L\uparrow, V_{t}\uparrow$。

#### 基底效应(Body Effect)

- 更高的 $V_{sb}$ 会增加需要形成反相区沟道所需要的电荷量——增加了 **$V_{t}$** 阈值电压。
  - $V_{sb}\uparrow,~V_{t}\uparrow$。

$$
V_{t} = V_{t0}+\gamma\left(\sqrt{\phi_{s} + V_{sb}} - \sqrt{\phi_{s}}\right)
$$

- $V_{t0}$: 源极电位和基底电位相同时的阈限电压
- $\phi_{s}$ 是阈值时的表面电势
- $\gamma=0.4\sim 1 V^{1/2}$ 是基底效应参数。

基底效应会进一步**降低传输晶体管在传输弱值**时的表现。因此我们有时候需要**给基底一些偏置电压**来改变阈值电压，实现**性能与亚阈值漏电流**的权衡。

> 回顾：nMOS 传递 0，pMOS 传递 1 为强传递。反之为弱传递。

- $\phi_{s}$，$\gamma$ 指标都取决于沟道的参杂水平 $N_{A}$。因此我们有：

$$
\phi_{s} = 2v_{T}\ln{\dfrac{N_{A}}{n_{i}}}
$$

- 这里的 $v_{T}$ 是[热电压](#热电压)。参考前文，也可以对比一下内置电势(built-in potential)和此处的表面电势(surface potential)。公式长得很像。

$$
\gamma = \dfrac{t_{ox}}{\varepsilon_{ox}}\sqrt{2q\varepsilon_{\text{silicon}}N_{A}} = \dfrac{\sqrt{2q\varepsilon_{\text{silicon}}N_{A}}}{C_{ox}}
$$

在很小的 $V_{sb}$ 情况下，我们可以线性化近似方程。这里近似的方法是：

$$
\lim_{x\to 0} \sqrt{a+x} - \sqrt{a} = \lim_{x\to 0}\dfrac{x}{\sqrt{a + x} + \sqrt{a}} = \dfrac{x}{2\sqrt{a}}
$$

这样就有：

$$
\begin{aligned}
V_{t} = V_{t0} + k_{\gamma}V_{sb} \\
k_{\gamma} = \dfrac{\gamma}{2\sqrt{\phi_{s}}}
\end{aligned}
$$

#### 漏致势垒降低效应(Drain-Induced Barrier Lowering, DIBL)

- $V_{ds}\uparrow,~V_{t}\downarrow$。
- 在短沟道晶体管中，DIBL将更加显著。

$$
V_{t} = V_{t0}-\eta V_{ds}
$$

- $\eta$ 是 DIBL 参数，一般在 $100mV/V$。
- 这样，和**[沟道长度调变效应](#通道长度调变效应)**一样，DIBL 会导致饱和电流 $I_{ds}$ 随着 $V_{ds}$ 的增长而增长。
- 这甚至对 $V_{A}$ [早期电压](#通道长度调变效应)造成影响，但是在数字电路中并不显著，主要影响模拟电路的设计。
- 我们主要关注的是DIBL在高 $V_{ds}$ 增加了**亚阈值漏电流**。

#### 短沟道效应

- $L\uparrow, ~V_{t}\uparrow$。
- 在短沟道条件下，源极和漏极的**耗尽区**延伸到了沟道的主要部分，因此称作短沟道效应(short channel effect)或者 $V_{t}$ rolloff.
- 一些工艺的“逆”短沟道效应会导致 $V_{t}$ 随着长度增加而下降。一般这些工艺会在源极和漏极附近的基底重度参杂(NMOS 则为 p+, PMOS 则为 n+)，目的是为了降低 DIBL。
- 还有一个**窄沟道效应**，但是并不显著，因为最小宽度已经大于最短长度了。

### 漏电流

- 晶体管在**关断条件**下，也会出现**漏电流**。有如下的机制：
  - 在**源极和漏极**之间的**亚阈值传导**，亚阈值导电是由载流子热发射(thermal emission)越过由阈值设定的势垒(potential barrier)所引起的。
  - **栅极到基极**的**栅极漏电流**，主要是由于栅极与基极之间的绝缘层太薄导致的量子隧穿效应造成的。
  - **源极到基极**和**漏极到基极**的**结漏电流**。主要是由电流流经源极，漏极与基极之间形成的 PN 结形成的。

随着工艺制程的不断缩小，阈值电压的上升和氧化层的变薄导致了**亚阈值传导**与**栅极漏电流**效应不断显著。

#### 亚阈值漏电流

![img](/assets/img/posts/notes-digital-ic/20261221-1.png)

- 关断区域下，源极与漏极之间的亚阈值传导漏电流的一个 IV 特性曲线如上所示。
- 亚阈值传导漏电流主要受到 $V_{gs}$ 和 $V_{ds}$ 的共同影响。
  - $V_{gs}$ 造成的影响：
    - 在 $V_{gs} < V_{t}$ 的情况下，电流将会指数级别降低。
    - 同时，在 $V_{gs} < V_{t}$ 的**弱反相区**内，对数坐标下的曲线具有**线性性**。
    - $V_{gs}$ 反向后继续降低，会因为栅诱导源极漏电(GIDL, Gate Induced Drain leakage) 导致 $I_{ds}$ 上升。
  - $V_{ds}$ 造成的影响：
    - DIBL 会导致 $I_{ds}$ 曲线的整体上升。
    - 更高的 $V_{ds}$ 在 $V_{gs}$ 反向的情况下，根据 GIDL 抬升 $I_{ds}$ 的下限。
- 亚阈值漏电流可以由下面的公式表示：

$$
\begin{aligned}
I_{ds} &= I_{ds0}\exp{\left(\dfrac{V_{gs} - V_{t0} + \eta V_{ds} - k_{\gamma}V_{sb}}{nv_{T}}\right)}\left(1 - \exp{\dfrac{-V_{ds}}{v_{T}}}\right) \\
I_{ds0} &= \beta v_{T}^{2}e^{1.8}
\end{aligned}
$$

- $I_{ds0}$ 取决于工艺和器件的几何参数，一般是通过仿真得到的。这个公式是一个经验公式。
- $\eta$ 依赖工艺，受到耗尽区特性的影响。一般为 1.3-1.7. 这一项也体现了 **DIBL 效应** 对阈值电压的影响。
- 同样，$k_{\gamma}V_{sb}$ 也体现了**基底效应**的影响。

亚阈值传导的一些用途与影响：
- 亚阈值传导效应在低功耗电路中经常使用。
- 影响动态电路和DRAM，也就是依赖电容上电荷存储的设备。
- 亚阈值传导会导致电容放电，除非周期性地刷新/涓流电流可以抵抗漏电流。
- 亚阈值传导也在空闲电路中导致能量耗散。在阈值电压 $V_{t}$ 下降或者温度上升(影响 $v_{T}$ [热电压](#热电压))时，亚阈值漏电流指数级别增长。

TBD...
