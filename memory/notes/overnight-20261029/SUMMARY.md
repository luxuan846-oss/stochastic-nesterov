# 2026-10-29 夜间推导汇总

预算：3 个推导 agent（主定理 Fable，其余 Opus）、每份推导至多 1 个核对 agent（Opus，high）、主定理 1 次 Codex 审查（gpt-6-astra，xhigh）。不重试，不返工；发现的问题只记录。

## B. 信息论下界（`B-lower-bound.md`，核对 `B-check.md`）

**结论：已证明，核对未发现实质错误。**

| 结论 | 状态 |
|---|---|
| Lemma 2.1：高斯位置模型上，对同一样本重复查询不带来关于 $\theta$ 的新信息 | 已证，核对正确 |
| Theorem 3.2：任何算法 $\sup_{\lVert\theta\rVert\le D}\mathbb E\lVert V(z^k)\rVert^2\ge\sigma^2/(n_k+\pi^2\sigma^2/(L^2D^2))$，任意维数 | 已证，核对正确 |
| Corollary 3.4：一致的 $o(1/k^2)$ 需要 $n_k/k^2\to\infty$，即 $q>1$；$q=1$ 时 $\liminf k^2\mathfrak r_k\ge2\sigma^2/b_0$ | 已证，核对正确 |
| Theorem 4.2：若 $\kappa=\liminf n_k/k^2<\infty$，对任何算法和 Lebesgue 几乎所有 $\theta$，$k\lVert V(z^k)\rVert\to0$ 的概率为 0 | 已证，核对正确 |
| Proposition 4.5：对 BRIEF §4 的算法，上一条对每个 $\theta$ 成立 | 已证，需补假设 $b_k\ge1$ |
| Proposition 3.5 / Remark 3.6：合并形式 $\gtrsim L^2D^2/k^2+\sigma^2/n_k$ | 合并论证已证；确定性项只对确定性算法成立（Park–Ryu ICML 2022 Thm 4.6），且初始距离 $D$ 的控制未证（GAP a），随机化算法未证（GAP b） |

需要改的小处：
- 记号 $b_0$ 同时表示调度常数与首批大小，论文中改名。
- Remark 3.6 中"零点集为 $\{y^\star\}$"一句无依据，删去；不影响界。
- BRIEF §6 的 FoCM 定理编号写反了：Theorem 16 是弱收敛，Theorem 17 是 $o(1/k)$ 速率。
- Gill–Levit、Van Trees 的书目信息与 Yoon–Ryu 的定理内容未核对；Foster et al. Thm 11 未核对。

意义：$q>1$ 是对任何算法都成立的必要条件，期望和 almost-sure 两个版本都有。主定理若做到 $q>1$，门槛就是紧的。

## C. 固定 batch 不相容（`C-fixed-batch.md`，核对 `C-check.md`）

**结论：已证明，核对未发现实质错误。** 证明的机制比原先的尺度论证更具体，也修正了它。

| 结论 | 状态 |
|---|---|
| Prop 3.3 / Cor 3.4：$\mathbb R^2$ 实例 $V(y,x)=(0,\lambda x)$，有界方差、均方 Lipschitz 常数恰为 $L_\Delta$，属于 BRIEF 的问题类。固定 batch $b$、常数步长 $s$、$\gamma_k=c/(k+\alpha)$（$c\in(1/2,1+\alpha]$）时，$\liminf_k\mathbb E\lVert V(z^k)\rVert^2\ge 9\eta^2c^2s^2L_\Delta^2\sigma^2/(2560\,b^2)$，$\eta=1/(4(c+\alpha)+1)$ | 已证，核对正确 |
| Prop 4.1：$\mathbb R^3$ 的接力实例，对任何 $s>0$，$\mathbb E\lVert\varepsilon_k\rVert^2\ge Ck$；$s\lambda\le1/8$ 时残差线性增长 | 已证，核对正确 |
| Prop 5.1–5.2：同一族实例取 $L_\Delta=0$，$(k+\alpha)\mathbb E\lVert V(z^k)\rVert^2\to c^2\sigma_x^2/((2c-1)b)$；$c=1$ 时恰为 $\sigma^2/n_k$，再加确定性 $o(1/k^2)$ | 已证，仅对该实例 |
| Prop 5.4：固定 batch 下，即使 $L_\Delta=0$，退化方向上 $\mathbb E\lvert y^k\rvert^2\ge Ck$，迭代点不收敛 | 已证，核对正确 |
| §6：步长族 $s_k\asymp k^{-\theta/2}$ 与自洽条件 $L_\Delta^2s_k^2\lesssim\gamma_k$；VRAF 正好在临界线上（$L_\Delta^2\alpha_k^2\le\frac{49}{36}\gamma_{k+1}$） | 启发式 |

机制（修正 10/28 的尺度论证）：
- 在强单调方向，$V(\bar z)$ 会抵消估计误差中缓变的部分，"$\mathbb E\lVert\varepsilon_k\rVert^2\ge\rho\,\mathbb E\lVert\varepsilon_{k-1}\rVert^2$，$\rho\ge1$"推不出来。
- 误差累积只发生在退化方向（$V$ 在该方向为零）：常数步长把 $y$ 方向的估计误差变成同量级的位移，同一样本的差分把它重新注入 $x$ 方向，STORM 长度约为 $k$ 的记忆再把这些注入累加成常数。
- 10/28 笔记中"误差被 $4\sigma^2$ 封顶"的说法不对：接力实例里误差线性增长。

与 Lee–Kim 的关系：
- 不与 Thm 5.1 矛盾。那是对整个类一致的不可能性，难例的 $L=L_\Delta=3$；Prop 5.2 是单个实例上的结论，不一致。
- Prop 5.4 是 Lee–Kim Prop F.1（VRAF 迭代点不依概率收敛）在 Fast OGDA 上的对应结果，而且更强：常数步长下方差线性增长。

缺口：一般初值的记账未写；$c\in(0,1/2]$ 未覆盖；$s\lambda\in(1/8,1/2)$ 需要更细的 Lyapunov 函数；线性噪声（Kim–Alacaoglu 方差增长类）版本的上界未写；非线性 $V$ 加纯加性噪声需要 inexact Fast OGDA 引理。

需要改的小处：状态表 H1 措辞过强（$\varepsilon_{k-2}$ 的可预测部分在退化方向也不被抵消）；一处启发式不等式写法不成立但不承重；状态表中"Prop 5.3"应为 5.4；符号 $q$ 在 §2–§4 表示 $\min\{c,\alpha-1\}$，与 batch 指数冲突；"恰为 $\sigma_x^2/n_k$"按样本计数，按 Lee–Kim 的查询计数是 $2\sigma_x^2/N$。

## A. 主定理（`A-main-theorem.md`，Opus 核对 `A-check.md`，Codex 审查 `A-codex-review.md`）

**结论：$q>1$ 已证明，Opus 核对认为只需小修；Codex 审查结果见下一节。**

主定理（Theorem 6.1）：显式 Fast OGDA 中 $V(\bar z^k)$ 换为 mini-batch STORM 估计，$\gamma_k=c/(k+\alpha)$，$c>1$，$b_k\asymp k^q$，$q>1$，$\alpha>2$，$0<s<1/(2L)$。取 $\nu\in(0,\min\{q-1,2(c-1)\})$，则：

| 结论 | 状态 |
|---|---|
| (a) $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$，$V(\bar z^k)$、$z^{k+1}-z^k$ 同阶；$\mathbb E\lVert\varepsilon_k\rVert^2=O(k^{-2-\nu})$ | 已证；常数依赖 FoCM Lemma 14 的非显式门限 |
| (b) a.s.：$\sum k\lVert V(\bar z^k)\rVert^2$、$\sum k\lVert V(z^k)\rVert^2$、$\sum k^2\lVert v_k-v_{k-1}\rVert^2$、$\sum\lVert\varepsilon_k\rVert$ 等有限 | 已证，核对正确 |
| (c) a.s.：$k\lVert V(z^k)\rVert\to0$，$k\lVert z^{k+1}-z^k\rVert\to0$ | 已证（FoCM 的两个 $\lambda$ 能量相减技巧），核对正确 |
| (d) 迭代点 a.s. 弱收敛到取值于 $Z$ 的随机变量，可分 Hilbert 空间 | 已证（自含的 a.s. Opial 论证），核对正确 |
| Cor 7.1：若 $2c>1+q$，$\mathbb E\lVert\varepsilon_k\rVert^2=O(1/(kb_k))$ | 已证，常数差一个 $b_0^2$ 因子，需改 |

证明的关键：
- 估计误差在 Fast OGDA 的能量里只从两处进入：权重 $O(1)$ 的锚项，以及权重约 $k^2$、作用在差分 $\varepsilon_k-\varepsilon_{k-1}$ 上的项。$k^2$ 只乘在差分上，这就是 Fast OGDA 参数化的作用。
- 在 Lyapunov 函数里加入 $t_k^{2+\nu}\lVert\varepsilon_k\rVert^2$，权重随 $k$ 增长；$c>1+\nu/2$ 时 $(1-\gamma_k)^2$ 的收缩压过权重增长，多出的耗散项吸收所有可预测的交叉项。这一步正是 VAPEG 做不到的地方：它要求收缩参数有常数下界。
- 再注入项 $L_\Delta^2\lVert\bar z^k-\bar z^{k-1}\rVert^2/b_k$ 变成乘性项 $C L_\Delta^2 t_k^\nu/b_k\cdot W_k$。
- Robbins–Siegmund 中的 $a_k,r_k$ 是确定性的，可和当且仅当 $\sum t_k^\nu/b_k<\infty$，即 $q>1+\nu$。

与另两份的一致性（核对确认）：
- 与 B 一致：B 说明 $q>1$ 对 (b)(c) 的 $o$ 型结论是紧的；对 (a) 的 $O(1/k^2)$，$q=1$ 时 B 只给出 $k^{-2}$ 下界，不构成矛盾，论文中要分开表述。
- 与 C 一致：$q\le1$ 时证明在 (5.7) 处断开，$\sum1/b_k=\infty$ 使 $r_k$ 与再注入项都不可和，这正是 C 的机制。

需要改的小处：
- "没有二次 $\varepsilon$ 项"的说法要改：条件期望后出现两个二次项，Prop 5.3 已正确处理。
- Lemma 5.4 在 $k=1$ 处漏了一项 $\lVert\bar z^0-z^\star\rVert^2$（权重 $L_\Delta^2/b_0$）。
- Remark 8.2 "Route II 对 STORM 给出 $q>2$"只是启发式，不能写成结论；普通 mini-batch（$\gamma_k\equiv1$）的 $q>3$ 本证明没有复现。
- Remark 8.6：常数按 $\exp(CL_\Delta^2/(b_0(q-1-\nu)))$ 增长，说"接近 $\epsilon^{-2}$"需要 $b_0\gtrsim L_\Delta^2/(q-1)$，并且要按 oracle 调用数而不是样本数说。
- 未独立核对：Lemma 3.4（FoCM Lemma 14）的判别式证明。
- $c\le1$ 被排除只是本证明的限制。

## A 的 Codex 审查（gpt-6-astra，xhigh）

**结论：established modulo minor fixes，与 Opus 核对一致。** 两份独立审查都没有发现实质错误，指出的问题也基本重合。

Codex 额外指出的小处：
- Lemma 3.3 的证明要除以 $L$，假设里要写明 $L>0$。
- Lemma 5.4 的问题定位更具体：$k=1$ 时用到的 $z^k-\bar z^{k-1}=-s\theta_{k-1}(v_{k-1}-v_{k-2})$ 不成立（$v_{-1}$ 无定义），要单独处理 $k=1$，并在 $N_1$ 与 (5.8) 中加入 $\lVert\bar z^0-z^\star\rVert^2$ 项。只改常数，不影响门槛。
- Prop 5.3 证明第 224–235 行过于压缩，三个辅助项的不等式应分别写出。
- (6.3) 与 Thm 6.1(b) 的求和下限应写成 $k\ge k_\ast$。
- $z^\infty$ 在零测集上的定义与可测性（Pettis 定理）要补一句。
- 能量参数 $\gamma$ 与 STORM 权重 $\gamma_k$ 记号冲突，建议改名。

## 总体结论

1. **主定理成立（两份独立审查，均为小修）。** Fast OGDA 加 mini-batch STORM，权重 $c/(k+\alpha)$、$c>1$，batch 按 $k^q$ 增长，$q>1$ 时得到 $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$、$k\lVert V(z^k)\rVert\to0$ a.s.、迭代点 a.s. 弱收敛。现有文献（VAPEG、VFOSA、随机 Ravine）都需要 $q>3$。
2. **门槛是紧的。** 对任何算法，$q\le1$ 时 $k\lVert V(z^k)\rVert\to0$ 的概率为 0（B，Theorem 4.2）。所以对 $o(1/k)$ 型结论，$q>1$ 是充要条件。对 $O(1/k^2)$ 的期望界，$q=1$ 处没有排除，论文中要分开说。
3. **固定 batch 不相容。** $q=0$、$L_\Delta>0$ 时存在有界方差实例使残差不趋零（C）；即使 $L_\Delta=0$，迭代点也不收敛。机制是退化方向上的再注入，这也解释了 VRAF 为什么要衰减步长。

## 未解决、留给白天

- 普通 mini-batch（$\gamma_k\equiv1$）的 $q>3$ 没有在同一证明框架里复现；"Nesterov 型参数化给 $q>2$"仍是启发式。论文里的三级对比（3 / 2 / 1）目前只有 1 和下界是证明过的，3 引用 VAPEG Cor 3.4。
- B 中确定性项 $L^2D^2/k^2$ 的下界只对确定性算法成立，初始距离控制未证。
- C 的几处缺口：一般初值、$c\in(0,1/2]$、$s\lambda\in(1/8,1/2)$。
- 复合情形 $0\in F(z)+A(z)$ 未做。
- 所有引用的书目信息（van Trees、Gill–Levit、Yoon–Ryu、Foster Thm 11）待核对。

## 本次用量

推导 3 个（Fable 1、Opus 2），核对 3 个（Opus，high），Codex 审查 1 次（另有 1 次单词测试确认模型名可用）。没有重试，没有返工。

## 第二轮（2026-10-29 白天）

### 更正：紧性的范围
上文"B 说明 $q>1$ 对 (b)(c) 的 $o$ 型结论是紧的"说过头了。B 只排除 a.s. 的 $k\lVert V(z^k)\rVert\to0$（Thm 4.2、Prop 4.5）和一致的均方 $o(1/k^2)$（Cor 3.4）。它不排除 $q\le1$ 时 $\sum k\lVert V(z^k)\rVert^2<\infty$ a.s.，因为求和有限推不出 $k\lVert V\rVert\to0$。论文中只对 Theorem 3.1(c) 声称紧性。同时 $c=1$ 也被排除，条件应写成 $c\le1$ 不覆盖。

### D. 论文初稿（`paper/stochastic-fast-ogda/`，Opus high）
- `main.tex` 编译通过，39 页，无未定义引用、无 overfull。参考文献改用 natbib + BibTeX（biber 在本机报错）。
- A、B、C 与全部小修已并入；`writing-sources.md` 列出各节参照的原文位置、无出处的表达、记号改名与 TODO。
- 记号改名：能量参数 $\gamma\to\varrho$；FoCM Lemma 14 的 $\delta\to\tau$；调度常数 $b_0\to\bar b$；C 中的 $q\to c_\alpha$。
- PDF 中可见的 TODO：Yoon–Ryu 下界的定理号与算法类待核对；致谢。其余书目细节见 `writing-sources.md`。

### E. 复合情形（`E-composite.md`，Opus max；Codex 审查 `E-codex-review.md`，10-29 白天补跑）
- 模板改为 Fast RFB（Boţ–Nguyen–Zong JSC 2025，arXiv 2412.11505v2）。Fast FB（Numer. Math. 2026）要求单值算子 cocoercive，不适用。
- Theorem 6.1：$0\in F(z)+A(z)$，$c>1$，$q>1$，校正参数 $\rho\in(\alpha/2,\alpha-1)$：$\mathbb E\lVert F(z_k)+\zeta_k\rVert^2=O(1/k^2)$；$k\lVert F(z_k)+\zeta_k\rVert\to0$ a.s.；迭代点 a.s. 弱收敛。
- 新增处理：resolvent 依赖噪声，用非扩张性比较 $z_{k+1}$ 与只依赖可预测部分的辅助点，$\lVert z_{k+1}-\hat z_{k+1}\rVert\le s\lVert m_k\rVert$；锚点处的 Lipschitz 修正给出 $k^{-3/2}$ 的可和因子；条件期望下的耗散需另证路径可和（§9.2）。
- 未做：固定 batch 反例搬到该算法；对该算法逐实例的必要性（B Prop 4.5 的类比）；Fast RFB Lemma 2.5–2.6 门限常数；期刊版编号。

### E 的 Codex 审查（gpt-6-astra，xhigh，10-29 白天补跑）
**结论：established modulo minor fixes。** 首次调用因 stdin 未关闭而卡住，补跑时接 `/dev/null`。
- 确认：Fast FB 需要 cocoercivity，不能作模板；能量恒等式 (4.1)、不精确一步不等式 (4.2)、两处单调性、ghost point 与 Lemma 5.3 的条件期望、Robbins–Siegmund、Lemma 9.2、a.s. 弱收敛均正确。
- 小处 G1–G7：Lemma 4.5 搬运要写出替换与所用恒等式；$w_0,w_1$ 的初值项；Lemma 5.5 移到 5.3 之前；第二次 Robbins–Siegmund 补 $\sum\mathbb E R_k<\infty$；$d_i$ 估计的 $i=1$ 项单列；求和下限写 $k\ge k_*$；$q\le1$ 的必要性只来自 B 的问题类，不是对 Algorithm 3.1 的逐实例结论。
- **10-29 已改 G1–G7**（`E-composite.md` 开头有修订记录）：Lemma 4.5 写出符号对照、$E_k$ 分解的逐系数核对与两组二次型（已手算复核）；§5 新增 "Initial steps"，单列 $k=1$ 的 $w_1-w_0$ 与初值界；可积性移到 Lemma 3.5；(c) Step 1 补 $\sum\mathbb ER_k\le(2c^2\sigma^2+2L_\Delta^2C_\Delta\overline W)S_\nu/b_0$；(d) Step 1 单列 $i<\max\{2,k_*\}$；(b) 全部写 $k\ge k_*$；Remark 8.2 改为问题类层面的结论，只对 (c) 说紧，(a)(b) 不被 B 排除。
