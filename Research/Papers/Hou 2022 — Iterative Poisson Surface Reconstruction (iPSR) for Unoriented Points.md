---
type: paper
title: "Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points"
authors: ["Fei Hou", "Chiyu Wang", "Wencheng Wang", "Hong Qin", "Chen Qian", "Ying He"]
year: 2022
published: 2022-07
venue: "ACM Transactions on Graphics 41(4), Article 128（SIGGRAPH 2022），13 页，DOI 10.1145/3528223.3530096，arXiv:2209.09510"
url: "https://arxiv.org/abs/2209.09510"
doi: "10.1145/3528223.3530096"
code: "https://github.com/houfei0801/ipsr"
project_page: "https://lcs.ios.ac.cn/~houf/pages/ipsr/index.html"
category: ["geometry-processing", "surface-reconstruction", "normal-orientation", "implicit-surface", "isosurface-extraction"]
importance: A
historical_importance: 4
game_relevance: 3
production_readiness: "Prototype（官方 C++ 实现与数据：github.com/houfei0801/ipsr。10 万点级十几秒、66 万点约 4 分钟、1400 万点约 1.2 小时；只出水密闭合面、不保锐边，进引擎需后处理。离线扫描/重建工具形态）"
user_level: Normal
status: unread
---

# Hou, Wang, Wang, Qin, Qian & He — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points (2022)

## TL;DR

**PSR 的硬前提是「点带法线且整片朝外」；iPSR 把这个前提删掉 —— 每轮用上一轮重建出的等值面给每个样本重新投票：找离它最近的 $k=10$ 个三角面，按三角面积加权平均这些面的「向内法线」，归一化，回灌给 screened PSR 再跑一轮。**
随机初始化也能在 5–30 轮内收敛（AIM@SHAPE 351 个闭合模型：58% 不超过 6 轮，中位数 6，39 个被强制停在 30 轮）；给一个廉价的可见性初始化还能再省约 45% 迭代。
解释这一切的是「**奇偶层**」：从实体内一点沿法线射向无穷远，穿过等值面的次数必为奇数 ⇒ 奇层时「向内法线」占多数 ⇒ 面积加权平均指向内；偶层在下一轮会变奇层，反过来不会。
**没有收敛性证明 —— 作者在结论里明写这是 open problem。**

## Problem

[[Kazhdan 2006 — Poisson Surface Reconstruction|Poisson 表面重建（PSR）]]及其 screened 变体（Kazhdan & Hoppe 2013）是产水密网格的默认工具：快、简单、抗噪、抗配准误差。但它要求输入是**定向点**（oriented points）：每个点带一个朝外的法线。现实里的输入 —— 摄影测量点云、LiDAR 扫描、生成模型的采样点、未带法线的资产 —— 大多没有可靠法线；而「从原始带噪点精确预测朝向」被作者称为至今仍不可逾越的难题（"an insurmountable challenge"）。

论文要回答的是一个很干脆的问题：

> **能不能把「朝向」从 PSR 的输入要求里彻底删掉，让 PSR 自己把朝向迭代出来？**

注意它不发明新的隐式表示，也不训练网络 —— 它把 screened PSR 原封不动当黑盒，只改「喂进去的法线」。

## Historical Context

- **1992 · [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]**：第一个把「无向点 → 一致朝向」当核心问题处理的工作。局部切平面 + 最小生成树传播符号，代价函数编码「跳变代价」。**朝向是沿图传播出来的，依赖局部平面假设。**
- **2006 · [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006（PSR）]]**：把场改成全局解 $\Delta\chi=\nabla\cdot\vec V$，要求「整片朝外」而不是「相邻一致」—— 局部一处翻号就污染散度场。**朝向的担子更重了。**
- **2013 · [[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Screened PSR]]（Kazhdan & Hoppe，本库 2026-12-21 入库）**：加 screened 项（$\alpha$）保细节、Dirichlet 边界。iPSR 全文把它当唯一内核。
- **2019–2021 · 绕开朝向的三条路（库外）**：VIPSS（Huang 等 2019，变分）、Dipole Propagation（Metzer 等 2021，偶极子场）、DPSR（Peng 等 2021，固定 $256^3$ 体素化）。它们**换表示**来绕开定向要求，代价是慢、内存大、或分辨率锁死。
- **2022 · iPSR（本文）**：不换表示，**换流程** —— 把「先定向、再重建」的串行依赖变成「重建 ↔ 重定向」的交替迭代。**方向反了：不是从点算朝向，而是从等值面读朝向。**
- **2026 · [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]]**：把同一件事推进到高斯 —— 连「符号」都不要了，只要「轴」：把秩一投影子松弛到凸集、用凸优化解张量场，**翻号不变**。iPSR 与 PNF 是「无向 → 一致」的两条正交路（迭代 vs 张量）。

## Previous Work

| 方法 | 怎么绕开/处理朝向 | 代价 | 与 iPSR 的关系 |
| --- | --- | --- | --- |
| Screened PSR 2013 | 不绕开：要求定向点 | 必须先有法线 | 被当作每轮的黑盒内核 |
| VIPSS 2019 | 变分式直接拟合无向点 | 极慢、内存极高（Table 1 里 1 万点级要上万秒 / 数万 MB） | 对照基线 |
| Dipole Propagation 2021 | 偶极子场（不用先定朝向） | 细节好但翻号处出大伪影 | 对照基线 |
| DPSR 2021 | 固定 $256^3$ 体素化的无向隐式场 | 分辨率锁死、糊细节 | 对照基线 |
| [[Hoppe 1992 — Surface Reconstruction from Unorganized Points\|Hoppe 1992]] | MST 传播符号 | 依赖局部平面、需邻接图 | 思想祖先（局部一致性） |
| **iPSR 2022** | **不改表示，迭代把等值面的向内法线回灌** | 成本 × 轮数；无收敛证明 | 本文 |

## Core Idea

### 一、为什么「无向」难：朝向是全局属性

给每个点一个切平面（法线轴）是局部可算的；给它一个**指向**则要对「哪边是外」有全局判断。Hoppe 1992 用一整棵 MST 来传播这个判断；PSR 直接把判断外包给用户（你得先给对）。iPSR 的观察是：**一旦你有了一个（哪怕很烂的）闭合曲面，这个判断就有了局部可读的代理。**

### 二、关键观察：从实体内出发的射线穿过等值面奇数次

设 $M$ 是实体，等值面 $F$ 是若干闭合曲面（可以有多个连通分量）。从 $M$ 内部一点沿 $M$ 在 $s$ 处的外法线射向无穷远，若起点也在 $F$ 内部，射线穿过 $F$ 的次数必为奇数 $2n+1$。
每个交点取所在连通分量 $F$ 的**向内法线**（指向该分量内部）：

- 其中 $n+1$ 个交点的法线指向 $M$ 的内部；
- 剩下 $n$ 个指向 $M$ 的外部；
- 若这些法线近似共线，**求和（平均）得到一个指向 $M$ 内部的向量**。

> **这就是全文的魔法：用「多数票」决定方向，而多数票由奇偶性保证。**

### 三、奇偶层：偶层能变奇层，反过来不行

实际做法不去求射线交点，而是用 marching cubes 离散后的三角面当代表 —— 每个样本 $s$ 关联离它最近的 $k$ 个三角面，这些三角面代表 $s$ 周围的「层」（layer）：

- **奇层（odd-layered）**：$s$ 附近有奇数层等值面 → 层法线（向内）面积加权平均 → **指向 $M$ 内部**；
- **偶层（even-layered）**：偶数层 → 平均不保证指向内（噪声导致指示函数振荡，局部碎出小闭合面）。

作者的两个经验观察（不是定理）：

1. 即使法线随机初始化，**第一轮等值面里已经有大量奇层结构**；
2. **偶层结构可以变奇层，奇层不会变偶层**。

因此迭代是个单向棘轮：越来越多样本周围变奇层 → 面积加权平均越来越准 → 法线越来越对。二维玩具例子（Fig 3–4）：随机的 49% 法线朝内 → 一轮后 78% → 两轮后 100%。

**注意**：原文特意说「关联三角面的个数 $n_i$ 的奇偶不重要」—— 更新是加权平均，不是计数投票；重要的是这些面落在哪些层上。

### 四、算法（Algorithm 1）

对点集 $P=\{p_1,\dots,p_m\}$、最大八叉树深度 $D$、收敛阈值 $\delta$、screened PSR 权重 $\alpha$：

1. 建深度 $D$ 的八叉树离散化 $P$；样本集 $S\leftarrow$ 八叉树节点；建 kd-tree。
2. 给每个样本 $s_i$ **随机**初始化法线（或可见性初始化，见下）。
3. 循环：
   - 用当前法线跑 **screened PSR**（$\alpha$）得指示函数 $\chi$；
   - 用八叉树版 marching cubes 提取等值面 $F$，**等值取 $\frac1n\sum_{j=1}^n\chi(s_j)$**（$n$ 为样本数）；
   - 对 $F$ 的每个三角面 $f_j$：取其**向内**法线 $\vec n_j$、面积 $a_j$，用 kd-tree 找离它最近的 top-$k$ 个样本，把 $f_j$ 挂到这些样本的关联表；
   - 对每个样本 $s_j$：$\vec n(s_j)\leftarrow\sum a_{j_i}\vec n_{j_i}$，再归一化；
   - $d\leftarrow$ 相邻两轮样本法线差的 **top 0.1% 平均**；若 $d<\delta$ 收敛。
4. 用预测出的法线再跑一次 screened PSR，输出等值面。

**法线的「向内」是怎么来的**：八叉树 marching cubes 输出的闭合三角面自带「哪面是里」—— 向内法线就是指向它所属连通分量的内部。**这一步把 PSR 的符号约定原样继承了下来，不需要额外的全局定向。**

### 五、参数与判据

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| $k$ | 10 | 每个三角面关联的最近样本数。Walrus 上最优区间 $[10,20]$；Bunny 任意 $k$ 都 4 轮、Metatron 9–11 轮（Fig 6 行 1） |
| $D$ | 默认 10；典型 8–12 | 八叉树最大深度；Raptor（150 万点）细节多，$D=8$ 不够；Walrus 稀疏，实际深度永远到不了 8 |
| $\alpha$ | 10 | screened PSR 权重；只用 **Dirichlet** 能量不用 Neumann 边界（保证曲面不越域界） |
| $\delta$ | 0.175 | 终止阈值：相邻两轮法线差的 **top 0.1% 的 $L_2$ 平均**（用 top 0.1% 是因为少数区域没被照顾好时全局平均看不出来） |
| 最大轮数 | 30 | 带噪 / 不完整模型防过量迭代 |

### 六、可见性初始化（可选加速）

把点缩放到单位立方体，造边长 3 的同心立方体，取 **26 个视点**（8 角 + 6 面心 + 12 棱中点）；每个视点用 Katz 2007 的 **hidden point removal（HPR）** 算子判可见样本，把可见射线方向平均作为初始法线；**不可见样本给固定法线 $[1,0,0]$**。
效果：对 **>10 万点**的模型平均再省 5 轮（约 45% 迭代次数）。对随机初始化不敏感（Fig 16 行 1：random 18 轮 vs visibility 9 轮，结果肉眼一致）。

## Technical Approach

- **实现**：C++；可见性初始化用 Matlab 实现、文件交换。
- **硬件**：i9-11900K / 64 GB / RTX 3090 24 GB。
- **数据规模**：Fig 1 室内 1700 万点（Park 2017 LiDAR，先合并重采样），室外 189 万点（Choi 2016 RGB-D），两者 $D=12$；Lucy 1400 万点，$D=14$，可见性初始化 **5 轮、约 1.2 小时**，输出 2000 万顶点的面（Fig 8）。
- **成本结构**：运行时与迭代次数**线性**；每轮都要完整跑一次 screened PSR + marching cubes。
- **终止**：每轮算相邻两轮法线差的 top 0.1% 平均，$<\delta=0.175$ 或 30 轮；最后**用预测法线再跑一遍 screened PSR** 输出（即输出不是最后一轮循环里那个，而是干净的最终解）。

**评测设置**：AIM@SHAPE 351 个闭合模型（去掉开网格，只保留最大连通分量）；对比 DPSR、Dipole Propagation、VIPSS；误差 $\varepsilon$ 用 Metro 量（部分无真值模型用点集 Hausdorff 距离，星号标注）；所有模型 $D=10$。

**主结果（Table 1 摘行）**：

| 模型（点数） | DPSR 时间 / $\varepsilon$ | Dipole 时间 / $\varepsilon$ | VIPSS 时间 / $\varepsilon$ | **iPSR**（随机 / 可见性轮数）时间 / 内存 / $\varepsilon$ |
| --- | --- | --- | --- | --- |
| Fertility 4.4K | 140.2 s / 9.62% | 14.8 s / 8.98% | 1161.6 s / 3.08% | 16.9 s (14 轮) / 15.6 s (11 轮) / 93.1 MB / 6.70% |
| Noisy Hand 1 8.7K | 148.2 s / 0.72% | 26.5 s / 6.77% | 8650.7 s / 86.89% | 9.4 s (6 轮) / 11.6 s (3 轮) / 119.7 MB / 0.91% |
| Chair 10K | — / 22.30% | — | — | 0.18%（30 轮，强制停） |
| Four Children 660K | 597.7 s / 2.74% | 2578.0 s / 8.82% | 未给出 | **259.1 s (10 轮) / 160.8 s (4 轮) / 2125.9 MB / 1.45%** |

> **诚实读表**：iPSR **不是逐模型全胜** —— Noisy Hand 1 上 DPSR 的 0.72% 好于 iPSR 的 0.91%。iPSR 赢在**分布**与**高细节模型**（Chair：DPSR 22.30% vs iPSR 0.18%）以及大规模场景。

**AIM@SHAPE 351 模型分布**（Table/§5）：

| 方法 | $\varepsilon<2\%$ 的模型占比 | 平均 $\varepsilon$ | 中位 $\varepsilon$ |
| --- | --- | --- | --- |
| DPSR | 63.8% | 3.83% | 0.60% |
| Dipole | 31.1% | 7.75% | 4.76% |
| **iPSR** | **72.1%** | **3.18%** | **0.71%** |

**迭代次数分布（Fig 7）**：58% 模型 $\le 6$ 轮，中位数 6；**39 个模型需 >30 轮**（被强制停在 30）。可见性初始化对 >10 万点模型平均少 5 轮。
**初始化不敏感（Fig 16 行 1）**：dragon（437K 顶点）iPSR+random 18 轮 $\varepsilon=0.45\%$、iPSR+visibility 9 轮 0.45%、给正确法线的 screened PSR 0.31%。**随机与可见性殊途同归，都逼近「本来就给对法线」的上界。**
**对比 DPSR/Dipole（Fig 16 行 2）**：Raptor（150 万顶点）iPSR 0.10% vs DPSR 2.70%（$256^3$ 体素化糊掉细节）vs Dipole 28.43%（腿部翻号造成大伪影）。

## Key Contribution

1. **把 PSR 迭代化，删掉定向要求** —— 不发明新表示，把 screened PSR 当黑盒，靠「等值面 → 向内法线 → 平均 → 回灌」的极简循环工作。
2. **奇偶层观察** —— 「射线穿过等值面奇数次 ⇒ 向内法线多数」+ 经验观察「偶层会变奇层、反之不会」，解释了为什么随机初始化反而能收敛。
3. **面积加权法线平均** —— 不需要显式找交点，也不需要关联面个数为奇；用层上三角面的面积加权平均近似「交点法线的平均」。
4. **完整评测**：351 个闭合模型 + 各类人造模型 + 大规模场景（1700 万点室内 / 189 万点室外 / 1400 万点 Lucy），并开源代码与数据。
5. **诚实留白**：明确没有收敛性理论保证，把「充分必要条件」列为 open problem。

## Why It Works

- **奇偶性替代了全局定向**：不要「哪边是外」这个全局标签，只要「奇数次穿越 ⇒ 向内多数」这个局部可读的统计。**全局判断被摊平到每个样本的邻域里，用平均实现多数票。**
- **误差单向流动**：偶层 → 奇层、奇层 → 奇层，所以迭代只会减少「错层」的样本；面积加权让误判的少数层压不过多数层。
- **每个样本看到的层数足够多**：$k=10$ 让一个样本的「关联面表」通常跨越多层（Fig 3 例子里 $n_1=4, n_2=7$），平均才有多数票可言。$k$ 太小可能取不到样本，太大就不再是局部（原文对 $k\in[5,50]$ 的消融：Walrus 最优 $[10,20]$，均匀模型不敏感）。
- **更新的是「读出来的朝向」，不是「点」**：样本位置不动 ⇒ 八叉树与拉普拉斯矩阵固定（作者顺手指出：理论上可 Cholesky 预分解后每轮回代，达到近线性时间）。
- **最后再跑一次 screened PSR**：终止轮的法线可能处于「刚变完还没验证」的状态，最终用预测法线重解一次，保证输出是法线场的一致解而非中间态。

## Limitations

**作者原文五条**：

1. **稀疏薄结构 + 很低采样率会碎**（Fig 17 行 1）：随机初始化下形状断成多块（$m=2500$ 断开 vs $m=5786$ 完整）。补救：自适应增采样，或用简单局部定向法初始化。
2. **只输出闭合（水密）流形**：开模型要后处理 —— 对每个顶点算它到最近输入样本的距离，超过阈值就删顶点及相邻面（Fig 17 行 2）。
3. **不能保锐边 / 角**：Poisson 方程解光滑；提高采样率只能减轻模糊（Fig 17 行 3：$m=6475\to38840\to155354$ 才慢慢锐起来）。建议后处理或 neural marching cube（Chen & Zhang 2021）。
4. **把 screened PSR 整体当黑盒**：每轮完整重跑；样本位置不动所以拉普拉斯矩阵固定，可预分解（Cholesky）+ 回代到近线性 —— 但本文没做。
5. **没有收敛性理论保证**：作者没见过光滑模型不收敛的例子，但明说「rigorous analysis 与充分必要条件留作 open problem」。

**还有两点（读者补）**：

6. **失败案例存在且原因明确（Fig 18）**：① 上下两部分之间缺样本连接 ⇒ 下半被当离群点处理；② 立方体 6 面只采了 5 面且极不均匀 ⇒ 失败。**「奇偶层」前提是有一个能看出来的层结构；采样本身没有结构时它救不了。**
7. **成本 = 轮数 × 一次 PSR**：Table 1 里 10–19 轮很常见，等于 10–19 次完整 screened PSR + MC；对 660K 点约 259 s、1400 万点约 1.2 h。与「一次 PSR」比是量级差，与 DPSR/VIPSS 比才是同量级竞争。

## Game Development Relevance

- **扫描 → 可进引擎的水密网格**：摄影测量 / LiDAR / 手机扫描的产物往往只有点（或法线质量很差）。iPSR 是「无脑跑 PSR」之前的一道去门槛步骤：**不用先做法线定向**，直接出闭合面。离线工具形态（数秒到分钟级）。
- **带缺陷数据的兜底**：论文明确演示室内外场景带噪声、离群点、缺块、非均匀采样仍能出可看的结果 —— 这与游戏里「美术扫描素材 / 旧资产点云化」的输入特征一致。
- **与已有工具链的关系**：Open3D / PCL / CGAL 里的 Poisson 都要求 oriented normals；iPSR 官方代码可接在点云预处理之后、网格后处理之前。**它输出的是「光滑水密壳」**，要硬表面/开模型仍需后续（重拓扑、减面、边界裁切）。
- **不适用**：实时 / 运行时（离线迭代）；薄壁低采样结构（如栅栏、叶片）；硬表面锐边（如武器/机械件 —— 应走 CAD 或神经隐式方法）。
- **对 Shader 侧无直接影响**，它是几何管线离线步骤。

## Unreal Engine Relevance

- UE 本身**没有**点云 Poisson 重建的原生节点；Geometry Script 里的 `Recalculate Normals` / `Recompute Tangents` 是**网格**法线，不是点云定向，**不解决本文问题**。
- 可集成形态：离线 Commandlet / Python 管线 —— 点云 → iPSR 出 OBJ/PLY → UE 导入（`FMeshDescription` / Geometry Script 做减面与碰撞体）→ 生成 Nanite / 碰撞。
- 与 UE 的「导入即要水密 + 有向法线」的现实需求冲突点：iPSR 不保锐边 ⇒ 机械件类资产不能直接当最终网格；需要 `Remesh`/Quadric 后处理，且缺少 UV/材质分区（全顶点无 UV）。
- 实践提醒：1400 万点约 1.2 h，属于「离线批处理」而非「编辑器内一键」。

## Technology Evolution

- **1992 · Hoppe 1992**：局部切平面 + MST 传播。要邻接图，依赖局部平面。
- **2006 · PSR**：全局隐式，要求整片朝外；换来了鲁棒与速度。
- **2013 · Screened PSR**：preserve detail 的 screened 项 + Dirichlet 边界；本文的唯一内核。
- **2019–2021 · 无向隐式的三条绕路**：VIPSS（变分）、Dipole（偶极子场）、DPSR（$256^3$ 体素化）。共同思路：**换表示**（换掉「要有向散度场」这件事）。
- **2022 · iPSR**：**不换表示** —— 把「预测朝向」变成「从重建结果里读朝向」，用迭代解决。代价是轮数、无理论保证。
- **2026 · PNF（Kong 等）/ PNFSurf（Zou 等）**：**符号本身也不要了** —— 把法线当无向的轴（秩一投影子），松弛到凸集（半正定、迹 1）做凸优化，翻号不变；用在 3DGS 的高斯上。见 [[Projective Normal Field]]。
- **一句话的主线**：**「预测朝向（Hoppe 1992 → 学习式）→ 让重建自己产生朝向（iPSR 2022）→ 不需要朝向只留轴（PNF 2026）」**。

## Relationships

### Based On

- [[Kazhdan 2006 — Poisson Surface Reconstruction|Kazhdan 2006（PSR）]] —— 每轮的黑盒内核；向内法线的符号约定也来自它。
- **[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Screened PSR（Kazhdan & Hoppe 2013）]]（本库已入库）** —— 实际调用的是它（$\alpha=10$，Dirichlet 边界）。
- [[Lorensen 1987 — Marching Cubes A High Resolution 3D Surface Construction Algorithm|Lorensen & Cline 1987]] —— 八叉树版 marching cubes，负责每轮从 $\chi$ 取等值面（等值 = 样本处 $\chi$ 的均值）。
- **Katz 2007（HPR，库外）** —— 可见性初始化。
- [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] —— 思想祖先：最早把「朝向传播」当成核心问题；iPSR 用全局等值面替代 MST 邻接图做同一件事。

### Extends

- 去掉 PSR 的「先定向」前提；把「定向 → 重建」的串行依赖**变成交替迭代**。
- 把 [[Normal Orientation]] 从「预测符号」推进到「**不必预测**，从重建中读」。

### Related

- [[Normal Orientation]] —— 本文是「无向 → 一致」的第三条路（迭代式）。回填进该页。
- [[Surface Reconstruction]] —— 传统管线「定向 → 隐式 → 等值面」中间那一环被删掉后发生了什么。回填。
- [[Isosurface Extraction]] —— 每轮都要取一次等值面；输出是「法线场解的等值面」。
- [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] —— 同一天（12-15 入库）的另一条「一致朝向」路线：用 Green 互易做全局一致的相对定向；与 iPSR 一样不依赖「哪边是外」。

### Contrasts

- **三条「无向 → 一致」的路（本页核心对照）**：

  | | iPSR 2022 | PNF / PNFSurf 2026 | Hoppe 1992 |
  | --- | --- | --- | --- |
  | 要的对象 | **有符号法线** | **无符号的轴**（$nn^\top$） | 有符号法线 |
  | 怎么定符号 | 从等值面向内法线多数票读出 | 不做符号，翻号不变 | MST 传播一致 |
  | 数学性质 | 无收敛证明（经验 5–30 轮） | 固定证据时强凸、唯一解 | 启发式 |
  | 输入形态 | 任意点集（八叉树节点） | 3DGS 高斯（协方差给轴） | 带切平面的点集 |
  | 输出 | 水密等值面 | 拧好的高斯（再用 SuGaR 类提面） | 有界曲面（要定向） |

- **与 Dipole / DPSR 的对照**：它们「换表示」来绕开定向（偶极子场 / 固定体素化）；iPSR「换流程」不换表示。结果上 iPSR 在细节与分布上胜（Chair 0.18% vs 22.30%；分布 72.1% vs 63.8%），但 DPSR 在个别模型上更准（Noisy Hand 1：0.72% vs 0.91%）。
- **与 Hoppe 1992 的对照**：都是「局部一致 + 传播」；Hoppe 在**切平面图**上传播（依赖邻接、要图），iPSR 在**全局等值面**上读（不需要图，但需要一个隐式解）。**从「图上的传播」到「解上的读」**。
- **与 [[Generalized Winding Number]] 的对照**：GWN 要用「符号」去换鲁棒（绕数在翻号下取反 ⇒ 要求绝对朝外）；iPSR 干脆不承诺朝向质量，让逐轮等值面纠错。**一个是「换个量、但仍然要朝向」，一个是「仍用原量、但不要朝向」。**

### Followed By

- [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]] —— 库内，同日入库的前沿篇；把无向法线问题搬进 3DGS，用凸张量替代迭代。**两条路正交：iPSR 改流程、PNF 改表示。**

## Personal Knowledge State

`Normal`。

**Easy 入口**：screened PSR 的用法（给定点 + 法线 → 网格）、marching cubes、法线归一化、八叉树 —— 都是几何 / 引擎常识。

**Normal 的三条核心**：

1. **为什么要「抽掉朝向」**：PSR 的符号约定要求整片朝外；朝向是全局属性，局部算不出来；未经处理的扫描点云大多没有可靠法线。
2. **奇偶层为什么能定符号**：射线穿过等值面奇数次 ⇒ 向内法线 $n+1$ 票、向外 $n$ 票 ⇒ 面积加权平均指向内；偶层 → 奇层单向棘轮，所以随机初始化也能收敛。
3. **它不改变表示，只改流程**：把 screened PSR 当黑盒，每轮「重建 → 读向内法线 → 回灌」；代价是 ×轮数、无收敛证明、不保锐边。

**Hard 的两处**：① 「奇偶层」只是观察不是定理 —— 为什么会单调地「偶层变奇层」没有证明，作者把它和充分必要条件一起列为 open problem；② top 0.1% 方差作为终止判据是一种工程启发式（全局均值会被少数未收敛区域稀释），对阈值的敏感性文中未给。

**今天最该记住的一句**：**「不能预测朝向，那就让重建告诉你朝向 —— 而且只要层是奇数的，多数票就是对的。」**

## Learning Value

- **对做资产 / 扫描管线的人**：解释了为什么「扫描得到的点云直接丢进 Poisson」会失败（没有朝向）；也解释了为什么「先做一遍法线估计」在薄壁 / 薄壳上不可靠（局部估计看不到层）。iPSR 给了第三条路：**不需要先做对，让迭代自己收敛。**
- **对做算法 / 架构的人**：**「换流程」与「换表示」是解决同一问题的两个杠杆** —— 2019–2021 的三条线都在换表示（偶极子 / 变分 / 体素场），iPSR 换流程（把 PSR 迭代化），2026 的 PNF 换表示且连符号都不要。**同一问题三种解法，且各自在不同约束下胜出（精度 / 速度 / 理论保证）** —— 这是最值得带走的方法论。
- **先看哪一页**：本页 → [[Normal Orientation]]（三条路的共同问题）→ [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026]]（张量那条路）→ [[Projective Normal Field]]（概念）。

## Visualization

![[Research/Files/Pictures/Hou 2022 — 图1 室内外无定向点云重建.png]]
**读图**：左 = 室内场景 **1700 万点**（LiDAR，合并重采样），右 = 室外场景 **189 万点**（RGB-D），两者八叉树深度 $D=12$。**两个画面都是「直接给无朝向点的结果」** —— 注意吊灯、窗帘褶皱、车门缝这些细节都保住了。原文强调：这两个输入都是**原始的、没有任何法线的点**（仅取扫描网格顶点）。（图 1，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图3 层级结构与法线更新.png]]
**读图**：**全文最重要的一张图，就是「奇偶层」的几何解释。** 左（a）奇层结构（$n_1=4, n_2=7$），右（b）偶层结构（$n_1=3, n_2=5$）；绿虚线是三角面中心到样本的关联（$k=3$ 的简化）。**看点是：样本周围被等值面「包裹了几层」决定了面积加权平均指向哪边** —— 奇层时向内法线多数，偶层时不确定；而偶层下一轮会变奇层，奇层不会变偶层。（图 3，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图4 二维模型上的迭代管线.png]]
**读图**：二维玩具模型（椭圆）的完整管线：随机法线 → 第 1 轮（78% 朝内）→ 第 2 轮（100% 朝内）→ 第 3 轮 → 输出。每列画三样东西：**色编码的指示函数 $\chi$、提取出的等值线、更新后的法线**（只画一部分）。**第 1 轮的等值线是碎成很多小圈的、后面的轮次逐渐连成一个椭圆** —— 这就是「偶层变奇层」的直观过程；到第 2 轮时 100% 法线朝内。（图 4，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图5 四个模型的逐轮迭代结果.png]]
**读图**：四个经典模型的逐轮重建：Torus、Bimba、Walrus、Trebol。图注给出轮数：**4、5、7、7 轮收敛**，所以各画了 5、6、8、8 个曲面（含初始）。**请看 Torus（第 1 行）** —— 随机法线第一轮出来的是千层饼一样的壳，几轮之后收成一个环。**这张图是给怀疑者看的：随机初始化真的会收敛，而且很快。**（图 5，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图7 迭代次数直方图 随机vs可见性初始化.png]]
**读图**：AIM@SHAPE 数据集的迭代次数直方图，深色 = 随机初始化，浅色 = 可见性初始化。**关键数字**：随机初始化下 **58% 的模型 ≤6 轮（中位数 6）**，但也有 **39 个模型需 >30 轮**（被强制停在 30）；可见性初始化对 >10 万点的模型平均再少 5 轮。**两个峰（左边快收敛、右边长尾）说明「简单模型很快、难模型很慢」**。（图 7，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图9 人造模型上与DPSR及Dipole对照.png]]
**读图**：人造模型对照，四列：Input / DPSR / Dipole / iPSR；三行：Chair（椅子）、Metatron / 齿轮状件、机械支架。**看点**：① DPSR 第一行椅子上有散落噪点（体素化 256³ 的伪影）；② Dipole 在齿轮中孔处糊住、在支架下半部糊成一大块（腿部翻号造成的大伪影）；③ iPSR 的结构最贴输入。**Table 1 里 Chair 这一行：DPSR 22.30% vs iPSR 0.18%。**（图 9，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图16 重建质量与分辨率对照.png]]
**读图**：两行。**行 1**：dragon（437K 顶点）的随机初始化（18 轮，$\varepsilon=0.45\%$）、可见性初始化（9 轮，0.45%）、给正确法线的 screened PSR（0.31%）—— **初始化不同、轮数差一倍，结果肉眼一致且逼近「本来就给对法线」的上界**。**行 2**：Raptor 对照 —— DPSR 2.70%（细节糊）、Dipole 28.43%（腿部翻号导致大块伪影）、iPSR **0.10%**（与 GT 几乎无异）。（图 16，Hou 等 2022）

![[Research/Files/Pictures/Hou 2022 — 图17 三类局限.png]]
**读图**：三类失败 / 局限。**行 1（低采样率）**：随机初始化下 $m=2500$ 断成碎块，$m=5786$ 才连成一个壳 —— **薄结构采样不够时，奇偶层结构还没形成**。**行 2（只出水密）**：开模型被填成闭合壳，后处理（按到最近样本的距离删顶点及邻面）才恢复真实形状。**行 3（不保锐边）**：$m=6475\to38840\to155354$，顶点越多越锐，但仍是「糊」出来的。**这三行就是「什么时候不能直接用 iPSR」的检查表。**（图 17，Hou 等 2022）

## Notes

- **入库日期 2026-12-17**（Run #100）。ACM TOG 41(4) Article 128（SIGGRAPH 2022），13 页双栏；arXiv:2209.09510。PDF 归档 `Files/PDF/Hou 2022 - Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points.pdf`（18,466,739 B）。
- **作者单位**：Fei Hou、Chiyu Wang、Wencheng Wang（中国科学院软件研究所 计算机科学国家重点实验室 & 中国科学院大学）；Hong Qin（Stony Brook University）；Chen Qian（商汤研究院 & Tetras.AI）；Ying He（NTU）。通讯作者 Ying He。
- **代码**：`https://github.com/houfei0801/ipsr`；项目页 `https://lcs.ios.ac.cn/~houf/pages/ipsr/index.html`。
- **选题依据**：与今日前沿 [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026（PNFSurf）]] 同题异构 —— 两者都在回答「**法线只有轴、没有符号时怎么办**」：PNF 把轴变张量做凸优化（不签符号），iPSR 从等值面读向内法线（迭代出符号）。**放在同一天读，两条路线的取舍（凸优化有唯一解 vs 迭代无收敛证明）对照最清楚。** 同时它也是 [[Normal Orientation]] 页里「第三条路（迭代）」的锚。
- **元数据一致处**：Fig 5 图注写 "4, 5, 7, and 7 iterations ... on Torus, Bimba, Walrus and Trebol"（摘要「5–30 轮」的「5」来自 5 轮/4 轮级别的经验值）；Fig 5 作 "Bimba"，正文早期一处写作 "Bulla" 是笔误。
- **口径提醒**：① 摘要说「converges in 5–30 iterations even with random initialization」，但 Fig 7 有 39 个模型 >30 轮被强停 —— 也就是「**大多数 ≤6 轮，长尾到 30**」；② 「可见性初始化减少 45% 迭代」是对 **>10 万点**模型平均，不是全部；③ AUC 式占比（72.1%）与均值（3.18%）是两种读法，DPSR 的中位数（0.60%）反而好于 iPSR 的 0.71% —— **iPSR 赢在均值与高细节模型，DPSR 赢在中位与个别模型**。
- **名词**：odd-layered / even-layered 译作「奇层 / 偶层」；原文「layer = iso-surface 在交点附近的局部邻域」；「associated triangular faces」= 每个样本关联的 top-$k$ 最近三角面。
- **一处作者自己的提醒（值得记住）**：iPSR 输出前用预测法线**再跑一遍** screened PSR；流程是「迭代出法线 → 用最后一组法线求一次解」，不要在循环中途取结果。
- **与 12-15 的 Shi 2026 的关系**：Shi 2026 做的是「相对一致性」（邻域一致），iPSR 做的是「从等值面读绝对向内」—— 两者可以互补：一个管「在哪里断」（相对朝向的全局优化），一个管「哪个方向算内」（由重建给出）。
- **未做的对照**：iPSR vs PNF 没有横向实测（没有代码 / 不同输入域 —— iPSR 是纯点，PNF 绑定 3DGS 高斯）。若日后有同时输出两套结果的工作，可补。
- **2026-12-21 补记（Screened PSR 入库）**：[[Kazhdan 2013 — Screened Poisson Surface Reconstruction|Kazhdan & Hoppe 2013]] 已入库（ACM TOG 32(3):29，[[Screened Poisson Equation]] 第 100 个概念）—— 本页两处「库外」改链接。对本页关键接口的补充：① iPSR 用的是 **$\alpha=10$ + Dirichlet** 是为保闭合输出（2013 默认是 $\alpha=4$ + Neumann；同一实现两组参数按「要不要闭口」各取所需）；② 2013 **$\alpha=0$ 严格退回 2006**，所以「screened PSR」与「PSR」在内核上是同一份代码；③ 2013 的 $\chi\in\{\pm\frac12\}$、**零点就是等值面**（不再是 2006 的样本均值 $\gamma$）—— iPSR 读 inward normal 时等值面的阈值口径不变（零）。
