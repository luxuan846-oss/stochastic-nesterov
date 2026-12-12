# SFKM 在 N1 下的单步 Lyapunov 不等式与均方界（2026-10-29）

本笔记推导固定参数 $\alpha\gt2$、$s\in(0,1]$ 的随机 Fast KM（SFKM）在常数方差（N1）下 last iterate 的均方界，拆成 deterministic term 与 stochastic term。确定性部分沿用 Boţ–Nguyen（下称 BN，SIAM J. Numer. Anal. 61(6), 2023；本地 `research/memory/readings/sources/fast_km.pdf`）的能量与恒等式；新增的只有新噪声项、存噪声项和 cocoercivity 缺口。

状态标注：**已证** 指本笔记给出完整推导；**推断** 指只有量级或冻结系数论证。

---

## 0. 设定与记号

- $T:\mathcal H\to\mathcal H$ nonexpansive，$\operatorname{Fix}T\neq\emptyset$，$V:=\mathrm{Id}-T$。$V$ 是 $\tfrac12$-cocoercive 且 2-Lipschitz，$Vx^\star=0$ 对 $x^\star\in\operatorname{Fix}T$。
- Oracle 与采样按 `paper/main.tex` §3：$\widehat T_k(x)=Tx+\delta_k(x)$，$\mathcal F_k=\sigma(\mathcal B_0,\dots,\mathcal B_{k-1})$；对 $\mathcal F_k$-measurable 的 $x$，$\mathbb E[\delta_k(x)\mid\mathcal F_k]=0$，$\mathbb E[\lVert\delta_k(x)\rVert^2\mid\mathcal F_k]\le\sigma^2/b_k$。N1：$b_k\equiv1$。
- 记 $\delta_k:=\delta_k(x_k)$，$\sigma_k^2:=\mathbb E[\lVert\delta_k\rVert^2\mid\mathcal F_k]$，$\widehat V_k:=x_k-\widehat T_k(x_k)=Vx_k-\delta_k$。
- **SFKM**：$x_0,x_1$ 给定，初始化时查询 $\widehat T_0(x_0)$；对 $k\ge1$，BN (2.6) 中把 $V$ 换成 $\widehat V$：

$$
2(k+\alpha)(x_{k+1}-x_k)=2k(x_k-x_{k-1})-\alpha s\widehat V_k-2sk(\widehat V_k-\widehat V_{k-1}).
$$

- $d_k:=x_k-x_{k-1}$，$a_k:=x_k-x^\star$，$h_k:=k(d_k+s\widehat V_{k-1})$。
- 常数：$c_\alpha=\frac{3\alpha-2}{2(\alpha-1)}$，$e_\alpha=\frac{\alpha-2}{2(\alpha-1)}$（$c_\alpha+e_\alpha=2$），$d_{\alpha,\lambda}=\frac{2\lambda(\alpha-1)(3\alpha-2-4\lambda)}{3\alpha-2}$，$\rho_k:=\frac{2k+\alpha}{2(k+\alpha)}\in(0,1)$。
- $\lambda\in(\underline\lambda(\alpha),\bar\lambda(\alpha))$ 取 BN (3.3)。由 (3.3b)，$\bar\lambda(\alpha)\le\frac{3\alpha}{4}-\frac12$，故 $0\lt\lambda\lt\frac{3\alpha-2}{4}$，$d_{\alpha,\lambda}\gt0$。$k(\lambda)$ 为 BN Lemma 3.2 给出的整数；其证明只用系数条件与 Lemma A.4（BN p.27–28），所以 $k(\lambda)$ 只依赖 $\alpha,\lambda$，且结论对任意一对向量成立。

---

## 1. Lyapunov 函数（已证）

$$
\mathcal E_{\lambda,k}:=c_\alpha\lVert h_k\rVert^2+e_\alpha k^2\lVert d_k\rVert^2+2\lambda(\alpha-1)\lVert a_k\rVert^2+4\lambda\langle a_k,h_k\rangle .
$$

**Lemma 1.** (i) $\mathcal E_{\lambda,k}$ 等于 BN 第 6 页的 $\mathcal E_{\lambda,k}$ 把 $(\mathrm{Id}-T)(x_{k-1})$ 换成 $\widehat V_{k-1}$ 所得；它是 $\mathcal F_k$-measurable。
(ii) 三平方形式：

$$
\mathcal E_{\lambda,k}=c_\alpha\left\lVert h_k+\tfrac{2\lambda}{c_\alpha}a_k\right\rVert^2+d_{\alpha,\lambda}\lVert a_k\rVert^2+e_\alpha k^2\lVert d_k\rVert^2 .
$$

(iii) 残差控制：$sk\lVert\widehat V_{k-1}\rVert\le C_{\alpha,\lambda}\sqrt{\mathcal E_{\lambda,k}}$，$C_{\alpha,\lambda}:=c_\alpha^{-1/2}+\frac{2\lambda}{c_\alpha}d_{\alpha,\lambda}^{-1/2}+e_\alpha^{-1/2}$。

*证明.* (i) 记 $w=kd_k$，$g=sk\widehat V_{k-1}$。展开 BN 的定义：

$$
\tfrac12\lVert2\lambda a+2w+c_\alpha g\rVert^2+2\lambda(\alpha-1-\lambda)\lVert a\rVert^2+\tfrac{(\alpha-2)\lambda}{\alpha-1}\langle a,g\rangle+\tfrac{(\alpha-2)(3\alpha-2)}{8(\alpha-1)^2}\lVert g\rVert^2
$$

$=2\lambda(\alpha-1)\lVert a\rVert^2+4\lambda\langle a,w+g\rangle+2\lVert w\rVert^2+2c_\alpha\langle w,g\rangle+c_\alpha\lVert g\rVert^2$，用到 $2\lambda c_\alpha+\frac{(\alpha-2)\lambda}{\alpha-1}=4\lambda$ 与 $\frac{c_\alpha^2}{2}+\frac{(\alpha-2)(3\alpha-2)}{8(\alpha-1)^2}=c_\alpha$。再以 $h=w+g$ 代入：$2\lVert w\rVert^2+2c_\alpha\langle w,h-w\rangle+c_\alpha\lVert h-w\rVert^2=c_\alpha\lVert h\rVert^2+(2-c_\alpha)\lVert w\rVert^2$，$2-c_\alpha=e_\alpha$。
(ii) 配方：$c_\alpha\lVert h+\frac{2\lambda}{c_\alpha}a\rVert^2=c_\alpha\lVert h\rVert^2+4\lambda\langle a,h\rangle+\frac{4\lambda^2}{c_\alpha}\lVert a\rVert^2$，且 $2\lambda(\alpha-1)-\frac{4\lambda^2}{c_\alpha}=d_{\alpha,\lambda}$。
(iii) $sk\widehat V_{k-1}=h_k-kd_k=\left(h_k+\frac{2\lambda}{c_\alpha}a_k\right)-\frac{2\lambda}{c_\alpha}a_k-kd_k$，三项各自被 (ii) 中对应平方项控制。∎

---

## 2. 递推与噪声注入（已证）

**Lemma 2.** 对 $k\ge1$：

$$
(k+\alpha)d_{k+1}=h_k-\left(k+\tfrac\alpha2\right)s\widehat V_k,\qquad h_{k+1}=\frac{k+1}{k+\alpha}\left(h_k+\tfrac\alpha2s\widehat V_k\right).
$$

因此 $x_{k+1}=\tilde x_{k+1}+s\rho_k\delta_k$，其中 $\tilde x_{k+1}:=\mathbb E[x_{k+1}\mid\mathcal F_k]$ 由同一递推以 $Vx_k$ 代替 $\widehat V_k$ 给出，是 $\mathcal F_k$-measurable。特别地，对 $k\ge2$，

$$
d_k=d_k^0+s\rho_{k-1}\delta_{k-1},\qquad d_k^0:=\tilde x_k-x_{k-1}\ \text{为 }\mathcal F_{k-1}\text{-measurable}.
$$

*证明.* 更新式右端为 $2k(d_k+s\widehat V_{k-1})-(2k+\alpha)s\widehat V_k=2h_k-(2k+\alpha)s\widehat V_k$，得第一式。第二式：$h_{k+1}=(k+1)(d_{k+1}+s\widehat V_k)=\frac{k+1}{k+\alpha}\left(h_k-(k+\frac\alpha2)s\widehat V_k+(k+\alpha)s\widehat V_k\right)$。也可由 BN (2.4)–(2.5) 的一阶变量 $u_k=2(\alpha-1)x_k+2h_k$ 满足 $u_{k+1}-u_k=(2-\alpha)s\widehat V_k$ 核对。$\delta_k$ 在 $d_{k+1}$ 中的系数为 $\frac{(k+\alpha/2)s}{k+\alpha}=s\rho_k$。$k=1$ 时 $d_1=x_1-x_0$ 为确定量，故 $d_k$ 的分解只对 $k\ge2$ 写。∎

---

## 3. 新噪声项：精确等式（已证）

**Lemma 3.** 对 $k\ge1$，

$$
\mathbb E[\mathcal E_{\lambda,k+1}\mid\mathcal F_k]=\mathcal E_{\lambda,k+1}\big|_{\widehat V_k\to Vx_k}+\kappa_k\sigma_k^2,
$$

$$
\kappa_k=c_\alpha\left(\beta^h_k+\tfrac{2\lambda}{c_\alpha}\beta^d_k\right)^2+\left(d_{\alpha,\lambda}+e_\alpha(k+1)^2\right)(\beta^d_k)^2,\qquad\beta^h_k=\frac{\alpha s(k+1)}{2(k+\alpha)},\quad\beta^d_k=-s\rho_k .
$$

并且 $\kappa_k\le e_\alpha s^2(k+1)^2\rho_k^2+s^2K_1$，$K_1:=c_\alpha\max\{\frac\alpha2,\frac{2\lambda}{c_\alpha}\}^2+d_{\alpha,\lambda}$。

*证明.* 由 Lemma 2，$h_{k+1}$、$d_{k+1}$、$a_{k+1}=a_k+d_{k+1}$ 都是 $\widehat V_k$ 的仿射函数：$\widehat V_k$ 在 $h_{k+1}$ 中的系数为 $\beta^h_k$，在 $d_{k+1}$ 与 $a_{k+1}$ 中的系数为 $\beta^d_k$，其余部分 $\mathcal F_k$-measurable。把 Lemma 1(ii) 用于 $k+1$，三个平方项中 $\widehat V_k$ 的系数分别为 $\beta^h_k+\frac{2\lambda}{c_\alpha}\beta^d_k$、$\beta^d_k$、$(k+1)\beta^d_k$，故 $\mathcal E_{\lambda,k+1}$ 是 $\widehat V_k$ 的二次多项式，二次项为 $\kappa_k\lVert\widehat V_k\rVert^2$。代入 $\widehat V_k=Vx_k-\delta_k$ 并取条件期望，一次项因 $\mathbb E[\delta_k\mid\mathcal F_k]=0$ 消失，二次项给出 $\kappa_k\sigma_k^2$。上界：$\beta^h_k\in(0,\frac{\alpha s}{2}]$，$\frac{2\lambda}{c_\alpha}\beta^d_k\in[-\frac{2\lambda s}{c_\alpha},0)$，二者异号，和的绝对值不超过 $s\max\{\frac\alpha2,\frac{2\lambda}{c_\alpha}\}$；$(\beta^d_k)^2=s^2\rho_k^2\le s^2$。∎

---

## 4. 从带噪声状态走一步确定性步（已证）

记 $u_k:=Vx_k-\widehat V_{k-1}$，以及

$$
\Phi_k:=2(2-\alpha)\lambda s\langle a_k,Vx_k\rangle+\omega_1k\lVert\tilde x_{k+1}-x_k\rVert^2+s(\omega_2k+\omega_3)\langle\tilde x_{k+1}-x_k,Vx_k\rangle+\omega_4s^2k\lVert Vx_k\rVert^2,
$$

$\omega_1,\dots,\omega_4$ 取自 BN (3.2)。

**Lemma 4.** 对 $k\ge1$，

$$
\mathcal E_{\lambda,k+1}\big|_{\widehat V_k\to Vx_k}-\mathcal E_{\lambda,k}\le\Phi_k+e_\alpha k^2\left(s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle\right),
$$

且对 $k\ge k(\lambda)$ 有 $\Phi_k\le0$。

*证明.* 左端是从状态 $(x_{k-1},x_k)$、以 $p:=\widehat V_{k-1}$ 占据 BN 中 $(\mathrm{Id}-T)(x_{k-1})$ 的位置、以 $v:=Vx_k$ 占据 $(\mathrm{Id}-T)(x_k)$ 的位置、按 BN (2.6) 走到 $\tilde x_{k+1}$ 的能量差。BN 的 (B.1)（p.22）只用到 (2.6)，对任意满足 (2.6) 的 $(x_{k-1},x_k,x_{k+1},p,v)$ 成立。

BN p.26 的处理中，除 cocoercivity 外都是代数：由 (2.6)，$(k+\alpha)(\tilde x_{k+1}-x_k)=kd_k-sku_k-\frac\alpha2sv$，故

$$
-2sk(k+\alpha)\langle\tilde x_{k+1}-x_k,u_k\rangle=-2sk^2\langle d_k,u_k\rangle+2s^2k^2\lVert u_k\rVert^2+\alpha s^2k\langle v,u_k\rangle,
$$

且 $\langle v,u_k\rangle=\frac12(\lVert v\rVert^2+\lVert u_k\rVert^2-\lVert p\rVert^2)$。把它乘以 $e_\alpha$ 代入 (B.1)，并与 (B.1) 末项 $\frac{2-\alpha}{4(\alpha-1)}s^2k(2k+\alpha)\lVert u_k\rVert^2=-\frac{e_\alpha}{2}s^2k(2k+\alpha)\lVert u_k\rVert^2$、左端修正项 $\frac{e_\alpha\alpha}{2}s^2\left((k+1)\lVert v\rVert^2-k\lVert p\rVert^2\right)$ 合并：$\lVert u_k\rVert^2$ 的系数为 $e_\alpha(2s^2k^2+\frac{\alpha}{2}s^2k)-e_\alpha s^2k^2-\frac{e_\alpha\alpha}{2}s^2k=e_\alpha s^2k^2$，$\lVert v\rVert^2$ 余下 $-\frac{e_\alpha\alpha}{2}s^2\le0$（舍去），$\lVert p\rVert^2$ 相消。其余项与 BN 从 (B.1) 得到 (3.1) 的步骤相同（用 $2(2-\alpha)\lambda s\langle\tilde x_{k+1}-x^\star,v\rangle=2(2-\alpha)\lambda s\langle\tilde x_{k+1}-x_k,v\rangle+2(2-\alpha)\lambda s\langle a_k,v\rangle$ 与 $\lambda+1-\alpha\le0$、$2\alpha^2+\alpha-2\gt0$），给出 $\Phi_k$。BN 在这里对 $-2sk^2\langle d_k,u_k\rangle$ 用了 cocoercivity；我们保留它，得到所述不等式。

$\Phi_k\le0$：BN Lemma 3.2 对 $k\ge k(\lambda)$ 给出 $s(\omega_2k+\omega_3)\langle\tilde x_{k+1}-x_k,v\rangle\le-\theta_\alpha\left(\omega_1k\lVert\tilde x_{k+1}-x_k\rVert^2+\omega_4s^2k\lVert v\rVert^2\right)$，$\theta_\alpha=\sqrt{\frac{5\alpha-2}{2(3\alpha-2)}}\lt1$（因 $\alpha\gt2$），这是对任意向量对成立的系数条件。于是 $\Phi_k\le2(2-\alpha)\lambda s\langle a_k,v\rangle+(1-\theta_\alpha)(\omega_1k\lVert\cdot\rVert^2+\omega_4s^2k\lVert v\rVert^2)\le0$，用到 $\omega_1,\omega_4\le0$ 与 $\langle a_k,Vx_k\rangle\ge\frac12\lVert Vx_k\rVert^2\ge0$。∎

**Remark 4.1（与 BN 印刷系数的差异）.** 确定性情形 $p=Vx_{k-1}$ 时，由 cocoercivity $\langle d_k,u_k\rangle\ge\frac12\lVert u_k\rVert^2$，Lemma 4 的末项不超过 $-e_\alpha s(1-s)k^2\lVert u_k\rVert^2$。BN (3.1) 印的系数是 $\frac{1}{\alpha-1}(\alpha-2)(s-\frac1\theta)sk^2=2e_\alpha s(s-1)k^2$（$\theta=1$），是上式的两倍。我们由 (B.1) 与 p.26 两处原式独立合并，并在 $(a,h,v)$ 变量下直接展开 $\mathcal E_{\lambda,k+1}-\mathcal E_{\lambda,k}$ 核对了 $k^2$ 阶，均得 $e_\alpha$。BN 只用到该项的符号，结论不受影响。Codex 审查（2026-10-29）独立确认：系数应为 $e_\alpha s(s-\frac1\theta)k^2$，BN 印出的 (3.1) 多了因子 2，应视为排印错误；修正后的系数仍非正，BN 的符号论证不变。

---

## 5. 存噪声项（已证）

$u_k=W_k+\delta_{k-1}$，$W_k:=Vx_k-Vx_{k-1}$。

**Lemma 5.** 对 $k\ge2$，记 $\sigma_{k-1}^2=\mathbb E[\lVert\delta_{k-1}\rVert^2\mid\mathcal F_{k-1}]$。

(a) 若 $s\in(0,1)$：

$$
\mathbb E\left[s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle\,\middle|\,\mathcal F_{k-1}\right]\le s^2\left(\frac{1}{1-s}-2\rho_{k-1}\right)\sigma_{k-1}^2 .
$$

(b) 若 $s\in(0,1]$：

$$
\mathbb E\left[s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle\,\middle|\,\mathcal F_{k-1}\right]\le s^2\left(1+(4s-2)\rho_{k-1}\right)\sigma_{k-1}^2 .
$$

*证明.* 写 $\delta':=\delta_{k-1}$。展开并对真值用 cocoercivity $2s\langle d_k,W_k\rangle\ge s\lVert W_k\rVert^2$：

$$
s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle\le-s(1-s)\lVert W_k\rVert^2+2s^2\langle W_k,\delta'\rangle+s^2\lVert\delta'\rVert^2-2s\langle d_k,\delta'\rangle .
$$

由 Lemma 2，$\mathbb E[\langle d_k,\delta'\rangle\mid\mathcal F_{k-1}]=s\rho_{k-1}\sigma_{k-1}^2$。

(a) 以 $W_k=u_k-\delta'$ 改写前两项：$-s(1-s)\lVert W_k\rVert^2+2s^2\langle W_k,\delta'\rangle+s^2\lVert\delta'\rVert^2$ 等价地等于 $-s(1-s)\lVert u_k\rVert^2+2s\langle u_k,\delta'\rangle-s\lVert\delta'\rVert^2$，再用 $-s(1-s)\lVert u\rVert^2+2s\langle u,\delta'\rangle\le\frac{s}{1-s}\lVert\delta'\rVert^2$，得到 $\frac{s^2}{1-s}\lVert\delta'\rVert^2-2s\langle d_k,\delta'\rangle$，取条件期望。

(b) 舍去 $-s(1-s)\lVert W_k\rVert^2\le0$。写 $W_k=W_k^0+\Xi_k$，$W_k^0:=V\tilde x_k-Vx_{k-1}$（$\mathcal F_{k-1}$-measurable），$\Xi_k:=Vx_k-V\tilde x_k$。$\mathbb E[\langle W_k^0,\delta'\rangle\mid\mathcal F_{k-1}]=0$；$V$ 为 2-Lipschitz 且 $x_k-\tilde x_k=s\rho_{k-1}\delta'$，故 $\langle\Xi_k,\delta'\rangle\le2s\rho_{k-1}\lVert\delta'\rVert^2$。合并：$4s^3\rho_{k-1}+s^2-2s^2\rho_{k-1}$。∎

---

## 6. 主定理：N1 下的均方界（已证）

**Theorem 6.** 设 N1（$\sigma_k^2\le\sigma^2$），$\alpha\gt2$，$s\in(0,1]$，$\lambda\in(\underline\lambda(\alpha),\bar\lambda(\alpha))$，$k_0:=\max\{k(\lambda),2\}$。令

$$
m(s):=\begin{cases}\frac{s}{1-s},&0\lt s\lt\frac34,\\ 4s,&\frac34\le s\le1,\end{cases}\qquad M(s):=\begin{cases}\frac{1}{1-s},&0\lt s\lt\frac34,\\ 3,&\frac34\le s\le1.\end{cases}
$$

（$m(s)=\min\{\frac{s}{1-s},4s\}$，两者在 $s=\frac34$ 相等；$s\lt\frac34$ 时全程用 Lemma 5(a)，$s\ge\frac34$ 时全程用 Lemma 5(b)。）

则对所有 $K\ge k_0+1$，

$$
\mathbb E\lVert\widehat V_{K-1}\rVert^2\le\frac{C_{\alpha,\lambda}^2\,\mathbb E\mathcal E_{\lambda,k_0}}{s^2K^2}+C_{\alpha,\lambda}^2\sigma^2\left[\frac{e_\alpha m(s)}{3}K+e_\alpha+\frac{e_\alpha\alpha^2/4+K_1}{K}+\frac{K_1+e_\alpha k_0^2M(s)}{K^2}\right],
$$

且 $\mathbb E\lVert x_{K-1}-Tx_{K-1}\rVert^2\le2\,\mathbb E\lVert\widehat V_{K-1}\rVert^2+2\sigma^2$。

*证明.* 由 Lemma 3、4，对 $k\ge k_0$：$\mathbb E[\mathcal E_{\lambda,k+1}\mid\mathcal F_k]-\mathcal E_{\lambda,k}\le e_\alpha k^2(s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle)+\kappa_k\sigma_k^2$。取全期望并用 Lemma 5（$s\lt\frac34$ 时统一用 (a)，$s\ge\frac34$ 时统一用 (b)），记相应系数 $\mu_k:=e_\alpha k^2s^2(\frac{1}{1-s}-2\rho_{k-1})$ 或 $e_\alpha k^2s^2(1+(4s-2)\rho_{k-1})$：

$$
\mathbb E\mathcal E_{\lambda,k+1}-\mathbb E\mathcal E_{\lambda,k}\le\kappa_k\mathbb E\sigma_k^2+\mu_k\mathbb E\sigma_{k-1}^2 .
$$

从 $k_0$ 累加到 $K-1$ 并按 $\sigma_k^2$ 重新分组：

$$
\mathbb E\mathcal E_{\lambda,K}\le\mathbb E\mathcal E_{\lambda,k_0}+\mu_{k_0}\mathbb E\sigma_{k_0-1}^2+\sum_{k=k_0}^{K-2}(\kappa_k+\mu_{k+1})\mathbb E\sigma_k^2+\kappa_{K-1}\mathbb E\sigma_{K-1}^2 .
$$

由 $\rho_k$ 的定义，$\mu_{k+1}$ 中出现的正是 $\rho_k$。用 Lemma 3 的上界：

- (a) 版：$\kappa_k+\mu_{k+1}\le e_\alpha s^2(k+1)^2\left[\rho_k^2-2\rho_k+\frac1{1-s}\right]+s^2K_1=e_\alpha s^2(k+1)^2\left[(1-\rho_k)^2+\frac{s}{1-s}\right]+s^2K_1$；
- (b) 版：$\kappa_k+\mu_{k+1}\le e_\alpha s^2(k+1)^2\left[(1-\rho_k)^2+4s\rho_k\right]+s^2K_1\le e_\alpha s^2(k+1)^2\left[(1-\rho_k)^2+4s\right]+s^2K_1$。

又 $(k+1)(1-\rho_k)=\frac{\alpha(k+1)}{2(k+\alpha)}\le\frac\alpha2$。故 $\kappa_k+\mu_{k+1}\le\omega_k:=e_\alpha s^2\left[m(s)(k+1)^2+\frac{\alpha^2}{4}\right]+s^2K_1$，且 $\omega_k\ge0$，于是 $(\kappa_k+\mu_{k+1})\mathbb E\sigma_k^2\le\omega_k\sigma^2$。边界项：$\mu_{k_0}\mathbb E\sigma_{k_0-1}^2\le e_\alpha s^2k_0^2M(s)\sigma^2$；$\kappa_{K-1}\le e_\alpha s^2K^2+s^2K_1$。再用 $\sum_{j=1}^{K-1}j^2\le K^3/3$：

$$
\mathbb E\mathcal E_{\lambda,K}\le\mathbb E\mathcal E_{\lambda,k_0}+s^2\sigma^2\left[\frac{e_\alpha m(s)}{3}K^3+e_\alpha K^2+\left(\frac{e_\alpha\alpha^2}{4}+K_1\right)K+K_1+e_\alpha k_0^2M(s)\right].
$$

最后由 Lemma 1(iii)，$\mathbb E\lVert\widehat V_{K-1}\rVert^2\le C_{\alpha,\lambda}^2\mathbb E\mathcal E_{\lambda,K}/(s^2K^2)$。残差：$Vx_{K-1}=\widehat V_{K-1}+\delta_{K-1}$。∎

**读法.** 均方根形式：

$$
\left(\mathbb E\lVert\widehat V_{K-1}\rVert^2\right)^{1/2}\le\underbrace{\frac{C_{\alpha,\lambda}\sqrt{\mathbb E\mathcal E_{\lambda,k_0}}}{sK}}_{\text{deterministic}}+\underbrace{C_{\alpha,\lambda}\sigma\sqrt{\tfrac{e_\alpha m(s)}{3}K+O(1)}}_{\text{stochastic}} .
$$

净噪声权重 $\omega_k\asymp e_\alpha s^2m(s)k^2$，stochastic term 随 $K$ 增长，量级 $\sigma\sqrt{m(s)K}$。

---

## 7. 推论：N2（已证）

**Corollary 7.** 若 $b_k\ge\underline b\,k^q$（$k\ge1$）且 $q\gt3$，则 $\sup_K\mathbb E\mathcal E_{\lambda,K}\lt\infty$，从而

$$
\mathbb E\lVert x_{K}-Tx_{K}\rVert^2=O(1/K^2).
$$

*证明.* 记 $\mu_k^+:=\max\{\mu_k,0\}$。同 Theorem 6 的累加，但不重新分组：$\mathbb E\mathcal E_{\lambda,K}\le\mathbb E\mathcal E_{\lambda,k_0}+\sum_k(\kappa_k\sigma^2/b_k+\mu_k^+\sigma^2/b_{k-1})$，被加项为 $O(k^{2-q})$，$q\gt3$ 时可和。残差：$\mathbb E\lVert Vx_K\rVert^2\le2\mathbb E\lVert\widehat V_K\rVert^2+2\sigma^2/b_K$。∎

$q\gt3$ 与 VAPEG（$b_k\asymp k^{3+\nu}$）、AFP（$k^{3+\omega}$）在加速方法中给出的 batch 门槛同阶。

---

## 8. $s=1$ 时增长是真实的（已证）

**Proposition 8.** 取 $T=-\mathrm{Id}$（$\operatorname{Fix}T=\{0\}$），$s=1$，$\alpha\gt2$，$\delta_k$ 独立、均值零、$\mathbb E\lVert\delta_k\rVert^2=\sigma^2$。则

$$
\liminf_{k\to\infty}\frac{\mathbb E\lVert x_k-Tx_k\rVert^2}{k}\ge\frac{2\sigma^2}{\alpha+1}.
$$

*证明.* $\widehat T_j=-x_j+\delta_j$ 代入 BN (2.8) 的随机形式，$x_k$ 的系数为 $\frac{k}{k+\alpha}-\frac{k}{k+\alpha}=0$，得

$$
x_{k+1}=\frac{k}{k+\alpha}x_{k-1}+\rho_k\delta_k-\frac{k}{k+\alpha}\delta_{k-1}.
$$

令 $z_{j}:=x_{j}-\rho_{j-1}\delta_{j-1}$（$j\ge2$），则 $z_{k+1}=\frac{k}{k+\alpha}\left(z_{k-1}+\rho_{k-2}\delta_{k-2}-\delta_{k-1}\right)$（$k\ge3$）。新息 $\rho_{k-2}\delta_{k-2}-\delta_{k-1}$ 与 $z_{k-1}$ 独立，方差 $\ge\sigma^2$。记 $v_k=\mathbb E\lVert z_k\rVert^2$，则 $v_{k+1}\ge\left(\frac{k}{k+\alpha}\right)^2(v_{k-1}+\sigma^2)$。用 $\frac{i}{i+\alpha}\ge e^{-\alpha/i}$ 沿同奇偶链展开：对 $j_0\le j\le k$ 同奇偶，$\prod_{i\in\{j,j+2,\dots,k\}}\left(\frac{i}{i+\alpha}\right)^2\ge e^{-2\alpha/j_0}\left(\frac{j}{k}\right)^{\alpha}$（因 $\sum_{i=j,j+2,\dots,k}\frac1i\le\frac1{j}+\frac12\ln\frac kj$）。故 $v_{k+1}\ge\sigma^2e^{-2\alpha/j_0}\sum_{j}(j/k)^\alpha$，和取 $j_0\le j\le k$ 同奇偶，$\ge\sigma^2e^{-2\alpha/j_0}\left(\frac{k}{2(\alpha+1)}-O(j_0)\right)$。取 $j_0=\lfloor\sqrt k\rfloor$ 得 $\liminf v_k/k\ge\frac{\sigma^2}{2(\alpha+1)}$。又 $x_k=z_k+\rho_{k-1}\delta_{k-1}$ 且两者独立，$\lVert x_k-Tx_k\rVert^2=4\lVert x_k\rVert^2$，$\mathbb E\lVert x_k\rVert^2\ge v_k$。∎

因此当 $\sigma\gt0$、$s=1$ 时，Theorem 6 的 $K$ 增长在阶上不可改进：均方残差确实线性增长，RMS 残差为 $\Theta(\sigma\sqrt K)$ 量级。

---

## 9. $s\lt1$：增长多半来自分析（推断）

同一例子 $T=-\mathrm{Id}$、$s\in(0,1)$ 时，齐次部分为 $x_{k+1}=(1-s\varrho_k)x_k+(1-2s)(1-\varrho_k)d_k$，$\varrho_k=\frac{\alpha}{k+\alpha}$；冻结系数的特征根为 $1$ 与 $1-2s$，$\lvert1-2s\rvert\lt1$。噪声输入为 $s(1-\frac{\varrho_k}{2})\delta_k-s(1-\varrho_k)\delta_{k-1}$，其差分结构在根 1 处近似抵消，快模态被几何阻尼。由此推断 $\mathbb E\lVert x_k\rVert^2=O\left(\frac{s\sigma^2}{1-s}\right)$，有界。若成立，Theorem 6 在 $s\lt1$ 时的 $K$ 增长来自单步能量记账，算法本身并不发散。**未严格证明**：冻结系数的特征根不能推出非自治递推的稳定性，需要另给非自治稳定性或 Lyapunov 论证（Codex 审查意见）。

**含义.** 单步 BN 能量把每步噪声按 $k^2$ 记入能量，而 $s\lt1$ 时噪声在相邻两步之间的抵消（快模态 $1-2s$ 的阻尼）不在单步不等式中出现。下一步：在 Lemma 4 的基础上改用待定系数的能量（例如加入 $\langle d_k,\delta_{k-1}\rangle$ 型修正项或两步能量），检验 $s\lt1$ 时能否把 $\omega_k$ 降到 $O(k)$。（2026-10-30 的推进见第二部分：改用预测能量与三点分解，光滑 $T$ 下注入降到 $s^4k^2$。）

---

## 10. 给审稿者的核对清单

1. Lemma 1(i) 的展开与 BN 第 6 页能量一致。
2. Lemma 2 的递推由 BN (2.6) 得到，噪声系数 $s\rho_k$。
3. Lemma 3：$\kappa_k$ 是二次项系数；条件期望消去一次项的理由。
4. Lemma 4：(B.1) 对替换 $(p,v)$ 仍成立的理由；$\lVert u_k\rVert^2$ 系数 $e_\alpha s^2k^2$ 的合并；Remark 4.1 与 BN (3.1) 印刷系数的差异；$\Phi_k\le0$ 的论证（BN Lemma 3.2 是否确为对任意向量成立的系数条件）。
5. Lemma 5：(a) 中 $W_k=u_k-\delta'$ 的改写与 Young 不等式；(b) 中 $\langle\Xi_k,\delta'\rangle$ 的界；$\mathbb E\langle d_k,\delta'\rangle=s\rho_{k-1}\sigma_{k-1}^2$ 的可测性条件。
6. Theorem 6：重新分组时 $\mu_{k+1}$ 用到的是 $\rho_k$；$\omega_k\ge0$ 的使用；常数与边界项。
7. Proposition 8：递推、独立性与 $\liminf$ 下界。

---

## 11. 审查记录

2026-10-29，Codex（gpt-6-astra，x1api provider，reasoning effort high，只读，无数值实验），报告见 `notes/reviews/sfkm-n1-bound-codex-review.md`。结论：Lemma 1–5 正确；Theorem 6 在明确 $s=\frac34$ 处 $M(s)$ 的取值后正确；Corollary 7 在定义 $\mu_k^+$ 后正确；Proposition 8 正确；Remark 4.1 的系数正确，BN (3.1) 为因子 2 的排印错误；Section 9 仍为推断。以上修改已并入本笔记。

---

# 第二部分（2026-10-30 新增）：精确残差、一般 $T$ 与光滑 $T$

本部分沿用第一部分的记号与 Lemma 1–5。新增两点：(1) 用"预测能量"直接控制真实残差 $\lVert Vx_{K-1}\rVert$，去掉 Theorem 6 中的 $\sigma^2$ 底；(2) 三点分解把存噪声项拆成二阶项与一个偏差项，光滑 $T$ 时偏差为二阶，噪声注入降到 $s^4k^2$。

---

## 12. 预测能量（已证）

对 $k\ge1$，定义

$$
P_{k+1}:=\mathcal E_{\lambda,k+1}\big|_{\widehat V_k\to Vx_k},
$$

即 BN 能量在状态 $(\tilde x_{k+1},x_k,Vx_k)$ 上的值：三平方形式中取 $a=\tilde x_{k+1}-x^\star$，$d=\tilde x_{k+1}-x_k$，$h=(k+1)(\tilde x_{k+1}-x_k+sVx_k)$。$P_{k+1}$ 为 $\mathcal F_k$-measurable。记 $d_k^0:=\tilde x_k-x_{k-1}$，$\rho':=\rho_{k-1}$，$\sigma'^2:=\sigma_{k-1}^2$，$Q_k:=s^2\lVert u_k\rVert^2-2s\langle d_k,u_k\rangle$。

**Lemma 9.** 对 $k\ge2$：

(i) $\mathbb E[\mathcal E_{\lambda,k}\mid\mathcal F_{k-1}]=P_k+\kappa_{k-1}\sigma'^2$；

(ii) $sk\lVert Vx_{k-1}\rVert\le C_{\alpha,\lambda}\sqrt{P_k}$，且 $P_k\ge e_\alpha k^2\lVert d_k^0\rVert^2$；

(iii) 若 $k\ge k(\lambda)$，则 $\mathbb E[P_{k+1}\mid\mathcal F_{k-1}]\le P_k+\kappa_{k-1}\sigma'^2+e_\alpha k^2\,\mathbb E[Q_k\mid\mathcal F_{k-1}]$。

*证明.* (i) 即 Lemma 3 取下标 $k-1$。(ii) 对状态 $(\tilde x_k,x_{k-1},Vx_{k-1})$ 用 Lemma 1(ii)：$P_k$ 是三个非负平方项之和（$d_{\alpha,\lambda}\gt0$，$e_\alpha\gt0$），故 $P_k\ge0$，且每一项不超过 $P_k$；第三项即 $e_\alpha k^2\lVert d_k^0\rVert^2$。再按 Lemma 1(iii) 对三个分量用三角不等式，得 $sk\lVert Vx_{k-1}\rVert\le C_{\alpha,\lambda}\sqrt{P_k}$。(iii) 对 $k\ge k(\lambda)$，Lemma 4 与 $\Phi_k\le0$（逐路径）给出 $P_{k+1}\le\mathcal E_{\lambda,k}+e_\alpha k^2Q_k$ 逐路径成立；两端可积，对 $\mathcal F_{k-1}$ 取条件期望并用 (i)。∎

**Lemma 10（初始段）.** 设 $x^\star$ 为 $x_0$ 在 $\operatorname{Fix}T$ 上的投影，$D=\lVert x_0-x^\star\rVert$。对固定的 $k_0$，存在只依赖 $\alpha,\lambda,k_0$ 的 $C_0$，使对所有 $s\in(0,1]$：$\mathbb EP_{k_0}\le C_0\left(D^2+\lVert x_1-x_0\rVert^2+\sigma^2\right)$。

*证明.* 减去 $x^\star=Tx^\star$：

$$
x_{k+1}-x^\star=\Bigl(1-\tfrac{s\alpha}{2(k+\alpha)}\Bigr)(x_k-x^\star)+\tfrac{(1-s)k}{k+\alpha}(x_k-x_{k-1})+\tfrac{s\alpha}{2(k+\alpha)}\bigl(\widehat T_k(x_k)-x^\star\bigr)+\tfrac{sk}{k+\alpha}\bigl(\widehat T_k(x_k)-\widehat T_{k-1}(x_{k-1})\bigr),
$$

$s\in(0,1]$ 时四个系数的绝对值依次不超过 $1,1,\frac12,1$，与 $s$ 无关；又 $\lVert\widehat T_j(x_j)-x^\star\rVert\le\lVert x_j-x^\star\rVert+\lVert\delta_j\rVert$。故 $\lVert x_{k+1}-x^\star\rVert\le\frac72\lVert x_k-x^\star\rVert+2\lVert x_{k-1}-x^\star\rVert+\frac32\lVert\delta_k\rVert+\lVert\delta_{k-1}\rVert\le4\left(\lVert x_k-x^\star\rVert+\lVert x_{k-1}-x^\star\rVert+\lVert\delta_k\rVert+\lVert\delta_{k-1}\rVert\right)$，归纳得 $\mathbb E\lVert x_k-x^\star\rVert^2$（$k\le k_0$）被 $D^2+\lVert x_1-x_0\rVert^2+\sigma^2$ 的常数倍控制；$\tilde x_{k_0}$ 同理。$P_{k_0}$ 是 $(\tilde x_{k_0}-x^\star,\tilde x_{k_0}-x_{k_0-1},k_0sVx_{k_0-1})$ 的二次型，系数只依赖 $\alpha,\lambda,k_0$，且 $\lVert Vx\rVert\le2\lVert x-x^\star\rVert$。∎

---

## 13. 一般 nonexpansive $T$：真实残差的界（已证）

**Theorem 11.** 设 N1，$\alpha\gt2$，$s\in(0,1]$，$\lambda\in(\underline\lambda(\alpha),\bar\lambda(\alpha))$，$k_0=\max\{k(\lambda),2\}$，$m(s)$ 同 Theorem 6。则对 $K\ge k_0+1$，

$$
\mathbb E\lVert x_{K-1}-Tx_{K-1}\rVert^2\le\frac{C_{\alpha,\lambda}^2\,\mathbb EP_{k_0}}{s^2K^2}+C_{\alpha,\lambda}^2\sigma^2\left[\frac{e_\alpha m(s)}{3}K+\frac{e_\alpha\alpha^2/4+K_1}{K}\right].
$$

*证明.* 由 Lemma 5 与 $\kappa_{k-1}\le e_\alpha s^2k^2\rho'^2+s^2K_1$（Lemma 3 取下标 $k-1$）：

- $s\lt\frac34$，用 Lemma 5(a)：$\kappa_{k-1}\sigma'^2+e_\alpha k^2\mathbb E[Q_k\mid\mathcal F_{k-1}]\le s^2\sigma'^2\left[e_\alpha k^2\left((1-\rho')^2+\tfrac{s}{1-s}\right)+K_1\right]$；
- $s\ge\frac34$，用 Lemma 5(b)：同式中 $\frac{s}{1-s}$ 换成 $4s\rho'\le4s$。

这里 $m(s)=\frac{s}{1-s}$（$s\lt\frac34$）、$m(s)=4s$（$s\ge\frac34$），两者在 $s=\frac34$ 都等于 3。又 $k(1-\rho')=\frac{\alpha k}{2(k-1+\alpha)}\le\frac\alpha2$，故右端 $\le s^2\sigma'^2\left[e_\alpha m(s)k^2+e_\alpha\alpha^2/4+K_1\right]\le s^2\sigma^2[\cdots]$（方括号非负）。由 Lemma 9(iii) 取全期望并从 $k_0$ 累加到 $K-1$，用 $\sum_{k=k_0}^{K-1}k^2\le\sum_{k=1}^{K-1}k^2\le K^3/3$ 与 $K-k_0\le K$：

$$
\mathbb EP_K\le\mathbb EP_{k_0}+s^2\sigma^2\left[\frac{e_\alpha m(s)}{3}K^3+\left(\frac{e_\alpha\alpha^2}{4}+K_1\right)K\right].
$$

最后用 Lemma 9(ii)（$k=K$）。∎

**Remark 11.1.** 与 Theorem 6 相比，残差直接是 $\lVert x_{K-1}-Tx_{K-1}\rVert$，没有 $\sigma^2$ 底，也没有末端的噪声边界项；初始段的贡献仍通过 $\mathbb EP_{k_0}$ 出现。由于 $s\le m(s)\le4s$，右端主阶介于 $A/u^2+\frac{e_\alpha}{3}C^2\sigma^2u$ 与 $A/u^2+\frac{4e_\alpha}{3}C^2\sigma^2u$ 之间，$u=sK$，$A=C^2\mathbb EP_{k_0}$。$A/u^2+Bu$ 关于 $u$ 的最小值为 $\frac{3}{2^{2/3}}A^{1/3}B^{2/3}$，与 $K$ 无关。所以当 $\sigma\gt0$ 且 $\mathbb EP_{k_0}$ 关于 $s$ 有正的下界时，无论 $s$ 如何随 $K$ 选取，**这个上界**都不趋于零（结论针对上界，不针对算法的实际残差）。

---

## 14. 三点分解（已证）

对 $k\ge2$，记 $\xi:=x_k-\tilde x_k=s\rho'\delta_{k-1}$，$d_k=d_k^0+\xi$，$W_k=W_k^0+\Xi_k$，其中 $W_k^0:=V\tilde x_k-Vx_{k-1}$，$\Xi_k:=Vx_k-V\tilde x_k$；$d_k^0$、$W_k^0$ 为 $\mathcal F_{k-1}$-measurable。

**Lemma 12.** 恒等式

$$
Q_k=\left[s^2\lVert W_k^0\rVert^2-2s\langle d_k^0,W_k^0\rangle\right]+2s^2(1-\rho')\langle\Xi_k,\delta_{k-1}\rangle+s^2\lVert\Xi_k\rVert^2+2s\langle sW_k^0-d_k^0,\Xi_k\rangle+\left[2s^2(1-\rho')\langle W_k^0,\delta_{k-1}\rangle-2s\langle d_k^0,\delta_{k-1}\rangle\right]+s^2(1-2\rho')\lVert\delta_{k-1}\rVert^2
$$

成立，从而

$$
\mathbb E[Q_k\mid\mathcal F_{k-1}]\le-s(1-s)\lVert W_k^0\rVert^2+s^2\sigma'^2\left[1-2\rho'+4s^2\rho'^2+4s\rho'(1-\rho')\right]+2s\left\langle sW_k^0-d_k^0,\ \mathbb E[\Xi_k\mid\mathcal F_{k-1}]\right\rangle .
$$

*证明.* 展开 $Q_k=s^2\lVert W_k+\delta_{k-1}\rVert^2-2s\langle d_k,W_k\rangle-2s\langle d_k,\delta_{k-1}\rangle$（三组分别来自 $s^2\lVert u_k\rVert^2$、$-2s\langle d_k,W_k\rangle$、$-2s\langle d_k,\delta_{k-1}\rangle$），代入 $d_k=d_k^0+\xi$、$W_k=W_k^0+\Xi_k$，并用 $\langle\xi,\cdot\rangle=s\rho'\langle\delta_{k-1},\cdot\rangle$：$s^2\lVert u_k\rVert^2$ 的六项、$-2s\langle d_k,W_k\rangle$ 的四项、$-2s\langle d_k,\delta_{k-1}\rangle$ 的两项分别归入上式各组；其中 $2s^2\langle\Xi_k,\delta_{k-1}\rangle$ 与 $-2s\langle\xi,\Xi_k\rangle$ 合成 $2s^2(1-\rho')\langle\Xi_k,\delta_{k-1}\rangle$，$s^2\lVert\delta_{k-1}\rVert^2$ 与 $-2s\langle\xi,\delta_{k-1}\rangle$ 合成 $s^2(1-2\rho')\lVert\delta_{k-1}\rVert^2$。不等式：首组用 $(\tilde x_k,x_{k-1})$ 的 cocoercivity $\langle d_k^0,W_k^0\rangle\ge\frac12\lVert W_k^0\rVert^2$；$V$ 为 2-Lipschitz 给出 $\lVert\Xi_k\rVert\le2\lVert\xi\rVert$ 与 $\langle\Xi_k,\delta_{k-1}\rangle\le2s\rho'\lVert\delta_{k-1}\rVert^2$，并用 $1-\rho'\ge0$；第五组关于 $\delta_{k-1}$ 线性、系数 $\mathcal F_{k-1}$-measurable，条件期望为零。∎

**Remark 12.1（偏差项）.** 噪声的一阶项只剩 $b_k:=2s\langle sW_k^0-d_k^0,\mathbb E[\Xi_k\mid\mathcal F_{k-1}]\rangle$。$T$ 为仿射时 $\Xi_k$ 关于 $\delta_{k-1}$ 线性，$b_k=0$；$T$ 的 Jacobian 为 $M$-Lipschitz 时 $\lVert\mathbb E[\Xi_k\mid\mathcal F_{k-1}]\rVert\le\frac M2s^2\rho'^2\sigma'^2$，为二阶。对一般 nonexpansive $T$ 只有 $\lVert\mathbb E[\Xi_k\mid\mathcal F_{k-1}]\rVert\le2s\rho'\,\mathbb E[\lVert\delta_{k-1}\rVert\mid\mathcal F_{k-1}]$，为一阶；它乘上预测速度 $d_k^0$ 并带权 $e_\alpha sk^2$。按量级推算（启发式，未证），用能量吸收这一项会使 $\mathbb EP_K$ 增长到 $K^4$ 阶。一般 $T$ 因此停在 Theorem 11。

---

## 15. 光滑 $T$：噪声注入降到 $s^4k^2$（已证）

**Assumption S.** $T$ 可微且 Jacobian 为 $M$-Lipschitz（$M\ge0$），即 $\lVert V(x+\xi)-V(x)-V'(x)\xi\rVert\le\frac M2\lVert\xi\rVert^2$。仿射 nonexpansive $T$ 对应 $M=0$。

**Theorem 13.** 设 N1、Assumption S，$\alpha\gt2$，$s\in(0,\frac34]$，$\lambda\in(\underline\lambda(\alpha),\bar\lambda(\alpha))$，$k_0=\max\{k(\lambda),2\}$。则对 $K\ge k_0+1$，

$$
\mathbb E\lVert x_{K-1}-Tx_{K-1}\rVert^2\le\frac{2C_{\alpha,\lambda}^2\,\mathbb EP_{k_0}}{s^2K^2}+2C_{\alpha,\lambda}^2\sigma^2\left[\frac{4e_\alpha}{3}s^2K+e_\alpha\alpha s+\frac{e_\alpha\alpha^2/4+K_1}{K}\right]+C_{\alpha,\lambda}^2e_\alpha M^2\sigma^4\left[\frac43s^5K+\frac12s^4K^2\right].
$$

$M=0$ 时前两项的因子 2 可去掉，末项为零。

*证明.* 由 Lemma 9(iii) 与 Lemma 12，并用 $\kappa_{k-1}\le e_\alpha s^2k^2\rho'^2+s^2K_1$：

$$
\kappa_{k-1}\sigma'^2+e_\alpha k^2\mathbb E[Q_k\mid\mathcal F_{k-1}]\le-e_\alpha s(1-s)k^2\lVert W_k^0\rVert^2+s^2\sigma'^2\left[e_\alpha k^2\left((1-\rho')^2+4s^2\rho'^2+4s\rho'(1-\rho')\right)+K_1\right]+e_\alpha k^2b_k .
$$

用 $k(1-\rho')\le\frac\alpha2$：方括号 $\le e_\alpha\left(\frac{\alpha^2}{4}+2s\alpha k+4s^2k^2\right)+K_1$。偏差项：在 $\tilde x_k$ 处展开，$\Xi_k=V(\tilde x_k+\xi)-V(\tilde x_k)=V'(\tilde x_k)\xi+R_k$，$\lVert R_k\rVert\le\frac M2\lVert\xi\rVert^2$，$\xi=s\rho'\delta_{k-1}$；$V'(\tilde x_k)$ 为 $\mathcal F_{k-1}$-measurable 且 $\mathbb E[\xi\mid\mathcal F_{k-1}]=0$，故 $\lVert\mathbb E[\Xi_k\mid\mathcal F_{k-1}]\rVert\le\frac M2s^2\rho'^2\sigma'^2$。于是$e_\alpha k^2b_k\le e_\alpha Ms^3\sigma'^2k^2\left(s\lVert W_k^0\rVert+\lVert d_k^0\rVert\right)$。其中 $e_\alpha Ms^4\sigma'^2k^2\lVert W_k^0\rVert\le\frac{e_\alpha s(1-s)}{2}k^2\lVert W_k^0\rVert^2+\frac{e_\alpha M^2s^7\sigma'^4}{2(1-s)}k^2$；由 Lemma 9(ii)，$e_\alpha Ms^3\sigma'^2k^2\lVert d_k^0\rVert\le\sqrt{e_\alpha}Ms^3\sigma'^2k\sqrt{P_k}$。舍去剩余的 $-\frac{e_\alpha s(1-s)}{2}k^2\lVert W_k^0\rVert^2\le0$，取全期望，记 $p_k:=\mathbb EP_k$，用 $\mathbb E\sqrt{P_k}\le\sqrt{p_k}$ 与 $\sigma'^2\le\sigma^2$：

$$
p_{k+1}\le p_k+a_k+b'_k\sqrt{p_k},\qquad a_k=s^2\sigma^2\left[e_\alpha\left(\tfrac{\alpha^2}{4}+2s\alpha k+4s^2k^2\right)+K_1\right]+\frac{e_\alpha M^2s^7\sigma^4}{2(1-s)}k^2,\quad b'_k=\sqrt{e_\alpha}Ms^3\sigma^2k .
$$

因 $a_k,b'_k\ge0$，可累加到使 $p_j$ 取最大的下标。令 $q:=\max_{k_0\le j\le K}p_j$，$A:=\sum_{k=k_0}^{K-1}a_k$，$B:=\sum_{k=k_0}^{K-1}b'_k$。则 $q\le p_{k_0}+A+B\sqrt q$，故 $\sqrt q\le B+\sqrt{p_{k_0}+A}$，$q\le2(p_{k_0}+A)+2B^2$。又 $A\le s^2\sigma^2\left[\frac{4e_\alpha}{3}s^2K^3+e_\alpha\alpha sK^2+\left(\frac{e_\alpha\alpha^2}{4}+K_1\right)K\right]+\frac{e_\alpha M^2s^7\sigma^4}{6(1-s)}K^3$，$2B^2\le\frac{e_\alpha}{2}M^2s^6\sigma^4K^4$。由 Lemma 9(ii)，$\mathbb E\lVert x_{K-1}-Tx_{K-1}\rVert^2\le C^2q/(s^2K^2)$，再用 $s\le\frac34\Rightarrow\frac1{1-s}\le4$。$M=0$ 时 $B=0$，直接 $q\le p_{k_0}+A$。∎

**Corollary 14（步长随 horizon 选取）.** 在 Theorem 13 的条件下取 $s=s_0K^{-3/4}$，$s_0\in(0,\frac34]$。由 Lemma 10，

$$
\mathbb E\lVert x_{K-1}-Tx_{K-1}\rVert^2\le\left[\frac{2C_{\alpha,\lambda}^2C_0\left(D^2+\lVert x_1-x_0\rVert^2+\sigma^2\right)}{s_0^2}+\frac{8e_\alpha}{3}C_{\alpha,\lambda}^2\sigma^2s_0^2\right]K^{-1/2}+O\left(K^{-3/4}\right),
$$

其中 $O(\cdot)$ 的常数依赖 $\alpha,\lambda,k_0,s_0,M,\sigma,D,\lVert x_1-x_0\rVert$，这些量与 $K$ 无关。由此，均方根残差为 $O(K^{-1/4})$。各项的 $K$ 幂次：$\frac{1}{s^2K^2}\to K^{-1/2}$，$s^2K\to K^{-1/2}$，$s\to K^{-3/4}$，$\frac1K$，$s^5K\to K^{-11/4}$，$s^4K^2\to K^{-1}$。

---

## 16. 指数对照（$s=K^{-b}$，按平方后的阶）

| 算法 | 假设 | 确定性项 | 随机项 | 最优 $b$ | 速率 | 出处 |
|---|---|---|---|---|---|---|
| SKM | 一般 $T$ | $K^{-(1-b)}$ | $K^{1-2b}$ | $\frac23$ | $K^{-1/3}$，即一阶矩 $K^{-1/6}$ | BC Thm 4.1 |
| SFKM | 一般 $T$ | $K^{-2(1-b)}$ | $K^{1-b}$ | 不存在 | 上界不趋于零 | Thm 11 |
| SFKM | Assumption S | $K^{-2(1-b)}$ | $K^{1-2b}$ | $\frac34$ | $K^{-1/2}$，即均方根 $K^{-1/4}$ | Thm 13, Cor 14 |

SKM 一行：BC Thm 4.1 是一阶矩界 $\frac{1}{\sqrt{sK}}+s\sqrt K$ 的阶，在 BC 的假设 (H1)、(H4)（$T$ 值域有界或可和条件）、(BVAR) 下成立；表中记录两项各自平方后的阶，交叉项由 $2ab\le a^2+b^2$ 控制。所以在 Assumption S、N1 与 BC 的 (H1)/(H4)/(BVAR) 同时成立时，本文与 BC Thm 4.1 给出的 last iterate 界分别是 SFKM 的 $K^{-1/4}$ 与 SKM 的 $K^{-1/6}$；这只说明本文的界优于所引的 BC 界，不涉及"已知最优"。

**读法.**

1. momentum 把确定性项的指数加倍：$(sK)^{-1}\to(sK)^{-2}$。
2. 光滑情形下随机项与 SKM 同阶（$s^2K$），最优 $b$ 从 $\frac23$ 移到 $\frac34$，速率从 $K^{-1/6}$ 提到 $K^{-1/4}$。
3. 一般 nonexpansive $T$ 下我们的随机项少一个 $s$ 的幂（$sK$），上界无法趋零。Lemma 12 指出原因：非光滑 $T$ 把零均值噪声变成一阶偏差 $\mathbb E[Vx_k-V\tilde x_k\mid\mathcal F_{k-1}]$，它与预测速度相乘并带权 $sk^2$。光滑时该偏差为二阶。
4. 参照：Yang, Jiang, Chi, Cutkosky, Xiao, *Stochastic inertial Krasnosel'skii–Mann iteration achieves near-optimal sample complexity*, arXiv 2609.28543, Theorem 1：一般 nonexpansive $T$、条件无偏且条件方差 $\le\sigma^2$ 的 oracle、依赖 horizon 的参数表 (12)，均方根残差 $O\left(\frac DK+\frac{\sigma\log K}{\sqrt K}\right)$。它与 SFKM 是同一算法族（Fast KM 是 iKM 的一组参数，其 Appendix A），但参数不同；我们只调 BN 参数中的 $s$。

---

## 17. 第二部分核对清单

1. Lemma 9：$P_k$ 的定义与可测性；(ii) 对状态 $(\tilde x_k,x_{k-1},Vx_{k-1})$ 使用三平方形式；(iii) 中 Lemma 4 逐路径成立。
2. Lemma 10：初始段关于 $s\in(0,1]$ 一致的界。
3. Theorem 11：$\kappa_{k-1}$ 与 Lemma 5 的合并；$k(1-\rho_{k-1})\le\alpha/2$；方括号非负后以 $\sigma^2$ 代替 $\sigma'^2$。
4. Lemma 12：恒等式无遗漏项；各不等式的依据。
5. Theorem 13：Assumption S 下偏差项的界；两处 Young；递推 $p_{k+1}\le p_k+a_k+b'_k\sqrt{p_k}$ 的极大值论证；常数。
6. Corollary 14：$K$ 的幂次与 $\mathbb EP_{k_0}$ 关于 $s$ 的一致性。

---

## 18. 第二部分审查记录

2026-10-30，Codex（gpt-6-astra，x1api provider，reasoning effort high，只读，无数值实验），报告见 `notes/reviews/sfkm-n1-part2-codex-review.md`。结论：Theorem 11 正确（补充说明后）；Theorem 13 在 Assumption S 下正确，常数无误；Corollary 14 正确（依赖 Lemma 10 的关于 $s$ 一致的界）。据审查意见已修改：Lemma 9 的非负性与条件期望步骤；Lemma 10 显示一步系数；Theorem 11 显式写出 $m(s)$ 与求和下限；Remark 11.1 增加 $\sigma\gt0$ 并区分初始项；Remark 12.1 的 $K^4$ 标为启发式；Theorem 13 补 Taylor 展开一行；Corollary 14 写明 $O(\cdot)$ 常数的依赖；§16 改为在 BC 的 (H1)/(H4)/(BVAR) 之下比较，删去"已知最优"的说法，并补全 Yang et al. 的出处。
