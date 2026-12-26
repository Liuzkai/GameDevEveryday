---
type: paper
title: "Controllable Biophysical Human Faces"
authors: ["Minghao Liu", "Stephane Grabli", "Sébastien Speierer", "Nikolaos Sarafianos", "Lukas Bode", "Matt Chiang", "Christophe Hery", "James Davis", "Carlos Aliaga"]
year: 2025
published: "2025（EGSR 2025）；arXiv:2612.40133v1（2026-12-24）"
venue: "Computer Graphics Forum 44(4), e70170（EGSR 2025；DOI 10.1111/cgf.70170）；arXiv:2612.40133v1 [cs.GR]，13 页 15 图"
url: "https://arxiv.org/abs/2612.40133"
doi: "10.1111/cgf.70170"
code: ""
project_page: ""
category: ["rendering", "face-generation", "biophysical-skin", "diffusion-models", "inverse-rendering", "3d-generation", "editable-appearance"]
importance: A-
historical_importance: 3
game_relevance: 4
production_readiness: "Research（EGSR 2025；Meta Reality Labs + UCSC；2001 张 Light Stage 式扫描为内部资产；无公开代码 / 数据；离线生成，渲染用 Mitsuba 3 均匀介质随机游走 SSS + 双 GGX）"
user_level: Normal
status: unread
aliases: ["Controllable Biophysical Human Faces", "Biophysical Face", "生物物理人脸生成", "可编辑生物物理人脸", "Liu 2025 biophysical faces", "BiophysicalFace 2025"]
tags: [face-generation, biophysical-skin, diffusion-models, latent-diffusion, inverse-rendering, differentiable-rendering, editable-appearance, melanin, hemoglobin, skin-rendering, character-asset]
---

# Liu et al. — Controllable Biophysical Human Faces (2025)

## TL;DR

**把「人脸长什么样」从像素颜色换成 9 个有量纲的数：黑色素浓度（均值 + 标准差）、血红蛋白浓度（均值 + 标准差）、血氧饱和度、真黑色素 / 褐黑色素比、表皮厚度，再加年龄与性别。这些标签不是人标的，是从 albedo 贴图上按 Aliaga 2023 的高光谱反解算出来的；模型（文本提示控模态的潜扩散 Generator 768² + 4× Refiner 2K）在共享拓扑 / 共享 UV 的模板网格上同时生成形变场 D、高度图 H 与反照率 A，改一个「黑色素」滑杆，肤色、中高频细节与形状细节一起动。它还能反演已捕获的 3D 人脸资产（DDIM + Direct Inversion）并在可微渲染里当先验（Table 1：Ours DR 纹理 26.28 dB / 形状 23.19 dB）。**

- **参数空间（式 1）**：$\Omega=\{z,c\}$，$z\in\mathbb R^{4\times96\times96}$ 出身份；$c=\{a,g,m,h,o,r,e\}$ —— age、gender（由生物性别标注来的连续变量）、melanin $m$（mode + std）、hemoglobin $h$（mode + std）、oxygenation $o$（mode）、eumelanin/pheomelanin 比 $r$（mode）、epidermal thickness $e$（mode）⇒ **$N=9$ 个条件分量**。
- **表示**：模板网格 $\bar G$（**379,289 顶点**，2001 张扫描共享拓扑 + 4K UV）+ 三张图 $M=[D,H,A]$：$D\in\mathbb R^{3\times h\times w}$ 是逐顶点位移投到 UV 的向量场，$H=H_{\text{disp}}+H_{\text{bump}}$，$A\in\mathbb R^{3\times h\times w}$。$F:\Omega\to M$（式 2）。
- **两阶段**：**Generator**（微调 LDM，768×768）一次生成一张图，靠文本提示 $p$ 当模态开关（"Vector field" / "Albedo Map" / "Bump and Displacement Map" → $D$ / $A$ / $H$）；**Refiner** 把三张图拼起来当条件，用 4× 潜扩散把 $H$、$A$ 升到 2K。
- **条件编码**：每个 $c_i$ 先做正弦嵌入（式 6，$T=1000$）再过 2 隐层 1280 的 MLP（式 5），与时间嵌入拼成 $C$；**双 CFG**（式 7：文本模态 $C_p$ 与条件 $C_c$ 分开引导），$s_c=5\pm3$、$s_p=5\pm3$。
- **反演 / 编辑**：DDIM 反演 + Direct Inversion 残差（Alg. 1）；**可微渲染引导**（Alg. 2，式 9）把 `DRGuidance` 当成 CFG 的一项（**$C_c$ 必须放最后**）；总 50 步去噪、第 5 步（最晚 35）启动引导，$s_c=2.0$、$s_{DR}=4.0$、$s_p=1.1$。
- **数字**：2001 张 Light Stage 式扫描微调 + 54K 合成 albedo 预训练；Table 1 纹理反演 PSNR **21.84（init）→ 19.25（naive DR，更差！）→ 25.26（Ours）→ 26.28（Ours DR）**；形状 **18.16 → 19.45 → 18.63 → 23.19**。
- **冷水**：渲染是 Mitsuba 3 的**均匀介质**随机游走 SSS + 双 GGX，高光的粗糙度 / 强度用 $S_r\approx H$、$S_i\approx 3H$ 的 look-dev 启发式（作者自陈「not physically grounded in Fresnel theory」）；静态、无表情、无眼睛 / 毛发 / 亚毛孔；数据集不公开（且无未成年人、南亚代表不足、黑色素不平衡）；定量表只有反演，编辑全是定性图；无代码、无耗时 / GPU 数字。
- **一句话定位**：[[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]] 把皮肤拆成**层**（每层自己的 $\sigma_a,\sigma_s,\eta,d$），Liu 2025 把皮肤拆成**色素**（9 个连续统计量）并交给生成模型——**一个在输运里加参数，一个在生成里加条件**；两边都同意同一句：单层半无限是假设，不是皮肤。

![[Research/Files/Pictures/Liu 2025 — 图1 生成样例与生物物理条件操控.png]]
**读图**：三个生成样例，每个条件随机、身份随机；上排 = 固定身份、逐列改条件（年龄 / 性别 / 黑色素 / 血氧 …），下排 = 固定条件、采不同身份。**这张图是全文的卖点：条件与身份是两个独立的旋钮。**（Fig. 1，Liu et al. 2025）

## Problem

**要生成的不只是「一张像人的脸」，是「一张能被物理量编辑、还能进 CG 管线的 3D 人脸资产」。**

四个事实把它变成了难题：

1. **身份是三件事的耦合**：整体形状（geometry）、中高频细节（皱纹 / 毛孔）、肤色与异质性（雀斑 / 痣）。三者随 age / gender / ethnicity 一起变化；**任何一处 decorrelation 都会变成「认错人」或恐怖谷**（原文引 Mori 2012、Zell 2015）。
2. **3DMM 系把形状与纹理拆成两条线**：Blanz & Vetter 1999 之后，BFM / LSFM / FLAME 等给了参数化控制，但形状与外观通常各自建模，**相关性靠人设的标签**（性别、族群、年龄）来补。
3. **神经隐式 / 参数化头模型（NeRF、3DGS、Neural Parametric Head）**能做出照片级并解耦 identity / expression，**但缺少有意义的可编辑参数**——想「把黑色素提高 20%」做不到。
4. **已经试图建相关性的生成模型依赖人工标签**：Munch、Li et al. 2020、GANtlitz、AlbedoGAN 等多用离散、主观的族群 / 性别标签（Deb et al. 2023、Li et al. 2020），**标签本身不准，还会把数据集偏差写进模型**；且多数只做纹理（GANtlitz 明说不建形状、不示重建），或只做低频。

> **它的问题陈述可以压成一句**：皮肤的「颜色」在物理上是色素浓度，不是 RGB；用物理量当条件，才谈得上**连续、可外推、带形状相关性**的编辑。

## Historical Context

- **1999 Blanz & Vetter**：3DMM —— 用约 200 个扫描的线性模型做形状 + 纹理合成；**后续所有参数化人脸模型的起点**。
- **1999 / 2003 Tsumura et al.**：用独立成分分析（ICA）从皮肤图像里**分离黑色素与血红蛋白**的分布 —— 「皮肤颜色 = 色素」这条线的图像侧源头。
- **2001 → 2005 → 2006**：[[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]] 偶极子（单层半无限）→ [[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]] 多极子 + 多层（**今天经典**）→ Donner & Jensen 2006 光谱 BSSRDF：**两层皮肤模型，参数就是油、黑色素、血红蛋白** —— 本文 §2.1 引的 [16] 就是这一篇。
- **2004 Krishnaswamy & Baranoski**：皮肤光相互作用的光生物物理光谱模型（多层 + 所有 chromophore）；**2008 Donner et al.**：分层异质（空间变化 $\sigma_a,\sigma_s$）皮肤反射模型；**2010 Jimenez et al.**：情绪 / 生理状态引起的黑色素、血红蛋白变化的外观模型；**2015 Iglesias-Guitian et al.**：皮肤老化的生物物理光学模型；**2015 Chen et al.**：高光谱皮肤外观建模。
- **2014 FaceWarehouse / 2016 LSFM / 2017 FLAME**：大模型 / 表情 / 统一定义域；**2019 GANfit**、**2020 AvatarMe**、**2021 AvatarMe++**、**2023 FitMe**、**2023 Relightify**、**2023 FitDiff**、**2023 DreamFace**、**2024 GANtlitz**、**2024 AlbedoGAN**、**2023 Munch**、**2024 Li et al.**（2D 老化 + 3D uplifting）。
- **2023 Aliaga et al.**（CGF 42, e14887）：**高光谱肤色空间** —— 从 albedo 反解生物物理皮肤属性（黑色素 / 血红蛋白 / 含氧量 / 黑色素类型比 / 表皮厚度），用 Leeds 光谱数据集（Xiao et al. 2017）验证。**本文的全部监督标签来自它。**

## Previous Work

| 路线 | 代表 | 做到 | 缺 |
|---|---|---|---|
| 生物物理皮肤模型 | Tsumura 1999/2003、Donner & Jensen 2006、Donner 2008、Jimenez 2010、Krishnaswamy & Baranoski 2004、Iglesias-Guitian 2015、Chen 2015 | 皮肤参数有物理含义、可测、可改 | **不生成**；大多只做外观 / 着色，不做 3D 资产 |
| 3DMM 参数化 | Blanz & Vetter 1999、BFM / LSFM / FLAME / FaceWarehouse | 形状 / 表情 / 身份的线性控制 | 形状与纹理分开；相关性靠标签；高频与 PBR 弱 |
| GAN 生成式人脸 | GANfit、AvatarMe / ++、FitMe、GANtlitz、AlbedoGAN、Munch | 高质量贴图 / 反射率；拓扑一致 | 多不建形状（GANtlitz）、不建模 PBR（AlbedoGAN）、烤光照（AvatarMe 系）、控制离散 |
| 扩散式人脸 | Relightify、FitDiff、DreamFace | inpainting PBR 贴图 / 从噪声生成形状 + 贴图 / 文本生成全头 | 无连续低层控制（FitDiff）；文本太粗、无反演（DreamFace）；无生物物理条件 |
| 无约束重建 | GANfit / AvatarMe / FitMe / Relightify / FitDiff / MOSAIC | 单图重建 PBR 脸 | 烤光照、族群偏差、形状与外观相关性缺位 |

**它的位置**：把 **Aliaga 的高光谱反解** 当监督，把 **LDM + 双 CFG** 当引擎，把 **模板网格 + UV 贴图** 当载体 —— 第一个「对 skin properties 有连续控制、且在统一框架里同时建模形状 / 中高频几何 / albedo 相关性」的生成式人脸模型（作者原话：*to our knowledge, the first*）。

## Core Idea

### ① 参数空间：9 个有量纲的条件，而不是 1 个族群标签

$$\Omega=\{z,c\}\qquad(1)$$

- $z\in\mathbb R^{4\times96\times96}$：**身份**（identity）从它出来；$c\in\mathbb R^N$：**生物物理属性**从它出来 —— 于是「换身份」与「换属性」可以分开做（Fig. 1 的两排就是这两个旋钮）。
- $c=\{a,g,m,h,o,r,e\}$：$a$ 年龄、$g$ 性别（**从数据集元数据里的 biological sex 标注导出的连续变量**，不是 0/1）、$m$ 黑色素浓度、$h$ 血红蛋白浓度、$o$ 血氧饱和度、$r$ 真黑色素 / 褐黑色素比、$e$ 表皮厚度。
- 聚合方式有讲究：$o,r,e$ 取重建参数图的 **mode**；$m,h$ 取 **mode + 标准差** —— 因为「有人色素分布很均匀、有人很不均匀」，标准差是分布描述的一部分 ⇒ **$N=9$**。
- 标签怎么来：对每张 albedo 图 $A$ 用 **Aliaga et al. 2023 [1]** 反解，且该反解经 **Leeds 光谱数据集**（Xiao 2017，多人种实测）验证 ⇒ 条件落在物理上可解释、可比较的范围里。

> **核心设计判断**：用「黑色素浓度」而不是「族群」当条件 —— 前者**客观、连续、可插值、有单位**，后者是离散、主观、带偏差的人造标签。作者把这也当成 fairness 的一步：数据集在黑色素维度上不平衡，但连续物理轴至少让编辑空间是**有界的物理流形**。

### ② 把几何写进纹理空间：$D$、$H$、$A$ 三张图

- **模板网格** $\bar G$：2001 个 mesh 共享拓扑（每 mesh **379,289 顶点**）× 共享 UV ⇒ 顶点一一对应，逐顶点取平均得 $\bar v_j=\frac1N\sum_i v^i_j$。
- **形变图** $D\in\mathbb R^{3\times h\times w}$：对每个 mesh 算逐顶点位移 $d^i_j=v^i_j-\bar v_j$，**投影到 UV 空间存成向量场** —— 编码大尺度（macro-structural）形状。
- **高度图** $H\in\mathbb R^{1\times h\times w}$：分解为 $H_{\text{disp}}$（中频几何）+ $H_{\text{bump}}$（高频细节）。
- **反照率** $A\in\mathbb R^{3\times h\times w}$。
- 其他通道（specular / roughness）**从 $H$ 派生**（渲染时 $S_r\approx H$、$S_i\approx 3H$），本文不单独生成。
- 图 3 的逐图叠加（$\bar G\to +D\to +H_{\text{disp}}\to +A\to +H_{\text{bump}}$）就是这三张图各自的职责清单。

### ③ 两阶段生成：Generator（768²）→ Refiner（2K）

**Generator（§3.1）**——微调一个文本到图像的 **latent diffusion**（SD 式，VAE 潜 $4\times96\times96$ 对应 768²）：

- 损失是 **v-prediction**（式 3–4）：

$$\mathcal L_\theta=\|v_t-\hat v_\theta(t,z_t,C,\tau(p))\|_2^2,\qquad v_t=\sqrt{\bar\alpha_t}\,\varepsilon-\sqrt{1-\bar\alpha_t}\,z_0,\quad \bar\alpha_t=1-t/T$$

- **模态开关 = 文本提示** $p\in\{$"Vector field", "Albedo Map", "Bump and Displacement Map"$\}$：一套权重轮流生成 $D$、$A$、$H$（照抄 RGB2X 的单网络多模态思路）。
- **条件编码（式 5–6）**：每个 $c_i$ 先归一化到 $[0,T]$（$T=1000$）再做正弦嵌入

$$\psi(c,j)=\begin{cases}\sin(c\,T^{-2j/d}),& j\ \text{偶}\\[2pt]\cos(c\,T^{-2j/d}),& j\ \text{奇}\end{cases}\qquad(6)$$

再过 2 隐层、宽 1280 的 MLP 得 $f_{\theta_i}(c_i)$；所有条件向量与时间嵌入拼成 $C=[f_{\theta_1}(c_1)\oplus\cdots\oplus f_{\theta_N}(c_N)]\oplus f_\theta(t)$。
*为什么不用文本编码数值*：CLIP 对「0.37」这类数值不敏感（原文引 DiffusionSAT 的做法）。

- **双 CFG（式 7）**：文本模态 $C_p=\tau(p)$ 与条件 $C_c$ 各有一条引导项；训练时分别以 10% 概率只丢 $C_c$、10% 只丢 $C_p$、10% 两个都丢：

$$\hat v_\theta=v_\theta(\varnothing,\varnothing)+s_p\big(v_\theta(\varnothing,C_p)-v_\theta(\varnothing,\varnothing)\big)+s_c\big(v_\theta(C_c,C_p)-v_\theta(\varnothing,C_p)\big)$$

$s_c=5\pm3$、$s_p=5\pm3$（经验值）。**CFG 太小**：编辑只是轻微改色、到不了人类肤色的合理边界；**太大**：出 artifacts（Fig. 4）。

**Refiner（§3.2）**——同样是潜扩散，4× 上采样：

- 输入不是单张图，而是**三张图全部下采样到 192×192 拼起来**，再拼噪声潜 $z^R_T\in\mathbb R^{4\times192\times192}$：$m=[f_{\text{down}}(D)\oplus f_{\text{down}}(H)\oplus f_{\text{down}}(A)]\oplus z^R_T$。
  *为什么拼全部三张*：要升的那张的高频细节依赖大形状（$D$）与另一条通道（$A\leftrightarrow H$ 的微观纹理）。
- 文本提示在 "Albedo Map" / "Bump and Displacement Map" 间切换，决定升 $A$ 还是 $H$。
- 训练：从 4K 原图随机取 768×768 crop；推理：把 Generator 的 768² **下采样到 512²** 再 $4\times$ 升 ⇒ **2K**。
- **注意：$D$ 不经 Refiner** —— 形变图留在 768²。

### ④ 数据与归一化：两个反直觉的工程决定

- **预训练 → 微调**：扩散模型要数据，高质量 3D 扫描只有 2001 张 ⇒ 先在 **Bai et al. 2023 的 54K 张 uv-unwrapped 合成 albedo** 上预训练 Generator，再在 2001 张实扫的全套 $M$ 上微调。
- **不做属性增强**：作者明确拒绝「用反解出的皮肤属性去改 albedo 来平衡数据集」——*this would have disrupted the realistic correlations between shape and skin material properties*。**相关性长在数据里，增强会把它剪断。**
- **$D$ 与 $H_{\text{bump}}$ 的分布问题**：它们零均值、高峰度、重尾 ⇒ 自然图像 VAE 直接重建误差大；用 sigmoid 式归一化

$$D'=\frac{1}{1+e^{-s\cdot D}}\ (s=10),\qquad D=-\frac1s\ln\!\Big(\frac1{D'}-1\Big)$$

bump 则简单归一化到 $[0,1]$。**反变换必须精确**：$D$ 上像素级的小误差，会在网格上变成一大块可见形变。

### ⑤ 反演、编辑、可微渲染引导

**编辑已捕获的资产（Alg. 1）**：DDIM 反演 $z_0\to z_T$ 有三个误差源（ODE 可逆假设不成立、DDIM 采样扰动、CFG 扰动：$z_t\to z^\star_t\to z'_t\to z''_t$）⇒ 照 **Direct Inversion** 把源支路与编辑支路分开，算残差 $o_{t-1}=z^\star_{t-1}-z''_{t-1}$ 再加回 DDIM 前向；换条件 $C\to C_{\text{edit}}$ 得 $z^{\text{edit}}_0$。**从一张 albedo 可以反演出 $z_0$，再据此生成配套的 $D$ 与 $H$。**

**可微渲染引导（Alg. 2 + 式 9）**——把 `DRGuidance` 当成 CFG 的一项：

$$\hat v=v(\varnothing,\varnothing)+s_p\big(v(\varnothing,C_p)-v(\varnothing,\varnothing)\big)+s_{DR}\big(\text{DRGuidance}(z_t,C_c,C_p,I_{\text{ref}})-v(\varnothing,C_p)\big)+s_c\big(v(C_c,C_p)-\text{DRGuidance}(z_t,C_c,C_p,I_{\text{ref}})\big)$$

- **$C_c$ 必须放最后**：作者实测 —— 生物物理条件约束更强；若让 `DRGuidance` 放最后，单视图高歧义时会把脸拉出合理流形、出 artifacts。
- `DRGuidance` 内部：从中间步 $t$ **直接估 $z_0$**（照 FitDiff）→ 解码得 $M$ → 与渲染参数 $\Phi$（如光照）拼成 $P=(M,\Phi)$ → 可微渲染器优化 $P$ 共 $N_{DR}$ 步（最小化 $\|I_{\text{ref}}-I\|^2$）→ 取优化后的 $M$ 当 $M_{\text{target}}$ → 用 Adam 优化速度预测 $\hat v$，$N_v=10$ 步（最小化 $\|M_{\text{target}}-M_{\text{current}}\|^2$）。
- 调度：总 50 步去噪；引导从**第 5 步**启动（等模态 $C_p$ 稳定；实测可晚至第 35 步）；$s_c=2.0$、$s_{DR}=4.0$、$s_p=1.1$。
- 去噪结束后再用可微渲染器精修一遍渲染参数 $P$。

## Technical Approach

### 实验设置（§5）

- **渲染**：Mitsuba 3 [29]；自定义皮肤材质 = **双 GGX 高光瓣** + **均匀介质上 Monte Carlo 随机游走的次表面漫反射**。
- **光学参数**：从 albedo map $A$ 做数值反演 [65]（Wrenninge et al. 2017）得到吸收 / 散射 + 平均自由程 + 各向异性系数。
- **高光**：look-dev 手调；两条从高度图 $H$ 派生的启发式：**roughness $S_r\approx H$、intensity $S_i\approx 3H$**。
- **基线（Table 1）**：`init`（初始状态）；`DR`（naive 可微渲染优化，无先验）；`Ours`（本文先验，无 DR）；`Ours DR`（先验 + DR 引导 + 末段精修）。
- **指标**：MAE / MSE / PSNR。

### Table 1 — 单视图反演：albedo + 环境图（Fig. 12）与形状（Fig. 13）

| 方法 | 纹理 MAE / MSE / PSNR | 形状 MAE / MSE / PSNR |
|---|---|---|
| init | 0.0618 / 0.0065 / **21.84** | 0.0595 / 0.0153 / **18.16** |
| DR（naive） | 0.0920 / 0.0119 / **19.25** | 0.0624 / 0.0114 / **19.45** |
| Ours | 0.0426 / 0.0030 / **25.26** | 0.0604 / 0.0137 / **18.63** |
| **Ours DR** | 0.0377 / 0.0024 / **26.28** | 0.0358 / 0.0048 / **23.19** |

**读表要看出的三件事**：

1. **naive DR 在纹理上比「什么都不做」更差**（19.25 < 21.84 dB）：没有先验时，albedo 与光照可以互相「甩锅」（把 albedo 调亮、环境调暗同样能解释同一张图）——**可微渲染不是越优化越好，它需要一个流形约束。**
2. **先验单独就有 25.26 dB**，但形状只有 18.63（几乎没动 init 的 18.16）：生成先验擅长落在「人脸贴图分布」里，不擅长从像素反推形变。
3. **先验 + DR 才两头都好**（26.28 / 23.19）：形状一项从 18.16 提到 23.19（+5.0 dB）——**先验负责别跑飞，DR 负责对观测负责。**

### 其余关键读数（§5）

- **Fig. 10 与启发式编辑的对比**：用 Aliaga [1] 的经验公式改属性来复现本文的 albedo 编辑 —— 具体幅度：黑色素 **+300% / −90%**、血液 **+150% / +300%**（对应 +Melanin / −Melanin / +Blood / ++Blood）。结果：本文模型不止改色调，还有**异质性分布、中高频细节与几何变化**。
- **Fig. 11 老化对比**：与 Iglesias-Guitian et al. 2015 [28] 的老化模型比 —— 参数口径 = 黑色素、血红蛋白、表皮厚度各降约 **20%**（其老化模型为每十年 6%、跨 30 年）。本文多出**皱纹与更大的几何变化**。
- **Fig. 12**：单视图反演 albedo 与环境图 —— 本文对环境图更鲁棒、还能 inpainting 被遮挡区域；**重建成环境图天然低频**（脸的反射率是低通滤波器）。
- **Fig. 13**：单视图反演形变图 —— 用恒定 albedo 与棋盘格两张渲染展示几何变化。
- **Fig. 14**：潜空间身份插值（三组身份之间逐步插值，过渡平滑）。
- **Fig. 15**：资产反演 + 条件编辑（每行一个身份，从左到右沿一个条件渐进编辑，身份保持）。
- **Fig. 6**：Refiner 开 / 关的细节对比；**Fig. 7**：数据集标签分布 + 黑色素浓度示例 albedo；**Fig. 9**：固定条件、随机身份 —— 不只肤色，雀斑等异质性分布也随身份变。
- **Fig. 4 / 5 / 8（今日未提取原图）**：CFG 值对编辑的影响、随机采样生成的脸、归一化前后的像素分布（$H_{\text{bump}}$ 放大 5×）。

## Key Contribution

1. **多模态生物物理人脸生成器**：输出共享拓扑 + UV 的三角网格贴图（$D,H,A$），可 relight、可绑定（riggable），直接进 CG 管线 —— 不是 NeRF / 3DGS 式的「体积表示」，是**资产**。
2. **皮肤外观的连续建模**：用 Aliaga 2023 从 albedo 反解的**客观**物理标签（9 维）替代主观人族标签；高低两档控制（age/gender + 黑色素 / 血红蛋白 / 含氧量 / 黑色素比 / 表皮厚度）且保留 shape–skin 相关性。
3. **两个下游应用**：(a) 对已捕获 3D 人脸资产的编辑（DDIM + Direct Inversion + 条件编辑）；(b) 作为**可微渲染的先验**（式 9）从单视图 / 多视图反演贴图与光照，Table 1 定量胜出。
4. **工程上可搬的细节**：v-prediction + 双 CFG；正弦条件嵌入；sigmoid 归一化 $D$（$s=10$）；"不做属性增强"的数据决策；Refiner 吃三张图。

## Why It Works

- **标签是测出来的**：条件不是「艺术家觉得这像亚洲人」，而是 albedo 上反解出的黑色素 / 血红蛋白浓度 —— 可比较、可插值、有物理边界。
- **相关性是数据的，不是损失项的**：2001 张同分布 Light Stage 扫描 + 明确不做属性增强 ⇒ shape–appearance 相关性由配对数据自然带来，**不需要显式的相关性 loss**。
- **纹理空间统一**：$D,H,A$ 都是 UV 图 ⇒ 一个 2D 扩散模型就能吃；模板保证拓扑 / UV 一致 ⇒ 输出天然能进管线（对比：3DMM 系数不可微渲染直出，NeRF 不可绑）。
- **条件与身份解耦**：$z$ 出身份、$c$ 出属性 ⇒ 两个旋钮独立（Fig. 1 / Fig. 9）。
- **双 CFG 的必要性**：模态（要生成哪张图）与属性（皮肤参数）是两类条件，耦合在一起会让「换个模态」顺带改属性；两条引导项分开，才既能切模态又能控属性。
- **先验 + DR 的次序**：把 DR 当 CFG 的一项而不是拿去 finetune，既能适配单视图 / 多视图，又不动模型权重；且 $C_c$ 放最后保证结果留在生物物理流形上。

## Limitations

**论文自陈（§6）**：

- 只做**静态人脸**，不含表情与动力学；
- 只建模**稳态**属性（albedo、bump），**不含 specular map**（作者理由是 specular 是 transient 的）；
- 高光在渲染时用生产流程里的**经验启发式**（$S_r\approx H$、$S_i\approx 3H$），**不基于 Fresnel / IOR 物理**，作者说可换成更准的 IOR 折射率模型；
- 缺**亚毛孔**细节、**眼睛**与**面部毛发**；
- 数据集：**南亚个体代表性不足**；计划扩展以改善公平性；
- 用连续生物物理参数替代显式族群类别，可能无法完整捕捉某些面部特征的细微差别；「皮肤属性如何随族群变化」列为未来方向。

**我的冷水（作者没说的）**：

1. **「生物物理」只在标签 / albedo 空间，不在输运**：渲染 = 均匀介质随机游走的 SSS（光学常数从 albedo 数值反演）+ 双 GGX + look-dev 启发式；**今天经典（Donner 2005）的多层皮肤输运没有被建模**。黑色素 / 血红蛋白是**生成条件的标签**，不是渲染里的吸收体 —— 所以这张脸「参数是生物的，光是单层的」。
2. **数据集墙**：2001 张 Light Stage 式扫描是 Meta 内部资产，无公开替代；54K 合成 albedo 预训练也依赖 Bai et al. 2023 的特定数据。**不可复现。**
3. **评估单薄**：定量只有 Table 1（反演，且只有 `init` 与 `naive DR` 两条基线）；生成 / 编辑全部是定性图；**没有与 GANtlitz / AlbedoGAN / FitDiff / Munch / DreamFace 的定量对照**，无 FID、无身份保持指标、无用户研究、无消融表。
4. **没有成本数字**：正文没给训练 / 推理耗时、GPU 型号、显存；50 步去噪 + 每步 DR 优化的实际时长未知；Generator 与 Refiner 的训练成本未知。
5. **条件只保留统计量**：9 个数（mode / mode+std）把整张脸的色素空间分布压成统计量 —— 模型能生成异质性（Fig. 9），但**不能指定「痣长在哪」**。
6. **拓扑固定、分辨率分层**：379,289 顶点模板 + 共享 UV，不能变拓扑；$D$ 停在 768²（Refiner 只升 $H$ 与 $A$）。
7. **超参全靠经验**：CFG $5\pm3$、DR $2.0/4.0/1.1$、引导启动步 5（可到 35）、归一化 $s=10$ —— 均无敏感性分析表。
8. **性别是「生物性别标注导出的连续变量」**：数据集排除化妆与头发，原文也说「仅靠皮肤特征判断男女本身有挑战」—— 性别这维的控制语义比较弱。

## Game Development Relevance

**高（作为离线角色资产 / 贴图生成与编辑工具链，不是实时技术）。**

- **它交付的是资产**：共享拓扑 + UV 的三角网格贴图（$D$ 向量位移、$H$ 高度、$A$ 反照率）+ 可重光照 / 可绑定 —— 这正是角色管线（DCC → 引擎）吃的东西；对比 3D 生成里大量 NeRF / 3DGS 方法，产出的不是「能渲的表示」而是「能改的资产」。
- **连续生物物理轴 = 可复现的角色自定义**：肤色不是「换一张贴图」，而是「黑色素 0.42、血红蛋白 0.31、血氧 0.68」——**可插值、可复现、可锁**。对角色创建器、NPC 多样性、年龄 progression、跨版本资产一致性都有直接价值（前提是你能拿到这套标签管线）。
- **三条可直接搬走的方法论**（与具体领域无关）：
  1. **用物理测量当标签，别用离散族群标签** —— 客观、连续、少偏差；对任何「可控生成」的数据设计都成立；
  2. **不要为了平衡数据集去增强属性** —— 相关性也是数据；你把它增强掉，模型就学不到 shape↔skin 的耦合；
  3. **先验 + DR 优于 naive DR** —— 任何「从照片反解贴图」的管线（今天很多还在跑 naive DR）应先检查 Table 1 这一格。
- **进游戏前的四道关卡**：① 379k 顶点 + 2K×4 图需重拓扑与 LOD；② 无表情、无绑定、无眼睛 / 头发，角色系统要自己补；③ 没有 specular / roughness 图，PBR 只是半套；④ 9 个标签与引擎 SSS 参数（如 UE `Subsurface Profile` 的四参数单层）**没有映射**，论文不提供。
- **和皮肤着色的分工**：Liu 2025 产的是**反照率里的色素层**（albedo 的物理参数化）；真正上屏的「血色 / 软硬 / 阴影透红」仍归次表面散射参数管 —— 即 [[Subsurface Scattering]] 与今天经典那条线。

## Unreal Engine Relevance

- **不是引擎功能，是离线资产 / 贴图生成器**：$D$ → 几何位移（或转成静态网格）；$H$ → Normal / Displacement；$A$ → Base Color；拓扑需按 UE 的骨骼 / LOD 流程重做。
- **可接的点**：UV 4K 源贴图 → 降采样 2K 进 UE，配 `Subsurface Profile` 的 scatter radius 与 `Preintegrated Skin` 的 LUT；`Two-sided Foliage` 不适用（人脸是厚介质）。
- **不能接的点**：论文的 9 个生物物理条件（黑色素 / 血红蛋白 / 血氧 / 黑色素比 / 表皮厚度）与 UE `Subsurface Profile` 的参数之间**没有映射**；UE profile 的「散射半径」是毫米，跟 albedo 的色素浓度不是同一个量纲。
- **「脸像蜡」的老问题没被这篇解决**：UE 的 profile 是单层（Jensen 2001 偶极子系的参数化），Liu 2025 的渲染也是**均匀介质随机游走**（不是多层）；它改的是「你从哪拿到这张脸」，不是「光在皮肤里怎么走」。想同时拿到「连续可编辑」与「多层物理输运」，今天经典（Donner 2005）那条线仍未进实时（本库 [[Subsurface Scattering]] 的 Learning Gap #3）。
- **一个小的工程提醒**：论文里的高光启发式 $S_r\approx H$、$S_i\approx 3H$ 是 look-dev 产物，不建议照搬到 UE 的 specular；UE 的 roughness 应来自独立的高光贴图或扫描。

## Technology Evolution

```text
【线：皮肤的「坐标」—— 从层（2005）到色素（2025）】
1999  Blanz & Vetter       3DMM：形状 + 纹理两条线性模型（~200 扫描）
1999  Tsumura et al.       ICA 分离皮肤图像里的黑色素 / 血红蛋白
2001  Jensen et al.        偶极子进图形学（单层半无限；250×）
2004  Krishnaswamy & Baranoski   皮肤光相互作用的生物物理光谱模型
2005  ★ Donner & Jensen    多极子 + 多层 + 折射率失配 + 频率空间 KM 卷积 + 粗糙表面
        · 每层一组 (σa, σs, η, g, d)；「blood concentration / melanin 可改」写在结论里
2006  Donner & Jensen      光谱 BSSRDF：两层皮肤（油 / 黑色素 / 血红蛋白）
2007  d'Eon & Luebke       预积分皮肤（Rd 离线 LUT ⇒ 实时，仍是单层）
2008  Donner et al.        分层异质皮肤反射模型（空间变化 σa/σs）
2010  Jimenez et al.       动态面部颜色（黑色素 / 血红蛋白随情绪 / 生理变化）
2015  Iglesias-Guitian et al.  皮肤老化的生物物理光学模型
2016  LSFM / 2017 FLAME    大模型与表情 / 身份定义域
2019  GANfit               3DMM + GAN 的 albedo 生成
2020  AvatarMe             从野外照片重建 PBR 脸
2023  Aliaga et al.        高光谱肤色空间：从 albedo 反解生物物理属性（Leeds 验证）
2023  FitDiff / Relightify / DreamFace   扩散式人脸重建 / 生成
2024  GANtlitz / AlbedoGAN / Munch / Li 2024   高分辨率 PBR 贴图 / 3DMM+StyleGAN / 可控头 / 2D 老化
  ↓
2025  ★ Liu et al.（本文）   连续生物物理条件的人脸生成（EGSR 2025；arXiv 2026-12-24）
        · Ω = {z, c}，c = 9 维：a, g, m±, h±, o, r, e
        · Generator 768² → Refiner 2K；文本提示 = 模态开关；双 CFG
        · 反演：DDIM + Direct Inversion；DR 引导：26.28 dB / 23.19 dB
        · 2001 张 Light Stage 扫描 + 54K 合成 albedo 预训练
        · 渲染仍是均匀介质随机游走 SSS + 双 GGX + 启发式高光
```

**没变的那一句**：**「皮肤的颜色是色素浓度，不是 RGB」**（Tsumura 1999 → Donner 2006 → Aliaga 2023 → Liu 2025）；**变的是它待的位置**：从输入参数（2006 的两层皮肤 BSDF）到监督标签（2023 的反解）到生成条件（2025 的 $c$）。
**另一句**：**「单层是一个假设」**（Jensen 2001 → Donner 2005 → 实时侧至今单层）：2005 把层拆开了，2025 的渲染又回到单层 —— 只是这次拆开的是**生成**的坐标。

## Relationships

### Based On

- **LDM（Rombach et al. 2022）** + CLIP 文本编码器；**RGB2X（Zeng et al. 2024）** 的「文本提示当模态开关」；**DiffusionSAT（Khanna et al. 2023）** 的正弦嵌入数值条件；**Direct Inversion（Ju et al. 2023）** 的残差修正；**FitDiff（Galanakis et al. 2023）** 的「从中间步直接估 $z_0$」。
- **Aliaga et al. 2023**（CGF 42, e14887）：生物物理标签的唯一来源（1 个标签提取器 → 9 个条件）。
- **Bai et al. 2023**：54K 张 uv-unwrapped 合成 albedo（预训练）；**Leeds 光谱数据集（Xiao et al. 2017）**：Aliaga 反解的验证集。
- **3DMM 血统（Blanz & Vetter 1999）**：模板网格 + 共享拓扑 + UV 的思想。

### Extends

- **3DMM / 生成式 3DMM（AlbedoGAN、Munch、FitDiff）**：从离散标签 / 身份条件 → **连续生物物理条件**；并同时建模 $D$（大形状）+ $H$（中高频）+ $A$。
- **GANtlitz / Munch**：把「高分辨率 PBR 贴图生成」拓展为「带形状与反演能力的统一模型」。
- **Iglesias-Guitian 2015**：从「解析的生物物理老化模型」→ 学到的老化编辑（多出皱纹、异质性与几何变化）。

### Contrasts

- **DreamFace（SDS 文本生成全头）**：文本太粗、无细粒度控制、不探索 face inversion；
- **Li et al. 2024（老化）**：2D 图像空间 + 3D uplifting，不是 3D 生成模型、也不能当反演先验；
- **AlbedoGAN**：不建模 PBR，albedo 里烤了信息；**GANtlitz**：不建模形状、无重建；
- **Munch / Li et al. 2020**：依赖人工标签；本文用客观反解标签；
- **[[2026-11-12-Marquez-Balduque — A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization|皮肤反解 2026]]（同一研究方向的两条路）**：那篇从单光单视角照片反解**一个部署参数 $d$**（5 个标量 + 混合规则）；本篇从单视图反解**整张图的潜变量**（$z_0$）再编辑 —— 一个部署导向、一个生成 / 编辑导向；共同点是都用可微渲染且都需要先验。

### Related

- **[[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]]（今天的经典）** —— 多极子 + 多层皮肤扩散：每层自己的 $\sigma_a,\sigma_s,\eta,d$，原文明确「改每层的属性（如血浓度、黑色素）可改整体外观」。本文的参考文献 [16] 是 **Donner & Jensen 2006**（*A spectral BSSRDF for shading human skin*，两层油 / 黑色素 / 血红蛋白）而不是 2005：**2005 管输运的分层，2006 管色素的光谱，2025 管色素的生成条件**。
- **[[Subsurface Scattering]]** —— 皮肤 SSS 的概念页；Liu 2025 的渲染用的是均匀介质随机游走（Wrenninge et al. 2017 的数值反演），不是层模型。
- **[[Differentiable Rendering]] / [[Inverse Rendering]]** —— 式 9 的 DR 引导与 Alg. 1 的反演分别是这两条线的具体实例。
- **[[Physically Based Rendering]]** —— $A,H,D$ 三图 → PBR 贴图；高光是启发式而非微面物理。
- **[[2026-12-02-Figueroa-Araneda — JADE Translucency Needs a Medium|JADE 2026]]** —— 同为「把物理量放进表示」：JADE 把介质常数放进渲染，Liu 2025 把色素统计量放进条件。

### Followed By

- **待观察（三条）**：① **生成 + 分层输运**：把黑色素 / 血红蛋白真正作为吸收体进多层扩散（Donner 2005）而不是均匀随机游走；② **9 个物理标签 → 引擎 SSS 参数的映射**（`Subsurface Profile` 的 scatter radius 与黑色素浓度之间差一个反解）；③ **表情 / 动态（4D）** 与公开数据 / 代码。

## Personal Knowledge State

**Normal。** 判断依据：

- **Easy**：扩散模型、CFG、DDIM 反演、可微渲染——日常概念；「用文本提示切换生成哪张图」看一眼就懂。
- **Normal（本篇要补的）**：① **9 个条件怎么从 albedo 反解出来**（Aliaga 2023 的高光谱反解）以及为什么这比族群标签好；② **两阶段为什么是 768²→2K、Refiner 为什么要吃三张图**；③ **双 CFG（文本模态 + 条件）为什么不能合成一条**；④ **Table 1 的读法**：naive DR 为什么比 init 还差。
- **Hard（暂不读）**：Direct Inversion 的残差推导；式 9 里 $s_{DR}$ 项的 CFG 变体为什么收敛到同一个条件分布；VAE 对重尾分布的归一化为何必须是 sigmoid 形式。
- **不需要**：Mitsuba 3 的双 GGX 细节、Aliaga 高光谱反解的内部数值。

## Learning Value

1. **「标签空间决定可控性」**：连续、客观、有量纲的物理量（黑色素 / 血红蛋白）替代离散主观类别（族群）—— 这条判断可以搬去任何可控生成系统。
2. **「相关性是数据的，不是损失的」**：明确不做属性增强，是为了不剪断 shape–skin 的耦合 —— 数据增强不是免费的。
3. **「两阶段分工」**：Generator 管「分布 + 条件」，Refiner 管「细节 + 跨通道一致性」（吃三张图）。
4. **「一个网络多个模态」**：文本提示当开关，比多套权重省参数，比拼通道省架构 —— 前提是模态之间有共享结构（这里都是 UV 图）。
5. **「先验 + DR」的药方**：Table 1 里 naive DR 19.25 dB 输给「什么都不做」21.84 —— 说明在病态反演里，**约束比优化器重要**；把 DR 塞进 CFG（而不是 finetune）是低成本适配。
6. **「检查可控性的物理性」**：看控制量是否进入了观测方程。Liu 2025 的黑色素进入了反照率（标签来自 albedo），但没进入输运（渲染是均匀介质）—— 这是「半物理」的典型结构，值得警惕也值得学习。

## Visualization

![[Research/Files/Pictures/Liu 2025 — 图1 生成样例与生物物理条件操控.png]]
**读图**：上排固定身份、逐列改条件（年龄 / 性别 / 黑色素 / 血氧等）；下排固定条件、换身份。**条件旋钮与身份旋钮相互独立。**（Fig. 1，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图2 两阶段生成管线Generator与Refiner.png]]
**读图**：Generator 按文本提示 $p_G$ 与条件生成 $D$ / $H$ / $A$ 之一（768²）；Refiner 接收三张图的拼接，按另一条提示 $p_R$ 把指定那张 ×4 上采样到 2K。**注意箭头：三张图都进 Refiner，但只有被提示的那张出 2K。**（Fig. 2，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图3 从模板网格逐图叠加的建脸过程.png]]
**读图**：$\bar G$（模板）→ $+D$（大形状）→ $+H_{\text{disp}}$（中频几何）→ $+A$（反照率）→ $+H_{\text{bump}}$（高频细节）。**三张图各自的职责一张图看完；注意 $D$ 单独就能改变整张脸的轮廓。**（Fig. 3，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图6 Refiner开启前后的细节对比.png]]
**读图**：两个随机身份，左 = Refiner 关（768²），右 = Refiner 开（2K）。**毛孔、唇纹、细皱纹这些高频细节全靠 Refiner 补出来。**（Fig. 6，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图7 数据集标签分布与黑色素浓度示例.png]]
**读图**：数据集（2001 张）与 Bai et al. 模型（54K 合成）的条件标签分布对照；下方一排 albedo 示例展示黑色素浓度从低到高。**读这张图要看的是「分布不完全平衡」——作者自己也是这么说的。**（Fig. 7，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图9 固定条件采样的多个身份.png]]
**读图**：固定同一组人口统计 + 生物物理条件，采多个身份：整体肤色一致，但**雀斑 / 斑点的空间分布随身份不同** —— 条件只控统计量，不控布局。（Fig. 9，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图10 与启发式编辑的对比.png]]
**读图**：每行 Original / +M / −M / +B / ++B，各自并排「启发式（Aliaga 2023 经验公式）」与「Ours」。幅度：黑色素 ±300% / −90%、血液 +150% / +300%。**启发式只改色调，Ours 连异质性与几何一起改。**（Fig. 10，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图11 老化控制与Iglesias-Guitian模型对比.png]]
**读图**：两个身份，Original / Iglesias-Guitian 2015 / Ours；老化参数口径为黑色素、血红蛋白、表皮厚度各降约 20%（6%/十年 × 3 个十年）。**Ours 有皱纹与更大的几何变化，Iglesias 只有颜色的平滑变化。**（Fig. 11，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图12 单视图反演albedo与环境图.png]]
**读图**：五列 = 初始 / 仅 DR（naive）/ Ours / Ours+DR / 参考（环境图作内嵌小图）；三行 = 同视角渲染 / 反演出的 albedo + 环境图 / 换光照与视角后的渲染。**第 3 列（Ours）已经比第 2 列（DR）更接近参考——Table 1 的纹理 25.26 vs 19.25。**（Fig. 12，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图13 单视图反演形变图.png]]
**读图**：五列同上，对形变图做反演；上排用恒定 albedo、下排用棋盘格以便看几何。**形状这项要 Ours+DR（23.19 dB）才真正赢：（Ours 单独 18.63 与 init 18.16 几乎没差）。**（Fig. 13，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图14 潜空间身份插值.png]]
**读图**：三组身份对，第一列与最后一列是端点，中间是潜空间插值的中间身份。**过渡平滑、无跳变 —— 说明 $z$ 空间是连续的。**（Fig. 14，Liu et al. 2025）

![[Research/Files/Pictures/Liu 2025 — 图15 资产反演与条件编辑.png]]
**读图**：每行 = 一个身份的 DDIM 反演重建，随后从左到右沿某一条件渐进编辑。**身份保持、属性连续变化 —— 这就是 Alg. 1 的成品图。**（Fig. 15，Liu et al. 2025）

## Notes

- **入库日期 2026-12-26（周五）**，arXiv 流水 `Fri, 25 Dec 2026`（美东）批次；该文 `arXiv:2612.40133v1 [cs.GR]`，2026-12-24 提交（作者归档稿）；正式版 **Computer Graphics Forum 44(4), e70170（EGSR 2025）**，DOI `10.1111/cgf.70170`；13 页 15 图。PDF 自 `https://arxiv.org/pdf/2612.40133`（46,196,336 B，已存 `Research/Files/PDF/Liu 2025 - Controllable Biophysical Human Faces.pdf`）。
- **作者与单位**：**Minghao Liu**（UCSC；工作完成于 Meta Reality Labs 实习期间）、Stephane Grabli、Sébastien Speierer、Nikolaos Sarafianos、Lukas Bode、Matt Chiang、Christophe Hery、**James Davis**（UCSC）、Carlos Aliaga —— 主体为 **Meta Reality Labs + UCSC**。致谢：Priyamvad Ravindra Deshmukh 提供数据集、Adrian Jarabo 审稿意见。
- **为什么是这篇**：今日批次 8 条里，4 条 cs.GR 正刊中：I, ERICA 是全身体 Codec Agent（VR 对话）、PNEO 是变形体碰撞的神经能量算子、PercepTune 是图形代码的感知引导搜索、只有这一篇是**渲染 / 皮肤外观**主轴，且直接接上本库的 [[Subsurface Scattering]] 与 [[2026-11-12-Marquez-Balduque — A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization|皮肤反解 2026]] 线；它的标签来自 Aliaga 2023（生物物理皮肤参数），与今天经典（Donner & Jensen 2005 多层皮肤）构成「层 → 色素」的二十年对照。**属「期刊版补档」**（正式版 2025，arXiv 补档 2026-12-24）。
- **与今天的经典的关系（精确版）**：Liu 2025 的参考文献 [16] 是 Donner & Jensen 2006（*A spectral BSSRDF for shading human skin*，Rendering Techniques 2006）、[17] 是 Donner et al. 2008（layered heterogeneous）；**没有直接引 2005 的多极子论文**。两者是概念上的同族：都认为皮肤外观的物理坐标是吸收体（黑色素 / 血红蛋白 / 血）而不是颜色；2005 把坐标放在「层 + σa/σs」上，2025 把坐标放在「从 albedo 反解的 9 个统计量」上。
- **库内修正**：本库此前把 Donner 的多层皮肤误记为「Donner et al. 2011」（[[Subsurface Scattering]] 时间线与 Important Papers、[[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]] 的两处时间线、[[2026-11-14]] 的时间线）。今日已改正为 **Donner & Jensen 2005**（多层 + 薄板；见今天经典笔记）；2006（两层皮肤光谱 BSSRDF）与 2008（异质分层）是后续，不是同一篇。
- **图的取舍**：15 张原图中提取 12 张（Fig. 1, 2, 3, 6, 7, 9, 10, 11, 12, 13, 14, 15）为 PDF 矢量高分辨率裁剪（矩阵 3×；Fig. 14/15 为跨页大图用 2×）；**未提取**：Fig. 4（CFG 值影响，5 张小图）、Fig. 5（随机采样脸，4 张小图）、Fig. 8（归一化像素分布直方图）—— 都是辅助说明，不影响正文理解。裁剪框按 `page.get_text("blocks")` 的图注 bbox 收紧，已逐张 ViewImage 确认无图注、子图标签完整。
- **表的口径**：Table 1 的 MAE / MSE / PSNR 是渲染图与参考图的像素误差（单视图；`init` = 初始状态、`DR` = naive 可微渲染、`Ours` = 本文先验无 DR、`Ours DR` = 先验 + DR 引导 + 末段精修）；Fig. 10 的 +M / −M / +B / ++B 幅度是 Aliaga [1] 经验公式的黑色素 ±300% / 90%、血液 150% / 300%；Fig. 11 的老化幅度是黑色素 / 血红蛋白 / 表皮厚度各约 −20%（对应 Iglesias-Guitian 的 6%/十年 × 3 个十年）。
- **两处容易读错的地方**：① 「$N=9$」不是 9 个物理量，而是 7 个量展开成 9 个分量（$m,h$ 各取 mode + std）；② 「2K」是 $2048^2$（Generator 768² → 下采样 512² → Refiner ×4），而 $D$ 始终 768²。
- **术语**：biophysical manifold（生物物理流形）、$D/H/A$ maps（形变向量场 / 高度 / 反照率）、Generator / Refiner、modality switch（模态开关）、dual CFG（双条件无关引导）、v-prediction、sinusoidal condition embedding、Direct Inversion、DRGuidance、DDIM inversion。
- **入库序号**：今日新建两篇 —— 本页（前沿）与 [[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]]（经典）；[[Index]] 记 Papers 302 → **304**（Concepts 104 不变）。
- **未建页的邻居（记名）**：Aliaga et al. 2023（高光谱肤色空间，**最高优先**：Liu 2025 的标签来源 + 可作「皮肤反解」线的上一站）、Donner & Jensen 2006（两层光谱 BSSRDF）、Donner et al. 2008（分层异质）、Iglesias-Guitian et al. 2015（老化）、Bai et al. 2023（54K 合成 albedo）、RGB2X（Zeng 2024）、DiffusionSAT（Khanna 2023）、Direct Inversion（Ju 2023）、FitDiff（Galanakis 2023）。
- **一条未追的线**：文中「把 9 个条件用正弦嵌入 + MLP 编码、不用文本编码数值」的做法（照 DiffusionSAT）与 Diffusion Models 的数值条件化这一支同构 —— 下次遇到「物理量当条件」的生成论文（如材质 / 流体 / 气象）可回挂本库的 [[Multiresolution Hash Encoding]]（另一种数值条件编码）作对照。
