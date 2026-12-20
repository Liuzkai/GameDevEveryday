---
type: paper
title: "NePO: Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization"
authors: ["Leyi Zhu"]
year: 2026
published: 2026-12-17
venue: "arXiv preprint arXiv:2612.29053v1 [cs.GR]（math.NA cross-list），12 页 8 图 7 表，项目页 zlyfunction.github.io/nepo"
url: "https://arxiv.org/abs/2612.29053"
doi: ""
code: "https://github.com/zlyfunction/nepo"
project_page: "https://zlyfunction.github.io/nepo/"
category: ["geometry-processing", "parameterization", "multigrid", "learned-optimization", "gpu", "injectivity"]
importance: A
historical_importance: 3
game_relevance: 3
production_readiness: Research
user_level: Hard
status: unread
---

# Zhu — NePO: Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization (2026)

## TL;DR

**同一个 [[Symmetric Dirichlet Energy]] 能量，十年前靠「每个三角形一个 2×2 矩阵权重 + 解一次稀疏直接系统」（[[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]）；今天这篇说：**那套直接分解在 GPU 上没有路**（fill-in 超线性）——把同一件事改成**无矩阵（matrix-free）**：**缝三角对角 Galerkin BPX 预条件**（多尺度）+ **学出来的 V-cycle 块**（NePO-Multi，11.37 万参数，只在小合成网格上无监督训练 823 s），再加两层逐顶点 / 逐方向的安全截断。**

- **问题**：低畸变、无翻转（局部单射）的曲面参数化，主流求解器（SLIM、Composite Majorization）是 **CPU 稀疏直接分解** —— fill-in 随面片数超线性（$O(N^{1.5})$–$O(N^2)$）；GPU 上的无矩阵替代（对角 Newton、L-BFGS、1-hop GNN 优化器）每步 $O(N)$，但在弯曲曲面上**收敛很慢**，因为有**两个病**：
  1. **局部刚度各向异性**：Tutte 初始化的塌缩尖点（$\sigma_2\approx10^{-4}$）让 Hessian 元素到 $10^{16}$，而平滑区只有 $\sim10^2$ —— 对角预条件 / 一阶方法都被这几颗尖点卡死；
  2. **椭圆直径瓶颈**：低频误差要跨过 $O(N^{1/2})$ 的网格直径才能被一阶 1-hop 模板抹平 —— 不是「步长不对」，是「信息传不过去」。
- **组件一：缝三角对角 Galerkin BPX**（§4，Lemma 4.1 是全篇最漂亮的一步）。**分段常数聚合 $P_\ell$ 下，簇内三角形的有限元梯度因平移不变性互相抵消**（$\sum_{a\in T} w_{T,a}=0$）⇒ Galerkin 粗算子 $P_\ell^\top H_{\mathrm{FEM}} P_\ell$ 的**精确对角块**只剩跨簇的**缝三角**：2-簇缝三角把对角块 $B_{T,d}$ scatter 给对面两簇，3-簇缝三角各 scatter $B_{T,a}$。全部是 **$O(F)$ 次 scatter**、**零稀疏矩阵、零簇内剪切**，还复用细层 SVD。加法预条件 $M^{-1}_{\mathrm{BPX}}=H_0^{-1}+w_c\sum_{\ell=1}^L P_\ell H_\ell^{-1}P_\ell^\top$，贪心 MIS-1 并行聚合每层粗化 ≈5.5×，$L\le5$。
- **组件二：NePO-Multi** —— 学的是 V-cycle 的**残差块**，不是「预测顶点位置」：先白化 $\tilde p_i=-H_i^{-1/2}g_i$（$H$ 用闭式 Cayley–Hamilton 求逆平方根）、median 尺度 $S_{\mathrm{white}}$、$\operatorname{asinh}$ 径向压缩；节点特征 20 通道（当前 + 3 步历史的白化方向 8、施加步长历史 6、局部刚度不变量 4、边界 / 截断标志 2），中层 6 通道粗缝对角量；输出 $\Delta u_\ell=w_c H_\ell^{-1/2}(\tilde p_\ell+S_\ell\operatorname{cap}_3(d_\ell))$，细层再用网络预测步长 $s_k=0.5\exp(l_{pred})$；**严格 SO(2) 等变**（规范坐标系变换），cap 把方向截到 $C$（细 6、粗 3）。
- **安全层（0 翻转的真正来源）**：**Local-LIT** —— 每个三角形 $\det J_T(t)$ 是 $t$ 的二次式，解析求最小正根 $t^*_T$（$\det=\epsilon_A A_T(0)$，$\epsilon_A=10^{-5}$），逐顶点取 $\alpha_i\leftarrow\alpha_i\min_{T\ni i}\gamma t^*_T$（$\gamma=0.85$），$\le8$ 遍并行 `scatter_reduce(amin)`；**Planar-DAT** —— $C^2$ 三次边界排斥势（$r_c=0.045, k_c=150$）+ 方向自适应截断 + 2D CCD（把穿越时间钳到 $0.8\,t_{toi}$）；再加能量 safeguard（$E>1.05E_k$ 折半最多 4×）与 STE。原文直言：**「learning governs convergence rate and numerical stability」**，0 翻转是截断给的，不是网络给的。
- **训练极省**：32 个合成小网格（14×14→38×38，≤2.7K 面，8 个程序化生成族），无监督直接最小化能量，4,000 步、Apple M4 GPU **823 s**；113.7K 参数、hidden 56。**零样本地**迁移到 236 个外部网格、ARAP 畸变（Table 6）、翻面解缠（Table 6）、无脚手架边界单射（Table 5）。
- **数字（要连着冷水一起记）**：
  - **Bunny**（9.4K 顶点 / 18.6K 面，$E_0=2.87\times10^5$）：NePO $E_{@100}=34.86$、$E_{fin}=7.025$（200 步，safeguard 触发 97 次，**未达 1.05×SLIM**）；SLIM $E_{fin}=3.705$（libigl 316 ms / Accelerate 61 ms）。**极奇异的网格上 NePO 还差一截**；
  - **Ogre**（20.0K / 39.9K，$E_0=43.73$）：NePO 200 步 $E_{fin}=2.380$、追到 1.05×SLIM 用 **6162 ms**（safeguard 5）；SLIM 2.336（libigl 704 ms / Accelerate 114 ms）。**接近，但不更快**；
  - **Peaks 1K→100K**：NePO 每次迭代 26.2→98.2 ms、迭代 7→108 次；SLIM(libigl) 1.2→433.4 ms/次、3 次；**Accelerate 超节点 Cholesky 250K Dome 总墙钟 0.80 s，仍是最快**（NePO 100 次 20.17 s）；
  - **无矩阵家族内部**：Seam-BPX 比 Jacobi 快 1.7×–3.4×（T2T）、250K 处 PCG 残差低 **7×**（2.63e-2 vs 1.80e-1，50 次内 CG）；比 SA-BPX 快 1.2×–3.2×；外层 Newton 迭代数几乎不随分辨率涨（4–6 直至 250K）；
  - **236 个外部网格（不重训）**：26 个经典模型 **中位比 1.001× SLIM**（80.8% ≤1.05×、84.6% ≤1.20×）；Liu 2018 的 200 个网格：**中位比 2.502×**、**0 NaN**（未学的 BPX+LIT 16% NaN）、$E_0<100$ 的 50 个 **1.035×**；$E_0\ge10^4$ 的 62 个 **中位比 18,071×**（$E_{fin}$ 中位 95,047）—— 难看的那一栏作者没有藏。
- **冷水**：① **CPU 直接法在 2D 圆盘 ≤250K 上总墙钟仍最快**（250K：0.80 s vs Seam-BPX PCG 2.92 s vs NePO 20.17 s）；② Python 调度 ~26 ms/迭代，需原生 CUDA/Metal 融合；③ 3D 四面体扩展（Seam-Tet）**10 个网格输 9 个**（旋转锁定：3D 弹性近零空间每簇含 3 个转动模态，只有平移基的 3×3 对角块表达不了），对 3D MAS 全输；④ 试过 12.9K 参数的摊销学习 SPD 预条件器放进 PN-PCG，输给 Seam-BPX（Ogre 3.14 s vs 2.99 s）；⑤ 极端奇异（$E_0\ge10^4$）FP32 远落后 FP64 Cholesky；⑥ **「Developed in collaboration with Google Gemini」**（致谢：算法探索、求解器实现、实验基准、论文写作 —— 单作者 + LLM 协作的 2026 样本，读时要多一分对数字的独立核对）。

![[Research/Files/Pictures/Zhu 2026 — 图1 Ogre零样本 Tutte初始化到NePO优化.png]]
**读图**：未见过的 Ogre 曲面（39.9K 面，红 = 开边界）。(a) 3D 输入；(b) 无翻转的 Tutte 初始化，$E_0=43.73$，角 / 耳 / 鼻处强烈面积压缩；(c) NePO-Multi 零样本跑 200 步 GPU V-cycle 后 $E=2.380$、**0 翻转**，逼近 C++ libigl SLIM 的 2.336；(d) 同一模型用在**非凸 Slit-Saddle（5K 面）**：无约束 SLIM 自交 4 次，NePO-Multi + 三次边界排斥 + 2D Planar-DAT 在**没有环境脚手架网格**的情况下做到 **0 翻转 0 边界穿越**（$E_{SD}=2.313$）。（Fig. 1，Zhu 2026）

## Problem

**一句话**：给定一个 3D 三角网格（圆盘拓扑），求一个到平面的低畸变映射 $U$，**逐三角形保持定向（$\det J_T>0$）且全局不重叠** —— 也就是最小化 [[Symmetric Dirichlet Energy]] 这类「翻转即 $+\infty$」的障碍能量。工业里它就是 **UV 展开**（见 [[Mesh Parameterization]]）；难点是**既要质量（低畸变 + 无翻转），又要规模（十万级面片）**。

**为什么现有的 GPU 无矩阵方法解不动**（§1，两个病，全文的靶子）：

| 病 | 表现 | 为什么一阶 / 对角方法死在这里 |
|---|---|---|
| **局部刚度各向异性** | Tutte 初始化的塌缩尖点：$\sigma_2\approx10^{-4}$ ⇒ Hessian 元素 $\sim10^{16}$，平滑区只有 $\sim10^2$ | 对角预条件给每个自由度一个标量；尖点处 Hessian 的**方向**差异（一个方向极硬、另一个极软）被抹平 ⇒ 步长被最硬的方向锁死，其余方向几乎不动 |
| **椭圆直径瓶颈** | 低频误差要跨网格直径 $O(N^{1/2})$ 才对消 | 1-hop 模板（Jacobi、GNN 的局部消息传递、L-BFGS 的记忆）每步只把信息传一格 ⇒ 迭代数 $\propto$ 直径 |

**两条已知道路各自的短板**：

- **CPU 稀疏直接法**（SLIM 的全局步、Composite Majorization / Newton 型 majorizer）：每步解一个**随权重变化**的稀疏系统，符号分解能复用、数值分解不能；fill-in $O(N^{1.5}$–$N^2)$，且 **GPU 上没有高效的稀疏 Cholesky**。
- **GPU 无矩阵一阶法**（对角 Newton / PN-PCG、L-BFGS、Anderson、NeDO 的 1-hop GNN 优化器）：每步 $O(N)$、能上 GPU，但**迭代数爆炸**（Table 1：Ogre 上 Jacobi 2.360 / SA-BPX 2.334 / L-BFGS 12.881 / PN+LIT 直接卡在 42.90；Bunny 上 SA-BPX 79,399、Jacobi 121.52、L-BFGS 1003.4）。

**作者的主张**：不要二选一 —— **「多尺度预条件」治病 1 + 病 2 的线性部分，「学出来的 V-cycle 残差块」治非线性 / 障碍部分**，再用**逐顶点解析截断**把「不翻转」这件事从「网络的自觉」变成「几何的保证」。

## Historical Context

```text
1963  Tutte                 凸边界重心嵌入：只需求解一次线性系统，且可证双射（本库外）
1997  Floater               重心权推广到任意凸组合（本库外）
2000  MIPS（Hormann–Greiner） 首个自由边界非线性能量（本库外）
2002  ★ Lévy 等             LSCM：复线性最小二乘，自由边界 + 可证无翻转（本库）
2004  Liu 等 / 2007 Sorkine–Alexa   ARAP：局部-全局（local/global）求解范式（本库外）
2008  Liu 等                ARAP 的局部/全局迭代与加速（本库外）
2015  ★ Smith–Schaefer     SD 式 1 + 边界障碍 EB + 最大无翻转步长 tmax（TOG 34(4)；本库）
2016  Kovalsky 等           AQP：固定 Laplacian 的二次代理，每次可复用数值分解（本库外）
2017  ★ Rabinovich 等       SLIM：加权 proxy（每三角形一个 2×2 矩阵权重）+ 线搜索（本库，今日经典）
2017  Claici 等             AKVF：isometry-aware preconditioning（本库外）
2017  Shtengel 等           Composite Majorization：把 SLIM 推广到更多能量、更快（本库外）
2018  Zhu 等                BCQN（本库外）；Liu 等 Progressive Parameterizations（本库外，NePO 的 200 网格基准）
2019  Shen 等               Progressive Embedding（本库外）
2019  Smith 等              Analytic Eigensystems for Isometric and Injective Mesh Mapping（本库外；NePO 的 4×4 解析特征系）
2020  Du 等                 Lifting Simplices / LIM：翻面解缠的基准（本库外）
2021  Garanzha 等           Foldover-Free Maps in 50 Lines of Code（本库外；NePO 的缠绕能量）
1990  Bramble–Pasciak–Xu    BPX 加法多层预条件（本库外；组件一的理论祖先）
1996  Vaněk 等              SA-AMG：平滑聚合（NePO 的 SA-BPX 对照）
2021  Liu 等                Surface Multigrid via Intrinsic Prolongation（本库外）
2022  Wu 等                 GPU MAS：多重网格加法 Schwarz（本库外）
2019/2020  Greenfeld / Luz  learned AMG（本库外）
2026  Zhou 等               NeDO：1-hop GNN 优化器（本库外，NePO 的直接对手 / 消融对象）
2026  ★ Zhu                 NePO：缝三角对角 Galerkin BPX + 学习 V-cycle + Local-LIT / Planar-DAT（本库）
```

## Previous Work

| 路线 | 代表 | 每步 | 强在哪 | 弱在哪（NePO 的切入点） |
|---|---|---|---|---|
| **CPU majorization + 直接法** | SLIM 2017、Composite Majorization 2017、AQP 2016、AKVF 2017、BCQN 2018 | 解一次稀疏系统 | 质量高、迭代少（3–30 次） | GPU 无高效稀疏 Cholesky；fill-in 超线性；矩阵随权重每步变 |
| **GPU 无矩阵一阶 / 拟牛顿** | PN-PCG（Jacobi / SA-BPX / Seam-BPX）、L-BFGS、Anderson | $O(N)$ | 便宜、可扩展（250K 面） | 局部刚度尖点 + 椭圆直径 ⇒ 迭代数大、单遍质量差 |
| **学出来的优化器** | NeDO（1-hop GNN，2026）、NeDO2D、learned optimizers 一系 | $O(N)$ | 单遍就能把能量压下去 | 1-hop 消息传递够不到低频；只在训练分布内稳 |
| **几何多重网格 / GPU MAS** | Surface Multigrid 2021、GPU MAS 2022 | 块求解 | 弹性仿真 SOTA | 面向弹性的块划分；没解决「每步 Hessian 变 + 障碍能量」的参数化场景 |
| **学习预条件器** | Greenfeld 2019、Luz 2020；本文试过的 12.9K 参数版本 | 进 PCG | 可能比解析预条件强 | 本文实测：Ogre 3.14 s vs Seam-BPX 2.99 s，**没赢** |

## Core Idea

### 一、先诊断：两个病，两个治法

作者的诊断把问题拆成一句很干净的话（§1–§2）：

> **「对角 / 一阶方法输的不是算法，是两件事：尖点处的方向刚度差（要看 Hessian 的**方向**），和网格直径带来的低频传播距离（要看**尺度**）。」**

所以两个组件各治一个：

| 组件 | 治什么 | 机制 | 代价 |
|---|---|---|---|
| **缝三角对角 Galerkin BPX** | 刚度跳跃 + 低频 | 多尺度加法预条件：粗层把低频一次抹掉 | 每层精确 2×2 对角块，**$O(F)$ scatter**，零稀疏矩阵 |
| **NePO-Multi（学习 V-cycle 块）** | 非线性 + 障碍能量 | 学「每层该往哪个方向走多少」——白化方向 + 历史 + 刚度不变量 + 边界标志 | 113.7K 参数、一次前向；**训练只做一次** |
| **Local-LIT / Planar-DAT / safeguard** | 不翻转 + 不出界 | 逐三角形解析最小正根截断、边界排斥 + CCD、能量回溯 | 每步 ≤8 遍并行归约 |

### 二、Lemma 4.1：平移不变性把「簇内」全部消掉

这是全篇最值钱的一步。设 $P_\ell$ 是**分段常数**聚合（每簇一个常数，簇内所有顶点取同一粗自由度）。

- 有限元梯度对**整体平移不变** ⇒ 一个簇内所有三角形对「这个簇的粗自由度」的梯度贡献之和为 0（$\sum_{a} w_{T,a}=0$）⇒ **纯簇内三角形对 Galerkin 粗算子 $P_\ell^\top H_{\mathrm{FEM}}P_\ell$ 的对角块贡献为零**；
- 只有**跨簇的缝三角（seam triangle）** 有贡献：
  - **2-簇缝三角**：把「对面顶点 $d$」的对角块 $B_{T,d}$ scatter 到两个簇；
  - **3-簇缝三角**：三块 $B_{T,a}$ **各** scatter 给三簇（负号 / 因子按 $P$ 的取值）。
- 于是**每一层、所有 $\ell$ 的精确对角块**只需按三角形做 $O(F)$ 次 scatter **累加**，细层 SVD 直接复用；**没有稀疏矩阵组装、没有簇内剪切、没有近似（是 Galerkin 积的精确块对角）**。

进而加法多层预条件：

$$
M^{-1}_{\mathrm{BPX}} = H_0^{-1} + w_c \sum_{\ell=1}^{L} P_\ell H_\ell^{-1} P_\ell^\top,
$$

其中 $H_\ell$ 取「精确对角块」（每顶点 2×2，闭式求逆），$w_c$ 是单标量权重。层级用**贪心 MIS-1（独立集）并行聚合**，每层粗化 ≈5.5×，$L\le5$。**被稀掉的是「簇内」，被保留的是「缝」—— 所以叫缝三角对角 Galerkin BPX。**

### 三、NePO-Multi：学的是 V-cycle 的「块」，不是位置

网络不是「看一眼网格 → 猜 UV」，而是嵌进每一步迭代的 V-cycle 里，学一个 **SO(2) 等变**的残差校正块（§5）：

- **白化**：$\tilde p_i=-H_i^{-1/2}g_i$（对预处理梯度做白化 —— 把「方向刚度差」除掉了）；$H^{\pm1/2}$ 用 **Cayley–Hamilton 闭式**（$\hat H_i = H_i+(\mu_{abs}+\mu_{rel}\operatorname{tr}H_i)I_2$，细层 $\mu_{abs}=10^{-10},\mu_{rel}=10^{-6}$，粗层 $10^{-6},10^{-5}$；$\delta_i=\sqrt{\det\bar H_i}$，$\tau_i=\sqrt{\operatorname{tr}\bar H_i+2\delta_i}$）；偏移量 $S_{\mathrm{white}}=\mathrm{median}\lVert\tilde p_i\rVert_2$，压缩 $\Phi(v;S)=\frac{v}{\lVert v\rVert}\operatorname{asinh}(\lVert v\rVert/S)$ —— **尺度不变、重尾压缩**；
- **节点特征 20 通道**：8 条白化方向（当前 + 3 步历史 $\Phi(\tilde p_i;S_{\mathrm{white}})$）、6 条已施加步长历史 $\Phi(H_i^{1/2}\Delta u^{(t-k)}_i;s_{eff})$、4 条局部刚度不变量（$g_i/\lVert g_i\rVert$、$\frac16\log_{10}(\operatorname{tr}H_i/m_H)$、$\frac16\log_{10}\kappa(H_i)$ 之类）、2 条边界 / 截断标志；**中层再加 6 通道粗缝对角量**；
- **输出**：$\Delta u_\ell = w_c H_\ell^{-1/2}(\tilde p_\ell + S_\ell\operatorname{cap}_3(d_\ell))$，$\operatorname{cap}_C(d)=\frac{d}{\lVert d\rVert}C\tanh(\lVert d\rVert/C)$（细层 $C=6$、粗层 $C=3$）；细层再用 $s_k=0.5\exp(l_{pred})$（$l_{pred}\in[-2.0,1.4]$）预测步长；$w_c$ 学习（初始化 0.500，收敛 0.521，范围 $(0.05,1)$）；
- **严格 SO(2) 等变**：特征都在「规范坐标系」（以 $H_i$ 的主方向 / 局部标架为参考）里算，旋转网格、输出跟着转 —— 这是「小网格训练能迁移到任意姿态」的前提；
- **训练**：32 个合成小网格（14×14–38×38，≤2.7K 面，8 个程序化生成族），损失就是**能量本身**（无监督），4,000 步、2 步展开课程（30% 后 $0.3E_1+0.7E_2$），Apple M4 GPU **823 s**；113.7K 参数、hidden 56、MLP 扩 2。**没有用任何真实网格做训练。**

### 四、安全层：0 翻转是几何给的

- **Local-LIT（逐顶点、逐三角形解析截断）**：沿参考步 $\Delta U$ 走 $t$ 时，每个三角形的 Jacobian 行列式是 $t$ 的二次式 $\det J_T(t)=at^2+bt+c$。求**最小正根** $t^*_T$ 使 $\det=\epsilon_A A_T(0)$（$\epsilon_A=10^{-5}$，Citardauq 公式稳），再
  $$
  \alpha_i \leftarrow \alpha_i\min_{T\ni i}\gamma\, t^*_T,\qquad \gamma=0.85,
  $$
  并行 `scatter_reduce(amin)`，**≤8 遍**覆盖 1-ring 传播；刚性平移（$a=b=0$）时 $t^*=\infty$，不动作。**把「全局线搜索」换成了「逐顶点截断」—— 这正是 GPU 上能并行的原因，也是 SLIM 的全局线搜索在 GPU 上锁死全网格的对策。**
- **Planar-DAT（无脚手架边界单射）**：$C^2$ 三次边界排斥势（$r_c=0.045$，$k_c=150$）+ **方向自适应截断**（扫掠 AABB 半径 $r_q=1.2r_c$；法向运动夹到 $v_n\ge-\frac12\gamma d$、$a_n,b_n\le\frac12\gamma d$）+ 2D CCD 二次式把穿越时间钳到 $0.8\,t_{toi}$。
- **能量 safeguard**：若 $E>1.05E_k$ 则步长折半（最多 4×）；若还不行退回 $0.5H_0^{-1}g$；
- **STE**：$\Delta U_{safe}=\mathrm{detach}(\Delta U_{act})+\mathrm{detach}(\alpha)(\Delta U_{prop}-\mathrm{detach}(\Delta U_{prop}))$ —— 让梯度穿过截断传回网络。

### 五、框架是「经典 / 学习」两用，能量也不止一种

- 把网络换成「恒等块」就是**经典 PN-PCG(Seam-BPX)**（Table 1 / 2 的对照）；
- 预测块只在**细层**用（NePO-Single）或**多层都用**（NePO-Multi）；
- 能量可换：SD（$\psi_{SD}=\frac12(\lVert J\rVert_F^2+\lVert J^{-1}\rVert_F^2)$，最小值 2.0）、ARAP 畸变、Garanzha untangling —— Table 6 全是**零样本**（权重不变，只换能量）。

## Technical Approach

### 核心对照（Table 1，5 个未见真实曲面，200 步 / 30 步 SLIM，全部 0 翻转）

| 网格（顶点, 面, $E_0$） | NePO-Multi $E_{@100}$ → $E_{fin}$（T2T / SG） | PN-PCG(Seam-BPX) | SA-BPX | Jacobi | PN+LIT | BPX+LIT | L-BFGS | SLIM（libigl / Accel. C） |
|---|---|---|---|---|---|---|---|---|
| Bunny（9.4K, 18.6K, $2.87\times10^5$） | 34.86 → 7.025（— / 97） | 107.90 | 79,399 | 121.52 | 306,139 | 37.69 | 1003.4 | **3.705**（316 / 61 ms） |
| Ogre（20.0K, 39.9K, 43.73） | 2.498 → 2.380（6162 ms / 5） | 2.335 | 2.334 | 2.360 | 42.90 | 2.892 | 12.881 | **2.336**（704 / 114 ms） |
| Spot（3.0K, 5.9K, 14.55） | 2.699 → 2.688（1026 / 0） | 2.685 | 2.685 | 2.685 | 3.760 | 2.808 | 4.367 | **2.685**（45 / 13） |
| Bunny Cut（15.9K, 31.6K, 2520） | 3.131 → 2.566（8787 / 0） | 2.493 | 2.493 | 2.502 | 3102.9 | 3.156 | 29.063 | **2.494**（608 / 100） |
| Spot High-Res（21.2K, 42.1K, 8.12） | 2.545 → 2.498（4006 / 1） | 2.485 | 2.485 | 2.495 | 2.490 | 2.738 | 5.501 | **2.486**（391 / 108） |

**读表须知**：T2T = 追到 $1.05\times E_{\mathrm{SLIM}}$ 的墙钟；SG = safeguard 触发次数。**Bunny 是 NePO 最难看的一栏**（需要 97 次 safeguard，200 步没追到 SLIM）；而 Ogre / Spot / Bunny Cut / Spot High-Res 上 NePO 的终值离 SLIM 只差 0.0–0.07。SLIM 的 T2T 列是纯 C 符号 + 求解时间（不含调用开销）。

### 分辨率扩展（Table 2，1K → 250K）

| 网格（面） | SLIM(libigl) $E_{fin}$ / ms per it / Iters / T2T | SLIM(Accel. METIS) $E_{fin}$ / ms / Iters / T2T | PN-PCG(Seam-BPX) $E_{fin}$ / ms / Iters / $r_{cg}$ / T2T | Jacobi $E_{fin}$ / ms / Iters / $r_{cg}$ / T2T | NePO-Multi $E_{fin}$ / ms / Iters / T2T |
|---|---|---|---|---|---|
| Peaks 1K（1,058） | 2.945 / 1.2 / 3 / 0.006 s | 2.943 / 0.2 / 3 / 0.004 s | 2.943 / 103.8 / 4 / 0.021 / 0.393 s | 2.943 / 84.3 / 4 / 0.026 / 0.330 s | 2.943 / 26.2 / 7 / 0.196 s |
| Peaks 20K（20,402） | 2.932 / 41.8 / 3 / 0.170 s | 2.931 / 3.6 / 3 / 0.073 s | 2.931 / 138.7 / 4 / 0.107 / 0.527 s | 2.936 / 122.5 / 9 / 0.294 / 1.112 s | 2.996 / 42.7 / 74 / 3.199 s |
| Peaks 50K（50,562） | 2.931 / 170.5 / 3 / 0.626 s | 2.930 / 9.5 / 3 / 0.213 s | 2.930 / 184.3 / 5 / 0.305 / 0.935 s | 2.986 / 168.2 / 13 / 0.514 / 2.191 s | 3.028 / 61.6 / 102 / 6.334 s |
| Peaks 100K（100,352） | 2.931 / 433.4 / 3 / 1.505 s | 2.930 / 21.4 / 3 / 0.462 s | 2.930 / 266.7 / 5 / 0.610 / 1.350 s | 3.049 / 251.3 / 18 / 0.728 / 4.534 s | 2.971 / 98.2 / 108 / 10.693 s |
| Dome 250K（250,632） | 2.035 / 1995.6 / 1 / 2.712 s | 2.035 / 65.1 / 1 / 0.798 s | 2.035 / 486.2 / 6 / 0.488 / 2.917 s | 2.206 / 483.0 / — / 0.892 / — | 2.054 / 183.3 / 106 / 20.167 s |

**两条结论**：① 在**矩阵自由 GPU 家族内部**，Seam-BPX 每次迭代比 Jacobi 贵不了多少（250K：486 vs 483 ms），但迭代数 6 vs 18、残差低 7×；② 但**总墙钟的赢家是 CPU 上的多线程超节点 Cholesky**（Accelerate METIS，250K Dome 0.80 s）—— 作者自己把这条写在摘要里，**没有回避**。

**Fig 4(c)** 是 PCG 内层的直接证据（Dome 250K，50 次内 CG）：Seam-BPX 残差 **2.63e-2**（16.7 ms/cg），Jacobi **1.80e-1**（7× 差，16.8 ms/cg），SA-BPX **2.4e-1**（41.4 ms/cg）。

### 外部网格零样本（Table 3 / Fig 5，240 个未见面网格，不重训）

| 子集 | n | NePO-Multi 中位比 $E_{fin}/E_{\mathrm{SLIM}}$ | ≤1.05× | ≤1.20× | ExactGalBPX+LIT | DiagNewton+LIT | L-BFGS |
|---|---|---|---|---|---|---|---|
| 26 个经典模型 | 26 | **1.001×** | 80.8% | 84.6% | 1.054× | 1.339× | 1.397× |
| Liu 2018（全部） | 200 | **2.502×** | 21.0% | 37.5% | 7.240×（32 NaN） | 32.310×（12 NaN） | 58.054× |
| ├ 中等（$E_0<100$） | 50 | **1.035×** | 58.0% | 86.0% | — | — | — |
| ├ 高（$100\le E_0<10^4$） | 88 | **2.245×** | 14.8% | 34.1% | — | — | — |
| └ 极端（$E_0\ge10^4$） | 62 | **18,071×**（$E_{fin}$ 中位 95,047） | — | — | 51.6% finite | — | — |

- **NePO 在 200 个网格上 0 个 NaN**；ExactGalBPX+LIT 16% NaN（32 个）、DiagNewton+LIT 6% NaN（12 个）。
- 大扫描（固定预算）：David 48,652 面 $E_0=28.31$：3.548（150 it，5.68 s）vs SLIM 参考 3.211；Nefertiti 99,938：2.572（100 it，5.67 s）vs 2.293；Bimba 224,906：2.516（100 it，10.66 s）vs 2.322；Igea 268,686：2.454（100 it，12.02 s）vs 2.313。
- 经典 Cow（$E_0=62,579$）：ExactGalBPX+LIT **发散到 3.74e8**，NePO 3.992。

### 谱收敛（Table 4 / Fig 6）：为什么「学」是必需的

把误差按频率分 6 个频带、去除 20 步后各频带残差占比（1 = 完全去除）：

| | B1 | B2 | B3 | B4 | B5 | B6 |
|---|---|---|---|---|---|---|
| Dome 24² NePO-Multi | 0.998 | 0.999 | 0.998 | 0.999 | 0.998 | 0.999 |
| Dome 24² ExactGalBPX | 0.780 | 0.461 | 0.717 | 0.808 | −0.064 | −0.151 |
| Peaks 24² NePO-Multi | 0.964 | 0.977 | 0.950 | 0.949 | 0.920 | 0.923 |
| Dome 64² NePO-Multi | 0.799 | 0.819 | 0.864 | 0.899 | 0.592 | 0.825 |
| Dome 64² NePO-Single | 0.619 | −1.157 | −1.598 | 0.132 | −2.358 | −0.698 |
| Peaks 64² NePO-Multi | 0.430 | −0.760 | −7.683 | 0.573 | −3.289 | −1.845 |

**冷水里的冷水**：64² 的 Peaks 上，NePO-Multi 的**中高频是放大的**（B3 = −7.683，即误差变大）—— 作者归因于**粗层间的簇边界跳变**（分段常数 prolongation 不做 UV 平滑）；ExactGalBPX 同处 B3 = −31.47。也就是说：**学习的块在低分辨率网格上接近全频带通吃，但在更细的网格上层间跳变仍会产生中高频瞬态**。

### 边界单射（Table 5 / Fig 7）：不用脚手架

| 网格（面） | SLIM Free | SLIM+Barrier-LS | SLIM+Scaffold | NePO-Multi Free | NePO+Planar-DAT |
|---|---|---|---|---|---|
| Slit-Saddle 1K | 2.0628，205.8 ms，0 flip **3 cross** | 2.1296，215.1 ms，0 / 0 | 2.1486，196.7 ms，0 / 2† | 2.1696，1960 ms，0 / 0（SG 5） | 2.1574，5881 ms，0 / 0（SG 14） |
| Slit-Saddle 5K | 2.0576，913.7 ms，0 flip **4 cross** | 2.1505，1025 ms，0 / 0 | 2.3605，936 ms，0 / 0 | 2.2707，2467.6 ms，0 / 0（SG 1） | 2.3127，5324.0 ms，0 / 0（SG 0） |
| C-Shape 1K | 2.0131，118.9 ms，0 / 0 | 2.0070，168.0 ms | 2.0318，106.0 ms | 2.0047，1837.5 ms，0 / 0（SG 0） | 2.2692，17614.0 ms，0 / 0（SG 85） |

**读法**：无约束 SLIM 在非凸区域**能 0 翻转但边界自交**（3–4 次穿越）；加线搜索势垒（Barrier-LS）能修，但慢一些；用脚手架（Scaffold）是旧办法（**需要额外的包裹网格**）；NePO 的 Planar-DAT **把「无脚手架」这件事做出来了**，但 C-Shape 上代价是 17.6 s + 85 次 safeguard（vs SLIM 118.9 ms）—— **离线可用、交互不可用**。

### 零样本迁移：ARAP 与解缠（Table 6 / Fig 8）

| 任务 / 网格 | NePO-Multi | DiagNewton | L-BFGS |
|---|---|---|---|
| ARAP Deep Dome | **0.2233 → 0.0064**，1828.6 ms，0 flip（SG 9） | 0.0159 | 0.0064 |
| ARAP Ogre 40K | **0.1079**（SG 0） | 0.1730 | 0.5268 |
| Untangle flip_patch（初始 228 flips） | **1.2171，0 flips**（SG 28），2647.6 ms | NaN，179 flips | 185489.28，118 flips |
| untangle：LIM L-shape（102→0 valid） | 0 flips（ExactGalBPX 11、DiagN 39） | — | — |
| Weber–Zorin diff. geometry（fig20，27→0） | 0 flips | — | — |
| cross（41→0） | 0 flips | — | — |
| WeberZorin14_fig19（4.0K 面，278 flips） | 剩 **131** flips（ExactGalBPX 223，DiagN 261） | — | — |
| i.i.d. 顶点噪声（284→32） | 32 | — | — |

**读法**：**同一套权重**（只在 SD 上训练）在 ARAP 与解缠上零样本能跑，说明学到的块确实在「学优化器的形状」，不是「背 SD 的答案」；但**最硬的翻面网格（278 flips）也只解到 131** —— 不是万能解缠器。

### 消融（Table 7，100 迭代，Peaks 20K / Bunny 18K / Ogre 40K / Bunny Cut 32K）

| 变体 | Peaks 20K | Bunny 18K | Ogre 40K | Bunny Cut 32K |
|---|---|---|---|---|
| ExactGalBPX（无学习，纯预条件） | 3.289 | 615.56 | 4.276 | 18.358 |
| NeDO2D（1-hop RMS，基线） | 3.087 | 166.24 | 5.534 | 18.526 |
| NePO-Single（只细层学） | 3.475 | 418.34 | 3.236 | 30.651 |
| No Seam-Gal.（粗层对角用 $\sum H_i$ 代替缝三角） | 3.246 | 100.74 | 3.123 | 4.539 |
| No History（去掉历史特征） | 3.088 | 99.83 | 2.663 | 3.950 |
| No SO(2) Aug.（去掉 SO(2) 数据增强） | 3.019 | 47.64 | 2.515 | 3.024 |
| **Full** | 3.040 | **34.86** | **2.498** | **3.131** |

**读法**：每个零件都在 Bunny（最硬的一栏）上贡献最大 —— **Full 34.86 vs 去掉历史 99.83 / 去掉 SO(2) 47.64 vs 缝三角 100.74**；在光滑网格（Peaks）上各变体差不多，**消融的信号只在硬网格上显形**。

### 局限（§7，作者自陈，逐条）

1. **墙钟**：CPU 超节点 Accelerate METIS 在 2D 圆盘 ≤250K 仍最快（250K：0.80 s vs Seam-BPX PCG 2.92 s vs NePO 20.17 s）；
2. **实现**：Python 调度 ~26 ms/iter 开销；需原生 CUDA/Metal 融合；
3. **3D 四面体扩展失败**（Seam-Tet）：10 个网格输 9 个（中位 **0.42×** 于 Accelerate METIS），只在一个 859K 规则块上以 37.9 s vs Jacobi 34.6 s 小胜；对 3D MAS 在 4 个真实复杂形状（Spot 100K–550K、Hilbert 544K）**全输**。**原因：旋转锁定** —— 3D 弹性近零空间每簇含 3 个转动刚体模态，只有平移基的 3×3 对角块表达不了；
4. **极端奇异**（$E_0\ge10^4$）FP32 远落后 FP64 Cholesky；
5. 试过 12.9K 参数的摊销学习 SPD 预条件器放进 PN-PCG：Ogre 3.14 s vs 2.99 s，**未胜**；
6. **未来方向**：progressive embedding 热启动、混合精度初始化、把 Garanzha 正则化的缠绕态放进训练池、Planar-DAT 的 $r_c$ 按局部边长自适应（C-Shape 的 17.6 s 来源）、seamless 高亏格参数化（cone 与 holonomy 约束）；
7. 口径：FP32 原子 scatter 非确定性 ⇒ 表与图取单次 canonical run；0 flip 由 Local-LIT + safeguard 保证，**不是网络本身**；解析导数与粗对角组装用双精度对有限差分 / 显式矩阵乘验证（相对误差 $1.56\times10^{-15}$）；PN-PCG 设 25 次内 CG、容差 $10^{-3}$、CCD Armijo 线搜索；评测环境 PyTorch 2.15 FP32、Apple M4 GPU 16 GB MPS；SLIM 基线含预计算时间。

## Key Contribution

1. **「缝三角对角 Galerkin BPX」** —— 一个针对「单元局部能量 + 分段常数聚合」的**精确、零矩阵、$O(F)$** 的对角 Galerkin 构造（Lemma 4.1：平移不变性消掉全部簇内三角形）。这是可以脱离参数化单独拿走的数学零件：任何「按三角形 / 按单元累加的能量 + 聚合粗化」的预条件器都能用。
2. **NePO-Multi：第一个（据库内视野）在「障碍能量参数化」上零样本泛化的学习多重网格优化器** —— 学的是 V-cycle 的等变残差块（白化 + 历史 + 刚度不变量 + 边界标志），不是位置回归；11.37 万参数、32 个小合成网格、823 s 训练。
3. **Local-LIT / Planar-DAT：把「不翻转、不越界」做成逐顶点 / 逐方向的解析截断** —— 把 SLIM 的**全局线搜索**（GPU 上串行且锁全网格）换成**逐顶点并行归约**，并配 STE 让梯度穿过截断。
4. **一张诚实的工程账**：同机器、同网格、同能量下，**学习器 vs 经典预条件 vs Jacobi / SA-BPX / L-BFGS vs libigl SLIM vs 超节点 Cholesky**；还包括**3D 失败的原因（旋转锁定）** 与**12.9K 学习预条件器的失败**。

## Why It Works

- **为什么「缝」够了**：分段常数 $P_\ell$ 把每个簇的自由度压成 1 个常数；簇内三角形的梯度之和对这个常数**恒为零**（平移不变性）。所以 Galerkin 粗算子的对角块**只由跨簇的三角形贡献** —— 不是近似，是恒等式。这把「组装 $P^\top H P$」从「稀疏矩阵 × 稀疏矩阵」降成「按面遍历 + scatter 累加」，且**每层 $H_\ell^{-1}$ 是逐顶点 2×2 闭式逆**。
- **为什么白化 + 学习能治刚度各向异性**：$\tilde p_i=-H_i^{-1/2}g_i$ 把 Hessian 的「方向刚度」除掉了（各向异性变成各向同性），网络看到的只是**已经归一化的方向 + 历史 + 局部刚度标量**；SO(2) 规范坐标系让「方向」只相对于局部标架有意义 —— 于是 32 个小网格学到的规则可以迁到任意姿态的真实网格。
- **为什么加法 BPX + 学习块能治椭圆直径**：BPX 的 $L$ 层加法项把「低频」分摊到粗层的一次小规模求逆上（$O(1)$ 迭代数与 $\kappa$ 无关的经典界）；而学习块在中层直接拿到「粗缝对角量」，可以**往粗层送对的残差**（不必像纯 BPX 那样只能送 $H_\ell^{-1}r$）。
- **为什么「0 翻转」不需要网络负责**：障碍能量在 $\det J\le0$ 处是 $+\infty$，任何「跨过去」的提议都会被 $E$ 无限惩罚；Local-LIT 再用**解析的最小正根**把每步截到 $\det J>0$ 的内部一点。**所以网络只需要管「降得多快」，不需要管「别翻」—— 这是把硬约束与学习目标解耦的范式。**
- **为什么 250K 仍输给 CPU 直接法**：加速比的来源是「每步比直接分解便宜 + 迭代数不随 $N$ 涨」；但在 2D 圆盘上**超节点 Cholesky 的迭代数只有 1–3**（直接法「一步到位」），fill-in 在 250K 还算得动；无矩阵路线则要 100+ 步 × 每步 183 ms。**矩阵自由的胜场要等到「直接分解算不动 / 上不了 GPU」的规模或 3D（但 3D 的旋转锁定是另一个坎）。**

## Limitations

- **只在 2D 圆盘（自由或固定边界）成立**：3D 四面体扩展（Seam-Tet）失败，10 个网格输 9 个，且输给 3D MAS 全败（旋转锁定）；
- **极端奇异网格**（$E_0\ge10^4$，62 个）：中位比 18,071× —— 虽然 100% finite、0 翻转，但离 SLIM 的质量差了几个量级；
- **无自交保证**：局部单射 ≠ 全局单射；边界重合靠 Planar-DAT 的**排斥势**（软约束 + CCD），不是数学证明；没有 seamless / 整数平移 / 高亏格约束；
- **墙钟不赢直接法**：2D ≤250K 上 Accelerate METIS 最快；作者也承认「while multithreaded supernodal CPU Cholesky remains fastest in wall-clock time on 2D disks up to 250K faces」；
- **Python 调度开销**（~26 ms/iter），需原生 CUDA/Metal 融合才可能反超；
- **单作者 + LLM 协作**：致谢明说算法探索、求解器实现、实验基准、论文写作由 Google Gemini 协助 —— 读时独立核对数字；
- **数据与复现**：GitHub 仓库 `zlyfunction/nepo` 的星数 / 提交历史本次因 API 限流未能核实（见 Notes）；训练集是程序化合成的 8 个族，**是否覆盖「真实扫描的坏网格」只由 240 个外部网格间接检验**；
- **消融的中频放大**：Peaks 64² 的 NePO-Multi 中高频残差是负的（误差放大），说明分段常数 prolongation 的簇边界跳变仍是问题。

## Game Development Relevance

**直接用处是离线 UV，不是运行时**。但本文有三层可拿走的东西：

- **离线 UV 展开 / 光照贴图 UV 的 GPU 选项（今天还不划算）**：UE / Unity 的 Lightmap UV 生成、DCC 的 Unwrap 都是**离线**步骤；2D 圆盘 ≤250K 面上 CPU 直接法仍更快（0.80 s vs 20 s），**所以今天不该把 SLIM/PARDISO 换成 NePO**。它真正的信号是：**当网格上到 3D 四面体 / 百万面、或必须进 GPU 批处理（比如一次烘几十万个资产）时，「无矩阵 + 多尺度 + 学习块」是一条能走的路** —— 但 3D 的旋转锁定还没解决。
- **Local-LIT 的「逐三角形解析截断」是通用的 GPU 步长截断套路**：任何有「翻转 / 负体积即 $+\infty$」障碍的能量（体素、蒙皮权重、布料自碰撞的翻转项、拓扑优化中的单元翻转），都可以对 $t$ 解一个小的多项式（2D 是二次、3D 是三次）取最小正根，再逐顶点 `min` 归约。**不用全局线搜索、不用求导、可并行**。
- **「把硬约束交给几何截断，把学习留给收敛速度」**：这对任何想「用网络预测物理 / 几何解」的管线都是一条设计原则 —— 网络的输出是**方向 + 步长**（等变、尺度不变、有界），不是最终答案；**保证由解析层给**。

**对做 UV 工具的工程师**：本页的 [[Mesh Parameterization]]「保证对照表」可以直接拿去回答「我的展开器保证了什么」；本文的 Table 5 是「无脚手架边界单射」的最新生数字：SLIM free 在非凸上 0 flip 但 **3–4 次边界穿越**；加 Barrier-LS 能修（0/0）；NePO+Planar-DAT 也能 0/0 但慢 10–100×。

## Unreal Engine Relevance

**不硬套**：UE 运行时没有「UV 展开求解器」这个模块；UV 是离线（编辑器 / DCC）产出的资产。可迁移的是**三条技法**，不是「把 NePO 装进 UE」：

1. **逐顶点解析截断**（Local-LIT）：UE 的布料 / 骨骼 / 几何脚本里凡有「步长过大就穿 / 翻」的地方，都可以用「对每个单元解小多项式取最小正根 → 顶点取 min」替代全局回溯线搜索；2D 是闭式二次（Citardauq 公式），3D 是三次（需判别式），都能在 GPU 上并行归约。
2. **「缝三角对角」的粗化思想**：UE 的 Geometry Script / 自动 LOD 已经有聚簇粗化；本文的 Lemma 4.1 说明**只要粗化是分段常数，簇内单元的贡献在 Galerkin 积里自动为零** —— 做多重网格 / 简化 / 视觉代理（proxy）时可以只处理边界单元。
3. **「无矩阵 + 多尺度」的 GPU 求解器档案**：UE 的 Chaos 目前以图着色 / 直接法 / 迭代（`SparseMatrix` 一系）为主，**没有把 MAP E_solver（多重网格）做成通用后端**；本文的对照数字（Seam-BPX vs Jacobi vs SA-BPX，250K）可以作为「GPU 多重网格对带障碍能量值不值」的一个外部参照。

**明确不做的事**：不说「UE 的 Auto UV 就是 SLIM」（未核实）；不说「NePO 能加速 UE 的烘焙」（今天 2D 上直接法更快）。

## Technology Evolution

```text
2002  LSCM               一次线性求解 + 自由边界（本库）
  ↓  质量到了瓶颈（角度 / 面积）
2007–2015  ARAP、MIPS、SD  非线性能量 + 局部单射（SD 用 ∞ 障壁）
  ↓  每步解一个稀疏系统
2016–2018  AQP、SLIM、CM、BCQN   局部/全局 + 预条件 / 直接法的 CPU 主流
  ↓  面片数 → 百万、GPU 普及
2019–2022  LIM、Progressive、Garanzha   翻面解缠 / 保拓扑（本库外）
  ↓  CPU 直接法的 fill-in 撞墙
2026  NeDO（1-hop GNN）→ ★ NePO   无矩阵多尺度：缝三角 BPX + 学习 V-cycle + 解析截断
  ↓  （作者列的下一步，未做）
      原生 CUDA/Metal 融合 · 3D（要解旋转锁定）· 渐进热启动 · seamless 高亏格
```

**一句话的演化逻辑**：**「能量」这一层十年没变**（还是 [[Symmetric Dirichlet Energy]] / ARAP / untangling），**变的始终是「每步怎么解」**：直接分解（2002–2018）→ 一阶 GPU（2019–2025）→ **多尺度 + 学习块 + 解析安全层**（2026）。下一篇若把 3D 的旋转模态塞进粗块、或把 $O(1)$ 迭代真做到 10K 级 GPU 融合，「直接法仍最快」这句话才会被改写。

## Relationships

### Based On

- **[[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]]** —— **最重要的祖先与直接基线**：同一个 [[Symmetric Dirichlet Energy]] 目标、同一条「局部/全局 + 每步一个稀疏线性系统」的路线（SLIM 的解是 NePO 要替掉的「全局步」）。NePO 的 SLIM 基线来自 libigl 的 `igl::slim`。
- **[[Smith 2015 — Bijective Parameterization with Free Boundaries|Smith & Schaefer 2015]]**（Symmetric Dirichlet 式 1 / 边界障碍 / 无翻转最大步长 $t_{\max}$）—— 能量定义与「$\infty$ 障碍」的源头；SLIM 的线搜索也基于它；**Local-LIT 的逐三角形截断（$\det J(t)=0$ 的最小正根）就是它的式 4**。
- **Bramble–Pasciak–Xu 1990（BPX）** —— 加法多层预条件 $M^{-1}=H_0^{-1}+w_c\sum_\ell P_\ell H_\ell^{-1}P_\ell^\top$ 的出处；NePO 的贡献是「分层精确对角块在分段常数聚合下 = 缝三角 scatter」。
- **Vaněk 等 1996（SA-AMG）** —— SA-BPX 对照的出处；**Smith 等 2019（解析特征系）** —— 4×4 解析特征值分解的来源；**Shtengel 等 2017（Composite Majorization）** —— 另一条 CPU 基线。
- **Tutte 1963 / Floater 1997** —— 无翻转初始化（凸边界重心嵌入），整个流水线的起点。

### Extends

- **SLIM 的「局部/全局」范式**：SLIM 的全局步是**解一个矩阵随权重每步变的稀疏系统**；NePO 把它换成 **V-cycle 的一次前向**（无矩阵），并把**线搜索**换成**逐顶点解析截断** —— 两者的「目标」相同、「每步怎么解」完全不同。
- **NeDO（1-hop GNN 优化器，Zhou 2026）**：把「学一个节点级更新」扩展成「学一个**多层 V-cycle 的等变残差块**」，并把预条件（缝三角 BPX）显式塞进架构。
- **GPU MAS / 表面多重网格**：把「面向弹性块划分」的多重网格，改成**面向单元能量、无障碍、每步 Hessian 都变**的版本。

### Contrasts

- **CPU 稀疏直接法（SLIM / Accelerate METIS）**：质量更好、总墙钟更快（2D ≤250K）；NePO 用「每步便宜 + 迭代数不随 $N$ 涨」换「每步质量」。
- **L-BFGS / 对角 Newton / Jacobi-PCG**：同属无矩阵，但无水尺度的预条件 / 无学习块 ⇒ 奇异网格上被尖点锁死（Bunny：L-BFGS 1003.4、Jacobi 121.52 vs NePO 7.025）。
- **NeDO2D（1-hop RMS）**：单跳消息传递够不到低频（Table 7 消融：Bunny 166.24 vs 34.86）。
- **脚手架法（Jiang 2017 scaf​​fold）**：需要额外包裹网格；NePO 的 Planar-DAT 用排斥势 + CCD 做到**无脚手架**，代价是时间。
- **学习预条件器（本文试过的 12.9K 参数版）**：放进 PN-PCG 内没赢（Ogre 3.14 s vs 2.99 s）—— 「学一个 SPD 预条件器」不敌「解析构造的缝三角 BPX」。

### Related

- **[[Mesh Parameterization]]** —— 概念页；「局部单射 vs 全局单射」的区分、保证对照表、LSCM 流水线。
- **[[Symmetric Dirichlet Energy]]** —— 今日新建的概念页（第 99 个）；本文与 SLIM 共用的能量。
- **[[Multigrid]]** —— 概念页；BPX / AMG / MAS 的分类与「耦合长度」；本文是「加法 BPX 在带障碍能量上的 2026 样本」。
- **[[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]]** —— 同族（异构演化稀疏系统的并行块多重网格），但 ParaBMG 走**块结构 + 层级复用**，NePO 走**无矩阵 + 学块**。
- **[[Levy — Least Squares Conformal Maps for Automatic Texture Atlas Generation (2002)|Lévy 2002（LSCM）]]** —— 参数化线的工业起点；NePO 是这条线在 GPU / 学习时代的最新节点。
- **[[2026-10-22-Kaushik — A Tutte-Like Theorem for Injective Flows on Meshes|Kaushik & Aigerman 2026]]** —— 同一年把「单射」的数学从映射搬到流；两篇都在问「Tutte 的调和方法能保证多远」。
- **[[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|Böttcher 2026]]** —— 无关，仅作为「库内 GPU 求解器线」的邻页。

### Followed By

- **（尚未来）**：作者列的下一步 —— ① 原生 CUDA / Metal 融合（去掉 Python 26 ms/iter）；② 3D 四面体（解旋转锁定：粗块需含 3 个转动模态）；③ progressive embedding 热启动、混合精度初始化；④ 把 Garanzha 正则化的缠绕态纳入训练池；⑤ plan-dat 自适应 $r_c$；⑥ seamless 高亏格参数化（cone / holonomy 约束）。
- 若后续批次出现「matrix-free multigrid + learned block」或「3D injective parameterization GPU」的论文，优先对照本文。

## Personal Knowledge State

`Hard`。本文同时踩了 **参数化（SD 能量 / 局部单射）**、**数值线性代数（BPX / Galerkin 粗化 / PCG）** 与 **学习优化器（等变网络 / 训练课程 / STE）** 三个领域，任一不熟都会读得吃力。下面是分级入口：

**Easy 入口**（你已有的直​​觉）：
- 「UV 展开时三角形被压扁、甚至翻面 —— 翻面就是局部不单射」；
- 「大网格解线性系统，要么直接分解（快但吃内存、填零爆炸），要么迭代（省内存但慢）」；
- 「多重网格 = 不同粗细的尺子轮流用，粗尺子管低频、细尺子管高频」；
- 「网络输出不是答案，是**走一步的方向**」。

**Normal 的核心四条**（能在白板讲清这四条，就读懂了八成的「为什么」）：
1. **两个病**：局部刚度各向异性（尖点 $\sigma_2\sim10^{-4}$ ⇒ $H$ 的元素 $\sim10^{16}$ vs 平滑区 $10^2$）+ 椭圆直径（1-hop 传不过 $O(N^{1/2})$）⇒ 一阶 / 对角法在弯曲网格上迭代数爆炸；
2. **缝三角对角 Galerkin**：分段常数聚合 + 平移不变性 ⇒ 簇内三角形贡献为零 ⇒ 粗对角块只需 $O(F)$ scatter 缝三角；**这是「无矩阵多重网格」能成立的关键一元**；
3. **NePO-Multi 学什么**：白化方向 $\tilde p=-H^{-1/2}g$、median 尺度、asinh 压缩、20 通道特征（当前+历史+刚度不变量+边界标志）、SO(2) 等变、输出 $H^{-1/2}(\tilde p+S\operatorname{cap}(d))$；**小网格（≤2.7K 面）无监督训练 823 s、零样本迁移**；
4. **0 翻转归谁**：Local-LIT 逐三角形解 $\det J(t)=0$ 的最小正根、逐顶点 min 归约；Planar-DAT 边界排斥 + CCD；safeguard 折半；**网络只负责「降得多快」**。

**Hard**（要补的）：
- Lemma 4.1 的完整推导（2-簇 / 3-簇缝三角的 $B_{T,d}$、$B_{T,a}$ 是怎么从 $P^\top H P$ 出来的）；
- 闭式 Cayley–Hamilton 求 $H^{\pm1/2}$（$\delta=\sqrt{\det\bar H}$、$\tau=\sqrt{\operatorname{tr}\bar H+2\delta}$ 的来历）；
- 4×4 Hessian 的解析特征值系（Smith 2019 / Shtengel 2017）与特征值钳位 $\epsilon_{spd}=10^{-8}$、奇异值下限 $10^{-7}$；
- STE 的写法为什么能「穿过截断传梯度」、detach 的语义；
- SO(2) 等变规范坐标系的具体构造（为何「旋转网格输出跟着转」）；
- 「旋转锁定」：为什么 3D 的 3×3 对角块（只有平移基）连 3 个转动模态都表达不了；
- 3 层以上的渐进式训练课程（2 步展开 30% 后 $0.3E_1+0.7E_2$）。

## Learning Value

- **对做几何 / UV 工具的**：这是一篇**「旧能量 + 新求解器」**的模板 —— 能量不动（[[Symmetric Dirichlet Energy]] 2015/2017），把「每步怎么解」从 CPU 直接法换成 GPU 多尺度 + 学习块；**读懂 Table 1 / 2 的对照，你就知道今天该在什么规模用什么**。
- **对做 GPU 求解器的**：**Lemma 4.1 是纯数学零件**（平移不变性 ⇒ 簇内贡献为零 ⇒ 粗对角 = 缝三角 scatter），**Local-LIT 是纯几何零件**（解析最小正根 + 逐顶点 min）。两件都不依赖参数化，可以搬到别的障碍能量 / 别的求解器里。
- **对做「学习优化器」的**：**「学 V-cycle 的等变残差块 + 尺度不变量 + 小合成网格训练」** 是「学习优化器要学尺度不变的东西」的样本；**「0 翻转交给解析截断，不交给网络」** 是「把硬约束与学习解耦」的样本。
- **对读论文的**：Table 3 的「极端 $E_0$ 中位比 18,071×」与 §7 的「3D 10 个网格输 9 个」是**作者自己写的冷水** —— 这种自曝失败面的写法是本库选 A 级的一个标准。

## Visualization

![[Research/Files/Pictures/Zhu 2026 — 图2 缝三角对角Galerkin与NePO-Multi V-cycle.png]]
**读图**：左栏 = **Lemma 4.1** 的三种情形：Case A 簇内三角形（$c_0=c_1=c_2$，$\sum w_{T,a}=0$ ⇒ $W_T P_\ell e=0$，**零贡献**）；Case B 2-簇缝三角（$c_0\ne c_1=c_2$，$w_{T,0}+w_{T,1}=-w_{T,2}$ ⇒ 把对面角块 $B_{T,2}$ scatter 给两簇）；Case C 3-簇缝三角（三个角各 scatter $B_{T,a}$ 给 $(H_\ell)_{cc}$）；底部一句「为加法 BPX 预条件组装 $P_\ell^\top H_{\mathrm{FEM}}P_\ell$ 的精确 2×2 块对角」。右栏 = NePO-Multi 的一次 V-cycle：FinePre 1-hop GNN（SO(2) 等变标架）→ 聚簇 + 缝对角（用 Lemma 4.1）→ CoarseDown GNN → 最粗层 Bottleneck GNN（×2，全局低频耦合）→ 逐层 Adaptive BPX 校正 $\Delta u_\ell=w_c H_\ell^{-1/2}(\beta\tilde p_\ell+S_\ell\operatorname{cap}_3(d_\ell))$ → 分段常数 prolongation（不做 UV 平滑）+ 白化注入 → FinePost GNN + 尺度控制器 $s_i$ → **Local-LIT / Planar-DAT 安全层**（$\gamma=0.85$ + 能量 safeguard）→ $U_{t+1}$；$\mathrm{FinePre}\to\mathrm{FinePost}$ 有一条 skip。（Fig. 2，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图3 五个真实网格的零样本能耗与UV.png]]
**读图**：上排 = 5 个未见真实曲面上的**超量 SD 能量（$E-2.0$）对墙钟**：NePO-Multi、PN-PCG(Seam-BPX)、PN-PCG(Jacobi)、ExactGalBPX+LIT、L-BFGS、C++ libigl SLIM 同场对比；下排 = NePO-Multi 的 UV（按三角形 SD 能量 $\psi_T$ 上色，与 Table 1 一一对应）—— **Bunny 的曲线停在 7.025，离 SLIM 的 3.705 还差一截**。（Fig. 3，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图4 1K到250K分辨率扩展与PCG收敛.png]]
**读图**：(a) 每次迭代毫秒数随面片数：非超节点 libigl LDLT 超线性（1.2 → 1996 ms/iter），多线程超节点 Accelerate METIS 仍最快（0.2 → 65.1 ms/iter），无矩阵 GPU 的 Seam-BPX（104 → 486）与 NePO-Multi（26 → 183）只是缓涨（$O(F)$ 内存）；(b) Peaks 上追到 $1.05\times E_{\mathrm{SLIM}}$ 的 T2T：Seam-BPX 在 100K 处反超 libigl LDLT（1.35 s vs 1.51 s），但超节点 Accelerate 仍最快（0.46 s 纯 C）；(c) Dome 250K 单系统 50 次内 CG 的残差：**Seam-BPX 835 ms 到 2.6e-2（16.7 ms/cg）vs Jacobi 1.8e-1（7×）vs SA-BPX 2.4e-1（41.4 ms/cg）**。（Fig. 4，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图5 236个外部网格零样本评估与Bimba Igea.png]]
**读图**：(a) 200 个 Liu 2018 网格上的 Dolan–Moré 性能剖面（NaN 计为 $+\infty$）：NePO-Multi **0 NaN、0 翻转**（中位 2.50× SLIM，50 个中等 $E_0$ 网格 1.035×），而未学的 ExactGalBPX+LIT 与 DiagNewton+LIT 分别在 32 / 12 个网格上出 NaN；(b) 26 个经典 SIGGRAPH 模型的零样本质量 CDF（中位 1.001× SLIM，80.8% 在 1.05× 内）；(c–d) 二十五万面扫描 **Bimba（224.9K）与 Igea（268.7K）** 的零样本 UV（按相对 UV 三角面积上色，0 翻转）。（Fig. 5，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图6 六频带谱收敛 1K与8K.png]]
**读图**：Deep Dome 上 24×24（1K）与 64×64（8K）两档网格、6 个频带、20 步后的 **Procrustes 对齐误差去除率**（1 = 全去掉，负 = 误差反被放大）。24² 的 Dome 上 NePO 六个频带全在 0.998–0.999，ExactGalBPX 的高频（B5 / B6）为 −0.064 / −0.151；64² 上 NePO-Multi 的六频带在 0.592–0.899（作者摘要口径 59%–90%），但 Peaks 64² 的 B3 = −7.683 —— **中高频被放大**，归因于簇边界跳变；NePO-Single 与 ExactGalBPX 在同处更差（−1.598 / −31.47）。（Fig. 6，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图7 Slit-Saddle边界单射 无脚手架.png]]
**读图**：非凸 Slit-Saddle 上，**无约束 SLIM（Free）让两段对边重叠**（1K 3 次穿越、5K 4 次）；配上三次边界排斥 + 2D Planar-DAT 后，NePO-Multi 在**没有环境脚手架网格**的情况下 0 翻转 0 穿越（5K 上 $E=2.313$）。（Fig. 7，Zhu 2026）

![[Research/Files/Pictures/Zhu 2026 — 图8 ARAP与翻面解缠零样本迁移.png]]
**读图**：(a–b) ARAP 优化（Deep Dome 与 Saddle Wave）：**不重训**的 NePO-Multi 每步收敛比 L-BFGS 与 DiagNewton+LIT 更快；(c–d) 固定边界翻面恢复：从 228 个翻面三角形的 `flip_patch` 出发，NePO-Multi 全部摊平（0 翻面），DiagNewton+LIT 出 NaN（179 翻面）、L-BFGS 发散（118 翻面）。（Fig. 8，Zhu 2026）

## Notes

- **入库日期 2026-12-19**。`arXiv:2612.29053v1 [cs.GR]`（math.NA cross-list），2026-12-17 提交，12 页、8 图、7 表；PDF 4,130,209 B，来源 `https://arxiv.org/pdf/2612.29053v1`；项目页 `https://zlyfunction.github.io/nepo/`（含交互 demo），代码 `https://github.com/zlyfunction/nepo`。**GitHub API 本次限流（rate limit exceeded），星数 / 提交历史 / 许可证未核实**；代码链接来自项目页与论文，未独立验证可运行。
- **作者与单位**：Leyi Zhu，**Independent Researcher, USA**（单作者）。**致谢原文**：「This work was developed in collaboration with Google Gemini, which assisted with algorithm exploration, solver implementation, experimental benchmarking, and manuscript preparation.」—— 这是本库记录的第一篇**显式注明 LLM 协作**的论文；数字全部按原文录入，但读者若要引用，建议独立复核关键对照。
- **选题依据**：今日批次 `Fri, 18 Dec 2026`（14 条）中**唯一强相关**（参数化 / 几何优化 / 求解器）；与今日经典 [[Rabinovich — Scalable Locally Injective Mappings (2017)|SLIM 2017]] 构成「同一能量、两代求解器」的直接对照（NePO 自己把 SLIM 当第一基线）。
- **批次其余 13 条（记名，未建页）**：
  - `2612.28521` Woźny & Chudy《On the Bernstein–Bézier form of Gauss–Legendre polynomials》（cs.GR，曲线转换的数值稳健性）—— B-；
  - `2612.28516` Holo-former《Edge-native universal neural holography without carrier gratings》（cs.GR；0.87M 参数、4.95 GMACs、SSIM 0.9286、LPIPS 0.1477、Jetson ~12 fps）—— B-（XR / 全息，非游戏主线）；
  - `2612.27289` Hou & Liu《Bounding the Topological Loss of Subsampled Scalar Fields》（cs.GR；API published 2026-10-30 与批次不一致）—— B-；
  - `2612.27821`《A Dataset Catalog for Scientific Visualization》（cs.GR，7 页）—— C；
  - `2612.29244`《CAD-Integrated Expert System for Manufacturability Assessment of Sheet Metal Parts》（cs.GR；API published 2026-10-12）—— C；
  - `2612.29285`《PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos》（cs.CV 主，SIGGRAPH Asia 2026 Conference Papers Art. 202，hSMAL + 物理 test-time refinement，代码 `github.com/yh2371/PhysPony`）—— B+；
  - `2612.29054`《SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing》（cs.CV 主，Matthias Nießner 组；Wavefront Forcing + wavefront sampler；项目页 `leokeber.github.io/projects/SceneRoll/`）—— B+；
  - `2612.29015`《Form, Shape, Alignment: What Should 3D Face Distances Preserve?》（cs.CV 主，Kendall size-and-shape 分解，FORMA 编码器，10,000 网格 ~1 分钟，代码 `github.com/Pampaj7/FORMA`）—— B-；
  - `2612.29009`《Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling》（cs.CV 主，CVPR 2026 Workshops pp. 5641–5650，多部件 triplane 高斯铰接物体，canonical + part-wise FK）—— B-；
  - `2612.27926`《E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis》（cs.CV 主，Information Sciences vol. 766, 124427, 2027 年 3 月）—— B-；
  - `2612.27727`《RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig》（cs.CV 主，ETH / Microsoft 系；ReplayDrive CARLA benchmark + Argoverse 2；15 页 7 图 11 表；代码 `github.com/Irautak/Panoramic_rec4D`）—— B；
  - `2612.27304`《PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture》（cs.HC 主，FMA 2024 / Springer 2025 章节预印本）—— C；
  - `2612.27246`《A Reflection-Aware Cramér-Rao Bound for Phase-Shifted Sinusoidal Structured Light》（physics.optics 主；API published 2026-10-23）—— C。
  - 批次观察：14 条中 cs.GR 主 6 条、cs.CV 主 6 条、cs.HC 主 1、physics.optics 主 1；3 条 API published 与批次日期不一致（29244、27289、27246）；强相关仅 `2612.29053`。
- **元数据不一致 / 口径**：`arXiv:2612.29053` 的 Comments 写「12 pages. Project page and demo: this https URL ; Code: this https URL . Developed in collaboration with Google Gemini」；无 DOI；无期刊卷期。**数字口径**：所有时间来自 Apple M4 GPU（16 GB unified memory，PyTorch 2.15 FP32 MPS）与「同一台机器的 C++ libigl / Accelerate」对照；**SLIM 的时间含预计算**；FP32 scatter 非确定性 ⇒ 表与图取单次 canonical run；`SG` = safeguard 触发次数；`T2T` = 到 $1.05\times E_{\mathrm{SLIM}}$ 的墙钟。**不要把本文的 ms 与 2013/2017 年的 CPU 数字（不同机器）直接比**；本文自己对 SLIM 的重测（同一台 M4 上 libigl 316 ms / Accelerate 61 ms）才是可比口径。
- **与库内分工**：[[Mesh Parameterization]] 讲「这个领域的三个目标与保证谱系」；[[Symmetric Dirichlet Energy]]（今日新建，第 99 个）讲「这个能量本身」（$\|J\|_F^2+\|J^{-1}\|_F^2$、翻转 $\infty$、为何它是局部单射的障碍）；[[Multigrid]] 讲「多重网格的分类与耦合长度」；本页只讲「NePO 这篇的方法与数字」。**与 [[2026-11-24-Lyu — ParaBMG A Parallel Block Multigrid Framework for Large-Scale Evolving Sparse Systems on Unstructured Meshes|ParaBMG 2026]] 的分工**：ParaBMG 是「演化稀疏系统的并行块多重网格」（块划分 + 层级复用），NePO 是「带障碍能量的无矩阵缝三角 BPX + 学习块」—— 同一年、同一大类、两条不同的路。
- **术语**：BPX = Bramble–Pasciak–Xu（加法多层预条件）；SA-BPX = smoothed-aggregation BPX（Vaněk 1996）；PN-PCG = projected Newton + preconditioned CG；SD = Symmetric Dirichlet；Local-LIT = local line-search / inversion truncation（本文的逐顶点截断）；Planar-DAT = planar directional adaptive truncation（本文的无脚手架边界截断）；SG = safeguard（能量回溯）触发次数；T2T = time-to-target（追到 $1.05\times E_{\mathrm{SLIM}}$ 的墙钟）；STE = straight-through estimator；MIS-1 = maximal independent set 聚合。
