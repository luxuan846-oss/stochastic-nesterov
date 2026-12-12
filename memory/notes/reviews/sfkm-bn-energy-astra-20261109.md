**结论：C1、C2、C5、C6 正确；C3、C4、C7 需补充条件或修正系数。** 最终界在补齐步长条件、可积性条件，并将 Step 3 的确定性余项系数改正后成立。按（B.1）和 p.26 的代数推导，Step 3 系数应含因子 \(1/2\)；所给（3.1）抽取文本在该处若按字面读取，则与（B.1）不一致。

**C1：正确。** 在 \(\mathcal E_{\lambda,k+1}\) 中，第一项的向量变为 \(\bar u_{\lambda,k+1}-2(\lambda+k+1)\eta_ke_k\)，第二项的变量变为 \(x_k-x^\star-\eta_ke_k\)，交叉项中则出现 \(\langle Vx_k,-\eta_ke_k\rangle\)。这些线性项的配对向量都对 \(\mathcal F_k\) 可测，因此由 \(\mathbb E_k e_k=0\) 消失。二次项给出

$$
N_k
=
2\left((\lambda+k+1)^2+\lambda(\alpha-1-\lambda)\right)\eta_k^2.
$$

**C2：正确。** BN 在（B.4）中用（2.6）处理的是 \(k\to k+1\) 这一步；之后的（B.5）–（B.12）是能量展开和代数恒等式，没有再用 \(k-1\to k\) 的更新。p.26 的 cocoercivity 计算也只用该步更新和（2.1）在 \(x_k,x_{k-1}\) 处的应用（lines 1498–1527）。给定的无噪声步满足

$$
2(k+\alpha)(\bar x_{k+1}-x_k)
=
2k(x_k-x_{k-1})-\alpha sVx_k-2sk(Vx_k-Vx_{k-1}),
$$

即（2.6）对 \(x_{k+1}\) 换成 \(\bar x_{k+1}\) 后仍成立。因此将能量差中的下一步替换为 \(\bar x_{k+1}\) 合法。

**C3：fixable。** 需要把步长条件写入 Step 2，并区分 Lemma 3.2 和 Proposition 3.3 的作用。令

$$
r=\sqrt{\frac{5\alpha-2}{2(3\alpha-2)}}<1.
$$

Lemma 3.2 只证明（3.4）中的 \(R_k\le0\)，其中包含 \(r\omega_1 k^2\|x_{k+1}-x_k\|^2\)、交叉项和 \(r\omega_4s^2k^2\|Vx_k\|^2\)（（3.3）–（3.4），lines 1607–1615、1731–1736）。Proposition 3.3 将该不等式代回（3.1），从而使这三类项整体非正：留下的 \((1-r)\omega_1\) 和 \((1-r)\omega_4\) 项非正，因为 \(\omega_1,\omega_4\le0\)（lines 461–483）。第一项 \(2(2-\alpha)\lambda s\langle x_k-x^\star,Vx_k\rangle\) 由（2.1）非正；最后的 \(\|\Delta V\|^2\) 项则须由步长条件保证非正。

Lemma 3.2 的判别式证明只依赖 \(\alpha,\lambda,\omega_i\)，不使用（2.6）或迭代序列性质；所以其 \(R_k\le0\) 可逐点用于随机轨迹中的 \((x_k,x_{k-1},\bar x_{k+1})\)。其 \(\lambda\)-区间仍是（3.3）的区间。按 p.26 从（B.1）重算，最后余项应与 \(s-1/\theta\) 同号，故取 \(s\le1/\theta\) 时非正。PART 2 的（3.1）line 369 若按抽取文本字面解析成 \(((\alpha-2)s-1/\theta)/(\alpha-1)\)，则该项并不由 \(s\le1/\theta\) 保证非正；这与下述（B.1）逐项推导不符，应按 p.26 的推导核对该行公式排版。

**C4：fixable，且 \(\lambda\)-区间不变。** p.26 的分解（lines 1502–1519）中，

$$
-2sk(k+\alpha)\langle \bar x_{k+1}-x_k,\Delta V\rangle
=
-2sk^2\langle\Delta x,\Delta V\rangle
+2s^2k^2\|\Delta V\|^2
+\alpha s^2k\langle Vx_k,\Delta V\rangle.
$$

（B.1）中对应交叉项的系数是 \((\alpha-2)/(2(\alpha-1))\) 乘上左侧整体。因此将 cocoercivity 的使用分成 \(1-\tau\) 部分和保留的 \(\tau\) 部分后，确定性余项为

$$
\frac{\alpha-2}{2(\alpha-1)}
\left(s-\frac{1-\tau}{\theta}\right)sk^2\|\Delta V\|^2,
$$

另留下面的项供噪声吸收：

$$
-\tau\frac{\alpha-2}{\alpha-1}sk^2\langle\Delta x,\Delta V\rangle.
$$

PART 1 的确定性余项系数多了因子 \(2\)；但非正条件仍是 \(s\le(1-\tau)/\theta\)。拆分只改变 \(\|\Delta V\|^2\) 余项和保留的内积项，不改变 Lemma 3.2 中的 \(\omega_i\) 或 \(R_k\)，所以（3.3）的 \(\lambda\)-区间不变。

对 \(0\le\lambda\le\alpha-1\)，令 \(A=k+\alpha\)、\(d=\alpha-1-\lambda\)。则

$$
N_k=2\eta_k^2\bigl((A-d)^2+\lambda d\bigr)\le2A^2\eta_k^2\le\frac52c_k^2.
$$

因此用 \(\frac52c_k^2\) 这个较松界，噪声增量的两点部分可由保留项吸收，只要

$$
\frac{5\ell s^2(k+\alpha/2)^2}{b_k}
\le
\tau\frac{\alpha-2}{\alpha-1}sk^2.
$$

当 \(k\ge\alpha\)、\(b_k\ge b_1\) 时，PART 1 给出的 \(s\le 4\tau(\alpha-2)b_1/[45\ell(\alpha-1)]\) 足以保证此条件；若 \(\ell=0\)，该吸收条件自动成立。噪声常数项的精确系数为

$$
\frac{s^2\alpha^2\sigma^2}{b_k}
\frac{(k+\lambda+1)^2+\lambda(\alpha-1-\lambda)}{(k+\alpha)^2}.
$$

括号中的比值不超过 \(1\)，所以 PART 1 的 \(5/4\) 上界成立，且可改进为 \(1\)。

**C5：正确。** 被吸收项和 cocoercivity 耗散都涉及实际迭代点 \(x_k,x_{k-1}\)：\(\Delta x=x_k-x_{k-1}\)，\(\Delta V=Vx_k-Vx_{k-1}\)。\(\bar x_{k+1}\) 只用于确定性能量恒等式和其中的下一步增量，不替代这两个点。

**C6：正确。** 去掉能量平方项后，关于 \(a=x_k-x^\star\) 和 \(w=skVx_{k-1}\) 的矩阵是

$$
\begin{pmatrix}
2\lambda(\alpha-1-\lambda)&c_2\lambda/2\\
c_2\lambda/2&c_3
\end{pmatrix}.
$$

当 \(0<\lambda<(3\alpha-2)/4\) 时正定；Lemma 3.2 的区间满足这个条件。对 \(a\) 取 Schur complement 得到

$$
c_\lambda
=
\frac{\alpha-2}{8(\alpha-1)^2}
\left(3\alpha-2-\frac{(\alpha-2)\lambda}{\alpha-1-\lambda}\right)>0.
$$

因此 \(\mathcal E_{\lambda,k}\ge c_\lambda s^2k^2\|Vx_{k-1}\|^2\)。从 \(k_1\) 累加至 \(K\) 控制的是 \(\mathcal E_{\lambda,K+1}\)，故读出的是 \(\|Vx_K\|^2\)，分母应为 \((K+1)^2\)，PART 1 的下标正确。

**C7：fixable。** 需明确假设 \(\alpha>2\)、\(\theta\)-averaged 的 \(T\) 有固定点、\(b_k\ge b_1\ge1\) 且非递减，并取 \(\lambda\) 在（3.3）的开区间内。对本证明的 \(\tau\)-拆分，还需同时满足

$$
0<s\le\frac{1-\tau}{\theta},
\qquad
s\le\frac{4\tau(\alpha-2)b_1}{45\ell(\alpha-1)}
\quad(\ell>0).
$$

另需 \(\mathbb E\mathcal E_{\lambda,k_1}<\infty\)，例如 \(x_0,x_1\) 有有限二阶矩并满足给定的 oracle 二阶矩条件。常数 batch 下，噪声项为 \(O(\sigma^2/(bK))\)，与题设所说的统计下界尺度相符；这项上界本身不构成 minimax 下界证明。

**总判定：** Step 4 的最终界在上述条件下可证；需要修正 Step 3 的余项系数，明确 \(\tau\)-拆分后的步长条件，并加入初始能量可积性。核心要点是：噪声吸收使用实际点 \(x_k,x_{k-1}\)，而确定性能量推进使用满足（2.6）的 \(\bar x_{k+1}\)。