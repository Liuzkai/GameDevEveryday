---
type: concept
user_level: Normal
aliases: ["Self-Intersection", "Self-Collision", "自交", "自碰撞", "Self-Penetration", "自穿透", "穿模", "Cloth Self-Collision"]
prerequisites: ["Cloth Simulation", "Contact Dynamics", "碰撞检测（包围盒层级 / 空间哈希）"]
first_introduced: "1988（Moore & Wilhelms，点-面五次多项式）"
---

# Self-Intersection

## Definition

**自交 = 同一块薄壳上两个"不相邻"的面元穿过彼此。**

这个定义里有三个词必须钉住，因为工程里最常见的错误是把三件不同的事混成一句"穿模"：

| 现象 | 定义 | 谁管 | 典型症状 |
|---|---|---|---|
| **自交 / self-intersection** | 同一网格上**无共享顶点**的两个三角形穿过彼此 | 布料自碰撞、多层服装、蒙皮后的皮肤 | 裙子内层从外层戳出来；布在褶皱处穿成一片 |
| **体-面穿透 / penetration** | 网格穿进**另一个体**（身体、道具） | 碰撞体 / SDF / 碰撞层 | 衣服陷进大腿、袖口穿进手臂 |
| **翻转 / inversion** | **单个**三角形的法线翻面（Jacobian 行列式 $\le0$） | 本构层的反相处理 | 极瘦三角形、能量折角、单元"摊平" |

**为什么值得单列一页**：三者的检测、度量、修法**完全不同**，而"穿模"这个词把它们糊在一起。体-面穿透可以用有向距离（SDF）一个标量表达；翻转是**单元局部**的性质；只有自交是**成对、非局部、且拓扑相关**的——这也是它唯一无法用一个标量验收的原因。

自交还有一个特殊性质：**布料厚度可忽略 ⇒ 极小的穿透就会让布从反面戳出来**。这不是"穿得深不深"的问题，是"露没露出反面"的问题——所以布料的自交容差比刚体小两三个数量级。

## Core Principle

### 一、三种干预位置，一次比一次晚，一次比一次难

处理自交只有三个位置可选，选哪个决定了整个系统的成本结构与保证强度：

| 介入位置 | 代表 | 判据 | 保证 | 代价 |
|---|---|---|---|---|
| **① 连续时间内不让它发生** | [[Bridson 2002 — Robust Treatment of Collisions, Contact and Friction for Cloth Animation\|Bridson 2002]] | 路径级检测（解共面时刻的三次方程）+ 容差 $10^{-6}$ m | **归纳保证**（基例无交 ⇒ 每步无交） | 每步重建层级 + 每对解三次方程；150×150 节点 2 min/帧（2002 硬件） |
| **② 发生后在离散帧上惩罚** | SENC 2024（罚体积）/ ContourCraft 2024（罚交线 + 排斥）/ Untangling 2003（静态去缠） | 相交区域的**体积**或**交线长度** | 无（只有经验效果） | 体积罚需重网格 + GIA（CPU）；交线罚需专用图连接 |
| **③ 只在 onset 窗口内改** | [[2026-12-12-Wang — EPIC Early Prevention of Self-Intersection in Neural Cloth Simulation\|EPIC 2026]] | **Minkowski 分离深度** $d_{AB}$ | 无（只承诺"不长大"） | 需要 onset 缓冲 + 时间维反传；只对"渐进型"交叉有效 |

**"③"是"①"在神经解算器上的代理**：神经解算器**没有比帧更细的时间分辨率**（一次前向就能对穿），所以做不了连续检测；它能做的是"在交叉还浅的那一帧改"。

### 二、为什么"深"是分水岭——本页的核心

沿某一层法向，设一个三角形穿到对面的深度为 $p$（错误一侧），它在原侧还有 $q$ 的余地。**要分开两层，最短的走法是**

$$d=\min(p,q)$$

于是：

- $p\ll q$：最短出口是"推回去" ⇒ **恢复原侧**，且 $\partial d/\partial p=1$（**再浅也有梯度**）；
- $p>q$：最短出口变成"继续走" ⇒ **罚项会主动完成这次穿越**；
- **完全穿过**：两个三角形不再相交 ⇒ **罚项 = 0**。

> **判据（本页最硬的一条）**：**重叠度量不是拓扑不变量。**
> 它量的是"还有多少重叠"，而重叠在**"分开了"**与**"穿过去了"**两端**都是零**。所以任何局部罚项（体积、深度、交线长度）都**无法区分"修好了"与"换了个拓扑"**。
>
> 推论：**局部罚项只在"你能确定拓扑还没翻"的那一小段时间里合法。** 2026 年把这件事直接写进了方法名——*Early Prevention*——"早"不是工程偏好，是这条数学事实的必然结果。

**为什么体积比深度更糟**：薄片的体积随深度**超线性**消失（面积与厚度都随 $p$ 缩小），而深度是**线性**的。所以在浅处，体积罚的梯度趋于零而深度罚的梯度恒为 1。EPIC 的受控实验把这件事量了出来：**一步 0.2 mm 的梯度下降，深度罚让 98% 的状态变浅（中位 38%），体积罚只有 56%（中位 0.6%）。**

### 三、检测结构：两套结构，两种失败

| 结构 | 用在 | 优点 | 代价 / 失败形态 |
|---|---|---|---|
| **AABB 层级（BVH）** | Bridson 2002、离线解算器 | 对"路径"友好（盒可以罩住运动轨迹） | 每步重建；动态场景里更新贵 |
| **均匀网格空间哈希** | PBD 系、EPIC 2026 | GPU 友好、无树遍历 | 尺度敏感（薄片跨很多格）；需要调格宽 |

两者都必须做**相邻过滤**（共享顶点的三角形不测）与**厚度半径**（邻近 ≠ 相交，两者用不同的判据）。

**工程上真正贵的是"对数"，不是"检测"**：一块 10k 顶点的布，潜在的自交对是 $O(n^2)$ 量级（$10^8$），实际接触对是 $10^3$–$10^4$。所以所有加速结构的职责都是**把 $10^8$ 筛到 $10^4$**，而真正的几何测试只跑在那 $10^4$ 上。

### 四、静态去缠 ≠ 动态预防

同一个 Minkowski 罚，在两种场景里的用法**不同**，差别在**初态可不可信**：

| | 静态去缠（Untangling 2003 / Minarčík 2026） | roll-out 训练（EPIC 2026） |
|---|---|---|
| 初态 | **已经烂掉的网格**（深穿透、多处纠缠） | 每一帧都从"无交"开始 |
| 局部罚够不够 | **不够**——局部力解不了深穿透，必须配全局形状能量 | **够**——因为方向还没翻 |
| 目标 | 把网格修到无交 | 让交叉不长成纠缠 |

**这条对照是本页对"罚项能不能单用"的答案：看初态。** 初态不可信 ⇒ 必须加全局项（或绕数、或体积、或形状能量）；初态可信 ⇒ 局部项就够。

### 五、验收：数"对"，不要只量"量"

自交的验收指标有三类，可靠性依次下降：

1. **精确交对数**（每帧有多少对无共享顶点的三角形相交）——与任何损失无关，可用 CGAL / 自己写 SAT 批测。**这是唯一不会自我实现的指标。**
2. **最大穿透深度 / 深度和**——有物理意义，但与"视觉上的错"不完全对应（一层布深穿 1 mm 可能看不出来，另一层薄穿 0.1 mm 却露出了反面）。
3. **体积 / 交线长度 / 平均穿透率**——**最危险的一类**：它们容易在浅交叉处趋近于零，于是"指标很好"与"每帧都在穿"可以共存。

> **这一条有实测支撑**：SENC 的穿透体积能量 $L$ 既是它的训练损失又是它的报告指标；在 T-shirt 上 $L$ 很低，而**88.3% 的帧存在自交**（EPIC 2026, Table 1）。换一个独立计数才发现基线在"自己报告的指标"上赢着。**这是本库第三次撞上 Goodhart（另两次：12-05 的感知损失、12-10 的两层压缩）。**

## Prerequisites

- [[Cloth Simulation]] — 自交是布料"接触"那一格里最难的一小块；本页假设你已知道布是"几乎不可伸长的强约束 + 碰撞约束"。
- [[Contact Dynamics]] — 法向力怎么近似（精确 / 松弛 / 正则三档）；自交处理要在这个框架里选一格。
- **碰撞检测基础**：AABB 层级、空间哈希、点-三角形与边-边测试、共面时刻的三次方程。
- **拓扑基础**（做"深交叉"必需）：绕数（winding number）、内外判定、Genus。→ [[Generalized Winding Number]]（**2026-12-13 建页，本页 Learning Gap #1 结清**）。

## Historical Evolution

```text
1988  Moore & Wilhelms：点-面碰撞的五次多项式（难解，社区放弃）
1995  Volino 等：允许自交 + 事后检测 + "最可能朝向"投票（节点投票，多数获胜）
1995  Provot：步后**改位置**修应变 —— 但改位置本身会诱发新自交
1997  Provot：降成三次方程 + 边-边；提出 impact zone（角速度公式有错）
  ↓
2002 ★ Bridson / Fedkiw / Anderson：**连续时间内不让它发生**
      路径级检测 + 容差 1e-6（布厚 1e-3）+ 软排斥（有兜底才敢软）
      + 冲击区（修正版，强制有限步长刚体运动）+ 改速度不改位置的应变限制
      —— "保证"的形状：归纳（基例 = 当前无交）
  ↓
2003  Baraud / Witkin / Kass：Untangling cloth（静态去缠，全局形状能量）
2008  Harmon 等：同时碰撞的鲁棒处理
2013  Jacobson 等：广义绕数（**在开放网格上判内外，不必封闭边界**）→ [[Generalized Winding Number]]
2018  Barill 等：快速绕数（soups and clouds，$O(\log m)$，不依赖连通性）
2020  Li 等：IPC（障碍势垒，"intersection- and inversion-free"从算法性质变成优化约束）
  ↓
2022+ PBD 系工业化（Vellum / Chaos Cloth）：放弃路径级保证，换"子步 + 厚度 + 最大距离"
2024  SENC（罚穿透体积）/ ContourCraft（罚交线 + 排斥）：自交第一次进**神经**解算器
2026  Minarčík 等：Minkowski 罚做**静态**修复（明确说局部力解不了深穿透）
2026  NeDO：学习式隐式解算 + **推理期几何滤器**（继承 2002 的归纳基例）
2026 ★ EPIC：Minkowski 罚搬进**训练**，窗口对准 onset
      放弃保证，只买"不长大"；下一步指向绕数（补"分不清分开与穿过"的洞）
```

**这条线上"变"与"没变"**：变的是**介入位置**（连续时间 → 离散帧后 → onset 窗口），没变的是**你必须在某个时刻知道"哪一层在哪边"**。

- 2002 靠"从没穿过"白拿这个信息（基例）；
- 2024 靠投票 / 体积去猜（弱）；
- 2026 靠"还浅"临时保住它（有时效性）。

**三种拿法，代价依次上升、可靠性依次下降。** 而绕数（2013/2018）是第四条路：**直接算拓扑，不用"曾经"或"还浅"**——**精确那一路贵（离线秒级到分钟级），近似那一路便宜（$O(\log m)$）**，但两者都是唯一与时间无关的判据。见 [[Generalized Winding Number]]。

## Important Papers

| 论文 | 年份 | 角色 | 本库 |
|---|---|---|---|
| Moore & Wilhelms, Collision Detection and Response | 1988 | 五次多项式，第一条路（失败） | 未入库 |
| Volino & Magnenat-Thalmann, 系列 | 1995–2000 | 允许自交 + 事后修（投票式朝向） | 未入库 |
| Provot, Deformation Constraints（改位置） | 1995 | "步后修"的源头 | 未入库 |
| Provot, Collision and Self-Collision Handling | 1997 | 三次方程 + 边-边 + impact zone（公式有错） | 未入库 |
| **Bridson / Fedkiw / Anderson, Robust Treatment** | **2002** | **不让它发生：路径检测 + 软排斥 + 冲击区** | ✅ [[Bridson 2002 — Robust Treatment of Collisions, Contact and Friction for Cloth Animation]] |
| Baraud / Witkin / Kass, Untangling Cloth | 2003 | 静态去缠（全局能量） | 未入库（EPIC 的 GIA 即出自此篇） |
| **Jacobson 等, Robust Inside-Outside Segmentation** | **2013** | **广义绕数（拓扑判据）：分开是 0、穿过是 2** | ✅ [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers]] |
| **Barill 等, Fast Winding Numbers** | **2018** | 把绕数压到 $O(\log m)$，并推到点云 | ✅ [[Barill 2018 — Fast Winding Numbers for Soups and Clouds]] |
| Li 等, IPC | 2020 | 障碍势垒，强保证 | 未入库 |
| Liao / Wang / Komura, SENC | 2024 | 首个神经自交（罚体积，需 GIA） | 未入库（本库只有二手，经 EPIC 转述） |
| Grigorev 等, ContourCraft | 2024 | 罚交线 + 排斥 | 未入库 |
| Minarčík 等, Untangling via Shape and Mesh Repulsion | 2026 | Minkowski 罚用于静态修复 | 未入库（EPIC 的公式出处） |
| **Wang 等, EPIC** | **2026** | **onset 窗口 + iBPTT；放弃保证换"不长大"** | ✅ [[2026-12-12-Wang — EPIC Early Prevention of Self-Intersection in Neural Cloth Simulation]] |
| Nooruddin & Turk, Simplification and Repair … Volumetric Techniques | 2003 | **静态全局修复（体域）**：stabbing 并掉互穿 / 奇偶抹掉穿插；不检测交对、几何被分辨率锁死 | ✅ 2026-12-23 入库（[[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques\|Nooruddin 2003]]） |
| **Xiong 等, Watertightization via Single-Cross Consistency** | **2026** | **静态全局修复（胞嵌入 + 优化）**：$k\ne1$（0 次 / 多次）当缺陷证据；不读朝向；Thm 3.1 保证输出无自交 | ✅ [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency\|Xiong 2026]] |

> 库内目前**两个节点**（2002 / 2026），两端之间全是二手。**这对本页是够的**——因为两端恰好代表了"保证"与"统计"两种极端，中间那些（Untangling / IPC / SENC / NeDO）都是在这条轴上的插值。

## Related Concepts

- [[Cloth Simulation]] — 父页。它把"接触"当一格（不穿透 + 粘/滑）；本页把"不穿透"这一格里最难的一块拆出来。
- [[Contact Dynamics]] — 只管**法向力怎么近似**（精确 / 松弛 / 正则）；**不管"已经穿过去了怎么办"**。两者是同一层的两个正交问题：一个是"力算得准不准"，一个是"拓扑错没错"。
- [[Skinning]] — **自穿透的另一支**：蒙皮变形（尤其是自动绑骨 + 大角度扭转）会让皮肤自己穿过自己（腋下、腹股沟、手指）。检测手段相同，成因完全不同——那一支的修法是**改权重 / 加碰撞体 / 加辅助骨**，不是解算器。见 [[2026-11-10-Zhu — Real-Time Self-Penetration Repair for Skinned Characters]]。
- [[Voxelization]] ★ 2026-12-23 — **静态修复端的两种「数穿越」读法**：互穿区被射线穿 4 次 ⇒ 奇偶判外（抹掉）/ stabbing 并掉；而 2026 的单次穿越把「穿 ≥2 次」直接写进缺陷能量。**本页 §二「深是分水岭」那节在这三个例子里各有一个样本**（2003：一笔抹掉；2026：能量项；EPIC：onset 窗口）。
- [[Position Based Dynamics]] — 游戏里自碰撞的实际宿主：空间哈希 + 厚度 $h$ + 限速迭代。**它的"保证"是靠子步把穿透概率压小，不是靠检测。**
- [[Substepping]] — "多切几刀"这条线的形式化；与"路径级检测"是**用时间分辨率换空间保证** vs **用空间保证换时间分辨率**的对偶。
- [[Neural Physics Simulation]] — 自交在神经解算器里变成一个**损失设计**问题；本页的"重叠度量不是拓扑不变量"是这个设计的天花板。
- [[Normal Orientation]] ★ 2026-12-14 — **"穿过"这一格的下游依赖**：判定内外要先有朝向，而自交资产同时是"内外多值"的资产（交叠处两个答案都对）。**这两件事叠在一起，就是"深交叉"为什么在工程上无解**：不是判据不够强，是判据的**前提在那一格上不成立**。

## Technologies

- **Chaos Cloth / Vellum（PBD 系）**：`Self Collision Thickness`（$h$，邻近半径）+ `Self Collision Stiffness`（那支被上界住的弹簧）+ `Max Distance`（应变上限的远亲）。**厚度不只是"布有多厚"，它是检测能容忍多大数值误差的余量。**
- **离线解算器（Houdini Vellum / 影视）**：BVH + 路径检测 + 冲击区；或者 IPC 式的障碍势垒（强保证、慢）。
- **神经布料（SENC / ContourCraft / EPIC）**：一次前向出结果，自交靠**损失**压制；无保证，靠离线验收。
- **推理期滤器（NeDO 的 divide-and-truncate）**：在学习式解算器外面套一个几何截断，**只保证"不变得更糟"**——继承 2002 的归纳基例，因此在"已经被穿过的资产"上无效。

## Game Applications

- **角色服装**：多层（内衣 / 外衣 / 披风）+ 自碰撞 + 与身体滑动。成本主要在**碰撞体数量**与**自碰撞**，不在布料分辨率。
- **层序（layer ordering）是游戏里最常用的"防自交"手段**：直接规定第 $k$ 层必须在第 $k{+}1$ 层外侧。**代价是它禁掉了"层与层互换"**——所以披风被风吹到身前时会穿。
- **验收 Pipeline 建议**：对每段布料动画跑**精确交对数**（每帧有多少对），报"有交帧占比 / 最大交对数 / 最长连续有交段"。**不要只报平均穿透深度**——它对"薄而多"失明。
- **性能预算口径**：自碰撞的成本 $\propto$ **候选对数**（空间哈希筛完之后的），而候选对数 $\propto$ 节点数 × 局部密度。**所以"布更密"和"布更皱"都在加钱，而前者是分辨率、后者是内容。**

## Personal Knowledge

`Normal`。这是本库"自交"这个主题第一次有承载页——`self-intersect / 自交 / 自穿透 / 自碰撞 / self-penetration` 此前命中 **52 个文件**、`Concepts/` **0 页承载**（与 Radiosity 同型：词一直在用、页一直没建）。

已建立的连接：

- **"重叠度量不是拓扑不变量"** 这一条可以直接迁移到别处：任何"量重叠"的指标（碰撞体积、穿透面积、包围盒重叠率）在**两端**都为零。**见到"重叠率"先问：它分得清"分开"和"穿过去"吗？**
- **"软的那一支凭什么软"**：Bridson 的软排斥之所以能软，是因为几何那一遍兜底。**这是一个可以直接拿去审任何分层系统的问句**（缓存 / LOD / 神经代理模型 / 近似求解器）。
- **Goodhart 第三次**：SENC 的 $L$ 兼作损失与报告指标 ⇒ 88.3% 的帧有交而指标"很好"。**验收指标必须与被优化的量独立。**

**未建立**：没写过任何自交检测；没做过"厚度 vs 穿透率"的实测；`Self Collision Thickness` 在 Chaos 里的实际语义（是 $h$ 还是"最大允许穿透"）只有文档印象，没有一手核对。

## Learning Gap

1. ✅ **拓扑判据（绕数）—— 2026-12-13 已结清**，见 [[Generalized Winding Number]] + [[Jacobson 2013 — Robust Inside-Outside Segmentation using Generalized Winding Numbers|Jacobson 2013]] + [[Barill 2018 — Fast Winding Numbers for Soups and Clouds|Barill 2018]]。**结清的成果反过来改了本页的一条判断**：过去说"绕数贵、但它是唯一与时间无关的判据"，现在要补一句——**贵的是精确那一路（$O(m^{0.43})$，7 万顶点 153 s），近似那一路只要 $O(\log m)$ 且不依赖连通性**。所以"深交叉能不能判"已经不是一个成本问题，而是一个**朝向问题**：绕数完全建在 $\hat n$ 上，soup 的法线不可信。**残留缺口挪到第 6 条。**
2. **GIA（Global Intersection Analysis）的实现细节零篇**：SENC 的整个体积罚建在它上面（找出相交区域的封闭边界），而本库只有 EPIC 的转述（"在 CPU 上、贵"）。
3. **空间哈希的预算数字零篇**：格宽怎么定、候选对数与节点数的实际比例、GPU 上的吞吐。工程上最常被问的三个数，一个都没有。
4. **"厚度 $h$ 与穿透深度的量纲关系"只有纸上推导**：两者都是长度，可直接比较，但"$h$ 该取布厚的几倍"没有实测曲线。
5. **2013–2020 那段（Untangling / IPC）全空白**：本库的"保证"谱系从 2002 直接跳到 2026，中间"保证从算法性质变成优化约束"这一步没有一手材料。
6. ✅ **（2026-12-13 记，2026-12-14 结清）朝向修复**：~~绕数把"分开/穿过"判出来了，代价是它**假设法线可信**。而真实的 soup、扫描、布尔失败残留都做不到。库里 `orientation` 只有散落提及，**没有一页讲"怎么把一个 soup 的朝向修对"**（Borodin 2004 / Hoppe 1992 那一支）。**这是现在这条链上唯一的前置缺口。~~ 已由 [[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]]（答案）+ [[Normal Orientation]]（问题本身的结构）结清。**结清后这条链上还剩一个真缺口**：`朝向不一致的输入`能不能修，取决于"一致朝向是否存在"——**非可定向曲面（莫比乌斯带一类）上它不存在**，而各家实现在此处的行为无文档。**这是从"缺一页"降级成"缺一个实测"。**

## Next Step

- **最小实验（30 分钟）**：UE 里同一件披风，跑一段"角色快速转身 + 披风甩过肩"的动画，然后只改 `Self Collision Thickness` 三档（例如 0.5 / 2 / 5 mm），记录"露反面的帧数"。目标是把"厚度 = 检测的邻近半径 = 保证的余量"这条从文字变成手感。
- **阅读顺序（按需）**：先 [[Bridson 2002 — Robust Treatment of Collisions, Contact and Friction for Cloth Animation|Bridson 2002]] 的 §6（检测）与 §7.2–7.5（响应 / 冲击区），约 6 页；再 [[2026-12-12-Wang — EPIC Early Prevention of Self-Intersection in Neural Cloth Simulation|EPIC 2026]] 的 §3.2（$d=\min(p,q)$ 那一段，1 页）与 Fig. 3——**后者 10 分钟就能读完，且它给出的判据比前者更硬。**
- **补洞顺序**：~~绕数~~ **✅ 2026-12-13 已补**（[[Generalized Winding Number]]）；~~朝向修复~~ **✅ 2026-12-14 已补**（[[Hoppe 1992 — Surface Reconstruction from Unorganized Points|Hoppe 1992]] + [[Normal Orientation]]）。**下一个不再是"补页"，是"做一个实测"**：造一个莫比乌斯带，看三家工具的 orient 操作返回什么——因为"一致朝向不存在"时算法该做什么，本库与文献都只字未提。

## Notes

- **建立于 2026-12-12**，由当日经典（Bridson 2002）与前沿（EPIC 2026）双向开域。此前库内"自交 / 穿模"散落在 [[Cloth Simulation]]（四种失败模式）、[[Contact Dynamics]]（转写光谱）、[[Skinning]]（自穿透）、[[Motion Retargeting]]（形变诱发的穿插）四处，**没有一处是"自交"本身**。
- **本页与 [[Cloth Simulation]] 的分工**：父页讲"布料这一个应用场怎么解"（本构 / 积分 / 接触三层）；本页讲"**薄壳穿模这一件事**"——检测、度量、修复位置、验收。**穿戴/蒙皮/道具的自穿也算在本页**，因为它们共用同一套检测与度量，只是修法不同。
- **术语**：文献里 `self-collision` 偏动力学（SENC / HOOD），`self-intersection` 偏几何（EPIC / GIA），`self-penetration` 偏"已经穿进去了"（Zhu 2026 的蒙皮修复）。**三者在本页视为同一件事的三个时态**，不另建页。
- **2026-12-23 补**：静态修复端的两个节点入库 —— [[Nooruddin 2003 — Simplification and Repair of Polygonal Models Using Volumetric Techniques|Nooruddin & Turk 2003]]（体域：奇偶 / stabbing，**不检测交对**、无保证）与 [[2026-12-23-Xiong — Watertightization of Defective Mesh via Single-Cross Consistency|Xiong 2026]]（体胞嵌入 + 单次穿越能量，**输出无自交**由 Thm 3.1 保证；但把"深交叉"交给能量，能量只保证局部极小）。**本页 §四「静态去缠 ≠ 动态预防」现在有了 2003 / 2026 两个静态样本**。
