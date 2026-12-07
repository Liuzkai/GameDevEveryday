---
type: paper
title: "Iterative Dynamics with Temporal Coherence"
authors: ["Erin Catto"]
year: 2005
published: "2005-06-05（GDC 2005）"
venue: "Game Developers Conference 2005；Crystal Dynamics 技术文章，24 页"
url: "https://box2d.org/files/ErinCatto_IterativeDynamics_GDC2005.pdf"
code: ""
project_page: ""
category: ["Physics", "Rigid Body Dynamics", "Constraint Solving", "Contact", "Game Engine Architecture"]
importance: A
historical_importance: 5
game_relevance: 5
production_readiness: "Industry Adopted（PGS + 盒式摩擦 + Baumgarte + warm start 是 2006 年后几乎全部实时引擎的默认解算形态）"
user_level: Normal
status: unread
aliases: [Catto 2005, Iterative Dynamics, 顺序冲量, sequential impulses, temporal coherence, 时间相干, 接触缓存]
tags: [physics, rigid-body, constraint-solver, pgs, warm-start, baumgarte, contact-caching, gdc-2005]
---

# Catto 2005 — 精度是可以分期付款的

## TL;DR

**这篇论文做了三件事，其中只有第三件是新的。**

前两件是把物理改坏：**摩擦上界取常数 $\mu m_c g$，与法向力解耦**（作者自己承认"箱子堆叠的摩擦不真实：下层和上层一样容易滑"）；**丢掉惯性力矩 $\omega\times I\omega$**（于是守恒的是角速度，不是角动量）。第三件是这篇真正的贡献，也是它被引用了二十年的原因：

> **约束不需要在这一帧解完。** 迭代法的初始值 $\lambda^0$ 可以取上一帧的解——只要问题在帧间变化不大，**收敛的钱就能摊到几帧里去付**。

代价立刻出现，而且非常干净：**求解器从"函数"变成了"有状态的系统"**。同一个 1% 质量比的堆叠，缓存关掉时顶箱**陷进**底箱，缓存打开时顶箱**滑落**——不是精度高低，是**两种不同的失败**（图 5 / 图 7）。**你选的不是迭代次数，是这台机器记得多少历史。**

## Problem

### 一、游戏要的不是"解对"，是"别抖、别爆内存"

作者把权衡写在了第二页，而且写得比大多数论文都诚实：

> *As long as the motion is visually plausible, the physics programmer is free to modify the equations of motion and to approximate the contact geometry. Furthermore, the chosen model does not need to be solved to high precision. As long as stability is maintained, numerical accuracy has secondary importance.*

这段话把三件事同时降级了：**方程可以改、几何可以近似、解可以不精确**。剩下的唯一硬指标是**稳定性**，第二硬的是**内存**（*the memory specifications of the current generation of consoles*）。

于是"精确 LCP"这条路线在游戏里先天不合身——不是因为它错，是因为它**只卖精度**。

### 二、Baraff 那一族的代价，卡在"一次算完"

[[Baraff 1994 — Fast Contact Force Computation for Nonpenetrating Rigid Bodies|Baraff 1994]] 的枢轴法能给出精确解，[[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] 能把等式链压到 $O(n)$，但两者的前提都是**这一帧内把答案定下来**：分解、消元、枢轴，任何一步都要求你把整个系统握在手里。

本文在第二节直接点名要绕开的东西：

> *We wish to avoid the NP-hard problems faced by Baraff [2].*

**"避免 NP-hard"在工程上的意思不是"找到更快的精确算法"，是"换一个不要求精确的问题"。**

## Historical Context

2005 年这个位置上，前后左右的牌是这样摆的：

| 年 | 工作 | 它把答案定在什么时候 |
|---|---|---|
| 1994 | Baraff 枢轴法 | 一次算完（精确，$O(k^3)$） |
| 1997 | Anitescu–Potra 松弛 | 一次算完（凸化，允许穿透） |
| 1996 | Stewart–Trinkle 时间步进 | 一次算完（LCP 的完整形式） |
| 2001 | Jakobsen Verlet + 位置修正 | **每步投影**（不算力） |
| 2003 | Guendelman 非凸堆叠 | 先积分再看重叠、补冲量 |
| 2004 | Smith / ODE（GPG4 章 + 开源实现） | **速度级 + 近似摩擦** |
| **2005** | **本文** | **每帧迭代几次，剩下的留给下一帧** |

本文对自己的定位很准确，两句话都说到了点上：

> *Our model has more in common with Anitescu [1] because it is a time-stepping scheme. The formulation follows Smith [13]; it is velocity based and uses an approximate friction model.*

**换句话说：速度级 + 近似摩擦这套形式是 Smith/ODE 先做的，本文的增量是"稀疏存储 + 接触缓存"这两件工程事，以及一套把 Baumgarte 的稳定域算出来的分析。** 本库此前把引擎侧的默认（PGS + 盒式锥 + ERP）笼统记作"2000s PhysX/Bullet/ODE"，缺的正是这一篇——**它不是发明者，它是把配方写成可复现文字的那一篇**。

## Previous Work

作者只花一页半，但把两条相邻路线各自归了位：

- **Guendelman 2003**：先试走一步，量重叠，再在原构型上依次补冲量直到分离——**"位置先走、冲量后补"**。
- **Jakobsen 2001**：粒子 + 距离约束，每步让粒子自由下落，然后依次把每对粒子拉回目标距离——**"位置投影、循环几遍"**。

两者都不解力，都靠迭代。本文与它们的区别是**留在刚体 + 约束力的语言里**，于是白拿四样东西（原文列表）：

> 穿透能被处理（更稳）；关节类型（旋转/滑动）直接建模；**关节反力可用于游戏逻辑**（可断关节、触发器）；刚体让美术好摆；**关节与接触走同一套代码**。

**最后一条是这篇能赢的真正原因**：不是更快，是**少写一套代码**。

## Core Idea

### ① 一个式子，把"等式"和"不等式"合并成"界"

所有约束（距离、旋转关节、接触、关节限位）写成同一个位置函数 $C_k=0$，求导得速度约束

$$\dot C=JV,\qquad J\in\mathbb R^{s\times 6n}$$

约束力必须与 $V$ 正交（不做功），于是

$$F_c=J^{\mathsf T}\lambda$$

**关键的一步不是这个式子，是接下来这句话**：给每个 $\lambda_i$ 一对上下界，

$$\lambda_i^-\le\lambda_i\le\lambda_i^+$$

- 等式约束：$(\lambda^-,\lambda^+)=(-\infty,\infty)$；
- 接触：$(0,\infty)$——**只能推、不能拉**；
- 限位 / 带扭矩上限的电机：任意有限区间。

原文的理由是工程性的：*This approach eliminates a lot of bookkeeping*。**"等式 vs 不等式"这个在 LCP 文献里要分两套代码的分岔，在这里退化成一个数据字段。** 这是全篇最漂亮的一次"用表示消掉一个子问题"。

### ② 半隐式欧拉 + 消元 ⇒ 一个 $s\times s$ 的系统（但永不形成它）

$$M(V^2-V^1)=\Delta t\,(J^{\mathsf T}\lambda+F^{\rm ext})$$

把 $V^2$ 用 $\lambda$ 表示，再代回 $JV^2=\zeta$，得到

$$JB\lambda=\eta,\qquad B=M^{-1}J^{\mathsf T},\qquad \eta=\frac{1}{\Delta t}\zeta-J\left(\frac{1}{\Delta t}V^1+M^{-1}F^{\rm ext}\right)$$

**注意它故意不写成 $A\lambda=\eta$（$A=JM^{-1}J^{\mathsf T}$）。** 写成 $JB$ 是为了下一步：$B$ 与 $J^{\mathsf T}$ 同稀疏模式，所以**永远不需要形成 $s\times s$ 的矩阵**，只需要 $J$ 的稀疏存储加一次"矩阵-向量"式的增量更新。

### ③ 稀疏存储：$s\times 12$ 与 $s\times 2$ 就够了

只支持**成对约束**（pairwise）——作者明说这是为了性能与内存：

$$J_{sp}\in\mathbb R^{s\times 12}\quad(\text{每条约束最多两个刚体，各 6 个分量}),\qquad J_{map}\in\mathbb R^{s\times 2}\quad(\text{两个刚体的下标})$$

于是 $JV$ 与 $J^{\mathsf T}\lambda$ 都是 $O(s+n)$（算法 1、2），而且**全是 6-向量的点积与累加**，可以直接吃 SIMD。

> **这一条是"少做一件事"的典型**：不支持齿轮、不支持三体耦合，换来的是**存储从 $O(sn)$ 掉到 $O(s)$**。作者对此的辩护只有一句——*these situations are uncommon*。**它是对的，但它是个交易，不是个事实。**

### ④ PGS：每约束 $O(1)$，拓扑完全不出现在成本里

不形成 $JB$，只维护一个长度为 $6n$ 的向量 $\mathbf a=B\lambda$ 和一个长度为 $s$ 的对角 $d_i=(JB)_{ii}$。每次迭代：

$$\Delta\lambda_i=\frac{\eta_i-J_{sp}(i,1)\cdot \mathbf a(b_1)-J_{sp}(i,2)\cdot \mathbf a(b_2)}{d_i},\qquad \lambda_i\leftarrow\mathrm{clamp}(\lambda_i+\Delta\lambda_i,\ \lambda^-_i,\ \lambda^+_i)$$

然后**只用实际增量**去更新 $\mathbf a$ 的两个块。

**这就是全篇的算法核心，一共八行。** 两点值得停下来看：

1. **投影只是 clamp**。原文原话：*Bounds are handled by simple clamping, which is surprisingly effective.* 盒约束的投影是**逐坐标可分**的，所以 O(1)——换成摩擦锥（SOC）就没有这个性质了，这是"盒式锥"在游戏里赢掉的数学原因。
2. **每条约束只碰两个刚体**，所以每次迭代 $O(1)$，总 $O(s)$，**与约束图的形状无关**。

### ⑤ 时间相干：把收敛摊到帧间

这是标题里的那个词，也是唯一真正新的东西。

PGS 的收敛可能很慢（*The convergence rate can be slow, depending on the eigenvalues of $JB$*）。但**约束力 $\lambda$ 是连续的**：一个静止的箱子，四个支撑点的 $\lambda$ 每帧几乎不变。于是把上一帧的 $\lambda$ 当这一帧的初值：

- 命中缓存 ⇒ $\lambda^0=\lambda^{\rm cache}$；
- 未命中 ⇒ $\lambda^0=0$。

缓存按**接触点标识符**查：碰撞图元两两之间存一张表，每个接触点存 $(\text{id},\lambda)$。标识符的三种候选与取舍：

| 方案 | 问题 |
|---|---|
| 全局坐标 | 需要容差；**会别名**（把邻居的 $\lambda$ 借过来） |
| 局部坐标 | 同上 |
| **入射边编号**（本文选择） | 由裁剪过程天然产生，**不会别名** |

图 4 就是这件事：两个盒子做面裁剪，每个输出顶点的标识符 = **生成它的两条边的编号**。**几何生成了自己的主键**——不需要容差、不需要空间哈希。

## Technical Approach

### 接触：法向 + 两个切向，三条约束

法向：$C_n=(x_2+r_2-x_1-r_1)\cdot n_1$（重叠时**为负**），忽略穿透的二阶项后

$$J_n=\begin{pmatrix}-n^{\mathsf T} & -(r_1\times n)^{\mathsf T} & n^{\mathsf T} & (r_2\times n)^{\mathsf T}\end{pmatrix},\qquad 0\le\lambda_n<\infty$$

![[Research/Files/Pictures/Catto 2005 — 图2 法向约束的定义.png]]
**读图**：法向约束的全部几何——两个刚体的原点 $x_1,x_2$、原点指向接触点的 $r_1,r_2$、从体 1 指向体 2 的法向 $n_1$。**注意 $r$ 是"原点到接触点"，$n$ 只取一个体的**——因为穿透被假设很小，$\dot C_n$ 里那一项 $(x_2+r_2-x_1-r_1)\cdot(\omega_1\times n_1)$ 被丢掉了，于是 $n$ 属于谁不再重要。**这一个"忽略"直接决定了 Jacobian 只有一行 12 个分量。**（图 2，Catto 2005）

**穿透的补法（Baumgarte）**：不修正位置，而是把速度目标改成

$$J_nV=-\beta C_n\ \Longrightarrow\ \dot C_n+\beta C_n=0\ \Longrightarrow\ C_n(t)=C_n(0)e^{-\beta t}$$

离散化之后是一串等比数列：

$$C(k\Delta t)=(1-\Delta t\beta)^kC(0)$$

**收敛条件 $0<\beta<2/\Delta t$；平滑衰减要求 $\beta\le 1/\Delta t$。** 这个分析只用一个"质心被钉在 $p$ 点上"的玩具模型（$J=I_{3\times3}$，无惯量、无外力），所以它是**上界**不是**取值**——作者紧接着写：*In practice, smaller values may be necessary for stability.*

**摩擦：把库仑拆成两条独立的切向约束，上界取常数**

$$-\mu m_c g\le\lambda_{u_1}\le\mu m_c g,\qquad -\mu m_c g\le\lambda_{u_2}\le\mu m_c g$$

$m_c$ = **每个接触点分到的质量**（"通常把刚体质量在当前接触点之间均分"）。

> **这是全篇最大的一次"改物理"，而且它自己写了下来**：*In Coulomb's friction law, the static and dynamic friction forces have a magnitude that is bounded by the normal force magnitude. This creates an awkward coupling between the constraint multipliers. Using this relationship would complicate our solver and decrease robustness.*
>
> 后果他也写了：*box stacking friction is unrealistic because lower boxes slide just as easily as upper boxes. The normal force does not affect the strength of the friction.*

**把摩擦上界从 $\mu\lambda_n$ 换成常数 $\mu m_c g$，等于把"摩擦 ∝ 正压力"这条定律删了。** 换到的是：两条切向约束与法向完全解耦，**可以各自 clamp，不需要锥**。

### 结果：只有两组，而且都不是时间

**箱子堆叠**（表 1 的参数全部是"游戏单位"，不是 SI）：

| 参数 | 值 | 约合 |
|---|---|---|
| density | 0.0000275 | — |
| dimensions | 200 × 200 × 100 | ≈ 70 × 70 × 30 cm |
| gravity | 3 | 9.8 m/s² |
| $\beta$ | 0.1 | — |
| $\mu$ | 0.2 | — |
| time step | 0.5 | 60 fps |
| **PGS iterations** | **10** | — |
| initial separation | 10 | — |

- **无缓存**：三个箱子（初始间隔 10 单位）滑落、倒塌（图 5）。
- **有缓存**：**十个箱子**稳定，起初晃几下，几秒内静止；**没有用 body sleeping，也没有用 damping**（图 6）。

![[Research/Files/Pictures/Catto 2005 — 图5 无缓存三箱倒塌.png]]
**读图**：左帧是三箱刚堆起来、已经错位；右帧是同一场景散架。**注意它连"稳"都没做到——这只是一次 10 次迭代的正常表现，不是参数调坏的极端案例。**（图 5，Catto 2005）

![[Research/Files/Pictures/Catto 2005 — 图6 有缓存十箱稳定.png]]
**读图**：十箱、同样 10 次迭代、只多了一件事——**每帧把上一帧的 $\lambda$ 当初值**。箱体之间那些微小的错位是"晃了几下之后收敛"留下的痕迹，与"没有休眠"这条自述一致。**从 3 箱倒到 10 箱稳，中间没有换算法，只换了一个初始值。**（图 6，Catto 2005）

**质量比**：两箱堆叠，逐步降低底箱密度。

- 密度比降到 **3%** 还稳；
- **1%**：有缓存 ⇒ 顶箱**滑落**；无缓存 ⇒ 顶箱**陷进**底箱（图 7）。

![[Research/Files/Pictures/Catto 2005 — 图7 质量比1%顶箱陷入.png]]
**读图**：顶箱的下缘已经穿进底箱内部——**这是无缓存那一侧的症状**。同一组数字、同一份代码，打开缓存会变成"滑走"。**两种不同的错，来自同一个"迭代没解够"，只是它把钱欠在了不同的地方。**（图 7，Catto 2005）

由此得到的设计原则，一句话：

> *heavy objects can support light objects, but not vice-versa.*

**"重的能撑住轻的，轻的撑不住重的"——这不是 bug 报告，这是一条可以直接写进美术规范的话。** 与他自己在第 2 页说的"质量比通常要在一个数量级以内"是同一件事的两次表述。

## Key Contribution

1. **把不等式约束降级成一个数据字段**（$\lambda$ 的上下界），于是等式/不等式共用一套代码。
2. **$s\times12 + s\times2$ 的稀疏存储**：$J$ 不形成、$JB$ 不形成，每次迭代 $O(1)$/约束。
3. **接触缓存（warm start）**：用上一帧的 $\lambda$ 当初值，把收敛成本摊到多帧——**temporal coherence 这个名字的全部内容**。
4. **接触标识符 = 入射边编号**：几何在裁剪时自己生成主键，避免别名。
5. **Baumgarte 的稳定域**：$0<\beta<2/\Delta t$（平滑要求 $\beta\le1/\Delta t$），并明确它是上界。

## Why It Works

### 为什么每迭代是 $O(1)$

因为 $\mathbf a=B\lambda$ 是**增量维护**的：$\lambda_i$ 变了 $\Delta$，只需要把 $\Delta\cdot B_{sp}(\cdot,i)$ 加到两个 6-向量上。**没有任何全局量需要重算**——这就是"不形成矩阵"在算法层的具体含义。

### 为什么拓扑不出现在成本里（而出现在收敛里）

[[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] 把成本压在约束图的形状上：树 ⇒ 完美消元 ⇒ $O(n)$；星形 ⇒ 稠密 ⇒ $O(n^3)$。Catto 这里**图的形状完全不影响每次迭代的价钱**，它只影响 $JB$ 的**谱**，也就是**要迭代多少次才够**。

> **同一张图，两种用法**：Baraff 用它换**一次算对的复杂度**；Catto 把它降级成**一个收敛速度的系数**。换来的自由度是"可以不算对"。

### 为什么 warm start 这么有效

因为 $\lambda$ 有物理含义且**帧间连续**：静止箱子的支撑力就是重力分摊，几乎不变。迭代法对初值敏感，而这里是**有史以来最好的初值**——上一帧的答案。

**反过来说：只有当"问题在帧间变化小"时，这个技巧才成立。** 高速撞击、瞬时断裂、传送——这些"历史断裂"的时刻，缓存给的是**错的初值**，而系统没有任何机制知道这件事。

### 为什么 clamp 就够了

盒约束的投影逐坐标可分：$\mathrm{proj}_{[\lambda^-,\lambda^+]}(x)$ 只依赖 $x$ 自己。**换成摩擦锥，投影就要解一个小锥问题，$O(1)$ 立刻消失**——这是"盒式摩擦"在实时引擎里赢掉的数学原因，不是物理原因。

## Limitations

1. **全文没有一个耗时数字。** 没有 ms、没有 fps、没有与 Baraff / ODE 的对照，唯一的"结果"是两组截图与一个 3% 的质量比阈值。**这是一篇工程文章而不是实验论文**——它的可信度来自"这东西后来真的跑遍了所有引擎"，不来自它自己的测量。（与本库 11-30 记的 Schroeder 1992 同病。）
2. **摩擦与法向解耦。** 上界是常数 $\mu m_c g$，作者自陈"堆叠摩擦不真实"。
3. **丢掉惯性力矩 $\omega\times I\omega$。** 后果他写得很清楚：*angular velocity—instead of angular momentum—is conserved*。对自由旋转的物体，这意味着能量不守恒；对高速自转（陀螺、飞轮）是硬伤。
4. **只支持成对约束。** 齿轮、三体耦合、以及任何"一条约束连三个刚体"的东西都写不进去。理由只有一句 *these situations are uncommon*。
5. **$JB$ 只是半正定，收敛保证不成立。** Cottle 的收敛条件是正定；冗余约束（"六条腿的桌子"、四腿支撑的箱子）让 $\lambda$ **不唯一**，原文承认 *an infinite number of force combinations is possible*。**于是解出来的是哪一个，取决于迭代顺序与初值**——这一条与 [[Contact Dynamics]] 第七节"求解器是模型的一部分"是同一件事。
6. **$\beta$ 的稳定域分析是玩具模型。** 一维、无惯量、无外力；作者自己标了 *simplified analysis*。
7. **求解器有状态。** warm start 让结果依赖历史；要可复现，必须固定迭代顺序 + 固定缓存策略 + 固定时间步（原文：*precise repeatability requires a fixed time step*）。

## Game Development Relevance

- **这是"引擎默认解算器"的说明书。** 今天你打开任何实时引擎的物理设置，看到的 `iteration count` / `Baumgarte` / `warm starting` / `sleep threshold` 这一排滑块，每一个都能在这 24 页里找到出处或直接对应物。
- **滑块的经济学**：10 次迭代 + 缓存 ⇒ 3 箱倒、10 箱稳。**"加迭代"与"开缓存"在预算表上是同一栏，但它们买的不是同一件东西**——前者买这一帧的解，后者买帧间的记忆。
- **质量比是一条内容规范**：1:100 就开始出问题，1:33（3%）是边界。**"重的撑轻的可以，轻的撑重的会炸"** 可以直接写进关卡与道具的物理规格。
- **"盒式摩擦"是引擎里那半个库仑**：没有锥、没有 $\mu\lambda_n$ 耦合。所以**斜坡上能停住、堆叠里会打滑**这两种现象可以同时为真，不矛盾。
- **接触标识符是"几何自己生成主键"的一个范式**：任何需要在帧间匹配"同一个接触点"的系统（缓存、音效、粒子、贴花）都可以照这个思路——**用拓扑来源当 id，不要用坐标当 id**。

## Unreal Engine Relevance

- **Chaos 的迭代式接触求解**与本文同族：`Solver Iterations`、`Max Push Out`（Baumgarte 的工程名）、`Sleep Threshold` 这三项分别对应本文的迭代数、$\beta$、休眠；**而"接触缓存"在引擎里通常不是一个独立开关，而是求解器内部的默认行为**——这正是 warm start 的处境：**它太有效，以至于没人再把它当选项。**（本库未在源码层核实 Chaos 的对应实现，属结构类比。）
- **Substepping 与本文是互补而非替代**：子步让"每帧只迭代几次"更安全（每步的 $\Delta t$ 更小、$\beta\Delta t$ 更小），但**缓存策略仍然要在子步之间决定"传什么"**——见 [[Substepping]]。
- **"休眠"是缓存的下一个退化态**：本文明确说十箱那段**没有用 sleeping**；工程上加 sleeping 等于把"历史很重要"这条推到极端——**一旦睡着，历史就是你唯一的解**。

## Technology Evolution

```text
1989/94  Baraff              精确 LCP / 枢轴法：一次算完，$O(k^3)$
1996     Stewart–Trinkle     时间步进 + LCP 的完整形式
1997     Anitescu–Potra      松弛成凸：允许穿透，换凸性
2001     Jakobsen            Verlet + 位置修正（不算力）
2003     Guendelman         先积分、再补冲量
2004     Smith / ODE         速度级 + 近似摩擦（本文的直接形式来源）
2005  ★  Catto               ① 界 = 数据字段（等式/不等式合一）
                             ② $J_{sp}(s\times12)+J_{map}(s\times2)$，每迭代 $O(1)$
                             ③ warm start：**收敛摊到帧间**（temporal coherence）
                             ④ 接触 id = 入射边编号
                             ⑤ Baumgarte 稳定域 $0<\beta<2/\Delta t$
2006+    Box2D / Bullet / PhysX   这一套成为实时引擎的默认形态
2007     Müller PBD          另一个方向：不解力，直接投影位置
2016     XPBD               给"软"补上物理单位
2019     Macklin TGS         小步进 + 每步少迭代：把条件数问题转成步数问题
2026     Beker 教程          把"欠账"写成一张可查的转写地图
```

**读法**：这条线不是"越来越快"，是**"把'什么时候必须算对'往后推"**——1994 一次算对；2005 允许这一帧不算对（下一帧接着算）；2019 把"这一帧"再切成 30 份（[[Substepping]]）。**每一次后推都换到稳定性，都欠下复现性。**

## Relationships

### Based On

- **Smith / ODE 2004** — 速度级 + 近似摩擦的形式来源（本文第 2 节自陈）。
- **Anitescu–Potra 1997** — 时间步进 LCP 的松弛化路线（本文承认"更像这一支"）。
- **Baumgarte 1972** — 约束稳定化的原始出处（本文的 $\beta$）。
- **Golub & Van Loan** — PGS 作为矩阵分裂迭代的理论依据。

### Extends

- [[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] 的"约束图"视角：**Baraff 用图换复杂度，本文把图降级成收敛系数**。两者对"成本从哪来"的回答正好互补。
- [[Contact Dynamics]] 的"两族算法"：本文是**"无线性求解"那一族的原始说明书**，把"每步成本极低、精度靠迭代"这句话落到了代码级。

### Related

- [[Constraint Solving]] — 五条路线里的第四条；"精度可以分期"是它相对直接法的唯一优势。
- [[Contact Caching]] — **本文的 warm start 只是三层缓存里最难验证的那一层**。Baraff 1990 缓存的几何证书能 $O(n)$ 验伪；本文缓存的 $\lambda$ 验证 = 重解 ⇒ **它错的方式是静默的**。**"temporal coherence" 这个词两篇都用，风险结构不同。**
- [[Position Based Dynamics]] — **最容易混的一对**：PBD 投影**位置**（无 $\lambda$ 的物理单位），本文投影**乘子**（$\lambda$ 就是力）。**两者都用 Gauss-Seidel 循环，但欠的账不同：PBD 欠"软"，本文欠"摩擦"与"角动量"。**
- [[Substepping]] — 同一笔账的另一个付法：减 $\Delta t$ 而不是摊帧。
- [[Simulation Readiness]] — 本文的质量比阈值（3%）正是"资产规格"里最容易被忽略的一条。
- [[Budget Units]] — "迭代次数"与"缓存命中率"是两种不同的计价对象。

### Contrasts

- **与 Baraff 1994 的对照**：精确 / 一次算完 / $O(k^3)$ ↔ 近似 / 分期 / 每迭代 $O(1)$。**两条路都能跑，差的是"允不允许这一帧不算对"。**
- **与 PBD 的对照**：同样是"每步迭代几次"，一个是**力在约束空间**、一个是**位置在几何空间**；一个有 $\lambda$（可读接触力、可断关节），一个只有 $\Delta p$。

### Followed By

- 2006 年之后几乎所有实时引擎的接触求解器（PGS + box friction + warm start + Baumgarte）。
- [[Macklin 2019 — Small Steps in Physics Simulation|Small Steps 2019]] — 把"分期"推到子步级。
- [[2026-12-04-Jauhri — SimSure Behavior Guarantees for Interactive 3D Assets|SimSure 2026]] — 反向的一篇：不问怎么解，问喂进去的质量与碰撞体对不对。

## Personal Knowledge State

Current Level: **Normal**

- **Easy**：迭代求解器不需要形成矩阵；Gauss-Seidel 是逐行修正。
- **Normal**：界（$\lambda^\pm$）如何把等式与不等式合成一套代码；$J_{sp}+J_{map}$ 为什么让每迭代 $O(1)$；warm start 为什么有效、以及它让求解器变成有状态；$0<\beta<2/\Delta t$ 的来历。
- **Hard**：$JB$ 的谱如何决定 PGS 的收敛因子（以及为什么冗余约束让 $\lambda$ 不唯一却仍可"看起来对"）；盒式锥相对真锥的误差量级；质量比 → 条件数的定量关系。

## Learning Value

**这一篇的价值不在"又学了一个求解器"，在于它是本库目前最干净的一个样本：同一个问题，可以把"必须算对"这个要求本身当成一个可交易的变量。**

三条可以立刻搬走的判据：

1. **识别"少做一件事"**：Catto 赢不在做得更好，在于**删掉了摩擦与法向的耦合**、删掉了惯性力矩、删掉了成对以外的约束。**问"它少做了什么"，比问"它做得多好"更快看到真相。**
2. **精度可以分期，但历史会进模型**：一旦允许跨帧摊销，**结果就不再是当前状态的函数，而是整条轨迹的函数**。所以"可复现"从默认属性变成了需要额外购买的东西。
3. **两种失败模式的差别，比"精度高低"更重要**：1% 质量比下，缓存开 ⇒ 滑走，关 ⇒ 陷入。**如果你的验收只看"有没有穿模"，你会得到完全相反的结论。**

## Visualization

![[Research/Files/Pictures/Catto 2005 — 图4 多边形裁剪与接触点标识.png]]
**读图**：左半是两次裁剪——参考面（下面的方盒）与入射面（上面的斜盒），四边各有编号；右半是裁剪结果，每个顶点的标签是**生成它的两条边的编号**（$p_{(1,4)(2,1)}$ 这种）。**这张图解释的不是几何，是主键**：接触点在下一帧会移动、会消失、会重新生成，只有"它是哪两条边相交来的"这件事**不随位置变**。warm start 能成立，靠的就是这个不变量的存在。（图 4，Catto 2005）

> **视觉材料政策自查**：① MD 能表达吗——机制部分能，但"每迭代 $O(1)$ 的增量维护"与"精度分期"的时间结构不适合再画；② 论文有现成图吗——有，5 张已全部提取；③ 真的在画复杂图吗——不构成。**故本页不做 HTML。**

## Notes

- **原文未使用 "sequential impulse" 这个词**：它自称 *an iterative constraint solver*，用的是 PGS。这个名号是后来在引擎圈流传开的，本文是它事实上的出处。
- **参数表里的数字全部是"游戏单位"**：$\Delta t=0.5$、$g=3$、尺寸 $200\times200\times100$、密度 0.0000275。作者自己换算成"约 70×70×30 cm / 110 kg / 9.8 m/s² / 60 fps"。**读这张表时别把 $\beta=0.1$ 当成 SI 量纲下的数**——$\beta\Delta t=0.05$，离稳定上界 2 还远，这正是"实际要比起上界小得多"的例证。
- **距离约束写法**用了 $C_{dist}=\frac12[(p_2-p_1)^2-L^2]$：**平方 + ½ 是为了让 Jacobian 里不出现 $1/|d|$**（求导后只剩 $d$ 本身）。这类"为了导数好看而选的形式"，与本库 12-01 记的"除以差 vs 除以和"是同一类设计动作。
- **方程计数**：$6n+s$ 个方程、$12n+s$ 个未知量（$\dot V$、$V$、$\lambda$）——原文专门点了一句，说明它清楚这是一次"消元"而不是"求解"。
- **一处与本库不一致（2026-12-06 记）**：[[Contact Dynamics]] 的时间线把 Anitescu–Potra 记作 **1995**，而本文参考文献 [1] 写的是 *Nonlinear Dynamics, 14:231–247, **1997***。本页按一手文献取 **1997**；Contact Dynamics 那一行已就地加 `※年份待核`（可能是 1995 年技术报告与 1997 年期刊版的差别），**未直接改写**。
- **2026-12-06 入库**：PDF 来自作者站点（`box2d.org`，一次 200，170,976 B / 24 页）；图 2 与图 4 为矢量区 5× 裁剪，图 5/6/7 为嵌入位图直接提取。
