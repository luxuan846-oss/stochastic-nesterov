# 核心科学问题的形式化（2026-10-29）

按 Lee–Kim App C 与 Foster et al. (COLT 2019) 的 minimax 写法，换成按迭代计数、给定采样计划的版本。以下下界与上界均为待证。

## 1. 问题类

$\mathcal P(L,L_\Delta,\sigma,D)$：实例 $P=(V,\{V(\cdot,\xi)\},z^0)$ 满足

1. $V$ 单调且 $L$-Lipschitz，存在零点 $z^\star$，$\lVert z^0-z^\star\rVert\le D$；
2. $\mathbb E_\xi V(z,\xi)=V(z)$，$\mathbb E_\xi\lVert V(z,\xi)-V(z)\rVert^2\le\sigma^2$；
3. $\mathbb E_\xi\lVert (V(x,\xi)-V(x))-(V(y,\xi)-V(y))\rVert^2\le L_\Delta^2\lVert x-y\rVert^2$。

## 2. 算法类

给定采样计划 $b=(b_k)$，$n_k:=\sum_{j\le k}b_j$。$\mathcal A_m(b)$：第 $k$ 步抽 $b_k$ 个新样本；可对本步及以前的样本在至多 $m$ 个由历史决定的点上求值（$m=2$ 覆盖 STORM）；由全部历史生成 $z^{k+1}$。

## 3. 度量

$$
\mathfrak r_k(b):=\inf_{\mathsf A\in\mathcal A_m(b)}\ \sup_{P\in\mathcal P}\ \mathbb E_P\lVert V(z^k_{\mathsf A})\rVert^2
$$

另加 almost-sure 版本：$k\lVert V(z^k)\rVert\to0$ a.s.，迭代点 a.s. 收敛。

## 4. 下界（待证）

$$
\mathfrak r_k(b)\ \gtrsim\ \frac{L^2D^2}{k^2}+\frac{\sigma^2}{n_k}
$$

- 第一项：确定性一阶下界，每步至多 $m$ 个查询点；来源 Yoon–Ryu 2021，对随机化算法与本算法类的适用性待核对。
- 第二项：Gaussian location 模型 $V(z)=z-\theta$，$V(z,\xi)=z-\theta+\xi$（凸二次函数的梯度，$L_\Delta=0$）。同一样本在不同点求值不增加关于 $\theta$ 的信息，van Trees 不等式给出 $\mathbb E\lVert z^k-\theta\rVert^2\gtrsim\sigma^2/n_k$。
- 推论：$o(1/k^2)$ 要求 $n_k/k^2\to\infty$；对 $b_k\asymp k^q$ 即 $q>1$，$q=1$ 不够。a.s. 版本可走 Le Cam 超有效性（非零测集外不可超有效），待核对。

## 5. 上界（主定理目标）

显式 Fast OGDA（FoCM 2025）中 $V(\bar z^k)$ 换为 mini-batch STORM 估计，$\gamma_k=c/(k+\alpha)$，$b_k\asymp k^q$。目标：$q>1$ 时 $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$、$k\lVert V(z^k)\rVert\to0$ a.s.、迭代点 a.s. 弱收敛。与下界在速率与门槛上同时匹配。

## 6. 科学问题

给定采样计划 $n_k$，随机单调方程的一阶方法的最优均方残差是否为 $\Theta(L^2D^2/k^2+\sigma^2/n_k)$？能否由常数步长、anytime 的方法达到，并有对应的 almost-sure 结论？

子问题：$q\le1$ 时第二项占主导。常数步长下估计器要以 $\sigma^2/n_k$ 的精度跟踪 $V$，$L_\Delta>0$ 时再注入要求 $b_k\gtrsim k$，与 $q<1$ 冲突；$L_\Delta=0$ 时无此障碍。$q=0$ 回到 Lee–Kim 的有限步情形，平衡区必须多付 log。

## 7. 与 Lee–Kim / Foster 的对应

| | Foster 2019、Lee–Kim | 本文 |
|---|---|---|
| 计数 | 总查询数 $Q$，固定精度 $\epsilon$ | 迭代数 $k$，给定采样计划 $n_k$ |
| 下界 | $LD/\sqrt\epsilon+\sigma^2/\epsilon$ 不可同时达到，平衡区多一个 log | $L^2D^2/k^2+\sigma^2/n_k$，$n_k\gg k^2$ 时两项不平衡，log 不出现 |
| 算法类 | 自适应随机化，可复用样本 | 同上，加每步至多 $m$ 个查询点 |
| 结论类型 | 期望 | 期望与 almost-sure |
