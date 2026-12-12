## Issues

- **[gap] Location: Lemma 9(ii), lines 288–292.**  
  The residual extraction and the lower bound \(P_k\ge e_\alpha k^2\lVert d_k^0\rVert^2\) are correct after applying the three-square representation to the predicted state \((\tilde x_k,x_{k-1},Vx_{k-1})\). However, the proof does not explicitly state why \(P_k\ge0\) and why the triangle inequality can be applied to \(\sqrt{P_k}\). This follows from Lemma 1(ii) and \(d_{\alpha,\lambda}>0\), but it should be cited explicitly.

  **Fix:** Add: “By Lemma 1(ii), \(P_k\) is a sum of nonnegative quadratic terms, hence \(P_k\ge0\). Applying the triangle inequality to the three square-root-controlled components gives \(sk\lVert Vx_{k-1}\rVert\le C_{\alpha,\lambda}\sqrt{P_k}\).”

- **[gap] Location: Lemma 9(iii), line 292.**  
  The conditional expectation is taken with respect to \(\mathcal F_{k-1}\), although Lemma 4 first gives a pathwise inequality involving \(\mathcal E_{\lambda,k}\), \(\Phi_k\), and \(Q_k\). The proof should explicitly note that \(\Phi_k\le0\) is pathwise and that \(P_{k+1}\) is \(\mathcal F_k\)-measurable, so the tower/conditional-expectation step is legitimate.

  **Fix:** Write
  \[
  P_{k+1}\le \mathcal E_{\lambda,k} + e_\alpha k^2Q_k
  \]
  pathwise for \(k\ge k(\lambda)\), then condition on \(\mathcal F_{k-1}\) and use
  \[
  \mathbb E[\mathcal E_{\lambda,k}\mid\mathcal F_{k-1}]
  =P_k+\kappa_{k-1}\sigma_{k-1}^2.
  \]

- **[minor] Location: Lemma 10, lines 294–296.**  
  The claimed uniformity in \(s\in(0,1]\) is plausible, but the proof compresses the initial-segment estimate into “coefficients absolute value at most 1” without displaying the actual coefficients. Since the uniformity in \(s\) is used critically in Corollary 14, this should be made explicit.

  **Fix:** Display the one-step coefficient bound, or state a finite-dimensional norm estimate
  \[
  \mathbb E\|x_{j+1}-x^\star\|^2
  \le C_j\bigl(D^2+\|x_1-x_0\|^2+\sigma^2\bigr),
  \qquad 1\le j\le k_0,
  \]
  where \(C_j\) is independent of \(s\), and then bound \(P_{k_0}\) from its three-square form.

- **[error] Location: Theorem 11 proof, lines 308–313.**  
  The algebra is correct, but the notation \(m(s)\) is used in a way that hides the endpoint issue. For \(s<3/4\), the coefficient is \(s/(1-s)\); for \(s\ge3/4\), the bound is \(4s\). At \(s=3/4\), both equal \(3\), so the piecewise definition is consistent. The proof should state this explicitly because the displayed line says “same expression with \(s/(1-s)\) replaced by \(4s\rho'\le4s\)” and then immediately uses \(m(s)\).

  **Fix:** Add the explicit identity
  \[
  m(s)=
  \begin{cases}
  s/(1-s),&s<3/4,\\
  4s,&s\ge3/4,
  \end{cases}
  \qquad m(3/4)=3.
  \]

- **[error] Location: Theorem 11 statement and proof, lines 302–319.**  
  The statement is correct, but the proof’s summation notation \(\sum_{k<K}k^2\le K^3/3\) suppresses the lower limit \(k_0\). This is harmless for an upper bound, but the boundary terms and the dependence on \(k_0\) should be stated clearly. The absence of a \(k_0\)-dependent term is valid only because the sum is bounded above by the full sum from \(1\) to \(K-1\).

  **Fix:** Write
  \[
  \sum_{k=k_0}^{K-1}k^2\le \sum_{k=1}^{K-1}k^2\le K^3/3,
  \]
  and state that the omitted lower-order contribution is absorbed by this upper bound.

- **[minor] Location: Remark 11.1, line 321.**  
  The minimization formula is correct:
  \[
  \min_{u>0}\left(Au^{-2}+Bu\right)
  =\frac{3}{2^{2/3}}A^{1/3}B^{2/3}.
  \]
  The conclusion “this upper bound cannot tend to zero” requires \(A>0\) and \(B>0\). If \(\sigma=0\), then \(B=0\) and the argument does not apply. The remark says “when \(\mathbb EP_{k_0}\) has a positive lower bound,” but should also state the required nonzero-noise condition.

  **Fix:** Replace the final sentence by: “If \(\inf_K\mathbb EP_{k_0}>0\) and \(\sigma>0\), then the minimized displayed upper bound is bounded below by a positive constant; this concerns the bound only, not the algorithm’s actual residual.”

- **[minor] Location: Remark 11.1, line 321.**  
  The phrase “no boundary term” is accurate for the displayed Theorem 11 bound after the direct \(P_K\) summation, but the initial energy \(\mathbb EP_{k_0}\) remains a finite initial-segment contribution. The remark should distinguish “no explicit terminal/boundary noise term” from “no initial term.”

  **Fix:** Say “there is no explicit terminal boundary-noise term; the initial contribution remains through \(\mathbb EP_{k_0}\).”

- **[minor] Location: Lemma 12, lines 329–341.**  
  The exact expansion is correct. All terms are accounted for once: the \(\langle\Xi_k,\delta_{k-1}\rangle\) coefficient is \(2s^2(1-\rho')\), and the \(\|\delta_{k-1}\|^2\) coefficient is \(s^2(1-2\rho')\). The inequality also follows from cocoercivity, the \(2\)-Lipschitz property of \(V\), \(1-\rho'\ge0\), and conditional centering. The only issue is that the proof describes “six/four/two terms” without displaying the intermediate expansion, making verification unnecessarily difficult.

  **Fix:** Include the intermediate expansion or state explicitly that the three groups arise from \(s^2\|u_k\|^2\), \(-2s\langle d_k,W_k\rangle\), and \(-2s\langle d_k,\delta_{k-1}\rangle\), respectively.

- **[gap] Location: Remark 12.1, line 343.**  
  The general nonexpansive estimate is correct, but the subsequent statement that energy absorption “will make \(\mathbb EP_K\) grow to \(K^4\) order” is not proved in Part II. It is a heuristic order calculation, not a theorem.

  **Fix:** Mark this sentence as a heuristic or remove it. A rigorous version would require an explicit Young inequality, a resulting recursion, and a summation showing the claimed \(K^4\) order.

- **[minor] Location: Theorem 13, lines 349–365.**  
  The bias estimate
  \[
  \left\|\mathbb E[\Xi_k\mid\mathcal F_{k-1}]\right\|
  \le \frac M2s^2\rho'^2\sigma'^2
  \]
  and both Young inequalities have the stated constants. The proof should explicitly identify the Taylor expansion point as \(\tilde x_k\), use \(\mathbb E[\xi\mid\mathcal F_{k-1}]=0\), and note \(\xi=s\rho'\delta_{k-1}\).

  **Fix:** Add the one-line derivation
  \[
  \Xi_k=V(\tilde x_k+\xi)-V(\tilde x_k)
  =V'(\tilde x_k)\xi+R_k,\qquad
  \|R_k\|\le \frac M2\|\xi\|^2,
  \]
  followed by conditional expectation.

- **[minor] Location: Theorem 13, lines 368–371.**  
  The recursion and maximum argument are correct. Since \(a_k,b'_k\ge0\), summing the recursion to the index attaining \(q\) gives
  \[
  q\le p_{k_0}+A+B\sqrt q.
  \]
  Solving the quadratic inequality yields
  \[
  q\le 2(p_{k_0}+A)+2B^2.
  \]
  No constant error was found.

  **Fix:** State explicitly that \(a_k,b'_k\ge0\), so the inequality may be summed up to the maximizing index.

- **[error] Location: Corollary 14, lines 373–379.**  
  The displayed leading coefficient is correct, and the powers
  \[
  (s^2K) \mapsto K^{-1/2},\qquad
  (s^2K^2)^{-1}\mapsto K^{-1/2}
  \]
  are correct for \(s=s_0K^{-3/4}\). However, the \(O(K^{-3/4})\) remainder is not uniform in \(M\), \(\sigma\), and the initial data unless those quantities are fixed independently of \(K\). The corollary should state the parameter dependence of the \(O(\cdot)\) constant.

  **Fix:** Write \(O_{\alpha,\lambda,M,\sigma,D,x_1-x_0}(K^{-3/4})\), or state that all problem parameters except \(K\) and \(s\) are fixed.

- **[error] Location: Section 16, SKM row, lines 385–391.**  
  The algebraic exponent table is correct if one squares the Bravo–Cominetti first-moment bound
  \[
  \mathbb E\|x_{K-1}-Tx_{K-1}\|
  \lesssim (sK)^{-1/2}+sK^{1/2}.
  \]
  However, Bravo–Cominetti Theorem 4.1 is proved under their assumptions (H1), (H4), and (BVAR), including their bounded-range or summability condition (H4). N1 alone does not automatically imply H4. Therefore the phrase “under the same assumptions” is too strong.

  **Fix:** Replace it by: “Under the intersection of Assumption S, N1, and Bravo–Cominetti’s H1/H4/BVAR conditions, the cited last-iterate bounds are \(K^{-1/6}\) for SKM and \(K^{-1/4}\) for SFKM.”

- **[error] Location: Section 16, lines 387–391.**  
  The claim that the “best known last-iterate bounds” are \(K^{-1/6}\) versus \(K^{-1/4}\) is not justified by the two cited results alone. The comparison establishes only that the present bound improves the cited Bravo–Cominetti bound under the common assumptions. “Best known” requires a broader literature search.

  **Fix:** Replace “the best known last-iterate bounds” with “the bounds obtained here and in Bravo–Cominetti Theorem 4.1 are \(K^{-1/4}\) and \(K^{-1/6}\), respectively.”

- **[gap] Location: Section 16, lines 387–391.**  
  The table labels the SKM random term as \(K^{1-2b}\) after squaring the first-moment bound. This is correct only after using \((a+b)^2\le2a^2+2b^2\); the cross term has order \(K^{1/2- b/2}\) and is dominated by the larger of the two squared terms at the optimized exponent, but this should be stated.

  **Fix:** Add “The table records the two squared contributions; the cross term is controlled by \(2ab\le a^2+b^2\).”

- **[minor] Location: Section 16, line 398.**  
  The Yang et al. comparison is outside the requested source set and is not justified in this note. It should either be cited precisely or removed from the review-facing comparison.

  **Fix:** Add the exact paper/theorem citation and assumptions, or delete item 4 from the “读法” list.

## Overall verdict

- **Theorem 11:** **Correct after minor clarification.** The predicted-energy construction, the \(\kappa_{k-1}\) combination with Lemma 5, the bound \(k(1-\rho_{k-1})\le\alpha/2\), and the resulting \(K\)-dependent estimate are analytically consistent. The proof should make the conditional-expectation step and the endpoint \(s=3/4\) explicit. Remark 11.1 must add the condition \(\sigma>0\) to its nonvanishing-upper-bound statement.

- **Theorem 13:** **Correct under Assumption S.** The Taylor bias estimate, both Young inequalities, the recursion, the maximum argument, and the constants in the displayed bound check out. The only needed changes concern explicit justification of the Taylor expansion and parameter dependence of big-\(O\) terms.

- **Corollary 14:** **Correct, conditional on Lemma 10’s uniform-in-\(s\) bound.** The powers of \(K\) and the \(O(K^{-1/4})\) RMS rate are correct. State explicitly which parameters are held fixed in the \(O(K^{-3/4})\) remainder.

**Core point: Part II’s main estimates are mathematically sound, but the claims about nonvanishing bounds and “best known” rates need narrower assumptions and wording.**