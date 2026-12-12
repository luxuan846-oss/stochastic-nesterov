**C2、C3 已有明确先例；C5 原句的量词过强。当前可支持的组合新意，是特定 Fast OGDA–STORM 递推在一般 monotone Lipschitz equation 上，以 $$q>1$$ 同时得到 a.s. last-iterate 速率和弱收敛。**

另有一项影响 C1 定位的发现：**moving-anchor Popov Version 2 的一般参数形式，经指定参数和匹配初始化后，可以重写为我们的 Fast OGDA 更新。** 该文尚未证明这一 Popov 方案的随机收敛结果，但不能将其简单归为“递推结构不同”。

本次没有读取 carbon 的结果文件。以下“未发现”指已取得并核对的原文；末尾列出仍影响完整查新结论的原文缺口。

| 声明 | 裁定 | 依据与最早已核实先例 | 原文位置 |
|---|---|---|---|
| **C1 算法** | **附加条件下成立** | 当前稿件实现的是 $$A=0$$ 的 Fast OGDA–STORM，未包含 Fast RFB 定理。未发现与其 **STORM 更新、三个系数、查询点和参数组全部一致**的已发表随机算法。deterministic Fast OGDA 本身已有；moving-anchor Popov Version 2 的一般形式可以包含其更新。 | 本文 [Algorithm 1 与 momentum form](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:1871)；Boţ–Csetnek–Nguyen，Algorithm 2、(52)，2023-11-29 online；Alcala–Chow–Sunkula，[v1，2025-06-08，§5](https://arxiv.org/abs/2506.07290v1)。 |
| **C2 速率** | **附加条件下成立，但单独不构成新意** | 本文 Theorem 7.1(c) 确实给出两个查询序列的 residual norm 为 a.s. $$o(1/k)$$。一般 monotone Lipschitz 有限维问题已有 **VFOG/VAPEG v1，2025-08-22，Theorem 3.2(b)**。更早的 cocoercive、随机 block-coordinate 情形已有 **ARCOG v4，2025-01-27，Theorem 4.3(iii)**。 | 本文 [Theorem 7.1](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:1911)；[VFOG v1，Theorem 3.2，(25)](https://arxiv.org/html/2508.16791v1#S3.SS2)；[ARCOG v4，Theorem 4.3](https://arxiv.org/html/2301.03113v4)。 |
| **C3 迭代点** | **附加条件下成立，但单独不构成新意** | 本文 Theorem 7.1(d) 是 separable Hilbert space 中两个序列 a.s. 弱收敛到同一个随机解。随机 fixed-point/splitting 算法的这一结论至少在 **Combettes–Pesquet v1，2014-04-29，Theorem 3.2、Corollary 3.4** 中已有。VAPEG Theorem 3.2(c) 也给出有限维 a.s. iterate convergence。 | 本文同上；[Combettes–Pesquet v1，pp. 8–11](https://arxiv.org/pdf/1404.7536v1)；VAPEG Theorem 3.2(c)。 |
| **C4 门槛** | **附加条件下成立** | 对本文 Algorithm 1，在完整 oracle、sampling 和参数条件下，$$q>1$$ 足够；无需额外要求 $$2c>1+q$$。未发现这一**精确算法与结论组合**的先例。但脱离 C1 后，$$q>1$$ 的 a.s. residual 保证可以由已有 mean-square bound 配合输出策略推出，不能作为算法无关的首次发现。 | 本文 Theorem 7.1、[where q enters](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:1974)；Lee–Kim，[Theorem 4.1](https://arxiv.org/abs/2609.35631v1)。后文给出推导。 |
| **C5 下界** | **存在错误：原句缺少必要量词** | “任何算法都达不到”若指每个实例，结论错误。本文实际证明：对每个符合 fresh-sample 预算的算法，在 Gaussian location family 中，对 Lebesgue 几乎处处的参数，达到该 a.s. little-o 速率的概率为零。只有针对本文 Algorithm 1，Proposition 9.12 才去掉 exceptional parameter set。未发现与这一 a.s.、fresh-sample、允许重复查询的完整表述相同的先例。 | 本文 [Theorem 9.10、Corollary 9.11 与其后说明](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:2465)；[Proposition 9.12](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:2500)。 |

**C1 的消元结果如下。** 比较时，$$g^k$$ 表示各候选自己的算子值或 estimator；其查询点、sample coupling 和储存方式仍须一致。对含 resolvent 的候选，先检查 $$A=0$$ 的必要特例；这一特例的系数不匹配，便不能认定它与本文算法相同。

1. **本文的比较基准。**

将 Algorithm 1 的 extrapolation 代入最后一步，得到

$$
z^{k+1}
=
z^k+\frac{k}{k+\alpha}(z^k-z^{k-1})
-\frac{\alpha s}{2(k+\alpha)}v_k
-\frac{sk}{k+\alpha}(v_k-v_{k-1}).
$$

三个系数依次为

$$
\left(
\frac{k}{k+\alpha},
\frac{\alpha s}{2(k+\alpha)},
\frac{sk}{k+\alpha}
\right).
$$

其中 $$v_k$$ 估计的是 $$V(\bar z^k)$$。展开差分后，当前 estimator 的总系数为

$$
s\theta_k=\frac{s(2k+\alpha)}{2(k+\alpha)}.
$$

这一点用于排除若干只有相似 momentum 的候选。

2. **moving-anchor Popov Version 2：一般形式可以精确匹配更新。**

为避免与本文 extrapolation 混淆，将原文的 moving anchor 记作 $$a^k$$。取原文 §5 Version 2 的负号：

$$
y^k=\beta_k a^k+(1-\beta_k)x^k-\eta_k g^{k-1},
$$

$$
x^{k+1}=\beta_k a^k+(1-\beta_k)x^k-\eta_k g^k,
\qquad
a^{k+1}=a^k-\gamma_{k+1}g^k.
$$

这里原文使用 $$g^k=G(y^k)$$。由上一步主更新，

$$
\beta_{k-1}a^{k-1}
=
x^k-(1-\beta_{k-1})x^{k-1}
+\eta_{k-1}g^{k-1}.
$$

代入 anchor 更新后，

$$
x^{k+1}
=
x^k+
\frac{\beta_k(1-\beta_{k-1})}{\beta_{k-1}}
(x^k-x^{k-1})
-\eta_k g^k
+
\left(
\frac{\beta_k\eta_{k-1}}{\beta_{k-1}}
-\beta_k\gamma_k
\right)g^{k-1}.
$$

现在取

$$
\beta_k=\frac{\alpha-1}{k+\alpha},
\qquad
\eta_k=\frac{s(2k+\alpha)}{2(k+\alpha)},
\qquad
\gamma_k=\frac{s(\alpha-2)}{2(\alpha-1)}.
$$

则

$$
\frac{\beta_k(1-\beta_{k-1})}{\beta_{k-1}}
=\frac{k}{k+\alpha},
$$

$$
\frac{\beta_k\eta_{k-1}}{\beta_{k-1}}-\beta_k\gamma_k
=\frac{sk}{k+\alpha}.
$$

三个系数因此全部匹配。再用

$$
y^k=x^{k+1}+\eta_k(g^k-g^{k-1}),
$$

便得到本文的 extrapolation 公式。

**裁定：在上述参数和匹配初始化下，Version 2 的 deterministic 更新与本文的 deterministic Fast OGDA 更新相同。** 这一代数关系对任意共享序列 $$g^k$$ 都成立；但原文 §5 没有定义本文的 STORM estimator，也没有完成这两个 Popov 版本的 convergence analysis。原文 Theorem 4.9 分析的是 stochastic moving-anchor **EAG-V**，不能移用为 Version 2 的定理。

出处：[§5 的两种 Popov 更新及 §5.1 Discussion](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/novelty-20261201/2506.07290.txt:1542)。

3. **VAPEG：额外的旧算子差分项确实存在。**

取原文 $$T=0$$，使用其参数 $$t_k=k+s+1$$。其 anchor 消元给出

$$
t_k\hat x^k
=
(t_k+t_{k-1}-s)x^k-(t_{k-1}-s)x^{k-1}
+t_{k-1}\eta g^{k-1}
-
(t_{k-1}\beta_{k-1}+\gamma_{k-1})g^{k-2}.
$$

在 monotone 参数组中，记

$$
B=\frac{3(s-2)\eta}{16(s-1)}>0.
$$

原文 (19) 给出

$$
t_k\beta_k=B(k+1)-\gamma_k,
\qquad
t_{k-1}\beta_{k-1}+\gamma_{k-1}=Bk.
$$

于是

$$
y^k
=
x^k+\frac{k}{t_k}(x^k-x^{k-1})
-\frac{\eta+\gamma_k-B}{t_k}g^{k-1}
+\frac{Bk}{t_k}(g^{k-1}-g^{k-2}),
$$

$$
x^{k+1}=y^k-\eta(g^k-g^{k-1}).
$$

继续消去 $$y^k$$，令 $$d_k=(\eta+\gamma_k-B)/t_k$$，得到

$$
x^{k+1}
=
x^k+\frac{k}{t_k}(x^k-x^{k-1})
-d_k g^k
-(\eta-d_k)(g^k-g^{k-1})
+\frac{Bk}{t_k}(g^{k-1}-g^{k-2}).
$$

**裁定：原判定成立。** 在原文定理参数下，最后一项不能消失。即使取本文 $$\alpha=s+1$$ 匹配 momentum，也不能得到本文的三项递推。其 correction 系数是常数 $$\eta$$，本文则为 $$s\theta_k$$。

出处：[VAPEG scheme、(14)、(19)](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/vfog.txt:533)。

4. **AFP：算子差分与 momentum 的比例不同。**

原文更新为

$$
x^{k+1}=y^k-\eta_k g^k,
\qquad
z^{k+1}=z^k-\frac{\gamma}{s}\eta_k g^k,
$$

$$
y^{k+1}=\frac{t_k-s}{t_k}x^{k+1}+\frac{s}{t_k}z^{k+1}.
$$

由上一步第三式消去 $$z^k$$，再消去 $$x^k$$：

$$
t_k y^{k+1}
=
(t_k+t_{k-1}-s)y^k-(t_{k-1}-s)y^{k-1}
-(t_k-s+\gamma)\eta_k g^k
+(t_{k-1}-s)\eta_{k-1}g^{k-1}.
$$

代入原文 (4) 的 $$t_{k-1}=t_k-1$$ 与 $$\eta_k=\eta t_k/[2(t_k-s)]$$：

$$
y^{k+1}
=
y^k+\frac{t_k-s-1}{t_k}(y^k-y^{k-1})
-
\left(
\frac{\eta}{2t_k}+\frac{\eta\gamma}{2(t_k-s)}
\right)g^k
-\frac{\eta(t_k-1)}{2t_k}(g^k-g^{k-1}).
$$

差分系数除以 momentum 系数为

$$
\frac{\eta(t_k-1)}{2(t_k-s-1)},
$$

随 $$k$$ 变化；本文这一比例恒为 $$s$$。**原文参数组不匹配 C1。** AFP Theorem 2 已有 a.s. residual 速率，但其作用算子满足 cocoercivity-type 条件。

出处：[(AFP)、Lemma 1 的 (4)、Theorem 2](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/novelty-20261201/2512.13547.txt:330)。

5. **VFOSA：anchor 消元后仍不匹配三个系数。**

将其 forward-backward residual estimator 记为 $$g^k$$。原文更新给出

$$
z^k=t_{k-1}x^k-(t_{k-1}-1)x^{k-1}
+(t_{k-1}-\nu)\eta_{k-1}g^{k-1}.
$$

代入下一步，并使用 $$\eta_k=2\beta(t_k-1)/(t_k-\nu)$$：

$$
x^{k+1}
=
x^k+\frac{t_{k-1}-1}{t_k}(x^k-x^{k-1})
-
\left(
\eta_k-\frac{2\beta(t_{k-1}-1)}{t_k}
\right)g^k
-\frac{2\beta(t_{k-1}-1)}{t_k}(g^k-g^{k-1}).
$$

原文参数为 $$t_k=\mu(k+r)$$、$$\nu=\mu/2$$。即使允许平移迭代指标，匹配 momentum 和差分系数后，匹配算子本身的系数还要求

$$
(\mu+2\nu-1)t_k-\nu(\mu+1)=0
\quad\text{对所有 }k.
$$

这与 $$\nu=\mu/2>0$$ 不相容。

**裁定：VFOSA 的原文参数组不匹配 C1。** VFOSA− 还作用于其变换后的 backward-forward residual，不能省略作用算子的差别。

出处：[VFOSA+ scheme](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/novelty-20261201/VFOSA_JMLR2025.txt:925)、Theorem 12 的 (33)。

6. **VR-FKM、ARCOG、OMS：系数匹配只可能落在原文排除的边界。**

先去掉 block mask，并令 estimator 等于其目标算子表达式。VR-FKM 的参数代入后为

$$
x^{k+1}
=
x^k+\frac{k}{k+r+2}(x^k-x^{k-1})
-\frac{2\beta r}{k+r+2}Gx^k
-\frac{2\beta k}{k+r+2}(Gx^k-Gx^{k-1}).
$$

匹配本文 momentum 和差分系数要求

$$
\alpha=r+2,\qquad s=2\beta.
$$

再匹配算子本身的系数要求 $$2r=r+2$$，即 $$r=2$$。原文定理要求 $$r>2$$。

ARCOG 将上述 $$2\beta$$ 换成 $$\omega$$；OMS 经一次指标平移后具有同一系数关系。**三者均不在其定理参数范围内匹配 C1。** 此外，它们估计的对象、查询点和随机化方式也不同于本文储存的 STORM 序列。

出处：[VR-FKM，(VFKM)、Theorem 1 的 (19)](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/vr_fast_km.txt:554)；ARCOG Theorem 2 的 (23)；OMS Theorem 4.1 的 (48)。

7. **FFP：同样保留旧算子差分。**

对 distributed FFP 的 $$T=0$$ 特例，使用原文 Lemma 3.2 的参数

$$
t_{k+1}=t_k+1,\qquad
\beta_k=\frac{c_1\eta(t_k-r)}{t_k},
\qquad
\gamma_k=1,
$$

消去 anchor 后得到

$$
y^k
=
x^k+\frac{t_k-r-1}{t_k}(x^k-x^{k-1})
-\frac{\eta+\nu_{k-1}-c_1\eta}{t_k}g^{k-1}
+\frac{c_1\eta(t_k-r-1)}{t_k}(g^{k-1}-g^{k-2}),
$$

$$
x^{k+1}=y^k-\eta(g^k-g^{k-1}).
$$

原文 $$c_1>0$$，旧差分项持续存在。**不匹配 C1；该文的相关方案还是 deterministic。**

出处：[(FFP)、Lemma 3.2 的 (8)](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/novelty-20261201/2609.14953.txt:645)。

8. **fixed-anchor Halpern 家族：统一消元即可逐项排除。**

对

$$
x^{k+1}=\beta_k x^0+(1-\beta_k)x^k-\eta_k g^k,
$$

由上一轮解出 $$x^0$$ 后，有

$$
x^{k+1}
=
x^k+
\frac{\beta_k(1-\beta_{k-1})}{\beta_{k-1}}
(x^k-x^{k-1})
-
\left(
\eta_k-\frac{\beta_k\eta_{k-1}}{\beta_{k-1}}
\right)g^k
-\frac{\beta_k\eta_{k-1}}{\beta_{k-1}}
(g^k-g^{k-1}).
$$

这一计算适用于下列候选的无约束特例：

| 候选及原文位置 | 代入后的关键差别 |
|---|---|
| **GOMA**，(GOMA)、stochastic scheme (14) | 原文 $$\beta_k=a/(k+b)$$。匹配 momentum 后，进一步同时匹配两个算子系数只能得到本文 $$\alpha=2$$，与 $$\alpha>2$$ 不符。stochastic theorem 使用的 exploration 参数为零。 |
| **Lee–Kim VRAF**，Theorem 4.1 | 步长为 $$\Theta(k^{-1/2})$$，无法匹配本文当前 estimator 的总系数 $$s\theta_k\to s>0$$。 |
| **Kim–Alacaoglu STORM proximal Halpern**，Algorithm 2、Theorem 3.2 | 步长为 $$1/(H\sqrt{k+1})$$；其结论是 expected residual 的 $$O(k^{-1/2})$$。 |
| **STORM–FBF–Halpern**，2602.05531，Algorithm 4 | 无约束时最终更新可写成上述形式，但有效步长为 $$\tau_k\gamma_k$$，随 $$k$$ 衰减；算子值还在本轮 extragradient 点上重新抽样。 |
| **STORM–EG–Halpern**，2504.09951，(4.19)、Theorem 4.6 | 同样存在本轮第二个 oracle 值及衰减的有效步长。不能把它当成储存的上一轮 estimator 差分。 |
| **Markovian PAGE–Halpern**，2608.15966，(11) | anchor 权重为 $$1/(k+1)$$，且 estimator 使用 PAGE refresh/difference 和 Markov blocks；不匹配本文参数及 STORM 递推。 |
| **VR-GHAL**，2607.09097，(FixHal) | 在每个阶段固定 anchor 参数，再逐阶段调整；无本文逐步变化的三个系数。 |
| **Shehu 的 anchored iteration**，2610.00295，(1)–(2) | 属于上述 fixed-anchor 形式；原文 schedule 和 estimator 不给出 C1。 |
| **Pischke–Powell sHM**，2411.04845，(sHM) | 消元后仍含两个非线性映射的复合；其 $$U=\mathrm{Id}$$ 特例退化为上述 stochastic Halpern，而非本文更新。 |

对含 nonlinear resolvent、projection 的完整方案，不能将这些算子当作线性映射继续消元。上表使用的是判断 C1 所需的无约束必要特例。

9. **S-Dual-OHM 与 Stochastic Dual Halpern：缺少算子本身项。**

原文共同形式为

$$
x^{k+1}
=
x^k+m_{N-k}\bigl(\widehat T_kx^k-\widehat T_{k-1}x^{k-1}\bigr).
$$

令其 residual estimate 为 $$g^k=x^k-\widehat T_kx^k$$，立即得到

$$
x^{k+1}
=
x^k+m_{N-k}(x^k-x^{k-1})
-m_{N-k}(g^k-g^{k-1}).
$$

其三个系数为

$$
(m_{N-k},\,0,\,m_{N-k}).
$$

**算子本身项为零，且 schedule 依赖终点 horizon，不匹配 C1。** 对一般 monotone inclusion，Dual-Anchor 的 approximate resolvent 还需要 inner iterations。

出处：[Dual-Anchor，§2 的 S-Dual-OHM](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/readings/sources/dual_anchor.txt:186)；2610.26484，Algorithm 1。

10. **其余含 momentum、extrapolation 或相关辅助状态的候选。**

下表给出消元后阻止匹配 C1 的具体项。表中步骤均按各文自己的参数和 oracle 使用方式解释。

| 候选 | 消元过程或保留项 | 裁定与原文位置 |
|---|---|---|
| **Stochastic Ravine、Lei–Shanbhag accelerated SGD、Zhang Nesterov SA** | 从 $$w^k=y^k-h_k g^k$$、$$y^{k+1}=w^k+\vartheta_k(w^k-w^{k-1})$$，得到 $$y^{k+1}=y^k+\vartheta_k(y^k-y^{k-1})-[(1+\vartheta_k)h_k-\vartheta_kh_{k-1}]g^k-\vartheta_kh_{k-1}(g^k-g^{k-1})$$。 | 匹配本文 momentum 和差分系数会迫使 $$h_{k-1}=s$$，继而算子本身系数为常数 $$s$$，不匹配 $$\alpha s/[2(k+\alpha)]$$。原文分别为 RAG scheme、Algorithm 2、§1.2。 |
| **Lei–Shanbhag heavy-ball SGD** | 已是 $$x^{k+1}=x^k+\beta(x^k-x^{k-1})-\alpha g^k$$。 | 常数 momentum、没有 operator-difference 项。Algorithm 3、(12)。 |
| **Wu stochastic Nesterov** | 代入 look-ahead 后为 $$\Theta_{k+1}=\Theta_k+\beta(\Theta_k-\Theta_{k-1})-\gamma G(\Theta_k+\beta(\Theta_k-\Theta_{k-1}),X_{k+1})$$。 | 常数 momentum；研究目标是 invariant law。2609.31303，(1)。 |
| **SNAG** | 消去其 auxiliary sequence 后，主更新当前 gradient 的总系数仍是固定的原文步长 $$s$$；另有上一轮 gradient 项。 | 无法匹配随 $$k$$ 增大的 $$s\theta_k$$；原文 a.s. 加速结论作用于 objective value，并使用 SGC。2410.07870，Algorithm 2、Theorem 4。 |
| **stochastic FISTA** | 在无 prox 误差、无 nonsmooth term 时，将 $$x^k-y^{k-1}=-\gamma_{k-1}g^{k-1}$$ 代入 extrapolation，得到 $$x^{k+1}=x^k+\beta_k(x^k-x^{k-1})-\gamma_k g^k+(1-t_{k-1}/(\rho t_k))\gamma_{k-1}g^{k-1}$$。 | 原文要求 $$\gamma_k$$ nonincreasing；匹配本文却要求 $$\gamma_k=s\theta_k$$ strictly increasing。2511.12665，Algorithm 1.5、(1.7)。 |
| **S-IGAHD** | 将 (40) 代入最后 gradient step，得到 $$x^{k+1}=x^k+(1-\alpha/k)(x^k-x^{k-1})-\beta_k\sqrt{s_k}G_k^x+\beta_k\sqrt{s_{k-1}}(1-1/k)G_k^{x^-}-s_kG_k^y$$。 | 三个分别抽样、作用于不同点的 gradient estimates，不能合成本文储存的两个 estimator。2509.19561，Algorithm 2、(39)–(41)。 |
| **DI-SRIFBF** | 两次 inertia 给出 $$y^k=x^k+[\beta_k+\gamma_k(1+\beta_k)](x^k-x^{k-1})-\gamma_k\beta_{k-1}(x^{k-1}-x^{k-2})$$；当 $$A=0$$，最后一步为 $$x^{k+1}=y^k-\rho_k\lambda_kW_k$$。 | 保留 $$x^{k-2}$$，并使用两组独立 batch。Algorithm 1、(3.1)。 |
| **stochastic iKM** | 令 $$\widehat G_k=\mathrm{Id}-\widehat T_k$$，代入两次 extrapolation 得 $$x^{k+1}=x^k+[(1-\lambda_k)\alpha_k+\lambda_k\beta_k](x^k-x^{k-1})-\lambda_k\widehat G_k(x^k+\beta_k(x^k-x^{k-1}))$$。 | 没有本文的 stored-estimator difference。Appendix A 的 Proposition 1 建立的是特定初始化与参数下的 **deterministic Fast KM** 表示，不能推出随机 Fast OGDA–STORM 等价。2609.28543，(4)、(20)–(22)。 |
| **Bregman VR** | 取 Euclidean geometry、无约束且 nonsmooth term 为零，得到 $$x^{k+1}=x^k+(\gamma-1)(x^k-x^{k-1})-\alpha\Delta_k$$。 | 原文 $$0<\gamma\le1$$，momentum 非正；estimator 另含 snapshot。2511.16007，Algorithm 1。 |
| **Anderson(1)-SEG** | 无约束时，代入两次 EG 和 mixing 后为 $$x^{k+1}=x^k-\lambda_k t_k H_{\eta^k}(x^k-t_kH_{\xi^k}(x^k))$$，其中 $$\lambda_k$$ 由 safeguard 决定。 | 没有本文的跨迭代 Nesterov momentum，mixing 发生在本轮点之间。2605.25837，Algorithm 1、(8)。 |
| **VR-Adam-SHANG** | 消去 corrected iterate 与 auxiliary point 后，算子系数仍含随机 preconditioner $$p_k^{-1}$$；auxiliary projection 还产生一个投影位移项。 | 三个确定性系数不成立。即使使用同类 STORM estimator，也不是 C1。2611.11277，Algorithm 1、(8)。 |
| **HCMM-1/2** | 未触发 clipping 的常参数特例中，消去 momentum 可得位置 momentum 加上 stochastic Hessian-vector correction；完整算法还保留 clipping 或 normalization。 | 既有 Hessian oracle，又有不同的随机更新机制，不匹配 C1。Cai–Alghunaim–Sayed，Algorithm 1、(15)。 |
| **SAVREP-m / SAVREP** | 将 Euclidean prox 展开后，主更新仍含随机 snapshot $$w^k$$；gradient 部分还依赖 $$\bar w^k$$ 和 auxiliary averaging sequence。 | 两个相邻主迭代点不足以消去这些状态；原文没有本文的三个系数。Huang–Wang–Zhang，(15)、(37)。 |
| **stochastic operator extrapolation / VFRBS / VrFRBS** | SOE 的无约束形式为 $$x^{k+1}=x^k-\eta_k g^k-\eta_k\lambda_k(g^k-g^{k-1})$$；VrFRBS 用 $$2Gx^k-Gx^{k-1}$$。 | momentum 系数为零。2609.04188，Algorithm 2、(3.18)；2603.15576，(7)、VrFRBS；2406.00937，VFR/VFRBS。 |

PS-EG/PS-OGDA、Popov Mirror-Prox、普通 SEG、ExtraPAGE 等候选中的 extragradient、reflection 或 snapshot 不自动产生本文的 Nesterov 系数。上述区别发生在更新式本身。连续时间 ODE/SDE 的 inertia 也不能直接认定为 C1 的离散随机算法。

**我们自己的声明需要收窄以下六处。**

1. **C2–C4 的问题类应写为当前稿件已经证明的 equation 情形。**

Theorem 7.1 的作用对象是 separable Hilbert space 上的 monotone、Lipschitz、everywhere-defined 单值算子 $$V$$，且 $$\operatorname{zer}V\neq\varnothing$$。当前定理没有处理一般 $$A\neq0$$。

oracle 除无偏和 bounded variance 外，还要求 same-sample access，以及

$$
\mathbb E_\xi
\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2
\le
L_\Delta^2\lVert x-y\rVert^2.
$$

各 batch 是 fresh i.i.d. samples，初始点 deterministic。出处：[Assumptions A1–A3](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:1823)。

2. **C4 必须保留 $$c>1$$，但不要附加主定理不需要的条件。**

完整参数条件为

$$
\alpha>2,\qquad
0<s<\frac1{2L},\qquad
\gamma_k=\frac{c}{k+\alpha},\qquad
c>1,
$$

$$
b_k=\left\lceil\bar b(k+\alpha)^q\right\rceil,
\qquad
\bar b>0,\qquad q>1.
$$

证明选择

$$
0<\nu<\min\{q-1,\,2(c-1)\}.
$$

额外条件 $$2c>1+q$$ 只用于更强的 estimator mean-square bound；它不是 a.s. residual 结论的条件。步长限制只显式使用 $$L$$，但估计常数仍依赖 $$L_\Delta$$、$$q$$、$$c$$ 和 batch scale。

3. **C1 的新意应落在随机 estimator 与完整保证的结合。**

deterministic Fast OGDA 已有，moving-anchor Popov 的一般形式又能表示同一更新。因而不能用“首次引入这种 momentum 与 operator-difference 结构”支撑新意。

目前核对支持的表述是：**对该特定 Fast OGDA–STORM 更新，在上述一般 monotone oracle 条件下，以 $$q>1$$ 同时建立 a.s. residual little-o 速率和 Hilbert-space 弱收敛。** 未发现匹配这一完整组合的先例。

4. **单独的 C4 可以由已有定理推导，不能扩大为所有算法层面的首次门槛。**

这是本次从 Lee–Kim Theorem 4.1 推出的 **corollary**，原文没有直接这样陈述。

在 $$A=0$$ 的有限维设定，VRAF 给出

$$
\mathbb E\lVert V(x_N)\rVert^2\le\frac{C}{N+2}.
$$

按每个外层时刻可用的 fresh samples 继续运行该算法。只在 $$k=2^m$$ 保存一次输出，在相邻两个保存时刻之间保持该输出。由于

$$
n_k=\sum_{j=0}^k b_j\asymp k^{q+1},
$$

有

$$
\sum_{m=0}^{\infty}
\mathbb E\!\left[
4^m\lVert V(x_{n_{2^m}})\rVert^2
\right]
\le
C'\sum_{m=0}^{\infty}2^{-(q-1)m}
<\infty
\qquad(q>1).
$$

故 $$2^m\lVert V(x_{n_{2^m}})\rVert\to0$$ a.s.。令 $$z^k=x_{n_{2^m}}$$，其中 $$2^m\le k<2^{m+1}$$，则

$$
k\lVert V(z^k)\rVert
\le
2^{m+1}\lVert V(x_{n_{2^m}})\rVert
\longrightarrow0
\quad\text{a.s.}
$$

这个构造满足相应 fresh-sample 预算，但会在一个外层时刻执行多个内部更新，并保持阶段性输出。**它不提供本文 C1 的单步结构，也不提供 C3。** 因而组合贡献仍有区别，算法无关的 C4 首创表述则过宽。

5. **C5 应明确写成以下量词。**

对每个 $$\mathsf A\in\mathcal A(b)$$，若

$$
\liminf_{k\to\infty}\frac{n_k}{k^2}<\infty,
$$

则存在依赖于算法的 Lebesgue null set $$N_{\mathsf A}$$，使得在具有正噪声方差的 Gaussian location family 上，

$$
\mathbb P_\theta
\left(
k\lVert V_\theta(z^k)\rVert\to0
\right)=0
\qquad
\text{for every }\theta\notin N_{\mathsf A}.
$$

算法类允许 adaptive randomized queries，也允许反复查询已经储存的 samples；它不允许通过额外信息直接获得未知参数。

原句不能解释为“每个算法在每个实例上均失败”。固定输出某个预定点的算法，在该点恰好为解的实例上就成功。稿件在 Theorem 9.10 后已经明确说明了这个例外。

6. **tightness 只限于对应目标和 schedule 类。**

对 polynomial batch schedules，$$q>1$$ 对本文 a.s. residual little-o 保证具有所述必要性与充分性。以下结论没有由这一 lower bound 得到：

- $$q=1$$ 时不可能有 mean-square $$O(k^{-2})$$；
- $$q>1$$ 是所有 summability statements 的必要条件；
- $$c>1$$ 已经证明为算法成功的必要条件；
- 对所有非 polynomial schedules，$$n_k/k^2\to\infty$$ 已经充分。

这些边界在 [Remark 9.13](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex:2522) 大体写对了；任务书 C5 和稿件 introduction 中压缩的 lower-bound 表格应保留相应限定。

**证据表与种子记录需要更正或补充以下条目。**

1. **补入 moving-anchor Popov 的精确参数匹配。**  
   仅记载“§5 没有完成 convergence analysis”仍不充分。Version 2 的一般形式与 Fast OGDA 更新存在上述代数关系。另一方面，不能把 EAG-V 的 Theorem 4.9 当作 Popov Version 2 的随机定理。

2. **给 a.s. 结果单独记录出现版本，不能沿用论文最早 arXiv 日期。**

   | 文献 | 已核实的版本差异 |
   |---|---|
   | ARCOG | v3，2023-09-23，Theorem 5(c) 是 **squared residual** 的 a.s. $$o(1/k)$$，即 norm 的 $$o(k^{-1/2})$$；v4，2025-01-27，Theorem 4.3(iii) 才明确给出 C2。 |
   | VR-FKM | v1，2024-06-04，不能作为其 a.s. C2 的出处；v2，2025-03-20，Theorem 6 已有该结果；当前 v4 对应 Theorem 2。 |
   | VFOSA | arXiv v1，2025-04-17，Theorem 12 已有 a.s. 结果；JMLR 2025 年 11 月版本对应 Theorem 14。 |
   | VFOG/VAPEG | v1，2025-08-22，Theorem 3.2 已有 C2 与 finite-dimensional iterate convergence；不能把它们推迟到 2026 年 v2。v1 与 v2 的参数条件不同。 |

   ARCOG 的差异可直接核对 [v3 Theorem 5(c)](https://arxiv.org/pdf/2301.03113v3) 与 [v4 Theorem 4.3](https://arxiv.org/html/2301.03113v4)。

3. **修正 VAPEG 的定理编号。**  
   [种子表第 56 行](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/memory/notes/lit-seed-list-20261125.md:56) 将 v2 记作 “Thm 2/Cor 1”。当前 v2 应引用 **Theorem 3.2、Corollary 3.4**。

4. **将“文献需要 $$q>3$$”限定为具体 sufficient batch construction。**  
   VAPEG Corollary 3.4 的 plain mini-batch 方案使用 $$k^{3+\nu}$$。VFOSA Remark 15 讨论 estimator variance decay 以及特定 SVRG/SARAH 的 **mega-batch**。这些结果没有证明一般随机加速方法必须使用 $$q>3$$。  
   [项目状态中的相关概括](/Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/core/PROJECT_STATUS.md:38) 也应采用这一限定。

5. **保留 residual、算子条件和随机来源的区别。**  
   VFOSA 的 forward-backward residual、ARCOG 的 block-coordinate 随机性、VR-FKM/OMS 的 average cocoercivity、SNAG/Ravine 的 objective value，都不能不加条件地替换为本题一般 monotone equation 的 additive-noise residual norm。

6. **Lee–Kim lower bound 应继续按其实际范围引用。**  
   Theorem 5.1 允许重复查询旧 stochastic operators，不能称为仅适用于 fixed-query algorithms。它讨论 finite-time expected residual 与 oracle-query complexity，不能直接充当本文 a.s. sampling-schedule lower bound。种子表已有这项更正，应保留。

7. **三个直接相关候选仍应标“待验证”。**

   | 候选 | 当前缺口 |
   |---|---|
   | *Inertial Stochastic Reflected Forward Backward Method with Applications to Traffic Network Problems*，DOI `10.1007/s10957-025-02779-1` | 作者应为 **Chinedu Izuchukwu、Timilehin Opeyemi Alakoya、Salissou Moutari、Shengda Zeng**；证据表的末位作者和标题有误。找到原文入口，但本次未稳定取得足够的算法与定理页，不能完成三个系数的核对。[作者机构记录](https://pure.qub.ac.uk/en/publications/inertial-stochastic-reflected-forward-backward-method-with-applic/) |
   | *A Single-Projection Inertial Method with Explicit Safeguard for Stochastic Variational Inequalities*，DOI `10.1007/s10915-026-03498-z` | 缺可核对的完整算法及参数定理。 |
   | *Stochastic inertial projection-extrapolation method: A damped approach with applications*，DOI `10.1016/j.cam.2026.118109` | 缺可核对的完整算法及参数定理。 |

这些原文缺口尚未解除，因此目前支持“**在已核对文献中未发现精确组合先例**”，不足以支持不加范围的“首次”。