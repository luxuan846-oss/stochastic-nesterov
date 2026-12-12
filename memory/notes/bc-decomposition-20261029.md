# Bravo–Cominetti 的对比结构拆解（2026-10-29）

来源：Bravo–Cominetti, *Stochastic fixed-point iterations for nonexpansive maps: Convergence and error bounds*, SIAM J. Control Optim. 62(1), 2024。本地全文 `research/Meeting-Materias/roadmap_20261014/sources/bravo_cominetti.txt`。下文记号沿用原文：步长 $\alpha_n$，噪声 $U_n$，$\theta_n^2=\mathbb{E}\lVert U_n\rVert^2$，$\tau_n=\sum_{k\le n}\alpha_k(1-\alpha_k)$，$\sigma(y)=\min\{1,1/\sqrt{\pi y}\}$。

## 1. 骨架：一个确定性不等式加一个约化

1. **Theorem 2.1（inexact KM，取自 [8]）**：对 $z_n=(1-\alpha_n)z_{n-1}+\alpha_n(Tz_{n-1}+e_n)$，

$$
\lVert z_n-Tz_n\rVert\le\kappa\,\sigma(\tau_n)+\sum_{k=1}^{n}2\alpha_k\lVert e_k\rVert\,\sigma(\tau_n-\tau_k)+2\lVert e_{n+1}\rVert .
$$

   第一项是 deterministic term，后两项是扰动的卷积。

2. **§2.1 约化**：$\bar U_n=(1-\alpha_n)\bar U_{n-1}+\alpha_nU_n$，$z_n=x_n-\bar U_n$ 满足 inexact KM，且 $\lVert e_n\rVert\le\lVert\bar U_{n-1}\rVert$。原始噪声 $U_n$ 换成平均后的 $\bar U_n$。Remark 2.3 称之为 SKM 自带的 variance reduction。

3. **Lemma 2.4**：$\mathbb{E}\lVert\bar U_n\rVert\le\mu\nu_n$，$\nu_n^2=\sum_k(\pi_k^n)^2\theta_k^2$，$\pi_k^n=\alpha_k\prod_{i=k+1}^n(1-\alpha_i)$。

全文所有结果都是"Theorem 2.1 + 约化 + 对 $\nu_n$ 的估计"。

## 2. 假设 × 结论 对照表

| 噪声假设 | 步长 | 结论 | 度量 | deterministic term | stochastic term | 出处 |
|---|---|---|---|---|---|---|
| 无噪声 | $\tau_n\to\infty$ | $\lVert x_n-Tx_n\rVert^2\le R^2/\tau_{n+1}$ | last iterate | $R/\sqrt{\tau_n}$ | — | Rem 5.3（Euclidean） |
| (H1)+(H2)：martingale difference，$\sum\alpha_k\nu_{k-1}\lt\infty$，$\sum\alpha_k^2\theta_k^2\lt\infty$ | 递减 | $x_n\to x^\ast$ a.s. | iterate | — | — | Thm 2.5；有界方差时 $a\in(2/3,1]$（Ex 2.7） |
| (H3)：$\sum\alpha_k\mathbb{E}(\lVert U_k\rVert\mid\mathcal{F}_{k-1})\lt\infty$ a.s.，不要求 martingale | **允许常数** | $x_n\to x^\ast$ a.s. | iterate | — | — | Thm 2.8；Cor 2.9 为 (H1)(H2) 与 (H3) 的混合 |
| (H1)+(H4) | 一般 | $\mathbb{E}\lVert x_n-Tx_n\rVert\le\bar\kappa\sigma(\tau_n)+2\mu\sum_k\alpha_k\sigma(\tau_n-\tau_k)\nu_{k-1}+4\mu\nu_n$ | last iterate，期望 | $\bar\kappa/\sqrt{\pi\tau_n}$ | 卷积项 + $\nu_n$ | Thm 2.10；积分形式 Thm 2.11；高概率 Cor 2.12 |
| (BVAR)：$\theta_n\le\theta$ | 常数 $\alpha$，固定 horizon $n_0$ | $O(n_0^{-1/6})$ | last iterate，期望 | $\bar\kappa/\sqrt{\pi\alpha\beta n}$ | $\theta\sqrt{\alpha}(\sqrt{\alpha n}+\cdots)$ | Thm 4.1 |
| (BVAR) | $\alpha_n=(n+1)^{-a}$ | $a\lt 2/3$：$n^{-(a-1/2)}$；$a=2/3$：$\ln n/n^{1/6}$；$2/3\lt a\lt 1$：$n^{-(1-a)/2}$；$a=1$：$1/\sqrt{\ln n}$ | last iterate，期望 | $n^{-(1-a)/2}$ | $\theta n^{-(a-1/2)}$ | Thm 4.4 |
| (BVAR)，mini-batch | 固定 horizon | 总 oracle 数固定时最优 batch 为 1 | — | — | — | Rem 4.3 |
| (H1)，Euclidean | 一般 | $\sum\alpha_k(1-\alpha_k)\mathbb{E}\lVert Tx_{k-1}-x_{k-1}\rVert^2\le R^2+\mu^2\sum\alpha_k^2\theta_k^2$ | random iterate | $R^2/\tau_n$ | $\sum\alpha_k^2\theta_k^2/\tau_n$ | Prop 5.1；(BVAR) 下 $n^{-1/4}$（Cor 5.4–5.5） |

## 3. BC 中的两种噪声机制

1. **步长平均**：(H1)(H2)(BVAR)。$\alpha_n\to0$ 使 $\bar U_n$ 变小，噪声本身不衰减。代价是 deterministic term 从 $1/\sqrt{n}$ 退化为 $1/\sqrt{\tau_n}=n^{-(1-a)/2}$。两项在 $a=2/3$ 平衡。
2. **噪声衰减**：(H3)。允许常数步长，deterministic term 保持 $1/\sqrt{n}$；Theorem 2.8 只给收敛，不给速率。速率由 Theorem 2.1 的卷积项给出，待推导。

## 4. 对 momentum 研究的含义

1. **Fast KM 的固定 $s$ 只对应机制 2。** Boţ–Nguyen 的参数 $\alpha,s$ 都固定，没有递减步长。(BVAR) 下，固定 $s$ 的 reuse 实现均方残差有下界 $s^2\sigma^2/4$（本稿 Prop 4.1 推广到一般 $s$）。
2. **机制 1 在 Fast KM 中需要 $s_k\to0$**，这已超出 Boţ–Nguyen 的算法。Yang et al. 的 iKM 用依赖 horizon 的参数，对应 BC Thm 4.1 那一行。
3. **公平对比的格子**：

| 噪声设定 | KM / SKM（BC） | Fast KM / SFKM | 状态 |
|---|---|---|---|
| N0 无噪声 | $R/\sqrt{\tau_n}$ | $o(1/k)$ [BN Thm 3.5] | 已知 |
| N1 = (BVAR)，递减步长 | Thm 4.4 | $s_k\to0$ 版本 | 待推导 |
| N1 = (BVAR)，固定 horizon | Thm 4.1 | Yang et al. Thm 1（iKM） | iKM 与 Fast KM 的随机对应待验证 |
| N2 = (H3) 型，常数步长 | Thm 2.1 + 2.8 | 固定 $s$，$\sigma_k^2\asymp k^{-q}$ | 两侧速率都待推导 |
| N3 = Lee–Kim Ass 2.3+2.4 | BC 未涉及 | Fast OGDA+STORM（新稿，$q\gt1$） | 适用于 Fast KM 待验证 |

4. **N2 列是 momentum 的直接对比**：两侧步长都不衰减，deterministic term 分别为 $1/\sqrt{k}$ 与 $o(1/k)$，比较的是保住各自速率所需的 $q$。
