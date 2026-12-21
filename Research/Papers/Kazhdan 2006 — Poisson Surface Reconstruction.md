---
type: paper
title: "Poisson Surface Reconstruction"
authors: ["Michael Kazhdan", "Matthew Bolitho", "Hugues Hoppe"]
year: 2006
published: "2006-06"
venue: "Eurographics Symposium on Geometry Processing (SGP) 2006, pp. 61–70，10 页"
url: "https://www.cs.jhu.edu/~misha/MyPapers/SGP06.pdf"
doi: "10.2312/SGP/SGP06/061-070"
code: ""
project_page: ""
category: ["geometry-processing", "surface-reconstruction", "implicit-surface", "isosurface-extraction", "poisson-equation", "multigrid"]
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: "Industry Adopted（实现入口：作者维护的 PoissonRecon；CGAL 的 `poisson_surface_reconstruction_3`、MeshLab 的 Screened Poisson 滤镜、CloudCompare 的 PoissonRecon 插件、Open3D 的 `create_from_point_cloud_poisson` 等都有封装。今天多数工具默认跑的是 2013 年的 Screened 变体）"
user_level: Normal
status: unread
---

# Kazhdan, Bolitho & Hoppe — Poisson Surface Reconstruction (2006)

## TL;DR

**把「曲面」换成「指示函数」，把「重建」换成「对梯度算子求逆」—— 于是重建变成一个泊松方程 $\Delta\tilde\chi=\nabla\cdot\vec V$。**

- **关键引理**：平滑后指示函数的梯度 = 被同一个滤波器平滑的表面法线场，$\nabla(\chi_M*\tilde F)(q_0)=\int_{\partial M}\tilde F_p(q_0)\,\vec N_{\partial M}(p)\,dp$。**点云 + 朝向法线，就是 $\nabla\chi$ 的样本。**
- **输入要求只有一个**：样本带**内向**法线。$\vec V$ 由样本面积加权求和得到；它**一般不可积（有旋度）**，所以解最小二乘 $\Delta\tilde\chi=\nabla\cdot\vec V$——**只保留 $\vec V$ 的无旋分量，把噪声/不一致造成的旋度部分丢掉。**
- **可扩展性才是这篇的胜负手**：八叉树（节点函数 $F_o$）+ 多重网格共轭梯度 + 块 Gauss–Seidel，复杂度与重建出的表面大小成正比，**深度每 +1，时间 / 内存 / 三角形数约 ×4**。深度 11 的 David 头（2.15 亿样本）1.9 小时、5.2 GB、1,632 万三角形。
- **等值面取样本处 $\tilde\chi$ 的均值 $\gamma$** ⇒ 缩放 $\tilde\chi$ 不变 ⇒ **样本面积常数 / 法线幅值整体常数 / 整体符号翻转全都不影响重建出的面**。但**局部朝向不一致仍然致命**。
- **冷水**：纯经验，**没有任何理论保证**（无误差界、无流形保证）；**不吃采集模态信息**（佛像两脚之间没样本 → 被连起来，VRIP 用视线 space carving 反而能分开）；也不做特征检测。

![[Research/Files/Pictures/Kazhdan 2006 — 图1 指示函数梯度与等值面.png]]
**读图**：二维示意，从左到右四步 —— ① **定向点**（箭头是法线）；② **指示函数的梯度 $\nabla\chi_M$**：虚线是尚未知道的边界，箭头**只在边界附近非零**，别处标 0；③ **指示函数 $\chi_M$**：内部标 1、外部标 0；④ **等值面 $\partial M$**：把 $\chi_M$ 的等值面取出来就是曲面。**看点是 ②：梯度场在远离表面的地方恒为 0** ——「$\vec V$ 在离样本远处被约束为 0」正是它不产生游离曲面片的来源。（Fig. 1，Kazhdan 等 2006）

## Problem

**输入**：点样本集合 $S$，每个样本 $s$ 由位置 $s.p$ 和**内向**法线 $s.\vec N$ 组成，假设落在某个未知实体 $M$ 的表面 $\partial M$ 上或附近。数据常有**非均匀采样、位置与法线噪声、扫描可达性造成的缺失**。

**输出**：$\partial M$ 的**水密**三角网格近似。

作者在引言里列了三个直接用途：拟合扫描数据（fitting of scanned data）、补洞（filling of surface holes）、重网格化（remeshing of existing models）。

**和 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] 比，问题没变、答案的组织方式变了**：Hoppe 用每个点的**局部切平面**拼一个有符号距离，再取零集；Poisson 不做局部拟合，而是把**所有点一次性**变成一个全局向量场 $\vec V$，解一个**椭圆方程**得到指示函数，再取等值面。原文的自我定位（§2）：

> *"Our Poisson reconstruction combines benefits of both global and local fitting schemes. It is global and therefore does not involve heuristic decisions for forming local neighborhoods, selecting surface patch types, and choosing blend weights. Yet, the basis functions are associated with the ambient space rather than the data points, are locally supported, and have a simple hierarchical structure that results in a sparse, well-conditioned system."*

**「全局」与「稀疏」在别的方法里是对立的，这篇的全部工程就是为了让它们同时成立** —— 靠的是「基函数挂在空间（八叉树节点）上，而不是挂在点云上」。

## Historical Context

```text
1987  Lorensen–Cline    Marching Cubes —— 有一个场，就能取出一张面
1992  Hoppe 等          有符号距离 + 图传播定向（本库）——「先朝向、再取零集」的骨架
1996  Curless–Levoy     VRIP：深度图 → 体积网格；用视线，有 space carving
1998  Amenta–Bern       Cocone（组合 / Voronoi 路线，第一次给保证）
2001  Amenta 等         Power Crust（Voronoi / 中轴）
2001  Carr 等           FastRBF（全局 RBF，稠密病态 → 快速多极）
2003  Ohtake 等         MPU：八叉树 + 局部隐式 + 单位分解混合
2005  Kazhdan           FFT 法：Stokes 定理直接写指示函数的 Fourier 系数
  ↓
2006 ★ 本文：指示函数 ∇χ = 法线场的平滑 ⟹ 求逆梯度 ⟹ 泊松方程
        · 八叉树 + 局部支撑节点函数 → 稀疏对称系统（每列 ≤125 非零）
        · 多重网格 CG + 块 Gauss–Seidel → 内存可控
        · 等值面取样本均值 γ → 尺度不变（面积常数/整体翻号不影响）
        · 非均匀：核密度估计 + 滤波宽度自适应（深度随密度变）
  ↓
2013  ★ Kazhdan–Hoppe Screened Poisson（本库）：点值约束 + 对偶 screening；2^d；Neumann；O(|P|)
2013  Jacobson 广义绕数（本库）：同样是「场」，但阈值 0.5 要求【绝对朝外】
2018  Barill 快速绕数（本库）
2020s 神经隐式 / 3DGS 重建：场换成网络，求解换成优化
2026  Shi Green 互易（本库）：同一条 Gauss 恒等式，换成「哪边是外」的连续反问题
```

**这条线最容易被讲成「Hoppe 1992 的改进版」，其实两篇的差别在「谁被逆」**：Hoppe 逆的是「点到最近切平面的距离」（局部几何），Poisson 逆的是「梯度算子」（一个微分算子）。**逆一个算子，才会得到椭圆方程；得到椭圆方程，才会有多重网格、八叉树、稀疏线性系统这一整套数值机器。**

## Previous Work

原文 §2 的分法：先按「组合 / 隐式」切一刀，隐式里再按「全局 / 局部」切一刀。

| 路线 | 代表 | 缺什么 |
|---|---|---|
| 组合：Delaunay / alpha shape / Voronoi | Boissonnat；Edelsbrunner；Amenta–Bern；Power Crust [ACK01] | **插值**所有（或大部分）点 ⇒ 噪声直接长在面上（Jagged，需后处理平滑/重拟合） |
| 隐式 · 全局 RBF | Muraki；Carr 等 FastRBF [CBC∗01]；Turk–O'Brien | 理想核（多调和）**全局支撑、不衰减** ⇒ 矩阵稠密病态；大数据的解法是缩减 RBF + 快速多极 |
| 隐式 · 局部：切平面 / 网格累积 / MLS | Hoppe 等 [HDD∗92]；Curless–Levoy [CL96]；Alexa 等；Ohtake 等 | 连续性靠混合；**只在样本附近约束隐函数** ⇒ 远处可长游离曲面片（需加「面外点」压制） |
| 隐式 · 局部：八叉树 + 分片 | Ohtake 等 MPU [OBA∗03] | 节点内隐式片类型靠启发式选、靠权函数混合 |
| 隐式 · Fourier / 泊松 | Kazhdan [Kaz05]（FFT）；Davis 等（热扩散补洞）；Nehab 等（2.5D 泊松） | FFT 需 $O(r^3\log r)$ 时间 / $O(r^3)$ 空间，不可扩展；Nehab 只适合单个高度场、不能拼多扫描成水密面 |
| **本文** | — | 全局（无局部块决策、无混合）+ 局部支撑（稀疏、良态）+ 自适应（复杂度 ∝ 表面大小） |

原文对「游离曲面片」的那句话值得单抄：

> *"With Poisson surface reconstruction, such surface sheets seldom arise because the gradient of the implicit function is constrained at all spatial points. In particular it is constrained to zero away from the samples."*

**「在远离样本处把梯度约束为零」，是「全局」二字真正的数学含义** —— 不是「用所有点」，而是「对全空间每一点都有话说」。

## Core Idea

### 一、把曲面换成指示函数：$\chi$ 的梯度只在表面附近活着

定义指示函数 $\chi_M$：$M$ 内部为 1，外部为 0。它几乎处处常数，所以**梯度几乎处处为零，只有在边界 $\partial M$ 处跳变** —— 跳变方向指向内部（因为从小值的 0 到大的 1），大小无限。直接算不行，所以先**平滑**：$\chi_M * \tilde F$。于是：

- 边界处的 $\infty$ 变成有限宽度的过渡带；
- 过渡带的方向 = 表面法线方向；
- **平滑后指示函数的梯度场 = 被平滑的法线场**（下一节引理）。

**这就是整篇的转轴**：如果你能估计这个梯度场 $\vec V$，那么求 $\chi$（进而求曲面 $\{\chi=\text{常数}\}$）就只是**对梯度算子求逆**。

### 二、关键引理：$\nabla(\chi_M*\tilde F)$ 就是被平滑的表面法线场

> **Lemma（Eq. 1）**：$M$ 是边界为 $\partial M$ 的实体，$\vec N_{\partial M}(p)$ 是 $p\in\partial M$ 处的**内向**法线，$\tilde F$ 是平滑滤波器，$\tilde F_p(q)=\tilde F(q-p)$，则
> $$\nabla\big(\chi_M*\tilde F\big)(q_0)=\int_{\partial M}\tilde F_p(q_0)\,\vec N_{\partial M}(p)\,dp.$$

**证明三行（原文就是三行）**：以 $x$ 分量为例，把 $\chi_M*\tilde F$ 写成 $\int_M \tilde F(q-p)\,dp$，把 $\partial/\partial q$ 搬到 $\tilde F$ 上 → 变成 $-\partial/\partial p$ → 写成散度 $\nabla\cdot(\tilde F(q_0-p),0,0)$ → **散度定理**把它变成 $\int_{\partial M}\tilde F\cdot N_x\,dp$。

**为什么这条引理是「Poisson 而不是别的」的根源**：右端是一个**面积分**（边界上的法线场 × 核），左端是一个**体积分求导**（指示函数的梯度）。散度定理把「曲面上的东西」和「体积里的东西」接起来 —— 这条恒等式和 [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] 里的边界 Gauss 恒等式是**同一条散度定理**的两种用法（这里在 $\mathbb R^3$ 的每一点上成立，那里只要求它在边界 $\Sigma$ 上成立）。

**离散化（Eq. 2）**：不知道 $\partial M$，所以用样本把边界分成小块 $P_s$，每块用样本点的值 × 面积近似：

$$\nabla(\chi_M*\tilde F)(q)=\sum_{s\in S}\int_{P_s}\tilde F_p(q)\,\vec N_{\partial M}(p)\,dp\approx\sum_{s\in S}\lvert P_s\rvert\,\tilde F_{s.p}(q)\,s.\vec N\equiv\vec V(q).$$

**两个立刻要问的问题，原文都答了**：

1. $\tilde F$ 选什么？要**足够窄**不过度平滑、又**足够宽**让每块上的积分能被一点的值乘面积近似 → **方差与采样分辨率同阶的高斯**。
2. $\lvert P_s\rvert$ 不知道？均匀采样时当常数即可 —— **整体乘一个常数不改变等值面**（见第五节），非均匀时用密度加权（第六节）。

### 三、为什么是泊松：$\vec V$ 不可积，于是取最小二乘

$\vec V$ 是「一堆平滑法线的叠加」，它**一般不是无旋场**（不相容、噪声、朝向不一致都会让它有旋度），所以不存在 $\chi$ 使 $\nabla\chi=\vec V$ 严格成立。退一步：求最好的最小二乘近似

$$\min_\chi \lVert \nabla\chi-\vec V\rVert^2\quad\Longrightarrow\quad \Delta\tilde\chi=\nabla\cdot\vec V\qquad(\S3\text{ 末}).$$

**这一步的两个含义，比公式本身重要得多**：

- **取散度 = 丢掉旋度**。最小二乘的最优性条件只保留 $\vec V$ 的**纵向（无旋）分量**；旋度分量（噪声里「转圈」的那部分、局部朝向打架的那部分）**不进入方程**。原文在附录 A 的频域形式里看得最清楚：$\hat\chi=\frac{i}{\lvert\zeta\rvert^2}\,\zeta\cdot\hat{\vec V}$ —— 只沿 $\zeta$ 方向取分量，再除一个 $\lvert\zeta\rvert^2$（低通）。
- **「看起来是拟合、其实在做投影」**。作者在引言里把这条传统说得很白：梯度域操作（tone mapping、无缝编辑）**故意**改梯度让它不再来自任何势场，然后靠泊松系统恢复「全局最一致」的模型。**Poisson 重建继承的正是这种「数据可以不自洽，解只取它自洽的那一部分」的韧性。**

**于是重建流程固定为**：定义 $\vec V$ → 解 $\Delta\tilde\chi=\nabla\cdot\vec V$ → 取等值面。

### 四、八叉树 + 多重网格：让「全局」与「稀疏」同时成立

**为什么不能规则网格**：分辨率 $r$ 时空间维数是 $r^3$，而表面三角形只有 $O(r^2)$ —— **立方 vs 平方**，细一点就爆。而且**精确的指示函数只在表面附近才需要**。

**函数空间**：用样本定义一棵**最小八叉树** $\mathcal O$（每个样本必须落在深度 $D$ 的叶子里），每个节点 $o$ 配一个**单位积分**的节点函数

$$F_o(q)\equiv F\!\left(\frac{q-o.c}{o.w}\right)\frac{1}{o.w^3},$$

$o.c$、$o.w$ 是节点中心与宽度。$\mathrm{Span}\{F_o\}$ 有**类小波的多分辨率结构**：细节点 = 高频函数，离表面越近表示越精细。

**基函数的选择**（决定稀疏性）：取盒滤波器的 $n$ 次自卷积

$$F(x,y,z)\equiv\big(B(x)B(y)B(z)\big)^{*n},\qquad B(t)=\begin{cases}1,&\lvert t\rvert<0.5\\0,&\text{otherwise}\end{cases}$$

$n=3$ 时分段二次、支撑 $[-1.5,1.5]^3$；同深度**至多 $5^3-1=124$ 个节点**与它重叠。$n$ 越大越像高斯，支撑也越大。

**样本分配（Eq. 3）**：不做「夹到叶节点中心」，而是**三线性插值到 8 个最近的深度 $D$ 节点**，得到亚节点精度：

$$\vec V(q)\equiv\sum_{s\in S}\sum_{o\in\mathrm{Ngbr}_D(s)}\alpha_{o,s}F_o(q)\,s.\vec N.$$

**解方程**：$\Delta\tilde\chi$ 与 $\nabla\cdot\vec V$ 不一定落在 $\mathrm{Span}\{F_o\}$ 里，所以求的是「投影最接近」：设 $\tilde\chi=\sum_o x_o F_o$、$v_o=\langle\nabla\cdot\vec V,F_o\rangle$、$L_{o,o'}=\langle\partial_{xx}F_o,F_{o'}\rangle+\langle\partial_{yy}F_o,F_{o'}\rangle+\langle\partial_{zz}F_o,F_{o'}\rangle$，解

$$\min_{x\in\mathbb R^{\lvert\mathcal O\rvert}}\lVert Lx-v\rVert^2.$$

$L$ **稀疏且对称**（紧支撑 ⇒ 稀疏；$\int f''g=-\int f'g'$ ⇒ 对称）。求解用**类多重网格**（[GKS02]）：在深度 $d$ 的受限空间上用**共轭梯度**解 $L_d$，再把定深解投影回 $\mathrm{Span}\{F_o\}$ 更新残差。

**内存之忧**：每列非零元上界是常数，但常数大 —— 分段二次基函数下**每列最多 125 个非零**，若全存就是八叉树体积的 125 倍。于是再加**块 Gauss–Seidel**：把深度 $d$ 的空间分成重叠区域逐块解，按深度调整区域数把矩阵压到内存阈值以下。

### 五、等值面：等值取样本均值，于是尺度与整体符号都无所谓

$$\partial\tilde M\equiv\{q:\tilde\chi(q)=\gamma\},\qquad \gamma=\frac{1}{\lvert S\rvert}\sum_{s\in S}\tilde\chi(s.p).$$

**这条小公式承担了两个「自由度」的消解**：

| 自由度 | 为什么无所谓 | 机制 |
|---|---|---|
| $\tilde\chi$ 的整体缩放（含 $\lvert P_s\rvert$ 未知、法线幅值） | $\tilde\chi\mapsto c\tilde\chi\Rightarrow\gamma\mapsto c\gamma$ | **等值面集合不变** |
| **整体符号翻转**（法线全向内 ↔ 全向外） | $\tilde\chi\mapsto-\tilde\chi\Rightarrow\gamma\mapsto-\gamma$ | 同上（$c=-1$ 是缩放的特例） |

> **判据：Poisson 对「整体朝向约定」是规范不变的（gauge-invariant），但对「局部朝向不一致」毫无免疫** —— 因为局部翻号不是缩放，它改变的是 $\vec V$ 的**方向分布**，散度会把它当成真实信号。**「哪边是外」在这里是一个可以随便选的约定；「每一点哪边是外不能打架」才是硬约束。** 这正好是 [[Normal Orientation]] 那一页的问题。

等值面提取用**八叉树版 Marching Cubes**：非协调树，棱上的零点由相邻最细层节点计算；一条棱出现多个零点就细分节点；粗节点与细节点共享面时把细面等值线投影到粗面防裂缝。

### 六、非均匀样本：核密度估计 + 自适应滤波宽度

扫描数据永远不均匀（凹处只有少数扫描看得到、掠射角法线噪声大）。作者做了两件事：

1. **按局部采样密度加权**（面积 $\propto 1/\text{密度}$）：深度 $\hat D$ 的核密度估计
   $$W_{\hat D}(q)\equiv\sum_{s\in S}\sum_{o\in\mathrm{Ngbr}_{\hat D}(s)}\alpha_{o,s}F_o(q),$$
   再把每个样本的贡献乘 $1/W_{\hat D}(s.p)$。（$\hat D$ 越小，密度估计范围越大。）
2. **连滤波宽度也一起自适应**：每个样本用不同深度的节点函数
   $$\vec V(q)\equiv\sum_{s\in S}\frac{1}{W_{\hat D}(s.p)}\sum_{o\in\mathrm{Ngbr}_{\mathrm{Depth}(s.p)}(s)}\alpha_{o,s}F_o(q),\qquad \mathrm{Depth}(s.p)\equiv\min\!\big(D,\,D+\log_4(W_{\hat D}(s.p)/\bar W)\big).$$

**$\log_4$ 的来历**：八叉树降一整层，节点宽度 ×2、面积 ×4、覆盖的采样密度 ×4 —— 所以「密度比均值小 4 倍就粗一层」。**核宽度与样本所代表的面片半径成正比**：密处保细节，疏处去噪。原文用 David 左眼（§5.2，Fig. 7）证明这一步不是锦上添花：固定分辨率的 FFT 法在稀疏区把噪声当特征（一串疙瘩），Poisson 平滑掉它同时保住密集区细节。

### 七、和 FFT 版（Kazhdan 2005）的关系：附录 A 说它们数学上等价

2005 版用 Stokes 定理直接写指示函数的 Fourier 系数；本文用泊松方程。附录 A 证明两者等价：周期泊松方程在频域是 $-\lvert\zeta\rvert^2\hat u=\hat f$，故

$$\hat\chi=-\frac{1}{\lvert\zeta\rvert^2}\widehat{\nabla\cdot\vec V}=\frac{i}{\lvert\zeta\rvert^2}\,\zeta\cdot\hat{\vec V},$$

正是 [Kaz05] 的式子。**等价但不同价**：FFT 需要规则周期网格，时间 $O(r^3\log r)$、空间 $O(r^3)$；Poisson 的八叉树把 $r^3$ 换成 $O(\text{表面大小})$。**「等价」的是数学问题，「不等价」的是可解规模。**

## Technical Approach

| 步骤 | 做什么 | 关键式 / 数字 |
|---|---|---|
| 1. 定义梯度场 | 平滑指示函数的梯度 = 被平滑的法线场 | $\nabla(\chi_M*\tilde F)(q_0)=\int_{\partial M}\tilde F_p(q_0)\vec N_{\partial M}(p)\,dp$ |
| 2. 离散 $\vec V$ | 样本面积 × 核 × 法线，求和 | $\vec V(q)\approx\sum_s\lvert P_s\rvert\tilde F_{s.p}(q)s.\vec N$；三线性分到 8 节点 |
| 3. 解泊松 | 最小二乘投影后解稀疏对称系统 | $\min_x\lVert Lx-v\rVert^2$；多重网格 CG + 块 Gauss–Seidel |
| 4. 自适应（非均匀） | KDE 密度加权 + 逐样本深度 | $W_{\hat D}$；$\mathrm{Depth}(s.p)=\min(D,D+\log_4(W/\bar W))$ |
| 5. 提取等值面 | 样本均值等值 + 八叉树 Marching Cubes | $\gamma=\frac1{\lvert S\rvert}\sum_s\tilde\chi(s.p)$（非均匀时加权平均） |

**基函数与稀疏性**：$F=(B(x)B(y)B(z))^{*3}$，分段二次，支撑 $[-1.5,1.5]^3$；同深度重叠 ≤ 124 节点；$L$ 每列 ≤ 125 非零；节点函数单位积分 $F_o(q)=F((q-o.c)/o.w)/o.w^3$。

**成本（Table 1，dragon；密度估计核深度 6）**：

| 八叉树深度 | 对应规则网格 | 时间 (s) | 峰值内存 (MB) | 三角形数 |
|---|---|---|---|---|
| 7 | $128^3$ | 6 | 19 | 21,000 |
| 8 | $256^3$ | 26 | 75 | 90,244 |
| 9 | $512^3$ | 126 | 155 | 374,868 |
| 10 | $1024^3$ | 633 | 699 | 1,516,806 |

**每加一层深度：时间 ×4.2 / ×4.8 / ×5.0，内存 ×3.9 / ×2.1 / ×4.5，三角形 ×4.3 / ×4.2 / ×4.0** —— 大致 ×4，即**时间与内存约与分辨率平方同阶**（原文：roughly quadratic in the resolution），因为节点只长在表面附近。

**Table 2（Stanford Bunny，深度 9；同一数据的八法对比）**：

| 方法 | 时间 (s) | 峰值内存 (MB) | 三角形数 |
|---|---|---|---|
| Power Crust | 380 | 2,653 | 554,332 |
| Robust Cocone | 892 | 544 | 272,662 |
| FastRBF | 4,919 | 796 | 1,798,154 |
| MPU | **28** | 260 | 925,240 |
| Hoppe et al. 1992 | 70 | 330 | 950,562 |
| VRIP | 86 | **186** | 1,038,055 |
| FFT（Kazhdan 2005） | 125 | 1,684 | 910,320 |
| **Poisson（本文）** | 263 | 310 | 911,390 |

**Poisson 在这张表里既不是最快也不是最省内存的** —— 作者自己写了：*"although in this experiment, our method is neither fastest nor most memory efficient, its quadratic nature makes it scalable to higher resolution reconstructions."* 证据是 David 头（深度 11）：**215,613,477 个样本、1.9 小时、5.2 GB RAM、16,328,329 个三角形**；而 FFT 等效要两套 $2048^3$ 体素网格、**超过 100 GB**。（Bunny raw：362,000 点 / 十张深度图；Forma Urbis 片段 661a：30 次扫描 2,470,000 点；Happy Buddha：48 次扫描 2,468,000 点。）

## Key Contribution

1. **把重建写成「对指示函数的梯度算子求逆」**：$\nabla\chi\approx\vec V\to\Delta\chi=\nabla\cdot\vec V$。**这一步把「曲面从哪来」变成了一个椭圆边值问题的可解性** —— 之后所有的数值工具都是现成的。
2. **全局 + 稀疏可以同时成立**：没有局部块决策、没有混合权重，却在八叉树上用紧支撑节点函数得到稀疏、对称、良态的矩阵。**「全局」的含义具体化为「梯度在远离样本处被约束为 0」**，顺带解释了为什么游离曲面片少。
3. **可扩展的实现**：八叉树 + 多重网格共轭梯度 + 块 Gauss–Seidel，时间/空间 ∝ 重建表面大小，深度每 +1 约 ×4；第一次把「两亿级样本」的重建压到单机 5 GB。
4. **等值面取均值带来的尺度/符号不变性**：$\gamma$ 随 $\tilde\chi$ 同缩放 ⇒ 面积常数、法线幅值、整体朝向约定全都不影响结果。**「哪边是外」在 Poisson 里是规范选择，不是输入要求**（局部一致才是）。
5. **非均匀采样：权重 + 宽度双自适应**（$\mathrm{Depth}(s.p)=D+\log_4(W/\bar W)$），把「密度」翻译成「八叉树深度」，密处保细节、疏处去噪（David 左眼）。
6. **一份至今仍被引用的八方法对比表** + 与 VRIP（无 lipping、但不用视线）、与 FFT（等价、但可扩展）的精确对照 —— **它同时立了方法、也把「方法好坏要看数据模态」这件事写进了表格**。

## Why It Works

**一句话：它把「重建」变成了一个只认散度的最小二乘投影，而这个投影的离散化恰好只在表面附近非零。**

- **抗噪靠投影，不靠平滑参数**：$\Delta\chi=\nabla\cdot\vec V$ 只保留 $\vec V$ 的无旋分量；噪声/不一致造成的旋度分量不进方程。核宽度决定「多宽算平滑」，但「取哪种分量」是方程本身写死的。
- **无游离片靠远场约束**：$\nabla\chi$ 在整个空间被约束为 0（$\vec V$ 在远离样本处是 0），不像局部隐式只在样本附近有约束。
- **水密靠全局解**：所有样本同时进入一个方程，缺失区域被调和填充 —— 这既是它能补洞的原因，也是它会「多补不该补的」（佛像两脚）的原因，**同一个性质的两种面孔**。
- **可扩展靠「分辨率跟着表面走」**：表面面积 $O(r^2)$、体积 $O(r^3)$，八叉树节点数 ∝ 表面；紧支撑让每列非零数是常数（≤125），多重网格让迭代次数不随分辨率爆。
- **尺度不变靠 $\gamma$ 取均值**：等值面集合 $\{\tilde\chi=\gamma\}$ 对 $\tilde\chi\mapsto c\tilde\chi$ 不变 ⇒ 所有「不知道的全局常数」都被吸收。
- **$\log_4$ 里的 4 不是调参**：八叉树降一层面积 ×4，密度与面积成反比 —— 宽度自适应被写成了一个向上取整的对数公式。

## Limitations

**作者自陈（§5.2 末 + §6）**：

1. **不吃采集模态信息**：*"A limitation of our method is that it does not incorporate information associated with the acquisition modality."* 佛像两脚之间没有样本 → Poisson（右）把两脚**连在一起**；VRIP（左）用视线做 space carving 反而能分开。**水密性在错误的地方是缺陷。**
2. **未来工作三条**（§6）：利用样本置信度；把扫描过程的视线信息纳入求解；支持 out-of-core 处理超大数据集。
3. **法线是输入、不是输出**：Bunny 实验里法线是用邻域点估计的；朝向错了或噪声大了，$\vec V$ 直接错（全局翻号无妨，局部翻号致命）。
4. **纯经验、无理论保证**：没有误差界、没有「什么采样条件下保证重建出同胚曲面」的定理；与 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] 的 "unable to give guarantees" 一样停在实验上。
5. **非均匀处理是启发式**：KDE + $\log_4$ 深度没有分析（什么时候估错密度、什么时候反而过平滑），$\hat D$ 要人手选（Table 1 用了 6）。
6. **不做特征保护**：隐式场是平滑的；虽然对 VRIP 的「lipping」完胜，但锐边仍是被平滑近似出来的，没有特征检测/锐化项。（原文 §5.2 的 sharp creases 对比是相对 VRIP 而言。）
7. **固定最大深度 $D$**：细于 $2^{-D}$ 的细节原理上取不出来；$D$ 与内存/时间直接挂钩。
8. **后续已被改进的点（[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]]，本库已入库）**：2013 的 **Screened Poisson** 把点值约束 $\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$ 加回能量（缓解过平滑、让等值面更贴样本），并加 Neumann 边界、把复杂度压到 $O(|P|)$ —— 今天工具链里的「Poisson」多半是这一版。**单靠全局 $\gamma$ 治漂移不够**（噪声 / 离散误差 / 密度估计误差让 $\tilde\chi$ 在样本处漂移不一致）。

## Game Development Relevance

**不是运行时算法，而是「真实世界 → 游戏资产」这条离线管线的标准中段。**

- **扫描件 / 摄影测量后处理**：实物道具、场景、角色头部的点云 → 水密三角网格。原始扫描带噪声、有洞、非均匀；Poisson 一次给出「含水密、去噪、补洞、任意分辨率」的结果（Table 2 里它 263 s / 310 MB 的成本对一个道具完全可接受）。**输出水密 ⇒ 可直接做碰撞、体素化、布尔、减面 / 重拓扑前的干净底模。**
- **「水密」是双刃剑**：[[Normal Orientation]] / 扫描资产的经验里，两脚被连、手指粘连、枝叶被糊成片 —— 这正是 Fig. 6 的佛像脚问题在游戏资产里的翻版。**要分离的部件必须在重建前分开跑或事后切**，因为算法看不见「视线」。
- **碰撞体 / 物理代理**：水密 + 多分辨率（八叉树深度）天然对应「视觉网格高分辨率、碰撞代理低分辨率」两套深度参数 —— 同一份点云跑两次不同 $D$ 即可（Table 1 的 ×4 律就是预算表）。
- **SDF / 体素管线的上游**：Poisson 给的是指示函数 $\tilde\chi$，它的等值面只是其中一个切片；同一份场可做体素化、可做 LOD。
- **朝向问题的下游**：本库 12-14 建 [[Normal Orientation]]、12-15 读 [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]]，都在解决「送进 Poisson 的法线怎么定向」。**Poisson 对整体朝向是规范不变的、对局部不一致是脆弱的** —— 这条判据决定了管线里「定向」这一步必须做在 Poisson 之前，且必须做对。
- **反面教材价值**：它说明了「一个漂亮的偏微分方程 + 一个漂亮的数值实现」如何把一个 1992 年 NP-hard 启发式管线推进到亿级样本 —— 也说明了**没有理论保证的经验算法可以统治工业二十年**。

## Unreal Engine Relevance

**无直接映射（引擎内没有 Poisson 重建机制）。** 能挂上的只有离线资产导入侧：扫描件/摄影测量网格在进 UE 之前用外部工具（MeshLab / CloudCompare / Open3D / PoissonRecon 或 DCC 自带）做水密化与补洞；UE 里的 Geometry Script 处理的是已有动态网格，不做点云→网格的泊松求解。**不要为它硬造一个 UE 条目。**

## Technology Evolution

```text
1992  Hoppe       逐点切平面 → 有符号距离 → 零集；图传播定向（本库）
1996  VRIP        深度图 → 体积网格；视线 + space carving
2001  Power Crust / FastRBF   组合路线 / 全局 RBF
2003  MPU         八叉树 + 局部隐式 + 单位分解
2005  Kazhdan FFT 指示函数 + Stokes → Fourier 系数（规则网格，r³）
  ↓
2006 ★ Poisson    指示函数 + 散度定理 → 泊松方程
        · 八叉树局部支撑基 → 稀疏对称（每列 ≤125）
        · 多重网格 CG + 块 Gauss–Seidel
        · 等值面均值 γ → 尺度 / 整体符号无关
        · 密度 KDE + 宽度自适应（D + log₄(W/W̄)）
  ↓
2013  ★ Screened Poisson（Kazhdan–Hoppe，本库）：点值约束（对偶 screening）+ Neumann + O(|P|) 求解器
2013  GWN（本库）：换积分核；阈值 0.5 要求绝对朝向
2018  Fast WN（本库）：O(log m)
2020s 神经隐式 / 3DGS 重建：场 = 网络（本库外）
2026  Shi 2026（本库）：同一条散度定理换成「哪边是外」的连续反问题
```

**没变的那一句**：**「曲面是一个场的等值面」** —— 1987 Marching Cubes 给出提取器，1992 Hoppe 给出一个局部拼的场，2006 Poisson 给出一个全局解的场，2013 之后换核、换网络，**没有一家换掉「先有场、再取等值面」。** 变化的只是「场的方程从哪来」。

## Relationships

### Based On

- [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] —— 问题定义（定向点 + 隐式框架 + 等值面）与「先朝向、再取零集」的骨架。
- **散度定理 / 指示函数**（引理 Eq. 1 的全部证明）。
- **Kazhdan 2005（FFT 法，本库外）** —— 指示函数路线与密度加权；附录 A 证明本文与它数学等价。
- [[Multigrid|多重网格]] 与 [[Isosurface Extraction|等值面提取]]（八叉树 Marching Cubes）—— 数值机器。

### Extends

- [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] —— 把「逐点切平面拼 $f$」换成「全局解 $\Delta\chi=\nabla\cdot\vec V$」；把 $f$ 的构造从几何问题变成偏微分方程问题。
- [[Isosurface Extraction]] —— 在「决定 ⓿ 场从哪来」那张表里，本文是「解泊松方程」这一行的正主。
- [[Multigrid]] —— 八叉树分层 + 受限空间共轭梯度 + 块 Gauss–Seidel，是库内「多重网格用于几何」的经典样本。

### Contrasts

- **VRIP**：用视线、可 space carving（能分开佛像两脚），但距离函数沿视线增长 → 锐折处 **lipping**；Poisson 与视点无关、锐折干净，但**眼睛是闭的**。**「用不用采集模态」是一条真实的取舍线。**
- **组合方法（Power Crust / Robust Cocone）**：插值 ⇒ 噪声长在面上；Poisson 全局拟合 ⇒ 抗噪。
- **局部隐式（FastRBF / MPU）**：只在样本附近约束 ⇒ 游离片；Poisson 远场约束梯度为 0。
- **全局 RBF**：核全局支撑 ⇒ 稠密病态；Poisson 基函数挂在八叉树节点上 ⇒ 稀疏良态。
- [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]]：**同一套势论，一个是算法（无保证），一个是理论（无离散）** —— Poisson 假定法线已定向、问「场怎么解」；Shi 假定曲面已给定、问「朝向被什么信息唯一决定」。

### Related

- [[Normal Orientation]] —— 本文对整体朝向是规范不变的，对局部不一致脆弱；定向必须在上游做对。
- [[Generalized Winding Number]] —— 同为「隐式场 + 等值面」，绕数用体积分核构造场、阈值 0.5 要求绝对朝外；Poisson 用泊松方程构造场、等值面取均值无需绝对朝外。
- [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] —— 同一问题的另一条隐式路线。
- [[Surface Reconstruction]] —— 本文是该主题的枢纽节点。
- [[Sparse Volumetric Representation]] —— 八叉树/稀疏体积的相邻主题。
- [[Walk on Spheres]] —— 解泊松/拉普拉斯方程的另一条 Monte Carlo 路线（本库已有页面）。
- [[Lorensen 1987 — Marching Cubes A High Resolution 3D Surface Construction Algorithm|Lorensen 1987]] —— 等值面提取器。
- [[Self-Intersection]] —— 水密重建不保证无自交（本库主题）。

### Followed By

- [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013, Screened Poisson Surface Reconstruction]]（ACM TOG 32(3):29，DOI `10.1145/2487228.2487237`）—— 本文的直接续作：**把点当值用**（$\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$，$L+\alpha m$ 同稀疏）、$2^d$ 尺度无关、Neumann 边界、聚簇 + 共形八叉树 $O(|P|)$；$\alpha=0$ 严格退回本文。**2026-12-21 入库**。
- [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]] —— 2022：把本文**当黑盒**迭代 —— 每轮用本文的 screened 变体重建，再用等值面的向内法线回灌法线，**删掉「输入必须定向」这个前提**（随机初始化 5–30 轮收敛；无收敛证明、只出水密）。
- [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]] —— 2026：换战场到 3DGS —— 以 [[Projective Normal Field]]（轴张量 $nn^\top$ 的凸松弛）替代有向法线，再拧高斯朝向/位置。
- [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] —— 12 年后回到同一条恒等式的理论侧。

## Personal Knowledge State

`Normal`。

**Easy 入口**：指示函数（内 1 外 0）、散度定理、Marching Cubes 取等值面、「泊松方程 $\Delta u=f$」的名字 —— 这些都是图形学常识，不需要教。

**Normal 的核心是三条**：
1. **关键引理**：$\nabla(\chi_M*\tilde F)$ = 被平滑的表面法线场（散度定理三行）—— **法线场就是指示函数的梯度的样本**；
2. **为什么是泊松**：$\vec V$ 不可积（有旋度）⇒ 最小二乘 ⇒ $\Delta\chi=\nabla\cdot\vec V$，**取散度 = 丢掉旋度 = 抗噪的数学来源**；
3. **等值面取均值 $\gamma$** ⇒ 尺度与整体符号无关；**局部朝向不一致仍然致命**（整体朝向只是规范）。

**Hard**：
- **离散化的能量视角**：$\min_x\lVert Lx-v\rVert^2$ 中 $L$ 的对称性来自分部积分，解只在投影意义下满足方程；$\tilde\chi$ 的常数偏移与 $L$ 的零空间。
- **多重网格 / 块 Gauss–Seidel 的收敛性**（原文只说是「类多重网格」，没有定理）；每列 125 非零带来的内存常数。
- **KDE + $\log_4$ 自适应深度的分析缺失**：为什么是 $D+\log_4(W/\bar W)$ 而不是别的；什么时候会估错。

## Learning Value

- **对做资产的人**：解释了三条日常经验 —— ① 为什么 Poisson 出来的东西**总是水密的**（两脚粘连不是 bug，是全局解的必然）；② 为什么**先定向再重建**（整体翻号无所谓，局部打架致命）；③ 为什么工具里那个 `depth` 参数一加就是 4 倍的时间/内存/面数（Table 1 的 ×4 律，可直接当预算表）。
- **对做架构 / 读论文的人**：**「换个未知量，问题就从组合变成分析」**的第二个样本 —— Hoppe 1992 的未知量是图上的二元符号（NP-hard → 启发式），Poisson 的未知量是一个场（线性方程 → 多重网格）。**同一个输入、同一个输出，难度完全换了地方。** 以后看到「我们把它写成了一个方程」，先问：**方程的解对什么不变（规范），对什么敏感（一致性）。**

## Visualization

![[Research/Files/Pictures/Kazhdan 2006 — 图1 指示函数梯度与等值面.png]]
**读图**：（同 TL;DR）定向点 → 指示函数梯度 → 指示函数 → 等值面。**核心一眼**：梯度场在远离表面处为 0。**（Fig. 1，Kazhdan 等 2006）**

![[Research/Files/Pictures/Kazhdan 2006 — 图2 犰狳扫描与指示函数切片.png]]
**读图**：左 = Armadillo Man 的扫描点；中 = **指示函数沿一个平面的切片**（内部深、外部浅，边界一圈模糊过渡）；右 = Poisson 重建网格，**蓝色平面就是中间那张切片的平面**。**看点**：中图不是 SDF 也不是 TSDF —— 是解出来的 $\tilde\chi$；它的等值面就是右图的表面。**（Fig. 2，Kazhdan 等 2006）**

![[Research/Files/Pictures/Kazhdan 2006 — 图4 兔子八种重建对比.png]]
**读图**：Stanford Bunny 同一数据的八法对比 —— **(a) Power Crust / (b) Robust Cocone**：插值法，噪声直接长在表面上（表面发颗粒）；**(c) FastRBF / (d) MPU**：只在样本附近约束隐函数 → 出现游离曲面片（(d) 兔子左前方能看见悬空的片/团）；**(e) Hoppe 1992**：平滑掉噪声但细节发糊；**(f) VRIP / (g) FFT / (h) Poisson**：噪声下都能准确重建，**(g) 与 (h) 肉眼几乎一致** —— 这是「八叉树自适应没有丢掉高频信息」的确认。**（Fig. 4，Kazhdan 等 2006）**

![[Research/Files/Pictures/Kazhdan 2006 — 图6 佛像脚底被连通.png]]
**读图**：Happy Buddha —— **左 VRIP、右 Poisson**。上方全景：两脚之间**没有样本**，右图（Poisson）把两脚连在一起，左图（VRIP）用视线做 space carving 把它们分开。下方放大的是衣褶：左（VRIP）的折线发毛、有层状伪影（**lipping**：距离函数沿视线而非表面法线生长），右（Poisson）折痕利落、与视点无关。**同一张图里同时有 Poisson 的胜与败。**（Fig. 6，Kazhdan 等 2006）

![[Research/Files/Pictures/Kazhdan 2006 — 图7 大卫眼周自适应滤波对比.png]]
**读图**：大卫左眼周围。**(a) 输入样本**：红圈（上眼睑上方）是凹区、只有少数扫描以掠射角看到 → 稀疏且噪声大；蓝圈（下眼睑下方）密集。**(b) 固定分辨率 FFT**：红圈里长出一串高频疙瘩（把噪声当特征）。**(c) Poisson（自适应宽度）**：红圈被平滑，同时蓝圈的细节保留。**看法：核宽度能按样本局部密度逐点变，是 $\mathrm{Depth}(s.p)=D+\log_4(W/\bar W)$ 唯一的证据。**（Fig. 7，Kazhdan 等 2006）

## Notes

- **入库日期 2026-12-15**。Eurographics Symposium on Geometry Processing (SGP) 2006, pp. 61–70，10 页，PDF 12,660,847 B，DOI `10.2312/SGP/SGP06/061-070`。PDF 来源 `https://www.cs.jhu.edu/~misha/MyPapers/SGP06.pdf` 一次 200（**作者主页直链**，本库第三次验证这一路径）。
- **为什么是这篇（选题依据）**：[[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]、[[Normal Orientation]]、[[Isosurface Extraction]]、[[Multigrid]] 四处都记着「**Poisson 2006 在本库外**」的账；12-14 建 Normal Orientation 时时间线停在 2020s，正好缺 2006 这一站。**今天把它结清，同时新建 [[Surface Reconstruction]] 作为主题页。**
- **与 12-14 Hoppe 1992 的一句话关系**：**同一道题，Hoppe 的 $f$ 是「逐点切平面 + 图传播符号」局部拼出来的；Poisson 的 $\chi$ 是全局解一个椭圆方程解出来的。** 骨架（定向点 → 隐式场 → 等值面）没变。
- **与 12-15 Shi 2026 的一句话关系**：**同一条散度定理（$\nabla(\chi*\tilde F)=\int F\nu$）** —— Poisson 把它当构造引理、放在 $\mathbb R^3$ 每一点；Shi 把它当边界约束、放在 $\Sigma$ 上。**Poisson 无理论保证，Shi 无离散化** —— 各自缺的那一半正好是对方有的，但两边都还没接上。
- **一处读公式时的符号约定**：论文用的是**内向法线**（inward-facing normal），$\nabla\chi$ 指向内（因为内 1 外 0）。今天多数库给的是外向法线 —— **整体翻号不影响等值面**（$\gamma$ 同变），但推导时别把符号搞反。
- **图的选择**：本库提取并嵌入 Fig. 1（矢量图，区域渲染）、Fig. 2 / 4 / 6 / 7（嵌入位图，xref 92 / 144 / 160 / 163）。未嵌：Fig. 3（dragon 深度 6/8/10 三层）、Fig. 5（Forma Urbis 片 VRIP vs Poisson）、Fig. 8（David 头 depth 11 多视角）。
- **实现生态（记名，非本库页面）**：作者维护的 **PoissonRecon**（GitHub `mkazhdan/PoissonRecon`）是 C++ 参考实现；CGAL 有 `CGAL::poisson_surface_reconstruction_3`；MeshLab 的滤镜叫 Screened Poisson Surface Reconstruction；CloudCompare 有 PoissonRecon 插件；Open3D 有 `create_from_point_cloud_poisson`。**它们默认跑的多半是 2013 年的 Screened 版**（[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan 2013]]，本库已入库）。
- **2026-12-21 补记（Screened 入库）**：[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] 入库。对本页三处提法的修正 / 补充：① 本页说「水密靠全局解」—— 2013 的 Neumann 边界表明**水密是 Dirichlet 的产物**（缺数据处 Neumann 让面开到边界）；② 本页说「不吃采集模态」—— 2013 的 $w(p)$ 预留了置信度权重（默认 1）；③ 本页的 $\chi\in\{0,1\}$ + 等值面取 $\gamma$，2013 改成 $\chi\in\{\pm\tfrac12\}$、零点即等值面。**本文是「场怎么来」，2013 是「点怎么进」。**
- **同批被对比的方法（记名）**：Power Crust [ACK01]、Robust Cocone [DG04]、FastRBF [CBC∗01]、MPU [OBA∗03]、VRIP [CL96]、Hoppe et al. [HDD∗92]、FFT [Kaz05] —— 名字留在正文表与 Notes 里，不单独建页。
- **术语**：$\chi_M$ = 指示函数；$\tilde F$ = 平滑滤波器（compact-support 近似高斯）；$F_o$ = 八叉树节点函数；$\vec V$ = 从样本构造的梯度场；$L$ = 拉普拉斯投影矩阵；$\gamma$ = 等值；$W_{\hat D}$ = 核密度估计。
- **一个未追的线索**：原文提到梯度域操作（tone mapping [FLW02]、无缝编辑 [PGB03]、网格编辑 [YZX∗04]）与本文同源 —— **「改梯度、解泊松、要全局最一致解」是一整族技术**，本库的 [[Walk on Spheres]] / [[Isosurface Extraction]] 只是一角；若以后撞上梯度域图像处理或 Poisson 网格编辑，可回接。
