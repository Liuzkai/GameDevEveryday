---
type: concept
title: "Anti-Aliasing"
user_level: Normal
aliases: ["Anti-Aliasing", "抗锯齿", "AA", "antialiasing", "aliasing", "走样"]
prerequisites: ["[[Texture Filtering]]", "[[Overdraw]]", "[[GPU Architecture]]"]
first_introduced: "采样理论 1940s–60s（Nyquist / Shannon）；图形学侧 1977 Crow、1978 Catmull"
tags: [rendering, anti-aliasing, sampling, signal-processing]
---

# Anti-Aliasing

## Definition

**抗锯齿 = 在把连续图像压成离散像素时，控制"采样率不足"造成的伪影。**

但这句话是结果，不是定义。更有用的定义是**操作性的**：

> **抗锯齿 = 决定"一个像素值等于什么"。**
> 等于某个点的采样？等于某块面积的积分？等于某个被预滤波过的原语在该点的取值？
> **三种答案，三种代价形状，三种失效方式。**

第三种说法把问题从"怎么磨平锯齿"变成了"像素是一个点还是一个域"——这才是这条线上真正的分水岭。

## Core Principle

### ① 为什么必然违反采样定理

Nyquist 要求 $f_s>2f_{\max}$。几何边缘的频谱**没有上界**（一个理想的阶跃在频域是 $1/f$ 的长尾），所以"边缘"这个对象在任何分辨率下都违反采样定理。Catmull 1978 的原话是：**点采样一个未滤波的物体，在任何分辨率下都不正确**——因为分辨率提高时，场景的高频内容（更细的栏杆、更密的纹理）同步提高，比值不变。

**所以抗锯齿不是"等硬件变快"，是必须换方法。**

### ② 三条路，三种代价形状

| 路线 | 做什么 | 代表 | 代价 $\propto$ | 失效方式 |
|---|---|---|---|---|
| **多采样** | 用 $N$ 个样本逼近积分 | SSAA / MSAA / 随机采样 | $N\times$ 像素数 | $N$ 不够时结构性走样；TAA 引入鬼影 |
| **预滤波** | 改被积函数，让信号本身带限 | mipmap / Mip-NeRF / Mip-Splatting | 表示变复杂、存储 $\times$ | 过度滤波 ⇒ 细节变软；原语变大 ⇒ 漏光 |
| **解析积分** | 把积分算出来 | Catmull 1978 / Duff 1989 / [[2026-11-19-Zoomers — ATS Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals\|ATS 2026]] | 每像素被积函数数，**与分辨率无关** | 被积函数必须"可积"；原语内部一旦有分布就失效 |

**这张表最重要的一列是第三列**：多采样的成本随像素数增长（4K 是 1080p 的 4 倍像素），解析积分的成本**不随像素数增长**（每像素固定几次浮点）。所以低分辨率档位下两者的性价比会反转——ATS 在 1/8 分辨率上只落后点采样 2.5×，却在同一预算下领先 6~9 dB。

### ③ 一条 1978 年的判据，今天仍然好用

Catmull 把三种方案分成两类：

- **点采样 → 面积采样：定性差别。** 判据是"平移不变性"：把一根细线平移，点采样的强度和会跳变（一张全白、下一张全黑），面积采样的强度和恒定。
- **面积采样 → 更好的滤波器：定量差别。** 两者都积分，差别随分辨率提高而收敛。

**用法**：拿到任何新 AA 方案（TAA、DLSS、后处理锐化、各种 reconstruction filter），先问**它有没有破坏"平移下的强度和不变"**。破坏了的，再多分辨率也救不回来；没破坏的，剩下的只是"差多少"，可以慢慢优化。

### ④ 误差的形状，比误差的大小更重要

同一个 RMSE，**结构化伪影**（摩尔纹、爬行、闪烁）与**白噪声**的观感差一个量级。这解释了两件反直觉的事：

- **随机采样（Dippé & Wold 1985）**用"更差的"点估计换来了更好的观感，因为它把误差从窄带搬到宽带；
- **ATS 2026** 在 PSNR 上输给 2×2 超采样（34.5 vs 36.2 dB），却在**闪烁指标**上赢 2.8 倍（3.3 vs 9.2）——因为超采样只是"更密的点采样"，误差仍带结构。

**推论：用 PSNR 验收抗锯齿，会系统性地偏向"更多样本"而不是"更对的模型"。**

**这条判断在随机采样域已经有了工具（★ 2026-12-24 补）**：[[Blue Noise]] 用能量函数直接规定"样本之间该有多像"，把误差的功率谱按进高频（低频暗、高频亮），[[Wolfe 2022 — Spatiotemporal Blue Noise Masks|STBN 2022]] 把它从 2D 推到时空（$64^3$ 掩码，时间维也蓝）；[[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]] 又补了一刀：**"输入是蓝的"不等于"输出是蓝的"**——遮挡点复用会把误差重新绑成 $2\times4$ 的块，降噪器把块当成结构保留下来，固定组 STBN 复用（M1）降噪后 MSE 是不复用（M0）的 **8.96×**，而联合优化采样与分组（M4）是 0.79×。**判据升级：滤波器的输入与输出要用同一套频谱语言验收，而不是只看输入前的峰值信噪比。**

## Prerequisites

- [[Texture Filtering]]：**同一个"像素足迹"问题在纹理域的版本**。mipmap 是"预滤波"这一路的教科书实现；读懂 minification 与 $LOD=\log_2(\rho)$，就懂了"足迹"这个概念。
- [[Overdraw]]：覆盖率与混合次数的关系。抗锯齿直接改覆盖率，因而改 overdraw 的账。
- [[GPU Architecture]]：为什么 MSAA 的子样本、tile-based 光栅化的瓦片、以及"低分辨率下 GPU 喂不饱"都成立——抗锯齿的工程实现全部受制于这三件事。

## Historical Evolution

```text
1973  Shoup            把量化效应写进图形学
1977  Crow              aliasing = 采样问题（三条结论：细节无法再现 / 点采样永不正确 / 先滤波再采样）
1978  ★ Catmull        面积采样 + 每像素隐藏面 + 面积权重递归（库内）
1978  Catmull & Clark  细分曲面（同年另一条线，常被混淆）
1984  Carpenter        A-buffer：子像素位掩码近似"每像素精确面积"
1985  Dippé & Wold     随机采样：用白噪声把结构性伪影换成宽带误差（"误差形状"这条线的源头）
1987  Reyes            反方向：把几何细分到像素尺度，让"每像素一个多边形"成立（库内）
1989  Duff             精确卷积：面积 → 任意多项式滤波器
1990s 硬件覆盖掩码      MSAA/CSAA：用 4~8 个子样本近似那个积分
2010s TAA / 时域复用    跨帧摊薄样本；代价是鬼影与历史依赖
2021  Mip-NeRF         把"像素是锥体"写进神经场编码
2022  STBN             时空蓝噪声掩码：功率谱上直接规定"样本间该有多像"（库内 ★ 2026-12-24）
2024  Mip-Splatting / Analytic-Splatting / Multi-scale 3DGS   三种高斯侧解法
2026  ★ ATS            三角形 splat 窗口的闭式积分 + 可证剔除（库内）
2026  Jin             联合优化采样与分组：复用把误差重新绑成块，"蓝输入≠蓝输出"（库内 ★ 2026-12-24）
```

**这条线有一个反复出现的分岔**：**"把积分算出来" vs "用样本逼近积分"**。四十八年里，工业界绝大多数时候选后者（因为硬件擅长重复采样），学术界每次选前者都会带回一个新判据——Catmull 带回"定性/定量"，ATS 带回"精确性使误差可归因"。

## Important Papers

| 论文 | 年份 | 在这条线上的位置 |
|---|---|---|
| [[Catmull 1978 — A Hidden-Surface Algorithm with Anti-Aliasing\|Catmull 1978]] | 1978 | **定义者**：像素 = 面积，面积 × 常数色，代价约 3× |
| [[Reyes — The Reyes Image Rendering Architecture (1987)\|Reyes 1987]] | 1987 | **架构解法**：细分几何到像素尺度，使"每像素一个原语"成立 |
| [[2026-11-19-Zoomers — ATS Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals\|Zoomers 2026（ATS）]] | 2026 | **推广者**：原语内部非常数时的精确积分；精确性用于误差归因 |
| [[Wolfe 2022 — Spatiotemporal Blue Noise Masks\|Wolfe 2022]] | 2022 | **换轴者**：把"误差形状"从 2D 空间推到时空（能量函数 + $64^3$ 掩码），TAA 的输入在时间维也蓝 |
| [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse\|Jin 2026]] | 2026 | **反例**：复用把蓝样本重新绑成块 ⇒ 降噪后比不复用差 8.96×；误差形状由"采样 + 分组"共同决定 |

*（Duff 1989、Carpenter 1984、Mip-Splatting 等尚未入库，列为待补。）*

## Related Concepts

- [[Texture Filtering]]：纹理域的同一问题；两者的分界线是"足迹落在纹理空间还是屏幕空间"。
- [[Overdraw]]：覆盖率是抗锯齿的直接产物，也是 overdraw 的直接输入。
- [[Gaussian Splatting]]：splat 类表示把"原语内部的分布"变成默认，于是抗锯齿从"边缘问题"变成"原语问题"。
- [[Bidirectional Texture Function]]：BTF 说"一个 texel 是一个函数"；抗锯齿说"一个像素是一个积分域"。**两者都在拒绝"常数"这个假设**，只是拒绝的位置不同。
- [[Level of Detail]]：LOD 是"预滤波"在几何域的版本——换更粗的模型，等价于换更窄的带限。
- [[Resampled Importance Sampling]]：多采样路线的现代形态（把样本花在重要的地方）。
- [[Blue Noise]]：随机采样域里"误差形状"的现代工具——能量函数定义样本间相似度，频谱验收输入与输出；2022 STBN 换到时空轴、2026 Jin 把它接到复用上（本页 ④ 的下半页在此展开）。

## Technologies

- **MSAA / CSAA**：硬件覆盖率采样。子样本位置固定，开销主要在带宽与显存（颜色/深度按子样本存）。
- **TAA / TSR**：时域复用 + 抖动。成本低、效果好，代价是鬼影、拖影与"历史依赖"。
- **后处理 AA（FXAA/SMAA）**：在已采样的图像上做边缘检测与混合。**不恢复信息，只掩盖症状**——按 Catmull 的判据，它属于"定性上错"的那一类，只是错得好看。
- **预滤波表示（mipmap / Mip-NeRF / Mip-Splatting）**：改被积函数。
- **解析覆盖率（Catmull / Duff / ATS）**：算积分。工程上少见，因为它要求原语形状与窗口都可积。

## Game Applications

1. **默认档位**：几乎所有 3A 都默认 TAA/TSR + 一定比例的动态分辨率。这意味着抗锯齿的成本被折叠进了"分辨率"这一个旋钮里。
2. **低画质档位的陷阱**：分辨率一降，**亚像素原语的比例暴涨**。任何"剔除小于一个像素的东西"的优化都会在这个时候整类删物体——ATS 图 2 的 27.2 → 18.0 dB 就是这个机制。
3. **闪烁优先于锐度**：玩家对"糊"的容忍度远高于对"闪"的容忍度。这条偏好解释了为什么 TAA 即使糊也被广泛接受，也解释了为什么 ATS 宁愿 PSNR 低 2.8 dB 也要把闪烁压下去。
4. **UI 与文字**：SDF 文字是一种"解析覆盖率"——它把字形轮廓的距离场存下来，在像素内解析求覆盖率。**这是解析积分路线在游戏里最成功的商业案例**，只是很少有人把它和抗锯齿这条线连起来。

## Personal Knowledge

- **Easy**：锯齿的成因、MSAA/SSAA 的差别、TAA 的鬼影来源——这些在日常工作里反复接触。
- **Normal**：面积采样与"像素是积分域"的表述；三种路线的代价形状；"定性 vs 定量"判据。
- **Hard**：原语内部非常数时的闭式积分（Green 定理折边界、梯度里的移动边界项）——[[2026-11-19-Zoomers — ATS Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals|ATS]] 的 §3.2–3.4 需要自己推一遍。

## Learning Gap

1. **"误差形状"的定量语言：已从"缺口"降为"半通"（★ 2026-12-24）**——频谱侧已有 [[Blue Noise]] 承载（PSD 读法、径向平均功率谱、低频/中频/高频各降多少：Jin 2026 的 M4 对 M3 低频 −33%、中频 −80%；MSE 与 FLIP 反序的两次实测）。**仍缺的是源头原文 Dippé & Wold 1985**（"结构化 vs 宽带"的第一份对照实验），以及本页自己的"几何走样频谱"——目前频谱读数全部来自采样噪声域，边缘走样的频谱还没人量。
2. **缺后处理 AA 的边界**：FXAA/SMAA 为什么"定性上错"却好用？需要一个可检验的说法，而不是"它快"。
3. **缺硬件覆盖率的历史**：MSAA 的子样本布局（rotated grid / 可编程位置）如何影响实际效果，本库零覆盖。

## Next Step

1. **补 Dippé & Wold 1985**（*Antialiasing through Stochastic Sampling*）：它是"误差形状"这条线的源头，也是把"随机采样"从妥协变成策略的那篇。**已确认 ACM 侧无开放全文，需要另找镜像**。
2. **补 Duff 1989**（*Polygon Scan Conversion by Exact Convolution*）：把"面积"推广成"任意多项式滤波器的精确卷积"，是 ATS 的直接祖先。**同样只有 ACM 入口**。
3. **写一页对照**：把"纹理足迹"（[[Texture Filtering]]）与"几何足迹"（本页）并排放，明确哪些结论可以互搬、哪些不能——目前两页各自为政，是知识图谱里一处明显的断边。
4. **接上频谱线（★ 2026-12-24 已入库）**：读 [[Wolfe 2022 — Spatiotemporal Blue Noise Masks|Wolfe 2022]] 的 §3（能量函数、swap、STBN 标量/矢量式）与 [[2026-12-24-Jin — Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse|Jin 2026]] 的 Table 2 / Fig. 13–14（降噪后 MSE 反序、残差频谱）——两篇都已在库，[[Blue Noise]] 是入口页。**读的时候盯住一个问题：为什么"输入误差更小"会输给"输出误差更小"。**

## Notes

- **术语边界**：本页只覆盖"图像空间采样不足"造成的伪影。**纹理域**的同类问题归 [[Texture Filtering]]；**几何域**的简化问题归 [[Level of Detail]]；**时间域**的抖动（TAA）在本页只作为"多采样路线的一种"提及，未展开——时间维的蓝噪声（STBN）、环形渐进与"运动像素只保空间蓝"见 [[Blue Noise]]（2026-12-24 建页）。
- **一个常见误解**：把"抗锯齿"等同于"边缘变模糊"。按本页的定义，模糊只是"预滤波"路线的副作用；解析积分路线**不模糊边缘**——它算的是精确覆盖率，边缘该锐还是锐。ATS 图 1 的自行车轮辐就是证据。
- **建页依据**：全库 228 篇论文、69 个概念里，**没有一页承载 "Anti-Aliasing"**（`grep -i "anti-alias"` 只命中 2 个文件，且都是顺带提及）。而它是渲染里唯一一个"每个像素都要过一遍"的决策——这个空洞比任何单篇论文都更值得补。
