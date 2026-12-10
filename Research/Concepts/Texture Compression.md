---
type: concept
title: "Texture Compression"
user_level: "Easy（机制层：BCn 是什么、怎么采样）/ Normal（约束与选型层）"
aliases: [纹理压缩, Texture Compression, 贴图压缩, 块压缩, BCn, BC7, 纹理格式]
prerequisites: ["[[Texture Filtering]]", "[[Level of Detail]]", "[[Budget Units]]"]
first_introduced: "1979（Delp & Mitchell，块截断编码）；纹理语境 1996（Beers 等，SIGGRAPH '96）"
tags: [texture, compression, bc7, astc, streaming, budget, rendering]
---

# Texture Compression

## Definition

**纹理压缩不是"把图压小"，是"造一个渲染器能直接消费的表示"。**

这句话是它和图像压缩的全部分界线。一张 JPEG 压得再小，采样器也读不了——因为取一个 texel 要先解一大片。所以纹理压缩的第一性问题不是"压缩率多少"，是：

> **消费这个数据的那一段代码，允许它长什么样？**

答案一变，整个格式族就换一批。历史上这个答案换过两次：

| 消费点 | 允许的形态 | 产生的格式 |
|---|---|---|
| **采样器**（每个像素、每次 tap） | 定长、块内自足、地址可直接算 | BC1–BC7 / ETC / ASTC / PVRTC |
| **流送边界**（每套贴图、每帧几次） | 任意（可以慢、可以有解码器），只要盘上小 | NTC / 纹理超分 / 神经块压缩 |

**同一次取样和同一套资产，是两个差六个数量级的频率。** 这一页的所有判断都是从这一句推出来的。

## Core Principle

### 四条约束，一条比一条硬

| 约束 | 它的物理来源 | 违反的后果 | 逼出了什么 |
|---|---|---|---|
| **随机访问** | 光栅化决定 texel 的访问顺序，与存储顺序无关 | 单次取样退化成"解一大段" | **变长码出局**（RLE / 算术编码 / 块间预测） |
| **定长** | 地址必须能由 $(i,j)$ 直接算出 | 同上 | 块 = 固定 bit 数（BC7 是 128 bit / 4×4） |
| **解码成本 ∝ 取样次数 × 每像素 tap 数** | 三线性要 8 个 texel，各向异性 16× 要 128 个 | 成本随过滤等级爆炸 | 解码必须是**查表**级（几次访存 + 位运算） |
| **编码可以慢**（这一条是"给"） | 编码不在关键路径上 | —— | 离线 RDO、码本聚类、per-material 训练 |

**前三条是"拿"，第四条是"给"。** 而第四条被严重低估：**因为编码不在关键路径上，编码器可以比解码器贵一万倍**。Oodle Texture 的率失真优化、NV–NTC 的每个材质训一个模型、[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的"离线跑一遍完整 BC7 搜索再把判定存成 9 bit"——全部建立在这一条上。

> **判据一（选型第一问）**：**解码在不在关键路径上？**
> 在 ⇒ 只能问"每像素几次访存"；不在 ⇒ 问题变成"离线能算多准"。两条路线的全部分歧都是这一问的后果。

### "块内自足"比"压缩率"更能决定生死

1996 年 Beers 等人用矢量量化（VQ）：一张纹理 = 一个全局码本 + 一张索引图，解码是两次查表，比块截断编码还便宜。**它输了**，输给 1999 年的 S3TC——S3TC 把两个端点直接放在块里。

原因不是压缩率，是**部署**：

| | VQ | BTC 系（BCn） |
|---|---|---|
| 解码 | 查全局码本（可能不在 cache） | 只读这 128 bit |
| 换一张贴图 | 码本要重训 / 重发 | 直接换，无全局状态 |
| 并行 | 码本要被所有线程共享 | 块之间零依赖 |
| 压缩率 | 更高 | 略低 |

**"块内自足"同时买了三样：无全局状态、无锁、cache 友好。** 这三样在 GPU 上比 2 dB 值钱。

> **判据二**：一个格式的"块"是否自足，决定了它能不能被并行地、无状态地、按任意顺序地读。**共享的全局表（码本 / 解码器 / 调色板）是压缩率的来源，也是部署成本的来源。**

### 出货的纹理被压了两遍，而两遍的目标相反

这是本页最当代的一节，也是 2019 年以后所有新方法的分水岭。

```text
原始贴图（4K，8 通道，约 2.66 BPPC 无损）
   ↓ 第一次压缩：运行时格式（BCn / ASTC）——目标是【能被采样器读】
   ↓ 第二次压缩：分发编码器（Oodle Kraken / zstd）——目标是【盘上字节少】
GPU 显存（解压回 BCn，硬件解码）
```

- **第一层**只关心"这一块像不像"，块与块**互相独立**是它的设计前提（随机访问）。
- **第二层**只吃**冗余**，而块与块互相独立恰好意味着**没有冗余**。所以第二层的收益被第一层锁死（BCn 上通常只有 1.3–1.6×）。

这条反向耦合是结构性的：

> **一个表示的表达能力与它的可压缩性，是同一个旋钮的两端。**

[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的全部内容就是把这句话变成一个可以优化的问题：既然第二层只吃冗余，那就**在第一层里故意留下冗余**，并且只留在"参考图本来就没有信息"的地方（用原图梯度加权的 TV）。

> **判据三**：见到"我们压缩率更高"，先问**它在数哪一层**。数第一层（格式内率失真）和数两层合起来（盘上字节），可以得出结论相反。

### 一族四支，区别在"解压出来的东西是什么"

| 支 | 解压产物 | 代表 | 现状 |
|---|---|---|---|
| **块截断系**（端点 + 索引） | 一个块的 texel | BC1–BC7、ASTC、ETC、PVRTC | **Industry Adopted**，GPU 固定功能单元直接解 |
| **矢量量化系**（码本 + 索引） | 一个块的 texel（查表） | Beers 1996、色彩量化 | 已退出实时纹理（部署成本） |
| **神经系**（特征网格 + 解码器） | 整个材质的 texel 或 BCn 块 | NV–NTC、NTBC、BCF、[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression\|Ye 2026]] | **Prototype**，卡在部署与线程发散 |
| **超分系**（低分辨率 + 生成） | 更高分辨率的 texel（**推理出来的**） | God of War: Ragnarök（PS5）、MUJICA、PBR-SR | Early Production，仅在独占作品 |

**第四支要单独划线**：它吐出来的细节**不是原来的细节**，是模型编的。所以它承诺的不是"可逆压缩"，是"看起来像"。这条边界在 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的 Related Work 里被明确拒绝（"超分推断出的细节无法重现原始高分辨率纹理，且通道之间的不一致会影响渲染外观"）——**压缩可以承诺可逆，生成不能。**

## Prerequisites

- [[Texture Filtering]] —— 采样怎么发生、footprint 是什么。**没有这一页，就说不清"为什么定长块是必需的"**（三线性要 8 次独立取样）。
- [[Level of Detail]] —— mip 链。纹理压缩几乎从不压单层，总是压一条链。
- [[Budget Units]] —— "贴图尺寸"在预算表里记成**容量**。这一页要回答的是"容量那格能不能换成字节数"。
- [[GPU Architecture]] —— 访存合并、cache、warp 发散。VQ 输给 BCn 的真实原因在这里。

## Historical Evolution

```text
1979  Delp & Mitchell：块截断编码（BTC）
        · 一个块 = 两个端点 + 每 texel 1 bit
        · 【定长 / 块内自足 / 解码两次查表】—— 三条全中
  ↓
1984  Gray：矢量量化理论；1986 CCC 全彩化
  ↓
1996 ★ Beers / Agrawala / Chaddha：把四条判据写下来
        · 质量的口径从"贴图"改成"渲染画面"
        · 一条 mip 链共用码本（扩展码字）
        · 判据活下来，VQ 没活下来
  ↓
1999  S3TC（DXT1–5，DirectX 6）：块内自足胜出 ⇒ 十年的事实标准
  ↓
2009–2010  BC6H / BC7（Direct3D 11）：8 种模式、128 bit、分区与通道旋转
  ↓
2012  ASTC：块尺寸变成参数（4×4 ~ 12×12）
  ↓
2019± Oodle Texture（RDO）+ Oodle Kraken：【第二次压缩】正式进入管线
        · "编码可以慢"被用到极致
        · 但天花板仍被 BCn 的块结构钉住
  ↓
2023  NV–NTC：神经特征网格 + 小 MLP，联合压通道与 mip
  ↓
2024  NTBC（AMD，直出 BC1/BC4，加载期解压）/ BCF（Ubisoft，特征住进 BC6）
  ↓
2025  Belcour & Benyoub：特征放进 BC1 + cooperative vectors（过滤重新免费）
  ↓
2026 ★ "把解码搬出采样器"成为主流思路 ⇒ 块与块可以互相像 ⇒ 冗余变成可经营的资源
```

**一条三十年没被推翻的不变量**：**mip 链必须跨层共享压缩**。Beers 用扩展码字（一个索引选中 4×4 + 2×2 + 1×1 三层）；NV–NTC 与 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 用一组共享特征网格联合压 mip 0–3；Oodle 基线也是四层合起来压。**三次独立实现，同一个动作。**

## Important Papers

- [[Beers 1996 — Rendering from Compressed Textures|Beers 1996]] —— 判据出处。四条标准 + 三步查表 + 跨 mip 扩展码字。
- **Delp & Mitchell 1979** —— BTC，块截断编码的原始论文。（库外）
- **Knittel et al. 1996 / S3TC 1999** —— 工业答案：端点住在块里。（库外）
- **Nystad et al. 2012** —— ASTC，可变块尺寸。（库外）
- **Vaidyanathan et al. 2023** —— NV–NTC，神经压缩进入这条线。（库外）
- [[2026-11-11-Fujieda — Explicit LOD-Conditioned Anisotropic Filtering for Neural Texture Compression|Fujieda & Harada 2026]] —— **逐次采样解码路线上的过滤问题**：一个标量装不下一个椭圆，必须把 $(\text{LOD},\text{stretch},\text{rot})$ 三元组喂给解码器。
- [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye et al. 2026]] —— **流送期解码路线上的字节问题**：把第二层压缩写进目标函数。

> 这两篇合起来正好是"NTC 两条部署路线各一份当代答卷"。**判断一条 NTC 论文在解哪道题，先看它把解码器放在哪。**

## Related Concepts

- [[Texture Filtering]] —— **同一枚硬币的两面**：那一页问"这个像素该平均哪一块"，这一页问"那块数据长什么样才能被平均"。过滤的 tap 数直接乘进解码成本。
- [[Level of Detail]] —— mip 链是纹理侧 LOD；压缩必须跨层做，否则丢掉最大的一笔冗余。
- [[Budget Units]] —— "贴图尺寸 = 容量"那一格。这一页给它的新读法：容量不是 texel 数，是**字节数**，而字节数由两层压缩共同决定。
- [[Streaming]] —— 流式决定"何时搬"，压缩决定"搬多少"。**两者串联，不是并列的三选一**。
- [[Decoupling Geometry and Appearance]] —— 纹理被压进解码器之后，"分辨率"从资产属性变成解码器属性；再进一步，"字节数"也变成解码器属性。
- [[Perceptual Loss]] —— "误差该在哪里量"这条线：1996 说"在画面上量"，但至今主流仍按贴图 PSNR 报。
- [[GPU Architecture]] —— 随机访问这条约束的物理来源：warp 合并访存 + cache line。

## Technologies

- **BC7**（128 bit / 4×4，8 种模式）—— 当代 LDR 事实标准；它的"模式"字段后来变成了元数据缓存的抓手。
- **ASTC**（可变块尺寸）—— 移动端主导。
- **Oodle Texture + Kraken** —— 第一次把"下游无损压缩"当成编码目标；UE5 默认路径。
- **NV–NTC** —— 神经压缩的学术基准。
- **虚拟纹理（VT / SVT）** —— **页粒度**是它与纹理压缩的结构冲突点：压缩按材质，流送按 128×128 页。神经系的全局低分辨率层无法按页切片。

## Game Applications

| 场景 | 关心什么 | 结论 |
|---|---|---|
| **包体 / 首包 / 补丁** | 盘上字节（两层合起来） | Oodle 已是默认；神经系只在 0.2–0.6 BPPC 那一段更省 |
| **显存驻留** | BCn 字节数（解压后的） | 压缩只买常数倍，推不远——真正解决问题的是流式（见 [[Streaming]]） |
| **带宽** | 每次取样的 texel 数 | 与压缩率无关，与**格式的块结构**有关（BC7 的 16 字节块刚好一个 cache line 的四分之一） |
| **加载时间** | 解压 CPU/GPU 成本 | 定长格式近乎零；神经系要一次 MLP 前向（4K 一套约 1.2 ms） |
| **画质验收** | 在画面上量的误差 | 1996 就说了，至今没普遍执行 |

**一条可执行的决策规则**（来自 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的实测交叉点）：先定画质目标，再看落在哪一侧。**PSNR > 37.7 dB ⇒ Oodle BC7 仍赢；0.2–0.6 BPPC 这一段 ⇒ 神经压缩才开始划算。**

## Personal Knowledge

- **机制层 Easy**：BCn 是定长块、mip 链、随机访问、硬件解码。日常在用。
- **判据层 Normal（本页要立起来的三条）**：
  1. **解码在不在关键路径上**，决定整个设计空间。
  2. **块内自足 > 压缩率**：共享的全局表是压缩率的来源，也是部署成本的来源。
  3. **出货的纹理被压两遍，两遍目标相反**：表达能力与可压缩性是同一个旋钮的两端。
- **Hard 层**：率失真理论里"熵下界"与"感知失真"的形式关系（本库无页）；VQ 的率失真界（Gersho & Gray）。

## Learning Gap

1. **本库没有一份"BC7 八种模式"的原文**——所有关于模式 / 分区 / 通道旋转的细节都是二手（来自 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的转述）。要判断"元数据能压多小"，需要 BC7 规范本身。
2. **"在压缩域上做过滤"这条线只有两端**：1996 年的点采样、2026 年的解码器条件化（[[2026-11-11-Fujieda — Explicit LOD-Conditioned Anisotropic Filtering for Neural Texture Compression|AF-NTC]]）。中间那一大段（EWA 2001 / 硬件 AF 的 tap 串 / STF 的随机过滤）本库只有 [[Texture Filtering]] 页的二手转述。
3. **ASTC 零覆盖**。移动端的主导格式，一块都没有。
4. **虚拟纹理与压缩的接缝没有原文**：页粒度 vs 材质粒度，这个冲突在工程上天天撞，但没有一篇论文把它当主题。
5. **"按画面覆盖率选压缩档"没有任何实测**：1996 提出"质量该在画面上量"，[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 仍按贴图 PSNR 报。**这条 30 年的缺口今天仍然是缺口。**

## Next Step

- 短期：把 [[Texture Filtering]] 的"支付方式"那张表与本页的"消费点"表对齐——两页在讲同一件事的两个侧面，应该互相指。
- 中期：等一篇把 **VT 页粒度 × 神经压缩** 正面处理的论文（本页 Learning Gap #4）。若出现，本页要新增一整节。
- 长期：BC7 规范 / ASTC 规范入库（Gap #1、#3），把"格式内部长什么样"从二手变成一手。
