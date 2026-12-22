---
type: paper
title: "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
authors: ["Jongyoon Kim", "Jungdam Won"]
year: 2026
published: "2026-12-17"
venue: "arXiv 预印本（cs.CV；arXiv:2612.29510v1），14 页 7 图 13 表"
url: "https://arxiv.org/abs/2612.29510"
doi: ""
code: "https://github.com/jonggul2/InstantGS"
project_page: "https://jonggul2.github.io/instantgs/"
category: ["gaussian-splatting", "training", "systems", "gpu", "performance", "density-control"]
importance: A
historical_importance: 3
game_relevance: 4
production_readiness: "Research（完整系统 + 单卡 RTX 5090 评测 + 代码已放出；无引擎集成；面向采集端 / 离线训练）"
user_level: Normal
status: unread
aliases: ["InstantGS", "亚秒 3DGS 训练", "0.6 秒 3DGS", "训练循环重设计"]
tags: [gaussian-splatting, training, systems, gpu, cuda-graph, density-control]
---

# Kim & Won — InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training (2026)

## TL;DR

**3DGS 训练慢，不只是「某个 kernel 慢」；把整条训练循环重写成 GPU-native（一张 CUDA graph、每迭代零 CPU–GPU 同步、预分配内存、多视角合成一次前向/反向），再让密度控制只按训练中已经累积的证据做决定（探针晶格选子代 + 用 Adam 二阶矩估剪枝损失），最后重配训练配方（大 batch + 1000 步）—— RTX 5090 上 Mip-NeRF360 平均 0.60 s / 场景，比 3DGS 快 960–2900×、比 LiteGS 快 49–66×。**

- **数字**：M360 **0.60 s** / T&T **0.53 s** / DB **0.31 s**（快速配置；PSNR 27.32 / 23.58 / 30.22，SSIM 0.822 / 0.857 / 0.910）；**Quality 配置** 2.41 / 1.91 / 1.07 s，三个数据集 PSNR / SSIM / LPIPS 全部最优（M360 PSNR 28.17 与 LiteGS Quality 两位小数并列）。渲染 FPS 6765 / 6810 / 11214。
- **四层贡献**：① **基座** = SAD-GS 的结构感知致密化 + Improved-GS 长轴分裂 + GDAGS 冲突梯度加权 + LiteGS 的 Morton 排序 / heavy-first / 16×8 瓦片 / half 混合 + Taming-3DGS 只更新可见高斯 + AdamW-GS 尺度解耦正则 + ResGS 渐进分辨率 + SuGaR 二元熵不透明度正则；② **evidence-guided density control**：固定 $3\times3\times3$ 探针晶格上预累积统计，只给「满足父分裂判据且仍有明显误差」的探针位置生子；剪枝按二阶 Taylor 估的 loss 增量 $\Delta L_i\approx\tfrac12 v_i/(1-o_i)^2$（$v_i$ = Adam 的二阶矩），**两次决策都不额外渲染**；③ **系统优化**：kernel fusion、去掉每迭代 CPU–GPU 同步、CUDA graphs、SH 用 MXINT8 / 优化器状态用 MXFP8、SH 从 $N\times45$ 转置成 $45\times N$、参数更新融进反向、预分配、GPU 端 radix sort + 64-bit 打包 key、多视角 batch 当成一张大图一次前向/反向、分组近似 heavy-first、half2 双高斯 alpha、直接损失梯度、$3\times3$ SSIM 窗口；④ **配方**：1000 步、batch 4→2（第 800 步）、分辨率 4→2→1（第 400 / 600 步）、SH 阶 150 / 350 / 550，$L=(1-\lambda)L_1+\lambda L_{\text{D-SSIM}}+\lambda_2 L_2$。
- **一句话**：**「优化单个 kernel 不等于端到端快」** —— Table 3（M360 全程 profile）：SAD-GS 的 GPU 空转 **2875 ms** → InstantGS **4 ms**；L2↔显存流量 **34.93 TB** → **0.48 TB**；指令数 **15.41 T** → **0.55 T**。
- **下游**：把系统优化塞进 i3DGS（不动重建算法）→ 每关键帧 230 → **24 ms**；同一 202 ms 延迟预算下跑 500 步（原 30 步）→ PSNR 27.68，**超过** i3DGS 采集后再精修 20 epoch 的 27.36（且总时间 48.1 s vs 84.6 s）。给 MoRGS-s 逐帧 2755 → **24 ms**（115×），低于 30 FPS 输入的 33 ms 帧间隔 → **实时流式 4D 重建**（渲染 FPS 633 → 8439）。

![[Research/Files/Pictures/Kim 2026 — 图1 同样0.28秒训练 四方法质量与总时间对照.png]]
**读图**：Deep Blending 的 playroom 场景，所有方法都只训练 **0.28 s**（= InstantGS 跑完所需的时间）：3DGS / SAD-GS / LiteGS 几乎全是糊的，**只有 InstantGS 已经看清地毯、玩具与房间结构**；右侧横条是各方法**各自收敛所需的总时间**：3DGS **757 s**、SAD-GS 29.2 s、LiteGS 19.8 s、InstantGS **0.28 s**。（Fig. 1，Kim & Won 2026）

## Problem

**实时渲染 ≠ 实时重建。** 3DGS 的渲染早已实时（毫秒级/帧），但每个新场景仍要优化一遍高斯，**常见的加速方法也还要几十到几百秒** [5,15,30–32,34,39]。于是重建通常被留在采集之外，成为一个离线处理阶段：

- 交互式采集时，用户需要**边拍边判断**：质量够不够、哪里缺覆盖、下一个视角该去哪；若优化要几十秒，反馈来得太晚，只能日后补拍；
- 把优化压进实时，才可能「**拍的时候就在重建**」（在线重建 / 流式 4D）。

**已有路线为什么不够**（§1–2）：

| 路线 | 代表 | 做法 | 剩余瓶颈 |
|---|---|---|---|
| 减迭代 / 改密度控制 | SAD-GS、FastGS、EDGS | 更少步数收敛 / 跳掉致密化 | 每步仍要处理全部可见高斯 |
| 改渲染工作量 | DashGaussian、Turbo-GS、ShorterSplatting、Speedy-Splat、SkipGS | 少渲像素 / 少 tile 对 / 小高斯 | 只动「渲染那一段」 |
| 换优化器 | 3DGS-LM、LM-RS、3DGS2 | 二阶步数少但每步贵 | 每步要解正规方程 / 采样 |
| 单 kernel / 局部系统优化 | Faster-GS、LiteGS、VkSplat、gsplat、Taming-3DGS | 融合优化器、Morton 聚类、Vulkan / 模块化 CUDA | **kernel 之间的 launch、同步、内存搬运还在** |
| 预训练前馈重建 | pixelSplat、MVSplat、AnySplat、ReSplat、TokenGS | 直接从图像回归表示 | 分布外场景质量下降；不是逐场景优化 |

**核心诊断**：当单个 kernel 越做越快，**训练循环里的内存搬运、kernel launch、跨阶段同步** 反而成了主项；这时候继续抠单个算子收益递减，需要**整条流水线一起重设计**（存什么数据、怎么执行、怎么优化）。

**把墙钟时间写成账**（本库整理的口径）：

$$
T_{\text{train}} \;=\; N_{\text{iter}}\times\big(t_{\text{work}}+t_{\text{overhead}}+t_{\text{idle}}\big).
$$

InstantGS 四项都动：$N_{\text{iter}}$（配方 → 1000 步）、$t_{\text{work}}$（密度控制减高斯、精度/布局/融合）、$t_{\text{overhead}}$（融合 + CUDA graph + 预分配）、$t_{\text{idle}}$（去掉每迭代 CPU–GPU 同步、多视角 batch）。

## Historical Context

- **2023 [[Gaussian Splatting|3DGS（Kerbl et al. 2023）]]**：显式高斯 + 可微光栅化，渲染实时；但逐场景训练要几十分钟（本文 Table 1 里 3DGS 在 M360 平均 **820 s**）。
- **2024 Taming-3DGS**（SIGGRAPH Asia 2024）：每步只更新**当前视角可见**的高斯，省掉不可见高斯的更新 → 快，但掉质量；**AdamW-GS**（ICLR 2026）用周期性衰减优化器状态把质量补回来。
- **2025 二阶与稀疏路线**：3DGS-LM（ICCV 2025，缓存光栅化中间梯度做 LM）、LM-RS（3DV 2026，无矩阵二阶 + 残差采样）、3DGS2（SIGGRAPH 2025，逐属性小 Newton）、Speedy-Splat（CVPR 2025，精确 tile 覆盖 + 稀疏像素）、ShorterSplatting（CVPR 2026，缩小小高斯的覆盖 tile 数）、AbsGS / 3DGS-MCMC / Mini-Splatting 等密度控制。
- **2026 系统路线爆发**：**Faster-GS**（CVPR 2026，把优化器融进光栅化器的反向 pass）、**LiteGS**（ECCV 2026，Morton 有序聚类 + 每 tile 单 warp + 16×8 瓦片 + half 混合）、**SAD-GS**（SIGGRAPH 2026，用训练图像的局部频率 / 结构张量图决定怎么分裂，几千步收敛）、**FastGS**（CVPR 2026，100 秒训完）、**VkSplat**（EG 2026 short，Vulkan compute 跨厂商训练）、**gsplat**（JMLR 2025，模块化 CUDA 库）；以及 **i3DGS**（SIGGRAPH 2026，在线重建，230 ms/关键帧）与 **MoRGS**（CVPR 2026，流式动态 3D 场景）。
- **方法论的直接祖先：[[InstantMimic — A High Performance System for Learning Physics-based Skills in Seconds|InstantMimic（SIGGRAPH Asia 2026）]]**。InstantMimic 在物理技能强化学习里做「GPU-native 训练设计」，本文明说受它启发：**把「训练循环」而不是「某个函数」当作优化单元**。
- **本文（2026-12-17 arXiv）**：InstantGS 把这批零件拼到极致（基座 + 自己的密度控制 + 系统重写 + 配方），把 M360 压到 0.60 s，并把同一套系统优化借给 i3DGS / MoRGS-s 做在线与流式 4D。

## Previous Work

| 类别 | 代表工作 | 关键做法 | 与本文的关系 |
|---|---|---|---|
| 密度控制 / 致密化 | 3DGS ADC、AbsGS、EDGS、SAD-GS、GDAGS、Mini-Splatting、PUP 3D-GS、GaussianSpa | 按视空间梯度 / 局部频率 / 不确定性增删；或干脆不做致密化 | **Based On** SAD-GS 的局部频率分裂；本文改为「只在有证据的探针位置生子」+「按损失增量剪枝」 |
| 渲染工作量 | DashGaussian、Turbo-GS、ShorterSplatting、Speedy-Splat、SkipGS | 渐进提分辨率、只渲部分像素、缩小高斯、精确 tile 集合、跳过稳定视角的反向 | 基座采用 ResGS 渐进分辨率、SuGaR 二元熵（朝着 ShorterSplatting 的目标换个正则器） |
| 优化器 | 3DGS-LM、LM-RS、3DGS2、Taming-3DGS、AdamW-GS | 二阶 / 局部更新 / 只更新可见高斯 / 解耦正则 | 基座采用 Taming 的可见性更新、AdamW-GS 的尺度正则；**不换 Adam**，改的是工作量与执行 |
| 系统优化 | ARC、Faster-GS、LiteGS、VkSplat、gsplat | warp 级原子归约、融合优化器、Morton 聚类 + warp/tile、Vulkan、模块化 CUDA | **Based On** LiteGS 的多个零件与 Faster-GS / VkSplat 的融合更新、打包 key 思路；把优化范围扩展到整条循环 |
| 预训练前馈 | pixelSplat、MVSplat、AnySplat、ReSplat、TokenGS | 图像 → 高斯/场直接回归 | **Contrasts**：本文坚持**不预训练**的逐场景优化（OOD 质量不退化），用速度换掉预训练的必要性 |
| 基线（对比对象） | 3DGS、Faster-GS、DashGaussian、Taming-3DGS、ShorterSplatting、FastGS、SAD-GS、LiteGS | 官方实现、统一协议复现 | Table 1 的对手；`InstantGS (Quality)` 也全部比它们快且指标更好 |

## Core Idea

### ① 基座：不发明零件，先把「2026 年最好的零件」装成一台能跑快的车

§3.1 的 base pipeline 是十余个已有想法的组合，**单独看没有一件是本文原创**，但它的作用是「让后面两步有可优化的对象」：

- **收敛快**：SAD-GS 的结构感知致密化；Improved-GS 的 **Long-Axis Split**；GDAGS 对**梯度方向冲突**的高斯加权；
- **处理高斯便宜**：LiteGS 的 **Morton 排序**、**heavy-first 瓦片调度**、删掉从未可见的高斯、**$16\times8$ 光栅瓦片**、**半精度混合**；
- **更少无用更新**：Taming-3DGS 只更新**可见**高斯；AdamW-GS 对 **scale** 做解耦属性正则（补回质量）；
- **渐进分辨率**：ResGS 的 $1/4\to1/2\to1$（前期渲染便宜）；
- **更短的逐像素列表**：SuGaR 的**二元熵**把不透明度往 0 或 1 推（换个正则器实现 ShorterSplatting 的目标）。

结果：M360 上 SAD-GS 40.8 s → base pipeline **26.0 s**（−36%），PSNR 27.21 → 27.23（Table 2；三个数据集降 20–36%，质量不变）。

### ② Evidence-guided density control：两次「删」都不额外渲染

**生长：探针晶格 + 只给「有证据」的位置生子（§3.2, 图 3）**

- SAD-GS 会把一个投影范围超过**局部纹理波长**（从训练图像的结构张量图估出）的高斯，沿三个主轴一次性裂成 $n_x\times n_y\times n_z$ 个规则子代 —— **无论那一片到底还有没有误差，位置全生**。
- InstantGS：**候选子代位置只有在分裂那一刻才确定** ⇒ 事先在一个固定的 **$3\times3\times3$ 探针晶格**（放在近似子代位置）上累积训练统计（每个探针每步都跟着投影、跟着算梯度）；到分裂时，**子代仅在同时满足两个条件时创建**：
  1. 探针满足父高斯的**分裂判据**（SAD-GS 的局部频率违反 / 多视角一致性等）；
  2. 探针处仍有**明显残余误差** —— 代理量是探针投影像素处的 **loss 梯度幅值 $\lVert\partial L/\partial C\rVert_1$**（$C$ 为渲染颜色），与晶格平均值相比。
- 结果：**不需要额外渲染**，也不需要在分裂时回溯检查；图 3 里只有蓝点（satisfied）的子代被建（created），其余虚线跳过（skipped）。

**剪枝：用优化器已经维护的二阶矩当 Fisher（§3.2, 式 1–2, 图 6）**

除了按 3DGS 的「低不透明度」剪，本文还剪「**删掉它让训练 loss 涨得最少**」的高斯。删掉第 $i$ 个高斯 ≡ 把它的不透明度 $o_i$ 设成 0。把 loss 对 $o_i$ 做二阶 Taylor 展开：

$$
\Delta L_i \;=\; L\big|_{o_i=0}-L \;\approx\; -\frac{\partial L}{\partial o_i}\,o_i+\frac12 H_i\,o_i^2,\qquad H_i=\frac{\partial^2L}{\partial o_i^2}.
$$

在收敛附近（驻点）一阶项消失 ⇒ $\Delta L_i\approx\tfrac12 H_i o_i^2$；Fisher 近似把 $H_i$ 换成**训练视角上梯度平方的均值** —— 但那要每次剪枝都渲染所有视角，太贵。**替代品：优化器本来就在维护的二阶矩 $v_i$**（对不透明度梯度的滑动平均）。注意优化器更新的是 **sigmoid 之前的参数 $\tilde o_i$**（$o_i=\sigma(\tilde o_i)$），链式法则 $\partial o_i/\partial\tilde o_i=o_i(1-o_i)$ 一换：

$$
\Delta L_i \;\approx\; \frac12\,\mathbb E\!\left[\left(\frac{\partial L}{\partial o_i}\right)^2\right]o_i^2
\;=\; \frac12\,\mathbb E\!\left[\left(\frac{\partial L}{\partial \tilde o_i}\right)^2\right]\frac{o_i^2}{\big(o_i(1-o_i)\big)^2}
\;\approx\; \frac12\,\frac{v_i}{(1-o_i)^2}.
$$

- 每次密度控制步，按这个分数从低到高**删掉固定比例（0.25）**；
- 分子 $v_i$ 是「logit 空间的梯度能量」，分母 $(1-o_i)^2$ 把接近饱和（$o_i\to1$）的高斯保护起来 —— **一个已有的一阶表观量 + 二阶矩，零额外渲染**；
- **图 6**（M360 平均，300 步）：不剪枝 0.70 s / 27.36 dB / 1.90M 高斯；不透明度剪枝 0.60 s / 27.19 dB / 1.54M；Speedy-Splat 敏感度剪枝 0.67 s / 27.33 dB / 1.50M；**Ours 0.60 s / 27.32 dB / 1.48M** —— 同样时间下比不透明度剪枝高 0.13 dB，高斯最少。
- 总体：高斯数 **−24–29%**、训练时间 **−9–18%**、PSNR/SSIM 基本不动；LPIPS 在 M360 / T&T **略升**（高斯少 ⇒ 高频细节少一点）。

### ③ 系统优化：三层，把「空转 + 搬运」打掉（§3.3）

**A. 降低训练开销（§3.3.1）**

- **Kernel fusion**：参数激活、致密化统计、密度控制操作都融进自定义 CUDA kernel；连 SAD-GS 的**结构张量预计算**也融合 —— **0.55 s → 0.004 s / 场景**（原文亦说明 Table 1 的训练时间对 SAD-GS 与 InstantGS **都不含**这一步）；
- **CPU–GPU 同步**：可见性选择、密度控制的中间结果**留在 GPU**，不再每迭代读回 CPU；
- **CUDA graphs**：把可复用的 kernel 序列录成图，逐迭代 replay；高斯数变化时只改网格维度与 kernel 参数，**不重建图**；
- **少做无用功**：视锥外高斯**跳过投影**；频率 / 致密化统计**只在需要时才收集**；
- **预计算与复用**：相机矩阵、GT 图像、光栅化缓冲区**一次准备、处处复用**。

**B. 高斯存储与参数更新（§3.3.2）**

- **精度与布局**：高阶 SH 系数存 **MXINT8**、优化器状态存 **MXFP8**（每 32 个连续高斯共享一个 scale）；1–3 阶 SH 的数组从 **$N\times45$ 转置成 $45\times N$**（处理连续高斯的线程访问连续内存地址，合并访存）；
- **融合参数更新**：学 Faster-GS / VkSplat —— 每个高斯的参数与优化器状态**在反向 pass 里直接由梯度更新**，省掉梯度写回再读出的往返；不透明度 / scale 正则也在这一步施加；
- **预分配内存**：参数、优化器状态、致密化统计都带余量预分配，耗尽才扩；存储只在**每次密度控制步之后**（生 + 删都做完）整理一次。

**C. 光栅化与 loss（§3.3.3）**

- **排序**：Gaussian–tile 对数每步都变；基座要把它读回 CPU 才能分配 / 基数排序 ⇒ 每步都同步。改为**预分配带余量缓冲**、**radix sort 直接从 GPU 读计数**；把高斯索引、tile 索引、量化深度 [VkSplat] **打包进一个 64-bit key**，省掉单独的 value 数组 ⇒ **每迭代不再有 CPU–GPU 同步，整步可录成一张 CUDA graph**；
- **多视角 batch**：基座每个视角各跑一遍前向 / 反向；本文把**所有视角当成一张大图**，构造**一份 Gaussian–tile 对列表**，整个 batch 只跑一次前向 / 反向 ⇒ 摊薄 per-view 开销，支持更大 batch，**从而用更少迭代**；
- **负载均衡**：LiteGS 是「按对数精确排序、最重的 tile 先做」；本文改为**按对数分组**（近似 heavy-first，调度更便宜）；前向把**重 tile 的 alpha 混合拆到多个线程块**，反向**多个 warp 处理每个 tile 内不同高斯段**（各自按像素并行，起点是前向存在段边界的逐像素混合状态）；
- **半精度光栅化**：前向用 **half2** 一次算相邻两个高斯的 alpha；
- **直接损失梯度**：不再「先算标量 loss 再反传」，而是**在一个 kernel 里直接算整个图像空间 loss 的梯度**（不显式求值、不存中间张量）；SSIM 窗口从标准 $11\times11$ 缩到 **$3\times3$**（质量影响很小）。

### ④ 训练配方：架构变了，配方要跟着变（§4.1）

$$
L=(1-\lambda)L_1+\lambda L_{\text{D-SSIM}}+\lambda_2 L_2
$$

- **为什么能这么改**：多视角光栅化器让**每个视角的边际成本随 batch 增大而下降**（§3.3.3）；于是「大 batch + 远少迭代」是划算的 —— 配方不是拍脑袋调参，而是**协同设计的一部分**；
- **Table 6（快速配置）**：**1000 步**；batch **4→2（第 800 步）**；图像降采样 **4→2→1（第 400 / 600 步）**；SH 阶 **150 / 350 / 550**；Adam $\beta_1=0.6,\beta_2=0.9985$；D-SSIM 权重 $\lambda=0.65$（M360, DB）/ $1.0$（T&T）；SSIM 窗口 $3\times3$；$\lambda_2=6$；scale 正则 $10^{-7}$；不透明度熵 $0.03$；致密化 60–700 步；opacity reset 间隔 200；
- **Quality 配置**：1600 步、batch 8→2（900 步）、降采样 8→4→2→1（400 / 500 / 750 步）；其余见原文 Table 6。

## Technical Approach

**按原文重建的一步流程（示意，非原文伪代码）**

```text
for iter = 1 .. 1000:
    # 配方：分辨率 4→2→1 (400/600)；batch 4→2 (800)；SH 阶 150/350/550
    batch = all_views_as_one_large_image(current_views)
    project Gaussians (skip frustum-outside)
    sort  -> one 64-bit key = (Gaussian idx, tile idx, quantized depth); GPU-side radix count
    rasterize -> 16×8 tiles, grouped heavy-first, half2 alpha; backward: multi-warp per tile
    loss & grad -> L1 + D-SSIM (3×3) + L2, gradient computed directly in one kernel
    backward -> fused parameter update + Adam states + opacity/scale regularizers
    if 60 ≤ iter ≤ 700 and density step:
        probe statistics (3×3×3 lattice) -> selective child creation (satisfied & high error)
        optimizer-guided pruning: score v_i / (1-o_i)^2, remove lowest 25%
```

**实验设置（§4.1）**：PyTorch + 自定义 CUDA；单张 **RTX 5090**；Mip-NeRF360 9 场景（室外 4× / 室内 2× 降采样，同 3DGS 协议）、Tanks&Temples 2、Deep Blending 2；每 8 张留 1 张测试；基线全部用作者官方实现、统一协议复现；训练时间**不含**结构张量预计算（SAD-GS 与 InstantGS 同口径）。

### Table 1（核心读数；时间 s / PSNR / SSIM / LPIPS / 高斯数；FPS 见原文）

| 方法 | Mip-NeRF360 | Tanks&Temples | Deep Blending |
|---|---|---|---|
| 3DGS [21] | 820 / 27.55 / 0.816 / 0.215 / 2.7M | 508 / 23.76 / 0.852 / 0.169 / 1.6M | 885 / 29.79 / 0.907 / 0.239 / 2.5M |
| SAD-GS [32] | 40.8 / 27.21 / 0.820 / 0.197 / 3.5M | 69.8 / 23.54 / 0.857 / 0.147 / 2.6M | 31.4 / 29.89 / 0.908 / 0.236 / 1.8M |
| LiteGS [30] | 29.5 / 27.57 / 0.815 / 0.228 / 1.0M | 35.0 / 23.69 / 0.844 / 0.183 / 1.0M | 20.3 / 30.16 / 0.908 / 0.247 / 1.0M |
| **InstantGS** | **0.60** / 27.32 / 0.822 / 0.217 / 1.5M | **0.53** / 23.58 / 0.857 / 0.172 / 0.8M | **0.31** / 30.22 / 0.910 / 0.252 / 0.8M |
| **InstantGS (Quality)** | 2.41 / **28.17** / **0.834** / **0.195** / 3.3M | 1.91 / **24.66** / **0.874** / **0.146** / 1.8M | 1.07 / **30.45** / **0.914** / **0.233** / 1.6M |

- **加速比（按表中时间直接算）**：vs 3DGS —— $820/0.60=1367\times$、$508/0.53=958\times$、$885/0.31=2855\times$ ⇒ 原文「960–2900×」；vs LiteGS —— $29.5/0.60=49\times$、$35.0/0.53=66\times$、$20.3/0.31=65\times$ ⇒ 原文「49–66×」。
- **快速配置的质量代价**：M360、T&T 的 PSNR **低于** 3DGS / LiteGS / SAD-GS（27.32 vs 27.55 / 27.57），论文归因于「迭代太少，高斯位置没有完全收敛」；但 SSIM 在三数据集**最好**；渲染 FPS 最高（6765 / 6810 / 11214，因为渲染也走加速光栅化器）。
- **Quality 变体**：三个数据集的 PSNR / SSIM / LPIPS **全部最佳**（M360 PSNR 28.17 与 LiteGS Quality 的 28.17 在两位小数上**并列**），且仍比所有基线快（最快的基线也在 20 s 以上）。

### Table 2 — 消融（每行只加上一项，M360 / T&T / DB，时间 s）

| 配置 | M360 | T&T | DB | 说明 |
|---|---|---|---|---|
| SAD-GS | 40.8 | 69.8 | 31.4 | 起点 |
| Base pipeline (§3.1) | 26.0 | 55.9 | 23.1 | −20–36%，质量不变 |
| + Density control (§3.2) | 22.1 | 45.6 | 21.0 | 高斯 −24–29%、时间 −9–18% |
| + Overhead reduction (§3.3.1) | 12.2 | 30.4 | 9.68 | 融合 / 去同步 / CUDA graph / 复用 |
| + Storage & updates (§3.3.2) | 7.65 | 21.2 | 6.10 | 精度 / 布局 / 融合更新 / 预分配 |
| + Rasterization & loss (§3.3.3) | 1.78 | 3.53 | 1.13 | 排序 / 多视角 batch / 负载均衡 / half2 / 直接梯度 |
| + Recipe (= InstantGS) | **0.60** | **0.53** | **0.31** | 大 batch + 1000 步 |

- 系统优化（§3.3）把相对 SAD-GS 的加速推到 **20–28×**（质量几乎不变）；最后配方把总加速推到 **68–132×**（相对 SAD-GS）。
- **注意最大的一跳**：`+ Rasterization & loss` 让 7.65 → 1.78 s（M360），`+ Recipe` 再 1.78 → 0.60 s；**算法项（密度控制）只是 22.1 → 26.0 中间那一小段**。

### Table 3 — GPU profile（M360 全程；Nsight Systems / Compute）

| 配置 | GPU idle | L2↔显存流量 | 指令数（warp 计） |
|---|---|---|---|
| SAD-GS | 2875 ms | 34.93 TB | 15.41 T |
| Base pipeline | 2774 ms | 22.40 TB | 6.54 T |
| + Density control | 3025 ms | 16.74 TB | 5.65 T |
| + Overhead reduction | 385 ms | 10.39 TB | 4.22 T |
| + Storage & updates | 302 ms | 4.06 TB | 4.01 T |
| + Rasterization & loss | 12 ms | 1.50 TB | 1.49 T |
| + Recipe（InstantGS） | **4 ms** | **0.48 TB** | **0.55 T** |

**读数**：base pipeline 把指令数砍了一半、流量降了 36%，但**空转几乎没动**（2875 → 2774 ms）—— 这正是「只优化 kernel 不够」的一手证据；去同步 / 融合把空转打到 385 ms；存储与光栅化两段把流量打到 1.5 TB；配方再靠少迭代把流量与指令压到 0.48 TB / 0.55 T。

### Table 4 — 在线重建（i3DGS，M360 的 garden / counter / bonsai 三段有序序列）

| 方法 | 每关键帧迭代 | 延迟 / 关键帧 | 总时间 | PSNR | SSIM | LPIPS |
|---|---|---|---|---|---|---|
| i3DGS [35] | 30 | 230 ms | 55.0 s | 26.74 | 0.838 | 0.222 |
| i3DGS + InstantGS | 30 | **24 ms** | 5.7 s | 26.65 | 0.833 | 0.226 |
| i3DGS + InstantGS | 500 | 202 ms | 48.1 s | **27.68** | **0.854** | **0.188** |
| i3DGS + 20 epochs（采集后离线精修） | 30 | – | 84.6 s | 27.36 | 0.847 | 0.196 |

- 只把**系统优化**接进 i3DGS（**不动它的重建算法**）：30 步时延迟 230 → 24 ms（约 10×），质量相当（26.74 → 26.65）；
- 用**同样的 202 ms 延迟预算**跑 500 步（原 30 步）：PSNR **+0.94 dB**（26.74 → 27.68），并且**超过** i3DGS 采集后再离线精修 20 epoch 的 27.36，总时间 48.1 s vs 84.6 s —— **边拍边重建的质量可以比拍完再修更好**。

### Table 5 — 流式 4D 重建（MoRGS-s，N3DV，输入 30 FPS）

| 方法 | 每帧重建时间 | PSNR | SSIM | LPIPS | 渲染 FPS |
|---|---|---|---|---|---|
| MoRGS-s [27] | 2755 ms | 32.64 | 0.954 | 0.115 | 633 |
| MoRGS-s + InstantGS | **24 ms** | 32.64 | 0.952 | 0.121 | **8439** |

**读数**：2755 → 24 ms（**115×**），低于 30 FPS 输入的 **33 ms** 帧间隔 ⇒ 实时流式 4D；质量几乎不变（PSNR 持平，SSIM −0.002、LPIPS +0.006）；渲染 FPS 633 → 8439。

> 本库自己记一笔跨论文账：**本页「墙钟 = 迭代 ×（工作 + 开销 + 空转）」的四项里，[[2026-11-24-Nge — PennyGS Full Resolution 3DGS Training in Minutes on Consumer GPUs|PennyGS 2026]] 只拆了「工作」（原语 / 像素 / 对），并把「每个删掉都要配补偿」作为判据；InstantGS 证明**「空转与访存本身可以和时间同量级」** —— 两者是同一张成本表的两半，不冲突。

## Key Contribution

1. **Evidence-guided density control**：用**训练中已累积的探针统计**决定哪些子代值得生（$3\times3\times3$ 晶格 + loss 梯度幅值 + 父分裂判据），用**优化器已有的二阶矩**当对角 Fisher 决定剪谁（$\Delta L_i\approx\tfrac12 v_i/(1-o_i)^2$）—— 两个决定**都不额外渲染**，高斯 −24–29%、时间 −9–18%。
2. **整条训练循环的系统重设计**：kernel 融合、**每迭代零 CPU–GPU 同步**、CUDA graphs、MXINT8 / MXFP8、SH 转置布局、融合参数更新、预分配、GPU 端 radix sort + **64-bit 打包 key**、**多视角一次前向 / 反向**、分组近似 heavy-first、half2、直接损失梯度、3×3 SSIM。
3. **「不预训练」的亚秒级逐场景训练**：RTX 5090 上 0.31–0.60 s / 场景，3DGS 的 **960–2900×**、LiteGS 的 **49–66×**；Quality 变体 1.07–2.41 s 且三数据集 PSNR / SSIM / LPIPS 最优（M360 PSNR 28.17 与 LiteGS Quality 两位小数并列）。
4. **可复算的分解与 profile**：Table 2（逐项加）与 Table 3（空转 / 流量 / 指令）把「为什么快」拆到可以逐项复算的程度 —— **GPU idle 2875 → 4 ms、流量 34.93 → 0.48 TB**。
5. **两个下游示范**：i3DGS 在线重建 230 → 24 ms / 关键帧、500 步反超离线精修；MoRGS-s 流式 4D 2755 → 24 ms / 帧，实时 30 FPS。

## Why It Works

- **为什么系统项比算法项大**：所有算子都便宜之后，`kernel launch + CPU 同步 + 分配 + 搬运` 成为固定成本；它们与计算量无关，只与**迭代次数 / kernel 个数 / 读回次数**有关。InstantGS 先去同步（CUDA graph 化）、再融合、再减迭代 —— 每一项都在乘这个固定成本。
- **为什么「探针晶格」不需要额外渲染**：候选子代只在分裂那一刻才知道位置，但**训练在分裂前就已经在做投影与梯度**；把统计量挂到「近似子代位置」的固定 $3\times3\times3$ 晶格上摊销，分裂时只需读已经算出的统计。误差代理选 **loss 梯度幅值相对晶格均值**，因为「整片都没拟合好」与「只有这个角还差」在局部梯度上可区分。
- **为什么剪枝分数长这样**：① 删高斯 = $o_i\to0$；② 收敛时一阶项消失 ⇒ $\tfrac12 H_io_i^2$；③ Fisher 近似把 $H_i$ 换成梯度平方期望；④ 优化器在 $\tilde o_i$ 空间记二阶矩 $v_i$，链式法则给出 $o_i^2/(o_i(1-o_i))^2=1/(1-o_i)^2$；⑤ $(1-o_i)^2$ 在分母 ⇒ **近乎透明的（$o_i\to0$）直接按 $v_i$ 排，近乎不透明的（$o_i\to1$）要多大的 $v_i$ 才会被删** —— 符合直觉：不透明高斯就算梯度小，删掉它代价可能很大；⑥ 与 [[LeCun 1990 — Optimal Brain Damage|OBD]] 的 $s_k=\tfrac12 h_{kk}u_k^2$ **同一个形状**，只是把「权重的对角 Hessian」换成「不透明度的对角 Fisher」，并把估计器换成**优化器白送的二阶矩**。
- **为什么多视角 batch 能省迭代**：per-view 的固定开销（launch、整理列表、缓冲区管理）被一个 batch 摊一次；batch 越大，单步越接近「纯计算」，于是「大步少走」比「小步多走」划算 —— 这是配方能改的前提，不是两件独立的事。
- **为什么「直接损失梯度」也值得写进论文**：省掉「算标量 loss → 存中间张量 → 反向」的两次访存与一次 kernel launch；当单步被压到 µs 级，这种「显然的小便宜」就是百分比级的收益。
- **为什么单平台结果仍可信**：Table 2 的每一项都给了**三种数据集**的绝对时间、PSNR、SSIM、LPIPS 与 FPS，Table 3 给了硬件计数器；读者可按自己的带宽 / 缓存猜跨平台差异（论文自己也把跨架构列为首要局限）。

## Limitations

1. **快速配置有质量折衷**：M360 / T&T 的 PSNR 低于 3DGS、SAD-GS、LiteGS（论文解释为迭代少、位置未完全收敛）；LPIPS 在 M360 / T&T 略升；要质量就得用 Quality 配置（2.41 / 1.91 / 1.07 s）。
2. **单 GPU 平台**：全部实验只在 **RTX 5090** 上；作者明说跨 GPU 架构的 kernel 配置与精度策略（MXINT8 / MXFP8、half2、CUDA graph）尚待评估 —— 这些技术都贴着 NVIDIA 的硬件 / CUDA 路线。
3. **测算口径**：训练时间**不含**结构张量图预计算（对 SAD-GS 与 InstantGS 都不含）；融合后它是 **0.004 s / 场景**（原 0.55 s），虽 <1% 但仍非零。
4. **数据集规模**：标准 3 基准 + 3DGS 的降采样协议（M360 室外 4× / 室内 2×）；未测全分辨率 / 大尺度 / 无界场景（[[2026-11-24-Nge — PennyGS Full Resolution 3DGS Training in Minutes on Consumer GPUs|PennyGS 2026]] 的全分辨率 4K–5K 情形不在此文范围）。
5. **密度控制是近似**：探针晶格只是近似子代位置；统计是「分裂前累积」，不是分裂时精确重算；剪枝是**单高斯对角二阶近似**（假设驻点、忽略交叉项） —— 对「一组高斯一起删」的联合效应（[[2026-11-25-Jeong — LMnOP Pruning 3DGS via Leave-Many-Out Importance|LMnOP 2026]] 的主题）没有建模。
6. **下游只在两类系统上验证**：i3DGS 只接入**系统优化**（不改算法），MoRGS-s 直接用 InstantGS 的优化；序列 / 数据集都小（M360 三段、N3DV），没有端到端产品级延迟 / 多机测试。
7. **复现门槛**：自定义 CUDA kernel + PyTorch，且依赖具体 GPU 的混合精度格式与图捕获；代码已放出但基线与全部超参需按 Table 6 / 补充材料对齐。

## Game Development Relevance

**当前不是运行时算法，而是「采集 / 资产建库」侧的训练系统；价值在于把重建从离线批次变成采集回路里的实时反馈。**

- **交互式扫描 / 道具入库**：0.31–0.60 s / 场景意味着**用户每拍两张就能看到重建结果**（哪些地方缺覆盖、哪里糊、下一张该去哪）—— 减少补拍与「拍完回家才发现漏了」。对游戏里常见的**实景 / 道具 / 演员服装扫描**，这改变的是采集循环，而不是最终画质上限（快速配置 PSNR 还略低于慢方法）。
- **在线重建与流式 4D**：i3DGS + InstantGS 每关键帧 24 ms；MoRGS-s + InstantGS 每帧 24 ms（< 33 ms）→ 手机拍 / 多视角视频流的**实时 4D 重建**在实验室条件下成立。对应到游戏：虚拟制片现场预览、动态替身 / 表情捕捉回放、VR 社交的实时体素化，都是这条线的潜在落点 —— **但论文没做引擎内集成，也没测真实拍摄的鲁棒性**。
- **给做性能的人一条可迁移的账**：**先量 idle / 同步 / 流量，再抠算子**。Table 3 的 2875 → 4 ms 是「训练慢」的另一种病因，和 PennyGS 的「三类分母」互补。可以用同一张表检查自己的训练 / 烘焙循环：每步有多少次 CPU↔GPU 同步？多少次内存分配？多少张「死图」？这些往往是与算法无关的固定支出。
- **成本形态**：单卡 RTX 5090、研究代码；Quality 配置仍在秒级；**仍要逐场景优化、仍要多视角输入** —— 不是「拍照即得模型」的零成本魔法。
- **和库内动态 GS / 实时采捕线的接点**：在线重建（i3DGS）、流式 4D（MoRGS）原本的瓶颈就是「每关键帧 / 每帧的优化时间」，这条线解决了这个瓶颈 —— 接下来才是跟踪稳定性、拓扑变化、压缩传输。

## Unreal Engine Relevance

**无直接映射：UE 不做 3DGS 逐场景训练，也没有 CUDA graph / 自定义光栅化 kernel 的入口。** 但有三层间接价值：

1. **采集 / 导入工具链**：若团队用第三方 GS 工具（或自研工具）做场景 / 道具 / 演员数字化，**0.60 s / 场景**改变了工具交互设计 —— 可以边拍边重建、边看缺洞；这是 Pipeline 侧的事，不是 UE 运行时。
2. **可迁移的工程原则**（与引擎无关）：预分配 + 复用缓冲、**去掉每帧 / 每步的 CPU–GPU 回读**、把固定序列录成「命令重放」（UE 的渲染命令列表 / RHI 有同构概念）、融合更新、批量一次提交、用 GPU 侧计数代替读回。**这些原则可以直接拿去审任何 GPU-driven 渲染 / 离线烘焙循环**；论文的具体手段（MXINT8 / MXFP8、half2、CUDA graph）则绑定 NVIDIA 路线，别硬搬。
3. **虚拟制片的现场预览**：若未来 UE 管线上接流式 4D / GS 插件，24 ms / 帧说明「采集时实时重建」在算力上不再是不可行；但接入引擎需要的是渲染器（GS 光栅化进 GBuffer / 后合成），本文不解决那一段（见 [[Gaussian Splatting]] 的“不能直接进 deferred 管线”）。

## Technology Evolution

```text
2023  ★ 3DGS（Kerbl et al.）        显式高斯 + 可微光栅化：渲染实时，训练几十分钟（M360 820 s）
  ↓
2024  Taming-3DGS                  只更新可见高斯（快、掉质量）
2025  Speedy-Splat / ShorterSplatting / 3DGS-LM / 3DGS2 / LM-RS / MCMC / AbsGS / Mini-Splatting
        · 算法：更少步 / 更少像素 / 更少 tile 对；优化器：二阶步但每步贵
  ↓
2026  Faster-GS · LiteGS · SAD-GS · FastGS · VkSplat · gsplat · AdamW-GS · ResGS · SuGaR
        · 系统：融合优化器 / Morton 聚类 / Vulkan / 局部更新
        · 本文基座 = 上述十余项的组合（M360 40.8 → 26.0 s）
  ↓
2026 ★ InstantGS（Kim & Won）      evidence-guided density control + GPU-native loop + 1000 步配方
        · M360 0.60 s / T&T 0.53 s / DB 0.31 s；vs 3DGS 960–2900×，vs LiteGS 49–66×
        · idle 2875→4 ms；L2 流量 34.93→0.48 TB；指令 15.41→0.55 T
  ↓
2026  i3DGS + InstantGS            在线重建 230 → 24 ms/关键帧；500 步 27.68 dB > 离线精修 27.36
2026  MoRGS-s + InstantGS          流式 4D 2755 → 24 ms/帧（<33 ms），渲染 633 → 8439 FPS
```

**没变的那一句**：**「训练时间 = 每个单位的工作量 × 单位数」** —— 2026 年上半年的加速都在减「单位数 / 单位工作量」（少高斯、少像素、少步数）；InstantGS 补上了被忽略的另一半：**每个单位之间的空隙（空转、同步、搬运）** 也可以和时间同量级。

## Relationships

### Based On

- **SAD-GS（Lyu et al., SIGGRAPH 2026，本库外）** —— 结构感知致密化（局部图像频率 → 分裂）；本文的基座、探针晶格判据与「$n_x\times n_y\times n_z$ 子代」设定都来自它。
- **LiteGS（Liao et al., ECCV 2026，本库外）** —— Morton 排序、heavy-first 瓦片、删从未可见高斯、16×8 瓦片、half 混合；本文的排序与负载均衡改造建立在它之上。
- **Faster-GS（Hahlbohm et al., CVPR 2026，本库外） / VkSplat（Chen et al., EG 2026 short，本库外）** —— 融合参数更新、量化深度打包 key 的直接来源。
- **Taming-3DGS（2024） / AdamW-GS（ICLR 2026） / Improved-GS（CVPR Findings 2026） / GDAGS（ICLR 2026） / ResGS（ICCV 2025） / SuGaR（CVPR 2024）**（均本库外，记名）—— 基座的各个零件。
- **[[InstantMimic — A High Performance System for Learning Physics-based Skills in Seconds|InstantMimic 2026]]** —— **方法论启发**（非算法沿用）：把「训练循环」整体做成 GPU-native；二者同属首尔大学 Jungdam Won 组。
- [[Gaussian Splatting]] —— 问题与基座所在的母概念；[[2026-11-24-Nge — PennyGS Full Resolution 3DGS Training in Minutes on Consumer GPUs|PennyGS 2026]] —— 训练成本线的开线节点（见下）。

### Extends

- [[Gaussian Splatting]] 的「训练成本线」：把成本表从「三类分母的工作量」扩到 **迭代数 ×（工作 + 开销 + 空转）** 四项；并给出「GPU idle / L2 流量 / 指令数」这条可量化的账。
- [[2026-11-24-Nge — PennyGS Full Resolution 3DGS Training in Minutes on Consumer GPUs|PennyGS 2026]] 的「每个删掉都要配补偿」：InstantGS 的两次删（探针选子代、二阶矩剪枝）**不需要补偿**，因为它们删的本来就是冗余；但删完质量的上限（LPIPS 略升）仍落在同一条判据里。
- [[InstantMimic — A High Performance System for Learning Physics-based Skills in Seconds|InstantMimic 2026]] 的 GPU-native 训练设计：从 RL 训练搬到 3DGS 训练。

### Related

- [[LeCun 1990 — Optimal Brain Damage|LeCun 1990（OBD）]] —— 剪枝分数的形状来源：$\Delta L\approx\tfrac12 H\,u^2$；本文把 $H$ 换成优化器的 $v_i$，对象换成不透明度。
- [[2026-11-25-Jeong — LMnOP Pruning 3DGS via Leave-Many-Out Importance|LMnOP 2026]] —— **单删 vs 联删**的对照：InstantGS 评的是「删掉这一个」的损失增量（对角近似）；LMnOP 评的是「删掉一组」的联合重要性（µ–σ 渲染的闭式方差）。两者在密度控制的剪枝端是互补假设，不是竞争。
- [[2026-09-22-Stochastic GS Denoising — Ultra-fast Neural Inference for Stochastic Gaussian Splatting Denoising|Stochastic GS Denoising]] / [[TileGS — Tile-Local Depth Binning for Gaussian Splatting Rasterization|TileGS]] —— 库内的渲染侧加速线；InstantGS 改的是**训练**循环（包括反向），渲染侧只用它的加速光栅化器提高 FPS；两线在「删排序 / 排序去噪」与「排序更快」上不同源。
- [[Gaussian Splatting]] / [[Radiance Fields]]
- [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP 2022]] —— **同题不同年代的「Instant」**：2022 把每个样本的算力换成 $2^d$ 次查表；2026 把每次迭代的固定开销换成一张 CUDA graph。

### Followed By

- **i3DGS + InstantGS**（§4.5）：在线重建，24 ms / 关键帧；500 步 27.68 dB。
- **MoRGS-s + InstantGS**（§4.6）：流式 4D，24 ms / 帧，8439 FPS 渲染。
- **可预期的下一步（论文自己的）**：自适应优化预算（把更多精修分给难视角 / 难区域）、跨 GPU 架构的 kernel / 精度策略 —— 目前尚无论文实现。

## Personal Knowledge State

`Normal`。

**Easy 入口**：3DGS 的训练循环、密度控制（split / clone / prune）、Adam、CUDA 基础、FPS / 延迟、F 度量；本库 [[Gaussian Splatting]] 已 Easy（2026-09-11）。

**Normal 的核心三条**：

1. **时间账是四项**：$T_{\text{train}}=N_{\text{iter}}\times(t_{\text{work}}+t_{\text{overhead}}+t_{\text{idle}})$ —— 算法改工作量和迭代数，系统改开销和空转。**优化单 kernel ≠ 端到端快**（Table 3：idle 2875 → 4 ms，L2 流量 34.93 → 0.48 TB，指令 15.41 → 0.55 T）。
2. **两个密度决策都复用已累积统计**：生长看 $3\times3\times3$ 探针晶格的 loss 梯度幅值（+ 父分裂判据）；剪枝用 Adam 二阶矩 $v_i$ 当对角 Fisher：$\Delta L_i\approx\tfrac12 v_i/(1-o_i)^2$ —— **零额外渲染**，高斯 −24–29%。
3. **配方是协同设计**：多视角 batch 摊薄 per-view 开销 ⇒ 才敢大 batch + 1000 步；否则「少迭代」会掉质量。快速配置 PSNR 在 M360 / T&T 仍略低于慢基线，Quality 配置才全面最优。

**Hard**：

- 为什么 $\Delta L_i\approx\tfrac12 v_i/(1-o_i)^2$ 里是 $(1-o_i)^2$ 而不是 $o_i(1-o_i)$（要自己走一遍链式法则与 $o_i^2$ 的约分）；
- 为什么剪枝用 Fisher 的「梯度平方均值」而不是完整 Hessian；驻点假设失效时（如早停）误差多大；
- CUDA graph 在高斯数变化时「只改网格维度与 kernel 参数、不重建图」的工程细节；
- 探针晶格为什么是 $3\times3\times3$ 而不是 $n_x\times n_y\times n_z$ 的精确子代位置（固定布局 vs 内存 / 索引开销的取舍）。

## Learning Value

- **对做 GS 工程的人**：一张可以直接对照的成本表 —— 如果自己的训练还慢，先看是「迭代数 / 工作量 / 开销 / 空转」哪一项；Table 2 / 3 给了每一项的可期望收益。
- **对做系统的人**：一个「算法 + 系统协同设计」的完整样本 —— 论文最值钱的可能不是公式，而是 **Table 3 这种把 GPU idle 单列出来的习惯**；以及「所有决定都从已经算过的东西里拿」（探针统计、Adam 二阶矩、直接 loss 梯度）这条设计哲学。
- **对做评测的人**：Quality 配置 M360 PSNR 28.17 与 LiteGS Quality 28.17 的两位小数并列；快配置和 Quality 配置是两条不同的曲线 —— 读「最快」时要先问「哪一档、和谁比、PSNR 让了多少」。

## Visualization

![[Research/Files/Pictures/Kim 2026 — 图2 单次训练迭代时间线 SAD-GS与InstantGS对照.png]]
**读图**：同一条 bonsai 双视角 batch 的一次训练迭代。上条 SAD-GS **14.3 ms**、下条 InstantGS **0.55 ms**（26×）；SAD-GS 对每个视角各跑一遍前向 / 反向，InstantGS 对整个 batch 只跑一遍。颜色 = 训练阶段（投影 / 排序 / 光栅化 / loss / 各反向 / 优化器），**灰色空隙 = GPU 空转**；下半放大图（0.0–0.55 ms）里可以看到 **projection backward 与 optimizer step 被合并到同一段（斜纹）**、各阶段被压到几十 µs 量级。（Fig. 2，Kim & Won 2026）

![[Research/Files/Pictures/Kim 2026 — 图3 探针点致密化示意.png]]
**读图**：左 = 一个高斯（灰椭圆）内放固定的 **$3\times3\times3$ 探针晶格**（蓝点 = satisfied，空心 = not satisfied）；右 = 分裂时（这里 $n_x=3,n_y=2,n_z=2$）**只创建蓝点（satisfied）对应的子代**，未满足的跳过（虚线）。探针统计在训练中累积、分裂时只读 —— 所以不需要额外渲染。（Fig. 3，Kim & Won 2026）

![[Research/Files/Pictures/Kim 2026 — 图4 Mip-NeRF360等场景定性对比.png]]
**读图**：四行场景 × 五列（3DGS / SAD-GS / LiteGS / InstantGS / Ground truth）；每格左下是**训练时间与 SSIM**：flowers 682 s 0.605 → **0.70 s 0.631**；bicycle 1002 s 0.766 → **0.61 s 0.770**；train 471 s 0.820 → **0.51 s 0.825**；drjohnson 1013 s 0.905 → **0.34 s 0.906**。红框放大：InstantGS 保留草地纹理、山坡树木、桌布与椅背细节；3DGS / LiteGS 在同样细节上更糊。注意 flowers 一格 SAD-GS 的 SSIM 0.624 **低于** InstantGS 的 0.631（尽管 SAD-GS 的 PSNR 更高）—— 单格是抽样，平均指标以表 1 为准。（Fig. 4，Kim & Won 2026）

![[Research/Files/Pictures/Kim 2026 — 图5 在线重建 bonsai场景对照.png]]
**读图**：i3DGS（30 步，230 ms/关键帧）vs **Ours = i3DGS + InstantGS（500 步，202 ms/关键帧）** vs Ground truth：前者墙面有块状 patchy 伪影、花枝与桌布细节更糊；后者在同一延迟量级下**更接近真值**（PSNR 27.68 vs 26.74；并且比离线精修 20 epoch 的 27.36 更好）。（Fig. 5，Kim & Won 2026）

![[Research/Files/Pictures/Kim 2026 — 图6 剪枝评分对照.png]]
**读图**：M360 场景平均（300 步）—— 左：训练 loss 曲线（含局部放大）；右表：不剪枝 0.70 s / 27.36 / 1.90M；不透明度剪枝 0.60 s / 27.19 / 1.54M；Speedy-Splat 0.67 s / 27.33 / 1.50M；**Ours 0.60 s / 27.32 / 1.48M** —— 同时间下比不透明度剪枝高 0.13 dB，且高斯数最少；相对 Speedy-Splat 少 0.07 s、多 0.01M 高斯（表中数值按原文照录）。（Fig. 6，Kim & Won 2026）

（未嵌 Fig. 7：Mip-NeRF360 / Tanks&Temples / Deep Blending 的补充定性图，正文已转述。）

## Notes

- **入库日期 2026-12-22（周二）**；今日批次 `Mon, 21 Dec 2026 (showing 8 of 8 entries)` 的最后一篇（arXiv:2612.29510v1 [cs.CV]，17 Dec 2026，14 页 7 图 13 表；RTX 5090；作者 Jongyoon Kim、Jungdam Won，首尔大学）。项目页 `https://jonggul2.github.io/instantgs/`（12 场景全部 < 1 s 的时间条）；代码 `https://github.com/jonggul2/InstantGS`；PDF 17.8 MB 已入 `Research/Files/PDF/Kim 2026 - InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training.pdf`。
- **LLM Usage Statement（原文 §5 后）**：作者使用 Claude Code 与 Codex 做写作辅助、文献检索、编码与实验；作者称主导并核验全部输出、对论文内容负全责。—— 读的时候留意：Table 1 的基线复现与实现细节可能有 LLM 参与，但所有数字有开源代码可复算。
- **为什么选这篇**：① 它是 [[Gaussian Splatting]]「训练成本线」（2026-11-24 开线，当时未解决）的下一个节点 —— 从「PennyGS 的分钟级全分辨率」走到「0.60 s 亚秒」；② 它和今日经典 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP 2022]] 是跨越四年的同题样本：**两个「Instant」都靠『换执行模型 / 换参数分布』买时间**；③ 它直接引用了库内已有的 [[InstantMimic — A High Performance System for Learning Physics-based Skills in Seconds|InstantMimic]]（Jungdam Won 组），方法论同源。
- **Table 1 的两处口径**：①「960–2900× vs 3DGS」按三数据集的 3DGS 时间 ÷ InstantGS 时间 = 1367× / 958× / 2855× 得到；「49–66× vs LiteGS」= 29.5/0.60=49.2×、35.0/0.53=66.0×、20.3/0.31=65.5×；② **InstantGS (Quality) 的 M360 PSNR 28.17 与 LiteGS (Quality) 28.17 两位小数并列**（论文正文说「best」——可能按未舍入值）；M360 上快速配置的 PSNR 27.32 确实低于 3DGS 27.55 与 LiteGS 27.57（SSIM 0.822 最高）。**不要把「最快」与「全指标最佳」混着说。**
- **「训练时间」的口径**：对所有方法统一「不含结构张量图预计算」；InstantGS 的融合实现把这一步从 0.55 s 压到 **0.004 s / 场景** —— 所以被排除的成本很小，但如果你在复现时忘了它，会多出半秒。
- **表 2 的数字关系**：base pipeline 那一行说「减少 20–36%」：40.8→26.0（−36%）、69.8→55.9（−20%）、31.4→23.1（−26%）；密度控制「高斯 −24–29%、时间 −9–18%」：高斯 2.5→1.8M（−28%）、2.0→1.5M（−25%）、1.5→1.1M（−27%）；时间 26.0→22.1（−15%）、55.9→45.6（−18%）、23.1→21.0（−9%）。
- **术语**：evidence-guided density control（证据引导的密度控制）、probe points（探针点）、selective child creation（选择性生子）、optimizer-guided pruning（优化器引导剪枝）、second moment $v_i$（Adam 二阶矩）、MXINT8 / MXFP8（微缩放格式，论文引 Rouhani et al. 2023）、CUDA graphs、half2、packed 64-bit key、D-SSIM、the recipe。
- **未建页的邻居（记名）**：SAD-GS、LiteGS、Faster-GS、VkSplat、gsplat、DashGaussian、Speedy-Splat、ShorterSplatting、FastGS、Taming-3DGS、AdamW-GS、Improved-GS、GDAGS、ResGS、SuGaR、EDGS、3DGS-LM、LM-RS、3DGS2、i3DGS、MoRGS、ARC、PUP 3D-GS、Mini-Splatting、GaussianSpa、SkipGS、Turbo-GS、pixelSplat、MVSplat、AnySplat、ReSplat、TokenGS。
- **图片**：嵌 Fig. 1 / 2 / 3 / 4 / 5 / 6（6 张，原 PDF 矢量渲染 zoom 4.0；Fig. 5 / 6 首轮裁剪带原文图注，已重裁为纯图）；未嵌 Fig. 7（补充定性）。名字按「作者 年份 — 图N 中文描述」。
- **本页是第 295 篇论文笔记**（2026-12-22 前沿；前一天 12-21 的 Kazhdan 2013 之后）。
