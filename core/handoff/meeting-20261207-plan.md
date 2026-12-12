# 会议稿修改方案（2026-12-07 会前执行）

<span style="color:#1a56db">**蓝 = 最应该让老板知道**</span>；<span style="color:#d93025">**红 = 需要讨论后再定**</span>。两份外部意见已对照 `paper/main.tex`（本地盘，与 Drive 12-06 21:16 版一致）逐条核实；稿件改动由本人执行。

## 1. 会议展示重点

<span style="color:#1a56db">**三个展示重点：§3 必要性（任意算法 $q>1$ 必要、Mini-batch 需 $q>2$）；§4 两个主定理（$q>3$ 对比 $q>1$，oracle complexity $O(\epsilon^{-(1+q)/2})\to O(\epsilon^{-1})$）；§5 三个应用方向二选一或三选一。**</span>

<span style="color:#1a56db">**机制一句话：两种估计量在同一能量不等式下的误差权重分别为 $O(k^2/b_k)$ 与 $O(k^\nu/b_k)$，这是采样条件从 $q>3$ 降到 $q>1$ 的原因。**</span>

<span style="color:#1a56db">**§5 口头说明：三个应用的完整定理与证明已写好并可编译，会议版只是隐藏；今天选方向是为了决定对哪个结构做深入利用。**</span>

## 2. 第四章隐藏清单（已核对引用安全）

导言区已有 `\excludecomment{proof}`，全部 proof 环境在会议版不编译。下表的交叉引用已逐条检索：

| 标签 | 处理 | 引用联动 |
|---|---|---|
| `rem:sfrfb-regimes` | `\iffalse` 隐藏 | 唯一引用在 `prop:lb-sfrfb` 的 proof 内，安全 |
| `prop:sfrfb-pathwise` | 隐藏 | 仅被两个主定理的 proof 引用（1112、1385 行），安全 |
| `lem:app-injection` 含引导段 | 隐藏 | 全文零引用，安全；最终去留见 §6 |
| `rem:sharpness` | 隐藏 | 引用都在已隐藏的附录和归档块内，安全 |
| `prop:lb-sfrfb` | <span style="color:#d93025">**待老板定**</span> | 若隐藏：改 Intro 246 行标蓝句、`rem:sfrfb-readout`（1418 行）两处可见引用 |
| `thm:sfrfb-bv`、`thm:sfrfb-storm`、`lem:sfrfb-energy`、`lem:sfrfb-storm`、两个 Lyapunov Proposition | 保留 | — |

<span style="color:#d93025">**`prop:lb-sfrfb` 是否进会议版需要讨论：它把 `thm:lb`(ii) 的 Lebesgue 零测例外集对本算法消掉，给出 per-instance 下界与定量常数，是 sharpness 的卖点。隐藏后 Intro 的表述须从 "the threshold $q>1$ is sharp" 弱化为 class-level（almost every instance）口径。建议保留陈述、只藏证明（proof 已全局排除，实际只需保留现状）。**</span>

## 3. Introduction 三处修正（核实无误，直接改）

| 位置 | 问题 | 改法 |
|---|---|---|
| 237 行标蓝句 | core question 第一问是"能否保持 $o(1/k)$ 速率"（§4 回答），第二问是"需要多少采样"（§3 回答）；现句子对应关系相反 | 对调 first/second，或把 questionbox 两问顺序改为先必要后充分 |
| 246 行 | "for any $\nu>0$" 与 `eq:sfrfb-nu-kappa` 不符 | 改为 "for any $0<\nu<2(c-1)$" |
| 249 行 | 应用段仍断言结果已迁移，与"会上选方向"冲突 | 会议版换为弱化句（见外部意见原文），原句已存 `% MEETING-RESTORE`，会后还原 |

## 4. 第五章

- 现状：§5.1 约 38 行、§5.2 约 43 行、§5.3 约 129 行，失衡属实。压缩 §5.3 至与前两节相近：保留约束问题、KKT system、算子构造与两个 primal–dual 更新。
- <span style="color:#d93025">**Algorithm 2（`alg:pd`）整体隐藏会断 1561 行可见正文的 `\ref{alg:pd}`：要么保留伪代码浮动体，要么同时改写该句。**</span>
- 末尾加三行对比表（problem / current guarantees / potential extensions）并以 Discussion 框收尾：

<span style="color:#1a56db">**Discussion. Which of these problem classes should we focus on to further develop Stochastic Fast RFB by exploiting its specific structure?**</span>

## 5. 第六章与附录

- §6 Numerical experiments 无正文，标题可藏。
- 附录 A/B 标题**不能藏**：609、621、817 行的可见正文引用 `Appendix~\ref{app:missing-proofs}`，藏标题即 undefined reference。正文已在 MEETING-HIDE 块内，维持现状即可。（外部意见此条有误。）

## 6. 会后事项（不进明天版本）

- <span style="color:#d93025">**第四章 results-first 重构（第一份意见）与 `core/PROJECT_STATUS.md` 12-06 记录的结构不一致：状态文件把 `prop:sfrfb-equiv`、`rem:sfrfb-regimes`、`lem:sfrfb-reformulation`、`lem:sfrfb-energy` 记在 §3.1、`lem:app-injection` 记在 §3.2，当前稿它们在 §4.1–4.2。先和老板定结构口径，再执行合并（equiv+reformulation）、外移（pathwise）与删减，会后更新 PROJECT_STATUS。**</span>
- <span style="color:#d93025">**`lem:app-injection` 最终去留：两份意见分别建议删除与隐藏，但它支撑"$(j+1)^2$ 权重来自能量本身而非粗糙放缩"的论据（`rem:bv-open` 的 $q>3$ 是否 artifact 的讨论），且状态文件把它列为 §3.2 Fixed-batch barrier 的组成。倾向保留为简短说明。**</span>
- 若最终删除 `prop:lb-sfrfb`：除 Intro 与 readout 外，附录 1831 行（quantitative versions of `thm:lb`）的表述也要同步改。

## 7. 核对口径

两份外部意见的结构计数（第四章 794 行、2 Theorem / 5 Proposition / 5 Lemma / 5 Remark）与引用依赖判断已对照本地 `main.tex` 全部核实；本方案未修改 `main.tex`，未重新编译。

## 8. 已定事项（12-06 晚）

**Figure 1 移入 §3**：剪切 `main.tex` 289–294 行的 `figure` 块，粘贴到 §3 开头段落（"…for the entire class of algorithms $\mathcal{A}(b)$."）之后、`\subsection{Necessary batch growth for Mini-batch Fast RFB}` 之前。两处 Intro 引用（246、249 行）的 `\ref` 自动跟随，无须改动；248 行 `MEETING-RESTORE` 还原时不要把图块还原回 §1。可选：§3 开头段末尾加一句 "Figure~\ref{fig:problem-classes} visualizes the problem-class hierarchy and the batch-growth thresholds established in this and the next section."。移出后 §1 剩 Table 1、Table 2 两个浮动体，分页风险减半；重编后核查图落点（应在 §3 首页或次页顶部，`placeins` 保证不越过 §4）。

## 9. 已执行（12-06 晚，Claude 直接修改 `main.tex`，备份 `paper/main.tex.bak-20261206-ch4`）

1. **§4 results-first 重排**：新 4.1 Main convergence results（`subsec:sfrfb-main`）集中陈述 `thm:sfrfb-bv`、bv 读出段、`rem:bv-open`、$\gamma_k$ 定义、`thm:sfrfb-storm`、sharpness 段 + `prop:lb-sfrfb`、`rem:sfrfb-readout`；4.2 改题 Equivalent formulation and energy estimates；4.3/4.4 改题 Analysis of Mini-batch / Recursive Fast RFB，只含证明链，两主定理证明改为具名 proof 环境。
2. **`prop:sfrfb-pathwise`** 连证明移至 App A（`lem:sfrfb-energy` 证明后），4.2 末尾的指针句存 `% MEETING-RESTORE`。
3. **会议版新增隐藏**：`rem:sfrfb-regimes`、`lem:app-injection`（含引导段）、`rem:sharpness`，均 `\iffalse % MEETING-HIDE`。
4. **编号变化**：Thm 4.1/4.2 不变；`prop:lb-sfrfb` 由 Prop 4.5 变为 **Prop 4.1**；`figures/problem_classes_regimes.tex` 第 203 行静态标注已改并重编 PDF。
5. **验证**：容器内 pdflatex 两遍，0 错误、0 未定义引用/引文，会议版 19 页；环境配平与标签集合经脚本断言。
6. 过程文件移至 `paper/_to_delete/`（algorithm2e.sty、main_check.tex、fig_check.tex），可整个删除该文件夹。
7. **待本人本地重编**：`latexmk` 一遍刷新 `main.pdf`；§1 浮动体与 §3 图落点顺带目检。

8. **12-06 深夜第二批（Claude 执行，容器编译验证 0 错误、PDF 无 "??"）**：两主定理删除全部 `\item \emph{...}` 斜体标题（母本 BCH26 零例）；Thm 4.2(i) 开头删去 `With $D_0^2$ defined in ...` 提示句；`finite-horizon separated expectation bounds` 全文替换为 `bounds in expectation`（含 `rem:sfrfb-no-mss` 单数形式）；`prop:lb-sfrfb` 陈述内补 $\kappa_\star:=\liminf n_k/k^2$ 定义（原仅附录定义，属引用缺口）；sharpness 句限定为 polynomial schedules 下 a.s. $o(1/k)$ 残差速率；4.1 引导句删去与章首路线图重复的半句。风格依据已记入 `core/writing-phrasebook.md`。
9. **会后与老板定、本轮不动**：Thm 4.2(ii) 可和性/有界性细节并入证明并改三段式编号——§5 证明与 readout 显式引用 Thm 4.2(iii) 且依赖 (ii) 的有界性结论，改动需连锁调整；`prop:lb-sfrfb` 终稿位置；Remark 压缩。
