# A. Main theorem: stochastic explicit Fast OGDA with mini-batch STORM

Date: 2026-10-29. Scope: BRIEF §4 algorithm on monotone $L$-Lipschitz equations $V(z)=0$ in a real Hilbert space $\mathcal H$ (separable for the almost-sure statements). Theory only; every unproved step is marked **GAP:**. Theorem numbers from local files are cited with file and line; numbers I could not check are marked (number unverified).

## 0. Status table

| Claim | Status | Where | Parameter conditions |
|---|---|---|---|
| Inexact one-step energy inequality for Fast OGDA with $V(\bar z^k)\to v_k$ (Lemma 3.2) | PROVED | §3 | $\alpha>2$, $0<s<\tfrac1{2L}$, $0<\gamma<2$, $0\le\lambda\le\alpha-1$ |
| Identification of the only two entry points of the estimator error (anchor term with weight $O(1)$, OGDA-correction term with weight $k^2$ acting on the difference $\varepsilon_k-\varepsilon_{k-1}$) | PROVED | Lemma 3.2, (3.9) | same |
| STORM second-moment recursion with re-injection term and weighted contraction (Lemmas 4.1, 4.2) | PROVED | §4 | $c>1+\nu/2$ |
| Robbins–Siegmund recursion for the combined Lyapunov function $W_k$ with deterministic summable coefficients (Proposition 5.3) | PROVED | §5 | $q>1+\nu$, $c>1+\nu/2$, $\nu>0$ |
| (a) $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$, also for $\bar z^k$, $z^{k+1}-z^k$, and $\mathbb E\lVert\varepsilon_k\rVert^2=O(k^{-2-\nu})$ | PROVED | Thm 6.1(a) | $q>1$, $c>1$ |
| (a′) explicit constant | PROVED MODULO: the constant is explicit in $\lVert z^1-z^\star\rVert$, $\lVert z^1-z^0\rVert$, $\lVert\bar z^0-z^\star\rVert$, $\sigma^2/b_0$, $L_\Delta^2/b_0$, $q$, $\nu$, but inherits the non-explicit deterministic thresholds $k_2(\lambda),k_3$ of FoCM Lemma 14 | Thm 6.1(a), Lemma 5.4 | |
| (b) $\sum_k k\lVert V(\bar z^k)\rVert^2<\infty$, $\sum_k k\lVert V(z^k)\rVert^2<\infty$, $\sum_k k^2\lVert v_k-v_{k-1}\rVert^2<\infty$, $\sum_k\langle\bar z^k-z^\star,V(\bar z^k)\rangle<\infty$, $\sum_k k^{1+\nu}\lVert\varepsilon_k\rVert^2<\infty$, all a.s. | PROVED | Thm 6.1(b) | $q>1$, $c>1$ |
| (c) $k\lVert V(z^k)\rVert\to0$, $k\lVert V(\bar z^k)\rVert\to0$, $k\lVert z^{k+1}-z^k\rVert\to0$ a.s. | PROVED | Thm 6.1(c) | $q>1$, $c>1$ |
| (d) $z^k$ converges weakly a.s. to a $Z$-valued random variable | PROVED | Thm 6.1(d) | $q>1$, $c>1$, $\mathcal H$ separable |
| Sharp estimator rate $\mathbb E\lVert\varepsilon_k\rVert^2=O(1/(k\,b_k))$ | PROVED | Cor. 7.1 | $2c>1+q$ in addition |
| Threshold $q>1$ (primary goal) | PROVED | Thm 6.1 | |
| Sanity check: $\gamma_k\equiv1$ reproduces $q>3$ | NOT COVERED by the present Lyapunov argument; mechanism explained, **GAP:** full proof of the plain mini-batch case not written | Remark 8.2 | |
| Cancellation $c=\alpha/2$ of BRIEF §5 | NOT NEEDED; any $c>1$ works | Remark 8.4 | |

Best proved threshold: **$q>1$** for STORM with $\gamma_k=c/(k+\alpha)$, $c>1$, matching the information-theoretic target of BRIEF §7.

---

## 1. Setting, assumptions, notation

**Assumption A1 (operator).** $V:\mathcal H\to\mathcal H$ is monotone and $L$-Lipschitz, $Z:=\operatorname{zer}V\neq\emptyset$. Then $V$ is maximally monotone (continuous monotone operators are maximally monotone), $Z$ is closed and convex, and $\mathrm{gra}\,V$ is sequentially closed in $\mathcal H_{\rm weak}\times\mathcal H_{\rm strong}$; the last fact is used in §6(d) and is reproved there from continuity alone.

**Assumption A2 (oracle).** $V(z,\xi)$ with $\mathbb E_\xi V(z,\xi)=V(z)$, $\mathbb E_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2$ where $\delta_\xi(z):=V(z,\xi)-V(z)$, and $\mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2$ for all $x,y,z$.

**Assumption A3 (sampling).** At iteration $k\ge0$ a batch $\mathcal B_k$ of $b_k$ i.i.d. samples is drawn, independent of $\mathcal F_k:=\sigma(\mathcal B_0,\dots,\mathcal B_{k-1})$ ($\mathcal F_0$ trivial; $z^0,z^1,\bar z^0$ deterministic). $\widehat V_k(z):=b_k^{-1}\sum_{\xi\in\mathcal B_k}V(z,\xi)$, $\delta_k:=\widehat V_k-V$. For $\mathcal F_k$-measurable $x,y$:
$$\mathbb E_k\lVert\delta_k(x)\rVert^2\le\frac{\sigma^2}{b_k},\qquad \mathbb E_k\lVert\delta_k(x)-\delta_k(y)\rVert^2\le\frac{L_\Delta^2}{b_k}\lVert x-y\rVert^2,\qquad \mathbb E_k:=\mathbb E[\,\cdot\mid\mathcal F_k].$$
Schedule: $b_k=\lceil b_0(k+\alpha)^q\rceil\ge b_0(k+\alpha)^q$, $q\ge0$, $b_0>0$.

**Notation.**
$$t_k:=k+\alpha,\qquad \theta_k:=\frac12\Big(1+\frac{k}{k+\alpha}\Big)=\frac{2k+\alpha}{2t_k}\in\big(\tfrac12,1\big),\qquad \gamma_k:=\frac{c}{t_k},\qquad \Delta_k:=z^{k+1}-z^k .$$
Fixed $z^\star\in Z$ throughout §§3–6 (the Opial argument in §6(d) varies it over a countable dense subset of $Z$).

Standard results used (exact forms in §9): Robbins–Siegmund (RS), Opial's lemma, FoCM Lemma A.5 (discrete Attouch-type lemma), FoCM Lemma A.7 (sign of a quadratic form).

## 2. Algorithm and error recursion

**Algorithm (SFO-STORM).** Input $\alpha>2$, $0<s<\tfrac1{2L}$, $c>0$, $z^0,z^1,\bar z^0\in\mathcal H$. Set $v_0:=\widehat V_0(\bar z^0)$. For $k\ge1$:
$$\bar z^k:=z^k+\frac{k}{t_k}\,\Delta_{k-1}-\frac{\alpha s}{2t_k}\,v_{k-1},\tag{2.1}$$
$$v_k:=\widehat V_k(\bar z^k)+(1-\gamma_k)\big(v_{k-1}-\widehat V_k(\bar z^{k-1})\big),\tag{2.2}$$
$$z^{k+1}:=\bar z^k-s\,\theta_k\,(v_k-v_{k-1}).\tag{2.3}$$
Measurability: $z^k,z^{k-1},\bar z^k,\bar z^{k-1},v_{k-1},v_{k-2}\in\mathcal F_k$; $v_k,z^{k+1}\in\mathcal F_{k+1}$.

The algorithm is the explicit Fast OGDA of FoCM 2025 (Algorithm 2, `fast_ogda.txt` l.1660–1672; energy (57)–(59) l.1677–1700) with $V(\bar z^k)$ replaced by $v_k$ **everywhere**, including inside (2.1) and (2.3). Consequently every algebraic identity of the deterministic analysis that is derived from the recursion alone remains valid with $v_k$ in place of $V(\bar z^k)$. In particular, eliminating $\bar z^k$,
$$2t_k\,\Delta_k=2k\,\Delta_{k-1}-\alpha s\,v_k-2sk\,(v_k-v_{k-1}),\qquad k\ge1,\tag{2.4}$$
which is FoCM (52) with $v_k$ in place of $V(\bar z^k)$. (Proof: $\Delta_k=(\bar z^k-z^k)-s\theta_k(v_k-v_{k-1})$, multiply by $2t_k$ and use $2t_k\theta_k=2k+\alpha$.)

**Errors.** $\varepsilon_k:=v_k-V(\bar z^k)$ ($k\ge0$), $\varepsilon_0=\delta_0(\bar z^0)$.

**Lemma 2.1 (error recursion).** For $k\ge1$,
$$\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+m_k,\qquad m_k:=\gamma_k\delta_k(\bar z^k)+(1-\gamma_k)\big(\delta_k(\bar z^k)-\delta_k(\bar z^{k-1})\big),\tag{2.5}$$
$\mathbb E_k m_k=0$, and
$$\mathbb E_k\lVert m_k\rVert^2\le\frac{2\gamma_k^2\sigma^2}{b_k}+\frac{2(1-\gamma_k)^2L_\Delta^2}{b_k}\lVert\bar z^k-\bar z^{k-1}\rVert^2 .\tag{2.6}$$

*Proof.* From (2.2), $v_k-V(\bar z^k)=\delta_k(\bar z^k)+(1-\gamma_k)\big(v_{k-1}-V(\bar z^{k-1})-\delta_k(\bar z^{k-1})\big)=(1-\gamma_k)\varepsilon_{k-1}+\delta_k(\bar z^k)-(1-\gamma_k)\delta_k(\bar z^{k-1})$, and $\delta_k(\bar z^k)-(1-\gamma_k)\delta_k(\bar z^{k-1})=\gamma_k\delta_k(\bar z^k)+(1-\gamma_k)(\delta_k(\bar z^k)-\delta_k(\bar z^{k-1}))$. Since $\bar z^k,\bar z^{k-1}$ are $\mathcal F_k$-measurable and $\mathcal B_k$ is independent of $\mathcal F_k$, $\mathbb E_k\delta_k(\bar z^k)=0=\mathbb E_k\delta_k(\bar z^{k-1})$, and (2.6) follows from $\lVert a+b\rVert^2\le2\lVert a\rVert^2+2\lVert b\rVert^2$ and A3. $\square$

**Decomposition of the increment.** From (2.3) and (2.5),
$$v_k-v_{k-1}=V(\bar z^k)-V(\bar z^{k-1})-\gamma_k\varepsilon_{k-1}+m_k,\qquad \Delta_k=P_k-s\theta_k m_k,\tag{2.7}$$
$$P_k:=(\bar z^k-z^k)-s\theta_k\big(V(\bar z^k)-V(\bar z^{k-1})\big)+s\theta_k\gamma_k\varepsilon_{k-1}\in\mathcal F_k .\tag{2.8}$$

**Lipschitz bound along the step.** By (2.3) and A1, for $k\ge1$,
$$d_{k+1}:=V(z^{k+1})-V(\bar z^k),\qquad \lVert d_{k+1}\rVert\le L\lVert z^{k+1}-\bar z^k\rVert= Ls\theta_k\lVert v_k-v_{k-1}\rVert\le sL\,\lVert v_k-v_{k-1}\rVert\le\lVert v_k-v_{k-1}\rVert .\tag{2.9}$$
This is FoCM (56) with $v$ in place of $V(\bar z)$; the last step uses $sL<\tfrac12<1$.

## 3. The discrete energy of explicit Fast OGDA and the inexact one-step inequality

Throughout §3, $(z^k,\bar z^k,v_k)$ is generated by (2.1)–(2.3); nothing probabilistic is used, and $\varepsilon_k$ is an arbitrary sequence. Parameters: $0<\gamma<2$, $0\le\lambda\le\alpha-1$.

**Definition 3.1 (energy, FoCM (57)–(59) with $v$).** For $k\ge1$,
$$u_\lambda^k:=2\lambda(z^k-z^\star)+2k\,\Delta_{k-1}+\gamma sk\,v_{k-1},$$
$$E_\lambda^k:=\tfrac12\lVert u_\lambda^k\rVert^2+2\lambda(\alpha-1-\lambda)\lVert z^k-z^\star\rVert^2+2(2-\gamma)\lambda sk\,\langle z^k-z^\star,v_{k-1}\rangle+\tfrac12(2-\gamma)s^2k(\gamma k+\alpha)\lVert v_{k-1}\rVert^2,$$
and for $k\ge2$, with $d_k=V(z^k)-V(\bar z^{k-1})$ from (2.9),
$$F_\lambda^k:=E_\lambda^k-2(2-\gamma)sk^2\langle\Delta_{k-1},d_k\rangle+\tfrac12(2-\gamma)s^2k\sqrt k\,\big(2sL\sqrt k+\alpha\big)\lVert v_{k-1}-v_{k-2}\rVert^2-\tfrac12\lambda(\alpha-2)s^2\Big(2-\frac{\alpha}{t_k}\Big)\lVert v_{k-1}\rVert^2 .$$
(In the PDF-to-text file the bars are lost; the reconstruction $d_k=V(z^k)-V(\bar z^{k-1})$, with $z^k$ unbarred, is forced by the use of (56) in FoCM (104)–(106), `fast_ogda.txt` l.3240–3300.)

Constants (FoCM (60)):
$$\omega_0:=(2-\gamma)\lambda+\gamma-\alpha+\gamma(\lambda+1-\alpha),\quad \omega_1:=\gamma-\alpha+\alpha(\lambda+1-\alpha)<0,\quad \omega_2:=2(\lambda+1-\alpha)\le0,$$
$$\omega_3:=(2-\gamma)\sqrt{\alpha-2}>0,\quad \omega_4:=2\gamma(2-\alpha)<0,\quad \omega_5:=(2-\gamma)\alpha>0,$$
$$\mu_k:=(2-\gamma)\big[2(1-2sL)(k+1)-\alpha^2\sqrt{k+1}+\alpha-4\big](k+1)-(2-\gamma)(\alpha-2)-2\lambda(\alpha-2).$$
(The sign of the $\alpha^2\sqrt{k+1}$ term is negative; the text at l.1740 lost the sign, the middle line of (107) at l.3318 and Lemma 14(ii) confirm the minus.)

### 3.1 The exact energy identity

**Lemma 3.1 (FoCM (89), verified by hand).** For every $k\ge1$,
$$E_\lambda^{k+1}-E_\lambda^k=2\lambda(2-\alpha)s\langle z^{k+1}-z^\star,v_k\rangle+2(\lambda+1-\alpha)(2k+\alpha+1)\lVert\Delta_k\rVert^2+2s(\omega_0k+\omega_1)\langle\Delta_k,v_k\rangle$$
$$\qquad-2(2-\gamma)sk\,t_k\langle\Delta_k,v_k-v_{k-1}\rangle+\tfrac12(2-\alpha)s^2(2\gamma k+\alpha+\gamma)\lVert v_k\rVert^2-\tfrac12(2-\gamma)s^2k(2k+\alpha)\lVert v_k-v_{k-1}\rVert^2 .\tag{3.1}$$

*Proof.* Write $a:=z^{k+1}-z^\star$, $\Delta:=\Delta_k$, $\Delta':=\Delta_{k-1}$, $w:=v_k$, $w':=v_{k-1}$, so $z^k-z^\star=a-\Delta$ and (2.4) reads $2k\Delta'=2t_k\Delta+\alpha sw+2sk(w-w')$. Then $u^{k+1}_\lambda=2\lambda a+2(k+1)\Delta+\gamma s(k+1)w$ and, using (2.4),
$$D:=u_\lambda^{k+1}-u_\lambda^k=2(\lambda+1-\alpha)\Delta+(\gamma-\alpha)sw+(\gamma-2)sk(w-w').$$
Expand $\tfrac12\lVert u^{k+1}\rVert^2-\tfrac12\lVert u^k\rVert^2=\langle u^{k+1},D\rangle-\tfrac12\lVert D\rVert^2$:
$$\langle u^{k+1},D\rangle=4\lambda(\lambda+1-\alpha)\langle a,\Delta\rangle+2\lambda(\gamma-\alpha)s\langle a,w\rangle+2\lambda(\gamma-2)sk\langle a,w-w'\rangle+4(\lambda+1-\alpha)(k+1)\lVert\Delta\rVert^2$$
$$\quad+2[\gamma-\alpha+\gamma(\lambda+1-\alpha)]s(k+1)\langle\Delta,w\rangle+2(\gamma-2)sk(k+1)\langle\Delta,w-w'\rangle+\gamma(\gamma-\alpha)s^2(k+1)\lVert w\rVert^2+\gamma(\gamma-2)s^2k(k+1)\langle w,w-w'\rangle,$$
$$\tfrac12\lVert D\rVert^2=2(\lambda+1-\alpha)^2\lVert\Delta\rVert^2+\tfrac12(\gamma-\alpha)^2s^2\lVert w\rVert^2+\tfrac12(\gamma-2)^2s^2k^2\lVert w-w'\rVert^2+2(\lambda+1-\alpha)(\gamma-\alpha)s\langle\Delta,w\rangle$$
$$\quad+2(\lambda+1-\alpha)(\gamma-2)sk\langle\Delta,w-w'\rangle+(\gamma-2)(\gamma-\alpha)s^2k\langle w,w-w'\rangle .$$
Next, $2\lambda(\alpha-1-\lambda)(\lVert a\rVert^2-\lVert a-\Delta\rVert^2)=4\lambda(\alpha-1-\lambda)\langle a,\Delta\rangle-2\lambda(\alpha-1-\lambda)\lVert\Delta\rVert^2$;
$$2(2-\gamma)\lambda s\big[(k+1)\langle a,w\rangle-k\langle a-\Delta,w'\rangle\big]=2(2-\gamma)\lambda s\langle a,w\rangle+2(2-\gamma)\lambda sk\langle a,w-w'\rangle-2(2-\gamma)\lambda sk\langle\Delta,w-w'\rangle+2(2-\gamma)\lambda sk\langle\Delta,w\rangle;$$
and, with $(k+1)(\gamma(k+1)+\alpha)=k(\gamma k+\alpha)+(2\gamma k+\alpha+\gamma)$ and $\lVert w\rVert^2-\lVert w'\rVert^2=2\langle w,w-w'\rangle-\lVert w-w'\rVert^2$,
$$\tfrac12(2-\gamma)s^2\big[(k+1)(\gamma(k+1)+\alpha)\lVert w\rVert^2-k(\gamma k+\alpha)\lVert w'\rVert^2\big]=\tfrac12(2-\gamma)s^2(2\gamma k+\alpha+\gamma)\lVert w\rVert^2+(2-\gamma)s^2k(\gamma k+\alpha)\langle w,w-w'\rangle-\tfrac12(2-\gamma)s^2k(\gamma k+\alpha)\lVert w-w'\rVert^2 .$$
Collecting coefficients: $\langle a,\Delta\rangle$: $4\lambda(\lambda+1-\alpha)+4\lambda(\alpha-1-\lambda)=0$. $\langle a,w\rangle$: $2\lambda s(\gamma-\alpha+2-\gamma)=2\lambda(2-\alpha)s$. $\langle a,w-w'\rangle$: $2\lambda sk(\gamma-2+2-\gamma)=0$. $\lVert\Delta\rVert^2$: $4(\lambda+1-\alpha)(k+1)-2(\lambda+1-\alpha)^2-2\lambda(\alpha-1-\lambda)=2(\lambda+1-\alpha)(2k+\alpha+1)$. $\langle\Delta,w\rangle$: $2s\{[\gamma-\alpha+\gamma(\lambda+1-\alpha)](k+1)-(\lambda+1-\alpha)(\gamma-\alpha)+(2-\gamma)\lambda k\}=2s(\omega_0k+\omega_1)$, because $[\gamma-\alpha+\gamma(\lambda+1-\alpha)]-(\lambda+1-\alpha)(\gamma-\alpha)=\gamma-\alpha+\alpha(\lambda+1-\alpha)=\omega_1$. $\langle\Delta,w-w'\rangle$: $2(\gamma-2)sk(k+1)-2(\lambda+1-\alpha)(\gamma-2)sk-2(2-\gamma)\lambda sk=-2(2-\gamma)sk(k+\alpha)$. $\lVert w\rVert^2$: $\tfrac12 s^2(2\gamma k+\alpha+\gamma)(\gamma-\alpha+2-\gamma)=\tfrac12(2-\alpha)s^2(2\gamma k+\alpha+\gamma)$. $\langle w,w-w'\rangle$: $(\gamma-2)s^2k(\gamma k+\alpha)+(2-\gamma)s^2k(\gamma k+\alpha)=0$. $\lVert w-w'\rVert^2$: $-\tfrac12(2-\gamma)s^2k[(2-\gamma)k+\gamma k+\alpha]=-\tfrac12(2-\gamma)s^2k(2k+\alpha)$. $\square$

### 3.2 The inexact one-step inequality

Let $k_0:=\max\{2,\lfloor 1/(\alpha-2)\rfloor+1\}$ (so that $(\alpha-2)k-1>0$ for $k\ge k_0$).

**Lemma 3.2 (inexact Lemma 13(i)).** For every $k\ge k_0$,
$$F_\lambda^{k+1}-F_\lambda^k\le 2\lambda(2-\alpha)s\langle\bar z^k-z^\star,V(\bar z^k)\rangle-\tfrac12 s^2\mu_k\lVert v_k-v_{k-1}\rVert^2+2(\omega_2k+\omega_3\sqrt k)\lVert\Delta_k\rVert^2+2s(\omega_0k+\omega_1)\langle\Delta_k,v_k\rangle+\tfrac12 s^2(\omega_4k+\omega_5\sqrt k)\lVert v_k\rVert^2$$
$$\qquad\underbrace{-\,2\lambda(\alpha-2)s\,\langle\bar z^k-z^\star,\varepsilon_k\rangle}_{(\mathrm{E1})}\ \underbrace{-\,2(2-\gamma)s\,k\,t_k\,\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle}_{(\mathrm{E2})}.\tag{3.2}$$
With $\varepsilon\equiv0$ this is FoCM Lemma 13(i) (`fast_ogda.txt` l.1712–1745).

*Proof.* Step 1 (regularization bookkeeping, FoCM (99)). By Definition 3.1,
$$F^{k+1}-F^k=E^{k+1}-E^k-2(2-\gamma)s\big[(k+1)^2\langle\Delta_k,d_{k+1}\rangle-k^2\langle\Delta_{k-1},d_k\rangle\big]$$
$$\quad+\Big[(2-\gamma)s^3L(k+1)^2+\tfrac12(2-\gamma)\alpha s^2(k+1)^{3/2}\Big]\lVert v_k-v_{k-1}\rVert^2-\Big[(2-\gamma)s^3Lk^2+\tfrac12(2-\gamma)\alpha s^2k^{3/2}\Big]\lVert v_{k-1}-v_{k-2}\rVert^2$$
$$\quad-\tfrac12\lambda(\alpha-2)s^2\Big[\Big(2-\frac{\alpha}{t_{k+1}}\Big)\lVert v_k\rVert^2-\Big(2-\frac{\alpha}{t_k}\Big)\lVert v_{k-1}\rVert^2\Big].\tag{3.3}$$

Step 2 (anchor term; **monotonicity at $(\bar z^k,z^\star)$**, FoCM (102)). By (2.3), $z^{k+1}-z^\star=(\bar z^k-z^\star)-s\theta_k(v_k-v_{k-1})$ and $2\theta_k=2-\alpha/t_k$, so with $\langle v_k-v_{k-1},v_k\rangle=\tfrac12[\lVert v_k-v_{k-1}\rVert^2+\lVert v_k\rVert^2-\lVert v_{k-1}\rVert^2]$,
$$2\lambda(2-\alpha)s\langle z^{k+1}-z^\star,v_k\rangle=\tfrac12\lambda(\alpha-2)s^2\Big(2-\frac{\alpha}{t_k}\Big)\big[\lVert v_k-v_{k-1}\rVert^2+\lVert v_k\rVert^2-\lVert v_{k-1}\rVert^2\big]+2\lambda(2-\alpha)s\langle\bar z^k-z^\star,v_k\rangle$$
$$\le\lambda(\alpha-2)s^2\lVert v_k-v_{k-1}\rVert^2+\tfrac12\lambda(\alpha-2)s^2\Big[\Big(2-\frac{\alpha}{t_{k+1}}\Big)\lVert v_k\rVert^2-\Big(2-\frac{\alpha}{t_k}\Big)\lVert v_{k-1}\rVert^2\Big]+2\lambda(2-\alpha)s\langle\bar z^k-z^\star,V(\bar z^k)\rangle-2\lambda(\alpha-2)s\langle\bar z^k-z^\star,\varepsilon_k\rangle,\tag{3.4}$$
where $2-\alpha/t_k\le2$, $2-\alpha/t_k\le2-\alpha/t_{k+1}$, $\lambda(\alpha-2)\ge0$, and $v_k=V(\bar z^k)+\varepsilon_k$ were used. The term $2\lambda(2-\alpha)s\langle\bar z^k-z^\star,V(\bar z^k)\rangle\le0$ by monotonicity and $V(z^\star)=0$; it is kept. The telescoping $\lVert v\rVert^2$ bracket cancels the last bracket of (3.3).

Step 3 (OGDA correction term; **monotonicity at $(z^{k+1},z^k)$**, FoCM (103)). Since $\langle\Delta_k,V(z^{k+1})-V(z^k)\rangle\ge0$ and $V(z^{j})-v_{j-1}=d_j-\varepsilon_{j-1}$,
$$-2sk\,t_k\langle\Delta_k,v_k-v_{k-1}\rangle\le2sk\,t_k\big\langle\Delta_k,[V(z^{k+1})-v_k]-[V(z^k)-v_{k-1}]\big\rangle=2sk\,t_k\langle\Delta_k,d_{k+1}-d_k\rangle-2sk\,t_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle .\tag{3.5}$$
For the first term use $2sk\,t_k=2s(k+1)^2+2s[(\alpha-2)k-1]$ on $\langle\Delta_k,d_{k+1}\rangle$ and (2.4) on $\langle\Delta_k,d_k\rangle$:
$$2sk\,t_k\langle\Delta_k,d_{k+1}-d_k\rangle=2s(k+1)^2\langle\Delta_k,d_{k+1}\rangle-2sk^2\langle\Delta_{k-1},d_k\rangle+2s[(\alpha-2)k-1]\langle\Delta_k,d_{k+1}\rangle+\alpha s^2k\langle v_k,d_k\rangle+2s^2k^2\langle v_k-v_{k-1},d_k\rangle .\tag{3.6}$$
The first two terms are the telescoping bracket of (3.3). The last three are bounded with Young/Cauchy–Schwarz and the **Lipschitz bound (2.9)** (this is where $sL<\tfrac12$ enters quantitatively), FoCM (104)–(106):
$$2s[(\alpha-2)k-1]\langle\Delta_k,d_{k+1}\rangle\le2\sqrt{(\alpha-2)k-1}\,\lVert\Delta_k\rVert^2+\tfrac12s^2[(\alpha-2)k-1]^{3/2}\lVert d_{k+1}\rVert^2\le2\sqrt{\alpha-2}\sqrt k\lVert\Delta_k\rVert^2+\tfrac12(\alpha-1)\alpha s^2(k+1)^{3/2}\lVert v_k-v_{k-1}\rVert^2,$$
using $(\alpha-2)k-1\le(\alpha-1)(k+1)$, $\lVert d_{k+1}\rVert\le sL\lVert v_k-v_{k-1}\rVert$ and $(\alpha-1)^{1/2}s^2L^2\le\alpha$ (as $s^2L^2<\tfrac14$);
$$\alpha s^2k\langle v_k,d_k\rangle\le\tfrac12\alpha s^2\sqrt k\lVert v_k\rVert^2+\tfrac12\alpha s^2k^{3/2}\lVert v_{k-1}-v_{k-2}\rVert^2\quad(\lVert d_k\rVert\le\lVert v_{k-1}-v_{k-2}\rVert);$$
$$2s^2k^2\langle v_k-v_{k-1},d_k\rangle\le s^3Lk^2\big(\lVert v_k-v_{k-1}\rVert^2+\lVert v_{k-1}-v_{k-2}\rVert^2\big)\quad(\lVert d_k\rVert\le sL\lVert v_{k-1}-v_{k-2}\rVert).$$

Step 4 (assembly). Multiply (3.5)–(3.6) and the three bounds by $(2-\gamma)>0$, insert together with (3.1) and (3.4) into (3.3). The $\langle\Delta,d\rangle$ brackets cancel; the $\lVert v_k\rVert^2$ telescoping brackets cancel; the $\lVert v_{k-1}-v_{k-2}\rVert^2$ terms cancel exactly ($\tfrac12(2-\gamma)\alpha s^2k^{3/2}+(2-\gamma)s^3Lk^2$ from Step 3 against the negative bracket in (3.3)). The $\lVert v_k-v_{k-1}\rVert^2$ coefficient is
$$\lambda(\alpha-2)s^2-\tfrac12(2-\gamma)s^2k(2k+\alpha)+\tfrac12(2-\gamma)(\alpha-1)\alpha s^2(k+1)^{3/2}+\tfrac12(2-\gamma)\alpha s^2(k+1)^{3/2}+(2-\gamma)s^3L\big[k^2+(k+1)^2\big]\le-\tfrac12 s^2\mu_k,$$
using $k^2\le(k+1)^2$ and $2k^2+\alpha k=2(k+1)^2+(\alpha-4)(k+1)-(\alpha-2)$. The $\lVert\Delta_k\rVert^2$ coefficient is $2(\lambda+1-\alpha)(2k+\alpha+1)+2(2-\gamma)\sqrt{\alpha-2}\sqrt k\le2(\omega_2k+\omega_3\sqrt k)$ (drop $2(\lambda+1-\alpha)(\alpha+1)\le0$). The $\lVert v_k\rVert^2$ coefficient is $\tfrac12(2-\alpha)s^2(2\gamma k+\alpha+\gamma)+\tfrac12(2-\gamma)\alpha s^2\sqrt k\le\tfrac12s^2(\omega_4k+\omega_5\sqrt k)$ (drop $\tfrac12(2-\alpha)(\alpha+\gamma)s^2\le0$). The remaining terms are $2s(\omega_0k+\omega_1)\langle\Delta_k,v_k\rangle$ from (3.1), the kept monotonicity term, and the two error terms (E1), (E2). $\square$

**Where the hypotheses enter.** Monotonicity: twice, at $(\bar z^k,z^\star)$ (Step 2; produces the summable term $\langle\bar z^k-z^\star,V(\bar z^k)\rangle$ and the error term (E1)) and at $(z^{k+1},z^k)$ (Step 3; produces the error term (E2)). Lipschitz continuity: only through (2.9), i.e. $\lVert V(z^{k+1})-V(\bar z^k)\rVert\le sL\lVert v_k-v_{k-1}\rVert$, with the actual (noisy) step $z^{k+1}-\bar z^k$; no Lipschitz estimate between $\bar z^k$ and $\bar z^{k-1}$ is needed in §3. The condition $s<\tfrac1{2L}$: the Lipschitz costs $(2-\gamma)s^3L[k^2+(k+1)^2]$ (Step 3 and the regularization term) consume $4sL(2-\gamma)(k+1)^2$ of the available $2(2-\gamma)(k+1)^2$ in $\mu_k$, leaving $2(2-\gamma)(1-2sL)(k+1)^2$; also $sL<1$ in (2.9) and $s^2L^2<\tfrac14$ in Step 3.

**Structure of the error terms.** The estimator error enters (3.2) in exactly two places: (E1) with weight $O(1)$ and the *full* error $\varepsilon_k$, paired with the bounded vector $\bar z^k-z^\star$; (E2) with weight $k\,t_k\asymp k^2$ and the *difference* $\varepsilon_k-\varepsilon_{k-1}$, paired with $\Delta_k=O(1/k)$. No quadratic term in $\varepsilon$ appears. This is the structural reason for the threshold $q>1$ in §6; compare Remark 8.3.

### 3.3 Lower bound and parameter window (FoCM Lemma 13(ii), Lemma 14)

**Lemma 3.3 (lower bound, FoCM Lemma 13(ii)).** Let $1<\gamma<2$, $0\le\lambda<\tfrac\gamma2(\alpha-1)$ and $k_1:=\lceil 2\lambda(\alpha-2)/((2-\gamma)\alpha)\rceil\vee2$. For $k\ge k_1$,
$$F_\lambda^k\ge\frac{2-\gamma}{\gamma}\lVert Q_k\rVert^2+\frac{(2-\gamma)^2}{2\gamma}k^2\lVert\Delta_{k-1}\rVert^2+2\lambda\Big(\alpha-1-\frac{2\lambda}{\gamma}\Big)\lVert z^k-z^\star\rVert^2,\qquad Q_k:=2\lambda(z^k-z^\star)+k\Delta_{k-1}+\gamma sk\,v_{k-1}.\tag{3.7}$$

*Proof (as in FoCM l.3480–3630, with $v$).* Expanding $E_\lambda^k$ with $z^k-z^\star$, $\Delta_{k-1}$, $v_{k-1}$ as in FoCM gives
$$E_\lambda^k=\frac{2-\gamma}{\gamma}\big[\lVert Q_k\rVert^2+k^2\lVert\Delta_{k-1}\rVert^2\big]+2\lambda\Big(\alpha-1-\frac{2\lambda}\gamma\Big)\lVert z^k-z^\star\rVert^2+\tfrac12(2-\gamma)\alpha s^2k\lVert v_{k-1}\rVert^2+\frac{\gamma-1}{\gamma}\lVert 2\lambda(z^k-z^\star)+2k\Delta_{k-1}+\gamma skv_{k-1}\rVert^2 .$$
The last term is $\ge0$ since $\gamma>1$. For $k\ge k_1$, $\tfrac12(2-\gamma)\alpha s^2k\lVert v_{k-1}\rVert^2-\tfrac12\lambda(\alpha-2)s^2(2-\alpha/t_k)\lVert v_{k-1}\rVert^2\ge0$. In $F^k$ the remaining terms are $-2(2-\gamma)sk^2\langle\Delta_{k-1},d_k\rangle+\tfrac12(2-\gamma)s^2k^{3/2}(2sL\sqrt k+\alpha)\lVert v_{k-1}-v_{k-2}\rVert^2\ge-2(2-\gamma)sk^2\langle\Delta_{k-1},d_k\rangle+(2-\gamma)s^3Lk^2\lVert v_{k-1}-v_{k-2}\rVert^2$. By (2.9), $\lVert d_k\rVert\le sL\lVert v_{k-1}-v_{k-2}\rVert$, hence
$$(2-\gamma)k^2\Big[\tfrac12\lVert\Delta_{k-1}\rVert^2-2s\langle\Delta_{k-1},d_k\rangle+s^3L\lVert v_{k-1}-v_{k-2}\rVert^2\Big]\ge(2-\gamma)k^2\Big[\tfrac12\lVert\Delta_{k-1}\rVert^2-2s\lVert\Delta_{k-1}\rVert\lVert d_k\rVert+\frac sL\lVert d_k\rVert^2\Big]\ge0$$
(Lemma A.7(i) with $(a,b,c)=(\tfrac12,-s,s/L)$: $b^2-ac=s^2-\tfrac{s}{2L}\le0$ exactly when $sL\le\tfrac12$). Subtracting $\tfrac12(2-\gamma)k^2\lVert\Delta_{k-1}\rVert^2$ from $\tfrac{2-\gamma}{\gamma}k^2\lVert\Delta_{k-1}\rVert^2$ leaves $\tfrac{(2-\gamma)^2}{2\gamma}k^2\lVert\Delta_{k-1}\rVert^2$. $\square$

**Lemma 3.4 (parameter window, FoCM Lemma 14, `fast_ogda.txt` l.1776–1810 and l.3633–3700; deterministic, independent of the sequence).** Let $1+\frac1{\alpha-1}<\gamma<2$ and
$$\max\Big\{2\Big(1-\frac1\gamma\Big),\ \frac{(2-\gamma)(\alpha-1)+(\gamma-1)(\alpha-2)}{\gamma(\alpha-2)}\Big\}<\delta_0<1 .$$
(i) There are $0\le\underline\lambda(\alpha,\gamma)<\overline\lambda(\alpha,\gamma)\le\tfrac\gamma2(\alpha-1)$ such that for every $\lambda\in(\underline\lambda,\overline\lambda)$ there is $k_2(\lambda)$ with
$$R_k(x,y):=2\delta_0(\omega_2k+\omega_3\sqrt k)\lVert x\rVert^2+2s(\omega_0k+\omega_1)\langle x,y\rangle+\tfrac{\delta_0}{2}s^2(\omega_4k+\omega_5\sqrt k)\lVert y\rVert^2\le0\quad\forall x,y\in\mathcal H,\ k\ge k_2(\lambda).\tag{3.8}$$
(ii) There is $k_3$ with $\mu_k\ge(2-\gamma)(1-2sL)(k+1)^2$ for $k\ge k_3$.

The proof in FoCM is a discriminant computation for the quadratic form (3.8) ($\omega_0^2-\delta_0^2\omega_2\omega_4<0$ for $\lambda+1-\alpha$ between two explicit roots) and the observation that $2(2-\gamma)(1-2sL)(k+1)^2$ dominates the lower-order terms of $\mu_k$. Both statements are about real coefficients only and apply verbatim here. The thresholds $k_2(\lambda),k_3$ are not made explicit in FoCM.

**Corollary 3.5 (cleaned one-step inequality).** Fix $\gamma,\delta_0,\lambda$ as in Lemma 3.4 and set $k_5:=\max\{(2\omega_3/|\omega_2|)^2,(2\omega_5/|\omega_4|)^2\}$, $k_6:=\max\{k_0,k_1,k_2(\lambda),k_3,k_5\}$. Then $\lambda>0$ and for all $k\ge k_6$,
$$F_\lambda^{k+1}-F_\lambda^k\le-2\lambda(\alpha-2)s\langle\bar z^k-z^\star,V(\bar z^k)\rangle-\tfrac12(2-\gamma)(1-2sL)s^2(k+1)^2\lVert v_k-v_{k-1}\rVert^2-(1-\delta_0)|\omega_2|k\lVert\Delta_k\rVert^2-\tfrac14(1-\delta_0)s^2|\omega_4|k\lVert v_k\rVert^2+(\mathrm{E1})+(\mathrm{E2}).\tag{3.9}$$

*Proof.* In (3.2) write $2(\omega_2k+\omega_3\sqrt k)\lVert\Delta_k\rVert^2+2s(\omega_0k+\omega_1)\langle\Delta_k,v_k\rangle+\tfrac12s^2(\omega_4k+\omega_5\sqrt k)\lVert v_k\rVert^2=R_k(\Delta_k,v_k)+(1-\delta_0)[2(\omega_2k+\omega_3\sqrt k)\lVert\Delta_k\rVert^2+\tfrac12s^2(\omega_4k+\omega_5\sqrt k)\lVert v_k\rVert^2]$, use (3.8), and $\omega_3\sqrt k\le\tfrac12|\omega_2|k$, $\omega_5\sqrt k\le\tfrac12|\omega_4|k$ for $k\ge k_5$; then Lemma 3.4(ii). $\lambda>\underline\lambda\ge0$. $\square$

With $\varepsilon\equiv0$, (3.9) and Lemma 3.3 give FoCM Theorem 15 via Lemma A.6; this is the deterministic sanity check of the reconstruction.

## 4. STORM lemmas

Fix an exponent $\nu>0$ (chosen in §6 with $\nu<q-1$) and set
$$\kappa:=c-1-\tfrac{\nu}{2}.$$

**Lemma 4.1 (conditional second moment).** For $k\ge1$ with $t_k\ge c$ (so $0\le\gamma_k\le1$),
$$\mathbb E_k\lVert\varepsilon_k\rVert^2=(1-\gamma_k)^2\lVert\varepsilon_{k-1}\rVert^2+\mathbb E_k\lVert m_k\rVert^2,\qquad \mathbb E_k\lVert m_k\rVert^2\le\frac{2c^2\sigma^2}{t_k^2\,b_k}+\frac{2L_\Delta^2}{b_k}\lVert\bar z^k-\bar z^{k-1}\rVert^2 .\tag{4.1}$$

*Proof.* (2.5) with $\varepsilon_{k-1}\in\mathcal F_k$ and $\mathbb E_k m_k=0$ gives the identity; (2.6) with $\gamma_k=c/t_k$ and $(1-\gamma_k)^2\le1$ gives the bound. $\square$

**Lemma 4.2 (weighted contraction).** Assume $c>1+\nu/2$, i.e. $\kappa>0$. For every $k$ with $t_k\ge c^2/\kappa$,
$$t_k^{2+\nu}(1-\gamma_k)^2-t_{k-1}^{2+\nu}\le-\kappa\,t_k^{1+\nu}.\tag{4.2}$$
Consequently, with $X_k:=t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2$ ($\mathcal F_k$-measurable),
$$\mathbb E_kX_{k+1}\le X_k-\kappa\,t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+t_k^{2+\nu}\,\mathbb E_k\lVert m_k\rVert^2 .\tag{4.3}$$

*Proof.* Put $x:=1/t_k\in(0,1)$, so $t_{k-1}=t_k(1-x)$ and $\gamma_k=cx$. Then $t_k^{-2-\nu}[t_k^{2+\nu}(1-\gamma_k)^2-t_{k-1}^{2+\nu}]=(1-cx)^2-(1-x)^{2+\nu}\le1-2cx+c^2x^2-(1-(2+\nu)x)=-(2c-2-\nu)x+c^2x^2$ by Bernoulli's inequality $(1-x)^{r}\ge1-rx$ ($r\ge1$, $x\in[0,1]$). This is $\le-\kappa x$ when $c^2x\le\kappa$, i.e. $t_k\ge c^2/\kappa$. Multiply by $t_k^{2+\nu}$ and use $x\,t_k^{2+\nu}=t_k^{1+\nu}$. (4.3) follows from (4.1). $\square$

The point of (4.2): the natural weight of a quadratic error term in the energy is $k^2$; the STORM contraction $(1-\gamma_k)^2\approx1-2c/k$ beats the growth $(t_k/t_{k-1})^{2+\nu}\approx1+(2+\nu)/k$ of the weight exactly when $c>1+\nu/2$, and the surplus is a dissipation of order $k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$. This dissipation absorbs every predictable cross term of §3 (all of which are $O(\lVert\varepsilon_{k-1}\rVert)$) by Young's inequality at the price of a summable multiplicative factor $t_k^{-1-\nu}$.

## 5. The stochastic Lyapunov function

Fix $\gamma,\delta_0,\lambda$ as in Lemma 3.4, $\nu>0$, $c>1+\nu/2$. Set
$$B_1:=\tfrac1{16}(2-\gamma)(1-2sL)s^2,\qquad B_2:=\tfrac14(1-\delta_0)|\omega_2|,\qquad B_3:=\tfrac1{16}(1-\delta_0)s^2|\omega_4|,$$
and for $k\ge2$
$$W_k:=F_\lambda^k+B_1t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2+B_2t_k\lVert\Delta_{k-1}\rVert^2+B_3t_k\lVert v_{k-1}\rVert^2+t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2 .\tag{5.1}$$
$W_k$ is $\mathcal F_k$-measurable and integrable (all iterates are in $L^2$ by induction, since each batch average has finite second moment and (2.1)–(2.3) are affine in the data except for the Lipschitz map $V$). Define
$$k_*:=\max\Big\{k_6,\ \lceil\alpha\rceil+1,\ \lceil c^2/\kappa\rceil\Big\}.\tag{5.2}$$
For $k\ge k_*$: $k\ge k_1$ so $F_\lambda^k\ge0$ and $W_k\ge0$; $t_k\ge c^2/\kappa\ge c$ (as $\kappa<c$); $t_{k+1}\le2(k+1)$ and $t_{k+1}\le2k$ (as $k\ge\alpha+1$).

**Lemma 5.1 (state bounds).** There are constants $C_z,C_P,C_\Delta$ depending only on $(\alpha,\gamma,\lambda,s,L,c)$ such that for $k\ge k_*$:
$$\lVert\bar z^k-z^\star\rVert^2\le C_zW_k,\qquad k^2\lVert P_k\rVert^2\le C_PW_k,\qquad t_k^2\lVert\bar z^k-\bar z^{k-1}\rVert^2\le C_\Delta W_k .\tag{5.3}$$

*Proof.* From (3.7) with $c_1:=\tfrac{2-\gamma}\gamma$, $c_2:=\tfrac{(2-\gamma)^2}{2\gamma}$, $c_3:=2\lambda(\alpha-1-2\lambda/\gamma)>0$ (positive because $\lambda<\tfrac\gamma2(\alpha-1)$):
$$k^2\lVert\Delta_{k-1}\rVert^2\le F^k/c_2,\qquad\lVert z^k-z^\star\rVert^2\le F^k/c_3,\qquad \gamma sk\lVert v_{k-1}\rVert\le\lVert Q_k\rVert+2\lambda\lVert z^k-z^\star\rVert+k\lVert\Delta_{k-1}\rVert\le c_4\sqrt{F^k},$$
with $c_4:=c_1^{-1/2}+2\lambda c_3^{-1/2}+c_2^{-1/2}$; hence $k^2\lVert v_{k-1}\rVert^2\le c_4^2F^k/(\gamma s)^2$. Further $\lVert\varepsilon_{k-1}\rVert^2\le W_k$ (as $t_{k-1}\ge1$) and $t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2\le W_k/B_1$.

(i) $\bar z^k-z^k=\tfrac{k}{t_k}\Delta_{k-1}-\tfrac{\alpha s}{2t_k}v_{k-1}$, so $t_k^2\lVert\bar z^k-z^k\rVert^2\le2k^2\lVert\Delta_{k-1}\rVert^2+\tfrac{\alpha^2s^2}{2}\lVert v_{k-1}\rVert^2\le C'W_k$ and $\lVert\bar z^k-z^\star\rVert^2\le2\lVert z^k-z^\star\rVert^2+2\lVert\bar z^k-z^k\rVert^2\le C_zW_k$.
(ii) $\bar z^k-\bar z^{k-1}=(\bar z^k-z^k)+(z^k-\bar z^{k-1})=(\bar z^k-z^k)-s\theta_{k-1}(v_{k-1}-v_{k-2})$ by (2.3), so $t_k^2\lVert\bar z^k-\bar z^{k-1}\rVert^2\le2t_k^2\lVert\bar z^k-z^k\rVert^2+2s^2t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2\le C_\Delta W_k$.
(iii) From (2.8), $\lVert P_k\rVert\le\lVert\bar z^k-z^k\rVert+sL\lVert\bar z^k-\bar z^{k-1}\rVert+\tfrac{sc}{t_k}\lVert\varepsilon_{k-1}\rVert$, so $k^2\lVert P_k\rVert^2\le3[t_k^2\lVert\bar z^k-z^k\rVert^2+s^2L^2t_k^2\lVert\bar z^k-\bar z^{k-1}\rVert^2+s^2c^2\lVert\varepsilon_{k-1}\rVert^2]\le C_PW_k$. $\square$

**Lemma 5.2 (conditional expectation of the error terms).** For $k\ge k_*$,
$$\mathbb E_k(\mathrm{E1})=-2\lambda(\alpha-2)s(1-\gamma_k)\langle\bar z^k-z^\star,\varepsilon_{k-1}\rangle,\qquad \mathbb E_k(\mathrm{E2})=2(2-\gamma)sc\,k\langle P_k,\varepsilon_{k-1}\rangle+2(2-\gamma)s^2\theta_k\,k\,t_k\,\mathbb E_k\lVert m_k\rVert^2 .\tag{5.4}$$

*Proof.* (E1): $\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+m_k$, $\bar z^k\in\mathcal F_k$, $\mathbb E_km_k=0$. (E2): by (2.7), $\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle=\langle P_k-s\theta_km_k,\,-\gamma_k\varepsilon_{k-1}+m_k\rangle=-\gamma_k\langle P_k,\varepsilon_{k-1}\rangle+\langle P_k,m_k\rangle+s\theta_k\gamma_k\langle m_k,\varepsilon_{k-1}\rangle-s\theta_k\lVert m_k\rVert^2$; the two middle terms have zero conditional mean ($P_k,\varepsilon_{k-1}\in\mathcal F_k$, $m_k\in L^2$). Multiply by $-2(2-\gamma)sk\,t_k$ and use $k\,t_k\gamma_k=ck$. $\square$

**Proposition 5.3 (Robbins–Siegmund recursion).** Let $q>1+\nu$ and $c>1+\nu/2$. There are constants $C_6,C_7,C_8$ depending only on $(\alpha,\gamma,\lambda,\delta_0,s,L,c,\nu)$ such that for all $k\ge k_*$,
$$\mathbb E_kW_{k+1}\le(1+a_k)W_k-\mathcal V_k+r_k,\qquad a_k:=C_6t_k^{-1-\nu}+C_8L_\Delta^2\frac{t_k^{\nu}}{b_k},\qquad r_k:=C_7\sigma^2\frac{t_k^{\nu}}{b_k},\tag{5.5}$$
with the nonnegative $\mathcal F_k$-measurable dissipation
$$\mathcal V_k:=2\lambda(\alpha-2)s\langle\bar z^k-z^\star,V(\bar z^k)\rangle+\tfrac14(2-\gamma)(1-2sL)s^2(k+1)^2\mathbb E_k\lVert v_k-v_{k-1}\rVert^2+B_1t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2$$
$$\qquad+\tfrac12(1-\delta_0)|\omega_2|k\,\mathbb E_k\lVert\Delta_k\rVert^2+B_2t_k\lVert\Delta_{k-1}\rVert^2+\tfrac18(1-\delta_0)s^2|\omega_4|k\,\mathbb E_k\lVert v_k\rVert^2+B_3t_k\lVert v_{k-1}\rVert^2+\tfrac\kappa2t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2 .\tag{5.6}$$
Both $(a_k)$ and $(r_k)$ are deterministic and summable:
$$\sum_{k\ge k_*}\frac{t_k^\nu}{b_k}\le\frac1{b_0}\sum_{k\ge k_*}t_k^{\nu-q}\le\frac{1}{b_0}\Big(t_{k_*}^{\nu-q}+\frac{t_{k_*}^{1+\nu-q}}{q-1-\nu}\Big)=:\frac{S_\nu}{b_0},\qquad\sum_{k\ge k_*}t_k^{-1-\nu}\le t_{k_*}^{-1-\nu}+\frac{t_{k_*}^{-\nu}}{\nu}=:T_\nu .\tag{5.7}$$

*Proof.* Take $\mathbb E_k$ in (3.9) (valid pointwise for $k\ge k_6$) and add the increments of the four auxiliary terms of (5.1):
$$\mathbb E_k\big[B_1t_{k+1}^2\lVert v_k-v_{k-1}\rVert^2\big]-B_1t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2,\quad \mathbb E_k\big[B_2t_{k+1}\lVert\Delta_k\rVert^2\big]-B_2t_k\lVert\Delta_{k-1}\rVert^2,\quad \mathbb E_k\big[B_3t_{k+1}\lVert v_k\rVert^2\big]-B_3t_k\lVert v_{k-1}\rVert^2,$$
and (4.3). Since $t_{k+1}\le2(k+1)$, $B_1t_{k+1}^2\le\tfrac14(2-\gamma)(1-2sL)s^2(k+1)^2$; since $t_{k+1}\le2k$, $B_2t_{k+1}\le\tfrac12(1-\delta_0)|\omega_2|k$ and $B_3t_{k+1}\le\tfrac18(1-\delta_0)s^2|\omega_4|k$. Hence the new auxiliary terms consume at most half of the corresponding dissipation in (3.9), and the old ones appear with a minus sign; this yields the second to seventh terms of (5.6), and (4.3) yields $-\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ plus the forcing $t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2$.

Predictable cross terms (5.4). By Young's inequality $2\langle x,y\rangle\le\eta\lVert x\rVert^2+\eta^{-1}\lVert y\rVert^2$ with $\eta=\tfrac\kappa4t_k^{1+\nu}$, $|1-\gamma_k|\le1$, and Lemma 5.1,
$$\big|2\lambda(\alpha-2)s(1-\gamma_k)\langle\bar z^k-z^\star,\varepsilon_{k-1}\rangle\big|\le\tfrac\kappa4t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+\frac{4\lambda^2(\alpha-2)^2s^2}{\kappa}t_k^{-1-\nu}C_zW_k,$$
$$\big|2(2-\gamma)sc\,k\langle P_k,\varepsilon_{k-1}\rangle\big|\le\tfrac\kappa4t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+\frac{4(2-\gamma)^2s^2c^2}{\kappa}t_k^{-1-\nu}C_PW_k .$$
Thus the cross terms cost $\tfrac\kappa2t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ (leaving $\tfrac\kappa2t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ in $\mathcal V_k$) plus $C_6t_k^{-1-\nu}W_k$ with $C_6:=\tfrac{4s^2}{\kappa}[\lambda^2(\alpha-2)^2C_z+(2-\gamma)^2c^2C_P]$.

Martingale forcing. The $m_k$ terms are $[2(2-\gamma)s^2\theta_kk\,t_k+t_k^{2+\nu}]\mathbb E_k\lVert m_k\rVert^2\le(2s^2+1)t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2$ (using $\theta_k\le1$, $k\le t_k$, $2-\gamma<1$, $t_k\ge1$). By (4.1) and Lemma 5.1,
$$(2s^2+1)t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2\le(2s^2+1)\Big[2c^2\sigma^2\frac{t_k^\nu}{b_k}+2L_\Delta^2\frac{t_k^{\nu}}{b_k}\,t_k^2\lVert\bar z^k-\bar z^{k-1}\rVert^2\Big]\le C_7\sigma^2\frac{t_k^\nu}{b_k}+C_8L_\Delta^2\frac{t_k^\nu}{b_k}W_k,$$
with $C_7:=2c^2(2s^2+1)$, $C_8:=2(2s^2+1)C_\Delta$. Collecting terms gives (5.5)–(5.6). The series (5.7) follow from $b_k\ge b_0t_k^q$ and the integral test. $\square$

**Lemma 5.4 (finite horizon).** Let $\bar c:=\max\{1,(c-1)^2\}$. There is a constant $K_*$ depending only on $(k_*,\alpha,\gamma,\lambda,s,L,c,\nu,\bar c,L_\Delta^2/b_0)$ such that
$$\mathbb EW_{k_*}\le K_*\Big(\lVert z^1-z^\star\rVert^2+\lVert z^1-z^0\rVert^2+L^2\lVert\bar z^0-z^\star\rVert^2+\frac{\sigma^2}{b_0}\Big).\tag{5.8}$$

*Proof.* Let $N_k:=\lVert z^k-z^\star\rVert^2+\lVert\Delta_{k-1}\rVert^2+\lVert v_{k-1}\rVert^2+\lVert v_{k-1}-v_{k-2}\rVert^2+\lVert\varepsilon_{k-1}\rVert^2$ for $k\ge2$ and $N_1:=\lVert z^1-z^\star\rVert^2+\lVert z^1-z^0\rVert^2+\lVert v_0\rVert^2+\lVert\varepsilon_0\rVert^2$. For $1\le k<k_*$ each of the following is a consequence of (2.1)–(2.3), (2.5), (2.6), A1 and $\lVert x+y\rVert^2\le2\lVert x\rVert^2+2\lVert y\rVert^2$: $\lVert\bar z^k-z^\star\rVert^2\le3\max\{1,\alpha^2s^2/4\}N_k$; $\lVert V(\bar z^k)\rVert^2\le L^2\lVert\bar z^k-z^\star\rVert^2$; $\lVert\bar z^k-\bar z^{k-1}\rVert^2\le2\lVert\bar z^k-z^k\rVert^2+2s^2\lVert v_{k-1}-v_{k-2}\rVert^2\le C N_k$; $\mathbb E_k\lVert m_k\rVert^2\le2\bar c\,\sigma^2/b_0+2\bar c\,L_\Delta^2CN_k/b_0$; $\mathbb E_k\lVert\varepsilon_k\rVert^2\le\bar c\lVert\varepsilon_{k-1}\rVert^2+\mathbb E_k\lVert m_k\rVert^2$; $\mathbb E_k\lVert v_k\rVert^2\le2L^2\lVert\bar z^k-z^\star\rVert^2+2\mathbb E_k\lVert\varepsilon_k\rVert^2$; $\mathbb E_k\lVert v_k-v_{k-1}\rVert^2\le2\mathbb E_k\lVert v_k\rVert^2+2\lVert v_{k-1}\rVert^2$; $\mathbb E_k\lVert\Delta_k\rVert^2\le2\lVert\bar z^k-z^k\rVert^2+2s^2\mathbb E_k\lVert v_k-v_{k-1}\rVert^2$; $\lVert z^{k+1}-z^\star\rVert^2\le2\lVert z^k-z^\star\rVert^2+2\lVert\Delta_k\rVert^2$. Hence $\mathbb E N_{k+1}\le C_0\,\mathbb EN_k+C_0'\sigma^2/b_0$ with $C_0,C_0'$ depending on $(\alpha,s,L,\bar c,L_\Delta^2/b_0)$, and iterating, $\mathbb EN_{k_*}\le C_0^{k_*-1}\mathbb EN_1+C_0'\tfrac{\sigma^2}{b_0}\sum_{j<k_*}C_0^j$. Moreover $\mathbb EN_1\le\lVert z^1-z^\star\rVert^2+\lVert z^1-z^0\rVert^2+2L^2\lVert\bar z^0-z^\star\rVert^2+3\sigma^2/b_0$ (as $v_0=V(\bar z^0)+\varepsilon_0$, $\mathbb E\lVert\varepsilon_0\rVert^2\le\sigma^2/b_0$). Finally $W_{k_*}$ is a quadratic form in the components of $N_{k_*}$ with coefficients bounded by polynomials in $t_{k_*}$ (the cross term in $F^{k_*}$ is bounded via $|\langle\Delta,d\rangle|\le\lVert\Delta\rVert\lVert v_{k_*-1}-v_{k_*-2}\rVert$ by (2.9)), so $W_{k_*}\le C(k_*)N_{k_*}$. $\square$

## 6. Main theorem

**Theorem 6.1.** Let A1–A3 hold, $\alpha>2$, $0<s<\frac1{2L}$, $\gamma_k=c/(k+\alpha)$ with $c>1$, and $b_k=\lceil b_0(k+\alpha)^q\rceil$ with $q>1$. Fix $\nu\in\big(0,\min\{q-1,\,2(c-1)\}\big)$, parameters $\gamma,\delta_0,\lambda$ as in Lemma 3.4, and $k_*$ as in (5.2). Then:

**(a) Rates in expectation.** For all $k\ge k_*$,
$$\mathbb EW_k\le\overline W:=\exp\Big(C_6T_\nu+C_8L_\Delta^2\frac{S_\nu}{b_0}\Big)\Big(\mathbb EW_{k_*}+C_7\sigma^2\frac{S_\nu}{b_0}\Big),\tag{6.1}$$
with $S_\nu,T_\nu$ from (5.7) and $\mathbb EW_{k_*}$ bounded by (5.8). Consequently, for $k\ge k_*+1$,
$$\mathbb E\lVert V(z^k)\rVert^2\le\frac{C_V\overline W}{k^2},\quad \mathbb E\lVert V(\bar z^k)\rVert^2\le\frac{C_V'\overline W}{k^2},\quad \mathbb E\lVert z^{k}-z^{k-1}\rVert^2\le\frac{\overline W}{c_2k^2},\quad \mathbb E\lVert\varepsilon_k\rVert^2\le\frac{\overline W}{t_k^{2+\nu}},\tag{6.2}$$
where $C_V:=3\big[s^2L^2/B_1+c_4^2/(\gamma s)^2+1\big]$, $C_V':=2\big[c_4^2/(\gamma s)^2+1\big]$, and $c_2,c_4$ are as in Lemma 5.1. Moreover
$$\sum_{k\ge1}k\,\mathbb E\lVert V(\bar z^k)\rVert^2<\infty,\quad\sum_{k\ge1}k\,\mathbb E\lVert V(z^k)\rVert^2<\infty,\quad\sum_{k\ge1}k^2\,\mathbb E\lVert v_k-v_{k-1}\rVert^2<\infty,\quad\sum_{k\ge1}k^{1+\nu}\mathbb E\lVert\varepsilon_k\rVert^2<\infty .\tag{6.3}$$

**(b) Almost-sure summability.** Almost surely,
$$\sum_k\langle\bar z^k-z^\star,V(\bar z^k)\rangle<\infty,\quad\sum_kk\lVert V(\bar z^k)\rVert^2<\infty,\quad\sum_kk\lVert V(z^k)\rVert^2<\infty,\quad\sum_kk\lVert z^{k+1}-z^k\rVert^2<\infty,$$
$$\sum_kk^2\lVert v_k-v_{k-1}\rVert^2<\infty,\quad\sum_kk^2\lVert V(\bar z^k)-V(\bar z^{k-1})\rVert^2<\infty,\quad\sum_kk^{1+\nu}\lVert\varepsilon_k\rVert^2<\infty,\quad\sum_k\lVert\varepsilon_k\rVert<\infty,$$
and $\sup_k\big(\lVert z^k-z^\star\rVert+k\lVert z^{k+1}-z^k\rVert+k\lVert V(\bar z^k)\rVert+k\lVert V(z^k)\rVert+k^{1+\nu/2}\lVert\varepsilon_k\rVert\big)<\infty$.

**(c) Almost-sure $o(1/k)$ rates.** Almost surely,
$$k\lVert z^{k+1}-z^k\rVert\to0,\qquad k\lVert V(\bar z^k)\rVert\to0,\qquad k\lVert V(z^k)\rVert\to0,\qquad k\langle z^k-z^\star,V(z^k)\rangle\to0,\qquad k^{1+\nu/2}\lVert\varepsilon_k\rVert\to0 .$$

**(d) Weak convergence.** If $\mathcal H$ is separable, there is a $Z$-valued random variable $z^\infty$ such that $z^k\rightharpoonup z^\infty$ and $\bar z^k\rightharpoonup z^\infty$ almost surely.

The constants $C_6,C_7,C_8,C_V,C_V',c_2,c_4,B_1$ depend only on $(\alpha,\gamma,\lambda,\delta_0,s,L,c,\nu)$; $k_*$ depends in addition on the FoCM thresholds $k_2(\lambda),k_3$. The dependence of the bound (6.2) on the data is through $\overline W$: linear in $\lVert z^1-z^\star\rVert^2+\lVert z^1-z^0\rVert^2+L^2\lVert\bar z^0-z^\star\rVert^2+\sigma^2/b_0$ (via (5.8) and $C_7\sigma^2S_\nu/b_0$), with $S_\nu\asymp(q-1-\nu)^{-1}$ as $q\downarrow1+\nu$, and exponential in $L_\Delta^2S_\nu/b_0$.

### Proof of (a)

Taking full expectations in (5.5) and dropping $\mathcal V_k\ge0$: $\mathbb EW_{k+1}\le(1+a_k)\mathbb EW_k+r_k$ for $k\ge k_*$. With $\Pi_k:=\prod_{j=k_*}^{k-1}(1+a_j)\ge1$, $\mathbb EW_k/\Pi_k\le\mathbb EW_{k-1}/\Pi_{k-1}+r_{k-1}/\Pi_k\le\mathbb EW_{k_*}+\sum_{j<k}r_j$, and $\Pi_k\le\exp(\sum_ja_j)$; (5.7) gives (6.1).

For (6.2): by (2.9) and $v_{k-1}=V(\bar z^{k-1})+\varepsilon_{k-1}$, $\lVert V(z^k)\rVert\le sL\lVert v_{k-1}-v_{k-2}\rVert+\lVert v_{k-1}\rVert+\lVert\varepsilon_{k-1}\rVert$; so $k^2\lVert V(z^k)\rVert^2\le3[s^2L^2t_k^2\lVert v_{k-1}-v_{k-2}\rVert^2+k^2\lVert v_{k-1}\rVert^2+t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2]\le C_VW_k$ by Lemma 5.1's proof (note $k\le t_{k-1}\le t_{k-1}^{1+\nu/2}$ since $\alpha>2$). Similarly $k^2\lVert V(\bar z^k)\rVert^2\le2k^2\lVert v_k\rVert^2+2k^2\lVert\varepsilon_k\rVert^2\le C_V'W_{k+1}$ and $k^2\lVert\Delta_{k-1}\rVert^2\le W_k/c_2$, $t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2\le W_k$. Take expectations and use (6.1).

For (6.3): from (5.5), $\mathbb E\mathcal V_k\le(1+a_k)\mathbb EW_k-\mathbb EW_{k+1}+r_k$; summing over $k\ge k_*$ gives $\sum_k\mathbb E\mathcal V_k\le\overline W\big(1+\sum_ka_k\big)+\sum_kr_k<\infty$. Each term of (5.6) is therefore summable in expectation; in particular $\sum_kk\mathbb E\lVert v_k\rVert^2$, $\sum_k(k+1)^2\mathbb E\lVert v_k-v_{k-1}\rVert^2$, $\sum_kk\mathbb E\lVert\Delta_k\rVert^2$, $\sum_kt_k^{1+\nu}\mathbb E\lVert\varepsilon_{k-1}\rVert^2$ are finite, and the bounds $k\lVert V(\bar z^k)\rVert^2\le2k\lVert v_k\rVert^2+2k\lVert\varepsilon_k\rVert^2$, $k\lVert V(z^k)\rVert^2\le3[s^2L^2k\lVert v_{k-1}-v_{k-2}\rVert^2+k\lVert v_{k-1}\rVert^2+k\lVert\varepsilon_{k-1}\rVert^2]$ give the rest. $\square$

### Proof of (b)

Apply the Robbins–Siegmund lemma (§9.1) to (5.5) on $k\ge k_*$ with $U_k=W_k\ge0$, $\alpha_k=a_k$, $V_k=\mathcal V_k$, $R_k=r_k$ (deterministic summable). Then $W_k\to W_\infty<\infty$ a.s. and $\sum_k\mathcal V_k<\infty$ a.s. Reading off (5.6): $\sum_k\langle\bar z^k-z^\star,V(\bar z^k)\rangle<\infty$, $\sum_kt_k^2\lVert v_{k-1}-v_{k-2}\rVert^2<\infty$, $\sum_kt_k\lVert\Delta_{k-1}\rVert^2<\infty$, $\sum_kt_k\lVert v_{k-1}\rVert^2<\infty$, $\sum_kt_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2<\infty$, all a.s. (These are the $\mathcal F_k$-measurable terms; the conditional-expectation terms are not needed, which is why the auxiliary $B_i$-terms were added to $W_k$.) Boundedness of $W_k$ and Lemma 5.1 give the $\sup$ statement (with $k\lVert V(z^k)\rVert$, $k\lVert V(\bar z^k)\rVert$ bounded as in the proof of (a)). Cauchy–Schwarz gives $\sum_k\lVert\varepsilon_k\rVert\le(\sum_kt_{k+1}^{1+\nu}\lVert\varepsilon_k\rVert^2)^{1/2}(\sum_kt_{k+1}^{-1-\nu})^{1/2}<\infty$ a.s. The sums with $V(\bar z^k)$, $V(z^k)$ follow as in (a). Finally, $\mathbb E\sum_{k\ge k_*}k^2\lVert m_k\rVert^2=\sum_k\mathbb E[k^2\mathbb E_k\lVert m_k\rVert^2]\le\sum_k\big[2c^2\sigma^2/b_k+2L_\Delta^2C_\Delta\overline W/b_k\big]<\infty$ by (4.1), Lemma 5.1 and (6.1), so $\sum_kk^2\lVert m_k\rVert^2<\infty$ a.s.; with $\varepsilon_k-\varepsilon_{k-1}=-\gamma_k\varepsilon_{k-1}+m_k$ and $k^2\gamma_k^2\le c^2$, $\sum_kk^2\lVert\varepsilon_k-\varepsilon_{k-1}\rVert^2<\infty$ a.s., hence $\sum_kk^2\lVert V(\bar z^k)-V(\bar z^{k-1})\rVert^2\le2\sum_kk^2\lVert v_k-v_{k-1}\rVert^2+2\sum_kk^2\lVert\varepsilon_k-\varepsilon_{k-1}\rVert^2<\infty$ a.s. $\square$

### Proof of (c)

*Step 1: $t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2\to0$ a.s.* Let $X_k:=t_{k-1}^{2+\nu}\lVert\varepsilon_{k-1}\rVert^2$. By (4.3), (4.1), Lemma 5.1, $\mathbb E_kX_{k+1}\le X_k-\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2+R_k$ with $R_k:=2c^2\sigma^2t_k^\nu/b_k+2L_\Delta^2C_\Delta(t_k^\nu/b_k)W_k$; $\sum_kR_k<\infty$ a.s. because $\sup_kW_k<\infty$ a.s. and $\sum_kt_k^\nu/b_k<\infty$. Robbins–Siegmund gives $X_k\to X_\infty$ a.s. Since $t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2=X_kt_k^{1+\nu}/t_{k-1}^{2+\nu}\ge X_k/t_k$, part (b) gives $\sum_kX_k/t_k<\infty$ a.s.; as $\sum_k1/t_k=\infty$, $X_\infty=0$ a.s. Hence $k^{1+\nu/2}\lVert\varepsilon_k\rVert\to0$ a.s.

*Step 2: $\lim_kF_\lambda^k=\lim_kE_\lambda^k=W_\infty$ a.s.* The three $B_i$-terms in (5.1) are a.s. summable, hence tend to $0$; with Step 1, $F_\lambda^k=W_k-o(1)\to W_\infty$. Next,
$$E_\lambda^k-F_\lambda^k=2(2-\gamma)sk^2\langle\Delta_{k-1},d_k\rangle-\tfrac12(2-\gamma)s^2k^{3/2}(2sL\sqrt k+\alpha)\lVert v_{k-1}-v_{k-2}\rVert^2+\tfrac12\lambda(\alpha-2)s^2\Big(2-\frac\alpha{t_k}\Big)\lVert v_{k-1}\rVert^2 .$$
By (2.9), $k^2|\langle\Delta_{k-1},d_k\rangle|\le sL\,(k\lVert\Delta_{k-1}\rVert)(k\lVert v_{k-1}-v_{k-2}\rVert)\to0$ a.s. (bounded times a null sequence, as $\sum_kk^2\lVert v_{k-1}-v_{k-2}\rVert^2<\infty$); the other two terms tend to $0$ a.s. by (b). So $E_\lambda^k\to W_\infty$ a.s.

*Step 3: $\lim_k\hat p_k$ exists a.s.* Set
$$\hat p_k:=\tfrac12(\alpha-1)\lVert z^k-z^\star\rVert^2+k\langle z^k-z^\star,\Delta_{k-1}+sv_{k-1}\rangle,\qquad \hat h_k:=\frac{k^2}{2}\Big[\lVert2\Delta_{k-1}+\gamma sv_{k-1}\rVert^2+(2-\gamma)\gamma s^2\lVert v_{k-1}\rVert^2\Big].$$
Expanding Definition 3.1 ($\tfrac12\lVert u^k_\lambda\rVert^2=2\lambda^2\lVert z^k-z^\star\rVert^2+2\lambda\langle z^k-z^\star,2k\Delta_{k-1}+\gamma skv_{k-1}\rangle+\tfrac12\lVert2k\Delta_{k-1}+\gamma skv_{k-1}\rVert^2$, and $k(\gamma k+\alpha)=\gamma k^2+\alpha k$) gives the identity, valid for every $\lambda$,
$$E_\lambda^k=4\lambda\hat p_k+\tfrac12(2-\gamma)\alpha s^2k\lVert v_{k-1}\rVert^2+\hat h_k,\tag{6.4}$$
in which $\hat p_k,\hat h_k$ do not depend on $\lambda$ (the $\lambda$-linear terms are $2\lambda(\alpha-1)\lVert z^k-z^\star\rVert^2+4\lambda k\langle z^k-z^\star,\Delta_{k-1}\rangle+[2\lambda\gamma+2(2-\gamma)\lambda]sk\langle z^k-z^\star,v_{k-1}\rangle=4\lambda\hat p_k$). Lemma 3.4 provides an open interval $(\underline\lambda,\overline\lambda)$; pick $\lambda_1<\lambda_2$ in it and run §5 for both (with $k_*$ the larger of the two thresholds). By Step 2 both $E^k_{\lambda_i}$ converge a.s., so
$$\hat p_k=\frac{E_{\lambda_2}^k-E_{\lambda_1}^k}{4(\lambda_2-\lambda_1)}\quad\text{converges a.s.}$$
This is the device of FoCM Theorem 11, (49) (`fast_ogda.txt` l.1380); it is what makes the $o(1/k)$ rates accessible without an independent proof of iterate convergence.

*Step 4: $\hat h_k\to0$ a.s.* By (6.4), $\hat h_k=E_{\lambda_1}^k-4\lambda_1\hat p_k-\tfrac12(2-\gamma)\alpha s^2k\lVert v_{k-1}\rVert^2$ converges a.s. ($k\lVert v_{k-1}\rVert^2\le\sup_j(j^2\lVert v_{j-1}\rVert^2)/k\to0$). Moreover $\hat h_k/k\le4k\lVert\Delta_{k-1}\rVert^2+\tfrac12(2+\gamma)\gamma s^2k\lVert v_{k-1}\rVert^2$, which is a.s. summable by (b). A convergent sequence $(\hat h_k)$ with $\sum_k\hat h_k/k<\infty$ and $\sum_k1/k=\infty$ has limit $0$.

*Step 5: conclusions.* $\hat h_k\to0$ gives $k\lVert v_{k-1}\rVert\to0$ and $k\lVert2\Delta_{k-1}+\gamma sv_{k-1}\rVert\to0$, hence $k\lVert\Delta_{k-1}\rVert\to0$ a.s. Then $k\lVert V(\bar z^k)\rVert\le k\lVert v_k\rVert+k\lVert\varepsilon_k\rVert\to0$ (Step 1 for the error), $k\lVert V(z^k)\rVert\le sL\,k\lVert v_{k-1}-v_{k-2}\rVert+k\lVert V(\bar z^{k-1})\rVert\to0$ by (2.9), and $k|\langle z^k-z^\star,V(z^k)\rangle|\le\lVert z^k-z^\star\rVert\,k\lVert V(z^k)\rVert\to0$ a.s. $\square$

### Proof of (d)

*Step 1: $\lim_k\lVert z^k-z\rVert$ exists a.s. for each fixed $z\in Z$.* Run §§5–6(c) with anchor $z^\star:=z$. Define
$$\hat q_k:=\tfrac12\lVert z^k-z\rVert^2+s\sum_{i=1}^k\langle z^i-z,v_{i-1}\rangle .$$
Since $\hat q_k-\hat q_{k-1}=\langle z^k-z,\Delta_{k-1}\rangle-\tfrac12\lVert\Delta_{k-1}\rVert^2+s\langle z^k-z,v_{k-1}\rangle$, one gets for $k\ge2$
$$(\alpha-1)\hat q_k+k(\hat q_k-\hat q_{k-1})=\hat p_k+(\alpha-1)s\sum_{i=1}^k\langle z^i-z,v_{i-1}\rangle-\frac k2\lVert\Delta_{k-1}\rVert^2 .\tag{6.5}$$
The series converges absolutely a.s.: $\langle z^i-z,v_{i-1}\rangle=\langle z^i-\bar z^{i-1},v_{i-1}\rangle+\langle\bar z^{i-1}-z,V(\bar z^{i-1})\rangle+\langle\bar z^{i-1}-z,\varepsilon_{i-1}\rangle$, where by (2.3) $|\langle z^i-\bar z^{i-1},v_{i-1}\rangle|\le s\lVert v_{i-1}-v_{i-2}\rVert\lVert v_{i-1}\rVert\le\tfrac s2(\lVert v_{i-1}-v_{i-2}\rVert^2+\lVert v_{i-1}\rVert^2)$ is summable, the second term is nonnegative and summable by (b), and $|\langle\bar z^{i-1}-z,\varepsilon_{i-1}\rangle|\le\sup_j\lVert\bar z^j-z\rVert\,\lVert\varepsilon_{i-1}\rVert$ is summable by (b). By (c), $\hat p_k$ converges and $k\lVert\Delta_{k-1}\rVert^2\to0$ a.s. Hence the right side of (6.5) converges a.s. to some $\ell$. Also $\hat q_{k+1}-\hat q_k\to0$ a.s. (each term of the increment tends to $0$), so
$$\hat q_{k+1}+\frac{k}{\alpha-1}(\hat q_{k+1}-\hat q_k)=\frac{1}{\alpha-1}\Big[(\alpha-1)\hat q_{k+1}+(k+1)(\hat q_{k+1}-\hat q_k)\Big]-\frac{\hat q_{k+1}-\hat q_k}{\alpha-1}\to\frac{\ell}{\alpha-1}\quad\text{a.s.}$$
$(\hat q_k)$ is a.s. bounded (bounded iterates, convergent series). FoCM Lemma A.5 (§9.3) with $a=\alpha-1\ge1$, applied pathwise, gives $\hat q_k\to\ell/(\alpha-1)$ a.s., and therefore $\lim_k\lVert z^k-z\rVert^2=2\lim_k\hat q_k-2s\sum_{i\ge1}\langle z^i-z,v_{i-1}\rangle$ exists a.s.

*Step 2: simultaneity over $Z$.* $Z$ is a closed subset of the separable space $\mathcal H$, hence has a countable dense subset $Z_0$. Let $\Omega_0$ be the intersection over $z\in Z_0$ of the a.s. events of Step 1, intersected with the a.s. events of (b) and (c) for one fixed anchor; $\mathbb P(\Omega_0)=1$. On $\Omega_0$, for $z^\star\in Z$ and $\eta>0$ choose $z\in Z_0$ with $\lVert z-z^\star\rVert\le\eta$; then $\big|\lVert z^k-z^\star\rVert-\lVert z^k-z\rVert\big|\le\eta$, so $\limsup_k\lVert z^k-z^\star\rVert-\liminf_k\lVert z^k-z^\star\rVert\le2\eta$. Thus $\lim_k\lVert z^k-z^\star\rVert$ exists for every $z^\star\in Z$ on $\Omega_0$.

*Step 3: weak cluster points lie in $Z$.* On $\Omega_0$, $(z^k)$ is bounded and $V(z^k)\to0$ strongly by (c). Let $z^{k_n}\rightharpoonup\tilde z$. For any $y\in\mathcal H$, monotonicity gives $0\le\langle y-z^{k_n},V(y)-V(z^{k_n})\rangle=\langle y-z^{k_n},V(y)\rangle-\langle y-z^{k_n},V(z^{k_n})\rangle$; the first term tends to $\langle y-\tilde z,V(y)\rangle$ and the second is bounded by $\sup_n\lVert y-z^{k_n}\rVert\,\lVert V(z^{k_n})\rVert\to0$. Hence $\langle y-\tilde z,V(y)\rangle\ge0$ for all $y$. With $y=\tilde z+\tau w$, $\tau>0$: $\langle w,V(\tilde z+\tau w)\rangle\ge0$; letting $\tau\downarrow0$ and using continuity of $V$, $\langle w,V(\tilde z)\rangle\ge0$ for all $w\in\mathcal H$, so $V(\tilde z)=0$.

*Step 4: Opial.* Steps 2–3 are hypotheses (i)–(ii) of Opial's lemma (§9.2) on $\Omega_0$; thus $z^k\rightharpoonup z^\infty(\omega)\in Z$ for $\omega\in\Omega_0$. For every $e\in\mathcal H$, $\langle z^\infty,e\rangle=\lim_k\langle z^k,e\rangle$ is a pointwise limit of random variables, so $z^\infty$ is weakly measurable, hence Borel measurable because $\mathcal H$ is separable (Pettis measurability theorem). Finally $\lVert\bar z^k-z^k\rVert\le\lVert\Delta_{k-1}\rVert+\tfrac{\alpha s}{2t_k}\lVert v_{k-1}\rVert\to0$ a.s., so $\bar z^k\rightharpoonup z^\infty$ as well. $\square$

This is the argument of Combettes–Pesquet (SIAM J. Optim. 2015, stochastic quasi-Fejér sequences; the bibliographic entry exists at `fast_ogda.txt` l.2291; their Proposition 2.3 (number unverified)) specialized to the present situation; the proof above is self-contained.

## 7. Sharp rate of the estimator error

**Corollary 7.1.** Under the assumptions of Theorem 6.1 suppose in addition $2c>1+q$. Then there are $k_{**}\ge k_*$ and $M<\infty$ with
$$\mathbb E\lVert\varepsilon_k\rVert^2\le\frac{M}{t_k^{1+q}}\le\frac{M}{b_0}\cdot\frac{1}{t_k\,b_k}\cdot\frac{b_k}{b_0t_k^{q}}\qquad(k\ge k_{**}),$$
i.e. $\mathbb E\lVert\varepsilon_k\rVert^2=O\big(1/(k\,b_k)\big)$, which is the scaling predicted in BRIEF §5. One may take $M:=\max\{t_{k_{**}}^{1+q}\mathbb E\lVert\varepsilon_{k_{**}}\rVert^2,\ 2A/(b_0(2c-1-q))\}$ with $A:=2c^2\sigma^2+2L_\Delta^2C_\Delta\overline W$.

*Proof.* Let $e_k:=\mathbb E\lVert\varepsilon_k\rVert^2$. By (4.1), Lemma 5.1 and (6.1), for $k\ge k_*$, $e_k\le(1-c/t_k)^2e_{k-1}+A\,t_k^{-2}/b_k\le(1-c/t_k)^2e_{k-1}+(A/b_0)t_k^{-2-q}$. Put $x:=1/t_k\le\tfrac12$ and $r:=1+q$. Taylor's formula with Lagrange remainder gives $(1-x)^{-r}\le1+rx+C_rx^2$ with $C_r:=r(r+1)2^{r+1}$ for $x\in[0,\tfrac12]$, hence $(1-cx)^2(1-x)^{-r}\le1-(2c-r)x+C'x^2$ with $C':=c^2+C_r+2c\,r+c^2r+c^2C_r$ (all cross products of the two expansions are bounded by this constant for $x\le\tfrac12$). Choose $k_{**}\ge k_*$ with $t_{k_{**}}\ge\max\{2,\,2C'/(2c-r)\}$ and $M$ as stated. Induction: if $e_{k-1}\le Mt_{k-1}^{-r}$ then
$$\frac{e_k}{Mt_k^{-r}}\le(1-cx)^2(1-x)^{-r}+\frac{A}{Mb_0}x\le1-(2c-r)x+C'x^2+\frac{2c-r}{2}x\le1-\frac{2c-r}{2}x+C'x^2\le1,$$
as $C'x\le(2c-r)/2$. $\square$

If $2c<1+q$ the same recursion gives only $e_k=O(t_k^{-2c})$; this does not affect Theorem 6.1, whose proof uses the weaker bound $e_k=O(t_k^{-2-\nu})$.

## 8. Remarks

**8.1 Comparison with VAPEG (Tran-Dinh–Nguyen-Trung, arXiv 2508.16791v2) and VFOSA (Tran-Dinh, JMLR 2025).** VAPEG Theorem 3.1–3.2 (`vfog.txt` l.608–660) assume the error condition (15) (l.576): $\mathbb E_k\lVert e^k\rVert^2\le\mathbb E_k\Delta_k$, $\mathbb E_k\Delta_k\le(1-\kappa)\Delta_{k-1}+\Theta L^2\lVert x^k-y^{k-1}\rVert^2+\delta_k/t_k^2$ with a *constant* $\kappa>\frac{2s+1}{(s+1)^2}$ and $\sum_k\delta_k<\infty$. For the plain mini-batch ($\kappa=1$) this is $\sum_kt_k^2\sigma^2/b_k<\infty$, i.e. $q>3$ (Corollary 3.4; VFOSA Remark 15, `vr_splitting.txt` l.1300, states the same $\sigma_k^2=O(k^{-3-\omega})$). The constant lower bound on $\kappa$ is used at l.1887–1906: the Lyapunov term $\Lambda_0\eta(1-\kappa)(s+1)^2t_{k-1}^2\Delta_{k-1}/s^2$ has the fixed weight $t^2$ and the contraction $(1-\kappa)$ must beat the weight-growth factor $t_k^2/t_{k-1}^2\le(s+1)^2/s^2$. STORM with $\gamma_k=c/t_k$ has $\kappa_k=1-(1-\gamma_k)^2\approx2c/t_k\to0$ and does **not** satisfy (15) with a constant $\kappa$. Lemma 4.2 replaces the constant-contraction accounting by the exact comparison of $(1-\gamma_k)^2$ with $(t_k/t_{k-1})^{2+\nu}$, which is favourable precisely when $c>1+\nu/2$, and turns the surplus into the dissipation $\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$. Two further differences: (i) in VAPEG the full error $e^k$ enters quadratically with weight $t_k^2$ (the $b_k\lVert e^k\rVert^2$, $\hat b_k\lVert\hat e^k\rVert^2$ terms of Lemma 5.1, l.960–975); in Lemma 3.2 no quadratic error term appears at all, and the only $k^2$-weighted error term is $k\,t_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle$, whose martingale part carries the factor $\gamma_k^2=c^2/t_k^2$ in (4.1); (ii) the re-injection term $L_\Delta^2\lVert\bar z^k-\bar z^{k-1}\rVert^2/b_k$ is harmless for every $q>0$ once it is multiplied by $t_k^{2+\nu}$, because $t_k^2\lVert\bar z^k-\bar z^{k-1}\rVert^2\le C_\Delta W_k$ (Lemma 5.1) makes it a multiplicative term $C_8L_\Delta^2(t_k^\nu/b_k)W_k$; this is the analogue of VAPEG's $\Theta L^2\lVert x^k-y^{k-1}\rVert^2$ term, handled there with the $\omega\eta L^2t_{k-1}^2\lVert x^k-y^{k-1}\rVert^2$ Lyapunov term.

**8.2 Sanity check $\gamma_k\equiv1$ (plain mini-batch).** With $\gamma_k\equiv1$, $\varepsilon_k=m_k=\delta_k(\bar z^k)$, $\mathbb E_k\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$, and Lemma 4.2 is void (no contraction, hence no $k^{1+\nu}\lVert\varepsilon\rVert^2$ dissipation). The present organization then fails to close for the following precise reason: in $\mathbb E_k(\mathrm{E2})$ of (5.4), $k\,t_k\gamma_k$ becomes $k\,t_k$ and the predictable cross term is $2(2-\gamma)s\,k\,t_k\langle P_k',\varepsilon_{k-1}\rangle$ with $\lVert P_k'\rVert\asymp1/k$, i.e. of size $k\lVert\varepsilon_{k-1}\rVert\asymp k/\sqrt{b_k}$, which is summable only for $q>4$. The remedy is a different bookkeeping (Route II): keep the error inside the regularization term, i.e. replace $d_k$ by $\hat d_k:=V(z^k)-v_{k-1}=d_k-\varepsilon_{k-1}$ in $F^k_\lambda$. Then Step 3 of Lemma 3.2 produces no (E2) at all, and the error enters only through $\lVert\hat d_{k+1}\rVert\le sL\lVert v_k-v_{k-1}\rVert+\lVert\varepsilon_k\rVert$ in the three Young/Cauchy–Schwarz bounds of Step 3 and in Lemma 3.3: quadratic terms of weights $k^{3/2}\lVert\varepsilon_k\rVert^2$, $k^{3/2}\lVert\varepsilon_{k-1}\rVert^2$ and $k^2\lVert v_k-v_{k-1}\rVert\lVert\varepsilon_{k-1}\rVert\le\rho k^2\lVert v_k-v_{k-1}\rVert^2+k^2\lVert\varepsilon_{k-1}\rVert^2/(4\rho)$, plus the martingale part of (E1). With $\mathbb E\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$ these are summable exactly when $\sum_kk^2/b_k<\infty$, i.e. $q>3$, reproducing VAPEG Cor. 3.4 / VFOSA Rem. 15 for the Fast OGDA parametrization. Applied to STORM, Route II gives only $q>2$ (the $k^2\lVert\varepsilon_{k-1}\rVert^2$ term with $\mathbb E\lVert\varepsilon_k\rVert^2\asymp1/(kb_k)$), which is the fallback threshold of BRIEF §7; Route I (this note) is what gains the last unit. **GAP:** the Route II proof for $\gamma_k\equiv1$ is not written out here; the term-by-term count above is the complete list of error entry points, but the Lyapunov modification for the lower bound of $\hat F^k_\lambda$ (the $\hat d_k$ cross term is no longer controlled by $sL\lVert v_{k-1}-v_{k-2}\rVert$ alone) must be checked.

**8.3 Where the Fast OGDA parametrization matters.** In (2.1)–(2.3) the estimator enters in two ways: in the OGDA correction $-s\theta_k(v_k-v_{k-1})$ with a *constant* step acting on the *difference*, and in the anchor/extrapolation term $-\frac{\alpha s}{2t_k}v_{k-1}$ with a step of order $1/k$ acting on the estimator itself. Correspondingly the energy identity (3.1) carries the $k^2$ weight only on $\lVert v_k-v_{k-1}\rVert^2$ and $\langle\Delta_k,v_k-v_{k-1}\rangle$, and the $O(1)$ weight on the anchor term $\langle z^{k+1}-z^\star,v_k\rangle$ (from $u^{k+1}_\lambda-u^k_\lambda=(2-\alpha)sv_k$). This is what produces the two-term error structure (E1)–(E2) with no $k^2\lVert\varepsilon_k\rVert^2$ term. In a NAG/VAPEG-type parametrization the main step $x^{k+1}=\hat x^k-\eta\,\widetilde Gy^k+\dots$ applies a constant step to the estimator itself, and the $t_k^2$-weighted quadratic term $\lVert w^{k+1}-\hat w^{k+1}\rVert^2$ of VAPEG Lemma 5.1 contains the full error; a STORM estimator there would still face $\sum_kt_k^2\mathbb E\lVert e^k\rVert^2\asymp\sum_kt_k/b_k$, i.e. $q>2$ (this is the heuristic middle rung of BRIEF §5; not proved here, but the location of the obstruction is the same quadratic term).

**8.4 The cancellation $c=\alpha/2$ is not needed.** BRIEF §5 suggested that the predictable part of the injected noise is $\approx\frac{s(c-\alpha/2)}{k}\varepsilon_{k-1}$ and might be cancelled by $c=\alpha/2$. In the energy bookkeeping the predictable error terms are $-2\lambda(\alpha-2)s(1-\gamma_k)\langle\bar z^k-z^\star,\varepsilon_{k-1}\rangle$ and $2(2-\gamma)sc\,k\langle P_k,\varepsilon_{k-1}\rangle$; they pair $\varepsilon_{k-1}$ with two different vectors ($\bar z^k-z^\star$ and $kP_k\approx k\Delta_k$) and do not cancel for any $c$. They are both $O(\lVert\varepsilon_{k-1}\rVert)$ and are absorbed by the dissipation $\kappa t_k^{1+\nu}\lVert\varepsilon_{k-1}\rVert^2$ via Young at the price of the summable multiplicative factor $C_6t_k^{-1-\nu}$ in (5.5). The only requirement on $c$ is $c>1$ (so that some $\nu>0$ with $c>1+\nu/2$ exists); $c=\alpha/2>1$ is admissible. Conversely $c\le1$ is excluded by this proof: for $c<1$, Corollary 7.1's recursion gives $\mathbb E\lVert\varepsilon_k\rVert^2\gtrsim t_k^{-2c}$ on instances with $\sigma>0$, so $k^2\mathbb E\lVert\varepsilon_k\rVert^2\to\infty$ and the estimator is not $o(1/k)$-accurate in $L^2$; (a) cannot be reached through $v_k$.

**8.5 Where $q>1$ is used, and what fails for $q\le1$.** The threshold enters only through $\sum_kt_k^\nu/b_k<\infty$ in (5.7), i.e. through the forcing $t_k^{2+\nu}\mathbb E_k\lVert m_k\rVert^2\ge t_k^{\nu}\gamma_k^2\sigma^2 t_k^2/b_k$ of the weighted error $t_k^{2+\nu}\lVert\varepsilon_k\rVert^2$ and the matching multiplicative re-injection term. For $q=1$ and $\nu=0$ this is $\sum_k\sigma^2/b_k\asymp\sum_k1/k=\infty$: the $k^2$-weighted estimator error is not summable, consistent with $\sum_kk\,\mathbb E\lVert\varepsilon_k\rVert^2\asymp\sum_k1/b_k$ diverging logarithmically (Corollary 7.1). This matches the information-theoretic requirement $n_k/k^2\to\infty$ of BRIEF §7 (treated in the lower-bound task, not here).

**8.6 Sample complexity.** Two batch evaluations per iteration give $n_k=2\sum_{j\le k}b_j\asymp k^{1+q}$ samples after $k$ iterations, so (6.2) reads $\mathbb E\lVert V(z^k)\rVert^2=O\big(n_k^{-2/(1+q)}\big)$ and the number of samples to reach $\mathbb E\lVert V(z^k)\rVert^2\le\epsilon^2$ is $O(\epsilon^{-(1+q)})$, approaching $\epsilon^{-2}$ as $q\downarrow1$. The iterate-based rates (c) are unaffected by $q$.

**8.7 Scope.** The composite inclusion $0\in F(z)+A(z)$ is not treated; Lemma 3.2 uses monotonicity of $V$ at the pairs $(\bar z^k,z^\star)$ and $(z^{k+1},z^k)$ and Lipschitz continuity only along the step $z^{k+1}-\bar z^k$, so a resolvent version would have to reproduce these two inequalities for $F+A$. Also not treated: adaptive (data-dependent) batch sizes, and biased oracles.

## 9. Standard results used (exact forms)

**9.1 Robbins–Siegmund (as stated in `vfog.txt` Lemma A.3, l.1656, citing Robbins–Siegmund 1971).** Let $(U_k),(\alpha_k),(V_k),(R_k)$ be nonnegative integrable random variables adapted to $(\mathcal F_k)$ with $\sum_k\alpha_k<\infty$ and $\sum_kR_k<\infty$ a.s., and $\mathbb E[U_{k+1}\mid\mathcal F_k]\le(1+\alpha_k)U_k-V_k+R_k$ a.s. for all $k$. Then $U_k$ converges a.s. to a finite nonnegative random variable and $\sum_kV_k<\infty$ a.s. (Used in §6(b) with deterministic $\alpha_k,R_k$, and in §6(c) Step 1 with random summable $R_k$.)

**9.2 Opial's lemma (FoCM Lemma A.3, `fast_ogda.txt` l.2457).** Let $S\neq\emptyset$ and $(z^k)\subset\mathcal H$ with (i) $\lim_k\lVert z^k-z\rVert$ exists for every $z\in S$, (ii) every weak sequential cluster point of $(z^k)$ lies in $S$. Then $z^k$ converges weakly to a point of $S$.

**9.3 Discrete Attouch-type lemma (FoCM Lemma A.5, l.2474, proof l.2480–2610).** Let $a\ge1$ and $(q_k)$ be a bounded real (or $\mathcal H$-valued) sequence with $\lim_k\big(q_{k+1}+\frac ka(q_{k+1}-q_k)\big)=\ell$. Then $\lim_kq_k=\ell$.

**9.4 Quadratic forms (FoCM Lemma A.7, l.2627).** Let $a\neq0$, $b^2-ac\le0$. If $a>0$ then $a\lVert x\rVert^2+2b\langle x,y\rangle+c\lVert y\rVert^2\ge0$; if $a<0$ then $\le0$, for all $x,y\in\mathcal H$.

**9.5 Elementary.** Bernoulli: $(1-x)^r\ge1-rx$ for $r\ge1$, $x\in[0,1]$. Young: $2\langle x,y\rangle\le\eta\lVert x\rVert^2+\eta^{-1}\lVert y\rVert^2$. Taylor bound used in Corollary 7.1: for $r>0$, $x\in[0,\tfrac12]$, $(1-x)^{-r}\le1+rx+r(r+1)2^{r+1}x^2$ (Lagrange remainder $\tfrac{r(r+1)}2(1-\xi)^{-r-2}x^2$ with $(1-\xi)^{-r-2}\le2^{r+2}$).

**9.6 Pettis measurability theorem.** In a separable Hilbert space, a weakly measurable map is Borel measurable. (Standard; used only to call $z^\infty$ a random variable.)

**9.7 Deterministic input (FoCM 2025, Boţ–Csetnek–Nguyen).** Lemma 13 (l.1712), Lemma 14 (l.1776), Theorem 15 (l.1815), Theorem 16 (l.2048), Theorem 17 (l.2118), proofs of Lemmas 13–14 (l.2947–3700). All used statements were read in the local file; the identity (89) was re-derived by hand in Lemma 3.1.
