---
type: technology
title: "Real-Time Global Illumination"
user_level: Normal
tags: [rendering, gi]
---

# Real-Time Global Illumination

## Overview

在交互帧率内求解间接光照。游戏工业的两大成熟路线 + 一条正在逼近的新路线。

## Architecture

**路线 A — 烘焙 + 动态近似（主流）**
```
静态：Lightmap / Irradiance Volume（烘焙）
动态：SSGI / DFAO / 屏幕空间探针
混合：Lumen（SDF + 表面缓存 + 屏幕空间 + 世界空间）
```

**路线 B — 实时路径追踪 + 去噪**
```
少量 spp 路径追踪 → 时空降噪器 → 输出
```

**路线 C — 神经 GI（正在逼近）**
```
G-buffer + 辅助 buffer → 神经网络 → 间接光分量
代表：Neural Radiance Caching（已产品化）、[[Lightweight Attention-based Indirect Illumination (AMD)]]
        ★ 镜面支线（2026）：NRC-Spec —— 反射方向参数化 + roughness 预滤波 + split-sum 重建
```

## Performance

| 方案 | 典型开销 | 状态 |
|---|---|---|
| Lumen | 数 ms（取决于设置） | Production Ready |
| RTGI + 降噪 | 依赖 RT 硬件 | Production Ready（高端 PC） |
| Neural Radiance Caching | ~2.6ms @1080p | Production Ready（RTX Remix） |
| AMD Attention GI | 45.56ms @512×512（未优化 FP32） | Research，**差两个数量级** |

## Memory

- Lumen 表面缓存：显著显存占用
- NRC：网络权重 + 世界空间网格
- 烘焙：磁盘 + 内存，但运行时最省

## Hardware

- 路线 A：全平台
- 路线 B：需要硬件 RT
- 路线 C（NRC）：需要 Tensor Core

## Production Challenges

1. 动态场景的一致性（物件移动后 GI 是否正确跟上）
2. 漏光与漏阴影
3. **与 VFX 的交互**：特效是否参与 GI？通常不参与（太贵），但这会造成特效与场景光照脱节
4. 移动端基本只烘焙（**2026-09-16 需修正**：见下）

## 移动端动态光照的第一个参考点（2026-09-16）

Arm × Sumo Digital 的《Neural Dawn》（UE 5.6.1）是**全球首款在移动端启用 MegaLights 的游戏**，把"移动端只能烘焙"这个长期前提撕开一个口子。

但要按**预算置换**而不是"性能提升"来理解：

- 它不是手机算力够了，而是**用神经超分（NSS 最多 -50% GPU workload / NFRU 最多 2× 帧率）省下的功耗去换动态灯光 + 光追**；
- **代价**：独占新一代 Arm Mali GPU + 深度管线定制。Arm 官方明确说 NSSD + MegaLights 的组合**在 UE 里不是 plug-and-play**；
- 结论：移动端动态光照**可用但非普适**。对分档预算的意义是"低端档也许可以用特性置换换取特性"，而不是"全面放开动态灯"。

关联：[[Arm Neural Graphics]]（NSS/NFRU/NSSD 与 Neural Dawn 完整档案）

## 🔴 补：动态光照的成本的地基与一条覆盖范围硬约束（2026-09-21）

### 地基：每盏动态灯的代价在 1978 年就被写下来了

[[Williams — Casting Curved Shadows on Curved Surfaces (1978)]] 给出了今天所有"动态灯光预算"的成本法则：

> *"The cost of determining the shadows associated with **each light source** is **roughly twice the cost of rendering the scene without shadows**, plus a fixed transformation overhead which depends on the image resolution."*

**含义（对 GI 与灯光预算的分工很关键）**：

- **动态灯光的成本单位是"一遍完整场景渲染"**（光源视角无需着色，故为"约"2×）→ 这就是为什么动态灯光上限只能是 0–3；
- **降阴影分辨率解决不了灯数问题** —— 分辨率相关项只占图像空间那部分，省不掉那 1× 场景渲染；
- **这也正是 MegaLights 存在的理由**：把"每盏灯一遍"改成"大量灯共享结构化采样"。
  → **复审 MegaLights 时该问的不是"快不快"，而是"它的成本函数现在关于哪个变量线性"。** 因为 1978 的成本结构没有消失，只是换了变量名。
- **六条 1978 年列出的限制至今全部活着**（视锥内才能投影 → CSM；全向光需分扇区 → cube map；内存乘数；量化与走样；横向分辨率平方级；大透视加剧量化）—— **CSM / PCF / VSM / MegaLights 都在绕开其中之一**。详见 [[Shadow Mapping]]

### 🔴 硬约束（二手，待官方核实）：MegaLights 不覆盖半透明与特效

多个二手来源（含百科条目）记 UE 5.8 MegaLights 的限制为：**不支持半透明物体、流体、云、发丝；不支持前向渲染**。

> **⚠️ 来源分级**：全部为二手。方向与社区已知限制一致，**具体数字（"约 70 盏灯以上才显著收益""RTX 4080 上提升可达 50%"）未经官方文档核对**。
>
> **【对本技术笔记的直接影响】**：**本页 Production Challenges 第 3 条（"特效是否参与 GI？通常不参与"）现在多了一条同源的解释** —— 不只是"太贵"，而是 **MegaLights 这条新的动态光照路径在结构上不覆盖半透明物体**。
> **结论：MegaLights 让动态灯光变便宜，但推不到 VFX 侧。** 特效打光仍归 1978 那条账管（每盏灯 +1× 场景，或至少 +1 遍受光物体）。**这对 [[Real-Time VFX Performance Budgeting]] 的动态灯光维度是一条独立的、必须单列的约束。**

关联：[[Shadow Mapping]]（成本模型与六条限制的完整展开）· [[预算五维_1978-1983_源头图解]]

## 🔴 补：缓存族双源入库（2026-10-03）——"固定样本预算"的 1997/2005 原型

[[Keller — Instant Radiosity (1997)]]（VPL 起源）+ [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]]（pixel light + 每像素 ~400 固定样本）入库——这是本页上文"每盏动态灯的代价在 1978 年就被写下来了"的续章：

| 代 | 成本单位 | 代表 |
|---|---|---|
| 1978 | 每盏灯 ≈ +1× 场景渲染 | 阴影贴图工艺（[[Williams — Casting Curved Shadows on Curved Surfaces (1978)]]） |
| 1997 | 每盏 VPL 一遍渲染（∝ 灯光集大小） | Instant Radiosity（quasi-random walk 造灯） |
| 2005 | **每像素固定样本数**（∝ 像素 × 常数，与灯数脱钩） | RSM（重要性采样 + 屏幕空间插值） |
| 2026 | 每像素固定光照采样预算 | MegaLights（随机采样数千光源 + 时域滤波） |

**读法**：MegaLights"数千（DF）/ ≤100（NVIDIA）"两口径之争的答案在这张表里——这条路线的问题从来不是"灯多不多"，而是"**每像素花多少**"（详见 [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]] 与 [[间接光缓存族_RSM 2005 与 Instant Radiosity 1997 双源图解|双源图解]]）。

## 🔴 补：缓存族第三源 —— 接收侧缓存与"第二种预算语言"（2026-10-04）

[[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]]（辐照度缓存）入库——在"每像素花多少"之外，1988 给出了**另一种预算语言**：

| 语言 | 问题 | 代表 |
|---|---|---|
| 样本预算 | "每一步花多少力气？" | 1978 每灯 +1× 场景 → 1997 每盏 VPL 一遍 → 2005 每像素 ~400 样本 → 2026 每像素采样预算 |
| **误差预算** | **"答案要多准才算够？"** | **1988 辐照度缓存：估计误差 < a 才允许复用缓存值，否则触发新计算——开销跟着"答案变化率"自适应**（平坦处点疏、陡峭处点密；值可写文件跨渲染复用） |

**读法（对实时工程的三条接口）**：
- Lumen 的 Final Gather / 辐照度探针、UE4 早期的 ILC、DDGI——都是"**接收侧缓存**"的工程后裔（"探针密度为什么要自适应"的答案在这条链上）；
- **NRC（2021）就是它的神经版**：缓存对象（辐照度）未变，"缓存介质"从解析插值升级为网络——本页路线 C 的谱系自此可读到 1988；
  - **★ 2026-10-09 支线更新**：[[2026-10-08-Neural Caching of Prefiltered Radiance for Specular Lighting]]（NRC-Spec）——**缓存对象第一次被换掉**：从"视图无关的辐照度"换成"反射方向参数化、roughness 预滤波的辐射度"——**Ward 1988 能成立的前提（答案视图无关）在镜面侧被正面打破**；
- 对档位设计的启示：**"质量定死、开销自适应"**与"开销定死、质量浮动"是两条独立的档位轴——你的五维预算目前全是后者（数量上限），前者的接口是"误差容限 / 目标质量"（与 DLSS"目标帧时间"、ControlGS"功耗预算"同族）。

关联：[[接收侧缓存_Ward 1988 辐照度缓存图解]]（第三源图解）

## 🔴 补：E-Day 深测数据到账（2026-10-09）——MegaLights 首个实装样本

**动态灯光复审的关键外部数据陆续到账**（Tom's Hardware 25-CPU / 43-GPU 测试、TechPowerUp 35-GPU + 掌机、DSOGaming、DF 技术细节综述）：

| 观测 | 数据 | 含义 |
|---|---|---|
| **MegaLights 首个上市游戏** | Gears of War: E-Day（10-6 发售；The Coalition × NVIDIA PC 合作） | "实验 → 3A 实装"完成；上文"2026 每像素采样预算"行有了真实样本 |
| **RTX Mega Geometry 成本** | 约 **10%**；**锁定 12GB+ 显存** | "光追 Nanite"的实测价码；显存硬门槛产品化又一例 |
| **光追变为强制项** | 游戏**必须有硬件光追 GPU 才能运行**（GTX 10/16、RX 5000- 及更早无路可走） | "最低档"的硬件底线被抬高——**档位矩阵多了一条"不可降"的轴** |
| **4K 原生** | 需 5090 级；4090 原生 4K 达不到 60 | 与 DLSS/FSR 捆绑成为事实必需 |
| **CPU 侧** | 罕见 CPU-heavy UE5 游戏：80–90% 利用率、随核数扩展（9800X3D 比 7600X 快 42%） | "引擎升级 ≠ 只考 GPU"——帧预算的 CPU 半边值得单独记账 |
| **Advanced Shader Delivery** | 云侧预编译着色器随游戏分发；启动 15–20 s 验证、首启无编译卡顿 | 着色器编译卡顿的"平台级"解法（与 [[Temporal Stability and Artistic Intent\|时域稳定性]] 相关） |

> **对"动态灯光维度复审"的含义**：MegaLights 从 Experimental→Beta→Production 的路径已走到"有上市样本"——**复审材料 100% 到位**（含成本函数口径："随机采样 + 固定每像素射线数"——即"每像素预算"，不是"每灯成本"）。对 VFX 侧的边界提醒：**MegaLights 不覆盖半透明/特效（仍为二手，未变）**——1978 的成本法则在特效侧照旧。
> 〔口径留痕：DSOGaming 记引擎为 UE 5.6.1，与"MegaLights 进 UE 5.7"的官方口径并列存疑（疑为定制分支或媒体报道误差）；RTX Mega Geometry 的"10%"为 Tom's Hardware 汇总口径。〕

关联：[[2026-10-06]]（E-Day 发售）/ [[Shadow Mapping]]（1978 成本法则）

## 🔴 补：读者专题报告与"采样/重建"双端经典（2026-10-14）

读者（另一设备，10-13 提交）产出**专题报告《现代实时光照的共同设计框架：MegaLights、Lumen、ReSTIR 与 RTXDI》**（[[Modern Real-Time Lighting Framework]]，含版本证据表与固定代码提交）——把本页"路线 B"（实时路径追踪 + 去噪）的机制层组织成**四阶段阅读框架**：

```text
采样 → 时空复用 → 重建／去噪 → 更新／失效
```

本页此前的"路线 B"只有一句话（"少量 spp 路径追踪 → 时空降噪器 → 输出"）；**今日两端各补一篇经典锚点**：

| 阶段 | 经典锚点 | 一句话 |
|---|---|---|
| **采样** | [[Talbot — Importance Resampling for Global Illumination (2005)]]（★ 10-14 入库） | RIS：从易抽的 p 抽候选、按权重重采样向 g、校正因子保无偏——**ReSTIR 的理论前置**（报告自己指认的缺口） |
| **重建／去噪** | [[Schied — Spatiotemporal Variance-Guided Filtering (2017)]]（★ 10-14 入库） | SVGF：1 spp + 时域累积 + **方差引导的 à-trous 滤波**——实时重建的行业基座 |

> **口径**（与报告一致）：算法（RIS/ReSTIR）、引擎系统（MegaLights/Lumen）、SDK（RTXDI）不是同一层级——本页只做"机制层"的谱系对接，不越级声称源码级实现对应。**缓存族（1988/1997/2005/2019）之外，本页的光照谱系自此多了"采样族与重建族"两支理论根系。**

关联：[[Resampled Importance Sampling]] · [[Reservoir Sampling]]（新概念）· [[Modern Real-Time Lighting Framework]]（读者报告）

## Game Engine Integration

- UE：Lumen / SSGI / Lightmass
- [[Lightmass in the Rendering Knowledge Map|Lightmass 与预计算光照专题]]：从渲染方程与 BRDF 输入，接到烘焙、Lightmap 及结果失效；与上面的运行时光照框架对照阅读。CPU/GPU 具体实现及官方／社区版本需分开核实。
- 外接：NVIDIA RTX GI、RTX Remix（NRC）

## Unreal Engine Possibilities

- **MegaLights 已在 UE 5.8 转 Production-Ready（2026-09，State of Unreal 2026 官方确认）**——路径 Experimental(5.5)→Beta(5.7)→Production(5.8)；官方定位本世代主机 60fps + 大量带阴影动态光。⚠️ 已触发 SABC 动态灯光维度复审条件（见 [[2026-09-14]]）；Gears E-Day（10-6）为首个 3A 实战样本——**深测数据已到账（2026-10-09，见上文 §E-Day 深测数据到账）**
- **Lumen Lite（UE 5.8 新增）**：2× Lumen 速度，Switch 2 60fps / 低端 PC——低端画质档 GI 新选项，与 Android 三档的策略同源
- NRC 若通过 RTX Remix 路径进入，会改变老项目重制的 GI 策略
- 长线观察：[[2026-09-14-Gaussian Light Transport]] 类"显式基函数烘焙"若成熟，可能抬高静态场景 GI 质量上限（含移动端）

## Related Concepts

- [[Neural Global Illumination]]
- [[Global Illumination]]
- [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]]（缓存族 RSM 侧源头；2026-10-03 入库）
- [[Keller — Instant Radiosity (1997)]]（缓存族 VPL 侧源头；2026-10-03 入库）
- [[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]]（缓存族接收侧源头 / 误差预算语言；2026-10-04 入库）

## Related Papers

- [[Williams — Casting Curved Shadows on Curved Surfaces (1978)]] —— **"动态灯光"成本法则的地基**（每盏灯 ≈ +1× 场景渲染）
- [[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)]] —— **Radiosity 源头 / 烘焙路线 A 的法理起点**（"视角无关⇒可预计算"；"改 X 重算什么"三档失效价目表；2026-10-20 入库）
- [[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]] —— **"误差预算"的原始文献**（辐照度缓存：a 容限决定点密度；NRC 祖先）
- [[2026-10-08-Neural Caching of Prefiltered Radiance for Specular Lighting]] —— **NRC 镜面支线首节点**（缓存对象换为反射方向参数化 + roughness 预滤波；split-sum 重建；2026-10-09 入库）
- [[Ramamoorthi-Hanrahan — An Efficient Representation for Irradiance Environment Maps (2001)]]（烘焙路线 A 的数学根源：SH9 探针）
- [[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)]] —— **"烘算子 vs 烘答案"的分水岭**（PRT：换灯一次点积、几何锁死；探针族 = 它的退化版——只留辐照度、丢掉可见性 transfer；2026-10-21 入库）
- [[Lightweight Attention-based Indirect Illumination (AMD)]]
- [[LightOpt — Lights Optimization for Real-Time Rendering]]
- [[DLSS 5 — Generative Neural Rendering]]

## Personal Knowledge

Current Level: **Normal**

## Learning Gap

1. Lumen 的内部结构（SDF trace、表面缓存、屏幕空间回退）
2. 为什么特效通常不参与 GI，以及这带来的观感问题
3. NRC 的"预测辐射度比路径追踪更干净"这个反直觉事实的原理

## Next Step

结合 [[LightOpt — Lights Optimization for Real-Time Rendering]]：先厘清"直接光/动态光预算"与"GI 预算"是**两个独立的预算池**，你的 SABC 模板目前只覆盖了前者。
