---
title: An 的简单性（n≥5）
created: 2026-12-09
updated: 2026-12-09
type: concept
tags: [group-theory, algebre, simplicity]
sources: [代数III 正课讲义, 本页推导]
confidence: high
---

# $\mathfrak{A}_n$ 的简单性（$n\geqslant5$）

> [!question] 本页要回答什么？
> [[代数III/概念/A5单性与60阶群|$\mathfrak{A}_5$ 那页]]的逐类排除只花 $60$ 的算术，到 $n=6$ 就没了。对一般 $n$ 用什么？「写出表示、查每个表示的核」这条路能不能推广？

## 1. 定理，以及两条不能推广的路

> [!note] 定理
> $n\geqslant5$ 时 $\mathfrak{A}_n$ 是单群；$\mathfrak{A}_4$ 不单（$V_4\triangleleft\mathfrak{A}_4$），$\mathfrak{A}_3\cong C_3$ 单。

已有的两条证明各自绑死了 $n$：

- $\mathfrak{A}_4$ 靠把正规子群写出来：三个一维表示的核都是 $V_4$。
- $\mathfrak{A}_5$ 靠共轭类大小 $1,15,20,12,12$：含单位元的正规子群阶必须是这些数的部分和且整除 $60$，而 $13,16,21,28,33,36,40,45,48$ 都不整除 $60$。特征标没有出场。

这两招都是穷举 $n$ 的具体数据。$\mathfrak{A}_n$ 的共轭类大小随 $n$ 增长（最少的非平凡类是 $2\binom n3$ 个 3-循环），没有穷举的可能，所以需要一条与 $n$ 无关的论证 —— 见 §2。

## 2. 与 $n$ 无关的证明：最小支撑

> [!note] 引理 1（3-循环生成）
> $n\geqslant3$ 时 $\mathfrak{A}_n$ 由 3-循环生成。

**证明**。偶置换是偶数个对换之积，两两配对后只剩两种形状：共用一字母的 $(ab)(ac)=(acb)$，与不共字母的
$$(ab)(cd)=(acb)(acd).$$
（逐点验：两边都把 $a\mapsto b$、$b\mapsto a$、$c\mapsto d$、$d\mapsto c$。）故每个偶置换是 3-循环之积。$\square$

> [!note] 引理 2（单一共轭类）
> $n\geqslant5$ 时 3-循环在 $\mathfrak{A}_n$ 中构成**一个**共轭类。

**证明**。$C_{\mathfrak{S}_n}((123))=\langle(123)\rangle\times\mathfrak{S}_{n-3}$ 含奇置换 $(de)$（$d,e$ 取在 $\{1,2,3\}$ 之外，这要求 $n-3\geqslant2$），故 $C_{\mathfrak{A}_n}((123))$ 在其中指数 $2$，类大小
$$|\mathfrak{A}_n|/|C_{\mathfrak{A}_n}|=\tfrac{n!}{2}\Big/\tfrac{3(n-3)!}{2}=\tfrac{n(n-1)(n-2)}{3}=2\binom n3,$$
与 $\mathfrak{S}_n$ 中的类大小相同，故不分裂。$\square$

> [!note] 引理 3（核心）
> $n\geqslant5$，$1\neq N\triangleleft\mathfrak{A}_n$。则 $N$ 含 3-循环。

**证明**。取 $\sigma\in N\setminus\{1\}$ 使支撑 $s=|\operatorname{supp}\sigma|$ 最小。$\sigma$ 偶，故 $s\neq1,2$（支撑 $1$ 不可能，支撑 $2$ 是对换）。若 $s=3$ 则 $\sigma$ 已是 3-循环。下面设 $s\geqslant4$。除第一行外循环两两不交，按循环型只有五种可能，逐一取偶置换 $g$、令 $\sigma'=g\sigma g^{-1}\in N$，算 $\sigma'^{-1}\sigma\in N$ 的支撑：

| $\sigma$ 的循环型 | $g$ | $\sigma'^{-1}\sigma$ | 支撑 |
|---|---|---|---|
| 含长 $\geqslant4$ 的循环 $(a_1a_2a_3a_4\cdots)$ | $(a_1a_2a_3)$ | $(a_1a_2a_4)$ | $3<s$ |
| 两个 3-循环 $(a_1a_2a_3)(b_1b_2b_3)$ | $(a_1b_1b_2)$ | $(a_1b_1b_2a_2b_3)$ | $5<s$（此时 $s\geqslant6$） |
| 恰一个 3-循环，其余非平凡循环为 2-循环 | $(a_1b_1b_2)$ | $(a_1b_1)(a_2b_2)$ | $4<s$（此时 $s\geqslant7$） |
| 恰两对 2-循环 $(a_1a_2)(a_3a_4)$ | $(a_1a_2)(a_3e)$，$e\notin\operatorname{supp}\sigma$ | $(a_3ea_4)$ | $3<4$ |
| $\geqslant4$ 对 2-循环 | $(a_1a_2a_3)$ | $(a_1a_3)(a_2a_4)$ | $4<s$（此时 $s\geqslant8$） |

第一行：$\sigma'$ 含循环 $(a_2a_3a_1a_4\cdots)$，与 $\sigma^{-1}$ 相乘把 $a_1\mapsto a_2\mapsto a_4\mapsto a_1$ 而其余不动。第二行：$\sigma'$ 的两个 3-循环变成 $(b_1a_2a_3)(b_2a_1b_3)$，相乘得那个 5-循环。第三、五行同理。第四行 $g$ 是两对换之积（偶），$\sigma'=(a_1a_2)(a_3e)$，相乘得 $(a_3ea_4)$。全表唯一额外需要的点是第四行的 $e$，故只要求 $n\geqslant5$。每种情形都得到 $N$ 中支撑严格更小的非平凡元素，与 $s$ 的最小性矛盾，故 $s=3$。$\square$

> [!note] 定理的证明
> 由引理 3，$N$ 含 3-循环；由引理 2，$N$ 含全部 3-循环；由引理 1，$N=\mathfrak{A}_n$。$\square$

整条论证只用「共轭 + 计数」，没有一处依赖 $n$ 的具体值，也不需要 Sylow。

## 3. 表示论路线：判据是真的，但撬不动

> [!note] 判据
> 设 $G$ 有限且非平凡。$G$ 单 $\iff$ $G$ 的每个非平凡不可约复表示都忠实。

**证明**。$\Rightarrow$：$\ker\rho\triangleleft G$，若 $\ker\rho\neq1$ 则 $\ker\rho=G$，即 $\rho$ 平凡。$\Leftarrow$：若 $1\neq N\triangleleft G$ 且 $N\neq G$，取 $G/N$ 的非平凡不可约表示并沿 $G\to G/N$ 拉回，得核含 $N$ 的非平凡不可约表示。$\square$

（$G$ 平凡时右端空真而左端假，故「非平凡」不能省；无限群的方向 $\Leftarrow$ 还需要商群有足够多非平凡不可约表示。）

判据的代价是它要求掌握**全部**不可约表示的核。对 $\mathfrak{A}_n$：不可约表示由 $\mathfrak{S}_n$ 的分拆与「分裂判据」给出，而「核平凡」这一条对每个非平凡不可约逐行验证，等价于已经知道正规子群只有 $1$ 和 $\mathfrak{A}_n$ —— 正是要证的。这不是逻辑上的循环（特征标表可以独立算出），而是**没有杠杆**：判据把命题翻译成一句同样难的话。

反方向才有用：已知单，就能断言所有非平凡不可约忠实 —— [[代数III/概念/特征标与正交关系]] 与 $\mathfrak{A}_5$ 的特征标表都是这个方向的产物。

结构上的原因：表示论看见正规子群只有一条通道（核），所以证「没有非平凡正规子群」这种否定命题必须穷尽；而 §2 走的是正面命题「某个小元素存在并且生成」。工具与命题的类型要匹配。

## 4. 要表示论味道的统一证明：Iwasawa 引理

> [!note] Iwasawa 引理
> $G$ 传递且本原地作用于 $\Omega$，核 $K$，$G$ 完美（$[G,G]=G$）；$H=G_x$，且存在交换子群 $A\triangleleft H$ 使 $G=\langle gAg^{-1}:g\in G\rangle$。则对任意 $N\triangleleft G$：$N\leqslant K$ 或 $N=G$。特别地 $G/K$ 单，$K=1$ 时 $G$ 单。

**骨架**。$N$ 的轨道构成 $G$-不变区组系，本原性给出「$N\leqslant K$」或「$N$ 传递」。后者有 $G=HN$；又 $[A,n]\subseteq N$ 故 $A^n\subseteq AN$，于是 $G=\langle A^G\rangle\leqslant AN$，即 $G=AN$，从而 $G/N\cong A/(A\cap N)$ 交换；完美性把它提升成 $N=G$。$\square$

这正是 [[代数III/概念/PSLn单性]] 用的骨架：射影空间上的作用（传递 + 忠实）、$P$ 极大给本原、平延的单参数子群是 $P$ 的交换正规子群、完美性收尾。对 $\mathfrak{A}_n$ 换一套作用即可：

| $n$ | $\Omega$ | $H=G_B$ | $A$ |
|---|---|---|---|
| $5$ | $[5]$（自然作用，二传递故本原） | $\mathfrak{A}_4$ | $V_4$ |
| $6$ | $\binom{[6]}2$ | $\cong\mathfrak{S}_4$ | $B^c$ 上的 $V_4$ |
| $\geqslant7$ | $\binom{[n]}3$ | $\cong\mathfrak{S}_3\times\mathfrak{S}_{n-3}$ | $\langle(123)\rangle\cong C_3$ |

（$n=5$ 时 3-子集作用也行，$A=\langle(123)\rangle$；取自然作用只是为了少写一步本原性。）

三处共同点：$A$ 的共轭生成 $G$（$n\geqslant7$ 时共轭给出全部 3-循环；$n=5,6$ 时共轭给出所有四点子集上的 $V_4$，即全部双对换，再由 $(ab)(cd)\,(ab)(ce)=(ced)$ 得 3-循环），$\mathfrak{A}_n$（$n\geqslant5$）完美，作用忠实。

两个必须注意的地方：$n=6$ 时 **3-子集作用不本原**（互补配对 $\{B,B^c\}$ 是区组），只能退回 2-子集；$n\geqslant7$ 时 $H\cong\mathfrak{S}_{n-2}$ 若取 2-子集作用则**没有**非平凡交换正规子群（$\mathfrak{S}_{n-2}$ 的正规子群只有 $1,\mathfrak{A}_{n-2},\mathfrak{S}_{n-2}$，后两个非交换），所以必须抬到 3-子集。前提逐 $n$ 验，比 §2 贵得多。

唯一堪称纯表示论的成功是 $\mathfrak{A}_5\cong\mathrm{PSL}_2(5)$：走 BN-对与根子群。这套结构在 $\mathfrak{A}_n$（$n\geqslant6$）里不存在，恰好解释了为什么它只覆盖 $n=5$。

## 5. 一句话

单性用最小支撑证（正面命题：找出小元素）；表示论在相反方向出力（已知单 $\Rightarrow$ 非平凡不可约全忠实）。想用「查核」证「没有」，就得付穷举的代价，而穷举只能做到 $n=5$。

## 相关

- [[代数III/概念/A5单性与60阶群]] — $n=5$ 的逐类排除与 60 阶单群唯一性
- [[代数III/概念/PSLn单性]] — 同一副 Iwasawa 骨架在线性群上的样子
- [[代数III/概念/对称群]] — 循环型、共轭类、生成元
- [[代数III/概念/特征标与正交关系]] — 特征标、正交关系；与 §3 判据的用法对照
- [[代数III/概念/群论学习路径]] — 两条主线的汇合点
