# Lee–Kim (arXiv:2609.35631) 与近邻工作的对照（全文核对版）

核对日期：2026-10-27。每篇均读过算法、假设、主定理与复杂度推论；位置一栏给出所依据的定理编号。记号：$\sigma_k^2\asymp k^{-q}$ 中 $q$ 为方差指数；RMS 指 $(\mathbb{E}R^2)^{1/2}$；Jensen 只给 $\mathbb{E}R\le$ RMS，期望范数界不能换成 RMS 界。

## 1. 时间线（arXiv 版本日期）

| 日期 | 文献 |
|---|---|
| 2026-09-08 | Alacaoglu, `2609.08380` v1 |
| 2026-09-09 | Tran-Dinh–Nguyen-Trung, VAPEG `2508.16791` v2；VR-FRBS `2603.15576` v2 |
| 2026-09-14 | Kim–Alacaoglu `2609.15257` v1，只有 single-call 结果 |
| 2026-09-17 | Ji–Lan–Zhu `2609.04188` v2 |
| 2026-09-22 | Yang–Jiang–Chi–Cutkosky–Xiao `2609.28543` v1 |
| 2026-09-24 | Kim–Alacaoglu v2，新增 Section 3 STORM proximal Halpern |
| 2026-09-28 | Lee–Kim `2609.35631` v1；Yoon–Loizou dual-anchor `2609.36033` v1 |

Lee–Kim 引用了 RAIN、Yoon–Loizou `2608.12043` 和 Kim–Alacaoglu 的 single-call 方法；未引用 Kim–Alacaoglu v2 Section 3、Yang et al.、dual-anchor、Ji–Lan–Zhu、Alacaoglu `2609.08380`、VFOSA、VAPEG，也未提 Chen–Luo 的下界定理。

## 2. 对照表

| 方法 | 问题类 | 结构与 oracle | 结论 | 位置 |
|---|---|---|---|---|
| Lee–Kim VRAF | $0\in F+A$，$F$ monotone $L$-Lipschitz，$A$ maximal monotone | single-loop；每步 2 次 same-sample 查询；anytime；bounded variance 与 noise mean-square Lipschitz $L_\Delta$ | $\mathbb{E}R(z_N)^2\le 35(\bar{L}^2D^2+\sigma^2)/(N+2)$；$O(1/N)$ 确定性项对该格式是紧的 | Thm 4.1, App B.4 |
| Lee–Kim RRSEG | 同上 | single-loop；每步 2 次独立查询；单次运行依赖 $N$，doubling 后 anytime；只需 bounded variance | $\mathbb{E}R(\hat{z}_N)^2=O(L^2D^2/N^2+\sigma^2\log^3N/N)$ | Cor 6.2, App F.1 |
| Kim–Alacaoglu Alg. 2 | $G$ monotone $L$-Lipschitz + $\partial r$ | single-loop；每步 2 次 same-seed 查询；anytime；mean-square Lipschitz $\Lambda$（蕴含 Blum–Gladyshev） | $\mathbb{E}\,\mathrm{Res}(z_t)\le 27H\max\{\sigma,4D\}/\sqrt{t}$，期望范数，确定性项未加速 | Thm 3.2 |
| Kim–Alacaoglu Alg. 1 | 同上 | single-loop；每步 1 次 fresh 查询；anytime；Blum–Gladyshev | RMS gradient mapping $O(((L+B)D+\sigma)t^{-1/4})$ | Thm 2.1 |
| RAIN（Chen–Luo, JMLR 2024） | 无约束 convex-concave minimax | 三层：RAIN、Epoch-SEG、SEG；fresh 样本；随机输出 | $\mathbb{E}\lVert F\rVert\le\epsilon$ 需 $O(\frac{LD}{\epsilon}\log\log\frac{LD}{\epsilon}+\frac{\sigma^2}{\epsilon^2}\log^3\frac{LD}{\epsilon})$；下界 $\Omega(\sigma^2\epsilon^{-2}\log(L\epsilon^{-1})+LD\epsilon^{-1})$ | Thm 4.2, Thm 6.2 |
| Alacaoglu `2609.08380` | $F$ monotone + $\partial r$，含约束 | 三层：recursive regularization、restart、anchored SEG；每个内层步 2 个 fresh 样本，无 mini-batch；参数只依赖 $T,L_F,B$ | bounded variance：$\mathbb{E}\lVert G\rVert=O(L_FD\log T/T+G\log^{3/2}T/\sqrt{T})$；Blum–Gladyshev：$O((L_F+B)D\log^{3/2}T/\sqrt{T}+\log^{5/2}T\,(BD+G)/\sqrt{T})$ | Cor 4.6, Cor 2.2 |
| Ji–Lan–Zhu AR | 约束 monotone VI | 多 epoch，内层 subroutine（如 SOE）；mini-batch $m_s$ 随 epoch 增大 | RMS operator residual $\le\epsilon$ 需 $\widetilde{O}(LD_0/\epsilon+\sigma^2\epsilon^{-2}\log^3(LD_0/\epsilon))$ | Thm 2 |
| Yoon–Loizou dual-anchor（i） | nonexpansive $T$，样本 square-nonexpansive in expectation | single-loop S-Dual-OHM，reuse 上一步的 $\mathbb{T}_{k-1}(x_{k-1})$；batch $B_k\propto\sqrt{a_{N,k}}$ 递增；依赖 $N$ | RMS 不动点残差 $\le\epsilon$ 需 $O(D/\epsilon+\tau^2\epsilon^{-2}\log^2(D/\epsilon))$ | Thm 2.2, Cor 2.3 |
| Yoon–Loizou dual-anchor（ii） | monotone $F$；样本 a.s. monotone 且一致 $L$-Lipschitz | 内层循环近似 resolvent；same-sample | $\mathbb{E}\lVert F(y_N)\rVert^2\le\epsilon^2$ 需 $O((LD/\epsilon)\ell+(\sigma^2/\epsilon^2)\ell^2)$ | Cor 3.6 |
| Yang et al. iKM | nonexpansive $T$；加性噪声，可有偏 | single-loop；每步 1 次查询；依赖 $K$ | RMS $\le C[(1+1/a)D/K+(1+a)\sigma\log K/\sqrt{K}+\dots]$ | Thm 1 |
| VAPEG | $G$ Lipschitz，$\Phi=G+T$ co-hypomonotone | single-loop accelerated past-extragradient，reuse 上一步的 $\widetilde{G}y^{k-1}$；Cor 1 用 fresh mini-batch $b_k\propto k^{3+\nu}$ | 按迭代计 $\mathbb{E}\lVert\cdot\rVert^2=O(1/k^2)$；在 $\sum k^2\sigma_k^2<\infty$ 下 almost-sure $o(1/k^2)$ 与迭代点 a.s. 收敛；oracle complexity $\widetilde{O}(\sigma^2\epsilon^{-4})$ | Thm 1, Thm 2, Cor 1 |
| VFOSA | $F$ cocoercive in expectation + co-hypomonotone $T$ | single-loop accelerated FB；SVRG/SAGA/SARAH/HSGD，同一样本在两点求值 | 在 $\sum k^2\sigma_k^2<\infty$ 下 almost-sure $o(1/k^2)$ 与迭代点 a.s. 收敛（finite-sum 或 mega-batch $n_k=O(k^{3+\omega})$）；expectation 设定复杂度 $O(\epsilon^{-3})$ | Thm 14, Rem 15, Cor 22–24 |
| 本稿 reuse Fast KM | nonexpansive $T$ | 每步 1 次 fresh 查询，reuse 上一步响应；固定 $\alpha>2$，anytime | $T=0$ 反例：$\mathbb{E}\lVert x_{k+1}-Tx_{k+1}\rVert^2\ge\sigma^2/4$；mean-square $o(1/k)$ 需 $q>2$；almost-sure 门槛待证 | Prop 4.1, §5 |

## 3. 比较结论

1. **VRAF 与 Kim–Alacaoglu Alg. 2 是同一类方法。** 两者都是 anchoring-only 的 resolvent 步加 STORM，每步两次 same-sample 查询，确定性项都只有 $O(1/N)$。差别有三处：
   - 度量：Lee–Kim 给 $\mathbb{E}R^2$，Kim–Alacaoglu 给 $\mathbb{E}R$；
   - $A$ 的范围：Lee–Kim 允许一般 maximal monotone $A$，Kim–Alacaoglu 只处理 $\partial r$；
   - 方差依赖：Lee–Kim 为 $\sigma^2$，Kim–Alacaoglu 为 $H^2\max\{\sigma^2,16D^2\}$。

   Lee–Kim 的 "first log-free $O(1/\epsilon)$" 只在平方度量和最优 $\sigma^2$ 依赖下成立。
2. **下界的来源。** Foster et al. 给出凸极小化的构造；Chen–Luo Thm 6.2 在 fresh-sample oracle 下给出带 $\log$ 的下界；Lee–Kim Thm 5.1 推广到允许重复查询同一样本的 oracle 和平方度量。Lee–Kim 的难例 $(F_j(x),3u)$ 是可分凸函数的梯度，为 $\tfrac13$-cocoercive，所以 $T=I-\tfrac23F$ 给出 nonexpansive 实例，下界覆盖不动点类（本文推断，依据 App C.4）。
3. **log 次数前沿。** 平方度量下，随机项写成 $\sigma^2\log^pN/N$：
   - 不动点类：Yang et al. 每步一次查询 $p=2$；S-Dual-OHM 加递增 batch 也是 $p=2$；下界 $p\ge1$。
   - monotone 类：single-loop 加独立查询有 RRSEG 的 $p=3$；multi-loop 的 RAIN、AR 为 $p=3$；dual-anchor 为 $p=2$，但需要内层循环、same-sample 和逐样本 monotone Lipschitz。single-loop、只用独立查询而 $p<3$ 的方法未知（Lee–Kim §8）。
4. **single-loop 与 multi-loop。** Alacaoglu `2609.08380` §7 把"single-loop 达到同样复杂度"列为开放问题。在 bounded variance 下，RRSEG 给出 single-loop 的答案，且残差 $\mathrm{dist}(0,F+A)$ 强于 gradient mapping。在 Blum–Gladyshev 噪声下，带加速确定性项的 single-loop 近最优方法仍未知；Kim–Alacaoglu Alg. 2 是 single-loop，但需要 same-sample，确定性项也未加速。
5. **期望界与单轨道。** 除 VFOSA、VAPEG 外，表中结论都是预设预算下的期望界。Lee–Kim App F.2 证明 VRAF 的迭代点不依概率收敛。VFOSA、VAPEG 的 almost-sure 结论都要求 $\sum k^2\sigma_k^2<\infty$，即 $q>3$。
6. **oracle 模型。** VRAF、Kim–Alacaoglu Alg. 2、dual-anchor（ii）和 VFOSA 的 estimator 需要 same-sample；RRSEG、Yang、VAPEG Cor 1、AR、RAIN、Alacaoglu `2609.08380` 只用 fresh 样本。same-sample 方法还需要逐样本正则性：Yoon–Loizou `2608.06182` Prop 3.2 给出了反例，其中均值算子 Lipschitz、方差有界，但样本算子不 Lipschitz，S-SEG 不收敛。

## 4. Alacaoglu 主页中的相关工作（全文核对）

| 文献 | 内容 | 与目标的关系 |
|---|---|---|
| Kim–Alacaoglu `2609.15257` | 见表 | anytime single-loop last iterate |
| Alacaoglu `2609.08380` | 见表 | 约束问题的近最优 multi-loop 方法 |
| Alacaoglu–Kim `2602.05531`，ICML 2026 | weak MVI 加 $\partial r$，Blum–Gladyshev；三种方法（递增 batch、MLMC-FBF、STORM+FBF+Halpern）均为 $\mathbb{E}\,\mathrm{res}(z_{out})\le\epsilon$、$\widetilde{O}(\epsilon^{-4})$，随机输出 | 非加速，噪声假设更弱 |
| Alacaoglu–Malitsky–Wright `2504.09951` | Blum–Gladyshev 的来历；Halpern 型 anytime 方法；anchored SEG + STORM（Thm 4.6）随机输出 $O(\epsilon^{-4})$ | 噪声条件 |
| Alacaoglu–Kim–Wright `2402.05071`，ICML 2024 | 随机 inexact Halpern（内层 FBF）last iterate，$\widetilde{O}(\epsilon^{-4})$（Cor 4.1）；随机 inexact KM 加 MLMC，随机输出 $\widetilde{O}(\epsilon^{-4})$（Cor 4.5） | 随机 KM 型方法，非加速 |
| Cai–Alacaoglu–Diakonikolas `2310.02987`，ICLR 2024 | finite-sum VR Halpern，$\widetilde{O}(n+\sqrt{n}L/\epsilon)$，last iterate | finite-sum |
| Alacaoglu–Malitsky `2102.08352`，COLT 2022 | finite-sum VR extragradient，平均点 gap，迭代点 a.s. 收敛 | finite-sum |
| Vaidyan–Friedlander–Alacaoglu `2602.05489`，ICML 2026 | 凸复合极小化中 prox-SGD 的 last-iterate 函数值 $O(\ln T/\sqrt{T})$ | 问题类不同，不纳入 |

## 5. B 的切入点

在单调包含上，fast 方法的 almost-sure $o(1/k)$ 与迭代点收敛已有充分条件：VAPEG（Lipschitz $G$，fresh mini-batch，reuse 过去值）和 VFOSA（cocoercive $F$，VR）。二者都要求 $\sum k^2\sigma_k^2<\infty$。仍开放的是门槛本身：
- 本稿 mean-square 必要条件为 $q>2$，已知 almost-sure 分析需要 $q>3$；
- $2<q\le3$ 时 almost-sure 结论是否成立，是否依赖噪声尾部，都未知；
- 内部笔记 `research/memory/readings/261014-stochastic-fast-km-proof.md` 的 P3/P4 在一维 Gaussian、$T=0$ 模型中给出：reuse 版本门槛为方差指数 $>2$，re-query 版本为 $>3$。该笔记的 $q$ 是标准差指数，换算时乘以 2。

研究对象建议从 Fast KM 推广到 Fast OGDA、VAPEG 型的 past-extragradient 加速方法。

## 6. 给 Boţ 的英文段落

Lee and Kim (arXiv:2609.35631) study monotone Lipschitz inclusions $0\in F(z)+A(z)$ with a stochastic oracle for $F$ and exact resolvents of $A$, and measure accuracy by the expected squared residual $\mathbb{E}[\mathrm{dist}(0,F(z)+A(z))^2]$. The paper belongs to a group of closely related preprints that appeared in September 2026; the comparison below refers to the stated theorems.

1. VRAF (Theorem 4.1) is a single-loop anchored forward-backward method with diminishing stepsize and a STORM estimator that queries the same sample twice per iteration. It is anytime and gives $\mathbb{E}[R(z_N)^2]\le 35(\bar L^2D^2+\sigma^2)/(N+2)$; the deterministic term $O(1/N)$ is tight for this scheme (Appendix B.4). The STORM proximal Halpern method of Kim and Alacaoglu (arXiv:2609.15257v2, Algorithm 2 and Theorem 3.2, posted four days earlier) has the same structure and gives $\mathbb{E}[\mathrm{Res}(z_t)]=O(t^{-1/2})$ for $A=\partial r$, a bound on the expected residual rather than on its second moment. Lee and Kim cite only the single-call method of that paper.
2. Theorem 5.1 shows that the oracle complexity $O(LD/\sqrt{\epsilon}+\sigma^2/\epsilon)$ cannot be attained, even when sampled operators can be queried repeatedly. For oracles that draw a fresh sample at every query, a lower bound with the same logarithmic factor is already given by Chen and Luo (JMLR 2024, Theorem 6.2). The hard instance of Lee and Kim (Appendix C.4) is the gradient of a separable convex function, so the bound also applies to nonexpansive fixed-point problems with $T=I-\frac{2}{3}F$ (our observation). On the upper-bound side, RRSEG (Corollary 6.2) is a single-loop method with two independent queries per iteration and gives $O(L^2D^2/N^2+\sigma^2\log^3N/N)$. This matches the logarithmic power of the multi-loop methods RAIN (Chen and Luo, Theorem 4.2) and accumulative regularization (Ji, Lan and Zhu, arXiv:2609.04188, Theorem 2), and under bounded variance it answers the single-loop question left open by Alacaoglu (arXiv:2609.08380, Section 7). A quadratic logarithmic factor is attained for nonexpansive operators by the inertial KM method of Yang et al. (arXiv:2609.28543, Theorem 1) with one query per iteration, and for monotone operators by the dual-anchor method of Yoon and Loizou (arXiv:2609.36033, Corollary 3.6), which uses inner loops, same-sample access and monotone, uniformly Lipschitz sample operators. Whether a single-loop method with independent queries attains a logarithmic power below three for monotone Lipschitz inclusions remains open.
3. These are expected bounds for a prescribed budget, and Lee and Kim show that the VRAF iterates need not converge in probability (Appendix F.2). Almost-sure $o(1/k)$ rates and almost-sure convergence of the iterates for accelerated methods are available in VFOSA (Tran-Dinh, JMLR 2025, Theorem 14) for cocoercive $F$ with variance-reduced estimators, and in the accelerated past-extragradient method VAPEG (Tran-Dinh and Nguyen-Trung, arXiv:2508.16791v2, Theorem 2 and Corollary 1) for Lipschitz $F$ with increasing mini-batches. Both require the estimator variances to satisfy $\sum_k k^2\sigma_k^2<\infty$, that is, $q>3$ for $\sigma_k^2\asymp k^{-q}$. In expectation, the S-Dual-OHM bound of Yoon and Loizou (arXiv:2609.36033, Theorem 2.2) retains a non-vanishing error term under constant variance, which parallels our counterexample for Fast KM with reused responses. For Fast KM the mean-square rate requires $q>2$, while the known almost-sure analyses need $q>3$. Determining the threshold in between, and extending this question to fast methods for monotone inclusions such as Fast OGDA and accelerated past-extragradient schemes, seems a natural next step.
