# Stochastic Fast OGDA with recursive variance reduction: minimal batch growth for almost sure $o(1/k)$ rates

Note for the meeting, 29 October 2026.

## 1. Deterministic scheme

Let $V:\mathcal H\to\mathcal H$ be monotone and $L$-Lipschitz with $Z:=\operatorname{zer}V\neq\emptyset$. The explicit Fast OGDA method [BCN, Section 4, Algorithm 2] reads, for $\alpha>2$, $0<s<\frac{1}{2L}$ and $k\ge1$,

$$
\bar z^{k}=z^{k}+\Big(1-\frac{\alpha}{k+\alpha}\Big)(z^{k}-z^{k-1})-\frac{\alpha s}{2(k+\alpha)}V(\bar z^{k-1}),
$$

$$
z^{k+1}=\bar z^{k}-\frac{s}{2}\Big(1+\frac{k}{k+\alpha}\Big)\big(V(\bar z^{k})-V(\bar z^{k-1})\big).
$$

By [BCN, Theorems 15–17], $\sum_k k\lVert V(\bar z^k)\rVert^2<\infty$, $\sum_k k^2\lVert V(\bar z^k)-V(\bar z^{k-1})\rVert^2<\infty$, $\lVert V(z^k)\rVert=o(1/k)$, $\lVert z^k-z^{k-1}\rVert=o(1/k)$, $\langle z^k-z^*,V(z^k)\rangle=o(1/k)$, and $(z^k)$ converges weakly to an element of $Z$.

## 2. Stochastic scheme

The operator is accessed through $V(z,\xi)$ with $\mathbb E_\xi V(z,\xi)=V(z)$, $\mathbb E_\xi\lVert V(z,\xi)-V(z)\rVert^2\le\sigma^2$, and the noise is Lipschitz in mean square, $\mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2$, where $\delta_\xi:=V(\cdot,\xi)-V$. At iteration $k$ a minibatch $\mathcal B_k$ of size $b_k\asymp k^{q}$ is drawn, and $V(\bar z^k)$ is replaced by the recursive estimator

$$
v_k=\widehat V_{\mathcal B_k}(\bar z^k)+(1-\gamma_k)\big(v_{k-1}-\widehat V_{\mathcal B_k}(\bar z^{k-1})\big),\qquad \gamma_k=\frac{c}{k+\alpha},
$$

which evaluates the same minibatch at the two points $\bar z^k$ and $\bar z^{k-1}$. The choice $\gamma_k\equiv1$ gives the plain minibatch method.

## 3. Thresholds in the minibatch exponent $q$

- **Known.** Accelerated stochastic methods with almost sure $o(1/k)$ residual rates and almost sure convergence of the iterates require $\sum_k k^2\sigma_k^2<\infty$, i.e. $b_k\asymp k^{3+\nu}$: [TN, Theorem 3.2 and Corollary 3.4], [T, Theorem 14 and Remark 15], [AFK, Theorem 3.1].
- **Upper bound (derived, under internal and external review).** For $c>1$ and every $q>1$: $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$, $k\lVert V(z^k)\rVert\to0$ almost surely, and $(z^k)$ converges weakly almost surely to a $Z$-valued random variable in a separable Hilbert space. The proof adds the term $(k+\alpha)^{2+\nu}\lVert v_k-V(\bar z^k)\rVert^2$ to the discrete energy of [BCN] and applies the Robbins–Siegmund theorem. The constant-weight estimators of [TN, T] do not allow the decay $\gamma_k\asymp 1/k$.
- **Lower bound.** For every algorithm that draws $b_k$ fresh samples at iteration $k$, re-evaluations of stored samples included, $\sup\mathbb E\lVert V(z^k)\rVert^2\gtrsim\sigma^2/n_k$ with $n_k=\sum_{j\le k}b_j$. If $\liminf_k n_k/k^2<\infty$, then $k\lVert V(z^k)\rVert\to0$ holds with probability zero. Hence $n_k\gg k^2$, i.e. $q>1$, is necessary for the almost sure $o(1/k)$ rate.
- **Fixed minibatch.** For $q=0$ and $L_\Delta>0$ there is an instance with bounded variance on which the residual does not vanish: the constant step size re-injects the estimator error in a direction where $V$ is degenerate. This explains the diminishing step size in the fixed-query method of Lee and Kim [LK].
- **Composite case.** The same threshold $q>1$ is derived for $0\in F(z)+A(z)$ with Fast RFB [BNZ] as template; this part is still under review.

## 4. Questions

1. Has your group studied the explicit Fast OGDA energy with inexact operator evaluations, $V(\bar z^k)$ replaced by $V(\bar z^k)+e_k$? Is there a perturbation result we should cite or follow?
2. Should the paper treat the monotone equation $V(z)=0$ first, as in [BCN], and then $0\in F(z)+A(z)$, or work with the inclusion from the start?
3. For almost sure weak convergence of the iterates in a separable Hilbert space, which formulation do you prefer: a pathwise Opial argument on a full-measure event, or the stochastic quasi-Fejér framework of Combettes and Pesquet?

## References

- [AFK] H. Attouch, J. Fadili, V. Kungurtsev, stochastic Ravine/Nesterov methods, J. Optim. Theory Appl., 2026.
- [BCN] R. I. Boţ, E. R. Csetnek, D.-K. Nguyen, Fast OGDA in continuous and discrete time, Found. Comput. Math. 25 (2025) 163–222.
- [BNZ] R. I. Boţ, D.-K. Nguyen, C. Zong, Fast reflected forward–backward algorithm, J. Sci. Comput. 105 (2025), Article 73.
- [LK] S. Lee, D. Kim, arXiv:2609.35631, 2026.
- [T] Q. Tran-Dinh, VFOSA, J. Mach. Learn. Res., 2025.
- [TN] Q. Tran-Dinh, N. Nguyen-Trung, arXiv:2508.16791v2.
