**现有引用与 (MSS) 的匹配不准确。** Cortild–Cartis–Peypouquet 明确假设 samplewise nonexpansiveness，论文研究 stochastic KM；Tran-Dinh 的 VFKM 是 variance-reduced method，但其主问题假设写成 average cocoercivity。后者经算子变换可推出 mean-square nonexpansiveness，仍不等于原文直接陈述了 (MSS)。

以下只把读过全文、能核对假设编号的论文列为已核实项。标题与出版信息另与论文内参考文献或稿件 bibliography 交叉核对；全程只读，未调用 MCP。

## 指定论文中的采样算子假设

- **Cortild, Cartis, Peypouquet, “Stochastic Krasnosel’skii–Mann Iterations: Convergence without Uniformly Bounded Variance,” arXiv:2604.22581。** Assumption 2.1 原文说：“We assume the operators \(T_\xi\) are nonexpansive for \(D\)-almost all \(\xi\).” 这是 **samplewise nonexpansiveness**。它直接蕴含 (MSS)，因为对几乎处处成立的逐样本不等式平方后取期望即可。其 Algorithm SKM 每步直接抽取新样本并查询 \(T_{\xi_k}(x_k)\)；这篇论文的算法不是 variance-reduction method。

- **Tran-Dinh, “Variance-Reduced Fast Krasnosel’skii–Mann Methods for Finite-Sum Root-Finding Problems,” arXiv:2406.02413。** 主问题 Assumption 1(b) 称为 “cocoercivity-type condition”，其有限和形式是

  $$
  \frac{1}{n}\sum_{i=1}^n
  \langle G_i x-G_i y,x-y\rangle
  \geq
  \frac{1}{Ln}\sum_{i=1}^n
  \lVert G_i x-G_i y\rVert^2.
  $$

  这是 **average cocoercivity**，不是直接写出的 (MSS)。对均匀随机选取的分量，令 \(T_i=I-\lambda G_i\)，由该条件直接推出当 \(0<\lambda\le 2/L\) 时
  \(\mathbb E_i\lVert T_i x-T_i y\rVert^2\le\lVert x-y\rVert^2\)。这是从 Assumption 1(b) 和算子变换得到的推论。该文的 finite-sum inclusion 扩展另在 Assumption 3 假设每个 \(G_i\) 都 cocoercive；不能把这个较强的扩展假设与主问题的 Assumption 1(b) 混为一谈。论文明确使用 SVRG/SAGA 估计器。

## 按年份核实的相关条件

- **2016 — Balamurugan Palaniappan and Francis Bach, “Stochastic Variance Reduction Methods for Saddle-Point Problems,” NeurIPS 2016，arXiv:1605.06398。** 条件标为 **(C)**，原文写各分量 \(B_i\) “are Lipschitz-continuous (with constant \(L_i\))”；Section 6 将框架扩展到 monotone operators。论文没有把条件写成 mean-square Lipschitz inequality。对随机抽取的分量，逐分量 Lipschitz 性可推出一个均方 Lipschitz 界，常数由分量 Lipschitz 常数和抽样分布决定；这是推论，不是论文原文的假设形式。**用于 variance reduction：是。** 因此它是我此次核实到的较早 operator-domain 先例，但不能据此声称它是 (MSS) 这一明确不等式的首个出处。

- **2021 — Loizou et al., “Stochastic Gradient Descent-Ascent and Consensus Optimization for Smooth Games: Convergence Analysis under Expected Co-Coercivity,” NeurIPS 2021，34:19095–19108。** 题名与出版信息可从已读论文的参考文献核对；但本次未取得该文全文，故 **假设编号、原文公式及是否应归类为 variance-reduction method 均未核实**。不将其用于下面的建议句。

- **2022 — Ahmet Alacaoglu and Yura Malitsky, “Stochastic Variance Reduction for Variational Inequality Methods,” COLT 2022，arXiv:2102.08352。** Assumption 1(iv) 将 stochastic oracle \(F_\xi\) 设为 “\(L\)-Lipschitz in mean”，并明确要求对所有 \(u,v\) 满足

  $$
  \mathbb E\lVert F_\xi(u)-F_\xi(v)\rVert^2
  \leq L^2\lVert u-v\rVert^2.
  $$

  这是直接的 **mean-square Lipschitz** 条件；在其随机算子 \(F_\xi\) 上取 \(L=1\)，就是相同形式的单位常数版本。该文研究 variance-reduced VI methods。

- **2022 — Xufeng Cai, Chaobing Song, Cristóbal Guzmán, and Jelena Diakonikolas, “A Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusion Problems,” ICLR 2022，arXiv:2203.09436。** Assumption 3 标为 “Lipschitz in expectation”，原文条件为
  \(\mathbb E_z\lVert\widetilde F(u,z)-\widetilde F(v,z)\rVert^2\leq L^2\lVert u-v\rVert^2\)。
  这是直接的 mean-square Lipschitz 条件；文中使用 PAGE variance-reduction estimator。**Cai et al. 2024** 的 “Variance Reduced Halpern Iteration for Finite-Sum Monotone Inclusions” 也能核实题名与 ICLR 2024 元数据，但我没有读到该文全文，所以其假设形式和编号标为**未核实**。

- **2024 — Tran-Dinh, VFKM，arXiv:2406.02413。** 见上文：Assumption 1(b) 是 finite-sum average cocoercivity；它经 \(T_i=I-\lambda G_i\) 的变换可导出均方非扩张性。它属于 variance reduction，但不应作为“文中直接采用 (MSS)”的例子。

- **2026 — Quoc Tran-Dinh and Nghia Nguyen-Trung, “Unbiased and Biased Variance-Reduced Forward-Reflected-Backward Splitting Methods for Stochastic Composite Inclusions,” arXiv:2603.15576。** Assumption 1.1(c) 对 expectation oracle 直接要求
  \(\mathbb E_\xi\lVert G(x,\xi)-G(y,\xi)\rVert^2\leq L^2\lVert x-y\rVert^2\)；有限和情形另写 **\(L\)-average Lipschitz** 条件。作者明确称 Assumption 1.1(c) 为 “mean-square Lipschitz continuity”，并说明该条件常用于 control-variate variance reduction。全文包含 mini-batch、loopless SVRG 和 SAGA 估计器。这是本次核实到的直接、清楚的近期 operator-domain 来源。

- **2026 — Cortild et al.** 见上文：Assumption 2.1 是 samplewise nonexpansiveness，蕴含 (MSS)；其 stochastic KM 更新不是 variance reduction。

**Expected cocoercivity 与 (MSS) 不应直接等同。** 它控制的是平方算子差与均值算子差内积之间的关系；只有在特定有限和结构和适当的 forward-map 缩放下，才能推出对应的 mean-square nonexpansiveness。

## 对引用句的判断与建议

原句的实质主张有文献支持，但目前这两个引用不能共同支撑它：Cortild et al. 不是 variance-reduction method；VFKM 使用 average cocoercivity，并通过算子变换才关联到均方非扩张性。更直接的引用是 Alacaoglu–Malitsky（2022）、Cai et al.（2022）和 Tran-Dinh–Nguyen-Trung（2026）。

> Mean-square Lipschitz bounds for stochastic operator samples are used in variance-reduced methods for variational inequalities and monotone inclusions; (MSS) is their unit-constant nonexpansive case (Alacaoglu and Malitsky, 2022, Assumption 1(iv); Cai et al., 2022, Assumption 3; Tran-Dinh and Nguyen-Trung, 2026, Assumption 1.1(c)).

Cortild et al. 可留作 samplewise nonexpansiveness 蕴含 (MSS) 的引用；Tran-Dinh VFKM 可留作 finite-sum average cocoercivity 的引用，二者都不宜放在“widely used in variance-reduction methods”这句话后。

核心要点：**(MSS) 的一般 mean-square Lipschitz 形式确实用于 operator-domain variance reduction，但现有引用应由直接陈述该条件的论文替换或重新分配。**

