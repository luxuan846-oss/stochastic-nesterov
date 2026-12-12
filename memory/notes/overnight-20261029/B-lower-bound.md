# B. Statistical lower bound under a sampling schedule: $n_k/k^2\to\infty$ is necessary

## 0. Status table

| # | Claim | Status | Where |
|---|---|---|---|
| 1 | The Gaussian location family lies in $\mathcal P(L,L_\Delta,\sigma,D)$ for every $L_\Delta\ge0$ (noise variance exactly $\sigma^2$, noise-Lipschitz constant $0$) | PROVED | Lemma 1.6 |
| 2 | Re-queries carry no information: for every $\mathsf A\in\mathcal A(b)$, $z^k$ is a $\theta$-free measurable function of the internal randomness and of $n_k$ i.i.d. $N(\theta,\sigma^2/L^2)$ observations, for any number of queries at any history-measurable points | PROVED | Lemma 2.1 |
| 3 | van Trees inequality, exact form used (Gaussian location, $\cos^2$ prior, side information) | PROVED (self-contained) | Lemma 3.1 |
| 4 | $\sup_{\lVert\theta\rVert\le D}\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge\sigma^2/(n_k+\pi^2\sigma^2/(L^2D^2))$ for every $k$, every $\mathsf A\in\mathcal A(b)$, every $d\ge1$ | PROVED | Theorem 3.2 |
| 5 | Uniform mean-square $o(1/k^2)$ forces $n_k/k^2\to\infty$; for $b_k=\lceil b_0(k+\alpha)^q\rceil$ this means $q>1$; at $q=1$, $\liminf_k k^2\mathfrak r_k(b)\ge2\sigma^2/b_0$ | PROVED | Corollary 3.4 |
| 6 | Combined form $\mathfrak r_k\ge\frac12(\mathfrak d_k+\sigma^2/(n_k+\pi^2\sigma^2/(L^2D^2)))$, $\mathfrak d_k$ the noise-free risk | PROVED | Proposition 3.5 |
| 7 | $\mathfrak d_k\ge L^2D^2/(m(k+1)+2)^2$ on $\mathcal A_m(b)$, giving $\mathfrak r_k\gtrsim L^2D^2/k^2+\sigma^2/n_k$ | PROVED MODULO two gaps: randomized algorithms; prescribing $\lVert z^0-z^\star\rVert=D$ in Park–Ryu Thm 4.6. Yoon–Ryu statement unverified | Remark 3.6 |
| 8 | Averaged small-ball bound over an interval of $\theta$ | PROVED | Lemma 4.1 |
| 9 | If $\kappa:=\liminf_k n_k/k^2<\infty$: for every $\mathsf A\in\mathcal A(b)$ and Lebesgue-a.e. $\theta$, $\mathsf P_\theta(\limsup_k k\lVert V_\theta(z^k)\rVert<\varepsilon)\le\sqrt{2\kappa/\pi}\,\varepsilon/\sigma$; hence $k\lVert V_\theta(z^k)\rVert\not\to0$ a.s.; also no convergence in probability, and $\limsup_k k^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge2\pi\sigma^2/(27\kappa)$ | PROVED | Theorem 4.2 |
| 10 | Claim 9 for every $\theta$, for every algorithm | FAILED (counterexample: constant output) | Remark 4.3 |
| 11 | Claim 9 for every $\theta$, for the algorithm of BRIEF §4 (any $\gamma_k$, $\alpha>2$, $0<s<\frac{1}{2L}$) | PROVED (uses FoCM 2025 Thm 17, statement checked in the local file) | Proposition 4.5 |
| 12 | Pulse-noise example (optional item 5) | NOT ATTEMPTED; on the Gaussian family it is superseded by claim 11 | Remark 4.8 |

Correction to BRIEF §6: in `fast_ogda.txt`, Theorem 16 (line 2048) is the weak convergence of $(z^k)$ and Theorem 17 (line 2118) gives the $o(1/k)$ rates. BRIEF lists them the other way round.

Overnight derivation, 2026-10-29. Scope: BRIEF §7, second bullet ("Lower bound"). Theory only; every step is analytic.
Local sources used: `temp/leekim/leekim.txt` (Lee–Kim, arXiv 2609.35631: Assumptions 2.1–2.4 lines 163–208, Theorem 5.1 line 435, App. C lines 1622–1790), `research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt` (Boţ–Csetnek–Nguyen, FoCM 2025: Algorithm 2 line 1660, Theorem 17 line 2118), `research/Meeting-Materias/roadmap_20261014/sources/park_ryu.txt` (Park–Ryu, ICML 2022: Theorem 4.6 lines 455–470 and 1757–1770, line 399).

## 1. Setting

Throughout, $\mathcal H$ is a real separable Hilbert space with its Borel $\sigma$-algebra, and $L>0$, $\sigma>0$, $D>0$, $L_\Delta\ge0$ are fixed.

**Definition 1.1 (problem class).** $\mathcal P=\mathcal P(L,L_\Delta,\sigma,D)$ is the set of instances $P=(V,(\Xi,\mathcal X,\mathsf P_\xi),V(\cdot,\cdot),z^0)$ such that $V:\mathcal H\to\mathcal H$ is monotone and $L$-Lipschitz and has a zero $z^\star$ with $\lVert z^0-z^\star\rVert\le D$; the map $V:\mathcal H\times\Xi\to\mathcal H$ is jointly measurable; and, with $\delta_\xi(z):=V(z,\xi)-V(z)$, for all $x,y,z\in\mathcal H$,

$$
\mathbb E_\xi\,\delta_\xi(z)=0,\qquad \mathbb E_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2,\qquad \mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2 .
$$

$\mathcal P_0\subseteq\mathcal P$ denotes the noise-free instances, i.e. $V(\cdot,\xi)=V$ for all $\xi$.

**Definition 1.2 (algorithm class $\mathcal A(b)$).** Let $b=(b_k)_{k\ge0}$ be a sequence of nonnegative integers, $n_{-1}:=0$ and $n_k:=\sum_{j=0}^k b_j$. An algorithm $\mathsf A\in\mathcal A(b)$ is given by

1. a probability space $(\Omega_U,\mathcal G,\mu_U)$ (internal randomness);
2. measurable query maps $\phi_{k,t}$, $k\ge0$, $t\ge1$, with values in $\{0,1,\dots,n_k\}\times\mathcal H$;
3. measurable output maps $\psi_k$, $k\ge0$, with values in $\mathcal H$.

The maps may depend on the initial point $z^0$ and on the constants $L,\sigma,D,L_\Delta$; this dependence is suppressed. To run $\mathsf A$ on $P\in\mathcal P$, let $U\sim\mu_U$ and let $\xi_1,\xi_2,\dots$ be i.i.d. with law $\mathsf P_\xi$, independent of $U$. The samples $\xi_{n_{k-1}+1},\dots,\xi_{n_k}$ are the $b_k$ fresh samples of iteration $k$; all samples $\xi_i$ with $i\le n_k$ are available during iteration $k$. Queries are made in the lexicographic order of $(k,t)$:

$$
(i_{k,t},x_{k,t})=\phi_{k,t}(U,H_{k,t}),\qquad r_{k,t}=V(x_{k,t},\xi_{i_{k,t}})\ \text{ if } i_{k,t}\ge1,\qquad r_{k,t}=0\ \text{ if } i_{k,t}=0,
$$

where $H_{k,t}$ is the family of responses received before $(k,t)$, i.e. $(r_{j,u})_{j<k,\,u\ge1}$ together with $(r_{k,u})_{u<t}$, viewed as an element of a countable product of copies of $\mathcal H$ (unfilled slots set to $0$). The value $i_{k,t}=0$ is an idle query. The output after iteration $k$ is $z^k:=\psi_k(U,H_{k+1,1})$, a function of $U$ and of all responses of iterations $0,\dots,k$.

The class allows any number of queries per iteration, re-queries of any drawn sample at any history-measurable point, and randomized outputs. Past query points need not be recorded in $H_{k,t}$, since they are measurable functions of $U$ and of earlier responses.

**Definition 1.3 (subclass $\mathcal A_m(b)$).** For $m\in\mathbb N$, $\mathcal A_m(b)$ consists of those $\mathsf A\in\mathcal A(b)$ for which, in every run and every iteration $k$, the set $\{x_{k,t}:t\ge1,\ i_{k,t}\ge1\}$ has at most $m$ elements. The minimax risk of the formal question is $\mathfrak r_k(b):=\inf_{\mathsf A}\sup_{P\in\mathcal P}\mathbb E_P\lVert V(z^k_{\mathsf A})\rVert^2$, with the infimum over $\mathcal A_m(b)$ or over $\mathcal A(b)$; all lower bounds on $\mathfrak r_k$ below are proved over $\mathcal A(b)\supseteq\mathcal A_m(b)$, except Remark 3.6.

**Remark 1.4 (the algorithm of BRIEF §4).** In iteration $0$ it evaluates the batch $\mathcal B_0$ at $\bar z^0$; in iteration $k\ge1$ it evaluates $\mathcal B_k$ at $\bar z^k$ and $\bar z^{k-1}$, both functions of earlier responses. It has no internal randomness, so it belongs to $\mathcal A_2(b)$. Its iterate $z^k$ is a function of the responses of iterations $0,\dots,k-1$, hence an admissible output after iteration $k$, and every bound below applies to it.

**Definition 1.5 (Gaussian location family).** Let $d\ge1$ with $\dim\mathcal H\ge d$, let $e_1,\dots,e_d\in\mathcal H$ be orthonormal, $E:=\operatorname{span}\{e_1,\dots,e_d\}$, and identify $E$ with $\mathbb R^d$. For $\theta\in E$ let $P_\theta$ be the instance with $\Xi:=E$, $\mathsf P_\xi:=N(0,\frac{\sigma^2}{d}I_d)$, $z^0:=0$ and

$$
V_\theta(z):=L(z-\theta),\qquad V_\theta(z,\xi):=L(z-\theta)+\xi .
$$

We write $\mathsf P_\theta$, $\mathbb E_\theta$ for the run of a given algorithm on $P_\theta$.

**Lemma 1.6.** For every $\theta\in E$ with $\lVert\theta\rVert\le D$ and every $L_\Delta\ge0$, $P_\theta\in\mathcal P(L,L_\Delta,\sigma,D)$.

*Proof.* $\langle V_\theta(x)-V_\theta(y),x-y\rangle=L\lVert x-y\rVert^2\ge0$ and $\lVert V_\theta(x)-V_\theta(y)\rVert=L\lVert x-y\rVert$. The unique zero is $\theta$ and $\lVert z^0-\theta\rVert=\lVert\theta\rVert\le D$. The noise is $\delta_\xi(z)=\xi$, so $\mathbb E\,\delta_\xi(z)=0$, $\mathbb E\lVert\delta_\xi(z)\rVert^2=d\cdot\sigma^2/d=\sigma^2$, and $\delta_\xi(x)-\delta_\xi(y)=0$. $\square$

Each $V_\theta(\cdot,\xi)$ is the gradient of the $L$-smooth, $L$-strongly convex quadratic $z\mapsto\frac L2\lVert z-\theta\rVert^2+\langle\xi,z\rangle$. The family therefore lies in every subclass of $\mathcal P$ defined by gradient structure, cocoercivity, strong monotonicity with modulus at most $L$, pathwise monotonicity of $V(\cdot,\xi)$, or $L_\Delta=0$, and all lower bounds below hold on each of these subclasses.

## 2. Re-queries of stored samples carry no information

For the run on $P_\theta$ put

$$
Y_i:=\theta-\frac{\xi_i}{L}\in E,\qquad i\ge1 .
$$

Under $\mathsf P_\theta$ the $Y_i$ are i.i.d. $N(\theta,\varsigma^2I_d)$ with $\varsigma^2:=\sigma^2/(dL^2)$, and they are independent of $U$.

**Lemma 2.1 (reduction).** Let $\mathsf A\in\mathcal A(b)$. There are measurable maps $G_k:\Omega_U\times E^{n_k}\to\mathcal H$, $k\ge0$, determined by $\mathsf A$ and $L$ alone (in particular independent of $\theta$), such that for every $\theta\in E$ the run of $\mathsf A$ on $P_\theta$ satisfies, identically on the underlying probability space,

$$
z^k=G_k(U,Y_1,\dots,Y_{n_k})\qquad\text{for all }k\ge0 .
$$

*Proof.* For every $x\in\mathcal H$ and every $i$,

$$
V_\theta(x,\xi_i)=L(x-\theta)+\xi_i=L(x-Y_i). \tag{2.1}
$$

We show by induction that each response satisfies $r_{k,t}=\rho_{k,t}(U,Y_1,\dots,Y_{n_k})$ for a measurable, $\theta$-free map $\rho_{k,t}$. The induction runs over $k$ and, for fixed $k$, over $t$. Assume the claim for all $(j,u)$ with $j<k$ and for all $(k,u)$ with $u<t$ (for $(k,t)=(0,1)$ there is nothing to assume). Since $n_j\le n_k$ for $j\le k$, the history $H_{k,t}$ is a countable family of $\theta$-free measurable functions of $(U,Y_1,\dots,Y_{n_k})$, hence a $\theta$-free measurable function of these variables into the product space. So is $(i_{k,t},x_{k,t})=\phi_{k,t}(U,H_{k,t})$, and by (2.1)

$$
r_{k,t}=\sum_{i=1}^{n_k}\mathbb 1\{i_{k,t}=i\}\,L\,(x_{k,t}-Y_i),
$$

which is a $\theta$-free measurable function of $(U,Y_1,\dots,Y_{n_k})$. Finally $z^k=\psi_k(U,H_{k+1,1})$, and $H_{k+1,1}$ consists of responses of iterations $j\le k$. $\square$

**Remark 2.2.** Lemma 2.1 says that on $P_\theta$ the whole transcript up to iteration $k$ is a randomized statistic of $n_k$ i.i.d. $N(\theta,\varsigma^2I_d)$ observations, with $\theta$-free randomization $U$. A re-query of $\xi_i$ at a new point $x'$ returns $L(x'-Y_i)=L(x'-x)+L(x-Y_i)$, which the algorithm can compute from the first response $L(x-Y_i)$ and the known points $x,x'$. The number of query points per iteration therefore does not enter Sections 3 and 4, and the bounds hold verbatim for an algorithm that observes the $Y_i$ directly. The lemma rests on one structural fact: each stochastic operator $V_\theta(\cdot,\xi_i)$ is determined by the single vector $Y_i$ through a map known to the algorithm. In the hard family of Lee–Kim App. C a stochastic operator is determined by a whole row $Z^{(s)}\in\{-1,1\}^{M+1}$, and each new query point reveals up to two new entries (Lee–Kim, text after Lemma C.2). This is why Lee–Kim count queries; on the Gaussian family the number of samples is the right count.

## 3. Mean-square lower bound

**Lemma 3.1 (van Trees inequality, exact form used).** Let $h>0$, $\varsigma>0$, $n\in\{0,1,2,\dots\}$ and

$$
\lambda_h(t):=\frac1h\cos^2\Big(\frac{\pi t}{2h}\Big)\mathbb 1_{[-h,h]}(t).
$$

Let $\vartheta$ be a real random variable with density $\lambda_h$; let $X=(X_1,\dots,X_n)$ be such that, conditionally on $\vartheta$, the $X_i$ are i.i.d. $N(\vartheta,\varsigma^2)$; let $W$ be a random element of a measurable space $(\mathsf W,\mathcal W)$, independent of $(\vartheta,X)$. Then every measurable $T:\mathsf W\times\mathbb R^n\to\mathbb R$ satisfies

$$
\mathbb E\big[(T(W,X)-\vartheta)^2\big]\ \ge\ \frac{1}{n/\varsigma^2+\pi^2/h^2}.
$$

For $n=0$ the variable $X$ is absent. This is the van Trees inequality (van Trees, 1968; Gill and Levit, 1995) for the Gaussian location model, whose Fisher information is $n/\varsigma^2$, with the prior $\lambda_h$, whose Fisher information is $\mathcal J(\lambda_h)=\int(\lambda_h')^2/\lambda_h=\pi^2/h^2$. We prove this special case in full, so that no regularity condition of the general statement has to be checked.

*Proof.* Step 0 (side information). By independence and Tonelli's theorem, $\mathbb E[(T(W,X)-\vartheta)^2]=\int\mathbb E[(T(w,X)-\vartheta)^2]\,\mu_W(dw)$, where $\mu_W$ is the law of $W$. It suffices to prove the bound for $T_0:=T(w,\cdot)$ with $w$ fixed.

Step 1 (scores). Let $\varphi_\varsigma(u):=(2\pi\varsigma^2)^{-1/2}e^{-u^2/(2\varsigma^2)}$ and $f(x,t):=\lambda_h(t)\prod_{i=1}^n\varphi_\varsigma(x_i-t)$, the joint density of $(X,\vartheta)$ on $\mathbb R^n\times[-h,h]$. Then $f>0$ on $\mathbb R^n\times(-h,h)$, $f(x,\pm h)=0$, and $t\mapsto f(x,t)$ is $C^1$ on $[-h,h]$. Since $\lambda_h'(t)/\lambda_h(t)=-\frac{\pi}{h}\tan(\frac{\pi t}{2h})$ on $(-h,h)$,

$$
\partial_tf(x,t)=f(x,t)\,\Psi(x,t),\qquad \Psi(x,t):=-\frac{\pi}{h}\tan\Big(\frac{\pi t}{2h}\Big)+\sum_{i=1}^n\frac{x_i-t}{\varsigma^2},\qquad t\in(-h,h).
$$

Conditionally on $\vartheta=t$, the variable $S:=\sum_i(X_i-t)/\varsigma^2$ has mean $0$ and variance $n/\varsigma^2$. Hence the cross term vanishes and

$$
\iint\Psi^2f\,dx\,dt=\int_{-h}^{h}\frac{\lambda_h'(t)^2}{\lambda_h(t)}\,dt+\frac{n}{\varsigma^2}=\frac{\pi^2}{h^2}+\frac{n}{\varsigma^2},
$$

because $\lambda_h'(t)^2/\lambda_h(t)=\frac{\pi^2}{h^3}\sin^2(\frac{\pi t}{2h})$ and $\int_{-h}^h\sin^2(\frac{\pi t}{2h})\,dt=h$.

Step 2 (integrability). Let $R:=\iint(T_0(x)-t)^2f\,dx\,dt$. If $R=\infty$ there is nothing to prove. Otherwise, by the Cauchy–Schwarz inequality,

$$
\iint\lvert T_0(x)-t\rvert\,\lvert\partial_tf(x,t)\rvert\,dx\,dt\le\sqrt R\,\Big(\frac{\pi^2}{h^2}+\frac{n}{\varsigma^2}\Big)^{1/2}<\infty .
$$

Step 3 (integration by parts). For fixed $x$, the function $t\mapsto(T_0(x)-t)f(x,t)$ is $C^1$ on $[-h,h]$, vanishes at $t=\pm h$, and has derivative $-f(x,t)+(T_0(x)-t)\partial_tf(x,t)$. Hence $\int_{-h}^h(T_0(x)-t)\partial_tf(x,t)\,dt=\int_{-h}^hf(x,t)\,dt$. Integrating in $x$ and using Fubini's theorem, which Step 2 justifies,

$$
\iint(T_0(x)-t)\,\Psi(x,t)\,f(x,t)\,dx\,dt=\iint f\,dx\,dt=1 .
$$

Step 4. By the Cauchy–Schwarz inequality, $1\le\sqrt R\,(\pi^2/h^2+n/\varsigma^2)^{1/2}$. $\square$

The value $\pi^2/h^2$ is the smallest Fisher information of a density $p=g^2$ on $[-h,h]$ with $g(\pm h)=0$: $\mathcal J(p)=4\int(g')^2$, and the minimum of $\int(g')^2$ under $\int g^2=1$, $g(\pm h)=0$ is the first Dirichlet eigenvalue $(\pi/(2h))^2$, attained by $g(t)=h^{-1/2}\cos(\frac{\pi t}{2h})$. So $\lambda_h$ is the best prior for Lemma 3.1.

**Theorem 3.2 (mean-square lower bound).** Let $b$ be any schedule, $\mathsf A\in\mathcal A(b)$ and $d\ge1$ with $\dim\mathcal H\ge d$. Then for every $k\ge0$,

$$
\sup_{P\in\mathcal P(L,L_\Delta,\sigma,D)}\mathbb E_P\lVert V(z^k)\rVert^2\ \ge\ \sup_{\theta\in E,\ \lVert\theta\rVert\le D}\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ \ge\ \frac{\sigma^2}{n_k+\pi^2\sigma^2/(L^2D^2)} .
$$

Equivalently, $\sup_{\lVert\theta\rVert\le D}\mathbb E_\theta\lVert z^k-\theta\rVert^2\ge\sigma^2/(L^2n_k+\pi^2\sigma^2/D^2)$; for $L=1$ this is the form $\sigma^2/(n_k+C\sigma^2/D^2)$ with $C=\pi^2$.

*Proof.* The first inequality is Lemma 1.6. For the second, let $h:=D/\sqrt d$ and $\Pi:=\lambda_h^{\otimes d}$, a probability measure on $[-h,h]^d\subseteq\{\theta\in E:\lVert\theta\rVert\le D\}$. Let $\mathbb Q$ be the joint law under which $\theta\sim\Pi$ is independent of $(U,\xi_1,\xi_2,\dots)$ and, given $\theta$, the algorithm runs on $P_\theta$. By Lemma 2.1, $z^k=G_k(U,(\theta-\xi_i/L)_{i\le n_k})$ is jointly measurable in $(\theta,U,\xi)$, so $\theta\mapsto\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2$ is Borel by Tonelli's theorem, and

$$
\sup_{\lVert\theta\rVert\le D}\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ \ge\ \int\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\,\Pi(d\theta)=L^2\,\mathbb E_{\mathbb Q}\lVert z^k-\theta\rVert^2\ \ge\ L^2\sum_{j=1}^d\mathbb E_{\mathbb Q}\big(\langle z^k,e_j\rangle-\theta_j\big)^2 .
$$

Fix $j$. Under $\mathbb Q$ the variables $\theta_1,\dots,\theta_d$, $U$ and $\xi_{i,l}:=\langle\xi_i,e_l\rangle$ ($i\ge1$, $1\le l\le d$) are independent, with $\theta_l\sim\lambda_h$ and $\xi_{i,l}\sim N(0,\sigma^2/d)$. Put $Y_{i,l}:=\theta_l-\xi_{i,l}/L$, $\vartheta:=\theta_j$, $X:=(Y_{i,j})_{i\le n_k}$ and $W:=(U,(Y_{i,l})_{i\le n_k,\,l\ne j})$. The variable $W$ is a function of $(U,(\theta_l)_{l\ne j},(\xi_{i,l})_{l\ne j})$, hence independent of $(\vartheta,X)$, which is a function of $(\theta_j,(\xi_{i,j})_i)$. Conditionally on $\vartheta$, the $X_i$ are i.i.d. $N(\vartheta,\varsigma^2)$ with $\varsigma^2=\sigma^2/(dL^2)$. By Lemma 2.1, $\langle z^k,e_j\rangle$ is a measurable function of $(W,X)$. Lemma 3.1 with $n=n_k$ gives

$$
\mathbb E_{\mathbb Q}\big(\langle z^k,e_j\rangle-\theta_j\big)^2\ \ge\ \frac{1}{n_kdL^2/\sigma^2+\pi^2d/D^2}.
$$

Summing over $j=1,\dots,d$ and multiplying by $L^2$ gives $L^2/(n_kL^2/\sigma^2+\pi^2/D^2)=\sigma^2/(n_k+\pi^2\sigma^2/(L^2D^2))$. $\square$

**Remark 3.3.**
(a) *Order on the family.* The algorithm in $\mathcal A_1(b)$ that queries every fresh sample at $x=0$ (response $-LY_i$) and outputs $\hat z^k:=n_k^{-1}\sum_{i\le n_k}Y_i$ has $\mathbb E_\theta\lVert V_\theta(\hat z^k)\rVert^2=L^2d\varsigma^2/n_k=\sigma^2/n_k$. So on the Gaussian family the minimax risk equals $\sigma^2/n_k$ up to the additive term $\pi^2\sigma^2/(L^2D^2)$ in the denominator, and the bound does not depend on $d$.
(b) *Query counting.* An algorithm that makes at most $Q$ oracle calls in total, each to a fresh sample or to a stored one (the oracle model of Lee–Kim App. C), runs inside $\mathcal A(b)$ with $b_0=Q$: draw $Q$ samples in iteration $0$ and use the $i$-th of them for the $i$-th fresh request. Theorem 3.2 with $n_0=Q$ gives $\sup_P\mathbb E_P\lVert V(\hat z)\rVert^2\ge\sigma^2/(Q+\pi^2\sigma^2/(L^2D^2))$. Accuracy $\epsilon$ therefore needs $Q\ge\sigma^2/\epsilon-\pi^2\sigma^2/(L^2D^2)$ queries.
(c) *Any output rule.* The bound applies to every measurable output (last iterate, averages, anchored or restarted outputs), and it holds for each $k$ separately, so the algorithm need not be anytime.

**Corollary 3.4 (sampling schedules, mean square).** For every schedule $b$,

$$
\liminf_{k\to\infty}k^2\,\mathfrak r_k(b)\ \ge\ \frac{\sigma^2}{\limsup_k n_k/k^2},\qquad \limsup_{k\to\infty}k^2\,\mathfrak r_k(b)\ \ge\ \frac{\sigma^2}{\liminf_k n_k/k^2},
$$

with $\sigma^2/0:=\infty$ and $\sigma^2/\infty:=0$. In particular, if some $\mathsf A\in\mathcal A(b)$ satisfies $\sup_P\mathbb E_P\lVert V(z^k)\rVert^2=o(k^{-2})$, then $n_k/k^2\to\infty$. For $b_k=\lceil b_0(k+\alpha)^q\rceil$ with $b_0>0$, $\alpha\ge0$, $q\ge0$:

1. if $q\le1$, then $n_k\le C_bk^2$ for $k\ge1$ with $C_b:=2(b_0(1+\alpha)+1)$, and $k^2\mathfrak r_k(b)\ge\sigma^2/(C_b+\pi^2\sigma^2/(L^2D^2))$ for all $k\ge1$;
2. if $q<1$, then $n_k/k^2\to0$ and $k^2\mathfrak r_k(b)\to\infty$;
3. if $q=1$, then $n_k/k^2\to b_0/2$ and $\liminf_k k^2\mathfrak r_k(b)\ge2\sigma^2/b_0$;
4. if $q>1$, then $n_k\ge b_0k^{q+1}/(q+1)$, so the bound of Theorem 3.2 is $O(k^{-(q+1)})=o(k^{-2})$.

Hence uniform mean-square $o(1/k^2)$ for some algorithm in $\mathcal A(b)$ requires $q>1$, and $q=1$ does not suffice. At $q=1$ a uniform $O(1/k^2)$ rate is compatible with Theorem 3.2.

*Proof.* By Theorem 3.2, $k^2\mathfrak r_k(b)\ge\sigma^2/(n_k/k^2+\pi^2\sigma^2/(L^2D^2k^2))$ for every $k\ge1$, and the last term in the denominator tends to $0$; this gives the two displayed inequalities. If $\sup_P\mathbb E_P\lVert V(z^k)\rVert^2=o(k^{-2})$, then $\limsup_kk^2\mathfrak r_k(b)=0$, so $\liminf_kn_k/k^2=\infty$. For the polynomial schedule, $n_k\le\sum_{j=0}^k(b_0(j+\alpha)^q+1)$. Item 1: for $q\le1$, $0\le j\le k$ and $k\ge1$, $(j+\alpha)^q\le\max\{1,j+\alpha\}\le k+\alpha\le(1+\alpha)k$, so $n_k\le(k+1)(b_0(1+\alpha)k+1)\le2k\cdot(b_0(1+\alpha)+1)k$. Item 2: $n_k\le(k+1)(b_0(k+\alpha)^q+1)=O(k^{1+q})$. Item 3: $b_0\sum_{j=0}^k(j+\alpha)\le n_k\le\sum_{j=0}^k(b_0(j+\alpha)+1)$ and $\sum_{j=0}^k(j+\alpha)=\frac{k(k+1)}{2}+\alpha(k+1)$. Item 4: $(j+\alpha)^q\ge j^q\ge\int_{j-1}^jt^q\,dt$, so $n_k\ge b_0\int_0^kt^q\,dt$. $\square$

**Proposition 3.5 (combined form).** For every $\mathsf A\in\mathcal A(b)$ and every $k\ge0$,

$$
\sup_{P\in\mathcal P}\mathbb E_P\lVert V(z^k)\rVert^2\ \ge\ \frac12\Big(\mathfrak d_k(\mathsf A)+\frac{\sigma^2}{n_k+\pi^2\sigma^2/(L^2D^2)}\Big),\qquad \mathfrak d_k(\mathsf A):=\sup_{P\in\mathcal P_0}\mathbb E_P\lVert V(z^k)\rVert^2 .
$$

*Proof.* $\mathcal P_0\subseteq\mathcal P$ because the noise conditions in Definition 1.1 are upper bounds, and the Gaussian family lies in $\mathcal P$ by Lemma 1.6. The left side is at least the maximum of $\mathfrak d_k(\mathsf A)$ and the bound of Theorem 3.2, hence at least their average. $\square$

**Remark 3.6 (deterministic term).** The target $\mathfrak r_k(b)\gtrsim L^2D^2/k^2+\sigma^2/n_k$ of the formal question follows from Proposition 3.5 once the following holds:

(D) $\mathfrak d_k(\mathsf A)\ge c_0L^2D^2/(m(k+1)+2)^2$ for all $\mathsf A\in\mathcal A_m(b)$, with an absolute constant $c_0>0$.

On $\mathcal A(b)$ itself (no bound on the number of query points per iteration) no such bound can hold, so (D) is a statement about $\mathcal A_m(b)$. Status of (D):

1. Yoon and Ryu (ICML 2021) prove a lower bound of order $L^2D^2/k^2$ on the squared gradient norm for smooth convex–concave minimax problems, for deterministic first-order methods under a linear-span condition. (Statement, constant and theorem number recalled from memory and unverified.) **GAP:** applicability to randomized algorithms and to algorithms outside the span class is unverified.
2. Park and Ryu (ICML 2022), Theorem 4.6 (statement checked in the local `park_ryu.txt`): for $n\ge2N$, every deterministic fixed-point iteration whose query points coincide with its approximate solutions, and every initial point $y_0\in\mathbb R^n$, there is a $\frac1\gamma$-Lipschitz $\mathbb T$ with a fixed point $y^\star$ and $\lVert y_N-\mathbb Ty_N\rVert^2\ge(1+\frac1\gamma)^2(\sum_{k=0}^N\gamma^k)^{-2}\lVert y_0-y^\star\rVert^2$. For $\gamma=1$ the right side is $4\lVert y_0-y^\star\rVert^2/(N+1)^2$. Reduction for a deterministic $\mathsf A\in\mathcal A_m(b)$ (trivial $\Omega_U$) and $\dim\mathcal H=\infty$: take $E\cong\mathbb R^{2N}$ containing $z^0$ and $V(z):=\frac L2(P_Ez-\mathbb TP_Ez)+\frac L2P_{E^\perp}z$. This $V$ is monotone and $L$-Lipschitz (direct sum of $\frac L2(I-\mathbb T)$ on $E$ and $\frac L2I$ on $E^\perp$), its zero set is $\{y^\star\}$, and a response $V(x)$ determines $P_Ex-\mathbb TP_Ex$ because $P_{E^\perp}x$ is a known function of $x$. Listing the at most $m(k+1)$ distinct query points of iterations $0,\dots,k$ (projected onto $E$) after $y_0:=z^0$ and appending $P_Ez^k$ yields a deterministic fixed-point iteration on $E$ with $N\le m(k+1)+1$; the free oracle value $O(y_0)$ only adds information. Since $\lVert V(z^k)\rVert^2\ge\frac{L^2}{4}\lVert P_Ez^k-\mathbb TP_Ez^k\rVert^2$, this gives $\lVert V(z^k)\rVert^2\ge L^2\lVert z^0-y^\star\rVert^2/(m(k+1)+2)^2$, i.e. (D) with $c_0=1$, modulo:
   **GAP (a):** we have not checked that the resisting-oracle construction behind Theorem 4.6 allows prescribing $\lVert y_0-y^\star\rVert=D$. For the span-condition construction of Theorem 4.1 the distance equals a free parameter $R$ (local file, line 399).
   **GAP (b):** randomized algorithms. A single instance must defeat a mixture of deterministic algorithms; the standard device is a random orthogonal embedding in high dimension, as in Carmon et al. (2020) for nonconvex minimization. This is not carried out here.

The algorithm of BRIEF §4 is deterministic, so for it only GAP (a) matters.

## 4. Almost-sure lower bound

In this section $d=1$: $E=\mathbb Re$ with $\lVert e\rVert=1$, $\theta\in\mathbb R$ is identified with $\theta e$, $\mathsf P_\xi=N(0,\sigma^2)$, and $Y_i=\theta-\xi_i/L\sim N(\theta,\varsigma^2)$ with $\varsigma=\sigma/L$. Since $\lVert V_\theta(z)\rVert\ge L\lvert\langle z,e\rangle-\theta\rvert$, it suffices to control $\hat\theta_k:=\langle z^k,e\rangle$.

*Canonical realization.* Let $(\Omega,\mathcal F,\mathsf P)$ carry $U\sim\mu_U$ and, independently, i.i.d. $\zeta_i\sim N(0,\varsigma^2)$. For $\theta\in\mathbb R$ put $z^k_\theta:=G_k(U,\theta+\zeta_1,\dots,\theta+\zeta_{n_k})$, with $G_k$ from Lemma 2.1. By Lemma 2.1, $(z^k_\theta)_{k\ge0}$ has the law of the outputs of $\mathsf A$ on $P_\theta$, and $(\theta,\omega)\mapsto z^k_\theta(\omega)$ is jointly measurable. We write $\mathsf P_\theta(F)$ for $\mathsf P$ of an event $F$ defined through $(z^k_\theta)_k$; then $\theta\mapsto\mathsf P_\theta(F)$ is Borel by Tonelli's theorem.

**Lemma 4.1 (averaged small-ball bound).** Let $n\ge1$, $\varsigma>0$, let $W$ be a random element with law $\mu_W$, independent of $\zeta=(\zeta_1,\dots,\zeta_n)$ with i.i.d. $N(0,\varsigma^2)$ coordinates, and let $T$ be measurable with values in $\mathbb R$. For every interval $I\subseteq\mathbb R$ of length $\ell>0$ and every $r>0$,

$$
\frac1\ell\int_I\mathsf P\big(\lvert T(W,\theta\mathbf 1+\zeta)-\theta\rvert\le r\big)\,d\theta\ \le\ 2r\Big(\frac{\sqrt n}{\sqrt{2\pi}\,\varsigma}+\frac1\ell\Big).
$$

(For $n=0$ the same bound holds without the first term, by the computation below with $\varphi_\tau$ replaced by a point mass.)

*Proof.* Let $\bar\zeta:=\frac1n\sum_i\zeta_i$ and $\varrho:=\zeta-\bar\zeta\mathbf 1$. The pair $(\bar\zeta,\varrho)$ is jointly Gaussian with $\operatorname{Cov}(\bar\zeta,\varrho_i)=0$, hence $\bar\zeta$ and $\varrho$ are independent, and $\bar\zeta\sim N(0,\tau^2)$ with $\tau^2:=\varsigma^2/n$. Let $\nu$ be the law of $(W,\varrho)$ and $h(w,v,m):=T(w,m\mathbf 1+v)$. Since $\theta\mathbf 1+\zeta=(\theta+\bar\zeta)\mathbf 1+\varrho$, substituting $m=\theta+\bar\zeta$ gives

$$
\mathsf P\big(\lvert T(W,\theta\mathbf 1+\zeta)-\theta\rvert\le r\big)=\int\nu(dw,dv)\int_{\mathbb R}\varphi_\tau(m-\theta)\,\mathbb 1\{\lvert h(w,v,m)-\theta\rvert\le r\}\,dm .
$$

Integrate over $\theta\in I$ and use Tonelli's theorem. For fixed $(w,v,m)$, the $\theta$-integral is over a subset of $I\cap[h(w,v,m)-r,\,h(w,v,m)+r]$, so

$$
\int_I\varphi_\tau(m-\theta)\,\mathbb 1\{\lvert h(w,v,m)-\theta\rvert\le r\}\,d\theta\ \le\ 2r\sup_{\theta\in I}\varphi_\tau(m-\theta)=2r\,\varphi_\tau\big(\operatorname{dist}(m,I)\big).
$$

Moreover $\int_{\mathbb R}\varphi_\tau(\operatorname{dist}(m,I))\,dm=\ell\varphi_\tau(0)+2\int_0^\infty\varphi_\tau(u)\,du=\ell\varphi_\tau(0)+1$, and $\varphi_\tau(0)=\sqrt n/(\sqrt{2\pi}\varsigma)$. Dividing by $\ell$ gives the claim. $\square$

Under the flat prior on $I$, the posterior of $\theta$ is $N(\bar Y,\tau^2)$ restricted to $I$. Lemma 4.1 says that no estimator places itself within $r$ of $\theta$ with probability larger than the largest posterior mass of an interval of length $2r$, up to the edge term $2r/\ell$.

**Theorem 4.2 (almost-sure and instance-wise lower bounds).** Let $\mathsf A\in\mathcal A(b)$ and, on the one-dimensional Gaussian family, let $\Lambda_\theta:=\limsup_{k\to\infty}k\lVert V_\theta(z^k)\rVert\in[0,\infty]$.

(d) For every $k\ge1$ and $\varepsilon>0$, with no condition on $b$,

$$
\frac1{2D}\int_{-D}^{D}\mathsf P_\theta\big(k\lVert V_\theta(z^k)\rVert\le\varepsilon\big)\,d\theta\ \le\ \frac{2\varepsilon}{k}\Big(\frac{\sqrt{n_k}}{\sqrt{2\pi}\,\sigma}+\frac{1}{2LD}\Big).
$$

Now assume $\kappa:=\liminf_{k\to\infty}n_k/k^2<\infty$, and put $c_\kappa:=\sigma^{-1}\sqrt{2\kappa/\pi}$. There is a Lebesgue-null set $N_{\mathsf A}\subseteq\mathbb R$ such that for every $\theta\in\mathbb R\setminus N_{\mathsf A}$ and every $\varepsilon>0$:

(a) $\mathsf P_\theta(\Lambda_\theta<\varepsilon)\le c_\kappa\varepsilon$. In particular $\mathsf P_\theta\big(k\lVert V_\theta(z^k)\rVert\to0\big)=0$, and if $\kappa=0$ then $\Lambda_\theta=+\infty$ $\mathsf P_\theta$-a.s.;

(b) $\liminf_{k\to\infty}\mathsf P_\theta\big(k\lVert V_\theta(z^k)\rVert\le\varepsilon\big)\le c_\kappa\varepsilon$; in particular $k\lVert V_\theta(z^k)\rVert$ does not converge to $0$ in $\mathsf P_\theta$-probability;

(c) $\limsup_{k\to\infty}k^2\,\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge\frac{2\pi\sigma^2}{27\kappa}$, read as $+\infty$ when $\kappa=0$.

Since $P_\theta\in\mathcal P(L,L_\Delta,\sigma,D)$ for $\lvert\theta\rvert\le D$, part (a) says: for every algorithm in $\mathcal A(b)$, the instances $P_\theta$, $\lvert\theta\rvert\le D$, on which $k\lVert V(z^k)\rVert\to0$ holds with positive probability form a Lebesgue-null set of parameters.

*Proof.* (d) Apply Lemma 4.1 with $W=U$, $T=\langle G_k(\cdot),e\rangle$, $n=n_k$, $\varsigma=\sigma/L$, $I=[-D,D]$, $\ell=2D$ and $r=\varepsilon/(Lk)$, and use $\{k\lVert V_\theta(z^k)\rVert\le\varepsilon\}\subseteq\{\lvert\hat\theta_k-\theta\rvert\le\varepsilon/(Lk)\}$. For $n_k=0$ use the parenthetical case of Lemma 4.1.

(a)–(c). Fix $\eta\in(0,1]$ and choose $k_1<k_2<\cdots$ with $n_{k_j}\le(\kappa+\eta)k_j^2$. For $\varepsilon>0$ let

$$
A_j(\theta):=\big\{k_j\lvert\hat\theta_{k_j}-\theta\rvert\le\varepsilon/L\big\},\qquad g_j(\theta):=\mathsf P_\theta(A_j(\theta)),\qquad \underline g(\theta):=\liminf_{j\to\infty}g_j(\theta).
$$

By Lemma 4.1 with $r=\varepsilon/(Lk_j)$ and $\varsigma=\sigma/L$, for every interval $I$ of length $\ell>0$,

$$
\frac1\ell\int_Ig_j\,d\theta\ \le\ \frac{2\varepsilon}{Lk_j}\Big(\frac{\sqrt{\kappa+\eta}\,k_jL}{\sqrt{2\pi}\,\sigma}+\frac1\ell\Big)=c_{\kappa+\eta}\,\varepsilon+\frac{2\varepsilon}{Lk_j\ell}.
$$

By Fatou's lemma, $\frac1\ell\int_I\underline g\,d\theta\le\liminf_j\frac1\ell\int_Ig_j\,d\theta\le c_{\kappa+\eta}\varepsilon$ for every interval $I$. By the Lebesgue differentiation theorem, $\underline g(\theta)\le c_{\kappa+\eta}\varepsilon$ for all $\theta$ outside a null set $N_{\eta,\varepsilon}$. Let $N_{\mathsf A}$ be the union of $N_{\eta,\varepsilon}$ over rational $\eta\in(0,1]$ and rational $\varepsilon>0$, and fix $\theta\notin N_{\mathsf A}$.

(b) Since $\lVert V_\theta(z)\rVert\ge L\lvert\langle z,e\rangle-\theta\rvert$, $\liminf_k\mathsf P_\theta(k\lVert V_\theta(z^k)\rVert\le\varepsilon)\le\liminf_j g_j(\theta)\le c_{\kappa+\eta}\varepsilon$ for rational $\eta,\varepsilon$. Let $\eta\downarrow0$. For irrational $\varepsilon$ compare with rational $\varepsilon'>\varepsilon$ (the probabilities are nondecreasing in $\varepsilon$) and let $\varepsilon'\downarrow\varepsilon$.

(a) If $\Lambda_\theta<\varepsilon$, then $k_j\lVert V_\theta(z^{k_j})\rVert<\varepsilon$ for all large $j$, so $\{\Lambda_\theta<\varepsilon\}\subseteq\liminf_jA_j(\theta)$ and $\mathsf P_\theta(\Lambda_\theta<\varepsilon)\le\mathsf P_\theta(\liminf_jA_j(\theta))\le\liminf_jg_j(\theta)$. Conclude as in (b). Since $\{k\lVert V_\theta(z^k)\rVert\to0\}=\{\Lambda_\theta=0\}\subseteq\{\Lambda_\theta<\varepsilon\}$ for every $\varepsilon>0$, its probability is at most $\inf_\varepsilon c_\kappa\varepsilon=0$. If $\kappa=0$, then $\mathsf P_\theta(\Lambda_\theta<\varepsilon)=0$ for every $\varepsilon>0$, i.e. $\Lambda_\theta=+\infty$ a.s.

(c) By Markov's inequality, $k^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge\varepsilon^2\big(1-\mathsf P_\theta(k\lVert V_\theta(z^k)\rVert\le\varepsilon)\big)$ for every $k$ and $\varepsilon$. Taking $\limsup_k$ and using (b), $\limsup_kk^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge\varepsilon^2(1-c_\kappa\varepsilon)$. If $\kappa=0$ this is $\varepsilon^2$ for every $\varepsilon$. If $\kappa>0$, the choice $\varepsilon=2/(3c_\kappa)$ gives $4/(27c_\kappa^2)=2\pi\sigma^2/(27\kappa)$. $\square$

**Remark 4.3 (which $\theta$).**
1. *Lebesgue-a.e. $\theta$ is the correct qualifier.* The constant algorithm $z^k\equiv\theta_0e$, which ignores all responses and belongs to $\mathcal A_1(b)$, has $\Lambda_{\theta_0}=0$ surely. The statement "for every $\theta$" therefore fails for general algorithms, and the exceptional null set $N_{\mathsf A}$ depends on the algorithm: the quantifiers are "for every $\mathsf A$ there is a null set $N_{\mathsf A}$".
2. *Prior-a.e.* For every prior $\Pi$ absolutely continuous with respect to Lebesgue measure, (a)–(c) hold for $\Pi$-a.e. $\theta$; in particular the Bayesian joint law gives $\mathbb Q_\Pi(k\lVert V_\theta(z^k)\rVert\to0)=0$.
3. *Sharpness of the constant in (b).* At $q=1$ (so $\kappa=b_0/2$) the sample-mean algorithm of Remark 3.3(a) has $k\lVert V_\theta(\hat z^k)\rVert\to\sigma\sqrt{2/b_0}\,\lvert Z\rvert$ in law, $Z\sim N(0,1)$, hence $\lim_k\mathsf P_\theta(k\lVert V_\theta(\hat z^k)\rVert\le\varepsilon)=\sqrt{b_0/\pi}\,\varepsilon/\sigma+O(\varepsilon^3)$. This matches $c_\kappa\varepsilon=\sqrt{b_0/\pi}\,\varepsilon/\sigma$ to first order in $\varepsilon$.

**Corollary 4.4 (sampling schedules, almost sure).** Let $b_k=\lceil b_0(k+\alpha)^q\rceil$ and $\mathsf A\in\mathcal A(b)$. For Lebesgue-a.e. $\theta\in[-D,D]$:
1. if $q<1$, then $\kappa=0$ and $\limsup_kk\lVert V_\theta(z^k)\rVert=+\infty$ $\mathsf P_\theta$-a.s.;
2. if $q=1$, then $\kappa=b_0/2$, $\mathsf P_\theta(\limsup_kk\lVert V_\theta(z^k)\rVert<\varepsilon)\le\sqrt{b_0/\pi}\,\varepsilon/\sigma$ for every $\varepsilon>0$, and $\limsup_kk^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge4\pi\sigma^2/(27b_0)$.

Consequently, for an algorithm in $\mathcal A(b)$ to have $k\lVert V(z^k)\rVert\to0$ a.s. on Lebesgue-almost every instance of the Gaussian family requires $n_k/k^2\to\infty$; for polynomial schedules this means $q>1$.

*Proof.* Corollary 3.4 gives $\kappa=0$ for $q<1$ and $\kappa=b_0/2$ for $q=1$; apply Theorem 4.2. The last sentence uses that Theorem 4.2(a) applies whenever $\liminf_kn_k/k^2<\infty$. $\square$

**Proposition 4.5 (the algorithm of BRIEF §4: every $\theta$).** Let $\alpha>2$, $0<s<\frac{1}{2L}$, let $(\gamma_k)$ be any real sequence, and let $z^1,\bar z^0$ be deterministic initial points. Let $\mathsf A$ be the algorithm of BRIEF §4 with schedule $b$, and assume $\kappa=\liminf_kn_k/k^2<\infty$. Then on the one-dimensional Gaussian family, for **every** $\theta\in\mathbb R$ and every $\varepsilon>0$,

$$
\mathsf P_\theta\Big(\limsup_{k\to\infty}k\lVert V_\theta(z^k)\rVert<\varepsilon\Big)\le\sqrt{\frac{2\kappa}{\pi}}\,\frac{\varepsilon}{\sigma},\qquad \limsup_{k\to\infty}k^2\,\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2\ge\frac{2\pi\sigma^2}{27\kappa}.
$$

In particular $\limsup_kk\lVert V_\theta(z^k)\rVert>0$ almost surely, for every $\theta$.

*Proof.* Let $\bar\xi_k:=b_k^{-1}\sum_{i=n_{k-1}+1}^{n_k}\xi_i$ be the batch mean of iteration $k$. On $P_\theta$, $\widehat V_{\mathcal B_k}(x)=L(x-\theta e)+\bar\xi_ke$. Each step of BRIEF §4 is affine: $\bar z^k$ is affine in $(z^k,z^{k-1},v_{k-1})$; $v_k=L(\bar z^k-\theta e)+\bar\xi_ke+(1-\gamma_k)\big(v_{k-1}-L(\bar z^{k-1}-\theta e)-\bar\xi_ke\big)$ is affine in $(\bar z^k,\bar z^{k-1},v_{k-1},\theta,\bar\xi_k)$; $z^{k+1}$ is affine in $(\bar z^k,v_k,v_{k-1})$; and $v_0=L(\bar z^0-\theta e)+\bar\xi_0e$. By induction there are deterministic vectors $c_k,a_k,\beta_{k,j}\in\mathcal H$ with

$$
z^k=c_k+\theta a_k+\sum_{j=0}^{k-1}\bar\xi_j\,\beta_{k,j}=:z^k_{\rm det}(\theta)+N_k .
$$

Here $z^k_{\rm det}(\theta)$ is the run with all batch means set to $0$, and $N_k$ is a measurable function of $(\bar\xi_0,\dots,\bar\xi_{k-1})$ whose law does not depend on $\theta$. In the noise-free run, $v_0=V_\theta(\bar z^0)$, and $v_{k-1}=V_\theta(\bar z^{k-1})$ implies $v_k=V_\theta(\bar z^k)+(1-\gamma_k)\cdot0$; so the noise-free run is Algorithm 2 of Boţ–Csetnek–Nguyen (FoCM 2025, local file line 1660) applied to the monotone $L$-Lipschitz operator $V_\theta$. Theorem 17 there (line 2118) gives $k\lVert V_\theta(z^k_{\rm det}(\theta))\rVert\to0$. Since $V_\theta(z^k)=V_\theta(z^k_{\rm det}(\theta))+LN_k$,

$$
\big\lvert\,k\lVert V_\theta(z^k)\rVert-kL\lVert N_k\rVert\,\big\rvert\le k\lVert V_\theta(z^k_{\rm det}(\theta))\rVert\to0,
$$

so $\Lambda_\theta=\limsup_kkL\lVert N_k\rVert$, and $p(\varepsilon):=\mathsf P_\theta(\Lambda_\theta<\varepsilon)$ does not depend on $\theta$. Likewise, by Minkowski's inequality, $\big\lvert(k^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2)^{1/2}-(k^2L^2\mathbb E\lVert N_k\rVert^2)^{1/2}\big\rvert\le k\lVert V_\theta(z^k_{\rm det}(\theta))\rVert\to0$, so $\limsup_kk^2\mathbb E_\theta\lVert V_\theta(z^k)\rVert^2=\limsup_kk^2L^2\mathbb E\lVert N_k\rVert^2$ does not depend on $\theta$ either. The algorithm belongs to $\mathcal A_2(b)$ (Remark 1.4), so Theorem 4.2(a),(c) hold at some $\theta_1\notin N_{\mathsf A}$, and both $\theta$-free quantities satisfy the stated bounds. $\square$

**Remark 4.6 (scope of Proposition 4.5).** The proof uses two properties: the method is affine in its iterates and oracle outputs, and its noise-free version has $o(1/k)$ last-iterate residual for every monotone $L$-Lipschitz operator. It therefore covers plain mini-batch Fast OGDA ($\gamma_k\equiv1$) and every other affine scheme with these two properties.

**Remark 4.7 (route).** The route suggested in the task uses a Gaussian prior on $\mathbb R$ and the exact Gaussian posterior; this gives Bayes-a.s. statements for one prior, and truncation to $[-D,D]$ then needs a separate argument. Lemma 4.1 uses the flat prior on an arbitrary interval and gives an explicit bound with an edge term $2r/\ell$. Lebesgue differentiation then turns interval averages into a pointwise a.e. statement with an explicit constant that is sharp to first order (Remark 4.3.3). Theorem 4.2 is a rate-$k$, almost-sure analogue of the classical fact that superefficiency is confined to Lebesgue-null parameter sets (Le Cam). No form of Le Cam's theorem is used in the proofs.

**Remark 4.8 (pulse-noise example, optional item 5).** Not attempted. On the Gaussian family, Proposition 4.5 already shows that the algorithm of BRIEF §4 fails to have $k\lVert V(z^k)\rVert\to0$ a.s. at every $\theta$ whenever $\liminf_kn_k/k^2<\infty$, which covers all $q\le1$. A pulse construction would add only failure under heavy-tailed noise, or on instances with $L_\Delta>0$.

## 5. Comparison with Foster et al. (COLT 2019) and Lee–Kim Theorem 5.1

1. **What is counted.** Foster et al. (2019) and Lee–Kim (Theorem 5.1, App. C) count the total number $Q$ of oracle queries needed for $\mathbb E\,\mathcal R(\hat z)^2\le\epsilon$, where a query to a stored sample costs one query. Here the count is the number $n_k$ of fresh samples drawn up to iteration $k$; re-queries are free and unlimited, and the rate is indexed by iterations under a prescribed schedule. Remark 3.3(b) converts between the two: Theorem 3.2 implies the $\Omega(\sigma^2/\epsilon)$ query lower bound, which Lee–Kim §1 attribute to Foster et al. (local file, line 113). Theorem 3.2 gives it with the explicit constant $\pi^2$ and for oracles that permit same-sample re-queries.
2. **Mechanism.** Lee–Kim App. C.1 rescale the noisy-binary-search family of Foster et al. [2019, Theorem 11] (number as cited by Lee–Kim, unverified against the original). There, $M$ hypotheses and Fano's inequality give $\Omega(M^2\log M)$ queries at $\epsilon_M=(256M^4)^{-1}$, with $L=L_\Delta=3$, $D=1$, $\sigma^2=M^{-2}$ (Lemmas C.1–C.3). The stochastic operators are random piecewise-linear interpolations of sign vectors, a new query point reveals new coordinates, and $L_\Delta>0$ is essential to the construction. Theorem 3.2 uses a one-parameter Gaussian shift with $L_\Delta=0$, in which a sample carries one Gaussian observation regardless of the number of evaluations (Lemma 2.1), and van Trees in place of Fano. It produces no logarithmic factor; its point is the $\sigma^2/n_k$ term in the schedule currency.
3. **What each bound excludes under a schedule (inference, not a theorem).** Suppose an algorithm in $\mathcal A_m(b)$ makes $Q_k\le C_Qn_k$ queries up to iteration $k$ and guarantees $\sup_{P\in\mathcal P(3,3,\sigma,1)}\mathbb E_P\lVert V(z^k)\rVert^2\le C_0/k^2$. Lee–Kim's lifted family lies in $\mathcal P(3,3,\sigma,1)$ whenever $M^{-1}\le\sigma$. The accuracy $\epsilon_M$ is reached at $k_M:=\lceil16\sqrt{C_0}M^2\rceil$, so Lee–Kim (31) and Lemma C.3 force $C_Qn_{k_M}\ge Q_{k_M}\ge cM^2\log M$, i.e. $n_k\gtrsim k\log k$ along $k=k_M$. Theorem 3.2 forces $n_k\ge\sigma^2k^2/C_0-\pi^2\sigma^2/(L^2D^2)$ for every $k$. For $b_k\asymp k^q$, the first constraint holds for every $q>0$, and the second requires $q\ge1$, or $q>1$ for $o(1/k^2)$. With $\sigma$ fixed, the binding statistical constraint is therefore Theorem 3.2. Once $n_k\gg k^2$ the two terms of $L^2D^2/k^2+\sigma^2/n_k$ are unbalanced, and the Lee–Kim logarithm, which lives in the balanced regime $LD/\sqrt\epsilon\asymp\sigma^2/\epsilon$, does not appear (formal question, §7).
4. **Expectation versus almost sure.** The bounds of Foster et al. and Lee–Kim are minimax bounds in expectation. Section 4 adds instance-wise statements for Lebesgue-a.e. instance: almost-sure (Theorem 4.2(a)), in probability (b), and mean square (c). These are the statements against which the almost-sure part of the main theorem has to be matched.
5. **Algorithm class.** Lee–Kim App. C allows adaptive randomized algorithms that query fresh or stored samples at history-dependent points. Via Remark 3.3(b) this is contained in $\mathcal A(b)$. The class $\mathcal A(b)$ additionally prescribes how many fresh samples arrive in each iteration, which is what permits statements in the iteration index.

## 6. Consequences for the main theorem (BRIEF §7)

1. For every algorithm that draws $b_k$ fresh samples in iteration $k$ (any re-use, any number of query points, any output rule), each of the following requires $n_k/k^2\to\infty$:
   (i) uniform mean-square $o(1/k^2)$ (Corollary 3.4);
   (ii) $k\lVert V(z^k)\rVert\to0$ a.s. on Lebesgue-almost every Gaussian instance (Theorem 4.2(a));
   (iii) instance-wise mean-square $o(1/k^2)$ on almost every Gaussian instance (Theorem 4.2(c)).
   For $b_k=\lceil b_0(k+\alpha)^q\rceil$ the requirement is $q>1$. The threshold $q>1$ of the target theorem is therefore sharp for its almost-sure claim and for $o(1/k^2)$ in mean square.
2. For $q<1$, even uniform mean-square $O(1/k^2)$ is impossible, and $\limsup_kk\lVert V(z^k)\rVert=+\infty$ a.s. on almost every Gaussian instance.
3. For $q=1$: $o(1/k^2)$ and a.s. $o(1/k)$ are impossible, while uniform mean-square $O(1/k^2)$ is not excluded by the information bound. Whether the algorithm of BRIEF §4 attains $O(1/k^2)$ at $q=1$ remains open.
4. For the algorithm of BRIEF §4 the almost-sure failure at $q\le1$ holds at every Gaussian instance (Proposition 4.5), with any $\gamma_k$.
5. All bounds hold with $L_\Delta=0$. The fixed-batch incompatibility of BRIEF §7 (third bullet, $L_\Delta>0$) is a separate, algorithm-specific mechanism; the present bounds do not address it.

## References

- R. I. Boţ, E. R. Csetnek, D.-K. Nguyen. Fast Optimistic Gradient Descent Ascent (OGDA) method in continuous and discrete time. *Found. Comput. Math.* 25 (2025) 163–222. Local file checked: Algorithm 2, Theorem 17.
- Y. Carmon, J. C. Duchi, O. Hinder, A. Sidford. Lower bounds for finding stationary points I. *Math. Program.* 184 (2020) 71–120. Bibliographic data as listed in the local `park_ryu.txt`; content not checked here.
- D. J. Foster, A. Sekhari, O. Shamir, N. Srebro, K. Sridharan, B. Woodworth. The complexity of making the gradient small in stochastic convex optimization. *COLT 2019*, PMLR 99, 1319–1345. Cited through Lee–Kim; Theorem 11 number unverified.
- R. D. Gill, B. Y. Levit. Applications of the van Trees inequality: a Bayesian Cramér–Rao bound. *Bernoulli* 1 (1995) 59–79. Bibliographic data from memory, unverified; only the special case proved in Lemma 3.1 is used.
- J. Lee, D. Kim. arXiv 2609.35631 (VRAF, RRSEG). Local file checked: Assumptions 2.1–2.4, Theorem 5.1, App. C.
- J. Park, E. K. Ryu. Exact optimal accelerated complexity for fixed-point iterations. *ICML 2022* (Proceedings of the 39th ICML). Local file checked: Theorems 4.1 and 4.6.
- H. L. Van Trees. *Detection, Estimation, and Modulation Theory, Part I.* Wiley, 1968. Bibliographic data from memory, unverified.
- T. Yoon, E. K. Ryu. Accelerated algorithms for smooth convex-concave minimax problems with $O(1/k^2)$ rate on squared gradient norm. *ICML 2021*, 12098–12109. Bibliographic data as listed in Lee–Kim; theorem content unverified.
