---
type: concept
user_level: Normal
aliases: ["Candy Wrapper", "Candy-Wrapper Artifact", "糖纸", "糖果纸", "糖纸伪影", "扭绞伪影", "twist collapse", "candy wrapper effect"]
prerequisites: ["[[Skinning]]", "刚体变换与旋转插值"]
first_introduced: "随 LBS 一起出现（Magnenat-Thalmann et al. 1988）；作为命名术语在 1990s 的行业口传中定型，本库最早的一手文字记载是 Kavan et al. 2007/2008"
---

# Candy Wrapper

## Definition

**LBS 在两根骨骼转向分歧时，把顶点从关节轴往里"吸"的那个位移。**

它长得像拧糖果的纸：手腕或肘转过 90°–180°，那一圈网格被绞成一根细颈，表面沿轴向拧出一道螺旋褶皱。行业里叫它 *candy-wrapper artifact*，中文直接叫"糖纸"。

**它不是随机噪声，是一个几何恒等式。** 只要"质量被分给了两根转得不一样的骨"，这个位移就一定发生，且大小可以精确算出来：

$$\text{到关节轴的距离}=\cos\frac{\theta}{2}\quad(\text{两骨等权})$$

$\theta$ 是两骨之间的相对角。**90° 时内缩 29.3%，120° 时 50%，180° 时 100%（完全塌到轴上）。**

## Core Principle

### 一、三行推完的精确解

顶点 $v=(0,1,0)$，两根骨都在原点，$w_1=w_2=\tfrac12$；骨 1 为单位阵，骨 2 绕 $x$ 轴转 $\theta$：

$$S(\theta)=\tfrac12\cdot v+\tfrac12\cdot R_x(\theta)v=\Big(0,\ \frac{1+\cos\theta}{2},\ \frac{\sin\theta}{2}\Big)$$

到 $x$ 轴（关节轴）的距离：

$$\lVert S\rVert=\frac12\sqrt{(1+\cos\theta)^2+\sin^2\theta}=\frac12\sqrt{2+2\cos\theta}=\Big\lvert\cos\frac{\theta}{2}\Big\rvert$$

**精确，没有任何近似。** 展开到二阶：

$$\cos\frac{\theta}{2}\approx1-\frac{\theta^2}{8}\quad\Longrightarrow\quad\text{内缩}\approx\frac{\theta^2}{8}$$

| $\theta$ | $\cos(\theta/2)$ | 内缩 | 肉眼 |
|---|---|---|---|
| 30° | 0.966 | **3.4%** | 看不见 |
| 60° | 0.866 | **13.4%** | 边缘 |
| 90° | 0.707 | **29.3%** | 明显塌陷 |
| 120° | 0.500 | **50.0%** | 严重 |
| 180° | 0.000 | **100%** | 完全塌到轴上 |

**这张表是本文档最有用的一格**：它把"要不要紧"从感觉变成了查表——**30° 以内可以不管，90° 以上必须处理**。

### 二、为什么会这样：混的不是旋转，是矩阵

$\sum_iw_iT_i$ 是 $4\times4$ 矩阵的**线性组合**。一个旋转矩阵（正交、行列式 1）的凸组合**一般不是旋转**——它会长出缩放与剪切。两个差 $\theta$ 的旋转各取一半，得到的变换把一个点往轴心拉 $\theta^2/8$：

- $\theta\to0$：两个变换几乎一样，平均几乎还是旋转 ⇒ 内缩 $\to0$；
- $\theta\to\pi$：两个变换**正相反**，平均趋近奇异 ⇒ 内缩 $\to100\%$。

**"差得越多，平均得越糟"是这件事的全部机理。** 所以修法只有三种方向（下面第四节），而它们都在回答同一个问题：**怎样不去平均两个差得太多的东西。**

### 三、三个判据

**判据 1 —— 它随 $\theta^2$ 增长，不随 $\theta$ 增长。**

小角度几乎无害，所以它总是"突然出现"：一段动画跑到 120° 你才发现，回去查权重，权重看起来没问题。**这是它难调的第一个原因：症状与原因在时间上分离。**

**判据 2 —— 它只在"质量被分到分歧的两根骨上"时出现，且与泄漏量成正比。**

糖纸的幅度不是常数，而是**遍历所有被混的骨对求和**：

$$\text{总内缩}\ \sim\ \sum_{i<j}w_iw_j\,\theta_{ij}^2$$

（$w_iw_j$ 是这对骨同时占的份额，$\theta_{ij}$ 是它们的相对角。）这条和式解释了三件事：

- **干净的美术权重为什么看不见它**：远离关节处质量几乎全给一根骨（$w_iw_j\approx0$）；
- **自动绑骨出来的权重为什么到处都是它**：噪声权重到处泄漏，$w_iw_j$ 在躯干上都不为零；
- **为什么"洗权重"是有意义的**：把 $w_iw_j$ 压下去，糖纸按比例消失，**而运行时一行代码都不用改**。

**判据 3（最关键）—— 它是姿态空间里的二阶量，不是单个姿态里的一阶量。**

$$\text{糖纸}=\text{LBS 形变曲线在姿态之间的弯曲}$$

一个姿态里你看不出"曲线弯不弯"，你只看见"这个点在不在对的位置"。**所以任何"逐姿态"的目标——ARAP 能量、逐帧刚性、逐帧能量最小化——在原理上都不直接约束它。** 这一条是 2026 年 [[2026-12-09-Yin — PIS Pose-Interpolation Smoothness for Skinning Weight Refinement|PIS]] 存在的全部理由，也是它在实验中把 ARAP-only 打得很难看的原因（只优化 ARAP 会让**留出的 ARAP 能量在 26% 的模型上变差**）。

> **一句话**：糖纸不是"这个姿态算错了"，是"两个姿态之间这段路不该这么走"。

## Prerequisites

- **旋转的表示**：矩阵 / 四元数 / 对偶四元数。糖纸的根源是"正交矩阵集合对加法不封闭"，见 [[Kavan — Geometric Skinning with Approximate Dual Quaternion Blending (2008)|Kavan 2008]] 的图 2（"平均点 vs 平均角"）。
- **LBS 的加权和形式**：$v'=\sum_iw_iT_iv$，见 [[Skinning]]。
- **泰勒展开与差分恒等式**：要看懂"中点残差 = 二阶导"，只需要 $f(\frac{x_1+x_2}{2})-\frac12[f(x_1)+f(x_2)]=-\frac18f''(\bar x)(\Delta x)^2$。

## Historical Evolution

```text
1988  Magnenat-Thalmann   LBS 诞生。病与法同时出现，但没有名字
1990s 行业口传            "candy wrapper" 成为美术/TA 的日常词
2000  Lewis et al.        PSD：承认 LBS 表达不了，在 LBS 之上叠"姿态 → 修正形状"（**绕开，不修**）
2003  Mohr & Gleicher     ★ 加"半旋转关节"：把 180° 差拆成两个 90° 差 ⇒ 差得没那么多了
2007  Kavan et al.        DQS：换一个对加法封闭的表示 ⇒ 混完归一化回 SE(3)
      └ 代价：表示不了缩放（两阶段绕）、最短路径会翻面（179°→181°）
2011  Jacobson et al.     BBW：权重由 PDE 给出，天然平滑有界（**从源头减少泄漏**）
2013  Disney              Enhanced DQS，用于《Frozen》（生产化的标志）
2026  Yin, Lei & Liu      PIS：不改混法、不改关节数，**只把权重在姿态空间里洗干净**
```

**四十年里"糖纸"被修过四次，而四次修的是四个不同的东西**：

| 修法 | 修的是什么 | 运行时改吗 | 代价 |
|---|---|---|---|
| **加中间关节**（Mohr 2003） | 被混合的变换**差多少** | 关节数上涨 | 资产结构变复杂；辅助骨要导进引擎 |
| **换混法**（DQS 2007） | 混出来的东西**还是不是刚体** | 改（+7 条指令） | 缩放表达不了；翻面；corrective 库要重烘 |
| **换权重来源**（BBW 2011） | 泄漏量 $w_iw_j$ | 不改（换生成方式） | 要解 PDE；要四面体域 |
| **洗权重**（PIS 2026） | 已有权重的**跨姿态一致性** | 不改（只换数值） | 30–60 s / 角色；需要骨架正确 |

**注意这张表里没有"替代"**：DQS 之后糖纸确实少了，但变成了鼓包与翻面；加辅助骨之后大角度扭转被拆开，但"只在完全弯曲时才鼓"的角色照样失配。**每一次修法都把问题推到了一个新的、更窄的形态上。**

## Important Papers

- **[[2026-12-09-Mohr 2003 — Building Efficient, Accurate Character Skins from Examples|Mohr & Gleicher 2003]]** —— **本页主节点的第一种修法**：插一根"转了 90°"的中间关节，把一次大差分成两次小差；原文的诊断句就是本页的定义句（*artifacts are caused by blending dissimilar transformations*）。
- **[[Kavan — Geometric Skinning with Approximate Dual Quaternion Blending (2008)|Kavan et al. 2008]]** —— **第二种修法**：把混的对象从矩阵换成对偶四元数，归一化即回 SE(3)；本库唯一一处 2026 年前的 *candy-wrapper* 文字记载。
- **[[2026-12-09-Yin — PIS Pose-Interpolation Smoothness for Skinning Weight Refinement|Yin et al. 2026]]** —— **第四种修法**，也是唯一一个把糖纸**量化成姿态空间二阶导**的工作：$\cos(\theta/2)$ 的两骨推导、中点残差、以及"ARAP-only 在 26% 的模型上让留出 ARAP 变差"的反证。
- **[[Baran 2007 — Automatic Rigging and Animation of 3D Characters|Baran & Popović 2007]]** —— **第三种修法的源头**：热平衡权重把"泄漏"从源头压下去（沿表面平滑、过渡带宽度正比于关节到表面的距离）。
- （库外）Lewis et al. 2000《Pose Space Deformation》—— 第一种"绕开"策略：不动权重不动混法，在结果上叠修正。

## Related Concepts

- **[[Skinning]]**（父页）：糖纸是那个页面整页的**症状学**；本页只把其中一个症状算到底。
- **[[Automatic Rigging]]**（上游）：**糖纸的当代来源**。美术手刷的权重离关节远就干净；预测器吐的权重不知道这件事，于是在躯干上泄漏。
- **[[Secondary Motion]]**（同层邻居）：DS 2026 也在 LBS 上加东西，但它加的是**位移**（有时间维），糖纸是**权重的错**（没有时间维）。**判据：骨停了皮还在动 ⇒ 二次运动；骨在转皮被吸进去 ⇒ 糖纸。**
- **[[Cloth Simulation]]**（易混）：布料穿模看起来像蒙皮问题，其实是碰撞体。**糖纸是唯一"看起来像穿模、实际是蒙皮"的反例**——它俩的区别是：糖纸**沿关节轴对称**，穿模不对称。

## Technologies

- **Twist bone / helper joint**：[[Mohr 2003 — Building Efficient, Accurate Character Skins from Examples|Mohr 2003]] §4.1 的手工版，今天几乎所有角色资产管线都有这一步。
- **DQS 蒙皮开关**：UE / Unity 里的双四元数蒙皮选项；代价是 correctives 可能要重烘。
- **Pose-space corrective**：不改权重不改混法，在 LBS 结果上叠一层按姿态索引的修正形状；3A 标配，但只在"姿态可枚举"时成立。
- **ML Deformer**：把 corrective 学成网络，挂在 LBS 之后——**注意它修的是形状，不是权重**。

## Game Applications

| 场合 | 建议 | 理由 |
|---|---|---|
| **肩 / 肘 / 腕大角度扭转（≥120°）** | 必须处理：twist bone 或 DQS | $\theta^2/8$ 在 120° 时是 50%，藏不住 |
| **二次元 / 卡通角色的挤压拉伸** | **别用 DQS** | DQS 表示不了缩放；那类形变属于"加项轴"，见 [[Skinning]] |
| **群众 / 远景角色** | 可以不管 | 关节角小 + 镜头远，两者叠加 |
| **生成式资产（AIGC 角色）** | 洗一遍权重 | 权重是预测器给的，泄漏是系统性的，不是个别失手 |
| **手刷权重的 3A 主角** | 优先查权重，别急着换算子 | 先问"这块质量凭什么同时受这两根骨影响" |

## Personal Knowledge

Current Level: **Normal（推断）**

- **Easy**：糖纸长什么样、什么时候出现、美术一般怎么糊（twist bone / corrective）。
- **Normal**：$\cos(\theta/2)$ 的推导与那张内缩表；"差得越多平均得越糟"的机理；$\sum w_iw_j\theta_{ij}^2$ 这条和式为什么能解释"干净权重看不见它"；为什么逐姿态目标看不见它。
- **Hard**：把"糖纸幅度"写成关于权重分布的变分问题并求它的极小（本库无材料）；DQS 之后糖纸为何转化为鼓包/翻面的定量刻画（Kavan 2008 只给了定性）。

## Learning Gap

**缺的不是"知道糖纸是什么"，是"多大的角度、多远的镜头，它才可见"的实测判据。**

[[Skinning]] 页的 Learning Gap 第 3 条与此同源（"什么时候看不出差别"），至今未结清。本页能补上的只有角度那一半（$\theta^2/8$ 那张表），**镜头距离那一半仍然是空的**——而它恰恰是决定"要不要开 DQS / 要不要加 twist bone"的那一半。

## Next Step

**一个 15 分钟的实测（比读任何论文都值）**：

1. 拿一个肩或肘的角色动作，选一段**扭转 ≥120°** 的帧；
2. 只转那一根骨、其余冻住，看躯干/相邻肢体**有没有被拖走**（这是 PIS 图 1 的完整复现，也是"权重是不是噪声"的最短判据）；
3. 若有拖走 ⇒ 权重问题，去洗权重（[[2026-12-09-Yin — PIS Pose-Interpolation Smoothness for Skinning Weight Refinement|PIS]]）或刷权重；
4. 若只有关节处塌陷、躯干不动 ⇒ 混法问题，试 DQS；
5. 记录三个数：**关节角 / 镜头距离 / 屏幕上的塌陷像素数**。这三个数就是"要不要处理"的全部依据。
