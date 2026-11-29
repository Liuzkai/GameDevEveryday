---
type: concept
user_level: Normal
aliases: ["Substepping", "Substep", "子步", "小步长", "Small Steps", "多子步", "Subdivision", "解算子步"]
prerequisites: ["时间积分（显式 / 隐式）", "截断误差与稳定性", "Position Based Dynamics"]
first_introduced: "2019（Macklin 等, SCA；作为术语此前已零散存在于刚体与流体社区）"
---

# Substepping

## Definition

**把一个视觉帧切成 $n$ 个子步，每步只做一次（或极少数次）求解迭代。**

$$\Delta t_s=\frac{\Delta t_f}{n}$$

它不是"更快的迭代"，也不是"更高的帧率"——它的定义特征是**换了一条离散方程**：

| | 迭代（iteration） | 子步（substep） |
|---|---|---|
| 在动什么 | 同一条离散方程上的残差 | **离散方程本身** |
| 时间步 | $\Delta t$ 不变 | $\Delta t_s=\Delta t_f/n$ |
| 状态推进 | 不推进 | **推进 $n$ 次**（每次都写回速度） |
| 碰撞检测 | 每帧一次 | 每帧一次（摊销，否则不划算） |

**一句话分界**：迭代把解推向"这一步的答案"，子步把"这一步的答案"本身改对。

## Core Principle

### 误差有两个来源，只有一个旋钮管得着

求解一个时间步时，误差是两项之和：

$$\text{总误差}\ \approx\ \underbrace{e_{\rm res}}_{\text{残差：没解完}}+\underbrace{e_{\rm trunc}}_{\text{截断：方程本身不准}}$$

- **$e_{\rm res}$** 随迭代数单调下降（PGS 是收敛的），**可以被迭代消灭**；
- **$e_{\rm trunc}$** 由离散格式决定，**迭代再多也只是更忠实地收敛到这个带误差的解**。

在二阶动力学里，位置误差的截断项来自预测步：

$$\tilde x=x+\Delta t\,v+\Delta t^2M^{-1}f_{\rm ext}(x)\quad\Longrightarrow\quad e_{\rm trunc}^{\rm pos}\propto\Delta t^2$$

**步长减半 ⇒ 位置截断误差降到 1/4。** 这是 Small Steps 全部收益的算式来源。

⚠️ **但速度项只 $\propto\Delta t$**（同一篇的 Limitations 明写）。所以**阻尼/粘性主导的系统拿不到这个二次收益**——这是子步这条路最硬的一条适用边界。

### 成本结构：为什么它通常是"免费"的

$$\text{每帧成本}=\underbrace{n_{\rm sub}}_{\text{子步}}\times\Big(\underbrace{T_{\rm int}}_{\text{积分}}+\underbrace{n_{\rm iter}\cdot T_{\rm scan}}_{\text{约束扫描}}\Big)+\underbrace{T_{\rm CD}}_{\text{碰撞检测（每帧一次）}}$$

关键在最后一项**在循环之外**。同等工作量（$n_{\rm sub}\times n_{\rm iter}$ 相同）下，子步只多花 $n_{\rm sub}\cdot T_{\rm int}$，而少花"每次迭代都要更新乘子/检查收敛"的那部分。实测（[[Macklin 2019 — Small Steps in Physics Simulation]]）：

| 场景 | 大步多迭代 | 多子步单迭代 | 差价 |
|---|---|---|---|
| 布料（30 次扫描） | 12.4 ms | 13.5 ms | **+8.9%** |
| 悬垂布（40 次扫描） | 1.8 ms | 2.4 ms | +33% |
| 悬臂梁 FEM（100 次扫描） | 4 ms | 6 ms | +50% |
| 刚体链（100 次扫描） | 4 ms | 6 ms | +50% |

**买到的不是"更准一点点"，是刚度差一个量级**（一维链：误差 322 m → 3.2 m）。

### 单独上子步会坏三件事，必须配套

子步不是"把 $\Delta t$ 改小"这么简单，它会**移走积分器自带的数值阻尼**，并放大三个原本被大步长掩盖的问题：

| 症状 | 原因 | 配套做法 |
|---|---|---|
| **抖个不停** | 数值耗散随 $\Delta t$ 一起变小 | **显式加阻尼**：$\gamma=\tilde\alpha\tilde\beta/\Delta t_s$ 写进约束 |
| **穿透后弹开** | 同样的初始穿透 $d_0$ 换来越大的分离速度 $v_{\rm sep}=d_0/\Delta t_s$ | **钳住去穿透速度**：$C_n+\max(d_0-v_{\max}\Delta t_s,0)\ge0$ |
| **算不动** | 每子步都做碰撞检测 ⇒ $n$ 倍开销 | **每帧只检测一次**，接触集合跨子步复用 + margin 兜底 |

**这三条是"论文"与"产品默认值"的分界线。** 任何声称"我们上了子步所以更硬"的实现，先问它这三条做了没有。

### 什么时候它救不了你

1. **速度相关项主导**（高粘度、强空气阻力、阻尼材料）：截断误差只 $\propto\Delta t$，收益打折；需要在速度项上另做一次准确的隐式求解。
2. **单精度吃满**：$\Delta t_s^2$ 项加到很大的坐标上会"加了等于没加"。高子步数下可能要 double。
3. **你其实缺的是"精确不可伸长"**：子步给的是"在当前预算下尽量硬"，不是"硬约束"。真正的不可伸长（应变限制 / 长程附着）是另一类方法。
4. **碰撞体缺失**：子步能减少漏碰撞，但补不了不存在的碰撞体。**先分清是求解器账还是几何账。**

## Prerequisites

- **时间积分**：显式 / 半隐式 / 隐式的稳定性条件（CFL、无条件稳定）——子步的收益全部来自离散误差的阶数，不理解阶数就理解不了为什么是 $\Delta t^2$ 而不是 $\Delta t$。
- **截断误差 vs 残差**：这是本页的核心分界，见上。
- [[Position Based Dynamics]]：局部投影求解器是子步最常见的宿主（每步一次迭代才便宜）。

## Historical Evolution

```text
1998  Baraff-Witkin        Large Steps        反方向：把成本从步数搬到每步（全局隐式）
2006  PBD                  局部投影           每步扫多遍约束，"迭代数"成为刚度旋钮
2013  PBF                  流体版             密度约束 + 子步/CFL
2016  XPBD                 柔度 α             第一次迭代 = 后向 Euler 的 Newton 首步（关键伏笔）
2019  ★ Small Steps        多子步单迭代       把它做成方法：位置误差 ∝ Δt²，碰撞每帧一次
2020  TGS / XPBD 刚体      刚体节奏           每子步一次迭代 + warm start（库内未入库）
2010s 工业化               Vellum / Chaos / PhysX 4+   "迭代"与"子步"成为界面上并列的两个滑块
```

**读法**：这条线是同一笔钱搬了两次家。1998 年搬到"每步"（因为全局求解让大步可行），2019 年搬回"步数"（因为局部求解让每步便宜）。**成本恒等式不变，变的是每步有多便宜。**

## Important Papers

| 论文 | 年份 | 角色 | 本库 |
|---|---|---|---|
| Baraff & Witkin, Large Steps in Cloth Simulation | 1998 | 反命题：大步 + 全局隐式 | ✅ [[Baraff-Witkin — Large Steps in Cloth Simulation (1998)]] |
| Müller 等, Position Based Dynamics | 2006 | 宿主语法：局部投影 | ✅ [[Müller 2007 — Position Based Dynamics]] |
| Macklin & Müller, Position Based Fluids | 2013 | 流体侧：密度约束 + CFL | 未入库 |
| Macklin 等, XPBD | 2016 | 伏笔：第一次迭代 = Newton 首步 | ✅ [[Macklin 2016 — XPBD Position-Based Simulation of Compliant Constrained Dynamics]] |
| **Macklin 等, Small Steps in Physics Simulation** | **2019** | **本页一手证据：$\Delta t^2$ + 四件配套 + 全场景实测** | ✅ [[Macklin 2019 — Small Steps in Physics Simulation]] |
| Müller 等, Detailed Rigid Body Simulation with XPBD (TGS) | 2020 | 刚体/关节/摩擦进同一节奏 | 未入库 |

## Related Concepts

- [[Position Based Dynamics]] —— 宿主。那页的"三本账"（规模 × 迭代 × 子步）是本页成本式的另一种写法；本页回答的是**后两项怎么分配**。
- [[Cloth Simulation]] —— "成本恒等式"（步数 × 每步代价）的直接实例；布料是子步收益最明显的场景。
- [[Contact Dynamics]] —— 那页把子步解释为"买条件数"（$G$ 的条件数决定 PGS 收敛速度）。**本页补第二个、且与条件数无关的原因**：即使收敛到最优，大步长的离散解本身也是软的。两个原因叠加，所以子步在接触重的场景里格外有效。
- [[Budget Units]] —— "精度是一种预算，和算力之间有汇率"。本页给出这张汇率表最干净的一行：$\Delta t$ 减半 ⇒ 位置误差 1/4，代价 +9%–50%。
- [[Multigrid]] —— 镜像：MG 的结论是"迭代很便宜，所以可以把迭代数当免费"；本页的结论是"迭代是错的货币"。**两者都在回答'迭代数算不算钱'。**
- [[Profiling and Measurement]] —— 子步的收益必须用"同预算对比"来量（同扫描次数、同帧），否则测出来的是"我多花了钱"。

## Technologies

- **NVIDIA PhysX 4/5**：TGS 求解器以"每子步一次迭代"为默认节奏（与本文同团队；具体实现见 2020 那篇，**库内未入库**）。
- **UE Chaos Cloth / Chaos Flesh**：界面上 `Num Iterations` 与 `Subdivisions` 并列，正是本页的两根轴。
- **Houdini Vellum**：Substeps 与 Constraint Iterations 分开给。
- **Blender Cloth**：Quality Steps（子步）与 Solver Iterations 分开给。

## Game Applications

- **布料 / 毛发 / 软体**：收益最大。同一帧预算下把"迭代"换成"子步"，褶皱立刻立起来。
- **大质量比机械结构**（起重机、机械臂、载具悬挂）：关节链是局部求解器的死穴，加迭代收益递减，加子步立刻见效。
- **流体 / 颗粒**：子步顺带放宽 CFL，减少粒子穿插。
- **跨平台一致性**：子步数是**手感的一部分**，和迭代数一样必须随资产一起标定，不能只搬 stiffness。

## Personal Knowledge

`Normal`。**工程直觉早已有（引擎里调过这两个滑块），机制今天才有一手材料。**

- **已建立**：加迭代会更硬（PBD 的 $k$ 是欠松弛因子）；XPBD 的 $\tilde\alpha=\alpha/\Delta t^2$ 是量纲逼出来的。
- **今日新增**：位置截断误差 $\propto\Delta t^2$、速度项只 $\propto\Delta t$；第一次 XPBD 迭代 = 后向 Euler 的 Newton 首步（所以"像显式、稳如隐式"）；四件配套（碰撞摊销 / margin / 去穿透限速 / 显式阻尼）；同预算下差价只有 9%–50%。
- **未建立**：没实测过自己项目里"迭代 vs 子步"的拐点；对 float32 在多大子步数下失效没有量感。

## Learning Gap

1. **"给定误差目标，最少要多少子步"零篇**：所有实测都是"同预算对比"，没有误差-成本曲线，也没有从材料刚度（N/m、Pa）反推所需子步数的流程。
2. **TGS（2020）未入库**：刚体侧的 warm start、关节、摩擦怎么与子步配合，本库只有转述；**不要把软体侧的数字套到刚体上**。
3. **子步 × 并行的相互作用零篇**：GPU 上子步会把并行度切成更小的块，实际加速比与理论值差多少，没有实测。
4. **与"更高物理帧率"的边界模糊**：子步与提高 tick rate 在数学上是同一件事，但工程上不是（一个在解算器内、一个在游戏循环里）。这条区分库内没有材料。

## Next Step

- **最小实验（30 分钟）**：同一段布料动画，固定"总扫描次数 = 40"，跑三档配置（1 子步×40 迭代 / 4×10 / 40×1），记帧时间与形变；再单独把帧率减半跑一次。**目标：把"同预算、不同分配"变成手感。**
- **阅读顺序**：先 [[Macklin 2019 — Small Steps in Physics Simulation]] 的 §3（时间离散，1 页）与 §4.2（碰撞摊销，1 页）；图 3/图 4/图 8 三张对照图各看一眼，比读正文快。

## Notes

- **建立于 2026-11-29**，由当日经典（Small Steps 2019）开页。此前"substep / 子步"在库内出现在 **8 个文件**里（[[Cloth Simulation]] / [[Contact Dynamics]] / [[Position Based Dynamics]] / [[Budget Units]] / [[Secondary Motion]] 与三篇论文），**没有一页承载**——和 11-28 建 [[Position Based Dynamics]] 时一样的形状：引用很多、定义没有。
- **为什么单独建页而不是塞进 PBD**：PBD 讲"约束怎么被投影"，本页讲"预算怎么在时间与迭代之间分配"。**后者与前者的宿主无关**（刚体、流体、甚至优化器都成立），塞进去会把一条可迁移的判据埋在一个方法族下面。
- **命名**：取 `Substepping`（动名词）而不是 `Substep`，与库内 `Skinning` / `Remeshing` 一致——它是过程不是对象。
- **术语坑**：引擎里的 `Subdivisions`（UE Chaos）、`Quality Steps`（Blender）、`Substeps`（Vellum）指的是同一件事；而 `Solver Frequency` 有的引擎指子步、有的指每秒解算次数，**看文档别猜**。
