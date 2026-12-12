# 论文写作固定表达

文献整理的分组、核对流程与固定用词见 `notes/literature-route-map.md`。

## 2026-11-03 Fast KM 的 residual 形式

| 本稿位置 | 参照原文 | 采用的结构与表达 |
|---|---|---|
| `paper/main.tex`，`sec:introduction` 与 `eq:fast-km` | Boţ–Nguyen 2023 §2；Tran-Dinh arXiv:2406.02413 §1.1–1.2，Eq. (2) | 在 §1 首段设 $V:=\mathrm{Id}-T$，说明 `(FP)` 等价于 $Vx^\star=0$ 且 $V$ 为 $\tfrac12$-cocoercive，残差记为 $\lVert Vx\rVert=\lVert x-Tx\rVert$；在 §2 将 `Fast KM` 算子形式与残差形式写为同一连等式，后接 `\theta_k,\gamma_k,\eta_k` 定义。 |

此处引用针对更新形式；公式系数由本文 Fast KM 更新代入 $V=\mathrm{Id}-T$ 得到，不采用 VR-FKM Eq. (19) 的参数。

## 2026-10-29 四个算法与分设定对比的重构

适用稿件：`paper/main.tex` §1.1 Four iterations 及其后的假设与对比章节。下列表达均已在本地全文（`research/Meeting-Materias/roadmap_20261014/sources/` 与 `research/memory/readings/sources/`）核对。

### 迭代格式与参数

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 参数与初值先于更新式：`Let α>2, x_0,x_1∈H and 0<s≤1/θ. for k=1,2,… Compute` | Boţ–Nguyen Algorithm 2.1，式 (2.7) | Algorithm 环境；非扩张情形 $\theta=1$，$0\lt s\le1$ |
| 一般 $s$ 的 Fast KM 作为主格式，$s=1$ 作为特例单列 | Boţ–Nguyen Algorithm 2.1 与 Remark 2.1；Yang 等人 Appendix A 式 (20) | 正文用一般 $s$；$s=1$ 的 "KM iteration enhanced with the extrapolation term" 只出现在 remark |
| "Fast KM can be viewed as iKM with specific parameters" | Yang 等人 Appendix A，Proposition 1 | 用于说明 Fast KM 与 iKM 的关系；随机情形的对应待验证，正文不写成已证 |
| 两个随机算法共用同一 oracle：`T̂_k(z_k) = Tz_k + b_k + ξ_k` | Yang 等人 §2.2 式 (6) | 本稿取 $b_k=0$：$\widehat T_k(x_k)=Tx_k+e_k$ |
| "Special case: deterministic iKM. When the oracle is exact, so that … reduces to" | Yang 等人 §2.1 | KM、Fast KM 作为 SKM、SFKM 在 $e_k\equiv0$ 时的特例，各用一句话说明 |

### 假设的陈述方式

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 问题假设一句：$T$ nonexpansive，$\operatorname{Fix}T\ne\emptyset$ | Yang 等人 §2.1 式 (3)；Boţ–Nguyen §1 | 四个算法共用，放在 §1 首段，不设 assumption 环境 |
| filtration 与 measurability 单独成段，写明哪些量是 $\mathcal F_k$-measurable | Yang 等人 §2.2 "Consider a probability space equipped with a filtration …" | §2 沿用该顺序，再写方差条件 |
| 方差条件分项列出：`Bias.` / `Variance. The noise ξ_k satisfies for some finite constant σ≥0: E[ξ_k|F_k]=0, E[‖ξ_k‖²|F_k]≤σ²` | Yang 等人 §2.2 式 (7)(8) | 列 1（常数方差）采用该写法 |
| 带标签的编号假设：(H0) 步长、(H1) martingale difference 与有限方差、(H2) 可和性、(H3) 噪声消失、(H4) 有界值域或可和 | Bravo–Cominetti §1.1 | 本稿以 (H1) 作 oracle 基本假设；(H3) 型条件对应列 2（衰减方差） |
| 一般结果先行，再特化到 uniformly bounded variances：`(BVAR) There exists a finite constant θ≥0 such that sup_n θ_n ≤ θ` | Bravo–Cominetti §2 → §4 | 各算法按"一般方差界 → 常数方差 → 衰减方差"顺序 |
| 定理开头引用假设标签：`Assume (H1), (H4), (BVAR), and α_n=1/(n+1)^a with 1/2≤a≤1. Then …` | Bravo–Cominetti Theorem 4.4 | 定理开头逐项列假设标签与参数 |
| `Under the filtration and measurability setting of Subsection 2.1, suppose that … Then there is an absolute constant C>0 such that` | Yang 等人 Theorem 1 | 随机定理开头采用该句式 |

### 速率的两项拆分

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 公式下方逐项说明："the first term … characterizes the deterministic contribution, while the centered-noise contribution is encapsulated in the second term" | Yang 等人 Theorem 1 之后第一段 | 每个速率式后一句话标出 deterministic term 与 stochastic term |
| 用 `\underbrace{…}_{deterministic}` 与 `\underbrace{…}_{noise}` 标注 | 本稿 Corollary 3.2（已有） | 四个算法统一写成两项之和 |
| 参数权衡一句话："increasing $a$ improves the deterministic factor but worsens the noise and bias factor" | Yang 等人 Theorem 1 之后 | 用于说明 $s_k$ 或 $\lambda_k$ 的取舍 |
| 确定性特化单列一段：`Optimal deterministic specialization. In the special case where the oracle is exact …` | Yang 等人 §1.1 | 每个 SKM/SFKM 结果后接一句 $e_k\equiv0$ 时回到 KM/Fast KM 的速率 |
| 先写 deterministic 基准，再写 `improves the O(K^{-1/2}) rate of classical KM` | Yang 等人摘要 | 列 0（无噪声）的 KM $\to$ Fast KM 对比 |

### 记号选择

三篇参考文献的记号不一致：

| 对象 | Boţ–Nguyen | Bravo–Cominetti | Yang 等人 | 本稿 |
|---|---|---|---|---|
| 步长或松弛参数 | $s$（Fast KM）；$s_k$（KM） | $\alpha_n$ | $\lambda_k$ | KM 类 $\lambda_k$；Fast KM 类 $s$ |
| 噪声 | — | $U_n$，$\theta_n^2=\mathbb E\lVert U_n\rVert^2$ | $\xi_k$，$\sigma$ | $e_k$，$\sigma_k^2=\mathbb E[\lVert e_k\rVert^2\mid\mathcal F_k]$ |
| 算子 | $T$ | $T$ | $T$ | $T$ |
| 度量 | $\lVert x_k-Tx_k\rVert$ | $\mathbb E\lVert x_n-Tx_n\rVert$ | $(\mathbb E\lVert x_K-Tx_K\rVert^2)^{1/2}$ | 期望一阶矩与均方根并列时必须写明 |

KM 的出处引 Mann (1953) 与 Krasnosel'skiĭ (1955)；Boţ–Nguyen 引作 Fast KM 的出处。SKM 的出处引 Combettes–Pesquet (2015) 与 Bravo–Cominetti (2024)。

BC 的度量是 $\mathbb E\lVert x_n-Tx_n\rVert$（一阶矩），Yang 等人是 $(\mathbb E\lVert x_K-Tx_K\rVert^2)^{1/2}$（均方根）。比较两者的速率时先统一度量；Jensen 给出 $\mathbb E\lVert\cdot\rVert\le(\mathbb E\lVert\cdot\rVert^2)^{1/2}$，反方向不成立。

## 2026-10-15 随机 Fast KM 初稿

适用稿件：`paper/main.tex`。本表记录核对过的术语和短表达，不授权扩大相应定理的适用条件。

| 表达 | 原文位置 | 本稿约定 |
|---|---|---|
| nonexpansive operator | Yang 等人 2026 §2.1 式 (3)；Boţ–Nguyen 2023 §1 | 作用在 Hilbert space 上的固定算子 |
| fixed-point residual | Yang 等人 Theorem 1；Boţ–Nguyen Theorem 3.5 | 范数 $\lVert x-Tx\rVert$，与平方区分 |
| stochastic oracle model | Yang 等人 §2.2 | 只采用其条件无偏特例 |
| conditionally centered stochastic noise | Yang 等人 §2.2，式 (6)–(8) | 查询前 filtration 下均值为零 |
| immediately before the oracle call | Yang 等人 §2.2 | $\mathcal F_k$ 为第 $k$ 次查询前的信息 |
| strongly measurable | Yang 等人 §2.2 | Hilbert 值随机变量 |
| last-iterate | Yang 等人 §1.1、Theorem 1 | 确定索引输出，不是随机选点或历史最小值 |
| root-mean-square | Yang 等人 §1.1 与 Theorem 1 的公式 | $(\mathbb E r_K^2)^{1/2}$ |
| weak convergence of the iterates | Boţ–Nguyen Theorem 3.4 | 无限维的点列结论 |
| almost sure convergence | Bravo–Cominetti 摘要；AFP Theorem 2 | 写成副词时采用 almost surely |
| extrapolation term | Boţ–Nguyen Remark 2.1 | 特定更新中的算子值差分项 |
| operator evaluations at the previous iterates | Boţ–Nguyen Remark 2.1 | 不将其扩写为已证明的随机噪声门槛 |

来源路径：

- `research/memory/readings/sources/ikm.txt`
- `research/memory/readings/sources/fast_km.txt`
- `research/roadmap_20261014/sources/bravo_cominetti.txt`
- `research/memory/readings/sources/delayed.txt`

统一写法：`fixed-point`、`cocoercivity`、`almost-sure` 作定语，`almost surely` 作副词。

本稿自己的描述而非原文固定术语：`retains the preceding evaluation`、`stored response`。它们仅指保存上一轮返回的向量，不用于命名新算法或宣称新颖性。

## Fast KM 章节修订

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 先给 KM 更新、松弛参数和残差速率，再引入 Fast KM | Boţ–Nguyen §1，式 (1.3) 及后续速率讨论 | KM 使用固定 $\lambda\in(0,1)$ 陈述保证 |
| Nesterov's momentum updates | Boţ–Nguyen 摘要、§1 | 用于介绍 Fast KM 的加速机制 |
| 参数和初值在更新式之前给出 | Boţ–Nguyen Algorithm 2.1，式 (2.7) | 非扩张算子情形固定 $\alpha>2$、$0<s\le1$ |
| KM iteration with an additional extrapolation term | Boţ–Nguyen Remark 2.1，式 (2.8) | 解释 $s=1$ 时的算子值差分项（2026-10-29 起正文用一般 $s$，此行仅用于 remark） |
| 精确查询到随机查询的转接 | Yang 等人 §1、§2.1–2.2；Bravo–Cominetti (SKM) | 保持 $T$ 形式，将精确评估替换为条件无偏返回值 |

本次统一使用 fixed-point 的 $T$ 形式。随机误差差分和总误差的系数由本稿递推直接展开；保留总误差中的单独 $e_k$ 项，不将总扰动简化成纯噪声差。正文只陈述这些恒等式，不由符号相反直接宣称噪声门槛已经改善。

## 2026-10-22 Introduction 改写

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 用 quote 环境单独陈述研究问题 | Yang 等人 §1 第 3 段后 | 问题按本文递推重写，只借格式 |
| Related work 用加粗段首分组 | Yang 等人 §1.2 | 四组：stochastic KM、fast deterministic、stochastic accelerated、lower bounds |
| "replacing the exact operator evaluations … with stochastic oracle responses" | Yang 等人 §1 第 3 段 | 改写为统一递推 $(1-\lambda_k)x_k+\lambda_k(Tx_k+e_k)$ |
| "exact evaluations or summable perturbations" | Yang 等人 §1.2 | 用于概括确定性 Fast KM 分析的范围 |
| 速率综述按 KM → Fast KM 顺序 | Boţ–Nguyen §1 | $o(1/\sqrt{k})$ 到 $o(1/k)$ |

对照表与出处：`notes/intro-draft-20261022.md`。

## 2026-10-22 Applications 章节

| 采用的叙述或格式 | 原文位置 | 本稿处理 |
|---|---|---|
| 应用章节放在主体分析之后，逐个给出 $T$、averaged 常数与 $\operatorname{Fix}T$ | Boţ–Nguyen §4；BC §4.3；Cortild 等 §3.2 | §4 按 SGD、FB、BF 三小节 |
| "The operator $T_{DY}$ is $\frac{2\beta}{4\beta-\gamma}$-averaged" | Boţ–Nguyen §4，Corollary 4.1 前 | $B=0$ 得 $T_{FB}$ 的常数 |
| Stochastic Backward-Forward splitting (SBF) | Cortild 等 §3.2，式 (SBF) | 沿用名称 |

## 2026-10-22 Reuse noise reduction

| 采用的结构或表达 | 来源 | 本稿处理 |
|---|---|---|
| 直接 perturbation 分析的限制 → auxiliary sequence → subtracting the recursion → effective errors | Bravo–Cominetti §2.1 | §4.3 按此顺序组织；递推和 Lemma 按 Fast KM 单独推导 |
| 隐式 variance reduction 的讨论 | Bravo–Cominetti Remark 2.3 | 区分 stored error 与 new error 的权重 |

Q2 的 mean-square 反例、Q3 的 almost-sure 目标及两种收敛意义的区分为本文说明；不作为参考文献已证明的 Fast KM 结果。


## 2026-12-01 Boţ 三部曲与 Attouch 离散随机写作体系

来源全文核对：Fast OGDA（`memory/readings/sources/fast_ogda.txt`，简称 BCN25）、Fast RFB（`memory/readings/sources/fastfb/rfb/fastrfb.txt`，简称 BNZ25）、Fast KM（`memory/readings/sources/fast_km.txt`，简称 BN23）、Stochastic Ravine（`memory/readings/sources/ravine.txt`，简称 AFK26）、Inertial FB with Perturbations（Zotero `DXDXW8HK`，简称 ACCR18，已核 §1–§3.2）。聚焦离散算法框架与英文行文逻辑。

### 一、段与段之间的关系（宏观推进）

1. **Introduction 的七段标准逻辑链（融合 BCN25 §1、BNZ25 §1 与 AFK26 §1）**
   - **P1 问题建模与动机**：先定义抽象问题与解集，再引出 minimax / 约束优化特例及简要应用背景（BCN25 §1 l.87–131；BNZ25 §1.1）。
   - **P2 经典基线及其局限**：写出最简经典格式（forward / Banach–Picard / KM / EG / OGDA），用一句指明在目标算子类下的收敛瓶颈或已知下界（BCN25 §1.1 l.170–236；BN23 §1 l.48–107）。
   - **P3 按算法谱系分组综述**：每段或每小节专讲一类方法，逐一给出显式更新式、精确速率（区分 best-iterate / ergodic / last-iterate）与是否具备迭代点收敛（BNZ25 §1.2–1.3；AFK26 §1.1.3 按 `Rates in expectation` 与 `Almost sure convergence` 粗体段首分组）。
   - **P4 加速路线与缺口锁定**：综述同类加速方法后，用一句温和收束点出尚未解决的组合目标（BNZ25 §1.4 l.377–381）。
   - **P5 Our contributions**：总起一句 + 3–4 条 bullet，明确写出算法特征、速率量级、收敛类型与应用（BNZ25 §1.4；AFK26 §1.2）。
   - **P6 旗舰样板结果（`Model Result`，Attouch 技法）**：在进入一般抽象参数前，取最典型的一组参数（如 $\gamma_k = c/(k+\alpha)$、$b_k \asymp k^q$ ）单列一条 5–8 行的样板定理，直出核心门槛与速率（AFK26 §1.4；ACCR18 §2.4 Thm 2.1）。
   - **P7 与前人关系及全文结构**：必要时单列 `Relation to Prior Work` 交代核心技术差异与前人证明漏洞修补（AFK26 §1.3），末段 3–4 句交代各节安排（AFK26 §1.5）。

2. **Algorithm 与 Convergence Analysis 的段间流水线（BNZ25 §2、BCN25 §4、BN23 §3、AFK26 §3）**
   - **算法段**：全局常驻假设花括号块 `(H)`（ACCR18 l.181；AFK26 l.88）→ 算法框（参数与初值前置）→ **等价分析形式**（BNZ25 Prop 2.1；ACCR18 §3.1.1；AFK26 §2）→ **退化特例与同类算法对照 Remarks**（BN23 Rem 2.1–2.2；BNZ25 Rem 2.2–2.3）。
   - **能量段**：定义离散 `Lyapunov energy`（及显式情形的正则化能量）→ 4–6 行**能量职责解释段** → 单步差分引理与负定判别引理（正文只放陈述，证明全放附录）。
   - **主结果段**：打包命题（可和性 + 有界性 + 期望 / $O(1/k)$ 率 + 能量收敛；BCN25 Thm 15、BNZ25 Prop 2.7、BN23 Prop 3.3）或分层主定理（AFK26 Thm 3.1，按 `(i)(ii)(iii)` 逐层加码条件 `(K1)/(K1+)/(K2)/(K2+)`）。
   - **阐释与深化段**：先插带括号标题的参数权衡 Remarks（AFK26 Rem 3.1–3.3），再分独立定理证明 `weak convergence`（双 $\lambda$ 能量相减 + Opial Lemma）与 $o(1/k)$ 速率（非负余项 $h_k$ 剥离），末尾专设下界兼容 Remarks（BN23 Rem 3.6–3.7）。
   - **应用与特化段**：抽象结论落到具体结构问题（BN23 §4、BNZ25 §3）或具体参数族推论（AFK26 §4），最后接数值实验与附录（App. A 工具引理，App. B 技术引理证明）。

### 二、段内关系（五类典型段落的内部构造）

1. **文献综述段（三步：归属与公式 → 精确结论 → 边界/转折）**
   - 句 1（背景动机 + 作者 + 更新式）：`In order to reduce the computational cost of ..., Popov introduced in [47] ..., which reads for k ≥ 1 [display]`（BNZ25 l.163–175；BCN25 l.208–215）。
   - 句 2（收敛与速率）：`Assuming that ..., in [52], convergence for the iterates ... and that the tangent residual achieves best-iterate and last-iterate convergence rates of ... are shown.`（BNZ25 l.179–181）。
   - 句 3（局限或下界转折）：`However, ...` / `We notice also that, according to ..., the lower bound ...`（BCN25 l.232–236；BNZ25 l.158–162）。

2. **能量直觉段（三步：类比锚点 → 结构差异 → 各项职责预告）**
   - 句 1（与已有体系建立类比）：`The discrete energy function is defined in analogy with ...`（BN23 l.345–347）。
   - 句 2（点明当前设定的替换或反常）：`While in convex minimization ..., in the present setting, this role is taken by ...`（BN23 l.347–351）；`In strong contrast to the implicit case, the discrete energy sequence ... might not dissipate ... This is the reason why we consider instead ...`（BCN25 l.1692–1694）。
   - 句 3（预告各项在后续证明中的角色）：`The coefficient k^2 in front of this term suggests the rate at which we expect ..., while the first two summands will play an important role in proving ...`（BN23 l.351–355）。

3. **指出前人瑕疵段（三步：先肯结论 → 外科定位断点 → 给出修补）**
   - 范例（AFK26 §1.3 l.479–489）：`However, we would like to point out that while the claim on ... in these two papers is true, a close inspection of their proofs shows that the arguments are unfortunately flawed. More precisely, ... However, the set of events of probability 1 ... depends on x. Thus, one cannot invoke Opial's Lemma directly, as they did, as the order of first order logical quantifiers present is inconsistent with their argument. To circumvent this difficulty, one has to use ...`

4. **下界兼容解释段（三步：立题说明不矛盾 → 写全对方量词与有限步下界 → 对比本文渐近量词）**
   - 范例（BN23 Remark 3.6 l.674–700）：`In [35], Park and Ryu established ... In the following, we will explain that this statement is not in contradiction with ... According to [35, Theorem 4.6], for given K ≥ 2 ... there exists ... such that [display]. ... In contrast, according to Theorem 3.5, for the same operator ..., it holds ..., which means that there exists k_0 > K such that [display] for every k ≥ k_0.`

5. **随机证明段（四步连环 + `where` 交代依据 + 双链汇合）**
   - **开篇立靶**（AFK26 l.1201）：`The crux of the proof consists in applying Opial's Lemma on a set of events of probability one.`
   - **单步消项 → 调引理 → 实例化随机上界 → 读出速率**（AFK26 l.1058–1066）：
     1. 依据句紧接公式：`where we used that assumption (K1) implies ...` / `In the equality, we used ... In the second inequality we used ...`（l.1058, 1118, 1152）；
     2. 消负项：`Using again (K1), the second term in the rhs of (18) is non-positive and can then be dropped.`（l.1059–1060）；
     3. 调 Robbins–Siegmund：`Now, thanks to the second part of (K2), we are in position to apply Lemma A.1 to (18) to see that V_k converges (P-a.s.), and consequently it is bounded (P-a.s.).`（l.1060–1062）；
     4. 实例化与读出：`Thus, there exists a [0, +∞)-valued random variable \xi such that ... Therefore, for all k ≥ 1, ...`（l.1062–1065）。
   - **从可和性 + 收敛推出 $o(\cdot)$ 的三句闭环**（AFK26 l.1168–1200；同构于 BN23 Thm 3.5、BNZ25 Thm 2.9）：
     1. 先立极限存在：`Moreover, Lemma A.1 also implies that ... converges (P-a.s.).`
     2. 再立下极限为零：`On the other hand, we have ... and thus (20) and (24) imply that [summability]. In turn ... which entails that liminf ... = 0 (P-a.s.).`
     3. 汇合收口：`This together with (P-a.s.) convergence of ... shown just above gives that ... Returning to the definition of W_k proves the assertions.`

### 三、句与句之间的逻辑衔接模板

| 逻辑功能 | 高频固定句式 | 原文出处 |
|---|---|---|
| 预告下文内容 | `In the following, we ...` / `To this end, we consider ...` | BCN25（8处）、BN23（6处）、BNZ25（4处） |
| 引出分析枢纽 | `In the following we give an equivalent formulation for Algorithm 1, which will play a central role in the convergence analysis.` | BNZ25 l.408–409 |
| 引出参数/权衡 Remark | `Before delving into the proof, a few remarks are in order.` | AFK26 l.813 |
| 外包技术引理证明 | `Its properties are collected in the following lemma, the proof of which is deferred to the Appendix.` / `The proof of Lemma ... can be found in Appendix B.` | BCN25 l.1709、BN23 l.356–401、BNZ25 l.597 |
| 引用已有定理/引理 | `According to Lemma/Proposition/Theorem ..., there exist ... such that ...` | BCN25（16处）、AFK26（10处）、BN23/BNZ25（各7处） |
| 承上推出下一步 | `From here we obtain/deduce that ...` / `This means that for every k ≥ ..., we have ...` | BCN25（8/7处）、BN23（5处）、BNZ25（4处） |
| 代入组合不等式 | `By plugging this inequality into (3.1) it follows that ...` / `Inserting this into (21) yields ...` | BN23 l.467、AFK26 l.1120 |
| 双条件/双式合并 | `which, together with (eq), implies that ...` / `Combining this with ... allows us to invoke again Lemma ... to deduce that ...` | BCN25 l.1986、BNZ25 l.841、AFK26 l.1161 |
| 汇总前提调工具 | `Under these premises, we can apply Lemma ... to ..., and obtain ...` / `Taking into account that ..., we can apply ...` | BCN25 l.1908、BNZ25 l.747、BN23 l.483 |
| 转向下一核心定理 | `Now we are in a position to prove ...` / `Next we will prove the convergence of the sequence of iterates ...` | BCN25 l.1812、BNZ25 l.674, 869、AFK26 l.1305 |
| 聚焦剩余待证目标 | `What remains to be shown is that (2.27) does in fact hold.` | BNZ25 l.1040 |
| 引出算法更新式 | `reads for every k ≥ 1`（Boţ）；`is defined as follows`（BNZ25）；`writes as follows`（ACCR18） | BCN25（5处）、BNZ25 l.488、ACCR18 l.203 |
| 证明结束收束 | `This proves (ii).` / `Returning to the definition of ... proves the assertions.` / `This shows that hypothesis (ii) of Opial's Lemma is also fulfilled, and completes the proof.` | BNZ25 l.850、AFK26 l.1200、BN23 l.618 |
| 温和收束贡献缺口 | `Our approach contributes to filling this gap.` / `To the best of our knowledge, ...` | BNZ25 l.381、AFK26 l.444、BCN25 l.70 |

### 四、习惯用词与 Boţ / Attouch 风格指纹对比

| 词类 | Boţ 三部曲高频词 | Attouch 离散/随机高频词 | 用法示例与选用建议 |
|---|---|---|---|
| 速率动词 | `exhibit`（BCN25: 11, BN23: 9）、`achieve`（BNZ25） | `exhibit`、`provide`、`deliver` | `exhibits a convergence rate of order o(1/k)`；主述算法性质用 `exhibit`，强调达到用 `achieve` |
| 条件满足 | `fulfill`（BCN25: 7, BN23: 7）、`satisfy` | `satisfy`、`hold` | 避免全篇重复 `satisfy`，交错用 `fulfill`（如 `fulfills the growth condition`） |
| 推论保障 | `guarantee`（BCN25: 9, BN23/BNZ25: 7）、`ensure`（BNZ25: 7） | `guarantee`（13）、`entail`（5）、`ensure`（3） | 强调参数选择隐含更松/更紧条件时用 `entail`（`entail less stringent summability conditions`） |
| 递进连接 | `Furthermore`（BNZ25: 6, BCN25: 4）、`In addition` | `Moreover`（AFK26: 14）、`In particular`（8） | 段落补强用 `Furthermore` / `Moreover`，收敛到特例用 `In particular` |
| 因果/依据 | `According to`（16）、`Therefore`（15）、`From here`（8）、`Consequently`（6）、`Due to` | `According to`（10）、`Therefore`（9）、`In view of`（5）、`Due to`（5）、`Thanks to`（3） | 引前文式号用 `In view of (eq)` / `According to Lemma ...`；正面归功于关键条件用 `Thanks to ...` |
| 转折对照 | `On the other hand`、`whereas`、`In strong contrast to`、`Noticeably` | `However`、`On the other hand`、`By contrast`、`while` | 对比两种情形用 `On the other hand` / `whereas`；强调反直觉差异用 `Noticeably` / `In strong contrast` |
| 引导动作 | `Summing up`、`To be more specific`、`As a by-product` | `Let us indicate / recall / state / write successively`、`To circumvent this difficulty` | 梳理多步后收束用 `Summing up`；阐释规避技术障碍用 `To circumvent this difficulty` |

### 五、与本项目 MOSSP 证明规范的融合边界

- **宏观与中观（节骨架、Model Result、能量直觉段、分层条件、下界与相图 Remarks、段间/段内过渡）**：按本节 Boţ × Attouch 模板执行。
- **微观证明句式**：沿用研究 `STATUS.md` 约定的 MOSSP 短链写法（`By/From/Using …, we obtain [display]`、量词写在引理陈述中、以 `which completes the proof` 收尾），与 AFK26 的 `where we used …` 不等式依据句天然兼容。
- **随机版专属补位**：确定性三部曲不含概率结构，本稿在能量与单步引理间须固定保留 `filtration` 与条件期望可测性声明，并在收敛率后附 `deterministic contribution` 与 `stochastic contribution` 逐项解读。
## 2026-12-03 Applications 的推论与 gap

- 小节从优化问题与 saddle-point conditions 进入乘积空间的 monotone inclusion，再由 resolvent 的分量公式写出具体算法。见 Fast RFB §3.1、§3.3，Algorithm 2 与 Algorithm 4。
- 推论依次给出 residual、固定 saddle point 的 gap、迭代点的 weak convergence。证明先将一般定理的 residual 逐分量识别，再用 convexity、concavity 和 subgradient inequalities 将 gap 控制在 residual inner product 下。见 Fast RFB Theorem 3.1 证明末段。
- 期望 gap 单独用 Cauchy–Schwarz：主定理 (a) 控制 residual 的二阶矩，`eq:state-basic` 与 `eq:Wbar` 控制迭代点到固定 saddle point 的二阶矩。复合版本对应 E 笔记 Lemma 5.2 (5.3) 和 Theorem 6.1 (6.1)–(6.2)。


## 2026-12-05 Attouch × Boţ 证明排版与分层规范

来源全文核对：`Bi-F-RFB`（Boţ–Chenchene–Hulett `arXiv:2612.00366`, Nov 2026）、`Fast RFB`（Boţ–Nguyen–Zong 2025）、`Fast FB`（Boţ–Nguyen–Zong 2026）、`AP16`（Attouch–Peypouquet, SIOPT 2016）、`AFK26`（Attouch–Fadili–Kungurtsev, JOTA 2026）。

### 1. 分层与 DAG 原则（零向前引用、零 `Step 1:` 标签）

- **单职责模块分层**：Boţ 组将等价形式、代数恒等式、能量展开、单步下降、强制性与主收敛逐层分离；本稿在 §3.1 末尾单列逐轨道公共命题（从能量收敛 + 可和性推出 $o(1/k)$ 与 Opial 弱收敛），在 §3.2 将 $\Phi_k$ 递归独立成 Proposition（与 §3.3 `prop:sfrfb-lyap` 对称），彻底消除 `thm:sfrfb-bv` 向前引用 `thm:sfrfb-storm` 证明的结构倒挂。
- **不用 `Step 1:` / 粗体小标题**：Boţ 三篇与 Attouch 两篇在证明内部均零 `Step 1:` 标签；多结论定理严格按 `(i)/(ii)/(iii)` 分段，长证明用自然分段 + 单句引导（`Let us now isolate...`、`On the one hand, ... On the other hand, ...`、`What remains to be shown is that...`）。
- **延迟证明不留空 stub**：正文引理前用一句自然文字说明证明移至附录（`Fast FB`/`Fast RFB` 做法），不另写 3 行 `\begin{proof} See Appendix A. \end{proof}` 产生空 QED 框。

### 2. 视觉节奏与公式展开规则（消除「堆在一起」）

- **短句与展示公式交替**：正文中每次仅用 1–3 行短句承接 1–4 行竖直对齐的 `align*` 展示公式；含多步代入、范数/内积界或求和的表达式一律单独展示，不压进 500 字符级纯文本段落。
- **竖直对齐规范**：
  - 左侧较宽时单独占第一行，第二行缩进以 `=` / `\le` 开头；
  - 续行以二元运算符 `+` / `-` 领起，不挂在行尾；
  - 避免用 `\quad` / `\qquad` 在单行横拼 3 个以上独立不等式或级数；
  - 每步竖直推导只完成一个概念动作（代入 → 加减配项 → Cauchy–Schwarz → Lipschitz → Young）。
- **依据置位**：不在等号上方堆 `\overset`；复杂多步链在公式前一句列出依据（Boţ：`According to ..., we have` / `Combining ... yields`），或在公式后用 `where`-从句逐行说明依据（Attouch：`where we used ... in the first inequality, and conditional unbiasedness in the second`）。

### 3. Attouch 随机收束规范（概率测度与 Opial 严密性）

- **先确定性、后条件期望**：先逐轨道推完代数与能量不等式，再独立起段 `Taking the conditional expectation given \F_k ...` 并明示哪些变量为 $\F_k$-measurable。
- **单式双收**：同一条条件 Lyapunov 不等式，取全期望 + Grönwall 得有限时域期望界，调 Robbins–Siegmund（`Lemma B.1`）得几乎必然能量收敛与耗散可和性。
- **Opial 可数稠密测度零集写法（AFK26 Thm 3.1(iii)）**：显式命名概率为 1 的事件集（$\widehat{\Omega}$ 对应残差趋零与有界性，$\Omega_z$ 对应单个 $z\in Z$ 的距离极限，$\widetilde{\Omega}=\bigcap_{u\in Z_0}\Omega_u$ 经可数稠密子集 $Z_0\subseteq Z$ 与三角不等式 $\liminf/\limsup$ 夹逼得对所有 $z\in Z$ 一致成立），最后在 $\omega\in\widehat{\Omega}\cap\widetilde{\Omega}$ 上逐点调用 Opial 引理。
- **实质性证明结尾**：淘汰千篇一律的 `, which completes the proof.`；按内容收束于 `This establishes~\eqref{...}.`、`This proves~(ii).`、`Returning to~\eqref{...} yields the desired bounds.`、`Applying Opial's lemma at every \omega\in\Omega_0 yields the weak convergence of (z_k) to a point in Z.` 或 `This completes the proof.`。

## 2026-12-06 Notation 与渐近记号规范

- **Notation 集中成一段**：置于 §2 开头（`\paragraph{Notation.}`），参照 VAPEG §2.1（`memory/readings/sources/vfog.txt` L377–399）集中交代 Hilbert 空间内积范数、强弱收敛、单调算子基础记号与渐近记号；filtration、条件期望与残差空集约定 $\operatorname{dist}(0,\emptyset):=+\infty$ 保留在各自首次定义处就近交代。
- **渐近等价记号 $\asymp$**：参照 BCH26 `eq:def-asymp-disc`（`memory/literature/2612.00366/src/final-version.tex` L996–1000），用双边同阶不等式定义 $f(k)\asymp g(k)$（与 $\Theta(\cdot)$ 等价）；摘要、综述、表格与 Remark 概括阶数统一用 $\asymp$，定理与推论前提保留显式取整公式 $b_k=\lceil b_0(k+\alpha)^q\rceil$。

## 主定理陈述风格（2026-12-06 定，已核对母本）

- 定理条目不加 `\item \emph{...}` 斜体标题：BCH26 `final-version.tex` 全文无此模式（grep 0 处）。条目直接以数学陈述开头：`For every $k\ge1$,`、`Suppose in addition that ...`、`Almost surely,`、`The following limits hold almost surely:`、`There exists a $Z$-valued random variable ...`。技术引理中有明确数学含义的标题（`Coercivity:`、`Inexact one-step descent:`）保留。
- `bounds in expectation` 替代 `finite-horizon separated expectation bounds`；确定性项与噪声项的区分放在定理后的正文解释。
- sharpness 表述必须限定判据与范围：`within polynomial batch schedules, $q>1$ is sharp for the almost sure $o(1/k)$ residual rate across $\A(b)$`；不得裸写 `$q>1$ is sharp`。
- `prop:lb-sfrfb` 的 $\kappa_\star$ 在陈述内就地定义：`$\kappa_\star:=\liminf_{k\to\infty}n_k/k^2$`。

## 2026-12-07 §3.1 noisy bilinear 反例的引用关系

已核对原始文献：Yu-Guan Hsieh, Franck Iutzeler, Jérôme Malick, Panayotis Mertikopoulos, *Explore Aggressively, Update Conservatively: Stochastic Extragradient Methods with Variable Stepsize Scaling*, NeurIPS 2020。主文 §3，Eq. (2)，Proposition 1；Supplemental Appendix E.1，PDF 第 16–17 页。

- [主文](https://proceedings.neurips.cc/paper_files/paper/2020/file/ba9a56ce0a9bfa26e8ed9e10b2cc8f46-Paper.pdf)
- [证明](https://proceedings.neurips.cc/paper_files/paper/2020/file/ba9a56ce0a9bfa26e8ed9e10b2cc8f46-Supplemental.pdf)

| 本稿位置 | 参照原文 | 可以采用的结构与引用范围 |
|---|---|---|
| prop:sfrfb-floor 前导段 | Hsieh et al. §3 Eq. (2) 与 Proposition 1 | 固定具体算法，先引入二维双线性实例与加性噪声，再陈述噪声导致的性能限制。模型 V(θ,φ)=(φ,−θ) 与本稿 F=LJz 仅有尺度区别；原文单坐标噪声，本稿允许向量噪声，并在 a.s. 部分取各向同性 Gaussian noise。 |
| 与既有结果的关系句 | Proposition 1 与 Appendix E.1 | 原文对 stochastic EG 的任意正步长序列证明均方不收敛；本稿对 Mini-batch Fast RFB 的任意合法固定参数及任意确定性 batch 序列证明逐步残差平方下界。Gaussian 条件小球界及 conditional Borel–Cantelli 导出的 a.s. 必要 batch 增长属于本稿另外的论证。 |

可用于 §3.1 的建议句，尚未写入 main.tex：

> Following the bilinear counterexample construction of Hsieh et al. (2020, Proposition 1), we consider a two-dimensional bilinear saddle-point problem with additive noise. Whereas their result establishes mean-square non-convergence of stochastic extragradient, we derive a per-iteration lower bound on the mean-square residual of Mini-batch Fast RFB for arbitrary admissible fixed parameters and deterministic batch schedules. Under Gaussian noise, we further show that an almost sure o(1/k) residual rate requires b_k/k^2 to tend to infinity.

句子按本稿对象重新撰写，未逐句复制原文。Following 仅指沿用 noisy bilinear 反例的构造方式，不表示已确认本项目最初构思的历史来源，也不表示直接套用对方定理或证明。二维旋转实例和条件二阶矩分离不是 Fast RFB 或 Nesterov momentum 专属技巧。

辅助核查：Li et al., *On the Convergence of Stochastic Extragradient for Bilinear Games using Restarted Iteration Averaging*, AISTATS 2022，Theorem A.2 将同一路线明确称为 SEG 的 lower bound，并标为 Hsieh et al. (2020) 的延伸；其 §C.2 再次指向 Proposition 1。该文不作为本稿 a.s. batch 条件的依据。

## 2026-12-08 §3.2 Gaussian 条件分布下界

本次针对 §3.2 的 almost-sure 下界起草独立版本，未覆盖 `paper/main.tex`。参照原文：

- Foster et al., *The Complexity of Making the Gradient Small in Stochastic Convex Optimization*, COLT 2019：§2 式 (8)–(9)，Theorem 4，Appendix C 式 (78)–(90)。[全文](https://proceedings.mlr.press/v99/foster19b/foster19b.pdf)
- Lee–Kim, *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*, arXiv:2609.35631v1：§2；Appendix C 开篇及 C.1–C.3。[全文](https://arxiv.org/abs/2609.35631)

| 本稿内容 | 采用的组织方式与用语 | 原文位置及引用范围 |
|---|---|---|
| oracle 类与目标 | 先明确可用信息，再写需要排除的保证；adaptive queries、internal randomness、oracle evaluations | Foster §2；Lee–Kim Appendix C 开篇 |
| stochastic quadratic problems | 随机函数 → 期望梯度、解与残差 → 验证问题参数 | Foster Theorem 4 证明式 (78)–(79)；Lee–Kim C.1 的验证顺序 |
| 任意算法的输出 | 固定算法，逐项说明查询返回的信息，再将输出表示为样本和内部随机性的可测函数 | Lee–Kim C.2 的信息归约顺序 |
| conditional distribution 与 residual accuracy | 对困难实例作辅助随机化；给定样本后计算达到残差精度的概率 | Foster Appendix C 式 (83) 后至式 (90) 的条件概率组织方式；Gaussian 计算为本稿推导 |
| almost-sure 结论 | 选择累计采样不足的子列，用 Fatou，再对参数积分回到固定实例 | 本稿针对无限轨道目标的论证，不归于前述文献 |

建议引用句由本文对象重新撰写：

> As in the sample-complexity lower bound of Foster et al. [Theorem 4], we use stochastic quadratic problems. Here the unknown solution is the mean of a one-dimensional Gaussian distribution.

Foster 的原构造使用随机正交向量；Lee–Kim C.1 使用 Foster Theorem 11 的 noisy binary search 构造。因此，此引用只指随机二次问题和条件概率论证的参照，不表示直接延伸其定理或沿用已有 Gaussian 构造。

正文关键衔接句由本文重新撰写：

> Conditionally on the available samples and the internal randomness, the output is fixed. Completing the square in the Gaussian density gives the conditional variance of the unknown solution.

数学及记号约定：

1. 条件分布针对全部可用样本与内部随机性，不将其称为实际 oracle transcript 的条件分布。
2. 辅助参数 $\Theta\sim\mathcal N(0,D^2)$ 在所有实数上取值；先证明联合成功概率为零，再限制到 $\lvert\theta\rvert\le D$。最终困难实例满足初始距离约束。
3. 同样本复用不增加信息是本稿仿射 Gaussian 实例的性质；Lee–Kim 的一般 repeated-query 实例并不具有此性质。
4. 保持现有 $z^k,n_k,F_\theta,\mathcal A(b)$ 记号；条件方差直接用 $\operatorname{Var}$，不复用主稿已占用的 $v_k$。
5. 正文使用连续 proof 段落，不新增统计引理。almost sure / almost surely 与当前 main.tex 一致。
6. 本次证明只替代 almost-sure 主结论的推导；原稿精确均方下界及后续定量命题的依赖证明继续独立处理。


## Boţ 对比表笔记标准（2026-12-08 定稿，适用于 assumptions+table 类笔记的反复修订）

来源：`paper/archive/main_20260926.tex` 的逐条修改记录。模板：Khaled–Richtárik (TMLR 2023)。

### 正文写法
1. 公式不用缩写指代；每个符号经迭代式引入后才可使用。
2. 条件陈述带严格量词：there exists a constant $\sigma\ge0$ such that + tagged 行间公式（(R)/(BV)/(I)/(VS)/(VT)/(MSS)/(BC)）。
3. 每句话有唯一功能（推导、事实、出处、结论之一）；无本质作用的句子、复述句删除。
4. 不用「冒号+解释」；先结论句，细节用 Specifically, 引出。
5. 条件段落结构：来源与动机一句 → 行间公式 → 与其他条件的蕴含关系 → 代价或机制。
6. 速率一律负指数形式（$O(k^{-1/2})$），且只出现在表格，不进正文。
7. 引用在段落标题或方法格用 \citet；正文不写定理号；核对位置只进脚注。
