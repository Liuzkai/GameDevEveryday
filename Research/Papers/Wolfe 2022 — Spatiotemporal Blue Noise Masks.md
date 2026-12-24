---
type: paper
title: "Spatiotemporal Blue Noise Masks"
authors: ["Alan Wolfe", "Nathan Morrical", "Tomas Akenine-Möller", "Ravi Ramamoorthi"]
year: 2022
published: "2022-07"
venue: "Eurographics Symposium on Rendering (DL-only Track) 2022, pp. 117–126（DOI 10.2312/sr.20221161）"
url: "https://research.nvidia.com/publication/2022-07_spatiotemporal-blue-noise-masks"
doi: "10.2312/sr.20221161"
code: "https://github.com/NVIDIAGameWorks/SpatiotemporalBlueNoiseSDK"
project_page: "https://research.nvidia.com/publication/2022-07_spatiotemporal-blue-noise-masks"
category: ["rendering", "sampling", "blue-noise", "spatiotemporal-blue-noise", "real-time-rendering", "volumetric-rendering", "ambient-occlusion", "denoising", "classic"]
importance: A
historical_importance: 4
game_relevance: 4
production_readiness: "Industry Adopted（NVIDIA 开源 STBN SDK + 预生成 mask；drop-in 替换 2D 蓝噪声纹理；已被实时渲染研究 / Falcor / 逐基元重采样等工作直接采用）"
user_level: Normal
status: unread
aliases: ["STBN", "Spatiotemporal Blue Noise", "时空蓝噪声", "STBN masks", "Wolfe 2022"]
tags: [blue-noise, spatiotemporal, sampling, real-time-rendering, volumetric-rendering, ambient-occlusion, denoising, classic]
---

# Wolfe et al. — Spatiotemporal Blue Noise Masks (EGSR 2022)

> **一句话定位**：**把蓝噪声从「一张 2D 纹理」变成「沿时间轴也蓝的 3D 纹理（2D 空间 × 时间）」。** 做法只是把两种经典 mask 生成算法的能量函数改一行——只在"同帧内"或"同像素跨帧"时给非零能量；换来的是每帧仍空间蓝、每像素沿时间也蓝、从任意帧开头都能无缝渐进（适配 TAA 历史重启）、还能塞进重要性采样分布。

## TL;DR

**蓝噪声 mask 的空间频谱很好，但"每帧换一张独立 2D mask"在时间上就是白噪声；3D 蓝噪声既不在空间蓝也不在时间蓝；黄金比 / 低差异序列会破坏空间蓝噪声并在时间轴留下尖峰。本文不发明新采样器，而是改 void-and-cluster（标量 mask）与 Georgiev–Fajardo swap（矢量 mask）的能量函数：能量只在 $p_{xy}=q_{xy}$（同帧）或 $p_z=q_z$（同像素跨帧）时非零——于是生成的 3D 纹理在每个 XY 层内是蓝噪声、在每个像素的 Z 序列上也是蓝噪声。副产品是环形渐进（toroidal progressiveness）：任意帧索引起始都同样收敛，TAA 历史失效重启不再是问题；矢量 mask 还能用非均匀白噪声初始化实现重要性采样。**

- **标量 mask（§4.1）**：改 void-and-cluster 的能量为式 4：$E(p,q)=\exp(-\|p-q\|^2/2\sigma^2)$，**若 $p_{xy}=q_{xy}$ 或 $p_z=q_z$，否则 0**；初始二值密度 10%、$\sigma=1.9$（三轴同）；生成 $64^3$ 纹理。
- **矢量 mask（§4.2）**：改 swap 能量为式 5：$\exp(-\|p-q\|^2/\sigma_i^2-\|V_p-V_q\|^{d/3}/\sigma_s^2)$，同帧或同像素条件同上；$d/2\to d/3$（三维工作）；$\sigma_i=1.9,\sigma_s=1.0$；**用非均匀白噪声向量初始化**即可得到重要性采样的 STBN（PDF 可存 alpha 或由余弦点积导出）。
- **频谱（Fig. 3）**：2DBN 空间蓝、时间白；3DBN 两者都不蓝；GR（黄金比动画）/ HB LDBN 破坏空间蓝且在时间轴有尖峰（strobing）；**只有 STBN 在 XY 与 Z 同时压低低频**。
- **收敛与稳定性（Fig. 4/7/8/12）**：STBN 与低差异序列竞争力相当，但更稳；EMA 下不会在序列重启处出现误差尖峰；对常量函数积分，64 帧时 STBN 的 DFT 几乎只剩 DC（Fig. 8）。
- **环形渐进（§5.3）**：从帧索引 11 开始（"STBN 1/3"）与从 0 开始同样收敛；TAA 每像素历史拒绝重启时不用重置全局序列；**移动像素只保留空间蓝噪声**（不迁移采样序列）——这是全篇最大的局限。
- **应用数字**：Fig. 1 体渲染（Disney Cloud，EMA 64 帧，$\alpha=0.1$）——2DBN vs STBN：RMSE 0.25 vs **0.16**、1-SSIM 0.21 vs **0.12**、FLIP 0.10 vs **0.07**（≈ −36% / −43% / −30%）；Fig. 7 RTAO：TAA 静止时 STBN 收敛最好，运动时等价于空间蓝噪声；Fig. 11 随机卷积 IS-STBN 最低 RMSE；Fig. 13 PICA PICA 降噪后 STBN 噪声更少。
- **冷水**：① TAA 下**移动像素**无法同时保住空间与时间蓝噪声（只能选空间）；② 1 spp 下只有不动的像素收敛优于白噪声；③ 重要性采样受 8-bit 量化影响；④ 标量 mask 用 V&C 质量明显好于 swap 的 Vec1，swap 更慢且靠阈值 / 最大交换次数停；⑤ 没有与全部现有低差异采样器的理论比较——只是"更稳"的实证。

![[Research/Files/Pictures/Wolfe 2022 — 图1 STBN 与 2D 蓝噪声的体渲染 EMA 对照.png]]
**读图**：左 = Disney Cloud 随机单次散射（自由程用蓝噪声 mask 采样），左半 2D 蓝噪声（帧间白噪声 ⇒ 时间上难滤），中 = STBN（时间也蓝 ⇒ 易滤）；右 = 主图裁剪 + 空间 DFT(XY) 与时间 DFT(ZY)：2DBN 的 ZY 只在中频附近有能量（白噪声），STBN 的 ZY 低频被压暗。**注意 2DBN 的 XY 也蓝——STBN 没牺牲空间换时间。**（Fig. 1，Wolfe et al. 2022）

## Problem

**把"蓝噪声"从 2D 推广到时空，不是把 2D mask 多渲染几帧那么简单。**

1. **实时渲染靠时间摊薄采样**：TAA 用 EMA 在时间上积分；体渲染 / AO / 软阴影每帧 1 spp 或几 spp；显示器与视觉系统本身也在做隐式时间积分。**时间轴上的样本分布好不好，直接决定 EMA 收敛得多准、画面稳不稳。**
2. **2D 蓝噪声的"帧间白噪声"问题**：每帧独立生成一张蓝噪声 mask → 每帧内部空间蓝，但同一像素沿时间是**白噪声** ⇒ 低频时间噪声。TAA 会把它们平均掉一部分，但收敛速度仍是白噪声速度，且滤波时更容易出现时间上的 flicker / boil。
3. **3D 蓝噪声的陷阱**：直观做法是把 2D mask 叠成 3D 蓝噪声——但 3D 欧氏距离的邻居包含相邻帧的**所有像素**，能量会跨帧跨像素扩散；结果在 XY 切片看既不是蓝噪声、在 Z 方向也不是蓝噪声（Fig. 3 的 3DBN 列）。**时空的"邻域"应该是两条轴：同帧的像素、同像素的帧——而不是 3D 球。**
4. **低差异 / 黄金比序列的代价**：GR 动画（黄金比 Cranley–Patterson 旋转）或 LDBN 收敛快，但会破坏空间蓝噪声；GR 在序列周期性重启处出现误差尖峰；TAA 历史拒绝后每个像素从序列中间重启，全局渐进序列的意义被打断。
5. **重要性采样与蓝噪声的冲突**：渲染常用重要性采样（余弦加权半球、HDR 环境），但把样本经过重要性采样函数变形会破坏分布的空间蓝噪声性质（CRW09）——开发者被迫在"重要性采样"和"好采样序列"之间二选一。

**目标**：生成一种 mask，**空间蓝噪声与时间蓝噪声同时成立、从任意时间索引都能无缝开始、且允许任意 PDF（重要性采样）**，成本是"drop-in 替换现有 2D 蓝噪声纹理"。

## Historical Context

```text
1983  Yellott             视网膜光感受器分布呈蓝噪声样（生理学源头）
1987/1992 Ulichney        数字半色调：blue-noise mask 的提出
1991  Mitchell            渲染侧：蓝噪声采样点集（图形学入门）
1993 ★ Ulichney           void-and-cluster（V&C）：可渐进排序的标量蓝噪声 mask
2016  Georgiev & Fajardo  blue-noise dithered sampling：swap 算法生成矢量 mask
2016  Gjoel & Svendsen    实时渲染蓝噪声综述（时间上仍是白噪声）
2019  Heitz & Belcour     LDBN：每像素随机种子重排成屏幕空间蓝噪声
2019  Heitz et al.        低差异序列 + 屏幕空间蓝噪声分布（SIGGRAPH talks）
2020  Ahmed & Wonka       屏幕空间蓝噪声扩散（像素层次排序映射到 1D LDS）
2022 ★ 本文               STBN：能量只在同帧或同像素跨帧非零 → 时空蓝噪声
2024  Donnelly et al.     FAST：把重建滤波器写进时空采样目标
2025  Wronski et al.      随机纹理滤波的样本复用 + 在 2×2 quad 内加倍 STBN 能量
2026  Jin et al.          复用感知蓝噪声：共享集核 + 分组联合优化（今日前沿）
```

**没变的那一句**：**「mask 的排序 / 交换由能量决定，能量决定频谱」**（Ulichney 1993 → GF 2016 → 本文 2022）；变的是**能量作用的空间从 2D 变成"2D 空间 × 1D 时间"两条轴**，以及**"渐进序列"从"从第 0 帧开始"变成"从任意帧开始都成立"**。

## Previous Work

1. **标量 mask：void-and-cluster（Ulichney 1993）**：二值初始图案（<50% 像素随机点亮）→ 反复关掉"最紧的簇"、点亮"最大的洞"直到二者重合 → 通过关簇排序得到渐进序列（phase 1）→ 点亮最大洞到半满（phase 2）→ 反转再关簇排序（phase 3）；浮点值 = 排序 / 总像素数。本文直接改它的能量函数（式 4）。
2. **矢量 mask：swap（Georgiev & Fajardo 2016）**：初始化为均匀白噪声，随机交换像素对，能量下降才接受；能量 = 位置高斯 × 值距离高斯（式 3）；本文改它的能量（式 5）并利用"可初始化非均匀白噪声"做重要性采样。
3. **空间蓝噪声 + 时间低差异**：Heitz & Belcour 2019（每像素种子重排）、Heitz et al. 2019（每像素 Sobol 置换）、Ahmed & Wonka 2020（屏幕空间蓝噪声扩散）、Gjoel & Svendsen 2016（实时蓝噪声但不做时间）。**共同问题：要么时间白噪声，要么空间质量被破坏，要么时间轴有尖峰。**
4. **3D 蓝噪声**：把 2D mask 叠加成 3D —— 已被本文 Fig. 3 实证否定（空间、时间都不蓝）。
5. **重要性采样**：传统上先有均匀低差异 / 蓝噪声样本、再经过重要性采样变形，变形会破坏蓝噪声（CRW09）；本文的"用非均匀白噪声初始化"把重要性采样**放进生成过程**而不是之后变形。
6. **降噪合作**：SVGF [SKW∗17, SPD18] 已表明降噪器受益于空间蓝噪声；本文进一步显示时空蓝噪声在时空滤波后降得更多（Fig. 13）。

## Core Idea

### ① 一条能量，两条轴

不改算法框架，只改能量函数。**标量 mask（式 4）**：

$$E(p,q)=\begin{cases}\exp\!\Big(-\dfrac{\|p-q\|^2}{2\sigma^2}\Big),& p_{xy}=q_{xy}\ \text{or}\ p_z=q_z\\[4pt] 0,&\text{otherwise}\end{cases}$$

- **$p_z=q_z$（同一帧）** ⇒ 同一张 2D 切片内所有像素按 2D 距离互相排斥 = **空间蓝噪声**；**$p_{xy}=q_{xy}$（同一像素跨帧）** ⇒ 同一位置沿时间的 1D 排斥 = **时间蓝噪声**。**既不同帧又不同像素的斜向样本对不交互**——这就是与 3D 蓝噪声的关键区别：3D 球邻域会让相邻帧的邻居像素互相排斥，把能量摊薄到三维，结果两边都不蓝。
  - 记法提醒：原文式 4 写作 `if pxy = qxy or pz = qz`，随后那句说明把 first / second 的对应说反了；按坐标定义（$p=(p_{xy},p_z)$）理解即可——$p_{xy}=q_{xy}$ 是同一像素（时间轴），$p_z=q_z$ 是同一帧（空间轴）。

**矢量 mask（式 5）**：

$$E(p,q)=\begin{cases}\exp\!\Big(-\dfrac{\|p-q\|^2}{\sigma_i^2}-\dfrac{\|V_p-V_q\|^{d/3}}{\sigma_s^2}\Big),& p_{xy}=q_{xy}\ \text{or}\ p_z=q_z\\[4pt] 0,&\text{otherwise}\end{cases}$$

- 与 GF 2016 的式 3 相比：**多了一维 ⇒ 指数从 $d/2$ 改成 $d/3$**（$d$ 为向量维数；修正"d 维空间平均点距 vs 2D mask"的量纲）；$\sigma_i=1.9,\sigma_s=1.0$（GF 原推荐 $\sigma_i=2.1,\sigma_s=1.0$）。
- **重要性采样**：把纹理**初始化为非均匀白噪声向量**（按目标 PDF 采样）再跑 swap——交换只重排已有的值，分布不变，但空间/时间相关性被优化成蓝噪声。PDF 可存 alpha 通道，或（余弦加权半球）直接从向量点积导出。**"先重要性采样再变形"会破坏蓝噪声；"先用目标分布采样、再优化排列"不会。**

### ② 生成流程（不改算法，只改能量）

- **标量（§4.1）**：V&C 三阶段（建二值蓝噪声集 → 排序出渐进序列）照旧；初始密度 10%，$\sigma=1.9$，分辨率 $64^3$（时空 64×64 像素 × 64 帧）；每个像素的最终值 = 排序 / 总像素数。
- **矢量（§4.2）**：白噪声初始化 → 随机交换像素对，能量下降才接受 → 停止条件为误差阈值或最大交换次数（可调）。swap 也能做标量，但比 V&C 慢、质量差（Fig. 5 的 Scalar(V&C) vs Vec 1）。
- **为什么"简单改动"是优点**：STBN 可直接套进现有的蓝噪声生成器与管线；论文强调这是 "easy to implement and adopt, especially where blue noise masks are already being used"。

### ③ 频谱：为什么 3D 蓝噪声不对

Fig. 3 是六种 mask 的"单张 DFT(XY) / 平均 DFT(XY) / 平均 DFT(XZ)"对照：

| mask | 空间（XY） | 时间（Z） |
|---|---|---|
| 2DBN（每帧独立） | 蓝 | 白（每帧独立） |
| 3DBN（三维整体） | **不蓝** | **不蓝** |
| GR（黄金比动画） | 空间质量受损 | 有尖峰（strobing） |
| HB LDBN | 空间受损 | 有尖峰 |
| **STBN（本文）** | **蓝** | **蓝**（低频被压暗） |

- **DFT(XZ)** 是把每个像素沿时间轴的频谱平均——STBN 在时间轴中心低频处是暗的，2DBN 在时间轴是亮的（白噪声），3DBN 在空间与时间都不暗。
- 注意论文用 DFT（假设无限周期重复）来展示频谱 ⇒ **mask 的周期性与环形渐进是同一件事的两面**（见 ⑤）。

### ④ 环形渐进（toroidal progressiveness）与 TAA

- **V&C 的排序序列是"渐进"的**：排序第 $k$ 的值只依赖前 $k$ 个点；**STBN 把它做成环形的**：任意帧索引起始，序列的统计性质不变（因为时间轴是周期平铺的）。
- **为什么这对 TAA 重要**：TAA 用 EMA 累积历史；当历史被拒绝（disocclusion 等）时，**每个像素在自己独立的时间线上重启**。全局渐进序列（如 Sobol / 黄金比）要求从头开始，重启后从序列中间进入就失去低差异性质 ⇒ 必须频繁重启全局序列，限制有效样本数。STBN **从任意索引开始都是同一条无缝序列**：Fig. 4 的 "STBN 1/3"（从帧索引 11 开始）与 "STBN"（从 0 开始）收敛曲线重合。
- **GR 的尖峰**：黄金比序列为避免数值问题必须周期性重启，重启处出现误差尖峰与采样不连续；STBN 没有这个"缝"。
- **EMA 的 plateau**：Fig. 4 左半（EMA，$\alpha=0.1$）曲线最终趋于**偏差值**（漏积分器），不是零——这是 TAA 作为动态场景积分器的固有性质；论文用 EMA 模拟"无重投影、无运动向量、无历史拒绝的 TAA"。

### ⑤ 运动像素的取舍（最大的局限，但也是明确的设计决定）

- TAA 下像素在动：像素历史从旧位置迁移，但**采样序列不迁移**。若要同时保持空间蓝噪声和时间蓝噪声，移动像素必须二选一：
  - 留在旧像素的序列上 ⇒ 破坏空间蓝噪声（相邻像素又可能拿到相似样本）；
  - 换到新位置的序列 ⇒ 破坏时间蓝噪声（时间序列被打断）。
- 本文选**保空间**：不迁移序列，像素每帧读当前像素位置的 STBN。结果：**静止像素**时间+空间都蓝、收敛最好；**移动像素**等价于纯空间蓝噪声（Fig. 7 的 TAA (Moving)）。
- 论文的 future work：让同一运动区域（例如运动物体表面）的像素在运动后保留各自序列——即"按运动区域迁移序列"。

## Technical Approach

### 实验与评估设置（§5–6）

- **标量 mask**：$64^3$（64×64 像素 × 64 帧），对比 STBN / 2DBN / 3DBN / HB LDBN / GR（GR = 单张 2D 蓝噪声 + 黄金比 Cranley–Patterson 旋转，等价于黄金比 rank-1 格子）。
- **简单函数积分（Fig. 4）**：每帧一张 64×64 纹理、帧数到 $2^{27}$；六种函数（Ramp / Step / Sine 的 EMA 与 MC 版本）；EMA $\alpha=0.1$；y 轴 RMSE 对数刻度。**注意**：这些是 1D（沿时间）函数的积分，不是图像。
- **矢量 mask（Fig. 6）**：2D 函数（Circle / Gauss / Step），对比 White / 2DBN / Scalar STBN（两个像素偏移读两个值）/ IS-STBN / STBN（均匀 2D 向量）。
- **RTAO（Fig. 7、9）**：每像素从 3D mask 读一个单位向量作为 AO 射线方向；命中距离在 $[0,T]$（场景相关最大 AO 距离）线性插值"全阴影 → 全亮"，再乘入射角余弦。对比 White / Vector STBN / Vec2 Blue2D × White / White × Sobol；MC 与 TAA（Still / Moving）三列。
- **体渲染（Fig. 1、12）**：单次散射非均匀介质（Disney Cloud），自由程用标量 mask 采样（式 6–7 的随机 ray marching）；对比 2D BN / 2D BN+GR / HB LDBN / STBN / White；MC 与 EMA。
- **随机卷积（Fig. 10、11）**：1 spp 随机卷积（大核稀疏采样 + 除以 PDF），对比 White Uniform / White IS / 2DBN IS / STBN IS。
- **降噪（Fig. 13）**：PICA PICA 光线追踪框架 + 时空降噪滤波；渲染端分别用 2D 蓝噪声 vs STBN。
- **指标**：RMSE、1-SSIM、FLIP（Fig. 1）；其余多为 RMSE 收敛曲线。
- **硬件 / 分辨率**：论文未强调（渲染图分辨率与场景见原文及补充材料）；掩码均为 $64^3$ 级别。

### 关键数字

| 实验 | 对照 | 读数 |
|---|---|---|
| Fig. 1 体渲染（Disney Cloud，EMA 64 帧，$\alpha=0.1$） | 2DBN vs STBN | RMSE 0.25 → **0.16**；1-SSIM 0.21 → **0.12**；FLIP 0.10 → **0.07**；即再降 **36% / 43% / 30%**（原文措辞：further reduces 36% RMSE / 43% SSIM / 30% FLIP） |
| Fig. 4 简单函数（EMA / MC） | STBN vs 白噪声 / 2DBN / GR / HB LDBN | STBN 与低差异序列竞争力相当但更稳；2DBN 与白噪声收敛相同（时间白噪声）；STBN 1/3 与 STBN 收敛重合（环形渐进） |
| Fig. 7 RTAO 收敛 | White / Vector STBN / Vec2 Blue2D×White / White×Sobol | MC 低样本：STBN 与 White×Sobol 最好；TAA 静止：STBN 最好；TAA 运动：STBN ≈ 空间蓝噪声 |
| Fig. 9 RTAO 图 | 同上 | MC 4 samples / TAA 64 帧下 STBN 质量最好；只有它在空间与时间都蓝 |
| Fig. 11 随机卷积 | White / White IS / Vec2 Blue2D IS / Vector STBN IS | IS-STBN 最低 RMSE；时间上白噪声的 Vector Blue2D IS 与 IS 白噪声收敛相近（Fig. 10 同样） |
| Fig. 12 体渲染收敛 | 2D BN / 2D BN+GR / HB LDBN / STBN / White | STBN 与两条 LDS 竞争力相当，但更稳，EMA 下没有序列重启的缝 |
| Fig. 8 常量函数积分（64 张纹理） | Blue2D vs STBN | 两者空间都蓝；STBN 的积分图显著更快收敛到期望值（DFT 只剩 DC） |
| Fig. 13 降噪 | 2D 蓝噪声 vs STBN（PICA PICA 时空滤波） | STBN 的最终图像噪声更低（"reduced to a greater extent"） |

### 频谱与渐进性的两个机制解释

- **为什么"只在同帧或同像素交互"就能时间蓝**：对固定像素 $(x,y)$，沿 $z$ 方向只有它自己与自己的帧间交互（1D 能量 = 相邻帧排斥），这等价于对每个像素独立做一条 1D 蓝噪声序列；同时对固定帧 $z$，所有像素之间按 2D 距离排斥（空间 2D 蓝噪声）。两条轴**解耦**，所以互不破坏。
- **为什么 3D 蓝噪声不行**：3D 球邻域让"同帧但远像素"与"同像素但远帧"也参与能量，等价于把有限样本预算摊到 $O(r^3)$ 个邻居上；每个切片看到的投影不再是 2D 蓝噪声，每条时间序列也不再是 1D 蓝噪声。
- **环形渐进 = 周期平铺 + V&C 排序的平移不变性**：时间轴周期 $F$（64 帧），排序序列在环上均匀；任意起点只是环上换一个切口，统计不变。

## Key Contribution

1. **首个同时空间 + 时间蓝噪声的 mask 生成方法**（标量与矢量），且**只是改能量函数**——易实现、易采用、可直接替换现有 2D 蓝噪声纹理。
2. **把"时间轴"正确建模为第二条轴而不是第三个空间维**：条件 $p_{xy}=q_{xy}$ 或 $p_z=q_z$（同像素跨帧 / 同帧内），得到时空蓝噪声而不是失败的 3D 蓝噪声；并用频谱（Fig. 3）与收敛（Fig. 4/7/8）双重验证。
3. **环形渐进**：任意帧索引起点都无缝 —— 直接对应 TAA 历史拒绝 / 逐像素重启的工程现实，替代需要周期性重启的全局低差异序列。
4. **重要性采样蓝噪声 mask**：用非均匀白噪声初始化，把重要性采样放进生成过程而不是事后变形；可用于余弦加权半球、HDR 环境等（Fig. 5 的 Cosine Unit Vec 3 / Image Unit Vec 3）。
5. **一套实证应用**：标量（体渲染）、矢量（RTAO）、重要性采样矢量（随机卷积）、降噪（PICA PICA 时空滤波）——覆盖实时渲染最需要低样本噪声的几条线。
6. **开源 SDK + 预生成 mask**：`NVIDIAGameWorks/SpatiotemporalBlueNoiseSDK`（含 `STBN.zip` 预生成纹理）——这是它能成为"事实标准 drop-in"的工程原因。

## Why It Works

1. **能量支撑决定相关结构**：能量非零的地方就是样本互相排斥的地方。把支撑限制在"同帧"与"同像素跨帧"两条线上，等价于同时要求"每帧是一张 2D 蓝噪声"与"每像素是一条 1D 蓝噪声"；两条约束不冲突，因为它们在 $(x,y,z)$ 空间中只交于一个点——**能量预算没有被斜向的邻居分走**。
2. **V&C / swap 只依赖能量函数**：两种算法都是"按能量排序 / 按能量交换"，所以替换能量就能换出新的频谱，不需要新框架。
3. **环形平铺 = 任意起点等价**：时间轴周期化后，序列在环上均匀，任意帧索引只是旋转；TAA 的重启不再需要回到 0。
4. **时间蓝噪声改善 EMA / 降噪**：EMA 是低通；白噪声的时间误差在每个频段都有功率，低通只能按 $1/\alpha$ 摊；时间蓝噪声把低频压掉，EMA 稳态方差更小且无低频漂移——Fig. 8 的常量函数积分最干净地显示了这一点。
5. **权重与值解耦**：位置权重（$\sigma_i$ / $\sigma$）控制"多远算邻居"，值权重（$\sigma_s$）控制"样本值多近算相似"；2D 时 $d/2$、3D 时 $d/3$ 的指数修正是为了让值距离的量纲与位置距离可比（论文沿用 GF 的推导思路）。

## Limitations

- **TAA 下的运动像素**：论文自认的最大局限——移动像素要么保空间、要么保时间，本文选保空间；运动时等价于空间蓝噪声（Fig. 7 TAA Moving）。1 spp 下只有不动的像素收敛优于白噪声。
- **标量 mask 用 swap 的质量差**：V&C 生成的标量 mask 明显优于 swap 的 Vec1（Fig. 5）；swap 更慢、停止靠误差阈值或最大交换次数（超参）。
- **重要性采样的量化误差**：矢量与 PDF 存成 8 bit 通道，IS mask 有可察觉的精度损失（原文 §6.3 自述）。
- **"更稳"是实证不是定理**：与低差异序列（GR / HB LDBN）的比较是收敛曲线 + 频谱，没有给出误差上界 / 理论保证；"STBN 与 LDS 竞争力相当"是读图结论。
- **只在有限应用上验证**：体渲染、RTAO、随机卷积、PICA PICA 降噪；没有端到端游戏管线、没有运动场景的 TAA 评估（只有 AO 的 Still / Moving 图 7）、没有与神经降噪器联合测试。
- **维度 / 分辨率固定**：$64^3$ mask；更高维（4D+）的推广只在补充材料提及；时间轴长度 = 64 帧，更长周期需重新生成。
- **2DBN 的基线是"每帧独立 2D BN"**：不是所有"2D 蓝噪声用法"都这么用（有的会做帧间抖动或序列错位），论文没有逐一比较所有工程变体。

## Game Development Relevance

- **它解决的是哪一类问题**：实时渲染里"每帧只有 1–8 个样本 + 时间累积 / 降噪"的所有效果——RTAO、软阴影、屏幕空间反射、体积雾 / 云、景深、抖动（jitter）与降噪器的输入噪声。
- **直接的工程价值**：
  1. **drop-in**：把 2D 蓝噪声纹理换成 STBN 3D 纹理（`Texture3D`，$64^3$ 单通道标量或 3 通道单位向量），采样坐标 $(x \bmod 64,\ y \bmod 64,\ \text{frame} \bmod 64)$；运行时代价几乎为零。NVIDIA 开源了 SDK 与预生成 mask。
  2. **TAA 重启无缝**：TAA / TSR 的历史拒绝、分辨率缩放导致的重投影重置，不再需要"全局序列从头开始"——STBN 从任意帧索引开始都是同一条质量序列。
  3. **降噪器友好**：Fig. 13（PICA PICA 时空滤波）与 Fig. 8（常量积分）表明时间蓝噪声让时空滤波后的噪声更低；对今天的 DLSS / TSR / 神经降噪管线是一个免费输入质量增益。
  4. **重要性采样**：体积散射（余弦加权）、环境光（HDR PDF）等需要非均匀分布的场合，可直接生成 IS-STBN（用非均匀白噪声初始化）。
- **注意事项**：
  - **运动像素**：TAA 下移动像素只保空间蓝噪声——镜头快速平移 / 角色快速运动时，时间蓝噪声的收益会退化到"与普通 2D 蓝噪声相同"；但不会更差（论文：does no worse than purely spatial blue noise）。
  - **mask 是周期平铺的**：64 帧周期；若 TAA 历史很长、或静态镜头累积上百帧，周期边界会重复（通常被噪声 / 运动掩盖，但做离线影片 / 超长曝光预览时要注意）。
  - **与 AO 复用的交互**：STBN 的"每像素一条时间序列"假设样本只被本像素使用；一旦样本被相邻像素共享（occlusion-point reuse），输入蓝噪声不再保证输出蓝噪声——这正是 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]] 要修的问题。
- **落地位置**：引擎侧只需一张 3D 纹理 + 采样约定（帧计数 mod 64、像素坐标 mod 64）；无代码改动风险极低。**风险点是"你以为蓝输入就蓝输出"**——在复用 / 模糊 / 重加权之后要重新看输出频谱（见 [[Blue Noise]] 的"复用之后"一节）。

## Unreal Engine Relevance

- **UE 没有内置 STBN 资产**：UE 的光追 AO、光追软阴影、体积雾、TSR jitter 等各自采样自己的随机序列（部分用 2D 蓝噪声 / Halton / 引擎噪声纹理）。**STBN 不是引擎现成开关**，但可以打成 `Texture3D` 资产接入自研或改造的采样 pass。
- **可接入的位置**：
  1. **自研 / 改造的光追 AO 或软阴影 pass**：把"2D 蓝噪声纹理 + 帧变化"换成"STBN 3D 纹理"；采样方向 = `tex3D(stbn, float3(pixel.xy % 64, frame % 64))`（标量用单通道，AO 用三通道单位向量）。
  2. **体积雾 / 云**：自由程采样（Eq. 6–7 的随机 ray marching）可直接用标量 STBN。
  3. **TSR / 后处理降噪的抖动**：jitter 序列若换成时间蓝噪声，可降低历史累积后的低频残差；但 UE 的 TSR 有自己的抖动与历史逻辑，需实测（论文没有测 UE）。
  4. **与 Lumen 的关系**：Lumen 的 AO / 屏幕空间追踪有自己的采样与降噪设计，STBN 不是其输入；若自建 RTAO 通道，可独立使用。
- **移植时的坑**：
  - UE 的 `Texture3D` 采样按 $(x,y,z)$ 映射到 $(x \bmod 64, y \bmod 64, \text{帧} \bmod 64)$，注意 UE 的 UVW 坐标与像素中心对齐（`floor(pixel)`）。
  - 分辨率缩放（动态分辨率 / TSR 屏幕百分比）时像素坐标会变；STBN 的空间部分是按 1:1 像素设计的——按缩放后的像素坐标采样会改变频谱（论文未测动态分辨率；做原型要用固定内部像素坐标或按比例缩放坐标验证）。
  - 运动像素的时间蓝噪声收益会降为空间蓝噪声（见局限性）；TAA 关闭时 CONVERGENCE 提升来自"每像素时间序列蓝"的 MC 积分，而非 TAA。

## Technology Evolution

```text
1983  Yellott               视网膜蓝噪声分布
1987/1992 Ulichney          数字半色调 blue-noise mask
1991  Mitchell              渲染中的蓝噪声点集
1993  Ulichney              void-and-cluster：标量 mask + 渐进排序
2016  Georgiev & Fajardo    blue-noise dithered sampling（swap 矢量 mask）
2019  Heitz & Belcour       LDBN：屏幕空间蓝噪声低差异
2019  Heitz et al.          低差异 + 屏幕蓝噪声
2020  Ahmed & Wonka         屏幕空间蓝噪声扩散
2022 ★ Wolfe et al.          STBN：能量只在同帧 / 同像素跨帧非零 → 时空蓝噪声
                              · 标量 V&C + 矢量 swap；IS 初始化；环形渐进
                              · $64^3$ mask；SDK + 预生成纹理开源
2024  Donnelly et al.        FAST：滤波器感知的时空采样目标
2025  Wronski et al.         稀疏样本复用 + 在 2×2 quad 内加倍 STBN 能量
2026  Jin et al.             复用感知蓝噪声：共享集核 + 分组联合优化（本库今日前沿）
```

**没变的那一句**：**"用能量定义样本之间该有多像，再由能量排序 / 交换出 mask"**；变的是**能量的支撑从 2D 邻域变成"同帧 ∪ 同像素"两条轴**（2022），再变成**集合层面的核 + 分组映射**（2026）。**蓝噪声的"单位"在四年里从样本（2022）升到集合（2026）。**

## Relationships

### Based On

- **Ulichney 1993（void-and-cluster）** —— 标量 mask 的算法骨架 + 渐进排序；本文只改其能量（式 1 → 式 4）。
- **Georgiev & Fajardo 2016（blue-noise dithered sampling）** —— 矢量 mask 的 swap 算法 + 能量形式（式 3 → 式 5）；$d/2 \to d/3$ 的修正。
- **Heitz & Belcour 2019 / Heitz et al. 2019 / Ahmed & Wonka 2020** —— 空间蓝噪声 + 低差异的对照；本文的频谱 / 收敛基线。
- **Gjoel & Svendsen 2016** —— 实时蓝噪声的综述背景；其"动画即白噪声"的做法正是本文要改的现状。

### Extends

- [[Blue Noise]]（今日新建，第 103 个概念）—— 从"2D 蓝噪声"扩到"时空蓝噪声"；提供本页光谱、能量、算法、应用的全部一手材料。
- [[Anti-Aliasing]] —— "误差形状比误差大小重要"的经典表述（Dippé & Wold 1985）在时空域的工程化：STBN 是"把误差推到高频"的 2D→3D 工具。
- [[Temporal Stability and Artistic Intent]] —— 时间蓝噪声 / 环形渐进 / TAA 历史重启的接口；运动像素只能保空间蓝噪声是对该页时域稳定性问题的一条硬约束。
- [[Participating Media]] / [[Single Scattering]] —— 标量 STBN 的体渲染应用（自由程采样）。
- [[Shadow Mapping]] / AO（[[Blue Noise]] 页面内）—— 矢量 STBN 的 RTAO 与软阴影应用。
- [[ReSTIR]] —— 后续把蓝噪声用于蓄水池时空重采样（Shi & Xu 2026）的直接前置。

### Contrasts

- **每帧独立 2D 蓝噪声（2DBN）**：空间蓝、时间白（Fig. 3）；STBN 保持空间蓝的同时让时间也蓝。
- **3D 蓝噪声（3DBN）**：把时间当第三空间维——空间、时间都不蓝（Fig. 3）；STBN 只在同帧 / 同像素两条轴给能量。
- **GR（黄金比动画）**：时间低差异但破坏空间蓝噪声，且周期性重启产生误差尖峰（Fig. 4）。
- **HB LDBN（Heitz & Belcour 2019）**：同上的时间尖峰 + 空间质量受损；STBN 用环形渐进避开重启问题。
- **FAST（Donnelly et al. 2024）**：把重建滤波器的解析损失写进时空采样；STBN 只塑采样输入、不规定滤波器——两者正交，可组合。
- **Wronski et al. 2025**：在固定 $2\times2$ quad 内加倍 STBN 能量以应对共享复用；STBN 自身假设样本无共享——**复用下的蓝噪声**由 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]] 接手。

### Related

- [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]（今日前沿）—— 直接引用本文（[20]），式 5 就是本文的矢量能量；把单样本能量换成共享集核。
- [[2026-10-04-SteadySplats — Resampling of Low-Variance Gaussians for High-Fidelity Stochastic Rendering|SteadySplats 2026]] —— 逐基元 STBN 蓝噪声用于 3DGS 重采样（约 3 spp 后有小而持续的增益）。
- [[2026-10-08-Tabula Rasa — Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation|Tabula Rasa 2026]] —— 对照：那边制造**时间相关 + 单位方差的高斯噪声**（生成模型接口），留空间侧（蓝噪声）作未来工作；本文是空间 + 时间都蓝的 mask。
- [[Schied — Spatiotemporal Variance-Guided Filtering (2017)|SVGF 2017]] —— 时空降噪的另一半；STBN 的降噪合作（Fig. 13）与 SVGF 的"方差引导"是输入噪声 × 重建滤波器的两端。
- [[Perceptual Loss]] —— Fig. 1 用了 RMSE / 1-SSIM / FLIP 三个指标，三者方向一致（STBN 全胜）但量级不同（36% / 43% / 30%）。
- [[Real-Time Rendering]] —— 领域地图的采样 / 重建分支。

### Followed By

- **Jin et al. 2026（今日前沿）** —— 复用感知蓝噪声：把 STBN 的样本级能量推广到共享集 + 分组。
- **Wronski et al. 2025** —— 随机纹理滤波的样本复用：在 2×2 quad 内加倍 STBN 能量；说明"复用会改变蓝噪声"已成为共同认识。
- **SteadySplats 2026** —— 逐基元 STBN 用于 3DGS 的空间 / 时间重采样。
- **Shi & Xu 2026** —— 蓝噪声抖动 + 蓄水池时空重采样（ReSTIR）。
- **Donnelly et al. 2024（FAST）** —— 滤波器感知的时空采样目标（与 STBN 正交，可组合）。
- **后续工具链**：NVIDIA 开源 SDK / 预生成 mask 被 Falcor、RTX 研究项目与多个后续论文直接采用（本库 2026 的两篇论文即为例证）。

## Personal Knowledge State

`Normal`。

**Easy 入口**：白噪声 / 蓝噪声的区别（蓝 = 没有低频团块）；dithering / halftoning 的直观；TAA 的 EMA 历史累积；高斯权重（离得近权重高）；"重要性采样 = 按 PDF 抽样"。

**Normal 的核心是四条**：

1. **一条能量两条轴**：$E(p,q)$ 只在同帧（$p_z=q_z$）或同像素跨帧（$p_{xy}=q_{xy}$）非零；标量用 V&C（式 4，$\sigma=1.9$、初始密度 10%），矢量用 swap（式 5，$\sigma_i=1.9$、$\sigma_s=1.0$、$d/3$）。
2. **为什么不是 3D 蓝噪声**：3D 球邻域把能量摊到斜向邻居，空间 / 时间都不蓝（Fig. 3）；两条轴解耦才同时蓝。
3. **环形渐进**：时间周期平铺 + V&C 排序 ⇒ 任意帧索引起点都同质量；TAA 历史拒绝 / 逐像素重启不再需要全局序列从头开始（"STBN 1/3" 与 "STBN" 重合）。
4. **重要性采样**：用目标 PDF 的非均匀白噪声初始化再优化排列，而不是"先均匀蓝噪声再变形"；PDF 存 alpha 或从余弦点积导出。**代价是 8-bit 量化误差**。

**Hard**：

- 为什么 $d/2$ 在 3D 时空里要改成 $d/3$（向量维数 $d$ 的样本在 $d$ 维空间的平均点距与 2D mask 的尺度对齐；GF 2016 的式 3 是 2D 空间，$d/2$ 修正值距离的量纲；多一维时间后分母变 3）。
- V&C 三阶段（二值化 → phase 1/2/3 排序）为什么产生渐进序列、为什么排序值可以当作均匀分布的分位数；环形化（时间周期）如何让"渐进"变成"任意起点"。
- TAA 下的权衡：为什么移动像素不能同时保空间与时间蓝噪声；"不迁移序列"为什么保空间蓝、失去时间蓝；为什么静止像素的收益会随像素开始运动而被"带着走"（论文的说法：quality will be carried around）。
- 时间蓝噪声为什么在 EMA 下收敛得更低（低通滤波 × 时间频谱）；Fig. 8 常量函数积分的 DFT 为什么最能说明问题。
- 重要性采样 mask 的生成：初始化非均匀白噪声 → swap 只交换不改变边际分布 → 保持 PDF；为什么"事后变形"会破坏蓝噪声（CRW09）。
- 3D 蓝噪声为什么空间也不蓝（切片投影的 2D 频谱被三维壳层能量污染）。

## Learning Value

- **对做实时渲染的人**：**这是一张可以立刻换的纹理**——STBN 是 2D 蓝噪声的 drop-in 替代；理解"时间蓝噪声"与"环形渐进"后，看任何 TAA / 降噪 / 低样本效果的噪声预算都会多一维（时间轴的频谱）。同时记住它的盲区：**移动像素只保空间蓝**、**复用之后蓝输入不保证蓝输出**。
- **对做采样 / 优化的人**：**改能量而不是改算法**的最小改动范式——V&C / swap 的骨架不动，只把支撑从 2D 邻域改成"同帧 ∪ 同像素"，就得到一个新家族（时空蓝噪声）。类似的"约束支撑 = 约束相关结构"的思路可以迁移到任何基于能量的采样设计。
- **对做体渲染 / AO 的人**：标量 STBN 用于自由程、矢量 STBN 用于半球方向（可 IS）——两个最直接的应用模板（Fig. 1 / Fig. 9）。
- **对做降噪的人**：输入噪声的时空频谱与滤波器匹配；Fig. 8 的"常量函数 + EMA"是验证"我的 TAA 到底在积什么"的最小实验。
- **对读论文的人**：这篇的强处是"改一行能量 + 完整频谱证据 + 开源"；弱处是"更稳"只有实证没有上界、运动像素的局限被明确写下——**好的系统论文会把"哪里不行"写进结论**（§7）。

## Visualization

![[Research/Files/Pictures/Wolfe 2022 — 图1 STBN 与 2D 蓝噪声的体渲染 EMA 对照.png]]
**读图**：Disney Cloud 单次散射，EMA $\alpha=0.1$；左 = 2DBN（时间白噪声）、中 = STBN；右 = 裁剪 + 空间 DFT(XY) 与时间 DFT(ZY)。**2DBN 的 ZY 谱在低频处有能量（白），STBN 的 ZY 低频压暗；两者的 XY 都蓝。**（Fig. 1，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图2 三种蓝噪声 mask 的能量函数示意.png]]
**读图**：三种能量支撑——2D 蓝噪声（切片独立，切片间不交互）/ 3D 蓝噪声（所有切片完全互相可见，能量跨帧跨像素）/ STBN（每帧内 2D 蓝 + 每像素跨帧 1D 蓝，两条轴）。**为什么不是 3D 蓝噪声：能量支撑多了一个斜向维度。**（Fig. 2，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图3 各类 mask 的时空频谱对照.png]]
**读图**：六列 mask（STBN / 2DBN / 3DBN / GR / HB LDBN）× 三行（单张 mask、平均 DFT(XY)、平均 DFT(XZ)）：STBN 的 XY 与 XZ 都把低频压暗；2DBN 的空间蓝但 XZ 亮（时间白）；3DBN 两者都不蓝；GR 与 HB LDBN 空间受损且 XZ 有亮带（时间尖峰 ⇒ strobing）。**全篇最重要的一张证据图。**（Fig. 3，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图4 简单函数积分的 RMSE 与环形渐进.png]]
**读图**：六个子图 = Ramp / Step / Sine 的 EMA（左三，$\alpha=0.1$）与 MC（右三）；横轴样本数 $2^{21}$–$2^{27}$，纵轴 RMSE。绿 = 2DBN（与白噪声同速，时间白）、黄 = STBN 1/3（从帧索引 11 开始）与 STBN 重合 ⇒ **环形渐进**；品红 = HB LDBN、青 = 2DBN+GR 收敛快但抖动 / 有重启尖峰；EMA 曲线最终趋于 plateau（漏积分器的偏差）。**读法：STBN 不是最快，但最稳且没有重启的缝。**（Fig. 4，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图5 标量与矢量 mask 及其空间与时间频谱.png]]
**读图**：八种 mask（Scalar(V&C) / Vec1 / Unit Vec1 / Vec2 / Unit Vec2 / Vec3 / Unit Vec3 / Cosine Unit Vec3 / Image Unit Vec3）及其 DFT(XY)、DFT(XZ)。所有 STBN mask 的 XY 与 XZ 低频都被压暗；Scalar(V&C) 比 swap 的 Vec1 质量明显高；Cosine / HDR 两个是重要性采样的例子。**这张图同时是"矢量 / 任意 PDF"的能力边界说明。**（Fig. 5，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图6 重要性采样简单函数的积分 RMSE.png]]
**读图**：Circle / Gauss / Step 三个 2D 函数的积分 RMSE（EMA 左、MC 右）：IS-STBN（品红）全部最低；均匀 STBN（红）在 Circle / Gauss 胜标量 STBN（青），而 Step（本质 1D）标量 STBN 更好。**"蓝噪声的单轴样本本身不蓝"（RRSG16）的实证。**（Fig. 6，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图7 光线追踪 AO 收敛速率：静止与运动.png]]
**读图**：RTAO 收敛（MC / TAA 静止 / TAA 运动）：MC 低样本 STBN 与 White×Sobol 最好；TAA 静止 STBN 最好；TAA 运动 STBN ≈ 空间蓝噪声（序列不随像素迁移）。**这是"移动像素只保空间蓝"局限的一手图。**（Fig. 7，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图8 常量函数 64 帧积分及其 DFT.png]]
**读图**：上排 = 用 64 张噪声纹理积分常量函数的 1 / 2 / 3 / 4 / 8 / 16 / 32 / 64 帧累积；下排 = 对应 DFT。2DBN 与 STBN 空间上都蓝，但 STBN 的累积图像更快接近常数（DFT 更快只剩中心 DC）。**"时间蓝噪声 = 更好的积分值"的最干净实验。**（Fig. 8，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图9 光线追踪 AO 在 MC 与 TAA 下对照.png]]
**读图**：RTAO 的 MC（4 samples）与 TAA（64 帧）对照：White / White×Sobol / 2DBN / STBN；第 2、4 列是跨时间平均后的期望频谱（DFT(XY) 与 DFT(ZY)）。**只有 STBN 在空间与时间都蓝，MC 4 样本与 TAA 64 帧质量最好。**（Fig. 9，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图10 1 spp 随机卷积在 MC 与 EMA 下对照.png]]
**读图**：1 spp 随机卷积（大核稀疏采样 / PDF）：White Uniform / White IS / 2DBN IS / STBN IS 的 MC（4 帧）与 EMA（64 帧）以及 DFT(XY)/DFT(ZY)。**STBN IS 在 MC 与 EMA 下都收敛更快，且时空都蓝。**（Fig. 10，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图11 随机卷积收敛速率.png]]
**读图**：随机卷积收敛（MC / EMA）：White / White IS / Vec2 Blue2D IS / Vector STBN IS。**IS-STBN 最低 RMSE；时间白噪声的 Vec2 Blue2D IS 与 IS 白噪声曲线几乎重合**——再次说明"只优化空间"不够。（Fig. 11，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图12 单次散射体渲染收敛速率.png]]
**读图**：单次散射体渲染的 MC / EMA 收敛：2D BN / 2D BN+GR / HB LDBN / STBN / White。**STBN 与两条低差异序列竞争力相当，但 EMA 下更稳、没有序列重启的缝**（对照 2D BN+GR 的重启尖峰）。（Fig. 12，Wolfe et al. 2022）

![[Research/Files/Pictures/Wolfe 2022 — 图13 时空降噪滤波下的最终图像对照.png]]
**读图**：PICA PICA 光线追踪框架 + 时空降噪滤波；左插图渲染时用 2D 蓝噪声，右插图用 STBN。**降噪后 STBN 的噪声水平明显更低**——"时空蓝噪声 × 降噪器"的合作证据。（Fig. 13，Wolfe et al. 2022）

## Notes

- **入库日期 2026-12-24（周三）**，作为今日经典；*Spatiotemporal Blue Noise Masks*，**Eurographics Symposium on Rendering (DL-only Track) 2022，pp. 117–126**；DOI `10.2312/sr.20221161`（解析到 EG 数字图书馆 `diglib.eg.org/handle/10.2312/sr20221161`）；PDF 10 页 13 图（作者版，`https://d1qx31qr3h6wln.cloudfront.net/publications/main.pdf`，11,755,195 B，已存 `Research/Files/PDF/Wolfe 2022 - Spatiotemporal Blue Noise Masks.pdf`）；代码与预生成 mask：`https://github.com/NVIDIAGameWorks/SpatiotemporalBlueNoiseSDK`（`STBN.zip`）。
- **作者**：**Alan Wolfe**（NVIDIA / EA SEED）、**Nathan Morrical**（NVIDIA / University of Utah）、**Tomas Akenine-Möller**（NVIDIA）、**Ravi Ramamoorthi**（NVIDIA / UC San Diego）。致谢写明工作在 NVIDIA 期间完成，EA SEED 支持出版与 PICA PICA 渲染。
- **为什么是这篇**：今日 `Wed, 23 Dec 2026` 批次的 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]（遮挡点复用 + 蓝噪声 AO）**参考文献 [20] 就是本文**，且直接拿它的向量能量（式 5）当基座；同时本库建页前 `grep -rilE "blue noise|blue-noise|蓝噪声|蓝噪"` 在 Concepts / Papers 里 **0 页承载**（仅 SteadySplats 2026 与 Tabula Rasa 2026 两篇顺带提及 STBN），`grep -ril "ambient occlusion"` 也只命中 1 篇 PRT 转述。**AO + 蓝噪声 + 时空采样这一整块在库内是空的**——今天用一前沿 + 一经典 + 一个新概念 [[Blue Noise]] 把这块补上。
- **和今日前沿的关系**：Jin 2026 的 §3.3 把本文矢量能量改写成它的记号（式 5），§3.4 指出其"单样本相似度"在复用下不够，§4.2 用共享集核替换（式 7）；实验里本文的 STBN + 固定 $4\times2$ 组就是 M1（基线）。**本文是"样本级时空蓝噪声"，Jin 2026 是"集合级复用感知蓝噪声"。**
- **图的取舍**：13 张原图全部从 PDF 矢量高分辨率裁剪（zoom 3.5，长边 ≤1800 px）后嵌入（`Research/Files/Pictures/Wolfe 2022 — 图*.png`）；Fig. 1 由多个嵌入位图（Disney Cloud 渲染图 + 频谱裁剪）组成，直接整页区域裁剪保留全部子图；Fig. 8 的裁剪宽度到 575（图本身跨到右边距）已留出白边。未单独裁表（本文以图为主，无表格）。
- **数字口径**：Fig. 1 的 36% / 43% / 30% 是 STBN 相对 2DBN 的**进一步降低**（"further reduces this error by 36% for RMSE, 43% for SSIM, and by 30% for FLIP"），不是相对白噪声；RMSE 0.25→0.16 是 −36%、1-SSIM 0.21→0.12 是 −43%、FLIP 0.10→0.07 是 −30%。Fig. 4 / 6 / 7 / 11 / 12 的收敛曲线是读图量级，未有表格数字；引用时给趋势不给假精确值。
- **两处容易读错的地方**：① 式 4 / 5 的条件写作 `$p_{xy}=q_{xy}$ or $p_z=q_z$`——$p_{xy}=q_{xy}$ 是**同一像素跨帧**（时间轴），$p_z=q_z$ 是**同一帧内**（空间轴）；原文紧接着的一句把"first / second condition"的对应说反了，按坐标定义理解即可。② 论文的 "TAA" 在 Fig. 4/6 的简单函数实验里是**无重投影、无运动向量、无历史拒绝的 EMA（$\alpha=0.1$）**，不是完整的 TAA；Fig. 7 的 TAA (Still / Moving) 才是带运动的对照。
- **术语**：blue noise mask（蓝噪声掩码）、void and cluster（V&C，空与簇）、swap algorithm（交换算法）、spatiotemporal blue noise（STBN，时空蓝噪声）、toroidal progressiveness（环形渐进）、importance sampling（重要性采样）、EMA（指数移动平均）、TAA（时域抗锯齿）、DFT(XY) / DFT(ZY)（空间 / 时间频谱）、strobing（频闪）、blue-noise dithered sampling（蓝噪声抖动采样）。
- **本页是第 300 篇论文笔记**（第 299 篇为 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]]）；今日同时新建第 103 个概念 [[Blue Noise]]。
- **未建页的邻居（记名）**：Ulichney 1993（void-and-cluster）、Georgiev & Fajardo 2016（blue-noise dithered sampling）、Heitz & Belcour 2019（LDBN）、Heitz et al. 2019、Ahmed & Wonka 2020、Gjoel & Svendsen 2016、Donnelly et al. 2024（FAST）、Wronski et al. 2025、Shi & Xu 2026、Sawhney et al. 2024。
- **一条未追的线**：本文的"能量支撑 = 相关结构"与 [[Kernel Truncation]]（核截断）那页的"截断改变误差结构"是同一件事在采样域与重建域的两次出现；下次遇到"截断 / 窗口 / 支撑"类论文可回挂到 [[Blue Noise]]。
