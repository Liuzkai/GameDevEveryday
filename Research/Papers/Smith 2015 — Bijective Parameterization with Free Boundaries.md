---
type: paper
title: "Bijective Parameterization with Free Boundaries"
authors: ["Jason Smith", "Scott Schaefer"]
year: 2015
published: 2015-07-27
venue: "ACM Transactions on Graphics 34(4), pp.1–9（SIGGRAPH 2015），9 页，DOI 10.1145/2766947"
url: "https://people.engr.tamu.edu/schaefer/research/bijective.pdf"
doi: "10.1145/2766947"
code: ""
project_page: "https://people.engr.tamu.edu/schaefer/research/"
category: ["geometry-processing", "parameterization", "optimization", "injectivity", "classic"]
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: "Research（原始 C++ 代码未公开；论文的方法已被 SLIM 2017 工程化进 libigl igl::slim；本文是『单 chart + 自由边界 + 解析奇点内点法』的原始形态，直接拿来跑大网格偏慢——最大例 20636 面 35.48 s / i7-3770K）"
user_level: Normal
status: unread
---

# Smith & Schaefer — Bijective Parameterization with Free Boundaries (2015)

## TL;DR

**「双射」要两件事同时成立：局部单射（不翻面）+ 边界不交叉（边界不自己叠起来）。前者可以靠一个翻面即 $+\infty$ 的能量办到，后者是**非局部**性质、能量管不着——本文的答案是把「边界不交叉」也做成一个**局部支撑的光滑障碍 $E_B$**，再用**内点法 + 解析算出的奇点步长**（一个统一的二次式）保证优化**每一步**都仍是双射；边界不固定、随优化自由变形。它同时是 [[Symmetric Dirichlet Energy|SD 能量]] 的原始文献：$E_D=\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2}=(1+\sigma_1^{-2}\sigma_2^{-2})(\sigma_1^2+\sigma_2^2)$（式 1–2，最小 4），也是 SLIM 线搜索里 $\alpha_{\max}$ 的出处。**

- **两个条件（§3）**：**局部单射**（没有三角形反向）+ **边界不自交**。Fig 2 的波浪圆锥是反例：等距展开、**零翻转**，但边界绕回来压住自己——**不是双射**。局部单射只取决于单个三角形；边界相交是全局的、不是局部量。
- **畸变能量（§3.1）**：$E_D=\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2}$（式 1）。要点：$\sigma_1^2\sigma_2^2=\Delta_U^2/\Delta_P^2$（**两个三角形面积比的平方**），而 $\sigma_1^2+\sigma_2^2$ 正是 Dirichlet 能量、是 $U$ 的**二次型**；所以 $E_D=(1+\Delta_P^2/\Delta_U^2)\cdot(\text{Dirichlet 项})$（式 2、式 3）。最小 4（$\sigma_1=\sigma_2=1$）；$\sigma_1\to0$ 时 $+\infty$ ⇒ 翻面要跨一道无穷高的墙。梯度也简单：对 $U_1$ 求导得两项——面积项给的 $-\Delta_P^2\Delta_U^{-3}(U_2-U_3)^\perp$ 与 cotan 项 $-\cot\theta_2 U_3-\cot\theta_3 U_2+(\cot\theta_2+\cot\theta_3)U_1$；含 $P_i$ 的量全部可预计算。
- **哪些度量能用（§3.1）**：必须 $\sigma_1\to0$ 时发散：共形（Degener 2003）$\sigma_2/\sigma_1$、MIPS $\sigma_2/\sigma_1+\sigma_1/\sigma_2$、maximal isometric $\max(\sigma_2,1/\sigma_1)$、isometric $\sqrt{\sigma_2^2+\sigma_1^{-2}}$，以及本文的 $E_D$。**LSCM 的 $(\sigma_1-\sigma_2)^2$ 与 ARAP 的 $(\sigma_1-1)^2+(\sigma_2-1)^2$ 在 $\sigma_1=0$ 时仍然有限 ⇒ 会翻面**（这正是 [[Symmetric Dirichlet Energy]] 页 ② 的出处）。
- **边界障碍（§3.2）**：对每条边界边 $(U_1,U_2)$ 与每个别的边界顶点 $U_i$，
  $$
  B=\max\Big(0,\ \frac{\epsilon}{\operatorname{dist}(U_1,U_2,U_i)}-1\Big)^2,
  $$
  在 $\operatorname{dist}>\epsilon$ 处**恒为 0**、光滑、$\operatorname{dist}\to0$ 时 $+\infty$。**$\epsilon$ = 该 chart 的 3D seam 边长均值 / 4**。选局部支撑而不是 $-\log d$ / $1/d$ 是**设计决定**：后两者全局支撑 ⇒ 每条边影响大量顶点、梯度稠密、远处顶点也被拖出畸变；局部支撑还让 $E_B$ 的计算能用**空间哈希**（边长 $\epsilon$ 的格子，边的包围盒外扩 $\epsilon$ 查顶点，Fig 6）。
- **内点法的线搜索（§3.3）**：起点用 Tutte / Floater（凸边界，保证双射，但畸变极大，Fig 1 左）；用 **L-BFGS 优化整个形状**（不是逐顶点）；backtracking / Wolfe **不够**——内点法要求直接算奇点：
  - $E_D$ 的奇点 = 某个三角形退化：$\det\big[(U_2+V_2t)-(U_1+V_1t),\ (U_3+V_3t)-(U_1+V_1t)\big]=0$（式 4），**关于 $t$ 的二次式** ⇒ 取最小正根；所有三角形取 $\min$ = $t_{\max}$。一个三角形最多贡献 2 个奇点，一个方向能有成百上千个。
  - $E_B$ 的奇点 = 边界边与另一个边界顶点**共线**（同一个二次式），再加一个判定：顶点要落在这条边的线段范围内（否则丢弃）；同样取最小正根。
  - $O(m^2)$ 的边–顶点对用同一张空间哈希压：先算 $t_{\max}$，把每个顶点的位移线段 $U_j\to U_j+V_jt_{\max}$ 插入格子，每条边查 $\{U_1,U_2,U_1+V_1t_{\max},U_2+V_2t_{\max}\}$ 的包围盒；$t_{\max}$ 更新时查询盒跟着缩。
- **数字**：Fig 4（只有 $E_D$，Cow 单 chart，**五种度量都局部单射但边界全都自交**）：共形 95.97 / MIPS 3.42 / maximal isometric 114.46 / isometric 125.62 / **本文 1.29 s**。Fig 5（加上 $E_B$，全部变成双射）：91.23 / 19.5 / 230.36 / 136.71 / **3.63 s**（共形反而变快：双射约束让它早停）。机器：**Intel Core i7-3770k 3.5 GHz**。
- **双射的代价（Table 1，平均 / 最大，min=4）**：Cow 5.466/14.763 → 5.843/14.751；Camel 9.203/28.082 → 9.351/27.216；Triceratops 4.327/17.465 → 4.455/**12.669**；Horse 7.280/26.499 → 7.300/**39.890**；Head 10.081/75.904 → 10.097/**33.357**。**平均误差一律略升；最大误差有升有降**（Fig 9 的着色图显示畸变增量集中在原来重叠的那块区域）。
- **与主流方法比（Fig 11、Table 2）**：谱共形 / ABF++ / ARAP / 本文——**除 ABF++ 在恐龙一例上侥幸双射外，全部失败于双射**；本文全部保证。时间（Cow/Camel/Triceratops/Horse）：谱共形 .69/.409/.98/8.34 s，ABF++ .004/.006/.008/.028 s，ARAP 1.99/2.12/3.76/118.31 s，**本文 3.63/6.13/4.45/35.48 s**——"几乎总是最慢"，但几千顶点的 chart 几秒、几万顶点的 chart 约半分钟。
- **冷水**：**非凸能量，无全局极小保证**（Fig 10 Hilbert 曲线绕柱：默认参数 49.6 s 停在 avg 13.238 / max 17.223；降容差再跑 8472.14 s 到 avg 4.210 / max 4.213）；起点本身必须是双射（目前只有凸边界方法给得出，所以起点畸变极大）；只做单 chart；seamless / 整数约束、多分辨率（十万~数十万顶点）是未来工作；只保证「无翻转 + 边界不交」，**多 chart 之间的重叠（packing）不在范围内**。

![[Research/Files/Pictures/Smith 2015 — 图1 从Tutte到双射自由边界展开.png]]
**读图**：从 Tutte 参数化（左，凸边界、畸变极大）出发，优化逐步把 **camel 的边界放开、把整张图展开**到最右的最小畸变双射——中间的每一步都仍然是双射；与以往方法不同，**边界形状不被约束**，是优化自己把它改掉的。（Fig. 1，Smith & Schaefer 2015）

## Problem

**一句话**：给定一个 3D 三角网格 chart（可以是带孔的多连通），求它到 $\mathbb{R}^2$ 的一个**保证双射**的映射，同时**尽量低畸变**，并且**不要把边界固定成用户指定（或随意选的）不交曲线**。

**为什么之前做不到**（§1–§2）：

- **局部单射不够**：绝大多数「保证不翻面」的方法（MIPS、ABF++、[[Symmetric Dirichlet Energy|SD]] 系）只管每个三角形定向不变。但**边界可以自己交叠**——波浪圆锥（Fig 2）零翻转却非双射。纹理映射里这不是小事：**纹理上一点会对应曲面上多块互不相连的区域**，这些区域就没法独立贴图。
- **想保证双射，就得固定边界**：Tutte 1963、Floater 1997（凸边界，线性）、Lipman 2012、Weber–Zorin 2014、Poranne–Lipman 2014 等——都要**用户先指定一条不交的边界曲线**（多半是凸形或圆）。后果是**畸变比必要的大**：边界本来可以靠自由变形来降畸变，一旦钉死就不行了（Fig 1 左就是这种「畸变极大」的起点）。
- **不固定边界的路子是「切图」**：Lévy 2002（按边界交叉切）、Zhou 2004（按拉伸切）、Sorkine 2002（区域生长时检测交叉、改 seam）——**改的是 seam**，且「切到每块都单射」为止。本文**不改 seam**，给的是「给定 chart，保证双射」的解。
- **Zhang 2005 的 scaffold triangles**：在非线性优化里用「脚手架」保证线搜索不让边界相交——思想相近，但它是**充分条件不是必要条件**，所以**慢**；本文显式算**最大安全步长**。

**目标**：一套「能量（局部）+ 障碍（边界）+ 内点法线搜索（全局）」的组合，使得 **① 自由边界 ② 每步都是双射 ③ 畸变与不保证双射的方法接近**。

## Historical Context

```text
1963  Tutte                  凸边界重心嵌入：调和 ⇒ 双射（本库外；本文的合法起点之一）
1993  Pinkall–Polthier      cotangent 权（本库外；本文 $E_D$ 梯度的第二项）
1997  Floater                凸组合参数化（本库外；本文的另一个合法起点）
2000  Hormann–Greiner        MIPS：局部单射能量（本库外；Fig 4/5 的对照度量之一）
2001  Sheffer–de Sturler     ABF：角度展平（本库外）
2002  ★ Lévy 等              LSCM：共形、线性、自由边界（本库；Fig 11 的谱共形前身）
2002  Sorkine 等             bounded-distortion 分段参数化 / region growing（本库外）
2004  Schreiner 等           inter-surface mapping 的 symmetric stretch energy（形式相近，面积权不同）（本库外）
2005  Sheffer 等             ABF++（本库外；Fig 11 / Table 2 的对照）
2005  Zhang 等               scaffold triangles：保证线搜索不交叉（本库外；充分不必要 ⇒ 慢）
2008  Liu 等                 ARAP 参数化（本库外；Fig 11 / Table 2 的对照；σ₁=0 时能量有限 ⇒ 会翻面）
2008  Springborn 等          conformal equivalence（本库外）
2012  Lipman                 bounded distortion mapping spaces（本库外；需对凸子集反复优化）
2013  Weber–Zorin            任意固定边界的局部单射参数化（本库外；边界仍需用户给）
2015  ★ Smith–Schaefer       SD 形式 $E_D$ + 局部支撑边界障碍 $E_B$ + 解析奇点内点法（本页；自由边界、每步双射）
2016  Kovalsky 等            AQP：固定 Laplacian 的二次代理（本库外）
2017  ★ Rabinovich 等        SLIM：把同一个 SD 工程化成加权 proxy + 线搜索（本库；$\alpha_{\max}$ 即本文的 $t_{\max}$）
2020  Du 等                  LIM：提升单纯形求单射（本库外）
2021  Garanzha 等            Foldover-Free Maps in 50 Lines（本库外）
2026  ★ Zhu                  NePO：同一 SD，GPU 无矩阵 + 学习 V-cycle + 逐顶点截断（本库）
```

**演化逻辑**：2015 年这一篇把「**自由边界的双射参数化**」从「要么切图、要么固定边界」里解出来——靠的是**把非局部约束写成局部障碍 + 把线搜索变成解方程**。之后 SD 成为标准能量（SLIM 2017），而「线搜索怎么算」从解析奇点（本文）→ 全局截断（SLIM）→ 逐顶点截断（NePO 2026）。

## Previous Work

| 路线 | 代表 | 保证什么 | 边界 | 弱点（本文的切入点） |
|---|---|---|---|---|
| **凸域线性嵌入** | Tutte 1963、Floater 1997 | 双射（线性求解） | **固定凸边界** | 畸变极大（Fig 1 左）；边界不能动 |
| **固定边界的局部单射** | Lipman 2012、Weber–Zorin 2014、Poranne–Lipman 2014、Aigerman 2014 | 局部单射（+ 固定不交边界 ⇒ 双射） | **用户指定** | 用户要画边界；边界不优 ⇒ 畸变大 |
| **角度 / 局部单射能量** | MIPS、ABF（2001）、ABF++（2005） | 局部单射（ABF++ 保证局部单射） | 自由 | **不保证全局双射**（Fig 11 全部叠了，除恐龙一例） |
| **切图法** | Lévy 2002、Zhou 2004、Sorkine 2002 | 切到每块可双射为止 | seam 可变 | **改 seam / 加 chart 数**；不解决「给定 chart」 |
| **脚手架线搜索** | Zhang 2005 | 线搜索不交叉 | 自由 | **充分不必要条件** ⇒ 步长过保守、慢 |
| **★ 本文** | Smith & Schaefer 2015 | **双射（局部 + 边界不交）+ 每步保持** | **自由（优化自己改）** | 非凸无全局保证；单 chart；慢于 ARAP/ABF++ |

## Core Idea

### 一、双射 = 局部单射 + 边界不交（§3 开头）

| 性质 | 谁负责 | 本文对应 | 为什么难 |
|---|---|---|---|
| **局部单射**：无三角形反向 | **逐三角形的**（只看一个三角形的 $\det J$ 符号） | $E_D$（$\sigma_1\to0$ 时 $+\infty$） | 已经是非凸优化，但至少是「局部」的 |
| **边界不自交**：图是单射 | **非局部**的（两条边界边可以隔着很远却相交） | $E_B$（边界边–顶点距离的障碍） | 不是任何一个三角形的事，**能量写不出来**，只能写成全局罚 / 障碍 |
| 二者都成立 ⇒ **双射** | — | 内点法保证每步都不破坏任何一条 | 需要**知道墙在哪**（解析奇点） |

**Fig 2 是这一节的全部论证**：圆锥是**可展曲面**（等距展开零畸变），seam 切开后摊平——一个三角形都没翻，但**边界绕回去把自己压住了**。所以「能量小 / 局部单射」推不出「双射」。

### 二、式 1 的三种读法（§3.1）

**读法 1（奇异值）**：
$$
E_D=\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2},\qquad \min=4\ \text{于}\ \sigma_1=\sigma_2=1.
$$
$\sigma_1,\sigma_2$ 是 $\varphi$ 的线性部分（$2\times2$ 矩阵）的奇异值；$\sigma_1=\sigma_2$ 是共形，$\sigma_1=\sigma_2=1$ 是等距，$\sigma_1=0$ 是退化。$\sigma_i^2+\sigma_i^{-2}\ge2$ ⇒ 每项最小 2 ⇒ 总和最小 **4**（这就是 [[Symmetric Dirichlet Energy]] 页里「min 4 vs NePO 半口径 min 2」的源头）。

**读法 2（面积 × Dirichlet）**：
$$
E_D=\big(1+\sigma_1^{-2}\sigma_2^{-2}\big)\big(\sigma_1^2+\sigma_2^2\big)=\Big(1+\frac{\Delta_P^2}{\Delta_U^2}\Big)\big(\sigma_1^2+\sigma_2^2\big)\quad(\text{式 2}),
$$
因为 $\sigma_1^2\sigma_2^2=\det(J)^2=\Delta_U^2/\Delta_P^2$（**参数三角形与 3D 三角形的面积比**）。括号里第一项是「**压得越扁越贵**」，第二项是「**拉得越长越贵**」——**对称**二字就来自这里：$J\leftrightarrow J^{-1}$ 互换两项。

**读法 3（二次型 + 梯度）**：$\sigma_1^2+\sigma_2^2$ 就是 **Dirichlet 能量** $\lVert J\rVert_F^2$，对 $U$ 是**二次函数**（式 3）：
$$
\sigma_1^2+\sigma_2^2=\frac{|U_3-U_1|^2|P_2-P_1|^2+|U_2-U_1|^2|P_3-P_1|^2}{4\Delta_P^2}-\frac{((U_3-U_1)\cdot(U_2-U_1))((P_3-P_1)\cdot(P_2-P_1))}{2\Delta_P^2},
$$
逐三角形再乘 3D 面积 $\Delta_P$ 得总畸变（式 3）。所以**非二次的只有 $(1+\Delta_P^2/\Delta_U^2)$ 这一个因子**——优化难的全部来源就在它身上（$\Delta_U\to0$ 时它 $+\infty$）。

**梯度（对 $U_1$）**由乘积法则两项：
$$
\frac{\partial}{\partial U_1}\Big[\Big(1+\frac{\Delta_P^2}{\Delta_U^2}\Big)\cdot(\text{Dirichlet})\Big]
=\underbrace{-\frac{\Delta_P^2}{\Delta_U^3}(U_2-U_3)^\perp}_{\text{面积项的梯度}}
\;+\;\underbrace{\big(1+\tfrac{\Delta_P^2}{\Delta_U^2}\big)\big(-\cot\theta_2\,U_3-\cot\theta_3\,U_2+(\cot\theta_2+\cot\theta_3)U_1\big)}_{\text{Dirichlet 项的梯度 = cotan（Pinkall–Polthier 1993）}}.
$$
第一项是「面积比」的导数（$(U_2-U_3)$ 转 90°）；第二项是离散调和 / cotan 权。**所有含 $P_i$ 的系数都是常数，可预计算**——这是它能跑得动的工程原因。

**这一节的对照表（哪些度量能用）**：

| 度量 | 公式 | $\sigma_1\to0$ | 会翻面吗 |
|---|---|---|---|
| 共形（Degener 2003） | $(\sigma_2/\sigma_1)$ | $+\infty$ | 不会 |
| MIPS（Hormann–Greiner 2000） | $\sigma_2/\sigma_1+\sigma_1/\sigma_2$ | $+\infty$ | 不会 |
| maximal isometric（Sorkine 2002） | $\max(\sigma_2,1/\sigma_1)$ | $+\infty$ | 不会 |
| isometric（Aigerman 2014） | $\sqrt{\sigma_2^2+\sigma_1^{-2}}$ | $+\infty$ | 不会 |
| **本文 $E_D$** | $\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2}$ | $+\infty$ | 不会 |
| LSCM（Lévy 2002） | $(\sigma_1-\sigma_2)^2$ | **0（有限）** | **会** |
| ARAP（Liu 2008） | $(\sigma_1-1)^2+(\sigma_2-1)^2$ | **1（有限）** | **会** |

> 注意一个**名字的坑**：**本文原文没有出现 "Symmetric Dirichlet" 这个词**——它把式 1 叫 "our isometric distortion $E_D$"。「Symmetric Dirichlet」是后来的文献（SLIM 2017 一带）叫开的。更早的相近形式是 Schreiner 等 2004 的 symmetric stretch energy（只是按 3D 三角形面积做了不同加权）。

### 三、边界障碍 $E_B$：为什么必须是「局部支撑」（§3.2）

每条边界边 $(U_1,U_2)$ 对每个不在该边上的边界顶点 $U_i$ 贡献
$$
B(U_1,U_2,U_i)=\max\Big(0,\ \frac{\epsilon}{\operatorname{dist}(U_1,U_2,U_i)}-1\Big)^2,\qquad
E_B=\sum_{\text{边}}\ \sum_{\text{顶点}} B,
$$
$\operatorname{dist}$ 是点到线段（边）的距离。性质：
$$\operatorname{dist}\ge\epsilon\Rightarrow B=0;\qquad B\ \text{光滑};\qquad \operatorname{dist}\to0\Rightarrow B\to+\infty.$$
**$\epsilon$ 取 chart 的 3D seam 边长的均值再除以 4**（原文：average length of the chart's 3D seam edges divided by 4）。$\epsilon$ 越小，允许的边界「贴得更近」。

**三个设计理由**（原文逐条）：

1. **计算便宜**：支撑只在边界外 $\epsilon$ 的一圈。$-\log d$ 或 $1/d$ 是**全局支撑**——每条边界边都对很多顶点有非零贡献，梯度**稠密**；
2. **不污染 $E_D$**：全局障碍会让**离边界很远的顶点**也被拉出畸变；局部支撑让 $E_D$ 的优化大部分区域不受边界影响；
3. **光滑**：$\max(0,\cdot)^2$ 在 $\operatorname{dist}=\epsilon$ 处 $C^1$ 拼上，**梯度不跳**（否则 L-BFGS 的线搜索会被不连续梯度卡住）。

**空间哈希**（Fig 6）：格子边长 $\epsilon$，把边界顶点插进格子；对每条边界边，查「边包围盒外扩 $\epsilon$」覆盖的格子里的顶点（丢掉该边自己的两个端点）——**只有这些顶点可能需要算 $B$ 及其梯度**。

### 四、内点法的线搜索：不是「回退」，是「先算墙在哪」（§3.3）

**起点**：Tutte 1963 或 Floater 1997——它们**保证**双射（凸边界），但畸变极大（Fig 1 左）。本文的整个优化是在**可行域（双射的集合）内部**走，所以起点必须在可行域里。

**优化器**：**L-BFGS**（Nocedal 1980），对**整个形状** $U$ 一起优化（不是逐顶点），目标 $f=E_D+E_B$。原文说也可以是任何拟牛顿法，选 L-BFGS 是省内存。

**为什么不能直接用 backtracking / Wolfe**：内点法要求「一步都不能跨出可行域」。常规线搜索从 $t_{\max}$ 出发回退——**但 $t_{\max}$ 是多少？** 不是拍一个数，而是**解出来**：

**(a) $E_D$ 的奇点 = 三角形退化**。设三角形顶点 $U_1,U_2,U_3$、搜索方向 $V_1,V_2,V_3$，沿 $t$ 走时它退化当且仅当有向面积为零：
$$
\det\begin{bmatrix}(U_2+V_2t)-(U_1+V_1t)\\(U_3+V_3t)-(U_1+V_1t)\end{bmatrix}=0\qquad(\text{式 4}),
$$
**关于 $t$ 的二次式**（$U$ 与 $V$ 线性 ⇒ 行列式二次）。取**最小正根** = 这个三角形的第一个奇点；对**所有三角形取 $\min$** ⇒ $t_{\max}^{(D)}$。原文提醒：一个三角形最多 2 个根 ⇒ 一个方向上奇点成百上千个，**不能枚举着试**，只能取 $\min$。

**(b) $E_B$ 的奇点 = 边界边与另一边界顶点共线**。对边界边 $(U_1,U_2)$ 与另一边界顶点 $U_j$（连同各自方向 $V$），**同一个式 4**（三点共线 ⇔ 面积零）给出候选 $t$。**额外判定**：共线时顶点可能落在**线段延长线上**（那不算相交）⇒ 需检查顶点是否在边段范围之内，不在就**丢弃该根**；剩下的取最小正根。

**(c) 合并**：$t_{\max}=\min\big(t_{\max}^{(D)},\ t_{\max}^{(B)}\big)$ ⇒ 在 $[0,t_{\max})$ 上 $f$ 没有奇点 ⇒ 走 $t<t_{\max}$ 的步**保持双射**。

**(d) $E_B$ 的 $O(m^2)$ 用哈希压**：对 $m$ 个边界顶点、$O(m)$ 条边，朴素是 $O(m^2)$。做法：先算 $t_{\max}^{(D)}$（若 $=\infty$ 取一个大数）；把每个边界顶点 $U_j$ 的**位移线段** $U_j\to U_j+V_jt_{\max}$ 插进所有相交格子；每条边查询 $\{U_1,\ U_2,\ U_1+V_1t_{\max},\ U_2+V_2t_{\max}\}$ 的包围盒覆盖的顶点——**这些是唯一要检查的顶点**；而且**$t_{\max}$ 在扫描中一旦变小，查询盒跟着缩**。

> 这就是 SLIM 2017 线搜索里 $\alpha_{\max}$ 的**原始出处**：两件事共用一个二次式——**三角形退化**与**边界边–顶点共线**。

### 五、多边界与孔洞（§4）

- 图 8 的 chart 有**三条边界曲线**（带孔的眼睛）。做法：**先把洞任意三角化**（当作临时三角形）→ 用 Tutte 得到合法双射初值 → **把临时三角形删掉** → 照常优化。
- 与 Hormann–Greiner 2000 / Sanan 2014 的**区别**：他们**把临时三角形留在优化里**（拓扑关系固定、简单，但这些「不是曲面」的三角形会**无谓地增大真正三角形的畸变**）；本文删掉——**代价是要自己处理多边界**。
- **各边界独立**：两条不同边界曲线要相交，夹在它们之间的内部三角形必须先塌掉（而 $E_D$ 不许）⇒ 每条边界曲线**各用一张空间哈希**分开算（省算力）。

## Technical Approach

```
输入：3D 三角网格的单个 chart（圆盘或多连通）+ seam（3D 边界边）
      （可与全局 seam 切割成多个 chart 并行；chart 之间不互相看）

1  初值：把每个洞任意三角化（若有）→ 解 Tutte（或 Floater）线性系统
       ⇒ U 满足：凸边界上的调和嵌入 ⇒ 双射（M 是凸组合权矩阵）
2  删掉洞里的临时三角形；建一张空间哈希（格子边长 ε = mean(3D seam 边长)/4）
3  迭代（L-BFGS，变量 = 全部顶点 U）：
3a   评估 f = ED + EB 及梯度：
       ED：逐三角形（二次项 + cotan 项），Pi 量预计算；
       EB：只对「边包围盒外扩 ε」内的顶点–边对（哈希查）算
3b   得到搜索方向 V；解 tmax：
       tmaxD = min over triangles of 最小正根{式 4}
       tmaxB = min over 边界边–边界顶点对（哈希剪枝）of 最小正根{式 4}（需顶点落在线段内）
       tmax  = min(tmaxD, tmaxB)
3c   线搜索：在 [0, tmax) 内找满足下降条件的 t（Wolfe / 回退）—— 这一步永远不越界
4  收敛判据满足 ⇒ 输出 U（保证：双射；ED 低）
```

**复杂度直觉**：能量评估 $O(F+\text{局部边顶点对})$；线搜索每步要扫全三角形（$O(F)$）与剪枝后的边界对（哈希后近线性，最坏 $O(m^2)$）。**总时间主要花在迭代次数上**（非凸、常需上百次），而不是单次评估。

**实测（Table 2；i7-3770K 3.5 GHz；单位 s；列序已对原表截图逐格核对）**：

| 模型 | Faces | Vertices | Boundary | 谱共形 | ABF++ | ARAP | **本文 $E_D+E_B$** |
|---|---|---|---|---|---|---|---|
| Cow | 3195 | 5804 | 584 | 0.69 | 0.004 | 1.99 | **3.63** |
| Camel | 2032 | 3576 | 486 | 0.409 | 0.006 | 2.12 | **6.13** |
| Triceratops | 3163 | 5660 | 664 | 0.98 | 0.008 | 3.76 | **4.45** |
| Horse | 20636 | 39698 | 1572 | 8.34 | 0.028 | 118.31 | **35.48** |

（ABF++ 千分之几秒的量级是**局部单射**的线性化 / 分层方法；它**不保证双射**。Horse 上 ARAP 的 118.31 s 是那套局部/全局迭代在 2 万面级上的数字。）

**Fig 4 / Fig 5 的对照（Cow，单 chart，五种度量）**：

| 度量 | 只有 $E_D$（s） | 加 $E_B$（s） | 只有 $E_D$ 时双射吗 | 加 $E_B$ 后 |
|---|---|---|---|---|
| 共形 $(\sigma_2/\sigma_1)$ | 95.97 | 91.23 | ❌ 边界自交 | ✅ |
| MIPS | 3.42 | 19.5 | ❌ | ✅ |
| maximal isometric | 114.46 | 230.36 | ❌ | ✅ |
| isometric | 125.62 | 136.71 | ❌ | ✅ |
| **本文 $E_D$** | **1.29** | **3.63** | ❌ | ✅ |

**读数**：① **所有五种度量在没有 $E_B$ 时都是局部单射、都非双射** ⇒ 「能量不含糊、边界自己叠」是普遍现象，不是 $E_D$ 的问题；② 加 $E_B$ 后共形**反而变快**（91.23 < 95.97）——原文解释是**双射约束让它提前终止**（没有花时间去优化折叠区）；③ $E_D$ 的评估比其它度量便宜一个量级（1.29 vs 3.42 / 95.97 / 114+）。

## Key Contribution

1. **一个便宜、可用的「障碍型」畸变能量** $E_D=\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2}$（式 1–3）：$\sigma\to0$ 时 $+\infty$（不能翻面）、面积项 + Dirichlet 二次项、**显式梯度（垂直边项 + cotan 项）**。这就是后来 [[Symmetric Dirichlet Energy|Symmetric Dirichlet Energy]] 的正式化。
2. **把「边界不交叉」这一非局部约束写成局部支撑的光滑障碍 $E_B$**（$\max(0,\epsilon/d-1)^2$，$\epsilon$ = seam 均值 /4）+ 空间哈希加速 ⇒ **自由边界**也能保证双射，**不需要用户固定边界曲线**。
3. **内点法的解析奇点线搜索**：**一个式 4（二次式的最小正根）同时覆盖两堵墙**——三角形退化（$E_D$）与边界边–顶点共线（$E_B$）⇒ 算出的 $t_{\max}$ 保证这一步走在可行域里。这是「**每步都是双射**」的构造性保证，也是 SLIM 2017 $\alpha_{\max}$ 的出处。
4. **可处理多边界**（孔洞）：任意三角化洞 → Tutte 初值 → 删临时三角形 → 各自哈希独立优化；**优于把临时三角形留在优化里的旧做法**（不抬高真实三角形的畸变）。
5. **证据**：Fig 4/5 的「五种度量、有无 $E_B$ 的 2×5 对照」；Fig 7 马（20636 顶点）无 $E_B$ 自交 vs 有 $E_B$ 无交；Fig 8 三边界；Fig 11 + Table 2 与谱共形 / ABF++ / ARAP 的对照（**除 ABF++ 恐龙一例外全部不保证双射**）。

## Why It Works

- **可行域被定义清楚**：$\det J_T>0\;\forall T$ 且边界为简单曲线。$E_D$ 与 $E_B$ 都在可行域内有限、在边界上 $+\infty$。
- **内点法的不变量**：初值在可行域内（Tutte 定理：凸边界 + 正权调和 ⇒ 双射）；每一步的步长**严格小于**到最近的墙的距离（$t_{\max}$ 的最小正根，$[0,t_{\max})$ 上无奇点）⇒ 由连续性，**新点仍在可行域内**。归纳 ⇒ 全过程双射（Fig 1 中间每一步）。
- **为什么「边–顶点共线」就够**：边界自交**第一次发生**时，必然有某个边界顶点落到另一条边界边段上（相切 / 穿过都先经过这一瞬）——所以「边 vs 顶点共线 + 顶点在线段内」恰好抓住**首个**奇点；两个线段「内点相交」不会凭空出现，必先有一个端点穿过。
- **为什么 $E_D$ 的墙高度 = 数值难度**：$\sigma\to0$ 时 $E_D\propto\sigma^{-2}$、$\Delta_P^2/\Delta_U^2$ 二次发散 ⇒ Tutte 初值里那些**极扁的三角形**（$\Delta_U\to0$）使 Hessian 元素巨大（这正是 [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 说的「尖点刚度 $10^{16}$」）——**保证和困难同源**。
- **线搜索解析化的好处**：常规回溯式线搜索在「$\infty$ 墙」附近会**反复撞墙 / 步长塌到 0**（SLIM 2017 §7 对 ARAP + 线搜索的抱怨是同一件事）；解析算墙把「试探」变成「查表」。

## Limitations

- **非凸、无全局极小保证**（§5 原文承认）。**Fig 10 的失败例**：把多边形 Hilbert 空间填充曲线绕在圆柱上——圆柱是可展曲面，**全局最小应是零畸变的展开曲线**；默认参数 49.6 s 停在 **avg 13.238 / max 17.223** 的局部极小；**降低收敛容差再跑 8472.14 s**，到 **avg 4.210 / max 4.213**（离理论最小 4 极近但**不是** 4）。原文说这时「真的卡住了」——**停留在离全局极小极近的地方**。
- **起点难**：只有 Tutte / Floater 这类**凸边界线性方法**能**无用户干预地**给出合法初值，而它们的畸变极大（Fig 1 左）⇒ 优化负担重、易卡局部。原文把「更好的起点」列为未来工作第一条。
- **规模**：最大例 20636 面 / 39698 顶点 / 35.48 s（2015 年 i7-3770K）；**十万~数十万顶点**需要多分辨率，而「多分辨率展开过程中仍保持双射（尤其边界）」被原文标为**困难**（未做）。
- **只做单 chart**：多个 chart 之间的**重叠 / packing** 不在范围内；**seamless**（相邻 chart 的边界要等长、$90^\circ$ 旋转整数倍、整数约束）也没做。
- **双射不是免费的**（Table 1）：平均误差一律上升（+0.02~0.38），最大误差 Horse 26.499 → **39.890**（变差）、Head 75.904 → **33.357**（变好）——**局部的代价要按模型看**；原文建议畸变增得太多就**切图**（Lévy 2002 / Zhou 2004 式）。
- **只保证「无翻转 + 边界不交」**：这是针对**单个 chart** 的；整张 UV  atlas 的验收还要看 chart 间重叠、纹理利用率、接缝。
- **实测环境**：单核 CPU、L-BFGS、无预条件；与 2026 年的 GPU 数字（NePO 在同一台 M4 上 250K 面数个数量级更快）不可直接比较。

## Game Development Relevance

- **离线 UV / lightmap 展开的底线是「能用」**：一张贴图上的每个点必须**唯一**对应曲面上一处（否则烘焙、贴花、贴图会张冠李戴）。本文把这句话拆成「局部单射（能量）+ 边界不交（障碍）」两件可计算的事——**这条拆分本身就是工具选型时的检查清单**：
  - 只保证「不翻」的工具 = **可能重叠** ⇒ 烘焙时漏光 / 串色；
  - 保证「双射」的工具 = 单 chart 内一定不重叠；
- **光照贴图（lightmap）**：「漏光」绝大多数来自 **UV 岛重叠（全局单射）** 而不是翻面。读了本文你就知道：**EM 能量管不了重叠**；要么学本文加 $E_B$，要么用凸边界 / 切图保证。
- **2015 年这一篇本身不是生产工具**（单 chart、比 ARAP 慢、最大例 2 万面 35 s）——它的价值在：① **能量**（SD → SLIM / libigl）；② **$t_{\max}$**（SLIM 的线搜索）；③ **「边界障碍 + 解析奇点」这套方法**被后续的**有保证工具**（SLIM 线搜索、无翻转网格改进、折叠修复）反复借用。
- **网格改进 / 变形**：只要能写出「三角形翻转即 $+\infty$」的能量，图 9 的着色 + 本文的奇点线搜索就能用在**翻面修复**（3D 体参数化/变形里的同一套）。
- **不适用**：运行时（UV 是离线资产）；多 chart 的 seam 选择与 packing（本文不动 seam）；「保证无重叠」的资产级自动验证（要另写检查）。

## Unreal Engine Relevance

- **UE 的 Static Mesh 自动 lightmap UV**（导入/构建时的 `Generate Lightmap UVs`，配合 Lightmap Resolution、Min Lightmap Resolution、Lightmap Coordinate Index 等参数）由引擎内置的 chart 切分 + 打包流程完成，**不采用本文的原型算法**（引擎内部实现未在本库核实）；但工程目标完全一致：**每个 chart 内不能有重叠（双射）、chart 要尽量少缝、缝要沿硬边**。
- **与 UE 工具链最接近的一处**：**几何修复 / UV 通道编辑**（Editor 的 UV 工具、Geometry Script、以及 `Unreal` 的「Check UV Overlap」类验证）——本文的方法论可直接映射为验收思路：**先保证「每个 chart 是双射」（本文），再检查「chart 与 chart 不重叠 / 打包效率」（本文不做）**。
- **与 Nanite**：Nanite 不走传统 lightmap UV（virtualized geometry + 自求交），但**虚拟纹理 / 材质烘焙**与**数据压缩**仍然受益于「无翻转、无重叠」的参数化——[[Symmetric Dirichlet Energy|SD 能量]] 与 $\alpha_{\max}$ 在今天的**离线 UV 生成器**里仍是在用的（具体商业 DCC 的实现未核实）。
- **一个可以立刻做的验证**：在 UE 里对一个带 lightmap 的 mesh 看 **UV 重叠**（`Lightmap UV` 通道）：如果重叠的岛是「重叠」而不是「翻面」，那正是本文说的「$E_D$ 管不了的那一半」——要解决得靠重新生成 / 手动挪岛。

## Technology Evolution

```text
2015  ★ Smith–Schaefer   ED(SD) + 边界障碍 EB + 解析奇点内点法（本页；自由边界、每步双射；CPU L-BFGS，单 chart）
2016  Kovalsky 等        AQP：固定 Laplacian 的二次代理（本库外）
2017  ★ Rabinovich 等    SLIM：同一 ED + 加权 2×2 proxy + 线搜索 → 470K 面 13.5 s；SD 的工业级求解器（本库）
2017  Shtengel 等        Composite Majorization（本库外）
2020  Du 等              LIM（本库外）
2021  Garanzha 等        Foldover-Free Maps in 50 Lines（本库外）
2026  ★ Zhu              NePO：同一 SD，GPU 无矩阵 + 学习 V-cycle + 逐顶点截断（本库）
```

**三条线从本文分出去**：① **能量** → SLIM / AQP / 复合 majorizer / NePO 的 SD 口径；② **线搜索** → SLIM 的全局 $\alpha_{\max}$ → NePO 的逐顶点 Local-LIT（GPU 上全局线搜索会锁全网格）；③ **边界障碍** → 自由边界双射的前提；2026 的 NePO 用「Planar-DAT 排斥势」处理边界（同一种思想的不同实现）。

## Relationships

### Based On

- **Tutte 1963 / Floater 1997**：合法初值（凸边界、正权、调和 ⇒ 双射）。
- **Pinkall–Polthier 1993**：$E_D$ 梯度第二项的 cotan 权。
- **Schreiner 等 2004**（inter-surface mapping）：相近的 symmetric stretch energy（形式同、面积权不同）——原文明确提及。
- **Forsgren 等 2002**：内点法框架；**Nocedal 1980**：L-BFGS；**Wolfe 1969**：线搜索条件（本文只在其上加了 $t_{\max}$ 的解析计算）。
- **Weber–Zorin 2014 / Lipman 2012 / Poranne–Lipman 2014 / Aigerman 2014**：明确写出「固定边界下局部单射」的前身。

### Extends

- **Zhang 等 2005（scaffold triangles）**：把「保证线搜索不交叉」从**充分的脚手架**换成**精确解析的奇点** ⇒ 步长不再过保守。
- **ABF++ / MIPS 的局部单射路线**：从「每个三角形不翻」推进到「**整张图双射**」。
- **「固定边界才保证双射」的路线**（Tutte / Lipman / Weber–Zorin）：把边界**放开**，让优化自己改。

### Contrasts

- **LSCM（Lévy 2002）/ ARAP（Liu 2008）**：$(\sigma_1-\sigma_2)^2$ 与 $(\sigma_1-1)^2+(\sigma_2-1)^2$ 在 $\sigma_1=0$ 仍有限 ⇒ **会翻面**（Fig 11 里两种都翻 / 重叠）。
- **图表切分法**（Lévy 2002、Zhou 2004、Sorkine 2002）：**改 seam / 加 chart**；本文不动 seam。
- **谱共形 / ABF++**：Fig 11 中**不保证双射**（ABF++ 恐龙一例侥幸）。
- **凸域线性方法**（Tutte / Floater、Weber–Zorin）：**边界固定 ⇒ 畸变大**（Fig 1 左）。

### Related

- **[[Symmetric Dirichlet Energy]]** —— 本文式 1 是它的定义来源；本页的「为什么翻面 $+\infty$」「口径 min 4」「梯度两项」都回到本文 §3.1。
- **[[Mesh Parameterization]]** —— 领域地图（保证对照表：无翻转 / 无重叠 / 边界不交）。
- **[[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)|Lévy et al. 2002（LSCM）]]** —— 共形线性路线，本文对照的前身与反例（有限能量 ⇒ 会翻）。
- **[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]]** / **[[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]** —— 同一个 SD 的两种工程化。

### Followed By

- **SLIM 2017**：把本文的 $E_D$ 变成**加权 proxy + 线搜索**（$\alpha_{\max}$ = 本文的 $t_{\max}$），把规模从 2 万面推到 2500 万面。
- **AQP 2016 / LIM 2020 / Garanzha 2021**：同一问题的另外几条求解路线。
- **NePO 2026**：GPU 无矩阵 + 学习预条件的 SD；**逐顶点截断**代替全局线搜索。
- **边界障碍思想**被后续的无翻转参数化 / 变形 / 网格改进沿用（库外）。

## Personal Knowledge State

`Normal`。

**Easy 入口**：

- 「UV 展开有两个病：**三角形翻面**（自己拧过去）和**整块叠到自己身上**」；
- 「翻面 = 能量无穷大 ⇒ 优化器不敢跨过去」；
- 「把两块边界**推开一点**就不会叠」——本文就是把这句话写成一个光滑的罚项。

**Normal 的核心四条**：

1. **双射 = 局部单射 + 边界不交**。能量管前者，$E_B$ 管后者；**局部单射推不出双射**（Fig 2 波浪圆锥）。
2. **$E_D$ 的两种形式**：$\sigma_1^2+\sigma_2^2+\sigma_1^{-2}+\sigma_2^{-2}=(1+\Delta_P^2/\Delta_U^2)(\sigma_1^2+\sigma_2^2)$，**min 4**；梯度 = 面积项 $(U_2-U_3)^\perp$ + cotan 项；允许的度量必须 $\sigma_1\to0\Rightarrow+\infty$。
3. **$E_B=\max(0,\epsilon/d-1)^2$**，$\epsilon$ = 3D seam 边长均值 /4；**局部支撑**是设计决定（省计算、不污染远处、可空间哈希）。
4. **内点法线搜索 = 解奇点**：式 4 的二次式最小正根；**三角形退化**与**边界边–顶点共线**共用一个方程；$t_{\max}$ 取最小 ⇒ **每步都是双射**。

**Hard**：

- 为什么 $E_B$ 用**边–顶点**共线（而非边–边相交）就足以抓住「第一次交叉」——需要「首次相交必有端点落在另一边上」的连续性论证；
- 边缘情形：二次式退化成一次 / 无正根 / 根时顶点落在线段外 / $t_{\max}=\infty$ 的截断；
- 式 3 的合成与对 $U_1$ 求导（乘积法则、$(U_2-U_3)^\perp$ 的来历、$\cot\theta_2$ 权如何从 $\Delta_P^2$ 的导数出来）；
- 「内点法」这个说法的严格含义（可行域开集 + 迭代保持在内部 + 步长到边界）以及跟 SLIM 的「$\infty$ 墙 + 回退线搜索」在数值上的差别；
- 为什么 $\epsilon$ 的选择（seam/4）会影响「允许的边界缝隙」与「远处被拖动的程度」——调节的是**障碍的支撑半径**。

## Learning Value

- **方法论（可迁移）**：「**把一个非局部约束写成局部支撑的光滑障碍**」+「**把线搜索从搜索变成解方程**」——这两招在几何处理的别处（自相交、折叠、无翻转变形、接触）一样用。
- **一句可以背下来的对照**：「**能量管局部、障碍管全局、内点法管路径**」——三者各回答一个问题。
- **读表**：Table 1 的 avg **一律升**、max **有升有降**（Horse 升、Head 降）——**双射的畸变代价不是单调的**；Fig 9 的着色图说明代价集中在原来重叠的那块区域，是**可解释**的。
- **与 2026 年的连线**：NePO 的 SD 就是这个 $E_D$（半口径）；NePO 的「逐顶点截断 = 对每个三角形解 $\det J(t)=0$ 的最小正根」**就是本文式 4**，只是把「全局取 min」换成「逐顶点取 min」以便 GPU 并行——**读 NePO 前先读本文 §3.3，省一半力气**。

## Visualization

![[Research/Files/Pictures/Smith 2015 — 图2 等距展开但非双射的波浪圆锥.png]]
**读图**：波浪圆锥（seam 蓝色，左）**等距展开、零误差**（右）——一个三角形都没翻，但边界绕回来压住自己 ⇒ **局部单射 ≠ 双射**。这是全文的动机图。（Fig. 2，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图3 三角形经刚体R与仿射phi映射到二维.png]]
**读图**：符号约定：3D 三角形 $P_1P_2P_3$ 先经刚体 $R$ 等距摊平，再经仿射 $\varphi$ 变成参数三角形 $U_1U_2U_3$——**$\varphi$ 线性部分的奇异值 $\sigma_1,\sigma_2$ 就是畸变的全部信息**。（Fig. 3，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图4 五种畸变度量仅优化ED的对照.png]]
**读图**：只用 $E_D$ 优化、换**五种度量**（共形 95.97 / MIPS 3.42 / maximal isometric 114.46 / isometric 125.62 / 本文 1.29 s，Cow）——**五种都局部单射（无翻面），但边界全都自交**（看棋盘格的边界）。说明「边界自交」不是某个度量的问题，而是「没人为边界负责」。（Fig. 4，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图5 加上边界障碍EB的五种度量.png]]
**读图**：同样五种度量**加上 $E_B$**（91.23 / 19.5 / 230.36 / 136.71 / 本文 3.63 s）——**全部变成双射**。共形反而变快（双射约束让它早停）。（Fig. 5，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图6 空间哈希查询边界障碍支撑.png]]
**读图**：$E_B$ 的局部支撑（蓝色）只覆盖离边界边 $\epsilon$ 以内；**黄色**顶点是可能落入支撑的候选；**棕色包围盒**是查询区域（边包围盒外扩 $\epsilon$）——空间哈希只在盒里找顶点。（Fig. 6，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图7 马模型无EB与有EB对照.png]]
**读图**：Horse（20636 顶点）：**上** = 只用 $E_D$，无翻面但**形状两处自叠**；**下** = 加 $E_B$，交叠消失。左起三个放大图是「无交 vs 有交」的局部对照（最左例里边界形成**复杂但不相交**的贴合曲线）。（Fig. 7，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图8 多边界与孔洞的图chart.png]]
**读图**：多边界 chart（眼睛是洞）：先把洞**任意三角化** → Tutte 初值（右上，临时三角形已删）→ 优化后（下）**三条边界曲线互不相交**；右下是其中一条边界曲线的放大。（Fig. 8，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图9 Triceratops误差着色对照.png]]
**读图**：Triceratops 按每三角形误差着色（色标 4–7）：**左** = 只有 $E_D$（原重叠区误差低），**右** = $E_D+E_B$ —— **重叠被推开的那块区域误差显著上升** ⇒ 双射的代价是**可定位**的。（Fig. 9，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图10 Hilbert曲线局部极小失败案例.png]]
**读图**：失败例：Hilbert 曲线绕圆柱——从 Tutte 出发的两个中间态（中）、**默认参数 49.6 s 的局部极小**（avg 13.238 / max 17.223）、**降容差再跑 8472.14 s** 的结果（avg 4.210 / max 4.213，几乎到全局最小 4 但卡住）。**非凸能量没有全局极小保证**。（Fig. 10，Smith & Schaefer 2015）

![[Research/Files/Pictures/Smith 2015 — 图11 与谱共形ABFpp ARAP对照.png]]
**读图**：与主流方法同题对比（左起：谱共形、ABF++、ARAP、本文）：**前三种都有折叠 / 重叠**（除 ABF++ 恐龙一例）；本文四例全部双射。下方是各自同一区域的放大。（Fig. 11，Smith & Schaefer 2015）

## Notes

- **入库日期 2026-12-20**（空窗日经典，缺口驱动：结清 [[Symmetric Dirichlet Energy]] 的 Learning Gap #1「Smith & Schaefer 2015 原文未读」）。
- **书目（Crossref 核验）**：Jason Smith、Scott Schaefer（Texas A&M University），*Bijective Parameterization with Free Boundaries*，**ACM Transactions on Graphics 34(4), pp. 1–9（SIGGRAPH 2015）**，2015-07-27，DOI **10.1145/2766947**，ISSN 0730-0301 / 1557-7368。PDF 自作者主页 `https://people.engr.tamu.edu/schaefer/research/bijective.pdf`（36,206,719 B，9 页）；全文 11 图（Fig. 1–11）已抽入 `Research/Files/Pictures/Smith 2015 — 图N …`，原文存 `Research/Files/PDF/Smith 2015 - Bijective Parameterization with Free Boundaries.pdf`。
- **⚠️ 库内纠错（重要）**：此前 [[Symmetric Dirichlet Energy]]、[[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]、[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]]、[[2026-12-19]] 把它记成《**Bijective Parametric Mappings with the Symmetric Dirichlet**》+ `arXiv:1502.03808`。实测 **arXiv:1502.03808 是 James 等《Gravitational Lensing by Spinning Black Holes in Astrophysics, and in the Movie Interstellar》**（天体物理 / 黑洞，完全无关）；本文**不在 arXiv**，也没有那个标题。今日已逐处改正——**以后再遇到库外引用，先核 arXiv 号再抄**。
- **命名**：原文把式 1 叫 **"our isometric distortion $E_D$"**，**没有用 "Symmetric Dirichlet" 这个词**；那是后来文献（SLIM 2017 一系）叫开的名字。相近形式见 Schreiner 等 2004 的 symmetric stretch energy（面积加权不同）。
- **口径**：$E_D$ 最小 **4**（$\sigma_1=\sigma_2=1$）；Table 1 的 avg 是**面积加权和再除以总面积**，max 是单个三角形最大值；**Table 1 只报 $E_D$**（即使优化时用了 $E_B$）。
- **Table 2 的列已核**：原表列序 **Method | Faces | Vertices | Boundary | Spec | ABF++ | ARAP | Ours $E_D+E_B$**（用 `.workbuddy/tmp/smith_table2_check.png` 逐格核对）；注意 **「Spec」= spectral conformal（Mullen 2008）**，不要误当 ARAP 的时间。
- **时间口径**：所有时间来自 **Intel Core i7-3770k 3.5 GHz**（单线程 L-BFGS）；原文承认「几乎总是比对照慢」——慢的代价换的是**保证**。
- **Fig 1 的 camel**：原文说「highly distorted parameterized camel」从 Tutte 逐步展开、**每一步都是双射**。
- **在库内的位置**：这是第 **100** 篇经典线论文中的「参数化/单射」支点（[[Mesh Parameterization]] 时间线 2015 节点此前空缺）；与 [[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]、[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 构成 SD 的「原始 → 工业级 → GPU」三段。
- **致谢存档**：Alla Sheffer 提供模型；NSF Career award IIS 1148976。
