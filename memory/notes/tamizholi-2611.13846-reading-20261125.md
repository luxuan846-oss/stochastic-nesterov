# Tamizholi–Chandak–Singh, arXiv:2611.13846 阅读笔记（2026-11-25，未核对）

状态：用户的阅读笔记，作为参考保存，内容尚未核对。

## 问题设定

$$x_{k+1} = x_k + \beta_k (f(x_k) - x_k + M_{k+1}),\qquad r_k := \mathbb{E}[\lVert f(x_k) - x_k \rVert^2]$$

- Assumption 1：$f$ 在欧氏范数下 nonexpansive，$\mathcal{X}^\star$ nonempty。
- Assumption 2：$M_{k+1}$ 为 martingale difference，满足下列之一：
  - R：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2\lVert f(x_k)-x_k\rVert^2$
  - C：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2$
  - I：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2(1+\lVert x_k\rVert^2)$
- Assumption 3：$\beta_k=\beta/(k+K_0)^b$，$b\in(0,1)$，$0<\beta\le1/2$，$K_0\ge1$；R 下另需 $(1+\sigma^2)\beta_0<1$。

## 主要结果

| 噪声 | $b$ | 上界 | 下界或发散 | 最优 |
|---|---|---|---|---|
| R（Thm 1） | $0<b<1$ | $O(k^{-(1-b)})$ | $\Omega(k^{-(1-b)})$（Prop 1） | $O(k^{-(1-\epsilon)})$，$b=\epsilon$ |
| C（Thm 2） | $0<b\le1/2$ | $O(k^{-b}\log^2 k)$ | $\Omega(k^{-b}\log k)$（Prop 2） | $\widetilde{O}(k^{-1/2})$，$b=1/2$ |
| C（Thm 2） | $1/2<b<1$ | $O(k^{-(1-b)})$ | $\Omega(k^{-(1-b)})$（Prop 1） | 由 $b=1/2$ 支配 |
| I（Thm 3） | $1/2<b<1$ | $O(k^{-(1-b)})$ | $\Omega(k^{-(1-b)})$（Prop 1） | $O(k^{-(1/2-\epsilon)})$ |
| I（Thm 3） | $0<b\le1/2$ | 无一致上界 | $r_k\to\infty$（Prop 3） | 需 square-summable stepsizes |

## 上界证明主线

尾段加权 ergodic residual：

$$\bar{r}_{\ell,k} := \frac{\sum_{i=\ell}^k \beta_i r_i}{\sum_{i=\ell}^k \beta_i}$$

1. **全局 ergodic（Lemma 1–2）**：一步 drift

$$\mathbb{E}\lVert x_{k+1}-x^\star\rVert^2\le\mathbb{E}\lVert x_k-x^\star\rVert^2-\beta_k(1-\beta_k)r_k+\beta_k^2\mathbb{E}\lVert M_{k+1}\rVert^2$$

   求和后三种噪声只在累计噪声项上不同。R：噪声被负残差项吸收；C：$b<1/2$ 时 $\sum\beta_i^2\sim k^{1-2b}$ 主导；I：先得二阶矩一致界 $\Gamma_2$（唯一需要 $b>1/2$ 处），再归约为 C。

2. **noiseless restart（Lemma 3–6）**：$y_\ell=x_\ell$，$y_{k+1}=y_k+\beta_k(f(y_k)-y_k)$。偏差能量

$$\sum_{i=\ell}^k\beta_i\mathbb{E}\lVert\Delta_i\rVert^2\le2\sum_{i=\ell}^k\beta_i^2\mathbb{E}\lVert M_{i+1}\rVert^2$$

   与 noiseless 残差单调性，给出 $\bar{r}_{\ell+1,k}$ 对 $\bar{r}_{\ell,k}$ 的递推（Lemma 4）；从 $m$ 迭代到 $k-1$，扰动汇总为

$$S:=\sum_{i=m}^{k-1}\frac{\beta_i^{3/2}}{\sum_{j=i+1}^k\beta_j}$$

   R：$r_k\le\bar{r}_{m,k}\exp(2\sqrt{2}\sigma S)$；C/I：$r_k\le e(\bar{r}_{m,k}+2\bar{\sigma}^2S^2)$。取 $m=\lceil k/2\rceil$ 得 $S\le\Gamma_5\log(k+2)/(k+1)^{b/2}$。

## 下界与发散

- Example 1–2（Prop 1–2）：二维旋转 $R_\theta$，$\gamma=2(1-\cos\theta)$；Example 2 在 $\mathbb{R}^{2k}$ 用 $k$ 个正交旋转块逐块注入 Rademacher 噪声。实例依赖目标时刻 $k$（Remark 1）。
- Example 3（Prop 3）：$f(u,v)=(u,-v)$，$x_0=(1,0)$，不动点集为 $v=0$；沿不动点直线 $u$ 做 multiplicative random walk。$b<1/2$ 时 $r_k$ 按 $\exp(\Omega(k^{1-2b}))$ 发散；$b=1/2$ 且 $\sigma\beta>\sqrt{2}$ 时多项式发散。只否定均方收敛，迭代点仍可能 a.s. 收敛。

## 应用与相关工作

- Section 5：$(1/L)$-cocoercive $F$，$f=x-\eta F(x)$，$0<\eta\le2/L$。SGD 下 R 等价 strong growth；linear SA 满足 I；cocoercive games。
- Cortild–Cartis–Peypouquet（arXiv:2604.22581）：Hilbert space，要求每个采样算子 nonexpansive 且不动点处方差有限；本文只要求期望算子 nonexpansive。
- 其他：Bravo–Cominetti 2024；Blaser–Zhang 2026（Markovian）；Iiduka 2026（mini-batch KM）；Yang et al. 2609.28543；Cai et al. 2022；Bravo–Contreras 2026；Diakonikolas 2026；Chandak 2607.17595；Sarkar–Aggarwal 2607.13414。

## 笔记中记下的细节

1. Prop 3(b) 在 $b=1/2$ 依赖 $\sigma\beta>\sqrt{2}$。
2. App A.9 末句把 Thm 3 发散范围写作 $0<b<1/2$，遗漏 $b=1/2$。
3. 文末有 Disclosure of AI Use。
