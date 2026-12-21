---
type: concept
user_level: Normal
aliases: ["Screened Poisson Equation", "Screened Poisson", "屏蔽泊松方程", "筛选泊松方程", "screened Poisson equation", "dualized screening", "对偶筛选", "对偶 screening"]
prerequisites: ["[[Surface Reconstruction]]", "[[Multigrid]]", "泊松方程与变分（Galerkin 弱形式）", "内积与质量矩阵"]
first_introduced: "物理里的屏蔽势（Yukawa / Debye–Hückel）是同一算子；图形学里的数据保真 screening 见 Nehab 2005 / Bhat 2008；**稀疏点上的对偶 screened Poisson** 见 Kazhdan & Hoppe 2013"
---

# Screened Poisson Equation

> **一句话**：在泊松方程（或任何二阶椭圆算子）上加一个**零阶项**，把「解可以整体漂 / 远处的影响一直传」变成「解被锚在数据上、影响随距离指数衰减」：$(\Delta-\alpha)u=f$。**「screen（屏蔽）」就是加这一项。**
>
> **库里它有三种脸，别混**：① **全定义域**的传统 screened Poisson（图像 / 几何处理：$(\Delta-\alpha)u=\nabla\cdot V-\alpha f$）；② **稀疏点上的对偶 screening**（[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]]：$(\Delta-\alpha\tilde I)\chi=\nabla\cdot V$，$\tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$，离散后只是 $L+\alpha m$）；③ **隐式时间积分**（$(K+\Delta t^{-2}M)x=b$：质量项 $M$ 就是屏蔽项，$\alpha=\Delta t^{-2}$）。**同一个代数形状，差别只在「零阶内积定义在哪个测度上」。**

## Definition

### ① 连续形式（传统 screened Poisson）

给定引导场 $\vec V$ 与参考函数 $f$，最小化

$$
E(u)=\int_\Omega \big\lVert \nabla u-\vec V\big\rVert^2\,dx+\alpha\int_\Omega (u-f)^2\,dx,\qquad \alpha>0,
$$

Euler–Lagrange：

$$
(\Delta-\alpha)\,u=\nabla\cdot\vec V-\alpha f .
$$

- 若 $\nabla\cdot\vec V=0,\ f=0$：$(\Delta-\alpha)u=0$ —— 物理里的**屏蔽势**（Yukawa 势 / Debye–Hückel）：三维基本解 $G(r)=-\dfrac{e^{-\sqrt{\alpha}\,r}}{4\pi r}$，**屏蔽长度 $\ell=1/\sqrt\alpha$**；$\alpha\to0$ 时退化为泊松的 $-\frac{1}{4\pi r}$（长程）；
- 和泊松的差别一眼看出：$\Delta$ 是二阶、**零空间是常数**（Neumann 下解只确定到加性常数）；加上 $-\alpha$ 后**零空间没了、常数被钉住**，核从「$1/r$ 长程」变成「$e^{-r/\ell}/r$ 短程」。

### ② 稀疏点上的对偶形式（Kazhdan & Hoppe 2013）

梯度约束在**整个三维定义域**上积分，值约束只在**点集**上求和：

$$
E(\chi)=\langle\vec V-\nabla\chi,\vec V-\nabla\chi\rangle_{[0,1]^3}+\alpha\langle\chi,\chi\rangle_{(w,\mathcal P)},\qquad
\langle F,G\rangle_{(w,\mathcal P)}=\frac{\mathrm{Area}(\mathcal P)}{\sum_{p\in\mathcal P}w(p)}\sum_{p\in\mathcal P}w(p)\,F(p)\,G(p).
$$

一阶变分（附录 A）：

$$
(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V,\qquad
\langle\tilde I(F),G\rangle_{[0,1]^3}=\langle F,G\rangle_{(w,\mathcal P)}\ \ \forall G .
$$

- 用对偶映射 $I_{[0,1]^3}:f\mapsto\langle f,\cdot\rangle_{[0,1]^3}$、$I_{(w,\mathcal P)}:f\mapsto\langle f,\cdot\rangle_{(w,\mathcal P)}$ 写：$\ \tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$；
- 有限维基底下：**$\tilde I$ 的矩阵 $=M_{[0,1]^3}^{-1}\,M_{(w,\mathcal P)}$**（体质量矩阵的逆 × 点质量矩阵）；只要求 $M_{[0,1]^3}$ 可逆（线性无关的基即可）；
- 传统（同域）screened Poisson 的两个内积相同 ⇒ $\tilde I=\mathrm{Id}$ ⇒ 回到 ①。**「两个内积在不在同一个域」就是这个概念的分岔点。**

### ③ 弱形式（离散唯一要记住的式子）

取基 $\{B_i\}$，未知量 $\chi=\sum_i x_iB_i$：

$$
\underbrace{\langle\nabla B_i,\nabla B_j\rangle_{[0,1]^3}}_{L_{ij}}+\alpha\underbrace{\langle B_i,B_j\rangle_{(w,\mathcal P)}}_{m_{ij}},\qquad
b_i=\langle\vec V,\nabla B_i\rangle_{[0,1]^3}.
$$

即 $(L+\alpha m)x=b$。**$m_{ij}=\frac{\mathrm{Area}(\mathcal P)}{\sum w}\sum_p w(p)B_i(p)B_j(p)$ 只在「有样本同时落在两个支撑里」时非零 ⇒ $m$ 的支撑 $\subseteq L$ 的支撑 ⇒ 稀疏结构不变**。

### ④ 隐式时间积分形式（同一形状）

$$
\Big(K+\Delta t^{-2}M\Big)x=b
$$

是「$\tfrac12x^\top Kx+\frac{1}{2\Delta t^2}\lVert x-x_{\rm old}\rVert_M^2$」的一阶条件 —— **$M/\Delta t^2$ 正是屏蔽项，屏蔽系数 $\alpha=\Delta t^{-2}$**（[[Multigrid]] ⑥ 与 [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]] 都这么写）。$\alpha$ 大 ⇒ 惯性主导 ⇒ 耦合短程；$\alpha\to0$ ⇒ 静态极限 ⇒ 耦合贯穿全域。

## Core Principle

### ① 零阶项到底在「锚」什么

- 纯二阶算子的零空间（常数；Neumann 下整族加性常数）是「漂移」的来源：$u\mapsto u+c$ 不改变 $\nabla u$，所以数据只通过梯度进入时，**整体位置是自由的**；
- 加零阶项 = 给每个自由度一个「向数据靠」的弹簧；$\alpha$ 是弹簧刚度；
- 在重建里：2006 只有一个全局偏移 $\gamma$ 在治漂移（等效于一个极小的零阶项）；2013 把它走成**每个样本一个弹簧**（$\chi(p)=0$）。

### ② 同一种屏蔽，内积住在三个不同的测度上

| 场合 | 一阶项（梯度 / 刚度）的内积 | 零阶项（屏蔽）的内积 | 方程 / 系统 | 多出来的矩阵 |
|---|---|---|---|---|
| **传统 screened Poisson**（图像 / 几何处理；Nehab 2005；Bhat 2008；Chuang & Kazhdan 2011） | 全定义域 $\int_\Omega$ | **全定义域** $\int_\Omega$（对参考 $f$） | $(\Delta-\alpha)u=\nabla\cdot V-\alpha f$ | $\alpha M$（质量矩阵） |
| **稀疏对偶 screening**（[[Kazhdan 2013 — Screened Poisson Surface Reconstruction\|Kazhdan & Hoppe 2013]]） | 全立方体 $\int_{[0,1]^3}$ | **只在点集 $\mathcal P$ 上**（$w$ 加权，面积归一） | $(\Delta-\alpha\tilde I)\chi=\nabla\cdot V$，$\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$ | $\alpha m$，$m_{ij}=\sum_p w_pB_i(p)B_j(p)$（与 $L$ 同稀疏） |
| **隐式时间积分**（仿真；[[Multigrid]] ⑥ / [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes\|ParaBMG 2026]]） | 全定义域（刚度 $K$） | **全定义域**（质量 $M$：$\frac1{\Delta t^2}\int\rho\,uv$） | $(K+\Delta t^{-2}M)x=b$，$\alpha=\Delta t^{-2}$ | $M/\Delta t^2$ |

**判据三句话**：

1. **零阶内积住哪儿，决定屏蔽项长什么样**：住在体积里 ⇒ 质量矩阵；住在点上（测度为零）⇒ 对偶算子 $\tilde I$（方程里非局部，矩阵里稀疏）；住在惯性里 ⇒ $\Delta t^{-2}M$。
2. **屏蔽项从不改变矩阵的稀疏结构**（在上面三种里都是）：质量矩阵与刚度矩阵同图、点质量矩阵的支撑 $\subseteq$ 刚度矩阵、$M$ 与 $K$ 同图。
3. **「屏蔽长度」只在全定义域时有几何意义**（$1/\sqrt\alpha$ 或 $\sim\Delta t$）；稀疏点约束没有指数衰减的核，它的强度**随分辨率变**（所以有 $2^d$）。

### ③ 为什么「方程里多了一个非局部算子，矩阵里只多了一个稀疏块」

- 方程里的 $\tilde I$ 是抽象算子（对偶空间的语言）；**弱形式**只需 $\langle\tilde I\chi,B_i\rangle_{[0,1]^3}=\langle\chi,B_i\rangle_{(w,\mathcal P)}$ ⇒ 落进矩阵的就是 $m$；
- 换句话说：**$M^{-1}$ 从不真的被乘出来** —— 它被「测试函数 $B_i$」吃掉了。这也解释了良定义性为什么只要求 $M$ 可逆（而不要求 $M^{-1}m$ 被显式构造）。

### ④ 多层里为什么是 $2^d$

在八叉树深度 $d$ 上给筛选项乘 $2^d\alpha$：

- **量级论证**：细化一层，拉普拉斯量级 ×4、体积分 ×1/8 ⇒ 拉普拉斯项贡献缩 $1/2$；面积分 ×1/4 ⇒ 点值项缩 $1/4$。**每深一层乘 2 才保持两项平衡**；
- **尺度不变性（可证）**：点集缩放 $1/2$、$\tilde\chi(p)=\chi(2p)$ 时 $E_{\vec V}\to\frac12E_{\vec V}$、$E_{(w,\mathcal P)}\to\frac14E_{(w,\mathcal P)}$；逐层乘 2 使总能量只差常数 ⇒ **深度 $D$ 的解 ≡ 点缩放 $1/2$ 在 $D+1$ 的解**；
- **不加的后果**：解只在样本附近正确、向包围盒面**回到 0**，阈值化后出现**假曲面片**（[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|2013]] Fig. 2）。

### ⑤ 边界条件不是补丁，它决定「缺失数据处长成什么」

- **Dirichlet**（$u$ 在边界取定值，重建里 $\chi=-1/2$）：把解钉在边界 ⇒ 没数据的地方也被拉向边界值 ⇒ **自动封口（水密）**；
- **Neumann**（$\partial u/\partial n=0$）：**自然边界条件**（弱形式里不出现边界项）；数据缺失时允许面延伸到边界（Angel 只扫正面 —— Neumann 版本不封底）。**「水密」是 Dirichlet 的产物，不是泊松方程的必然**；
- 偏置：真穿过边界时 Neumann 倾向于让面**垂直穿出**。

### ⑥ 另一条解法：Monte Carlo（本库）

- [[Walk on Spheres]]（Sawhney 2020）把 Laplace / Poisson / **screened Poisson** / biharmonic 四类常系数椭圆 PDE 都写成随机游走（screened 的核乘一个 $\sigma$ 相关衰减）；
- [[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Walk on Stars 2023]] 在**纯 Neumann**（解只到加性常数）里用 **Tikhonov 正则 $\sigma$ 项**把问题钉住 —— 这就是 screened Poisson，$\sigma$ 是屏蔽参数；$Q_{\sigma,B}\in[0,1)$ 还能当俄罗斯轮盘赌的终止概率（详见该页「一处要核的细节」）。
- **同一算子：一边是确定性多重网格（Kazhdan 2013），一边是无网格 Monte Carlo（WoSt）** —— 对照着看能明白「屏蔽」在两边都是「给算子补上 0 阶质量」。

## Prerequisites

- **泊松方程 / 拉普拉斯算子**：$\Delta u=f$ 与 Green 函数 $1/r$ 的长程性；
- **变分法与弱形式 / Galerkin**：$\langle\nabla u,\nabla v\rangle=\langle f,v\rangle$；为什么测试函数吃掉边界项（Neumann 自然边界）；
- **内积与质量矩阵**：体上的 $\int FG$ vs 点上的 $\sum wF(p)G(p)$；$M_{ij}=\langle B_i,B_j\rangle$；
- **对偶空间**（理解 $\tilde I$ 用）：$f\mapsto\langle f,\cdot\rangle$；有限维里「质量矩阵 = 对偶映射的坐标」；
- **隐式时间积分**（理解 ④ 用）：$(K+\Delta t^{-2}M)x=b$ 从何而来；
- [[Surface Reconstruction]] / [[Multigrid]]：本库里的两个主战场。

## Historical Evolution

```text
物理里的屏蔽势（Yukawa 1935 / Debye–Hückel）    (Δ − k²)φ = −ρ；e^{−kr}/r 替代 1/r（本库外）
2003–2008 梯度域图像处理                      Poisson image editing 一族；Bhat 2008 的 2D screened Poisson Fourier 分析（本库外）
2005 Nehab 等                                 位置 + 法线同时拟合 = 已知 2D 域上的 screened Poisson（本库外）
2011 Chuang & Kazhdan                         用 screened Poisson 做交互各向异性几何处理（本库外）
2011 SSD（Calakli & Taubin）                  值=0 + 法线 + Hessian 正则（四阶；没有 screening 的名字，但把「拟合点」立住）（本库外）
  ↓
2013 ★ Kazhdan & Hoppe                        **稀疏点上的对偶 screening**：(Δ − αĨ)χ = ∇·V，
                                               Ĩ = I⁻¹∘I_(w,P)；L + αm 同稀疏；2^d 尺度无关；Neumann；O(|P|)
                                               （本库；成为工具链默认的「Poisson」）
  ↓
2020 Sawhney 等                               无网格 Monte Carlo 解 screened Poisson（本库）
2022 Hou 等 iPSR                              把 screened PSR 当黑盒迭代（α=10、Dirichlet）（本库）
2023 Sawhney 等 Walk on Stars                 Neumann + Tikhonov σ ⇒ screened Poisson 的采样核（本库）
2026 Lyu 等 ParaBMG / StiffGIPC 一系          (K + Δt⁻²M)x = b：Δt⁻² 就是屏蔽系数；α 扫描决定乘法/加法谁赢（本库）
```

**一句话**：**「屏蔽」这个词在物理里是「势的短程化」，在图像里是「把解拉向数据」，在仿真里是「惯性」，在重建里是「让等值面穿过样本」—— 同一个 $(\text{二阶算子})+(\text{权重}\times\text{零阶内积})$。**

## Important Papers

| 论文 | 年 | 在本页的位置 |
|---|---|---|
| [[Kazhdan 2013 — Screened Poisson Surface Reconstruction\|Kazhdan & Hoppe 2013]] | 2013 | **本页的正主（稀疏对偶版）**：能量式 3–4、$\tilde I=I^{-1}_{[0,1]^3}\circ I_{(w,\mathcal P)}$（式 6 + 附录 A）、$L+\alpha m$、$2^d$、Neumann、$O(\lvert P\rvert)$ —— **库内** |
| [[Kazhdan 2006 — Poisson Surface Reconstruction\|Kazhdan 2006]] | 2006 | **$\alpha=0$ 的极限**：$\Delta\chi=\nabla\cdot\vec V$；只有一个全局偏移 $\gamma$ —— **库内** |
| [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes\|Lyu 2026（ParaBMG）]] | 2026 | **隐式时间积分那一格**：$(K+\Delta t^{-2}M)x=b$，$\alpha$ 扫描 = 耦合长度扫描 —— **库内** |
| [[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions\|Sawhney 2023（Walk on Stars）]] | 2023 | **Monte Carlo 那条路**：Neumann 的加性常数用 Tikhonov $\sigma$（screened）钉住 —— **库内** |
| [[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains\|Sawhney 2020（MCP）]] | 2020 | 把 screened Poisson 列为四类可解 PDE 之一 —— **库内** |
| Nehab 等，*Efficiently Combining Positions and Normals for Precise 3D Geometry*（2005） | 2005 | **传统（同域）screened Poisson 的图形学出处** —— 库外；2013 §2 点名 |
| Bhat 等，*Fourier Analysis of the 2D Screened Poisson Equation for Gradient Domain Problems*（2008） | 2008 | 2D screened Poisson 的频域分析 —— 库外；2013 §1 引用 |
| Chuang & Kazhdan，*Interactive and Anisotropic Geometry Processing Using the Screened Poisson Equation*（2011） | 2011 | 用 screened Poisson 做几何处理 —— 库外；2013 §1 引用 |

## Related Concepts

- [[Surface Reconstruction]] —— 本页的主战场（$\chi$ 的零等值面）；2013 结清其 Gap #2；「水密 = 全局解 × Dirichlet」的修正在该页 §四。
- [[Multigrid]] —— 解 $(\Delta-\alpha\tilde I)\chi=\nabla\cdot\vec V$ 的机器；它的 ⑥「耦合长度（screening length）」讲的就是隐式积分里 $\alpha=\Delta t^{-2}$ 的同一件事；2013 的共形八叉树 + 累积向量把它推到 $O(|P|)$。
- [[Walk on Spheres]] / [[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Walk on Stars]] —— **同一方程的 Monte Carlo 解法**；WoSt 的 Tikhonov $\sigma$ 项 = 屏蔽项。
- [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]] —— 演化系统的 $(K+\Delta t^{-2}M)$；$\alpha$ 大 ⇒ 局部 ⇒ 加法多重网格赢。
- [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]] —— screened PSR 的**下游用户**（α=10、Dirichlet）。
- [[Isosurface Extraction]] —— 从 $\chi$ 取面；2013 的 $\chi\in\{\pm\frac12\}$ 使零等值面就是曲面。
- [[Normal Orientation]] —— 定向仍是上游前提（$\vec V$ 来自法线）。
- **别混**：[[Symmetric Dirichlet Energy]] 的 "Dirichlet" 是能量名（一阶导数平方泛函），**不是** Laplace 方程的 Dirichlet 边界条件 —— 只是同名。

## Technologies

- **PoissonRecon**（`mkazhdan/PoissonRecon`）—— Kazhdan 的参考实现，**就是 screened 版**；命令行 `--pointWeight`（= α）与边界开关。本库的「工业默认」。
- **CGAL / MeshLab / CloudCompare / Open3D** —— Poisson 入口都走这套实现（MeshLab 的滤镜名字就叫 *Screened Poisson Surface Reconstruction*）。
- **隐式时间积分器**（IPC 家族、StiffGIPC、AmgX 等）：$K+\Delta t^{-2}M$ 是它们的每步系统 —— 从这个角度看，**每个布料 / 软体求解器每天都在解 screened Poisson**。
- **Monte Carlo 椭圆求解器**（WoSt）：screened 的核 = 带衰变的采样距离核。

## Game Applications

| 用途 | 为什么是 screened Poisson |
|---|---|
| **扫描 / 摄影测量道具入库** | 默认的 Poisson 重建就是它：$\alpha$（`pointWeight`）调「贴点 vs 平滑」；Neumann 决定缺数据处是否封口 |
| **只扫了正面的模型** | Dirichlet 会在到达边界前封口（多出一个假底）；Neumann 让面延伸到边界（开口）—— 选择是输出拓扑的选择 |
| **闭环碰撞体 / 体素化底模** | 要 Dirichlet（或默认）的水密输出；iPSR 甚至固定 α=10 + Dirichlet 保闭合 |
| **布料 / 软体 / 破碎的每步系统** | $(K+\Delta t^{-2}M)x=b$ = 同一形状；$\alpha=\Delta t^{-2}$ 越大越「局部」，决定局部求解器够不够用 |
| **网格编辑 / 交互几何（离线工具）** | screened Poisson 的梯度域编辑：改梯度、解泊松、拉回数据（Chuang & Kazhdan 2011 一系） |

**不是运行时图形算法**；在资产管线里它是「离线的、一次性的」。

## Personal Knowledge

`Normal`。

**Easy 入口**：泊松方程、Laplacian、质量矩阵、隐式时间积分 $(K+\Delta t^{-2}M)x=b$ —— 做仿真 / 图形的人天天见。

**Normal 的核心三条**：
1. **定义**：$(二阶算子)+(\alpha\times 零阶内积)$；全定义域时是 $(\Delta-\alpha)u=f$（屏蔽长度 $1/\sqrt\alpha$，Green 函数 $e^{-\sqrt\alpha r}/r$）；
2. **三种内积**：体积（传统 / 质量矩阵）、**点集**（Kazhdan 2013：$\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$ ⇒ 离散 $L+\alpha m$，同稀疏）、惯性（$M/\Delta t^2$）；
3. **两个非显然细节**：点集版的多层权要 $2^d$（否则远处回 0 长假面）；边界 Dirichlet 封口 / Neumann 延伸（水密是边界条件的产物）。

**Hard**：
- $\tilde I$ 的良定义性（无限维不一定有、有限维只要 $M_{[0,1]^3}$ 可逆）；
- $2^d$ 的量级推导 + 尺度不变性证明（$E_V\to\frac12E_V$、$E_{(w,\mathcal P)}\to\frac14E_{(w,\mathcal P)}$）；
- 共形八叉树为什么让粗层解可由 $d-1$ 层系数表示；
- WoSt 的 $Q_{\sigma,B}$ 核与 $\sigma$（屏蔽参数）怎么进入采样概率。

## Learning Gap

1. **传统（同域）那一支无一手**：Nehab 2005、Bhat 2008、Chuang & Kazhdan 2011 都在库外 —— 「图像里的 screened Poisson 为什么能一眼看出是 $(\Delta-\alpha)u=f$」目前只有 2013 的转述。
2. **没亲手算过**：库内还没有一次二维复现（FFT 解 $(\Delta-\alpha)u=\nabla\cdot V$；再把点约束换成 $L+\alpha m$ 对比）。
3. **WoSt 的 screened 核细节未核**：[[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|WoSt 2023]] 自身 Notes 标明「一处要核的细节」—— $Q_{\sigma,B}$ 的具体形式。
4. **其他图形学出现地未清点**：tone mapping / 无缝编辑 / 网格编辑 / 梯度域形变里 screened Poisson 的分布，库内零样本。

## Next Step

1. **（30 分钟，最便宜）二维 numpy 实验**：在 $64^2$ 网格上解 $(\Delta-\alpha)u=\nabla\cdot V$（FFT 或稀疏直接法），扫 $\alpha$ 看解从「长程」变「局部」；再把值约束改成「只在 20 个点上」的 $\alpha m$，验证 $L+\alpha m$ 与「$(\Delta-\alpha\tilde I)$」数值一致。这与 [[Multigrid]] 的 Next Step 3（二维 V-cycle）是同一套代码的两半。
2. **（20 分钟）手推 2013 附录 A**：从 $\langle\tilde I(F),G\rangle=\langle F,G\rangle_{(w,\mathcal P)}$ 推到 $\tilde I=I^{-1}\circ I_{(w,\mathcal P)}$ 与 $M^{-1}m$，再写一遍 $2^d$ 的缩放论证。
3. **（可选）读 Nehab 2005 的 §3**（positions + normals 的最小二乘）—— 把「同域 screened Poisson」补成一手。
4. **（待办）核 WoSt 附录 A.2 的 $Q_{\sigma,B}$**：把「Monte Carlo 怎么解 screened」写进本页 ⑥。

## Notes

- **建页依据（2026-12-21）**：建页前 `grep -ril "screened poisson"`（Research 内，排除今日新论文）命中 **16 个文件** —— 其中概念页 2（[[Multigrid]]、[[Surface Reconstruction]]）、论文页 5（[[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]]、[[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]]、[[Sawhney 2020 — Monte Carlo Geometry Processing A Grid-Free Approach to PDE-Based Methods on Volumetric Domains|Sawhney 2020]]、[[Sawhney 2023 — Walk on Stars A Grid-Free Monte Carlo Method for PDEs with Neumann Boundary Conditions|Sawhney 2023]]、[[2026-10-15-DisplacementQueries — Geometric Queries on Tessellation-Free Displaced Surfaces|DisplacementQueries]]）、其余为 Daily / Index / PKM / Weekly；而 `ls Concepts/ | grep -i -E "screened|poisson|screen"` **为空** —— **这个词全库在用，却没有一页承载它**（与 [[Material Point Method]] / [[Symmetric Dirichlet Energy]] 同型）。今天 [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] 入库，同时 Multigrid / ParaBMG / Walk on Stars 三页都在说同一个形状 ⇒ 建页。
- **本页是第 100 个概念页**（12-15 第 95 [[Surface Reconstruction]]、12-16 第 96 [[Maximal Coupling]]、12-17 第 97 [[Projective Normal Field]]、12-18 第 98 [[Material Point Method]]、12-19 第 99 [[Symmetric Dirichlet Energy]]、12-20 无新概念）。
- **命名**：主名 `Screened Poisson Equation`（与 Kazhdan 2013 的摘要用词一致）；aliases 收「屏蔽泊松方程 / 筛选泊松方程 / Screened Poisson / dualized screening / 对偶 screening」。**不叫「屏蔽方程」**（太泛，图像里的 screen-space 不是它）。
- **口径提醒**：① 2013 的 $\chi\in\{+\frac12,-\frac12\}$（零点即等值面），2006 是 $\{0,1\}$ + 样本均值 $\gamma$；② 2013 的 $\alpha$ 是**能量里点值项的系数**（默认 4）；③ 传统形式若写成 $(\Delta-\alpha^2)u=f$，那个 $\alpha$ 是 $1/\ell$，与 2013 的 $\alpha$（$\sim1/\ell^2$）差一个平方 —— **对比数字前先看是哪一种写法**。
- **与 [[Multigrid]] ⑥ 的关系**：那边说的「$\alpha=\Delta t^{-2}$ 是屏蔽项、$\alpha$ 就是屏蔽系数的平方」用的正是传统写法；本页把它与两种别的内积并列，**三格一表**是 2026-12-21 新增的整理。
- **与 [[Surface Reconstruction]] 的分工**：那页讲「点云 → 曲线的四条路 + 方程决定失败模式」；本页只讲「加一个零阶项」这件数学事（及其三张脸）。
