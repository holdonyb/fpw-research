# 单平面波逆散射研究总索引

**关于声软障碍散射、精确远场非唯一性及 Lean 4 形式化的完整研究入口。**

[English index](README.md) · [中文研究地图](README.zh.md)

## 核心问题

固定一束入射平面波

$$
u^{\mathrm i}(x)=e^{ikd\cdot x},\qquad k>0,\quad |d|=1.
$$

如果测得所有观测方向上的复远场，能否唯一确定有界声软障碍？

这里收录的公开项目在允许多个分量的障碍类中给出了精确非唯一性构造。先给定 $k$ 和 $d$，再构造两个不同的障碍。它们在共同外域中的总场逐点相同，散射场和复远场也完全相同。

## 三条构造路线和两份独立研究稿仓库

| 项目 | 维数与几何 | 主要结果 | 形式化入口 |
| --- | --- | --- | --- |
| [fpw-two-walls](https://github.com/holdonyb/fpw-two-walls) | 平面，$n=2$ | 一组有限公共被动圆盘和两个嵌套中心 Jordan 域 | [FPW.counterexamples](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/Counterexample.lean) |
| [fpw-rotating-walls](https://github.com/holdonyb/fpw-rotating-walls) | 任意固定 $n\ge3$ | 旋转双壁装置，分量为 $B^2\times S^{n-2}$ 型 | [Rotating.all_dimensions](https://github.com/holdonyb/fpw-rotating-walls/blob/main/bridge/AllDimensions.lean) |
| [fpw-two-components](https://github.com/holdonyb/fpw-two-components) | 任意固定 $n\ge2$ | 每组恰好两个球拓扑分量，共用一个远处分量 | [DiskPair.all_dimensions](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/AllDimensions.lean) |
| [fpw-fixed-target-identifiability](https://github.com/holdonyb/fpw-fixed-target-identifiability) | 研究稿 | 固定目标几乎必然可辨识性 | [FPW.Tests](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/FPW/Tests.lean) · [主定理审计](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/MAIN_THEOREM_AUDIT.md) · [verify.ps1](https://github.com/holdonyb/fpw-fixed-target-identifiability/blob/main/verify.ps1) |
| [fpw-passive-wavefield-synthesis](https://github.com/holdonyb/fpw-passive-wavefield-synthesis) | 每个固定维数 $n\ge2$ | 任意有限阶被动局部波场合成 | [合成总定理](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive/Synthesis.lean) · [Passive](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Passive.lean) · [Audit](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/Audit.lean) · [无条件边界](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/UNCONDITIONAL_BOUNDARY.md) · [verify.ps1](https://github.com/holdonyb/fpw-passive-wavefield-synthesis/blob/main/verify.ps1) |

三条路线互相补充。二维项目是最初的有限微盘阵列构造。旋转项目把这套装置延拓到高维，并保留固定的正数个公共分量。球拓扑项目从二维开始给出另一条构造，并明确每组的分量数为两个。

两份研究稿仓库分别收录后续解析研究稿，并各自维护独立的 Lean 4 形式化层。固定目标仓库在给定逐对假设下处理可数候选库的几乎处处唯一性和 Hausdorff 维数结论，另有有限噪声歧义上界。不可数物理类的零维主张仍待证明。

被动合成仓库已经用 Lean 4 证明离散 Runge 逼近、被动实现和局部合成。固定正波数和单位入射方向，在补集连通的非空紧集上，同一组有限个两两不交的声软闭球可同时逼近局部 Helmholtz 解及其指定阶数以内的全部坐标导数。球阵保持任意给定的正净空，总场在球面上满足外侧连续零迹。构造允许分层以及层间半径不同。

## 按维数查找

| 维数 | 可用构造 |
| --- | --- |
| $n=2$ | [二维微盘阵列和嵌套 Jordan 域](https://github.com/holdonyb/fpw-two-walls/blob/main/docs/paper.zh.md) · [恰好两个球拓扑分量](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.zh.md) |
| $n=3$ | [旋转得到的 $B^2\times S^1$ 型分量](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/paper.zh.md) · [恰好两个球拓扑分量](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.zh.md) |
| 任意固定 $n\ge3$ | [旋转壁路线](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/paper.zh.md) · [球拓扑路线](https://github.com/holdonyb/fpw-two-components/blob/main/docs/paper.zh.md) |

旋转路线证明存在同一个正整数 $m$，使得对每个 $n\ge3$、每个正波数和单位入射方向，都能构造恰有 $m$ 个公共分量的例子。这里的 $m$ 不能任意预先指定。球拓扑路线使用一个公共分量，因此每组恰好有两个分量。两条路线中的障碍都可以依赖预先给定的波数和入射方向。

## 这些构造证明了什么

形式化声明涵盖有界开障碍、正则实解析边界、同一障碍内各分量闭包两两分离、外域连通、一束指定的单位平面波、Helmholtz 方程和声软零迹、真实 Sommerfeld 条件、连续复值远场函数，以及两个障碍的总场和全角复远场精确相同。

“每个分量同胚于开球”不等于“整个障碍连通”。当前反例都保留了公共分量。整个障碍只有一个连通分量的版本是另一个问题，现有项目没有把它作为结论。

## Lean 4 导航

### 二维微盘阵列项目

- [物理契约](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/Contract.lean)
- [独立陈述](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/check/Neutral.lean)
- [局部匹配定理](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/check/LocalMatch.lean)
- [前向映射的良定义性与非单射](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/FPW/ForwardMap.lean)
- [回放说明](https://github.com/holdonyb/fpw-two-walls/blob/main/lean/README.zh.md)

### 旋转双壁项目

- [物理契约](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/Rotating/Contract.lean)
- [独立陈述](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/check/Neutral.lean)
- [匹配定理](https://github.com/holdonyb/fpw-rotating-walls/blob/main/lean/check/Match.lean)
- [全维数构造](https://github.com/holdonyb/fpw-rotating-walls/blob/main/bridge/AllDimensions.lean)
- [固定公共分量数的加强命题](https://github.com/holdonyb/fpw-rotating-walls/blob/main/supplement/CommonStatement.lean)
- [核验记录](https://github.com/holdonyb/fpw-rotating-walls/blob/main/docs/verification.md)

### 球拓扑双分量项目

- [球拓扑契约](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/Contract.lean)
- [独立总场陈述](https://github.com/holdonyb/fpw-two-components/blob/main/Review/Question.lean)
- [全维数与二维入口](https://github.com/holdonyb/fpw-two-components/blob/main/Disk/AllDimensions.lean)
- [独立匹配文件](https://github.com/holdonyb/fpw-two-components/blob/main/Review/Match.lean)
- [根目录审计程序](https://github.com/holdonyb/fpw-two-components/blob/main/tools/Audit.lean)

三个项目均固定 Lean 4.31.0。每个仓库都保留自己的构建命令、源码和核验记录。球拓扑仓库已独立空缓存重放根目录构建，覆盖 444 个 Disk 模块、3 个复核模块以及主入口公理审计。

## 论文、PDF 和读本

- [二维论文与读本](https://github.com/holdonyb/fpw-two-walls/tree/main/docs)
- [二维英文论文 PDF](https://github.com/holdonyb/fpw-two-walls/releases/download/v1.2.0/Yin-Nonuniqueness-Planar-Scattering.pdf)
- [旋转壁论文与核验说明](https://github.com/holdonyb/fpw-rotating-walls/tree/main/docs)
- [球拓扑双分量中英文论文](https://github.com/holdonyb/fpw-two-components/tree/main/docs)
- [固定数据、候选数量和单侧判据笔记](https://github.com/holdonyb/fpw-two-walls/blob/main/docs/notes.zh.md)
- [二维论文 arXiv:2612.35174](https://arxiv.org/abs/2612.35174)
- [固定目标几乎必然可辨识性研究稿](https://github.com/holdonyb/fpw-fixed-target-identifiability)
- [被动局部波场合成研究稿](https://github.com/holdonyb/fpw-passive-wavefield-synthesis)

## 仓库边界

这个仓库是索引，不替换也不悄悄修改三个源项目。每个源项目保留自己的论文题目、代码、Lean 工具链和核验历史。索引只记录公开入口，源项目发生变化时单独更新。
