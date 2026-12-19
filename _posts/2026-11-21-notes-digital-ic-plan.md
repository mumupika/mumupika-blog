---
title: "CMOS VLSI Design (Weste & Harris, 4e) 学习计划"
date: 2026-11-21 09:59:35 +0800
categories: ["Notes", "Digital-IC"]
math: true
published: true
media_subpath: /assets/img/posts/notes-digital-ic
---

> 配套材料：教材 PDF + [官网讲义](https://pages.hmc.edu/harris/cmosvlsi/4e/lect/index.html) + [四个 Cadence Lab](https://pages.hmc.edu/harris/cmosvlsi/4e/labs.html)
> 制定日期：2026-11-21　｜　总周期：16 周，每周约 10 h

---

## 0. 使用说明

- **页码换算**：本 PDF 共 867 页，`PDF 页 = 书页 + 27`（书 p.1 = PDF 第 28 页）。下表两个页码都给。
- **★ 标记**：主干任务，不可砍。无标记项在时间紧张时可直接跳过。
- **讲义编号**：官网共 25 讲，**编号从 12 直接跳到 14，没有第 13 讲**，不是漏下载。
- **完成标准**：每周的「验收产出」必须做出来才算过，只读书不算。

---

## 1. 书 ↔ 讲义 对照表

| 章 | 书页 | PDF 页 | 对应讲义 | 建议深度 |
|---|---|---|---|---|
| 1 Introduction | 1–59 | 28–86 | 0、1、2 | 已读前半，需补 1.7–1.12 |
| 2 MOS Transistor Theory | 61–97 | 88–124 | 3、4 | 精读 2.2–2.4 的**结论**，跳过物理推导 |
| 3 CMOS Processing | 99–140 | 126–167 | 1（版图部分）、3 | 精读 3.3 设计规则、3.5 DRC/LVS |
| 4 **Delay** | 141–179 | 168–206 | 5、6 **Logical Effort** | ★ 全章精读，4.4–4.5 要能默推 |
| 5 Power | 181–210 | 208–237 | 7 | 精读 5.2–5.5 |
| 6 Interconnect | 211–240 | 238–267 | 14 | 精读 6.2–6.5 |
| 7 Robustness | 241–286 | 268–313 | 15、16 | 选读 7.2–7.4 |
| 8 Circuit Simulation | 287–326 | 314–353 | 8 | 边做 lab 边读 |
| 9 **Combinational** | 327–373 | 354–400 | 9、10 | ★ 精读 9.1–9.3 |
| 10 **Sequential** | 375–427 | 402–454 | 11 | ★ 精读 10.1–10.4 |
| 11 Datapath | 429–496 | 456–523 | 17、18 | 11.2 加法器精读 |
| 12 Array | 497–548 | 524–575 | 19、20 | 12.2 SRAM 精读 |
| 13 Special-Purpose | 549–614 | 576–641 | 21、22、23 | 13.4 时钟系统精读 |
| 14 Methodology | 615–658 | 642–685 | 24 | 速读 14.3–14.4（配合 Lab3） |
| 15 Test | 659–698 | 686–725 | 12 | 精读 15.5–15.7 |
| A HDL | 699–784 | 726–811 | — | 工具书，写 Verilog 时查 |

---

## 2. Lab ↔ 章节 对照表

| Lab | 页 | 步骤 | 依赖章节 | 真正练到的东西 |
|---|---|---|---|---|
| **Lab 1** Cell Design & Verification | 20 | I–III 环境与库 | 1.5、3.3 | CAD 流程、0.6 µm 工艺、λ 规则 |
| | | IV 画 nand2 原理图 | 1.4、2.2 | 晶体管级网表 |
| | | V–VI 仿真 | 4、8 | 测试向量、波形判读 |
| | | VII–IX Symbol / NOT / 层次化 | 1.6 | 层次化设计 |
| | | XII 版图 | 1.5.4、3.3 | stick diagram → 版图、DRC |
| | | XIII LVS | 3.5 | 提取、网表比对 |
| | | XIV 标准单元库规范 | 1.10.2–1.10.3 | **pitch matching**、90λ 高、栅极对齐 |
| | | XV–XVI and2 / or2 | 综合 | 从门到复合单元 |
| **Lab 2** Datapath | 8 | I Verilog RTL 仿真 | 1.7、附录 A | 用测试程序验证 MIPS |
| | | II–IV 位切片 and2_1x_8 / or2 | 11.1 | **wordslice + bus + zipper** |
| | | V ALU 组装 | 11.2 | 数据通路的模块化 |
| | | VI–VII Datapath 组装与仿真 | 10.3、11 | 触发器 / enable / reset 的复用 |
| **Lab 3** Controller | 7 | I aludec 手画版图 | 1.7、9 | 手写控制逻辑的痛点 |
| | | II Controller Verilog | 1.7、附录 A | FSM → HDL |
| | | III Design Compiler 综合 | 14.4.1 | **综合流程**、面积/时序报告 |
| | | IV SOC Encounter 布局布线 | 14.4.2 | **自动 P&R** |
| **Lab 4** Full Chip | 5 | I Core 原理图 | 11、10 | 全芯片集成 |
| | | II Core 版图 | 6、7 | 顶层布线、电源网络 |
| | | III Chip assembly + padframe | 13.2、13.6 | **I/O pad、封装** |
| | | IV Tapeout（CIF） | 3 | 交付格式 |

> 关键对照：Lab1 = 全定制，Lab2 = 手工数据通路，Lab3 = 综合 + 自动布局布线。
> 这条路径正好对应书里 **14.3.4 cell-based vs 14.3.5 full custom** 的对比。

---

## 3. 16 周计划

### 第 1 周 ★ — 收尾第一章，搭好环境

- [ ] 读 Ch1 §1.7–1.12（p33–55 / PDF 60–82）
- [ ] 看讲义 2 Design Flow
- [ ] 装 LTspice + 官网 TSMC 180 nm SPICE 模型
- [ ] 确认 EDA 环境：Cadence 学术版 / Electric 8.06（二选一）
- **验收**：能画出 MIPS 的五层抽象（架构/微架构/逻辑/电路/物理），并说明每层做什么

### 第 2 周 ★ — 器件基础

- [ ] 读 Ch2 §2.1–2.3（p61–74 / PDF 88–101）
- [ ] 看讲义 3 Transistor Theory
- [ ] Lab1 §I–III：建库、熟悉 Library Manager
- **验收**：LTspice 仿真出 $I_d$–$V_{ds}$ 曲线族，标出线性区/饱和区边界

### 第 3 周 ★ — 非理想效应 + 原理图

- [ ] 读 Ch2 §2.4–2.6（p74–97 / PDF 101–124）
- [ ] 看讲义 4 Nonideal Transistors
- [ ] Lab1 §IV：画 nand2 原理图
- [ ] Lab1 §V–VI：逻辑验证 + 原理图仿真
- **验收**：nand2 仿真通过，交出波形截图

### 第 4 周 ★ — 延迟模型

- [ ] 读 Ch4 §4.1–4.3（p141–155 / PDF 168–182）
- [ ] 看讲义 5 DC & Transient Response
- [ ] Lab1 §VII–VIII：建 symbol、做 NOT 门
- **验收**：手推一条 RC 链的 Elmore 延迟，与 SPICE 对照误差 < 20%

### 第 5 周 ★★ — 逻辑努力（全程最重要的一周）

- [ ] 读 Ch4 §4.4–4.6（p155–174 / PDF 182–201）
- [ ] 看讲义 6 Logical Effort
- [ ] 跑官网 FO4 spice deck（Figure 8.10 / 8.11）
- [ ] 跑 `char.pl`，自己提取 τ 和 p，与书上值对照
- **验收**：给定负载电容和级数，5 分钟内算出最小延迟路径；能解释为什么最优努力是 $e$

### 第 6 周 ★ — 工艺与版图规则

- [ ] 读 Ch3 §3.1–3.3（p99–118 / PDF 126–145）
- [ ] 看讲义 1（版图部分）
- [ ] Lab1 §XII：nand2 版图 + DRC
- **验收**：版图零 DRC 违例

### 第 7 周 ★ — LVS + 标准单元规范 → 交 Lab1

- [ ] 读 Ch3 §3.4–3.6（p119–137 / PDF 146–164）
- [ ] Lab1 §XIII：LVS（先开 Compare FET Parameters）
- [ ] Lab1 §XIV：标准单元库规范
- [ ] Lab1 §XV–XVI：and2 / or2
- **验收**：LVS 出现 "The net-lists match"；写出一页标准单元库规范笔记

### 第 8 周 ★ — 组合电路

- [ ] 读 Ch9 §9.1–9.3（p327–359 / PDF 354–386）
- [ ] 看讲义 9 Combinational Circuit Design、10 Circuit Families
- **验收**：用逻辑努力比较静态 CMOS / 动态 / 传输门三种实现，给出选型建议

### 第 9 周 ★ — 时序电路

- [ ] 读 Ch10 §10.1–10.4（p375–409 / PDF 402–436）
- [ ] 看讲义 11 Sequential Circuit Design
- **验收**：手算一条含时钟偏斜的 setup/hold 约束，说明 skew 为正和为负时分别恶化哪个约束

### 第 10 周 ★ — 功耗

- [ ] 读 Ch5 §5.1–5.5（p181–205 / PDF 208–232）
- [ ] 看讲义 7 Power
- **验收**：写出动态 / 短路 / 漏电三种功耗随 $V_{DD}$、$f$、$V_t$ 的缩放关系

### 第 11 周 — 互连与鲁棒性

- [ ] 读 Ch6 §6.2–6.5（p211–236 / PDF 238–263）
- [ ] 读 Ch7 §7.2–7.4（p241–262 / PDF 268–289）
- [ ] 看讲义 14 Wires、15 Scaling、16 Pitfalls & Reliability
- **验收**：解释串扰为什么既能增加也能减少延迟

### 第 12 周 ★ — 数据通路 + Lab2 开工

- [ ] 读 Ch11 §11.1–11.2（p429–461 / PDF 456–488）
- [ ] 看讲义 17 Adders、18 Datapaths
- [ ] Lab2 §I：Verilog RTL 仿真（mips.sv + memfile.dat）
- [ ] Lab2 §II–III：库组织 + 8-bit AND wordslice
- **验收**：and2_1x_8 的原理图 + 版图

### 第 13 周 ★ — ALU 与数据通路 → 交 Lab2

- [ ] 读 Ch11 §11.3–11.9（p461–493 / PDF 488–520）
- [ ] Lab2 §IV：OR wordslice
- [ ] Lab2 §V：ALU 组装
- [ ] Lab2 §VI–VII：Datapath 组装与仿真
- **验收**：MIPS RTL 仿真通过；能说清 wordslice 和 zipper 解决了什么问题

### 第 14 周 ★ — 存储器

- [ ] 读 Ch12 §12.2（p497–521 / PDF 524–548）
- [ ] 看讲义 19 SRAM、20 ROMs / CAMs / PLAs
- [ ] Lab3 §I–II：aludec 手画 + controller Verilog
- **验收**：6T SRAM 单元的读/写稳定性分析笔记（读扰动、写余量）

### 第 15 周 — 专用子系统 + 综合/布局布线

- [ ] 读 Ch13 §13.4–13.6（p566–596 / PDF 593–623）
- [ ] 看讲义 21 Packaging/Power/Clock、22 PLL/DLL、23 I/O
- [ ] Lab3 §III–IV（无 DC/Encounter 则只读，不做）
- **验收**：画出时钟树结构与偏斜预算图

### 第 16 周 ★ — 测试与全芯片 → 交 Lab4

- [ ] 读 Ch15 §15.5–15.7（p676–690 / PDF 703–717）
- [ ] 读 Ch14 §14.3–14.4（p627–645 / PDF 654–672）
- [ ] 看讲义 12 Design for Testability、24 Microprocessor Hall of Fame
- [ ] Lab4 §I–IV：core 组装 → chip assembly → CIF
- **验收**：全芯片版图 + CIF 文件 + 一页设计总结

---

## 4. 压缩版（10 周）

时间不够时按此合并，主干不砍：

| 周 | 内容 |
|---|---|
| 1 | Ch1 收尾 + 环境 |
| 2 | Ch2（§2.1–2.6 合并，只读结论） |
| 3 | Ch4 §4.1–4.3 + Lab1 原理图 |
| 4 | **Ch4 §4.4–4.6 逻辑努力 + FO4 实验** |
| 5 | Ch3 §3.3 + Lab1 版图/LVS → 交 Lab1 |
| 6 | Ch9 + Ch10（各取前 3 节） |
| 7 | Ch5 + Ch6（速读） |
| 8 | Ch11 + Lab2 |
| 9 | Ch12 §12.2 + Lab3 阅读 |
| 10 | Ch15 + Lab4 阅读 + 总复习 |

**不可砍的两块**：第 4 周的逻辑努力、第 5 周的 Lab1。

---

## 5. Lab 的坑（提前知道能省一周）

1. **工艺是 0.6 µm AMI C5N，λ = 0.3 µm**，不是书里的 180 nm。lab 里算出的延迟/电容与书上例题对不上是正常的，不要调参数去凑。
2. **Lab2–4 的库路径是 HMC 内网路径**（`/courses/e158/10/lab2/...`）。库文件在 [`labs.tar.gz`](https://pages.hmc.edu/harris/cmosvlsi/4e/cadencelabs/labs.tar.gz) 里，需要自己改路径。
3. **没有 Cadence 授权就用 Electric 版**：官网 [labs.html](https://pages.hmc.edu/harris/cmosvlsi/4e/labs.html) 的 `electriclabs/` 目录有四个 lab + `mipsfiles.zip` + Electric 8.06 jar，内容等价。
4. **Lab3 §III–IV 需要 Design Compiler + SOC Encounter**，是全套最重的一环。没有环境就只做 §I–II，其余当阅读材料。
5. **Lab4 里 "FOR 2010 ONLY" 是历史遗留注记**，可忽略；但也说明这套 lab 最后维护于 2010 年，遇到工具版本差异需自行适配。

---

## 6. 三条执行路径

| 路径 | 工具 | Lab 做法 | 总工时 |
|---|---|---|---|
| **A 完整** | Cadence + Synopsys（学校授权） | 四个 lab 全做 | ~150 h |
| **B 开源**（推荐自学者） | Electric + ngspice/LTspice + Icarus/Verilator | Electric 版四个 lab | ~120 h |
| **C 无 EDA 环境** | LTspice + Verilator + 纸笔 | Lab1 用 Magic 画版图，Lab2 只做 Verilog，Lab3/4 当阅读 | ~90 h |

> 不论哪条路径，**第 5 周的 FO4 / `char.pl` 实验必须做**。那是全书唯一一处「把书上数字亲手复现出来」的机会，成本只要两小时。

---

## 7. 每周固定节奏

- **周一 / 周三晚（各 2 h）**：读一节正文 + 推公式
- **周六下午（4 h）**：做一个 lab section，做完立刻提交（哪怕没通过）
- **周日（1 h）**：写本章笔记，加三栏 —— `模型/公式`、`设计规则`、`我的疑问`
- **每 4 周**：清一遍 `我的疑问` 栏，能答的划掉，答不上的标记「第二遍再读」

---

## 8. 里程碑验收

过不了就别往下走：

- [ ] **W5**：给定负载电容和级数，5 分钟内算出最小延迟路径；解释为什么最优努力是 $e$
- [ ] **W7**：画出 nand2 版图，能指着每一层说清它对应哪张掩膜
- [ ] **W9**：手算 setup/hold，说明时钟偏斜为正和为负时分别恶化哪个约束
- [ ] **W13**：说清 wordslice 和 zipper 解决了什么问题
- [ ] **W16**：完整讲一遍从 Verilog 到 CIF 的流程，以及每一步会引入什么误差

---

## 9. 笔记模板（`ChapN.md`）

```markdown
# N <章节名>

## 模型 / 公式
- （能默写的式子，附适用条件与失效边界）

## 设计规则
- 什么情况下选 A 不选 B，代价是多少

## 我的疑问
- [ ] 问题一（第二遍再答）
- [x] 问题二（已解决：……）

## 习题
- 做了：N.1, N.3, N.5（奇数题答案见 solutions4eodd.pdf）
- 卡住的：
```

---

## 附：常用链接

- 教材官网首页：https://pages.hmc.edu/harris/cmosvlsi/4e/index.html
- 讲义（PPT + PDF）：https://pages.hmc.edu/harris/cmosvlsi/4e/lect/index.html
- 奇数题答案（39 页）：https://pages.hmc.edu/harris/cmosvlsi/4e/solutions4eodd.pdf
- 全书插图 PPT（分章）：https://pages.hmc.edu/harris/cmosvlsi/4e/figs.html
- SPICE / Verilog 代码：https://pages.hmc.edu/harris/cmosvlsi/4e/code.html
- 四个 Lab：https://pages.hmc.edu/harris/cmosvlsi/4e/labs.html
- 勘误：https://pages.hmc.edu/harris/cmosvlsi/4e/errata.html
