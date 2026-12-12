老大，我先读取 `~/agent-hub/STATUS.md`、`~/.claude/references/literature-sources.md` 以及项目入口文档，确认当前项目的文献库位置与引用核对规范。
我已读完项目入口文件，接下来读取 `domains/research/` 下的工作流规范与引用核对技能说明，同时查看项目的 `paper/references.bib` 以核实已有文献的完整条目。
我已确认 `paper/references.bib` 的现有条目与工作流要求，接下来读取 `cite-check.md`、`paper/main.tex` 前两节、`core/文献清单.md` 与 `lit-seed-list-20261125.md`，核对正文上下文及本地已缓存的文献全文路径。
我已读完 `paper/main.tex` 第 1 节与核心文献清单，接下来读取 `paper/main.tex` 第 2 节完整上下文，并并行核查本地缓存的 Lee–Kim、Fast RFB 与 BCH26 原文及 `memory/` 目录下的其余文献缓存。
我已定位到本地文献原文缓存，接下来继续读取 `paper/main.tex` 第 2 节后续行段以确认章节边界，同时读取 `vr_fast_km.txt`（`trandinh2024vrfkm`）、`leekim.txt` 下界章节及缓存目录清单，逐一核对原始文献中的定义与假设编号。
我已核对 `paper/main.tex` 第 2 节边界及 `trandinh2024vrfkm` 第 1 节，发现 `trandinh2024vrfkm` 的 Assumption 1(b) 针对采样算子本身而非纯噪声差分。接下来读取 `leekim.txt` 第 5 节与附录 C、`vr_splitting.txt`（`trandinh2025vfosa`），并查找 `nguyentrung2026oms`（arXiv:2611.00334）与其余相关原文缓存。
我已核实 `trandinh2025vfosa`（Assumption 1.2(E)）与 `leekim.txt` 的下界模型表述，接下来读取 `oms_2611.00334.txt`（`nguyentrung2026oms`）、`foster2019/f.txt`（`foster2019complexity`）以及 BCH26 原文的第 2 节，同时定位 `oms_2611.00334.txt` 的第 4 节假设与 `paper/main.tex` 的下界附录。
我已核实 `oms_2611.00334.txt` 的 Assumption 4.1(i) 同样针对有限和全算子差分而非噪声差分，接下来读取 `direct_dual.txt`、`dual_anchor.txt`、`foster2019/f.txt` 的 oracle 定义以及 `paper/main.tex` 的附录 `app:proof-lower`，核查 cocoercivity in expectation 与算法类的确切文献出处。
我已核实 `direct_dual.txt`（Yoon–Loizou 2026）与 `vfog.txt`（`trandinh2025vapeg`）中的假设表述，确认文献中的 cocoercivity in expectation 均作用于采样算子全量差分。接下来核查本地 Zotero 存储目录中最新修订版 Lee–Kim（`U9S6DMZC`）与 Fast RFB 正式版（`YLIN9W8S`）的第 2 节编号是否与预印本一致。
我已找到本地 Zotero 目录下的最新版 Lee–Kim（`U9S6DMZC`）与 Fast RFB 期刊版（`YLIN9W8S`），接下来提取这两份 PDF 前 5 页文本以核对正式编号，并并行读取 `vrhalpern.txt`（Cai et al., 2022）与 `combettes_pesquet.txt`（`combettes2015stochastic`）。
我已读取 `vrhalpern.txt`（Cai et al., 2022）与 `combettes_pesquet.txt`（`combettes2015stochastic`）的前置章节，接下来核对 Zotero 最新版 Lee–Kim（`U9S6DMZC`）第 2 节全文、`combettes_pesquet.txt` 参考文献列表，以及 `fast_ogda.txt`（`bot2025fastogda`）与 `ravine.txt`（`attouch2026ravine`）的前置预备知识引用惯例。
我已核对 `combettes_pesquet.txt` 参考文献列表与 `fast_ogda.txt` 引言，接下来提取最新版 Lee–Kim（`U9S6DMZC`）第 2–4 页全文，并读取 `ravine.txt`（`attouch2026ravine`）与 `fastfb.txt`（`bot2026fastfb`）的前置设定，核实 Hilbert 空间随机变量、mini-batch 方差上界及 tangent residual 的出处。
我已提取最新版 Lee–Kim 第 2 节前半部分及 `ravine.txt`、`fastfb.txt` 前置内容，接下来补读 Lee–Kim 第 2 节后半部分及参考文献列表，核对 `fastrfb.txt` 参考文献中的 tangent residual 原始出处，并通过网页检索核实 Arjevani et al. (2023) 与 Bauschke–Combettes (2017) 的章节与定义编号。
接下来我补读最新版 Lee–Kim 第 2 节后半段的行文（含 `single-loop` 与 `fixed-query` 定义），同时核查 `fastfb.txt` 与 Fast RFB 期刊版参考文献中关于算子理论教材与 tangent residual 的具体编号。
我已核实最新版 Lee–Kim 第 2 节全文（含 `fixed-query` 与 `single-loop` 原文），接下来提取 Fast RFB 期刊版参考文献列表，并并行检索 Cai et al. (2022/2024) 中 tangent residual 的原始定义位置、Arjevani et al. (2023) 的 oracle/algorithm 类章节编号以及 Cutkosky & Orabona (2019) 的假设编号。
我已核实 Fast RFB 期刊版的参考文献列表与 Cutkosky & Orabona (2019) 的章节结构，接下来检索本地 Zotero 存储目录中的候选文献 PDF，并并行核实 Cai–Oikonomou–Zheng（tangent residual 原始出处）、Fang et al. (2018, SPIDER) 与 Loizou et al. (2021, expected cocoercivity) 的精确书目元数据与定义编号。
我已核实 Loizou et al. (2021) 与 Fang et al. (2018) 的假设结构，接下来检索 Cai–Oikonomou–Zheng（arXiv:2204.09228）的期刊发表信息、Pethick et al. (2023) 的 arXiv 编号与假设编号，以及 Arjevani et al. (2023) 的 DOI 与定义编号，确保所有推荐文献的元数据与位置编号准确无误。
接下来我做最后一轮书目编号核实，检索 Arjevani et al. (2023) 的确切 DOI，以及 Cai–Oikonomou–Zheng (NeurIPS 2022 / ICML 2024) 与 Cai–Zheng (ICLR 2023) 的精确 arXiv ID 与会议信息。
接下来我用本地 `opt_theory_collection` 检索脚本核实 Cai–Oikonomou–Zheng (ICML 2024)、Pethick et al. (ICLR 2023) 与 Chen–Luo (JMLR 2024) 的正式书目条目。
老大，核对已完成。以下基于 [references.bib](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib) 与候选文献全文给出 §2 的逐句引用审查结果。

### 精华总结

§2 共有 **5 处必须补引或替换引用**、**4 处建议补引**、**2 处可选补引**。最紧迫的问题集中在四点：`tangent residual` 缺少术语出处、下界算法类 $\mathcal{A}(b)$ 缺少随机 oracle 复杂度模型出处、`"standard in stochastic variance reduction"` 仅引 2026 年预印本 `lee2026fixed`、`fixed-query` 缺少术语出处，以及 Remark 2.1 中 `trandinh2024vrfkm` 与 `nguyentrung2026oms` 的术语、设定和不等式左端均与原文不符。

### 结论

1. **必须补齐原始与代表性文献**：在 `tangent residual`、算法类 $\mathcal{A}(b)$、`"standard in stochastic variance reduction"` 与 `fixed-query` 四处补入原始出处或基础框架文献。
2. **必须核正 Remark 2.1 的引用与表述**：将支撑 `cocoercivity in expectation` 的文献替换为 `.bib` 已有的 `trandinh2025vfosa`（并可并引 Yoon & Loizou 2026），同时区分文献中的采样算子全量差分条件与本文写出的中心化噪声差分条件。
3. **建议补齐算子理论教材与经典随机 VI 先例**：在开篇算子假设与问题类处补入 Bauschke & Combettes (2017) 与 Juditsky–Nemirovski–Tauvel (2011) 等标准文献。

---

### 一、需要补参考文献的位置（逐句检查）

#### 1. 开篇空间与可测结构

1. **位置**：
   ```latex
   Throughout the paper, $\Hil$ is a real separable Hilbert space with its Borel $\sigma$-algebra, and the constants $L>0$, $\sigma\ge0$, $D>0$, and $L_\Delta\ge0$ are fixed.
   ```
2. **需要引用的原因**：无穷维可分 Hilbert 空间上的 Borel 随机元、Bochner 积分与条件期望属于随机算子分析的测度论基础约定，SIAM J. Optim. 同类 Hilbert 空间随机分裂论文常在此处给出概率论依据。
3. **建议文献**：
   - Patrick L. Combettes, Jean-Christophe Pesquet, *Stochastic Quasi-Fejér Block-Coordinate Fixed Point Iterations with Random Sweeping*, SIAM Journal on Optimization, 25(2):1221–1248, 2015, DOI: `10.1137/140971233`（`.bib` 已有：`combettes2015stochastic`）。
   - Michel Ledoux, Michel Talagrand, *Probability in Banach Spaces: Isoperimetry and Processes*, Springer, 1991, DOI: `10.1007/978-3-642-20212-4`；或 Tuomas Hytönen, Jan van Neerven, Mark Veraar, Lutz Weis, *Analysis in Banach Spaces, Volume I: Martingales and Littlewood-Paley Theory*, Springer, 2016, DOI: `10.1007/978-3-319-48520-1`。
4. **该文献中对应的位置**：`combettes2015stochastic` 的 **Notation 2.1**；Ledoux & Talagrand (1991) 的 **Chapter 1（Sections 1.2–1.3）**；Hytönen et al. (2016) 的 **Section 1.2 与 Section 2.6**。
5. **必要程度**：可选。

---

#### 2. 单调复合 inclusion 基本假设（Assumption 2.1）

1. **位置**：
   ```latex
   The operator $F:\Hil\to\Hil$ is monotone and $L$-Lipschitz continuous, the operator $A:\Hil\rightrightarrows\Hil$ is maximally monotone, and $Z:=\zer(F+A)\ne\emptyset$.
   ```
2. **需要引用的原因**：正文未行内定义 `monotone`、`maximally monotone`、`$\zer$`（以及下文 Definition 2.2 中的 resolvent `$J_{\gamma A}$`），按 SIAM J. Optim. 与 FoCM 惯例应给出算子理论教材出处及复合单调 Lipschitz inclusion 设定的先例。
3. **建议文献**：
   - Heinz H. Bauschke, Patrick L. Combettes, *Convex Analysis and Monotone Operator Theory in Hilbert Spaces*, 2nd ed., Springer, 2017, DOI: `10.1007/978-3-319-48311-5`。
   - Paul Tseng, *A Modified Forward-Backward Splitting Method for Maximal Monotone Mappings*, SIAM Journal on Control and Optimization, 38(2):431–446, 2000, DOI: `10.1137/S0363012998338806`。
   - Radu Ioan Boţ, Dang-Khoa Nguyen, Chunxiang Zong, *Fast Reflected Forward-Backward Algorithm: Achieving Fast Convergence Rates for Convex Optimization with Linear Cone Constraints*, Journal of Scientific Computing, 105(3), Article 73, 2025, DOI: `10.1007/s10915-025-03103-9`（`.bib` 已有：`bot2025fastrfb`）；随机设定对应 Sucheol Lee, Donghwan Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv:2609.35631, 2026（`.bib` 已有：`lee2026fixed`）。
4. **该文献中对应的位置**：Bauschke & Combettes (2017) 的 **Definitions 20.1, 20.20, 23.1 及 Proposition 23.8**；Tseng (2000) 的 **Section 1（Assumption A）**；`bot2025fastrfb` 的 **Section 1.1, eq. (1.3)**；`lee2026fixed` 的 **Assumption 2.1**。
5. **必要程度**：建议。

---

#### 3. 无偏一致有界方差随机 oracle 假设（Assumption 2.2）

1. **位置**：
   ```latex
   The oracle $F(\cdot,\cdot):\Hil\times\Xi\to\Hil$ on a probability space $(\Xi,\mathcal{X},\PP_\xi)$ is jointly measurable, with noise $\delta_\xi(z):=F(z,\xi)-F(z)$ satisfying, for all $z\in\Hil$,
   \begin{equation*}
    \EE_\xi\bigl[\delta_\xi(z)\bigr]=0,\qquad \EE_\xi\norm{\delta_\xi(z)}^2\le\sigma^2.
   \end{equation*}
   ```
2. **需要引用的原因**：无偏且一致有界方差的随机单调算子 oracle 在随机优化与随机 variational inequality 文献中有成熟经典先例，仅在节末 Remark 2.1 指向 2026 年预印本 `lee2026fixed` 不足以交代该标准假设的来源。
3. **建议文献**：
   - Anatoli Juditsky, Arkadi Nemirovski, Claire Tauvel, *Solving Variational Inequalities with Stochastic Mirror-Prox Algorithm*, Stochastic Systems, 1(1):17–58, 2011, DOI: `10.1287/10-SSY011`, arXiv:0809.0818。
   - Arkadi Nemirovski, Anatoli Juditsky, Guanghui Lan, Alexander Shapiro, *Robust Stochastic Approximation Approach to Stochastic Programming*, SIAM Journal on Optimization, 19(4):1574–1609, 2009, DOI: `10.1137/070704277`。
   - Quoc Tran-Dinh, Nghia Nguyen-Trung, *New Accelerated Past-Extragradient Methods with Variance Reduction for Generalized Equations*, arXiv:2508.16791, 2025（`.bib` 已有：`trandinh2025vapeg`）；或 Xufeng Cai, Chaobing Song, Cristóbal Guzmán, Jelena Diakonikolas, *Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusions*, Advances in Neural Information Processing Systems (NeurIPS) 35, 24766–24779, 2022, arXiv:2203.09436。
4. **该文献中对应的位置**：Juditsky et al. (2011) 的 **Section 2.2**（具体公式编号未核）；Nemirovski et al. (2009) 的 **Section 2.1, eq. (2.5)**；`trandinh2025vapeg` 的 **Section 1.1, Assumption 1**；Cai et al. (2022) 的 **Section 2, Assumption 1**。
5. **必要程度**：建议。

---

#### 4. 采样算子均方 Lipschitz 导出界与 $\overline{L}$ 记号

1. **位置**：
   ```latex
   Under Assumptions~\ref{ass:op}--\ref{ass:mss}, $\EE_\xi\norm{F(x,\xi)-F(y,\xi)}^2\le\overline{L}^2\norm{x-y}^2$ with $\overline{L}^2:=L^2+L_\Delta^2$; setting $L_\Delta=0$ recovers additive noise.
   ```
2. **需要引用的原因**：不等式 $\mathbb{E}_\xi\lVert F(x,\xi)-F(y,\xi)\rVert^2\le\overline{L}^2\lVert x-y\rVert^2$ 即文献中广泛使用的采样算子 mean-squared smoothness（或 Lipschitz in expectation）条件，且记号 $\overline{L}^2:=L^2+L_\Delta^2$ 直接沿用自 `lee2026fixed`。
3. **建议文献**：
   - Sucheol Lee, Donghwan Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv:2609.35631, 2026（`.bib` 已有：`lee2026fixed`）。
   - Yossi Arjevani, Yair Carmon, John C. Duchi, Dylan J. Foster, Nathan Srebro, Blake Woodworth, *Lower Bounds for Non-Convex Stochastic Optimization*, Mathematical Programming, 199(1–2):165–214, 2023, DOI: `10.1007/s10107-022-01822-7`, arXiv:1912.02365；或 `trandinh2025vapeg`（`.bib` 已有）。
4. **该文献中对应的位置**：`lee2026fixed` 的 **Section 2（Assumption 2.4 后展示公式及 Footnote 1）**；Arjevani et al. (2023) 的 **Section 2（mean-squared smoothness 定义，公式编号未核）**；`trandinh2025vapeg` 的 **Section 1.1, Assumption 2（取 $\alpha=0$）**。
5. **必要程度**：可选（下文第 8 条补齐方差缩减文献后，此处可不重复加引）。

---

#### 5. 参数化问题类定义（Definition 2.1）

1. **位置**：
   ```latex
   An instance is a tuple $P=(F,A,(\Xi,\mathcal{X},\PP_\xi),F(\cdot,\cdot),z^0)$. The class $\mathcal{P}(L,\sigma,D)$ consists of all instances satisfying Assumptions~\ref{ass:op} and~\ref{ass:bv} with $\norm{z^0-z^\star}\le D$ for some $z^\star\in Z$. The class $\mathcal{P}(L,L_\Delta,\sigma,D)$ further requires Assumption~\ref{ass:mss}.
   ```
2. **需要引用的原因**：将算子、概率分布、随机 oracle 与初值距离上界 $\lVert z^0-z^\star\rVert\le D$ 封装为问题实例族，沿用了随机一阶复杂度下界的问题类形式化框架，且参数组 $(L,L_\Delta,\sigma,D)$ 对应 `lee2026fixed`。
3. **建议文献**：
   - Dylan J. Foster, Ayush Sekhari, Ohad Shamir, Nathan Srebro, Karthik Sridharan, Blake Woodworth, *The Complexity of Making the Gradient Small in Stochastic Convex Optimization*, Proceedings of the Thirty-Second Conference on Learning Theory (COLT), PMLR 99:1319–1345, 2019, arXiv:1902.04686（`.bib` 已有：`foster2019complexity`）。
   - Yossi Arjevani, Yair Carmon, John C. Duchi, Dylan J. Foster, Nathan Srebro, Blake Woodworth, *Lower Bounds for Non-Convex Stochastic Optimization*, Mathematical Programming, 199(1–2):165–214, 2023, DOI: `10.1007/s10107-022-01822-7`, arXiv:1912.02365。
   - Sucheol Lee, Donghwan Kim (2026)（`.bib` 已有：`lee2026fixed`）。
4. **该文献中对应的位置**：`foster2019complexity` 的 **Section 2, eqs. (4), (7), (8)**；Arjevani et al. (2023) 的 **Section 2**；`lee2026fixed` 的 **Section 2, Assumptions 2.1, 2.2, 2.4**。
5. **必要程度**：建议。

---

#### 6. `tangent residual` 术语与精度度量

1. **位置**：
   ```latex
   Accuracy is measured by the tangent residual $\mathcal{R}(z):=\dist(0,F(z)+A(z))$, which reduces to $\norm{F(z)}$ when $A=0$.
   ```
2. **需要引用的原因**：`tangent residual` 源于约束 variational inequality 的切锥投影残差命名并推广至一般复合 monotone inclusion，并非经典凸分析教材术语，且记号 $\mathcal{R}(z):=\operatorname{dist}(0,F(z)+A(z))$ 沿用近期文献，必须交代术语来源与复合/随机设定出处。
3. **建议文献**：
   - Yang Cai, Argyris Oikonomou, Weiqiang Zheng, *Tight Last-Iterate Convergence of the Extragradient and the Optimistic Gradient Descent-Ascent Algorithm for Constrained Monotone Variational Inequalities*, Advances in Neural Information Processing Systems (NeurIPS) 35, 2022, arXiv:2204.09228；以及同作者 *Accelerated Algorithms for Constrained Nonconvex-Nonconcave Min-Max Optimization and Comonotone Inclusion*, Proceedings of the 41st International Conference on Machine Learning (ICML), PMLR 235:5312–5347, 2024, arXiv:2312.16879。
   - Radu Ioan Boţ, Dang-Khoa Nguyen, Chunxiang Zong (2025)（`.bib` 已有：`bot2025fastrfb`）；以及同作者 *Fast Forward–Backward Splitting for Monotone Inclusions with a Convergence Rate of the Tangent Residual of $o(1/k)$*, Numerische Mathematik, 158(5):1757–1807, 2026, DOI: `10.1007/s00211-026-01564-0`（`.bib` 已有：`bot2026fastfb`）。
   - Sucheol Lee, Donghwan Kim (2026)（`.bib` 已有：`lee2026fixed`）；随机单调 inclusion 残差度量先例另见 Cai, Song, Guzmán, & Diakonikolas (2022, NeurIPS 35, arXiv:2203.09436)。
4. **该文献中对应的位置**：Cai et al. (2022, arXiv:2204.09228) 的 **Section 2（具体定义编号未核）**；Cai et al. (2024, ICML) **编号未核**；`bot2025fastrfb` 的 **Section 1.2（$r_{\mathrm{tan}}(z)$ 定义及式 (1.8)）**；`bot2026fastfb` 的 **Section 1.3**；`lee2026fixed` 的 **Section 2（$\mathcal{R}(z)$ 定义处）**；Cai, Song, Guzmán, & Diakonikolas (2022) 的 **Section 2**。
5. **必要程度**：必须。

---

#### 7. 自适应多点查询与带内部随机源的算法类（Definition 2.2 主体）

1. **位置**：
   ```latex
   An algorithm $\mathsf{A}\in\A(b)$ proceeds in iterations $k=0,1,\dots$ with $\xi_1,\dots,\xi_{n_k}$ available at iteration $k$. It may issue two types of queries:
   \begin{enumerate}
    \item[(a)] a stochastic query: choose $x\in\Hil$ and $i\le n_k$, receive $F(x,\xi_i)$;
    \item[(b)] a resolvent query: choose $x\in\Hil$ and $\gamma>0$, receive $J_{\gamma A}(x)$.
   \end{enumerate}
   Every query and the output $z^k$ are measurable functions of responses received so far and an independent random variable $U$.
   ```
2. **需要引用的原因**：该定义给出了带内部随机源 $U$ 且允许对已抽取样本池按索引自适应重复查询的随机算法类（涵盖 global sample-pool / active multi-point oracle），必须阐明其与经典信息复杂度理论及现有随机 oracle 下界框架的对应关系（若第 2 条未引 Bauschke & Combettes 2017，此处 `$J_{\gamma A}(x)$` 亦需补该教材引用）。
3. **建议文献**：
   - Arkadi S. Nemirovskij, David B. Yudin, *Problem Complexity and Method Efficiency in Optimization*, John Wiley & Sons, 1983。
   - Yossi Arjevani, Yair Carmon, John C. Duchi, Dylan J. Foster, Nathan Srebro, Blake Woodworth, *Lower Bounds for Non-Convex Stochastic Optimization*, Mathematical Programming, 199(1–2):165–214, 2023, DOI: `10.1007/s10107-022-01822-7`, arXiv:1912.02365。
   - Dylan J. Foster et al. (2019)（`.bib` 已有：`foster2019complexity`）；以及 Sucheol Lee, Donghwan Kim (2026)（`.bib` 已有：`lee2026fixed`）。
4. **该文献中对应的位置**：Nemirovskij & Yudin (1983) 的 **Chapter 1**；Arjevani et al. (2023) 的 **Section 2（随机算法类）与 Section 5（statistical learning / active multi-point oracle 模型，具体定义编号未核）**；`foster2019complexity` 的 **Section 2, eqs. (8)–(9)（global stochastic oracle $O_f^\sigma$）**；`lee2026fixed` 的 **Section 5（Theorem 5.1）与 Appendix C**。
5. **必要程度**：必须。

---

#### 8. 复合查询计费约定（Definition 2.2 末句）

1. **位置**：
   ```latex
   Each evaluation $F(x,\xi_i)$ counts as one oracle query; resolvent evaluations are not counted.
   ```
2. **需要引用的原因**：仅统计随机前向算子查询而不将精确 resolvent 计算计入 oracle 复杂度属于复合分裂复杂度的特定模型约定，且该句表述直接沿用自 `lee2026fixed` 第 2 节。
3. **建议文献**：
   - Sucheol Lee, Donghwan Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv:2609.35631, 2026（`.bib` 已有：`lee2026fixed`）。
   - Blake E. Woodworth, Nathan Srebro, *Tight Complexity Bounds for Optimizing Composite Objectives*, Advances in Neural Information Processing Systems (NeurIPS) 29, 3639–3647, 2016, arXiv:1605.08003。
4. **该文献中对应的位置**：`lee2026fixed` 的 **Section 2（Assumption 2.4 后第二段）**；Woodworth & Srebro (2016) 的 **Section 2（具体编号未核）**。
5. **必要程度**：建议（若在 Definition 2.2 处已统一引用 `lee2026fixed` Section 2，则已覆盖）。

---

#### 9. `"standard in stochastic variance reduction"` 断言

1. **位置**：
   ```latex
   Re-querying a stored sample $\xi_i$ at a new point provides same-sample oracle access; same-sample access and Assumption~\ref{ass:mss} are standard in stochastic variance reduction~\cite{lee2026fixed}.
   ```
2. **需要引用的原因**：断言同样本重复查询与噪声均方 Lipschitz 条件在随机方差缩减中属于 `"standard"`，不能仅以一篇 2026 年预印本 `lee2026fixed` 作为依据，必须补入随机优化与随机单调 inclusion 方差缩减的代表性原始文献。
3. **建议文献**：
   - Cong Fang, Chris Junchi Li, Zhouchen Lin, Tong Zhang, *SPIDER: Near-Optimal Non-Convex Optimization via Stochastic Path-Integrated Differential Estimator*, Advances in Neural Information Processing Systems (NeurIPS) 31, 689–699, 2018, arXiv:1807.01695；以及 Ashok Cutkosky, Francesco Orabona, *Momentum-Based Variance Reduction in Non-Convex SGD*, Advances in Neural Information Processing Systems (NeurIPS) 32, 2019, arXiv:1905.10018（`.bib` 已有：`cutkosky2019momentum`）。
   - Ahmet Alacaoglu, Yura Malitsky, *Stochastic Variance Reduction for Variational Inequality Methods*, Proceedings of Thirty Fifth Conference on Learning Theory (COLT), PMLR 178:778–816, 2022, arXiv:2102.08352。
   - Xufeng Cai, Chaobing Song, Cristóbal Guzmán, Jelena Diakonikolas, *Stochastic Halpern Iteration with Variance Reduction for Stochastic Monotone Inclusions*, Advances in Neural Information Processing Systems (NeurIPS) 35, 24766–24779, 2022, arXiv:2203.09436；或 Thomas Pethick, Olivier Fercoq, Puya Latafat, Panagiotis Patrinos, Volkan Cevher, *Solving Stochastic Weak Minty Variational Inequalities Without Increasing Batch Size*, ICLR 2023, arXiv:2302.09029（这两篇即为 `lee2026fixed` 原文在此处引用的文献）。
4. **该文献中对应的位置**：Fang et al. (2018) 的 **Section 2, Assumption 1**；`cutkosky2019momentum` 的 **Section 3**；Alacaoglu & Malitsky (2022) 的 **Section 2（具体假设编号未核）**；Cai et al. (2022) 的 **Section 2, Assumptions 2 and 3**；Pethick et al. (2023) **编号未核**。
5. **必要程度**：必须。

---

#### 10. `single-loop` 与 `fixed-query` 术语定义

1. **位置**：
   ```latex
   A method is \emph{single-loop} if it invokes no nested stochastic solver, and \emph{fixed-query} if its per-iteration query count is uniformly bounded.
   ```
2. **需要引用的原因**：`fixed-query` 属于 `lee2026fixed` 专门提出的术语（并非优化领域传统通用词），且本句对 `single-loop` 与 `fixed-query` 的并列定义直接改写自 `lee2026fixed` 第 2 节，必须给出术语出处。
3. **建议文献**：
   - Sucheol Lee, Donghwan Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv:2609.35631, 2026（`.bib` 已有：`lee2026fixed`）。
   - （可选补嵌套子问题对照文献）Lesi Chen, Luo Luo, *Near-Optimal Algorithms for Making the Gradient Small in Stochastic Minimax Optimization*, Journal of Machine Learning Research, 25(387):1–44, 2024, arXiv:2208.05925。
4. **该文献中对应的位置**：`lee2026fixed` 的 **Section 2**（`arXiv:2609.35631v1` Section 2 定义 `fixed-query`；ICLR 2027 修订稿 Section 2 并列定义 `fixed-query` 与 `single-loop`）；Chen & Luo (2024) 的 **Section 4（具体算法编号未核）**。
5. **必要程度**：必须。

---

#### 11. `cocoercivity in expectation` 的出处与公式对应（Remark 2.1）

1. **位置**：
   ```latex
   Additive noise implies cocoercivity in expectation, $\EE_\xi\norm{\delta_\xi(x)-\delta_\xi(y)}^2\le\ell\ip{F(x)-F(y)}{x-y}$~\cite{trandinh2024vrfkm,nguyentrung2026oms}, which implies Assumption~\ref{ass:mss} with $L_\Delta^2=\ell L$.
   ```
2. **需要引用的原因**：`trandinh2024vrfkm` 与 `nguyentrung2026oms` 均只研究有限和设定下的 `average co-coercivity` 且左端为采样算子全量差分，必须补入一般期望设定下明确提出 `cocoercivity in expectation` 的文献（如 `.bib` 已有的 `trandinh2025vfosa`）并核正左端对象。
3. **建议文献**：
   - Quoc Tran-Dinh, *VFOSA: Variance-Reduced Fast Operator Splitting Algorithms for Generalized Equations*, Journal of Machine Learning Research, 26(254):1–68, 2025（`.bib` 已有：`trandinh2025vfosa`）。
   - TaeHo Yoon, Nicolas Loizou, *Direct Acceleration of Stochastic Root-Finding Without Variance Reduction and Regularization*, arXiv:2608.12043, 2026。
   - Nicolas Loizou, Hugo Berard, Gauthier Gidel, Ioannis Mitliagkas, Simon Lacoste-Julien, *Stochastic Gradient Descent-Ascent and Consensus Optimization for Smooth Games: Convergence Analysis under Expected Co-coercivity*, Advances in Neural Information Processing Systems (NeurIPS) 34, 19095–19108, 2021, arXiv:2107.00052。
4. **该文献中对应的位置**：`trandinh2025vfosa` 的 **Section 1(b), Assumption 1.2(E), eq. (2)**；Yoon & Loizou (2026) 的 **Section 3.2, Assumption 3.2**；Loizou et al. (2021) 的 **Section 3, Assumption 3.3**（在解点 $x^\star$ 处定义的 expected co-coercivity）。
5. **必要程度**：必须。

---

### 二、现有三处引用是否恰当

1. **`\cite{lee2026fixed}`（第一处，Definition 2.2 后：`same-sample access and Assumption~\ref{ass:mss} are standard in stochastic variance reduction~\cite{lee2026fixed}`）**
   - **判定**：**内容属实，单独引用不恰当**。
   - **核查依据**：`lee2026fixed` 第 2 节（Assumptions 2.3、2.4 及其后正文）确实定义了 same-sample oracle access 与噪声均方 Lipschitz 条件，并指出二者在随机方差缩减中常用；然而 `lee2026fixed` 为 2026 年预印本（其自身在该句引用的是 Cai et al. 2022 与 Pethick et al. 2023），不能单独充当 `"are standard in stochastic variance reduction"` 的历史与代表性依据，须并引上文第 9 条所列原始文献。

2. **`\cite{lee2026fixed}`（第二处，Remark 2.1 首句：`Assumptions~\ref{ass:bv} and~\ref{ass:mss} coincide with Assumptions~2.2 and~2.4 of~\cite{lee2026fixed}`）**
   - **判定**：**恰当**。
   - **核查依据**：`lee2026fixed`（`arXiv:2609.35631v1` 与 ICLR 2027 修订稿）的 Assumption 2.2 为无偏且二阶矩上界 $\sigma^2$ 的随机算子 oracle，Assumption 2.4 为常数 $L_\Delta$ 的噪声差分均方 Lipschitz 条件，编号与不等式均与本文 Assumptions 2.2、2.3 完全对应（本文在 Assumption 2.2 中额外写明概率空间 $(\Xi,\mathcal{X},\mathbb{P}_\xi)$ 与联合可测性，不影响两项矩假设一致的陈述）。

3. **`\cite{trandinh2024vrfkm,nguyentrung2026oms}`（第三处，Remark 2.1 第二句：`Additive noise implies cocoercivity in expectation, $\EE_\xi\norm{\delta_\xi(x)-\delta_\xi(y)}^2\le\ell\ip{F(x)-F(y)}{x-y}$~\cite{trandinh2024vrfkm,nguyentrung2026oms}`）**
   - **判定**：**不恰当（设定、术语与不等式左端均不一致，且在单调算子类上引发逻辑偏差）**。
   - **核查依据**：
     - `trandinh2024vrfkm`（Section 1.1, Assumption 1(b), eq. (1)）与 `nguyentrung2026oms`（Section 4, Assumption 4.1(i), eq. (36)）均仅处理 $\mathbb{R}^p$ 上的有限和算子，所用名称均为 `average cocoercive` / `average co-coercive`，两文均未包含一般概率空间 $(\Xi,\mathcal{X},\mathbb{P}_\xi)$ 上的 `cocoercivity in expectation`（该术语在 `.bib` 中实际出自 `trandinh2025vfosa` Assumption 1.2(E)）。
     - 在 `trandinh2024vrfkm`、`nguyentrung2026oms` 以及定义期望版 `cocoercivity in expectation` 的 `trandinh2025vfosa` 与 Yoon & Loizou (2026) 中，假设统一写为采样算子全量差分上界：

$$
\mathbb{E}_\xi \lVert F(x,\xi) - F(y,\xi) \rVert^2 \le \ell \langle F(x) - F(y), x - y \rangle
$$

而 Remark 2.1 写出的是中心化噪声差分上界：

$$
\mathbb{E}_\xi \lVert \delta_\xi(x) - \delta_\xi(y) \rVert^2 \le \ell \langle F(x) - F(y), x - y \rangle
$$

由于 $\mathbb{E}_\xi\lVert F(x,\xi)-F(y,\xi)\rVert^2 = \lVert F(x)-F(y)\rVert^2 + \mathbb{E}_\xi\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2$，文献中的 `cocoercivity in expectation` 强制要求确定性算子 $F$ 自身满足 cocoercivity。在本文 Assumption 2.1（$F$ 仅 monotone 且 $L$-Lipschitz）下，additive noise 不能推出文献定义的 `cocoercivity in expectation`；对非零线性斜对称算子 $F$，$\langle F(x)-F(y),x-y\rangle = 0$ 在文献定义下直接迫使 $F\equiv 0$。若保留 Remark 2.1 的数学推导链条，须指明该式为文献 `cocoercivity in expectation`（引 `trandinh2025vfosa` Assumption 1.2(E) / Yoon & Loizou 2026 Assumption 3.2）去掉确定性项后的噪声方差对应条件（二者仅在 $F$ 自身 cocoercive 时相差常数等价）。

---

§2 引用修订的核心在于将近期单篇预印本承载的通用概念还原到各自的原始文献，并厘清采样算子 `cocoercivity in expectation` 与中心化噪声方差内积界在非 cocoercive 单调类上的严格差异。

建议标题：1205 | 待定 | sec2 | 文献 | citation-audit
