---
type: concept
user_level: Normal
aliases: ["Multiresolution Hash Encoding", "Hash Encoding", "Hash Grid Encoding", "哈希网格", "多分辨率哈希编码", "多分辨率哈希网格", "空间哈希编码", "可训哈希特征表"]
prerequisites: ["[[Radiance Fields]]", "多线性插值（bilinear / trilinear / d-linear）", "MLP 与反向传播", "哈希表 / 空间哈希"]
first_introduced: "Müller, Evans, Schied & Keller 2022（Instant-NGP，ACM TOG 41(4) Art. 102 / SIGGRAPH 2022）；空间哈希函数取自 Teschner et al. 2003"
---

# Multiresolution Hash Encoding

> **一句话**：把「网络输入坐标的高频细节」存进 **$L$ 层可训的特征向量表**（粗层是密网格、细层是哈希表），查询时各层查表 → $d$-线性插值 → **拼接** → 送进一个小 MLP。**哈希冲突不处理**：碰撞的梯度平均，**大梯度占主导** ⇒ 容量自动流向重要区域；**不做任何结构更新**（没有剪枝 / 分裂 / 合并），查表 $O(1)$、无控制流。
>
> **它不是「哈希表压缩」，是「用显存换 FLOPs 的输入编码」**：总参数 $O(T)$ 可以很大（百万级），但每个样本只更新 $2^d$ 个角点 × $F$ 个参数（3D 时 8 个），所以每步计算与带宽远小于「整个 MLP 都更新」。

![[Research/Files/Pictures/Müller 2022 — 图3 多分辨率哈希编码五步示意.png]]
**读图**：2D 示意（$L=2,\ b=1.5$）：**(1)** 坐标 $x$ 在 $L$ 个分辨率层级找周围体素，把整数角点哈希成索引；**(2)** 用索引在每层表 $\theta_l$（$T$ 项 × $F$ 维）查特征；**(3)** 按相对位置 $w_l$ 做 $d$-线性插值；**(4)** 各层向量 + 辅助输入 $\xi$ 拼成 $y\in\mathbb{R}^{LF+E}$；**(5)** 小 MLP $m(y;\Phi)$ 输出。反传时梯度穿过 MLP、拼接、插值，**累加在被查到的表项上**。（Fig. 3，Müller et al. 2022）

## Definition

### ① 分辨率层次（几何级数）

给定 $L$ 层、最粗 $N_{\min}$、最细 $N_{\max}$：

$$
N_l:=\left\lfloor N_{\min}\cdot b^l\right\rfloor,\qquad
b:=\exp\!\left(\frac{\ln N_{\max}-\ln N_{\min}}{L-1}\right),\qquad l=0,\ldots,L-1 .
$$

每层 $l$ 有一个**固定大小 $\le T$ 的表** $\theta_l\in\mathbb{R}^{T\times F}$（每项 $F$ 维特征向量）；总编码参数 $\le T\cdot L\cdot F$。

### ② 查表：粗层 1:1、细层空间哈希

把坐标缩放到第 $l$ 层 $x_l:=x\cdot N_l$，$\lfloor x_l\rfloor,\lceil x_l\rceil$ 围出 $2^d$ 个整数角点：

- **粗层**（$(N_l+1)^d\le T$）：角点**一一对应**数组下标（等于一张稠密网格）；
- **细层**：用**空间哈希**索引：
  $$
  h(x)=\left(\bigoplus_{i=1}^{d}x_i\,\pi_i\right)\bmod T ,
  $$
  $\oplus$ 为位异或；论文取 $\pi_1:=1$（缓存相干性更好），$\pi_2=2\,654\,435\,761$，$\pi_3=805\,459\,861$（只需置换 $d-1$ 维即可伪独立）。

### ③ 插值、拼接与输出

- 每个角点取 $F$ 维特征，按 $w_l:=x_l-\lfloor x_l\rfloor$ 做 **$d$-线性插值**，每层得一个 $F$ 维向量；
- 把 $L$ 层结果与辅助输入 $\xi\in\mathbb{R}^E$（视角、纹理等）**拼接**（concatenation，**不是求和**）成
  $$
  y=\mathrm{enc}(x;\theta)\in\mathbb{R}^{L\cdot F+E};
  $$
- 送入小 MLP $m(y;\Phi)$。**编码参数 $\theta$ 与网络权重 $\Phi$ 联合用 SGD / Adam 优化**。

### ④ 默认超参（原文 Table 1）

| 参数 | 符号 | 值 | 备注 |
|---|---|---|---|
| 层数 | $L$ | 16 | 跨任务通用 |
| 每层表项数（哈希表大小） | $T$ | $2^{14}$–$2^{24}$ | **要按任务调的旋钮**（质量 / 显存 / 速度） |
| 每项特征维数 | $F$ | 2 | 成本–质量甜点（Fig 5） |
| 最粗分辨率 | $N_{\min}$ | 16 | |
| 最细分辨率 | $N_{\max}$ | 512–524288 | **要按任务调的旋钮**（匹配数据最细细节） |
| 分辨率增长因子 | $b$ | $[1.26,2]$ | 由 $N_{\min},N_{\max},L$ 定 |

## Core Principle

### ① 为什么快：容量在表里，计算在「少数表项」上

- **参数化编码的老思想**：在辅助结构里放额外可训参数（网格 / 树），查表 + 插值，用显存换小 MLP；
- **哈希版的新意**：① 表是**扁平数组**，$O(1)$ 索引、**无控制流、无指针追踪**，完全可以并行，适合 GPU；② 每个样本只更新被查到的那 $2^d$ 个角点（3D 时 8 个）× $F$ 个数，更新量与「总参数 / MLP 宽度」无关；③ **多层几何级数**让低频由粗层、高频由细层承担，小 MLP 只需组合与消歧；
- **实测**：与频率编码总参数相近的 $T=2^{14}$ 配置训练**快 8 倍以上**；同实现下 Hash 5 s 的质量超过 Frequency 5 min（见 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP 2022]] Table 2，哈希编码 + 小 MLP 合计贡献 20–60×）。

### ② 为什么可以不处理冲突：梯度平均 = 自动分配容量

- 细层里多个空间角点映到同一个表项 ⇒ **它们的梯度在反向时直接相加 / 平均**；
- 对 loss 影响最大的那些梯度（最相关、最需要细节的位置）**自然占主导** ⇒ 哈希表**自动把容量给稀疏的重要区域**——这就是「自适应」，但**没有任何结构修改**（没有剪枝、分裂、合并、细分）；
- **冲突由多层 + MLP 消歧**：粗层给全局低频上下文、相对位置 $w_l$ 不同、MLP 再把 $L$ 层结果组合成一致的场；
- **代价（同样重要）**：残留的冲突表现为**细小的颗粒状微结构**（SDF 表面最明显，见原文 Fig 7 / Fig 1），**不会随训练时长消失**；用线性层替掉 MLP 直接看 —— 线性层只便宜 15%，但高光细节差、冲突噪声明显（原文 Fig 11）——**MLP 的「组合 / 消歧」是必要的**。

### ③ 为什么实现细节算「原理」的一部分

- **half 条目 + FP32 主副本**：表用 2 字节 / 项的 half 存，另维护一份 FP32 主参数做稳定更新；
- **逐层流式求值**：一批输入先查完第 0 层、再查第 1 层…… 任意时刻缓存只需放少数几层 → 对 $T$ 的适应性好；
- **L2 悬崖**：单层表大小 $2\cdot T\cdot F$ 超过 L2（论文的 RTX 3090 是 6 MB，判据 $2TF>6\cdot2^{20}$）后性能显著下滑 —— 实测 $T\le 2^{19}$ 基本不降，再往上掉速（Fig 4）；所以 **$T$ 是「质量 / 显存 / 速度」三向旋钮**；
- **$F=2$**：小 $F$ 有利缓存局部性；大 $F$ 有利 $F$-宽向量加载 —— 扫描结果 $F=2$ 最佳；**$L=16$** 饱和（$L=32$ 收益小）。

### ④ 与邻居的对照（一张表）

| 编码 | 自适应靠什么 | 结构更新 | GPU 友好 | 代表 |
|---|---|---|---|---|
| 频率编码（sin/cos、Fourier） | 无（固定频带） | 无 | 是 | NeRF 2020、Tancik 2020、mip-NeRF 2021 |
| one-blob | 无（单尺度） | 无 | 是 | Müller 2019（本文 NRC 的辅助维度编码） |
| 稠密网格（单 / 多分辨率） | 训练本身 | 无 | 是 | 参数随 $N^d$ 爆炸 |
| 八叉树 / 树特征（NGLOD、ACORN、NSVF） | 剪枝 / 细分 / 自适应划分 | **有** | 树遍历、指针追踪贵 | NGLOD 2021、ACORN 2021 |
| **多分辨率哈希（本文）** | **碰撞梯度平均 + 多层 + MLP** | **无** | **$O(1)$ 无控制流** | Instant-NGP 2022 |
| 四面体插值 / 自适应网格 | 换插值 + 细分（减少跨区耦合） | 部分有 | 是 | [[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields\|TetraCoder 2026]] |

### ⑤ 它不管什么

- **只面向低维空间坐标（2D / 3D）**；视角方向、材质等高维辅助量走别的编码（球谐 / one-blob）；
- **生成式场景不直接适用**：特征被打散在不规则表项里，不能像规则网格那样让 CNN / StyleGAN 填；
- **梯度不保证高阶光滑**：附录 A 给了 smoothstep 选项（可让 SDF 法线连续），但结果都没用（质量略降）。

## Prerequisites

- [[Radiance Fields]]：为什么需要「位置 → 场」的查询、NeRF 的体渲染；
- 双线性 / 三线性 / $d$-线性插值、梯度如何穿过插值（加权把梯度送回角点）；
- MLP 反向传播与 Adam（含二阶矩、稀疏梯度）；
- 哈希表、位异或、素数取模；GPU 缓存与 coalesced access（见 [[GPU Architecture]]）。

## Historical Evolution

```text
2003  Teschner et al.      空间哈希 h(x) 用于碰撞检测的哈希表索引（公式来源）
2019  one-blob（Müller）    连续 one-hot、单尺度（本库外）
2020  NeRF（Mildenhall）    频率位置编码 + 8×256 MLP：hours（本库）
2020  NSVF                  稀疏体素 + 树（本库外）
2021  mip-NeRF / ACORN     锥积分 / 树细分 + 自适应坐标网络（36.9h gigapixel）
2021  NGLOD                 八叉树 + 可训特征向量（无冲突版本，b=2）
2021  NRC（Müller）         在线神经辐射缓存；triangle-wave 编码
2021  tiny-cuda-nn          全融合 MLP — 速度的另一半
  ↓
2022  ★ Multiresolution Hash Encoding（Instant-NGP，TOG 41(4) Art.102 / SIGGRAPH 2022）
        · L=16、F=2、T=2^14..2^24；粗层 1:1 / 细层 hash；插值 + 拼接 → 小 MLP
        · 零结构更新；冲突梯度平均（大梯度主导）+ MLP 消歧；half + FP32 主副本
        · NeRF 合成集 5 s 29.26 / 15 s 31.41 / 5 min 33.18 dB；gigapixel 2.5 min ≈ ACORN 36.9 h
        · NRC 133 vs 147 FPS；SDF IoU≈NGLOD 但表面颗粒；T>2^19 过 L2 悬崖
  ↓
2022+ instant-ngp / tiny-cuda-nn 扩散；NeuS2 等实时神经场沿用（本库外）
2026  TetraCoder（本库）    三线性 + 哈希碰撞跨区耦合 → 四面体插值 + 自适应细分
2026  GS 压缩（HAC / ContextGS，本库经 SplatTok 转述）  哈希网格当上下文模型
2026  神经纹理压缩（Ye 2026，本库）                        可训特征网格 → 可压缩的特征网格
```

**没变的一句**：**「把表示高频细节的容量放到哪」** —— MLP 权重里（大网络、慢）→ 可训特征网格（参数爆炸）→ 树（结构维护 / GPU 不友好）→ **哈希表（$O(1)$、无结构、让梯度分配容量）**。

## Important Papers

- [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Müller et al. 2022 — Instant-NGP]] —— **定义者 / 本文主篇**：编码 + 实现 + 四任务证据 + 归因实验。
- [[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|Mildenhall et al. 2020 — NeRF]] —— 频率位置编码的代表；「Ours: Frequency」的对照来源。
- [[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields|Della Pietra et al. 2026 — TetraCoder]] —— 后继批评：三线性哈希网格的碰撞让远处区域互相耦合；四面体插值 + 自适应细分。
- [[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|Pentapati et al. 2026 — SplatTok]] —— 记录 HAC / HAC++ / ContextGS 用**哈希网格上下文模型**压 GS（哈希表从「输入编码」变成「概率模型」）。
- [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye et al. 2026 — Byte-Compressible Feature Grids]] —— 可训特征网格在神经纹理压缩里的延伸。

## Related Concepts

- [[Radiance Fields]] —— 它服务的第一个大对象（NeRF）；「哈希网格 + 小网络」被列为第三种存储形态。
- [[Neural Rendering]] —— 训练时间从 hours 到秒 / 分钟，使神经渲染的**迭代循环**可用。
- [[Sparse Volumetric Representation]] —— 对照：稀疏体素 / VDB 的树与块 vs 哈希表的扁平静态数组（前者要结构维护、后者要处理冲突）。
- [[GPU Architecture]] —— 逐层流式、$T>2^{19}$ 的 L2 悬崖、$O(1)$ 无控制流：哈希编码的「性能部分」都在这一页的词汇里。
- [[Spherical Harmonics]] —— NeRF 里视角方向的辅助编码（前 16 个系数）。
- [[Texture Compression]] —— 可训特征网格 → 压缩（特征网格压缩的鼻祖关系）。
- [[Gaussian Splatting]] —— 3DGS 本身不用哈希编码（显式高斯），但 GS 压缩的上下文模型（HAC 系）用了哈希网格；两条线在 2026 年交叉。
- [[Level of Detail]] —— 多分辨率层次与 LOD 的思想同源（粗层 / 细层按尺度分工），但这里的层级是**学出来的特征**而非几何细节层级。

## Technologies

- **tiny-cuda-nn**（`nvlabs/tiny-cuda-nn`）—— 全融合 MLP + 哈希编码的 CUDA 实现（官方称比朴素 Python 快 ~10×，提供 PyTorch 绑定）。
- **instant-ngp**（`nvlabs/instant-ngp`）—— 参考实现（gigapixel / SDF / NRC / NeRF 四任务）；本文结果均出自它。
- **后续生态**（本库外，记名）：NeuS2、nerfstudio 等神经场工具链沿用或提供 tcnn 哈希编码后端；TetraCoder 等研究以它为基线。

## Game Applications

| 用途 | 它能给什么 | 边界 / 冷水 |
|---|---|---|
| **实景数字化 / 神经场内容预览** | 训练秒级–分钟级 ⇒ 采集 / 调参循环第一次可交互；NeRF 从「演示」走向工具 | 训练仍要 NVIDIA GPU + 融合 kernel；光照 baked-in，改光要重训（见 [[Radiance Fields]]） |
| **神经全局光照的在线缓存（NRC）** | 1080p 133 FPS、0.7 ms 编码开销（训练 + 推理都在内）——「每帧在线学一个辐射缓存」在算力上成立 | 研究系统；只在间接光首 bounce 上验证；不是可发布 GI 方案 |
| **神经 SDF 表示** | 处处有定义、可离面采样（软阴影 / AO）、适合做距离 / 碰撞查询的研究原型 | 表面颗粒（冲突残留）；训练数据要 BVH + stab ray 合成；生产网格仍走显式 / 经典重建 |
| **特征网格压缩 / 神经纹理** | 「可训表」可以直接当压缩对象（库内 Ye 2026 的 feature grid 线） | 游戏运行时通常要解码 / 蒸馏 / 烘焙，不能直接跑融合 CUDA 查表 |
| **GS 压缩的上下文模型** | 空间哈希表给 GS 属性做条件概率（HAC / ContextGS） | 同「哈希」不同用途：那边是熵模型的上下文，不是输入编码 |

**不是运行时图形算法**：它是**离线训练 / 表示层**工具；进游戏前要蒸馏、烘焙或转成显式表示。

## Personal Knowledge

`Normal`。

**Easy 入口**：哈希表、三线性插值、MLP 反向传播、显存 / 缓存 —— 做图形的人都有直觉。

**Normal 的核心三条**：

1. **定义**：$L=16$ 层、$\le T$ 项、$F=2$ 维的特征表；粗层密排（$(N_l+1)^d\le T$）、细层 $h(x)=(\bigoplus_i x_i\pi_i)\bmod T$；$d$-线性插值 → **拼接**（非求和）+ $\xi$ → 小 MLP；**只调 $T$ 与 $N_{\max}$**。
2. **冲突**：**不处理** —— 碰撞梯度平均、大梯度主导 ⇒ 自动把容量给稀疏重要区域；多层 + MLP 消歧；残留是 SDF 表面**颗粒**（Fig 7）。**没有结构更新**。
3. **速度（两半）**：编码半 —— 每样本只更新 $2^d\cdot F$ 个数（3D 时 8×2），不是整个 MLP；实现半 —— half 条目 + FP32 主副本、**逐层流式**、全融合 CUDA；$T>2^{19}$ 过 6 MB L2 悬崖（$2TF>6\cdot2^{20}$）；同实现频率编码 5 min 30.06 dB ⇒ 哈希编码贡献 **20–60×**。

**Hard**：

- 为什么「碰撞梯度平均」能当容量分配机制（直觉：大梯度主导；失败边界：冲突太密 / 细节太细 ⇒ 颗粒）；
- $2TF>6\cdot2^{20}$ 的推算与「逐层流式把缓存压力降到常数层」的机制；
- 拼接 vs 求和的取舍（$LF\to F$ 的信息瓶颈 vs 各层独立并行）；
- 为什么 $F=2$、$L=16$ 跨任务最优；$b\in[1.26,2]$ 的几何级数从何而来（$N_l$ 必须覆盖从 $16$ 到 $N_{\max}$ 的所有尺度）；
- 附录 A 的 smoothstep 为什么能提光滑度、为什么作者没用。

## Learning Gap

1. **没有亲手实现过一个 2D 哈希编码**：库内还没有一次 numpy / PyTorch 小实验（$L=4$、$T$ 很小、$F=2$、2 层 MLP 拟合一张图），没亲眼见过「$T$ 改小 ⇒ 冲突颗粒」。
2. **碰撞分析只有定性**：论文说「大梯度主导、MLP 消歧」，但没有给出冲突率 / 梯度方差 / 颗粒幅度之间的定量关系；库内也没有别的推导。
3. **NGLOD / ACORN 原文未读**（本库外）：NGLOD 的「无冲突版本」只在本文的对照里见过；ACORN 的 36.9 h 数字是转引。
4. **$F=2$ 与「$F$-宽向量加载」的硬件细节**：没有在具体架构上验证（不同 GPU 的最优 $F$ 可能不同，论文也说「取决于 GPU 架构」）。
5. **2026 的后续**：TetraCoder 的「四面体插值」、HAC 的「哈希上下文模型」目前只从库内笔记转述，没读原文。

## Next Step

1. **（30 分钟，最便宜）2D numpy/PyTorch toy**：用 $L=4$ 层、$T=16$ 与 $T=64$、$F=2$，拟合一张 256×256 的细节图；看 ① $T$ 小 ⇒ 冲突颗粒；② 去掉 MLP（线性层）质量掉多少；③ 把层数从 4 加到 8 的收益。把「冲突 = 细颗粒」亲眼看一次。
2. **（20 分钟）手推 $T$ 悬崖**：用 $2TF$ 算单层表字节数（half），对 RTX 3090 的 6 MB L2 与今天手边 GPU 的 L2 各算一遍「$T_{\text{cliff}}$」，解释为什么实测是 $2^{19}$ 附近而不是恰好 $2^{20}$。
3. **（可选）读 NGLOD / ACORN 的摘要与核心图**（本库外）—— 把「无冲突树版本」与「四面体版本」放进同一张对照表。
4. **（待办）读 TetraCoder 原文的哈希碰撞耦合一节**：它说「远处区域互相耦合」的具体例子（库内 2026-11-17 笔记是二手转述），补齐本页 ⑤。

## Notes

- **建页依据（2026-12-22）**：建页前 `grep -rilE "hash grid|hash encoding|hash table|哈希网格|哈希编码|多分辨率哈希|空间哈希" --include="*.md"` 命中 **24 个文件**（其中 `Concepts/` **8 页**全是顺带提及：[[Gaussian Splatting]]、[[Radiance Fields]]、[[Radiant Foam]]、[[Sparse Volumetric Representation]]、[[Mesh Parameterization]]、[[Cloth Simulation]]、[[Self-Intersection]]、[[Symmetric Dirichlet Energy]]），而 `ls Concepts/ | grep -i hash` **为空**；`Instant-NGP` 记名 **6 个文件 12 处**（建页前）；[[Radiance Fields]] 的 Personal Knowledge 明写「不能说清……哈希网格的冲突分析」——**词一直在用、页没有**（与 12-16 Maximal Coupling / 12-21 Screened Poisson 同型）。今日同时入库 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP 2022]] 作为承载原文。
- **本页是第 101 个概念页**（12-15 第 95 [[Surface Reconstruction]]、12-16 第 96 [[Maximal Coupling]]、12-17 第 97 [[Projective Normal Field]]、12-18 第 98 [[Material Point Method]]、12-19 第 99 [[Symmetric Dirichlet Energy]]、12-21 第 100 [[Screened Poisson Equation]]、**12-22 第 101 本页**）。
- **命名**：主名 `Multiresolution Hash Encoding`（原文 §3 的正式名，也是 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|论文标题]]里的词）；aliases 收「哈希网格 / Hash Grid Encoding / 多分辨率哈希编码 / 空间哈希编码」；**不叫「哈希表」**（太泛，会与数据结构课上的通用哈希表、以及 GS 压缩里的上下文哈希表混）。
- **口径提醒**：① 论文的「hash table size $T$」是**每层**表项数，不是总参数；总参数 $\le T\cdot L\cdot F$（$L=16,F=2$）；② 粗层不是哈希，是**密网格**（$(N_l+1)^d\le T$ 时 1:1）；③ 插值权重 $w_l=x_l-\lfloor x_l\rfloor$，**不是**对 $x$ 的；④ 哈希函数里 $\pi_1=1$（只置换 $d-1$ 维）；⑤ SDF 的 IoU 数字是「在 1.28 亿个点上看 SDF 符号是否一致」；⑥ 「20–60×」是**哈希编码 + 小 MLP** 的贡献，不是「哈希 vs 一切」。
- **今日两个「Instant」的对照（2026-12-22）**：[[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP 2022]]（**训练从天到秒 / 分钟**）与 [[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|InstantGS 2026]]（**训练从分钟到亚秒**）相隔四年：前者把每个样本的工作从「更新整个 MLP」换成「$2^d$ 次查表」；后者把每次迭代的工作从「几十次 kernel 启动 + 同步」换成「一张 CUDA graph」——**同一种『把时间账逐项写出来』的工程唯物主义**。
- **图的选择**：嵌 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Instant-NGP]] 的 Fig. 3（五步示意）——它是本概念唯一需要的一手图；其余六张图在论文页 [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Müller 2022]] 的 Visualization 节。
- **未建页的邻居（记名）**：ACORN、NGLOD、NSVF、one-blob、tiny-cuda-nn、NeuS2、HAC / HAC++ / ContextGS、Tancik 2020（Fourier features）、Teschner 2003（空间哈希）。
