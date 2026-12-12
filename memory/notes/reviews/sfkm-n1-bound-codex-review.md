## Issues

- **[error] Location: Remark 4.1; Boț–Nguyen (3.1).** The note’s coefficient is correct: combining (B.1) with the page-26 update identity gives the coefficient \(e_\alpha s^2k^2\) on \(\lVert u_k\rVert^2\) before applying cocoercivity. Applying \(2\langle d_k,u_k\rangle\ge \theta^{-1}\lVert u_k\rVert^2\) then gives \(e_\alpha s(s-\theta^{-1})k^2\), which is \(e_\alpha s(s-1)k^2\) when \(\theta=1\). The coefficient printed in BN (3.1) is twice this value. **Fix:** identify BN (3.1) as an apparent factor-two misprint and retain the derivation from (B.1); say the downstream sign argument survives with the corrected, still nonpositive coefficient.

- **[minor] Location: Theorem 6, definition of \(M(s)\).** At \(s=3/4\), both conditions \(m(s)=s/(1-s)\) and \(m(s)=4s\) hold, so the piecewise definition assigns two possible values. Either value gives a valid boundary bound, but the definition is not single-valued as written. **Fix:** define \(M(s)=1/(1-s)\) for \(0<s<3/4\) and \(M(s)=3\) for \(3/4\le s\le1\).

- **[minor] Location: Corollary 7 proof.** The proof uses \(\mu_k^+\) without defining it. **Fix:** define \(\mu_k^+=\max\{\mu_k,0\}\); then the stated \(O(k^{2-q})\) summability argument applies.

- **[minor] Location: Proposition 8, concluding sentence at line 236.** The \(\Theta(\sigma\sqrt K)\) statement requires \(\sigma>0\). The proposition’s lower bound and Theorem 6’s upper bound establish this order when the variance is positive; at \(\sigma=0\), the \(\Theta\) notation does not apply. **Fix:** state the order claim for \(\sigma>0\).

- **[gap] Location: Section 9.** The frozen-coefficient roots and noise cancellation motivate the boundedness conjecture, but they do not establish stability for the nonautonomous recursion or the claimed \(O(s\sigma^2/(1-s))\) bound. The note already labels this as unproved. **Fix:** keep it explicitly heuristic until a nonautonomous stability or Lyapunov argument proves the bound.

## Overall Verdict

Lemmas 1–5 check out analytically under the stated filtration and oracle assumptions. In particular, Lemma 4’s extension of BN identity (B.1) is valid: (B.1) follows algebraically from the update, so arbitrary stored values \(p\) and \(v\) are allowed whenever they satisfy that update. BN Lemma 3.2 also applies to arbitrary vector pairs once \(k\ge k(\lambda)\): its proof reduces the claim to a coefficient-only quadratic-form condition and Lemma A.4.

Theorem 6’s accumulation, regrouping, and constants are valid; define \(M(3/4)\) explicitly to remove the ambiguity. Corollary 7’s \(q>3\) condition is a sufficient summability condition, and its conclusion follows after defining \(\mu_k^+\). Proposition 8’s recursion, independence argument, and liminf constant are correct; its \(\Theta\) consequence holds for \(\sigma>0\). **Thus Theorem 6 is correct once the tie case is specified, and Proposition 8 is correct as stated.** This review was analytical only; no numerical experiments or scripts were run.

