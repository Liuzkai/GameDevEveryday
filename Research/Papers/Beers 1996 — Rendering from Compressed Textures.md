---
type: paper
title: "Rendering from Compressed Textures"
authors: [Andrew C. Beers, Maneesh Agrawala, Navin Chaddha]
year: 1996
published: "1996-08（SIGGRAPH '96）"
venue: "SIGGRAPH 1996, Proceedings pp. 373–378"
url: "https://graphics.stanford.edu/papers/vqtexture/paper.pdf"
code: ""
project_page: "http://vis.berkeley.edu/papers/compressedtextures"
category: [texture-compression, vector-quantization, texture-mapping, memory-bandwidth, real-time-rendering]
importance: A
historical_importance: 5
game_relevance: 5
production_readiness: Industry Adopted
user_level: Normal
status: unread
aliases: [Beers 1996, Rendering from Compressed Textures, 从压缩纹理渲染, VQ 纹理压缩]
tags: [texture-compression, vector-quantization, texture-mapping, memory-bandwidth, real-time-rendering, classical]
---

# Rendering from Compressed Textures（Beers, Agrawala & Chaddha 1996）

## TL;DR

**纹理压缩不是"把图压小"，是"让渲染器直接从压缩态取样"。**

这篇 1996 年的文章做了一件比它的算法重要得多的事：**把"什么样的压缩格式配得上纹理"写成了四条标准**——

1. **解码要快**（一次取样不能变成一个 DCT）
2. **必须支持随机访问**（渲染器事先不知道会取哪个 texel）
3. **率失真要按"渲染出来的画面"算，不是按"贴图"算**
4. **编码可以慢**（*texture compression is an asymmetric application of compression*）

第 2 条直接判了 JPEG / RLE 的死刑，并逼出了**定长块**；第 4 条给二十年后的 Oodle Texture 发了许可证；第 3 条至今仍未被普遍执行。

算法本身是矢量量化（VQ）：一张纹理 = 一个码本 + 一张索引图，取一个像素是**三步查表**。实测最高 **35:1**，Topspin 动画在 24.5:1 下"要凑近看才发现瑕疵"；软件渲染的开销 **1.7%–19.7%**。

## Problem

纹理映射把"几何复杂度"换成"内存复杂度"：一个场景的贴图可以比它的几何还大（原文举《玩具总动员》为证）。1996 年的实时硬件把纹理放在专用显存里，容量小、还得为了并行访问做复制。所以出路是**在显存里存压缩表示，让渲染器直接读它**——不是先解压成整张图。

这个目标一立，问题就变了形：**通用图像压缩的每一条优化方向（变长码、块间预测、全局变换）都会破坏纹理取样的前提。** 于是这篇文章的核心不是"我们发明了 VQ"，是"我们先把约束列出来，再看谁能满足"。

## Historical Context

### 前史：块截断与矢量量化

```text
1979  Delp & Mitchell：块截断编码（BTC）
        · 一个块 = 两个端点 + 每像素 1 bit 选边
        · 【定长、块内自足、解码 = 两次查表】—— 这三条正是纹理要的
  ↓
1984  Gray：矢量量化（VQ）的理论
        · 一个块 = 一个码本下标；码本可以跨块共享
        · 解码 = 一次查表（比 BTC 还便宜）
  ↓
1986  Campbell / CCC：BTC 推广到全彩
  ↓
1996 ★ 本篇：先列四条选型标准，再用 VQ + 跨层码本满足它们
```

### 后史：工业答案没选 VQ

这是这篇最耐人寻味的地方。**它把标准立对了，但把自己的算法选错了。**

- **1999 S3TC（DXT1–5，DirectX 6）** 赢了。它回到 **BTC 的形状**（两个端点 + 每 texel 2 bit 索引），不是 VQ。理由很硬：**码本是全局的、要额外存、且换个材质就得重训**；而 BTC 的端点就在块里，**块内自足**——这正是本篇第 2 条（随机访问）的更强版本。
- **2009–2010 BC6H / BC7（Direct3D 11）** 把 BTC 做到极致：8 种模式、128 bit / 4×4 块、分区与通道旋转。
- **2012 ASTC** 把块尺寸变成可变参数。
- **2019± Oodle Texture** 用第 4 条（编码可以慢）做了一件 1996 年做不到的事：**在块编码阶段就为"下游无损压缩"优化**。
- **2023–2026** NTC 一族开始问"如果解码不在采样器里呢"（见 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]]）。

**所以这篇文章的历史地位要分开算**：它的**格式**没有活下来（VQ 在实时纹理里几乎绝迹），它的**判据**活下来了——三十年后 BCn、ASTC、Oodle 全部还在被这四条量。这是"立标准的人"与"做实现的人"分开记的典型。

> 一条容易记错的线：本篇不是 S3TC 的直接前身。S3TC 出自 S3 Graphics / Knittel 等人 1996 年的并行工作。本篇的贡献是**把那组约束说清楚**，而约束比实现长寿。

## Core Idea

### 四条标准，每一条都在排除一整类方法

| 标准 | 排除掉什么 | 逼出什么 |
|---|---|---|
| **解码速度** | JPEG（逆 DCT）、小波、任何迭代重建 | **查表**（一次内存访问） |
| **随机访问** | 变长码（RLE / 算术编码）、块间预测 | **定长块 + 块内自足** |
| **率失真按画面算** | 一切"按贴图 PSNR 调参"的做法 | 需要知道**贴图怎么被映射** |
| **编码可以慢** | ——（这是解放，不是约束） | 离线重编码、RDO、码本聚类 |

第三条是全文最有思想的一句，原文：

> *A major difference between images and textures is that images are viewed on their own, while textures are viewed as part of a scene with orientation and size dependent on the mapping from scene surface to texture. Thus, for image compression algorithms, the visual quality of the compressed image is most important, while for texture compression algorithms, the visual quality of the rendered scene, not the texture map, is most important.*

**这句话把"误差该在哪里量"从资产挪到了画面。** 它的直接后果是：同一张贴图，铺在地板上和贴在广告牌上，**允许的误差不一样**——因为屏幕上占的像素数不一样。1996 年这句话只是原则；2000 年代的 RDO 编码器、2020 年代的感知度量（[[Perceptual Loss]]）都还在同一个方向上。

而且作者自己指出了这条原则的**实现困难**（在结论里）：误差度量必须包含"贴图怎么被映射"的信息，而那是**运行时才知道**的。他给的办法是"让应用开发者给提示"（*a hint driven approach*）——**这个坑到今天都没填平**。

## Technical Approach

### 三步查表：一个像素怎么从压缩态里被取出来

1. 由 $(i,j)$ 算出它落在哪个块 $B$，以及块内偏移；
2. 用 $B$ 查索引图，得到码本下标；
3. 用下标查码本，取出这个块的码字，再取块内那一个像素。

块大小与纹理尺寸取 2 的幂时，第 1 步是移位与掩码；索引按字对齐时第 2 步是**一次**访存，不对齐时要两次加几个位运算（后面 Table 5 的 8 bit vs 12 bit 就是这个差别）。

### 码本：GLA 聚类，以及"一个码本服务一组贴图"

- **Full Search VQ**：用广义 Lloyd 算法（GLA）在全部块上迭代聚类，局部最优但慢。
- **Tree-Structured VQ**：递归二分建码本树，快得多但只能到"树内局部最优"。作者的做法是**用树结构做实验、用全搜索出最终码本**。
- **跨贴图摊销**：*"We can also increase the compression rate by amortizing the cost of a larger codebook over several textures."* —— 一个场景一个码本；如果瑕疵太多，就**按内容把贴图分组，一组一个码本**（他们分了"招牌与广告牌 / 道路 / 其他"三组，前两组用小块的码本）。
  **这一步是"共享解码器"最早的形态**：2026 年为了减少 GPU 线程发散而做的"按内容聚类贴图、共享 MLP 解码器"，与本篇按内容分组共享码本是同一个动作——**把"不一样的东西"归并成"一样的东西"，代价是表达能力，收益是复用**。

### 压 mip 链：一个码本装下三层

这是本篇技术上最漂亮的一处，也是今天仍然成立的一条不变量：

- 朴素做法：每层 mip 单独压。缺点：三份码本、三份索引图，**层与层之间的相关性一点没用上**。
- 本篇做法：把 $4\times4$ 的码字、它下采样得到的 $2\times2$ 码字、再下采样的 $1\times1$ 码字**拼成一个"扩展码字"**；**一个索引同时选中三层**。

于是码本里一行就是"这块贴图在三个尺度上的样子"，索引图只有一张。**跨层冗余变成了码本内的结构，不占额外字节。**

> **这条不变量活了三十年**：NV–NTC 用一组共享特征网格联合压 mip 0–3；本文对照的 Oodle 基线也是把四层合起来压；[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 同样联合压 0–3。**"mip 链必须跨层共享压缩"从 1996 到 2026 一次都没被推翻。**

## Key Contribution

1. **一组判据**（四条），把"纹理压缩"从"图像压缩的一个应用"变成了一个有独立约束的问题。
2. **一次口径转移**：质量在**渲染画面**上量，不在贴图上量。
3. **一个可复用的结构**：扩展码字 = 跨 mip 层的联合编码。
4. **一份诚实的账**：35:1 的最好情况、24.5:1 的可用情况、以及**软件渲染 1.7%–19.7% 的实测开销**。

## Why It Works

### 因为"随机访问"这一条，单独就决定了格式的形状

渲染器取 texel 的顺序由**光栅化**决定，与存储顺序无关；而且相邻像素可能落在任意两个 texel 上。任何"要解一段才能取一个"的编码（RLE、算术编码、块间预测）都会让单次取样退化成"解一大片"。

**于是"定长"不是效率选择，是可行性条件。** 定长 ⇒ 地址可以由 $(i,j)$ 直接算出 ⇒ 随机访问成立。这条推理链在 1996 年成立，在 2026 年仍然成立——**[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 之所以要费那么大劲把神经表示解成 BC7，就是因为运行时的格式仍然被这一条钉着**。它绕开这条约束的方式不是打破它，是**把解码搬到约束之外**（流送边界）。

### 因为编码可以慢，所以"率失真"可以被离线反复优化

这是四条里唯一一条"给"而不是"拿"的。它的后果被严重低估了：**因为编码不在关键路径上，编码器可以用比解码器贵一万倍的算法**。Oodle Texture 的 RDO、NV–NTC 的 per-material 训练、本文的"离线跑一遍完整 BC7 搜索再把判定存成 9 bit"——全部建立在这一条上。

> **判据（可搬）**：一条压缩管线，先问"解码在不在关键路径上"。不在 ⇒ 编码端可以任意贵，问题变成"离线能算多准"；在 ⇒ 编码端再聪明也没用，问题变成"每像素几次访存"。

### 因为质量的账要在画面上算，所以"贴图 PSNR"是个会骗人的指标

同一张贴图在近景占 200×200 像素、在远景占 4×4 像素。**前者的误差被放大 2500 倍可见，后者的误差被三线性过滤平均掉了。** 所以"贴图 PSNR 一样"的两套参数，画面上可以差很远。

这条在 2026 年依然没被普遍执行：[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 报告的仍是**贴图空间的 PSNR / MS-SSIM**（虽然在 BC7 之后量、按像素数加权各 mip），并在 Limitations 里承认"高频内容在低码率下无解"——**而按照本篇的标准，那个"无解"应该按"它在画面上占多少像素"来判，不是按贴图判。**

## Limitations

### 数据自己说的

1. **35:1 是最好情况，不是常态。** 表 4 里同一段动画的不同配置给出 **34.7 / 28.3 / 11.5 / 17.6 / 8.0** 五种压缩率，可用档（24.5:1）的限定语是"**要凑近看**才发现瑕疵"。作者没有给"多少距离算凑近"。
2. **块状瑕疵与内容强相关。** 招牌、广告牌、道路"有明显瑕疵"，所以要**分组换小码本**——也就是说，**这套方法的画质靠人工调参调出来**，不是自动的。
3. **开销只在软件渲染器上量过。** *"the technique is so simple that incorporating it into hardware should have very little impact on rendering performance"* —— 这句话是**预测**，不是测量。全文没有一次硬件实现。
4. **mip 链的码本块尺寸被架构钉死。** *"We do not vary the codebook block size for mipmaps, since this is fixed by our three level codebook architecture."* —— 三层扩展码字的结构决定了不能按内容换块大小，这是一个被自己设计锁住的自自由度。

### 方法本身的时代局限

- **YUV 分离编码**（把亮度与色度分开压）在这篇里只出现在表格的脚注里，没有展开——而人眼对色度的宽容度正是后来所有格式的第一性原理。
- **完全没有讨论过滤**：VQ 解码出的是一个块，块内取一个 texel 是点采样。**三线性过滤要 8 次解码**（Table 5 的 mipmap 行就是这个成本的直接证据：65.4 s vs 点采样的 21.0 s），**而这篇没有提出任何"在压缩域上做过滤"的办法**——这个缺口要等到 EWA（1989 理论 / 2001 落地）与 [[Texture Filtering]] 页记的那条线才被填。
- **无 sRGB / 线性空间讨论**（1996 年的普遍状况）。

### 我自己的两处观察

1. **它的失败方式很典型**：把"判据"和"实现"一起发表，判据活了、实现死了。这不是偶然——**判据是约束的陈述，实现是对约束的一个解**；解会被更好的解替换，约束不会。
2. **它的"hint driven approach"是一个 30 年未填的坑**：作者在结论里说，理想的误差度量需要知道"贴图怎么被映射到场景"，所以让美术给提示（哪些贴图相似、哪些必须保真）。**今天的做法是 RDO 编码器按内容自适应 + 美术手动调质量档**——本质上还是提示，只是换了个界面。

## Game Development Relevance

- **它是 [[Texture Compression]] 这一族的宪法**。BCn 的 4×4×128 bit、ASTC 的块尺寸参数、Oodle 的"编码可以慢"，全部可以追到这里的四条。
- **"解码在不在关键路径上"是选型的第一问**。这条判据今天分化出了两条完全不同的路线：运行时格式（BCn/ASTC，必须在采样器里 O(1)）与流送格式（NTC/超分，可以慢，因为解码在加载时）。**两条路线的所有设计差异，都是这一问的后果。**
- **一个反直觉的成本事实**（表 5，20 帧 400×400，132 MHz MIPS R4600）：**开 mipmap 让渲染时间从 21.0 s 涨到 65.4 s（3.1×）**，而压缩带来的额外开销在 mipmap 路径上更大（19.7% vs 9.6%）——因为三线性要 8 次解码，**解码成本按"每次取样 × 每像素 tap 数"计，不按"每个纹理"计**。这条在今天的虚拟纹理、软光栅、以及"每次采样跑一次 MLP"的 NTC 上都一模一样。
- **"按内容分组共享码本"是共享解码器的最早形态**。今天为了减少 warp 发散而做的贴图聚类共享 MLP，和 1996 年为减少块状瑕疵而做的分组共享码本，是同一个取舍的两端。

## Unreal Engine Relevance

1996 年没有 UE 可言，但这条线直接落在今天的纹理栈上：

- **BCn 是它的判据的产物**，而 BCn 是 UE 的默认运行时纹理格式。
- **"编码可以慢"** 就是 UE 的 **纹理 DDC** 与 **Oodle Texture 集成**的全部合法性来源：导入时慢慢编，运行时零成本。
- **"质量在画面上量"** 在 UE 里仍然没有对应物：`Texture` 资产的质量档（`TC_Default` / `TC_Grayscale` / `TC_Normalmap`…）是按**内容类型**分的，不是按**它在画面上占多少像素**分的。**这是一个真实存在的、可做的改进方向**（按材质在关卡里的平均屏幕覆盖率自动选压缩档）。

## Technology Evolution

```text
1979  BTC：块 = 端点 + 索引（定长、块内自足）
  ↓
1984  VQ 理论；1986 CCC 全彩化
  ↓
1996 ★ 本篇：四条判据 + 三步查表 + 跨 mip 扩展码字
        · 判据活下来，VQ 没活下来
  ↓
1999  S3TC：BTC 形状胜出（端点 + 2 bit 索引），进入 DirectX 6
  ↓
2009–2010  BC6H / BC7：8 模式、128 bit/块、分区与通道旋转
  ↓
2012  ASTC：块尺寸可变
  ↓
2019± Oodle Texture + Kraken：把"编码可以慢"用到极致，
        并第一次把"下游无损压缩"当成编码目标
  ↓
2023  NV–NTC：神经特征网格 + 小 MLP，联合压通道与 mip
  ↓
2026 ★ 解码搬出采样器 ⇒ 块间可以互相像 ⇒ 冗余重新成为可经营的资源
```

## Relationships

### Based On

- **Gersho & Gray 1991**（*Vector Quantization and Signal Compression*）—— GLA 与树结构 VQ 的出处。
- **Williams 1983**（[[Williams 1983 — Pyramidal Parametrics|金字塔]]）—— mipmap 的定义与"三层"的选择。
- **Heckbert 1986**（纹理映射综述）—— "贴图 ≠ 图像"的问题背景。

### Extends

- [[Texture Compression]] —— 本页是这一族的**判据出处**。
- [[Streaming]] —— "把容量问题换成时间问题"的最早一次实践（显存装不下 ⇒ 存压缩态）。

### Related

- [[Texture Filtering]] —— 同一套"消费点"语言。本篇的三步查表是**点采样**的实现；8 次查表才是一次三线性，而这篇没有解决"在压缩域上过滤"。
- [[Budget Units]] —— "贴图尺寸 = 容量"的起点：把"存多少 texel"换成"存多少字节"。
- [[Level of Detail]] —— mip 链的存储形态，以及"跨层共享"的第一份实现。
- [[GPU Architecture]] —— 随机访问这条约束的物理来源：访存是按 warp 合并的，而 texel 的访问顺序由光栅化决定。

### Contrasts

- **JPEG / 变长编码**：压缩率更高、但单次取样要解一大片 ⇒ 在纹理上不可用。**这是"通用压缩"与"可随机访问压缩"的分水岭。**
- **S3TC / BCn**：同为定长块，但**块内自足**（端点存在块里）而不是查全局码本 ⇒ 部署成本低得多。本篇输了这一局，但赢的那一方用的是本篇的判据。
- [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]]：同样面对"随机访问"，但**选择改变约束的适用域**（把解码搬出采样器），而不是在约束内做得更好。

## Personal Knowledge State

- **机制层 Easy**：BCn 是定长块、块内自足、硬件解码、mip 链。
- **判据层 Normal（今天补的两条）**：
  1. **"随机访问 + 定长"不是效率选择，是可行性条件。** 任何"要解一段才能取一个"的编码，在采样器里都不成立。
  2. **"编码可以慢"是所有离线重编码器的许可证。** 判断一条压缩管线的设计空间，先问解码在不在关键路径上。
- **Hard 层**：VQ 的率失真理论（Gersho & Gray 那一套，本库无页）；"在压缩域上做过滤"的正确形式（EWA 那条线，本库只有二手）。

## Learning Value

**高，但用法特殊。** 它不是拿来学的算法，是拿来**当尺子**的：

- 见到任何一个纹理格式，问它四条里哪条妥协了、为什么。
- 见到任何一个"我们压缩率更高"的声明，问它的解码在不在关键路径上。
- 见到任何一个"画质损失很小"的声明，问它在哪里量的——贴图还是画面。

## Visualization

**图 1｜三步查表：一个像素怎么从压缩态里被取出来。**

![[Research/Files/Pictures/Beers 1996 — 图1 从压缩纹理取一个像素的三步.png]]

**读图**：左边是纹理坐标 $(i,j)$，先被拆成"块坐标"与"块内偏移"；块坐标去查 **Index Map** 拿到一个下标，下标去查 **Codebook** 拿到"这个块的码字"，块内偏移再从码字里取出**那个像素**。**两条虚线是关键**：一条走"块 → 索引"，一条走"索引 → 码字"。**整个解码只有两次查表加几个位运算**——这就是"解码要快"这一条的全部技术内容，也是它能被塞进硬件的前提。（出处：Beers, Agrawala & Chaddha 1996，图 1）

**图 2｜一条 mip 链共用一个码本：扩展码字。**

![[Research/Files/Pictures/Beers 1996 — 图2 一条mip链共用一个码本.png]]

**读图**：最下面是码本，一行分三段——**4×4 码字 | 2×2 码字 | 1×1 码字**。上面三层 mip 各自取一个块出来（Level 0 的 4×4、Level 1 的 2×2、Level 2 的 1 个像素），三条虚线汇聚到索引图里的**同一个格子**。**一次索引，三层一起解出来。** 这就是"跨层冗余变成码本内的结构"——层与层的相关性没有被丢掉，也没有额外存一份。（出处：Beers, Agrawala & Chaddha 1996，图 2）

## Notes

- 4 页双栏（PDF）/ 会议版 SIGGRAPH '96 pp. 373–378。Stanford CS + Computer Systems Lab。作者 Navin Chaddha 后来去了微软研究院做 VQ 与图像压缩。
- 全文**没有一张渲染结果图**（Plate 1–3 是单独的 TIF，不在 PDF 里），所以本笔记只嵌了两张原理图。那三张彩图（24.5:1 的渲染画面、纹理放大、动画帧）在 `vis.berkeley.edu/papers/compressedtextures` 上，本库未取。
- 引文价值最高的一句（写在 §2）：**"for image compression algorithms, the visual quality of the compressed image is most important, while for texture compression algorithms, the visual quality of the rendered scene, not the texture map, is most important."** 这句话在 2026 年仍然是这条线上最好的一句问题陈述。
- 时间线核对：本篇自述 35:1 是"最高"，24.5:1 是"要凑近看"的可用档；Table 5 的 20 帧 400×400 与 Table 4 的 50 帧是两组不同实验，不要混。
