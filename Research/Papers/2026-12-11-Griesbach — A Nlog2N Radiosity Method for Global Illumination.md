---
type: paper
title: "A N log^2 N Radiosity Method for Global Illumination with Provably Convergent Negative-Light Occlusion"
authors: ["Tim Griesbach", "Carsten Burstedde"]
year: 2026
published: 2026-12-09
venue: "arXiv preprint (cs.GR)，66 页 / 13 图"
url: "https://arxiv.org/abs/2612.14693"
doi: "10.48550/arXiv.2612.14693"
code: ""
project_page: ""
category: ["rendering", "global-illumination", "radiosity", "numerical-methods", "occlusion"]
importance: A-
historical_importance: 2
game_relevance: 3
production_readiness: "Research（单节点 2×48 核 CPU、1 TB RAM、纯 CPU、无 GPU 无引擎集成；66 页数值分析论文，工程量在求解器不在管线）"
user_level: Hard
status: unread
---

# Griesbach & Burstedde — A $N\log^2 N$ Radiosity Method for Global Illumination (2026)

## TL;DR

**把遮挡从积分核里搬出去，主核就光滑了；光滑了才压得动。** 辐射度方程的核 $k(x,y)V(x,y)$ 里，那个 $V\in\{0,1\}$ 是阶跃函数——它让核不连续、不光滑，于是四十年来所有"远看一定光滑"的机器（多极展开、低秩块、小波）在它面前全部退化。本文的做法不是把遮挡算得更准，而是**换一个代数结构**：把 $V$ 换成"互相朝向"指示 $H$ 得到 $K_{\text{free}}$，再用一个**加法算子** $A$（反辐射度，antiradiosity）把被挡住的那份能量"减回去"：

$$K_{\text{free}}-A\equiv K\qquad(\text{Appendix A 证明})$$

主核变光滑 ⇒ 首遍定制 FMM + ACA 压到 $O(N\log N)$；遮挡项被写成**显式几何集合**（阴锥 frustum，$O(1)$ 个半空间交出来的凸多面体，$O(1)$ 存储、$O(1)$ 判包含）⇒ 二次遍有两个版本：走集合稀疏模式的 **$O(N^{3/2}\log^2N)$**（正好踩到 2006 年那条"必须显式解阴影边界"的下界），或用 QMC 直接积**分数遮挡**的 **$O(N\log^2N)$**，并附带一个**确定性、网格一致（mesh-uniform）的点态误差界** $\le\hat C(z)\log L/\sqrt L$。

**一句话**：**遮挡不是一个函数，是一个集合**——写成集合，它就从"被积项"降级成"稀疏模式"。

![[Research/Files/Pictures/Griesbach 2026 — 图1 阴影锥与反辐射度补偿的截面示意.png]]
**读图**：截面图。上面紫面是源 $Y$（点 $y$），中间斜面是挡板 $X$（点 $x$），下方绿区是**阴锥** $F_{X,Y}(\cdot;x,y)\equiv1$——从 $y$ 穿过 $X$ 射出的光线扫出的凸体，再与"$x$ 的背面半空间"求交。橙色斜纹块是 $z$ 的阴锥，被 $x$ 的阴锥包含 ⇒ 补偿量 $A(z')$ 不依赖"按哪个遮挡者记这笔账"，这是去重函数 $\varphi$ 能 $O(1)$ 化的几何根据。（图 1，Griesbach & Burstedde 2026）

## Problem

**要解的方程**（Lambertian、封闭场景 $\mathcal S=\cup_i X_i$）：

$$B(x)=B_e(x)+\rho(x)\int_{\mathcal S}B(y)\,V(x,y)\,\frac{\cos\theta_x\cos\theta_y}{\pi\lVert x-y\rVert^2}\,dS(y),\qquad \frac{V\cdot\cos\cos}{\pi r^2}=:k(x,y)$$

算子写法 $B=B_e+RKB$，即 $(\mathrm{Id}-RK)B=B_e$。封闭场景下 $\lVert K\rVert=1$（既不产生也不丢失光），$\lVert\rho\rVert_\infty<1$ ⇒ $\lVert RK\rVert<1$ ⇒ Neumann 级数收敛，迭代 $B^{(k+1)}=B_e+RKB^{(k)}$ 就是"一次弹射"。

**难在哪**：$V$ 的不连续位置**依赖整个场景**（任何一块挡板都可以在任何一对点之间插进来）。这不是"核有一个尖峰"（$1/r^2$ 的奇点有解析处理办法），而是"核在场景依赖的曲面上跳变"。低秩近似的所有收敛性论证都要求核在簇内足够光滑；一个阶跃函数在任何尺度下都不光滑。

**1991 年那篇论文自己说清了这件事**（本库 [[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|Hanrahan 1991]] §2.2）：

> The N-body algorithms take advantage of linear superposition … **This principle does not always apply to the radiosity problem, because of occlusion**: intervening opaque surfaces can block the transport of light between two other surfaces, which makes the system non-linear. **Occlusion thereby introduces an additional cost to the radiosity problem.**

线性叠加失效的唯一原因是遮挡——所以"把遮挡拆出去"不是本文的花招，是唯一能恢复叠加性的动作。

## Historical Context

```text
1984 Goral：n² 形状因子，显式不含遮挡（"可见性是明年的题目"）
  ↓
1985 Cohen & Greenberg：hemi-cube —— 遮挡第一次进入 form factor（靠渲染）
  ↓
★ 1991 Hanrahan/Salzman/Aupperle：F = Vₑ·Fₑ —— 遮挡乘在传输上，固定条数光线
  ↓                              （结论里留了三问：给定精度的可见性 / patch-to-patch / 全可见全不可见的快速判别）
1999 Pellegrini（SODA）：提出"负光/隐式可见性"改写，无实现、无求解器
  ↓
2006 Atkinson & Chien：证明"显式解阴影边界"的快速矩阵-向量法下界 O(N^{3/2})
  ↓
2007 Dachsbacher et al.：antiradiance 实现 —— 但补偿量靠迭代求，且要先外部算好含阴影的直接光
  ↓
2023 Potter et al.：遮挡辐射度系统的层次低秩，但构造仍 O(N²)，高精度下退化为 O(N²)
  ↓
★ 2026 本篇：反辐射度 = 显式集合 + 与首遍共用同一棵八叉树 ⇒ N log²N 且误差可证
```

**一个必须分清的谱系细节**：本篇不是 antiradiance（2007）的改良。区别在于**补偿量怎么来**：2007 迭代求，且迭代收敛无保证、链接爆炸要靠启发式剪枝；本篇**显式求值**（阴锥是一个能 $O(1)$ 判定的集合），所以"沿一条光线被挡几次"不会作为线性因子进复杂度——原文专门点了这一句。

## Previous Work

- **Hanrahan/Salzman/Aupperle 1991（[14]）**：$F=V_eF_e$，$V_e$ 由**固定条数**抖动光线估（4×4 网格 + 魔方阵配对），无误差保证；论文自陈"当前可见性模块大概算得比需要的准得多"，同时又在结论里要"给定精度的可见性"——这两句话一起构成 1991 的欠账；
- **Atkinson & Chien 2006（[10]）**：把遮挡信息**当输入**、只对无遮挡传输做聚类，论证准均匀网格上一条阴影线穿过 $O(\sqrt N)$ 个叶节点 ⇒ 快速矩阵-向量法的下界 $O(N^{3/2})$。本文的第一个方法**正好等于这个下界**（差 $\log^2$）；
- **Kähler 2007（[21]）**：H²-wavelet Galerkin，构造 $O(N^{3/2})$、非零元 $O(N\log^2N)$——但**假设可见性有精确 oracle**，自己不算；
- **Potter 2023（[5]）**：遮挡系统的可调精度低秩压缩，但**构造 $O(N^2)$**，只在中低精度下经验线性；
- **Pellegrini 1999（[9]）**：给出"把遮挡改写掉"的想法（改 BRDF 塞进同一个积分方程），**没有实现也没有求解器**；
- **Karapurkar/Goel/Chandran 2004（[20]）**：FMM 只用在无遮挡传输上，可见性仍靠对八叉树节点对逐对求交 ⇒ $O(N^2\log N)$。

**本文相对 [20] 的两处硬改进**：① 角向映射维度从 16/19 压到 **15/6**（源/目标），且把 $1/r^4$ 的径向展开做成**插件**（任何适用于 $1/r^4$ 的多极展开都能插进来）；② 背面剔除由 **ACA** 承担，不再单独做可见性计算。

## Core Idea

**三步，每步只改一个东西：**

1. **换核**：$V \to H$（$H$ 只判"两点是否互相朝向"，不看中间有没有东西）。这样核只剩 $1/r^4$ 的奇点，和 N-body 的 $1/r^2$ 同类，多极展开重新合法。代价：现在算出的是一个**过亮**的解（因为穿墙传了光）。
2. **补差**：把多出来的那份写成**反辐射度**——相当于在挡板的**背面**点一盏"负光灯"，只照进那条阴锥里。逐次迭代都补一次：

$$B^{(k+1)}=B_e+RK_{\text{free}}B^{(k)}_{\text{occ}},\qquad B^{(k+1)}_{\text{occ}}=B^{(k+1)}-R\,A^{(k+1)},\qquad B^{(0)}=B^{(0)}_{\text{occ}}=B_e$$

3. **复用结构**：$A$ 的载体是首遍已经算出来的那些低秩交互（八叉树簇对）。**同一棵八叉树、同一套可容许性判据**同时服务两遍——这是 $N\log^2N$ 的全部来源。

**为什么"加法"是关键，而不是"减法更自然"**：乘法 $F=V_eF_e$ 把不连续塞进被积函数，数值上便宜（$V_e$ 可以随便采），但**结构上不可压**；加法 $K=K_{\text{free}}-A$ 让两块各自带自己的光滑性——$K_{\text{free}}$ 光滑（多极可压），$A$ 稀疏且由几何集合定义（组合可压）。**同一个物理量，换一个代数位置，可压缩性完全不同。**

### 阴锥：把"被挡住"写成 $O(1)$ 个半空间

平面凸多边形 $X$（顶点 $v_i$ 逆时针）挡住源点 $y$ 时，从 $y$ 穿过 $X$ 的光线扫出一个**棱锥**；再与"$x$ 的背面"半空间求交，得到一个**凸多面体**：

$$F_{X,Y}(x,y):=\bigcap_{i=1}^{m}H_i(x,y)\;\cap\;\{z:\langle n(x),z-x\rangle<0\},\qquad H_i=\{z:\langle n_i,z-y\rangle\ge0\}$$

其中 $n_i=(v_{i+1}-v_i)\times(v_i-y)$，按需翻号使其朝向多边形内部。**$m$ 是挡板边数，对三角形是常数** ⇒ 每个阴锥 $O(1)$ 存储、判包含 $O(m)=O(1)$。这一步是整篇的地基：一个"函数"变成了一个"查表"。

去重（同一条光线被挡多次不能补多次）靠 $\varphi(y,z)$ 取**第一个**遮挡者；实现上不真去求 $\varphi$，而是用 **guard sets**（按簇记"已访问过的目标点"，Morton 区间 + treap）保证每个（源簇，目标点）只补一次。

![[Research/Files/Pictures/Griesbach 2026 — 图3 八叉树簇的AABB与法锥.png]]
**读图**：可容许性判据的三件套。两个八叉树簇 $A,B$，各自的**法锥**（橙色扇形，轴 $u$、半角 $\theta$）与**偏移包围盒** $E$（蓝色虚线）。三条判据：$\theta_A,\theta_B<\pi/2$（法向太散就不可容许）；$U_A+r_A\le0$ 或 $U_B+r_B\le0$ 直接剔除（肯定背对）；$L_A\le r_A$ 或 $L_B\le r_B$ 则"无法证明互相朝向"⇒ 细化。距离判据仍是标准 FMM 的 $3\max(r_A^{(o)},r_B^{(o)})>\eta R_\infty$。（图 3，Griesbach & Burstedde 2026）

**法锥带来的额外账**：八叉树只按位置聚类，不按法向 ⇒ 法向依赖的细化会在"掠射带"上集中。在法向分段 Lipschitz 的假设下，每个簇的非可容许簇数是 $O(\sqrt N)$（不是 $O(1)$）。**这一项直接决定了 $N^{3/2}$**——无遮挡部分的遍历因此是 $O(N^{3/2})$ 而不是 $O(N\log N)$。

### 二次遍的两个版本

| | A：阴锥稀疏模式 | B：QMC 分数遮挡 |
|---|---|---|
| 做法 | 从首遍的低秩交互里提稀疏模式，对每个阴锥做自顶向下八叉树遍历，只在锥边界处细分 | 把遮挡当**分数**直接积（Sobol 点投影到主导轴、BVH 求交） |
| 每单位代价 | 每个阴锥 $O(\sqrt N)$ 个叶节点 | 每次交互 $O(L)$ 条光线 |
| 总复杂度 | $O(N^{3/2}\log^2N)$ | $O(LN\log^2N)$，$L$ 固定时即 $O(N\log^2N)$ |
| 误差 | 可调但**无界**（$\tau_s,\tau_p$ 是启发式阈值） | **有确定性界** $\le C(z)\sqrt{D_L^*}\le\hat C(z)\log L/\sqrt L$ |
| 遮挡性质 | **布尔**（阶梯逼近半影） | **分数**（部分遮挡直接是一个比例） |

![[Research/Files/Pictures/Griesbach 2026 — 图4 第二遍自顶向下遍历的三种交互.png]]
**读图**：一个阴锥在一个目标八叉子树里的三种命运。(a) 与锥不相交的八分体直接 **Pruned**；(b) 完全落在锥内 ⇒ 用 **M2L**（对整簇一次性加）；与锥相交 ⇒ 用 **M2T**（对点求值，遮罩式）；(c) 只有落到叶节点还在边界上的才逐点判定。注意 (c) 里 "Not existent"（空八分体不存）与 "Claimed"（已被祖先源节点认领 ⇒ 防止重复补偿）两种特殊格子。（图 4，Griesbach & Burstedde 2026）

### 那个误差界到底说了什么

$L$ 个 Sobol 点、二维星偏差 $D_L^*$，则**对网格细化一致**地有

$$\sup_{h\in(0,\bar h]}\bigl\lvert Q_{L,h}(z)-I_h(z)\bigr\rvert\;\le\;C(z)\sqrt{D_L^*(P_L)}\;\le\;\hat C(z)\,\frac{\log L}{\sqrt L}$$

"网格一致"是这一格的分量所在：常数 $C(z)$ **不依赖 $h$、不依赖 $L$、不依赖三角形数**。也就是说，**加密网格不会让遮挡的误差变差**——这恰恰是 1991 那条路走不通的地方（加密网格时可见性误差无控）。

前提是一串几何正则性假设：挡板的 contour generator（从 $z$ 看过去的切线轮廓）是有限条 $C^1$ 曲线且掠射非退化；网格保拓扑、一阶逼近位置与法向、不产生任意瘦三角形；**细化不得让阴影边界的总长度发散**；源与挡板内部只在有限个切点相交。

![[Research/Files/Pictures/Griesbach 2026 — 图11 工作量与耗时的标度实测.png]]
**读图**：两个场景（上：倾斜圆环，下：球分形）各两栏。左栏是**工作量计数**：QMC 的光线数贴着 $O(N\log N)$ 走，阴锥法访问的八分体数贴着 $O(N^{3/2}\log N)$ 走——两条参考斜率的虚线可以直接对。右栏是**分阶段耗时**：树构建+预计算、首遍、二次遍三段；两个二次遍分别贴 $O(N\log^2N)$ 与 $O(N^{3/2}\log^2N)$。$N$ 从 544 到 209 万（圆环）、1,056 到 235 万（球分形）。（图 11，Griesbach & Burstedde 2026）

## Technical Approach

**首遍（无遮挡、两遍共用）**

- 自适应八叉树，叶节点 ≤ 25 个求积点，**2:1 平衡**（保证每簇邻居数常数）；每个八分体再按法向分成至多 6 个 bin（对应 6 个坐标方向），每个非空 bin 是一个独立簇、带自己的法锥；
- **角向部分精确可分离**：把 $\cos\theta_x\cos\theta_y$ 展开成

$$k_a(x,y)=n(x)^{\mathsf T}\bigl(yn(y)^{\mathsf T}\bigr)x-n(x)^{\mathsf T}\bigl(yn(y)^{\mathsf T}y\bigr)-(n(y)^{\mathsf T}x)\,n(x)^{\mathsf T}x+n(x)^{\mathsf T}x\,(n(y)^{\mathsf T}y)$$

  逐项收集 ⇒ 目标侧 $\psi_t(x)=\mathrm{Vec}(x,n(x))\in\mathbb R^6$、源侧 $\psi_s(y)=\mathrm{Vec}\bigl(yn(y)^{\mathsf T},\,n(y)^{\mathsf T},\,yn(y)^{\mathsf T}y\bigr)\in\mathbb R^{15}$，且 $k_a=J(\psi_t,\psi_s)$ 对源**线性**。**这一步是精确的、全局成立的**（角向无奇点），不是截断展开；
- 结果：多极系数从向量 $\mathbf m\in\mathbb C^M$ 变成**矩阵** $X\in\mathbb C^{M\times15}$，所有平移算子逐列作用 ⇒ 相对径向 FMM 只是常数倍开销；
- **径向部分是插件**：$k_r=\lVert x-y\rVert^{-4}$ 用任意可分离展开 $k_r\approx\sum_{ij}\alpha_{ij}(c)f_i(x;c)g_j(y;c)$（本文实际用 Ying 2006 的核无关 FMM），$M$ 阶控制精度；
- **背面剔除交给 ACA**（容差 $10^{-9}$ 时只占运行时间 **0.3%–1.2%**）；
- 复杂度：树 $O(N\log N)$，frustum 集合 $O(N^{3/2})$ 时间与内存（因为法锥那一项）。

**二次遍 A（阴锥）**：从首遍的 $O(N\log N)$ 个低秩簇-点对里提稀疏模式；对每个阴锥自顶向下遍历，**四个动作**：Pruned / M2L（锥含整簇）/ M2T（锥切过，对点遮罩求值）/ 叶级逐点判；外加 **P2L**（单源点 → 目标簇的局部展开，这是标准 FMM 没有的一步）。

**二次遍 B（QMC）**：把每个首遍簇的三角形沿主导轴投影到包围矩形，把预计算的 Sobol 点缩放上去，每个点采样所有投影包含它的三角形（按面积/投影面积比加权）；BVH 判被挡与否；两个积分（分子/分母）用**同一批样本**估 ⇒ 直接得到被挡比例。

**实现栈**：AdaptOctree 建/平衡八叉树，Numba 编译数值核；硬件是波恩大学 Marvin 单节点（2×48 核 Xeon Sapphire Rapids @2.1 GHz，1 TB 内存）。**纯 CPU，无 GPU。**

## Key Contribution

1. **一个改写恒等式**：$K_{\text{free}}-A\equiv K$，把遮挡从被积函数挪到算子上，且 $A$ 有**显式几何表示**（不是隐式的辐射度差）；
2. **首个 $O(N\log^2N)$ 且遮挡误差可证的辐射度求解器**——比 2006 那条 $O(N^{3/2})$ 下界快 $N^{1/2}$；
3. **一个与具体低秩方法无关的确定性 QMC 误差界**：只要场景满足几何正则性，定理对**任何**算这个遮挡积分的方法成立，不只是本文的；
4. **精度不进渐进阶**：把 $\tau$ 调紧只抬高常数（QMC 版）或推迟渐进区起点（阴锥版），**不改变复杂度**——这是与 [5] 最实质的差别（后者高精度时 $O(N)\to O(N^2)$）；
5. 一个"几乎免费"的副产品：$J(\psi_t,\psi_s)$ 精确编码法向 ⇒ 多极误差与径向展开同阶，法向不会额外损失精度。

## Why It Works

- **遮挡只减不增** ⇒ 补偿量非负、且**只落在阴锥里** ⇒ 它是一个稀疏的、由场景几何决定的加性修正。这三句话合起来，才让"先算过亮、再减回去"合法。1991 就写下了这条单调性（"the true form factor in the presence of occlusion is never greater than the form factor estimate"），但它当时只被用来做**剪枝**，没有被用来做**分解**；
- **阴锥是凸的、由 $O(1)$ 个半空间定义** ⇒ 它同时是几何对象（可细分、可求交、可判包含）和矩阵结构（可当稀疏模式）——**一个对象两种用法**，这是"复用同一棵八叉树"能成立的根据；
- **法向进了可容许性判据**，而不是进了核 ⇒ 核保持平滑、判据承担"这对簇到底会不会互相照到"的粗筛。把"几何事实"和"数值光滑性"分开管，是多极方法能扩展到有朝向表面的关键；
- $L$ **不进渐进阶**：QMC 只是一次常数精度的积分，样本数与 $N$ 无关 ⇒ 复杂度只看"有多少次交互"，不看"每次多准"。

![[Research/Files/Pictures/Griesbach 2026 — 图12 无遮挡遍与负光两幅对照.png]]
**读图**：630 万三角形的球分形，单次弹射。(a) **首遍**结果：只含朝向剔除（球体背面发暗），**没有影子**——这是"过亮"的那个解。(b) **反辐射度**：只有负光，没有朝向剔除；黑底上的白斑就是"被挡住的那份能量"，形状是挡板投出的软影（面光源 ⇒ 半影）。相减得到 (c)。（图 12，Griesbach & Burstedde 2026）

![[Research/Files/Pictures/Griesbach 2026 — 图13 630万三角形的最终解.png]]
**读图**：最终解 = (a) − (b)。注意影子的**局部模糊**：那是面光源的尺寸与位置造成的半影，不是降噪器的涂抹——分片常数解的边界很硬，模糊完全来自物理。（图 13，Griesbach & Burstedde 2026）

## Limitations

- **只有漫反射**：Lambertian 是推导前提（$B$ 无方向），glossy 完全不覆盖；
- **只做平面凸多边形**：阴锥的 $O(1)$ 半空间表示依赖平面性与凸性；曲面挡板必须先三角化（图 10 的双同心球就是这么做的）；
- **"封闭场景"是硬前提**：$\lVert K\rVert=1$ 只在无光逸出的封闭腔里成立，Neumann 级数收敛也依赖它。开放场景 / 半空间 / 天空光未处理；
- **一串几何正则性假设**（法向分段 Lipschitz、contour generator 正则、阴影边界总长不随细化发散、源与挡板内部只切点相交）——球分形必须**把递归截到第 3 层**才能满足"有限三角网格"这一条，作者自己点明了；
- **$O(N\log^2N)$ 是"固定精度"的线性阶**：$L$ 固定才成立，而误差按 $\log L/\sqrt L$ 收敛——**多要一位十进制精度，样本要涨约 100 倍**。这个账在标题里看不见；
- **纯 CPU、单节点**，无 GPU、无分布式（作者把"用现成分布式八叉树库做 HPC 化"列为未来工作，说明现在是单机）；
- **没有同口径定量对照**：与 1991 / 2006 / 2023 都没有并排实验，只有解析解对照 + 自身标度。复杂度是被"测出来的斜率"支持的，不是被"和别人的同一场景对比"支持的。

## Game Development Relevance

- **它划的是烘焙 GI 的"理论地板"**：$N\log^2N$ + 可证误差界，第一次有人把"给定误差下解漫反射全局光照至少要多少工作量"写成了定理加实测。任何自研烘焙器（离线 lightmap / 预计算探针的参考解）都可以把它当**上限基准**用；
- **"精度是一个参数"这件事，在游戏管线里一直缺**：今天的烘焙质量旋钮（光线数、bounce 数、indirect quality）全是启发式的，没有一个能说"我把误差控在 1% 以内"。本文的 $\hat C(z)\log L/\sqrt L$ 是这条路上第一个可证的形状——虽然 $\log L/\sqrt L$ 收敛慢得让人清醒；
- **阴锥表示法可以脱离 radiosity 单独拿走**：它是"面光源被凸多边形遮挡后，影子区域的精确凸体表示"。做软阴影的锥近似、做遮挡剔除的保守体、做 lightmap 的"这块要不要细化"判据，都用得上，而且**判包含是 $O(1)$**；
- **反面的现实**：游戏已经整体转向运行时（Lumen / 硬件光追）。这篇论文的真实读者是**离线渲染、影视、热辐射、行星热建模**（它的参考文献里一半是这些领域），而不是实时渲染。把它当"游戏 GI 的下一步"会读错。

## Unreal Engine Relevance

- **不要**把本文映射到 Lightmass 或 Lumen 的实现上——没有任何证据，且它的前提（封闭场景、纯漫反射、CPU 单机）与引擎的现实相反；
- 可迁移的只有两条**方法论**：① 烘焙器的细分判据应该建立在**可证的误差界**上，而不是"再投几条光线看看"；② 如果一个量是"布尔为主、部分为辅"（见 [[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|1991]] 的 81.4%），就该给它一个**集合表示**，而不是一个标量估计；
- 若真要在 UE 里试：最近的可落点是**编辑器侧的自研 lightmap 烘焙器**（C++ / 独立进程），把首遍的 FMM + 二次遍的阴锥遍历做成离线工具，运行时零改动。

## Technology Evolution

```text
1984 矩阵解（无遮挡，O(N³)，N 是面片数）
  → 1985 hemi-cube（遮挡靠渲染 z-buffer 进 form factor）
  → 1988 progressive refinement（先射最亮的，可交互出图）
  ★ 1991 层次化 + 误差预言器（O(n) 个块；遮挡 = 乘性标量 Vₑ，固定条数光线）
  → 1993 wavelet radiosity（把层次写成基）
  → 1994/1995 聚类（把输入多边形数的 O(k²) 也压掉）+ 可见性误差的"特征尺寸"控制
  → 2006 下界：显式解阴影边界 ⇒ 至少 O(N^{3/2})
  → 2007 antiradiance（补偿量迭代求，无收敛保证）
  → 2023 遮挡系统的可调精度低秩（构造仍 O(N²)）
  ★ 2026 反辐射度 = 显式集合 + 共用八叉树 ⇒ O(N log²N) 且误差可证
```

**演进主轴**：四十年里"更快的辐射度"其实一直是同一件事的三次重述——**先找一个"远看一定光滑"的量，再让它承担压缩**。1984 用的是形状因子（几何量），1991 用的是"误差随 $(r/R)^2$ 衰减"（尺度量），2026 用的是"把不连续的那一项挪出去之后剩下的核"（结构量）。三次都把遮挡留在门外，只是门的位置不同。

## Relationships

### Based On

- **[[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|Hanrahan/Salzman/Aupperle 1991]]**：层次 + 可容许性 + 误差判据的骨架；本文的结论段直接回应 1991 结论里那三问（见下）；
- **Greengard & Rokhlin 1987 / Barnes & Hut 1986**（库外）：FMM 与层次 N-body 的原始机器，本文用的是"核无关"变体（Ying 2006，库外）；
- **Bebendorf 2000 / 2003（ACA，库外）**：承担背面剔除的低秩块近似。

### Extends

- **Pellegrini 1999（SODA，库外）**：给出了"负光/隐式可见性"的改写想法但**没有实现也没有求解器**；本文把想法变成几何表示 + 复杂度 + 误差界；
- **Dachsbacher/Stamminger/Drettakis/Durand 2007（antiradiance，库外）**：同一族，但补偿量迭代求、收敛无保证、需外部提供含阴影的直接光；本文显式求值，且把"沿光线被挡几次"从复杂度里消掉。

### Contrasts

- **[[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|1991]] 的 $F=V_eF_e$**：遮挡是乘在传输上的标量 ⇒ 数值便宜、结构不可压。本文的 $K=K_{\text{free}}-A$：遮挡是加在传输上的算子 ⇒ 结构可压、代价是要多算一遍；
- **[[Walk on Spheres]] / [[Kernel Truncation]] 那条线**：那边把"不光滑"交给**随机游走的首达时间**（不压核，绕开核），这边把"不连续"交给**集合的成员判定**（也不压核，把核换成集合）。**同一族问题的第二个"绕"法**：不与不连续性正面交手，而是换一个能承载它的表示。

### Followed By

- 尚无。作者列的三条：从点态界推 $L^2$ 界、给 ACA 一个证明、扩到非漫反射 + GPU / 分布式。

## Personal Knowledge State

- `user_level: Hard`。三个必须真看懂才可信的地方：① 为什么 $K_{\text{free}}-A\equiv K$（Appendix A 的核心是"每个被挡的交互有唯一遮挡者"这条建模假设）；② 为什么法锥会把遍历从 $O(N\log N)$ 抬到 $O(N^{3/2})$（掠射带是二维曲面上的曲线，准均匀网格上一条曲线穿 $O(\sqrt N)$ 个叶）；③ QMC 的"网格一致"到底一致在哪个量上（常数不依赖 $h$，不是误差不依赖 $h$）；
- **可以跳过**：Appendix B（可容许性不等式的证明）、Appendix D 的全部推导——只要接受"有界"这个结论，工程判断不受影响；
- **与读者的接口**：读者做过 [[Lightmass in the Rendering Knowledge Map|Lightmass 专题]]，"误差能不能当参数"是他那张四问表里没有的一格；这篇给了一个（收敛很慢的）答案。

## Learning Value

- **一次"换代数位置"的完整示范**：同一个物理量，写成乘性因子还是加性算子，决定了它能不能被低秩压缩。这条判据可以搬到任何"有一个不连续项挡住加速"的场合（可见性、碰撞、符号距离场的零集）；
- **"下界只对满足它前提的方法成立"**：2006 证的是"**显式解阴影边界**的方法下界 $O(N^{3/2})$"。本文第一个方法老老实实踩在下界上；第二个方法**不去解边界**（把遮挡变成分数比例），于是下界不适用。**不满足前提，下界就不是你的下界**——这个动作与 2026-12-10 那条"取消问题而不是解决问题"是同一个手法；
- **一个诚实的成本读数**：$O(N\log^2N)$ 只在固定精度下成立，精度按 $\log L/\sqrt L$ 涨价。**看到"线性阶"三个字，先问"什么被固定了"**。

## Visualization

- 图 1（阴锥与反辐射度的截面几何）／图 3（法锥与可容许性）／图 4（自顶向下遍历的三种交互）／图 11（工作量与耗时的标度实测）／图 12（首遍 vs 负光）／图 13（最终解）共 **6 张**已提取入库 `Research/Files/Pictures/`；
- 未提取：图 2（一个棱锥侧面，图 1 已覆盖同一直觉）、图 5（解析测试场景的截面，文字已描述）、图 6–10（收敛曲线，数字已转录且形态单一）；
- **未做 HTML**（§25 三问：① MD 表格能做 ② 论文 6 张原图已够 ③ 没有需要精确几何的自绘内容）。

## Notes

- **为什么今天入库**：这是本库 `Radiosity` 这条线唯一缺的当代节点——[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)|Goral 1984]] 给了问题，[[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|Hanrahan 1991]] 给了复杂度，而"遮挡到底怎么处理"从 1991 到 2026 一直是一句"靠光线"；本篇第一次把它写成结构问题；
- **一个谱系陷阱**：Crossref 上还有一篇 `10.1007/978-3-662-09287-3_11`，标题是 "A Rapid Hierarchical Radiosity Algorithm **for Unoccluded Environments**"（1992 书章）。**它不是另一篇论文**，是 Hanrahan & Salzman 1990 的技术报告版本——1991 那篇才是加遮挡的完整版。原文参考文献 [Hanrahan & Salzman 1990] 写得很清楚；
- **来源**：`arXiv:2612.14693v1`（2026-12-09 提交，3,013 KB，66 页 13 图）；PDF 已归档 `Files/PDF/`。55 条参考文献里有一半是热辐射 / 行星热建模 / 边界元，**这是判断它真实读者群的最快方式**；
- **"negative light" 这个名字的来历**：不是本文起的，[9] Pellegrini 1999 就有；本文的贡献是给它几何（frustum）与误差（QMC 界）。写笔记时不要把命名权记在 2026 头上。
