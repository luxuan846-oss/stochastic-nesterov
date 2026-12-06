# Stochastic Fast RFB 项目状态

所有 agent 的项目入口。研究问题、主线和调研口径见同目录 `定位.md`。本文件于 2026-11-29 由 `paper/README.md` 的状态部分与 Claude 项目记忆合并而成，以本文件为准。

## 1. 当前阶段与范围

- 阶段：推导与写作并行；与 Boţ 合作。
- **主线**：Stochastic Fast RFB，求解 $0\in F+A$（2026-12-03 定，取代 12-02 的「复合情形不进第一版」）。论证顺序为先必要性、后充分性（2026-12-05 定，稿件已按此重排）：§3 Noise entry and necessity，§4 Convergence analysis。Fast OGDA 旧稿在 `main.tex` 中以 `\iffalse` 归档，正文不再作对照，§3.2 的结果只作留档。核心问题、Q1/Q2、机制与论文结构见 `定位.md`「研究故事线（2026-12-05 定）」与「投稿与表述」；结构交接见 `handoff/paper-structure.md`。
- **记号引入位置（2026-12-06 定）**：§2.2 两种 estimator 之后定义 deterministic 初值、natural filtration、batch sampling noise 与 conditional moment bounds；§3 不设统一记号段，§3.1 使用指定引导句后直接进入含 bilinear 实例设定的 Proposition；§4 开头定义 $\zeta_{k+1}$、$\varepsilon_k$、$v_k$，明确 $\varepsilon_0=\delta_0(w_0)$ 并统一误差递推。
- **Fast KM 线**：退出论文正文（2026-12-01 定）；结果留档，见 §3 与 `memory/notes/`。
- 近期节点：2026-11-30 当周与 Boţ 会面，回答 arXiv:2604.22581 与 arXiv:2611.13846 和已有结果的关系（口径见 §4.1）。
- 稿件由老大本人修改；agent 只做文献调研与核对（2026-12-01 定）。论文结构与表述口径见 `定位.md`「投稿与表述」。

## 2. 稿件与材料位置

| 对象 | 路径 | 状态 |
|---|---|---|
| 合并稿（唯一稿件） | `paper/main.tex` | 2026-12-06 按「先必要性、后充分性」重排（`定位.md`「论文结构（2026-12-05 定）」），`main.pdf` **40 页，编译成功、无未定义引用；作者地址有一处 Underfull hbox**；行文母本仍是 BCH26（arXiv:2612.00366）、Zotero 最新版 Lee–Kim（`U9S6DMZC`）与 Fast RFB JSC 版（`YLIN9W8S`）。§1 `sec:introduction`（`subsec:motivating`、`subsec:background` Related work、`subsec:summary` Main contributions，含 `alg:sfrfb` 与 Table 1；12-05 晚已由 Antigravity 重写：related work 四段（deterministic accelerated splitting、error accumulation、oracle lower bounds、increasing-batch and VR）后接 `questionbox` core question 与 Q1/Q2，Nesterov、`attouch2026ravine`、`trandinh2025vapeg` 的速率句已标蓝；待核：`alacaoglu2026anytime`、`foster2019complexity` 等引用的原文定理，Yoon–Loizou 与 Devolder 尚未引用）；§2 `sec:problem-alg-class`（`ass:op`、`ass:bv`、`ass:mss`、`rem:noise-conditions`、问题类与算法类定义）；§3 `sec:necessity` Noise entry and necessity：3.1 `prop:sfrfb-equiv`、`rem:sfrfb-regimes`、`lem:sfrfb-reformulation`、`lem:sfrfb-energy`；3.2 Fixed-batch barrier `lem:app-injection`、`prop:sfrfb-floor`（本算法不收敛）；3.3 Oracle lower bounds `thm:lb-ms`、`thm:lb-as` 与两个推论（任意算法达不到加速速率）；§4 `sec:analysis-sfrfb`：4.1 `prop:sfrfb-pathwise`（两条线共用的 two-λ 与 Opial 论证）；4.2 `lem:sfrfb-sbp`、`prop:sfrfb-bv-lyap`、`thm:sfrfb-bv`（$q>3$）；4.3 `lem:sfrfb-storm`、`prop:sfrfb-lyap`、`rem:sfrfb-no-mss`、`thm:sfrfb-storm`（$q>1$）、`prop:lb-sfrfb`、`rem:sfrfb-readout`、`rem:sharpness`；§5 `sec:applications`（`cor:app-comp`、`thm:app-saddle`、`thm:pd`）；App A Missing proofs（`lem:sfrfb-energy` 证明、`prop:app-init`、下界证明 `lem:reduction`/`lem:vantrees`/`lem:small-ball`）；App B Auxiliary results。旧 Fast KM 与 Fast OGDA 稿保留于 `\iffalse` 块。数值实验与结论节未写 |
| Fast OGDA 推导与审查 | `memory/notes/overnight-20261029/`，从 `SUMMARY.md`「第二轮」读起 | A 主定理、B 下界、C 固定 batch、E 复合情形 |
| Fast OGDA 写作参照与 TODO | `core/writing-sources.md` | — |
| 核心写作范文清单 | `core/文献清单.md` | Boţ 三部曲 + Attouch 离散/随机范文 + 随机单调/下界参照 |
| 交接 | `core/handoff/paper-structure.md`、`core/handoff/applications-drafts-20261203.md` | 论文结构调整的未完成事项（12-01 版，主线改为 Fast RFB 前写成）与 Applications 英文草稿 |
| 结构与排版母本 | BCH26 源码 `memory/literature/2612.00366/src/final-version.tex` | Zotero 条目 `NXJMZJRB`，PDF 附件 `GAV7M7SM`（2026-12-05 上传） |
| 文献种子清单 | `memory/notes/lit-seed-list-20261125.md` | 按路线分组，标注核对级别 |
| 写作固定表达 | `core/writing-phrasebook.md` | — |

编译（若 macOS 跨日清理了 Biber PAR 缓存导致 `Unicode::UCD` 报错，加 `TMPDIR=/tmp/biber-fresh`）：

```bash
mkdir -p /tmp/biber-fresh && cd paper && TMPDIR=/tmp/biber-fresh latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

## 3. 已有结果

### 3.1 Stochastic Fast RFB 主线（2026-12-03 起）

估计量 $g_k=\widehat F_k(w_k)+(1-\gamma_k)(g_{k-1}-\widehat F_k(w_{k-1}))$：$\gamma_k\equiv1$ 为 plain mini-batch，$\gamma_k=c/(k+\alpha)$、$c>1$ 为 STORM。

| 结果 | 内容 | 状态 |
|---|---|---|
| plain mini-batching 的必要 batch 增长 | `prop:sfrfb-floor`：(i) 旋转实例的 mean-square residual 下界为 $s^2L^2\sigma^2/b_k$；加 Gaussian noise 后，(ii) $\liminf b_k<\infty$ 排除 residual a.s. 趋零，(iii) $\liminf b_k/k^2<\infty$ 排除 a.s. $o(1/k)$；相应必要条件为 $b_k=\Omega(k^2)$ 与 $b_k/k^2\to\infty$ | 2026-12-06 按用户给定证明写入 §3.1；conditional Borel–Cantelli 引 Williams Theorem 12.15 |
| plain，batch 增长 | 对任意 $(b_k)$ 有加性分离期望界，部分和权重 $(j+1)^2$；$q>3$ 时 a.s. $o(1/k)$ 与迭代点 a.s. 弱收敛（`thm:sfrfb-bv`）；$O(1/k^2)$ 需 $q\ge2$；$2\le q\le3$ 开放 | 期望界已有；**(ii) 的 a.s. 部分是 Gemini 12-03 新推导，待逐行复核** |
| MSS + STORM | 指数因子 $\exp(C_8L_\Delta^2S_{\nu,k})$ 乘加性括号，部分和权重 $(j+\alpha)^\nu$；门槛 $q>1$（`thm:sfrfb-storm`，源自 `E-composite.md` Thm 6.1） | G1–G7 已修订，修订后未再送审；指数因子在 $b_k\ge c_0L_\Delta^2kt_k^\nu$ 时可消去（未逐行审，只进 remark） |
| 下界 | 任意算法 $q\le1$ 时得不到 a.s. $o(1/k)$；困难实例属 $A=0$ 子类 | 已证（沿用 Fast OGDA 的 B）；$q>1$ 可作为本文结果陈述 |
| 有限步初值 | `prop:app-init` 给出「对所有 $k\ge1$」的界 | 已写入稿件，待核对 |

递推 `eq:RS` 对任意正的 $(b_k)$ 成立，$k_*$ 与 batch 无关；多项式形式只用于最后的级数求和（12-03 核实）。

### 3.2 Stochastic Fast OGDA（留档，正文已归档）

算法：显式 Fast OGDA（Boţ–Csetnek–Nguyen, FoCM 2025）中的 $V(\bar z^k)$ 换成在 $\bar z^k$ 与 $\bar z^{k-1}$ 上构造的 mini-batch STORM 估计 $v_k$，权重 $\gamma_k=c/(k+\alpha)$，batch $b_k\asymp k^q$。

| 结果 | 内容 | 状态 |
|---|---|---|
| A 主定理 | $c>1$、$q>1$ 时 $\mathbb{E}\lVert V(z^k)\rVert^2=O(1/k^2)$，$k\lVert V(z^k)\rVert\to0$ a.s.，迭代点 a.s. 弱收敛；文献（VAPEG、VFOSA、stochastic Ravine）需 $q>3$ | 已证；Opus 核对与 Codex 审查均为小修，已改入稿件 |
| B 下界 | 任意算法，$q\le1$ 时 $k\lVert V(z^k)\rVert\to0$ 的概率为 0 | 已证并核对；紧性只对 a.s. $o(1/k)$ 和一致均方 $o(1/k^2)$，不对 (b) 的可和性陈述；$c=1$ 未覆盖 |
| C 固定 batch | $L_\Delta>0$ 的 $\mathbb{R}^2$ 实例 $V=(0,\lambda x)$：residual 不趋于零，误差沿退化方向再注入；$L_\Delta=0$ 时迭代点仍不收敛 | 已证并核对，单个实例 |
| E 复合情形 | $0\in F+A$，模板为 Fast RFB（Fast FB 需 cocoercive）；$q>1$、$c>1$ 定理推广到 tangent residual | 已成为主线，见 §3.1 |
| 未解决 | 同一框架下未复现 plain mini-batch 的 $q>3$；Nesterov 参数化的 $q>2$ 只有尺度论证；$c\le1$ 未覆盖 | — |

### 3.3 Fast KM 对照线

| 结果 | 内容 | 位置与状态 |
|---|---|---|
| 噪声假设层级 | samplewise nonexpansive ⇒ Ass 4.1（$\mathbb{E}\lVert\delta(x)-\delta(y)\rVert^2\le\ell\langle Vx-Vy,x-y\rangle$）⇒ MSS；反向都不成立。Ass 4.1 与 average co-coercivity（VR-FKM Ass 1(b)、OMS Ass 4.1(i)）相差常数 | `paper/main.tex` §4 |
| SFKM + BN energy，plain batch | Ass 4.1 下 last iterate 界为确定项 $1/(sK)^2$ 加随机项 $\sigma^2\sum 1/b_k$ 除以 $K^2$；常数 batch 给出 $\sigma^2/(bK)$，无 log 的 $O(LD/\epsilon+\sigma^2/\epsilon^2)$；与 RAIN Thm 6.2 的 log 下界相容，因其困难实例违反 Ass 4.1 | `memory/notes/sfkm-bn-energy-plain-batch-20261109.md`；Opus 与 Codex 均为小修；未并入 `main.tex` |
| SFKM，N1 单样本 | $s=1$、$T=-\mathrm{Id}$ 时残差二阶矩发散；光滑 $T$ 取 $s\asymp K^{-3/4}$ 得 RMS $O(K^{-1/4})$；非光滑 $T$ 下噪声变成一阶偏差 | `memory/notes/sfkm-n1-bound-20261029.md`；Codex 审查通过；写入 §5 待老大决定 |
| SFRFB，plain batch | $F+A$ 下权重 $k^2$，需 $q>3$（与 VAPEG 相同），$q\ge2$ 为必要条件；Fast KM 的 implicit VR 机制不传递到单调 inclusion | `memory/notes/sfrfb-plain-batch-basic-20261109.md`；Codex 审查为措辞修订 |
| 旧 Q1–Q3 | Prop 4.1（$T=0$ 反例）、Lemma 4.2 等 | 只作参考，不作前提 |

## 4. 当前待办

### 4.1 Boţ 会面（2026-11-30 当周）

1. 说明 Cortild–Cartis–Peypouquet arXiv:2604.22581v3 与 Tamizholi–Chandak–Singh arXiv:2611.13846v1 和已有结果的关系。前者只核对了元数据；后者有阅读笔记 `memory/notes/tamizholi-2611.13846-reading-20261125.md`，标注为未核对。
2. 调研交给其他 agent，口径见 `定位.md`「调研交接」。
3. 回答口径（2026-12-01）：两篇都是不带 momentum 的 stochastic KM，沿噪声假设改进；本项目沿加速这条轴；交点是后续问题，即它们的弱噪声条件（不动点处方差有限、relative noise）能否用于 Fast OGDA。2611.13846 全文已由老大阅读，笔记未核对；2604.22581 Claude 未读全文。

### 4.2 Stochastic Fast RFB 主线

稿件由老大修改；以下是需要老大改稿或 agent 核对的事项。

1. **全稿审稿修订（来自 2026-12-04 审稿意见，2026-12-06 按重排后的稿件逐条核对位置）**，待落实到 `paper/main.tex`（行号为 12-06 版）：
   - 已落实：`rem:sfrfb-no-mss`（§4.3）已去掉 "Necessity" 标题，末句收窄为 "within the present Lyapunov analysis … only when Assumption~\ref{ass:mss} is available"；§1 对应句未写成必要条件。`rem:sharpness` 中 "necessary and sufficient" 已删除。`thm:pd` 经 `alg:pd` 的 Pick 行带上 $\alpha>2$、$\alpha/2<\rho<\alpha-1$。
   - 超出证明范围的三处：(a) §4.3 `prop:lb-sfrfb` 前导段（l.1309）"$q>1$ is sharp across $\A(b)$" 补限定 "within polynomial schedules, under condition~(iii) and~\eqref{eq:sfrfb-gammak}"，同段 "$N_{\mathsf{A}}$ … is empty" 改为「the conclusions of Theorem~\ref{thm:lb-as}(b) hold for every $\theta$」；(b) §5 开篇（l.1349）"parallel statements under $q>3$ via Theorem~\ref{thm:sfrfb-bv}" 需先在 §4.2 `thm:sfrfb-bv`(ii) 补上 $k\langle z_k-z^\star,F(z_k)+\zeta_k\rangle\to0$ 并标注依赖复核。
   - 小修：§5 `cor:app-comp`、`thm:app-saddle` 补 $\alpha>2$ 与 $\alpha/2<\rho<\alpha-1$；§3.3 引言（l.681）a.s. 部分补量词 "on Lebesgue-almost every instance"；§4.2 常数批量解释句（l.1074）"which diverges with $k$" 主语改为上界；上标 $z^0,z^k$ 只剩 §2、§3.3 与 App A.3，统一为 §3.1–3.2、§4、§5 的下标 $z_0,z_k$。
2. **独立复核**：逐行复核 `thm:sfrfb-bv`(ii)（$q>3$ a.s. 收敛）、`prop:app-init`（有限步初值界）、`prop:lb-sfrfb`（Algorithm 1 逐实例下界）；STORM 定理 G1–G7 修订后再送审一次（老大 12-04 说暂缓）。
3. **§1 与 §2 已完成初稿写入（2026-12-05）**：§1 已按 BCH26 写完前置问题、居中设问与 §1.1 Summary of results + Table 1；§2 已按 Zotero 最新版 Lee–Kim（`U9S6DMZC`）§2/§4 与 Fast RFB JSC 版（`YLIN9W8S`）§2.1 重写；后续若补充引用 Devolder/Aujol–Dossal/Kidambi 等需先读原文。
4. **数值实验与结论节**：稿中尚无；Boţ 的 Fast RFB 用线性锥约束与 saddle point，按 `定位.md` 对比 VRAF 时画样本数与迭代步数双横轴并加小 $\sigma$ 实验，具体选例待老大决定。
5. **开放问题（写进结论节）**：plain 的 $2\le q\le3$；$b_k\asymp k\log^pk$ 是否足够；$c\le1$；衰减步长只能写成引用式讨论。
6. **稿件 TODO**：Yoon–Ryu 下界的定理号与算法类、书目细节（`references.bib` 中 `bot2023fast`/`bravo2024stochastic` 已于 12-05 修复 Biber 兼容）、致谢。

### 4.3 Fast KM 线

已退出正文，不再推进。留档结果见 §3；旧待办（SFKM N1 写入、BN plain batch 补全、co-coercivity 型噪声的文献核对）随之搁置。

## 5. 待验证

1. N6-$\ell^2$ 的适用性：Attouch–Fadili–Kungurtsev Thm 3.1 针对 Ravine 方法，Fast KM 的 a.s. 能量分析未建立。
2. 可直接用于当前递推的 inexact Fast KM 确定性 perturbation 定理，出处未找到。
3. 随机 Fast KM 与 iKM 的等价：Yang 等人 App A 只给确定性对应，不作随机等价的证明。
4. Lee–Kim Thm 5.1 推出的必要条件 $\max\{a/2,b\}\ge1$ 是本项目推导，原文只给 $a=0$ 的切片。

## 6. 材料使用规则

1. 结论陈述以 `SUMMARY.md` 和审查文件为准；不把下界 B 的紧性扩大到 (c) 以外。
2. 不把 $q>2$、$q>3$ 写成一般非线性算子的精确门槛；标量例子不替代一般定理。
3. 不把 a.s. little-o 直接换算为样本复杂度；需要可量化的有限时域界。
4. 不写「已有文献都没有使用过去的估计」：AFP 的消元式也含前一步估计。
5. 不写「一致有界方差必然导致残差不趋零」；失效结论须给出具体噪声和算子。
6. 文献比较只引用读过全文的定理；只核对元数据的条目标注核对级别。
7. 推导用解析方法核对，不写数值脚本，除非老大要求。
