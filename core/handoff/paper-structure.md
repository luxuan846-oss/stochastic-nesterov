# 交接：论文结构与待核对事项

更新日期：2026-12-06。取代 2026-12-01 版（Fast OGDA 结构，已作废）。

## 背景

- 唯一稿件 `paper/main.tex`。稿件由老大本人修改，agent 只做文献调研与核对，不写入 `.tex`。
- 核心问题、Q1/Q2、禁写清单与论文结构以 `core/定位.md`「研究故事线（2026-12-05 定）」与「投稿与表述」为准；进度与审稿修订清单见 `core/PROJECT_STATUS.md` §4.2。本文件只给结构对照与未完成的事。

## 核心问题

Under stochastic evaluations of $F$, can Fast RFB retain the almost sure $o(1/k)$ last-iterate rate and weak convergence of its deterministic counterpart, and what are the minimal oracle conditions?

- Q1（必要性）：每步 oracle 预算有界时速率能否保住；不能时本算法与任意算法各需要多快的增长。由 §3 回答。
- Q2（充分性）：哪些 oracle 条件把所需增长降到下界给出的最小值。由 §4 回答，$q>1$ 由 `prop:lb-sfrfb` 定为紧。
- 应用不设为研究问题，在 contributions 末尾用陈述句写。

## 稿件结构（按 label 定位，2026-12-06 版）

- §1 `sec:introduction`：`subsec:motivating`、`subsec:background`、`subsec:summary`。旧引言 `sec:introduction-old` 仍在稿中，待老大决定删除。intro 按工作流最后定稿。
- §2 `sec:problem-alg-class`：`ass:op`、`ass:bv`、`ass:mss`、`rem:noise-conditions`、`def:problem-class-main`、`def:alg-class-main`。
- §3 `sec:necessity`（Noise entry and necessity）
  - 3.1 `subsec:sfrfb-alg`：`prop:sfrfb-equiv`、`rem:sfrfb-regimes`、`lem:sfrfb-reformulation`（须在能量引理之前）、`lem:sfrfb-energy`。
  - 3.2 `subsec:sfrfb-floor`：`lem:app-injection`、`prop:sfrfb-floor`。结论写成本算法在有界 batch 下不收敛。
  - 3.3 `subsec:lower`：`def:gaussian`、`thm:lb-ms`、`cor:lb-ms`、`thm:lb-as`、`cor:lb-as`。结论写成任意算法达不到 a.s. $o(1/k)$；证明在附录 `app:proof-lower`。
- §4 `sec:analysis-sfrfb`（Convergence analysis）
  - 4.1 `subsec:sfrfb-pathwise`：`prop:sfrfb-pathwise`。
  - 4.2 `subsec:sfrfb-bv`：`lem:sfrfb-sbp`、`prop:sfrfb-bv-lyap`、`thm:sfrfb-bv`（$q>3$）。
  - 4.3 `subsec:sfrfb-storm`：`lem:sfrfb-storm`、`prop:sfrfb-lyap`、`rem:sfrfb-no-mss`（引用 `prop:sfrfb-lyap`，须留在 4.3）、`thm:sfrfb-storm`（$q>1$）、`prop:lb-sfrfb`、`rem:sfrfb-readout`、`rem:sharpness`。
- §5 `sec:applications`：`cor:app-comp`、`thm:app-saddle`、`lem:pd-class`、`alg:pd`、`thm:pd`、`rem:pd-spec`、`rem:pd-stochastic`。
- 附录：`app:missing-proofs`（`app:proof-energy`、`app:init-bounds`、`app:proof-lower`）、`app:auxiliary`。其后为 Fast KM 与 Fast OGDA 的归档内容。

## 未决事项

1. 引言 related work 定稿前：Kim–Alacaoglu、Yoon–Loizou 读全文，确认 last iterate 或 ergodic、a.s. 或期望、batch 是否增长，再定所在段落。
2. GPT Pro 核实 oracle 与下界文献清单，确定 Q1 答案中均方下界 "agrees with known $\sigma^2/n$ bounds" 引用谁。
3. `thm:lb-as` 是否已有文献：查 `memory/notes/novelty-evidence-20261201.md`；查完前不写 first。
4. §5 全分裂 primal-dual 的 first（`rem:pd-stochastic`）须查新，至少加 "to the best of our knowledge"。
5. Hermant 等引言转述的 Devolder 等 2014、Aujol–Dossal 2015、Kidambi 等 2018：读原文后才能在引言引用；Devolder 只写其 convex minimization 陈述。
6. Attouch 等 Thm 3.1 的噪声条件原文为 $(s_kt_k\sigma_k)$ 平方可和；Cor 4.1 的 batch 指数 $4+\delta$ 来自 2026-09-29 的核对。写进对照表前把两处原文抄准。
7. arXiv:2604.22581 全文 Claude 未读；本地有 `memory/readings/sources/cortild.txt`。

## 待老大决定

1. 删除旧引言 `sec:introduction-old`。
2. 数值实验做哪个问题（Boţ 的 Fast RFB 用的是线性锥约束与 saddle point）。
