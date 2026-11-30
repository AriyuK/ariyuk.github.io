---

layout: single
title: "Motion Warping学习"
excerpt: "记录Skew Warp的数学原理。"
permalink: /2026/11/30/2026-11-30-MotionWarping.html
math: true
author_profile: true
toc: true
toc_label: "文章目录"
categories:
  - 学习笔记
tags:
  - UnrealEngine
  - Motion Warping

---

## Skew Warp
Skew Warp 的中心思想是：把动画剩下的每一步重新分配，让角色在 Warp 窗口结束时对齐目标，同时保留原动作的步幅变化和侧移。具体表现是，把起点到终点的连线拉长、倾斜，再把原动画沿途的侧向起伏叠回去。 弧线整体会变形，但原来在哪一段向侧面偏出、在哪一段收回来，仍然能够看出来。
![向量图示]({{ '/assets/images/向量示意图.png'}})
### 第一步，求当前帧沿 $A$ 走了多少比例。 
把 $\Delta$ 写成平行于 $A$ 的分量 $rA$ ，加上垂直于 $A$ 的分量 $v$ 。

$$
\Delta=rA+v
$$

两边都和 $A$ 做点积。因为 $v$ 垂直于 $A$ ，所以 $v\cdot A=0$ ，于是：

$$\Delta\cdot A=r(A\cdot A)
\quad\Longrightarrow\quad
r=\frac{\Delta\cdot A}{A\cdot A}$$ 

### 第二步，把这份比例用到目标方向上。 
Skew Warp 要把整个剩余位移 $A$ 映射成 $B$ ，所以当前帧沿 $A$ 的 $rA$ 就映射成 $rB$ 。再加回原动画的垂直分量$v$，并代入 $v=\Delta-rA$ ：

$$
\Delta_{\mathrm{warp}}
=rB+v
=rB+(\Delta-rA)
=\boxed{\Delta+\frac{\Delta\cdot A}{A\cdot A}(B-A)}
$$ 

使用原动画垂直分量的原因是，让新的位移仍然保持原动画前进方向的相对侧向移动，进而保持大体趋势一致。
![保留形状]({{ '/assets/images/侧向偏移.png'}})
