---
type: concept
user_level: Normal
aliases: ["Material Point Method", "MPM", "物质点法", "质点法", "MPM Lite"]
prerequisites: ["连续介质力学（变形梯度、应力）", "Corotated Elasticity", "粒子系统 / PIC-FLIP", "隐式积分与稀疏线性求解"]
first_introduced: "1995（Sulsky 等，MPM 原始论文）；图形学入口 2013（Stomakhin 等，雪）"
---

# Material Point Method

> **一句话**：**历史放在粒子里（位置、速度、变形梯度 $F$、塑性 $F_P$），求解放在网格里** —— 粒子把质量 / 动量「借」给网格，网格解完方程再还回粒子；网格没有拓扑，所以断裂、大变形、自碰撞都不需要重网格。
>
> **别混**：这不是「粒子模拟」（纯 SPH / 纯 PBD），也不是「网格 FEM」——它是**拉格朗日粒子 + 欧拉网格**的混合（hybrid Eulerian–Lagrangian）。

## Definition

**粒子（物质点）**携带：位置 $x_p$、速度 $v_p$、质量 $m_p$、体积 $V^0_p$、变形梯度 $F_p$（以及塑性部分 $F_{P,p}$、体积比 $J_p$ 等历史量）。

**网格**：规则欧拉网格（或稀疏八叉树 / tile），只在这一步用来**解动量方程**；每步结束时网格状态**丢掉 / 重建**（不需要保持拓扑）。

**一步 = 三件事**：

1. **P2G（粒子 → 网格）**：把质量、动量栅格化到网格节点（用核函数 $w_{ip}$ 加权）；并把粒子上的本构应力算成节点力。
2. **网格求解**：在网格节点上更新速度（显式 / 半隐式）、处理碰撞 / 接触。
3. **G2P（网格 → 粒子）**：把网格速度插值回粒子（PIC / FLIP / APIC / MLS 各种变体）；更新 $F$、位置。

> 数学本体是「弱形式动量方程在粒子–网格两组基函数之间的投影」；**工程上最值钱的是那个「网格每步可以扔掉」的性质**。

## Core Principle

### 一、为什么是「粒子 + 网格」

| 需求 | 纯粒子（SPH / PBD） | 纯网格 FEM | **MPM** |
|---|---|---|---|
| 大变形 / 断裂 | 可以，但无本构层 | **要重网格** | **不用重网格**（网格无拓扑） |
| 弹性刚度 / 本构 | 弱（核近似） | **强** | 中（$F$ 在粒子上，精度打折） |
| 塑性历史 | 要自己存 | 存在单元上（重网格会丢） | **存在粒子 $F_P$ 里，天然跟着走** |
| 每步成本 | 低 | 中 | **高**（网格重建 + 传递 + 求解） |

**一句话**：**MPM 用「每步的网格成本」换「不用重网格 + 塑性 / 断裂免费」**。2013 年 Stomakhin 说「对雪这是划算的取舍」—— 因为雪的核心正是**塑性**与**断裂**。

### 二、一帧的骨架（以 Stomakhin 2013 的 10 步为例）

```text
粒子 x, v, m, F  ──① 质量 / 动量栅格化（P2G）
                  ──② 粒子体积 / 密度（首步）
                  ──③ 网格力 f_i = −Σ_p V0_p (∂Ψ/∂F_E)(F_E)^T ∇w_ip
                  ──④ 网格速度 v*（重力等）
                  ──⑤ 网格碰撞（level set）
                  ──⑥ 网格线性求解（半隐式；质量对称）
                  ──⑦ 更新 F_p ← (I + Δt ∇v_p) F_p
                  ──⑧ 速度回写（PIC/FLIP 混合：v ← (1−α)v_PIC + α v_FLIP）
                  ──⑨ 粒子碰撞
                  ──⑩ 更新位置 x ← x + Δt v
```

**G2P 的四种变体**（决定了「耗散 vs 噪声」）：

| 变体 | 回写什么 | 特点 |
|---|---|---|
| **PIC** | 网格速度 | 耗散大（速度每步被抹平） |
| **FLIP** | 网格速度增量 $\Delta v$ 加回旧粒子速度 | 保「记忆」、但高波数噪声 |
| **PIC/FLIP 混合**（2013 雪：$\alpha=0.95$） | $(1-\alpha)$PIC + $\alpha$FLIP | 工程折中 |
| **APIC**（Jiang 2015）/ **MLS-MPM**（Hu 2018） | 再带仿射矩阵 $C_p$（速度梯度） | 保角动量、更准、更适合 GPU |

**插值核**：三次 B-样条（dyadic product）—— 比双线性平滑，减少粒子穿越网格的「粘滞 / 伪应力」；现代 GPU 版常用二次 B-样条 + MLS 权重。

### 三、本构与塑性：一切都在 $F$ 上

- **乘法分解** $F=F_EF_P$：$F_E$ 是弹性（决定应力），$F_P$ 是塑性历史（不产生应力）。
- **弹塑性返回映射**：每步先更新 $F$，再做 SVD / 奇异值钳位，把「超出屈服的部分」归进 $F_P$（Stomakhin 2013：$F_E=U\Sigma V^{\mathsf T}$ 钳位、$F_P=V\Sigma^{-1}U^{\mathsf T}F$）。
- **不同材料 = 不同 $\Psi(F_E,F_P)$**：

| 材料 | 本构 | 代表 |
|---|---|---|
| 雪 | fixed corotated + $\mu,\lambda$ 随 $J_P$ 指数硬化 + 奇异值钳位 | Stomakhin 2013 |
| 沙 | Drucker–Prager（非关联塑性）+ 硬化 | Klár 2016 |
| 橡胶 / 可压弹性体 | 可压 neo-Hookean / 塑性 | Fang 2019（Silly Rubber） |
| 薄壳 / 布 | MPM 薄壳 / 各向异性弹塑性 | Guo 2018、Jiang 2017 |
| **纤维填料** | **van Wyk 压实 + Hencky 剪切 + 帽盖塑性 + 慢回弹** | **Lu 2026** |

- **Plasticity 是 MPM 的近乎理想属性**（原文 §3）：$F$ 的数值误差会**累积成人工塑性** —— 做塑性是优点，做精确弹性是缺点（[[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|Böttcher 2026]] 就是来修这个缺点的）。

### 四、显式 vs 半隐式：账在时间步上

| | 显式 | 半隐式（Stomakhin 2013） | 隐式（MPM Lite 2026） |
|---|---|---|---|
| 步长 | $\Delta t\simeq10^{-5}$ | $\Delta t\simeq0.5\times10^{-3}$ | $h=0.5$–1 ms（场景而定） |
| 每步 | 便宜 | 解质量对称系统，CR 10–30 次、无预条件 | Newton / PCG，较贵但更稳 |
| 稳定 | 受 CFL 限制 | 放宽 ~50× | 大步 + 强材料 |

**关键读数（2013）**：共轭残差 10–30 次迭代，**与网格分辨率、粒子数无关**。

### 五、两笔永远要记的账

1. **弹性精度打折**：$F$ 从网格速度梯度插值而来，精度低于网格 FEM 的单元 $F$ ⇒ **MPM 的误差累积成人工塑性**；弹性回复 / 精确定量场景是弱项。
2. **传递耗散 / 噪声**：PIC 耗散太大、FLIP 噪声太大、APIC / MLS 是折中；核函数宽度（$w_{ip}$ 的支撑）决定「网格穿越伪影」；现代 GPU 版靠稀疏 tile + 8 个节点局部性做到近实时（见下一节「六、多求解器强耦合」）。

### 六、多求解器强耦合（2026 的前沿用法）

MPM 最擅长的场景是**一种材料**；遇到「两种材料各自最好用不同求解器」（布壳 + 填料、布 + 沙、刚体 + 水），就有三条路：

| 路线 | 做法 | 代价 |
|---|---|---|
| **统一系统（monolithic）** | 把壳顶点 + 网格节点拼进一个 Newton 系统 | 每步 1.4–2.9 s；网格变大后 merged rows 从 57K 涨到 364K（Lu 2026 Table 5） |
| **barrier 强耦合**（BFEMP 2022 / IPC） | 用一个势垒把两种材料放在统一变分框架里 | barrier 激活时昂贵；需两套求解器共有能量 |
| **冻结力分裂**（Dynamic Duo 2024） | 一步内力冻结、交替更新 | **力有上界** $f\le m_{\mathcal I}b/h^2$ ⇒ 重碰撞时**穿透 / 动量不守恒**（1 kg 布落 24 kg 球：穿 52 mm、±2 kg·m/s） |
| **consensus ADMM**（Lu 2026） | 接口粒子一份**位置副本 $z_p$**：壳把它当厚接触点、MPM 把它当二次目标；乘子 $u_p$ 攒分歧；末尾补一次填料求解保动量 | 双隐式、一步内整体作用、动量守恒；**非凸无收敛保证**；每步 80 ms–数秒（离线） |

> **判据**：多求解器耦合里，先问「**界面上的冲量对得上吗**」—— Lu 2026 的 Fig 16（0.003 vs ±2 kg·m/s）是这条判据最干净的实验。

## Prerequisites

- **连续介质力学基础**：变形梯度 $F=\partial x/\partial X$、极分解 / SVD、$J=\det F$、Cauchy 应力、**乘法分解 $F=F_EF_P$**。
- **本构模型**：[[Corotated Elasticity]]（fixed corotated / StVK）—— 雪与很多 MPM 材料的弹性部分。
- **时间积分与线性求解**：隐式 Euler / 半隐式（$v^{n+1}$ 解一个线性系统）、共轭梯度 / 共轭残差 / Newton。
- **PIC / FLIP 的直觉**（来自流体）：粒子与网格之间来回传递质量 / 动量，各自会带来什么误差。
- **粒子系统**（[[Particle Systems]]）：粒子有位置 / 速度 / 质量。

## Historical Evolution

```text
1986  Brackbill & Ruppel   PIC / FLIP：粒子 + 网格做流体
1995  Sulsky 等            ★ MPM 原始论文：PIC/FLIP 推广到固体（连续体力学）
2005  Zhu & Bridson        不可压 FLIP 沙（库外）
2009  McAdams 等           不可压 FLIP 头发（库外）
2012  Stomakhin 等         fixed corotated / energetically consistent 弹性（本库 [[Corotated Elasticity]]）
2013  ★ Stomakhin 等        MPM 进图形学（雪）：半隐式 + 弹塑性本构（本库）
        · 4–10 粒子/格；Δt 1e-5 → 5e-4；CR 10–30 次；PIC/FLIP α=0.95
2014  Stomakhin 等         Augmented MPM：相变 / 多材料（库外）
2015  Jiang 等             APIC：仿射粒子（库外）
2016  Klár 等              Drucker–Prager 沙（库外）；Jiang 等 SIGGRAPH MPM 课程（库外）
2017  Jiang 等             各向异性弹塑性布（库外）
2018  Hu 等                MLS-MPM（GPU 化关键）；Guo 等 MPM 薄壳（库外）
2019  Fang 等              Silly Rubber（可压弹性体）；Macklin 等 unified particle（库外）
2020  Fang 等              IQ-MPM（库外）
2022  Li 等                BFEMP：FE–MPM 强耦合（barrier）；Hsu 等 sag-free MPM（库外）
2024  Li 等                Dynamic Duo：冻结力分裂（库外）
2025  Wang 等              Cirrus：稀疏八叉树 tile GPU MPM（TOG 44(4)，库外）
2026  Feng 等              MPM Lite（TOG 45(4)，arXiv:2602.07853，库外）
2026  ★ Lu 等              composite fabrics：MPM Lite 填料 + 隐式壳 + consensus ADMM（本库）
2026  Böttcher 等          Total Deformation-based MPM：修「完美弹性为什么不准」（本库）
```

**这条线没变的一句**：**「粒子存历史，网格解方程」** —— 三十年里变的是**本构**（雪 → 沙 → 橡胶 → 布 → 纤维 → 多材料）、**每步怎么解**（显式 → 半隐式 → 隐式 GPU）与**跟谁耦合**（单材料 → FE–MPM → 壳–MPM ADMM）。

## Important Papers

| 论文 | 年 | 在本页的位置 |
| --- | --- | --- |
| [[Stomakhin 2013 — A Material Point Method for Snow Simulation\|Stomakhin 2013（雪）]] | 2013 | **图形学入口。** 半隐式 MPM + 弹塑性雪本构（fixed corotated + 指数硬化 + 奇异值钳位）；4–10 粒子/格；7.2M 粒子 35.7 min/帧 |
| [[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids\|Böttcher 2026]] | 2026 | **弹性精度的那笔账。** 总变形（total deformation）视角修「完美弹性在 MPM 里不准」 |
| [[2026-12-18-Lu — Realistic Composite Fabrics\|Lu 2026]] | 2026 | **多求解器强耦合。** MPM Lite 做纤维填料 + 隐式壳 + consensus ADMM（位置副本 $z_p$）；一步内填料整体作用于壳 |
| Sulsky 等，MPM（原始） | 1995 | 算法骨架（粒子 + 网格、P2G/G2P）—— **库外** |
| Feng 等，MPM Lite（TOG 45(4)，arXiv:2602.07853） | 2026 | **Lu 2026 的填料求解器**：隐式 MPM；**库外，未读** |
| Zheng 等，无势垒增广拉格朗日弹性动力学（TOG 45(5)，arXiv:2512.12151） | 2026 | Lu 2026 的壳接触求解器（非 MPM 本体，但同属 2026 耦合栈）—— **库外** |
| Jiang 等，APIC（2015）/ Hu 等，MLS-MPM（2018） | 2015 / 2018 | G2P 的现代变体（仿射 / MLS 权重），GPU MPM 的基础 —— **库外** |
| Klár 等，Drucker–Prager 沙（2016） | 2016 | 非关联塑性进 MPM —— **库外** |
| Wang 等，Cirrus（TOG 44(4)，2025） | 2025 | 稀疏八叉树 tile 的 GPU MPM（Lu 2026 的网格结构来源）—— **库外** |
| Li 等，BFEMP（2022）/ Li 等，Dynamic Duo（2024） | 2022 / 2024 | FE–MPM 强耦合的两条前辈路（barrier / 冻结力）—— **库外** |
| Hsu 等，sag-free MPM（TOG 41(4) 64，2022） | 2022 | 第一个 MPM sag-free 初始化（Lu 2026 的初始化前辈）—— **库外** |

## Related Concepts

- [[Cloth Simulation]] —— 布料与 MPM 的交叉：MPM 薄壳、纤维填料（Lu 2026）；「布壳 + 填料」复合面料是两条线在 2026 的会师。
- [[Contact Dynamics]] —— MPM 的接触（level set / 粒子碰撞 / 界面 ADMM）；「无势垒增广拉格朗日」是 2026 接触侧新样本。
- [[Corotated Elasticity]] —— MPM 材料（雪、橡胶、布）的弹性本构家族；fixed corotated 是 Stomakhin 2013 的弹性部分。
- [[Fluid Simulation]] —— PIC/FLIP 的出处（MPM 是它的固体版）；Stam 稳定流体与本页的「网格每步重建」是两种不同的欧拉化思路。
- [[Position Based Dynamics]] / [[Substepping]] —— 实时侧的另一条路：PBD 用约束投影 + 子步；MPM 用粒子历史 + 隐式网格。
- [[Particle Systems]] —— 同一套粒子骨架；MPM 多了网格求解与 $F$。
- [[2026-10-07-Simulation Methods for Multiphysics Phenomena in Visual Computing|多物理综述 2026]] —— 给 MPM 与多求解器耦合在「多物理」里的位置。
- [[Neural Physics Simulation]] —— 神经布料 / 神经模拟的对照；MPM 目前几乎没有「学出来」的版本（库内未见）。

## Technologies

- **没有引擎原生 MPM**：UE Chaos / Unity / PhysX 都没有 MPM 求解器；游戏里的雪 / 沙 / 软体是**高度场 / 顶点形变 / PBD 粒子 / 着色器**。
- **离线 / 影视**：Disney 2013 的雪（本页经典篇）是首例；之后雪、沙、雪崩、可压软体进了 VFX 管线（Houdini 侧常用自定义 / 插件 MPM，非内置开箱）。
- **GPU / 研究原型**：Taichi / Warp 社区有 MLS-MPM 示例（**近实时**：数万至十万级粒子、单卡）；Cirrus（2025）等稀疏 tile GPU 网格把 MPM 推向「更精细、更快」；**商业游戏仍无实时 MPM 产品**。
- **MPM Lite（2026）**：Lu 2026 用的隐式 MPM 求解器 —— 更稳的大步 + 稀疏八叉树 tile 网格 + 每步重建。
- **实现要点**：B-样条核（三次 / 二次）、P2G 用原子加或局部性分块（GPU 竞争）、G2P 选 PIC/FLIP/APIC/MLS、碰撞用 level set 或 SDF、$F$ 更新用 $\nabla v$ 插值、本构需要 $\partial\Psi/\partial F_E$ 与 Hessian（隐式时）。

## Game Applications

- **雪地 / 沙地变形**：游戏主流是**高度场 + 顶点位移 / 位移贴图**或**粒子 + 网格烘焙**；MPM 的「压缩变硬、拉伸变弱」与「粘 / 滑二选一」两条规则可以**降维搬到**实时模型里（不需要 MPM 本体）。
- **可破坏 / 可压材料**：雪崩、塌方、沙丘 —— 离线过场 / 预渲染；实时侧用简化粒子（PBD / 高度场）近似。
- **服装 / 床品（复合面料）**：Lu 2026 的羽绒服 / 被子 / 枕头 —— **离线质量级**（每步 80 ms 至数秒），用作影视 / 过场 / 离线资产；**不是游戏运行时技术**。
- **不适用**：实时大场景（每步分钟级的历史包袱 + GPU 版仍然昂贵）；需要精确弹性回弹的场景（弹性精度是 MPM 的短板）。
- **一个可检验的判据**：若你想在引擎里「假装」MPM 的雪 —— 先看你的模型有没有**压缩 / 拉伸不对称**：若压缩和拉伸用同一个刚度，那它既不会压紧也不会碎，只是会「变形」。

## Personal Knowledge

`Normal`。

**Easy 入口**：「粒子带状态、网格解方程、解完扔掉网格」「雪越压越紧、拉长会碎」—— 物理 / 特效 / 图形学背景的人都懂这层直觉。

**Normal 的核心三条**：
1. **MPM = 粒子（历史：$x,v,m,F,F_P$）+ 网格（这一步的解）**：P2G（质量 / 动量栅格化 + 网格力）→ 网格求解 → G2P（PIC/FLIP/APIC/MLS 回写 + 更新 $F$）；**网格无拓扑 ⇒ 断裂 / 大变形 / 自碰撞不重网格**。
2. **塑性在 $F$ 上**：$F=F_EF_P$，每步 SVD / 奇异值钳位把超出屈服的部分归进 $F_P$；**「$F$ 的误差累积成人工塑性」** —— 长于塑性、短于弹性。
3. **两笔账 + 一次耦合**：弹性精度打折（vs 网格 FEM）、传递耗散 / 噪声（PIC vs FLIP）；多求解器耦合时先问**界面冲量对不对得上**（冻力分裂 ±2 kg·m/s vs ADMM 0.003 kg·m/s）。

**Hard**：
- 半隐式质量对称系统的来源（式 9 的 $I\delta_{ij}+\beta\Delta t^2m_i^{-1}\partial^2\Phi/\partial x_i\partial x_j$）与 CR 为何 10–30 次就够；
- $\partial\Psi/\partial F_E$ 与 Hessian 的推导（fixed corotated + 奇异值钳位）；
- APIC 的仿射矩阵 $C_p$ 与 MLS-MPM 的权重推导；
- 帽盖塑性（cap plasticity）屈服面与返回映射；
- 为什么「粒子体积 $V^0_p=m_p/\rho^0_p$、$\rho^0_p=\sum_i m^0_iw^0_{ip}/h^3$」只在首步算一次就对。

## Learning Gap

1. **MPM Lite（Feng et al. 2026，TOG 45(4)，arXiv:2602.07853）原文未读**：Lu 2026 的填料求解器；「隐式 MPM Lite」与 MLS-MPM / 经典隐式 MPM 的差别、成本、适用范围 —— 本页只能从 Lu 2026 的转述知道它存在。**最大缺口。**
2. **Zheng 等 2026（无势垒增广拉格朗日接触，TOG 45(5)，arXiv:2512.12151）原文未读**：壳接触侧的关键；「无势垒」到底怎么把接触写成增广拉格朗日能量。
3. **APIC / MLS-MPM 原文未读**：库内只在别处被提名字；G2P 的现代变体及其耗散 / 守恒性质没有一手。
4. **Drucker–Prager / 非关联塑性**：沙的本构（Klár 2016）本库零篇；「为何沙不能直接用雪的模型」缺一手。
5. **弹性精度账没有国产实测**：Böttcher 2026 笔记里有「总变形 MPM」的角度，但**弹性回复 vs 网格 FEM 的定量对比**（误差、收敛阶）本库没有数。
6. **性能对照只有学术数字**：Stomakhin 2013 的 8 核 CPU 分钟级 vs Cirrus 2025 的 GPU 稀疏 tile —— **没有「同一场景、同一机器」的跨代对比**；游戏实时的边界（多少粒子能到 60 fps）没有一手。
7. **sag-free 的收敛性**：Hsu 2022 / Lu 2026 的正向–反向迭代都是启发式；不同纸样 / 材料下需要多少轮、会不会失败 —— 原文只有单例。

## Next Step

1. **等 / 搜 MPM Lite（arXiv:2602.07853）**：拿到 PDF 读它的隐式步与网格结构 —— 这是 [[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]] 里「每步 300 ms 中填料占 40%」的全部来源。
2. **读 [[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|Böttcher 2026]] 的「总变形」**：补上本页「弹性精度」这笔账的正面材料（库内已有笔记，未读）。
3. **可选 30 分钟实验**：Taichi 的 MLS-MPM 示例（或自写 2D 版本）感受 $\Delta t$、粒子数 / 格、FLIP 噪声 —— 把「4–10 粒子/格」与「CR 10–30 次」变成手感。
4. **与 [[Cloth Simulation]] 的接缝**：读 Lu 2026 的 §4（ADMM）原文（已入库）与 [[Contact Dynamics]] 的 ADMM 行，把「传位置」与「传力」的区别写进两页。
5. **待办**：若批次里出现「MPM + 布料」「MPM + 神经」相关的新论文，优先查。

## Notes

- **建页依据（2026-12-18）**：`grep -ril "material point method"`（Research 内）→ **1 个文件**（Böttcher 2026 笔记）；`grep -rlw "MPM"` → **24 个文件**，其中 4 个概念页（[[Budget Units]] / [[Cloth Simulation]] / [[Contact Dynamics]] / [[Sparse Volumetric Representation]]）都在用 MPM 这个词，**但 `ls Concepts/ | grep -i mpm` 为空** —— 机器一直在转，零件一直没有编号（与 [[Projective Normal Field]] / [[Maximal Coupling]] / [[Kernel Truncation]] 同型）。今天是经典篇 [[Stomakhin 2013 — A Material Point Method for Snow Simulation|Stomakhin 2013]] 入库 + 前沿篇 [[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]] 用 MPM Lite 的同一台机器 ⇒ 建页。
- **本页是第 98 个概念页**（12-15 第 95 [[Surface Reconstruction]]、12-16 第 96 [[Maximal Coupling]]、12-17 第 97 [[Projective Normal Field]]）。
- **命名**：主名取英文 `Material Point Method`；aliases 收「MPM / 物质点法 / 质点法 / MPM Lite」（MPM Lite 是 2026 的隐式变体名，同页承载）。**不叫「质点法」为主名** —— 中文文献里也有「质点法」指别的（如质点-弹簧），MPM 的通用译名是「物质点法」。
- **与 [[Cloth Simulation]] 的分工**：那一页讲「布这一个应用场怎么解」（本构 / 积分 / 接触三层）；本页讲「粒子 + 网格这台机器」—— 雪、沙、橡胶、纤维填料都是它的实例。
- **与 [[Contact Dynamics]] 的分工**：那一页讲「接触 / 摩擦 / 互补问题」；本页只讲 MPM 自己的碰撞（level set、粒子碰撞）与跨求解器界面（ADMM 的位置副本是 Lu 2026 的耦合器，**不是**接触求解器）。
- **口径提醒**：
  - Stomakhin 2013 的分钟级数字是 **8 核 Xeon X5550（2013）**，不是今天的 GPU 数字；不要把二者直接比。
  - 「MPM 不需要重网格」不等于「不需要网格」——**每步都要重建网格**（稀疏八叉树 / tile），这本身就是成本的大头。
  - Table 1 的星级是作者主观对比，不是基准测试。
- **库内的 MPM 时间线（可点）**：[[Stomakhin 2013 — A Material Point Method for Snow Simulation|2013 雪]] → [[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|2026 总变形]] → [[2026-12-18-Lu — Realistic Composite Fabrics|2026 复合面料]]。
