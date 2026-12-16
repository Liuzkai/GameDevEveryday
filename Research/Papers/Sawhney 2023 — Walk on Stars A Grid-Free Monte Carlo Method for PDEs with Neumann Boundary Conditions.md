---
type: paper
title: "Walk on Stars: A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions"
authors: ["Rohan Sawhney", "Bailey Miller", "Ioannis Gkioulekas", "Keenan Crane"]
year: 2023
published: 2023-08
venue: "ACM Transactions on Graphics (TOG) 42(4), Article 1 (SIGGRAPH 2023)，20 页"
url: "https://arxiv.org/abs/2302.11815"
doi: "10.1145/3592398"
code: ""
project_page: ""
category: ["geometry-processing", "monte-carlo", "pde", "neumann-boundary", "boundary-integral-equation"]
importance: A
historical_importance: 4
game_relevance: 3
production_readiness: "Research（实现入口：作者维护的 FCPW 几何查询库已支持 Q.1–Q.4）"
user_level: Normal
status: unread
aliases: [Walk on Stars, WoSt, 星形域游走, 星形游走, Neumann 边界, 反射边界, star-shaped]
---

# Sawhney, Miller, Gkioulekas & Crane — Walk on Stars (2023)

> Carnegie Mellon University（Sawhney 兼 NVIDIA），`ACM TOG 42(4), Article 1`（SIGGRAPH 2023），DOI `10.1145/3592398`，20 页；arXiv `2302.11815v3`。**一句话：把 WoS 的「球」换成「星形域」，Neumann 边界第一次可以「不反射、不贴边、不分支」地走完。**

## TL;DR

**WoS 能成立，是因为 Dirichlet 边界给了游走一个「终止事件」；Neumann 边界是反射的，没有终止 —— 以前的办法是把游走「弹回去 / 拉回来」，于是贴边爬行、方差爆炸。这一篇不反射：把每一步的域从「球」换成「球 ∩ Ω 中包含 $x$ 的连通块」—— 一个以 $x$ 为星的星形域 $\mathrm{St}(x,r)$。**

- **一个 BIE 归纳三家**（Eq. 8）：$\alpha u=\int_{\partial A}[P_Cu-G_C\partial_nu]+\int_AG_Cf$。**BEM** 是 $A=\Omega,C=\mathbb R^N$；**WoS** 是 $A=C=B(x,r)$（球面上 $G_B=0$、$P_B=1/\lvert\partial B\rvert$，法向导数项直接消失）；**WoSt** 是 $A=\mathrm{St}(x,r)$、$C=B$。
- **为什么不用分支**：$\partial\mathrm{St}$ 分两块 —— **球面那块** $G_B=0$；**Neumann 面那块** $\partial u/\partial n=h$ 已知。**唯一未知的仍然只有 $u(z)$。**
- **一步 = 一次射线求交**：先在单位球面均匀采方向 $v$，沿 $x_k+r\,v$ 打一条射线，**首个交点**就是下一站（Eq. 19/20）。$P_B^{3D}(x_k,x_{k+1})=\dfrac{n_{x_{k+1}}\cdot(x_{k+1}-x_k)}{4\pi\lVert x_{k+1}-x_k\rVert^3}$ = 有符号立体角 = 渲染 LTE 的那一项（只多一个 0/1 的可见性）。
- **半径**：$r=\max\big(r_{\min},\min(d_{\mathrm{Dirichlet}},d_{\mathrm{silhouette}})\big)$。**$d_{\mathrm{silhouette}}$ = 到「可见性轮廓」的距离** —— 这就是「星形」的代价：为了不含回折的**暮光射线（crepuscular rays）**，球必须在轮廓处缩掉。靠 **SNCH**（带法锥的 BVH）做视锥-法锥测试。
- **无需水密**：四个几何查询（最近点 / 轮廓最近点 / 射线求交 / Neumann 面采样）都不需要 inside/outside ⇒ **裂缝、孔洞、自交都能算**。
- **两条边界行为的量化**：$r_{\min}=0.001/0.1/1$ → 平均步数 **253 / 115 / 29**（图 13）；纯 Neumann 用 Tikhonov ⇒ $\sigma=0.1/1/10$ 对应 **1890 / 189 / 19 步**（图 19）。
- **最该记的一句**：这一篇不是「又一种 WoS 变体」，而是**把「一步的域」从几何对象（球）变成算子对象（以 $x$ 为星的子域）** —— 此后 2026 的 **WoGLS**（相空间椭球）、**BoW**、**WoDS** 都在换这个域。

## Problem

**WoS 只解决了 Dirichlet 问题。** Neumann 边界（$\partial u/\partial n=h$）在概率上对应**反射布朗运动**：游走碰到边界被弹回域内。它没有「吸收」，于是没有自然的终止 —— 一条只碰反射壁的游走会永远走下去（图 2 右上）。

工程上既有的绕路都是「造一个终止」：

| 做法 | 怎么终止 | 代价 |
|---|---|---|
| **反射 + 偏移**（Mascagni & Simonov 2004；Maire & Tanré 2013） | 游走越过 Neumann 面后，沿内法向**拉回固定距离** | 离散化误差（偏移量）；**游走贴边爬行**（图 6）→ 方差大、步数多 |
| **SDE 离散** | 欧拉步 + 把越界点**投影**回边界 | 步长偏差；同样贴边 |
| **BEM** | 在边界上离散 + 解稠密线性系统 | 有网格、有装配、$O(n^2)$ |
| **Simonov 2008 / Ermakov–Sipin 2009** | 用 $B(x,d_{\mathrm{Dirichlet}})\cap\Omega$（**凸 Neumann 边界时**天然星形） | 只对凸 Neumann 成立 |

**真正的问题**：怎么在**任意非凸几何**上、**不建网格**、**不反射**地解混合 Dirichlet–Neumann 问题 —— 同时保住 WoS 的全部好性质（渐进、点求值、可并行、无离散误差）。

## Historical Context

```text
1956  Muller                    WoS：在球面上跳（Dirichlet）
1987  Costabel                  BIE 的一般框架（双面边界）
2001  Johnson & Cohen           SNCH：法锥加速轮廓查询
2004  Mascagni & Simonov        WoS + 反射偏移（Neumann 的第一次工程化）
2008  Simonov                   凸 Neumann 的 BIE 子域
2009  Ermakov & Sipin          同上，凸 Neumann
2010  Jacobs                    反射原理（半球采样的概率依据）
2013  Maire & Tanré             WoS 与反射边界
2018  Barill et al. / Estevez & Kulla   立体角 / NEE 加速
2020  Sawhney & Crane           WoS 进入图形学：BVH + ε 壳
2021  Sawhney                   FCPW：几何查询库
2022  Sawhney et al.            空间变系数（变换 + 屏蔽核）
2022  Qi et al.                 双向 WoS
2023  ★ Sawhney, Miller, Gkioulekas, Crane  Walk on Stars（本页）
        · BIE 统一（A=Ω/R^N → A=C=B → A=St, C=B）
        · 星形域 + silhouette ⇒ 一次射线求交、不分支
        · SNCH（视锥 × 法锥）；FCPW 四查询
  并发 Miller et al. 2023       Boundary Value Caching（复用边界值）
2023  Sugimoto et al.           Walk on Boundary（Robin）
2024  Miller et al.             Walkin' Robin（Robin 边界，SIGGRAPH 2024）
2026  Zhou et al. / Liao & Li   时间依赖、多查询耦合、相空间推广（本库多篇）
```

## Previous Work

- **边界积分与 BEM 一系**：Costabel 1987 的 BIE；Hunter & Pullan 2001 的推导；BEM 把 $\partial\Omega$ 离散成网格节点上的有限基函数。**它是本章的「对照组」：同一个 Eq. 8，只是选 $A=\Omega$、$C=\mathbb R^N$。**
- **WoS 一系**：Sawhney & Crane 2020（BVH、$\varepsilon$ 壳、无网格几何处理）、Sawhney et al. 2022（空间变系数）、Qi et al. 2022（双向）、Miller 2023（BVC）。
- **Neumann 的旧办法**：Mascagni & Simonov 2004；Maire & Tanré 2013；Simonov 2008；Ermakov & Sipin 2009。**共同点：用「偏移 / 反射」硬造一个终结点，或只在凸 Neumann 上有效。**
- **渲染的近亲**：立体角与 Poisson 核（Barill 2018；Feng 2023）；LTE 里的有符号立体角（Pharr 2016 Eq. 14.15）；NEE 的层次重要性采样（Estevez & Kulla 2018）；Veach & Guibas 1995（多重重要性）；SNCH（Johnson & Cohen 2001）。

## Core Idea

### ① 一个 BIE，三种选法（§3.3）

对任意 $A,C\subset\Omega$ 与 $x\in\mathbb R^N$：
$$\alpha(x)u(x)=\underbrace{\int_{\partial A}\Big[P_C(x,z)u(z)-G_C(x,z)\frac{\partial u(z)}{\partial n_z}\Big]\,dz}_{\text{边界项}}+\underbrace{\int_A G_C(x,y)f(y)\,dy}_{\text{内部项}},\tag{8}$$
其中 $\alpha=1$ 若 $x\in A$、$1/2$ 若 $x\in\partial A$、$0$ 若 $x\notin A$（Eq. 9）。**同一个式子，选不同的 $(A,C)$ 就得到一族方法**：

| 方法 | $A$ | $C$ | 结果 |
|---|---|---|---|
| **BEM** | $\Omega$ | $\mathbb R^N$ | 未知量 $u\vert_{\partial\Omega_N}$ 与 $\partial u/\partial n\vert_{\partial\Omega_D}$ 落在网格节点上，解稠密系统 |
| **WoS** | $B(x,r)$ | $B(x,r)$ | 球面上 $G_B=0$、$P_B=\frac{1}{\lvert\partial B\rvert}$ ⇒ **法向导数项消失**（Eq. 11），只剩「球面平均 + 内部源」 |
| **WoSt** | $\mathrm{St}(x,r)$ | $B(x,r)$ | 法向导数项**只在 Neumann 面那块**留下，而那里 $\partial u/\partial n=h$ 已知（Eq. 17） |

**WoS 之所以「无分支」**：Eq. 11 里只出现 $u(z)$；WoSt 保持同一个性质 —— 因为在球面那块 $G_B=0$，在 Neumann 那块导数是已知的 $h$。**「只需估计一个未知量」是这一族方法能 O(1) 每步的全部秘密。**

### ② 星形域：把「球」削成「以 $x$ 为星的块」（§4.1–4.2）

$$\mathrm{St}(x,r):=\text{球 }B(x,r)\cap\Omega\text{ 中包含 }x\text{ 的连通分量}.$$

**星形**的定义：从 $x$ 出发的任意射线只碰一次边界。$\partial\mathrm{St}$ 被分两块：**Neumann 面** $\partial\mathrm{St}_N=\partial\Omega_N\cap\partial\mathrm{St}$（带已知 $h$）与**球面** $\partial\mathrm{St}_B=\partial B\cap\partial\mathrm{St}$（带 $G_B=0$）。于是 Eq. 17：

$$\alpha(x)u(x)=\int_{\partial\mathrm{St}(x,r)}P_B(x,z)u(z)\,dz-\int_{\partial\mathrm{St}_N(x,r)}G_B(x,z)h(z)\,dz+\int_{\mathrm{St}(x,r)}G_B(x,y)f(y)\,dy.\tag{17}$$

**为什么星形 ⇒ 不分支**：每条从 $x$ 出发的射线只与 $\partial\mathrm{St}$ 交一次 ⇒ 下一站只有一个候选，不会出现「一个方向会穿到多个面片」的情形。

### ③ 一步就是一次射线求交（§4.4）

下一个游走位置的重要性采样密度用球的 Poisson 核（3D）：
$$P_B^{\mathrm{3D}}(x_k,x_{k+1})=\frac{n_{x_{k+1}}\cdot(x_{k+1}-x_k)}{4\pi\lVert x_{k+1}-x_k\rVert^3}.\tag{19}$$
**Eq. 19 = 立体角**。套一个变元替换：**在单位球面均匀采方向 $v$，从 $x_k$ 沿 $v$ 打射线，第一个交点就是 $x_{k+1}$** —— 这个「按方向采样」的密度恰好正比于 $P_B$（立体角）。**这正是渲染里 LTE 的那一项，只多了一个可见性 $V\in\{0,1\}$。** 因为星形，可见性恒为 1（沿任何方向都看得见第一交点）。

### ④ 为什么「朴素多交点」会炸（§4.4.1、Fig 7、Fig 14）

如果球里含有「回折」（非星形），一条射线可能与边界交多次：

- **在每个交点上估 $u$** ⇒ 递归分支，**指数爆炸**；
- **只随机挑一个交点** ⇒ 方差极大：要乘交点个数，且 Poisson 核沿射线**符号交错**（有正有负）；
- **只取第一个交点** ⇒ **有偏**（图 14 会炸）。

**修正**：把半径缩到「第一个交点之前不会再撞到别处」—— 即缩到 $r\le d_{\mathrm{silhouette}}$。**为了不让球碰到「轮廓」，宁可球变小。**

### ⑤ 半径三件套与轮廓距离（§4.4.2、§5.1）

$$r=\max\big(r_{\min},\ \min(d_{\mathrm{Dirichlet}},\ d_{\mathrm{silhouette}})\big).$$

- $d_{\mathrm{Dirichlet}}$：到 $\partial\Omega_D$ 的最近距离（WoS 的经典量）；
- $d_{\mathrm{silhouette}}$：到 **可见性轮廓** 的最短距离 —— 从 $x$ 看，哪些 Neumann 面片处于「侧面 / 背面」（轮廓边）？把它们「最接近 $x$」的那一个找出来。
- $r_{\min}$：**凹 Neumann 边界的兜底**（§4.4.3）。凹处轮廓距离趋于 0 ⇒ 球缩成一点 ⇒ 游走停滞。给一个地板，但**只采可见的 Neumann 部分**（隐含假设不可见处 $u=0$，图 10 左）⇒ 有一点偏差；在 $x\in\partial\Omega_N$ 处**改从半球采方向**（反射原理，Jacobs 2010）并且**抵消** Eq. 18 分母里的 $\alpha=1/2$（半球因子也是 $1/2$），在凸处无偏、凹处有小偏差（图 10 右）。

### ⑥ 轮廓查询靠 SNCH（§5.1）

**Spatialized Normal Cone Hierarchy**（Johnson & Cohen 2001）：BVH 每个节点存「AABB + 法锥」（轴 = 平均法线，半角 = 节点内法线与轴的最大夹角）。对查询点 $x$ 构造**视锥**；**当且仅当视锥与法锥里存在一对互相正交的方向**时，节点里才可能有轮廓 ⇒ 否则整棵子树跳过（图 12）。**这样轮廓查询不用逐个三角形访问** —— 只访问「可能含轮廓边」的节点。库：**FCPW**（Sawhney 2021）。

### ⑦ 估计器：两项 + 源项（§4.3、§4.5–4.7）

Eq. 18 的三项各采各的：
- **球面项**：下一站 $x_{k+1}$ 采自 $p_{\partial\mathrm{St}}$，带 $\hat u(x_{k+1})$；
- **Neumann 项**：**单独采** $z_{k+1}\in\partial\mathrm{St}_N$ 来自 $p_{\partial\mathrm{St}_N}$（§4.5 用层次重要性采样按 $\partial\Omega_N$ 上离 $x_k$ 最近的**自由空间 Green 函数** $G_{\mathbb R^N}$ 选子节点，仿 NEE 的加速），$\hat N=G_B(x_k,z_{k+1})h(z_{k+1})/(\alpha\,p)$；只有 $\lVert z-x_k\rVert<r$ 且不被遮挡才有效。
- **源项**：**复用同一个方向 $v$**，在 $[0,t_\partial]$ 上按 $G_B(x,\cdot)$ 采距离 $t_{\mathrm{source}}$，$\hat S=\lvert G_B\rvert f(y)$（$y$ 若落在 $\mathrm{St}$ 内）。
- 最终递归式（Eq. 21）：
$$\hat u(x_k)=\begin{cases}g(x_k), & x_k\in\partial\Omega_D^\varepsilon,\\ \hat u(x_{k+1})-\hat N+\hat S,&\text{其他}\end{cases}$$
- **为什么 Neumann 项要单独采**（附录 D）：若用同一个 $x_{k+1}$ 同时估 $u$ 和 $h$，被采到的 $x_{k+1}$ 落到 $\partial\mathrm{St}_N$ 上的概率只有它的立体角占比 —— 分母是 0/1 的指示，**产生偏**。分开采才无偏。
- **纯 Neumann**：解只确定到加性常数 ⇒ 用 **Tikhonov 正则**（$\sigma$ 项）把问题钉住；$\sigma$ 是屏幕参数（screened Poisson，权 $Q_{\sigma,B}\in[0,1)$，附录 A.2），也可以当俄罗斯轮盘赌的终止概率。**§3.4.2/§6.4 的折中**：**前 25 步不偏**，之后才切到 screened Poisson + 轮盘赌（图 19）。

**Algorithm 1 速写**（论文原文 30 行）：
```text
WalkOnStars(x, nx, onNeumann, ε, r_min):
  (dD, xD) ← DistanceDirichlet(x)
  if dD < ε: return g(xD)
  dS ← SilhouetteDistanceNeumann(x, dD)
  r ← max(r_min, min(dD, dS))
  v ← SampleUnitSphere(); 若 onNeumann: 采下半球（nx·v>0 就翻号）
  hit, p, np ← IntersectNeumann(x, v, r)      # 先试 Neumann 面
  if not hit: p ← x + r·v                     # 否则落在球面上
  z,pdf_z ← NeumannBoundarySample(x, r)       # 单独采 Neumann 项
  N̂ ← (有效 ? G_B(x,r)(x,z) h(z)/(α·pdf_z) : 0)
  t_src ~ G_B(x,r)(x,·)/|G_B(x,r)(x)|;  y ← x + t_src·v
  Ŝ ← (‖y−x‖ < ‖p−x‖ ? |G_B(x,r)| f(y) : 0)
  α ← onNeumann ? 1/2 : 1
  return WalkOnStars(p, np, hit, ε, r_min) − N̂ + Ŝ
```

## Technical Approach

**四个几何查询（§5）**：Q.1 $\partial\Omega_D$ 最近点；Q.2 $\partial\Omega_N$ 最近轮廓点（SNCH）；Q.3 对 $\partial\Omega_N$ 的射线求交；Q.4 $\partial\Omega_N$ 上的点采样。**都不需要「内/外」概念** ⇒ **无需水密**，可含裂缝/孔洞/自交（附录 B 给了开口域与双面边界条件的推广）。

**为什么不用 $x_{k+1}$ 去顺带估 Neumann**（附录 D）：会引入偏差（密度只有立体角占比）；**为什么只取第一交点必须先把球缩到 silhouette**（附录 C）：否则会漏掉 crepuscular rays 上的贡献，且那些点需要未知的 $\partial u/\partial n$。

## Key Contribution

1. **把「一步的域」从球换成星形域** $\mathrm{St}(x,r)=B(x,r)\cap\Omega$ 中的 $x$-连通块 —— 于是**反射边界不再需要「反射」**：游走照常「跳」，只是落点可能落在 Neumann 面上。
2. **BIE 的统一视角**：BEM / WoS / WoSt 都是 Eq. 8 的三种 $(A,C)$ 选择。**这一行表格是整篇最有教育意义的东西**。
3. **一步 = 一次射线求交 + 一次半球/法向采样**：把 Neumann 项与球面项分开估，保住「单一未知量」的无分支结构。
4. **$d_{\mathrm{silhouette}}$ + SNCH**：让「星形」在任意非凸几何上可判定、可加速。
5. **可见的「无网格」边界**：不水密、点云/SDF/网格可混用、可在 390 万边界元的 CT 扫描上直接算（图 1 吐司）。

## Why It Works

- **为什么「非反射」还能解 Neumann**：Neumann 条件在这一族方法里是**边界数据 $h$**，不是「游走规则」。只要 BIE 里那一项能采，游走完全不需要真的去反射。**反射只是「模拟布朗运动」的一种方式，而不是唯一方式。**
- **为什么只估计 $u$**：$\partial\mathrm{St}_B$ 上 $G_B=0$ 把 $\partial u/\partial n$ 干掉；$\partial\mathrm{St}_N$ 上 $\partial u/\partial n=h$ 是已知。**两个边界各交出一半的未知，合起来只剩 $u$。**
- **为什么一定要星形**：射线与 $\partial\mathrm{St}$ 若交多次，Poisson 核在那些交点上的**符号交错**（法线朝向有正有负），「随机挑一个」的方差随交点数线性增长，「全估」指数爆炸。
- **为什么半球采样抵消 $1/2$**：从球面均匀采是 $1/(4\pi R^2)$；从半球采是 $1/(2\pi R^2)$ 再加 $\alpha=1/2$ —— 两个 $1/2$ 恰好相消，**不然每碰一次 Neumann 面估计就乘 2**。
- **为什么 $r_{\min}$ 是必须的**：凹 Neumann 处的 silhouette 距离趋于 0（图 9），没有 $r_{\min}$ 的球会缩成一点 —— 游走停住。
- **为什么 FCPW 是「实现」而不是「附录」**：四个查询决定了这套方法的**工程成本**；Sawhney 2020 已经证明：在无网格方法里，几何查询是真正的性能瓶颈。

## Limitations

1. **Neumann 主导时游走很长**：孔洞/钥匙孔（Keyhole，图 21）里 WoSt 平均 **214 步 / 219 次反弹**（类比完美镜面房间，图 22）；作者明说这与路径追踪的「深路径」同病。
2. **无 NEE / 无重要性采样**：*"unnormalized forward estimator"* 没有做 NEE（与渲染不同），因此高方差；作者把「把渲染的方差缩减搬过来」列为 future work。
3. **轮廓查询是主导开销**：$d_{\mathrm{silhouette}}$ 要在 BVH 里做视锥-法锥测试；SNCH 靠 SAH 建树，性能有进一步优化空间。
4. **凹 Neumann 边界**：$r_{\min}$ 兜底有**小偏差**（视锥外的 $u$ 被当作 0）；半球采样在凹点也**有小偏差**。两种偏差量级都没有给解析界。
5. **纯 Neumann 的 Tikhonov 正则**：解只到加性常数；$\sigma$ 的偏差–方差折中（1890 / 189 / 19 步）靠手调；「前 25 步不偏」是折中不是定理。
6. **Robin 边界**不在本文（Eq. 23 写成未来工作；后来 Miller et al. 2024 Walkin' Robin 补上）。
7. **只可微性 / 无噪声**：没有讨论梯度；没有误差界（纯实验）。

## Game Development Relevance

**直接用法：没有运行时入口。** 这是无网格 PDE 求解器的方法论论文。

**能搬走的三条判据**：

1. **「边界条件不是几何，是积分里的一项」。** WoS 的球、WoSt 的星形域，本质都是「把 BIE 选一个能采的 $(A,C)$」。**遇到解不了的边界条件，先问「它在 BIE 里的那一项是什么、能不能采」** —— 而不是「能不能改游走规则」。
2. **「让游走回来不是靠反射，是靠把终止点放在面上」。** Neumann 墙上的未知量 $u(z)$ 本来就出现在 BIE 里 —— 不想要「反射」，就把它当成**采样的落点**。这条把「反射 / 贴边 / 偏移」三个工程包袱一次丢掉。
3. **几何查询决定可用性**：最近的几何处理都建在 FCPW / BVH 上；**「能不能算」=「你的几何查询支持不支持」**。这条判据在 [[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]] 已给出，在 WoSt 上第二次验证。

**潜在（未验证）**：薄壁器物内部的热/声场可以「按需只算几个点」；但该文无引擎集成、无 GPU 实现，**属推测**。

## Unreal Engine Relevance

无直接映射。可触达的是**离线/预计算**与**渲染的数学近亲**：Poisson 核的立体角项与 UE 光线追踪/路径追踪里的 **signed solid angle** 同源（见 [[Rendering Equation]]）；Neumann 边界在渲染里对应「漫反射边界 / 近黑体」，WoSt 的半球采样与反射原理与 [[Many-Light Rendering]] 的 NEE 加速思路一致。

## Technology Evolution

```text
轴一（域的演化）：球（WoS）→ 星形域（WoSt, 本页）→ 时空柱（Zhou 2026）→ 相空间椭球（WoGLS 2026）
轴二（边界条件）：Dirichlet → 混合 Dirichlet–Neumann（本页）→ Robin（Walkin' Robin 2024）→ 可微（2025）
轴三（几何查询）：最近点（2020）→ 最近点 + 射线求交 + 轮廓（2023）→ 三次曲线求交（2026）
```

**本篇的位置：轴一的第一次换域，也是轴二的第二次扩边界。** 以后每一代都把「域」换得更抽象（从几何形状到算子等值面），但「一步 = 采一个边界点、用核重加权」这个骨架从未变过。

## Relationships

### Based On

- **Muller 1956** —— 球面游走（库外）。
- **[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney & Crane 2020]]** —— 无网格几何处理、BVH、$\varepsilon$ 壳；本页的直接前身（同一作者）。
- **Costabel 1987** —— BIE 的解；**Hunter & Pullan 2001** —— BIE 推导。
- **Sawhney 2021（FCPW）** —— 四个几何查询的实现。
- **Johnson & Cohen 2001** —— SNCH 的前身。
- **Sawhney et al. 2022** —— 空间变系数（变换 + 屏蔽核）；本篇的 screened Poisson 用的是同一套核。

### Extends

- **WoS**：[[Walk on Spheres]] —— 「球」→「星形域」是同一个 BIE 的两种 $(A,C)$ 选择。
- **Simonov 2008 / Ermakov & Sipin 2009**：把「凸 Neumann 才成立的子域」推广到任意非凸（靠 silhouette）。
- **Mascagni & Simonov 2004 / Maire & Tanré 2013**：把「反射偏移」换成「星形域」，去掉贴边。

### Followed By

- **Miller et al. 2023（BVC）** —— 同期的缓存工作（并发）；**Sugimoto et al. 2023** —— Walk on Boundary；**Miller et al. 2024** —— Walkin' Robin（Robin 边界，SIGGRAPH 2024 最佳论文，库外）。
- **[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou et al. 2026]]** —— 时空柱：把 WoSt 的域推到时间。
- **[[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|Liao & Li 2026（WoGLS）]]** —— 把「星形条件」推广成**动理学星条件**（$n\cdot(z-x)\ge0$ 是其特例）。
- **[[2026-12-16-Liao — Constellations of Clusters Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers|Liao & Li 2026（Constellations）]]** —— 同族的最新一篇：不改域，改**联合分布**。

### Related

- **[[Kernel Truncation]]** —— 为什么「球面截断」是唯一无偏的选择（在球面上 $G_B=0$）；WoSt 的星形域是「截断面穿过 Neumann 面」的情形。
- **[[Linear Transport Theory]]** —— 「游走 + 边界命中」的两种讲法；Eq. 19 的立体角直接对应 LTE 的项。
- **[[Maximal Coupling]]（★ 今日新建）** —— 今天的另一篇论文的核心工具。
- **[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]]** —— 同一作者的上一站。

### Contrasts

- **与 BEM**：同一个 BIE，BEM 离散化边界 + 稠密线性系统；WoSt 无网格、点求值、只需四几何查询 —— 代价是**几何查询要贵得多**（BEM 的基函数是「便宜」的）。
- **与 WoS**：WoS 每步找**最近点**（$O(\log n)$）；WoSt 每步**射线求交 + 轮廓**（更贵，可能慢一档）—— 但能处理 Neumann，这是 WoS 做不到的。
- **与「反射偏移」**：不修改游走规则、不引入偏移距 ⇒ 无离散化偏差；代价是星形半径被 silhouette 限制（球更小 ⇒ 步数更多）。

## Personal Knowledge State

Current Level: **Normal**

- **Easy**：WoS 在球面上均匀跳；Dirichlet = 吸收、Neumann = 反射；BIE 是一类边界积分方程。
- **Normal（今天补的）**：同一 BIE 的三种 $(A,C)$ 选择（BEM / WoS / WoSt）；星形域 = $B(x,r)\cap\Omega$ 的 $x$-连通块；为什么 $\partial\mathrm{St}_B$ 上 $G_B=0$、$\partial\mathrm{St}_N$ 上 $\partial u/\partial n=h$ 让未知量只剩 $u$；$P_B^{3D}$ = 立体角；$r=\max(r_{\min},\min(d_D,d_{\mathrm{silhouette}}))$；$r_{\min}$ 与半球采样；四查询。
- **Hard**：crepuscular rays 为什么会造成偏差（附录 C）；SNCH 的视锥-法锥正交判据的推导；Tikhonov 正则与 screened Poisson 的关系；$Q_{\sigma,B}$ 的 Bessel 表达（附录 A.2）。

## Learning Value

1. **「换域不换法」是一个可复用的招式**：WoS 的「球」只是 BIE 里 $(A,C)$ 的一种选法；换成星形域，**算法骨架一行没改**。以后看到「某个方法只支持 X」，先问它是不是「换一个 $(A,C)$ 就行」。
2. **「不反射」的真义**：Neumann 条件在概率语言里是反射，在积分方程语言里是「已知的边界数据」。**换一种语言的代价是零**。
3. **星形的代价被名字掩盖了**：$d_{\mathrm{silhouette}}$ 与 $r_{\min}$ ——「星形」在非凸处会把球切小，步数变多。**任何「更一般」的推广都要找它藏起来的那个代价**（此文：几何查询更贵 + 凹处偏差）。

## Visualization

![[Research/Files/Pictures/Sawhney 2023 — 图1 烤面包机传热总览.png]]
**读图**：整页总览。**右下**是混合边界条件的热传递算例：**吐司面包 = Neumann**（绝热/弱导热）、**烤面包机的加热丝与腔体 = Dirichlet**（大的与小的值），在 CT 扫描的 **390 万边界元**上直接算，**不建体网格**；左下角是「辐射（光线追踪）」与「对流（walk on stars）」的合成。**（图 1，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图2 三种边界条件下的随机游走.png]]
**读图**：三种边界条件下的布朗游走示意。左上：碰 Dirichlet 就停（吸收）；下：Neumann 反射；**右上：只有反射边界 ⇒ 永远走不停**。**这就是 WoS 不能直接解 Neumann 的原因**，也是 WoSt 必须另造终止事件的那一句话。**（图 2，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图3 WoS与WoSt的域对照.png]]
**读图**：左：WoS 的球 —— 每一步以 $x$ 为心取最大内切球，在球面上跳；右上/下：WoSt 的星形域 —— 球被域边界截出一块，**边界分球面段与 Neumann 面段**；游走落到 Neumann 面上时直接在那里取值（不是反射回去）。**（图 3，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图7 多交点朴素策略与单交点WoSt.png]]
**读图**：左：若球里含回折，从 $x$ 出发的一条射线会与 $\partial(B\cap\Omega)$ 交多次，**朴素做法要在每个交点估 $u$（分支）或按有符号立体角随机挑**；右：WoSt 把 $B\cap\Omega$ 限制成**关于 $x$ 星形**，于是只会在**第一个交点**（$\partial B$ 内或在 $\partial\Omega_N$ 内）处取值 —— **没有分支**。**（图 7，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图8 星形区域示例.png]]
**读图**：若干 $\mathrm{St}(x,r)$ 的例子（2D）。**关键观察**：球 $B(x,r)$ 里不含 $\partial\Omega_D$；边界只由「可见的 $\partial\Omega_N$」与「球面的一部分 $\partial B$」拼成 —— **星形域这个名字就是从这些「星芒」形状来的**。**（图 8，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图13 最小步长对步数与误差的影响.png]]
**读图**：釉面杯上的 $r_{\min}$ 扫描（三档：0.001 / 0.1 / 1）。**步数 253 → 115 → 29**，**相对 RMSE 增大、相对时间大跌** —— $r_{\min}$ 比 $\varepsilon$ 更是那个该调的旋钮；作者默认 $\varepsilon=r_{\min}=0.001$（模型缩放到单位球）。**（图 13，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图16 与WoS和SDE的等时对比.png]]
**读图**：等样本与等时间的对比：WoSt（红）vs WoS + 离散反射（$\zeta=0.01$）vs SDE 步长 $l=0.0001$。**WoSt 显著更快、偏差更少**；WoS 反射有偏差累积 + 贴边短步；SDE 两侧都有偏差。**（图 16，Sawhney et al. 2023）**

![[Research/Files/Pictures/Sawhney 2023 — 图20 蜥蜴晒热与多材质边界.png]]
**读图**：蜥蜴（*anolis carolinensis*）在岩石上晒热。**左**：几何表示可以混用 —— 多边形网格（蜥蜴）与 SDF（岩石）；**右**：边界条件也可「无网格」地写 —— 蜥蜴贴图**控制 Neumann 吸收率**，不必把细节做成网格。**（图 20，Sawhney et al. 2023）**

## Notes

- **原文三处「反直觉」**：① **Neumann 边界不需要反射**（只要在 BIE 里采它）；② **为了星形，球要缩小**（$d_{\mathrm{silhouette}}$）；③ **Neumann 项必须单独采**（同一方向采会偏，附录 D）。
- **`Eq. 8` 那张表是全文的钥匙**：BEM / WoS / WoSt 是同一条式子的三个 $(A,C)$。**如果只记一句，记这一句。**
- **和 [[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]] 的关系**：2020 自己写「不做 Neumann/Robin」，并把「反射边界没有终止事件」列为两大自我设限之一；这一篇把那一条补上了（19 个月后）。**「上一篇自陈的缺口 = 下一篇的题目」是这条线最漂亮的地方。**
- **对 [[Kernel Truncation]] 的意义**：WoS 的「零残差」靠「在球面上 $G_B=0$」；WoSt 的截断面穿过 Neumann 面时「$G_B\neq0$」⇒ 需要正性证书 $n\cdot(z-x)\ge0$（该页的表中已有）。
- **一处要核的细节**：原文说「WoSt 也支持 screened Poisson，因为对应核只是乘一个 $[0,1)$ 的常数 $Q_{\sigma,B}$」；这是附录 A.2 的 Eq. 41/42。
- **与 2026 那几篇的接口**：WoSt 的 Eq. 19 是 [[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS]]「三次曲线求交」与「动理学星条件」的祖先；[[2026-12-16-Liao — Constellations of Clusters Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers|今天那篇]] 只改联合分布、不动域。
- **作者位置**：Sawhney（CMU + NVIDIA）；Miller、Gkioulekas、Crane（CMU）；**同一个 Crane 组的连续两代**（2020 → 2023 → 2024 Walkin' Robin）。
