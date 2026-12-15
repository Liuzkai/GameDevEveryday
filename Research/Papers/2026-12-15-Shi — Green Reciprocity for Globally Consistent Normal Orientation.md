---
type: paper
title: "Green Reciprocity for Globally Consistent Normal Orientation"
authors: ["Zuoqiang Shi"]
year: 2026
published: 2026-12-14
venue: "arXiv preprint arXiv:2612.17375v1 [cs.GR]，24 页（ACM 稿式，未标 venue）"
url: "https://arxiv.org/abs/2612.17375"
doi: ""
code: ""
project_page: ""
category: ["geometry-processing", "normal-orientation", "potential-theory", "inverse-problem", "surface-reconstruction"]
importance: A
historical_importance: 3
game_relevance: 3
production_readiness: Research
user_level: Normal
status: unread
---

# Shi — Green Reciprocity for Globally Consistent Normal Orientation (2026)

## TL;DR

**把「哪边是外」从图上的二元标记换成 $\Sigma$ 上一个任意光滑向量场 $m$，用两条线性积分约束把它钉死——答案是唯一的 $\nu$，而且只需要 $L+3$ 个探针的信息量（$L$ = 最大边界嵌套深度）。**

- **未知量被放到最大**：$m\in C^\infty(\Sigma;\mathbb R^3)$，**不要求单位长、不要求垂直于曲面**。两条约束（边界 Gauss 恒等式 + 弱反对称的 Green 互易）之下，「它是单位外法线」是**结论**，不是假设。
- **两条约束**：Gauss 恒等式 $p.v.\int_\Sigma \nabla_y G(x,y)\cdot m(y)\,dS_y=-\tfrac12$ 负责选「朝外」（符号约定本身就是取向）；Green 互易 $B_m(\rho,\eta)=0\ \forall\rho,\eta$ 负责把剩下的自由度全部去掉。
- **信息量是 $L+3$，计费的是深度不是个数**：全互易条件无穷多，压缩成 $L$ 个「阈值探针」（逐层消掉法向系数 $a$）加 3 个坐标探针（消掉切向场 $\tau$）；**同一深度加十个空腔不增加探针**。$L=1$（外连通）→ 4 个，$L=2$（带空腔）→ 5 个，一般 $L+3$。
- **扰动数据**：可解 = 落在显式边界算子的值域里（不是「残差小」）；同一个 $L+3$ 切片重构出唯一候选，其余无穷多数据变成精确一致性检验；在可容许值域上逆是几何依赖的 Lipschitz 连续。
- **冷水**：**全文零离散化、零实验**（作者原话 *"Discretization and numerical solution are deliberately left to future work"*），而且明写离散系统不一定继承这些性质；光滑、有限拓扑、无自交的边界是本定理的前提。

![[Research/Files/Pictures/Shi 2026 — 图1 三种拓扑与所需探针数.png]]
**读图**：三个二维示意——左：分离的物体（外连通，$L=1$）→ **4 个探针**；中：带两个空腔（$L=2$）→ **5 个**；右：三层嵌套（$L=3$）→ **6 个**。上面的等式是全文主定理：**Gauss 恒等式 + Green 互易 ⟹ 外法线**。**看点是「空腔个数不改变数字」**——中间图里两个空腔仍只要 5 个探针，因为一个阈值探针 $\chi_2$ 同时管所有同层空腔；右图只是嵌套深了一层，才多要一个。（Fig. 1，Shi 2026）

## Problem

**一句话**：局部几何给的是法线的**线**（无向），不是它的**方向**；把方向在整个曲面上一致地定下来（而且要定「对」——朝外），就是这个问题。

**输入是什么——本篇最容易被误读、也最要紧的一点**：**边界 $\Sigma$ 已知且光滑**（有限个闭合连通 $C^\infty$ 嵌入曲面的并），未知的只是 $\Sigma$ 上的一个向量场 $m$。所以它问的不是「从点云怎么重建」，而是（原文 §1）：

> *"Can we formulate a mathematical model to uniquely solve the outward normal, how much information is needed, and how stable is the inverse?"*

**它为什么值得单独成篇。** 库内此前的所有朝向解法都在同一个问题上打转：**给定离散输入，怎么算**——[[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] 是图上二元标记（MAX-CUT，NP-hard），[[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] 是绕数求和，2022 之后是一串全局约束 / 学习式方法。**没有人问过：在连续世界里，「外法线」到底被什么信息唯一决定、需要多少、稳不稳。** 本文就是这四问的答卷：**识别性 / 有限信息 / 精确可解性 / 稳定性**。

## Historical Context

```text
1992  Hoppe：图传播（离散；MAX-CUT ⇒ NP-hard；只要「相对一致」）
2006  Poisson：全局解泊松方程（吃已定向法线；等值面均值让符号整体无关）
2013  Jacobson：广义绕数（阈值 0.5 ⇒ 必须【绝对朝外】）
2018  Barill：快速绕数（放弃连通性换 O(log m)，定义推到点云）
  ↓   ——  从「怎么算一个朝向」转向「朝向被什么信息决定」  ——
2022  Lin 等：Gauss 重建（把 Gauss 公式参数化）
2023  Xiao 等：Poisson 等值面约束；Xu 等：绕数场正则化
2024  Liu 等：边界积分；Gotsman–Hormann：Stokes 线性约束；Huang 等：随机目标；Lin 等：绕数法向一致
2025  Ma 等：Gauss 重建的各向异性/对流扩展；Fu 等：Delaunay 图最小二乘
2026  G3R（Wu–Xiao–Chen，SIGGRAPH 2026）：Green 第三恒等式
2026 ★ 本文：Green 第二恒等式（互易）＋ Gauss 公式 ⇒ 连续适定性理论
```

**这条时间线的形状**：1992–2013 在造**表示**（距离 / 绕数 / 指示函数），2022 以后在造**约束**（Gauss、winding、Stokes、边界积分）。本文把约束写成无穷维线性系统，然后问它的核（唯一性）、信息量（压缩）、值域（可解性）与条件数（稳定性）。**从「算法」换成了「反问题」。**

## Previous Work

原文 §2 把同一条线上的人分四类，各自缺什么很清楚：

| 类别 | 代表（原文引用） | 做法 | 没回答的 |
|---|---|---|---|
| **局部估计 + 符号传播** | Hoppe 1992；PCPNet / DeepFit / AdaFit 等局部法线网络 | 先估无向法线，再在图上传播符号 | *局部精度*与*全局符号一致*是两个逻辑问题；没有唯一性可言 |
| **全局隐式 / 势论** | Poisson 2006；广义绕数 2013 | 用体积分把朝向变成场的问题 | 都是**算法**；<br>不回答「连续系统是否唯一识别目标」 |
| **朝向专用的全局约束** | Lin 2022（Gauss 重建参数化）/ Xu 2023（绕数正则）/ Xiao 2023（Poisson 等值面约束）/ Liu 2024（边界积分）/ Gotsman–Hormann 2024（Stokes 线性约束）/ Huang 2024（随机目标）/ Lin 2024（绕数法向一致）/ Ma 2025a,b（Gauss 扩展）/ Fu 2025（Delaunay 图最小二乘） | 各自造一个约束 / 目标 | 同一个问题：这些约束里**哪几条真的够**、够到什么程度、扰动下还成不成立 |
| **学习方法** | SHS-Net 2023/24；Dipole Propagation 2021；Deep Patch 2022 等 | 学局部 patch 或形状级线索 | 不提供可证的性质 |
| **Green 恒等式系** | G3R（Wu–Xiao–Chen，SIGGRAPH 2026），Green 第三恒等式 | 调和函数的边界方程 $\mathcal G[U]m=\tfrac12\phi$ | $a\neq1$ 时与互易残差差一项（见下） |

本文自己的定位是最后一句：*"These works primarily address how to compute a consistent orientation; our question is whether a continuous global system identifies the target uniquely."*

## Core Idea

### 一、两条约束，各管一件事

未知量是**任意**光滑向量场 $m\in C^\infty(\Sigma;\mathbb R^3)$。相对于真外法线 $\nu$ 做分解（这是分析用的，不是假设）：

$$m=a\nu+\tau,\qquad a=m\cdot\nu,\qquad \tau\cdot\nu=0.$$

| 约束 | 式子 | 管什么 |
|---|---|---|
| **边界 Gauss 恒等式** | $p.v.\displaystyle\int_\Sigma \nabla_y G(x,y)\cdot m(y)\,dS_y=-\tfrac12,\quad x\in\Sigma$ | **选朝向**（$G=\frac{1}{4\pi\lvert x-y\rvert}$ 配外法线时，右端 $-\tfrac12$ 才对应 outward；inward 是 $+\tfrac12$） |
| **弱 Green 互易** | $B_m(\rho,\eta)=0,\ \forall\rho,\eta\in C^\infty(\Sigma)$ | 把 $m$ 从「3 个函数」削到一个点：唯一解 $\nu$ |

其中

$$B_m(\rho,\eta)=\int_\Sigma\Big[(V\rho)\,m\cdot\nabla^{p.v.}V\eta-(V\eta)\,m\cdot\nabla^{p.v.}V\rho\Big]\,dS,$$

$V$ 是单层势 $(V\rho)(x)=\int_\Sigma G(x,y)\rho(y)\,dS_y$，$\nabla^{p.v.}$ 是两侧法向导数的平均（见 Technical Approach）。

**互易从哪来。** 对两个调和函数 $G(x,\cdot)$、$G(x',\cdot)$ 用 Green 第二恒等式，得 $\int_\Sigma [G(x,y)\nabla_y G(x',y)-G(x',y)\nabla_y G(x,y)]\cdot\nu\,dS=0$。逐点写有对耦奇异，所以作者**不**把它当约束，而是先对偶地测试光滑密度 $\rho,\eta$、先在源变量上积分——得到上面的弱形式 $B_m$。

**为什么真法线一定满足**（Prop. 4.2，一行的证明）：$B_\nu(\rho,\eta)=\int_\Sigma(uAv-vAu)\,dS$，其中 $A=V^{-1}K=K'V^{-1}$ 是 Neumann–Poincaré 算子、**自伴**，两项相消。⇒ **互易条件之所以对 $\nu$ 自动成立，是因为一个算子自伴。**

### 二、主定理：任意有限拓扑，唯一解就是外法线

**Theorem 4.1（General Uniqueness Theorem）**：$\Omega\subset\mathbb R^3$ 有界、边界光滑、有限拓扑 ⇒ 若 $m\in C^\infty(\Sigma;\mathbb R^3)$ 同时满足 Gauss 恒等式与全互易，则 $m=\nu$。

**定理是刻意「拓扑无关」的**：$\Omega$ 与 $\mathbb R^3\setminus\Omega$ 都不要求连通；**分离物体、内部空腔、任意有限嵌套全包**。拓扑只在「无穷多约束能压到多少」时进场（下节）。

**证明的骨架只有三步**（Fig. 2）：

1. 固定测试函数 $\phi$（取 $\eta_\phi=V^{-1}\phi$），把 $B_m(\rho,\eta_\phi)=0$ 化成**主恒等式**
   $$2\tau\cdot\nabla_\Sigma\phi+\phi\,\mathrm{div}_\Sigma\tau+aA\phi-A(a\phi)=0. \tag{12}$$
2. Gauss 恒等式按 $m=(1+b)\nu+\tau$ 拆开、减去 $\nu$ 自身满足的那一份 ⇒
   $$\mathrm{div}_\Sigma\tau=Ab. \tag{14}$$
3. 对**阈值探针** $\chi_k$（在每条边界分量上为常数，$\nabla_\Sigma\chi_k=0$），(12)(14) 变成
   $$\chi_kAb+bA\chi_k-A(b\chi_k)=0, \tag{15}$$
   再对深度做归纳。

![[Research/Files/Pictures/Shi 2026 — 图2 唯一性论证架构.png]]
**读图**：两步消元。未知场 $m=a\nu+\tau$ 先被 **Gauss 恒等式 + $\chi_1,\dots,\chi_L$** 削去法向系数歧义（$a\to1$，剩 $m=\nu+\tau$），再被 **三个坐标探针 $x_1,x_2,x_3$** 削去切向歧义（$\tau\to0$）。**「法向 / 切向」两种歧义用两族完全不同的探针**——这是全文的证明建筑。（Fig. 2，Shi 2026）

### 三、$L+3$：计费的是深度，不是个数

**区域邻接树（region-adjacency tree）**：$\Omega$ 的连通分量与 $\mathbb R^3\setminus\Omega$ 的连通分量各当顶点，每条连通边界分量当一条边。由 Jordan–Brouwer 分离定理，**每条边都是桥** ⇒ 这是棵有限的树；以无界外部 $D_0$ 为根。**边的深度** $d(\Gamma)$ 就是这条边界所在的层；**$L=\max_\Gamma d(\Gamma)$ 是最大边界嵌套深度**。每跨一条边界，inside/outside 互换 ⇒ 顶点深度为奇数的区域在 $\Omega$ 里、偶数的在外头。

![[Research/Files/Pictures/Shi 2026 — 图3 区域邻接树与嵌套深度.png]]
**读图**：左是嵌套区域 $R_0$（无界外，depth 0）→ $R_1$（depth 1）→ $\{R_2,R_3\}$（depth 2）→ $R_4$（depth 3）→ $R_5$（depth 4）；右是它对应的树：**节点 = 连通区域，边 = 共享的边界分量**。注意 **$R_2$ 与 $R_3$ 同深度、分叉**——这条分叉不增加 $L$，也因此不增加探针。（Fig. 3，Shi 2026）

**阈值函数**（式 16）：

$$\chi_1\equiv1,\qquad \chi_k\big|_\Gamma=\begin{cases}0,& d(\Gamma)<k,\\ 1,& d(\Gamma)\ge k,\end{cases}\quad k=2,\dots,L.$$

因为每个 $\chi_k$ 在每条连通边界分量上都是常数，它在不连通的 $\Sigma$ 上仍然光滑（$\nabla_\Sigma\chi_k=0$）。

**为什么一个 $\chi_k$ 能同时管所有分支——严格符号来自 Hopf 引理。** 令 $W_k=S(V^{-1}\chi_k)$ 是 $\zeta_k=V^{-1}\chi_k$ 的单层势。它在子区域里**恒等于 1**（Dirichlet 唯一性）、在父区域里**严格介于 0 与 1 之间**（强最大原理）。于是在深度 $k$ 的边界上，父侧法向导数严格非零、子侧为零 —— 平均下来：

$$(-1)^kA\chi_k>0\quad\text{on }\Gamma(k). \tag{19}$$

**这条严格不等式是归纳能「除以 $A\chi_k$」的许可证**：

- 第 1 层：$\chi_1\equiv1$ ⇒ (15) 退化成 $bA\chi_1=0$；$A\chi_1<0$ ⇒ $b=0$；
- 归纳：假设 $b$ 在深度 $<k$ 的层全为 0 ⇒ 在 $\Gamma(k)$ 上 $(1-\chi_k)=0$ ⇒ (15) 再次退化为 $bA\chi_k=0$ ⇒ $b=0$；
- 走完 $L$ 层 ⇒ $a=1$ 处处；由 (14) 得 $\mathrm{div}_\Sigma\tau=0$；三个坐标探针给 $\tau\cdot\nabla_\Sigma x_j=\tau\cdot e_j=0,\ j=1,2,3$ ⇒ $\tau=0$ ⇒ $m=\nu$。

**数字上的三条**：$L=1$（外连通）→ 4 个探针 $\{1,x_1,x_2,x_3\}$（Thm 5.3）；$L=2$（连通带空腔）→ 5 个 $\{1,\chi_{\text{cav}},x_1,x_2,x_3\}$，**与空腔个数无关**（Thm 5.4）；一般 → $L+3$（Thm 5.2）。**「$L+3$ = $L$ 个拓扑层 + 3 个环境坐标方向」**。分叉免费（Cor. 5.6）：同一深度加十个空腔不增加探针，**往空腔里再塞一个物体**才让 $L$ 加一、多一个探针。

**一条「这不是最少」的注脚**：附录 B 证明在 $L=1$ 的情形，三个坐标探针可换成「1 + 两个一般位置的函数」（只要 $\nabla\phi_1,\nabla\phi_2$ 稠密张成切平面）⇒ **3 个探针就够**。数一数自由度：1 个标量 $b$ + 2 个切向分量 = 3。**$L+3$ 是一个普适但不必最小的坐标选法。**

### 四、空腔盲点：为什么常数探针看不见里头

**球**：$\Omega=B_R$，常数密度 $1/R$ 的单层势在球面上恰好等于 1 ⇒ $q=V^{-1}1=1/R$，$A1=-\tfrac{1}{2R}$。处处非零。

**球壳**：$\Omega=\{r<\lvert x\rvert<R\}$。同一个「常数探针」给出的平衡密度是

$$q=\begin{cases}1/R,&\lvert x\rvert=R,\\0,&\lvert x\rvert=r.\end{cases}$$

**在内球上 $q$ 恒为零 ⇒ $A1=0$ ⇒ 常数探针完全看不见空腔边界。** 直观：边界值恒为 1 的势在空腔里也恒为 1（Dirichlet），两侧法向导数都是零，跳跃关系读出的密度只能是 0。**空腔那一层的法向系数需要 $\chi_{\text{cav}}$**（外球 0、内球 1）——它的调和延拓在壳内严格介于 0 与 1、在空腔里恒为 1，Hopf 引理 ⇒ 内球上 $A\chi_{\text{cav}}>0$，盲点补上。

**三层嵌套**（壳 + 里头的实心球）：$\chi_1=(1,1,1)$、$\chi_2=(0,1,1)$、$\chi_3=(0,0,1)$，$3+3=6$ 个探针。

> **判据：全局约束能看见的，只是它「够得着」的层。** 常数测试（全 1）对每一个连通分量都同样处理，于是所有边界样本都被它读成同一层——**深一层的边界在它眼里不存在**。要看见第 $k$ 层，测试函数必须在第 $k$ 层边界上「翻个面」。**这也解释了为什么「分层」是这类问题的结构而不是实现细节**——12-14 在工程上写下的那句话（多壳体要分层：组内图传播、组间另判）在这里有了分析形式。

### 五、扰动数据：可解性是值域条件，不是「残差小」

Gauss 与互易各加一个扰动：

$$G_m=-\tfrac12+g_\delta,\qquad B_m(\rho,\eta)=E_\delta(\rho,\eta).$$

把互易数据用单层势共轭（$E_\delta(\rho,\eta)=\int_\Sigma (V\rho)R_\delta(V\eta)\,dS$），记 $\gamma_\delta=V^{-1}g_\delta$、$m_\delta=(1+b)\nu+\tau$，则（Thm 6.1）：

$$\text{恰可解}\iff \exists\,(b,\tau):\quad \gamma_\delta=Ab-\mathrm{div}_\Sigma\tau,\qquad R_\delta=\mathcal D_{b,\tau}:=2\tau\cdot\nabla_\Sigma+M_{\mathrm{div}_\Sigma\tau}+[M_b,A].$$

**四条结论**：

1. **可解 = 数据落在显式边界算子 $\mathfrak L(b,\tau)=(Ab-\mathrm{div}_\Sigma\tau,\ \mathcal D_{b,\tau})$ 的值域里**——不是「残差小就行」。
2. **必要的相容条件**（Cor. 6.2）：$R_\delta^*=-R_\delta$（**反对称**：$E_\delta(\rho,\eta)=-E_\delta(\eta,\rho)$、$E_\delta(\rho,\rho)=0$），且 $R_\delta$ = 「一阶反对称输运 $2\tau\cdot\nabla_\Sigma+M_{\mathrm{div}\tau}$」+「阶 $\le-1$ 的交换子 $[M_b,A]$」。⇒ **任意小的对称双线性扰动，再小也不可解。**
3. **同一个 $L+3$ 切片重构出唯一候选 $(b^\sharp,\tau^\sharp)$**（Thm 6.3，逐层递推）；**其余的无穷多互易数据变成精确一致性检验**（三个等式）。
4. **条件 Lipschitz 稳定**（Thm 6.4）：在可容许值域上 $\lVert m_\delta-\nu\rVert_{H^s}\le C_{\Omega,s}\big(\lVert\gamma_\delta\rVert_{H^s}+\sum_k\lVert r_{\delta,\chi_k}\rVert_{H^s}+\sum_j\lVert r_{\delta,x_j}\rVert_{H^s}\big)$。**常数依赖几何、深度 $L$ 与 $c_k^{-1}=\min_{\Gamma(k)}\lvert A\chi_k\rvert^{-1}$**；当 $c_k\to0$（退化的嵌套几何）**没有一致的界**。

### 六、和 G3R（同一年的另一条 Green 路线）差在哪

同时期的 G3R（Wu–Xiao–Chen，SIGGRAPH 2026）用 **Green 第三恒等式**：对 $\Omega$ 内调和、边界迹为 $\phi$ 的 $U$，

$$\mathcal G[U]m(x)=\int_\Sigma\big[G(x,y)\nabla U(y)-U(y)\nabla_yG(x,y)\big]\cdot m(y)\,dS_y=\tfrac12\phi(x).$$

取 $U\equiv1$ 就是 Gauss 方程；所以 $\{1,x_1,x_2,x_3\}$ 这族探针在两家的约化系统里都会出现。**差别在法向系数 $a$ 还不知道的时候**（Prop. 8.1）：

$$\int_\Sigma\rho\,\big(\mathcal G[U]m-\tfrac12\phi\big)\,dS=B_m(\rho,\eta_\phi)+\tfrac12\int_\Sigma v\,\eta_\phi\,(a-1)\,dS.$$

**互易残差 = G3R 残差 + 一个正比于 $(a-1)$ 的项。** 只有当 $a=1$（法向系数已经对）两者才重合——**互易的作用正是把那个「必须事先知道 $a$」的项减掉**，让约束在 $m$ 任意时也成立。

## Technical Approach

**层势机器（附录 A 的五条，全篇只用这五条）**：

| 对象 | 定义 / 性质 | 在证明里干嘛 |
|---|---|---|
| 基本解 | $G(x,y)=\frac{1}{4\pi\lvert x-y\rvert}$，$-\Delta_yG=\delta_x$ | 卷积核；Gauss 约束的核 |
| 单层势 | $(V\rho)(x)=\int_\Sigma G(x,y)\rho(y)\,dS_y$；$V:H^{-1/2}\to H^{1/2}$ 自伴椭圆同构 | 把边界密度变成迹；$u=V\rho$ 任意 |
| Neumann–Poincaré | $(K\varphi)(x)=p.v.\int_\Sigma\partial_{\nu_y}G(x,y)\varphi(y)\,dS_y$；$K'$ 是其转置 | 边界上的法向响应 |
| Plemelj | $KV=VK'$；$A:=V^{-1}K=K'V^{-1}$，**$L^2(\Sigma)$-自伴、零阶经典伪微分算子** | $\nu$ 满足互易的那一行；$[M_b,A]$ 的阶 |
| 跳跃关系 | $\partial_\nu^iS\rho=K'\rho+\tfrac12\rho$、$\partial_\nu^eS\rho=K'\rho-\tfrac12\rho$；平均 $=K'\rho$ | $\nabla^{p.v.}V\rho=\nabla_\Sigma(V\rho)+\nu A(V\rho)$ |

**证明的流程**（本文没有实验流程）：可行性（Prop. 4.2：$\nu$ 满足全部互易）→ 固定探针主恒等式（12）→ Gauss 分解（14）→ 区域树与 $\chi_k$ → Hopf 严格符号（19）→ 对深度归纳 → 扰动部分：数据算子 $\mathfrak L$ 的值域刻画 → 有限切片重构公式（33）（34）→ 条件 Lipschitz。

**复杂度 / 代价**：无。**本文没有算法、没有复杂度、没有数值**——它给的是「如果离散化做对了，连续问题长什么样」。

## Key Contribution

1. **第一条连续适定性理论**：识别性（齐次核 $\{0\}$）、有限信息（$L+3$ 探针）、精确可解性（值域刻画）、稳定性（可容许值域上条件 Lipschitz）——**四问各有定理，是同一个系统的四个侧面**。
2. **「信息量 = 嵌套深度 + 3」**：拓扑计费的是**层数**不是**个数**；分叉免费。这条把「拓扑有多复杂」从「有多少块」改写成「嵌了几层」。
3. **「它是单位法线」是结论不是假设**：未知量是任意光滑向量场，不求单位长、不求垂直；约束把它削成 $\nu$。**约束不是在球面上找点，而是把整个空间削成一个点。**
4. **空腔盲点**（球壳例）：常数探针的平衡密度在内球上恰为 0 ⇒ 深一层的边界在它眼里不存在 ⇒ 必须用会「翻面」的阈值探针。**这是「为什么需要 $L$ 个而不是 1 个探针」的最干净解释。**
5. **与 G3R 的精确关系**：互易残差 = G3R 残差 + $\tfrac12\int v\eta_\phi(a-1)$ ⇒ 互易把对 $a$ 的依赖减掉了。

## Why It Works

**一句话：它把「符号」编码进了一个自伴算子的反对称双线性型里。**

- **$\nu$ 自动可行**，因为 $B_\nu=\int(uAv-vAu)$ 而 $A$ 自伴。互易条件不需要「验证 $\nu$」，它是 $\nu$ 的恒等式。
- **$\nu$ 是唯一的**，因为 $b$ 被逐层「除法」（$bA\chi_k=0$，$A\chi_k\neq0$）削成 0，$\tau$ 被 3 个坐标函数削成 0。
- **除法合法**，因为 Hopf 边界引理给了严格符号 $(-1)^kA\chi_k>0$——这不是「算出来非零」，是「原理上非零」。
- **Gauss 恒等式选朝向**：右端 $-\tfrac12$ 只对 outward 法线成立（对 inward 是 $+\tfrac12$）。**符号不是外加的，是方程右端写死的。**

**还有一条值得单独抄的**：Gauss 恒等式本身就是「卷积 + 散度定理」：

$$\int_\Sigma\nabla_xG(x,y)\cdot\nu(y)\,dS_y=\begin{cases}-1,&x\in\Omega\\0,&x\notin\Omega\end{cases}\ \Longrightarrow\ p.v.\int_\Sigma\nabla_yG(x,y)\cdot\nu(y)\,dS_y=-\tfrac12\ (x\in\Sigma).$$

**同一条恒等式正是 [[Kazhdan 2006 — Poisson Surface Reconstruction|Poisson 2006]] 的核心引理**（$\nabla(\chi*F)$ 等于被平滑的法线场），只是泊松把它放在 $\mathbb R^3$ 的每一点、这里把它放在边界 $\Sigma$ 上。

## Limitations

**作者自陈（§9）**：

1. **只有连续问题，没有离散化**：*"Discretization and numerical solution are deliberately left to future work"*；且**明写离散系统不保证继承**识别性、可解性、稳定性（几何逼近、求积、试探/测试空间、正则化都可能改变零空间、值域和条件数）。
2. **前提是经典的光滑紧致嵌入边界**：开曲面、相切分量、**自交**、非流形、低正则性、无穷累积分量全在定理之外。
3. **$L+3$ 是「知道区域树之后」的压缩**：全互易本身不要求知道嵌套深度。
4. **稳定性常数依赖几何**（$c_k^{-1}$），退化嵌套（$c_k\to0$）**没有一致的界**。
5. **扰动数据只保证「在值域上」**：任意小扰动可以不在值域里；**没有噪声鲁棒估计器**，没有最小二乘。
6. **没有算法、没有实验、没有 baseline、没有代码**——这是一篇纯理论预印本。

## Game Development Relevance

**不改变今天的工具，但把「朝向」这件事的位置说清了。**

- **它是 [[Normal Orientation]] 的理论侧**：工程上「图上二元标记 + MST 传播」（[[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]）是离散启发式（NP-hard 的近似）；这里给的是连续世界的答案——**同样的「哪边是外」，在连续世界里是一个唯一、Lipschitz 的反问题**。两者不矛盾：**未知量换了**（离散二元符号 ↔ 光滑向量场），**难度也换了地方**。
- **「嵌套深度」是结构性参数**：真实资产里「壳—空腔—内件」就是嵌套（刀鞘里的刀、机箱里的零件、螺丝孔内壁）。$L$ 说：**每多嵌一层，你需要多一种「能翻到这一层」的测试；同层有多少个零件不增加账单**。工程上对应 12-14 写的那条「要分层，组间不能混进组内」。
- **空腔盲点**：一个全局常数测试对空腔里的边界是「瞎」的（$q=0$）。任何「一个全局判据搞定所有朝向」的设想，在有三层以上嵌套时**原理上**不够。
- **反面提醒**：本定理需要光滑、有限拓扑、**无自交**的 $\Sigma$——正是 [[Self-Intersection]] / [[Normal Orientation]] 这几天在处理的那类脏输入。**连续理论的地基，是「曲面已经干净」这个假设。**
- **「理论保证停在哪」**：Hoppe 1992 自陈没有保证；Poisson 2006 是纯经验；本文唯一、Lipschitz——**但它明说离散化不算在定理里**。三条线，都停在「连续 → 离散」那一步。

## Unreal Engine Relevance

**无直接映射。** 这条线是离线扫描/重建工具的理论背景，不落到任何 Engine 机制上——不要为它硬造一个 UE 条目。

## Technology Evolution

```text
1992  Hoppe      离散图传播 · 二元符号 · MAX-CUT(NP-hard) · 只要【相对一致】
2006  Poisson    指示函数 · Δχ=∇·V · 等值面均值 ⇒ 尺度/符号整体无关
2013  GWN        绕数 · 阈值 0.5 ⇒ 要【绝对朝外】
2018  Fast WN    树近似 O(log m)，定义推到点云
  ↓ —— 「怎么算」 --→ 「被什么信息决定」 ——
2022  Gauss 重建（Lin 等）
2023-25 一簇全局约束（Poisson 等值面 / 绕数正则 / Stokes / 边界积分 / Delaunay 最小二乘 / Gauss 扩展）
2026  G3R（Green 第 3 恒等式）+ 本文（Green 第 2 恒等式 / 互易）
      · 全互易 ⇒ 任意有限拓扑唯一（与拓扑无关）
      · 压缩 ⇒ L+3 探针（深度计费，分叉免费）
      · 扰动 ⇒ 值域条件 + 有限切片一致性检验 + 条件 Lipschitz
      · 但：离散化没做，开放曲面/自交/非流形全在定理外
```

**没变的那一句**：**「哪边是外」必须由某个能读符号的量来回答**——1992 是图上的一致性，2006 是 $\chi$ 的符号被等值面均值吸收，2013 是 $w$ 的符号，2026 是 Gauss 方程右端的 $-\tfrac12$。**换的是「谁把符号写下来」。**

## Relationships

### Based On

- **Gauss 恒等式 / 散度定理** 与 **Green 第二恒等式**——两条经典恒等式就是两条约束。
- **层势理论**（McLean 2000；Gilbarg–Trudinger 2001 的最大值原理 / Hopf 引理）——技术每一行都从这里来。

### Extends

- [[Normal Orientation]] —— 同一问题的连续理论版：把「二元标记」换成「光滑向量场」，把「图传播」换成「积分约束」。
- [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] 与 [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] —— 它们各自的「相对 / 绝对」要求，在这里被 Gauss 方程右端的 $-\tfrac12$ 统一写成「选朝向」。

### Contrasts

- **离散 vs 连续**：Hoppe 的 MAX-CUT 是**离散符号**的组合优化（NP-hard）；本文是**连续向量场**的线性反问题（唯一、条件 Lipschitz）。**不是同一道题的难易两版——是未知量换了。**

### Related

- [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] —— 同一条 Gauss 恒等式的另一半用法：泊松把 $\nabla(\chi*F)=\int F\nu$ 放在 $\mathbb R^3$ 的每一点当「场」，本文把它放在 $\Sigma$ 上当「约束」。
- [[Generalized Winding Number]] —— 绕数也是势论（双层势）；但它是「对每个查询点求一个场值」，本文是「对整张曲面求一个向量场」。
- [[Isosurface Extraction]] / [[Surface Reconstruction]] —— 定理需要 $\Sigma$ 已知；如何得到 $\Sigma$ 是那一侧的事。
- [[Self-Intersection]] —— 定理明确排除自交（§9）。
- [[Walk on Spheres]] —— 同一套 Laplace 势论的 Monte Carlo 求解侧（本库已有的势论页面）。

## Personal Knowledge State

`Normal`。

**Easy 入口**：散度定理 / Gauss 公式（静电学那条）、「单层势 = 把密度铺在边界上做 $1/r$ 积分」、「Hopf 引理 = 强最大值原理的边界版」的名字。

**Normal 的核心是三条**：① **两条约束各管一件事**——Gauss 右端的 $-\tfrac12$ 选朝向、互易条约掉其余自由度；② **$L+3$ = 嵌套深度 + 3**，计费的是层数不是个数（空腔盲点是最干净的解释）；③ **「它是单位法线」是结论，不是假设**——任意向量场被线性约束削成 $\nu$。

**Hard**：
- **Neumann–Poincaré 算子的五条事实**（$V$ 自伴椭圆同构 / Plemelj $KV=VK'$ / $A$ 零阶自伴伪微分 / 跳跃关系 / $K1=-\tfrac12$）——每一条都在证明里承重，本库没有铺垫；
- **Hopf 边界引理的严格形式**（为什么 $0<W_k<1$ 能推出 $\partial_nW_k>0$）；
- **Sobolev 范数下的条件 Lipschitz 与 $c_k$ 的依赖**（「几何依赖的常数」是什么意思）。

## Learning Value

- **对做资产的人**：本文不给你一个按钮，但给了一个**结构性判据**——嵌套深度是朝向问题里真正「贵」的那个参数；「一个全局判据打天下」在深度 ≥ 2 时原理上不够。
- **对做架构 / 读论文的人**：**「识别性 ≠ 可计算性」**最干净的一个样本。连续世界里唯一、Lipschitz；离散世界里 NP-hard + 启发式。两边都不假，因为它们问的不是同一道题。**以后看到「我们证明了唯一性 / 收敛性」的论文，先问：它的未知量是什么、它离散化了吗。**

## Visualization

![[Research/Files/Pictures/Shi 2026 — 图1 三种拓扑与所需探针数.png]]
**读图**：（同 TL;DR）三种拓扑 → 探针数。**核心一眼**：$L$ 是嵌套深度，不是连通分量数。**（Fig. 1，Shi 2026）**

![[Research/Files/Pictures/Shi 2026 — 图2 唯一性论证架构.png]]
**读图**：$m=a\nu+\tau\xrightarrow{\text{Gauss}+\chi_1..\chi_L}m=\nu+\tau\xrightarrow{x_1,x_2,x_3}m=\nu$。**（Fig. 2，Shi 2026）**

![[Research/Files/Pictures/Shi 2026 — 图3 区域邻接树与嵌套深度.png]]
**读图**：左 nested regions / 右 region tree。$R_2$ 与 $R_3$ 同深度分叉 ⇒ 不增加 $L$。**（Fig. 3，Shi 2026）**

## Notes

- **入库日期 2026-12-15**。arXiv:2612.17375v1 [cs.GR]，24 页，2,618,357 B，单作者 **Zuoqiang Shi**（清华大学丘成桐数学科学中心 / 北京雁栖湖应用数学研究院）。PDF 一次 200（`arxiv.org/pdf/2612.17375`）。
- **一处元数据不一致（记下来）**：arXiv API / abs 页的 `published` 是 **2026-09-14T06:49:51Z**，而编号是 **2612.\***、公告出现在 `cs.GR/recent` 的 **`Mon, 14 Dec 2026`（5 of 5）** 批次。**入库日期以 listing 批次为准（2026-12-14 前沿）**，published 记 2026-12-14。
- **为什么是这篇（选题依据）**：12-14 刚建 [[Normal Orientation]]，其 Historical Evolution 的时间线停在「2020s 神经隐式」；`cs.GR/recent` 的 `Mon 14 Dec` 批次第一条主分类就是它，题目直接接上「朝向」。**昨天建页、今天来一篇同题的理论论文——本库第一次「建页次日就有前沿撞上来」。**
- **同期批次其余四条（记名，不入）**：`2612.18467` MyoFLAME（SIGGRAPH Asia 2026，FLAME 的肌肉激活解释层，42 条肌肉坐标；面部动画相关但非运行时核心 → B+）；`2612.18661` Audio-driven talking-head 蒸馏；`2612.18012` VGTT（6G 沉浸通信 → C）；`2612.17744` EmbroiderAnything（刺绣图案 → B-）。
- **作者谱系**：Zuoqiang Shi 同时在 Lin 2022（Gauss 重建）、Lin 2024（绕数法向一致）、Ma 2025a/b、Xiao 2023 的作者名单里——**这一篇是该谱系的理论支线**（那几篇是算法支线）。
- **命名注意**：*Green reciprocity* 是本文自己起的名字（Green 第二恒等式的弱反对称形式），不要与电磁学的 reciprocity theorem 混。
- **G3R 不在本库**：Wu–Xiao–Chen《Surface Reconstruction from Unoriented Points via Green's 3rd Identity》（SIGGRAPH 2026, Article 110, DOI 10.1145/3799902.3811154）**本库外，记名**；它是本文 §8 的对标对象。
- **与 12-14 的 Hoppe 1992 的关系**（一句话）：**同一道「哪边是外」，Hoppe 在离散符号空间里解（NP-hard → 启发式），Shi 在连续向量场空间里解（唯一 → Lipschitz）。**
