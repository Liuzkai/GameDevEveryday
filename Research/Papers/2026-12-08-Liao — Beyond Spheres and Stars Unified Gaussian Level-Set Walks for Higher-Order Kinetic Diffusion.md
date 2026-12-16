---
type: paper
title: "Beyond Spheres and Stars: Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion"
authors:
  - Yunfeng Liao
  - Xiucheng Li
year: 2026
published: 2026-11-14
venue: arXiv preprint (cs.GR; math.NA)，16 页（5 图 / 4 表），Preprint 版式
url: https://arxiv.org/abs/2612.06344
code: ""
project_page: ""
category:
  - rendering
  - simulation
  - monte-carlo
  - geometry-processing
importance: A-
historical_importance: 2
game_relevance: 3
production_readiness: Research
user_level: Hard
status: unread
aliases: [WoGLS, WoGSt, Gaussian Level Set, 高斯等值面游走, 动理学扩散, kinetic diffusion, Beyond Spheres and Stars]
---

# Liao 2026 — 球不是形状，是核的等值面

> 哈尔滨工业大学（深圳），Yunfeng Liao / Xiucheng Li（**与 [[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]] 同一对作者**），`arXiv:2612.06344`，16 页，5 图，**没有一张方法示意图**。
>
> **一句话**：[[Walk on Spheres]] 里的"球"不是几何对象，是**热核的等值面**。把算子从 Laplace 换成**位置被速度拖着走的动理学扩散**，等值面就从球变成相空间里的椭球——**游走还在，只是每一步要落到椭球面上，而"落点在哪"这件事从"球面均匀采样"变成了"$\chi^2$ 时钟 × 各向异性方向"**。

## TL;DR

- **它接的是哪一段**：[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou 2026（瞬态）]] 把时间编进游走；[[Walk on Spheres]] 谱系的"轴一（能解什么）"下一步是**速度也要扩散**。本库那张"输运 vs 椭圆 PDE"的表只列了两个域（[[Linear Transport Theory]] §同一个随机游走在两个域里），**今天多出第三列：相空间里的退化抛物**。
- **技术枢纽只有一个**：**截断**。WoS 把 Green 函数在半径 $R$ 的球外砍掉，减掉的是"核在球面上的值"——一个常数，而常数是调和的，所以球内零残差是白送的。动理学核带时间、带漂移，**"减一个常数"不再自动满足伴随方程**，必须解一个标量 ODE 把参考高度钉死（Prop 3.2）。**这一步是 1956→2026 唯一真正变难的地方**，也是本库新建 [[Kernel Truncation]] 的直接理由。
- **由此得到整套采样器**：边界测度精确分解成**径向时钟 $\theta\sim\chi^2_{n+2}$** 与**方向密度 $\propto\omega^{\mathsf T}M_t\omega$**；方向用"高斯向量 + 随机符号"精确采（定理 3.5，**拒绝率为零**）。经典热球是它的各向同性退化特例。
- **边界（WoGSt）**：把边界散射写成通量前推 $dQ=K_*J^+-J^-$，要求 $dQ\ge0$ ⇒ 三种边界各给一条**星条件**。镜面：$\mu_n\ge0$；非弹（恢复系数 $e$）：$\mu_n\ge\frac{1-e}{1+e}r_v$；麦克斯韦漫反射：$\mu_n\ge\alpha_M r_v$。**三条统一成"可见性中心从 $x$ 挪到 $c^*(s)=x+\frac{s}{3}v$"**——这是全文最漂亮的一句。
- **实测（全部在 2D）**：偏差/RMSE **1.75%–1.94%**（Gear/WoGSt 四种边界）、**5.75%**（Clover/WoGLS）；$t(7)$ 95% 置信区间覆盖率 **92.31%–95.58%**；方差比收敛到 $\sqrt2\approx1.414$；BVH 把尺度查询加速 **25.66×–105.64×**、把特征曲线求交加速 **3.76×–14.75×**。
- **最需要带括号的一句**：*To verify the unbiasedness property **if we assume** the discretized $\varepsilon$-neighborhood and intersection error can be ignored*——**"无偏"是有条件的**，条件里装着 $\varepsilon$ 壳与求交误差，和 WoS 那笔账一模一样。

## Problem

WoS 家族的方程一直是**椭圆型**的：$\Delta u=0$。物理上它对应"各向同性的布朗运动"——粒子在空间里乱走，**没有速度这个状态**。

但一大类输运问题的状态是**相空间**的：

$$\Big(\partial_t+v\cdot\nabla_x+\kappa\Delta_v-\sigma\Big)u=-f,\qquad u(H,x,v)=\phi(x,v)$$

对应的随机过程是一对耦合的 SDE：

$$dX_s=V_s\,ds,\qquad dV_s=\sqrt{2\kappa}\,dB_s$$

**位置被速度拖着走，速度自己在扩散。** 这个算子的性质与 Laplace 完全不同：

- 它**没有** $x$ 方向的二阶项（$\Delta_x$ 缺席）——方程在 $x$ 上是一阶的，看起来"不像扩散"；
- 但 $\Delta_v$ 通过漂移 $v\cdot\nabla_x$ 把光滑性"传染"给 $x$——这就是 **Hörmander 1967 的次椭圆（hypoelliptic）**：方向导数的对易子补出了缺失的那一阶。**1956 年以来 WoS 的全部便利，恰好建立在"缺失的那一阶存在"这个前提上。**

于是问题变成：**自由空间的转移核仍然是高斯的，为什么不能直接把球换成"高斯的等值面"就完事？**

作者的答案分两半，都很具体：

1. **几何对不上**。经典 heat ball 的采样器能写出来，是因为**球的几何与热算子的边界通量恰好匹配**（球心处的 Poisson 核是常数）。换一个算子，**等值面与通量测度必须一起重新推导**，才能保住"精确采样"；
2. **边界插进来了**。有物理表面时，轨迹会在中途撞墙，必须识别**中间那次碰撞**并结算吸收/散射——而"墙"在相空间里是一个**半空间约束**（法向速度的符号），不是空间中的一张面。

## Historical Context

```text
1934  Kolmogoroff        退化扩散的转移密度（动理学方程的数学起点）
1944  Kakutani           布朗运动 ↔ 调和函数（WoS 的概率论根据）
1956  ★ Muller           "在球面上跳"：连续 Monte Carlo 解 Dirichlet 问题
1967  Hörmander          次椭圆算子的光滑性传播
1990  Garofalo–Lanconelli  ★ 基本解等值面上的中值公式（Kolmogorov 型算子）
2020  ★★ Sawhney & Crane 把 WoS 带进几何处理：最近点查询代替射线求交
2022  Sawhney et al.     变系数：步长要按系数调
2023  ★ Sawhney et al.   Walk on Stars：星形域 ⇒ Neumann 边界也能终止
2023  Sugimoto et al.    Walk on Boundary：曲面 PDE
2023  Miller et al.      Boundary Value Caching（第一次"存"）
2026  Zhou et al.        瞬态：每条游走带时间预算
2026  Bao et al.         Walk on Heat Stars：时空 Green 函数 + 抛物等值面
2026  ★★ Liao & Li       WoGLS/WoGSt：相空间高斯等值面 + 动理学星条件
```

**两条根要分清**：图形学这条根是 1956→2020（**怎么把它做成一个求解器**）；PDE 这条根是 1934→1990（**为什么它是对的**）。1990 年 Garofalo–Lanconelli 已经证明了 Kolmogorov 型算子的**基本解等值面上存在中值公式**——也就是说，"在等值面上跳"这件事在数学上三十多年前就成立了。**本文补的是"怎么采"，不是"为什么对"。**

## Previous Work（三条各自不够的路）

1. **直接模拟（Euler–Maruyama + 时间步）**：最朴素，也最贵。$dV=\sqrt{2\kappa}dB$ 好离散，**难的是边界**——速度在墙上的反射需要微步或投影，投影会带来 **boundary bias**（Gobet 2000 / Gobet–Menozzi 2004 专门研究这个）。更要命的是**没有选步长的原则**：步长要小于"最小有效尺度"，而多尺度场景里这个尺度沿轨迹变化极大。
2. **WoS 直接套**：不行。$X$ 的自由空间方差是 $\frac{2}{3}\kappa s^3$，$V$ 的是 $2\kappa s$，协方差 $\kappa s^2$——**支持集在相空间里是一个斜的椭球，不是一个球**。球面均匀采样在这里既不对应首出分布，也不对应任何可解析的测度。
3. **热球 / 热星（Deaconu 2017/2018、Bao 2026）**：把时间维编进等值面，方向仍然**各向同性**（抛物等值面上方向均匀）。动理学核破坏的正是这一点：**方向密度带二次型权重** $\omega^{\mathsf T}M_t\omega$。

**所以本文的位置是**：把"等值面游走"从"算子的热核各向同性"这个前提里解放出来，代价是**方向采样器与边界证书都要重写**。

## Core Idea

### ① 核还是高斯的，但等值面是相空间的椭球

自由空间转移密度 $\Gamma_s(z,w\mid x,v)=\mathcal N\big((m_s,\Sigma_s)\big)$：

$$m_s=\begin{pmatrix}x+sv\\ v\end{pmatrix},\qquad
\Sigma_s=\kappa\begin{pmatrix}\frac{2}{3}s^3 I_d & s^2 I_d\\ s^2 I_d & 2s I_d\end{pmatrix}$$

**这张协方差矩阵就是全文的物理**：

| 量 | 阶 | 读法 |
|---|---|---|
| 位置方差 $a_s=\frac{2}{3}\kappa s^3$ | $s^3$ | **超扩散**——被速度拖着走，比布朗快 |
| 速度方差 $2\kappa s$ | $s$ | 普通扩散 |
| 位置-速度协方差 $\kappa s^2$ | $s^2$ | 斜的：走得越久，位置与速度越相关 |
| 条件速度方差 $c_s=\kappa s/2$ | $s$ | 给定"到了 $z$"，速度还剩多少不确定性 |

条件均值有一个漂亮的闭式：

$$\mu(s,z)=v+\frac{3}{2s}(z-x-sv)=\frac{3}{2s}\big(z-c^*(s)\big),\qquad c^*(s):=x+\frac{s}{3}v$$

**$c^*(s)$ 是"到达这里时速度期望为零"的那个点**——也就是"游走者还剩多少去处"这件事的**有效出发点**。**那个 $1/3$ 不是凑出来的**：它是 $a_s\propto s^3$ 与协方差 $\propto s^2$ 的比值落在通量重心上的结果。今天后面所有的星条件都要靠它。

![[Research/Files/Pictures/Liao 2026 WoGLS — 图1 四类直接模拟难以处理的场景.png]]
**读图**：左图是本文唯一的三维以外的"场景图"——一个四叶草域，上面标出四类让**定步长**直接模拟难受的位置：**A 原生凹角**（空间边界条件不连续）、**B 小目标**（步长一大就跳过）、**C 时间响应**（边界只在某个时间窗内激活）、**D 速度响应**（边界条件取决于入射速度）。右侧四个放大图为每一类各给一个"原始探针"的细节。**注意四类全部是边界条件的花样，没有一类是几何本身复杂**——这正是本文要打的靶子：定步长方法怕的不是几何，是"边界条件在时空里不光滑"。（图 1，Liao & Li 2026）

### ② 截断：把"减常数"换成"解一个标量 ODE"

WoS 的零残差是白送的：在球内减去一个常数，常数调和 ⇒ $(\partial_t-\mathcal L^*)$ 作用上去是零 ⇒ **所有质量只能从球面流出**。

动理学核不行。若照抄"减一个常数 $H$"，则在支撑内部

$$(\partial_t-\mathcal L^*)H=-\nabla_y\cdot(AyH)=-\operatorname{Tr}(A)H\neq0\quad(\text{一般情形})$$

**内部会留下体积残差**——那就得对整个相空间做体积采样，方法直接废掉。于是作者要求截断项**自己满足伴随方程**：

$$(\partial_t-\mathcal L^*)H_T=0\ \Longrightarrow\ H_T(t)=a(T)\,e^{-\operatorname{Tr}(A)(t-T)},\qquad a(t)^{-1}=(2\pi)^{n/2}\sqrt{\det\Sigma_t}$$

**这个式子同时钉死了两件事**：截断的**高度**（必须是核在 $t=T$ 处的值）与**时钟**（等值面退化的时刻必须是 $T$）。于是截断面是一族**共心椭球**：

$$\partial B_T(t)=\Big\{y:\ y=m_t+\sqrt{\Theta_T(t)}\,\Sigma_t^{1/2}\omega,\ \omega\in S^{n-1}\Big\},\qquad
\Theta_T(t)=\log\frac{\det\Sigma_T}{\det\Sigma_t}+2\operatorname{Tr}(A)(t-T)$$

**这个 $\Theta_T$ 就是"还剩多少预算"的那把尺**：它在 $t\to0^+$ 时 $+\infty$，在 $t=T$ 时为 $0$，导数 $\Theta_T'=-2\operatorname{Tr}(D\Sigma_t^{-1})<0$ **严格单调**。对纯动理学扩散（$A$ 幂零、$\operatorname{Tr}A=0$）它化简成一行：

$$\boxed{\ \Theta_T(t)=4d\log\frac{T}{t}\ }\qquad(\text{2D 时 } \Theta=8\log(T/t))$$

### ③ 边界测度：$\chi^2$ 时钟 × 各向异性方向

对截断核用分布意义下的链式法则，伴随算子只剩一个**奇异的面通量**：

$$(\partial_t-\mathcal L^*)G_T=-\delta(\Gamma_t-H_T)\,\nabla_y\Gamma_t^{\mathsf T}D\nabla_y\Gamma_t=:-d\mu_T$$

在白化坐标下（$M_t:=\Sigma_t^{-1/2}D\Sigma_t^{-1/2}$）：

$$d\mu_T=(2\pi)^{-n/2}e^{-\Theta_T/2}\Theta_T^{n/2}\big(\omega^{\mathsf T}M_t\omega\big)\,dt\,d\omega$$

**这个联合测度是强耦合的**（时间与方向纠缠在一起），但把球面方向积掉之后，**各向异性留下的迹因子恰好等于时钟的雅可比**——于是分裂成两个独立的部分：

$$\theta:=\Theta_T(t)\sim\chi^2_{n+2},\qquad
\mathbb P\{\omega\mid t\}=\frac{n\,\omega^{\mathsf T}M_t\omega}{\lvert S^{n-1}\rvert\operatorname{Tr}M_t}$$

**这就是本文的"球面均匀"的替代品**：径向不再是"随便一个半径"，而是一个 $\chi^2$ 随机变量；方向不再是均匀，而是被二次型加权。采样分两步：

1. **时钟**：$\theta\sim\chi^2_{n+2}$，再反解单调函数 $s=\Theta_T^{-1}(\theta)=T e^{-\theta/(4d)}$（**不用数值求根，闭式**）；
2. **方向**：谱分解 $M_t=U\Lambda U^{\mathsf T}$，按 $\lambda_k/\sum\lambda$ 选主轴 $k$，再采 $\xi\propto\lvert\xi_k\rvert^2$——后者用**定理 3.5**：取独立高斯向量 $\|Z^{(j)}\|$、配独立随机符号，归一化即得 $\prod_j\lvert\xi_j\rvert^{p_j}$ 型密度。**无拒绝。**

> **注意 $M_t$ 的秩**：纯动理学扩散里 $D$ 只在速度块非零 ⇒ $M_t$ 秩为 $d$。所以"方向"实际上只在 $d$ 个速度轴上加权——**游走者的下一步更愿意沿速度扩散的方向走**。这是相空间耦合在采样器里的直接痕迹。

**一步的代价**：一次 BVH 尺度查询 + 一次 $\chi^2$ 采样 + 一次 $n\times n$ 谱分解。**没有时间步，没有步长参数。**

### ④ WoGSt：把边界散射写成"净通量"，再要求它非负

物理边界上，出射速度与入射速度由散射核 $K$ 联系：$u^+=g+\int_{\Gamma^-}K\,u^-$。把它代进边界积分，**已知数据项与未知连续项分离**：

$$\int_{\mathbb R^d}\beta G_T^\sigma u\,d\eta=\underbrace{\int_{\Gamma^+}g\,dJ^+}_{\text{已知分}}+\underbrace{\int_{\Gamma^-}u^-\,dQ}_{\text{要继续走的分}},\qquad
dQ:=K_*J^+-J^-$$

**要"单位权重地继续走"，就必须 $dQ\ge0$**——否则会出现符号抵消，只能靠拒绝采样或加权，估计器立刻变复杂。$dQ\ge0$ 对几何提出的要求就是**动理学星条件**（定理 3.8）：

| 边界 | 散射律 | 条件 | 化成几何 |
|---|---|---|---|
| **镜面** | $w'=w-2(w\cdot n)n$ | $\mu_n\ge0$ | $n\cdot(z-x)\ge\frac{s}{3}n\cdot v$ |
| **非弹**（恢复系数 $e$） | $w'=w_\top-e(w\cdot n)n$ | $\mu_n\ge\frac{1-e}{1+e}r_v$ | $n\cdot(z-x)\ge\frac{s}{3}n\cdot v+\frac{2s}{3}\frac{1-e}{1+e}\sqrt{\kappa sL}$ |
| **麦克斯韦漫反射**（壁温 $\vartheta$） | $K(w,dw')=\rho_n(w')dw'$ | $\mu_n\ge\alpha_M r_v$ | $\alpha_M\in(0,1)$ 由 $\eta_M,E_M$ 给出 |

三个可直接用的读数：

- **$e=1$ 时非弹条件退化成镜面条件**（$\frac{1-e}{1+e}\to0$）——**能量损失越大，能从墙上回来的分布越窄，证书越严**；$e\to0$ 时阈值顶到 $r_v$ 的最大值；
- **三条统一成一句话**：可见性中心从 $x$ 挪到 $c^*(s)=x+\frac{s}{3}v$。**经典星条件 $n\cdot(z-x)\ge0$ 是 $v=0$ 的特例**（Prop 3.9 在"位置/速度独立扩散、无漂移"时严格退回去）；
- **证书是充分的，不是必要的**（作者自陈 *potentially conservative*）——保守的代价是**步长变小、步数变多**。这是"合法性"与"效率"之间的直接兑换。

### ⑤ 几何查询：从"最近点"升到"三次曲线求交"

这是本库最该记的一层（见 [[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]]）：

| 年份 | 一步的边界是什么 | 需要什么几何查询 |
|---|---|---|
| 2020 WoS | 最大内切球面 | **最近点**（BVH，$O(\log n)$） |
| 2023 WoSt | 星形域（可跨 Neumann 面） | **射线-面求交** |
| 2026 WoGLS | 相空间椭球等值面 | **最近"接触尺度"**：对 AABB 求 $\inf_{s,z}F^x_q(s,z)$，每个区间化成三次方程 |
| 2026 WoGSt | 等值面 + 物理面 | **三次曲线-面首次求交**：$P(r)=x+r^2v+r^3A_\Xi$ 与平面 ⇒ $\alpha r^3+\beta r^2-\delta=0$ |

**特征曲线是整套方法的"代步工具"**：抽两个隐变量 $\Xi\sim\mathcal N(0,I_d)$、$Y\sim\Gamma(d/2+1,1)$，构造**确定性**曲线

$$C_\Xi(s)=x+sv+\sqrt{\frac{2\kappa}{3}}\,s^{3/2}\Xi,\qquad
\tau(\Xi,Y)=T\exp\!\Big(-\frac{\|\Xi\|^2+2Y}{4d}\Big)$$

于是"人工边界退出时刻 $\tau$ / 物理面首交 $s_b$ / 时间地平线 $h$"三者**赛跑**，谁先到就走谁——**定理 3.10 证明这三个事件的联合测度与式 (13) 里的三项测度逐项相等**，这是无偏性的全部内容。

## Technical Approach

**Algorithm 1（WoGLS，无反射边界）**：

```text
t ← 0, q ← q0
while t < H:
    if dist(x, ∂Ω) < ε_shell:  return acc + g_D(t,x,v)
    h ← H − t
    T ← 最大合法尺度（BVH：等值面不越出 Ω）
    θ ~ χ²_{n+2};  s ← T·exp(−θ/(4d))
    if s ≥ h:  采终端相态 y ~ G_T(h,·|q)，return acc + φ(y)
    采方向 ω（谱分解 + 定理 3.5）
    q ← m_s + √θ Σ_s^{1/2} ω;  t ← t + s
```

**Algorithm 2（WoGSt，含反射面）**在每步多加三件事：① 按面的材质查表得 $\alpha_f$（镜面 0 / 非弹 / 麦克斯韦）并用**证书**限制尺度；② 采 $\Xi,Y$ 造特征曲线，求 $s_b$；③ 三个事件赛跑，赢了反射面就按净通量采 $w'$ 继续走。

**扩展（§3.6）**：Neumann/Robin 通过把边界算子拆成"已知分 $G_T g_N$ + 连续核 $k_N$"处理，$k_N\ge0$ 就是星条件；稳态把 $h=\infty$；源项用同一个截断核单独估（$Z_T=\int_0^c A_T(s)ds$）；**高阶运动学**（加速度、jerk）只是把 $n=(r+1)d$、$\nu=d(r+1)^2$ 代进去，多项式次数从三次升到五次/七次。

## Key Contribution

1. **把"球"从几何对象降级成算子性质**：等值面由核决定，核由算子决定。**WoS 只是"各向同性"这一个特例。**
2. **零残差截断的一般形式**：截断项必须解伴随方程，解出来的高度与时钟一起被钉死。这是一条**可迁移的构造**（见 [[Kernel Truncation]]）。
3. **$\chi^2$ 时钟 + 各向异性方向的精确分解**，配一个无拒绝的多项式球面采样器（定理 3.5）。
4. **动理学星条件**与 $c^*(s)$ 这个"移动通量中心"——把"可见性"从几何概念变成**算子概念**。
5. **几何查询升阶**：尺度认证 = 对 AABB 的分段三次极小；首交 = 三次曲线的括号求根；两者都套进同一棵 BVH。

## Why It Works

**为什么"减掉伴随方程的解"就够了**：设 $h_T=\Gamma_t-H_T$。在 $\{h_T>0\}$ 内部两项都满足 $(\partial_t-\mathcal L^*)=0$，所以**只剩正部截断在零水平集上产生的那一层 $\delta$**。分布意义下

$$(\partial_t-\mathcal L^*)(h_T)_+=-\delta(h_T)\,\nabla h_T^{\mathsf T}D\nabla h_T$$

**漂移项与一阶项全部消失，只剩扩散通量**——因为 $h_T\delta(h_T)=0$ 把乘法项吃掉了。**这就是"零残差"三个字的全部内容：不是近似为零，是结构上没有留下体积项。**

**为什么方向积分会正好抵消时钟的雅可比**：$\int_{S^{n-1}}\omega^{\mathsf T}M_t\omega\,d\omega=\frac{\lvert S^{n-1}\rvert}{n}\operatorname{Tr}M_t$，而换元 $\lvert d\theta\rvert=2\operatorname{Tr}(M_t)dt$ 里的 $\operatorname{Tr}M_t$ 恰好是同一个因子。**两个"偶然"其实是同一件事**：各向异性只改变方向的分布，不改变径向的总质量。

**为什么 $1/3$ 会出现**：位置方差 $\propto s^3$、协方差 $\propto s^2$，条件速度均值 $\mu=\frac{3}{2s}(z-c^*)$ 的零点是 $c^*$。**$c^*$ 是"速度期望归零"的点，也就是游走者还能自由选择方向的中心**——星条件问的正是"从这点能不能看见墙"。

## Limitations

- **全部实验在 2D**：Clover（928 查询点）与 Gear（416 查询点），没有 3D、没有渲染、没有真实资产。**一个 16 页的方法论文，实证只有两页。**
- **没有与 WoS/WoSt 的对照**：唯一的基线是"定步长直接模拟"。**它证明了自己比"最笨的方法"好，没证明自己比"同族最好的方法"好。**
- **无偏性带条件**：$\varepsilon$ 壳与求交误差被显式排除在"无偏"之外；论文没有给这两项的误差界。
- **算法 2 只做保守输运（$\sigma=0$）**：带吸收时要用 majorant 率 $\Lambda$ 加权，作者明说"要在整条路径上改估计器"，因此留作未实现。
- **证书保守**：$dQ\ge0$ 是充分条件，被拒的合法步长会退化成更小的步——**效率上的代价没有量化**。
- **依赖高斯转移**：非高斯噪声、带摩擦的 Langevin、移动边界全部列入 future work。
- **几何查询成本**在复杂边界附近上升（作者自陈），但**全文没有给出端到端求解耗时**，只有查询级的加速比。

## Game Development Relevance

**直接用法：几乎没有。** 这是一篇数值 PDE 论文，2D、无渲染、无引擎。

**但有三条判据可以立刻搬走**：

1. **求解器的"通用性"上限，等于它几何查询的阶数。** 想支持更一般的算子，先问"我的查询能不能升阶"——从最近点（2020）到射线（2023）到三次曲线（2026），每一次推广都伴随一次查询升级。**这条判据同样适用于你自己写的任何"按需求值"系统（探针 GI、SDF 求交、体积雾）。**
2. **一个随机方法的精度上限，藏在它的终止条件里。** WoS 的 $\varepsilon$、WoGSt 的 $\varepsilon$ 壳 + 求交容差、Neumann 的星条件——**"无偏"永远是对某个理想化极限成立的，工程上你要买的就是那段距离**。
3. **保守的合法性条件 = 用步长换正确性。** 星条件拒绝一次跨墙的大跳，就等于把一次跳拆成几次。**这与渲染里"保守包围盒 / 保守光栅化"是同一种交易**：先保证不出错，再用别的办法把损失赚回来。

**潜在（未验证）**：动理学扩散是"速度带扩散的输运"，与烟尘/悬浮颗粒/等离子体的速度分布同族；**如果能解在边界上的散射，就能不做时间步地求稳态速度场**。但这篇没做 3D，也没做任何流体耦合，**属于推测，不入账**。

## Unreal Engine Relevance

无直接映射。最近的两处是：**Niagara 的 GPU 粒子**（速度空间演化是它的天然对象，但引擎侧没有"无网格 PDE 求解器"这一层）与**离线烘焙**（[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]] 那条"脏几何也能烘"的论证）。**本文不改变任何引擎实践。**

## Technology Evolution

```text
轴一（能解什么）：Laplace → 变系数 → Neumann(WoSt) → 瞬态(热球/热星) → 可微 → 动理学(相空间)
轴二（怎么变便宜）：纯采样 → 缓存值 → 缓存展开 → 缓存轨迹图 → 缓存介质 → 缓存算子
轴三（几何查询）：  最近点 → 最近点 → 射线求交 → 最近点+时间预算 → 三次曲线求交
```

**今天的增量在轴一的最右端，代价记在轴三上。** 三条轴第一次出现"查询阶数"这一列，是因为今天这篇把"一步的边界"从**几何面**变成了**时空等值面**。

## Relationships

### Based On

- **Muller 1956** —— "在球面上跳"这个方法本身；本文的一切都是它的算子推广。
- **[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney & Crane 2020]]** —— BVH + 最近点查询的工程框架、$\varepsilon$ 壳处理、以及"截断 + 零残差"的原始论证。
- **Garofalo & Lanconelli 1990 / Hörmander 1967** —— 退化（Kolmogorov 型）算子的基本解等值面上存在中值公式；本文的数学许可。
- **Särkkä & Solin 2019** —— 线性 SDE 的闭式高斯转移（式 3 的直接来源）。

### Extends

- **[[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Sawhney et al. 2023《Walk on Stars》]]** —— 星形域 + Neumann；本文把"星"改成**相空间的星**，并给出三条动理学证书。
- **[[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou et al. 2026]]** —— 把时间预算编进游走；本文把"时间"升级成"时空等值面"。
- **Bao et al. 2026（Walk on Heat Stars）** —— 抛物等值面；本文的等值面是**相空间椭球**，方向不再均匀。

### Related

- **[[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]]（同作者）** —— 那一篇把**介质**编译成预制件（改的是"问题"），这一篇把**算子**推广到相空间（改的是"方程"）。**同一对作者，两条正交的轴。**
- **[[2026-10-30-Liao — From Walks to Skeletons A Reusable Transport Architecture|Walks to Skeletons]]** —— 把轨迹存成 DAG；今天的游走更贵（每步要解三次方程），**"存轨迹"的收益理论上更高**。
- **[[Kernel Truncation]]（今日新建）** —— 本文 Prop 3.2 是该页的核心样本。
- **[[Linear Transport Theory]]** —— 那张"输运 vs 椭圆 PDE"的表今天多了第三列。
- **[[Walk on Spheres]]** —— 家族主页；本文是"轴一"最右端。

### Contrasts

- **与"定步长直接模拟"对照**：直接模拟的误差有**地板**（时间离散偏差），加样本只能沿曲线左移、不能下移；本文把偏差来源换成"$\varepsilon$ 壳 + 求交容差"，**地板换了个位置，但没有消失**。
- **与扩散近似（[[Stam 1995 — Multiple Scattering as a Diffusion Process|Stam 1995]]）对照**：那条路**删掉方向这个自变量**（P1 截断），本文**保留速度并让它扩散**。**一个是把维度压掉，一个是把维度用起来**——代价分别是"精度换速度"与"查询换一般性"。

## Personal Knowledge State

Current Level: **Hard**

- **Easy**：为什么要无网格（体网格又贵又脆）；WoS 一句话（在球面上跳）；BVH 是几何查询的通用加速器。
- **Normal（今天补的）**：截断必须零残差 ⇒ 截断项要解伴随方程；等值面的形状由算子决定；$\chi^2$ 时钟与各向异性方向是"球面均匀"的两个替代品；星条件 = "从 $c^*(s)$ 能不能看见墙"。
- **Hard**：分布意义下的链式法则（正部截断产生 $\delta$ 面通量）；$\Theta_T$ 与 $\operatorname{Tr}(M_t)$ 的抵消；麦克斯韦核的 $\alpha_M$ 界；三次/五次/七次多项式求根的数值稳定性。

## Learning Value

**三条能搬走的判据**：

1. **"等值面"是把一个全局核变成一步跳的唯一办法。** 想给任何随机方法加速，先问："它的核有没有等值面？等值面上能不能精确采样？"（这正是 [[Kernel Truncation]] 那一页存在的理由）
2. **推广一个算法时，先算它的几何查询会变成什么。** 查询阶数上升是隐藏成本，**通常比算法本身更容易成为瓶颈**（2020 那篇自己承认：Embree 每秒能做的射线查询是它最近点查询的 **20–200 倍**）。
3. **"无偏"要问条件。** 任何声称无偏的 Monte Carlo 求解器，都有一句"假设……可忽略"。**找到那句话，你就知道它的精度上限在哪。**

## Visualization

![[Research/Files/Pictures/Liao 2026 WoGLS — 图2 与直接模拟的 RMSE-时间前沿.png]]
**读图**：横轴是固定批次的总 CPU 时间（对数），纵轴是绝对 RMSE（对数）。**每一条彩色曲线是一档固定时间步**，黑线是 WoGLS。**看两件事**：① 每条彩色曲线都有一个**地板**——步长定死之后，样本加到 13 万也只能沿曲线往左走，**下不去**；② 黑线是**唯一持续下降的那条**，它在 0.1 s 附近就穿过了所有彩色曲线的地板。四个面板对应图 1 的四类边界条件，**B（小目标）最狠：粗步长的地板高到 10 以上**。（图 2，Liao & Li 2026）

![[Research/Files/Pictures/Liao 2026 WoGLS — 图4 四种散射边界的对照.png]]
**读图**：WoGSt 在四种散射边界（镜面 / 非弹 / 麦克斯韦 / 混合）上的同一张图。**和 WoS 那一侧的区别在于：这里每一步都可能"撞墙再走"，所以每条曲线都要同时承担 $\varepsilon$ 壳与求交两项误差**——这正是表 1 里覆盖率最低那一档（镜面 **92.31%**，名义 95%）出现的边界类型。（图 4，Liao & Li 2026）

## Notes

- **一个容易被忽略的事实**：这篇论文**没有方法示意图**。16 页里 5 张图全部是实验（场景、RMSE 曲线、齿轮诊断），**算法的全部内容靠公式与伪代码**。**这不是排版选择，是这类工作的性质**——它的"方法"是一串推导，画不出来。
- **$\varepsilon$ 的两个来源**：WoS 只有"离边界多近就停"，本文有两个（壳 + 求交容差）。**第二个是新的**，而且它在反射边界上最贵（镜面覆盖率最低）。
- **一处与 [[2026-09-15-Grid-Free Monte Carlo for Time-Dependent Diffusion|Zhou 2026]] 的精确分工**：那篇是"空间 WoS + 时间预算"，每步仍然跳**球**；本文是"时空等值面"，每步跳**椭球**。**前者把时间当预算，后者把时间当维度。**
- **arXiv 元数据的一个小坑**：提交历史只有 `[v1] Sat, 14 Nov 2026`，但编号是 `2612.*`（12 月号段）——arXiv 的编号**按公告时间分配**，所以这篇在 11 月提交、12-07 才进 `cs.GR` 列表。**这解释了为什么本库 11 月的批次里没有它。**
