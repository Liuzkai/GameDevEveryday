---
type: paper
title: "Constellations of Clusters: Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers"
authors:
  - Yunfeng Liao
  - Xiucheng Li
year: 2026
published: 2026-12-14
venue: arXiv preprint arXiv:2612.21450v1 [cs.GR]，9 页（6 图 / 1 表），Preprint 版式
url: https://arxiv.org/abs/2612.21450
doi: ""
code: ""
project_page: ""
category:
  - rendering
  - simulation
  - monte-carlo
  - geometry-processing
  - variance-reduction
importance: A-
historical_importance: 2
game_relevance: 3
production_readiness: Research
user_level: Hard
status: unread
aliases: [Constellations of Clusters, Coupling Random Walks, 多查询耦合, 簇内最大耦合, 最大耦合, coupling, 联合分布设计]
---

# Liao 2026 — 别让每条游走各走各的：把「联合分布」当资源

> 哈尔滨工业大学（深圳），Yunfeng Liao / Xiucheng Li（**与 [[2026-10-30-Liao — From Walks to Skeletons A Reusable Transport Architecture|Walks to Skeletons]]、[[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]]、[[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS]] 同一对作者的第四篇**），`arXiv:2612.21450v1 [cs.GR]`，9 页，6 图 1 表。

## TL;DR

**同一题的一百条 WoS 游走，本来就只需要各自的「边际分布」正确 —— 它们之间的「联合分布」是一整块没人碰过的自由设计空间。今天这篇把它拿来用：让游走在同一个出口撞上，然后共享同一条后续。**

- **一句话机制**：$\mathrm{Var}[X-Y]=\mathrm{Var}[X]+\mathrm{Var}[Y]-2\mathrm{Cov}(X,Y)$。**协方差越大，差分的方差越小** —— 而这正是梯度域（GD）重建唯一在意的量。
- **簇内用最大耦合**：$s$ 个查询落在同一个球 $B(c,R)$ 里，公共出口密度 $h(y)=\min_i p_i(y)$，总质量 $m=\int_{\partial B}h$。以概率 $m$ 全簇共享同一个出口 + 同一条后续；失败之后，$s>2$ 时**残差仍然可以继续匹配**（图 1 的橙色区）—— 这是二元耦合做不到的。
- **簇不能无限大**：**Prop 3.1** 说「加第三个查询可以让前两个的差方差放大任意倍」（方差重现）；**Prop 3.2** 给紧致簇一个**与簇大小 $s$ 无关**的上界 $\mathrm{Var}(Y_i-Y_j)\le4\big[(\frac{1+\rho}{1-\rho})^d-1\big]\min\{\mathrm{Var}(Y_i),\mathrm{Var}(Y_j)\}$ ⇒ **要选空间紧凑的簇**。
- **簇外两条路**：**计划连接**（pilot 选出的 CRN 长边，$\hat R=\tilde T^\top\tilde T$）+ **在飞连接**（不同簇的活跃游走进入同一个安全球就现场耦合）+ 一个**在飞调度器**（位掩码保证 $n_{\mathrm{eff}}=n$、滚动窗口、球内反复重组）。
- **代价**：调度有成本。在飞耦合**每一档分辨率都省 25% BVH 调用**，但在原始 Gear 上省下的钱付不起调度费；最细分才快 1.17×（time–MSE 1.05×，CI 0.84–1.30）。
- **最该背的一句**（作者自己的结论句）：**挑组要同时看「会合概率」与「它能共享的后续有多贵」**——Gear 上更短的步合得更多，整体反而更贵。

## Problem

**WoS / WoSt 的默认真理是「每条游走独立」**：每个查询点自己采一组随机数、自己走一条路。这换来了「天然并行、可渐进、任意几何」，**也白扔了一样东西——查询点之间的空间相干性。**

两点靠近，它们的游走在几何上完全一样、边界条件几乎一样，**但两条独立采样的游走什么也不共享**。作者指出：只要**边际律不变**，联合分布由你定。**「独立」只是无穷多耦合里最省事的一个**，不是唯一的一个。于是问题变成：

> 哪些查询、在什么时机、以多大代价，可以让它们的**游走撞上然后合流**？

两条线索把这个问题逼到眼前：

| 线索 | 它已经做到了什么 | 它还没做到的 |
|---|---|---|
| **梯度域重建**（Kettunen 2015；[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion\|Zhou 2026]] 一脉） | 只需要「成对差分 $X-Y$」的方差小 | 差分小靠**相关**；常规 CRN 只在两条路径几乎同环境时相关才高 |
| **查询间复用**（BVC、WoP、Talking to Neighbors、Walks to Skeletons、WoMM） | 把**结构**存下来 / 把邻居的返回重加权 | 存结构有误差（WoP 的 SH 截断）、重加权仍是「一条走、别人借」，**没有人让两条走真正合成一条** |

**「合成一条」的收益是乘法级的**：一次几何查询（找最大安全球 / 射线求交）的口径，本是每一步最贵的动作。**两条游走出口相同之后，后面整条路只需要走一次** —— 省下的预算可以再买样本。

**为什么这件事以前没人做 / 不好做**：因为要让「两条路合流」必须构造一个**保持边际的联合转移律**。对二元的耦合，数学界有成熟理论（[[Maximal Coupling|最大耦合]]，Thorisson 2000）；但这里不是两条而是 $s$ 条、不是一步而是整条链、还要**在线**做（不知道哪些游走会在哪碰面）。

## Historical Context

```text
1956  Muller                 在球面上跳（WoS）
2015  Kettunen et al.       梯度域路径追踪：差分比绝对值好估
2020  Sawhney & Crane        MC Geometry Processing：BVH + ε 壳
2022  Sawhney et al.         空间变系数：$a=\sqrt{\alpha}$ 变换 + 屏蔽核
2023  ★ Sawhney et al.       Walk on Stars：星形域 + 射线查询 ⇒ Neumann
2023  Miller et al.          Boundary Value Caching：存边界值
2026  Czekanski et al.        Talking to Neighbors：把邻居的首次出口重加权
2026  Huang et al.            WoP：固定球面上的探针 + 局部球谐拟合
2026  Jambon et al.           WoDS：子域首达算子 + 稀疏确定性耦合
2026  Zhou et al.             时间依赖扩散：一次空间游走服务多个时刻（时间复用）
2026  Wu et al.               GD 重建用于 MC PDE 求解器：差分对 + 经验协方差加权
2026  ★ Liao & Li             Walks to Skeletons / WoMM / WoGLS（同作者三连）
      ↓
2026  ★★ Liao & Li 本篇     把「联合分布」当资源：
        · 簇内：多路最大耦合（h = min p_i）+ 残差继续匹配（s>2 才可能）
        · 簇间：pilot 选 CRN 长边（R̂ = T̃ᵀT̃）+ 在飞连接
        · 调度：位掩码保 n_eff=n · 滚动窗口 · 球内反复重组
        · 分配：A-最优（Eq. 7）+ pilot 协方差
    （同一篇还把框架推到变系数、时空柱、分支、重置、源项）
```

`arXiv:2612.21450` 的 listing 批次是 `Tue, 15 Dec 2026`（本轮 Run #99 处理），`published` 记 2026-12-14。

## Previous Work（三条线各自差一半）

1. **查询间路径复用（Path reuse across PDE queries）**：BVC（Miller 2023）存边界值、WoP（Huang 2026）存固定球面上的探针系数、神经缓存（Li 2023；Nam 2024）存整域网络、WoDS（Jambon 2026）估子域首达算子、[[2026-10-30-Liao — From Walks to Skeletons A Reusable Transport Architecture|Walks to Skeletons]] 存轨迹 DAG、[[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]] 存介质预制件。**作者的定位**：*"Our method is purely online started by little pilot samples, allows paths to merge when active, and remains unbiased in each transition step compared with cache-based methods."* 即：**这些是「离线/半离线存结构」，本片是「在线改联合律」，且每一步都无偏（没有截断误差）。**
2. **最大耦合（Maximal coupling）**：Thorisson 2000（一般理论）；Lawler & Vermesi 2012（两条布朗运动的球面出口耦合 + 匹配后共享后续）；Zhou 2026（同点不同时刻复用一次空间游走）。**本篇把它推广到「一组 PDE 游走」+「残差再耦合（部分成员仍能共享）」+ 更多过程（时空柱里耦合、分支家庭树、随机重置）。**
3. **重建与样本分配**：GD 路径追踪（Kettunen 2015）；Wu 2026 给出 MC PDE 求解器的差分估计器；多层级 BLUE（Croci 2023；Schaden & Ullmann 2020）按协方差把预算分给「联合采样的模型组」。**本篇把 GD 与分配合成一条流水线**：耦合先让簇内差分变得极低方差，pilot 估出的协方差再决定每个任务采多少。

## Core Idea

这套方法可拆成**四层**，每层一句话：

| 层 | 做什么 | 关键式 |
|---|---|---|
| **① 簇内耦合** | $s$ 条游走出同一球，用最大耦合让它们尽量撞同一个点；撞上就只走一次后续 | $h=\min_i p_i,\ m=\int h$；$p_i=m\,q+(1-m)\,r_i$ |
| **② 簇间连接** | 远处但有强相关的查询用同一串随机数（CRN）；游走走近了就现场再耦合 | $\hat R=\tilde T^\top\tilde T$（$O(mn)$ 条 pilot 游走估出 $O(n^2)$ 个相关） |
| **③ 调度** | 谁和谁可以现在合？位掩码互斥保独立性；滚动窗口保并发；球内反复重组 | $n_{\mathrm{eff}}=n/(1+(n-1)\bar\rho)$；$g(G)=(s-1)m\ge(s-1)\frac{1-q}{1+q}$ |
| **④ 分配与重建** | 用 pilot 协方差做 A-最优分配 + 协方差加权最小二乘（GD） | $\hat u=\arg\min_u\sum_t n_t\lVert P_tu-\bar Y_t\rVert^2_{\Sigma_t^{-1}}$，$M(n)=\sum_t n_tP_t^\top\Sigma_t^{-1}P_t$ |

### ① 簇内：多路最大耦合（§3.1）

**起步的恒等式**：Green 表示
$$u(x_i)=\int_{\partial B}P_B(x_i,y)\,u(y)\,dS_y+\int_BG_B(x_i,z)\,f(z)\,dz.\tag{1}$$

**二元的教科书结果**：两个出口分布的「最大一致概率」被**全变差**封死：
$$\mathbb P\{Z_1=Z_2\}=\int_{\partial B}\min\{p_1(y),p_2(y)\}\,dS_y=1-\mathrm{TV}(p_1,p_2),$$
因为公共密度不能超过任何一方的边际密度。

**$s$ 元的推广**：公共密度 $h(y)=\min_{1\le i\le s}p_i(y)$、质量 $m=\int_{\partial B}h$，每个边际拆成混合
$$p_i(y)=m\,q(y)+(1-m)\,r_i(y),\qquad q=\frac{h}{m},\quad r_i=\frac{p_i-h}{1-m}.\tag{2}$$
- 以概率 $m$：全簇同一个出口，续走一次，**省掉 $s-1$ 条后续**；
- 失败：每条各自从残差 $r_i$ 采。
- **关键的不对称性**：**二元时 $\min$ 减完之后至多只剩一个正残余**（没有可再配的）；**$s\ge3$ 时，多个残差在同一位置同时为正** ⇒ 子集还能再配（图 1 橙色区）。这就是「多路」比「两两」多出来的东西。

**Algorithm 1（Multiway Maximal Coupled WoS）**：维护待分配集 $J$；每轮均匀挑 $j\in J$、采提案 $z\sim p_j$。
- **首轮**：以 $h(z)/p_j(z)$ 的概率**把 $z$ 接受给全簇**；否则**只让 $j$ 保留这个提案**（它已经落在残差分布 $r_j$ 上）。
- **此后**：对 $J$ 里剩下的残差用**共享拒绝采样**联合采样（同一条 $H$ 阈值线，图 1 的高度 $H$）。**why 合法**：记 $S_J(z)=\sum_{k\in J}p_k(z)$，一次「提 $z$ 并接受 $i\in J$」的联合密度是
  $$\frac{S_J(z)}{\lvert J\rvert}\cdot\frac{p_i(z)-h(z)}{S_J(z)}=\frac{p_i(z)-h(z)}{\lvert J\rvert},$$
  **与当前待定集 $J$ 无关** —— 归一化后恰好是 $r_i$。**$h$ 始终是原簇的 $\min$，不随 $J$ 收缩。**

**不能全配上的那些**：对**出口不同**的游走，仍可用 CRN（同一串方向序列、各自决定步长与何时停）让它们的续走正相关。

### ①′ 两个命题：簇的「尺度—成功率」权衡（§3.1.1）

**Prop 3.1（Variance reappearance，方差重现）**：$\forall L>0$，存在同一球里的三个查询，使**加入第三个查询后，前两者差分的方差被放大 $>L$ 倍**（在 Algorithm 1 下）。

*证明的直觉*：单位球、$g(z)=z_1$、$x_1=0$、$x_3\neq0$、$x_2\to x_1$。二元时（只配 $1,2$）公共质量趋于 1 ⇒ 差方差 $\to0$；三元时，失败概率 $\delta=\int_{\partial B}(p_1-p_3)^+dS>0$，而一旦失败，$1$ 号保留了提案、$2$ 号从残差里独立采 ⇒ $\liminf V^{(3)}_{12}\ge\frac{2\delta}{3}\mathrm{Var}_r(g)>0$。**所以「多拉一个伙伴进来」不总是好事：它会破坏原来那一对的好事。**

**Prop 3.2（紧致簇方差界）**：若簇 $\mathcal C\subset B(c,\rho R)$（$0\le\rho<1$），则任意一对的（调和）返回满足
$$\mathrm{Var}(Y_i-Y_j)\le4\Big[\Big(\frac{1+\rho}{1-\rho}\Big)^d-1\Big]\min\{\mathrm{Var}(Y_i),\mathrm{Var}(Y_j)\}.\tag{3}$$
**与簇大小 $s$ 无关**，且 $\rho\to0$ 时趋零。证明只用三行：Poisson 核在球内的比有界 $p_k/p_i\le C_\rho$ ⇒ $h\ge p_i/C_\rho$ ⇒ $p_k-h\le(C_\rho-1)p_i$；**失败事件 $F$ 上的二阶矩被 $C_\rho-1$ 控住**，再用 $(a-b)^2\le2a^2+2b^2$。**判据：簇要紧凑 —— 在给定耦合半径的某个分数内装尽可能多的查询。**

### ①″ 有源项时：条件在共享出口上的源贡献（§3.1.2）

$f\neq0$ 时，同一个出口的两条游走在球内积累的源项不同 —— **不能共享**。做法：**在合流之前各自单独估**（而不是像 WoP 那样用额外路径）。

对出口 $Z_i=y$ 条件化 = 以调和函数 $P_B(\cdot,y)$ 为 $h$ 的 **Doob $h$-变换**，条件占据密度
$$K_B(x_i,z\mid y)=G_B(x_i,z)\frac{P_B(z,y)}{P_B(x_i,y)},$$
单样本重要性估计（Eq. 4）$\hat A_i=\frac{K_B(x_i,W_i\mid y)}{d_i(W_i\mid y)}f(W_i)$。平均回边际出口分布 ⇒ 回到原 Green 积分（Eq. 5）。**匹配的一对**：$Y_\alpha=\hat A_\alpha+Q_\alpha$，差分 $Y_i-Y_j=\hat A_i-\hat A_j$ —— **共享的 $Q$ 精确抵消**。

**2D / 3D 怎么采**：用单位球自同构 $F_a(w)=a+\lambda_a(w)(w+\lVert w\rVert^2a)$，$\lambda_a(w)=\frac{1-\lVert a\rVert^2}{1+2a\cdot w+\lVert a\rVert^2\lVert w\rVert^2}$，把起点映到原点；径向密度的两个闭式反演：$\sqrt{U_1U_2}\sim-4\rho\log\rho$（2D），$\mathrm{median}(U_1,U_2,U_3)\sim6\rho(1-\rho)$（3D）；最后
$$\hat A_i=\frac{R^2\lambda_a(w)^2}{2d}\,f\!\big(c+RF_a(w)\big).$$

### ② 簇间：计划连接与在飞连接（§3.3）

**为什么不能靠把簇放大**：Prop 3.1/3.2 说远了就烂。但远处查询可能**对同一串随机输入高度相关**（Arcade 里的重复建筑构件）。

- **计划连接（§3.3.1）**：$M$ 条独立随机流 $\xi_1,\dots,\xi_M$ 共享给**所有** $N$ 个查询，得到响应矩阵 $T\in\mathbb R^{m\times n}$，$T_{ki}=T_i(\xi_k)$；逐列中心化归一化得 $\tilde T$；$\hat R=\tilde T^\top\tilde T$ 一次估出**所有**两两相关（$O(mn)$ 条 pilot 游走换 $O(n^2)$ 个候选）。筛「距离 $\ge d_{\min}$ 且经验相关 $>r_0$」的对，再用独立 pilot 复核。每条留下的对 = 一条**长边**。
  为什么可能成立：$\mathrm{Var}(T_i-T_j)=(\sigma_i-\sigma_j)^2+2\sigma_i\sigma_j(1-r_{ij})$ —— **只要 $r_{ij}$ 高、$\sigma$ 接近，远处的一对也能给低方差差分**。
- **在飞连接（§3.3.2）**：两条起初很远、但游着游着进了同一个安全球的游走，**现场就够格用同一个耦合**；合并后的走者仍可继续与别人耦合（图 2：{1}→{1,2}→{1,2,3}）。这类连接**与 CRN 不相容**（合流会破坏共享随机流的时间同步）。

### ③ 在飞耦合调度器（§3.4）

- **保有效样本量**：同一查询的 $n$ 个样本如果互相正相关，均值方差反而变大：$n_{\mathrm{eff}}=n/(1+(n-1)\bar\rho)$。**对策：每条活跃游走带一个查询位掩码 $M$**；候选 $M_i$ 只有与组合掩码 $M_G$ 满足 $M_i\land M_G=0$ 才能加入，合并后 $M_G\leftarrow M_G\lor M_i$。**一次耦合转移至多推进同一查询的一个样本，且用新鲜随机数保持条件边际 ⇒ 同查询的重复样本仍互相独立 ⇒ $n_{\mathrm{eff}}=n$。**
- **滚动窗口**：同时保持 $L$ 个在飞轮次（一轮结束立刻补新轮），所有活跃游走共享一个池 —— 跨簇、跨轮次都能配对。
- **空间队列**：安全球是会合区；按球分组，先做几何近邻搜索，冲突者用**倒排位索引**一次剔除（对组内查询索引做位或）。
- **球内反复耦合**：与其在会合球边界上配一次就把大家打散，不如在**严格内含的小球**里连续重组（不再额外的边界距离查询）。给定会合球 $B(c,R)$，从边缘向内处理；每个锚点 $x$ 提三个候选中心（$x$、$c$、$x$ 与最近兼容邻居的中点），半径 $r_b=(1-\delta)(R-\lVert b-c\rVert)$，$r_b<\mu R$ 丢弃。组收益的下界用平面 Poisson 核：
  $$g(G)=(s-1)m\ge(s-1)\frac{1-q}{1+q},\qquad q=\max_{i\in G}\frac{\lVert x_i-b\rVert}{r_b}.\tag{6}$$
  **常数时间更新**；只对每个中心得分最高的前缀精算 $m$。**二元闭式** $m=\frac{2}{\pi}\arccos\Big\lvert\frac{a_1-a_2}{1-\bar a_1a_2}\Big\rvert$（归一化复坐标）；**$s>2$ 用 12 个均匀方向求积**（这些近似只影响**分组选择**，不改变后续出口采样的精确边际）。若 $(s-1)\hat m\ge g_{\min}$ 则接受。

### ④ 协方差感知的分配与重建（§3.5）

每个任务 $t$（单查询 / 局部簇 / 长边）产出向量返回 $Y_t$、协方差 $\Sigma_t$。全局最小二乘（eq 7）：
$$\hat u=\arg\min_u\sum_t n_t\lVert P_tu-\bar Y_t\rVert^2_{\Sigma_t^{-1}},\qquad M(n)=\sum_t n_tP_t^\top\Sigma_t^{-1}P_t,$$
$$n^*=\arg\min_{n\ge0}\mathrm{tr}\big(M(n)^{-1}\big)\quad\text{s.t.}\quad\sum_t c_tn_t\le B.\tag{7}$$
**同一个协方差模型既决定「采多少次」也决定「怎么重建」**。pilot 预算估边际方差 / 相关 / 成本 —— **簇的成本**（$s$ 条可能产生 1 到 $s$ 条不同后续）用**重复首步抽样**估「不同出口数的期望」的保守上界。

### ⑤ 扩展到五类过程（§3.2）

| 过程 | 改造 | 共享的是什么 |
|---|---|---|
| **空间变系数** $-\nabla\cdot(\alpha\nabla u)+\sigma u=f$ | $a=\sqrt\alpha$、$v=au$ ⇒ $(-\Delta+V)v=f/a$，$V=\sigma/\alpha+\Delta a/a$；球内用屏蔽核 $(-\Delta+\kappa)$ 的联合转移律（率 $\kappa$ 的时钟 vs 出球，谁先到） | 出口或球内「时钟先响」的位置；球内权重 $1-V(z)/\kappa$，出球权重 1 |
| **时间依赖扩散** | 时空柱 $C(x,r,t_0,t)$；**把柱盖对齐到公共时刻 $t_*$**，对盖上的空间分布做最大耦合（Bessel 展开预计算径向 CDF + 二分反演） | 同一个 $(z,t_*)$ 及其后续 |
| **分支布朗运动** $\Delta u+\beta(u^2-u)=0$ | 每根样本带**家庭树 ID**；子代继承父 ID，合并取并集；**只有 ID 集不相交的粒子才能耦合** | 整棵**后代树**（不只是单条路） |
| **随机重置**（速率 $\lambda$，落点 $\sim\mu$） | 重置与来处无关 ⇒ 到达**首次重置**的所有游走**以概率 1 共享**同一个落点 $Z\sim\mu$ 及其后续 | 整个重置换后的后续 |
| **源项**（$f\neq0$） | Doob $h$-变换条件采样（§3.1.2） | 只共享出口后的部分，$\hat A_i$ 各自估 |

## Technical Approach

**算法骨架（单步视角）**：

```text
1. 取簇 C = {x_1..x_s} ⊂ 安全球 B(c,R)
2. p_i ← P_B(x_i,·);  h ← min_i p_i;  m ← ∫h
3. Algorithm 1 采样出口 Z_i（全簇共享 / 子集共享 / 各自独立）
4. 若 f ≠ 0: 每个 i 在 B 内用 Doob h-变换单独估 Â_i
5. 出口相同的 i 合并成一条续走 Q_Z（CRN 驱动）
6. 返回 Y_i = Â_i + Q_{Z_i}
```

**在飞版本**：所有活跃游走进一个共享池；每波推进到「进入某个会合球」或终止；按球分队列 → 球内反复耦合（§3.4）→ 合并者继续待池中可再被捕获。

## Key Contribution

1. **一个出口采样器**：多路最大耦合（$h=\min p_i$、残差共享拒绝采样、$s>2$ 的部分匹配）+ 五类扩展（热方程 / 分支 / 重置 / 源项 / 变系数）。
2. **跨簇耦合**：pilot 选出的 CRN 长边（$O(mn)$ 估计 $O(n^2)$ 相关）**+ 在飞连接 + 在飞调度器**（位掩码、滚动窗口、球内反复重组）。
3. **协方差驱动的流水线**：同一份 pilot 协方差同时喂 GD 重建与 A-最优分配。

## Why It Works

- **为什么共享后续能精确抵消**：匹配的游走有**相同的条件未来律**（强马尔可夫 + 同一状态） ⇒ 差分 $Y_i-Y_j$ 里那条共享的续走 $Q$ 系数恰好是 $1-1=0$。**「匹配」不需要近似，只需要状态相同。**
- **为什么残差采样合法**：联合密度 $\frac{S_J}{|J|}\cdot\frac{p_i-h}{S_J}=\frac{p_i-h}{|J|}$，**$J$ 约掉** —— 所以后继者怎么被取走都不改变剩下的边际。
- **为什么紧致性控制方差**：Poisson 核在球内有界比（Harnack 型） ⇒ 公共部分至少是 $p_i/C_\rho$ ⇒ 失败事件的概率质量 $\propto(C_\rho-1)$ ⇒ Prop 3.2。
- **为什么「加一个查询反而更差」**（Prop 3.1）：$s>2$ 的算法里，「谁当参考」是随机的（概率 $1/3$）；一旦参考不是你们俩，$1$ 号保留提案、$2$ 号独立残差采 —— **从「几乎完美匹配」跌回「几乎独立」**。
- **为什么位掩码能保 $n_{\mathrm{eff}}$**：一条被合并的走者同时承载多个查询的一个样本，但它**不能**再吸收「同一查询的另一个样本」 —— 于是同查询样本两两保持独立。
- **为什么长边有意义**：$\mathrm{Var}(T_i-T_j)=(\sigma_i-\sigma_j)^2+2\sigma_i\sigma_j(1-r_{ij})$ —— 相关高、方差接近时，**距离无关**。

## Limitations

1. **调度成本可能吃掉一切**：在飞耦合虽每档省 25% BVH 调用（Table 1），**在原始 Gear 上省下的钱付不起调度费**；最细分时速度 1.17×（95% CI 1.15–1.18），time–MSE 1.05×（CI 0.84–1.30，**含 1**）。
2. **协方差与成本模型是近似的**：在飞连接带来的额外依赖与节省未建模（作者明言 predicted covariance and cost approximate）；簇成本取的是保守上界。
3. **长边筛选是启发式**：*"Criteria of establishing a long-range connection are quite open"* —— 阈值 $r_0$、$d_{\min}$ 靠手调；发现成本另计（Arcade 上 512 样本协方差 + 成本 pilot 再加 11.6–27.4%）。
4. **多路耦合有内禀反效果**（Prop 3.1）：不是「簇越大越好」，需要调度器的打分器与阈值 $g_{\min}$ 兜底。
5. **只在球（安全球）上做**：出口分布需闭式 / 可采样（球、屏蔽核、时空柱）；一般星形域（WoSt）上的最大耦合未涉及。
6. **实验规模小、无代码**：Clover / Gear / Arcade 三个 2D·3D 基准，没有渲染集成；**同预算下 WoP 在 32M calls 还领先**（1.48e-3 / 12.66 s vs 1.69e-3 / 12.35 s），耦合只在 256M / 512M 高预算才拉开（2.31× / 3.90×）。
7. **部分场景增益很小**：重置 1.09×（仅 22.7% 游走在离开 Gear 前重置）；大时间间隔时 joint coupling 掉到 0.97×。

## Game Development Relevance

**直接用法：仍然没有。** 这是无网格 PDE 求解器的方法论文章，基准是 2D/3D 学术场，不是引擎场景。

**能搬走的三条判据**：

1. **「独立」是默认值，不是最优值。** 只要每一条采样的**边际**正确，它们之间的**联合**就是你的设计变量。这条判据同样适用于任何「一批相似查询」的采样：光照探针、体积雾、声学探针、烘焙光照。**先问：这些查询的同一条随机数能不能共享？**
2. **省下的不是「查询次数」，是「续走」——一个共享后缀的收益 = 它本来要花的几何查询数。** 所以「什么值得耦合」要用**成本**算：Gear 例子（更短的步合得更多，整体反而贵）是这条判据的直接反例。
3. **方差缩减有两个方向**：把 $X$ 估得更准（更多样本），或把 $X-Y$ 估得更准（更高 $\mathrm{Cov}$）。**GD 重建 + 耦合是同一枚硬币的两面**（这条在 [[Rendering Equation]] 侧的对应物是 Kettunen 2015 的 gradient-domain path tracing）。

**潜在（未验证）**：光照探针 / DDGI 的探针重定位与插值也可看作「相邻探针共享部分传输」；但该文无渲染、无 GPU 实现，**属推测，不入账**。

## Unreal Engine Relevance

无直接映射。最近的接触点是**离线烘焙与预计算**（WoS 系「不建体网格解 PDE」的论证，见 [[2026-10-30-Liao — From Walks to Skeletons A Reusable Transport Architecture|Walks to Skeletons]]）以及**光线追踪路径的梯度域重建**（GD 路径追踪在离线渲染器里有实现，Unreal 的实时管线没有）。

## Technology Evolution

```text
轴一（复用什么）：存值 → 存函数 → 存邻域 → 存图 → 存介质 → 存「联合分布」（2026 本篇）
轴二（谁来用）：  自己用 → 邻居借用（TtN） → 缓存给任意查询（BVC / WoP） → 一群游走共享一条后续
轴三（是否无偏）：离线截断（有偏） → 无偏；本篇每一步都保持条件边际（在线无偏）
```

**今天的增量在轴一的末端 + 轴二的最右端**：以前复用是「把东西存下来给别的人查」；今天是**「几条游走本来就是同一回事，让它们合体」**。

## Relationships

### Based On

- **Muller 1956** —— 在球面上跳；本页一切的基础（库外）。
- **[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney & Crane 2020]]** —— 无网格 MC 几何处理、BVH 查询、$\varepsilon$ 壳。
- **[[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Sawhney et al. 2023（Walk on Stars）]]** —— Neumann 边界的星形域（该族完整性的一部分；本文只在球/安全球上做）。
- **Kettunen et al. 2015**（Gradient-Domain Path Tracing）—— GD 重建：「估计差分」比「估计值」划算。
- **Thorisson 2000** —— coupling 理论专著；**Glasserman & Yao 1992** —— CRN。

### Extends

- **Zhou et al. 2026**（[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Grid-Free MC for Time-Dependent Diffusion]]）—— 同一位置跨时刻复用一条空间游走；本篇推到**不同空间起点 + 对齐共同时刻 $t_*$** 的时空柱耦合。
- **Lawler & Vermesi 2012** —— 两条布朗运动的球面出口最大耦合；本篇推广到 $s$ 条 + 残差部分匹配。
- **Huang et al. 2026（WoP）** —— 固定球面上的探针拟合；本篇是**在线无截断**的对照路线。
- **Czekanski et al. 2026（Talking to Neighbors）** —— 邻居重加权；本篇改成「合流共享后续」。
- **[[Maximal Coupling]]（★ 今日新建）** —— 概念页：最大耦合是什么、为什么「公共部分 $=\min$」、怎么用。

### Related

- **[[2026-10-30-Liao — From Walks to Skeletons A Reusable Transport Architecture|Walks to Skeletons]]** —— 同作者：把那次的轨迹编成 DAG；这篇让轨迹合流。**同一条「省几何查询」的路。**
- **[[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]]** —— 同作者：存介质预制件；本篇存联合分布。
- **[[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS]]** —— 同作者：把球换成相空间椭球。
- **[[ReSTIR]] / [[Reservoir Sampling]]** —— 「复用样本」在渲染侧的近亲；共享的判据是同一条（$n_{\mathrm{eff}}$、权重无偏）。
- **[[Linear Transport Theory]]** —— 同一套随机游走语言的另一边。

### Contrasts

- **与「缓存类方法」**（BVC / WoP / Walks to Skeletons / WoMM）：缓存把**结构**存下来，查询时还有读数成本且常有截断偏差；耦合**不改写任何单条路径的边际**，**无截断误差**，但只在**两两游走够近**时发生。**一个买「离线时间」，一个买「同时性」。**
- **与「独立采样」**：独立采样的好处是方差可加、并行无冲突；耦合的好处是协方差。**代价是调度**（Table 1 的 25% 节省在 Gear 上还不够付这个价）。
- **与 CRN**：CRN 只「同步方向」、不求合流；合流后**不再能同步**（作者明言在飞连接与 CRN 不相容）。

## Personal Knowledge State

Current Level: **Hard**

- **Easy**：为什么协方差越大差分越小（$\mathrm{Var}[X-Y]$ 三条式子展开）；什么是最大耦合（尽量让两个分布同点）；GD 重建为什么要「差分」。
- **Normal（今天补的）**：$h=\min_i p_i$ 是「公共部分」；$s>2$ 才能「部分匹配」；残差共享拒绝采样合法（$J$ 约掉）；Prop 3.2 的紧凑簇界与 $s$ 无关；$n_{\mathrm{eff}}$ 与位掩码互斥；A-最优分配与 $M(n)$。
- **Hard**：Doob $h$-变换给出条件占据密度 $K_B(x,z\mid y)$ 并落到单样本重要性估计 $\hat A_i$；$(1+\rho)/(1-\rho))^d$ 界的证明；时空柱盖上的 Bessel 展开 CDF；分支家庭树 ID 的独立性论证。

## Learning Value

1. **「边际固定，联合自由」** —— 这句话把「怎么采样」变成「怎么设计依赖」，可迁移到一切「同批相似查询」的采样。
2. **改进的判据永远是「收益 − 成本」**：Gear 的 $R$ vs $R/4$ 实验（更小的盘跑得更快，却因多走一步反而输）是最干净的一课。
3. **「差分的方差」是一个独立的目标函数** —— 它让 [[ReSTIR]] 式复用与 GD 重建在数学上合流（$\mathrm{Cov}$ 是唯一被奖励的量）。

## Visualization

![[Research/Files/Pictures/Liao 2026 — 图1 簇内最大耦合与残差分解.png]]
**读图**：三条概率密度曲线 $p_1,p_2,p_3$（横轴 = 出口角度）。**青色**是三条的共同部分 $h=\min p_i$ —— 落在这一块的提案三条全收；**橙色**是 $p_2-h$ 与 $p_3-h$ 仍重叠的部分 —— **全簇匹配失败后，2 和 3 仍能在这块共享同一个小出口**（$s>2$ 才有的机会）；**竖线 $H$** 是共享拒绝采样的阈值线，$H$ 同时低于两条曲线时，同一条 $H$ 就把同一个出口分给它们。**（图 1，Liao & Li 2026）**

![[Research/Files/Pictures/Liao 2026 — 图2 相继匹配的簇生长过程.png]]
**读图**：**虚线圆** = 会合区（安全球），**实线圆** = 这一次实际耦合用的盘。游走 1、2 在第一个盘上抽到同一出口（合并为 {1,2}），共享的续走再在下一个会合区与游走 3 耦合（{1,2,3}）。**看花括号**：一条续走承载的查询集合一路变大。**（图 2，Liao & Li 2026）**

![[Research/Files/Pictures/Liao 2026 — 图3 Clover 解析场的收敛与求解时间.png]]
**读图**：四面板。最左：精确场（128 查询）；左二：13 个首步盘（橙点为心）；右二：**WoP 的阶数 $L=2\to4\to8\to12$ 时 RMSE 从 $4.82$ 塌到 $0.0113\ (\times10^{-3})$**，12→24 几乎不变 —— 截断只是低阶的错；最右：等求解时间下 WoP（$L=12$）vs Coupled+GD —— 高预算才拉开（256M/512M target calls 时耦合赢 2.31× / 3.90×）。**（图 3，Liao & Li 2026）**

![[Research/Files/Pictures/Liao 2026 — 图4 Gear 热扩散的扫描增益.png]]
**读图**：左：Gear 精确热解的最早时刻（16 簇 × 4 位置）；中：**联合耦合（Joint）在 128 位置的扫描增益**（对时间复用）：时间间隔小（0.00015）时 2.31×，拉大到 0.09 掉到 0.97× —— 柱盖碰不上了；**per-time coupling 仍 1.69×，但它要为每个时刻单独付钱**；右：分支过程在 8 档分裂速率上的增益（对独立树），接近临界速率 47.87 的 99.75% 时从 3.48× 升到 4.98×（子树共享）。**（图 4，Liao & Li 2026）**

![[Research/Files/Pictures/Liao 2026 — 图5 Gear 耗时与重置策略及并发轮次.png]]
**读图**：左：Gear 的 CPU 时间（独立 / Replay / $R/4$ + replay / $R$ + replay）—— **$R$ 大盘把几何调用 2.68M → 2.28M，增益 3.55× → 4.29×**；中：32D 非凸网格上 4096 的 $\lambda$ 下「全局队列 + replay」1.47× vs 单独各 1.25×；右：Clover 在固定配额下 1 / 5 / 25 个并发轮次的 time×MSE —— **橙点（5 轮）最低**。**（图 5，Liao & Li 2026）**

![[Research/Files/Pictures/Liao 2026 — 图6 Arcade 长边跨簇相关性.png]]
**读图**：左：Arcade 的两层（**红** = 最相关的 34 对 Bays-1 长边，金 = 加热面板）；中：held-out pilot 上「全合格对（浅）vs 被选中对（深）」的平均相关 —— 选中的 0.403–0.538，其余 0.012–0.043；右：加了长边（+ Long edges）后 GD 重建的相对 RMSE 降 4.3–19.3%。**（图 6，Liao & Li 2026）**

## Notes

- **一句话出处**（§1）：*"such independence also leaves the spatial coherence among walks originating from distinct query points largely unexploited."*
- **和同作者前三篇的定位**：Skeletons 存「轨迹」、WoMM 存「介质」、WoGLS 换「算子」、本篇改「联合分布」。**四条轴正交**：存什么 / 解什么 / 哪个分布。
- **读「Prop 3.1」时别被吓到**：它不是「耦合会变差」的定理，而是「**局部最优的簇不一定靠扩张得到**」的反例；实践里用 $g_{\min}$ 门槛 + 得分器绕开（§3.4）。
- **一处容易误读的符号**：Algorithm 1 的「首轮」条件是 $\lvert J\rvert=s$（**不是**「第一轮」的时间意义）；它保证全簇匹配只在第一次提案时尝试。
- **`(1+ρ)/(1−ρ))^d` 的量级**：$d=3$、$\rho=0.5$ 时 $C_\rho=27$，界是 $4(26)=104$ 倍 $\min\mathrm{Var}$ —— **这个界松，但它是 $s$ 无关的**，用它来做「簇要紧凑」的论证足够。
- **与 [[Resampled Importance Sampling|RIS]] 的类比**：RIS 是把「采样」与「权重」分开（M 个候选挑 1 个）；这里是「出口」与「续走」分开（$s$ 个出口对 1 条续走）—— **同一类「把一次采样卖给多个查询」的结构，只是载体不同。**
