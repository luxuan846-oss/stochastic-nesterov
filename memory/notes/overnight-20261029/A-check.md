# Referee check of `A-main-theorem.md` (stochastic explicit Fast OGDA with mini-batch STORM, threshold $q>1$)

Date: 2026-10-29. Theory only; every identity below was recomputed by hand. Deterministic source: `research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt` (Algorithm 2 l.1660, energy (57)–(59) l.1677–1700, Lemma 13 l.1712, Lemma 14 l.1776, proof of Lemma 13 l.2947–3480, Lemma A.5 l.2474). Local numbering: Theorem 16 (l.2048) is weak convergence, Theorem 17 (l.2118) gives the $o(1/k)$ rates. The note cites only Theorem 11 (49) and Theorems 15–17 by line number, so the BRIEF mislabel does not propagate into the note.

## Summary table

| # | Item | Verdict |
|---|---|---|
| 1a | Lemma 3.1 (energy identity (3.1)) | CORRECT |
| 1b | Lemma 3.2 (inexact one-step inequality (3.2)), Lemma 3.3, Corollary 3.5 | CORRECT |
| 1c | Structural claim: error enters only through (E1) and (E2), no quadratic $\varepsilon$ term | CORRECT for the pathwise inequality (3.2); MINOR FIX in wording (conditioning produces quadratic terms, which the note does account for) |
| 2 | Lemma 4.2 and absorption of predictable cross terms | CORRECT |
| 3 | Lemma 5.1 and multiplicative re-injection | CORRECT |
| 4 | Proposition 5.3 (Robbins–Siegmund recursion) | CORRECT |
| 4′ | Lemma 5.4 (finite horizon) | MINOR FIX (missing $\lVert\bar z^0-z^\star\rVert^2$ term at $k=1$) |
| 5a | Theorem 6.1(a) | CORRECT |
| 5b | Theorem 6.1(b) | CORRECT |
| 5c | Theorem 6.1(c) (two-$\lambda$ trick) | CORRECT |
| 5d | Theorem 6.1(d) (a.s. Opial) | CORRECT |
| 6a | Corollary 7.1 | MINOR FIX (display chain wrong by a factor $b_0^2$) |
| 6b | Remark 8.1 (VAPEG/VFOSA $q>3$) | CORRECT (source lines checked) |
| 6c | Remark 8.2 | MINOR FIX (Route II $q>2$ for STORM stated as fact; it is heuristic) |
| 6d | Remarks 8.3, 8.4, 8.5 | CORRECT (8.4: $c\le1$ is excluded only for this proof) |
| 6e | Remark 8.6 (sample complexity) | MINOR FIX ("samples" vs oracle calls; constant blows up as $q\downarrow1$) |
| 7 | Consistency with B (lower bound) | CONSISTENT; sharpness holds for (b)–(c), not for the $O(1/k^2)$ bound in (a) |
| 8 | Consistency with C (fixed batch) | CONSISTENT; the proof breaks visibly at (5.7) for $q\le1$ |
| — | Lemma 3.4 (FoCM Lemma 14, discriminant computation) | CANNOT VERIFY beyond the statement. The statement matches l.1776–1810 and (64); the proof was not re-derived. |

No SERIOUS ERROR found.

---

## 1. Lemmas 3.1–3.2 and the error-entry structure

**1a. Lemma 3.1, (3.1) — CORRECT.** I recomputed $D=u^{k+1}_\lambda-u^k_\lambda=2(\lambda+1-\alpha)\Delta_k+(\gamma-\alpha)sv_k+(\gamma-2)sk(v_k-v_{k-1})$ from (2.4). I also recomputed every coefficient in the collection step: $\langle a,\Delta\rangle$, $\langle a,w\rangle$, $\langle a,w-w'\rangle$, $\lVert\Delta\rVert^2$, $\langle\Delta,w\rangle$ (giving $2s(\omega_0k+\omega_1)$), $\langle\Delta,w-w'\rangle$ (giving $-2(2-\gamma)skt_k$), $\lVert w\rVert^2$, $\langle w,w-w'\rangle$ (giving $0$) and $\lVert w-w'\rVert^2$. All agree with (3.1) and with FoCM (89) (l.2955–2971). The identity is purely algebraic in (2.4). Its validity with $v_k$ in place of $V(\bar z^k)$ only requires (2.4), and I re-derived (2.4) from (2.1) and (2.3) using $2t_k\theta_k=2k+\alpha$.

**1b. Lemma 3.2, (3.2) — CORRECT.** I checked each step against FoCM (99)–(107) (l.3176–3480).
- Step 2 (3.4) is (102) with $v$. The only new item is $\langle\bar z^k-z^\star,v_k\rangle=\langle\bar z^k-z^\star,V(\bar z^k)\rangle+\langle\bar z^k-z^\star,\varepsilon_k\rangle$, which produces (E1) with sign $-2\lambda(\alpha-2)s$. That sign is correct.
- Step 3 (3.5) uses monotonicity at $(z^{k+1},z^k)$ with $V(z^{j})-v_{j-1}=d_j-\varepsilon_{j-1}$. This gives exactly $-2skt_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle$, with the correct sign.
- (3.6) uses $kt_k=(k+1)^2+(\alpha-2)k-1$ and (2.4) on $\langle\Delta_k,d_k\rangle$. Both are correct.
- The three Young/Cauchy–Schwarz bounds are FoCM (104)–(106) with $\lVert d_{j+1}\rVert\le sL\lVert v_j-v_{j-1}\rVert$. This is (2.9), and it is legitimate because $d_{j+1}=V(z^{j+1})-V(\bar z^j)$ involves the true operator along the actual noisy step.
- In the assembly, the $\lVert v_{k-1}-v_{k-2}\rVert^2$ terms cancel exactly. I verified the $\lVert v_k-v_{k-1}\rVert^2$ coefficient bound $\le-\tfrac12s^2\mu_k$ via $2k^2+\alpha k=2(k+1)^2+(\alpha-4)(k+1)-(\alpha-2)$ and $2(2-\gamma)s^3L(k+1)^2\ge(2-\gamma)s^3L[k^2+(k+1)^2]$.
- The minus sign on $\alpha^2\sqrt{k+1}$ in $\mu_k$ is confirmed by the middle line of the $\mu_k$ computation after (107) (l.3460–3470).
- Lemma 3.3: I re-expanded $E^k_\lambda$ in $(x,y,w)$ and the decomposition holds identically. The Lemma A.7 step is valid iff $sL\le\tfrac12$.
- Corollary 3.5: the split $R_k+(1-\delta_0)[\cdot]$ and the $k_5$ absorption are correct.

**1c. Error-entry claim — CORRECT, wording MINOR FIX.** Pathwise, (3.2) contains $\varepsilon$ only through (E1) (weight $O(1)$, paired with $\bar z^k-z^\star$) and (E2) (weight $kt_k$, paired with $\Delta_k$, acting on $\varepsilon_k-\varepsilon_{k-1}$). The anchor term is predictable up to the martingale part of $\varepsilon_k$: $\mathbb E_k(\mathrm{E1})=-2\lambda(\alpha-2)s(1-\gamma_k)\langle\bar z^k-z^\star,\varepsilon_{k-1}\rangle$, since $\bar z^k\in\mathcal F_k$.

For (E2), I re-derived (2.7)–(2.8) and the four-term expansion in Lemma 5.2:
- $\langle P_k,m_k\rangle$ and $\langle m_k,\varepsilon_{k-1}\rangle$ are martingale differences given $\mathcal F_k$, because $P_k,\varepsilon_{k-1}\in\mathcal F_k$ and $m_k\in L^2$.
- $-\gamma_k\langle P_k,\varepsilon_{k-1}\rangle$ is predictable.
- $-s\theta_k\lVert m_k\rVert^2$ is the only non-centred random term. It enters $\mathbb E_k(\mathrm{E2})$ with the cost sign $+2(2-\gamma)s^2\theta_kkt_k\mathbb E_k\lVert m_k\rVert^2$.

Hence the sentence "No quadratic term in $\varepsilon$ appears" (l.143) is true for (3.2) but not after conditioning. Two quadratic terms appear:
- a $k^2$-weighted quadratic term in the innovation $m_k$;
- through $P_k\ni s\theta_k\gamma_k\varepsilon_{k-1}$, a predictable term $\approx 2(2-\gamma)c^2s^2\theta_k(k/t_k)\lVert\varepsilon_{k-1}\rVert^2$ of weight $O(1)$.

Both are correctly handled in Proposition 5.3. Suggested wording: "no $k^2$-weighted quadratic term in $\varepsilon_k$ itself; the $k^2$ weight falls only on the innovation $m_k$, whose variance carries $\gamma_k^2$."

## 2. Lemma 4.2 and absorption — CORRECT

(4.2): with $x=1/t_k$, Bernoulli gives $(1-cx)^2-(1-x)^{2+\nu}\le-2\kappa x+c^2x^2\le-\kappa x$ for $t_k\ge c^2/\kappa$. The note's wording "$-(2c-2-\nu)x$" equals $-2\kappa x$, so the stated $-\kappa x$ even has slack. (4.3) follows from the exact identity (4.1). That identity uses $\varepsilon_{k-1}\in\mathcal F_k$ and $\mathbb E_km_k=0$. Both hold.

Absorption (Proposition 5.3, l.228–231): Young with $\eta=\tfrac\kappa4t_k^{1+\nu}$ costs $\tfrac\kappa4t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ per cross term plus $(\text{const})\,t_k^{-1-\nu}\lVert x\rVert^2$. In the two cross terms, $x$ is:
- $\bar z^k-z^\star$, with $\lVert\cdot\rVert^2\le C_zW_k$;
- $kP_k$, with $\lVert\cdot\rVert^2\le C_PW_k$.

Both are $O(W_k)$. The orders are therefore exactly as claimed: $\tfrac\kappa2 t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ is consumed and $C_6t_k^{-1-\nu}W_k$ is generated, with a deterministic summable coefficient. The constant $C_6$ is correct.

## 3. Lemma 5.1 and re-injection — CORRECT

(i)–(iii) follow from (3.7) and the auxiliary $B_1$-term. The key step is (ii): $\bar z^k-\bar z^{k-1}=(\bar z^k-z^k)-s\theta_{k-1}(v_{k-1}-v_{k-2})$ (by (2.3) at index $k-1$). It is controlled by $t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2\le W_k/B_1$, which is why $B_1$ is added to $W_k$.

The re-injection forcing becomes $t_k^{2+\nu}\cdot2L_\Delta^2\lVert\bar z^k-\bar z^{k-1}\rVert^2/b_k\le 2L_\Delta^2C_\Delta(t_k^\nu/b_k)W_k$. This is a multiplicative term with a deterministic coefficient, legitimate in Robbins–Siegmund. The bound $\lVert P_k\rVert\le\lVert\bar z^k-z^k\rVert+sL\lVert\bar z^k-\bar z^{k-1}\rVert+sc\lVert\varepsilon_{k-1}\rVert/t_k$ and $\lVert\varepsilon_{k-1}\rVert^2\le W_k$ are correct.

Lemma 3.3 needs $1<\gamma<2$ and $\lambda<\tfrac\gamma2(\alpha-1)$. Both are guaranteed by Lemma 3.4, since $\overline\lambda\le\tfrac\gamma2(\alpha-1)$ by FoCM (64).

## 4. Proposition 5.3 — CORRECT

**Bookkeeping of the $B_i$ terms.** With $t_{k+1}\le2(k+1)$ and $t_{k+1}\le2k$ (valid for $k\ge\alpha+1$):
- $B_1t_{k+1}^2\le\tfrac14(2-\gamma)(1-2sL)s^2(k+1)^2$;
- $B_2t_{k+1}\le\tfrac12(1-\delta_0)\lvert\omega_2\rvert k$;
- $B_3t_{k+1}\le\tfrac18(1-\delta_0)s^2\lvert\omega_4\rvert k$.

Each consumes at most half of the corresponding dissipation in (3.9). The coefficients in (5.6) are correct.

**Measurability and integrability.**
- $W_k\in\mathcal F_k$.
- $\mathcal V_k\ge0$ is $\mathcal F_k$-measurable. Its $\mathbb E_k$ terms are conditional expectations, and the monotone term is $\ge0$.
- $a_k=C_6t_k^{-1-\nu}+C_8L_\Delta^2t_k^\nu/b_k$ and $r_k=C_7\sigma^2t_k^\nu/b_k$ are deterministic. Nothing random enters them: the only random factors are $W_k$ (multiplicative) and $\lVert\varepsilon_{k-1}\rVert^2$ (absorbed).

**Forcing and summability.** The martingale forcing $[2(2-\gamma)s^2\theta_kkt_k+t_k^{2+\nu}]\mathbb E_k\lVert m_k\rVert^2\le(2s^2+1)t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2$ is correct. Summability is $\sum t_k^{\nu-q}<\infty\iff q>1+\nu$. The integral-test bound (5.7) is correct.

**4′. Lemma 5.4 — MINOR FIX.** The one-step bound $\lVert\bar z^k-\bar z^{k-1}\rVert^2\le2\lVert\bar z^k-z^k\rVert^2+2s^2\lVert v_{k-1}-v_{k-2}\rVert^2$ needs (2.3) at index $k-1\ge1$, so it fails at $k=1$. At $k=1$, $z^1$ is free initial data, and $\mathbb E_1\lVert m_1\rVert^2$ contains $L_\Delta^2\lVert\bar z^1-\bar z^0\rVert^2/b_1$. This brings in $\lVert\bar z^0-z^\star\rVert^2$ with coefficient $\propto L_\Delta^2/b_0$, which $N_1$ does not contain. Either add $\lVert\bar z^0-z^\star\rVert^2$ to $N_1$ and to (5.8), or let $K_*$ depend on $L_\Delta^2/(L^2b_0)$. Also, $\gamma_k^2\le c^2/\alpha^2\le\bar c$ holds but is not stated (it uses $\alpha>2$ and $c/2\le\max\{1,c-1\}$). No effect on the theorem, since only $\mathbb EW_{k_*}<\infty$ matters.

## 5. Theorem 6.1

**(a) — CORRECT.** The discrete Gronwall step $\mathbb EW_k\le\Pi_k(\mathbb EW_{k_*}+\sum r_j)$ is correct. Each estimate in (6.2) was checked:
- $k^2\lVert V(z^k)\rVert^2\le3[s^2L^2t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2+k^2\lVert v_{k-1}\rVert^2+t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2]$, using $V(z^k)=d_k+v_{k-1}-\varepsilon_{k-1}$ and $k\le t_{k-1}$;
- $k^2\lVert V(\bar z^k)\rVert^2\le C_V'W_{k+1}$;
- $k^2\lVert\Delta_{k-1}\rVert^2\le W_k/c_2$.

(6.3) follows from summing $\mathbb E\mathcal V_k$. The bound $\mathbb E\lVert\varepsilon_k\rVert^2\le\overline W t_k^{-2-\nu}$ is consistent with the true order $t_k^{-\min\{2c,1+q\}}$, because $2+\nu<\min\{2c,1+q\}$.

**(b) — CORRECT.** Robbins–Siegmund (as stated in `vfog.txt` l.1656) applies with deterministic $a_k$ and $r_k$. The $\mathcal F_k$-measurable dissipation terms give the listed a.s. series. $\sum_k\lVert\varepsilon_k\rVert<\infty$ follows by Cauchy–Schwarz. $\sum_k k^2\lVert m_k\rVert^2<\infty$ a.s. follows from $\mathbb E\sum_k k^2\lVert m_k\rVert^2<\infty$, which needs $\sum1/b_k<\infty$ and is implied by $q>1$.

**(c) — CORRECT.**
- Step 1: Robbins–Siegmund with random, adapted, a.s.-summable $R_k$ is the standard form. The inequality $t_k^{1+\nu}/t_{k-1}^{2+\nu}\ge1/t_k$ holds.
- Step 2: the expression for $E^k_\lambda-F^k_\lambda$ is correct, and each term tends to $0$ a.s.
- Step 3: I re-expanded identity (6.4). The $\lambda^2$ terms cancel, the $\lambda$-linear part equals $4\lambda\hat p_k$, and $\hat h_k$ is $\lambda$-free. The two-$\lambda$ device matches FoCM Theorem 11, (49) (l.1388). Both $\lambda_i$ lie in the open window, so $F^k_{\lambda_i}\ge0$ for both.
- Step 4 ($\hat h_k$ convergent, $\sum\hat h_k/k<\infty$, hence $\hat h_k\to0$) is correct.
- Step 5 is correct.

**(d) — CORRECT.** Identity (6.5) holds. The series $\sum_i\langle z^i-z,v_{i-1}\rangle$ converges absolutely a.s. through the three-term split, using (b) with anchor $z$ and $\sum\lVert\varepsilon\rVert<\infty$. FoCM Lemma A.5 (l.2474) has exactly the form used ($a=\alpha-1\ge1$, bounded sequence, $\lim(q_{k+1}+\tfrac ka(q_{k+1}-q_k))=\ell$).

The countable dense $Z_0$ argument, the Minty-type identification of weak cluster points, and Pettis measurability are correct. One clarification: $\Omega_0$ must contain the events of (b)–(c) for every anchor $z\in Z_0$, not "for one fixed anchor" (l.307). Step 1 already uses (b) and (c) with anchor $z$, so this is a wording fix, not a gap.

## 6. Corollary 7.1 and Remarks 8.1–8.6

**6a. Corollary 7.1 — MINOR FIX.**
- **Display (l.318).** The display is wrong: $\frac{M}{b_0}\cdot\frac1{t_kb_k}\cdot\frac{b_k}{b_0t_k^q}=\frac{M}{b_0^2t_k^{1+q}}$, so the stated "$\le$" holds only when $b_0\le1$. Corrected statement: since $b_k\le b_0t_k^q+1\le(b_0+1)t_k^q$, we get $\mathbb E\lVert\varepsilon_k\rVert^2\le M t_k^{-1-q}\le(b_0+1)M/(t_kb_k)$.
- **Induction step.** The Taylor constant $C_r=r(r+1)2^{r+1}$, the product bound with $C'$, the choice of $M$ and the step itself are correct.

**6b. Remark 8.1 — CORRECT.** Checked in `vfog.txt`:
- condition (15) with constant $\kappa\in((2s+1)/(s+1)^2,1]$ (l.576–577, Theorem 3.1 l.613);
- Corollary 3.4 with $b_k\asymp(k+s+1)^{3+\nu}$ (l.674–678);
- the use of $(1-\kappa)(s+1)^2/s^2$ against $t_k^2/t_{k-1}^2$ (l.1887–1906);
- $b_k,\hat b_k\asymp t_k^2$ in Lemma 5.1 (49) (l.968–975).

VFOSA Remark 15 (`vr_splitting.txt` l.1300–1309) requires $\sigma_k^2=O(k^{-3-\omega})$ and also megabatch $n_k=O(k^{3+\omega})$ for SVRG/SARAH. That last point supports the note's claim that constant-contraction accounting is the bottleneck.

**6c. Remark 8.2 — MINOR FIX.** The diagnosis that Route I with $\gamma_k\equiv1$ needs $q>4$ is correct as a statement about this bookkeeping: the predictable term is $k\lVert kP_k\rVert\lVert\varepsilon_{k-1}\rVert\asymp k/\sqrt{b_k}$. However, "Applied to STORM, Route II gives only $q>2$" is stated as a fact although no proof is given. Label it heuristic, like the $q>3$ claim, which is already marked **GAP**.

**6d. Remarks 8.3–8.5 — CORRECT.**
- 8.3 is labeled heuristic for the NAG/VAPEG rung.
- 8.4: the two predictable error terms pair $\varepsilon_{k-1}$ with different vectors and do not cancel for any $c$, so $c=\alpha/2$ is not needed. $c>1$ suffices. The exclusion of $c\le1$ applies only to this proof. For $c<1$, $\mathbb E\lVert\varepsilon_k\rVert^2\ge(\prod_j(1-\gamma_j)^2)\mathbb E\lVert\varepsilon_{k_0}\rVert^2\asymp t_k^{-2c}$ when $\mathbb E\lVert\varepsilon_{k_0}\rVert^2>0$. For $c=1$, $k^2\mathbb E\lVert\varepsilon_k\rVert^2\not\to\infty$, but the $t^{2+\nu}$ weight still fails. No claim is made that the algorithm itself fails for $c\le1$, and none should be.
- 8.5 is correct; see §8 below.

**6e. Remark 8.6 — MINOR FIX.**
- "$n_k=2\sum b_j$ samples" should say oracle calls. Samples are $\sum b_j$, matching B's $\mathcal A(b)$ count.
- "Approaching $\epsilon^{-2}$ as $q\downarrow1$" omits the constant: $\overline W$ contains $\exp(C_8L_\Delta^2S_\nu/b_0)$ and $C_7\sigma^2S_\nu/b_0$ with $S_\nu\asymp(q-1-\nu)^{-1}$. Keeping the constant bounded requires $b_0\gtrsim L_\Delta^2/(q-1-\nu)$, which multiplies $n_k$. The complexity statement should carry this factor.

## 7. Consistency with B (information lower bound) — CONSISTENT

B Theorem 3.2 gives $\sup_\theta\mathbb E\lVert V_\theta(z^k)\rVert^2\ge\sigma^2/(n_k+O(1))\asymp\sigma^2k^{-1-q}/b_0$. For $q>1$ this is $o(1/k^2)$, so A's $O(1/k^2)$ is compatible. So are A's $\sum_k k\,\mathbb E\lVert V(z^k)\rVert^2<\infty$ (B's bound gives $\sum k^{-q}<\infty$) and A's a.s. $o(1/k)$ (B claims 9 and 11 need $\liminf n_k/k^2<\infty$, which fails for $q>1$).

Sharpness: for $q\le1$, B Corollary 3.4 and Proposition 4.5 rule out:
- uniform mean-square $o(1/k^2)$;
- a.s. $k\lVert V(z^k)\rVert\to0$ for this algorithm.

Hence $q>1$ is sharp for Theorem 6.1(b)–(c) and for the $o$-type conclusions. It is not shown sharp for the $O(1/k^2)$ bound in (a): at $q=1$, B gives only $\liminf k^2\mathfrak r_k\ge2\sigma^2/b_0$, which an $O(1/k^2)$ bound does not contradict. Remark 8.5 should state that the matching is for the $o$-statements.

## 8. Consistency with C (fixed batch) — CONSISTENT; the break point is visible

A's proof uses $q$ only through $\sum_k t_k^\nu/b_k<\infty$ in (5.7) with $\nu>0$. This enters in two places:
- the additive forcing $r_k$ (variance $\gamma_k^2\sigma^2/b_k$ weighted by $t_k^{2+\nu}$);
- the multiplicative re-injection coefficient $C_8L_\Delta^2t_k^\nu/b_k$ in $a_k$.

It also enters through $\sum_k1/b_k$ in (b). For $q\le1$, $\sum_k1/b_k=\infty$ even with $\nu=0$, so both $r_k$ and (if $L_\Delta>0$) $a_k$ fail to be summable. Proposition 5.3 then gives no bound, because $\Pi_k$ can grow without bound.

This matches C's mechanism. Re-injection adds a variance $\asymp L_\Delta^2s^2\mathbb E\lVert\varepsilon\rVert^2/b_k$ per step, and STORM memory of length $\asymp k$ accumulates it. The relative size is $kL_\Delta^2s^2/b_k$, which tends to $0$ iff $q>1$; this is the same threshold as the summability of $C_8L_\Delta^2t_k^\nu/b_k$. At $q=0$, C's Proposition 3.3/4.1 ($\liminf\mathbb E\lVert V(z^k)\rVert^2>0$, $\mathbb E\lVert\varepsilon_k\rVert^2\gtrsim k$) is exactly what an unbounded $\Pi_k$ permits. C's $L_\Delta=0$ result (P4: residual $\asymp c^2\sigma^2/((2c-1)bk)$) shows that the additive forcing alone also breaks the $O(1/k^2)$ conclusion at $q=0$, consistent with $\sum r_k=\infty$.

## Overall verdict

I found no serious error. The energy identity, the inexact one-step inequality, the STORM weighted contraction, the Robbins–Siegmund recursion with deterministic summable coefficients, and the a.s. and weak-convergence arguments all check line by line. The only problems are presentational: Corollary 7.1's display, Lemma 5.4 at $k=1$, the wording of the "no quadratic $\varepsilon$" claim and of Remarks 8.2 and 8.6, and $\Omega_0$ in (d). The threshold $q>1$ (with $c>1$, any $\nu\in(0,\min\{q-1,2(c-1)\})$) is established modulo these minor fixes, and it is sharp for the $o(1/k)$ and summability conclusions by B. It is not shown sharp for the $O(1/k^2)$-in-expectation bound alone, and the constants blow up like $\exp(CL_\Delta^2/(b_0(q-1-\nu)))$ as $q\downarrow1$.
