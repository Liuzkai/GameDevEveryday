---
type: paper
title: "Screened Poisson Surface Reconstruction"
authors: ["Michael Kazhdan", "Hugues Hoppe"]
year: 2013
published: "2013-06"
venue: "ACM Transactions on Graphics 32(3), Article 29, 13 pages（SIGGRAPH 2013）"
url: "https://hhoppe.com/screenedpoisson.pdf"
doi: "10.1145/2487228.2487237"
code: "https://www.cs.jhu.edu/~misha/Code/PoissonRecon/"
project_page: "https://hhoppe.com/proj/screenedpoisson/"
category: ["geometry-processing", "surface-reconstruction", "implicit-surface", "poisson-equation", "screened-poisson", "multigrid", "finite-elements"]
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: "Industry Adopted（作者维护的 PoissonRecon 即此实现；CGAL / MeshLab / CloudCompare / Open3D 的 Poisson 入口都用到它；iPSR 2022 直接把它当黑盒内核）"
user_level: Normal
status: unread
---

# Kazhdan & Hoppe — Screened Poisson Surface Reconstruction (2013)

## TL;DR

**2006 的 Poisson 只用「一个全局常数偏移 $\gamma$」去对样本；2013 把样本本身加回能量当软约束：$\chi(p)=0$。于是方程从 $\Delta\chi=\nabla\cdot\vec V$ 变成 screened Poisson 方程 $(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$ —— 困难不在「加一项」，而在「这一项的内积只定义在点集上（测度为零），和梯度项的内积不是同一个域」，所以要一个在两个内积之间搬运的算子 $\tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$（离散：$M^{-1}m$）。答案是：只加稀疏矩阵 $\alpha m$，与拉普拉斯 $L$ **同稀疏**，多重网格照用。**

- **能量（式 3–4）**：$E(\chi)=\langle\vec V-\nabla\chi,\vec V-\nabla\chi\rangle_{[0,1]^3}+\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$，其中 $\langle F,G\rangle_{(w,\mathcal P)}=\frac{\mathrm{Area}(\mathcal P)}{\sum w(p)}\sum_{p\in\mathcal P}w(p)F(p)G(p)$ —— **体上的积分 + 点上的求和**。$\alpha$ 管「贴点」与「贴梯度」的取舍；实现里 $w(p)=1$（**也可以放置信度**）。
- **方程（式 6，附录 A）**：$(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$，$\tilde I$ 由 $\langle\tilde I(F),G\rangle_{[0,1]^3}=\langle F,G\rangle_{(w,\mathcal P)}$ 定义；传统 screened Poisson 的两个内积相同 ⇒ $\tilde I=\mathrm{Id}$，这里是**对偶 screening（dualized screening）**。
- **稀疏性不变**：$A_{ij}=\langle\nabla B_i,\nabla B_j\rangle+\alpha\langle B_i,B_j\rangle_{(w,\mathcal P)}$；$B_i(p)B_j(p)\neq0$ 只在支撑重叠处 —— 那里拉普拉斯本来就有非零项。
- **尺度无关筛选（§4.3）**：第 $d$ 层的筛选权乘 $2^d\alpha$。细化一层时拉普拉斯项缩 $1/2$、点值项缩 $1/4$（Laplacian ×4、体积分 ×1/8；面积分 ×1/4）⇒ 每层翻倍才能平衡。**不加 $2^d$ 的后果（Fig 2）**：解只在样本附近正确、远离样本回到 0 ⇒ 包围盒附近长出**假曲面片**。加了之后：深度 $D$ 的解 ≡ 把点缩放 $1/2$ 在深度 $D+1$ 的解。
- **Neumann 边界条件（§4.4）**：2006 只实现 Dirichlet（边界上 $\chi=-1/2$，把面封在包围盒里）；2013 补了 Neumann（$\partial\chi/\partial n=0$）——**数据缺失处，面可以一直延伸到包围盒边界而不是自动封口**（Fig 3 Angel：只扫了正面，Dirichlet 在到达边界前就封死，Neumann 让它延伸出去）。**「水密」因此是 Dirichlet 边界条件的产物，不是泊松方程的必然。**
- **复杂度（§5）**：基本求解器 $O(|P|\log|P|)$（无筛选）/ $O(|P|\log^2|P|)$（有筛选，因为逐点累加每个 $A^{dd'}$ 要 $O(|P|)$）；**层级点聚簇**（QSplat 式）把筛选的 $A^{dd'}$ 降到 $O(|P_d|)=O(4^d)$；**共形八叉树**（互可见 → 累积向量）把跨层减约束的 $d$ 因子消掉 ⇒ **$O(|P|)$ 线性**。结果：新实现 $\alpha=0$ 比 2006 原版快 2–3×；**带筛选仍比 2006 原版快**（David 深度 11：609 s vs 1710 s）。
- **数字**：David 头 11.4M 点、深度 10（有效 $1024^3$）：6.8M vs 6.9M 三角、230 s vs 272 s（单线程，$\alpha=0$ 新实现 vs 筛选；**2006 原版 412 s**）；Table I 见下。精度：真实扫描（Awakening 10M / Bunny 0.2M / David 11M / Lucy 1.0M / Neptune 2.4M）上 **Screened 的 RMS 永远低于 Poisson 与 Wavelet**、与 SSD 相当或更好；均匀清洁数据（Fandisk / Armadillo / Dragon / Raptor，100K & 1M）锐边更清晰，Wavelet 在光滑面上长出假高频；Berger 基准上 **SSD 离真值更近（只因为它更会在缺失数据处外推）**、Screened 最贴输入点。
- **冷水**：① **过拟合**——输入有错配/噪声时 screening 把伪影插值出来（Fig 7 Lucy 的「麻点」；Fig 8 噪声 Eagle）；② α=4 是经验值，噪声大时应降 α（保 SPN=1），最极端 α=0 退回无筛选；③ 缺失数据外推不如 SSD（作者把「Laplacian + bilaplacian 混合」列为未来工作）；④ 仍**无理论保证**；⑤ **点对曲面 RMS 会奖励过拟合**（Lucy 更贴数据但更难看）——作者自己点破；⑥ 最大误差被弃用（对离群点太敏感）。
- **一句话定位**：[[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] 说「曲面是指示函数的等值面」；本文说「**把点当值用**，这个等值面才是你的等值面」—— 今天工具链里那个「Poisson」默认就是它。

![[Research/Files/Pictures/Kazhdan 2013 — 图1 David头 经典Poisson与Screened对照.png]]
**读图**：左半 = 经典 Poisson，右半 = Screened（David 头，11.4M 点，深度 10）；每组左为全头、右为眼部放大，**红线/蓝线是剖面位置**；最右是沿该线的深度 $z(x)$ 剖面，**黑点是附近的输入样本** —— 经典 Poisson 的红线光滑但偏离点云，Screened 的蓝线**贴着点走**（既不那么平、也不抖）。注：图注说明左用 Dirichlet、右用 Neumann，**底座等处两者边界条件不同**。（Fig. 1，Kazhdan & Hoppe 2013）

## Problem

**输入**：带**内向**法线的定向点集 $\mathcal P$；**输出**：水密三角网格（与 2006 同一问题）。

2006 版已经把重建写成 $\Delta\chi=\nabla\cdot\vec V$，对噪声、错配、非均匀采样都稳 —— 但**「稳」的另一面是过平滑**：好几篇工作（Alliez 2007；Manson 2008；Calakli & Taubin 2011；Berger 2011；Digne 2011b）都指出它「趋向把数据抹平」。原因有两层：

1. **数据只以一个常数进入**：2006 的等值面取 $\gamma=\frac1{|\mathcal P|}\sum_p\tilde\chi(p)$（全局偏移），把整体尺度吸收掉 —— 但如果噪声 / Galerkin 离散误差 / 采样密度估计误差让 $\tilde\chi$ 在样本处**漂移得不一致**，**没有任何一个全局偏移能同时对**；
2. **场是平滑的**：指示函数在 B 样条基里被展开，细于网格的特征被基函数截掉。

**要解决的问题**：把点**显式地**变成插值约束（软约束即可），让等值面穿过样本；同时不能丢掉 2006 的可扩展性（八叉树 + 多重网格、稀疏矩阵、$O(|P|)$ 级成本）。

**一个非平凡处**：梯度约束定义在**整个三维空间**，而位置约束只定义在**点集**（一张 2D 流形附近的、测度为零的集合）上 —— 两者的内积不在同一个域里。传统的 screened Poisson（图像 / 几何处理：Nehab 2005；Bhat 2008；Chuang & Kazhdan 2011）里两个约束在同一个 2D 参数域上，筛选项就是恒等算子；这里不是。

## Historical Context

- **1992 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]**：定向点 → 有符号距离 → 零集；无保证。
- **2006 [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]]**：$\vec V$ 变指示函数 $\chi$（内 1 外 0），解 $\Delta\chi=\nabla\cdot\vec V$；等值面取样本均值 $\gamma$；八叉树 + 类多重网格 CG。**没有点值约束**。
- **2008 Manson 等 Wavelet**：紧支撑正交小波，系数靠积分直接算、**不用解线性系统**；快，但表面有导数不连续。
- **2011 Calakli & Taubin SSD**：把 signed distance 在点处约束为 0、导数对齐法线、Hessian 光滑正则 ⇒ **明确拟合点**、精度好 —— 但 Hessian 项 ⇒ 算子四阶（bilaplacian），条件数平方级，且用一次性 CG 解（$O(N^{1.5})$），高分辨率慢、内存大。**它直接启发了本文**：能不能用二阶（拉普拉斯）系统 + 多重网格，也把点拟合进去？
- **2005 Nehab 等**：位置 + 法线同时拟合 —— 事后被看出是 screened Poisson 的一个解（同域）。
- **2008 Bhat 等**：2D screened Poisson 的 Fourier 分析（梯度域）；**2011 Chuang & Kazhdan**：用 screened Poisson 做交互各向异性几何处理。
- **本文（2013）**：把这些缝在一起 —— 对偶 screening（稀疏点上的值约束）+ 与 2006 完全相同的有限元离散 + 尺度无关的 $2^d$ 平衡 + Neumann 边界 + 线性复杂度求解器。**结果是它成了工具链里的默认「Poisson」**（iPSR 2022 仍然把它当唯一内核）。

## Previous Work

| 方法 | 怎么处理「贴不贴点」 | 代价 / 短板 | 与本文的关系 |
|---|---|---|---|
| **Poisson 2006** | 不贴：只有一个全局偏移 $\gamma$ | 过平滑；误差导致漂移时无解 | **Based On**：同一个能量 + 拉普拉斯项 |
| **Wavelet（Manson 2008）** | 不贴：积分直接算系数 | 快、无线性系统；导数不连续、假高频 | 对照基线（准确性差） |
| **SSD（Calakli & Taubin 2011）** | 贴在 signed distance 上（值=0 + 法线 + Hessian 正则） | 四阶系统、$O(N^{1.5})$、内存/参数敏感 | **灵感来源**；精度对手，外推更好 |
| **Nehab 2005** | 位置 + 法线同时拟合（已知 2D 参数域） | 只管已知参数域；不是隐式重建 | **传统 screened Poisson 的样本**（同域，$\tilde I=\mathrm{Id}$） |
| **Digne 2011b 尺度空间网格化** | 直接插值滤波后的点子集 | 锐细节好，但法线高频振荡 | 与「数据插值」的对照（Fig 10） |

## Core Idea

### ① 从「一个全局偏移」到「点上的值约束」

先把指示函数**换个零点**：2006 用 $\chi\in\{0,1\}$、等值面取均值 $\gamma$；本文直接令 $\chi=\tfrac12$ 在内、$-\tfrac12$ 在外，**零点就是等值面** —— 于是「贴点」=「让 $\chi(p)=0$」，约束值正好是零，**右端项 $b$ 不用改**。

能量（式 3）：

$$
E(\chi)=\int \big\lVert \vec V(p)-\nabla\chi(p)\big\rVert^2\,dp
+\alpha\cdot\frac{\mathrm{Area}(\mathcal P)}{\sum_{p\in\mathcal P} w(p)}\sum_{p\in\mathcal P} w(p)\,\chi^2(p).
$$

简写（式 4）：

$$
E(\chi)=\langle\vec V-\nabla\chi,\vec V-\nabla\chi\rangle_{[0,1]^3}+\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)},\qquad
\langle F,G\rangle_{(w,\mathcal P)}=\frac{\mathrm{Area}(\mathcal P)}{\sum_p w(p)}\sum_{p\in\mathcal P} w(p)\,F(p)\,G(p).
$$

- $\mathrm{Area}(\mathcal P)$ 是重建曲面的面积，用 2006 的局部采样密度估计（相当于把「点求和」按表面积归一）；
- $w(p)$ 默认 1，**可以用样本置信度**（这是 2006「不吃采集模态」那条限制的一个（很轻的）补丁）；
- $\alpha$ 是「贴梯度」与「贴值」的取舍：$\alpha=0$ 退回 2006，$\alpha\to\infty$ 强制插值。

### ② 方程：$(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$ 与「对偶 screening」

对式 (4) 取一阶变分（附录 A）：

$$
\langle(\Delta-\alpha\tilde I)\chi,D\rangle_{[0,1]^3}=\langle\nabla\cdot\vec V,D\rangle_{[0,1]^3}\quad\forall D
\quad\Longleftrightarrow\quad
(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V,
$$

其中 $\tilde I$ 是**由内积定义的算子**：

$$
\langle\tilde I(F),G\rangle_{[0,1]^3}=\langle F,G\rangle_{(w,\mathcal P)}\qquad\forall G .
$$

- **为什么不是传统 screened Poisson**：传统情形两个内积是同一个（同在 $\Omega$ 上）⇒ $\tilde I=\mathrm{Id}$ ⇒ 就是 $(\Delta-\alpha)u=f$；这里梯度约束住在三维体积内积、值约束住在**点集内积**，所以 $\tilde I$ 要把「对点求值再求和」翻译回「对立方体上的函数做配对」—— 作者叫它 **dualized screening**；
- 用对偶空间的语言：$\tilde I=I_{[0,1]^3}^{-1}\circ I_{(w,\mathcal P)}$（$I$ 是把函数映到其线性泛函的对偶映射）；在有限维基底下，**$\tilde I$ 的矩阵就是 $M_{[0,1]^3}^{-1}\circ M_{(w,\mathcal P)}$**（体质量矩阵的逆 × 点质量矩阵）；
- **良定义性**：在无限维空间里 $\tilde I$ 不一定有定义；有限维（选了基）**总能定义**，且只要求 $M_{[0,1]^3}$ 可逆（B 样条线性无关 ⇒ 成立）—— 所以**即使某些基函数支撑完全不碰点，算子也有意义**（这正是「$\Lambda$ 一致」的离散保证）。

### ③ 离散：$L+\alpha m$，稀疏模式不变

Galerkin 离散（式 5）：

$$
A_{ij}=\langle\nabla B_i,\nabla B_j\rangle_{[0,1]^3}+\alpha\langle B_i,B_j\rangle_{(w,\mathcal P)},\qquad b_i=\langle\vec V,\nabla B_i\rangle_{[0,1]^3}.
$$

**关键观察**：$m_{ij}:=\langle B_i,B_j\rangle_{(w,\mathcal P)}=\frac{\mathrm{Area}(\mathcal P)}{\sum w}\sum_p w(p)B_i(p)B_j(p)$ 非零 ⇒ 存在样本点同时落在 $B_i,B_j$ 的支撑里 ⇒ 两个支撑重叠 ⇒ 拉普拉斯项 $\langle\nabla B_i,\nabla B_j\rangle$ 本来就有非零项。**$m$ 的支撑是 $L$ 的支撑的子集 ⇒ 稀疏模式完全不变**，仍可用同一套八叉树 / 多重网格（每行最多 $5^3=125$ 个非零，二阶 B 样条）。

级联多重网格（Algorithm 1）也照用：只是把「从 $d'$ 层解到 $d$ 层约束的转移矩阵」换成

$$
A^{dd'}_{ij}=\langle\nabla B^d_i,\nabla B^{d'}_j\rangle_{[0,1]^3}+\alpha\langle B^d_i,B^{d'}_j\rangle_{(w,\mathcal P)},
$$

它**不但去掉粗层已经满足的泊松约束，还把「粗层解在样本处不为零」的那部分欠账加回 $b_d$**。

### ④ 多层：为什么每深一层，筛选项要乘 $2^d$

若直接用同一个 $\alpha$ 跨所有层：**Fig 2 第二格**（Screened: ✗Scale-indep.）—— 解只在样本附近是对的，**越靠近包围盒面越回到 0**（因为体积分里拉普拉斯项压过了点上的值项），阈值化后会在包围盒附近**多出假的面片**。

作者令（式 5 的修改版）：

$$
A^{dd'}_{ij}=\langle\nabla B^d_i,\nabla B^{d'}_j\rangle_{[0,1]^3}+\mathbf{2^d}\alpha\langle B^d_i,B^{d'}_j\rangle_{(w,\mathcal P)} .
$$

**为什么是 2**：考虑与表面重叠的某八叉树节点那一行，看它的子节点行 —— 细化一层时：拉普拉斯的量级 ×4、体积分 ×1/8 ⇒ 贡献缩 $1/2$；面积分 ×1/4 ⇒ 点值项贡献缩 $1/4$。所以每深一层把筛选项乘 2，两项保持平衡。

**尺度无关性（可证的性质）**：把点集缩放 $1/2$、$\tilde w(p)=w(2p)$、$\tilde\chi(p)=\chi(2p)$、$\tilde{\vec V}(p)=2\vec V(2p)$，则 $E_{\tilde{\vec V}}(\tilde\chi)=\tfrac12 E_{\vec V}(\chi)$、$E_{(\tilde w,\tilde{\mathcal P})}(\tilde\chi)=\tfrac14 E_{(w,\mathcal P)}(\chi)$ ⇒ 逐层乘 2 的权重使**总能量只差一个常数倍 ⇒ 极小值不变**。于是：**深度 $D$ 的解 ≡ 把点缩放 $1/2$ 在深度 $D+1$ 的解** —— 「重建结果对输入点的尺度 / 包围盒大小不敏感」。

### ⑤ 边界：Neumann 把「封口」变成可选项

- **2006 用 Dirichlet**：边界上钉 $\chi=-\tfrac12$ ⇒ 不管有没有数据，面都要在包围盒边界前封住 ⇒ 水密。
- **2013 加 Neumann**：边界上 $\partial\chi/\partial n=0$。它与「远离样本处 $\vec V=0$」相容（自然边界条件）。**数据缺失时它更松**：Fig 3 的 Angel 只扫了正面 —— Dirichlet 版本在到达边界前收口成水密壳；Neumann 版本让曲面**一直延伸出包围盒边界**（此时网格在边界处是**开口的**）。
- 代价 / 偏置：如果曲面真的穿过定义域边界，**Neumann 会把穿出方向偏置成垂直于边界**。
- 论文 §6 全部实验取 $\alpha=4$、Neumann；并注明「Dirichlet 的数值结果与 Neumann 不可区分」（Fig 1 / 4(a) 底座处的差别来自边界条件）。

### ⑥ 复杂度：从 $O(|P|\log|P|)$ / $O(|P|\log^2|P|)$ 到 $O(|P|)$

假设点均匀分布在曲面上：八叉树深度 $D=O(\log|P|)$、第 $d$ 层节点数 $O(4^d)$、$A^{dd'}$ 非零元 $O(4^d)$（每行 ≤125）。

| 版本 | 关键动作 | 总复杂度 |
|---|---|---|
| 基本求解器 · 无筛选 | $A^{dd'}$ 逐项常数时间 | $O(\lvert P\rvert\log\lvert P\rvert)$ |
| 基本求解器 · 有筛选 | 每个点贡献常数行 ⇒ 每个 $A^{dd'}$ 花 $O(\lvert P\rvert)$；共 $\sum_d\sum_{d'<d}$ 对 | $O(\lvert P\rvertD^2)=O(\lvert P\rvert\log^2\lvert P\rvert)$ |
| **+ 层级点聚簇（§5.2）** | 粗层不必在**精确样本位置**约束（粗基函数是光滑的）：每层把落在同一节点里的点聚成**加权平均位置 + 权重和**（QSplat 式）⇒ 筛选的 $A^{dd'}$ 只要 $O(\lvert P_d\rvert)=O(4^d)$ | $O(\lvert P\rvert\log\lvert P\rvert)$ |
| **+ 共形八叉树（§5.3）** | 「互可见」（B 样条支撑重叠）的细格 ⇒ 要求其所有互可见粗格都在树里；于是**对深度 $d$ 节点可见的粗层解，可以完全用深度 $d-1$ 的系数表示**（累积向量 $\hat x$）—— 不用每层把所有更粗层都减一遍 | **$O(\lvert P\rvert)$** |

- **共形版（Algorithm 2）**：$\hat x_{d-1}=P^{d-1}_{d-2}\hat x_{d-2}+x_{d-1}$；$b_d\leftarrow b_d-A^{d}_{d-1}\hat x_{d-1}$；解 $A_dx_d=b_d$。$P^d_{d-1}$ 每列至多 $4^3$ 个非零 ⇒ 每步 $O(4^d)$；
- **聚簇的代价**：$O(|P|)$ 预处理；实测「执行时间降近一半、重建面视觉上不可区分」；
- 实现：C++ + OpenMP；每层用 CG 松弛；「累加 / 分发」两类算子，分发用 map-reduce（每线程复制 + 归并求和）。

## Technical Approach

**Algorithm 1 — Cascadic Poisson Solver（2006，基线）**

```text
for d in {0,...,D}:
    for d' in {0,...,d-1}:  b_d -= A^{d d'} x_{d'}       # 去掉粗层已满足的约束
    relax A_d x_d = b_d                                # 在第 d 层解
```

**Algorithm 2 — Conforming Cascadic Poisson Solver（2013）**

```text
for d in {0,...,D}:
    x̂_{d-1} = P^{d-1}_{d-2} x̂_{d-2} + x_{d-1}           # 上采样累积向量 + 加入本层解
    b_d -= A^{d}_{d-1} x̂_{d-1}                         # 只减一层
    relax A_d x_d = b_d
```

**实验设置（§6）**：$\alpha=4$、Neumann；Wavelet 用 Haar；SSD 的 value/normal/Hessian 权 $1/1/0.25$；Poisson / SSD / Screened 的 samples-per-node $=1$、bounding-box-scale $=1.1$（Wavelet 硬编码 1）。数据：真实扫描 Awakening 10M / Bunny 0.2M / David 11M / Lucy 1.0M / Neptune 2.4M（对半分为输入与验证）；清洁数据 Fandisk / Armadillo Man / Dragon / Raptor 各 100K 与 1M；Berger 基准 5 模型 × 多种虚拟扫描（非均匀、噪声、错配）。

### Table I（时间 s / 内存 MB / 顶点 ×10⁶；四核 i7 + 8 GB；`[x]` = 本文新实现但 $\alpha=0$）

| 模型 | 深度 | Poisson（原版）[$\alpha=0$ 新实现] | Wavelet | SSD | **Screened** |
|---|---|---|---|---|---|
| Neptune | 8 | 10 [13] | 3 | 275 | 14 |
|  | 9 | 25 [17] | 4 | 547 | 20 |
|  | 10 | 89 [36] | 6 | 3302 | 44 |
|  | 11 | 320 [105] | 9 | 15441 | 126 |
| David | 8 | 41 [45] | 9 | 492 | 48 |
|  | 9 | 108 [66] | 12 | 2355 | 73 |
|  | 10 | 412 [157] | 20 | 19158 | 182 |
|  | 11 | 1710 [522] | 43 | †119119 | 609 |

| 模型 | 深度 | 内存 MB：Poisson / Wavelet / SSD / Screened | 顶点 ×10⁶：Poisson / Wavelet / SSD / Screened |
|---|---|---|---|
| Neptune | 8 | 113 / 4 / 238 / 133 | 0.1 / 0.1 / 0.1 / 0.1 |
|  | 9 | 149 / 11 / 455 / 269 | 0.2 / 0.2 / 0.2 / 0.2 |
|  | 10 | 422 / 35 / 1247 / 604 | 0.9 / 0.7 / 0.9 / 0.9 |
|  | 11 | 1387 / 118 / 3495 / 1622 | 3.1 / 1.5 / 2.9 / 3.2 |
| David | 8 | 427 / 11 / 863 / 454 | 0.2 / 0.2 / 0.2 / 0.2 |
|  | 9 | 510 / 38 / 1724 / 932 | 0.8 / 0.7 / 0.8 / 0.9 |
|  | 10 | 1498 / 151 / 4895 / 2194 | 3.4 / 2.8 / 3.3 / 3.5 |
|  | 11 | 5318 / 545 / >8192 / 6188 | 12.8 / 7.3 / 11.6 / 13.3 |

（† SSD 在 David 深度 11 内存超 RAM，报的是 CPU 用户时间；注：$\alpha=0$ 的 d8 两例括号略大于原版——小规模下常数项与共形八叉树加节点所致。）

**读数**：① 深度每 +1，时间约 ×4（节点数 ×4）—— 两个 Poisson 都是「与节点数线性」的多重网格；SSD 是 $O(N^{1.5})$，深度 11 时 15441 s / 19158 s 彻底掉队；② 新实现 $\alpha=0$ 在 d10–d11 比原版快 2.5–3.3×（多线程只占其中 ×1.1–1.6）；③ **带筛选的 Screened 仍比 2006 原版快**（Neptune d11 126 vs 320 s、David d11 609 vs 1710 s），内存多约 15–17%（1387→1622；5318→6188 MB），顶点数基本同档；④ Wavelet 快一个量级（3–43 s）但精度差（见下）。

**精度（§6.1）**：

- **真实扫描（Fig 4）**：RMS（验证点到重建面）上 Screened **永远**优于 Poisson 与 Wavelet，与 SSD 相当或更小；剖面曲线可见 Poisson 过平滑、Wavelet 导数不连续；**作者弃用最大误差**（对离群点敏感，「不可靠、不说明问题」）。
- **清洁均匀数据（Fig 5）**：Fandisk / Raptor 的 1M 点、深度 10 —— Screened 最锐；**Wavelet 在 Fandisk 的光滑面上都长出高频假纹理**；双向 Metro RMS 上 Screened 同样最优。
- **Berger 基准（Fig 6）**：Anchor 的圆柱孔里**没有输入样本** —— **只有 SSD 在洞里给出低误差面**（它更会外推）；「点到面」的拟合误差上 Screened 最好。散点图（相对 Poisson 的误差比）：**离真值距离** SSD 最好；**法线夹角误差**（高频细节质量）SSD 与 Screened 相当 —— 作者解释：SSD 的优势主要来自缺失数据的外推，而非数据覆盖处的高频。

**讨论与限制（§6.3）**：

- **$\alpha$**：经验值 4；均匀无噪采样下，细离散时两项能量都趋于零（两项**相容**）—— 这是它比 SSD 好调的原因（SSD 的光滑能量只对平面为零，弯曲面都被罚 ⇒ 权重依赖几何与噪声）。
- **过拟合 1（错配，Fig 7）**：Lucy 右侧人脸的两片扫描错配（剖面底部黑点聚成两条曲线）→ Screened 在两条扫描之间**上下起伏出「麻点」**，视觉质量比 Poisson 差 —— **但点到面 RMS 反而更小**。同一张图同时证明：screening 会插值伪影，**且这个指标奖励过拟合**。
- **过拟合 2（噪声，Fig 8）**：多视图立体（噪声大）的 Eagle —— screening 放大噪声；**但曲面在很宽的 $\alpha$ 范围内稳定**（$\alpha=0,1,2,4,8,16$ 都出图）。增大 SPN（1→2→4）粗化八叉树能压噪但掉细节；**噪声数据的最佳策略是降 $\alpha$、保 SPN=1**；$\alpha=0$ 即退回无筛选（与 2006 的细微差别来自共形八叉树在稀疏处多出的叶节点）。
- **SSD 在噪声 Eagle 上（Fig 9）**：Hessian 权 $h=2\to1/32$ 扫一遍，很难同时保细节又不出假几何（喙尖「气球化」）。
- **与数据插值对比（Fig 10）**：Tanagra 1.6M 点 —— screening 后的结果更接近 Digne 等的尺度空间插值；插值在印章（seal）上锐细节更好，但在头部产生**法线高频振荡**。
- **未来工作（§7）**：Laplacian + bilaplacian 混合（把贵的 bilaplacian 只放到欠约束区域）；完整 V-/W-cycle；GPU；**带边界曲面**；range map / silhouette 等采集知识；按残差自适应细化八叉树。
- **无理论保证**：与 2006、Hoppe 1992 一样，没有任何收敛 / 误差 / 流形定理。

## Key Contribution

1. **把点值约束写进泊松能量**：$E=\langle\vec V-\nabla\chi,\vec V-\nabla\chi\rangle_{[0,1]^3}+\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$ —— 数据保真与梯度拟合同时在一个二阶能量里；$\alpha\to0$ 自动退化为 2006。
2. **「对偶 screening」的概念**：当值约束只定义在稀疏点集上，screened Poisson 方程里的 $\tilde I$ 不再是恒等算子，而是两个内积之间的搬运 $\tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$（离散 $M^{-1}m$）；只需体质量矩阵可逆。
3. **稀疏性不变**：$m$ 的支撑 $\subseteq L$ 的支撑 ⇒ 同一套八叉树 / 多重网格；**这是「加数据项不炸矩阵」的判据来源**。
4. **尺度无关筛选（$2^d$）**：证明「深度 $D$ 解 ≡ 点缩放 $1/2$ 在 $D+1$ 的解」；不加会在包围盒附近长出假面片（Fig 2）。
5. **Neumann 边界条件**：把「水密」从方程的必然变成 Dirichlet 的可选后果 —— 缺失数据时面可以延伸到边界（Fig 3）。
6. **线性复杂度**：层级点聚簇（消 $\log^2$）+ 共形八叉树 / 累积向量（消 $\log$）⇒ $O(|P|)$；实现上把原版加速 2–3×，**带筛选也比原版快**。
7. **一份诚实、可复算的评测**：4 个方法 × 3 类数据（真实扫描 / 清洁 / Berger 基准）+ 过拟合专节 + α/SPN 扫描 + 对点面距离指标的自我批评。

## Why It Works

- **为什么「贴点」能治过平滑**：2006 的等值面位置只有**一个**自由度（全局 $\gamma$）；screening 给了每个样本一个（软）约束 —— 场不能再靠「整体抬一点 / 降一点」蒙混，必须在样本处过零。**代价是对噪声也照插**（Lucy / Eagle），所以 $\alpha$ 是「保真—保平滑」的旋钮。
- **为什么方程是 screened Poisson**：变分后 $\tilde I$ 的定义就是「值约束的内积」；在弱形式里 $\langle\tilde I\chi,B_i\rangle_{[0,1]^3}=\langle\chi,B_i\rangle_{(w,\mathcal P)}$ ⇒ 矩阵里自然是 $\alpha m$ —— **方程里的 $\tilde I$ 与矩阵里的 $m$ 是同一个东西的两面**（前者是算子，后者是它的 Galerkin 矩阵）。
- **为什么矩阵不变稀疏**：$m$ 的第 $(i,j)$ 项只在「某个样本同时落在两个 B 样条支撑里」时非零；两个支撑有交集（含该点）⇒ 拉普拉斯项本非零。**点约束不会带来任何新的矩阵元**。
- **为什么 $2^d$**：两个能量项对分辨率（缩放）的齐次次数不同（体积分 vs 面积分）—— 逐层乘 2 是把它们钉在同一个量纲上的唯一指数；等价地，它让重建在「点集缩放 / 深度 +1」下不变。
- **为什么 Neumann 自然**：$\vec V$ 在远离样本处为 0 ⇒ $\nabla\chi\approx0$ ⇒ 法向导数为 0 与数据一致；而 Dirichlet $\chi=-1/2$ 是 2006 为水密强加的。
- **为什么能降到 $O(|P|)$**：两个「$\log$」来源分别是 ① 筛选的每对 $(d,d')$ 都要遍历全部点 ② 每层要把所有更粗层解的影响减掉。聚簇用「粗层不需要精确位置」消掉 ①；共形八叉树用「可见粗解可压缩成 $d-1$ 层系数」消掉 ②。

## Limitations

1. **插值噪声 / 错配**：screening 越贴点，越把错配与噪声也插进去（Fig 7 Lucy 的麻点、Fig 8 Eagle）；对噪声数据必须**降 α** 或**升 SPN**（掉细节）。
2. **缺失数据外推不如 SSD**：SSD 的 bilaplacian 光滑在无样本区域给出更合理的曲面（Anchor 圆柱孔）；本文进入该区域只有拉普拉斯项 ⇒ 更平、更易错；作者把「Laplacian + bilaplacian 混合」列为未来工作。
3. **边界**：Neumann 让面延伸出包围盒（开口）；若真穿出边界会被偏置成垂直穿出；Dirichlet 则强行封口。
4. **α 不是自适应的**：全局一个 α（实验 4）；无按局部噪声 / 密度自动选的法子。
5. **无理论保证**：无误差界、无同胚 / 流形定理；$2^d$ 的「平衡」是局部平面假设下的量级论证，不是定理。
6. **小规模反常**：深度 8 时 $\alpha=0$ 新实现比原版略慢（13 vs 10 s、45 vs 41 s）；内存 +15–17%。
7. **评测口径的已知缺陷**：最大误差被弃用；点到面 RMS 奖励过拟合（作者自己指出）；SSD 的高内存 / 高时间使其在 d11 不可比（† 用户时间）。
8. **仍是「隐式场 + 等值面」**：锐边只是「更锐」，不是特征重建；薄壁 / 分离部件仍靠预处理或后处理。

## Game Development Relevance

**离线资产管线里的默认入口；不是运行时算法。**

- **扫描 / 摄影测量道具入库**：工具链里那项叫「Poisson」的默认就是 Screened（PoissonRecon / CGAL / MeshLab / CloudCompare / Open3D 的 Poisson 入口都走这套实现）。**默认 α=4 适合干净数据**；若扫描有错配 / 噪声（Eagle、Lucy 那种），**降 α 比换算法更直接** —— 这与 2006 版「只靠调 depth」不同。
- **「水密」是有开关的**：想要闭合碰撞体 / 体素化底模 ⇒ Dirichlet 或默认（闭合）；只扫了正面、希望面延伸到边界而不是收口 ⇒ Neumann（Fig 3）。**2013 告诉我们：水密是边界条件的选择，不是 Poisson 的宿命** —— 对「扫描缺一半」的资产，Neumann 往往是更好的起点（但输出不再闭合，碰撞 / 布尔前要补）。
- **QA 指标要小心**：论文自己演示了「点到面 RMS 更小但更难看」（Lucy）—— 验收扫描件不能只看一个距离指标，要看剖面与法线。
- **成本形态**：单机离线，分钟级（David 11M 点 d10：182 s / 2.2 GB / 350 万顶点）；深度每 +1 约 ×4。
- **和上游定向的关系**：screened 仍然要求定向点（局部不一致会污染 $\vec V$）；「不要定向」的路线是 [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|iPSR 2022]]（把 screened PSR 当内核迭代）。

## Unreal Engine Relevance

**无直接映射（引擎内没有点云 → 网格的泊松求解）。** 相关环节只在离线导入侧：扫描 / 摄影测量网格进 UE 之前由外部工具（MeshLab / CloudCompare / Open3D / PoissonRecon / RealityCapture 等）做水密化与补洞；UE 的 Geometry Script 处理已有网格（重网格 / 布尔 / 碰撞），不做点云重建。**若要给资产定「重建深度 / α / 边界」的规范，写在导入规范里而不是引擎里。**

## Technology Evolution

```text
1992  Hoppe        定向点 → 切平面符号距离 → 零集（本库）
1996  VRIP         深度图 → 体积融合 + 视线 space carving（本库外）
2006 ★ Poisson     指示函数 + 散度定理 → Δχ = ∇·V；八叉树 + 类多重网格（本库）
2008  Wavelet      正交小波直接积分系数（本库外）
2011  SSD          值=0 + 法线 + Hessian 正则；四阶系统、O(N^1.5)（本库外）
  ↓
2013 ★ Screened    (Δ − αĨ)χ = ∇·V：点上值约束 + 对偶 screening（Ĩ = I⁻¹∘I_P）
        · L + αm 同稀疏；2^d 尺度无关；Neumann；聚簇 + 共形八叉树 → O(|P|)
        · 成为工具链默认的「Poisson」
  ↓
2013  GWN / 2018 Fast WN   换积分核 / 树近似（本库）
2020s 神经隐式 / 3DGS 重建   换参数化（本库外）
2022 ★ iPSR（本库）        不改表示、把 screened PSR 当黑盒迭代出法线（α=10、Dirichlet）
2026  PNF / PNFSurf（本库）  不要符号：法线轴张量凸松弛
```

**没变的那一句**：**「曲面是一个场的等值面」**；2006 定了场的方程，2013 把「样本值」写回方程 —— **数据不再是只通过法线、而是也通过点值进入解**。

## Relationships

### Based On

- [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] —— 整个框架（指示函数、$\vec V$、Galerkin 离散、八叉树节点函数、级联多重网格、$\mathrm{Area}(\mathcal P)$ 的密度估计全来自它）。
- **Calakli & Taubin 2011（SSD，本库外）** —— 「显式拟合点」的动机与对照：作者明说是被 SSD「point fitting 很重要」的发现推动的。
- **Nehab 2005 / Bhat 2008 / Chuang & Kazhdan 2011（本库外）** —— 「用数据保真项去 screen 泊松方程」这一思路的出处（同域版本）。
- [[Multigrid|多重网格]] —— 数值机器；本文的改动（共形八叉树、累积向量、$2^d$ 权重）都是围绕它的。

### Extends

- [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] —— 加值约束（软插值）、Neumann 边界、线性时间求解器；**$\alpha=0$ 严格退回 2006 的能量**。
- [[Multigrid]] —— 把层级多重网格的复杂度由 $O(|P|\log|P|)$ 压到 $O(|P|)$：聚簇（粗层点约束）+ 共形八叉树（累积向量）。
- [[Surface Reconstruction]] —— 把「隐式重建」的工业默认版本补进本库；结清该页 Gap #2。

### Contrasts

- **SSD（Calakli & Taubin 2011）**：二阶（拉普拉斯）vs 四阶（bilaplacian）；$O(|P|)$ vs $O(N^{1.5})$；缺失数据外推 SSD 更好；噪声下 SSD 参数难调（Fig 9）。
- **Wavelet（Manson 2008）**：不解线性系统、快一个量级；但假高频 / 导数不连续。
- **Digne 2011b 数据插值**：真插值（过点）→ 细节最锐但也最抖（Fig 10）。
- **VRIP（1996）**：用视线 space carving，能分开不该连的部件；Poisson 族不保留采集模态（screening 的 $w(p)$ 是可用置信度的口子，但论文未展开）。

### Related

- [[Surface Reconstruction]] —— 主题页：四步拆分（⓿ 朝向 → ① 表示 → ② 解 → ③ 提取）；本文是 ② 的工业默认。
- [[Screened Poisson Equation]] —— 本文引入的**核心数学对象**（概念页）：$(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$、$\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$、与隐式时间积分的 $M/\Delta t^2$ 同形。
- [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]] —— 把本文的 screened 求解器当**唯一内核**（α=10、Dirichlet，为了闭口）；本文的 α / 边界选项在那里第一次成为「别人怎么用」的证据。
- [[Normal Orientation]] —— 定向仍是前提；整体翻号是规范、局部不一致致命。
- [[Isosurface Extraction]] —— 最后一步：本文的 $\chi$ 定义成 $\pm\tfrac12$，等值面取零（不再是 2006 的样本均值 $\gamma$）。
- [[Walk on Spheres]] / [[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Walk on Stars 2023]] —— **同一族方程的 Monte Carlo 路线**：WoSt 甚至支持 screened Poisson（Tikhonov $\sigma$ 项 ⇒ 屏蔽参数；$Q_{\sigma,B}\in[0,1)$）与 Neumann 边界 —— 与本文「确定性多重网格 + Neumann」正好一对。
- [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]] —— 隐式时间积分的 $(K+\Delta t^{-2}M)x=b$ 与本文同形：$\Delta t^{-2}$ 就是屏蔽系数（见 [[Screened Poisson Equation]]）。
- [[Sparse Volumetric Representation]] —— 八叉树 / 稀疏体积的存储形态。

### Followed By

- [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]] —— 把本文当黑盒，每轮用等值面的向内法线回灌法线，删掉「输入必须定向」（α=10、Dirichlet、5–30 轮、无收敛证明）。
- **Kazhdan 等后续的 GPU / 并行版本**（本库外，记名：Bolitho 2009 parallel Poisson；本文 §7 把 GPU 列为未来工作）。
- 神经隐式重建（NeuS / 2DGS 等，本库外）与 3DGS 几何正则（[[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026]]）—— 换的是「场的参数化」，不是「场的方程」。

## Personal Knowledge State

`Normal`。

**Easy 入口**：泊松方程 $\Delta u=f$、指示函数（内正外负）、Marching Cubes、点云法线、八叉树 —— 做资产 / 图形的人都熟。

**Normal 的核心是三条**：

1. **加了什么**：能量多一项 $\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$ —— **点上的值约束**；2006 只有一个全局偏移 $\gamma$，这里每个点一个（软的）$\chi(p)=0$；$\alpha=4$ 默认，噪声大就降、$\alpha=0$ 退回 2006。
2. **为什么「稀疏模式不变」却要一个 $\tilde I$**：值约束的内积在点集上（测度为零）⇒ 方程 $(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$ 里 $\tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$（离散 $M^{-1}m$）；但弱形式里落地的矩阵只是 $\alpha m$，$m$ 的支撑 $\subseteq L$ —— **方程里多了一个非局部算子，矩阵里只多了一个稀疏块**。
3. **两个「不显然」的工程决定**：① 第 $d$ 层权 $2^d\alpha$（否则远离样本回到 0 长出假面）；② Neumann 边界（缺失数据处不封口）—— **「水密」不是泊松的必然，是 Dirichlet 的**。外加：聚簇 + 共形八叉树把 $O(|P|\log|P|)$ / $O(|P|\log^2|P|)$ 压到 $O(|P|)$。

**Hard**：

- $\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$ 的良定义性：无限维不保证、有限维只要 $M_{[0,1]^3}$ 可逆（为什么 B 样条保证可逆）；
- $2^d$ 的定量推导（Laplacian ×4、体积分 ×1/8、面积分 ×1/4）与「深度 $D$ 解 ≡ 缩放 $1/2$ 在 $D+1$ 解」的证明；
- 共形八叉树的「互可见」⇒ 为什么粗层解可完全由 $d-1$ 层系数表达（累积向量的正确性）；
- Neumann 弱形式为什么是自然边界条件、Dirichlet 如何处理（边界节点固定）；
- 为什么 $\alpha\to\infty$ 不数值爆炸（系统是 $L+\alpha m$，$m$ 半正定、零空间只在无点支撑上）。

## Learning Value

- **对做资产的人**：解释了工具里三个旋钮的真实含义 —— `pointWeight`（α）、`samplesPerNode`（SPN）、`boundary`（Dirichlet / Neumann）；以及「为什么默认是 Screened 而不是 2006」「为什么噪声大时要降 α」「为什么只扫一半的模型会封底（Dirichlet）」。
- **对读论文 / 做求解器的人**：**「往一个 PDE 能量里加数据项，先问它的内积定义在哪个测度上」** —— 同在体积上 ⇒ $\tilde I=\mathrm{Id}$、质量矩阵；只在点上 ⇒ 对偶算子 $M^{-1}m$、但 Galerkin 矩阵仍是稀疏的；这是「如何不动稀疏模式地加约束」的教科书样本。
- **对做评测的人**：**指标会奖励错误答案** —— 点到面 RMS 在 Lucy 上给「更贴噪声」的答案打高分；先看指标朝向哪边，再看数字。

## Visualization

![[Research/Files/Pictures/Kazhdan 2013 — 图1 David头 经典Poisson与Screened对照.png]]
**读图**：David 头（11.4M 点，深度 10，$1024^3$）—— 左 = 经典 Poisson（6.8M 三角，230 s）；右 = Screened（6.9M 三角，272 s）；各带眼部放大；最右沿红线 / 蓝线画深度 $z(x)$ + **附近样本点（黑点）**：经典 Poisson 的红线光滑但系统性偏离样本，Screened 的蓝线贴着样本。**注意**：左用 Dirichlet、右用 Neumann，底座处可见差异。（Fig. 1，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图2 奶牛切片 无筛选与尺度无关筛选.png]]
**读图**：奶牛指示函数沿切片平面（最左紫蓝平面）：**Unscreened**（黑剪影干净）；**Screened ✗Scale-indep.**（灰白渐变 —— 解只在样本附近正确、**远离样本回到 0**，包围盒附近会出现假面片）；**Screened ✓Scale-indep.**（黑剪影同样干净）。**这是 $2^d$ 权重的唯一直接证据。**（Fig. 2，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图3 Angel模型 Dirichlet与Neumann边界.png]]
**读图**：Angel 点集（左，只扫了正面）—— **中 = Dirichlet**：曲面在到达包围盒边界前就**封口**成水密壳（背/底被补出来）；**右 = Neumann**：曲面**一直延伸到包围盒边界**（能看到方形边界上的切边）。**「水密是 Dirichlet 的产物」的一手证据。**（Fig. 3，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图4 真实扫描数据重建结果与RMS误差.png]]
**读图**：(a) Neptune 与 David 深度 10：四列 Poisson / Wavelet / SSD / Screened —— 上方是整体 + 局部，第二行是**沿彩色剖面的 $z(x)$ 曲线 + 附近验证点**：Poisson 过平滑（曲线偏离点群）、Wavelet 有导数不连续、SSD 贴近但细节稍糊、**Screened 最贴点**；(b) 五个真实扫描（Awakening / Bunny / David / Lucy / Neptune）× 深度 8/9/10 的 RMS 柱状图：**蓝柱（Screened）每格都最低**（与 SSD 绿柱相近或更低）。（Fig. 4，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图5 均匀采样清洁数据重建对照.png]]
**读图**：(a) Fandisk（上）与 Raptor（下）的 1M 均匀采样、深度 10：Original / Poisson / Wavelet / SSD / Screened —— **Wavelet 在 Fandisk 的光滑面上长出沙粒状假纹理**；Screened 锐边最清晰；(b) 四个模型 × 100K/1M × 深度 8–10 的双向 RMS：**Screened 蓝柱每格最低 / 并列**。（Fig. 5，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图6 Berger基准上的误差对照.png]]
**读图**：(a) Anchor（210K 点，深度 9）：**上排 = 到真值的距离**（红小蓝大）—— 圆柱孔里没有输入样本，**只有 SSD 在孔内是低误差**（外推能力）；**下排 = 输入点到重建面的距离** —— **Screened 最贴输入**；(b) 5 个数据集的误差比（相对 Poisson，<1 即更好）：上面「距离」、下面「法线角」；**蓝叉（Screened）在法线角上与 SSD 相当**，而 SSD 在距离上更好（主要来自缺失数据外推）。（Fig. 6，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图7 Lucy错配扫描的过拟合.png]]
**读图**：Lucy —— 左 = 经典 Poisson，右 = Screened；放大的人脸可见 **Screened 表面出现麻点（pock-marked）**；下方剖面：黑点是两片**错配**扫描的点（两条分离的曲线带），蓝线（Screened）在两条扫描之间上下起伏，红线（Poisson）从中间平滑穿过。**冷水图：screening 会把错配也插进去**（而它的 RMS 反而更小）。（Fig. 7，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图8 噪声Eagle的alpha与SPN扫描.png]]
**读图**：噪声 Eagle（MVS 数据）—— 3 行 = SPN 1/2/4，7 列 = 2006 原版、$\alpha=0,1,2,4,8,16$；**蓝框 = 默认设置（SPN=1, α=4）**。往右 α 越大噪声被放大得越厉害；往下 SPN 越大越糊（粗化八叉树）。**噪声数据该往左（降 α）而不是往下。**（Fig. 8，Kazhdan & Hoppe 2013）

![[Research/Files/Pictures/Kazhdan 2013 — 图10 Tanagra与Digne插值方法对照.png]]
**读图**：Tanagra 1.6M 点，上排头、下排印章 —— 8 列：`[Kazhdan et al.]`（2006 原版）、Screened $\alpha=0,1,2,4,8,16$（蓝框为 α=4）、`[Digne et al.]`（数据插值）。Screened 越靠右越接近插值结果；插值在印章上锐细节最好，但在头部有法线高频振荡。（Fig. 10，Kazhdan & Hoppe 2013）

## Notes

- **入库日期 2026-12-21（周日 `Sun, 20 Dec 2026` 空窗日经典篇）**。DOI `10.1145/2487228.2487237`（Crossref 核验：title "Screened poisson surface reconstruction"、Kazhdan & Hoppe、ACM TOG 32(3) pp. 1–13、2013-06）；PDF 首页：ACM Trans. Graph. 32(3), Article 29 (June 2013), 13 pages；Hoppe 主页注明 *Presented at SIGGRAPH 2013*。PDF 自 `https://hhoppe.com/screenedpoisson.pdf`（19,854,395 B，13 页 10 图）；项目页 `https://hhoppe.com/proj/screenedpoisson/`（有 talk：`screenedpoisson.pptx`）；代码 `https://www.cs.jhu.edu/~misha/Code/PoissonRecon/`（HTTP 200）。收稿 2012-05 / 修回 2012-10 / 录用 2012-12；资助 NSF CAREER 6801727。
- **为什么是这篇**：[[Surface Reconstruction]] 的 **Learning Gap #2**（「Screened Poisson 2013 没有一页：工业工具链默认跑的是它，而本库只有 2006 原版」）；同时它是 [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|iPSR 2022]] 的唯一内核（α=10、Dirichlet），也是 [[Screened Poisson Equation]] 概念页的出处。「经典账」上它从 12-15 挂到今天（6 天，中间被 SD 线插了两次队）。
- **与 2006 的符号 / 口径差**：2006：$\chi\in\{0,1\}$（内 1 外 0），等值面取**样本均值** $\gamma$；2013：$\chi\in\{+\tfrac12,-\tfrac12\}$（「to simplify the derivations」），**零点就是等值面**，约束值 0 ⇒ 右端项 $b$ 不变。比较两篇的 $\chi$ 数值前先平移 $1/2$。
- **一处常被忽略的细节**：Fig. 1 的「经典 Poisson vs Screened」**同时**换了筛选与边界条件（左 Dirichlet、右 Neumann）；§6 说 Dirichlet 的数值结果不可区分，但边界附近（底座）的视觉差异主要来自边界条件 —— **读图时别把它全记到 screening 头上**。
- **与 iPSR 的接口**：iPSR 用 $\alpha=10$ + **Dirichlet**（为保闭合输出）；本文默认 $\alpha=4$ + Neumann。**同一实现的两组参数，被下游按「要不要闭口」各取所需** —— 这正好是 §4.4 的论点（边界条件选择 = 输出拓扑选择）。
- **图的选择**：嵌 Fig. 1 / 2 / 3 / 4 / 5 / 6 / 7 / 8 / 10（共 9 张，全部从原 PDF 矢量渲染裁剪，zoom 4.0）；未嵌 Fig. 9（SSD 在噪声 Eagle 上的 Hessian 权 $h$ 扫描 —— 正文已转述「喙尖气球化」）。Table I 用 Markdown 重打（按原文核对 12 列数值）。
- **本页是第 293 篇论文笔记**（12-20 的 Smith 2015 之后）；新概念 [[Screened Poisson Equation]] 是第 100 个概念页。
- **术语**：screening（屏蔽 / 筛选）、dualized screening（对偶 screening）、$\tilde I$（双内积搬运算子）、$M_{[0,1]^3}$ / $M_{(w,\mathcal P)}$（体质量矩阵 / 点质量矩阵）、SPN（samples per node）、conforming octree（共形八叉树）、mutually visible（互可见）、hierarchical clustering（层级点聚簇，QSplat 式）。
- **未建页的邻居（记名）**：SSD（Calakli & Taubin 2011）、Wavelet（Manson 2008）、Digne 2011b、Nehab 2005、Bhat 2008、Chuang & Kazhdan 2011。
- **一条未追的线**：本文的 $\tilde I$ 思想（「约束定义在不同测度上」）与 2026 年 [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO]] 的「缝三角 diagonal Galerkin」（约束只活在三角形上）形式相似 —— 都是「把稀疏对象上的约束塞回体/面系统而不改稀疏结构」，但一个是泊松方程、一个是参数化能量；**不硬连，留作观察**。
