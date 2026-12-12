# 第 2 步查验：SKM 中 $b=1$ 与 $b\gt1$ 的差别（2026-12-10）

核对对象：五步计划第 2 步的论点「SKM 中 $b=1$ 与 $b\gt1$ 的差别 = 期望速率 ↔ a.s. 速率」。

来源文件：

- TCS（Tamizholi–Chandak–Singh, arXiv:2611.13846v1）：`memory/readings/sources/novelty-20261201/2611.13846.txt`
- Cortild（Cortild–Cartis–Peypouquet, arXiv:2604.22581v3）：`memory/readings/sources/cortild.txt`
- 工作稿：计划写的 `paper/archive/main_20260926.tex` 不含 SKM 小节；`cor:skm-rate`、`cor:skm-as` 实际在 `paper/draft/main_20261209.tex` 的 `\subsection{Stochastic KM}`（`subsec:skm-core`，第 451–537 行）。下文行号都指这个文件。

## 结论

1. **$b=1$ 下的期望 last-iterate 速率成立，原文有明确定理**：TCS Theorem 2（条件 C，$b=1/2$）给出 $\mathbb{E}\lVert f(x_k)-x_k\rVert^2\le \mathfrak{c}_2\log^2(k+2)/(k+1)^{1/2}$。
2. **稿中 `cor:skm-rate` 的 $K^{-1/3}$ 是三者中最弱的**。它在 (BV) 下重现 Cortild Theorem 2.11 / Corollary 2.12 在 $a=2/3$ 时的速率；TCS Theorem 2 在同一步长 $b=2/3$ 下去掉了 $\log$，在 $b=1/2$ 下给出更快的 $\log^2 k/\sqrt{k}$。
3. **「a.s. last-iterate 速率需要 $b_k$ 增长」在两篇原文中均未陈述，属于我们的推断**。两篇原文在 $b=1$ 下都没有给出 a.s. last-iterate 速率：Cortild 只给 a.s. $r_k\to0$（无速率）和 running-min 的 a.s. 速率；TCS 完全没有 a.s. 结果。「没有给出」与「需要 batch 增长」是两回事，必要性没有任何证明。

## 1. TCS 条件 (C) 下的期望速率

| 项目 | 原文内容 | 位置 |
|---|---|---|
| 迭代 | $x_{k+1}=x_k+\beta_k(f(x_k)-x_k+M_{k+1})$，$x_k\in\mathbb{R}^d$，每步一个噪声 $M_{k+1}$，无 batch | §2 式 (1)，第 128–134 行 |
| Assumption 1 | $f$ nonexpansive（Euclidean），$\mathcal{X}^\star\ne\emptyset$ | 第 136–138 行 |
| Assumption 2 (C) | $M_{k+1}$ 是 martingale difference，$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2$ | 第 147–159 行 |
| Assumption 3 | $\beta_k=\beta/(k+K_0)^b$，$b\in(0,1)$，$0\lt\beta\le1/2$，$K_0\ge1$ | 第 173–180 行 |
| Theorem 2 | 对所有 $k\ge0$：$0\lt b\le1/2$ 时界为 $\mathfrak{c}_2\log^2(k+2)/(k+1)^b$；$1/2\lt b\lt1$ 时界为 $\mathfrak{c}_3/(k+1)^{1-b}$；optimal up to a log factor | 第 201–223 行 |
| 最优步长 | 「the bound $\widetilde{O}(1/\sqrt{k})$ is achieved by choosing $b=1/2$」 | Theorem 2 后段，第 226–230 行 |
| 下界 | Proposition 2：$b\le1/2$ 时存在依赖 $k$ 的实例使界 $\ge\mathfrak{c}_6\sigma^2\log(k+1)/(k+1)^b$ | §4.2，第 720–727 行 |

说明：

- 速率针对 $\mathbb{E}[r_k^2]$（均方残差），对应 $\sqrt{\mathbb{E}[r_k^2]}=O(k^{-1/4}\log k)$，与稿中 Table 第 422 行一致。
- 常数 $\mathfrak{c}_2,\mathfrak{c}_3$ 在定理中未显式给出，证明在 Appendix A「Proof of Theorem 2」（第 1588–1771 行），本次未逐行核对常数。
- 步长不依赖 horizon，界对所有 $k$ 成立，属 anytime 结果。
- 设定为有限维 $\mathbb{R}^d$；稿中 (SKM) 在 Hilbert 空间 $\mathcal{H}$ 中。

## 2. `cor:skm-rate` 与 TCS、Cortild 的关系

稿中结果（第 505–521 行）：$b_k\equiv1$，$\lambda_k=\lambda_0(k+1)^{-2/3}$，$\lambda_0\le1/2$，在 (BV)（第 381 行，$\mathbb{E}_\xi\lVert M(x;\xi)\rVert^2\le\sigma^2$ 对所有 $x$）下，对每个 $K\ge1$：

$$
\mathbb{E}[r_K^2]\le\frac{4D^2+16\lambda_0^2\sigma^2+64\lambda_0^3\sigma^2(1+\log K)}{\lambda_0K^{1/3}}.
$$

证明中的常数（$\sum w_k\ge\frac{\lambda_0}{2}K^{1/3}$、尾和 $\le4\lambda_0^2(k+1)^{-1/3}$、合并后的分子）已逐步核对，正确。

| 结果 | 噪声 / 算子条件 | 空间 | 步长 | last-iterate 界（$\mathbb{E}[r_K^2]$ 量级） | 位置 |
|---|---|---|---|---|---|
| 稿 `cor:skm-rate` | (BV)，$T$ nonexpansive | Hilbert | $\lambda_0(k+1)^{-2/3}$ | $K^{-1/3}\log K$，常数显式 | 第 505–521 行 |
| Cortild Thm 2.11 + Cor 2.12.1（$a=2/3$） | $T_\xi$ samplewise nonexpansive，$\mathbb{E}\lVert(T-T_\xi)p\rVert^2\le\sigma_*^2$（只在一个不动点） | Hilbert | $\lambda_0(k+1)^{-2/3}$ | $\mathbb{E}[r_K]\le O(\ln(K)^{1/2}K^{-1/6})$，即 $K^{-1/3}\log K$ | Thm 2.11 第 489–501 行；Cor 2.12 第 589–619 行 |
| TCS Thm 2（$b=2/3$） | 条件 C（等价于 (BV)，$b=1$） | $\mathbb{R}^d$ | $\beta(k+K_0)^{-2/3}$ | $K^{-1/3}$，无 log | 第 201–223 行 |
| TCS Thm 2（$b=1/2$） | 条件 C | $\mathbb{R}^d$ | $\beta(k+K_0)^{-1/2}$ | $K^{-1/2}\log^2K$ | 同上 |

强弱关系：

1. **速率**：稿 = Cortild（$a=2/3$ 档）$\lt$ TCS。Cortild 的 last-iterate 指数在 $a=2/3$ 处取最大值 $1/6$（Cor 2.12.1 四档：$a\lt2/3$ 时 $(2a-1)/2$，$a\gt2/3$ 时 $(1-a)/2$），所以 $K^{-1/3}$（平方后）是 Cortild 框架的最佳 last-iterate 速率；TCS 在 $b=1/2$ 下更快。TCS 原文自述：「our bounds improve on those of [14] for some stepsizes and match them for others」（第 108–109 行，[14] 即 Cortild）。
2. **噪声条件**：Cortild 最弱（只在一个不动点有界方差，代价是 samplewise nonexpansive；稿中 Table 脚注 b 记录了我们核过证明只用 (MSS)）。稿与 TCS 同为 (BV)/C。
3. **空间**：稿与 Cortild 在 Hilbert 空间，TCS 在 $\mathbb{R}^d$。TCS 的证明是否直接推广到 Hilbert 空间：**待验证**（原文未讨论）。
4. **证明路线**：三者相同，都是 ergodic 界 + 从 $x_k$ 重启的 noiseless KM ghost 轨道（Cortild Thm 2.11 证明第 513–555 行；TCS §3「Last-Iterate Bound」第 442–495 行）。稿中 `lem:ghost` 对应 Cortild Thm 2.11 证明的前半段。TCS 的改进来自对 $\bar r_{\ell,k}$ 的分段处理（第 495 行起），本次未细读。

讲解时的定位：`cor:skm-rate` 只作「统一引理能给出什么」的示范，期望速率的代表结果用 TCS Theorem 2。

## 3. $b=1$ 下的 a.s. 结论：原文说了什么

| 文献 | $b=1$ 下的 a.s. 结论 | a.s. last-iterate 速率 | 位置 |
|---|---|---|---|
| Cortild | Thm 2.13：在 Parameter Assumption 2.6（$(\lambda_k)\in\ell^2\setminus\ell^1$）下，a.s. $r_k\to0$，$x_k$ 弱收敛到 $\mathrm{Fix}(T)$ | **无**。Table 1 中 Thm 2.11（last-iterate）一行「A.S. Rate?」列为 No | Thm 2.13 第 671–676 行；Table 1 第 149–157 行 |
| Cortild | Thm 2.10 / Cor 2.12：running min $\min_{k\le K-1}r_k\le o(1/\sqrt{\sum_{k\lt K}\lambda_k(1-\lambda_k)})$ a.s. | 只对 running min，不对 last iterate | 第 446–452 行；第 598–605 行 |
| TCS | 无任何 a.s. 定理。只在文献综述中称 [4]（Bravo–Cominetti）和 [14]（Cortild）建立了 a.s. 收敛；Prop 3 后写 iterates「may still converge almost surely」 | **无** | 第 88–90、104–106、792–794 行 |

两篇原文的 batch 设定：Cortild 的 Algorithm SKM 每步抽一个 $\xi_k$（第 67–72 行）；TCS 每步一个 $M_{k+1}$。两文都没有讨论增长 batch 能否换来 a.s. 速率；TCS 只在相关工作中提到 increasing batch sizes [19]（Iiduka，第 95 行），Cortild 只在 Table 1 中列出 [9]、[29] 使用 increasing batch（第 153–154 行），均未给出 a.s. 速率。

结论：**「a.s. last-iterate 速率需要 $b_k$ 增长」原文未陈述，为我们的推断**。现有依据只有两点：

1. 两篇原文在 $b=1$ 下都没有给出 a.s. last-iterate 速率（事实，见上表）。
2. 稿中 `cor:skm-as`（第 523–537 行）给出充分条件：$\lambda_k\equiv\lambda$、$\sum_k(k+1)^2/b_k\lt\infty$（如 $q\gt3$）时 $r_k=o(k^{-1/2})$ a.s.。这是充分条件，没有必要性结论。

## 待验证项

1. **Cortild 引用的 [13]**（Combettes–Madariaga, *Almost Supermartingale Extensions of Olivier's Theorem*, arXiv, 2026-07）：Cortild 第 167–168 行称该文「discusses last-iterate residual rates with guarantees in an almost-sure setting, albeit under a different variance assumption」。该文若在单样本下给出 a.s. last-iterate 速率，第 2 步的论点「a.s. 需要 $b_k$ 增长」就不成立。本地只有 Combettes 主页条目（`readings/sources/homepage_combettes.txt` 第 106 行），无全文。讲解前必须读这篇的全文。
2. **$b=1$ 下 a.s. last-iterate 速率是否可得**：`cor:skm-as` 的证明路线（$u_k=(k+1)r_k^2$ + Robbins–Siegmund）在 $b=1$、递减 $\lambda_k$ 下，噪声项按这一路线无法求和；这只说明该证明路线不适用，没有证明 a.s. 速率不存在。Cortild 在 $b=1$ 下已有 running min 的 a.s. 速率，说明 $b=1$ 并不排除 a.s. 速率型结论。
3. TCS Theorem 2 能否推广到 Hilbert 空间，原文未讨论。
4. TCS Theorem 2 的常数 $\mathfrak{c}_2,\mathfrak{c}_3$ 未逐行核对。
5. 五步计划中的工作稿路径 `paper/archive/main_20260926.tex` 失效，应改为 `paper/draft/main_20261209.tex`。

## 第 2 步讲法（2026-12-10 老大定）

稿件结构（老大 2026-12-10 定）：§2 Stochastic KM 分两小节，§2.1 期望 last-iterate（`lem:drift`、`lem:ghost`、`cor:skm-rate`），§2.2 almost-sure（`cor:skm-as`），§2.2 只回答「a.s. 速率为何要 $b_k$ 增长」。第 2 步只讲清这两小节的证明；「a.s. 速率需要 $b_k$ 增长」作为**我们从 §2.2 证明路线得出的推断**来讲，不依赖原文，Combettes–Madariaga 不再读（待验证项 1 搁置）。

推断的依据是 `cor:skm-as` 证明中的加权递归。由 `eq:km-res-mono` 得 $r_{k+1}\le r_k+2\lambda_k\lVert M_{k+1}\rVert$，按 $(k+1)^c$ 加权（$c\gt0$ 为目标速率指数）、取 $\eta\asymp 1/(k+1)$ 后，噪声项的量级为

$$
(k+1)^{c+1}\,\lambda_k^2\,\frac{\sigma^2}{b_k}.
$$

- **期望层面**（`cor:skm-rate`）：噪声只以 $\sum_k\lambda_k^2\sigma^2/b_k$ 进入，没有 $(k+1)^{c+1}$ 放大，$\lambda_k$ 衰减就足以压住噪声，$b_k\equiv1$ 可行。
- **a.s. 层面**（`cor:skm-as`）：Robbins–Siegmund 要求上式可求和。$b_k\equiv1$ 时需 $\lambda_k\lesssim(k+1)^{-1-c/2}$；而证明最后一步要由 $\sum_k\lambda_k r_k^2\lt\infty$ 推出 $\sum_k(k+1)^{c-1}r_k^2\lt\infty$，需 $\lambda_k\gtrsim(k+1)^{c-1}$。两者同时满足当且仅当 $c\le0$，因此这条路线在 $b=1$ 下给不出任何多项式 a.s. 速率；$\lambda_k$ 取常数、$c=1$ 时可求和条件即 $\sum_k(k+1)^2/b_k\lt\infty$。

讲法：「期望速率靠 $\lambda_k$ 衰减压噪声，$b=1$ 即可；a.s. 速率在我们的证明路线里要求噪声乘上 $(k+1)^{c+1}$ 后仍可求和，只能靠 $b_k$ 增长。这是证明路线给出的要求，必要性未证。」
