# C. Fixed-batch incompatibility of STORM–Fast OGDA with a constant step

*Overnight derivation C, 2026-10-29. Theory only; no numerical experiment or simulation was run. Theorem and equation numbers of [BCN] and [LK] were checked in the local text files listed in §8.*

## 0. Status

| # | Claim | Status |
|---|---|---|
| L1 | Momentum form of the stochastic Fast OGDA and the conditional-variance identities (Lemmas 1.1, 1.2) | PROVED |
| L2 | Response of a degenerate coordinate: window bound $a_{k,i}\le -s/2$ and decay bound $\lvert a_{k,i}\rvert\le C_a s(\tfrac{i+\alpha+1}{k+\alpha+1})^{q}$ (Lemmas 2.2, 2.3) | PROVED, explicit constants |
| L3 | Tracking lemma: in a coordinate with $V=\lambda\,\mathrm{id}$ and $s\lambda\le 1/8$, $\lVert\lambda x^k+\varepsilon^x_k\rVert_{L^2}=O(k^{-\min\{\nu,3/5\}})$ if $\lVert\varepsilon^x_k-\varepsilon^x_{k-1}\rVert_{L^2}=O(k^{-\nu})$ (Lemma 2.4) | PROVED (constant finite, not explicit) |
| P1 | **Main result.** Bounded-variance instance in $\mathbb R^2$, $b_k\equiv b$, constant $s$, $\alpha>2$, $\gamma_k=c/(k+\alpha)$, $c\in(1/2,1+\alpha]$, $L_\Delta>0$, started at a solution: $\liminf_k\mathbb E\lVert V(z^k)\rVert^2\ge \frac{9\eta^2c^2s^2L_\Delta^2\sigma_0^2}{640\,b^2}>0$ (Proposition 3.3) | PROVED |
| C1 | The instance lies in the class of BRIEF §1–§2 for every $L,L_\Delta,\sigma>0$ and every $s\in(0,1/(2L))$ (Corollary 3.4) | PROVED |
| P2 | Two-stage relay in $\mathbb R^3$: for every $s>0$, $\liminf\mathbb E\lVert V(z^k)\rVert^2>0$ and $\mathbb E\lVert z^{k+1}-z^k\rVert^2\ge$ const; $\mathbb E\lVert\varepsilon_k\rVert^2\ge Ck$; if $s\lambda\le1/8$ also $\mathbb E\lVert V(z^k)\rVert^2\ge C'k$ (Proposition 4.1) | PROVED ($C'$ not explicit) |
| H1 | Task item 1 / scaling note §2: "$\mathbb E\lVert\varepsilon_k\rVert^2\ge\rho\,\mathbb E\lVert\varepsilon_{k-1}\rVert^2$, $\rho\ge1$, from the coefficient of $v_{k-1}$ in $\bar z^k-\bar z^{k-1}$" | NOT VALID AS STATED. Only the innovation $m_{k-1}$ enters without compensation (Remark 1.3). Replaced by window responses in degenerate coordinates (§2) |
| H2 | Scaling note §2: "$E_k$ is capped by $4\sigma^2$" | FAILED: Proposition 4.1(iii) gives $\mathbb E\lVert\varepsilon_k\rVert^2\ge Ck$ under bounded variance |
| R1 | Linear-noise version of P1 (variance-growth class, Kim–Alacaoglu Assumption 1.2) | Lower-bound mechanism PROVED (Remark 3.6); **GAP:** routine upper bounds for the tracking step not written |
| R2 | P1, P2 for arbitrary deterministic initial data; P1 for $c\in(0,1/2]$ | **GAP** (Remark 3.7) |
| P3 | $L_\Delta=0$: exact STORM error, $(k+\alpha)\mathbb E\lVert\varepsilon_k\rVert^2\to c^2\sigma^2/((2c-1)b)$ (Proposition 5.1) | PROVED |
| P4 | $L_\Delta=0$ on the same family, $s\lambda\le1/8$: $(k+\alpha)\mathbb E\lVert V(z^k)\rVert^2\to c^2\sigma_x^2/((2c-1)b)$ from a solution; general data add the deterministic Fast OGDA residual $o(1/k^2)$ (Proposition 5.2) | PROVED |
| P4' | Same for $s\lambda\in(1/8,1/2)$ | **GAP:** needs a sharper Lyapunov function than in Lemma 2.4 |
| P5 | Fixed batch, any $L_\Delta\ge0$: iterates in a degenerate coordinate satisfy $\mathbb E\lvert y^k\rvert^2\ge Ck$ and do not converge a.s. (Proposition 5.3) | PROVED |
| H3 | Step sizes $s_k\asymp k^{-\theta/2}$: self-consistency $L_\Delta^2s_k^2\lesssim\gamma_k$, trade-off $N^{\theta-2}$ vs $\sigma^2N^{-\theta}$, VRAF $=\theta=1$ (§6) | HEURISTIC; VRAF parameter check against [LK, Thm 4.1, Rem 4.2] verified |
| H4 | Well-conditioned 1-D instance $V=\lambda z$ with multiplicative noise does not fail when $L_\Delta^2 s/(b\lambda)$ is small | HEURISTIC, not proved (Remark 3.8) |

**Summary.**

1. On a monotone linear instance in $\mathbb R^2$ with bounded variance and mean-square Lipschitz noise, the fixed-batch STORM–Fast OGDA with constant step keeps $\mathbb E\lVert V(z^k)\rVert^2$ bounded away from zero, even when started at a solution. The residual tracks the STORM error of the readout coordinate ($\mathbb E\lVert V(z^k)\rVert^2-\mathbb E\lvert\varepsilon^x_k\rvert^2\to0$), and that error stays bounded with $\liminf\ge\varepsilon_*>0$.
2. The mechanism: the constant step converts the vanishing error $\mathbb E\lvert\varepsilon^y_k\rvert^2\asymp\sigma_0^2/(bk)$ in a direction where $V$ vanishes into increments of the same order. The same-sample difference re-injects them as innovations of variance $\asymp L_\Delta^2s^2\sigma_0^2/(b^2k)$. STORM with $\gamma_k=c/(k+\alpha)$ has memory of length $\asymp k$ and sums these to a constant.
3. The heuristic "one-step coefficient $\Rightarrow\rho\ge1$" is not the mechanism. In strongly monotone directions $V(\bar z)$ compensates the slowly varying part of the error; only directions where $V$ is degenerate carry the accumulation.
4. With $L_\Delta=0$ on the same family, the residual is $o(1/k^2)+\frac{c^2}{2c-1}\frac{\sigma_x^2}{bk}(1+o(1))$. With $c=1$ this is the accelerated deterministic term plus exactly $\sigma_x^2/n_k$ asymptotically, on this instance.

---

## 1. Setting and two exact identities

**Standing assumptions (S).** $\mathcal H=\mathbb R^d$; batch size $b_k\equiv b\in\mathbb N$ ($q=0$); constant step $s>0$; $\alpha>2$; $\gamma_k=c/(k+\alpha)$ with $c\in(1/2,1+\alpha]$, so that $\gamma_k\in(0,1]$ for $k\ge1$. Unless stated otherwise $z^0=z^1=\bar z^0=0$. The restriction $s<1/(2L)$ of BRIEF §3 is used only in §5; all lower bounds below hold for every $s>0$.

For $k\ge1$ set

$$
\theta_k=\frac{k}{k+\alpha},\qquad \beta_k=\frac{\alpha s}{2(k+\alpha)},\qquad \zeta_k=s-\beta_k=\frac s2\Big(1+\frac{k}{k+\alpha}\Big),
$$

so that the algorithm of BRIEF §4 reads

$$
\bar z^k=z^k+\theta_k(z^k-z^{k-1})-\beta_kv_{k-1},\qquad v_k=\widehat V_{\mathcal B_k}(\bar z^k)+(1-\gamma_k)\big(v_{k-1}-\widehat V_{\mathcal B_k}(\bar z^{k-1})\big),\qquad z^{k+1}=\bar z^k-\zeta_k(v_k-v_{k-1}),
$$

with $v_0=\widehat V_{\mathcal B_0}(\bar z^0)$. Let $\delta_k:=\widehat V_{\mathcal B_k}-V$, $\varepsilon_k:=v_k-V(\bar z^k)$, $m_0:=\varepsilon_0=\delta_0(\bar z^0)$ and $m_k:=\delta_k(\bar z^k)-(1-\gamma_k)\delta_k(\bar z^{k-1})$ for $k\ge1$. Put $\pi_{i,j}:=\prod_{l=i+1}^{j}(1-\gamma_l)$ and $\Theta_{j,k}:=\prod_{l=j+1}^{k}\theta_l$ (empty products are $1$), and $\mathbb E_k:=\mathbb E[\,\cdot\mid\mathcal F_k]$.

**Lemma 1.1 (momentum form).** Let $d_k:=z^{k+1}-z^k$ and $r_k:=d_k+sv_k$ for $k\ge0$. For every $k\ge1$,

$$
r_k=\theta_kr_{k-1}+\beta_kv_k, \tag{1.1}
$$

$$
\bar z^k=z^k+\theta_kr_{k-1}-\zeta_kv_{k-1}, \tag{1.2}
$$

$$
z^{k+1}=z^k+\theta_kr_{k-1}-\zeta_kv_k, \tag{1.3}
$$

and for every $k\ge2$

$$
\bar z^k-\bar z^{k-1}=\theta_kr_{k-1}-(\zeta_{k-1}+\zeta_k)v_{k-1}+\zeta_{k-1}v_{k-2}. \tag{1.4}
$$

Moreover $\theta_kr_{k-1}=\Theta_{0,k}(z^1-z^0)+\sum_{j=0}^{k-1}\Theta_{j,k}\tilde\beta_jv_j$ with $\tilde\beta_0:=s$ and $\tilde\beta_j:=\beta_j$ for $j\ge1$.

*Proof.* Inserting the first update into the second gives $d_k=\theta_kd_{k-1}-\beta_kv_{k-1}-\zeta_k(v_k-v_{k-1})$. Since $\zeta_k-\beta_k=s-2\beta_k=s\theta_k$, this is $d_k=\theta_k(d_{k-1}+sv_{k-1})-\zeta_kv_k=\theta_kr_{k-1}-\zeta_kv_k$, which is (1.3). Then $r_k=d_k+sv_k=\theta_kr_{k-1}+(s-\zeta_k)v_k$ and $s-\zeta_k=\beta_k$, which is (1.1). Next, $\bar z^k=z^k+\theta_kd_{k-1}-\beta_kv_{k-1}=z^k+\theta_kr_{k-1}-(s\theta_k+\beta_k)v_{k-1}$ and $s\theta_k+\beta_k=\zeta_k$, which is (1.2). Subtracting (1.2) at $k-1$ from (1.2) at $k$ and using (1.3) at $k-1$ gives (1.4). Unrolling (1.1) from $r_0=z^1-z^0+sv_0$ and using $\theta_k\Theta_{j,k-1}=\Theta_{j,k}$ gives the last formula. $\square$

**Lemma 1.2 (innovations).**
(a) $\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+m_k$ and $\mathbb E_km_k=0$. Hence $\varepsilon_k=\sum_{i=0}^k\pi_{i,k}m_i$ and, when the $m_i$ are square integrable, $\mathbb E\lVert\varepsilon_k\rVert^2=\sum_{i=0}^k\pi_{i,k}^2\,\mathbb E\lVert m_i\rVert^2$.
(b) $z^{k+1}-\mathbb E_kz^{k+1}=-\zeta_km_k$ for $k\ge1$. In particular $\mathbb E\lVert z^{k+1}-z^k\rVert^2\ge\zeta_k^2\,\mathbb E\lVert m_k\rVert^2$, and the same holds for every linear image of $z^{k+1}$.
(c) For $k\ge2$, $\bar z^k-\bar z^{k-1}-\mathbb E_{k-1}[\bar z^k-\bar z^{k-1}]=-\kappa_km_{k-1}$ with $\kappa_k:=\zeta_{k-1}+\zeta_k-\theta_k\beta_{k-1}\to2s$.

*Proof.* (a) is the computation of BRIEF §4. For $i<j$, $m_i$ is $\mathcal F_{i+1}\subseteq\mathcal F_j$-measurable, so $\mathbb E\langle m_i,m_j\rangle=\mathbb E\langle m_i,\mathbb E_jm_j\rangle=0$. (b) In (1.3), $z^k$ and $r_{k-1}$ are $\mathcal F_k$-measurable, and $v_k=V(\bar z^k)+(1-\gamma_k)\varepsilon_{k-1}+m_k$ with the first two terms $\mathcal F_k$-measurable. (c) In (1.4) write $\theta_kr_{k-1}=\theta_k\theta_{k-1}r_{k-2}+\theta_k\beta_{k-1}v_{k-1}$ by (1.1); $r_{k-2},v_{k-2}$ are $\mathcal F_{k-1}$-measurable and $v_{k-1}$ equals an $\mathcal F_{k-1}$-measurable term plus $m_{k-1}$. $\square$

**Remark 1.3 (what is re-injected).** BRIEF §5 and the scaling note §2 read Lemma 1.2(c) as a re-injection of size $L_\Delta^2\kappa_k^2\,\mathbb E\lVert\varepsilon_{k-1}\rVert^2/b$ per step. Lemma 1.2(c) is an identity for the innovation $m_{k-1}$ only. The full vector $v_{k-1}=V(\bar z^{k-1})+\varepsilon_{k-1}$ enters $\bar z^k-\bar z^{k-1}$, and $V(\bar z^{k-1})$ is correlated with $\varepsilon_{k-2}$. In a direction where $V$ is strongly monotone the iterates track $\lambda\bar z\approx-\varepsilon$ (Lemma 2.4 makes this precise), so the slowly varying part of $\varepsilon$ produces increments of size $O(\gamma_k\lVert\varepsilon\rVert/\lambda)$ only. Therefore the recursion $\mathbb E\lVert\varepsilon_k\rVert^2\ge\rho\,\mathbb E\lVert\varepsilon_{k-1}\rVert^2+\gamma_k^2\sigma^2/b$ with $\rho\ge1$ does not follow from the one-step coefficient $\kappa_k$. With the one-step bound alone one gets $\mathbb E\lVert m_k\rVert^2\ge(L_\Delta^2\kappa_k^2/b)\,\mathbb E\lVert m_{k-1}\rVert^2+\dots$ on linear instances, and $L_\Delta^2\kappa_k^2/b\to4L_\Delta^2s^2/b<1$ whenever $L_\Delta\le L$, $s<1/(2L)$. The accumulated error is converted into increments without compensation in directions where $V$ vanishes. Section 2 quantifies this.

---

## 2. Degenerate coordinates and the tracking lemma

### 2.1 Response of a degenerate coordinate

Call a unit vector $e$ *degenerate* if $\langle V(z),e\rangle=0$ for all $z$. Then $\langle v_j,e\rangle=\langle\varepsilon_j,e\rangle=\sum_{i\le j}\pi_{i,j}\langle m_i,e\rangle$. With zero initial data, (1.4) and Lemma 1.1 give for $k\ge1$

$$
\langle\bar z^k-\bar z^{k-1},e\rangle=\sum_{i=0}^{k-1}a_{k,i}\,\langle m_i,e\rangle, \tag{2.1}
$$

with the deterministic coefficients $a_{1,0}=-\beta_1$ and, for $k\ge2$,

$$
a_{k,i}=Q_{k,i}-(\zeta_{k-1}+\zeta_k)\pi_{i,k-1}+\zeta_{k-1}\pi_{i,k-2}\mathbf 1_{\{i\le k-2\}},\qquad Q_{k,i}:=\sum_{j=i}^{k-1}\Theta_{j,k}\tilde\beta_j\pi_{i,j}\ge0.
$$

(For $k=1$: $\bar z^1=z^1+\theta_1r_0-\zeta_1v_0=(s\theta_1-\zeta_1)v_0=-\beta_1v_0$.) By Lemma 1.2(a),

$$
\mathbb E\langle\bar z^k-\bar z^{k-1},e\rangle^2=\sum_{i=0}^{k-1}a_{k,i}^2\,\mathbb E\langle m_i,e\rangle^2. \tag{2.2}
$$

This identity holds for any square-integrable martingale differences $m_i$, whatever their dependence on the past; only the coefficients must be deterministic, which is the case because $V$ vanishes along $e$.

**Constants.**

$$
\eta:=\frac{1}{4(c+\alpha)+1},\qquad k_0:=16(c+\alpha)+4,\qquad W_k:=\{i\in\mathbb Z:(1-\eta)k\le i\le k-2\},
$$

$$
q:=\min\{c,\alpha-1\}\in(1/2,\alpha-1],\qquad C_a:=\frac{\alpha+29}{2},\qquad C_\tau:=C_a^2\Big[(\alpha+1)+\frac{9c^2}{4(2q-1)}\Big].
$$

**Lemma 2.1 (products).** Let $0\le i\le j$.
(a) $\pi_{i,j}\le\big(\frac{i+\alpha+1}{j+\alpha+1}\big)^c$ and $\Theta_{i,j}\le\big(\frac{i+\alpha+1}{j+\alpha+1}\big)^\alpha$.
(b) $\pi_{i,j}\ge1-\frac{c(j-i)}{i+\alpha}$, and for $i\ge1$, $1-\Theta_{i-1,j}\le\frac{\alpha(j-i+1)}{i+\alpha}$.
(c) For $i\ge1$, $\sum_{l=i}^{j}\Theta_{l,j}\frac{\alpha}{l+\alpha}=1-\Theta_{i-1,j}\le1$.
(d) If $i+\alpha\ge2c$, then $\pi_{i,j}\ge\big(\frac{i+\alpha}{j+\alpha}\big)^c e^{-c^2/(i+\alpha)}$.

*Proof.* (a) $1-u\le e^{-u}$ and $\sum_{l=i+1}^j\frac1{l+\alpha}\ge\ln\frac{j+\alpha+1}{i+\alpha+1}$. (b) $\prod(1-u_l)\ge1-\sum u_l$ for $u_l\in[0,1]$, with $\sum_{l=i+1}^j\gamma_l\le\frac{c(j-i)}{i+1+\alpha}$ and $\sum_{l=i}^j\frac{\alpha}{l+\alpha}\le\frac{\alpha(j-i+1)}{i+\alpha}$. (c) $\Theta_{l,j}-\Theta_{l-1,j}=\Theta_{l,j}(1-\theta_l)=\Theta_{l,j}\frac{\alpha}{l+\alpha}$; telescope. (d) $\ln(1-u)\ge-u-u^2$ on $[0,1/2]$, $\sum_{l=i+1}^j\frac1{l+\alpha}\le\ln\frac{j+\alpha}{i+\alpha}$, $\sum_{l>i}(l+\alpha)^{-2}\le\frac1{i+\alpha}$. $\square$

**Lemma 2.2 (window).** For every $k\ge k_0$ and $i\in W_k$: $a_{k,i}\le-s/2$. Moreover $\#W_k\ge\eta k/2$, and $\pi_{i,k}\ge3/4$ whenever $(1-\eta)k\le i\le k$.

*Proof.* Let $k\ge k_0$, $i\in W_k$; then $i\ge1$ and $\pi_{i,k-1}=(1-\gamma_{k-1})\pi_{i,k-2}$, so

$$
a_{k,i}=Q_{k,i}-A_k\pi_{i,k-2},\qquad A_k:=(\zeta_{k-1}+\zeta_k)(1-\gamma_{k-1})-\zeta_{k-1}=\zeta_k-(\zeta_{k-1}+\zeta_k)\gamma_{k-1}.
$$

*Momentum term.* By $\pi\le1$ and Lemma 2.1(c),(b), $Q_{k,i}\le\frac s2(1-\Theta_{i-1,k})\le\frac{s\alpha}{2}\frac{k-i+1}{i+\alpha}$. Since $k-i\le\eta k$ and $i\ge(1-\eta)k$, $\frac{k-i+1}{i+\alpha}\le\frac{\eta}{1-\eta}+\frac{1}{(1-\eta)k}$, and $\frac{\eta}{1-\eta}=\frac{1}{4(c+\alpha)}$. With $1-\eta\ge8/9$ this gives $Q_{k,i}\le\frac s8+\frac{9s\alpha}{16k}$.

*Direct term.* $A_k\ge\zeta_k-2s\gamma_{k-1}\ge s\big(1-\frac{\alpha/2+2c}{k-1+\alpha}\big)\ge s\big(1-\frac{\alpha/2+2c}{k}\big)>0$. By Lemma 2.1(b), $\pi_{i,k-2}\ge1-\frac{c\eta}{1-\eta}=1-\frac{c}{4(c+\alpha)}\ge\frac34$.

Hence $a_{k,i}\le\frac s8+\frac{9s\alpha}{16k}-\frac{3s}4+\frac{3s}{4}\cdot\frac{\alpha/2+2c}{k}=-\frac{5s}8+\frac sk\big(\frac{15\alpha}{16}+\frac{3c}2\big)\le-\frac{5s}{8}+\frac{s(\alpha+2c)}{k}\le-\frac s2$, because $k\ge k_0\ge8(\alpha+2c)$. The count: $\#W_k\ge(k-2)-(1-\eta)k=\eta k-2\ge\eta k/2$ since $\eta k\ge\eta k_0=4$. The bound on $\pi_{i,k}$ is Lemma 2.1(b) as above. $\square$

**Lemma 2.3 (decay).** For $k\ge2$ and $0\le i\le k-1$, with $I:=i+\alpha+1$, $K:=k+\alpha+1$,

$$
\lvert a_{k,i}\rvert\le C_a\,s\,(I/K)^{q}.
$$

*Proof.* Let $J:=j+\alpha+1$. By Lemma 2.1(a) and $c\ge q$, $\Theta_{j,k}\pi_{i,j}\le(J/K)^\alpha(I/J)^c=(I/K)^q(J/K)^{\alpha-q}(I/J)^{c-q}\le(I/K)^q(J/K)^{\alpha-q}$. For $j\ge1$, $\beta_j=\frac{\alpha s}{2(j+\alpha)}\le\frac{(\alpha+1)s}{2J}$, hence

$$
\sum_{j=\max\{i,1\}}^{k-1}\Theta_{j,k}\beta_j\pi_{i,j}\le\frac{(\alpha+1)s}{2}(I/K)^q K^{-(\alpha-q)}\sum_{j=0}^{k-1}J^{\alpha-q-1}\le\frac{(\alpha+1)s}{2(\alpha-q)}(I/K)^q\le\frac{(\alpha+1)s}{2}(I/K)^q,
$$

since $x\mapsto x^{\alpha-q-1}$ is nondecreasing ($\alpha-q\ge1$) and $\sum_{j=0}^{k-1}J^{\alpha-q-1}\le\int_{\alpha+1}^{K}x^{\alpha-q-1}dx\le K^{\alpha-q}/(\alpha-q)$. The term $j=0$ (present only for $i=0$, $I=\alpha+1$) is $s\Theta_{0,k}\le s(I/K)^\alpha\le s(I/K)^q$. So $Q_{k,i}\le\frac{(\alpha+3)s}{2}(I/K)^q$. Next, $\pi_{i,k-1}\le(I/(k+\alpha))^c\le e^{c/(k+\alpha)}(I/K)^c\le e\,(I/K)^q$ (also for $i=k-1$, where $\pi=1$), and $\pi_{i,k-2}\le(I/(k+\alpha-1))^c\le e^{2c/(k+\alpha-1)}(I/K)^c\le e^2(I/K)^q$, using $c\le1+\alpha\le k+\alpha-1$. With $\zeta\le s$: $\lvert a_{k,i}\rvert\le s\big[\frac{\alpha+3}{2}+2e+e^2\big](I/K)^q\le C_as(I/K)^q$. $\square$

### 2.2 Tracking in a strongly monotone coordinate

Let $e_x$ be a coordinate direction with $\langle V(z),e_x\rangle=\lambda\langle z,e_x\rangle$ for all $z$, $\lambda>0$. Write $x^k,\bar x^k,v_k,\varepsilon_k$ for the $e_x$-components, so $v_k=\lambda\bar x^k+\varepsilon_k$, and put $\rho_k:=\theta_k\langle r_{k-1},e_x\rangle$. From (1.1)–(1.3), for $k\ge1$,

$$
v_{k+1}=\phi_kv_k+\psi_kv_{k-1}+\lambda\rho_{k+1}+(\varepsilon_{k+1}-\varepsilon_k),\qquad \phi_k:=1-\lambda(\zeta_k+\zeta_{k+1}),\quad\psi_k:=\lambda\zeta_k, \tag{2.3}
$$

$$
\rho_{k+1}=\theta_{k+1}(\rho_k+\beta_kv_k), \tag{2.4}
$$

$$
\lambda x^{k+1}+\varepsilon_{k+1}=v_{k+1}-\lambda\rho_{k+1}+\lambda\zeta_{k+1}v_k. \tag{2.5}
$$

Indeed, (1.2) at $k+1$ gives $\bar x^{k+1}=x^{k+1}+\rho_{k+1}-\zeta_{k+1}v_k$; multiplying by $\lambda$ and using $\lambda\bar x^{k+1}=v_{k+1}-\varepsilon_{k+1}$ gives (2.5). Using (1.3) for $x^{k+1}$ and (1.2) at $k$ for $\lambda x^k=v_k-\varepsilon_k-\lambda\rho_k+\lambda\zeta_kv_{k-1}$ gives (2.3). (2.4) is (1.1) multiplied by $\theta_{k+1}$.

**Lemma 2.4 (tracking).** Let $h:=s\lambda\le1/8$. Assume all variables are square integrable and $f_k:=\lVert\varepsilon_k-\varepsilon_{k-1}\rVert_{L^2}\le F(k+\alpha)^{-\nu}$ for all $k\ge1$, with $F<\infty$ and $\nu\in[0,1]$. Let $\nu':=\min\{\nu,3/5\}$. Then there is $C<\infty$ with

$$
\lVert\lambda x^k+\varepsilon_k\rVert_{L^2}\le C(k+\alpha)^{-\nu'}\qquad(k\ge1).
$$

*Proof.* All norms are $L^2$ norms. Let $\varrho_\pm$ be the roots of $\varrho^2-(1-2h)\varrho-h=0$ and $t:=-\varrho_->0$. Then $\varrho_+-t=1-2h$, $\varrho_+t=h$, $\varrho_+\in(0,1)$, and $g:=1-\varrho_+=\frac{1+2h-\sqrt{1+4h^2}}{2}\in[h(1-h),h]\subseteq[\tfrac78h,h]$, using $1\le\sqrt{1+4h^2}\le1+2h^2$.

*Step 1.* $\phi_k=1-2h+\lambda(\beta_k+\beta_{k+1})\in[3/4,1]$ and $\psi_k\in(0,h]$. Hence $\phi_k+t\le\varrho_++\frac{\alpha h}{k+\alpha}$ and $\psi_k/t\le h/t=\varrho_+$. With $N_k:=\lVert v_k\rVert+t\lVert v_{k-1}\rVert$ and $R_k:=\lVert\rho_k\rVert$, Minkowski's inequality in (2.3) gives

$$
N_{k+1}\le\Big(\varrho_++\frac{\alpha h}{k+\alpha}\Big)N_k+\lambda R_{k+1}+f_{k+1},\qquad R_{k+1}\le\theta_{k+1}(R_k+\beta_kN_k).
$$

*Step 2 (Lyapunov sequence).* Let $\hat\chi:=\frac{10}{9g}$, $\chi_k:=\hat\chi\beta_k$, $\Phi_k:=R_k+\chi_kN_k$, $p:=2/3$, $k_4:=\lceil\frac{80}{7}(\alpha+\frac1h)\rceil$. For $k\ge k_4$,

$$
\Phi_{k+1}\le\Big(1-\frac{p}{k+1+\alpha}\Big)\Phi_k+\chi_{k+1}f_{k+1}. \tag{2.6}
$$

Indeed, $\Phi_{k+1}\le(1+\lambda\chi_{k+1})R_{k+1}+\chi_{k+1}(\varrho_++\frac{\alpha h}{k+\alpha})N_k+\chi_{k+1}f_{k+1}$. First, $\lambda\chi_{k+1}=\frac{\hat\chi\alpha h}{2(k+1+\alpha)}$ and $\frac{\hat\chi h}{2}=\frac{5h}{9g}\le\frac{40}{63}$, so $(1+\lambda\chi_{k+1})\theta_{k+1}\le1-\frac{\alpha(1-40/63)}{k+1+\alpha}\le1-\frac{p}{k+1+\alpha}$ because $\frac{23\alpha}{63}>\frac{46}{63}>\frac23$. In particular $(1+\lambda\chi_{k+1})\theta_{k+1}\le1$. Second, with $\chi_{k+1}\le\chi_k$, the coefficient of $N_k$ is at most $\beta_k+\chi_k(\varrho_++\frac{\alpha h}{k+\alpha})$, and this is at most $(1-\frac{p}{k+1+\alpha})\chi_k$ iff $\hat\chi\big(g-\frac{\alpha h}{k+\alpha}-\frac{p}{k+1+\alpha}\big)\ge1$. This holds when $\frac{\alpha h+1}{k+\alpha}\le\frac{g}{10}$, which follows from $k+\alpha\ge\frac{80}{7}(\alpha+\frac1h)\ge\frac{10(\alpha h+1)}{g}$.

*Step 3 (integration).* Let $P_{j,k}:=\prod_{l=j+1}^k(1-\frac{p}{l+\alpha})\le(\frac{j+\alpha+1}{k+\alpha+1})^p$ and $K:=k+\alpha+1$. Since $\chi_jf_j\le\frac{\hat\chi\alpha sF}{2}(j+\alpha)^{-1-\nu'}\le\frac{9\hat\chi\alpha sF}{8}(j+\alpha+1)^{-1-\nu'}$ and $p-1-\nu'\in(-1,0)$,

$$
\Phi_k\le P_{k_4,k}\Phi_{k_4}+\frac{9\hat\chi\alpha sF}{8}K^{-p}\sum_{j=k_4+1}^{k}(j+\alpha+1)^{p-1-\nu'}\le(k_4+\alpha+1)^p\Phi_{k_4}K^{-\nu'}+\frac{9\hat\chi\alpha sF}{8(p-\nu')}K^{-\nu'},
$$

with $p-\nu'\ge1/15$. So $\Phi_k\le C_\Phi K^{-\nu'}$ for $k\ge k_4$. For $k\ge k_4$ also $\varrho_++\frac{\alpha h}{k+\alpha}\le1-\frac{9g}{10}$, hence $N_{k+1}\le(1-\frac g2)N_k+(\lambda C_\Phi+F)(k+\alpha)^{-\nu'}$. Splitting the geometric convolution at $j=k/2$ gives $N_k\le C_N(k+\alpha)^{-\nu'}$.

*Step 4.* By (2.5), $\lVert\lambda x^{k+1}+\varepsilon_{k+1}\rVert\le\lVert v_{k+1}\rVert+\lambda R_{k+1}+h\lVert v_k\rVert\le N_{k+1}+\lambda\Phi_{k+1}+\frac ht N_{k+1}\le2N_{k+1}+\lambda\Phi_{k+1}$, since $h/t=\varrho_+<1$ and $R\le\Phi$. The finitely many $k<k_4$ are absorbed in $C$. $\square$

---

## 3. Main result: a bounded-variance instance in $\mathbb R^2$

**Definition 3.1 (instance $\mathcal I_2$).** Parameters $\lambda>0$, $\sigma_0>0$, $\ell\ge0$, $\omega>0$, $\sigma_x\ge0$. Let $\mathcal H=\mathbb R^2\ni z=(y,x)$, $\xi=(\xi_1,\dots,\xi_4)$ with i.i.d. $\mathcal N(0,1)$ entries, $V(z,\xi):=V(z)+\delta_\xi(z)$ and

$$
V(y,x)=(0,\ \lambda x),\qquad \delta_\xi(y,x)=\Big(\sigma_0\xi_1,\ \frac{\ell}{\omega}\big(\xi_2\cos(\omega y)+\xi_3\sin(\omega y)\big)+\sigma_x\xi_4\Big).
$$

**Lemma 3.2.** (a) $V$ is monotone and $\lambda$-Lipschitz, and $Z=\mathbb R\times\{0\}$.
(b) $\mathbb E\,\delta_\xi(z)=0$ and $\mathbb E\lVert\delta_\xi(z)\rVert^2=\sigma_0^2+\ell^2/\omega^2+\sigma_x^2$ for every $z$.
(c) $\mathbb E\lVert\delta_\xi(z)-\delta_\xi(z')\rVert^2=\frac{4\ell^2}{\omega^2}\sin^2\frac{\omega(y-y')}{2}\le\ell^2\lVert z-z'\rVert^2$, and $\ell$ is the best constant, so $L_\Delta=\ell$.
(d) The batch noise $\delta_k$ is obtained by replacing $\xi_j$ with batch means $\bar\xi^k_j\sim\mathcal N(0,1/b)$, independent across $j$ and $k$.

*Proof.* (c) $(\cos a-\cos a')^2+(\sin a-\sin a')^2=4\sin^2\frac{a-a'}{2}$ and $\lvert\sin u\rvert\le\lvert u\rvert$, with equality of the ratio in the limit $y'\to y$. (d) $\delta_\xi(z)$ is linear in $\xi$. $\square$

The variance is uniformly bounded, the noise is mean-square Lipschitz, and same-sample access is available. The $x$-component of the noise depends on $y$ through a bounded, $1$-Lipschitz map onto the circle of radius $1/\omega$. This choice makes the STORM innovation depend on the increment of $y$ only (identity (3.2) below).

**Proposition 3.3 (fixed-batch incompatibility).** Assume (S), $\mathcal I_2$ with $\ell>0$, $h:=s\lambda\le1/8$, and $z^0=z^1=\bar z^0=0\in Z$. Let

$$
\tau_*^2:=\frac{c^2\eta s^2\sigma_0^2}{10\,b},\qquad \varepsilon_*:=\frac{9\eta\ell^2\tau_*^2}{64\,b}=\frac{9\eta^2c^2s^2\ell^2\sigma_0^2}{640\,b^2}.
$$

Then:
(i) $\liminf_k\mathbb E\lvert\varepsilon^x_k\rvert^2\ge\varepsilon_*$ and $\sup_k\mathbb E\lvert\varepsilon^x_k\rvert^2<\infty$;
(ii) $\lVert\lambda x^k+\varepsilon^x_k\rVert_{L^2}=O(k^{-1/2})$, hence $\lim_k\big(\mathbb E\lVert V(z^k)\rVert^2-\mathbb E\lvert\varepsilon^x_k\rvert^2\big)=0$;
(iii) $\liminf_k\mathbb E\lVert V(z^k)\rVert^2\ge\varepsilon_*>0$.

With $\ell=0$ ($L_\Delta=0$) the same instance satisfies $(k+\alpha)\mathbb E\lVert V(z^k)\rVert^2\to c^2\sigma_x^2/((2c-1)b)$ (Proposition 5.2).

**Corollary 3.4 (membership in the class).** Let $L,L_\Delta,\sigma>0$, $s\in(0,1/(2L))$, and $b,\alpha,c$ as in (S). Choose $\lambda:=\min\{L,1/(8s)\}$, $\sigma_0:=\sigma/2$, $\ell:=L_\Delta$, $\omega:=2L_\Delta/\sigma$, $\sigma_x:=\sigma/2$. Then $\mathcal I_2$ satisfies BRIEF §1–§2 with constants $(L,\sigma,L_\Delta)$: $V$ is monotone and $L$-Lipschitz, the variance equals $\frac34\sigma^2\le\sigma^2$, and the mean-square Lipschitz constant equals $L_\Delta$. The algorithm with these $(s,\alpha,b,c)$ satisfies

$$
\liminf_{k\to\infty}\mathbb E\lVert V(z^k)\rVert^2\ge\frac{9\eta^2c^2s^2L_\Delta^2\sigma^2}{2560\,b^2},\qquad \eta=\frac{1}{4(c+\alpha)+1}.
$$

Since $s<1/(2L)$, $\lambda\in(L/4,L]$: the residual coordinate is well conditioned.

*Proof of Proposition 3.3.*

*Step 0 (structure).* $e_y$ is degenerate. The $y$-noise is additive, so the STORM difference cancels it except for the weight: $m^y_0=\sigma_0\bar\xi^0_1$ and $m^y_i=\gamma_i\sigma_0\bar\xi^i_1$ for $i\ge1$. By (2.1), $\Delta\bar y_k:=\bar y^k-\bar y^{k-1}=\sum_ia_{k,i}m^y_i$. All $y$-variables are linear in $(\bar\xi^i_1)_i$, hence jointly centered Gaussian, and

$$
\Delta\bar y_k\sim\mathcal N(0,\tau_k^2),\qquad \tau_k^2=\frac{\sigma_0^2}{b}\Big(a_{k,0}^2+\sum_{i=1}^{k-1}a_{k,i}^2\gamma_i^2\Big). \tag{3.1}
$$

The $x$-innovations are $m^x_0=\frac\ell\omega\bar\xi^0_2+\sigma_x\bar\xi^0_4$ and, for $i\ge1$,

$$
m^x_i=\frac{\ell}{\omega}\Big[\bar\xi^i_2\big(\cos\omega\bar y^i-(1-\gamma_i)\cos\omega\bar y^{i-1}\big)+\bar\xi^i_3\big(\sin\omega\bar y^i-(1-\gamma_i)\sin\omega\bar y^{i-1}\big)\Big]+\gamma_i\sigma_x\bar\xi^i_4.
$$

Since $\bar y^i,\bar y^{i-1}$ are $\mathcal F_i$-measurable and $(\bar\xi^i_2,\bar\xi^i_3,\bar\xi^i_4)$ is independent of $\mathcal F_i$, the identity $(\cos a-r\cos a')^2+(\sin a-r\sin a')^2=(1-r)^2+4r\sin^2\frac{a-a'}{2}$ with $r=1-\gamma_i$ gives

$$
\mathbb E_i\lvert m^x_i\rvert^2=\frac{\ell^2}{b\,\omega^2}\Big[\gamma_i^2+4(1-\gamma_i)\sin^2\frac{\omega\Delta\bar y_i}{2}\Big]+\frac{\gamma_i^2\sigma_x^2}{b}. \tag{3.2}
$$

*Step 1 (seed coordinate).* For $k\ge k_0$, by Lemma 2.2 and $(k+\alpha)^2\le(17k/16)^2$ (as $k\ge16\alpha$),

$$
\tau_k^2\ge\frac{\sigma_0^2}{b}\sum_{i\in W_k}\frac{s^2}{4}\frac{c^2}{(i+\alpha)^2}\ge\frac{\sigma_0^2s^2c^2}{4b}\cdot\frac{\eta k/2}{(17k/16)^2}\ge\frac{\tau_*^2}{k}.
$$

For $k\ge2$, by Lemma 2.3, $\gamma_i^2\le\frac{9c^2}{4I^2}$ and $\sum_{i=1}^{k-1}I^{2q-2}\le\frac{K^{2q-1}}{2q-1}$ (valid for both signs of $2q-2$),

$$
\tau_k^2\le\frac{\sigma_0^2C_a^2s^2}{b}\Big[\Big(\frac{\alpha+1}{K}\Big)^{2q}+\frac{9c^2}{4(2q-1)K}\Big]\le\frac{C_\tau s^2\sigma_0^2}{b(k+\alpha)}, \tag{3.3}
$$

and (3.3) also holds for $k=1$ because $\tau_1^2=\beta_1^2\sigma_0^2/b\le s^2\sigma_0^2/(4b)$.

*Step 2 (innovations in the readout coordinate).* For $i\ge1$, Gaussianity of $\Delta\bar y_i$ gives $4\,\mathbb E\sin^2\frac{\omega\Delta\bar y_i}{2}=2(1-e^{-\omega^2\tau_i^2/2})$, and $1-e^{-u}\ge\frac{u}{1+u}$ yields

$$
\mathbb E\lvert m^x_i\rvert^2\ge\frac{\ell^2}{b}(1-\gamma_i)\frac{2}{\omega^2}\big(1-e^{-\omega^2\tau_i^2/2}\big)\ge\frac{\ell^2}{b}(1-\gamma_i)\frac{\tau_i^2}{1+\omega^2\tau_i^2/2}.
$$

Let $k_1:=\max\{k_0,\lceil\omega^2C_\tau s^2\sigma_0^2/(2b)\rceil\}$. For $i\ge k_1$, (3.3) gives $\omega^2\tau_i^2\le2$, $1-\gamma_i\ge1/2$, and Step 1 gives $\tau_i^2\ge\tau_*^2/i$, so

$$
\mathbb E\lvert m^x_i\rvert^2\ge\frac{\ell^2\tau_*^2}{4\,b\,i}\qquad(i\ge k_1). \tag{3.4}
$$

Upper bound: from (3.2), $4(1-\gamma)\sin^2(u/2)\le u^2$ and (3.3), $\mathbb E\lvert m^x_i\rvert^2\le\frac{\ell^2}{b}(\frac{\gamma_i^2}{\omega^2}+\tau_i^2)+\frac{\gamma_i^2\sigma_x^2}{b}\le\frac{F_1}{i+\alpha}$ with $F_1:=\frac{\ell^2C_\tau s^2\sigma_0^2}{b^2}+\frac{c^2(\ell^2/\omega^2+\sigma_x^2)}{b(1+\alpha)}$.

*Step 3 (STORM accumulation).* By Lemma 1.2(a), $\mathbb E\lvert\varepsilon^x_k\rvert^2=\sum_{i=0}^k\pi_{i,k}^2\mathbb E\lvert m^x_i\rvert^2$. For $(1-\eta)k\ge k_1$, keep only $i\in[(1-\eta)k,k]$: there are at least $\eta k$ such integers, $\pi_{i,k}\ge3/4$ (Lemma 2.2) and $1/i\ge1/k$, so (3.4) gives

$$
\mathbb E\lvert\varepsilon^x_k\rvert^2\ge\frac{9}{16}\cdot\frac{\ell^2\tau_*^2}{4b}\cdot\eta=\varepsilon_*.
$$

Upper bound: with Lemma 2.1(a) and $\sum_{i=1}^k(i+\alpha+1)^{2c-1}\le(K+1)^{2c}/(2c)$, $(1+1/K)^{2c}\le e^2$,

$$
\mathbb E\lvert\varepsilon^x_k\rvert^2\le\frac{\ell^2/\omega^2+\sigma_x^2}{b}+\frac32F_1K^{-2c}\sum_{i=1}^k(i+\alpha+1)^{2c-1}\le\frac{\ell^2/\omega^2+\sigma_x^2}{b}+\frac{3e^2F_1}{4c}=:E_{\max}.
$$

This proves (i).

*Step 4 (tracking).* $f_k=\lVert-\gamma_k\varepsilon^x_{k-1}+m^x_k\rVert\le\frac{c\sqrt{E_{\max}}}{k+\alpha}+\sqrt{\frac{F_1}{k+\alpha}}\le(c\sqrt{E_{\max}}+\sqrt{F_1})(k+\alpha)^{-1/2}$. Lemma 2.4 with $\nu=1/2$ gives $\lVert\lambda x^k+\varepsilon^x_k\rVert\le C(k+\alpha)^{-1/2}$. Since $\lVert V(z^k)\rVert_{L^2}=\lVert\lambda x^k\rVert_{L^2}$ and both $\lVert\lambda x^k\rVert,\lVert\varepsilon^x_k\rVert$ are bounded, $\lvert\mathbb E\lVert V(z^k)\rVert^2-\mathbb E\lvert\varepsilon^x_k\rvert^2\rvert\le C(k+\alpha)^{-1/2}\cdot2(\sqrt{E_{\max}}+C)\to0$. This proves (ii), and (iii) follows from (i) and (ii). $\square$

*Proof of Corollary 3.4.* Lemma 3.2 with the stated parameters; $\lambda\le L$ and $h=s\lambda\le1/8$; $\sigma_0^2+\ell^2/\omega^2+\sigma_x^2=\frac{\sigma^2}{4}+\frac{\sigma^2}{4}+\frac{\sigma^2}{4}$; insert $\sigma_0^2=\sigma^2/4$ in $\varepsilon_*$. $\square$

**Remark 3.5 (where each hypothesis enters).**
- *Constant step.* Lemma 2.2 gives $a_{k,i}\le-s/2$ on a window of $\asymp\eta k$ indices, uniformly in $k$. With $s$ replaced by a vanishing $s_k$ this coefficient would scale like $s_k$ (heuristic, §6), and Step 3 would give $\mathbb E\lvert\varepsilon^x_k\rvert^2\asymp s_k^2\to0$.
- *Fixed batch.* With $b_k\asymp k^{q}$, Step 1 becomes $\tau_k^2\asymp1/(kb_k)$ and Step 2 gives innovations $\asymp k^{-1-2q}$, whose STORM sum is $\asymp k^{-2q}\to0$ (heuristic, not written).
- *$L_\Delta>0$.* The factor $\ell^2$ in (3.4). For $\ell=0$, $\mathbb E\lvert m^x_i\rvert^2=\gamma_i^2\sigma_x^2/b$ and the error vanishes at rate $1/k$ (§5).
- *STORM weight $\gamma_k=c/(k+\alpha)$.* The memory $\pi_{i,k}\ge3/4$ on $[(1-\eta)k,k]$ turns innovations of variance $\asymp1/i$ into a constant. The harmonic borderline is exactly what the seed coordinate produces: $\mathbb E\lvert\varepsilon^y_k\rvert^2\asymp\sigma_0^2/(bk)$, increments of the same order, re-injection factor $\ell^2/b$.
- *A degenerate direction.* $y$ is the direction where $V$ vanishes; no compensation occurs there (Remark 1.3). The readout direction $x$ is well conditioned, and the residual there inherits the non-vanishing error through Lemma 2.4.

**Remark 3.6 (linear noise; variance-growth class).** Replace the $x$-noise by $\ell\xi_2y+\sigma_x\xi_4$. Then $\mathbb E\lVert\delta_\xi(z)\rVert^2=\sigma_0^2+\ell^2y^2+\sigma_x^2\le\sigma_0^2+\sigma_x^2+\ell^2\lVert z-z^0\rVert^2$ with $z^0=0$. This is [KA, Assumption 1.2] with $B=\ell$ (local file `kim_alacaoglu.txt`, line 206). The variance is unbounded along the drift of $y$ (Proposition 5.3). The innovation becomes $m^x_i=\ell\bar\xi^i_2(\bar y^i-(1-\gamma_i)\bar y^{i-1})+\dots$, which contains the position term $\gamma_i\bar y^{i-1}$. The lower bound survives by a sign argument. The response of $\bar y^{i}-(1-\gamma_i)\bar y^{i-1}$ to $m^y_j$ is $a_{i,j}+\gamma_iP_{i-1,j}$ with $P_{i-1,j}=\sum_{l=j+1}^{i-1}a_{l,j}$. For $j\in W_i$ and $i\ge k_0/(1-\eta)$, every $a_{l,j}$ with $j+2\le l\le i-1$ satisfies $j\in W_l$, hence $a_{l,j}\le-s/2$, and $a_{j+1,j}<0$. So $a_{i,j}$ and $P_{i-1,j}$ are both nonpositive and $(a_{i,j}+\gamma_iP_{i-1,j})^2\ge s^2/4$. Steps 1–3 then go through with exact second moments and without the Gaussian computation. **GAP:** the upper bound $f_k=O(k^{-1/2})$ needed for Lemma 2.4 requires $\mathbb E\lvert\bar y^k\rvert^2=O(k)$, which follows from Lemma 2.3 by summing $\lvert a_{l,i}\rvert$ over $l$; not written out.

**Remark 3.7 (scope).** (a) *General deterministic initial data.* The $y$-variables acquire a deterministic mean $\mu_k$ (the free response of Fast OGDA with $V=0$ along $e_y$, which decays like $\Theta_{0,k}\lesssim k^{-\alpha}$). Since $\mathbb E\cos(\omega(\mu+G))=\cos(\omega\mu)e^{-\omega^2\tau^2/2}\le e^{-\omega^2\tau^2/2}$ for $G\sim\mathcal N(0,\tau^2)$, Step 2 only improves. Step 4 needs the deterministic part of the $x$-coordinate, which is Algorithm 2 of [BCN] with residual $o(1/k)$ [BCN, Thm 17]. **GAP:** this bookkeeping is not written out. (b) *$c\in(0,1/2]$.* Lemma 2.2 and Step 1's lower bound hold, and $\tau_k\to0$. The upper bounds (3.3) change ($\tau_k^2\asymp k^{-2c}$ or $\log k/k$). **GAP:** the corresponding version of Steps 2–4 is not written.

**Remark 3.8 (heuristic H4: compensated directions).** Take $V(z)=\lambda z$ on $\mathbb R$ and $\delta_\xi(z)=\ell\xi_1z+\sigma\xi_2$, with no degenerate direction. For $k\gg1/(s\lambda)$ the coefficients in (2.3)–(2.4) are nearly constant. The response of $\bar z^k-(1-\gamma_k)\bar z^{k-1}$ to an innovation decays geometrically at rate $\approx\varrho_+$, with square sum $\asymp s/\lambda$. The slowly varying part of $\varepsilon$ is compensated ($\lambda\bar z\approx-\varepsilon$) and contributes $O(1/k)$. The innovation variances then satisfy $M_k\approx C_0\frac{\ell^2s}{b\lambda}M_k+\frac{\sigma^2\gamma_k^2}{b}$ for an absolute constant $C_0$. Hence $M_k=O(\gamma_k^2)$ and $\mathbb E\lvert V(z^k)\rvert^2=O(1/k)$ when $\ell^2s/(b\lambda)$ is small, and the second moments explode when it is large. Not proved. If correct, the fixed-batch failure needs a degenerate or ill-conditioned direction ($\lambda\lesssim L_\Delta^2s/b$) somewhere in the problem, and the merely monotone class always contains such instances.

---

## 4. A two-stage relay: growth of the error and of the residual

**Definition 4.0 (instance $\mathcal I_3$).** $\mathcal H=\mathbb R^3\ni z=(y,w,x)$, $\xi=(\xi_1,\dots,\xi_6)$ i.i.d. $\mathcal N(0,1)$, $V(z)=(0,0,\lambda x)$ and

$$
\delta_\xi(z)=\Big(\sigma_0\xi_1,\ \frac{\ell_w}{\omega_w}\big(\xi_2\cos\omega_wy+\xi_3\sin\omega_wy\big),\ \frac{\ell_x}{\omega_x}\big(\xi_4\cos\omega_xw+\xi_5\sin\omega_xw\big)+\sigma_x\xi_6\Big).
$$

As in Lemma 3.2: the variance equals $\sigma_0^2+\ell_w^2/\omega_w^2+\ell_x^2/\omega_x^2+\sigma_x^2$, and $L_\Delta=\max\{\ell_w,\ell_x\}$. Both $e_y$ and $e_w$ are degenerate.

Constants (with $k_1$ of Step 2 of Proposition 3.3 computed with $\omega=\omega_w$):

$$
D_1:=\frac{c^2\eta^2s^4\ell_w^2\sigma_0^2}{320\,b^2},\qquad D_2:=\frac{3\sqrt3\,C_a^2C_\tau\,\ell_w^2s^4\sigma_0^2}{2q\,b^2},\qquad \bar\omega_x:=\frac{\sqrt{2D_1}}{D_2},\qquad K_3:=\frac{4qb}{3\sqrt3\,C_a^2s^2\sigma_0^2\omega_w^2},
$$

and $k_*:=\max\{\lceil k_1/(1-\eta)\rceil,\lceil K_3\rceil\}$.

**Proposition 4.1.** Assume (S), $\mathcal I_3$ with $\ell_w,\ell_x>0$, $\omega_x\le\bar\omega_x$, zero initial data, and any $s>0$, $\lambda>0$. For $k\ge k_*$:
(i) $\mathbb E(\bar w^k-\bar w^{k-1})^2\ge D_1$, and $\mathbb E\lvert\varepsilon^w_k\rvert^2\ge\frac{9\eta^2c^2s^2\ell_w^2\sigma_0^2}{640b^2}$;
(ii) $\mathbb E\lvert m^x_k\rvert^2\ge\frac{\ell_x^2D_1}{4b}$; hence $\mathbb E\lVert z^{k+1}-z^k\rVert^2\ge\frac{9s^2\ell_x^2D_1}{64b}$ and $\mathbb E\lVert V(z^{k+1})\rVert^2\ge\frac{9\lambda^2s^2\ell_x^2D_1}{64b}$;
(iii) for $k\ge k_*/(1-\eta)$: $\mathbb E\lVert\varepsilon_k\rVert^2\ge\mathbb E\lvert\varepsilon^x_k\rvert^2\ge\frac{9\eta\ell_x^2D_1}{64b}\,k$;
(iv) if moreover $s\lambda\le1/8$: $\mathbb E\lVert V(z^k)\rVert^2\ge\frac{9\eta\ell_x^2D_1}{128b}\,k$ for all sufficiently large $k$.

Given $(L,L_\Delta,\sigma)$, the choice $\sigma_0=\sigma/2$, $\ell_w=L_\Delta$, $\omega_w=2L_\Delta/\sigma$, $\omega_x=\bar\omega_x$, $\ell_x=\min\{L_\Delta,\bar\omega_x\sigma/2\}$, $\sigma_x=0$, $\lambda\le L$ places $\mathcal I_3$ in the class of BRIEF §2. Statement (iii) refutes the "$4\sigma^2$ cap" of the scaling note §2: with uniformly bounded variance, the STORM error grows linearly in $k$.

*Proof.* *Step 1.* The $y$-chain is that of Proposition 3.3: (3.1), Step 1, (3.3).

*Step 2 (relay coordinate).* Let $\mathcal G:=\sigma(\bar\xi^j_1:j\ge0)$ (the seed path). For $i\ge1$, $m^w_i=\frac{\ell_w}{\omega_w}(\bar\xi^i_2A_i+\bar\xi^i_3B_i)$ with $A_i=\cos\omega_w\bar y^i-(1-\gamma_i)\cos\omega_w\bar y^{i-1}$ and $B_i=\sin\omega_w\bar y^i-(1-\gamma_i)\sin\omega_w\bar y^{i-1}$; also $A_0=1$, $B_0=0$. The $A_i,B_i$ are $\mathcal G$-measurable, and $(\bar\xi^i_2,\bar\xi^i_3)_i$ are i.i.d. $\mathcal N(0,I_2/b)$ and independent of $\mathcal G$. Conditionally on $\mathcal G$, the $m^w_i$ are independent $\mathcal N(0,S_i^2)$ with $S_i^2:=\frac{\ell_w^2}{b\omega_w^2}(A_i^2+B_i^2)$. By (2.1), conditionally on $\mathcal G$,

$$
\Delta\bar w_k:=\bar w^k-\bar w^{k-1}=\sum_{i=0}^{k-1}a_{k,i}m^w_i\sim\mathcal N(0,\Sigma_k^2),\qquad \Sigma_k^2:=\sum_{i=0}^{k-1}a_{k,i}^2S_i^2.
$$

Step 2 of Proposition 3.3 (with $\ell,\omega$ replaced by $\ell_w,\omega_w$, and $\sigma_x=0$) gives $\mathbb ES_i^2\ge\ell_w^2\tau_*^2/(4bi)$ for $i\ge k_1$. Lemma 2.2 on $W_k\subseteq[k_1,\infty)$ gives $\mathbb E\Sigma_k^2\ge\frac{s^2}{4}\cdot\frac{\ell_w^2\tau_*^2}{4b}\cdot\frac{\#W_k}{k}\ge\frac{s^2\ell_w^2\tau_*^2\eta}{32b}=D_1$; this is (i) for the increments. The bound on $\varepsilon^w$ is Step 3 of Proposition 3.3.

*Step 3 (fourth moment).* From $S_i^2\le\frac{\ell_w^2}{b}(\frac{\gamma_i^2}{\omega_w^2}+(\Delta\bar y_i)^2)$ (with $\gamma_0:=1$, $\Delta\bar y_0:=0$) and $\mathbb E(\Delta\bar y_i)^4=3\tau_i^4$, Minkowski's inequality in $L^2$ gives $\lVert S_i^2\rVert_{L^2}\le\frac{\ell_w^2}{b}(\frac{\gamma_i^2}{\omega_w^2}+\sqrt3\tau_i^2)$. Then, by Lemma 2.3, (3.3), $\sum_{i\ge1}(I/K)^{2q}/(i+\alpha)\le\frac{3}{4q}$ and the sums of Step 1,

$$
\lVert\Sigma_k^2\rVert_{L^2}\le\sum_ia_{k,i}^2\lVert S_i^2\rVert_{L^2}\le\frac{\ell_w^2s^2C_\tau}{b}\Big[\frac{1}{\omega_w^2K}+\frac{3\sqrt3\,C_a^2s^2\sigma_0^2}{4qb}\Big]\le D_2\qquad(K\ge K_3).
$$

*Step 4 (readout innovations).* From the analogue of (3.2), $\mathbb E\lvert m^x_k\rvert^2\ge\frac{\ell_x^2}{b}(1-\gamma_k)\,\mathbb E\big[\frac{4}{\omega_x^2}\sin^2\frac{\omega_x\Delta\bar w_k}{2}\big]$. Conditioning on $\mathcal G$ and using $1-e^{-u}\ge u-u^2/2$,

$$
\mathbb E\Big[\frac{4}{\omega_x^2}\sin^2\frac{\omega_x\Delta\bar w_k}{2}\Big]=\mathbb E\Big[\frac{2}{\omega_x^2}\big(1-e^{-\omega_x^2\Sigma_k^2/2}\big)\Big]\ge\mathbb E\Sigma_k^2-\frac{\omega_x^2}{4}\mathbb E\Sigma_k^4\ge D_1-\frac{\omega_x^2D_2^2}{4}\ge\frac{D_1}{2},
$$

because $\omega_x\le\bar\omega_x$. With $1-\gamma_k\ge1/2$ this gives the first claim in (ii). Lemma 1.2(b) applied to the $x$-coordinate gives $\mathbb E\lvert x^{k+1}-x^k\rvert^2\ge\zeta_k^2\mathbb E\lvert m^x_k\rvert^2$ and $\mathbb E\lvert\lambda x^{k+1}\rvert^2\ge\lambda^2\zeta_k^2\mathbb E\lvert m^x_k\rvert^2$, with $\zeta_k\ge3s/4$ for $k\ge\alpha$. This proves (ii).

*Step 5.* (iii): $\mathbb E\lvert\varepsilon^x_k\rvert^2\ge\sum_{(1-\eta)k\le i\le k}\pi_{i,k}^2\mathbb E\lvert m^x_i\rvert^2\ge\frac{9}{16}\cdot\frac{\ell_x^2D_1}{4b}\cdot\eta k$. (iv): with $\bar M:=(5\ell_x^2/\omega_x^2+\sigma_x^2)/b$, $\mathbb E\lvert m^x_i\rvert^2\le\bar M$ for all $i$, so $\lVert\varepsilon^x_{k-1}\rVert^2\le k\bar M$ and $f_k\le\gamma_k\sqrt{k\bar M}+\sqrt{\bar M}\le(c+1)\sqrt{\bar M}$. Lemma 2.4 with $\nu=0$ gives $\sup_k\lVert\lambda x^k+\varepsilon^x_k\rVert\le C$, so $\lVert\lambda x^k\rVert\ge\lVert\varepsilon^x_k\rVert-C\ge\lVert\varepsilon^x_k\rVert/\sqrt2$ for large $k$ by (iii). $\square$

---

## 5. Contrast: $L_\Delta=0$

$L_\Delta=0$ means $\delta_\xi(z)=\delta_\xi(z')$ a.s. for each pair $z,z'$; we take the version $\delta_\xi(z)\equiv\delta_\xi$ (additive noise). Then the STORM difference is exact and $\varepsilon_k$ is decoupled from the trajectory.

**Proposition 5.1 (STORM error, additive noise).** Let $\delta_\xi(z)\equiv\delta_\xi$ with $\mathbb E\delta_\xi=0$ and $\mathbb E\lVert\delta_\xi\rVert^2=\sigma^2$. Then $m_0=\delta_0$, $m_k=\gamma_k\delta_k$ ($k\ge1$), and

$$
\varepsilon_k=\pi_{0,k}\delta_0+\sum_{i=1}^k\gamma_i\pi_{i,k}\delta_i,\qquad \mathbb E\lVert\varepsilon_k\rVert^2=\frac{\sigma^2}{b}\Big[\pi_{0,k}^2+\sum_{i=1}^k\gamma_i^2\pi_{i,k}^2\Big]\le\frac{\sigma^2}{b}.
$$

For $c\in(1/2,1+\alpha]$, $(k+\alpha)\,\mathbb E\lVert\varepsilon_k\rVert^2\to\frac{c^2}{2c-1}\frac{\sigma^2}{b}$. For $c=1$, exactly $\mathbb E\lVert\varepsilon_k\rVert^2=\frac{\sigma^2}{b}\frac{k+\alpha^2}{(k+\alpha)^2}$.

*Proof.* The weights $\pi_{0,k}$ and $\gamma_i\pi_{i,k}$ are nonnegative and sum to $1$, since $\gamma_i\pi_{i,k}=\pi_{i,k}-\pi_{i-1,k}$; this gives the bound $\sigma^2/b$. For the limit, Lemma 2.1(a),(d) give, for $i+\alpha\ge2c$,

$$
\Big(\frac{i+\alpha}{k+\alpha}\Big)^ce^{-c^2/(i+\alpha)}\le\pi_{i,k}\le\Big(\frac{i+\alpha+1}{k+\alpha+1}\Big)^c.
$$

Hence $(k+\alpha)\sum_{i}\gamma_i^2\pi_{i,k}^2$ lies between two Riemann sums of $c^2(k+\alpha)^{1-2c}\sum_{i\le k}(i+\alpha)^{2c-2}(1+o_i(1))$, which converge to $c^2/(2c-1)$ because $2c-2>-1$. The finitely many indices with $i+\alpha<2c$, and the term $\pi_{0,k}^2$, contribute $O(k^{1-2c})=o(1)$. For $c=1$, $\pi_{i,k}=\frac{i+\alpha}{k+\alpha}$, so $\gamma_i\pi_{i,k}=\frac{1}{k+\alpha}$ and $\pi_{0,k}=\frac{\alpha}{k+\alpha}$. $\square$

For $c=1$, $\varepsilon_k=\frac{1}{k+\alpha}\big(\alpha\delta_0+\sum_{i=1}^k\delta_i\big)$ is a weighted sample mean of the $n_k=b(k+1)$ samples.

**Proposition 5.2 (residual for $L_\Delta=0$ on the same family).** Consider $\mathcal I_2$ with $\ell=0$, $\sigma_x>0$, $h=s\lambda\le1/8$, and (S).
(a) For zero initial data, $\lVert\lambda x^k+\varepsilon^x_k\rVert_{L^2}\le C(k+\alpha)^{-3/5}$, hence

$$
\lim_{k\to\infty}(k+\alpha)\,\mathbb E\lVert V(z^k)\rVert^2=\frac{c^2}{2c-1}\frac{\sigma_x^2}{b}.
$$

(b) For arbitrary deterministic $z^0,z^1,\bar z^0$: $\mathbb E\lVert V(z^k)\rVert^2=\lVert V(z^k_{\rm det})\rVert^2+\mathbb E\lVert V(z^k_{0})\rVert^2$. Here $z^k_{\rm det}$ is Algorithm 2 of [BCN] from the same data, with $\lVert V(z^k_{\rm det})\rVert=o(1/k)$ by [BCN, Thm 17] (valid since $s<1/(2\lambda)$), and $z^k_0$ is the trajectory of (a).

*Proof.* (a) $f_k=\lVert\varepsilon^x_k-\varepsilon^x_{k-1}\rVert=\gamma_k(\lVert\varepsilon^x_{k-1}\rVert^2+\sigma_x^2/b)^{1/2}\le\frac{\sqrt2c\sigma_x}{\sqrt b(k+\alpha)}$ by Proposition 5.1. Lemma 2.4 with $\nu=1$ gives the bound with exponent $3/5$. Then $\lVert\lambda x^k\rVert=\lVert\varepsilon^x_k\rVert+O(k^{-3/5})$ and $\lVert\varepsilon^x_k\rVert\asymp k^{-1/2}$, so $\mathbb E\lvert\lambda x^k\rvert^2=\mathbb E\lvert\varepsilon^x_k\rvert^2+O(k^{-11/10})$. The $y$-coordinate does not enter $V$. (b) With $L_\Delta=0$ the recursion of §1 is linear in $(z^0,z^1,\bar z^0,\delta_0,\delta_1,\dots)$, because $\varepsilon_k$ does not depend on the trajectory. Superposition gives $z^k=z^k_{\rm det}+z^k_0$. The cross term vanishes because $z^k_0$ is a linear combination of centered noises. $\square$

**Remark 5.3 (what this says about the endpoint).** On this instance, fixed-batch STORM–Fast OGDA with constant step attains

$$
\mathbb E\lVert V(z^k)\rVert^2=o(k^{-2})+\frac{c^2}{2c-1}\cdot\frac{\sigma_x^2}{bk}\,(1+o(1)),
$$

that is, the accelerated deterministic term plus $\frac{c^2}{2c-1}\sigma_x^2/n_k$. The factor $\frac{c^2}{2c-1}\ge1$ equals $1$ iff $c=1$. For the choice $c=\alpha/2$ of BRIEF §5 it equals $\frac{\alpha^2}{4(\alpha-1)}$. This is consistent with the scaling note's "出路一" (additive subclass) and with [LK, Thm 5.1], whose hard instance has $L_\Delta=L=3$ ([LK], local line 447). The statement is instance-wise: the $o(k^{-2})$ term of [BCN, Thm 17] is not uniform. **GAP:** for nonlinear $V$ with additive noise, the same conclusion needs an inexact-Fast-OGDA lemma for error sequences with $\lVert\varepsilon_k\rVert\asymp k^{-1/2}$, outside the summability regime $\sum k\lVert\varepsilon_k\rVert<\infty$ of BRIEF §5. Lemma 2.4 is the linear, scalar case of such a lemma.

**Proposition 5.4 (degenerate coordinates do not converge under fixed batch).** On $\mathcal I_2$ (any $\ell\ge0$, $\sigma_0>0$), with (S) and zero data, for $k\ge k_0/(1-\eta)$

$$
\mathbb E\lvert\bar y^k\rvert^2\ge\frac{s^2c^2\sigma_0^2\eta^3}{109\,b}\,k,\qquad \lVert y^k-\bar y^k\rVert_{L^2}\le\frac{5s\sigma_0}{2\sqrt b}.
$$

$y^k$ is centered Gaussian with variance $\to\infty$, so $(y^k)$ is not tight and does not converge in distribution, a fortiori not almost surely.

*Proof.* The response of $\bar y^k=\sum_{l=1}^k\Delta\bar y_l$ to $m^y_i$ is $P_{k,i}:=\sum_{l=i+1}^ka_{l,i}$. For $i\in W_k$ and $i+2\le l\le k$ we have $l\ge k_0$ and $i\in W_l$, so $a_{l,i}\le-s/2$ (Lemma 2.2). Also $a_{i+1,i}=\theta_{i+1}\beta_i-\zeta_i-\zeta_{i+1}<0$. Hence $P_{k,i}\le-\frac s2(k-i-1)$, and the values $k-i-1$, $i\in W_k$, are $1,\dots,\#W_k$ with $\#W_k\ge\eta k/2$. So $\mathbb E\lvert\bar y^k\rvert^2\ge\frac{s^2c^2\sigma_0^2}{4b(k+\alpha)^2}\sum_{j=1}^{\eta k/2}j^2\ge\frac{s^2c^2\sigma_0^2}{4b}\cdot\frac{\eta^3k^3/24}{(17k/16)^2}$. For the second claim, $\bar y^k-y^k=\theta_kr^y_{k-1}-\zeta_k\varepsilon^y_{k-1}$, $\lVert\varepsilon^y_j\rVert\le\sigma_0/\sqrt b$ (Proposition 5.1), $\sum_{j\ge1}\Theta_{j,k}\beta_j\le s/2$ (Lemma 2.1(c)), and the $j=0$ weight is at most $s$. $\square$

This is the Fast OGDA analogue of [LK, Prop. F.1] (VRAF need not converge pointwise; local line ~2750). With $q=0$, almost-sure iterate convergence fails already for $L_\Delta=0$, while the residual vanishes (Proposition 5.2).

---

## 6. Step sizes $s_k\asymp k^{-\theta/2}$ and VRAF (heuristic)

The algorithm of BRIEF §4 uses a constant $s$. A variable-step Fast OGDA changes Lemma 1.1, so this section is scaling only.

1. *Relay instance.* If the window coefficient of Lemma 2.2 scales like $s_k$, Step 1 gives $\tau_k^2\asymp s_k^2\sigma_0^2/(bk)$, the innovations in $x$ are $\asymp\ell^2s_k^2\sigma_0^2/(b^2k)$, and the STORM sum gives $\mathbb E\lvert\varepsilon^x_k\rvert^2\asymp\ell^2s_k^2\sigma_0^2/b^2\to0$ for every $s_k\to0$. The instance $\mathcal I_2$ separates constant from vanishing steps and fixes no exponent.
2. *Self-reinforcing degenerate coordinate.* Take $\delta^y_\xi=\ell\xi_1y+\sigma_0\xi_2$ along a degenerate $e_y$ (variance-growth class). The sign argument of Remark 3.6 gives the window renewal inequality $M_k\gtrsim\frac{\ell^2s_k^2}{4b}\sum_{i\in W_k}M_i+\frac{\gamma_k^2\sigma_0^2}{b}$ for $M_k:=\mathbb E\lvert m^y_k\rvert^2$. The decay $M_k\asymp\gamma_k^2$, which is what yields $\mathbb E\lvert\varepsilon_k\rvert^2\asymp\sigma^2/(bk)$, is self-consistent only if $\frac{\ell^2s_k^2}{4b}\cdot\frac{\eta}{k}\lesssim\frac{1}{k^2}$, i.e. $L_\Delta^2s_k^2\lesssim\frac{4b}{\eta c}\gamma_k$. For $s_k\asymp k^{-\theta/2}$ this needs $\theta\ge1$. For $\theta<1$ the kernel mass $\frac{\ell^2s_k^2\eta k}{4b}\to\infty$ and the second moments grow without bound. This recovers the condition $L_\Delta^2s_k^2\lesssim\gamma_k$ of the scaling note §3 from a mechanism that survives Remark 1.3.
3. *Trade-off.* In the family $(\gamma_k,s_k)\asymp(k^{-\theta},k^{-\theta/2}/L_\Delta)$ of the scaling note §3: stochastic term $\asymp\sigma^2\gamma_N\asymp\sigma^2N^{-\theta}$, deterministic term $\asymp(\sum_{j\le N}s_j)^{-2}\asymp N^{\theta-2}$. The two exponents sum to $2$, so "accelerated $+\,\sigma^2/N$" (exponents $2$ and $1$) is not in the family. For $L_\Delta=0$ the constraint of item 2 is void, and Proposition 5.2 reaches exponents $2$ and $1$ with a constant step on its instance.
4. *VRAF $=\theta=1$ (verified constants).* [LK, Rem. 4.2] gives $\frac{7}{12\bar L}\sqrt{\frac{5}{2k+5}}\le\alpha_k\le\frac{7}{12\bar L}\sqrt{\frac{3}{k+3}}$, and [LK, Thm 4.1] gives $\gamma_{k+1}=\frac{4k+13}{4(k+3)(k+4)}\ge\frac{1}{k+4}$. With $L_\Delta\le\bar L$,

$$
L_\Delta^2\alpha_k^2\le\frac{49}{48}\cdot\frac{1}{k+3}\le\frac{49}{48}\cdot\frac{k+4}{k+3}\,\gamma_{k+1}\le\frac{49}{36}\,\gamma_{k+1}.
$$

So VRAF sits on the critical line $L_\Delta^2\alpha_k^2\asymp\gamma_{k+1}$ with constant at most $49/36$. Its rate $O((\bar L^2D^2+\sigma^2)/N)$ is the point $\theta=1$, and its deterministic term is order-tight ([LK, App. B.4], local line 1564).

---

## 7. Relation to Lee–Kim §4 and to the scaling note

[LK, §4] (local file `temp/leekim/leekim.txt`, lines ~340–346): "deterministic acceleration of anchored methods relies on an extragradient or optimistic correction that permits a nonvanishing stepsize. In existing stochastic extensions, the resulting stochastic error terms accumulate, and prescribed variance decay is used to control this accumulation while preserving the accelerated deterministic rate … To avoid this additional source of error, VRAF instead uses an anchoring-only forward-backward update with a diminishing stepsize …, at the cost of an $O(1/N)$ deterministic term."

1. Propositions 3.3 and 4.1 make "this additional source of error" precise for the optimistic correction of Fast OGDA with a STORM estimator. Without prescribed variance decay ($q=0$) and with a nonvanishing step, the error is not controlled on an instance of the class, even though STORM is used. In BRIEF's route the "prescribed variance decay" is the batch growth $b_k\asymp k^q$. In VRAF it is replaced by the step decay $\alpha_k\asymp k^{-1/2}$ (§6, item 4).
2. In the VRAF proof the re-injection term is explicit: [LK, App. B, eq. (10)] (local lines 1146–1150), $\mathbb E_k\lVert\omega_{k+1}\rVert^2\le\frac{29}{20}q^2T_k^2L_\Delta^2\lVert z_{k+1}-z_k\rVert^2+\frac{29}{9}(T_{k+1}-qT_k)^2\sigma^2$, rewritten there as $\frac{29}{20}q^2\alpha_k^2L_\Delta^2\lVert s\rVert^2+\dots$. The factor $\alpha_k^2\asymp\gamma_{k+1}$ is what makes this term absorbable. Proposition 3.3 shows that with $\alpha_k\equiv s$ the same term drives the error to a positive level.
3. Corrections to the scaling note (2026-10-28):
   - §1–§2: "$\mathbb E\lVert d_k\rVert^2\gtrsim s^2\mathbb E\lVert\varepsilon_k\rVert^2$" holds for the innovation only: $\mathbb E\lVert d_k\rVert^2\ge\zeta_k^2\mathbb E\lVert m_k\rVert^2$ (Lemma 1.2(b)). The accumulated error is converted into increments in degenerate directions (Lemma 2.2) and compensated in strongly monotone ones (Lemma 2.4).
   - §2: the cap "$\le4\sigma^2$" is false; Proposition 4.1(iii) gives linear growth under bounded variance.
   - §4, 出路一 ($L_\Delta=0$): confirmed on the instance of Proposition 5.2, including the constant $1$ at $c=1$. The general additive-noise case is open (**GAP**, Remark 5.3).
4. BRIEF §3 cites [BCN] Theorem 16 for the o-rates and Theorem 17 for weak convergence. In the local file, Theorem 16 (line 2048) is weak convergence and Theorem 17 (line 2118) gives the o-rates; Theorem 15 (line 1815) gives the O-rates. This note uses the local numbering.

---

## 8. Sources (local files; all numbers checked there)

- [BCN] R. I. Boţ, E. R. Csetnek, D.-K. Nguyen, *Fast Optimistic Gradient Descent Ascent (OGDA) method in continuous and discrete time*, Found. Comput. Math. 25 (2025) 163–222. Local: `research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt`. Algorithm 2 (p. 190), Theorem 15 (line 1815), Theorem 16 (line 2048), Theorem 17 (line 2118).
- [LK] Lee–Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv 2609.35631. Local: `temp/leekim/leekim.txt`. Assumptions 2.1–2.4 (lines 163–205), §4 VRAF and Theorem 4.1, Remark 4.2 (lines 336–420), App. B eq. (10) (line 1146), App. B.4 (line 1564), Theorem 5.1 and its hard instance (lines 433–447), Prop. F.1 (line ~2745).
- [KA] J.-H. Kim, A. Alacaoglu, *Improving the Last-Iterate Guarantees of Anytime Algorithms for Stochastic Monotone Variational Inequalities*, arXiv 2609.15257v2. Local: `research/Meeting-Materias/roadmap_20261014/sources/kim_alacaoglu.txt`. Assumption 1.2 (line 206): $\mathbb E_t\lVert\widetilde G(z_t,\xi_t)-G(z_t)\rVert^2\le B^2\lVert z_t-z_0\rVert^2+\sigma^2$.
- Elementary facts used: $\prod(1-u_l)\ge1-\sum u_l$ for $u_l\in[0,1]$; $\ln(1-u)\ge-u-u^2$ on $[0,1/2]$; $1-e^{-u}\ge u/(1+u)$ and $1-e^{-u}\ge u-u^2/2$ for $u\ge0$; $\mathbb E\cos(\omega G)=e^{-\omega^2\tau^2/2}$ and $\mathbb EG^4=3\tau^4$ for $G\sim\mathcal N(0,\tau^2)$; tightness of a sequence that converges in distribution.
