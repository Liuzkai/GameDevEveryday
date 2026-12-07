---
type: concept
user_level: Normal
aliases:
  - Constraint Solving
  - 约束求解
  - 约束求解器
  - constraint solver
  - 约束满足
  - 乘子法
  - Lagrange multipliers
prerequisites:
  - "[[Contact Dynamics]]"
  - "[[Position Based Dynamics]]"
first_introduced: "降维坐标（Featherstone 1987）→ 乘子 + 迭代（Gleicher 1994）→ 乘子 + 树消元（Baraff 1996）→ 位置投影（PBD 2007 / XPBD 2016）"
---

# Constraint Solving

## Definition

**"让一组必须成立的关系在数值上成立"的那一层。**

物理引擎里所有的"必须"都长这样：两根骨骼要连在一起、门只能绕轴转 90°、脚不能穿进地面、布料不能伸长、体积要守恒。它们在数学上是**约束**，在工程上是**每帧要解一遍的方程组或投影**。

这一页只回答一个问题：**同一个"必须"，有哪几种让它成立的算法，各自的代价长什么样。**

## Core Principle

### ① 两种表述，是一个选择题

| | **降维坐标**（reduced / generalized） | **乘子**（maximal + constraint forces） |
|---|---|---|
| 未知量 | 只描述剩下的 $n$ 个自由度 | 全部坐标 + $c$ 个乘子 $\lambda$ |
| 约束怎么成立 | **构造上成立**（坐标只表示合法构型） | 靠力维持（$\lambda$ 是那个力的大小） |
| 代价 | 关节链 $O(n)$（Featherstone） | 解 $A\lambda=b$，$A=JM^{-1}J^{\mathsf T}$ |
| 漂移 | **没有** | **有**（积分误差让约束慢慢分开） |
| 扩展性 | 差：每种"约束 × 物体 × 几何"的组合要一份新参数化 | 好：刚体、约束、几何互为黑盒，随便拼 |
| 不等式 | **写不进去**（限位、接触都要另想办法） | 天然支持（LCP / 投影） |

> **判据：要"精确且无漂移"选降维，要"能随便拼约束"选乘子。游戏几乎总是后者**——因为玩法要求"任意加一个约束"，而不是"任意加一个关节链"。

### ② 乘子法的成本，由约束图的形状决定

这是本页最该带走的一条，来自 [[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]]。

要解的矩阵是 $A=JM^{-1}J^{\mathsf T}$，它非零当且仅当两个约束**共享一个刚体**。于是：

| 约束图的形状 | $A$ 的样子 | 代价 |
|---|---|---|
| **串联链**（每个约束只连邻居） | 三对角 | $O(n)$（带状 Cholesky） |
| **树**（分支但无环） | 稀疏但**不**带状（无置换可救） | $O(n)$（**按树消元**，无 fill-in） |
| **星形**（所有约束共享一个刚体） | **完全稠密** | $O(n^3)$ |
| **有环 / 有限位 / 有接触** | 前 $n$ 个是树，剩下 $k$ 个是稠密块 | $O(n)+O(nk)+O(k^3)$ |

**关键洞察**：$A$ 是 $H=\begin{bmatrix}M&-J^{\mathsf T}\\-J&0\end{bmatrix}$ 的 Schur 补，而 **Schur 补会把稀疏性吃掉**。所以"小矩阵"可能是满的，"大矩阵"反而永远稀疏。**别形成 $A$，直接按图消元。**

> **判据：约束的"数量"不是成本，约束图的"形状"才是。** 同样 100 个约束，串成链是 $O(n)$，全挂在一个父节点上是稠密。

### ③ "贵"有两种，别混

| | 关节类（等式、成对、无环） | 接触 / 限位（不等式） |
|---|---|---|
| 出现在 | 骨骼、悬挂、机械臂 | 地面、堆叠、自碰撞、关节限位 |
| 数量级 | $n$ | $k$ |
| 单项代价 | $O(1)$（一次树回代） | $O(n)$（**每次接触都要对整棵树回代一次**）+ LCP |
| 总量 | $O(n)$ | $O(nk)+O(k^3)$ |

**所以"接触多了会慢"不是 LCP 的错，是 $O(nk)$ 的错**——每一个接触都要问一次"整棵树会怎么让"。这条解释了引擎里的分层：**关节走直接法，接触走小系统 / 迭代。**

### ④ 五条路线，按"什么时候决定答案"分

| 路线 | 代表 | 什么时候定答案 | 典型失效 |
|---|---|---|---|
| **直接分解** | 带状 Cholesky / 树消元（Baraff 1996） | 一次算完 | 有环就退化；串行、不好并行 |
| **迭代**（Krylov） | 共轭梯度（Gleicher 1994） | 收敛到够准为止 | 条件数差时慢（大质量比） |
| **LCP / QP** | Baraff 1994、MuJoCo、PGS（精确形式） | 一次算完（含不等式） | $k$ 大时 $O(k^3)$；PGS 收敛慢 |
| **增量迭代**（顺序冲量） | **[[Sequential Impulses\|Catto 2005]] / 现代实时引擎** | **拖到下一帧**（warm start） | **有状态**：复现性要额外买；摩擦与角动量被改坏 |
| **投影** | [[Position Based Dynamics\|PBD]] / XPBD | **每步把位置拉回约束集** | 软 = 没解完；迭代数改手感 |

> **后两行是游戏的主流**，原因不在数学，在**产品**：投影没有漂移（位置永远合法）、顺序冲量没有矩阵（每迭代 $O(1)$ 且与拓扑无关）、加一种约束只要写一个函数/加一个 $\lambda$。代价分别是"软没有物理单位"（直到 XPBD 引进 $\alpha$）与"求解器有状态"。

### ⑤ 漂移与不收敛是两种病

看到"角色关节慢慢分开 / 车悬挂慢慢塌"，先分清：

- **漂移**（乘子法特有）：约束在数学上成立，但数值积分让构型慢慢离开约束面 ⇒ 修法是**稳定化**（Baumgarte）或**子步**（见 [[Substepping]]）。
- **不收敛**（迭代法特有）：约束在这一步就没解够 ⇒ 修法是**加迭代 / 换预条件 / 减质量比**。

**两者的修法相反**：漂移加迭代没用（每步都解得挺准，是积分走偏了）；不收敛加子步只会更慢（每步都解不够）。

### ⑥ 精度可以分期付款（2026-12-06 补）

第五条路线（[[Sequential Impulses|顺序冲量]]）只做了一件事就把这一页的前五节全部绕开：**它不在这一帧算完。**

- **不算矩阵**：不形成 $JB$，每次迭代只改两个 6-向量 ⇒ **每约束 $O(1)$，与约束图的形状无关**；
- **不算对也没关系**：把上一帧的 $\lambda$ 当这一帧的初值（warm start），**收敛的钱摊到几帧里去付**。

于是本页第 ② 条的那个"成本由图的形状决定"在这里降级成了一句弱话：**图的形状不再决定成本，只决定要迭代多少次。** 同一张图，Baraff 拿它换复杂度，Catto 把它变成一个收敛系数。

**代价立刻出现，而且不是"精度低一点"那种代价**：求解器从**函数**变成**有状态的系统**。同一个 1% 密度比的两箱堆叠，缓存**关**时顶箱**陷进**底箱，缓存**开**时顶箱**滑落**——**两种不同的失败模式**。所以：

> **一旦允许跨帧摊销，"可复现"就不再是默认属性，而是一件需要额外购买的东西**（固定迭代顺序 + 固定缓存策略 + 固定时间步）。见 [[Contact Dynamics]] 第七节。

### ⑦ 缓存不止一层，而只有一层能查票（2026-12-07 补）

"把上一帧的答案留给这一帧"这句话，在物理里指三件不同的事，风险差一个量级：

| 层 | 缓存什么 | 验证它要花多少 | 错了会怎样 |
|---|---|---|---|
| 几何 | 分离平面所嵌的面/边、极值点 | $O(n)$，甚至次线性 | **当场失效**，回落重算 |
| 拓扑 | 接触点 id / 流形结构 | 看 id 还在不在 | $\lambda$ 张冠李戴 ⇒ 抖 |
| 对偶 | $\lambda$ 本身 | **等于再解一遍** | **静默**：这一帧没解完，看起来却像解完了 |

本文第 ⑥ 条说的"分期付款"，付的是**第三层**的钱；而 [[Baraff 1990 — Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation|Baraff 1990]] 早在十五年前就做了**第一层**，并且给出了这一层为什么安全的理由：**它缓存的是一张能被查的票**。

> **判据：验证代价 ≥ 重算代价的东西，不是缓存，是赌博。** 工程上敢往第二、三层走，前提是第一层已经把失效率压到了 0.x%。三层合起来见 [[Contact Caching]]。

## Prerequisites

- **刚体动力学的两个矩阵**：$M$（质量 / 惯量）与 $J$（约束的雅可比）。本库尚无独立的 Rigid Body Dynamics 页，暂由 [[Contact Dynamics]] 的记号代偿。
- **线性方程组的两种解法**：直接（Cholesky / LDLᵀ）与迭代（CG / Gauss-Seidel）。**只要知道"直接法的成本看 fill-in，迭代法的成本看条件数"就够用。**
- **不等式与互补条件**：$0\le f\perp v\ge0$。见 [[Contact Dynamics]]。

## Historical Evolution

```text
1974  Vereshchagin    串联链线性时间（当时未被称为线性）
1987  Featherstone    铰接体惯量 ⇒ 开链 O(n)（降维路线顶点）
1988  Barzel & Barr   动态约束：约束力 = 乘子，可"软"
1990  Witkin/Gleicher/Welch  交互式约束动力学
1994  Gleicher        CG 解乘子 O(n²)（Bramble）
1994  Baraff          接触 LCP O(k³)（不等式做通）
1996  ★ Baraff        不形成 A，解 H，按树消元 ⇒ 等式链 O(n)
2001  Jakobsen        Verlet + 位置修正（游戏侧源头，GDC 讲义）
2004  Smith / ODE     速度级 + 近似摩擦（引擎侧形式来源）
2005  ★ Catto         顺序冲量：界=字段、每迭代 O(1)、warm start 把收敛摊到帧间
2007  Müller et al.   PBD：把约束写成位置的函数，迭代投影
2013  Macklin & Müller  PBF：密度约束 + 人工压力
2016  Macklin et al.  XPBD：柔度 α（m/N）把"软"变成材料参数
2020  Müller et al.   刚体 + 关节 + 摩擦进同一 PBD 框架
2026  SimSure         不改进求解器，检查喂进去的树与质量对不对
```

**这条线的形状**：前二十年是"怎么解得更快"（$O(n^3)\to O(n^2)\to O(n)$），2007 年之后是"**怎么解得更稳、更好调**"——**行业把精度让给了可调性**。而 1996 年那篇的判据（成本由图决定）没有过期，只是被藏进了引擎的分层结构里。

## Important Papers

- [[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] — **本页主节点**：两种表述的对照、$A$ vs $H$、树的完美消元序、辅助约束 $O(nk)+O(k^3)$、漂移。
- [[Baraff 1994 — Fast Contact Force Computation for Nonpenetrating Rigid Bodies|Baraff 1994]] / [[Baraff 1991 — Coping with Friction for Non-penetrating Rigid Body Simulation|Baraff 1991]] — 不等式（接触 + 摩擦）的那一半。
- [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] — **第五条路线的说明书**：界即字段、$s\times12+s\times2$ 稀疏存储、warm start、Baumgarte 稳定域。**它把"成本由图形状决定"降级成"由迭代次数决定"。**
- [[Müller 2007 — Position Based Dynamics|PBD 2007]] / [[Macklin 2016 — XPBD Position-Based Simulation of Compliant Constrained Dynamics|XPBD 2016]] / [[Macklin 2019 — Small Steps in Physics Simulation|Small Steps 2019]] — 投影路线三代（本库均已入库）。
- [[Müller 2002 — Stable Real-Time Deformations|Müller 2002]] — 共转弹性：**约束不一定是"关系"，也可以是"材料"**。
- [[2026-12-04-Jauhri — SimSure Behavior Guarantees for Interactive 3D Assets|SimSure 2026]] — **反向的一篇**：不研究怎么解，研究"喂进去的树、质量、碰撞体写对没有"。

## Related Concepts

- [[Contact Dynamics]] — 不等式那一半的展开（Delassus 矩阵、LCP、PGS 收敛）。
- [[Position Based Dynamics]] — 投影路线；**与乘子法最该对照的一页**（软 = 没解完 vs 软 = 材料）。
- [[Sequential Impulses]] — 第五条路线的展开：盒约束为何让投影 $O(1)$、warm start 为何让系统有状态、缓存开/关的两种失败。
- [[Substepping]] — 漂移与截断的另一半账。
- [[Multigrid]] — 同一个"用结构换复杂度"的思路（那里换的是频率，这里换的是约束图）。
- [[Simulation Readiness]] — 求解器的**输入端**：树、质量、碰撞体、关节限位。
- [[Physics-based Character Animation]] — 应用场：ragdoll 的关节树 + 接触。

## Technologies

- **Featherstone / 铰接体算法**：开链 $O(n)$，引擎的 articulation 用的就是它。
- **树消元（Baraff 1996）**：不形成 $A$，按图消元；现代"matrix-free"求解器的早期样本。
- **PGS（projected Gauss-Seidel）**：接触的工业默认；收敛速度由 Delassus 矩阵的条件数决定；工程形态见 [[Sequential Impulses]]。
- **PBD / XPBD**：游戏里布料、毛发、软体、破碎的默认；**软化是设计参数**。
- **约束稳定化（Baumgarte）**：给漂移打的补丁；参数选择是工程经验。

## Game Applications

- **Ragdoll**：关节是树（$n$ 大），接触少（$k$ 小）⇒ 直接法最优；**但如果所有肢体都额外约束到 root，你人为造出了星形**，代价从 $O(n)$ 掉到稠密。
- **载具悬挂**：4 个轮 + 车身 = 小树 + 4 个接触 ⇒ $O(nk)$ 主导，`k`=4，很便宜。
- **碎石 / 布料自碰撞**：$k$ 与 $n$ 同量级 ⇒ 结构救不了，只能上迭代 / 空间划分 / 休眠。
- **物理资产的规格**：[[Simulation Readiness]] 里 J1"单根、无环"就是"落在 $O(n)$ 那一格"。
- **一个可查的症状**：ragdoll 在接触很少时也很慢 ⇒ 先查约束图，别先查接触。

## Personal Knowledge

Current Level: **Normal**

- **Easy**：约束 = "必须成立的关系"；乘子 = 约束力的大小；PBD 是迭代投影。
- **Normal**：两种表述的取舍（漂移 vs 扩展性）；**成本由图的形状决定**；关节 $O(n)$ 与接触 $O(nk)$ 是两种贵；四条路线的分界；漂移 ≠ 不收敛。
- **Hard**：辅助约束的 anticipation（$\hat M^{-1}$ 按列算而不形成）；LCP 与树消元组合后的收敛性；大质量比下 Delassus 矩阵的条件数。

## Learning Gap

1. **没有亲手实现过任何一种约束求解器。** 哪怕是 20 行的 PBD 距离约束 + 一个球，也比读十篇强（**这条从 [[Contact Dynamics]] 建页起就挂着，一直没做**）。
2. **没量过"关节数 vs 接触数"的拐点**：自己的场景里，接触加到多少时 PBD 开始抖 / 直接法开始慢。
3. **缺一次"漂移 vs 不收敛"的对照实验**：同一 ragdoll，一组加稳定化、一组加迭代，看哪个先坏。
4. **本页的"降维"一侧只有二手材料**：Featherstone 1983/1987 原文未入库，articulated-body inertia 的推导在本库里仍是黑箱。

## Next Step

**一个 40 分钟的实验，只需要引擎和一个 ragdoll：**

1. 一条 10 节的链条，关节树，一个接触（地面），跑起来；
2. 把"每一节都额外约束到 root"打开（人为造星形），看帧时间怎么变；
3. 再把地面接触从 1 个加到 20 个（铺 20 个球），看帧时间怎么变；
4. 两条曲线画在同一张图上：**一条随 $n$ 线性，一条随 $k$ 乘积。** 你会亲眼看到本页第 ③ 条。

**做完这一步，"约束求解"从一堆算法名，变成一张你自己的成本地图。**
