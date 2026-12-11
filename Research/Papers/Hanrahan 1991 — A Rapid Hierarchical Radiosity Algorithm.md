---
type: paper
title: "A Rapid Hierarchical Radiosity Algorithm"
authors: ["Pat Hanrahan", "David Salzman", "Larry Aupperle"]
year: 1991
published: 1991-07
venue: "SIGGRAPH '91 (Computer Graphics 25(4), pp.197–206)"
url: "http://www0.cs.ucl.ac.uk/research/vr/Projects/VLF/vlfpapers/radiosity/Hanrahan_P__A_Rapid_Hierarchical_Radiosity_Algorithm__SIGGRAPH1991.pdf"
doi: "10.1145/127719.122740"
code: ""
project_page: ""
category: ["rendering", "global-illumination", "radiosity", "hierarchical-methods", "occlusion"]
importance: A
historical_importance: 5
game_relevance: 5
production_readiness: "Industry Adopted（思想层：'按误差容限细分 + 只在需要处建链接'是 Lightmass/Enlighten 一系烘焙器的算法骨架，BF 细化则是 importance-driven 细分的祖先；具体实现已被路径追踪/光子图取代）"
user_level: Normal
status: unread
---

# Hanrahan / Salzman / Aupperle — A Rapid Hierarchical Radiosity Algorithm (1991)

## TL;DR

**别对所有对都用同一个分辨率。** 1984 年的辐射度要算 $n^2$ 个形状因子；本文改成：先问一对面片"用这一层算够不够准"，不够就细分**形状因子大的那一个**，够就在这一层建一条 **link**。判据是一个**误差预言器**（estimate），它同时干三件事——细分判据、终止判据、精度保证。

结果：98 个多边形、潜在 **1,002,288,378** 对交互，实际只用 **15,526** 条 link，一分钟后出图（SGI 4D/210 GTX）。块数上界 $O(n)$，最坏情形（大而近的平行面片）$O(n)$，垂直双多边形上意外地只有 $O(\sqrt n)$。

**而遮挡被写成 $F=V_eF_e$**——一个**乘在传输上的标量修正**，$V_e$ 由**固定条数**抖动光线估（4×4 网格 + 魔方阵配对），无误差界。这条选择让 1991 在数值上很便宜，也让之后三十五年所有的加速方法在遮挡面前停住——因为被积函数里放了一个阶跃函数。

![[Research/Files/Pictures/Hanrahan 1991 — 图7 层次细分与链接的可见性着色.png]]
**读图**：同一个房间（桌上有一只双翼机）按层次级别从细到粗拆成八张。每一层的线段就是该层建立的 **link**，线段的颜色是可见性：**白 = 完全可见，绿 = 部分可见，粉 = 被支撑平面切开，深蓝 = 基本不可见**。注意两件事：① 大面片只和大面片在远处相连，小面片和同等大小的小面片在近处相连（这就是"分辨率随距离变"）；② 越往下走，绿/粉越少、白与深蓝越多——**阴影边界只是一层薄边，绝大部分交互是布尔的**。（图 7，Hanrahan/Salzman/Aupperle 1991）

## Problem

1984 年的辐射度（[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)|Goral 1984]]）把场景切成 $n$ 个常亮度面片，算 $n\times n$ 的 shape factor 矩阵，解 $(I-PF)B=E$。两条硬伤：

1. **$n^2$ 的时空**：$n$ 稍大就是几十亿对。1986 年的 substructuring（patch / element 两层）只把常数降下来，阶没变；
2. **误差没有控制手段**：早期方法用均匀采样，混叠明显；后来把随机采样塞进光线追踪（Wallace 1989 等）缓解了采样误差，但"**该用多细的面片**"仍然靠人定。

本文的目标不是把积分算得更快，而是**让"算多细"变成算法自己决定的事**。

## Historical Context

```text
1984 Goral：封闭腔 form factor + 能量矩阵（视角无关 ⇒ 可预计算）；显式不含遮挡
  ↓
1985 Cohen & Greenberg：hemi-cube —— 遮挡靠 z-buffer 渲染进 form factor，第一次处理复杂环境
  ↓
1986 Cohen et al.：substructuring（patch/element 两层，常数降一半）
  ↓
1987-88 N-body 的三台机器：Appel（k-d 树，O(n log n)）/ Barnes-Hut（八叉树）/ Greengard-Rokhlin（多极，O(n)）
  ↓
★ 1990 Hanrahan & Salzman：无遮挡版，O(n) 块（技术报告 CS-TR-281-90）
  ↓
★ 1991 本篇：加遮挡 + 可见性一致性 + BF 细化 + 多重网格
  ↓
1993 Gortler：wavelet radiosity（把层次写成基）｜1994 Smits/Arvo/Greenberg：聚类
  ↓                                ｜1995 Sillion/Drettakis：按"阴影特征尺寸"控可见性误差
1995 Sillion：散射体 + 物体簇的统一层次
  ↓
2006 Atkinson & Chien：显式解阴影边界 ⇒ 下界 O(N^{3/2})
  ↓
★ 2026 Griesbach & Burstedde：K = K_free − A，遮挡变集合 ⇒ O(N log²N) 且误差可证
```

**一处必须说清的版本关系**：本文的**无遮挡版**是 Hanrahan & Salzman 1990（后以 "A Rapid Hierarchical Radiosity Algorithm **for Unoccluded Environments**" 为题收进 1992 年的书 *Photorealism in Computer Graphics*）。所以 1991 这篇的贡献恰恰是"**加遮挡**"——引 Crossref 上那个 1992 书名时会以为是另一篇论文，其实不是。

## Previous Work

- **hemi-cube（Cohen & Greenberg 1985）**：第一个把可见性真正塞进 form factor 的实用方法——把半球投到立方体五个面，用 z-buffer 逐像素判可见，硬件加速。本文称它"简单、快、能用工作站图形硬件加速"；
- **光线类 form factor**（Malley 1988 / Ward 1988 / Wallace 1989 / Sillion & Puech 1989）：用随机光线估形状因子，解决了混叠；
- **误差的两个来源**（本文的表述）：① 积分靠采样，均匀采样会混叠；② 两块面片"离得太近"时微分形状因子不再是好近似——**这个条件在边和角上经常出现**。Baum 1989 在这些地方切解析式，Wallace 1989 用自适应超采样；
- **substructuring（Cohen 1986）**：两层网格 + 按辐射度梯度递归细分；
- **N-body**（Appel 1985 / Barnes-Hut 1986 / Greengard-Rokhlin 1988）：本文的真正方法论来源。

**本文与 N-body 的三处差异，它自己列得很清楚**（这段是全文最值钱的方法论）：

| | N-body | Radiosity |
|---|---|---|
| 层次怎么建 | 从 $n$ 个粒子**往上聚类** | 从少数大多边形**往下细分**（本文不做聚类） |
| 叠加性 | 成立（势可以直接相加） | **不成立——因为有遮挡**（中间的不透明面会挡住光，系统因此非线性） |
| 方程 | 微分方程 | 积分方程（Fredholm 第二类） |

## Core Idea

**一个递归函数，三个角色：**

```text
Refine(p, q, Fε, Aε):
  Fpq = FormFactorEstimate(p, q);  Fqp = FormFactorEstimate(q, p)
  if Fpq < Fε and Fqp < Fε:  Link(p, q)          # 这一层够准，建链接
  else: 细分 F 较大的那一个（四叉），对每个子块递归
```

三个角色是同一个量 $F_\epsilon$ 的三张脸：**判据**（要不要再分）、**终止**（分到什么时候停）、**保证**（每条 link 的误差都差不多）。

**为什么误差能由 $F$ 控制**：从点到半径 $r$ 的圆盘的形状因子

$$F_{\text{disk}}=\frac{r^2}{R^2+r^2}=\Bigl(\frac{r}{R}\Bigr)^2\Bigl[1-\Bigl(\frac{r}{R}\Bigr)^2+\Bigl(\frac{r}{R}\Bigr)^4-\cdots\Bigr]$$

所以 $F$ 小 ⇔ $r/R$ 小 ⇔ **微分形状因子就是好估计**，误差项按 $(r/R)$ 的幂衰减。原文：*"In the N-body problem, this expansion is the multipole expansion. However, one need not ever calculate the expansion explicitly to use this algorithm."* —— 这句话是 1991 与 2026 的分水岭：**1991 只要误差衰减这个事实，不要展开本身**；2026 必须真的把展开写出来（因为要在簇上做 M2L）。前者便宜，后者才能给出复杂度与误差界。

**为什么块数是 $O(n)$**（一维论证，可背）：同层两块能直接交互，仅当它们之间**至少还隔着同层的一块**——否则立体角太大，会被推下去一层。于是节点 $p$ 只需连"父节点 $q$ 的邻居的子节点"，常数条。这个论证对每一层都成立 ⇒ 总交互数 ∝ 节点数。**Esselink 1989 独立得到过同一个结论。**

## Technical Approach

### 遮挡：$F=V_eF_e$

$$F=V_e\,F_e$$

$F_e$ 是不含遮挡的估计（上界），$V_e$ 是可见百分比。关键的单调性：**插入的遮挡面只能让传输变少**，所以真值永远不超过估计 ⇒ $F_e$ 天然是上界，$V_e\in[0,1]$ 是"扣多少"。

两种可见性测试：

1. **$O(1)$ 的几何测试**（只看这两块面片，不看环境）：判断互相朝向 / 背对 / 一个的支撑平面切开另一个。这一层完全免费；
2. **光线测试**：每块面片划成 2D 网格（典型 **4×4**），格子按**魔方阵**编号，对应编号的格子里的抖动点连成线段（Cook 1986 的相关采样，避免分层采样浪费）⇒ **每条 link 固定 16 条光线**。用 BSP 树（Thibault & Naylor 1987）把求交从 $O(n)$ 降到平均 $O(\log n)$。注意它**只回"挡没挡"，不求最近交点**——就是阴影测试。

**为什么是"固定条数"而不是"按需条数"**：因为 $F_\epsilon$ 已经保证了每条 link 的形状因子误差**差不多**，所以每条 link 的可见性估计也**应该用差不多的力气**。原文把这条写成 $T(n)=F(n)V(n)$——总时间 = 交互数 × 每次可见性代价。**这个推理干净、自洽，也是它没有误差界的原因**：等工作量 ≠ 等误差，除非你证明过。

### 可见性一致性（triage）

![[Research/Files/Pictures/Hanrahan 1991 — 图1 块状形状因子矩阵与层次细分.png]]
**读图**：左侧两根竖条是两块一维面片的**二叉细分树**（浅灰线是树边），右侧大方块是**块状形状因子矩阵**：每个标号块对应树上的一条弧（一次交互），块的**大小由交互发生在哪一层决定**——层越高块越大。图中所有块尺寸之和远小于 $n^2$，这就是"$O(n)$ 个块"的可视化。（图 1，Hanrahan/Salzman/Aupperle 1991）

本文最实用的一条观察：**大部分交互要么全可见、要么全不可见**。

| 场景 | 完全可见 | 完全不可见 | 部分可见 |
|---|---|---|---|
| 图 7（房间） | **52.6%** | **28.8%** | 18.5% |
| 图 8（两盏小亮灯，BF 细化） | 38.3% | 39.0% | 22.7% |

⇒ **约 4/5 的交互是布尔的**。于是三种命运各不相同：

- **全不可见** ⇒ 立刻停止细分（这条 link 根本不传能量）；
- **全可见** ⇒ 不必再测可见性（但可能还要细分）；
- **部分可见** ⇒ 继续细分；并且**故意放大**该处的形状因子误差，"逼"出更多细分。原文的理由：部分可见**就是**半影，而半影正是强度梯度最陡的地方，多花这点钱在视觉上最值。

代价：光线测试从 **177,968** 降到 **89,263**（部分可见测试 20,527 + 常规可见性测试 68,736），原文说"砍掉一半，运行时间也砍一半"。

**一个诚实的自我限制**：因为 $V_e$ 只由光线条数决定精度，而"全可见/全不可见"的判定在细分到某层后就不再复查，所以**阴影的锐利程度被网格分辨率锁住**——这是所有 link 类方法的共同天花板。

### 求解与细化

- **Gather / Shooting 都能写**：Gather 是递归累加 $p$ 的每条 link，再把能量沿树 push 下去、pull 上来（面积加权平均）；Shooting 是按亮度排优先队列，逐个"射"。本文指出它的 shooting **粒度比经典 progressive refinement 小得多**——因为一条 patch 只射给常数个交互对象，而经典法射给全场景；
- **多重网格**：逐轮把 $F_\epsilon$ 调小，把上一轮的解当初值 ⇒ 早期迭代在粗分辨率上跑，便宜；
- **BF 细化**（本文的名字）：把细分判据从 $F$ 换成 $B\cdot F$（**实际要传输的能量**）⇒ 有光的对才细分。效果很直观：灯附近交互暴增，暗角（本来因为距离近而交互多、但没光）被砍掉。**有了 BF 细化 + 多重网格，shooting 相对 gathering 不再有优势**——因为所有 link 携带的能量已经差不多大了，按亮度排序失去意义。

### 数字

| | 图 7（房间） | 图 8（BF 细化） | 图 10（最终图） |
|---|---|---|---|
| 多边形 | 98 | 98 | — |
| 潜在元素 | 44,773 | 175,964 | 52,841 |
| 潜在交互 | **1,002,288,378** | **15,481,576,666** | 约 **14 亿** |
| 实际块 / 元素 | 7,286 / 5,489 | 5,674 / 4,280 | 12,635 patch |
| 实际交互 | **15,526** | **11,800** | **20,150** |
| 耗时 | 约 1 分钟 | — | **3 分 57 秒** |

图 4 那条曲线值得单独记：垂直双多边形的交互数随元素数**只按 $O(\sqrt n)$ 涨**（原文：*surprisingly*）——因为细分形状像一棵"横躺的二叉树"，叶节点沿公共边排开；最坏情形是大而近的平行面片，$O(n)$。

![[Research/Files/Pictures/Hanrahan 1991 — 图5 相对误差随Feps变化.png]]
**读图**：误差预言器的**实测校准**，横轴是给进去的 $F_\epsilon$，纵轴是形状因子的相对误差（%）。圆点是垂直双多边形、方点是平行面片。**在 $F_\epsilon\le0.01$ 内两者都随 $F_\epsilon$ 上涨**（0→6% 与 2.5→5.5%），但 $F_\epsilon$ 一过 0.015，平行面片的误差**直接跳到 20%**，然后在 0.02–0.05 之间爬到 **33%**。原文把台阶归因于"细分是离散的"，但这条曲线的实际含义更硬：**这个预言器只在小区间内线性的，没有全局保证。**（图 5，Hanrahan/Salzman/Aupperle 1991）

![[Research/Files/Pictures/Hanrahan 1991 — 图10 最终图像.png]]
**读图**：论文的成品图（原文未给图注）。分片常亮的 radiosity 解，阴影边界**硬**（这来自网格分辨率而不是光源性质），边角与家具边缘的细分明显更密。（图 10，Hanrahan/Salzman/Aupperle 1991）

## Key Contribution

1. **把"算多细"变成算法问题**：误差预言器同时充当判据、终止条件与精度保证——这是本节所有后续方法的语法；
2. **块状矩阵表示**：$O(n)$ 个块 ⇒ 每次矩阵乘向量是线性的 ⇒ 迭代求解的成本从"随 $n^2$ 涨"变成"随交互数涨"；
3. **可见性一致性 + triage**：把布尔情形当作一等公民（全可见/全不可见立刻剪枝，部分可见留给细分），光线数砍半；
4. **BF 细化 + 多重网格**：把"要传多少能量"和"要分多细"绑在一起，progressive 的粒度从"整场景"降到"单条 link"；
5. **在结论里留下一份精确的欠账清单**（见下）——本库认为这是它历史上最重要的一笔。

### 结论里那三问（2026 年的全部题目）

> **What are needed are fast algorithms that compute visibility to within a given precision. Ideally, the less the precision, the faster the algorithm.** Visibility algorithms also need to be developed that consider **patch-to-patch** interactions and not just point-to-patch interactions, as are almost exclusively the case. Finally, what are needed to take advantage of the coherence found in typical environments are fast algorithms for **detecting whether patches are totally visible or totally invisible** with respect to each other.

拆成三条需求：① 可见性要能**按给定精度**算（精度是旋钮）；② 要 **patch-to-patch**（簇对簇，而非点对面）；③ 要能**快速判"全可见/全不可见"**。

三十五年后 [[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination|Griesbach & Burstedde 2026]] 交的正是这三件：① $\tau$ 容差或 $L$ 个样本 + 可证界；② 八叉树簇对簇的 M2L/M2T；③ 阴锥成员判定本身就是"这块在不在影子里"的布尔查询。**而且它引用了这句话**——原文：*"the foundational hierarchical radiosity method [14] identifies computing visibility efficiently within a prescribed accuracy as an unresolved challenge."*

## Why It Works

- **误差随尺度比衰减**是全部经济性的来源：远处的一对小块可以当一块算，因为它们"看起来小"；
- **单调性**（遮挡只减不增）让 $F_e$ 天然是上界，$V_e$ 只需估"扣多少"，不必估"加多少"；
- **树是免费的索引**：细分树同时是矩阵的行/列排序、也是求交加速结构的骨架；
- **误差均匀化 ⇒ 工作量均匀化**：所有 link 的 $F$ 差不多大，所以每条 link 值得花同样的力气。这条推论让"固定 16 条光线"变得合理——**但只在"误差 ≈ 常数 × $F_\epsilon$"成立时合理，而图 5 说明它并不总成立**。

## Limitations

- **只有漫反射、只有平面四边形**（patch = planar quadrilateral，四叉细分）、**只有静态**。物体一动，整棵树和所有 link 都要重建——这正是"烘焙"这个产品形态的由来；
- **误差预言器没有全局保证**：自己的图 5 就显示，$F_\epsilon>0.015$ 时平行面片的误差跳到 20%–33%。所以"每条 link 误差相同"是个**局部信念**，不是定理；
- **可见性无误差界**：固定 16 条光线、无置信区间。原文一方面自陈 *"current visibility modules probably compute visibility much more accurately than is necessary"*，一方面在结论里要"给定精度的可见性"——**这两句话必须一起读，才是 1991 的真实状态**；
- **输入多边形数 $k$ 仍进 $O(k^2)$**：原文明确 *"The separate problem of building clusters out of individual patches is not dealt with in this paper."* ⇒ 1994（Smits）/1995（Sillion）的聚类补这一刀；
- **无 paralellization、无 GPU**；1 分钟是 1991 年的 SGI 4D/210 GTX；
- **阴影锐度被网格锁死**：link 只有"全可见/全不可见/部分可见"三档，部分可见再细分到叶子也还是分片常数 ⇒ 半影是阶梯。

## Game Development Relevance

- **烘焙器的算法骨架就是这一篇**：Lightmass / Enlighten 一系的"把静态面切成 patch → 按误差容限自适应细分 → 只在需要处建立传输关系 → 迭代求解 → 写进 lightmap"，四个动作在这篇里都齐了。本库的观点：**判据（$F_\epsilon$ 当质量旋钮）比实现活得更久**；
- **"$F=V_eF_e$"解释了烘焙器里那些旋钮**：为什么"间接光质量"和"光线数"是两个旋钮？因为形状因子误差与可见性误差在这套分解里是两个独立的乘数。这是本库能给出的、最接近"旋钮为什么长这样"的解释；
- **表 1 那 81.4%**是今天"把遮挡当集合"的实证依据——不是 2026 年才发现的，1991 年就量出来了，只是当时用它做**剪枝**，不是做**表示**；
- **"移动物体要重烘"的物理根源**：$F$ 只依赖几何，几何一变 $F$ 全变；$V$ 只依赖遮挡关系，遮挡一变 $V$ 全变。两层都跟几何绑死 ⇒ **静态几何是这套方法的前提假设，不是工程懒惰**。

## Unreal Engine Relevance

- **可以说的**：Lightmass 的 "Static Lighting Level Scale"（每多少单位一个 texel）与 "Indirect Lighting Quality"（求解迭代/样本量）在功能上对应本文的 $A_\epsilon$（最小面片面积）与 $F_\epsilon$（形状因子容差）——两者都是"细分粒度"与"传输精度"两个旋钮。**这里只做功能类比，不宣称实现同源**；
- **BF 细化 ≈ importance-driven 细分**：按实际传输能量而不是按几何距离决定细分密度。今天的 GPU Lightmass / DDGI 里的"按亮度分配样本"是同一个直觉；
- **不能说的**：本文不含光子图、不含 path tracing、不含任何引擎集成。把它当 Lightmass 的"实现说明书"是过度解读——它给的是**问题分解方式**，不是代码。

## Technology Evolution

```text
1984 矩阵解：O(N³)、无遮挡、只凸四边形
  → 1985 hemi-cube：遮挡进 form factor（靠渲染）
  → 1988 progressive refinement：先射最亮的，可交互
  ★ 1991 本篇：层次 + 误差预言器 ⇒ O(n) 块；遮挡 = 乘性标量 Vₑ + 固定 16 条光线
  → 1993 wavelet radiosity：把层次写成基，误差分析更干净
  → 1994 Smits 聚类 / 1995 Sillion 聚类 + 按"阴影特征尺寸"控可见性误差
  → 1995 Sillion 统一层次（散射体 + 物体簇）
  → 2000s 工业化：lightmap / SH probe / PRT 各取一角（"视角无关 ⇒ 可预计算"的兑现期）
  → 2006 下界：显式解阴影边界 ⇒ 至少 O(N^{3/2})
  → 2026 反辐射度：遮挡变成集合，N log²N 且误差可证
```

**一条观察**：1991 之后十五年的所有进展（小波、聚类、特征尺寸）都在同一个框架里换零件——**把"层次"做得更细，把"可见性"调得更可控**。真正换框架的是 2007（antiradiance，改代数结构）与 2026（把它做成集合 + 可证界）。**框架换掉的时候，1991 的结论那三问才第一次被回答。**

## Relationships

### Based On

- **[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)|Goral 1984]]**：能量平衡方程 $B_i=E_i+\rho_i\sum_jF_{ij}B_j$ 与形状因子（本文式 1 就是它）；
- **N-body 三台机器**（Appel 1985 / Barnes & Hut 1986 / Greengard-Rokhlin 1988，库外）：层次化 + "远处一簇当一个"的两个关键念头；
- **Cohen & Greenberg 1985（hemi-cube）**：遮挡如何进入 form factor 的第一个实用答案（库外）。

### Extends

- **Hanrahan & Salzman 1990（无遮挡版，库外）**：本文是它的**加遮挡**版本。技术报告号 CS-TR-281-90。

### Improves

- **Cohen et al. 1986（substructuring）**：把"两层固定网格"换成"按误差自适应细分"，$n^2$ 的阶被真正改掉。

### Related

- **[[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)|Ward 1988]]**：同年同问题的另一条路——"需要哪算哪 + 缓存答案"，与本文"全场景一次分层解"是两条对立的结构选择；
- **[[Keller — Instant Radiosity (1997)|Keller 1997]]**：把 radiosity 的解重解读成"一组虚拟点光源"，名字直接继承自这条线；
- **[[Global Illumination]]**：本文是谱系表第 3 行（Radiosity）在"复杂度"这条轴上的关键节点。

### Contrasts

- **[[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination|Griesbach 2026]]**：**同一族、相反的代数位置**。1991 把遮挡**乘**在传输上（$F=V_eF_e$），2026 把遮挡**减**在传输上（$K=K_{\text{free}}-A$）。乘法的好处是数值便宜（$V_e$ 随便采），坏处是被积函数里有个阶跃函数 ⇒ 任何"远看光滑"的压缩都失效；加法的好处是两块各自保自己的光滑性 ⇒ 可压，代价是必须多跑一遍。

## Personal Knowledge State

- `user_level: Normal`。结论层可直读，四条能复述即到位：① **$O(n)$ 块**从哪来（同层必须隔着至少一块）；② **误差预言器的三重身份**（判据/终止/保证）与它的**失效边界**（图 5 的 20%–33%）；③ **$F=V_eF_e$** 这个分解为什么便宜、为什么挡住后代；④ **81.4% 是布尔**这个读数；
- **不强求**：$O(\sqrt n)$ 那条横躺二叉树的论证、BSP 的求交细节——知道结论即可；
- 读者做过 [[Lightmass in the Rendering Knowledge Map|Lightmass 专题]]，本文正好补上那张"接到库里已有的论文"表里"算法骨架"这一格（Goral 给问题、Ward 给缓存、Karis 给材质，缺的正是"怎么把它跑起来"）。

## Learning Value

- **学一次"判据即设计"**：这篇论文真正的发明不是数据结构，是"用误差当控制变量"。同一个动作在 2026 那里变成"用可证的界当控制变量"——**从"我猜误差正比于参数"到"我证明误差不超过某个函数"，中间隔了三十五年**；
- **看一个失败模式**：图 5 那条跳变的曲线说明，**误差预言器只在小区间内可信**。任何"用启发式误差估计驱动细分"的系统（今天的自适应网格、LOD、甚至某些神经渲染的采样器）都继承这个风险；
- **81.4% 这个数字的用法**：它既可以被读成"大部分情况很简单，剪掉它们"（1991），也可以被读成"大部分情况是集合成员问题，给它一个集合表示"（2026）。**同一个统计量，两种截然不同的用法——差别在于你想省时间还是想换表示。**

## Visualization

- 图 1（块状矩阵 + 两棵树）／图 5（误差 vs $F_\epsilon$）／图 7（八层细分与 link 的可见性着色，**金图**）／图 10（成品图）共 **4 张**已提取入库，源 PDF 为 TeX 重排矢量版（图 7/10 是原论文的 950px 位图，已转 PNG）；
- 未提取：图 2（一维邻居交互示意）、图 3（垂直双多边形的细分）、图 4（交互数 vs $\sqrt N$ 的散点）、图 6（魔方阵抖动光线）、图 8（BF 细化版）、图 9（多重网格逐轮图）——它们的结论都已写进正文数字；
- **未做 HTML**（§25 三问：① MD 表格与 4 张原图够用 ② 论文图完整 ③ 无需自绘几何）。

## Notes

- **为什么今天入库**：本库 [[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)|Goral 1984]] 的时间线里，"1991 层次 radiosity（O(N log N)）"一直是**一行裸文本、无页可点**；`grep -ril "hierarchical radiosity"` 全库 **0 命中**。这是本库"烘焙线"上最大的一处空洞；
- **来源**：UCL VLF 项目镜像（`www0.cs.ucl.ac.uk/.../vlfpapers/radiosity/`，1,441,383 B，12 页），PDF 是 **TeX 重排版**（metadata: `TeX output 1994.08.12`），公式与文字完整但**图 7/10 是扫描位图**（950×475 / 950×950，JPEG 内嵌，已转 PNG）。同目录还有 Cohen 1985 hemi-cube 与 Cohen 1988 progressive refinement，将来要用可直接取；
- **踩坑记录**：ACM DL 全站对本环境 403（Cloudflare），CiteseerX / Wayback / 多所高校课程页全部 429/404/000；**只有 UCL 这个 2001 年的老镜像目录能直接列目录下载**。以后找 1980–90 年代的图形学经典，先试 `vlfpapers` 这一类老课程镜像；
- **两处易错**：① 图 5 的"误差正比于 $F_\epsilon$"是原文的**断言**，不是图的实际内容（平行面片在 0.015 之后跳到 20%+）；② 1992 年那本 *Photorealism in Computer Graphics* 里的 "…for Unoccluded Environments" 是 1990 年的**无遮挡版**，别当成本文的另一个版本。
