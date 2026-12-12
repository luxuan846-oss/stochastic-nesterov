# STORM 与非衰减步长的自洽性：尺度计算（2026-10-28）

目的：判定 "Fast OGDA + STORM、常数步长" 能否到达端点 $(2,0)$。结论：在 $L_\Delta>0$ 的类上不能；VRAF 的步长 $\alpha_k\asymp 1/(\bar L\sqrt k)$ 是 STORM 自洽的临界步长。以下为尺度论证，尚未写成定理。

## 1. 增量里带着 $-s\,v_k$

取显式格式（系数待对照 Boţ–Csetnek–Nguyen 原文）
$$
z_{k+1}=z_k+\theta_k(z_k-z_{k-1})-a_k v_{k-1}-c_k(v_k-v_{k-1}),\qquad
\theta_k=\tfrac{k}{k+\alpha},\ a_k=\tfrac{s}{2}(1-\theta_k),\ c_k=\tfrac{s}{2}(1+\theta_k).
$$
令 $d_k=z_{k+1}-z_k$，代入 $d_k=-c_kv_k+r_k$ 得
$$
r_k=\theta_k r_{k-1}+\theta_k a_{k-1}v_{k-1},\qquad \theta_k a_{k-1}\asymp \tfrac{s\alpha}{2k}.
$$
所以 $d_k=-c_kv_k+r_k$，$c_k\to s$，$r_k$ 是以 $1/k$ 权重和动量权重 $(j/k)^\alpha$ 累积的 $v_j$ 平均。噪声部分：$\mathbb E\lVert d_k\rVert^2\gtrsim s^2\,\mathbb E\lVert\varepsilon_k\rVert^2$，其中 $\varepsilon_k=v_k-F(w_k)$。任何非衰减步长的一阶格式都有这一项，EAG、FEG、Halpern 同样。

## 2. STORM 误差递推与再注入

$$
\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+\gamma_k\delta_{\xi_k}(w_k)+(1-\gamma_k)\big[\delta_{\xi_k}(w_k)-\delta_{\xi_k}(w_{k-1})\big].
$$
第三项条件均值为零，二阶矩在最坏实例上 $\asymp L_\Delta^2\mathbb E\lVert d_{k-1}\rVert^2\gtrsim L_\Delta^2 s^2 E_{k-1}$，$E_k:=\mathbb E\lVert\varepsilon_k\rVert^2$。于是
$$
E_k\ \gtrsim\ \big[(1-\gamma_k)^2+cL_\Delta^2 s^2\big]E_{k-1}+\gamma_k^2\sigma^2 .
$$
$\gamma_k=c_0/k$、$s$ 为常数时，$k>2c_0/(cL_\Delta^2s^2)$ 后方括号大于 1，$E_k$ 不衰减，直到被 $4\sigma^2$ 的上限封住。STORM 退化为无方差缩减。

## 3. 自洽条件与家族曲线

$E_k\to0$ 要求 $L_\Delta^2 s_k^2\lesssim\gamma_k$。取 $\gamma_k\asymp k^{-\theta}$、$s_k\asymp k^{-\theta/2}/L_\Delta$：
- 随机项 $E_k\asymp\gamma_k\sigma^2\asymp\sigma^2k^{-\theta}$；
- 确定项 $\asymp 1/(\sum_{j\le N}s_j)^2\asymp N^{\theta-2}$。

$\theta=1$ 即 VRAF：$1/N+\sigma^2/N$，且 $L_\Delta^2\alpha_k^2\asymp1/k\asymp\gamma_k$ 恰在临界。$\theta\to0$ 得 $1/N^2+\sigma^2$。端点 $(2,0)$ 不在这条曲线上。

核对：VRAF 的 $\mathbb E\lVert\Delta z_k\rVert^2\asymp\alpha_k^2E_k+\beta_k^2\asymp\sigma^2/(\bar L^2k^2)+1/k^2$，再注入 $L_\Delta^2\sigma^2/(\bar L^2k^2)\le\gamma_k^2\sigma^2$，与 $E_k\asymp\sigma^2/k$ 一致。

## 4. 含义

- 解释了 Lee–Kim 为何取衰减步长，以及为何 2026 年 9 月无人做出交集：在 STORM 型 fixed-query 家族内，VRAF 的 $\theta=1$ 是唯一随机项最优的点。
- 可做成定理：在一个具体实例（例如 $\delta_\xi(z)=\sigma\xi\varphi(z)$，$\varphi$ 有界且 $L_\Delta/\sigma$-Lipschitz）上证明 STORM 族的下界，得到 "VRAF 在其家族内最优"。待做。
- 出路一：$L_\Delta=0$ 的加性噪声子类。此时同样本差分精确，$v_k=F(z_k)+\varepsilon_k$，$\varepsilon_k=(1-\gamma_k)\varepsilon_{k-1}+\gamma_k\delta_k$ 与轨迹解耦，再注入项消失。Thm 5.1 的难例取 $L_\Delta=L=3$，对该子类不适用；$(2,0)$ 乃至更好的点均未被排除。待验证。
- 出路二：不以 STORM 为估计器的 fixed-query 结构。目前没有候选。

## 对 2026-10-28 两份摘要的修正

- "旧证明要求 $E_k\lesssim k^{-3}$"：那是让噪声项也达到 $1/N^2$ 的条件；目标 $\sigma^2/N$ 只需 $E_k\lesssim k^{-2}$，STORM 差一个幂次而非两个。
- "VRAF 把权重从 $k^2$ 降为 $k$"：按该说法 $\sum_{k\le N}k\cdot\sigma^2/k\,/N=\sigma^2$，复现不了 $\sigma^2/N$。VRAF 的实际机制是上面第 3 节的临界步长。
- 我此前说 "Fast OGDA 把非衰减系数放在差分上，所以有机会"：只看了 $\gamma_k\delta_k$ 部分，漏了 $L_\Delta^2\lVert d_{k-1}\rVert^2$ 的再注入；第 1 节表明差分结构经动量累积后仍等价于增量带 $-sv_k$。
