---
type: concept
user_level: Normal
aliases: ["Voxelization", "Voxelisation", "体素化", "体素化表示", "volumetric representation", "parity count", "ray stabbing", "solid voxelization", "thin-shelled voxelization"]
prerequisites: ["[[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques]]", "二维奇偶射线法（点在多边形内）", "体素格 / 均匀张量积网格", "[[Isosurface Extraction]]（Marching Cubes）"]
first_introduced: "图形学里的精确体素化见 Huang 等 1998；**把体素化当作修复 / 简化手段**见 Nooruddin & Turk 2003（奇偶计数 + ray stabbing）；**当作内外分类的优化对象**见 Xiong 等 2026（single-cross consistency）"
---

# Voxelization

> **一句话**：体素化不是「把模型变成方块」，而是**把几何里的「哪边是内」换成一个可以投票、打分、优化的离散量**：一个规则的体素格，每格要么属于实体、要么不属于。
>
> **库里它管三件别处不管的事**：① **内外分类**（哪个体素是内）——三种读法：奇偶计数（XOR）、ray stabbing（OR）、单次穿越（恰好一次）；② **薄壳 vs 实体**（实体体素化的定义本身就是内外分类）；③ **分辨率的账**（体素尺寸是唯一旋钮，几何被它锁死）。
> **别混**：[[Sparse Volumetric Representation]] 管「稀疏体素怎么存、怎么遍历」；[[Isosurface Extraction]] 管「体素 → 三角面」；[[Surface Reconstruction]] 管「点云 → 体素 / 八叉树 → 等值面」。**本页只管「体素化这一步里，内 / 外是怎么被定下来的」。**

## Definition

### ① 体素格与体素值

一个规整的 $N\times N\times N$ 格（**rectilinear grid**），每格一个**密度值** $v\in[0,1]$：0 = 空格、1 = 完全在实体内部的格、0–1 之间 = 表面附近的格。**规则结构带来两个好处**（2003 原文）：① 没有多边形模型的拓扑病（洞、T-joint、双壁、非流形边 / 点都不存在）；② 可以直接用图像处理的一整套机器（滤波、距离图、形态学）。**坏处**：内存 $O(N^3)$、几何被分辨率锁死、细 / 薄特征在低分辨率下消失。

### ② 薄壳体素化 vs 实体体素化（这一条是分水岭）

- **薄壳体素化（thin-shelled）**：只按「体素到最近多边形的距离」给值 ⇒ 球只有壳附近非零、内部全 0。**提等值面会得到两层非常近的曲面**（壳的内外两面），不是一个实体。
- **实体体素化（solid）**：内部为 1 ⇒ 等值面是**单个表面**。
- **后果**：① 做**形态学**（腐蚀）时薄壳会被整层消掉（2003 原文：*if erosion is performed on a thin-shelled volume model, the erosion will completely destroy the surface*）；② 「内外分类」不是体素化之后的可选步骤，**它就是实体体素化的定义**。

### ③ 三种「内」：向量空间里的三种布尔读法

对同一条射线（或一条测试线段）数它与输入曲面的交点个数 $k$：

| 读法 | 规则 | 代数位置 | 重叠区（穿 4 次） | 内腔 / 内部细节 | 穿过一个洞 | 出处 |
|---|---|---|---|---|---|---|
| **奇偶计数** parity count | $k$ 为**奇数** ⇒ 内 | **模 2 加法（XOR / 对称差）** | 4 = 偶 ⇒ 判外 ⇒ **不并**穿插 | 被正确分出 ⇒ **保留** | 该射线**奇数样本** ⇒ 标**无效不投票** ⇒ 多方向多数票可修 | [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques\|Nooruddin & Turk 2003]] §3.1 |
| **ray stabbing** | 只留**首、末**两个深度样本，体素在两者**之间** ⇒ 内 | **取并（OR / 沿射线取外包）** | 首末之间全算内 ⇒ **并掉**穿插 | 首末之间一切算内 ⇒ **全抹掉** | 缺一个极端样本 ⇒ 判外 ⇒ **修不了** | 同上 §3.2 |
| **单次穿越一致性** single-cross consistency | 一条从**内偏移**到**外偏移**的测试线段必须**恰好穿一次**（$k=1$ 且 $\ell$ 短） | 不是结合律运算（对重叠不封闭）⇒ **只能靠优化定解** | $k\ge2$ ⇒ 缺陷证据 | 依赖标注：内腔需要自己的一套标注 | $k=0$ ⇒ 缺陷证据（缺屏障） | [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency\|Xiong 2026]] |

**第四种读法（不在本页表内，但必须知道它在隔壁）**：**广义绕数**（[[Generalized Winding Number]]）——$w(p)=\frac{1}{4\pi}\sum_f\Omega_f(p)$，**朝向加权**的立体角积分；它不看交点个数，看带符号的角度和。优点：对薄壁 / 小洞 / 非水密更鲁棒；缺点：**依赖朝向**（翻面会让 $w$ 崩坏）。**「体素化 + 绕数」= 2013 年之后的内外分类工业形态**。

### ④ 库里的三个「体素化」主场

1. **修复 / 简化**（2003）：体素化 →（形态学）→ 等值面 → QEM；「修复 = 转过去再转回来」；「简化 = 在体域里开 / 闭一次」。
2. **内外分类**（2013 → 2018 → 2026）：绕数（精确 / 快速）、单次穿越；嵌入从**均匀体素格**换成**共形体胞复形**（fTetWild 四面体 / VolumeMesher 多面体）。
3. **表示 / 存储**（2026 及以后，本库外居多）：稀疏体素（VDB / NanoVDB）把 $N^3$ 压成「只有表面附近的块」；这属于 [[Sparse Volumetric Representation]]。

## Core Principle

### ① 体素化这一刻，你在「离散化」的同时也「选了一个内外判据」

**体素是「采样点」还是「胞」**？这是两套完全不同的语义：

- **按点采样**（打一条射线过体素中心、或取距离场符号）：每个体素是一个点样本，内外是**点**的属性；分辨率越高越准，但永远有「点落在面上」的歧义。
- **按胞包含**（胞是闭集、界面是胞的边界面）：每个体素是一个**集合**，内外是**胞**的属性；边界就是「异标相邻」的胞面 —— **天然就是闭合的**、自交-free（Xiong 2026 的 Theorem 3.1 就是把这个语义用到极致）。

**判据**：**什么时候能用「胞」语义？**——当你能**保证**这些胞构成一个有效的共形剖分（无翻面 / 无退化），且你能给每个胞一个可信的标签。**均匀体素格是最简单的共形嵌入**（所以 2003 年能用）；**tetrahedral / polyhedral 嵌入**是它的泛化（所以 2026 年能用）。

### ② 三种「内」的对照表 —— 判据差异决定能力差异

| | 奇偶计数 | ray stabbing | 绕数（GWN） | 单次穿越 |
|---|---|---|---|---|
| 读不读输入朝向 | **不读** | **不读** | **读**（$\hat n$ 加权） | **不读** |
| 洞 / 缝 | 靠多方向投票（无效射线不投票） | **不行** | 好（小洞） | 行（$k=0$ = 缺陷证据） |
| 互穿部件 / 双壁 | **不行**（判空） | **行**（并掉） | 计数（重叠 = 2） | 行（$k\ge2$ = 缺陷证据） |
| 内腔 / 内部细节 | 保留 | **抹掉** | 保留（$w$ 计数） | 依赖标注 |
| 翻面 / 朝向不一致 | **不变** | **不变** | **崩**（0.954→0.123 的对照） | **不变**（0.954 平） |
| 是否全局优化 | 否（投票） | 否（合成规则：任一外即外） | 原版有图割（阈值 0.5 只是退化版） | 是（$E_{DE}$ + 图割 + 整组翻转） |
| 几何由谁定 | 体素分辨率 | 体素分辨率 | 等值面 / 图割嵌入 | 外部共形嵌入（fTetWild / VolumeMesher） |

**注意**：这张表里没有一格是「全胜」的——**每一种读法都是一种偏置**（XOR 偏重叠、OR 偏内部细节、绕数偏朝向、单次穿越偏大开口）。**选读法就是选你要防哪一类缺陷。**

### ③ 分辨率是唯一旋钮，但它管的账不止一笔

- **内存 / 时间**：$O(N^3)$（2003 年：叶片 268×128×161 的体素化占全流程 78% 时间）；稀疏体素（[[Sparse Volumetric Representation]]）是绕这笔账的工程解。
- **几何保真**：体素尺寸 = 能保留的最细特征尺度；输出面数**几乎只由分辨率决定**（2003 Table 3：Al Capone 13,476 面 → 体素 107×256×276 → 等值面 489,552 面）。
- **容差参数**：形态学的距离 / 闭合距离要与分辨率成比例（2003：**扫描分辨率 ≈ 10× 距离参数**）。
- **分类精度是否对分辨率敏感**：**2003**：分辨率是精度的前提（体素越细，内外越准，但洞反而更容易暴露）；**2026**：在 $h/L = 0.05/0.10/0.20$ 三档上平均 $\mathrm{IoU_{IN}}$ 只差 <1 pt（0.9521 / 0.9452 / 0.9431）——**分类精度对嵌入分辨率相对不敏感，而几何保真由嵌入保形性决定**（Ours(Poly) 保形、Ours(Tet) 允许近似）。**「分辨率」在 2003 是精度的旋钮，在 2026 是几何 / 成本 / 质量的三角交换。**

### ④ 从「投票」到「优化」：为什么必须走这一步

- **2003 的投票没有「目标」**：奇偶 / stabbing 给出的是每体素的一个**局部判定**，多数票只是对噪声投票；没有全局能量、没有「这个标注比那个标注更好」的比较。**后果**：不能表达「一致性约束」，也不能修补「投票自相矛盾」的地方。
- **2013 的绕数 + 图割**：第一次把内外做成**能量**（一元 = 绕数，成对 = 邻接面面积），但一元项仍要朝向。
- **2026 的单次穿越**：把一元项**变成标注自己的函数**（测试线段的目标由标注决定），于是**能量非凸、必须交替**（冻结系数 → 图割提案 → 真能量过滤 → 整组翻转）；代价是**无最优证书**，收益是**对朝向完全免疫**。

### ⑤ 界面提取这一步：体素化把「提取」降级成「集合边界」

- **体素 / 均匀格**：界面 = 等值面 ⇒ **必须跑 Marching Cubes**（+ 拓扑歧义修正、+ Taubin 平滑）——这是 2003 的做法，也是 `Isosurface Extraction` 的活。
- **体胞嵌入（2026）**：界面 = $\Gamma(x)=\{f:\operatorname{adj}(f)=\{c,c'\}, x_c\neq x_{c'}\}$ —— **异标胞之间的胞面**，**不需要 marching cubes**，闭合与流形性是嵌入 + 标注的集合论后果（非流形点 / 边用 Theorem 3.1 的恒星细分雕掉）。
- **判据**：**「界面」是提取出来的还是拼出来的，决定了你有没有自交 / 闭合的保证。**

## Prerequisites

- **二维奇偶射线法**：点在多边形内 = 向右打射线、数穿越次数的奇偶（3D 推广 = 3.1 的 parity count）；
- **体素格 / 张量积网格**：$N^3$ 内存、邻近关系（6-邻域 / 26-邻域）；
- **Marching Cubes**：体素 → 三角面，及其拓扑歧义（van Gelder & Wilhelms 1994 修正）；
- **距离变换**：Danielsson 4SED、欧氏距离图（形态学的引擎）；
- **图割 / Potts 能量**：二元标签 + 邻接成对代价 = min-cut（理解 2013 / 2026 用）；
- [[Sparse Volumetric Representation]]：稀疏体素的存储 / 遍历（VDB / NanoVDB）；
- [[Isosurface Extraction]]：体素 → 面的另一侧。

## Historical Evolution

```text
1980 Danielsson                4SED 欧氏距离图（形态学的引擎；本库外）
1994 van Gelder & Wilhelms       MC 的拓扑歧义修正（等值面处处流形；本库外）
1996 Curless & Levoy             VRIP：体素 + 占用区间 → 水密（体域重建源头；本库外）
1998 Shade 等                    Layered Depth Images（"深度 z-buffer" 的先例；本库外）
1999/2003 ★ Nooruddin & Turk     **奇偶计数（XOR）+ ray stabbing（OR）**；多方向投票（3 / 13）；实体 vs 薄壳；3D 形态学；分辨率 ≈ 10× 距离（本库）
2006 Hornung & Kobbelt           体图割 + 无朝向点云（本库外）
2013 ★ Jacobson et al.           GWN：绕数 + 图割（内外 = 朝向加权立体角）（本库）
2018 Barill et al.               快速绕数（O(log n)；体素化三角汤 100³ 查询）（本库）
2020 Hu 等 fTetWild               四面体化 + GWN 过滤（内部分类）（本库外）
2021 Diazzi & Attene             VolumeMesher：保形多面体嵌入（朝向派生图割代价）（本库外）
2023–26 稀疏体素（VDB / NanoVDB）把 N³ 压成表面附近的块（本库有 NanoVDB 论文）
2026 ★ Xiong et al.              单次穿越一致性：只依赖标注的判据 + 缺陷证据能量 + 流形细化定理（本库）
```

**一句话**：**「把几何换成内外二值格」这一件事没变；变的是「怎么定这个二值」——从投票（2003）到绕数积分（2013）到标注依赖的优化（2026），而「朝向」在钟摆上被请进来又踢出去。**

## Important Papers

| 论文 | 年 | 在本页的位置 |
|---|---|---|
| [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques\|Nooruddin & Turk 2003]] | 2003 | **出生端**：奇偶计数（XOR）/ ray stabbing（OR）/ 多方向投票 / 薄壳 vs 实体 / 形态学 / 分辨率 ≈ 10× 距离 —— **库内** |
| [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers\|Jacobson 2013]] | 2013 | **把「内」变成绕数积分**（朝向加权立体角；阈值 0.5 遇重复面片失效 ⇒ 图割）—— **库内** |
| [[Barill 2018 — Fast Winding Numbers for Soups and Clouds\|Barill 2018]] | 2018 | **绕数的快速版**（面积加权偶极子和 + 树近似，$O(\log n)$；体素化三角汤的实测）—— **库内** |
| [[Kazhdan 2006 — Poisson Surface Reconstruction\|Kazhdan 2006]] | 2006 | **另一条路**：八叉树 + 多重网格（不用均匀体素格）；体素化在这里是「被替代的基准」—— **库内** |
| [[Kazhdan 2013 — Screened Poisson Surface Reconstruction\|Kazhdan 2013]] | 2013 | 同上（screened 版）；$\chi\in\{\pm\frac12\}$、零等值面 —— **库内** |
| [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency\|Xiong 2026]] | 2026 | **当代端**：体胞嵌入（fTetWild / VolumeMesher）+ 单次穿越 + $E_{DE}$ + Theorem 3.1 —— **库内** |
| [[2026-11-10-Sifakis — Dynamic GPU Sparse Grids and Voxel-sequential Processing in NanoVDB\|Sifakis 2026（NanoVDB）]] | 2026 | **存储 / 遍历侧**：稀疏体素如何高效访问 —— **库内**；存储问题归 [[Sparse Volumetric Representation]] |
| Curless & Levoy，*A Volumetric Method for Building Complex Models from Range Images*（1996） | 1996 | 体素 + 占用区间（VRIP）—— **库外** |
| Huang 等，*An Accurate Method for Voxelizing Polygonal Meshes*（1998） | 1998 | 精确表面体素化 —— **库外** |
| [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points\|Hou 2022（iPSR）]] | 2022 | **下游用户**：每轮 screened PSR → 等值面 → 回灌法线 —— **库内** |

## Related Concepts

- [[Sparse Volumetric Representation]] —— **存储 / 遍历**（「稀疏体素怎么存」）；本页管「体素里的内 / 外怎么定」。
- [[Isosurface Extraction]] —— **提取**（体素 → 三角面）；2026 的「胞面界面」把这一步降级成集合边界。
- [[Surface Reconstruction]] —— **场 + 等值面**（点云 → 八叉树 / 体素 → 等值面）；八叉树是体素格的替代物。
- [[Generalized Winding Number]] —— **绕数**是体素化之后的第四种「内」；其 Important Papers 表的「Nooruddin 2003 未入库」一行今日结清。
- [[Normal Orientation]] —— 朝向：奇偶 / stabbing / 单次穿越**都不读**，绕数**读**；局部一致朝向在 2013 年后变成了隐式前提。
- [[Self-Intersection]] —— 自交：在体素化里「互穿」就是 $k\ge2$ 或「4 次穿越」；两种体素化对它的处理（并 / 抹）见上表。
- [[Mesh Simplification]] —— 2003 的另一半：形态学开 / 闭 = 带尺寸容差的拓扑简化。

## Technologies

- **DCC 体素重网格**：Blender Voxel Remesh / Mesh to Volume、ZBrush DynaMesh、Houdini VDB、3D-Coat —— 2003 那条管线（voxel size 是旋钮；闭洞 / 熔细件靠形态学 / 体积操作）。
- **体素化修复 / 水密化**：fTetWild（tetrahedral）、VolumeMesher（polyhedral）、ManifoldPlus、MeshLab / libigl 的 `igl` 工具 —— 2026 那条线的嵌入后端。
- **绕数实现**：libigl `fast_winding_number`（Barill 2018）、`igl::copyleft::winding_number`（Jacobson 2013）—— 体素化三角汤 / 点云的内外查询。
- **稀疏体素库**：OpenVDB / NanoVDB —— $N^3$ 的工程解。
- **SDF 烘焙 / 距离场**：体素化 + 距离变换 = 距离场（引擎里的 SDF 资产、流式体素地形）。

## Game Applications

| 用途 | 为什么是体素化 / 用哪种「内」 |
|---|---|
| **扫描 / 生成资产水密化** | 奇偶或单次穿越（不读朝向 / 翻面免疫）；互穿部件多 → stabbing 或 2026 的能量；**大开口 / 薄几何 → 歧义（Fig. 8）** |
| **碰撞体 / 物理质量属性** | 需要闭合实体 ⇒ 实体体素化 + 提取；Chaos / PhysX 的质量属性积分与凸分解都以闭合为前提 |
| **拓扑简化 / LOD** | 形态学 closing 把细碎洞、细桥熔进单件（椅子椅条 → 单连通）；比「简化算法自己决定」可控 |
| **距离场 / GI 探针 / 体积雾** | SDF 烘焙 = 体素化 + 距离变换；分辨率 = 精度 / 内存旋钮 |
| **可破坏 / 剖切（section cut）** | 布尔与剖切要「哪边是内」；体素化后的二值格使布尔退化成逐格运算 |
| **导航网格 / 室内空间** | 要**保留内腔** ⇒ **不能用 stabbing**（会填死）；用奇偶或绕数（得先有朝向） |

**都不是运行时算法**；预算 1–2 ms 的实时路径不要放它们（2003：分钟级 / 单核；2026：7.3 s / 模型）。

## Personal Knowledge

`Normal`。

**Easy 入口**：二维奇偶射线法；体素格是什么；「薄壳球 vs 实心球」的切片直觉；Marching Cubes 是什么；形态学开 / 闭。

**Normal 的核心三条**：
1. **三种「内」= 三种布尔读法**：奇偶 = XOR（重叠抵消、内腔保留、洞靠投票兜）、stabbing = OR（并穿插、抹内腔、修不了洞）、单次穿越 = 恰好一次（不读朝向，靠能量优化）。**判据差异 ⇒ 能力差异**，没有一格全胜。
2. **实体 vs 薄壳**：实体体素化才能做形态学（薄壳腐蚀就没了）；薄壳体素化提等值面会出双层。
3. **分辨率是唯一旋钮，但账不止一笔**：几何保真 / 内存 / 形态学距离（≈ 分辨率 / 10）/ 分类精度（2026：分类对分辨率不敏感 <1 pt；几何由保形性定）。

**Hard**：
- 为什么「深度 z-buffer」用正交投影 + 扫描转换就能一次给整列体素分类（增量扫描转换的代价模型）；
- 为什么「首末都留 = 双向扎一刀、不加钱」；为什么 stabbing 用「任一方向判外就判外」的保守合成；
- 为什么洞会让奇偶计数产生「奇数样本射线」而不是偶数——以及「无效射线不投票 + 多数票」的误差传播；
- 绕数的 $w(p)$ 为什么在翻面下崩（带符号立体角相加）而奇偶 / 单次穿越不变（只吃交点计数）；
- 单次穿越的 $E_{DE}$ 为什么必须把「长度」写进罚项（$k=1$ 并不够：两侧同标会让对侧目标跑到远处，$k$ 还是 1）；
- 为什么胞语义（异标相邻 = 界面）天生闭合、无自交（Theorem 3.1 的前提是有效嵌入 + 共形细分）。

## Learning Gap

1. **2003 的两种体素化没有一手复现**：库内还没有一次「同一兔子跑单方向 / 13 方向 / stabbing」的实测（原文数字：69,451 → 134,920 / 101,536）。
2. **Kazhdan 2006 / 2013 的八叉树 vs 均匀体素格**：本库只有前者作为「体素格的替代」被顺带提及，没有一篇系统比较（何时八叉树 / 何时均匀格）。
3. **「体素化 + 绕数」的工程细节**：GWN 在体素格上的实际开销（2013 精确 vs 2018 近似）本库只有转述，无一手对照实验。
4. **体素化到 SDF 的那条链**（体素化 → 距离变换 → 游戏里的 SDF / 流式体素）没有页面承载：[[Sparse Volumetric Representation]] 只讲存储；「SDF 距离场」一支也不在本页射程。
5. **2026 的能量与「大开口」的定量边界**：Fig. 8 只有三档压缩的定性图；「洞面积占比多大开始沿内壁走」没有数字。

## Next Step

1. **（20 分钟，最便宜）二维 numpy 小实验**：一个带洞、带互穿的两个方块的并集，同一张 64² 体素格上分别跑奇偶（单方向 / 4 方向投票）、stabbing、以及「单次穿越」的简化能量，看三种「内」的输出差异——**把本页的对照表变成能跑的图**。
2. **（15 分钟）把 2026 的 $E_{DE}$ 写成一个极简 toy**：两个胞的标注空间、2 个罚项，手算一遍全 OUT 的代价 $2\sum_{F_S} A_f$，验证「不需要种子」。
3. **（可选）读 2003 §3 原文**，把 Table 1 的五格各自**从代数读法推**一遍（而不是背它）。
4. **（待办）给 [[Mesh Simplification]] 回填一行**：形态学的开 / 闭 = 带尺寸容差的拓扑简化（2003 的另一半，那一页现在只讲 QEM / 视野）。 ← 今日已做

## Notes

- **建页依据（2026-12-23）**：建页前 `grep -rilE "voxeliz|体素化"`（Research 内，排除今日两篇新笔记）命中 **26 个文件**（概念页 8：[[Sparse Volumetric Representation]] / [[Surface Reconstruction]] / [[Generalized Winding Number]] / [[Normal Orientation]] / [[Projective Normal Field]] / [[Screened Poisson Equation]] / [[Walk on Spheres]] / [[Automatic Rigging]]；论文页 14：Hoppe 1992 / Kazhdan 2006 / Kazhdan 2013 / Jacobson 2013 / Barill 2018 / Hou 2022 / Sawhney 2020 / Sifakis 2026（NanoVDB）/ DC-SQEM 2026 / InstantGS 2026 / Gkaravelis 2016 / Lin 2013 / Xu 2020 RigNet / 新两篇），而 `ls Concepts/ | grep -iE "voxel|marching|watertight|repair"` **为空** —— **词一直有人在说，没有一页承载它**（与 [[Material Point Method]] / [[Symmetric Dirichlet Energy]] / [[Multiresolution Hash Encoding]] 同型）。今日 [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]] 入库作为**出生端**、[[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency|Xiong 2026]] 入库作为**当代端**，两篇同日入库 ⇒ 建页。
- **本页是第 102 个概念页**（12-22 的 [[Multiresolution Hash Encoding]] 是第 101 个）。
- **命名**：主名 `Voxelization`（2003 与 2026 两篇的主线用词都是 voxelization / volumetric embedding）；aliases 收「体素化 / 体素化表示 / parity count / ray stabbing / solid voxelization / thin-shelled voxelization」。
- **与 [[Sparse Volumetric Representation]] 的分工**（写清楚以免撞车）：那页是「**怎么存 / 怎么走**」（稀疏度 ↔ 跳数、存在性单独存、只读不是结构的天性）；本页是「**怎么定内外**」+「**分辨率是唯一旋钮**」。**两页都在说体素，但问的是两个问题。**
- **口径提醒**：① 2003 的两个数字（Table 3 vs Fig. 6/9）不一致，引用带出处（见 2003 笔记 Notes）；② 2013 GWN 的阈值 0.5 版**不是**原论文的完整方法（原版有图割）；③ 2026 的 IoU 对分辨率不敏感（0.9521 / 0.9452 / 0.9431）是**分类**的结论，不是**几何保真**的结论。
- **未建页的邻居（记名）**：Curless & Levoy 1996（VRIP）、Huang 1998 精确体素化、Shade 1998 LDI、van Gelder & Wilhelms 1994、Danielsson 1980、Hornung & Kobbelt 2006、fTetWild 2020、VolumeMesher 2021、ManifoldPlus 2020。
