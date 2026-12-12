# Tran-Dinh 组研究主线 roadmap（2026-11-02）

来源：arXiv、JMLR、Google Scholar 检索；OMS_VRCOG_V6 参考文献 [48]–[53]。标注"待核"的条目只核到摘要层面。

## 主线

确定性的加速骨架（Halpern / Nesterov，co-hypomonotone）→ 换成统一 VR 估计器条件（Definition 2.1 类）→ 叠加模块（block-coordinate、有偏估计器、delayed oracle、分布式）。

## 第 0 层：确定性加速骨架（2021–2026）

| 工作 | 内容 |
|---|---|
| Halpern-type accelerated and splitting algorithms for monotone inclusions（Tran-Dinh–Luo，arXiv:2110.08150） | Popov 版 EAG，$O(1/k)$；加速 DR |
| EG-type methods with $O(1/k)$ for co-hypomonotone inclusions（arXiv:2302.04099） | Nesterov 型加速 FBF / reflected FB |
| Halpern ↔ Nesterov interpretations for root-finding（COAP 2024） | 两种加速的等价 |
| EG survey（arXiv:2303.17192）；Revisiting EG Part 1（COAP 2026）；Part 2（arXiv:2501.04585） | 非加速 / 加速 EG 的系统整理 |

## 第 1 层：randomized block-coordinate

| 工作 | 内容 |
|---|---|
| RCOG / ARCOG（Tran-Dinh–Luo，MOR 2025，arXiv:2301.03113） | 非加速与加速 block-coordinate OG |

## 第 2 层：VR + 加速（主战场，2024–2026）

| 工作 | $F$ | 估计器 | setting |
|---|---|---|---|
| VR-FKM（arXiv:2406.02413，标题后改为 forward-reflected 版，待核） | co-coercive | 无偏 | finite-sum |
| VR-FRBS（ICML 2025）；Unbiased and biased VR-FRBS（arXiv:2603.15576） | Lipschitz，nonmonotone | 无偏 / 有偏 | stochastic |
| VFOSA（JMLR 2025） | co-coercive（in expectation） | SVRG、SAGA、SARAH、Hybrid-SGD | finite-sum 与 expectation |
| VFOG → VAPEG（arXiv:2508.16791，后续版本改名） | Lipschitz + co-hypomonotone；VR 版需 $\rho_c>0$ | mini-batch、L-SVRG、SAGA、L-SARAH | mini-batch 需 $k^{3+\nu}$ |
| AFP，delayed inexact oracles（arXiv:2512.13547） | fixed-point | delayed oracle | batch $k^{3+\omega}$ |
| OMS VRCOG（2026，未发表） | Lipschitz（非加速）/ average co-coercive（加速） | mini-batch、L-SVRG、JacSketch | finite-sum + block |

## 第 3 层：分布式

| 工作 | 内容 |
|---|---|
| Distributed fast fixed-point over networks（Nguyen-Trung–Necoara–Tran-Dinh，arXiv:2609.14953） | 网络上的 Fast FP |

## 他们没做的（我们的位置）

1. 随机分析全部要求误差可和（增长 batch 或 VR）；固定 batch / bounded variance / reuse 下 momentum 的代价没有分析 → KM 稿。
2. Lipschitz 情形 mini-batch 阈值 $q>3$（VAPEG）；一般期望下 STORM 的 $q>1$ 及紧下界 → Fast OGDA 稿。
3. 全在 $\mathbb{R}^p$；Hilbert 空间、iterate a.s. 弱收敛、下界不在其范围 → Boţ 风格的部分。
