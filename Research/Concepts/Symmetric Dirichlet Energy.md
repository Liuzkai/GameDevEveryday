---
type: concept
user_level: Normal
aliases: ["Symmetric Dirichlet Energy", "Symmetric Dirichlet", "SD 能量", "对称狄利克雷能量", "bijective energy", "Bijective Parameterization"]
prerequisites: ["Mesh Parameterization", "变形梯度 J 与奇异值", "能量最小化与线搜索", "ARAP"]
first_introduced: "2015（Smith & Schaefer《Bijective Parameterization with Free Boundaries》式 1 的 $E_D$；原文未用此名）；工程化求解器见 SLIM 2017"
---

# Symmetric Dirichlet Energy

> **一句话**：**「拉得越开越贵、压得越扁越贵、翻面即 $+\infty$」的畸变能量** —— $D(J)=\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2$。它是「无翻转参数化」这件事的**障碍函数（barrier）**：不需要显式约束 $\det J>0$，**最小化它本身就不会翻面**。
>
> **别混**：它不是 [[Corotated Elasticity|ARAP]]（ARAP 在退化时仍然有限，SD 在退化时 $+\infty$）；也不是「Dirichlet 能量」$\lVert J\rVert_F^2$ 单独一项（那一项**允许压扁**、会翻面）。

## Definition

对 2D 三角形（把参考三角形到参数三角形的仿射映射记为 $J\in\mathbb{R}^{2\times2}$）：

$$
D(J)=
\begin{cases}
\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2 = \displaystyle\sum_{i=1}^{2}\big(\sigma_i^2+\sigma_i^{-2}\big), & \det J>0,\\[4pt]
+\infty, & \det J\le 0.
\end{cases}
$$

- $\sigma_1,\sigma_2>0$ 是 $J$ 的两个奇异值；**$\sigma_i^2+\sigma_i^{-2}\ge2$**，等号在 $\sigma_i=1$（等距）成立；
- **最小值 = 4**（SLIM / Smith–Schaefer 的写法，$J$ 为旋转时 $2+2=4$）；
- **NePO 2026 用半口径** $\psi_{SD}=\frac12(\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2)$，**最小值 = 2.0** —— 它论文里的 $E_0$、$E_{fin}$ 与「excess SD ($E-2.0$)」都是这个口径。**读数字前先看是哪个口径**（差 2 倍）；
- 整个网格的能量：$E(x)=\sum_f A_f\,D(J_f(x))$（$A_f$ 是三角形面积；NePO 的 Table 1 里 $E$ 是逐三角形的平均口径，所以才有 $E\approx2.38$ 这种数）。

**为什么这一项能「防翻」**：$\det J\le0$ 时 $J$ 不可逆 / 反向，$\lVert J^{-1}\rVert_F^2$ 无穷大（更精确地说，随 $\det J\to0^+$ 按 $\sigma^{-2}$ 爆炸）——**翻面要跨过一道能量无穷高的墙**。配合「线搜索只在墙前停」（SLIM）或「逐三角形解析截断」（NePO 的 Local-LIT），就能在离散层面**保证 0 翻转**。

## Core Principle

### ① 两项各管什么

| 项 | 随奇异值 | 罚什么 | 若只有它 |
|---|---|---|---|
| $\lVert J\rVert_F^2=\sigma_1^2+\sigma_2^2$ | 越大越贵 | **拉伸**（面积放大、边拉长） | 允许把三角形压成一条线（$\sigma\to0$ 时能量 $\to0$）→ 会退化 / 翻面 |
| $\lVert J^{-1}\rVert_F^2=\sigma_1^{-2}+\sigma_2^{-2}$ | 越接近 0 越贵，$\sigma\to0$ 时 $\to+\infty$ | **压缩**（塌成细线）与 **$\det J\le0$** | 允许无限拉伸 |

**对称（symmetric）**= 这两项在「$J\leftrightarrow J^{-1}$」下互换（也就是「压缩 / 拉伸」对称）。这是它与「Dirichlet 能量」$\lVert J\rVert_F^2$ 的分别：**Dirichlet 只罚拉伸，不罚压缩**；SD 把「压扁」和「拉长」同等对待。

### ② 为什么 ARAP 不行、SD 行：收缩偏置（Fig 6）

ARAP 的畸变 $D_{ARAP}=\lVert J-R(J)\rVert_F^2$（$R$ 是最近旋转）在「趋于无穷压扁」时**仍然是有限的**——SLIM 的 Fig 6 说得很直白：**ARAP 把一个三角形压成一条线的畸变，等于把它缩到原面积 1/3 以下的畸变**。于是 ARAP 会「奖励压扁」：

- ARAP 在 Gargoyle（99K 面）上产生 **6K 个翻面三角形**（SLIM Fig 5）；
- 把 ARAP 直接加上线搜索也没用：**只要一个三角形退化，线搜索就把整个算法锁住**（SLIM §7 的「Why not ARAP with line search?」）；
- SD 的 $\sigma^{-2}$ 项让「压扁」变得无穷贵 ⇒ 不会主动压扁 ⇒ 配合 $\alpha_{\max}$ 或 Local-LIT 就 **0 翻转**。

### ③ 局部单射 ≠ 全局单射：SD 只保证前者

**SD 的 $+\infty$ 管的是「单个三角形的定向」**（$\det J>0$，局部单射），**不管「两个不相邻的三角形叠在一起」**（全局单射）。所以：

| 性质 | 含义 | SD 能量优化能保证吗 |
|---|---|---|
| **无翻转**（局部单射） | 每个 $\det J_T>0$ | ✅（$\infty$ 障碍 + 线搜索 / 截断） |
| **无重叠**（全局单射） | 任意两片区域不叠 | ❌ 只保证「不翻」；重叠要靠 **Tutte 凸边界**、组合条件（Campen 2016）或显式检测 |
| **边界不交叉** | 自由边界的对边不穿过 | ❌（非凸域会自交：SLIM 在 Slit-Saddle 上 3–4 次穿越；NePO 用 Planar-DAT 的排斥势才压住） |

**工程后果**：光照贴图 UV 的「漏光」来自重叠而不是翻转 —— **SD 能给你「无翻转」，给不了「无重叠」**（见 [[Mesh Parameterization]] 的「保证对照表」）。

**2026-12-20 补（边界不交那一行被谁管）**：原论文 [[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]] 自己就回答了——**单 chart 内**用局部支撑的边界障碍 $E_B=\max(0,\epsilon/d-1)^2$（$\epsilon$ = 3D seam 边长均值/4，空间哈希加速）+ 内点法解析奇点线搜索，把「边界不交」这一格补成 ✅（**边界自由、每步双射**）。SD / SLIM / NePO 之所以常被写成「只保局部单射」，是因为它们把 $E_B$ 那一半留给了外部（凸边界、Planar-DAT、检测后处理）——**不是 SD 管不了，是默认的求解器没带 $E_B$**。

### ④ 为什么它难优化：没有二次 majorizer

这是 SLIM 2017 §4 的**关键否定结论**，也是理解「为什么参数化求解器都长这样」的锁：

- 对 ARAP 这类**有限值**能量，存在二次 proxy $P^R(J)=\lVert J-R\rVert_F^2$ 同时满足「上界（majorizer）+ 梯度匹配 + 最近极小」⇒ 每一步最小化 proxy 就**保证能量单调下降**；
- 对 SD 这类**翻面 $+\infty$** 的能量，**任何二次函数在有限区间都有限** ⇒ **不可能**有二次 majorizer；
- 于是只能保留**梯度匹配**（一阶条件）：由此解出**加权 proxy**的 2×2 矩阵权重
  $$
  W=\Big(\tfrac12\nabla_J D(J)\,(J-R)^{-1}\Big)^{1/2} = U\,S_W\,U^\top,\qquad (S_W)_i=\sqrt{\frac{\sigma_i-\sigma_i^{-3}}{\sigma_i-1}},
  $$
  $\sigma_i\to1$ 时 $(S_W)_i\to4$。**「矩阵权重」在 SVD 下就是「每个奇异值一个标量权重（逐轴）」**；SD 的 $\nabla_S D=2(\sigma_i-\sigma_i^{-3})$ 让根号内恒非负，所以权重总能算出来（SLIM 式 32）；
- **下降不能只靠 proxy**：每一步解完稀疏系统得到方向 $d_k=\tilde x_k-x^{k-1}$ 后，要**线搜索**（$\alpha\le\alpha_{\max}$，最大无翻转步长）；
- **2026 年的新解法**：[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 把「全局线搜索」换成「**逐顶点 / 逐三角形解析截断**」（Local-LIT：对每个三角形解 $\det J_T(t)=0$ 的最小正根，逐顶点取 $\min$）—— 因为 GPU 上全局线搜索锁全网格。

### ⑤ 同一族的能量（SD 只是其中一个）

SLIM Table II 列的是「可分离等距能量」$D(\sigma)=\sum_i f_i(\sigma_i)$（$f_i$ 凸、在 $\sigma_i=1$ 最小）这一族；SD 是最简单的一个：

| 能量 | $D(\sigma_1,\sigma_2)$ | 特点 |
|---|---|---|
| **Symmetric Dirichlet** | $\sum_i(\sigma_i^2+\sigma_i^{-2})$ | 最常用；$+\infty$ 墙；$\nabla_S D_i = 2(\sigma_i-\sigma_i^{-3})$ |
| **Exponential Dirichlet / Exponential SD** | $\exp(\cdot)$ 形式 | 更陡的墙；SLIM Table IV 网格改进用的就是它 |
| **Hencky strain** | $\sum_i(\log\sigma_i)^2$ 一系 | 对数应变（$\sigma\to0$ 时也只对数增长 → **墙不够高？** 要小心） |
| **AMIPS**（Fu 2015） | $\exp(s\,D_{iso})$，$D_{iso}=\frac12(\frac{\operatorname{tr}(J^\top J)}{\det J}+\frac12(\det J+\det J^{-1}))$ | **非旋转不变** ⇒ SLIM 要把 $R$ 换成 $\Lambda$ 才能用 |
| **Conformal AMIPS 2D / 3D** | $\operatorname{tr}(J^\top J)/\det(J)^{2/d}$ 的指数形式 | 保角族 |

**同一个思想的一般化**：把「最近旋转 $R$」换成「最近的 $\Lambda=US_\Lambda V^\top$」（可分离严格凸时令 $\partial D/\partial\sigma_i=0$ 定 $(S_\Lambda)_i$）—— SD 是 $\Lambda=R$ 的特例。

### ⑥ 代价：它很「硬」

- SD 在 $\sigma\to0$ 时按 $\sigma^{-2}$ 爆炸 ⇒ Tutte 初始化的**塌缩尖点**（$\sigma_2\sim10^{-4}$）让 Hessian 元素到 $10^{16}$（NePO §1 的「局部刚度各向异性」）——**SD 的墙既是保证，也是数值困难的来源**；
- 对**极端压缩**的图形（极细长三角形、非均匀网格）SD 的 Hessian 病态，求解器要么慢（SLIM 近极小需 ~500K 次迭代，Fig 19）要么要用预处理 / 多层（NePO 的缝三角 BPX）；
- **不是凸的**（$\sigma_i^2+\sigma_i^{-2}$ 在 $\sigma$ 上凸，但 $J\mapsto$ 奇异值不是线性的；有多个局部极小）；Hessian 可能非正定（Teran 2005 的做法是逐面投影到 PSD 再 Newton）。

## Prerequisites

- **[[Mesh Parameterization]]**：为什么要有「局部单射」这条要求；UV / lightmap / 三联流水线；
- **[[Corotated Elasticity]] 与 ARAP**：$\lVert J-R\rVert_F^2$ 与「局部/全局」——SD 是它的「加墙版」；
- **奇异值分解（SVD）**：$J=U\Sigma V^\top$，$\sigma_i$ 的几何含义（两个主轴的长度缩放）；$\det J=\sigma_1\sigma_2$；
- **线搜索与 Wolfe 条件**：为什么「方向对」不等于「一步能走」（SD 的 $\infty$ 墙前要回退）；
- 一点**凸分析 / majorization-minimization**：上界代理三性质（SLIM 式 11–13）。

## Historical Evolution

```text
1993–2000  cotangent 权 / MIPS（Hormann–Greiner）  最早的畸变能量与「无翻转」想法（本库外）
2002  Lévy 等 LSCM                            共形、线性、自由边界、可证无翻转（本库）
2004–2007  ARAP                               局部/全局；但会翻面、有收缩偏置（本库外）
2012  Lipman                                 Bounded distortion 空间（本库外）
2015  ★ Smith–Schaefer                      ED（式 1）+ 边界障碍 EB + 解析奇点内点法：自由边界、每步双射（本库；今日能量的正式化）
2016  Kovalsky 等 AQP                        固定 Laplacian 的二次代理（本库外）
2017  ★ Rabinovich 等 SLIM                  加权 proxy（2×2 矩阵权重，SVD 下逐轴）+ 线搜索；SD 的工业级求解器（本库）
2017  Shtengel 等 Composite Majorization      复合 majorizer（本库外）
2020  Du 等 LIM                               提升单纯形 / 翻面解缠（本库外）
2021  Garanzha 等 Foldover-Free Maps 50 行     正则化 + 保翻面（本库外）
2026  ★ Zhu NePO                             同一 SD，GPU 无矩阵 + 学习 V-cycle + Local-LIT（本库）
```

**演化逻辑**：能量本身 **2015 年后基本没变**（SD 作为「无翻转」的标准障碍）；变的是**「每步怎么解」**：直接法（SLIM 2017）→ 多重网格 / 学习优化器（NePO 2026）。

## Important Papers

| 论文 | 年 | 在本页的位置 |
|---|---|---|
| [[Smith 2015 — Bijective Parameterization with Free Boundaries\|Smith & Schaefer 2015]] | 2015 | **能量的正式化（式 1）+ 无翻转最大步长 $t_{\max}$（式 4）+ 边界障碍 $E_B$** —— 原文叫 "our isometric distortion $E_D$"；**库内**（2026-12-20 入库） |
| [[Rabinovich — Scalable Locally Injective Mappings (2017)\|Rabinovich et al. 2017（SLIM）]] | 2017 | **工业级求解器**：矩阵权重 $W$ 的闭式（式 20 / 28 / 32）、无 majorizer 的论证、线搜索、百万面级；**库内** |
| [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization\|Zhu 2026（NePO）]] | 2026 | **同一 SD 的 GPU 路线**：缝三角对角 Galerkin BPX + 学习 V-cycle + Local-LIT；Table 1/2 全部是 SD 口径（$E-2$）—— **库内** |
| Fu 等，*Computing Locally Injective Mappings by Advanced MIPS*（AMIPS，2015） | 2015 | 指数型非旋转不变能量 —— 库外；SLIM Table II 对照 |
| [[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)\|Lévy et al. 2002（LSCM）]] | 2002 | 前史：共形（无 $\infty$ 墙，只保证无翻转）—— **库内** |
| Du 等，*Lifting Simplices to Find Injectivity*（LIM，2020） | 2020 | 翻面解缠的基准；NePO Table 6 的对手 —— 库外 |
| Garanzha 等，*Foldover-Free Maps in 50 Lines of Code*（2021） | 2021 | 把「无翻转」做成极简算法的另一条路；NePO 用其能量做零样本测试 —— 库外 |
| Kovalsky 等，*Accelerated Quadratic Proxy*（AQP，2016） | 2016 | 固定 Laplacian 的二次代理；SLIM 比它快 2–14× —— 库外 |
| Shtengel 等，*Composite Majorization*（2017） | 2017 | 复合 majorizer，把 SLIM 推广到更多能量 —— 库外 |

## Related Concepts

- **[[Mesh Parameterization]]** —— 本页的母页：三条目标、局部/全局单射、保证对照表、LSCM 流水线。**SD 是「保证对照表」里「无翻转」那一列的数学基础**；
- **[[Corotated Elasticity]]** —— ARAP 的连续版本；SD 与 ARAP 的差别就是「有没有 $\infty$ 墙 / 有没有收缩偏置」（本页 ②）；
- **[[Multigrid]]** —— SD 的 Hessian 病态（尖点 $10^{16}$）是多尺度预条件的动机（NePO）；SLIM 的全局步由稀疏直接法解（PARDISO）；
- **[[2026-10-22-Kaushik — A Tutte-Like Theorem for Injective Flows on Meshes|Kaushik & Aigerman 2026]]** —— 「单射」的数学从映射到流；同一个词、不同对象；
- **[[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]]** —— 无关（物理仿真），只是同一批「2026 年 12 月」的库内邻居；
- **[[Walk on Spheres]]** 等「Dirichlet」名字的邻近概念 —— **只是同名**：这里的 Dirichlet 是「一阶导数平方」泛函（$\int\lVert\nabla u\rVert^2$）的离散版，与 Laplace 方程的 Dirichlet 边界条件没有直接关系。

## Technologies

- **libigl `igl::slim`**：SLIM 的开源实现（与论文同一批作者，`igl/slim.h`）；SLIM 论文的基线数字就用它；
- **SLIM 原实现**：`github.com/MichaelRabinovich/Scalable-Locally-Injective-Mappings`（C++，PARDISO 一系；12 核 Xeon 2.7 GHz 上 470K 面 13.5 s）；
- **NePO（2026）**：PyTorch 2.15 FP32 / Apple M4 GPU MPS 的原型（`github.com/zlyfunction/nepo`；本次 GitHub API 限流未核实）；Python 调度 ~26 ms/iter；
- **DCC 的 UV 工具**：`Unwrap` / `AutoUV` 用的是 LSCM / ABF / 投影展开之一（**未核实**）；SD 更多出现在**研究 / 工具链**与「翻面修复」场景；
- **数值核心**：稀疏 Cholesky（PARDISO / Accelerate / SimplicialLDLT）或 GPU 无矩阵 PCG（Jacobi / SA-BPX / 缝三角 BPX）；范数 / 能量评估逐三角形向量化。

## Game Applications

- **离线 UV 展开（albedo / lightmap）**：当 LSCM/ABF 在细长三角形或扫描网格上翻面时，SD 的 $\infty$ 墙是「**保证不翻**」的那条路；代价是每次重解稀疏系统（离线可接受）；
- **光照贴图 UV**：SD 只保证「无翻转」，**不保证无重叠**——漏光问题仍需切片 + 检测后处理；
- **网格改进 / remesh**：指数 Dirichlet（SD 的指数变体，SLIM Table IV）能同时抬最小角、降能量（除 Skull 外全胜 BD/AMIPS 基线）；
- **3D 体变形**：SD 的 3D 版本（四面体，$D=\sum_i(\sigma_i^2+\sigma_i^{-2})$ over 3 singular values）用于「无翻面」的体参数化（SLIM §7，48K / 250K 四面体）；
- **不适用**：运行时（UV 是静态资产）；「全局双射 / 无重叠」的硬保证（SD 给不了）；「整数平移 / UDIM 无缝」（SLIM 的 seamless 不支持 integer-grid maps）。

## Personal Knowledge

`Normal`。

**Easy 入口**：
- 「UV 展开时三角形被压扁 / 翻面 = 局部不单射」；
- 「拉长要罚、压扁也要罚 —— 对称」；
- 「翻面 = 能量无穷大 → 优化器不敢跨过去」。

**Normal 的核心三条**：
1. **定义与两个口径**：$D=\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2$（min 4）；NePO 的 $\frac12$ 口径（min 2，$E-2$ 是 excess）；逐三角形面积加权 $E=\sum A_fD(J_f)$；
2. **为什么是「障碍」**：$\det J\le0\Rightarrow+\infty$；对比 ARAP 的收缩偏置（Fig 6）与 Gargoyle 6K 翻面；只保证**局部**单射（无翻转），不保证全局单射（无重叠）与边界不交叉；
3. **怎么算**：没有二次 majorizer（$\infty$ 墙）⇒ SLIM 用「梯度匹配」解出 2×2 矩阵权重 $W$（SVD 下逐轴标量：$\sqrt{(\sigma-\sigma^{-3})/(\sigma-1)}$，$\sigma\to1$ 极限 4）+ 线搜索；NePO 把线搜索换成 Local-LIT 逐三角形解析截断。

**Hard**：
- 式（29）的条件 $\nabla_SD(S_J)(S_J-I)\succeq0$ 对「可分离凸 $f_i$、$\sigma_i=1$ 最小」为什么恒成立；
- 一般 $\Lambda$ 推广（式 37–39）与 App B.2 的证明；
- SD 的 Hessian（4×4，NePO 用 Smith 2019 的解析特征系）长什么、为什么病态、$\epsilon_{spd}=10^{-8}$ 的钳位；
- $\det J(t)=at^2+bt+c$ 的推导（沿参考步 $t$ 的 Jacobian 线性 ⇒ 行列式二次）；
- SD 与 Hencky / Exponential / AMIPS 的差别在数值上体现为什么（哪家更陡、谁有 $+\infty$ 墙）。

## Learning Gap

| 缺口 | 为什么重要 | 补法 |
|---|---|---|
| ~~**Smith & Schaefer 2015 原文未读**~~ ✅ **2026-12-20 已结清** | SD 能量的正式化与无翻转最大步长 $\alpha_{\max}$ 是 SLIM 线搜索的全部来源；库内只有二手 | 已入库 [[Smith 2015 — Bijective Parameterization with Free Boundaries\|Smith & Schaefer 2015]]（11 图 + PDF）：式 1–3 的能量、§3.3 的奇点线搜索、§3.2 的 $E_B$ |
| **「无翻转」的判定与生产验收** | 「无翻转 ≠ 无重叠」这条会直接影响 lightmap 输出现场 | 见 [[Mesh Parameterization]] 的 Next Step：拿一个 lightmap UV 在 Blender 里看岛有没有叠 |
| **Hessian 的解析特征系（Smith 2019）** | NePO 用它做 4×4 特征分解；不理解就看不懂 $H^{\pm1/2}$ 的闭式 | 先接受「4×4 对称矩阵，逐三角形解析特征值」的结论；要用时再补 |
| **$\det J$ 在 3D 的对应物** | 3D 体参数化里 $\det J>0$ 的障碍怎么写、为什么更难 | SLIM §7 的 3D 应用只是转述；需查 3D SD / Garanzha / LIM 一手 |

## Next Step

1. **（20 分钟）读 [[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]] 的 §4（式 11–20）**：亲手把 $W=\big(\frac12\nabla D(J)(J-R)^{-1}\big)^{1/2}$ 从「梯度匹配」推一遍；
2. **（30 分钟）读 [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 的 §1 与 §3（两个病）**：把「尖点 $\sigma_2\sim10^{-4}$ ⇒ Hessian $10^{16}$」与「$\lVert J^{-1}\rVert_F^2$ 的 $\sigma^{-2}$ 爆炸」连起来 —— **墙的高度就是数值困难的源头**；
3. **（可选 30 分钟实验）**：在 libigl 里调 `igl::slim` 跑一个小网格，改能量（SD / 指数 / ARAP）看翻面数 —— 把「ARAP 会翻、SD 不会」变成手感；
4. ~~**待办**：若批次里出现「Smith & Schaefer 2015 的 PDF 可下载源」，把它入库为经典。~~ ✅ **2026-12-20 已做**：作者主页 PDF 已入库（[[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]]，11 图）。

## Notes

- **建页依据（2026-12-19）**：`grep -ril "symmetric dirichlet"`（Research 内）→ **0 个文件**；`grep -ril "local.*injectiv\|局部单射"` → 建页前 5 个文件（无专页）；`grep -rliw "arap"` → 建页前 15 个文件（无专页）；`ls Concepts/ | grep -i -E "dirich|inject|arap"` 为空 —— **能量被反复点名、没有编号**（与 [[Material Point Method]] / [[Projective Normal Field]] / [[Maximal Coupling]] / [[Kernel Truncation]] 同型）。今天是经典篇 [[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]] 入库 + 前沿篇 [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]] 用同一个能量 ⇒ 建页。
- **本页是第 99 个概念页**（12-15 第 95 [[Surface Reconstruction]]、12-16 第 96 [[Maximal Coupling]]、12-17 第 97 [[Projective Normal Field]]、12-18 第 98 [[Material Point Method]]）。
- **命名**：主名取英文 `Symmetric Dirichlet Energy`；aliases 收「SD 能量 / 对称狄利克雷能量 / Symmetric Dirichlet / bijective energy」。**不叫「狄利克雷能量」**（那通常指 $\lVert J\rVert_F^2$ 或 $\int\lVert\nabla u\rVert^2$，与此不同）。
- **口径提醒（本页最容易被数字绊倒的地方）**：
  - **SLIM / Smith–Schaefer 口径**：$D=\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2$，**最小 4**；
  - **NePO 口径**：$\psi_{SD}=\frac12(\cdot)$，**最小 2**（Table 1 的 $E_{fin}\approx2.3$、$E_0=2.87\times10^5$、「excess SD $E-2.0$」都是半口径）；
  - 比较两篇论文的数字前，**先乘 2 或除 2**。
- **与 [[Corotated Elasticity]] / ARAP 的分工**：那几页讲「$\lVert J-R\rVert_F^2$ 与局部/全局」；本页只讲「加了 $\lVert J^{-1}\rVert_F^2$ 这一道墙之后发生了什么」。
- **与 [[Mesh Parameterization]] 的分工**：那一页是「领域地图」（三个目标、三步流水线、保证对照表）；本页是「一种能量」（定义、为什么、怎么算、局限）。
- **库内时间线（可点）**：[[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]]（式 1 的定义 + $E_B$ + $t_{\max}$）→ [[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)|LSCM 2002]] → [[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]（SD 的工业级求解器）→ [[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]]（SD 的 GPU 无矩阵路线）。
- **2026-12-20 入库补记**：原文（[[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]]）把式 1 叫 **"our isometric distortion $E_D$"**，**没有出现 "Symmetric Dirichlet" 字样**——「SD」这个名字是后来（SLIM 2017 一系）叫开的；更早的相近形式是 Schreiner 等 2004 的 symmetric stretch energy（面积加权不同）。原文的允许度量族（$\sigma_1\to0\Rightarrow\infty$）正是本页 ② 的出处：共形 $\sigma_2/\sigma_1$、MIPS、max isometric、isometric $\sqrt{\sigma_2^2+\sigma_1^{-2}}$、SD；LSCM $(\sigma_1-\sigma_2)^2$ 与 ARAP $(\sigma_1-1)^2+(\sigma_2-1)^2$ 在 $\sigma_1=0$ 有限 ⇒ 会翻面。
- **⚠️ 书目纠错（2026-12-20）**：本页旧版在 Important Papers 里把原文记成《Bijective Parametric Mappings with the Symmetric Dirichlet》+ `arXiv:1502.03808`。实测该 arXiv 号是 James 等《Gravitational Lensing by Spinning Black Holes in Astrophysics, and in the Movie Interstellar》（完全无关）；正确书目是 **ACM TOG 34(4):1–9, 2015-07-27, DOI 10.1145/2766947**。[[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]、[[2026-12-19-Zhu — NePO Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization|NePO 2026]]、[[2026-12-19]] 已同步改正。
