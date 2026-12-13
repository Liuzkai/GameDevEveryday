---
type: paper
title: "Fast Winding Numbers for Soups and Clouds"
authors: ["Gavin Barill", "Neil G. Dickson", "Ryan Schmidt", "David I.W. Levin", "Alec Jacobson"]
year: 2018
published: "2018-08"
venue: "ACM TOG 37(4), Article 43 / SIGGRAPH 2018"
url: "https://www.dgp.toronto.edu/projects/fast-winding-numbers/"
code: "libigl (igl::fast_winding_number)"
project_page: "https://www.dgp.toronto.edu/projects/fast-winding-numbers/"
category: ["Geometry Processing", "Acceleration Structure", "Point Clouds", "Robustness"]
importance: A
historical_importance: 4
game_relevance: 4
production_readiness: Early Production
user_level: Normal
status: unread
---

# Fast Winding Numbers for Soups and Clouds

## TL;DR

**远场不是"近似得更粗"，是"换一个对象"。** 一簇偶极子的场，在远处**看起来就是一个更重的偶极子**——只用两个量（面积加权法向之和、面积加权质心）就能代表它。

$$w(q)\approx\frac{(\tilde p-q)\cdot\tilde n}{4\pi\lVert \tilde p-q\rVert^{3}},\qquad \tilde n=\sum_i a_i\hat n_i,\quad \tilde p=\frac{\sum_i a_i p_i}{\sum_i a_i}$$

于是 $O(m)$ 的直和变成 $O(\log m)$ 的树遍历，判据只有一行：**$\lVert q-p\rVert>\beta\,r$**。

**顺带解决了 2013 那篇的两个隐患**：① 它只对三角网格有定义，点云没有；② 它的层次加速靠**连通性**（外边界边数 $O(\sqrt m)$），而三角汤的边界可能和面数同阶——**在最需要它的输入上退化回直和**。

## Problem

[[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] 给出了一个漂亮的定义，但它的层次求值有一个前提：

> 对"合理三角化"的网格，外边界边数是 $O(\sqrt m)$。

**三角汤没有这个前提。** 扫描、建模工具导出、布尔失败后的残骸，都是"一堆互不相连的面片"——每个面片都自带三条边界边。此时 closure 的条数与面片数同阶，$O(m^{0.43})$ 退化成 $O(m)$。论文自己的实测（图 10）承认这一点：数据集里存在**稳定的线性子集**。

**所以问题不是"怎么把绕数算得更准"，是"怎么在不假设连通性的前提下把 $m$ 消掉"。**

## Historical Context

```text
1986  Barnes–Hut：树码（treecode）—— 远处用质心，近处逐对
1987  Greengard–Rokhlin：FMM —— 加上多极/局部展开，误差可证
  ↓
2013  Jacobson 等：广义绕数 + closure 层次
        · 精确、依赖连通性（外边界 O(√m)）
  ↓
2014  Dionne 等：射线穿刺做初猜，低置信体素回退到绕数直和
        · 原文自陈性能差到"不能到处用"
  ↓
2018 ★ 本文：树 + 单偶极子近似
        · 不要连通性、不要精确，只要 O(log m)
        · 顺便把定义推到点云
```

**这一段历史的位置**：它是"边界元方法"与"$n$-body 快速求和"这两条线在图形学里的正式合流。绕数是双层位势，双层位势的快速求和就是 1986/1987 那一套——**延迟了 32 年，因为没人把它当成一个位势问题看。**

## Previous Work

| 路线 | 做法 | 为什么不够 |
|---|---|---|
| **2013 的 divide & conquer** | 按连通分量切，在分量边界上用 closure | **预计算重**（论文实测慢 100×）、**评估开销高**、soup 上退化 |
| **GPU 直和**（Dionne & de Lasa 2013） | 把 $O(nm)$ 摊到 GPU 上 | **并行不改渐近**。$m$ 一涨就还回来 |
| **射线穿刺 + 回退**（Dionne 2014） | 打一条射线当初猜，低置信体素再算绕数 | 在 soup 上**漏出漂浮体素**（本文图 4） |
| **FMM**（Greengard–Rokhlin 1987） | 完整的多极 + 局部展开 | **开销与复杂度不划算**——本文与 Da 2016、Zhang 2014 得出同样结论，都退回树码 |
| **RBF 树**（Carr 2001） | 用 RBF 拟合 SDF，树加速 | 引入需要调的核参数（$\tilde n$ 那套不需要）；且不插值 |

> **一个反复出现的工程判断**：**FMM 在"精度要求很低、几何维度很低"的场合打不过 Barnes–Hut。** 多极展开的收益要够高的精度阶才回本，而内外判定只要 $10^{-3}$。

## Core Idea

**把曲面（或点云）看成一堆"偶极子"，然后对偶极子做 $n$-body 求和。**

推导链只有三步：

1. **连续形式**：把绕数写成对曲面的积分

$$w_S(q)=\int_S\frac{(x-q)\cdot\hat n}{4\pi\lVert x-q\rVert^{3}}\,dx$$

2. **认出核**：被积函数正是 Laplace 方程 Green 函数 $G(q,x)=-\frac{1}{4\pi\lVert x-q\rVert}$ 的**法向导数** $G_{\hat n}(q,x)=\nabla G\cdot\hat n$。所以在静电学里它叫**偶极子的电势**；在位势论里它是**双层位势**；$\Delta G_{\hat n}=0$ 离开 $q$ 成立 ⇒ **绕数调和**（2013 那篇是符号验证，这里是解析解释）。

3. **离散成点**：把积分当单点求积

$$w_S(q)\approx\sum_{i=1}^{m}a_i\,\frac{(p_i-q)\cdot\hat n_i}{4\pi\lVert p_i-q\rVert^{3}}$$

$a_i$ 是点 $p_i$ 在曲面上的**测地 Voronoi 面积**。**它不是可调权重，它有面积的量纲**（这一句是全文最容易被读漏的地方，作者专门用一段强调："*they actually have definitive meaning and physical units of surface area*"）。

> **于是"三角网格的绕数"与"点云的绕数"变成同一件事的两个特例**：对点定义做解析积分，就得到 2013 那篇的三角形立体角公式。**统一的来源不是巧合，是因为两者都是同一个双层位势的离散。**

## Technical Approach

### 一、点云的面积从哪来

$a_i$ 未知时：把 $p_i$ 与它的 $k$ 近邻（滤掉法向相反的）投影到最佳拟合平面，用 [Shewchuk 1996] 的 Triangle 算该点的 **2D Voronoi 面积**。$k=20$（点云 Laplace/质量矩阵文献的常用值），**结果对 $k$ 不敏感**；对面积精度也不敏感（作者把"用二次拟合补高斯曲率"留作增量改进）。

无朝向点云可以从平面定出法向（差一个符号）。

### 二、远场：单代表偶极子

一簇 $m$ 个偶极子，远处看像**一个更强的偶极子**：

$$\tilde n=\sum_i a_i\hat n_i,\qquad \tilde p=\frac{\sum_i a_i p_i}{\sum_i a_i},\qquad \tilde w(q)=\frac{(\tilde p-q)\cdot\tilde n}{4\pi\lVert\tilde p-q\rVert^{3}}$$

**这是泰勒展开的首项**：把 $G_{\hat n}(q,x)$ 在质心 $\tilde p$ 处展开，

$$G_{\hat n}(q,x)=\hat n\cdot\nabla G(q,\tilde p)+((x-\tilde p)\otimes\hat n)\cdot\nabla^{2}G(q,\tilde p)+\tfrac12((x-\tilde p)\otimes(x-\tilde p)\otimes\hat n)\cdot\nabla^{3}G(q,\tilde p)+\cdots$$

对 $m$ 个偶极子求和后，**每阶矩都是可预计算的和**：

$$\Big(\sum_i a_i\hat n_i\Big)\cdot\nabla G+\Big(\sum_i a_i(p_i-\tilde p)\otimes\hat n_i\Big)\cdot\nabla^{2}G+\tfrac12\Big(\sum_i a_i(p_i-\tilde p)^{\otimes2}\otimes\hat n_i\Big)\cdot\nabla^{3}G$$

**首项 = 单极（一个"更重的偶极子"），后面两项 = 偶极/四极修正。** 加阶就能把"远处"的半径缩小。

### 三、近场判据：一行代码

```
fastwn(q, tree):
    if ‖q − tree.p‖ > β · tree.r:      # 够远
        return tree.ŵ(q)               # 用展开
    elif tree 是叶子:
        return Σ 直和(tree 里的元素)
    else:
        return Σ fastwn(q, child)
```

**这就是全部。** $\beta$ 是全篇唯一的旋钮：$\beta=2$（三角）/ $2.3$（点）⇒ RMSE $10^{-3}$ / $10^{-2}$。

> **本库 12-11 把"panel clustering / ACA / FMM 的可容许性判据"记成一条硬缺口。今天可以说：它在实现里就是这一行。** 判据的全部内容是"**查询点到簇心的距离，除以簇半径，大于某个常数**"——β 的取值决定"多远算远"，而"远"的定义是"高阶项可忽略"。加上法向条件（Griesbach 2026 用"法锥 + AABB 偏移盒"）才是完整版；**在标量核上，一行就够。**

### 四、结果

| 度量 | 数字 |
|---|---|
| 数据集 | Thingi10k，**10,000 个模型** |
| 预计算 | 比 2013 **快最多 100×**（且 2013 是超线性、本文略次线性） |
| 平均求值 | 比 2013 **快最多 1,000×**，趋势贴合 $\log n$ |
| 单例（三角汤体素化，$100^3$=1M 查询） | 本文 **0.021 s + 0.184 s**；2013 **0.129 s + 9.13 s** |
| 精度（$100^3$ 体素，阈值 0.5） | **>50% 的模型零误分类**；平均 **363 个 = 0.0363%**；场 RMSE **8×10⁻³** |
| 误差与 $\beta$ | $\beta$ 增大会更快地把误差压到**单精度机器 epsilon（$10^{-7}$）**，那时耗时与 2013 持平 |

**最值钱的一格不是速度，是"$\beta=2$ 时阈值化结果与精确绕数逐体素相同"。** 换句话说：

> **近似的对象是"场"，验收的对象是"判定"。** 只要 $0.5$ 等值面没被推动，场上的 $10^{-3}$ 误差不产生任何可见后果。

## Key Contribution

1. **点云的绕数定义**（面积加权偶极子和），并证明它与三角网格的定义是同一个位势的两个离散。
2. **$O(\log m)$ 的树近似**，判据一行，误差可控且可调到机器精度。
3. **把"绕数"从"网格算法"变成"任意朝向采样集的算法"** ⇒ 扫描、点云、三角汤、混合表示全都接。
4. **五个下游应用**：体素化、SDF 符号化、3D 打印路径、洞洞网格布尔、点集曲面。

## Why It Works

**① 偶极子的场按 $1/r^2$ 衰减。**

原文：*dipoles have large local influence but they flatten out quickly ($1/r^2$) far away*。衰减快 ⇒ 远处的高阶矩贡献快速可忽略 ⇒ **一个簇可以被两个数代表**。这条对拉普拉斯核成立；对 $1/r$（单极）也成立但收敛慢一阶；对**振荡核**（Helmholtz）不成立——那需要另一套（多极 + 相位）。

**② 忽略连通性是收益，不是妥协。**

2013 用连通性换精确（closure）；本文**放弃了连通性**，于是预处理与评估都只依赖"点在哪"，不依赖"谁连着谁"。**这正是 soup 需要的**：soup 的定义就是"连通性不可信"。

**③ 误差落在"场"上，不落在"判定"上。**

绕数只在 $0.5$ 附近决定内外，而那里恰是**离曲面很近**的地方——那里树会递归到叶子做直和（不进近似）。所以近似误差集中在"远离曲面"的区域，而那里 $w$ 离 $0.5$ 很远。**误差大、后果小，是因为误差的空间分布与判定的敏感区不重叠。**

## Limitations

1. **近似有误差**（不是零）：Thingi10k 平均 0.0363% 体素误分类，>50% 模型恰好为零。**"通常没错"不是"永远没错"**——要保证就调大 $\beta$，代价是时间。
2. **不解决朝向问题**。整个方法建在 $\hat n$ 上；朝向错则符号错。对无朝向点云只能"定到差一个符号"。
3. **不保证拓扑**（连通分量、亏格都不管）。
4. **预处理仍是 $O(m\log m)$ 建树**，且树的构建质量影响常数（本文用简单 AABB 二分）。
5. **$\beta$ 是手调的单旋钮**，没有"给定误差目标自动选 $\beta$"的机制（只有经验曲线）。
6. **只在标量核上验过**；法向相关的核（辐射度那种带 cosine 的）需要额外的可容许性条件。

## Game Development Relevance

**它是"资产检查"这一类工具的正确底座**，而不是运行时算法。

| 场景 | 用法 | 成本量级 |
|---|---|---|
| **自动蒙皮权重**（Maya 已在用） | 体素化 + 绕数定内外 ⇒ 每个体素到曲面的距离与符号 | 秒级 / 资产 |
| **碰撞体生成** | 从"开放壳 + 洞"直接抽等值面，不必先修网格 | 秒级 |
| **SDF 的符号**（把无符号距离场变有符号） | 绕数当符号源，替换伪法线测试/射线穿刺 | 毫秒—秒 |
| **洞洞网格布尔** | 用对方的绕数场裁自己的面片（Jacobson 2016） | 秒级 |
| **资产 QA**：这件东西到底是不是实体 | 统计 $w\notin\{0,1\}$ 的体积占比 | 秒级 |

**关键读数**：单例 0.021 s + 0.184 s 是 **1M 次查询**（$100^3$）。**这是"离线一次、用很久"的成本形态**，不是每帧。真要做每帧，得问"这一帧真的需要重新判内外吗"——通常不需要（[[Contact Caching]] 那条判据）。

## Unreal Engine Relevance

- **导入期 SDF 生成**：UE 的 Mesh Distance Field 用体素化 + 射线一类判据；换成绕数可以去掉开放壳上的噪声（本文图 4 就是这个对照的实证）。
- **碰撞体**：Chaos 的简单碰撞/凸分解要求"大致封闭"；绕数让"不封闭也能定内外"。
- **不适合**：运行时每帧调用（$O(\log m)$ 是查询复杂度，不是常量）。

## Technology Evolution

```text
1986  Barnes–Hut / 1987 FMM：$n$-body 的两条路
  ↓
2013  绕数 = 双层位势（Jacobson 等，符号验证调和性）
        · 加速靠 closure（要连通性）、精确
  ↓
2018 ★ 本文：绕数 = 偶极子和（解析解释调和性）
        · 加速靠树 + 单偶极子（不要连通性）、近似
        · 副产品：点云也有绕数了
  ↓
2019+ libigl 提供 igl::fast_winding_number ⇒ 成为几何处理的标准件
  ↓
2026  Zhu 用它当度量基准；EPIC 把"深交叉"的出路指向它
```

**可迁移的形状**：**当"精确 + 结构化前提"撞上"脏输入"，正确的一步往往不是把精确做得更鲁棒，而是换一个"前提更少、精度可控"的表示。** 2013→2018 是这句话在几何处理里的标准样本；本库在 [[Position Based Dynamics]]（放弃精确约束换位置投影）与 [[Sequential Impulses]]（放弃拓扑无关换收敛）见过同一形状。

## Relationships

### Based On

- [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] —— 定义、调和性、BEM 解释全部继承；本文补的是**求值**与**点云**。
- **Barnes–Hut 1986**（树码）、**Greengard–Rokhlin 1987**（FMM）——远场展开的语法来源。
- **van Oosterom–Strackee 1983** —— 三角形立体角闭式（本文式 1 的实现基础，明确要求 `atan2`）。

### Extends

- 绕数的**定义域**：从"朝向三角网格"扩到"朝向点云"，并给出两者的统一推导（对点做解析积分即得三角形公式）。

### Related

- [[Self-Intersection]] —— 它的 Learning Gap #1 的另一半。2013 给判据，2018 给"判据能跑"。
- [[Radiosity]] —— 同一族数学（Fredholm 积分算子 + 层级近似）。**可容许性判据是共用的**：本页的 `‖q−p‖ > β·r` 就是 12-11 记下的那条缺口的标量版。
- [[Sparse Volumetric Representation]] —— 绕数产出的场要落到体素/窄带上，那是下游。
- [[Isosurface Extraction]] —— 在 $w$ 上跑 marching squares/cubes 就是"水密化"（本文的 3D 打印应用）。
- [[Level of Detail]] —— 树本身就是一层 LOD：远处用矩、近处用元素。

### Followed By

- **libigl 的 `fast_winding_number`** —— 事实上的参考实现。
- [[2026-11-10-Zhu — Real-Time Self-Penetration Repair for Skinned Characters|Zhu 2026]] / [[2026-12-12-Wang — EPIC Early Prevention of Self-Intersection in Neural Cloth Simulation|EPIC 2026]] —— 在自交验收里用到（前者用 2013 的 closure 版，后者只在 Limitations 指路）。

## Personal Knowledge State

`Normal`。这一页和 [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|2013]] 是**成对**读的：单独读 2013 会得出"绕数很慢"的结论（153 s），单独读 2018 会得出"绕数就是一个树近似"的结论（丢掉"精确解存在"这个基准）。

**今天最实质的一次认知更新**：过去把"可容许性判据"当成一个需要论文才能说清的东西（12-11 记为硬缺口）；**它其实是"距离/半径 > 常数"这一行**，而那个常数由"要多高的精度阶"决定。**难的不是判据，是展开的构造与误差界。**

**还没有一手把握的**：$\tilde n$ 的量纲为什么能当"强度"用（面积加权法向，量纲是面积 × 无量纲 ⇒ 面积，但公式里它替代了 $a\hat n$）；以及点云 $k=20$ 的敏感性曲线只有作者一句"不敏感"。

## Learning Value

**三条可搬走的判据：**

1. **"近似"的验收标准是"判定不变"，不是"数值接近"。** $\beta=2$ 时场有 $10^{-3}$ 误差，而阈值化结果**逐体素相同**。**问一个近似能不能用，要问"它移动了决策边界吗"，不是"它的 RMSE 多大"。**
2. **误差的空间分布比误差的大小重要。** 这里的误差集中在远离曲面处（树在那里才用近似），而判定的敏感区在曲面附近（那里走直和）。**两个集合不重叠 ⇒ 大误差无害。** 这条能直接搬去审任何"分级精度"系统。
3. **前提越少，越贵得起。** 2013 用连通性换精确，2018 丢掉连通性换 $O(\log m)$。**当输入的病态恰好是"连通性不可信"时，保留那个前提就是把成本花在不可能满足的条件上。**

## Visualization

![[Research/Files/Pictures/Barill 2018 — 图6 二十个偶极子聚成单代表.png]]
**读图**：三列 × 两行。上行是绕数场（红正蓝负），下行是 $\log\lvert w\rvert$。**左列**：20 个偶极子，近处场极其复杂（一堆涡旋）；**中列**：拉远，场变温和；**右列**：只用一个代表偶极子（那个红箭头）重画——**拉远后与中列几乎不可分辨**。**这就是"远场换一个对象"的全部论证**：不是把 20 个算得更快，是承认远处只需要 1 个。（图 6，Barill et al. 2018）

![[Research/Files/Pictures/Barill 2018 — 图4 射线穿刺与受控误差对比.png]]
**读图**：三格。① 带边界的网格（开放边、朝向冲突）；② **射线穿刺**体素化——注意躯干中间那片空洞与周围散落的孤立体素，这是"一条射线"的赌注输了；③ **快速绕数**——同一分辨率下边界干净。**这张图是"为什么必须用全局量"的最短证明**：两条路线都是近似，差别是**误差有没有被控制**。（图 4，Barill et al. 2018）

## Notes

- **今日无新前沿批次**（2026-12-13）。与 [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|2013]] 同日入库，两篇构成"定义 / 求值"一对。
- **PDF 一次 200**：`dgp.toronto.edu/projects/fast-winding-numbers/...pdf`（28,323,250 B，12 页）。**这是"作者项目页 > ACM DL"的又一例**（ACM 403）。
- **一处值得记的读法**：本文 §2 对 2013 的评价是"*achieves sub-linear performance for most meshes*"——**"for most meshes" 这五个字是全篇的动机**。它不是"我们更快"，是"他们的前提不总成立"。
- **FMM 的判决**：本文、Da 2016、Zhang 2014 三家独立得出"FMM 开销不划算、退树码"。**这解释了为什么图形学里 treecode 远比 FMM 常见**——精度需求低（$10^{-3}$ 就够判内外）时，多极展开的阶数收益回不了本。
- **数字口径提醒**：0.184 s 是 **1M 次查询**（$100^3$ 体素），0.021 s 是预计算。**不要把它读成"每次查询 0.18 µs 的实时性能"**——那是吞吐，不是延迟。
- **与 2013 的一处对照，值得单记**：2013 的图 10 用"细分恐龙"展示 $m^{0.43}$；2018 的图 10 用 **Thingi10k 一万个真实模型**展示 $\log n$。**一个用干净数据证明方法好，一个用脏数据证明方法不坏。**
