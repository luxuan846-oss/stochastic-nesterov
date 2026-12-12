# 任务：核对论文 §2 Problem setting 的参考文献是否充分

下面是一篇优化理论论文（随机单调 inclusion 0∈F+A 的加速算法，Stochastic Fast Reflected Forward–Backward）§2 的 LaTeX 原文，以及当前 .bib 中已有的 citation key。本节目前只引用了 lee2026fixed、trandinh2024vrfkm、nguyentrung2026oms。

请逐句检查 §2，回答：哪些位置需要补参考文献。判断标准是同领域期刊论文（SIAM J. Optim.、Math. Program.、JMLR、FoCM 一类）的惯例：标准定义和记号的出处、假设的先例、术语的来源、"standard" 一类断言的依据、与已有 oracle 模型或下界框架的对应关系。

每条输出：
1. 位置：引用 §2 中的原句（逐字）；
2. 需要引用的原因（一句）；
3. 建议文献：作者、题目、发表处、年份、arXiv ID 或 DOI；若 .bib 已有，写出 key；
4. 该文献中对应的位置（定理、假设、定义或章节编号）。不确定编号时写「编号未核」，不要猜；
5. 必要程度：必须 / 建议 / 可选。

另外列出：现有三处引用是否恰当（被引文献是否确实包含所述内容）；不需要补引用的位置不必列出。只列真实存在的文献，无法确认存在的不要写。不调用 MCP 工具，不修改任何文件。用中文写，术语保留英文。

## .bib 已有的 key
bot2023fast, bravo2024stochastic, yang2026ikm, nguyentrung2025afp, combettes2015stochastic, cortild2026stochastic, bot2026overrelaxation, bot2026fastfb, bot2025fastrfb, park2022exact, trandinh2024vrfkm, trandinh2025vfosa, trandinh2025vapeg, lee2026fixed, alacaoglu2026anytime, foster2019complexity, attouch2026ravine, baillon1977quelques, combettes2015compositions, gao2024polyak, cutkosky2020momentum, mann1953mean, krasnoselskii1955two, davis2016convergence, nguyentrung2026oms, bot2025fastogda, popov1980modification, cutkosky2019momentum, yoon2021accelerated, robbins1971convergence, opial1967weak, pettis1938integration, vantrees1968detection, gill1995applications

## §2 原文
\section{Problem setting}\label{sec:problem-alg-class}

Throughout the paper, $\Hil$ is a real separable Hilbert space with its Borel $\sigma$-algebra, and the constants $L>0$, $\sigma\ge0$, $D>0$, and $L_\Delta\ge0$ are fixed.

\begin{assumption}\label{ass:op}
The operator $F:\Hil\to\Hil$ is monotone and $L$-Lipschitz continuous, the operator $A:\Hil\rightrightarrows\Hil$ is maximally monotone, and $Z:=\zer(F+A)\ne\emptyset$.
\end{assumption}

\begin{assumption}\label{ass:bv}
The oracle $F(\cdot,\cdot):\Hil\times\Xi\to\Hil$ on a probability space $(\Xi,\mathcal{X},\PP_\xi)$ is jointly measurable, with noise $\delta_\xi(z):=F(z,\xi)-F(z)$ satisfying, for all $z\in\Hil$,
\begin{equation*}
 \EE_\xi\bigl[\delta_\xi(z)\bigr]=0,\qquad \EE_\xi\norm{\delta_\xi(z)}^2\le\sigma^2.
\end{equation*}
\end{assumption}

\begin{assumption}\label{ass:mss}
For all $x,y\in\Hil$,
\begin{equation*}
 \EE_\xi\norm{\delta_\xi(x)-\delta_\xi(y)}^2\le L_\Delta^2\norm{x-y}^2.
\end{equation*}
\end{assumption}

Under Assumptions~\ref{ass:op}--\ref{ass:mss}, $\EE_\xi\norm{F(x,\xi)-F(y,\xi)}^2\le\overline{L}^2\norm{x-y}^2$ with $\overline{L}^2:=L^2+L_\Delta^2$; setting $L_\Delta=0$ recovers additive noise.

\begin{definition}\label{def:problem-class-main}
An instance is a tuple $P=(F,A,(\Xi,\mathcal{X},\PP_\xi),F(\cdot,\cdot),z^0)$. The class $\mathcal{P}(L,\sigma,D)$ consists of all instances satisfying Assumptions~\ref{ass:op} and~\ref{ass:bv} with $\norm{z^0-z^\star}\le D$ for some $z^\star\in Z$. The class $\mathcal{P}(L,L_\Delta,\sigma,D)$ further requires Assumption~\ref{ass:mss}.
\end{definition}

Accuracy is measured by the tangent residual $\mathcal{R}(z):=\dist(0,F(z)+A(z))$, which reduces to $\norm{F(z)}$ when $A=0$.

\begin{definition}\label{def:alg-class-main}
Let $b=(b_k)_{k\ge0}$ be a sequence of nonnegative integers with $n_k:=\sum_{j=0}^{k}b_j$, and let $\xi_1,\xi_2,\dots$ be i.i.d.\ with law $\PP_\xi$. An algorithm $\mathsf{A}\in\A(b)$ proceeds in iterations $k=0,1,\dots$ with $\xi_1,\dots,\xi_{n_k}$ available at iteration $k$. It may issue two types of queries:
\begin{enumerate}
 \item[(a)] a stochastic query: choose $x\in\Hil$ and $i\le n_k$, receive $F(x,\xi_i)$;
 \item[(b)] a resolvent query: choose $x\in\Hil$ and $\gamma>0$, receive $J_{\gamma A}(x)$.
\end{enumerate}
Every query and the output $z^k$ are measurable functions of responses received so far and an independent random variable $U$. Each evaluation $F(x,\xi_i)$ counts as one oracle query; resolvent evaluations are not counted.
\end{definition}

Re-querying a stored sample $\xi_i$ at a new point provides same-sample oracle access; same-sample access and Assumption~\ref{ass:mss} are standard in stochastic variance reduction~\cite{lee2026fixed}. A method is \emph{single-loop} if it invokes no nested stochastic solver, and \emph{fixed-query} if its per-iteration query count is uniformly bounded. A formal description of $\A(b)$ is given in Appendix~\ref{app:proof-lower}.

\begin{assumption}\label{ass:sampling}
Let $(b_k)_{k\ge0}$ be positive integers. At every iteration $k\ge0$, a batch $\mathcal{B}_k=(\xi_{k,1},\dots,\xi_{k,b_k})$ of $b_k$ samples is drawn so that $(\xi_{k,j})_{k\ge0,\,1\le j\le b_k}$ is i.i.d.\ with law $\PP_\xi$. We set $\F_k:=\sigma(\mathcal{B}_0,\dots,\mathcal{B}_{k-1})$, $\EE_k[\cdot]:=\EE[\cdot\mid\F_k]$, and
\begin{equation*}
 \widehat{F}_k(z):=\frac{1}{b_k}\sum_{j=1}^{b_k}F(z,\xi_{k,j}),\qquad \delta_k(z):=\widehat{F}_k(z)-F(z).
\end{equation*}
\end{assumption}  

\begin{lemma}\label{lem:batch}
Under Assumptions~\ref{ass:bv} and~\ref{ass:sampling}, for $\F_k$-measurable $x,y$, almost surely $\EE_k[\delta_k(x)]=0$ and $\EE_k\norm{\delta_k(x)}^2\le\sigma^2/b_k$. If Assumption~\ref{ass:mss} also holds, then $\EE_k\norm{\delta_k(x)-\delta_k(y)}^2\le L_\Delta^2\norm{x-y}^2/b_k$.
\end{lemma}

\begin{proof}
Since $\mathcal{B}_k$ is independent of $\F_k$, both bounds follow by conditioning on $\F_k$ and averaging the i.i.d.\ centered vectors $\delta_{\xi_{k,j}}(x)$, respectively $\delta_{\xi_{k,j}}(x)-\delta_{\xi_{k,j}}(y)$, over $j=1,\dots,b_k$.
\end{proof}

\begin{remark}\label{rem:noise-conditions}
Assumptions~\ref{ass:bv} and~\ref{ass:mss} coincide with Assumptions~2.2 and~2.4 of~\cite{lee2026fixed}. Additive noise implies cocoercivity in expectation, $\EE_\xi\norm{\delta_\xi(x)-\delta_\xi(y)}^2\le\ell\ip{F(x)-F(y)}{x-y}$~\cite{trandinh2024vrfkm,nguyentrung2026oms}, which implies Assumption~\ref{ass:mss} with $L_\Delta^2=\ell L$. For linear skew-symmetric $F$, $\ip{F(x)-F(y)}{x-y}=0$, so cocoercivity in expectation reduces to additive noise, whereas Assumption~\ref{ass:mss} allows $L_\Delta>0$.
\end{remark}

