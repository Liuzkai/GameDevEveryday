---
type: concept
user_level: Normal
aliases: ["Radiosity", "辐射度", "辐射度方法", "Radiosity Method", "辐射亮度方程"]
prerequisites: ["[[Rendering Equation]]", "[[Global Illumination]]"]
first_introduced: "1984（Goral / Torrance / Greenberg / Battaile 把热工程的辐射换热计算搬进图形学）"
---

# Radiosity

## Definition

**把"场景里每一块表面发出的光"当成一个未知数，解一次线性方程组，得到与视角无关的间接光照。**

物理量本身：radiosity $B$ 是单位面积**离开**表面的总辐射功率（$\mathrm{W/m^2}$，全半球积分过的量，与方向无关）。这正是它可被"烘"的根源——**漫反射表面的 $B$ 从任何方向看都一样**，所以可以算一次、存起来、任意视角查表。

与 [[Rendering Equation]] 的关系：渲染方程的未知量是 $L(x,\omega)$（位置 × 方向，五维）；radiosity 假设 Lambertian ⇒ 方向那一维被积掉 ⇒ 未知量降到 $B(x)$（二维）。**它是渲染方程在"全漫反射"下的一个特解族，不是另一个理论。**

```text
渲染方程        L(x,ω) = L_e + ∫ f_r(ω,ω') L(x',-ω') cosθ' dω'     五维未知量
   ↓ 假设 Lambertian（f_r = ρ/π，与方向无关）
辐射度方程      B(x)  = B_e + ρ(x)∫ B(y) K(x,y) dS(y)                二维未知量，但积分域是全场景曲面
   ↓ 离散成 N 个常亮面片
线性方程组      B_i = E_i + ρ_i Σ_j F_ij B_j                          N 个未知数
```

## Core Principle

### 1. 一个方程、三种写法

$$B(x)=B_e(x)+\rho(x)\int_{\mathcal S}B(y)\,\frac{\cos\theta_x\cos\theta_y}{\pi\lVert x-y\rVert^{2}}\,dS(y)$$

- **积分方程写法**：Fredholm 第二类。核 $k(x,y)=\cos\theta_x\cos\theta_y/(\pi r^2)$ 有 $1/r^2$ 奇点，但那是**可解析处理**的（$F_{ii}=0$，共面/共边可去）；
- **算子写法**：$B=B_e+RKB$，即 $(\mathrm{Id}-RK)B=B_e$。**封闭场景下 $\lVert K\rVert=1$**（既不产生也不丢失能量），$\lVert\rho\rVert_\infty<1$ ⇒ $\lVert RK\rVert<1$ ⇒ Neumann 级数 $\sum_i(RK)^iB_e$ 收敛 ⇒ **一次迭代 = 一次弹射**，这就是"逐次弹射"合法的全部理由；
- **离散写法**：$B_i=E_i+\rho_i\sum_jF_{ij}B_j$，矩阵 $(I-PF)B=E$。

### 2. 形状因子：唯一"纯几何"的量

$$F_{ij}=\frac{1}{A_i}\int_{A_i}\!\!\int_{A_j}\frac{\cos\theta_i\cos\theta_j}{\pi r^{2}}\,dA_j\,dA_i$$

**三条免费约束**（实现时当校验 + 省算）：

| 约束 | 形式 | 用途 |
|---|---|---|
| 互易 | $A_iF_{ij}=A_jF_{ji}$ | 只算一半 |
| 封闭腔能量守恒 | $\sum_jF_{ij}=1$ | 行和校验、求 $F_{ii}$ |
| 平面/凸面自遮挡 | $F_{ii}=0$ | 对角为 0，跳过 |

**"纯几何"的三个后果，全都直接变成工程语言**：改灯光 ⇒ 只换右端项 $E$；改材质 ⇒ 重组 $(I-PF)$ 但 $F$ 不动；**改几何 ⇒ $F$ 全废**。这就是 lightmap 失效价目表的三档。

### 3. 四个结构自由度（选型时真正在选的东西）

radiosity 不是"一个算法"，是四个独立选择组成的空间。**每一次历史上的"新方法"，都只是在其中一个格子里换了零件**：

| 轴 | 取值 | 代价特征 |
|---|---|---|
| **① 离散步长** | 固定网格 → 两层（patch/element）→ 按误差自适应（四叉细分） | 决定 $N$ 与"细节从哪来" |
| **② 矩阵表示** | 稠密 $n^2$ → 块状 $O(n)$ → 低秩 $H$-矩阵 / 多极 → 集合稀疏模式 | 决定每次矩阵-向量乘的复杂度 |
| **③ 遮挡怎么进** | 不含（1984）→ **乘性标量** $V_e$（1991）→ **加性算子** $A$（2026） | 决定"能不能被压缩" |
| **④ 解算顺序** | Jacobi / Gauss-Seidel → progressive（shooting，先射最亮的）→ 多重网格 / BF 细化 | 决定"多久能看见一张像样的图" |

**本页最想留下的一条判断**：四十年里，①②④ 都被反复改良并最终收敛（自适应细分 + 层次低秩 + progressive/多重网格，今天仍是标准配方），**只有 ③ 一直卡着**——因为遮挡是唯一在核里制造**不连续**的东西，而所有低秩/多极方法的前提都是"远看一定光滑"。

### 4. 遮挡的三种代数位置（本库的核心对照轴）

同一件物理事实（"中间有东西挡着"），在历史上被放进三个完全不同的数学位置：

```text
① 不在方程里（1984 Goral）
      F 不含可见性 ⇒ 穿墙传光 ⇒ 1985 hemi-cube 补这一刀

② 乘在传输上（1991 Hanrahan）      F = Vₑ · Fₑ
      好处：Vₑ 可以随便采（16 条抖动光线），数值便宜；Fₑ 天然是上界（遮挡只减不增）
      坏处：被积函数里有个阶跃函数 ⇒ 多极/小波/低秩全部退化
      ⇒ 之后十五年（小波 1993、聚类 1994/1995、特征尺寸 1995）都只能改"层次"，动不了它

③ 加在传输上（2026 Griesbach）     K = K_free − A
      好处：主核变光滑可压（O(N log N)），遮挡项变成显式的几何集合（阴锥，O(1) 判包含）
      坏处：必须多跑一遍，且要证明补得对（K_free − A ≡ K）
      ⇒ 这是第一次让"遮挡"也进入低秩世界
```

**为什么"加"能赢"乘"**：一个光滑核乘一个阶跃函数，结果仍是不光滑的；但一个光滑算子**减去**另一个**自带表示**的算子，两块可以各自按自己的性质被压缩。**不是数值技巧的差别，是可压缩性的差别。**

### 5. "误差可以当参数"这件事的三代形态

| 代 | 旋钮 | 谁在保证 |
|---|---|---|
| 1991 | $F_\epsilon$（形状因子容差）+ $A_\epsilon$（最小面片面积） | **启发式预言器**：假定误差 ∝ $F_\epsilon$；实测在 $F_\epsilon>0.015$ 时平行面片跳到 20%–33% |
| 1991 | 每条 link **固定 16 条**光线 | 无保证（"等工作量 ≠ 等误差"） |
| 2026 | $\tau_s,\tau_p$（阴锥容差）或 $L$（QMC 样本数） | **确定性界** $\le\hat C(z)\log L/\sqrt L$，且对网格细化一致 |

**这条演进线的意义**：从"我猜误差正比于参数"到"我证明误差不超过某个函数"，中间隔了三十五年。而代价也很诚实——$\log L/\sqrt L$ 收敛极慢，**多要一位十进制精度，样本要涨约 100 倍**。

## Prerequisites

- [[Rendering Equation]] —— 母方程；radiosity 是它在全漫反射下的特解（**必备**）；
- [[Global Illumination]] —— 问题背景与近似谱系（radiosity 是谱系表第 3 行）；
- 微积分（二重面积分、立体角）、线性代数（线性方程组、迭代法、谱半径）—— 结论层阅读只需"积分可以离散成求和"这一条。

## Historical Evolution

```text
1960s-70s 热工程：封闭腔内灰体辐射换热，form factor（Sparrow 1963 的围道积分）+ 矩阵解
  ↓
★ 1984 Goral/Torrance/Greenberg/Battaile：搬进图形学。摘要一句 "independent of observer position,
   and thus environments can be preprocessed" —— 烘焙光照的法理起点；实现不含遮挡、只凸四边形
  ↓
1985 Cohen & Greenberg：hemi-cube —— 把半球投到立方体五面，用 z-buffer 逐像素判可见
  ↓                              （遮挡第一次进 form factor，靠的是"渲染"而不是"几何"）
1986 Cohen et al.：substructuring（patch / element 两层）
  ↓
★ 1988 Cohen/Chen/Wallace/Greenberg：progressive refinement —— 先射最亮的，边算边出图
  ↓                              （radiosity 从"等一晚上"变成"能交互"）
★ 1991 Hanrahan/Salzman/Aupperle：层次 + 误差预言器 ⇒ O(n) 个块；遮挡 = 乘性 Vₑ + 固定 16 条光线
  ↓                              （结论里留下三问：给定精度的可见性 / patch-to-patch / 全可见全不可见的快速判别）
1993 Gortler et al.：wavelet radiosity（把层次写成基，误差分析更干净）
1994 Smits/Arvo/Greenberg：clustering（把输入多边形数的 O(k²) 也压掉）
1995 Sillion/Drettakis：按"阴影特征尺寸"控可见性误差（能调"解哪些影子"，但仍不是误差界）
  ↓
2000s 工业化：lightmap / SH probe / PRT 各取一角 —— "视角无关 ⇒ 可预计算"兑现为产品
  ↓          同时 radiosity 作为"求解器"在离线渲染里被路径追踪与光子图挤到边缘
2006 Atkinson & Chien：证明"显式解阴影边界"的快速矩阵-向量法下界 O(N^{3/2})
  ↓
2007 Dachsbacher/Stamminger/Drettakis/Durand：antiradiance —— 改代数结构，但补偿量迭代求、收敛无保证
  ↓
2023 Potter et al.：遮挡系统的可调精度低秩，构造仍 O(N²)
  ↓
★ 2026 Griesbach & Burstedde：反辐射度 = 显式阴锥集合 + 与首遍共用八叉树 ⇒ O(N log²N)
                                  + 确定性、网格一致的点态误差界
```

**一条容易被忽略的分岔**：radiosity 有两条出路。一条是**当求解器**（继续改算法），在离线渲染里它输给了路径追踪（因为只支持漫反射）；另一条是**当数据格式**（"视角无关的量提前算"），这一条赢到底——今天每个 lightmap、每个烘焙 probe 都是它的后代。**radiosity 作为算法衰落了，作为"预计算的合法性论证"却从未被推翻。**

## Important Papers

| 节点 | 角色 | 状态 |
|---|---|---|
| [[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)]] | **源头**：能量平衡 + form factor + "视角无关⇒可预计算" | ✅ 2026-10-20 入库 |
| [[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm]] | **复杂度**：误差预言器 + 块状矩阵（$O(n)$）；遮挡 = 乘性 $V_e$；结论留三问 | ✅ **2026-12-11 入库**（A 经典·历史重要性 5） |
| [[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination]] | **当代**：反辐射度（$K=K_{\text{free}}-A$）+ 阴锥集合 + 可证误差界 ⇒ $O(N\log^2N)$ | ✅ **2026-12-11 入库**（A- 前沿） |
| [[Keller — Instant Radiosity (1997)]] | **重解读**：radiosity 的解 ≈ 一组虚拟点光源（VPL）；名字直接继承自这条线 | ✅ 2026-10-03 入库 |
| [[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]] | **岔路**：不展矩阵，把答案按需缓存起来（辐照度缓存）——"缓存答案"路线的起点 | ✅ 2026-10-04 入库 |
| Cohen & Greenberg 1985（hemi-cube，库外） | **遮挡入门**：z-buffer 渲染半球 ⇒ 可见性进 form factor | ⚠️ 记名（PDF 在 UCL 镜像，待入库） |
| Cohen et al. 1988（progressive refinement，库外） | **交互化**：shooting 按亮度排序，边算边出图 | ⚠️ 记名（同上） |
| Smits 1994 / Sillion 1995（clustering，库外） | 把输入多边形数的 $O(k^2)$ 也压掉；可见性误差按"特征尺寸"调 | ⚠️ 记名 |
| Atkinson & Chien 2006（下界，库外） | 显式解阴影边界 ⇒ 至少 $O(N^{3/2})$ | ⚠️ 记名（[[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination\|2026]] 的对照基线） |

## Related Concepts

- [[Global Illumination]] —— 父概念；radiosity 是它谱系表第 3 行，也是"预计算"这一整支的法理起点；
- [[Rendering Equation]] —— 母方程；radiosity = 全漫反射特解；
- [[Many-Light Rendering]] —— **同一个解的另一种读法**：$B$ 场可以重解读成"一组虚拟点光源"（Keller 1997），于是 radiosity 的产物直接变成 many-light 问题的输入。**两条线在这里接上**；
- [[Linear Transport Theory]] —— 更上一层的语法：radiosity 是"用积分算子描述传输"的一个具体算子；它的不连续性是那一页里"正则性丢失"的最早样本；
- [[Kernel Truncation]] —— 邻域判据的对照：那边处理"核的支撑"（截断要保零残差），这边处理"核的不连续"（要换表示）；
- [[Budget Units]] —— radiosity 的计价单位是**面片**（一个面片一个未知数）——谱系里最古老的那一格；
- [[Spherical Harmonics]] —— PRT 把 radiosity 的"答案"换成"算子"之后所用的坐标系（[[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)|Sloan 2002]]）。

## Technologies

- **Lightmap 烘焙**（Lightmass 一系）—— radiosity 思想最成功的工业化身：静态几何 + 常亮面片 + 细化容限 + 写进贴图；
- **Progressive refinement 求解器**（1988 起）—— 交互式建筑可视化的主力，直到路径追踪接手；
- **Hierarchical / clustering radiosity**（1991–1999）—— 建筑与工程光学；
- **HDR 热辐射 / 行星热建模 / 工业炉** —— 这条线在图形学之外一直活着（2026 那篇的参考文献一半在此）。

## Game Applications

- **为什么移动端基本只烘焙**：漫反射间接光**视角无关** ⇒ 可以提前算；一旦要 glossy 或动态光源，视角相关项就得回运行时付账。这条判断的四十年根据就是本页第 2 节那三条约束；
- **失效价目表**（直接对应编辑器里的移动性设置）：改几何 ⇒ $F$ 全废（重烘）；改材质 ⇒ 重解矩阵；改灯光 ⇒ 只换右端项（最便宜）。**"Static / Stationary / Movable"三档不是引擎随意定的，是这三个量各自的依赖关系**；
- **"为什么烘焙器有两个质量旋钮"**：形状因子容差与光线数分别控制**传输误差**与**可见性误差**——因为遮挡在 1991 的分解里是一个独立的乘数（$F=V_eF_e$）；
- **一个可用的实验设计**：移动一面墙（改 $F$ 与 $V$ 同时）、改反照率（只改 $\rho$）、只移动灯（只改 $E$），观察烘焙时间的比例——这就是本页第 2 节三档价目表的实测版。

## Personal Knowledge

- `user_level: Normal`。**结论层 ≈ 30 分钟**，四条能复述即到位：
  1. **$B=E+\rho F B$ 是一笔能量账**，$F$ 是纯几何、有三条免费约束；
  2. **视角无关 ⇒ 可预计算**，这是烘焙的法理起点（也是它的天花板：glossy 就不成立）；
  3. **遮挡的代数位置决定可压缩性**：乘性（1991）便宜但压不动，加性（2026）可压但要多跑一遍；
  4. **"误差当参数"有三代**：预言器（猜）→ 容差（调）→ 定理（证），而定理的收敛是 $\log L/\sqrt L$。
- **可以跳过**：form factor 的围道积分推导、$O(\sqrt n)$ 的横躺二叉树论证、QMC 误差界的证明过程。
- **与读者已有知识的接口**：读者做过 [[Lightmass in the Rendering Knowledge Map|Lightmass 专题]]，"问题/方法/系统/数据四层区分"正好用得上——本页属于**方法与问题**两层，绝不宣称任何引擎实现了其中某个具体算法。

## Learning Gap

- ⚠️ **缺 hemi-cube（Cohen & Greenberg 1985）的原文**：本页"遮挡怎么进 form factor"这一段目前只有二手描述（1991 转述 + 2026 的一句话）。PDF 已知在 UCL VLF 镜像上（`vlfpapers/radiosity/`，2.7 MB 但当前下载损坏），**下次重试**；
- ⚠️ **缺 progressive refinement（Cohen 1988）的原文**：本页对"shooting 按亮度排序"只有一句概括，没有 $O(n^2)\to O(n)$ 更新公式的细节；
- ⚠️ **缺聚类那一族**（Smits 1994 / Sillion 1995）：为什么"输入多边形数的 $O(k^2)$"必须靠聚类才能压掉，本页只有结论没有机制；
- ⚠️ **一个未验证的判断**：本页说"radiosity 作为算法衰落、作为预计算合法性论证长存"——这是本库的归纳，没有找到明确这样表述的文献。**标记为待证**。

## Next Step

1. 下次遇到 radiosity 线的空档，优先补 **hemi-cube 1985**（它是 $V$ 第一次进入 form factor 的时刻，也是"遮挡靠渲染"这个传统的起点）；
2. 若读者要沿烘焙线深入：**progressive refinement 1988 → 聚类 1994/1995 → 2006 下界** 是一条完整的"复杂度演进"链，可与 [[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm|1991]] 拼成一张四节点的价目表；
3. 把本页第 4 节（遮挡的三种代数位置）作为判据，去扫一遍库里所有"带可见性项"的页——凡是被积函数里有 $V$ 的地方，都该问一句"它现在是乘着的还是加着的"。
