# Lee–Kim（arXiv:2609.35631）在已有研究中的位置

2026-10-28 修订。本文件根据对话中的 A 部分重建，并纳入 10/28 的修订：比较结论第 1、2 条，Kim–Alacaoglu 一行，新增的 E-Halpern 一行，以及新增的"下界的精确表述"一节。标注"本轮核对"的内容已对照原文；其余内容沿用 10/27 版，本轮没有重新核对。

## 要点

**Lee–Kim 是 2026 年 9 月一批相关工作中的一篇。这批工作的竞争点是两件事：随机项里 log 的次数，以及能否用 single-loop 实现。Lee–Kim 的三项贡献（VRAF、下界、RRSEG）都有前作或同期工作对应。** 其中 VRAF 与 Kim–Alacaoglu Alg. 2 结论同阶，只差绝对常数。

## 时间线

- 9/08 Alacaoglu `2609.08380`
- 9/14 Kim–Alacaoglu v1
- 9/17 Ji–Lan–Zhu v2
- 9/22 Yang et al.
- 9/24 Kim–Alacaoglu v2（新增 STORM 一节）
- 9/28 Lee–Kim、Yoon–Loizou dual-anchor

**Lee–Kim 的引用情况**（本轮核对参考文献表）：

- 引用了 Kim–Alacaoglu `2609.15257`，但只讨论其中的 single-call 方法。
- 引用了 Yoon–Loizou `2608.12043`（S-Dual-OHM，\(O(\sigma^2\epsilon^{-3/2})\)）。
- 没有引用 Alacaoglu `2609.08380`、Ji–Lan–Zhu、Yang et al. 和 Yoon–Loizou `2609.36033`。
- 下界部分引用 Foster et al. 2019，没有提到 Chen–Luo Thm 6.2。

## 对比表

记号：\(R\) 为残差；RMS 指 \((\mathbb{E}R^2)^{1/2}\)；\(\mathbb{E}\lVert\cdot\rVert\) 指期望范数。

| 方法 | 问题类与 oracle | 结构 | 结论 |
|---|---|---|---|
| Lee–Kim VRAF | monotone \(F\) 加 maximal monotone \(A\)；same-sample；噪声 mean-square Lipschitz；方差一致有界 | single-loop，每步 2 次查询，anytime；\(\alpha_k=\Theta(1/(\bar L\sqrt k))\)，\(\beta_k=3/(k+3)\) | \(\mathbb{E}R^2\le 35(\bar{L}^2D^2+\sigma^2)/(N+2)\)（Thm 4.1）；\(O(1/N)\) 对该格式已经是紧的（App B.4） |
| Lee–Kim RRSEG | 同上；只需 bounded variance | single-loop，每步 2 次独立查询；依赖 \(N\)，加 doubling 后 anytime | \(O(L^2D^2/N^2+\sigma^2\log^3N/N)\)（Cor 6.2） |
| Kim–Alacaoglu Alg. 2（本轮核对） | monotone \(G\) 加 \(\partial r\)；same-seed；mean-square Lipschitz \(\Lambda\)；允许方差随 \(\lVert z-z_0\rVert\) 增长（常数 \(B\)） | single-loop，每步 2 次查询，anytime；\(\eta_t=1/(H\sqrt{t+1})\)，\(\beta_t=\alpha_t=1/(t+1)\) | \(\mathbb{E}\,\mathrm{Res}(z_t)\le 27H\max\{\sigma,4D\}/\sqrt{t}\)（Thm 3.2）；缩放并用 Minkowski 后与 VRAF 同阶（比较结论 1，我们的推断） |
| E-Halpern（Cai–Song–Guzmán–Diakonikolas, NeurIPS 2022） | 约束 monotone；same-sample；mean-square Lipschitz | Halpern 加方差缩减，每步查询数递增 | \(\mathbb{E}R^2\le\epsilon\) 需 \(O((\bar L^3D^3+\sigma^2\bar LD)/\epsilon^{3/2})\)（据 Lee–Kim Table 1） |
| RAIN（Chen–Luo, JMLR 2024） | 无约束 convex-concave；fresh 样本 | 三层循环，随机输出 | \(\mathbb{E}\lVert F\rVert\le\epsilon\) 需 \(\widetilde{O}(LD/\epsilon+\sigma^2\epsilon^{-2}\log^3)\)（Thm 4.2）；下界 \(\Omega(\sigma^2\epsilon^{-2}\log(L/\epsilon)+LD/\epsilon)\)（Thm 6.2） |
| Ji–Lan–Zhu AR | 约束 monotone VI；fresh 样本 | 多 epoch，batch 递增 | RMS 达到 \(\epsilon\) 需 \(\widetilde{O}(LD_0/\epsilon+\sigma^2\epsilon^{-2}\log^3)\)（Thm 2） |
| Alacaoglu `2609.08380` | monotone \(F\) 加 \(\partial r\)；fresh 样本 | 三层循环，无 mini-batch | bounded variance 下 \(\mathbb{E}\lVert G\rVert=O(L_FD\log T/T+G\log^{3/2}T/\sqrt{T})\)（Cor 4.6）；Blum–Gladyshev 噪声下确定性项未加速（Cor 2.2） |
| Yoon–Loizou dual-anchor | (i) nonexpansive \(T\)；(ii) monotone \(F\)，每个样本 monotone 且一致 Lipschitz，same-sample | (i) single-loop S-Dual-OHM，reuse 上一步响应，batch 递增；(ii) 内层循环 | (i) RMS 达到 \(\epsilon\) 需 \(O(D/\epsilon+\tau^2\epsilon^{-2}\log^2)\)（Cor 2.3）；(ii) RMS 达到 \(\epsilon\) 需 \(O((LD/\epsilon)\ell+(\sigma^2/\epsilon^2)\ell^2)\)（Cor 3.6） |
| Yang et al. iKM | nonexpansive \(T\)；加性噪声 | single-loop，每步 1 次查询，依赖 \(K\) | RMS \(O(D/K+\sigma\log K/\sqrt{K})\)（Thm 1） |
| VAPEG（Tran-Dinh–Nguyen-Trung） | Lipschitz \(G\)，co-hypomonotone \(\Phi\)；fresh mini-batch | single-loop accelerated past-extragradient，reuse 上一步估计 | 若 \(\sum k^2\sigma_k^2<\infty\)：残差平方 almost-sure \(o(1/k^2)\)，迭代点 a.s. 收敛（Thm 2、Cor 1） |
| VFOSA（Tran-Dinh, JMLR 2025） | \(F\) cocoercive in expectation；VR estimator 需 same-sample | single-loop accelerated FB | 同一条件下得到相同的 almost-sure 结论（Thm 14） |
| 本稿 reuse Fast KM | nonexpansive \(T\)；fresh 样本 | 每步 1 次查询，reuse，固定 \(\alpha>2\) | \(T=0\) 反例：\(\mathbb{E}\lVert\cdot\rVert^2\ge\sigma^2/4\)（Prop 4.1）；mean-square \(o(1/k)\) 需 \(q>2\) |

## 比较结论

### 1. VRAF 与 Kim–Alacaoglu Alg. 2 是同一个方法，结论同阶（本轮核对）

- **算法。** 两者都是 anchored resolvent 步加 STORM，每步对同一样本查询两次，参数阶数也相同：
  - VRAF：步长 \(\alpha_k=\Theta(1/(\bar L\sqrt k))\)，\(\beta_k=3/(k+3)\)，STORM 权重 \(\Theta(1/k)\)。
  - KA：步长 \(\eta_t=1/(H\sqrt{t+1})\)，\(\beta_t=\alpha_t=1/(t+1)\)。
  - KA v2 比 Lee–Kim 早四天公开。
- **度量。** KA 的证明先给出逐点不等式，再取期望：
\[
\mathrm{Res}(z_t)\le(L+\eta_{t-1}^{-1})\|z_t-z_{t-1}\|+\tfrac{\beta_{t-1}}{\eta_{t-1}}\|z_{t-1}-z_0\|+\|v_{t-1}-G(z_{t-1})\|.
\]
  用 Minkowski 不等式，同一个界对 \((\mathbb{E}\,\mathrm{Res}^2)^{1/2}\) 成立。所以界 \(\mathbb{E}R\) 还是界 \(\mathbb{E}R^2\)，在这里没有实质区别。
- **\(\sigma\) 前的 \(H\)。** KA 的界 \(27H\max\{\sigma,4D\}/\sqrt t\) 不满足缩放不变，其中 \(H=\max\{2L,4\sqrt{1024\Lambda^2+4+16B^2}\}\)。缩放论证如下：
  1. 令 \(z=cw\)，\(G'(w)=cG(cw)\)，\(r'(w)=r(cw)\)，取 \(c^2=1/K\)，\(K=\max\{\Lambda,B\}\)。由 Jensen 有 \(L\le\Lambda\)，所以缩放后 \(L',\Lambda',B'\le1\)。
  2. 其余量变为 \(\sigma'=c\sigma\)、\(D'=D/c\)、\(\mathrm{Res}'(w)=c\,\mathrm{Res}(cw)\)，并且 \(H'\le4\sqrt{1044}<130\)。
  3. 对缩放后的问题应用 Thm 3.2，再换回原变量，得到 \(\mathbb{E}\,\mathrm{Res}(z_t)\le27H'\max\{\sigma,4KD\}/\sqrt t\)。在原变量下，这就是 KA Alg. 2 取步长 \(\eta_t=1/(H'K\sqrt{t+1})\)。
  4. 在 Lee–Kim 的假设下 \(B=0\)，\(\Lambda^2=L^2+L_\Delta^2=\bar L^2\)，所以 \(K=\bar L\)，并且
\[
\mathbb{E}\,\mathrm{Res}^2\le\frac{(27H')^2\max\{\sigma^2,16\bar L^2D^2\}}{t},\qquad(27H')^2\approx1.2\times10^7 .
\]
  这与 VRAF 的 \(35(\bar L^2D^2+\sigma^2)/(N+2)\) 同阶，\(\sigma^2\) 的系数都是绝对常数。
  - \(H\sigma\) 这个因子不是弱假设的代价：\(B=0\) 时它仍然存在。弱噪声假设的合理代价是多出一项 \(B^2D^2\)。
- **剩下的差别都不影响阶。**
  - 常数：35 对约 \(1.2\times10^7\)。
  - 算子类：VRAF 允许一般的 maximal monotone \(A\)，KA 只处理 \(\partial r\)。但 KA 的证明只通过 prox 不等式用到 \(s_t\in\partial r(z_t)\)，没有用 \(r\) 的函数值。
  - 噪声条件：KA 更宽，允许 \(B\neq0\)。
- **结论。** Lee–Kim 的 "first log-free \(O(1/\epsilon)\)" 和 optimal \(O(\sigma^2/\epsilon)\)，在相差绝对常数的意义下已经被 KA v2 覆盖。缩放和 Minkowski 这两步是我们的推断，KA 原文没有写。

### 2. 下界有明确的前作（本轮核对）

- **前作。** Lee–Kim 的难例是 Foster et al. 2019 Thm 11 中一维 noisy binary search 族的缩放版本，App C.1 写明了这一点。在 fresh-sample oracle 下，Chen–Luo Thm 6.2 已给出带 log 的下界 \(\Omega(\sigma^2\epsilon^{-2}\log(L/\epsilon)+LD/\epsilon)\)，度量为 \(\mathbb{E}\lVert F\rVert\le\epsilon\)。
- **Lee–Kim Thm 5.1 的新内容有两点：**
  - 算法可以重复查询已采样的算子；
  - 度量换成平方残差。
- **适用范围。** Thm 5.1 只沿一条参数曲线成立，在那条曲线上 \(LD/\sqrt\epsilon\) 与 \(\sigma^2/\epsilon\) 同阶，精确表述见下一节。
- **覆盖不动点类（我们的推断，依据 App C.4）。** 难例 \((F_j(x),3u)\) 是可分凸函数的梯度。由 Baillon–Haddad，\(T=I-\frac23F\) 是 nonexpansive，所以下界也覆盖 nonexpansive 不动点类。

### 3. log 次数的现状

平方度量下，随机项写成 \(\sigma^2\log^pN/N\)：

- 不动点类：Yang et al. 和 S-Dual-OHM 都做到 \(p=2\)，下界要求 \(p\ge1\)。
- monotone 类：RRSEG、RAIN、AR 都是 \(p=3\)；dual-anchor 做到 \(p=2\)，但依赖内层循环和 same-sample。
- 只用独立查询、single-loop 且 \(p<3\) 的方法，目前没人给出（Lee–Kim §8）。
- Alacaoglu §7 把"single-loop 达到同样复杂度"列为开放问题。bounded variance 下，RRSEG 已经回答了这个问题；Blum–Gladyshev 噪声下仍然开放。

### 4. 期望界与单轨道结论要分开看

- 除 VAPEG、VFOSA 外，上表其余方法给出的都是期望界。Lee–Kim App F.2 还证明了 VRAF 的迭代点不依概率收敛。
- same-sample 方法需要逐样本的正则性。Yoon–Loizou `2608.06182` Prop 3.2 给出了一个例子：均值算子 Lipschitz、方差有界，但 S-SEG 不收敛。

## 下界的精确表述（Thm 5.1、Cor 5.2；本轮核对）

Lee–Kim 没有给出问题类和复杂度的形式定义。下面的定义由 Thm 5.1 的陈述和 App C 开头一段整理而成。

**问题类** \(\mathcal P(L,D,\sigma,L_\Delta)\) 由满足以下三条的实例 \(P=(F,\{F_\xi\},z_0)\) 组成：

1. \(F:\mathbb R^2\to\mathbb R^2\) 单调且 \(L\)-Lipschitz，\(A=0\)，并且存在零点 \(z^\star\) 满足 \(\|z_0-z^\star\|\le D\)。
2. \(F_\xi(z)=F(z)+\delta_\xi(z)\)，对所有 \(z\) 有 \(\mathbb E\,\delta_\xi(z)=0\) 和 \(\mathbb E\|\delta_\xi(z)\|^2\le\sigma^2\)。
3. \(\mathbb E\|\delta_\xi(x)-\delta_\xi(y)\|^2\le L_\Delta^2\|x-y\|^2\)，并且 \(L_\Delta\le L\)。

**算法类** \(\mathcal A_Q\) 由使用 \(Q\) 次查询的自适应、随机化算法组成：

- 每次查询前，算法依据内部随机性和全部历史观测选定查询点 \(z\)。
- 它可以抽一个新的独立样本 \(\xi\)，也可以复用任一已抽过的 \(\xi\)，然后得到 \(F_\xi(z)\)。
- 每次求值计一次查询，查询结束后输出 \(\hat z\)。

**minimax 风险与复杂度：**
\[
\mathfrak M(Q)=\inf_{\mathsf A\in\mathcal A_Q}\ \sup_{P\in\mathcal P}\ \mathbb E_P\big[\mathcal R(\hat z_{\mathsf A})^2\big],\qquad
N(\epsilon)=\min\{Q:\ \mathfrak M(Q)\le\epsilon\}.
\]

- 这是标准的 minimax 形式，\(N\) 是 \(\mathfrak M\) 的反函数。如果下确界不可达，\(N(\epsilon)\) 取满足"存在 \(\mathsf A\in\mathcal A_Q\) 使最坏情形 \(\le\epsilon\)"的最小 \(Q\)。
- 量词顺序是先选算法，再取最坏实例。算法可以依赖类参数 \((L,D,\sigma,L_\Delta,\epsilon)\)，但不能依赖具体实例。
- 证明下界时，用先验下的平均代替 sup：\(\sup_P\mathbb E_P[\cdot]\ge\mathbb E_{J\sim\pi}\mathbb E_{P_J}[\cdot]\)。App C 取 \(J\) 在 \(\{0,\dots,M-1\}\) 上均匀分布，把问题化为 noisy binary search（Lemma C.2），再证明残差精度蕴含识别 \(J\)（Lemma C.3）。

**Thm 5.1.** 不存在绝对常数 \(c\)，使得对全部 \((L,D,\sigma,L_\Delta,\epsilon)\) 都有 \(N(\epsilon)\le c\,(LD/\sqrt\epsilon+\sigma^2/\epsilon)\)。反例取 \(L=L_\Delta=3\)、\(D=1\)、\(\sigma^2=1/M^2\)、\(\epsilon_M=1/(256M^4)\)，\(M\ge16\)。这时 \(N(\epsilon_M)=\Omega(M^2\log M)\)，而 \(LD/\sqrt{\epsilon_M}+\sigma^2/\epsilon_M=48M^2+256M^2=304M^2\)。

**Cor 5.2.** 对 \(0\le p<1\)，没有 fixed-query 方法能对全部 \(N\ge2\) 一致保证
\[
\mathbb E[\mathcal R(\hat z_N)^2]=O\big(L^2D^2/N^2+\sigma^2\log^pN/N\big).
\]
fixed-query 这个限定只用于把查询数换算成迭代数 \(N\)。

**覆盖范围：**

- \(\sigma^2\) 是 oracle 模型的参数：单次查询的方差不超过 \(\sigma^2\)，并且不会自动变小。算法想降低估计量的方差，只能多花查询。
- batch：大小为 \(b\) 的 batch 把方差降到 \(\sigma^2/b\)，同时消耗 \(b\) 次查询，所以递增 batch 也受下界约束。
- same-sample estimator：算法类允许自适应、随机化地任意复用已采样本，难例也满足 Assumption 2.4（\(L_\Delta=L=3\)）。因此 STORM、SARAH、SVRG 都在覆盖范围内。
- 本稿 Q3：\(\sigma_k^2\asymp k^{-q}\) 是外生给定的衰减，按迭代数计费，不属于这个 oracle 模型。如果把衰减看成 batch \(b_k\asymp k^q\) 的结果，查询总数为 \(\sum_k b_k\)，这时下界适用。

## Alacaoglu 主页上与本目标相关的工作

- `2609.15257` 与 `2609.08380`：见上表。
- `2602.05531`：Blum–Gladyshev 噪声，三种方法都是 \(\widetilde{O}(\epsilon^{-4})\)，随机输出。
- `2504.09951`：Blum–Gladyshev 条件；Halpern 型 anytime 方法。
- `2402.05071`：随机 inexact Halpern 与随机 inexact KM，都是 \(\widetilde{O}(\epsilon^{-4})\)。
- `2310.02987` 与 COLT 2022：finite-sum。

`2602.05489` 研究凸复合极小化，不在本目标范围内。

## 给 Boţ 的英文段落（A 部分）

原段落的第 3 条属于 B 部分，这里没有收录。第 1、2 条已按本轮修订更新。

> Lee and Kim (arXiv:2609.35631) study monotone Lipschitz inclusions $0\in F(z)+A(z)$ with a stochastic oracle for $F$ and exact resolvents of $A$, and measure accuracy by the expected squared residual $\mathbb{E}[\mathrm{dist}(0,F(z)+A(z))^2]$. The paper belongs to a group of closely related preprints that appeared in September 2026; the comparison below refers to the stated theorems.
>
> 1. VRAF (Theorem 4.1) is a single-loop anchored forward-backward method with diminishing stepsize and a STORM estimator that queries the same sample twice per iteration. It is anytime and gives $\mathbb{E}[R(z_N)^2]\le 35(\bar{L}^2D^2+\sigma^2)/(N+2)$; the deterministic term $O(1/N)$ is tight for this scheme (Appendix B.4). The STORM proximal Halpern method of Kim and Alacaoglu (arXiv:2609.15257v2, Algorithm 2 and Theorem 3.2, posted four days earlier) is the same scheme for $A=\partial r$, with parameters of the same order. Its bound $27H\max\{\sigma,4D\}/\sqrt{t}$ is not scale invariant. Applying Theorem 3.2 to the problem rescaled so that $L,\Lambda,B\le1$ gives $\mathbb{E}[\mathrm{Res}(z_t)]\le 27H'\max\{\sigma,4KD\}/\sqrt{t}$ with $K=\max\{\Lambda,B\}$ and an absolute constant $H'<130$. Since the proof bounds the residual pointwise by a sum of norms whose second moments it controls, Minkowski's inequality gives the same bound for $(\mathbb{E}[\mathrm{Res}(z_t)^2])^{1/2}$. Under the assumptions of Lee and Kim, $K=\bar L$, so the $O((\bar L^2D^2+\sigma^2)/\epsilon)$ complexity of VRAF, including its variance dependence, already follows from Kim and Alacaoglu up to absolute constants (our observation). Lee and Kim cite only the single-call method of that paper.
> 2. Theorem 5.1 shows that no method attains the oracle complexity $O(LD/\sqrt{\epsilon}+\sigma^2/\epsilon)$ uniformly over the class, even when sampled operators can be queried repeatedly; the hard instances lie on a curve along which both terms are of order $M^2$. The construction rescales the noisy binary search family of Foster et al. (COLT 2019, Theorem 11), and for oracles that draw a fresh sample at every query, a lower bound with the same logarithmic factor is given by Chen and Luo (JMLR 2024, Theorem 6.2). The hard instance of Lee and Kim (Appendix C.4) is the gradient of a separable convex function, so the bound also applies to nonexpansive fixed-point problems with $T=I-\frac{2}{3}F$ (our observation). On the upper-bound side, RRSEG (Corollary 6.2) is a single-loop method with two independent queries per iteration and gives $O(L^2D^2/N^2+\sigma^2\log^3N/N)$. This matches the logarithmic power of the multi-loop methods RAIN (Chen and Luo, Theorem 4.2) and accumulative regularization (Ji, Lan and Zhu, arXiv:2609.04188, Theorem 2), and under bounded variance it answers the single-loop question left open by Alacaoglu (arXiv:2609.08380, Section 7). A quadratic logarithmic factor is attained for nonexpansive operators by the inertial KM method of Yang et al. (arXiv:2609.28543, Theorem 1) with one query per iteration, and for monotone operators by the dual-anchor method of Yoon and Loizou (arXiv:2609.36033, Corollary 3.6), which uses inner loops, same-sample access and monotone, uniformly Lipschitz sample operators. Whether a single-loop method with independent queries attains a logarithmic power below three for monotone Lipschitz inclusions remains open.

## 来源

- [Lee–Kim, arXiv:2609.35631](https://arxiv.org/html/2609.35631)
- [Kim–Alacaoglu, arXiv:2609.15257v2](https://arxiv.org/html/2609.15257v2)
