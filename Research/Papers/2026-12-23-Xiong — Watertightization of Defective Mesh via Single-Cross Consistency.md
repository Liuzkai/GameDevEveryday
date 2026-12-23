---
type: paper
title: "Watertightization of Defective Mesh via Single-Cross Consistency"
authors: ["Ruicheng Xiong", "Tong Wang", "Xiwen Sun", "Qing Fang", "Ligang Liu"]
year: 2026
published: "2026-12-21"
venue: "arXiv 预印本（cs.GR；arXiv:2612.34364v1），17 页 8 图 6 表"
url: "https://arxiv.org/abs/2612.34364"
doi: ""
code: ""
project_page: ""
category: ["geometry-processing", "mesh-repair", "watertight", "inside-outside-classification", "volumetric-embedding", "graph-cut"]
importance: A
historical_importance: 3
game_relevance: 4
production_readiness: "Research（完整实现 + 两种开源嵌入后端 fTetWild / VolumeMesher；OpenCASCADE / cinolib / libigl；无代码）"
user_level: Normal
status: unread
aliases: ["Single-Cross Consistency", "单次穿越一致性", "Watertightization 2026", "Defect Evidence Energy", "缺陷证据能量"]
tags: [mesh-repair, watertight, inside-outside, voxel-embedding, graph-cut, self-intersection, orientation-free]
---

# Xiong et al. — Watertightization of Defective Mesh via Single-Cross Consistency (2026)

## TL;DR

**把「内外」当作未知量，用一个只依赖标注、不依赖朝向的局部判据去验证它：一条从内侧偏移到外侧偏移的测试线段，在形态良好的实体边界上应当**恰好穿越输入曲面一次**；穿 0 次 = 缺屏障（洞），穿 ≥2 次 = 几何有歧义（重叠 / 自交），穿 1 次但**很长** = 局部标注错了（对侧偏移跑到别处去了）。把这三件事写成一个面积加权的二值能量（Defect Evidence Energy），在体嵌入的胞上做「冻结系数 → 图割提议 → 整组翻转 + variable-depth 搜索」的交替优化，只接受真能量严格下降的更新；最后对界面做一次共形恒星细分把非流形点/边「雕掉」，得闭合的内嵌 PL 2-流形。**

- **问题设定**：输入是带洞、带自交、朝向不一致的三角面 $S$，嵌入一个体胞复形 $\mathcal T=(V,E,F,C)$（$S$ 与一部分胞面 $F_S$ 重合，网格剖分可以不一致）；目标是给每个胞一个标签 $x_c\in\{\text{IN},\text{OUT}\}$，其界面 $\Gamma(x)=\{f:\operatorname{adj}(f)=\{c,c'\}, x_c\neq x_{c'}\}$ 就是输出的水密壳。「哪边是内」不先从面朝向恢复，而是**直接优化标注**——因为「把一片朝外」本身就等价于「决定哪一侧是实体」。
- **测试线段（零偏移 half-face 表示）**：给定标注，$B(x)=F_S\cup\Gamma_{ni}(x)$，$\Gamma_{ni}=\Gamma\setminus F_S$；对每条内部面 $f$ 取两张 half-face $h=(f,c)$（按 $c$ 的外向定向、继承 $x_c$），$W(x)=\{(f,c): f\in F_S\cup\Gamma(x),\,c\in\operatorname{adj}(f)\}$。每个 half-face 取质心 $q_h$ 为唯一采样点，从 $W^{\rm IN}$ 到最近的 $W^{\rm OUT}$ half-face 质心连 $r_h=[q_h,q_{t(h)}]$（反向同理）；起点沿**入射胞质心方向**挪 $10^{-8}$ 倍胞心距以消歧义；交点计数 $k_h=\mathrm N(r_h,S)$，终点只在 $d_h\cdot n_{\text{target}}>0$ 时计入——$n_{\text{target}}$ 是**目标 half-face 由胞诱导**的外法线，**与输入三角形朝向无关**。
- **Defect Evidence Energy（式 13–15）**：$\lambda_h=1-\exp\!\big(-\ell_h/\max(\sqrt{A_h},\epsilon_A)\big)$，$\phi(h|x)=1$ 若 $k_h\neq1$；$=\lambda_h$ 若 $k_h=1,\ell_h>0$；否则 $0$。$E_{DE}(x)=\sum_{h\in W(x)} A_h\phi(h|x)=E_{input}(x)+E_{pair}(x)$，其中 $E_{pair}=2\sum_{f\in F\setminus F_S,\ \operatorname{adj}(f)=\{c,c'\}}\mathrm{Area}(f)[x_c\neq x_{c'}]$。**全 OUT 不是平凡零解**：它要付 $2\sum_{f\in F_S}\mathrm{Area}(f)$（每条输入支持面的两侧都吃零穿越罚），所以不需要内部种子。
- **优化（§3.3）**：外层主循环 = 评估并**冻结**当前 half-face 的 $\phi$ 系数 → 图割二值提议（源/汇 = IN/OUT；非输入面 n-link 容量 $2A_f$；输入 half-face 给一元项：保留原标注 $e_h=A_h\phi$、翻转 $A_h-e_h$；边界胞以无穷权固定 OUT；子问题 submodular，max-flow/min-cut 精确解）→ 重算**真**能量，严格下降才接受，否则丢弃并结束图割阶段；图割停后转**整组翻转**（经非输入面连通的最大同标签胞组）+ **Kernighan–Lin 式 variable-depth 搜索**（允许中途升高、在前缀里取最低）+ 增量评估与交点缓存；相对下降 $\le\tau=10^{-3}$ 停。接受步严格降能量且标注数有限 ⇒ **有限步终止**，但**无全局 / 局部最优证书**。
- **非流形细化（§3.4，Theorem 3.1）**：四面体嵌入下，对界面上的非流形顶点集 $V_{nm}$（含非流形边端点），每个目标 $v$ 按序对 $E_v$（内部边）→ $F_v$（不含 $E_v$ 边的内部三角形）→ $C_v$（不含前两者的 IN 四面体）做**共形恒星细分**，新点 $p=(1-\eta_{nm})v+\eta_{nm}b_\sigma$；然后把仍含 $v$ 的 IN 子四面体**重标 OUT**（等价于沿边界对 IN 区域做局部雕除）。**单趟遍历即得闭合、内嵌、无自交的 PL 2-流形**（证明见附录 A，Lemma A.1–A.4）。
- **实验**：AMD Ryzen 9 9900X + 64 GB；100 个水密参考形体（ABC 50 + Thingi10K 50）造 **800 个受控缺陷输入**（洞面积比 $\rho_H\approx1/5/10\%$、自交面扩张比 $\rho_{ext}\approx10/15/20\%$、Mixed、翻回面积比 $\alpha\approx10/30/50\%$）；Ours(Tet)=fTetWild 四面体嵌入，Ours(Poly)=VolumeMesher 多面体嵌入；对比 FF（flood fill，$L/100$、$L/300$、$L/1000$）、GWN（阈值 0.5、**不带**原方法的图割）、VM（VolumeMesher 默认设置）。
  - **方向无关性（Table 2/3）**：翻回面积比 10%→50% 下 Ours(Tet) 平均 $\mathrm{IoU_{IN}}$ 恒 **0.954**、$e_\triangle$ 恒 **0.049**；Ours(Poly) 恒 **0.958** / **0.107**；GWN 从 **0.699→0.123**（$e_\triangle$ 0.394→2.102），VM 从 **0.897→0.672**。
  - **几何缺陷（Table 2）**：自交 20% 时 Ours(Tet) 0.986 / Ours(Poly) 0.983 vs GWN 0.978 / VM 0.884；洞 10% 时 GWN 0.921 反超 Ours(Tet) 0.892 / Poly 0.898；Mixed 上 GWN 0.940 > Ours 0.922 / 0.929。FF 无阈值通吃：$L/300$ 自交 0.843–0.865 而洞只有 0.200–0.226。
  - **消融（Table 4，50 个 Thingi10K 二级洞）**：分辨率 $h/L=0.05/0.10/0.20$ → 0.9521/0.9452/0.9431（均值差 <1 个百分点）；罚项 zero-only **0.5932** → +multiple **0.9125** → +long **0.9521**。
  - **修复（Table 5，2,367 个输入：BPT 429 + MeshAnything V2 1,938）**：Ours(Tet) 与 Ours(Poly) 是**唯一** OB=NMV=NME=SI=0 的两行；Ours(Poly) CD1 0.004435 / CD2 0.012758 / $H_s$ 0.110979 / NC 0.965081 / $\bar q$ 0.426012 / 7.313 s；Ours(Tet) 0.004704 / 0.013199 / 0.113771 / 0.961032 / 0.785219 / 31.935 s；fTetWild 14.710 s（NMV 87,603、NME 276,385）；MeshFix 0.992 s（OB 92、SI 31,055）；VM 0.331 s（OB 30、NMV 12,298、NME 48,786、SI 8,345）。相对 VM，Ours(Poly) 的 CD1 / CD2 / $H_s$ 降 **72.5% / 59.8% / 31.6%**。
  - **失败与耗时**：2,367 个输入里 Ours(Tet) 失败 **4**、Ours(Poly) **60**、fTetWild 1、MeshFix 165，VM 全出；4 例都是分类器**没给出任何 IN 胞**（Fig. 7）；Poly 多出的 56 例主要来自 VolumeMesher 精确有理嵌入转浮点后出现退化/翻面胞。表 6：输入 1,197 / 1,202 / 1,936 三角的三个模型，Tet 嵌入 32,558 / 170,245 / 249,312 胞 → 5.786 / 28.467 / 63.916 s；Poly 嵌入 4,166 / 25,766 / 9,957 胞 → 0.647 / 2.121 / 1.641 s。
- **冷水**：① **依赖共形体嵌入**（规模与质量由外部后端决定，fTetWild / VolumeMesher 都不在本文内）；② **大开口 + 薄几何有歧义**——强压缩的洞兔（Fig. 8）边界会贴着洞缘内壁走而不是把洞封上，因为面积加权更偏爱更小的内部界面；③ **非凸、无证书**（variable-depth 只查受限邻域，$\tau$ 会留下未探索的改进）；④ **不是全面领先**：洞 10% 与 Mixed 上输给 GWN（阈值版），GWN 基线还被作者去掉了图割；⑤ **按成功输出统计**（4 / 60 个失败不在均值里）；⑥ 速度比 MeshFix / VM 慢 1–3 个量级（但后两者留下缺陷）；⑦ Ours(Poly) 三角质量 $\bar q$ 0.426 明显低于 Ours(Tet) 0.785（输入保形嵌入留下狭长三角形）。
- **一句话定位**：[[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]] 把体素化的「内外」定成**奇偶计数**（射线穿几次）；[[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|GWN 2013]] 把它定成**朝向加权的立体角积分**；本文又回到「数穿越次数」，但问的问题反过来了——不是「这条射线穿了几次（奇=内）」，而是「**一条测试线段应该恰好穿一次**」，并且把这个判据当作**标注的函数**去全局优化。

![[Research/Files/Pictures/Xiong 2026 — 图1 缺陷输入与水密修复对照.png]]
**读图**：左 = 缺陷输入（红 = 开边界、橙 = 自交曲线、黑 = 背面朝外）；中 = 三组 (a)–(c) 对照：每组左是输入、右是修好的对应区域；右 = 对 VolumeMesher 多面体嵌入分类 + 界面后处理后的 Ours(Poly) 结果。（Fig. 1，Xiong et al. 2026）

## Problem

**输入**：三角面 $S$，缺陷是洞（缺失面）、缝隙、自交、面朝向不一致，以及由此导致「实体边界被遮蔽」；$S$ 嵌入在一个有界体胞复形 $\mathcal T$ 里（$S$ 与胞面集合 $F_S$ 重合，两者剖分可以不同）。**输出**：一个与输入几何一致的**实体内外解释**（每个胞 IN/OUT）及其界面 $\Gamma(x)$ —— 闭合、流形、无自交的水密网格。

三个点决定了这题的难处：

1. **朝向与内外是耦合的**：要「把一片朝外」就必须先决定哪一侧属于实体；所以不能先恢复朝向再分类（这正是 fTetWild 用 GWN 过滤、VolumeMesher 用朝向派生图割代价、VPR 用可见性估补丁朝向的共同前提，也是它们在 $\alpha$ 变大时崩坏的原因）。
2. **局部修复在缺陷重叠时组合不起来**：补洞要合适的边界环（Liepa 2003），自交的切-缝（Attene 2014）本身不补缺失几何——洞 + 自交 + 翻面叠在一起时，局部算子的前提互相破坏。
3. **全局体素化重建的老问题**：把曲面嵌进体网格后，胞分类要么依赖输入朝向（GWN / VolumeMesher 的 cost），要么依赖采样与分辨率（奇偶计数的洞/穿插/薄壁问题）；而且「体素里的面积 / 距离」与「几何保真」是两笔账。

## Historical Context

- **1994 Turk & Levoy（zippering）**：多扫描拼接的局部缝合——局部修复的传统起点。
- **1996 Curless & Levoy（VRIP）**：体素化 + 占用区间（沿视线取最强证据）重建水密模型——体域路线的祖先。
- **1999 投稿 / 2003 发表 [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]]**：**用「体素化」当修复与拓扑简化手段**：奇偶计数（射线穿奇数次 = 内）多方向投票 + ray stabbing 合并穿插 + 3D 形态学开闭（可指定消去特征的尺寸）+ Marching Cubes 提取 + QEM。**本文把它列为 [43]（体素 / 形态学一路）**；它确立了「先转体域、再变回面」的范式，但**没有优化**——内外来自投票，没有全局能量。
- **2006 Hornung & Kobbelt**：非均匀采样点云、无法线，体方法造水密模型（图割形式的一支，[26]）。
- **2010 Attene（MeshFix）**：轻量级局部修复（删 / 补 / 缝合），工程上最常用的开源修复工具。
- **2013 [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson, Kavan & Sorkine-Hornung 2013]]**：把内外判定从「打一条射线」变成「所有权方向的射线平均」——广义绕数 $w(p)$，并说明阈值 0.5 在重复面片处失效、必须上图割。**代价是依赖朝向**（翻转面片会让 $w$ 剧烈失真）；本文正是从这个缺陷切入。
- **2018 [[Barill 2018 — Fast Winding Numbers for Soups and Clouds|Barill et al. 2018]]**：绕数的 $O(\log n)$ 树近似；同样以 $\hat n$ 为前提。
- **2020 Hu 等（fTetWild，[27]）**：野外四面体网格化，内部分类靠 GWN 过滤（朝向敏感）；**2020 Huang 等（ManifoldPlus，[28]）**：三角汤 → 水密流形。
- **2021 Diazzi & Attene（VolumeMesher，[20]）**：共形多面体网格化（精确有理数嵌入；图割代价由朝向派生）——本文的 Ours(Poly) 后端与 VM 基线。
- **2023 Diazzi 等（[21]）**：鲁棒约束 Delaunay 四面体化。
- **2024 Zheng 等（Visual-Preserving Mesh Repair，[63]）**：先从可见性估补丁朝向，再做图割。
- **2025 Weng 等（BPT，[58]）与 Chen 等（MeshAnything V2，[15]）**：自回归网格生成器**不保证水密与朝向**——本文的 2,367 个真实修复输入（也是动机：修复下游）。
- **2026 Spainhour & Weiss（[52]）**：用广义绕数做 NURBS 裁剪曲面的包含查询——绕数路线的同代延伸。

## Previous Work

1. **局部曲面修复**：Liepa 2003 补洞（依赖好边界环）；Attene 2014 自交直接修复（切 / 缝）；Gumhold 等 2003 无交简化。缺点是缺陷重叠时前提互斥。
2. **全局体素 / 体方法**：Curless & Levoy 1996、Nooruddin & Turk 2003（奇偶 + stabbing + 形态学）、Hornung & Kobbelt 2006（图割）、fTetWild 2020、ManifoldPlus 2020、VolumeMesher 2021。优点是能处理非流形 / 自交 / 开边；缺点是分类要么依赖朝向（GWN / VolumeMesher / VPR），要么依赖投票 / 分辨率（奇偶）。
3. **绕数法**：Jacobson 2013（精确 / 图割）、Barill 2018（快速）、Spainhour & Weiss 2026（NURBS 包含查询）。**都依赖朝向 $\hat n$**（或至少依赖一个一致的符号规范）。
4. **体图割**：[20, 26, 63]。作者点名：**VolumeMesher 用约束面法线、VPR 先估补丁朝向**；本文的不同在于测试线段**只依赖标注**，既不读输入朝向也不估恢复朝向。
5. **混合 / 特定类型**：双调和场补全（Argudo 2015）、投影优化（ManifoldPlus 2020）、NURBS 的局部修补 + 体 / 保护球重建（[1, 14, 16]）。

## Core Idea

### ① 单次穿越一致性（single-cross consistency）

形态良好的实体边界有一个局部性质：围绕边界上一点，有两条无穷近的偏移——一条标外、一条标内；从一个偏移上的点到它在**对侧偏移上的最近点投影**的短线段，应当与边界**恰好相交一次**（原文：*a short segment connecting a point on one offset to its closest-point projection on the opposite offset crosses the boundary exactly once*）。三类违反各有几何含义（Fig. 2）：

| 违反 | 几何含义 |
|---|---|
| **零次穿越** | 缺少屏障：洞 / 缺面 |
| **多次穿越** | 几何歧义：重叠、自交 |
| **单次但很长** | 局部标注错了——输入面片两侧被标成同一侧，对侧偏移不在近处，只能连到很远的非局部目标 |

**关键**：这个判据只依赖「候选的内外标注」与「测试线段与输入几何的交点」，**不依赖输入朝向也不依赖恢复出来的朝向**。这就是把「朝向」从前提里删掉的那一步。

### ② 偏移 → 零偏移 half-face：把「偏移面」消掉

式 (6) 的 $\mathcal E_a(x)=\sum_{\sigma\in\{I,O\}}\int_{W_a^\sigma(x)}\phi_a(p|x)\,\mathrm dA(p)$ 需要构造偏移面——那本身就是难题。观察：偏移越小越准确，极限 $a\to 0$ 的 $W^{I},W^{O}$ 与输入面 / 内外边界**重合、只差朝向**。于是引入 **half-face** $h=(f,c)$：内部面 $f$ 属于胞 $c,c'$，$h$ 是 $f$ 的、按 $c$ 外向定向并继承 $x_c$ 的副本。

$$W(x)=\{(f,c): f\in F_S\cup\Gamma(x),\ c\in\operatorname{adj}(f)\}$$

输入支持面**两侧都保留**，非输入面只在它属于 $\Gamma_{ni}$ 时贡献。$W^{I}(x)=\{h\in W: x_{c(h)}=\text{IN}\}$，$W^{O}$ 同理。**这就是「零偏移」的离散替身**：不用造偏移面，两个 half-face 的质心就代表了对侧。

### ③ 一个采样点 + 三个罚项

每个 half-face 取质心 $q_h$ 为唯一采样（式 11–12 的一点求积）；对 $h\in W^I$ 取质心最近的 $W^O$ half-face $t(h)$ 连 $r_h=[q_h,q_{t(h)}]$（$W^O\to W^I$ 同理）——用**最近质心**近似最近点投影。除非目标就是共位对侧 half-face，否则把起点沿入射胞质心方向移 $10^{-8}$ 倍胞心距（减少源面处的歧义）。交点计数 $k_h=\mathrm N(r_h,S)$；非零线段落在 $S$ 上时，终点**仅在 $d_h\cdot n_{\text{target}}>0$ 时计入**——$n_{\text{target}}$ 是目标 half-face 由胞诱导的外法线，**因此端点约定与输入朝向无关**。若对侧偏移集合为空则 $k_h=0$（没有目标）。

长度权 $\lambda_h = 1-\exp\!\big(-\ell_h/\max(\sqrt{A_h},\epsilon_A)\big)$：零长度处为 0、归一化长度变大时趋于 1 —— **量纲被 $\sqrt{A_h}$ 消掉**（局部面尺度做尺子）。

### ④ Defect Evidence Energy：全 OUT 不是零解

$$E_{DE}(x)=\sum_{h\in W(x)}A_h\phi(h|x),\qquad \phi(h|x)=\begin{cases}1,&k_h\neq1\\ \lambda_h,&k_h=1,\ \ell_h>0\\ 0,&\text{otherwise}\end{cases}$$

把输入支持的 half-face 固定集记 $H_S=\{(f,c):f\in F_S,\ c\in\operatorname{adj}(f)\}$，拆成两块：

$$E_{DE}(x)=\underbrace{\sum_{h\in H_S}A_h\phi(h|x)}_{E_{input}(x)}+\underbrace{2\sum_{f\in F\setminus F_S,\ \operatorname{adj}(f)=\{c,c'\}}\!\!\mathrm{Area}(f)[x_c\neq x_{c'}]}_{E_{pair}(x)}$$

**这里有一句值得记住的话**（原文 §3.2.2）：只最小化非输入界面 $\Gamma_{ni}$ 的面积，全 OUT 标注就是零代价，所以需要内部种子或别的约束才能排除平凡解；**而本文的能量在输入支持面上评估与标注相关的对应关系** —— 全 OUT 要付 $2\sum_{f\in F_S}\mathrm{Area}(f)$（每条输入支持面的两侧都吃零穿越罚）。**不需要种子**是能量设计顺带买到的。

注意 $E_{pair}$ 正是图割/Potts 型二值项（相邻异标 = $2\mathrm{Area}(f)$），这为下一步留下接口。

### ⑤ 优化：冻结 -> 图割提议 -> 整组改进

- **图割提议（§3.3.1）**：对当前标注 $x^{(q)}$ 建 $W(x^{(q)})$、算并**冻结** $\phi$ 系数。在 $\mathcal T$ 的对偶图上建二值图（节点 = 胞，源 / 汇 = IN / OUT）：每条非输入面 $f$ 的 n-link 容量 $2\,\mathrm{Area}(f)$；参与计算的边界胞以**无穷权固定 OUT**；输入支持的 half-face 提供一元项——保留当前标注花 $e_h=A_h\phi(h|x^{(q)})$、翻转花 $A_h-e_h$，按胞汇总成 $D_c(y_c\mid x^{(q)})$，用源/汇 t-link 编码。提议能量 $\tilde E_q(y)=\sum_c D_c(y_c\mid x^{(q)})+\sum 2\mathrm{Area}(f)[y_c\neq y_{c'}]$ 是 **submodular** 的，min-cut 精确解。**每次切完都要重建 half-face 集并算真 $E_{DE}$**：严格更低才接受并进入下一轮，否则丢弃、保留原标注并结束图割阶段。
- **整组翻转 + variable-depth（§3.3.2）**：图割停后，定义**组** = 经非输入面连通的最大同标签胞集，整组翻转；贪心接受下降最大的组翻转（含边界胞的组永远固定 OUT）。为了逃出「没有单组翻转能降」的局部极小，用 **Kernighan–Lin 式 variable-depth 搜索**：每步选「与之前所有已选翻转合并后能量最低」的可动组，**选中即锁**；贪心允许能量中途升高；建出 $m$ 个翻转的序列后**评估每个前缀**、保留最低的前缀，只有严格低于起点才接受，否则整条丢弃。
- **增量评估 + 交点缓存**：候选只更新「存在性或投影受影响」的 half-face，其余贡献复用；交点计数按（源 half-face，目标 half-face）缓存（$S$ 固定）。$E'=E-\sum_{h\in D}e_h+\sum_{h\in D}e'_h$（缺席 half-face 贡献记 0）。
- **终止**：外层主循环先存 $\text{old}$，跑完「图割 + 整组」后全量评估 $\text{new}$，严格下降才接受；接受后若相对下降 $\frac{E_{old}-E_{new}}{\max(|E_{old}|,\epsilon)}\le\tau$（实现 $\tau=10^{-3}$）则终止。**每次接受都严格降真能量且标注数有限 ⇒ 有限步终止；但高度非凸 ⇒ 无全局最优保证。**

### ⑥ 界面提取与非流形细化（Theorem 3.1）

提取 $\Gamma(x)$，面按 IN 胞外向定向。**在有效嵌入（无翻面 / 退化胞）下，界面自动闭合且无自交**——因为它是若干互不重叠四面体 / 多面体的并的边界。剩下的是**非流形点 / 边**（奇点属于 IN 胞的边界），用「局部雕除 IN 区域」去掉：

1. 若 $V_{nm}$ 关联的胞是多面体，先用**共享面一致三角化**把它们四面体化。
2. 对目标顶点 $v$（$I_v$ = 关联 IN 四面体）：$E_v$ = 关联 $v$ 的「内部边」（属于至少一个 $I_v$ 中的四面体、且不在当前界面 $\Gamma$ 上）；$F_v$ = 关联 $v$ 的「内部三角形」中**不含 $E_v$ 的边**的；$C_v$ = $I_v$ 中**既不含 $E_v$ 的边也不含 $F_v$ 的三角形**的四面体。
3. 按 $E_v\to F_v\to C_v$ 顺序做**共形恒星细分**（在每个单纯形相对内部插点，$p=(1-\eta_{nm})v+\eta_{nm}b_\sigma$，$0<\eta_{nm}<1$，$b_\sigma$ 为其余顶点的重心），并一致细分所有关联四面体。
4. 把所有**仍含 $v$ 的 IN 子四面体重标 OUT** —— $v$ 从界面上被「雕掉」，其原边界片被细化的嵌入面替代。
5. **Theorem 3.1**：$\mathcal T_0$ 有限、内嵌、共形、非退化、实现是三维 PL 流形；IN 胞之并非空且严格在计算域内部；$V_{nm}$ 含全部非流形顶点与非流形边端点 ⇒ **对 $V_{nm}$ 单趟遍历即得闭合、内嵌、无自交的 PL 2-流形 $\Gamma_N$**。附录 A 由 Lemma A.1（重标前：每个 $t\in I_v$ 都被细分；原界面子复形不变；插入点都在 $\operatorname{Int}\Omega$）、A.2（重标后 $v$ 不再关联 IN 胞；旧 IN 内点仍是 IN 内点）等推进。

## Technical Approach

### 实验设置（§4）

- **受控基准（Table 1）**：100 个水密流形参考实体（ABC 50 + Thingi10K 50），只用于评估，造出 **800 个缺陷变体**：
  - Hole：随机删面，删面积比 $\rho_H = A_{del}/A_{ref}\approx 1\%,5\%,10\%$（ABC 150 + Thingi10K 150）；
  - Self-intersection：ABC 的 B-rep 邻面参数域扩张后重新三角化，面积扩张比 $\rho_{ext}=A_{after}/A_{before}-1\approx 10\%,15\%,20\%$（ABC 150）；
  - Mixed：Level-2 hole + Level-2 self-intersection（ABC 50）；
  - Orientation：先造 Level-2 洞，再把面聚成补丁、随机翻部分补丁，翻回面积比 $\alpha\approx10\%,30\%,50\%$（ABC 150 + Thingi10K 150）。
- **度量**：$D$ 为评估嵌入覆盖的域，$\hat\Omega,\Omega^\ast$ 为预测 / 参考 IN 区域；$V_{TP}=\mathrm{Vol}(\hat\Omega\cap\Omega^\ast)$、$V_{FP}=\mathrm{Vol}(\hat\Omega\setminus\Omega^\ast)$、$V_{FN}=\mathrm{Vol}(\Omega^\ast\setminus\hat\Omega)$；$\mathrm{IoU_{IN}}=V_{TP}/(V_{TP}+V_{FP}+V_{FN})$，$e_\triangle=(V_{FP}+V_{FN})/\mathrm{Vol}(\Omega^\ast)$（可 >1）。用**体积加权采样**估计：四面体直接采、多面体只为评估细分成四面体，每四面体采固定点数、点权 = 四面体体积 / 采样数，点是否在参考实体内用干净水密网格的 point-in-solid 查询判。每个表项是指定子集内逐输入值的算术平均。
- **对比**：FF（外洪泛，三档空间阈值 $L/100$、$L/300$、$L/1000$，$L$ 为包围盒对角线）；GWN（[29]，阈值 0.5，**按作者说明不带原方法的图割**）；VM（[20] 默认设置）。两个后端都用**默认输入参数**（VolumeMesher 造与原始几何**保形**的嵌入，fTetWild 允许几何近似）。

### Table 2 —— 平均采样 $\mathrm{IoU_{IN}}$（越高越好）

| 方法 | 洞 1% | 洞 5% | 洞 10% | 自交 10% | 自交 15% | 自交 20% | Mixed | 翻 10% | 翻 30% | 翻 50% |
|---|---|---|---|---|---|---|---|---|---|---|
| FF（$L/100$） | 0.481 | 0.362 | 0.343 | 0.605 | 0.592 | 0.579 | 0.374 | 0.358 | 0.358 | 0.358 |
| FF（$L/300$） | 0.226 | 0.211 | 0.200 | 0.865 | 0.843 | 0.845 | 0.248 | 0.212 | 0.212 | 0.212 |
| FF（$L/1000$） | 0.106 | 0.098 | 0.096 | 0.748 | 0.685 | 0.613 | 0.102 | 0.098 | 0.098 | 0.098 |
| GWN | 0.979 | 0.959 | **0.921** | 0.989 | 0.982 | 0.978 | **0.940** | 0.699 | 0.305 | 0.123 |
| VM | 0.987 | **0.962** | 0.918 | 0.938 | 0.916 | 0.884 | 0.841 | 0.897 | 0.812 | 0.672 |
| Ours (Tet) | 0.987 | 0.955 | 0.892 | 0.992 | 0.990 | 0.986 | 0.922 | 0.954 | 0.954 | 0.954 |
| Ours (Poly) | **0.992** | 0.952 | 0.898 | **0.995** | **0.986** | **0.983** | 0.929 | **0.958** | **0.958** | **0.958** |

### Table 3 —— 平均参考归一化对称差 $e_\triangle$（越低越好，可 >1）

| 方法 | 洞 | 自交 | Mixed | 翻 10% | 翻 30% | 翻 50% |
|---|---|---|---|---|---|---|
| FF（$L/100$） | 1.113 | 1.214 | 1.455 | 1.159 | 1.153 | 1.160 |
| FF（$L/300$） | 0.842 | 0.237 | 0.860 | 0.843 | 0.843 | 0.843 |
| FF（$L/1000$） | 0.902 | 0.322 | 0.904 | 0.904 | 0.904 | 0.905 |
| GWN | **0.048** | 0.018 | **0.066** | 0.394 | 1.300 | 2.102 |
| VM | 0.050 | 0.109 | 0.219 | 0.166 | 0.360 | 0.893 |
| Ours (Tet) | 0.056 | **0.011** | 0.080 | **0.049** | **0.049** | **0.049** |
| Ours (Poly) | 0.104 | 0.013 | 0.079 | 0.107 | 0.107 | 0.107 |

**读法**：无翻面时 Ours 与 GWN / VM 的 IoU 同量级（洞 10% 与 Mixed 还略输 GWN）；**翻面一上，GWN 崩（0.699→0.123）、VM 掉（0.897→0.672）、Ours 纹丝不动（0.954 / 0.958）** —— 整张表最值钱的一列，正是「判据里不含 $\hat n$」的直接证据。FF 则是另一个故事：阈值调大对洞好、对自交坏，**没有一档通吃**（$L/300$ 自交 0.843–0.865，洞只有 0.200–0.226）。

### Table 4 —— 消融（50 个 Thingi10K 二级洞输入，Ours(Tet)）

| 分辨率 $h/L$ | 均值 | 中位 | | 生效罚项 | 均值 | 中位 |
|---|---|---|---|---|---|---|
| 0.05 | **0.9521** | **0.9800** | | 仅零次穿越 | 0.5932 | 0.8796 |
| 0.10 | 0.9452 | 0.9753 | | + 多次穿越 | 0.9125 | 0.9788 |
| 0.20 | 0.9431 | 0.9749 | | + 长线段 | **0.9521** | **0.9800** |

**读法**：目标边长变化 4 倍，均值只差 <1 个百分点（**分类对嵌入分辨率相对不敏感**）；而罚项从「只罚零穿越」到加「多次穿越」跳 +0.32、再加「长线段」到 0.9521 —— **三个罚项各自都在工作**（只罚零穿越根本不够）。

### Table 5 —— 修复（2,367 个输入；OB / NMV / NME / SI 为累计总数，其余为均值）

| 方法 | OB ↓ | NMV ↓ | NME ↓ | SI ↓ | CD1 ↓ | CD2 ↓ | $H_s$ ↓ | NC ↑ | $\bar q$ ↑ | 时间 (s) ↓ |
|---|---|---|---|---|---|---|---|---|---|---|
| Ours (Tet) | **0** | **0** | **0** | **0** | 0.004704 | 0.013199 | 0.113771 | 0.961032 | **0.785219** | 31.935 |
| Ours (Poly) | **0** | **0** | **0** | **0** | **0.004435** | **0.012758** | **0.110979** | **0.965081** | 0.426012 | 7.313 |
| fTetWild | 0 | 87,603 | 276,385 | 0 | 0.042650 | 0.075597 | 0.276935 | 0.846771 | 0.849295 | 14.710 |
| MeshFix | 92 | 0 | 0 | 31,055 | 0.083353 | 0.143440 | 0.447644 | 0.819720 | 0.541512 | 0.992 |
| VM | 30 | 12,298 | 48,786 | 8,345 | 0.016122 | 0.031718 | 0.162212 | 0.865977 | 0.455464 | 0.331 |

**读法**：① 只有两行 Ours 是 **OB=NMV=NME=SI=0**（SI 用精确谓词 [49] 判交对）；② fTetWild 的 `-manifold-surface` 选项靠**劈边 / 复制顶点**去非流形，重合接触在原位置被精确 SI 判成自交（作者点名）；③ 几何距离上 Ours(Poly) **最优**，Ours(Tet) 第二；相对最好的基线 VM，CD1 / CD2 / $H_s$ 降 **72.5% / 59.8% / 31.6%**；④ 代价是时间：7.3 s（Poly）比 VM 慢 22×——但 VM 留下 30 个开边、12,298 个非流形顶点、48,786 个非流形边、8,345 对自交；⑤ Ours(Poly) 的 $\bar q=0.426$ 暴露保形嵌入的狭长三角形，fTetWild 的 0.849 是靠重网格化换来的（同时引入几何偏差）。

### Table 6 —— 输入三角数、嵌入胞数、耗时（三个模型）

| 模型 | 三角数 | Tet 胞数 | Tet 耗时 (s) | Poly 胞数 | Poly 耗时 (s) |
|---|---|---|---|---|---|
| #1 | 1,197 | 32,558 | 5.786 | 4,166 | 0.647 |
| #2 | 1,202 | 170,245 | 28.467 | 25,766 | 2.121 |
| #3 | 1,936 | 249,312 | 63.916 | 9,957 | 1.641 |

**读法**：输入三角数几乎相同（#1 1,197 vs #2 1,202），胞数差 5 倍、Tet 耗时差 5 倍 ⇒ **决定耗时的是嵌入规模，不是输入面数**；#3 的 Poly 嵌入反而比 #2 小所以更快。另一层：Poly 的胞数比 Tet 少一个量级（保形多面体把平面区域并成大胞），这也解释了 7.3 s vs 31.9 s。

### 失败例与局限（§5.1）

- **2,367 个输入上的失败数**：Ours(Tet) 4、Ours(Poly) 60、fTetWild 1、MeshFix 165，VM **全部出网格**。4 个共同失败都是分类器**没产生 IN 胞**（Fig. 7）——没有界面可提。Poly 多出的 56 例主要来自 **VolumeMesher 精确有理嵌入转浮点**后出现退化 / 翻面胞（实现检测到就终止，不提取边界）。
- **大开口与薄几何（Fig. 8）**：洞兔三种高度压缩——原高与中等压缩时边界贴近开口闭合；**强压缩时边界沿洞缘内壁走而不封洞**。作者归因于 $E_{DE}$ 的**面积加权**：更小的内部界面比洞口封盖代价更低。⇒ 「算出来的实体」同时依赖可用几何与目标函数，**不必等于你想要的那个形状**。
- **非凸无证书**：最近对侧对应随标注变，能量高度非凸；variable-depth 只查受限邻域；$\tau$ 停止可能留下可改进之处；**返回的是近似局部解，没有局部 / 全局最优证书**。
- **可扩展性**：依赖共形体嵌入，复杂输入 → 大胞复形 → 投影查询、图割、整组细化都变贵；自适应嵌入与更高效的候选评估列为未来工作。

![[Research/Files/Pictures/Xiong 2026 — 图2 单次穿越一致性及其三种违反.png]]
**读图**：(a) 零次穿越（洞或几何歧义）；(b) 多次穿越（重叠 / 自交）；(c) 长射线——当一个局部输入面片的两侧被标成**同一标签**时，对侧标签的目标在别处，产生非局部线段；(d) 一致标注下，两条对侧偏移之间的测试线段恰好穿一次。**（c）这一格解释了为什么只数交点不够、还要长度权 $\lambda_h$**。（Fig. 2，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图3 二维嵌入上的零偏移测试线段.png]]
**读图**：二维嵌入上的零偏移测试线段（绿 / 淡蓝胞 = IN / OUT，实线 = 输入边界，虚线 = 非输入界面）：(a) 非输入界面两侧的共位采样给出**零长度**线段、与输入无交；(b) 线段与重叠的输入边相交**两次**；(c) 长线段连到**非局部**的对侧偏移目标、只相交一次。**三种情况正好对应 $\phi=0$、$\phi=1$、$\phi=\lambda_h$。**（Fig. 3，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图4 体素嵌入上的缺陷证据优化.png]]
**读图**：三维体嵌入上的优化过程：(a) 缺陷输入（黑）在胞复形里；(b) **全 OUT 初始化**——没有内层目标，输入支持的 half-face 吃零穿越罚；(c) **迭代图割**引入 IN 胞（绿），红 / 橙 / 紫箭头 = 零次穿越 / 多次穿越 / 长单次穿越线段，黑点 = 输入交点，非输入界面面贡献成对代价；(d) **整组细化**进一步降低真能量。**四格就是算法的一张连环画。**（Fig. 4，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图5 受控缺陷下的内外分类对照.png]]
**读图**：受控缺陷下「IN 胞边界」的对照（从左到右：缺陷输入 / FF $L/300$ / GWN 0.5 / VM / Ours(Tet) / Ours(Poly) / GT；红 = 开边界、橙 = 面间相交、黑 = 背面朝外）。行：两个三级洞、一个三级自交、两个三级朝向翻转变体、一个 Mixed。**Ours(Poly) 在前五行最贴 GT，但最后一行（Mixed）保留了多余几何**；GWN 在后两行翻面例里明显丢面 / 改形状。**这张图同时是第一 ADV 与第一冷水。**（Fig. 5，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图6 自回归生成网格的修复结果对照.png]]
**读图**：四个真实缺陷输入上的修复对照（左起：缺陷输入 / MeshFix / VM / fTetWild / Ours(Tet) / Ours(Poly)）；上两行是本文的**有利例**，下两行是不利例；每个输出标注 $(H_s,\mathrm{CD1},\mathrm{CD2},\mathrm{NC},\bar q)$，黑色 = 背面朝向。**读法：上两行看 Ours(Poly) 把噪声与缺口收干净，下两行看它把薄结构 / 细节也一起抹掉（几何保真的代价）。**（Fig. 6，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图8 大开口与薄几何的歧义.png]]
**读图**：大开口 + 薄几何的歧义：上排 = 缺陷输入（红 = 开边界，洞兔在三个高度压缩）；下排 = 算出的 IN 胞边界。**随着洞区占比变大（左→右），边界从「在洞口附近闭合」变成「沿洞缘内壁走、不封洞」**——面积加权偏爱更小的内部界面。**这是全篇最诚实的一张失败图。**（Fig. 8，Xiong et al. 2026）

## Key Contribution

1. **一个不看朝向的内外判据**：单次穿越一致性（$k_h=1$ 且 $\ell_h$ 短）——只依赖候选标注与输入几何，**不需要输入朝向、也不恢复朝向**；端点记数用胞诱导法线，把朝向从判据里彻底拿掉。
2. **零偏移 half-face 表示**：把「两侧偏移面」换成 $W(x)$（每条内部面两张 half-face，继承胞标签），**避开了构造偏移面**这个难题。
3. **Defect Evidence Energy**：面积加权、三个罚项（零穿越 / 多次穿越 / 长单次穿越）；$E_{input}+E_{pair}$ 的拆分让 **全 OUT 不成为平凡零解**（不需要种子），且成对项天然是图割可表达的。
4. **交替优化**：冻结系数 → submodular 图割精确提议 → 真能量严格下降才接受 → 整组翻转 + Kernighan–Lin variable-depth 搜索 → 增量评估与交点缓存；有限步终止，无最优证书。
5. **非流形细化定理（Theorem 3.1）**：一次遍历 $V_{nm}$，按 $E_v\to F_v\to C_v$ 共形恒星细分 + 重标 OUT，即得闭合内嵌无自交的 PL 2-流形；几何变化受 $\Gamma_0$ 约束。
6. **两种嵌入后端上的实测**：同一分类器跑 fTetWild 四面体嵌入与 VolumeMesher 多面体嵌入，给出「分类精度 vs 嵌入分辨率不敏感（<1 pt）/ 几何保真与三角质量互换」的对照；在 2,367 个自回归生成网格上是唯一 0 缺陷的一族。

## Why It Works

1. **判据从「朝向的函数」变成「标注的函数」**：测试线段的端点选自从 $W^I$ 到 $W^O$ 的最近质心；终点记数条件用 $d_h\cdot n_{\text{target}}>0$，$n_{\text{target}}$ 由**胞**（不是三角形）诱导。**输入面怎么翻都不进这个判据**——这是方向无关性的机制，不是实验结果。
2. **三种违反各有几何对应**：0 次 = 缺屏障；≥2 次 = 歧义；1 次但长 = 局部两侧标成同一侧。所以能量不是「像不像」，是「**边界在这个标注下是否讲得通**」。
3. **全 OUT 有正代价**：因为 $E_{input}$ 在输入支持面上给每条面两侧记零穿越罚（$2\sum_{F_S}A_f$），全 OUT 不是零解 —— **能量自己禁止了平凡解**，不用内部种子（与只最小化 $\Gamma_{ni}$ 面积的做法对照）。
4. **子问题可解 + 只收真下降**：冻结 $\phi$ 后二值能量 submodular（成对项 $2A_f[x_c\neq x_{c'}]$ 满足正则条件），min-cut 精确；接受步严格降真能量，标注有限 ⇒ 终止；中途允许升高（variable-depth）⇒ 能过不利中间态。
5. **界面自动闭合无自交**：有效嵌入下 $\Gamma(x)$ 是互不重叠胞并的边界（集合论层面就无交）；非流形只是「两个 IN 区在一点/一边相触」，**局部雕除 IN 区域**（恒星细分后把仍含 $v$ 的 IN 子胞重标 OUT）即可在不产生新奇点的前提下拆开。

## Limitations

- **必须有一个共形体嵌入**：分辨率、质量、是否保形都来自外部后端（fTetWild / VolumeMesher）；复杂输入会造出大胞复形，投影查询 / 图割 / 整组细化都跟着变贵。没有自适应嵌入。
- **大开口与薄几何的歧义**：面积加权偏爱更小的内部界面 ⇒ 强压缩的洞兔沿内壁走（Fig. 8）——**输出依赖目标函数，不必是「你想要的」形状**。
- **非凸、无证书**：只保证「每步严格降 + 有限步终止」；不保证局部 / 全局最优；$\tau=10^{-3}$ 与受限邻域的 variable-depth 都会漏改进。
- **失败模式**：4 个输入无任何 IN 胞（无输出）；Ours(Poly) 多出 56 个失败来自精确有理 → 浮点转换的退化 / 翻面胞（实现直接终止）。
- **按成功输出统计**：Table 5 的均值只算成功生成的输出（4 / 60 个失败不计入）；作者的注释也说明运行时间不是受控的速度基准（嵌入缓存、线程、内部校验各不相同）。
- **不是全面领先**：洞 10%（GWN 0.921 vs 0.892 / 0.898）与 Mixed（0.940 vs 0.922 / 0.929）都输给 GWN；而 GWN 基线是**去掉图割的阈值版**（作者明说），所以「方向无关性」那一栏的优势里混有「GWN 缺图割」的成分（但 GWN 崩坏的主因是绕数依赖朝向，这是机制层面的）。
- **三角质量**：Ours(Poly) $\bar q=0.426$（保形嵌入的狭长三角形），Ours(Tet) 0.785。

## Game Development Relevance

- **什么资产需要它**：① 角色 / 配件的「叠加堆」——衣饰、毛发片、武器与身体互相穿插（正是 Fig. 1 那类图）；② 摄影测量 / 扫描重建的洞与自交；③ CAD 导入的硬表面（T-joint、double wall、非流形边）；④ 自回归生成式 3D（BPT / MeshAnything V2 的输出**不保证水密与朝向**，本文 2,367 个输入就是它们产出的）。
- **为什么游戏要水密**：① 物理资产的质量属性 / 惯量张量 / 浮力 / 破碎预计算都从封闭边界用散度定理积分，开边与翻面会直接算错；② 三角网格碰撞（尤其 concave / 内部穿透）需要明确的内外；③ 布尔、剖切（section / bisect）、体素化（GI 探针、SDF 距离场烘焙、声音遮挡）都以「哪边是内」为输入。
- **与现成体素工具的关系**：Blender voxel remesh / ZBrush DynaMesh / Houdini VDB 的「体素化 → 等值面」是 Nooruddin 那一路（体域做形态学 / 二值化），那里的内外要么来自距离场符号（**需要先有闭合曲面**）、要么靠 at least one face normal。**对开放 / 穿插的脏输入，「体素化」本身解决不了内外；本文给的正是那个分类器**，可以挂在任何共形体嵌入后端上。
- **定位**：离线 / 导入期 / 生成式后处理（7.3 s / 模型，Poly；31.9 s，Tet；对比 MeshFix 0.99 s、VM 0.33 s）。**不是运行时**：游戏内碰撞预算 1–2 ms，差 4 个量级。
- **可搬走的判据**：**「任何一个内外判定，先问它在面片翻转下变不变」**——GWN 翻面就崩（0.699→0.123）是因为绕数里住着 $\hat n$；本文翻面不变是因为判据只吃交点计数与胞诱导法线。做资产 checker 时可以直接测这条不变性。

## Unreal Engine Relevance

- **UE 侧没有这条线的一等公民**：Geometry Script / Dynamic Mesh（UE 5.1+）给的是**局部**修复（焊接、补洞、重算法线、删退化）、以及凸包 / 凸分解碰撞；Modeling Mode 的修复类工具同样是局部算子。**「整堆穿插 → 全局内外分类」没有内置**。
- **可接入的位置**：① **资产导入 / 离线清洗管线**（Editor Utility / Commandlet / Python）：对脏输入跑体嵌入（或引擎外 fTetWild / VolumeMesher）→ 分类 → 输出静态网格，再走 Nanite / 简化 / 碰撞生成；② **Chaos 的质量属性**：`FBodyInstance` / MassProperties 从封闭网格积分，开边 / 翻面会算错质量与惯量 —— 水密化是正确质量属性的前置；③ **生成式 3D 工具链**（编辑器插件 / 离线服务）：MeshAnything 类输出的后处理。
- **不要指望的地方**：运行时 1–2 ms 预算做不到（Tet 32 s / Poly 7 s）；Nanite 与 Lumen 本身不需要水密（光栅化 / SDF 场景表示都不要求）；骨骼绑定的「配件穿插」是动画问题（蒙皮权重），不在本文射程。

## Technology Evolution

```
1994 Turk & Levoy          zippering：多扫描局部缝合
1996 Curless & Levoy       VRIP：体素化 + 占用区间 → 水密（体域源头）
1999/2003 Nooruddin & Turk 奇偶计数 + ray stabbing + 3D 形态学 → 体素 = 修复手段
2006 Hornung & Kobbelt     无朝向点云的体图割水密重建
2010 Attene                MeshFix：轻量局部修复（工程默认）
2013 Jacobson et al.       GWN：绕数 + 图割（内外 = 朝向加权立体角）
2018 Barill et al.         快速绕数（$O(\log n)$ 树近似）
2020 fTetWild / ManifoldPlus  野外四面体化（GWN 过滤）/ 三角汤 → 水密流形
2021 Diazzi & Attene       VolumeMesher：保形多面体嵌入（朝向派生图割代价）
2023 Diazzi et al.         鲁棒约束 Delaunay 四面体化
2024 Zheng et al.          VPR：估补丁朝向 + 图割
2025 BPT / MeshAnything V2  自回归网格生成（不保证水密 / 朝向）→ 修复需求
2026 Xiong et al.（本文）   单次穿越一致性：只依赖标注的判据 + 缺陷证据能量 + 流形细化定理
```

**没变的那一句**：**「把脏面换成体域，让内外成为一个可以投票 / 打分的离散量」**（2003 → 2026 没变）；变的是**投票的规则**：奇偶计数（2003）→ 绕数积分（2013）→ **标注依赖的单次穿越（2026）**。三条规则对「朝向」的依赖度依次是：**不需要 → 强依赖 → 不需要**；对「洞 / 自交 / 大开口」的耐受度则是：**中 → 高（小洞）/ 低（翻面）→ 中（大开口歧义）**。

## Relationships

### Based On

- **「体素化 = 修复手段」的范式**：[[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]]（本文 [43]）—— 把模型嵌进体胞 / 体素、内外由穿越计数决定、再提取界面；本文只是把体素换成共形体胞（fTetWild / VolumeMesher），把「奇偶计数的射线」换成「对侧偏移之间的测试线段」。
- **体嵌入工具**：fTetWild [27]（Ours(Tet) 后端）、VolumeMesher [20]（Ours(Poly) 后端与 VM 基线）、鲁棒 CDT [21]。
- **图割 / Potts 模型**：Boykov & Kolmogorov 2004 [13] —— min-cut 求解器；$E_{pair}=2A_f[x_c\neq x_{c'}]$ 是最简 Potts。
- **绕数法的对照**：GWN [29] 与 Barill [9] —— 作者正是从「GWN 累计的是**带符号**立体角，朝向不一致会扭曲这个累积」切入的。

### Extends

- [[Surface Reconstruction]] —— 把「⓿ 朝向 → ① 场 → ② 解 → ③ 提取」里的 **⓿ 与 ① 合并**：不问朝向、直接优化内外标注（用标注替代场）。
- [[Self-Intersection]] —— 补进「**静态全局修复**」这一格：不是连续时间检测、也不是逐帧罚，而是在体域上把「穿过两次」当作缺陷证据去改标注。
- [[Generalized Winding Number]] —— 给绕数路线一个正面的对照物：**不用体积分、只数穿越次数**的判据，在朝向翻转下不变。
- [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin 2003]] —— 同一范式从「投票」升级到「优化」：2003 无全局能量、无流形保证；2026 有能量、有 Theorem 3.1、有失败分析。

### Contrasts

- **GWN 2013（[29]）**：$w(p)=\frac{1}{4\pi}\sum_f\Omega_f(p)$ 带符号；需要绝对朝外；阈值 0.5 遇重复面片失效必须图割。本文：**不需要朝向**；代价是对「大开口」更敏感（GWN 洞 10% 0.921 > 本文 0.892 / 0.898）。
- **VolumeMesher / VPR**：图割代价从**朝向**派生（约束面法线 / 估补丁朝向）；本文的代价从**标注 + 交点计数**派生。
- **FF（洪泛）**：纯连通性、无几何证据；阈值一档通吃不了两种缺陷（Table 2 的 0.843–0.865 vs 0.200–0.226）。
- **MeshFix**：局部算子，快（0.99 s）但留 92 开边 + 31,055 对自交。
- **fTetWild 的 GWN 过滤 + `-manifold-surface`**：靠重网格化换三角质量（0.849）与速度（14.7 s），但去非流形的方式（劈边 / 复制顶点）在原位置被精确 SI 判成自交。

### Related

- [[Voxelization]] ★ 今日新建（第 102 个概念）—— 本文是「**体素化作为分类问题**」的当代端；2003 是「体素化作为修复手段」的出生端。
- Mesh Repair（未建页）方向的相关页：[[Surface Reconstruction]]、[[Normal Orientation]]、[[Self-Intersection]]、[[Isosurface Extraction]]、[[Sparse Volumetric Representation]]。
- [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] —— 同问「哪边是外」，但走连续世界理论（Green 互易 + 唯一解 = 外法线）；本文走离散体嵌入 + 组合优化，**不做朝向、只做标注**。
- [[2026-12-12-Wang — EPIC Early Prevention of Self-Intersection in Neural Cloth Simulation|EPIC 2026]] —— 自交的「动态预防」端（onset 窗口改梯度）；本文是「静态修复」端（全局能量改标注）。
- [[Isosurface Extraction]] —— 提取端对照：本文不跑 Marching Cubes，界面就是「IN/OUT 胞之间的胞面」（体嵌入把提取这一步降级成集合边界）。

### Followed By

- 尚不存在（2026-12-21  preprint，今日入库）。可预期的方向：自适应 / 并行嵌入、局部搜索的更强 proposal、与神经隐式 / 3DGS 几何结合做「带朝向置信度」的内外判定、把单次穿越当成**运行时可查的资产质量指标**。

## Personal Knowledge State

`Normal`。

**Easy 入口**：二维奇偶射线法（点在多边形内）；体素 / 体网格是什么；graph cut / min-cut 的基本概念（图割能量 = 一元项 + 成对项）；Marching Cubes 提等值面；「洞 / 自交 / 翻面」三种网格病。

**Normal 的核心是三条**：

1. **判据换了对象**：不是「点是不是在实体里」（GWN / SDF 的提问），而是「**这组标注让边界讲不讲得通**」——测试线段从内偏移打到外偏移，恰好穿一次才对。0 次 / ≥2 次 / 1 次但长 = 三种病。
2. **不需要朝向的两个机关**：① 测试线段的目标由**标注**决定（最近质心的对侧 half-face），不由法线；② 终点记数用**胞诱导**的 $n_{\text{target}}$，不用三角形法线。⇒ Table 2 的 0.954 / 0.958 在翻面 10–50% 下不变。
3. **能量设计顺带解决了平凡解**：$E_{DE}=E_{input}+E_{pair}$，全 OUT 要付 $2\sum_{F_S}A_f$；只要最小化 $\Gamma_{ni}$ 面积就会得到全 OUT 零解（需要种子），本文不用种子。优化是「冻结系数 → 子模图割 → 真能量过滤 → 整组翻转 + KL」的交替，**只收严格下降**。

**Hard**：

- 为什么冻结 $\phi$ 后的二值能量 submodular（成对项 $2A_f[x_c\neq x_{c'}]$ 的正则性），为什么「图割提议 + 真能量拒绝」能保证收敛到不动点但不保证最优；
- $W(x)$ 的构造细节：为什么输入支持面**两侧都保留**、非输入面只在属于 $\Gamma_{ni}$ 时贡献；共位对侧 half-face 的零长度线段为何给 $\phi=0$（Fig. 3a）；
- $\lambda_h$ 里 $\max(\sqrt{A_h},\epsilon_A)$ 的量纲消去与「长」的相对性（局部面尺度的函数）；
- 端点约定 $d_h\cdot n_{\text{target}}>0$ 的几何含义（为什么这样计数与朝向无关）；
- Theorem 3.1 的证明结构（Lemma A.1 / A.2 各自守住什么；$E_v\to F_v\to C_v$ 的次序为什么保证每个被选单纯形轮到它时还「活着」）；
- 面积加权为什么会诱发「贴内壁不封洞」（Fig. 8）—— 这是能量偏置的直接后果。

## Learning Value

- **对做资产管线的人**：**「修复」有两种哲学**——局部修（MeshFix / UE 局部工具：快，缺陷重叠时前提互斥） vs 全局体域（把内外当离散问题：慢，但对穿插堆 / 开边 / 翻面稳）。本文给了后者的当代版本与一张明确的代价表（Table 5：0 缺陷 vs 7.3 s）。
- **对读论文 / 做判据的人**：**「先问这个量在面片翻转下变不变」**——同一个问题（哪边是内），GWN 把它做成朝向的积分（翻面就崩），本文把它做成标注的计数（翻面不变）。**判据对某个对称性的不变性，决定了它的失效谱。**
- **对做优化的人**：**「真能量 + 冻结系数的代理」**是一个可复用的套路：代理子问题必须 submodular 可解（图割），但**接受条件是重算的真能量**——既拿到全局组合优化的力量，又不被代理的偏差带偏；代价是只能保证不动点。
- **对做评测的人**：看 Table 5 前先看失败数（4 / 60 / 1 / 165 / 0）；看 GWN 的方向无关性结论前先看它的 baseline 有没有图割（作者说明没有）。**「谁赢了」很少是一句话的事实。**

## Visualization

![[Research/Files/Pictures/Xiong 2026 — 图1 缺陷输入与水密修复对照.png]]
**读图**：左 = 缺陷输入（红 = 开边界、橙 = 自交曲线、黑 = 背面朝外）；中 = (a)–(c) 三组「输入 / 修复后」对照；右 = 对 VolumeMesher 多面体嵌入分类 + 后处理后的水密修复结果。（Fig. 1，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图2 单次穿越一致性及其三种违反.png]]
**读图**：(a) 零次穿越；(b) 多次穿越；(c) 长射线——局部面片两侧同标 ⇒ 对侧目标在别处 ⇒ 非局部线段；(d) 一致标注下单次穿越。**（c）是「为什么还要长度权」的一手来源。**（Fig. 2，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图3 二维嵌入上的零偏移测试线段.png]]
**读图**：二维嵌入：(a) 非输入界面两侧共位采样 ⇒ 零长度线段 ⇒ $\phi=0$；(b) 与重叠输入边交两次 ⇒ $\phi=1$；(c) 非局部长线段交一次 ⇒ $\phi=\lambda_h$。（Fig. 3，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图4 体素嵌入上的缺陷证据优化.png]]
**读图**：算法连环画——(a) 缺陷输入；(b) 全 OUT 初始化（零穿越罚）；(c) 迭代图割引入 IN 胞（绿），红 / 橙 / 紫箭头 = 零 / 多 / 长单次穿越；(d) 整组细化再降真能量。（Fig. 4，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图5 受控缺陷下的内外分类对照.png]]
**读图**：七列对照（缺陷输入 / FF $L/300$ / GWN 0.5 / VM / Ours(Tet) / Ours(Poly) / GT）× 六行（两个三级洞、一个三级自交、两个三级朝向翻转、一个 Mixed）；红 = 开边、橙 = 面相交、黑 = 背面。**Ours(Poly) 前五行最贴 GT、最后一行留冗余；GWN 翻面例丢面。**（Fig. 5，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图6 自回归生成网格的修复结果对照.png]]
**读图**：四个真实输入 × 六列（缺陷输入 / MeshFix / VM / fTetWild / Ours(Tet) / Ours(Poly)），上两行有利、下两行不利；每输出标 $(H_s,\mathrm{CD1},\mathrm{CD2},\mathrm{NC},\bar q)$。（Fig. 6，Xiong et al. 2026）

![[Research/Files/Pictures/Xiong 2026 — 图8 大开口与薄几何的歧义.png]]
**读图**：洞兔三档压缩——上排缺陷输入（红 = 开边），下排 IN 胞边界；**越往右（洞越大）边界越贴内壁而不封洞**（面积加权的偏置）。（Fig. 8，Xiong et al. 2026）

## Notes

- **入库日期 2026-12-23（周二）**，arXiv 流水 `Tue, 22 Dec 2026` / 该文 `arXiv:2612.34364v1 [cs.GR] 21 Dec 2026`；17 页、8 图、6 表；PDF 自 `https://arxiv.org/pdf/2612.34364v1`（20,320,856 B）。作者：**Ruicheng Xiong\*、Tong Wang\*、Xiwen Sun、Qing Fang、Ligang Liu**（中国科学技术大学，合肥；\* 共同一作；通讯邮箱 lgliu@ustc.edu.cn）。
- **为什么是这篇**：今日批次 16 条里，它是唯一把「**内外分类的判据本身**」当作贡献的几何处理文；而它把 [[Generalized Winding Number]] 的**阿喀琉斯之踵（依赖朝向）**当作正面靶子，正好接上本库 12-13 建 GWN 页时记的「朝向修复这一环是空的」后续；同时它是「体素化」概念页（今日新建）的当代端。
- **它和今天的经典（Nooruddin & Turk 2003）的关系**：本文参考文献 **[43] 就是今天入库的那篇**（"...F. S. Nooruddin and G. Turk. Simplification and Repair of Polygonal Models Using Volumetric Techniques..."），正文在 Related Work 里把它归为「space carving and morphological techniques」一路。**两位相隔 23 年、同一范式（体域 + 数穿越次数）**：2003 的问题是「射线穿几次算内」，2026 的问题是「测试线段穿一次才对」。
- **图的取舍**：嵌 Fig. 1 / 2 / 3 / 4 / 5 / 6 / 8（共 7 张，全部从原 PDF 提取：矢量图高分辨率裁剪、位图从嵌入图取后转 PNG）；**未嵌 Fig. 7**（4 个「空 IN 胞」失败输入的照片——正文用失败计数 + 一节说清，图本身是四个形状的特写）。
- **表的口径**：Table 2 / 3 的每格是「该子集内逐输入指标的算术平均」；Table 5 的 OB / NMV / NME / SI 是**累计总数**、其余是均值，且**只算成功输出**（4 / 60 / 1 / 165 个失败不计入）。Table 6 的「Time」对本文含嵌入载入 / 生成 + 分类 + 边界后处理 + 内部精确校验，**不含独立指标评估**。
- **一处作者自己点破的 baseline 削弱**：§4.2「Our GWN baseline uses a threshold of 0.5, **without the graph-cut optimization of the original method**」——GWN 的方向无关性崩坏里，有多少是「缺图割」、有多少是「绕数带符号」，原文没有拆分；做复现时要把这一点补上。
- **本页是第 297 篇论文笔记**（12-22 的 InstantGS 之后；Papers 目录实测计数以 Index 为准）；今日同时新建概念 [[Voxelization]]（第 102 个概念）。
- **术语**：watertightization（水密化）、inside–outside classification（内外分类）、cell complex（胞复形）、embedding（体嵌入）、interface $\Gamma(x)$（界面）、non-input interface $\Gamma_{ni}$（非输入界面）、half-face（半面）、zero-offset representation（零偏移表示）、test segment（测试线段）、hit / intersection count $k_h$（交点计数）、Defect Evidence Energy $E_{DE}$（缺陷证据能量）、group-based refinement（整组细化）、variable-depth search（变深度搜索）、stellar subdivision（恒星细分）、conforming subdivision（共形细分）、non-manifold vertex/edge（非流形点 / 边）。
- **未建页的邻居（记名）**：fTetWild（Hu 2020）、VolumeMesher（Diazzi & Attene 2021）、ManifoldPlus（Huang 2020）、VPR（Zheng 2024）、MeshFix（Attene 2010）、BPT（Weng 2025）、MeshAnything V2（Chen 2025）、Spainhour & Weiss 2026。
- **一条未追的线**：本文的 $E_{pair}=2A_f[x_c\neq x_{c'}]$ 与 [[Radiosity]] / [[Screened Poisson Equation]] 那一族「成对代价 + 二值标签」的图割形态同构——都是「Potts 先验 + 一元证据」；差别在于本文的一元项 $D_c$ 不是固定的图像数据，而是**由当前标注自己算出来的**（交替），**所以它不收敛到凸问题的解，而是收敛到不动点**。
