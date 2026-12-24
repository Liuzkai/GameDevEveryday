---
type: concept
title: "Blue Noise"
user_level: Normal
aliases: ["Blue Noise", "蓝噪声", "blue-noise", "Blue Noise Mask", "蓝噪声掩码", "STBN", "时空蓝噪声"]
prerequisites: ["[[Anti-Aliasing]]", "[[Rendering Equation]]"]
first_introduced: "Yellott 1983（视网膜生理学）；图形学侧 Mitchell 1991、Ulichney 1993（void-and-cluster mask）"
tags: [rendering, sampling, monte-carlo, signal-processing, real-time-rendering, noise]
---

# Blue Noise

## Definition

**蓝噪声 = 功率谱里低频被压掉、能量集中到高频的噪声；在渲染里它是一类「让蒙特卡洛误差看起来不像误差」的采样图案。** 更准确地说，是**误差的频谱形状**而不是误差的大小：同样方差的噪声，低频成团的看起来像脏斑 / 结构，被推到高频的看起来像细颗粒（更好滤、更难被降噪器当成信号）。

在实时渲染里它通常以**蓝噪声 mask（蓝噪声掩码 / 蓝噪声纹理）**的形态出现：一张 $N\times N$ 的纹理，每个像素存一个值（标量）或一个向量（矢量）；渲染器按像素读它来抖动采样方向、抖动像素位置、或决定随机种子。

> 本页的读法：**蓝噪声的核心问题是「样本之间该有多像」** —— 它由能量函数定义（离得近的样本不应该拿到相似的值），而能量作用在哪些轴上（2D 空间？时间？集合？）决定了它是 2D 蓝噪声、时空蓝噪声（STBN）、还是复用感知蓝噪声（2026）。

## Core Principle

### ① 频谱：白噪声 vs 蓝噪声

- **白噪声**：功率谱平坦——低频和高频一样有能量。低频成团 ⇒ 看起来是"块 / 斑 / 云"，时间上是 flicker / boil，降噪器会把低频块误当结构保留。
- **蓝噪声**：低频被压得很低、能量推到高频（接近 Nyquist）。视觉上均匀、无团块、无方向性条纹（各向同性）。
- **粉红 / 红噪声**：低频更多——比白噪声更糟（更像结构）。**"蓝"这个名字就是指高频（短波长）占优**，来自光学里蓝光波长短的类比（Yellott 1983 借用）。
- 工程上判断一张 mask 蓝不蓝，看**径向平均功率谱（PSD）**或 **DFT(XY) / DFT(XZ)** 图：中心是低频（应暗），边缘是高频（应亮）；2D 看各向同性，时空看空间轴与时间轴都得暗。

### ② 两种对象：点集 vs mask

| | 蓝噪声点集（point set） | 蓝噪声 mask（纹理） |
|---|---|---|
| 是什么 | $N$ 个分布在区域里的样本点 | 每像素一个值（标量 / 向量）的纹理 |
| 怎么用 | 直接当采样点（如 QMC 样本集） | 按像素读值 → 抖动 / 方向 / 种子 |
| 代表 | Mitchell 1991；dart throwing 类 | Ulichney 1993（V&C）；Georgiev & Fajardo 2016（swap）；Wolfe 2022（STBN） |
| 关键差别 | 样本顺序 / 位置可自由设计 | 必须是**并行可读、逐像素**；要适配 GPU 的像素并行 |

本页主要讲 **mask**（实时渲染里更常用——因为每像素都要独立地、无状态地取一个随机数）。

### ③ 怎么造：两种能量 + 两种算法

- **标量 mask → void-and-cluster（Ulichney 1993）**：先随机点亮一小部分像素（<50%，STBN 用 10%）→ 反复关掉"最紧的簇"（$E(p)$ 最大）点亮"最大的洞"（$E(p)$ 最小）直到二者重合 → 再把二值图案变成渐进排序（关簇 / 点洞 → 排序号），浮点值 = 排序 / 总像素数。
- **矢量 mask → swap（Georgiev & Fajardo 2016）**：初始白噪声 → 随机交换像素对，能量下降才接受；能量 = 位置高斯 × 值距离高斯（式 3）。
- **共同点：算法只依赖能量** ⇒ 改能量就能改蓝噪声的性质（Wolfe 2022 的 STBN 就是这样做的：不改 V&C / swap，只改能量支撑）。

### ④ 从 2D 到时空：STBN（Wolfe et al. 2022）

- **2D 蓝噪声逐帧用** = 空间蓝、时间白（每帧独立）→ TAA / 降噪在时间上只能按白噪声速度收敛。
- **3D 蓝噪声**（把时间当第三空间维）= **空间、时间都不蓝**（能量被斜向邻居摊薄；Fig. 3）。
- **STBN 的做法**：能量只在**同一帧**（$p_z=q_z$）或**同一像素跨帧**（$p_{xy}=q_{xy}$）非零 —— 两条轴解耦，同时要求"每帧一张 2D 蓝噪声"与"每像素一条 1D 蓝噪声"。
  - 标量：式 4（$\sigma=1.9$、初始密度 10%）；矢量：式 5（$\sigma_i=1.9,\sigma_s=1.0$、指数 $d/3$）。
  - **环形渐进（toroidal progressiveness）**：时间轴周期平铺 + V&C 排序的平移不变性 ⇒ 从任意帧索引开始都同质量；TAA 历史拒绝 / 逐像素重启不再需要全局序列从头开始。
  - **重要性采样**：用目标 PDF 的非均匀白噪声初始化再优化排列（而非先均匀蓝噪声再变形）；PDF 可存 alpha 或从余弦点积导出。
  - **局限**：TAA 下**运动像素**只能保空间蓝、失去时间蓝（序列不随像素迁移）；1 spp 下只有静止像素收敛优于白噪声；8-bit 量化影响 IS 精度。

### ⑤ 复用之后：蓝噪声的单位从样本升到集合（Jin et al. 2026）

- **核心事实**：复用（如 occlusion-point reuse 让同组 8 个像素共享首命遮挡点）会让同组像素的误差完全相关 ⇒ **蓝的输入样本不保证蓝的输出误差**；固定组 + STBN 在 1 spp 下未降噪 MSE 尚可（0.18× 不复用），**降噪后却变成 8.96×**（块状残差被降噪器当成结构）。
- **修法**：把优化对象从"单个样本值"换成「**完整共享集 + 谁和谁共享**」：
  - 共享集 $S_{p,t}=\{u_{q,t}:q\in G_t(p)\}$；核 $K(A,B)=\exp(-D(A,B)/\sigma_S^2)$；
  - $D$ 是 AO 感知的集合距离（$\phi(u)=\sqrt{u_x}(\cos2\pi u_y,\sin2\pi u_y)$ 映射到圆盘 + 双向独立最近邻）；
  - **价值交换**（换集合内容）+ **分组交换**（换成员分配）交替优化，离线生成采样场 + 分组映射；
  - 结果：降噪后 MSE 0.79×（固定组 STBN 8.96×），低频功率 −33%、中频 −80%。
- **一句话**：**"蓝不蓝"在复用场景里是集合层面的事**，不是单个样本能决定的。

## Prerequisites

- [[Anti-Aliasing]] —— 走样 / 采样定理 / 误差形状比大小重要；蓝噪声是这个判断在"采样噪声"域的工具。
- [[Rendering Equation]] —— 蒙特卡洛积分在估什么；蓝噪声只是把误差的频谱改写，不改变期望。
- 基础概率：均匀分布 / 概率密度函数（PDF）、方差与功率谱的直觉；GPU 像素并行（为什么 mask 必须"每像素可独立查"）。

## Historical Evolution

```text
1983  Yellott               视网膜光感受器镶嵌呈蓝噪声样分布（生理学源头）
1987/1992 Ulichney          数字半色调：blue-noise mask 的提出
1991  Mitchell              渲染中的蓝噪声采样点集
1993  ★ Ulichney            void-and-cluster：标量 mask + 渐进排序
2016  Georgiev & Fajardo    blue-noise dithered sampling（swap 矢量 mask）
2016  Gjoel & Svendsen      实时渲染蓝噪声综述（时间上仍是白噪声）
2019  Heitz & Belcour       LDBN：每像素种子重排成屏幕空间蓝噪声
2019  Heitz et al.          低差异 + 屏幕空间蓝噪声
2020  Ahmed & Wonka         屏幕空间蓝噪声扩散（像素层次排序 → 1D 低差异）
2022  ★ Wolfe et al.         STBN：同帧 / 同像素两条轴的能量 → 时空蓝噪声
                              · 标量 V&C + 矢量 swap；IS 初始化；环形渐进
2024  Donnelly et al.        FAST：滤波器感知的时空采样目标
2025  Wronski et al.         稀疏纹理样本复用 + 2×2 quad 内加倍 STBN 能量
2026  ★ Jin et al.           复用感知蓝噪声：共享集核 + 分组联合优化
```

**没变的那一句**：**"用能量定义样本之间该有多像"**；变的是**能量作用的对象 / 轴**：2D 空间（1993/2016）→ 同帧 ∪ 同像素（2022）→ 共享集 + 分组（2026）。蓝噪声的"单位"每升一级，失效方式也随之升级：2D mask 时间白 → STBN 运动像素失效 → 复用感知方案在细几何上失效。

## Important Papers

| 论文 | 年份 | 在这条线上的位置 |
|---|---|---|
| [[Wolfe 2022 — Spatiotemporal Blue Noise Masks\|Wolfe et al. 2022]] | 2022 | **定义者（时空版）**：改能量支撑得到同帧 / 同像素双轴蓝噪声；环形渐进；IS mask；SDK 开源，drop-in 替代 2D 蓝噪声 |
| [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse\|Jin et al. 2026]] | 2026 | **推广者（复用版）**：把优化单位从样本升到完整共享集 + 分组；降噪 / TAA 后明显优于固定组 STBN；细几何失败 |
| [[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering\|SteadySplats 2026]] | 2026 | **库内应用样本**：逐基元 STBN 蓝噪声用于 3DGS 的时空重采样（约 3 spp 后有小而持续的增益） |
| [[2026-10-08-Tabula Rasa — Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation\|Tabula Rasa 2026]] | 2026 | **对照路线**：单位方差 + 光传输诱导的时间相关（生成模型接口）；空间侧（蓝噪声）留作未来工作 |

*（Ulichney 1993、Georgiev & Fajardo 2016、Heitz & Belcour 2019、Donnelly et al. 2024、Wronski et al. 2025 尚未入库，列为待补；其中 Ulichney 1993 与 GF 2016 是 STBN 的两个直接祖先，优先级最高。）*

## Related Concepts

- [[Anti-Aliasing]] —— 同一套"误差频谱"语言在几何走样上的版本；蓝噪声是"把误差推到高频"在随机采样上的实现。
- [[Temporal Stability and Artistic Intent]] —— 时间蓝噪声 / 环形渐进 / TAA 历史重启；运动像素只保空间蓝是该页时域稳定性的一条硬限制。
- [[ReSTIR]] —— 复用谱系；"复用会让误差相关"的另一个现场（蓄水池重采样），蓝噪声 dithering 已被用于其时空重采样（Shi & Xu 2026）。
- [[Perceptual Loss]] —— 误差大小（MSE）与误差形状（FLIP / 频谱）的分工；Jin 2026 里同一批图 MSE 与 FLIP 排名相反。
- [[Schied — Spatiotemporal Variance-Guided Filtering (2017)|SVGF 2017]] —— 重建一侧：时空降噪 + 方差引导；蓝噪声是它输入侧的设计变量。
- [[Participating Media]] / [[Single Scattering]] —— 标量 STBN 的体渲染应用（自由程采样）。
- [[Shadow Mapping]] —— 矢量蓝噪声 / 软阴影采样；Jin 2026 把 AO 资源移植到软阴影（FLIP 最低但 MSE 非最优）。
- [[Real-Time Rendering]] —— 领域地图里的采样 / 重建分支。
- [[Kernel Truncation]] —— "支撑 / 截断改变误差结构"在重建域的同类现象（STBN 是"能量支撑"决定频谱）。

## Technologies

- **STBN SDK**（`NVIDIAGameWorks/SpatiotemporalBlueNoiseSDK`，含预生成 `STBN.zip`）：标量 / 矢量 / 重要性采样 mask 生成器；drop-in 替换 2D 蓝噪声纹理。
- **2D 蓝噪声纹理**：各种引擎 / 后处理里的抖动与随机种子（Dither、TAA jitter、软阴影 / AO 采样）——最常见但时间上是白噪声。
- **低差异序列 + 屏幕空间蓝噪声**（LDBN / Sobol 置换 / 蓝噪声扩散）：与 STBN 竞争的另一条路线（收敛快但时间轴有峰 / 需重启）。
- **BLUE NOISE 点集**（Mitchell 1991 一系）：离线 / 路径追踪中的样点集，不是纹理。
- **蓝噪声抖动 / 采样**：`blue-noise dithered sampling`（GF 2016）、随机卷积核稀疏采样、3DGS 逐基元重采样（SteadySplats 2026）。
- **复用感知采样资源**（Jin 2026）：采样场（3D）+ 分组映射（32-bit 块内下标），12 MiB，运行时零额外射线。

## Game Applications

1. **实时光追 AO / 软阴影 / 体积雾**：每帧 1–8 spp 的随机采样，蓝噪声让噪声"细而好看"，时间蓝噪声让 TAA / 降噪后的残差更低（STBN Fig. 1 / 7 / 9 / 13）。
2. **TAA / TSR 的抖动与历史重启**：STBN 的环形渐进去掉"全局序列必须从头开始"的限制；但运动像素只能保空间蓝（STBN §5.3）。
3. **降噪器输入**：蓝噪声输入让降噪器更不容易把噪声当结构；但复用之后要看输出频谱，不是输入（Jin 2026 的核心冷水）。
4. **随机纹理滤波 / 3DGS 重采样**：共享样本时蓝噪声会被破坏——Wronski 2025 在 quad 内加倍 STBN 能量、Jin 2026 联合优化分组。
5. **风格化 / NPR 抖动**：蓝噪声 mask 是"看起来均匀的随机"的标准工具（dither、stipple、halftone）。

## Personal Knowledge

- **Easy**：白噪声 vs 蓝噪声的观感差别（细颗粒 vs 团块）；TAA 的 EMA 历史；重要性采样按 PDF 抽方向。
- **Normal**：能量只在同帧 / 同像素非零 → 时空双轴蓝噪声；环形渐进为什么适配 TAA 重启；IS mask 用非均匀白噪声初始化；复用后优化单位从样本升到集合。
- **Hard**：$d/2 \to d/3$ 的量纲修正；V&C 三阶段排序为什么给出渐进分位数；为什么 3D 蓝噪声在 XY / Z 都不蓝；时间蓝噪声 × EMA 低通的收敛分析；式 13 的双向最近邻为什么用 Chamfer 而不是一一匹配；圆盘映射 $\phi$ 的保面积性。
- **不知道的（诚实）**：没有亲手生成过 STBN 或复算过 PSD；没读过 Ulichney 1993 / GF 2016 原文（本页对它们的描述来自 STBN 2022 的转述）。

## Learning Gap

1. **缺原始文献**：Ulichney 1993（V&C 原文）与 Georgiev & Fajardo 2016（swap / dithered sampling 原文）都没入库，本页关于它们的流程描述是二手转述。**这是本页最大的空洞。**
2. **缺"蓝不蓝"的定量判据**：知道看 PSD / DFT 图，但没有一组可操作的数（低 / 中 / 高频功率比、径向谱、各向异性、在多少样本以下有效）；Jin 2026 的 −33% / −80% 是论文自己的 ROI 读数，不是通用指标。
3. **缺"复用后"的定量模型**：知道共享会改误差结构，但写不出"给定分组与共享集，输出误差的频谱是什么"的解析关系（目前只有能量 + 优化）。
4. **缺 Dippé & Wold 1985**（*Antialiasing through Stochastic Sampling*）："误差形状"这条线的源头，与 [[Anti-Aliasing]] 共享同一个缺口。

## Next Step

1. **读两篇今日笔记**：[[Wolfe 2022 — Spatiotemporal Blue Noise Masks|Wolfe 2022]]（§4 能量改动 + §5 TAA 分析 + §7 局限）与 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]（§3.4 复用相关性 + §4.3 集距离 + §5.6 残差频谱）。
2. **可选 30 分钟实测**：拉 STBN SDK，生成一张 $64^3$ mask，用 numpy 复算 DFT(XY) / DFT(XZ) 对照 Fig. 3——把"频谱语言"从读图变成能算（也顺手验证 DIN / PSD 口径）。
3. **补经典**：Ulichney 1993（V&C）与 Georgiev & Fajardo 2016（swap）——按 STBN 的引用找开放版；若拿不到全文，至少把 STBN §3 的转述与原文核一遍。
4. **回填**：[[Anti-Aliasing]] 的 Learning Gap #1（误差形状的定量语言）与 Next Step；[[Temporal Stability and Artistic Intent]] 的时域蓝噪声段；[[ReSTIR]] 的复用谱系加 occlusion-point reuse 一支。

## Notes

- **建页日期 2026-12-24（周三，第 103 个概念）**。**建页依据**：建页前 `grep -rilE "blue noise|blue-noise|蓝噪声|蓝噪" Research --include="*.md"`（排除 `Files/`）只命中 **2 个文件**（[[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering|SteadySplats 2026]] 与 [[2026-10-08-Tabula Rasa — Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation|Tabula Rasa 2026]]，均为顺带提及），`ls Research/Concepts | grep -iE "blue|noise|stbn|bn"` **为空**；`grep -ril "ambient occlusion"` 在 Concepts / Papers 里只命中 1 篇（Sloan PRT 的转述）。**AO + 蓝噪声 + 时空采样这一整块此前无页承载**；今日同时入库 [[Wolfe 2022 — Spatiotemporal Blue Noise Masks|Wolfe 2022]]（经典·STBN 原文）与 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]（前沿·复用感知蓝噪声），两篇互为直接基座 / 直接引用（Jin 的 [20] = Wolfe）。
- **术语边界**：本页讲的是**采样噪声的频谱设计**（mask / 点集 / 时空 mask / 复用感知采样）；**几何走样**归 [[Anti-Aliasing]]；**低差异序列（Sobol / Halton / 黄金比）** 是"更快收敛但不保证蓝"的另一条路线，只作对照提及；**高斯 / 单位方差噪声（Tabula Rasa）** 是生成模型接口，不是蓝噪声。
- **一个常见误解**："蓝噪声 = 没有噪声 / 更少噪声"。错——蓝噪声不减少方差（同样样本数下 MSE 与白噪声同阶），它改的是**误差的空间 / 时间分布**；降噪后 / EMA 后的收益来自"低通滤波器对高频误差的平均效率"，不是样本本身更准。
- **第二个常见误解**："蓝噪声样本经过任意加权 / 共享仍是蓝噪声"。错——Jin 2026 的全部动机：复用让同组误差相关，输入的蓝噪声不保证输出蓝（降噪后 8.96× 的教训）。
- **库内链接**：[[Wolfe 2022 — Spatiotemporal Blue Noise Masks|Wolfe 2022]]、[[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]、[[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering|SteadySplats 2026]]、[[2026-10-08-Tabula Rasa — Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation|Tabula Rasa 2026]]、[[Anti-Aliasing]]、[[Temporal Stability and Artistic Intent]]、[[ReSTIR]]、[[Perceptual Loss]]。
- **未建页的邻居（记名）**：Ulichney 1993、Georgiev & Fajardo 2016、Heitz & Belcour 2019、Heitz et al. 2019、Ahmed & Wonka 2020、Gjoel & Svendsen 2016、Donnelly et al. 2024（FAST）、Wronski et al. 2025、Shi & Xu 2026、Sawhney et al. 2024、Dippé & Wold 1985。
