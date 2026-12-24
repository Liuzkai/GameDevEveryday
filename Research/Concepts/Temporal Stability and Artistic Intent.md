---
type: concept
title: "Temporal Stability and Artistic Intent"
user_level: Normal
tags: [neural, quality]
aliases: [Temporal Stability, Artistic Intent Preservation, 时域稳定性, 艺术意图保留]
---

# Temporal Stability and Artistic Intent

> 这是**同一枚硬币的两面**：神经渲染进入生产所必须同时解决的两个非技术性硬门槛。

## Artistic Intent Preservation

**问题**：生成/重建模型是在大量数据上训练的，天然把结果往"数据的平均"拉。这会让画面偏离美术的既定风格。

**行业反应**：2026 年这个问题被正式写进研究议程与产品参数。DLSS 5 提供了 `Structure Intensity` / `Tone Intensity` 与语义 mask 作为显式控制；SIGGRAPH 2026 的神经渲染论文普遍把它列为三大挑战之一。

**关键判别**：当产业界把用户的批评写进产品架构，说明这个方向不是炒作，而是在解决真实问题。

## Temporal Stability

**问题**：抖动（flicker）、沸腾（boiling）、拖影（ghosting）——时域不一致。静态对比图看不出来，一动就废。

**为什么难**：模型对相邻帧的微小输入变化可能产生非连续的输出变化。

**工程惯例**：用引擎 motion vector 做 reprojection、carried temporal state、一帧进一帧出的因果设计、训练时加时域一致性损失。DLSS 5 明确宣称其推理是 causal 与 deterministic 的，并为帧间稳定做了专门训练。

**光照域的系统性答案（★ 2026-10-14 补）**：时域稳定问题在"光照重建"域的工程化起点是 [[Schied — Spatiotemporal Variance-Guided Filtering (2017)]]——**时域累积 + 方差引导的空间滤波**：历史一致性（depth/法线/ID）决定"敢不敢复用"，方差决定"哪里多滤、哪里保留"。概念要点：**"可信度"是每像素估计出来的量**（方差/历史长度/置信度都是其形态），而不是全局参数。

**采样域的系统性答案（★ 2026-12-24 补）**：时域不稳的**输入侧**是 [[Blue Noise]] 的时间版——[[Wolfe 2022 — Spatiotemporal Blue Noise Masks|STBN 2022]] 用同一套能量函数把蓝噪声从 2D 推到时空（$64^3$ 掩码，初始密度 10%、$\sigma=1.9$），让"这一帧的误差"和"下一帧的误差"也不成团。四个可直接搬进验收的结论：

- **TAA 是低通滤波器，它救不了低频残差**：块状 / 团状误差会被历史累积成"稳态脏斑"，而不是被平均掉——这正是 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]] 里固定组 STBN 复用（M1）降噪后 MSE 反升到不复用的 8.96× 的原因；
- **多采样摊薄不能替代输入设计**：Jin 2026 的 Sibenik 300 帧（Table 3）显示，TAA 开启时联合优化（M4）MSE 0.75 vs M1 1.19（×10⁻³）、FLIP 2.83 vs 3.71（×10⁻²）；**不开 TAA 时 M4 的 MSE（9.83）反而略高于 M1（8.02）**，靠 FLIP（4.45 vs 5.59）才赢——时域累积放大了"误差形状"的价值；
- **运动像素只保空间蓝、不保时间蓝**：TAA 的历史在运动时无法沿用，STBN 的时间维优势在屏幕运动处失效（Wolfe 2022 §5 的局限）；
- **环形渐进（progressive ring）是给"历史被重启"准备的**：误差随帧号绕环推进而不是无限累积，重启时不会出现灰度噪声（GR）那种尖峰；STBN 1/3 的环形版本从第 11 帧起与从 0 帧收敛重合。

## Why This Matters for VFX

对做特效的人而言，这两条是**判断一个神经方法能否进管线的先行指标**：

- 不稳定的神经增强 + 高频运动的粒子 = 最坏情况
- 粒子本身就是时域高频内容 → VFX 是神经渲染最容易翻车的场景

## Related Concepts

- [[Neural Rendering]]
- [[Generative Rendering]]
- [[Real-Time VFX Performance Budgeting]]
- [[Blue Noise]]（2026-12-24 建页）—— 时域稳定的**输入侧**：时间维也蓝的采样掩码（STBN）、环形渐进、运动像素只保空间蓝
- [[Anti-Aliasing]] —— 误差形状（频谱）比误差大小更重要；时间维的抖动是抗锯齿的第四根轴

## Important Papers

- [[DLSS 5 — Generative Neural Rendering]]
- [[Schied — Spatiotemporal Variance-Guided Filtering (2017)]] —— **重建分支的奠基之作**（★ 2026-10-14 入库：1 spp 实时重建；时域累积 + 方差引导 à-trous；降级路径 = 历史不足退回空间估计）
- [[Wolfe 2022 — Spatiotemporal Blue Noise Masks|Wolfe et al. 2022（STBN）]] ★ **2026-12-24 入库（经典）**—— 时域稳定在**采样侧**的奠基：能量函数只作用在"同帧"与"同像素跨帧"，得到时空都蓝的 $64^3$ 掩码；环形渐进适配 TAA 历史重启；体渲染 EMA 64 帧 RMSE 0.25→0.16、1-SSIM 0.21→0.12、FLIP 0.10→0.07
- [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin et al. 2026]] ★ **2026-12-24 入库（前沿）**—— 把时域稳定性接到"复用"上：TAA 是低通，救不了低频块状残差；Sibenik 300 帧 TAA on：MSE 0.75 vs 1.19、FLIP 2.83 vs 3.71（联合优化 vs 固定组 STBN 复用）

## Personal Knowledge

Current Level: **Normal**

## Next Step

把这两条加进你的 VFX 验收清单：任何引入神经方法的特效，必须单独做"快速镜头运动 + 粒子高频闪烁"的时域稳定性检查。
