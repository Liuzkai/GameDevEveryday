---
type: concept
title: "Gaussian Splatting"
user_level: Easy
tags: [rendering, 3d-representation, radiance-fields]
---

# Gaussian Splatting

## Definition

用大量**显式 3D 高斯椭球**作为场景表示，通过可微光栅化（splatting）实现高质量新视角合成。2023 年提出后迅速成为神经渲染领域最主流的显式表示。

## Core Principle

- 场景 = 一堆带位置、协方差（形状）、不透明度、颜色（通常用球谐表示视角相关颜色）的高斯
- 渲染 = 把高斯投影到屏幕 → 按深度排序 → alpha 混合
- 训练 = 可微光栅化 + 梯度下降 + 自适应密度控制（分裂/克隆/剪枝）

## Prerequisites

- [[Neural Rendering]]
- 协方差与椭球（线性代数）
- [[Differentiable Rendering]]
- Alpha blending / 半透明排序 → [[Overdraw]]（**每像素几十~几百层 ⇒ 它是 GS 的第一成本项**）

## Evolution

```
NeRF（隐式 MLP + volume rendering，慢）
        ↓
3D Gaussian Splatting（显式基元 + 可微光栅化，实时）
        ↓
工程化深水区（2026）：
  · 收敛速度 → 结构感知密集化（SADGS）
  · 重建质量 → 视频扩散先验（VidSplat）、物理+光学混合（GauSmoke）
  · 规模 → 光场显示（CoherentRaster）、4D 不确定性（GraphiXS）、
           语义抠资产（LangSplatV2）+ 稀疏体素（fVDB）
  · 渲染管线 → 随机光栅化（取消排序与混合）+ 时域神经去噪 ★ 2026-09-24 入库
       → 随机透明"混合路由"（fragment ⊕ primitive 按成本分拣）+ 跨场景重建 + 移动端 NPU ★ 2026-10-01 入库
  · 规模与预算 → **Factoring LOD（post-hoc 因子树 + 部署时单参数预算）+ 容量下限（Zador 律）** ★ 2026-10-05 入库
        ↓
成为生成式世界模型的原生输出格式
```

**4DGS 的三条表示路线（2026-10-28 补，随 GaussianSpline 入库）**——动态场景里"每帧一组参数"是默认值，但有三种方式绕开它：

| 路线 | 时间分辨率由什么决定 | 代表 | 代价 |
|---|---|---|---|
| 每帧独立状态 | **帧率** | Dynamic 3D Gaussians（per-timestep 优化 + 局部刚性） | 存储 ∝ 帧数 |
| 神经变形场 | MLP 的隐式光滑性 | Deformable 3DGS / SC-GS / GauFRe | 渲染时每高斯过一次 MLP |
| 结构化时空分解 | 体素/平面的**预设**分辨率 | 4DGS / 4K4D / K-Planes | 分辨率是全局超参 |
| **显式轨迹** | 多项式阶数 / 分段数 / **段宽** | STG / Gaussian-Flow / SplineGS → **[[2026-10-26-Yachil — GaussianSpline Adaptive Bezier Splines for 4D Gaussian Splatting\|GaussianSpline]]** | 局部控制强，但无空间耦合（每高斯独立轨迹） |

第四行内部的演化才是重点：**多项式（全局）→ 均匀分段（全局段数）→ 可学段宽（每高斯每段）**。而 [[2026-10-26-Yachil — GaussianSpline Adaptive Bezier Splines for 4D Gaussian Splatting|GaussianSpline]] 的消融给出一句可以直接搬走的判据：**段数从 2 加到 4 没有收益（31.61 ≤ 32.08 dB），把段放对位置值 +0.37~+0.91 dB**——**时间轴的分配方式比分配额度重要**。这与库内"分配四端"（生成/生长/保留/执行）是同一条规律换了一条轴。


**2026 年的关键信号**：SIGGRAPH 2026 Workshop 直接宣布 3DGS 已经成熟为**生成式世界模型的原生输出格式**。"世界模型生成 → 3DGS 表示 → 可交互世界"被行业默认为一条已成立的流水线。

### 原语本体：形状、核与容量（2026-10-29 补，随 Surface Splatting 2001 + Hexels 入库）

这条线此前在本页里只被当成"表示"讨论，其实底下还有一层——**"一个原语是什么"**。补上两个端点后就完整了：

| 年代 | 原语 | 支撑域形状 | 形状从哪来 | 原语内能表达多少 |
|---|---|---|---|---|
| 2000 | Surfels | 圆/椭圆 | 几何（法向） | 一个色 |
| **2001** | **[[Zwicker — Surface Splatting (2001)\|Surface Splatting]]** | **椭圆（EWA）** | **推导**（雅可比 $J$ 决定各向异性，$+I$ 决定带限） | 一个色 |
| 2023 | 3DGS | 椭圆（可学协方差） | 推导 + 学习 | 一个色 + 视角相关 SH |
| 2024 | 2DGS | 面元（仍是椭圆） | 同上 | 同上 |
| 2025 | Triangle / Mesh Splatting | 三角形 | **选**（多边形铺砌） | 顶点插值 |
| **2026** | **[[2026-11-19-Zoomers — ATS Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals\|ATS]]** | **三角形（窗口 $u^\sigma$）** | **选** | 顶点插值 + **窗口函数（幂次）** |
| **2026** | **[[2026-10-27-Kaushik — Hexels Compact Hexagonal Primitives for Scene Rendering\|Hexels]]** | **六边形（软边）** | **选**（等周长下面积最大） | **一阶线性色场** |
| **2026** | **[[2026-11-11-Shramko — Spaghetti Splatting Differentiating Curvilinear Dirac Masses via Convolution\|Spaghetti Splatting]]** | **线段 / 折线（1 维）** | **学**（端点 + 长度） | 一个色 + **连通性（端点、拓扑）** |

**三件事必须分清**（混了就会得出错的结论）：

1. **核的形状**：3DGS 的 $\Sigma'=JW\Sigma W^\top J^\top$ 与 Surface Splatting 的 $JV_kJ^\top$ **是同一个式子**；差别只在低通项——EWA 是严格推导出的 $+I$（像素面积），3DGS 用 $+0.3I$ 的膨胀近似，Hexels 干脆省掉。**每省一次，minification 的保证就少一层。**
2. **原语的容量**：从"一个色"到"一阶色场"，改的是**一个原语能代表多少**。Hexels 的消融给出一个反直觉结论——**形状与容量互相替代，不是相加**（平滑目标上，31.33 → +3.80 加颜色场 / +4.29 换形状，但两者一起只有 37.07 而非 39.42）。
3. **覆盖次数**：Hexels 的 overdraw 从 **10.47 → 2.48 blends/px**，而这一项**与颜色场几乎无关**——它是纯形状效应。**颜色场买"表达量"，六边形买"覆盖次数"，这是两笔账。**

**对预算的直接意义**：GS 的预算表通常只有"高斯个数"一列。补上这两列后，"同预算"才有定义——**同原语数、同模型内存、同训练显存、同渲染 FPS 是四个不同的预算**，Hexels 那篇里 2DGS 对 3DGS 的差距就从 −2.64 dB 变到 −1.73 dB，**只因为分母换了**。

### 第三条被忽略的轴：原语在像素内是不是常数（2026-11-19 补，随 ATS 入库）

上面两列（形状、容量）都在**原语内部**做文章。还有一条轴在**原语外部**：**这个原语在一个像素的覆盖面积上，贡献是不是常数？**

- 3DGS 与 Surface Splatting 都是**常数**（一个原语一个色）⇒ 像素值 = 覆盖率 × 颜色 ⇒ [[Catmull 1978 — A Hidden-Surface Algorithm with Anti-Aliasing|Catmull 1978]] 的"面积 × 颜色"直接可用。
- Triangle Splatting 的窗口是 $I(p)=\mathrm{ReLU}(-\phi(p)/r)^\sigma$（$\phi$ 是到最近边的距离）⇒ **在三角形内部就是一个函数** ⇒ 面积不够，必须真的求 $\iint u^\sigma\,dA$。
- [[2026-11-19-Zoomers — ATS Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals|ATS]] 给出闭式：角平分线把三角形切成三块（每块里窗口只依赖一条边）→ 换坐标 → Green 定理折成"每条边一项"。

**两条推论**：

1. **"抗锯齿"在 splat 类表示里不是后处理，是原语定义的一部分**。窗口选成什么形状，直接决定积分有没有闭式；选成高斯就没有（Analytic-Splatting 只能近似），选成"到边的幂"就有。
2. **它顺带改了一个剔除判据**。原始实现剔除"内切半径 < 1 像素"的三角形——在 1/8 分辨率下这等于**把整个场景删掉**（PSNR 27.2 → 18.0 dB）。ATS 换成"整块三角形的积分都到不了 alpha 阈值才剔"，因为任何像素的积分都不超过整块积分，这条剔除是**可证视觉无损**的。**同一件事，从启发式变成上界。**

**代价**：精确积分比点采样慢 2.5–2.6×（202→81 FPS @训练分辨率、69→27 @1/8），且 PSNR 多数时候仍输给 2×2 超采样——因为剩下那一项误差（**每像素一个标量 alpha**）比采样误差更主导。参 [[Anti-Aliasing]]。

### 支撑与核：两个正交轴（2026-11-11 补，随 Spaghetti Splatting 入库）

上面那张表列的是"形状"，但没回答一个问题：**到底在变的是哪一维？**

[[2026-11-11-Shramko — Spaghetti Splatting Differentiating Curvilinear Dirac Masses via Convolution|Spaghetti Splatting]] 把整族方法压成一行目标函数，答案就浮出来了：

$$\mathcal L_2=\sum_c\Big\|I_c-R_c\big(\textstyle\sum_i \delta_i\circledast k_i\big)\Big\|^2$$

$\delta_i$ 是基元的**狄拉克测度**（支撑），$k_i$ 是**核**。**两个下标 = 两条正交的推广轴**：

- **核轴**：高斯 → Beta（紧支撑）→ 各向异性 Beta → 学生 t（重尾）
- **支撑轴**：点（0 维）→ 线段/折线（1 维）→ 三角形/凸体/六边形（2 维）→ 体（3 维）

**支撑的维数决定三件事**，而这三件事此前在本页是混着讲的：

| 支撑维数 | 例子 | 沿光线积分要什么 | "连通性"是免费的吗 |
|---|---|---|---|
| **0 维（点）** | 3DGS / DBS / Hexels | 一维正态的 CDF | ❌ 点云没有拓扑，要额外重建才能解算 |
| **1 维（线/曲线）** | Spaghetti 2026 | **`erf`（一维）** | ✅ 天生有端点，合并只是让它更长 |
| **2 维（面）** | Triangle / Mesh Splatting | **Owen's T（二维）** | 有边界，但边界要单独处理 |

1. **维数决定"哪个基元能被实时可微地渲染"。** 曲线比三角形**便宜**——多边形的高斯卷积要 Owen's T（二维正态在凸多边形上的积分），线段只要 `erf`。**这是维数带来的便宜，不是实现技巧。** 选基元时该先问"它沿光线的积分要几维特殊函数"。
2. **维数决定连通性。** 点没有拓扑，所以点云必须做连通重建（聚类 / 骨架化）才能进物理解算；线段天生连通。**这就是为什么"毛发"这一类几何用点表示永远别扭**——它需要的不是更多点，是"一条线就是一个东西"。
3. **过计数不是几何问题，是合成方式问题。** 密度是测度、可加 ⇒ 相邻段在接头处不会算两遍；alpha 叠加不可加 ⇒ 必然过计数。Spaghetti 的"细分一段线段，图像完全不变"就是这条的直接推论。**做粒子系统的同一笔账：重叠处发亮的根因是 alpha 叠加，不是粒子太密。**


## Related Concepts

- [[Neural Rendering]]
- [[Differentiable Rendering]]
- [[Radiant Foam]] —— **反方向的分支**：不 splat，用不重叠的多面体 + 光线追踪。判据是"要不要一条射线真的走进去"（见排序线第 8 节点的第二条解法）
- [[Radiance Fields]]
- [[Texture Filtering]] —— **同一个数学在反方向上的实例**：纹理的"脚印"是"像素盖住多少 texel"，GS 的"协方差"是"splat 盖住多少像素"；Mip-Splatting 的 2D/3D 滤波就是 GS 的 mip。
- [[Subset Selection]] —— 母题页：本页的剪枝线是它最大的应用场；那一页讲"独立打分什么时候失效"，本页提供两条最硬的证据（3.0× / 6.8×）。
- [[Amortization Gap]] —— **存的那一端（SplatTok）的判据来源**：编码器摊销在 9101 个场景上，剩下 4–10% 的码位移值 8 dB；**缺口长在"训练没覆盖的地方"，不在模型容量里**。

## Game Applications

- 场景/资产捕获与重建
- VR 照片级写实
- 开放世界重建（[[Open World Reconstruction]]）

## Important Papers

- [[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|Kim 2026 — InstantGS]] —— **训练成本线的收口节点（亚秒）**：基座 + evidence-guided density control（$3\times3\times3$ 探针晶格生子 + Adam 二阶矩 $\Delta L_i\approx\tfrac12 v_i/(1-o_i)^2$ 剪枝，**零额外渲染**）+ 整条训练循环的 GPU-native 重设计（CUDA graphs / 去每迭代同步 / 多视角一次前向反向 / MX 精度）；M360 **0.60 s** / T&T 0.53 s / DB 0.31 s（vs 3DGS 960–2900×、vs LiteGS 49–66×）；idle 2875→4 ms、L2 流量 34.93→0.48 TB
- [[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|Pentapati 2026 — SplatTok]] —— **存的那一端的换范式节点**：不编码图元、编码场景潜码，解码器重新合成 ⇒ 码长与图元数脱钩；无训练图像时同 PSNR 下小 FCGS **4–6.5×**，有训练图像时小 HAC++ **13–41%**；**且 Table 6 显示邻居上下文只值 0.4%** ★ 2026-11-26
- [[TileGS — Tile-Local Depth Binning for Gaussian Splatting Rasterization]]
- [[2026-09-22-Stochastic GS Denoising — Ultra-fast Neural Inference for Stochastic Gaussian Splatting Denoising]] —— **"排序瓶颈"的第四条路线（取消式）**：随机光栅化 + 时域神经去噪；全管线 2.1×、去噪 +1 ms 常数（与 TileGS 构成同题两端）★ 2026-09-24
- [[2026-09-29-Gaussian Stippling — Efficient Sorting-Free 3D Gaussian Rendering]] —— **随机透明家族第二代（⑤）**：fragment / primitive 双流按成本路由 + 跨场景时空重建 + 移动端 NPU 全管线（92.6 FPS 裸渲染 / 73.2 FPS 含重建 @540p）；直接吃**未修改** 3DGS 资产；1080p 达 2.3–2.7× 标准 3DGS 吞吐 ★ 2026-10-01
- [[Inverse Rendering for Modeling with Line Primitives]]（对比：显式线段 vs 体积基元）
- [[2026-11-11-Shramko — Spaghetti Splatting Differentiating Curvilinear Dirac Masses via Convolution|Spaghetti Splatting]] —— **基元轴的"1 维支撑"（新维度）**：把整族写成 $\sum_i\delta_i\circledast k_i$（核 × 支撑），把点换成长度可学的线段再连成折线；高斯卷积线段的射线积分有**闭式 `erf`**（三角形要 Owen's T）；点 = 零长曲线 ⇒ **严格超集**；毛发 +2.7 dB / F1@2mm +14.3，泛化场景只 +0.03~0.16 dB（= 打平），且**"结构"在 PSNR 上是负收益**（去掉合并 33.59 > 完整 33.54，收益在连通分量 1.00→3.50）★ 2026-11-11
- [[2026-10-02-Budgeted-GS — Real-Time Large-Scale Gaussian Splatting via Factoring LOD]] —— **LOD/预算线开线**：容量下限（误差 ∝ N⁻¹ᐟ²）+ 因子树（矩匹配聚合 119×）+ 单参数 c 扫连续内存-质量曲线；官方城市数据 71 fps @1080p 全 SH（vs Octree-GS 11.5 fps）；**"LOD 分层是比压缩率更本质的资产属性"（同内存 -2.12 vs 随机 -7.08 dB）** ★ 2026-10-05
- [[2026-10-08-PCAsplat — Gaussian Splatting with Local PCA Regularization|PCAsplat]] —— **几何质量线（新）**：可微局部 PCA 正则（作用在中心邻域、**视角无关**）修复 floaters——"看不见的高斯也有监督"；特征值谱正则（表面化 + 各向同性切向）+ 法线对齐；DTU/T&T 上表面质量提升、**下游（点云分割 / Poisson 重建）免修直用** ★ 2026-10-10
- [[2026-10-09-Efficient Confidence-Aware Densification for 3DGS|Efficient Confidence-Aware Densification for 3DGS]] —— **分配四端之"生长端"（密度控制）**：3DGS-MCMC 的"不透明度驱动"→"误差驱动"（梯度排名 × 低置信度加权采样 + 贡献度重定位）；24 场景 100k–2M 全预算超 MCMC；**"预算跟着缺口走，不跟着现状走"** ★ 2026-10-13
- [[2026-10-09-Make It Flow — Animating Water in 3D Gaussian Splatting Scenes|Make It Flow]] —— **场景动态化（"注入派"）**：静态 3DGS 的流体动效注入（光流 → 3D 欧拉运动场 → cinemagraph 式对称变形）；"三不"（无捕获/无重训/无模拟）+ 2 MB 可携带运动场 + 实时循环 ★ 2026-10-13
- [[2026-10-21-Kim — RLSplat Resource-Linear Budget Control for Feed-forward 3D Gaussian Splatting|RLSplat]] —— **预算的成本侧（新）**：把“给定预算”从“事后裁剪”改为“前馈生成时按配额分配”——GSPO 策略网络学高斯配额 $k\sim\mathrm{Mult}(B,p)$（$\sum k_n=B$），资源线性解码器只用 $O(BK_{gs})$ 局部 cross-attn 取出；三个正则（Voronoi / offset / projection）分别撑住“不重叠 / 不漂移 / 可微”；2K 预算下 +0.9 dB、显存 **9.6×** 少、速度 **4.1×**；**关键诚实点：策略 24.83 dB vs Sobel 边缘启发式 24.76 dB，仅差 0.07 dB——“学到的是分配这个动作，不是更聪明的先验”** ★ 2026-10-22
- [[2026-10-21-Beche — KoalaGS Complexity-Aware Continuous Level of Detail for Gaussian Splatting|KoalaGS]] —— **连续 LoD 的排序键（新）**：用**优化前**的图像复杂度（delentropy，2D ρ≈−0.60 / 3D −0.64）做空间先验，训练时按 $p=\alpha e^{\tilde C}$ 迁移偏置 + complexity dropout（$\delta=0.2$），渲染时排序键 $S=\alpha+\lambda s/e^{\tilde C}$ + 残差方差正则；100%→0.1% 连续全谱评测（不是几个离散档）；**如实边界：对 MGS 排序只 +0.12/+1.23 dB，主要增益来自与“不排序”的 MCMC 对比——先验有用，但别夸大** ★ 2026-10-22
- [[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|NeRF 2020]] —— **祖先页（补齐）**：本页 30+ 篇变体长期缺一条回溯线——GS 的每个设计选择（可微光栅化、逐基元深度排序、显式存储）几乎都是对 NeRF 某个成本项的回应（1.5–2 亿次网络查询/帧 ≈ 30 s/帧）。读这一页时建议对照"四种存储形态"表：NeRF 把场景存成**场**，3DGS 存成**证据**（2026-11-02 入库）
- [[2026-10-29-Choi — L3G-World Real-Time Infinite World Generation with Latent 3D Gaussian Memory|L3G-World]] —— **高斯作为"记忆单元"（新用法）**：高斯不再只是场景的表示，而是世界模型的**潜变量记忆**——按需 spawn（先渲旧记忆 → 用 opacity/误差出 spawn mask → 只在 mask 内 K-means），记忆量 $O(S)$ 而非 $O(TR)$；每个高斯内含 VAE latent，直接解码到 DiT 的 latent 空间（"按通道拼接"而不是解码回像素）。**这条线提示：高斯的第二身份是"可微、可裁剪、可增量的缓存"**（2026-11-02 入库）
- [[2026-11-25-Jeong — LMnOP Pruning 3DGS via Leave-Many-Out Importance|LMnOP]] —— **保留端的第二种算法（联合重要性）**：把"其他高斯也会被删"积进重要性（µ-σ rendering 给闭式均值与方差），8 轮不删任何高斯、最后一次提交；13 场景 90%/99% 两档，18 项里 16 项最优，SSIM/LPIPS 全胜；**配对实验直接测出"同一 LOO 分数的两个高斯，剪后重要性差 3.0×（90%）/ 6.8×（99%）"** ★ 2026-11-25

## LOD / 预算线（2026-10-05 开线）

排序线（"怎么渲染"）与压缩线（"表示存多少"）之外，GS 的第三条工程线：**"渲染多少"** —— 按预算与视角选择物化哪些 primitive。

| 层次 | 代表 | 回答 |
|---|---|---|
| 单操作点（3DGS 原生） | 训练成什么样、渲染就什么样 | — |
| **训练耦合 LOD** | Octree-GS / CityGaussian（预算在训练时定死） | "训练时就该分好层" |
| **post-hoc 因子树（新）** | **[[2026-10-02-Budgeted-GS — Real-Time Large-Scale Gaussian Splatting via Factoring LOD\|Budgeted-GS]]**（部署时单参数 c） | "**同一个模型服务不同显存设备**" |
| 理论层（新） | 同上：**容量下限**（误差 ∝ N⁻¹ᐟ²）+ 合并许可（Kakeya 2025） | "**到底需要多少 primitive**" |

- **与本库三条既有线索的接点**：① "降档 = 降表示层级"（原始高斯 → 等价 plank → 聚合 plank）——与 Parish 2001 / ToCo-Mesh 同一母题；② "档位 = 部署时选择"的最干净形态（单标量扫全档）；③ **[[Clark — Hierarchical Geometric Models for Visible Surface Algorithms (1976)]] 的 working set 与可见复杂度上限，在此获得 GS 实现**；
- **与随机子采样的量化对照**（859 MB 档）：LOD **-2.12 dB** vs 随机 **-7.08 dB**——"接 GS 资产时先把 LOD 层级问清楚"。

### 分配五端（2026-10-12 ~ 10-13 沉淀；2026-11-08 补第五端）

"固定预算"之下的第四个问题——**"给定总量，怎么分配？"**——库内已集齐五端（分配对象不同）：

| 端 | 问题 | 节点 | 核心动作 |
|---|---|---|---|
| **保留端** | 选哪些？ | [[2026-10-09-SplatQ — Interaction-Aware Pruning of 3D Gaussian Splatting via Quadratic Selection\|SplatQ]]（2026-10-12） | 分域 → 配额平滑（防独占）→ 域内联合选择（QUBO） |
| **生成端** | 放哪里？ | [[2026-10-09-CompactSplat — Spatially Adaptive Gaussian Distribution for Feedforward Scene Reconstruction\|CompactSplat]]（2026-10-12） | 内容自适应（复杂区密小 / 平坦区"用尺度换数量"）+ 推理旋钮 |
| **执行端** | 怎么跑得快？ | [[2026-10-09-H2-Ray — A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering\|H2-Ray]]（2026-10-12） | 负载均衡 + 遍历复用 + 混合求交 |
| **生长端** | **预算给谁？（密度控制）** | [[2026-10-09-Efficient Confidence-Aware Densification for 3DGS\|Confidence-Aware Densification]]（2026-10-13） | **误差驱动采样 + 贡献度重定位**（"预算跟着缺口走"） |
| **面级配额端**（新） | **每个面分几个？（带网格约束时）** | [[2026-11-05-Wang — Perception Over Geometry Rethinking Gaussian Allocation in Mesh-based Splatting\|P-MGS]]（2026-11-08） | **按多视图外观梯度能量 $Q_f=A^2\bar\rho$ 分配 + 拉格朗日"工作量定价"（$T_{fv}$ = 每高斯碰到的 tile 数）** |

> **两条横向判据（五端共用）**：① **"分配依据测的是现状还是缺口？"**——按"现状"分配（不透明度/已建成度）会富者愈富（Confidence-Aware 的前景偏差）；按"缺口"（误差/欠重建）才是补短板；**倒挂分配（SABC）与"按缺口分配"是同一原则**。② **"防独占"**——SplatQ 的配额平滑与 Confidence-Aware 的误差采样是同一问题的两端实现。

> **第五端带来的第三条判据（2026-11-08）**：**"配额是一次性的还是运行期的？"** P-MGS 的预算与工作量约束**只作用于初始化**，之后完全放开 densify（与原版 3DGS 相同）。所以它"用更少高斯"是**结果侧**的结论，不是**受控侧**的——**在 mesh-GS 这条支线上，配额还没有变成运行时上限。**
>
> **两条可搬走的数字**：① P-MGS 的 2×2 消融里，"**解耦**（先自由优化再绑回网格）值 **+3.19 dB**，而标题主打的"感知分配"只值 **+1.26 dB**"——**标题卖概念，消融卖真相**；② 统一分配下把每面高斯数从 3 提到 5（**+67% 容量**）只换来 **+0.15 dB**——**统一配额早就饱和了，先量饱和点再换分配算法。**

### 保留端的第二种算法：联合重要性（2026-11-25 补）

"分配五端"里**保留端**此前只有 [[2026-10-09-SplatQ — Interaction-Aware Pruning of 3D Gaussian Splatting via Quadratic Selection|SplatQ]] 一个节点（分域 → 配额平滑 → 域内 QUBO，交互只建模**块内成对**）。[[2026-11-25-Jeong — LMnOP Pruning 3DGS via Leave-Many-Out Importance|LMnOP]] 把"交互"提到了另一个层级：**对随机掩码求期望**，一条射线上的所有交互都被积进去。

**三种"保留端"的做法，差别在"交互什么时候进来"：**

| 做法 | 交互进入的时机 | 代价 | 硬伤 |
|---|---|---|---|
| 独立打分（LightGaussian / PUP / RAP / `Opacity`） | 从不 | 一次反传 / 免渲染 | **高删率下系统性出错**（`Opacity` 基线 15.36 dB） |
| 多阶段重打分（[[GaussianPOP]] 8 阶段） | 每一阶段之后（**串行逼近**） | 8× 重算；**且每阶段真删，删错不能反悔** | 路径依赖 |
| **联合期望（LMnOP）** | **在打分那一刻积掉**（一次积分） | 8 次全模型渲染（19.5 分钟/场景，**20–28×** POP） | 慢；低删率与已紧凑模型上优势消失 |

> **两条判据**：① **"重要性是集合的函数"**——同一 LOO 分数的两个高斯，在剪过的模型里重要性差 **3.0×（90%）/ 5.0–6.8×（99%）**（Table 2，独立测量，还匹配了不透明度/尺度/可见视角数）。② **"打平时比时间花在哪"**——8 阶段法（10.7 分钟）与 LMnOP（19.5 分钟）效果基本打平（23.08 vs 23.00 dB），但前者的时间**可并行、可增量**，后者的时间**不可增量**（每次都全模型）。

**它暴露的一个空洞**：LMnOP 全程用 PSNR / SSIM / LPIPS 选，**没有一个"每帧毫秒"列**。剪枝把高斯数降了 10 倍，但**渲染时间并不按比例降**（过度绘制、排序、tile 覆盖都不随个数线性走）。**"按画质选"与"按帧时间选"至今没有打通**——这与本页"训练成本线"末尾那条未解决项（"训练期预算与运行时预算没打通"）是同一个洞的两端。

### 存的那一端：从"留哪些"到"留什么"（2026-11-26 补）

上面三节处理的都是**"留多少 / 留哪些图元"**。2026-11-26 入库的 [[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|SplatTok]] 把问题换掉了：

> **一个 splat 只是这个场景的一次实现。换一批高斯、放在别的位置、用别的大小，可以渲染出几乎一样的图。**

于是它不编码图元，编码**场景**：整场景切 $A$ 个锚点，每锚点固定压成 $T=16$ 个潜码 token（**与锚点里落了多少个高斯无关**），解码器**重新长**出 $M=160$ 个属于它自己的新高斯。损失函数里**没有一项针对高斯属性**，只有渲染图。

**这条线的三代，被编码的对象在换：**

| 代 | 被编码的东西 | 压缩比 | 硬约束 |
|---|---|---|---|
| 剪枝 / 量化（LightGaussian、KISS-GS） | **这批高斯的属性** | 15–45× | 码长 ∝ 图元数 |
| 锚点 + 上下文熵模型（HAC / HAC++ / ContextGS） | **锚点特征 + 哈希网格上下文** | 近 100× | 要训练图像、要几十分钟、要专属渲染器 |
| 前馈逐图元（FCGS） | **给定图元的上下文** | 10–30× | 码长 ∝ 图元数（天花板就在这） |
| **场景潜码（SplatTok）** | **场景本身** | **75–110×**（无图像） / **13–41% 小于 HAC++**（有图像） | 编码 631–890 s/场景 |

**三个可直接搬走的结论：**

1. **"码长与图元数脱钩"是压缩比跳一个数量级的唯一来源。** 前三条路的天花板都是"要复现这 $N$ 个东西"，而 SplatTok 只要"复现这张图"——**可行集合大得多**。
2. **熵模型能榨的油，取决于上下文放没放进编码器。** SplatTok 的 Table 6：从"单一表"到"按位置分表"省 11%；再加"邻居上下文"只省 **0.4%**——因为空间上下文已经进了注意力。**同一份信息放错层，收益差两个数量级。**
3. **压缩器可以比输入更好看。** Tanks & Temples 上 24.77 vs 输入 24.58——因为搜索目标就是"渲染得像"，它顺手修掉了输入 splat 自己的错。**这在"编码图元"的范式里是不可能的。**

**它暴露的空洞（本页的第三个同类洞）**：解码器输出的高斯数可能是输入的 **1.25×**，也可能 **0.6×**（锚点密度可调）——**但全文没有一列是帧时间**。加上 LMnOP 那条"按画质选 ≠ 按帧时间选"、以及训练期的预算口径，本页至此有**三个"画质与时间没打通"的洞**，分别在压缩、剪枝、训练三处。

### 网格化支线：拓扑能不能动（2026-11-09 补）

mesh splatting（不透明三角形）这条支线的价值不在画质，在**下游可用性**——三角形能进深度预pass、硬件遮挡剔除、GLB 管线。但它长期有一个硬约束：**拓扑冻死**。

RDT（Restricted Delaunay Triangulation）建完连接就不能再动，于是"面该有多少"只能在**开始优化之前**猜一次。**猜多了是浪费，猜少了没法补。**

这一年里出现了两种解法，**方向相反**：

| | 改什么 | 判据 | 代价 |
|---|---|---|---|
| [[2026-11-09-Tang — T2-Splat Adaptive Topology Mesh Splatting with Texture Residuals\|**T2-Splat**]]（2026-11-09） | **改拓扑**：边塌陷 + 顶点分裂（[[Hoppe 1997 — View-Dependent Refinement of Progressive Meshes\|渐进网格]]的两个算子接回可微循环） | 塌陷用 QEM（**中位数归一化**后与外观罚项加权）；分裂用**透视补偿的梯度分数** | 属性合并靠不透明度加权平均（**不可逆**）⇒ 要用色差罚项把汇率调小 |
| [[2026-11-09-Franke — Hierarchical Incremental Beta Splatting for Online Reconstruction\|**HIBS**]]（2026-11-09） | **不改拓扑，改形状**：$\beta$ 从软高斯滑到平顶实心片 | 四个投影都 **< 半像素** ⇒ 合成父级 | 合并必须保形 ⇒ 需要**矩可加且可逆**（$\kappa\leftrightarrow\beta$ 双射） |

> **两条路的差别不在算法，在"元素是什么"**：三角形是**离散**的（必须保流形、必须过 link condition），所以只能做"合法的塌陷"，而塌陷后的属性只能平均；核是**连续**的（没有拓扑可破坏），所以可以做"矩匹配"，而矩匹配能反解。
>
> **"能不能无损合并"= 这个表示有没有一个可加且可逆的签名。** 这是继 [[Garland 1997 — Surface Simplification Using Quadric Error Metrics|QEM 的二次型系数可加]]（11-08）之后，同一条线上的第三个例子。**"可加 ≠ 可比"（11-08）→ "可加 + 可逆 = 可合并"（11-09）。**

**两个可搬走的数字**：① T2-Splat 把面数从 7.3 M 降到 **2.7 M**（-63%）而 PSNR **+0.71 dB**、帧率 **126 → 236 FPS**——**"面少了质量反而高"只在"面本来不是瓶颈"时成立，这就是过度细分的定义**；② HIBS 的**矩匹配合并在 CityWalk 上值 −2.27 dB**（去掉它），比它所有在线机制加起来大一个量级——**LOD 层级怎么建是主项，在线怎么 spawn 是次项。**

### 几何质量线：从高斯场里提面，法线的符号怎么办（2026-12-17 补，随 PNFSurf 入库）

3DGS 的「几何」长期是弱项：光栅化只约束颜色与深度，不强约束面在哪。这条线上「从高斯提网格」的做法（SuGaR / 2DGS / PGSR / AmbiSuR 一系）本质都是**加几何正则**（平面约束、深度法线一致）。**但它们都绕不过一个前提：高斯协方差的最小特征向量只给一条「轴」，没有符号** —— 同 [[Normal Orientation]] 里那个老问题。

[[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]] 把新出现的 [[Projective Normal Field]]（PNF，Kong 等）搬进 3DGS：

- **表示**：每个高斯一个软张量 $P_i\in\mathcal C=\{X\succeq0,\operatorname{tr}X=1\}$（秩一投影子 $n_en_e^\top$ 的凸包）；谱间隙 $c_i=\lambda_{i1}-\lambda_{i2}$ 当置信度。**翻号不变** ⇒ 不用猜符号。
- **三块证据**：可见性/外观门控图（kNN + 四道硬门 + 六因子权，随训练刷新）、局部锚（$\eta_iQ_i^G+(1-\eta_i)A_i^{PCA}$）、渲染项 $E_{img}=\frac12\sum_p\omega_p\|T_p(\mathbf P)-D_p\|_F^2$（$T_p=\sum_ib_{pi}R_mP_iR_m^\top$ 线性，$D_p$ 来自当前渲染深度法线）。
- **反向拧高斯**：四个损失 $L_{axis}$（高斯自己的轴要对齐 $u_1$）、$L_{tan}$、$L_{sv}$（同视图深度法线一致）、$L_{cv}$（跨视图一致）；总 $L=L_{base}+\lambda_aL_{axis}+\lambda_tL_{tan}+\lambda_sL_{sv}+\lambda_cL_{cv}$。
- **数字**：接在 PGSR / AmbiSuR 上（15k 步开启），DTU CD PGSR **0.52→0.45** / AmbiSuR 0.46→0.44；Replica 8.51→4.95；ScanNet++ 6.04→3.75；MuSHRoom 11.30→5.91（NC 仍 < AmbiSuR）。**时间从 0.5–0.7 h 涨到 1.7–1.9 h（约 3×）**；Mip-NeRF 360 上 PSNR 只与基线持平或略降（**几何换外观的净零**）。
- **一句判据**：**「无符号轴 + 凸松弛」这条路第一次在 3DGS 里走通** —— 但它只保证「固定证据的子问题」强凸唯一，交替整体无收敛保证（作者明写）。

## 动态线：时间维上的参数化（2026-11-27 开线）

本页此前四条线（排序 / 训练成本 / 压缩 / 网格化）**全部把场景当成静止的**。动态 GS 一直存在，但它的账没人按"参数化"这个角度算过——[[2026-11-27-Or-El — MEMO A Mesh for Every Moment|MEMO 2026]] 第一次把它算清。

**这条线的问法不是"怎么表示运动"，是"一个高斯在时间轴上占多长"。**

| 代 | 运动怎么参数化 | 一个高斯覆盖多长时间 | 能不能当表面元 | 代表 |
|---|---|---|---|---|
| ① 变形场 | 共享规范空间 + 每帧一个 warp | 整个序列（但位置由 warp 决定） | 能，但**规范空间里的表面 ≠ 时刻 $t$ 的表面** | D-NeRF / 变形场一系 |
| ② 控制点 / 低维驱动 | 少量驱动量（骨架、控制点、网格） | 整个序列 | 能，**但拓扑被驱动量锁死** | 控制点驱动一系 |
| ③ 逐高斯轨迹 | 每个高斯自己的多项式 / 速度 | 整个序列 | 能，**但轨迹是全局多项式 ⇒ 拟合不了遮挡与出生死亡** | 逐点轨迹一系 |
| ④ **全时段核** | 每个高斯 $M$ 个时间核 $k_{i,m}(t)=\exp\!\big(-(t-\tau_{i,m})^2/2\ell_i^2\big)$ | **可控**（$\ell_i$ 决定，且两端各加 $B=2$ 个界外核撑住） | **能**——不透明度可以恒定 | **[[2026-11-27-Or-El — MEMO A Mesh for Every Moment\|MEMO]]** |

**为什么"支撑长度"是这条线的唯一判据**——MEMO 的因果链值得完整抄下来，因为它是本页所有线里**第一次出现"表示层的选择直接决定下游算法可行性"**：

```text
高斯的时间支撑短（只覆盖相邻几帧）
        ↓
每个时刻的高斯是独立快照 ⇒ 不透明度只能"开 / 关"
        ↓
高斯不再是一个表面元，只是一个时刻的样品
        ↓
"表面"只能靠跨帧融合（TSDF / Poisson）得到
        ↓
融合窗口内的任意时刻，表面没有定义
```

**反过来说：想让"每一帧都有一张网格"，必须先在表示层让每个高斯在时间上连续存在。** 这不是提取算法的胜利——MEMO 换提取器（原配 → TSDF）CD 反而从 0.51 降到 0.50，但法向从 24.6° 掉到 29.1°、F-score 从 0.556 掉到 0.468。**CD 不罚表面噪声，这条本页在 11-17 已经付过一次学费。**

**三个可直接搬走的结论：**

1. **"时间支撑"是可以被闭式求解的，不需要训。** 核权重对轨迹是线性的 ⇒ 轨迹对核权重的拟合是一个 GP 回归 ⇒ 有点轨就能闭式解出 $\tau,\ell,w$。**与 AbacusGS 的"顺序搬进资产"同构：能离线算的，别放进训练循环。**
2. **界外核不是补丁，是定义域的一部分。** 两端各加 $B=2$ 个中心在时间范围之外的核，作用不是"补边界"，是让**边界处的不透明度也能保持恒定**——否则序列两端的高斯会自动变淡，而那正是"每帧都有表面"在首尾两帧失效。去掉它们：合成 PSNR −0.99 dB、F-score −0.018（**而真实场景 PSNR 只掉 0.06 dB——又一次同一个盲区**）。
3. **同一个 PSNR 可以掩盖"整个运动部分消失"。** 去掉轨迹拟合只掉 **0.42 dB**（真实场景 29.40 → 28.98），因为静态背景占了分母；而两个 F-score 从 0.745 / 0.515 掉到 0.436 / 0.295。**这是本库第三次遇到同一形状（DeepMimic 的 0.730 分不会后空翻、SplatTok 的逐图元 PSNR）——现在可以把它写成一条通用判据：目标只占画面一小块时，PSNR 不是尺子。**

**它暴露的空洞（本页第四个同类洞）**：MEMO 明写**逐帧网格没有时间一致性**——第 $t$ 帧与第 $t+1$ 帧的顶点可以任意重排。于是"每帧都有网格"这个承诺在**下游**（蒙皮、碰撞、破坏、动画重定向）是半成品：能渲染、能算距离，但不能直接进需要帧间对应的管线。**而"时间一致性"这个指标，本页和整个库都还没有一栏。** 加上压缩（SplatTok）、剪枝（LMnOP）、训练（PennyGS）三处的"画质与帧时间没打通"，**本页至此有四个"承诺了一个数，但没量另一个数"的洞。**


## 排序线全景（2026-10-01 沉淀；2026-10-07 补第 6 节点；2026-11-04 补第 7 节点——**换轴**；2026-11-06 补第 8 节点——**连光栅化器一起删**）

"取消排序"自成为库内固定线索以来已到第 8 个节点——**从"优化"到"置换"到"路由"到"驯服随机性"，到"把顺序搬出帧"，再到"把整个光栅化器搬出去"**：

| 节点 | 路线 | 代表 | 动作 |
|---|---|---|---|
| ① | 优化排序混合 | FlashGS / Speedy-Splat / [[TileGS — Tile-Local Depth Binning for Gaussian Splatting Rasterization\|TileGS]] | 保持结构，做剔除与调度 |
| ② | 顺序无关透明 | weighted-sum / hybrid transparency | 去全局排序（仍混合） |
| ③ | 重设计基元 | surfel / [[Everitt — Interactive Order-Independent Transparency (2001)\|depth peeling]] | 换几何锚定方式 |
| ④ | 随机光栅化（全删） | StochasticSplats / [[2026-09-22-Stochastic GS Denoising — Ultra-fast Neural Inference for Stochastic Gaussian Splatting Denoising\|Stochastic GS Denoising]] | 排序与混合全删，噪声靠神经偿还 |
| ⑤ | 随机透明混合路由 | [[2026-09-29-Gaussian Stippling — Efficient Sorting-Free 3D Gaussian Rendering\|Gaussian Stippling]]（2026-09-29） | 双流按成本分拣 + 跨场景重建 + 移动端落地 |
| **⑥** | **随机性驯服（表示 + 重采样）** | **[[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering\|SteadySplats]]（2026-10-04）** | **训练方差正则 + 时空重采样：1 spp +13.1 dB、收敛 L1 < 1e-4——噪声税基本取消** |
| **⑦** | **顺序搬进布局（换轴）** | **[[2026-11-01-Ding — AbacusGS Gaussian Splatting without Per-Splat Sorting\|AbacusGS]]（2026-11-01）** | **写一次（八叉树盒 ≤128 + 沿轴存序），每帧只排可见盒 + 每盒一个符号位：CPU 排序场景 26.8 → 6.0 ms（4.5×），排序条目 1,099k → 35k；−0.13 dB；17 B/splat** |
| **⑧** | **不要光栅化器（换整个执行者）** | **[[2026-11-03-Levy — GaussianRenderFormer Transformer-based Rendering of 3D Gaussian Splats\|GaussianRenderFormer]]（2026-11-03）** | **Transformer 从高斯 + 相机直接出像素：38.08 dB vs 同输入光栅化 44.02 dB；275 ms vs 0.7 ms。**可行，但不可用**——它给出的是"删掉算法要付多少"的价目表** |

> **第 8 节点的意义（2026-11-06）**：①–⑦ 全部**保留光栅化器**，只在"排序怎么办"上做文章；⑧ 把整个执行者换掉。**结果是一次干净的定价：删掉解析投影要付 6.6 dB 买回来**（2D 投影位置 5.2 + 投影 footprint 1.4），而逐像素混合那一层网络几乎免费学会了（−3.0 dB 只来自 patch 粒度）。
>
> **所以这条线的结论不是"神经网络不能渲染高斯"，是"光栅化器真正的产物不是像素，是那张'每个基元投影后是什么样'的表"。** 删掉算法，这张表必须作为输入喂回去——**而这张表本身，就是 ①–⑦ 一直在省着算的那个东西。**
>
> 顺带一条方向性警告：**它随输入变密而变差**（40k 高斯时光栅化 +4.6 dB、网络 −3.1 dB），**与所有 ①–⑦ 方案的方向相反**。

> **第 8 节点的第二条解法（2026-12-02 补）**：⑧ 被记成"换执行者"（Transformer 出像素），但那只是**一条**路。同一年还有另一条：**换表示，把光栅化换成光线追踪**——[[Radiant Foam]] 用互不重叠的多面体（Voronoi 剖分）替掉重叠的椭球，沿 Delaunay 邻接走射线，于是段长是精确几何量、反射折射都能做，而且**不需要 RTX 硬件**。
>
> 两条路的代价完全不同：
>
> | 解法 | 付什么 | 买到 | 丢掉 |
> |---|---|---|---|
> | 换执行者（GaussianRenderFormer） | 6.6 dB + 275 ms/帧 | 彻底不要排序 | 解析投影那张表（要作为输入喂回去） |
> | **换表示（Radiant Foam）** | 训练 70 min/场景、增量 Delaunay 重建 | **精确段长 + 可做折射/传输** | 3DGS 的极限帧率与生态 |
>
> **判据**：⑧ 问的是"光栅化器能不能删"，但**删掉之后你还需要一个"能回答'这条射线走过什么'"的东西**。Transformer 是把这个答案学出来，foam 是把它**算出来**。**前者买的是速度，后者买的是正确性**——而只有后者能承接 [[Subsurface Scattering|次表面]]这类必须在物体内部求解的问题。

> **第 7 节点的意义（2026-11-04）**：①–⑥ **全部在帧内做文章**——排得快（①）、不排（②④⑤⑥）、换基元（③）。⑦ 换了问题：**排序该不该发生在帧里**。答案是"不该"——盒内顺序在帧间几乎不变（只翻转一个符号），它属于**资产**，不属于运行时。**这是本表第一次出现"换轴"而不是"换算法"**；判据是：**当一条线上连续六个方案都在做同一件事时，下一个有效动作通常是换一个平面。**
>
> 代价也如实：**每个资产要 3k/10k 步顺序感知重拟合**（换序就要重训），且 4.5× 只在"CPU 排序"的查看器成立；GPU radix sort 下仅 1.46×，4K 下 13 个场景 4 个反而更慢。**"without Per-Splat Sorting" 的准确说法是 "without per-splat sorting, still with per-box sorting"。**

> **第 6 节点的意义（2026-10-07）**：④ 时代的死穴是"压噪要数百 spp，抵消性能收益"；⑥ 把 **1 spp 变干净**（31.44 dB）且**高样本端收敛回排序质量**（L1 < 1e-4）——**"档位 = 采样数"（1 / 4–16 / 100+ spp）自此每一档都可交付**。与 ④ 的对照：**"测干净"（神经去噪）vs "生干净"（表示+重采样，无网络推理）**。

## 训练成本线（2026-11-24 开线）

本页此前所有节点都是**渲染侧**的（排序、基元、LOD、预算）。**训练侧的账一直没人算**——直到 [[2026-11-24-Nge — PennyGS Full Resolution 3DGS Training in Minutes on Consumer GPUs|PennyGS 2026]] 把"一个训练步"拆成七个 stage。

**为什么这条线值得单开**：训练成本的结构与渲染**完全不同**，而且**"最贵的 stage"会随条件换人**（Table 1，VkSplat / RTX 3070 / 单步）：

| 条件 | 最贵的三项 | 谁在涨 |
|---|---|---|
| 1600×1037 / 1M splat | 反向光栅 42% + 反向投影&Adam 28% | — |
| 1600×1037 / **3M splat** | 反向光栅 38% + **反向投影&Adam 36%** | 每-splat 项（**带宽受限**） |
| **5187×3361** / 1M splat | 反向光栅 47% + **Loss 26%** | 每-像素项（**算力受限**），loss 涨 12× |

> **判据：渲染侧优化"每帧一次"，训练侧优化"每步 × 三万步"。同一个"快 3 倍"，在前者是体验，在后者是"能不能在一个工作时段里试十版"。**

**它给出的两个可迁移结论**：

1. **三类分母**：每原语（splat）/ 每像素 / 每对（splat, tile）。**想加速先问改的是哪个分母**——锥剔除改的是第三个（减 40% 的 splat–tile 对），步长采样改的是第二个（每步只监督 1/4 像素，靠 4 步轮换补回），平色 RGB 改的是第一个（59→14 个 float）。
2. **每个"删掉"都要配一个"补回来"**：轮换补采样、方向性补颜色、闭式解补 pass。**没有补偿的近似就是降质**——这一条与本页"排序线"里"删排序要还噪声债"是同一个形状。

**未解决**：训练期的预算与运行时的预算**还没有被打通**。PennyGS 的自适应密度化仍按误差走，不看"这个 splat 在目标硬件上要花多少钱"。**这是本页最想要的下一个节点。**

### 2026-12-22 收口节点：亚秒（InstantGS）

[[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|InstantGS 2026]] 把 Mip-NeRF360 平均训练时间压到 **0.60 s**（Tanks&Temples 0.53 s、Deep Blending 0.31 s；Quality 配置 1.07–2.41 s），相对 3DGS **960–2900×**、相对 LiteGS **49–66×**（快速配置 PSNR 在 M360/T&T 略低于慢基线，SSIM 三数据集最好；Quality 配置 PSNR/SSIM/LPIPS 全优，M360 PSNR 28.17 与 LiteGS Quality 两位小数并列）。

- **它把训练成本公式补全成四项**：`墙钟 = 迭代数 × (有效工作 + 开销 + 空转)`。PennyGS 的三类分母（每原语 / 每像素 / 每对）只算了「有效工作」；InstantGS 的 profile（Table 3，M360 全程）显示 SAD-GS 的 **GPU 空转 2875 ms → 4 ms**、**L2↔显存流量 34.93 TB → 0.48 TB**、**指令 15.41 T → 0.55 T** —— **空转与访存本身可以是主项**。
- **两次「删」都免费**：生长用固定 $3\times3\times3$ 探针晶格上累积的 loss 梯度幅值（+ 父分裂判据），只给有残余误差的位置生子；剪枝用 Adam 二阶矩 $v_i$ 当对角 Fisher：$\Delta L_i\approx\frac12 v_i/(1-o_i)^2$（推导：Taylor 二阶 → 驻点消一阶 → Fisher ← $v_i$ → logit 链式法则）。**不额外渲染一次**；高斯 −24–29%、时间 −9–18%。
- **配方是协同设计的一部分**：多视角 batch 把 per-view 开销摊掉 ⇒ 才敢大 batch + **1000 步**（Table 2 最后一步 1.78 → 0.60 s）；不是事后调参。
- **边界仍在**：① PennyGS 留下的「训练期预算 ↔ 运行期预算」缺口**没有被打通** —— InstantGS 的 growth/prune 仍按重建误差 / 损失走，不看目标硬件每帧成本；② 只测 RTX 5090 单平台；③ 快速配置有质量折衷（PSNR 在 M360/T&T 低于 3DGS / LiteGS）。

## Personal Knowledge

Current Level: **Easy**（2026-09-11 标 Easy，4 条 Mastery 判据全过）

讲解笔记（图解两轮，含嵌入图）：[[GS 图解 1 — 协方差与椭球：高斯的形状说明书]] · [[GS 图解 2 — 排序瓶颈、管线冲突与密度控制]]

## Learning Gap（2026-09-11 全部闭环）

1. ~~为什么排序是它的性能瓶颈~~ → [[GS 图解 2 — 排序瓶颈、管线冲突与密度控制]]（blending 不交换 × 百万级 × 每像素几十层）
2. ~~它为什么难进标准管线~~ → 同上：G-buffer 单表面假设被"每像素几十层雾"直接违反
3. ~~自适应密度控制在做什么~~ → 同上：训练时的发射器管理（split / clone / prune）

## Mastery Criteria

- [x] 说清为什么 3DGS 比 NeRF 快
- [x] 解释它的排序需求与半透明粒子排序的同构性
- [x] 说清它为什么不能直接进 deferred 管线
- [x] 判断一个给定场景该用 mesh 还是 3DGS

## Next Learning Step

~~→ [[Learning Path — Gaussian Splatting]]~~ ✅ 2026-09-11 完成，标 **Easy**。

后续按约定**停止基础推送**，只推建立在 GS 之上的新研究（动态 GS、GS 角色管线等）。

> **2026-09-24 更新**：首篇"GS 之上的新研究"已入库 —— [[2026-09-22-Stochastic GS Denoising — Ultra-fast Neural Inference for Stochastic Gaussian Splatting Denoising|Stochastic GS Denoising]]（**排序瓶颈的"取消式"解法**：把排序与混合从管线里删掉，用 ~1 ms 神经去噪器偿还噪声债；自由导航 PSNR 29.80 vs ST-TAA 21.48）。**Easy 标记不变** —— 该文不含 GS 基础内容，全部价值在"管线置换 + 去噪器设计"两层。

> **2026-10-01 更新**：排序线第 5 节点 —— [[2026-09-29-Gaussian Stippling — Efficient Sorting-Free 3D Gaussian Rendering|Gaussian Stippling]]（**随机透明"混合路由"代**：fragment/primitive 双流按成本分拣 + 跨场景时空重建；桌面 2.3–2.7× 标准 3DGS、移动端 73.2 FPS@540p 含 NPU 重建；直接吃未修改资产）。**Easy 标记不变** —— 价值在"成本路由 + 移动端全管线"两层；**"档位 = 采样数（1/4/16-spp）"** 是该文提供的分档语言。

> **2026-10-05 更新**：**LOD / 预算线开线** —— [[2026-10-02-Budgeted-GS — Real-Time Large-Scale Gaussian Splatting via Factoring LOD|Budgeted-GS]]（post-hoc 因子树 + 容量下限）。**Easy 标记不变** —— 价值在"规模工程 + 预算理论"两层；对分档工作的直接接口：**"误差 ∝ N⁻¹ᐟ²"与"单参数扫连续曲线"**（详见 [[Scalability and Quality Tiers]] 10-05 续记）。

> **2026-10-07 更新**：**排序线第 6 节点（收口性质）** —— [[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering|SteadySplats]]（**"生干净"路线**：训练端方差正则 $\mathcal{L}_{var}$ + 推理端历史感知空间重采样/时域重要度重采样）。**1 spp 31.44 dB（vs 前作 18.34，+13.1 dB）；收敛极限与排序版差距 L1 < 10⁻⁴**——排序免渲染的"画质税"基本取消。**Easy 标记不变** —— 价值在"降噪机制 + 采样-质量权衡"两层；判据：**"噪声的根源在第几层，修补就在第几层"**（对照 [[2026-09-22-Stochastic GS Denoising — Ultra-fast Neural Inference for Stochastic Gaussian Splatting Denoising|Stochastic GS Denoising]] 的"网络偿还"路线）。

> **2026-10-13 更新**：**"分配四端"补齐（生长端）** —— [[2026-10-09-Efficient Confidence-Aware Densification for 3DGS|Efficient Confidence-Aware Densification for 3DGS]]（**固定预算加密从"不透明度驱动"改回"误差驱动"**：梯度排名 × 低置信度加权采样 + 贡献度重定位；"预算跟着缺口走"）。**Easy 标记不变** —— 价值在"分配判据 + 前景偏差诊断"两层；同时 [[2026-10-09-Make It Flow — Animating Water in 3D Gaussian Splatting Scenes|Make It Flow]] 开"场景动态化（注入派）"微线索（静态场景 + ~2 MB 可携带运动场 = 无缝循环水体动效）。

> **2026-12-22 更新**：**训练成本线的收口节点（亚秒）** —— [[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|InstantGS 2026]]（Kim & Won，arXiv:2612.29510）。**三件事**：① **时间账变四项** `迭代 ×（工作 + 开销 + 空转）`——SAD-GS 的 GPU idle 2875 ms → InstantGS 4 ms，L2 流量 34.93 → 0.48 TB，指令 15.41 → 0.55 T；② **两次密度决策零额外渲染**：$3\times3\times3$ 探针晶格的 loss 梯度幅值选子代 + Adam 二阶矩当对角 Fisher（$\Delta L_i\approx\frac12 v_i/(1-o_i)^2$）剪枝，高斯 −24–29%；③ **多视角 batch 摊薄 per-view 开销**才使大 batch + 1000 步的配方成立。**数字**：M360 0.60 s / T&T 0.53 s / DB 0.31 s；vs 3DGS 960–2900×、vs LiteGS 49–66×；Quality 1.07–2.41 s。**下游**：i3DGS + InstantGS 在线 230 → 24 ms/关键帧（500 步 27.68 dB > 离线精修 27.36）；MoRGS-s + InstantGS 流式 4D 2755 → 24 ms/帧（<33 ms）。**Easy 标记不变** —— 价值在「训练循环的系统级成本账」；**PennyGS 的『训练期预算 ↔ 运行期预算』缺口仍在**（InstantGS 不按每帧成本做密度决策），快速配置 PSNR 在 M360/T&T 略低于慢基线。
