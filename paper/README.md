# Stochastic Fast KM 初稿

> 2026-11-29：本文件的进展、待办、待验证和当前状态各节已并入 `../core/PROJECT_STATUS.md` 与 `../core/定位.md`，以 core 为准。本文件保留编译说明、术语对照和文献来源。

主文件：`main.tex`（Fast KM 与 Fast OGDA 合并稿）。参考文献：`references.bib`。

```bash
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

## 本周任务（2026-11-02 起）

背景：Boţ 10-30 转来 Nguyen-Trung–Necoara–Tran-Dinh, *Optimistic Gradient Algorithms with Randomized Coordinate and Variance Reduction Strategies for Composite Inclusions*（OMS 投稿稿，未发表）。对照与 Tran-Dinh 组主线见 `../memory/notes/tran-dinh-roadmap-20261102.md`。

### Fast KM

1. 在 $T$ nonexpansive 的固定假设下，分别在 N1、N2、N3 中判断 last iterate 能否达到 $\mathbb{E}\lVert x_K-Tx_K\rVert^2\lesssim\frac{D^2}{K^2}+\frac{\sigma^2}{K}$；如果不能，给出原因。
2. N1：确定固定参数（不收敛）和依赖 horizon 的参数（Yang，可达）之间的界线。
3. N3：判断加速只需要 MSS，还是需要 OMS 那样的 average co-coercivity。
4. 借 OMS 第 4 章的 Lyapunov 构造，把现有 draft 写清楚。

### Fast OGDA

1. 固定 batch：判断 $\mathbb{E}\lVert V(z^K)\rVert^2\lesssim\frac{L^2D^2}{K^2}+\frac{\sigma^2}{bK}$ 能否达到，分 $L_\Delta=0$ 和 $L_\Delta>0$ 两种情形；如果不能，给出机制。
2. 把速率分成确定项和随机项，说明 momentum 加速的是哪一项、是否放大了噪声。
3. 增长 batch：和 VAPEG Cor 3.4 对照，查清普通 mini-batch 在我们的框架下只能证到 $q>4$、而 VAPEG 是 $q>3$ 的原因。
4. STORM（N3）：把已有的 $q>1$ 加紧下界，作为"最少需要什么条件"的答案写进稿子。
5. 读 VAPEG：判断它的 fast OG 和 Fast OGDA 是否等价。

## 当前进展（2026-10-22）

基准：`d75c431` 的进展记录；§4.2 的 reuse 段落和算法调整已在 `5d783d1` 推送。以下状态按当前 `main.tex` 核对；§4.3、Q2–Q3 和文档更新随本次提交同步。

暂定标题：*Last-Iterate Rates of Stochastic Fast Krasnosel'skiĭ–Mann Iterations: Momentum, Implicit Variance Reduction, and Decaying Noise*。

## 主线

**Q1 立基准 → Q2 给出反例 → Q3 留作开放问题。**

1. **Q1**：以 Bravo–Cominetti Theorem 4.4 给出的 stochastic KM last-iterate expectation bound $O(\log k/k^{1/6})$ 为基准。该 upper bound 不证明其他速率不可能。
2. **Q2**：pure Fast KM 的固定参数不能普遍保证 residual 的 mean-square convergence。具体地，$T=0$ 且 noise variance 有正下界时，residual 的二阶矩不趋于零。这是反例结论，不是所有 bounded-variance 实例的共同性质，也不直接给出 expectation 或 almost-sure 的不可能性。
3. **Q3**：研究 decaying noise 下的 almost-sure residual rate 与迭代点收敛。当前只列目标和候选条件，充分性尚未证明。

## 范围约定

1. 讨论渐近与 almost-sure 结果；保留 Q1 的 expectation 基准和 Q2 的 mean-square 反例，不展开 horizon-dependent 参数、finite-horizon bound 或 sample complexity。
2. 算法固定为 pure Fast KM：$s=1$、$\alpha>2$ 固定；初始化查询一次，之后每步一次新 oracle 调用，复用上一步的 response。
3. §4.3 使用 $\rho_k=\alpha/(k+\alpha)$，momentum 系数为 $1-\rho_k$。N6 只是候选充分条件。

## 已完成的修改

| 位置 | 当前内容 | 状态 |
|---|---|---|
| §1 与 Table 1 | Q1–Q3 主线；区分 expectation、mean-square 和 almost-sure 目标；删除 stochastic iKM 的 horizon-dependent 比较行和 $q>1$ 的样本数论证 | 已写入 |
| §1 开头与 §2 | 问题 (FP) 与 nonexpansive 条件在引言首段以文字给出，不设 assumption 环境；§2 给出 filtration 与条件无偏 oracle | 已写 |
| §3 | Q1 与 stochastic KM 已有结果，引用 BC Theorems 2.10、4.4 和 Remark 5.3 | 已写；保留 Q1 |
| §4.2 | 显式 stored response 与更新式；算法不依赖 $a_k,d_k$ | 已推送 `5d783d1`；后续局部编辑以当前源码为准 |
| §4 | 4.1：$s=1$、$\rho_k$、Algorithm 1、Q2；4.2：机制分解式 → $\eta_k$ → Proposition 4.1（$T=0$ 反例）→ Answer to Q2 → perturbation 路线：reduction → Lemma 4.2 → Remark 4.3（对照 BC Remark 2.3）| 已写入 `main.tex` |
| §4.4 | 原 horizon-dependent parameters 及其 Q2 回答 | 已从正文删除 |
| §5 | 同一个量 $k^2\sigma_k^2$ 的两种条件：mean-square 必要条件 $k^2\mathbb E\sigma_k^2\to0$（$q>2$，$T=0$）与 almost-sure 候选充分条件 N6-$\ell^2$（$q>3$，Attouch 等 Thm 3.1，针对 Ravine 方法）；Q3 问 almost-sure 门槛在 $q>2$ 还是 $q>3$；删去 N6-$\ell^1$ | 已写入 |
| 记号 | §4.3 统一为 $\rho_k$；VR 比较使用 “a tunable weight” 的无符号表述；§5 使用 $\alpha_k=1-\rho_k$ | 已处理 |
| Applications | $\operatorname{Fix}T_{BF}$ 刻画、prox 有偏反例等 | 源码注释保留，当前 PDF 不显示 |
| 给 Boţ 的邮件 | 中英文定稿 | 据作者提供的进展，待发送；本次未核对邮件稿，未发送 |

最近一次完整编译通过，未发现未定义引用或公式溢出；编译结果不替代数学证明核查。

## 核心数学内容

本文的推导见 `lem:noise` 和 `prop:fixed`；来源与结构对照见 `../core/writing-phrasebook.md`。

新噪声同时进入 relaxation step 与 momentum term：

$$
\eta_k=\frac{\rho_k}{2}e_k+(1-\rho_k)(e_k-e_{k-1}).
$$

Lemma 4.2 将 auxiliary sequence 写成

$$
u_{k+1}=\Bigl(1-\frac{\rho_k}{2}\Bigr)e_k+v_{k+1},\qquad
v_{k+1}=\Bigl(1-\frac{\rho_k}{2}\Bigr)v_k+b_ke_{k-1},
$$

其中

$$
b_k=\frac{\alpha(\alpha-2)}{4(k+\alpha)(k+\alpha-1)}=O(k^{-2}).
$$

stored error 的净系数为 $O(k^{-2})$，new error 的系数 $1-\rho_k/2\to1$。关于 $v_k$ 的衰减仍须结合 noise 条件分析。

Proposition 4.1：对 $T=0$，在 Assumption 3.2 下取 $\sigma_k^2=\sigma^2>0$，

$$
\mathbb E\lVert x_{k+1}-Tx_{k+1}\rVert^2\geq\frac{\sigma^2}{4},\qquad k\geq1.
$$

Q3 涉及两个不同结论：

- **mean-square 必要条件**：由同一反例的逐步下界，root-mean-square residual 为 $o(1/k)$ 要求 $k^2\mathbb E\sigma_k^2\to0$。对 deterministic profiles $\sigma_k^2\asymp k^{-q}$，这要求 $q>2$。
- **almost-sure 候选充分条件**：N6-$\ell^2$ 为 $\sum_k(k+1)^2\sigma_k^2<\infty$ almost surely；对上述 deterministic profiles，当且仅当 $q>3$ 成立。它是否足以保证当前算法的 almost-sure 目标尚待证明。

两者涉及相同的加权 variance 量，但收敛意义不同，不能直接作为同一门槛的上下界。

## 待办

1. （已完成）§5 按 $k^2\sigma_k^2$ 重写，Q3 按收敛意义区分。
2. 按最新拟议格式，将 `cor:skm` 的引用放入标题可选参数 `[{\cite[...]{...}}]`；当前仍为正文开头的引用写法。
3. 核对 Table 1、Q2 回答与 Proposition 的指标是否始终一致，避免由 mean-square 反例推断 expectation 或 almost-sure 不可能性。
4. 给 Boţ 的邮件待作者发送。

## 待验证

1. **N6-$\ell^2$ 的适用性**：Attouch–Fadili–Kungurtsev Theorem 3.1 针对 Ravine 方法；当前 pure Fast KM 的 almost-sure 能量分析尚未建立。
2. **确定性 perturbation 定理的出处**：尚未核实一条可直接用于当前递推的 inexact Fast KM 定理。§4.3 的文献概述不作为这种定理的替代。
3. **随机 Fast KM 与 iKM 的等价关系**：杨等人 Appendix A 中的确定性对应关系不直接作为随机等价证明；当前主线不使用这一推断。

## 已固定的数学设定

1. $\mathbb R^d$，Euclidean 范数，固定非扩张算子，非空不动点集合。
2. 查询点为当前迭代点，误差条件无偏，$\sigma_k^2:=\mathbb E[\lVert e_k\rVert^2\mid\mathcal F_k]$；有界方差作为 Assumption 3.2 在 §3 用到时引入。
3. 固定 $\alpha>2$，$s=1$；一次初始化查询，之后每步一次新查询，上一步返回值保存后复用。
4. 令 $\rho_k=\alpha/(k+\alpha)$；组合误差 $\eta_k=(1-\rho_k/2)e_k-(1-\rho_k)e_{k-1}$，条件均值 $-(1-\rho_k)e_{k-1}$。
5. N6 采用 Attouch–Fadili–Kungurtsev Thm 3.1 中条件的加权可和形式；该定理针对 Ravine 方法，对当前 Fast KM recursion 的适用性待验证。

## 补充材料的采用边界

- 采用：目标算子固定、随机性来自查询、期望梯度例子、完整 prox 估计未必无偏。
- 不采用“所有近端/PDHG 随机实现都满足无偏算子模型”。引言只给有明确依据的采样梯度例子。
- 不采用“已有文献都没有使用过去的估计”。本地 AFP 比较笔记已经说明其消元式也含前一步估计，不能把这种结构本身写成新贡献。
- 不采用“一致有界方差必然导致残差不趋零”。有界方差上界也允许实际误差为零；失效结论必须说明具体噪声和算子。
- 不把 $q>2$、$q>3$ 写成一般非线性算子的精确门槛。当前材料中的标量例子不能替代一般定理。
- 不把几乎必然 little-o 直接换算为期望样本复杂度；还需要可量化的有限时域界。
- 不把历史误差的条件均值非零写成“Robbins–Siegmund 失效”；它说明需要处理额外项或选择合适的能量。

## 术语与固定表达对照

| 本稿采用表达 | 核对出处 | 用途 |
|---|---|---|
| nonexpansive operator; fixed-point residual | Yang 等人 §2.1、Theorem 1；Boţ–Nguyen §1 | 问题与指标 |
| stochastic oracle; conditionally centered stochastic noise | Yang 等人 §2.2，式 (6)–(8) | 随机查询模型 |
| all information available immediately before the oracle call | Yang 等人 §2.2 | filtration 的时间约定 |
| strongly measurable | Yang 等人 §2.2 | Hilbert 值随机变量 |
| last-iterate; root-mean-square | Yang 等人 §1.1、Theorem 1 | 有限时域结果的比较 |
| weak convergence of the iterates | Boţ–Nguyen Theorem 3.4 | 确定性结论和研究目标 |
| almost sure convergence of iterates | AFP §3.2(d)、Theorem 2；Bravo–Cominetti 摘要 | 随机目标 |
| extrapolation term; operator evaluations at the previous iterates | Boţ–Nguyen Remark 2.1 | 更新中的历史算子值 |

全文统一采用 `fixed-point`、`cocoercivity`、`almost-sure` 作定语，`almost surely` 作副词。引用文献标题保留导出写法。

没有作为原文固定表达引用的内容：`retains the preceding evaluation` 和关于 `stored response` 的句子是对式 (3.1) 实现方式的描述；N6 的候选地位、研究目标、噪声组合恒等式和 prox 反例是本稿的数学说明，不作为已有文献定理归因。

已核对表达同步保存于 `../core/writing-phrasebook.md`。

## 文献来源

- Boţ–Nguyen：Crossref DOI `10.1137/22M1504305` 导出 BibTeX；结论核对本地 arXiv v2 原文 Algorithm 2.1、Theorems 3.4–3.5。
- Bravo–Cominetti：Crossref DOI `10.1137/22M1515550` 导出 BibTeX；采样梯度例子核对本地期刊文本 §4.3。
- Yang 等人：arXiv `2609.28543` 官方 BibTeX 与源码；模型核对 §2.2，RMS 界核对 Theorem 1。
- Nguyen-Trung–Tran-Dinh：arXiv `2512.13547` 官方 BibTeX；已有几乎必然结果核对 v1 Theorem 2。这里只陈述原文提供的结果，不声称其全部证明已经独立验证。

参考文献仅规范化 citation key、TeX 重音和数学标题标记，没有自行补造书目字段。

## 当前状态（2026-10-29，方向已转向）

主线改为：Fast OGDA 加 mini-batch STORM 求解随机单调方程，研究 almost-sure 加速所需的 batch 增长门槛。旧稿 `main.tex`（stochastic Fast KM）暂停，内容作为动机保留。

- **新稿**：`main.tex`，39 页，可编译（natbib + BibTeX）。参照与 TODO 见 `../core/writing-sources.md`。
- **推导与核对**：`notes/overnight-20261029/`，从 `SUMMARY.md` 读起。

| 结果 | 状态 |
|---|---|
| 主定理：$\gamma_k=c/(k+\alpha)$，$c>1$，$b_k\asymp k^q$，$q>1$ ⇒ $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$，$k\lVert V(z^k)\rVert\to0$ a.s.，迭代点 a.s. 弱收敛（文献需 $q>3$） | 已证；Opus 核对与 Codex 审查均为小修，已改入新稿 |
| 下界：任何算法，$q\le1$ 时 a.s. $o(1/k)$ 概率为 0；均方 $\ge\sigma^2/(n_k+\cdots)$ | 已证并核对；紧性只对 a.s. $o(1/k)$，不对 (b) 的求和 |
| 固定 batch 不相容（$L_\Delta>0$，退化方向再注入） | 已证并核对，单个实例 |
| 复合情形 $0\in F+A$，模板 Fast RFB（Fast FB 需 cocoercive） | 已推导（`E-composite.md`）；Codex 审查进行中，结果见 `E-codex-review.md`；未并入新稿 |

## 下一步

1. 读 `E-codex-review.md`，复合情形并入新稿。
2. 系统查新：凸极小化中"加速 + STORM"的已有工作。
3. 去掉 $\nu$：$b_k\asymp k\log^pk$ 是否足够，若成立则复杂度 $\epsilon^{-2}\log^p$，接近 Lee–Kim 下界（最值得推）。
4. 连续时间对应（消失阻尼 $c/t$，接 Boţ–Schindler），面向 FoCM/MP。
5. 新稿 TODO：Yoon–Ryu 下界定理号与算法类；书目细节；致谢。
