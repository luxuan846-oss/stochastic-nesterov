# Referee check of `C-fixed-batch.md` (2026-10-29)

Adversarial check, theory only. Every item below was re-derived by hand from BRIEF §4 and the local sources. No simulation was run. Sources opened: `BRIEF.md`; `temp/leekim/leekim.txt` (Assumptions 2.1–2.4 at lines 163–205, Thm 4.1/Rem 4.2 at lines 357–382, App B eq. (10) at lines 1146–1150, B.4 at line 1564, Thm 5.1 at lines 437–448, App C at lines 1623–1760, Prop F.1 at line 2750); `fast_ogda.txt` (Algorithm 2 at line 1660, Theorems 15/16/17 at lines 1815/2048/2118); `kim_alacaoglu.txt` (Assumption 1.2 at line 206).

## Verdict table

| # | Item | Verdict |
|---|---|---|
| 1a | Lemma 1.1 (momentum form (1.1)–(1.4), unrolled formula) | CORRECT |
| 1b | Lemma 1.2(a)–(c), the identity for the fluctuation of $\bar z^k-\bar z^{k-1}$, $\kappa_k\to2s$ | CORRECT |
| 1c | Remark 1.3 and status line H1 (wording) | MINOR FIX |
| 2 | Instance $\mathcal I_2$, Lemma 3.2, Corollary 3.4 (class membership, $L_\Delta=\ell$, constant $/2560$) | CORRECT |
| 3a | Lemma 2.1, Lemma 2.2 (window), Lemma 2.3 (decay), formula (2.1)–(2.2) | CORRECT |
| 3b | Lemma 2.4 (tracking, $s\lambda\le1/8$) | CORRECT |
| 3c | Proposition 3.3, Steps 0–4 (seed variance, re-injection, STORM sum, tracking) | CORRECT |
| 4 | Proposition 4.1 (relay in $\mathbb R^3$, $\mathbb E\lVert\varepsilon_k\rVert^2\ge Ck$, residual growth) | CORRECT |
| 5a | Proposition 5.1 | CORRECT |
| 5b | Proposition 5.2 | CORRECT |
| 5c | Proposition 5.4 (status table calls it 5.3) | CORRECT; MINOR FIX (label) |
| 6a | Consistency with [LK, Thm 5.1] (Remark 5.3, §7) | CORRECT; MINOR FIX (reason and query count) |
| 6b | Relation to [LK, Prop F.1] | CORRECT |
| 7 | [BCN] theorem renumbering (§7 item 4), VRAF constants (§6 item 4) | CORRECT |

## 1. Remark 1.3 and the identities behind it

**1a. Lemma 1.1: CORRECT.** Check with $\theta_k=k/(k+\alpha)$, $\beta_k=\alpha s/(2(k+\alpha))$, $\zeta_k=\frac s2(1+\theta_k)$. Then $\zeta_k=s-\beta_k$ and $\zeta_k-\beta_k=s\theta_k$, because $s-2\beta_k=s\,k/(k+\alpha)$. Substituting $\bar z^k$ into the $z^{k+1}$ update gives $d_k=\theta_kd_{k-1}+(\zeta_k-\beta_k)v_{k-1}-\zeta_kv_k=\theta_k(d_{k-1}+sv_{k-1})-\zeta_kv_k$, which is (1.3). Equations (1.1), (1.2) and (1.4) follow as written, and (1.4) uses (1.3) at $k-1$, which needs $k\ge2$. Unrolling (1.1) from $r_0=z^1-z^0+sv_0$ gives the stated sum with $\tilde\beta_0=s$.

**1b. Lemma 1.2: CORRECT.** (a) $\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+\delta_k(\bar z^k)-(1-\gamma_k)\delta_k(\bar z^{k-1})$, which is BRIEF's $m_k$. Orthogonality holds because $m_i$ is $\mathcal F_{i+1}$-measurable and $\mathbb E_jm_j=0$; the latter uses that $\bar z^j,\bar z^{j-1}$ are $\mathcal F_j$-measurable and $\mathcal B_j$ is independent of $\mathcal F_j$. (b) In (1.3), $v_k=V(\bar z^k)+(1-\gamma_k)\varepsilon_{k-1}+m_k$ and every term except $m_k$ is $\mathcal F_k$-measurable. The Pythagorean split gives $\mathbb E\lVert d_k\rVert^2\ge\zeta_k^2\mathbb E\lVert m_k\rVert^2$, and the same split works for any fixed linear image. (c) Expanding $\theta_kr_{k-1}=\theta_k\theta_{k-1}r_{k-2}+\theta_k\beta_{k-1}v_{k-1}$, the coefficient of $v_{k-1}$ in (1.4) is $\theta_k\beta_{k-1}-\zeta_{k-1}-\zeta_k=-\kappa_k$. The quantities $r_{k-2}$, $v_{k-2}$, $V(\bar z^{k-1})$ and $\varepsilon_{k-2}$ are $\mathcal F_{k-1}$-measurable. So the $\mathcal F_{k-1}$-fluctuation is exactly $-\kappa_km_{k-1}$, and $\kappa_k\to s+s-0=2s$. The identity is exact.

**1c. Remark 1.3 and status line H1: MINOR FIX.** There are two problems.
- (i) H1 says "only the innovation $m_{k-1}$ enters without compensation". This is true only of the *unpredictable* part. The predictable part of $\bar z^k-\bar z^{k-1}$ contains $\varepsilon_{k-2}$ with coefficient $-\kappa_k(1-\gamma_{k-1})+\zeta_{k-1}+O(\beta)\approx-s$. In degenerate directions this accumulated error enters without compensation, and that is exactly what Lemma 2.2 uses ($a_{k,i}\le-s/2$ for old $i$). The last sentence of Remark 1.3 says this correctly, but the table line contradicts it. Suggested wording: "The $\mathcal F_{k-1}$-conditional fluctuation of $\bar z^k-\bar z^{k-1}$ is exactly $-\kappa_km_{k-1}$. The predictable part carries $\varepsilon_{k-2}$; it is compensated in strongly monotone directions (Lemma 2.4) and not compensated in degenerate ones (Lemma 2.2)."
- (ii) The sentence "$\mathbb E\lVert m_k\rVert^2\ge(L_\Delta^2\kappa_k^2/b)\,\mathbb E\lVert m_{k-1}\rVert^2+\dots$ on linear instances" is not a valid inequality as written. Take $\delta_\xi(z)=A_\xi z+b_\xi$. Then $m_k=A_k(\bar z^k-\bar z^{k-1})+\gamma_k(A_k\bar z^{k-1}+b_k)$, and three things break the inequality:
  - the cross term between the two pieces is not sign-definite;
  - the first piece carries no factor $(1-\gamma_k)$ as written, so the bookkeeping must be redone;
  - a *lower* bound by $L_\Delta^2$ requires $\mathbb E\lVert A_\xi u\rVert^2=L_\Delta^2\lVert u\rVert^2$ for all $u$ (isotropy), which is not part of the class.

  The sentence is not load-bearing, since it only argues that a heuristic fails. Label it as a heuristic or restate it with isotropic $A_\xi$ and an upper-bound reading.

## 2. The instance $\mathcal I_2$ and Corollary 3.4: CORRECT

The operator $V(y,x)=(0,\lambda x)$ satisfies $\langle V(z)-V(z'),z-z'\rangle=\lambda(x-x')^2\ge0$. It is $\lambda$-Lipschitz and $Z=\mathbb R\times\{0\}\ni0$.

The noise is centered, and the cross terms vanish because $\xi_1,\dots,\xi_4$ are independent. Hence $\mathbb E\lVert\delta_\xi(z)\rVert^2=\sigma_0^2+\ell^2/\omega^2+\sigma_x^2$, using $\cos^2+\sin^2=1$.

For the increment, $\mathbb E\lVert\delta_\xi(z)-\delta_\xi(z')\rVert^2=\frac{\ell^2}{\omega^2}\big[(\cos a-\cos a')^2+(\sin a-\sin a')^2\big]=\frac{4\ell^2}{\omega^2}\sin^2\frac{\omega(y-y')}{2}$. This is at most $\ell^2(y-y')^2\le\ell^2\lVert z-z'\rVert^2$, and the ratio tends to $\ell^2$ as $y'\to y$ with $x'=x$. So $L_\Delta=\ell$ exactly.

Batch means of i.i.d. $\mathcal N(0,1)$ are $\mathcal N(0,1/b)$, and $\delta_\xi(z)$ is linear in $\xi$ for fixed $z$. So Lemma 3.2(d) holds.

Corollary 3.4 checks out on every parameter:
- $\ell/\omega=\sigma/2$, so the variance is $3\sigma^2/4\le\sigma^2$.
- $\lambda=\min\{L,1/(8s)\}\le L$, and $s<1/(2L)$ gives $\lambda>L/4$ and $h=s\lambda\le1/8$.
- Substituting $\sigma_0^2=\sigma^2/4$ into $\varepsilon_*=9\eta^2c^2s^2\ell^2\sigma_0^2/(640b^2)$ gives $9\eta^2c^2s^2L_\Delta^2\sigma^2/(2560b^2)$.

The instance satisfies BRIEF §1–§2 and [LK, Ass. 2.1–2.4] (with $D=0$ since $z^0\in Z$). Membership holds for every $L_\Delta>0$; the class does not require $L_\Delta\le L$.

## 3. Proposition 3.3 and its lemmas

**3a. Formula (2.1)–(2.2), Lemmas 2.1–2.3: CORRECT.**

*(2.1)–(2.2).* Formula (2.1) is (1.4) projected on a degenerate $e$, combined with the unrolled $\theta_kr_{k-1}$ and $v_j^e=\varepsilon_j^e=\sum_{i\le j}\pi_{i,j}m_i^e$. The coefficients are deterministic, so (2.2) is an exact martingale-orthogonality identity with no cross terms.

*Lemma 2.1.* Part (a) uses $\sum_{l=i+1}^j(l+\alpha)^{-1}\ge\ln\frac{j+\alpha+1}{i+\alpha+1}$ and needs $c\le1+\alpha$ for $1-\gamma_l\ge0$. Part (d) needs $\gamma_l\le1/2$ for $l>i$, which follows from $i+\alpha\ge2c$. Both hold.

*Lemma 2.2.* I re-derived it:
- $\eta/(1-\eta)=1/(4(c+\alpha))$ and $1-\eta\ge8/9$ because $c+\alpha\ge2$.
- $Q_{k,i}\le\frac s2(1-\Theta_{i-1,k})\le\frac s8+\frac{9s\alpha}{16k}$.
- $A_k\ge s(1-\frac{\alpha/2+2c}{k})>0$ and $\pi_{i,k-2}\ge1-\frac{c}{4(c+\alpha)}\ge3/4$.
- Combining, $a_{k,i}\le-\frac{5s}8+\frac sk(\frac{15\alpha}{16}+\frac{3c}2)\le-\frac s2$, since $k_0=16(c+\alpha)+4\ge8(\alpha+2c)$.
- $\#W_k>\eta k-2\ge\eta k/2$, because $\eta k_0=4$ exactly.

*Lemma 2.3.* Checked:
- $\Theta_{j,k}\pi_{i,j}\le I^cJ^{\alpha-c}K^{-\alpha}\le(I/K)^q(J/K)^{\alpha-q}$.
- $\beta_j\le(\alpha+1)s/(2J)$ holds iff $j\ge0$.
- The integral bound $\sum J^{\alpha-q-1}\le K^{\alpha-q}/(\alpha-q)$ holds with $\alpha-q\ge1$.
- $e^{c/(k+\alpha)}\le e$ and $e^{2c/(k+\alpha-1)}\le e^2$ follow from $c\le1+\alpha$.
- $\frac{\alpha+3}2+2e+e^2=\frac{\alpha+28.65}{2}\le C_a$.

**3b. Lemma 2.4: CORRECT.**

*Recursions.* I re-derived (2.3)–(2.5) from (1.1)–(1.3); all signs and indices agree.

*Step 1.* With $\varrho_\pm$ the roots, $\varrho_+-t=1-2h$, $\varrho_+t=h$, $g\in[h(1-h),h]$. The Minkowski bound needs $\phi_k\ge0$, $\phi_k+t\le\varrho_++\alpha h/(k+\alpha)$ and $\psi_k\le h=\varrho_+t$; all hold.

*Step 2.* $(1+\lambda\chi_{k+1})\theta_{k+1}\le1-\frac{23}{63}\frac{\alpha}{k+1+\alpha}$, using $\frac{\hat\chi h}{2}=\frac{5h}{9g}\le\frac{40}{63}$. The $N_k$-coefficient condition reduces to $\frac{\alpha h}{k+\alpha}+\frac{p}{k+1+\alpha}\le\frac g{10}$, which $k_4$ guarantees via $g\ge7h/8$.

*Step 3.* The factor $9/8$ (true value $\le(4/3)^{1.6}/2<9/8$) and the exponent range $p-1-\nu'\in(-1,0)$ hold. The cap $\nu'\le3/5$ keeps $p-\nu'\ge1/15$.

*Step 4.* $h\lVert v_k\rVert\le(h/t)N_{k+1}=\varrho_+N_{k+1}$.

The lemma uses only Minkowski, so it applies to any error sequence $\varepsilon^x$, including one that depends on the trajectory. This is how Prop. 3.3 uses it.

**3c. Proposition 3.3: CORRECT.**

The task asked to check every cross term and every independence claim in these lower bounds. Each one is listed below.
- *Step 0.* The $y$-noise is additive, so $m^y_i=\gamma_i\sigma_0\bar\xi^i_1$ for $i\ge1$. The $y$-chain is linear in $(\bar\xi^i_1)$ and decoupled from $x$, so $\Delta\bar y_k$ is exactly $\mathcal N(0,\tau_k^2)$; this unconditional law is what $\mathbb E\cos(\omega\Delta\bar y_i)=e^{-\omega^2\tau_i^2/2}$ needs. In (3.2), $\bar y^i,\bar y^{i-1}$ are $\mathcal F_i$-measurable because $\bar z^i$ is formed before $\mathcal B_i$ is drawn. $(\bar\xi^i_2,\bar\xi^i_3,\bar\xi^i_4)$ is independent of $\mathcal F_i$ with independent centered coordinates, so all conditional cross terms vanish exactly. The identity $(\cos a-r\cos a')^2+(\sin a-r\sin a')^2=(1-r)^2+4r\sin^2\frac{a-a'}2$ is correct.
- *Step 1.* Only nonnegative squares outside $W_k$ are dropped. $(i+\alpha)^2\le(17k/16)^2$ holds since $k_0\ge16\alpha$. The constant is $\frac{32}{289}\ge\frac1{10}$. The upper bound (3.3) uses $\gamma_i^2\le\frac{9c^2}{4I^2}$ (true ratio $\le16/9$), the integral bound $\sum_{i\ge1}I^{2q-2}\le K^{2q-1}/(2q-1)$ for both signs of $2q-2$, and $((\alpha+1)/K)^{2q}\le(\alpha+1)/K$ from $2q>1$. The case $k=1$ also holds.
- *Step 2.* The lower bound drops two nonnegative terms, $\gamma_i^2\ell^2/(b\omega^2)$ and $\gamma_i^2\sigma_x^2/b$. It then uses $1-e^{-u}\ge u/(1+u)$. At $i\ge k_1$: $\omega^2\tau_i^2\le2$, $\gamma_i\le1/2$ (from $k_0\ge16c$), and $\tau_i^2\ge\tau_*^2/i$. Together these give (3.4). The upper bound $F_1/(i+\alpha)$ holds.
- *Step 3.* $\mathbb E\lvert\varepsilon^x_k\rvert^2=\sum\pi_{i,k}^2\mathbb E\lvert m^x_i\rvert^2$ by orthogonality, and every $m^x_i$ is square integrable. Dropping $i$ outside the window is dropping nonnegative terms. The window has more than $\eta k$ integers, and on it $\pi_{i,k}\ge3/4$ and $1/i\ge1/k$. Arithmetic: $\frac9{16}\cdot\frac14\cdot\eta\cdot\frac{\ell^2\tau_*^2}{b}=\varepsilon_*$. The upper bound $E_{\max}$ is correct, using $I/(i+\alpha)\le4/3\le3/2$ and $(1+1/K)^{2c}\le e^2$.
- *Step 4.* $f_k\le(c\sqrt{E_{\max}}+\sqrt{F_1})(k+\alpha)^{-1/2}$. The difference of second moments is bounded by $\lVert\lambda x^k+\varepsilon^x_k\rVert\,(\lVert\lambda x^k\rVert+\lVert\varepsilon^x_k\rVert)$ via the reverse triangle inequality. Then (ii) and (iii) follow.

No step uses a dropped cross term of unknown sign. All independence claims hold under BRIEF's filtration and evaluation order.

## 4. Proposition 4.1: CORRECT

*Variance and Lipschitz constant.* The variance is $\sigma_0^2+\ell_w^2/\omega_w^2+\ell_x^2/\omega_x^2+\sigma_x^2$. Also $\mathbb E\lVert\delta(z)-\delta(z')\rVert^2\le\ell_w^2(y-y')^2+\ell_x^2(w-w')^2$, which gives $L_\Delta=\max\{\ell_w,\ell_x\}$.

*Step 2.* $\mathcal G=\sigma(\bar\xi^j_1)$ determines the $y$-path. The pairs $(\bar\xi^i_2,\bar\xi^i_3)$ are i.i.d. and independent of $\mathcal G$, so conditionally on $\mathcal G$ the $m^w_i$ are independent $\mathcal N(0,S_i^2)$. Since $e_w$ is degenerate, the coefficients $a_{k,i}$ are deterministic and $\Delta\bar w_k\mid\mathcal G\sim\mathcal N(0,\Sigma_k^2)$. The value $D_1=\frac{s^2}4\cdot\frac{\ell_w^2\tau_*^2}{4b}\cdot\frac\eta2$ checks out; it needs $W_k\subseteq[k_1,\infty)$, i.e. $k\ge k_1/(1-\eta)$.

*Step 3.* $S_i^2\le\frac{\ell_w^2}{b}(\gamma_i^2/\omega_w^2+\Delta\bar y_i^2)$ and $\lVert\Delta\bar y_i^2\rVert_{L^2}=\sqrt3\tau_i^2$. The first sum equals $\frac{\ell_w^2}{b\omega_w^2}\cdot\frac{b\tau_k^2}{\sigma_0^2}$. The second uses $\sum_{i\ge1}(I/K)^{2q}/(i+\alpha)\le\frac{2}{3q}\le\frac3{4q}$. The bound $D_2$ follows once $K\ge K_3$.

*Step 4.* $\mathbb E[\cdot\mid\mathcal G]=\frac2{\omega_x^2}(1-e^{-\omega_x^2\Sigma_k^2/2})\ge\Sigma_k^2-\frac{\omega_x^2}4\Sigma_k^4$. With $\omega_x\le\sqrt{2D_1}/D_2$ the right side is at least $D_1/2$. $\zeta_k\ge3s/4$ for $k\ge\alpha$. Lemma 1.2(b) gives (ii) for every $s>0$.

*Step 5.* For (iii), the window sum is $\frac9{16}\cdot\frac{\ell_x^2D_1}{4b}\cdot\eta k$. For (iv), $\bar M$ is a valid uniform bound, $f_k\le(c+1)\sqrt{\bar M}$, and Lemma 2.4 with $\nu=0$ gives a uniform bound $C$. Then $\lVert\lambda x^k\rVert\ge\lVert\varepsilon^x_k\rVert-C\ge\lVert\varepsilon^x_k\rVert/\sqrt2$ eventually.

*Class membership.* The parameter choice keeps $\ell_x/\omega_x\le\sigma/2$ and $\max\{\ell_w,\ell_x\}=L_\Delta$, so the instance is in the class.

The status table says "$C'$ not explicit"; (iv) does give the explicit constant $\frac{9\eta\ell_x^2D_1}{128b}$, and only the threshold in $k$ is non-explicit. This is cosmetic.

## 5. The $L_\Delta=0$ contrast and non-convergence

**5a. Proposition 5.1: CORRECT.**
- $m_k=\gamma_k\delta_k$ for $k\ge1$, and $\gamma_i\pi_{i,k}=\pi_{i,k}-\pi_{i-1,k}$, so the weights telescope to 1.
- The two-sided bounds from Lemma 2.1(a),(d) sandwich $(k+\alpha)\sum\gamma_i^2\pi_{i,k}^2$ between Riemann sums tending to $c^2/(2c-1)$, since $2c-2>-1$. Finitely many indices and $\pi_{0,k}^2$ contribute $O(k^{1-2c})$.
- For $c=1$: $\pi_{i,k}=\frac{i+\alpha}{k+\alpha}$, giving $\frac{\sigma^2}b\frac{k+\alpha^2}{(k+\alpha)^2}$.
- On the reduction "take the version $\delta_\xi(z)\equiv\delta_\xi$": it is unnecessary. $\bar z^k,\bar z^{k-1}$ are independent of $\mathcal B_k$, so $\delta_k(\bar z^k)=\delta_k(\bar z^{k-1})$ a.s. follows from $L_\Delta=0$ by conditioning.

**5b. Proposition 5.2: CORRECT.**
- (a) With $\ell=0$, $f_k=\gamma_k(\lVert\varepsilon^x_{k-1}\rVert^2+\sigma_x^2/b)^{1/2}\le\sqrt2c\sigma_x/(\sqrt b(k+\alpha))$. Lemma 2.4 with $\nu=1$ gives exponent $3/5$. The error in second moments is $O(k^{-3/5})\cdot O(k^{-1/2})=O(k^{-11/10})=o(1/k)$.
- (b) With additive noise the scheme is affine in (data, noises), so superposition holds and the cross term vanishes because $z^k_0$ is centered. The noise-free part is exactly [BCN] Algorithm 2 (checked at line 1660; it matches BRIEF §3). Its condition $0<s<1/(2L)$ holds with $L=\lambda$ because $s\lambda\le1/8$. [BCN, Thm 17] at local line 2118 gives $\lVert V(z^k)\rVert=o(1/k)$, hence the $o(1/k^2)$ for the square.

**5c. Proposition 5.4: CORRECT; MINOR FIX (label).**
- $P_{k,i}=\sum_{l=i+1}^ka_{l,i}$ is the response of $\bar y^k$ to $m^y_i$.
- For $i\in W_k$ and $l\ge i+2$: $l\ge(1-\eta)k+2\ge k_0$ and $i\in W_l$, so $a_{l,i}\le-s/2$.
- $a_{i+1,i}=\theta_{i+1}\beta_i-\zeta_i-\zeta_{i+1}<0$, so there is no sign cancellation.
- The values $k-i-1$ run through $1,\dots,\#W_k$, and $\sum j^2\ge n^3/3$.
- Constant: $\frac{256}{4\cdot24\cdot289}=\frac1{108.4}\ge\frac1{109}$.
- The bound $\lVert y^k-\bar y^k\rVert\le\frac{5s\sigma_0}{2\sqrt b}$ follows from (1.2), $\lVert\varepsilon^y_j\rVert\le\sigma_0/\sqrt b$ and Lemma 2.1(c).
- A centered Gaussian sequence with variance $\to\infty$ is not tight, so $y^k$ does not converge in distribution and therefore not a.s.

Fix: the status table (row P5) calls this "Proposition 5.3", while the body uses Remark 5.3 / Proposition 5.4. Use one label.

## 6. Relation to Lee–Kim

**6a. [LK, Thm 5.1]: CORRECT; MINOR FIX.** Thm 5.1 (lines 437–448) is a *uniform* impossibility: no algorithm guarantees $\mathbb E\mathcal R^2\le\epsilon$ with $O(LD/\sqrt\epsilon+\sigma^2/\epsilon)$ queries over the class. App. C builds it from Foster et al.'s noisy binary search:
- Bernoulli, state-dependent noise;
- in 1-D, $L=1/(2M)$, $\sigma^2=1/M^2$, $L_\Delta=3$ (Lemma C.1);
- lifted by a $3u$ coordinate to $L=L_\Delta=3$.

Neither Prop. 3.3, which lower-bounds one specific algorithm, nor Prop. 5.2, a single-instance upper rate, can contradict it. Two corrections:
- (i) Remark 5.3 attributes the consistency to "hard instance has $L_\Delta=L=3$". The primary reason is that [BCN]'s $o(k^{-2})$ is instance-dependent and not uniform; the note states this one sentence later. The $L_\Delta>0$ remark is a secondary point: [LK, Thm 5.1] says nothing about the additive ($L_\Delta=0$) subclass, so uniform attainability there remains open, and the note does not claim it. Put the non-uniformity first.
- (ii) Remark 5.3 says "exactly $\sigma_x^2/n_k$". $n_k=b(k+1)$ counts *samples*. The algorithm makes two evaluations per sample, so in [LK]'s query count $N\approx2b(k+1)$ the term reads $2\sigma_x^2/N$. State this when comparing with [LK].

**6b. [LK, Prop F.1]: CORRECT.** Prop F.1 is at line 2750. Its setting is $F\equiv0$ on $\mathbb R$ with a state-independent Gaussian oracle, so $L_\Delta=0$. VRAF iterates there do not converge in probability, because $\operatorname{Var}(X_{2k}-X_k\mid\mathcal F_k)$ stays bounded below. Prop. 5.4 is a fair Fast OGDA analogue in a degenerate direction, with the same oracle type. Its conclusion is stronger: variance grows like $k$, versus bounded-below increments in VRAF, because the step is constant. In both results the residual vanishes while the iterates fail to converge. One point is worth adding: with $\ell=0$ every sampled operator of $\mathcal I_2$ is monotone, as in F.1.

## 7. Bookkeeping: CORRECT

- [BCN] numbering in the local file: Thm 15 at line 1815 (O-rates), Thm 16 at line 2048 (weak convergence), Thm 17 at line 2118 (o-rates). So the correction of BRIEF §3 in §7 item 4 is right.
- VRAF constants: [LK, Rem 4.2] gives $\alpha_k\le\frac7{12\bar L}\sqrt{3/(k+3)}$, and [LK, Thm 4.1] gives $\gamma_{k+1}=\frac{4k+13}{4(k+3)(k+4)}\ge\frac1{k+4}$. So $L_\Delta^2\alpha_k^2\le\frac{49}{36}\gamma_{k+1}$ holds.
- App. B eq. (10) at lines 1146–1150 is quoted correctly.
- [KA] Assumption 1.2 at line 206 matches Remark 3.6.

Remaining cosmetic issue: the symbol $q$ means $\min\{c,\alpha-1\}$ in §2–§4 but the batch exponent in BRIEF and Remark 3.5. Rename one of them, e.g. $q_a:=\min\{c,\alpha-1\}$.

## Overall verdict

Every item marked PROVED holds: I re-derived each identity, constant and conditioning claim, and no lower bound rests on a dropped cross term of unknown sign. The fixes are wording only: status line H1 and the heuristic inequality in Remark 1.3, the Prop 5.3/5.4 label, the order of reasons and the samples-versus-queries factor in Remark 5.3, and the overloaded symbol $q$.
