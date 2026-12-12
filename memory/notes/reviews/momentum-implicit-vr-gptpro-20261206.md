# 文献核查彩票登录

ChatGPT · 2026-12-06T15:00:25.365Z
https://chatgpt.com/g/g-p-6ab0f5e14cb881919162485d45ff7ad0-llx-stochastic-nestorv/c/6b157441-6088-83ea-b320-a6918e72d7a0

## 提问

任务：文献核查——机器学习与优化文献中「momentum / Nesterov 隐式方差缩减」的已有结果

【背景】
我们研究单调方程 F(z)=0（及单调包含 0∈F(z)+A(z)），F 单调且 L-Lipschitz，随机 oracle 无偏、方差有界 σ²。算法是 Nesterov 型 momentum（vanishing damping，系数 1-α/(k+α)）的 OGDA / Fast RFB 类方法，常步长 s，每步用 b\_k 个新样本的 plain mini-batch 估计量。我们证明了：在一个线性实例上，对任意参数，last iterate 的均方残差每步都至少为 s²L²σ²/b\_k，因此 batch 有界时不收敛。
需要判断：机器学习文献中是否已有「momentum 或 Nesterov 加速本身具有隐式方差缩减（implicit variance reduction）作用」的结论，以及这些结论与上述下界是否冲突。

【要查的问题】
1. 哪些论文明确提出 momentum（heavy-ball、Nesterov、动量平均）在不增大 batch、不使用 same-sample 修正的情况下降低更新方向的方差或噪声？
2. 哪些论文给出相反结论：随机情形下 Nesterov / momentum 不能加速，或常步长下有噪声下底？
3. 上述结论各自成立的问题类型和噪声模型是什么？

【候选种子（凭记忆，需核实是否存在、结论是否如此）】
- Cutkosky & Mehta, Momentum Improves Normalized SGD（ICML 2020）
- Arnold et al., Reducing the variance in online optimization by transporting past gradients（NeurIPS 2019，implicit gradient transport）
- Kidambi et al., On the insufficiency of existing momentum schemes for stochastic optimization（ICLR 2018）
- Jain, Kakade, Kidambi, Netrapalli, Sidford, Accelerating stochastic gradient descent for least squares regression（COLT 2018）
- Liu & Belkin, Accelerating SGD with momentum for over-parameterized learning（ICLR 2020）
- Gupta et al., Achieving acceleration despite very noisy gradients（AGNES，相对噪声）
- Cutkosky & Orabona, Momentum-based variance reduction in non-convex SGD（NeurIPS 2019，STORM，显式 same-sample 修正，作为「显式」对照）
请同时检索种子之外的相关工作，包括 2023–2026 年的新文献。

【核查要求】
- 只依据全文中的定理、命题、引理及其证明前提；摘要或引言中的表述单独标注「仅摘要/引言」。
- 每条结论给出定理编号和英文原文引句。原文没有明说的推广不要写。
- 区分噪声模型：加性有界方差、相对/乘性噪声（方差随梯度范数缩小）、插值（interpolation）情形、二次/最小二乘的特殊结构。
- 区分步长：常步长还是递减步长；batch：固定还是增长。
- 区分结论类型：期望、高概率、几乎必然；last iterate 还是平均迭代点。
- 无法访问全文的条目标注「未读全文」，不要推测其结论。

【输出格式】
1. 一张总表，列：作者、标题、会议/期刊与年份、arXiv 号、问题类型、噪声模型、步长、batch、结论类型、定理编号、是否支持「隐式方差缩减」、与我们下界的关系（冲突 / 不冲突 / 不适用，并写一句理由）。
2. 每篇一段：定理原文引句及其全部前提。
3. 最后一段：在「加性有界方差 + 常步长 + 固定 batch」这一设定下，是否有任何论文证明 momentum 能让 last iterate 收敛？有的话给出定理原文。

用中文回答，算法名、定理名、论文标题和技术术语保留英文。

---

## 回答

\*\*已有论文证明 momentum 的噪声平均作用，但这些结果不否定你们对指定 plain mini-batch OGDA / Fast RFB 递推的下界。最后一个问题也不能一概回答“没有”：IGT / Heavyball-IGT 在特殊二次结构下，确实给出加性噪声、常步长、每步单样本的 last-iterate 均方收敛定理。\*\*关键是它使用了特殊的 gradient transport，且新噪声进入迭代点的系数随时间减小。[proceedings.neurips.cc](<https://proceedings.neurips.cc/paper/2019/file/1dba5eed8838571e1c80af145184e515-Paper.pdf?utm_source=chatgpt.com>)

以下核查覆盖截至 **2026-12-06** 检索到的相关文献。表中各篇均已阅读全文，并核对定理、算法和证明前提。英文只摘录定位结论所需的短句，其余前提用中文和公式说明。

这里区分三件事：

1. **方向降噪**：历史噪声的加权和具有较小二阶矩。
2. **估计误差趋零**：更新方向与当前真实梯度之间的误差趋零。
3. **last iterate 收敛**：实际末次迭代点的误差或残差趋零。

这三种结论不能互相替代。另将 **same-sample correction** 限定为“用同一样本在不同点计算梯度差”；将 **interpolation** 限定为“各样本损失具有共同极小点，样本梯度在该点为零”。

## 1. 总表

表中的“平均梯度范数”指梯度范数沿时间的平均，**不是平均迭代点的梯度范数**。“不适用”表示有关正面结论的噪声或问题条件不包含你们的持续加性噪声实例。

| 作者 | 标题 | 会议／期刊与年份 | arXiv 号 | 问题类型 | 噪声模型 | 步长 | batch | 结论类型 | 定理编号 | 是否支持“隐式方差缩减” | 与你们下界的关系 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **\[1\] Cutkosky–Mehta** | *Momentum Improves Normalized SGD* | ICML 2020 | [2002.03305](<https://arxiv.org/abs/2002.03305>) | 光滑非凸优化；normalized SGD | 无偏、统一有界方差 | 一次运行内固定，但依赖终点 $T$，随 $T$ 缩小 | 每步 1 个新样本 | 平均期望梯度范数；可对应随机选点 | Theorem 1 | **有限意义支持**：普通 momentum 使 normalized SGD 无需增长 batch | **不冲突**：不是无限轨道上固定正步长的 last-iterate 定理 |
| **\[2\] Arnold et al.** | *Reducing the variance in online optimization by transporting past gradients* | NeurIPS 2019 | [1906.03532](<https://arxiv.org/abs/1906.03532>) | 共同 Hessian 的强凸二次优化 | 加性、零均值 i.i.d. 噪声，协方差有界 | 外层步长固定；估计器权重随时间变化 | 每步 1 个新样本；无 same-sample correction | **last-iterate MSE 趋零** | Propositions 3.1、3.3；Lemma D.1 | **支持，但依赖 IGT transport 和特殊结构** | **不冲突**：新噪声直接系数为 $\alpha/(t+1)$，不是固定 $s$ |
| **\[3\] Liu–Gao–Yin** | *An Improved Analysis of Stochastic Gradient Descent with Momentum* | NeurIPS 2020 | [2007.07989](<https://arxiv.org/abs/2007.07989>) | 光滑优化；普通 SGDM | 无偏、统一有界方差、独立采样 | 固定 | 固定随机梯度／mini-batch | 历史噪声加权和的二阶矩界 | Lemma 1 | **支持方向降噪**；不等于当前梯度估计误差趋零 | **不冲突**：缩小噪声上界不等于消除 last-iterate 误差 |
| **\[4\] Kidambi et al.** | *On the insufficiency of existing momentum schemes for Stochastic Optimization* | ICLR 2018 | [1803.05591](<https://arxiv.org/abs/1803.05591>) | 二维 strongly convex least squares | interpolation；随机 Hessian 产生乘性噪声 | 固定步长、固定 momentum | 1 | HB 的 last-iterate 期望风险非加速下界 | Proposition 3 | 否 | **不冲突**：是不加速结果；最优点噪声为零 |
| **\[5\] Jain et al.** | *Accelerating Stochastic Gradient Descent for Least Squares Regression* | COLT 2018 | [1704.08227](<https://arxiv.org/abs/1704.08227>) | 强凸 population least squares | 随机 Hessian；允许非零标签残差噪声 | 固定参数 | 每步 1 个新样本 | **tail average** 的期望 excess risk | Theorem 1、Corollary 2 | 不直接支持普通 momentum 本身降噪 | **不冲突**：统计误差趋零针对平均输出 |
| **\[6\] Liu–Belkin** | *Accelerating SGD with momentum for over-parameterized learning* | ICLR 2020 | [1810.13395](<https://arxiv.org/abs/1810.13395>) | interpolation least squares；MaSS | 最优点零噪声；乘性噪声 | 固定 | NAG 反例为 1；MaSS 为任意固定 $m$ | NAG 非加速；MaSS 的 last-iterate 期望线性界 | Theorems 1–3；Appendix B.2 Proposition 1 | **不能归因于 momentum**：AVR 来自 interpolation；MaSS 增加 compensation | **不适用**：正面定理排除持续非零加性噪声 |
| **\[7\] Gupta–Siegel–Wojtowytsch** | *Nesterov acceleration despite very noisy gradients* | NeurIPS 2024 | [2302.05515](<https://arxiv.org/abs/2302.05515>) | 光滑凸优化；NAG／AGNES | **相对噪声**，方差受梯度范数平方控制 | 固定；凸情形 momentum 随时间变化 | 1；原文也讨论固定 mini-batch | last-iterate 期望函数误差；AGNES 函数值 a.s. 收敛 | Theorems 1、3；Corollary 5 | 证明相对噪声下加速；没有证明持续加性噪声被消除 | **不适用**：梯度为零时噪声必须为零 |
| **\[8\] Cutkosky–Orabona** | *Momentum-Based Variance Reduction in Non-Convex SGD* | NeurIPS 2019 | [1905.10018](<https://arxiv.org/abs/1905.10018?utm_source=chatgpt.com>) | 光滑非凸优化；STORM | 无偏、有界方差；sample-wise smoothness | 自适应、非增 | 每步 1 个新样本，**同样本查询两点** | 随机输出点的期望梯度范数 | Theorem 1；Lemma 2 | **显式修正对照**，不能归为普通 momentum | **不冲突**：same-sample correction，且不是固定步长 last iterate |
| **\[9\] Sebbouh–Gower–Defazio** | *Almost sure convergence rates for Stochastic Gradient Descent and Stochastic Heavy Ball* | COLT 2021 | [2006.07867](<https://arxiv.org/abs/2006.07867?utm_source=chatgpt.com>) | 光滑凸优化；SHB-IMA | 允许最优点残余噪声；expected-smoothness 型控制 | 正残余噪声下辅助步长递减；原始梯度系数也递减 | 固定采样分布 | **last iterate 的 a.s. 点收敛和函数值速率** | Theorem 13；Proposition 5 | 在线平均有作用，但不是固定原始步长消除持续噪声 | **不冲突**：步长与参数条件不同 |
| **\[10\] Ganesh–Deb–Thoppe–Budhiraja** | *Does Momentum Help in Stochastic Optimization? A Sample Complexity Analysis.* | UAI 2023 | [2110.15547](<https://arxiv.org/abs/2110.15547?utm_source=chatgpt.com>) | 强凸二次优化；SGD／HB／Nesterov | martingale noise，条件协方差有严格正下界 | 固定参数 | 每步一次 noisy gradient | last-iterate MSE 的 sample-complexity 下界 | Theorem 2.5、Lemma 3.3 | 否 | **不冲突**；但定理陈述遗漏了证明所需的初值条件 |
| **\[11\] Wang et al.** | *The Marginal Value of Momentum for Small Learning Rate SGD* | ICLR 2024 | [2307.15196](<https://arxiv.org/abs/2307.15196>) | 光滑优化；SGDM 与 SGD 比较 | 可依赖状态的无偏噪声；较强光滑和矩条件 | 小步长极限；包含固定参数运行 | 不要求增长 batch | $O(1/\eta)$ 时间尺度上的 weak approximation | Theorem 3.5 | 不支持把单步方向降噪解释为轨道噪声消失 | **不冲突**：小步长分布近似不是固定步长精确收敛 |
| **\[12\] Gupta–Wojtowytsch** | *Nesterov acceleration in benignly non-convex landscapes* | ICLR 2025 | [2410.08395](<https://arxiv.org/abs/2410.08395>) | 满足特定全局几何条件的光滑非凸优化 | 加性有界方差 | 固定 | 新 i.i.d. oracle；允许固定 mini-batch | last-iterate 期望误差上界含非零噪声项 | Theorem 13 | 正文明确解释为 “averaging out”；**定理不是方向方差比较定理** | **不冲突**：上界保留噪声项，未证明精确收敛 |
| **\[13\] Mohammadi–Razaviyayn–Jovanović** | *Tradeoffs Between Convergence Rate and Noise Amplification for Momentum-Based Accelerated Optimization Algorithms* | IEEE TAC 70(2), 2025 | [2209.11920](<https://arxiv.org/abs/2209.11920>) | 强凸二次优化；一般 two-step momentum | 加性零均值白噪声；区分 gradient／iterate noise | 任意固定 stabilizing 参数 | 未显式建模 batch | 精确稳态二阶矩；持续正噪声下为正 | Theorem 5 | 否；证明噪声放大与速度的权衡 | **不冲突**：支持固定参数 noise floor；不直接覆盖时变 damping |
| **\[14\] Lee–Zummo–Wu** | *A Nonlinear Time-Series Theory for Constant-step SGD with Momentum* | arXiv preprint, 2026 | [2610.16034v1](<https://arxiv.org/abs/2610.16034v1?utm_source=chatgpt.com>) | SGDM；随机曲率二次模型 | 加性噪声及随机 Hessian，有限二阶矩 | 固定 | 固定采样分布 | 稳态方差；另有步长趋零时的 last-iterate CLT | Proposition 6.2；Theorem 5.1 | 否；精确描述持续波动 | **不冲突**：固定步长稳态方差为正；CLT 要求步长趋零 |

## 2. 逐篇核查定理及前提

### \[1\] Cutkosky–Mehta：普通 momentum 确实帮助 normalized SGD

\*\*Theorem 1，正式 PDF 第 4 页。\*\*原文引句为：“Then the average norm of … satisfies”。其全部前提是：总体目标 $F(w)=\mathbb{E}[f(w,\xi)]$ 为 $L$-smooth，下有界并平移为 $F\geq0$；每步新 i.i.d. 样本产生无偏梯度，方差统一不超过 $\sigma^2$；给定初始点 $w_1$，初始化 $m_1=\nabla f(w_1,\xi_1)$；给定终点 $T$ 和上界 $R\geq F(w_1)$。算法和参数为：

$m_t=\beta m_{t-1}+(1-\beta)\nabla f(w_t,\xi_t),
\qquad
w_{t+1}=w_t-\eta\frac{m_t}{\lVert m_t\rVert}.$$\alpha=\min\left\{\frac{\sqrt{RL}}{\sigma\sqrt{T}},1\right\},
\qquad
\beta=1-\alpha,
\qquad
\eta=\sqrt{\frac{R\alpha}{TL}}.$

结论控制的是 $T^{-1}\sum_{t=1}^{T}\mathbb{E}\lVert\nabla F(w_t)\rVert$，随机部分为 $O(T^{-1/4})$。\*\*无增长 batch，也无 same-sample correction。\*\*但在非零噪声下，参数随 $T$ 满足 $\alpha=\Theta(T^{-1/2})$、$\eta=\Theta(T^{-3/4})$。因此，“一次运行内固定步长”不能转述为“一条无限轨道上固定正步长的 last-iterate 收敛”。[proceedings.mlr.press](<https://proceedings.mlr.press/v119/cutkosky20b/cutkosky20b.pdf?utm_source=chatgpt.com>)

### \[2\] Arnold et al.：IGT 是明确的常步长 last-iterate 正例

\*\*Proposition 3.1，正式 PDF 第 5 页。\*\*原文指定 “with stepsize $\alpha=1/L$”。全部前提是：有限维二次目标具有正定 Hessian $H$，最大特征值为 $L$，条件数为 $\kappa$；各样本函数具有相同 Hessian；oracle 为 $g(\theta,x)=g(\theta)+\varepsilon$，噪声零均值、i.i.d.，且 $\operatorname{Cov}(\varepsilon)\preceq BI$；从任意给定 $\theta_0$ 初始化并采用 IGT。对 $t>2\kappa$，命题给出：

$\mathbb{E}\lVert\theta_t-\theta^\star\rVert^2
\leq
\left(1-\frac{1}{\kappa}\right)^{2t}
\lVert\theta_0-\theta^\star\rVert^2
+\frac{C(H,B,d)}{t}.$

这里将原文显式常数简记为 $C(H,B,d)$。\*\*这是实际 last iterate 的均方收敛。\*\*Proposition 3.3 在同一二次和噪声结构下，对 Heavyball-IGT 声明 “there exist constant hyperparameters”：存在合适的固定 $\alpha>0,\mu>0$，使 squared bias 指数衰减，variance 为 $\widetilde O(1/t)$。附录证明先取 $0<\alpha<2/(3L)$，再取充分小的正 $\mu$；不是任意固定参数都成立。[proceedings.neurips.cc](<https://proceedings.neurips.cc/paper/2019/file/1dba5eed8838571e1c80af145184e515-Paper.pdf?utm_source=chatgpt.com>)

其关键机制由 **Lemma D.1** 给出：

$v_t=g(\theta_t)+\frac{1}{t+1}\sum_{i=0}^{t}\varepsilon_i.$

该恒等式依赖共同 Hessian 下的精确 transport。每步只查询一个新样本，但查询点为 $\theta_t+t(\theta_t-\theta_{t-1})$。消去 $v_t$ 后，IGT 的原文递推是：

$\theta_{t+1}
=
\frac{2t+1}{t+1}\theta_t
-\frac{t}{t+1}\theta_{t-1}
-\frac{\alpha}{t+1}
g\!\left(\theta_t+t(\theta_t-\theta_{t-1}),x_t\right).$

因此，**外层 $\alpha$ 固定，而新原始噪声的直接系数为 $\alpha/(t+1)$**。这正是它与所述逐步 $s^2L^2\sigma^2/b_k$ 下界可以同时成立的原因。[arxiv.org](<https://arxiv.org/pdf/1906.03532?utm_source=chatgpt.com>)

### \[3\] Liu–Gao–Yin：最直接的普通 momentum 方向降噪引理

\*\*Lemma 1，正式 PDF 第 4 页。\*\*原文：“Under Assumption 1, the update vector … satisfies”。前提是：$f$ 为 $L$-smooth；随机梯度对当前真实梯度无偏，采样独立，方差统一不超过 $\sigma^2$；普通 SGDM 使用固定 $\beta\in[0,1)$，且 $m_0=0$。令：

$m_k=\beta m_{k-1}+(1-\beta)\widetilde g_k.$

则：

$\mathbb{E}\left\lVert
m_k-(1-\beta)\sum_{i=1}^{k}\beta^{k-i}\nabla f(x_i)
\right\rVert^2
\leq
\frac{1-\beta}{1+\beta}(1-\beta^{2k})\sigma^2.$

\*\*这确实支持普通 momentum 对历史噪声的平均作用。\*\*但中心是历史真实梯度的加权和，不是当前 $\nabla f(x_k)$。由于 $x_i$ 随机，左端也不能直接写成 $\operatorname{Var}(m_k)$。原文另用 Lemma 2 控制历史梯度与当前梯度的差异。固定 $\beta<1$ 时，上述上界没有趋零；不过，**一个非零上界本身也不是不收敛下界**。[proceedings.neurips.cc](<https://proceedings.neurips.cc/paper/2020/file/d3f5d4de09ea19461dab00590df91e4f-Paper.pdf?utm_source=chatgpt.com>)

### \[4\] Kidambi et al.：正式非加速命题针对 HB

\*\*Proposition 3，正文第 4 页。\*\*原文量词为：“For any choice of stepsize $\delta$ and momentum $\alpha\in[0,1]$”。它研究一个二维 least-squares 实例：样本特征等概率取 $a=\sigma_1z\mathbf{e}_1$ 或 $a=\sigma_2z\mathbf{e}_2$，其中 $\sigma_1>\sigma_2>0$，标签为 $b=\langle w^\star,a\rangle$。可取原文证明覆盖的具体情形 $z\sim N(0,2)$，此时其 fourth-moment 参数 $c=6$，$\kappa=c\sigma_1^2/\sigma_2^2$。HB 从 $w_{-1}=w_0$ 开始，每步使用一个新样本。对证明所需的非退化初值，足够大 $t$ 时：

$\mathbb{E}[f(w_t^{\mathrm{HB}})]-f(w^\star)
\geq
C(\kappa,\delta,\alpha)
\exp\!\left(-\frac{500t}{\kappa}\right)
[f(w_0)-f(w^\star)].$

这是**存在实例上的条件数依赖非加速结论**。不是所有随机问题上 HB 都不能加速，也不是加性噪声下不收敛。\*\*该文对 NAG 的同类结论只有实验和猜想，不能从摘要转述为已证定理。\*\*另外，正文写出的 moment 范围比 Appendix Lemma 12 实际采用的范围更宽；采用上述 Gaussian 特例可避免这一范围问题。[arxiv.org](<https://arxiv.org/pdf/1803.05591?utm_source=chatgpt.com>)

### \[5\] Jain et al.：含噪声加速成立，但统计收敛对象是 tail average

\*\*Theorem 1、Corollary 2，正式 PDF 第 9–10 页。\*\*Corollary 2 的引句是 “ASGD outputs a vector”，输出明确为 $\bar x_{t,n}$。目标为 $P(x)=\frac12\mathbb{E}(b-\langle a,x\rangle)^2$。前提包括：新样本 $(a,b)$ i.i.d.；特征具有有限 second/fourth moments；$H=\mathbb{E}[aa^\top]\succ0$，$\mu=\lambda_{\min}(H)$；令 $\epsilon=b-\langle a,x^\star\rangle$，并要求下列有限常数存在：

$\mathbb{E}[\epsilon^2aa^\top]\preceq\sigma^2H,
\qquad
\mathbb{E}[\lVert a\rVert^2aa^\top]\preceq R^2H.$$\mathbb{E}[\lVert a\rVert_{H^{-1}}^2aa^\top]
\preceq\widetilde\kappa H,
\qquad
\kappa=\frac{R^2}{\mu}.$

Algorithm 1 初始化 $x_0=v_0$，使用固定参数：

$\alpha=
\frac{3\sqrt5\sqrt{\kappa\widetilde\kappa}}
{1+3\sqrt5\sqrt{\kappa\widetilde\kappa}},
\qquad
\beta=\frac{1}{9\sqrt{\kappa\widetilde\kappa}}.$$\gamma=
\frac{1}{3\sqrt5\,\mu\sqrt{\kappa\widetilde\kappa}},
\qquad
\delta=\frac{1}{5R^2}.$

Corollary 2 再取 $t=\lfloor n/2\rfloor$，要求 $n>C'\sqrt{\kappa\widetilde\kappa}\log(d\kappa\widetilde\kappa)$，得到：

$\mathbb{E}[P(\bar x_{t,n})]-P(x^\star)
\leq
C\exp\!\left(-\frac{n}{20\sqrt{\kappa\widetilde\kappa}}\right)
[P(x_0)-P(x^\star)]
+\frac{11\sigma^2d}{n}.$

其中 $\bar x_{t,n}=(n-t)^{-1}\sum_{j=t+1}^{n}x_j$ 是 **tail average，即尾段迭代平均**。此结果允许最优点处非零噪声，但不证明原始 last iterate 收敛。随机 Hessian 还会产生状态相关噪声，不能把整个模型概括为全空间统一加性方差模型。[proceedings.mlr.press](<https://proceedings.mlr.press/v75/jain18a/jain18a.pdf?utm_source=chatgpt.com>)

### \[6\] Liu–Belkin：AVR 来自 interpolation，MaSS 另有 compensation

**Theorem 1** 在与上面二维 Gaussian 构造相应的 interpolation 实例上，针对任意固定 NAG 参数 $\eta>0,\gamma\in(0,1)$ 给出非加速下界。原文 “with probability one, there exists a $T\in\mathbb N$” 中，概率一修饰随机初始化的非退化性；后续结论仍是**期望风险下界**，不是随机梯度轨道上的 a.s. 速率。**Theorem 2** 的引句则明确限定：“Consider minimizing a quadratic loss function in the interpolation setting.” 正面 MaSS 定理要求：样本平方损失存在共同零点；每步独立固定 batch $m$；初始化 $w_0=u_0=v_0$；在 $H$ 的非零特征子空间分析，$w^\star$ 取初值的最近解；有关 fourth-moment 常数有限。令：

$L_m=\frac{L_1}{m}+\frac{m-1}{m}L,
\qquad
\widetilde\kappa_m=
\frac{\widetilde\kappa}{m}+\frac{m-1}{m}.$

这里 $L_1$ 和 $\widetilde\kappa$ 分别由与 \[5\] 相同的两个特征 fourth-moment 矩阵不等式定义；$\mu$ 为最小非零特征值。正参数必须满足：

$\frac{\alpha}{\delta}\leq\mu,
\qquad
\alpha\delta\widetilde\kappa_m+\eta(\eta L_m-2)\leq0.$

对论文式 (8) 的 MaSS 三状态更新，Theorem 2 证明期望 Lyapunov 量以 $(1-\alpha)^t$ 衰减。Theorem 3 取：

$\eta=\frac1{L_m},
\qquad
\alpha=\frac1{\sqrt{(L_m/\mu)\widetilde\kappa_m}},
\qquad
\delta=\frac{\alpha}{\mu}.$

\*\*Appendix B.2 Proposition 1 的 Automatic Variance Reduction 依赖 interpolation：随机梯度为 $\widetilde H_m(w-w^\star)$。这个性质不依赖 momentum。\*\*MaSS 的加速还依赖 compensation term。另须注意，arXiv v5 某些后续显示公式省略了 $\mathbb E$，但 Theorem 2 主公式和 Appendix D 证明给出的都是期望结论。[arxiv.org](<https://arxiv.org/pdf/1810.13395?utm_source=chatgpt.com>)

### \[7\] Gupta–Siegel–Wojtowytsch：AGNES 允许任意强度的相对噪声

种子的正式标题应更新为 ***Nesterov acceleration despite very noisy gradients***，发表于 NeurIPS 2024。共同前提为：$f$ 凸、$L$-smooth，有最小点 $x^\star$；初值满足 $\mathbb{E}[f(x_0)+\lVert x_0\rVert^2]<\infty$；oracle 可测、无偏；每步使用与初值独立的新 i.i.d. 样本；初始 velocity 为零；噪声满足：

$\mathbb{E}\lVert g(x,\omega)-\nabla f(x)\rVert^2
\leq\sigma^2\lVert\nabla f(x)\rVert^2.$

**Theorem 1** 对标准 NAG 要求 $\sigma<1$、$0<\eta\leq(1-\sigma^2)/[L(1+\sigma^2)]$、$\rho_n=n/(n+3)$，给出 last-iterate 期望函数误差 $O(n^{-2})$。**Theorem 3** 对 AGNES 允许任意有限相对噪声强度，参数为：

$0<\eta<\frac1{L(1+\sigma^2)},
\qquad
\alpha=\frac{\eta}{1+\sigma^2},
\qquad
\rho_n=\frac{n}{n+1+a_0}.$$a_0\geq
\frac{2(1-\eta L)}{1-\eta L(1+\sigma^2)}.$

其结论为：

$\mathbb{E}[f(x_n)-f(x^\star)]
\leq
\frac{a_0^2\mathbb{E}\lVert x_0-x^\star\rVert^2}
{2\alpha n^2}.$

**Corollary 5** 原文：“In the setting of Theorems 3 and 4, $f(x_n)\to\inf f$ with probability 1.” 这是函数值的 a.s. 收敛，不是一般凸情形下的点收敛。**这里的 $\sigma$ 是相对噪声强度；当梯度为零时，噪声也必须为零。**[papers.nips.cc](<https://papers.nips.cc/paper_files/paper/2024/file/24d2dd6dc9b79116f8ebc852ddb9dc94-Paper-Conference.pdf?utm_source=chatgpt.com>)

### \[8\] Cutkosky–Orabona：STORM 是显式 same-sample 修正

\*\*Theorem 1，正式 PDF 第 4 页。\*\*原文结论起句为 “Then, STORM satisfies”。完整前提是：目标下有界；每个样本损失几乎处处 $L$-smooth；自适应版本还要求样本梯度范数统一不超过 $G$；梯度无偏、方差不超过 $\sigma^2$；每轮样本独立；初始化 $d_1=\nabla f(x_1,\xi_1)$。定理取调参常数 $b>0$，并设置：

$k=\frac{bG^{2/3}}{L},
\qquad
c=28L^2+\frac{G^2}{7Lk^3},
\qquad
w=\max\left\{(4Lk)^3,\,2G^2,\,\left(\frac{ck}{4L}\right)^3\right\}.$

这里的 $b$ 是调参常数，不是 batch size。算法采用：

$\eta_t=\frac{k}{\left(w+\sum_{i=1}^{t}G_i^2\right)^{1/3}},
\qquad
a_{t+1}=c\eta_t^2,
\qquad
G_i=\lVert\nabla f(x_i,\xi_i)\rVert.$$d_{t+1}
=
\nabla f(x_{t+1},\xi_{t+1})
+(1-a_{t+1})
\bigl[d_t-\nabla f(x_t,\xi_{t+1})\bigr].$

定理控制均匀随机输出 $\widehat x\in\{x_1,\ldots,x_T\}$ 的期望梯度范数，达到相应的 $T^{-1/3}$ 随机速率。**两处梯度使用同一个 $\xi_{t+1}$**，这是估计误差递推的关键。原文还明确指出 Theorem 1 只控制随机选点；实际使用 last iterate 是实现建议，不是该定理的结论。[proceedings.neurips.cc](<https://proceedings.neurips.cc/paper_files/paper/2019/file/b8002139cdde66b87638f7f91d169d96-Paper.pdf?utm_source=chatgpt.com>)

### \[9\] Sebbouh–Gower–Defazio：确有 a.s. last-iterate 定理，但参数不满足你们的常步长条件

\*\*Theorem 13，正式 PDF 第 10 页。\*\*原文：“then we have almost surely that $x_k\to x^\star$”。前提为：最小点集非空；每个样本函数凸且 $L_v$-smooth，$\mathcal L=\sup_vL_v<\infty$；最优点残余梯度二阶矩 $\sigma_\star^2$ 有限；每轮独立采样；$x_{-1}=x_0$。正序列 $\eta_k$ 非增，且：

$\eta_k\leq\frac1{8\mathcal L},
\qquad
\sum_k\eta_k=\infty,
\qquad
\sum_k\eta_k^2\sigma_\star^2<\infty,
\qquad
\sum_{k\geq1}
\frac{\eta_k}{\sum_{j=0}^{k-1}\eta_j}
=\infty.$

SHB-IMA 采用 $\lambda_0=0$ 以及：

$\lambda_k=\frac{\sum_{t=0}^{k-1}\eta_t}{4\eta_k}.$

结论为点列 a.s. 趋于某个最小点，且函数误差为 $o(1/\sum_{t<k}\eta_t)$。**Proposition 5** 给出的原始 SHB 系数是：

$\alpha_k=\frac{\eta_k}{1+\lambda_{k+1}},
\qquad
\beta_k=\frac{\lambda_k}{1+\lambda_{k+1}}.$

因此，$\sigma_\star^2>0$ 时辅助步长必须递减。即使在零残余噪声情形令辅助 $\eta_k$ 固定，原始梯度前的 $\alpha_k$ 仍然递减。该论文不能被引用为“持续加性噪声下，原始固定正步长 HB 的 last iterate 收敛”。[proceedings.mlr.press](<https://proceedings.mlr.press/v134/sebbouh21a/sebbouh21a.pdf?utm_source=chatgpt.com>)

### \[10\] Ganesh et al.：持续噪声下的 sample-complexity 下界，存在初值条件缺漏

\*\*Theorem 2.5，期刊页码 604。\*\*原文标题是 “Lower bound on sample complexity”，并对固定参数使用 “for any choice”。其模型为 $f(x)=x^\top Ax/2-b^\top x+c$，$A=A^\top\succ0$，采用论文 LSA-M 更新，初始化 $x_{-1}=x_0$；步长 $\alpha>0$，另外两个固定参数 $\beta,\eta\in[0,1]$。噪声是相对于自然 filtration 的 martingale difference，并满足：

$\mathbb{E}[M_{n+1}M_{n+1}^{\top}\mid\mathcal F_n]
\succeq KI,
\qquad K>0.$

论文给出足够小目标 MSE $\epsilon$ 下，量级为 $\widetilde\Omega(K/(\epsilon\lambda_{\min}^2))$ 的 sample-complexity 下界。\*\*但必须补上证明中的初值限制。\*\*Lemma 3.3 定义：

$\epsilon_i'
=
\min\left\{
\frac{K}{32\lambda_i^2},
\frac{(\widetilde x_0^{(i)})^2}{72}
\right\},$

随后证明取最小特征值方向 $i=d$，并令 $\epsilon_0=\epsilon_d'$。所以要得到正的精度区间，必须要求该方向上的初始误差非零；这没有写进 Theorem 2.5 的陈述。\*\*不能引用为任意初值的统一下界。\*\*其固定参数限制也不能直接覆盖你们的时变 vanishing damping。[proceedings.mlr.press](<https://proceedings.mlr.press/v216/ganesh23a/ganesh23a.pdf?utm_source=chatgpt.com>)

### \[11\] Wang et al.：单步方向更平滑，不代表累计轨道噪声更小

\*\*Theorem 3.5，正式 PDF 第 6 页。\*\*原文：“SGD and SGDM with the same learning rate weakly approximate each other”。以下取定理中的固定参数特例。前提为：$x_0$ 固定；初始 momentum 的所有阶矩有界，界不依赖小参数 $\eta$；总体梯度 globally Lipschitz 且 $C^\infty$；噪声 covariance square root $\Sigma^{1/2}$ 有界、Lipschitz 且 $C^\infty$；相关函数至三阶导数具有 polynomial growth。oracle 为 $g=\nabla L(x)+\sigma v$，条件均值为零，且各偶数阶矩满足：

$\bigl(\mathbb{E}[\lVert v\rVert^{2m}\mid x]\bigr)^{1/(2m)}
\leq C_{2m}(1+\lVert x\rVert),$

常数与 $\sigma$ 无关。另要求 $\sigma\leq\eta^{-1/2}$，并使用 normalized EMA 形式的 SGDM。固定 $\eta_k=\eta$、$\beta_k=\beta\in(0,1)$ 时，SGDM 与同 normalized learning rate 的 SGD，在 $O(1/\eta)$ 步时间尺度上的 **weak approximation，即光滑测试函数期望的近似误差**，为 $O(\sqrt{\eta/(1-\beta)})$。**这是 $\eta\to0$ 的有限时间尺度结论，不能写成所有随机问题上 momentum 永远不能加速。**[proceedings.iclr.cc](<https://proceedings.iclr.cc/paper_files/paper/2024/file/3a6935d11910d6f9142b0a1e36fc6753-Paper-Conference.pdf?utm_source=chatgpt.com>)

### \[12\] Gupta–Wojtowytsch：正文明确谈噪声平均，但常步长定理保留剩余项

\*\*Theorem 13，正式 PDF 第 9 页。\*\*定理要求 “with independently identically distributed $\omega_n$”。其全部几何前提为：$f$ 下有界、$C^1$、梯度全局 $L$-Lipschitz；最小点集为 affine space，最近点投影 $\pi(x)=Px+x^\star$，其中 $P$ 是正交投影；存在 $\mu>0$ 满足全局 strong aiming 条件：

$\langle\nabla f(x),x-\pi(x)\rangle
\geq
f(x)-f(\pi(x))
+\frac{\mu}{2}\lVert x-\pi(x)\rVert^2.$

还要求全局负曲率控制：

$\langle\nabla f(x+v),v\rangle
\geq
f(x+v)-f(x)-\frac{\varepsilon}{2}\lVert v\rVert^2,
\qquad
\varepsilon\leq\sqrt{\frac{\mu}{\eta}}.$

oracle 可测、无偏，方差不超过常数 $\sigma_a^2$，样本独立；NAG 初速度为零，固定 $0<\eta\leq1/L$，固定 $\rho=(1-\sqrt{\mu\eta})/(1+\sqrt{\mu\eta})$。其 last-iterate 期望界为：

$\mathbb{E}[f(x_n)-\inf f]
\leq
(1-\sqrt{\mu\eta})^n
\left[
f(x_0)-\inf f+
\frac{\mu}{2}\lVert x_0-\pi(x_0)\rVert^2
\right]
+\frac{\sigma_a^2\sqrt{\eta}}{\sqrt{\mu}}.$

定理后的正文确实写道：“Keeping a memory of previous gradient estimates facilitates ‘averaging out’ the random noise.” **这是定理后的解释，不是仅摘要／引言。**但定理比较的是误差上界，没有证明实际方向方差严格小于 SGD，也没有证明固定正步长下误差趋零。最后一项是**上界中的剩余项，不能称为该文证明的正下界**。[proceedings.iclr.cc](<https://proceedings.iclr.cc/paper_files/paper/2025/file/2f050fa9f0d898e3f265d515f50ae8f9-Paper-Conference.pdf?utm_source=chatgpt.com>)

### \[13\] Mohammadi–Razaviyayn–Jovanović：精确的固定参数稳态噪声下底

\*\*Theorem 5，期刊第 897 页。\*\*原文明确覆盖 “with any stabilizing parameters $(\alpha,\beta,\gamma)$”。前提是 $f(x)=x^\top Qx/2-q^\top x$，$Q=Q^\top\succ0$，算法为：

$x^{t+2}
=
x^{t+1}+\beta(x^{t+1}-x^t)
-\alpha\nabla f\!\left(x^{t+1}+\gamma(x^{t+1}-x^t)\right)
+\sigma_w w^t.$

参数固定，线性系统稳定；噪声零均值，满足 $\mathbb{E}[w^t(w^\tau)^\top]=I\delta_{t\tau}$。HB 对应 $\gamma=0$，Nesterov 对应 $\gamma=\beta$。Gradient-noise model 取 $\sigma_w=\alpha\sigma$。令：

$a(\lambda)=\beta-\gamma\alpha\lambda,
\qquad
b(\lambda)=(1+\gamma)\alpha\lambda-(1+\beta).$$d(\lambda)=1+a(\lambda)+b(\lambda),
\qquad
\ell(\lambda)=1+a(\lambda)-b(\lambda),
\qquad
h(\lambda)=1-a(\lambda).$

定理给出：

$J=
\sum_i
\frac{\sigma_w^2}{2h(\lambda_i)}
\left[
\frac1{\ell(\lambda_i)}+\frac1{d(\lambda_i)}
\right].$

稳定条件保证各分母为正。因此，持续正噪声给出严格正的稳态二阶矩。论文的 $J$ 定义为逐次 MSE 的时间平均；在这里的稳定线性系统中，它也等于 last iterate 的极限二阶矩。\*\*它不是平均迭代点的 MSE。\*\*该结论直接支持固定参数 noise floor，但不直接处理你们的时变阻尼序列。[viterbi-web.usc.edu](<https://viterbi-web.usc.edu/~mihailo/papers/mohrazjovTAC25.pdf?utm_source=chatgpt.com>)

### \[14\] Lee–Zummo–Wu：2026 年结果仍然区分稳态波动与步长趋零

\*\*Proposition 6.2，arXiv v1 第 8 页。\*\*原文：“Its stationary variance $V$ and averaged CLT variance $\Sigma_i^{\mathrm{av}}$ are”。模型为 $g(\theta,x_k)=H_k(\theta-\theta^\star)+\varepsilon_k$，所有 $H_k$ 由同一个固定正交矩阵同时对角化；$(H_k,\varepsilon_k)$ 跨时间 i.i.d.；平均特征值在 $[\mu,L]$，$\mu>0$；曲率和加性噪声具有有限二阶矩，$\mathbb{E}\varepsilon_k=0$；两者在同一步可以相关。普通 HB 使用固定 $\gamma>0,\beta\in[0,1)$，且递推满足 mean-square stability。对一个特征方向，令平均曲率为 $h$、曲率方差为 $v$、加性噪声方差为 $\sigma^2$，则：

$V=
\frac{\gamma\sigma^2(1+\beta)}
{2h(1-\beta^2)-\gamma[(1-\beta)h^2+(1+\beta)v]},
\qquad
\Sigma_i^{\mathrm{av}}=\frac{\sigma^2+vV}{h^2}.$

取确定 Hessian 的加性噪声特例 $v=0$，只要稳定且 $\sigma^2>0$，就有 $V>0$。另一方面，**Theorem 5.1 的 last-iterate CLT 明确要求 $\gamma\to0$**；CLT 是 central limit theorem，即中心极限定理。它不能被解释为固定 $\gamma>0$ 时末次点趋于最优点。该文截至核查日为 preprint。[arxiv.org](<https://arxiv.org/pdf/2610.16034v1?utm_source=chatgpt.com>)

## 3. 与你们下界的准确关系

\*\*你们的下界排除的是指定递推在所构造持续加性噪声实例上的均方残差趋零。\*\*它并不排除普通 momentum 将某个方向噪声二阶矩上界乘上较小常数，也不排除输出平均点之后的统计收敛。

其中有四个需要保留的限定：

1. \*\*噪声方差上界不等于持续正噪声。\*\*仅有 $\mathbb{E}\lVert\varepsilon_k\rVert^2\leq\sigma^2$ 允许实际噪声为零，或在解处消失。正下界依赖你们构造中实际存在的非零噪声。
2. \*\*固定外层步长不等于固定新噪声系数。\*\*IGT 是直接例子；SHB-IMA 也说明辅助递推的步长名称可能掩盖原始梯度系数的变化。
3. \*\*固定 momentum 的已有下界不能自动覆盖时变 momentum。\*\*Kidambi、Ganesh 和 TAC 2025 的参数范围与 $1-\alpha/(k+\alpha)$ 不同。你们对时变阻尼和指定 OGDA / Fast RFB 递推的逐步下界，仍需由自己的证明承担。
4. \*\*均方不收敛不能仅凭该下界再升级为 a.s. 不收敛。\*\*若论文要排除 almost-sure 收敛，需要额外概率论论证。这里没有把期望下界写成轨道上的结论。

上述正面定理研究的是梯度优化及相应附加结构。它们没有给出一般单调 $L$-Lipschitz 算子、你们指定递推和参数组下的相同保证。

\*\*对最后问题的直接回答：有，但必须限定为特殊算法和结构。\*\*Arnold et al. 的 **Proposition 3.3** 在共同正定 Hessian 的二次目标、持续加性零均值有界协方差噪声、每步一个新样本下，为 **Heavyball-IGT** 给出合适的固定外层步长和固定 HB 参数；原文结论是 squared bias “converges to zero linearly, and the variance is $\widetilde O(1/t)$”，从而 last-iterate MSE 趋零。它没有使用 same-sample correction，但使用 IGT 外推及随时间变化的估计器权重。**在所核查文献中，没有发现对你们所述 plain mini-batch OGDA / Fast RFB 递推，在持续加性噪声、固定正步长和固定 batch 下证明 last-iterate 均方收敛的冲突定理。**[proceedings.neurips.cc](<https://proceedings.neurips.cc/paper/2019/file/1dba5eed8838571e1c80af145184e515-Paper.pdf?utm_source=chatgpt.com>)
