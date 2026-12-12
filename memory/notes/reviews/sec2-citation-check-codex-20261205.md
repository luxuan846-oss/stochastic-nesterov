**建议补引的重点是 tangent residual、oracle model 和术语定义；最需要处理的是最后一处引用失配：两篇被引文献的 cocoercivity 条件作用于完整 sampled operator，稿件却写成了 centered noise 的条件。**

以下依据本地 PDF、全文缓存和 `.bib` 核对，未调用 MCP、未修改文件。编号按所核版本列出；未在线核验后续出版状态。

**建议补引的位置**

1. **operator 假设的先例**

   **位置，原句：**

   > `The operator $F:\Hil\to\Hil$ is monotone and $L$-Lipschitz continuous, the operator $A:\Hil\rightrightarrows\Hil$ is maximally monotone, and $Z:=\zer(F+A)\ne\emptyset$.`

   **原因：** 引用直接相关的确定性 Fast RFB 工作，能够说明本文采用的 monotone inclusion 框架及其假设先例。

   **建议文献：** Radu Ioan Boț、Dang-Khoa Nguyen、Chunxiang Zong，*Fast Reflected Forward-Backward Algorithm: Achieving Fast Convergence Rates for Convex Optimization with Linear Cone Constraints*，**Journal of Scientific Computing**，105，Article 73，2025；DOI：[10.1007/s10915-025-03103-9](https://doi.org/10.1007/s10915-025-03103-9)。已有 key：`bot2025fastrfb`。

   **对应位置：** 正式版 §1.1，式 (1.3) 及其后两句，明确给出 maximally monotone、monotone and Lipschitz、非空 solution set 这组条件。

   **必要程度：可选。** 这是本文自行陈述的假设，没有强制逐项引用的要求；补引的价值在于交代研究框架的直接先例。

2. **tangent residual 的名称与定义**

   **位置，原句：**

   > `Accuracy is measured by the tangent residual $\mathcal{R}(z):=\dist(0,F(z)+A(z))$, which reduces to $\norm{F(z)}$ when $A=0$.`

   **原因：** tangent residual 是已有文献中的专门名称，应在首次使用时给出采用相同定义的出处。

   **建议文献：** Radu Ioan Boț、Dang-Khoa Nguyen、Chunxiang Zong，*Fast Reflected Forward-Backward Algorithm: Achieving Fast Convergence Rates for Convex Optimization with Linear Cone Constraints*，**Journal of Scientific Computing**，105，Article 73，2025；DOI：[10.1007/s10915-025-03103-9](https://doi.org/10.1007/s10915-025-03103-9)。已有 key：`bot2025fastrfb`。

   **对应位置：** 正式版 §1.2，第 3 页，紧接式 (1.7) 后的 “By tangent residual we mean the quantity”，给出完全对应的 distance/infimum 定义。

   **必要程度：建议。** 此处引用该文已足够，不必再为后半句的直接退化关系另找文献。

3. **resolvent 的记号与使用依据**

   **位置，原句：**

   > `a resolvent query: choose $x\in\Hil$ and $\gamma>0$, receive $J_{\gamma A}(x)$.`

   **原因：** 此处首次使用 resolvent 记号，并默认 maximally monotone operator 的 resolvent 对所有输入都有唯一输出，适合给出统一的基础文献。

   **建议文献：** Heinz H. Bauschke、Patrick L. Combettes，*Convex Analysis and Monotone Operator Theory in Hilbert Spaces*，第 2 版，**Springer**，2017；DOI：[10.1007/978-3-319-48311-5](https://doi.org/10.1007/978-3-319-48311-5)。所给 key 清单中没有该书。

   **对应位置：** 书中 maximal monotonicity、resolvent 和 Minty characterization 的相关部分；**编号未核**。

   **必要程度：可选。** 更直接的文本问题是所给 §2 没有显式定义 `J_{\gamma A}:=(I+\gamma A)^{-1}`；引用不能代替这一定义。若全文已有统一的 notation 段和该书引用，此处无需重复。

4. **adaptive randomized oracle model 与查询计数**

   **位置，原句：**

   > `Every query and the output $z^k$ are measurable functions of responses received so far and an independent random variable $U$. Each evaluation $F(x,\xi_i)$ counts as one oracle query; resolvent evaluations are not counted.`

   **原因：** adaptive queries、保留样本后的重复 evaluation，以及只计算 stochastic evaluations 的约定直接影响 lower-bound 的适用范围，应说明对应的既有模型。

   **建议文献：** Sucheol Lee、Donghwan Kim，*Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*，**arXiv preprint**，2026；[arXiv:2609.35631](https://arxiv.org/abs/2609.35631)。已有 key：`lee2026fixed`。

   **对应位置：** §2 的 Assumption 2.3，以及其后关于 exact resolvent access、每次 stochastic evaluation 计数的段落；Appendix C 开头明确允许算法根据 internal randomness 和 previous observations，选择 fresh 或 previously sampled stochastic operator 进行查询。

   **必要程度：建议。** 适合在 Definition 后说明与该 oracle model 的对应；本文指定的 batch availability schedule 仍属于本文自己的定义，不能整体归为该文原有定义。

   对 lower-bound 来源还应区分：Foster、Sekhari、Shamir、Srebro、Sridharan、Woodworth，*The Complexity of Making the Gradient Small in Stochastic Convex Optimization*，**COLT，PMLR 99:1319–1345**，2019，[arXiv:1902.04686](https://arxiv.org/abs/1902.04686)，已有 key `foster2019complexity`，在 §2 式 (7) 定义每次查询重新抽样的 local oracle，式 (8) 定义直接返回完整 sampled function 的 global oracle。**本文允许保留样本、按 evaluation 计数的模型，与这两个定义均不完全相同；这里更直接的引用是 Lee–Kim。**

5. **“standard in stochastic variance reduction”的直接先例**

   **位置，原句：**

   > `Re-querying a stored sample $\xi_i$ at a new point provides same-sample oracle access; same-sample access and Assumption~\ref{ass:mss} are standard in stochastic variance reduction~\cite{lee2026fixed}.`

   **原因：** “standard” 是关于既有研究实践的断言，补充实际采用这些条件开展 variance reduction 的早期文献，比仅引用近期的概括更充分。

   **建议文献：** Xufeng Cai、Chaobing Song、Cristóbal Guzmán、Jelena Diakonikolas，*Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusions*，**Advances in Neural Information Processing Systems 35:24766–24779**，2022；[arXiv:2203.09436](https://arxiv.org/abs/2203.09436)。所给 key 清单中没有该文。

   **对应位置：** §2 “Stochastic access to the operator”：Assumption 1 为 unbiasedness 和 bounded variance，Assumption 2 为 multi-point oracle，Assumption 3 为 Lipschitz in expectation；式 (2.1) 的 PAGE estimator 明确在两个点使用同一样本。

   **必要程度：建议。** 该文 Assumption 3 控制的是完整 stochastic operator 的差分；结合本文 unbiasedness 与 deterministic Lipschitz 条件，可以通过常数转换与本文 centered-noise MSS 条件建立对应。它不是逐字相同的 centered-noise 假设。

6. **single-loop 与 fixed-query 的定义来源**

   **位置，原句：**

   > `A method is \emph{single-loop} if it invokes no nested stochastic solver, and \emph{fixed-query} if its per-iteration query count is uniformly bounded.`

   **原因：** 这两个术语承担算法分类作用，尤其 fixed-query 中“uniformly”的范围会影响 complexity 比较，应明确采用的文献定义。

   **建议文献：** Sucheol Lee、Donghwan Kim，*Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*，**arXiv preprint**，2026；[arXiv:2609.35631](https://arxiv.org/abs/2609.35631)。已有 key：`lee2026fixed`。

   **对应位置：** 所核本地修订版 §2，第 3 页、第 114–117 行，同时定义 fixed-query 和 single-loop；[本地 PDF](</Users/liluxuan/Zotero/storage/U9S6DMZC/Lee和Kim - 2026 - Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries.pdf>)。

   **必要程度：建议。** 将已有引用明确覆盖到此句即可。原文的 fixed-query 要求上界对 problem instances、iteration indices、horizon 和 target accuracy 都统一；若采用该定义，本文也应交代这些量词。

**现有三处引用的准确性**

1. **same-sample access 与 MSS “standard”的 `lee2026fixed`：恰当。**

   Lee–Kim 的 Assumptions 2.3、2.4 分别明确给出 same-sample access 和 centered-noise MSS。§2 随后的文字也确实说这类条件常用于 stochastic variance reduction，并引用 Cai et al. 2022 和 Pethick et al. 2023。上面第 5 项属于补充直接先例。

2. **“coincide with Assumptions 2.2 and 2.4”的 `lee2026fixed`：矩条件对应准确。**

   原句：

   > `Assumptions~\ref{ass:bv} and~\ref{ass:mss} coincide with Assumptions~2.2 and~2.4 of~\cite{lee2026fixed}.`

   unbiasedness、uniform bounded variance 和 centered-noise MSS 的公式均一致。本文还显式要求 joint measurability，Lee–Kim 这两个 assumption 的陈述没有单独列出该要求。因此，“coincide”对**噪声矩条件**准确，对包含 measurability 在内的整段 assumption 不完全逐项一致；这里需要限定对应对象，无需新增文献。

3. **cocoercivity in expectation 后的两篇引用：按当前公式不恰当，必须修正。**

   原句：

   > `Additive noise implies cocoercivity in expectation, $\EE_\xi\norm{\delta_\xi(x)-\delta_\xi(y)}^2\le\ell\ip{F(x)-F(y)}{x-y}$~\cite{trandinh2024vrfkm,nguyentrung2026oms}, which implies Assumption~\ref{ass:mss} with $L_\Delta^2=\ell L$.`

   两篇文献确实存在，但对应内容如下：

   | 文献 | 核实的位置 | 实际条件 |
   |---|---|---|
   | Quoc Tran-Dinh，*Variance-Reduced Fast Krasnosel’skii–Mann Methods for Finite-Sum Root-Finding Problems*，arXiv preprint，2024；[arXiv:2406.02413](https://arxiv.org/abs/2406.02413)。key：`trandinh2024vrfkm`。所核版本为 v4，2026 年修订。 | §1.1，Assumption 1(b)，式 (1) | finite-sum component operators 的差分平方平均，由 mean operator 的 monotonicity inner product 控制。 |
   | Nghia Nguyen-Trung、Ion Necoara、Quoc Tran-Dinh，*Optimistic Gradient Algorithms with Randomized Coordinate and Variance Reduction Strategies for Composite Inclusions*，arXiv preprint，2026；[arXiv:2611.00334](https://arxiv.org/abs/2611.00334)。key：`nguyentrung2026oms`。 | §4，Assumption 4.1(i)，式 (36) | 带 block weights 的 average co-coercivity，控制完整 component operators 的差分。 |

   在 uniform finite-sum sampling 下，将 Tran-Dinh 的条件用本文记号表达，得到：

   $$
   \mathbb{E}_{\xi}\lVert F(x,\xi)-F(y,\xi)\rVert^{2}
   \leq
   \ell\langle F(x)-F(y),x-y\rangle.
   $$

   本文写出的条件则是：

   $$
   \mathbb{E}_{\xi}\lVert\delta_{\xi}(x)-\delta_{\xi}(y)\rVert^{2}
   \leq
   \ell\langle F(x)-F(y),x-y\rangle.
   $$

   在本文 unbiasedness 条件下，两者通过下式联系：

   $$
   \mathbb{E}_{\xi}\lVert F(x,\xi)-F(y,\xi)\rVert^{2}
   =
   \lVert F(x)-F(y)\rVert^{2}
   +
   \mathbb{E}_{\xi}\lVert\delta_{\xi}(x)-\delta_{\xi}(y)\rVert^{2}.
   $$

   **文献中的完整-operator 条件推出稿件的 noise 条件，反向推论在本文 monotone Lipschitz 假设下不成立。** Additive noise 使稿件中 noise 条件的左边为零；对于文献中的条件，additive noise 仍要求 deterministic operator 本身满足 cocoercivity。

   这也影响下一句：

   > `For linear skew-symmetric $F$, $\ip{F(x)-F(y)}{x-y}=0$, so cocoercivity in expectation reduces to additive noise, whereas Assumption~\ref{ass:mss} allows $L_\Delta>0$.`

   对稿件自行写出的 **noise 条件**，右端为零确实迫使每对点上的 noise difference 几乎处处为零。对两篇文献中的 **完整-operator 条件**，非零 linear skew-symmetric operator 即使配 additive noise 也不满足条件，因为 deterministic difference 的平方项仍然存在。

   **必要程度：必须。** 应明确将稿件公式称为由文献条件推出的较弱 noise 条件，并重新表述比较；仅增加 citation 无法修复目前的归属与术语错误。