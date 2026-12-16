---
type: concept
user_level: Normal
aliases: [Maximal Coupling, maximal coupling, 最大耦合, 多路最大耦合, multiway maximal coupling, 耦合, coupling]
prerequisites: ["[[Walk on Spheres]]", "[[Linear Transport Theory]]"]
first_introduced: "Thorisson 2000（coupling 理论专著）；Lawler & Vermesi 2012（两条布朗运动的球面出口耦合）；2026（Liao & Li：多路最大耦合 + 残差再匹配 + 在飞调度）"
---

# Maximal Coupling

## Definition

**最大耦合 = 在「每个边际分布都不许动」的前提下，构造一个联合分布，让几条随机变量尽量「取同一个值」。**

给定同一空间 $\mathcal X$ 上的 $s$ 个概率密度 $p_1,\dots,p_s$，一个**耦合**就是 $\mathcal X^s$ 上的一个联合分布，它的第 $i$ 个边际恰是 $p_i$。**最大耦合**要求取等号的概率最大：

- **二元**：$\displaystyle \max \mathbb P\{X=Y\}=\int\min\{p_1(y),p_2(y)\}\,dy=1-\mathrm{TV}(p_1,p_2)$ —— 最大值就是全变差距离的补。
- **$s$ 元**：公共密度 $h(y)=\min_i p_i(y)$，质量 $m=\int h$（这就是「几条都能同时落在这里」的那块面积的度量）。每个边际拆成混合
  $$p_i(y)=\;m\,q(y)\;+\;(1-m)\,r_i(y),\qquad q=\frac{h}{m},\quad r_i=\frac{p_i-h}{1-m}\ .\tag{1}$$

**一句话**：**「公共的部分」全簇共享（以概率 $m$ 取同一个出口），「各自不同的部分」从残差里采。二元时残差是互斥的；$s\ge3$ 时残差可以重叠 —— 于是还有「部分匹配」。**

## Core Principle

### 一、为什么公共部分就是 $\min$

要把一个点 $y$ 同时分给所有人（取同一值），那个点的「共同预算」**不能超过任何一家的边际密度**：公共密度 $c(y)\le\min_i p_i(y)$ 逐点成立。**取 $c=\min$ 是可实现的**（把这块面积摊成公共质量，剩下的归一化），所以上界可达、因而「最大」——这就是 maximal 的含义。

> **「最大值 = 逐点下界积分」是最大耦合的全部内容**：$\mathrm{TV}(p_1,p_2)=\frac12\int\lvert p_1-p_2\rvert$。

### 二、怎么把「公共 + 残差」采出来：共享拒绝采样（Liao & Li 2026 Algorithm 1）

设待分配集合 $J$（初始 $=\{1,\dots,s\}$），每次：

1. **首轮**：均匀挑 $j\in J$、采提案 $z\sim p_j$。
   - 以 $h(z)/p_j(z)$ 的概率**接受给整簇**（$I\leftarrow$ 全簇）；
   - 否则**只让 $j$ 留下这个提案** —— 它已经落在 $r_j$ 里；$I\leftarrow\{j\}$。
2. **后续**：用**共享的拒绝线 $H=U\sum_{k\in J}p_k(z)$** 联合采残差：$I\leftarrow\{i\in J:\ H<p_i(z)-h(z)\}$；$Z_i\leftarrow z\ (\forall i\in I)$；$J\leftarrow J\setminus I$。

**合法性（一行）**：一次「提 $z$ 并接受 $i\in J$」的联合密度是
$$\frac{S_J(z)}{\lvert J\rvert}\cdot\frac{p_i(z)-h(z)}{S_J(z)}=\frac{p_i(z)-h(z)}{\lvert J\rvert},\qquad S_J=\sum_{k\in J}p_k ,$$
**$J$ 约掉了** —— 归一化后正是 $r_i$，与当前待定集多大无关。**这保证「谁来谁走都不改变剩下人的分布」。**

### 三、为什么这会是 Monte Carlo PDE 求解器的事

在 WoS 里，从同一个小球上两个不同起点出发的游走，其出口分布分别是两个 Poisson 核 $p_1=P_B(x_1,\cdot)$、$p_2=P_B(x_2,\cdot)$。

- **「出口相同」= 「状态相同」** ⇒ 由**强马尔可夫性**，以后的整段随机过程**条件分布完全一样** ⇒ 可以**只走一次**（共享后缀）。这是计算上的省（每次几何查询都省了）。
- **对梯度域重建**：匹配的游走 $Y_1-Y_2$ 里那条共享后缀**精确抵消**（$Q-Q=0$）——**差分的方差趋零**。这正是 $\mathrm{Var}[X-Y]$ 里 $\mathrm{Cov}$ 那一项的极端形态。

**能用的前提**：要能**采样 $p_i$**、要能**算比值 $h(z)/p_j(z)$**。对 WoS 的球，Poisson 核有闭式（[[Walk on Spheres]]），这才让最大耦合落地。

### 四、二元 vs 多路：差在哪里

| | 二元最大耦合 | 多路（$s\ge3$） |
|---|---|---|
| 减掉 $\min$ 之后的正残差 | **至多一家为正**（无处可再配） | **可以多家同时为正**（图 1 的橙色区） |
| 失败一次以后 | 各自独立，结束 | **子集仍可继续共享**（$r_2,r_3$ 的重叠） |
| 反效果 | 没有 | **Prop 3.1 方差重现**：加第三个查询可把前两个的差方差放大任意倍 |

**一句话**：多路耦合不是「两两耦合」的简单推广 —— 它多了一个「部分匹配」的机制，也开始有了「**谁跟谁算一组**」的调度问题。

### 五、它和邻居概念的区别

- **CRN（公共随机数）**：只让两条游走**共享同一串随机方向**，不加任何耦合约束 ⇒ 两条路一般**不会合并**（只是「相关」）。
- **最大耦合**：让两条游走**真的落在同一个状态**（会合）⇒ 可以「合流」。
- **最优传输（OT）**：同样在「联合分布」这个空间里选，但目标是最小化**运输代价** —— 最大耦合的目标是**最大化相等概率**。**同一块设计空间，两个不同的目标函数。**
- **拒绝采样**：是**从已知分布的包里采**；最大耦合的「共享拒绝采样」是在**同时**给多个分布采，并让它们尽量撞在同一点。

## Prerequisites

- **全变差距离**与它的 $\int\min$ 表示：$\mathrm{TV}(p,q)=\frac12\int\lvert p-q\rvert=1-\int\min(p,q)$；
- **耦合（coupling）的基本概念**：联合分布 + 边际约束；耦合不等式；
- **拒绝采样**：提案密度覆盖目标密度 ⇒ 接受概率 = 目标/提案；
- **[[Walk on Spheres]]** 的 Poisson 核：本文的宿主；
- **强马尔可夫性**：「状态相同 ⇒ 未来条件分布相同」—— 共享后缀的全部理由。

## Historical Evolution

```text
1992  Glasserman & Yao     CRN：同一串随机数（「相关」的先祖，不是「合并」）
2000  Thorisson             coupling 理论专著：最大耦合的一般形式（库外）
2012  Lawler & Vermesi     两条布朗运动的球面出口最大耦合 + 匹配后共享后续（库外）
2026  ★ Liao & Li          多路最大耦合；残差共享拒绝采样；$s>2$ 部分匹配；位掩码保 $n_{\mathrm{eff}}$；
                            在飞调度（本库 [[2026-12-16-Liao — Constellations of Clusters Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers|Liao 2026]]）
2026  Zhou et al.           同一空间游走跨时刻复用（[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou 2026]]）
```

**这条线的历史很短**：一般耦合理论在概率论里早已成熟（Thorisson 2000），但把它**搬进 Monte Carlo PDE 求解器** —— 并且是在一个「在线调度」的框架里 —— 是 2026 年的事。

## Important Papers

| 论文/书 | 位置 | 贡献 |
|---|---|---|
| Thorisson 2000《Coupling, Stationarity, and Regeneration》（库外） | 定义 | 一般耦合理论；最大耦合的构造 |
| Glasserman & Yao 1992（库外） | 前置（对照） | CRN 的指南与保证（「相关」而非「合并」） |
| Lawler & Vermesi 2012（库外） | 前置 | 两条布朗运动的球面出口耦合 + 共享后续 |
| [[2026-12-16-Liao — Constellations of Clusters Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers\|Liao & Li 2026]] | 主样本 | 多路最大耦合；残差共享拒绝采样；$s>2$ 部分匹配；位掩码与在飞调度 |
| [[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion\|Zhou et al. 2026]] | 近亲 | 一次空间游走跨时刻复用（时间维的「共享」） |

## Related Concepts

- **[[Walk on Spheres]]** —— 它的宿主：球上的 Poisson 核有闭式，才有 $h/p_j$ 可算。
- **[[Reservoir Sampling]] / [[Resampled Importance Sampling]]** —— 「多份样本共享」在渲染侧的对应物（同样关心 $n_{\mathrm{eff}}$ 与无偏权重）。
- **[[ReSTIR]]** —— 「样本复用」的另一域；ReSTIR 的 $n_{\mathrm{eff}}$ 是同一个量。
- **[[Kernel Truncation]]** —— WoS 的「一步合法」是「截断在伴随算子的零空间里」；耦合的「一步合法」是「每个边际不变」。**两页各自守住一类的合法性。**
- **[[Linear Transport Theory]]** —— 同一套「游走 + 边界命中」的语言。

## Technologies

- **无网格 PDE 求解器**：多查询并行求解时把「联合分布」当资源；
- **方差缩减 / 梯度域渲染**：GD path tracing、GD reconstruction（Kettunen 2015；Wu 2026）只关心差分方差；
- **蒙特卡洛渲染的 CRN**：同一镜头/同一光源下复用随机数的做法 —— 与最大耦合是「同族不同代」。

## Game Applications

**判据多于直接用法**：只要有一批「相似查询」在同一个几何场上做随机采样（光照探针、体积雾、声学探针、热场），**先问：这些查询能不能共享同一条随机数 / 同一条后续？** 如果它们的转移核有闭式（球、球壳、Gaussian 等），最大耦合就可能把「各自走」变成「一起走」。

**注意**：这一页的全部实证来自 2D/3D 学术基准（Clover / Gear / Arcade），**没有引擎包、没有 GPU 实现** —— 离生产还有距离。

## Personal Knowledge

`Normal`。**一个式子记住它**：$\max\mathbb P\{X=Y\}=\int\min(p_1,p_2)=1-\mathrm{TV}$。

**一个必须区分的点**：**CRN ≠ 耦合**。CRN 只是让两条路「相关」；最大耦合让两条路「**相等**」——前者不能省下任何一步，后者能合并整条后续。

**一个反直觉**：二元耦合失败之后**无事可做**；三元以上失败之后**部分人还能继续配**。

## Learning Gap

1. **「最大」的严格上界推导**（为什么 $\int\min$ 是可达到的上界 —— 用 coupling inequality 或 Strassen 定理的一条）；
2. **共享拒绝采样的无偏性推导**：$\frac{S_J}{\lvert J\rvert}\cdot\frac{p_i-h}{S_J}=\frac{p_i-h}{\lvert J\rvert}$ 的两步：提 $z$ 并「接受 $i$」的概率，然后归一化；
3. **为什么 $s\ge3$ 会出现「方差重现」**：读 Liao 2026 Prop 3.1 的证明（参考被选中概率 $1/s$；失败后「谁保留提案」的随机性）。

## Next Step

1. **纸上算一遍**：两个 1D 指数分布 $p_1=\mathrm{Exp}(1)$、$p_2=\mathrm{Exp}(2)$：算 $h$、$m$、$q,r_1,r_2$，并写出最大耦合的采样步骤 —— 你会看到 $m=1/2$、$h=2e^{-2y}$；
2. **读 Liao 2026 §3.1 的 Algorithm 1**（两页），把「共享拒绝采样」的联合密度推一遍；
3. **想清楚**：最大耦合与最优传输（OT）都用「联合分布」，为什么目标不同就不会给出同一个答案？

## Notes

- **名字**：`maximal` 指的是 $\mathbb P\{X=Y\}$ 最大，**不是**「相关性最大」；后者是另一个问题（最优传输 / Comon 型相关）。
- **一个常见误解**：「耦合 = 相关」。耦合是**联合分布的构造**；相关只是它的一个统计量。
- **2026-12-16 建页背景**：`grep -ril "maximal coupling"` 全库 **0 命中**、`CRN` / `common random numbers` **0 命中** —— 而它是今天前沿论文（[[2026-12-16-Liao — Constellations of Clusters Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers|Liao 2026]]）的**全部技术核心**、也是 [[Walk on Spheres]] 家族第一次出现「联合分布」这条轴。与 [[Kernel Truncation]]（建页时全库 3 命中）同型：**词没出现，页不能没有。**
