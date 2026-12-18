---
type: paper
title: "A Material Point Method for Snow Simulation"
authors: ["Alexey Stomakhin", "Craig Schroeder", "Lawrence Chai", "Joseph Teran", "Andrew Selle"]
year: 2013
published: 2013-07-01
venue: "ACM Transactions on Graphics 32(4), Article 102（SIGGRAPH 2013），12 页，DOI 10.1145/2461912.2461948"
url: "https://doi.org/10.1145/2461912.2461948"
doi: "10.1145/2461912.2461948"
code: ""
project_page: ""
category: ["mpm", "physics-simulation", "snow", "elastoplasticity", "material-point-method"]
importance: A
historical_importance: 5
game_relevance: 3
production_readiness: Research
user_level: Normal
status: unread
---

# Stomakhin — A Material Point Method for Snow Simulation (2013)

## TL;DR

**把「物质点法（MPM）」第一次带进图形学：粒子带变形梯度 $F$ 与质量、规则网格解隐式方程、散回粒子时用 PIC/FLIP 混合 —— 再加一个「压缩变硬、拉伸变弱」的弹塑性本构，雪就能自动压紧、粘住、断裂。**

- **为什么是 MPM**：雪需要的是**体积保持 + 刚度 + 塑性 + 断裂**四件事（Table 1）—— 网格 FEM 在**断裂 / 大变形**上要重网格，FLIP 没有刚度与历史。MPM 把**历史放在粒子 $F$ 里、把无拓扑约束的求解放在网格上** ⇒ **不用重网格就能断**。
- **半隐式 MPM**：显式要 $\Delta t\approx10^{-5}$；半隐式放到 $\Delta t\approx0.5\times10^{-3}$（**50 倍**）；线性系统是**质量对称**的，共轭残差 **10–30 次迭代、无预条件**，且「与网格分辨率、粒子数无关」。
- **雪的本构（固定共转弹性 + 奇异值截断）**：$\Psi(F_E,F_P)=\mu(F_P)\|F_E-R_E\|_F^2+\frac{\lambda(F_P)}{2}(J_E-1)^2$，$\mu,\lambda$ 随 $J_P$ **指数变硬**（压缩打包）；$F_E$ 的奇异值钳在 $[1-\theta_c,1+\theta_s]$ ⇒ **压缩变硬（$\theta_c=2.5\times10^{-2}$）、拉伸变弱（$\theta_s=7.5\times10^{-3}$）** ⇒ 粘住 / 断裂都是同一个本构里长出来的。
- **步骤**：粒子质量 / 动量栅格化 → 网格力 → 网格速度 → 碰撞 → **线性求解** → 更新 $F$ → **PIC/FLIP 混合**（$\alpha=0.95$，几乎纯 FLIP）→ 粒子碰撞 → 更新位置（Fig 7，10 步）。
- **数字**：4–10 粒子/格；滚雪球 **7.2×10⁶ 粒子**、35.7 min/帧（8 核 Xeon X5550）；雪犁 3.9×10⁶ 粒子 2.1 min/帧；行走角色 3.0×10⁶ 粒子 15.7 min/帧；SIGGRAPH 字 7.5×10⁵ 粒子 4.7 min/帧。
- **冷水**：参数手工调；**忽略空气 / 风吹雪**；渲染混叠；弹性精度不如网格 FEM（作者原话：MPM 的塑性不准确会**累积成人工塑性**，但「对雪是划算的取舍」）；每帧分钟级，**离线**。

![[Research/Files/Pictures/Stomakhin 2013 — 图1 滚下山坡的雪球.png]]
**读图**：从山坡上滚下的雪球 —— 一路**粘起**坡面上的雪（体积越来越大），同时外沿**断裂**出碎块。**同一个本构同时给出「粘住（压缩变硬）」与「碎（拉伸变弱）」。**（Fig. 1，Stomakhin et al. 2013）

## Problem

**一句话**：2013 年前图形学界**画得出雪**（积累、渲染），但**动不了雪**（动力学动画）—— 雪是「可压的」：既不像液体（不可压、无刚度）、也不像普通固体（会碎、会重排、会粘在一起）。有没有一种方法能同时处理**体积变化 + 刚度 + 塑性 + 断裂**？

**为什么现有做法不够**（§1 + Table 1）：

| 方法 | 体积保持 | 刚度 | 塑性 | 断裂 |
|---|---|---|---|---|
| Reeve particles（粒子） | — | — | — | — |
| 刚体 | ★★ | ★★ | — | ★ |
| 网格 FEM 固体 | ★ | ★★★ | ★★ | ★（要重网格） |
| 网格 FLIP 流体 | ★★★ | ★ | ★★ | ★★★ |
| SPH | ★ | ★ | ★ | ★★★ |
| **MPM（本文）** | ★★ | ★★ | ★★★ | ★★★ |

**核心观察**（原文 §3）：MPM 是 PIC/FLIP 向固体的推广 —— **粒子携带 $F$（历史）、网格只做一步求解**。网格无拓扑 ⇒ 断裂 / 粘住不需要重网格；**塑性是 MPM 的近乎理想特性**，因为「$F$ 的不准确会累积成人工塑性」（原文）：代价是**弹性精度不如网格 FEM**（$F$ 精度低）—— 作者说「对雪，这个取舍划算」。

## Historical Context

```text
1986  Brackbill & Ruppel   FLIP：粒子 + 网格的流体方法（本库外）
1995  Sulsky 等            MPM 原始论文：把 PIC/FLIP 推广到固体（本库外）
2005  Zhu & Bridson        不可压 FLIP 做沙（本库外）
2007  Bargteil 等          FEM 大粘塑性流动（本库外）
2009  McAdams 等           不可压 FLIP 做头发（本库外）
2012  Stomakhin 等         energetically consistent invertible elasticity / fixed corotated（本库 [[Corotated Elasticity]]）
2013  ★ Stomakhin 等（本文）半隐式 MPM + 弹塑性雪本构 → 图形学里的 MPM 起点
        · 粒子带 F + 网格半隐式 + PIC/FLIP 0.95 + 奇异值截断本构
        · 4–10 粒子/格；Δt 从 1e-5 放到 5e-4；10–30 次 CR 无预条件
2014  Stomakhin 等         Augmented MPM（相变 / 多材料）（库外）
2015  Jiang 等             APIC（仿射粒子）（库外）
2016  Klár 等              Drucker–Prager 沙（库外）；SIGGRAPH MPM 课程（库外）
2018  Hu 等                MLS-MPM（库外）
2025  Wang 等              Cirrus（稀疏八叉树 tile GPU MPM）（库外）
2026  Feng 等              MPM Lite（库外）
2026  ★ Lu 等（今日前沿）   composite fabrics：MPM Lite 填料 + 壳 + consensus ADMM
2026  Böttcher 等          Total Deformation-based MPM（本库）
```

**这条线的位置**：2013 年这篇是**图形学 MPM 的祖宗页** —— 自它之后，雪、沙、橡胶、泡沫、布料、相变、多材料都从这一个「粒子 + 网格」骨架分出去（雪花从 4–10 粒子/格长到 2026 年复合面料的几十万粒子）。

## Previous Work

- **PIC / FLIP**（Brackbill & Ruppel 1986；Zhu & Bridson 2005 不可压 FLIP 沙）：粒子 + 网格的**流体**方法 —— MPM 是它们向**固体**的推广（粒子带 $F$）。
- **Sulsky 等 1995**：MPM 原始论文（连续体力学社区）—— 本文的算法骨架（质量 / 动量栅格化、网格求解、散回粒子）直接来自它，**新增的是**：图形学的**半隐式**求解 + **雪的本构** + **碰撞 / 摩擦 / 渲染**闭环。
- **网格 FEM 固体弹性**（Bargteil 2007 等）：刚度好，但**极端变形要重网格**、**断裂难**。
- **fixed corotated 弹性**（Stomakhin et al. 2012，[[Corotated Elasticity]]）：本文 $W(F_E)=\mu\|F_E-R_E\|_F^2+\frac\lambda2(J_E-1)^2$ 的弹性部分 —— **去掉旋转**才能在压缩 / 拉伸两个方向各给一个干净的「软硬」控制。
- **Steffen 等 2009**：三次 B-样条（dyadic product cubic B-splines）作为 MPM 的插值核（让网格–粒子传递更平滑）—— 本文采用。

## Core Idea

### 一、粒子 + 网格：历史在粒子，求解在网格

- **粒子**带：位置 $x_p$、速度 $v_p$、质量 $m_p$、变形梯度 $F_p$（以及体积 $V^0_p$）。
- **网格**：规则欧拉网格；每步只在**有粒子插值半径重叠**的节点上算（成本 ∝ 粒子数）。
- **每步 10 步**（Fig 7）：① 质量 / 动量栅格化（归一化权重）→ ② 粒子体积 / 密度（**仅首步**：$V^0_p=m_p/\rho^0_p$，$\rho^0_p=\sum_i m^0_i w^0_{ip}/h^3$）→ ③ 网格力（式 6）→ ④ 网格速度 $v^\star$（式 10）→ ⑤ 网格碰撞 → ⑥ **半隐式线性求解**（式 9）→ ⑦ 更新 $F_p^{n+1}=(I+\Delta t\nabla v^{n+1}_p)F^n_p$ → ⑧ **PIC/FLIP 混合** $v^{n+1}_p=(1-\alpha)v_{PIC}+\alpha v_{FLIP}$（$\alpha=0.95$）→ ⑨ 粒子碰撞 → ⑩ 更新位置。

![[Research/Files/Pictures/Stomakhin 2013 — 图7 MPM一帧流程总览.png]]
**读图**：一帧的 10 个方框 —— 从粒子到网格（步骤 1–2）、网格上求力与速度（3–6）、回写粒子（7–10）。**关键的两处「来回」**：质量 / 动量 P2G（粒子 → 网格）与速度 G2P（网格 → 粒子，PIC/FLIP 混合）。**第 6 步（线性求解）就是这篇论文把 MPM 变成可动画方法的地方。**（Fig. 7，Stomakhin et al. 2013）

### 二、半隐式：把 $\Delta t$ 从 $10^{-5}$ 放到 $5\times10^{-4}$

网格速度的更新（式 9）：

$$\left(I\delta_{ij}+\beta\Delta t^2 m_i^{-1}\frac{\partial^2\Phi^n}{\partial\hat x_i\partial\hat x_j}\right)v^{n+1}_j=v^\star_i,$$

$\beta=0$ 显式、$1/2$ 梯形、$1$ 后向 Euler（本文用 $\beta=1$ 类半隐式）。左边是**质量对称**的矩阵；用**共轭残差法**（conjugate residual）解，**无预条件，10–30 次迭代**，作者报告「与网格分辨率、粒子数无关」。

- **力与 Hessian**（式 5–8）：$f_i=-\sum_p V^0_p\frac{\partial\Psi}{\partial F_E}(F_E^n)^{\mathsf T}\nabla w_{ip}$，Hessian 同理。
- **对照**：显式稳定要 $\Delta t\simeq10^{-5}$；半隐式 $\Delta t\simeq0.5\times10^{-3}$ 对所有示例都够 ⇒ **50×** 的步长差。
- **插值核**：三次 B-样条（dyadic product），**不是**双线性 —— 让 P2G / G2P 的力更平滑（减少网格穿越伪影）。

### 三、雪的本构：一张能量里长出「粘住」与「断裂」

$$\Psi(F_E,F_P)=\mu(F_P)\|F_E-R_E\|_F^2+\frac{\lambda(F_P)}{2}(J_E-1)^2,\qquad \mu(F_P)=\mu_0e^{\xi(1-J_P)},\quad \lambda(F_P)=\lambda_0e^{\xi(1-J_P)},$$

$F=F_EF_P$（弹性 × 塑性乘法分解），$R_E$ 是 $F_E$ 极分解的旋转。**压缩收紧**（$J_P<1$ ⇒ $\mu,\lambda$ 指数增大 ⇒ 越压越硬 ⇒ 雪球越滚越结实）；**$F_E$ 的奇异值钳在 $[1-\theta_c,1+\theta_s]$** ⇒ **压缩方向变硬（$\theta_c=2.5\times10^{-2}$）、拉伸方向变弱（$\theta_s=7.5\times10^{-3}$）** ⇒ 拉伸到极限就「断」——**粘住（压紧）与断裂（拉伸削弱）是同一对本构参数的两面**。

**塑性更新**（式 11–12）：每次更新 $F$ 后做 SVD $F^{n+1}=U\Sigma V^{\mathsf T}$，把 $\Sigma$ 的奇异值钳到 $[1-\theta_c,1+\theta_s]$ 得 $F_E^{n+1}$，再 $F_P^{n+1}=V\Sigma^{-1}U^{\mathsf T}F^{n+1}$。**没有独立的「断裂判据」**：断裂是奇异值钳位后应力下降的自然结果。

**参数**（Table 2）：$\theta_c=2.5\times10^{-2}$、$\theta_s=7.5\times10^{-3}$、$\xi=10$、$\rho_0=4.0\times10^2$ kg/m³、$E_0=1.4\times10^5$ Pa、$\nu=0.2$。**空间可变参数**：雪球外层更硬更重（按噪声变化）⇒ 碎块更「块状」；行走角色的表层更硬更脆（模拟夜间降温）。

![[Research/Files/Pictures/Stomakhin 2013 — 图8 雪块落在楔上 参数对比.png]]
**读图**：同一块雪落在楔形障碍上的 6 个参数面板 —— 改变 $E_0$（刚度）、$\theta_c$（压缩）、$\theta_s$（拉伸）、$\xi$（指数硬化）看形态差：**$\theta_s$ 小 ⇒ 更容易碎、$\theta_c$ 小 ⇒ 更易压紧粘住、$\xi$ 大 ⇒ 压缩后更硬**。这是「本构参数 = 美术旋钮」的直接证据（Table 2 的那组数是手调的）。（Fig. 8，Stomakhin et al. 2013）

### 四、碰撞与摩擦：粘滑二选一

- **碰撞体**：level set（可变形碰撞体按关键帧插值 level set）。
- **两遍处理**：网格速度后一遍、粒子速度后一遍（§8）。
- **粘 / 滑**：库仑摩擦；在竖直 / 悬垂面上用**粘性**（sticky）条件 $\|v_t\|\le-\mu v_n\Rightarrow v'_{rel}=0$ —— 让雪能「挂在」物体表面（否则雪球会滑下来）。**这也是「雪为什么能粘在墙上」的另一半原因**（另一半是本构的压缩硬化）。

![[Research/Files/Pictures/Stomakhin 2013 — 图2 粘与不粘的雪球撞墙.png]]
**读图**：雪球以一定速度撞墙 —— **上排粘（sticky）**，撞上后摊开并挂在墙上；**下排不粘**，弹开 / 滑落。**同一份本构、同一份碰撞，只差粘性条件。**（Fig. 2，Stomakhin et al. 2013）

## Technical Approach

### 算法全流程（§4–§10）

- **初始化**：随机向体积里撒粒子（4–10 粒子/格），给定相同初始参数；不必重撒（no reseeding）。
- **每步**：见上「10 步」（Fig 7）；**网格只算有粒子的节点**，成本 ∝ 粒子数。
- **力**：$f_i=-\sum_pV^0_p\frac{\partial\Psi}{\partial F_E}(F_E^n)^{\mathsf T}\nabla w_{ip}$；Hessian 用于半隐式左边。
- **更新 $F$**：$F^{n+1}_p=(I+\Delta t\nabla v^{n+1}_p)F^n_p$（网格速度梯度插值到粒子）。
- **速度回写**：$v^{n+1}_p=(1-\alpha)v_{PIC}+\alpha v_{FLIP}$，$\alpha=0.95$（几乎纯 FLIP —— 保留粒子速度的「历史」，避免 PIC 的过度耗散）。
- **体积**：$V^0_p=m_p/\rho^0_p$，$\rho^0_p=\sum_i m^0_iw^0_{ip}/h^3$（首步算一次）。

### 结果与成本（Table 3，8 核 Xeon X5550 2.67 GHz）

| 场景 | 粒子数 | 网格分辨率 | 时间/帧 |
|---|---|---|---|
| Rolling snowball（Fig 1） | 7.2×10⁶ | 200×240×470 | **35.7 min** |
| Snowplow（Fig 10） | 3.9×10⁶ | 150×50×300 | 2.1 min |
| Character digging（Fig 11） | 3.1×10⁶ | 280×110×340 | 25.8 min |
| Walking character（Fig 9） | 3.0×10⁶ | 370×120×300 | 15.7 min |
| Castle destruction（Fig 6） | 1.6×10⁶ | 360×160×560 | 6.0 min |
| SIGGRAPH（Fig 5） | 7.5×10⁵ | 780×120×220 | 4.7 min |
| Double smash（Fig 3） | 6.0×10⁵ | 800×300×800 | 13.3 min |
| The end（Fig 12） | 5.8×10⁵ | 700×120×210 | 3.8 min |
| Snowball drop | 3.0×10⁵ | — | ~5.2 min |

**成本结构**：**时间 ∝ 粒子数（≈ 占用网格节点数）**；半隐式线性求解 10–30 次 CR 迭代是每帧的主要开销之一，但**无预条件、迭代数与规模无关**；网格操作只在有粒子的节点做。

![[Research/Files/Pictures/Stomakhin 2013 — 图5 MPM天然产生断裂.png]]
**读图**：SIGGRAPH 字母形状的雪块被破坏 —— **断口不规则的碎块直接从 MPM 里「掉出来」**，没有任何显式的断裂建模 / 网格切割。**原因**：MPM 的网格不携带拓扑，$F$ 的奇异值钳位让拉长处应力下降。这是「无网格历史 + 网格求解」的结构性收益。（Fig. 5，Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图9 角色踩过雪地.png]]
**读图**：行走角色踩过雪地（4 帧）：脚压出**实心坑**，周围雪被**压紧 / 隆起**，但不会「像水一样流平」。**因为本构里压缩变硬（$\mu,\lambda$ 随 $J_P$ 指数上升）** —— 这是雪与沙 / 液体的直观差别。（Fig. 9，Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图10 铲雪车.png]]
**读图**：铲雪车推雪（2 帧）—— 雪被推成**翻滚的堆**（tumbling），不是流体的摊平。**实现细节**：用了**平移网格**（translating grid）来省计算。（Fig. 10，Stomakhin et al. 2013）

## Key Contribution

1. **半隐式 MPM 首次进入图形学**：粒子带 $F$ + 规则网格 + 质量对称线性系统 + 共轭残差（无预条件 10–30 次）⇒ $\Delta t$ 从 $10^{-5}$ 提到 $5\times10^{-4}$；**无需重网格即可处理断裂与粘住**。
2. **图形学第一个雪的本构**：fixed corotated 弹性 + $\mu,\lambda$ 随 $J_P$ 指数硬化 + $F_E$ 奇异值钳位（压缩变硬 $\theta_c$、拉伸变弱 $\theta_s$）—— **「雪的四件事」从一张能量里出来**（Table 1：MPM 是唯一塑性 / 断裂都给 ★★★ 的方法）。
3. **PIC/FLIP 混合（$\alpha=0.95$）** + 三次 B-样条核 + 粘 / 滑库仑摩擦 + 可变形碰撞体的 level set 关键帧 —— 把 MPM 变成**能拍片的完整管线**。
4. **一套能复现的数字**：4–10 粒子/格、Table 2 参数、Table 3 场景规模与时间 —— 后来所有 MPM 论文的对照基线。
5. **一句方法论**（原文 §3）：**「MPM 不准确的地方会累积成人工塑性」**—— 这既是它做塑性的优点（几乎不用额外建模），也是它做弹性 / 精确仿真的缺点。

## Why It Works

**一句话：雪需要的四件事（体积 / 刚度 / 塑性 / 断裂）里，MPM 用「粒子存历史 + 网格存解」的结构把最难的两件（塑性 / 断裂）几乎免费地拿到，代价只是弹性精度打折 —— 而对雪这是划算的。**

- **为什么断裂免费**：网格不携带拓扑 ⇒ 没有「网格剪开」这一步；拉伸处 $F_E$ 奇异值被钳、应力下降 ⇒ 自然裂开。
- **为什么粘住免费**：压缩 $J_P<1$ ⇒ $\mu,\lambda$ 指数变大 ⇒ 越压越硬 ⇒ 原来分离的碎块被压到一起后「焊住」。
- **为什么半隐式可行**：网格上的方程来自 $F$ 的能量线性化，质量对称 ⇒ 共轭残差即可；网格节点有限、网格光滑 ⇒ 迭代数与规模无关（10–30）。
- **为什么用 FLIP 而非 PIC**：PIC 每步把粒子速度重置为网格插值 ⇒ 耗散太快；FLIP 保留粒子速度差 ⇒ 雪有「记忆」；$\alpha=0.95$ 几乎全 FLIP。
- **为什么雪不像流体**：体积虽然是可变的（压缩），但「压缩越硬」—— 这与不可压流体（体积恒定）与沙（塑性流动）都不同。

## Limitations

**作者自陈（§11）**：

1. **参数手工调**（Table 2 是「我们发现有用」的一组，无标定流程）；空间可变参数（雪球外层、角色表层）也靠手工。
2. **忽略空气 / 风吹雪**（飞雪、暴风雪不在模型内）。
3. **渲染混叠**（粒子栅格化回网格后渲染有 aliasing）。
4. **弹性精度不如网格 FEM**（$F$ 精度低；原作者：MPM 的塑性不准确会累积成**人工塑性**）。

**我读出来的冷水**：

5. **每帧分钟级**（35.7 min / 3.9×10⁶ 粒子 2.1 min）⇒ 纯离线，**没有实时可能**（原文也没主张实时）。
6. **没有真断裂的「表面」**：断裂由粒子分离产生，界面是粒子级的，没有明确裂缝拓扑 / 表面追踪。
7. **粘性摩擦是「粘 / 不粘」的一刀切**（sticky 条件），不是速度相关的粘滑连续过渡。
8. **没有定量验证**（无与实测雪的力学曲线对比；以视觉为准）。

## Game Development Relevance

**这是「雪 / 沙 / 可压颗粒」这一类游戏材质的方法祖宗 —— 但不实时，游戏里要的是它的「思想」而不是它的成本。**

- **游戏里实际怎么办**：雪地变形常用**高度场 + 顶点形变 / 位移贴图**（如《Horizon》《RDR2》一类）；飘雪 / 飞雪用粒子与着色器；**没有实时跑 MPM 的主流游戏**。本篇说明「真实的雪是什么力学」，给出离线参考 / 过场 / 影视的量级（每帧分钟级）。
- **可搬走的三条判断**：
  - **「压缩变硬、拉伸变弱」** 是雪区别于沙 / 水的核心 ⇒ 若用 GPU 粒子 / 高度场做一个廉价的「雪压紧」模型，这两个方向的不对称是首先要保留的；
  - **粘 vs 滑** 的二选一（竖直 / 悬垂面用 sticky）可以极简地搬到实时「雪挂墙 / 雪粘树」；
  - **「无网格历史 ⇒ 断裂免费」**：游戏里的可破坏雪堆 / 雪崩若用粒子 + 格子，可以借 MPM 的 P2G/G2P 结构（GPU 上 MLS-MPM 类已可近实时，虽然本篇不是实时）。
- **数字对照**：$\Delta t$ 从 $10^{-5}$（显式）→ $5\times10^{-4}$（半隐式）= 50×；游戏引擎固定步长 1/60 s $\approx 1.6\times10^{-2}$ s 比本文还大 30 倍 —— **不要指望直接照搬时间步**。
- **对 Shader 侧**：雪的视觉（次表面散射、颗粒感、Henyey-Greenstein $g=0.5$、$\sigma_t=724$ m⁻¹、albedo $[0.9,0.95,1.0]$）在原文 §10 有完整渲染设定，这部分比模拟更容易借。

## Unreal Engine Relevance

**无直接映射（引擎里没有 MPM 求解器）。**

- **可借的**：① 「压缩变硬 / 拉伸变弱」的不对称 —— 可在 Niagara 或用着色器驱动的雪地顶点位移里手工实现「踩实 / 堆高」；② 粘滑二选一 —— Niagara 的碰撞模块加一个「粘附 / 滑动」状态切换；③ 渲染参数（HG $g=0.5$、albedo、$\sigma_t$）可作 UE 里雪材质的参考。
- **不能借的**：半隐式 MPM 的线性求解、$F$ 奇异值钳位、level set 碰撞 —— 成本是分钟级 / 帧，单机离线（Python 年代的原型，不是 GPU）。
- **概念接口**：UE 的 **Chaos Physics** 没有 MPM；若要 MPM 效果，只能走**离线烘焙（Houdini / 自研）→ 顶点动画 / 点缓存** → UE Sequencer / Niagara 数据接口。

## Technology Evolution

```text
1986  PIC / FLIP（Brackbill & Ruppel） — 粒子 + 网格的流体方法
1995  Sulsky 等 — MPM：PIC/FLIP 推广到固体（连续体力学）
2012  Stomakhin 等 — fixed corotated / energetically consistent 弹性
2013  ★ Stomakhin 等（本文） — 半隐式 MPM + 弹塑性雪本构 → 图形学 MPM 起点
        · 粒子带 F + 网格 CR 10–30 次（无预条件）
        · 压缩变硬 / 拉伸变弱 = 粘住 / 断裂；PIC/FLIP α=0.95；4–10 粒子/格
        · 7.2M 粒子滚雪球 35.7 min/帧（8 核 Xeon）
2014  Augmented MPM（相变 / 多材料）
2015  APIC（Jiang 等）→ 2018 MLS-MPM（Hu 等）→ GPU / 稀疏网格（Cirrus 2025）
2016  Drucker–Prager 沙（Klár 等）—— 非关联塑性进 MPM
2026  MPM Lite / 弹塑性 / 复合面料耦合（Lu 2026：真布料壳 + MPM 填料，consensus ADMM）
2026  Böttcher 等：Total Deformation-based MPM（问「完美弹性为什么不准」）
```

**这条线没变的一句**：**「历史放在粒子里，求解放在网格里」** —— 2013 用它换来了免费的塑性 / 断裂；之后的十年都在补它的两笔账：**弹性精度**（$F$ 的准确更新、MLS / APIC、总变形）与**每步成本**（隐式、稀疏网格、GPU）。

## Relationships

### Based On

- **Sulsky 等 1995（MPM 原始论文）** —— 算法骨架（粒子 + 网格、P2G / G2P）；本文把它带进图形学并加半隐式。
- **[[Corotated Elasticity]] / Stomakhin 等 2012（fixed corotated）** —— 本构的弹性部分：$W(F_E)=\mu\|F_E-R_E\|_F^2+\frac\lambda2(J_E-1)^2$；这个能量在 2013 里被加了**指数硬化的 $\mu(F_P),\lambda(F_P)$** 与**奇异值钳位**。
- **Brackbill & Ruppel 1986（PIC / FLIP）** —— 速度回写用 PIC/FLIP 混合（$\alpha=0.95$）。
- **Steffen 等 2009** —— 三次 B-样条核。

### Extends

- **MPM（Sulsky 1995）** —— 从**准静态 / 连续体**走进**图形学的动画**：加了半隐式求解、弹塑性雪本构、碰撞 / 粘滑摩擦、渲染。
- **[[Cloth Simulation]] / 布料** —— 2013 年它做的是「雪」，但同一套粒子 + 网格 + $F$ 的结构 2026 年被 [[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]] 用来做**复合面料的填料**（MPM Lite）并与布壳 ADMM 耦合 —— **今天经典与前沿在同一个 [[Material Point Method]] 概念上会师**。

### Contrasts

- **网格 FEM（Bargteil 2007 等）**：刚度 / 弹性更准，但断裂 / 大变形要重网格；本文用**弹性精度**换**塑性 / 断裂免费**。
- **FLIP 流体（Zhu & Bridson 2005 等）**：体积保持更好，但没有**刚度**与**历史（$F$）**；MPM 多了 $F$ 才能做雪。

### Related

- **[[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|Böttcher 2026]]** —— 库内 MPM 另一篇（2026）：追问「完美弹性体在 MPM 里为何不准」——**正是本文 §3 那句「$F$ 精度低 ⇒ 弹性精度打折」的十年后续**。
- **[[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]]** —— 今日前沿：MPM Lite 做填料、隐式壳 + 增广拉格朗日接触、consensus ADMM 耦合。
- **[[2026-10-07-Simulation Methods for Multiphysics Phenomena in Visual Computing|多物理综述 2026]]** —— 给 MPM 在「多物理」里的位置。
- **[[Position Based Dynamics]] / [[Substepping]]** —— 实时侧的另一条路：PBD 靠约束投影 + 子步；MPM 靠粒子历史 + 隐式网格。

### Followed By

- **2014 Augmented MPM**（Stomakhin 等：多材料 / 相变）；
- **2015 APIC**（Jiang 等：仿射粒子改善耗散）→ **2018 MLS-MPM**（Hu 等）→ **2025 Cirrus**（GPU 稀疏网格）；
- **2016 Drucker–Prager 沙**（Klár 等）；**2018 MPM 薄壳**（Guo 等）；**2019 Silly Rubber**（Fang 等）；**2020 IQ-MPM**（Fang 等）；**2022 BFEMP**（Li 等：FE–MPM 强耦合）；
- **2026 [[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]]**（MPM Lite + 壳 ADMM）、**Böttcher 2026**（总变形 MPM）。

## Personal Knowledge State

`Normal`。

**Easy 入口**：「雪可以压紧、会碎、会粘在一起」「粒子 + 网格比纯网格更自由」—— 玩过物理引擎 / 看过 GDC 的人都懂。

**Normal 的核心三条**：
1. **MPM = 粒子带历史（$F$）+ 网格解方程**：P2G（质量 / 动量栅格化）→ 网格力 / 碰撞 / 半隐式求解 → G2P（PIC/FLIP）。**网格无拓扑 ⇒ 断裂、粘住、大变形都不需要重网格。**
2. **雪的本构 = fixed corotated + 指数硬化 + 奇异值钳位**：$\mu,\lambda\propto e^{\xi(1-J_P)}$（压缩变硬）+ $F_E$ 奇异值钳在 $[1-\theta_c,1+\theta_s]$（压缩变硬 $\theta_c$、拉伸变弱 $\theta_s$）⇒ **粘住与断裂是同一对参数的两面**。
3. **代价口径**：$\Delta t$ 从 $10^{-5}$ 到 $5\times10^{-4}$（半隐式）；每帧分钟级（7.2M 粒子 35.7 min）；**弹性精度不如网格 FEM**（$F$ 误差累积为人工塑性）。

**Hard**：
- 式 9 的线性系统为什么是**质量对称**的、以及 CR 为什么 10–30 次就够（本页只转述，未推导）；
- $\partial\Psi/\partial F_E$ 与 Hessian 的推导（固定共转 + 奇异值钳位的链式法则）；
- 为什么 FLIP 能保「记忆」而 PIC 不能（$\alpha=0.95$ 的物理含义）；
- **奇异值钳位与塑性分解**（$F_E=U\Sigma V^\top$ 钳位后 $F_P=V\Sigma^{-1}U^\top F$）的每一步手算；
- 三次 B-样条核为什么比双线性好（稳定性 / 平滑）。

## Learning Value

- **对做物理 / 特效的**：**「把历史放在粒子里」是处理大变形与断裂最省事的工程结构** —— 网格无拓扑，就不必「切网格」。这条直觉可以直接搬到任何粒子–网格混合方法（布料、沙、流体、破坏）。
- **对读论文 / 做评估的**：Table 1 的「四属性 × 方法」是**选型表**的范本；「MPM 的误差累积成人工塑性」是一句**反直觉的判断** —— 一个方法的缺点恰好是它做另一件事的机制。
- **对游戏工程**：**别硬搬时间步**（本文 5e-4，游戏 1.6e-2）；能搬的是**「压缩 / 拉伸不对称」与「粘 / 滑二选一」** 这两条极简规则。

## Visualization

![[Research/Files/Pictures/Stomakhin 2013 — 图1 滚下山坡的雪球.png]]
**读图**：雪球滚下山坡 —— 一路粘雪变大 + 外沿碎块（Fig. 1）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图2 粘与不粘的雪球撞墙.png]]
**读图**：撞墙 —— 上排 sticky 挂住、下排不粘弹开（Fig. 2）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图5 MPM天然产生断裂.png]]
**读图**：SIGGRAPH 字碎裂 —— 无显式断裂建模，断口由奇异值钳位自然产生（Fig. 5）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图7 MPM一帧流程总览.png]]
**读图**：10 步一帧：P2G → 网格力 / 速度 / 碰撞 / 线性求解 → 更新 $F$ → PIC/FLIP 回写 → 粒子碰撞 → 位置（Fig. 7）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图8 雪块落在楔上 参数对比.png]]
**读图**：同一雪块 6 组参数（$E_0,\theta_c,\theta_s,\xi$）的形态对照（Fig. 8）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图9 角色踩过雪地.png]]
**读图**：角色踩雪 4 帧 —— 压实成坑、周围隆起、不会流平（Fig. 9）。（Stomakhin et al. 2013）

![[Research/Files/Pictures/Stomakhin 2013 — 图10 铲雪车.png]]
**读图**：铲雪车推雪 2 帧 —— 翻滚成堆（translating grid 实现）（Fig. 10）。（Stomakhin et al. 2013）

## Notes

- **入库日期 2026-12-18**。ACM TOG **32(4), Article 102, July 2013**，12 页（PDF 10 页含 ACM Reference Format 首页），DOI `10.1145/2461912.2461948`；PDF 来源 `https://math.ucdavis.edu/~jteran/papers/SSCTS13.pdf`（200 OK，22,287,208 B）—— 官方 ACM / Disney 链接 404，Teran 主页可用。
- **作者与单位**：Alexey Stomakhin（UCLA + Disney Animation）、Craig Schroeder（UCLA）、Lawrence Chai（Disney）、Joseph Teran（UCLA + Disney）、Andrew Selle（Disney）—— **UCLA 应用数学 + 迪士尼动画**的组合（与 2012 的 fixed corotated 同一批人）。
- **在库内的位置**：此前 Stomakhin 2013 只作为「本库外」被 [[2026-10-30-Böttcher — Total Deformation-based MPM for Perfectly Elastic Solids|Böttcher 2026]] 的时间线（「MPM 引爆图形学」）与 [[Corotated Elasticity]]（Stomakhin 2012）引用；**今天正式入库**，并新建 [[Material Point Method]]（第 98 个概念）承载这台机器。
- **与 2012 那篇的区别**：2012 是 **fixed corotated / energetically consistent**（解决反相折叠、能量单调，见 [[Corotated Elasticity]]）；2013 是 **MPM + 弹塑性雪** —— 弹性部分沿用 2012，**新增的是指数硬化的 $\mu(F_P),\lambda(F_P)$、奇异值钳位、塑性分解、半隐式求解与碰撞 / 渲染**。
- **口径提醒**：Table 1 的星级是作者主观对比（MPM 的体积保持 ★★、刚度 ★★、塑性 ★★★、断裂 ★★★）；Table 3 的时间是 **8 核 Xeon X5550 2.67 GHz**（2013 年机器），**不要与今天的 GPU 数字直接比**（GPU MPM 现在是实时级，但那是十年后的工作）。
- **与今日前沿的连线**：[[2026-12-18-Lu — Realistic Composite Fabrics|Lu 2026]] 的填料用 **MPM Lite** —— 同一台 MPM 机器，从 2013 的「雪」走到 2026 年的「羽绒被填料」；两篇相隔 13 年，**MPM 的「粒子带 $F$ + 网格求解」这条骨架没变**，变的是「与别的求解器怎么耦合」（ADMM）与「每帧预算」（从 35.7 min/帧 到 0.3–4 s/步）。
- **术语**：**MPM** = Material Point Method（物质点法）；**P2G / G2P** = particle-to-grid / grid-to-particle；**PIC / FLIP** = Particle-in-Cell / Fluid-Implicit-Particle；**APIC** = Affine Particle-in-Cell；**MLS-MPM** = Moving Least Squares MPM。
