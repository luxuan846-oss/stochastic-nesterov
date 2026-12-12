# Applications 英文 LaTeX 草稿

第一版使用第 2 层的光滑 saddle-point 小节，以及 [12 月 2 日交接](applications-primal-dual-template.md) 第 3 层的线性等式约束光滑特例。第 0 层用于说明算法形式。第 1、2、4 层中依赖 Stochastic Fast RFB 的段落使用待并入的标签 `thm:sfrfb` 与 `alg:sfrfb`。

各小节使用乘积范数。有 saddle point 的情形以一个固定的 saddle point 衡量 gap。新增记号 `H` 表示有限和或复合目标，`G` 表示相对于固定 saddle point 的 gap，`r_k` 表示从 resolvent 输出恢复的 residual vector，`p_k`、`d_k` 表示约束问题 residual vector 的两个分量。下标变量用于 Stochastic Fast RFB，上标变量用于 Stochastic Fast OGDA。

## 第 0 层　Smooth stochastic convex minimization

```latex
\subsection{Smooth stochastic convex minimization}\label{sec:app-smooth-min}

We first illustrate the form of Algorithm~\ref{alg:sfogda} for a stochastic
convex minimization problem with a smooth objective. Let $\Hil_1$ be a real
separable Hilbert space and consider
\begin{equation*}
 \min_{x\in\Hil_1} h(x),\qquad h(x):=\EE_\xi[h(x,\xi)].
\end{equation*}
We assume that $h:\Hil_1\to\RR$ is convex and differentiable, that its gradient
is $L_h$-Lipschitz continuous, and that the set of minimizers is nonempty.
The jointly measurable stochastic gradient $\nabla h(x,\xi)$ satisfies
conditions~(ii) and~(iii) of Definition~\ref{def:problem-class-main} with
$F(x,\xi)=\nabla h(x,\xi)$ and $F(x)=\nabla h(x)$. In particular,
$\EE_\xi[\nabla h(x,\xi)]=\nabla h(x)$.

The optimality condition is $\nabla h(x^\star)=0$. With $\Hil=\Hil_1$,
$F=\nabla h$ and $A=0$, the problem is an instance of
$\mathcal P(L,L_\Delta,\sigma,D)$ for $L\geq L_h$ and
$D\geq\norm{x^0-x^\star}$. Denote by $\widehat{\nabla h}_k$ the average of
the stochastic gradients over batch $\mathcal B_k$. Algorithm~\ref{alg:sfogda}
starts from deterministic $x^0,x^1,\bar x^0$ and
$v_0=\widehat{\nabla h}_0(\bar x^0)$, and reads, for every $k\geq1$,
\begin{equation*}
\begin{aligned}
 \bar x^k&=x^k+\frac{k}{t_k}(x^k-x^{k-1})-\frac{\alpha s}{2t_k}v_{k-1},\\
 v_k&=\widehat{\nabla h}_k(\bar x^k)
       +(1-\gamma_k)\bigl(v_{k-1}-\widehat{\nabla h}_k(\bar x^{k-1})\bigr),\\
 x^{k+1}&=\bar x^k-s\theta_k(v_k-v_{k-1}).
\end{aligned}
\end{equation*}
The two gradient averages in the second line use the same batch.

\begin{corollary}\label{cor:app-smooth-min}
Under the parameter conditions of Theorem~\ref{thm:main}, the iterates satisfy
\begin{equation*}
 \EE\norm{\nabla h(x^k)}^2=O(1/k^2),\qquad
 \EE[h(x^k)-h(x^\star)]=O(1/k).
\end{equation*}
Almost surely, $\norm{\nabla h(x^k)}=o(1/k)$,
$h(x^k)-h(x^\star)=o(1/k)$, and $(x^k)_{k\geq0}$ converges
weakly to a minimizer of $h$.
\end{corollary}

\begin{proof}
Theorem~\ref{thm:main} applies with $V=\nabla h$.
Convexity gives
$0\leq h(x^k)-h(x^\star)\leq\ip{x^k-x^\star}{\nabla h(x^k)}$.
The almost sure value rate follows from Theorem~\ref{thm:main}(c).
By \eqref{eq:state-basic}, $F_\lambda^k\leq W_k$, and \eqref{eq:Wbar},
the distances $\norm{x^k-x^\star}$ are bounded in $L^2$.
The expected value rate follows by Cauchy--Schwarz and
Theorem~\ref{thm:main}(a).
\end{proof}

For smooth convex minimization, the stochastic Ravine method with a positive
constant step size gives an almost sure $o(1/k^2)$ objective-value rate under
the conditions of \cite[Corollary~4.1]{attouch2026ravine}.
```

| 草稿段落 | 参照原文 | 本稿新增 |
|---|---|---|
| 问题与算法 | Fast RFB §3 开头、§3.1 Algorithm 2。Fast OGDA Algorithm 2 | 取 $A=0$、$F=\nabla h$，逐项写出同一 batch 的两次梯度查询 |
| 推论与证明 | Fast RFB §3.1 Theorem 3.1 的 residual 转译顺序。本文 `eq:state-basic`、`eq:Wbar` | 以凸性和 $L^2$ 界控制目标值 |
| 目标值速率比较 | Stochastic Ravine Corollary 4.1(i)，取正常数步长 | 指明两个结论各自的度量与噪声条件 |

## 第 1 层　Composite stochastic convex minimization

```latex
\subsection{Composite stochastic convex minimization}\label{sec:app-composite-min}

We apply Stochastic Fast RFB to
\begin{equation*}
 \min_{x\in\Hil_1} H(x),\qquad H(x):=f(x)+h(x),
\end{equation*}
where $f:\Hil_1\to\RR\cup\{+\infty\}$ is proper, convex and lower
semicontinuous, and $h(x)=\EE_\xi[h(x,\xi)]$ is convex and differentiable
on the real separable Hilbert space $\Hil_1$. Its gradient is
$L_h$-Lipschitz continuous and the jointly measurable oracle
$\nabla h(x,\xi)$ satisfies conditions~(ii) and~(iii) of
Definition~\ref{def:problem-class-main} for $F=\nabla h$.
We assume that the composite problem has a minimizer $x^\star$.
By the subdifferential sum rule, its optimality condition is
$0\in\partial f(x^\star)+\nabla h(x^\star)$.

In the notation of Definition~\ref{def:problem-class-main}, we take
$\Hil=\Hil_1$, $F=\nabla h$, and $A=\partial f$. Then $F$ is monotone and
$L$-Lipschitz continuous for $L\geq L_h$, and $A$ is maximally monotone
with $J_{sA}=\prox_{sf}$. The oracle is $F(x,\xi)=\nabla h(x,\xi)$,
so its noise is precisely the stochastic gradient error. With
$D\geq\norm{x_0-x^\star}$, the instance belongs to
$\mathcal P(L,L_\Delta,\sigma,D)$.

For deterministic $x_0,y_0,w_0$, set
$g_0=\widehat{\nabla h}_0(w_0)$ and $x_1=\prox_{sf}(y_0-sg_0)$.
The specialization of Algorithm~\ref{alg:sfrfb} reads, for every $k\geq1$,
\begin{equation*}
\begin{aligned}
 y_k&=x_k+\Bigl(1-\frac{\alpha}{t_k}\Bigr)(x_k-x_{k-1})
          +\Bigl(1-\frac{\rho}{t_k}\Bigr)(y_{k-1}-x_k),\\
 w_k&=x_k+y_k-y_{k-1},\\
 g_k&=\widehat{\nabla h}_k(w_k)
       +(1-\gamma_k)\bigl(g_{k-1}-\widehat{\nabla h}_k(w_{k-1})\bigr),\\
 x_{k+1}&=\prox_{sf}(y_k-sg_k).
\end{aligned}
\end{equation*}
The gradient averages use the same batch $\mathcal B_k$. When $f$ is the
indicator function of a nonempty closed convex set, the proximal step is
the projection onto that set.

\begin{corollary}\label{cor:app-composite-min}
Let $(x_k)_{k\geq0}$ be generated with the parameters of
Theorem~\ref{thm:sfrfb}. For $k\geq1$ define
$u_k=s^{-1}(y_{k-1}-x_k)-g_{k-1}\in\partial f(x_k)$.
Then
\begin{equation*}
 \EE\norm{u_k+\nabla h(x_k)}^2=O(1/k^2),\qquad
 \EE[H(x_k)-H(x^\star)]=O(1/k).
\end{equation*}
Almost surely, $\norm{u_k+\nabla h(x_k)}=o(1/k)$,
$H(x_k)-H(x^\star)=o(1/k)$, and $(x_k)_{k\geq0}$ converges weakly
to a minimizer of $H$.
\end{corollary}

\begin{proof}
Apply Theorem~\ref{thm:sfrfb} with $\zeta_k=u_k$.
Since $u_k+\nabla h(x_k)\in\partial H(x_k)$,
\begin{equation*}
 0\leq H(x_k)-H(x^\star)
 \leq\ip{x_k-x^\star}{u_k+\nabla h(x_k)}.
\end{equation*}
The almost sure estimate follows from the corresponding inner product rate.
The bounds on the expected Lyapunov energy and on $\norm{x_k-x^\star}^2$
give $\sup_k\EE\norm{x_k-x^\star}^2<+\infty$.
Combining this with the mean-square residual bound gives the expected
objective-value rate.
\end{proof}
```

| 草稿段落 | 参照原文 | 本稿新增 |
|---|---|---|
| 问题与 resolvent | Fast RFB §3.1 起首与 Algorithm 2。E 笔记 §3 Algorithm 3.1 | 取单个 subdifferential 与单个 stochastic gradient，明确投影特例 |
| 推论与证明 | Fast RFB Theorem 3.1 证明。E 笔记 Lemma 5.2 (5.3)、Theorem 6.1 (6.1)–(6.2) | 用 subgradient inequality 转译成目标值速率 |

## 第 2 层　Stochastic convex-concave saddle-point problems

下面第一个代码块可独立用于第一版。第二个代码块接在其后，用于加入复合定理的版本。$\lambda$ 沿用交接中的对偶变量。复合推论中的 $\mu_k$ 表示 $\partial g(\lambda_k)$ 中的元素。

```latex
\subsection{Stochastic convex-concave saddle-point problems}\label{sec:app-minimax}

We apply Algorithm~\ref{alg:sfogda} to the smooth saddle-point problem
\begin{equation}\label{eq:app-minimax-problem}
 \min_{x\in\Hil_1}\max_{\lambda\in\Hil_2}\ \Phi(x,\lambda),
 \qquad \Phi(x,\lambda):=\EE_\xi[\Phi(x,\lambda,\xi)].
\end{equation}
Here $\Hil_1$ and $\Hil_2$ are real separable Hilbert spaces, and
$\Phi:\Hil_1\times\Hil_2\to\RR$ is differentiable, convex in its first
argument, and concave in its second argument. We assume that its full
gradient is $L$-Lipschitz continuous in the product norm and that
\eqref{eq:app-minimax-problem} has a saddle point $(x^\star,\lambda^\star)$.
The saddle-point conditions are
$\nabla_x\Phi(x^\star,\lambda^\star)=0$ and
$\nabla_\lambda\Phi(x^\star,\lambda^\star)=0$.

On the product space $\Hil=\Hil_1\times\Hil_2$ define
\begin{equation*}
 F(x,\lambda):=(\nabla_x\Phi(x,\lambda),-\nabla_\lambda\Phi(x,\lambda)),
 \qquad A=0.
\end{equation*}
Convexity and concavity imply that $F$ is monotone. The change of sign
in the second component preserves the product norm and hence the
Lipschitz constant $L$. The saddle-point conditions are equivalent to
$F(x^\star,\lambda^\star)=0$. We assume a jointly measurable oracle
\begin{equation*}
 F(x,\lambda,\xi):=
   (\nabla_x\Phi(x,\lambda,\xi),-\nabla_\lambda\Phi(x,\lambda,\xi))
\end{equation*}
whose noise $\delta_\xi(z)=F(z,\xi)-F(z)$ satisfies
\begin{equation*}
 \EE_\xi[\delta_\xi(z)]=0,\qquad
 \EE_\xi\norm{\delta_\xi(z)}^2\leq\sigma^2,\qquad
 \EE_\xi\norm{\delta_\xi(z)-\delta_\xi(z')}^2\leq L_\Delta^2\norm{z-z'}^2
\end{equation*}
for all $z,z'\in\Hil$. For $D\geq\norm{z^0-(x^\star,\lambda^\star)}$
this is an instance of $\mathcal P(L,L_\Delta,\sigma,D)$.
The uniform variance condition is restrictive for multiplicative noise
on unbounded spaces. For example, on $\RR^2$, let
$\Phi(x,\lambda,\xi)=(1+\xi)x\lambda$ with $\xi=1$ or $-1$ with equal
probability. The oracle then has
$\EE_\xi\norm{\delta_\xi(x,\lambda)}^2=x^2+\lambda^2$ and satisfies the
two-point bound with $L_\Delta=1$.

In Algorithm~\ref{alg:sfogda} take $z^k=(x^k,\lambda^k)$,
$\bar z^k=(\bar x^k,\bar\lambda^k)$ and $V=F$. Writing
$v_k=(v_{k,1},v_{k,2})$, the first and last updates read
\begin{equation*}
\begin{aligned}
 \bar x^k&=x^k+\frac{k}{t_k}(x^k-x^{k-1})-\frac{\alpha s}{2t_k}v_{k-1,1},
 &x^{k+1}&=\bar x^k-s\theta_k(v_{k,1}-v_{k-1,1}),\\
 \bar\lambda^k&=\lambda^k+\frac{k}{t_k}(\lambda^k-\lambda^{k-1})
                       -\frac{\alpha s}{2t_k}v_{k-1,2},
 &\lambda^{k+1}&=\bar\lambda^k-s\theta_k(v_{k,2}-v_{k-1,2}).
\end{aligned}
\end{equation*}
The estimator $v_k$ uses the batch averages of $F(\cdot,\xi)$ at
$(\bar x^k,\bar\lambda^k)$ and $(\bar x^{k-1},\bar\lambda^{k-1})$ in the
recursion of Algorithm~\ref{alg:sfogda}, with
$v_0=\widehat F_0(\bar x^0,\bar\lambda^0)$.

\begin{corollary}\label{cor:app-minimax-smooth}
Let $(x^k,\lambda^k)_{k\geq0}$ be generated with the parameters of
Theorem~\ref{thm:main}. For any fixed saddle point $(x^\star,\lambda^\star)$,
set $G(x,\lambda):=\Phi(x,\lambda^\star)-\Phi(x^\star,\lambda)$.
Then
\begin{equation*}
 \EE\bigl[\norm{\nabla_x\Phi(x^k,\lambda^k)}^2
          +\norm{\nabla_\lambda\Phi(x^k,\lambda^k)}^2\bigr]=O(1/k^2),
 \qquad \EE G(x^k,\lambda^k)=O(1/k).
\end{equation*}
Almost surely, both partial gradient norms, $G(x^k,\lambda^k)$,
and $\norm{(x^{k+1},\lambda^{k+1})-(x^k,\lambda^k)}$ are $o(1/k)$.
Moreover, the iterates converge weakly almost surely to a saddle point.
\end{corollary}

\begin{proof}
The squared residual is the sum of the two squared partial gradient norms.
For each $z=(x,\lambda)$, applying convexity to $\Phi(\cdot,\lambda)$
and concavity to $\Phi(x,\cdot)$ gives
\begin{equation}\label{eq:app-minimax-gap}
 0\leq G(x,\lambda)\leq
 \ip{x-x^\star}{\nabla_x\Phi(x,\lambda)}
 +\ip{\lambda-\lambda^\star}{-\nabla_\lambda\Phi(x,\lambda)}
 =\ip{z-z^\star}{F(z)}.
\end{equation}
The almost sure gap rate follows from Theorem~\ref{thm:main}(c).
For $k\geq k_*$, \eqref{eq:state-basic} and \eqref{eq:Wbar} give
$\EE\norm{z^k-z^\star}^2\leq\overline W/c_3$.
The finitely many earlier iterates are square integrable.
Hence Cauchy--Schwarz and Theorem~\ref{thm:main}(a) yield the expected
gap estimate. The remaining assertions follow from
Theorem~\ref{thm:main}(c)--(d).
\end{proof}
```

```latex
\paragraph{Convex regularizers.}
Consider the saddle-point problem with
$\Psi(x,\lambda):=f(x)+\Phi(x,\lambda)-g(\lambda)$ in place of $\Phi$,
where $f:\Hil_1\to\RR\cup\{+\infty\}$ and
$g:\Hil_2\to\RR\cup\{+\infty\}$ are proper, convex and lower
semicontinuous. Assume that $\Psi$ has a saddle point
$z^\star=(x^\star,\lambda^\star)\in\operatorname{dom} f\times\operatorname{dom}g$.
Its optimality conditions are
\begin{equation*}
 0\in\partial f(x^\star)+\nabla_x\Phi(x^\star,\lambda^\star),
 \qquad
 0\in\partial g(\lambda^\star)-\nabla_\lambda\Phi(x^\star,\lambda^\star).
\end{equation*}
We keep $F$ and the oracle above and take
$A(x,\lambda)=\partial f(x)\times\partial g(\lambda)$. Then $A$ is
maximally monotone and
$J_{sA}(x,\lambda)=(\prox_{sf}(x),\prox_{sg}(\lambda))$.
The optimality conditions are equivalent to $0\in F(z^\star)+A(z^\star)$.
With $D\geq\norm{z_0-z^\star}$ the instance belongs to
$\mathcal P(L,L_\Delta,\sigma,D)$.

In Algorithm~\ref{alg:sfrfb} write $z_k=(x_k,\lambda_k)$,
$y_k=(y_{k,1},y_{k,2})$, $w_k=(w_{k,1},w_{k,2})$, and
$g_k=(g_{k,1},g_{k,2})$. The recursion for $g_k$ is applied to
the full stochastic saddle operator at $w_k,w_{k-1}$, using the same
batch. The two resolvent updates, also used at initialization with
$g_0=\widehat F_0(w_0)$, are
\begin{equation*}
 x_{k+1}=\prox_{sf}(y_{k,1}-sg_{k,1}),\qquad
 \lambda_{k+1}=\prox_{sg}(y_{k,2}-sg_{k,2}).
\end{equation*}

\begin{corollary}\label{cor:app-minimax-composite}
Under the conditions of Theorem~\ref{thm:sfrfb}, let
$(u_k,\mu_k)=s^{-1}(y_{k-1}-z_k)-g_{k-1}\in A(z_k)$ for $k\geq1$ and set
\begin{equation*}
 r_k=(u_k+\nabla_x\Phi(x_k,\lambda_k),\,
       \mu_k-\nabla_\lambda\Phi(x_k,\lambda_k)),\qquad
 G(x,\lambda)=\Psi(x,\lambda^\star)-\Psi(x^\star,\lambda).
\end{equation*}
Then $\EE\norm{r_k}^2=O(1/k^2)$ and $\EE G(x_k,\lambda_k)=O(1/k)$.
Almost surely, both component residuals, the gap and
$\norm{z_k-z_{k-1}}$ are $o(1/k)$. The iterates converge weakly
almost surely to a saddle point of $\Psi$.
\end{corollary}

\begin{proof}
The estimates on $r_k$ and the convergence of the iterates follow from
Theorem~\ref{thm:sfrfb}. The subgradient inequalities for $f$ and $g$,
added to the upper bound in \eqref{eq:app-minimax-gap}, give
$0\leq G(x_k,\lambda_k)\leq\ip{z_k-z^\star}{r_k}$.
The inner product rate yields the almost sure assertion.
The expected energy bound of Theorem~\ref{thm:sfrfb} controls
$\sup_k\EE\norm{z_k-z^\star}^2$. The expectation estimate follows
by Cauchy--Schwarz.
\end{proof}
```

| 草稿段落 | 参照原文 | 本稿新增 |
|---|---|---|
| 问题、乘积空间与 optimality conditions | Fast RFB §3.1 和 §1 式 (1.1)–(1.3) | $A=0$ 时的 stochastic saddle oracle 和随机 bilinear 反例 |
| 算法 | Fast OGDA Algorithm 2。Fast RFB §3.1 Algorithm 2 | signed gradient 两个分量共用同一 batch |
| 推论与 gap 证明 | Fast RFB Theorem 3.1 证明末段，原文约第 17–18 页。本文 `eq:state-basic`、`eq:Wbar`。E 笔记 Lemma 5.2 与 Theorem 6.1 | 显式给出期望 gap 界，并保留固定 saddle point 的量词 |

## 第 4 层　Stochastic convex optimization with linear cone constraints

用 $\mathcal C$ 表示约束锥，当前 `paper/main.tex` 未使用这一记号。$\mathcal C^*$ 为 dual cone，$\mu_k$ 为 $N_{\mathcal C^*}(\lambda_k)$ 中的元素。

```latex
\subsection{Stochastic convex optimization with linear cone constraints}
\label{sec:app-cone}

We apply Stochastic Fast RFB to the convex optimization problem
\begin{equation}\label{eq:app-cone-problem}
 \min_{x\in\Hil_1}\ H(x):=f(x)+h(x)
 \qquad\text{subject to}\qquad Kx-d\in-\mathcal C.
\end{equation}
Here $\Hil_1,\Hil_2$ are real separable Hilbert spaces, $f$ is proper,
convex and lower semicontinuous, and $h(x)=\EE_\xi[h(x,\xi)]$ is convex
and differentiable on $\Hil_1$ with $L_h$-Lipschitz continuous gradient.
The stochastic gradient satisfies conditions~(ii) and~(iii) of
Definition~\ref{def:problem-class-main} for $F=\nabla h$.
The operator $K:\Hil_1\to\Hil_2$ is bounded and linear, $d\in\Hil_2$,
and $\mathcal C\subseteq\Hil_2$ is a nonempty closed convex cone.
We assume the existence of a primal-dual solution $(x^\star,\lambda^\star)$.
Writing $\mathcal C^*=\{\lambda\in\Hil_2:\ip{\lambda}{w}\geq0
\text{ for every }w\in\mathcal C\}$, the Lagrangian is
$\mathcal L(x,\lambda)=H(x)+\ip{\lambda}{Kx-d}$ for $\lambda\in\mathcal C^*$.
The saddle-point conditions are
\begin{equation}\label{eq:app-cone-kkt}
 0\in\partial f(x^\star)+\nabla h(x^\star)+K^*\lambda^\star,\qquad
 Kx^\star-d\in N_{\mathcal C^*}(\lambda^\star).
\end{equation}
For $\lambda\in\mathcal C^*$,
$N_{\mathcal C^*}(\lambda)=-\mathcal C\cap\{w:\ip{\lambda}{w}=0\}$.
Thus the second condition enforces cone feasibility and complementarity.

On $\Hil=\Hil_1\times\Hil_2$, take
\begin{equation*}
 F(x,\lambda)=(\nabla h(x)+K^*\lambda,\ d-Kx),\qquad
 A(x,\lambda)=\partial f(x)\times N_{\mathcal C^*}(\lambda).
\end{equation*}
The linear coupling $(x,\lambda)\mapsto(K^*\lambda,-Kx)$ is
skew-adjoint and has operator norm $\norm{K}$. Thus $F$ is monotone
and Lipschitz continuous with $L=L_h+\norm{K}$, or any positive upper
bound for this constant. The operator $A$ is maximally monotone and
\begin{equation*}
 J_{sA}(x,\lambda)=(\prox_{sf}(x),P_{\mathcal C^*}(\lambda)).
\end{equation*}
The oracle is $F(x,\lambda,\xi)=(\nabla h(x,\xi)+K^*\lambda,d-Kx)$.
Its noise is $(\nabla h(x,\xi)-\nabla h(x),0)$, so conditions~(ii) and~(iii)
follow from the stochastic gradient assumptions. The zeros of $F+A$ satisfy
\eqref{eq:app-cone-kkt}. Taking $D\geq\norm{z_0-z^\star}$ puts the
instance in $\mathcal P(L,L_\Delta,\sigma,D)$.

Let $y_k$ and $w_k$ be the extrapolated and query points of
Algorithm~\ref{alg:sfrfb} and write
$w_k=(w_{k,1},w_{k,2})$, $y_k=(y_{k,1},y_{k,2})$.
The estimator $g_k$ of $\nabla h(w_{k,1})$ is initialized by
$g_0=\widehat{\nabla h}_0(w_{0,1})$. For $k\geq1$ it reads
\begin{equation*}
 g_k=\widehat{\nabla h}_k(w_{k,1})
     +(1-\gamma_k)\bigl(g_{k-1}-\widehat{\nabla h}_k(w_{k-1,1})\bigr),
\end{equation*}
where the two averages use the same batch.
The deterministic terms in the oracle estimator reduce identically to
$(K^*w_{k,2},d-Kw_{k,1})$ by induction. For $k\geq0$ the two resolvent
updates therefore read
\begin{equation*}
 x_{k+1}=\prox_{sf}\bigl(y_{k,1}-s(g_k+K^*w_{k,2})\bigr),\qquad
 \lambda_{k+1}=P_{\mathcal C^*}\bigl(y_{k,2}+s(Kw_{k,1}-d)\bigr).
\end{equation*}

\begin{corollary}\label{cor:app-cone}
Under the parameter conditions of Theorem~\ref{thm:sfrfb}, define for
$k\geq1$
\begin{equation*}
\begin{aligned}
 u_k&=s^{-1}(y_{k-1,1}-x_k)-g_{k-1}-K^*w_{k-1,2}\in\partial f(x_k),\\
 \mu_k&=s^{-1}(y_{k-1,2}-\lambda_k)+Kw_{k-1,1}-d
             \in N_{\mathcal C^*}(\lambda_k),\\
 p_k&=u_k+\nabla h(x_k)+K^*\lambda_k,\qquad
 d_k=\mu_k-(Kx_k-d).
\end{aligned}
\end{equation*}
Then $\EE[\norm{p_k}^2+\norm{d_k}^2]=O(1/k^2)$.
The following nonnegative quantities have expectations of order $O(1/k)$
and are $o(1/k)$ almost surely:
\begin{equation*}
\begin{gathered}
 \dist(Kx_k-d,-\mathcal C),\qquad
 \lvert\ip{\lambda_k}{Kx_k-d}\rvert,\\
 \lvert H(x_k)-H(x^\star)\rvert,\qquad
 \mathcal L(x_k,\lambda^\star)-\mathcal L(x^\star,\lambda_k).
\end{gathered}
\end{equation*}
The primal-dual sequence converges weakly almost surely to a solution of
\eqref{eq:app-cone-kkt}.
\end{corollary}

\begin{proof}
Theorem~\ref{thm:sfrfb} applies with
$F(z_k)+\zeta_k=(p_k,d_k)$. In particular, both component residual norms
are $o(1/k)$ almost surely, and the iterates are bounded in $L^2$
and almost surely. Because $\mu_k\in-\mathcal C$ and
$\ip{\lambda_k}{\mu_k}=0$,
\begin{equation*}
 \dist(Kx_k-d,-\mathcal C)\leq\norm{d_k},\qquad
 \lvert\ip{\lambda_k}{Kx_k-d}\rvert\leq\norm{\lambda_k}\norm{d_k}.
\end{equation*}
The optimality condition at $x^\star$ gives
$H(x_k)-H(x^\star)\geq-\norm{\lambda^\star}\norm{d_k}$,
since $\ip{\lambda^\star}{Kx^\star-d}=0$ and
$\ip{\lambda^\star}{\mu_k}\leq0$. The subgradient inequality at $x_k$
and $\ip{\lambda_k}{Kx^\star-d}\leq0$ give
\begin{equation*}
 H(x_k)-H(x^\star)
 \leq\norm{x_k-x^\star}\norm{p_k}+\norm{\lambda_k}\norm{d_k}.
\end{equation*}
Adding the subgradient inequalities for $H$ and for the indicator of
$\mathcal C^*$ to the smooth convex-concave inequalities gives
\begin{equation*}
 0\leq\mathcal L(x_k,\lambda^\star)-\mathcal L(x^\star,\lambda_k)
 \leq\ip{z_k-z^\star}{(p_k,d_k)}.
\end{equation*}
These bounds and Theorem~\ref{thm:sfrfb} give the pathwise estimates.
The expectation estimates follow by Cauchy--Schwarz.
\end{proof}
```

| 草稿段落 | 参照原文 | 本稿新增 |
|---|---|---|
| 约束、Lagrangian 和 optimality conditions | Fast RFB §3.3 式 (3.6) | 随机 oracle 仅作用于 $\nabla h$，并给出 skew-adjoint coupling 的范数 |
| 算法 | Fast RFB §3.3 Algorithm 4。E 笔记 §3 Algorithm 3.1 | 同一 batch 的递推只估计 $\nabla h$，确定性项在递推中抵消 |
| 推论与证明 | Fast RFB §3.3 Theorem 3.4 及证明。E 笔记 Lemma 5.2 与 Theorem 6.1 | cone feasibility distance 直接由 $\mu_k\in-\mathcal C$ 控制。期望速率由 $L^2$ 界推出 |

## 并入时可复用的证明

第一版光滑等式约束应用的期望 gap 和期望绝对目标值误差也可写为 $O(1/k)$。在交接范例的 $f=0$ 特例中，`eq:state-basic` 与 `eq:Wbar` 给出 $\sup_k\EE\norm{z^k-z^\star}^2<+\infty$。将该界和 `thm:main` (a) 代入原有 gap 不等式与目标值双侧界，再用 Cauchy–Schwarz 即得。
