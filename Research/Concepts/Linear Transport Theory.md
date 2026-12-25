---
type: concept
user_level: Normal
aliases: [Linear Transport Theory, Transport Theory, 线性输运理论, 输运理论, 线性玻尔兹曼方程]
prerequisites: ["[[Rendering Equation]]", "[[Participating Media]]"]
first_introduced: "1940s–1960s（中子输运与天体物理辐射传输；图形学侧 1986 起借用）"
---

# Linear Transport Theory

## Definition

**描述"中性粒子或能量在介质中如何输运"的数学理论**——它的中心方程是**线性 Boltzmann（输运）方程**：粒子与背景介质相互作用、但**粒子之间不相互作用**（线性），相互作用只有"吸收 / 散射 / 逃逸"三类随机事件。

一句话原文（本书引自 Pomraning 2002）：**"这个方程代数上复杂，但物理内容极简单——它只是相空间中粒子守恒的数学表述。"**

在图形学语境下，它是**一整套问题的公共母语**：

```text
表面上的微面多次散射  ┐
体积里的多次散射      ├─ 都是同一个方程在不同边界/几何/核下的"模型问题"
次表面散射 / 毛发     │
云 / 烟 / 雾          ┘
```

## Core Principle

**为什么一个方程能同时管这么多东西**：因为建模的对象不是"光"，而是"**随机游走**"。

- **基本量**：截面（吸收 / 散射）、自由程分布、相位函数（散射核）、源项、边界条件；
- **"模型问题"（model problems）**：简单到值得解、又足够代表一整族的场景——**点源 Green 函数、半空间 / 平板（slab）反照率问题（albedo problem）、searchlight、球几何**；
- **两类解法传统**：
  - **确定性**：Fredholm / Wiener-Hopf 积分方程、Chandrasekhar 伪问题与 H 函数、Case 奇异本征函数、各类扩散近似；
  - **统计（Monte Carlo）**：直接模拟随机游走——**"确定性解与 MC 互相验证"是这套理论最可靠的自我审查方式**；
- **一个反复出现的手法**：**把一个表面问题重写成体积问题**——粗糙表面的多次散射 = 半空间里的随机游走（带非标准截面）；毛发 / 纤维 = 细长散射体；这说明**"表面"与"体积"只是同一方程的两种边界**。

### 同一个随机游走在三个域里：输运 / 椭圆 PDE / 相空间退化抛物（2026-10-30 补，2026-12-08 加第三列）

本理论的正统对象是**输运方程**（双曲型：粒子沿直线走、在碰撞点散射）。但图形学里另有一整族问题用的是**同一个随机游走语法**，只是方程换了：

| | 输运（本页正文） | 椭圆 PDE（Laplace / Poisson） | 相空间退化抛物（动理学扩散，2026） |
|---|---|---|---|
| 方程 | 线性 Boltzmann（双曲） | $\Delta u=0$ 或 $\Delta u=f$（椭圆） | $(\partial_t+v\cdot\nabla_x+\kappa\Delta_v-\sigma)u=-f$（相空间抛物，自变量含 $t,x,v$ 三组） |
| 游走是什么 | 光线/粒子，**沿直线走**，在表面散射 | **布朗运动**，方向连续随机 | **位置按速度漂移、速度自己做布朗**——两列的动力学各占一半 |
| 一步怎么走 | 按相位函数/BSDF 采方向，追到下一个交点 | **跳到最大内切球的球面上一点** | **跳到相空间时间椭球的表面一点**（$\chi^2_{n+2}$ 时钟，$\Theta_T(t)=4d\log(T/t)$） |
| 终止事件 | 打到光源 / 逃出域 | **碰到边界**（首出时 $\tau$） | 走到终端时刻 $T$ / 撞上镜面、非弹或麦克斯韦散射边界 |
| 终止时的贡献 | 光源发射的辐射亮度 | 边界值 $g(X_\tau)$ | 终端条件 $f$（或散射边界反射回来的源） |
| 解的形式 | 路径积分（Neumann 级数） | $u(x)=\mathbb E[g(X_\tau)]$ | $u(x,0,v)=\mathbb E[\cdot]$，路径上带 $e^{-\sigma\tau}$ 的衰减权重 |
| 图形学入口 | [[Kajiya — The Rendering Equation (1986)]] | [[Walk on Spheres]]（Muller 1956 → Sawhney & Crane 2020） | [[2026-12-08-Liao — Beyond Spheres and Stars Unified Gaussian Level-Set Walks for Higher-Order Kinetic Diffusion\|WoGLS]]（Liao & Li 2026） |

**第三列读法（2026-12-08 补）**：第三列不是"又一个方程"，而是**前两列在同一个自变量空间里的合并**——位置按速度漂移（像输运的直线走），速度自己扩散（像椭圆的布朗）。采样器也随之变成"相空间里的椭球等值面"：球不再是几何对象，而是**核的等值面**。它能成立的前提是 [[Kernel Truncation]]——截断项必须落在伴随算子的零空间里，否则每走一步都攒一点偏差。

**三类方程、同一套语法**：方程、游走、一步、终止、贡献——这五个槽位在三个域里各有具体形式，但**槽位的排布完全一致**。这就是"看到一侧的成熟工具，先去另一侧找它的对应物"能成立的原因。

**两件事必须分清**（这是本页最早会遇到的混淆）：

- **"表面 vs 体积"** 是**同一个方程（输运）的两种边界**——本页已论证过（粗糙表面多次散射 = 半空间随机游走）；
- **"输运 vs 椭圆 PDE"** 是**两个不同的方程**——它们的随机表示长得像，但游走的动力学不同（直线 vs 布朗），边界条件的类型也不同（反射/吸收 vs Dirichlet/Neumann）。

**为什么这条区分值得写进本页**：因为两边的**方法论是通用的**——"模型问题 + 解析基准 + MC 交叉验证"这套传统，在 PDE 侧同样成立（[[Walk on Spheres]] 的正确性检验就是拿解析解对照）。**看到一侧的成熟工具，先去另一侧找它的对应物**，这是本页最实用的一条迁移规则。

### Schur 补 = 次随机矩阵：输运方程与椭圆 PDE 的代数接缝（2026-11-01 补）

上面那张表说"两个方程、两套动力学"。但 2026 年出现了一个更硬的接缝——**不是类比，是同一个矩阵**。

在细网格上对异质介质做有限元离散，得到刚度矩阵 $H$。把边界节点分成若干**端口**、消掉内部节点，得到 Schur 补：

$$S_K=T^\top H_{bb}T-R^\top H_{ii}^{-1}R$$

标准多尺度有限元只把 $S_K$ 当成"压缩后的粗算子"。但如果给这张电导图配一个**连续时间马尔可夫链**（在 $x$ 停留 $\mathrm{Exp}(d_x)$，以 $c_{xy}/d_x$ 跳到 $y$），再加上杀率 $\kappa$，那么：

> **基函数 $\phi_\beta(x)$ 恰好是"从 $x$ 出发、从端口 $\Gamma_\beta$ 出界"的首达概率**；于是 $S_K$ 归一化后就是**转移矩阵**——非对角元是"从一个端口走到另一个端口"，对角元是"在这里被吸收"。

**为什么这在"输运"这个页面里值得记**：它说明"**消元**"与"**走一步**"是同一个物理动作的两种写法——**把内部积分掉，等价于让游走穿过这一块**。这条接缝有三个直接可用的推论：

1. **算法可以互换**：用确定性稀疏线性代数算一个随机游走的转移核，或用随机采样估一个确定性算子。**两边互为加速器，也互为验证器**（呼应本页"确定性解与 MC 互相验证"那条传统）；
2. **"吸收"与"屏蔽"在代数上是同一个加法**：$\lambda^0+v$ 与热容项 $\sigma m_K$ 都进同一个"有效势"，所以在 Laplace 域里**改热容 = 改吸收**，一个估计器通吃；
3. **它解释了为什么"端口"这个概念在体积版里成立**：端口就是"体积版的边界面元"——**本页说的"表面与体积只是同一方程的两种边界"，在离散层面就体现为"边界节点 vs 内部节点"的划分**。

出处：[[2026-10-30-Liao — Walk on Multiscale Media Compiling Editable and Composable Transport Medium Prefabs|WoMM]]（Liao & Li 2026）§3。注意它的适用面：**只对椭圆型 + Dirichlet**；真时间依赖（双曲）时"消元 = 走一步"这个等式要重写（那边消元等于"积掉一段时间"，不是"穿过一块空间"）。

## Prerequisites

- [[Rendering Equation]]（**表面形式的同族方程**；体积形式即线性 Boltzmann 方程）
- [[Participating Media]]（本理论在图形学里最直接的落地）
- 概率密度 / 随机过程的直觉（自由程分布、随机游走）

## Historical Evolution

```text
1940s-50s  中子输运（反应堆）+ 天体物理辐射传输 两条线独立成熟
              ↓
1960       Chandrasekhar《Radiative Transfer》：H 函数 / 半空间反照率问题
1967       Case & Zweifel：奇异本征函数方法（"Caseology"）
              ↓
1960s-80s  基准解汇编传统（Ganapol 等）；同一批问题三个学科各解一遍、记号互不通
              ↓
1986       ★ 图形学借入：Kajiya 渲染方程（表面形式的"守恒式"）
1990s      Hanrahan-Krueger（体积光照）；Jensen（次表面散射）
              ↓
2010       Jakob et al. microflake 理论（微片介质的严格输运框架）
              ↓
2016       ★ Heitz et al.：Smith 随机输运——表面微面散射严格化为体积问题
2016-22    ★★ d'Eon《A Hitchhiker's Guide to Multiple Scattering》
              —— 把三个学科的"已解问题"收进一套记号 + MC 交叉验证 + 基准值
              ↓
2026       库内线（Kulla-Conty / Fdez-Agüera / Dupuy / GPIS → Seyb 2026 透射率）
              = 本书所收模型问题的现代工程化与再推导
```

## Important Papers

| 节点 | 角色 | 状态 |
|---|---|---|
| Chandrasekhar 1960《Radiative Transfer》 | H 函数 / 半空间反照率问题的经典源头 | 记名（书内引用） |
| [[Kajiya — The Rendering Equation (1986)]] | 图形学侧"守恒式"的起点（表面形式） | ✅ 入库 |
| [[d'Eon — A Hitchhiker's Guide to Multiple Scattering (2022)]] | **本理论的"地图册"**：问题普查 + 基准值 + 2000+ 条文献导向 | ✅ **2026-09-23 入库** |
| [[Heitz — Multiple-Scattering Microfacet BSDFs with the Smith Model (2016)]] | 表面微面散射严格化的里程碑（σ(u) 随机游走） | ✅ 入库 |
| [[2026-09-18-An Elementary Expression for Multiple Scattering in Homogeneous Microflake Media\|Dupuy 2026]] | 半无限微片介质随机游走逃逸分布的精确闭式 | ✅ 入库 |
| [[2026-09-16-Gaussian Process Implicit Surfaces as Participating Media\|GPIS 2026]] | 从随机几何重推 GGX / Smith（"假设降级为极限"） | ✅ 入库 |

| [[2026-12-25-Seyb — Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces\|Seyb 2026]] | GPIS 透射率的无偏直接估计：三站点控制变量 + forced crossing 两值样本 + 奇偶界；把「透射率 = $P(N=0)$ 保正概率」与指数自由程的假设分开 | ✅ **2026-12-25 入库** |

## Related Concepts

- [[Rendering Equation]] —— **表面形式 ↔ 体积形式**：同一守恒式的两种边界表达；Kajiya 1986 是图形学第一次把它写下来（该文参考文献 [22] 等亦指向输运传统）；
- [[Participating Media]] —— 本理论在图形学里的**第一落地**（云 / 烟 / 雾 / 水体）；
- [[Multiple Scattering and Energy Compensation]] —— **本理论在"表面"上的特化**：被遮挡 ≠ 被吸收；
- [[Microfacet Theory]] —— 提供表面几何统计（NDF / Λ 函数），是"表面→体积"翻译的输入；
- [[Hair Rendering]] —— **"非经典"介质的候选**：细长散射体、强前向散射——与书内第 XV 部分（非指数自由程）同方向；
- [[Walk on Spheres]] —— **同一个随机游走在另一个方程上**：游走终止于"碰到边界"而不是"打到光源"，见上文"两个域"那张对照表。

## Technologies

- **Monte Carlo 路径追踪**（输运方程最通用的求解器；图形学的"主力微分方程求解机"）
- **体积渲染**（participating media 的实时/离线实现）
- **多次散射补偿项**（引擎里的 energy compensation 开关 = 本章理论的一个 4KB 近似）
- **diffusion / H 函数类解析近似**（医学成像、大气辐射长期在用）

## Game Applications

- **VFX 与环艺**：云 / 烟 / 雾 / 尘 / 水的观感本质上都是输运问题——**"谁被谁遮住、遮住之后去哪"**；
- **材质**：能量补偿（本库已闭环的线）就是"表面版"的输运账；
- **判断"一个近似够不够用"**：本理论的"模型问题 + 基准值"传统，是**评估任何近似廉价方案**的最强工具（先看它偏离基准解多远，再谈够不够）；
- **与预算工作的关系**：间接但真实——**输运问题是"为什么某些效果天然贵"的第一原理来源**（每一次散射事件 = 一次额外的积分/采样；这不随硬件消失）。

## Personal Knowledge

- `user_level: Normal`（**结论层 / 检索层**）——推导层（Fredholm / Wiener-Hopf / H 函数）标 **Hard，不必现在动**；
- **本概念的建立理由**：库内已有 7+ 篇笔记各自处理"输运的某个特例"，但**没有共同坐标原点**；本书入库的同时建立本概念，使"我的问题在输运理论里叫什么、解过没有"成为可检索的问题；
- **一句话检验**：能说出"**微面多次散射和体积多次散射是同一个方程的两个特例**"即到位。

## Learning Gap

- **不需要**：Fredholm / Wiener-Hopf 方程的推导、H 函数构造（Hard 层，挂着即可）；
- **需要**（Normal，30 分钟级）：熟悉"模型问题"的命名法（几何 × 散射类型 × 源）——**会查，比会推重要**；
- **可选**（Easy 层）：把"随机游走"直觉与 [[Particle Systems]] 的粒子循环对照——**粒子系统是"可视化了的随机游走"**。

## Next Step

1. **做 furnace test 时：先在 [[d'Eon — A Hitchhiker's Guide to Multiple Scattering (2022)]] 的 13.7.1 / 13.8.1 查到对应粗糙度与 IOR 的球面 albedo 值**，再与引擎实测对照（这是本概念带来的第一个可执行动作）；
2. 把本概念加入 [[Multiple Scattering and Energy Compensation]]、[[Participating Media]] 的 Related 列表（建立双向链接）；
3. （观察项）第 XV 部分"非经典输运"何时进图形学工程实践——**毛发的相关介质建模**是最近的候选观察点。

## Notes

- **为什么 2026-09-23 才建**：在此之前，库内材料都是"从一个特例走向另一个特例"，缺一本把它们收进同一坐标的原著；本书入库使本概念第一次有了可引用的依托。**本概念是"先有实例、后有母题"的——按需建立，不提前造概念。**
