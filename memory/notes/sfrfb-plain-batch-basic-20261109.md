# Stochastic Fast RFB + plain mini-batch, basic assumptions only: last-iterate expectation analysis (2026-11-09)

目标：对 $0\in F(z)+A(z)$ 的 Fast RFB（Boţ–Nguyen–Zong），只用 unbiased + bounded variance + fresh i.i.d. mini-batch，不用 MSS、不用 VR，做 last-iterate 期望分析，给出 $w_k$ 并记录分析停在哪里。只做解析推导，没有数值实验；未经外部复核。

引用约定：
- "E, Lemma 4.3" 等指 `paper/stochastic-fast-ogda/notes/overnight-20261029/E-composite.md` 的编号；复核见同目录 `E-codex-review.md`（Lemma 4.2、4.3、5.3 判为 Correct，Prop 5.4 判为 Correct after local fixes，已在 E 中修正）。
- Fast RFB 编号为 arXiv:2412.11505v2，"l." 指 `research/Meeting-Materias/roadmap_20261014/sources/fastfb/rfb/fastrfb.txt`（已核对 Algorithm 1 在 l.389–405，(2.5)–(2.7) 在 l.568–581，与 E 所用行号一致）。
- Lee–Kim 指 arXiv:2609.35631，`sources/leekim/leekim.txt`；VAPEG 指 arXiv:2508.16791v2（html 文本 `sources/vfog.txt`，该文本内编号为 Theorem 3.1、Corollary 3.4）。
- 记号沿用 E §2–§3：$(A,s,\rho,\tau,\vartheta,\zeta_k)$ 对应 Fast RFB 的 $(M,\gamma,c,s,\delta,\xi_k)$；$t_k=k+\alpha$，$\beta_k=\omega_0k+2\omega_6$，$\Delta_k=z_{k+1}-z_k$，$v_k=g_{k-1}+\zeta_k$，$r_k=\zeta_k+F(z_k)\in(F+A)(z_k)$，$d_k=F(z_k)-F(w_{k-1})$，$\varepsilon_k=g_k-F(w_k)$。

## 0. Status table

| # | Claim | Status | Where | Conditions |
|---|---|---|---|---|
| S1 | Stored-response 估计 (i)：$g_k=\widehat F_k(w_k)$，上一步响应 $g_{k-1}$ 经 $y_{k-1}-z_k=s(g_{k-1}+\zeta_k)$ 进入 $y_k$ 与 $w_k$；每步 $b_k$ 次 query | PROVED（可实现） | §1.1 | — |
| S2 | Same-sample 估计 (ii-a)：resolvent 参数中 $F$ 以组合 $F(w_k)-(1-\frac{\rho}{t_k})F(w_{k-1})$ 出现；对该组合用同一 batch，等价于 E 的 Algorithm 3.1 取 STORM 权 $\gamma_k=\rho/t_k$（$c=\rho$）；更新顺序无循环 | PROVED | Lemma 1.1, §1.2 | — |
| S3 | 全 same-sample (ii-b)：$w_k$ 中的 $F(w_{k-1})$ 也用 $\mathcal B_k$ | STOP：$w_k$ 依赖 $\mathcal B_k$，$\mathbb E_k\delta_k(w_k)\neq0$，basic assumptions 下 bias 不可控 | §1.3 | — |
| S4 | (i) 的误差：$\varepsilon_k=\delta_k(w_k)$，$\mathbb E_k\varepsilon_k=0$，$\mathbb E_k\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$；ghost point $\lVert z_{k+1}-\hat z_{k+1}\rVert\le s\lVert\varepsilon_k\rVert$ | PROVED | Lemma 2.1 | 无 MSS |
| S5 | (E2) 的 summation-by-parts 恒等式：(E2) $=-(H_{k+1}-H_k)+T_k$，$T_k$ 中 $\varepsilon_{k-1}$ 的权为 $O(k)$、$O(k)$、$O(k^2)$，分别配对 $\Delta_{k-1}$、$v_{k+1}$、$v_{k+1}-v_k$ | PROVED（pathwise，对任意估计成立） | Lemma 2.2 | $k\ge1$ |
| S6 | 修正能量 $\Phi_k$ 的 one-step recursion，乘性系数 $a_k$ 确定、可和、与 $(b_k)$ 无关 | PROVED | Prop 2.3 | $k\ge k_\sharp$, Lemma 4.6 (E) 的参数窗口 |
| S7 | Last-iterate 界 $\mathbb E\lVert F(z_K)+\zeta_K\rVert^2\le C/K^2+\frac{\sigma^2}{K^2}\sum_jw_j/b_j$，$w_j\asymp j^2$，常数显式 | PROVED（$k_\sharp$ 与 $\mathbb E\Phi_{k_\sharp}$ 未显式，继承 E status 12） | Thm 3.1 | 同上 |
| S8 | Constant batch：界为 $C/K^2+O(\sigma^2K/b)$，随 $K$ 增长；按 horizon 调 $K$ 得 $O(\sigma/\sqrt N)$ | PROVED（同 S7 的保留） | Cor 3.2 | — |
| S9 | $b_k\sim k^q$：$q>3$ 得 $O(1/K^2)$；$q=3$ 得 $O(\log K/K^2)$；$q<3$ 得 $O(K^{1-q})$ | PROVED | Cor 3.2 | — |
| S10 | (i) 的 instance 下界：$A=0$、$F=L\cdot$rotation、additive noise 时 $\mathbb E\lVert F(z_{k+1})+\zeta_{k+1}\rVert^2\ge s^2L^2\sigma^2/b_k$；$O(1/K^2)$ 必须 $b_k\gtrsim k^2$ | PROVED | Prop 4.1 | 任意参数 |
| S11 | $A=0$ 时每步能量注入精确为 $N_k\mathbb E_k\lVert\varepsilon_k\rVert^2$，$N_k=\omega_0s^2k^2+O(k)$ | PROVED | Lemma 4.2 | $A=0$ |
| S12 | (i) 在 $2\le q\le3$ 是否仍有 $O(1/K^2)$ | **GAP**（open） | §4.5 | — |
| S13 | 不做 summation by parts 的直接 bookkeeping 只在 $q>4$ 闭合（复现 main.tex `rem:plain`） | PROVED | Remark 4.3 | — |
| S14 | (ii-a) 只在 basic assumptions 下：$w_k\asymp k^{2+\nu}$，$O(1/K^2)$ 需 $q>3+\nu$；不优于 (i) | PROVED（E Prop 5.4 中把 (3.2) 换成 $4\sigma^2/b_k$） | Prop 4.4 | $\nu\in(0,2(\rho-1))$ |
| S15 | (ii-a) 降到 $q>1$ 所需的额外假设：MSS（E 的 C2 后半 = Lee–Kim Ass. 2.4）；此时即 E Thm 6.1 取 $c=\rho$ | STOP（basic assumptions 不够）；额外假设只命名，不展开 | §4.4 | — |
| S16 | 假设 $\mathbb E\lVert\delta(x)-\delta(y)\rVert^2\le\ell\langle Fx-Fy,x-y\rangle$ | STOP：skew linear $F$ 下它迫使 noise 为 additive | §4.4 | — |

**结论：** 对 plain stored-response 估计 (i)，期望分析在 basic assumptions 下闭合，给出 $w_k\asymp k^2$，$O(1/K^2)$ 的 batch 门槛为 $q>3$，与 VAPEG 的 $b_k\propto k^{3+\nu}$ 一致。分析停在 $q\le3$：剩下的 noise 是 $k^2$ 权、与状态无关的 forcing，确定性不等式中没有能吸收它的 dissipation。

---

## 1. Estimators（Step 1）

### 1.1 (i) Stored-response

E 的 Algorithm 3.1 中把 step 3–4 换成"draw $\mathcal B_k$，$g_k:=\widehat F_k(w_k)$"，即 E 的记号下 $\gamma_k\equiv1$。由 E (3.3) 在 index $k-1$，$y_{k-1}-z_k=s(g_{k-1}+\zeta_k)=sv_k$，所以上一步的响应 $g_{k-1}=\widehat F_{k-1}(w_{k-1})$ 在第 $k$ 步出现在 $y_k$（step 1）与 reflection $w_k=z_k+y_k-y_{k-1}$（step 2）中，由不同的 batch 产生。每步 $b_k$ 个 fresh sample、$b_k$ 次 query、一次 resolvent。$y_k,w_k$ 在 $\mathcal B_k$ 之前算出，为 $\mathcal F_k$-measurable（E §3 Measurability）。这是 Fast RFB 中把 $F(w_k)$ 换成 $\widehat F_k(w_k)$ 的方法。

### 1.2 $F$ 在 Fast RFB 中出现的位置；(ii-a) same-sample

**Lemma 1.1.** 对 E Algorithm 3.1 形式的任意估计序列 $(g_k)$ 与 $k\ge1$，

$$
y_k-sg_k=z_k+\Big(1-\frac{\alpha}{t_k}\Big)\Delta_{k-1}+\Big(1-\frac{\rho}{t_k}\Big)s\zeta_k-s\Big[g_k-\Big(1-\frac{\rho}{t_k}\Big)g_{k-1}\Big],
$$

$$
w_k=z_k+\frac{k}{t_k}\Delta_{k-1}-\frac{\rho s}{t_k}\big(g_{k-1}+\zeta_k\big).
$$

*Proof.* 把 $y_{k-1}-z_k=s(g_{k-1}+\zeta_k)$ 代入 step 1 得第一式；第二式为 E (3.4)。$\square$

所以在确定性 Fast RFB 中，resolvent 参数里 $F$ 以组合 $F(w_k)-(1-\frac{\rho}{t_k})F(w_{k-1})$ 出现，两个系数之差为 $\rho/t_k$；$F(w_{k-1})$ 另外以权 $\rho s/t_k$ 出现在 $w_k$ 中。这对应 SFKM 笔记 (`notes/sfkm-bn-energy-plain-batch-20261109.md`) 中 BN 的组合 $Vx_k-\gamma_kVx_{k-1}$，$1-\gamma_k\sim1/k$。

**(ii-a)。** 对 resolvent 参数中的组合用同一 batch：

$$
g_k-\Big(1-\frac{\rho}{t_k}\Big)g_{k-1}:=\widehat F_k(w_k)-\Big(1-\frac{\rho}{t_k}\Big)\widehat F_k(w_{k-1}),
$$

$w_k$ 中保留已存的 $g_{k-1}$。上式等价于

$$
g_k=\widehat F_k(w_k)+\Big(1-\frac{\rho}{t_k}\Big)\big(g_{k-1}-\widehat F_k(w_{k-1})\big),
$$

即 E Algorithm 3.1 step 4，STORM 权 $\gamma_k=\rho/t_k$，$c=\rho$。初始步 $g_0=\widehat F_0(w_0)$ 也一致。更新顺序：$w_k$ 由 $(z_k,z_{k-1},y_{k-1})$ 算出 → draw $\mathcal B_k$ → 在 $w_k,w_{k-1}$ 处用同一 batch 求值 → resolvent。没有循环；$w_k,w_{k-1}$ 是 $\mathcal F_k$-measurable，$\mathbb E_k$ 下估计无偏。每步 $2b_k$ 次 query、$b_k$ 个 sample。由于 $\rho>\frac\alpha2>1$，$c=\rho$ 落在 E Thm 6.1 的范围 $c>1$ 内。

### 1.3 (ii-b) 全 same-sample：有偏，排除

若 $w_k$ 中的 $g_{k-1}$ 也换成 $\widehat F_k(w_{k-1})$，则可以顺序计算（先在 $w_{k-1}$ 求值，再算 $w_k$，再在 $w_k$ 求值），但 $w_k$ 依赖 $\mathcal B_k$，$\mathbb E_k[\widehat F_k(w_k)]\neq F(w_k)$。控制该 bias 需要 $\delta_\xi(\cdot)$ 关于 $z$ 的正则性（MSS 类），basic assumptions 不提供。这就是 explicit Fast OGDA 中"$\bar z^k$ 用 $v_{k-1}$ 计算"造成的循环在 Fast RFB 中的对应物：只有当 same-sample 组合也要覆盖 $w_k$ 中的 $F(w_{k-1})$ 时才出现。

另一变体：$w_k$ 用上一步的 fresh response $\widehat F_{k-1}(w_{k-1})$，resolvent 参数用 (ii-a) 的组合。它可实现，但 E (3.4)–(3.5) 此时含两条不同的 $v$ 序列，E Lemma 4.3 不适用；不在本笔记的 reuse 范围内，未分析。

---

## 2. 估计 (i)：误差、恒等式与 one-step recursion（Step 2）

参数取 E Lemma 4.6 的窗口：$\alpha>2$，$\frac\alpha2<\rho<\alpha-1$，$0<sL<\frac12$，$(\tau,\vartheta,\lambda)$ 如 E Lemma 4.6；$\theta_1,\theta_2,\theta_3$ 如 E Cor 4.7；$c_3,c_4$ 如 E Lemma 4.5、5.2；$k_1,k_\lambda,k_2',k_5,k_6$ 如 E。令

$$
k_\sharp:=\max\{2,k_1,k_\lambda,k_2',k_5,k_6,\lceil\alpha\rceil+1\}.
$$

**Lemma 2.1（误差，(i)）.** $\varepsilon_k=\delta_k(w_k)$，$\mathbb E_k\varepsilon_k=0$，$\mathbb E_k\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$，$\varepsilon_{k-1}$ 为 $\mathcal F_k$-measurable。令 $\hat z_{k+1}:=J_{sA}(y_k-sF(w_k))$（$\mathcal F_k$-measurable），$e_k:=z_{k+1}-\hat z_{k+1}$，则 $\lVert e_k\rVert\le s\lVert\varepsilon_k\rVert$。于是

$$
\mathbb E_k(\mathrm{E1})=-4(\rho-1)\lambda s\,\mathbb E_k\langle e_k,\varepsilon_k\rangle\le4(\rho-1)\lambda s^2\frac{\sigma^2}{b_k}.
$$

*Proof.* E Lemma 3.1 与 3.4 取 $\gamma_k\equiv1$：$m_k=\varepsilon_k=\delta_k(w_k)$，$\bar g_k=F(w_k)$，$L_\Delta$ 项不出现。方差界为 batch 平均的标准计算（main.tex `lem:batch`）。(E1) 拆成 $\langle\hat z_{k+1}-z^\star,\varepsilon_k\rangle+\langle e_k,\varepsilon_k\rangle$，前者条件均值为零（E Lemma 3.5 给出可积性）。这是 E (5.5) 取 $\gamma_k=1$。$\square$

对 (i)，(E2) $=-2st_k\beta_k\langle\Delta_k,\varepsilon_k-\varepsilon_{k-1}\rangle$ 中 $\varepsilon_{k-1}$ 不收缩，且与 $\Delta_k$ 的 predictable 部分相关。以下恒等式把它移进能量。

**Lemma 2.2（summation by parts）.** 对 $k\ge1$ 令 $H_k:=2st_{k-1}\beta_{k-1}\langle\Delta_{k-1},\varepsilon_{k-1}\rangle$（$\mathcal F_k$-measurable）。对任意估计序列与 $k\ge1$，

$$
(\mathrm{E2})=-(H_{k+1}-H_k)+T_k,
$$

$$
T_k:=-2s(\omega_5k+\omega_7)\langle\Delta_{k-1},\varepsilon_{k-1}\rangle-2\rho s^2\beta_k\langle v_{k+1},\varepsilon_{k-1}\rangle-2s^2\beta_k(t_k-\rho)\langle v_{k+1}-v_k,\varepsilon_{k-1}\rangle .
$$

*Proof.* (E2) $=-H_{k+1}+2st_k\beta_k\langle\Delta_k,\varepsilon_{k-1}\rangle$，所以 (E2) $+H_{k+1}-H_k=2s\langle t_k\beta_k\Delta_k-t_{k-1}\beta_{k-1}\Delta_{k-1},\varepsilon_{k-1}\rangle$。E (3.5) 乘 $\beta_k$：

$$
t_k\beta_k\Delta_k=k\beta_k\Delta_{k-1}-\rho s\beta_kv_{k+1}-s\beta_k(t_k-\rho)(v_{k+1}-v_k).
$$

E Lemma 4.3 Step 3 的恒等式 $t_k\beta_k=(k+1)\beta_{k+1}+\omega_5(k+1)+\omega_7$ 平移一位得 $t_{k-1}\beta_{k-1}=k\beta_k+\omega_5k+\omega_7$（逐项展开核对：两边 $k^2$ 系数 $\omega_0$，$k$ 系数 $(\alpha-2)\omega_0+2\omega_6$，常数 $(\alpha-1)(2\omega_6-\omega_0)$）。故 $k\beta_k-t_{k-1}\beta_{k-1}=-(\omega_5k+\omega_7)$。$\square$

**机制。** (E2) 的 $k^2$ 权落在 $\Delta_k$ 上；$t_k\Delta_k$ 中的 momentum 部分 $k\Delta_{k-1}$ 与上一步的 $t_{k-1}\Delta_{k-1}$ 抵消到 $O(k)\Delta_{k-1}$。剩下的 $k^2$ 权只配对 $v_{k+1}-v_k$，而 E Cor 4.7 恰有 $k^2$ 权的 dissipation $\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2$。这把 main.tex `rem:plain` 中"error kept inside the regularization term of the energy"的 heuristic count 在 Fast RFB 上写成了证明。

**常数。**

$$
c_H:=\frac{8\tau s^2\alpha^4}{\omega_0^2},\qquad B_1:=\frac{\theta_1s^2}{16},\qquad C_\pi:=s^2\Big[(\omega_5+\omega_7)^2+\frac{2\rho^2(1+\alpha)^2}{\theta_3}+\frac{2(1+\alpha)^4}{\theta_1}\Big],
$$

$$
a_k:=\frac{16(\rho-1)^2\lambda^2}{c_3(k+1)^{3/2}}+\frac{8\tau}{\omega_0^2k^{3/2}},\qquad \Pi:=\exp\Big(\frac{32(\rho-1)^2\lambda^2}{c_3}+\frac{24\tau}{\omega_0^2}\Big)\ge\prod_{k\ge1}(1+a_k).
$$

（用 $\sum_{k\ge1}(k+1)^{-3/2}\le2$，$\sum_{k\ge1}k^{-3/2}\le3$。）

**修正能量.** 对 $k\ge2$，

$$
\Phi_k:=G_k+H_k+B_1t_k^2\lVert v_k-v_{k-1}\rVert^2+c_Hk^2\lVert\varepsilon_{k-1}\rVert^2 .
$$

**Lemma 2.3a（$\Phi$ 的上下界）.** 对 $k\ge k_1$：$\Phi_k\ge\frac12G_k+B_1t_k^2\lVert v_k-v_{k-1}\rVert^2\ge0$，从而 $\lVert z_k-z^\star\rVert^2\le2\Phi_k/c_3$，$k^2\lVert\Delta_{k-1}\rVert^2\le\frac{8\tau}{\omega_0^2}\Phi_k$，$k^2\lVert v_k\rVert^2\le2c_4^2\Phi_k$，$t_k^2\lVert v_k-v_{k-1}\rVert^2\le\Phi_k/B_1$。

*Proof.* E (4.3) 给出 $G_k\ge\frac{\omega_0^2}{4\tau}k^2\lVert\Delta_{k-1}\rVert^2$。由 $t_{k-1}\beta_{k-1}<t_{k-1}^2\le\alpha^2k^2$（$k\ge1$，$\alpha>1$）与 Young，

$$
\lvert H_k\rvert\le2s\frac{t_{k-1}\beta_{k-1}}{k}\cdot k\lVert\Delta_{k-1}\rVert\,\lVert\varepsilon_{k-1}\rVert\le\frac{\omega_0^2}{8\tau}k^2\lVert\Delta_{k-1}\rVert^2+\frac{8\tau s^2\alpha^4}{\omega_0^2}k^2\lVert\varepsilon_{k-1}\rVert^2\le\frac12G_k+c_Hk^2\lVert\varepsilon_{k-1}\rVert^2 .
$$

其余几条是 E (4.3) 与 E Lemma 5.2 中 $k^2\lVert v_k\rVert^2\le c_4^2G_k$ 的推论（E 的推导只用 $G_k$ 的下界）。$\square$

**Proposition 2.3（one-step recursion，(i)）.** 对 $k\ge k_\sharp$，

$$
\mathbb E_k\Phi_{k+1}\le(1+a_k)\Phi_k-\mathcal V_k+C_\pi k^2\lVert\varepsilon_{k-1}\rVert^2+\Big(4(\rho-1)\lambda s^2+c_H(k+1)^2\Big)\frac{\sigma^2}{b_k},
$$

其中 dissipation

$$
\mathcal V_k:=4(\rho-1)\lambda s\,\mathbb E_k\langle z_{k+1}-z^\star,r_{k+1}\rangle+\tfrac14\theta_1s^2k^2\mathbb E_k\lVert v_{k+1}-v_k\rVert^2+\tfrac12\theta_2k\,\mathbb E_k\lVert\Delta_k\rVert^2+\tfrac12\theta_3s^2k\,\mathbb E_k\lVert v_{k+1}\rVert^2+B_1t_k^2\lVert v_k-v_{k-1}\rVert^2\ge0 .
$$

*Proof.* *Step 1（pathwise）.* E Cor 4.7 (4.5) 对任意估计 pathwise 成立。把其中 (E2) 用 Lemma 2.2 替换：

$$
\Phi_{k+1}-\Phi_k\le-4(\rho-1)\lambda s\langle z_{k+1}-z^\star,r_{k+1}\rangle+\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2-\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2-\theta_2k\lVert\Delta_k\rVert^2-\theta_3s^2k\lVert v_{k+1}\rVert^2
$$

$$
\qquad+(\mathrm{E1})+T_k+B_1t_{k+1}^2\lVert v_{k+1}-v_k\rVert^2-B_1t_k^2\lVert v_k-v_{k-1}\rVert^2+c_H(k+1)^2\lVert\varepsilon_k\rVert^2-c_Hk^2\lVert\varepsilon_{k-1}\rVert^2 .
$$

*Step 2（anchor 修正）.* 与 E Prop 5.4 Step 1 相同，用 $k\ge k_6$ 与 Lemma 2.3a：

$$
\frac{4(\rho-1)^2\lambda^2}{(k+1)^{3/2}}\lVert z_{k+1}-z^\star\rVert^2\le\frac{16(\rho-1)^2\lambda^2}{c_3(k+1)^{3/2}}\Phi_k+\tfrac12\theta_2k\lVert\Delta_k\rVert^2 .
$$

*Step 3（$T_k$ 的三项，pathwise Young）.* 用 $\omega_5k+\omega_7\le(\omega_5+\omega_7)k$、$\beta_k\le t_k\le(1+\alpha)k$、$\beta_k(t_k-\rho)\le(1+\alpha)^2k^2$ 与 Lemma 2.3a：

$$
2s(\omega_5k+\omega_7)\lvert\langle\Delta_{k-1},\varepsilon_{k-1}\rangle\rvert\le k^{-3/2}\,k^2\lVert\Delta_{k-1}\rVert^2+s^2(\omega_5+\omega_7)^2k^{3/2}\lVert\varepsilon_{k-1}\rVert^2\le\frac{8\tau}{\omega_0^2k^{3/2}}\Phi_k+s^2(\omega_5+\omega_7)^2k^{3/2}\lVert\varepsilon_{k-1}\rVert^2,
$$

$$
2\rho s^2\beta_k\lvert\langle v_{k+1},\varepsilon_{k-1}\rangle\rvert\le\tfrac12\theta_3s^2k\lVert v_{k+1}\rVert^2+\frac{2\rho^2(1+\alpha)^2s^2}{\theta_3}k\lVert\varepsilon_{k-1}\rVert^2,
$$

$$
2s^2\beta_k(t_k-\rho)\lvert\langle v_{k+1}-v_k,\varepsilon_{k-1}\rangle\rvert\le\tfrac12\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2+\frac{2(1+\alpha)^4s^2}{\theta_1}k^2\lVert\varepsilon_{k-1}\rVert^2 .
$$

三项 $\lVert\varepsilon_{k-1}\rVert^2$ 系数之和 $\le C_\pi k^2$。

*Step 4（budget）.* $k\ge\lceil\alpha\rceil+1$ 时 $t_{k+1}\le2k$，故 $B_1t_{k+1}^2\le\frac14\theta_1s^2k^2$。$\lVert v_{k+1}-v_k\rVert^2$ 的 dissipation $\theta_1s^2k^2$ 分为 $\frac12$（Step 3）、$\frac14$（$B_1$）、$\frac14$（留在 $\mathcal V_k$）；$\theta_2k\lVert\Delta_k\rVert^2$ 一半给 Step 2；$\theta_3s^2k\lVert v_{k+1}\rVert^2$ 一半给 Step 3。丢掉 $-c_Hk^2\lVert\varepsilon_{k-1}\rVert^2\le0$。

*Step 5（条件期望）.* 取 $\mathbb E_k$，用 Lemma 2.1 处理 (E1) 与 $\mathbb E_k\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$。所有内积可积（E Lemma 3.5，其证明与 $\gamma_k$ 无关）。$\square$

与 E Prop 5.4 的差别：$a_k$ 中没有 $L_\Delta^2t_k^\nu/b_k$ 项，没有 $X_k$ 型误差能量，也不需要 ghost point 处理 (E2)。

---

## 3. Readout（Step 3）

**Theorem 3.1（(i)，basic assumptions）.** 在 E 的 C1、C3 与 C2 前半（unbiased、$\mathbb E_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2$）下，对估计 (i)、任意正 batch 序列 $(b_k)$ 与 $K\ge k_\sharp$，

$$
\mathbb E\lVert F(z_K)+\zeta_K\rVert^2\le\frac{C_R'\Pi\,\mathbb E\Phi_{k_\sharp}}{K^2}+\frac{\sigma^2}{K^2}\sum_{j=k_\sharp-1}^{K-1}\frac{w_j}{b_j},\qquad w_j:=C_R'\Pi\Big[(C_\pi+c_H)(j+1)^2+4(\rho-1)\lambda s^2\Big]+3(j+1)^2,
$$

其中 $C_R':=3\big(2c_4^2+s^2L^2/B_1\big)$。另有 $\mathbb E\lVert z_K-z_{K-1}\rVert^2\le\frac{8\tau}{\omega_0^2K^2}\mathbb E\Phi_K$，$\mathbb E\Phi_K\le\Pi\big(\mathbb E\Phi_{k_\sharp}+\sigma^2\sum_{j=k_\sharp-1}^{K-1}\frac{(C_\pi+c_H)(j+1)^2+4(\rho-1)\lambda s^2}{b_j}\big)$。

*Proof.* 对 Prop 2.3 取全期望，丢掉 $\mathcal V_k\ge0$，用 $\mathbb E\lVert\varepsilon_{k-1}\rVert^2\le\sigma^2/b_{k-1}$，再做离散 Gronwall（E Thm 6.1(a) 的证明）。重新编号：$C_\pi k^2/b_{k-1}$ 对应 $j=k-1$，$(c_H(k+1)^2+4(\rho-1)\lambda s^2)/b_k$ 对应 $j=k$。Readout 用 E (3.7)：$\lVert r_K\rVert^2\le3(\lVert v_K\rVert^2+s^2L^2\lVert v_K-v_{K-1}\rVert^2+\lVert\varepsilon_{K-1}\rVert^2)$，前两项由 Lemma 2.3a 控制，末项 $\mathbb E\lVert\varepsilon_{K-1}\rVert^2\le\sigma^2/b_{K-1}=\frac{1}{K^2}\cdot\frac{K^2\sigma^2}{b_{K-1}}$，并入 $w_{K-1}$ 中的 $3(j+1)^2$。$\square$

**$w_k$ 的识别。** $w_j\asymp j^2$。两个 $k^2$ 来源：(a) $c_H(k+1)^2$，来自 $H_{k+1}$，即 (E2) 的 fresh 部分 $-2st_k\beta_k\langle\Delta_k,\varepsilon_k\rangle$ 移进能量后在下界中付出的代价；(b) $C_\pi$ 中的 $\frac{2(1+\alpha)^4s^2}{\theta_1}k^2$，来自 $T_k$ 第三项 $2s^2\beta_k(t_k-\rho)\langle v_{k+1}-v_k,\varepsilon_{k-1}\rangle$（渐近系数 $\frac{2\omega_0^2s^2}{\theta_1}=\frac{4\omega_0s^2}{1-2sL}$）。(E1) 只贡献 $O(1)$。在 $sL$ 固定时 $C_R'\propto s^{-2}$，$C_\pi+c_H\propto s^2$，所以 $w_j$ 的首项系数与 $s$ 无关。这与 VAPEG (15)–(16) 一致：其 mini-batch 条件 $\mathbb E_k\lVert e^k\rVert^2\le\delta_k/t_k^2$、$\sum_k\delta_k<\infty$ 即 $\sum_kt_k^2\sigma^2/b_k<\infty$（`vfog.txt` l.580–597）。

**Corollary 3.2（读数）.** 记 $C_0:=C_R'\Pi\,\mathbb E\Phi_{k_\sharp}$，$C_w:=C_R'\Pi\big(C_\pi+c_H+4(\rho-1)\lambda s^2\big)+3$，则 $w_j\le C_w(j+1)^2$。
1. **Constant batch $b_k\equiv b$.** $\mathbb E\lVert F(z_K)+\zeta_K\rVert^2\le\frac{C_0}{K^2}+\frac{C_w\sigma^2K}{b}$。该界随 $K$ 线性增长，last iterate 无 $K\to\infty$ 的保证。固定总 query 数 $N=bK$ 并取 $K^4=C_0N/(C_w\sigma^2)$，得 $\mathbb E\lVert F(z_K)+\zeta_K\rVert^2\le2\sigma\sqrt{C_0C_w/N}$，即平方残差 $\le\epsilon$ 需 $N=O(\sigma^2C_0C_w/\epsilon^2)$。**GAP:** $C_0$ 经前 $k_\sharp$ 步依赖 $\sigma^2/b$，显式式子未写（E status 12）。
2. **$b_k=\lceil b_0(k+\alpha)^q\rceil$.** 由 $j+1\le t_j$，$\sum_jw_j/b_j\le\frac{C_w}{b_0}\sum_jt_j^{2-q}$。$q>3$：和有界，$\mathbb E\lVert F(z_K)+\zeta_K\rVert^2=O(1/K^2)$；$q=3$：$O(\log K/K^2)$；$1<q<3$：$O(K^{1-q})$；$q\le1$：界不趋于零。
3. **Oracle 计数.** $N_K\asymp b_0K^{1+q}/(1+q)$；$q>3$ 时 $O(1/K^2)=O(N_K^{-2/(1+q)})$，$q\downarrow3$ 时趋于 $N^{-1/2}$，与第 1 条同阶。VAPEG Cor 3.4（l.674–686）给出 $\mathbb E\lVert Gx^K+v^K\rVert^2\le\epsilon^2$ 需 $O(\sigma^2/\epsilon^{4+\nu})$ 次 oracle call，并在 l.686 写明 standard SA 估计下不好于 $\widetilde{O}(\epsilon^{-4})$；换成平方残差 $\epsilon'=\epsilon^2$ 即 $\epsilon'^{-2-\nu/2}$，与本节同阶。

**GAP:** a.s. 结论未展开。$q>3$ 时 Prop 2.3 的 forcing 期望可和，Robbins–Siegmund 给出 $\Phi_k$ a.s. 有限极限与 $\sum_k\mathcal V_k<\infty$ a.s.；E Thm 6.1(c)–(d) 链条对 (i) 的移植未检查。

---

## 4. 分析停在哪里（Step 4）

### 4.1 Instance 下界：(i) 至少需要 $b_k\gtrsim k^2$

**Proposition 4.1.** 取 $\mathcal H=\mathbb R^2$，$A=0$，$F(z)=LJz$，$J$ 为 $\pi/2$ 旋转（monotone、$L$-Lipschitz、$\lVert F(z)\rVert=L\lVert z\rVert$），oracle $F(z,\xi)=F(z)+\xi$，$\mathbb E\xi=0$，$\mathbb E\lVert\xi\rVert^2=\sigma^2$。对估计 (i)、任意参数与任意 $(b_k)$，

$$
\mathbb E\lVert F(z_{k+1})+\zeta_{k+1}\rVert^2\ge\frac{s^2L^2\sigma^2}{b_k}\qquad(k\ge0).
$$

*Proof.* $A=0$ 时 $J_{sA}=\mathrm{Id}$，$\zeta=0$，$z_{k+1}=y_k-sF(w_k)-s\bar\xi_k$，$\bar\xi_k$ 为 batch 平均。$F(z_{k+1})=LJ(y_k-sF(w_k))-sLJ\bar\xi_k$，第一项 $\mathcal F_k$-measurable，$\mathbb E_k\bar\xi_k=0$，故 $\mathbb E_k\lVert F(z_{k+1})\rVert^2\ge s^2L^2\mathbb E\lVert\bar\xi_k\rVert^2=s^2L^2\sigma^2/b_k$。$\square$

该 instance 满足 MSS 且 $L_\Delta=0$。在同一 instance 上，(ii-a) 的对应下界为 $s^2L^2\rho^2\sigma^2/(t_k^2b_k)$（$m_k=\gamma_k\bar\xi_k$），不构成障碍。所以对 (i)：$O(1/K^2)$ 的必要条件是 $b_k\gtrsim k^2$（多项式 schedule 下 $q\ge2$），constant batch 有 floor $s^2L^2\sigma^2/b$；Theorem 3.1 的充分条件是 $q>3$。

### 4.2 $A=0$ 时每步能量注入是精确的 $k^2$

**Lemma 4.2.** 设 $A=0$，估计 (i)。令 $\hat z_{k+1}:=y_k-sF(w_k)$，$\hat v_{k+1}:=F(w_k)$，$\hat E_{k+1}$ 为把 $(z_{k+1},v_{k+1})$ 换成 $(\hat z_{k+1},\hat v_{k+1})$ 后的 $E_{k+1}$。则

$$
\mathbb E_kE_{k+1}=\hat E_{k+1}+N_k\,\mathbb E_k\lVert\varepsilon_k\rVert^2,
$$

$$
N_k=\frac{s^2}{2}\big(\omega_0(k+1)+2\lambda\big)^2+2\lambda(\alpha-1-\lambda)s^2-2\lambda s^2\beta_{k+1}+\frac{s^2}{2}\beta_{k+1}\big(\tau(k+1)+2\rho\big)=\omega_0s^2k^2+O(k).
$$

*Proof.* $z_{k+1}=\hat z_{k+1}-s\varepsilon_k$，$v_{k+1}=\hat v_{k+1}+\varepsilon_k$，二者 affine 于 $\varepsilon_k$，其余量 $\mathcal F_k$-measurable。$u_{k+1}$ 中 $\varepsilon_k$ 的系数为 $-s(2\lambda+2(k+1))+\tau s(k+1)=-s(\omega_0(k+1)+2\lambda)$；$2\lambda s\beta_{k+1}\langle z_{k+1}-z^\star,v_{k+1}\rangle$ 的二次部分为 $-2\lambda s^2\beta_{k+1}\lVert\varepsilon_k\rVert^2$。一次项条件均值为零。首项：$\frac{s^2}{2}\omega_0^2+\frac{s^2}{2}\omega_0\tau=s^2\omega_0$（$\omega_0+\tau=2$）。$\square$

这是 SFKM 笔记 Step 1（$N_k\asymp k^2\eta_k^2$）在 Fast RFB 上的对应。E Cor 4.7 的 dissipation 都是状态增量的二次式，不含与 $\sigma^2/b_k$ 成比例的项；所以在这一能量内，每步 forcing $\asymp k^2\sigma^2/b_k$，累加给出 $w_k\asymp k^2$。注入量与 E Remark 4.4(5) 一致：$k^2$ 权落在 innovation 上；STORM 下 innovation 方差带 $\gamma_k^2\sim k^{-2}$，(i) 下没有这个因子。

### 4.3 不能吸收的项与所需结构

不能吸收的项：Theorem 3.1 中的 $c_H(k+1)^2\sigma^2/b_k$ 与 $C_\pi k^2\sigma^2/b_{k-1}$，权 $\asymp k^2$，为与状态无关的正 forcing。任何 dissipation（状态二次式）都无法抵消它，只能靠降低它的权。

- 确定性不等式中 $k^2$ 权的 dissipation 只有 $\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2$（已用于 $T_k$ 第三项）以及 E Lemma 4.3 Step 3 丢掉的 monotone 项 $2st_k\beta_k\langle\Delta_k,r_{k+1}-r_k\rangle\ge0$。后者在 skew linear $F$、$A=0$ 时恒为零，且位于 $(z_{k+1},z_k)$，与两点 noise 的位置 $(w_k,w_{k-1})$ 不同。它是 SFKM 中 cocoercive 项 $-\frac{\alpha-2}{\alpha-1}sk^2\langle\Delta x,\Delta V\rangle$ 的对应物，对 monotone $F$ 没有正下界。
- 要把权降到 STORM 水平（$w_k=O(k^\nu)$，$q>1$），每步注入的方差需为 $O(k^{-2}\sigma^2/b_k)$。按 Lemma 1.1，这要求 resolvent 参数中组合的误差带因子 $1/k$：same-sample 使 additive 部分变成 $\frac{\rho}{t_k}\delta_k(w_k)$，两点部分 $(1-\frac{\rho}{t_k})(\delta_k(w_k)-\delta_k(w_{k-1}))$ 需满足 $\mathbb E\lVert\cdot\rVert^2=O(\lVert w_k-w_{k-1}\rVert^2)=O(k^{-2})$。(i) 的组合误差是 $\delta_k(w_k)-(1-\frac{\rho}{t_k})\delta_{k-1}(w_{k-1})$，两段来自独立 batch，方差 $\approx2\sigma^2/b$，没有 $1/k$ 因子。

**Remark 4.3（直接 bookkeeping 只给 $q>4$）.** 不用 Lemma 2.2，直接对 (E2) 用 E (5.6) 取 $\gamma_k=1$（$c\to t_k$）：predictable 项 $2st_k\beta_k\langle\hat P_k,\varepsilon_{k-1}\rangle$，其中 $\hat P_k\ni\frac{k}{t_k}\Delta_{k-1}$，而 $\Delta_{k-1}$ 只有 $k$ 权的 dissipation（或 $k^2\lVert\Delta_{k-1}\rVert^2\lesssim\Phi_k$）。于是 $k^2\lVert\Delta_{k-1}\rVert\,\lVert\varepsilon_{k-1}\rVert\le\eta k\lVert\Delta_{k-1}\rVert^2+\eta^{-1}k^3\lVert\varepsilon_{k-1}\rVert^2$，权 $k^3$，门槛 $q>4$。这复现 main.tex `rem:plain`。Lemma 2.2 消去的正是这一 momentum 分量。

### 4.4 Same-sample (ii-a)：basic assumptions 下不改进；所需额外假设

**Proposition 4.4.** 对 (ii-a)（E Algorithm 3.1，$c=\rho$），只假设 C1、C3 与 C2 前半。取 $\nu\in(0,2(\rho-1))$，$\kappa=\rho-1-\frac\nu2$，$k_*$ 如 E (5.2)（$c=\rho$）。则对 $k\ge k_*$，

$$
\mathbb E_k\lVert m_k\rVert^2=\frac{1}{b_k}\mathbb E_\xi\Big\lVert\delta_\xi(w_k)-\Big(1-\frac{\rho}{t_k}\Big)\delta_\xi(w_{k-1})\Big\rVert^2\le\frac{4\sigma^2}{b_k},
$$

$$
\mathbb E_kW_{k+1}\le(1+a_k^0)W_k-\mathcal V_k+4C_{10}\sigma^2\frac{t_k^{2+\nu}}{b_k},\qquad a_k^0:=\frac{C_9}{(k+1)^{3/2}}+\frac{C_6}{t_k^{1+\nu}},
$$

因而 $\mathbb E\lVert F(z_K)+\zeta_K\rVert^2\le\frac{C_R\Pi^0}{K^2}\big(\mathbb EW_{k_*}+4C_{10}\sigma^2\sum_{k_*\le k<K}t_k^{2+\nu}/b_k\big)$，$\Pi^0:=\exp(\sum_ka_k^0)$。即 $w_k\asymp k^{2+\nu}$，$O(1/K^2)$ 需 $q>3+\nu$。

*Proof.* $m_k=\delta_k(w_k)-(1-\gamma_k)\delta_k(w_{k-1})$（E (3.1)），对单个样本用 Minkowski 得 $(1+(1-\gamma_k))^2\sigma^2\le4\sigma^2$。E 中 $L_\Delta$ 只经 (3.2) 进入 Prop 5.4 Step 4；E Lemma 5.1 只用 $\mathbb E_km_k=0$。把 Step 4 中的 (3.2) 换成上式，总系数 $C_{10}t_k^{2+\nu}$ 不变，得到 recursion；readout 同 E Thm 6.1(a) 与 (5.4) 的 $k^2\lVert r_k\rVert^2\le C_RW_k$。$\square$

无 MSS 时，STORM 递推 $\varepsilon_k=(1-\frac{\rho}{t_k})\varepsilon_{k-1}+m_k$ 的 innovation 方差为 $O(\sigma^2/b_k)$ 而非 $O(\gamma_k^2)$，由精确递推 $\mathbb E\lVert\varepsilon_k\rVert^2=(1-\gamma_k)^2\mathbb E\lVert\varepsilon_{k-1}\rVert^2+\mathbb E\lVert m_k\rVert^2$，constant batch 下 $\mathbb E\lVert\varepsilon_k\rVert^2$ 的上界为 $\sum_j(j/k)^{2\rho}\cdot4\sigma^2/b\asymp k\sigma^2/b$；在 $\mathbb E_k\lVert m_k\rVert^2\gtrsim\sigma^2/b_k$ 的 noise 上（bounded variance 允许，例如 $\delta_\xi$ 关于 $z$ 不连续），该量级达到。比 (i) 的 $\sigma^2/b_k$ 多一个因子 $k$。所以 (ii-a) 在 basic assumptions 下不优于 (i)。**GAP:** $\nu$ 是否可去掉（用 Lemma 2.2 型恒等式替代加权 $X_k$）未尝试。

**额外假设（只命名）.** 使 (ii-a) 的两点部分有 $O(\lVert w_k-w_{k-1}\rVert^2)$ 方差的假设是 MSS：$\mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le L_\Delta^2\lVert x-y\rVert^2$（E 的 C2 后半，Lee–Kim Ass. 2.4，l.192–197）。在该假设下 (ii-a) 就是 E Thm 6.1 取 $c=\rho$，门槛 $q>1$；本笔记不再展开。

**$\ell\langle Fx-Fy,x-y\rangle$ 型假设过强.** 若 $F$ 为 skew linear，则 $\langle Fx-Fy,x-y\rangle=0$，该假设推出 $\delta_\xi(x)=\delta_\xi(y)$ a.s.，即 noise 为 additive；此时 MSS 以 $L_\Delta=0$ 成立，该假设没有提供 MSS 之外的中间情形。此外 Fast RFB 中与之配对的 dissipation 位于 $(z_{k+1},z_k)$（§4.3），而两点 noise 位于 $(w_k,w_{k-1})$。

### 4.5 Open items

1. **GAP:** (i) 在 $2\le q\le3$ 是否仍有 $O(1/K^2)$。已证：必要 $q\ge2$（Prop 4.1），充分 $q>3$（Thm 3.1）。Lemma 4.2 说明在本能量内 $w_k\asymp k^2$ 是每步精确注入；推断：第 $j$ 步注入的能量 $\asymp j^2\sigma^2/b_j$ 在确定性动力学下只被 quasi-decrease 保持，因而累加，但算法本身是否真的累加（例如在 Prop 4.1 的 rotation instance 上精确计算 $\mathbb E\lVert F(z_K)\rVert^2$）未做。
2. **GAP:** Lemma 2.2 的 device 移植到 main.tex `lem:one-step`（explicit Fast OGDA，$A=0$）。推断：由 `eq:momentum-form`，$kt_k\Delta_k-(k-1)t_{k-1}\Delta_{k-1}$ 中 $\Delta_{k-1}$ 的系数为 $k^2-(k-1)t_{k-1}=-(\alpha-2)k+(\alpha-1)$，同为 $O(k)$，预计给出 $q>3$；未写出。
3. **GAP:** (i) 的 a.s. 结论（§3 末）。
4. **GAP:** 显式 $k_\sharp$ 与 $\mathbb E\Phi_{k_\sharp}$（继承 E status 12）。
5. §1.3 的变体（$w_k$ 用上一步 fresh response）未分析。

---

## 5. 对照表（Step 5）

测度：Lee–Kim 用 $\mathbb E[\mathcal R(z)^2]$，$\mathcal R=\mathrm{dist}(0,F+A)$；其余用 tangent residual 平方 $\mathbb E\lVert F(z_k)+\zeta_k\rVert^2\ge\mathbb E[\mathcal R(z_k)^2]$。$N$ 为总 query 数。

| 方法 / 结果 | Noise 假设 | 估计与 query | 结论 | 出处 |
|---|---|---|---|---|
| Lee–Kim Thm 5.1（下界） | Ass. 2.1, 2.2, 2.4，$L_\Delta\le L$；2 维，$A=0$；允许重复查询同一样本 | 任意算法 | 不可能一致地以 $O(LD/\sqrt\epsilon+\sigma^2/\epsilon)$ 次 query 达到 $\mathbb E[\mathcal R^2]\le\epsilon$；构造处需 $\Omega(M^2\log M)$ | l.435–443 |
| Lee–Kim RRSEG Thm 6.1, Cor 6.2 | Ass. 2.1–2.2（basic） | fresh samples，horizon-dependent，单循环 | $O(L^2D^2/N^2+\sigma^2\log^3N/N)$，输出 $\hat z_N$ | l.498–575 |
| Lee–Kim VRAF Thm 4.1 | Ass. 2.1–2.4（含 MSS、same-sample） | STORM，每步一个样本两点求值 | $\mathbb E[\mathcal R(z_N)^2]\le35(\bar L^2D^2+\sigma^2)/(N+2)$，anytime | l.363–370 |
| VAPEG Cor 3.4 | Lipschitz $G$，co-hypomonotone（含 monotone），bounded variance | plain mini-batch (16)，$b_k\propto k^{3+\nu}$；误差条件 (15) 权 $t_k^2$ | $\mathbb E\lVert Gx^K+v^K\rVert^2\le\epsilon^2$ 需 $O(\sigma^2/\epsilon^{4+\nu})$ 次 call | `vfog.txt` l.580–597, 674–686 |
| E Thm 6.1（Fast RFB + STORM） | C2 含 MSS | same-sample STORM，$c>1$，$2b_k$ | $q>1$：$O(1/k^2)$，并有 a.s. $o(1/k)$ 与弱收敛 | E §6 |
| 本笔记 (i)：Fast RFB + stored response | basic | $g_k=\widehat F_k(w_k)$，$b_k$ | $w_k\asymp k^2$；$q>3$：$O(1/K^2)$；constant batch 调 horizon：$O(\sigma/\sqrt N)$；instance floor $s^2L^2\sigma^2/b_k$ | Thm 3.1, Cor 3.2, Prop 4.1 |
| 本笔记 (ii-a)：Fast RFB + same-sample 组合 | basic | $=$ E Alg. 3.1，$c=\rho$，$2b_k$ | $w_k\asymp k^{2+\nu}$，$q>3+\nu$；加 MSS 后即 E Thm 6.1 | Prop 4.4 |

读法：在 basic assumptions 下，Fast RFB 的 plain mini-batch（两种实现）都停在 $w_k\asymp k^2$、$q>3$，平方残差的 query 复杂度为 $\epsilon^{-2}$ 量级，与 VAPEG 一致；RRSEG 在相同假设下达到 $\widetilde O(\sigma^2/\epsilon)$，差一个 $1/\epsilon$ 因子。STORM 把门槛降到 $q>1$ 依赖 MSS。

---

## 6. 小结

1. (i) stored-response 可实现；(ii) same-sample 组合在 Fast RFB 中无循环，且恰为 STORM $c=\rho$；全 same-sample 版本有偏，排除。
2. 对 (i)，summation by parts（Lemma 2.2）把 (E2) 中 $\varepsilon_{k-1}$ 的有害权从 $k^3$ 降到 $k^2$，期望分析在 basic assumptions 下闭合：$w_k\asymp k^2$，$O(1/K^2)$ 需 $q>3$。
3. 停在 $q\le3$：剩余 noise 是 $k^2$ 权、与状态无关的 forcing（$A=0$ 时为精确注入 $\omega_0s^2k^2\sigma^2/b_k$），确定性不等式里没有能吸收它的 dissipation；monotone 项对 skew $F$ 为零。
4. Constant batch 下界随 $K$ 增长，调 horizon 只得 $O(\sigma/\sqrt N)$；instance 下界要求 $b_k\gtrsim k^2$；$q\in[2,3]$ 未定。
5. (ii-a) 在 basic assumptions 下得 $w_k\asymp k^{2+\nu}$，不优于 (i)；降到 $q>1$ 需要 MSS。
