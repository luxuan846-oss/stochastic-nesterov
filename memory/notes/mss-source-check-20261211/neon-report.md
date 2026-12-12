> **核查方式与边界说明**：当前只读环境仅提供网络检索工具（无直接下载并逐页通读 PDF 原文的工具），以下各条的假设编号与原文短引均来自 `arxiv.org`、`mlr.press`、`neurips.cc`、`openreview.net`、`informs.org` 等官方索引原文片段的多次交叉核验；凡无法从索引原文明确核实的编号或细节，均显式标注「未核实」。

---

### 1. 两篇目标文献对采样算子的假设核查

#### (1) Cortild, Cartis, Peypouquet (`arXiv:2604.22581`)
- **文献信息**：Daniel Cortild, Coralia Cartis, Juan Peypouquet, *Stochastic Krasnoselskii-Mann Iterations: Convergence without Uniformly Bounded Variance*, `arXiv:2604.22581` (Apr 2026; v3 Sep 2026)。
- **采样算子假设类型**：**逐样本几乎必然（$\mathcal{D}$-almost all $\xi$）nonexpansive**，**并非** mean-square nonexpansive（逐样本 nonexpansive 严格强于 (MSS)）。
- **是否用于 variance reduction**：**否**。该文分析的是无 variance reduction 的标准 stochastic KM 迭代 $x_{k+1}=(1-\lambda_k)x_k+\lambda_k T_{\xi_k}x_k$，核心贡献是将标准 uniformly bounded variance 弱化为单不动点处有限方差。
- **假设编号与原文逐字短引**：
  - **Assumption 2.1 (Problem Assumption)**：
    > *"We assume the operators $T_\xi$ are nonexpansive for $\mathcal{D}$-almost all $\xi$. We further assume that $\xi \mapsto T_\xi x$ is measurable and Bochner integrable for each $x \in \mathcal{H}$ and define $T : \mathcal{H} \to \mathcal{H}$ by $x \mapsto \mathbb{E}_{\xi \sim \mathcal{D}}[T_\xi x]$. Moreover, we assume $\operatorname{Fix}(T)$ to be nonempty."*
  - **Assumption 2.2 (Variance Assumption)**：
    > *"We assume that, for some $p \in \operatorname{Fix}(T)$, $\mathbb{E}\|(T_\xi - T)p\|^2 \le \sigma_*^2 < +\infty$."*

#### (2) Tran-Dinh VFKM (`arXiv:2406.02413`)
- **文献信息**：Quoc Tran-Dinh（单作者，非“Tran-Dinh 等”）, *Variance-Reduced Fast Krasnosel'skiĭ-Mann Methods for Finite-Sum Root-Finding Problems*, `arXiv:2406.02413` (Jun 2024; 早期版本标题曾为 *Accelerated Variance-Reduced Forward-Reflected Methods for Root-Finding Problems*；已发表于 *Mathematics of Operations Research*, 2026)。
- **采样算子假设类型**：有限和算子 $G=\frac{1}{n}\sum_{i=1}^n G_i$ 上的 **average co-coercivity**（作者称为 *"cocoercivity-type" condition*，并注明其推广了有限和凸优化中的 $1/L$-average cocoercive / $L$-average smoothness）。**并非**直接以一般随机期望算子写出的 (MSS)。
- **是否用于 variance reduction**：**是**（SVRG / SAGA 型 variance-reduced Fast KM）。
- **假设编号与原文逐字短引**：
  - **Assumption 1(b)**：
    > *"The mappings $G_i, i \in [n]$, satisfy the following 'cocoercivity-type' condition: There exists $L \in (0, +\infty)$ such that for all $x, y \in \mathbb{R}^p$, we have $\frac{1}{n}\sum_{i=1}^n \langle G_i x - G_i y, x - y \rangle \ge \frac{1}{L}\frac{1}{n}\sum_{i=1}^n \|G_i x - G_i y\|^2$."*
- **与 (MSS) 的数学关系**：虽然原文未以 $T(x;\xi)$ 写成 (MSS)，但在标准对应 $T_i := I - \frac{2}{L}G_i$（等价地 $G_i = \frac{L}{2}(I-T_i)$，或取 $L=2, G_i=I-T_i$）下，利用 $\frac{1}{n}\sum_{i=1}^n \langle G_i x - G_i y, x - y \rangle = \langle Gx - Gy, x - y \rangle$ 展开可得：
  $$\frac{1}{n}\sum_{i=1}^n \|T_i x - T_i y\|^2 \le \|x - y\|^2 \iff \frac{1}{n}\sum_{i=1}^n \langle G_i x - G_i y, x - y \rangle \ge \frac{1}{L}\frac{1}{n}\sum_{i=1}^n \|G_i x - G_i y\|^2.$$
  因此 Assumption 1(b) **代数等价于 (MSS) 的有限和特例**（但原文未直接给出该 fixed-point 均方非扩张表述，且仅限 finite-sum）。

---

### 2. 算子领域中使用 (MSS) 或其等价/近亲假设的文献梳理（按年份）

> 注：在非凸随机优化（梯度算子）领域，mean-squared smoothness ($\mathbb{E}\|\nabla f(x;\xi)-\nabla f(y;\xi)\|^2\le L^2\|x-y\|^2$) 较早由 Fang et al. (NeurIPS 2018, SPIDER, `arXiv:1807.01695`，假设编号未核实) 系统化使用；下表聚焦**算子 / saddle-point / VI / monotone inclusion / fixed-point** 领域。

#### A. 明确采用全局（对任意 $x,y$ 成立）mean-square / average Lipschitz 或 average co-coercivity 的文献

| 年份 | 作者与标题 | arXiv / 期刊 | 假设编号 | 原文写法 / 核心公式 | 是否用于 VR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2020** | Luo Luo, Haishan Ye, Zhichao Huang, Tong Zhang, *Stochastic Recursive Gradient Descent Ascent for Stochastic Nonconvex-Strongly-Concave Minimax Problems* | `arXiv:2001.03724`; NeurIPS 2020 | **Assumption 2** *(Average Lipschitz Gradient)* | *"The component function $F$ has an average $\ell$-Lipschitz gradient"*: $\mathbb{E}\|\nabla F(x,y;\xi)-\nabla F(x',y';\xi)\|^2 \le \ell^2(\|x-x'\|^2+\|y-y'\|^2)$（minimax 梯度算子，属 saddle-point/minimax 领域较早明确采用者） | **是** (SREDA) |
| **2021 / 2022** | Ahmet Alacaoglu, Yura Malitsky, *Stochastic Variance Reduction for Variational Inequality Methods* | `arXiv:2102.08352` (Feb 2021); COLT 2022 (PMLR 178:778–816) | **Assumption 1(iv)** | *"The operator $F$ has a stochastic oracle $F_\xi$ that is unbiased $F(z)=\mathbb{E}[F_\xi(z)]$ and $L$-Lipschitz in mean: $\mathbb{E}[\|F_\xi(u)-F_\xi(v)\|^2]\le L^2\|u-v\|^2,\ \forall u,v\in Z$."*（一般单调 VI / 算子领域中最早明确采用全局 mean-square Lipschitz 的代表作） | **是** (VR-EG / VR-FBF / VR-FoRB) |
| **2022** | Dmitry Kovalev, Aleksandr Beznosikov, Abdurakhmon Sadiev, Michael Persiianov, Peter Richtárik, Alexander Gasnikov, *Optimal Algorithms for Decentralized Stochastic Variational Inequalities* | `arXiv:2202.02771`; NeurIPS 2022 | **Assumption 2.1** | *"the collection of operators is $L$-average Lipschitz continuous, i.e., for all $u,v\in\mathbb{R}^d$ it holds $\frac{1}{n}\sum_{i=1}^n \|F_{m,i}(u)-F_{m,i}(v)\|^2 \le L^2\|u-v\|^2$."* | **是** |
| **2022** | Xufeng Cai, Chaobing Song, Cristóbal Guzmán, Jelena Diakonikolas, *Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusions* | `arXiv:2203.09436`; NeurIPS 2022 | **Assumption 3** *(Lipschitz in expectation)* | $\mathbb{E}_z[\|\hat{F}(u,z)-\hat{F}(v,z)\|^2]\le L^2\|u-v\|^2,\ \forall u,v\in U$（在 monotone inclusion / Halpern 迭代框架下，$L=1$ 即对应 (MSS)） | **是** (PAGE/SVRG-type Halpern) |
| **2024** | Xufeng Cai, Ahmet Alacaoglu, Jelena Diakonikolas, *Variance Reduced Halpern Iteration for Finite-Sum Monotone Inclusions* | `arXiv:2310.02987`; ICLR 2024 | **Assumption 2** & **Assumption 3** | **Assumption 2**: *"The operator $F:\mathbb{R}^d\to\mathbb{R}^d$ is $L_Q$-Lipschitz in expectation... $\mathbb{E}_{\xi\sim Q}\|F_\xi(u)-F_\xi(v)\|^2\le L_Q^2\|u-v\|^2$."*<br>**Assumption 3**: *"The operator $F:\mathbb{R}^d\to\mathbb{R}^d$ is $1/L$-cocoercive on average, i.e., for any $u,v\in\mathbb{R}^d$, $\langle F(u)-F(v),u-v\rangle \ge \frac{1}{nL}\sum_{i=1}^n \|F_i(u)-F_i(v)\|^2$."* | **是** (VR Halpern) |
| **2024 / 2026** | Quoc Tran-Dinh, *Variance-Reduced Fast Krasnosel'skiĭ-Mann Methods for Finite-Sum Root-Finding Problems* | `arXiv:2406.02413`; *Math. Oper. Res.* 2026 | **Assumption 1(b)** | 有限和 average co-coercivity：$\frac{1}{n}\sum_{i=1}^n \langle G_i x-G_i y, x-y\rangle \ge \frac{1}{L}\frac{1}{n}\sum_{i=1}^n \|G_i x-G_i y\|^2$（通过 $T_i=I-\frac{2}{L}G_i$ 代数等价于有限和 (MSS)） | **是** (VFKM) |
| **2025** | Quoc Tran-Dinh, *VFOSA: Variance-Reduced Fast Operator Splitting Algorithms for Generalized Equations* | JMLR 26(254):1–68, 2025 (`23-1144`) | **未核实**（不同检索摘录中在 Assumption 1.1(c) 与 Assumption 1.2(F)/(E) 之间存在版本编号差异） | 有限和情形使用 $1/L$-average co-coercive，期望情形涉及 co-coercive in expectation / mean-square Lipschitz（JMLR 终版精确表述**未核实**） | **是** (VFOSA) |

#### B. 重点对照核查（并非全局 (MSS)，需避免混引）

| 年份 | 作者与标题 | arXiv / 期刊 | 假设编号与原文实质 | 与 (MSS) 的关键差异 | 是否用于 VR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2016** | Balamurugan Palaniappan, Francis Bach, *Stochastic Variance Reduction Methods for Saddle-Point Problems* | `arXiv:1605.06398`; NeurIPS 2016 | **Assumption C** (Sec. 2): *"$B=\sum_{i\in I} B_i$, where the only constraint is that each $B_i$ is Lipschitz-continuous (with constant $L_i$)"* | **逐样本 $L_i$-Lipschitz**，并非 mean-square Lipschitz（虽常被后文视为有限和算子 VR 的源头，但未直接写出均方 Lipschitz 假设） | **是** (SVRG / SAGA) |
| **2019** | Tatjana Chavdarova, Gauthier Gidel, François Fleuret, Simon Lacoste-Julien, *Reducing Noise in GAN Training with Variance Reduced Extragradient* | `arXiv:1904.08598`; NeurIPS 2019 | 精确编号**未核实**；假设逐样本 $F_i$ 为 $L_i$-Lipschitz / $\ell_i$-cocoercive | **逐样本** Lipschitz / cocoercive，非均方 Lipschitz | **是** (SVRE) |
| **2021** | Ahmet Alacaoglu, Yura Malitsky, Volkan Cevher, *Forward-reflected-backward method with variance reduction* | `arXiv:2002.00104`（COAP 80(2):321–346, 2021） | 精确编号核实中见 Assumption 1 要求 $F$ $L$-Lipschitz、各 $F_i$ 逐样本 $L_i$-Lipschitz（具体随机子条款编号**未核实**） | 逐样本 $L_i$-Lipschitz，非均方 Lipschitz | **是** (VR-FRB) |
| **2021** | Nicolas Loizou, Hugo Berard, Gauthier Gidel, Ioannis Mitliagkas, Simon Lacoste-Julien, *Stochastic Gradient Descent-Ascent and Consensus Optimization for Smooth Games: Convergence Analysis under Expected Co-coercivity* | `arXiv:2107.00052`; NeurIPS 2021 | **Assumption 3.3 (Expected Cocoercivity)**: $\mathbb{E}_{\mathcal{D}}[\|\xi_v(x)-\xi_v(x^*)\|^2] \le \ell_\xi \langle \xi(x), x-x^*\rangle,\ \forall x\in\mathbb{R}^d$（$\xi(x^*)=0$） | **仅对固定解 $x^*$ 成立（star-type）**！在 $T_v=I-\frac{2}{\ell_\xi}\xi_v$ 下仅等价于 **mean-square quasi-nonexpansive**（对 $(x,x^*)$ 成立），严格弱于对所有 $(x,y)$ 成立的 (MSS) | **否** (SGDA / SCO) |
| **2022 / 2023** | Damek Davis, *Variance reduction for root-finding problems* | *Math. Program.* 197(1):375–410, 2023 (online 2022; DOI: `10.1007/s10107-021-01758-4`) | 精确假设编号**未核实**（无公开同名 arXiv 预印本）；使用针对解点 $x^*$ 的 average cocoercivity（$\frac{1}{n}\sum_i \|G_i(x)-G_i(x^*)\|^2 \le L\langle G(x), x-x^*\rangle$）与 quasi-strong monotonicity | 同样为 **star-type（仅在 $x^*$ 处）**，非全局 $(x,y)$ 版 (MSS) | **是** (SMART 等) |
| **2022 / 2023** | Aleksandr Beznosikov, Eduard Gorbunov, Hugo Berard, Nicolas Loizou, *Stochastic Gradient Descent-Ascent: Unified Theory and New Efficient Methods* | `arXiv:2202.07262`; AISTATS 2023 | Expected Cocoercivity（索引摘录显示 Assumption 3.1 / 3.3 存在版本差异，精确编号**未核实**） | 继承 Loizou et al. (2021) 的 **star-type** Expected Cocoercivity（仅相对 $x^*$） | 部分涉及 VR（具体条款**未核实**） |

> **最早出处小结**：
> - 若要求**一般算子（VI / monotone inclusion）的全局 mean-square Lipschitz**（对所有 $x,y$ 成立），最早明确代表作是 **Alacaoglu & Malitsky (2021/2022, `arXiv:2102.08352`, Assumption 1(iv))**（在 minimax 梯度算子特例下，**Luo et al. 2020, `arXiv:2001.03724`, Assumption 2** 更早采用，承袭自优化界 SPIDER 2018 的 mean-squared smoothness）。
> - 若要求**全局 average co-coercivity**（在 $T_i=I-\frac{2}{L}G_i$ 下代数等价于有限和版 (MSS)），在单调包含/不动点 VR 中明确写出的代表作有 **Cai, Alacaoglu, & Diakonikolas (2024, `arXiv:2310.02987`, Assumption 3)** 与 **Tran-Dinh (2024, `arXiv:2406.02413`, Assumption 1(b))**。
> - **Palaniappan & Bach (2016)** 仅假设逐样本 $L_i$-Lipschitz；**Loizou et al. (2021)** 与 **Davis (2023)** 的 expected / average co-coercivity 均为 star-type（仅对 $(x,x^*)$ 成立），不应与全局 (MSS) 混为一谈。

---

### 3. 结论与修改建议

#### (1) 原引用句是否成立？
**不成立。** 原句 `"The following assumption is widely used in variance-reduction methods \citep{cortild2026stochastic,trandinh2024vrfkm}."` 存在两处明显问题：
1. **错误引用 `cortild2026stochastic`（双重失实）**：Cortild–Cartis–Peypouquet (`arXiv:2604.22581`) **既不是** variance-reduction 方法（其核心是不使用 variance reduction 的 vanilla SKM），也**没有假设** mean-square nonexpansive (MSS)，而是假设更强的逐样本几乎必然 nonexpansive（Assumption 2.1）。必须从该句中移除。
2. **引用 `trandinh2024vrfkm` 表述不够精确**：Tran-Dinh (`arXiv:2406.02413`) 确实是 variance-reduction 方法，但其 Assumption 1(b) 写的是有限和上的 **$1/L$-average co-coercivity**，只有在作变换 $T_i = I - \frac{2}{L}G_i$ 后才代数等价于有限和特例下的 (MSS)。若不加说明地直接援引，审稿人核对 Assumption 1(b) 时会认为引用不准确。

#### (2) 建议改写的一句英文与推荐引用的 4 篇文献
- **建议改写（精确交代 (MSS) 与 mean-square Lipschitz ($L=1$) 及 average co-coercivity 的对应关系）**：
  > *"Assumption (MSS) is the nonexpansive ($L=1$) specialization of the mean-square (or average) Lipschitz condition—and, under the correspondence $T_\xi = I - \frac{2}{L}G_\xi$, the stochastic analogue of average co-coercivity—widely used in variance-reduced methods for variational inequalities, monotone inclusions, and fixed-point problems \citep{alacaoglu2022stochastic,cai2022stochastic,cai2024variance,trandinh2024vrfkm}."*
  （若希望更精炼且严格限定在直接写出一般期望形式 $\mathbb{E}\|F_\xi(u)-F_\xi(v)\|^2 \le L^2\|u-v\|^2$ 的文献，可只保留前 3 篇 `\citep{alacaoglu2022stochastic,cai2022stochastic,cai2024variance}`，删去破折号插入语。）

- **推荐引用的 4 篇文献（均已核实假设编号与原文公式；投稿前仍建议对照各自 PDF 全文做终检）**：
  1. **Alacaoglu & Malitsky (2022)**, *Stochastic Variance Reduction for Variational Inequality Methods*, COLT 2022 (`arXiv:2102.08352`) — **Assumption 1(iv)**（$L$-Lipschitz in mean，VR-EG / VR-FBF / VR-FoRB）。
  2. **Cai, Song, Guzmán, & Diakonikolas (2022)**, *Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusions*, NeurIPS 2022 (`arXiv:2203.09436`) — **Assumption 3**（Lipschitz in expectation，VR stochastic Halpern）。
  3. **Cai, Alacaoglu, & Diakonikolas (2024)**, *Variance Reduced Halpern Iteration for Finite-Sum Monotone Inclusions*, ICLR 2024 (`arXiv:2310.02987`) — **Assumption 2**（$L_Q$-Lipschitz in expectation）与 **Assumption 3**（$1/L$-cocoercive on average，finite-sum VR Halpern）。
  4. **Tran-Dinh (2024/2026)**, *Variance-Reduced Fast Krasnosel'skiĭ-Mann Methods for Finite-Sum Root-Finding Problems*, `arXiv:2406.02413` (*Math. Oper. Res.*, 2026) — **Assumption 1(b)**（有限和 average co-coercivity，通过 $T_i=I-\frac{2}{L}G_i$ 等价于有限和 (MSS)，VFKM）。
