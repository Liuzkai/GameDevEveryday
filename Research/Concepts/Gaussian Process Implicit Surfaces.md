---
type: concept
title: "Gaussian Process Implicit Surfaces"
user_level: Normal
aliases: ["GPIS", "Gaussian Process Implicit Surface", "高斯过程隐式曲面", "GPIS 透射率"]
prerequisites: ["[[Surface Reconstruction]]", "[[Rendering Equation]]", "[[Participating Media]]"]
first_introduced: "Williams & Fitzgibbon 2006（Gaussian Processes in Practice workshop）"
tags: [geometry-processing, implicit-surface, gaussian-process, stochastic-geometry, rendering, transmittance, participating-media]
---

# Gaussian Process Implicit Surfaces

## Definition

**GPIS（高斯过程隐式曲面）= 一个高斯随机场 $F\sim\mathcal{GP}(\mu,k)$ 的零水平集**：

$$S_0 = \{x\in\mathbb R^d \mid F(x)=0\}.$$

约定 $F>0$ 为**自由空间**（free space）。GP 的每一次采样（realization）给出一张可能的曲面；$F$ 的均值与协方差可以是任意（平稳 / 非平稳），所以 GPIS 能连续地表达从**硬表面**（方差→0 的极限）、**微面 / 薄片**到**参与介质**的一整条谱系（Seyb et al. 2024）。

> 本页的读法：**GPIS 的「值」不是一个标量函数，而是一个随机场**。因此它有两类问题：① 怎么从数据**拟合**它（2006–2010 年代的重建 / 机器人线）；② 给定它，怎么**渲染**它——一条射线的透射率 $T$ 是「整段都不碰零集」的概率，不是 $e^{-\sigma_t L}$（2024–2026 的随机几何渲染线，今日 Seyb 2026 的正题）。

## Core Principle

### ① 定义（Williams & Fitzgibbon 2006）

- **来源**：薄板样条正则化 $E(f)=\int_\Omega(\nabla^\top\nabla f)^2dx$ 等价于一个零均值 GP 先验（负对数 = 能量 + const）；协方差是四阶算子的 Green 函数：$\partial_r^4 c(r)=\delta(r)$。
- **核**（依赖域半径 $R$，不是 length-scale）：
  - 1D：$c(r)=\frac{1}{12}(2|r|^3-3Rr^2+R^3)$；
  - 2D：$c(r)=2r^2\log|r|-(1+2\log R)r^2+R^2$；
  - 3D：$c(r)=2|r|^3+3Rr^2+R^3$。
- **后验**：$\mu=C_{ux}^\top(C_{xx}+\sigma^2I)^{-1}t$、$Q=C_{uu}-C_{ux}^\top(C_{xx}+\sigma^2I)^{-1}C_{ux}$；均值 $\mu(x)=0$ 的等值面即曲面，$\sqrt{Q_{ii}}$ 是它的不确定带。训练标签是**符号**：曲面上 $t_i=0$、内部 $+1$、外部 $-1$。
- **两个概率输出**：后验样本（可不同拓扑，Fig. 1a）；「某点落在曲面上」的边缘似然 $P(f(x)=0)$（严格说是密度，式 12 的写法是 abuse of notation）。
- **为什么不选平方指数核**：远离数据时均值回先验 0 ⇒ 高维几何被切掉；薄板核外推由「最小化二阶导」决定。代价：没有平滑度控制参数。

### ② 从「拟合」到「随机几何」（Seyb et al. 2024 → 2026）

- **统一对象**：GPIS 的零集同时概括硬表面、微面法线分布（NDF）、参与介质，以及「滤波 / LOD 后的中间态」——这是经典「表面 vs 介质」二分法里缺的连续体。
- **渲染的两条路**：
  1. **采样 realization**（Seyb 2024；Xu 2025 稀疏卷积让每条 realization 更便宜；Zhou 2026 自适应射线行进；Aguerre 2026 缓存单条 realization 到 GPU）：沿射线采样场值、找首次穿越——等价于**径长估计器（0/1）**，站点之间穿过去又回来就漏掉 ⇒ **有偏**。
  2. **解析成介质 / 直接估概率**：Cui et al. 2026 用 Kac–Rice 水平穿越公式 + 局部条件近似推出消光系数 $\sigma_t$ 等 RTE 参数（realization-free），**但 $\sigma_t$ 是局部近似**；Seyb 2026 放弃「成介质」，直接对**连续射线**的透射率构造无偏估计器。
- **一句话**：**GPIS 的渲染要的是「所有 realization 上的平均光传输」，而不是某一条 realization**——这是它与普通隐式曲面（单条 $\mu=0$）的根本区别。

### ③ 透射率 = 保正概率，不是指数（Seyb 2026，附录 A）

- 对射线 $\mathbf x+t\boldsymbol\omega$，$X(t)=F(\mathbf x+t\boldsymbol\omega)$ 是 1D 高斯过程。
  - 自由空间出发：$T_{\text{free}}(L)=P[X(t)>0\ \forall t\in[0,L]\mid X(0)>0]$；
  - 表面出发：$T_{\text{surf}}(L\mid\mathcal I)=P[X(t)>0\ \forall t\in(0,L]\mid\mathcal I]$（$\mathcal I$ 含 $X(0)=0$）。
- **为什么不是 $e^{-\sigma_t L}$**：指数律需要**独立**散射体；GPIS 沿射线相关——一条一直保持净空的射线会告诉你前方的场。$T$ 是**保正概率（persistence probability）**。
- **没有闭式（Lean 4 机器验证）**：
  - 平方指数核 $e^{-h^2/2}$ 与 $\cosh(h/2)^{-\alpha}$（$\alpha$ 正有理 $\ne1$）：$T$ **不是微分代数函数**（不存在非零多项式微分方程）；
  - Matérn 5/2：$T$ 与 $T'$ 都不是初等表达式（算术 + exp/log + 代数根），$T$ 不满足多项式系数线性 ODE，也不满足一阶多项式方程；更高阶非线性是否满足**仍开放**；
  - 长射线衰减率：$0.21\le\theta_{\text{Mat}}\le0.375$（Slepian 不等式夹逼，$\operatorname{sech}$ 过程的 $\theta=3/8$ 是唯一已知率）。
- **同 $E N$ 不同 $T$**：局部消光 $e^{-E N}$ 只用期望穿越数；Table 4 两条射线 $E N=0.914$ 却 $T\in[0.401,0.405]$ vs $[0.224,0.228]$——穿越**怎么排列**决定遮不遮光（奇偶界 $T_{lo}=1-(E N+P[N\text{ odd}])/2$ 给出解释）。

### ④ 估计器家族（今天怎么渲染 GPIS）

| 估计器 | 样本 / 输出 | 偏差 | 适用 |
|---|---|---|---|
| 固定步长行进（Seyb 2024 发布版） | 0/1 | 有偏（站点间穿越 + **漏测远端点**；步长 0.25 羽流多放约 11 pp 背景光） | 便宜、离线基线 |
| 自适应行进（Zhou 2026） | 0/1 | 端点测了、偏差 <10⁻³ | 通用基线 |
| 网格联合符号积分（Sellán & Jacobson 2023） | 象限概率 | 网格内无偏、网格间漏穿越 ⇒ 有偏 | 短段 / 小预算 |
| 首次到达积分（Durbin 1985；Seyb 2024） | 数值积分 | 最准的传统模型 | 重复查询（建表） |
| 局部消光 / RTE（Cui 2026） | $e^{-\int\sigma_t}$ | 模型偏（三场景 RMSE 4.0–5.3×10⁻³；长段至少 $e^{0.026L}$ 高估） | 可直接进标准体积渲染器 |
| **强制穿越（Seyb 2026）** | **两值 $U_0$ / $U_0-B$** | **无偏**（中心化场，有限 $E N$） | 短段（$L\lesssim12$）；$L\gtrsim12$ 二值更好 |
| **奇偶界（Seyb 2026）** | 闭式 $1-(Lv+\theta(L))/(2\pi)$ | 确定性**下界**（$N\le2$ 精确） | 零采样近似（羽流 0.015 s/帧） |

- **强制穿越三件套**：三站点闭式净空 $U_0$（式 3，控制变量）+ Rice 公式闭合残差总量 $B=M/p$（式 5、7）+ 按 $q_i/M$ 选单元、抽 $+, -, +$ 三元组、测前缀；$\operatorname{Var}Z=d(B-d)\le B^2/4$；短段 $\operatorname{Var}=O(L^6)$（Matérn 5/2 精确 $L^{15/2}$）。
- **表面出发**：Matérn 5/2 的 Slepian 表示 $X(t)=a(t)S+R(t)$、$a(t)=t(1+t)e^{-t}$ ⇒ 对发射斜率 $S$ 的尾概率闭式积分；Renewal / Renewal+ 记忆模型决定 $S$ 的分布（保留法线 vs 完整梯度）。

### ⑤ 它今天在引擎里的位置

- **不在**实时引擎里：CPU 参考实现、单核 Xeon；1536×864 的 forced 帧 15.9 s；无公开代码。
- **研究价值**：① 「概率可见性 / 相关随机几何不能用指数律」的最干净样本；② 「直接估计概率 vs 采样 realization」的估计量设计模板；③ 三维重建 / 生成式资产 / LOD 滤波下「不确定几何」的表示。

## Prerequisites

- [[Surface Reconstruction]] —— 隐式曲面 / 零水平集 / 符号场的基本概念；GPIS 是它的概率版。
- [[Rendering Equation]] —— 透射率在渲染方程里的位置；体积渲染的估计器（径长、比值跟踪、无偏行进）。
- [[Participating Media]] —— 透射率 $e^{-\sigma_t L}$ 的经典来源；理解「为什么 GPIS 不是介质」需要先知道独立散射体假设。
- 概率论基础：高斯过程（均值 / 协方差 / 后验）、高斯随机变量的正交 / 联合分布、Rice 水平穿越公式（理解即可）；薄板样条 / 双调和方程。

## Historical Evolution

```text
1990  Wahba / 1995 Girosi-Jones-Poggio   薄板样条 / 正则化网络
1998  Turk & O'Brien                     变分隐式曲面
2005  Schölkopf, Giesen & Spalinger       kernel methods for implicit surface（SVM）
2006  ★ Williams & Fitzgibbon            GPIS：薄板正则化 = GP 先验；零集 = GP 的零水平集
2016  Heitz et al. / Dupuy et al.         微面理论 / SGGX（方向分布与随机几何）
2024  ★ Seyb, d'Eon, Bitterli, Jarosz     统一随机几何：GPIS 零集 ↔ 微面 ↔ 参与介质；采样 realization
2025  Xu, Bitterli, d'Eon, Jarosz         稀疏卷积 GPIS：让 realization 可算
2026  Zhou, Seyb, Zhao                     自适应射线行进（等时 MSE ×46）
2026  Aguerre                              单 realization GPU 缓存（Global 模型）
2026  Cui, Xu, d'Eon, Jarosz               GPIS as participating media：Kac–Rice + 局部条件近似 → RTE
2026  ★ Seyb                               无偏直接透射率：forced crossing + 奇偶界 + Lean 无闭式证明
```

**没变的那一句**：**「GPIS 是高斯场的零集，渲染要的是所有 realization 的平均」**；变的是**求平均的方式**：采样 realization（2024–2026）→ 解析成介质（Cui 2026）→ 直接估概率（Seyb 2026）。

## Important Papers

| 论文 | 年份 | 在这条线上的位置 |
|---|---|---|
| [[Williams 2006 — Gaussian Process Implicit Surfaces\|Williams & Fitzgibbon 2006]] | 2006 | **定义者**：薄板样条 = GP 先验；$S_0=\{f(x)=0\}$；$\mu,Q$、后验样本、边缘似然；2D / 3D 核 |
| [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media\|Cui et al. 2026]] | 2026 | **介质化**：Kac–Rice + 局部条件近似 → 各向异性 RTE 参数；局部消光；恢复 GGX / SGGX / Smith 为特例 |
| [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces\|Seyb 2026]] | 2026 | **无偏直接估计**：forced crossing（$U_0$ 控制变量 + 两值样本）；奇偶界；Lean 无闭式证明；定量否定局部消光 |

*（Seyb et al. 2024、Xu et al. 2025、Zhou et al. 2026、Aguerre 2026、Sellán & Jacobson 2023、Novák et al. 2018 尚未入库，列为待补；其中 Seyb 2024 是整条随机几何渲染线的理论基座，优先级最高。）*

## Related Concepts

- [[Participating Media]] —— 经典「表面 vs 介质」二分的另一边；GPIS 把两边连成连续体，并说明「介质」一侧的指数律需要独立散射体（GPIS 沿射线相关 ⇒ 不是 $e^{-\sigma L}$）。
- [[Linear Transport Theory]] —— 输运 / 透射率 / 控制变量 / 去偏估计器的理论邻居；强制穿越是「已知期望的控制量 + 单项去偏」的新样本。
- [[Microfacet Theory]] —— 同一条随机几何线的另一边：微面法线分布 / Smith 假设的随机几何来源（Cui 2026 恢复为 GPIS 极限）。
- [[Rendering Equation]] / [[Physically Based Rendering]] —— 透射率、体积渲染估计器（径长 / 比值跟踪 / 无偏行进）的词表。
- [[Surface Reconstruction]] / [[Screened Poisson Equation]] / [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]] / [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] —— 确定性的隐式面 / 泊松重建：GPIS 的概率对照；符号场 → 等值面的同类问题。
- [[Generalized Winding Number]] / [[Normal Orientation]] / [[Voxelization]] —— 「内 / 外 / 穿越计数 / 符号」的几何处理邻居；GPIS 用符号标签定义内外，Seyb 2026 的透射率是路径上的保正概率。
- [[Gaussian Splatting]] —— 另一条「表示革命」：显式基函数 vs GPIS 的概率隐式面；名字容易混（Gaussian ≠ Gaussian Process）。

## Technologies

- **薄板样条协方差**（式 7 / 11a / 11b）：无 length-scale；域半径 $R$ 依赖；后验 $n\times n$ 求逆。
- **GPIS 渲染器**：Seyb et al. 2024 的自由飞行采样；Zhou 2026 自适应射线行进；Aguerre 2026 realization 缓存（GPU）；Seyb 2026 CPU 参考实现（forced crossing / parity bound / midpoint control / shared offset）。
- **Kac–Rice / 局部条件近似**（Cui 2026）：从 GP 逐点统计推各向异性 RTE 参数（可作为标准体积渲染器的输入）。
- **Lean 4 形式化**（Seyb 2026）：Matérn 5/2 与平方指数核的「无闭式」证明、短段方差阶 $L^{15/2}$ / $L^9$、长段衰减率界。
- **随机几何的工程栈**：稀疏卷积 GPIS（Xu 2025）、自适应行进（Zhou 2026）、GPU realization 缓存（Aguerre 2026）、Slepian 表示（式 16）。

## Game Applications

1. **离线 / 科研渲染的「不确定几何」**：三维重建（摄影测量 / 生成式资产）的置信区可以渲成概率可见性而不是一个错误的硬表面；GPIS 是最干净的概率表示。
2. **LOD / 滤波的「表面 ↔ 介质」连续体**：远处树叶 / 栅栏 / 烟雾边缘——经典引擎只能用透明度 / 卡片伪造，GPIS 给出「这一个像素的光透过概率」的定义。
3. **薄特征的阴影 / 自阴影**：树叶（Fig. 22）、玉石薄片、织物绒簇（Fig. 21）——Seyb 2026 用 forced crossing 把「每片叶子一条射线」的方差压到中点控制的 5.9–31.5 分之一（每样本）。
4. **重建资产的质量评估**：几何不确定性 = 可见性 / 透射率，而不是一个单一的误差阈值；可想象给「生成式资产进生产管线」的置信门。
5. **今天不做的**：实时游戏渲染——没有 GPU 实现、没有实时预算、没有引擎集成；CPU 单帧 15.9 s（1536×864）。

## Personal Knowledge

- **Easy**：隐式曲面 = 零等值面；高斯过程 = 带不确定性的光滑插值；透射率 = 射线不碰曲面的概率；「采样一个 realization」与「平均所有 realization」的差别。
- **Normal**：薄板样条 = GP 先验（$C=(D^4)^{-1}$）；GPIS = 随机场的零集；$T_{\text{free}}$ 是保正概率；为什么指数律不成立（相关）；局部消光是模型近似（同 $E N$ 不同 $T$）；forced crossing 的三站点控制变量 + 两值样本 + Rice 公式闭合残差；奇偶界。
- **Hard**：微分代数 / Rubel 定理 + Lean 4 证明的「无闭式」；Quadrant 概率 / 球面单纯形；Slepian 表示与发射斜率；$B_n=O(n^{-2})$ 与 $L^{15/2}$ 方差阶；单项去偏的有限方差与期望计算；Renewal vs Renewal+ / Global。
- **不知道的（诚实）**：没有亲手实现过 GPIS 拟合（$n\times n$ 矩阵 + 2D / 3D 核）；没读过 Seyb 2024 原文（本页关于统一理论的描述来自 Cui 2026 / Seyb 2026 的转述与摘要）；没读过 Xu 2025 / Zhou 2026 原文；没做过 Lean。

## Learning Gap

1. **缺 2024 的统一理论原文**：Seyb et al. 2024（From Microfacets to Participating Media）是整条线的基座，库内只有 [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui 2026]] 与 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]] 的二手转述。**这是本页最大的空洞。**
2. **缺「采样 realization」三个工作**：Xu 2025（稀疏卷积）、Zhou 2026（自适应行进）、Aguerre 2026（realization 缓存）——库内没有页，只有 Seyb 2026 的基线与 Fig. 1 的对照。
3. **缺手工算例**：没有亲手用 1D / 2D GPIS 拟合过曲线，也没有复算过 forced crossing 的 $U_0$ / $B_2$ / 奇偶界。
4. **缺 GP 教材层**： Rasmussen & Williams 2006 的 GPML（GP 回归、稀疏近似）不在库内；薄板样条 → GP 先验的推导目前是读 Williams 2006 得到的二手理解。
5. **缺「GPIS 的 18 年使用史」**：机器人 / 主动建模 / 抓取那一支的文献完全空白（本文 2006 之后到 2024 之前）。

## Next Step

1. **读今日两篇笔记**：[[Williams 2006 — Gaussian Process Implicit Surfaces|Williams 2006]]（§1 薄板 = GP、式 5–7、Fig. 1–3）与 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]]（§4–5 forced crossing、式 3–10、§7–8 数字与局限、附录 A 无闭式）。
2. **可选 30 分钟实测**：在 numpy 里实现 2D GPIS（薄板核式 11a、$n\times n$ 求逆、$\mu=0$ 等值线）复现 Fig. 1；再用 1D Matérn 5/2 算 $U_0$、$B_2$、$T_{lo}$ 与 222 条路径的强制穿越估计（式 3、7、9、10）——把「两值样本」从读图变成能算。
3. **补经典 / 前作**：优先找 Seyb et al. 2024（SIGGRAPH 2024 / TOG）的开放版；其次 Zhou 2026、Xu 2025、Cui 2026 已入库（09-16 笔记）可先重读。
4. **回填**：[[Participating Media]]（GPIS 段的「透射率不是指数」+ 两篇新论文行）、[[Linear Transport Theory]]（控制变量 / 去偏谱系加 forced crossing）、[[Microfacet Theory]]（随机几何回到 GPIS 的闭环）。

## Notes

- **建页日期 2026-12-25（周四，第 104 个概念）**。**建页依据**：建页前 `grep -rilE "gaussian process implicit|GPIS" Research --include="*.md"` 命中 **23 个文件**（其中 `Concepts/` 3 页均为顺带提及：[[Linear Transport Theory]] / [[Microfacet Theory]] / [[Participating Media]]，**0 页承载**）；`ls Research/Concepts | grep -iE "gaussian|process|implicit"` 只有 `Gaussian Splatting.md`（无关）；`grep -ril "fitzgibbon" Research --include="*.md"` **0 命中**。**GPIS 这条从 2006 定义到 2026 无偏渲染的线此前无页承载**；今日同时入库 [[Williams 2006 — Gaussian Process Implicit Surfaces|Williams & Fitzgibbon 2006]]（经典·定义者）与 [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]]（前沿·无偏直接透射率），两篇互为源头 / 下游（Seyb 2026 第一条引用就是 Williams & Fitzgibbon 2006）。
- **术语边界**：本页讲的是**随机隐式曲面（高斯场的零集）**及其渲染（透射率 / 可见性）；**高斯泼溅 / Gaussian Splatting** 是显式基函数表示，名字相近但无关；**隐式曲面**的确定性版本归 [[Surface Reconstruction]] / [[Screened Poisson Equation]]；**参与介质**归 [[Participating Media]]；**微面理论**归 [[Microfacet Theory]]。
- **一个常见误解**：「GPIS 就是 Gaussian Splatting」。错——GPIS 的 Gaussian 指**高斯过程（Gaussian Process）**，不是高斯基元；GPIS 是一个随机标量场的零集，Gaussian Splatting 是一堆三维高斯椭球。两者唯一的联系是都在「表示不确定 / 连续几何」，且 2026 年都在渲染前线。
- **第二个常见误解**：「GP 的透射率也是 $e^{-\sigma_t L}$，只是 $\sigma_t$ 难算」。错——指数律要求独立散射体；GPIS 沿射线相关，$T$ 是保正概率，**Matérn 5/2 没有闭式（Lean 验证）**；把穿越速率当 $\sigma_t$ 的局部消光只是近似，且系统性高估（漏光）。
- **库内链接**：[[Williams 2006 — Gaussian Process Implicit Surfaces|Williams 2006]]、[[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media|Cui 2026]]、[[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces|Seyb 2026]]、[[Participating Media]]、[[Linear Transport Theory]]、[[Microfacet Theory]]、[[Surface Reconstruction]]、[[Rendering Equation]]、[[Physically Based Rendering]]。
- **未建页的邻居（记名）**：Seyb et al. 2024、Xu et al. 2025、Zhou et al. 2026、Aguerre 2026、Chen et al. 2026、Sellán & Jacobson 2023、Novák et al. 2018、Kettunen et al. 2021、Misso et al. 2022、Rhee & Glynn 2015、Durbin 1985、Rice 1944、Slepian 1962、Bray et al. 2013、Turk & O'Brien 1998、Schölkopf et al. 2005、Rasmussen & Williams 2006。
