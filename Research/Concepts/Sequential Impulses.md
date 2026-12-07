---
type: concept
user_level: Normal
aliases:
  - Sequential Impulses
  - 顺序冲量
  - sequential impulse
  - 顺序冲量法
  - 迭代约束求解器
  - iterative constraint solver
prerequisites:
  - "[[Constraint Solving]]"
  - "[[Contact Dynamics]]"
first_introduced: "Catto 2005（GDC，Crystal Dynamics）——名字来自其后续开源实现，原文自称 iterative constraint solver / PGS"
---

# Sequential Impulses

## Definition

**"每次只解一条约束，把答案夹回它的界内，然后立刻把这次改动传播给相关刚体"** —— 一类速度级迭代求解器。

它不形成、不分解任何矩阵；一次迭代里，第 $i$ 条约束的处理**只碰两个刚体**。所以每次迭代 $O(s)$，空间 $O(s+n)$，**与约束图的形状无关**。

这一页只回答一个问题：**它凭什么能在 16.6 ms 里把一堆箱子堆稳，以及它为此删掉了什么。**

## Core Principle

### ① 一个系统，两种写法

约束动力学的速度级形式是

$$JB\lambda=\eta,\qquad B=M^{-1}J^{\mathsf T},\qquad \eta=\frac{1}{\Delta t}\zeta-J\left(\frac{1}{\Delta t}V^1+M^{-1}F^{\rm ext}\right)$$

- 直接法把它当**矩阵方程**：形成 $JB$，分解，解出 $\lambda$。
- 顺序冲量把它当**一串局部修正**：不形成 $JB$，只用一个 $6n$ 向量 $\mathbf a=B\lambda$ 与对角线 $d_i=(JB)_{ii}$，逐条更新

$$\Delta\lambda_i=\frac{\eta_i-J_{sp}(i,1)\cdot\mathbf a(b_1)-J_{sp}(i,2)\cdot\mathbf a(b_2)}{d_i}$$

**两个写法解的是同一个系统**。差别只在"你什么时候决定答案"。

### ② 不等式不是另一套代码，是一个字段

每条约束带一对界 $\lambda_i^-\le\lambda_i\le\lambda_i^+$：

| 约束类型 | 界 | 物理含义 |
|---|---|---|
| 等式（距离、旋转关节、滑动关节） | $(-\infty,+\infty)$ | 只能维持，不能反抗 |
| 接触 | $(0,+\infty)$ | **只能推，不能拉** |
| 关节限位 / 带扭矩上限的电机 | 任意有限区间 | 到界即"顶住了" |

于是"投影"= **逐坐标 clamp**：

$$\lambda_i\leftarrow \mathrm{clamp}\left(\lambda_i+\Delta\lambda_i,\ \lambda_i^-,\ \lambda_i^+\right)$$

> **判据：盒约束的投影是逐坐标可分的，所以 $O(1)$；摩擦锥（二阶锥）的投影不可分，$O(1)$ 立刻消失。** 这就是"盒式锥"在实时引擎里赢掉的**数学**原因，不是物理原因——它把锥换成了盒，于是投影变成一次 `min/max`。

### ③ 拓扑不进成本，进收敛

这一条是它与 [[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] 最锋利的分界：

| | Baraff 1996 | 顺序冲量 |
|---|---|---|
| 约束图的形状影响 | **每次求解的复杂度**（树 $O(n)$ / 星形稠密） | **只影响迭代多少次**（$JB$ 的谱） |
| 每次"推进"的代价 | $O(n)$（一次树回代） | $O(1)$ / 约束 |
| 什么时候算对 | 这一帧内 | **可以拖到下一帧** |

**同一张约束图，一个拿它换复杂度，一个把它降级成一个收敛系数。** 后者换来的是"允许不算对"。

### ④ 精度可以分期付款

迭代法对初值敏感，而约束力 $\lambda$ **帧间连续**：静止箱子的支撑力就是重力分摊，几乎不变。于是把上一帧的 $\lambda$ 当这一帧的初值（**warm start / 接触缓存**）：

- 命中 ⇒ $\lambda^0=\lambda^{\rm cache}$；未命中 ⇒ $\lambda^0=0$。

**收敛的钱被摊到了几帧里去付。** 这就是 Catto 2005 标题里 temporal coherence 的全部内容。

它成立的前提只有一条：**问题在帧间变化小**。高速撞击、瞬时断裂、传送、以及任何"历史断裂"的时刻，缓存给的是**错的初值**，而系统没有任何机制知道这件事。

### ⑤ 有状态：一旦分期，结果就依赖历史

这是它最容易被忽略的代价，也是本页最该带走的一条：

> **求解器从"函数"变成了"有状态的系统"。** 结果不再是当前构型的函数，而是**整条轨迹 + 迭代顺序 + 缓存策略**的函数。

实测的样子（Catto 2005，1% 密度比的两箱堆叠）：

| 缓存 | 症状 |
|---|---|
| 关 | 顶箱**陷进**底箱 |
| 开 | 顶箱**滑落** |

**不是"精度高低"，是两种不同的失败模式。** 于是：

- **可复现性**从默认属性变成需要额外购买的东西（固定迭代顺序 + 固定缓存策略 + 固定时间步）；
- **多解**（冗余约束、四腿支撑、六腿桌子）下，**你解出来的是哪一个 $\lambda$，由历史决定**——见 [[Contact Dynamics]] 第七节"求解器是模型的一部分"。

**2026-12-07 补一层区分**：本页缓存的 $\boldsymbol\lambda$ 是**对偶量**——它没法被廉价验证（验证 = 重解），所以它错了只会静默地表现为"这一帧没解完"。而 [[Baraff 1990 — Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation|Baraff 1990]] 缓存的分离平面/极值点是**几何证书**——拿它验一次 $O(n)$ 就知道真伪，错了当场回落重算（miss 率 0.4–0.8%）。**同一个词 "coherence"，两种风险结构**：前者是"有根据的猜测"，后者是"能查票的证书"。三层完整划分见 [[Contact Caching]]。

## 与其它四条路线的关系

| 路线 | 代表 | 什么时候定答案 | 精度欠在哪 | 顺序冲量相对它的位置 |
|---|---|---|---|---|
| 直接分解 | 带状 Cholesky / 树消元（Baraff 1996） | 一次算完 | 有环就退化 | **换成"永不算完"** |
| Krylov 迭代 | CG（Gleicher 1994） | 收敛到够准 | 条件数差时慢 | 同一个"迭代"思想，但在**约束空间**且带界 |
| 精确 LCP / QP | Baraff 1994、MuJoCo | 一次算完（含不等式） | $k$ 大时 $O(k^3)$ | **放弃"精确"，换每次 $O(1)$** |
| 位置投影 | [[Position Based Dynamics\|PBD]] / XPBD | 每步把位置拉回约束集 | 软 = 没解完 | **投影的对象不同：它投 $\lambda$，PBD 投 $p$** |

## 三个常见混淆

1. **顺序冲量 ≠ PBD。** 两者都用 Gauss-Seidel 循环，但一个在**约束空间投影乘子**（$\lambda$ 有牛顿·秒的单位，可读出接触力、可断关节），一个在**几何空间投影位置**（$\Delta p$ 没有物理单位，直到 XPBD 引入柔度 $\alpha$）。
2. **顺序冲量 ≠ PGS。** PGS 是**数学结构**（带界线性系统的投影 Gauss-Seidel）；顺序冲量是它在约束空间 + 成对稀疏 + warm start 下的**工程形态**。同一个 PGS，不做缓存、不做成对限制，也可以存在。
3. **"冲量"在这里不是碰撞冲量。** 它指的是**约束力的时间积分** $\lambda$（$\Delta t$ 已被折进 $\eta$）；同一套代码同时处理"持续接触"与"瞬时碰撞"，靠的是界与 $\beta$，不是两套算法。

## Prerequisites

- **约束动力学的三个对象**：$M$、$J$、$\lambda$。见 [[Constraint Solving]]。
- **Gauss-Seidel 作为矩阵分裂迭代**：逐行修正、收敛因子由谱半径决定。
- **投影到凸集**：盒约束的投影逐坐标可分；锥约束不可分。
- **Baumgarte 稳定化**：$\dot C=-\beta C$ ⇒ $C(t)=C(0)e^{-\beta t}$；离散后稳定域 $0<\beta<2/\Delta t$。

## Historical Evolution

```text
1990  Baraff         ★ 见证者缓存：几何层第一次"跨帧复用"（可验证，miss 0.4–0.8%）
2001  Jakobsen          Verlet + 位置修正（不算力，游戏侧源头）
2003  Guendelman       先积分、再按重叠补冲量
2004  Smith / ODE      速度级 + 近似摩擦（形式来源）
2005  ★ Catto          ① 界=字段 ② $s\times12+s\times2$ 稀疏存储
                       ③ warm start（temporal coherence） ④ 入射边当接触 id
                       ⑤ Baumgarte 稳定域 $0<\beta<2/\Delta t$
2006+ Box2D / Bullet / PhysX   成为实时引擎的默认接触求解形态
2019  Macklin TGS      小步进 + 每步少迭代：把条件数问题转成步数问题
2020  Müller et al.    刚体 + 关节 + 摩擦进同一 PBD 框架（投影路线的反攻）
2026  Beker 教程       把"欠账"写成一张可查的转写地图
```

**读法**：这条线一直在做同一件事——**把"什么时候必须算对"往后推**。1994 一次算对；2005 允许这一帧不算对；2019 把"这一帧"再切成 30 份。**每一次后推都换到稳定性，都欠下复现性。**

## Important Papers

- [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] — **本页主节点**：算法 4（PGS 循环）、稀疏存储、接触缓存与标识符、$\beta$ 的稳定域、以及三处自陈的"改物理"。
- [[Baraff 1990 — Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation|Baraff 1990]] — **前史（1990）**：几何层的缓存从这里开始，而且它缓存的证书能查票；本页缓存的对偶量不能。**两篇标题都含 coherence，含义差一层。**
- [[Baraff 1996 — Linear-Time Dynamics using Lagrange Multipliers|Baraff 1996]] — 对照组：**同一张约束图，另一种用法**。
- [[Baraff 1994 — Fast Contact Force Computation for Nonpenetrating Rigid Bodies|Baraff 1994]] — 精确枢轴法（"一次算完"的巅峰）。
- [[Macklin 2019 — Small Steps in Physics Simulation|Small Steps 2019]] — 把"分期"推到子步级。
- [[2026-11-21-Beker — A Tutorial on Complementarity-Based Contact Models for Robotics|Beker 2026]] — 把"欠账"分类成地图。

## Related Concepts

- [[Constraint Solving]] — 上位页面：五条路线、漂移 vs 不收敛、成本由图形状决定。
- [[Contact Caching]] — **本页的"缓存"只是三层里最难验证的那一层**：几何 / 拓扑 / 对偶。**本页讲"λ 怎么迭代"，那页讲"什么跨过了帧边界"。**
- [[Contact Dynamics]] — 不等式那一半：Delassus 矩阵、转写光谱、$\Gamma$、多解。
- [[Position Based Dynamics]] — 投影路线；**最该对照的一页**（投 $\lambda$ vs 投 $p$）。
- [[Substepping]] — 同一笔"精度账"的另一种付法（减 $\Delta t$ 而不是摊帧）。
- [[Budget Units]] — "迭代次数"与"缓存命中率"是两种不同的计价对象。
- [[Simulation Readiness]] — 质量比（本文实测 1:33 是边界）是资产规格的一部分。

## Technologies

- **PGS（projected Gauss-Seidel）**：本页的算法内核；收敛速度由 $JB$ 的条件数决定。
- **Warm starting / 接触缓存**：把上一帧的 $\lambda$ 当初值；键是接触点标识符。
- **盒式摩擦（box friction）**：把 $\mu\lambda_n$ 的耦合删掉，换成常数上界 $\mu m_c g$。
- **Baumgarte / ERP**：把位置误差变成速度目标；引擎面板上的 `Max Push Out`。
- **Body sleeping**：缓存推到极端的形态——睡着之后，历史就是唯一的解。

## Game Applications

- **Ragdoll 与载具**：关节是等式约束（界为 $\pm\infty$），接触是不等式（$[0,\infty)$），同一套循环。
- **堆叠与推箱**：10 次迭代 + 缓存 ⇒ 10 箱稳；无缓存 ⇒ 3 箱倒。**这条几乎就是引擎默认参数的来历。**
- **质量比规范**：重的撑轻的可以，轻的撑重的会炸（实测 3% 是边界），可写进美术规范。
- **破坏 / 可断关节**：因为 $\lambda$ 可读，所以"力超过阈值就断"是一个直接的实现。
- **网络同步**：有状态的求解器天然不友好——**同输入不同历史 ⇒ 不同输出**，这是帧同步物理要单独设计的原因。

## Personal Knowledge

Current Level: **Normal**

- **Easy**：迭代 = 一次次修正；clamp = 把答案夹回界内。
- **Normal**：$J_{sp}+J_{map}$ 为何让每迭代 $O(1)$；盒约束投影为何可分；warm start 为何有效、为何让系统有状态；$0<\beta<2/\Delta t$ 的来历。
- **Hard**：$JB$ 的谱 → PGS 收敛因子的定量关系；冗余约束下 $\lambda$ 不唯一却仍"看起来对"的原因；质量比 → 条件数的换算。

## Learning Gap

1. **没有亲手写过那八行循环。** 一个 20 行的 PGS 求解器 + 两个箱子，比读十篇强（**这条与 [[Constraint Solving]] 的 Gap #1 是同一笔债**）。
2. **没量过"迭代次数 × 缓存"的二维表**：固定场景，跑 4/10/30 次迭代 × 缓存开/关，记"稳定所需帧数"与帧时间。**这是本库唯一一条不需要读完论文就能验证的判据。**
3. **质量比边界没有自己的数据**：论文给的是 3%，我的引擎在对数刻度上落在哪一格，不知道。
4. **$\beta$ 与 `Max Push Out` 的对应关系**只在文字上知道，没有实测（$\beta$ 单位是 1/s，引擎参数常是长度）。

## Next Step

**一个 30 分钟的对照实验（不用改引擎，只用现有物理场景）：**

1. 搭一列 8 个立方体，质量全同，迭代数设 10 —— 看它稳不稳；
2. 只把 **warm starting** 关掉，其余不动 —— 再看一次；
3. 记录"第几帧开始静止"与"有没有散架"，两组并排；
4. 然后把最上面那个的质量改成下面那个的 100 倍 —— 重复 1–3。

**做完这一步，"迭代次数"和"缓存"就从两个滑块，变成一张你自己的失败模式表。**
