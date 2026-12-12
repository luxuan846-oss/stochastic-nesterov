# 阅读与推导计划（2026-10-29 起）

目标定理：显式 Fast OGDA + mini-batch STORM（$\gamma_k=c/(k+\alpha)$，$b_k\asymp k^q$），$q>1$ 时 $\mathbb E\lVert V(z^k)\rVert^2=O(1/k^2)$、$k\lVert V(z^k)\rVert\to0$ a.s.、迭代点 a.s. 弱收敛。保底：$q>2$。见 `notes/scientific-question-formal-20261029.md`。

本地原文目录：`research/Meeting-Materias/roadmap_20261014/sources/`。

## 会前（今天）

- 读：Fast OGDA（FoCM 2025，`fast_ogda.txt`）§4 "An Explicit Algorithm"（L1553 起），只看算法陈述与 Theorem 15–17 的结论（L1815、L2048、L2118）。
- 写：一页英文 note：确定性与随机 Fast OGDA 公式；已知门槛 $q>3$；目标 $q>1$（保底 $q>2$）；信息论下界 $n_k\gg k^2$；三个问题：(1) 显式 Fast OGDA 的离散能量是否已有带误差版本；(2) 先做单调方程还是直接 $0\in F+A$；(3) Hilbert 空间 a.s. 弱收敛的写法要求。
- 不在会前推新结论。

## 第 1 周：复现确定性证明

- 读：`fast_ogda.txt` L1677–1700（正则化离散能量）与 Theorem 15 的证明。
- 推：手写一步不等式 $\mathcal E_{k+1}-\mathcal E_k\le-(\text{下降项})$，标出每一步用到单调性、Lipschitz、$s<1/(2L)$ 的位置。
- 产出：`notes/fast-ogda-energy-walkthrough.md`。
- 完成标准：不看原文能写出能量函数和一步不等式。

## 第 2 周：带误差的 Fast OGDA（核心引理）

- 推：把 $V(\bar z^k)$ 换成 $V(\bar z^k)+\varepsilon_k$，重做一步不等式，保留所有含 $\varepsilon$ 的项，整理成交叉项 $k\langle u_k,\eta_k\rangle$ 与二次项 $k^2\lVert\eta_k\rVert^2$。
- 参照：VAPEG（`vfog.txt`）Lemma 5.1–5.6（L945–1030），看误差 $e^k$ 如何进入、如何用 Young 不等式吸收。
- 产出：引理"inexact Fast OGDA 一步不等式"。

## 第 3 周：STORM 误差引理与合成

- 读：Lee–Kim App B.2（STORM 递推，同一设定）；VAPEG 条件 (15)。
- 推：$\mathbb E_k\lVert\varepsilon_k\rVert^2\le(1-\gamma_k)^2\lVert\varepsilon_{k-1}\rVert^2+2\gamma_k^2\sigma^2/b_k+2L_\Delta^2\lVert\bar z^k-\bar z^{k-1}\rVert^2/b_k$。
- 合成：代入第 2 周引理，用 Robbins–Siegmund（VAPEG §5.2，L1118；定理陈述 L1656），先求 $q>2$，再用 $c=\alpha/2$ 的抵消和一阶矩处理冲 $q>1$。
- 迭代点收敛：VAPEG Thm 3.2(c) 的证明 + Combettes–Pesquet 2015 随机拟 Fejér。

## 之后

- 下界：Gaussian location + van Trees（Gill–Levit 1995）；脉冲例子（a.s.）。
- 论文骨架。

每完成一步，把推导交给核对（proof-checker）。
