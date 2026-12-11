---
type: concept
user_level: Normal
aliases: [Global Illumination, GI, 全局光照, 全局照明, 间接光]
prerequisites: ["[[Rendering Equation]]"]
first_introduced: "1986（Kajiya 渲染方程给出完整表述）；工程近似路线自 1980s-90s 起（辐射度 / 路径追踪）"
---

# Global Illumination

## Definition

**把"间接光"完整计入的图像合成问题**——物体不仅被光源直接照亮，还被**其他物体反弹的光**照亮；而反弹光自身又参与下一次反弹，直到能量耗散。

```text
直接光（Direct）：光源 → 表面 → 眼睛                    只要打得到光源就行
全局光（GI）：    光源 → A → B → C → … → 眼睛            每个 bounce 都是一次全场景积分
```

- **GI 的完整解** = [[Kajiya — The Rendering Equation (1986)]] 的完整解；"直接光"只是它忽略多次反弹项的近似；
- **GI 的实时化史 = 一部"如何假装自己算了全部反弹"的近似史**——本笔记的核心价值就是这张近似谱系表。

## Core Principle

**为什么 GI 天然贵：账单写在"反弹次数"里。**

- 一次间接反弹 = 对**全场景**再积分一次（射线上要问"我打到了什么、它怎么反光"）；
- 反弹两次、三次……成本随路径长度增长，而画面质量的边际收益递减（能量逐次衰减）；
- **所以所有实时 GI 方案的共同结构是**：把"无限次、空间无界的反弹积分"改写成**有限采样 + 缓存/预计算/降维**的某个组合。**成本函数关于哪个变量线性**——评估任何 GI 方案的第一问；**预算定在"样本数"还是"误差"上**——第二问（1988 辐照度缓存给出后者的原型：质量定死、开销自适应）。

## 传统 GI 近似谱系（**读完这张表即可接手 [[Neural Global Illumination]] 的桥**）

| 代 | 方案 | 思路 | 成本/限制 |
|---|---|---|---|
| 0 | 环境光常数 / 半球光 | 全局一个数 | 无方向性（"死光"） |
| 1 | **IBL / 环境贴图** | 把"远处环境"作为光源；镜面用反射捕获 | 无局部遮挡（漏光） |
| 2 | **SH 表示（9 阶）** | 环境光的解析低频表示 | [[Ramamoorthi-Hanrahan — An Efficient Representation for Irradiance Environment Maps (2001)]]；移动端 GI 的根源 |
| 3 | **辐射度（Radiosity）** | 把间接光变成"面片之间传能量"的矩阵问题 | 静态、漫反射专用（1990s 离线/烘焙）——✅ **源头论文入库（2026-10-20）**：[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)]]（结论层 ≈25 分钟；"视角无关⇒可预计算"= 烘焙法理起点）；✅ **复杂度节点入库（2026-12-11）**：[[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm]]（$n^2\to O(n)$ 个块；遮挡 = 乘性 $V_e$ + 固定 16 条光线）→ 当代节点 [[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination\|Griesbach 2026]]（遮挡改成加性算子 + 显式集合 ⇒ $O(N\log^2N)$ 且误差可证）。详见 [[Radiosity]] |
| 3.5 | **光子图（Photon Mapping）** | **两趟**：光源侧先撒光子存成图（含方向），eye 侧再查表做密度估计 | **存"证据"而非"答案"**：换 BRDF 不用重走光路，但密度估计有偏 + 边界渗漏——✅ **源头论文入库（2026-11-01）**：[[Jensen — Global Illumination using Photon Maps (1996)]]（$w_p=\max(0,1-d/(kr))$ 锥形滤波归一化 $1-\frac{2}{3k}$；**216 颗 shadow photon ≈5 KB 砍掉 >70% shadow ray**；原话"所需的 photons 数不与物体数直接相关，而与**光通量的复杂度**相关"——**本库"预算 ∝ 变化复杂度"这条判据的最早出处**） |
| 4 | **PRT / 预计算转移** | 预烘"表面如何接收环境"的转移算子 | 静态几何；材质自由度受限——✅ **源头论文入库（2026-10-21）**：[[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)]]（**"烘算子而非烘答案"**：换灯只需一次点积，成本与灯数/灯尺寸无关；9 / 25 / 25×25 三档价目；结论层 ≈30 分钟） |
| 5 | **屏幕空间族（SSAO → SSGI / SSR）** | 只在已有像素里找反弹 | 便宜；**屏幕外一律丢失**（"屏幕空间 vs 引擎感知"） |
| 6 | **缓存/Direct 祖先族：Irradiance Caching / VPL / RSM / DDGI** | 把间接光"记在小本子上"复用 | ✅ **四节点齐（2026-10-03 / 10-04 / 10-06）**：[[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]]（**接收侧缓存**：缓存"表面收到的答案"，误差容限 a 决定点密度）+ [[Keller — Instant Radiosity (1997)]]（VPL = 把光路顶点变成"很多小灯"）+ [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]]（RSM = 第一个 bounce 存进阴影贴图，每像素固定样本 gather）+ **[[Majercik — Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields (2019)]]（DDGI = 动态辐照度场：探针网格 × 光追增量更新 × 滞后摊销——缓存族与光追时代的合流）**——**[[Neural Global Illumination]] 桥的经典侧自此完整** |
| 7 | **光追 GI（硬件）** | 真反弹，降噪器补噪声 | **DDGI（2019，探针场路线——见第 6 行）/ Lumen（UE 默认，表面缓存路线）/ MegaLights（直接光侧）**；贵，PC 高端 |
| 8 | **神经 GI** | 让网络学"间接光长什么样" | 离实时有数量级差距；见 [[Neural Global Illumination]]（Hard）——✅ **前馈分支 2026 样本入库（2026-10-27）**：[[2026-10-26-Zhang — RADIANT Object-Centric Feed-Forward Global Illumination\|RADIANT]]（**把 token 单位从三角形换成物体**：$O(T^2)\to32N$ 即 $O(N^2)$，3.3 dB 领先 RenderFormer；0.83 s/帧 @500 物体——研究级，非实时） |

## Historical Evolution

```text
1984  ★ Goral/Torrance/Greenberg/Battaile：**Radiosity 源头**（热工程 form factor + 能量矩阵；"视角无关⇒可预计算"= 烘焙法理起点；红蓝盒 color bleeding + 实体模型实拍验证）★ 2026-10-20 入库
1986  Kajiya：渲染方程（"全部反弹"第一次有完整表述）+ 路径追踪解
1997  ★ Veach & Guibas：**Metropolis Light Transport**——**"解算器即状态"的起点**：一条路径成为 Markov 链的当前状态，样本等权、画面明暗由**采样密度**体现（不是权重）；同时间下 $l_2$ 误差比双向路径追踪低 4.9×（门缝场景）。**它确立了"复用 + 重要性比修正 + 上界"这套语法，29 年后被 [[ReSTIR]] 在 GPU 上兑现** ★ 2026-10-30 入库
1996  ★ Jensen：**光子映射**——**"存证据"路线的起点**：两趟结构（light pass 存光子图 / eye pass 做密度估计）；拆"全局图 + 焦散图"两张；shadow photon（216 颗 ≈5 KB 砍 >70% shadow ray）；锥形滤波 $w_p=\max(0,1-d/(kr))$ 把估计从有偏推向可容忍。**"所需 photons 数不与物体数相关，而与光通量复杂度相关"是"预算 ∝ 变化复杂度"的最早表述** ★ 2026-11-01 入库
1984-90s  辐射度方法（面片间传能）——工程界第一次尝到"间接光"的甜头（离线）
1988  Ward / Rubinstein / Clear：**辐照度缓存（IC）——缓存族接收侧源头**（答案视图无关 + 误差容限 a + 八叉树 + 跨渲染复用；"Caching"一词进入 GI）★ 2026-10-04 入库
1991  ★ Hanrahan / Salzman / Aupperle：**层次 radiosity**——误差预言器同时当细分判据/终止/精度保证，把 $n^2$ 个形状因子压到 $O(n)$ 个块（98 多边形：10 亿对 ⇒ 15,526 条 link，1 分钟）。**遮挡被写成 $F=V_eF_e$，一个乘在传输上的标量** ⇒ 数值便宜、结构不可压，这个位置决定了之后三十五年的天花板；结论里留下三问（给定精度的可见性 / patch-to-patch / 全可见全不可见的快速判别）★ 2026-12-11 入库
1997  Keller：Instant Radiosity——**VPL 起源**（缓存族随机侧）★ 2026-10-03 入库
2005  Dachsbacher & Stamminger：RSM——**缓存族结构化侧**（每像素固定样本）★ 2026-10-03 入库
2001  ★ Ramamoorthi & Hanrahan：**SH 辐照度环境贴图**——无遮挡漫反射 = 9 个系数（解析解，移动端 GI 的数学根源）
2002  ★ Sloan / Kautz / Snyder：**PRT**——把**可见性**塞进同一个 SH 基：9 → 25 系数，向量 → 矩阵；"烘算子而非烘答案"，换灯只需一次点积（129 Hz / 2002 年硬件）★ 2026-10-21 入库
2000s  实时阴影/环境光工程化；SSAO（2007 前后）
2010s  SSGI / SSR / 体素 GI / 光追 GI 原型
2019  ★ DDGI（Majercik et al.，JCGT）：**缓存族进入光追时代**——探针网格 + 每帧增量更新 + 滞后摊销 + 矩可见性；"缓存族 × 硬件光追"的合流点（**2026-10-06 入库**）
2020- RTXGI SDK 产品线：逆水寒（2020 首个游戏）→ ICARUS / THE FINALS；UE4 插件 + Unity
2020s  Lumen 把"软件/硬件光追 GI"做成引擎默认；烘焙与实时合流
2021  神经 GI 成为独立研究方向（本库 [[Neural Global Illumination]]，Hard）；NRC 把 DDGI/IC 的"缓存介质"换成神经网络
    《Scaling Probe-Based Real-Time Dynamic GI for Production》（JCGT 10(2), 2021）——DDGI 的生产化补丁集
2026  MegaLights（动态光源侧 Production）+ E-Day 把"全 GI"与硬件光追门槛绑定（强约束样本）；RTXGI SDK v2.x 内 NRC/SHaRC 与经典探针并置
2026  ★ Griesbach & Burstedde：**遮挡不再是函数，是集合**——反辐射度（$K=K_{\text{free}}-A$）+ 阴锥（$O(1)$ 个半空间交出的凸体）+ QMC 分数遮挡 ⇒ 首个 $O(N\log^2N)$ 且遮挡误差**可证**（$\le\hat C(z)\log L/\sqrt L$，对网格细化一致）。这一步正好交付 1991 结论里那三问 ★ 2026-12-11 入库
```

## Important Papers

| 节点 | 角色 | 状态 |
|---|---|---|
| [[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)]] | **Radiosity 源头**（漫反射互反射特解；"视角无关⇒可预计算"——烘焙/Lightmass 的法理起点；"改 X 重算什么"三档失效价目表） | ✅ **2026-10-20 入库** |
| [[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm]] | **Radiosity 的复杂度节点**：误差预言器（一个量当判据/终止/保证）+ 块状矩阵 $O(n)$；遮挡 = 乘性 $V_e$，**81.4% 的交互是布尔的**（52.6% 全可见 + 28.8% 全不可见）——今天"把遮挡当集合"的实证依据；结论三问是 2026 的全部题目 | ✅ **2026-12-11 入库**（A 经典·历史重要性 5） |
| [[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination\|Griesbach 2026]] | **遮挡的代数位置改了**：$K=K_{\text{free}}-A$（加性算子 + 显式阴锥集合）⇒ 主核光滑可压、遮挡项 $O(1)$ 判包含 ⇒ $O(N\log^2N)$ + 确定性网格一致误差界。**"误差当参数"从猜变成证** | ✅ **2026-12-11 入库**（A- 前沿） |
| [[Kajiya — The Rendering Equation (1986)]] | "全部反弹"的完整表述（本概念的容器） | ✅ 入库 |
| [[Ramamoorthi-Hanrahan — An Efficient Representation for Irradiance Environment Maps (2001)]] | 环境光的 9 阶 SH（移动端 GI 根源） | ✅ 入库 |
| [[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)]] | **PRT / 预计算转移**（谱系第 4 行源头：把可见性与互反射纳入 SH 基；"烘算子"⇒ 换灯免费、几何锁死；三档价目 9 / 25 / 25×25） | ✅ **2026-10-21 入库** |
| [[Keller — Instant Radiosity (1997)]] | **VPL 起源**（缓存族随机侧源头："光照场 = 一组点光源"；每盏 VPL 一遍渲染） | ✅ **2026-10-03 入库** |
| [[Jensen — Global Illumination using Photon Maps (1996)]] | **光子映射 / "存证据"路线起点**（两趟结构 + 两张图分离 + shadow photon + 锥形滤波；**"预算 ∝ 光通量复杂度，不 ∝ 物体数"的最早出处**） | ✅ **2026-11-01 入库**（A 经典·历史重要性 5） |
| [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]] | **RSM**（缓存族结构化侧源头：pixel light + 每像素固定样本；"成本 ∝ 像素 × 常数"的 2005 原型） | ✅ **2026-10-03 入库** |
| [[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]] | **辐照度缓存（IC）**（缓存族**接收侧**源头：答案视图无关 + 误差容限 a + 八叉树 + 跨渲染复用；**NRC 2021 的直接祖先**——缓存对象就是本篇定义的辐照度） | ✅ **2026-10-04 入库** |
| [[Majercik — Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields (2019)]] | **DDGI**（缓存族**现代形态/合流点**：探针网格 + 8×8/16×16 八面体编码 + 每帧 m×n 射线 + 滞后 α∈[0.85,0.98] + Chebyshev 矩可见性；"每帧 m×n 射线"= 固定样本预算家族 2019 节点；RTXGI 产品线起点） | ✅ **2026-10-06 入库** |
| [[LightOpt — Lights Optimization for Real-Time Rendering]] | 用可微优化反推"光照布局怎么配" | ✅ 入库（DR 桥目标） |
| [[2026-10-26-Zhang — RADIANT Object-Centric Feed-Forward Global Illumination\|RADIANT (2026)]] | **前馈分支（第 8 行的第二个样本）**：不是"缓存介质换成网络"，而是**整个 GI 求解换成一次前向**——每物体 32 个 surface-patch token 走 `invariant form-factor attention`，传输序列从三角形数 T 压到 32N（中位 3,205 → 320）；3.3 dB 领先 RenderFormer，0.83 s/帧 @500 物体（研究级，非实时） | ✅ **2026-10-27 入库**（A 前沿） |
| 神经 GI 侧：| 见 [[Neural Global Illumination]] 的桥 | 观察 |

## Related Concepts

- [[Rendering Equation]] —— GI = 它的完整解（**本概念的直接前置**）
- [[Radiosity]] —— 谱系第 3 行的**独立概念页**（2026-12-11 建）：四条结构自由度 + **遮挡的三种代数位置**（不在方程里 / 乘在传输上 / 加在传输上）——本表第 3 行自此有页可点
- [[Real-Time Global Illumination]]（Technology）—— 实时化工程侧（Lumen / DDGI / MegaLights）
- [[Neural Global Illumination]]（Hard）—— 学习侧目标；**本条目第 6 行（RSM/VPL/缓存）就是它的桥材料**
- [[Budget Units]] —— **本表的隐藏横轴**：八代近似的真正差别不是"用了什么数学"，而是"用哪个量计价"（面片 / 转移算子 / 样本 / 探针 / 三角形 token / 物体 token）——2026-10-27 由 RADIANT 触发建立
- [[Shadow Mapping]] —— 直接光侧的影子账（"每灯 +1×"）；GI 侧的成本法则在反弹次数
- [[Participating Media]] / [[Linear Transport Theory]] —— 体积 GI（雾中光柱、云的自阴影）
- [[Scalability and Quality Tiers]] —— GI 的档位化（烘焙 vs 实时、SH vs 光追）

## Technologies

- [[Real-Time Global Illumination]]（引擎侧总条目）· Lumen · DDGI · MegaLights（直接光现代化）
- 烘焙管线（Lightmass / 预计算 GI）

## Game Applications

- **开放世界的时间预算**：昼 / 夜 / 天气切换下"光照要不要重算"是 GI 选型的核心（烘焙静态 vs 实时动态）；
- **艺术意图**：GI 的"准不准"与"好不好看"在本库已有样本（[[Temporal Stability and Artistic Intent]]：巫 3 的"氛围 vs 准确"）；
- **与你预算工作的接口**：动态灯光维度（≤3/≤2/≤1/0）的成本本质 = "每盏灯要不要再买一次 GI/阴影账"——**MegaLights 之后，PC 档的账从"灯数"改写成"光照复杂度"**。

## Personal Knowledge

- `user_level: Normal`（**桥材料层**）——分层读法：
  - **机制层（Easy，不复述）**：反弹 / 能量衰减 / 直接光 vs 间接光的直觉——你的日常工作；
  - **成本模型层（Normal，本笔记主体）**：**八个近似的取舍结构**（空间边界 / 时间复用 / 维度约简 / 采样预算）；具名缺口 = RSM / VPL / 缓存族的机制（**30 分钟级，查表可得**）。
- **一句话检验**：能说出"**每一个实时 GI 方案都是在回答'把无限反弹积分换成什么有限结构'**"即到位。

## Learning Gap

- ✅ **需要**（30 分钟级）**已落库四节点**：RSM / VPL 的"缓存结构"= [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]]（四缓冲 shadow map + pixel light + 每像素 ~400 固定样本 + 屏幕空间插值）+ [[Keller — Instant Radiosity (1997)]]（光路顶点 = VPL + 逐灯渲染累加）+ **[[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]]（接收侧缓存：误差容限 a + 八叉树 + 加权插值——"缓存答案"的源头）** + **[[Majercik — Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields (2019)]]（DDGI：缓存族的现代形态——探针场 + 光追更新 + 时间摊销）**——**[[Neural Global Illumination]] 桥的经典侧自此完整**（配 [[间接光缓存族_RSM 2005 与 Instant Radiosity 1997 双源图解|双源图解]] + [[接收侧缓存_Ward 1988 辐照度缓存图解]] + [[探针辐照度场_DDGI 2019 图解]]）；
- **不需要**：辐射度矩阵求解的数值细节、PRT 的 SH 旋转/乘积推导（工具已废弃，只需知道它存在过）——但**两篇源头论文的结论层都值得读**：[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)|Goral 1984]]（B=E+ρH 能量账 + "视角无关⇒可预计算" + 三档失效价目表，≈25 分钟，2026-10-20 已入库）+ [[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)|Sloan 2002 PRT]]（"烘算子 vs 烘答案" + 9/25/25×25 三档价目 + 三条锁，≈30 分钟，2026-10-21 已入库）。

## Next Step

1. ~~查清 RSM / VPL 的代表文献（记名 → 必要时入库），补齐 [[Neural Global Illumination]] 桥的前置缺口~~ ✅ **2026-10-03 完成**（[[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]] + [[Keller — Instant Radiosity (1997)]] 双源入库）；~~DDGI 按需~~ ✅ **2026-10-06 入库**（[[Majercik — Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields (2019)]]——缓存族四节点齐、桥的经典侧完整）；
2. 做"动态灯光维度复审"时，把本表第 7 行（DDGI / Lumen / MegaLights 三条路线的能力边界）与你的五档矩阵对照一次；
3. 保持与 [[Real-Time Global Illumination]]（Technology）的同步：引擎侧有新证据（如 E-Day 实测）时双向更新。

## Notes

- **为什么现在才建**：首日建库时本概念被列为"基础锚点"但文件一直缺失（[[Neural Global Illumination]] 的桥长期缺"经典 GI 近似"这一环）——2026-09-30 链接完整性检查时发现并补齐。同期补齐的还有 [[Real-Time Rendering]]。
- **2026-10-03 更新**：**谱系表第 6 行（缓存族）具名缺口闭合**——[[Keller — Instant Radiosity (1997)]] + [[Dachsbacher-Stamminger — Reflective Shadow Maps (2005)]] 双源入库；第 6 行自此从"⚠️ 记名"升级为"✅ 可读"。
- **2026-10-04 更新**：**缓存族第三源（接收侧）入库**——[[Ward — A Ray Tracing Solution for Diffuse Interreflection (1988)]]（辐照度缓存）；第 6 行"三源齐"（1988 接收侧 / 1997·2005 光侧），并补入第二种预算语言——**"误差定预算"（a = 质量旋钮）与"样本定预算"并列**。配 [[接收侧缓存_Ward 1988 辐照度缓存图解|第三源图解]]。
- **2026-10-06 更新**：**缓存族第四节点（现代形态）入库**——[[Majercik — Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields (2019)]]（DDGI）；第 6 行四节点齐 + 第 7 行路线边界更新（**DDGI 探针场 / Lumen 表面缓存 / MegaLights 直接光**三条路线并存）；"固定样本预算"家族补 2019 节点（**每帧 m×n 射线**）+ 新语言"**收敛可从空间维度挪到时间维度**"（摊销）。配 [[探针辐照度场_DDGI 2019 图解|DDGI 图解]]。
- **2026-10-20 更新**：**第 3 行（Radiosity）落位**——[[Goral — Modeling the Interaction of Light Between Diffuse Surfaces (1984)]] 入库（A 经典·历史重要性 5），全谱系表自此**每一行都有论文节点**；触发点 = 读者 [[Lightmass in the Rendering Knowledge Map|Lightmass 专题]]（同日建立）点名"漫反射互反射特解"却无笔记——经典线补位，烘焙线（第 3/4 行）与缓存线（第 6 行）两侧都有源头可考。
- **2026-10-21 更新**：**第 4 行（PRT）落位**——[[Sloan — Precomputed Radiance Transfer for Real-Time Rendering (2002)]] 入库（A 经典·历史重要性 5）。这条补的是**"上一行与下一行之间的必由之路"**：Radiosity 把**答案**烘死（换灯重解），PRT 把**算子**烘活（换灯一次点积），缓存族（第 6 行）再把答案做成可增量更新——三者是同一权衡轴（**哪个变量被冻结**：视角 → 光照 → 几何）上的三个点。同时新建概念 [[Spherical Harmonics]]（第 2 行与第 4 行共用的坐标系）。
- **2026-10-27 更新**：**第 8 行（神经 GI）的前馈分支落位**——[[2026-10-26-Zhang — RADIANT Object-Centric Feed-Forward Global Illumination|RADIANT]] 入库。此前第 8 行只有"缓存介质换成网络"这一条路（NRC / 神经辐照度缓存，本质仍是**逐场景拟合 + 运行时查询**）；RADIANT 是**另一条路：训练一个跨场景的传输求解器，运行时一次前向**。两者的分界线不在"神不神经"，在**"要不要在目标场景上训练"**——这也是本库第一次能把"神经 GI"拆成两个成本结构完全不同的阵营（拟合派：显存 + 每场景训练；前馈派：固定权重 + 每帧前向，但需要用 token 单位把复杂度压下来）。同日的 [[Budget Units]] 正是这次拆分的副产品。
- **2026-11-01 更新**：**"存证据"这条以前没有名字的旁支落位**——[[Jensen — Global Illumination using Photon Maps (1996)]] 入库（A 经典·历史重要性 5），谱系表新增 **3.5 行**。这次补的不是"某一代"的源头，而是**一整条被谱系表漏掉的路线**：表里 0–8 的每一行都在回答"把无限反弹换成什么**有限结构**"，而光子图回答的是另一个问题——"**要不要现在就把它算成一个数**"。它存的是光子（事件），换 BRDF 不用重走光路；这与 [[Budget Units]] 里"计价对象"那条横轴合流，也在 [[Walk on Spheres]] 新增的「**轴三：存什么**」里成为"证据 vs 答案 vs 算子"三分法的第一个实例。**顺带确认本库一条判据的出生年份**：Jensen 原文"所需的 photons 数不与物体数直接相关，而与光通量的复杂度相关"——这是"预算 ∝ 变化复杂度"最早的书面表述，比本库之前的引用源早了 20 余年。
- **2026-12-11 更新**：**第 3 行（Radiosity）从"一个源头论文 + 一句 1990s"补成一条完整谱系**——[[Hanrahan 1991 — A Rapid Hierarchical Radiosity Algorithm]] 入库（A 经典·历史重要性 5，填的是本库 `hierarchical radiosity` **0 命中**这个空洞）+ [[2026-12-11-Griesbach — A Nlog2N Radiosity Method for Global Illumination|Griesbach & Burstedde 2026]] 入库，并新建概念 [[Radiosity]]（第 91）。**这一格补的不是"又一个 GI 方法"，是"一个东西在核里的位置怎么决定它能不能被加速"**：1991 把遮挡**乘**进传输（$F=V_eF_e$，数值便宜、结构不可压），2026 把它**减**出来（$K=K_{\text{free}}-A$，可压、多跑一遍）。同一件物理事实，换一个代数位置，可压缩性完全不同——本表 0–8 行里，只有第 3 行能把这个对照轴讲完整。
- 本概念**不是** [[Neural Global Illumination]] 的重复：前者是"问题与近似谱系"，后者是"神经方法目标"——关系为 Prerequisite（本概念 → 神经 GI）。
