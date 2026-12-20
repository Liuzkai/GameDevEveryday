---
type: paper
title: "Scalable Locally Injective Mappings"
authors: ["Michael Rabinovich", "Roi Poranne", "Daniele Panozzo", "Olga Sorkine-Hornung"]
year: 2017
published: 2017-08-01
venue: "ACM Transactions on Graphics 36(4), Article 16（SIGGRAPH 2017），16 页，DOI 10.1145/3072959.2983621"
url: "https://doi.org/10.1145/3072959.2983621"
doi: "10.1145/3072959.2983621"
code: "https://github.com/MichaelRabinovich/Scalable-Locally-Injective-Mappings"
project_page: "https://igl.ethz.ch/projects/slim/"
category: ["geometry-processing", "parameterization", "optimization", "injectivity", "classic"]
importance: A
historical_importance: 5
game_relevance: 4
production_readiness: "Industry Adopted（libigl 内置 igl::slim；研究与工具链级基线）"
user_level: Normal
status: unread
---

# Rabinovich et al. — Scalable Locally Injective Mappings (2017)

## TL;DR

**「局部单射（无翻转）的低畸变参数化」这件事，SLIM 给了它第一个**既能保证不翻、又能扩展到千万面**的求解器——靠的不是新能量，而是把 ARAP 的「局部/全局」**推广成「一族加权二次 proxy 能量」：每一步只解一个稀疏线性系统，权重是每个三角形一个 2×2 矩阵 $W_f$（不是标量），再加一次线搜索。**

- **观察**：许多畸变能量（ARAP、[[Symmetric Dirichlet Energy]]、AMIPS、共形能量……）都可以**间接**优化——每一步最小化一个**更简单的 proxy 能量**。ARAP 的 local/global 是这个框架的特例（proxy = $\lVert J-R\rVert_F^2$，权重 = 单位阵）。
- **关键否定结论（§4）**：对「翻转为 $+\infty$」的障碍能量（SD），**不存在**满足 majorizer 性质的二次 proxy（二次函数在有限区间有限，跨不过 $\infty$ 的墙）。于是 SLIM 放弃「每步保证能量不升」的 majorizer 保证，改成**梯度匹配 + 最近极小**，再用**线搜索**把下降真的做出来：方向 $d_k=\tilde x_k-x^{k-1}$，$x^k=x^{k-1}+\alpha d_k$，$\alpha\le\alpha_{\max}$（最大无翻转步长，Smith & Schaefer 2015 §3.3）。
- **加权 proxy（§4.2）**：$P^R_W(J)=\lVert W(J-R)\rVert_F^2$，$W$ 是 2×2 矩阵。要「proxy 的梯度 = 真能量的梯度」，解得
  $$
  W^\top W + WW^\top = \nabla_J D(J)(J-R)^{-1}\ \Longrightarrow\ W=\Big(\tfrac12\nabla_J D(J)(J-R)^{-1}\Big)^{1/2}
  $$
  （矩阵主平方根）。ARAP 时 $\nabla D=2(J-R)$ ⇒ $W=I$，**退化成 Liu 2008 的 ARAP**。
- **SVD 视角（§6，最漂亮的一步）**：对旋转不变能量，$W=U\,S_W\,U^\top$，而 $S_W$ 是**对角**的——**矩阵权重 = 每个奇异值一个标量权重（逐轴，per-axis）**。SD：$(S_W)_i=\sqrt{(\sigma_i-\sigma_i^{-3})/(\sigma_i-1)}$，$\sigma_i\to1$ 时极限 4。**为什么不能只用标量权重（§5，Fig 4）**：一个三角形沿单轴被强烈拉伸时，标量分不清两个轴；贪心 stiffening（Bommes 2009）与 IRLS 标量权重经常找不到下降方向——初始化 $E=3.0\times10^6$，Stiffening 只到 2140、IRLS 到 10.6、SLIM 到 8.2。
- **推广（§6.3）**：proxy 的目标从旋转 $R$ 换成一般矩阵 $\Lambda=US_\Lambda V^\top$（可分离严格凸能量时 $(S_\Lambda)_i$ 由 $\partial D/\partial\sigma_i=0$ 定），就能覆盖 AMIPS 等**非旋转不变**的能量（Table II 列了 SD / Exponential SD / Hencky strain / AMIPS / Conformal AMIPS 2D / 3D 的公式）。
- **数字**：**百万面级**——Fig 2：2500 万三角形 SD 能量，40 次迭代 80 分钟；**迭代次数与分辨率无关**（Fig 1：Lucy 0.6M–10M 面）；12 核 Xeon 2.7 GHz + PARDISO（符号分解复用）：Buddha 470K 面 **13.5 s**（单核 43.2 s）、Bunny 108K 3.47 s、Dragon Head 387K 11.33 s、Octopus 300K 5.48 s；比 AQP 快 **2–14×**（Bunny 108K：1.98 s vs 44.06 s），比 Martin 2013 快 >200×（Bimba）与 >2100×（Lion Vase）；比 Newton / L-BFGS 快一个量级以上（Fig 12）。**ARAP 在 Gargoyle 上 6K 翻面，SD 0 翻面**（Fig 5）。
- **冷水**：**无严格收敛率界**（原文承认：实验总是收敛，但无形式证明，open question；Zoutendijk 定理提示还需要方向与梯度的夹角界）；靠近局部极小收敛慢（旋转要慢慢传播）；3D 没有通用的无翻转初始化构造；proxy 只对**旋转不变**能量有效；seamless 全局参数化不支持整数平移 / integer-grid maps；SD 的代理条件 $\nabla_S D(S_J)(S_J-I)\succeq0$ 需逐个能量验证。

![[Research/Files/Pictures/Rabinovich 2017 — 图1 Lucy逐级简化 迭代次数与分辨率无关.png]]
**读图**：Lucy 模型从 0.6M 面逐级简化到 10M 面——**能量下降曲线几乎重合**：迭代次数与网格细分密度无关，只与几何复杂度有关（这是 SLIM 敢说「可扩展」的第一个证据）。（Fig. 1，Rabinovich et al. 2017）

## Problem

**一句话**：求一个曲面到平面的映射，**最小化一个「翻面即 $+\infty$」的畸变能量**（[[Symmetric Dirichlet Energy]] 是最常见的一个），并且能**扩展到百万级面片**。

**为什么之前做不到**（§1–§2）：

- **ARAP 的 local/global**（Liu 2008；Sorkine & Alexa 2007）能用「局部投影到旋转 + 全局解稀疏系统」快速下降，但它是**无条件的局部/全局**：proxy 只能保证「单调下降」，**不阻止翻面**——只要有一个退化三角形，ARAP 的收缩偏置（Fig 6）会把它越压越扁，最终翻面（Fig 5：Gargoyle 99K 面上 ARAP 产生 **6K 个翻面三角形**）；
- **SD 类障碍能量**（Smith & Schaefer 2015）有 $\infty$ 的墙，**ARAP 那套 magic 用不上**：$\lVert J-R\rVert_F^2$ 的 proxy 在 $J$ 退化时仍是有限的（Fig 6 那张「收缩偏置」：无限压扁的三角形，其 ARAP 能量等于「把面积缩到 1/3 以下」的畸变，**同一个能量既奖励压扁也奖励正常三角形**）；
- **一般非二次能量的求解器**（Newton、L-BFGS、MIPS、AMIPS、AQP、Martin 2013）要么每步重算 Hessian / 不保证正定，要么收敛慢、只能到十万面以内；
- **工业界**：UV 展开在 DCC 里已经在用 LSCM / ABF，但要「**质量 + 可证不翻 + 百万面**」同时成立，还缺一个**简单易实现**的算法。

**目标**：一个**每个迭代只解一次稀疏线性系统**、**对宽泛的能量族都适用**、**能处理千万面**、**保证不翻面**的局部/全局算法。

## Historical Context

```text
1963  Tutte                  凸边界重心嵌入：调和 ⇒ 双射（本库外）
1997  Floater                任意凸组合权（本库外）
2001  Sander 等              stretch 度量（是尺子不是方法）（本库外）
2002  ★ Lévy 等             LSCM：复线性最小二乘、自由边界、可证无翻转（本库）
2007/08  Sorkine–Alexa 与 Liu 等 2008   ARAP 与 local/global 参数化（本库外；SLIM 的退化特例）
2008  Liu 等                 ARAP 局部/全局求解与加速（本库外；SLIM 的退化特例）
2008  Bergou 等             几何优化中的二次代理 / reweighting（本库外）
2009  Bommes 等              贪心 stiffening（标量权重 IRLS 一系）（本库外；SLIM 的对照）
2013  Martin 等              多尺度梯度滤波的非线性优化（SLIM 比它快 >200×）
2014  Poranne–Kimmel        AQP 的前身 / 加速二次代理（本库外）
2015  ★ Smith–Schaefer       SD 式 1 + 边界障碍 EB + 解析奇点内点法：自由边界、每步双射、tmax（本库；SLIM 的能量与线搜索）
2016  Kovalsky 等             AQP：固定 cotangent Laplacian 的可复用分解（本库外；SLIM 的主要对照）
2017  ★ Rabinovich 等        SLIM：加权 proxy + 线搜索 + 任意能量（本库；今日经典）
2017  Shtengel 等            Composite Majorization（本库外）
2018  Zhu 等                 BCQN（本库外）
2018  Liu 等                 Progressive Parameterizations（本库外）
2020  Du 等                  LIM：Lifting Simplices（本库外）
2021  Garanzha 等            Foldover-Free Maps in 50 Lines（本库外）
2026  ★ Zhu                  NePO：同一 SD 能量，GPU 无矩阵 + 学习块（本库，今日前沿）
```

## Previous Work

| 路线 | 代表 | 每步解什么 | 不翻面？ | 规模 / 速度 | 弱点（SLIM 的切入点） |
|---|---|---|---|---|---|
| **local/global（ARAP）** | Liu 2008、Sorkine–Alexa 2007 | 固定 Laplacian 的一次稀疏系统 | ❌（会翻面：Gargoyle 6K flips） | 快 | 无 $\infty$ 墙；收缩偏置 |
| **障碍能量 + 数值优化** | Smith–Schaefer 2015、MIPS、AMIPS | Newton / L-BFGS 等 | 能量可证不翻 | 慢、十万面内 | 不保证 Hessian 正定；易卡 |
| **AQP** | Kovalsky 2016 | 固定 cotangent Laplacian $A^{-1}$ | 能量相关 | 中；数值分解可复用 | 方向差：固定 Laplacian 不是好预条件（比 SLIM 慢 2–14×） |
| **贪心 / 标量 IRLS** | Bommes 2009 stiffening、Liu 2008 reweighted | 标量权重 $w_f$ | 弱 | 中 | **标量权重分不清两轴**（Fig 4） |
| **GPU local/global** | Martin 2013 等 | 并行化 | 不完全 | 比 CPU 快 | SLIM 比它快 >200×（Bimba）/ >2100×（Lion Vase） |
| **★ SLIM** | 本文 | **加权 proxy**（每面 2×2 $W_f$）+ 线搜索 | ✅（$\infty$ 墙 + $\alpha_{\max}$） | 470K 面 13.5 s；25M 面 80 min | 无收敛率界；近极小慢 |

## Core Idea

### 一、proxy 能量的三性质：ARAP 为什么能那样解

ARAP 的 local/global 本质是：把难优化的 $D(J)$ 换成「围绕当前旋转 $R^k$ 的二次 proxy」$P^{R}(J)=\lVert J-R\rVert_F^2$。这个 proxy 满足三件事（原文式 11–13）：

1. **majorizer**：$P^{R^k}(J)\ge D(J)$ 且等号在 $J=J^k$ 处成立（最优点处 tight）；
2. **梯度匹配**：$\nabla_J P^{R^k}(J^k)=\nabla_J D(J^k)$；
3. **最近极小**：$R^k=\arg\min_R P^R(J^k)$。

有这三条，「每一步最小化 proxy」就保证**能量单调不升**（majorization-minimization）。ARAP 的 $R=UV^\top$ 正满足第 3 条。

### 二、SD 的 $\infty$ 墙：为什么不能有二次 majorizer

对 [[Symmetric Dirichlet Energy]]：$D(J)=\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2$（若 $\det J\ge0$），否则 $D(J)=+\infty$。

**任何二次函数在有限区间都有限**——所以**没有任何二次 proxy 能在「翻面」处取 $+\infty$**，majorizer 性质（1）对障碍能量**不可能成立**。SLIM 的处置是：

> **放弃 majorizer 性质，只保留「梯度匹配（12）+ 最近极小（13）」——这样每一步的 proxy 仍是下降方向（一阶条件），但不保证「proxy 的最小值就是下降后的点」；把「真的下降」交给一次线搜索。**

于是算法变成：**方向 $d_k=\tilde x_k-x^{k-1}$**（$\tilde x_k$ = 加权 proxy 的全局最优），**步长 $\alpha$ 由线搜索决定**，$x^k=x^{k-1}+\alpha d_k$。这解释了标题里的 **「Reweighted local/global」**。

### 三、加权 proxy：$W$ 是 2×2 矩阵

把 proxy 写成 $P^R_W(J)=\lVert W(J-R)\rVert_F^2$（$W\in\mathbb{R}^{2\times2}$）。要求梯度匹配：

$$
W^\top W + WW^\top = \nabla_J D(J)\,(J-R)^{-1},
$$

只要右边是对称半正定，就有唯一解（矩阵主平方根，对角化后逐块开方）：

$$
W = \Big(\tfrac12\,\nabla_J D(J)(J-R)^{-1}\Big)^{1/2}.
$$

- **ARAP**：$\nabla D=2(J-R)$ ⇒ $W=I$ ⇒ 退化为 Liu 2008 的标量 1；
- **$J-R$ 奇异时**：用伪逆（原文说明只需右侧 PSD）；
- **带来的全局步**：$\min_x\sum_f A_f\lVert W_f(J_f(x)-R_f)\rVert_F^2+\lambda\lVert x-x^{k-1}\rVert^2$，$\lambda=10^{-4}$ 的邻域项（保证唯一解、去刚体不变）—— **仍是一个稀疏线性系统**，只是每个三角形的 $W_f^\top W_f$ 是 2×2 块。

### 四、SVD 视角：矩阵权重 = 逐奇异值的标量权重

若 $D$ 旋转不变（$D(UJV^\top)=D(J)$），有 Lemma 2：$\nabla_J D=U\,\nabla_{S_J}D(S_J)\,V^\top$。代入上式得

$$
W = U\Big(\tfrac12\nabla_{S_J}D(S_J)(S_J-I)^{-1}\Big)^{1/2}U^\top = U\,S_W\,U^\top,
$$

$S_W$ **对角** —— **矩阵权重在每个三角形上两个轴各有一个标量权重**。条件：$\nabla_S D(S_J)(S_J-I)\succeq0$（式 29）；**可分离等距能量** $D=\sum_i f_i(\sigma_i)$（$f_i$ 凸、在 $\sigma_i=1$ 最小）满足。

- **SD**：$(S_W)_i=\sqrt{(\sigma_i-\sigma_i^{-3})/(\sigma_i-1)}$（式 32），$\sigma_i\to1$ 极限 4；
- **为什么标量权重不够**（§5 / Fig 4）：一个三角形沿单轴强烈拉伸（$\sigma_1\gg1,\sigma_2\approx1$）时，标量 $w_f$ 必须同时给两个轴同一个数——**要么低估拉伸轴的权重、要么高估压缩轴**，于是方向常常不是下降方向；**必须 per-axis**。

### 五、推广：换成 $\Lambda$ 就能覆盖非旋转不变能量

对 AMIPS（$D=\exp(s\cdot D_{iso})$，$D_{iso}=\frac12(\frac{\operatorname{tr}(J^\top J)}{\det J}+\frac12(\det J+\det J^{-1}))$）这类**非旋转不变**的能量，Algorithm 1 可能失败。推广：局部步把旋转 $R$ 换成一般矩阵 $\Lambda=US_\Lambda V^\top$，$P^\Lambda_W(J)=\lVert W(J-\Lambda)\rVert_F^2$，

$$
W=U\Big(\tfrac12\nabla_{S_J}D(S_J)(S_J-S_\Lambda)^{-1}\Big)^{1/2}U^\top,
$$

条件 $\nabla_S D(S_J)(S_J-S_\Lambda)\succeq0$；**可分离严格凸**时取 $(S_\Lambda)_i$ 为「冻结其余奇异值时 $\partial D/\partial\sigma_i=0$ 的解」（式 39，App B.2 证明）。共形能量（$D=\operatorname{tr}(J^\top J)/\det(J)^{2/d}$）用最近的共形变换 $\Lambda=\bar\sigma UV^\top$（3D：$\bar\sigma=\sqrt{(\sigma_1^2+\sigma_3^2)/2}$）。**Table II** 列了 SD / Exponential SD / Hencky strain / AMIPS / Conformal AMIPS 2D / 3D 的 $D(J)$、$D(\sigma)$、$(\nabla_S D)_i$ 与 $(S_\Lambda)_i$。

## Technical Approach

### Algorithm 1（Reweighted local/global）

```text
输入：三角网格、能量 D、初始无翻转参数化（2D：带 cotangent 权的 Tutte；若翻面则退到均匀权；3D：静止形状）
循环 k = 1, 2, ...：
  ① 局部步：R^k_f = R(J^k_f) = U V^T（signed SVD）
  ② 权重：W^k_f = (1/2 ∇_J D(J^k_f)(J^k_f - R^k_f)^{-1})^{1/2}（主平方根，对角化求）
  ③ 全局步：p^k = argmin_x Σ_f A_f ||W^k_f (J_f(x) - R^k_f)||_F^2 + λ ||x - x^{k-1}||^2   （稀疏线性系统）
  ④ 方向：d_k = p^k - x^{k-1}
  ⑤ 最大无翻转步长：α_max = Smith & Schaefer 2015 §3.3
  ⑥ 线搜索：α = min{0.8 α_max, 1}，二分满足 Wolfe 条件（Armijo + curvature）
  ⑦ 更新：x^k = x^{k-1} + α d_k
```

**三处工程细节**：

- **$\lambda=10^{-4}$ 的邻域项**：去掉刚体零空间、保证 SPD、并让「距离上一迭代不远」的解唯一；
- **线搜索只在「$\infty$ 墙」前面停**：SD 的障碍保证不翻面，一步走不过去就二分；
- **符号分解复用**：系统矩阵的**稀疏模式不变**，只有数值变 ⇒ PARDISO 每次只重做数值分解（12 核 + 符号复用使 470K 面 13.5 s）。

### 与 AQP 的关系（App C，一句话）

AQP（Kovalsky 2016）用**固定 cotangent Laplacian** 替代真 Hessian：$d_k=-A^{-1}g$。SLIM 的方向是 $d_k=-L_w^{-1}g$，$L_w$ **随权重每步变**；**换真 Hessian 就是 Newton，换常数 Laplacian 就是 AQP**——SLIM 在两者之间。实测 SLIM 比 AQP 快 **2–14×**：

| 网格（面） | SLIM 10 / 20 迭代（s） | AQP（s） | 加速比 |
|---|---|---|---|
| Bimba（11K） | 0.30 / 0.55（AQP 131–145 迭代） | 1.48 / 1.63 | 4.93× / 2.96× |
| Bunny（108K） | 1.98 / 3.47 | 44.06 / 46.73 | — |
| Gargoyle（99K） | 1.49 / 2.53 | 34.92 / 36.6 | — |
| Octopus（300K） | 3.42 / 5.48 | 22.82 / 29.68 | — |
| Buddha（470K） | 7.98 / 13.5 | 24.36 / 31.15 | — |
| Dragon Head（387K） | 6.57 / 11.33 | 61.31 / 77 | — |
| Lion Vase（99K） | 1.48 / 2.5 | 8.79 / 9.76 | — |

### 规模与时间（Table III，12 核 Xeon 2.7 GHz，PARDISO，符号复用；多核 / 单核）

| 网格（面） | 时间（多核 / 单核，s） |
|---|---|
| Bimba（11K） | <1 / <1 |
| Max Planck（84K） | 1.83 / 6.2 |
| Gargoyle（99K） | 2.53 / 6.5 |
| Vase Lion（99K） | 2.5 / 6.2 |
| Bunny（108K） | 3.47 / 9.8 |
| Superman（190K） | 4.83 / 14.6 |
| Bear（296K） | 9 / 25.2 |
| Octopus（300K） | 5.48 / 18.4 |
| Dragon Head（387K） | 11.33 / 36.8 |
| Buddha（470K） | 13.5 / 43.2 |

- **20 次迭代就基本收敛**（Fig 9：10 / 20 / 196 次迭代的对照几乎无差；Fig 7 Octopus 299K 面 20 次迭代 5.5 s；Fig 8 Buddha 470K 面 14 s）；
- **Fig 2**：2500 万三角形的 SD 能量，40 次迭代 80 分钟；
- **极端质量输入也稳**（Fig 10）：最小角 0.222°、最大角 178.05°、最大 / 最小面积比 94,618，仍 20 次迭代收敛；
- **sliver 初始化压力测试**（Fig 19，Hilbert 曲线可展曲面 + Tutte 初始化）：SLIM 第一轮相当于约 2000 次 Newton 迭代；SLIM + 标准 Newton 混合 180 次迭代到全局最小；SLIM 自身到数值最小约需 **500K 次**迭代（**即近极小处慢**）；
- **质量**（Table IV，指数 Dirichlet 能量做网格改进）：除 Skull 外全面优于 BD / AMIPS 基线；
- **对比 Newton / L-BFGS**（Fig 11、12，386K Dragon Head）：Newton 会因 Hessian 非正定卡住（正则化按面投影 PSD，Teran 2005），SLIM 更快一个量级以上。

## Key Contribution

1. **把 ARAP 的 local/global 提升为「一族加权二次 proxy」的框架**：proxy 的三性质（majorizer / 梯度匹配 / 最近极小）被明确写出来，并指出障碍能量**只能**保留后两条 + 线搜索 —— 这是「为什么 SLIM 长这样」的完整论证；
2. **每三角形一个 2×2 矩阵权重 $W_f$**（式 20），以及它的 **SVD 闭式**（$W=US_WU^\top$，逐奇异值标量）—— 用两轴权重解决了标量 IRLS 在单轴拉伸三角形上的「找不到下降方向」；
3. **线搜索 + Smith–Schaefer 最大无翻转步长**：第一个把 $\infty$ 障碍能量做成「每步只解一次稀疏系统」的**可扩展**求解器；
4. **一个能量族**（Table II：SD、指数 SD、Hencky、AMIPS、共形 AMIPS 2D / 3D），通过把 $R$ 推广到 $\Lambda$；
5. **一条可扩展性证据**：迭代次数与网格分辨率**无关**（Fig 1）、千万面级（Fig 2）、20 次迭代。

## Why It Works

- **proxy 为什么要加权**：不加权（$W=I$）时，「全局步」解的是「离当前旋转最近的等距映射」；当三角形被强烈单轴拉伸时，这个方向的下降对两个轴的敏感度完全不同 —— 标量权重只能整体缩放 $(\sigma_1-1)$ 与 $(\sigma_2-1)$ 的惩罚，**重尾轴与轻尾轴被同一把尺子量**。矩阵 $W$ 相当于给每个轴 **whitening**，让 proxy 的曲率与真能量局部对齐（梯度匹配），于是「方向」真的好。
- **为什么 $W$ 是平方根**：要让 $\lVert W(J-R)\rVert_F^2$ 的梯度 $2W^\top W(J-R)$ 加上对称化项 $= \nabla D$，只有 $W^\top W+WW^\top$ 对称地分配 —— 取主平方根是唯一对称解；ARAP 恰好给 $W=I$。
- **为什么线搜索能兜住**：障碍能量在翻面处是 $+\infty$，任何「跨过去」的提议都会把 $E$ 顶到无穷；$\alpha_{\max}$ 用解析公式把「第一个翻面时刻」算出来，二分只需要在 $(0,0.8\alpha_{\max}]$ 内找 Wolfe 点 —— **保证不翻、且每步有足够下降**。
- **为什么迭代次数不随分辨率涨**：SLIM 的方向 $d_k$ 是**全局**稀疏系统的解（信息一次传遍整个网格），所以「低频」不需要靠很多步来传；迭代数只与「几何复杂度 / 需要多少次全局重权」有关。
- **为什么能扩展到百万面**：每步一个稀疏系统、**稀疏模式不变**（符号分解复用）、线性内存；且 20 次内基本收敛（Fig 9），不像 Newton 要做几十上百次重型迭代。
- **ARAP 的收缩偏置（Fig 6）**：同一 ARAP 能量下，「面积缩到 1/3」与「一条细线（退化三角形）」等价 ⇒ ARAP 会**奖励压扁**；SD 的 $\lVert J^{-1}\rVert_F^2$ 项在压缩时 $+\infty$，这就是「为什么必须用障碍能量」。

## Limitations

- **无收敛率界 / 无形式证明**（§8）：实验总是收敛，但原文承认没有形式证明，是 open question；Zoutendijk 定理提示还需要「方向与梯度夹角」的界；
- **靠近局部极小很慢**：局部旋转要逐圈传播（Fig 19 的 Hilbert 压力测试：SLIM 自身到数值极小约需 500K 次迭代）；
- **3D 没有通用的无翻转初始化构造**：2D 有 Tutte，3D 只能从「静止形状无翻转」出发；
- **proxy 只对旋转不变能量有效**：非旋转不变要换成 $\Lambda$（§6.3）并验证条件（38）；
- **seamless 全局参数化**：能加接缝兼容约束，但**不支持整数平移 / integer-grid maps**；
- **线搜索是全局的**：只要一个三角形退化，整步就被锁住（这正是 2026 年 [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO]] 的 Local-LIT 要解的问题：把全局线搜索换成逐顶点截断）；
- **依赖稀疏直接法的数值分解**：矩阵每步变 ⇒ 只能复用符号分解，fill-in 超线性；这是在 GPU 上走不通的根源（NePO 的出发点）；
- **质量不是「最好」**：Table IV 网格改进里 Skull 一项输给基线；对「最优」参数化质量（如 ABF/CG 族）也不奉陪。

## Game Development Relevance

- **离线 UV 展开（albedo / lightmap / 烘焙）**：SLIM 是今天「**无翻转 + 低畸变 + 十万面级**」最常用的研究 / 工具链基线；libigl 的 `igl::slim` 是开源实现（`igl/slim.h`）。**对游戏美术管线**：当 LSCM/ABF 展开在「细长三角形 + 低质量扫描网格」上翻面时，SD + SLIM 是能**保证不翻**的那条路；代价是每次重解一个稀疏系统（离线可接受）。
- **光照贴图 UV 的硬要求**：Lightmap 不允许重叠（漏光）；SLIM 保证的是**局部单射（无翻转）**，**不是全局单射**——重叠仍需检测 + 切分（见 [[Mesh Parameterization]] 的「无翻转 ≠ 无重叠」）。所以 SLIM 能帮你「不出翻转」，不能帮你「不出重叠」。
- **网格改进 / remesh 质量**：Table IV 的指数 Dirichlet 能同时提高最小角、降能量；在「导入的扫描网格 / 程序化生成网格太烂」时，SLIM 是离线「重置网格质量」的一把好手。
- **3D 变形（体变形）**：§7 的 3D 应用（48K / 250K 四面体，Fig 17）是「参数化 → 体变形」的迁移；对蒙皮 / 形变的「无翻面」有一点点参考，但离游戏运行时远。
- **什么时候不该用**：运行时（UV 是静态资产）；要「全局双射（无重叠）」的场合（SLIM 只保证局部单射）；要「整数平移 / UDIM 无缝」的场合（不支持）。

## Unreal Engine Relevance

**不硬套**。UE 的运行时里没有「SLIM」这个模块；UV 是离线（DCC / 编辑器自动生成）的资产。可以说的只有三条：

1. **Lightmap UV 生成器的验收标准**：UE 的 Lightmap UV 生成器做的是「拆岛 + 展平 + 装箱」，**「不翻面」通常靠投影方向与启发式**，并非 SLIM 类能量优化（**未核实**）；如果你在项目里遇到「Lightmap 产出的某个细长三角形翻面导致烘焙漏光」，本页的「无翻转 ≠ 无重叠」与 SLIM 的 SD 能量是**可对照的诊断语言**；
2. **技法可迁移**：`W_f` 的 2×2 矩阵权重（逐轴）这一思想可以用于任何「按三角形 / 按元素」的非二次能量优化 —— 例如地形 / 网格平滑、蒙皮权重平滑、几何脚本里的「保面积」目标；
3. **不**说「UE 的 Auto UV 是 SLIM 实现」——没有公开证据；也不说「SLIM 在 GPU 上更快」——SLIM 的全局步是**稀疏直接法**，GPU 上无高效 Cholesky（这正是 NePO 的调研结论）。

## Technology Evolution

```text
2002  LSCM          线性、复解析、自由边界（本库）
2004–2007  ARAP      非线性能量 + local/global（本库外）
2008  Liu 等         local/global 的收敛加速（本库外）
2015  Smith–Schaefer  SD 式 1 + 边界障碍 EB + 最大无翻转步长 tmax（本库）
2016  AQP            二次代理 + 固定 Laplacian（本库外）
2017  ★ SLIM        加权 proxy（2×2 矩阵权重）+ 线搜索 → 百万面级、任意能量（本库）
2017  CM（Shtengel）  复合 majorizer（本库外）
2018  BCQN；Progressive Parameterizations（本库外）
2020  LIM            提升单纯形求单射（本库外）
2021  Garanzha       50 行无翻面（本库外）
2026  ★ NePO        同一 SD：GPU 无矩阵 + 缝三角 BPX + 学习 V-cycle + 逐顶点截断（本库）
```

**演化逻辑**：SLIM 把「**局部单射参数化**」从「一个定理 / 一个能量」变成「**一个每步解一次稀疏系统的工业级算法**」——它自己成为后续十年**所有**这类工作（Composite Majorization、BCQN、Progressive、LIM、Garanzha、NePO）的公共基线。**2026 年的 NePO 就是「在同一个 SD 能量上，把 SLIM 的全局步与线搜索都换掉」**：CPU 直接分解 → GPU 无矩阵，全局线搜索 → 逐顶点截断。

## Relationships

### Based On

- **ARAP local/global**：Liu 等 2008（*A Local/Global Approach to Mesh Parameterization*，SGP 2008）与 Sorkine & Alexa 2007（*As-Rigid-As-Possible Surface Modeling*） —— 局部旋转 $R=UV^\top$ + 全局稀疏系统的范式；SLIM 的 $W=I$ 特例就是它。
- **[[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]]**（*Bijective Parameterization with Free Boundaries*，ACM TOG 34(4):1–9，DOI 10.1145/2766947）：[[Symmetric Dirichlet Energy]] 的定义（式 1）与「最大无翻转步长 $t_{\max}=\alpha_{\max}$」的解析式（§3.3：三角形退化与边界边–顶点共线共用一个二次式的最小正根）—— SLIM 的能量 + 线搜索基础。**（2026-12-20 改正：库内旧记的标题《Bijective Parametric Mappings with the Symmetric Dirichlet》与 `arXiv:1502.03808` 都是错的；那个 arXiv 号是一篇黑洞透镜论文，本文不在 arXiv）**
- **Bergou 等 2008 / Bommes 2009**：二次代理 / 重加权的一系（SLIM 把「标量权重」升级成「矩阵权重」）。
- **Liu 等 2008（reweighted）**：标量 IRLS 权重 $w^k_f=D(J^{k-1}_f)/\lVert J^{k-1}_f-R^k_f\rVert_F^2$ —— 被 §5 与 Fig 4 证明不够。

### Extends

- **ARAP local/global**：从「一个能量」扩展到「**一族能量**」（Table II）；从「标量权重」扩展到「**矩阵权重**」；从「无条件下降」扩展到「**$\infty$ 障碍 + 线搜索**」。
- **AQP（Kovalsky 2016）**：AQP 用固定 Laplacian 做代理，SLIM 用「随权重变的 $L_w$」；SLIM 比 AQP 快 2–14×，因为方向更好。
- **MIPS / AMIPS**（Hormann & Greiner 2000；Fu 等 2015）：从「用 Newton 直接解非二次能量」变成「**每一步只解二次 proxy 的稀疏系统**」。

### Contrasts

- **ARAP**：会翻面（Gargoyle 6K 翻面）、有收缩偏置（Fig 6）；SLIM 用 SD 的 $\infty$ 墙换掉这两个病。
- **标量权重 / 贪心 stiffening / 标量 IRLS**：单轴拉伸时找不到下降方向（Fig 4：2140 / 10.6 vs 8.2）；SLIM 用 2×2 矩阵权重。
- **Newton / L-BFGS（带线搜索）**：也保证下降，但 Hessian 非正定会卡、每步更贵（Fig 11 / 12）；SLIM 的 proxy 每步只需一个稀疏系统。
- **AQP**：每步数值分解可复用（矩阵不变）、更快 setup；SLIM 矩阵变但方向更好。
- **GPU 无矩阵（NePO 2026）**：SLIM 是 CPU 稀疏直接法；NePO 用「缝三角 BPX + 学习块 + Local-LIT」在 GPU 上做同一能量。

### Related

- **[[Symmetric Dirichlet Energy]]**（今日新建，第 99 个抽象页）—— 本文的核心能量；SLIM 的 $W$ 公式（32）就是 SD 的逐奇异值权重。
- **[[Mesh Parameterization]]** —— 概念页；三条目标、局部单射 vs 全局单射、保证对照表、LSCM 流水线。
- **[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]]** —— 今日前沿：**同一能量、两代求解器**；NePO 的 Table 1 把 libigl SLIM 当作头号基线（Bunny 3.705 vs NePO 7.025；Ogre 2.336 vs 2.380）。
- **[[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)|Lévy 2002（LSCM）]]** —— 参数化线的工业起点，SLIM 的思想祖先（都是「每步解一个稀疏系统」）。
- **[[2026-10-22-Kaushik — A Tutte-Like Theorem for Injective Flows on Meshes|Kaushik & Aigerman 2026]]** —— 同年把「单射」的数学搬到流上。
- **[[Multigrid]]** —— SLIM 的全局步由稀疏直接法解（PARDISO / SimplicialLDLT）；NePO 换成多重网格预条件的 PCG。
- **[[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]]** —— 「矩阵每步变」的稀疏系统求解的另一条 2026 路线。

### Followed By

- **2017 Shtengel 等**（Composite Majorization）：把 SLIM 的复合迭代推到更多能量与更快收敛；
- **2018 Zhu 等**（BCQN）、**2018 Liu 等**（Progressive Parameterizations）、**2019 Shen 等**（Progressive Embedding）：sliver 网格的翻面解缠；
- **2020 Du 等**（LIM）与 **2021 Garanzha 等**（Foldover-Free Maps）：把「求解是否收敛到单射」变成有保证的构造；
- **2022 Liu 等**（Surface Multigrid）、**2026 Zhou 等**（NeDO）、**2026 Zhu**（NePO）：把「每步怎么解」从直接法推到多重网格 / 学习优化器；
- **工具链**：libigl `igl::slim` 成为研究界最常用的局部单射参数化实现。

## Personal Knowledge State

`Normal`。

**Easy 入口**：
- 「UV 展开时三角形被压扁 / 翻面 = 局部不单射」；
- 「ARAP = 局部找旋转 + 全局解线性系统」——你在蒙皮 / 变形里已经见过这套「局部–全局」；
- 「权重变了，矩阵就得重解」——稀疏系统的基本常识。

**Normal 的核心四条**：
1. **proxy 三性质**：majorizer / 梯度匹配 / 最近极小；ARAP 三者全有 ⇒ 单调下降；SD 只有后两条 ⇒ 必须加线搜索；
2. **为什么 $W$ 是 2×2 矩阵**：$W=\big(\frac12\nabla_J D(J)(J-R)^{-1}\big)^{1/2}$；SVD 下 $W=US_WU^\top$，**逐奇异值一个标量**（SD：$\sqrt{(\sigma-\sigma^{-3})/(\sigma-1)}$）；ARAP ⇒ $W=I$；
3. **为什么标量不够**：单轴拉伸三角形上标量分不清两轴（Fig 4：IRLS 10.6 vs SLIM 8.2）；
4. **为什么可扩展**：每步一个稀疏系统 + **稀疏模式不变**（符号分解复用）+ 20 次迭代 + 迭代数与分辨率无关（Fig 1）。

**Hard**：
- 式（19）→（20）的推导：为什么 $W^\top W+WW^\top=\nabla D(J)(J-R)^{-1}$ 有唯一对称 PSD 解、为什么是主平方根；
- 式（29）的条件 $\nabla_S D(S_J)(S_J-I)\succeq0$ 对哪些能量成立（可分离等距定理）；
- 式（37）–（39）的一般 $\Lambda$ 推广与 App B.2 的证明；
- 线搜索里 $\alpha_{\max}$（= [[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]] §3.3 的 $t_{\max}$）的解析式：式 4 的二次式最小正根（三角形退化 + 边界边–顶点共线）；
- 「为什么 $d_k$ 是下降方向」：只有梯度匹配（没有 majorizer）时仍能保证 $\nabla E^\top d_k<0$ 的条件；
- 与 AQP 的关系：$d_k=-L_w^{-1}g$、$L_w$ 每步变、真 Hessian = Newton。

## Learning Value

- **对做 UV / 几何工具的**：**「局部/全局 + 每步一个稀疏系统」是过去十年参数化求解的通用骨架**；SLIM 告诉你骨架的「三个螺栓」：proxy、权重、线搜索 —— 任何一个换成别的（AQP 换 Laplacian、CM 换复合 majorizer、NePO 换 V-cycle）就是一篇新论文。
- **对做优化的**：**「障碍能量没有二次 majorizer」** 是一条干净的概念界线 —— 有 $\infty$ 墙的能量，下降理论要换一套（梯度匹配 + 线搜索）；这也解释了为什么 Newton / 一阶法在「翻面」问题上总出事。
- **对读论文的**：Fig 4（标量 vs 矩阵权重）与 Fig 6（ARAP 的收缩偏置）是两张「一张图说清一个设计决定」的范本；Table II 是「一个框架覆盖一族能量」的公式表范本。
- **对游戏工程**：离线 UV 工具选型时，**先问「它保证什么」**（局部单射？全局单射？），再看数字；SLIM 的 470K 13.5 s 是 2017 年 CPU 上的成绩，**今天 2D ≤250K 上 Accelerate 超节点仍更快（NePO 2026 实测 0.8 s）**—— 但「算法思想」没变。

## Visualization

![[Research/Files/Pictures/Rabinovich 2017 — 图2 2500万面 40次迭代80分钟.png]]
**读图**：2500 万三角形的 SD 参数化，40 次迭代 80 分钟 —— SLIM 的可扩展性上限图。（Fig. 2，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图4 标量权重IRLS与矩阵权重对照.png]]
**读图**：同一初始网格（$E=3.0\times10^6$）：贪心 stiffening 到 2140、标量 IRLS 到 10.6、**SLIM（矩阵权重）到 8.2** —— 证明「标量权重不够、必须逐轴」。（Fig. 4，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图5 ARAP产生6K翻面三角形 SD无翻面.png]]
**读图**：Gargoyle（99K 面）：ARAP 产生 **6K 个翻面三角形**（红色），SD（SLIM）**0 翻面**、20 次迭代 2.6 s —— 「$\infty$ 墙」的物证。（Fig. 5，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图6 收缩偏置 同一ARAP能量.png]]
**读图**：ARAP 的**收缩偏置**：同一个 ARAP 能量下，「面积缩到 1/3 以下的大三角形」与「几乎一条线的退化三角形」等价 —— ARAP 会奖励压扁；SD 的 $\lVert J^{-1}\rVert_F^2$ 在压缩时 $+\infty$。（Fig. 6，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图7 Octopus 20次迭代收敛.png]]
**读图**：Octopus（299K 面）20 次迭代 5.5 s 的 SD 参数化 —— 20 次迭代与收敛（196 次）几乎无差（Fig 9）。（Fig. 7，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图12 与L-BFGS及Newton的时间对比.png]]
**读图**：386K 面的 Dragon Head 上 SLIM 与 L-BFGS / Newton 家族的时间对比 —— SLIM 快一个量级以上。（Fig. 12，Rabinovich et al. 2017）

![[Research/Files/Pictures/Rabinovich 2017 — 图19 Hilbert曲线压力测试.png]]
**读图**：sliver 初始化压力测试（Hilbert 曲线可展曲面 + Tutte 初始化）：SLIM 第一轮 ≈ 2000 次 Newton 迭代；SLIM + 标准 Newton 混合 180 次到全局最小；SLIM 自身到数值极小约需 500K 次 —— **近极小收敛慢，是它的软肋**。（Fig. 19，Rabinovich et al. 2017）

## Notes

- **入库日期 2026-12-19**。ACM Transactions on Graphics **36(4), Article 16（SIGGRAPH 2017）**，16 页；PDF 来源 `https://igl.ethz.ch/projects/slim/SLIM2017.pdf`（200 OK，17,381,882 B）；项目页 `https://igl.ethz.ch/projects/slim/`；代码 `https://github.com/MichaelRabinovich/Scalable-Locally-Injective-Mappings`（另有 libigl 内置 `igl/slim.h`）。
- **DOI 歧义（如实记录）**：**Crossref 对同一篇文章返回两条记录** —— `10.1145/3072959.2983621`（title "Scalable Locally Injective Mappings"，36(4) p.1，2017-08-31）与 `10.1145/3072959.3126782`（title "Scalable locally injective mappings"，36(4) p.1，2017-07-20）；OpenAlex / Google Scholar 指向 `10.1145/2983621`（与上者的后缀相同）；**PDF 页眉是模板占位 `10.1145/XXXXXXX.YYYYYYY`**（ACM 预印本模板）。本页 `doi` 与 `url` 暂取 `10.1145/3072959.2983621`（日期与 36(4) 卷期吻合），**引用前建议二择一核对**。
- **作者与单位**：Michael Rabinovich（ETH Zurich）、Roi Poranne（ETH Zurich）、Daniele Panozzo（New York University）、Olga Sorkine-Hornung（ETH Zurich）。致谢：ERC iModel（StG-2012-306877）、Adobe 捐赠、Courant start-up；感谢 Shahar Kovalsky 提供 AQP 代码（所以 Table I 的对照是同一批数据）。
- **在库内的位置**：此前 SLIM 只在 [[Mesh Parameterization]]、[[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)|Lévy 2002]] 的「历史演化」与 2026 年各笔记里被当作背景名字；**今天正式入库**，并新建 [[Symmetric Dirichlet Energy]]（第 99 个概念）承载「障碍能量 / 局部单射」这一族。
- **与今日前沿的连线**：[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 把 SLIM 当作第一基线（libigl `igl::slim`），读它你会发现：**同一个 SD 能量，SLIM 的「每步变权重的稀疏系统 + 全局线搜索」被换成「缝三角 BPX 预条件 + 学习 V-cycle + 逐顶点截断」**——一个是 CPU 直接法的顶点，一个是 GPU 无矩阵的起点。
- **口径提醒**：
  - 时间数字来自 **12 核 Xeon 2.7 GHz + PARDISO**（2017），**不能与 2026 年 Apple M4 GPU 的数字直接比**；NePO 的重测（同一台 M4：libigl 316 ms / Accelerate 61 ms）才是 2026 的可比口径；
  - **「局部单射（无翻转）≠ 全局单射（无重叠）」**：SLIM 只保证前者；Table IV 的网格改进输给基线（Skull）；
  - 25M 面 80 分钟是 **单机 12 核 + PARDISO** 的 2017 年成绩；今天的 GPU 直接法（如 cuDSS）与无矩阵多重网格在 250K 级已改写这张表。
- **术语**：SLIM = Scalable Locally Injective Mappings；SD = Symmetric Dirichlet；AQP = Accelerated Quadratic Proxy；proxy energy = 代理能量；majorizer = 上界代理；IRLS = iteratively reweighted least squares；Hessian 非正定 ⇒ Newton 可能卡（Teran 2005 的 PSD 投影正则化）。
