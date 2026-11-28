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

取四维坐标 $(t,x,y,z)$，度规为 $\mathrm{diag}(1,-1,-1,-1)$，定向由 $\mathrm{vol}=dt\wedge dx\wedge dy\wedge dz$ 固定。电磁场写成

$$F=E_x\,dx\wedge dt+E_y\,dy\wedge dt+E_z\,dz\wedge dt+B_x\,dy\wedge dz+B_y\,dz\wedge dx+B_z\,dx\wedge dy .$$

电场项对应时间—空间平面，例如 $E_x\,dx\wedge dt=-E_x\,dt\wedge dx$；磁场项对应垂直于该场分量的定向空间面元。在 $t$ 恒定的空间片上 $dt=0$，故

$$\int_SF=\int_S\left(B_x\,dy\wedge dz+B_y\,dz\wedge dx+B_z\,dx\wedge dy\right)=\int_S\mathbf B\cdot d\mathbf S .$$

对外微分逐项展开，例如

$$d(E_x\,dx\wedge dt)=\partial_yE_x\,dy\wedge dx\wedge dt+\partial_zE_x\,dz\wedge dx\wedge dt,$$

并利用 $dt\wedge dx\wedge dy=dx\wedge dy\wedge dt$，得到四个独立分量

$$
\begin{aligned}
dF={}&(\nabla\cdot\mathbf B)\,dx\wedge dy\wedge dz\\
&+(\partial_tB_x+\partial_yE_z-\partial_zE_y)\,dy\wedge dz\wedge dt\\
&+(\partial_tB_y+\partial_zE_x-\partial_xE_z)\,dz\wedge dx\wedge dt\\
&+(\partial_tB_z+\partial_xE_y-\partial_yE_x)\,dx\wedge dy\wedge dt .
\end{aligned}
$$

所以 $dF=0$ 等价于 $\nabla\cdot\mathbf B=0$ 以及 $\nabla\times\mathbf E+\partial_t\mathbf B=0$，后者正是 Faraday 定律的三个分量。

## 源方程

令电流 1-形式 $j=\rho\,dt-J_xdx-J_ydy-J_zdz$。由 $\star dt=dx\wedge dy\wedge dz$、$\star dx=dt\wedge dy\wedge dz$、$\star dy=dt\wedge dz\wedge dx$、$\star dz=dt\wedge dx\wedge dy$，得

$$J:=\star j=\rho\,dx\wedge dy\wedge dz-J_x\,dt\wedge dy\wedge dz-J_y\,dt\wedge dz\wedge dx-J_z\,dt\wedge dx\wedge dy .$$

次数匹配的源方程是 $d\star F=\mu_0J=\mu_0\star j$。若把右端写成 $\mu_0\star J$，那里的 $J$ 必须指 1-形式 $j$；对 $3$-形式 $J$ 再取 $\star$ 会得到 $1$-形式，等式不成立。

## 计算 $d\star F$

星号表逐项作用，例如 $\star(dx\wedge dt)=dy\wedge dz$、$\star(dy\wedge dz)=dt\wedge dx$，于是

$$\star F=E_x\,dy\wedge dz+E_y\,dz\wedge dx+E_z\,dx\wedge dy+B_x\,dt\wedge dx+B_y\,dt\wedge dy+B_z\,dt\wedge dz .$$

再逐项求外微分并按循环次序排列：

$$
\begin{aligned}
d\star F={}&(\nabla\cdot\mathbf E)\,dx\wedge dy\wedge dz\\
&+(\partial_tE_x-\partial_yB_z+\partial_zB_y)\,dt\wedge dy\wedge dz\\
&+(\partial_tE_y-\partial_zB_x+\partial_xB_z)\,dt\wedge dz\wedge dx\\
&+(\partial_tE_z-\partial_xB_y+\partial_yB_x)\,dt\wedge dx\wedge dy .
\end{aligned}
$$

与 $\mu_0J$ 的四个系数比较，得到

$$\nabla\cdot\mathbf E=\mu_0\rho,\qquad \partial_t\mathbf E-\nabla\times\mathbf B=-\mu_0\mathbf J .$$

无 $c$ 因子的星号表采用 $c=1$ 的几何单位，此时 $\mu_0\varepsilon_0=1$。恢复一般单位后，体积分量给出 $\nabla\cdot\mathbf E=\mu_0c^2\rho=\rho/\varepsilon_0$，时间—空间分量给出

$$\nabla\times\mathbf B=\mu_0\mathbf J+\frac{1}{c^2}\frac{\partial\mathbf E}{\partial t}=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}.$$

$\mu_0\varepsilon_0=1/c^2$ 就落在这里的位移电流系数上。

## 源为什么是 3-形式

电荷由三维积分计数。在 $t=t_0$ 的区域 $V$ 上，含 $dt$ 的项全部消失，故 $\int_VJ=\int_V\rho\,dx\,dy\,dz=Q_V$。对一般三维超曲面 $\Sigma$，$\int_\Sigma J$ 计算穿过的净电荷；例如在 $x=$ 常量的超曲面上被积表达式只剩 $-J_x\,dt\wedge dy\wedge dz$，符号由超曲面取向决定。

$F$ 与 $\star F$ 都是 $2$-形式，外微分把它们映为 $3$-形式。四维 $\star:\Lambda^2\to\Lambda^2$ 借度规与定向重排电场、磁场分量，才使 $d\star F$ 与源 $3$-形式逐分量配对；直接算 $dF$ 得到的是齐次方程那一半。

## 相关

- [[电动力学/概念/Hodge星号|Hodge 星号]] — 用到的六项表与 $\star\star=-1$
- [[电动力学/概念/电磁场的微分形式描述|电磁场的微分形式描述]] — $F$ 的来源与 $dF=0$ 的几何读法
- [[电动力学/笔记/01-电磁现象的普遍规律|01 电磁现象的普遍规律]] — 四条方程的矢量写法
