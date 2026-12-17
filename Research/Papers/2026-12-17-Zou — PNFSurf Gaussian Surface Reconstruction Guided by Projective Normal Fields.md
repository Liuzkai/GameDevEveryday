---
type: paper
title: "PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields"
authors: ["Jianan Zou", "Haihong Xiao", "Jiayi Kong", "Junhui Hou", "Wenping Wang", "Ying He"]
year: 2026
published: 2026-12-15
venue: "arXiv preprint arXiv:2612.24706v1 [cs.CV]（cs.GR cross-list），36 页（正文 9 页 + 补充材料），项目页 elezou.github.io/PNFSurf"
url: "https://arxiv.org/abs/2612.24706"
doi: ""
code: ""
project_page: "https://elezou.github.io/PNFSurf/"
category: ["geometry-processing", "surface-reconstruction", "gaussian-splatting", "normal-orientation", "convex-optimization"]
importance: A
historical_importance: 2
game_relevance: 3
production_readiness: Research
user_level: Hard
status: unread
---

# Zou — PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields (2026)

## TL;DR

**高斯的协方差只给法线一个「轴」、不给符号；把轴写成秩一投影子 $Q_i^G=n_in_i^\top$ 再松弛到凸集 $\mathcal C=\{X\succeq0,\ \operatorname{tr}X=1\}$，法线场就变成凸问题 —— 固定证据时强凸、唯一解；反过来用它去拧高斯的朝向与位置。**

- **表示换了，符号问题就消失**：$n$ 与 $-n$ 给同一个 $nn^\top$；每个高斯一个「软张量」$P_i\in\mathcal C$（[[Projective Normal Field]]）。谱 $\lambda_1\ge\lambda_2\ge\lambda_3$ 说明方向有多确定，$c_i=\lambda_{i1}-\lambda_{i2}$ 就当置信度用。
- **三块证据喂给一张凸能量**：**可见性+外观引导的图**（六因子权、四道门控，串起隐式里看不见的"哪些高斯该互相说服"）、**高斯感知的锚**（协方差轴 $Q_i^G$ 与邻居散布的 soft-PCA 张量 $A_i^{\rm PCA}$ 的凸组合）、**渲染一致性**（把每个像素上 alpha 混合的张量 $\mathbf T_p(\mathbf P)$ 与深度导出法线投影子 $D_p$ 对齐）。
- **两条交替的回路**：先训 PGSR / AmbiSuR 15,000 步 → 每步解一次 PNF 子问题（**projected FISTA**，谱投影 = 特征向量不动、特征值投到概率单纯形）→ 用 $P^\star$ 拧高斯（$L_{\rm axis}$ 拧朝向、$L_{\rm tan}$ 拧位置、$L_{\rm sv}$ 拧深度法线、$L_{\rm cv}$ 拧跨视图）→ 图与证据按需重建。
- **理论上只保证一半**：固定证据 + 正锚权 ⇒ $E_{\rm PNF}$ 强凸（模 $\ge\min_i\rho_i$）、唯一全局极小（Thm A.1）；**交替整体（场 ⇄ 高斯）不保证收敛**。
- **数字**：DTU CD 0.52→0.45 mm（PGSR 骨干）/ 0.46→0.44 mm（AmbiSuR 骨干）；Replica CD 8.51→4.95 / 6.15→4.75；ScanNet++ 7.67→3.31（F 58.64%→84.72%）；T&T F 0.50→0.53 / 0.54→0.56；Mip-NeRF 360 渲染持平略优。
- **冷水**：训练时间 **2.4×**（DTU 0.8→1.9 h、0.7→1.7 h）；强凸只在固定子问题；对 AmbiSuR 的渲染指标有升有降（Mip-NeRF 360 室内 PSNR 29.94 vs 30.06、LPIPS 0.160 vs 0.159）；MuSHRoom 上 PNFSurf-P 的 NC（79.68）仍低于 AmbiSuR（81.09）；未开代码；有 LLM 使用声明（ChatGPT 协助推导与行文）。

![[Research/Files/Pictures/Zou 2026 — 图1 自行车场景三种重建对照.png]]
**读图**：Mip-NeRF 360 的 bicycle 场景，三列 = 参考图 / 法线图+网格 / 渲染图；下排是车轮辐条的放大。**看中间那列的辐条与推车架**：法线图颜色连续、网格没有把辐条糊成一片 —— 这就是「法线轴场把互相对不上的局部证据聚起来」的直观（对比基线见 Fig 5 / Fig 6）。（Fig. 1，Zou et al. 2026）

## Problem

**一句话**：从多视角图像训出来的 3DGS，**几何**往往配不上它的**渲染质量** —— 弱纹理、遮挡、视角覆盖不均时，每个高斯的最小特征向量只给一个**没有符号的、而且在相邻高斯间互相打架的**法线轴；怎么把它们对齐成一片连贯曲面？

**为什么现有做法不够**（§1）：

- 神经隐式（NeuS / VolSDF / UNISURF）把图像和 SDF 连起来，但要沿射线反复求场；
- 平面高斯（2DGS / Gaussian Surfels / PGSR）引入平面原语与单/多视一致性；AmbiSuR 解决光度歧义、PlanarGS 用平面先验与深度-法线引导 —— 它们各自补一类先验，但**都没有回答「相邻高斯的轴向冲突怎么统一」**：同一批高斯里，来自不同视角的法线轴可以彼此矛盾，而渲染损失对这种矛盾不敏感。
- 另一条路是**无向点云的定向**（[[Normal Orientation]]：Hoppe 1992 的图上二元标记、[[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] 的连续唯一性理论）——但那是**先有指向再定符号**，而高斯给的连「指向」都没有，只有轴。

**本文的立场（与 [[Normal Orientation]] 的分野）**：**根本不去定符号。** 把「轴」放进一个**翻号不变的凸表示**（张量），在凸集上解一个场，然后让场去指导高斯 —— 这是 2026 年 [[Projective Normal Field]]（Kong 等，arXiv:2609.34784）这条线第一次接到 3DGS 上。

## Historical Context

```text
1992  Hoppe：法线=单位向量 + 图上二元符号（MAX-CUT，NP-hard）；符号第一次被显式提出
2006  Poisson：吃有向法线（局部不一致直接污染 ∇·V）；等值面取均值 ⇒ 整体翻号是规范
2013  GWN：阈值 0.5 ⇒ 必须【绝对朝外】——符号要求升到最高
2020s 神经隐式 / 3DGS：法线由网络或深度伪标签给出；平面高斯（2DGS/PGSR/SuGaR）加几何正则
2021  Dipole Propagation：无向点云的局部+全局定向（本库外）
2022  iPSR（本库另页）：无向点云 ⇒ 迭代 PSR 重估法线，把符号交给迭代
  ↓ —— 「先定符号」之外的第二条路：换表示 ——
2026  PNF（Kong 等，arXiv:2609.34784）：把秩一投影子松弛成凸张量，在点云上做凸优化
2026 ★ PNFSurf（本文）：PNF 接 3DGS —— 图门控 + 渲染场项 + 锚；固定证据子问题强凸、唯一解
        · 只有轴、没有符号；只给「轴场」供优化器用，从不产出有向法线
```

**这条线在 2026 年的岔口**：同样是「无向法线」，**iPSR（2022）把符号交给迭代**（每轮重建、用面法线的奇偶去逼出朝向），**PNFSurf（2026）把符号从表示里删掉**（张量没有符号可翻）—— 一个走「符号是求出来的」，一个走「符号根本不需要」。两条路的交集是：**最终要的曲面（或等值面）在整体翻号下不变**（Poisson 等值面取均值、PNF 张量翻号不变）。

## Previous Work

原文 §2 把相关路线分得很清楚（下表引用为原文的类别与代表作）：

| 类别 | 代表 | 做法 | 留了什么口子 |
|---|---|---|---|
| 神经隐式表面 | NeuS / VolSDF / UNISURF / Neuralangelo | 图像 ↔ SDF/occupancy，射线反复求场 | 求场贵；本文换显式原语 |
| 高斯表面重建 | SuGaR、2DGS、Gaussian Surfels、PGSR、GOF、AmbiSuR、MGSR、PlanarGS、PlanarSplatting、Sparse2DGS、QuickSplat | 平面原语 / 几何正则 / 光度歧义 / 平面先验 / 稠密匹配初始化 | **相邻法线轴的冲突没人统一**（本文的切口） |
| 几何先验 | 单目深度与法线监督、多视法线整合、稠密匹配 | 给监督信号 | 是「从观测直接估」；本文是「在一群高斯之间达成一致」 |
| 无向点云定向 | Dipole Propagation 2021、SHS-Net、G3R 2026、PNF 2026 | 从点云/邻域估无向法线或定向 | **PNF 用张量做凸优化**（本文的表示来源）；**在点云上做，不涉及渲染** |
| 高斯法线估计 | 从高斯协方差取最小特征向量（2DGS/PGSR 等） | 每个高斯一个无向轴 | **单点估计、不带跨高斯一致性**（本文用图 + 场把它们串起来） |

> 一句话定位（原文 §1）：*"We address a complementary challenge: jointly reconciling uncertain orientation cues across compatible primitives so that their local tangent planes describe a coherent surface."*

## Core Idea

### 一、表示：把「轴」变成凸集里的点

每个高斯 $i$ 有均值 $\mu_i$、协方差 $\Sigma_i$、不透明度 $\alpha_i$、颜色 $c_i$。取 $\Sigma_i$ 最小特征值的单位特征向量 $n_i$（最小特征值单重时唯一），它的**轴**写成秩一投影子

$$Q_i^G = n_i n_i^\top \quad(\text{翻号 } n_i\to -n_i \text{ 不变}).$$

一个投影子只能表示**一个**轴。为了容纳「模糊 / 竞争的方向证据」，PNF 把它松弛到凸包

$$\mathcal C=\{X\in\mathbb S^3:\ X\succeq 0,\ \operatorname{tr}X=1\},$$

每个高斯配一个软场张量 $P_i\in\mathcal C$，整体 $P=(P_1,\dots,P_N)$。谱分解 $P_i=U_i\operatorname{diag}(\lambda_{i1},\lambda_{i2},\lambda_{i3})U_i^\top$，$\lambda_{i1}\ge\lambda_{i2}\ge\lambda_{i3}\ge0$、$\sum_k\lambda_{ik}=1$：

| 谱 | 读法 |
|---|---|
| $\lambda=(1,0,0)$ | 就是一个轴（秩一投影子 $u_1u_1^\top$，是 $\mathcal C$ 的极点） |
| $\lambda_1>\lambda_2$ | 最近秩一投影子唯一 = $u_1u_1^\top$；**$c_i=\lambda_{i1}-\lambda_{i2}$** 是「有多确定」 |
| 三个都大 | 方向存疑（软张量把「几个候选轴」都留着） |

> **这就是「符号被删掉」的那一步**：$nn^\top$ 里没有符号可翻；而 $\mathcal C$ 是把所有秩一投影子**凸包**起来 ⇒「不选符号」与「凸优化」第一次同时成立。（[[Projective Normal Field]]：为什么不能待在秩一集上——秩一集非凸。）

### 二、三块证据：图 / 锚 / 渲染

**① 可见性 + 外观引导的图**（§4.1，Fig 3）。先建 kNN（$k=16$，对称化）候选边；再用四道**门控**筛成 $E_0$：不透明度、法线轴一致、共享视图覆盖、深度连续性（硬拒绝）；最后每条保留边一个**六因子乘积权**

$$\omega_{ij}=\kappa^{\rm dist}_{ij}\kappa^{\rm norm}_{ij}\kappa^{\rm opac}_{ij}\kappa^{\rm vis}_{ij}\kappa^{\rm depth}_{ij}\kappa^{\rm rad}_{ij}\in[0,1].$$

**乘积 = 任何一票反对就衰减**（不是删边：辐射相似度 $\kappa^{\rm rad}$ 只**衰减**权重，不删边 —— 图 3 里 $(i,\ell)$ 那一条）。$s$ = 保留边长的中位数，$d_{ij}=\mu_j-\mu_i$，$r_{ij}=d_{ij}/\|d_{ij}\|_2$。

![[Research/Files/Pictures/Zou 2026 — 图3 可见性与外观引导的图构造.png]]
**读图**：左 → 中 → 右 = 空间候选 → 门控后的图 → 加权。虚线 = 候选边，实线 = 保留边，线粗 = 权重大。**看两点**：$(i,j)$ 被深度门控删、$(i,k)$ 被不透明度门控删（硬拒绝）；$(i,\ell)$ 颜色不搭但**没被删**，只是线变细（软衰减）。（Fig. 3，Zou et al. 2026）

**② 高斯感知的锚**（§4.2）。两种互补的来源：**邻居中心的散布**与**协方差给的轴**。对 $i$ 的 $E_0$ 邻居 $\mathcal N(i)$：

$$S_i=\frac{1}{\lvert\mathcal N(i)\rvert}\sum_{j\in\mathcal N(i)}\frac{d_{ij}d_{ij}^\top}{s^2},\quad
A_i^{\rm PCA}=\frac{\exp(-S_i/\tau_i)}{\operatorname{tr}\exp(-S_i/\tau_i)},\quad
A_i=\eta_i Q_i^G+(1-\eta_i)A_i^{\rm PCA}.$$

- $S_i$ 的特征值小 = 那个方向的散布小 = **法线候选**（soft-PCA 用指数把「低散布方向」抬成高权重，同时保留多个候选轴）；
- $\eta_i\in[0,1]$ 随**不透明度与支持视角数**升：越「看得清、看得多」的高斯，越信它协方差给的轴；
- 两个分量都在 $\mathcal C$ 里 ⇒ 凸组合还在 $\mathcal C$ 里（可行）。

**③ 渲染一致性**（§4.3）。像素 $p=(m,u)$ 上 alpha 混合系数 $b_{pi}\ge0$（$\sum_i b_{pi}=1$）固定时，场被「渲染」成张量

$$\mathbf T_p(\mathbf P)=\sum_i b_{pi}\,R_mP_iR_m^\top\quad(\text{世界坐标转相机});$$

目标是从**当前渲染深度**算出的单位法线 $\hat n_p^d$ 的投影子 $D_p=\hat n_p^d\hat n_p^{d\top}$，于是

$$E_{\rm img}(P)=\frac{1}{2}\sum_p\omega_p\lVert \mathbf T_p(\mathbf P)-D_p\rVert_F^2.$$

**关键性质**：归一化的可行张量混合**只有在所有正权贡献者都同意同一轴时**才可能等于一个秩一投影子 ⇒ 像素把「同一像素上的所有高斯」绑在一起；不同视角约束同一场的不同混合 ⇒ 把图像证据拉进轴场推断。**而且 $\mathbf T_p$ 对 $P$ 是线性的** ⇒ $E_{\rm img}$ 是凸二次。

### 三、场子问题：PNF 能量 + 渲染项

$$\mathbf P^\star=\arg\min_{\mathbf P\in\mathcal C^N}\underbrace{E_{\rm geom}(\mathbf P)+\lambda_{\rm img}E_{\rm img}(\mathbf P)}_{E_{\rm PNF}(\mathbf P)},\qquad
E_{\rm geom}=\sum_i\gamma_i\operatorname{tr}(S_iP_i)+\frac12\sum_i\rho_i\lVert P_i-A_i\rVert_F^2+\frac12\sum_{(i,j)\in E_0}\omega_{ij}\Big[\beta_s\lVert P_i-P_j\rVert_F^2+\beta_t\lVert(P_i+P_j)r_{ij}\rVert_2^2+\beta_q\big(r_{ij}^\top(P_i-P_j)r_{ij}\big)^2\Big].$$

**每一项都在说一件人事**：

| 项 | 写的是什么 | 管什么 |
|---|---|---|
| $\gamma_i\operatorname{tr}(S_iP_i)$ | 邻居中心沿 $P_i$ 支持方向的散布（对秩一 $uu^\top$ 就是 $\frac{1}{\lvert\mathcal N(i)\rvert}\sum(u^\top d_{ij}/s)^2$：**到过 $\mu_i$、法向 $u$ 的平面的平均平方距离**） | 让轴贴着邻域的低散布方向 |
| $\frac12\rho_i\lVert P_i-A_i\rVert_F^2$ | 锚项，**$\rho_i>0$** | 拉回局部先验 + **唯一解的来源** |
| $\beta_s\lVert P_i-P_j\rVert_F^2$ | 相邻张量一致 | 平滑 |
| $\beta_t\lVert(P_i+P_j)r_{ij}\rVert_2^2$ | 沿边方向的法向响应被压掉 | 边落在切面里 |
| $\beta_q(r^\top(P_i-P_j)r)^2$ | **只比沿边方向的二次型**（对应相邻二次模型的 Hessian / 中点梯度 / 中点值差） | 二阶一致 |

**强凸与唯一性（Thm A.1，原文附录 A）**：

> 固定高斯参数、图连通性、边方向、权重、$S_i$、锚 $A_i$、渲染证据之后，$E_{\rm PNF}$ 在 $\mathcal C^N$ 上**强凸**，强凸模至少 $m_\rho=\min_i\rho_i>0$ ⇒ **全局极小唯一**。

证明的骨架：只有锚项给**模**（其余项：$\operatorname{tr}(S_iP_i)$ 线性、三个边项非负、$E_{\rm img}$ 凸二次）——$\sum_i\rho_i\lVert P_i-A_i\rVert^2$ 在块 Frobenius 范数下给出 $\ge m_\rho$ 的二次项。**注意范围**：这句话只关于「固定另一半」的子问题；**没有说**「场推断 ⇄ 高斯优化」的交替整体会收敛。

![[Research/Files/Pictures/Zou 2026 — 图2 PNFSurf总览管线.png]]
**读图**：从左到右 = 多视图输入 → 训练 → 初始高斯（每高斯一个 $Q_i^G=n_in_i^\top$）→ 构图 → PNF 优化（$\mathbf P^\star=\arg\min E_{\rm PNF}$；$\mathbf T_p(\mathbf P)$ 与渲染深度 $D_p$ 比）→ 求解后的场（$P^\star$）→ 几何正则 → 高斯优化（$\mathcal L_{\rm axis}$/$\mathcal L_{\rm tan}$/$\mathcal L_{\rm sv}$/$\mathcal L_{\rm cv}$ 四个损失）→ 场景参数 $(\mu,\Sigma,\alpha,c)$。**顶上的回箭头 `Update graph and evidence` 是本文的"外循环"**：每次高斯更新完，图 / 锚 / 深度目标都可能要重算。（Fig. 2，Zou et al. 2026）

### 四、求解器：projected FISTA，投影是「特征值投单纯形」

$$\mathbf P^{(t+1)}=\Pi_{\mathcal C^N}\big(Y^{(t)}-\eta\nabla E_{\rm PNF}(Y^{(t)})\big),\qquad
Y^{(t+1)}=P^{(t+1)}+\frac{q_t-1}{q_{t+1}}(P^{(t+1)}-P^{(t)}),\quad q_{t+1}=\frac{1+\sqrt{1+4q_t^2}}{2}.$$

- **投影 $\Pi_{\mathcal C}$ 逐 3×3 独立**：$X=U\operatorname{diag}(z)U^\top\Rightarrow \Pi_{\mathcal C}(X)=U\operatorname{diag}(\hat z)U^\top$，$\hat z_k=\max(z_k-\theta,0)$，$\theta$ 使 $\sum_k\hat z_k=1$ —— **特征向量不动、特征值投到概率单纯形**（就是「张量的谱」这条路线的全部算法内容）。
- **初始化**：上次解（warm start）或锚 $A_i$；每次求解重置 $Y^{(0)}=P^{(0)}$、$q_0=1$；步长 $\eta\le 1/L$。
- **停止**：$r_t=\lVert P_{t+1}-P_t\rVert_F/(\eta\sqrt{9N})\le 10^{-4}$ 或 200 次；标准 FISTA 的 $O(t^{-2})$ 目标间隙界。
- **梯度**（图像项）：$\nabla_iE_{\rm img}(P)=\sum_p\omega_pb_{pi}\big(\sum_jb_{pj}P_j-Q_p\big)$ —— 先算每像素混合残差，再累加到贡献的高斯。

![[Research/Files/Pictures/Zou 2026 — 图4 投影FISTA与两基线求解器对比.png]]
**读图**：同一子问题（Replica room0，第 14,999 次迭代时 529,340 个高斯 / 4,150,742 条边）上三种投影一阶法的收敛：实线 projected FISTA、点划线 PGD、虚线 projected Adam；上排 $\lambda_{\rm img}=0$、下排 $0.05$；左是迭代数、右是墙钟。**看点**：FISTA 在两种设置下都最先跌破 $10^{-4}$ 虚线 —— 求解器选型本身被当成一项贡献写进了正文。（Fig. 4，Zou et al. 2026）

### 五、场怎么回到高斯：四个损失（梯度不过图也不过场）

场解完就被**固定**（连同深度法线目标、可靠性权），高斯优化器只收四个标量损失：

| 损失 | 式子 | 管什么 |
|---|---|---|
| **轴对齐** $L_{\rm axis}$ | $\dfrac{\sum_i c_i(1-n_i^\top P_i^\star n_i)}{\sum_i c_i}$，$c_i=\lambda_{i1}-\lambda_{i2}$ | 协方差的最小特征向量去贴场的主特征向量；**翻号不变**；谱越不集中权越小（歧义处不硬拧） |
| **切向一致** $L_{\rm tan}$ | $\dfrac{\sum_{(i,j)}\omega_{ij}\delta_{ij}^\top P_{ij}^\star\delta_{ij}}{\sum\omega_{ij}}$，$\delta_{ij}=d_{ij}/s$，$P_{ij}^\star=\frac{P_i^\star+P_j^\star}{2}$ | 相邻中心的位移里「法向分量」的平方 ⇒ 位移落到场的切面里 |
| **深度-法线** $L_{\rm sv}$ | $\dfrac{\sum_u w_u[1-\langle T(u),T^d(u)\rangle_F]}{\sum_u w_u}$，$T^d=\hat n^d\hat n^{d\top}$ | 渲染出来的高斯投影子（相机坐标）与渲染深度的法线一致 |
| **跨视图** $L_{\rm cv}$ | $\dfrac{\sum_{u\leftrightarrow v}w_{uv}[1-\langle T_u^w,T_v^w\rangle_F]}{\sum w_{uv}}$ | 同一世界轴在两视图里的张量内积 → 1 |

$$L=L_{\rm base}+\lambda_aL_{\rm axis}+\lambda_tL_{\rm tan}+\lambda_sL_{\rm sv}+\lambda_cL_{\rm cv}.$$

**三个细节值得记**：① 四个损失全都用**张量内积 / 矩阵元**，所以**对法线符号不变**（这是「不签符号」一路到底的地方）；② $\lambda_a=0.05,\lambda_t=0.01$ 在 5,000 步内线性升（避免早期场还不稳就把高斯拧歪），$\lambda_s=0.10,\lambda_c=0.05$ 固定；③ **梯度不穿过图构造与场推断**（原文明确：*Gradients update Gaussian parameters without passing through graph construction or field inference*）—— 这是交替法而非端到端可微。

## Technical Approach

**训练日程**（§4.4 + 增补 B.2）：PGSR 或 AmbiSuR 骨干先训（DA3 深度初始化、2σ 截断）；**总 30,000 步**，第 **15,000** 步开始构图 + 场推断 + 四个损失；$k=16$；$\lambda_a=0.05$、$\lambda_t=0.01$（第 15k→20k 线性升），$\lambda_s=0.10$、$\lambda_c=0.05$；每次训练迭代解一次子问题（warm start），场与深度目标在该步高斯更新期间固定。

**图的刷新规则**（增补 B.2）：第 15k 步后每步检查，满足任一即重建 —— 距上次 100 步、任一高斯中心位移 $\ge0.25s$、有高斯增/分/剪、相机或 SH 阶数变化失效了观测；重建之间复用连接、只刷新证据；中位边长 $s$ 每次重建时重算。**这就是为什么它是一篇「系统工程」味很重的方法论文**：图不是一次性建的，而是跟着高斯密度控制一起维护。

**评测**：7 个基准 —— 物体（DTU 15 扫描、NeRF-Synthetic 8 场景）；室内（Replica 8、ScanNet++ 4 DSLR、MuSHRoom 5）；混合（Tanks and Temples 6、Mip-NeRF 360 9）。室内 CD 用 20 万点、5 cm F-score 阈值、固定采样种子 0；DTU 用 CD (mm)；T&T 用 0–1 F-score；渲染用 PSNR/SSIM/LPIPS。指标定义先定死（避免「自报告口径」类坑）。

**结果读数**：

| 基准 | 骨干 | 骨干 → PNFSurf | 备注 |
|---|---|---|---|
| DTU CD (mm) | PGSR | 0.52 → **0.45** | 时间 0.8 → **1.9 h** |
| | AmbiSuR | 0.46 → **0.44** | 0.7 → **1.7 h** |
| NeRF-Synthetic CD×10² / NC | PGSR | 1.82 → **1.58** / 76.76 → 78.75 | |
| | AmbiSuR | 1.67 → **1.61** / 76.81 → 78.86 | |
| Replica CD (cm) / F / NC | PGSR | 8.51 → **4.95** / 63.67 → 74.77 | PNFSurf-A 4.75 / 76.10 / 88.50 |
| | AmbiSuR | 6.15 → **4.75** / 72.29 → 76.10 / 86.85 → 88.50 | |
| ScanNet++ CD / F / NC | PGSR | 6.04 → **3.75** / 66.72 → 77.57 / 85.03 → 88.95 | |
| | AmbiSuR | 7.67 → **3.31** / 58.64 → **84.72** / 83.06 → 88.86 | 全篇最大增益 |
| MuSHRoom CD / F / NC | PGSR | 11.30 → **5.91** / 56.37 → 68.38 / 72.09 → 79.68 | NC 仍低于 AmbiSuR 81.09 |
| | AmbiSuR | 6.32 → **4.87** / 67.56 → 72.40 / 81.09 → 82.54 | |
| T&T F（六场景均值） | PGSR | 0.50 → **0.53** | PNFSurf-P 均值仍低于 AmbiSuR 0.54 |
| | AmbiSuR | 0.54 → **0.56** | |
| Mip-NeRF 360（室外 / 室内） | PGSR | PSNR 24.76 → 24.78 / 30.26 → 30.32；SSIM 0.752 → 0.753 / 0.930 → 0.932；LPIPS 0.203 → 0.201 / 0.158 → 0.155 | 全项小升 |
| | AmbiSuR | 室外 24.74 → 24.74、0.752 → 0.753、0.202 → 0.203；室内 30.06 → 29.94、0.928 → 0.928、0.159 → 0.160 | 有升有降 |

**匹配训练时间对照（Table 5，DTU）**：把 PGSR 也训到 1.9 h / AmbiSuR 训到 1.7 h（即不再加 15k 步），得 PGSR 0.52→（1.9 h 训练）仍是 0.52 vs PNFSurf-P 0.45（**ΔCD −0.07 mm，−13.46%**）；AmbiSuR 0.46 vs PNFSurf-A 0.44（**−0.02 mm，−4.35%**）——**收益不是「多训一会儿」买来的**。

**消融（Table S1，Replica，CD / F / NC）**：PNFSurf-P 完整 4.95 / 74.77 / 87.97；去 $L_{\rm axis}$ 5.11 / 73.90 / 86.67；去 $L_{\rm tan}$ 5.24 / 73.44 / 87.11；去 $L_{\rm sv}$ **5.37** / 72.93 / 86.04（掉最多）；去 $L_{\rm cv}$ 5.30 / 73.05 / 86.30。PNFSurf-A：完整 4.75 / 76.10 / 88.50；去 $L_{\rm axis}$ 4.86 / 75.80；去 $L_{\rm tan}$ 5.02 / 75.34；去 $L_{\rm sv}$ 4.98 / 75.46；去 $L_{\rm cv}$ 5.14 / 75.05。⇒ **四项各有点用，但直接来自渲染深度的 $L_{\rm sv}$ 最不能少**（与「场只是把证据在邻居间摊开，深度法线才是新鲜信息」的直觉一致）。

## Key Contribution

1. **把「无向法线」变成凸问题接到 3DGS**：不引符号、不引入有向法线；高斯协方差最小特征向量 → 秩一投影子 → 凸集 $\mathcal C$ 上的软张量场；**所有损失用翻号不变的张量内积**。
2. **三块证据的接法**：可见性+外观引导的图（六因子权、四道门控；辐射相似度只衰减不删边）→ 把「哪些高斯该互相说服」说清；高斯感知的锚（协方差轴 ⊕ soft-PCA 邻居散布，按不透明度/视角支持混合）→ 保留局部先验；渲染项 $\mathbf T_p(\mathbf P)$ 对 $P$ 线性、把图像空间的一致性塞进场子问题。
3. **只在这个子问题上要理论**：固定证据 ⇒ 强凸（模 $\min_i\rho_i$）、唯一全局极小（Thm A.1）；并给出 projected FISTA 的谱投影 + 停止准则，和三种投影一阶法的对比（Fig 4）。
4. **一个可复用的工程模板**：场推断 ⇄ 高斯优化的交替；图按「100 步 / 0.25s / 增分剪 / 相机变化」刷新；四个损失带置信度权（$c_i$、$w_u$、$w_{uv}$）。
5. **诚实的对照口径**：匹配训练时间的 DTU 表（Table 5）说明增益不是「多训」；消融显示 $L_{\rm sv}$ 最重。

## Why It Works

**一句话：它把「法线符号」这个离散难点从问题里删掉了 —— 剩下的「轴」是一个凸集上的连续量，于是有唯一解、有投影算法、可以求梯度。**

- **为什么能删**：$nn^\top$ 在 $n\to-n$ 下不变；$\mathcal C$ 又在翻号下逐点不变 ⇒ 整个优化问题对符号不敏感。符号若要进来，只能通过「下游」（深度法线 $D_p=\hat n^d\hat n^{d\top}$ 也是投影子！）——所以**连监督信号都是无向的**。
- **为什么会有唯一解**：锚项 $\frac12\sum\rho_i\|P_i-A_i\|_F^2$ 是唯一给**强凸模**的项（其余项全凸或线性）——原文的 Thm A.1 就是把这句话写成块范数下的不等式；$\rho_i>0$ 是前提，不能省。
- **为什么渲染项是"新鲜的"**：PNF 的几何能量只在**空间图**上比较张量；渲染项把同一像素上 alpha 混合的多个高斯绑在一起（它们在图里不一定相邻），且深度法线是当前几何的**独立观测量** ⇒ 交替时不断给场新证据。
- **为什么场回去拧高斯有效**：$L_{\rm axis}$ 只用 $c_i$ 加权 ⇒ 谱不集中的高斯（歧义大）几乎不被拧；$L_{\rm tan}$ 把位移压回切面 ⇒ 相邻中心排成面；$L_{\rm sv}/L_{\rm cv}$ 把"法线一致"写回渲染出来的张量。
- **为什么最大的增益在 ScanNet++**（CD 7.67→3.31、F 58.64→84.72%）：AmbiSuR 骨干在该数据集上光度歧义最重（F 最低）⇒ 轴场补的正是「光度指不出法线」的那一块。

## Limitations

**作者自陈（§6）**：

1. **训练成本**：重复场推断使时间约 **2.4×**（DTU 0.8→1.9 h、0.7→1.7 h）；作者自陈「通过自适应更新日程降低开销是改善精度–运行时权衡的**有希望的方向**」——换言之**没做**。
2. **理论范围**：强凸只对固定证据的子问题成立；交替整体不保证收敛；梯度不穿过场推断。

**我读出来的冷水**：

3. **渲染指标不是单调变好**：PNFSurf-A 在 Mip-NeRF 360 室内 PSNR 29.94（低于 AmbiSuR 30.06）、LPIPS 0.160（差于 0.159）；室外 LPIPS 0.203（差于 0.202）——「几何增益 + 渲染持平略优」不等于处处更好。
4. **NC 的排序不稳**：MuSHRoom 上 PNFSurf-P 的 NC 79.68 < AmbiSuR 81.09（PGSR 的 72.09 被拉到 79.68 仍不够）；T&T PNFSurf-P 均值 0.53 < AmbiSuR 0.54。
5. **超参不齐**：文/附录给了 $\lambda_a,\lambda_t,\lambda_s,\lambda_c$、$k=16$、步数与求解器容差，但几何能量的 $\gamma_i,\beta_s,\beta_t,\beta_q,\rho_i$ 与 soft-PCA 温度 $\tau_i$ 的取值未逐项列出（$E_{\rm geom}$ 只在正文给了结构、非数值）⇒ 复现需等代码/项目页。
6. **无公开代码**（只有项目页 `elezou.github.io/PNFSurf/`）；预印本、无 venue；**LLM 使用声明**（ChatGPT 协助 formulation、数学论证与稿面）。
7. **评测基准是标准学术集**（Replica / ScanNet++ / DTU / T&T / Mip-NeRF 360 / NeRF-Synthetic / MuSHRoom），无游戏生产资产；两套骨干都是 PGSR / AmbiSuR ⇒ 对其他 GS 重建管线（如 2DGS、SuGaR、神经隐式）能否迁移未测（原文只测这两个 backbone）。
8. **「深度法线目标」是弱环**：$D_p$ 来自当前渲染深度；弱纹理区的深度本身可能就是错的（虽然交替可以自纠，但无独立真值可校验）。

## Game Development Relevance

**不改变今天的运行时，但把「资产扫描/重建」这一段的法线问题换了一种问法。**

- **3DGS 资产的生产管线**：用于**摄影测量/扫描资产（含高斯资产）入库前的几何质检验收**：NC 与 CD 的提升意味着「法线对齐、面连续」的代理指标更好 —— 对「高斯直接当资产」的管线是最直接的落点。
- **为什么对游戏相关（中）**：引擎里的实际资产仍是**网格**；GS 重建当前在**离线资产生产**（如用手机扫描一件道具 → 3DGS → 抽网格）环节，而不是运行时。**但它给了一个可以复用的模板**：「在凸集上表示无向轴 + 用置信度给梯度加权」—— 任何从**无向法线**（深度估计法线、法线贴图合成、扫描数据）聚合成一致场的场景都能搬。
- **与 [[Normal Orientation]] 的接缝**：SDF 烘焙、绕数分割、碰撞体都要求「**绝对朝外**」；PNFSurf 的场**不提供符号** ⇒ 下游要么用相机/射线定符号，要么接 iPSR/绕数那一路。**不要把「NC 提高」误读成「朝向已解决」——NC 是轴一致性，符号可以是任意一致的。**
- **「凸凸的」代价**：每高斯 6 个独立参数（对称 3×3、迹 1）+ 200 次以内的 FISTA ⇒ 它把「2.4× 训练时间」作为代价摆在了「用更好的场换几何」这一边；在离线可用、在线不可用。
- **可检验的判据（来自 Lyu 2026 / 今天）**：不要拿「网络更好」说事——**匹配训练时间对照**（Table 5）才是判断「是不是只是多训了一会儿」的顺序。

## Unreal Engine Relevance

**无直接映射（运行时产品层面）。** 它是离线重建/研究管线里的方法，和 UE 的接口只有两个：
- 重建出的网格可进 UE 的 **Geometry Script / Static Mesh** 常规流程；但 PNFSurf 不产出有向法线场，**不直接对接 UE 的 SDF 烘焙（Distance Field）或 Nanite**。
- **概念上可借的一件**：把「置信度 $c_i=\lambda_1-\lambda_2$」当作「这个高斯的法线可不可信」的显式标签——如果未来引擎侧要消费 3DGS / 神经表示资产的几何，这类逐原语置信度比单一标量质量分更有用。

## Technology Evolution

```text
1992  Hoppe      法线=单位向量 + 图上二元符号（归一化精度无法修一次翻转）
2006  Poisson    有向法线 → ∇·V → Δχ；等值面均值 ⇒ 整体翻号是规范
2013  GWN        阈值 0.5 ⇒ 必须绝对朝外
2022  iPSR       无向点云 → 迭代 PSR 重估法线（符号交给迭代）
2026  PNF        无向点云 → 凸张量 + 凸能量（符号从表示里删掉）
2026 ★ PNFSurf   PNF → 3DGS：图门控 + 锚 + 渲染项；固定证据子问题强凸、唯一解
        · 交替：场推断 ⇄ 高斯优化（30k 步，15k 起启用，四个翻号不变损失）
        · 代价：2.4× 训练时间；理论只到子问题
      ↓（可预期的下一步，非本篇）
      自适应更新日程 / 硬件初始化 / 更便宜的子问题求解 / 与有符号下游的接缝
```

**这条线没变的一句**：**重建的本质是「把一群互相矛盾的局部法线证据聚成一个场」** —— 1992 用 MST 传播、2006 用全局解方程、2026 用凸优化 + 渲染；换的是「证据怎么聚」，不是「法线要一致」。

## Relationships

### Based On

- **[[Projective Normal Field]]（PNF，Kong et al. 2026，arXiv:2609.34784）** —— 本页整个表示与几何能量都来自它：秩一投影子 → 凸集 $\mathcal C$、soft-PCA 锚（$A^{\rm PCA}=\exp(-S/\tau)/\operatorname{tr}\exp(-S/\tau)$）、三条边项（Hessian / 中点梯度 / 中点值差）。PNFSurf 的增量是「图门控 + 锚的混合 + 渲染项 + 四个损失」。
- **PGSR / AmbiSuR** —— 两个 backbone（平面高斯 + 单/多视几何正则；AmbiSuR 还加光度歧义与度量深度先验）；PNFSurf 作为**插件**接在它们后面。
- **DA3（Depth Anything 3, 2026）** —— 度量深度初始化。

### Extends

- **[[Normal Orientation]]** —— 不再解「哪边是外」：把符号从表示里删掉（$nn^\top$），把「一致性」写成张量场的光滑 / 渲染一致。**这是「相对一致」之后的第三种答案：不比符号，只比轴。**
- **[[Surface Reconstruction]]** —— 增加一条「从 3DGS 场里取曲面」的 2026 节点（与 Poisson 2006 的「有向法线 → 指示函数」、iPSR 2022 的「无向点 → 迭代重估」并列）。
- **[[Gaussian Splatting]]** —— 几何质量线的新节点（「别只看渲染，先让法线轴对齐」）。
- **[[Isosurface Extraction]] / 深度-法线一致** —— 它把「等值面从哪个场来」这个问题换成了「场从哪些观测来」；真正取网格时还是用渲染深度 / PGSR 的几何（本文以 CD/NC 评几何，不主张换提取器）。

### Contrasts

- **对 [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]]**：Shi 用连续理论证明「哪边是外」唯一；PNFSurf 直接**不问这个**。两者对的是不同的问题：**Shi 回答「外法线是什么」，PNFSurf 回答「轴一致是什么」**。
- **对 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]**：Hoppe 的 Max-Cut 是离散符号的组合优化（NP-hard ⇒ 启发式）；PNFSurf 的 $\mathcal C^N$ 是凸的（⇒ 唯一解、有收敛率）——**代价是它放弃符号，只留轴**。

### Related

- **[[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006]]** —— 同一条「整体翻号是规范」的观察：Poisson 用等值面均值让整体符号消失，PNFSurf 用张量让符号根本不出现。
- **[[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points|Hou 2022（iPSR）]]** —— 今天的经典篇：**同样处理无向法线，但把符号交给迭代**（PSR→等值面→最近面法线平均，奇偶层逐步变对）。**PNFSurf 与 iPSR 是「无向 → 一致」的两条正交路：张量（凸）vs 迭代（奇偶）。**
- **[[Self-Intersection]] / [[Mesh Simplification]]** —— 下游：曲面从高斯/网格里出来后的拓扑与减面，本页不管。

### Followed By

- 尚未见公开引用（2026-12-15 预印本）；可预期的后续：自适应场更新、把 PNF 接到其他 GS 骨干、以及**与有符号下游（iPSR / 绕数）的拼接**。

## Personal Knowledge State

`Hard`。

**Easy 入口**：「法线有轴没有符号」「高斯协方差最小特征向量给法线轴」「3DGS 能训也能抽网格」——做 3DGS / 扫描资产的人都懂。

**Normal 的核心三条**：
1. **表示表**：单位向量（有向、非凸）→ 无向轴（无向、非凸）→ 秩一投影子（无向、非凸）→ 张量 $\mathcal C$（**无向、凸**）：PNF 用「秩一 → 松弛」换来了凸性。
2. **能量五项各管一件**（trace 贴低散布 / 锚给唯一性 / 边项一致 + 切向 + 二阶）；渲染项把同一像素的高斯绑在一起。
3. **「强凸只在固定子问题」**：固定证据有唯一解（Thm A.1）；交替整体不保证 —— **不要把子问题的定理读成端到端的保证**。

**Hard**：
- 谱投影 $\Pi_{\mathcal C}$（把 $3\times3$ 对称矩阵的特征值投到概率单纯形）为什么就是 Frobenius 投影（把「Frobenius 距离」与「谱距离」对上那一步）；
- Thm A.1 的块范数强凸推导（$\rho_i\ge m_\rho$ 如何逐项加起来）；
- $\beta_q$ 项 = 「相邻二次模型的 Hessian / 中点梯度 / 中点值差」那一步（只有转述，未读 PNF 原文）；
- 为什么 FISTA（加速）在非欧投影集上仍保持 $O(t^{-2})$（投影 FISTA 的条件）。
- 四个损失的梯度如何穿过「渲染的 alpha 混合」而不穿过场——是 stop-gradient 的工程取舍。

## Learning Value

- **对做几何/资产的人**：**「无向法线」不是缺陷，是可以被表示成凸量的**；以后看到「法线轴场」这个词，先问它「翻号不变吗」「凸吗」「符号去哪了」——三问就能定位它在哪条路上。
- **对读论文 / 做架构的人**：**「把离散难点从问题里删掉」是一种高级解法**。PNFSurf 没有更聪明地解符号，它换了一个**没有符号**的表示；但它也付了代价：证不了整体收敛、也给不了「哪边是外」。**看到「子问题强凸 + 唯一解」时，要立刻问「哪一个是固定不变的」**。
- **对做工程评测的人**：Table 5 的「匹配训练时间」是一种**成本对齐的对照**；Table S1 的「去掉 $L_{\rm sv}$ 掉最多」是「哪块证据最值钱」的读法 —— 两个都可直接搬到自己的消融设计里。

## Visualization

![[Research/Files/Pictures/Zou 2026 — 图1 自行车场景三种重建对照.png]]
**读图**：（同 TL;DR）bicycle 场景三列对照 + 辐条放大；看中间列的法线图与网格 —— 轴场把局部证据聚成连续曲面。（Fig. 1，Zou et al. 2026）

![[Research/Files/Pictures/Zou 2026 — 图2 PNFSurf总览管线.png]]
**读图**：管线四步：初始高斯（$Q_i^G$）→ 构图 → PNF 优化（$\mathbf T_p(\mathbf P)$ vs $D_p$）→ 几何正则 → 高斯优化（四损失）；顶上 `Update graph and evidence` 回箭头 = 外循环。（Fig. 2，Zou et al. 2026）

![[Research/Files/Pictures/Zou 2026 — 图3 可见性与外观引导的图构造.png]]
**读图**：kNN 候选 → 门控（不透明度 / 轴一致 / 共享视图 / 深度）→ 六因子权。**虚线候选、实线保留；$(i,j)$ 被深度删、$(i,k)$ 被不透明度删、$(i,\ell)$ 只衰减不删**。（Fig. 3，Zou et al. 2026）

![[Research/Files/Pictures/Zou 2026 — 图4 投影FISTA与两基线求解器对比.png]]
**读图**：固定子问题上 projected FISTA vs PGD vs projected Adam；$\lambda_{\rm img}=0/0.05$ 上下两排；左迭代、右墙钟；$10^{-4}$ 为目标虚线。（Fig. 4，Zou et al. 2026）

![[Research/Files/Pictures/Zou 2026 — 图5 Replica与ScanNet++室内定性对照.png]]
**读图**：Replica（上两行）/ ScanNet++（中两行）/ MuSHRoom（下两行），从左到右 2DGS → GOF → PGSR → AmbiSuR → PNFSurf-P → PNFSurf-A → GT；每格标 CD（cm）。**看 ScanNet++（中）CD 的红字与 patch 连续度**（全篇最大增益 7.67→3.31）。（Fig. 5，Zou et al. 2026）

![[Research/Files/Pictures/Zou 2026 — 图6 DTU与T&T及Mip-NeRF360定性对照.png]]
**读图**：DTU（上，CD mm，0.58→0.48 一档）/ T&T（中，F-score 0.66→0.69 一档）/ Mip-NeRF 360（下，SSIM 0.872→0.873）；列序同上图 + 最右 Reference Image。**看 DTU 那行的玩偶耳朵与 T&T 货车的窗框**（细节连续度）。（Fig. 6，Zou et al. 2026）

## Notes

- **入库日期 2026-12-17**。`arXiv:2612.24706v1 [cs.CV]`（cs.GR cross-list），15 Dec 2026 提交，**36 页**（正文 9 页 + 补充材料 27 页），25,918,840 B；PDF 一次 200（`arxiv.org/pdf/2612.24706`）。项目页 `https://elezou.github.io/PNFSurf/`；**无代码链接**（正文未给 repo）。
- **作者与单位**：Jianan Zou¹（华南理工）、Haihong Xiao²（合肥工业大学）、Jiayi Kong³、Junhui Hou⁴（香港城市大学）、Wenping Wang⁵（Texas A&M）、Ying He³*（南洋理工，通讯）。**Jiayi Kong 同时是 PNF（[19]）与 VECO 系 [18] 一作** —— 这篇是把自家点云 PNF 接到 3DGS 的「下游应用篇」。
- **选题依据**：12-16 的 [[Surface Reconstruction]] 刚把「四步拆分」写全（⓿ 朝向 → ① 表示 → ② 解 → ③ 提取），今天批次第一条就是「**用无向轴」跳过 ⓿** 的 2026 论文（`cs.GR` cross-list 第一条、也是全批唯一正面接 3DGS 几何）——和 12-15（Normal Orientation 建页次日来 Shi）、12-16（Walk on Stars）同型：**批次第一条正好压在昨天刚写完的地图上**。
- **今天批次里其余九条**（记名，不入）：`2612.24648` MATE-CAD（机械装配 CAD 评测，cs.GR 主，17 页；与 CAD 生成相关 → B-）；`2612.24213` SketchFluid（JCVM 接收，流体视频扩散 → B-）；`2612.23843` Tomori（AAAI27 扩展，稀疏视角层析高斯细化 → B-）；`2612.23870` LargeGS（UAV 大场景 GS，主机内存卸载，1.53–2.11× → B-）；`2612.23821` XRetarget（人形机器人重定向，cs.RO → C）；`2612.23368` What Does an LLM Know about a Corgi?（LLM 可视属性发现 → C）；`2612.22991` Conditioning-aware surface parameterization（cs.CG，API published 2026-10-04 与批次不一致 → C）；`2612.22282` CamTrace（图像到 3D 生成器的位姿涌现，24 页 → B-）；`2612.24556` FF-AdaIR（LoViF ECCV 2026 workshop 图像复原 → C）。
- **元数据不一致（记下）**：arXiv API `published` 2026-12-15T15:41:12Z；编号 `2612.*` 进入 `cs.GR/recent` 的 `Wed, 16 Dec 2026` 批次。**入库日期以 listing 批次为准**（12-16 美东批次、12-17 处理）。
- **和 PNF 原文的分工**：PNF 原文（arXiv:2609.34784，2026-09）本库外，只从本篇转述读到（公式在 PNFSurf §4 与附录 A 引了一遍）；**PNF 的完整算法（soft-PCA 的温度、边项系数、在 UDF 上的用途）没有一手**——这是 [[Projective Normal Field]] 的 Learning Gap #1。
- **一处口径提醒**：NeRF-Synthetic 的 CD 是「乘以 $10^2$」的归一化（表头 `CD×10²`）；DTU 是 mm；T&T 的 F 是 0–1。**跨基准比 CD 数字会闹笑话**（1.58 vs 0.45 不是一个单位）。
- **LLM 声明（原文 §LLM Usage Statement）**：使用 ChatGPT 协助 formulation、数学论证与稿件；作者复核并负责。**照录，避免把"文笔流畅"当证据**。
- **命名注意**：标题里的 "Projective Normal Fields" 是 **PNF 的投影子/凸张量**义，不是「射影几何」；与 [[Normal Orientation]] 的 "orientation" 不同词根 —— 别混。
