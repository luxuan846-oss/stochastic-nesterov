# Referee report

I read `BRIEF.md`, `A-main-theorem.md`, `A-codex-review.md`, `E-composite.md`, `temp/fastfb/rfb/fastrfb.txt`, and `temp/fastfb/fb/fastfb.txt`. No simulation was run and no file was modified.

## Status table

| Claim | Assessment |
|---|---|
| Fast FB covers monotone Lipschitz forward operators | **False** |
| Fast RFB energy identity, Lemma 4.2 | **Correct** |
| Inexact one-step inequality, Lemma 4.3 | **Correct** |
| Error enters through an \(O(1)\)-weighted anchor term and a \(k^2\)-weighted difference term | **Correct pathwise** |
| Monotonicity at \((z_{k+1},z^\star)\) and \((z_{k+1},z_k)\) | **Used correctly** |
| Transfer of Fast RFB Lemmas 2.5(ii)–2.6 | **Mathematically valid, but proof exposition is incomplete** |
| Ghost-point and conditional-expectation argument | **Correct** |
| Robbins–Siegmund recursion | **Correct after local bookkeeping fixes** |
| Almost-sure rates and weak convergence | **Correct after finite-index and measurability clarifications** |
| Composite \(q>1\) theorem | **Established modulo minor fixes** |

## 1. Fast FB is not a valid template

The rejection of Fast FB is correct.

`fastfb.txt:66-77` assumes that the forward operator \(C\) is \(\beta\)-cocoercive with \(\beta>0\), and the algorithm requires a step size proportional to \(\beta\). The proof of its Lemma 2.5 uses cocoercivity explicitly in Appendix A.2, equation (A.14), `fastfb.txt:1942-1987`, at the pair \((z_{k+1},z_k)\). This produces the \(k^2\)-weighted term involving \(\|C(z_{k+1})-C(z_k)\|^2\).

The coefficient \(\omega_k\) in `fastfb.txt:494-503` has leading term

\[
\bigl(2\beta-(2-\varepsilon)\gamma\bigr)
\frac{3(\alpha-2)}{4(\alpha-1)}\gamma(k+1)^2.
\]

Setting \(\beta=0\) makes this leading coefficient strictly negative. The step-size interval in `fastfb.txt:569-577` also becomes empty. Lipschitz continuity alone cannot replace this \(k^2\)-weighted cocoercive dissipation, because the available \(\|z_{k+1}-z_k\|^2\) term has only weight \(k\).

Thus Fast FB does not cover the stated monotone \(L\)-Lipschitz setting. Fast RFB is the appropriate deterministic template.

## 2. Fast RFB energy identity and inexact inequality

### Exact identity

Lemma 4.2, equation (4.1), `E-composite.md:219-239`, is correct.

The source Fast RFB identity is Lemma 2.4, equation (2.10), `fastrfb.txt:598-609`, derived algebraically in Appendix B. The stochastic reformulation satisfies the same deterministic relation,

\[
t_k\Delta_k-k\Delta_{k-1}
=
-\rho s v_{k+1}
-s(t_k-\rho)(v_{k+1}-v_k),
\]

which is equation (3.5) in `E-composite.md:178-188`. Therefore the source energy calculation remains valid after replacing the exact forward value by the noisy quantity \(g_k\) and defining \(v_k=g_{k-1}+\zeta_k\).

I found no sign or coefficient error in (4.1).

### Error-entry structure

Lemma 4.3, equation (4.2), `E-composite.md:241-273`, agrees with the source proof `fastrfb.txt:2050-2262` after the substitutions

- source \(c\mapsto\rho\),
- source step size \(\gamma\mapsto s\),
- source energy parameter \(s\mapsto\tau\),
- source regularization parameter \(\delta\mapsto\vartheta\).

The two direct estimator-error terms are

\[
\mathrm{E1}
=
-4(\rho-1)\lambda s
\langle z_{k+1}-z^\star,\varepsilon_k\rangle,
\]

and

\[
\mathrm{E2}
=
-2s t_k\beta_k
\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle.
\]

Since \(\beta_k=(2-\tau)k+2(\alpha-\rho)\), the E2 coefficient is asymptotic to a positive constant times \(k^2\), while E1 has constant weight.

The two monotonicity steps are also correct.

1. At the anchor, equation `E-composite.md:254-257` uses
   \[
   r_{k+1}\in(F+A)(z_{k+1}),\qquad 0\in(F+A)(z^\star),
   \]
   and monotonicity gives
   \[
   \langle z_{k+1}-z^\star,r_{k+1}\rangle\ge0.
   \]

2. For the correction term, `E-composite.md:259-263` uses
   \[
   r_k\in(F+A)(z_k),\qquad r_{k+1}\in(F+A)(z_{k+1}),
   \]
   so
   \[
   \langle\Delta_k,r_{k+1}-r_k\rangle\ge0.
   \]

The signs in both substitutions are correct. The Lipschitz corrections involve the true differences \(d_{k+1}=F(z_{k+1})-F(w_k)\) and \(d_k=F(z_k)-F(w_{k-1})\), evaluated along the actual resolvent steps. No erroneous estimate between stochastic oracle values is used.

The statement in Remark 4.4 that there are only two *pathwise direct* error-entry points is correct. After the ghost-point decomposition and conditional expectation, quadratic terms in \(\varepsilon_{k-1}\) do appear indirectly; the note acknowledges this in Remark 4.4(5).

## 3. Transfer of Lemmas 2.5(ii) and 2.6

The transfer is mathematically valid.

### Lower bound

Lemma 4.5, equation (4.3), `E-composite.md:282-292`, matches Fast RFB Lemma 2.5(ii), `fastrfb.txt:637-643`, and its proof in `fastrfb.txt:2263-2405`.

The proof uses:

- the exact reformulation (3.4)–(3.5);
- the true Lipschitz difference \(d_k=F(z_k)-F(w_{k-1})\);
- \(sL\le1/2\);
- the same quadratic-form estimates as the source.

The coefficient

\[
c_3
=
2\lambda(\alpha-1)
\left(1-\frac{4\lambda}{\tau\alpha}\right)
\]

is the correct translated coefficient. The condition \(0<\lambda<\tau\alpha/4\) is needed for positivity.

### Parameter window

Lemma 4.6, `E-composite.md:294-310`, correctly translates Fast RFB Lemma 2.6, `fastrfb.txt:647-672`, including

\[
\frac{\alpha}{2}<\rho<\alpha-1,
\]

\[
1+\frac{\alpha}{4\rho-\alpha}<\tau<2,
\]

and the two lower bounds on \(\vartheta\).

The discriminant computation in `E-composite.md:301-306` has the correct leading polynomial after setting \(\xi=\lambda+1-\alpha\). The leading term of \(\mu_k\),

\[
\mu_k
=
\omega_0(1-2sL)k^2+O(k^{3/2}),
\]

is also correct.

The gap is expository rather than mathematical: `E-composite.md:286` says that the lower-bound proof “applies verbatim,” but the transformed identities and all positivity conditions are not written out in full. A SIAM proof should explicitly state that the source proof uses (3.4)–(3.6), the regularization terms in \(G_k\), and the two quadratic-form applications. This is fixable locally.

## 4. Ghost point and conditional expectations

The measurability distinction is handled correctly.

At `E-composite.md:168`, the note correctly states:

- \(w_k,w_{k-1},\varepsilon_{k-1}\in\mathcal F_k\);
- \(m_k,g_k,z_{k+1},\zeta_{k+1}\in\mathcal F_{k+1}\).

Thus \(z_{k+1}\) and \(\zeta_{k+1}\) are not treated as \(\mathcal F_k\)-measurable.

The ghost construction in Lemma 3.4, `E-composite.md:199-207`, is correct:

\[
\bar g_k=F(w_k)+(1-\gamma_k)\varepsilon_{k-1}
\]

is \(\mathcal F_k\)-measurable, and

\[
g_k=\bar g_k+m_k.
\]

Nonexpansiveness of \(J_{sA}\) gives

\[
\|z_{k+1}-\hat z_{k+1}\|
\le s\|m_k\|,
\]

and therefore

\[
\Delta_k=\hat P_k+e_k,\qquad \|e_k\|\le s\|m_k\|.
\]

The conditional estimates in Lemma 5.3 are valid.

For E1, the predictable term is separated from the innovation term using

\[
\langle \hat z_{k+1}-z^\star,m_k\rangle,
\]

whose conditional expectation is zero. The remaining nonlinear term is bounded by

\[
s\|m_k\|
\bigl(\|\varepsilon_{k-1}\|+\|m_k\|\bigr).
\]

For E2, the expansion in `E-composite.md:351-353` is correct. It produces the additional cross term

\[
2s^2c\beta_k\,
\|\varepsilon_{k-1}\|
\bigl(\mathbb E_k\|m_k\|^2\bigr)^{1/2},
\]

which is absent in the explicit Fast OGDA setting. Proposition 5.4 absorbs it correctly by Young’s inequality. Its contribution is of order

\[
O(t_k^{1-\nu})\mathbb E_k\|m_k\|^2,
\]

which is dominated by the \(O(t_k^{2+\nu})\mathbb E_k\|m_k\|^2\) term already present in the Lyapunov recursion.

The anchor correction in `E-composite.md:256-257` has the source factor \((k+1)^{-3/2}\), matching Fast RFB Appendix B, equation (B.13), `fastrfb.txt:2117-2125`. After conditioning, it contributes the summable coefficient \(C_9(k+1)^{-3/2}\) in `E-composite.md:357-364`.

I found no illegal conditional expectation in Lemma 5.3.

## 5. Robbins–Siegmund, almost-sure limits, and weak convergence

### Robbins–Siegmund recursion

Proposition 5.4, `E-composite.md:357-387`, has the correct structure:

\[
\mathbb E_k W_{k+1}
\le
(1+a_k)W_k-\mathcal V_k+r_k.
\]

For \(q>1+\nu\),

\[
\sum_k\frac{t_k^\nu}{b_k}<\infty,
\]

so both \(a_k\) and \(r_k\) are summable. Since any \(q>1\) permits a choice

\[
0<\nu<\min\{q-1,2(c-1)\},
\]

the claimed \(q>1\) threshold follows.

The dissipation \(\mathcal V_k\) is nonnegative: the monotone term is pathwise nonnegative before conditioning, and all other terms are nonnegative quadratic quantities.

### Conditional summability

Lemma 9.2, `E-composite.md:525-529`, is valid. If \(Y_{k+1}\ge0\) is \(\mathcal F_{k+1}\)-measurable and

\[
\sum_k\mathbb E_kY_{k+1}<\infty
\quad\text{a.s.},
\]

the stopping-time argument correctly yields

\[
\sum_kY_{k+1}<\infty
\quad\text{a.s.}
\]

This is needed because the realized monotone term and realized resolvent quantities are \(\mathcal F_{k+1}\)-measurable rather than \(\mathcal F_k\)-measurable.

### Almost-sure rates

The \(X_k\)-argument in `E-composite.md:443-459` is sound. After \(W_k\) is known to be bounded, the random remainder

\[
R_k
=
2c^2\sigma^2\frac{t_k^\nu}{b_k}
+
2L_\Delta^2C_\Delta
\frac{t_k^\nu}{b_k}W_k
\]

is almost surely summable. The second Robbins–Siegmund application gives \(X_k\to X_\infty\), and the divergence of \(\sum 1/t_k\) forces \(X_\infty=0\).

The proof should explicitly add that

\[
\sum_k\mathbb E R_k<\infty
\]

follows from the uniform expectation bound on \(W_k\) and \(\sum t_k^\nu/b_k<\infty\). This is a local integrability omission, not a substantive obstruction.

The passage from summability to

\[
k\|v_k-v_{k-1}\|\to0,\qquad
k\|\Delta_{k-1}\|\to0
\]

is valid. The argument that \(E_k-G_k\to0\) uses boundedness of \(k\|\Delta_{k-1}\|\) and the null sequence \(k\|v_k-v_{k-1}\|\); this should be stated explicitly.

### Weak convergence

The weak-convergence proof is mathematically correct.

For each fixed \(z\in Z\), the distance-limit argument in `E-composite.md:463-472` follows the Fast RFB proof. The decomposition

\[
v_i=r_i-d_i+\varepsilon_{i-1}
\]

gives absolute convergence of the relevant series using:

- summability of the monotone term;
- the Lipschitz bound on \(d_i\);
- \(\sum_i\|\varepsilon_i\|<\infty\).

One finite-index detail is omitted: the estimate for \(d_i\) is valid from \(i\ge2\), while the series starts at \(i=1\). The \(i=1\) term is finite and should be separated explicitly.

The countable dense subset argument in `E-composite.md:474` is appropriate. The weak cluster-point identification in `E-composite.md:476` correctly uses:

- strong convergence \(r_{k_n}\to0\);
- weak convergence \(z_{k_n}\rightharpoonup\tilde z\);
- maximal monotonicity of \(F+A\).

The extension of \(z^\infty\) to the null complement of \(\Omega_0\) in `E-composite.md:478` resolves the measurability issue noted in the earlier A review. Separability of \(\mathcal H\) then gives Borel measurability.

## 6. Errors and gaps requiring local fixes

| ID | Location | Status and impact | Required fix |
|---|---|---|---|
| G1 | `E-composite.md:286-292` | **UNJUSTIFIED, local**. The transfer of Lemma 2.5(ii) is asserted to be verbatim, but the transformed coefficient bookkeeping is not fully displayed. | Write the source-to-composite substitution explicitly and state that the proof uses (3.4)–(3.6), the regularization terms, and the quadratic-form lemma. |
| G2 | `E-composite.md:341, 389-393` | **UNDERSTATED, local**. The relation used to bound \(w_k-w_{k-1}\) starts at \(k\ge2\). An explicit finite-horizon bound must handle the initial \(w_0,w_1\) terms separately. | Add an initial contribution involving \(\|w_0-z^\star\|^2\) or \(\|w_1-w_0\|^2\) and bound the first batch separately. This does not change the asymptotic theorem. |
| G3 | `E-composite.md:347` | **UNCLEAR, cosmetic**. Lemma 5.3 cites Lemma 5.5 before Lemma 5.5 is stated. The dependence is not circular, but the order is awkward. | Move the integrability lemma before Lemma 5.3 or state the needed \(L^2\) fact separately. |
| G4 | `E-composite.md:443` | **UNJUSTIFIED, local**. The second Robbins–Siegmund application uses a random remainder \(R_k\) without explicitly verifying its integrability. | Add \(\sum_k\mathbb E R_k<\infty\), using \(\sup_k\mathbb E W_k<\infty\) and \(\sum t_k^\nu/b_k<\infty\). |
| G5 | `E-composite.md:465-468` | **UNJUSTIFIED, local**. The \(d_i\)-estimate is stated for the series beginning at \(i=1\), although the resolvent-step identity gives it only for \(i\ge2\). | Isolate the finite \(i=1\) term. |
| G6 | `E-composite.md:410-412` | **UNCLEAR, cosmetic**. Several almost-sure sums omit their lower index. | Write \(k\ge k_\ast\) or state once that finitely many initial terms are omitted. |
| G7 | `E-composite.md:502-504` | **OVERSTATED, local to the side remark**. The \(q\le1\) necessity statement is inherited from the lower-bound class in B; it is not an every-instance lower bound proved specifically for Algorithm 3.1. | Keep the qualification already indicated by the `GAP` at line 504 and avoid presenting it as a complete sharpness theorem for the composite algorithm. |

The \(q>1\) upper-bound theorem itself does not depend on G7.

## Verdict

The Fast RFB energy identity, the two error-entry structure, the monotonicity steps, the ghost-point conditional-expectation argument, the \(k^{-3/2}\) anchor correction, the Robbins–Siegmund recursion, and the almost-sure weak-convergence mechanism are all analytically sound. The missing pieces are finite-index initialization, a few integrability and indexing statements, and a more self-contained presentation of the transferred deterministic lemmas.

**Final verdict: the composite \(q>1\) theorem is established modulo minor fixes.**

