# Referee report

I read [`BRIEF.md`](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/overnight-20261029/BRIEF.md:13) and [`A-main-theorem.md`](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/overnight-20261029/A-main-theorem.md:1), and compared the deterministic part with Section 4 of [`fast_ogda.txt`](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt:1553). No simulation was used and no file was modified.

## Status summary

| Claim | Referee assessment |
|---|---|
| Exact energy identity, Lemma 3.1 | Correct |
| Inexact one-step inequality, Lemma 3.2 | Correct after the stated substitutions |
| “Only two direct error entry points” | Correct with a qualification |
| Weighted STORM contraction, Lemma 4.2 | Correct |
| Re-injection control and Lemma 5.1 | Correct asymptotically |
| Proposition 5.3 | Correct in substance; some bookkeeping is compressed |
| Expected \(O(k^{-2})\) residual rate | Follows after repairing the finite-horizon initialization bound |
| Almost-sure \(o(1/k)\) residual and weak convergence | Follows after the same local repair and minor indexing/measurability edits |
| Overall threshold \(q>1\) | **Established modulo minor fixes** |

## 1. Energy identity and inexact one-step inequality

The deterministic recursion

\[
2t_k\Delta_k
=
2k\Delta_{k-1}-\alpha s v_k-2sk(v_k-v_{k-1})
\]

in (2.4) is algebraically correct for the stochastic algorithm. It follows directly from (2.1)–(2.3). Therefore, replacing \(V(\bar z^k)\) by \(v_k\) in the deterministic energy calculation is legitimate.

The exact identity in Lemma 3.1, equation (3.1), is consistent with the source identity (89) in `fast_ogda.txt` and with the re-derived increment formula for \(u_\lambda^{k+1}-u_\lambda^k\). I found no sign or coefficient error in this identity.

The key monotonicity step in Lemma 3.2 is also valid. Since

\[
\left\langle \Delta_k,V(z^{k+1})-V(z^k)\right\rangle\ge 0,
\]

one obtains

\[
-\langle \Delta_k,v_k-v_{k-1}\rangle
\le
\left\langle \Delta_k,
[V(z^{k+1})-v_k]-[V(z^k)-v_{k-1}]
\right\rangle .
\]

Using

\[
V(z^{k+1})-v_k=d_{k+1}-\varepsilon_k,
\qquad
V(z^k)-v_{k-1}=d_k-\varepsilon_{k-1},
\]

gives exactly the error difference \(\varepsilon_k-\varepsilon_{k-1}\) in (3.5).

Thus equation (3.2) does contain the two direct error terms

\[
\mathrm{E1}
=
-2\lambda(\alpha-2)s
\langle \bar z^k-z^\star,\varepsilon_k\rangle,
\]

and

\[
\mathrm{E2}
=
-2(2-\gamma)skt_k
\langle \Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle .
\]

The coefficient of E1 is \(O(1)\), while the coefficient of E2 is \(O(k^2)\). This part of the structural claim is correct.

There is one qualification. The statement in [`A-main-theorem.md:143`] that “no quadratic term in \(\varepsilon\) appears” is correct only for the **raw one-step inequality (3.2)**. After substituting the decomposition of \(\Delta_k\), taking conditional expectations, and applying Young’s inequality, quadratic terms in \(\varepsilon_{k-1}\) do appear indirectly and are absorbed by the weighted STORM dissipation. The manuscript should state “no standalone quadratic estimator-error term appears in (3.2)” to avoid overstating the claim.

The three Lipschitz estimates in (3.5)–(3.6) are valid. In particular, the proof uses only

\[
\|d_{k+1}\|
\le sL\|v_k-v_{k-1}\|,
\qquad
\|d_k\|
\le sL\|v_{k-1}-v_{k-2}\|,
\]

which follow from the actual step \(z^{k+1}-\bar z^k\) and the previous step \(z^k-\bar z^{k-1}\). No unsupported Lipschitz estimate between \(\bar z^k\) and \(\bar z^{k-1}\) is used in Lemma 3.2.

The lower bound in Lemma 3.3 is also valid, provided \(L>0\) is stated explicitly. The proof uses

\[
s^3L\|v_{k-1}-v_{k-2}\|^2
\ge \frac{s}{L}\|d_k\|^2,
\]

which divides by \(L\). The deterministic source assumes \(L>0\), but the stochastic theorem’s Assumption A1 should repeat this explicitly.

## 2. Weighted STORM recursion

Lemma 4.1 is correct. Conditional on \(\mathcal F_k\), \(m_k\) has zero mean, and

\[
\mathbb E_k\|\varepsilon_k\|^2
=
(1-\gamma_k)^2\|\varepsilon_{k-1}\|^2
+
\mathbb E_k\|m_k\|^2 .
\]

The variance estimate in (4.1) follows from the stated batch assumptions.

Lemma 4.2 is analytically correct. Writing \(x=1/t_k\),

\[
(1-cx)^2-(1-x)^{2+\nu}
\le
-(2c-2-\nu)x+c^2x^2 .
\]

With

\[
\kappa=c-1-\frac{\nu}{2}>0
\]

and \(t_k\ge c^2/\kappa\), the right-hand side is at most \(-\kappa x\). Therefore,

\[
t_k^{2+\nu}(1-\gamma_k)^2-t_{k-1}^{2+\nu}
\le
-\kappa t_k^{1+\nu}.
\]

The required choice of \(\nu\) is available for every \(q>1\) and \(c>1\), because one can choose

\[
0<\nu<\min\{q-1,2(c-1)\}.
\]

The predictable cross terms in Lemma 5.2 are also computed correctly. From the error recursion and

\[
\Delta_k=P_k-s\theta_km_k,
\]

one obtains

\[
\mathbb E_k(\mathrm{E2})
=
2(2-\gamma)sc\,k
\langle P_k,\varepsilon_{k-1}\rangle
+
2(2-\gamma)s^2\theta_kkt_k\,
\mathbb E_k\|m_k\|^2 .
\]

The first term is \(O(\|P_k\|\|\varepsilon_{k-1}\|k)\), and Lemma 5.1 gives \(k\|P_k\|^2\lesssim W_k\). Young’s inequality with weight \(t_k^{1+\nu}\) therefore produces

\[
C\,t_k^{-1-\nu}W_k
+
\frac{\kappa}{4}t_k^{1+\nu}
\|\varepsilon_{k-1}\|^2.
\]

The same argument applies to E1. This absorption is valid.

## 3. Re-injection term and Lemma 5.1

The re-injection estimate is correctly scaled. From (4.1),

\[
t_k^{2+\nu}\mathbb E_k\|m_k\|^2
\lesssim
\sigma^2\frac{t_k^\nu}{b_k}
+
L_\Delta^2
\frac{t_k^\nu}{b_k}
\left(t_k^2\|\bar z^k-\bar z^{k-1}\|^2\right).
\]

Lemma 5.1 supplies

\[
t_k^2\|\bar z^k-\bar z^{k-1}\|^2
\le C_\Delta W_k,
\]

so the re-injection contributes

\[
C_8L_\Delta^2\frac{t_k^\nu}{b_k}W_k
\]

to the Robbins–Siegmund coefficient. The summability condition is therefore

\[
\sum_k\frac{t_k^\nu}{b_k}<\infty,
\]

which holds when \(q>1+\nu\). Since \(\nu\) can be chosen arbitrarily small under \(q>1\), this gives the claimed threshold.

The state bounds in Lemma 5.1 are valid for \(k\ge k_\ast\). The proof correctly uses the nonnegative lower bound on \(F_\lambda^k\), then controls \(z^k-z^\star\), \(\Delta_{k-1}\), \(v_{k-1}\), \(\bar z^k-z^k\), \(\bar z^k-\bar z^{k-1}\), and \(P_k\).

One local defect occurs in Lemma 5.4, equation (5.8), and its proof at [`A-main-theorem.md:240`]. The estimate

\[
\|\bar z^k-\bar z^{k-1}\|^2
\le
2\|\bar z^k-z^k\|^2
+
2s^2\|v_{k-1}-v_{k-2}\|^2
\]

uses the relation

\[
z^k-\bar z^{k-1}
=
-s\theta_{k-1}(v_{k-1}-v_{k-2}),
\]

which is valid for \(k\ge2\), but not for \(k=1\), because \(v_{-1}\) is undefined and \(\bar z^0\) is an independently specified initial point.

This matters because \(\mathbb E_1\|m_1\|^2\) contains

\[
\frac{L_\Delta^2}{b_1}
\|\bar z^1-\bar z^0\|^2.
\]

The stated finite-horizon bound in (5.8) does not include a direct \(\|\bar z^0-z^\star\|^2\) contribution. In particular, when \(L=0\) but \(L_\Delta>0\), the term \(L^2\|\bar z^0-z^\star\|^2\) vanishes even though the first re-injection term can still depend on \(\bar z^0\).

**Fix:** handle \(k=1\) separately and add an initial term proportional to \(\|\bar z^0-z^\star\|^2\) to \(N_1\) and the right-hand side of (5.8). This changes only the finite constant and does not affect the asymptotic threshold.

## 4. Proposition 5.3 and Robbins–Siegmund

The recursion in Proposition 5.3 is correct in substance:

\[
\mathbb E_kW_{k+1}
\le
(1+a_k)W_k-\mathcal V_k+r_k,
\]

with

\[
a_k
=
C_6t_k^{-1-\nu}
+
C_8L_\Delta^2\frac{t_k^\nu}{b_k},
\qquad
r_k
=
C_7\sigma^2\frac{t_k^\nu}{b_k}.
\]

The coefficient comparisons for the auxiliary terms are valid:

\[
B_1t_{k+1}^2
\le
\frac14(2-\gamma)(1-2sL)s^2(k+1)^2,
\]

\[
B_2t_{k+1}
\le
\frac12(1-\delta_0)|\omega_2|k,
\]

and

\[
B_3t_{k+1}
\le
\frac18(1-\delta_0)s^2|\omega_4|k.
\]

The proof is compressed at [`A-main-theorem.md:224-235`], because it does not display the three auxiliary-term inequalities separately before collecting them. This is a presentation gap, not a mathematical obstruction; the needed comparisons are stated and the constants \(B_1,B_2,B_3\) are chosen consistently.

A positive point is that the pathwise summability of the realized quantities comes from the old auxiliary terms

\[
B_1t_k^2\|v_{k-1}-v_{k-2}\|^2,\quad
B_2t_k\|\Delta_{k-1}\|^2,\quad
B_3t_k\|v_{k-1}\|^2
\]

inside \(\mathcal V_k\). The conditional-expectation terms alone would not yield realized pathwise summability, but the added old-state terms do.

Once the finite-horizon initialization is corrected, the Robbins–Siegmund step is valid. The first application gives boundedness of \(W_k\) and summability of \(\mathcal V_k\). The second application to

\[
X_k=t_{k-1}^{2+\nu}\|\varepsilon_{k-1}\|^2
\]

is also valid because the random remainder \(R_k\) is almost surely summable after \(W_k\) is known to be bounded.

The derivation of

\[
k^{1+\nu/2}\|\varepsilon_k\|\to0
\]

is correct. The argument that a convergent nonnegative sequence \(X_k\) with \(\sum_kX_k/t_k<\infty\) must have limit zero is valid because \(\sum_k1/t_k=\infty\).

The almost-sure \(o(1/k)\) residual conclusions then follow from the identity relating \(E_\lambda^k\), \(\hat p_k\), and \(\hat h_k\). I found no substantive error in Steps 2–5 of the proof of Theorem 6.1(c).

The weak-convergence argument in Theorem 6.1(d) is also valid. The distance-limit argument uses a countable dense subset of \(Z\), the weak cluster-point argument uses monotonicity and continuity of \(V\), and Opial’s lemma applies pathwise.

There is one minor measurability omission at [`A-main-theorem.md:311`]: \(z^\infty\) is defined on the full-probability event \(\Omega_0\), but the extension to \(\Omega\setminus\Omega_0\) is not stated. Define \(z^\infty\) arbitrarily on that null set. Separability then gives Borel measurability through Pettis’ theorem.

The sums in (6.3) and Theorem 6.1(b) are written as \(\sum_k\) although some displayed terms would involve \(v_{-1}\) if interpreted from \(k=1\). They should be written with lower limits \(k\ge k_\ast\), or with a sentence stating that finitely many initial terms are omitted. This is a notation/indexing defect only.

## 5. Additional local issue outside the main chain

Corollary 7.1, equation (7.1), contains an incorrect displayed comparison:

\[
\frac{M}{t_k^{1+q}}
\le
\frac{M}{b_0}\frac{1}{t_kb_k}
\frac{b_k}{b_0t_k^q}.
\]

The right-hand side simplifies to \(M/(b_0^2t_k^{1+q})\), so the inequality is not valid for arbitrary \(b_0>0\). The claimed order \(O(1/(k b_k))\) is still true because \(b_k\asymp b_0t_k^q\), but the displayed inequality should be replaced by a correct two-sided comparison. This side-result error does not affect Theorem 6.1.

There is also a harmless notation collision between the energy parameter \(\gamma\) and the STORM weight \(\gamma_k\), especially in Sections 3–5. Renaming the energy parameter would improve readability.

## Verdict

The core proof mechanism is valid: Lemma 3.2 produces an \(O(1)\)-weighted anchor error and a \(k^2\)-weighted estimator-difference error; Lemma 4.2 supplies the weighted STORM contraction; Lemma 5.1 controls the re-injection term; Proposition 5.3 yields a summable Robbins–Siegmund recursion; and the almost-sure residual and weak-convergence arguments then go through.

The theorem is therefore **established modulo minor fixes**, chiefly the \(k=1\) finite-horizon initialization in Lemma 5.4, the corresponding missing dependence on \(\|\bar z^0-z^\star\|^2\), lower summation indices, and the null-set measurability extension. After those edits, the claimed threshold \(q>1\) is supported by the presented argument.

