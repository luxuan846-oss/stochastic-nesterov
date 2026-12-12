You are polishing one paragraph of a mathematical optimization paper (stochastic Krasnoselskii–Mann iterations for a nonexpansive operator T on a Hilbert space; sampled operator T(x;ξ), T(x)=E_ξ T(x;ξ), oracle error M(x;ξ)=T(x;ξ)−T(x)). Target style: SIAM J. Optim. / Math. Program. papers by Boţ, Bravo–Cominetti, Cortild–Peypouquet. Do not search the web; work only on the text below.

Constraints:
- Keep every mathematical formula, label, \citep/\citet key and \hyperref exactly as given. Do not add citations, claims, or symbols.
- Do not strengthen claims. The paragraph must say: SGD uses a growth-type bound (one clause only); the games/VI literature models oracle noise as additive plus multiplicative; we then state (BC) for the fixed-point setting as one condition covering the noise models of this section, with (R) (C=0) and (BV) (B=0) as special cases.
- Plain academic English, active voice, no filler, no "novel"/"crucially"/"notably".
Return: (1) the polished LaTeX paragraph only, in a code block; (2) at most 3 bullet notes on what you changed and why.

Draft:
```latex
While the stochastic-gradient literature bounds the second moment of the stochastic gradient by a constant plus a multiple of the squared gradient norm \citep{bottou2018,khaled2023better}, the literature on games and variational inequalities models the oracle noise as the sum of an additive and a multiplicative component \citep{hsieh2022noregret}. We then state the corresponding condition in the fixed-point setting, with the squared residual $\|x-T(x)\|^2$ in place of the squared operator norm: there exist constants $B,C\ge0$ such that
\begin{equation*}
\E_\xi\bigl[\|M(x;\xi)\|^2\bigr]\le B\,\|x-T(x)\|^2+C\qquad\text{for all }x\in\mathcal{H}. \tag{BC}\label{eq:BC}
\end{equation*}
Condition~\hyperref[eq:BC]{(BC)} gives one framework for the noise models in Table~\ref{tab:skm}: relative noise is the case $C=0$ and bounded variance is the case $B=0$. The noise models are the following special cases of \hyperref[eq:BC]{(BC)}, together with the pointwise condition \hyperref[eq:VS]{(VS)}, ordered roughly from the strongest to the weakest.
```
