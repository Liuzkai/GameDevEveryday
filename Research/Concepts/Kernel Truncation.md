---
type: concept
user_level: Hard
aliases: [Kernel Truncation, Green's Function Truncation, Zero-Residual Truncation, 核截断, 零残差截断, 截断核]
prerequisites: ["[[Walk on Spheres]]", "[[Linear Transport Theory]]", "[[Adjoint Methods]]"]
first_introduced: "1956（Muller：球面截断 + ε 壳）；2020（Sawhney & Crane：写成『减一个调和常数』）；2026（Liao & Li：换算子后必须解伴随方程才能保住零残差）"
---

# Kernel Truncation

## Definition

**把一个"在整个空间都非零"的核（Green 函数 / 转移密度）截成一个**局部支撑**，使得：**

1. **在支撑内部，$(\partial_t-\mathcal L^*)G=0$ 严格成立**（**零残差**）；
2. **所有概率质量只能从截断面流出**，且那个面上的测度**可以被精确采样**；
3. **截断面整个落在域内**（或落在允许穿越的边界上）。

**一句话**：**随机游走能"跳一大步"的全部秘密，是它减掉了一个"本来会散到无穷远"的尾巴，而且减得干干净净。**

$$\boxed{\ G_T:=(\Gamma-H_T)_+\ }\qquad
(\partial_t-\mathcal L^*)G_T=-\delta(\Gamma-H_T)\,\nabla\Gamma^{\mathsf T}D\nabla\Gamma\le0$$

**右边只剩一个面测度，没有体积项**——这就是"可以只采边界、不用采体积"的充要条件。

## Core Principle

### 一、为什么必须截断

自由空间的转移密度 $\Gamma_t(y\mid q)$ 对**任意** $y$ 都非零。不截断的话，"一步"要么跳到无穷远，要么就得在**整个空间**上做体积采样——**前者不合法，后者等于没加速**。

WoS 的做法是：只保留"离当前点足够近"的那部分质量，把剩下的**一次性甩到截断面上**。于是每一步变成"**采一个落在截断面上的点**"，而截断面是**有界的**。

### 二、截断值不是自由参数

很多人以为"截断"是"取一个包围盒，超出的丢掉"。**不是。** 丢掉的那部分必须**精确地补在面上**，否则质量不守恒（估计有偏）。

所以截断高度 $H_T$ **必须是核在截断面上的值**：$\Gamma=H_T$ 定义了等值面，而等值面上的通量就是你要采的测度。**换一个 $H_T$ 就是换一个等值面，也就是换"这一步能走多远"**——但**不能换"面上补多少"**。

这就是为什么所有这类方法的"尺度参数"（半径 $R$、时间 $T$、$\varepsilon$）都不是随便调的：**它同时是"步长"和"补质量的位置"。**

### 三、换算子，截断项就得解伴随方程

这是本页最重要的一格，也是 1956→2026 唯一真正变难的地方。

| | 算子 | 截断项 | 为什么零残差成立 |
|---|---|---|---|
| **1956 / 2020（Laplace）** | $\Delta$ | 减一个**常数** | **常数是调和的**：$\Delta H=0$，白送 |
| **2026（动理学）** | $\partial_t+v\cdot\nabla_x+\kappa\Delta_v$ | 减 $H_T(t)=a(T)e^{-\operatorname{Tr}(A)(t-T)}$ | **常数不再调和**：$(\partial_t-\mathcal L^*)H=-\operatorname{Tr}(A)H\neq0$ ⇒ 必须解这个标量 ODE 才能把它压成零 |

**一般判据**：

> **截断项 $H$ 必须自己满足伴随方程 $(\partial_t-\mathcal L^*)H=0$。** 不满足，就会在支撑内部留下体积残差，那一步就必须做体积采样——**加速比立刻归零**。

**为什么 2020 可以"随便减一个常数"**：因为 $\Delta$ 的零空间包含常数。**这是 Laplace 算子的特权，不是通例。** 一旦算子带一阶项（漂移）或带 $\partial_t$，常数就被踢出零空间。

**2026 的解**：$H_T$ 同时被两个条件钉死——① 解伴随 ODE（决定它随 $t$ 怎么变）；② 在 $t=T$ 时等值面退化（决定它的绝对值）。于是"半径"这个概念被升级成一把**单调时钟**：

$$\Theta_T(t)=\log\frac{\det\Sigma_T}{\det\Sigma_t}+2\operatorname{Tr}(A)(t-T),\qquad \Theta_T'=-2\operatorname{Tr}(D\Sigma_t^{-1})<0$$

**$\Theta_T$ 就是"还剩多少步可走"的度量。** 后面所有的采样器都在采它。

### 四、形状决定采样器

截断面的**形状**不是几何选择，是**算子选择**——它是核的等值面。而形状一改，采样器就得跟着改：

| 截断面 | 算子 | 面上怎么采 | 代价 |
|---|---|---|---|
| **球面** | $\Delta$（各向同性） | **均匀**——球心处 Poisson 核是常数 | 最便宜；但只能 Dirichlet |
| **星形域**（可穿 Neumann 面） | $\Delta$ + 反射边界 | 射线打到面上；面上贡献要**非负** | 需要"星条件" $n\cdot(z-x)\ge0$ |
| **时空热球 / 热星** | $\partial_t-\Delta$ | 采 exit time + 均匀方向 | 时间成为状态 |
| **相空间椭球** | 动理学（位置被速度拖） | **$\chi^2_{n+2}$ 时钟 × 各向异性方向** $\propto\omega^{\mathsf T}M_t\omega$ | 需要谱分解 + 多项式球面采样 |

**读法**：**每加一层物理，等值面就多一个自由度，采样器就多一层。** 但注意——**采样器从来没有变成"近似"**：球面用均匀、星用射线、椭球用 $\chi^2$ + 谱分解，**全都是精确采样**。这是这个家族能保持无偏的原因。

### 五、代价记在三处

1. **$\varepsilon$ 偏差**：截断面不可能真的"贴到边界"，总要留一层 $\varepsilon$ 壳。**这是唯一的系统性偏差**，且代价是 $O(\log\frac{1}{\varepsilon})$——所以工程上可以放心取小（$\varepsilon$ 缩 $10^5$ 倍，步数只涨 17 倍）。
2. **保守的正性条件**：允许截断面穿过物理边界（星形域）时，需要"面上贡献非负"的证书。**证书是充分的，不是必要的** ⇒ 一部分合法的大步会被拒 ⇒ **步长变小、步数变多**。这是"合法性"与"效率"的直接兑换。
3. **几何查询升阶**：截断面的形状越复杂，找它就越贵。**球 → 最近点；星 → 射线求交；椭球 → 三次曲线求交。** 这一项**通常比算法本身更容易成为瓶颈**。

## Prerequisites

- **Green 函数与基本解**：为什么 $\Gamma$ 满足 $(\partial_t-\mathcal L^*)\Gamma=0$（除起点外）；
- **伴随算子**：$\langle p,\mathcal Lu\rangle=\langle\mathcal L^*p,u\rangle$；为什么"减掉一个解"能保住零残差；
- **分布意义下的链式法则**：正部 $(h)_+$ 的导数会在零水平集上产生 $\delta$；**这是"面测度"从哪来的全部推导**；
- **首出分布**：球心处均匀、偏离圆心时是 Poisson 核——**"均匀"只在球心成立**（见 [[Walk on Spheres]] 的 Learning Gap 第 1 条）；
- [[Adjoint Methods]] —— 同一个"伴随"在梯度计算里的用法；**这里是它在"合法性证明"里的用法**。

## Historical Evolution

```text
1956  ★ Muller            球面截断 + ε 壳：第一个"减掉尾巴"的构造
1966  Haji-Sheikh–Sparrow 浮动随机游走（时间维第一次进来）
2017  Deaconu et al.      Walk on Moving Spheres（时空球）
2018  Deaconu–Herrmann    heat ball 积分器
2020  ★★ Sawhney & Crane  写成"在半径 R 处减一个调和常数"；ε 壳偏差定量化
2022  Sawhney et al.      变系数：截断面跟着系数走（步长变小）
2023  ★ Sawhney et al.    Walk on Stars：截断面允许穿过 Neumann 面 ⇒ 需要正性证书
2024  Miller et al.       Robin 边界：核 $k_N-\alpha G\ge0$ 的非负性
2026  Bao et al.          Walk on Heat Stars：抛物等值面
2026  ★★ Liao & Li        WoGLS：截断项解伴随 ODE；等值面成相空间椭球；时钟 χ²
```

**三代问题，同一个动作**：

```text
第一代（1956–2020）：截断面是球 —— 因为算子是各向同性的，减常数就够
第二代（2023–2024）：截断面要穿边界 —— 因为反射边界没有"终止事件"
第三代（2026）：截断面是时空椭球 —— 因为算子把位置和速度耦合了
```

## Important Papers

| 论文 | 位置 | 贡献 |
|---|---|---|
| Muller 1956（库外） | 起点 | 球面截断 + $\varepsilon$ 壳 |
| [[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains\|Sawhney & Crane 2020]] | 定量化 | "减一个调和常数"；$\varepsilon$ 是唯一偏差；$O(\log\frac1\varepsilon)$ |
| [[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions\|Sawhney et al. 2023《Walk on Stars》]] | 穿边界 | 星形域 + 正性证书 $n\cdot(z-x)\ge0$ |
| Miller et al. 2024《Walkin' Robin》（库外） | 第三类边界 | $k_N-\alpha G\ge0$ |
| [[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion\|Zhou et al. 2026]] | 时间维 | 时间预算 + exit time 采样 |
| Bao et al. 2026（库外） | 抛物等值面 | heat star |
| [[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion\|Liao & Li 2026]] | 换算子 | 截断项解伴随 ODE；$\chi^2$ 时钟；相空间椭球 |

## Related Concepts

- **[[Walk on Spheres]]** —— **本页是它的"为什么无偏"**。那一页讲"怎么走"，这一页讲"为什么这一步是合法的"。
- **[[Linear Transport Theory]]** —— 输运侧的对应动作是"把表面问题重写成体积问题"；**本页是"把体积问题重写成面问题"**。方向相反，都是"换一个能采样的测度"。
- **[[Adjoint Methods]]** —— 同一个词，两种用法：那里用伴随算梯度，这里用伴随**证明零残差**。
- **[[Rendering Equation]]** —— 路径追踪没有"截断"这一步（俄国轮盘赌是**概率终止**，不是**几何截断**）。**这是两条 MC 路线最本质的区别**：渲染靠"无偏的随机终止"，PDE 靠"确定性的截断面"。
- **[[Amortization Gap]]** —— 截断让"每点独立"成为可能，代价是没有摊销；缓存类工作（Boundary Value Caching 等）正是在补这一块。

## Technologies

- **无网格 PDE 求解器**（zombie / WoS 家族）：只在查询点求值，不建体网格；
- **可微 PDE**：截断面固定 ⇒ 对参数（边界值、几何）的导数只走终止项，梯度干净；
- **渐进式求解**：截断让每一步独立，因此可以随时停、随时加。

## Game Applications

**几乎没有直接用法，但有一条很硬的判据**：

> **任何"随机方法 + 大步长"的系统，都要问一句：我这一步为什么是合法的？**

- 光照烘焙里"从探针跳到天空"（**跳过中间几何**）——合法性来自可见性，不是来自核；
- 体积雾里的"空跳"（ray marching 的 empty space skipping）——合法性来自"这段区间密度为零"，**这是几何截断**，代价是必须能把这段区间找出来；
- [[Walk on Spheres]] 式的烘焙替代路线——**合法性来自伴随方程**，代价是必须能采截断面。

**三种"跳"的合法性来源不同，混用就会出偏差。**

## Personal Knowledge

**`Hard`。** 三个层次：

- **Easy 入口**："为什么不直接采整个空间"——因为核在全空间非零，采不完；
- **Normal 的核心**：**截断值必须是核在面上的值**；换算子后截断项要解伴随方程（2020 白送，2026 要解 ODE）；
- **Hard**：分布意义下正部截断产生 $\delta$ 面测度的那一步推导；$\chi^2_{n+2}$ 是从哪来的（$\theta=\Theta_T$ 的密度 $\propto\theta^{n/2}e^{-\theta/2}$）。

## Learning Gap

1. **分布链式法则**：$\nabla(h)_+=\chi\nabla h+\delta(h)\nabla h$ 这一步我接受，但"$h\delta(h)=0$ 让一阶项消失"的严格性没有亲手推过；
2. **$\operatorname{Tr}(M_t)$ 与时钟雅可比的抵消**：现在只能记住结论（"各向异性只改方向分布，不改径向总质量"），没有自己算一遍；
3. **"充分不必要"的代价**：星条件拒绝掉的步长占总步数多少？三篇论文都没给这个数。

## Next Step

1. **在 2D 单位圆盘上手算一次**：Laplace 的 WoS 截断（减常数）与"减一个非调和函数"两种做法，看后者如何在内部留下残差——**这是"必须解伴随方程"最便宜的实证**；
2. **读 [[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion|WoGLS]] 的 Prop 3.2 与 Theorem 3.3**（约 2 页），把"$H_T$ 解 ODE"与"$\delta$ 面测度"两步连起来；
3. **可选**：把 $\Theta_T=4d\log(T/t)$ 代进 $\chi^2_{n+2}$ 的密度，验证 $\theta$ 的分布确实与 $T$ 无关——**这一步会解释"为什么步长是尺度无关的"**。
