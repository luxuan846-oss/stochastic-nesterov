# SFKM + BN energy + plain mini-batch: proof sketch to be checked (2026-11-09)

Goal: last-iterate expectation bound $A+B$ for stochastic Fast KM with plain mini-batch estimator (a), no variance reduction, constant step size, using the energy $\mathcal E_{\lambda,k}$ of Boţ–Nguyen (BN).

Sources:
- BN full text: `research/memory/readings/sources/fast_km.txt` (energy p.6; Lemma 3.1 (3.1)–(3.2); Lemma 3.2 (3.3)–(3.4); Prop. 3.3; Appendix B (B.1)–(B.12) and the cocoercivity step on p.26, around lines 1191–1530 of the txt).
- Our draft: `paper/main.tex`, §4 (estimator (a) eq:sfkm-estimator, error lemma lem:sfkm-error, Assumption ass:sample-ne, energy eq:bn-energy, Lemmas 4.3/4.5).

## Setting

- $T:\mathcal H\to\mathcal H$ is $\theta$-averaged, $\theta\in(0,1]$ (nonexpansive: $\theta=1$); $V:=\mathrm{Id}-T$ is $\frac1{2\theta}$-cocoercive (BN (2.1)); $x^\star\in\operatorname{Fix}T$.
- Oracle: $T_\xi$, $V_\xi=\mathrm{Id}-T_\xi$, $\delta_\xi(x)=Vx-V_\xi x$, $\mathbb E_\xi\delta_\xi(x)=0$, $\mathbb E_\xi\|\delta_\xi(x)\|^2\le\sigma^2$.
- Mini-batch: $\mathcal B_k$ i.i.d. of size $b_k$, independent of $\mathcal F_k$; $V_{\mathcal B_k}$ the batch average; $\delta_k=V-V_{\mathcal B_k}$; $(b_k)$ nondecreasing.
- Parameters (BN): $\alpha>2$, $\theta_k=\frac{k}{k+\alpha}$, $\gamma_k=\frac{2k}{2k+\alpha}$, $\eta_k=\frac{s(2k+\alpha)}{2(k+\alpha)}$, $c_k:=s(k+\frac\alpha2)=(k+\alpha)\eta_k$.
- $G_k:=Vx_k-\gamma_kVx_{k-1}$. BN's update (p.5, first equality after (2.6)) equals $x_{k+1}=x_k+\theta_k(x_k-x_{k-1})-\eta_kG_k$, equivalently $2(k+\alpha)(x_{k+1}-x_k)=2k(x_k-x_{k-1})-2c_kG_k$ (BN (2.6)).
- SFKM: same update with $\widehat G_k=V_{\mathcal B_k}x_k-\gamma_kV_{\mathcal B_k}x_{k-1}$ (estimator (a), same batch at both points). Error $e_k:=\widehat G_k-G_k=-\delta_k(x_k)+\gamma_k\delta_k(x_{k-1})$.
- Error lemma (a) (main.tex lem:sfkm-error): $\mathbb E_ke_k=0$ and
  $\mathbb E_k\|e_k\|^2\le\frac{2}{b_k}\mathbb E_\xi\|\delta_\xi(x_k)-\delta_\xi(x_{k-1})\|^2+\frac{2(1-\gamma_k)^2\sigma^2}{b_k}$.
- Assumption 4.1: $\mathbb E_\xi\|\delta_\xi(x)-\delta_\xi(y)\|^2\le\ell\langle Vx-Vy,x-y\rangle$ for all $x,y$.
- Energy (BN p.6), $0\le\lambda\le\alpha-1$:
  $\mathcal E_{\lambda,k}=\frac12\|2\lambda(x_k-x^\star)+2k(x_k-x_{k-1})+c_1skVx_{k-1}\|^2+2\lambda(\alpha-1-\lambda)\|x_k-x^\star\|^2+c_2\lambda sk\langle Vx_{k-1},x_k-x^\star\rangle+c_3s^2k^2\|Vx_{k-1}\|^2$,
  with $c_1=\frac{3\alpha-2}{2(\alpha-1)}$, $c_2=\frac{\alpha-2}{\alpha-1}$, $c_3=\frac{(\alpha-2)(3\alpha-2)}{8(\alpha-1)^2}$.

Notation: $\Delta x:=x_k-x_{k-1}$, $\Delta V:=Vx_k-Vx_{k-1}$.

## Step 1 (separating the noise)

Let $\bar x_{k+1}:=x_k+\theta_k(x_k-x_{k-1})-\eta_kG_k$ ($\mathcal F_k$-measurable). Then $x_{k+1}=\bar x_{k+1}-\eta_ke_k$.
In $\mathcal E_{\lambda,k+1}$, term 1 and term 2 are quadratic in $x_{k+1}$, term 3 is linear, term 4 does not contain $x_{k+1}$; all other arguments ($x_k$, $Vx_k$) are $\mathcal F_k$-measurable. The vector in term 1 is $\bar u_{k+1}-2(\lambda+k+1)\eta_ke_k$.
Claim: with $\bar{\mathcal E}_{\lambda,k+1}$ the energy with $x_{k+1}$ replaced by $\bar x_{k+1}$,
$$\mathbb E_k\mathcal E_{\lambda,k+1}=\bar{\mathcal E}_{\lambda,k+1}+N_k\,\mathbb E_k\|e_k\|^2,\qquad N_k=\bigl(2(\lambda+k+1)^2+2\lambda(\alpha-1-\lambda)\bigr)\eta_k^2 .$$

## Step 2 (deterministic part = BN)

Claim: the derivation of (B.1) uses the update (2.6) only for the step $k\to k+1$ (in (B.4)); the cocoercivity step on p.26 uses (2.6) and (2.1) at $x_k,x_{k-1}$ only. Since (2.6) holds exactly for $\bar x_{k+1}$, (B.1) and (3.1) hold with $x_{k+1}$ replaced by $\bar x_{k+1}$ and left side $\bar{\mathcal E}_{\lambda,k+1}-\mathcal E_{\lambda,k}$.
Claim: for $\underline\lambda(\alpha)<\lambda<\bar\lambda(\alpha)$ (BN (3.3)) and $k\ge k(\lambda)$, the right-hand side of (3.1) is $\le0$ (BN Lemma 3.2 + the argument of Prop. 3.3).

## Step 3 (noise; absorbing the two-point term)

On p.26, BN writes $-2sk(k+\alpha)\langle x_{k+1}-x_k,\Delta V\rangle=-2sk^2\langle\Delta x,\Delta V\rangle+2s^2k^2\|\Delta V\|^2+\alpha s^2k\langle Vx_k,\Delta V\rangle$, multiplies by $\frac{\alpha-2}{2(\alpha-1)}$ and adds to (B.1). So $\bar{\mathcal E}_{\lambda,k+1}-\mathcal E_{\lambda,k}$ contains $-\frac{\alpha-2}{\alpha-1}sk^2\langle\Delta x,\Delta V\rangle$, which BN bounds entirely by cocoercivity.
Modification: split with $\tau\in(0,1)$. The part $(1-\tau)$ is treated as in BN, so the last term of (3.1) becomes $\frac{\alpha-2}{\alpha-1}\bigl(s-\frac{1-\tau}{\theta}\bigr)sk^2\|\Delta V\|^2\le0$ if $s\le\frac{1-\tau}\theta$. The part $\tau$ absorbs the two-point noise:
by the error lemma and Assumption 4.1, $N_k\mathbb E_k\|e_k\|^2\le\frac{2\ell N_k}{b_k}\langle\Delta V,\Delta x\rangle+N_k\frac{2(1-\gamma_k)^2\sigma^2}{b_k}$.
Using $\lambda\le\alpha-1$: $N_k\le\frac52(k+\alpha)^2\eta_k^2=\frac52c_k^2$, so absorption holds if $\frac{5\ell s^2(k+\alpha/2)^2}{b_k}\le\tau\frac{\alpha-2}{\alpha-1}sk^2$; for $k\ge\alpha$ a sufficient condition is $s\le\frac{4\tau(\alpha-2)b_1}{45\ell(\alpha-1)}$.
$\sigma^2$-part: $\eta_k(1-\gamma_k)=\frac{s\alpha}{2(k+\alpha)}$, hence
$N_k\frac{2(1-\gamma_k)^2\sigma^2}{b_k}=\frac{(\lambda+k+1)^2+\lambda(\alpha-1-\lambda)}{(k+\alpha)^2}\frac{s^2\alpha^2\sigma^2}{b_k}\le\frac54\frac{s^2\alpha^2\sigma^2}{b_k}$.
Claimed result: for $k\ge k_1:=\max\{k(\lambda),\lceil\alpha\rceil\}$,
$$\mathbb E_k\mathcal E_{\lambda,k+1}\le\mathcal E_{\lambda,k}+\frac54\frac{s^2\alpha^2\sigma^2}{b_k}.$$

## Step 4 (readout)

Drop term 1. Terms 2–4 form a quadratic form in $(a,w)=(x_k-x^\star,skVx_{k-1})$ with matrix $\begin{pmatrix}2\lambda(\alpha-1-\lambda)&\frac{c_2\lambda}2\\\frac{c_2\lambda}2&c_3\end{pmatrix}$, positive definite iff $0<\lambda<\frac{3\alpha-2}4$ (BN Lemma 3.1(ii) bound; $\bar\lambda(\alpha)\le\frac{3\alpha-2}4$). Schur complement:
$$\mathcal E_{\lambda,k}\ge c_\lambda s^2k^2\|Vx_{k-1}\|^2,\qquad c_\lambda=\frac{\alpha-2}{8(\alpha-1)^2}\Bigl(3\alpha-2-\frac{(\alpha-2)\lambda}{\alpha-1-\lambda}\Bigr)>0 .$$
Claimed final bound, $K\ge k_1$:
$$\mathbb E\|x_K-Tx_K\|^2\le\frac{\mathbb E\mathcal E_{\lambda,k_1}}{c_\lambda s^2(K+1)^2}+\frac{5\alpha^2\sigma^2}{4c_\lambda(K+1)^2}\sum_{k=k_1}^K\frac1{b_k}.$$
Readings: constant $b$ gives $O(1/(s^2K^2))+O(\sigma^2/(bK))$; $b_k\sim k^q$, $q>1$ gives $O(1/K^2)$.

## Items to check (analytic only, no numerical experiments)

C1. Step 1: the identity, the value of $N_k$, and that every linear term in $e_k$ is paired with an $\mathcal F_k$-measurable vector.
C2. Step 2: that (B.1), (3.1) and the cocoercivity step use the update only for $k\to k+1$, so replacing $x_{k+1}$ by $\bar x_{k+1}$ is legitimate. Point to any place where BN uses the update at index $k-1$ or any relation not valid for $\bar x_{k+1}$.
C3. Step 2: exactly which terms of the right-hand side of (3.1) are made nonpositive by Lemma 3.2 ($R_k$ carries the factor $\sqrt{(5\alpha-2)/(2(3\alpha-2))}$) and which by Prop. 3.3; whether the full right-hand side is $\le0$ for $k\ge k(\lambda)$; whether the proof of Lemma 3.2 uses (2.6) (valid for $\bar x_{k+1}$) or anything else.
C4. Step 3: the coefficient $-\frac{\alpha-2}{\alpha-1}sk^2\langle\Delta x,\Delta V\rangle$, the effect of the $\tau$-split on (3.1)–(3.4) and on the admissible $\lambda$-interval, the bound $N_k\le\frac52c_k^2$, the absorption condition, and the $\frac54$ bound.
C5. Step 3: whether the absorbed term and the dissipation refer to the same points ($x_k,x_{k-1}$ actual iterates, not $\bar x$).
C6. Step 4: the quadratic form, its positive-definiteness condition, the Schur complement $c_\lambda$, and the final bound (indices $K$ vs $K+1$).
C7. Any missing condition (e.g. $s$ vs $1/\theta$, $x_0,x_1$, integrability of $\mathcal E_{\lambda,k_1}$), and whether the final bound is consistent with the statistical lower bound $\sigma^2/(bK)$ for constant $b$.
For each item: verdict (correct / fixable with the fix / wrong with the reason), with BN equation or page numbers.
