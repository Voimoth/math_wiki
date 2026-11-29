---
title: Hodge 星号
created: 2026-11-26
updated: 2026-11-26
type: concept
tags: [differential-forms, hodge-star, metric, orientation]
confidence: high
sources: 肖建元《电动力学》讲义（预备知识：微分几何简介）
---

# Hodge 星号（étoile de Hodge, $\star$）

> [!question] 问题
> $\star$ 到底是什么？它只在三维有定义吗？换度规或换坐标它变不变？为什么有时 $\star\star=1$、有时 $\star\star=-1$？

## 1. 定义需要三样东西，缺一不可

1. **维数** $n$（$\star$ 把 $k$-形式送到 $n-k$-形式，所以必须知道 $n$）；
2. **度规** $g$（给出形式之间的内积 $\langle\cdot,\cdot\rangle_g$，以及体积形式 $\mathrm{vol}_g$ 的长度归一化）；
3. **定向**（决定 $\mathrm{vol}_g$ 的正负号）。

$\mathrm{vol}_g$ 不是任取的 $n$-形式：可定向流形上非零 $n$-形式处处存在，但**无度规时没有典范选择**，任意两个只差一个处处非零的函数因子；度规按「对任一正向正交标架 $\mathrm{vol}_g(e_1,\dots,e_n)=+1$」把它钉死，于是 $\mathrm{vol}_g=\theta^1\wedge\cdots\wedge\theta^n=\sqrt{|\det g|}\,dx^1\wedge\cdots\wedge dx^n$。乘上一个函数 $f$ 仍是 $n$-形式（$f\mathrm{vol}_g$ 是带权体积，例如电荷密度写 $\rho\,\mathrm{vol}_3$），但那已不是度规体积形式，用它会改变 $\star$。

因此 $\star$ 对**任意** $n$ 维定向（伪）黎曼流形都有定义，三维只是 $n=3$ 那一档。$n$ 维里它总满足 $\star:\Omega^k\to\Omega^{n-k}$，所以次数跑到「另一头」；三维里 $1\leftrightarrow2$ 的互换是 $n=3$ 的巧合。

## 2. 定义（一行，唯一性由非退化给出）

$$\omega\wedge\star\eta=\langle\omega,\eta\rangle_g\,\mathrm{vol}_g\qquad\text{对一切 }\eta\in\Omega^k .$$

固定 $\omega$，左边是 $\eta\mapsto\omega\wedge\eta$ 与 $\mathrm{vol}_g$ 配对得到的一个线性泛函；形式上的配对 $\Omega^{n-k}\times\Omega^k\to\mathbb R$ 非退化，所以「满足上式的 $\star\omega$ 」存在且唯一。这就是定义的全部内容，其它公式都是它的推论。

## 3. 算法（正交标架，可直接算）

取**定向正交**余标架 $\theta^1,\dots,\theta^n$：$\langle\theta^a,\theta^b\rangle=s_a\delta^{ab}$，$s_a=\pm1$，且 $\mathrm{vol}=\theta^1\wedge\cdots\wedge\theta^n$。

对递增多指标 $I=(i_1<\cdots<i_k)$，令 $J$ 为补集按递增排列，$\varepsilon$ 由

$$(\theta^{i_1}\wedge\cdots\wedge\theta^{i_k})\wedge\theta^J=\varepsilon\,\mathrm{vol}$$

确定（即把 $i_1,\dots,i_k$ 接上 $J$ 排成 $1..n$ 的符号）。则

$$\boxed{\ \star(\theta^{i_1}\wedge\cdots\wedge\theta^{i_k})=\varepsilon\Big(\prod_{a\in I}s_a\Big)\theta^{j_1}\wedge\cdots\wedge\theta^{j_{n-k}}.\ }$$

两个易错处：$I$ 必须**递增**（写 $dz\wedge dx$ 要先换成 $dx\wedge dz$ 并补一个负号）；度规有负号时**必须**乘 $\prod s_a$，这是洛伦兹号差的唯一入口。

## 4. 三维欧氏（$s_a=+1$，八项全表）

$$\star1=\mathrm{vol},\quad\star dx=dy\wedge dz,\quad\star dy=dz\wedge dx,\quad\star dz=dx\wedge dy,\quad\star\mathrm{vol}=1,$$

其余三项是反向（$\star(dy\wedge dz)=dx$，…）。由算法可验：$\star dy$ 对应 $\varepsilon=-1$，得 $-dx\wedge dz=dz\wedge dx$。

## 5. 四维 Minkowski（号差 $(+,-,-,-)$，六个 2-形式）

$\theta^0=dt,\theta^1=dx,\theta^2=dy,\theta^3=dz$，$s_0=+1$，$s_1=s_2=s_3=-1$，$\mathrm{vol}=dt\wedge dx\wedge dy\wedge dz$。逐项用 §3 的算法：

| $\omega$ | $\varepsilon$ | $\prod_{I}s_a$ | $\star\omega$ |
|---|---|---|---|
| $dt\wedge dx$ | $+1$ | $-1$ | $-dy\wedge dz$ |
| $dt\wedge dy$ | $-1$ | $-1$ | $dx\wedge dz$ |
| $dt\wedge dz$ | $+1$ | $-1$ | $-dx\wedge dy$ |
| $dx\wedge dy$ | $+1$ | $+1$ | $dt\wedge dz$ |
| $dy\wedge dz$ | $+1$ | $+1$ | $dt\wedge dx$ |
| $dz\wedge dx$ | $-1$ | $+1$ | $dt\wedge dy$ |

最后一行提醒上面那个易错处：$\star(dz\wedge dx)=-\star(dx\wedge dz)$，而 $\star(dx\wedge dz)=(\varepsilon=-1)(\prod s=+1)dt\wedge dy=-dt\wedge dy$，故得 $+dt\wedge dy$。

这张表就是下一站写 Maxwell 方程要用的全部内容：电磁场 $2$-形式 $F$ 与它的 $\star F$ 分量正好互为这张表的像。

## 6. $\star\star$ 的符号

$$\star\star=(-1)^{k(n-k)+s}\quad\text{作用于 }k\text{-形式},\qquad s=\text{号差中负号的个数}.$$

- 三维欧氏（$n=3,s=0$）：$k=0,1,2,3$ 全为 $+1$，所以 $\star\star=\mathrm{Id}$。
- 四维 $(+,-,-,-)$（$n=4,s=3$）：$k=2$ 时 $(-1)^{2\cdot2+3}=-1$。验证：$\star(dt\wedge dx)=-dy\wedge dz$，再作用一次 $\star(-dy\wedge dz)=-dt\wedge dx$，确实变号。

> [!warning] 陷阱
> 1. $\star$ **不是逆算子**，也不必是「自己再作用一次回到原处」；$\star\star=\pm\mathrm{Id}$ 的符号依赖 $n,k,s$。
> 2. 换**定向** $\star$ 变号（左手坐标）；换**度规** $\star$ 整个变（曲线坐标里系数带 $h_i$）。
> 3. 三维里 $\star$ 恰好把 $1$-形式与 $2$-形式互换，于是 $\nabla\times$ 与 $\nabla\cdot$ 都能用 $\star$ 写出；四维里 $dF$ 与 $\star dF$ 都是 $2$-形式，「向量的旋度」这个解释不搬。
> 4. $\star$ 的定义里没有出现任何坐标，所以它不依赖坐标选取；但它的**分量**当然依赖坐标。

> [!tip] 想法：为什么要造这个算子
> 因为外微分 $d$ 把次数往上加 $1$，而物理里「同一个量的两种描述」往往需要次数往**下**走：源方程要把 $2$-形式的 $F$ 与 $3$-形式的源配对，三维矢量分析要把 $2$-形式的 $dF$ 写回 $1$-形式。$\star$ 是唯一由度规与定向给出的「次数补全」手段，于是它也正好是度规进入 Maxwell 方程的门口。

## 相关

- [[电动力学/概念/散度与旋度的形式化|散度与旋度的形式化]] — 用 $\star$ 重写 grad/curl/div
- [[电动力学/概念/电磁场的微分形式描述|电磁场的微分形式描述]] — $F$、$dF=0$、$d\star F=\mu_0\star J$
- [[电动力学/笔记/04-微分几何预备|04 微分几何预备]] — $\star$ 的原出处
