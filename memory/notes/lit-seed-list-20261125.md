# 种子文献清单（2026-11-25）

用途：交给 GPT Pro 作为文献检索起点，回答 Boţ 11-2x 邮件的问题：arXiv:2604.22581 与 arXiv:2611.13846 和已讨论结果的关系。

「核对」列：**全文** = 本地读过全文并核对定理号；**部分** = 只核对了列出的定理；**元数据** = 只核对了作者、标题、出处，结论未读全文。GPT Pro 对「元数据」行必须补全定理号。

项目主线：stochastic Fast OGDA（单调方程与 inclusion），稿件 `paper/stochastic-fast-ogda/`；stochastic Fast KM（`paper/main.tex`）作为对照与机制来源。

## A. Boţ 新给的两篇

| 文献 | 设定 | 已知结论 | 核对 |
|---|---|---|---|
| Cortild–Cartis–Peypouquet, arXiv:2604.22581v3 | stochastic KM，噪声不要求 uniformly bounded variance | 待读 | 元数据 |
| Tamizholi–Chandak–Singh, arXiv:2611.13846v1（2026-11-10） | stochastic KM（nonexpansive SA），Euclidean，polynomial stepsize，三种噪声二阶矩条件 | 摘要：relative 条件（正比 residual²）$O(1/k^{1-\epsilon})$；bounded $O(\log^2 k/\sqrt{k})$；affine in $\lVert x\rVert^2$ 为 $O(1/k^{1/2-\epsilon})$，且步长不平方可和时可发散；均方 residual，last iterate | 摘要 |

## B. Stochastic KM / Halpern（无 momentum）

| 文献 | 已知结论 | 核对 |
|---|---|---|
| Bravo–Cominetti, SICON 2024, DOI 10.1137/22M1515550 | Thm 2.10；Thm 4.1；Thm 4.4 last-iterate expectation $O(\log k/k^{1/6})$；Remark 5.3；§4.3 采样梯度例子 | 部分 |
| Bravo–Cominetti–Pavez-Signé, arXiv:1705.09340 | inexact KM in Banach spaces | 元数据 |
| Combettes–Pesquet, SIOPT 2015；MP 2019（arXiv:1704.08083） | stochastic quasi-Fejér，a.s. 迭代点收敛；II 为 mean-square/linear | 元数据 |
| Bravo–Contreras, MP 2026 | stochastic Halpern in normed spaces | 元数据 |
| Diakonikolas, arXiv:2607.09097 | high probability；Thm 1、Cor 1–3 | 部分 |
| Diakonikolas–Guzmán–Martínez-Rubio, arXiv:2609.09524 | nonexpansive stochastic FP 的 oracle complexity | 元数据 |
| Shehu, arXiv:2610.00295 | Thm 4.8（Hilbert 复杂度） | 部分 |
| Contreras–Cominetti, MP 2023；Park–Ryu, ICML 2022（arXiv:2201.11413）；Lieder, Optim. Lett. 2021 | 确定性下界与 Halpern 最优率 | 元数据 |

## C. Fast KM 及其随机版本

| 文献 | 已知结论 | 核对 |
|---|---|---|
| Boţ–Nguyen, SINUM 2023, DOI 10.1137/22M1504305 | Alg 2.1；Thm 3.4 弱收敛；Thm 3.5 $o(1/k)$；(3.1) 末项系数排印错误，应为 $(\alpha-2)/(2(\alpha-1))$ | 全文 |
| Boţ–Chenchene–Fadili, IMA JNA 2026 | Fast KM with overrelaxation and preconditioners | 元数据 |
| Yang–Jiang–Chi–Cutkosky–Xiao, arXiv:2609.28543 | stochastic inertial KM；仅 nonexpansive + bounded variance + bias；Thm 1 RMS $O(D/K+\sigma\log K/\sqrt{K})$，fixed horizon；App A Prop 1：Fast KM = 确定性 iKM | 全文 |
| Tran-Dinh, VR-FKM, arXiv:2406.02413v4 | finite-sum，Ass 1(b) average co-coercivity；Thm 2 a.s. $o(1/k)$ + 迭代点 | 全文 |
| Nguyen-Trung–Tran-Dinh (AFP), arXiv:2512.13547v1 | delayed inexact oracle；Thm 2 a.s. 结果 | 部分 |
| Nguyen-Trung–Necoara–Tran-Dinh, arXiv:2611.00334（OMS 投稿稿，Boţ 10-30 转来） | randomized coordinate + VR，Ass 4.1(i) average co-coercivity | 全文 |
| Boţ–Schindler, DCDS 2026 | 连续时间 stochastic heavy ball，噪声在 velocity 方程 | 元数据 |

## D. 随机加速梯度（凸极小化，作为 a.s. 技术来源）

| 文献 | 已知结论 | 核对 |
|---|---|---|
| Attouch–Fadili–Kungurtsev, JOTA 2026, 209:5 | stochastic Ravine；Thm 3.1、3.3；Cor 4.1 batch $m_k=O(k^{4+\delta})$ ⇒ a.s. $o(1/k^2)$ | 全文 |
| Hermant et al., ICLR 2025, arXiv:2410.07870 | relative noise；Thm 4 two-step-size SNAG，$f-f^\star=o(1/n^2)$ a.s.，无迭代点 | 全文 |
| Salzo, arXiv:2511.12665v3 | bounded variance，Thm 3.10/Rem 3.11 FISTA 迭代点 a.s. 弱收敛（$\ell^2$ 条件） | 全文 |
| Sebbouh–Gower–Defazio, COLT 2021；Liu–Yuan, COLT 2022 | a.s. 速率；AFP 指出二者迭代点证明的量词顺序问题 | 元数据 |

## E. Fast OGDA / 单调方程与 inclusion（主线）

| 文献 | 已知结论 | 核对 |
|---|---|---|
| Boţ–Csetnek–Nguyen, FoCM 2025 | Fast OGDA，连续与离散 | 元数据 |
| Yoon–Ryu, ICML 2021（arXiv:2102.07922）；Boţ–Chenchene, SIOPT 2026 | EAG 与 flexible anchoring | 元数据 |
| Tran-Dinh–Nguyen-Trung, VAPEG, arXiv:2508.16791v2 | stored response；$b_k\propto k^{3+\nu}$；Thm 2/Cor 1 a.s. $o(1/k^2)$ + 迭代点，条件 $\sum k^2\sigma_k^2<\infty$ | 全文 |
| Tran-Dinh, VFOSA, JMLR 2025 | cocoercive in expectation，same-sample VR；Thm 14 | 部分 |
| Lee–Kim, arXiv:2609.35631 | VRAF Thm 4.1 $O(1/N)$；Thm 5.1 下界；RRSEG Thm 6.1 $O(L^2D^2/N^2+\sigma^2\log^3N/N)$；Prop F.1 迭代点可不收敛 | 全文 |
| Chen–Luo, RAIN, JMLR 2024（arXiv:2208.05925v4） | Thm 6.2 下界 $\Omega(\sigma^2\epsilon^{-2}\log(L/\epsilon)+LD/\epsilon)$，困难实例违反 cocoercive in expectation | 全文 |
| Cai–Song–Guzmán–Diakonikolas, NeurIPS 2022（arXiv:2203.09436） | 第一篇 expectation-oracle VR for monotone；§8 开放问题 | 全文 |
| Yoon–Loizou, arXiv:2608.12043 | S-Dual-OHM，Ass 3.2 cocoercive in expectation；Thm 4.1 常数 floor $6\sigma^2/B$ | 全文 |
| Yoon–Loizou, arXiv:2609.36033 | dual-anchor；Thm 2.2、Cor 2.3 $\log^2$；§3 monotone 需 inner loops | 全文 |
| Kim–Alacaoglu, arXiv:2609.15257v2 | Alg 2 STORM proximal Halpern；Thm 3.2 $\mathbb{E}\,\mathrm{Res}=O(t^{-1/2})$ | 部分 |
| Alacaoglu, arXiv:2609.08380 | three-loop；Cor 4.6 | 部分 |
| Alacaoglu–Malitsky, COLT 2022；Palaniappan–Bach, NeurIPS 2016 | finite-sum VR | 全文 |

## 交给 GPT Pro 的要求

1. 从上表出发做 forward/backward citation，补入遗漏文献，尤其是：relative noise 或 affine noise 下的 KM、Halpern、Fast KM、OGDA/EG；以及 2604.22581、2611.13846 的引用者与被引者。
2. 每篇一行：算法、算子类、噪声条件、estimator（single sample / $b_k\sim k^q$ / STORM / same-sample 或 stored response）、步长与 horizon、结论（expectation last-iterate、a.s.、迭代点）及定理号、下界与困难实例。
3. 按噪声条件分组，标出 momentum 方法（Fast KM、Fast OGDA）的空格。
4. 「元数据」与「摘要」行必须读全文补定理号；只来自摘要的结论单独标出。

## 已知的错误说法，检索时排除

- Lee–Kim Thm 5.1 只针对 fixed-query：错误，下界允许 repeated queries。
- RRSEG 的前身是 Yoon–Loizou 2609.36033：错误，是 RAIN。
- Lee–Kim 的缺口是「一个 log」：错误，开放范围为 $1\le p\lt 3$。
- Yoon–Loizou 2609.36033 摘要写 $\mathbb{E}\lVert F\rVert$：Cor 3.6 实际为 RMS。
- AFP（2512.13547）是原始 Fast KM 的重参数化：错误，它本身是 single-oracle reuse 型递推。
- 稿中 JOTA 2026 stochastic Ravine 的作者是 Attouch–Fadili–Kungurtsev。
