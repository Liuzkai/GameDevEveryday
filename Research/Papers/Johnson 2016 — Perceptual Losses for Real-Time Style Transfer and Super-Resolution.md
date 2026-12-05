---
type: paper
title: "Perceptual Losses for Real-Time Style Transfer and Super-Resolution"
authors: ["Justin Johnson", "Alexandre Alahi", "Li Fei-Fei"]
year: 2016
published: "2016-03-27（arXiv v1）；ECCV 2016"
venue: "European Conference on Computer Vision (ECCV) 2016；18 页 / 8 图"
url: "https://arxiv.org/abs/1603.08155"
code: "https://github.com/jcjohnson/fast-neural-style（作者后续开源实现）"
project_page: ""
category: ["Rendering", "Neural Rendering", "Optimization", "Super-Resolution", "Evaluation"]
importance: A
historical_importance: 4
game_relevance: 4
production_readiness: "Industry Adopted（感知损失是超分 / 神经纹理 / 去噪 / 神经渲染的默认训练目标；「前馈 + 冻结损失网络」是实时推理的结构来源）"
user_level: Normal
status: unread
aliases: [Johnson 2016, Perceptual Losses, 感知损失, feature reconstruction loss, style reconstruction loss, 快速风格迁移]
tags: [neural-rendering, perceptual-loss, super-resolution, style-transfer, optimization, eccv-2016]
---

# Johnson 2016 — 目标从"那个点"变成"那一片"

## TL;DR

**这篇论文做了两件事，第二件被引用的次数远少于第一件。**

**第一件（被引用的那个）**：把"用预训练网络的特征当优化目标"从**每次出图都要解一次优化**变成一个**前馈网络的一次前向**。风格迁移快三个数量级，超分把 $\ell_{\text{pixel}}$ 换成 $\ell_{\text{feat}}$ 后细纹更清楚。今天所有"神经超分 / 神经纹理 / 神经去噪"的训练目标，往上追都追到这两条公式：

$$\ell^{\phi,j}_{\text{feat}}(\hat y,y)=\frac{1}{C_jH_jW_j}\|\phi_j(\hat y)-\phi_j(y)\|_2^2,\qquad \ell^{\phi,j}_{\text{style}}(\hat y,y)=\|G^{\phi}_j(\hat y)-G^{\phi}_j(y)\|_F^2$$

其中 $\phi$ 是 **VGG-16，在 ImageNet 上训的分类网络，训练全程冻结**。

**第二件（今天为它来的）**：它在同一篇里写下了那个后来被忘掉的警告——**PSNR 在数学上就是 $\ell_{\text{pixel}}$，所以"用 PSNR 比"等于"用基线自己的目标函数比"，训 $\ell_{\text{feat}}$ 的模型按构造必输。** 于是它拒绝用 PSNR/SSIM 排名，把这些败绩原样印在表里：

| ×4 超分（PSNR / SSIM） | Set5 均值 | Set14 均值 |
|---|---|---|
| Bicubic | 28.43 / 0.8114 | 25.99 / 0.7301 |
| Ours（$\ell_{\text{pixel}}$） | 28.40 / 0.8205 | 25.75 / 0.6994 |
| SRCNN（当时的 SOTA） | 30.48 / 0.8628 | 27.49 / 0.7503 |
| **Ours（$\ell_{\text{feat}}$）** | **27.09 / 0.7680** | **24.99 / 0.6731** |

**$\ell_{\text{feat}}$ 在两个数据集、两个指标上全部垫底，包括输给双三次插值。** 而论文的辩护是：

> *the goal of these experiments is **not** to achieve state-of-the-art PSNR or SSIM results, but instead to showcase the qualitative difference between models trained with per-pixel and feature reconstruction losses.*

**这就是今天这条线的起点**：一个"目标"从"匹配那个点"变成"匹配特征空间里的那一片"，**而模糊的平均图恰好就在那一片里面**——于是十几年后，同一个结构在一个唇读器身上表现为"把嘴糊一下，分数反而更高"。

## Problem

图像变换任务（超分、去噪、上色、分割、深度）的标准做法是：训一个前馈 CNN，最小化输出与真值之间的**逐像素**损失。

逐像素损失的病，论文用一句话点出来：**两张只差一个像素平移的图，感知上几乎相同，逐像素损失却判它们差得很远。** 反过来，"平均掉细节的糊图"在逐像素意义下可能很"近"，在感知上却很差。

另一条平行线（Gatys 2015、Mahendran & Vedaldi 2015）已经证明**用预训练网络的高层特征当目标能生成高质量图像**，但那些方法**每次出图都要解一次优化**，慢到不能用于视频或交互。

所以本文要的是**两件事同时**：感知上对的目标 + 一次前向的推理速度。

## Historical Context

| 年份 | 事件 | 关键点 |
|---|---|---|
| 2014 | SRCNN（Dong 等） | 前馈 CNN + 逐像素损失做超分，成为当时的 SOTA |
| 2015 | Gatys 等 · *A Neural Algorithm of Artistic Style* | 用 VGG 特征 + Gram 矩阵**当优化目标**，每次出图解一次优化 |
| 2015 | Mahendran & Vedaldi · 特征反演 | 用特征重建损失理解网络保留了什么 |
| **2016** | **本文** | **把"解优化"蒸馏成"训一个前馈网络"**；同时点明"PSNR 就是 $\ell_{\text{pixel}}$" |
| 2018 | LPIPS（Zhang 等） | **同一套特征，反过来当"指标"**，并用人的判断校准 |
| 2023 | EMOTE | 唇读感知损失训 3D 脸，必须加运动先验才压住伪影 |
| 2026 | Chernev | 唇读器**同时**当损失与裁判 ⇒ 老师合格、裁判失明 |

**读法**：2016 这一格的位置很特别——它既发明了"用别人的网络当目标"，又在同一页里承认"**用标准指标比，我的方法必输，因为这个指标就是基线的目标**"。

**而 2018 年 LPIPS 做的是一件反过来但同构的事**：既然特征距离更像人的判断，那就把特征距离**当指标**。于是同一个式子从此有了两个岗位——**在优化器里面是损失，在优化器外面是指标**。今天那篇的全部麻烦，就来自这两个岗位被合并。

## Previous Work

- **前馈图像变换**：分割（Long 等）、深度与法向（Eigen 等）、上色（Cheng 等）——**全部用逐像素损失**。本文的骨干直接借用 [3][14] 的"网内下采样 + 网内上采样"结构。
- **感知优化**：用优化生成图像，目标依赖网络高层特征——特征可视化（Simonyan、Yosinski）、对抗样本、特征反演（Mahendran & Vedaldi）、纹理合成与风格迁移（Gatys）。
- **Dosovitskiy & Brox**：训前馈网络去**逼近**特征反演的解，但他们用**逐像素**重建损失训；本文直接优化特征重建损失本身。**这一句是本文与它最本质的差别**——不是结构，是目标。

## Core Idea

### ① 特征重建损失：把"点"换成"邻域"

$$\ell^{\phi,j}_{\text{feat}}(\hat y,y)=\frac{1}{C_jH_jW_j}\|\phi_j(\hat y)-\phi_j(y)\|_2^2$$

不是让像素接近，而是让**第 $j$ 层的激活**接近。作者对层的效果给了可操作的读数：

- **浅层**（如 `relu1_2`）：最小化它得到的图与原图**视觉上不可分辨**；
- **越往深**：内容与整体空间结构保留，**颜色、纹理、精确形状不保留**。

**这句话的后果比它读起来大**：浅层损失近似逐像素，深层损失允许"换一种纹理去表达同一个内容"。**目标不再是一个点，是一个"在特征空间里够近"的集合**——而集合里包含大量"人看着不一样、但特征距离很小"的图。**今天所有"感知损失会奖励某种平滑/糊"的抱怨，源头都在这一句。**

### ② 风格重建损失：Gram 矩阵 = 谁和谁一起激活

$$G^{\phi}_j(x)_{c,c'}=\frac{1}{C_jH_jW_j}\sum_{h,w}\phi_j(x)_{h,w,c}\,\phi_j(x)_{h,w,c'},\qquad \ell^{\phi,j}_{\text{style}}=\|G^{\phi}_j(\hat y)-G^{\phi}_j(y)\|_F^2$$

论文给了一个很实用的解释：把 $\phi_j(x)$ 看成 $H_j\times W_j$ 个格点上各一个 $C_j$ 维特征，则 $G$ **正比于这些特征的未中心化协方差**，**它记录的是"哪些特征倾向于一起激活"**。

于是风格损失**丢掉了全部空间信息**（这正是它能换尺寸的原因：Gram 矩阵形状只与通道数有关），只保留"共现统计"。**这是本库"存统计、不存位置"这条线的一个早期干净样本。**

### ③ 全篇最该被继承的一段：尺子就是目标，所以不能拿来排名

§4.2 原文（本文不只一次被引用的地方）：

> *The traditional metrics used to evaluate super-resolution are PSNR and SSIM, both of which have been found to **correlate poorly with human assessment** of visual quality. ... In addition, **PSNR is equivalent to the per-pixel loss $\ell_{\text{pixel}}$, so as measured by PSNR a model trained to minimize per-pixel loss should always outperform a model trained to minimize feature reconstruction loss.** We therefore emphasize that the goal of these experiments is not to achieve state-of-the-art PSNR or SSIM results...*

**这段话做了三件事：**

1. **指出标准指标与人的判断相关性差**（并给了五条引用）；
2. **指出这个指标在数学上等于基线的目标函数** ⇒ **用它对两个不同目标训出来的模型排名，是循环论证**；
3. **拒绝排名，改为"定性差异"**，并**把败绩印在表里**。

**这就是今天的判据在 2016 年的原始形态**：

> **当你的指标同时是你的目标函数时，它只能告诉你"你优化了它"。**

**十年后那篇论文的处境完全一样，只是它没有做第三件事**——它用唇读器当损失，再用唇读器（的兄弟）当裁判宣布胜利，**直到有人肉眼看了一眼**。

### ④ 那个"只改一个目标"的对照，2016 年就有了

§4.2 末尾这一段，是本文方法学上最被低估的：

> *Since our $\ell_{\text{pixel}}$ and our $\ell_{\text{feat}}$ models **share the same architecture, data, and training procedure**, all differences between them are **due to the difference between the $\ell_{\text{pixel}}$ and $\ell_{\text{feat}}$ losses**.*

**同一个结构、同一份数据、同一套训练，只有目标不同** ⇒ 差异只能归因于目标。

**这和 2026 年那篇的 S1/S0 是同一个设计**（同管线，只把 $\lambda_{\text{lip}}$ 从 0.05 改成 0）——一个用来证明"感知损失真的买了细节"，一个用来证明"收益真的来自唇读项而不是适应角色"。**十年前的对照组，十年后仍然是这条线上唯一干净的归因手段。**

## Technical Approach

![[Research/Files/Pictures/Johnson 2016 — 图2 变换网络与冻结的损失网络.png]]

**读图**：$x$ 进**变换网络** $f_W$（前馈，推理时只走这一条），出 $\hat y$；$\hat y$ 与两个目标（风格图 $y_s$、内容图 $y_c$）一起进**损失网络 $\phi$（VGG-16，冻结）**；红线取 `relu1_2 / relu2_2 / relu3_3 / relu4_3` 四个 Gram 矩阵算 $\ell_{\text{style}}$，蓝线取 `relu3_3` 算 $\ell_{\text{feat}}$。**注意箭头方向：梯度只回传到 $W$，$\phi$ 一动不动**——"冻结"不是实现细节，是这套方法的定义。（图 2，Johnson 2016）

**变换网络**：参照 [3][14] 的"网内下采样 → 若干残差块 → 网内上采样"。每个残差块两层 $3\times3$。**除最后一层外每个卷积后接 batch norm + ReLU**；输出层用**缩放后的 tanh**把值压到 $[0,255]$。**不用任何 pooling**（下采样靠 stride、上采样靠反卷积）——这与后来的"encoder-decoder 感知损失"是同一族。

**训练**：MS-COCO 约 8 万张训练图。风格迁移每张图 256×256 crop、batch 4、20k 步、Adam lr $10^{-3}$；超分每张 288×288 crop、10k 图、batch 4、200k 步。**超分输入**：高斯模糊 σ=1.0 + 双三次下采样，输出后做**直方图匹配**把输出对齐到低分输入。

**三个损失一起用**：$\ell_{\text{feat}}$ + $\ell_{\text{style}}$（风格迁移）/ $\ell_{\text{feat}}$（超分），外加 **TV 正则**（$\ell_{\text{TV}}$）抑噪。**风格迁移里还乘了一个 $\lambda$ 平衡内容与风格。**

**速度**（GTX Titan X）：

- 风格迁移：**512×512 约 20 FPS**；相对基线**500 次迭代**快**三个数量级**；
- 并且论文强调"**我们的网络与 [10] 最小化同一个目标**"，在 50 张图上比较了目标函数值（图 5）——**这是"蒸馏没有改变解，只改变了求解方式"的证据**。

## Key Contribution

1. **感知损失 + 前馈 = 实时。** 把"每次出图解优化"变成"训一次、之后每帧一次前向"。**这条结构决定了后来所有实时神经渲染的形态**（推理不能有优化循环）。
2. **两条可复用的损失式**（特征重建 / Gram 风格），至今仍是默认基线。
3. **一个方法论上的自我限定**：**指标等于目标时，不能用它排名**；并把败绩原样印出。
4. **一个"只改目标"的归因对照**：同结构、同数据、同训练。

## Why It Works

### 为什么"特征空间里够近"就够了

因为**冻结的分类网络已经编码了一套"什么算同一类东西"的度量**。在它的特征空间里，"纹理不同但内容相同"的两张图距离小，"内容不同"的距离大——**于是优化这个距离，等价于把'语义'当约束、把'外观'当自由变量**。

**代价同时埋在这里**：这套度量是**为分类任务**训出来的，所以它关心的是"这张图还能不能被分成同一类"，而不是"人看着舒不舒服"。**它对高频细节的敏感度、对模糊的容忍度，都由 ImageNet 分类的偏好决定**，不由人眼决定。**这正是"感知损失也不完全感知"的结构性原因。**

### 为什么 Gram 矩阵能当"风格"

因为风格的很大一部分**确实是共现统计**（"这种蓝常和这种橙一起出现""这种笔触常伴随这种对比"），而与"蓝在左上还是右下"无关。**丢掉位置 = 换来尺寸无关 + 换来"换构图不换风格"**。

**代价对称**：**丢位置也意味着"把风格刷到不该刷的地方"不会被罚**——这就是后来所有"风格迁移把天空也刷上笔触"类失败的来源。

### 为什么它能在游戏里活下来

因为**推理侧只有一次前向**，而且**分辨率无关**（全卷积）。**这两条正是"能不能进帧预算"的全部要求**。感知损失后来在超分 / 神经纹理压缩 / 去噪 / 神经阴影里被反复使用，靠的都是这两条，不是"更像人眼"这个主张。

## Limitations

**原文自陈或数据直接给出的：**

1. **标准指标全面落后**（见 TL;DR 表）。**这不是调参问题，是目标不同。**
2. **风格迁移只做"一种风格一个网络"**（per-style 训练），不能一个网络切风格。
3. **风格迁移的评估主要靠定性 + 目标函数值**，没有人类研究。
4. **超分只做 ×4 / ×8**，且 ×8 无 SRCNN 对照（它不支持）。
5. **TV 正则引入"过度平滑"的偏好**，与 $\ell_{\text{feat}}$ 的"要细节"方向相反——**两个项在互相拉扯，论文没有量化这个平衡。**

**读的时候要自己补上的：**

- **"感知"这个词是借的。** 它感知的是 **ImageNet 分类器**的感知。换损失网络（VGG → ResNet → CLIP）会换出一套不同的"什么算像"。**论文自己在 Future Work 里写了这一条**："希望研究不同的损失网络，看不同任务/数据训出来的损失网络能否传递不同类型的语义知识"。**十年后这句话变成了整个"奖励模型"领域的问题。**
- **"损失越低越好"在本文里从未与"人觉得更好"做过定量对齐**——只有定性图。**这是今天那条判据在 2016 年还没被逼出来的原因：没有量，就没有"瞎"这个说法。**

## Game Development Relevance

**这篇是"神经方法进渲染管线"的第一块地基**，四件事至今贴在工程上：

1. **感知损失是神经超分 / DLSS 类方法 / 神经纹理压缩（NTC）/ 神经去噪的默认训练目标。** 本库 [[Texture Filtering]] 的 NTC 那几篇、[[Gaussian Splatting]] 的压缩线，训练目标里都有 $\ell_{\text{feat}}$ 或 LPIPS 的变体。
2. **"推理侧不能有优化循环"这条约束，是 2016 年定下的。** 任何"每帧解一次优化"的方案（包括路径追踪式可微渲染）在游戏里都要额外解释成本。
3. **"指标等于目标就不能排名"这条，是所有内部 A/B 的判据。** 你用 LPIPS 选出模型 A，再用 LPIPS 证明 A 比 B 好——**这是循环论证**，和用 PSNR 证明"逐像素模型更好"一样。
4. **"感知损失偏好平滑"这条，是美术抱怨的定量来源。** 训练目标里带 LPIPS / $\ell_{\text{feat}}$ 的神经方法，**系统性地欠高频**——这正是 2026 年那篇里"所有神经系统的细节只剩渲染的 0.42–0.55"的同一条血脉。

## Unreal Engine Relevance

**不直接映射到某个 UE 面板**，但它决定了三类 UE 侧工作的隐含代价：

- **任何"用神经网络替换/增强某个渲染环节"的尝试**（超分、去噪、材质生成、神经阴影），只要训练目标里有感知损失，就会**继承它对高频的容忍度**。验收时**必须另配一个对高频敏感的指标**（例如频谱 / 拉普拉斯方差 / 直接给人看）。
- **`Movie Render Queue` 的 spp 与降噪**：如果降噪网络是用感知损失训的，**"更干净"与"更锐"是两个方向**——本库 12-04 那篇的"细节只剩 0.42–0.55"就是这条的极端形态。
- **对照实验的设计**：UE 里做"换一个后处理链"的 A/B，**最容易被忽略的变量是"目标函数"**——如果两个变体的训练/调参目标不同，**任何指标上的差异都不能归因于管线**。这正是本文 §4.2 那段话的工程版本。

## Technology Evolution

```text
【"拿别人的网络当目标 / 当尺子"——一条线上两个岗位的分合】

2015  Gatys           VGG 特征当优化目标（每次出图解一次）
2016 ★Johnson        前馈 + 感知损失；同一篇写明 PSNR ≡ ℓ_pixel ⇒ 拒绝用 PSNR 排名
                      ⇒ 结构：只回传 W，φ 冻结
2017  Johnson 等      实时风格迁移的工程化（fast-neural-style）
2018  LPIPS           同一套特征反过来当指标（用人的判断校准）
2019+ 超分 / 去噪 / NTC / 神经渲染   ℓ_feat 与 LPIPS 成为默认目标
2023  EMOTE           唇读感知损失训 3D 脸 ⇒ 必须加运动先验压伪影
2026  Chernev         唇读器同时当损失与裁判 ⇒ 老师 78%→32%，裁判 0.03 vs 噪声 0.06–0.10
```

**读法**：这条线的形状不是"越来越强"，是**同一个式子在两个岗位之间来回搬**。2016 把它放在优化器**里面**，并明确说"它不能当尺子"；2018 把它搬到优化器**外面**当尺子（LPIPS，用人的判断校准过）；2026 把**同一个网络**同时放在两边，于是尺子失去了独立性。

**而中间那十年，没有人重新论证"同一个网络能不能兼两职"**——因为 LPIPS 那一步做对了：**它用人的成对判断训了指标**，所以那个指标至少对齐过人的排序一次。**2026 那篇的两个读者都没有这一步。**

## Relationships

### Based On

- **Gatys 2015 / 2016**（*A Neural Algorithm of Artistic Style*）：$\ell_{\text{style}}$ 的 Gram 矩阵形式直接沿用，本文的贡献是"把它蒸馏成前馈"。
- **Mahendran & Vedaldi 2015**：特征反演，$\ell_{\text{feat}}$ 的形式来源。

### Extends

- **SRCNN（Dong 2015）**：把超分的目标从逐像素换成特征重建，**并诚实报告 PSNR 下降**。

### Related

- [[Perceptual Loss]]——本页是这一概念的开页依据。
- [[Neural Rendering]]——"推理侧一次前向"的结构来源。
- [[Differentiable Rendering]]——本文是"目标不住在像素里"的最早一档（目标住在 VGG 的特征空间）。
- [[Gaussian Splatting]]、[[Texture Filtering]]——两条线上大量方法用 $\ell_{\text{feat}}$ / LPIPS 当训练目标。
- [[Automated Content Evaluation]]——**本页第 ③ 节是"指标兼作目标"这一失效模式的最早文献形态**。

### Contrasts

- **[[2026-12-05-Chernev — Lip Readers Are Good Teachers but Blind Critics|Chernev 2026]]**：同一个结构（冻结网络当目标），两个结局。2016 **拒绝用目标当尺子**；2026 **用目标当尺子并宣布胜利**。**差别不在技术，在纪律。**
- **[[Mytkowicz 2009 — Producing Wrong Data Without Doing Anything Obviously Wrong|Mytkowicz 2009]]（12-03）**：那篇说"装置会污染度量"；本文说"**目标会污染度量**"。**两种污染都只需要一句问话就能发现：这个数是怎么被选出来的？**

### Followed By

- **LPIPS（Zhang 等 2018）**——把感知距离**校准成指标**的那一步，也是本文缺的那一步。

## Personal Knowledge State

Current Level: **Normal**

- **Easy**：感知损失大致是"用 VGG 特征算距离"；风格迁移的 Gram 矩阵直觉；为什么前馈比解优化快。
- **Normal**：$\ell_{\text{feat}}$ 与 $\ell_{\text{style}}$ 两个式子；**"PSNR ≡ $\ell_{\text{pixel}}$ ⇒ 不能用来排名"** 这个论证；**"目标从点变成集合"为什么会让模糊进入最优解**；"只改一个目标"的归因对照。
- **Hard**：为什么 Gram 矩阵（未中心化协方差）能抓住"风格"而不抓位置——**要能说清"丢掉空间维"与"尺寸无关"是同一件事的两面**；以及"换一个损失网络会换出一套什么算像"的后果。

## Learning Value

**这篇对今天的用处，是它示范了一种"诚实"的具体写法：**

1. **把败绩印出来**（表格四行，自己垫底）；
2. **把为什么该输写清楚**（指标就是对手的目标）；
3. **把"归因"设计进实验**（同结构同数据，只换目标）。

**这三件事都不需要更强的技术，只需要愿意在论文里承认"我这个数不好看，而且我知道为什么"。**

**而它给出的判据，可以直接抄进任何 A/B 评审：**

> **先问"这个指标有没有参与过选择"。** 参与过选择（当损失、当早停依据、当模型挑选标准），它就不能再当证据。

## Visualization

![[Research/Files/Pictures/Johnson 2016 — 图1 风格迁移与四倍超分对照.png]]

**读图**：上排风格迁移——Style（毕加索）/ Content（网球运动员）/ Gatys（2015 的优化版）/ Ours（前馈版）；下排 ×4 超分——Ground Truth / Bicubic / SRCNN / **Perceptual loss**。**下排第 2 与第 4 列的对比就是全篇的定性主张**：Bicubic 糊、SRCNN 锐但发"塑料"、$\ell_{\text{feat}}$ 的细纹（球拍线、腕带）更接近真值。**而这张图没有任何数字**——因为它想主张的东西，恰好是 PSNR/SSIM 排不出来的那个。（图 1，Johnson 2016）

## Notes

**三处读原文才知道的：**

1. **"感知损失"不是本文发明的词，是本文把它变成"训练目标"的。** Gatys 与 Mahendran 都在**优化**里用同一类损失；本文的新东西是**把它塞进一个前馈网络的训练循环**，于是它从"每次推理的一部分"变成"一次训练的一部分"。
2. **$\ell_{\text{pixel}}$ 模型在 Set5 上也没赢双三次**（28.40 vs 28.43 PSNR，SSIM 略高 0.8205 vs 0.8114）。**所以那篇表里真正的 SOTA 是 SRCNN，本文两个模型都不是**——这个事实让"我们不追求 PSNR"这句话更有分量。
3. **TV 正则与 $\ell_{\text{feat}}$ 是相反方向的**：一个要平滑、一个要细节。**本文没有量化这个平衡**，而"感知损失 + TV" 这个组合后来在很多实现里被默认继承——**这意味着很多"神经方法偏软"的抱怨，可能来自那个 TV 项而不是感知损失本身**。**这是一条值得实测的假设，不是结论。**

**一处与今天的直接对照**：2026 那篇的 $\mathcal L_{\text{rec}}$（L1 + LPIPS）在图像质量上有效、在可读性上无效（NR 实验）。**这与本文的"$\ell_{\text{feat}}$ 买了细节、丢了 PSNR"是同一个形状的两端**——**每一个损失项都只买它自己那一条轴，而"哪条轴"往往不是作者声明的那条。**
