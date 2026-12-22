---
type: paper
title: "Instant Neural Graphics Primitives with a Multiresolution Hash Encoding"
authors: ["Thomas Müller", "Alex Evans", "Christoph Schied", "Alexander Keller"]
year: 2022
published: "2022-07"
venue: "ACM Transactions on Graphics 41(4), Article 102, 15 pages（SIGGRAPH 2022）；arXiv:2201.05989v2"
url: "https://arxiv.org/abs/2201.05989"
doi: "10.1145/3528223.3530127"
code: "https://github.com/nvlabs/instant-ngp"
project_page: "https://nvlabs.github.io/instant-ngp"
category: ["neural-rendering", "radiance-fields", "neural-graphics-primitives", "input-encoding", "hash-encoding", "gpu"]
importance: A
historical_importance: 5
game_relevance: 3
production_readiness: "Industry Adopted（instant-ngp / tiny-cuda-nn 开源并被大量后续工作复用；但它是训练 / 表示层的表示工具，非游戏运行时组件）"
user_level: Normal
status: unread
aliases: ["Instant-NGP", "InstantNGP", "Instant NGP", "多分辨率哈希编码", "Multiresolution Hash Encoding", "Instant Neural Graphics Primitives"]
tags: [neural-rendering, radiance-fields, hash-encoding, gpu, real-time]
---

# Müller et al. — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding (2022)

## TL;DR

**把「一大块 MLP 的权重」换成一叠**可训的多分辨率哈希特征表**：坐标在 $L=16$ 个层级上各查 $F=2$ 维特征、做 $d$-线性插值、**拼接**（不是求和）后送进一个 2 隐藏层 ×64 的小 MLP。粗层 1:1 密排、细层用空间哈希 $h(x)=(\bigoplus_i x_i\pi_i)\bmod T$；**不处理哈希冲突、不做任何结构更新** —— 冲突的梯度在反向时自然平均，**最影响 loss 的大梯度占主导**，多层结构与后面的 MLP 负责消歧。**

- **一句话洞察**：**「编码器可以比网络更会学」** —— 每个样本只更新 $2^d$ 个角点的特征向量（$d=3$ 时 8 个），而不是整个 MLP 的全部权重；参数存进表里（用显存换 FLOPs），小网络因此训得动、也训得快。
- **数字（NeRF 合成集，单卡 RTX 3090）**：**1 s 21.20 / 5 s 29.26 / 15 s 31.41 / 1 min 32.64 / 5 min 33.18 dB**（NeRF ~hours 31.01、NSVF 31.74、mip-NeRF 33.09）；同一套实现把哈希换成频率编码（MLP 放大约 3 倍）**5 min 只有 30.06 dB** ⇒ 论文归因：**哈希编码 + 小 MLP 贡献 20–60×**（每步 ~6 ms vs ~30 ms）。gigapixel：ACORN 36.9 h 的 38.59 dB，**本文 $T=2^{24}$ 用 2.5 min 达到同值、4 min 峰值 41.9 dB**；NRC：**133 FPS vs 三角形波 147 FPS**（0.7 ms 开销含在线训练 + 推理）；SDF：IoU 与 NGLOD 接近（$\sim0.97$–$0.99$ vs $0.98$–$1.0$），但表面有**颗粒状微结构**（归因于哈希冲突）。
- **工程三件事**：全融合 CUDA kernel（tiny-cuda-nn）；哈希表条目 **half 精度（2 B）+ FP32 主副本**；**逐层流式查表**（先所有输入查第 0 层、再第 1 层……）—— 只要 $T\le 2^{19}$ 性能基本不降，再往上越过 **6 MB L2 的悬崖**（$2TF>6\cdot2^{20}$，Fig. 4）。
- **超参只有两个要调**：$T$（质量 / 显存 / 速度的权衡）与 $N_{\max}$（匹配数据的最细细节）；其余（$L=16$、$F=2$、$N_{\min}=16$、$b\in[1.26,2]$）一套通用，四类任务（Gigapixel / SDF / NRC / NeRF）共用同一实现。

![[Research/Files/Pictures/Müller 2022 — 图1 四类神经图形原语秒级训练对照.png]]
**读图**：同一套编码 / 实现，四类任务（行：Gigapixel 图像、SDF、神经辐射缓存 NRC、NeRF）在各训练时长下的结果。左两列是整体（1 s / 15 s），右侧红框放大是 1 s / 15 s / 60 s 与 reference —— **1 s 已有可辨结构，15–60 s 与参考几乎不可分**；超参会按任务只改 $T$ 和 $N_{\max}$，编码实现不变。（Fig. 1，Müller et al. 2022）

## Problem

**神经图形原语（把图像 / 形状 / 光场表示成 MLP）的共同瓶颈不是网络表达能力，而是「训练与求值太贵」。** 一个 8 层 ×256 的 NeRF MLP 要几十万步、几个小时；每步要把**每个权重**都更新一遍。

**输入编码（input encoding）是把小网络榨出高频细节的关键**（把坐标映到更高维空间）：

- **非参数编码**：频率编码（NeRF 的 sin/cos 位置编码；Tancik 等的随机 Fourier 特征；mip-NeRF 的锥积分）效率高但**固定**、容量有限；one-blob（Müller 2019）在连续域更准但**单尺度**；
- **参数化编码**：在辅助数据结构里放**额外的可训参数**（稠密网格 / 树 / 体素），查询时查表 + 插值 —— 用显存换更小的 MLP，但已有方法靠**启发式结构修改**（剪枝、分裂、合并）来适应数据：训练复杂、任务专用，而且**在 GPU 上控制流与指针追踪很贵**（树遍历导致执行分歧与串行访存）。

**本文要的东西**：一种**任务无关**的、**无需结构更新**的、**$O(1)$ 且无控制流**的可训输入编码；它要自适应（把细节预算自动放在最需要的地方）、要在 GPU 上真正快，还要在四类完全不同的任务上共用。

**目标函数（没有变）**：和 NeRF 一样，给定图像与相机位姿（或 SDF 的采样数据 / NRC 的路径追踪数据 / gigapixel 的像素），用随机梯度下降联合优化编码参数 $\theta$ 与网络权重 $\Phi$，最小化重建误差。

## Historical Context

- **2003 Teschner et al.**：空间哈希 $h(x)$ 用来做碰撞检测的哈希表索引 —— **哈希公式本身是借的**，本文的新意是把「空间哈希」放进**多分辨率的可训特征表**里。
- **2019–2020 输入编码前史**：one-blob（Müller 2019/2020，连续 one-hot、单尺度）；SRN / DeepVoxels / NV（连续函数表示场景的第一次浪潮）。
- **2020 [[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|NeRF（Mildenhall et al. 2020）]]**：5D 函数 + 体渲染 + **位置编码（频率编码）** + 分层采样四件套；但训练要 hours。**本文 Table 2 的核心对手 / 归因对象**。
- **2020 NSVF（Liu et al.）**：稀疏体素场 + 树；**2021 mip-NeRF**：把位置编码换成锥积分（抗锯齿）；**2021 NRC（Müller et al. 2021）**：在线训练 5D 光场缓存（本文的应用之一，也是 triangle-wave 编码的对照）；**2021 ACORN（Martel et al.）**：自适应坐标网络 + 树细分，**36.9 h 50M 参数**学 gigapixel；**2021 NGLOD（Takikawa et al.）**：八叉树 + 可训特征向量，SDF 的高质量对照 —— 它是本方法的「**无冲突版本**」（固定增长因子 $b=2$、只在贴近表面的八叉树格子里有定义）。
- **2021 tiny-cuda-nn（Müller）**：全融合 MLP 的 CUDA 框架 —— 本文速度的另一半（官方已说明：哈希编码 + 融合 kernel 一起）。
- **本文（2022-01-16 arXiv v1 / 2022-05-04 v2；ACM TOG 41(4) Art. 102，SIGGRAPH 2022）**：NVIDIA 团队；`nvlabs/instant-ngp` / `nvlabs/tiny-cuda-nn` 开源。此后成为神经场训练的默认基础设施之一（NeuS2 等后续工作沿用其 encoding / 加速）。
- **本库的接点**：[[Radiance Fields]] 的时间线把 2022 记为「场 + 哈希网格：训练从天到分钟」；[[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields|TetraCoder 2026]] 批评它的三线性插值与碰撞耦合；[[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|SplatTok 2026]] 记录 GS 压缩里的 HAC 系列拿哈希网格做**上下文模型**。

## Previous Work

| 编码 / 结构 | 代表 | 自适应方式 | 表达力 / 瓶颈 | 与本文的关系 |
|---|---|---|---|---|
| 无编码 | 纯 MLP（DeepSDF 式） | 无 | 光滑、难学高频 | Fig 2(a) 的基线（18.56 dB） |
| 频率编码（非参数） | NeRF、Tancik 2020、mip-NeRF 2021 | 无（固定频带） | 细节靠大 MLP 与多频带，慢 | **Based On 的对照**：本文的「Ours: Frequency」证明差距 20–60× |
| one-blob（非参数） | Müller 2019 | 无（单尺度） | 有界域更准，但单尺度 | NRC 里辅助维度的编码（$\xi$） |
| 稠密网格（单 / 多分辨率） | Liu et al. 2020、Müller 2021 等 | 靠训练 | 参数随分辨率 $N^d$ 爆炸（Fig 2(c) 33.6M） | **参数化的直系前辈**；多分辨率稠密网格 Fig 2(d) 23.62 dB |
| 层次树 / 体素 | NSVF 2020、**NGLOD 2021**、ACORN 2021 | 靠剪枝 / 分裂 / 细分（结构更新） | 非表面区域未定义 / 指针追踪 / 树遍历在 GPU 上贵 | **Contrasts**：本文「无结构更新」；NGLOD 是无冲突的 $b=2$ 特例 |
| **本文：多分辨率哈希表** | **Instant-NGP 2022** | **靠梯度（冲突平均）+ MLP 消歧** | $O(T)$ 参数、$O(1)$ 无控制流查表；SDF 表面有颗粒 | — |

## Core Idea

### ① 编码：$L$ 层特征表，几何级数分辨率，粗层密排、细层哈希（§3，式 2–4）

给定小 MLP $m(y;\Phi)$，要构造输入编码 $y=\mathrm{enc}(x;\theta)$（$\theta$ 也**可训**）：

1. **分辨率层次**：$L$ 层，分辨率按几何级数增长
   $$
   N_l:=\left\lfloor N_{\min}\cdot b^l\right\rfloor,\qquad
   b:=\exp\!\left(\frac{\ln N_{\max}-\ln N_{\min}}{L-1}\right),\qquad l=0,\dots,L-1 .
   $$
   每层 $l$ 有一个**固定大小 $\le T$ 的特征向量表** $\theta_l\in\mathbb{R}^{T\times F}$；总编码参数 $O(T)$、上界 $T\cdot L\cdot F$（典型 $T\cdot 16\cdot 2$）。
2. **查表**：把坐标缩放到第 $l$ 层 $x_l:=x\cdot N_l$，上下取整得 $\lfloor x_l\rfloor,\lceil x_l\rceil$ 围成 $2^d$ 个整数角点。粗层若 $(N_l+1)^d\le T$（稠密网格本身不大）则角点**一一对应**数组下标；细层用**空间哈希**
   $$
   h(x)=\left(\bigoplus_{i=1}^{d}x_i\pi_i\right)\bmod T ,
   $$
   其中 $\oplus$ 是位异或，$\pi_i$ 是大的唯一素数。论文取 $\pi_1:=1$（更好的缓存相干性），$\pi_2=2\,654\,435\,761$，$\pi_3=805\,459\,861$ —— 只需置换 $d-1$ 个维度即可（伪）独立。
3. **插值**：角点特征按相对位置 $w_l:=x_l-\lfloor x_l\rfloor$ 做 **$d$-线性插值**，得每层一个 $F$ 维向量。
4. **拼接**：把 $L$ 层的插值结果与辅助输入 $\xi\in\mathbb{R}^E$（如视角方向、纹理）**拼接**（concatenate，**不是求和**）成 $y\in\mathbb{R}^{LF+E}$，送入 MLP。

**典型超参（Table 1）**：$L=16$；$T=2^{14}$–$2^{24}$；$F=2$；$N_{\min}=16$；$N_{\max}=512$–$524288$；$b\in[1.26,2]$。**只有 $T$ 与 $N_{\max}$ 需要按任务调**。

> 为什么是**拼接而非求和**（§6）：① 各分辨率可以**完全并行**地独立查表 / 插值；② 求和会把 $LF$ 维压回 $F$ 维，信息瓶颈太大 —— 要补回维度就得多花很多算力。作者也说明这不是铁律：如果后面的 MLP 比编码贵得多，求和或许也划算。

### ② 为什么不处理哈希冲突：让梯度自己投票（§3, §6）

- **不检测冲突、不做结构更新**。细层里多个网格角点映到同一个表项 ⇒ 它们的梯度在 SGD 中**直接平均**；
- **梯度平均 = 自动的优先级机制**：对 loss 影响最大的那些梯度（最相关的细节）会主导某个表项的值，于是**哈希表自动把容量让给最需要细尺度的稀疏区域**；这是「自适应」的来源，但不需要任何剪枝 / 分裂 / 合并；
- **冲突的消歧交给多层结构与 MLP**：低层（粗）的网格给出全局一致的低频结构，高层（细）的哈希表负责局部细节；后面的 MLP $m(y;\Phi)$ 再把它们组合成一致的输出。作者说「最大的伪影是 SDF 表面细小的**颗粒状微结构**，MLP 无法完全补偿」—— 这是代价，不是 bug；
- **对照实验直接证明 MLP 在消歧**（Fig. 11）：去掉 MLP、把编码结果做一次**线性变换**当输出 —— 线性层能表达视角依赖，但质量显著变差（高光细节差、哈希冲突变成可见高频噪声），而小 MLP 只贵 **15%**；
- **对照 NGLOD 的实验**（Fig. 7）：NGLOD 是「无冲突版本」（八叉树、只在表面附近定义、$b=2$ 固定）；两者 IoU 接近，但 Hash 的表面颗粒在 NGLOD 上没有、且不随训练变长消失 ⇒ 作者归因于 **hash 冲突**；同时 Hash **在训练体积内处处有定义**（NGLOD 只在树枝内），所以能做「离面采样」的软阴影等效果。

### ③ 实现即算法：half 精度、逐层流式、全融合（§4）

- **存储**：哈希表条目用 **half 精度（2 B / 项）**；同时维护一份 **FP32 主副本**做稳定的混合精度参数更新（Micikevicius et al. 2018）；
- **逐层流式求值**：处理一批输入时，**先查完第 0 层所有输入，再查第 1 层**……这样任意时刻缓存里只需要放少数几层表 —— 对 $T$ 的适用范围自动「随并行度伸缩」；$F=2$ 是显存局部性（小 $F$）与 $F$-宽向量加载（大 $F$）的折中（Fig. 5 扫描）；
- **缓存悬崖**：在 RTX 3090（6 MB L2）上，只要 $T\le 2^{19}$ 编码吞吐基本不变；再大就显著下滑（Fig. 4 的 SDF / NeRF 尤其明显）—— 解释是**单层表超过 L2**：$2\cdot T\cdot F>6\cdot2^{20}$（第一个 2 = half 的字节数）；
- **网络与训练**：除 NeRF 外，MLP 都是 **2 隐藏层 ×64 神经元**、ReLU、线性输出；NeRF 是两层拼接 MLP（密度 MLP 1 隐藏层 ×64 → 16 维输出，第一维当 log 密度；颜色 MLP 2 隐藏层 ×64，输入 = 密度 MLP 的 16 维 + 视角方向投影到**前 16 个球谐系数**（4 阶）），**全融合 CUDA kernel**（tiny-cuda-nn，官方说比朴素 Python 快 ~10×，并放出 PyTorch 绑定）；
- **初始化**：MLP 用 Glorot–Bengio；哈希表条目用 $\mathcal U(-10^{-4},10^{-4})$（小随机、初始预测近零；试过零初始化等，收敛速度略差但哈希表对初始化很鲁棒）；
- **优化器**：Adam，$\beta_1=0.9,\ \beta_2=0.99,\ \epsilon=10^{-15}$（小 $\epsilon$ 对稀疏弱梯度收敛显著）；MLP 权重加 $10^{-6}$ 的弱 L2，**哈希表不加**；学习率 $10^{-2}$（SDF 用 $10^{-4}$）；batch $2^{18}$（NRC 用 $2^{14}$）；**梯度恰为 0 的哈希表条目跳过 Adam 步**（稀疏时省 ~10%，虽违背 Adam 假设但未见收敛退化）；
- **损失**：gigapixel / NeRF 用 L2；SDF 用 MAPE $|pred-target|/(|target|+0.01)$；NRC 用亮度相对 L2；
- **辅助维度**：非空间维度 $\xi$ 走既有编码（NRC 用 one-blob、NeRF 的视角用球谐），因为哈希编码只擅长低维空间坐标（2D / 3D）。

### ④ 「$20$–$60\times$ 归因」是怎么量出来的（§5.4，Table 2）

为了把「实现快」与「编码好」分开，作者做了几乎相同的实现，**只把哈希编码换成频率编码并把 MLP 放大到 NeRF 的规模**（Ours: Frequency，细节附录 D）：

- Ours: Hash 每步 ~**6 ms** ⇒ 5 min 约 **50k 步**；Ours: Frequency 每步 ~**30 ms** ⇒ 5 min 只 ~**10k 步**；
- 5 min 时 Hash **33.18 dB**、Frequency **30.06 dB**；但 Hash 在 **5 s–15 s** 就超过 Frequency 在 5 min 的质量 ⇒ **20–60×** 是「哈希编码 + 小 MLP」带来的（剩下的来自融合实现）；
- 在带复杂视角依赖反射的场景（Materials）上 mip-NeRF / NSVF 反超：作者归因于**为换速度而用的小 MLP**；他们自己指出：高级光线步进方案（coarse-fine / DONeRF 等）与编码、网络结构的作用还**没有单独拆开量化**（§E.3）。

## Technical Approach

**编码与反传（按原文重写的一步，示意）**

```text
enc(x; theta):
  y = []
  for l in 0..L-1:
      x_l   = x * N_l
      corners = 2^d lattice corners around x_l
      idx   = dense_index(corners)                  if (N_l+1)^d <= T
            = hash(corners) mod T                   otherwise
      f_l   = sum_{corner c} w_c * theta_l[idx_c]   # d-linear interpolation
      y.append(f_l)
  return concat(y, xi)                              # R^{L*F+E}
# backprop: dL/dy -> through MLP -> concat -> interpolation -> accumulated into looked-up theta_l entries
```

**实验 / 任务设定（§5，五张主图）**

| 任务 | 输入 → 输出 | 网络 | 损失 | 步数 / 关键设定 | 主要结果 |
|---|---|---|---|---|---|
| Gigapixel 图像 | 2D 坐标 → RGB | 2×64 MLP | L2 | 31k 步（Fig 4 曲线） | Tokyo 全景 $T=2^{24}$：**2.5 min 达 38.59 dB**（ACORN 36.9 h）、**4 min 峰值 41.9 dB**；Fig 6 的 20,000×23,466（469M RGB 像素）图：$T=2^{12}/2^{17}/2^{22}$ 的模型 117k / 2.7M / 47.5M 参数，最大模型以输入 3.4% 的自由度到 **29.8 dB** |
| SDF | 3D 坐标 → 距离 | 2×64 MLP | MAPE | 11k 步；数据 = 1/8 单位立方体 + 4/8 表面均匀 + 3/8 表面外扰动（标准差 $r/1024$ 的 logistic）；符号用 BVH + 32 条 stab ray [Nooruddin & Turk]（附录 C） | 与 NGLOD 在 IoU 上接近（0.97–0.99 对 0.98–1.0），表面有颗粒；频率编码 IoU 仅 ~0.84；处处有定义（可做离面软阴影） |
| NRC（神经辐射缓存） | 每像素特征缓冲（位置 + 辅助）→ 颜色 | 沿用 Müller 2021 实现 + 本文编码位置 | 亮度相对 L2 | 在线训练（每帧预算 1 ms）；$T=2^{19}$；batch $2^{14}$ | 1080p **133 FPS** vs triangle-wave **147 FPS**（0.7 ms 开销 = 训练 + 推理）；Fig 9 远 → 近的连续变焦里逐步「过拟合」细节 |
| NeRF | 5D（位置哈希 + 视角 SH）→ 密度 / 颜色 | 密度 MLP 1×64 → 16 维；颜色 MLP 2×64 | L2（sRGB 用 sigmoid / HDR 用 exp） | 31k 步；50k 步 = 5 min；学习率 20k 步起 ×0.33、之后每 10k 再 ×0.33 | 合成集 8 场景 PSNR 见 Table 2；真实 360 场景 HD 秒级训练、渲染 60 FPS（无缓存）；可暴力多射线做抗锯齿 / 运动模糊 / 景深（Fig 12） |

**Table 2 — NeRF 合成集 PSNR（dB；8 场景：Mic / Ficus / Chair / Hotdog / Materials / Drums / Ship / Lego）**

| 方法 | avg. PSNR | 备注 |
|---|---|---|
| Ours: Hash（1 s） | 21.202 | 1 s 训练 |
| Ours: Hash（5 s） | 29.261 | 超过「Ours: Frequency」5 min 的水平 |
| Ours: Hash（15 s） | 31.407 | 与 NeRF / NSVF 同档 |
| Ours: Hash（1 min） | 32.635 | |
| Ours: Hash（5 min） | **33.176** | 与 mip-NeRF 33.090 持平（略高）；比 NeRF 31.005、NSVF 31.739 高 |
| NeRF（~hours） | 31.005 | 原版 8×256 MLP |
| NSVF（~hours） | 31.739 | 稀疏体素 |
| mip-NeRF（~hours） | 33.090 | 锥积分 |
| Ours: Frequency（5 min） | 30.056 | 同实现的频率编码 + 大 MLP —— **归因基线** |
| Ours: Frequency（1 min） | 26.669 | |

**其他关键读数（§5）**：

- **Fig 2 编码对照（11k 步，同实现）**：无编码 411k 参数 11:28 / **18.56**；频率 438k 12:45 / 22.90；单分辨率稠密网格 10k+33.6M 1:09 / 22.35；多分辨率稠密网格 10k+16.3M 1:26 / 23.62；hash $T=2^{14}$ 10k+494k 1:48 / 22.61；**hash $T=2^{19}$ 10k+12.6M 1:47 / 24.58** —— 与频率编码**总参数量相近**的 (e) 训练**快 8 倍以上**（因为每样本只更新极少数参数 + MLP 更小）；加参数（f）只提质量、不显著加时间。
- **Fig 4（$T$ 与训练时间曲线）**：同一训练时间下 $T$ 越大质量越高（到 L2 悬崖前）；曲线数秒内就接近最终水平；台阶状跳变来自学习率衰减；NeRF / Gigapixel 31k 步、SDF 11k 步结束。
- **Fig 5（$L,F$ 消融）**：$L\in\{2,4,8,16,32\}$、$F\in\{1,2,4,8\}$；层数越多越好（$L=16$ 接近饱和、$L=32$ 收益小），$F=2$ 是成本–质量最佳折中（全实验采用）。
- **Fig 7（SDF 与 NGLOD / 频率对照）**：NGLOD 视觉最干净、IoU 略高；Hash IoU 接近但有颗粒；频率编码在复杂模型上明显掉队。
- **Fig 10（MLP 大小）**：Lego 上扫 $N_{\text{layers}}\in\{1,2,3\}$（密度 MLP 固定 1 层）、$N_{\text{neurons}}\in\{16,32,64,128,256\}$，结论取 2 层 ×64。
- **Fig 11（线性 vs MLP）**：MLP 只贵 15%，显著改善高光细节与背景噪声。
- **附录 A**：想要高阶光滑（SDF 法线连续）可套 smoothstep（$S_1$ 一阶的代价被访存隐藏），但**所有结果都没用**（质量略降）。

## Key Contribution

1. **多分辨率哈希编码**：用 $L$ 层几何级数分辨率的特征表 + 空间哈希做输入编码；粗层 1:1、细层哈希；$O(T)$ 参数、$O(1)$ 且**无控制流**的查表；**不需要任何结构更新**（无剪枝 / 分裂 / 合并），代码简单、可全并行。
2. **「梯度平均 + MLP 消歧」代替显式冲突处理**：把哈希冲突从「要修的 bug」变成「隐式的自适应机制」——冲突处梯度平均，大梯度占主导，细节预算自动流向重要区域；多层 + MLP 负责把冲突拆开。
3. **任务无关的统一实现**：同一套编码与几乎同一套超参跑通四类神经图形原语（gigapixel、SDF、NRC、NeRF），只调 $T$ 与 $N_{\max}$；一套实现同时给出 **NeRF 5 s 29.26 dB / 5 min 33.18 dB**、**gigapixel 2.5 min ≈ ACORN 36.9 h**、**NRC 133 FPS**、**SDF IoU≈NGLOD** 的读数。
4. **「实现即算法」的工程**：half 条目 + FP32 主副本、逐层流式查表、全融合 CUDA kernel（tiny-cuda-nn）、跳零梯度 Adam 步、$T>2^{19}$ 的 L2 缓存悬崖分析 —— 把「为什么快」拆成编码与实现两半（**20–60× 归因哈希编码**）。
5. **一套可作基准的对照**：六种编码（Fig 2）、$T/L/F$ 扫描（Fig 4/5）、NGLOD（Fig 7）、线性 vs MLP（Fig 11）—— 使「编码 + 小 MLP」的收益第一次可复算。

## Why It Works

- **为什么参数放表里更快**：对一个 MLP，**每个权重**在每步都要收梯度、更新；对可训特征表，每个样本只碰到 $2^d$ 个角点（$d=3$ 时 8 个）× $F$ 个数 —— 更新量减少几个数量级（论文举例：三线性 3D 网格每样本只更新 8 个网格点）。于是「总参数多」不直接等于「每步 FLOPs / 带宽多」。
- **为什么小的 MLP 就够了**：高频细节已经从表里查出来并插值好，MLP 只需要**组合与消歧**；Fig 10 的 MLP 扫描支持这点（2×64 已够）。频率编码靠大 MLP 去合成高频，所以慢。
- **为什么哈希冲突不会毁掉质量**：多层 + 插值 + MLP 让同一个表项上的多个空间角点有不同的「上下文」（粗层特征不同、相对位置 $w_l$ 不同）；梯度平均优先服务大梯度区域（细节多 / 重要）；作者诚实地指出**残留的冲突表现为 SDF 表面的颗粒**（且不随训练消失），以及「能否过滤查表 / 加光滑先验」是未来工作。
- **为什么逐层流式与 half 有效**：GPU 缓存按层装载，任一时刻只需要少量连续表在 L2；half 把表压缩一半（配合 FP32 主副本保证更新稳定）；$T$ 越过 L2 容量后缓存抖动 → 性能悬崖（Fig 4），所以「$T$ 是质量 / 显存 / 速度的旋钮」不是修辞。
- **为什么 $F=2$ 是甜点**：$F$ 小 → 每层查表的数据量小、局部性好、插值后拼接维度小；$F$ 大 → 能用 $F$-宽向量加载、单点表达力强；扫出来的最佳在 2（Fig 5）。
- **为什么「不更新结构」是优势而不只是偷懒**：结构更新（分裂 / 合并 / 剪枝）意味着数据依赖的控制流、串行指针追踪、每一步都要在 GPU 上重新组织内存 —— 这些正是 GPU 最贵的操作（论文引用的 prior work 的痛点）；哈希表用「冲突 + 梯度」把这一步变成纯数据并行。
- **为什么 20–60× 归因可信**：同一个实现、同一优化器，只换编码与 MLP 大小；Hash 5 s 就超过 Frequency 5 min 的质量 —— 把「实现快」和「编码好」分开。

## Limitations

1. **SDF 表面的颗粒状微结构**：论文自己点名的 salient artifact —— hash 冲突导致细颗粒，不随训练时间消失、NGLOD 没有；Fig 7 里「数字上 IoU 接近但视觉上不够干净」；SDF 的梯度（法线）也因此不一定连续（附录 A 的 smoothstep 未用于结果）。
2. **只适合低维空间坐标**：编码在 2D / 3D 上设计；高维或非空间维度必须走别的编码（one-blob、球谐）；不能直接当通用高维编码器。
3. **$T$ 的缓存悬崖**：$T>2^{19}$ 后（单层表 $2TF$ 逼近 6 MB L2）明显掉速；$T$ 越大越吃显存、越慢；「质量–显存–速度」要手工调。
4. **生成式场景不自然**：参数化编码用在生成式模型时通常把特征排成规则网格（供 CNN / StyleGAN 填），哈希表把特征打散成不规则的 —— 论文明确说需要额外机制（把特征重新映射成规则网格），不是即插即用。
5. **视角依赖 / 复杂反射场景打不过 mip-NeRF、NSVF**（Materials）：作者归因于小 MLP 的表达力；没有把它们的大 MLP 与哈希编码结合（那会失去速度优势）。
6. **归因里还有未拆的项**：光线步进（occupancy grid、指数步长）、融合 kernel、编码、MLP 大小之间的交互没有独立量化（§E.3 自己说了）。
7. **SDF 训练数据合成成本**：需要用 BVH + 32 条 stab ray 判断符号、按「1/8 立方体 + 4/8 表面 + 3/8 扰动」采样（附录 C）—— 数据生成本身并非零成本。
8. **哈希函数是手工设计的**：试了 PCG32、空间填充曲线保序、瓦片化稠密网格，都更慢或更差；作者把「学哈希函数 / 可微索引」列为未来工作。

## Game Development Relevance

**它是一款「离线表示 / 训练基础设施」，不是游戏运行时组件；但它是 2022 年后神经渲染与神经纹理、SDF 表示从『演示』走向『工具』的那块地基。**

- **神经场内容生产**：NeRF / 3DGS 之前的「实景数字化」路线里，Instant-NGP 第一次让**一次训练从几小时变成几秒到几分钟** —— 体量小、可反复迭代的采集 / 预览工作流第一次可行；它是很多 NeRF 工具（instant-ngp、nerfstudio 生态等）背后的加速器。
- **神经全局光照的在线缓存（NRC）**：1080p 下 133 FPS、0.7 ms 的编码开销（训练 + 推理）说明「**每帧在线学习的辐射缓存**」在算力上可行；这条线在库内对应 [[Neural Global Illumination]] 的缓存家族 —— 但要清楚它是研究系统（论文里 NRC 是单独应用），不是可发布的 GI 方案。
- **SDF 表示**：训练后**处处有定义**的神经 SDF 可做软阴影、AO（离面采样）、碰撞 / 距离查询；但颗粒表面与手工调 $T$ 使它更适合「表示研究 / 离线烘焙」，不适合直接当生产碰撞 / 网格源；库内的 [[Surface Reconstruction]] 与神经隐式线（neuS 等，本库外）后来把它往网格提取推。
- **「参数放表里 + 小网络」的思想扩散到游戏相关领域**：可训特征网格 → 神经纹理压缩（库内 [[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] 的 feature grid 线）、GS 压缩里的哈希网格上下文模型（HAC / ContextGS；见 [[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|SplatTok 2026]]）、四面体编码（[[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields|TetraCoder 2026]]：直接指出三线性哈希网格的碰撞耦合，换成四面体插值）。
- **对游戏开发者的可迁移判据**：**「高频细节交给可训表、组合交给小网络」** —— 当你发现一个网络每步都要更新全部权重、而数据只是局部稀疏时，先问能不能把容量搬到「查询代价 $O(1)$ 的辅助结构」里；同时记住它的代价：**哈希碰撞的颗粒、L2 容量悬崖、只能用低维坐标**。
- **不是运行时**：训练 / 推理都需要 NVIDIA GPU 与融合 CUDA 内核；游戏运行时的神经渲染通常要蒸馏 / 烘焙 / 预计算；论文的 baked-in 光照、按场景训练等局限仍在。

## Unreal Engine Relevance

**无直接映射（UE 无 Instant-NGP / 哈希编码训练器，也没有 tiny-cuda-nn 集成）。** 相关的只有「思想层」和「管线层」：

- **管线层**：离线神经 SDF / 隐式场若用于碰撞体、软阴影或距离查询，会出现在资产导入的预处理阶段（第三方工具，非引擎内置）；UE 的 Geometry Script / 距离场（Mesh Distance Fields）是另一套体系（显式网格 + 烘焙距离场），与本文的可训哈希表不是同一技术。
- **思想层**：① **用可查询的辅助结构换小网络**（GPU 上 $O(1)$ 查表优于树遍历）—— 对引擎里做神经网络推理 / 神经材质的人，这是「别把容量全塞进 MLP」的判据；② **hash 碰撞靠梯度平均 + 后级网络消歧** 与 **$T$ 越过 L2 容量就掉速** 是硬件级经验，和引擎 GPU 架构分析（[[GPU Architecture]]）一脉相承；③ NRC 的「每帧在线训练辐射缓存」若要在引擎里实现，需要命令列表 / 异步计算 / 光追硬件协同 —— 本文只给了算法与单芯片性能证明，**没有任何引擎集成**。

## Technology Evolution

```text
2019  one-blob / SRN / DeepVoxels      连续函数表示与单尺度编码（本库外）
2020  ★ NeRF（Mildenhall）              5D 函数 + 体渲染 + 频率位置编码 + 分层采样
2020  NSVF                              稀疏体素场 + 树（本库外）
2021  mip-NeRF / ACORN / NGLOD / NRC   锥积分 / 树细分 / 八叉树特征 / 神经辐射缓存
2021  tiny-cuda-nn（Müller）            全融合 MLP — 本文速度的另一半
  ↓
2022  ★ Instant-NGP（Müller 等，TOG 41(4) Art.102 / SIGGRAPH 2022）
        · L=16 层 × F=2；粗层 1:1、细层 hash h(x)=(⊕ x_i π_i) mod T
        · 冲突不处理：梯度平均（大梯度主导）+ 多层 + MLP 消歧；零结构更新
        · half 条目 + FP32 主副本；逐层流式；O(1) 无控制流 → 全融合 CUDA
        · NeRF 合成集 5 s 29.26 / 5 min 33.18 dB；gigapixel 2.5 min ≈ ACORN 36.9 h
        · NRC 133 vs 147 FPS；SDF IoU≈NGLOD、表面有颗粒（冲突残留）
        · 归因：同实现频率编码 5 min 30.06 dB ⇒ 哈希编码贡献 20–60×
  ↓
2022+  instant-ngp / tiny-cuda-nn 扩散：NeuS2 等神经隐式 / 实时神经场沿用
2026  TetraCoder（本库）                 三线性 + 哈希碰撞耦合 → 四面体插值
2026  GS 压缩（HAC / ContextGS，本库经 SplatTok 转述）  哈希网格当上下文模型
2026  神经纹理压缩（Ye 2026，本库）       可训特征网格 → 可压缩的特征网格
```

**没变的那一句**：**「表示高频细节的容量放在哪」** —— 2020 放在 MLP 的权重里（大 MLP、慢）；2022 搬进一张可 $O(1)$ 查询的特征表（小 MLP、快）；冲突不再靠结构维护，靠**梯度 + 多层**自己解决。它是「参数化编码 + 神经『组合器』」这条路的成人礼。

## Relationships

### Based On

- **NeRF 的位置编码（[[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|Mildenhall 2020]]）** —— 本文的出发点与最大对照组；「Ours: Frequency」就是它的编码 + 同实现的加速版。
- **空间哈希（Teschner et al. 2003，本库外）** —— $h(x)=(\bigoplus_i x_i\pi_i)\bmod T$ 的公式来源（碰撞检测里的空间哈希）。
- **tiny-cuda-nn（Müller 2021，本库外）** —— 全融合 MLP 的 CUDA 实现；速度的另一半。
- **参数化编码脉络**（DeepVoxels / NSVF / ACORN / NGLOD，本库外）—— 「把可训参数放辅助结构里换小 MLP」的思想与对照；NGLOD 是无冲突的八叉树版本。

### Extends

- [[Radiance Fields]] —— 把「场怎么存」从「MLP 存一切」推进到「可训多分辨率特征表 + 小 MLP」；时间线 2022 节点；**建立新的概念页 [[Multiresolution Hash Encoding]]**。
- [[Neural Rendering]] —— 训练时间从天到秒 / 分钟，使神经渲染的迭代循环第一次可用。
- **parametric encoding 一系**（本库外）：把「数据驱动的结构修改」换成「梯度平均 + 隐式冲突」。

### Related

- [[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|NeRF 2020]] —— 频率编码 / 分层采样 / 体渲染；本文的「Ours: Frequency」即与它同架构的慢速分支。
- [[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields|TetraCoder 2026]] —— **直接的后继批评**：三线性插值 + 哈希冲突让远处区域互相耦合（跨区域耦合）；TetraCoder 用四面体插值 + 自适应细分；两者都拿 Instant-NGP 当基线。
- [[2026-11-26-Pentapati — SplatTok Data-Driven Compression of 3D Gaussian Splats|SplatTok 2026]] —— GS 压缩里 HAC / HAC++ / ContextGS 用**哈希网格做上下文模型**；同一件「空间哈希表」从输入编码搬到概率模型。
- [[2026-10-09-Efficient Confidence-Aware Densification for 3DGS|Efficient Confidence-Aware Densification 2026]]、[[2026-12-10-Ye — Compressing the Compression Byte-Compressible Feature Grids for Neural Texture Compression|Ye 2026]] —— 库内与「Instant-NGP 初始化 / 可训特征网格」有交集的 2026 工作（前者在 prior-based 段记 ConeGS 用 Instant-NGP 预训练初始化；后者是特征网格压缩）。
- [[Multiresolution Hash Encoding]]（新概念页）—— 本页的抽象：定义、核心原理、超参、局限。
- [[Sparse Volumetric Representation]] —— 对照：稀疏体素 / VDB 的树与块结构 vs 哈希表的扁平静态数组。
- [[GPU Architecture]] —— 缓存 / 合并访存 / 无控制流：$T>2^{19}$ 悬崖与逐层流式在这里读得通。
- [[Müller 2022 — Instant Neural Graphics Primitives with a Multiresolution Hash Encoding|Müller 2022]] ⟷ [[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|InstantGS 2026]] —— **相隔四年的两个「Instant」**（本库 2026-12-22 同日入库）：2022 把每个样本的算力换成 $2^d$ 次查表；2026 把每次迭代的开销换成一张 CUDA graph；共同的教条是 **GPU 上的时间账要逐项算（每样本 / 每迭代 / 每字节）**。

### Followed By

- **NeuS2 / 实时神经隐式**（本库外）—— 直接拿 Instant-NGP 的编码做神经 SDF / 表面重建的加速。
- **TetraCoder 2026**（本库）—— 换插值规则与网格结构，针对哈希编码的碰撞耦合。
- **GS 压缩的哈希上下文模型**（HAC / ContextGS，本库经 SplatTok 转述）—— 哈希表作为概率上下文模型。
- **神经纹理压缩**（Ye 2026 等，本库）—— 可训特征网格入压缩管线。

## Personal Knowledge State

`Normal`（[[Radiance Fields]] 也标 Normal）。

**Easy 入口**：双线性 / 三线性插值、哈希表、MLP 与反向传播、GPU 缓存与访存合并 —— 做图形的人都不陌生。

**Normal 的核心三条**：

1. **编码是什么**：$L=16$ 层、每层一个 $\le T$ 项、$F=2$ 维的特征表；粗层 $(N_l+1)^d\le T$ 直接密排、细层 $h(x)=(\bigoplus_i x_i\pi_i)\bmod T$；$d$-线性插值后**拼接**（非求和）+ 辅助 $\xi$ → 小 MLP。**只有 $T$ 与 $N_{\max}$ 需要调**。
2. **冲突怎么处理**：**不处理** —— 碰撞梯度平均，大梯度占主导 ⇒ 细节预算自动流向重要区域；多层 + MLP 消歧；残留是 SDF 表面的**颗粒**（Fig 7）。没有剪枝 / 分裂 / 合并。
3. **为什么快（两半）**：编码半 —— 每样本只更新 $2^d$ 个角点 × $F$ 个参数（不是整个 MLP）；实现半 —— half 条目 + FP32 主副本、**逐层流式查表**、全融合 CUDA；$T>2^{19}$ 越过 6 MB L2 悬崖（$2TF>6\cdot2^{20}$）；同实现频率编码 5 min 30.06 dB ⇒ 哈希编码贡献 **20–60×**。

**Hard**：

- 为什么碰撞梯度平均等价于「按梯度大小分配容量」（不是严格的，但直觉 + Fig 2/7 证据）；什么情况下它会失败（细节太细 / 冲突太密 → 颗粒）；
- $2TF>6\cdot2^{20}$ 的推算与「逐层流式为什么能把缓存压力降到常数层」；
- 拼接 vs 求和的信息论 / 优化论证（论文只给直觉与经验：拼接让每层独立并行、求和 $LF\to F$ 瓶颈太大）；
- 为什么 $F=2$、$L=16$ 是跨任务最优点（Fig 5 的轴与任务依赖）；
- 附录 A 的 smoothstep 为什么能提高光滑度、又为什么没用（质量略降 + 成本被访存隐藏）。

## Learning Value

- **对做神经渲染 / 表示的人**：这是「**可训特征表 + 小网络**」的源头论文 —— 今天你在 3DGS 压缩、神经纹理、SDF、NeRF 里看到的「hash grid / feature grid」都要从这里读起；也是「哈希冲突不是 bug」这个反直觉想法的最好样本。
- **对做 GPU 性能的人**：**实现即算法** —— half 精度 + FP32 主副本、逐层流式、$T$ 的 L2 悬崖、跳零梯度 Adam 步、全融合 kernel：每一条都是「把 GPU 的物理性质写进论文」的样本，比只看 FLOPs 有用得多。
- **对读评测的人**：作者用「**同实现换编码**」把 20–60× 的功劳从「实现快」里拆出来（Table 2），又用「**线性层 vs MLP 只差 15%**」证明 MLP 的必要性 —— 两套对照实验都值得抄。

## Visualization

![[Research/Files/Pictures/Müller 2022 — 图2 六种输入编码对照.png]]
**读图**：同一个 fast NeRF 实现、同样 11k 步，只换输入编码与 MLP 大小：**(a) 无编码**（411k 参数，11:28，**18.56 dB**）；**(b) 频率编码**（438k，12:45，**22.90**）；**(c) 单分辨率稠密网格**（10k + **33.6M** 参数，1:09，**22.35**）；**(d) 多分辨率稠密网格**（10k + 16.3M，1:26，**23.62**）；**(e) 本文哈希表 $T=2^{14}$**（10k + 494k，1:48，**22.61**）；**(f) 哈希表 $T=2^{19}$**（10k + 12.6M，1:47，**24.58**）。**读法**：对比 (b) 与 (e)：**总参数相近，训练快 8 倍以上**（因为每个样本只更新少数表项 + MLP 更小）；(e)→(f) 只加参数就涨 2 dB，时间几乎不变。（Fig. 2，Müller et al. 2022）

![[Research/Files/Pictures/Müller 2022 — 图3 多分辨率哈希编码五步示意.png]]
**读图**：2D 示意（$L=2,\ b=1.5$）：**(1) 哈希体素角点** —— 一个输入 $x$ 在 $L$ 个分辨率层级上找到周围体素，把整数角点哈希成索引（表项 0–7）；**(2) 查表** —— 每个角点索引在表 $\theta_l$ 中查 $F$ 维特征向量（$T\times F$ 表）；**(3) 线性插值** —— 按 $x$ 在体素内的相对位置 $w_l$ 做 $d$-线性插值；**(4) 拼接** —— 各层结果 + 辅助输入 $\xi$ 拼成 $y\in\mathbb{R}^{LF+E}$；**(5) 神经网络** —— $m(y;\Phi)$ 输出结果。反向时 loss 梯度穿过 MLP、拼接、插值，**累加在被查到的表项上** —— 这就是「每样本只更新 $2^d$ 个角点」的几何图。（Fig. 3，Müller et al. 2022）

![[Research/Files/Pictures/Müller 2022 — 图4 训练时间与质量曲线 哈希表大小T.png]]
**读图**：三张「测试误差 vs 训练时间」曲线，颜色深浅 = $T$ 大小：左 Gigapixel（Tokyo / Mars / Pluto，$T=2^{16},2^{19},2^{24}$）；中 SDF（Clockwork / Lizard / Bearded Man，$T=2^{14},2^{19},2^{21}$）；右 NeRF（Lego / Ship，$T=2^{14},2^{19},2^{21}$）。**读数**：$T$ 越大同一时间的质量越高（到 $T>2^{19}$ 出现明显**性能悬崖** —— L2 缓存被单层表撑爆，SDF / NeRF 最明显）；任何 $T$ 都是**数秒内接近最终水平**；曲线上的台阶来自学习率衰减（NeRF / Gigapixel 31k 步，SDF 11k 步结束）。（Fig. 4，Müller et al. 2022）

![[Research/Files/Pictures/Müller 2022 — 图5 消融 层数L与特征维度F.png]]
**读图**：三张消融（Tokyo 的 PSNR、Cow 的 MAPE、Lego 的 PSNR）：色线 = 层数 $L\in\{2,4,8,16,32\}$，图例 = 每项特征维度 $F\in\{1,2,4,8\}$。**读数**：层数越多质量越高（$L=16$ 接近饱和，$L=32$ 收益小）；$F$ 过大或过小都差，**$F=2$ 是成本–质量甜点**（全论文采用）；同一时间下大 $F$ 的曲线不总在上方 —— 说明「每项宽特征」不等于更快收敛。（Fig. 5，Müller et al. 2022）

![[Research/Files/Pictures/Müller 2022 — 图7 SDF对照 Hash与NGLOD及频率编码.png]]
**读图**：SDF（11k 步，几组复杂模型），列按「Hash（ours）/ NGLOD / 频率编码」交替对照，底部是参数量、训练时间（mm:ss）与 IoU。**读数**：NGLOD（八叉树、无冲突）视觉最干净、IoU 略高；**Hash 的 IoU 接近但表面出现颗粒状微结构**（作者归因于随机哈希冲突，且不随训练时间消失）；频率编码在尖锐细节上明显掉队（IoU 只有 ~0.84 一类）。同时 Hash 的 SDF **处处有定义**（NGLOD 只在八叉树内）。（Fig. 7，Müller et al. 2022）

（未嵌 Fig. 6 / 8 / 9 / 10 / 11 / 12 / 13：Fig 6 是 469M 像素的 gigapixel 重建示例，Fig 8–9 是 NRC 流程与变焦截图，Fig 10–11 是 MLP 大小与线性层对照，Fig 12 是 360 场景实时渲染，Fig 13 是云模型；正文均已转述其关键数字。）

## Notes

- **入库日期 2026-12-22（周二）**，作为**经典篇**与当日前沿 [[2026-12-22-Kim — InstantGS Redesigning 3D Gaussian Splatting for Subsecond Training|InstantGS 2026]] 配对。元数据：Thomas Müller、Alex Evans、Christoph Schied、Alexander Keller（NVIDIA）；*Instant Neural Graphics Primitives with a Multiresolution Hash Encoding*，**ACM Transactions on Graphics 41(4), Article 102, 15 pages（July 2022；SIGGRAPH 2022）**，DOI `10.1145/3528223.3530127`（Crossref 核实）；arXiv:2201.05989（v1 2022-01-16，v2 2022-05-04，本文用 v2，15 页 13 图 3 表）；项目页 `https://nvlabs.github.io/instant-ngp`，代码 `https://github.com/nvlabs/instant-ngp`（+ `nvlabs/tiny-cuda-nn`）；PDF 17.8 MB 已入 `Research/Files/PDF/Müller 2022 - Instant Neural Graphics Primitives with a Multiresolution Hash Encoding.pdf`。
- **为什么是这篇**：库内 **6 个文件 12 处**（`grep -rl "Instant-NGP"`，建页前）以纯文本提到它（[[Radiance Fields]] 时间线「2022 Instant-NGP 场 + 哈希网格：训练从天到分钟」、[[Mildenhall 2020 — NeRF Representing Scenes as Neural Radiance Fields|NeRF 2020]] 的 Where It Led、[[2026-11-17-Della Pietra — TetraCoder Adaptive Tetrahedral Encoding for Neural Fields|TetraCoder 2026]] 的对照表、[[Radiant Foam]]、[[Surface Reconstruction]]、[[Gaussian Splatting]]），却**没有一页承载它**；[[Radiance Fields]] 的「不能说清」里明写「**哈希网格的冲突分析**」—— 这篇原文的 §3 / §6 / Fig 7 正是那一手；同时哈希网格在库内 24 个文件（8 个概念页）被提及、`Concepts/` 无承载页 ⇒ 同步新建第 **101** 个概念 [[Multiresolution Hash Encoding]]。它挂在经典账上（12-15 起的候选 → 今天结清）。
- **与「Screened Poisson」「InstantGS」的同日对照**：今天的两篇一个是 2022 经典（训练从天到秒）、一个是 2026 前沿（从分钟到亚秒）；**两者都把瓶颈归到「每个样本 / 每次迭代的 GPU 实际工作量」**，也都用「换表示 / 换执行模型」而不是更聪明的数学买时间。这是 12-22 日报「横向发现」的来源。
- **口径提醒**：① Table 2 的「Ours: Hash (5 min)」是**训练 50k 步**（每步 ~6 ms）；「5 s」是 29.261，「15 s」31.407；「Ours: Frequency (5 min)」只训练 ~10k 步（每步 ~30 ms）—— 比较的是**墙钟 5 分钟**，不是同等步数，作者正是要这个口径；② $T=2^{24}$ gigapixel 的「2.5 min 达到 ACORN 38.59 dB」指的是 **Tokyo 全景**；③ 「20–60×」是哈希编码 + 小 MLP 的联合贡献（作者自己说实现也占一部分：官方说比朴素 Python 实现 ~10×，但那是 tiny-cuda-nn 的功劳，不在 20–60× 的归因里）；④ SDF IoU 数字是「符号在 1.28 亿个均匀点上判对」的比例。
- **术语**：multiresolution hash encoding / 多分辨率哈希编码、hash table entries $T$、feature dimensions $F$、levels $L$、spatial hash $h(x)$、d-linear interpolation、concatenation vs reduction、parametric encoding、one-blob encoding、NGLOD、NRC（neural radiance caching）、occupancy grid、exponential stepping $\Delta t:=t/256$、batch $256\,\text{Ki}$。
- **图片**：嵌 Fig. 1 / 2 / 3 / 4 / 5 / 7（6 张，原 PDF 矢量渲染 zoom 4.0，首轮已目视复核；Fig 3 左侧曾截断 $x$ 标签，重裁后完整）；未嵌 Fig. 6 / 8–13（正文有数字）。Fig 1 的 4 行任务 × 左右「整体 / 放大」布局按原文图注理解。
- **未建页的邻居（记名）**：ACORN（Martel 2021）、NGLOD（Takikawa 2021）、NSVF（Liu 2020）、one-blob（Müller 2019）、NeuS2（2023）、HAC / HAC++ / ContextGS（GS 压缩）、Tancik 2020（Fourier features）、tiny-cuda-nn（Müller 2021）。
- **本页是第 296 篇论文笔记**（2026-12-22 经典篇；前一篇为同日 InstantGS 第 295 篇）。新建概念 [[Multiresolution Hash Encoding]] 是第 101 个概念页。
