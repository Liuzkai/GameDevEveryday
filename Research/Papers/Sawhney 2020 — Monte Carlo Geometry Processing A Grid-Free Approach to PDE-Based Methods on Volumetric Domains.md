---
type: paper
title: "Monte Carlo Geometry Processing: A Grid-Free Approach to PDE-Based Methods on Volumetric Domains"
authors:
  - Rohan Sawhney
  - Keenan Crane
year: 2020
published: "2020-07（SIGGRAPH 2020）"
venue: "ACM Transactions on Graphics 39(4), Article 123；18 页"
url: "https://www.cs.cmu.edu/~kmcrane/Projects/MonteCarloGeometryProcessing/paper.pdf"
code: "https://github.com/rohan-sawhney/zombie"
project_page: "https://www.cs.cmu.edu/~kmcrane/Projects/MonteCarloGeometryProcessing/"
category:
  - geometry-processing
  - monte-carlo
  - rendering
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: "Research（研究原型 zombie，C++ / CPU 线程；无 GPU、无引擎集成）"
user_level: Normal
status: unread
aliases: [Sawhney 2020, Monte Carlo Geometry Processing, MCGP, 无网格几何处理, zombie solver]
---

# Sawhney 2020 — 把"网格"这个前提拿掉

> Carnegie Mellon（Rohan Sawhney / Keenan Crane），SIGGRAPH 2020，TOG 39(4) Article 123，18 页。开源求解器 **zombie**（照 PBRT 的架构写的，C++，CPU 多线程）。
>
> **一句话**：几何处理里的 PDE 之所以贵，**主要不是贵在解，是贵在"为了解而必须先造一个体网格"**。这篇把那个前提整个拿掉——只在你要的那几个点上问值，几何接口从"射线求交"换成"**最近点查询**"，误差从"离散化误差"换成"**纯方差 + 一个 $\varepsilon$**"。
>
> 它是本库 [[Walk on Spheres]] 一页里标了三个月"**库外**"的那个源头；也是 2026 年 [[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS]] 全部推论的出发点。

## TL;DR

- **它做的事**：把 Laplace / Poisson / screened Poisson / biharmonic 四类**常系数线性椭圆 PDE** 的求解，重写成"一串随机游走 + 最近点查询"，并配齐了**导数估计、方差缩减、几何表示、可视化**四件套——**它是一篇"框架论文"，不是一篇"算法论文"**。
- **核心数字（同一只蚂蚁模型）**：FEM 需要先把 10M 三角形简化到 2M 才能网格化，**预处理 14 小时 / 30 GB**，得到 500k 顶点、其中**只有 47k 个内部节点**，之后求解本身只要 **13 秒**；Monte Carlo 侧 **0.4 秒建 BVH + 57 秒出 23k 像素的解**，内存约 **1 GB**。**注意这两笔账的口径不同，见下文"读法"。**
- **唯一的参数是 $\varepsilon$**（离边界多近就停）。它是**唯一的偏差来源**：$\varepsilon=10^{-1}\to10^{-6}$（缩小 $10^5$ 倍），每步数只从 **1.00 涨到 17.2**（$\times17.2$）——**这就是 $O(\log\frac{1}{\varepsilon})$ 的实测形状**。
- **梯度几乎是白送的**：$\widehat{\nabla u}(x_0)=\frac{n}{R}\hat u(x_1)\nu(x_1)$——同一条游走，终点值乘一个法向。Hessian 也只要再加一项，但要求源项的梯度已知。
- **控制变量互相喂养**：解的估计量用梯度的滑动估计做控制变量，梯度的估计量用解做控制变量——**平均误差降 5×（梯度）/ 7×（Hessian）**。
- **两处自我设限，恰好是后来十年的全部起点**：**不做 Neumann**（*we do not here consider Neumann boundary conditions*）；**不做曲面**（球面退出分布在曲面上不再均匀）。前者是 2023 年 Walk on Stars，后者是 Walk on Boundary。
- **最诚实的一句**：*Our current implementation is hence much slower than FEM for basic problems* ——**它赢的不是单点求解速度，是"端到端"与"任意几何"**。

## Problem

几何处理里绝大多数算法都要解一个 Poisson 型方程：**曲面重建、形状编辑、调和插值、测地距离、方向场、形变**。传统做法是 FEM：先把体/面离散成网格，装配刚度矩阵，解线性系统。

**成本的大头不在最后那步。** 论文开篇给的就是一只 10M 三角形的蚂蚁（Fijian *Strumigenys*）：

| 步骤 | FEM | Monte Carlo |
|---|---|---|
| 输入 | 10M 三角形边界（有洞、有自交） | 同左，**原样使用** |
| 预处理 | FastTetWild 网格化，容差 $5\times10^{-4}$ 才跑得动：**14 h / 30 GB**，输出 2M 三角形 | 建 BVH：**0.4 s** |
| 求解 | 500k 顶点（**内部节点 47k**）→ **13 s** | 23k 像素（**一张切片**）→ **57 s** |
| 内存 | 30 GB（网格化阶段） | 约 1 GB |

**这张表的关键不在比值，在"预处理"这一行**：网格化不是"一次性的准备工作"，它是**一个有它自己的容差、自己的失败模式、并且会破坏几何**的步骤。作者把容差从 $10^{-3}$ 收紧到 $10^{-4}$，FastTetWild **用了 22 GB、跑了 14 小时、最后没出网格**。

**另一个更隐蔽的损失**：网格化会**删掉小特征**。你用 FEM 解出来的场，已经不知道那些被简化掉的细节存在过。而 Monte Carlo 侧的 $\varepsilon$ **不会删掉特征**——它最多把特征"磨圆"，但**不会让它们消失**（因为总存在采样点落在那个特征的 Voronoi 区域里）。

## Historical Context

```text
1944  Kakutani       布朗运动 ↔ 调和函数：u(x) = E[g(首次出界的点)]
1956  ★ Muller       "在球面上跳"：连续 Monte Carlo 解 Dirichlet 问题
1969  Elepov–Mikhailov  泊松方程的游走估计（本文的源项估计器出处）
1984  Goral et al.  辐射度（FEM 式全局光照）
1986  ★ Kajiya       渲染方程 + 路径追踪（Monte Carlo 取代有限元）
2012  Binder–Braverman  证明 WoS 到 ε 壳的步数是 O(log 1/ε)
2020  ★★ Sawhney & Crane  把 WoS 带进几何处理，并补上导数/方差/几何/可视化
```

**论文自己画的类比是最有价值的一句**：*Photorealistic rendering experienced an analogous development around the 1990s: finite element radiosity gave way to Monte Carlo integration of the light transport equation.*

> **渲染在 1990 年代走的那一步，几何处理在 2020 年走了一遍。** 两次的动机都一样：**不是为了更准，是为了"任意几何"**——辐射度要网格，路径追踪只要射线求交；FEM 要体网格，WoS 只要最近点。

**为什么之前没人做**：这类方法早就在别处用过（分子动力学、集成电路、多孔介质、静电学），但那些场景**不需要处理"脏几何"、不需要估计导数、不需要可视化**。**本文补的是"几何处理需要而其它领域不需要"的那部分。**

## Previous Work

| 路线 | 做法 | 为什么在这里不够 |
|---|---|---|
| **FEM / BEM** | 离散空间（体网格 / 边界元）后解线性系统 | 网格化本身就是瓶颈；脏几何要先修复；容差收紧会爆炸 |
| **网格上的 WoS 变体** | 在规则格子上做随机游走 | 引入空间与时间离散化——把 MC 的优点（无偏、无网格）丢掉了 |
| **已有 WoS 应用**（分子动力学 / 电路 / 多孔介质） | 只在单点上求值 | 没有导数、没有方差缩减、没有可视化，也不处理破损几何 |
| **体素 / 规则网格上的扩散** | 离散化后迭代 | 分辨率与内存绑定；小特征被体素吃掉 |

**本文的取舍很明确**：**只做常系数线性椭圆算子**，换来的是一整套"没有离散化"的性质——**误差里没有离散化项，只有方差和 $\varepsilon$**。

## Core Idea

### ① 两种刻画，同一条递归

![[Research/Files/Pictures/Sawhney 2020 — 图4 同一条递归的两种刻画.png]]
**读图**：左边 **Kakutani 原理**——$u(x)$ 等于"从 $x$ 出发的布朗粒子第一次撞到边界那一点"的边界值的期望；右边 **中值性质**——$u(x)$ 等于 $u$ 在**任意**包含于域内的球面 $\partial B(x)$ 上的平均值。**下面两张小图是同一件事的两种画法**：左下的白线是真实布朗路径（会无限折返），右下的曲面是"球面上采一点"这一个动作。**两种刻画给出同一个递归**：$u(x)=\mathbb E[u(x_1)]$，$x_1$ 在球面上。**这就是"跳一步"的全部合法性来源。**（图 4，Sawhney & Crane 2020）

### ② 球为什么是免费的

![[Research/Files/Pictures/Sawhney 2020 — 图3 球面游走的一串球.png]]
**读图**：$x_0\to x_1\to x_2\to\cdots\to x_k$，每一步的球是**以当前点为心、以到边界的最短距离为半径的最大内切球**；一旦进入 $\partial\Omega_\varepsilon$（虚线）就抓最近点 $\bar x_k$ 的边界值。**注意球是"缩着走"的**——越靠近边界球越小，这就是"小特征方差爆炸"的几何来源。**整张图只需要一种几何查询：最近点。**（图 3，Sawhney & Crane 2020）

**从球心出发的布朗运动，首次穿出球面的位置在球面上是均匀分布的。** 这句话让"一步"退化成"球面上均匀采一点"——**不需要算 Poisson 核、不需要重要性采样、不需要拒绝**。而当球取"最大内切球"时，步数是 $O(\log\frac{1}{\varepsilon})$（Binder–Braverman 2012）。

### ③ 唯一的参数，也就是唯一的偏差

$$\hat u_0(x_k):=\begin{cases}g(\bar x_k), & x_k\in\partial\Omega_\varepsilon\\ \hat u_0(x_{k+1}), & \text{otherwise}\end{cases}$$

**这个估计器在 $\varepsilon\to0$ 时无偏；有限 $\varepsilon$ 时，偏差来自"边界条件被提前 $\varepsilon$ 施加"。** 作者没有去消这个偏差（Green 函数首达法可以做到，但每步要解一个积分方程，太贵），而是给了一个**工程答案**：$\varepsilon$ 取小一点，因为它几乎不要钱。

![[Research/Files/Pictures/Sawhney 2020 — 图14 停止容差 ε 与每步数.png]]
**读图**：六格是同一个域、同一批采样点，只改 $\varepsilon$。**左上（$\varepsilon=10^{-1}$）已经退化成"最近点插值"式的 Voronoi 图样**——偏差肉眼可见；右下（$\varepsilon=10^{-6}$）细节完全出来。**关键在每格下面的 `steps/walk`**：$1.00\to1.05\to3.08\to10.5\to13.8\to17.2$。**$\varepsilon$ 缩小十万倍，每步数只涨十七倍。** 这就是"$\varepsilon$ 可以随便取小"的定量理由。（图 14，Sawhney & Crane 2020）

### ④ 四个方程，一套模板

| 方程 | 估计器怎么改 |
|---|---|
| $\Delta u=0$ | 基准：跳球，抓边界值 |
| $\Delta u=f$ | 每步在球内**加采一点**估源项：$+\lvert B(x_k)\rvert f(y_k)G(x_k,y_k)$ |
| $\Delta u-cu=f$ | 把 $G$ 换成 Yukawa 势 $G_c$，再乘一个与维数有关的权重 |
| $\Delta^2u=0$ | **嵌套**：把 $v:=\Delta u$ 当另一个 Laplace 问题在每步里解 |

**biharmonic 的朴素嵌套是 $O(SN^2)$**（外层每条游走里再跑一整条内层游走）。作者的改法是 **tree walking**：内层不再独立游走，而是**接到外层已有的路径上**——从 $y_i$ 跳一步到 $x_i$，然后**沿用外层从 $x_i$ 到 $x_k$ 的那条路**取边界值。相关性变强，但**同等算力下方差更低**。

### ⑤ 导数：顺手的副产品

$$\nabla u(x)=\frac{1}{\lvert B(x)\rvert}\int_{\partial B(x)}u(y)\,\nu(y)\,dy
\quad\Longrightarrow\quad
\widehat{\nabla u}(x_0)=\frac{n}{R}\,\hat u_0(x_1)\,\nu(x_1)$$

**同一条游走，终点值乘一个法向，就是梯度。** 这就是"求解器自带导数"——而 FEM 要另外装配一个质量矩阵再解一次。

Hessian 也有闭式，但**要求源项的梯度已知**（否则 $\nabla^2G$ 里的 $\delta$ 项会被漏采）。这是全文最实在的一处限制。

### ⑥ 方差缩减：让两个估计量互相做控制变量

- **解的控制变量**：用梯度的滑动估计 $\nabla u^{i-1}(x_0)$ 去减掉一阶项（它在球上积分为零，**期望不变**）；
- **梯度的控制变量**：用解的滑动估计去减掉 $\hat u_0(x_1)$ 的漂移（$\nu$ 在球面上积分为零，**期望同样不变**）。

**两者互相喂养**：解更准 ⇒ 梯度的控制变量更准 ⇒ 梯度更准 ⇒ 解的控制变量更准。实测**梯度平均误差降 5×、Hessian 降 7×**。

其余三件：**Green 函数的重要性采样**（Ulrich 极坐标法）、**点源/曲线源的按需采样**（把 $\delta$ 当密度，直接取那一点）、**多重要性采样**（源与核两套密度）。

### ⑦ 几何：只要能算最近点，什么都能解

- **多边形汤**：不修洞、不自交——按"外部问题"解（俄罗斯轮盘赌终止）；
- **隐式曲面 / CSG**：$SDF$ 直接给距离，布尔运算是 $\min$ / $\max$；
- **NURBS / 细分曲面**：解析距离；
- 统一抽象只有一句：**"这块几何到点 $x$ 的最近距离是多少"**。

## Technical Approach（工程侧）

`zombie` 的架构照 PBRT 写：`Shape` 换成"能算最近点的几何"，`Integrator` 换成"游走估计器"，`Sampler` 换成"球面/球内采样 + 重要性采样"，`Film` 换成"点/切片/等值面的可视化缓冲"。

**可视化本身是性能问题**：论文给了插值（Poisson disk 采样 + MLS）、自适应采样（邻域方差超阈值就加密）、渐进式预览、区域兴趣（只算一个切片）、以及**把 MC 渲染的去噪器直接搬过来**（Intel Open Image Denoise）。

## Key Contribution

1. **一个完整的"无网格 PDE 求解器"框架**：估计器 + 导数 + 方差缩减 + 几何 + 可视化，**缺一件都不成体系**。
2. **把"离散化误差"从误差预算里删掉了**：剩下的只有方差与 $\varepsilon$。**这条性质比任何加速比都重要**——它意味着"多算就是更准"，没有收敛到错误答案这回事。
3. **输出敏感（output sensitivity）**：只在你关心的点上求值，不做全局解。**这是 FEM 结构上做不到的事**（它必须先有全局解才能插值）。
4. **几何鲁棒性**：不要求水密、可定向、无自交；**小特征不会被删掉**。
5. **一个诚实的负结果**：单点求解比 FEM 慢得多，慢在"最近点查询"这个基础件没人为它做过优化。

## Why It Works

**为什么"没有离散化"能成立**：因为离散的不是方程，是**解的概率表示**。$u(x)=\mathbb E[g(X_\tau)]$ 是精确等式；Monte Carlo 只是在估这个期望。**所以误差只有统计误差**（加上 $\varepsilon$ 那一项）。

**为什么代价是几何查询**：每一步做两件事——**算距离**（几何）、**采方向**（解析）。方向采样是免费的（球面均匀），**距离查询才是每一跳的真实成本**。作者自己点破：Embree 每秒能做的**射线**查询是它**最近点**查询的 **20–200 倍**——"这两个查询的结构极其相似"。

> **这就是 2020 与 2026 之间那条线的接缝**：算法层早就通了，卡住的是**最基础的那个几何查询没有被工业化**。

## Limitations

- **不做 Neumann / Robin**：只处理 Dirichlet。反射边界没有"终止事件"，WoS 的框架里没有对应物——**这一条是 2023 年 Walk on Stars 的全部动机**。
- **不做曲面（shell）问题**：原文给了精确的理由——**在曲面上，从球心出发的随机游走退出点不再均匀分布**（球与曲面的交界面不再是"测地"意义上的球）。**这一条是 Walk on Boundary / 后续曲面工作的起点。**
- **单点求解慢于 FEM**：*our implementation is hence much slower than FEM for basic problems (e.g., computing all nodal values on a coarse tet mesh)*。赢的是**端到端**和**任意几何**。
- **原型级实现**：CPU 多线程、非向量化 BVH、无 GPU。**作者自己说"还有 20–200 倍的空间"。**
- **Hessian 依赖 $\nabla f$**：黑盒源项估不了二阶导。
- **插值引入偏差**：点值无偏，但把稀疏点插成一张图会有偏（MLS 只能保证一致性）。
- **对比不公平是作者主动承认的**：FEM 求解 13 s vs MC 57 s，但**两者覆盖的范围不同**（全体积 47k 节点 vs 一张切片 23k 像素）。**"14 小时 vs 1 分钟"是端到端账，"13 秒 vs 57 秒"才是求解账。**

## Game Development Relevance

**没有直接的产品级用法（这是 2020 年的研究原型），但有四条判断可以立刻用**：

1. **"预计算"和"求解"要分开记账。** 烘焙管线里最贵的常常不是解方程，是**把资产变成能解方程的形状**（体素化、UV 展开、网格修复）。**任何"必须先转换格式"的步骤，都值得问一次：能不能不转？**
2. **输出敏感 = 只算你要的那几个探针。** 如果只需要 200 个光照探针的值，全局解里其余部分全是浪费。**这条判据与实时 GI 的探针化是同一个思路**（见 [[Real-Time Global Illumination]]）。
3. **"误差只有方差"意味着可渐进。** 随时可停、随时可加——这正是渐进式渲染的交互模型（[[Amortization Gap]] 里那条"每点独立、无摊销"的另一面）。
4. **几何查询的工业化程度决定算法能不能落地。** 射线求交有 RTX、有 Embree、有四十年优化；**最近点查询什么都没有**。**同一个算法，换一个基础件就可能快两个数量级**——这是选型时最容易忽略的一层。

## Unreal Engine Relevance

- **Lightmass / 体积光照贴图**：本质都是"在几何上解一个椭圆方程"，且**都要先离散**（光子映射 + 辐照度缓存 / 体素化）。本文给出的是"不体素化"的一条替代路线，代价是噪声与查询成本。
- **距离场（Mesh Distance Fields）**：UE 已经有全局 SDF，**"最近点查询"这个基础件其实存在**——这是本文方法在引擎里最现实的一块土壤（**推测，未验证**）。
- **不适用**：需要每帧全场更新的场合（动态风场、流体）——WoS 没有摊销，全场求值等于全场重算。

## Technology Evolution

| | 有限元那一侧 | 蒙特卡洛那一侧 | 换过去买到了什么 |
|---|---|---|---|
| 光照 | 辐射度（Goral 1984） | 路径追踪（Kajiya 1986） | 任意几何、任意材质、渐进 |
| 几何 PDE | FEM / BEM | **WoS（本文）** | 任意几何、无网格、输出敏感 |

**这张表是本文最想让人记住的东西**：两次换轨**不是"更准"，是"更自由"**。而两次都付出了同一个代价——**噪声**，以及**一个必须被工业化加速的几何查询**（射线 / 最近点）。

## Relationships

### Based On

- **Kakutani 1944** —— 布朗运动与调和函数的等价；全部概率解释的根。
- **Muller 1956** —— "在球面上跳"这个方法本身。
- **Elepov & Mikhailov 1969** —— Poisson 方程的游走估计（源项那一项）。
- **Binder & Braverman 2012** —— 步数 $O(\log\frac{1}{\varepsilon})$ 的证明；本文 $\varepsilon$ 可任意小的理论依据。

### Extends

- **把 WoS 从"单点求值技巧"扩成"几何处理框架"**：导数、方差缩减、几何表示、可视化四件套。
- **把 MC 渲染的整套工具箱平移过来**：控制变量、重要性采样、MIS、俄罗斯轮盘赌、渐进式、去噪。

### Related

- **[[Walk on Spheres]]** —— 家族主页；本页是它的"库外源头"转正。
- **[[Linear Transport Theory]]** —— 同一个随机游走在两个域里（输运 vs 椭圆）。
- **[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou 2026]]** —— 加时间预算。
- **[[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS 2026]]** —— 换算子（相空间）。
- **[[Kernel Truncation]]（今日新建）** —— 本文的球面截断 + $\varepsilon$ 壳是该页的第一格。
- **[[Amortization Gap]]** —— WoS 的"每点独立、无摊销"正是那条缺口的极端形态。

### Followed By

- **Sawhney et al. 2022** —— 变系数（步长按系数调）。
- **[[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Sawhney et al. 2023《Walk on Stars》]]** —— Neumann 边界（星形域；2026-12-16 入库）。
- **Miller et al. 2023 / Bakbouk & Peers 2023 / Zhou 2025** —— 三类缓存。
- **Miller et al. 2024《Walkin' Robin》** —— Robin 边界。
- **Sugimoto et al. 2023** —— Walk on Boundary（曲面 PDE）。
- **Bao et al. 2026 / Zhou et al. 2026 / Liao & Li 2026** —— 时间维与相空间。

## Personal Knowledge State

Current Level: **Normal**

- **Easy**：为什么要无网格（体网格贵且脆）；WoS 一句话；BVH 加速几何查询。
- **Normal（今天补的）**：$\varepsilon$ 是唯一的偏差且代价是 $\log\frac{1}{\varepsilon}$；梯度是顺手副产品；"预计算 vs 求解"是两笔账；输出敏感是 FEM 结构上做不到的。
- **Hard**：Malliavin  calculus 推 Hessian；$\varepsilon$ 壳偏差的严格界；tree walking 的相关性分析。

## Learning Value

**三条能搬走的判据**：

1. **先问"这个问题的成本在哪一步"，再问"能不能换一种表述把这一步删掉"。** 本文删掉的是"网格化"，不是"求解"。
2. **一个方法"唯一的参数"就是它"唯一的偏差"。** 找到那个参数，就找到了精度上限；再看它的代价曲线（这里是 $\log$），就知道该不该取小。
3. **把误差拆成"方差 + 偏差"两块，分别记价。** 方差可以加钱买（多采样），偏差不能（只能改结构）。**这条拆法适用于所有采样类系统。**

## Visualization

![[Research/Files/Pictures/Sawhney 2020 — 图1 FEM 与蒙特卡洛的端到端对照.png]]
**读图**：左一是表面细节（左下角放大可见三角网格），左二是**内部结构**（半透明，这才是体网格难的地方），右二是 Monte Carlo 的**预览**（几十秒，噪声明显但结构已在），右一是渐进精化后的结果。**注意右侧两张是"切片"而不是全体积**——这正是与 FEM 那 47k 内部节点"口径不同"的地方。（图 1，Sawhney & Crane 2020）

## Notes

- **一处容易记错的数字**：14 小时是 **FEM 的预处理**，13 秒才是它的**求解**；57 秒是 **MC 的求解**（23k 像素、一张切片），0.4 秒是它的预处理。**把 14 小时和 1 分钟对比是"端到端 vs 端到端"，合法；但别说成"FEM 要算 14 小时"。**
- **"$O(\log 1/\varepsilon)$" 的实测形状**：$\varepsilon$ 缩 $10^5$，步数涨 $17.2$ 倍。$\log(10^5)\approx11.5$，两者同量级——**这条曲线是本文最该记的一张图**。
- **一处结构性缺口**：本文只做**体**问题。曲面问题被明确排除，理由是"球面退出分布在曲面上不均匀"。**这句话在 2023 年之后被三种办法绕开**（星形域、边界积分、多面体近似），但**没有一种是把"均匀"找回来的**——都是换一个能采样的测度。**这个观察与今天的 [[Kernel Truncation]] 是同一件事。**
- **与今天前沿的接缝**：WoGLS 把"球"换成"相空间椭球"，而它的零残差论证正是本文 §2.2 那句"减一个常数"的推广。**六年之后，同一句话要解一个 ODE 才成立。**
