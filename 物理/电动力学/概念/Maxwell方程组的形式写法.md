---
title: Maxwell 方程组的形式写法
created: 2026-11-26
updated: 2026-11-26
type: concept
tags: [electrodynamics, maxwell, differential-forms, hodge-star]
confidence: high
sources: 肖建元《电动力学》讲义（第一讲）
---

# Maxwell 方程组的形式写法（équations de Maxwell en formes différentielles）

四维时空取坐标 \((t,x,y,z)\)、号差 \((+,-,-,-)\) 及 \(\mathrm{vol}=dt\wedge dx\wedge dy\wedge dz\)，电磁场写成
$$
\begin{aligned}
F={}&E_xdx\wedge dt+E_ydy\wedge dt+E_zdz\wedge dt\\
&+B_xdy\wedge dz+B_ydz\wedge dx+B_zdx\wedge dy .
\end{aligned}
$$
电场项对应一条空间方向与一条时间方向张成的面元，磁场项对应纯空间的有向面元。在 \(t\) 恒定切片上 \(dt=0\)，所以
$$
\int_SF=\int_S\left(B_xdy\wedge dz+B_ydz\wedge dx+B_zdx\wedge dy\right)
=\int_S\mathbf B\cdot d\mathbf S .
$$
逐项微分并合并同类项，得到
$$
\begin{aligned}
dF={}&(\nabla\cdot\mathbf B)\,dx\wedge dy\wedge dz\\
&+(\partial_tB_x+\partial_yE_z-\partial_zE_y)\,dt\wedge dy\wedge dz\\
&+(\partial_tB_y+\partial_zE_x-\partial_xE_z)\,dt\wedge dz\wedge dx\\
&+(\partial_tB_z+\partial_xE_y-\partial_yE_x)\,dt\wedge dx\wedge dy .
\end{aligned}
$$
所以 \(dF=0\) 恰好等价于
$$
\nabla\cdot\mathbf B=0,\qquad
\nabla\times\mathbf E+\partial_t\mathbf B=0 .
$$

电流 \(1\)-形式取为 \(j=\rho dt-J_xdx-J_ydy-J_zdz\)。由 \(\star dt=dx\wedge dy\wedge dz\)、\(\star dx=dt\wedge dy\wedge dz\)、\(\star dy=dt\wedge dz\wedge dx\)、\(\star dz=dt\wedge dx\wedge dy\)，源 \(3\)-形式为
$$
J=\star j=\rho\,dx\wedge dy\wedge dz
-J_xdt\wedge dy\wedge dz
-J_ydt\wedge dz\wedge dx
-J_zdt\wedge dx\wedge dy .
$$
因此次数匹配的方程是 \(d\star F=\mu_0J\)：两边都是 \(3\)-形式。再对 \(J\) 取星号会得到 \(1\)-形式 \(\star J=j\)，不能直接与 \(d\star F\) 比较；等价写法应是 \(\star d\star F=\mu_0j\)。

六个二维基元素的星号由余标架公式逐一算得
$$
\begin{array}{c|cccccc}
\omega&dt\wedge dx&dt\wedge dy&dt\wedge dz&dy\wedge dz&dz\wedge dx&dx\wedge dy\\ \hline
\star\omega&-dy\wedge dz&-dz\wedge dx&-dx\wedge dy&dt\wedge dx&dt\wedge dy&dt\wedge dz
\end{array}
$$
利用 \(dx\wedge dt=-dt\wedge dx\)，便有
$$
\star F=E_xdy\wedge dz+E_ydz\wedge dx+E_zdx\wedge dy
+B_xdt\wedge dx+B_ydt\wedge dy+B_zdt\wedge dz .
\]
继续微分可得
$$
\begin{aligned}
d\star F={}&(\nabla\cdot\mathbf E)\,dx\wedge dy\wedge dz\\
&+\bigl(\partial_tE_x-(\nabla\times\mathbf B)_x\bigr)dt\wedge dy\wedge dz\\
&+\bigl(\partial_tE_y-(\nabla\times\mathbf B)_y\bigr)dt\wedge dz\wedge dx\\
&+\bigl(\partial_tE_z-(\nabla\times\mathbf B)_z\bigr)dt\wedge dx\wedge dy .
\end{aligned}
$$
与 \(\mu_0J\) 的四个分量比较，在几何单位 \(c=1\) 中有 \(\mu_0\varepsilon_0=1\)，即 \(\mu_0=1/\varepsilon_0\)，于是
$$
\nabla\cdot\mathbf E=\mu_0\rho=\frac{\rho}{\varepsilon_0},
\qquad
\nabla\times\mathbf B=\mu_0\mathbf J+\partial_t\mathbf E
=\mu_0\mathbf J+\mu_0\varepsilon_0\partial_t\mathbf E .
$$
恢复 SI 单位时，时间坐标及 \(F,j\) 各分量的量纲因子须一并恢复；通常矢量方程为
$$
\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0},\qquad
\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\partial_t\mathbf E .
$$
\(\mu_0\varepsilon_0=1/c^2\) 出现在第二式的位移电流项；几何单位 \(c=1\) 只是使该系数等于 \(1\)，而 SI 中以秒计时的该系数为 \(1/c^2\)。
## 相关

- [[电动力学/概念/散度与旋度的形式化|散度与旋度的形式化]] — $\nabla\cdot=\star d\star$、$\nabla\times=\star d$
- [[电动力学/概念/Hodge星号|Hodge 星号]] — 四维六项表与 $\star\star=-1$
- [[电动力学/笔记/01-电磁现象的普遍规律|01 电磁现象的普遍规律]] — 四条方程的矢量写法
