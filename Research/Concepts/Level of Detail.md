---
type: concept
title: "Level of Detail"
user_level: "Easy（机制层）/ Normal（分配判据层）"
aliases: [LOD, Level-of-Detail, 细节层级, 多级细节, 细节层次]
prerequisites: ["[[Real-Time Rendering]]", "[[GPU-Driven Rendering]]"]
first_introduced: "1976（Clark，CACM 19(10)）"
tags: [lod, scalability, rendering, budget, performance, geometry]
---

# Level of Detail

## Definition

**同一份内容准备多份表示，再按"这一帧真正需要多少"决定用哪一份、用多少。**

三个部件必须分开看，混在一起谈就会得出错误结论：

| 部件 | 回答的问题 | 出问题时的症状 |
|---|---|---|
| **表示**（representations） | 多份从哪来？离线烘焙 / 运行时生成 | 内存爆、构建慢、跳变 |
| **判据**（criterion） | 按什么分配？距离 / 屏幕占比 / 屏幕空间误差 | 该细的地方粗、该粗的地方细 |
| **调节**（regulation） | 分配结果怎么稳定？ | 帧率随视角剧烈波动、pop |

> 本库此前 99 个文件提到 LOD，但没有一页讲它——因为有 3 篇 GS 的 LOD 论文（[[2026-10-02-Budgeted-GS — Real-Time Large-Scale Gaussian Splatting via Factoring LOD|Budgeted-GS]] / [[2026-10-21-Beche — KoalaGS Complexity-Aware Continuous Level of Detail for Gaussian Splatting|KoalaGS]] / [[2026-10-14-GLoD-LVSM — Learning Geometry-Grounded Continuous-LoD Scene Representations for Large View Synthesis Models|GLoD-LVSM]]）和一篇起源论文（[[Clark — Hierarchical Geometric Models for Visible Surface Algorithms (1976)|Clark 1976]]），中间那一段一直是空的。今天由 [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes|Hoppe 1997]] 补上。

## Core Principle

**LOD 不是"降档"。** 这两件事经常被写成同一件事，但它们的决定频率差三个数量级：

| | 档位（[[Scalability and Quality Tiers]]） | LOD |
|---|---|---|
| 决定频率 | 一次（进关卡 / 改设置 / 换机型） | **每帧**（每物体 / 每顶点 / 每样本） |
| 决定对象 | 全局参数集 | 单个物体、顶点、簇、乃至单次采样 |
| 分配依据 | 硬件能力 + 目标帧率 | **这一帧它会错多少像素** |
| 失控后果 | 整体掉帧 | 局部跳变、抖动、pop |

一句话区分：**档位决定"这一局跑在哪条曲线上"，LOD 决定"这一帧把配额花在画面的哪一块"。**

## 三条实现路线

| 路线 | 表示形态 | 判据 | 主要代价 | 代表 |
|---|---|---|---|---|
| **离散 LOD 链** | K 份烘焙好的网格 / mip 层级 | 距离、屏幕占比、固定阈值表 | 跳变；K 是硬上限；切换要过渡 | 传统游戏 LOD、纹理 mip、HLOD |
| **连续选择性细化** | 一个渐进网格（PM）+ 一串 vsplit | **屏幕空间几何误差 τ** | 每帧决策开销（14% 帧时间）+ **必须自建控制器** | [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes\|Hoppe 1997]] |
| **虚拟几何 / 采样时生成** | 簇层级；或根本不存在，采样时才产生 | 每簇误差界；**采样率本身** | 需要新硬件路径与新管线 | Nanite 类虚拟几何；纹理上采样（[[2026-11-05-Fujieda — Patch-Based Generalized Neural Texture Upscaling\|Fujieda 2026]]） |

三条路线不是替代关系，**今天同一个引擎里三条并存**：几何走虚拟几何、纹理走 mip、角色走离散 LOD 链。

> ⚠️ **这张表的第一列（"表示"）在本页是被预设的，不是被解释的。** "K 份烘焙好的网格"从哪来、由谁保证"这 K 份都保住了轮廓和 UV"——那是 [[Mesh Simplification]] 的问题（2026-11-08 建页）。**本页只管"每一帧挑哪份"，那一页管"这些份怎么造出来"。**

## 分配依据的四十年演化（本页主线）

```text
1976  Clark：按【屏幕占比】——物体在屏幕上占多少面积，就给多少细节
        · 判据是"几何代理量"（面积），与最终误差无直接关系
        · 附带两条今天仍在用的：中心加权（foveation 先声）、运动自适应
  ↓
1983  Williams：纹理侧的另一条源头——金字塔 + 一个标量 D
        · 判据不是"它多大"，是"这个像素盖住多少 texel"（UV 雅可比，【解析可算】）
        · 同一套金字塔也用在顶点坐标上（§5）⇒ 与 Clark 平行、互不引用
  ↓
1996  Hoppe：Progressive Meshes —— 一个网格 = 一串 vsplit（【表示】成形）
  ↓
1997  ★ 分岔成两半（同年、同问题、互补）
        · Garland–Heckbert：误差 = Σ(点到平面)² = vᵀQv，Q 可加
          ⇒ 决定【先塌哪一条边】（排序 / 造表示）
        · Hoppe：误差 = 屏幕上会错多少像素
          ⇒ 决定【停在哪一档】（判据 / 每帧分配）
  ↓
1997  Hoppe：按【屏幕空间几何误差 τ】——偏差空间投影到屏幕，超过 τ 才细分
        · 判据从"它多大"变成"这一像素会错多少"
        · 关键性质：误差可加、可阈值、可逐顶点求值（230 cycles/次）
  ↓
2000s HLOD：把误差按【簇】聚合——一个簇一个误差界，不再逐物体
  ↓
2020s 虚拟几何：每【簇】误差界 + GPU 侧剔除，CPU 不再参与逐个决策
  ↓
2026  纹理上采样：按【单次采样】决定——连"这一层 mip 存不存在"都不预设，
        采样时现算。判据变成"这一次采样会看到多少 texel"
```

> **这条线的方向是单向的：判据的单位越来越小、越来越贴近消费点。** 从"物体"（1976）到"顶点"（1997）到"簇"（2000s）到"单次采样"（2026）。每一次缩小都换来更准的分配，也换来更高的决策频率与更重的控制问题。

> **2026-11-11 补一句**：纹理侧**在 1983 年就已经走到"单次采样"了**（一个像素的脚印），比几何侧早十四年。差别不在进化速度，在**判据能不能被算出来**——见下节。

## τ 不是常量，是控制变量（1997 的工程核心，最容易被漏掉的一节）

Hoppe 的标题写的是 "frame rate"，实现里调的却是**面数**：

$$\tau_t=\tau_{t-1}\cdot\frac{|F_{t-1}|}{m}$$

其中 $m$ 是目标面数。作者给的理由是原话级的：**帧率对操作系统抖动太敏感，直接调它不稳，应该用一个更慢的外层控制器去调 $m$**。另一条硬约束：$\tau$ 不许低于 0.5 像素。

**这条对今天所有"按需求分配"的系统都成立：**

1. **判据（τ）给出的是"要不要"**，配额（$m$）给出的是"多少"——两者之间必须有一个控制器；
2. **没有控制器，配额会随视角剧烈波动**（Hoppe 图 9：固定 τ 时面数在 1 千到 200 万之间摆）；
3. **控制器要控"稳定的量"，不是"想优化的量"**——想优化帧率，就控面数。

> 这条判据今天在三个地方同时出现：Hoppe 控面数、REACT 用 defiance buffer 给可靠度做迟滞（[[2026-11-05-de Clermont Gallerande — REACT Real-Time Completion of Skeletal Motion Signals|REACT]]）、以及纹理上采样那篇**完全没做控制器**（全文无运行时性能数据）。**第三种不是遗漏，是这类工作最常见的形态。**

## 判据的质量：误差 vs 代理量

同一个"该多细"的问题，用代理量（面积/距离/面数）和用误差（像素）差在哪：

| | 代理量（面积、距离） | 误差（屏幕空间像素） |
|---|---|---|
| 依赖视角方向 | 否 | **是**（偏差空间在主轴上投影才大） |
| 能否逐顶点求值 | 能 | 能（Hoppe 230 cycles） |
| 能否跨物体相加 | 否 | **是**——这是做成全局预算的前提 |
| 会不会在轮廓处失手 | 会（轮廓处面积小但误差大） | **不会**（Hoppe 图 13：球体细化集中在轮廓） |

**"能不能相加"是分水岭。** 只有误差可以跨物体求和，所以只有误差能拿来做"总预算"；面积和距离只能逐物体设阈值。

> **2026-11-08 修正（重要）："可加"与"可比"是两件事，本页此前把它们混成了一句。**
>
> 读 [[Garland 1997 — Surface Simplification Using Quadric Error Metrics|Garland–Heckbert 1997]] 之后必须补这一刀：QEM 的 $v^\top Qv$ 是**世界空间平方距离和**，它**可加**（同一物体的历史平面能一路累加进一个 4×4 矩阵），但**跨物体不可比**——一栋楼允许 2 cm 误差与一把刀允许 2 cm 误差，在画面上差了两个数量级。
>
> 所以严格的分层是：
>
> | 层 | 量 | 可加 | 可比 |
> |---|---|---|---|
> | 造表示（离线） | 世界空间平方距离（QEM） | ✅ 同一物体内 | ❌ 跨物体 / 跨距离 |
> | 发配额（每帧） | 屏幕空间像素误差（τ） | ✅ | ✅ |
> | 粗分配（Clark 式） | 屏幕占比 / 距离 | ❌ | ⚠️ 只按经验 |
>
> **"可加"是能塞进堆里、能在任意时刻停下来的条件；"可比"是能做总预算的条件。** 前者 1997 年就有了，后者要等到把误差投影到屏幕。**这也解释了为什么自动 LOD 的 QEM 误差不能直接抄进预算表——它缺的是"投影"这一步，不是"加法"。**

## 网格化侧的 LOD：ε 是"特征相对"的旋钮（2026-11-17 补）

本页前面所有讨论都假设"更粗的那一级"是一个**已有表示**（网格链 / 簇层级 / splat 集）。还有一类 LOD 是**现生成**的：从体数据 / SDF 现场提取网格，而"多粗"由一个参数控制。

[[2026-11-17-Ohrhallinger — FOMOS Feature-Oriented Meshing of SDFs|FOMOS 2026]] 给的正是这样一个参数：**$\varepsilon$**，含义是"采样间距 ÷ 局部特征尺寸"（$\varepsilon_t=r_t/\widehat{\mathrm{lfs}}$，超过阈值就加密）。它的性质与本页的判据演化完全吻合：

| | 绝对量（网格步长 / 面数） | **相对量（$\varepsilon$）** |
|---|---|---|
| 换一个资产 | 阈值要重调 | **不用调**（"每个特征上几个三角形"不变） |
| 大物体 vs 小物体 | 同一个步长差两个数量级 | 一致 |
| 薄结构 | 需要单独定规则 | 自动（lfs 吃到了厚度） |
| 档间可比性 | 差（"高模/低模"黑箱） | **好**（每档的画质退化成比例） |

**这条可以直接抄**：同一份 SDF，一列 $\varepsilon$（比如 0.1 / 0.2 / 0.4 / 0.8）就是一条 LOD 链，而且**每一档的误差都能被 $\varepsilon'=\frac{(1+\kappa)\tilde\varepsilon}{1-(1+\kappa)\tilde\varepsilon}$ 折算**（FOMOS Theorem 1）——**这是本页"判据必须相对某个量"这条结论在"现生成"这一侧的第一个实例**。

另有一条工程细节值得记：FOMOS 的即时预览是**把中轴稀疏采样**（每 $k$ 个 cell 一个点）而网格仍用完整场——$k$ 从 1 到 32，$10240^3$ 的 TSDF 从 8.8 小时降到 **3.7 秒**。**估密度的量可以比被密化的对象便宜得多**，这与"LOD 的判据可以比被 LOD 的物体便宜得多"是同一个道理。

## 最后一层有多低：LOD 链缺一个下界（2026-11-18 补）

本页从头到尾在讲"**每帧挑哪一层**"与"**每层放什么**"。但有一条前提一直没写下来：**最后一层最低能做到多少。**

这看起来是个工程问题（"你多给点预算不就行了"），其实不是。[[2026-11-18-Wang — RemeshingAgent Iterative Agent for Repair-Based Decimation|RemeshingAgent 2026]] 把它写成了一条能算的式子：

$$F_{\min}\asymp\max\Big(c_1A_{\text{curv}}/\varepsilon_{\text{abs}},\ c_2A_{\text{crease}}/\sqrt{\varepsilon_{\text{abs}}},\ 4n_{\text{sig}},\ c_4g\Big)$$

**三个不同的 $\varepsilon$ 指数（$-1$、$-1/2$、$0$）让这个分解可辨识**——也就是说，你能从实测曲线里判断"现在哪一项在主导"。这在 LOD 语境里就是下面这张表：

| 主导项 | 判据（怎么估） | "再降一档"会发生什么 |
|---|---|---|
| 曲率项 $\propto\varepsilon^{-1}$ | 曲面积分 $\int\sqrt{\lvert K\rvert}\,dA$ ÷ 目标边长 | 平滑地变糙，**正常降档** |
| 折痕项 $\propto\varepsilon^{-1/2}$ | 硬边总长 ÷ $\sqrt\varepsilon$ | 硬边先圆掉，**可接受** |
| **分量项 $4n_{\text{sig}}$** | **数连通分量**（30 秒） | **掉件**——不是变糙，是少了一个东西 |
| 亏格项 $c_4g$ | 数洞 | 洞被填死 |

**这就是"自动 LOD 把栏杆删了"的定量解释**，也是本页此前所有判据都漏掉的一类失效：**其他判据（屏幕误差、τ、像素覆盖）都在问"这一层够不够像"，没有一个在问"这一层还剩几件"。**

> **给 LOD 链补的第三条判据（前两条是"换哪层"与"层里放什么"）**：
> **"最低那一层的面数，够不够付它自己的件数？"** —— $4n_{\text{sig}}$ 是硬地板。
> 不够时，**唯一的解法是把件数降下来**（生成时就要求连通 / 导入时清洗焊接），而不是给更多面。

**这条判据与"可合并性"是同一族的两个前置条件**：那一节问"这一层能不能被造出来"，这一节问"造出来的这一层能不能成立"。**两者都不属于"挑选"，都属于"存在性"。**

**顺带一个反向用途**：城市级 HLOD 把多栋楼合成一个代理时，$n_{\text{sig}}$ 会**先涨后降**（每栋楼各付各的 4 个面，合成之后才可能共享）。**所以"合并的收益"可以直接估成 $4\Delta n_{\text{sig}}$**——这比拿合并前后的面数比要准，因为面数里混着曲率项那部分。

## 可合并性：LOD 链的第三个前提（2026-11-09 补）

本节标题里的"表示从哪来"这一栏，一直隐含一个假设：**更粗的那一级能造出来**。今天才看清这是个**可检验的条件**，不是天经地义。

LOD 链实际上要三个前提，前两个已被反复讨论，第三个此前从未被单独拎出来：

| 前提 | 问什么 | 谁给的 | 缺了会怎样 |
|---|---|---|---|
| **① 误差可加** | 能不能排优先级、能不能随时停 | [[Garland 1997 — Surface Simplification Using Quadric Error Metrics\|Garland–Heckbert 1997]]（二次型系数） | 只能"跑完为止"，不能按预算截断 |
| **② 误差可比** | 能不能做跨物体的总预算 | [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes\|Hoppe 1997]]（投到屏幕像素） | 只能逐物体设阈值 |
| **③ 合并可逆** | **能不能从合并前的统计量反解出合并后的参数** | [[2026-11-09-Franke — Hierarchical Incremental Beta Splatting for Online Reconstruction\|HIBS 2026]]（$\kappa\leftrightarrow\beta$ 双射） | 只能"平均"，而平均会把形状糊掉 |

**③ 的判据很干脆：合并时能算的是"矩"（质量、协方差、峰度），能要的是"参数"（位置、形状、不透明度）。如果"矩 → 参数"存在且唯一，合并就是"算矩 → 反解"，无损；如果不存在（多对一、或不可解），就只能近似，误差无处安放。**

三个例子，正好覆盖三种情况：

| 表示 | 合并时能算什么 | 参数能反解吗 | 结果 |
|---|---|---|---|
| 网格（QEM） | 二次型系数（可加） | 位置 ✅（解 3×3）／**属性 ❌**（平均不可逆） | 几何保得住、**属性只能拍权重** |
| 高斯 | 质量 / 协方差 | ✅ 全可解（且 KL 与矩匹配等价） | 合并干净 |
| **beta 核** | 质量 / 协方差 / **峰度** | ✅ **$\beta=\frac{15}{15-\kappa}-3.5$** | 合并保形（图 5 右列） |

> **反例最值钱**：[[2026-11-09-Tang — T2-Splat Adaptive Topology Mesh Splatting with Texture Residuals|T2-Splat]] 的属性合并不满足 ③（式 10 是不透明度加权平均），所以它加**色差罚项**去调小汇率——但那是"价格"，不是"能力"。它真正绕开 ③ 的办法是**让属性不住在要被合并的元素上**（每面纹理，拓扑塌了纹理重新长）。**这不是解决不可逆，是取消合并。**
>
> **所以"解耦"与"可合并"是同一个问题的两条出口**：要么别合并（把属性搬走），要么让合并可逆（给表示配一个可逆签名）。**两条都不走，就只剩平均 + 罚项。**

## 纹理侧：判据是算出来的，不是估出来的（2026-11-11 补）

本页前面所有"判据"都在几何侧，而几何侧的判据**永远带一个估计**：Hoppe 要把偏差空间投影到屏幕（估）、虚拟几何要每簇给误差界（保守估）、GS 要把协方差投影到像素（估）。**纹理侧从 1983 年起就没有这个问题**——因为脚印的尺寸直接由 screen→UV 的雅可比算出来：

$$\sigma_{\min}=\sqrt{\lambda_{\min}(JJ^\top)},\qquad \sigma_{\max}=\sqrt{\lambda_{\max}(JJ^\top)},\qquad \text{方向}=\text{主特征向量}$$

**一个可以解析算出来的判据，改变的不是精度，是这一门技术史的重心。** 一旦"该多细"不用猜，剩下的进步就只能来自**表示与采样**——所以纹理侧四十年全在改"怎么把这一块积成一个值"，而几何侧四十年全在改"怎么把误差估准"。

| | 判据从哪来 | 四十年在改什么 | 代表节点 |
|---|---|---|---|
| **几何侧** | **估计**（投影、包围、误差界） | **判据**：面积 → 屏幕像素 → 每簇误差界 | Clark 1976 / Hoppe 1997 / 虚拟几何 |
| **纹理侧** | **解析**（UV 雅可比） | **表示与采样**：方形层 → 椭圆脚印 → 解码器条件 | [[Williams 1983 — Pyramidal Parametrics\|Williams 1983]] / EWA 1989 / 硬件 AF / [[2026-11-11-Fujieda — Explicit LOD-Conditioned Anisotropic Filtering for Neural Texture Compression\|AF-NTC 2026]] |

**这条对照能解释一个此前看着奇怪的现象**：[[2026-11-11-Fujieda — Explicit LOD-Conditioned Anisotropic Filtering for Neural Texture Compression|AF-NTC]] 从头到尾没有"LOD 选择"这个动作——脚印的三个量是**输入**，不是**决策**。**当判据可以被算出来时，"选哪一层"就退化成"代入公式"。**

> **一个可搬走的推论**：**越是能被算准的判据，越不该被当成"决策"来做**。凡是系统里出现"我们要不要细化这一块"这种启发式，先问一句：**这个量是估的，还是算的？** 能算的就去算，省下的复杂度可以全部投到表示上。

另有一处历史事实要在这里记下来：Williams 1983 的 §5 把**同一套金字塔**用在**顶点坐标**上（64×64 → 8×8 的人脸网格），标题就叫 *Levels of Detail in Surface Representation*。**所以本页的源头不是一条（Clark 1976），是两条平行的（Clark 1976 / Williams 1983），两篇互不引用。** 见 [[Williams 1983 — Pyramidal Parametrics|Williams 1983]] 图 3。

### 一条 mip 链必须被当成一个整体来压（2026-12-10 补）

本页把 mip 讲成"多份表示、每帧挑一份"，但**存储侧它不是多份，是一份**——因为层与层之间是同一张图的不同频段，冗余最大的一对邻居恰好是相邻两层。所以三十年来所有格式在这一点上做的是同一件事：**跨层共享压缩**。

| 年份 | 实现 | 怎么共享 |
|---|---|---|
| 1996 | [[Beers 1996 — Rendering from Compressed Textures\|Beers 1996]] | **扩展码字**：$4\times4$ / $2\times2$ / $1\times1$ 三段拼成一个码字，**一个索引同时选中三层** |
| 2023 | NV–NTC | 一组共享特征网格联合压缩材质通道与 mip 0–3 |
| 2019± | Oodle Texture + Kraken | 把四层放在一起做 RDO + 无损压缩 |
| 2026 | [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression\|Ye 2026]] | 沿用 NV–NTC：一次训练覆盖 mip 0–3（"它们占了一条链的绝大部分存储"） |

**三次独立实现、三个完全不同的格式族，同一个动作。** 这是本库能验证的最长的一条不变量。

> **判据**：任何"多分辨率表示"在**存储**上都不该按层独立编码——**按层独立，等于把最大的一笔冗余主动扔掉**。反过来，这也解释了为什么 mip 链的存储只要 4/3 而不是 2：**相邻层本来就可以互相预测**（见 [[Texture Compression]]）。

## Important Papers

| 论文 | 角色 |
|---|---|
| [[Clark — Hierarchical Geometric Models for Visible Surface Algorithms (1976)\|Clark 1976]] | 起源：层级 + 按屏幕占比变细节 + working set |
| [[Williams 1983 — Pyramidal Parametrics\|Williams 1983]] | **平行的第二个起源（纹理侧）**：金字塔 + $(U,V,D)$ + 层间插值；判据是**解析可算**的脚印；§5 说明同一套机器也能装顶点坐标 |
| Hoppe 1996 *Progressive Meshes* | 表示：一个网格 = 一串 vsplit，连续分辨率 |
| [[Garland 1997 — Surface Simplification Using Quadric Error Metrics\|Garland 1997]] | **造表示**：二次误差（世界空间平方距离）+ 塌陷序列；**"误差可加"的最早一版** |
| [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes\|Hoppe 1997]] | **判据**：屏幕空间几何误差 + 增量细化 + 控制器 |
| [[2026-10-02-Budgeted-GS — Real-Time Large-Scale Gaussian Splatting via Factoring LOD\|Budgeted-GS 2026]] | GS 线：误差 ∝ N^(−1/2)，把 LOD 写成预算曲线 |
| [[2026-10-21-Beche — KoalaGS Complexity-Aware Continuous Level of Detail for Gaussian Splatting\|KoalaGS 2026]] | GS 线：复杂度感知的连续 LOD |
| [[2026-11-05-Fujieda — Patch-Based Generalized Neural Texture Upscaling\|Fujieda 2026]] | 纹理线：把"层级存不存在"也交给采样时刻 |
| [[2026-11-09-Franke — Hierarchical Incremental Beta Splatting for Online Reconstruction\|HIBS 2026]] | **合并能力**：闭式矩匹配 + 峰度反解 ⇒ 父级保形；紧支撑核上 KL 不适用 |
| [[2026-11-09-Tang — T2-Splat Adaptive Topology Mesh Splatting with Texture Residuals\|T2-Splat 2026]] | **合并的绕道**：属性搬出顶点，拓扑自由塌陷 |
| [[2026-11-18-Wang — RemeshingAgent Iterative Agent for Repair-Based Decimation\|RemeshingAgent 2026]] | **下界**：最后一层的面数下限 $F_{\min}$ 与分量项 $4n_{\text{sig}}$。**第一次给出"这一层能不能成立"的判据**（此前只有"够不够像"） |

## Related Concepts

- **[[Texture Filtering]]** —— **纹理侧的下一层**：本页管"挑哪一层"，那一页管"这一层里怎么积"（脚印 / 核 / 支付方式）。两页共用 Williams 1983 作源头，但**决定频率差三个数量级**（每帧每物体 vs 每像素），不能合并。
- **[[Mesh Simplification]]** —— **上游**：本页的"表示"那一栏由它供给（K 份怎么造、属性与边界怎么保）
- **[[Scalability and Quality Tiers]]** —— 全局档位；与本页是"粗/细两个时间尺度"的分工
- **[[Budget Units]]** —— LOD 是"把配额单位从资产换到消费点"的最大一支
- **[[Streaming]]** —— working set 的另一半：LOD 决定"画多少"，streaming 决定"驻留多少"
- **[[GPU-Driven Rendering]]** —— 判据逐簇求值之后，决策权从 CPU 搬到 GPU
- **[[Overdraw]]** —— 同一件事在像素维度的镜像：按覆盖分配，而不是按物体分配
- **[[Amortization Gap]]** —— **同构但不同轴**：LOD 是"按距离摊销精度"，缺口长在**切换那一帧**（pop）与**最紧那一档**；那一页讲的是"按实例摊销模型"，缺口长在**训练分布没覆盖的地方**。两者共享同一条工程判断：**缺口要么在打包时付一次，要么在运行时用补丁补，不能靠"把模型做大"消掉**
- **[[Gaussian Splatting]]** —— 2026 年 LOD 最活跃的战场（三个节点）
- **[[Subset Selection]]** —— **本页判据的隐含前提**：本页的"误差"是**逐个元素算的标量**（逐顶点偏差 / 逐簇误差界 / 逐 splat 投影），隐含"一个元素的价值与还剩谁无关"。那一页列出这个前提在什么条件下失效（预算越紧越失效），并给出三条替代解法。**读本页的"判据的质量"一节时配着看。**

## Technologies

- **虚拟几何（Nanite 类）**：簇层级 + 每簇误差界 + GPU 剔除；把 1997 的逐顶点决策换成逐簇，换来的是"纯 GPU 路径"与"簇大小"这个新旋钮。
- **虚拟纹理 / mip**：纹理侧的经典 LOD；判据是屏幕空间 texel 密度。**层内怎么积、脚印为什么是椭圆、各向异性倍数买的是什么——见 [[Texture Filtering]]。**
- **纹理上采样（2026）**：把 mip 的"预存层级"也去掉，改为采样时前向一次小 MLP。

## Game Applications

1. **关卡预算表应该按"每帧分配"写，不是按"每档总量"写。** 五维表现在管的是上限（≤3000 粒子 / ≤N 盏灯），LOD 的语言是"这一帧往哪里倾斜"。两者可以并存：**上限是硬的，倾斜策略是软的。**
2. **"同屏粒子数"这一维其实已经有 LOD 语义了**——距离剔除、重要性分级就是它的 LOD；只是判据用的是距离而不是像素误差。
3. **判断一个 LOD 系统是否成熟，看它有没有控制器**：只有阈值没有反馈环的，视角一转就会抖。

## Personal Knowledge

- **机制层 Easy**：离散 LOD 链、mip、距离剔除——日常工作，不复述。
- **判据层 Normal**：① **误差 vs 代理量的区别**（"能不能相加"是分水岭）；② **τ 是控制变量不是常量**（这条最值钱，也最容易被标题误导——标题写 frame rate，正文调 face count）；③ **三条路线在今天的引擎里并存**，不是替代关系。

## Learning Gap

- **"误差可加"这条在 GS 与虚拟几何里怎么落地**：Hoppe 的偏差空间是逐顶点的标量，GS 的误差是逐 splat 的协方差投影，两者如何合成一个场景级预算，库内三篇 GS-LOD 论文各给了一部分，但没有一篇给完整的可加性证明。
- **控制器设计**：除了 Hoppe 的乘法式比例控制，还有别的形态吗？（REACT 的迟滞缓冲是一种；纹理上采样那篇没有。）
- **纹理侧的判据虽可解析算，但"脚印分布"从未被统计过**（2026-11-11 新增）：$\text{stretch}=\sigma_{\max}/\sigma_{\min}$ 的 P95 落在 2 还是 12，直接决定各向异性倍数该给几倍。库内 0 条实测，所有"16× 有必要吗"的讨论都是经验。
- **"逐元素误差"在极紧预算下会不会失效，本页从未问过**（2026-11-25 新增）。库内所有 LOD 判据都是"给每个候选算一个标量再排序"。[[2026-11-25-Jeong — LMnOP Pruning 3DGS via Leave-Many-Out Importance|LMnOP]] 在 3DGS 上测出：**同一分数的两个元素，剪后重要性差 3.0–6.8 倍**——如果这条在 LOD 选择上同样成立，那么"最紧的那一档 LOD"用逐元素判据选出来的，可能系统性地删掉"单独看都冗余、一起看是承重墙"的东西。**库内 0 条实测，这是一个可以在一周内做掉的实验**（拿一个 LOD 链，在最紧档比较"逐元素选" vs "多阶段重选"的轮廓差）。

## Next Step

1. 拿一个自己的场景，**把"同屏粒子数 ≤3000"改写成"每帧像素覆盖上限"**，看排序是否变化（这是 [[Budget Units]] 挂着的动作 ②）；
2. 读 [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes|Hoppe 1997]] 的 §5（regulation + amortization）——**这是全篇唯一讲"怎么让它不抖"的部分**，也是今天三篇里唯一给出完整控制器的地方。

## Notes

- 建页依据：全库 99 个文件、363 处提到 LOD/Level of Detail，**零个概念页**；三篇 GS-LOD 论文与 Clark 1976 各自只覆盖一段。
- 与 [[Scalability and Quality Tiers]] 的边界：那一页讲"档位怎么划"，本页讲"档内怎么分配"。两者共用 Clark 1976 作为上游依据，但不合并——**合并会让"决定频率"这个关键区分消失**。
- 2026-11-07 建页，同日由 [[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes|Hoppe 1997]] 补齐 1976→2020s 的中段。
- **2026-11-11 补纹理侧一线**：[[Williams 1983 — Pyramidal Parametrics|Williams 1983]] 进时间线与 Important Papers，并新增「纹理侧：判据是算出来的」一节。**这次补的不是"又一篇经典"，是本页此前隐含的一个错误**——原页把 Clark 1976 当唯一起源、把 mip 当"纹理侧的经典 LOD"一句带过；实际上 Williams 1983 §5 就在做几何 LOD，两篇互不引用。同时把"层内怎么积"外链到新建的 [[Texture Filtering]]。
