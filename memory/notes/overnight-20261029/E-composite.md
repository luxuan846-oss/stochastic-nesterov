# E. Composite extension: Fast Reflected Forward–Backward with mini-batch STORM for $0\in F(z)+A(z)$

Date: 2026-10-29. Task E of the overnight run. **Revised 2026-10-29:** minor fixes G1–G7 of `E-codex-review.md` applied (G1 Lemma 4.5 written out; G2 §5 "Initial steps"; G3 integrability moved to Lemma 3.5; G4 (c) Step 1; G5 (d) Step 1; G6 summation indices in (b); G7 Remark 8.2). Pre-revision copy: none kept in the repo. Theory only; no simulation was run. Every unproved step is marked **GAP:**. Results of `A-main-theorem.md` are cited as "A, Lemma 4.2" etc.

**Sources read in full text.**
- Fast FB: R.I. Boţ, D.-K. Nguyen, C. Zong, *Fast Forward-Backward splitting for monotone inclusions with a convergence rate of the tangent residual of $o(1/k)$*, arXiv:2312.12175v1 (19 Dec 2023; the only arXiv version, checked on the abstract page). PDF `temp/fastfb/fb/2312.12175v1.pdf`, text `temp/fastfb/fb/fastfb.txt`. Journal version: Numer. Math. 158(5) (2026) 1757–1807 (key `bot2026fastfb`). Its numbering was not checked against arXiv v1.
- Fast RFB: R.I. Boţ, D.-K. Nguyen, C. Zong, *Fast Reflected Forward-Backward algorithm: achieving fast convergence rates for convex optimization with linear cone constraints*, arXiv:2412.11505v2 (16 Oct 2025). PDF `temp/fastfb/rfb/2412.11505v2.pdf`, text `temp/fastfb/rfb/fastrfb.txt`. Journal version: J. Sci. Comput. 105(3) (2025) Art. 73 (key `bot2025fastrfb`). Its numbering was not checked against arXiv v2. **All Fast RFB numbers below are arXiv v2 numbers; "l." refers to `fastrfb.txt`.**
- fOGDA-VI: M. Sedlmayer, D.-K. Nguyen, R.I. Boţ, arXiv:2307.11281v1. Only the arXiv abstract was read.
- Local: `BRIEF.md`, `A-main-theorem.md`, `A-check.md`, `A-codex-review.md`, `B-lower-bound.md` (status table), Lee–Kim `temp/leekim/leekim.txt` (§2, l.163–217).

The two PDFs were downloaded into the new empty directories `temp/fastfb/fb/` and `temp/fastfb/rfb/`. Each was converted with `pdftotext` run from the repository root. Nothing in these directories was executed.

## 0. Status table

| # | Claim | Status | Where | Conditions |
|---|---|---|---|---|
| T1 | Fast FB (`bot2026fastfb`) covers monotone $L$-Lipschitz $F$ | NO. It assumes $C$ $\beta$-cocoercive. Cocoercivity at $(z_{k+1},z_k)$ is used in (A.14). It produces the $k^2$-weighted coefficient $\omega_k$ of (2.10), which is negative for $\beta=0$. | §1.1 | source read |
| T2 | Fast RFB (`bot2025fastrfb`) covers: $F$ monotone $L$-Lipschitz; $A$ maximally monotone; tangent residual $o(1/k)$; weak convergence; one $F$-evaluation per iteration at an $\mathcal F_k$-measurable point | YES. Selected as template. | §1.2, §2 | source read |
| 1 | The Fast RFB energy identity (Lemma 2.4, (2.10)) holds verbatim for the stochastic iterates | PROVED; re-derived by hand | Lemma 4.2 | $k\ge1$ |
| 2 | Inexact one-step inequality (inexact Fast RFB Lemma 2.5(i)) | PROVED | Lemma 4.3 | $k\ge2$, $0\le\lambda\le\alpha-1$, $1<\tau<2$, $\rho\ge1$, $sL\le1$ |
| 3 | The estimator error enters only through two terms. (E1): weight $O(1)$, full error $\varepsilon_k$, paired with $z_{k+1}-z^\star$. (E2): weight $2st_k\beta_k\asymp k^2$, difference $\varepsilon_k-\varepsilon_{k-1}$, paired with $\Delta_k$. Monotonicity of $F+A$ is used at $(z_{k+1},z^\star)$ and at $(z_{k+1},z_k)$. | PROVED | Lemma 4.3, Remark 4.4 | same |
| 4 | Lower bound (Lemma 2.5(ii)) and parameter window (Lemma 2.6) transfer | PROVED. Lemma 4.5 is written out with the dictionary, the coefficient check of the decomposition of $E_k$, and the two quadratic groups; the discriminant computation of Lemma 4.6 was re-checked. | Lemmas 4.5–4.6 | $sL\le\frac12$, $k\ge2$ |
| 5 | Ghost point: the resolvent output is $s$-Lipschitz in the STORM innovation. This controls the dependence of $z_{k+1}$ and $\zeta_{k+1}$ on the estimator. | PROVED | Lemma 3.4 | |
| 6 | Conditional expectations of (E1), (E2) | PROVED. These are inequalities, with one extra cross term $\beta_k\lVert\varepsilon_{k-1}\rVert\,\lVert m_k\rVert$ compared with A. | Lemma 5.3 | $k\ge k_*$ |
| 7 | Robbins–Siegmund recursion with deterministic summable coefficients | PROVED | Proposition 5.4 | $q>1+\nu$, $c>1+\nu/2$ |
| 8 | (a) $\mathbb E\lVert F(z_k)+\zeta_k\rVert^2=O(1/k^2)$, $\mathbb E\lVert z_k-z_{k-1}\rVert^2=O(1/k^2)$, $\mathbb E\lVert\varepsilon_k\rVert^2=O(k^{-2-\nu})$; expected summabilities | PROVED | Thm 6.1(a) | $q>1$, $c>1$ |
| 9 | (b) a.s. summabilities: $\sum_k\langle z_k-z^\star,F(z_k)+\zeta_k\rangle$, $\sum_k k\lVert F(z_k)+\zeta_k\rVert^2$, $\sum_k k\lVert z_{k+1}-z_k\rVert^2$, $\sum_k\lVert\varepsilon_k\rVert$, etc. | PROVED | Thm 6.1(b) | $q>1$, $c>1$ |
| 10 | (c) $k\lVert F(z_k)+\zeta_k\rVert\to0$, $k\lVert z_k-z_{k-1}\rVert\to0$, $k\,\mathrm{dist}(0,(F+A)(z_k))\to0$ a.s. | PROVED | Thm 6.1(c) | $q>1$, $c>1$ |
| 11 | (d) $z_k\rightharpoonup z^\infty$ a.s., with $z^\infty$ a $\mathrm{zer}(F+A)$-valued random variable | PROVED | Thm 6.1(d) | $\mathcal H$ separable |
| 12 | Explicit constant | PROVED MODULO two items. (i) The thresholds $k_1$, $k_\lambda$, $k_2'$ come from Fast RFB Lemmas 2.5(ii)–2.6; they are defined by explicit polynomial inequalities but were not computed. (ii) Only $\mathbb E W_{k_*}<\infty$ is proved; no explicit finite-horizon bound is given. | Thm 6.1, §5 "Initial steps" | |
| 13 | Sharp estimator rate $\mathbb E\lVert\varepsilon_k\rVert^2=O(1/(k b_k))$ | PROVED (A, Cor. 7.1 verbatim, with the display corrected as in A-check §6a) | Cor. 7.1 | $2c>1+q$ |
| 14 | Does the $q>1$ argument break in the composite case? | NO break found. All four new features are absorbed: non-predictable anchor, nonlinear dependence through the resolvent, Lipschitz correction at the anchor, and the conditional monotone dissipation. | §8.1 | |
| 15 | $q\le1$ | NOT COVERED by this proof. Class-level only: B, Cor 3.4 and Thm 4.2 apply to the subclass $A=0$, so no algorithm with $q\le1$ attains (c) on every instance; (a), (b) not excluded; no every-instance statement for Algorithm 3.1 (Remark 8.2). | Remark 8.2 | |
| 16 | $c\le1$ | NOT COVERED | Remark 8.3 | |

**Best proved threshold: $q>1$ with STORM weight $\gamma_k=c/(k+\alpha)$, $c>1$, the same as A.** The template is Fast RFB. Fast FB is excluded because it needs cocoercivity.

---

## 1. Choice of the deterministic template

### 1.1 Fast FB requires cocoercivity

Fast FB solves $0\in M(z)+C(z)$ with $M$ maximally monotone and $C$ $\beta$-cocoercive, i.e. $\langle C(z)-C(y),z-y\rangle\ge\beta\lVert C(z)-C(y)\rVert^2$ (eq. (1.1) and the paragraph before it, `fastfb.txt` l.66–77; also the abstract, l.16–17). The method has the following parts.
- **Algorithm 2.1, (2.1)** (l.293–301): $y_k=z_k+(1-\frac{\alpha}{k+\alpha})(z_k-z_{k-1})+(1-\frac{\alpha}{2(k+\alpha)})(y_{k-1}-z_k)$, $z_{k+1}=J_{\gamma M}(y_k-\gamma C(z_k))$. The forward operator is evaluated once per iteration, at $z_k$.
- **Resolvent output** (Proposition 2.2, l.311–336): $\xi_{k+1}=\frac1\gamma(y_k-z_{k+1})-C(z_k)\in M(z_{k+1})$.
- **Energy** (2.6) (l.379–405) is built on $\xi_k+C(z_{k-1})$. Lemma 2.4 gives the one-step identity (2.7). The regularization is (2.8). Lemma 2.5 gives (2.9)–(2.11).
- **Step size** (l.569–577): $0<\gamma<\frac{8(\alpha-1)}{5\alpha-2}\beta$.
- **Theorem 2.9** (l.829–845): (i) weak convergence; (ii) $o(1/k)$ for $\lVert z_k-z_{k-1}\rVert$, $\langle z_k-z^\star,\xi_k+C(z_k)\rangle$ and $\lVert\xi_k+C(z_k)\rVert$.

Cocoercivity is used in the proof of Lemma 2.5, Appendix A.2, (A.14) (l.1957–1987), at the pair $(z_{k+1},z_k)$. It produces the dissipation $-2\gamma\beta(\frac{3(\alpha-2)}{4(\alpha-1)}(k+1)+\alpha)(k+1)\lVert C(z_{k+1})-C(z_k)\rVert^2$, which has weight $k^2$. This term is the source of the coefficient $\omega_k$ in (2.9)–(2.10) (l.494–503). That coefficient has leading part $(2\beta-(2-\varepsilon)\gamma)\frac{3(\alpha-2)}{4(\alpha-1)}\gamma(k+1)^2$, and Lemma 2.6(i), (2.12), needs it to be positive.

For $\beta=0$ (merely monotone $C$) the leading part is $-(2-\varepsilon)\frac{3(\alpha-2)}{4(\alpha-1)}\gamma^2(k+1)^2<0$, and the step-size interval $0<\gamma<\frac{8(\alpha-1)}{5\alpha-2}\beta$ is empty. Lipschitz continuity gives only $\lVert C(z_{k+1})-C(z_k)\rVert\le L\lVert z_{k+1}-z_k\rVert$, but the energy dissipates $\lVert z_{k+1}-z_k\rVert^2$ only with weight $k$ (term $2\nu_2k\lVert z_{k+1}-z_k\rVert^2$ in (2.9)).

The evaluation count is not the obstruction: Fast FB evaluates $C$ once per iteration at the $\mathcal F_k$-measurable point $z_k$. **Conclusion: Fast FB does not cover the hypotheses of this task.**

### 1.2 Fast RFB is the template

Fast RFB solves $0\in M(z)+F(z)$ with $M$ maximally monotone and $F$ single-valued, monotone and $L$-Lipschitz (eq. (1.3), l.86–92). Its §1.2 surveys methods for this setting "excluding algorithms that rely on F being cocoercive" (l.119–123). It fits this task for four reasons.
1. The hypotheses are exactly those of the task.
2. $F$ is evaluated once per iteration, at $w_k$ (Algorithm 1). Both $w_k$ and $w_{k-1}$ are $\mathcal F_k$-measurable, so a mini-batch STORM estimator needs two same-sample batch evaluations per iteration, as in BRIEF §4. There is one resolvent evaluation per iteration.
3. The convergence measure is the tangent residual at the resolvent output, $\lVert\xi_k+F(z_k)\rVert$ with $\xi_k\in M(z_k)$ (l.150–151, Theorem 2.9). This is the measure of the task and of Lee–Kim. Lee–Kim define $\mathcal R(z):=\mathrm{dist}(0,F(z)+A(z))$ and use $\mathbb E[\mathcal R(z)^2]$ (`leekim.txt` l.211–217), and $\mathcal R(z_k)\le\lVert\xi_k+F(z_k)\rVert$.
4. The analysis is a Fast-OGDA-type discrete energy. The authors write "In the lines of [9]" (l.582), where [9] is Fast OGDA (FoCM 2025). The proof uses the same two-$\lambda$ device for the $o(1/k)$ rates and the same Attouch-type lemma for the iterates (Lemma A.1 = FoCM Lemma A.5, l.1913–1919), so the architecture of A transfers.

### 1.3 fOGDA-VI is not used

By its arXiv abstract, fOGDA-VI treats monotone variational inequalities ($A=N_C$) with one projection per iteration. It proves $o(1/k)$ for the restricted gap and the natural residual and convergence of the iterates. The task needs general maximally monotone $A$, and Fast RFB contains the case $A=N_C$ (eq. (1.6), l.107–115). No theorem of fOGDA-VI is used below.

---

## 2. The Fast RFB template (arXiv v2)

**Translation of symbols.** Fast RFB writes $(M,\gamma,c,s,\delta,\xi_k)$. Here these are $(A,s,\rho,\tau,\vartheta,\zeta_k)$. The renaming frees $\gamma_k$ and $c$ for the STORM weight (BRIEF §4), $s$ for the step size (BRIEF), $\delta_k$ for the batch noise, and $\xi$ for samples. Iterates carry subscripts as in Fast RFB.

### 2.1 Algorithm and reformulation

**Algorithm 1** (l.389–405). Let $\alpha>2$, $\frac\alpha2<\rho<\alpha-1$ and $0<s<\frac1{2L}$. Given $z_0,y_0,w_0\in\mathcal H$ and $z_1=J_{sA}(y_0-sF(w_0))$, for $k\ge1$:
$$y_k=z_k+\Big(1-\frac{\alpha}{k+\alpha}\Big)(z_k-z_{k-1})+\Big(1-\frac{\rho}{k+\alpha}\Big)(y_{k-1}-z_k),\qquad w_k=z_k+(y_k-y_{k-1}),\qquad z_{k+1}=J_{sA}\big(y_k-sF(w_k)\big).$$

**Proposition 2.1** (l.410–468). For $k\ge0$, $\zeta_{k+1}:=\frac1s(y_k-z_{k+1})-F(w_k)\in A(z_{k+1})$. This is the definition of the resolvent: $p=J_{sA}(x)$ iff $\frac1s(x-p)\in A(p)$.

**Reformulation (2.5)–(2.7)** (l.568–581). Set $v_k:=F(w_{k-1})+\zeta_k$. Then:
- (2.5): $w_k=z_k+\frac{k}{k+\alpha}(z_k-z_{k-1})-\frac{\rho s}{k+\alpha}v_k$ and $z_{k+1}=w_k-s(v_{k+1}-v_k)$;
- (2.6): $\lVert\zeta_{k+1}+F(z_{k+1})-v_{k+1}\rVert=\lVert F(z_{k+1})-F(w_k)\rVert\le sL\lVert v_{k+1}-v_k\rVert$;
- (2.7): $(k+\alpha)(z_{k+1}-z_k)-k(z_k-z_{k-1})=-\rho sv_{k+1}-s(k+\alpha-\rho)(v_{k+1}-v_k)$.

For $A=0$, (2.5) is explicit Fast OGDA (A, (2.1)–(2.3)) with $\frac\alpha2$ replaced by $\rho$ and $\theta_k$ replaced by $1$. So the template has the same parametrization structure as A: a constant step on the difference $v_{k+1}-v_k$, and a step of order $1/k$ on $v_k$ itself.

### 2.2 Energy and the three technical lemmas

**Energy (2.8)–(2.9)** (l.582–594). Let $z^\star\in Z$, $0\le\lambda\le\alpha-1$, $1<\tau<2$, $t_k:=k+\alpha$ and $\beta_k:=(2-\tau)k+2(\alpha-\rho)$. Then
$$u_{\lambda,k}=2\lambda(z_k-z^\star)+2k(z_k-z_{k-1})+\tau sk\,v_k,$$
$$E_{\lambda,k}=\tfrac12\lVert u_{\lambda,k}\rVert^2+2\lambda(\alpha-1-\lambda)\lVert z_k-z^\star\rVert^2+2\lambda s\beta_k\langle z_k-z^\star,v_k\rangle+\tfrac12 s^2\beta_k(\tau k+2\rho)\lVert v_k\rVert^2,$$
and, for $k\ge2$,
$$G_{\lambda,k}=E_{\lambda,k}-2s\beta_k k\langle z_k-z_{k-1},F(z_k)-F(w_{k-1})\rangle+s^3L\beta_k\big(k+\alpha-\rho+\rho sL\sqrt{\beta_k}\big)\lVert v_k-v_{k-1}\rVert^2 .$$

**Lemma 2.4, identity (2.10)** (l.598–609; proof in App. B, (B.1)–(B.9), l.1950–2044). This is an exact one-step identity for $E$. It is derived from (2.7) alone.

**Lemma 2.5** (l.612–643; proof (B.10)–(B.17), l.2050–2262, and l.2263–2405). Constants (2.11):
- $\omega_0=2-\tau$;
- $\omega_1=\omega_0\lambda+\tau(\lambda+1-\alpha)+\tau-2\rho$;
- $\omega_2=2\lambda\alpha+\tau-2\alpha\rho$;
- $\omega_3=2(\lambda+1-\alpha)$;
- $\omega_4=2\tau(1-\rho)$;
- $\omega_5=(\alpha-2)\omega_0$;
- $\omega_6=\alpha-\rho$;
- $\omega_7=(\alpha-1)(2\omega_6-\omega_0)$;
- $\mu_k$, the coefficient of $-s^2\lVert v_{k+1}-v_k\rVert^2$; it has leading term $\omega_0(1-2sL)k^2$.

Part (i) is the one-step inequality. Part (ii), (2.12), is the lower bound.

**Lemma 2.6** (l.647–672; proof (B.18)–(B.20), l.2407–2512). It gives the window (2.13)–(2.14) for $(\tau,\vartheta)$, an open interval $(\underline\lambda,\overline\lambda)\subseteq[0,\frac{\tau\alpha}{4}]$, and the quadratic-form bound (2.15). Part (ii), (2.16), gives $\mu_k\ge0$ eventually.

**Proposition 2.7** (l.676–867) gives the summabilities and the $O(1/k)$ rates. Its proof is a quasi-Fejér argument (Lemma A.2, l.1922–1933) with factor $1+C_0/((k+1)\sqrt{k+1}-C_0)$. The factor comes from the Lipschitz correction at the anchor (B.13).

### 2.3 Main deterministic results

**Theorem 2.8** (l.871–986): $z_k\rightharpoonup$ a point of $\mathrm{Zer}(M+F)$. The proof uses $p_k$ and $q_k$, (2.23)–(2.26), Lemma A.1, Opial's Lemma A.3, and the maximal monotonicity of $M+F$. For the last point the paper cites Bauschke–Combettes Cor. 20.28, Cor. 25.5 and Prop. 20.33 (numbers as cited there, l.981–984; not checked in that book).

**Theorem 2.9** (l.991–1058): $\lVert z_k-z_{k-1}\rVert$, $\lVert\zeta_k+F(z_k)\rVert$, $\langle\zeta_k+F(z_k),z_k-z^\star\rangle$, $r_{\rm tan}(z_k)$ and $r_{\rm fix}(z_k)$ are all $o(1/k)$. The proof uses $h_k$, (2.27).

(Display (1.8), l.160, prints $r_{\rm fix}\le r_{\rm tan}$. The correct inequality carries the step size, $r_{\rm fix}\le s\,r_{\rm tan}$; see Remark 8.4. Fast FB states it with the step size, l.249. This does not affect rates.)

### 2.4 Where the hypotheses enter in Fast RFB

| Step | Location | Hypothesis | Points |
|---|---|---|---|
| exact identity (2.10) | Lemma 2.4, (B.1)–(B.9) | none (algebra from (2.7)) | — |
| anchor term | (B.13) | monotonicity of $M+F$; Lipschitz (2.6) and Young | $(z_{k+1},z^\star)$; $F(z_{k+1})-F(w_k)$ |
| OGDA correction | (B.14) | monotonicity of $M+F$ | $(z_{k+1},z_k)$ |
| Young bounds | (B.15)–(B.16) | Lipschitz (2.6) | $F(z_{k+1})-F(w_k)$, $F(z_k)-F(w_{k-1})$ |
| quadratic form (2.15) | Lemma 2.6(i) | none (real coefficients) | — |
| lower bound (2.12) | Lemma 2.5(ii) | Lipschitz (2.6), $sL\le\frac12$ | $F(z_k)-F(w_{k-1})$ |
| $\mu_k\ge0$ | Lemma 2.6(ii) | $sL<\frac12$ | — |
| weak cluster points | Thm 2.8 | maximal monotonicity of $M+F$ | — |

Fast RFB uses monotonicity at $(z_{k+1},z^\star)$, i.e. at the resolvent output. Fast OGDA uses it at the evaluation point $(\bar z^k,z^\star)$ (A, Lemma 3.2, Step 2). This difference is why Fast RFB pays a Lipschitz correction $F(z_{k+1})-F(w_k)$ at the anchor.

---

## 3. Setting and the stochastic algorithm

**Assumption C1 (operators).** $\mathcal H$ is a real separable Hilbert space. $F:\mathcal H\to\mathcal H$ is monotone and $L$-Lipschitz with $L>0$. $A:\mathcal H\to2^{\mathcal H}$ is maximally monotone, and its resolvent $J_{sA}=(\mathrm{Id}+sA)^{-1}$ is available exactly. $Z:=\mathrm{zer}(F+A)\neq\emptyset$. Recall that $J_{sA}$ is single-valued, has full domain and is nonexpansive (Minty), and that $p=J_{sA}(x)$ iff $\frac1s(x-p)\in A(p)$.

**Assumption C2 (oracle; BRIEF §2 = Lee–Kim Assumptions 2.2–2.4).** There is a stochastic oracle $F(z,\xi)$ with $\mathbb E_\xi F(z,\xi)=F(z)$. With $\delta_\xi(z):=F(z,\xi)-F(z)$, for all $x,y,z$:
$$\mathbb E_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2,\qquad \mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2 .$$
The same sample $\xi$ may be evaluated at several points.

**Assumption C3 (sampling; A, A3).** At iteration $k\ge0$ a batch $\mathcal B_k$ of $b_k$ i.i.d. samples is drawn independently of $\mathcal F_k:=\sigma(\mathcal B_0,\dots,\mathcal B_{k-1})$; $\mathcal F_0$ is trivial. Set $\widehat F_k(z):=b_k^{-1}\sum_{\xi\in\mathcal B_k}F(z,\xi)$ and $\delta_k:=\widehat F_k-F$. The schedule is $b_k=\lceil b_0(k+\alpha)^q\rceil\ge\max\{1,b_0(k+\alpha)^q\}$.

**Notation.**
$$t_k:=k+\alpha,\quad \gamma_k:=\frac{c}{t_k},\quad \Delta_k:=z_{k+1}-z_k,\quad \beta_k:=(2-\tau)k+2(\alpha-\rho)=\omega_0k+2\omega_6,\quad \kappa:=c-1-\tfrac\nu2 .$$
Since $2-\tau<1$ and $2(\alpha-\rho)<\alpha$, we have $0<\beta_k<t_k$.

**Algorithm 3.1 (Fast RFB with mini-batch STORM).** Input: $\alpha>2$, $\frac\alpha2<\rho<\alpha-1$, $0<s<\frac1{2L}$, $c>0$, $b_0>0$, $q\ge0$, and deterministic $z_0,y_0,w_0\in\mathcal H$.

*Iteration $0$.* Draw $\mathcal B_0$. Set $g_0:=\widehat F_0(w_0)$, $z_1:=J_{sA}(y_0-sg_0)$ and $\zeta_1:=\frac1s(y_0-z_1)-g_0$.

*Iteration $k\ge1$*, in this order:
1. $y_k:=z_k+\big(1-\frac{\alpha}{t_k}\big)(z_k-z_{k-1})+\big(1-\frac{\rho}{t_k}\big)(y_{k-1}-z_k)$;
2. $w_k:=z_k+y_k-y_{k-1}$;
3. draw $\mathcal B_k$ (independent of $\mathcal F_k$) and evaluate the batch at $w_k$ and at $w_{k-1}$ with the same samples;
4. $g_k:=\widehat F_k(w_k)+(1-\gamma_k)\big(g_{k-1}-\widehat F_k(w_{k-1})\big)$;
5. $z_{k+1}:=J_{sA}(y_k-sg_k)$, and record $\zeta_{k+1}:=\frac1s(y_k-z_{k+1})-g_k$.

Per iteration: $2b_k$ oracle queries, $b_k$ fresh samples, one resolvent.

**Measurability.** By induction, $z_k,\zeta_k,g_{k-1},y_{k-1},w_{k-1}$ are $\mathcal F_k$-measurable. The points $y_k,w_k$ are computed before $\mathcal B_k$ is drawn, so they are $\mathcal F_k$-measurable too. The quantities $g_k,z_{k+1},\zeta_{k+1}$ are $\mathcal F_{k+1}$-measurable. $J_{sA}$ is continuous, so all iterates are random variables. Write $\mathbb E_k:=\mathbb E[\,\cdot\mid\mathcal F_k]$.

**Errors.** For $k\ge0$ let $\varepsilon_k:=g_k-F(w_k)$, so $\varepsilon_0=\delta_0(w_0)$.

**Lemma 3.1 (error recursion; A, Lemma 2.1 with $\bar z\to w$).** For $k\ge1$,
$$\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+m_k,\qquad m_k:=\gamma_k\delta_k(w_k)+(1-\gamma_k)\big(\delta_k(w_k)-\delta_k(w_{k-1})\big),\tag{3.1}$$
and $\mathbb E_km_k=0$. If $0\le\gamma_k\le1$, then
$$\mathbb E_k\lVert m_k\rVert^2\le\frac{2c^2\sigma^2}{t_k^2b_k}+\frac{2L_\Delta^2}{b_k}\lVert w_k-w_{k-1}\rVert^2 .\tag{3.2}$$
*Proof.* Identical to A, Lemma 2.1, using that $w_k$ and $w_{k-1}$ are $\mathcal F_k$-measurable. $\square$

**Lemma 3.2 (reformulation with the noisy operator value).** For $k\ge1$ define $v_k:=g_{k-1}+\zeta_k$. (In this note $v_k$ follows Fast RFB. The STORM estimator is $g_k$; it plays the role of A's $v_k$.) Then for $k\ge0$:
$$\zeta_{k+1}\in A(z_{k+1}),\qquad s\,v_{k+1}=y_k-z_{k+1},\tag{3.3}$$
and for $k\ge1$:
$$w_k=z_k+\frac{k}{t_k}\Delta_{k-1}-\frac{\rho s}{t_k}v_k,\qquad z_{k+1}=w_k-s(v_{k+1}-v_k),\tag{3.4}$$
$$t_k\Delta_k-k\Delta_{k-1}=-\rho s\,v_{k+1}-s(t_k-\rho)(v_{k+1}-v_k).\tag{3.5}$$

*Proof.* (3.3): $z_{k+1}=J_{sA}(y_k-sg_k)$ means $\frac1s(y_k-sg_k-z_{k+1})\in A(z_{k+1})$, and this vector is $\zeta_{k+1}$. Then $sv_{k+1}=sg_k+s\zeta_{k+1}=y_k-z_{k+1}$.

(3.4): By (3.3) at index $k-1$, $y_{k-1}=z_k+sv_k$. Step 1 of the algorithm gives $y_k=z_k+\frac{k}{t_k}\Delta_{k-1}+(1-\frac\rho{t_k})sv_k$, so $w_k=y_k-(y_{k-1}-z_k)=y_k-sv_k$ has the stated form. Also $z_{k+1}=y_k-sv_{k+1}=w_k+sv_k-sv_{k+1}$.

(3.5): Subtract $z_k$ from the second identity in (3.4), insert the first, and multiply by $t_k$. Then use $-\rho sv_k=-\rho sv_{k+1}+\rho s(v_{k+1}-v_k)$. $\square$

So (2.5) and (2.7) of Fast RFB hold for every realization, with $F(w_k)$ replaced by the estimator $g_k$. Note that $v_{k+1}=\frac1s(y_k-z_{k+1})$ is a function of the resolvent output alone.

**Lemma 3.3 (residual decomposition).** For $k\ge1$ set $r_k:=\zeta_k+F(z_k)$ and $d_k:=F(z_k)-F(w_{k-1})$. Then $r_k\in(F+A)(z_k)$ and
$$v_k=r_k-d_k+\varepsilon_{k-1}\quad(k\ge1),\qquad \lVert d_k\rVert\le L\lVert z_k-w_{k-1}\rVert=sL\lVert v_k-v_{k-1}\rVert\quad(k\ge2),\tag{3.6}$$
$$\lVert F(z_k)+\zeta_k\rVert=\lVert r_k\rVert\le\lVert v_k\rVert+sL\lVert v_k-v_{k-1}\rVert+\lVert\varepsilon_{k-1}\rVert\quad(k\ge2).\tag{3.7}$$
*Proof.* $v_k=g_{k-1}+\zeta_k=F(w_{k-1})+\varepsilon_{k-1}+\zeta_k=r_k-d_k+\varepsilon_{k-1}$. The bound on $d_k$ follows from (3.4) at index $k-1\ge1$, and (3.7) follows from the triangle inequality. $\square$

The inclusion $r_k\in(F+A)(z_k)$ holds for every realization, because the resolvent is exact. This is what allows the two monotonicity steps of Fast RFB to be applied pathwise.

**Lemma 3.4 (ghost point).** For $k\ge1$ define the $\mathcal F_k$-measurable quantities
$$\bar g_k:=F(w_k)+(1-\gamma_k)\varepsilon_{k-1},\qquad \hat z_{k+1}:=J_{sA}(y_k-s\bar g_k),\qquad \hat P_k:=\hat z_{k+1}-z_k,\qquad e_k:=z_{k+1}-\hat z_{k+1}.$$
Then $g_k=\bar g_k+m_k$, $\Delta_k=\hat P_k+e_k$, $\lVert e_k\rVert\le s\lVert m_k\rVert$, and
$$\lVert\hat P_k\rVert\le\lVert w_k-z_k\rVert+sL\lVert w_k-w_{k-1}\rVert+\frac{sc}{t_k}\lVert\varepsilon_{k-1}\rVert .\tag{3.8}$$
In addition, $\hat\zeta_{k+1}:=\frac1s(y_k-\hat z_{k+1})-\bar g_k$ satisfies $\lVert\zeta_{k+1}-\hat\zeta_{k+1}\rVert\le2\lVert m_k\rVert$.

*Proof.* $g_k=F(w_k)+\varepsilon_k=\bar g_k+m_k$ by (3.1). Nonexpansiveness gives $\lVert z_{k+1}-\hat z_{k+1}\rVert\le s\lVert g_k-\bar g_k\rVert=s\lVert m_k\rVert$. Since $z_k=J_{sA}(y_{k-1}-sg_{k-1})$ and $y_k-y_{k-1}=w_k-z_k$, nonexpansiveness also gives $\lVert\hat P_k\rVert\le\lVert w_k-z_k\rVert+s\lVert\bar g_k-g_{k-1}\rVert$. Here $\bar g_k-g_{k-1}=F(w_k)-F(w_{k-1})-\gamma_k\varepsilon_{k-1}$, which gives (3.8). For the last claim, $\zeta_{k+1}-\hat\zeta_{k+1}=-\frac1se_k-m_k$. $\square$

So the dependence of the resolvent output $z_{k+1}$ and of $\zeta_{k+1}$ on the estimator innovation is Lipschitz, with constants $s$ and $2$. The proof below needs only the bound on $e_k$, because $\zeta_{k+1}$ enters only through $v_{k+1}=\frac1s(y_k-z_{k+1})$ and through the exact inclusion $r_{k+1}\in(F+A)(z_{k+1})$.

**Lemma 3.5 (integrability).** All iterates $z_k,y_k,w_k,g_k,\zeta_k,v_k,\hat z_{k+1}$ are square integrable.

*Proof.* By induction on $k$. If $z_k,z_{k-1},y_{k-1},w_{k-1},g_{k-1}\in L^2$, then $y_k,w_k\in L^2$, since they are affine in these. Next, $\mathbb E_k\lVert\widehat F_k(x)\rVert^2\le2\lVert F(x)\rVert^2+2\sigma^2/b_k$ for $\mathcal F_k$-measurable $x$, and $\lVert F(x)\rVert\le\lVert F(z^\star)\rVert+L\lVert x-z^\star\rVert$; so $g_k\in L^2$. Since $z^\star=J_{sA}(z^\star-sF(z^\star))$, nonexpansiveness gives $\lVert z_{k+1}-z^\star\rVert\le\lVert y_k-z^\star\rVert+s\lVert g_k-F(z^\star)\rVert$, so $z_{k+1}\in L^2$; the same bound with $\bar g_k$ gives $\hat z_{k+1}\in L^2$. Then $\zeta_{k+1}=\frac1s(y_k-z_{k+1})-g_k$ and $v_{k+1}=g_k+\zeta_{k+1}$ are in $L^2$. The base case $k=0$ is the same with deterministic $z_0,y_0,w_0$. $\square$

---

## 4. Energy and the inexact one-step inequality

Throughout §4, $(z_k,y_k,w_k,g_k,\zeta_k)$ is any realization of Algorithm 3.1 and $\varepsilon_k=g_k-F(w_k)$ is arbitrary; nothing probabilistic is used. Fix $z^\star\in Z$, $0\le\lambda\le\alpha-1$ and $1<\tau<2$. The constants $\omega_0,\dots,\omega_7$ are those of §2.2.

**Definition 4.1 (energy).** $u_k$, $E_k$ ($k\ge1$) and $G_k$ ($k\ge2$) are the Fast RFB quantities (2.8)–(2.9) of §2.2, with the noisy $v_k$ of Lemma 3.2 and with $d_k=F(z_k)-F(w_{k-1})$ from Lemma 3.3, which involves the true operator:
$$G_k=E_k-2s\beta_kk\langle\Delta_{k-1},d_k\rangle+s^3L\beta_k\big(k+\alpha-\rho+\rho sL\sqrt{\beta_k}\big)\lVert v_k-v_{k-1}\rVert^2 .$$
Here $E_k=E_{\lambda,k}$ and $G_k=G_{\lambda,k}$; the subscript $\lambda$ is dropped when it is fixed.

**Lemma 4.2 (exact identity; Fast RFB Lemma 2.4).** For every $k\ge1$,
$$E_{k+1}-E_k=-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,v_{k+1}\rangle+2(\lambda+1-\alpha)(2k+\alpha+1)\lVert\Delta_k\rVert^2+2s(\omega_1k+\omega_2)\langle\Delta_k,v_{k+1}\rangle$$
$$\qquad-2st_k\beta_k\langle\Delta_k,v_{k+1}-v_k\rangle-s^2t_k\beta_k\lVert v_{k+1}-v_k\rVert^2+s^2\big[(1-\rho)(2\tau k+2\rho+\tau)+\tau(\alpha-\rho)\big]\lVert v_{k+1}\rVert^2 .\tag{4.1}$$

*Proof.* The computation (B.1)–(B.9) uses only (2.7), which is (3.5), and so applies verbatim. I re-derived it.

Set $a:=z_{k+1}-z^\star$, $w:=v_{k+1}$ and $w':=v_k$. By (3.5), $D:=u_{k+1}-u_k=2(\lambda+1-\alpha)\Delta_k-(2\rho-\tau)sw-s\beta_k(w-w')$. Expand $\frac12\lVert u_{k+1}\rVert^2-\frac12\lVert u_k\rVert^2=\langle u_{k+1},D\rangle-\frac12\lVert D\rVert^2$. Then add the increments of the other three terms of $E_k$, using $\beta_{k+1}=\beta_k+\omega_0$ and $\beta_{k+1}(\tau(k+1)+2\rho)=\beta_k(\tau k+2\rho)+\tau\beta_k+\omega_0(\tau k+\tau+2\rho)$. The collected coefficients are:

| Monomial | Coefficient |
|---|---|
| $\langle a,\Delta_k\rangle$ | $4\lambda(\lambda+1-\alpha)-4\lambda(\lambda+1-\alpha)=0$ |
| $\langle a,w\rangle$ | $-2\lambda s(2\rho-\tau)+2\lambda s(2-\tau)=-4(\rho-1)\lambda s$ |
| $\langle a,w-w'\rangle$ | $0$ |
| $\lVert\Delta_k\rVert^2$ | $4(\lambda+1-\alpha)(k+1)-2(\lambda+1-\alpha)^2+2\lambda(\lambda+1-\alpha)=2(\lambda+1-\alpha)(2k+\alpha+1)$ |
| $\langle\Delta_k,w\rangle$ | $2s\big[(\tau(\lambda+1-\alpha)+\tau-2\rho)(k+1)+(\lambda+1-\alpha)(2\rho-\tau)+\lambda\beta_k\big]=2s(\omega_1k+\omega_2)$ |
| $\langle\Delta_k,w-w'\rangle$ | $-2s\beta_k(k+1-(\lambda+1-\alpha)+\lambda)=-2st_k\beta_k$ |
| $\lVert w\rVert^2$ | $\frac{s^2}2\big[-2\tau(2\rho-\tau)(k+1)-(2\rho-\tau)^2+\omega_0(2\tau k+\tau+2\rho)+2\tau(\alpha-\rho)\big]$, which equals the bracket in (4.1) |
| $\langle w,w-w'\rangle$ | $s^2\beta_k[-\tau(k+1)-(2\rho-\tau)+\tau k+2\rho]=0$ |
| $\lVert w-w'\rVert^2$ | $-\frac{s^2}2\beta_k(\beta_k+\tau k+2\rho)=-s^2t_k\beta_k$ |

$\square$

**Lemma 4.3 (inexact one-step inequality; inexact Fast RFB Lemma 2.5(i)).** Let $\rho\ge1$ and $sL\le1$. For every $k\ge2$,
$$G_{k+1}-G_k\le-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,r_{k+1}\rangle+\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2+2s(\omega_1k+\omega_2)\langle\Delta_k,v_{k+1}\rangle-s^2\mu_k\lVert v_{k+1}-v_k\rVert^2$$
$$\qquad+2\big(\omega_3k+\sqrt{\omega_5(k+1)+\omega_7}\big)\lVert\Delta_k\rVert^2+s^2\big(\omega_4k+\rho\sqrt{\beta_k}+\tau\omega_6\big)\lVert v_{k+1}\rVert^2\ \underbrace{-\,4(\rho-1)\lambda s\langle z_{k+1}-z^\star,\varepsilon_k\rangle}_{(\mathrm{E1})}\ \underbrace{-\,2st_k\beta_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle}_{(\mathrm{E2})},\tag{4.2}$$
where
$$\mu_k:=t_k\beta_k-2sL\beta_{k+1}(k+1+\alpha-\rho)-(k+1)^{3/2}-\big(\omega_5(k+1)+\omega_7\big)^{3/2}-s^2L^2\rho\,\beta_{k+1}^{3/2}.$$
This $\mu_k$ coincides with $\mu_k$ in (2.11) of Fast RFB (expanded form, l.629–635). For $\varepsilon\equiv0$, (4.2) is Fast RFB Lemma 2.5(i).

*Proof.* **Step 0 (regularization bookkeeping, (B.10)).** By Definition 4.1,
$$G_{k+1}-G_k=E_{k+1}-E_k-2s\big[\beta_{k+1}(k+1)\langle\Delta_k,d_{k+1}\rangle-\beta_kk\langle\Delta_{k-1},d_k\rangle\big]+s^4L^2\rho\big[\beta_{k+1}^{3/2}\lVert v_{k+1}-v_k\rVert^2-\beta_k^{3/2}\lVert v_k-v_{k-1}\rVert^2\big]$$
$$\qquad+s^3L\big[\beta_{k+1}(k+1+\alpha-\rho)\lVert v_{k+1}-v_k\rVert^2-\beta_k(k+\alpha-\rho)\lVert v_k-v_{k-1}\rVert^2\big].$$

**Step 1 ((B.11)).** In (4.1), drop $2(\lambda+1-\alpha)(\alpha+1)\lVert\Delta_k\rVert^2\le0$ (since $\lambda\le\alpha-1$) and $s^2(1-\rho)(2\rho+\tau)\lVert v_{k+1}\rVert^2\le0$ (since $\rho\ge1$). Recall $\omega_3=2(\lambda+1-\alpha)$ and $\omega_4=2\tau(1-\rho)$.

**Step 2 (anchor term; monotonicity of $F+A$ at $(z_{k+1},z^\star)$; inexact (B.13)).** By (3.6), $v_{k+1}=r_{k+1}-d_{k+1}+\varepsilon_k$. Hence
$$-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,v_{k+1}\rangle=-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,r_{k+1}\rangle+4(\rho-1)\lambda s\langle z_{k+1}-z^\star,d_{k+1}\rangle+(\mathrm{E1}).$$
The first term is $\le0$, because $r_{k+1}\in(F+A)(z_{k+1})$, $0\in(F+A)(z^\star)$ and $F+A$ is monotone; it is kept. For the second, use $\lVert d_{k+1}\rVert\le sL\lVert v_{k+1}-v_k\rVert\le\lVert v_{k+1}-v_k\rVert$ and Young's inequality with weight $(k+1)^{3/2}$:
$$4(\rho-1)\lambda s\langle z_{k+1}-z^\star,d_{k+1}\rangle\le\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2+s^2(k+1)^{3/2}\lVert v_{k+1}-v_k\rVert^2 .$$

**Step 3 (OGDA correction; monotonicity of $F+A$ at $(z_{k+1},z_k)$; inexact (B.14)).** Since $\langle\Delta_k,r_{k+1}-r_k\rangle\ge0$ and $v_{k+1}-v_k=(r_{k+1}-r_k)-(d_{k+1}-d_k)+(\varepsilon_k-\varepsilon_{k-1})$ by (3.6),
$$-2st_k\beta_k\langle\Delta_k,v_{k+1}-v_k\rangle\le2st_k\beta_k\langle\Delta_k,d_{k+1}\rangle-2st_k\beta_k\langle\Delta_k,d_k\rangle+(\mathrm{E2}).$$
Use the identity $t_k\beta_k=(k+1)\beta_{k+1}+\omega_5(k+1)+\omega_7$ on the first term; it follows by expanding both sides with $\beta_k=\omega_0k+2\omega_6$. Use (3.5) on the second term. This gives
$$2st_k\beta_k\langle\Delta_k,d_{k+1}-d_k\rangle=2s\beta_{k+1}(k+1)\langle\Delta_k,d_{k+1}\rangle-2s\beta_kk\langle\Delta_{k-1},d_k\rangle+2s\big(\omega_5(k+1)+\omega_7\big)\langle\Delta_k,d_{k+1}\rangle$$
$$\qquad+2s^2\rho\beta_k\langle v_{k+1},d_k\rangle+2s^2(t_k-\rho)\beta_k\langle v_{k+1}-v_k,d_k\rangle .$$
The first two terms cancel the bracket in Step 0.

**Step 4 (Young and Lipschitz; (B.15)–(B.16)).** Here $\omega_5>0$, and $\omega_7>0$ because $2(\alpha-\rho)>2>2-\tau$. By (3.6) and $sL\le1$:
$$2s\big(\omega_5(k+1)+\omega_7\big)\langle\Delta_k,d_{k+1}\rangle\le\sqrt{\omega_5(k+1)+\omega_7}\,\lVert\Delta_k\rVert^2+s^2\big(\omega_5(k+1)+\omega_7\big)^{3/2}\lVert v_{k+1}-v_k\rVert^2,$$
$$2s^2\rho\beta_k\langle v_{k+1},d_k\rangle\le s^4L^2\rho\beta_k^{3/2}\lVert v_k-v_{k-1}\rVert^2+s^2\rho\sqrt{\beta_k}\lVert v_{k+1}\rVert^2,$$
$$2s^2(t_k-\rho)\beta_k\langle v_{k+1}-v_k,d_k\rangle\le s^3L(t_k-\rho)\beta_k\big(\lVert v_{k+1}-v_k\rVert^2+\lVert v_k-v_{k-1}\rVert^2\big).$$

**Step 5 (assembly).** The $\lVert v_k-v_{k-1}\rVert^2$ terms cancel exactly against Step 0, since $t_k-\rho=k+\alpha-\rho$. The coefficient of $\lVert v_{k+1}-v_k\rVert^2$ is
$$-s^2t_k\beta_k+s^2(k+1)^{3/2}+s^2(\omega_5(k+1)+\omega_7)^{3/2}+s^3L(t_k-\rho)\beta_k+s^4L^2\rho\beta_{k+1}^{3/2}+s^3L\beta_{k+1}(k+1+\alpha-\rho)\le-s^2\mu_k,$$
using $(t_k-\rho)\beta_k\le(k+1+\alpha-\rho)\beta_{k+1}$. The coefficient of $\lVert\Delta_k\rVert^2$ is $2\omega_3k+\sqrt{\omega_5(k+1)+\omega_7}\le2(\omega_3k+\sqrt{\omega_5(k+1)+\omega_7})$. The coefficient of $\lVert v_{k+1}\rVert^2$ is $s^2(\omega_4k+\tau\omega_6+\rho\sqrt{\beta_k})$. The term $2s(\omega_1k+\omega_2)\langle\Delta_k,v_{k+1}\rangle$ is carried over from (4.1). $\square$

**Remark 4.4 (structure of the error terms).**
1. Pathwise, the estimator error appears in (4.2) only in two places. (E1) has weight $4(\rho-1)\lambda s=O(1)$ and the full error $\varepsilon_k$, paired with $z_{k+1}-z^\star$. (E2) has weight $2st_k\beta_k\asymp2s(2-\tau)k^2$ and the difference $\varepsilon_k-\varepsilon_{k-1}$, paired with $\Delta_k$. This is the structure of A, (3.2): A's (E1) is $-2\lambda(\alpha-2)s\langle\bar z^k-z^\star,\varepsilon_k\rangle$ and A's (E2) is $-2(2-\gamma)skt_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle$.
2. Both error terms come from the two monotonicity steps, at $(z_{k+1},z^\star)$ and at $(z_{k+1},z_k)$. Both steps use the true operator and the pathwise inclusion $r_j\in(F+A)(z_j)$.
3. The other $v$-terms ($\langle\Delta_k,v_{k+1}\rangle$, $\lVert v_{k+1}\rVert^2$, $\lVert v_{k+1}-v_k\rVert^2$) are handled by quadratic-form arguments valid for arbitrary vectors. The Lipschitz steps involve only $d_j$, which is error-free, along the actual noisy steps $z_j-w_{j-1}=-s(v_j-v_{j-1})$.
4. Unlike A, (E1) pairs $\varepsilon_k$ with the non-predictable $z_{k+1}$, and $\Delta_k$ depends on the innovation $m_k$ nonlinearly, through the resolvent. Lemma 3.4 handles both points (Lemma 5.3).
5. After conditioning, quadratic terms in the error appear; the $k^2$ weight falls only on the innovation $m_k$, whose variance carries $\gamma_k^2$.

**Lemma 4.5 (lower bound; Fast RFB Lemma 2.5(ii)).** Let $sL\le\frac12$, $0<\lambda<\frac{\tau\alpha}4$ and $Q_k:=4\lambda(z_k-z^\star)+2k\Delta_{k-1}+2\tau sk\,v_k$. There is $k_1\ge2$ such that for all $k\ge k_1$
$$G_k\ge\frac{\omega_0}{4\tau}\lVert Q_k\rVert^2+\frac{\omega_0^2}{4\tau}k^2\lVert\Delta_{k-1}\rVert^2+c_3\lVert z_k-z^\star\rVert^2,\qquad c_3:=2\lambda(\alpha-1)\Big(1-\frac{4\lambda}{\tau\alpha}\Big)>0.\tag{4.3}$$
Explicitly, $k_1$ is the least $k\ge2$ such that, for all $k'\ge k$, $\rho\beta_{k'}^{3/2}\ge16\omega_6^2\tau/\omega_0^2$ and $(\omega_0\rho+\tau\omega_6)k'+2\rho\omega_6\ge\tau\alpha\omega_6^2/(\alpha-2)$.

*Proof.* This is the proof of Fast RFB Lemma 2.5(ii) (l.2263–2405), written out in our notation. The dictionary is: source $(c,\gamma,s,\delta,\xi_k,M)\mapsto(\rho,s,\tau,\vartheta,\zeta_k,A)$; source $v_k=\xi_k+F(w_{k-1})\mapsto$ our $v_k=g_{k-1}+\zeta_k$; source $F(z_k)-F(w_{k-1})\mapsto d_k$. The proof uses exactly three ingredients: (i) Definition 4.1 of $E_k$ and of the two regularization terms of $G_k$, as pure algebra; (ii) the bound $\lVert d_k\rVert\le sL\lVert v_k-v_{k-1}\rVert$ of (3.6), which rests on $z_k-w_{k-1}=-s(v_k-v_{k-1})$, i.e. on (3.4) at index $k-1\ge1$, hence $k\ge2$; (iii) the quadratic-form Lemma 9.5 (Fast RFB Lemma A.4(i)). The recursion (3.5) is not used, and no property of $\varepsilon$ is used.

*Step 1 (decomposition of $E_k$).* Write $a:=z_k-z^\star$, $D:=k\Delta_{k-1}$, $v:=v_k$, so $u_k=2\lambda a+2D+\tau skv$ and $Q_k=4\lambda a+2D+2\tau skv$. Set $a_0^2:=\frac{2(\alpha-2)\lambda}{\tau\alpha s\omega_6}$, which is positive since $\lambda>0$, $\alpha>2$ and $\omega_6=\alpha-\rho>0$. Then
$$E_k=\frac{\tau-1}{\tau}\lVert u_k\rVert^2+c_3\lVert a\rVert^2+\frac{\omega_0}{\tau}\lVert D\rVert^2+\frac{\omega_0}{4\tau}\lVert Q_k\rVert^2+2\lambda s\omega_6\big\lVert a_0a+a_0^{-1}v\big\rVert^2+s^2\Big((\omega_0\rho+\tau\omega_6)k+2\rho\omega_6-\frac{\tau\alpha\omega_6^2}{\alpha-2}\Big)\lVert v\rVert^2 .$$
Coefficient check, using $\tau+\omega_0=2$ and $\beta_k=\omega_0k+2\omega_6$ (both sides of each line agree):
- $\langle a,D\rangle$: $\frac{8\lambda(\tau-1)}\tau+\frac{4\lambda\omega_0}\tau=4\lambda$;
- $\langle D,v\rangle$: $4(\tau-1)sk+2\omega_0sk=2\tau sk$;
- $\lVert D\rVert^2$: $\frac{4(\tau-1)}\tau+\frac{\omega_0}\tau+\frac{\omega_0}\tau=2$;
- $\langle a,v\rangle$: $4\lambda(\tau-1)sk+4\lambda\omega_0sk+4\lambda s\omega_6=4\lambda sk+4\lambda s\omega_6=2\lambda\tau sk+2\lambda s\beta_k$;
- $\lVert a\rVert^2$: $\frac{4\lambda^2}\tau+c_3+\frac{4(\alpha-2)\lambda^2}{\tau\alpha}=2\lambda(\alpha-1)=2\lambda^2+2\lambda(\alpha-1-\lambda)$;
- $\lVert v\rVert^2$: $\tau s^2k^2+\frac{\tau\alpha s^2\omega_6^2}{\alpha-2}+s^2(\omega_0\rho+\tau\omega_6)k+2\rho\omega_6s^2-\frac{\tau\alpha s^2\omega_6^2}{\alpha-2}=\frac{\tau^2s^2k^2}2+\frac{s^2}2\beta_k(\tau k+2\rho)$.

*Step 2 (regularization terms).* Split $\frac{\omega_0}\tau=\frac{\omega_0}2+\frac{\omega_0^2}{4\tau}+\frac{\omega_0^2}{4\tau}$ (again $\tau+\omega_0=2$) and $-2s\beta_kk\langle\Delta_{k-1},d_k\rangle=-2s\omega_0k^2\langle\Delta_{k-1},d_k\rangle-4s\omega_6k\langle\Delta_{k-1},d_k\rangle$. Let $k\ge2$, so that (ii) applies. Two groups are nonnegative:
- $\frac{\omega_0}2k^2\lVert\Delta_{k-1}\rVert^2-2s\omega_0k^2\langle\Delta_{k-1},d_k\rangle+s^3L\omega_0k^2\lVert v_k-v_{k-1}\rVert^2\ge\frac{\omega_0k^2}2\lVert\Delta_{k-1}-2sd_k\rVert^2\ge0$. The first inequality needs $s^3L\lVert v_k-v_{k-1}\rVert^2\ge2s^2\lVert d_k\rVert^2$; by (ii), $2s^2\lVert d_k\rVert^2\le2s^4L^2\lVert v_k-v_{k-1}\rVert^2\le s^3L\lVert v_k-v_{k-1}\rVert^2$ as $sL\le\frac12$. The coefficient $s^3L\omega_0k^2$ is taken from the term $s^3L\beta_k(k+\alpha-\rho)$ of $G_k$, which is larger since $\beta_k\ge\omega_0k$ and $\rho<\alpha$.
- $\frac{\omega_0^2}{4\tau}k^2\lVert\Delta_{k-1}\rVert^2-4s\omega_6k\langle\Delta_{k-1},d_k\rangle+\frac{16\omega_6^2\tau}{\omega_0^2}s^2\lVert d_k\rVert^2\ge0$ by Lemma 9.5, since the discriminant $4s^2\omega_6^2-\frac{\omega_0^2}{4\tau}\cdot\frac{16\omega_6^2\tau s^2}{\omega_0^2}$ is $0$. By (ii), $\frac{16\omega_6^2\tau}{\omega_0^2}s^2\lVert d_k\rVert^2\le\frac{16\omega_6^2\tau}{\omega_0^2}s^4L^2\lVert v_k-v_{k-1}\rVert^2$, and this is covered by the term $s^4L^2\rho\beta_k^{3/2}\lVert v_k-v_{k-1}\rVert^2$ of $G_k$ for $k\ge k_1$.

*Step 3 (conclusion).* For $k\ge k_1$, drop $\frac{\tau-1}\tau\lVert u_k\rVert^2\ge0$ ($\tau>1$), the $a_0$-square, the $\lVert v_k\rVert^2$ term (nonnegative for $k\ge k_1$ by the definition of $k_1$), the two nonnegative groups, and the remaining nonnegative part of the regularization. What is left is (4.3); $c_3>0$ because $\lambda<\frac{\tau\alpha}4$. $\square$

**Lemma 4.6 (parameter window; Fast RFB Lemma 2.6).** Let $\alpha>2$, $\frac\alpha2<\rho<\alpha-1$, $0<sL<\frac12$ and
$$1+\frac{\alpha}{4\rho-\alpha}<\tau<2,\qquad \max\Bigg\{\sqrt{\frac{\tau(\alpha-2)+2(2\rho-\tau)}{4\tau(\rho-1)}},\ \sqrt{\frac{2\rho-\tau-(2-\tau)(\alpha-1)}{\tau(\rho-1)}}\Bigg\}<\vartheta<1,$$
where the second square root is read as $0$ when its argument is negative.
1. There are $0\le\underline\lambda<\overline\lambda\le\frac{\tau\alpha}4$ such that for every $\lambda\in(\underline\lambda,\overline\lambda)$ there is $k_\lambda$ with, for all $x,y\in\mathcal H$ and $k\ge k_\lambda$,
$$R_k(x,y):=2s(\omega_1k+\omega_2)\langle x,y\rangle+\vartheta s^2\big(\omega_4k+\rho\sqrt{\beta_k}+\tau\omega_6\big)\lVert y\rVert^2+2\vartheta\big(\omega_3k+\sqrt{\omega_5(k+1)+\omega_7}\big)\lVert x\rVert^2\le0 .\tag{4.4}$$
2. (Quantitative form of (2.16).) There is $k_2'$ with $\mu_k\ge\theta_1k^2$ for $k\ge k_2'$, where $\theta_1:=\frac12\omega_0(1-2sL)>0$.

*Proof.* (i) is a statement about real coefficients, proved in Fast RFB (B.18)–(B.20). I re-checked its three ingredients.
- The leading coefficient of the discriminant of (4.4) is $s^2(\omega_1^2-2\vartheta^2\omega_3\omega_4)$. With $\xi:=\lambda+1-\alpha$ and $K:=(\alpha-1)(2-\tau)+\tau-2\rho$, this equals $s^2[4\xi^2+4(K+2\tau(\rho-1)\vartheta^2)\xi+K^2]$.
- The discriminant in $\xi$ is $64\tau(\rho-1)\vartheta^2(K+\tau(\rho-1)\vartheta^2)>0$ by the second lower bound on $\vartheta$. Both roots are negative (product $K^2/4$, sum $-(K+2\tau(\rho-1)\vartheta^2)<0$).
- The midpoint satisfies $0<\alpha-1-\frac12(K+2\tau(\rho-1)\vartheta^2)<\frac{\tau\alpha}4$; the right inequality is the first lower bound on $\vartheta$, and the left one follows from $\vartheta<1$.

The window for $\vartheta$ is nonempty: its first entry is $<1$ iff $\tau>1+\frac\alpha{4\rho-\alpha}$, and its second entry is $<1$ iff $\rho<\alpha-1$.

(ii) The explicit formula gives $\mu_k=\omega_0(1-2sL)k^2+O(k^{3/2})$. $\square$

Since $\lambda<\overline\lambda\le\frac{\tau\alpha}4<\frac\alpha2<\alpha-1$, we have $\omega_3<0$; also $\omega_4<0$ since $\rho>1$.

**Corollary 4.7 (cleaned one-step inequality).** Fix $(\tau,\vartheta,\lambda)$ as in Lemma 4.6 and set
$$\theta_2:=(1-\vartheta)\lvert\omega_3\rvert,\qquad \theta_3:=\tfrac12(1-\vartheta)\lvert\omega_4\rvert .$$
Let $k_5$ be such that $2\sqrt{\omega_5(k+1)+\omega_7}\le\lvert\omega_3\rvert k$ and $\rho\sqrt{\beta_k}+\tau\omega_6\le\frac12\lvert\omega_4\rvert k$ for $k\ge k_5$. Then for all $k\ge\max\{2,k_\lambda,k_2',k_5\}$,
$$G_{k+1}-G_k\le-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,r_{k+1}\rangle+\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2-\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2-\theta_2k\lVert\Delta_k\rVert^2-\theta_3s^2k\lVert v_{k+1}\rVert^2+(\mathrm{E1})+(\mathrm{E2}).\tag{4.5}$$
*Proof.* In (4.2), write the three $(\Delta_k,v_{k+1})$-terms as $R_k(\Delta_k,v_{k+1})$ plus $(1-\vartheta)$ times the two diagonal terms. Then apply (4.4), the choice of $k_5$ and Lemma 4.6(ii). This is the passage from Lemma 2.5(i) to (2.17) in Fast RFB. $\square$

---

## 5. The stochastic Lyapunov function

Fix $(\tau,\vartheta,\lambda)$ as in Lemma 4.6, $\nu>0$, and $c>1+\frac\nu2$, so that $\kappa=c-1-\frac\nu2>0$.

**Lemma 5.1 (STORM; A, Lemmas 4.1–4.2 verbatim with $\bar z\to w$).** Let $X_k:=t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2$, which is $\mathcal F_k$-measurable. For $t_k\ge c^2/\kappa$,
$$\mathbb E_k\lVert\varepsilon_k\rVert^2=(1-\gamma_k)^2\lVert\varepsilon_{k-1}\rVert^2+\mathbb E_k\lVert m_k\rVert^2,\qquad \mathbb E_kX_{k+1}\le X_k-\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2 .\tag{5.0}$$

**Lyapunov function.** Let $B_1:=\frac18\theta_1s^2$ and, for $k\ge2$,
$$W_k:=G_k+B_1t_k^2\lVert v_k-v_{k-1}\rVert^2+X_k .\tag{5.1}$$
Let $k_6$ be such that $8(\rho-1)^2\lambda^2(k+1)^{-3/2}\le\frac12\theta_2k$ for $k\ge k_6$, and set
$$k_*:=\max\{2,k_1,k_\lambda,k_2',k_5,k_6,\lceil\alpha\rceil+1,\lceil c^2/\kappa\rceil\}.\tag{5.2}$$
For $k\ge k_*$: $G_k\ge0$, so $W_k\ge0$; $t_k\ge c^2/\kappa\ge c$, so $0<\gamma_k\le1$; and $t_{k+1}\le2k$.

**Lemma 5.2 (state bounds).** Set $c_4:=\frac1{2\tau s}\big(2\sqrt{\tau/\omega_0}+4\lambda c_3^{-1/2}+4\sqrt\tau/\omega_0\big)$ and
$$C_w:=\frac{8\tau}{\omega_0^2}+2\rho^2s^2c_4^2,\quad C_\Delta:=2C_w+\frac{2s^2}{B_1},\quad C_P:=3\big(C_w+s^2L^2C_\Delta+s^2c^2\big),\quad C_z:=2C_P+\frac2{c_3},\quad C_R:=3\Big(c_4^2+\frac{s^2L^2}{B_1}+1\Big).$$
For $k\ge k_*$:
$$\lVert z_k-z^\star\rVert^2\le\frac{W_k}{c_3},\quad k^2\lVert\Delta_{k-1}\rVert^2\le\frac{4\tau}{\omega_0^2}W_k,\quad k^2\lVert v_k\rVert^2\le c_4^2W_k,\quad t_k^2\lVert v_k-v_{k-1}\rVert^2\le\frac{W_k}{B_1},\quad k^2\lVert\varepsilon_{k-1}\rVert^2\le X_k\le W_k,\tag{5.3}$$
$$t_k^2\lVert w_k-z_k\rVert^2\le C_wW_k,\quad t_k^2\lVert w_k-w_{k-1}\rVert^2\le C_\Delta W_k,\quad t_k^2\lVert\hat P_k\rVert^2\le C_PW_k,\quad \lVert\hat z_{k+1}-z^\star\rVert^2\le C_zW_k,\quad k^2\lVert F(z_k)+\zeta_k\rVert^2\le C_RW_k .\tag{5.4}$$

*Proof.* (5.3). Apply (4.3) and $G_k\le W_k$; then $2\tau sk\lVert v_k\rVert\le\lVert Q_k\rVert+4\lambda\lVert z_k-z^\star\rVert+2k\lVert\Delta_{k-1}\rVert$. Also $k\le t_{k-1}$ (as $\alpha>1$) and $t_{k-1}\ge1$.

(5.4). By (3.4), $t_k(w_k-z_k)=k\Delta_{k-1}-\rho sv_k$, and $\lVert v_k\rVert\le k\lVert v_k\rVert$. Next, $w_k-w_{k-1}=(w_k-z_k)-s(v_k-v_{k-1})$ by (3.4) at index $k-1\ge1$. Then (3.8) gives the bound on $\hat P_k$, and $\lVert\hat z_{k+1}-z^\star\rVert\le\lVert\hat P_k\rVert+\lVert z_k-z^\star\rVert$ gives the bound on $\hat z_{k+1}$. The last bound is (3.7) together with (5.3). $\square$

**Lemma 5.3 (conditional expectations of the error terms).** For $k\ge k_*$,
$$\mathbb E_k(\mathrm{E1})\le-4(\rho-1)\lambda s(1-\gamma_k)\langle\hat z_{k+1}-z^\star,\varepsilon_{k-1}\rangle+4(\rho-1)\lambda s^2\Big[\lVert\varepsilon_{k-1}\rVert\big(\mathbb E_k\lVert m_k\rVert^2\big)^{1/2}+\mathbb E_k\lVert m_k\rVert^2\Big],\tag{5.5}$$
$$\mathbb E_k(\mathrm{E2})\le2sc\beta_k\langle\hat P_k,\varepsilon_{k-1}\rangle+2s^2c\beta_k\lVert\varepsilon_{k-1}\rVert\big(\mathbb E_k\lVert m_k\rVert^2\big)^{1/2}+2s^2t_k\beta_k\,\mathbb E_k\lVert m_k\rVert^2 .\tag{5.6}$$

*Proof.* All iterates are square integrable (Lemma 3.5), so every inner product below is integrable. The vectors $\hat z_{k+1}$, $\hat P_k$ and $\varepsilon_{k-1}$ are $\mathcal F_k$-measurable, and $\mathbb E_km_k=0$.

(E1): $\langle z_{k+1}-z^\star,\varepsilon_k\rangle=\langle\hat z_{k+1}-z^\star,(1-\gamma_k)\varepsilon_{k-1}+m_k\rangle+\langle e_k,\varepsilon_k\rangle$. The term with $m_k$ has zero conditional mean. Also $\lvert\langle e_k,\varepsilon_k\rangle\rvert\le s\lVert m_k\rVert(\lVert\varepsilon_{k-1}\rVert+\lVert m_k\rVert)$ by Lemma 3.4 and $0\le1-\gamma_k\le1$. Finally use $\mathbb E_k\lVert m_k\rVert\le(\mathbb E_k\lVert m_k\rVert^2)^{1/2}$.

(E2): By Lemma 3.4 and (3.1),
$$\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle=\langle\hat P_k+e_k,-\gamma_k\varepsilon_{k-1}+m_k\rangle=-\gamma_k\langle\hat P_k,\varepsilon_{k-1}\rangle+\langle\hat P_k,m_k\rangle-\gamma_k\langle e_k,\varepsilon_{k-1}\rangle+\langle e_k,m_k\rangle .$$
Multiply by $-2st_k\beta_k$ and use $t_k\gamma_k=c$, $\mathbb E_k\langle\hat P_k,m_k\rangle=0$ and $\lVert e_k\rVert\le s\lVert m_k\rVert$. $\square$

In A the decomposition $\Delta_k=P_k-s\theta_km_k$ is linear, and $\mathbb E_k(\mathrm{E2})$ is an equality (A, (5.4)). Here the resolvent makes it an inequality, and adds the cross term $2s^2c\beta_k\lVert\varepsilon_{k-1}\rVert(\mathbb E_k\lVert m_k\rVert^2)^{1/2}$.

**Proposition 5.4 (Robbins–Siegmund recursion).** Let $q>1+\nu$ and $c>1+\frac\nu2$. Define
$$C_{10}:=1+s^2\big(4(\rho-1)\lambda+2\big)+\frac{3s^4}{2\kappa}\big(4(\rho-1)\lambda+2c\big)^2,\qquad C_6:=\frac6\kappa\big(4(\rho-1)^2\lambda^2s^2C_z+s^2c^2C_P\big),$$
$$C_7:=2c^2C_{10},\qquad C_8:=2C_{10}C_\Delta,\qquad C_9:=\frac{8(\rho-1)^2\lambda^2}{c_3}.$$
Then for all $k\ge k_*$,
$$\mathbb E_kW_{k+1}\le(1+a_k)W_k-\mathcal V_k+r_k,\qquad a_k:=\frac{C_9}{(k+1)^{3/2}}+\frac{C_6}{t_k^{1+\nu}}+C_8L_\Delta^2\frac{t_k^\nu}{b_k},\qquad r_k:=C_7\sigma^2\frac{t_k^\nu}{b_k},\tag{5.7}$$
with the nonnegative $\mathcal F_k$-measurable dissipation
$$\mathcal V_k:=4(\rho-1)\lambda s\,\mathbb E_k\langle z_{k+1}-z^\star,r_{k+1}\rangle+\tfrac12\theta_1s^2k^2\,\mathbb E_k\lVert v_{k+1}-v_k\rVert^2+\tfrac12\theta_2k\,\mathbb E_k\lVert\Delta_k\rVert^2+\theta_3s^2k\,\mathbb E_k\lVert v_{k+1}\rVert^2+B_1t_k^2\lVert v_k-v_{k-1}\rVert^2+\tfrac\kappa2t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2 .\tag{5.8}$$
The sequences $(a_k)$ and $(r_k)$ are deterministic and summable. With $S_\nu$ and $T_\nu$ from A, (5.7), $\sum_{k\ge k_*}t_k^\nu/b_k\le S_\nu/b_0$ and $\sum_{k\ge k_*}t_k^{-1-\nu}\le T_\nu$; also $\sum_{k\ge1}(k+1)^{-3/2}\le2$.

*Proof.* Fix $k\ge k_*$.

*Step 1 (pathwise).* By $\lVert z_{k+1}-z^\star\rVert^2\le2\lVert z_k-z^\star\rVert^2+2\lVert\Delta_k\rVert^2$, $k\ge k_6$ and (5.3),
$$\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2\le\frac{C_9}{(k+1)^{3/2}}W_k+\tfrac12\theta_2k\lVert\Delta_k\rVert^2 .$$
Insert this into (4.5) and add the increments of the two auxiliary terms of (5.1):
$$W_{k+1}-W_k\le\frac{C_9}{(k+1)^{3/2}}W_k-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,r_{k+1}\rangle-\big(\theta_1s^2k^2-B_1t_{k+1}^2\big)\lVert v_{k+1}-v_k\rVert^2-B_1t_k^2\lVert v_k-v_{k-1}\rVert^2$$
$$\qquad-\tfrac12\theta_2k\lVert\Delta_k\rVert^2-\theta_3s^2k\lVert v_{k+1}\rVert^2+(X_{k+1}-X_k)+(\mathrm{E1})+(\mathrm{E2}).$$
Since $t_{k+1}\le2k$, $B_1t_{k+1}^2\le\frac12\theta_1s^2k^2$.

*Step 2 (conditioning).* Take $\mathbb E_k$ and use (5.0), (5.5) and (5.6).

*Step 3 (predictable cross terms).* Use $2xy\le\eta x^2+\eta^{-1}y^2$ with $\eta=\frac\kappa6t_k^{1+\nu}$, together with $\beta_k\le t_k$ and (5.4):
$$4(\rho-1)\lambda s\lvert\langle\hat z_{k+1}-z^\star,\varepsilon_{k-1}\rangle\rvert\le\tfrac\kappa6t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+\frac{24(\rho-1)^2\lambda^2s^2C_z}{\kappa}t_k^{-1-\nu}W_k,$$
$$2sc\beta_k\lvert\langle\hat P_k,\varepsilon_{k-1}\rangle\rvert\le\tfrac\kappa6t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+\frac{6s^2c^2C_P}{\kappa}t_k^{-1-\nu}W_k .$$

*Step 4 (martingale cross terms and forcing).* By the same Young inequality,
$$\big[4(\rho-1)\lambda s^2+2s^2c\beta_k\big]\lVert\varepsilon_{k-1}\rVert\big(\mathbb E_k\lVert m_k\rVert^2\big)^{1/2}\le\tfrac\kappa6t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+\frac{3s^4}{2\kappa}\big(4(\rho-1)\lambda+2c\big)^2t_k^{1-\nu}\,\mathbb E_k\lVert m_k\rVert^2 .$$
Together with $[4(\rho-1)\lambda s^2+2s^2t_k\beta_k]\le s^2(4(\rho-1)\lambda+2)t_k^2$ and the STORM forcing $t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2$, the total coefficient of $\mathbb E_k\lVert m_k\rVert^2$ is at most $C_{10}t_k^{2+\nu}$. By (3.2) and (5.4),
$$C_{10}t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2\le C_{10}\Big[2c^2\sigma^2\frac{t_k^\nu}{b_k}+2L_\Delta^2\frac{t_k^\nu}{b_k}\,t_k^2\lVert w_k-w_{k-1}\rVert^2\Big]\le C_7\sigma^2\frac{t_k^\nu}{b_k}+C_8L_\Delta^2\frac{t_k^\nu}{b_k}W_k .$$
The re-injection term enters as a multiplicative coefficient, as in A.

*Step 5 (collection).* The cross terms consume $\frac\kappa2t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ of the dissipation $\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$. Collecting terms gives (5.7)–(5.8). Summability follows from $b_k\ge b_0t_k^q$ and $q>1+\nu$, as in A, (5.7). $\square$

**Integrability of $W_k$.** By Lemma 3.5, $W_k$ is a quadratic expression in square-integrable vectors, so $W_k$ is integrable for every $k\ge2$; in particular $\mathbb EW_{k_*}<\infty$.

**Initial steps.** The bound $t_k^2\lVert w_k-w_{k-1}\rVert^2\le C_\Delta W_k$ of (5.4) uses $w_k-w_{k-1}=(w_k-z_k)-s(v_k-v_{k-1})$, which is (3.4) at index $k-1\ge1$; it holds only for $k\ge2$, and it is used only for $k\ge k_*\ge2$. An explicit bound on $\mathbb EW_{k_*}$ has to run the recursion from $k=1$, and the step $k=1$ is different: $w_0$ is a free starting point, so $w_1-w_0$ is not of the above form, and by (3.2)
$$\mathbb E_1\lVert m_1\rVert^2\le\frac{2c^2\sigma^2}{t_1^2b_1}+\frac{2L_\Delta^2}{b_1}\lVert w_1-w_0\rVert^2,\qquad w_1-w_0=\frac{\Delta_0-\rho sv_1}{t_1}+(z_1-w_0),$$
where the first summand is (3.4) at $k=1$. The initial quantities are controlled by the data. Since $z^\star=J_{sA}(z^\star-sF(z^\star))$ and $g_0-F(z^\star)=F(w_0)-F(z^\star)+\delta_0(w_0)$, nonexpansiveness gives $\lVert z_1-z^\star\rVert\le\lVert y_0-z^\star\rVert+sL\lVert w_0-z^\star\rVert+s\lVert\delta_0(w_0)\rVert$, hence
$$\mathbb E\lVert z_1-z^\star\rVert^2\le3\lVert y_0-z^\star\rVert^2+3s^2L^2\lVert w_0-z^\star\rVert^2+\frac{3s^2\sigma^2}{b_0},\qquad \mathbb E\lVert\varepsilon_0\rVert^2\le\frac{\sigma^2}{b_0},$$
and $sv_1=y_0-z_1$, $\lVert z_1-w_0\rVert\le\lVert z_1-z^\star\rVert+\lVert w_0-z^\star\rVert$, $\Delta_0=z_1-z_0$. Here $b_0$ is the schedule constant and the first batch has size $\lceil b_0\alpha^q\rceil\ge b_0$. So the data enter $\mathbb EW_{k_*}$ through $\lVert z_0-z^\star\rVert^2$, $\lVert y_0-z^\star\rVert^2$, $\lVert w_0-z^\star\rVert^2$ and $\sigma^2/b_0$, and through the factor $L_\Delta^2/b_1$ in front of $\lVert w_1-w_0\rVert^2$; the steps $2\le k<k_*$ use (3.4) and need no separate treatment. The full finite-horizon bound is not written here (Remark 8.6, item 2). This affects constants only.

---

## 6. Main theorem

**Theorem 6.1.** Let Assumptions C1–C3 hold. Let $\alpha>2$, $\frac\alpha2<\rho<\alpha-1$, $0<s<\frac1{2L}$, $\gamma_k=\frac{c}{k+\alpha}$ with $c>1$, and $b_k=\lceil b_0(k+\alpha)^q\rceil$ with $q>1$. Let $(z_k,\zeta_k)$ be generated by Algorithm 3.1. Fix $\nu\in(0,\min\{q-1,2(c-1)\})$, $(\tau,\vartheta,\lambda)$ as in Lemma 4.6, $z^\star\in Z$, and $k_*$ as in (5.2). Then the following hold.

**(a) Rates in expectation.** For $k\ge k_*$,
$$\mathbb EW_k\le\overline W:=\exp\Big(2C_9+C_6T_\nu+C_8L_\Delta^2\frac{S_\nu}{b_0}\Big)\Big(\mathbb EW_{k_*}+C_7\sigma^2\frac{S_\nu}{b_0}\Big)<\infty,\tag{6.1}$$
and consequently
$$\mathbb E\lVert F(z_k)+\zeta_k\rVert^2\le\frac{C_R\overline W}{k^2},\qquad \mathbb E\lVert z_k-z_{k-1}\rVert^2\le\frac{4\tau\overline W}{\omega_0^2k^2},\qquad \mathbb E\lVert\varepsilon_{k}\rVert^2\le\frac{\overline W}{t_{k}^{2+\nu}}.\tag{6.2}$$
In particular $\mathbb E[\mathrm{dist}(0,(F+A)(z_k))^2]=O(1/k^2)$; this is the Lee–Kim criterion. Moreover
$$\sum_k\mathbb E\langle z_k-z^\star,F(z_k)+\zeta_k\rangle<\infty,\quad \sum_kk\,\mathbb E\lVert F(z_k)+\zeta_k\rVert^2<\infty,\quad \sum_kk\,\mathbb E\lVert z_{k+1}-z_k\rVert^2<\infty,\quad \sum_kk^{1+\nu}\mathbb E\lVert\varepsilon_k\rVert^2<\infty,\tag{6.3}$$
where all sums run over $k\ge k_*$.

**(b) Almost-sure summability.** Almost surely,
$$\sum_{k\ge k_*}\langle z_k-z^\star,F(z_k)+\zeta_k\rangle<\infty,\quad \sum_{k\ge k_*}k\lVert z_{k+1}-z_k\rVert^2<\infty,\quad \sum_{k\ge k_*}k^2\lVert v_{k+1}-v_k\rVert^2<\infty,\quad \sum_{k\ge k_*}k\lVert v_k\rVert^2<\infty,$$
$$\sum_{k\ge k_*}k\lVert F(z_k)+\zeta_k\rVert^2<\infty,\quad \sum_{k\ge k_*}k\lVert F(w_k)+\zeta_{k+1}\rVert^2<\infty,\quad \sum_{k\ge k_*}k^{1+\nu}\lVert\varepsilon_k\rVert^2<\infty,\quad \sum_{k\ge k_*}\lVert\varepsilon_k\rVert<\infty,$$
and $\sup_{k\ge1}\big(\lVert z_k-z^\star\rVert+k\lVert z_k-z_{k-1}\rVert+k\lVert v_k\rVert+k\lVert F(z_k)+\zeta_k\rVert+k^{1+\nu/2}\lVert\varepsilon_k\rVert\big)<\infty$. The finitely many terms with $k<k_*$ are finite random variables (Lemma 3.5), so every sum in (b) is also finite for any lower index $k\ge1$; the same applies to (6.3) and to the sums in the proofs below, which are over $k\ge k_*$ unless an index is written.

**(c) Almost-sure $o(1/k)$ rates.** Almost surely,
$$k\lVert z_k-z_{k-1}\rVert\to0,\quad k\lVert F(z_k)+\zeta_k\rVert\to0,\quad k\,\mathrm{dist}(0,(F+A)(z_k))\to0,\quad k\langle z_k-z^\star,F(z_k)+\zeta_k\rangle\to0,$$
$$k\lVert z_k-J_{sA}(z_k-sF(z_k))\rVert\to0,\quad k^{1+\nu/2}\lVert\varepsilon_k\rVert\to0 .$$

**(d) Weak convergence.** There is a $Z$-valued random variable $z^\infty$ with $z_k\rightharpoonup z^\infty$, $w_k\rightharpoonup z^\infty$ and $y_k\rightharpoonup z^\infty$ almost surely.

The constants depend only on $(\alpha,\rho,s,L,c,\nu,\tau,\vartheta,\lambda)$. The threshold $k_*$ depends in addition on the Fast RFB thresholds $k_1$, $k_\lambda$, $k_2'$. The bound (6.2) depends on the data through $\overline W$: linearly in $\mathbb EW_{k_*}+\sigma^2S_\nu/b_0$, and exponentially in $L_\Delta^2S_\nu/b_0$, with $S_\nu\asymp(q-1-\nu)^{-1}$ as $q\downarrow1+\nu$.

### Proof of (a)

As in A, proof of (a). Take full expectations in (5.7) and drop $\mathcal V_k\ge0$. The discrete Gronwall argument with $\Pi_k=\prod_{j=k_*}^{k-1}(1+a_j)\le\exp(\sum_ja_j)$ gives (6.1). For (6.2), use (5.4), (5.3), and $X_{k+1}=t_k^{2+\nu}\lVert\varepsilon_k\rVert^2\le W_{k+1}$. For (6.3), summing $\mathbb E\mathcal V_k\le(1+a_k)\mathbb EW_k-\mathbb EW_{k+1}+r_k$ gives $\sum_k\mathbb E\mathcal V_k\le\overline W(1+\sum_ka_k)+\sum_kr_k<\infty$. Read off (5.8), use the tower property for its conditional terms, and use $k\lVert r_k\rVert^2\le3k(\lVert v_k\rVert^2+s^2L^2\lVert v_k-v_{k-1}\rVert^2+\lVert\varepsilon_{k-1}\rVert^2)$. $\square$

### Proof of (b)

Apply Robbins–Siegmund (§9.1) to (5.7) with $U_k=W_k$, $\alpha_k=a_k$, $V_k=\mathcal V_k$ and $R_k=r_k$. Then $W_k\to W_\infty<\infty$ and $\sum_k\mathcal V_k<\infty$ almost surely.

The $\mathcal F_k$-measurable terms of (5.8) give $\sum_kt_k^2\lVert v_k-v_{k-1}\rVert^2<\infty$ and $\sum_kt_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2<\infty$ a.s. The conditional terms have the form $\mathbb E_kY_{k+1}$ with nonnegative, integrable, $\mathcal F_{k+1}$-measurable $Y_{k+1}$:
$$Y_{k+1}\in\big\{\langle z_{k+1}-z^\star,r_{k+1}\rangle,\ k^2\lVert v_{k+1}-v_k\rVert^2,\ k\lVert\Delta_k\rVert^2,\ k\lVert v_{k+1}\rVert^2\big\}.$$
Lemma 9.2 converts $\sum_k\mathbb E_kY_{k+1}<\infty$ a.s. into $\sum_kY_{k+1}<\infty$ a.s. This step replaces the auxiliary $B_2,B_3$-terms of A and also covers the monotone term, which is $\mathcal F_{k+1}$- but not $\mathcal F_k$-measurable.

Then:
- $\sum_kk\lVert r_k\rVert^2<\infty$ by (3.7);
- $\sum_kk\lVert F(w_k)+\zeta_{k+1}\rVert^2\le2\sum_kk(\lVert v_{k+1}\rVert^2+\lVert\varepsilon_k\rVert^2)<\infty$, since $F(w_k)+\zeta_{k+1}=v_{k+1}-\varepsilon_k$;
- $\sum_k\lVert\varepsilon_k\rVert\le(\sum_kt_{k+1}^{1+\nu}\lVert\varepsilon_k\rVert^2)^{1/2}(\sum_kt_{k+1}^{-1-\nu})^{1/2}<\infty$.

The $\sup$ bounds follow from $\sup_kW_k<\infty$ and (5.3)–(5.4). $\square$

### Proof of (c)

*Step 1: $X_k\to0$ a.s.* This is A, proof of (c), Step 1, verbatim. By (5.0), (3.2) and (5.4), $\mathbb E_kX_{k+1}\le X_k-\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+R_k$ with $R_k:=2c^2\sigma^2t_k^\nu/b_k+2L_\Delta^2C_\Delta(t_k^\nu/b_k)W_k$ for $k\ge k_*$. The hypotheses of §9.1 hold: $X_k$ and $R_k$ are nonnegative and $\mathcal F_k$-measurable; they are integrable by Lemma 3.5 and (6.1); and by (6.1),
$$\sum_{k\ge k_*}\mathbb ER_k\le\big(2c^2\sigma^2+2L_\Delta^2C_\Delta\overline W\big)\sum_{k\ge k_*}\frac{t_k^\nu}{b_k}\le\big(2c^2\sigma^2+2L_\Delta^2C_\Delta\overline W\big)\frac{S_\nu}{b_0}<\infty,$$
so $\sum_kR_k<\infty$ a.s. (it also follows pathwise from $\sup_kW_k<\infty$ a.s.). Robbins–Siegmund gives $X_k\to X_\infty$ a.s. Since $t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2\ge X_k/t_k$, (b) gives $\sum_kX_k/t_k<\infty$; as $\sum_k1/t_k=\infty$, $X_\infty=0$. Hence $k^{1+\nu/2}\lVert\varepsilon_k\rVert\to0$ and $k\lVert\varepsilon_{k-1}\rVert\to0$ a.s.

*Step 2: $\lim_kG_k=\lim_kE_k=W_\infty$ a.s.* The auxiliary term $B_1t_k^2\lVert v_k-v_{k-1}\rVert^2$ is a.s. summable, hence tends to $0$, and $X_k\to0$; so $G_k\to W_\infty$. Next, $E_k-G_k=2s\beta_kk\langle\Delta_{k-1},d_k\rangle-s^3L\beta_k(k+\alpha-\rho+\rho sL\sqrt{\beta_k})\lVert v_k-v_{k-1}\rVert^2$. By (3.6), the first term is bounded by $2s^2L(\beta_k/k)(k\lVert\Delta_{k-1}\rVert)(k\lVert v_k-v_{k-1}\rVert)$. Here $\beta_k/k\le t_k/k\le1+\alpha$; $k\lVert\Delta_{k-1}\rVert$ is a.s. bounded by the $\sup$ bound in (b); and $k\lVert v_k-v_{k-1}\rVert\to0$ a.s. because $\sum_kk^2\lVert v_{k+1}-v_k\rVert^2<\infty$ by (b) and $k\le2(k-1)$ for $k\ge2$. So the first term is bounded times a null sequence and tends to $0$. The second term is bounded by $Ck^2\lVert v_k-v_{k-1}\rVert^2\to0$.

*Step 3: convergence of $\hat p_k$.* Set
$$\hat p_k:=\tfrac12(\alpha-1)\lVert z_k-z^\star\rVert^2+k\langle z_k-z^\star,\Delta_{k-1}+sv_k\rangle,\qquad \hat h_k:=\frac{k^2}2\Big[\lVert2\Delta_{k-1}+\tau sv_k\rVert^2+(2-\tau)\tau s^2\lVert v_k\rVert^2\Big].$$
Expanding Definition 4.1 gives, for every $\lambda$,
$$E_{\lambda,k}=4\lambda\big[\hat p_k+s(\alpha-\rho)\langle z_k-z^\star,v_k\rangle\big]+\hat h_k+s^2\big[(\tau(\alpha-\rho)+\rho(2-\tau))k+2\rho(\alpha-\rho)\big]\lVert v_k\rVert^2 .\tag{6.4}$$
This is Fast RFB (2.23) and the identity used in the proof of Theorem 2.9 (l.1041), in our notation. I re-derived it: the $\lambda^2$-terms cancel, and the $\lambda$-linear part of $\langle z_k-z^\star,v_k\rangle$ is $2\lambda\tau sk+2\lambda s\beta_k=4\lambda sk+4\lambda s(\alpha-\rho)$.

Pick $\underline\lambda<\lambda_1<\lambda_2<\overline\lambda$ and run §5 for both, with $k_*$ the larger threshold. By Step 2, both $E_{\lambda_i,k}$ converge a.s., and $\langle z_k-z^\star,v_k\rangle\to0$ because $\lVert z_k-z^\star\rVert$ and $k\lVert v_k\rVert$ are bounded. Hence $\hat p_k=\frac{E_{\lambda_2,k}-E_{\lambda_1,k}}{4(\lambda_2-\lambda_1)}-s(\alpha-\rho)\langle z_k-z^\star,v_k\rangle$ converges a.s.

*Step 4: $\hat h_k\to0$ a.s.* By (6.4), $\hat h_k$ converges a.s., since $k\lVert v_k\rVert^2\to0$. Also $\hat h_k/k\le4k\lVert\Delta_{k-1}\rVert^2+\frac12(2+\tau)\tau s^2k\lVert v_k\rVert^2$, which is a.s. summable by (b). A convergent sequence with $\sum_k\hat h_k/k<\infty$ has limit $0$.

*Step 5: conclusions.* $\hat h_k\to0$ and $(2-\tau)\tau>0$ give $k\lVert v_k\rVert\to0$ and $k\lVert2\Delta_{k-1}+\tau sv_k\rVert\to0$, hence $k\lVert\Delta_{k-1}\rVert\to0$ a.s. By (3.7),
$$k\lVert F(z_k)+\zeta_k\rVert\le k\lVert v_k\rVert+sL\,k\lVert v_k-v_{k-1}\rVert+k\lVert\varepsilon_{k-1}\rVert\to0\quad\text{a.s.},$$
using (b) for the middle term and Step 1 for the last. The remaining claims follow from $\mathrm{dist}(0,(F+A)(z_k))\le\lVert r_k\rVert$, the boundedness of $(z_k)$, and $\lVert z_k-J_{sA}(z_k-sF(z_k))\rVert\le s\lVert r_k\rVert$ (Remark 8.4). $\square$

### Proof of (d)

*Step 1: for fixed $z\in Z$, $\lim_k\lVert z_k-z\rVert$ exists a.s.* Run §§5–6(c) with anchor $z^\star:=z$ and set $\hat q_k:=\frac12\lVert z_k-z\rVert^2+s\sum_{i=1}^k\langle z_i-z,v_i\rangle$. As in Fast RFB, proof of Theorem 2.8 (l.920–934),
$$(\alpha-1)\hat q_k+k(\hat q_k-\hat q_{k-1})=\hat p_k+(\alpha-1)s\sum_{i=1}^k\langle z_i-z,v_i\rangle-\frac k2\lVert\Delta_{k-1}\rVert^2 .\tag{6.5}$$
The series converges absolutely a.s. Let $i_0:=\max\{2,k_*\}$. The terms with $1\le i<i_0$ are finitely many finite random variables (Lemma 3.5); this includes $i=1$, where $z_1-w_0$ is not of the form $-s(v_1-v_0)$ and the bound on $d_1$ from (3.6) is not available. For $i\ge i_0$, (3.6) gives $\langle z_i-z,v_i\rangle=\langle z_i-z,r_i\rangle-\langle z_i-z,d_i\rangle+\langle z_i-z,\varepsilon_{i-1}\rangle$, and:
- the first term is nonnegative and summable by (b);
- $\lvert\langle z_i-z,d_i\rangle\rvert\le\frac1{2i^2}\lVert z_i-z\rVert^2+\frac{s^2L^2i^2}2\lVert v_i-v_{i-1}\rVert^2$, by $\lVert d_i\rVert\le sL\lVert v_i-v_{i-1}\rVert$ ($i\ge2$); this is summable since $\sup_j\lVert z_j-z\rVert<\infty$ and $\sum_kk^2\lVert v_{k+1}-v_k\rVert^2<\infty$ by (b);
- $\lvert\langle z_i-z,\varepsilon_{i-1}\rangle\rvert\le\sup_j\lVert z_j-z\rVert\,\lVert\varepsilon_{i-1}\rVert$ is summable, since $\sum_k\lVert\varepsilon_k\rVert<\infty$ by (b).

By (c), $\hat p_k$ converges and $k\lVert\Delta_{k-1}\rVert^2\to0$, so the right side of (6.5) converges a.s. to some $\ell$. Since $\hat q_{k+1}-\hat q_k\to0$,
$$\hat q_{k+1}+\frac{k}{\alpha-1}(\hat q_{k+1}-\hat q_k)\to\frac{\ell}{\alpha-1}.$$
The sequence $(\hat q_k)$ is a.s. bounded. Lemma 9.4 with $a=\alpha-1\ge1$, applied pathwise, gives $\hat q_k\to\ell/(\alpha-1)$. Hence $\lim_k\lVert z_k-z\rVert^2=2\lim_k\hat q_k-2s\sum_{i\ge1}\langle z_i-z,v_i\rangle$ exists a.s.

*Step 2: simultaneity over $Z$.* This is A, proof of (d), Step 2, verbatim. Take a countable dense $Z_0\subseteq Z$. Let $\Omega_0$ be the intersection of the a.s. events of Step 1 and of (b)–(c) for every anchor $z\in Z_0$ and for $\lambda_1,\lambda_2$ (the wording correction of A-check §5d). On $\Omega_0$, $\lim_k\lVert z_k-z^\star\rVert$ exists for every $z^\star\in Z$.

*Step 3: weak cluster points lie in $Z$.* On $\Omega_0$, let $z_{k_n}\rightharpoonup\tilde z$. Then $r_{k_n}\to0$ strongly by (c), and $(z_{k_n},r_{k_n})\in\mathrm{gra}(F+A)$. The sum $F+A$ is maximally monotone (§9.6). For every $(x,u)\in\mathrm{gra}(F+A)$, $\langle z_{k_n}-x,r_{k_n}-u\rangle\ge0$. In the limit, $\langle z_{k_n}-x,r_{k_n}\rangle\to0$ (bounded times null) and $\langle z_{k_n}-x,u\rangle\to\langle\tilde z-x,u\rangle$. Hence $\langle\tilde z-x,0-u\rangle\ge0$ for all $(x,u)\in\mathrm{gra}(F+A)$, and maximality gives $0\in(F+A)(\tilde z)$, i.e. $\tilde z\in Z$.

*Step 4: Opial and measurability.* By Opial's lemma (§9.3), $z_k\rightharpoonup z^\infty(\omega)\in Z$ for $\omega\in\Omega_0$. Set $z^\infty:=z^\star$ on $\Omega\setminus\Omega_0$. Then $z^\infty$ is weakly measurable as a pointwise limit of $\langle z_k,e\rangle$, hence Borel measurable by Pettis' theorem (§9.7). Finally, $\lVert w_k-z_k\rVert\le\lVert\Delta_{k-1}\rVert+\frac{\rho s}{t_k}\lVert v_k\rVert\to0$ and $\lVert y_k-w_k\rVert=s\lVert v_k\rVert\to0$ a.s., because $y_k=w_k+sv_k$ by Lemma 3.2. $\square$

---

## 7. Sharp rate of the estimator error

**Corollary 7.1.** Under the assumptions of Theorem 6.1, suppose in addition $2c>1+q$. Then there are $k_{**}\ge k_*$ and $M<\infty$ with
$$\mathbb E\lVert\varepsilon_k\rVert^2\le\frac{M}{t_k^{1+q}}\le\frac{(b_0+1)M}{t_k\,b_k}\qquad(k\ge k_{**}).$$
*Proof.* A, Corollary 7.1, verbatim, with $A:=2c^2\sigma^2+2L_\Delta^2C_\Delta\overline W$. Here $C_\Delta$ is from Lemma 5.2 and $\overline W$ from (6.1). The proof uses only (3.2), $t_k^2\lVert w_k-w_{k-1}\rVert^2\le C_\Delta W_k$ and (6.1). The last inequality uses $b_k\le b_0t_k^q+1\le(b_0+1)t_k^q$; this corrects A's display, as in A-check §6a. $\square$

---

## 8. Remarks

**8.1 What changes relative to A, and why $q>1$ survives.** The $q>1$ mechanism of A is a property of the parametrization: a constant step on the difference of the operator values, and an $O(1/k)$ step on the value itself. Fast RFB has the same parametrization, see (3.4). The composite case adds four features; each is absorbed without changing the threshold.
1. *Non-predictable anchor.* Monotonicity is applied at the resolvent output $z_{k+1}$, which depends on $\mathcal B_k$, instead of at the predictable $\bar z^k$. The ghost point $\hat z_{k+1}$ (Lemma 3.4) splits (E1) into a predictable part, absorbed as in A, and a part bounded by $s\lVert m_k\rVert\lVert\varepsilon_k\rVert$ with weight $O(1)$.
2. *Nonlinear dependence through the resolvent.* $\Delta_k=\hat P_k+e_k$ with $\lVert e_k\rVert\le s\lVert m_k\rVert$ replaces A's exact linear split $\Delta_k=P_k-s\theta_km_k$. This costs one cross term $2s^2c\beta_k\lVert\varepsilon_{k-1}\rVert\lVert m_k\rVert$, absorbed by Young at the price $O(t_k^{1-\nu})\mathbb E_k\lVert m_k\rVert^2\le O(t_k^{2+\nu})\mathbb E_k\lVert m_k\rVert^2$. Firm nonexpansiveness is not needed; nonexpansiveness suffices.
3. *Lipschitz correction at the anchor.* (B.13) produces $\frac{C}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2$. In Fast RFB this makes $G_k$ only quasi-decreasing (Lemma A.2). Here it adds the summable multiplicative coefficient $C_9(k+1)^{-3/2}$ to $a_k$.
4. *Conditional monotone dissipation.* The summable quantity $\langle z_{k+1}-z^\star,r_{k+1}\rangle$ is $\mathcal F_{k+1}$-measurable. Robbins–Siegmund controls its conditional expectation, and Lemma 9.2 recovers pathwise summability. That summability is needed in (d), Step 1.

The following transfer verbatim from A: the STORM error recursion (Lemma 3.1); the weighted contraction (Lemma 5.1, which needs $c>1+\nu/2$); the multiplicative re-injection (via $t_k\lVert w_k-w_{k-1}\rVert\lesssim\sqrt{W_k}$, Lemma 5.2); the Gronwall step; (c) Step 1; (d) Steps 2 and 4; Corollary 7.1.

The threshold $q>1$ enters only through $\sum_kt_k^\nu/b_k<\infty$ in (5.7), exactly as in A, Remark 8.5.

**8.2 The regime $q\le1$.** The proof breaks at (5.7): $\sum_kt_k^\nu/b_k=\infty$, so $r_k$ and (if $L_\Delta>0$) $a_k$ are not summable. What is known about $q\le1$ comes from B and is a statement about the problem class, not about Algorithm 3.1. The composite class contains the subclass $A=0$, on which $J_{sA}=\mathrm{Id}$, $\zeta_k=0$ and the measure is $\lVert F(z_k)\rVert$; every algorithm that uses $b_k$ fresh samples at iteration $k$ (in particular Algorithm 3.1 with $A=0$) belongs to B's class $\mathcal A(b)$. On this subclass:
1. B, Corollary 3.4: a mean-square $o(1/k^2)$ rate that is uniform over B's Gaussian location family forces $n_k/k^2\to\infty$, i.e. $q>1$.
2. B, Theorem 4.2: for $q\le1$, every algorithm in $\mathcal A(b)$ has $\mathbb P(k\lVert F(z_k)\rVert\to0)=0$ on Lebesgue-almost every instance of that family.

Hence, over the composite class, no algorithm with $q\le1$ attains conclusion (c) on every instance, and $q>1$ is sharp for (c) in this class sense. These statements do not show that Algorithm 3.1 fails on any particular instance, and they say nothing about (b): a.s. summability of $k\lVert F(z_k)+\zeta_k\rVert^2$ does not imply $k\lVert F(z_k)+\zeta_k\rVert\to0$, so B does not exclude (b) for $q\le1$. The $O(1/k^2)$ bound (a) is not shown sharp at $q=1$ either; see A-check §7.

**GAP:** an every-instance lower bound for Algorithm 3.1 itself, the analogue of B, Proposition 4.5, was not attempted. B's proof of Proposition 4.5 uses FoCM Theorem 17 for explicit Fast OGDA; for Algorithm 3.1 one would use Fast RFB Theorem 2.9 instead.

**8.3 The constants $c$ and $\rho$.** The STORM constant $c>1$ and the Fast RFB correction parameter $\rho\in(\frac\alpha2,\alpha-1)$ are independent. As in A, Remark 8.4, no cancellation between them is needed. $c\le1$ is excluded only by this proof: Lemma 5.1 needs $c>1+\nu/2$ for some $\nu>0$.

**8.4 Measures.** For $\zeta_k\in A(z_k)$ we have $z_k=J_{sA}(z_k+s\zeta_k)$, so nonexpansiveness gives $\lVert z_k-J_{sA}(z_k-sF(z_k))\rVert\le s\lVert F(z_k)+\zeta_k\rVert$. Hence the fixed-point residual inherits (a) and (c), with the factor $s$. The Lee–Kim residual satisfies $\mathcal R(z_k)=\mathrm{dist}(0,F(z_k)+A(z_k))\le\lVert F(z_k)+\zeta_k\rVert$. For $A=N_C$, $J_{sA}$ is the projection onto $C$, and Algorithm 3.1 is a projected method for stochastic monotone variational inequalities. For $A=0$, Algorithm 3.1 is a Fast-OGDA-type method with $\frac\alpha2\to\rho$ and $\theta_k\to1$; it differs from the BRIEF §4 algorithm. So Theorem 6.1 with $A=0$ is a companion of A's theorem for a different parametrization, and does not re-prove it.

**8.5 Cost.** Per iteration, Algorithm 3.1 uses $2b_k$ oracle queries at the two $\mathcal F_k$-measurable points $w_k$ and $w_{k-1}$, with the same samples (Lee–Kim Assumption 2.3), plus one resolvent. After $k$ iterations it has made $N_k=2\sum_{j\le k}b_j\asymp k^{1+q}$ queries, so (6.2) reads $\mathbb E\lVert F(z_k)+\zeta_k\rVert^2=O(N_k^{-2/(1+q)})$. As in A-check §6e, keeping the constant $\overline W$ bounded as $q\downarrow1$ requires $b_0\gtrsim L_\Delta^2/(q-1-\nu)$. Any comparison with $O(1/N)$-type complexities must carry this factor.

**8.6 Open points.**
1. Explicit thresholds $k_1$, $k_\lambda$, $k_2'$ (status item 12).
2. An explicit finite-horizon bound for $\mathbb EW_{k_*}$.
3. $c\le1$.
4. The fixed-batch regime $q=0$. C's counterexamples are for the BRIEF §4 algorithm; their transfer to Algorithm 3.1 was not examined.
5. An every-instance lower bound for Algorithm 3.1 (Remark 8.2).

---

## 9. Standard results used (exact forms)

**9.1 Robbins–Siegmund** (as stated in A §9.1, from `vfog.txt` Lemma A.3, l.1656). Let $U_k,\alpha_k,V_k,R_k$ be nonnegative, integrable and $(\mathcal F_k)$-adapted, with $\sum_k\alpha_k<\infty$ and $\sum_kR_k<\infty$ a.s., and $\mathbb E[U_{k+1}\mid\mathcal F_k]\le(1+\alpha_k)U_k-V_k+R_k$ a.s. Then $U_k$ converges a.s. to a finite random variable, and $\sum_kV_k<\infty$ a.s.

**9.2 Conditional summability (self-contained).** Let $Y_{k+1}\ge0$ be integrable and $\mathcal F_{k+1}$-measurable for $k\ge k_*$. Then $\{\sum_k\mathbb E[Y_{k+1}\mid\mathcal F_k]<\infty\}\subseteq\{\sum_kY_{k+1}<\infty\}$ up to a null set.

*Proof.* Let $S_n:=\sum_{k=k_*}^{n-1}\mathbb E_kY_{k+1}$, using nonnegative versions; then $S_{n+1}$ is $\mathcal F_n$-measurable. For $M\in\mathbb N$ let $T_M:=\inf\{n\ge k_*:S_{n+1}>M\}$. Then $\{T_M>k\}=\bigcap_{j=k_*}^k\{S_{j+1}\le M\}\in\mathcal F_k$. By monotone convergence and the tower property,
$$\mathbb E\sum_{k\ge k_*}\mathbf 1\{T_M>k\}Y_{k+1}=\mathbb E\sum_{k\ge k_*}\mathbf 1\{T_M>k\}\mathbb E_kY_{k+1}=\mathbb ES_{T_M}\le M,$$
where $S_\infty:=\lim_nS_n$. So $\sum_{k<T_M}Y_{k+1}<\infty$ a.s. On $\{S_\infty\le M\}$ we have $T_M=\infty$. Take the union over $M$. $\square$

**9.3 Opial's lemma** (Fast RFB Lemma A.3, l.1936–1940). Let $S\neq\emptyset$ and let $(z_k)\subseteq\mathcal H$ satisfy (i) $\lim_k\lVert z_k-z\rVert$ exists for every $z\in S$, and (ii) every weak sequential cluster point of $(z_k)$ lies in $S$. Then $z_k$ converges weakly to a point of $S$.

**9.4 Attouch-type lemma** (Fast RFB Lemma A.1, l.1914–1919, quoting FoCM Lemma A.5). Let $a\ge1$ and let $(q_k)$ be a bounded sequence in $\mathcal H$ with $\lim_k(q_{k+1}+\frac ka(q_{k+1}-q_k))=p$. Then $\lim_kq_k=p$.

**9.5 Quadratic forms** (Fast RFB Lemma A.4, l.1942–1946). Let $a\neq0$ and $b^2-ac\le0$. If $a>0$, then $a\lVert x\rVert^2+2b\langle x,y\rangle+c\lVert y\rVert^2\ge0$ for all $x,y$; if $a<0$, then $\le0$.

**9.6 Maximal monotonicity of $F+A$.** A continuous monotone $F$ with full domain is maximally monotone, and the sum of a maximally monotone $A$ and a maximally monotone $F$ with $\mathrm{dom}\,F=\mathcal H$ is maximally monotone. This is as used in Fast RFB, proof of Theorem 2.8 (l.979–985), which cites Bauschke–Combettes Cor. 20.28 and Cor. 25.5 (numbers as cited there; not checked in the book). The weak–strong closedness argument used in Theorem 6.1(d), Step 3, is written out in full there.

**9.7 Pettis.** In a separable Hilbert space, a weakly measurable map is Borel measurable.

**9.8 Resolvent.** For $s>0$ and maximally monotone $A$, $J_{sA}$ is single-valued, has full domain and is nonexpansive; $p=J_{sA}(x)$ iff $\frac1s(x-p)\in A(p)$; and $z\in\mathrm{zer}(F+A)$ iff $z=J_{sA}(z-sF(z))$.

**9.9 Elementary.** Young: $2\langle x,y\rangle\le\eta\lVert x\rVert^2+\eta^{-1}\lVert y\rVert^2$. Bernoulli, as used in A, Lemma 4.2.
