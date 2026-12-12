**结论：S5–S6 的 summation-by-parts 与能量吸收代数成立，因此它确实把 PART 3 的直接 bookkeeping 门槛从 $$q>4$$ 改进到充分条件 $$q>3$$。需要修正的重点是 S7 的“常数显式”、S8 对启动常数的处理，以及 S13、S14、S16 的结论范围。**

## 逐项核查

1. **S1：正确。** PART 1 §1.1 中，$$y_k,w_k$$ 在抽取 $$\mathcal B_k$$ 前已由历史量计算，因此对 $$\mathcal F_k$$ 可测；$$g_k=\widehat F_k(w_k)$$ 是当前 batch 的响应，进入下一步时作为存储值使用。每步 $$b_k$$ 次 query。

2. **S2：正确，需限定“无偏”的对象。** PART 1 §1.2 的恒等式给出
   $$
   g_k-\Bigl(1-\frac{\rho}{t_k}\Bigr)g_{k-1}
   =\widehat F_k(w_k)-\Bigl(1-\frac{\rho}{t_k}\Bigr)\widehat F_k(w_{k-1}).
   $$
   因为两个评价点都对 $$\mathcal F_k$$ 可测，右边在给定 $$\mathcal F_k$$ 后对真组合无偏，且没有更新循环；它正是 PART 2 (3.1) 的 STORM 递推，取 $$c=\rho$$。**单独的 $$g_k$$ 不必条件无偏**，无偏的是上式组合及其 innovation。

3. **S3：结论正确，表述应改成“无偏性不再保证”。** 若先用当前 batch 计算依赖它的 $$w_k$$，则一般不能把 $$\mathbb E_k\widehat F_k(w_k)$$ 换成 $$F(w_k)$$。某些 oracle 或迭代点上 bias 可能恰为零，但 basic assumptions 不足以保证这一点，也不给出 bias 界。PART 1 §1.3 的 STOP 应限定为“不能据此建立一般无偏性”，而非断言每个实例都必有非零 bias。

4. **S4：正确。** PART 1 Lemma 2.1 中 $$w_k$$ 对 $$\mathcal F_k$$ 可测，所以
   $$
   \mathbb E_k\varepsilon_k=0,\qquad
   \mathbb E_k\lVert\varepsilon_k\rVert^2\le \frac{\sigma^2}{b_k}.
   $$
   Resolvent 的 nonexpansiveness 给出 $$\lVert e_k\rVert\le s\lVert\varepsilon_k\rVert$$。把 $$z_{k+1}-z^\star=(\hat z_{k+1}-z^\star)+e_k$$ 代入 E1，predictable 项条件均值为零，剩余项绝对值至多 $$s\lVert\varepsilon_k\rVert^2$$，得到所列 E1 上界。

5. **S5：正确，恒等式核对通过。** PART 1 Lemma 2.2 使用
   $$
   \mathrm{E2}=-H_{k+1}+2st_k\beta_k\langle\Delta_k,\varepsilon_{k-1}\rangle.
   $$
   再由 PART 2 (3.5) 得
   $$
   t_k\beta_k\Delta_k
   =k\beta_k\Delta_{k-1}
   -\rho s\beta_kv_{k+1}
   -s\beta_k(t_k-\rho)(v_{k+1}-v_k).
   $$
   展开 $$t_{k-1}\beta_{k-1}$$ 后，
   $$
   k\beta_k-t_{k-1}\beta_{k-1}
   =-\omega_5k-\omega_7,
   $$
   因为 $$\omega_5=(\alpha-2)\omega_0$$、$$\omega_7=(\alpha-1)(2\omega_6-\omega_0)$$。故
   $$
   \mathrm{E2}=-(H_{k+1}-H_k)+T_k,
   $$
   其中 $$\varepsilon_{k-1}$$ 分别配对 $$O(k)\Delta_{k-1}$$、$$O(k)v_{k+1}$$、$$O(k^2)(v_{k+1}-v_k)$$。这是 pathwise 恒等式，不依赖估计量分布。

6. **S6：正确。** PART 1 Proposition 2.3 的 deterministic 系数为
   $$
   a_k=\frac{16(\rho-1)^2\lambda^2}{c_3(k+1)^{3/2}}
   +\frac{8\tau}{\omega_0^2k^{3/2}},
   $$
   与 batch schedule 无关且可和。关键的三项 Young 估计分别留下 $$O(k^{3/2})\lVert\varepsilon_{k-1}\rVert^2$$、$$O(k)\lVert\varepsilon_{k-1}\rVert^2$$、$$O(k^2)\lVert\varepsilon_{k-1}\rVert^2$$；最后一项消耗 $$\frac12\theta_1s^2k^2\lVert v_{k+1}-v_k\rVert^2$$。辅助能量增量至多再消耗四分之一，仍留下四分之一的该 dissipation。旧的 $$-c_Hk^2\lVert\varepsilon_{k-1}\rVert^2$$ 被丢弃，因此最终保留 $$C_\pi k^2\lVert\varepsilon_{k-1}\rVert^2$$，没有被完全吸收。对新误差用 $$\mathbb E_k\lVert\varepsilon_k\rVert^2\le\sigma^2/b_k$$，即得 Proposition 2.3 的条件递推。$$\mathcal V_k\ge0$$ 来自单调性及各个非负二次项。

7. **S7：可修正。** 递推全期望后确实得到所列末端界和权重阶数。逐项重编号为
   $$
   \frac{C_\pi k^2\sigma^2}{b_{k-1}}
   +\frac{[c_H(k+1)^2+4(\rho-1)\lambda s^2]\sigma^2}{b_k}.
   $$
   对 $$j=k-1$$ 或 $$j=k$$ 重编号，再乘离散 Gronwall 因子 $$\Pi$$，读数项由 PART 2 (3.7) 的残差分解给出 $$3(j+1)^2$$ 项。因此 $$w_j\asymp j^2$$。但 $$C_R'\Pi\,\mathbb E\Phi_{k_\sharp}$$ 不是已给出的显式常数；笔记也承认 $$k_\sharp$$ 与启动能量没有显式界。应把“常数显式”改为“显式依赖于启动能量的界”，并将启动界列为待补。

8. **S8：可修正。** 固定批次的上界形式为 $$C_0(b)/K^2+C_w\sigma^2K/b$$。在 $$N=bK$$ 下，若把 $$C_0$$ 当常数，令两项平衡可得
   $$
   K^4=\frac{C_0N}{C_w\sigma^2},\qquad
   \text{上界}=2\sigma\sqrt{\frac{C_0C_w}{N}}.
   $$
   但 $$C_0=C_R'\Pi\,\mathbb E\Phi_{k_\sharp}$$ 依赖启动阶段的 batch 大小 $$b$$，所以该代入目前是隐式的。可用对所有 $$b\ge1$$ 有效的统一启动上界 $$\bar C_0$$ 替换 $$C_0(b)$$，再作相同平衡；有限步启动量原则上可由方差界统一控制，但 PART 1 未完成这一步。

9. **S9：正确，解释限于该上界。** 由 $$w_j/b_j\asymp j^{2-q}$$，部分和在 $$q<3$$ 时为 $$O(K^{3-q})$$，在 $$q=3$$ 时为 $$O(\log K)$$，在 $$q>3$$ 时有界。除以 $$K^2$$ 得 PART 1 Corollary 3.2 的三种速率。$$q\le1$$ 时只是这个上界不趋于零，不能由此断定实际算法的残差不收敛。

10. **S10：正确。** 在 $$A=0$$、$$F=LJ$$ 且 $$J$$ 为正交旋转时，
    $$
    z_{k+1}=\hat z_{k+1}-s\bar\xi_k.
    $$
    给定 $$\mathcal F_k$$ 后，确定项与 batch 均值噪声交叉项期望为零，并且 $$J$$ 保范数，因此
    $$
    \mathbb E_k\lVert F(z_{k+1})\rVert^2
    =\lVert LJ\hat z_{k+1}\rVert^2
    +s^2L^2\frac{\sigma^2}{b_k}
    \ge s^2L^2\frac{\sigma^2}{b_k}.
    $$
    若要求每个 last iterate 都满足 $$O(K^{-2})$$，该 instance 强制 $$b_k\gtrsim k^2$$。结论针对该 last-iterate 残差，不涵盖 best iterate 或随机输出。

11. **S11：正确。** PART 1 Lemma 4.2 中，$$u_{k+1}$$ 对 $$\varepsilon_k$$ 的系数是
    $$
    -s\bigl(\omega_0(k+1)+2\lambda\bigr).
    $$
    对能量各项收集二次系数得到所列 $$N_k$$；其首项由
    $$
    \frac{s^2}{2}\omega_0^2k^2+
    \frac{s^2}{2}\omega_0\tau k^2
    =s^2\omega_0k^2
    $$
    给出，因为 $$\omega_0+\tau=2$$。故 leading order 确为 $$\omega_0s^2k^2$$。

12. **S12：正确标为 GAP。** 现有下界给出多项式 schedule 下必要条件 $$q\ge2$$，S7 给出充分条件 $$q>3$$。这两项不能判定 $$2\le q\le3$$ 的实际算法表现。

13. **S13：正确，但只限于直接 Young bookkeeping。** 由 PART 2 (3.5)，$$\Delta_k$$ 含有约 $$\Delta_{k-1}$$ 的 momentum 分量；E2 的系数约为 $$k^2$$。直接估计产生
    $$
    Ck^2\lVert\Delta_{k-1}\rVert\lVert\varepsilon_{k-1}\rVert
    \le \eta k\lVert\Delta_{k-1}\rVert^2+
    C_\eta k^3\lVert\varepsilon_{k-1}\rVert^2.
    $$
    剩余 forcing 的和要求 $$\sum_k k^3/b_k<\infty$$，即 $$q>4$$。这复现 PART 3 Remark “plain mini-batch”中对该直接估计路线的判断；它不构成算法的必要阈值。PART 1 Lemma 2.2 消去 momentum 分量后得到 $$q>3$$ 的充分分析，二者没有矛盾。

14. **S14：可修正。** PART 1 Proposition 4.4 的关键方差界成立：
    $$
    \mathbb E_k\lVert m_k\rVert^2
    =\frac1{b_k}\mathbb E_\xi
    \left\lVert\delta_\xi(w_k)
    -\Bigl(1-\frac{\rho}{t_k}\Bigr)\delta_\xi(w_{k-1})\right\rVert^2
    \le\frac{4\sigma^2}{b_k}.
    $$
    将此界代入 PART 2 Proposition 5.4 的误差项估计，forcing 阶为 $$t_k^{2+\nu}/b_k$$，固定 $$\nu>0$$ 时需要 $$q>3+\nu$$。由于 $$\nu$$ 可取任意小正数，对每个 $$q>3$$ 可选合适的 $$\nu$$，所以此证明给出的总体阈值也是 $$q>3$$。这支持“现有基本假设证明没有优于 S7 的阈值”；它不证明 same-sample STORM 的实际性能一定不优于 stored-response，也不排除以别的分析得到更强结果。PART 1 关于 constant batch 下误差量级 $$k\sigma^2/b$$ 的递推说明也只在 innovation 方差有相应下界时达到该量级。

15. **S15：正确。** 在 MSS 下，PART 2 (3.2) 控制 same-sample 两点差分的方差；取 $$c=\rho>1$$ 并使用 PART 2 Theorem 6.1，任意 $$q>1$$ 可选 $$\nu\in(0,\min\{q-1,2(\rho-1)\})$$。这是额外假设下的充分保证，不能移用于 basic assumptions。

16. **S16：可修正。** 对 skew-linear $$F$$，任意确定性 $$x,y$$ 都有 $$\langle Fx-Fy,x-y\rangle=0$$，所以该假设推出
    $$
    \mathbb E_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2=0.
    $$
    因而每一对确定性点的噪声在几乎处处意义下相等，即噪声作为 $$L^2$$ 随机变量不依赖点。要进一步说存在一个对所有点同时成立的 sample-path additive 表示，需要共同零测集或样本路径正则性；PART 1 当前表述省略了这个版本条件。

## 总体判定与确切缺口

核心推导链 S5–S7 在给定参数窗口和 PART 2 的确定性一步不等式下成立；S5 的权重确为 $$O(k),O(k),O(k^2)$$，S6 的最后一项留下 $$O(k^2)\lVert\varepsilon_{k-1}\rVert^2$$ forcing，求和后得到 $$w_j\asymp j^2$$ 和 $$q>3$$ 的充分条件。PART 3 的 $$q>4$$ 是直接估计路线的门槛；S5 的恒等式补上了该路线缺少的抵消。

确切缺口是：

- **S7：** 未给出 $$k_\sharp$$ 和 $$\mathbb E\Phi_{k_\sharp}$$ 的显式可计算上界。
- **S8：** constant-batch 调 horizon 时尚未消除启动常数对 $$b$$ 的依赖；需统一启动界。
- **S12：** $$2\le q\le3$$ 的算法实际表现未定。
- **S13：** $$q>4$$ 只描述直接 bookkeeping 路线，不能解释为必要条件。
- **S14：** 基本假设下已证明的是充分条件；“STORM 不会更好”若指算法本身，缺少下界。
- **S16：** 从逐点几乎处处相等到共同 sample-path additive 表示，需要额外的可测性或正则性条件。
- **PART 1 §3 的 a.s. 推论与 §1.3 的适应性 bias：** 分别仍需完整的 Robbins–Siegmund 移植论证与一个具体 bias 反例，当前文字只给出方向性判断。

**核心要点：S5–S6 的抵消与吸收代数成立，$q>3$ 是已证充分阈值；显式启动常数、$q\in[2,3]$ 的性能和若干范围表述仍需补齐。**