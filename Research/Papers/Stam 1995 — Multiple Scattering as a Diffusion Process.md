---
type: paper
title: "Multiple Scattering as a Diffusion Process"
authors: ["Jos Stam"]
year: 1995
published: 1995-06
venue: "Rendering Techniques '95（第 6 届 Eurographics Workshop on Rendering），pp. 41–50"
url: "https://www.dgp.toronto.edu/people/stam/reality/Research/pdf/egwr95.pdf"
code: ""
project_page: "https://www.dgp.toronto.edu/people/stam/reality/Research/pub.html"
category: [participating-media, subsurface-scattering, volumetric-rendering, numerical-methods]
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: Industry Adopted
user_level: Normal
status: unread
---

# Multiple Scattering as a Diffusion Process

## TL;DR

**多次散射不需要一阶一阶算到底。**

当光子的平均自由程远小于介质尺寸时，**方向这个自变量可以被抹掉**——强度场只剩两个矩（平均强度 $\phi$ 与通量 $\mathbf F$），辐射传输方程就塌成一条扩散方程。本文把这个近似从辐射传输文献搬进图形学，说清了两件此前含糊的事：**边界条件怎么写**，以及**这条方程怎么解**。

给了两个解：

| 解法 | 规模 | 时间（SGI Indigo / RS4000） |
|---|---|---|
| 多重网格有限差分 | $512\times512$，v-cycle 深 5，每层 3 次松弛 | **30 s** |
| 高斯 blob 有限元 | **76 个 blob**（vs 262,144 个格子） | **0.2 s** |

**150× 的时间、3450× 的更少未知量**，代价是精度"fairly good"。作者的结论句是：*The blob solution could be used in an interactive graphics package.*——**1995 年写下的这句话，就是今天每一个实时 SSS / 大气 / 体积云的前身。**

## Problem

1995 年的图形学只有**单次散射**：假设光线在介质里最多撞一次。这在薄雾里够用，在云里完全不够——**云之所以是云，就是因为光在里面撞了很多次**。

当时的多重散射有四条路，每一条都有明显缺陷：

| 路线 | 代表 | 缺陷 |
|---|---|---|
| 分区 radiosity | Rushmeier & Torrance 1987 | 假设各向同性散射；立方分区 |
| 离散方向 | Max 1994 / Languénou 1994 | 方向要离散，爆炸 |
| 蒙特卡洛 | Pattanaik & Mudur 1993、Blasi 1993 | 慢、有噪声 |
| 球谐（$P_N$） | **Kajiya & Von Herzen 1984** | 通用但**"diffusion 的性质被推导的通用性掩盖了"** |

### 关于 Kajiya & Von Herzen 1984 的一手转述（本库长期缺全文）

Stam 在第 1 节明确写了两件事，这是本库目前关于那篇论文**最可靠的一手转述**：

1. 他们用的是 **$P_1$ 截断**（原文自陈："We truncate the so-called 'p-wave', viz. after the $l=1$ term"）；
2. **在这个截断下得到的正是一个扩散型方程**——"Unfortunately this characterization was obscured by the level of generality of their derivation. **Also boundary conditions were not discussed in detail.**"

> **这句话解释了一个很奇怪的历史现象**：扩散近似在图形学里的"出生证"是 1995 年，但它的方程 1984 年就被推出来了。**差的不是数学，是"把它认出来"**——把 11 年的通用推导收成一个特例，并且补上边界条件。

**本库追了 18 天的 Kajiya & Von Herzen 1984 全文，今天从 Stam 这里拿到了需要的部分**：它做了什么（$P_1$）、缺了什么（边界条件）、为什么没被认出来（通用性）。

## Historical Context

```text
1960  Chandrasekhar《Radiative Transfer》   —— 天体物理，扩散近似的数学源头
        ↓
1984  Kajiya & Von Herzen                 —— P_1 展开，实际得到扩散型方程，但没被认出来
        ↓
1995  ★ Stam                              —— 显式写成扩散方程 + Robin 边界 + 两个数值解法
        · 第一次把"方向"这个自变量正式删掉
        ↓
2001  Jensen                              —— 同一个方程的解析解：偶极子（半无限平板）
        ↓
2008  Wang et al.                         —— 异质介质：多极子 + 扩散方程数值解
        ↓
2011  Arbree, Walter & Bala               —— 有限元解异质次表面
        ↓
2020  Hillaire                            —— 大气：把扩散（多重散射）做成 LUT
        ↓
2026  JADE                                —— 在渲染用的 Voronoi 格子上解同一个方程
```

**一条容易被忽略的错位**：扩散进图形学时做的是**云**（1995），六年后才做**皮肤**（2001）。而今天"扩散"在游戏里最常被提起的场合是 SSS。**同一个方程，先服务最不需要精确的那个应用，再服务最需要精确的那个——因为前者对误差不敏感。**

## Core Idea

### 一、把强度按方向展开到一阶，然后只留两个矩

漫射强度（介质内部因散射而产生的部分，区别于**约化入射强度**）按方向做一阶泰勒展开：

$$I_d(\mathbf x,\boldsymbol\omega)\ \approx\ I_d^0(\mathbf x)+\mathbf I_d^1(\mathbf x)\cdot\boldsymbol\omega$$

代入传输方程，**按 $\boldsymbol\omega$ 的阶数分组**，得到两个方程（这就是 $P_1$）：一个关于平均强度，一个关于通量。从第二个解出通量代回第一个，得到

$$\nabla\cdot(\kappa\nabla I_d^0)-\alpha I_d^0+S=0$$

$$\kappa=\frac{1}{\sigma_{tr}\rho},\qquad \sigma_{tr}=\Big(1-\frac{\Omega\bar\mu}{3}\Big)\sigma_t=\sigma_s\Big(1-\frac{\bar\mu}{3}\Big)+\sigma_a$$

> **⚠️ 一个真实的接口坑**：今天写这个量是 $\sigma_t'=\sigma_a+(1-g)\sigma_s$，Stam 写的是 $(1-\Omega\bar\mu/3)\sigma_t$。**那个 $/3$ 来自他把相函数按 $\int\Phi\,d\omega=4\pi$ 归一**（附录 A：$\Phi_0=4\pi$、$\Phi_1=2\pi\bar\mu/3$），$\bar\mu$ 因此不是今天的 $g$。**两式在各向同性（$\bar\mu=0$）时一致**，各向异性时数值**不可直接互搬**。这不是物理分歧，是符号约定的分歧——**但足以让一个照抄公式的实现整体偏掉。**

### 二、最关键的一步是边界条件（也是所有人跳过的一步）

$I_d$ 只保留了两个矩，于是"**边界上没有向内的漫射光**"这个物理条件**无法精确满足**——两个矩不足以表达"半空间内所有方向都为零"。

退而求其次：要求**总向内通量为零**。

$$\int_{\boldsymbol\omega\cdot\mathbf n<0}I_d\,(\boldsymbol\omega\cdot\mathbf n)\,d\omega=0$$

代入一阶展开后，它变成一个**关于 $\phi$ 与其法向导数的线性关系**——这就是 Robin 边界条件，也是今天 Jensen 偶极子、JADE、每一个大气模型都在用的那个边界。

> **判据**：**看到"扩散 + 边界"的实现，先问它用的是哪种边界条件。** 用 Dirichlet（边界上 $\phi=0$）会系统性偏暗、把光"吸"在表面；用 Robin 才对——**而这一个选择就能解释两种实现之间 20–30% 的亮度差。**

### 三、两个解法，两种"少花钱"的方式

**多重网格有限差分**：$512\times512$，v-cycle 深度 5，每层 3 次松弛，**30 秒**。它省的是**收敛速度**（平滑器杀高频、粗网格杀低频，见 [[Multigrid]]）。

**高斯 blob 有限元**：把 $\phi$ 展开成 $N$ 个高斯核的叠加：

$$\phi^0(\mathbf x)=\sum_{j=1}^{N}m_j\,e^{-\|\mathbf x-\mathbf c_j\|^2/r_j^2}$$

代入方程、在 blob 中心配点（collocation），得到 $N$ 个方程。**$N=76$ 就能顶 262,144 个格子**——存储少 3450 倍，时间从 30 s 降到 **0.2 s**。

> **这是本库第一次见到"无网格"这个词的实质前身。** 三十一年后 JADE 说的"no auxiliary grid"，在这篇里已经有了：**不要把解算在自己造的网格上——解在"能表达这个场的最少一组基"上。**
>
> 区别只在于：Stam 的 blob 是**为求解另造的**（渲染时不用），JADE 的格子是**本来就在那的**（渲染就用它）。**从"另造一套"到"借用已有的那一套"，是这三十一年真正发生的事。**

### 四、为什么方向依赖会消失（附录 A，本页最值得记住的一步）

把相函数与强度都展开成球谐，一次散射事件变成**逐阶相乘**：

$$\Phi_l\ \longmapsto\ \frac{\Phi_l}{4\pi}\cdot\Phi_l$$

而**除 $l=0$ 外，所有 $\Phi_l/4\pi$ 的绝对值都严格小于 1**。于是经过 $N$ 次散射，第 $l$ 阶矩按 $(\Phi_l/4\pi)^N$ 指数衰减，$l\ge1$ 的部分全部消失，只剩 $l=0$。

**这就是"可以只留两个矩"的证明，而不是假设。** 它同时给出了适用条件的直觉：**散射次数越多，扩散越准**——所以薄雾（单次散射主导）不适用，云（几十次）非常适用。

## Key Contribution

1. **把扩散近似显式化**：从 $P_1$ 的通用推导里收出一个具体方程，并命名它的各个量；
2. **补上边界条件**：Robin 条件，此后所有实时 SSS / 大气都在用；
3. **两个数值解法 + 一个数量级的成本对比**：这是"实时"第一次成为一个可讨论的选项；
4. **一个诚实的自评**：见下。

## Why It Works

### 判据：$\ell/L_0<1/4$

论文引 Siegel & Howell：当**平均自由程 / 特征长度**小于 **1/4** 时，扩散近似"通常被认为有效"。给的例子很具体：云 $L_0=100$ km，壶口蒸汽 $L_0=1$ m。

> **1/4 这个数比想象的宽松得多。** 它意味着"光子在穿过介质的过程中平均撞 4 次"就够开始用扩散了。**这解释了为什么扩散在工程上活得这么久——它不需要"撞很多次"，只需要"撞过几次"。**

### 扩散常数在什么时候大

- **前向散射**（$\bar\mu>0$）⇒ 扩散常数更大（光"走得更远"才被随机化）；
- **高 albedo** ⇒ 同样；
- 云两者都有 ⇒ **多重散射在云里最明显**——这也是它先被用在云上的原因。

## Limitations

1. **"扩散近似本身的精度没有被严格验证"**——作者原话：*The accuracy of the diffusion approximation itself has not been tested rigorously.* 他打算以后与离散纵标法对比，本文没做。
2. **§5.3 亲手给 SSS 泼了冷水**：把扩散用于次表面散射"because boundary conditions are only approximate in the diffusion approximation, **the results of such a simulation might not be sufficiently accurate**"。
3. **三维网格内存爆炸**：多重网格"在三维下受所有网格法的问题困扰：计算成本高、存储需求高"。这正是他提 blob 的动机。
4. **blob 的数值约束**：中心不能太近（否则不稳）；**超过约 200 个 blob 就不能直接 LU 分解**。
5. **只做了二维演示**：所有结果都是二维域（假设某个厚度 $d$），三维只是"应该可以"。
6. **没有与任何参考解做定量对比**——Fig. 3 是自己参数扫描，Fig. 4 是 blob vs 多重网格（自己 vs 自己）。

> **最有意思的是第 2 条。** 1995 年作者说"扩散做次表面可能不够准"；2026 年 JADE 正是这么做的，并报告扩散项承担了红车 **53%**、白酒瓶 **89%** 的光。
>
> **这不是打脸，是问题被重新定义了**：1995 年问的是"扩散准不准"（绝对正确性），2026 年问的是"扩散的参数能不能被解出来并改掉"（可辨识性与可编辑性）。**同一个近似，在两个不同的验收标准下，一个是"可能不够准"，一个是"够用且唯一可编辑"。**

## Game Development Relevance

**这一页的方程在每一个实时渲染器里，只是不叫这个名字：**

| 系统 | 用的是哪一部分 |
|---|---|
| UE `Subsurface Profile` / `Preintegrated Skin` | 偶极子 = 扩散方程在**半无限平板**上的解析解 |
| 大气（Hillaire 2020） | 多次散射 = 扩散的 LUT 化 |
| 体积云 / 雾 | 多重散射 = 扩散（或它的倍频近似） |
| 布料 / 叶片的透射 | 薄层极限，扩散退化成"透射" |
| [[Walk on Spheres]] / 无网格扩散 | 同一方程的随机游走解 |

**两条可以直接用的判据**：

1. **"这个 SSS 实现用的是哪种边界条件"**——Dirichlet 会偏暗并把光吸在表面，Robin 才对；
2. **"它把 $\sigma_t'$ 里的 $(1-g)$ 算进去了吗"**——漏了 $(1-g)$ 就等于把前向散射当成了真散射，介质会"太厚"，而调 $\sigma_s$ 补回来会让消光错掉（这条在 [[Subsurface Scattering]] 里已经记过）。

## Technology Evolution

```text
【同一个方程，五次换存放处，一次换验收标准】

1960  Chandrasekhar        —— 数学（天体物理）
1984  Kajiya & Von Herzen  —— P_1 截断（图形学第一次，但没被认出来）
1995  ★ Stam               —— 显式扩散 + Robin 边界 + 两个解法       ← 本篇
2001  Jensen               —— 解析解（偶极子）：把方程解成一个公式
2008  Wang                 —— 异质：多极子
2011  Arbree               —— 有限元
2020  Hillaire             —— LUT 化（大气）
2026  JADE                 —— 解在渲染表示自己的格子上，且参数可编辑
```

**读法**：前四步都在回答"**怎么解得更快**"，2026 那一步换了问题——"**解出来的东西能不能被改**"。

## Relationships

### Based On

- Chandrasekhar 1960 / Ishimaru 1978 —— 辐射传输与 $P_1$ 近似的数学；
- **Kajiya & Von Herzen 1984** —— $P_1$ 截断的前身（本库仍缺全文，见上文的转述）。

### Extends

- 单次散射时代（Blinn 1982 的云、Max 1994 的离散纵标）——把"只算一次"扩展到"算无穷次的一个近似"。

### Related

- [[Participating Media]] —— 母页。本页是它"第五种省钱方式：换方程"的源头；
- [[Subsurface Scattering]] —— 六年后同一个方程被搬到皮肤上，成为"解析扩散"那一代；
- [[Multigrid]] —— 本页的 30 秒解法就是多重网格；这也是该页"扩散型问题"的第一个实例；
- [[Walk on Spheres]] —— 同一方程的**无网格**反面：不算矩阵，走随机路径；
- [[Stam — Stable Fluids (1999)|Stam 1999 Stable Fluids]] —— 同一个作者，同一个套路：**把一篇老物理文献的方程搬进图形学，并给出一个能跑的离散**；
- [[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]] —— 把本页的方程解成闭式，代价是几何被冻结成半无限平板。

### Followed By

- [[2026-12-02-Figueroa-Araneda — JADE Translucency Needs a Medium|JADE 2026]] —— 三十一年后，同一个方程被解在渲染表示自己的格子上，并且**参数成了可编辑的物质量**。

## Personal Knowledge State

**Normal。** 你已有的：SSS 的三代近似、$\sigma_t'$ 与两个长度尺度、UE 的三个 shading model。**今天要补三件**：

1. **边界条件是这一步的一半**——扩散方程谁都会写，写对边界条件的才不发灰；
2. **$\ell/L_0<1/4$ 这个宽松判据**——扩散不需要"撞很多次"；
3. **"方向依赖按 $(\Phi_l/4\pi)^N$ 指数消失"**——这是"为什么可以只留两个矩"的证明，比"散射多了就各向同性"这句口头禅精确得多。

## Learning Value

- 能写出扩散方程并说清 $\kappa$ 里那个 $1/3$ 从哪来（两个矩的代价）；
- 能说出 Robin 边界条件为什么是"唯一可行的近似"，以及用 Dirichlet 会错在哪；
- 能解释"blob FEM 76 个未知量 vs 网格 262,144 个"为什么不是投机取巧，而是**换基**；
- 能把这套判据搬到任何一个"预积分过的物理量"上：**它冻住了什么，就卖掉了什么。**

## Visualization

![[Research/Files/Pictures/Stam 1995 — 图1 约化入射强度与漫射强度.png]]

**读图**：**全篇的两个量在这里分开。** $I_{ri}$（reduced incident intensity）是从边界 $\mathbf x_b$ 进来的那部分光，按 $\exp(-\int\sigma_t\rho\,ds)$ 一路衰减——**它只要求沿一条射线积分，所以便宜**。$I_d$（diffuse intensity）是在 $\mathbf x_0$ 处**由散射新产生**的那部分，方向分布接近各向同性——**它要求解方程，所以贵**。

**这个拆分就是"单次 vs 多次"的正式写法**：约化入射项管"还没撞过的光"，漫射项管"撞过的光"。今天每一个体积渲染器都在做同一个拆分，只是名字换成了 transmittance 与 in-scattering。（Fig. 1，Stam 1995）

> **注**：本 PDF 版本（作者主页的 `egwr95.pdf`）**缺失 Fig. 3 与 Fig. 4 的图像**（只剩图题，正文引用它们讨论参数扫描与 blob/多重网格对比）。这不是抽取失败——文件里那两页确实没有图像对象。**所以本篇只嵌了 Fig. 1。**

## Notes

- **原文获取**：作者主页 `dgp.toronto.edu/people/stam/reality/Research/pub.html` 的 `pdf/egwr95.pdf`，一次成功（11 页，90 KB，文字层可读但数学字形是 Type3 编码，公式要放大看）。
- **Springer 版本页码是 41–50**，Eurographics Workshop 版本常被引作 pp. 51–58（不同会议录的编号差异），引用时注意。
- **本文与 [[Stam — Stable Fluids (1999)|Stable Fluids]] 是同一个方法论**：把一篇非图形学的经典（这里是 Chandrasekhar/Ishimaru，那里是半拉格朗日）搬进来，补一个能跑的离散，然后给出一个"能实时"的数字。**这条"搬运 + 离散 + 一个数字"的公式，本库可以记成 Stam 的签名。**
- **一个未被回答的问题**（留给后续）：Stam 说 blob 超过 200 个就不能直接 LU，那 76 个 blob 的**表达能力上限**在哪？他没有给误差随 $N$ 的曲线。**JADE 也没有给"格子数 vs 精度"的曲线**——两篇相隔三十一年，都缺同一条曲线。
