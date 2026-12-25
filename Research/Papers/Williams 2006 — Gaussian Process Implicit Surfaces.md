---
type: paper
title: "Gaussian Process Implicit Surfaces"
authors: ["Oliver Williams", "Andrew Fitzgibbon"]
year: 2006
published: "2006-06-13"
venue: "Gaussian Processes in Practice workshop, Bletchley Park, UK（2006-06-13）；微软研究院剑桥技术报告 / 会议论文，4 页 3 图"
url: "https://www.microsoft.com/en-us/research/wp-content/uploads/2007/04/gpc1.pdf"
doi: ""
code: ""
project_page: "https://www.microsoft.com/en-us/research/publication/gaussian-process-implicit-surfaces/"
category: ["geometry-processing", "implicit-surface", "gaussian-process", "surface-reconstruction", "stochastic-geometry", "classic"]
importance: A
historical_importance: 5
game_relevance: 2
production_readiness: "Research（2006 年研讨会论文，4 页；无代码；薄板样条协方差 + GP 后验的 n×n 矩阵求逆；无实时路径）"
user_level: Normal
status: unread
aliases: ["GPIS", "Gaussian Process Implicit Surface", "高斯过程隐式曲面", "Williams & Fitzgibbon 2006"]
tags: [gaussian-process, implicit-surface, geometry-processing, surface-reconstruction, stochastic-geometry, classic, thin-plate-spline]
---

# Williams & Fitzgibbon — Gaussian Process Implicit Surfaces (2006)

> **一句话定位**：**把「隐式曲面」从一个待拟合的标量函数，变成一个高斯过程的零水平集。** 薄板样条正则化 $\int(\nabla^\top\nabla f)^2$ 等价于一个 GP 先验（协方差是四阶微分算子的 Green 函数）；于是插值 / 重建从「解一个变分问题」变成「做 GP 回归」——不仅给均值曲面，还给**整族后验样本**与「某点落在曲面上的边缘似然」$P(x\in S_0)\equiv P(f(x)=0)$。**GPIS 这个词与这个对象从此有了名字；20 年后，[[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 的无偏透射率估计全部建在它上面。**

![[Research/Files/Pictures/Williams 2006 — 图1 二维等值线的GP后验样本与边缘似然.png]]
**读图**：(a) 初始二维点集：⊙ = 0（在曲线上）、▲ = +1、▼ = −1；实线 = 均值 $\mu(x)=0$ 的等值线，细曲线 = GP 后验的 5 个随机样本——**注意其中一些样本的拓扑与均值曲线不同**；(b) 薄板协方差下条件的均值 $\mu(x)$；(c) 灰度图 = 曲线边缘似然 $P(f(x)=0)$（曲面在多宽的不确定带里）。**「一族曲面 + 每个点的曲面置信度」是这张图给的全部新东西。**（Fig. 1，Williams & Fitzgibbon 2006）

## TL;DR

**输入**：$d$ 维空间里的隐式曲面 $S_0\triangleq\{x\in\mathbb R^d\mid f(x)=0\}$，以及少量「在曲面上（$t=0$）/ 在内（$t=+1$）/ 在外（$t=-1$）」的约束点。**做法**：把薄板样条能量 $E(f)=\int_\Omega(\nabla^\top\nabla f(x))^2dx$ 解释为 GP 先验的负对数（式 3–4）⇒ 协方差 $C=([D^2]^\top D^2)^{-1}=(D^4)^{-1}$ ⇒ 协方差函数是 $\partial_r^4 c(r)=\delta(r)$ 的 Green 函数（式 5）。1D 解 $c(r)=\frac{1}{12}(2|r|^3-3Rr^2+R^3)$（式 7）；2D / 3D 解为式 11a / 11b。然后就是标准 GP 回归：$\mu=C_{ux}^\top(C_{xx}+\sigma^2I)^{-1}t$、$Q=C_{uu}-C_{ux}^\top(C_{xx}+\sigma^2I)^{-1}C_{ux}$（式 9）。**建模能力与变分 / 径向基方法等价、与 SVM 隐式曲面结果相近，但多了有意义的概率解释；计算量与它们相同（都是 $n\times n$ 求逆）**——这是 2006 年一篇 4 页 workshop 论文的核心主张。今天它被引用的方式已经变了：不是当拟合工具，而是当「**随机几何 = 高斯场的零集**」这个对象定义（Seyb 2024 / Cui 2026 / Seyb 2026）。

- **公式**：$E(f)=\int(\nabla^\top\nabla f)^2dx$（式 2）；$E(f)=-\log P(f)+\text{const}=\int(D^2 f)^2dx$（式 3）；$C=(D^4)^{-1}$（式 4 后）；$\partial_r^4 c(r)=\delta(r)$（式 5）；1D $c(r)=\frac{1}{12}(2|r|^3-3Rr^2+R^3)$（式 7）；2D $c(r)=2r^2\log|r|-(1+2\log R)r^2+R^2$（式 11a）；3D $c(r)=2|r|^3+3Rr^2+R^3$（式 11b）；$\mu,Q$（式 9）；$P(x\in S_0)\equiv P(f(x)=0)$（式 12）。
- **两种协方差的对比（Fig. 2）**：薄板（式 7）在数据点外**按「最小化二阶导」外推**（回到数据点间的线性 / 平滑趋势）；平方指数 $e^{-\alpha\|u-v\|^2}$（$\alpha=2/10/100$）的均值插值光滑，但「紧支撑」使它**远离数据时回到先验均值 0**——高维里会造成不想要的几何（Fig. 2c；「最佳」 $\alpha=8$ 是试出来的）；平方指数还多一个**说不清的 length-scale 参数**（尽管它提供薄板没有的平滑度控制）。
- **数字**：1D 演示 $n=20$ 点、$\Omega=[-2,2]$、$\sigma^2=0.01$；2D 轮廓（Fig. 1，无噪声 $\sigma^2=0$）；3D blob = 15 曲面点 + 1 内点 + 8 外点（立方体排布），Stanford bunny = 800 曲面点 + 1 内点 + 80 外点球；用 marching cubes 渲染 $\mu=0$。
- **冷水**：4 页 workshop 论文；**没有定量评估**（只有 3 张示意 figure）；曲面法线没进模型（列为未来工作）；稀疏 GP 只列为未来工作（$n\times n$ 求逆，bunny 的 800 点尚可、大规模不行）；$P(f(x)=0)$ 在连续 GP 下其实是**密度**而不是概率（原文写法是 abuse of notation，读的时候要心里有数）；「与 SVM 相近」只是说法，没有对照表；薄板核的 $R$ 是域半径——换域就换协方差。
- **一句话关系**：它给了 [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui et al. 2026]] 被积的对象、给了 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 的 $F\sim\mathcal{GP}(\mu,k)$ 设定；而它自己只回答了「怎么用 GP 拟合一个隐式面」，**没回答「这个随机面的可见性 / 透射率怎么算」——那一半等了 20 年。**

## Problem

**隐式曲面**是视觉与图形里定义曲线 / 曲面的常用方式：光滑、可被已知几何约束、不需要特殊处理拓扑变化（Turk & O'Brien 1998）。给定标量函数 $f:\mathbb R^d\to\mathbb R$，$f(x)$ 穿过某值（如 0）的地方定义 $d-1$ 维流形：

$$S_0 \triangleq \{x\in\mathbb R^d\mid f(x)=0\}. \tag{1}$$

**已知**：变分隐式曲面（variational implicit surfaces）用薄板样条正则化 $\int(\nabla^\top\nabla f)^2dx$ 拟合，性质好、有几何直觉；**缺**：没有概率解释——给不出「这点的曲面有多不确定」「后验样本长什么样」「新点落在曲面上的可能性」。

**本文要补的就是这一块**：证明薄板样条正则化**等价于**一个 GP 先验（协方差可以解析求出），从而把隐式曲面放进 GP 回归的现成框架里——方差（不确定带）、后验样本、边缘似然全都免费。并展示 2D 曲线 / 3D 曲面上的效果。

## Historical Context

```text
1990  Wahba / 1995 Girosi-Jones-Poggio   薄板样条 / 正则化网络：变分正则化的谱系
1998  Turk & O'Brien                     变分隐式曲面（variational implicit surfaces）
2005  Schölkopf, Giesen & Spalinger     kernel methods for implicit surface modelling（SVM）
2006  ★ 本文                             GPIS：薄板样条正则化 = GP 先验；零集 = GP 的零水平集
       MacKay 1997 / Rasmussen & Williams 2006    GP 回归 / 稀疏近似工具箱
        ↓ （此后 18 年：GPIS 成为机器人 / 重建里「带不确定性的表面」的标准记号）
2024  Seyb, d'Eon, Bitterli, Jarosz      随机几何统一理论：GPIS 的零集 ↔ 微面 ↔ 参与介质
2025  Xu, Bitterli, d'Eon, Jarosz        稀疏卷积 GPIS（让 realization 可算）
2026  Zhou, Seyb, Zhao                   自适应射线行进（采样 realization 渲染）
2026  Cui, Xu, d'Eon, Jarosz              GPIS 当参与介质：Kac–Rice + 局部条件近似 → RTE
2026  ★ Seyb（今日前沿）                  无偏直接透射率：forced crossing + 奇偶界 + Lean 无闭式证明
```

**这条 20 年弧线的两端**：2006 年这篇把对象定义清楚（零集、协方差、后验、边缘似然），2026 年的 Seyb 把「给定这个对象，怎么**无偏地**算一条射线的透射率」回答完——中间 18 年是 GPIS 在重建 / 机器人里的默默使用，然后 2024–2026 突然变成图形学的随机几何线。

## Previous Work

1. **变分隐式曲面 / RBF**（Turk & O'Brien 1998；Girosi et al. 1995；Wahba 1990）：同一族薄板样条正则化，性质好；但没有概率语义。本文的 GP 视角**建模能力等价**，只多了解释、不加计算量（都要 $n\times n$ 求逆）。
2. **Kernel methods for implicit surface modelling**（Schölkopf, Giesen & Spalinger 2005，SVM 路线）：结果相近；本文声称 GP 的**边缘似然 / 方差**是它没有的。
3. **GP 回归**（MacKay 1997；Rasmussen & Williams 2006）：均值和协方差的预测公式直接来自这里（式 8–9）。本文的新东西是**为隐式曲面问题导出一个具体的核**（薄板样条核，式 7 / 11a / 11b）。
4. **隐式曲面的概率化**：把 $f$ 当随机场的零集——这正是后来所有 GPIS 工作的起点（Seyb 2024 等）。

## Core Idea

### ① 薄板样条正则化 = GP 先验

把能量当作概率，定义线性微分算子 $D$：

$$E(f) = -\log P(f) + \text{const} = \int_\Omega (D^2 f(x))^2 dx \tag{3}$$

把区域内的函数值记为向量 $f(\Omega)$：

$$-\log P(f(\Omega)) = f(\Omega)^\top [D^2]^\top D^2 f(\Omega) \tag{4}$$

这正是零均值多元高斯的负对数（差一个常数），协方差

$$C = \big([D^2]^\top D^2\big)^{-1} = (D^4)^{-1}.$$

**所以「最小化薄板能量」与「在 GP 先验下做最大后验」是同一件事**；$C$ 就是四阶微分算子的 Green 函数。

### ② 协方差函数就是 Green 函数

不靠在线矩阵求逆，直接解出 $c$。由 $D^4C=I$，即 $c(u,v)$ 满足

$$\int_\Omega D^4(u,w)\,c(w,v)\,dw = \delta(u-v)\ \Rightarrow\ \frac{\partial^4}{\partial r^4}c(r)=\delta(r),\qquad r\triangleq u-v \tag{5}$$

（$r=u-v$ 是为平稳性）。解为 $c(r)=\frac16|r|^3+a_3r^3+a_2r^2+a_1r+a_0$（式 6）；对称性 ⇒ 奇次项系数 $a_3=a_1=0$；正半定 + 域边界 $c(R)=0,\ c'(R)=0$（$R$ 为域内最大 $|r|$）⇒

$$c(r)=\frac{1}{12}\big(2|r|^3-3Rr^2+R^3\big) \tag{7}$$

**注意 $R$**：协方差依赖域半径——这不是平稳核的「长度尺度」，而是「域有多大」。把 $\Omega$ 换掉，核就跟着变。

### ③ GP 回归（式 8–9）

给定 $n$ 个带噪观测 $X\equiv\{x_i,\ t_i=f(x_i)+\epsilon_i\}$，$\epsilon_i\sim\mathcal N(0,\sigma^2)$，对新点 $U=\{u_j\}$ 的预测：

$$P(f(U)\mid X)=\mathcal N\big(f(U)\mid \mu,\ Q\big)$$

$$\mu = C_{ux}^\top (C_{xx}+\sigma^2I)^{-1}t,\qquad Q = C_{uu} - C_{ux}^\top (C_{xx}+\sigma^2I)^{-1}C_{ux} \tag{9}$$

其中 $C_{xx}=[c(x_i,x_j)]$、$C_{ux}=[c(u_i,x_j)]$、$C_{uu}=[c(u_i,u_j)]$。这些就是标准的 GP 预测公式；**曲面 = 均值 $\mu(x)$ 的零集**，**不确定带 = $\sqrt{Q_{ii}}$**。

### ④ 薄板 vs 平方指数：为什么不能用「更漂亮」的核（Fig. 2）

- **薄板核（式 7）**：$\Omega=[-2,2]$、$\sigma^2=0.01$、$n=20$ 时，均值「尽量最小化二阶导」（式 2），数据点外是线性 / 平滑延伸（Fig. 2a）。
- **平方指数核 $e^{-\alpha\|u-v\|^2}$**：$\alpha=2$（虚）/ 10（实）/ 100（点）；均值插值光滑，但核的紧支撑让均值**离开数据就回到先验均值 0**（Fig. 2b）。高维里这会造成不想要的几何效果（Fig. 2c：用平方指数拟合 Fig. 1 的点，最佳 $\alpha=8$ 是试出来的）；还多一个「nuisance length-scale」参数。
- **结论**：选薄板核不是因为它「更平滑」，而是因为它**没有要猜的长度尺度、且外推由能量决定**；代价是它提供不了平方指数那种平滑度控制（原文诚实承认）。

### ⑤ 2D 曲线 / 3D 曲面（式 10–11）

训练数据 $\{x_i,t_i\}$：在曲线上 $t_i=0$，另加 $\pm1$ 的点（内 / 外）。$d$ 维对应的 Green 方程：

$$(\nabla^\top\nabla)^2 c(r) = \delta(r) \tag{10}$$

（$r\triangleq\|u-v\|$），带边界约束的解为

$$2\text{D:}\quad c(r)=2r^2\log|r|-(1+2\log R)r^2+R^2 \tag{11a}$$

$$3\text{D:}\quad c(r)=2|r|^3+3Rr^2+R^3 \tag{11b}$$

预测公式与式 (9) 相同。**Fig. 1** 是 2D 无噪声（$\sigma^2=0$）的例子：不仅给均值曲线，还给 5 个后验样本（**有的样本拓扑与均值不同**——这是「概率化」的直接好处），以及边缘似然 $P(f(x)=0)$ 的灰度图。**Fig. 3** 是 3D：简单 blob（15 曲面 + 1 内 + 8 外）与 Stanford bunny（800 曲面 + 1 内 + 80 外球），用 marching cubes 渲 $\mu=0$。

### ⑥ 「某点在曲面上」的概率

$$P(x\in S_0) \equiv P(f(x)=0) \tag{12}$$

原文给的用途：视觉跟踪 [Blake & Isard 1998] 等需要「点落在未知曲面上的可能性」的应用（Fig. 1c）。

> **读法提醒**：对连续分布的 GP，单个点上 $P(f(x)=0)$ 严格说是 0；Fig. 1c 画的是 $f(x)$ 的**密度在 0 处**的取值（边缘似然），不是一个真正的概率。原文用「$\equiv$」写是 2006 年的习惯简写——**读后续论文时注意它们怎么定义**（GPIS 线的后续工作都把它当密度 / 用 Kac–Rice 处理穿越，[[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui 2026]] 与 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 的「概率」都是路径级事件）。

## Technical Approach

这是一篇 4 页的 workshop paper，没有「实验」章节；证据是三张图 + 与变分 / SVM 方法的定性对比：

| 图 | 内容 | 设置 |
|---|---|---|
| Fig. 1 | 2D 轮廓：后验样本 / 均值 / 边缘似然灰度 | 初始点集 ⊙ 在曲线、▲=+1、▼=−1；无噪声 $\sigma^2=0$；薄板协方差 |
| Fig. 2 | 薄板 vs 平方指数 | 1D，$n=20$，$\Omega=[-2,2]$，$\sigma^2=0.01$；SE 核 $\alpha=2/10/100$，Fig. 1 点上的「最佳」$\alpha=8$ |
| Fig. 3 | 3D 曲面（marching cubes 渲 $\mu=0$） | (a) blob：15 曲面 + 1 内 + 8 外；(b) Stanford bunny：800 曲面 + 1 内 + 80 外（球） |

**核心机制（为什么成立）**：薄板能量只依赖二阶导（$\nabla^\top\nabla f$）的平方积分 ⇒ 零均值高斯先验的相关由四阶算子的逆给出 ⇒ 协方差是分片多项式（1D 三次 / 2D $r^2\log r$ / 3D 三次）。**没有需要学习的参数**（除噪声 $\sigma^2$），也没有 length-scale；$R$ 是域半径。预测只需一次 $n\times n$ 求逆，与变分 / RBF 方法同价。

## Key Contribution

1. **GPIS 的定义**：把隐式曲面定义为高斯过程的零水平集 $S_0=\{x\mid f(x)=0\}$、$f\sim\mathcal{GP}(0,c)$；$c$ 由薄板样条正则化导出（式 5–7、10–11）。
2. **一套完整的概率语义**：后验均值曲面 $\mu=0$、点wise 方差 $Q$、后验样本（可不同拓扑）、边缘似然 $P(f(x)=0)$（式 12）——其中**后验样本**与**点的曲面似然**是变分 / SVM 路线没有的。
3. **薄板核与平方指数的对比**：证明薄板核在高维外推上更合适（不回到先验零、无 length-scale 猜测）；也诚实指出它缺少平滑度控制。
4. **2D / 3D 的完整推导与演示**：式 11a / 11b + 2D 轮廓 + 3D blob / bunny；把「隐式曲面拟合」变成「GP 回归」的一次示范。
5. **为 20 年后的随机几何渲染线提供了对象**（当时不可能预见）：Seyb 2024 把 GPIS 当微面 / 介质的统一表示；Cui 2026 用 Kac–Rice 从 GP 统计推 RTE；Seyb 2026 直接估计透射率。

## Why It Works

1. **正则化 ↔ 先验的对偶**：任何形如 $\int(Df)^2$ 的能量都是某个高斯先验的负对数（这里是 $D=\nabla^\top\nabla$）；能量越小 = 先验概率越大。所以变分方法的最优解 = GP 的 MAP / 均值——**数学上没有新东西，新的只是解释**。
2. **零集不需要「填满空间」**：$f$ 在曲面外没有物理意义，但 GP 先验给整个 $\mathbb R^d$ 一个平滑分布；只要约束点（曲面 0、内 +1、外 −1）把符号定住，$\mu=0$ 的等值面就被夹在中间。「内 / 外」的标签是**符号约束**，不是距离回归。
3. **为什么后验样本会有不同拓扑**：GP 后验在每个点仍是不确定的（方差 $Q$）；样本之间的曲面可以合并 / 分裂——这既是「不确定性」的直观，也是后来「随机几何 / 概率可见性」问题的源头：**你渲染的到底是哪一个零集？**（Seyb 2026 的回答是：不渲染某一个，而是直接**平均**掉所有 realization。）
4. **为什么 2D 核有 $\log$**：二维双调和方程的基本解是 $r^2\log r$（薄板弯曲 / 流体的经典结果）；1D 与 3D 分别是 $|r|^3$ 型。边界条件 $c(R)=0,c'(R)=0$ 把多项式常数定死，保证正半定。
5. **为什么计算量「没有额外开销」**：GP 均值 / 协方差都是同一个 $n\times n$ 矩阵的逆（式 9），与 RBF 插值相同；方差只需要再多一个 $C_{uu}-C_{ux}^\top(\cdot)C_{ux}$。

## Limitations

- **4 页 workshop paper，无定量评估**：没有误差指标、没有运行时间表、没有与 RBF / SVM 的数值对照（「equal modelling power」「similar results」都是断言）。
- **没有法线约束**：只用 0 / ±1 的点标签；曲面法线（梯度方向）没进模型——作者列为未来工作（i）。后续 GPIS 工作补（如梯度 / 法线观测对应协方差的导数）。
- **没有稀疏化**：$n\times n$ 求逆；作者列为未来工作（ii）稀疏 GP 近似 [Quiñonero-Candela & Rasmussen 2005]。bunny 的 800 点可以，但大规模（数万点）不可行。
- **$P(f(x)=0)$ 是密度不是概率**：式 (12) 的写法严格说只能当边缘密度；而且它没有给「穿越 / 可见性」的概率——那是 2026 年 Seyb 的工作。
- **核依赖域半径 $R$**：不是平稳的「长度尺度」，换域就要重设 $R$（式 7 / 11a / 11b 里的 $R$）。区域形状也必须是球 / 简化域。
- **没有概率校准**：没有验证「$Q$ 的 95% 带是否真的覆盖 95% 的曲面」；后续工作才发现局部条件近似等误差。
- **$n=20$ 的 1D、$n=15+9$ 的 blob、$n=800+81$ 的 bunny**：全是小规模玩具；没有噪声鲁棒性实验，也没有稀疏 / 离群点讨论。

## Game Development Relevance

- **直接落地？没有。** 这是 2006 年的纯几何建模论文；没有代码、没有实时算法、没有 GPU 实现。
- **它给游戏研发的间接资产**：
  1. **「概率化几何」的入门样本**：隐式曲面 + 后验方差 + 后验样本，「曲面在哪」与「曲面有多不确定」一起给。今天做三维重建 / 生成式资产 / LOD 滤波的人，迟早要面对「不确定的几何」——GPIS 是最干净的形式化。
  2. **符号约束代替距离回归**：用 0 / ±1 标签拟合零集，而不是回归有符号距离；这避免了「距离场必须在远处线性」的假设，也让「内 / 外」成为显式的数据。
  3. **一个具体的坑**：平方指数核的「远离数据回到 0」在高维会切掉几何（Fig. 2c）——选核时要注意外推行为；薄板核的 $R$ 也不是万能（域依赖）。
- **对今天的实时渲染**：不适用；但「随机几何的平均结果 ≠ 某一个 realization」这个观念，在 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 里变成了「**直接估计透射率而不是采样 realization**」——那是游戏渲染人更该读的那半。

## Unreal Engine Relevance

- **没有直接映射。** UE 没有 GPIS 表示、没有 GP 回归节点、没有概率曲面的材质系统；GPIS 不在引擎资产格式里。
- **可类比的位置**：Nanite / Lumen 用确定性的隐式 / 网格表示，LOD / 滤波会把硬表面变成体积效应；但那不是 GPIS。若要做研究原型，只能在 CPU 离线工具里按式 (9) 建 $n\times n$ 矩阵求解，或等待后续 Sparse GP 实现（Xu 2025 稀疏卷积 / Zhou 2026 自适应行进 / [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]]）——这些也不在 UE 内。
- **不建议**把本文当作 UE 侧技术选项；它的位置是 [[Participating Media]] / [[Microfacet Theory]] 的「随机几何」历史链的起点。

## Technology Evolution

```text
1990  Wahba / 1998 Turk & O'Brien     薄板样条 / 变分隐式曲面
2005  Schölkopf et al.                SVM 隐式曲面
2006  ★ 本文                          GPIS = 高斯过程的零水平集（薄板核；后验样本；边缘似然）
2016  Heitz et al. / Dupuy et al.     微面 / SGGX（方向分布与体积的随机几何）
2024  Seyb, d'Eon, Bitterli, Jarosz   统一随机几何：GPIS 的零集 ↔ 微面 ↔ 参与介质
2025  Xu, Bitterli, d'Eon, Jarosz      稀疏卷积 GPIS：让 realization 可算
2026  Zhou, Seyb, Zhao                自适应射线行进：采 realization 的渲染
2026  Cui, Xu, d'Eon, Jarosz           GPIS as participating media（Kac–Rice + 局部消光）
2026  ★ Seyb                           无偏直接透射率：forced crossing + 奇偶界 + Lean 无闭式
```

**没变的那一句**：**「曲面是高斯过程的零集」**（本文 2006）→ 所有后续工作都沿用 $F\sim\mathcal{GP}(\mu,k)$、$F>0$ 自由空间这个设定。**变的是**：从「拟合均值曲面」→「渲染所有 realization 的平均光传输」（2024–2026）；从「点上的边缘似然」→「整条射线的保正概率」（Seyb 2026）。

## Relationships

### Based On

- **薄板样条 / 正则化网络**（Wahba 1990；Girosi, Jones & Poggio 1995）—— 能量 $\int(\nabla^\top\nabla f)^2$ 与四阶 Green 函数。
- **GP 回归**（MacKay 1997；Rasmussen & Williams 2006）—— 式 (8)–(9) 的预测公式。
- **变分隐式曲面**（Turk & O'Brien 1998）—— 隐式曲面作为光滑、拓扑自由、可被几何约束的表示。
- **Kernel implicit surfaces**（Schölkopf et al. 2005）—— 同期的 SVM 路线；本文的对照对象。

### Extends

- 变分隐式曲面 → **概率隐式曲面**：多了 $Q$、后验样本、边缘似然；建模能力等价、计算量等价。
- [[Surface Reconstruction]] / [[Screened Poisson Equation]] / [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] / [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] —— 同一类「隐式面从点云 / 定向点重建」的问题：泊松系是**确定性**的指示函数 / SDF 重建；GPIS 是**概率**的零集。二者对「内 / 外」的处理不同：泊松用定向法线的通量，GPIS 用符号标签的点约束。
- [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026（今日前沿）]] —— 直接把本文的对象变成渲染量：$T_{\text{free}}(L)=P[X(t)>0\ \forall t\in[0,L]\mid X(0)>0]$；本文只给了点上的边缘似然，Seyb 给了整条射线的无偏估计与「无闭式」的 Lean 证明。

### Contrasts

- **变分 / RBF 隐式曲面（Turk & O'Brien 1998）**：同一个能量、同一个 $n\times n$ 求解；**没有**方差 / 后验样本 / 似然——本文的新东西。
- **SVM 隐式曲面（Schölkopf et al. 2005）**：结果相近；GP 多的是概率语义（本文断言，未给数值对照）。
- **平方指数核 GP**（Fig. 2b / 2c）：更光滑、有 length-scale 可调，但**远离数据回 0** ⇒ 高维几何被切掉；薄板核外推更好、不需要调尺度。
- **泊松曲面重建（Kazhdan 2006 / 2013）**：确定性、可大规模（八叉树 / FFT / 筛泊松），用定向法线；GPIS 概率化但 $O(n^3)$、只用点标签。
- **「先采样 realization 再渲染」（Seyb 2024 / Zhou 2026）**：把 GPIS 当几何采样；Seyb 2026 直接估计期望——**与本文「均值曲面」的哲学区别**是：本文只给一条均值曲面，Seyb 给「所有 realization 的平均光传输」。

### Related

- [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui et al. 2026]] —— 库内的 GPIS 论文（9-16 入库）：用 Kac–Rice + 局部条件近似从 GP 统计推 RTE 参数；其 Historical Context 把这条线的四连（Seyb 2024 → Xu 2025 → Zhou 2026 → Cui 2026）列全。**今天补上了这条线的起点（2006）与最新端（Seyb 2026）。**
- [[Participating Media]] / [[Linear Transport Theory]] / [[Microfacet Theory]] —— 三条概念线都已有 GPIS 2026 / Seyb 2024 的引用；今日在这三页补「GPIS 作为概率零集」一段与两篇新论文的链接。
- [[Generalized Winding Number]] / [[Normal Orientation]] / [[Voxelization]] / [[Surface Reconstruction]] —— 同一批「从点云到曲面 / 内外判定」的几何处理主题；GPIS 是其中唯一概率化的。
- [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] —— 20 年后的直接下游（见上）。
- [[Physically Based Rendering]] / [[Rendering Equation]] —— 渲染侧的透射率 / 体积渲染背景。
- [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency|Xiong 2026]] / [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]] —— 本周的「符号 / 穿越 / 内外」主题邻居：GPIS 用符号标签定义内外，Seyb 2026 用穿越计数定义透射率。

### Followed By

- **GPIS 在重建 / 机器人里的使用**（本文之后 18 年，库内未系统收录）：用 GP 后验的方差做主动建模 / 抓取规划 / 建图；用梯度观测补法线约束；稀疏 GP 近似（FITC / 诱导点）——库内只有 [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui 2026]] 的二手转述。
- **随机几何渲染线**：Seyb et al. 2024（统一理论）→ Xu et al. 2025（稀疏卷积）→ Zhou et al. 2026（自适应行进）→ Aguerre 2026（realization 缓存）→ Cui et al. 2026（参与介质 / 局部消光）→ [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]]（无偏透射率）。**这条线的每一篇都以本文为对象定义的源头**（Seyb 2026 明确引 [Williams and Fitzgibbon 2006]）。

## Personal Knowledge State

`Normal`。

**Easy 入口**：隐式曲面 = 标量函数的零等值面（$f(x)=0$）；高斯过程回归 = 用核函数 + 数据做平滑插值 + 给不确定带；薄板样条 = 「最小化弯曲能量」的平滑样条。

**Normal 的核心是三条**：

1. **薄板样条正则化 = GP 先验**：$E(f)=\int(\nabla^\top\nabla f)^2dx$ ⇔ 零均值 GP 的负对数；协方差 $C=(D^4)^{-1}$ 即 $\partial_r^4 c=\delta$ 的 Green 函数。1D / 2D / 3D 解是分片多项式（式 7 / 11a / 11b）。
2. **曲面 = GP 后验均值 $\mu(x)=0$**；$\mu=C_{ux}^\top(C_{xx}+\sigma^2I)^{-1}t$、$Q=C_{uu}-C_{ux}^\top(\cdot)^{-1}C_{ux}$；$Q$ 给不确定带，后验样本可拓扑不同。
3. **为什么不用平方指数核**：数据外回先验均值 0（高维切几何）；薄板核的最小化二阶导外推更合理、无 length-scale；代价是无平滑度控制、$R$ 依赖域。

**Hard**：

- 式 (4)→(5)：为什么 $\int D^4(u,w)c(w,v)dw=\delta(u-v)$ 与 $C=(D^4)^{-1}$ 是矩阵等式的连续版本；$c(R)=0,c'(R)=0$ 如何定出 $a_0,a_2$。
- 2D 的 $2r^2\log|r|$ 是怎么解双调和方程的；3D 的 $2|r|^3+3Rr^2+R^3$ 的符号为什么是正的（注意 1D 式 7 有负的 $-3Rr^2$，2D 有负的 $-(1+2\log R)r^2$——不是同一形式）。
- $P(x\in S_0)\equiv P(f(x)=0)$ 的严格含义 = 边缘密度在 0 处；为什么在连续 GP 下不能当概率；后续 Cui / Seyb 如何用路径事件与 Kac–Rice 处理。
- 「后验样本拓扑不同」在数学上意味着什么（均值曲面的拓扑不是唯一 / 不是必然）；为什么这对渲染意味着「要平均掉 realization」。

## Learning Value

- **对做几何 / 重建的人**：把「符号标签（0 / ±1）+ GP 后验」当作**概率隐式曲面**的最简基线。今天看到任何「不确定性几何」的方案，都能问一句：它和 GPIS 比，是表示更强，还是只是更便宜？
- **对做渲染的人**：读 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 之前先看这一页——它的 $F\sim\mathcal{GP}(\mu,k)$、零集、自由空间约定（$F>0$）都来自这里。**「一个曲面」与「一族曲面」的差别，就是后面 20 年随机几何渲染的全部问题。**
- **对做方法的人**：这是一篇「**把一个已有的数值方法重新解释成概率模型**」的范文：不改算法（同一个 $n\times n$ 求逆），只改解释；一旦变成概率模型，方差、样本、似然全成了新的输出。这种「重新解释」常常比「新算法」更长寿——20 年后的 Seyb 2026 引用的不是任何变分方法的改进，而是这篇的定义。

## Visualization

![[Research/Files/Pictures/Williams 2006 — 图1 二维等值线的GP后验样本与边缘似然.png]]
**读图**：(a) 2D 点集（⊙ = 0、▲ = +1、▼ = −1）、均值等值线与 5 个 GP 后验样本（有的拓扑不同）；(b) 薄板协方差下的均值曲面；(c) 灰度 = 曲线边缘似然 $P(f(x)=0)$。**「一族曲面 + 曲面置信度」的首次可视化。**（Fig. 1，Williams & Fitzgibbon 2006）

![[Research/Files/Pictures/Williams 2006 — 图2 薄板协方差与平方指数协方差对比.png]]
**读图**：(a) 薄板核的均值（实线）+ 3 s.d. 误差带（阴影），均值尽量最小化二阶导；(b) 平方指数 $e^{-\alpha\|u-v\|^2}$ 在 $\alpha=2$（虚）/ 10（实）/ 100（点）的预测，误差带对应 $\alpha=10$：离开数据即回 0；(c) 平方指数核拟合 Fig. 1 的曲线（「最佳」$\alpha=8$）。**为什么薄板核更适合隐式曲面。**（Fig. 2，Williams & Fitzgibbon 2006）

![[Research/Files/Pictures/Williams 2006 — 图3 三维隐式曲面 blob 与 Stanford bunny.png]]
**读图**：3D 均值曲面 $\mu(x)=0$ 用 marching cubes 渲成高分辨率多边形网格：(a) 简单 blob = 15 个曲面点 + 1 个内点（+1）+ 8 个外点（−1，立方体排布）；(b) Stanford bunny 两个视角 = 800 个曲面点 + 1 个内点 + 80 个外点（球）。**「符号标签定住零集」在 3D 的直接演示。**（Fig. 3，Williams & Fitzgibbon 2006）

## Notes

- **入库日期 2026-12-25（周四）**；来源：Microsoft Research 官方 PDF（`https://www.microsoft.com/en-us/research/wp-content/uploads/2007/04/gpc1.pdf`，2,409,848 B；已存 `Research/Files/PDF/Williams 2006 - Gaussian Process Implicit Surfaces.pdf`）；4 页 3 图；无代码；引用格式：O. Williams and A. Fitzgibbon, "Gaussian Process Implicit Surfaces," *Gaussian Processes in Practice workshop*, Bletchley Park, UK, 13 June 2006（微软研究院剑桥）。
- **为什么是这篇**：今日前沿 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 的第一条引用就是 `[Williams and Fitzgibbon 2006]`；库内在 9-16 已入库 [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui 2026]]（GPIS 当参与介质），却一直没有 GPIS 定义本身的页面——`grep -ril "fitzgibbon" Research` 入库前 **0 命中**。**前沿 + 经典 + 新概念 [[Gaussian Process Implicit Surfaces]]（第 104 个）在同一天闭合 20 年弧线。**
- **图的取舍**：3 张原图全部从 PDF 矢量高分辨率裁剪（zoom 4）并做文字切断检查；`Research/Files/Pictures/Williams 2006 — 图*.png`。
- **与今日前沿的直系关系**：Seyb 2026 的「GPIS = 零集 of $F\sim\mathcal{GP}(\mu,k)$，$F>0$ 自由空间、射线上的限制是 1D 高斯过程、$T_{\text{free}}(L)=P[X(t)>0\ \forall t\mid X(0)>0]$」全部以本文为源头；本文只给**点上的** $P(f(x)=0)$（且是密度），Seyb 给**路径上的**保正概率的无偏估计。**本文的 Fig. 1a「后验样本」正是 Seyb 2026 要平均掉的「realization」。**
- **读法提醒**：① 式 (12) 的 $P(f(x)=0)$ 在连续 GP 下是 0，Fig. 1c 实际是密度 $p_{f(x)}(0)$；② 「薄板核与平方指数核」的对比不是「谁更准」，是「外推行为 / 要不要调 length-scale」的取舍；③ 薄板核依赖域半径 $R$（式 7 / 11a / 11b），换域要重设；④ 这是一篇 4 页 workshop paper，没有实验数字，引用时别声称它有「定量比较」。
- **术语**：GPIS（Gaussian process implicit surface）、thin-plate spline covariance（式 7 / 11a / 11b）、$S_0\triangleq\{x\mid f(x)=0\}$、marginal likelihood $P(f(x)=0)$、后验样本 / 后验方差（$Q$）、marching cubes。
- **未建页的邻居（记名）**：Turk & O'Brien 1998（Variational Implicit Surfaces）、Schölkopf, Giesen & Spalinger 2005（Kernel Methods for Implicit Surface Modelling）、Girosi, Jones & Poggio 1995、Wahba 1990、MacKay 1997、Rasmussen & Williams 2006（GPML 教材）、Quiñonero-Candela & Rasmussen 2005（稀疏近似）、Blake & Isard 1998（Active Contours）、Seyb et al. 2024、Xu et al. 2025、Zhou et al. 2026、Aguerre 2026。
- **本页是第 302 篇论文笔记**（12-24 的 Wolfe 2022 是第 300、今日前沿 Seyb 2026 是第 301）；今日同时新建第 104 个概念 [[Gaussian Process Implicit Surfaces]]。
- **一条未追的线**：GPIS 在机器人 / 主动感知里的 18 年使用史（建图、抓取、不确定性驱动的视角选择）——库内没有收录；若以后遇到「probabilistic surface / active reconstruction」类论文可从此页回挂。
