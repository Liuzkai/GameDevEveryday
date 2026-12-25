---
type: concept
user_level: Normal
aliases: ["Surface Reconstruction", "曲面重建", "表面重建", "点云重建", "泊松重建", "Poisson Reconstruction"]
prerequisites: ["Isosurface Extraction", "Normal Orientation", "Hoppe 1992 — Surface Reconstruction from Unorganized Points"]
first_introduced: "1992（Hoppe et al.，非组织点云的有符号距离重建）"
---

# Surface Reconstruction

> **注意别混**：这里的「重建」是 **geometry processing 意义上的点云 → 曲面**，不是 multiview stereo / 神经渲染意义上的「从图像重建 3D 场景」（后者在本库属于 [[Radiance Fields]] / [[Gaussian Splatting]] 那一侧）。两者共享「从样本恢复未知」的姿态，但输入、输出场与评价完全不是一套。本页只管前者。

## Definition

**给定曲面上（或附近）的一组离散样本 —— 无序点、带法线的定向点、或扫描深度图 —— 恢复一张逼近原曲面的曲面表示**（通常是三角网格，或一个能取出等值面的隐式场）。

它是**病态反问题**（ill-posed）：有限个点对应无穷多条曲面。要让解唯一，必须先加**先验** —— 法线朝向、平滑度、场满足的方程、或采样密度假设。**每一种加先验的方式，就是一条重建路线。**

三个容易混的近义词，用一句话分开：

| 词 | 输入 | 输出 | 承载页 |
|---|---|---|---|
| **Surface Reconstruction（本页）** | 点云 / 定向点 / 扫描 | 曲面（拓扑未知，从数据推） | 本页 |
| **Isosurface Extraction / Meshing** | 一个**已知**的场或区域边界 | 该场的等值面网格 | [[Isosurface Extraction]] |
| **Remeshing（[[Mesh Simplification]] 的邻居）** | 已有网格 | 同一个面的更好分布（顶点重排/减面/细分） | [[Mesh Simplification]] |

## Core Principle

### 一、四个子问题：⓿ 朝向 → ① 场 → ② 解 → ③ 提取

任何重建方法都可以拆成这四步。**把四步混在一起谈，是这一领域最常见的误读**：

| 步骤 | 问题 | 承载页 |
|---|---|---|
| **⓿ 朝向** | 每个法线的**符号**（朝内还是朝外） | [[Normal Orientation]] |
| **① 表示** | 曲面用什么表示：组合网格 / 隐式场 / 网络 | 本页 |
| **② 解** | 场怎么从样本得到：逐点拼 / 全局解方程 / 拟合 | 本页（[[Isosurface Extraction]] 的「决定 ⓿」讲场从哪来） |
| **③ 提取** | 等值面怎么变成网格 | [[Isosurface Extraction]] |

**本页管 ① 与 ②** —— 也就是「曲面用什么表示、那个表示怎么从样本里解出来」。⓿ 与 ③ 各有专页。

### 二、两条大路：组合（插值） vs 隐式（逼近）

四十年里所有方法最后都落在两条路之一，或它们的杂交上：

| | **组合 / 插值路线** | **隐式 / 逼近路线** |
|---|---|---|
| 代表 | Delaunay / alpha shape / Cocone / Power Crust / VRIP | Hoppe 1992（SDF）、[[Kazhdan 2006 — Poisson Surface Reconstruction\|Poisson 2006]]（指示函数）、[[Generalized Winding Number\|GWN 2013]]、神经隐式 |
| 输出 | 三角网格，**顶点 = 样本** | 一个场 + 等值面，**顶点 ≠ 样本** |
| 噪声 | 噪声直接长在面上（需后处理平滑） | 解本身光滑（天然抗噪） |
| 洞 / 缺失 | 需要显式修补 | 隐式「填空」（水密） |
| 锐边 | **保留**（插值） | 趋向平滑（需额外特征项） |
| 理论保证 | **有**（采样条件下同胚：Cocone，本库外） | **少**（多为经验；Shi 2026 只有连续理论） |

> **判据：插值还是逼近，等价于「你把噪声当信号还是当误差」。** 扫描数据噪声大时插值法出来的面「本身带噪」（Bunny 对比里 Power Crust / Robust Cocone 就是这样）；噪声小时插值法反而保留了锐边 —— 没有哪条路是「更先进」。

**本库这条线的主干是隐式路线**：1992 Hoppe（SDF）→ 2006 Poisson（指示函数）→ 2013 GWN（绕数）→ 2020s 神经隐式（网络）→ 2026 Shi（连续理论）。**「场」这个表示从头到尾没变，变的是「场满足什么方程」。**

### 三、场的方程决定一切

| 场 | 由什么方程 / 定义给出 | 等值 / 阈值 | 朝向要求 | 典型失败形态 |
|---|---|---|---|---|
| 有符号距离（Hoppe 1992） | 到最近切平面的带符号距离（分段线性、局部） | $f=0$ | 相对一致 | 薄壁粘连、单连通假设 |
| **指示函数（Poisson 2006）** | $\Delta\tilde\chi=\nabla\cdot\vec V$（全局椭圆方程） | $\tilde\chi=\gamma$（样本均值） | **整体是规范、局部要一致** | **不该连的连起来**（佛像两脚）、过平滑 |
| 广义绕数（GWN 2013） | 对曲面做投影积分（体积分） | $w>0.5$ | **绝对朝外** | 阈值 0.5，要求最强 |
| 神经隐式（NeRF / NeuS，本库外） | MLP + eikonal 正则 / 可微渲染损失 | $\sigma$ 或 $S=0$ | 由监督/损失间接定 | floater、薄结构符号漂移 |

**为什么这条表比「方法年表」有用**：它一眼看出每个方法「对朝向有多严」「对噪声怎么抗」「会在哪里坏」。**方程决定失败模式**：

- Poisson 是**椭圆全局方程 + Dirichlet 边界** ⇒ 水密（**不是方程单独推出来的**：2013 的 Neumann 选项下缺数据处面可开到边界，见 §四 修正）⇒ 它「多补」的东西（两脚之间的空隙）在 Dirichlet 下是解的推论，不是 bug；
- GWN 是**积分** ⇒ 不需要采样条件、面可以开放/自交 ⇒ 但它要绝对朝外，朝向错一个面片就致命；
- 神经隐式是**优化拟合** ⇒ 没有方程可证，失败面在优化与数据覆盖。

### 四、水密是全局解 × Dirichlet 边界的产物，也是它的代价（2026-12-21 修正）

Poisson 的目标（§4.3 的 $\Delta\tilde\chi=\nabla\cdot\vec V$）是**一次性考虑所有样本**。于是：

- **好处**：洞被调和填充、噪声被投影，几十万点的 Bunny 一次得到水密网格（[[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] 的 Table 2：263 s / 310 MB / 911,390 三角形）。
- **代价**：**不该填的地方也填**。Happy Buddha 两脚之间没有样本 ⇒ Poisson 把两脚连在一起；而 VRIP 用**视线**（扫描仪的几何先验）做 space carving，反而能分开（[[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] 的 Fig. 6）。**「水密」对碰撞体/布尔/加工是资产，对分离部件/孔隙/布料是 bug** —— 这是**语义**问题，不是几何问题。

> **判据：没有「哪种重建最好」，只有「你愿意把哪种信息交给算法、愿意丢哪种信息」。** Poisson 丢掉了视线与置信度（采集模态）；VRIP 保住了它们，却把距离函数的增长方向绑在视线上 ⇒ 锐折处出现「lipping」。

> **⚠️ 2026-12-21 修正（读完 2013 原文后）**：本节旧版把水密记成「Poisson 是椭圆全局方程 ⇒ **水密是必然而非选项**」—— **不准确**。水密需要两件事同时成立：① 全局解 + ② **Dirichlet 边界条件**（边界上把 $\chi$ 钉在 $-1/2$）。[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] §4.4 把实现扩展到 **Neumann**（$\partial\chi/\partial n=0$）：数据缺失时（Angel 只扫了正面，Fig. 3）Dirichlet 在到达包围盒边界前封口，**Neumann 让曲面一直延伸到边界（输出是开口的）**。所以 **「水密」是边界条件的选择，不是方程的必然** —— [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|iPSR 2022]] 固定用 α=10 + **Dirichlet**，正是为了保闭合输出。本节标题与判据据此改正；旧的「水密 = 必然」只在 2006 的实现（只做了 Dirichlet）下成立。

### 五、整体朝向是规范，局部一致性是硬约束

这是本库 12-14 建 [[Normal Orientation]] 时立下的判据，在 Poisson 上看得最清楚：

- 法线整体翻转 ⇒ $\vec V\to-\vec V$ ⇒ $\tilde\chi\to-\tilde\chi$ ⇒ $\gamma\to-\gamma$ ⇒ **等值面不变**。所以「整体向内还是向外」是一个**规范（gauge）**，不影响重建出的面。
- 但**局部**翻转不是缩放：它改变 $\vec V$ 的方向分布，散度把它当真实信号 ⇒ 面变形。**「哪边是外」可以随便选，「每一点哪边是外不能打架」必须做对。**

### 六、「有保证」和「好用」没有在同一篇里出现过

| 年代 | 方法 | 保证 | 好用 |
|---|---|---|---|
| 1992 | Hoppe SDF | 作者自陈 *"unable to give guarantees"* | 定义了骨架 |
| 1998 | Cocone（本库外） | **有**（$\varepsilon$-sample 条件下同胚） | 插值、怕噪声、要采样条件 |
| 2006 | Poisson | **无**（纯经验） | 工业标准入口 |
| 2026 | Shi 2026 | 连续世界唯一 + $L+3$ 探针 + 条件 Lipschitz | **零离散化、零实验** |

**这不是巧合，是分工**：有保证的那一支被采样条件绑得太紧；好用的那一支不追求保证。**中间那一段（离散化的连续理论）是本库 12-15 注意到的空白** —— Shi 2026 明写 *"Discretization and numerical solution are deliberately left to future work"*，且明说离散系统不保证继承这些性质。

## Prerequisites

- **法线估计**：$k$ 近邻 + PCA 最小特征向量。**噪声下方向不稳，直接传到 ⓿。**
- **隐函数与等值面**（[[Isosurface Extraction]]）：$\{f=0\}$ 是曲面、SDF 的 $\lvert\nabla f\rvert=1$、Marching Cubes 的机制。
- **散度定理 / 拉普拉斯方程**（读 Poisson 才需要）：$\nabla\cdot(\chi*\tilde F)=\int \tilde F\vec N$、$\Delta\chi=\nabla\cdot\vec V$、最小二乘的欧拉–拉格朗日方程。
- **稀疏线性系统与多重网格**（[[Multigrid]]）：八叉树节点函数、共轭梯度、块 Gauss–Seidel。
- **采样条件 / $\varepsilon$-sample**（读 Cocone 才需要）：本库这一支是空的（见 Learning Gap #3）。

## Historical Evolution

```text
1992 ★ Hoppe（本库）：无序点 → PCA 切平面 → MST 定向 → 有符号距离 → MC 零集
        · 唯一理论支点：零是 f 的正则值（隐函数定理保证流形）
        · 假设：单连通、可估噪声界；作者：unable to give guarantees
1996  Curless–Levoy VRIP（本库外）：深度图 → 体积网格；用视线做 space carving
1998  Amenta–Bern Cocone（本库外）：采样条件下第一次"给出保证"（组合路线）
2001  Power Crust（本库外）：Voronoi / 中轴；Amenta–Choi–Kolluri
2001  Carr FastRBF（本库外）：全局 RBF；稠密病态 → 快速多极
2003  Ohtake MPU（本库外）：八叉树 + 局部隐式 + 单位分解混合
2005  Kazhdan FFT（本库外）：指示函数 + Stokes → Fourier 系数（r³ 网格）
  ↓
2006 ★ Kazhdan–Bolitho–Hoppe Poisson（本库）：全局解 Δχ = ∇·V
        · 八叉树局部支撑基 + 多重网格 CG + 块 Gauss–Seidel
        · 等值面均值 γ ⇒ 尺度与整体符号无关
        · 密度 KDE + 宽度自适应；深度 11 David 头 2.15 亿样本 1.9 h / 5.2 GB
  ↓
2013 ★ Kazhdan–Hoppe Screened Poisson（本库）：(Δ − αĨ)χ = ∇·V；点上值约束（对偶 screening，L + αm 同稀疏）
        · 2^d 尺度无关；Neumann 边界（缺失数据处不封口）；聚簇 + 共形八叉树 ⇒ O(|P|)
        · 工具链默认的「Poisson」；iPSR 2022 的内核（α=10、Dirichlet）
2013  Jacobson GWN（本库）：绕数场；阈值 0.5 要求【绝对朝外】
2018  Barill 快速绕数（本库）：树近似 O(log m)，定义推到点云
2020s 神经隐式 / 3DGS 重建（本库外）：场 = 网络；优化代替解方程
  ↓
2022  Hou iPSR（本库）：把第 0 步删掉 —— 迭代用等值面的向内法线回灌法线；5–30 轮；无收敛证明
2026  PNF（Kong 等 arXiv:2609.34784，库外）/ PNFSurf（本库）：法线 = 无符号轴张量，凸松弛 ⇒ 固定证据下唯一解
  ↓
2026  G3R（Wu–Xiao–Chen，SIGGRAPH 2026；本库外，记名）：Green 第三恒等式
2026 ★ Shi（本库）：Green 互易 + Gauss 恒等式 ⇒ 连续适定性理论（L+3 探针）
        · 但：离散化未做；开曲面 / 自交 / 非流形在定理之外
```

**这条线没变的那一句**：**曲面是一个场的等值面。** 1987 Marching Cubes 给提取器，1992 给场，2006 给场的方程，2013 换核，2020s 换参数化，2026 回头问「连续世界里这个场被什么信息唯一决定」—— **没有一家换掉「先有场、再取等值面」。**

## Important Papers

| 论文 | 年 | 在本页的位置 |
|---|---|---|
| [[Hoppe 1992 — Surface Reconstruction from Unorganized Points\|Hoppe 1992]] | 1992 | **定义者。** 第一次把「无序点 → 曲面」写成「先定朝向、再取零集」的骨架；「零是 $f$ 的正则值」是隐式重建的合法性来源 |
| [[Kazhdan 2006 — Poisson Surface Reconstruction\|Kazhdan 2006]] | 2006 | **枢纽。** 指示函数的梯度 = 被平滑的法线场 → 泊松方程；八叉树 + 多重网格把全局解做到亿级样本；工业工具链的默认入口 |
| [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers\|Jacobson 2013]] | 2013 | **绕数路线。** 不靠等值面而靠体积分；开放 / 非流形 / 自交全接；要求绝对朝外 |
| [[Barill 2018 — Fast Winding Numbers for Soups and Clouds\|Barill 2018]] | 2018 | **把绕数推到点云。** 面积加权偶极子和 + 树近似 $O(\log m)$ |
| [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation\|Shi 2026]] | 2026 | **理论侧。** 连续世界：Green 互易 + Gauss 恒等式 ⇒ 唯一解 = 外法线；$L+3$ 探针；条件 Lipschitz；**无离散化** |
| [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points\|Hou 2022（iPSR）]] | 2022 | **删掉第 0 步。** 不要求定向点：每轮 screened PSR → 等值面 → 最近 $k$ 个三角面向内法线面积加权平均 → 回灌。AIM@SHAPE 72.1% 模型 $\varepsilon<2\%$（DPSR 63.8%）；代价是 ×轮数、无收敛证明、只出水密 |
| [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields\|Zou 2026（PNFSurf）]] | 2026 | **「不要符号」的第 0 步。** 3DGS 上用法线轴张量（[[Projective Normal Field]]）凸松弛；接 PGSR / AmbiSuR，DTU CD 0.52→0.45 / 0.46→0.44 |
| Kong 等 Projective Normal Fields（arXiv:2609.34784） | 2026 | **PNF 概念出处。** 点云图上的强凸推断 + 谱间隙置信度 + UDF 构造。⚠️ 本库无原文，记名 |
| Amenta–Bern Cocone（SGP 1998） | 1998 | **唯一的「保证」来源**（组合 / 插值路线，采样条件）。⚠️ 本库无原文，记名 |
| Curless–Levoy VRIP（SIGGRAPH 1996） | 1996 | **采集模态路线。** 深度图融合 + 视线 space carving；Poisson 的对照面。⚠️ 本库无原文，记名 |
| [[Kazhdan 2013 — Screened Poisson Surface Reconstruction\|Kazhdan & Hoppe 2013]] | 2013 | **工业默认版。** 把点当值用：$\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$ + 对偶 screening $(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$；$L+\alpha m$ 同稀疏；$2^d$；Neumann；$O(\lvert P\rvert)$。**2013 仍要定向点** |
| [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques\|Nooruddin & Turk 2003]] | 2003 | **体素 / 体域路线（修复 + 简化）。** 修复 = 转体素再转回来；内外 = 奇偶计数（XOR）/ ray stabbing（OR）+ 多方向投票；**不读朝向**；3D 形态学（开 / 闭）改拓扑；分辨率锁死几何 |
| [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency\|Xiong 2026]] | 2026 | **补上「⓿ 朝向」这条前提。** 体胞嵌入 + 单次穿越一致性（$k=1$ 且短）+ 缺陷证据能量；**不读输入也不恢复朝向**；图割提议 + 整组翻转 + 流形细化定理（Thm 3.1）。翻面 10–50% 下 IoU 恒 0.954 / 0.958（GWN 0.699→0.123） |
| [[Williams 2006 — Gaussian Process Implicit Surfaces\|Williams & Fitzgibbon 2006]] | 2006 | **概率隐式路线（对照面）。** 薄板样条 = GP 先验，零水平集 = 曲面 $S_0=\{f=0\}$；带符号数据（面上 0 / 内外 ±1）的后验，$P(x\in S_0)\equiv P(f(x)=0)$；与 Poisson 同年，不追求水密、不保证流形 |

## Related Concepts

- [[Normal Orientation]] —— 重建的**第 0 步**。朝向是二元标记问题（NP-hard），Poisson 的整体朝向是规范、局部不一致致命。**2026-12-17 起它多了两条「不去定符号」的路**：[[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|iPSR]]（迭代读）与 [[Projective Normal Field]]（不要符号）。
- [[Isosurface Extraction]] —— 重建的**最后一步**；它的「决定 ⓿：场从哪来」正是本页的 ①。
- [[Generalized Winding Number]] —— 另一条隐式路线（绕数场）。与 Poisson 的对照：阈值翻面不对称。
- [[Multigrid]] —— Poisson 2006 的数值机器（八叉树 + 受限空间 CG + 块 Gauss–Seidel）；2013 的聚簇 + 共形八叉树把它推到 $O(|P|)$。
- [[Screened Poisson Equation]] —— 2013 引入的方程（$(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$、$\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$、离散 $L+\alpha m$）的专页，并排比较了「全定义域 / 稀疏点 / 隐式时间积分」三种内积。
- [[Sparse Volumetric Representation]] —— 场的存储形态（稀疏体积 / VDB / 八叉树），重建的输出往这里进。
- [[Walk on Spheres]] —— 解泊松方程的 Monte Carlo 路线，与多重网格的确定性路线相对。
- [[Self-Intersection]] —— 重建的输入（扫描）常有自交/重叠；Shi 2026 的定理明确排除自交。
- [[Mesh Simplification]] —— 重建的下游：减面 / 重拓扑；两条线共享「自由度分配」的语言。
- [[Level of Detail]] —— 八叉树深度 $D$ 是一条天然的 LOD 链（Table 1 的 ×4 律就是预算表）。
- [[Radiance Fields]] / [[Gaussian Splatting]] —— **另一种「重建」**：从多视图图像重建辐射场/高斯；与本页的几何重建在「输入输出」上分道。
- [[Voxelization]] ★ 2026-12-23 —— 本页的「输入 → 体素 / 八叉树」那一步的专页：薄壳 vs 实体、奇偶（XOR）/ stabbing（OR）/ 绕数 / 单次穿越四种「内」的对照；**本页 §五「整体朝向是规范、局部一致性是硬约束」在那一页有第三种答案：不要朝向、只优化标注**（Xiong 2026）。
- [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency|Xiong 2026]] ★ 2026-12-23 —— 把 ⓿ 朝向 与 ① 场 **合并**成一个离散标注问题；与「Poisson / 绕数 / SDF / 神经」四行表并列成第五行：**体胞嵌入 + 标注能量**。

- [[Gaussian Process Implicit Surfaces]] ★ 2026-12-25 —— **概率版的「先有场、再取等值面」**：场 $f(x)$ 是高斯随机场（薄板样条核），曲面 = 零水平集 $S_0=\{f=0\}$；不输出单个隐式函数，而是输出 $f(x)$ 的后验分布，于是「点在曲面哪一侧 / 离曲面多远」都带概率（Williams & Fitzgibbon 2006）。2026 年这条线被接到渲染（Cui 2026）与透射率无偏估计（Seyb 2026）。**本页的场方程路线（Poisson / 绕数）是它的确定性对照面**。

## Technologies

- **PoissonRecon**（Kazhdan 维护的 C++ 参考实现，GitHub `mkazhdan/PoissonRecon`）—— 本页「场方程」路线的参考实现。
- **CGAL** `poisson_surface_reconstruction_3`；**MeshLab** 的 Screened Poisson 滤镜；**CloudCompare** 的 PoissonRecon 插件；**Open3D** 的 `create_from_point_cloud_poisson` —— 开源工具链里的常见入口（默认多为 2013 Screened 变体）。
- **摄影测量 / 深度图融合**（Meshroom / RealityCapture / Metashape）—— 走 TSDF / 深度图融合一系，与松弛泊松并列而非同源；**采集模态（视线、置信度）在这一支里保留**。
- **VRIP**（Curless–Levoy 一系，较老的扫描软件）—— 扫描仪原生管线。
- **神经隐式重建**（instant-ngp / NeuS / 2DGS / SuGaR 一系）—— 研究态，未产品化。
- **libigl** `winding_number` / `igl::copyleft::cgal`（绕数分割）—— GWN 一族入口。

## Game Applications

| 用途 | 为什么是重建问题 |
|---|---|
| **实景扫描 / 摄影测量道具入库** | 点云或深度图 → 水密网格；Poisson 一处解决噪声、洞、非均匀 |
| **角色头部 / 服装 / 高精度道具扫描** | 高密度扫描（David 头 2.15 亿样本）→ 网格再减面/重拓扑 |
| **碰撞体 / 物理代理** | 水密是碰撞的前提；用较低八叉树深度得到低面数代理 |
| **体素化 / 破坏 / SDF 上游** | 指示函数本身就是可体素化的场 |
| **扫描资产 QA** | 洞、粘连（不该连的连了）、薄壳厚度 —— **都是「水密」的副作用** |

**成本形态**：离线一次、用很久。**不是运行时算法。**

**一个工程上的取舍**：**要分离的部件必须在重建前分开跑或事后切**（佛像两脚、手指粘连、枝叶成片）—— 因为 Poisson 看不见「视线」。

## Personal Knowledge

`Normal`。

**Easy 入口**：点云、法线、Marching Cubes、深度图、扫描仪 —— 做资产的人天天碰。

**Normal 的核心是三条**：
1. **四步拆分**：⓿ 朝向 → ① 表示 → ② 解 → ③ 提取；**本页管 ① ②**，其余两步各有专页。
2. **两条大路**：组合/插值（有保证、怕噪声、保锐边）vs 隐式/逼近（抗噪、水密、平滑）；**「插值 vs 逼近」= 「噪声当信号还是误差」**。
3. **场的方程决定失败模式**：Poisson 的水密 ⇒ 粘连；GWN 的阈值 0.5 ⇒ 绝对朝向；神经场 ⇒ floater。**换方程就是换失败模式，不是换「更好」。**

**Hard**：
- **采样条件与拓扑保证**（$\varepsilon$-sample、Cocone 的「同胚」证明）—— 本库空白；
- **Poisson 的数值分析**：八叉树节点函数空间的性质、$L$ 的零空间与条件数、块 Gauss–Seidel 的收敛（原文只给类多重网格的启发式）；
- **Shi 2026 的层势五条事实与条件 Lipschitz**（那是另一个页面的 Hard，见 [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]]）。

## Learning Gap

1. **「保证」这一支在本库完全空白**：Cocone（Amenta–Bern 1998）、$\varepsilon$-sample、拓扑保证 —— **这是重建领域唯一「有定理」的一支**。没它，本页的「保证 vs 好用」那张表（见 §六）只有二手转述。
2. ~~**Screened Poisson 2013 没有一页**~~ ✅ **2026-12-21 已结清**：[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] 入库（9 图 + PDF）—— screening 项是能量的 $\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)}$，方程 $(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$、离散 $L+\alpha m$ 同稀疏；顺带改正本页旧版「水密是必然而非选项」（见 §四 修正）并新建 [[Screened Poisson Equation]]（第 100 个概念）。
3. **VRIP / 采集模态没有一页**：line-of-sight、confidence、space carving —— 只有 Poisson 论文 §5.2 与 Fig. 6 的转述。**「水密 vs 分离」的取舍缺一手。**
4. **神经隐式重建（NeuS / 2DGS / SuGaR）无承载页**：本库有 [[Radiance Fields]] / [[Gaussian Splatting]]，但「从神经场里取 mesh」这条线没有页。**（2026-12-17 记：[[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]] 入库，是 3DGS 几何正则的一步 —— 它接在 PGSR / AmbiSuR 之上用法线轴张量拧几何 —— 但不等于覆盖 NeuS / 2DGS / SuGaR；本页 Gap #4 仍开着。）**
5. **G3R（Wu–Xiao–Chen，SIGGRAPH 2026）本库外**：只在 Shi 2026 §8 被提到（Green 第三恒等式）；「Green 三条恒等式分别对应什么重建方法」缺一手。
6. **没有一次同资产的横向实测**：同一点云跑 Hoppe / Poisson / GWN / 神经，比水密率、粘连、细节、时间 —— 本库所有对比数字都来自论文自己的表（Table 2）。
7. **Shi 2026 的 $L+3$ 探针离散化未做**（原文 future work）。

## Next Step

1. **半小时实测（最便宜）**：拿一件扫描件或合成点云（两个分离球 + 一个厚壁壳），跑 Open3D `create_from_point_cloud_poisson` 的 depth 7 / 8 / 9，记录**时间 / 面数 / 是否把两个球连起来**。对照 [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] Table 1 的 ×4 律 —— **这是把本页的「水密代价」与「深度预算」变成自己数字的最短路径。**
2. **补 Gap #3（约 40 分钟）**：读 Curless–Levoy 1996 的 §3（VRIP 的距离场与 space carving）。~~Gap #2（读 Kazhdan–Hoppe 2013 的 §2 + §4）~~ ✅ **2026-12-21 已入库** [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]]。
3. **（可选，1 小时）用 20 行 numpy 在 2D 复现 Poisson 重建**：$\vec V$ → 散度 → 解 $\Delta\chi=\nabla\cdot\vec V$（FFT）→ 等值线；**2026-12-21 加一步**：把 $\alpha m$ 加上去解 $(\Delta-\alpha\tilde I)$ 的离散版，看 $\alpha$ 与 $2^d$（见 [[Screened Poisson Equation]] 的 Next Step 1）——与 [[Multigrid]] 的 Next Step 第 3 条（二维 V-cycle）是同一个实验的两半。
4. **待办（>1 小时）**：读 Cocone 1998 的 §3 采样条件与定理陈述（不必读证明），把 Gap #1 补成一手。

## Notes

- **建页依据（2026-12-15）**：`grep -ril "surface reconstruction"`（Research 内）命中 **12 个文件**（含今天新建的两篇论文与 Index），中文 `曲面重建|表面重建|泊松重建` 命中 **12 个文件**，`point cloud|点云` 命中 **69 个文件**，而 `ls Concepts/ | grep -i "surface reconstruction"` **为空** —— **库里到处在说「重建」，却没有一页承载它。**
- **本页是第 95 个概念页**（2026-12-14 建 [[Normal Orientation]] 为第 94 个）。两天连着建两页不是巧合：12-14 问「哪边是外」，12-15 的 Shi 2026 与 Kazhdan 2006 都链到 `[[Surface Reconstruction]]`（红链）—— **红链逼出了主题页。**
- **与 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] 的分工**：那一页讲 **1992 这一个答案**（为什么必须有符号、图传播怎么选、边界怎么来）；本页讲**整个领域的地图**（四步拆分、两条大路、方程决定失败模式、保证停在哪）。
- **与 [[Isosurface Extraction]] 的分工**：那一页讲「给定场怎么取出面」；本页讲「场从样本怎么来」（它的「决定 ⓿」是本页 ① 的一节）。
- **命名**：`Surface Reconstruction` 与 arXiv `cs.GR` 的用词一致；aliases 收了「曲面重建 / 表面重建 / 点云重建 / 泊松重建」。**「泊松重建」只是其中一条路线，不应作为主名** —— 主名用中性的 `Surface Reconstruction`。
- **一句话总结这条线**：**「有保证」和「好用」从未在同一篇里出现过** —— 1998 Cocone 有保证难用，2006 Poisson 好用无保证，2026 Shi 有理论无离散。**中间那一步（把连续理论离散化并且证明它继承性质）还是空的。**
- **未建页的邻居（记名）**：VRIP（Curless–Levoy 1996）、Cocone（Amenta–Bern 1998）、Power Crust（ACK01）、FastRBF（Carr 2001）、MPU（Ohtake 2003）、G3R（Wu–Xiao–Chen 2026）、神经隐式（NeuS / 2DGS / SuGaR）、SSD（Calakli & Taubin 2011）、Wavelet（Manson 2008）。
- **2026-12-21 补记（Screened 入库；两处改正 + 一处确认）**：今日 [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] 入库（结清 Gap #2），并新建 [[Screened Poisson Equation]]（第 100 个概念）。**改正**：① 本页旧版的「水密是全局解的必然」只在 Dirichlet 下成立 —— 2013 的 Neumann 在缺数据时让面延伸到边界（§四 修正）；② 「Poisson 丢掉了置信度」—— 2013 的 $w(p)$ 可以放置信度（虽然论文只设 $w=1$，未展开）。**确认**：$L+\alpha m$ 的稀疏模式不变（$m$ 的支撑 $\subseteq L$ 的支撑）；整体朝向仍是规范、局部不一致仍致命；「无理论保证」仍然成立。另：2013 把指示函数改成 $\chi\in\{\pm\tfrac12\}$，**零点就是等值面**（不再是 2006 的样本均值 $\gamma$）。
- **2026-12-17 补记（第 0 步被删了两次）**：今日入库 [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]] 与 [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]]，并把新概念 [[Projective Normal Field]]（第 97 个）建页 —— **两篇都在拆本页 §一 的第 0 步（朝向）**：iPSR 不要求先验朝向（每轮从等值面向内法线读回来，奇偶层多数票）；PNF 干脆不要符号（轴张量 $nn^\top$ 的凸松弛，固定证据下强凸唯一）。**对本页四条结论的修正**：① §四「水密是全局解的必然」—— iPSR 继承它（只出水密、不保锐边）；② §五「整体朝向是规范」—— PNF 把这句话推到极限：**连规范都不需要**，因为 $nn^\top$ 翻号不变；③ §六「有保证和好用没在同一篇里」—— PNF 给了「固定子问题强凸」，但交替整体仍无保证（Thm A.1 只限固定证据）；④ 唯一被真正改写的：**第 0 步不再是必经之路**（Gap #4 仍开，但已不是「整条线空白」）。**iPSR 的 `Table 1` 也顺手把本页 §三 的「场方程决定成本」补了一个数字：1400 万点 Lucy 在 $D=14$ 下 5 轮约 1.2 h、输出 2000 万顶点**。
