# Momentum / Nesterov 是否具有“隐式方差缩减”：文献核查报告

## 核心判断

截至 **2026 年 12 月 6 日**，我核查到的全文定理并不支持下面这个普遍命题：

> 在**加性、持续非零的 stochastic-gradient noise** 下，仅靠 ordinary heavy-ball / Nesterov momentum，使用**常步长、固定 batch、每步 fresh plain mini-batch**，即可使 last iterate 的随机误差或残差渐近消失。

相反，现有严格结果呈现出四种不同机制。第一类是 **interpolation / multiplicative noise**：随机梯度方差本身随 \(\lVert\nabla f(x)\rVert\) 或 \(\lVert x-x^*\rVert\) 消失，因此常步长 Nesterov 可以收敛甚至加速；这里的“方差缩减”主要来自噪声模型，而不是 momentum 对持续加性噪声的滤除。Vaswani–Bach–Schmidt、Liu–Belkin 和 AGNES 属于这一类。citeturn493516view1turn819344view2turn520963view1

第二类真正证明 estimator variance 随时间衰减，但**改变了 estimator**。Arnold et al. 的 Implicit Gradient Transport（IGT）在等 Hessian quadratic 上，把 fresh gradient 查询到一个外推位置；STORM 则用同一个 sample 同时计算 \(x_t\) 与 \(x_{t-1}\) 的梯度差。它们都不是用户设定的 plain mini-batch current-point oracle。citeturn819344view4turn520963view2

第三类使用**iterate averaging**。Jain et al. 在 genuine additive label noise 下取得 \(O(\sigma^2d/n)\) 的 variance term，但输出是 tail-averaged iterate，而非 last iterate。citeturn520963view3turn469796view2

第四类直接得到相反结论：ordinary momentum 在持续噪声下具有 stationary noise floor，或者 sample complexity 并不优于 SGD。Arnold et al. 对 ordinary increasing momentum 明确指出常步长下不收敛；Can et al. 证明 stochastic Nesterov 收敛到 invariant distribution；Ganesh et al. 对 persistent-noise quadratics 给出 SHB/ASG sample-complexity lower bound；Mohammadi–Razaviyayn–Jovanović 系列则定量刻画 acceleration 与 noise amplification 的 tradeoff。citeturn819344view3turn730867view1turn463402view1turn512420academia4turn283930academia48

因此，**没有发现与用户给出的线性实例下界发生逻辑冲突的已核实定理**。尤其要注意：假设

\[
\mathbb{E}\!\left[\lVert \widehat F(z)-F(z)\rVert^2\mid z\right]\le \sigma^2
\]

只是 variance upper bound，本身并不保证噪声持续非零。用户的下界使用的是一个具有 positive persistent noise 的具体实例。interpolation / multiplicative-noise 文献允许方差在解处变为零，因此不受该实例下界约束。

## 总表

表中的“支持隐式方差缩减”严格区分三件事：更新方向的单步 variance 下降、estimator error 渐近为零、以及 optimization error 收敛。只有论文定理实际证明相应性质时才标“是”。

| 作者 | 标题 | 会议/期刊与年份 | arXiv | 问题类型 | 噪声模型 | 步长 | batch | 结论类型 | 定理编号 | 支持“momentum 本身隐式方差缩减” | 与用户下界关系 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Arnold et al. | *Reducing the variance in online optimization by transporting past gradients* | NeurIPS 2019 | 1906.03532 | strongly convex quadratic；equal Hessian | additive i.i.d.，covariance \(\preceq BI\) | constant \(\alpha=1/L\) | 1 fresh sample | last iterate，mean square \(O(1/t)\) | Prop. 3.1；Prop. 3.3 | **IGT 是；ordinary momentum 否** | **不冲突**：IGT 在外推位置查询 gradient，不是 plain current-point estimator；论文还明确指出 ordinary increasing momentum + constant step 不收敛。citeturn819344view4turn819344view3 |
| Cutkosky & Mehta | *Momentum Improves Normalized SGD* | ICML 2020 | 2002.03305 | smooth nonconvex minimization，normalized SGD | additive bounded variance | horizon-dependent tuning | batch 1 | expected **average** gradient norm | Thm. 1 | **有限意义支持**：momentum estimator error 被平滑，但 theorem 未证明固定参数下 variance \(\to0\) | **不冲突**：\(\eta,\beta\) 依赖 horizon \(T\)，目标为 average stationarity，不是 fixed-step last iterate。citeturn819344view6turn849697academia36 |
| Kidambi et al. | *On the insufficiency of existing momentum schemes for stochastic optimization* | ICLR 2018 | 1803.05591 | special linear least squares | interpolation；noise vanishes at optimum | constant | 1 | expected last-iterate lower bound | Prop. 3 | **否** | **不适用但方向一致**：HB 无 acceleration；不是 persistent additive noise。NAG 的对应结论在该文中仅实验观察。citeturn469796view3 |
| Jain et al. | *Accelerating stochastic gradient descent for least squares regression* | COLT 2018 | 1704.08227 | streaming least squares | 包括 homoscedastic additive label noise | constant algorithm parameters | 1 fresh sample | expectation；**tail average** | Thm. 1；Cor. 2 | **否**：variance reduction 来自 tail averaging | **不冲突**：输出不是 last iterate。citeturn520963view3turn469796view2 |
| Liu & Belkin | *Accelerating SGD with momentum for over-parameterized learning* | ICLR 2020 | 1810.13395 | interpolating quadratic least squares | interpolation / multiplicative-type | constant | fixed mini-batch，可取 1 | last iterate；exponential | Prop. 1；Thm. 1；Thm. 2–3 | **否，若指 momentum 引起**；文中的 AVR 来自 interpolation | **不冲突**：variance 在 optimum 自动为零；ordinary Nesterov 反而有 non-acceleration/divergence result。citeturn819344view0turn819344view2 |
| Vaswani, Bach, Schmidt | *Fast and Faster Convergence of SGD for Over-Parameterized Models and an Accelerated Perceptron* | AISTATS 2019 | 1810.07288 | smooth convex / strongly convex | Strong Growth Condition，必然具有 interpolation 特征 | constant | stochastic sample | expected last iterate | Thm. 1；Thm. 2 | **否，若指 additive-noise filtering** | **不冲突**：SGC 强制 stochastic gradient 在 optimum 消失。citeturn493516view1turn493516view2 |
| Gupta, Siegel, Wojtowytsch | *Nesterov acceleration despite very noisy gradients* | NeurIPS 2024 | 2302.05515 | smooth convex / strongly convex | **multiplicative noise** | constant \(\eta\)；convex case vanishing damping \(\rho_n\) | 1 | expected last iterate function value | Thm. 3；Thm. 4 | **只在 multiplicative model 下可说 momentum averages noise** | **不冲突**：noise variance \(\le\sigma^2\lVert\nabla f\rVert^2\)，在解处为零。citeturn520963view1turn729002view1 |
| Cutkosky & Orabona | *Momentum-Based Variance Reduction in Non-Convex SGD* | NeurIPS 2019 | 1905.10018 | smooth nonconvex | bounded stochastic-gradient noise | adaptive/decreasing effective step | 1 fresh sample，但两次 gradient evaluation | random iterate / average gradient norm | Lemma 2；Thm. 1 | **是，但属于显式 estimator correction** | **不适用**：同一 \(\xi_t\) 同时出现在 \(\nabla f(x_t,\xi_t)-\nabla f(x_{t-1},\xi_t)\)。citeturn520963view2turn729002view4turn729002view5 |
| Can, Gurbuzbalaban, Zhu | *Accelerated Linear Convergence of Stochastic Momentum Methods in Wasserstein Distances* | ICML 2019 | 1901.07445 | strongly convex；quadratic 有精确结果 | centered persistent additive gradient noise，bounded second moment | constant | oracle per step | distribution \(\to\) invariant law；last-iterate expected error has floor | Thm. 4；7；8 | **否** | **一致**：constant-step stochastic NAG 不收敛到 deterministic optimum，而到 stationary distribution / nonzero floor。citeturn730867view0turn730867view1turn730867view2 |
| Ganesh et al. | *Does Momentum Help in Stochastic Optimization? A Sample Complexity Analysis* | UAI 2023 | 2110.15547 | positive-definite quadratic / linear stochastic approximation | martingale-difference **persistent noise**，conditional covariance \(\succeq KI\) | constant | one noisy oracle/step | expected last-iterate MSE sample-complexity lower bound | Thm. 2.5 | **否** | **高度一致**：persistent noise 下 SHB/ASG 无 universal sample-complexity gain。citeturn463402view1 |
| Wang et al. | *The Marginal Value of Momentum for Small Learning Rate SGD* | ICLR 2024 | 2307.15196 | general noisy-gradient oracle；small-learning-rate regime | state-dependent stochastic noise；finite moments | small constant / scaled schedules | SGD sample | weak distributional approximation | Thm. 3.5 | **单步 update variance 是；总轨迹 variance 否** | **一致**：单步方向变平滑不意味着 endpoint stochasticity 消失。citeturn822227view2turn822227view3turn849697academia35 |
| Mohammadi, Razaviyayn, Jovanović | *Robustness of accelerated first-order algorithms…*；*Tradeoffs between convergence rate and noise amplification…* | 2019 preprint；IEEE TAC 2025 | 1905.11011；2209.11920 | smooth strongly convex；quadratic 精确分析 | additive white gradient / iterate noise | constant | 每步 noisy gradient | steady-state mean-square variance | 多个 robustness / lower-bound results | **否** | **一致**：acceleration 与 noise amplification 存在定量 tradeoff，steady-state variance 一般不为零。citeturn512420academia4turn283930academia48 |

这里最容易造成误读的是 Cutkosky–Mehta 的题目和摘要。摘要确实称 momentum “removes the need for large batch sizes”，但 **Theorem 1 并没有证明 ordinary fixed-parameter momentum 在 additive noise 下使 last-iterate variance 消失**；其 \(\alpha\) 与 \(\eta\) 按总 horizon \(T\) 选择，结论是平均 gradient norm。citeturn819344view6turn520963view0

## 明确提出 variance reduction 的论文

### Arnold et al.：真正的 implicit gradient transport，不是 ordinary momentum

这是与“implicit variance reduction”这个词最接近、也最需要区分的论文。作者首先分析 ordinary momentum，并发现增加 momentum 并不能消除 constant-step noise。正文的结论非常直接：

> “increasing momentum does not lead to a convergent algorithm … using a constant stepsize.” citeturn819344view3

随后论文引入 **Implicit Gradient Transport（IGT，隐式梯度输运）**。核心假设 Assumption 3.1 是每个 sample loss 都是 quadratic，并且具有**完全相同的 Hessian \(H\)**。算法并非在当前 \(\theta_t\) 查询新 gradient，而是在

\[
\theta_t+t(\theta_t-\theta_{t-1})
\]

这个外推位置使用新 sample。这个结构使旧 gradient estimate 可以被“transport”到当前点。citeturn819344view4

Proposition 3.1 的全部核心前提是：\(f\) 为 positive-definite quadratic；最大 Hessian eigenvalue 为 \(L\)，condition number 为 \(\kappa\)；stochastic gradient 满足

\[
g(\theta,x)=g(\theta)+\varepsilon,
\]

其中 \(\varepsilon\) 为 i.i.d. additive noise，covariance \(\preceq BI\)；step size \(\alpha=1/L\)。其 last iterate 满足 deterministic contraction 加 \(O(1/t)\) variance term。原文短句为：

> “Eq. IGT with stepsize \(\alpha=1/L\) leads to iterates…” citeturn819344view4turn469796view1

这确实是**constant step + batch 1 + additive persistent noise + last iterate mean-square convergence** 的正面结果。但是它不是“momentum 自己过滤 fresh current-point noise”的结果。关键是 oracle evaluation point 被改变，使 estimator 在 equal-Hessian quadratic 上等价于逐步构造 full-gradient average。因此它与用户 plain mini-batch OGDA/Fast RFB 下界不冲突。citeturn469796view1

Proposition 3.3 进一步对 Heavyball-IGT 声称存在 constant hyperparameters，使 squared bias linear decay，variance 为 \(\widetilde O(1/t)\)；仍继承 equal-Hessian IGT 结构，不是 ordinary heavy-ball。citeturn469796view1

### Cutkosky & Mehta：momentum 帮助 normalized SGD，但 theorem 不是“variance 消失”

论文的 assumptions 是：\(F\) smooth、lower bounded，stochastic oracle i.i.d. 且

\[
\mathbb{E}\lVert\nabla f(w,\xi)-\nabla F(w)\rVert^2\le \sigma^2.
\]

其 normalized momentum 为 exponential moving average 后对方向归一化。Theorem 1 令

\[
\alpha=\min\!\left\{\frac{\sqrt{RL}}{\sigma\sqrt T},1\right\},
\qquad
\beta=1-\alpha,
\]

并使用随 \(T\) 调节的 step parameter；结论针对

\[
\frac1T\sum_{t=1}^{T}\mathbb{E}\lVert\nabla F(w_t)\rVert,
\]

而不是 \(w_T\) 或 estimator variance。原文为：

> “Then the average norm of \(\|\nabla F(\bar w_t)\|\) satisfies…” citeturn819344view6

证明中定义 momentum estimation error

\[
\widehat\varepsilon_t=m_t-\nabla F(w_t),
\]

并利用时间平均降低 independent noise 的贡献，但还存在 stale-gradient drift term。论文因此证明了**small batch 足以达到 normalized-SGD stationarity rate**，不能被引用为“固定 momentum + fixed constant step 使 additive stochastic noise 渐近消失”。citeturn819344view6turn520963view0

值得注意的是，该文自己介绍 Arnold et al. 时，确实推导了 equal-Hessian IGT estimator 的 variance 为 \(\sigma^2/(t+1)\)，并立即限定“current theoretical analysis is limited to convex quadratic objectives”。citeturn520963view0

### Cutkosky & Orabona：STORM 是明确的 variance reduction，但依赖 same-sample correction

STORM 的 estimator 为

\[
d_{t+1}
=
\nabla f(x_{t+1},\xi_{t+1})
+
(1-a_{t+1})
\left(
d_t-\nabla f(x_t,\xi_{t+1})
\right).
\]

因此同一个 \(\xi_{t+1}\) 同时用于 \(x_{t+1}\) 与 \(x_t\)。论文明确说这是 “a variant of momentum” 并“provably reduce[s] the variance”。citeturn520963view2

Lemma 2 给出 estimator error \(\varepsilon_t=d_t-\nabla F(x_t)\) 的递推控制；Theorem 1 在 smooth nonconvex assumptions 下，输出 uniformly random iterate \(\widehat x\)，得到 stochastic case 约 \(T^{-1/3}\) 的 expected gradient-norm rate。Algorithm 1 本身也明确规定最终理论输出为随机选取的 iterate，而“in practice” 才使用 \(x_T\)。citeturn729002view4turn729002view5turn520963view2

所以 STORM 是适合作为用户所说的**“显式对照”**：它表明若希望在 persistent noise 下让 estimator error 真正衰减，需要额外利用 noise correlation，即 same-sample gradient difference；ordinary fresh mini-batch momentum 没有这项 cancellation。

## interpolation 与 multiplicative noise 下的正面 acceleration

### Vaswani, Bach, Schmidt：Nesterov acceleration 的关键是 Strong Growth Condition

论文定义 **Strong Growth Condition（SGC）**：

\[
\mathbb{E}_z\lVert\nabla f(w,z)\rVert^2
\le
\rho\lVert\nabla f(w)\rVert^2.
\]

因此一旦 \(\nabla f(w^*)=0\)，stochastic gradient 也必须 almost surely 为零。作者自己明确指出 SGC necessarily implies interpolation。citeturn493516view2

Theorem 1 在 \(L\)-smooth、\(\mu\)-strongly convex、SGC(\(\rho\)) 下，以 constant step

\[
\eta=\frac{1}{\rho L}
\]

给出 Nesterov stochastic scheme 的 expected last-iterate accelerated rate

\[
\mathbb{E}[f(w_{k+1})-f(w^*)]
\le
\left(1-\sqrt{\frac{\mu}{\rho^2L}}\right)^k C_0.
\]

原文短句为：

> “SGD with Nesterov acceleration … results in the following convergence rate.” citeturn493516view1

Theorem 2 对 convex case 给出 \(O(1/k^2)\) expected function-value rate，同样使用 constant stochastic-gradient step。citeturn493516view1

这不是 persistent additive noise 下 momentum 的 implicit variance reduction。**噪声模型已经规定 variance 随 signal 消失。**

### Liu & Belkin：Automatic Variance Reduction 来自 interpolation，而不是 momentum

这篇论文确实使用了 **Automatic Variance Reduction（AVR）** 这个强烈的表述，但 Proposition 1 把来源写得非常清楚。在 interpolating square loss 中，

\[
\widetilde\nabla_m f(w)
=
\widetilde H_m(w-w^*),
\]

并且

\[
\operatorname{Var}[\widetilde\nabla_m f(w)]
\preceq
\lVert w-w^*\rVert^2
\mathbb{E}\!\left[(\widetilde H_m-H)^2\right].
\]

也就是说，variance reduction 是 **interpolation geometry 的性质**，普通 SGD 本身已经享有；不是 Nesterov averaging 创造出来的。原文为：

> “A key property of interpolation is Automatic Variance Reduction.” citeturn819344view2

更重要的是，该文 Theorem 1 标题就是 **“Non-acceleration of SGD+Nesterov”**。在其 component-decoupled interpolating quadratic model 上，对任意 \(\eta>0\)、\(\gamma\in(0,1)\)，ordinary SGD+Nesterov 要么不稳定，要么只能达到与 SGD 同阶的 \(1-O(1/\kappa)\) contraction；Corollary 1 对 \(\eta=1/L_1\)、\(\gamma\in[0.6,1]\) 给出 divergence。citeturn819344view0turn819344view1

其真正加速的方法 MaSS 加入额外 compensation term。因此这篇论文其实是**反对“ordinary Nesterov 自身足够进行 stochastic acceleration”**的重要证据。

### AGNES：vanishing damping 可以在 arbitrary multiplicative noise 下加速

AGNES 与用户的 vanishing-damping 结构形式上最接近。其 Section 3.1 假设 stochastic oracle unbiased，并满足

\[
\mathbb{E}_{\omega}
\lVert g(x,\omega)-\nabla f(x)\rVert^2
\le
\sigma^2\lVert\nabla f(x)\rVert^2.
\]

这是纯 **multiplicative noise scaling（乘性噪声缩放）**，不是 additive bounded variance。citeturn520963view1

Theorem 3 对 convex \(L\)-smooth objective 使用 constant gradient step \(\eta\)、constant correction parameter \(\alpha\)，但 momentum damping

\[
\rho_n=\frac{n}{n+1+a_0},
\]

即 \(\rho_n\to1\)。在适当参数条件下，

\[
\mathbb{E}[f(x_n)-f(x^*)]=O(n^{-2}).
\]

截图中的 theorem statement 明确给出了该 last-iterate expectation bound。citeturn469796view0

Theorem 4 在 \(\mu\)-strongly convex 情形选择 constant \(\eta,\alpha,\rho\)，得到 accelerated linear convergence；作者解释 \(\rho\) 靠近 1 时会更长时间平均过去 gradients。citeturn729002view1

但是这个结果**完全不反驳**用户的 additive-noise lower bound，因为在 \(x^*\) 处

\[
\nabla f(x^*)=0
\quad\Longrightarrow\quad
\mathbb{E}\lVert g(x^*,\omega)-\nabla f(x^*)\rVert^2=0.
\]

这里没有每一步持续注入 fixed-scale fresh noise。实际上同一论文对 ordinary NAG 的分析还显示，当 multiplicative noise ratio \(\sigma\ge1\) 时其 Lyapunov guarantee 已经失效；AGNES 是通过额外 parameter \(\alpha\) 修正这种敏感性，而不是证明 arbitrary noise 下 ordinary Nesterov 自动 variance reduction。citeturn469796view0turn520963view1

## additive persistent noise 下的反面结果

### Kidambi et al.：HB 不具有 universal stochastic acceleration

理论反例是 noiseless-label interpolating linear regression，

\[
y=\langle w^*,x\rangle,
\]

所以 stochastic-gradient noise 在 \(w^*\) 处消失。Proposition 3 对任意 HB stepsize \(\delta\) 和 momentum \(\alpha\in[0,1]\)，构造实例使其 expected last-iterate objective error 至少按

\[
\exp(-500t/\kappa)
\]

级别衰减，因此仍需要 \(\Omega(\kappa\log(1/\varepsilon))\) samples/iterations；文中 ASGD 在同一实例达到 \(O(\sqrt{\kappa}\log(1/\varepsilon))\)。citeturn469796view3

尤其需要纠正一个常见引用错误：**Kidambi et al. 没有给 ordinary NAG 对应的理论 lower bound**。论文明确说 NAG 在该实例上的类似表现是 empirical observation。citeturn469796view3

所以它支持“ordinary momentum 不能普遍加速 stochastic optimization”，但不能直接证明用户所需的 persistent-additive-noise floor。

### Jain et al.：additive noise 可以消失，但靠 tail averaging

Jain et al. 考虑 streaming least squares。A1 要求 feature 的 second/fourth moments finite；A2 要求

\[
H=\mathbb{E}[aa^\top]\succ0.
\]

在 optimum 处令 \(\varepsilon=b-\langle a,x^*\rangle\)，gradient-noise covariance 为

\[
\Sigma=\mathbb{E}[\varepsilon^2aa^\top],
\]

并以最小 \(\sigma^2\) 使 \(\Sigma\preceq\sigma^2H\) 定义 noise level。论文特别指出，在 homoscedastic additive-label-noise 情形，\(\varepsilon\) 独立于 \(a\)，于是 \(\Sigma=\sigma^2H\)。citeturn520963view3

Theorem 1 的 algorithm 具有 constant parameters，但输出明确是

\[
\bar x_{t,n}
=
\frac{1}{n-t}\sum_{j=t+1}^{n}x_j.
\]

其 expected excess risk 中 leading variance term 为

\[
\frac{5\sigma^2d}{n-t}.
\]

原文短句为：

> “ASGD outputs \(\bar x_{t,n}\) satisfying…” citeturn520963view3turn469796view2

因此这是**真实 additive noise 下 variance \(\to0\)** 的重要结果，但机制是 increasing-window tail averaging，不是 last iterate 的 momentum filtering。它与用户 lower bound 完全兼容。

### Can et al.：constant-step Nesterov 收敛到 invariant distribution，而不是 optimum

该文的 stochastic AG oracle 是

\[
\widehat{\nabla}f(y_k)
=
\nabla f(y_k)+\varepsilon_{k+1},
\]

其中 Assumption 2 要求 conditional mean zero、stationary，并满足

\[
\mathbb{E}
[\lVert\varepsilon_k\rVert^2\mid\mathcal F_{k-1}]
\le\sigma^2.
\]

在 quadratic section 进一步假设 \(\varepsilon_k\) i.i.d.。citeturn730867view0

Theorem 4 证明 ASG Markov chain 的 distribution 以 accelerated linear rate 收敛到唯一 stationary distribution \(\pi_{\alpha,\beta}\)，而不是 Dirac mass \(\delta_{x^*}\)。citeturn730867view1

Theorem 8 更直接给出

\[
\mathbb{E}[f(x_k)]-f(x^*)
\le
\frac{L}{2}\operatorname{Tr}(X^*_{\mathrm{AG}})
+
\text{decaying transient}.
\]

第一项就是 steady-state error floor。citeturn730867view2

这与用户线性 monotone-equation lower bound 在机制上高度一致：**每步 fresh additive noise 通过 constant-gain update 注入 last iterate；momentum 改变 transient dynamics 和 stationary covariance，但不能使新注入噪声本身消失。**

### Ganesh et al.：2023 年对 persistent noise 给出 explicit lower bound

这是此次扩展检索中最直接的近年文献。论文统一表示 SGD、SHB、ASG 为 Linear Stochastic Approximation with Momentum。Assumption 2.1 要求 driving matrix \(A\) symmetric positive definite。Assumption 2.2 要求 \(M_n\) 为 martingale-difference sequence，并存在 \(K>0\) 使

\[
\mathbb{E}
[M_{n+1}M_{n+1}^{\top}\mid\mathcal F_n]
\succeq KI
\qquad\text{a.s.}
\]

作者明确称这为 **persistent / non-vanishing noise in all directions**。citeturn463402view1

Theorem 2.5 对任意 constant stepsize \(\alpha>0\)、momentum parameters \(\beta,\eta\in[0,1]\)，给出达到 sufficiently small MSE target \(\varepsilon\) 所需的 lower bound，阶为

\[
\widetilde\Omega\!\left(
\frac{K}{\varepsilon\lambda_{\min}^2}
\right).
\]

同文 Proposition 2.8 / Corollary 2.9 给出 SGD 可匹配这一阶，因此 SHB/ASG 没有 universal sample-complexity advantage。citeturn463402view0turn463402view3

这篇论文不是说“任何固定 stepsize 下永远不能进入某个固定 neighborhood”。它允许根据目标 \(\varepsilon\) 调小 stepsize。其意义是：**persistent noise 迫使 accuracy 与 gain 发生 tradeoff，momentum 不能消除 variance term**。这与用户“固定 \(s>0\) 时存在 nonzero lower floor”的结论方向完全一致，但两者 theorem statement 不等价。

### Wang et al.：单步 direction variance 降低不等于 endpoint variance 降低

ICLR 2024 的 *The Marginal Value of Momentum for Small Learning Rate SGD* 精确澄清了“momentum averages noise”最容易产生的概念混淆。在一个 constant-gradient Gaussian toy model 中，SGDM 单步 update variance 相比 SGD 缩小到

\[
\frac{1-\beta}{1+\beta}\eta^2\sigma^2.
\]

然而 momentum updates 之间产生长程正相关。论文计算发现 endpoint variance 仍以与 SGD 相同的 leading rate 增长，差值仅为 bounded correction。citeturn822227view2

Theorem 3.5 在更一般 noisy-gradient oracle 下证明，在 small-learning-rate regime，SGDM 与适当 rescaled SGD 在有限宏观时间尺度上 weakly approximate each other；constant schedule 时，两者差距为 \(O(\sqrt{\eta/(1-\beta)})\)。citeturn822227view3

因此，**“update direction 看起来更平滑”不能推出“last iterate accumulated noise 更小到零”**。这正是判断“implicit variance reduction”是否与用户下界冲突时必须保持的区分。

### Mohammadi–Razaviyayn–Jovanović：acceleration 与 noise amplification 有根本 tradeoff

2019 的 robustness 工作直接研究 additive white noise 下 strongly convex optimization，并以 optimization variable 的 steady-state mean-square deviation 衡量 robustness。对 strongly convex quadratics，他们显式计算 stationary variance，发现 accelerated schemes 会产生 convergence-speed / noise-amplification tradeoff。citeturn512420academia4

这一工作后来发展为 *Tradeoffs Between Convergence Rate and Noise Amplification for Momentum-Based Accelerated Optimization Algorithms*，arXiv:2209.11920，发表于 IEEE TAC。文章研究包含 HB 和 NAG 的 two-step momentum family，在 additive white gradient/iterate noise 下分析 constant parameters 的 steady-state variance，并证明 rate 与 noise amplification 之间的 lower-bound tradeoff。citeturn283930academia48turn283930search51

这些结果不是用户 monotone-operator residual lower bound 的直接前身，但它们提供了 optimization 文献中十分明确的相反证据：**ordinary momentum 不是持续 additive noise 的自动 variance-reduction mechanism。**

## 近年文献与检索边界

2023–2026 的检索进一步强化了上述分类，而没有找到一个已核实反例。UAI 2023 的 Ganesh et al. 已经把 persistent-noise SHB/NAG 的 bias–variance tradeoff做成 sample-complexity lower bound。ICLR 2024 的 Wang et al. 证明 momentum 可以降低**单步 update variance**，但同时引入 temporal correlation，因此并不导致最终 stochastic trajectory 具有对应的 variance reduction。NeurIPS 2024 的 AGNES 则给出非常强的 stochastic Nesterov acceleration，但明确建立在 multiplicative-noise scaling 上。citeturn463402view1turn822227view2turn729002view1

2025 年的 *Nesterov acceleration in benignly non-convex landscapes* 确实包含 additive 以及 additive-plus-multiplicative stochastic models；本次检索确认了全文与发表信息，但我**没有完成其相关 stochastic theorem 的逐项前提核对，因此不把它作为本报告最终判断的证据**。citeturn283930academia50turn283930search3 2026 年的 *SHANG++: Robust Stochastic Acceleration under Multiplicative Noise* 已发表，并继续研究 MNS 下 Nesterov 对 noise 的敏感性；由于本次只核实到论文全文入口及摘要级结果，未逐条核对 theorem/proof assumptions，也不将其用于“additive constant-noise”结论。citeturn331342academia8turn331342search2

另一个需要限定的检索边界是**问题类别**。上述大多数论文研究 stochastic minimization，即 oracle 是 stochastic gradient。用户研究的是 monotone equation / inclusion，以及 OGDA / Fast RFB。即使某个 optimization theorem 在 stochastic gradient 模型中成立，也不能直接推广为 monotone \(L\)-Lipschitz operator 的 residual theorem。此次检索没有发现一篇已经核实的论文，证明 plain fresh-sample Nesterov/OGDA/Fast-RFB 在 persistent additive operator noise、constant step、fixed batch 下仅靠 momentum 使 last-iterate residual 均方趋于零。

## 对用户下界的最终判定

在用户指定的组合条件——**加性、持续非零的 fresh stochastic noise；unbiased oracle；常步长；固定 batch；无 same-sample gradient-difference correction；无 growing averaging window；关注 last iterate**——下，本次核查**没有发现任何全文定理证明 ordinary heavy-ball / Nesterov momentum 能使 last iterate 收敛到精确解，或使 last-iterate residual 均方趋于零**。

相反，最接近该条件的已核实结果是：

1. Arnold et al. 对 ordinary increasing momentum 直接写道，constant stepsize 加 noise 时 increasing momentum “does not lead to a convergent algorithm”；他们取得 \(O(1/t)\) last-iterate convergence 的 IGT **改变了 gradient query location**。citeturn819344view3turn819344view4
2. Can et al. 的 constant-step stochastic Nesterov 在 additive noise 下收敛到 **invariant distribution**，Theorem 8 保留显式 stationary error term。citeturn730867view1turn730867view2
3. Ganesh et al. 的 Theorem 2.5 在 conditional covariance 有正下界的 persistent-noise quadratic model 下证明 SHB/ASG 无 universal sample-complexity gain，且 noise term 不能被 momentum 消除。citeturn463402view1
4. Wang et al. 说明 momentum 的确可以降低**每一步 update direction variance**，但 accumulated endpoint variance 不会因此按同一比例降低；temporal correlation 抵消了表面的 smoothing benefit。citeturn822227view2

所以，在当前已核实文献范围内，用户的线性实例下界

\[
\mathbb{E}\lVert\text{last-iterate residual}\rVert^2
\ge
\frac{s^2L^2\sigma^2}{b_k}
\]

**没有受到机器学习文献中“momentum implicit variance reduction”结果的反驳**。真正与表面上“constant step + one sample + variance \(\to0\)”最相似的 Arnold IGT，依赖特殊 equal-Hessian transport estimator；Jain et al. 依赖 tail averaging；STORM 依赖 same-sample correction；Vaswani、Liu–Belkin、AGNES 则依赖 interpolation / multiplicative noise，使 oracle variance 本身在解附近消失。citeturn469796view1turn520963view3turn520963view2turn493516view2turn819344view2turn520963view1

因此，如果论文中要精确表述 literature gap，较稳妥的说法不是“已有文献从未发现 momentum 有 variance-reduction effect”，因为这会被 Arnold、STORM、Wang et al. 的结果否定；而应表述为：**已有文献中的 momentum-related variance reduction 要么是单步方向平滑，要么依赖 gradient transport / same-sample correction / iterate averaging，要么建立在 vanishing-noise 的 interpolation or multiplicative model 上。对于 persistent additive noise、constant step、fixed fresh mini-batch 的 plain momentum scheme，没有核实到 last-iterate exact-convergence theorem；已有 quadratic results反而显示 stationary noise floor 或相应 lower bound。** citeturn819344view4turn520963view2turn822227view2turn730867view2turn463402view1