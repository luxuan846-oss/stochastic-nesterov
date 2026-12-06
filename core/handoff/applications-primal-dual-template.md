# Handoff：Applications 一节的模版与第 3 层稿子

日期：2026-12-02。用途：整份文件交给 web 端模型，由它按 §2 的模版和 §3 的范例写出其余各层。稿件 `paper/main.tex` 由用户本人编辑，本文件只提供可粘贴的 LaTeX 片段。

## 0. 给 web 端的任务

1. 读完 §1 的固定记号、§2 的五步模版、§3 的完整范例。
2. 按同一模版写出 §5 表中其余四层的英文 LaTeX 小节，每层一个 `\subsection`。
3. 每层末尾附一张对照表：各段参照的原文位置，以及原文中没有而新增的表达。
4. 约束：
   - 只使用 §1 列出的记号和宏；新增记号前先说明用途。
   - 每个结论只能由 §1 的两个定理推出；推不出的结论写成 `% TO PROVE`，不写成定理。
   - 不写 "first"、"optimal"、"explains why Nesterov acceleration fails" 一类的句子。
   - 随机性只进入 $F$；$A$ 的 resolvent、prox、投影精确计算。
   - 句子按本文的数学对象重写，术语沿用 Boţ–Nguyen–Zong 的 Fast RFB（arXiv:2412.11505）§3，不整段照搬。

## 1. 固定记号与可引用的两个定理

**问题类**（稿件 Definition `def:problem-class-main`）。$\mathcal{H}$ 为 real separable Hilbert space。求 $z$ 使 $0\in F(z)+A(z)$，其中

- (i) $F$ monotone 且 $L$-Lipschitz，$A$ maximally monotone，解集 $Z=\operatorname{zer}(F+A)$ 非空；
- (ii) oracle $F(z,\xi)$ 的噪声 $\delta_\xi(z)=F(z,\xi)-F(z)$ 满足 $\mathbb{E}_\xi[\delta_\xi(z)]=0$ 与 $\mathbb{E}_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2$；
- (iii) $\mathbb{E}_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2$。

**采样**（`ass:sampling`）。第 $k$ 步抽取 $b_k=\lceil\bar b(k+\alpha)^q\rceil$ 个新样本 $\xi_{k,1},\dots,\xi_{k,b_k}$，batch 平均记为 $\widehat F_k(z)$。$\gamma_k=c/(k+\alpha)$ 是 STORM 权重。

**稿件已有宏**：`\Hil`、`\norm{}`、`\ip{}{}`、`\EE`、`\PP`、`\prox`、`\zer`、`\Id`、`\dist`、`\RR`。环境：`theorem`、`lemma`、`remark`、`corollary`、`algorithm` + `algorithmic`（`\REQUIRE`、`\STATE`、`\FOR`）。

**已占用的字母**（应用节里不要另作他用）：$s$（步长）、$\alpha$、$\rho$（第二个动量参数）、$c$、$\gamma_k$、$b_k$、$\bar b$、$q$、$\nu$、$\sigma$、$L$、$L_\Delta$、$D$、$\xi$（样本）、$v_k$（Algorithm 1 的估计量）、$\varepsilon_k$（估计误差）、$\zeta_k$（$A(z_k)$ 中的元素）。

**定理 I：Stochastic Fast OGDA，$A=0$**（稿件 `thm:main`，已证）。算法（稿件 Algorithm 1，$V:=F$，$\theta_k=\frac{2k+\alpha}{2(k+\alpha)}$）：

$$
\bar z^k=z^k+\Big(1-\frac{\alpha}{k+\alpha}\Big)(z^k-z^{k-1})-\frac{\alpha s}{2(k+\alpha)}v_{k-1}
$$

$$
v_k=\widehat V_k(\bar z^k)+(1-\gamma_k)\big(v_{k-1}-\widehat V_k(\bar z^{k-1})\big),\qquad z^{k+1}=\bar z^k-s\theta_k(v_k-v_{k-1})
$$

条件：$\alpha>2$，$0<s<\frac{1}{2L}$，$c>1$，$q>1$。结论：

- (a) $\mathbb{E}\lVert V(z^k)\rVert^2\le C/k^2$，对所有 $k\ge1$；
- (b) a.s. $\sup_k\lVert z^k-z^\star\rVert<+\infty$；
- (c) a.s. $k\lVert z^{k+1}-z^k\rVert\to0$，$k\lVert V(z^k)\rVert\to0$，$k\langle z^k-z^\star,V(z^k)\rangle\to0$；
- (d) $(z^k)$ a.s. weakly converges 到一个取值于 $Z$ 的随机变量。

**定理 II：Stochastic Fast RFB，一般 $A$**（`memory/notes/overnight-20261029/E-composite.md` Theorem 6.1；已由 Codex 审过并改完 G1–G7，**尚未并入稿件，不在第一版**）。算法（该笔记 Algorithm 3.1）：给定 $z_0,y_0,w_0$；$g_0=\widehat F_0(w_0)$，$z_1=J_{sA}(y_0-sg_0)$；对 $k\ge1$，

$$
y_k=z_k+\Big(1-\frac{\alpha}{k+\alpha}\Big)(z_k-z_{k-1})+\Big(1-\frac{\rho}{k+\alpha}\Big)(y_{k-1}-z_k),\qquad w_k=z_k+y_k-y_{k-1}
$$

$$
g_k=\widehat F_k(w_k)+(1-\gamma_k)\big(g_{k-1}-\widehat F_k(w_{k-1})\big),\qquad z_{k+1}=J_{sA}(y_k-sg_k)
$$

并记 $\zeta_{k+1}=\frac{1}{s}(y_k-z_{k+1})-g_k\in A(z_{k+1})$。条件：$\alpha>2$，$\frac{\alpha}{2}<\rho<\alpha-1$，$0<s<\frac{1}{2L}$，$c>1$，$q>1$。结论：

- (a) 存在 $k_*$ 与 $C$，对 $k\ge k_*$ 有 $\mathbb{E}\lVert F(z_k)+\zeta_k\rVert^2\le C/k^2$；
- (b) a.s. $\sup_k\lVert z_k-z^\star\rVert<+\infty$；
- (c) a.s. $k\lVert z_k-z_{k-1}\rVert\to0$，$k\lVert F(z_k)+\zeta_k\rVert\to0$，$k\langle z_k-z^\star,F(z_k)+\zeta_k\rangle\to0$；
- (d) $(z_k)$ a.s. weakly converges 到一个取值于 $Z$ 的随机变量。

## 2. 五步模版

每一层按下面的骨架写。方括号是要填的内容。

```latex
\subsection{[Problem name]}\label{sec:app-[tag]}

% Step 1. Aim: one or two sentences. Which algorithm is applied to which problem,
%         and which statements are transferred from the general theorem.
In this subsection we apply [Algorithm] to [problem]. For the resulting [method]
we formulate the convergence and convergence rate statements that follow from
Theorem~\ref{[general theorem]}.

% Step 2. Problem and standing assumptions: spaces, each function, each linear operator,
%         the stochastic oracle of the smooth part with (ii) and (iii) written for it.
We consider
\begin{equation}\label{eq:app-[tag]-problem}
 [optimization problem]
\end{equation}
where [assumptions on each object]. [Stochastic oracle and its two conditions.]

% Step 3. Lagrangian / optimality system, solution set, link to primal and dual optimality.
[Lagrangian.] A pair ... is a [saddle point / primal-dual solution] if and only if
\begin{equation}\label{eq:app-[tag]-kkt}
 [optimality system]
\end{equation}

% Step 4. Monotone inclusion: define H, F, A and the oracle F(z,xi) explicitly;
%         state monotonicity, the Lipschitz constant L, the resolvent of A,
%         and the form of the noise, so that the instance lies in P(L, L_Delta, sigma, D).
[Operators.] [Short lemma: membership in the problem class, with L given explicitly.]

% Step 5. Explicit algorithm in the problem variables; theorem with
%         (i) rates in expectation, (ii) almost sure o(1/k) rates in the quantities
%         of the problem, (iii) almost sure weak convergence; proof by identification
%         with the general algorithm plus the inequalities for gap and objective values.
\begin{algorithm}[ht] ... \end{algorithm}
\begin{theorem}\label{thm:app-[tag]} ... \end{theorem}
\begin{proof} ... \end{proof}
```

## 3. 第 3 层范例：线性等式约束的随机凸优化

约束右端项写作 $d$，线性算子写作 $K$，因为稿件里 $b$ 表示 batch、$A$ 表示集值算子。对偶变量沿用 Fast RFB 的 $\lambda$；稿件证明一节里 $\lambda$ 是能量函数的参数，并入时需要在该节开头声明或换字母。$\nabla h$ 的 STORM 估计量记为 $g_k$。

```latex
\section{A stochastic fast primal-dual full splitting algorithm}\label{sec:pd}

In this section we apply the Stochastic Fast RFB method to convex optimization
problems with linear equality constraints in which the smooth part of the objective
is accessible only through a stochastic gradient oracle. For the resulting
primal-dual full splitting method we formulate the convergence and convergence rate
statements that follow from Theorem~\ref{thm:sfrfb}.

\subsection{Problem formulation and optimality system}

Let $\Hil_1$ and $\Hil_2$ be real separable Hilbert spaces. We consider the
optimization problem
\begin{equation}\label{eq:pd-problem}
 \min_{x\in\Hil_1}\ f(x)+h(x)\qquad\text{subject to}\qquad Kx=d,
\end{equation}
where $f:\Hil_1\to\RR\cup\{+\infty\}$ is a proper, convex and lower semicontinuous
function, $h:\Hil_1\to\RR$ is a convex and differentiable function such that
$\nabla h$ is $L_h$-Lipschitz continuous, $K:\Hil_1\to\Hil_2$ is a linear continuous
operator, and $d\in\Hil_2$. The function $f$ and the operator $K$ are known exactly,
whereas $\nabla h$ is available through a jointly measurable stochastic oracle
$\nabla h(\cdot,\cdot):\Hil_1\times\Xi\to\Hil_1$ which satisfies, for all
$x,x'\in\Hil_1$,
\begin{equation}\label{eq:pd-oracle}
\begin{gathered}
 \EE_\xi\bigl[\nabla h(x,\xi)\bigr]=\nabla h(x),\qquad
 \EE_\xi\norm{\nabla h(x,\xi)-\nabla h(x)}^2\le\sigma^2,\\
 \EE_\xi\norm{\bigl(\nabla h(x,\xi)-\nabla h(x)\bigr)-\bigl(\nabla h(x',\xi)-\nabla h(x')\bigr)}^2
 \le L_\Delta^2\norm{x-x'}^2 .
\end{gathered}
\end{equation}
The prototype is $h(x)=\EE_\xi[h(x,\xi)]$ with $\nabla h(x,\xi)=\nabla_xh(x,\xi)$,
whenever differentiation and expectation can be interchanged. The last condition in
\eqref{eq:pd-oracle} holds with $L_\Delta\le\ell$ if
$\EE_\xi\norm{\nabla h(x,\xi)-\nabla h(x',\xi)}^2\le\ell^2\norm{x-x'}^2$ for all
$x,x'\in\Hil_1$.

The Lagrangian attached to \eqref{eq:pd-problem} is
\begin{equation*}
 \mathcal L(x,\lambda):=f(x)+h(x)+\ip{\lambda}{Kx-d},\qquad (x,\lambda)\in\Hil_1\times\Hil_2 .
\end{equation*}
A pair $(x^\star,\lambda^\star)\in\Hil_1\times\Hil_2$ is a saddle point of $\mathcal L$,
that is,
$\mathcal L(x^\star,\lambda)\le\mathcal L(x^\star,\lambda^\star)\le\mathcal L(x,\lambda^\star)$
for all $(x,\lambda)\in\Hil_1\times\Hil_2$, if and only if it is a solution of the
system of optimality conditions
\begin{equation}\label{eq:pd-kkt}
 0\in\partial f(x^\star)+\nabla h(x^\star)+K^*\lambda^\star,\qquad Kx^\star=d .
\end{equation}
We denote by $S$ the set of solutions of \eqref{eq:pd-kkt} and assume that
$S\neq\emptyset$. If $(x^\star,\lambda^\star)\in S$, then $x^\star$ is an optimal
solution of \eqref{eq:pd-problem} and $\lambda^\star$ is an optimal solution of its
Lagrange dual problem.

\subsection{Reformulation as a stochastic monotone inclusion}

Let $\Hil:=\Hil_1\times\Hil_2$ be endowed with the inner product
$\ip{(x,\lambda)}{(x',\lambda')}:=\ip{x}{x'}+\ip{\lambda}{\lambda'}$, and define
\begin{equation}\label{eq:pd-operators}
\begin{aligned}
 F(x,\lambda)&:=\bigl(\nabla h(x)+K^*\lambda,\ d-Kx\bigr),\\
 A(x,\lambda)&:=\partial f(x)\times\{0\},\\
 F\bigl((x,\lambda),\xi\bigr)&:=\bigl(\nabla h(x,\xi)+K^*\lambda,\ d-Kx\bigr).
\end{aligned}
\end{equation}
Then \eqref{eq:pd-kkt} is equivalent to $0\in F(z^\star)+A(z^\star)$ for
$z^\star:=(x^\star,\lambda^\star)$, hence $\zer(F+A)=S$.

\begin{lemma}\label{lem:pd-class}
The operator $A$ is maximally monotone with resolvent
$J_{sA}(x,\lambda)=\bigl(\prox_{sf}(x),\lambda\bigr)$ for every $s>0$. The operator
$F$ is monotone and $L$-Lipschitz continuous with
\begin{equation*}
 L:=L_h+\norm{K}.
\end{equation*}
The noise of the oracle is
$\delta_\xi(x,\lambda)=\bigl(\nabla h(x,\xi)-\nabla h(x),\,0\bigr)$, so that
conditions~(ii) and~(iii) of Definition~\ref{def:problem-class-main} hold with the
constants $\sigma$ and $L_\Delta$ of \eqref{eq:pd-oracle}.
\end{lemma}

\begin{proof}
The operator $A$ is the subdifferential of the proper, convex and lower
semicontinuous function $(x,\lambda)\mapsto f(x)$, which gives the first statement.
We write $F=G+T+(0,d)$ with $G(x,\lambda):=(\nabla h(x),0)$ and
$T(x,\lambda):=(K^*\lambda,-Kx)$. The operator $G$ is monotone and $L_h$-Lipschitz
continuous, because $h$ is convex with $L_h$-Lipschitz continuous gradient. The
operator $T$ is linear and satisfies $\ip{T(x,\lambda)}{(x,\lambda)}=0$ and
$\norm{T(x,\lambda)}^2=\norm{K^*\lambda}^2+\norm{Kx}^2\le\norm{K}^2\norm{(x,\lambda)}^2$,
hence it is monotone and $\norm{K}$-Lipschitz continuous. The form of the noise
follows from \eqref{eq:pd-operators}, and the two bounds follow from
\eqref{eq:pd-oracle} and $\norm{x-x'}\le\norm{(x,\lambda)-(x',\lambda')}$.
\end{proof}

Only the first block of $F$ is affected by noise, and only through $\nabla h$.
Consequently the recursive estimator of Algorithm~\ref{alg:sfrfb} reduces to a
recursive estimator of $\nabla h$: if we denote
\begin{equation*}
 \widehat{\nabla h}_k(x):=\frac1{b_k}\sum_{j=1}^{b_k}\nabla h(x,\xi_{k,j}),
\end{equation*}
then the estimator of $F$ at $w_k=(w_{1,k},w_{2,k})$ equals
$\bigl(g_k+K^*w_{2,k},\ d-Kw_{1,k}\bigr)$ for all $k\ge0$, where
$g_0:=\widehat{\nabla h}_0(w_{1,0})$ and, for $k\ge1$,
\begin{equation*}
 g_k:=\widehat{\nabla h}_k(w_{1,k})+(1-\gamma_k)\bigl(g_{k-1}-\widehat{\nabla h}_k(w_{1,k-1})\bigr).
\end{equation*}
This follows by induction, since the terms $K^*w_{2,k-1}$ and $d-Kw_{1,k-1}$ are
evaluated exactly and cancel in the recursion. Applying Algorithm~\ref{alg:sfrfb}
to this setting leads to the following full splitting algorithm, in which $f$ is
evaluated via its proximal operator, $h$ via stochastic gradients, and $K$ and
$K^*$ via forward evaluations.

\begin{algorithm}[ht]
\caption{Stochastic fast primal-dual full splitting algorithm}\label{alg:pd}
\begin{algorithmic}[1]
\REQUIRE $\alpha>2$, $\frac\alpha2<\rho<\alpha-1$, $0<s<\frac{1}{2(L_h+\norm{K})}$,
 $c>0$, $\bar b>0$, $q\ge0$, deterministic points $x_0,y_{1,0},w_{1,0}\in\Hil_1$ and
 $\lambda_0,y_{2,0},w_{2,0}\in\Hil_2$.
\STATE Draw $\mathcal B_0$ and set $g_0:=\widehat{\nabla h}_0(w_{1,0})$,
 $x_1:=\prox_{sf}\bigl(y_{1,0}-s(g_0+K^*w_{2,0})\bigr)$ and
 $\lambda_1:=y_{2,0}+s(Kw_{1,0}-d)$.
\FOR{$k=1,2,\dots$}
\STATE $y_{1,k}:=x_k+\Bigl(1-\dfrac{\alpha}{k+\alpha}\Bigr)(x_k-x_{k-1})
        +\Bigl(1-\dfrac{\rho}{k+\alpha}\Bigr)(y_{1,k-1}-x_k)$
\STATE $y_{2,k}:=\lambda_k+\Bigl(1-\dfrac{\alpha}{k+\alpha}\Bigr)(\lambda_k-\lambda_{k-1})
        +\Bigl(1-\dfrac{\rho}{k+\alpha}\Bigr)(y_{2,k-1}-\lambda_k)$
\STATE $w_{1,k}:=y_{1,k}-(y_{1,k-1}-x_k)$ and $w_{2,k}:=y_{2,k}-(y_{2,k-1}-\lambda_k)$
\STATE Draw $\mathcal B_k$ and evaluate $\widehat{\nabla h}_k(w_{1,k})$ and
       $\widehat{\nabla h}_k(w_{1,k-1})$ with the same samples.
\STATE $g_k:=\widehat{\nabla h}_k(w_{1,k})
        +(1-\gamma_k)\bigl(g_{k-1}-\widehat{\nabla h}_k(w_{1,k-1})\bigr)$
\STATE $x_{k+1}:=\prox_{sf}\bigl(y_{1,k}-s(g_k+K^*w_{2,k})\bigr)$
\STATE $\lambda_{k+1}:=y_{2,k}+s(Kw_{1,k}-d)$
\ENDFOR
\end{algorithmic}
\end{algorithm}

The following result is based on Theorem~\ref{thm:sfrfb}.

\begin{theorem}\label{thm:pd}
Let $(x^\star,\lambda^\star)\in S$, let \eqref{eq:pd-oracle} and
Assumption~\ref{ass:sampling} hold, and let $(x_k,\lambda_k)_{k\ge0}$ be the sequence
generated by Algorithm~\ref{alg:pd} with
\begin{equation*}
 \gamma_k=\frac{c}{k+\alpha}\ \text{ with }c>1,\qquad
 b_k=\bigl\lceil\bar b(k+\alpha)^q\bigr\rceil\ \text{ with }\bar b>0,\ q>1 .
\end{equation*}
For every $k\ge0$ let
\begin{equation*}
 u_{k+1}:=\frac1s\bigl(y_{1,k}-x_{k+1}\bigr)-g_k-K^*w_{2,k}\in\partial f(x_{k+1}).
\end{equation*}
Then the following statements are true:
\begin{enumerate}[label=(\roman*),leftmargin=*]
\item (rates in expectation) there exist an integer $k_*\ge1$ and a constant
 $C<+\infty$ such that for every $k\ge k_*$
 \begin{equation*}
  \EE\Bigl[\norm{u_k+\nabla h(x_k)+K^*\lambda_k}^2+\norm{Kx_k-d}^2\Bigr]\le\frac{C}{k^2};
 \end{equation*}
\item (almost sure $o(1/k)$ rates) almost surely, as $k\to+\infty$,
 \begin{gather*}
  k\norm{x_k-x_{k-1}}\to0,\qquad k\norm{\lambda_k-\lambda_{k-1}}\to0,\\
  k\norm{u_k+\nabla h(x_k)+K^*\lambda_k}\to0,\qquad k\norm{Kx_k-d}\to0,\\
  k\bigl(\mathcal L(x_k,\lambda^\star)-\mathcal L(x^\star,\lambda_k)\bigr)\to0,\qquad
  k\,\bigl\lvert(f+h)(x_k)-(f+h)(x^\star)\bigr\rvert\to0;
 \end{gather*}
\item (convergence of the iterates) there exists an $S$-valued random variable
 $(x^\infty,\lambda^\infty)$ such that $(x_k,\lambda_k)_{k\ge0}$ converges weakly to
 $(x^\infty,\lambda^\infty)$ almost surely.
\end{enumerate}
\end{theorem}

\begin{proof}
By Lemma~\ref{lem:pd-class}, the tuple consisting of the operators
\eqref{eq:pd-operators}, the oracle, and the starting point belongs to the class of
Definition~\ref{def:problem-class-main} with $L=L_h+\norm{K}$. Algorithm~\ref{alg:pd}
is Algorithm~\ref{alg:sfrfb} applied to this instance, for $z_k:=(x_k,\lambda_k)$,
$y_k:=(y_{1,k},y_{2,k})$ and $w_k:=(w_{1,k},w_{2,k})$. Indeed, the estimator of $F$ at
$w_k$ is $\bigl(g_k+K^*w_{2,k},\,d-Kw_{1,k}\bigr)$, and the resolvent step
$z_{k+1}=J_{sA}\bigl(y_k-s(g_k+K^*w_{2,k},\,d-Kw_{1,k})\bigr)$ is the pair of
updates for $x_{k+1}$ and $\lambda_{k+1}$. The element
$\zeta_{k+1}=\frac1s(y_k-z_{k+1})-\bigl(g_k+K^*w_{2,k},\,d-Kw_{1,k}\bigr)\in A(z_{k+1})$
becomes $\zeta_{k+1}=(u_{k+1},0)$, and therefore, for every $k\ge1$,
\begin{equation}\label{eq:pd-residual}
 F(z_k)+\zeta_k=\bigl(u_k+\nabla h(x_k)+K^*\lambda_k,\ d-Kx_k\bigr).
\end{equation}
Statement~(i), the first four limits in~(ii), and statement~(iii) are
Theorem~\ref{thm:sfrfb}(a), (c) and (d) written in terms of \eqref{eq:pd-residual}.

Let $k\ge1$. Since $u_k\in\partial f(x_k)$, $h$ is convex and $Kx^\star=d$, we have
\begin{align}
 (f+h)(x_k)-(f+h)(x^\star)
 &\le\ip{u_k+\nabla h(x_k)}{x_k-x^\star}\nonumber\\
 &=\ip{u_k+\nabla h(x_k)+K^*\lambda_k}{x_k-x^\star}-\ip{\lambda_k}{Kx_k-d}.\label{eq:pd-upper}
\end{align}
Using $\mathcal L(x^\star,\lambda_k)=(f+h)(x^\star)$ and \eqref{eq:pd-upper}, we obtain
\begin{align*}
 0\le\mathcal L(x_k,\lambda^\star)-\mathcal L(x^\star,\lambda_k)
 &=(f+h)(x_k)-(f+h)(x^\star)+\ip{\lambda^\star}{Kx_k-d}\\
 &\le\ip{u_k+\nabla h(x_k)+K^*\lambda_k}{x_k-x^\star}+\ip{\lambda_k-\lambda^\star}{d-Kx_k}\\
 &=\ip{z_k-z^\star}{F(z_k)+\zeta_k},
\end{align*}
where the first inequality holds because $(x^\star,\lambda^\star)$ is a saddle point
of $\mathcal L$. The fifth limit in~(ii) follows from Theorem~\ref{thm:sfrfb}(c).

On the other hand, \eqref{eq:pd-kkt} gives
$-K^*\lambda^\star\in\partial(f+h)(x^\star)$, hence
\begin{equation*}
 (f+h)(x_k)\ge(f+h)(x^\star)-\ip{\lambda^\star}{Kx_k-d}
 \ge(f+h)(x^\star)-\norm{\lambda^\star}\norm{Kx_k-d}.
\end{equation*}
Combining this with \eqref{eq:pd-upper} yields
\begin{equation*}
 \bigl\lvert(f+h)(x_k)-(f+h)(x^\star)\bigr\rvert
 \le\max\Bigl\{\norm{u_k+\nabla h(x_k)+K^*\lambda_k}\norm{x_k-x^\star}
 +\norm{\lambda_k}\norm{Kx_k-d},\ \norm{\lambda^\star}\norm{Kx_k-d}\Bigr\}.
\end{equation*}
By Theorem~\ref{thm:sfrfb}(b), the sequences $(x_k)_{k\ge0}$ and
$(\lambda_k)_{k\ge0}$ are bounded almost surely, and the last limit in~(ii) follows
from the third and the fourth one.
\end{proof}

\begin{remark}[the smooth case]\label{rem:pd-smooth}
If $f=0$, then $A=0$ and \eqref{eq:pd-problem} is a stochastic monotone equation.
In this case Theorem~\ref{thm:main} applies directly to
$V(x,\lambda):=\bigl(\nabla h(x)+K^*\lambda,\,d-Kx\bigr)$, and
Algorithm~\ref{alg:sfogda} becomes, for $\bar z^k=(\bar x^k,\bar\lambda^k)$ and
$v_k=\bigl(g_k+K^*\bar\lambda^k,\,d-K\bar x^k\bigr)$,
\begin{equation*}
\begin{aligned}
 \bar x^k&:=x^k+\Bigl(1-\frac{\alpha}{k+\alpha}\Bigr)(x^k-x^{k-1})
  -\frac{\alpha s}{2(k+\alpha)}\bigl(g_{k-1}+K^*\bar\lambda^{k-1}\bigr),\\
 \bar\lambda^k&:=\lambda^k+\Bigl(1-\frac{\alpha}{k+\alpha}\Bigr)(\lambda^k-\lambda^{k-1})
  +\frac{\alpha s}{2(k+\alpha)}\bigl(K\bar x^{k-1}-d\bigr),\\
 g_k&:=\widehat{\nabla h}_k(\bar x^k)+(1-\gamma_k)\bigl(g_{k-1}-\widehat{\nabla h}_k(\bar x^{k-1})\bigr),\\
 x^{k+1}&:=\bar x^k-s\theta_k\bigl(g_k-g_{k-1}+K^*(\bar\lambda^k-\bar\lambda^{k-1})\bigr),\\
 \lambda^{k+1}&:=\bar\lambda^k+s\theta_k K(\bar x^k-\bar x^{k-1}).
\end{aligned}
\end{equation*}
The statements of Theorem~\ref{thm:pd} hold for this method with $u_k:=0$, with
$0<s<\frac{1}{2(L_h+\norm{K})}$, and with~(i) valid for every $k\ge1$.
\end{remark}
```

## 4. 核对状态

已用推导核对：

1. $F$ 的第二个分量和 $K^*\lambda$ 项无噪声，在 STORM 递推中归纳消去，估计量只作用于 $\nabla h$。
2. $L=L_h+\lVert K\rVert$。Fast RFB Algorithm 4 用的常数是 $\sqrt{(L_{\nabla h}+\lVert A\rVert)^2+\lVert A\rVert^2}$，比这里大；两者都是合法的 Lipschitz 常数。
3. $J_{sA}(x,\lambda)=(\operatorname{prox}_{sf}(x),\lambda)$，$\zeta_k=(u_k,0)$，残差的两个分量分别是 stationarity 与 feasibility。
4. Gap 不等式 $0\le\mathcal{L}(x_k,\lambda^\star)-\mathcal{L}(x^\star,\lambda_k)\le\langle z_k-z^\star,F(z_k)+\zeta_k\rangle$ 与目标值的双侧界，步骤同 Fast RFB Theorem 3.4 的证明，取锥为 $\{0\}$。
5. Remark 中 $f=0$ 的显式迭代由稿件 Algorithm 1 逐分量代入得到。

待核对：

- `thm:pd` 依赖定理 II，它尚未并入稿件；`\ref{thm:sfrfb}`、`\ref{alg:sfrfb}` 两个标签目前不存在。第一版只能用 Remark `rem:pd-smooth` 的内容，写成 `thm:main` 的 corollary。
- Gap 与目标值的期望速率 $O(1/k)$ 没有写进定理：它需要 $\sup_k\mathbb{E}\lVert z_k-z^\star\rVert^2<+\infty$，应当由 Lyapunov 界给出，但要回到证明里确认。
- 迭代指标位置：Stochastic Fast RFB 部分用下标（随 Fast RFB），Algorithm 1 部分用上标（随稿件）；并入时统一。
- 一致方差有界 (ii) 在乘性噪声下不成立，例如 $\nabla h(x,\xi)=a_\xi(\langle a_\xi,x\rangle-y_\xi)$ 且定义域无界；Applications 一节要写明这一限制。

## 5. 其余四层的输入

| 层 | 问题 | $F$ | $A$ | resolvent | 用哪个定理 | 要翻译的量 |
|---|---|---|---|---|---|---|
| 0 | $\min_x h(x)$，$h$ 光滑凸、期望形式 | $\nabla h$ | $0$ | 无 | 定理 I | 梯度范数；$h(x^k)-h^\star\le\langle\nabla h(x^k),x^k-x^\star\rangle$ |
| 1 | $\min_x f(x)+h(x)$，$f$ 非光滑凸 | $\nabla h$ | $\partial f$ | $\operatorname{prox}_{sf}$；$f$ 取指示函数时为投影 | 定理 II | $\lVert u_k+\nabla h(x_k)\rVert$；目标值差 |
| 2 | $\min_x\max_\lambda f(x)+\Phi(x,\lambda)-g(\lambda)$，$\Phi$ 光滑 convex-concave、期望形式 | $(\nabla_x\Phi,-\nabla_\lambda\Phi)$ | $\partial f\times\partial g$ | $(\operatorname{prox}_{sf},\operatorname{prox}_{sg})$ | 定理 II；$f=g=0$ 时定理 I | 两个分量的残差；primal-dual gap |
| 4 | $\min_x f(x)+h(x)$ s.t. $Kx-d\in-\mathcal{C}$，$\mathcal{C}$ 闭凸锥 | 同第 3 层 | $\partial f\times N_{\mathcal{C}^*}$ | $(\operatorname{prox}_{sf},P_{\mathcal{C}^*})$ | 定理 II | 第 3 层各量，另加 complementarity $\lvert\langle\lambda_k,Kx_k-d\rangle\rvert$ |

说明：

- 第 0、1 层的算子是 cocoercive 的，已有 Nesterov、FISTA 一类按目标值计 $o(1/k^2)$ 的方法。这两层只用来说明框架退化到 SGD、proximal SGD 的形式，正文里要写明这一点。
- 第 2 层两个分量都带噪声，估计量作用于整个 $F$。Fast RFB 用 $(u_k,v_k)$ 表示 $\partial f(x_k)$、$\partial g(\lambda_k)$ 中的元素；稿件中 $v_k$ 已是估计量，第二个元素改记 $\mu_k$。
- 第 4 层参照 Fast RFB §3.3、Algorithm 4、Theorem 3.4；锥在原文记为 $\mathcal{K}$，这里改记 $\mathcal{C}$ 以区别于线性算子 $K$，并入前检索稿件确认 $\mathcal{C}$ 未被占用。

## 6. 对照表

| 本稿部分 | 参照原文 | 采用的结构或表达 |
|---|---|---|
| 节首目的句 | Fast RFB §3 首段（`fastrfb.txt` l.1061–1065）；Fast FB §3 首段 | "In this section we apply … For the resulting primal-dual full splitting method we formulate the convergence and convergence rate statements that follow from …" |
| 问题与假设 | Fast RFB §3.3（l.1354–1362）；Fast FB (3.1) | 问题式后用一个 where 从句依次列出各对象的假设 |
| Lagrangian 与最优性条件 | Fast RFB (3.6)（l.1363–1376）；Fast FB (3.2) | "system of optimality conditions"、"primal-dual optimal solution"、"Lagrange dual problem" |
| 两个算子 | Fast RFB §3.1（l.1076–1081）；Fast FB (3.3)–(3.4) | 线性耦合放进 $F$（随 Fast RFB）；"each function is evaluated separately" 改写为三类求值方式 |
| 算法框 | Fast RFB Algorithm 4（l.1382–1425） | 逐分量写出 $y_{1,k},y_{2,k},w_{1,k},w_{2,k}$，取 $P_{\mathcal{K}^*}=\operatorname{Id}$ |
| 定理陈述 | Fast RFB Theorem 3.4（l.1428–1455）；稿件 `thm:main` | 分项沿用稿件的 (rates in expectation)、(almost sure $o(1/k)$ rates)、(convergence of the iterates)；a.s. 速率写成 $k\lVert\cdot\rVert\to0$ |
| 证明 | Fast RFB Theorem 3.4 的证明（l.1457–1482） | "Algorithm … is Algorithm … applied to …"；目标值的上下界与取 max |

原文没有而新增的内容：oracle 条件 `eq:pd-oracle` 及其 prototype 句；Lemma `lem:pd-class`；估计量只作用于 $\nabla h$ 的说明；Remark `rem:pd-smooth`。
