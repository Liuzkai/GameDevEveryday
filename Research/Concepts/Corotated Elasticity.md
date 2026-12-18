---
type: concept
user_level: Normal
aliases: ["Corotated Elasticity", "Corotation", "Corotated Linear Elasticity", "Stiffness Warping", "刚度扭曲", "共转弹性", "共转线性弹性", "Fixed Corotated"]
prerequisites: ["极分解（Polar Decomposition）", "线性弹性（Lamé 参数）", "主拉伸与 SVD", "应变张量"]
first_introduced: "2002（Müller / Dorsey / McMillan / Jagnow / Cutler, SCA，名为 stiffness warping）"
---

# Corotated Elasticity

## Definition

**共转弹性 = 把线性弹性搬到一个"先去掉旋转"的坐标系里求值的本构模型。**

两种等价写法，看你在哪一层：

$$\text{能量：}\quad \psi(F)=\mu\|F-R\|_F^2+\frac{\lambda}{2}(J-1)^2,\qquad R=\operatorname{polar}(F)\in SO(3)$$

$$\text{力：}\quad \mathbf f_i=R_i\sum_j K_{ij}\left(R_i^{\mathsf T}\mathbf x_j-\mathbf x_j^0\right)$$

- $R$ 是 $F$ 的**极分解旋转**（$F=RS$，$S$ 对称正定），几何上是"**离 $F$ 最近的旋转**"。
- $K$ 是**线性弹性的常数刚度矩阵**，只算一次。
- 第一项（畸变）让单元"想回到未形变形状"；第二项（体积）让 $J$ 回到 1。

**名字的三次变迁，指的是同一个东西**：2002 年的 *stiffness warping* → 后来的 *corotational* → 今天的 *fixed corotated*。**"fixed"是相对 early corotated 说的**——早期版本把应变算成 $R^{\mathsf T}F-I$ 后还要乘不同的权重，fixed 版本直接用 $\|F-R\|^2$，形式更干净、极分解只依赖 $F$ 本身。

## Core Principle

### 一、它到底修了什么：一个只有旋转的病

线性弹性的应变是 $\varepsilon=\tfrac12(F+F^{\mathsf T})-I$。**刚体转动 $F=Q$ 代进去，$\varepsilon=\tfrac12(Q+Q^{\mathsf T})-I\neq0$**——一个纯转动被读成了应变。后果不是"稍微不准"，是**体积凭空增长**：[[Müller 2002 — Stable Real-Time Deformations|Müller 2002]] 的图 6 里，一根条在重力下弯到第一个峰时体积是初始值的 **1.57 倍**。

共转的修法极其直接：**先把 $R$ 除掉，再问"还剩多少形变"**。

$$\varepsilon_R=\operatorname{sym}\left(R^{\mathsf T}F-I\right)$$

$F=R$ 时 $\varepsilon_R=0$——纯转动**精确地**不产生任何应变。**这就是全部。**

### 二、为什么 $R$ 必须是"最近的那个"

因为"还剩多少形变"要有一个唯一答案。$R$ 由

$$R=\arg\min_{Q\in SO(3)}\|F-Q\|_F^2=\arg\max_{Q\in SO(3)}\operatorname{tr}(Q^{\mathsf T}F)$$

定义——**在 $SO(3)$ 这个非凸集合上找一个点，使得到 $F$ 的距离最小**。这个问题的解就是极分解的旋转部分。

**这句话把模型的性质全交代了**：

| 性质 | 从哪来 |
|---|---|
| 对刚体转动精确不变 | $R$ 会跟着 $F$ 一起转（$FQ\Rightarrow RQ$） |
| 反相单元仍有定义 | 极分解对 $\det F<0$ 也有解（签名拉伸允许负） |
| **在 $R$ 不唯一处没有梯度** | "最小值"在打平时不是单值函数 ⇒ 见下 |

### 三、它与 StVK 的分工：一个"重置旋转"，一个"平方后不变"

| | **StVK**（Green 应变） | **Corotated** |
|---|---|---|
| 应变度量 | $E=\tfrac12(F^{\mathsf T}F-I)$ | $\varepsilon_R=\operatorname{sym}(R^{\mathsf T}F-I)$ |
| 旋转不变性 | 有（$C=F^{\mathsf T}F$ 对 $FQ$ 不变） | 有（但方式是"除掉"而不是"平方"） |
| 大压缩 | **变硬**（二次型对压缩惩罚过重） | 线性，压缩与拉伸对称 |
| 反相（$J<0$） | 能量**下降**（不可逆） | 能量仍上升（可逆） |
| 代价 | 无（$C$ 直接从 $F$ 算） | **每步每单元一次极分解** |

**这是一次典型的"用算力换正确性"的交易**：StVK 不需要极分解，但它在压缩侧失真、在反相时能量会掉；共转需要极分解，但它的"材料响应"就是线性弹性的响应——**杨氏模量与泊松比直接可用**。

### 四、它的奇异结构：两个分母，只有一个是真的

这是 [[Chitalu 2026 — On the Singularities of Corotated Elasticity|Chitalu 2026]] 的全部内容，也是这个概念今天最该被记住的一节。

在**主拉伸坐标系**里，Hessian 的每个 $2\times2$ 块由两个数组成：

$$l_{ij}=\frac{\phi'(\sigma_i)-\phi'(\sigma_j)}{\sigma_i-\sigma_j}\ (\text{差}),\qquad
t_{ij}=\frac{\phi'(\sigma_i)+\phi'(\sigma_j)}{\sigma_i+\sigma_j}\ (\text{和})$$

| | 差分母 $l_{ij}$ | 和分母 $t_{ij}$ |
|---|---|---|
| 什么时候为零分母 | $\sigma_i=\sigma_j$ | $\sigma_i+\sigma_j=0$ |
| 性质 | **可去间断**：极限是 $\phi''(\sigma_i)$ | **真极点** |
| 应力装配后 | **被差商插值消掉**（$S_m=p_m[\sigma_1,\sigma_2,\sigma_3]$） | 留下，等于 $\partial R/\partial F$ 的放大率 |
| 工程处理 | 浮点保护（必要），但**不是模型奇异** | **改变模型**：钳位 = 偷偷换本构 |

**真正的奇异集有闭式**：

$$\alpha:=P'(f)=8(\sigma_1+\sigma_2)(\sigma_1+\sigma_3)(\sigma_2+\sigma_3)=0
\iff \operatorname{rank}F\le1\ \text{或}\ (J<0\ \text{且}\ s_2=s_3)$$

**两个立刻可用的推论**：

1. **静止姿态不是奇异点。** $F=I$ 时 $P(\zeta)=(\zeta-3)(\zeta+1)^3$，三个伴随根三重合一，但被选中的根是单根，$P'(3)=64$。**"等主拉伸 ⇒ Hessian 炸"是错的**——等主拉伸只让**判别式**为零。
2. **Hessian 在静止处确实奇异，但那是零特征值不是极点。** $t_{ij}=2-4/(\sigma_i+\sigma_j)=0$ 在 $\sigma=1$ 时成立——这是"绕刚体转动不改变能量"的规范自由度，靠 PSD 投影/正则处理。**"奇异"和"没有定义"是两件事。**

### 五、一条实现纪律：一个顶点只能有一个 $R$

$$R_i\sum_j K_{ij}\left(R_i^{\mathsf T}\mathbf x_j-\mathbf x_j^0\right)\quad\text{（稳定）}
\qquad\text{vs}\qquad
R_i\sum_j K_{ij}\left(R_j^{\mathsf T}\mathbf x_j-\mathbf x_j^0\right)\quad\text{（不稳定）}$$

Müller 2002 原文：*"instability may emerge when more than one rotation matrix is involved."* **原因**：第一种形式是**某个能量**（$\sum_i\|F_i-R_i\|^2$ 的变体）的梯度，第二种不是任何能量的梯度——**它破坏了力的对称性**。

**这条纪律的含义比它看起来深**：共转弹性之所以能"每步只更新 $R$"，是因为 $R$ 是一个**逐点的、可以独立更新的**场；一旦力的计算里出现两个不同的 $R$，那个场就不再是梯度场，而"用上一次的 $R$ 做预测"这类加速手段就变成了不稳定源。

## Prerequisites

- **极分解**（$F=RS$）：$R$ 由 SVD 给出（$F=U\Sigma V^{\mathsf T}\Rightarrow R=UV^{\mathsf T}$），也可由四次多项式闭式求（见下）。
- **线性弹性**：$\sigma=C:\varepsilon$，两个 Lamé 参数 $\mu,\lambda$ 或 $(E,\nu)$。
- **主拉伸与 SVD**：$\sigma_k$ 是 $S$ 的特征值；$J=\prod\sigma_k$。
- **应变张量**：为什么"刚体转动不该产生应变"是应变度量的第一条验收标准。

## Historical Evolution

```text
1987  Terzopoulos / Platt / Barr / Fleischer：可变形体的连续体表述（隐式、离线）
1988  Terzopoulos & Witkin：刚体 + 形变分解 —— 但只有【一个】全局旋转
2002  ★ Müller 等：stiffness warping —— 【每个顶点一个】R，K 只算一次（[[Müller 2002 — Stable Real-Time Deformations]]）
2004  Irving / Teran / Fedkiw：可逆有限元 —— 反相时能量仍有定义
2012  Stomakhin / Howes / Schroeder / Teran：能量一致可逆弹性 —— 反相时能量单调
2013  Stomakhin / Schroeder / Chai / Teran / Selle：fixed corotated + 奇异值钳位 + 指数硬化 → 雪的本构（[[Stomakhin 2013 — A Material Point Method for Snow Simulation|Stomakhin 2013]]；[[Material Point Method]]）
2018  Smith / de Goes / Kim：Stable Neo-Hookean —— Hessian 处处正定
2019  Smith / de Goes / Kim：各向同性畸变能量的解析特征系统 —— 主拉伸形式的闭式 Hessian
2026  ★ Chitalu：这个能量的奇异集在哪 —— 差分母可去、和分母是真折角（[[Chitalu 2026 — On the Singularities of Corotated Elasticity]]）
```

**读这条线的正确方式**：不是"越来越鲁棒"，是**每一次换一个层去修同一个东西**——几何层（1988→2002：从"一个旋转"到"每个旋转"）→ 能量层（2004/2012：反相要有定义）→ Hessian 层（2018：要正定）→ 解析层（2019：要闭式）→ **定义域层（2026：要算清楚它在哪儿不成立）**。

> **一个反复出现的形状**：这条线上每一次"改进"都不是让模型更准，而是**让模型的失效方式更可预测**——可逆、正定、闭式、奇异集已知。**"错得可预测"是工程可用性的真正标准**，比"对得昂贵"重要。

## Important Papers

| 论文 | 年份 | 角色 | 本库 |
|---|---|---|---|
| Terzopoulos / Platt / Barr / Fleischer, Elastically Deformable Models | 1987 | 连续体表述的起点 | 未入库（时间线占位） |
| Terzopoulos & Witkin, Physically Based Models with Rigid and Deformable Components | 1988 | "刚体 + 形变"分解，**一个全局旋转** | 未入库 |
| **Müller / Dorsey / McMillan / Jagnow / Cutler, Stable Real-Time Deformations** | **2002** | **每个顶点一个 $R$；$K$ 常数；刚度扭曲** | ✅ [[Müller 2002 — Stable Real-Time Deformations]] |
| Irving / Teran / Fedkiw, Invertible Finite Elements | 2004 | 反相时能量仍有定义（几何修法） | 未入库 |
| Stomakhin / Howes / Schroeder / Teran, Energetically Consistent Invertible Elasticity | 2012 | 反相时能量单调（能量修法） | 未入库 |
| **Stomakhin / Schroeder / Chai / Teran / Selle, A Material Point Method for Snow Simulation** | **2013** | **fixed corotated 进 MPM：奇异值钳位 $[1-\theta_c,1+\theta_s]$ + $\mu,\lambda$ 随 $J_P$ 指数硬化 ⇒ 压缩变硬 / 拉伸变弱** | ✅ [[Stomakhin 2013 — A Material Point Method for Snow Simulation]]（[[Material Point Method]]） |
| Smith / de Goes / Kim, Stable Neo-Hookean Flesh Simulation | 2018 | Hessian 处处正定 | 未入库 |
| Smith / de Goes / Kim, Analytic Eigensystems for Isotropic Distortion Energies | 2019 | 主拉伸形式的闭式 Hessian（flip / twist 模式命名） | 未入库 |
| **Chitalu, On the Singularities of Corotated Elasticity** | **2026** | **奇异集：两个分母只有一个是真的** | ✅ [[Chitalu 2026 — On the Singularities of Corotated Elasticity]] |

> **库内三个节点（2002 / 2013 / 2026）：发明（2002）→ 进 MPM 的工程用法（2013：奇异值钳位 + 指数硬化）→ 诊断（2026）。** 中间四格（2004 / 2012 / 2018 / 2019）全是纯文本——**它们构成"反相怎么办"这条支线，是下一步最该补的一段**（见 Learning Gap）。

## Related Concepts

- [[Cloth Simulation]] —— 本页是它第一张表里"**本构**"那一格的展开。**注意：布料引擎实际没走这条路**（Chaos Cloth / Vellum 是 PBD），所以本页与布料的关系是"同一问题的另一条解"，不是"布料的实现"。
- [[Position Based Dynamics]] —— **相反的一条路**：不要本构层，把"材料"换成"约束 + 迭代"。**代价是刚度依赖步长/迭代数，收益是没有极分解、没有 Hessian、没有本页第四节那一整套分母。** 两条路的判据：**你要"杨氏模量"还是要"每帧能改的旋钮"。**
- [[Substepping]] —— **正交的账**。子步修的是"方程本身的离散误差"（位置误差 $\propto\Delta t^2$）；本页第四节修的是"方程在某个构型上没有定义"。**两者都不能靠加迭代解决，但原因完全不同：一个是截断，一个是折角。**
- [[Skinning]] —— McAdams 等 2011 用共转 FEM 做带接触的角色蒙皮；蒙皮是"权重驱动的几何变形"，本页是"有自由度的材料响应"，两者在"角色形变"这件事上会碰头。
- [[Mesh Simplification]] —— 无关（仅备注：简化后的瘦三角形会让共转 FEM 更容易反相，因为单元的长宽比决定了 $s_2$ 与 $s_3$ 有多接近）。

## Technologies

- **实时 FEM 软体**：四面体网格 + 每步极分解 + 隐式解 + 动量修正。**这是本页的标准形态。**
- **GPU 化**：极分解逐单元独立 ⇒ 天然适合并行；难点在隐式系统的装配与求解（图着色 / 矩阵自由）。
- **DCC 侧**：Houdini 的 FEM、Maya 的部分柔体、以及大量影视管线——它们是这条路最早的用户（离线，可以承受小步长）。
- **与 PBD 的混合**：用 PBD 做接触与布料，用共转 FEM 做体积软体，两者通过碰撞耦合。**这是目前引擎里最常见的组合。**

## Game Applications

- **角色软组织**（肌肉、脂肪、面部）：这是本页在游戏里唯一不可替代的场合——**因为只有它同时给出"体积保持"与"有物理单位的材料参数"**。
- **可破坏物的弹性阶段**：碎裂前的弯曲/回弹；碎裂后拓扑变了，$K$ 要重建 ⇒ 通常交回 PBD。
- **蒙皮辅助**（碰撞引起的局部形变）：用共转 FEM 算一小块区域的响应，再把位移转成骨骼/ blendshape 修正。
- **性能预算口径**：每步成本 ≈ 单元数 ×（极分解 + 应力装配）+ 一次隐式解。**极分解那一项是 $O(n)$ 且可并行；隐式解那一项才是墙。**

## Personal Knowledge

`Normal`。已建立的连接：

- **"补丁与病是同一个对象"**：2002 年为了修"线性弹性不认旋转"引入 $R$；2026 年证明这个模型的唯一真奇异点正是"$R$ 不唯一"。**这是本库第一次出现"一个补丁的定义域边界，就是下一个病的定义域"这种关系。**
- **"两个分母"的形状**：同一个 `1/x` 在代码里长得一样，在数学上可以一个是可去间断、一个是极点。**判据：看它乘的是什么——乘的是插值基（可去），乘的是导数（不可去）。**
- **与 [[Position Based Dynamics|PBD]] 的分工**：PBD 把"材料"变成"求解器设置"，本页把"材料"保留为"两个物理参数"。**同一个引擎里两条路可以共存，但一个资产只能选一条。**

## Learning Gap

1. **"反相怎么办"这四格全空**（2004 / 2012 / 2018 / 2019 都未入库）。本页现在能说"$\alpha=0$ 时没有梯度"，**但说不出"工程上该怎么处理"**——钳位、回退、换能量，三条路的代价没有一手对照。
2. **$\alpha$ 与真实材料参数的标定**：$\mu,\lambda$ 怎么从拉伸试验反推、网格分辨率如何影响表观刚度——库内零篇。这与 [[Cloth Simulation]] 的 Learning Gap 第 1 条是同一个缺口。
3. **$\alpha\to0$ 的数值行为没有实测**：Chitalu 给了 $\delta=10^{-4}/10^{-6}/10^{-7}/10^{-8}$ 的四档旋转误差（3.2e-7 / 2.9e-3 / 0.38 / 9% 失败），**但没有"在求解器里会怎样"**——是 Newton 不收敛，还是线搜索退化，还是直接 nan？
4. **幽灵力在今天的引擎里还在不在**：Müller 2002 用 Desbrun 的动量修正补；现代实现（GPU、并行、矩阵自由）是否还做这一步，库内没有任何一手的引擎侧材料。
5. **四维推广**（Chitalu 只给了一句 open question）：与时间维相关的形变（时空四面体）会不会有同一套结构，未知。

## Next Step

- **最小实验（40 分钟，不需要引擎）**：用 numpy 写 20 行——给定 $F$，算极分解、算 $\alpha=8(\sigma_1+\sigma_2)(\sigma_1+\sigma_3)(\sigma_2+\sigma_3)$，然后沿 $\Sigma=\mathrm{diag}(2,1,-(1-\delta))$ 扫 $\delta$。**看两件事**：$\alpha$ 是否线性趋零（应为 $24\delta$）、极分解出的 $R$ 在 $\delta<10^{-6}$ 时是否开始抖。**这是把"折角"从文字变成手感的最短路径。**
- **阅读顺序**：先 [[Müller 2002 — Stable Real-Time Deformations|2002]] 的 §3（三步变换 + "只能有一个 $R$"），再 [[Chitalu 2026 — On the Singularities of Corotated Elasticity|2026]] 的 §2、§5.2、§6.2（两个分母 → $\alpha$ → 折角）。**不要从 2004/2018 那批"换能量"的论文入手**——没有"为什么必须有个 $R$"，那些论文在修什么是看不出来的。
- **接口约定**：如果要在引擎里接这条路，先把三个量暴露成事件——**每步的 $\min\alpha$、反相单元数、最大幽灵力**。**这三个数就是这条路的健康度仪表盘**，比帧时间更能预测崩溃。

## Notes

- **建立于 2026-12-01**，由 [[Müller 2002 — Stable Real-Time Deformations|Müller 2002]]（发明）与 [[Chitalu 2026 — On the Singularities of Corotated Elasticity|Chitalu 2026]]（诊断）双向开域。
- **建页依据**：`grep -ril "corotat"` 全库 **0 命中**，而 [[Cloth Simulation]] 的第一张表里"本构"这一格从 2026-10-28 建页起就空着——**"每一页都在用它，没有一页定义它"**，与 [[Position Based Dynamics]]（16 个文件引用、0 页承载）、[[Substepping]]（8 个文件、0 页）是同一个形状。
- **为什么单独建页而不塞进 [[Cloth Simulation]]**：这条判据**与宿主无关**——布料、软组织、肌肉、可破坏物、蒙皮辅助都成立；而且它的核心（极分解的奇异结构）属于**数值线性代数**，不属于任何一个应用场。
- **术语边界**：本页写"共转弹性"时指 **fixed corotated linear elasticity**（$\psi=\mu\|F-R\|^2+\frac\lambda2(J-1)^2$）。文献里还有 *corotational*（把旋转提取作用于任意非线性模型，如 corotational StVK），**那是更宽的一类，本页不覆盖**。
- **与 [[Position Based Dynamics]] 的分界**：PBD 的约束也是"位置的非线性函数"，但**它不是应力–应变关系**——它没有参考构型、没有材料参数、没有 $J$。**"看起来都像物理"不等于"同一个层"。**
- **2026-12-18 补**：[[Stomakhin 2013 — A Material Point Method for Snow Simulation|Stomakhin 2013]] 入库（MPM 雪）—— 本页的 fixed corotated 能量在那一篇里被加了**指数硬化的 $\mu(F_P),\lambda(F_P)$** 与**奇异值钳位** $[1-\theta_c,1+\theta_s]$（压缩变硬 / 拉伸变弱 ⇒ 粘住 / 断裂）；时间线与 Important Papers 各加一行。与 [[Material Point Method]] 连起来看：弹性本构这一层在 MPM 里是「$F$ 在粒子上」的用法。
