# Referee check of `B-lower-bound.md` (2026-10-29)

Scope: every item marked PROVED in the status table of `B-lower-bound.md`, plus the citations. Theory only; every step below was rechecked by hand. Local sources consulted: `research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt` (Algorithm 2 line 1660, Theorems 16 and 17 lines 2048 and 2118), `temp/leekim/leekim.txt` (line 113, Theorem 5.1 line 435, App. C lines 1622–1790), `research/Meeting-Materias/roadmap_20261014/sources/park_ryu.txt` (line 399, Theorem 4.6 lines 455–470 and 1757–1770).

## Summary table

| # | Item | Verdict |
|---|---|---|
| 1 | Definition 1.2, Lemma 1.6, Lemma 2.1, Remark 1.4 | CORRECT (one cosmetic fix) |
| 2 | Lemma 3.1 (van Trees, $\cos^2$ prior, side information) and Theorem 3.2 | CORRECT |
| 3 | Corollary 3.4 | CORRECT (notation clash on $b_0$) |
| 4 | Lemma 4.1 and Theorem 4.2, Corollary 4.4, Remark 4.3 | CORRECT |
| 5a | Proposition 4.5 | MINOR FIX (needs $b_j\ge1$ for all $j$) |
| 5b | Proposition 3.5 | CORRECT |
| 6 | Remark 3.6 (marked PROVED MODULO, not required) | MINOR FIX (unsupported "zero set is $\{y^\star\}$") |
| 7 | Citations and line references | CORRECT, with the unverified items already flagged by the note |

## 1. Lemma 2.1 and the algorithm class

**Verdict: CORRECT.** Location: Definition 1.2 (lines 37–51), Lemma 2.1 (lines 81–99), Remark 1.4 (line 55).

The queries are indexed by $(k,t)\in\mathbb N\times\mathbb N_{\ge1}$ in lexicographic order, which is a well-order of type $\omega^2$; the proof's nested induction (over $k$, then over $t$) is valid for this order, and the history $H_{k,t}$ involves only countably many earlier responses. Each response on $P_\theta$ is $L(x_{k,t}-Y_{i_{k,t}})$ by (2.1), so it is a composition of the $\theta$-free maps $\phi_{k,t}$, the index selection, and the continuous map $(x,y)\mapsto L(x-y)$; measurability holds because $\mathcal H$ is separable, so the Borel $\sigma$-algebra of $\mathcal H\times\mathcal H$ (and of $\mathcal H^{\mathbb N}$) equals the product $\sigma$-algebra. The index set $\{0,\dots,n_k\}$ prevents access to future samples, and the maps may depend on $z^0$ only through the instance, which is $z^0=0$ for every $\theta$; hence $G_k$ is $\theta$-free. The class does allow everything claimed: countably many queries per iteration, re-queries of any stored sample at history-measurable points, idle queries, and randomized outputs. Remark 1.4 is correct: the iterate $z^k$ of BRIEF §4 uses $\mathcal B_0,\dots,\mathcal B_{k-1}$ only, hence $n_{k-1}\le n_k$ samples, and it queries the two points $\bar z^k,\bar z^{k-1}$ per iteration, so it lies in $\mathcal A_2(b)$; using $n_k$ in place of $n_{k-1}$ only weakens the bounds. Cosmetic fix: in Definition 1.2 state explicitly that $\phi_{k,t},\psi_k$ are measurable with respect to $\mathcal G\otimes\mathcal B(\mathcal H)^{\otimes\mathbb N}$. Lemma 1.6 is correct, including $\mathbb E\lVert\xi\rVert^2=d\cdot\sigma^2/d$ and the cocoercivity/strong monotonicity remarks after it.

## 2. Lemma 3.1 (van Trees) and Theorem 3.2

**Verdict: CORRECT.** Location: lines 105–171.

Prior: $\int_{-h}^h\cos^2(\pi t/(2h))\,dt=h$, so $\lambda_h$ is a density. $\lambda_h'(t)=-(\pi/h^2)\cos(\pi t/(2h))\sin(\pi t/(2h))$, hence $\lambda_h'/\lambda_h=-(\pi/h)\tan(\pi t/(2h))$, $(\lambda_h')^2/\lambda_h=(\pi^2/h^3)\sin^2(\pi t/(2h))$, and $\mathcal J(\lambda_h)=\pi^2/h^2$. $\lambda_h$ is $C^1$ on the closed interval with $\lambda_h(\pm h)=\lambda_h'(\pm h)=0$, which is exactly what Step 3 needs. The cross term in $\iint\Psi^2f$ vanishes because $\mathbb E[S\mid\vartheta]=0$ and both squares are integrable; Step 2 (Cauchy–Schwarz) justifies Fubini in Step 3; Step 0 (conditioning on the independent $W$, sections of jointly measurable maps are measurable) is correct; the $n=0$ case is covered. The minimality remark ($\mathcal J(g^2)=4\int(g')^2$, first Dirichlet eigenvalue $(\pi/(2h))^2$) is correct for priors supported in $[-h,h]$.
Theorem 3.2: with $h=D/\sqrt d$ the cube $[-h,h]^d$ lies in the ball of radius $D$. Under $\mathbb Q$ the coordinates $\theta_l$ (product prior) and $\xi_{i,l}$ (isotropic Gaussian in an orthonormal basis) are mutually independent, so $W=(U,(Y_{i,l})_{l\ne j})$ is independent of $(\theta_j,(Y_{i,j})_i)$, and $\varsigma^2=\sigma^2/(dL^2)$. Per coordinate the bound is $1/(n_kdL^2/\sigma^2+\pi^2d/D^2)$; summing $d$ copies and multiplying by $L^2$ gives $\sigma^2/(n_k+\pi^2\sigma^2/(L^2D^2))$, independent of $d$. The Borel measurability of $\theta\mapsto\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2$ (needed for sup $\ge$ average) is correctly handled through the joint measurability given by Lemma 2.1. The equivalent form with $\lVert z^k-\theta\rVert^2$ is correct. Remark 3.3(a) ($\sigma^2/n_k$ for the sample mean, in $\mathcal A_1(b)$) and 3.3(b) (pre-drawing $Q$ samples simulates the Lee–Kim oracle model exactly, since the samples are i.i.d. and independent of $U$) are correct.

## 3. Corollary 3.4

**Verdict: CORRECT, with a notation clash to fix.** Location: lines 178–193.

Both displayed inequalities follow from $k^2\mathfrak r_k\ge\sigma^2/(n_k/k^2+\pi^2\sigma^2/(L^2D^2k^2))$ and $\liminf(\sigma^2/a_k)=\sigma^2/\limsup a_k$. Item 1: for $q\in[0,1]$, $x^q\le\max\{1,x\}$, and $\max\{1,j+\alpha\}\le k+\alpha\le(1+\alpha)k$ for $k\ge1$, giving $n_k\le(k+1)(b_0(1+\alpha)k+1)\le2(b_0(1+\alpha)+1)k^2$; checked. Item 3: $n_k/k^2\to b_0/2$, hence $\liminf_kk^2\mathfrak r_k\ge2\sigma^2/b_0$; checked. Item 4 uses $j^q\ge\int_{j-1}^jt^q\,dt$, valid since $t^q$ is nondecreasing; checked. The "$q>1$ necessary, $q=1$ insufficient for $o(1/k^2)$" conclusion is correct. Minor fix: the symbol $b_0$ denotes both the schedule constant and the first batch size $b_{k=0}$; with $\alpha=0$ and $q>0$ one gets $b_{k=0}=\lceil b_0\cdot0^q\rceil=0$. Nothing in Corollary 3.4 breaks ($n_0=0$ is allowed), but write the schedule constant as, e.g., $\beta_0$ in the paper.

## 4. Lemma 4.1 and Theorem 4.2

**Verdict: CORRECT.** Location: lines 216–297.

Lemma 4.1: $W$ is independent of $\zeta$, and $\bar\zeta\perp\varrho$ (jointly Gaussian, uncorrelated), so $\bar\zeta$ is independent of $(W,\varrho)$; the change of variables $m=\theta+\bar\zeta$ is exact. For fixed $(w,v,m)$ the $\theta$-set has length at most $2r$ and $\sup_{\theta\in I}\varphi_\tau(m-\theta)=\varphi_\tau(\operatorname{dist}(m,I))$; $\int\varphi_\tau(\operatorname{dist}(m,I))\,dm=\ell\varphi_\tau(0)+1$ and $\varphi_\tau(0)=\sqrt n/(\sqrt{2\pi}\varsigma)$. All correct, including the $n=0$ case.
Theorem 4.2(d): substitution $\varsigma=\sigma/L$, $r=\varepsilon/(Lk)$, $\ell=2D$ gives the stated right side. Parts (a)–(c): along $k_j$ with $n_{k_j}\le(\kappa+\eta)k_j^2$, $\frac{2\varepsilon}{Lk_j}\cdot\frac{\sqrt{\kappa+\eta}\,k_jL}{\sqrt{2\pi}\sigma}=\sigma^{-1}\sqrt{2(\kappa+\eta)/\pi}\,\varepsilon$; checked. Fatou applies to the nonnegative $g_j$, and $\underline g$ is Borel and bounded, so the Lebesgue differentiation theorem gives $\underline g\le c_{\kappa+\eta}\varepsilon$ off a null set. The exceptional set is a countable union over rational $(\eta,\varepsilon)$ (with one fixed subsequence per $\eta$), and monotonicity in $\varepsilon$ handles irrational $\varepsilon$. Quantifiers are right: for every $\mathsf A$ there is a null set $N_{\mathsf A}$; a uniform null set over all algorithms is impossible (Remark 4.3.1, constant output), and the note does not claim one. The limsup event is handled correctly: $\Lambda_\theta<\varepsilon$ implies $\sup_{k\ge K}k\lVert V_\theta(z^k)\rVert<\varepsilon$ for some $K$, hence $\{\Lambda_\theta<\varepsilon\}\subseteq\liminf_jA_j(\theta)$ (eventually-always along the subsequence), and $\mathsf P(\liminf_jA_j)\le\liminf_j\mathsf P(A_j)$. Only the subsequence where $n_k$ is small is used, which is exactly what $\kappa=\liminf n_k/k^2$ provides; the note correctly does not claim a statement about $\liminf_kk\lVert V(z^k)\rVert$. Part (c): $\limsup_k\varepsilon^2(1-p_k)=\varepsilon^2(1-\liminf_kp_k)\ge\varepsilon^2(1-c_\kappa\varepsilon)$, maximized at $\varepsilon=2/(3c_\kappa)$ with value $4/(27c_\kappa^2)=2\pi\sigma^2/(27\kappa)$; checked. Corollary 4.4 constants ($\sqrt{b_0/\pi}$, $4\pi\sigma^2/(27b_0)$) and Remark 4.3.3 (sample mean at $q=1$: $\lim_k\mathsf P_\theta=\sqrt{b_0/\pi}\,\varepsilon/\sigma+O(\varepsilon^3)$, matching $c_\kappa$ to first order) are correct.

## 5a. Proposition 4.5

**Verdict: MINOR FIX.** Location: lines 299–319.

The argument is correct. On $P_\theta$ the recursion of BRIEF §4 is affine with $\theta$-free coefficients in the inputs $(\theta,\bar\xi_0,\bar\xi_1,\dots)$, so superposition gives $z^k=z^k_{\rm det}(\theta)+N_k$ with $N_k$ the zero-initial-condition response to the batch means, whose law is $\theta$-free. The noise-free run has $v_k=V_\theta(\bar z^k)$ for all $k$ by induction, for any $(\gamma_k)$, so it is Algorithm 2 of FoCM 2025 (line 1660: $\alpha>2$, $0<s<\frac{1}{2L}$, arbitrary $z^0,z^1,\bar z^0$), and Theorem 17 (line 2118) gives $\lVert V(z^k)\rVert=o(1/k)$. Since $V_\theta$ is affine, $V_\theta(z^k)=V_\theta(z^k_{\rm det})+LN_k$; the limsup identity and the $L^2$-Minkowski step are correct; and $N_{\mathsf A}$ is null, so some $\theta_1\notin N_{\mathsf A}$ exists and transfers the $\theta$-free bounds to every $\theta$. Fix: the batch mean $\bar\xi_k$ and the estimator $\widehat V_{\mathcal B_k}$ need $b_k\ge1$ for every $k$, while Definition 1.2 allows $b_k=0$. Add "assume $b_k\ge1$ for all $k$" (automatic for $b_k=\lceil b_0(k+\alpha)^q\rceil$ with $\alpha>2$, $b_0>0$).

## 5b. Proposition 3.5

**Verdict: CORRECT.** Location: lines 195–201. $\mathcal P_0\subseteq\mathcal P$ (the noise conditions are upper bounds), the Gaussian family lies in $\mathcal P$ for $\lVert\theta\rVert\le D$, and $\max\{a,b\}\ge\frac12(a+b)$.

## 6. Remark 3.6 (not in the PROVED list; checked in passing)

**Verdict: MINOR FIX.** Location: line 210. Park–Ryu Theorem 4.6 (local file lines 463–470 and 1765–1770) asserts only "a fixed point $y^\star\in\operatorname{Fix}\mathbb T$"; uniqueness is stated only for the span-condition construction of Theorem 4.1 (line 399). The sentence "its zero set is $\{y^\star\}$" should read "its zero set is $\operatorname{Fix}\mathbb T\ni y^\star$". This does not affect the bound, which only needs $y^\star$ to be a zero; it also confirms that GAP (a) is real: Theorem 4.6 gives no control of $\lVert y_0-y^\star\rVert$, which may even be $0$, and a general deterministic algorithm is not scale-invariant, so the distance cannot be normalized after the fact. The claim "on $\mathcal A(b)$ no such bound can hold" is correct when $n_0\ge1$ (countably many noise-free queries in iteration $0$ let the output be the strong limit of a Halpern iteration, which is a zero); add "$b_0\ge1$".

## 7. Citations

**Verdict: CORRECT.** Checked in local files: the correction to BRIEF §6 is right (`fast_ogda.txt` line 2048: Theorem 16 is weak convergence; line 2118: Theorem 17 gives the four $o(1/k)$ rates). Lee–Kim: line 113 attributes $\Omega(\sigma^2/\epsilon)$ to Foster et al. (2019); App. C cites Foster et al. [2019, Theorem 11] (line 1626); Lemma C.2 uses Fano's inequality (line 1689); $L=L_\Delta=3$, $D=1$, $\sigma^2=M^{-2}$, $\epsilon_M=(256M^4)^{-1}$, $304M^2$ (lines 1757–1774); each query reveals at most two row entries (text after Lemma C.2). Park–Ryu Theorem 4.6 is quoted correctly ($\gamma=1$ gives $4\lVert y_0-y^\star\rVert^2/(N+1)^2$). The bibliographic data of Gill–Levit (Bernoulli 1 (1995) 59–79), Van Trees (Wiley 1968), Foster et al. (COLT 2019, PMLR 99, 1319–1345), Carmon et al. (Math. Program. 184 (2020) 71–120), Yoon–Ryu (ICML 2021, 12098–12109) agree with my knowledge; Foster et al. Theorem 11 and the Yoon–Ryu theorem content remain unverified, as the note already says. No citation states content that looks wrong.

## Overall verdict

Every item marked PROVED holds as stated: the reduction lemma, the self-contained van Trees bound with constant $\pi^2$, the schedule corollary, the almost-sure Lebesgue-a.e. theorem (quantifiers and limsup events handled correctly), and the every-$\theta$ statement for the affine algorithm. The only fixes are cosmetic or hypothesis-level ($b_k\ge1$ in Proposition 4.5, the $b_0$ notation clash, the unsupported uniqueness of $y^\star$ in Remark 3.6), and the gaps that remain (Remark 3.6, GAP (a)/(b)) are already flagged in the note.
