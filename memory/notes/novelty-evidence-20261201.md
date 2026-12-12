# 随机 Fast OGDA / 单调包含查新证据表（2026-12-01）

- **执行日期**：`2026-12-01`
- **工作边界**：本文件仅记录候选文献检索结果与全文逐字原文证据摘录，**不作任何原创性、覆盖关系或优劣判断**。
- **待查五条声明（仅作检索范围与主题标签口径）**：
  - **C1**：带 Nesterov 型 momentum（$1 - \alpha/(k+\alpha)$ ）的 Fast OGDA / Fast RFB 单循环常步长随机版本及 STORM 递推；
  - **C2**：last-iterate residual 的 almost-sure $o(1/k)$ 速率；
  - **C3**：迭代点 almost-sure 弱收敛；
  - **C4**：same-sample + mean-square Lipschitz 噪声差下增长 batch $b_k \asymp k^q$ 仅需 $q \gt 1$ ；
  - **C5**：$q \le 1$ 时任何算法均达不到 a.s. $o(1/k)$ 的下界。
- **全文缓存目录**：`memory/readings/sources/novelty-20261201/`（共 52 篇 `.txt` 全文）。

---

## 一、候选文献总表

核对级别说明：**全文** = 已保存完整 `.txt` 并逐字摘录四样原文；**种子全文（仅查新版与引用）** = 已在 `memory/notes/lit-seed-list-20261125.md` 标为全文或任务书列为已知近似结果，本次仅核对新版本与后续引用者；**摘要** = 仅可读公开摘要（如匿名 OpenReview 投稿 PDF 返回 403 且无 arXiv 预印本，或偏离随机单调设定）；**未核实** = 付费墙期刊全文无法获取；**已撤稿** = arXiv 原作者已撤回。

### 1.1 本轮读完全文的候选文献（共 52 篇）

| # | 文献（作者，简称/主题） | arXiv 号 / DOI / 会议期刊 | 版本与日期 | 可能相关声明 | 核对级别 | 原文文本路径（相对 `memory/readings/sources/novelty-20261201/`） |
|---:|---|---|---|---|---|---|
| 1 | Q. Tran-Dinh (VFOSA) | JMLR 26(2025):1–68 | Published 11/2025（种子升级） | C1, C2, C3, C4 | 全文 | `VFOSA_JMLR2025.txt` |
| 2 | N. Nguyen-Trung, Q. Tran-Dinh (AFP) | `arXiv:2512.13547` | v1 (2025-12-15)（种子升级） | C1, C2, C3, C4 | 全文 | `2512.13547.txt` |
| 3 | J.-H. Kim, A. Alacaoglu (STORM prox Halpern) | `arXiv:2609.15257`; ICLR 2027 `1NesAJarsf` | v2 (2026-09-24)（种子升级） | C1, C2, C4 | 全文 | `2609.15257.txt` |
| 4 | Q. Tran-Dinh, N. Nguyen-Trung (VrFRBS) | `arXiv:2603.15576` | v2 (2026-09-09) | C1, C3, C4 | 全文 | `2603.15576.txt` |
| 5 | Q. Tran-Dinh (VFRBS) | `arXiv:2406.00937`; ICML 2025 | v2 (2025-05-29) | C1, C4 | 全文 | `2406.00937.txt` |
| 6 | M. Sohrabi, J. You, S. Lacoste-Julien, E. Gorbunov, G. Gidel (GOMA) | `arXiv:2606.21528`; ICML 2026 | v2 (2026-08-03) | C1, C2 | 全文 | `2606.21528.txt` |
| 7 | A. Alacaoglu, J.-H. Kim (STORM-FBF-Halpern / BG variance) | `arXiv:2602.05531`; ICML 2026 | v1 (2026-02-05) | C1, C4 | 全文 | `2602.05531.txt` |
| 8 | A. Alacaoglu, Y. Malitsky, S. J. Wright (STORM-EG-Halpern) | `arXiv:2504.09951`; SIMODS 2026 | v3 (2026-09-26) | C1, C4 | 全文 | `2504.09951.txt` |
| 9 | T. Zheng, J. Li, A. M.-C. So (PS-EG / PS-OGDA) | `arXiv:2607.11056` | v1 (2026-07-13) | C1, C2 | 全文 | `2607.11056.txt` |
| 10 | A. Alacaoglu (Recursive Regularization + ASEG) | `arXiv:2609.08380` | v1 (2026-09-08)（种子升级） | C1, C2 | 全文 | `2609.08380.txt` |
| 11 | T. Yoon, N. Loizou (S-SEG vs I-SEG) | `arXiv:2608.06182` | v1 (2026-08-06) | C1, C3, C4 | 全文 | `2608.06182.txt` |
| 12 | J. Alcala, Y. T. Chow, M. Sunkula (Stochastic Moving Anchor EAG-V / Popov) | `arXiv:2506.07290` | v1 (2025-06-08) | C1, C2, C4 | 全文 | `2506.07290.txt` |
| 13 | Q. Zhou (Switching Regularization finite-sum MI) | `arXiv:2610.05038` | v1 (2026-10-04) | C1, C4, C5 | 全文 | `2610.05038.txt` |
| 14 | J. Lee (Stochastic Dual Halpern in normed spaces) | `arXiv:2610.26484` | v1 (2026-10-19) | C1, C2, C4 | 全文 | `2610.26484.txt` |
| 15 | J. Diakonikolas, C. Guzmán, D. Martínez-Rubio (Stochastic FP oracle complexity) | `arXiv:2609.09524` | v1 (2026-09-08)（种子升级） | C1, C2, C5 | 全文 | `2609.09524.txt` |
| 16 | Y. Shehu (Adaptivity, Anchoring, Exact Oracle Complexity of SFP) | `arXiv:2610.00295` | v1 (2026-09-26)（种子升级） | C1, C2, C5 | 全文 | `2610.00295.txt` |
| 17 | J. Diakonikolas (VR-GHAL high probability) | `arXiv:2607.09097` | v1 (2026-07-10)（种子升级） | C1, C2, C4 | 全文 | `2607.09097.txt` |
| 18 | D. Cortild, C. Cartis, J. Peypouquet (SKM without bounded variance) | `arXiv:2604.22581` | v3 (2026-09-11)（种子升级） | C1, C2, C3 | 全文 | `2604.22581.txt` |
| 19 | R. Tamizholi, S. Chandak, R. Singh (Nonexpansive SA last-iterate bounds) | `arXiv:2611.13846` | v1 (2026-11-10)（种子升级） | C1, C2, C5 | 全文 | `2611.13846.txt` |
| 20 | W. Ou, A. Paudice, X. Wang (A.s. last-iterate lower/upper bounds for SGD) | `arXiv:2611.24151` | v1 (2026-11-18) | C2, C5 | 全文 | `2611.24151.txt` |
| 21 | A. Gibali, G. N. Ogwo, Y. Shehu (DI-SRIFBF) | *Optim. Eruditorum* 3(3):183–208; `DOI:10.69829/oper-026-0303-ta04` | Published 2026-09 | C1, C3, C4 | 全文 | `Gibali_Ogwo_Shehu_2026.txt` |
| 22 | W. B. Wu (GMC for stochastic Nesterov) | `arXiv:2609.31303` | v1 (2026-09-25) | C1 | 全文 | `2609.31303.txt` |
| 23 | E. C. Kaya, A. Fazla, M. B. Sahin, A. Hashemi (Markovian PAGE-Halpern) | `arXiv:2608.15966`; ICLR 2027 `yDXgQtI0tf` | v2 (2026-09-25) | C1, C2, C4, C5 | 全文 | `2608.15966.txt` |
| 24 | A. Tyurin, Q. Pham, V. Khrulkov, I. Oseledets (LongTails: Lean 4 tables) | `arXiv:2611.13872` | v1 (2026-11-10) | C1, C2, C4 | 全文 | `2611.13872.txt` |
| 25 | H. Choudhary, J. Fadili, V. Kungurtsev (S-IGAHD) | `arXiv:2509.19561` | v2 (2026-09-12) | C1, C2, C3, C4 | 全文 | `2509.19561.txt` |
| 26 | Y. Yu, L. Chen, M. Feng (VR-Adam-SHANG) | `arXiv:2611.11277` | v1 (2026-11-08) | C1, C4 | 全文 | `2611.11277.txt` |
| 27 | S. Salzo (Inexact stochastic FISTA iterates) | `arXiv:2511.12665` | v4 (2026-10-23)（较种子 v3 更新） | C1, C2, C3 | 全文 | `2511.12665.txt` |
| 28 | J. Hermant, M. Renaud, J.-F. Aujol, C. Dossal, A. Rondepierre (SNAG under SGC) | `arXiv:2410.07870`; ICLR 2025 | v3 (2026-06-11)（较种子新版复核） | C1, C2 | 全文 | `2410.07870.txt` |
| 29 | M.-K. Zhang (Delayed supermartingale Nesterov SA) | `arXiv:2406.06018` | v1 (2024-06-10) | C1, C3 | 全文 | `2406.06018.txt` |
| 30 | J. Lei, U. V. Shanbhag (VR accelerated first-order CLT) | `arXiv:2006.07769`; MOR 2024 | v3 (2024-05-07) | C1, C4 | 全文 | `Lei_Shanbhag_MOR2024.txt` |
| 31 | W. Si, H. Ennaji, J. Fadili (2nd-order splitting ODE closed-loop MI) | `arXiv:2606.06280` | v1 (2026-06-04) | C1 | 全文 | `2606.06280.txt` |
| 32 | C. Schindler (Stochastic inertial Tikhonov SDE) | `arXiv:2512.15392` | v2 (2026-11-12) | C1, C2, C3 | 全文 | `2512.15392.txt` |
| 33 | R. I. Boţ, C. Schindler (SDE with correction term for monotone eq.) | `arXiv:2404.17986`; EECT 2025 | v1 (2024-04-27) | C1, C2, C3 | 全文 | `Bot_Schindler_EECT2025.txt` |
| 34 | R. I. Boţ, A. Domínguez Corella, T. M. Lê (Wasserstein monotone flows) | `arXiv:2611.14078` | v1 (2026-11-10) | C1, C2, C3 | 全文 | `2611.14078.txt` |
| 35 | N. Nguyen-Trung, I. Necoara, Q. Tran-Dinh (Distributed FFP) | `arXiv:2609.14953` | v1 (2026-09-14) | C1, C2, C3 | 全文 | `2609.14953.txt` |
| 36 | Q. Tran-Dinh, Y. Luo (RCOG / ARCOG / AcFedDR) | `arXiv:2301.03113`; MOR | v5 (2025-06-11) | C1, C2, C3 | 全文 | `2301.03113.txt` |
| 37 | Y. Ji, G. Lan, J. Zhu (Accumulative Regularization + SOE) | `arXiv:2609.04188` | v2 (2026-09-17) | C1, C2, C4 | 全文 | `2609.04188.txt` |
| 38 | D. Vankov, A. Nedić, L. Sankar (Generalized smooth SVI a.s.) | `arXiv:2410.12334`; TMLR 2025 | v2 (2025-10-01) | C2, C3, C4 | 全文 | `2410.12334.txt` |
| 39 | A. Chakraborty, A. Nedić (Popov Mirror-Prox for VIs) | `arXiv:2507.23395` | v2 (2025-10-18) | C1, C2 | 全文 | `2507.23395.txt` |
| 40 | Z.-b. Wang, Z.-c. Zhang (Single-loop Bregman VR finite-sum VI) | `arXiv:2511.16007` | v1 (2025-11-20) | C1, C2, C4 | 全文 | `2511.16007.txt` |
| 41 | X. Qu, W. Bian, X. Chen (Anderson-accelerated SEG) | `arXiv:2605.25837` | v2 (2026-05-26) | C1, C2, C3, C4 | 全文 | `2605.25837.txt` |
| 42 | A. Chakraborty, A. Rodomanov, S. U. Stich, A. Nedić (Universal EG for SVI) | `arXiv:2611.29407`; ICLR 2027 `jpvGkZB40s` | v1 (2026-11-22) | C1, C2 | 全文 | `2611.29407.txt` |
| 43 | K. Oikonomidis, J. Quan, M. Schuurmans, P. Patrinos (SEG beyond Lipschitz) | `arXiv:2611.27771`; ICLR 2027 `9euH4aDEsO` | v1 (2026-11-20) | C1, C2, C3 | 全文 | `2611.27771.txt` |
| 44 | P. L. Combettes, J. I. Madariaga (Abstract stochastic scheme for MI) | `arXiv:2512.03023` | v3 (2026-10-01) | C1, C3 | 全文 | `2512.03023.txt` |
| 45 | S. Ito, T. Tsuchiya, K. Ariu, K. Abe (RG / ROG last-iterate SVI) | ICML 2026, PMLR 306 | Published 2026 | C1, C2, C5 | 全文 | `Ito_ICML2026.txt` |
| 46 | G. Molodtsov et al. (ExtraPAGE) | UAI 2025, PMLR 244:3093–3122 | Published 2025 | C1, C2, C4 | 全文 | `Molodtsov_UAI2025.txt` |
| 47 | K. Huang, N. Wang, S. Zhang (SAVREP-m / SAVREP finite-sum HVI) | `arXiv:2211.03269`; SIOPT 2026 | v2 (2025-09-11) | C1, C2, C4 | 全文 | `Huang_Wang_Zhang_SIOPT2026.txt` |
| 48 | N. Pischke, T. Powell (Generalised stochastic Halpern-Mann) | `arXiv:2411.04845`; JOTA 2026 | v3 (2025-12-18) | C1, C2, C4 | 全文 | `Pischke_Powell_JOTA2026.txt` |
| 49 | H. Cai, S. A. Alghunaim, A. H. Sayed (HCMM-1/2 bias-corrected momentum) | `arXiv:2406.13041`; IEEE TAC 2026 | v3 (2026-06-22) | C1, C4 | 全文 | `Cai_Sayed_TAC2026.txt` |
| 50 | S. Bai, A. A. Khan, C. Tammer, A. Zălinescu (Multivalued VI SA) | *J. Nonlinear Var. Anal.* 11(1):45–75; `DOI:10.23952/jnva.11.2027.1.04` | Published online 2026-11-10 | C1, C2, C3 | 全文 | `JNVA2027.txt` |
| 51 | H. Iiduka (Mini-Batch SKM) | `arXiv:2604.06909` | v1 (2026-04-08) | C1, C2, C3, C4 | 全文 | `2604.06909.txt` |
| 52 | A. Alacaoglu, D. Kim, S. J. Wright (Inexact FP Halpern/KM for min-max) | `arXiv:2402.05071`; ICML 2024 | v3 (2026-09-26) | C1, C2, C4 | 全文 | `2402.05071.txt` |

### 1.2 已知全文种子与近似结果的版本及引用核查表（不重复摘录）

| 文献 | arXiv / DOI | 2026-12-01 最新版本与状态 | 2023–2026 关键后续与引用者核查结果 |
|---|---|---|---|
| Fast OGDA (Boţ–Csetnek–Nguyen) | `arXiv:2203.10947`; `DOI:10.1007/s10208-023-09636-5` | FoCM 2025（OpenAlex `W4389120390`, 71 次引用） | 全部随机化相关引用者均已纳入表 1.1（如 `VFOSA`, `VAPEG`, `2603.15576`, `2506.07290`, `Bot_Schindler_EECT2025`） |
| Fast RFB (Boţ–Nguyen–Zong) | `DOI:10.1007/s10915-025-03103-9` | JSC 2025（OpenAlex `W4415782027`, 8 次引用） | 2025–2026 全部 8 篇引用者均为确定性/非精确方法（含 `2611.36293`, `2610.39133`） |
| Fast FB (Boţ–Nguyen–Zong) | `DOI:10.1007/s00211-026-01564-0` | Numer. Math. 2026（OpenAlex `W4390048660`, 7 次引用） | 2025–2026 全部 7 篇引用者均为确定性或 weak-MVI 文献（含 `2604.12235`） |
| Fast KM (Boţ–Nguyen) | `DOI:10.1137/22M1504305` | SINUM 2023（OpenAlex `W4388865538`, 51 次引用） | 随机化引用者 `VR-FKM (2406.02413)`, `AFP (2512.13547)`, `OMS (2611.00334)`, `Yang et al. (2609.28543)` 均已覆核 |
| VAPEG (Tran-Dinh–Nguyen-Trung) | `arXiv:2508.16791` | 仍为 v2 (2026-09-09)（OpenAlex `W7077887458`, 5 次引用） | 5 篇引用者为 `2603.15576`, `2609.08380`, `2610.05038`, `2611.00334`, 博士论文 `2512.12235` |
| VR-FKM (Tran-Dinh) | `arXiv:2406.02413`; `DOI:10.1287/moor.2025.1067` | v4 (2026-09-09)，已于 2026-11-02 正式发表于 MOR | 6 次引用，相关后续 `2512.13547`, `2611.00334` 已读全文 |
| Lee–Kim | `arXiv:2609.35631`; ICLR 2027 `Z8yG3Eiysv` | 仍为 v1 (2026-09-28)（OpenAlex `W7214791645`, 1 次引用） | 唯一引用者 `2611.13872`（LongTails Table 75）已读全文（表 1.1 #24） |
| Yoon–Loizou S-Dual-OHM | `arXiv:2608.12043` | 仍为 v1 (2026-08-12)，NeurIPS 2026（OpenAlex `W7202358158`, 6 次引用） | 6 篇引用者为 `2609.26581`, `2609.09524`, `2609.36033`, `2609.35631`, `2610.05038`, `2610.26484`（相关者均已读全文） |
| Yoon–Loizou Dual-Anchor | `arXiv:2609.36033`; ICLR 2027 `rDMS8TZJKo` | 仍为 v1 (2026-09-28)（OpenAlex `W7214905250`, 2 次引用） | 2 篇引用者 `2611.13872`（#24）与 `2610.26484`（#14）均已读全文；同组姐妹稿 `2608.06182`（#11）已读全文 |
| Attouch–Fadili–Kungurtsev | JOTA 2026, 209:5（OpenAlex `W7135396436`） | 已发表（OpenAlex 2025–2026 记录 2–4 次引用） | 同组后续 `2509.19561`（S-IGAHD, #25）已读全文 |
| Boţ–Schindler | `arXiv:2510.02951`; DCDS 2026, 51:439–474 | 已发表（OpenAlex `W7128297170`, 3 次引用） | 引用者 `2512.15392v2`（#32）已读全文，`2605.06129` 与 `2603.23708` 记入表 1.3；同组前期 `2404.17986`（#33）已读全文 |
| OMS 稿 (Nguyen-Trung–Necoara–Tran-Dinh) | `arXiv:2611.00334` | 仍为 v1 (2026-10-30)（OpenAlex `W7224925351`, 0 次引用） | 尚无新版本或引用者 |
| Yang–Jiang–Chi–Cutkosky–Xiao (siKM) | `arXiv:2609.28543` | 仍为 v1 (2026-09-22) | 无新版本 |

### 1.3 摘要级、未核实与已撤稿候选文献

| 文献 | arXiv / DOI / OpenReview ID | 版本与日期 | 可能相关声明 | 核对级别 | 备注与摘要关键事实 |
|---|---|---|---|---|---|
| Y. Jeong, T. Otsuka — *Breaking the Stochasticity Barrier: An Adaptive Variance-Reduced Method for Variational Inequalities* | `arXiv:2601.23034` | v2 已撤稿 (2026-10-17) | C1, C2 | 已撤稿 | arXiv PDF 返回 404；作者撤稿说明："generated mostly by AI, hence has low reliability, which may also be a hallucination" |
| C. Izuchukwu, T. O. Alakoya, S. Moutari, L.-C. Zeng — *Inertial Stochastic Reflected Forward Backward Method with Applications to Traffic Equilibrium Problems* | `DOI:10.1007/s10957-025-02779-1` | JOTA 2025 | C1, C3, C4 | 未核实 | Springer 闭源且机构库 PDF 返回 HTTP 403，无法读取全文 |
| J. Zheng, Y. Shehu, Y. Yao — *A Single-Projection Inertial Method with Explicit Safeguard for Stochastic Variational Inequalities* | `DOI:10.1007/s10915-026-03498-z` | JSC 2026 | C1, C3 | 未核实 | Springer 闭源，无开放获取 PDF |
| L. O. Jolaoso, Y. Shehu, Y. Yao — *Stochastic inertial projection-extrapolation method: A damped approach with applications* | `DOI:10.1016/j.cam.2026.118109` | JCAM 2026 | C1, C3 | 未核实 | Elsevier 闭源，无开放获取 PDF |
| Anonymous (ICLR 2027) — *An Implementable Halpern-Accelerated Proximal Point Method with Sharp Residual Rates* | `OpenReview:zwhzLa58ra` | ICLR 2027 投稿 | C1, C2, C4, C5 | 摘要 | OpenReview PDF 返回 HTTP 403 且无 arXiv；摘要给出非精确 resolvent 误差 $\lVert e_k \rVert = O(k^{-p})$ 下保持 $O(k^{-1})$ 残差率的精确阈值 $p = 3/2$（$\rho \in (0,2)$ ）与匹配下界构造 |
| Anonymous (ICLR 2027) — *Simultaneously Perturbed Optimistic Gradient Methods for Payoff-Based Learning in Games* | `OpenReview:QDUaKjgjjm` | ICLR 2027 投稿 | C1, C2, C3 | 摘要 | OpenReview PDF 返回 HTTP 403 且无 arXiv；摘要为双时间尺度 payoff-based SPOG，无约束单调博弈概率 1 收敛，强单调博弈速率 $\tilde{O}(n^{-2/3})$ |
| Anonymous (ICLR 2027) — *One Edge Is Enough: Error-Preserving Repair for Stochastic Fixed-Point Iteration* | `OpenReview:Ia65FpEXaU` | ICLR 2027 投稿 | C1, C2 | 摘要 | OpenReview PDF 返回 HTTP 403 且无 arXiv；摘要为 $\ell_\infty$ 立方体非扩张映射的 one-edge clipping repair Halpern 迭代 |
| Anonymous (ICLR 2027) — *Exact Parameter Regions for Generalized Optimistic Gradient Methods* | `OpenReview:pbulzmK1P4` | ICLR 2027 投稿 | C1, C2, C3 | 摘要 | 确定性单调/weak-Minty GOGD 精确参数域、弱收敛与 co-hypomonotone 子域 last-iterate $o(1/N)$ |
| Anonymous (ICLR 2027) — *MA$^4$EG: Moving-Anchor Adaptive-Adaptive Accelerated Extra Gradient Method* | `OpenReview:CtI4b39ESR` | ICLR 2027 投稿 | C1, C2 | 摘要 | 确定性光滑凸-凹极小极大自适应移动锚定外梯度，$O(1/k^2)$ last-iterate |
| Anonymous (ICLR 2027) — *Ordering as Control: Faster, Single-Call, and Bias-Cancelling Stochastic Extragradient* | `OpenReview:xvxxAUbFJS` | ICLR 2027 投稿 | C1 | 摘要 | 强单调有限和 VI 中常步长 SEG 的样本排列控制（herding/order control） |
| N. Pischke, T. Powell — *Convergence guarantees for stochastic algorithms solving non-unique problems in metric spaces* | `arXiv:2605.06129` | v1 (2026-05-07) | C2, C3 | 摘要 | 引用 Boţ–Schindler DCDS 2026；抽象度量空间随机 quasi-Fejér 序列在抽象随机正则性下的期望与定量 a.s. 速率 |
| A. Fazla, E. C. Kaya, A. Upadhyay, A. Hashemi — *Lower Bounds and Proximally Anchored SGD for Non-Convex Minimization Under Unbounded Variance* | `arXiv:2604.16620`; ICLR 2027 `ewzYQinhGA` | v1 (2026-04-17) | C1, C4, C5 | 摘要 | BG-0 无界方差下非凸极小化（非单调算子）的 $\Omega(\varepsilon^{-6})/\Omega(\varepsilon^{-4})$ 下界与 Halpern 锚定 PASTA 算法 |
| J. Li, D. Sun, H. Wang, L. Zhang, W. Zhao — *Accelerated Reflected Splitting with Degenerate Preconditioning for Monotone Inclusions* | `arXiv:2611.36293` | v1 (2026-11-26) | C1, C2 | 摘要 | 引用 Fast RFB JSC 2025；确定性 Halpern 加速反射分裂 SHARP，自然残差 $O(1/k)$ |
| H.-l. Li, Y.-b. Xiao — *Tikhonov-Regularized Dynamics and Inexact Algorithms for Nonlinear Saddle-Point Problems* | `arXiv:2610.39133` | v1 (2026-10-29) | C1, C2, C3 | 摘要 | 引用 Fast RFB JSC 2025；确定性/非精确二阶 Tikhonov 原始-对偶动力系统 |
| T. Yoon, S. Choudhury, E. Greenberg, N. Loizou — *Polyak-Type Extragradient Methods for Monotone Root-Finding Problems* | `arXiv:2609.26581` | v1 (2026-09) | C1, C2 | 摘要 | 引用 Yoon–Loizou `2608.12043`；确定性/自适应 Polyak 步长外梯度 |
| S. Choudhury — *Next-Generation Iterative Algorithms for Large-Scale Min-Max Optimization: Design and Analysis* | `arXiv:2512.12235` | 2025-12 | C1 | 摘要 | 引用 VAPEG 的博士学位论文综述 |
| Q. Tran-Dinh, N. Nguyen-Trung — *Revisiting extragradient-type methods: part 2* | `DOI:10.1007/s10589-026-00851-8` | COAP 2026 (2026-11-14) | C1 | 摘要 | Tran-Dinh 组 2026-11 正式发表的确定性外梯度类方法 |
| Q. Tran-Dinh, P. N. Anh, H. M. Tien — *Provable Parameter-Free Fixed-Point Algorithms with Linear Convergence Rates* | `arXiv:2608.09022` | 2026-10-08 修订 | C1 | 摘要 | Tran-Dinh 组确定性压缩不动点线性收敛算法 |

---

## 二、全文证据表（逐字摘录，共 52 篇）

### [1] `VFOSA_JMLR2025.txt` — VFOSA: Variance-Reduced Fast Operator Splitting Algorithms for Generalized Equations

- **Title**: VFOSA: Variance-Reduced Fast Operator Splitting Algorithms for Generalized Equations
- **Authors**: Quoc Tran-Dinh
- **arXiv / DOI / Version / Date**: *Journal of Machine Learning Research* 26 (2025) 1–68（Submitted 3/25; Revised 8/25; Published 11/25；全文共 68 页，文本内未印 arXiv 号或 DOI）
- **可能相关声明**: C1, C2, C3, C4

#### 1. 算法的迭代式

- **Algorithm 1 (`VFOSA+`, Section 4, p. 16)**：输入 $x^0 \in \operatorname{dom}(\Phi)$ ，设 $\nu := \mu/2$ ， $r := 2 + 1/\mu$ ， $z^0 := x^0$ 。每步构造满足 Definition 4 的估计量 $\widetilde{F}^k$ ，令 $t_k := \mu(k+r)$ 、 $\eta_k := \frac{2\beta(t_k - 1)}{t_k - \nu}$ ，更新：

$$
y^k := \frac{t_k - 1}{t_k} x^k + \frac{1}{t_k} z^k, \qquad w^k := J_{\lambda T}(x^k - \lambda \widetilde{F}^k),
$$

$$
x^{k+1} := y^k - \frac{\eta_k}{\lambda}(x^k - w^k), \qquad z^{k+1} := z^k + \nu(x^{k+1} - y^k). \qquad \text{(Algorithm 1, p. 16)}
$$

- **Algorithm 2 (`VFOSA-`, Section 5.1, p. 24)**：用 backward-forward 映射 $\widetilde{S}_\lambda^k := \widetilde{F}^k + \frac{1}{\lambda}(u^k - x^k)$ （eq. (45), p. 24），每步计算影子迭代 $x^k := J_{\lambda T} u^k$ 与估计量 $\widetilde{F}^k$ ，更新：

$$
v^k := \frac{t_k - 1}{t_k} u^k + \frac{1}{t_k} s^k, \qquad u^{k+1} := v^k - \frac{\eta_k}{\lambda}(u^k - x^k) - \eta_k \widetilde{F}^k, \qquad s^{k+1} := s^k + \nu(u^{k+1} - v^k). \qquad \text{(Algorithm 2, p. 24)}
$$

#### 2. 对算子的假设

- **问题形式 `(GE)`（p. 2）**：Find $x^\star \in \mathbb{R}^p$ such that $0 \in \Phi x^\star := F x^\star + T x^\star$ 。
- **Assumption 1.1（p. 2）**：解集非空；$T : \mathbb{R}^p \rightrightarrows \mathbb{R}^p$ 为 maximally $\rho$-co-hypomonotone。
- **Assumption 1.2（p. 3，eqs. (1)–(2)）原文**：

> "(F) [The finite-sum setting] For the finite-sum setting (F), $F$ is $\frac{1}{L}$-average co-coercive, i.e., for all $x, y \in \operatorname{cl}(\operatorname{dom}(F))$, there exists $L \gt 0$ such that"

$$
\langle F x - F y, x - y \rangle \ge \frac{1}{n L} \sum_{i=1}^n \lVert F_i x - F_i y \rVert^2. \qquad \text{(eq. (1), p. 3)}
$$

> "(E) [The expectation setting] For the expectation setting (E), $F$ is $\frac{1}{L}$-co-coercive in expectation, i.e., for all $x, y \in \operatorname{cl}(\operatorname{dom}(F))$, there exists $L \gt 0$ such that:"

$$
\langle F x - F y, x - y \rangle = \langle \mathbb{E}_\xi [F(x,\xi) - F(y,\xi)], x - y \rangle \ge \frac{1}{L} \mathbb{E}_\xi [\lVert F(x,\xi) - F(y,\xi) \rVert^2]. \qquad \text{(eq. (2), p. 3)}
$$

#### 3. 对噪声和查询方式的假设

- **无偏与方差有界（p. 2，eq. (E) 与 Assumption 1.1(ii)）**：$F x = \mathbb{E}_\xi[F(x,\xi)]$ ，且 $\mathbb{E}_\xi[\lVert F(x,\xi) - F x \rVert^2] \le \sigma^2$ 。
- **Definition 4（p. 12，eq. (12)）原文**：

> "We say that $\widetilde{F}^k$ satisfies a $\mathrm{VR}(\Delta_k; \kappa_k, \Theta_k, \sigma_k)$ (variance-reduction) property if there exist three parameters $\kappa_k \in (0,1]$, $\Theta_k \ge 0$, and $\sigma_k \ge 0$, and a random variable $\Delta_k \ge 0$ such that"

$$
\mathbb{E}[\lVert \widetilde{F}^k - F x^k \rVert^2 \mid \mathcal{F}_k] \le \mathbb{E}[\Delta_k \mid \mathcal{F}_k], \qquad \mathbb{E}[\Delta_k \mid \mathcal{F}_k] \le (1 - \kappa_k)\Delta_{k-1} + \Theta_k \bar{E}_k + \sigma_k^2 \qquad \text{(eq. (12), p. 12)}
$$

其中 $\bar{E}_k := \mathbb{E}_\xi[\lVert F(x^k, \xi) - F(x^{k-1}, \xi) \rVert^2]$ 。
- **是否使用 same-sample**：**是**。具体估计量包括 `(L-SVRG)`、`(L-SARAH)`（p. 14）与 `(HSGD)`（§3.2.4, pp. 14–15，原文指出当 $\bar{F} x^k = F(x^k, S_k)$ 时退化为 STORM 估计量），均对同一样本 $S_k$ 计算差分 $F(x^k, S_k) - F(x^{k-1}, S_k)$ 。
- **Batch 是否增长及精确增长率**：
  - **a.s. 收敛情形（Theorem 14 与 Remark 15，p. 20）**：要求 $B_\infty = \frac{\mu^2 \Lambda}{\beta} \sum_{k=0}^\infty \frac{(k+r-1)(k+r-2)\sigma_k^2}{\Theta_k} \lt +\infty$ （eq. (38)）。Remark 15（p. 20）原文：`"If Θ_k := Θ > 0 is fixed for all k ≥ 0, then a sufficient condition for B_∞ < +∞ is either σ_k = 0 or σ_k^2 = O(σ^2 / k^{3+ω}) for any ω > 0"`（使用 SVRG/SARAH 时对应 mega-batch 增长 $n_k = O(k^{3+\omega})$ ）。
  - **期望复杂度情形（Corollaries 22–24，pp. 22–23）**：采用依赖目标精度 $\epsilon$ 的固定批次（如 Corollary 23 L-SARAH p. 23 取 $b_k = c_b$ 、 $n_k = c_n/\epsilon^3$ ；Corollary 24 HSGD p. 23 取固定 $b_k = c_b/\epsilon$ 、 $\hat{b}_k = \hat{c}_b/\epsilon^2$ 、 $\theta = \epsilon$ ）。

#### 4. 主定理的结论句

- **Theorem 14（p. 20，eqs. (42)–(44)）原文**：

> "Theorem 14 Under the same conditions and settings as in Theorem 12, and assuming that (38) holds, $0 \lt \beta \lt \frac{(2-\mu)\bar{\beta}}{2+\mu}$, and there exist $\Theta \gt 0$ and $\Gamma \gt 0$ such that $\Gamma_k \ge \Gamma$, $\Theta_k \ge \Theta$, and $\Gamma_k \Theta_k \le \Lambda$ (42), we have"

$$
\sum_{k=0}^\infty (k+1)\lVert G_\lambda x^k \rVert^2 \lt +\infty, \qquad \sum_{k=0}^\infty (k+1)^2 \lVert \widetilde{F}^k - F x^k \rVert^2 \lt +\infty, \qquad \sum_{k=0}^\infty (k+1)\lVert x^{k+1} - x^k \rVert^2 \lt +\infty \quad \text{a.s.} \qquad \text{(eq. (43), p. 20)}
$$

> "The following almost sure limits also hold (showing $o(1/k^2)$ almost sure convergence rates):"

$$
\lim_{k\to\infty} k^2 \lVert G_\lambda x^k \rVert^2 = 0, \qquad \lim_{k\to\infty} k^2 \lVert x^{k+1} - x^k \rVert^2 = 0. \qquad \text{(eq. (44), p. 20)}
$$

> "Moreover, both $\{x^k\}$ and $\{z^k\}$ almost surely converge to a $\operatorname{zer}(\Phi)$-valued random variable $x^\star$ as a solution of (GE)."

- **期望复杂度推论（Corollary 23, p. 23；Corollary 24, p. 23）**：给定 $\epsilon \gt 0$ ，达到 $\mathbb{E}[\lVert G_\lambda x^K \rVert^2] \le \epsilon^2$ 的期望 oracle 次数为 $\tilde{O}(\epsilon^{-3})$ ；Algorithm 2 (`VFOSA-`) 在 Theorem 25（p. 24）及推论中给出同类结论。
- **性质标注**：期望 + almost-sure；last iterate（$x^k$）；含迭代点 a.s. 收敛；无下界。

---

### [2] `2512.13547.txt` — A Class of Accelerated Fixed-Point-Based Methods with Delayed Inexact Oracles

- **Title**: A Class of Accelerated Fixed-Point-Based Methods with Delayed Inexact Oracles
- **Authors**: Nghia Nguyen-Trung, Quoc Tran-Dinh
- **arXiv / DOI / Version / Date**: `arXiv:2512.13547v1`（15 Dec 2025，报告号 `STOR12_2025f-UNC-Chapel Hill`，全文 39 页）
- **可能相关声明**: C1, C2, C3, C4

#### 1. 算法的迭代式

- **Scheme `(AFP)`（Section 3, p. 7）**：每步计算 $G y^k$ 的延迟非精确估计量 $\widetilde{G}^k$ ，更新：

$$
x^{k+1} := y^k - \eta_k \widetilde{G}^k, \qquad z^{k+1} := z^k + \frac{\gamma_k}{s}(x^{k+1} - y^k), \qquad y^{k+1} := \frac{t_k - s}{t_k} x^{k+1} + \frac{s}{t_k} z^{k+1}. \qquad \text{((AFP), p. 7)}
$$

#### 2. 对算子的假设

- **问题形式 `(CE)`（p. 2）**：Find $x^\star \in \mathbb{R}^p$ such that $G x^\star = 0$ （对应非扩张不动点 $G = I - F$ ）。
- **Assumption 1（p. 2，eq. (1)）原文**：

> "(i) It has a solution, i.e., $\operatorname{zer}(\Phi) := \{x \in \mathbb{R}^p \mid G x^\star = 0\} \neq \emptyset$. (ii) There exist $\beta, \bar{\beta} \in [0, +\infty)$ and a nonnegative function $D : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}_+$ satisfying $D(x, x) = 0$ for all $x \in \mathbb{R}^p$ such that"

$$
\langle G x - G y, x - y \rangle \ge \beta \lVert G x - G y \rVert^2 + \bar{\beta} D(x, y), \qquad \forall x, y \in \mathbb{R}^p. \qquad \text{(eq. (1), p. 2)}
$$

#### 3. 对噪声和查询方式的假设

- **延迟随机 mini-batch 设定（Section 4.2, p. 21，eqs. (42)–(43)）原文**：假设存在无偏有界方差（$\sigma^2$）随机 oracle $G(\cdot, \xi)$ （Assumption 2），由历史延迟点 $y^{k - \tau_k}$ 构造 $\widetilde{G}^k$ 满足：

$$
\mathbb{E}_\xi[\lVert \widetilde{G}^k - G y^{k-\tau_k} \rVert^2] \le \frac{\hat{\delta}_k}{t_k(t_k - s)}, \qquad \widetilde{G}^k := \frac{1}{b_k} \sum_{\xi_k \in \mathcal{B}_k} G(y^{k-\tau_k}, \xi_k). \qquad \text{(eqs. (42)–(43), p. 21)}
$$

- **是否使用 same-sample**：在延迟 mini-batch 例（eq. (43), p. 21）中为 **否**（独立 mini-batch）；Section 4.3 异步有限和 VR 情形使用分量采样差分。
- **Batch 是否增长及精确增长率**：**是**。p. 21 原文：`"If we choose δ̂_k := σ^2 / (k+r)^{1+ω}, then to guarantee (42), we need to impose σ^2 / b_k ≤ σ^2 / ((k+r)^{1+ω} t_k(t_k - s)), leading to an increasing batch-size update b_k ≥ (k+r)^{1+ω} t_k(t_k - s)."` 因 $t_k \asymp k$ ，故 $b_k \asymp k^{3+\omega}$ 。

#### 4. 主定理的结论句

- **Theorem 2（p. 15，eqs. (31)–(32)）原文**：

> "Theorem 2 Under the same conditions and settings as in Theorem 1, if additionally $S_\infty := \sum_{k=0}^\infty \delta_k \lt +\infty$, then the following summability bounds hold almost surely:"

$$
\sum_{k=0}^\infty (k + \tau)\lVert G y^k \rVert^2 \lt +\infty \quad \text{and} \quad \sum_{k=0}^\infty (k + \tau)\lVert x^{k+1} - x^k \rVert^2 \lt +\infty. \qquad \text{(eq. (31), p. 15)}
$$

> "Moreover, we also have the following almost sure limits (i.e., $o(1/k^2)$-almost sure rates):"

$$
\lim_{k\to\infty} (k + \tau)^2 \lVert G y^k \rVert^2 = 0 \quad \text{and} \quad \lim_{k\to\infty} (k + \tau)^2 \lVert x^{k+1} - x^k \rVert^2 = 0. \qquad \text{(eq. (32), p. 15)}
$$

> "Finally, the iterate sequences $\{x^k\}$, $\{y^k\}$, and $\{z^k\}$ converge almost surely to a $\operatorname{zer}(G)$-valued random variable $x^\star$, a solution to (CE)."

- **危险情形 2 记录（Remark 4, p. 18）原文**：

> "Remark 4 [Extension to generalized equations] We can apply our scheme (AFP) to solve the following generalized equation (known as inclusion): Find $x^\star \in \mathbb{R}^p$ such that: $0 \in G x^\star + T x^\star$ (GE), where $G$ is defined as in (CE), while $T : \mathbb{R}^p \rightrightarrows \mathbb{R}^p$ is a possibly multivalued mapping that is $\rho$-co-hypomonotone."（注：此处 $G$ 明确限定为满足 `(CE)` 即 Assumption 1 的 co-coercive 算子，经 FBS/BFS 等价改写为不动点问题。）

- **性质标注**：期望（Theorem 1 / Corollary 2）+ almost-sure（Theorem 2）；last iterate（$y^k$）；含迭代点 a.s. 收敛；无下界。

---

### [3] `2609.15257.txt` — Improving the Last-Iterate Guarantees of Anytime Algorithms for Stochastic Monotone Variational Inequalities

- **Title**: Improving the Last-Iterate Guarantees of Anytime Algorithms for Stochastic Monotone Variational Inequalities
- **Authors**: Jun-Hyun Kim, Ahmet Alacaoglu
- **arXiv / DOI / Version / Date**: `arXiv:2609.15257v2`（24 Sep 2026；同步投稿 ICLR 2027 `OpenReview:1NesAJarsf`；全文 31 页）
- **可能相关声明**: C1, C2, C4

#### 1. 算法的迭代式

- **Algorithm 1 (A single-call stochastic Halpern method, p. 5)**：初值 $z_0 \in \operatorname{dom} r$ ， $a \ge 2$ ， $H^2 = L^2 + 2 B^2$ ， $\beta_t = \frac{a}{t+a}$ ， $\eta_t = \frac{1}{H(t+a)^{3/4}}$ ：

$$
z_{t+1} = \operatorname{prox}_{\eta_t r}\left((1 - \beta_t) z_t + \beta_t z_0 - \eta_t \widetilde{G}(z_t)\right). \qquad \text{(Algorithm 1, p. 5)}
$$

- **Algorithm 2 (A STORM proximal Halpern method, p. 7)**：初值 $z_0 \in \operatorname{dom} r$ ， $H = \max\{2L, 4\sqrt{1024 \Lambda^2 + 4 + 16 B^2}\}$ ， $\alpha_t = \beta_t = \frac{1}{t+1}$ ， $\eta_t = \frac{1}{H \sqrt{t+1}}$ ， $v_0 = \widetilde{G}(z_0, \xi_0)$ ， $z_1 = \operatorname{prox}_{\eta_0 r}(z_0 - \eta_0 v_0)$ ；对 $t \ge 1$ 抽单样本 $\xi_t$ 得 $\widetilde{G}(z_t, \xi_t)$ 与 $\widetilde{G}(z_{t-1}, \xi_t)$ ：

$$
v_t = \widetilde{G}(z_t, \xi_t) + (1 - \alpha_t)\left(v_{t-1} - \widetilde{G}(z_{t-1}, \xi_t)\right),
$$

$$
z_{t+1} = \operatorname{prox}_{\eta_t r}\left((1 - \beta_t) z_t + \beta_t z_0 - \eta_t v_t\right). \qquad \text{(Algorithm 2, p. 7)}
$$

#### 2. 对算子的假设

- **Assumption 1.1（p. 4）原文**：

> "The function $r : \mathbb{R}^d \to \mathbb{R} \cup \{+\infty\}$ is proper, closed, and convex. The operator $G : \mathbb{R}^d \to \mathbb{R}^d$ is monotone and $L$-Lipschitz, and the set of solutions to (1.1) is nonempty."

#### 3. 对噪声和查询方式的假设

- **Assumption 1.2（p. 4，Blum–Gladyshev 方差，用于 Algorithm 1）原文**：

$$
\mathbb{E}_t[\widetilde{G}(z_t, \xi_t)] = G(z_t) \quad \text{and} \quad \mathbb{E}_t[\lVert \widetilde{G}(z_t, \xi_t) - G(z_t) \rVert^2] \le B^2 \lVert z_t - z_0 \rVert^2 + \sigma^2. \qquad \text{(Assumption 1.2, p. 4)}
$$

- **Assumption 3.1（p. 7，均方光滑两点 oracle，用于 Algorithm 2）原文**：

> "For some $\xi$, we can obtain the multi-point oracle $\widetilde{G}(x, \xi)$ and $\widetilde{G}(y, \xi)$. Let $G$ be Lipschitz in mean square-sense, that is:"

$$
\mathbb{E}_\xi[\lVert \widetilde{G}(x, \xi) - \widetilde{G}(y, \xi) \rVert^2] \le \Lambda^2 \lVert x - y \rVert^2. \qquad \text{(Assumption 3.1, p. 7)}
$$

> "Let also $\mathbb{E}[\lVert \widetilde{G}(z_0, \xi) \rVert^2] \lt +\infty$."

- **是否使用 same-sample**：Algorithm 1 为 **否**（单点调用）；Algorithm 2 为 **是**（同一样本 $\xi_t$ 查询 $z_t$ 与 $z_{t-1}$ ）。
- **Batch 是否增长及精确增长率**：**否**。两算法均为单循环、固定样本数（Algorithm 1 每步 1 次、Algorithm 2 每步 2 次），步长递减 $\eta_t \propto t^{-3/4}$ 或 $t^{-1/2}$ 。

#### 4. 主定理的结论句

- **Theorem 2.1（Algorithm 1, p. 5）原文**：

> "Let Assumptions 1.1 and 1.2 hold. Then, for every $t \ge 1$, Algorithm 1 satisfies"

$$
\mathbb{E}\lVert G_{1/L}(z_t) \rVert \le \sqrt{\mathbb{E}\lVert G_{1/L}(z_t) \rVert^2} = O\left(\frac{(L+B)\lVert z_0 - z^\star \rVert + \sigma}{t^{1/4}}\right). \qquad \text{(Theorem 2.1, p. 5)}
$$

- **Theorem 3.2（Algorithm 2, p. 8）原文**（其中 $\operatorname{Res}(z) = \min_{s \in \partial r(z)} \lVert G(z) + s \rVert$ ）：

> "Let Assumptions 1.1 and 3.1 hold. Then, for every $t \ge 1$, Algorithm 2 satisfies"

$$
\mathbb{E}[\operatorname{Res}(z_t)] \le \frac{27 H \max\{\sigma, 4\lVert z_0 - z^\star \rVert\}}{\sqrt{t}} = O(t^{-1/2}). \qquad \text{(Theorem 3.2, p. 8)}
$$

- **性质标注**：仅期望（无 a.s.，无高概率）；last iterate（anytime 对任意 $t \ge 1$ ）；无迭代点收敛；无下界。

---

### [4] `2603.15576.txt` — Unbiased and Biased Variance-Reduced Forward-Reflected-Backward Splitting Methods for Stochastic Composite Inclusions

- **Title**: Unbiased and Biased Variance-Reduced Forward-Reflected-Backward Splitting Methods for Stochastic Composite Inclusions
- **Authors**: Quoc Tran-Dinh, Nghia Nguyen-Trung
- **arXiv / DOI / Version / Date**: `arXiv:2603.15576v2`（9 Sep 2026，报告号 `STOR.UNC.2026.P1`，全文 37 页）
- **可能相关声明**: C1, C3, C4

#### 1. 算法的迭代式

- **Scheme `(VrFRBS)`（Section 2.2, p. 7）**：固定常步长 $\eta \gt 0$ ，无 Nesterov 动量，令 $S^k := 2 G x^k - G x^{k-1}$ （eq. (7)），以无偏或有偏方差缩减估计量 $\widetilde{S}^k$ 近似 $S^k$ 并更新：

$$
x^{k+1} := J_{\eta T}(x^k - \eta \widetilde{S}^k). \qquad \text{((VrFRBS), p. 7)}
$$

有偏估计量包含 `(SARAH)`（p. 15）、`(HSGD)`（p. 16）与 `(HSVRG)`（p. 16），例如 `(HSVRG)`：

$$
\widetilde{S}^k := (1 - \omega)\left(\widetilde{S}^{k-1} + 2 G_{\mathcal{B}_k} x^k - 3 G_{\mathcal{B}_k} x^{k-1} + G_{\mathcal{B}_k} x^{k-2}\right) + \omega S_{\hat{\mathcal{B}}_k}^k. \qquad \text{((HSVRG), p. 16)}
$$

#### 2. 对算子的假设

- **Assumption 1.1（p. 2，eqs. (3)–(5)）原文**：
  - `(a)` 解集 $\operatorname{zer}(G + T) \neq \emptyset$ ；
  - `(c) (Lipschitz continuity)` 期望设定 `(E)` 下 $G$ 均方 $L$-Lipschitz：

$$
\mathbb{E}_\xi[\lVert G(x, \xi) - G(y, \xi) \rVert^2] \le L^2 \lVert x - y \rVert^2, \qquad \forall x, y \in \operatorname{dom}(G). \qquad \text{(eq. (3), p. 2)}
$$

  - `(d) (Weak Minty solution)` 存在 $\rho \ge 0$ 与 $x^\star \in \operatorname{zer}(\Phi)$ 使得 $\langle G x + v, x - x^\star \rangle \ge -\rho \lVert G x + v \rVert^2$ 对所有 $(x, v) \in \operatorname{gra}(T)$ 成立（eq. (5)，$\rho = 0$ 覆盖单调情形）。

#### 3. 对噪声和查询方式的假设

- **Assumption 1.1(b)（p. 2）**：无偏（eq. (1)）且方差有界 $\mathbb{E}_\xi[\lVert G(x,\xi) - G x \rVert^2] \le \sigma^2$ 。
- **是否使用 same-sample**：**是**。`(L-SVRG)`、`(SAGA)`、`(SARAH)`、`(HSGD)`、`(HSVRG)` 均以同一样本批次 $\mathcal{B}_k$ 对 $x^k, x^{k-1}, x^{k-2}$ 求值作差（pp. 10, 15–16）。
- **Batch 是否增长及精确增长率**：
  - **期望复杂度情形（Corollary 4.2 HSGD, p. 19）**：固定精度依赖批次 $b = \hat{b} = O(\epsilon^{-3})$ ， $\omega = O(\epsilon)$ ，总 oracle 次数 $O(\epsilon^{-5})$ 。
  - **a.s. 收敛情形（Theorems 3.1 & 4.1, pp. 11, 17）**：要求 $S_\infty := \sum_{k=0}^\infty \delta_k \lt +\infty$ （例如在 HSGD 中要求 $\sum \omega_k^2 \sigma_k^2 \lt \infty$ ）。

#### 4. 主定理的结论句

- **Theorem 3.1（无偏估计量, p. 11，eqs. (22)–(23)）与 Theorem 4.1（有偏估计量, p. 17，eqs. (37)–(38)）原文**：均匀随机抽取 $\bar{x}^K = x^{\ell_K}$ ，

$$
\mathbb{E}[\lVert G \bar{x}^K + \bar{\xi}^K \rVert^2] = \frac{1}{K+1} \sum_{k=0}^K \mathbb{E}[\lVert G x^k + \xi^k \rVert^2] \le O\left(\frac{1}{K+1} + \frac{S_K}{K+1}\right). \qquad \text{(eq. (22), p. 11; eq. (37), p. 17)}
$$

> "If additionally $S_\infty := \sum_{k=0}^\infty \delta_k \lt +\infty$, then almost surely, we have $\sum_{k=0}^\infty \lVert G x^k + \xi^k \rVert^2 \lt +\infty$ and $\lim_{k\to\infty} \lVert G x^k + \xi^k \rVert = 0$ for some $\xi^k \in T x^k$ (eq. (23), p. 11; eq. (38), p. 17). Moreover, if $\operatorname{gra}(T)$ is closed and $\operatorname{zer}_M(\Phi) = \operatorname{zer}(\Phi)$, then $\{x^k\}$ converges almost surely to a $\operatorname{zer}(\Phi)$-valued random variable $x^\star$, a solution of (CI)."

- **性质标注**：期望平均 $O(1/K)$ + 渐近 a.s. 残差趋零（无 a.s. 速率）；速率对均匀随机迭代点（非 last iterate）；含迭代点 a.s. 收敛；无下界。

---

### [5] `2406.00937.txt` — Stochastic Variance-Reduced Forward-Reflected-Backward Splitting Methods for Nonmonotone Generalized Equations

- **Title**: Stochastic Variance-Reduced Forward-Reflected-Backward Splitting Methods for Nonmonotone Generalized Equations
- **Authors**: Quoc Tran-Dinh
- **arXiv / DOI / Version / Date**: `arXiv:2406.00937v2`（29 May 2025，报告号 `UNC-STOR-06.02.2025.P1`，全文 39 页）
- **可能相关声明**: C1, C4

#### 1. 算法的迭代式

- **Scheme `(VFRBS)`（Section 4.1, p. 7，eq. (10)）**：固定 $\gamma \in (1/2, 1)$ 与常步长 $\eta \gt 0$ ，无动量，以无偏有限和方差缩减估计量 $\widetilde{S}_\gamma^k$ 更新：

$$
y^{k+1} := x^k - \frac{\eta}{\gamma} \widetilde{S}^k + \frac{2\gamma - 1}{\gamma}(y^k - x^k), \qquad x^{k+1} := J_{\gamma \eta T}(y^{k+1}). \qquad \text{(eq. (10), p. 7)}
$$

#### 2. 对算子的假设

- **Assumptions 1.1–1.4（p. 3，eq. (2)）原文**：解集非空（Ass. 1.1）；$T$ maximally monotone（Ass. 1.2）；有限和 $G(x) = \frac{1}{n}\sum_{i=1}^n G_i x$ 满足 $L$-averaged Lipschitz（Ass. 1.3, eq. (2)：$\frac{1}{n}\sum_{i=1}^n \lVert G_i x - G_i y \rVert^2 \le L^2 \lVert x - y \rVert^2$ ）；存在 $\kappa$-weak-Minty 解 $\langle G x + v, x - x^\star \rangle \ge -\kappa \lVert G x + v \rVert^2$ （Ass. 1.4）。

#### 3. 对噪声和查询方式的假设

- **有限和无偏估计量（Section 2, pp. 4–6）**：仅考虑有限和设定下的 L-SVRG 与 SAGA 估计量，无需方差上界 $\sigma^2$ 。
- **是否使用 same-sample**：**是**。同一随机小批 $\mathcal{B}_k$ 用于评估 $G_{\mathcal{B}_k} x^k$ 与 $G_{\mathcal{B}_k} x^{k-1}$ 。
- **Batch 是否增长及精确增长率**：**否**。固定小批大小 $b = \lfloor n^{2/3} \rfloor$ 与快照刷新概率 $p = n^{-1/3}$ （Corollary 3.2, p. 6）。

#### 4. 主定理的结论句

- **Theorem 3.1（无约束, p. 6）与 Theorem 4.1（复合包含, p. 7，eq. (12)）原文**：

$$
\frac{1}{K+1} \sum_{k=0}^K \mathbb{E}[\lVert G x^k + v^k \rVert^2] \le \frac{\widehat{\Theta}_1 \widehat{R}_0^2}{\eta^2 (K+1)}. \qquad \text{(eq. (12), p. 7)}
$$

对应有限和 oracle 复杂度 $O(n + n^{2/3}\epsilon^{-2})$ （p. 6）。
- **性质标注**：仅期望；平均/随机迭代点（非 last iterate）；无 a.s. 速率；无迭代点收敛；无下界。

---

### [6] `2606.21528.txt` — Accelerated and Stable Convergence with Anchored Generalized Optimistic Method

- **Title**: Accelerated and Stable Convergence with Anchored Generalized Optimistic Method
- **Authors**: Motahareh Sohrabi, Jianxin You, Simon Lacoste-Julien, Eduard Gorbunov, Gauthier Gidel
- **arXiv / DOI / Version / Date**: `arXiv:2606.21528v2`（3 Aug 2026，全文 37 页）
- **可能相关声明**: C1, C2

#### 1. 算法的迭代式

- **随机简化 GOMA（$\gamma_k = 0$，Section 5, p. 6，eq. (14)）**：在无约束 $\mathbb{R}^d$ 上，以 $\beta_k = \frac{1}{k+2}$ 、递减步长 $\eta_k = \frac{1}{L\sqrt{\kappa}(k+2)^{3/4}}$ 更新：

$$
y_k = \beta_k x_0 + (1 - \beta_k) x_k, \qquad x_{k+1} = y_k - \eta_k \widehat{G}(y_k, \xi_k). \qquad \text{(eq. (14), p. 6)}
$$

（注：完整 GOMA 含外推步 $\gamma_k \gt 0$ 仅在确定性情形 Theorem 1 p. 4 得 $O(1/k^2)$ ；随机分析退化为 $\gamma_k = 0$ 的锚定前向步 eq. (14)。）

#### 2. 对算子的假设

- **Theorem 4（p. 7, p. 29）**：$G : \mathbb{R}^d \to \mathbb{R}^d$ monotone 且 $L$-Lipschitz continuous（无约束空间）。

#### 3. 对噪声和查询方式的假设

- **Assumption 3（Section 5, pp. 5–6）**：无偏随机 oracle $\widehat{G}(x, \xi)$ 满足状态依赖二阶矩界 $\mathbb{E}[\lVert \widehat{G}(x,\xi) \rVert^2] \le \sigma^2 + \kappa \lVert G(x) \rVert^2$ （$\kappa \ge 1$ ，Table 1 p. 7 注明）。
- **是否使用 same-sample**：**否**（single-call，每步 1 次调用）。
- **Batch 是否增长及精确增长率**：**否**（固定单样本，无方差缩减，无 batch 增长）。

#### 4. 主定理的结论句

- **Theorem 4（p. 7；完整陈述与证明见 Appendix B.4, p. 29）原文**：

> "Theorem 4. Let $G : \mathbb{R}^d \to \mathbb{R}^d$ be monotone and $L$-Lipschitz and $\widehat{G}(x, \xi)$ be a stochastic oracle following Assumption 3. Then for the updates described in (14) with $\beta_k = \frac{1}{k+2}$ and $\eta_k = \frac{1}{L\sqrt{\kappa}(k+2)^{3/4}}$, we have for all $N \ge 0$,"

$$
\mathbb{E}\lVert G(x_N) \rVert^2 \le \frac{1570 L^2 \kappa \lVert x_0 - x^\star \rVert^2}{\sqrt{N+1}} + \frac{8 \sigma^2}{\kappa \sqrt{N+1}}. \qquad \text{(Theorem 4, p. 29)}
$$

- **性质标注**：仅期望（第 2、5 页出现的 `almost sure` 均为引用 Hsieh et al. 2020 的背景陈述，非本文定理）；last iterate；无迭代点收敛；无下界。

---

### [7] `2602.05531.txt` — Solving Stochastic Variational Inequalities without the Bounded Variance Assumption

- **Title**: Solving Stochastic Variational Inequalities without the Bounded Variance Assumption
- **Authors**: Ahmet Alacaoglu, Jun-Hyun Kim
- **arXiv / DOI / Version / Date**: `arXiv:2602.05531v1`（5 Feb 2026，全文 32 页）
- **可能相关声明**: C1, C4

#### 1. 算法的迭代式

- **Algorithm 4 (Variance reduced FBF with Halpern anchoring, Section 4, p. 9)**：单循环算法，结合 Halpern anchoring、Tseng FBF 与 STORM 方差缩减，每步调用 3 次随机算子：

$$
\bar{z}_k = \beta_k z_0 + (1 - \beta_k) z_k, \qquad z_{k+1/2} = \operatorname{prox}_{\gamma_k r}(\bar{z}_k - \gamma_k g_k),
$$

$$
z_{k+1} = \bar{z}_k - \tau_k\left(\bar{z}_k - z_{k+1/2} - \gamma_k g_k + \gamma_k \widetilde{G}(z_{k+1/2}, \xi_{k+1/2})\right),
$$

$$
g_{k+1} = \widetilde{G}(z_{k+1}, \xi_{k+1}) + (1 - \alpha_k)\left(g_k - \widetilde{G}(z_k, \xi_{k+1})\right). \qquad \text{(Algorithm 4, p. 9)}
$$

（注：Section 2 eq. (2.1) p. 6 亦给出递增小批随机 FBF，无动量/锚定；Section 3 Algorithms 1–3 为多循环 MLMC-FBF。）

#### 2. 对算子的假设

- **Assumption 1.1（p. 3，eq. (wMVI)）**：$G$ 为 $L$-Lipschitz；$r$ 正常闭凸；满足 $\rho$-weak Minty VI（$\langle u, x - x^\star \rangle \ge -\rho \lVert u \rVert^2$ ，对所有 $(x, u) \in \operatorname{gra}(G + \partial r)$ ，$\rho = 0$ 覆盖单调情形）。

#### 3. 对噪声和查询方式的假设

- **Assumption 1.3（p. 3，Blum–Gladyshev 方差）**：无偏且方差允许随 $\lVert z - z_0 \rVert^2$ 二次增长：$B^2 \lVert z - z_0 \rVert^2 + \sigma^2$ 。
- **Assumption 1.2（p. 3，用于 Algorithm 4）**：两点 same-sample 期望 Lipschitz 连续（常数 $L_{\exp}$ ）。
- **是否使用 same-sample**：Algorithm 4 为 **是**（同一样本 $\xi_{k+1}$ 查询 $z_{k+1}$ 与 $z_k$ ）；Section 2 FBF 为 **否**。
- **Batch 是否增长及精确增长率**：Algorithm 4 为 **否**（固定每步 3 样本，递减步长 $\tau_k = \Theta(1/\sqrt{k})$ ）；Section 2 Theorem 2.1（p. 6）为 **是**，使用 $b_k = \Theta(k \log(k+1))$ 。

#### 4. 主定理的结论句

- **Theorem 4.1（Algorithm 4, p. 10）原文**：

> "Theorem 4.1. Let Assumptions 1.1, 1.2, 1.3 hold and let $\rho \le f(\bar{\tau})$ for a function $f$ where $f(\bar{\tau}) \to 1/(16L)$ as $\bar{\tau} \to 0$ (the precise form of $f(\bar{\tau})$ appears in Theorem D.4). Then, for the output of Alg. 4 with $\beta_k = \Theta(1/k)$, $\gamma_k = \Theta(1/L_{\exp})$, $\tau_k = \Theta(1/\sqrt{k})$, we have $\mathbb{E}[\operatorname{res}(z_{\mathrm{out}})] \le \varepsilon$ with sfo complexity $\tilde{O}(\varepsilon^{-4})$, where $\Pr(\hat{k} = k) = \frac{\tau_k(k+3)}{\sum_{i=0}^{K-1}\tau_i(i+3)}$ and $z_{\mathrm{out}} = z_{\hat{k}+1/2}$."

- **Theorem 2.1（递增批次 FBF, p. 6）**：$b_k = \Theta(k \log(k+1))$ 、 $\eta_k = \Theta(1/L)$ 时，均匀随机迭代点 $z_{\mathrm{out}} = z_{\hat{k}+1/2}$ 满足 $\mathbb{E}[\operatorname{res}(z_{\mathrm{out}})] \le \varepsilon$ ，复杂度 $\tilde{O}(\varepsilon^{-4})$ 。
- **性质标注**：仅期望；随机选取迭代点（非 last iterate）；无 a.s. 速率；无迭代点收敛；无下界。

---

### [8] `2504.09951.txt` — Towards Weaker Variance Assumptions for Stochastic Optimization

- **Title**: Towards Weaker Variance Assumptions for Stochastic Optimization
- **Authors**: Ahmet Alacaoglu, Yura Malitsky, Stephen J. Wright
- **arXiv / DOI / Version / Date**: `arXiv:2504.09951v3`（26 Sep 2026，全文 25 页）
- **可能相关声明**: C1, C4

#### 1. 算法的迭代式

- **Section 4.3, eq. (4.19)（p. 15，Halpern + Extragradient + STORM）**：对 $0 \in F(z) + H(z)$ ，取 $\beta_k = \frac{\alpha_k}{2} = \frac{1}{k+3}$ 、 $\gamma_k = \frac{1-\beta_k}{6L}$ 、递减步长 $\tau_k = \frac{\tau}{\sqrt{k+3}}$ ：

$$
\bar{z}_k = \beta_k z_0 + (1 - \beta_k) z_k, \qquad z_{k+1/2} = \operatorname{prox}_{\gamma_k h}(\bar{z}_k - \gamma_k g_k),
$$

$$
z_{k+1} = \operatorname{prox}_{\tau_k \gamma_k h}\left(\bar{z}_k - \tau_k \gamma_k \widetilde{F}(z_{k+1/2}, \xi_{k+1/2})\right),
$$

$$
g_{k+1} = \widetilde{F}(z_{k+1}, \xi_{k+1}) + (1 - \alpha_k)\left(g_k - \widetilde{F}(z_k, \xi_{k+1})\right). \qquad \text{(eq. (4.19), p. 15)}
$$

#### 2. 对算子的假设

- **Section 4.3, eq. (4.18) 与 Assumption 4.5（pp. 15–16）**：光滑凸-凹极小极大问题 $L(x,y) = \Psi(x,y) + h_1(x) - h_2(y)$ 对应的单调算子 $F$ 与非光滑凸项 $h_1, h_2$ 。

#### 3. 对噪声和查询方式的假设

- **Assumption 4.5（pp. 15–16）**：无偏随机算子满足 Blum–Gladyshev 二次增长方差界 $B^2 \lVert z - z_0 \rVert^2 + G^2$ 及 mean-square smoothness（同一样本两点差分）。
- **是否使用 same-sample**：**是**（STORM 递推式使用同一样本 $\xi_{k+1}$ 评估 $z_{k+1}$ 与 $z_k$ ）。
- **Batch 是否增长及精确增长率**：**否**（单循环固定样本数，无 batch 增长）。

#### 4. 主定理的结论句

- **Theorem 4.6（p. 16）原文**：

> "Theorem 4.6. Let Assumption 4.5 hold and let $(z_{k+1/2})$ be generated by (4.19) with $\beta_k = \frac{\alpha_k}{2} = \frac{1}{k+3}$, $\gamma_k = \frac{1-\beta_k}{6L}$, $\tau_k = \frac{\tau}{\sqrt{k+3}} := \frac{1}{\sqrt{k+3}} \min\{\frac{1}{4}, \frac{L^2}{12 B^2}\}$. Then, with $K \ge 2$, we have in view of (4.18) that $\frac{1}{\sum_{i=0}^{K-1}\sqrt{i+3}} \sum_{k=0}^{K-1} \sqrt{k+3}\,\mathbb{E}[\operatorname{dist}^2(0, (F+H)z_{k+1/2})] = O(1/\sqrt{K})$. Equivalently, we have $\mathbb{E}[\operatorname{Res}_{\hat{k}}^2] = \mathbb{E}[\operatorname{dist}^2(0, (F+H)z_{\hat{k}+1/2})] \le \varepsilon^2$ with stochastic first-order oracle complexity $O(\varepsilon^{-4})$ where $\hat{k} \in \{0, \dots, K-1\}$ is selected as $\Pr(\hat{k} = k) = \frac{\sqrt{k+3}}{\sum_{i=0}^{K-1}\sqrt{i+3}}$."

- **危险情形 2 记录（Remark 4.7, p. 16）原文**：

> "Our results can also be extended in a straightforward way to solve variational inequalities."（注：该句针对 Theorem 4.6 的期望随机迭代点 $O(\varepsilon^{-4})$ 复杂度，非 a.s. 速率或 last iterate。）

- **性质标注**：仅期望；随机迭代点（非 last iterate）；无 a.s. 速率；无迭代点收敛；无下界。

---

### [9] `2607.11056.txt` — Last-Iterate Convergence of Single-Loop Stochastic Methods for Convex-Concave Minimax Optimization

- **Title**: Last-Iterate Convergence of Single-Loop Stochastic Methods for Convex-Concave Minimax Optimization
- **Authors**: Taoli Zheng, Jiajin Li, Anthony Man-Cho So
- **arXiv / DOI / Version / Date**: `arXiv:2607.11056v1`（13 Jul 2026，全文 41 页）
- **可能相关声明**: C1, C2

#### 1. 算法的迭代式

- **Algorithm 1 (`PS-EG` & `PS-OGDA`, p. 8)**：无动量、无锚定，对 Tikhonov 扰动算子 $\widehat{W}_t := \widehat{V}_t + \tau_t u_t$ 运行单循环随机外梯度或乐观梯度：

$$
\text{PS-EG: } u_{t+1/2} = \operatorname{proj}_U(u_t - \eta_t \widehat{W}_t), \qquad u_{t+1} = \operatorname{proj}_U(u_t - \eta_t \widehat{W}_{t+1/2});
$$

$$
\text{PS-OGDA: } u_{t+1/2} = \operatorname{proj}_U(u_t - \eta_t \widehat{W}_{t-1/2}), \qquad u_{t+1} = \operatorname{proj}_U(u_t - \eta_t \widehat{W}_{t+1/2}). \qquad \text{(Algorithm 1, p. 8)}
$$

#### 2. 对算子的假设

- **Assumptions 2.1–2.3（p. 5）**：$F(x,y)$ 凸-凹，偏梯度 $L$-Lipschitz（对应算子 $V(u) = [\nabla_x F; -\nabla_y F]$ 单调且 Lipschitz），解集 $U^\star \neq \emptyset$ 。

#### 3. 对噪声和查询方式的假设

- **Assumption 2.4（pp. 5–6）**：无偏随机一阶 oracle $\widehat{V}_t = V(u_t) + \zeta_t$ ，有界方差 $\sigma^2$ 。
- **是否使用 same-sample**：**否**（独立单样本反馈）。
- **Batch 是否增长及精确增长率**：**否**（固定单样本，递减步长 $\eta_t$ 与递减扰动 $\tau_t$ ）。

#### 4. 主定理的结论句

- **Theorem 4.1 & Corollary 4.1（固定总步数 $T$，pp. 9–10）原文**：取 $\tau = T^{-1/4}$ 与正则化调和步长 $\eta_t = \frac{2}{\tau(t+b)}$ ，对 `PS-EG` 与 `PS-OGDA` 均有 $\mathbb{E}[G_R(u_T)] \le O(T^{-1/4})$ ；无约束情形 $\mathbb{E}[\lVert V(u_T) \rVert] \le O(T^{-1/4})$ 。
- **Theorem 4.2（anytime, p. 10）**：取 $\eta_t = \eta_0(t+b)^{-3/5}$ 、 $\tau_t = \tau_0(t+b)^{-1/5}$ ，对 `PS-EG` 与 `PS-OGDA` 得 $\mathbb{E}[G_R(u_t)] = O(t^{-1/5})$ 。
- **Theorem 4.3（无约束 anytime PS-EG, p. 11）原文**：

> "Let the iterates be generated by PS-EG with $\tau_t = \tau_0(t+b)^{-1/4}$, $\eta_t = \eta_0(t+b)^{-3/4}$ ... Then, for PS-EG, we have $\mathbb{E}[\lVert V(u_t) \rVert] = O(t^{-1/4})$, $\forall t \ge 1$."（Remark 4.2, p. 11 明确指出该 $O(t^{-1/4})$ 证明不适用于 PS-OGDA。）

- **性质标注**：仅期望；last iterate；无 a.s. 速率；无迭代点收敛；无下界。

---

### [10] `2609.08380.txt` — How to Make the Gradient Mapping Small for Constrained Stochastic Min-Max Problems and Beyond

- **Title**: How to Make the Gradient Mapping Small for Constrained Stochastic Min-Max Problems and Beyond
- **Authors**: Ahmet Alacaoglu
- **arXiv / DOI / Version / Date**: `arXiv:2609.08380v1`（8 Sep 2026，全文 27 页）
- **可能相关声明**: C1, C2

#### 1. 算法的迭代式

- **Algorithms 1–3（三层嵌套循环：Recursive Regularization + SEGSC + ASEG，pp. 6–7）**：
  - 内层 **Algorithm 1 (`ASEG`, p. 6)**：锚定随机外梯度 $\bar{x}_k = \beta \mathring{z} + (1 - \beta) x_k$ ， $x_{k+1/2} = \operatorname{prox}_{\alpha r}(\bar{x}_k - \alpha A_{\xi_k}(x_k))$ ， $x_{k+1} = \operatorname{prox}_{\alpha r}(\bar{x}_k - \alpha A_{\xi_{k+1/2}}(x_{k+1/2}))$ ，输出均值 $\frac{1}{K}\sum_{k=0}^{K-1} x_{k+1/2}$ 。
  - 中层 **Algorithm 2 (`SEGSC`, p. 6)**：两阶段重启调用 `ASEG` 求解强单调子问题。
  - 外层 **Algorithm 3 (`Recursive regularization`, p. 7)**：对 $s = 1, \dots, S = \lfloor \log_2(\widehat{L}_F / \mu) \rfloor$ 指数加倍正则化参数 $\mu_s = 2\mu_{s-1}$ 并调用 `SEGSC`，需预知总 oracle 预算 $T$ 。

#### 2. 对算子的假设

- **Assumption 1（p. 5）原文**：`"For problem (MI), let F be monotone and L_F-Lipschitz. Assume that r is proper, convex, closed. There exists x^\star such that 0 \in (F + \partial r)(x^\star). We have access to an unbiased estimator of F such that \mathbb{E}[F_\xi(x)] = F(x)."`

#### 3. 对噪声和查询方式的假设

- **Assumption 2（Blum–Gladyshev variance, p. 5）**：$\mathbb{E}\lVert F_\xi(x) - F(x) \rVert^2 \le B^2 \lVert x - \mathring{z} \rVert^2 + G^2$ ；主定理 Theorem 4.5 与 Corollary 4.6（pp. 14–15）取 $B = 0$ （即有界方差 $G^2$ ）；另在 Section 5 处理 $B \gt 0$ 。
- **是否使用 same-sample**：**否**（内层 `ASEG` 使用独立样本 $\xi_k, \xi_{k+1/2}$ ）。
- **Batch 是否增长及精确增长率**：**否**（多循环递归正则化，依赖固定总预算 $T$ ）。

#### 4. 主定理的结论句

- **Theorem 4.5 & Corollary 4.6（Monotone $F$, $B = 0$, pp. 14–15，eqs. (4.7)–(4.8)）原文**：取 $T \ge 2200$ 与 $\mu = \frac{96 L_F \log_2^2 T}{T}$ ，

$$
\mathbb{E}\lVert G_{\eta, H}(z_S) \rVert = O\left(\frac{L_F D_\star \log_2^2 T}{T} + \frac{G (\log_2 T)^{3/2}}{\sqrt{T}}\right). \qquad \text{(eq. (4.7), p. 15)}
$$

> "Consequently, to obtain $\mathbb{E}\lVert G_{\eta, H}(z_S) \rVert \le \varepsilon$ (4.8), the required number of stochastic first-order oracles $T$ is upper bounded by $O\left(1 + \frac{L_F D_\star}{\varepsilon}\ln^2(\frac{L_F D_\star}{\varepsilon} + 1) + \frac{G^2}{\varepsilon^2}\ln^3(\frac{G}{\varepsilon} + 1)\right)$."

- **性质标注**：仅期望；外层终值 $z_S$ （由多循环内层平均构成，依赖总预算 $T$ ）；无 a.s. 速率；无迭代点收敛；无下界。

---

### [11] `2608.06182.txt` — On Same-Sample and Independent-Sample Stochastic Extragradient for Monotone Variational Inequalities

- **Title**: On Same-Sample and Independent-Sample Stochastic Extragradient for Monotone Variational Inequalities
- **Authors**: TaeHo Yoon, Nicolas Loizou
- **arXiv / DOI / Version / Date**: `arXiv:2608.06182v1`（6 Aug 2026，全文 39 页）
- **可能相关声明**: C1, C3, C4

#### 1. 算法的迭代式

- **Non-accelerated `(I-SEG)` 与 `(S-SEG)`（Section 1, p. 3）**：无动量、无锚定，双递减步长 $\hat{\gamma}_k, \gamma_k \gt 0$ ：

$$
\text{(I-SEG): } \hat{x}_k = \Pi_X(x_k - \hat{\gamma}_k F(x_k; \xi_{i_k})), \qquad x_{k+1} = \Pi_X(x_k - \gamma_k F(\hat{x}_k; \xi_{\hat{i}_k}));
$$

$$
\text{(S-SEG): } \hat{x}_k = \Pi_X(x_k - \hat{\gamma}_k F(x_k; \xi_{i_k})), \qquad x_{k+1} = \Pi_X(x_k - \gamma_k F(\hat{x}_k; \xi_{i_k})). \qquad \text{(p. 3)}
$$

#### 2. 对算子的假设

- **Assumptions 2.1–2.3, 2.8（pp. 6–8）**：有限和算子 $F = \frac{1}{n}\sum_{i=1}^n F(\cdot; \xi_i)$ 均值单调（Ass. 2.1）、均值 $L$-Lipschitz（Ass. 2.2）、样本一致 $L$-Lipschitz（Ass. 2.3）；Theorem 4.1 额外假设拟严格单调（quasi-strict monotonicity, Ass. 2.8）。

#### 3. 对噪声和查询方式的假设

- **Assumptions 2.4–2.6（pp. 6–7）**：无偏（Ass. 2.4）、有界方差（Ass. 2.5）或仿射广义方差界 $A\lVert x - x^\star \rVert^2 + \sigma^2$ （Ass. 2.6, eq. (5)）。
- **是否使用 same-sample**：`S-SEG` 为 **是**（外推与更新共享同一样本 $\xi_{i_k}$ ）；`I-SEG` 为 **否**。
- **Batch 是否增长及精确增长率**：**否**（单样本，递减步长）。

#### 4. 主定理的结论句

- **Proposition 3.2（无一致 Lipschitz 时 S-SEG 失败, p. 13）原文**：`"There exists a stochastic VIP (1) with compact domain X satisfying Assumptions 2.1, 2.2, 2.4 and 2.5 with unique solution x^\star = 0, but each stochastic realization F(\cdot; \xi_i) (i=1,2) is not Lipschitz continuous ... and \liminf_{N\to\infty} \hat{x}_N \ge 1/2 almost surely."`
- **Theorem 4.1（拟严格单调下 S-SEG 迭代点 a.s. 收敛, p. 30）原文**：

> "Theorem 4.1. Under Assumptions 2.1, 2.3, 2.4 and 2.8, S-SEG with deterministic $\hat{\gamma}_k, \gamma_k \gt 0$ satisfying $\sum_{k=0}^\infty \gamma_k = \infty$, $\sum_{k=0}^\infty \hat{\gamma}_k^2 \lt \infty$ and $\sum_{k=0}^\infty \gamma_k^2 \lt \infty$ converges almost surely to a solution to (1)."

- **Theorem 4.2（仅单调情形下双步长 S-SEG a.s. 发散, p. 32）原文**：

> "Theorem 4.2. For every fixed $0 \lt \eta \lt 1/10$, there exists a stochastic VIP on $X = \mathbb{R}^2$ satisfying Assumptions 2.1, 2.3 and 2.4 with unique solution $x^\star = 0$, and a sufficiently large $k_0 \gt 1$ such that for every $x_0 \neq 0$, S-SEG with step-sizes $\hat{\gamma}_k = \frac{1}{\log(k+k_0)}$, $\gamma_k = \frac{\eta}{k+k_0}$, which satisfy (DSEG), exhibits $\lVert x_k \rVert \to \infty$ almost surely."

- **性质标注**：期望遍历 gap 率 $O(1/\sqrt{N})$（Section 3）+ 迭代点 a.s. 收敛/发散分离定理（Section 4）；无 a.s. 收敛速率；反例型否定结果（无全局 minimax 下界）。

---

### [12] `2506.07290.txt` — Stochastic Moving Anchor Algorithms and a Popov's Scheme with Moving Anchor for Solving Variational Inequalities

- **Title**: Stochastic Moving Anchor Algorithms and a Popov's Scheme with Moving Anchor for Solving Variational Inequalities
- **Authors**: James Alcala, Yat Tin Chow, Mahesh Sunkula
- **arXiv / DOI / Version / Date**: `arXiv:2506.07290v1`（8 Jun 2025，全文 23 页）
- **可能相关声明**: C1, C2, C4

#### 1. 算法的迭代式

- **Stochastic Moving Anchor EAG-V（Section 4, p. 7，eqs. (4.5)–(4.8)）**：在 $\mathbb{R}^n \times \mathbb{R}^m$ 上独立均匀采样 $i_k^1, i_k^2, i_k^3 \in \{1, \dots, N\}$ ，递减步长 $\alpha_k \downarrow \alpha_\infty \gt 0$ （Lemma 4.2）：

$$
z^{k+1/2} = z^k + \frac{1}{k+2}(\bar{z}^k - z^k) - \alpha_k G_{i_k^1}(z^k), \qquad z^{k+1} = z^k + \frac{1}{k+2}(\bar{z}^k - z^k) - \alpha_k G_{i_k^2}(z^{k+1/2}),
$$

$$
\bar{z}^{k+1} = \bar{z}^k + \tilde{\gamma}_{k+1} G_{i_k^3}(z^{k+1}), \qquad \tilde{\gamma}_{k+1} = \frac{B_{k+1}}{c_{k+1} K_G (1 + \delta_k^1)}. \qquad \text{(eqs. (4.5)–(4.8), p. 7)}
$$

- **Popov's Scheme with Moving Anchor（Section 5, p. 17）**：给出确定性 Version 1 / Version 2 递推，但 Section 5.1（p. 17）明确说明尚未完成收敛性证明（`"there are still some issues of absolving certain terms when it comes to constructing a Lyapunov descent lemma ... we leave the completion of this analysis ... as future work"`）。

#### 2. 对算子的假设

- **Section 4（p. 6）**：$G$ 为有限维空间 $\mathbb{R}^n \times \mathbb{R}^m$ 上的 $R$-Lipschitz、monotone 有限和算子 $G(z) = \frac{1}{N}\sum_{i=1}^N G_i(z)$ 。

#### 3. 对噪声和查询方式的假设

- **Condition 4.1（Section 4, p. 6，eqs. (4.2)–(4.3)）原文**：记 $\operatorname{Var}(z) \le (C_G(z) - 1)\lVert G(z) \rVert^2$ （eq. (4.1)），直接假设噪声方差按 $(k+1)^{-4}$ 衰减：

$$
(C_G(z^k) - 1)\lVert G(z^k) \rVert^2 \le \frac{C_1}{(k+1)^4}, \qquad \mathbb{E}\left[(C_G(z^{k+1/2}) - 1)\lVert G(z^{k+1/2}) \rVert^2 \mid \bar{z}^k, z^k\right] \le \frac{C_2}{(k+1)^4}. \qquad \text{(eqs. (4.2)–(4.3), p. 6)}
$$

- **是否使用 same-sample**：**否**（每步抽取 3 个独立随机索引 $i_k^1, i_k^2, i_k^3$ ）。
- **Batch 是否增长及精确增长率**：全文未写明 mini-batch 实现，而直接对单步方差施加 $O((k+1)^{-4})$ 衰减条件（Condition 4.1，若以独立小批实现等价于 $b_k = \Omega(k^4)$ ）。

#### 4. 主定理的结论句

- **Theorem 4.8（p. 15）与 Theorem 4.9（p. 16）原文**：

> "Theorem 4.8 (Stochastic Lyapunov Functional Convergence). ... Then with probability 1, $V_k$ converges to a nonnegative, finite-valued random variable."

> "Theorem 4.9 (Stochastic Moving Anchor EAG-V Convergence). Consider the stochastic moving anchor EAG-V algorithm (4.5), (4.6), (4.7) along with conditions (1), (2), (3), the choice $\beta_k = \frac{1}{k+2}$ made in Remark 3.3, and Condition 4.1 for the Lyapunov function (4.11). If $c_\infty \ge \frac{1}{\alpha_\infty}$, then the stochastic moving anchor EAG-V algorithm converges with rate"

$$
\lVert G(z^k) \rVert^2 \le \frac{4\left[(\alpha_0 R^2 + c_0)\lVert z^0 - z^* \rVert^2 + \operatorname{sum}(k-1)\right]}{\alpha_\infty (k+1)(k+2)}. \qquad \text{(Theorem 4.9, p. 16)}
$$

其中由 Lemma 4.7（p. 15）知 $\operatorname{sum}(\infty) \lt \infty$ 。
- **性质标注**：几乎必然有界 Lyapunov（Theorem 4.8）及 $O(1/k^2)$ 阶平方残差界（Theorem 4.9，非 $o(1/k^2)$ ）；last iterate；无迭代点收敛；无下界。

---

### [13] `2610.05038.txt` — Optimal Oracle Complexity for Finite-Sum Monotone Inclusions

- **Title**: Optimal Oracle Complexity for Finite-Sum Monotone Inclusions
- **Authors**: Qihao Zhou
- **arXiv / DOI / Version / Date**: `arXiv:2610.05038v1`（4 Oct 2026，全文 22 页）
- **可能相关声明**: C1, C4, C5

#### 1. 算法的迭代式

- **Algorithm 1 (`Switching Regularization`, Section 3, p. 5)**：多阶段递归正则化有限和算法（输入 $u_0, n, L, R, \varepsilon$ ）：前 $K$ 阶段（$s \lt K$）调用方差缩减收缩子程序 `VRContract`；在 $s = K$ 计算一次全和 $v_K = F(x_K)$ ；后续阶段（$s \ge K$）调用 `CenteredContract` 并在阶段间抽取新批次 $m_s = \lceil 81 L^2 / \lambda_s^2 \rceil$ 更新存储估计量：

$$
v_{s+1} = v_s + \frac{1}{m_s} \sum_{j=1}^{m_s} \left(F_{i_{s,j}}(x_{s+1}) - F_{i_{s,j}}(x_s)\right), \qquad \text{(eq. (8), p. 5)}
$$

最后执行精确全和校正 $y = J_{L^{-1} B_{\lambda_S, b_S}}(x - L^{-1} F(x))$ ， $g = L(x - y) - F(x) - \lambda_S y + b_S \in G(y)$ （eq. (9), p. 5）。

#### 2. 对算子的假设

- **Assumption 1（Section 2.1, p. 2，eq. (2)）原文**：

> "Assumption 1. The operator $F : \mathbb{R}^d \to \mathbb{R}^d$ in (1) is monotone, $G : \mathbb{R}^d \rightrightarrows \mathbb{R}^d$ is maximally monotone, and $\frac{1}{n}\sum_{i=1}^n \lVert F_i(x) - F_i(y) \rVert^2 \le L^2 \lVert x - y \rVert^2$ for all $x, y \in \mathbb{R}^d$ (2). There is a point $u^* \in \operatorname{zer}(F + G)$ satisfying $\lVert u_0 - u^* \rVert \le R$, where positive bounds $L, R$ are available to the algorithm."

#### 3. 对噪声和查询方式的假设

- **有限和分量 oracle（p. 2）**：无随机方差上界 $\sigma^2$ ，仅有限和分量查询与全和刷新；算法依赖给定 $L, R, \varepsilon$ 。
- **是否使用 same-sample**：**是**。eq. (8) 与子程序以同一分量索引 $i$ 评估差分 $F_i(u) - F_i(v)$ （p. 6 明确说明 `"Using the same index at both points is essential to this cancellation"`）。
- **Batch 是否增长及精确增长率**：阶段间过渡批次 $m_s = \lceil 81 L^2 / \lambda_s^2 \rceil$ 随正则化强度 $\lambda_s$ 指数加倍而**按几何级数递减**（总后期代价 $O(n)$ ，eq. (13), p. 7）。

#### 4. 主定理的结论句

- **Theorem 1（Upper bound, Section 3.5, p. 6，eqs. (10)–(11)）原文**：

> "Under Assumption 1, Algorithm 1 returns a computable pair $(y, g)$ satisfying $g \in G(y)$ and $\lVert F(y) + g \rVert_{L^2} \le \frac{29}{32}\varepsilon \lt \varepsilon$ (10). Its expected numbers of component evaluations and resolvent evaluations are each at most $C\left(n + \frac{\sqrt{n} L R}{\varepsilon}\right)$ (11) for a universal constant $C$. No logarithm of a problem parameter is hidden in $C$."

- **Theorem 2（Expected-budget lower bound, Section 4, p. 7，eq. (14)）原文**：

> "Theorem 2 (Expected-budget lower bound). Let $n \ge 1$, $L, R \gt 0$, and $0 \lt \varepsilon \le LR/2$. Any randomized linear-span component-oracle algorithm guaranteeing expected residual at most $\varepsilon$ on every instance satisfying Assumption 1 has worst-case expected component cost $M$ satisfying $M \ge \frac{1}{64}\left(n + \frac{\sqrt{n} L R}{\varepsilon}\right)$ (14). The lower bound holds for $G = 0$ and affine monotone components."

- **性质标注**：期望 $L^2$ 残差界；多阶段输出 $(y, g)$ （Table 1 p. 2 注记 `"obtaining the same rate with a single-loop method remains open"`）；无 a.s. 速率；无迭代点收敛；含有限和期望预算下界（Theorem 2）。

---

### [14] `2610.26484.txt` — Optimal Oracle Complexity of Dual Halpern Iteration in Normed Spaces

- **Title**: Optimal Oracle Complexity of Dual Halpern Iteration in Normed Spaces
- **Authors**: Jongmin Lee
- **arXiv / DOI / Version / Date**: `arXiv:2610.26484v1`（19 Oct 2026，全文 18 页）
- **可能相关声明**: C1, C2, C4

#### 1. 算法的迭代式

- **Algorithm 1 (`Stochastic Dual Halpern iteration`, Section 4, p. 12)**：依赖预设总迭代数 $N$ 与权重 $m_j = \frac{j}{j+2}$ ，初设 $\widetilde{T} x_{-1} := x_0$ ；对 $n = 0, \dots, N-1$ 抽取 $k_n$ 个独立样本计算均值 $\widetilde{T} x_n = \frac{1}{k_n}\sum_{i=1}^{k_n} \widetilde{T}(x_n, \xi_{n,i})$ 并更新：

$$
x_{n+1} = x_n + m_{N - n}\left(\widetilde{T} x_n - \widetilde{T} x_{n-1}\right). \qquad \text{(Algorithm 1, p. 12)}
$$

#### 2. 对算子的假设

- **Assumption 1（Section 2, p. 3）原文**：`"T : \mathcal{X} \to \mathcal{X} is a nonexpansive operator on a normed space (\mathcal{X}, \lVert \cdot \rVert) with a fixed point x^\star."` Theorem 3（p. 13）具体化为 $(\mathbb{R}^d, \lVert \cdot \rVert_p)$ ， $p \in (1, \infty]$ 。

#### 3. 对噪声和查询方式的假设

- **Assumption 2（Section 4, p. 11）原文**：$\mathbb{E}[\widetilde{T}(x, \xi)] = T(x)$ ， $\mathbb{E}[\lVert \widetilde{T}(x, \xi) - T(x) \rVert^2] \le \sigma^2$ 对所有 $x \in \mathcal{X}$ 成立。
- **是否使用 same-sample**：**否**（每步抽取独立同分布样本）。
- **Batch 是否增长及精确增长率**：**是**，但依赖预设总步数 $N = \lceil 16\kappa / \varepsilon \rceil$ 与精度 $\varepsilon$ ，非均匀向终步递增（Theorem 3, p. 13）：

$$
k_n = \max\left\{1, \left\lceil \left(\frac{8(q+1)C_p \sigma}{\varepsilon}\right)^q \left(\frac{N}{N - n + 2}\right)^{q/(q+1)} \right\rceil\right\}, \qquad n = 0, \dots, N-1. \qquad \text{(Theorem 3, p. 13)}
$$

#### 4. 主定理的结论句

- **Theorem 3（Section 4, p. 13）原文**：在 $(\mathbb{R}^d, \lVert \cdot \rVert_p)$ 上，上述设定满足 $\mathbb{E}[\lVert T x_N - x_N \rVert] \le \varepsilon$ ，总样本数为：
  - $1 \lt p \lt 2$ ：$O\left(\frac{\kappa}{\varepsilon} + \frac{\kappa \sigma^{p/(p-1)}}{\varepsilon^{(2p-1)/(p-1)}}\right)$ ；
  - $2 \le p \lt \infty$ ：$O\left(\frac{\kappa}{\varepsilon} + \frac{\kappa(p-1)\sigma^2}{\varepsilon^3}\right)$ ；
  - $p = \infty$ ：$O\left(\frac{\kappa}{\varepsilon} + \frac{\kappa \sigma^2 \log(2d)}{\varepsilon^3}\right)$ 。
- **性质标注**：仅期望；预设终点 $x_N$ （fixed-horizon last iterate）；无 a.s. 速率；无迭代点收敛；无下界。

---

### [15] `2609.09524.txt` — Oracle Complexity of Stochastic Fixed-Point Equations with Nonexpansive Maps

- **Title**: Oracle Complexity of Stochastic Fixed-Point Equations with Nonexpansive Maps
- **Authors**: Jelena Diakonikolas, Cristóbal Guzmán, David Martínez-Rubio
- **arXiv / DOI / Version / Date**: `arXiv:2609.09524v1`（8 Sep 2026，全文 25 页）
- **可能相关声明**: C1, C2, C5

#### 1. 算法的迭代式

- **Algorithm 2 (`Recursive anchoring with metric median-of-means`, Section 3, p. 9)**：多阶段双循环算法（$S = \lceil \log_2(2D/\varepsilon) \rceil + 1$ 阶段，锚定权重 $\Lambda_s = 2^s \Lambda_0$ 指数递增，依赖精度 $\varepsilon$ 与置信度 $\delta$ ）。内层每步调用 median-of-means 估计量 $\widetilde{T}_{s,k}$ 并经 $L$-Lipschitz retraction $\mathcal{R}$ 更新：

$$
y_{s, k+1} \leftarrow \mathcal{R}\left(\frac{\widetilde{T}_{s,k} + \sum_{i=0}^{s-1} \Lambda_{i-1} c_i}{1 + \Lambda_{s-1}}\right), \qquad c_s \leftarrow y_{s, K_s}. \qquad \text{(Algorithm 2, p. 9)}
$$

#### 2. 对算子的假设

- **Section 3（p. 8）**：$T : \mathcal{X} \to \mathcal{X}$ 为紧凸集 $\mathcal{X}$（直径 $D$ ）上关于 Rademacher type-$q$ 范数的 nonexpansive 算子；下界 Section 4（pp. 14–18）设定于 $\ell_\infty^d$ 盒子 $[-1,1]^d$ 上的 $\ell_\infty$-nonexpansive 自映射。

#### 3. 对噪声和查询方式的假设

- **eq. (1)（p. 2）**：无偏单点随机 oracle $\widehat{T}$ 满足 $\mathbb{E}\lVert \widehat{T}(x) - T(x) \rVert^2 \le \sigma^2$ 。
- **是否使用 same-sample**：**否**（单点 oracle + median-of-means 批次估计）。
- **Batch 是否增长及精确增长率**：阶段内每步调用样本量 $m_s = \lceil (9 T \sigma / \rho_s)^q \rceil \vee 1$ 随精度参数 $\rho_s$ 变化（依赖目标精度 $\varepsilon$ 与 $\delta$ ，p. 9）。

#### 4. 主定理的结论句

- **Theorem 5 & Corollary 6（pp. 8–9）**：以至少 $1 - \delta$ 的概率返回 $\varepsilon$-固定点残差解；在 $\ell_p^d$ 上，对 $2 \le p \lt \infty$ 总调用数为 $\tilde{O}\left(\left(\frac{(p-1)\sigma_p^2}{\varepsilon^3} + \frac{1}{\varepsilon}\right)\log(1/\delta)\right)$ ，对 $p = \infty$ 为 $\tilde{O}\left(\left(\frac{\sigma_\infty^2 \log d}{\varepsilon^3} + \frac{1}{\varepsilon}\right)\log(1/\delta)\right)$ 。
- **Theorem 13 & Remark 14（Stochastic lower bound with $\ell_\infty$ variance, pp. 17–18）原文**：

> "Theorem 13 (Stochastic lower bound with $\ell_\infty$ variance) Any possibly randomized algorithm querying $\widehat{T}_s$ and using $n \le \frac{m}{64 p} = \Omega\left(\frac{1}{\varepsilon} + \frac{\sigma_\infty^2}{\varepsilon^3}\right)$ queries satisfies $\mathbb{P}(\lVert T_s(\hat{x}) - \hat{x} \rVert_\infty \lt \varepsilon) \le 7/8$."

> "Remark 14 (Scaling to diameter $D$): ... Thus, the lower bound on $\mathcal{X}_D$ becomes $\Omega\left(\frac{D}{\varepsilon} + \frac{D \sigma_\infty^2}{\varepsilon^3}\right)$."（Section 4.3, p. 18 亦给出 $\ell_1$ 方差下的下界。）

- **性质标注**：高概率上界 + 常概率固定预算下界（$\ell_\infty$ 范数非扩张映射，非 Hilbert 空间 a.s. 速率下界）；多阶段终值 $c_S$ ；无迭代点收敛。

---

### [16] `2610.00295.txt` — Adaptivity, Anchoring, and the Exact Oracle Complexity of Stochastic Fixed-Point Iterations

- **Title**: Adaptivity, Anchoring, and the Exact Oracle Complexity of Stochastic Fixed-Point Iterations
- **Authors**: Yekini Shehu
- **arXiv / DOI / Version / Date**: `arXiv:2610.00295v1`（26 Sep 2026，全文 56 页）
- **可能相关声明**: C1, C2, C5

#### 1. 算法的迭代式

- **Stochastic Halpern iteration（eq. (1), p. 1）**：$x_{n+1} = \theta_n x_0 + (1 - \theta_n)\widehat{T}(x_n)$ （含 mini-batch 估计与并行双轨方案 Theorem 3.25 p. 3）；Hilbert 空间最优速率 Theorem 4.8（p. 32）直接归约至 Chen–Luo (2024) 的多循环 `RAIN` 算法。

#### 2. 对算子的假设

- **Section 1–5（pp. 1–3, 32–33）**：Hilbert 空间（或一般赋范空间）上的 nonexpansive 算子 $T$ 及 $\gamma$-contraction 算子类 $\mathcal{C}_\gamma$ 。

#### 3. 对噪声和查询方式的假设

- **Definition 2.1（pp. 32–33）**：无偏单点有界方差 $\sigma^2$ 随机 oracle。
- **是否使用 same-sample**：**否**（单点 oracle）。
- **Batch 是否增长及精确增长率**：Theorem 4.3 使用线性递增 $m_k \propto k$ ；Theorem 5.17 针对经典 Halpern 批次 $k_n = \lceil n^2 \gamma^{N-n} \rceil$ 证明下界。

#### 4. 主定理的结论句

- **Theorem 4.8（Monotone-inclusion reduction and the optimal Hilbert rate, p. 32）原文**：

> "(i) the algorithm RAIN of [11, Theorem 4.2] reaches $\mathbb{E}\lVert x - T x \rVert \le \varepsilon$ with $\tilde{O}(\sigma^2 \varepsilon^{-2} + D \varepsilon^{-1})$ oracle evaluations; (ii) any algorithm reaching $\mathbb{E}\lVert x - T x \rVert \le \varepsilon$ on the subclass $\{T = I - \nabla f : f \text{ convex, } 2\text{-smooth}\}$ requires $\tilde{\Omega}(\sigma^2 \varepsilon^{-2} + D \varepsilon^{-1})$ evaluations, by [11, Theorem 6.2] with $L = 2$."（Remark 4.9, p. 33 明确说明 Theorem 4.8 是对 Chen–Luo JMLR 2024 的直接归约，非新算法或新下界。）

- **Theorem 5.1（Le Cam lower bound for $\gamma$-contractions, pp. 33–34，eq. (36)）原文**：任何自适应单点有界方差算法在 $\mathcal{C}_\gamma$ 上以概率 $\ge 1 - \vartheta$ 达到 $\lVert \hat{x} - x^* \rVert \le \varepsilon$ 需至少 $M \ge (1 - 2\vartheta)^2 \frac{\sigma^2}{\varepsilon^2 (1-\gamma)^2}$ 次样本。
- **Theorem 5.17（Anchoring cost, p. 41）原文**：经典调度 Halpern 在标量 $\gamma$-压缩算子上满足 $\mathbb{E}\lVert x_N - x^* \rVert^2 \le \varepsilon^2$ 需总样本 $\sum_{n=1}^N k_n = \Omega\left(\frac{D^2}{\varepsilon^2 \delta^3} + \frac{\sigma^2}{\varepsilon^2 \delta^2}\right)$ （$\delta = 1 - \gamma$ ）。
- **性质标注**：期望与高概率有限预算复杂度及下界；无 a.s. 速率；无迭代点收敛。

---

### [17] `2607.09097.txt` — Solving Stochastic Fixed-Point Equations with High Probability

- **Title**: Solving Stochastic Fixed-Point Equations with High Probability
- **Authors**: Jelena Diakonikolas
- **arXiv / DOI / Version / Date**: `arXiv:2607.09097v1`（10 Jul 2026，全文 28 页）
- **可能相关声明**: C1, C2, C4

#### 1. 算法的迭代式

- **Algorithm 3 (`VR-GHAL`, Section 3, p. 9)**：双循环（外层 epoch $k = 1, \dots, K$ ，内层 $J_k = \lceil \ln(\beta) / \ln((1 - \lambda_k)\bar{\gamma}) \rceil$ 步），每轮起初以 median-of-means 估计 $\widetilde{T}_{k,0} = \operatorname{MoME}(\epsilon_{k+1}/2, \delta_{k+1}/2, \hat{x}_k)$ ，内层使用截断差分估计量 $\widetilde{T}_{k-1, j}$ 更新：

$$
y_{j+1} = \lambda_k y_0 + (1 - \lambda_k)\widetilde{T}_{k-1, j}, \qquad \hat{x}_k = y_{J_k}. \qquad \text{(Algorithm 3, p. 9)}
$$

#### 2. 对算子的假设

- **Definition 1 & Theorem 1（pp. 6, 13）**：quadratically smoothable 空间 $(E, \lVert \cdot \rVert)$（含全部有限维空间与可分 $(2,B)$-光滑 Banach 空间）上的 $\gamma$-Lipschitz 算子 $T : E \to E$ ， $\gamma \le 1$ 。

#### 3. 对噪声和查询方式的假设

- **eq. (2) & Assumptions 1–3（pp. 6–8, 17–18）**：无偏有界方差 $\sigma^2$ （eq. (2)）；可选多点同种子 oracle（Assumption 1，`"query the stochastic oracle \tau at two or more x, y using the same random seed \xi"`）及期望 $L$-Lipschitz（Assumption 2：$\mathbb{E}_\xi[\lVert \tau(x;\xi) - \tau(y;\xi) \rVert^2] \le L^2 \lVert x - y \rVert^2$ ）或逐样本非扩张（Assumption 3）。
- **是否使用 same-sample**：Corollary 1 为 **否**；Corollaries 2–3 为 **是**（Assumption 1 + 2/3）。
- **Batch 是否增长及精确增长率**：**是**。内层每步样本数随 epoch 指数增长：Corollary 1（p. 16）取 $m_{k,i} = \lceil 4 J_k^2 / \epsilon_k^2 \rceil$ ；Corollary 2（Lemma 8, eq. (36), p. 17）取 $m_{k,j} = O\left(\frac{\mathrm{poly}(k)}{\max\{(1-\gamma)^2, \lambda_k^2\}}\right)$ 。

#### 4. 主定理的结论句

- **Theorem 1（Master Theorem, p. 13）原文**：

> "Then, with probability at least $1 - \delta$, the output $\hat{x}_K$ of Algorithm 3 satisfies $\lVert T(\hat{x}_K) - \hat{x}_K \rVert \le \epsilon$. Moreover, the event on which the guarantee holds may be chosen independently of $K$; hence, on an event of probability at least $1 - \delta$, the bound holds for every epoch $k$ satisfying the inequality in (16)."

- **Corollaries 1–3（pp. 16–18，eqs. (33), (38), (39)）**：仅在有界方差下总样本复杂度 $\tilde{O}_{\kappa_E, \ln(1/\delta)}(D^2/\epsilon^2 + \min\{D^6/\epsilon^5, D^3/((1-\gamma)^3\epsilon^2)\})$ （Cor. 1）；加 Assumption 1 & 2（same-sample + MSS）后为 $\tilde{O}_{\kappa_E, \ln(1/\delta)}(D_L^2/\epsilon^2 + \min\{D_L^3/\epsilon^3, D_L^6/((1-\gamma)^3\epsilon^3)\})$ （Cor. 2, eq. (38), p. 17）；逐样本非扩张下为 $\tilde{O}(D^2/\epsilon^2 + \min\{D^3/\epsilon, D^4/(1-\gamma)\})$ （Cor. 3, p. 18）。
- **性质标注**：高概率（anytime over epochs）；外层 epoch 输出 $\hat{x}_K$ ；无 a.s. 速率；无迭代点收敛；无下界。

---

### [18] `2604.22581.txt` — Stochastic Krasnoselskii-Mann Iterations: Convergence without Uniformly Bounded Variance

- **Title**: Stochastic Krasnoselskii-Mann Iterations: Convergence without Uniformly Bounded Variance
- **Authors**: Daniel Cortild, Coralia Cartis, Juan Peypouquet
- **arXiv / DOI / Version / Date**: `arXiv:2604.22581v3`（11 Sep 2026，全文 28 页）
- **可能相关声明**: C1, C2, C3

#### 1. 算法的迭代式

- **Algorithm SKM（Section 1–2, pp. 2, 4）**：无动量、无锚定的经典随机 Krasnosel'skiĭ–Mann 迭代：

$$
x_{k+1} = (1 - \lambda_k) x_k + \lambda_k T_{\xi_k} x_k. \qquad \text{(Algorithm SKM, p. 2)}
$$

#### 2. 对算子的假设

- **Assumption 2.1（Problem Assumption, p. 4）原文**：`"We assume the operators T_\xi are nonexpansive for \mathcal{D}-almost all \xi. We further assume that \xi \mapsto T_\xi x is measurable and Bochner integrable for each x \in \mathcal{H} and define T : \mathcal{H} \to \mathcal{H} by x \mapsto \mathbb{E}_{\xi \sim \mathcal{D}}[T_\xi x]. Moreover, we assume \operatorname{Fix}(T) to be nonempty."`（Hilbert 空间 $\mathcal{H}$ ）

#### 3. 对噪声和查询方式的假设

- **Assumption 2.2（Variance Assumption, p. 4）**：仅要求在至少一个不动点 $p \in \operatorname{Fix}(T)$ 处方差有限 $\mathbb{E}\lVert (T_\xi - T)p \rVert^2 \le \sigma_*^2$ （Lemma 2.3–2.4 推出任意 $x$ 处 $\mathbb{E}\lVert (T_\xi - T)x \rVert^2 \le 2\sigma_*^2 + 2\lVert x - p \rVert^2$ ）。
- **Assumption 2.6（Parameter Assumption, p. 5）**：松弛步长满足 $(\lambda_k) \subset (0,1)$ 且 $(\lambda_k) \in \ell^2(\mathbb{N}) \setminus \ell^1(\mathbb{N})$ 。
- **是否使用 same-sample**：**否**（单次采样 $T_{\xi_k} x_k$ ）。
- **Batch 是否增长及精确增长率**：**否**（单样本，步长递减）。

#### 4. 主定理的结论句

- **Theorem 2.11 & Corollary 2.12（pp. 8–9）**：对 $\lambda_k = \lambda_0 (k+1)^{-a}$ （$a \in (1/2, 1]$ ），在 $a = 2/3$ 时得期望 last-iterate 速率 $\mathbb{E}[\lVert T x_K - x_K \rVert] = O(\ln(K)^{1/2} K^{-1/6})$ ；对运行最小值有 a.s. 速率 $o(K^{-(1-a)/2})$ 。
- **Theorem 2.13（Strong Convergence of Residuals and Weak Convergence of Iterates, p. 10）原文**：

> "Assume the Problem Assumption 2.1 and the Variance Assumption 2.2 hold, and let $(x_k)$ be the random iterates determined by Algorithm SKM. Moreover, assume the Parameter Assumption 2.6 holds. Then, almost surely, it holds that 1. $\lVert T x_k - x_k \rVert$ converges to $0$, and 2. $x_k$ converges weakly to an element in $\operatorname{Fix}(T)$."

- **性质标注**：期望 last-iterate 速率 + 渐近 a.s. 残差趋零与 Hilbert 空间弱收敛（无 last-iterate a.s. $o(1/k)$ 速率）；无下界。

---

### [19] `2611.13846.txt` — Optimal Last-Iterate Bounds for Nonexpansive Stochastic Approximation

- **Title**: Optimal Last-Iterate Bounds for Nonexpansive Stochastic Approximation
- **Authors**: Ramanan Tamizholi, Siddharth Chandak, Rahul Singh
- **arXiv / DOI / Version / Date**: `arXiv:2611.13846v1`（10 Nov 2026，全文 24 页）
- **可能相关声明**: C1, C2, C5

#### 1. 算法的迭代式

- **eq. (1)（Section 2, p. 3）**：$\mathbb{R}^d$ 上无动量随机 KM（nonexpansive SA），多项式递减步长 $\beta_k = \frac{\beta}{(k + K_0)^b}$ （Assumption 3, p. 4， $b \in (0,1)$ ， $0 \lt \beta \le 1/2$ ）：

$$
x_{k+1} = x_k + \beta_k\left(f(x_k) - x_k + M_{k+1}\right). \qquad \text{(eq. (1), p. 3)}
$$

#### 2. 对算子的假设

- **Assumption 1（p. 3）原文**：`"The function f is nonexpansive, i.e., for all x_1, x_2 \in \mathbb{R}^d, \lVert f(x_1) - f(x_2) \rVert \le \lVert x_1 - x_2 \rVert. Moreover, the set of fixed points X^\star = \{x \in \mathbb{R}^d : f(x) = x\} is nonempty."`

#### 3. 对噪声和查询方式的假设

- **Assumption 2（pp. 3–4）**：鞅差噪声 $M_{k+1}$ 满足三种条件之一：(R) 相对残差界 $\mathbb{E}[\lVert M_{k+1} \rVert^2 \mid \mathcal{F}_k] \le \sigma^2 \lVert f(x_k) - x_k \rVert^2$ ；(C) 有界方差 $\le \sigma^2$ ；(I) 迭代点仿射界 $\le \sigma^2(1 + \lVert x_k \rVert^2)$ 。
- **是否使用 same-sample**：**否**（单步鞅差噪声）。
- **Batch 是否增长及精确增长率**：**否**（固定单步更新，递减步长）。

#### 4. 主定理的结论句

- **Theorems 1–3（pp. 4–5）原文**：
  - Theorem 1（条件 R）：$\mathbb{E}\lVert f(x_k) - x_k \rVert^2 \le \frac{\mathfrak{c}_1}{(k+1)^{1-b}}$ （最优阶 $O(1/k^{1-\epsilon})$ ）；
  - Theorem 2（条件 C）：$b = 1/2$ 时达最优阶 $\tilde{O}(1/\sqrt{k})$ ；
  - Theorem 3（条件 I， $1/2 \lt b \lt 1$ ）：$\mathbb{E}\lVert f(x_k) - x_k \rVert^2 \le \frac{\mathfrak{c}_4}{(k+1)^{1-b}}$ ；且对 $0 \lt b \le 1/2$ 存在实例使 $\mathbb{E}\lVert f(x_k) - x_k \rVert^2 \to \infty$ （Proposition 3, p. 10）。
- **Propositions 1–2（下界, pp. 9–10）**：针对该固定 KM 递归式 (1)，在时刻 $k$ 分别给出匹配均方残差下界 $\Omega((k+1)^{-(1-b)})$ （Prop. 1）与 $\Omega(\sigma^2 \log(k+1)/(k+1)^b)$ （Prop. 2, $b \le 1/2$ ）。
- **性质标注**：仅期望（无 a.s. 速率）；last iterate；无迭代点收敛定理；含针对非加速 KM 递推的步长匹配下界与发散反例。

---

### [20] `2611.24151.txt` — Nearly Tight Almost Sure Convergence Rates for the Last iterate of SGD

- **Title**: Nearly Tight Almost Sure Convergence Rates for the Last iterate of SGD
- **Authors**: Weiming Ou, Andrea Paudice, Xiao Wang
- **arXiv / DOI / Version / Date**: `arXiv:2611.24151v1`（18 Nov 2026，全文 39 页）
- **可能相关声明**: C2, C5

#### 1. 算法的迭代式

- **Projected SGD（Section 2, p. 4，eq. (2.1)）**：在可分实 Hilbert 空间 $\mathcal{H}$ 的闭凸集 $X$ 上，使用 $\mathcal{F}_k$-可测可预测标量步长序列 $(\Gamma_k) \in \mathcal{S}_\alpha$ （或 $\mathcal{S}_{\mathrm{fin}}$ ）：

$$
X_{k+1} = \Pi_X\left(X_k - \Gamma_k \cdot \widehat{\nabla}_k F(X_k)\right). \qquad \text{(eq. (2.1), p. 4)}
$$

#### 2. 对算子的假设

- **Assumptions 1–3, 5（pp. 3, 5）**：$F : \mathcal{H} \to \mathbb{R}$ 凸、$L$-光滑，解集 $X^\star \neq \emptyset$ ；Assumption 5（无约束或存在驻点极小元）$\exists x^\star \in X^\star, \nabla F(x^\star) = 0$ 。

#### 3. 对噪声和查询方式的假设

- **Assumption 4（p. 5）**：无偏随机梯度满足条件 $(a,b,c)$ 界 $\mathbb{E}_k[\lVert \widehat{\nabla}_k F(X_k) \rVert^2] \le a \Delta(X_k) + b \lVert \nabla F(X_k) \rVert^2 + c$ 。
- **是否使用 same-sample**：**否**（单点随机梯度）。
- **Batch 是否增长及精确增长率**：**否**（单样本，无增长 batch）。

#### 4. 主定理的结论句

- **Theorem 3.1（Almost-sure last-iterate lower bounds for SGD, p. 5）原文**：

> "(i) Let $\mathcal{H} = \mathbb{R}^2$ and $X = [0,1] \times [-2,2]$. Then, there exists an objective $F$ satisfying Assumptions 1–3 with the prescribed $L$, a first order oracle satisfying Assumption 4 and $x_1 \in X$ such that for every $(\Gamma_k)_{k\ge 1} \in \mathcal{S}_{\mathrm{fin}}$ and every $p \gt 0$, the iterates generated by eq. (2.1) satisfy $\Delta(X_k) \notin o_{\mathrm{a.s.}}((\log(e+k))^{-p} \cdot k^{-1/4})$.
> (ii) Let $\mathcal{H} = X = \mathbb{R}^2$. Then, ... for every $(\Gamma_k)_{k\ge 1} \in \mathcal{S}_\alpha$ and every $p \gt 0$, the iterates generated by eq. (2.1) satisfy $\Delta(X_k) \notin o_{\mathrm{a.s.}}((\log(e+k))^{-p} \cdot k^{-1/3})$."

- **Theorem 3.2（匹配上界, p. 6）**：存在确定性步长使 $\Delta(X_k) \in o_{\mathrm{a.s.}}([\log(k+t_0)]^{1/2+\eta} (k+t_0)^{-1/4})$ （约束一般情形）与 $o_{\mathrm{a.s.}}([\log(k+t_0)]^{1/3+\eta} (k+t_0)^{-1/3})$ （Assumption 5 情形）。
- **性质标注**：almost-sure last-iterate 下界与匹配上界（针对凸极小化单样本投影 SGD，非单调算子、非任意算法信息论下界、非增长 batch）；无迭代点收敛。

---

### [21] `Gibali_Ogwo_Shehu_2026.txt` — Double Inertial Stochastic Relaxed Forward-Backward-Forward Algorithm

- **Title**: Double Inertial Stochastic Relaxed Forward-Backward-Forward Algorithm
- **Authors**: Aviv Gibali, Grace Nnennaya Ogwo, Yekini Shehu
- **arXiv / DOI / Version / Date**: *Optimization Eruditorum* 3 (2026), No. 3, pp. 183–208，`DOI:10.69829/oper-026-0303-ta04`（全文 26 页）
- **可能相关声明**: C1, C3, C4

#### 1. 算法的迭代式

- **Algorithm 1 (`DI-SRIFBF`, Section 3, p. 5 / j. p. 187)**：双惯性松弛随机 FBF，每步抽取两组独立 mini-batch 样本求 $V_k, W_k$ （大小 $m_k$ ）：

$$
p_k = x_k + \beta_k(x_k - x_{k-1}), \qquad y_k = p_k + \gamma_k(p_k - p_{k-1}),
$$

$$
z_k = J_{\lambda_k A}(y_k - \lambda_k V_k), \qquad x_{k+1} = \rho_k\left(z_k - \lambda_k(W_k - V_k)\right) + (1 - \rho_k) y_k. \qquad \text{(Algorithm 1, p. 5)}
$$

注：Theorem 4.8（p. 11）强制要求惯性系数**可和** $\sum \beta_k \lt \infty$ 、 $\sum \gamma_k \lt \infty$ 且单调非增（Assumption 4.6, p. 9），并非 Nesterov 型 $1 - \alpha/(k+\alpha)$ 动量。

#### 2. 对算子的假设

- **Section 2（p. 4 / j. p. 186）**：可分实 Hilbert 空间 $\mathcal{H}$ 上 $A : \mathcal{H} \to 2^{\mathcal{H}}$ maximally monotone，$V$ monotone 且 $L$-Lipschitz continuous（Assumption 2.2(iii)）。

#### 3. 对噪声和查询方式的假设

- **Assumption 2.2（p. 4 / j. p. 186）原文**：`"(i) \mathbb{E}[V_\xi(x)] = V(x); (ii) \mathbb{E}[\lVert V_\xi(x) - V(x) \rVert^2] \le \sigma^2; (iii) V is L-Lipschitz. The samples \xi_{k,i} and \xi'_{k,i} are i.i.d. with distribution P and independent of \mathcal{F}_{k-1}."`
- **是否使用 same-sample**：**否**（p. 5 明确写明 `"The use of two separate batches is deliberate"`）。
- **Batch 是否增长及精确增长率**：**是**。记 $\delta_k := \sigma^2 / m_k$ ；Theorem 4.8 与 Theorem 5.1(5.1) 要求 $\sum \delta_k \lt \infty$ （Remark 5.3 p. 13 注记如 $m_j \propto j^a, a \gt 1$ ）；迭代差速率 (5.2) 要求 $\delta_j = O(1/j^2)$ 即 $m_j = \Omega(j^2)$ 。

#### 4. 主定理的结论句

- **Theorem 4.8（Almost sure weak convergence, p. 11 / j. p. 193）原文**：

> "Theorem 4.8 (Almost sure weak convergence). Assume Assumption 4.6, $\sum \beta_k \lt \infty$, $\sum \gamma_k \lt \infty$, $\rho \in (0, 2)$, $\lambda$ satisfying (4.2), and $\sum \delta_k \lt \infty$. Then $\{x_k\}$ converges weakly almost surely to an $S$-valued random variable."

- **Theorem 5.1（Rate for discrete velocity, p. 12 / j. p. 194，eqs. (5.1)–(5.2)）原文**：

$$
\mathbb{E}\left[\inf_{0 \le j \le k} \lVert z_j - y_j \rVert^2\right] = O(1/k); \qquad \text{若 } \delta_j = O(1/j^2), \text{ 则 } \mathbb{E}\left[\inf_{0 \le j \le k} \lVert x_{j+1} - x_j \rVert^2\right] = O(1/k). \qquad \text{(eqs. (5.1)–(5.2), p. 12)}
$$

- **性质标注**：期望 best-iterate $O(1/k)$ 平方残差速率（无 a.s. 速率，Remark 5.4 p. 13 明确指出确定性才得 $o(1/k)$ ）；含 Hilbert 空间迭代点 a.s. 弱收敛；无下界。

---

### [22] `2609.31303.txt` — Geometric Moment Contraction for Stochastic Nesterov Acceleration: Stationarity, Heavy Tails, and Initialization-Robust Limit Theory

- **Title**: Geometric Moment Contraction for Stochastic Nesterov Acceleration: Stationarity, Heavy Tails, and Initialization-Robust Limit Theory
- **Authors**: Wei Biao Wu
- **arXiv / DOI / Version / Date**: `arXiv:2609.31303v1`（25 Sep 2026，全文 59 页）
- **可能相关声明**: C1（常数参数随机 Nesterov 递推），危险情形 2

#### 1. 算法的迭代式

- **eq. (1)（p. 2）**：固定常数动量 $\beta \in [0, 1)$ 与固定常步长 $\gamma \gt 0$ 的随机 Nesterov 递推（无衰减阻尼、无方差缩减）：

$$
Y_k = \Theta_k + \beta(\Theta_k - \Theta_{k-1}), \qquad \Theta_{k+1} = Y_k - \gamma G(Y_k, X_{k+1}). \qquad \text{(eq. (1), p. 2)}
$$

#### 2. 对算子的假设

- **Assumption 2.1（Mean strong monotonicity, p. 8，eq. (6)）原文**：`"There is \mu > 0 such that \langle m(\theta) - m(\vartheta), \theta - \vartheta \rangle \ge \mu \lvert \theta - \vartheta \rvert^2, \ \theta, \vartheta \in \mathbb{R}^d."`
- **危险情形 2 记录（Section 2, p. 8）原文**：

> "The GMC arguments through Section 5.2, the mean-only certificate in Section 7.1, and their dependence and limit consequences use monotonicity and Lipschitz continuity, not that $G$ is a gradient. They therefore also apply to the same unconstrained extrapolated stochastic monotone-operator recursion. This observation does not assert a theorem for projected variational inequalities or proximal acceleration."（注：此处仅在 **mean strong monotonicity $\mu \gt 0$** 下成立，且结论为几何矩收缩至非退化稳态分布，非零残差收敛。）

#### 3. 对噪声和查询方式的假设

- **Assumption 2.2（Stochastic $L^p$ Lipschitz continuity, p. 8，eqs. (7)–(8)）**：对固定 $p \gt 1$ ， $\lVert G(\theta, X_0) - G(\vartheta, X_0) \rVert_p \le L_p \lvert \theta - \vartheta \rvert$ 且 $\sigma_p := \lVert G(\theta^\star, X_0) \rVert_p \lt \infty$ ，$(X_k)$ i.i.d.。
- **是否使用 same-sample**：**否**（算法每步独立单样本；同步耦合仅用于证明两条轨迹的收缩）。
- **Batch 是否增长及精确增长率**：**否**（单样本常步长，不收敛至零点）。

#### 4. 主定理的结论句

- **Theorem 4.1 & Corollary 4.2（pp. 12–13，eqs. (37)–(38)）与 Theorem 5.1（p. 14）**：在小步长区间（如 $p = 2$ 时 $0 \lt \gamma \lt \frac{2\mu(1-\beta)^2}{L_2^2(1-\beta+2\beta^2)}$ ）下，增强状态链存在唯一平稳分布 $\pi_{\gamma,\beta}$ ，满足几何矩收缩（GMC）及 $p$-Wasserstein 指数收敛 $W_{p, d_\eta}\{P^k(z, \cdot), \pi_{\gamma,\beta}\} \le C r_{\gamma,\beta,p}^k$ （eq. (38)），并导出样本均值 CLT 与高斯逼近（p. 29）。
- **性质标注**：分布层面的几何矩收缩与稳态极限理论（非优化零残差收敛）；无 a.s. 残差速率；无下界。

---

### [23] `2608.15966.txt` — A Banach-Space Theory of Markovian Halpern Iteration for Non-Expansive Maps

- **Title**: A Banach-Space Theory of Markovian Halpern Iteration for Non-Expansive Maps
- **Authors**: Ege C. Kaya, Arda Fazla, M. Berk Sahin, Abolfazl Hashemi
- **arXiv / DOI / Version / Date**: `arXiv:2608.15966v2`（25 Sep 2026，全文 36 页；同步投稿 ICLR 2027 `OpenReview:yDXgQtI0tf`）
- **可能相关声明**: C1, C2, C4, C5（注：ICLR 2027 摘要提及 $\Omega(\varepsilon^{-4})$ 下界，但 arXiv v2 全文未含该下界定理）

#### 1. 算法的迭代式

- **Hilbert 空间 Markovian PAGE-Halpern（Section 3.2, p. 4，eqs. (11)–(12)）**：设 $\beta_n = \frac{n}{n+1}$ 、 $p_n = \min\{1, \frac{2}{n+1}\}$ 、 $L_* \ge \max\{2, L_F\}$ ，对 $F := I - T$ 维护分段 Markov 块均值刷新 $R(x; \tau, S)$ 与同状态差分块均值 $D(x, z; \tau, S)$ （eq. (10)）：

$$
x_n = (1 - \beta_n) x_0 + \beta_n\left(x_{n-1} - \frac{1}{L_*} v_{n-1}\right), \qquad \text{(eq. (11), p. 4)}
$$

以概率 $p_n$ 令 $v_n = R(x_n; \tau, S_{1,n})$ ，以概率 $1 - p_n$ 令 $v_n = v_{n-1} + D(x_n, x_{n-1}; \tau, S_{2,n})$ （eq. (12), p. 4）。Section 4.2（eqs. (24)–(25), p. 6）给出一般 Banach 空间直接估计 $T x_n$ 的递归版本 $x_n = (1 - \beta_n) x_0 + \beta_n v_{n-1}$ 。

#### 2. 对算子的假设

- **Assumptions 2.1, 2.2, 2.4（p. 2）**：有限维赋范空间 $(\mathbb{R}^d, \lVert \cdot \rVert)$ 上 $T$ non-expansive 且 $\operatorname{Fix}(T) \neq \emptyset$ （Ass. 2.1）；有限状态遍历 Markov 链（Ass. 2.2）；迭代矩稳定 $\sup_{n\ge 0} \mathbb{E}\lVert x_n - x_0 \rVert^q \le R_q^q$ （Ass. 2.4，高概率部分改用路径有界 Condition 5.2, p. 8）。

#### 3. 对噪声和查询方式的假设

- **Condition 3.1（Hilbert 空间, p. 4，eqs. (8)–(9)）与 Condition 4.1（Banach 空间, p. 6，eqs. (21)–(22)）原文**：允许同一 Markov 状态 $Y$ 下两点查询 $\widehat{F}(x, Y), \widehat{F}(z, Y)$ ，满足平稳有界方差 $\sigma_F^2$ 与同状态均方差分界：

$$
\sum_{y \in \mathcal{Y}} \pi(y)\lVert \widehat{F}(x, y) - \widehat{F}(z, y) - (F(x) - F(z)) \rVert_2^2 \le L_F^2 \lVert x - z \rVert_2^2. \qquad \text{(eq. (9), p. 4)}
$$

- **是否使用 same-sample**：**是**（同状态两点差分块 $D(x, z; \tau, S)$ ）。
- **Batch 是否增长及精确增长率**：**是**，依赖目标精度参数 $\delta = \Theta(\varepsilon)$ 与当前位移。Lemma 3.2（eq. (13), p. 4）取刷新块 $S_{1,n} \ge \frac{C_V \sigma_F^2}{p_n \delta^2} \asymp n \varepsilon^{-2}$ ，差分块 $S_{2,n} \ge \max\{\frac{C_V L_F^2 \lVert x_n - x_{n-1} \rVert^2}{p_n^2 \delta^2}, \frac{C_B L_F \lVert x_n - x_{n-1} \rVert}{p_n^{3/2}\delta}, 1\}$ 。

#### 4. 主定理的结论句

- **Theorem 3.4（Hilbert 空间, p. 5，eqs. (18)–(20)）原文**：取 $\delta = \frac{\varepsilon}{20 C_1}$ 、 $N = \frac{2 C_0 L_* R}{\varepsilon}$ ，保证 $\mathbb{E}\lVert x_N - T x_N \rVert_2 = \mathbb{E}\lVert F(x_N) \rVert_2 \le \varepsilon$ ，期望 Markov 样本总数为 $O\left(\frac{C_V \sigma_F^2 L_* R + (L_* R)^3}{\varepsilon^3} + \frac{C_B (L_* R)^{5/2}}{\varepsilon^{5/2}}\right)$ 。
- **Theorem 4.3（Banach 空间, p. 7）与 Theorem 5.4（高概率, p. 8）**：在目标步数 $N = \Theta(\frac{\kappa}{\varepsilon}\log\frac{\kappa}{\varepsilon})$ 处分别以期望与至少 $1 - \eta$ 的概率保证 $\lVert x_N - T x_N \rVert \le \varepsilon$ ，样本复杂度为 $\tilde{O}(\varepsilon^{-3})$ 。
- **性质标注**：期望与高概率；预设步数 last iterate $x_N$ ；无 a.s. 速率；无迭代点收敛；arXiv v2 全文无新下界（p. 3 与 p. 16 仅引用 Bravo–Contreras 2026 的 $\Omega(\varepsilon^{-3})$ 下界；ICLR 2027 `yDXgQtI0tf` 摘要中新增一句提及 $\Omega(\varepsilon^{-4})$ 下界，该投稿 PDF 不可公开下载，记为摘要级差异）。

---

### [24] `2611.13872.txt` — LongTails: Automated Research in Optimization

- **Title**: LongTails: Automated Research in Optimization
- **Authors**: Alexander Tyurin, QuocViet Pham, Valentin Khrulkov, Ivan Oseledets
- **arXiv / DOI / Version / Date**: `arXiv:2611.13872v1`（10 Nov 2026，全文 119 页，含 Lean 4 形式化结果汇总表）
- **可能相关声明**: C1, C2, C4

#### 1. 算法的迭代式

- **未找到（PDF 正文与附录未给出显式迭代公式）**。PDF 为 Lean 4 自动发现定理的结果对照汇总表，其中与随机单调问题直接相关的 4 张表为：
  - **Table 75（`StochasticLipschitzMonotone`, p. 99）**：文字描述 `"Result (1) constructs batched inertial regularized extragradient, tuned using L, R, \sigma, \varepsilon"`（注明 `"uses growing batches instead of two calls per update; does not cover composite inclusions"`），算法具体代码仅存外部 Lean 4 仓库。
  - **Table 62（`StochasticCohypomonotoneInclusion`, p. 88）**：`RegularizedProxExtragradientCohypomonotone`（PDF 未给迭代式）。
  - **Table 20（`StochasticGeneralizedMonotone`, p. 49）** 与 **Table 63（`StochasticConstrainedGeneralizedMonotone`, p. 89）**：均未在 PDF 中给出显式迭代公式。

#### 2. 对算子的假设

- **Table 75（p. 99）原文**：`"In a finite-dimensional real Hilbert space with its Borel structure, F is monotone and globally L-Lipschitz, and F(x^\star) = 0 with \lVert x_0 - x^\star \rVert \le R."`
- **Table 62（p. 88）**：$F$ 为 $L$-Lipschitz、$G$ 单调、$\rho$-cohypomonotone inclusion（要求 $\rho \lt 1/(2L)$ ）。
- **Tables 20 & 63（pp. 49, 89）**：$(L_0, L_1)$-generalized Lipschitz 连续单调算子。

#### 3. 对噪声和查询方式的假设

- **Table 75（p. 99）原文**：`"The jointly measurable oracle g has integrable values and squared errors, \int g(x, \omega)\,dp = F(x) and \int \lVert g(x, \omega) - F(x) \rVert^2 dp \le \sigma^2. Samples are IID with marginal probability law p and joint law P."`
- **是否使用 same-sample**：Table 75 明确说明 `"needs only mean regularity and fresh samples"`（**否**）。
- **Batch 是否增长及精确增长率**：Table 75 明确说明 `"uses growing batches"` 且参数依赖已知 $(L, R, \sigma, \varepsilon)$ ，但 PDF 中 **未找到** 具体 batch 增长公式。

#### 4. 主定理的结论句

- **Table 75（`InertialMonotoneResidual`, p. 99）原文**：目标为 $\int \lVert F(z(\xi)) \rVert^2 dP(\xi) \le \varepsilon^2$ ，总随机算子调用复杂度为：

$$
O\left(1 + \frac{LR}{\varepsilon} + \frac{\sigma^2}{\varepsilon^2} \ell^2\right), \qquad \ell := 1 + \log(1 + LR/\varepsilon). \qquad \text{(Table 75, p. 99)}
$$

- **Table 62（p. 88）**：达到 $\int \lVert F(\bar{x}) + u \rVert dP \le \varepsilon$ 的复杂度为 $O\left(\tau^{-8}\left(1 + \frac{LR}{\varepsilon} + \frac{\sigma^2}{\varepsilon^2}\right)[\ell + \log(1/\tau)]^4\right)$ （$\tau = 1 - 2\rho L$ ）。
- **Tables 20 & 63（pp. 49, 89）**：以概率 $\ge 1 - \delta$ 达到残差 $\le \varepsilon$ ，复杂度为 $\tilde{O}(L_0 R / \varepsilon + \sigma^2 / \varepsilon^2)$ 阶（含多项式 $L_1 R$ 与 $\log(1/\delta)$ 因子）。
- **性质标注**：Table 75 与 62 为期望有限预算复杂度（参数依赖目标 $\varepsilon$ ），Tables 20 与 63 为高概率有限预算复杂度；全文针对随机单调问题均无 almost-sure 速率、无迭代点收敛、无下界（PDF 中出现的 `almost surely` 均指确定性算法在 Lean 4 概率接口下的平凡路径成立，p. 3–4, 32, 61, 98–99, 112）。

---

### [25] `2509.19561.txt` — Inexact and Stochastic Gradient Optimization Algorithms with Inertia and Hessian Driven Damping

- **Title**: Inexact and Stochastic Gradient Optimization Algorithms with Inertia and Hessian Driven Damping
- **Authors**: Harsh Choudhary, Jalal Fadili, Vyacheslav Kungurtsev
- **arXiv / DOI / Version / Date**: `arXiv:2509.19561v2 [math.OC] 12 Sep 2026`；首页日期 `September 15, 2026`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（带惯性与 Hessian-driven damping 的随机梯度算法 S-IGAHD）、C2（目标值与梯度范数的期望及 a.s. 速率）、C3（条件性弱收敛，Remark 3.3 与 Theorem 3.2）、C4（增长 mini-batch 条件）。

#### 1. 算法的迭代式

- **确定性误差算法 Algorithm 1（I-IGAHD，p. 4，eqs. (5)–(6)）**：

> Input: Initial point $x_1 = x_0 \in H$, step-sizes $s_k \in ]0, 1/L]$, parameters $(\alpha, \beta_k)$ satisfying $\alpha \ge 3$, $0 \le \beta_k \lt \frac{\sqrt{s_k}}{2}$.
> For $k = 1, 2, \dots$: Set $\alpha_k = 1 - \alpha/k$,

$$
y_k = x_k + \alpha_k (x_k - x_{k-1}) - \beta_k \sqrt{s_k} (\nabla f(x_k) + M_k^x) + \beta_{k-1} \sqrt{s_{k-1}} \left(1 - \frac{1}{k}\right) (\nabla f(x_{k-1}) + M_{k-1}^x), \quad \text{(5)}
$$

$$
x_{k+1} = y_k - s_k (\nabla f(y_k) + M_k^y). \quad \text{(6)}
$$

- **随机算法 Algorithm 2（S-IGAHD，p. 17，eqs. (39)–(42)）**：

> Input: Initial point $x_0 \in H$, step-sizes $s_k \in ]0, 1/L]$, parameters $(\alpha, \beta_k)$ satisfying $\alpha \ge 3$, $0 \lt \beta_k \lt \frac{\sqrt{s_k}}{2}$, and sizes of the minibatches $(N_k^x)_{k\in\mathbb{N}}$, $(N_k^{x^-})_{k\in\mathbb{N}}$ and $(N_k^y)_{k\in\mathbb{N}}$;
> 1: for $k = 1, 2, \dots$ do
> 2: Set $\alpha_k = 1 - \frac{\alpha}{k}$.
> 3: Draw independent samples $(\zeta_i^x)_{i\in[N_k^x]} \sim_{\text{iid}} \mu$, $(\zeta_i^{x^-})_{i\in[N_k^{x^-}]} \sim_{\text{iid}} \mu$.
> 4: Compute gradient estimates

$$
G_k^x = \frac{1}{N_k^x} \sum_{i=1}^{N_k^x} \nabla F(x_k, \zeta_i^x), \qquad G_k^{x^-} = \frac{1}{N_k^{x^-}} \sum_{i=1}^{N_k^{x^-}} \nabla F(x_{k-1}, \zeta_i^{x^-}) \quad \text{(39)}
$$

> 5: Update,

$$
y_k = x_k + \alpha_k (x_k - x_{k-1}) - \beta_k \sqrt{s_k} G_k^x + \beta_k \sqrt{s_{k-1}} \left(1 - \frac{1}{k}\right) G_k^{x^-} \quad \text{(40)}
$$

> 6: Draw another independent sample $(\zeta_k^y)_{i\in[N_k^y]} \sim_{\text{iid}} \mu$ and compute

$$
G_k^y = \frac{1}{N_k^y} \sum_{i=1}^{N_k^y} \nabla F(y_k, \zeta_i^y). \quad \text{(41)}
$$

> 7: Update,

$$
x_{k+1} = y_k - s_k G_k^y. \quad \text{(42)}
$$

（原文 eq. (40) 中第 4 项系数印为 $\beta_k \sqrt{s_{k-1}}(1-1/k)$，后文分析 eq. (49) p. 18 与 eq. (52) p. 18 中写为 $\beta_{k-1}$。）

#### 2. 对算子的假设

- **Standing assumptions $(H_f)$（p. 1）**：

> Throughout the paper, we make the following standing assumptions:
> $(H_f)$: $f$ is a convex smooth function on $H$, $\nabla f$, the gradient of $f$, is $L$-Lipschitz continuous, and $S := \operatorname{argmin}_H f \neq \emptyset$.

- **随机目标函数假设（Section 3，pp. 15–16，eqs. (35)–(36)）**：

> We assume that $\nabla f(x) = \mathbb{E}_{\zeta\sim\mu}[\nabla F(x, \zeta)]$ (35), where
> - $F(x, \cdot)$ is $\mu$-integrable for each $x \in H$;
> - $F(\cdot, \xi)$ is continuously differentiable and convex for each $\xi$;
> - $\exists l : \Xi \to \mathbb{R}_+$ such that

$$
\mathbb{E}_{\zeta\sim\mu}[l(\zeta)^2] \lt +\infty \quad \text{and} \quad \text{for every } \zeta \in \Xi, \quad \lVert \nabla F(x, \zeta) - \nabla F(z, \zeta) \rVert \le l(\zeta) \lVert x - z \rVert, \quad \forall x, z \in H. \quad \text{(36)}
$$

- **迭代点弱收敛附加假设（Section 3.3 / Theorem 3.2，pp. 23–24，eq. (64)）**：要求 $H$ 为可分实 Hilbert 空间，满足

$$
\mathbb{E}[\lVert \nabla F(0, \zeta) \rVert^2] \lt \infty, \quad \text{(64)}
$$

并额外先验假设：

> Suppose that $(x_k)_{k\in\mathbb{N}}$ is almost surely bounded. (Theorem 3.2, p. 24)

#### 3. 对噪声和查询方式的假设

- **噪声定义与条件无偏性（p. 16，eqs. (37)–(38)）**：$M_k^x = G_k^x - \nabla f(x_k)$，$M_k^{x^-} = G_k^{x^-} - \nabla f(x_{k-1})$，$M_k^y = G_k^y - \nabla f(y_k)$（eq. (37)）；$\mathcal{F}_k = \sigma(x_i, \omega_{i-1} \mid i \le k)$；

$$
\mathbb{E}[M_k^x \mid \mathcal{F}_k] = 0, \qquad \mathbb{E}[M_k^{x^-} \mid \mathcal{F}_k] = 0, \qquad \mathbb{E}[M_k^y \mid \mathcal{F}_k] = 0. \quad \text{(38)}
$$

- **条件二阶矩记号（p. 17，eq. (43)）**：$\sigma_{x^-,k} = \mathbb{E}[\lVert M_k^{x^-} \rVert^2 \mid \mathcal{F}_k]^{1/2}$，$\sigma_{x,k} = \mathbb{E}[\lVert M_k^x \rVert^2 \mid \mathcal{F}_k]^{1/2}$，$\sigma_{y,k} = \mathbb{E}[\lVert M_k^y \rVert^2 \mid \mathcal{F}_k]^{1/2}$。
- **是否使用 same-sample**：**否**。Algorithm 2（p. 17）每步对 $x_k$、$x_{k-1}$、$y_k$ 分别抽取 3 组独立 i.i.d. mini-batch 样本 $(\zeta_i^x)$、$(\zeta_i^{x^-})$、$(\zeta_i^y)$。
- **是否要求 batch 增长及精确增长率**：**是**，随定理不同有 3 组递增条件：
  1. **Theorem 3.1(i)–(iii)（p. 18，条件 $(K_2)$）**：

$$
(s_k k \sigma_{x,k})_{k\in\mathbb{N}} \in \ell_+^2(\mathcal{F}), \qquad (s_k k \sigma_{x^-,k})_{k\in\mathbb{N}} \in \ell_+^2(\mathcal{F}), \qquad (s_k k \sigma_{y,k})_{k\in\mathbb{N}} \in \ell_+^2(\mathcal{F}). \quad (K_2)
$$

  > Remark 3.2 (p. 19): "When the gradients are bounded ($\mathbb{P}$-a.s.) (e.g., logistic loss, or if the sequences are a priori bounded ($\mathbb{P}$-a.s.)), then for $(K_2)$ to hold, it follows from (44), (45) and (46) that it is sufficient to assume that $\sum_{k\in\mathbb{N}} \frac{s_k^2 k^2}{N_k} \lt +\infty$, where $N_k = \min(N_k^x, N_k^{x^-}, N_k^y)$. ... For instance, one needs $N_k$ to grow at least as $k^{3-\epsilon}$ if $s_k = s_0/(k+1)^\epsilon$ for $\epsilon \in ]0, 1/2]$ and $s_0 \gt 0$."（常步长 $s_k \equiv s$ 时需 $\sum k^2/N_k \lt \infty$，即 $N_k$ 增长快于 $k^3$。）
  2. **Theorem 3.1(iv)（p. 19，条件 $(K_2^+)$，常步长 $s_k \equiv s$）**：

$$
\left(k \mathbb{E}[\lVert M_k^x \rVert^2]^{1/2}\right)_{k\in\mathbb{N}} \in \ell_+^1, \qquad \left(k \mathbb{E}[\lVert M_k^{x^-} \rVert^2]^{1/2}\right)_{k\in\mathbb{N}} \in \ell_+^1, \qquad \left(k \mathbb{E}[\lVert M_k^y \rVert^2]^{1/2}\right)_{k\in\mathbb{N}} \in \ell_+^1. \quad (K_2^+)
$$

  （对应 $\sum k / \sqrt{N_k} \lt \infty$，即 $N_k$ 增长快于 $k^4$。）
  3. **Theorem 3.2（p. 24，基于 LIL）**：设 $N_k = \min(N_k^x, N_k^{x^-}, N_k^y)$，要求

$$
\sum_{k\in\mathbb{N}} s_k k \sqrt{\frac{\log(\log(N_k))}{N_k}} \lt +\infty.
$$

  （常步长时 $N_k$ 增长快于 $k^4 \log\log k$。）

#### 4. 主定理的结论句

- **Theorem 3.1（pp. 18–19，eqs. (50)–(55)）原文**：

> (i) We have the following convergence rates on the objective values:

$$
f(x_k) - \min_H f = O\left(\frac{1}{s_k k^2}\right) \quad \text{as } k \to \infty \quad (\mathbb{P}\text{-a.s.}), \quad \text{(50)}
$$

$$
\mathbb{E}\left[f(x_k) - \min_H f\right] \le \frac{\frac{(\alpha-1)^2}{2}\operatorname{dist}(x_0, S)^2 + \sum_{i=1}^k i^2 e_i}{s_k (k-1)^2}, \quad \text{(51)}
$$

> where $e_k := 4\beta_k^2 s_k \sigma_{x,k}^2 + \beta_{k-1}^2 s_{k-1} \sigma_{x^-,k}^2 + 4 s_k^2 \sigma_{y,k}^2$ (52).
> (ii) The gradient sequence obeys the summability properties:

$$
\sum_{k\in\mathbb{N}} s_k k^2 \mathbb{E}[\lVert \nabla f(y_k) \rVert^2 \mid \mathcal{F}_k] \lt +\infty \ (\mathbb{P}\text{-a.s.}), \quad \sum_{k\in\mathbb{N}} s_k k^2 \mathbb{E}[\lVert \nabla f(y_k) \rVert^2] \lt +\infty \ \text{and} \ \sum_{k\in\mathbb{N}} s_k k^2 \mathbb{E}[\lVert \nabla f(x_k) \rVert^2] \lt +\infty. \quad \text{(53)}
$$

> Thus,

$$
\lVert \nabla f(y_k) \rVert^2 = o\left(\frac{1}{s_k k^2}\right) \ (\mathbb{P}\text{-a.s.}) \quad \text{and} \quad \lVert \nabla f(x_k) \rVert^2 = o\left(\frac{1}{s_k k^2}\right) \ (\mathbb{P}\text{-a.s.}). \quad \text{(54)}
$$

> (iii) If, moreover, $\alpha \gt 3$, then $\sum_{k\in\mathbb{N}} s_k k (f(x_k) - \min_H f) \lt +\infty$ ($\mathbb{P}$-a.s.) (55).
> (iv) Suppose also that $\alpha \gt 3$, $s_k \equiv s \in ]0, 1/L]$, $\beta_k \equiv \beta \in ]0, \frac{\sqrt{s}}{2}[$, and $(K_2)$ is replaced by $(K_2^+)$. Then (a) $\sup_{k\in\mathbb{N}} k \mathbb{E}[\lVert x_k - x_{k-1} \rVert] \lt +\infty$; (b) $\sum_{k\in\mathbb{N}} k \mathbb{E}[\lVert x_k - x_{k-1} \rVert^2] \lt +\infty$ and thus $k \lVert x_k - x_{k-1} \rVert^2 \to 0$ ($\mathbb{P}$-a.s.); (c) $\mathbb{E}[f(x_k) - \min_H f] = o(1/k^2)$ and $\mathbb{E}[\lVert x_k - x_{k-1} \rVert] = o(1/k)$ as $k \to +\infty$.

- **Remark 3.3（p. 20）原文**：

> "Consequently, the weak convergence of the iterates of the stochastic Algorithm 2 remains an open question. Nevertheless, under the additional assumption that the iterates are almost surely bounded, one can show almost weak convergence of the iterates."

- **Theorem 3.2（p. 24）原文**（在额外假设 $(x_k)_{k\in\mathbb{N}}$ a.s. 有界下）：

> "(i) $f(x_k) - \min_H f = O(1/(s_k k^2))$ as $k \to \infty$ ($\mathbb{P}$-a.s.). (ii) $\sum_{k\in\mathbb{N}} s_k k^2 \lVert \nabla f(y_k) \rVert^2 \lt +\infty$ ($\mathbb{P}$-a.s.). If $\inf_{k\in\mathbb{N}} s_k \gt 0$, then $\sum_{k\in\mathbb{N}} k^2 \lVert \nabla f(x_k) \rVert^2 \lt +\infty$ and $\sum_{k\in\mathbb{N}} k^2 \lVert \nabla f(y_k) \rVert^2 \lt +\infty$ ($\mathbb{P}$-a.s.). Suppose now that $\alpha \gt 3$. Then (iii) $\sum_{k\in\mathbb{N}} s_k k (f(x_k) - \min_H f) \lt +\infty$ ($\mathbb{P}$-a.s.). (iv) If $s_k \equiv s \gt 0$, then (a) $\sup_{k\in\mathbb{N}} k \lVert x_k - x_{k-1} \rVert \lt +\infty$ ($\mathbb{P}$-a.s.); (b) $\sum_{k\in\mathbb{N}} k \lVert x_k - x_{k-1} \rVert^2 \lt +\infty$ ($\mathbb{P}$-a.s.); (c) $(x_k)_{k\in\mathbb{N}}$ converges weakly ($\mathbb{P}$-a.s.) to an $S$-valued random variable."

- **性质标注**：
  - 概率类型：**期望 + almost sure（a.s.）**（无高概率界）。
  - 迭代类型：**last iterate**（$x_k, y_k$）。
  - 迭代点收敛：**一般情形未证**（Remark 3.3, p. 20）；**条件性成立**（Theorem 3.2(iv)(c), p. 24 需先验假设迭代序列 a.s. 有界及 LIL 批次条件，给出 a.s. 弱收敛）。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a)（附录/Remark 中隐藏的单调算子 a.s. 速率）**：全文（含 Appendices A–B 与 Remarks 2.1–2.2, 3.1–3.3）检索未发现。
- **危险情形 (b)（声称凸优化/不动点结论可直接推广到单调方程/包含）**：全文（含附录与 Remark）检索未发现。全篇仅研究光滑凸极小化 $\min_{x\in H} f(x)$，正文及附录未出现 monotone operator / monotone equation / monotone inclusion。
- **危险情形 3**：未命中（作者为 Choudhary, Fadili, Kungurtsev，日期 2026-09-12）。

---

### [26] `2611.11277.txt` — Variance-Reduced Stochastic Hessian-Driven Nesterov Acceleration with Adam-Style Preconditioning

- **Title**: Variance-Reduced Stochastic Hessian-Driven Nesterov Acceleration with Adam-Style Preconditioning
- **Authors**: Yaxin Yu, Long Chen, Minfu Feng
- **arXiv / DOI / Version / Date**: `arXiv:2611.11277v1 [math.OC] 8 Nov 2026`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（STORM 递推方差缩减 + Hessian-driven Nesterov 加速 + Adam 风格预处理）、C4（same-sample 双查询 + 梯度噪声均方光滑性 $L_\delta$）。

#### 1. 算法的迭代式

- **Scalar VR-Adam-SHANG（eqs. (8a)–(8f) 与 Algorithm 1，p. 5）**：设 $B_R = \{y \in \mathbb{R}^d : \lVert y \rVert \le R/2\}$，初始化 $x_0, x_0^+, y_0 \in B_R$，$p_0 = 2L$，$\rho_0 = 0$。对 $k = 0, \dots, K-1$：取 $\tilde{\alpha}_k = 2/(k+4)$，$\alpha_k = \tilde{\alpha}_k / (1 - \tilde{\alpha}_k)$，$\gamma_k = \tilde{\alpha}_k / R^2$，$\eta_{k+1} = 2 \tilde{\alpha}_k^2$，当 $k \ge 1$ 时 $\rho_k = 1 - \tilde{\alpha}_k$，执行：

$$
x_{k+1} = \frac{x_k^+ + \alpha_k y_k}{1 + \alpha_k}, \quad \text{(8a / Alg. 1 line 5)}
$$

$$
g_{k+1} = \nabla f(x_{k+1}, \xi_{k+1}) + \rho_k \left(g_k - \nabla f(x_k, \xi_{k+1})\right) \quad (k \ge 1; \ g_1 = \nabla f(x_1, \xi_1)), \quad \text{(8b)}
$$

$$
p_{k+1} = \frac{1}{2} \left( (1 - \tilde{\alpha}_k) p_k + \sqrt{(1 - \tilde{\alpha}_k)^2 p_k^2 + 4 \tilde{\alpha}_k \gamma_k \lVert g_{k+1} \rVert^2} \right), \quad \text{(8c / Alg. 1 line 9)}
$$

$$
y_{k+1/2} = y_k - \tilde{\alpha}_k p_{k+1}^{-1} g_{k+1}, \qquad y_{k+1} = \operatorname{argmin}_{y \in B_R} \lVert y - y_{k+1/2} \rVert^2, \quad \text{(8d)–(8e)}
$$

$$
x_{k+1}^+ = x_{k+1} - \eta_{k+1} p_{k+1}^{-1} g_{k+1}. \quad \text{(8f)}
$$

- **Diagonal VR-Adam-SHANG（Algorithm 2，eqs. (42a), (43)，p. 14）**：将 $B_R$ 替换为 $H_R = [-R/2, R/2]^d$，$P_0 = 2LI$，并令 $G_{k+1}^2 = \operatorname{diag}(g_{k+1}^{\cdot 2})$，

$$
P_{k+1} = \frac{1}{2} \left[ (1 - \tilde{\alpha}_k) P_k + \left( (1 - \tilde{\alpha}_k)^2 P_k^2 + 4 \tilde{\alpha}_k \gamma_k G_{k+1}^2 \right)^{1/2} \right], \quad \text{(43)}
$$

辅助步与校正步以 $P_{k+1}^{-1} g_{k+1}$ 替换 $p_{k+1}^{-1} g_{k+1}$，并将 $y_{k+1/2}$ 逐坐标截断至 $H_R$。

#### 2. 对算子的假设

- **问题形式（p. 1，eq. (1)）**：$\min_{x \in \mathbb{R}^d} f(x)$，$f(x) := \mathbb{E}_{\xi \sim \mathcal{D}}[f(x, \xi)]$，存在极小点 $x^\star$。
- **凸性与光滑性（p. 4，eq. (5)）**：

> We impose convexity and an $L$-Lipschitz gradient on the mean objective:

$$
D_f(x, y) \ge 0, \qquad \lVert \nabla f(x) - \nabla f(y) \rVert \le L \lVert x - y \rVert, \qquad x, y \in \mathbb{R}^d. \quad \text{(5)}
$$

- **有界包含假设（p. 5；p. 14）**：需已知半径 $R \gt 0$ 满足 $\lVert x^\star \rVert \le R/2$（即 $x^\star \in B_R$，scalar 版）或 $\lVert x^\star \rVert_\infty \le R/2$（即 $x^\star \in H_R$，diagonal 版）。

#### 3. 对噪声和查询方式的假设

- **Assumptions 1–3（p. 4，eqs. (6)–(7)）原文**：

> Let $\mathcal{F}_k$ be the sigma-field generated by initialization and the history through step $k$. Draw $\xi_{k+1} \sim \mathcal{D}$ independently of $\mathcal{F}_k$ and write $\mathbb{E}_k[\cdot] := \mathbb{E}[\cdot \mid \mathcal{F}_k]$.
> **Assumption 1 (Unbiasedness).** $\mathbb{E}_k[\nabla f(x, \xi_{k+1})] = \nabla f(x)$.
> **Assumption 2 (Coordinatewise bounded variance).** There are $\sigma_i \ge 0$, with $\sigma^2 := \sum_{i=1}^d \sigma_i^2$, such that

$$
\mathbb{E}_k\left[ (\nabla f(x, \xi_{k+1}) - \nabla f(x))_i^2 \right] \le \sigma_i^2, \qquad i = 1, \dots, d. \quad \text{(6)}
$$

> **Assumption 3 (Mean-square smoothness of gradient noise).** There is $L_\delta \ge 0$ such that, for all $x, y \in \mathbb{R}^d$,

$$
\mathbb{E}_\xi \left\lVert \nabla f(x, \xi) - \nabla f(y, \xi) - (\nabla f(x) - \nabla f(y)) \right\rVert^2 \le L_\delta^2 \lVert x - y \rVert^2. \quad \text{(7)}
$$

- **是否使用 same-sample**：**是**。STORM 型递推式 (8b) 在第 $k \ge 1$ 步使用同一样本 $\xi_{k+1}$ 分别计算 $\nabla f(x_{k+1}, \xi_{k+1})$ 与 $\nabla f(x_k, \xi_{k+1})$。原文 p. 6 明确陈述：

> "The first iteration uses one stochastic gradient evaluation; each later iteration uses two with the same fresh sample or minibatch. The total is $2K - 1$ gradient-oracle calls."

- **是否要求 batch 增长及精确增长率**：**否**。理论为固定单样本（或固定 mini-batch，实验部分 p. 19 使用固定 $B = 64$），无 batch 增长，无 full-gradient refresh。

#### 4. 主定理的结论句

- **Theorem 1（p. 10，eq. (32)）与 Corollary 1（p. 11，eqs. (36)–(37)）原文**（记 $U_k = g_k - \nabla f(x_k)$，$\mathcal{E}(z_k^+, P_k) = f(x_k^+) - f(x^\star) + \frac{1}{2} \lVert y_k - x^\star \rVert_{P_k}^2$）：

> **Corollary 1 (Polynomial-step stochastic rate).** Under the problem and initialization assumptions of Theorem 1, use the parameter coupling (31) with $p_0 = 2L$, $\tilde{\alpha}_k = 2/(k+4)$, $k \ge 0$ (35). Then the steps satisfy (30), and for every $K \ge 1$,

$$
\mathbb{E}\lVert U_K \rVert^2 \le \frac{4}{K+3}\left(\sigma + \frac{5}{\sqrt{2}} L_\delta R\right)^2, \quad \text{(36)}
$$

$$
\mathbb{E}[\mathcal{E}(z_K^+, P_K)] \le \frac{6 \mathbb{E}[\mathcal{E}(z_0^+, P_0)]}{(K+2)(K+3)} + \frac{8 R \sigma + 20 \sqrt{2} L_\delta R^2}{\sqrt{K+3}}. \quad \text{(37)}
$$

- **Theorem 2（p. 16，eqs. (55)–(56)，diagonal 版）原文**：

> "In particular, $P_0 = 2LI$ and $\tilde{\alpha}_k = 2/(k+4)$ satisfy (53). The mean-square gradient-estimation error satisfies (36) with $R$ replaced by $\sqrt{d} R$, and, for every $K \ge 1$,

$$
\mathbb{E}[\mathcal{E}(z_K^+, P_K)] \le \frac{6 \mathbb{E}[\mathcal{E}(z_0^+, P_0)]}{(K+2)(K+3)} + \frac{8\sqrt{d} R \sigma + 20\sqrt{2}\, d L_\delta R^2}{\sqrt{K+3}}." \quad \text{(56)}
$$

- **Corollary 3（p. 17，eq. (58)，非递推 $\rho_k = 0$）**：$\mathbb{E}[f(x_K^+) - f(x^\star)] \le \frac{6 \mathbb{E}[\mathcal{E}(z_0^+, P_0)]}{(K+2)(K+3)} + \frac{8R \sqrt{6d} \sqrt{9 L^2 d R^2 + \sigma^2}}{3\sqrt{K+2}}$。
- **性质标注**：
  - 概率类型：**仅期望**（无 a.s. 速率，无高概率界）。
  - 迭代类型：**last iterate**（$x_K^+$）。
  - 迭代点收敛：**无**。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a)（附录/Remark 中隐藏的单调算子 a.s. 速率）**：全文（含 Appendix A 与 Remark 1）检索未发现。
- **危险情形 (b)（声称凸优化/不动点结论可直接推广到单调方程/包含）**：全文（含附录与 Remark）检索未发现。全篇仅研究光滑凸极小化；`variational` 仅在参考文献 [19] 标题（p. 23）出现一次。
- **危险情形 3**：未命中（发布日期 2026-11-08，作者所属机构为 Sichuan University 与 UC Irvine，不属于 Boţ 组或 Tran-Dinh 组）。

---

### [27] `2511.12665.txt` — The iterates of FISTA converge even under inexact computations and stochastic gradients

- **Title**: The iterates of FISTA converge even under inexact computations and stochastic gradients
- **Authors**: Saverio Salzo
- **arXiv / DOI / Version / Date**: `arXiv:2511.12665v4 [math.OC] 23 Oct 2026`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（非精确随机 FISTA）、C2（目标值期望收敛速率）、C3（Hilbert 空间中迭代点 a.s. 弱收敛）。

#### 1. 算法的迭代式

- **Algorithm 1.3（Inexact FISTA，确定性误差，p. 5，eq. (1.2)）**：$x_0 = y_0 \in H$，$t_0 = 1$，$t_k \ge 1$，$t_k^2 - t_k \le t_{k-1}^2$，

$$
x_{k+1} \simeq_{\delta_k} \operatorname{prox}_{\gamma g}(y_k - \gamma (\nabla f(y_k) + b_k)), \qquad \beta_{k+1} = \frac{t_k - 1}{t_{k+1}}, \qquad y_{k+1} = x_{k+1} + \beta_{k+1} (x_{k+1} - x_k). \quad \text{(1.2)}
$$

- **Algorithm 1.5（Inexact stochastic FISTA，p. 7，eq. (1.7)）**：

> Let $(\gamma_k)_{k\in\mathbb{N}}$ be a sequence in $\mathbb{R}_{++}$ such that $\gamma_{k+1} \le \gamma_k$, for every $k \in \mathbb{N}$, let $\rho \in [1, +\infty[$ and let $(t_k)_{k\in\mathbb{N}} \in \mathbb{R}_+^{\mathbb{N}}$ be such that $t_0 = 1$, and for every integer $k \ge 1$, $t_k \ge 1$ and $t_k^2 - t_k \le t_{k-1}^2$. Let $(\delta_k)_{k\in\mathbb{N}}$ be a sequence in $\mathbb{R}_+$. Let Assumption 2(i)-(iv) hold and let $(\zeta_k)_{k\in\mathbb{N}}$ be a sequence of independent copies of $\zeta$. Let $x_0 = y_0 \in H$ and define for $k = 0, 1, \dots$:

$$
x_{k+1} = \operatorname{prox}_{\gamma_k g}^{\delta_k}\left(y_k - \gamma_k \hat{u}(y_k, \zeta_k)\right),
$$

$$
\beta_{k+1} = \frac{t_k - 1}{t_{k+1}},
$$

$$
y_{k+1} = x_{k+1} + \beta_{k+1}(x_{k+1} - x_k) + \frac{t_k}{t_{k+1}}\left(\frac{1}{\rho} - 1\right)(x_{k+1} - y_k). \quad \text{(1.7)}
$$

#### 2. 对算子的假设

- **Assumption 1（p. 1）原文**：

> **Assumption 1.** $H$ is a real Hilbert space, the function $f : H \to \mathbb{R}$ is convex and differentiable with Lipschitz continuous gradient, with constant $L \gt 0$, the function $g : H \to ]-\infty, +\infty]$ is extended real-valued, proper, convex and lower semicontinuous, and the set of minimizers of $F := f + g$ is nonempty.

（在随机情形 Assumption 2(ii), p. 5 中补充要求 $H$ 为 separable Hilbert space。）

#### 3. 对噪声和查询方式的假设

- **Assumption 2（pp. 5–6）原文**：
  - (i) $\zeta : \Omega \to Z$ is a random variable with values in $(Z, \mathcal{C})$ on $(\Omega, \mathcal{A}, \mathbb{P})$.
  - (ii) $H$ is separable and $\hat{u} : H \times Z \to H$ is $\mathcal{B}(H) \otimes \mathcal{C}$-measurable.
  - (iii) For every $x \in H$, $\lVert \hat{u}(x, \zeta) \rVert$ is square integrable and $\mathbb{E}[\hat{u}(x, \zeta)] = \nabla f(x)$.
  - (iv) $\Delta \subset \mathbb{R}_+$, $\Gamma \subset \mathbb{R}_{++}$ nonempty; for every $(\delta, \gamma) \in \Delta \times \Gamma$, there exists a measurable map $\operatorname{prox}_{\gamma g}^\delta : H \to H$ such that $\operatorname{prox}_{\gamma g}^\delta(y) \simeq_\delta \operatorname{prox}_{\gamma g}(y)$, $\forall y \in H$.
  - (v) For every $\gamma \in \Gamma$, $G_\gamma(y) = \frac{1}{\gamma}(y - \operatorname{prox}_{\gamma g}(y - \gamma \nabla f(y)))$ and $\widehat{G}_\gamma(y, z) = \frac{1}{\gamma}(y - \operatorname{prox}_{\gamma g}(y - \gamma \hat{u}(y, z)))$. There exists $(\rho, \sigma) \in [1, +\infty[ \times \mathbb{R}_+$ such that, for every $\gamma \in \Gamma$,

$$
(\forall y \in H) \quad \mathbb{E}\left[ \langle \widehat{G}_\gamma(y, \zeta), \hat{u}(y, \zeta) - \nabla f(y) \rangle \right] \le \left(1 - \frac{1}{\rho}\right) \mathbb{E}\left[ \lVert \widehat{G}_\gamma(y, \zeta) \rVert^2 \right] + \sigma^2.
$$

  - (vi) There exist $\tau, \chi \in \mathbb{R}_+$ such that, for every $\gamma \in \Gamma$,

$$
(\forall \delta \in \Delta)(\forall y \in H) \quad \delta \mathbb{E}[\lVert \hat{u}(y, \zeta) - \nabla f(y) \rVert] \le \delta \left( \tau \sqrt{\mathbb{E}[\lVert \widehat{G}_\gamma(y, \zeta) \rVert^2]} + \chi \right).
$$

  - **特例说明（Remark 1.4(iv), p. 6, eq. (1.5)；Corollary 3.15, p. 25, eq. (3.52)）**：光滑情形 $g = 0$ 时 Assumption 2(v) 等价于 $\mathbb{E}[\lVert \hat{u}(y, \zeta) - \nabla f(y) \rVert^2] \le (\rho - 1) \lVert \nabla f(y) \rVert^2 + \rho \sigma^2$（eq. (1.5)）；$\rho = 1, \sigma \gt 0$ 覆盖一致有界方差 $\mathbb{E}[\lVert \hat{u}(y, \zeta) - \nabla f(y) \rVert^2] \le \sigma^2$（eq. (3.52)）。
- **是否使用 same-sample**：**否**。每步在 $y_k$ 处仅使用单个独立样本 $\zeta_k$ 调用一次 $\hat{u}(y_k, \zeta_k)$。
- **是否要求 batch 增长及精确增长率**：**否**。无 batch 增长；在 $\sigma \gt 0$ 时通过递减步长 $\gamma_k \to 0$ 满足 $\gamma_k t_k^2 \to +\infty$ 且 $\sum_{k=0}^\infty \gamma_k^2 t_k^2 \lt +\infty$ 控制噪声（eq. (3.29), p. 20；Remark 3.16, p. 26 取 $\gamma_k = \gamma / (k^q (1 + \log k)^r)$）。

#### 4. 主定理的结论句

- **Theorem 3.13（p. 20，eqs. (3.28)–(3.29)）原文**：

> Suppose that Assumptions 1 and 2 hold with $\rho \ge 1$ and $\sigma, \tau, \chi \in \mathbb{R}_+$, $\Delta \subset \mathbb{R}_+$ nonempty set, and $\Gamma = ]0, 1/(\rho L)]$. Let $(x_k)_{k\in\mathbb{N}}$ be generated by Algorithm 1.5, with $\gamma_k \le 1/(\rho L)$ and $\delta_k \in \Delta$, for every $k \in \mathbb{N}$. ... Then, for every $x_* \in S_*$ and every integer $k \ge 1$,

$$
\mathbb{E}[F(x_k) - F_*] \le \frac{\rho}{2 \gamma_{k-1} t_{k-1}^2} \left[ \lVert x_0 - x_* \rVert + \sum_{i=0}^{k-1} c_{1,i} + \left(\sum_{i=0}^{k-1} c_{2,i}\right)^{1/2} \right]^2. \quad \text{(3.28)}
$$

> Moreover, suppose that $\gamma_k t_k^2 \to +\infty$, $\sum_{k=0}^{+\infty} t_k \delta_k \lt +\infty$, and ($\sum_{k=0}^{+\infty} \gamma_k^2 t_k^2 \lt +\infty$ if $\sigma \gt 0$; $\sum_{k=0}^{+\infty} \chi t_k^2 \delta_k \lt +\infty$ if $\sigma = 0$) (3.29). Then there exists an $S_*$-valued random vector $\bar{x}$ such that $x_k \rightharpoonup \bar{x}$ and $y_k \rightharpoonup \bar{x}$, a.s.

- **Remark 3.14（p. 25，$\sigma = 0$ 插值/强增长情形）原文**：取 $\gamma_k \equiv 1/(\rho L)$、$t_k \asymp k$、$\delta_k = 0$ 时，$\mathbb{E}[F(x_k) - F_*] \le \frac{2 \rho^2 L}{(k+1)^2} \lVert x_0 - x_* \rVert^2$，且 $x_k, y_k$ a.s. 弱收敛至共同极小点。
- **Corollary 3.15 & Remark 3.16（pp. 25–26，一致有界方差 $\sigma \gt 0, \rho = 1$）原文**：取 $t_k \asymp k$，$\gamma_k = \gamma / (k^{3/2} (1 + \log k)^r)$（$r \gt 1/2$）与 $\delta_k = O(k^{-p})$（$p \gt 2$）时：

$$
\mathbb{E}[F(x_k)] - F_* = O\left( \frac{(1 + \log k)^r}{k^{1/2}} \right), \quad \text{(3.56)}
$$

且 "there exists an $S_*$-valued random vector $\bar{x}$ such that $x_k \rightharpoonup \bar{x}$ and $y_k \rightharpoonup \bar{x}$, a.s."（注：Remark 3.16 eq. (3.57) 指出取 $r = 1/2$ 可得 $O((1+\log k)^{1/2}(1+\log(1+\log k))/k^{1/2})$，但 "the iterates are no longer ensured to converge"；另 Theorem 3.13 证明 p. 24 中给出能量 a.s. 有界，蕴含 $F(x_k) - F_* \to 0$ a.s.，未在定理陈述中宣称 a.s. 速率）。
- **性质标注**：
  - 概率类型：**目标值速率为期望**（证明中有能量 a.s. 有界）；**迭代点收敛为 a.s.**（无高概率界）。
  - 迭代类型：**last iterate**（$x_k, y_k$）。
  - 迭代点收敛：**是**（Hilbert 空间中 a.s. 弱收敛）。
  - 下界：**无**。

#### 危险情形核查（含 v4 核查）

- **v4 版本与修订说明核查**：首页标注 `arXiv:2511.12665v4 [math.OC] 23 Oct 2026`，PDF 正文与附录中无专门的 v4 修订日志（changelog）小节。
- **危险情形 (a) 与 (b)**：全文（含 Section 1–3、全部 Remarks 1.4, 2.2, 2.5, 3.2, 3.7–3.11, 3.14, 3.16 及 Appendix A.1）检索未发现。全篇仅研究复合凸极小化 $\min_{x\in H} f(x) + g(x)$；关键词 `monotone` 与 `inclusion` 仅在参考文献 [1] 和 [9] 的标题（p. 27）中各出现 1 次。正文 p. 8 明确说明本文分析路线与非扩张算子不动点迭代不同。
- **危险情形 3**：未命中（作者 Saverio Salzo，Sapienza Università di Roma / IIT）。

---

### [28] `2410.07870.txt` — Gradient Correlation is a Key Ingredient to Accelerate SGD with Momentum

- **Title**: Gradient Correlation is a Key Ingredient to Accelerate SGD with Momentum
- **Authors**: Julien Hermant, Marien Renaud, Jean-François Aujol, Charles Dossal, Aude Rondepierre
- **arXiv / DOI / Version / Date**: `arXiv:2410.07870v3 [math.OC] 11 Jun 2026`；页眉 `Published as a conference paper at ICLR 2025`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（SNAG，Stochastic Nesterov Accelerated Gradient）、C2（目标值期望速率及 a.s. $o(1/n^2)$ 速率）。

#### 1. 算法的迭代式

- **Algorithm 2（Stochastic Nesterov Accelerated Gradient, SNAG，p. 3）**：输入 $x_0 = z_0 \in \mathbb{R}^d$，$s \gt 0$，$\beta \in [0, 1]$，$(\alpha_n)_{n\in\mathbb{N}} \in [0, 1]^{\mathbb{N}}$，$(\eta_n)_{n\in\mathbb{N}} \in \mathbb{R}_+^{\mathbb{N}}$。对 $n = 0, 1, \dots, n_{\text{it}} - 1$：

$$
y_n = \alpha_n x_n + (1 - \alpha_n) z_n,
$$

$$
x_{n+1} = y_n - s \tilde{\nabla}_K(y_n),
$$

$$
z_{n+1} = \beta z_n + (1 - \beta) y_n - \eta_n \tilde{\nabla}_K(y_n),
$$

其中批次梯度估计器（p. 3，eq. (1)）为：

$$
\tilde{\nabla}_K(x) := \frac{1}{K} \sum_{i \in B} \nabla f_i(x), \quad \text{(1)}
$$

$B$ 为 $\{1, \dots, N\}$ 中基数为 $K$ 的均匀随机无放回子集。（论文亦列出 Algorithm 1 SGD，p. 3；Algorithm 3 SNAG ML 等价写法，p. 16。）

#### 2. 对算子的假设

- **有限和问题（p. 1，eq. (FS)）**：$f^* = \min_{x \in \mathbb{R}^d} f(x)$，$f(x) := \frac{1}{N} \sum_{i=1}^N f_i(x)$。
- **光滑性与凸性（Definitions 1–2，p. 2）**：$f : \mathbb{R}^d \to \mathbb{R}$ 为 $C^1$、$L$-smooth（$\nabla f$ 为 $L$-Lipschitz）且 convex（$\mu = 0$）或 $\mu$-strongly convex（$\mu \gt 0$）。
- **Assumptions 1–2（pp. 1–2，用于 SGD 定理 1–2 与无 SGC 时的 SNAG 定理 9）**：
  - Assumption 1 (Interpolation, p. 1): $\exists x^* \in \operatorname{argmin} f, \ \forall 1 \le i \le N, \ x^* \in \operatorname{argmin} f_i$。
  - Assumption 2 (smoothness, p. 2): Each $f_i$ in (FS) is $L_i$-smooth，$L_{(K)} := \max_{B : \operatorname{Card}(B) = K} \frac{1}{K} \sum_{i \in B} L_i$。
  - 注：Theorem 3 与 Theorem 4（SNAG 主定理，pp. 5–6）仅要求总函数 $f$ 为 $L$-smooth 且凸（或 $\mu$-强凸）以及下述 SGC，不要求单个 $f_i$ 凸或 Assumption 1–2（Remark 1, p. 3）。

#### 3. 对噪声和查询方式的假设

- **Strong Growth Condition（Definition 3，p. 3，eq. (SGC)）原文**：

> **Definition 3.** The function $f$, with a gradient estimator $\tilde{\nabla}_K$ (Equation 1), is said to verify the Strong Growth Condition if there exists $\rho_K \ge 1$ such that

$$
\forall x \in \mathbb{R}^d, \qquad \mathbb{E}\left[ \lVert \tilde{\nabla}_K(x) \rVert^2 \right] \le \rho_K \lVert \nabla f(x) \rVert^2. \quad \text{(SGC)}
$$

（注：Remark 1, p. 3 指出 SGC 蕴含 $f$ 的极小点为所有 $f_i$ 的临界点，即解处噪声方差为零；Proposition 1–2, pp. 6–7 用梯度相关性 RACOGA 刻画 $\rho_K$。）
- **是否使用 same-sample**：**否**。每步在 $y_n$ 处对同一个随机批次 $B$ 求值一次 $\tilde{\nabla}_K(y_n)$，同时用于更新 $x_{n+1}$ 与 $z_{n+1}$；不在两个不同点共享同一样本。
- **是否要求 batch 增长及精确增长率**：**否**。批次大小 $K \in \{1, \dots, N\}$ 固定不变（Theorem 5, p. 8 分析固定批次大小 $K$ 对梯度计算总量的影响）。

#### 4. 主定理的结论句

- **Theorem 3（p. 5，eqs. (8)–(9)，期望复杂度）原文**：

> **Theorem 3.** Assume $f$ is $L$-smooth, and that $\tilde{\nabla}_K$ verifies the SGC for $\rho_K \ge 1$. Then the SNAG (Algorithm 2) allows to reach an $\varepsilon$-precision (2) [$\mathbb{E}[f(x_n) - f^*] \le \varepsilon$] at the following iterations:
> - If $f$ is convex, $s = \frac{1}{L \rho_K}$, $\eta_n = \frac{1}{L \rho_K^2} \frac{n+1}{2}$, $\beta = 1$, $\alpha_n = \frac{n^2/(n+1)}{2 + n^2/(n+1)}$, $n \ge \rho_K \sqrt{\frac{2L}{\varepsilon}} \lVert x_0 - x^* \rVert$ (8). [Appendix G eq. (140), p. 37 给出显式速率 $\mathbb{E}[f(x_{n+1}) - f^*] \le \frac{2 L \rho_K^2 \lVert x_0 - x^* \rVert^2}{(n+1)^2}$.]
> - If $f$ is $\mu$-strongly convex, $s = \frac{1}{L \rho_K}$, $\eta_n = \eta = \frac{1}{\rho_K \sqrt{\mu L}}$, $\beta = 1 - \frac{1}{\rho_K} \sqrt{\frac{\mu}{L}}$, $\alpha_n = \alpha = \frac{1}{1 + \frac{1}{\rho_K}\sqrt{\frac{\mu}{L}}}$, $n \ge \rho_K \sqrt{\frac{L}{\mu}} \log\left( \frac{2(f(x_0) - f^*)}{\varepsilon} \right)$ (9).

- **Theorem 4（p. 6，eqs. (10)–(11)，a.s. 速率）原文**（对应 Appendix G.3 Proposition 5, p. 40 与 G.4 Proposition 6, p. 43）：

> **Theorem 4.** Assume $f$ is $L$-smooth, and that $\tilde{\nabla}_K$ verifies the SGC for $\rho_K \ge 1$. Then SNAG (Algorithm 2) guarantees, in the sense of (3), the following asymptotic results:
> - If $f$ is convex, $s = \frac{1}{\rho_K L}$, $\eta_n = \frac{1}{\rho_K^2 L}\frac{n+1}{4}$ [按证明 eq. (168), p. 40；Theorem 4 p. 6 与 Prop. 5 p. 40 文本抽取版漏印分母 $\rho_K^2 L$ 并印作 $\frac{1}{4}\frac{n^2}{n+1}$], $\beta = 1$, $\alpha_n = \frac{n^2/(n+1)}{4 + n^2/(n+1)}$,

$$
f(x_n) - f^* \stackrel{\text{a.s.}}{=} o\left(\frac{1}{n^2}\right). \quad \text{(10)}
$$

> - If $f$ is $\mu$-strongly convex, $s = \frac{1}{\rho_K L}$, $\eta_n = \eta = \frac{1}{\rho_K \sqrt{\mu L}}$, $\beta = 1 - \frac{1}{\rho_K}\sqrt{\frac{\mu}{L}}$, $\alpha_n = \alpha = \frac{1}{1 + \frac{1}{\rho_K}\sqrt{\frac{\mu}{L}}}$,

$$
f(x_n) - f^* \stackrel{\text{a.s.}}{=} o\left((q + \varepsilon')^n\right) \quad \text{for all } \varepsilon' \gt 0, \text{ where } q := 1 - \frac{1}{\rho_K}\sqrt{\frac{\mu}{L}}. \quad \text{(11)}
$$

（注：Appendix G.4 Proposition 6, p. 43 eq. (198) 在 $\mu$-强凸情形下同时给出 $\lVert z_n - x^* \rVert^2 \stackrel{\text{a.s.}}{=} o((q + \varepsilon)^n)$；Appendix F Theorem 9, p. 30 给出无 SGC 仅在 Assumptions 1–2 下 SNAG 的凸情形复杂度 $O(L_{(K)} / \varepsilon)$。）
- **性质标注**：
  - 概率类型：**期望 + almost sure（a.s.）**（无高概率界）。
  - 迭代类型：**last iterate**（SNAG 定理 3–4 与 9 为 $x_n$；对比基准凸 SGD 定理 2 为遍历平均）。
  - 迭代点收敛：**凸情形无**（仅在 $\mu$-强凸情形 Prop. 6 p. 43 有 $z_n \to x^*$ a.s.）。
  - 下界：**无**。

#### 危险情形核查（含 v3 核查）

- **v3 版本与修订说明核查**：首页标注 `arXiv:2410.07870v3 [math.OC] 11 Jun 2026`，PDF 正文与附录 A–I 中无专门的 v3 修订日志或变更说明。
- **危险情形 (a) 与 (b)**：全文（含正文及 Appendices A–I、全部 Remarks 1–10）检索未发现。全篇仅研究有限和光滑凸/强凸函数极小化，全文未出现 `monotone`、`inclusion`、`variational`、`fixed point`、`nonexpansive` 等词。
- **危险情形 3**：未命中（作者来自 Univ. Bordeaux / Univ. Toulouse，2026-06）。

---

### [29] `2406.06018.txt` — Delayed supermartingale convergence lemmas for stochastic approximation with Nesterov momentum

- **Title**: Delayed supermartingale convergence lemmas for stochastic approximation with Nesterov momentum
- **Authors**: Zhang Ming-Kun
- **arXiv / DOI / Version / Date**: `arXiv:2406.06018v1 [math.OC] 10 Jun 2024`（套用未清空的 JMLR 模板页眉 "Journal of Machine Learning Research 23 (2022) 1-21" / "Sample JMLR Paper"）；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（带 Nesterov 动量的随机次梯度 / proximal Robbins–Monro 算法）、C3（$\mathbb{R}^n$ 中迭代点 a.s. 收敛）。

#### 1. 算法的迭代式

- **Algorithm 1（The ssgd method，p. 9）**：输入步长 $\{\alpha_k\}$、动量 $\{\theta_k\}$、初值 $v_1, v_2$，

$$
x_{k+1} = (1 + \theta_k) v_k - \theta_k v_{k-1},
$$

$$
g(x_{k+1}, \xi_{k+1}) \in \partial_x F(x_{k+1}, \xi_{k+1}),
$$

$$
v_{k+1} = \Pi_C\left(x_{k+1} - \alpha_k g(x_{k+1}, \xi_{k+1})\right).
$$

- **Algorithm 2（The prox-RM method，p. 14）**：

$$
x_{k+1} = (1 + \theta_k) v_k - \theta_k v_{k-1}, \qquad v_{k+1} \in \operatorname{argmin}_{v \in C} \left\{ F(v, \xi_k) + \frac{1}{2\alpha_k} \lVert v - x_{k+1} \rVert^2 \right\}.
$$

- **Algorithm 3（prox-RM-ssgd，复合优化 $\min_x \mathbb{E}[G(x,\xi)] + \mathbb{E}[H(x,\xi)]$，p. 16）**：

$$
x_{k+1} = (1 + \theta_k) v_{k+1} - \theta_k v_k, \qquad v_{k+\bullet} \in x_k - a_k \partial G(v_{k+\bullet}, \xi), \qquad v_{k+1} \in v_{k+\bullet} - a_k \partial H(v_{k+\bullet}, \xi).
$$

#### 2. 对算子的假设

- **问题形式（p. 8；p. 16）**：$\min_{x \in C} f(x) = \mathbb{E}[F(x, \xi)]$（$C \subset \mathbb{R}^n$ 为凸集），及复合形式 $\min_x f(x) = g(x) + h(x) = \mathbb{E}[G(x, \xi)] + \mathbb{E}[H(x, \xi)]$（eq. (5), p. 16，$g, h$ 凸）。
- **Assumptions 1–3（pp. 11–12, 15）原文**：
  - `(a) F(·, ξ) is continues [sic] convex for almost sure ξ ∈ Ξ.`
  - `(b) Subgradient g(·, ξ) of F(·, ξ) a.s. ξ ∈ Ξ.`

#### 3. 对噪声和查询方式的假设

- **Assumptions 1–3 中的步长、动量与有界性条件（pp. 11–12, 15）原文**：
  - Assumption 1(c)–(d) (p. 11): `Step size α_k ≥ 0, satisfies ∑_{k=1}^∞ α_k = ∞, ∑_{k=1}^∞ α_k^2 < ∞. Momentum size θ_k ∈ [c, d] ⊂ (0, 1).` `(d) Iteration v_k is bounded by M, sup_{k≥1} ‖x_k‖ ≤ M.`
  - Assumption 2(c)–(d) (p. 12): 同 (c)，将 (d) 替换为 `The norm of ∂F(x, ξ) is almost surely bounded, sup_{x∈X} ‖g(x, ξ)‖ ≤ M, ∀ g(x, ξ) ∈ ∂F(x, ξ), a.e. ξ ∈ Ξ.`
  - Assumption 3(c) (p. 15，用于 prox-RM): 步长同 Robbins–Monro 条件，动量取常数 `Momentum size θ_k ≡ θ ∈ (0, 1)`，移除 (d) 中的有界性假设。
  - 注：Remark 13 (p. 13) 提及 $\theta_k = \frac{1}{k+3}$ 时同样满足其引理条件。
- **是否使用 same-sample**：**否**。Algorithm 1 与 2 每步抽取单个样本 $\xi_{k+1}$（或 $\xi_k$）求值一次；Algorithm 3 在复合目标 $G, H$ 的同一迭代步内对同一随机变量 $\xi$ 分别取次微分，而非跨两个迭代点共享样本做方差缩减。
- **是否要求 batch 增长及精确增长率**：**否**。单样本递减步长（$\sum \alpha_k = \infty, \sum \alpha_k^2 \lt \infty$）随机逼近，无 batch 增长。

#### 4. 主定理的结论句

- **Theorem 12（p. 12，Algorithm 1 + Assumption 1）原文**：

> "Consider the sequence $x_k, v_k$ generated by Algorithm 1, with Assumption 1. Then the sequences of $\{x_k\}$ and $\{v_k\}$ both converges to the same optimal."

- **Theorem 14（p. 13，Algorithm 1 + Assumption 2）原文**：

> "Consider the sequence $x_k, v_k$ generated by Algorithm 1 and Assumption 2 holds. Then the sequences of $\{x_k\}$ and $\{v_k\}$ both converge to the some optimal."

- **Theorem 19（p. 15，Algorithm 2 + Assumption 1 + $\{\theta_k\}$ 非增）原文**：

> "Then $\{x_k\}$ and $\{v_k\}$ converges to some optimal $x^*$."

- **Theorem 21（p. 16，原文误印 "Algorithm 3"，实为 Algorithm 2 + Assumption 3）原文**：

> "The $\{x_k\}$ converges to some optimal almost surely."

- **Theorem 23（p. 17，Algorithm 3 + Assumption 1 + $\{\theta_k\}$ 非增）原文**：

> "Then $\{x_k\}$ converges to some optimal $x^*$ for problem (5)."

- **性质标注**：
  - 概率类型：**仅渐近 almost sure（a.s.）迭代点收敛**（全文无任何收敛速率——无期望速率、无 a.s. 速率、无高概率界）。
  - 迭代类型：**last iterate**（$x_k, v_k$）。
  - 迭代点收敛：**是**（$\mathbb{R}^n$ 中 a.s. 收敛）。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a) 与 (b)**：全文（含 Section 1–7 与 Remarks 13, 20；无附录）检索未发现。`monotone` 仅在 p. 14 用于形容标量序列 "monotone decreasing"；`inclusion` 仅在参考文献 Benaïm et al. 标题（p. 20）出现。
- **危险情形 3**：未命中（2024-06，Shihezi University）。

---

### [30] `Lei_Shanbhag_MOR2024.txt` — Variance-Reduced Accelerated First-order Methods: Central Limit Theorems and Confidence Statements

- **Title**: Variance-Reduced Accelerated First-order Methods: Central Limit Theorems and Confidence Statements
- **Authors**: Jinlong Lei and Uday V. Shanbhag
- **arXiv / DOI / Version / Date**: `arXiv:2006.07769v3 [math.OC] 7 May 2024`；文本内无 DOI 与期刊出版信息。
- **Related claims tag（仅客观主题重叠）**: C1（变样本量/增长批次常步长 SGD、Nesterov 加速 SGD、Heavy-Ball SGD）、C4（几何增长与多项式增长 mini-batch $N_k$）。

#### 1. 算法的迭代式

- **Algorithm 1（Variance reduced SGD，p. 6，eqs. (2)–(4)）**：常步长 $\alpha \gt 0$，样本量序列 $\{N_k\}_{k\ge 0}$，独立同分布样本 $\xi_{j,k}$ ($j=1,\dots,N_k$)，令 $w_{k,N_k} \triangleq \frac{1}{N_k}\sum_{j=1}^{N_k} \nabla F(x_k, \xi_{j,k}) - \nabla f(x_k)$（eq. (3)），

$$
x_{k+1} = x_k - \alpha \frac{\sum_{j=1}^{N_k} \nabla F(x_k, \xi_{j,k})}{N_k} = x_k - \alpha (\nabla f(x_k) + w_{k,N_k}). \quad \text{(2), (4)}
$$

- **Algorithm 2（Variance-reduced Accelerated SGD，p. 7，eqs. (10a)–(10b)）**：初始值 $x_0 = y_0 \in \mathbb{R}^m$，常步长 $\alpha \in (0, 1/L]$，$\gamma = \sqrt{\alpha \eta}$，$\beta = (1 - \gamma)/(1 + \gamma)$，

$$
y_{k+1} = x_k - \alpha (\nabla f(x_k) + w_{k,N_k}), \quad \text{(10a)}
$$

$$
x_{k+1} = y_{k+1} + \beta (y_{k+1} - y_k). \quad \text{(10b)}
$$

- **Algorithm 3（Variance-reduced heavy-ball SGD，p. 8，eq. (12)）**：$x_{-1} = x_0 \in \mathbb{R}^m$，常参数 $\alpha, \beta \gt 0$，

$$
x_{k+1} = x_k - \alpha (\nabla f(x_k) + w_{k,N_k}) + \beta (x_k - x_{k-1}). \quad \text{(12)}
$$

#### 2. 对算子的假设

- **问题形式（p. 1，eq. (1)）**：$\min_{x \in \mathbb{R}^m} f(x) \triangleq \mathbb{E}[F(x, \xi)]$。
- **Assumption 1(i)–(ii)（p. 6）原文**：

> **Assumption 1** (i) $f$ is continuously differentiable on $\mathbb{R}^m$ with a Lipschitz continuous gradient, i.e., there exists a constant $L \gt 0$ such that $\lVert \nabla f(x) - \nabla f(x') \rVert \le L \lVert x - x' \rVert$ for any $x, x' \in \mathbb{R}^m$. (ii) $f$ is $\eta$-strongly convex, i.e., $(\nabla f(x) - \nabla f(x'))^T (x - x') \ge \eta \lVert x - x' \rVert^2$ for any $x, x' \in \mathbb{R}^m$.

- **Assumption 2(i)（p. 14，eq. (29)，用于中心极限定理）原文**：

> **Assumption 2** (i) $\nabla f : \mathbb{R}^m \to \mathbb{R}^m$ is differentiable at $x^*$ with Hessian matrix $H \in \mathbb{R}^{m\times m}$, and $\nabla f(x) = H(x - x^*) + D(x)(x - x^*)$ with $\lVert D(x) \rVert \le R_D \lVert x - x^* \rVert$ for some $R_D \gt 0$ (29).

#### 3. 对噪声和查询方式的假设

- **Assumption 1(iii)（p. 6，eq. (5)）原文**：设 $\mathcal{F}_k \triangleq \sigma\{x_0, \xi_{j,t}, 1 \le j \le N_t, 0 \le t \le k-1\}$，

> (iii) There exists a constant $\nu \gt 0$ such that for any $k \ge 0$ and $j = 1, \dots, N_k$, $\mathbb{E}[\nabla F(x_k, \xi) \mid \mathcal{F}_k] = \nabla f(x_k)$ almost surely and $\mathbb{E}[\lVert \nabla F(x_k, \xi) - \nabla f(x_k) \rVert^2 \mid \mathcal{F}_k] \le \nu^2$ almost surely (a.s.).

由此对独立批次均值噪声 $w_{k,N_k}$ 得 $\mathbb{E}[w_{k,N_k} \mid \mathcal{F}_k] = 0$ 且 $\mathbb{E}[\lVert w_{k,N_k} \rVert^2 \mid \mathcal{F}_k] \le \nu^2 / N_k$ a.s.（eq. (5), p. 6）。（Lemma 5, p. 11 亦讨论状态依赖噪声上界变体。）
- **Assumption 2(ii)（p. 14，eqs. (30)–(31)，用于 CLT）原文**：

$$
\lim_{k\to\infty} N_k \mathbb{E}\left[w_{k,N_k} w_{k,N_k}^T \mid \mathcal{F}_k\right] = \lim_{k\to\infty} N_k \mathbb{E}\left[w_{k,N_k} w_{k,N_k}^T\right] = S_0 \ \text{a.s.}, \quad \text{(30)}
$$

$$
\lim_{r\to\infty} \sup_k \mathbb{E}\left[ \left\lVert \sqrt{N_k} w_{k,N_k} \right\rVert^2 I_{\{\lVert \sqrt{N_k} w_{k,N_k} \rVert \gt r\}} \right] = 0. \quad \text{(31)}
$$

- **是否使用 same-sample**：**否**。每步在单一迭代点 $x_k$ 处抽取 $N_k$ 个独立同分布样本求平均；文中 "variance-reduced" 指通过增大 mini-batch 规模 $N_k$ 降低方差（p. 3）。
- **是否要求 batch 增长及精确增长率**：**是**，分为两类显式增长率：
  1. **几何增长（Section 3，Propositions 1–4 & Theorems 1–4，pp. 10–22）**：$N_k \triangleq \lceil \rho_i^{-(k+1)} \rceil$，其中对 Algorithm 2 取 $\rho_2 \in (1 - \gamma, 1)$（$\gamma = \sqrt{\alpha \eta}$）。
  2. **多项式增长（Section 4，Propositions 5–8 & Theorems 5–8，pp. 24–27）**：$N_k \triangleq \lceil (k + 1)^v \rceil$，任意 $v \gt 0$。

#### 4. 主定理的结论句

- **几何增长批次主结论（Proposition 2, p. 12, eq. (22)；Theorem 2, p. 19）原文**：

> **Proposition 2 (Rate and Oracle Complexity for Algorithm 2).** Let Assumption 1 hold. Consider Algorithm 2, where $\alpha \in (0, 1/L]$, $\gamma \triangleq \sqrt{\alpha\eta}$, $\beta \triangleq \frac{1-\gamma}{1+\gamma}$, and $N_k \triangleq \lceil \rho_2^{-(k+1)} \rceil$ with $\rho_2 \in (1-\gamma, 1)$. Then for any $k \ge 0$,

$$
\mathbb{E}[f(y_k)] - f^* \le \rho_2^k \left( \frac{\eta+L}{2} \mathbb{E}[\lVert x_0 - x^* \rVert^2] + \frac{\rho_2 \nu^2}{\rho_2 - (1-\gamma)} \left(\alpha + \frac{(1-\gamma)\gamma}{2\eta}\right) \right), \quad \text{(22)}
$$

> and $\mathbb{E}[\lVert x_k - x^* \rVert^2] \le c \rho_2^k$ for some constant $c \gt 0$. In addition, the iteration and oracle complexity for obtaining an $\epsilon$-solution are $O(\sqrt{\kappa}\ln(1/\epsilon))$ and $O(\sqrt{\kappa}/\epsilon)$, respectively.

> **Theorem 2 (CLT for Algorithm 2 with Geometrically Increasing $N_k$, p. 19):**

$$
\alpha^{-1} \rho_2^{-k/2} (y_k - x^*, y_{k-1} - x^*)^T \xrightarrow[k\to\infty]{d} \mathcal{N}(0, \Sigma_2).
$$

（Propositions 1, 3, 4 与 Theorems 1, 3, 4 给出 Algorithm 1 与 Algorithm 3 的对应线性均方速率与 CLT。）
- **多项式增长批次主结论（Proposition 6 & Remark 10, p. 24；Theorem 6, p. 26）原文**：

> **Proposition 6 (Rate statement for Algorithm 2 under polynomially increasing $N_k$).** Let Algorithm 2 be applied to (1), where $N_k \triangleq \lceil (k+1)^v \rceil$ with some $v \gt 0$. Suppose Assumption 1 holds and $\alpha \in (0, 1/L]$. Define $\gamma \triangleq \sqrt{\alpha\eta}$ and $\beta \triangleq \frac{1-\gamma}{1+\gamma}$. Then there exists a constant $C(v) \gt 0$ such that

$$
\mathbb{E}[f(y_k)] - f^* \le C(v) k^{-v}, \qquad \forall k \ge 1.
$$

> **Remark 10 (p. 24):** "we have $\mathbb{E}[\lVert y_k - x^* \rVert^2] \le \frac{2 C_v}{\eta} k^{-v}$. Then from (10b) it follows that $\mathbb{E}[\lVert x_k - x^* \rVert^2] \le c k^{-v}$ for some $c \gt 0$. ... the sequences $\{x_k\}$ and $\{y_k\}$ generated by Algorithm 2 satisfy $x_k \xrightarrow{P} x^*$ and $y_k \xrightarrow{P} x^*$."
> **Theorem 6 (CLT of Algorithm 2 under Polynomially increasing Batch-sizes, p. 26):**

$$
\alpha^{-1} k^{v/2} (y_k - x^*, y_{k-1} - x^*)^T \xrightarrow[k\to\infty]{d} \mathcal{N}(0, \Sigma_5).
$$

（Propositions 5, 7, 8 与 Theorems 5, 7, 8 给出 Algorithm 1 与 Algorithm 3 的 $O(k^{-v})$ 均方速率及 CLT；Section 5 构造置信区间。）
- **性质标注**：
  - 概率类型：**期望（均方误差与期望函数值差）+ 依概率收敛（Remark 2, Remark 10）+ 依分布收敛（CLT）**；未对 Algorithms 1–3 证明 a.s. 速率或 a.s. 迭代点收敛（仅在 Section 2.4(i) p. 9 讨论约束扩展前景时顺带提及投影版 Algorithm 1 在适当条件下有 a.s. 收敛，未证）。
  - 迭代类型：**last iterate**（$x_k, y_k$）。
  - 迭代点收敛：**均方收敛与依概率收敛**至唯一解 $x^*$（强凸情形）；未证 a.s. 收敛。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a) 与 (b)**：全文（含 Appendices A–N / Supplementary Material 及 Remarks 1–11）检索未发现。全篇仅研究强凸光滑极小化；`variational` 仅出现在引言及参考文献标题（pp. 3, 34, 36）。
- **危险情形 3**：未命中（2024-05，Tongji University / Penn State University）。

---

### [31] `2606.06280.txt` — Second Order Splitting Dynamics for Stochastic Monotone Inclusions with Closed Loop Distribution

- **Title**: Second Order Splitting Dynamics for Stochastic Monotone Inclusions with Closed Loop Distribution
- **Authors**: Wutao Si, Hamza Ennaji, and Jalal Fadili
- **arXiv / DOI / Version / Date**: `arXiv:2606.06280v1 [math.OC] 4 Jun 2026`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（含渐近消失阻尼 $\alpha/t$ 与类 Hessian-driven 校正项的连续时间二阶分裂 ODE；无离散算法）。

#### 1. 算法的迭代式

- **全文仅为连续时间确定性常微分方程（ODE），无离散时间迭代算法**。
- **Forward-backward 分裂算子（Definition 1，p. 3）**：对 $\lambda, \gamma \gt 0$ 与分布族 $m = (m_x)_{x\in H}$，定义 $B_m(x) := \mathbb{E}_{\xi \sim m}[B(x, \xi)]$（eq. (9), p. 2）及

$$
T_{\lambda,\gamma}^m(x) := \frac{1}{\lambda} \left[ x - J_{\gamma A}(x - \gamma B_m(x)) \right], \qquad \forall x \in H.
$$

- **连续时间二阶动力系统 `(split-DIN)`（p. 3）**：

$$
\ddot{x}(t) + \nu(t) \dot{x}(t) + T_{\lambda(t),\gamma(t)}^{m_{x(t)}}(x(t)) + \omega \frac{d}{dt} \left( T_{\lambda(t),\gamma(t)}^{m_{x(t)}}(x(t)) \right) = 0. \quad \text{(split-DIN)}
$$

- **两类参数特化**：
  - Section 4 `(s-DIN-AVD)`（p. 18）：$\nu(t) = \alpha / t$（$\alpha \ge 3$），$\gamma(t) \equiv \gamma \in (0, 2\theta)$，$\lambda(t) = \lambda t^3$（$\lambda \gt 4(1 + \gamma \beta \tau)^2 / \alpha$，eq. (27), p. 19），拆写为 $T_{\lambda(t),\gamma}^{m_{\bar{x}}}(x(t)) + E_{\lambda(t),\gamma}^{\bar{x}}(x(t))$。
  - Section 5 `(s-DIN-SM)`（p. 25）：常阻尼 $\nu(t) \equiv 2\sqrt{\tilde{\mu}}$ 与常数 $\lambda, \gamma \gt 0$，其中 $\tilde{\mu} := \frac{\gamma}{\lambda}\frac{\mu_A}{1 + \gamma \mu_A}$。

#### 2. 对算子的假设

- **问题形式（eq. (MI)，p. 2）**：在实 Hilbert 空间 $H$ 中求解决策依赖分布的单调包含：

$$
\text{find } \bar{x} \in H : 0 \in A(\bar{x}) + \mathbb{E}_{\xi \sim m_{\bar{x}}}[B(\bar{x}, \xi)]. \quad \text{(MI)}
$$

- **Assumptions 1–6（pp. 8–9, 11–13）原文**：
  - **Assumption 1 (p. 8)**:
    > "$A : H \Rightarrow H$ is a maximally monotone set-valued operator; $B : H \times \Xi \to H$ is single-valued, with $\xi \mapsto B(x, \xi)$ being $m_x$-measurable for each $x \in H$. There exists $\beta \gt 0$ such that for every $x \in H$, the partial map $\xi \mapsto B(x, \xi)$ is uniformly $\beta$-Lipschitz."
  - **Assumption 2 (p. 8)**:
    > "There exists $\theta \gt 0$ such that for $m_x$-almost every $\xi \in \Xi$, the map $x \mapsto B(x, \xi)$ is $\theta$-cocoercive. Specifically, for all $y, z \in H$, $\theta \lVert B(y, \xi) - B(z, \xi) \rVert^2 \le \langle B(y, \xi) - B(z, \xi), y - z \rangle$."
  - **Assumption 3 (Lipschitz continuity of the distribution map, p. 9)**:
    > "There exists $\tau \gt 0$ such that for all $x, y \in H$, $W_1(m_x, m_y) \le \tau \lVert x - y \rVert$."
  - **Assumption 4 (p. 11)**:
    > "There exists $L \gt 0$ such that the map $x \mapsto B(x, \xi)$ is $L$-Lipschitz continuous for $m_x$-almost every $\xi \in \Xi$."
  - **Assumption 5 (Uniform monotonicity, pp. 12–13)**:
    > "The operator $A$ is uniformly monotone with a modulus $\phi : [0, \infty) \to [0, \infty)$. We assume that $\phi$ is continuous, strictly increasing with $\phi(0) = 0$, that the mapping $t \mapsto \frac{\phi(t)}{t}$ is non-decreasing on $(0, \infty)$, and that it satisfies: $\phi(t) \gt \beta \tau t^2$, $\forall t \gt 0$."
  - **Assumption 6 (Strong monotonicity, p. 13)**:
    > "There exists $\mu_A \gt 0$ such that for all $x \in H$, $A$ is $\mu_A$-strongly monotone, and the parameters satisfy $L_S := \frac{\beta\tau}{\mu_A}$ [原文 Proposition 2 p. 14 要求 $L_S \lt 1$]."

#### 3. 对噪声和查询方式的假设

- **未找到**。标题中的 "Stochastic" 仅指目标包含式 (MI) 中的期望算子 $B_{m_x}(x) = \mathbb{E}_{\xi \sim m_x}[B(x, \xi)]$；全文动力系统 `(split-DIN)` 精确求值该期望，不含任何随机噪声项、随机 oracle、采样、same-sample 或 mini-batch。

#### 4. 主定理的结论句

- **Theorem 2（p. 19，一致单调情形 `(s-DIN-AVD)`）原文**：

> Suppose that Assumptions 1–5 hold, and let $\bar{x}$ denote the unique equilibrium point. Consider the second-order dynamics `(s-DIN-AVD)` with parameters satisfying $\alpha \ge 3$, $\omega \ge 0$, $\gamma(t) \equiv \gamma \in (0, 2\theta)$, and $\lambda(t) = \lambda t^3$ with $\lambda \gt \frac{4(1+\gamma\beta\tau)^2}{\alpha}$ (27). Then, for any trajectory $x : [t_0, \infty) \to H$ solution to `(s-DIN-AVD)`, the following properties hold:
> (i) (Strong convergence and implicit rates). The trajectory $x(t)$ is bounded and converges strongly as $t \to \infty$, to the unique equilibrium point $\bar{x}$. Moreover, defining the map $\Psi_A(s) := s(s - \psi^{-1}(s))$ inherited from the uniform monotonicity, we have: $\Psi_A(\lVert x(t) - \bar{x} \rVert) = o(1)$.
> (ii) (Integral estimates). $\int_{t_0}^\infty t \lVert \dot{x}(t) \rVert^2 dt \lt \infty$ and $\int_{t_0}^\infty t^3 \lVert \ddot{x}(t) \rVert^2 dt \lt \infty$.
> (iii) (Pointwise estimates). As $t \to \infty$, we have:

$$
\lVert \dot{x}(t) \rVert = o\left(\frac{1}{t}\right), \qquad \lVert \ddot{x}(t) \rVert = O\left(\frac{1}{t^2}\right),
$$

$$
\left\lVert T_{\lambda(t),\gamma}^{m_{\bar{x}}}(x(t)) \right\rVert = o\left(\frac{1}{t^3}\right), \qquad \left\lVert E_{\lambda(t),\gamma}^{\bar{x}}(x(t)) \right\rVert = O\left(\frac{1}{t^3}\right).
$$

（注：由 Definition 1 p. 3，因 $\lambda(t) = \lambda t^3$ 位于 $T_{\lambda(t),\gamma}^{m_{\bar{x}}}$ 的分母中，故自然残差 $\lVert x(t) - J_{\gamma A}(x(t) - \gamma B_{m_{\bar{x}}}(x(t))) \rVert = \lambda(t) \lVert T_{\lambda(t),\gamma}^{m_{\bar{x}}}(x(t)) \rVert = o(1)$。）
- **Theorem 3（pp. 25–26，强单调情形 `(s-DIN-SM)`）原文**：在 Assumptions 1–4, 6 及条件 (53a)–(53b) 下，

$$
V(t) \le V(t_0) e^{-\frac{\sqrt{\tilde{\mu}}}{8}(t - t_0)}, \qquad \tilde{\mu} \lVert x(t) - \bar{x} \rVert^2 \le V(t_0) e^{-\frac{\sqrt{\tilde{\mu}}}{8}(t - t_0)}, \qquad \lVert \dot{x}(t) \rVert \le C_1 e^{-\frac{\sqrt{\tilde{\mu}}}{16} t}.
$$

- **性质标注**：
  - 概率类型：**确定性连续时间轨迹**（无期望、无 a.s.、无高概率）。
  - 迭代类型：**last-time 连续轨迹** $x(t)$（无离散算法）。
  - 迭代/轨迹收敛：**是**（在一致单调或强单调假设下轨迹强收敛至唯一均衡点 $\bar{x}$）。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a) 与 (b)**：全文（含 Section 1–5、Appendix A 与 Remarks 2.1–2.3, 3.1–3.4, 4.1, 5.1）检索未发现。全篇为确定性 ODE 分析，不含任何随机噪声或 a.s. 速率。
- **危险情形 3**：未命中（2026-06，Univ. Grenoble Alpes / ENSICAEN）。

---

### [32] `2512.15392.txt` — Asymptotic behaviour of stochastic inertial dynamics incorporating a Tikhonov regularization term

- **Title**: Asymptotic behaviour of stochastic inertial dynamics incorporating a Tikhonov regularization term
- **Authors**: Chiara Schindler（Faculty of Mathematics, University of Vienna；Acknowledgements p. 17 致谢 Radu Ioan Boţ）
- **arXiv / DOI / Version / Date**: `arXiv:2512.15392v2 [math.OC] 12 Nov 2026`；首页日期 `November 13, 2026`；全文未含 DOI。
- **Related claims tag（仅客观主题重叠）**: C1（连续时间随机惯性 Tikhonov 正则化 SDE，无离散算法）、C2（连续时间目标值与速度的 a.s. 与期望速率）、C3（连续时间轨迹向最小范数解的 a.s. 强收敛）。

#### 1. 算法的迭代式

- **全文仅为连续时间随机微分方程（SDE），无离散时间迭代算法**。
- **随机惯性 Tikhonov 系统 `(S-TRIGS)`（p. 1；p. 3）**：

$$
dX(t) = Y(t)\,dt,
$$

$$
dY(t) = \left(-\delta \sqrt{\varepsilon(t)}\, Y(t) - \nabla f(X(t)) - \varepsilon(t) X(t)\right) dt + \sigma_X(t)\, dW_X(t), \quad \text{(S-TRIGS)}
$$

初值 $X(t_0) = X_0$，$Y(t_0) = Y_0$，定义于带滤子概率空间 $(\Omega, \mathcal{F}, \{\mathcal{F}_t\}_{t\ge t_0}, \mathbb{P})$，$W_X$ 为 $H$-值 Brownian motion，$\delta \gt 0$。Section 3（p. 12）特化 $\varepsilon(t) := 1/t^r$（$0 \lt r \lt 2$，$t_0 \gt 0$）：

$$
dY(t) = \left(-\delta \frac{1}{t^{r/2}} Y(t) - \nabla f(X(t)) - \frac{1}{t^r} X(t)\right) dt + \sigma_X(t)\, dW_X(t).
$$

#### 2. 对算子的假设

- **Assumption `(A)`（p. 3）原文**：

> Let $H$ be a real separable Hilbert space. ... Throughout the following, assume that $f$ and $\varepsilon$ satisfy:
> - $f : H \to \mathbb{R}$ is convex, of class $C^1$, with $L$-Lipschitz continuous gradient;
> - $S := \operatorname{argmin}_H f \neq \emptyset$. We denote the element of minimum norm of $S$ by $x^*$;
> - $\varepsilon : [t_0, +\infty) \to \mathbb{R}_+$ is a nonincreasing function, of class $C^1$, such that $\lim_{t\to+\infty} \varepsilon(t) = 0$.

（注：Remark 2.4, p. 11 补充指出为保证 Itô 公式中 $\frac{d}{dt} x_{\varepsilon(t)}$ 的连续性实际需要 $f \in C^2$；Definition 2.1, p. 3 对 $\varepsilon(t)$ 施加增长条件 (3)。）

#### 3. 对噪声和查询方式的假设

- **连续时间加性扩散项（pp. 1, 3–5, 12）**：$\sigma_X : [t_0, +\infty) \to \mathcal{L}_2(H, H)$ 为仅依赖时间的确定性可测算子值函数（不依赖状态 $X$），满足：
  - Theorem 2.2 & Theorem 2.3（pp. 4–5）：Hilbert–Schmidt 范数平方可积 $\int_{t_1}^{+\infty} \lVert \sigma_X(s) \rVert_{HS}^2\, ds \lt +\infty$（以及加权条件 $\int_{t_1}^{+\infty} \gamma(s) \lVert \sigma_X(s) \rVert_{HS}^2\, ds \lt +\infty$）。
  - Theorem 3.1（p. 12，$\varepsilon(t) = 1/t^r, 0 \lt r \lt 2$）的指数加权平方可积条件：

$$
\int_{t_1}^{+\infty} s^r \exp\left(\frac{4(\delta - \lambda)}{2 - r} s^{1 - r/2}\right) \lVert \sigma_X(s) \rVert_{HS}^2\, ds \lt +\infty.
$$

  （p. 2 举例 $\sigma(t) := \exp(-t^{1 - r/2 + \alpha})\operatorname{Id}$，$\alpha \gt 0$，即要求扩散系数指数级衰减至零。）
- **是否使用 same-sample / batch 增长**：**未找到**（连续时间 SDE，无离散时间随机梯度 oracle 或 mini-batch）。

#### 4. 主定理的结论句

- **Theorem 3.1（p. 12）原文**：

> If $\int_{t_1}^{+\infty} s^r \exp\left(\frac{4(\delta - \lambda)}{2 - r} s^{1 - r/2}\right) \lVert \sigma_X(s) \rVert_{HS}^2 ds \lt +\infty$,

$$
f(X(t)) - \inf_H f = O\left(\frac{1}{t^r}\right) \ \text{a.s.}, \qquad \lVert X(t) - x_{\varepsilon(t)} \rVert^2 = O\left(\frac{1}{t^{(2-r)/2}}\right) \ \text{a.s. as } t \to +\infty,
$$

$$
\lVert Y(t) \rVert = O\left(\frac{1}{t^{(r+2)/4}}\right) \text{ if } r \in \left[\frac{2}{3}, 2\right), \quad O\left(\frac{1}{t^r}\right) \text{ if } r \in \left(0, \frac{2}{3}\right] \quad \text{a.s. as } t \to +\infty,
$$

> as well as the same rates in expectation:

$$
\mathbb{E}(f(X(t)) - \inf_H f) = O\left(\frac{1}{t^r}\right), \qquad \mathbb{E}\left[\lVert X(t) - x_{\varepsilon(t)} \rVert^2\right] = O\left(\frac{1}{t^{(2-r)/2}}\right) \ \text{as } t \to +\infty,
$$

$$
\mathbb{E}(\lVert Y(t) \rVert) = O\left(\frac{1}{t^{(r+2)/4}}\right) \text{ if } r \in \left[\frac{2}{3}, 2\right), \quad O\left(\frac{1}{t^r}\right) \text{ if } r \in \left(0, \frac{2}{3}\right] \quad \text{as } t \to +\infty.
$$

> "Furthermore, $X(t)$ converges strongly to $x^*$ almost surely, where $x^*$ denotes the minimum norm minimizer of $f$."

- **性质标注**：
  - 概率类型：**期望 + almost sure（a.s.）**（仅连续时间 SDE；无高概率界）。
  - 迭代类型：**last-time 连续轨迹** $X(t)$（无离散时间算法）。
  - 迭代/轨迹收敛：**是**（a.s. 强收敛至最小范数极小点 $x^*$）。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 3 命中（日期与研究组）**：`arXiv:2512.15392v2 [math.OC] 12 Nov 2026`（2026-10 之后），作者 Chiara Schindler 隶属 University of Vienna（Boţ 研究组；p. 17 Acknowledgements 致谢 Radu Ioan Boţ）。
- **危险情形 (a)（隐藏的单调算子 a.s. 速率）**：全文（含 Sections 1–3、Appendix 与 Remarks 2.4, 3.2）检索未发现。
- **危险情形 (b)（声称凸优化结论可直接推广到单调方程/包含）**：全文（含附录与 Remark）检索未发现。全篇仅研究凸函数极小化的二阶 SDE；`inclusion` 仅在 p. 3 介绍前人一阶凸次微分包含 `[11]` 时出现，`monotone` 仅在参考文献 `[5]`（Boţ & Schindler `arXiv:2510.02951`，p. 20）出现。

---

### [33] `Bot_Schindler_EECT2025.txt` — On a Stochastic Differential Equation with Correction Term Governed by a Monotone and Lipschitz Continuous Operator

- **Title**: On a Stochastic Differential Equation with Correction Term Governed by a Monotone and Lipschitz Continuous Operator
- **Authors**: Radu Ioan Boţ, Chiara Schindler
- **arXiv / DOI / Version / Date**: `arXiv:2404.17986v1 [math.OC] 27 Apr 2024`；文本内无 DOI 与期刊出版信息。
- **Related claims tag（仅客观主题重叠）**: C1（单调方程的一阶带校正项 SDE `(SDE-M)` 及常步长无动量离散化 Stochastic OGDA 与 Stochastic EG）、C2（遍历/最佳迭代期望上界与期望遍历速率）、C3（连续时间 SDE 轨迹 a.s. 收敛）。

#### 1. 算法的迭代式

- **连续时间一阶带校正项 SDE `(SDE-M)`（p. 2；p. 5，无二阶惯性/动量项）**：

$$
d(X(t) + \mu(t) M(X(t))) = -(\gamma(t) - \dot{\mu}(t)) M(X(t))\, dt + \sigma(t, X(t))\, dW(t) \quad \forall t \gt 0, \qquad X(0) = X_0. \quad \text{(SDE-M)}
$$

- **离散时间算法 1：`(Stochastic OGDA)`（Section 4.1，p. 19，常步长 $\gamma \gt 0$，无 Nesterov 动量）**：

$$
x^{k+1} := x^k - 2\gamma M(x^k, \xi_k) + \gamma M(x^{k-1}, \xi_{k-1}) \qquad \forall k \ge 1. \quad \text{(Stochastic OGDA)}
$$

- **离散时间算法 2：`(Stochastic EG)`（Section 4.2，p. 22，常步长 $\gamma \gt 0$，无动量）**：

$$
y^k := x^k - \gamma M(x^k, \xi_k), \qquad x^{k+1} := x^k - \gamma M(y^k, \eta_k) \qquad \forall k \ge 0. \quad \text{(Stochastic EG)}
$$

#### 2. 对算子的假设

- **基本算子假设（p. 1）原文**：

> For a monotone and $L$-Lipschitz continuous operator $M : \mathbb{R}^n \to \mathbb{R}^n$, we examine the equation $M(x) = 0$ (1). We assume that the set of solutions of (1), denoted by $\operatorname{zer} M := \{x \in \mathbb{R}^n : M(x) = 0\}$, is nonempty. The operator $M : \mathbb{R}^n \to \mathbb{R}^n$ is said to be monotone if $\langle M(x) - M(y), x - y \rangle \ge 0$ for all $x, y \in \mathbb{R}^n$.

- **参数函数假设（p. 5，eq. (12)，连续时间）**：$0 \lt \mu_{\text{low}} \le \mu(t) \le \mu_{\text{up}} := \mu(0)$，$0 \lt \gamma_{\text{low}} \le \gamma(t) \le \gamma_{\text{up}}$ $\forall t \ge 0$，$\mu$ 在 $[0, +\infty)$ 上非增。
- **附加假设（Theorem 3.1(iii)，p. 15，仅连续时间）**：考虑 $\kappa$-strongly monotone 算子 $M$ 且 $\kappa \ge 1/(2\mu_{\text{up}})$。

#### 3. 对噪声和查询方式的假设

- **连续时间扩散项假设（p. 2，eq. (6)）原文**：

$$
\exists c_\sigma \gt 0 \text{ such that } \lVert \sigma(t, x') - \sigma(t, x) \rVert_F \le c_\sigma \lVert x' - x \rVert \ \forall t \gt 0, \qquad \sigma_\infty(t) := \sup_{x \in \mathbb{R}^n} \lVert \sigma(t, x) \rVert_F \le \sigma_* \ \forall t \gt 0. \quad \text{(6)}
$$

在 Theorem 2.4（p. 8）与 Theorem 3.1 的消失速率部分（pp. 14–15）额外假设扩散平方可积 $\int_0^{+\infty} \sigma_\infty(s)^2\, ds \lt +\infty$。
- **离散时间随机算子假设（Section 4，p. 19）原文**：

> "Throughout this section, we will assume that only a stochastic estimator $M(\cdot, \xi)$ is accessible instead of $M$ itself. The stochastic estimator is assumed to be unbiased, meaning that $\mathbb{E}_\xi(M(x, \xi)) = M(x)$ for all $x \in \mathbb{R}^n$. Further, it is required to have bounded variance, i.e., $\mathbb{E}_\xi(\lVert M(x, \xi) - M(x) \rVert^2) \lt \sigma_*^2$ for all $x \in \mathbb{R}^n$."

- **是否使用 same-sample**：**否**。Stochastic OGDA 每步仅抽一个新样本 $\xi_k$（重用前步已算出的 $M(x^{k-1}, \xi_{k-1})$）；Stochastic EG 每步在 $x^k$ 与 $y^k$ 分别使用独立随机变量 $\xi_k$ 与 $\eta_k$（参见滤子定义 $\mathcal{F}_k, \widehat{\mathcal{F}}_k$, p. 23）。
- **是否要求 batch 增长及精确增长率**：**否**。离散时间部分（Section 4）假设固定方差上界 $\sigma_*^2$，无 batch 增长。

#### 4. 主定理的结论句

- **连续时间 Theorem 2.4（p. 8，a.s. 收敛，无速率）原文**：

> Let $\operatorname{zer} M \neq \emptyset$, the diffusion term $\sigma : \mathbb{R}_+ \times \mathbb{R}^n \to \mathbb{R}^{n\times m}$ satisfy assumption (6), and $X$ be the unique trajectory process of `(SDE-M)`. If, in addition to (12), $\int_0^{+\infty} \sigma_\infty(s)^2 ds \lt +\infty$, then ... If, in addition, $-\infty \lt \dot{\mu}_{\text{up}} \le \dot{\mu}(t)$ for all $t \ge 0$ and $L \mu_{\text{up}} \lt 1$, then:
> (iii) almost surely $\lim_{t\to+\infty} \lVert M(X(t)) \rVert = 0$ and $\lim_{t\to+\infty} \lVert X(t) - x^* \rVert$ exists and is finite for all $x^* \in \operatorname{zer} M$;
> (iv) there exists a $\operatorname{zer} M$-valued random variable $x^*$ such that $\lim_{t\to+\infty} X(t) = x^*$ a.s.

- **连续时间 Theorem 3.1（pp. 14–15，遍历期望上界与遍历期望速率）原文**：
  - (i) 若 $\gamma$ 非增，则 $\mathbb{E}\left[\frac{1}{t}\int_0^t \langle X(s) - x^*, M(X(s)) \rangle ds\right] \le O\left(\frac{1}{\gamma(t)t}\right) + \frac{\sigma_*^2}{2\gamma(t)\mu(t)}$ 且 $\mathbb{E}\left[\frac{1}{t}\int_0^t \lVert M(X(s)) \rVert^2 ds\right] \le O\left(\frac{1}{\gamma(t)\mu(t)t}\right) + \frac{\sigma_*^2}{2\gamma(t)\mu(t)}$；若附加 $\int_0^{+\infty} \sigma_\infty^2(s) ds \lt +\infty$，则

$$
\mathbb{E}\left[\frac{1}{t} \int_0^t \langle X(s) - x^*, M(X(s)) \rangle ds\right] = O\left(\frac{1}{\gamma(t) t}\right), \qquad \mathbb{E}\left[\frac{1}{t} \int_0^t \lVert M(X(s)) \rVert^2 ds\right] = O\left(\frac{1}{\gamma(t) \mu(t) t}\right) \ \text{as } t \to +\infty.
$$

  - (ii) 若 $0 \lt \gamma_{\text{low}} \le \gamma(t)$ 且 $\int_0^\infty \sigma_\infty^2 ds \lt \infty$，则分别得 $O(1/t)$ 与 $O(1/(\mu(t) t))$；(iii) 强单调情形得指数衰减至 $O(\sigma_*^2)$ 邻域。
- **离散时间 Theorem 4.2（Stochastic OGDA，p. 21）原文**：

> Let $x^* \in \operatorname{zer} M$ and $\gamma \lt \frac{1}{4L}$. For all $K \ge 0$ it holds

$$
\min_{k=1,\dots,K+1} \mathbb{E}\left[\lVert M(x^k) \rVert^2\right] \le \mathbb{E}\left[ \frac{1}{K+1} \sum_{k=1}^{K+1} \lVert M(x^k) \rVert^2 \right] \le \frac{1}{K+1} \frac{2(1 - 4\gamma^2 L^2)}{\gamma^2 (1 - 16\gamma^2 L^2)} \left( 4 \lVert x^1 - x^* \rVert^2 + \frac{4\gamma^2 L^2 (1 - \gamma^2 L^2)}{1 - 4\gamma^2 L^2} \lVert x^1 - x^0 \rVert^2 + 8\gamma^2 \sigma_*^2 \right) + \frac{16\gamma^2 L^2 + 11}{1 - 16\gamma^2 L^2} \sigma_*^2,
$$

以及对应 gap 期望遍历界 $\mathbb{E}\left[\frac{1}{K+1}\sum_{k=2}^{K+2} \langle M(x^k), x^k - x^* \rangle\right] \le O\left(\frac{1}{K+1}\right) + O(\gamma \sigma_*^2)$。
- **离散时间 Theorem 4.4（Stochastic EG，p. 23）原文**：

> Let $x^* \in \operatorname{zer} M$ and $\gamma \lt \frac{1}{\sqrt{3} L}$. For all $K \ge 0$ it holds

$$
\min_{k=0,\dots,K} \mathbb{E}\left[\lVert M(x^k) \rVert^2\right] \le \mathbb{E}\left[ \frac{1}{K+1} \sum_{k=0}^K \lVert M(x^k) \rVert^2 \right] \le \frac{1}{K+1} \frac{1}{2(1 - 3 L^2 \gamma^2)} \lVert x^0 - x^* \rVert^2 + \frac{\gamma^2 (2 + 3 L^2 \gamma^2)}{1 - 3 L^2 \gamma^2} \sigma_*^2,
$$

$$
\mathbb{E}\left[ \frac{1}{K+1} \sum_{k=0}^K \langle M(y^k), y^k - x^* \rangle \right] \le \frac{1}{K+1} \frac{1}{2\gamma} \lVert x^0 - x^* \rVert^2 + \gamma (2 + 3 L^2 \gamma^2) \sigma_*^2.
$$

- **性质标注**：
  - 概率类型：**连续时间**：渐近 a.s. 轨迹收敛与 a.s. $\lim \lVert M(X(t)) \rVert = 0$（**无 a.s. 速率**）+ 遍历期望速率；**离散时间**：**仅遍历/最佳迭代期望上界**（至 $O(\sigma_*^2)$ 邻域；无 a.s. 速率，无高概率界）。
  - 迭代类型：连续时间收敛为 last-time，速率为**遍历时间平均**；离散时间为**遍历平均 / best iterate**（无 last-iterate 速率）。
  - 迭代点收敛：连续时间 **是**（a.s. 收敛，Theorem 2.4(iv)）；离散时间 **无**。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 (a)（附录/Remark 中隐藏的单调算子 a.s. 速率）**：全文（含 Section 1–4、Appendix 与 Remarks 3.2, 3.3）检索未发现。Theorem 2.4(iii)（p. 8）与 Remark 3.3（p. 18）仅给出连续时间渐近极限 $\lim_{t\to+\infty}\lVert M(X(t))\rVert = 0$ a.s. 与 $\lim_{t\to+\infty} (\Phi(X(t), y^*) - \Phi(x^*, Y(t))) = 0$ a.s.，不含任何 a.s. 速率；离散时间 Section 4 仅含遍历期望上界。
- **危险情形 (b)**：不适用（本文直接针对单调方程 $M(x)=0$）。
- **危险情形 3**：未命中（发布日期 2024-04-27，早于 2026-10）。

---

### [34] `2611.14078.txt` — Decay Rates for Monotone Operator Flows in the Space of Probability Measures

- **Title**: Decay Rates for Monotone Operator Flows in the Space of Probability Measures
- **Authors**: Radu Ioan Boţ, Alberto Domínguez Corella, and Trí Minh Lê（Boţ 与 Lê 隶属 Faculty of Mathematics, University of Vienna；Domínguez Corella 隶属 Universidad de Sonora）
- **arXiv / DOI / Version / Date**: `arXiv:2611.14078v1 [math.FA] 10 Nov 2026`；全文未含论文 DOI（首页资助号 FWF `[10.55776/STA223]`）。
- **Related claims tag（仅客观主题重叠）**: C1（确定性 Wasserstein 空间连续时间单调算子流、Tikhonov 正则化流与离散时间 Halpern 型迭代）、C2（确定性连续时间残差速率 $o(t^{-1/2})$ 与 $O(1/t)$，以及 Remark 2.30 确定性离散时间速率 $O(k^{-\min\{\alpha-1,1\}})$）、C3（确定性连续流与离散迭代在 $W_2$ 下的强收敛）。

#### 1. 算法的迭代式

- **连续时间单调算子流（Definition 2.8，p. 8，eq. (2.2)）**：

$$
\partial_t \mu_t - \operatorname{div}(A_{\mu_t} \mu_t) = 0, \qquad \mu_{t_0} = \mu_0. \quad \text{(2.2)}
$$

- **连续时间 Tikhonov 正则化流（Definition 2.15，p. 10，eq. (2.5)）**：

$$
\partial_t \mu_t - \operatorname{div}\left( (A_{\mu_t} + \varepsilon(t)\operatorname{id}) \mu_t \right) = 0, \qquad \mu_{t_0} = \mu_0. \quad \text{(2.5)}
$$

- **离散时间 Halpern 型算法（非扩张算子 $B$，Theorem 2.27，p. 12，eq. (2.9)）**：给定参考点 $v \in \mathbb{R}^d$、初值 $\mu_0 \in \mathcal{P}_2(\mathbb{R}^d)$ 与 $(\alpha_k)_{k\in\mathbb{N}\cup\{0\}} \subseteq (0, 1)$，

$$
\mu_{k+1} := \left( \alpha_k v + (1 - \alpha_k) B_{\mu_k} \right)_\# \mu_k \qquad \text{for } k \in \mathbb{N} \cup \{0\}. \quad \text{(2.9)}
$$

- **离散时间 Halpern 型算法（$\beta$-cocoercive 算子 $A$，Corollary 2.32，p. 13，eq. (2.10)）**：对 $\tau \in (0, 2\beta]$，

$$
\mu_{k+1} := \left( \alpha_k v + (1 - \alpha_k) (\operatorname{id} - \tau A_{\mu_k}) \right)_\# \mu_k \qquad \text{for } k \in \mathbb{N} \cup \{0\}. \quad \text{(2.10)}
$$

#### 2. 对算子的假设

- **空间与算子定义（Section 2.1，p. 7）**：2-Wasserstein 空间 $(\mathcal{P}_2(\mathbb{R}^d), W_2)$，算子 $A = (A_\mu)_{\mu\in\mathcal{P}_2(\mathbb{R}^d)}$ 满足 $A_\mu \in L^2(\mu)^d$。
- **Monotone（Definition 2.1，p. 7，eq. (2.1)）原文**：

> We say that an operator $A$ on $\mathcal{P}_2(\mathbb{R}^d)$ is monotone if

$$
\int_{\mathbb{R}^{2d}} \langle A_\mu(x) - A_\nu(y), x - y \rangle\, d\gamma(x, y) \ge 0 \qquad \forall \gamma \in \Gamma_o(\mu, \nu), \quad \text{(2.1)}
$$

> for any $\mu, \nu \in \mathcal{P}_2(\mathbb{R}^d)$, where $\Gamma_o(\mu, \nu)$ denotes the set of optimal couplings between $\mu$ and $\nu$.

- **Demicontinuous（Definition 2.4，p. 8）原文**：对任意 $\mu_n \to \mu$ in $W_2$，$\sup_{n\in\mathbb{N}} \lVert A_{\mu_n} \rVert_{L^2(\mu_n)^d} \lt +\infty$ 且 $(\operatorname{id}, A_{\mu_n})_\# \mu_n \rightharpoonup (\operatorname{id}, A_\mu)_\# \mu$ narrowly。
- **$\beta$-Cocoercive（Definition 2.10，p. 9，eq. (2.3)，用于 Theorem 2.11 与 Corollary 2.32）原文**：

$$
\int_{\mathbb{R}^{2d}} \langle A_\mu(x) - A_\nu(y), x - y \rangle\, d\gamma(x, y) \ge \beta \int_{\mathbb{R}^{2d}} \lvert A_\mu(x) - A_\nu(y) \rvert^2\, d\gamma(x, y) \qquad \forall \gamma \in \Gamma_o(\mu, \nu). \quad \text{(2.3)}
$$

- **Nonexpansive（Definition 2.22，p. 11，eq. (2.6)，用于 Theorem 2.27）原文**：

$$
\int_{\mathbb{R}^{2d}} \lvert B_\mu(x) - B_\nu(y) \rvert^2\, d\gamma(x, y) \le \int_{\mathbb{R}^{2d}} \lvert x - y \rvert^2\, d\gamma(x, y) \qquad \forall \gamma \in \Gamma_o(\mu, \nu). \quad \text{(2.6)}
$$

- **解集非空**：$\operatorname{zer}(A) \neq \emptyset$（Theorems 2.11, 2.18, Corollary 2.19, Corollary 2.32）或 $\operatorname{fix}(B) \neq \emptyset$（Theorem 2.27）。

#### 3. 对噪声和查询方式的假设

- **未找到**。全文研究确定性 Wasserstein 空间中的连续时间平均场单调算子流与确定性 Halpern 离散迭代；不含随机算子噪声、随机 oracle、采样、same-sample 或 mini-batch（"probability measures" 为状态空间 $\mathcal{P}_2(\mathbb{R}^d)$ 中的群体测度）。

#### 4. 主定理的结论句

- **Theorem 2.11（p. 9，eq. (2.4)，$\beta$-cocoercive 连续流）原文**：

> Let $\mu_0 \in \mathcal{P}_2(\mathbb{R}^d)$ and $\beta \gt 0$ be given. Suppose that $A$ is a $\beta$-cocoercive operator satisfying $\operatorname{zer}(A) \neq \emptyset$. Let $\mu : [t_0, +\infty) \to \mathcal{P}_2(\mathbb{R}^d)$ be the unique solution of (2.2). The following statements hold.
> - For every $t \in [t_0, +\infty)$ and every $\nu \in \operatorname{zer}(A)$, $\frac{1}{2} W_2^2(\mu_t, \nu) + \beta \int_{t_0}^t \lVert A_{\mu_s} \rVert_{L^2(\mu_s)^d}^2 ds \le \frac{1}{2} W_2^2(\mu_0, \nu)$ (2.4).
> - $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} = o(t^{-1/2})$ and $\lvert \mu' \rvert(t) = o(t^{-1/2})$ as $t \to +\infty$.
> Moreover, there exists $\mu_\circ \in \operatorname{zer}(A)$ such that $W_2(\mu_t, \mu_\circ) \to 0$ as $t \to +\infty$.

- **Theorem 2.18 & Corollary 2.19（pp. 10–11，demicontinuous monotone Tikhonov 连续流）原文**：

> **Theorem 2.18 (pp. 10–11):** "Then $\lvert \mu' \rvert(t) \to 0$ and $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} \to 0$ as $t \to +\infty$. More precisely, there holds $\lvert \mu' \rvert(t) = O(\min\{R_1(t), R_2(t)\})$ and $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} = O(\min\{R_1(t), R_2(t)\} + \varepsilon(t))$ as $t \to +\infty$ ... Moreover, $W_2(\mu_t, \delta_{\operatorname{proj}_K(0)}) \to 0$ as $t \to +\infty$, where $K \subseteq \mathbb{R}^d$ is as in Lemma 2.17."
> **Corollary 2.19 (p. 11):**
> - If $t_0 \gt 0$ and $\varepsilon(t) = \alpha/t$ for some $\alpha \gt 0$, then $\lvert \mu' \rvert(t) = O(t^{-\min\{\alpha, 1\}})$ and $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} = O(t^{-\min\{\alpha, 1\}})$ as $t \to +\infty$.
> - If $t_0 \gt 0$ and $\varepsilon(t) = \alpha/t^q$ for some $\alpha \gt 0$ and $q \in (0, 1)$, then $\lvert \mu' \rvert(t) = O(1/t)$ and $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} = O(1/t^q)$ as $t \to +\infty$.
> - If $t_0 \gt 1$ and $\varepsilon(t) = 1/(t \log t)$, then $\lvert \mu' \rvert(t) = O(1/\log t)$ and $\lVert A_{\mu_t} \rVert_{L^2(\mu_t)^d} = O(1/\log t)$ as $t \to +\infty$.

- **Theorem 2.27（p. 12）、Remark 2.30（p. 13）与 Corollary 2.32（p. 13）（离散时间 Halpern 迭代）原文**：

> **Theorem 2.27 (p. 12):** Under $\sum_{k=0}^{+\infty} \alpha_k = +\infty$, $\alpha_k \to 0$ (2.7), and ($\sum_{k=0}^{+\infty} \lvert \alpha_{k+1} - \alpha_k \rvert \lt +\infty$ or $\lvert \alpha_{k+1} - \alpha_k \rvert / \alpha_{k+1} \to 0$) (2.8), for (2.9): "Then, $W_2(\mu_k, \delta_{\operatorname{proj}_Q(v)}) \to 0$, where $Q$ is the set defined in Lemma 2.26."
> **Remark 2.30 (p. 13):** "The estimates obtained in the proof of Theorem 2.27, together with the arguments of [13, Theorem 4.6], can yield quantitative convergence rates for the choice $\alpha_k = (\alpha - 1)/(k + \alpha)$ with $\alpha \gt 1$. More precisely, one has $\operatorname{Var}(\mu_k)^{1/2} = O(k^{-(\alpha - 1)})$ and $W_2(\mu_k, \mu_{k-1}) + W_2(\mu_k, (B_{\mu_k})_\# \mu_k) = O(k^{-\min\{\alpha - 1, 1\}})$ as $k \to +\infty$."
> **Corollary 2.32 (p. 13):** For $\beta$-cocoercive $A$, $\tau \in (0, 2\beta]$, and (2.10): "Then, $W_2(\mu_k, \delta_{\operatorname{proj}_K(v)}) \to 0$, where $K$ is the set defined in Lemma 2.17."

- **性质标注**：
  - 概率类型：**确定性**（非期望、非 a.s.、非高概率）。
  - 迭代类型：**last iterate / last-time trajectory**（$\mu_t$ 与 $\mu_k$）。
  - 迭代/轨迹收敛：**是**（在 $W_2$ 度量下强收敛至 $\operatorname{zer}(A)$ 或 $\operatorname{fix}(B)$ 中的元素；Tikhonov 流与 Halpern 迭代收敛至 Dirac 测度）。
  - 下界：**无**。

#### 危险情形核查

- **危险情形 3 命中（日期与研究组）**：`arXiv:2611.14078v1 [math.FA] 10 Nov 2026`（2026-10 之后），作者 Radu Ioan Boţ、Alberto Domínguez Corella、Trí Minh Lê（Boţ 研究组 / University of Vienna）。
- **危险情形 (a)（隐藏的单调算子随机 a.s. 速率）**：全文（含 Section 1–6 及全部 Remarks 2.2–2.31, 4.3–4.8）检索未发现。全文均为确定性流与确定性 Halpern 迭代，无任何随机噪声或 a.s. 速率。
- **危险情形 (b)（凸优化/不动点声称可直接推广到随机单调方程/包含）**：全文检索未发现。本文 Proposition 2.23（p. 12）与 Corollary 2.32（p. 13）仅针对确定性 Wasserstein 非扩张算子与确定性 $\beta$-cocoercive 算子建立等价关系并应用确定性 Halpern 迭代，未涉及随机单调方程/包含。

---

### [35] `2609.14953.txt` — Distributed Fast Fixed-Point Algorithms for Composite Monotone Inclusions over Networks

- **Title**: Distributed Fast Fixed-Point Algorithms for Composite Monotone Inclusions over Networks
- **Authors**: Nghia Nguyen-Trung, Ion Necoara, and Quoc Tran-Dinh
- **arXiv / DOI**: `arXiv:2609.14953v1 [math.OC]`（DOI：原文未见）
- **Version / Date**: v1, `14 Sep 2026`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C3`

#### 1. 算法的迭代式

- **中心化算法 `(FFP)`**（eq. `(FFP)`, p. 10）：针对复合单调包含 $0 \in \Phi x^\star := Gx^\star + Tx^\star$（eq. `(CI)`, p. 10），从 $x^0 \in \operatorname{dom}(T)$、$y^{-1}=z^0=x^0$ 出发，取 $\xi^k \in T x^k$：

> $\hat{x}^k = \frac{t_k - r}{t_k} x^k + \frac{r}{t_k} z^k$
>
> $y^k = \hat{x}^k - (\eta \gamma_k - \beta_k)(G y^{k-1} + \xi^k)$
>
> $x^{k+1} = \hat{x}^k - \eta(G y^k + \xi^{k+1}) + \beta_k(G y^{k-1} + \xi^k)$
>
> $z^{k+1} = z^k - \frac{\nu_k}{r}(G y^k + \xi^{k+1})$

  其中参数按 `Theorem 3.1` eq. `(16)`（p. 13）取 $r \gt 2$，$\omega := r^2 - 3r + 3$，$\delta \in (0, r-2)$，$0 \lt \eta \le \frac{1}{2\sqrt{1+\omega} L}$，$0 \lt \nu \lt (r-2-\delta)\eta$，$t_k := k + t_0$，$\beta_k := \frac{\delta \eta (t_k - r)}{2(r-1)t_k}$，$\nu_k := \frac{\nu (t_k - 1)}{t_k}$，$\gamma_k := 1$。
- **等价单循环形式 `(FFP+)`**（eq. `(FFP+)`, p. 11）：令 $\hat{w}^k := Gy^{k-1} + \xi^k$：

> $x^{k+1} = y^k - \eta \hat{w}^{k+1} + \eta \gamma_k \hat{w}^k, \quad \xi^{k+1} \in T x^{k+1},$
>
> $\hat{w}^{k+1} = G y^k + \xi^{k+1},$
>
> $y^{k+1} = y^k + \theta_k (y^k - y^{k-1}) - \hat{\eta}_k \hat{w}^{k+1} + \hat{\gamma}_k \hat{w}^k - \hat{\lambda}_k \hat{w}^{k-1}.$

- **Co-coercive 情形 `(FFP2)`**（eq. `(FFP2)`, p. 19）与 **`(FFP2+)`**（eq. `(FFP2+)`, p. 21）：令 $G_\eta x := \frac{1}{\eta}(x - J_{\eta T}(x - \eta Gx))$（eq. `(29)`, p. 18）：

> $y^k = \frac{t_k - r}{t_k} x^k + \frac{r}{t_k} z^k, \qquad x^{k+1} = y^k - \eta G_\eta y^k, \qquad z^{k+1} = z^k - \frac{\nu_k}{r} G_\eta y^k.$

- **三算子与分布式算法**：
  - 三算子变体 `(FFP3)` 与 `(FFP3+)`（p. 24）。
  - 网络相关步长分布式算法 `Algorithm 1 (ND-DFFP)`（p. 30）与 co-coercive 版本 `(ND-DFFP2)`（p. 38），其中 `Algorithm 1 (ND-DFFP)`（p. 30）迭代为：

> $s^k := \hat{u}^k + \gamma_k \hat{w}_u^k, \quad d^k := \frac{1}{2}(s^k - W s^k),$
>
> $u^{k+1} := J_{\tau \mathbf{T}}(s^k - \tau \tilde{v}^k - \tau \mathbf{G}\hat{u}^k + \tau \sigma \gamma_k d^{k-1} - 2\tau\sigma d^k),$
>
> $\hat{w}_u^{k+1} := \hat{u}^k - u^{k+1} + \gamma_k \hat{w}_u^k,$
>
> $\hat{u}^{k+1} := \hat{u}^k + \theta_k(\hat{u}^k - \hat{u}^{k-1}) - \hat{\eta}_k \hat{w}_u^{k+1} + \hat{\gamma}_k \hat{w}_u^k - \hat{\lambda}_k \hat{w}_u^{k-1},$
>
> $\tilde{v}^{k+1} := \tilde{v}^k + \theta_k(\tilde{v}^k - \tilde{v}^{k-1}) + \sigma(\hat{\eta}_k d^k - \hat{\gamma}_k d^{k-1} + \hat{\lambda}_k d^{k-2}).$

  - 网络无关异构步长分布式算法 `Algorithm 2 (NI-DFFP)`（p. 42）及 co-coercive 版本 `(NI-DFFP2)`（p. 44）。

#### 2. 对算子的假设

- **`Assumption 3.1`（p. 11，中心化单调 Lipschitz 情形）**：
> "Assumption 3.1. The composite inclusion (CI) satisfies the following conditions:
> (i) (Maximal monotonicity) $G + T$ is maximally monotone.
> (ii) (Lipschitz continuity) $G$ is $L$-Lipschitz continuous."

- **`Assumption 3.2`（p. 18，中心化 co-coercive 与 co-hypomonotone 情形）**：
> "Assumption 3.2. For problem (CI), there exist $L \gt 0$ and $\rho \ge 0$ with $L\rho \lt 1$ such that:
> (i) (Co-coercivity) $G$ is $\frac{1}{L}$-co-coercive.
> (ii) (Maximal co-hypomonotonicity) $T$ is maximally $\rho$-co-hypomonotone."

- **`Theorem 3.3`（p. 24）与 `Theorem 3.4`（p. 26，三算子情形 `0 \in Au + Bu + Cu`）**：
> "suppose that $A$ and $C$ are maximally monotone and $B$ is monotone and $L_B$-Lipschitz continuous." (`Theorem 3.3`, p. 24)
> "suppose that $A$ and $C$ are maximally monotone and $B$ is $\frac{1}{L_B}$-co-coercive." (`Theorem 3.4`, p. 26)

- **`Assumption 4.1`（p. 30，分布式单调 Lipschitz 情形）**：
> "Assumption 4.1. The distributed composite inclusion (DCI) satisfies the following conditions:
> (i) (Local maximal monotonicity) $\Phi_i := G_i + T_i$ is maximally monotone for all $i \in [n]$.
> (ii) (Local Lipschitz continuity) $G_i$ is $L$-Lipschitz continuous for all $i \in [n]$."

- **`Assumption 4.2`（p. 37，分布式 co-coercive 情形）**：
> "Assumption 4.2. The distributed composite inclusion (DCI) satisfies the following conditions:
> (i) (Local co-coercivity) $G_i$ is $\frac{1}{L}$-co-coercive, for all $i \in [n]$.
> (ii) (Local maximal monotonicity) $T_i$ is maximally monotone for all $i \in [n]$."

- **`Theorem 5.1`（p. 42）与 `Theorem 5.2`（p. 44，异构步长分布式情形）**：各节点 $G_i$ monotone 且 $L_i$-Lipschitz（或 $\frac{1}{L_i}$-co-coercive），$T_i$ maximally monotone。
- **Restricted gap 附加正则性假设**：`Assumption 2.1`（内点解 $u^\dagger \in \operatorname{zer}(\Phi) \cap \bigcap_{i=1}^n \operatorname{int}(\operatorname{dom}(T_i))$, p. 9）或 `Assumption 2.2`（公共定义域有界、相对内点非空、$T_i = S_i + N_{C_i}$ 且 $S_i$ 有界, p. 9）。

#### 3. 对噪声和查询方式的假设

- **未找到**：本文为完全确定性算法与分析（全文非参考文献页中未出现任何随机 oracle、随机噪声、same-sample 或 mini-batch 假设；仅 p. 9 出现图混合矩阵术语 "Symmetric doubly stochastic matrix"）。
- **Same-sample**：否（纯确定性全算子精确求值）。
- **Batch size 增长**：否（无随机采样/batch）。

#### 4. 主定理的结论句

- **`Theorem 3.1`（p. 13–14，中心化 `FFP`，`Assumption 3.1`）**：
> "(i) (The $O(1/k^2)$ convergence rates) There exists $\xi^k \in T x^k$ such that
> $\|Gx^k + \xi^k\|^2 \le \frac{r-1}{\delta\eta(k+t_0-r)^2} R_0^2$ and $\|Gy^{k-1} + \xi^k\|^2 \le \frac{4(r-1)}{\delta\eta(k+t_0-r)^2} R_0^2$, (17)
> (ii) (The $o(1/k^2)$ convergence rates) There exist $\xi^k \in T x^k$ for all $k \ge 0$ such that
> $\lim_{k\to\infty} k^2 \|Gx^k + \xi^k\|^2 = 0$ and $\lim_{k\to\infty} k^2 \|Gy^{k-1} + \xi^k\|^2 = 0$. (18)
> (iii) (The convergence of iterates) All $\{x^k\}$, $\{\hat{x}^k\}$, $\{y^k\}$, and $\{z^k\}$ converge to $x^\star \in \operatorname{zer}(\Phi)$."

  `Corollary 3.1`（p. 17）对 `(FFP+)` 给出完全相同的 $O(1/k^2)$、$o(1/k^2)$ 速率与 $\{x^k\},\{y^k\} \to x^\star$。
- **`Theorem 3.2`（p. 19–20，中心化 `FFP2`，`Assumption 3.2`）与 `Corollary 3.2`（p. 21）**：
> "(i) (The $O(1/k^2)$ rates) There exist $\xi^k \in T x^k$ for all $k \ge 0$ such that: $\|Gy^{k-1} + \xi^k\|^2 \le \frac{2R_0^2}{\eta(k+t_0-1)^2}$ and $\|Gx^k + \xi^k\|^2 \le \frac{2(1+L\eta)^2 R_0^2}{\eta(k+t_0-1)^2}$, (37)
> (ii) (The $o(1/k^2)$ rates) There exist $\xi^k \in T x^k$ for all $k \ge 0$ such that: $\lim_{k\to\infty} k^2 \|Gy^{k-1} + \xi^k\|^2 = 0$ and $\lim_{k\to\infty} k^2 \|Gx^k + \xi^k\|^2 = 0$. (38)
> (iii) (The convergence of iterates) All $\{x^k\}$, $\{y^k\}$, and $\{z^k\}$ converge to $x^\star \in \operatorname{zer}(\Phi)$."

- **`Theorem 3.3`（p. 24–25）与 `Theorem 3.4`（p. 26，三算子 `FFP3`/`FFP3+`）**：$\|G_{\sigma^{-1}} u^k\|^2$ 具确定性 $O(1/k^2)$ 与 $o(1/k^2)$ 速率，且全部迭代序列收敛至 $u^\star \in \operatorname{zer}(A+B+C)$。
- **`Theorem 4.1`（p. 30–31）、`Theorem 4.2`（p. 38）、`Theorem 5.1`（p. 42–43）、`Theorem 5.2`（p. 44–45，分布式算法）**：
> "(i) (Local iterates) The local iterates $\{u_{[i]}^k\}$ and $\{\hat{u}_{[i]}^k\}$ converge to the same $u^\star \in \operatorname{zer}(\Phi)$ of the original (DCI) problem for all nodes $i \in [n]$.
> (ii) (Consensus errors) The consensus errors $\|\Pi u^k\|$ and $\|\Pi \hat{u}^k\|$ converge to zero at the rate of $o(1/k)$.
> (iii) (Aggregated residual) The aggregated residual $\|\sum_{i=1}^n G_i u_{[i]}^k + \xi_i^k\|$ converges to zero at the rate of $o(1/k)$, where $\xi_i^k \in T u_{[i]}^k$.
> (iv) (Restricted gap) If, in addition, Assumption 2.1 holds, then the restricted gap value $\operatorname{Gap}_{\mathcal{B}}(\bar{u}^k)$ converges to zero at the rate of $o(1/k)$, where $\bar{u}^k := \frac{1}{n}\sum_{i=1}^n u_{[i]}^k$. Otherwise, if, in addition, Assumption 2.2 holds, then $\operatorname{Gap}_{\mathcal{B}}(p^k)$ converges to zero at an $o(1/k)$ convergence rate, where $p^k := \operatorname{proj}_{\mathcal{B}}(\bar{u}^k)$.
> (v) (FBS residual) For a given $\lambda \in (0, 1/L)$, if, in addition, Assumption 2.1 holds, then $\|G_\lambda \bar{u}^k\|^2$ converges to zero at an $o(1/k)$ convergence rate. Otherwise, if, in addition, Assumption 2.2 holds, then $\|G_\lambda p^k\|^2$ converges to zero at an $o(1/k)$ convergence rate, where $p^k := \operatorname{proj}_{\mathcal{B}}(\bar{u}^k)$.
> (vi) (Special case) If $T_i = 0$ for all $i \in [n]$ (i.e., (DCI) reduces to (DNE)), then $\|\sum_{i=1}^n G_i \bar{u}^k\|$ converges to zero at the rate of $o(1/k)$." (`Theorem 4.1`, p. 31；`Theorems 4.2, 5.1, 5.2` 同构)

- **结果属性汇总**：
  - **概率模式**：确定性（deterministic；无 expectation / a.s. / high-prob）
  - **迭代类型**：last iterate（分布式 restricted gap 与 FBS 残差在网络平均迭代 $\bar{u}^k$ 或其投影 $p^k$ 上评估，非时间平均）
  - **迭代点收敛**：**是**（确定性全序列点收敛）
  - **下界**：**否**（仅 p. 45 提及引用 [35] 的 restricted gap 最优性，未证明新下界）

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendix A–D` 与唯一 `Remark 5.1`, p. 45）检索未发现（全文为纯确定性分析）。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文检索未发现正向声称；相反，正文 Section 1（p. 7）明确指出二者不能直接推广：
> "We emphasize that developing accelerated methods in this setting is nontrivial, since much of the existing analysis for accelerated methods in convex optimization does not directly extend to monotone inclusions due to the absence of objective functions." (p. 7)

---

### [36] `2301.03113.txt` — Randomized Block-Coordinate Optimistic Gradient Algorithms for Root-Finding Problems

- **Title**: Randomized Block-Coordinate Optimistic Gradient Algorithms for Root-Finding Problems
- **Authors**: Quoc Tran-Dinh and Yang Luo
- **arXiv / DOI**: `arXiv:2301.03113v5 [math.OC]`（标头："Submitted to Mathematics of Operations Research"；p. 32 注有 "(This is a correction for the published version on MOR)"）
- **Version / Date**: v5, `11 Jun 2025`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C3`

#### 1. 算法的迭代式

- **非加速随机块坐标乐观梯度 `(RCOG)`**（eq. `(RCOG)`, p. 8）：从 $x^0 \in \operatorname{dom}(G)$、$x^{-1}:=x^0$ 出发，每步独立同分布按分布 `(9)` 抽取块坐标 $i_k \in [n]$：

> $x^{k+1} := x^k - \frac{\eta_{i_k}}{p_{i_k}}\left(G_{[i_k]} x^k - \gamma_{i_k} G_{[i_k]} x^{k-1}\right)$

- **加速随机块坐标乐观梯度 `(ARCOG)`**（eq. `(ARCOG)`, p. 11）：从 $x^0 \in \operatorname{dom}(G)$、$x^{-1}:=x^0$ 出发，抽取 $i_k \in [n]$：

> $x^{k+1} := x^k + \theta_k(x^k - x^{k-1}) - \frac{\eta_k}{p_{i_k}}\left(G_{[i_k]} x^k - \gamma_k G_{[i_k]} x^{k-1}\right)$

  其中 `Theorem 2` eq. `(23)`（p. 12）取定 $r \gt 2$、$0 \lt \omega \lt \min\{2\beta_i p_i : i \in [n]\}$：

> $\theta_k := \frac{k}{k+r+2}, \qquad \gamma_k := \frac{k}{k+r}, \qquad \eta_k := \frac{\omega(k+r)}{k+r+2}.$

  避免全维更新的等价实用形式见 `Proposition 1` eqs. `(16)–(17)`（p. 11）。
- **有限和包含 `(FNI)` 的联邦学习算法**：
  - `Algorithm 1 (FedOG)`（p. 19）：将 `RCOG` 应用于 Tseng 的 FBFS 算子 $S_\lambda x$（eq. `(41)–(42)`, p. 18）。
  - `Algorithm 2 (AcFedDR)`（p. 20–21）：将 `ARCOG` 应用于 Douglas–Rachford 分裂算子 $V_\beta u := \frac{1}{\beta}(J_{\beta \mathcal{T}} u - J_{\beta \mathcal{G}}(2 J_{\beta \mathcal{T}} u - u))$（eq. `(45)`, p. 20），其中 eq. `(AcFedDR)`（p. 20）为：

> $\hat{u}^k := J_{\beta T}\left(\frac{1}{n}\sum_{i=1}^n u_i^k\right), \quad \hat{g}_{i_k}^{k-1} := \hat{u}^{k-1} - J_{\beta G_{i_k}}(2\hat{u}^{k-1} - u_{i_k}^{k-1}), \quad g_{i_k}^k := \hat{u}^k - J_{\beta G_{i_k}}(2\hat{u}^k - u_{i_k}^k),$
>
> $u_i^{k+1} := u_i^k + \theta_k(u_i^k - u_i^{k-1}) - \frac{\eta_k}{\beta p_i}(g_{i_k}^k - \gamma_k \hat{g}_{i_k}^{k-1}) \quad (i = i_k), \qquad u_i^{k+1} := u_i^k + \theta_k(u_i^k - u_i^{k-1}) \quad (i \ne i_k).$

#### 2. 对算子的假设

- **`Assumption 1`（p. 8，用于 `RCOG` 解 `Gx^\star = 0`）**：
> "Assumption 1. The operator $G$ in (NE) is $L_i$-block coordinate-wise Lipschitz continuous, i.e. there exists $L := (L_1, \cdots, L_n) \in [0, +\infty)^n$ such that for any $x, y \in \operatorname{dom}(G)$:
> $\|[Gx]_i - [Gy]_i\| \le L_i \|x_i - y_i\|$, for all $i \in [n]$. (7)
> Weak-Minty solution: There exist $\rho := (\rho_1, \cdots, \rho_n) \in [0, L]$ and $x^\star \in \operatorname{zer}(G)$ of (NE) such that:
> $\langle Gx, x - x^\star \rangle \ge -\rho \circ \|Gx\|^2$, for all $x \in \operatorname{dom}(G)$. (8)"

- **`Assumption 2`（p. 10，用于 `ARCOG` 解 `Gx^\star = 0`）**：
> "Assumption 2. The operator $G$ in (NE) is $\bar{\beta}$-co-coercive, i.e. there exists $\bar{\beta} := (\bar{\beta}_1, \cdots, \bar{\beta}_n) \in [0, +\infty)^n$ such that for any $x, y \in \operatorname{dom}(G)$:
> $\langle Gx - Gy, x - y \rangle \ge \bar{\beta} \circ \|Gx - Gy\|^2$. (CP)"

- **`Assumption 3`（p. 18，用于 `Algorithm 1 (FedOG)` 解 `(FNI)`）**：
> "Assumption 3. For (FNI), each $G_i$ is $L$-Lipschitz continuous for $i \in [n]$ and $T$ is maximally monotone. For any $(x_1, u_1) \in \operatorname{gra}(G_1 + nT)$ and $(x_i, u_i) \in \operatorname{gra}(G_i)$ for $i = 2, \cdots, n$ and $s_i \in \mathbb{R}^p$ ($i \in [n]$) such that $\sum_{i=1}^n s_i = 0$, there exist $\rho \gt 0$ and a solution $x^\star \in \operatorname{zer}(G+T)$ such that $8L\rho \le 1$ and $\langle u_i + s_i, x_i - x^\star \rangle \ge -\rho\|u_i + s_i\|^2$ for all $i \in [n]$."

- **`Theorem 4`（p. 20，用于 `Algorithm 2 (AcFedDR)` 解 `(FNI)`）**：
> "Assume that $\operatorname{zer}(G + T) \ne \emptyset$ and $G_i$ ($i \in [n]$) and $T$ in (FNI) are maximally monotone."

#### 3. 对噪声和查询方式的假设

- **无加性随机 oracle 噪声**（未找到任何噪声方差假设）：随机性完全来自每步独立同分布的块坐标随机抽样，eq. `(9)`（p. 8）：
> "$\operatorname{Prob}(i_k = i) = p_i$, for all $i \in [n]$, (9)
> where $p_i \gt 0$ for all $i \in [n]$ and $\sum_{i=1}^n p_i = 1$ is a given probability distribution."
- **Same-sample**：无随机数据样本噪声；但在每次迭代 $k$ 中，对**同一个被抽中的块坐标** $i_k$ 在两个相邻迭代点 $x^k$ 与 $x^{k-1}$ 上分别作精确块算子求值 $[Gx^k]_{i_k}$ 与 $[Gx^{k-1}]_{i_k}$（p. 9："RCOG uses two block-coordinate evaluations $[Gx^k]_{i_k}$ and $[Gx^{k-1}]_{i_k}$ of $G$ evaluated at the two consecutive iterates $x^k$ and $x^{k-1}$, respectively"；`ARCOG` p. 11 同理）。在 `AcFedDR`（p. 20–21）中则对随机抽中的单个用户 $i_k$ 精确计算其 resolvent $J_{\beta G_{i_k}}$（并于服务端精确计算 $J_{\beta T}$）。
- **Batch size 增长**：**否**（每步抽取固定 1 个块 $i_k \in [n]$；p. 11 与 `Remark 6` p. 20 仅提及可扩展至每步抽取固定分布的子集 $S_k \subset [n]$，无随迭代增长的 batch size）。

#### 4. 主定理的结论句

- **`Theorem 1`（p. 9，非加速 `RCOG`，`Assumption 1`）**：
> "Moreover, for $\psi_{\min} := \min\{\psi_i : i \in [n]\} \gt 0$, the following convergence bound also holds:
> $\frac{1}{K+1}\sum_{k=0}^K \mathbb{E}[\|Gx^k\|^2] \le \frac{1}{\psi_{\min}(K+1)}\sum_{k=0}^K \psi \circ \mathbb{E}[\|Gx^k\|^2] \le \frac{3\|x^0 - x^\star\|^2}{\psi_{\min}(K+1)}$." (eq. `(14)`, p. 9)

  另见 `Remark 1`（p. 10）：
> "From Lemma 1, by applying the supermartingale theorem [80, Theorem 1], we can also prove that $\sum_{k=0}^\infty \|Gx^k\|^2 \lt +\infty$ almost surely, leading to $\lim_{k\to\infty} \|Gx^k\| = 0$ almost surely."

- **`Theorem 2`（p. 12–13，加速 `ARCOG`，`Assumption 2`）**及附录 **`Lemma 7`（p. 32–34）**：
> "(ii) [Big-O and small-o convergence rates] We have the following convergence rates:
> $\mathbb{E}[\|x^{k+1}-x^k\|^2] \le \frac{\omega^2 C_2}{2(k+r+2)^2} \cdot \|x^0-x^\star\|^2$,
> $\mathbb{E}[\|Gx^k\|^2] \le \frac{2(r+1)^2(C_0+C_2)}{(r-1)^2(k+r-1)(k+r+2)} \cdot \|x^0-x^\star\|^2$,
> $\lim_{k\to\infty} (k+r+2)^2 \cdot \mathbb{E}[\|x^{k+1}-x^k\|^2] = 0$,
> $\lim_{k\to\infty} (k+r-1)(k+r+2) \cdot \mathbb{E}[\|Gx^k\|^2] = 0$. (25)
> (iii) [Almost sure convergence] The following statements hold in the almost sure sense:
> $\sum_{k=0}^{+\infty}(k+r+2)\|x^{k+1}-x^k\|^2 \lt +\infty$ and $\sum_{k=0}^{+\infty}(k+r+1)\|Gx^k\|^2 \lt +\infty$,
> $\lim_{k\to\infty} k^2 \|x^{k+1}-x^k\|^2 = 0$ and $\lim_{k\to\infty} k^2 \|Gx^k\|^2 = 0$.
> Moreover, $\{x^k\}$ converges almost surely to $x^\star \in \operatorname{zer}(G)$."

- **`Theorem 3`（p. 19，`Algorithm 1 (FedOG)`，`Assumption 3`）**：
> "$\frac{1}{K+1}\sum_{k=0}^K \mathbb{E}\left[\sum_{i=1}^n \|x_i^k - \hat{u}^k\|^2\right] \le \frac{3\|x^0 - x^\star\|^2}{\psi_{\min}(1-L\lambda)^2(K+1)}$." (eq. `(44)`, p. 19)

- **`Theorem 4`（p. 20–21，`Algorithm 2 (AcFedDR)`，极大单调 $G_i, T$）**：
> "Moreover, for given $C_0$ and $C_2$ in Theorem 2, the following $O(1/k^2)$-rates holds:
> $\mathbb{E}\left[\sum_{i=1}^n \|\hat{u}^k - J_{\beta G_i}(2\hat{u}^k - u_i^k)\|^2\right] \le \frac{2n\beta^2(r+1)^2(C_0+C_2)}{(r-1)^2(k+r-1)(k+r+2)} \cdot \|u^0 - u^\star\|^2$,
> $\mathbb{E}\left[\sum_{i=1}^n \|u_i^{k+1} - u_i^k\|^2\right] \le \frac{n\omega^2 C_2}{2(k+r+2)^2} \cdot \|u^0 - u^\star\|^2$,
> $\mathbb{E}[\|\hat{u}^{k+1} - \hat{u}^k\|^2] \le \frac{\omega^2 C_2}{2(k+r+2)^2} \cdot \|u^0 - u^\star\|^2$, (47)
> and the following $o(1/k^2)$-convergence rates also hold:
> $\lim_{k\to\infty} (k+r-1)(k+r+2) \cdot \mathbb{E}\left[\sum_{i=1}^n \|\hat{u}^k - J_{\beta G_i}(2\hat{u}^k - u_i^k)\|^2\right] = 0$, ... (48)
> Moreover, the iterate sequence $\{\hat{u}^k\}$ also converges almost surely to $x^\star \in \operatorname{zer}(G+T)$."

- **结果属性汇总**：
  - **概率模式**：`RCOG`/`FedOG` 为 expectation（`Remark 1` 补 asymptotic a.s. 残差趋零）；`ARCOG` 同时有 **expectation + almost sure 速率**（`Theorem 2(ii)–(iii)` 与 `Lemma 7`）；`AcFedDR` 显式写出 expectation $O(1/k^2), o(1/k^2)$ 及 a.s. 迭代点收敛，且其证明直接调用 `Theorem 2` 于 $\beta$-co-coercive 算子 $V_\beta$（见下危险情形核查）。
  - **迭代类型**：`RCOG`/`FedOG` 为平均/best iterate；`ARCOG`/`AcFedDR` 为 **last iterate**。
  - **迭代点收敛**：`RCOG`/`FedOG` 否；`ARCOG` 与 `AcFedDR` **是**（almost sure 迭代点收敛）。
  - **下界**：**否**（p. 3 仅引用文献 [39, 67, 72]）。

#### 危险情形核查

- **命中情形 (a) 与情形 (b)（多处原文摘录）**：
  1. **`Theorem 2(iii)`（p. 13）+ `Lemma 7`（p. 32–33）+ `Section 2.3`（p. 6）+ `Remark 5`（p. 17）+ `Theorem 4` 证明（p. 21）**：
     - `Theorem 2(iii)`（p. 13）在 co-coercive `Assumption 2` 下给出随机块坐标算法 `ARCOG` 的 last-iterate a.s. $o(1/k)$ 速率：
       > "$\lim_{k\to\infty} k^2 \|Gx^k\|^2 = 0$."（almost sure sense，完整证明在附录 `Lemma 7`, eq. `(71)`, p. 32–33）
     - `Section 2.3`（p. 6）写明极大单调包含 `(FNI)` 可经 DRS 算子 $V_\beta$ 等价转化为 $\beta$-co-coercive 方程 `(NE)`：
       > "If both $G$ and $T$ are maximally monotone, then we can reformulate (FNI) equivalently to $V_\beta u^\star = 0$, where $V_\beta u := \beta^{-1}(J_{\beta T} u - J_{\beta T}(2J_{\beta G} u - u))$ for any $\beta \gt 0$. (2) The operator $V_\beta$ is called the Douglas-Rachford splitting (DRS) residual, which is $\beta$-co-coercive." (p. 6)
     - **`Remark 5`（p. 17）**直接声称将 `ARCOG` 应用于此类等价重构（含极大单调算子 DRS 重构）是直接的并省略分析：
       > "Remark 5 (Application to operator splitting methods). Subsection 2.3 shows several ways to reformulate (FNI) equivalently to (NE) by imposing appropriate assumptions on $G$ and $T$. However, specifying RCOG and ARCOG to these reformulations are straightforward, so that we omit their derivation and convergence analysis here, and only highlight the main idea. ... If both $G$ and $T$ in (FNI) are maximally monotone, then by applying ARCOG to solve $V_\beta u^\star = 0$ defined by the DRS operator $V_\beta$ in (2), we obtain a new randomized block-coordinate DRS method. Note that it is also possible to apply ARCOG to three-operator splitting methods in [26]." (p. 17)
     - **`Theorem 4` 证明（p. 21）**确实对极大单调 $(G_i, T)$ 的 DRS 算子 $V_\beta$ 直接调用 `Theorem 2`（尽管定理正文中只显式写出期望 $O(1/k^2), o(1/k^2)$ 和 a.s. 迭代点收敛，未在定理句中显式抄录 `Theorem 2(iii)` 的 a.s. $o(1/k^2)$ 速率）：
       > "Proof. Since Algorithm 2 is equivalent to ARCOG applying to $V_\beta u^\star = 0$ for $V_\beta$ defined by (45), utilizing Theorem 2, we obtain ... Similar to the proof of Statement (iii) in Theorem 2 we can show that $\{u^k\}$ converges to $u^\star \in \operatorname{zer}(V_\beta)$ almost surely." (p. 21)
     - （注：该处的随机性均为无噪声的随机块坐标抽样，且 DRS 算子使用精确 resolvent $J_{\beta G_i}, J_{\beta T}$。）
  2. **`Section 1`（p. 3）与 `Remark 4`（p. 16，不动点与方程互转）**：
     - p. 3（Section 1）：
       > "As mentioned earlier, since (NE) can be reformulated equivalently to a fixed-point problem, theory and solution methods from one field can be applied to another and vice versa. This relation expands the applicable scope of our methods. Note that the nonexpansiveness in the fixed-point theory is equivalent to the co-coerciveness of $G$ in (NE), see [7, Proposition 4.11]." (p. 3)
     - 同一页 p. 3 亦说明一般单调 Lipschitz 算子不可直接套用优化/不动点前向法：
       > "...unlike the gradient method in convex or nonconvex optimization, which guarantees to converge under only the Lipschitz continuity of the objective gradient, its counterpart, the forward or fixed-point scheme for (NE) may not converge when $G$ is monotone and Lipschitz continuous, see, e.g., [74]. This issue prevents us from adopting RBC methods for optimization to (NE)." (p. 3)
     - `Remark 4`（p. 16）：
       > "Remark 4 (Application to fixed-point problems). We can apply ARCOG to approximate a fixed-point $x^\star$ of a nonexpansive operator $F$, i.e. $x^\star = Fx^\star$. Indeed, $F$ is nonexpansive iff $G := I - F$ is $1/2$-co-coercive [7, Proposition 4.11], and $x^\star = Fx^\star$ iff $Gx^\star = 0$, where $I$ is the identity operator." (p. 16)

---

### [37] `2609.04188.txt` — Computation of Strong Solutions to Stochastic Variational Inequalities

- **Title**: Computation of Strong Solutions to Stochastic Variational Inequalities
- **Authors**: Yao Ji, Guanghui Lan, Jason Zhu
- **arXiv / DOI**: `arXiv:2609.04188v2 [math.OC]`（DOI：原文未见；p. 1 脚注提及 MOPTA Conference, August 18–19, 2026）
- **Version / Date**: v2, `17 Sep 2026`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C4`

#### 1. 算法的迭代式

- **外层双循环累积正则化框架 `Algorithm 1`**（eqs. `(2.4)–(2.5)`, p. 7）：给定总轮数 $S$、严格递增正则化参数 $\{r_s\}_{s=0}^S$（$r_0=0$）、每轮内层迭代数 $\{N_s\}_{s=1}^S$、初值 $\bar{x}_0 := x_0$，对 $s = 1, \dots, S$：

> $\bar{x}_s := (1 - \gamma_s)\bar{x}_{s-1} + \gamma_s x_{s-1} \quad \text{with } \gamma_s := 1 - r_{s-1}/r_s.$ (2.4)
>
> Compute an approximate solution $x_s$ of the regularized VI subproblem $\langle F_s(x_s^*), x - x_s^* \rangle \ge 0, \ \forall x \in X$ (2.5), where $F_s(x) := F(x) + r_s(x - \bar{x}_s)$, by running subroutine $\mathcal{A}$ for $N_s$ iterations with the initialization $x_{s-1}$.
>
> Output: $x_S := x_{S, N_S}$.

- **内层子程序 `Algorithm 2: Stochastic operator extrapolation (SOE)`**（eq. `(3.18)`, p. 19）：取 $x_0 = x_{-1} \in \mathbb{R}^n$、非负参数 $\eta_k, \lambda_k$（$\lambda_0=0$），对 $k = 0, 1, \dots, N-1$：

> Draw a mini-batch of size $m_k$ and define $\tilde{F}_k(x) := \frac{1}{m_k}\sum_{i=1}^{m_k} \tilde{F}(x; \zeta_i)$.
>
> if $k=0$ then Set $\tilde{F}_{-1}(\cdot) \equiv \tilde{F}_0(\cdot)$. end if
>
> $x_{k+1} = \arg\min_{x \in X} \left\{\eta_k \langle \tilde{F}_k(x_k) + \lambda_k(\tilde{F}_k(x_k) - \tilde{F}_{k-1}(x_{k-1})), x \rangle + \frac{1}{2}\|x - x_k\|^2 \right\}.$ (3.18)

#### 2. 对算子的假设

- **基本 VI 设定（Section 1, eqs. `(1.1)–(1.3)`, p. 1–2）**：
> "where $X \subseteq \mathbb{R}^n$ is a nonempty closed convex set and $F: X \to \mathbb{R}^n$ is an $L$-Lipschitz continuous map, i.e., there exists $L \gt 0$ such that
> $\|F(x) - F(z)\| \le L\|x - z\|, \quad \forall x, z \in X.$ (1.2)" (p. 1)
> "Throughout this paper, we assume that the solution set $X^*$ satisfying (1.1) is nonempty. Moreover, we assume that $F$ satisfies the (strong) monotonicity condition
> $\langle F(x) - F(z), x - z \rangle \ge \mu \|x - z\|^2, \quad \forall x, z \in X,$ (1.3)
> for some $\mu \ge 0$. When $\mu \gt 0$, $F$ is said to be strongly monotone; when $\mu = 0$, $F$ is monotone." (p. 2)

#### 3. 对噪声和查询方式的假设

- **条件无偏性（eq. `(1.9)`, p. 3）**：
> "$\mathbb{E}[\tilde{F}(x, \zeta_k) \mid \mathcal{F}_k] = F(x), \quad \text{a.s.}$ (1.9)"
- **期望分析的两种方差假设**：
  - **一致有界方差（eq. `(1.10)`, p. 3；Section 2.3, p. 10）**：
    > "$\mathbb{E}[\|\tilde{F}(x, \zeta_k) - F(x)\|^2 \mid \mathcal{F}_k] \le \sigma^2, \quad \forall x \in X.$ (1.10)"
  - **状态相关方差（eq. `(1.12)`, p. 3；Section 3）**：
    > "$\mathbb{E}[\|\tilde{F}(x, \zeta_k) - F(x)\|^2 \mid \mathcal{F}_k] \le \sigma_*^2 + \varsigma_* \langle F(x) - F(x^*), x - x^* \rangle.$ (1.12)"
- **高概率分析的两种 sub-Gaussian 轻尾假设**：
  - 状态相关轻尾（eq. `(4.1)`, p. 25）：
    > "$\mathbb{E}\left[\exp\left\{\frac{\|\tilde{F}(x, \zeta_k) - F(x)\|^2}{\sigma_*^2 + \varsigma_* \langle F(x) - F(x^*), x - x^* \rangle}\right\} \;\middle|\; \mathcal{F}_k\right] \le \exp\{1\}, \quad \text{a.s.}$ (4.1)"
  - 一致轻尾（eq. `(4.23)`, p. 29）：
    > "$\mathbb{E}\left[\exp\left\{\frac{\|\tilde{F}(x, \zeta_k) - F(x)\|^2}{\sigma^2}\right\} \;\middle|\; \mathcal{F}_k\right] \le \exp\{1\} \quad \text{a.s.}$ (4.23)"
- **Mini-batch 构造与查询方式（eq. `(2.25)`, p. 10；eq. `(3.19)`, p. 19）**：每轮 $s$ 的内层迭代 $k$ 抽取独立同分布的 $m_s$ 个样本构造 $\tilde{F}_{s,k}(x_{s,k}) := \frac{1}{m_s}\sum_{i=1}^{m_s} \tilde{F}(x_{s,k}, \zeta_{s,k}^i)$。
- **Same-sample**：**否**（单点随机 oracle，不在不同迭代点上复用同一样本；仅在 `Algorithm 2` 初始步 $k=0$ 且 $x_{-1}=x_0$ 时令 $\tilde{F}_{-1}(\cdot) \equiv \tilde{F}_0(\cdot)$, p. 19–20；且 p. 3 明确将本文单点 oracle 与文献 [8] 的 multi-point same-sample oracle 区分）。
- **Batch size 增长**：**是**，随外层 epoch 编号 $s$ **几何级数增长**（每轮内层固定为 $m_s$），具体精确表达式：
  - 一致噪声期望（`Theorem 2`, eq. `(2.31)`, p. 11）：
    > "$N_s = \left\lceil \frac{4\sqrt{2 c_{\mathcal{A}}}(L+r_s)}{r_s} \right\rceil, \quad m_s = \left\lceil \frac{16^{s-1} N_s \sigma^2}{(L+r_s)^2 D_0^2} + 1 \right\rceil.$ (2.31)"
    其中 $r_s = \frac{4^{s-1}\varepsilon}{(16 c_{\mathcal{A}}+4) D_0 s \log S}$（eq. `(2.29)`, p. 11），故在 $r_s \ll L$ 阶段 $N_s \asymp L/r_s \propto 4^{-s} s$，$m_s \propto 4^s s$ 呈指数（几何）增长。
  - 状态相关噪声期望（`Theorem 3`, eq. `(3.12)`, p. 17）：
    > "$m_s = \left\lceil \max\left\{\frac{16^{s-1} N_s}{(L+r_s)^2 D_0^2}\left(\frac{8\varsigma_*}{3} D_0^2 \sum_{i=1}^s \frac{r_i + r_{i-1}}{4^{i-1}} + \sigma_*^2\right) + 1,\; \frac{\tilde{c}_{\mathcal{A}} \varsigma_*}{L+r_s}\right\} \right\rceil.$ (3.12)"
  - 状态相关与一致轻尾高概率（`Theorem 5`, eq. `(4.12)`, p. 27；`Theorem 6`, eq. `(4.25)`, p. 30）：同阶几何增长并乘对数置信因子 $(1 + \Lambda_{p,\varepsilon})$。

#### 4. 主定理的结论句

- **`Theorem 2`（p. 11，一致噪声，期望算子残差 $\operatorname{res}_F(x) := \min_{y \in -N_X(x)} \|y - F(x)\|$）**：
> "Then, at epoch $S$, Algorithm 1 computes an approximate solution $x_S$ such that $\sqrt{\mathbb{E}[\operatorname{res}_F(x_S)^2]} \le \varepsilon$ after
> $\tilde{O}\left(\frac{L D_0}{\varepsilon} + \frac{\sigma^2}{\varepsilon^2}\left(\log \frac{L D_0}{\varepsilon}\right)^3\right)$ (2.32)
> calls to the SO, where $\tilde{O}$ hides factors polynomial in $\log\log(\frac{LD_0}{\varepsilon})$."

- **`Theorem 3`（p. 17，状态相关噪声，期望算子残差）**：
> "Then, at epoch $S$, Algorithm 1 computes an approximate solution $x_S$ satisfying $\sqrt{\mathbb{E}[\operatorname{res}_F(x_S)^2]} \le \varepsilon$ after
> $\tilde{O}\left(\frac{L D_0}{\varepsilon} + \frac{\varsigma_* D_0}{\varepsilon}\left(\log \frac{L D_0}{\varepsilon}\right)^3 + \frac{\sigma_*^2}{\varepsilon^2}\left(\log \frac{L D_0}{\varepsilon}\right)^3\right)$ (3.13)
> calls to the SO."

- **`Theorem 5`（p. 27，状态相关轻尾噪声，高概率算子残差）**：
> "Then, at epoch $S$, Algorithm 1 computes an approximate solution $x_S$ such that $\mathbb{P}(\operatorname{res}_F(x_S) \le \varepsilon) \ge 1 - p$ after
> $\tilde{O}\left(\frac{L D_0}{\varepsilon}\left(\log \frac{L D_0}{p\varepsilon}\right)^{1/2} + \frac{\varsigma_* D_0}{\varepsilon}\left(\log \frac{L D_0}{p\varepsilon}\right)^5 + \frac{\sigma_*^2}{\varepsilon^2}\left(\log \frac{L D_0}{p\varepsilon}\right)^5\right)$ (4.13)
> calls to SO."

- **`Theorem 6`（p. 30，一致轻尾噪声，高概率算子残差）**：
> "Then, at epoch $S$, Algorithm 1 computes an approximate solution $x_S$ such that $\mathbb{P}(\operatorname{res}_F(x_S) \le \varepsilon) \ge 1 - p$ after
> $\tilde{O}\left(\frac{L D_0}{\varepsilon} + \frac{\sigma^2}{\varepsilon^2}\left(\log \frac{L D_0}{\varepsilon}\right)^3 \log \frac{L D_0}{\varepsilon p}\right)$ (4.26)
> calls to the SO."

- （另含强单调情形 `Corollaries 1–4, 7–8` 与内层 `SOE` 的 `Theorem 4`, `Corollaries 5–6, 9–10`。）
- **结果属性汇总**：
  - **概率模式**：**expectation + high-probability**（无 almost-sure 速率）
  - **迭代类型**：多轮外层最终输出 $x_S = x_{S, N_S}$（固定目标精度 $\varepsilon$ 下的终点迭代，非单循环任意时刻 $k$ 渐近速率）
  - **迭代点收敛**：**否**（无迭代点收敛定理）
  - **下界**：**否**（p. 3、p. 12 仅引用 Foster et al. [18] 对随机凸优化梯度范数的 $\Omega(\varepsilon^{-2}\log(1/\varepsilon))$ 下界，未证明新下界）

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendix A–B`，无编号 Remark）检索未发现。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（含附录）检索未发现；相反，正文 p. 3 与 p. 7 均明确指出凸优化中依赖目标函数值 optimality gap 的框架在 VI 中不直接适用：
  - p. 3: `"For a general SVI, however, there is no corresponding notion of a function-value optimality gap, and hence this assumption is not directly applicable."`
  - p. 7: `"However, these methods focus on gradient norm minimization and rely on function value guarantees provided by the subroutine A. This structure is unavailable for the VIs (1.1), where the operator F need not be the gradient of a scalar objective function. Consequently, it is not immediate how to instantiate the AR framework in this setting..."`

---

### [38] `2410.12334.txt` — Generalized Smooth Stochastic Variational Inequalities: Almost Sure Convergence and Convergence Rates

- **Title**: Generalized Smooth Stochastic Variational Inequalities: Almost Sure Convergence and Convergence Rates
- **Authors**: Daniil Vankov, Angelia Nedić, Lalitha Sankar
- **arXiv / DOI**: `arXiv:2410.12334v2 [math.OC]`（TMLR 2025，DOI：原文未见）
- **Version / Date**: v2, `1 Oct 2025`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C2`, `C3`, `C4`

#### 1. 算法的迭代式

- **Stochastic Clipped Projection Method**（eq. `(7)` 与 eq. `(9)`, p. 5）：

> $u_{k+1} = P_U(u_k - \gamma_k \Phi(u_k, \xi_k)), \qquad \gamma_k = \beta_k \min\left\{1, \frac{1}{\|\Phi(u_k, \xi_k^2)\|}\right\}$

  其中 $\beta_k \gt 0$ 为衰减步长参数（`Theorem 3.2`: $\sum \beta_k = \infty, \sum \beta_k^2 \lt \infty$；`Theorem 3.4`: $p=2$ 时 $\beta_k = \frac{2}{a(2+k)}$，$p \ge 2$ 时 $\beta_k = \frac{b}{(k+1)^q}$，$1/2 \lt q \lt 1$）。
- **Stochastic Clipped Korpelevich (Extragradient) Method**（eq. `(8)` p. 5；eqs. `(16), (18)`, p. 8）：

> $u_k = P_U\left(h_k - \beta_k \min\left\{1, \frac{1}{\|\Phi(h_k, \xi_k^1)\|}\right\}\Phi(h_k, \xi_k^1)\right),$
>
> $h_{k+1} = P_U\left(h_k - \beta_k \min\left\{1, \frac{1}{\|\Phi(h_k, \xi_k^1)\|}\right\}\Phi(u_k, \xi_k^2)\right).$ (18)

#### 2. 对算子的假设

- **`Assumption 2.1`（p. 4，$\alpha$-symmetric 广义光滑性）**：
> "Assumption 2.1. Given a convex set $U \subseteq \mathbb{R}^m$, the operator $F(\cdot): U \to \mathbb{R}^m$ is $\alpha$-symmetric over $U$, i.e., for some $\alpha \in (0, 1]$ and $L_0, L_1 \ge 0$, we have for all $u, v \in U$,
> $\|F(u) - F(v)\| \le \left(L_0 + L_1 \max_{\theta \in (0, 1)} \|F(w_\theta)\|^\alpha\right) \|u - v\|$, (3)
> where $w_\theta = \theta u + (1 - \theta)v$."
  （注：收敛速率定理 `Theorems 3.4, 4.4` 进一步限制 $\alpha \in (0, 1/2]$。）

- **`Assumption 2.3`（p. 4）**：
> "Assumption 2.3. The set $U \subseteq \mathbb{R}^m$ is a nonempty closed convex set, and the solution set $U^*$ is nonempty and closed."

- **`Assumption 2.4`（p. 5，$p$-quasi sharpness，非仅单调）**：
> "Assumption 2.4. The operator $F: U \to \mathbb{R}^m$ has a $p$-quasi sharpness property over $U$ relative to the solution set $U^*$, i.e., for some $p \gt 0$, $\mu \gt 0$, and for all $u \in U$ and $u^* \in U^*$,
> $\langle F(u), u - u^* \rangle \ge \mu \operatorname{dist}^p(u, U^*)$." (6)

#### 3. 对噪声和查询方式的假设

- **`Assumption 2.5`（p. 5，无偏、一致有界方差）**：
> "Assumption 2.5. The random sample $\xi$ is such that for all $u \in U$,
> $\mathbb{E}[\Phi(u, \xi) - F(u)] = 0, \qquad \mathbb{E}[\|\Phi(u, \xi) - F(u)\|^2] \le \sigma^2$."
- **采样方式与 Same-sample**：**理论算法不使用 same-sample**。
  - Clipped Projection（p. 5）：每步在 $u_k$ 处抽取**两个条件独立样本** $\xi_k$（更新方向）与 $\xi_k^2$（裁剪步长 $\gamma_k$）：`"at every iteration of the projection method, having u_k, two independent samples of the stochastic operator are drawn: (1) \Phi(u_k, \xi_k) for the direction of update and (2) \Phi(u_k, \xi_k^2) for clipping stepsize \gamma_k."`（p. 5）。p. 6 指出单样本裁剪存在不可避免的偏差；same-sample clipping 仅在 Section 5 数值实验（p. 10–12）中作为对比基线测试。
  - Clipped Korpelevich（p. 8–9）：每步依次抽取两个独立样本 $\xi_k^1$（用于 $h_k$ 处的更新与裁剪步长 $\gamma_k$）与 $\xi_k^2$（用于 $u_k$ 处更新，不在两点复用同一样本）。
- **Batch size 增长**：**否**（每步固定 2 次单样本 oracle 调用，batch size 恒为 1）。

#### 4. 主定理的结论句

- **`Theorem 3.2`（p. 6，Stochastic Clipped Projection，a.s. 迭代点收敛）**：
> "Theorem 3.2. Let Assumptions 2.1, 2.3, 2.4, and 2.5 hold, and $\{u_k\}$ be the iterate sequence generated by stochastic projection method (7) with stepsizes $\gamma_k$ defined in (9). Let parameter $\beta_k$ be such that $\sum_{k=0}^\infty \beta_k = \infty$ and $\sum_{k=0}^\infty \beta_k^2 \lt \infty$. Then, the iterates $u_k$ converge almost surely to a point $\bar{u}$ such that $\bar{u} \in U^*$ almost surely."

- **`Theorem 3.4`（p. 7，Stochastic Clipped Projection，期望距离收敛速率，$\alpha \in (0, 1/2]$）**：
> "Let $D_k = \mathbb{E}[\operatorname{dist}^2(u_k, U^*)]$ and $C_F$ be an upperbound on $\mathbb{E}[\|F(u_k)\|]$. Then, we have:
> Case $p = 2$. Let $\beta_k = \frac{2}{a(2+k)}$ with $a = \mu \min\{1, \frac{1}{2(C_F + \sigma)}\}$. Then, the following inequality holds
> $D_{k+1} \le \frac{8 D_0}{k^2} + \frac{6(2\sigma^2 + 1)}{a^2 k}$ for all $k \ge 1$. (14)
> Case $p \ge 2$. Let $\beta_k = \frac{b}{(k+1)^q}$, where $1/2 \lt q \lt 1$ and $b \gt 0$. Then, the following inequality holds
> $\bar{D}_k \le \frac{(1-q)^{2/p}\left(D_0 + 3b^2(2\sigma^2+1)/(2q-1)\right)^{2/p}}{(ab)^{2/p}\left((k+1)^{1-q} - 2^{1-q}\right)^{2/p}}$ for all $k \ge 1$, (15)
> where $\bar{D}_k = \mathbb{E}[\operatorname{dist}^2(\bar{u}_k, U^*)]$, $\bar{u}_k = (\sum_{t=0}^k \beta_t)^{-1}\sum_{t=0}^k \beta_t u_t$, and $a = \mu\min\{1, \frac{1}{2(C_F+\sigma)}\}$."

- **`Theorem 4.2`（p. 9，Stochastic Clipped Korpelevich，a.s. 迭代点收敛）**：
> "Theorem 4.2. Let Assumptions 2.1, 2.3, 2.4, and 2.5 hold and $\{h_k\}, \{u_k\}$ be iterates generated by stochastic Korpelevich method (8) with stepsizes $\gamma_k$ defined in (16). Let parameter $\beta_k$ be such that $\sum_{k=0}^\infty \beta_k = \infty$, and $\sum_{k=0}^\infty \beta_k^2 \lt \infty$. Then, the iterates $h_k$ and $u_k$ converge almost surely to a point $\bar{u}$ such that $\bar{u} \in U^*$ almost surely."

- **`Theorem 4.4`（p. 9–10，Stochastic Clipped Korpelevich，期望距离收敛速率，$\alpha \in (0, 1/2]$）**：
> "Let $D_k = \mathbb{E}[\operatorname{dist}^2(h_k, U^*)]$ and $C_F$ be an upperbound on $\mathbb{E}[\|F(h_k)\|]$ then the following results holds:
> Case $p = 2$. ... $D_{k+1} \le \frac{8 d^2 D_0}{a^2 k^2} + \frac{12(\sigma^2 + K_1 \sigma^{2\alpha})}{a^2 k}$ for all $k \ge 1$. (23)
> Case $p \ge 2$. ... $\bar{D}_k \le \frac{2^{2(p-2)/p}(1-q)^{2/p}\left(D_0 + 6b^2(\sigma^2 + K_1 \sigma^{2\alpha})(2\sigma^2+1)/(2q-1)\right)^{2/p}}{(ab)^{2/p}\left((k+1)^{1-q} - 2^{1-q}\right)^{2/p}}$." (24)

- **结果属性汇总**：
  - **概率模式**：渐近收敛为 **almost sure**（无 a.s. 速率）；速率结果为 **expectation**（无 high-prob）。
  - **迭代类型**：$p=2$ 时为 **last iterate**；$p \ge 2$ 时为 **weighted-average（ergodic）iterate**（正文 p. 7、p. 10 注为 "average (or best) iterate"）。
  - **迭代点收敛**：**是**（almost sure，依赖 $p$-quasi sharpness `Assumption 2.4` 且 $\mu \gt 0$）。
  - **下界**：**否**（p. 7、p. 10 仅引用文献 [Beznosikov et al., 2022] 讨论 $1/\mu^2$ 依赖性）。

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendix A–C`，无编号 Remark）检索未发现。Conclusion（p. 12）明确将放宽至 Minty（$\mu = 0$）列为未解未来工作：
> "Another attractive direction of further research in generalized smooth SVIs is in the relaxation of $p$-quasi sharpness assumption to Minty ($\mu = 0$) or weak Minty conditions ($\mu \lt 0$)." (p. 12)
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（含附录）检索未发现。（p. 5 与 p. 12 仅提及本证明技巧可用于未来研究 stochastic clipped Popov 方法。）

---

### [39] `2507.23395.txt` — Popov Mirror-Prox Method for Variational Inequalities

- **Title**: Popov Mirror-Prox Method for Variational Inequalities
- **Authors**: Abhishek Chakraborty, Angelia Nedić
- **arXiv / DOI**: `arXiv:2507.23395v2 [math.OC]`（DOI：原文未见；p. 1 脚注提及部分初步确定性结果曾发表于 IEEE CDC 2024）
- **Version / Date**: v2, `18 Oct 2025`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`

#### 1. 算法的迭代式

- **Stochastic Popov Mirror-Prox**（eqs. `(7)–(8)`, p. 6；注：`.txt` 中 `Yhcmex` 宽帽记号 `“` 对应 $\widehat{F}$）：给定 $\alpha$-强凸镜像映射 $\psi: X \to \mathbb{R}$、初值 $y_0 = x_0 \in X$：

> $y_{t+1} = \arg\min_{z \in X} \left[\langle \gamma_t \widehat{F}(y_t, \xi_t) - \nabla\psi(x_t), z \rangle + \psi(z)\right],$ (7)
>
> $x_{t+1} = \arg\min_{z \in X} \left[\langle \gamma_t \widehat{F}(y_{t+1}, \xi_{t+1}) - \nabla\psi(x_t), z \rangle + \psi(z)\right],$ (8)

  输出为加权平均迭代 $y^{(t+1)} = \frac{\sum_{\tau=\tilde{t}}^t \omega_\tau y_{\tau+1}}{\sum_{\tau=\tilde{t}}^t \omega_\tau}$（eq. `(9)`, p. 6），步长取固定 $\gamma_t = \frac{c}{\sqrt{T+1}}$ 或递减 $\gamma_t = \frac{c}{(t+1)^a}$（$0 \lt a \lt 1$）。
- **Deterministic Popov Mirror-Prox**（eqs. `(30)–(31)`, p. 21）：将上式中的 $\widehat{F}(\cdot, \xi)$ 替换为精确算子 $F(\cdot)$。

#### 2. 对算子的假设

- **`Assumption 1`（p. 5）**：
> "Assumption 1 The constraint set $X \subseteq \mathbb{R}^n$ is non-empty, closed, and convex."
- **`Assumption 2`（p. 5，多项式/Hölder 变差增长条件）**：
> "Assumption 2 The mapping $F: X \to \mathbb{R}^n$ satisfies the following condition for some $\nu \in [0, \infty)$, $L_\nu \gt 0$, and $M_\nu \ge 0$,
> $\|F(x) - F(y)\|_* \le L_\nu \|x - y\|^\nu + M_\nu, \quad \forall x, y \in X$."
- **`Assumption 3`（p. 11，单调性，用于随机及确定性 dual gap 定理）**：
> "Assumption 3 The mapping $F: X \to \mathbb{R}^n$ is monotone over the set $X$, i.e., $\langle F(x) - F(y), x - y \rangle \ge 0, \ \forall x, y \in X$."
- **`Assumption 4`（p. 13，约束集有界，用于所有随机定理及确定性 dual gap 定理）**：
> "Assumption 4 The constraint set $X$ is bounded."（诱导 $\max_{x,z\in X} B_\psi(z, x) \le D$, eq. `(20)`, p. 13）
- **确定性残差定理 `Theorem 10`（p. 30–31）**：不需要 `Assumptions 3, 4`（不要求单调与有界），但仅限确定性情形，且要求 `Assumption 1`、`Assumption 2`（$M_\nu=0, \nu \in (0, 1]$）以及 Minty 解存在。

#### 3. 对噪声和查询方式的假设

- **`Assumption 5`（p. 13，条件无偏、一致有界条件方差）**：令 $\mathcal{F}_t = \{x_0\} \cup \{\xi_\tau\}_{\tau=0}^t$（eq. `(21)`, p. 13）：
> "Assumption 5 Given the sigma-algebra $\mathcal{F}_{t-1}$, for all $z \in X$ and $t \ge 0$, the sample mapping $\widehat{F}(z, \xi_t)$ is conditionally unbiased and its conditional variance is bounded by $\sigma^2$, i.e., for all $z \in X$ and $t \ge 0$,
> $\mathbb{E}[\widehat{F}(z, \xi_t) \mid \mathcal{F}_{t-1}] = F(z), \qquad \mathbb{E}[\|\widehat{F}(z, \xi_t) - F(z)\|_*^2 \mid \mathcal{F}_{t-1}] \le \sigma^2$."
- **Same-sample**：**否**（每步仅抽取 1 个样本 $\xi_t$ 并评估 1 次 $\widehat{F}(y_t, \xi_t)$，该**同一评估值**被依次用于计算 $x_t$ 与 $y_{t+1}$，不在两个不同点上用同一样本求值，p. 6：`"only one random sample \xi_t \in \Omega and one mapping evaluation \widehat{F}(y_t, \xi_t) is used to compute x_t and y_{t+1}"`）。
- **Batch size 增长**：**否**（理论分析全程单样本，无增长 batch size；仅 Section 6 的 CNN 实验中采用固定 mini-batch 128, p. 40）。

#### 4. 主定理的结论句

- **`Theorem 6`（p. 15，随机情形，已知总步数 $T$，期望 dual gap $G(x) = \sup_{z\in X}\langle F(z), x - z \rangle$）**：
> "Theorem 6 Let Assumptions 1–5 hold and the number $T \ge 0$ of iterations be given. Then, for the stochastic Popov mirror-prox algorithm, we have
> $\mathbb{E}\left[G\left(\frac{1}{T+1}\sum_{t=0}^T y_{t+1}\right)\right] \le \frac{2D + c^2 \widehat{D}}{c\sqrt{T+1}}$ when $\gamma_t = \gamma = \frac{c}{\sqrt{T+1}}$ for all $t=0,\dots,T$,
> $\mathbb{E}\left[G\left(\frac{\sum_{t=\lceil T/2 \rceil}^T \gamma_t y_{t+1}}{\sum_{t=\lceil T/2 \rceil}^T \gamma_t}\right)\right] \le \frac{4D + 2\widehat{D} c^2 \ln 4}{c\sqrt{T+1}}$ when $\gamma_t = \frac{c}{\sqrt{t+1}}$ for $t=0,\dots,T$,"
  （其中 $\widehat{D}$ 见 `Lemma 7` eq. `(22)`, p. 14）。

- **`Theorem 7`（p. 16，随机情形，未知 $T$，步长加权平均）**：对 $\gamma_t = \frac{c}{(t+1)^a}$ ($0\lt a\lt 1$)，期望 dual gap 界分别为 $O(T^{-a})$（$0\lt a\lt 1/2$）、$O(\ln(T+1)/\sqrt{T+1})$（$a=1/2$）、$O(T^{-(1-a)})$（$1/2\lt a\lt 1$）。
- **`Theorem 8`（p. 17）与 `Remark 1`（p. 20，随机情形，未知 $T$，逆步长加权平均 $\omega_\tau = \gamma_\tau^{-1}$）**：
> "Theorem 8 Let Assumptions 1–5 hold. Then, for the stochastic Popov mirror-prox algorithm with a diminishing step size $\gamma_t = \frac{c}{(t+1)^a}$, where $c \gt 0$ and $0 \lt a \lt 1$, we have for any $T \ge 1$,
> $\mathbb{E}\left[G\left(\frac{\sum_{t=0}^T \gamma_t^{-1} y_{t+1}}{\sum_{t=0}^T \gamma_t^{-1}}\right)\right] \le \frac{2 \times 4^a (1+a)D}{c T^{1-a}} + \frac{2\widehat{D} c(1+a)}{T^a}$." (p. 17)
> "Remark 1 Letting $a = \frac{1}{2}$ in Theorem 8, the step size reduces to $\gamma_t = \frac{c}{\sqrt{t+1}}$ with $c \gt 0$. With such a step size selection, the convergence rate is
> $\mathbb{E}\left[G\left(\frac{\sum_{t=0}^T y_{t+1}/\gamma_t}{\sum_{t=0}^T 1/\gamma_t}\right)\right] \le \frac{6D}{c T^{1/2}} + \frac{3\widehat{D} c}{T^{1/2}}$." (p. 20)

- **确定性结果**：`Corollary 1`（p. 21–22，dual gap $O(1/\sqrt{T})$）、`Theorem 9`（p. 28–29，Hölder 连续 $M_\nu=0, \nu \in (0,1)$ 时 dual gap $O(1/T^{(1+\nu)/2})$）、`Theorem 10`（p. 30–31，确定性 Minty 解情形 best-iterate 平方残差 $\min_{0\le t\le T} \|R_{\gamma_t}(x_t)\|^2 = O(1/T^\nu)$，对 $\nu=1$ 得 $O(1/T)$）。
- **结果属性汇总**：
  - **概率模式**：随机情形均为 **expectation**（无 a.s. 或 high-prob 结果）
  - **迭代类型**：随机情形均为 **ergodic（平均/加权平均）iterate**（仅确定性 `Theorem 10` 为 best iterate；无 last-iterate 速率）
  - **迭代点收敛**：**否**
  - **下界**：**否**

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendix A` 与 `Remarks 1–2`）检索未发现。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（含 `Appendix A` 与 `Remarks 1–2`）检索未发现。

---

### [40] `2511.16007.txt` — Single-loop variance reduction methods in Bregman setups for finite-sum structured variational inequalities

- **Title**: Single-loop variance reduction methods in Bregman setups for finite-sum structured variational inequalities
- **Authors**: Zhong-bao Wang, Zhong-cheng Zhang
- **arXiv / DOI**: `arXiv:2511.16007v1 [math.OC]`（DOI：原文未见）
- **Version / Date**: v1, `20 Nov 2025`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C3`, `C4`

#### 1. 算法的迭代式

- **单循环 Bregman 方差缩减算法 `Algorithm 1`**（p. 5）：针对有限和结构变分不等式 $\langle F(x^*), y - x^* \rangle + g(y) - g(x^*) \ge 0,\ \forall y \in K$（eq. `(1.1)`, p. 1，其中 $F = \frac{1}{M}\sum_{i=1}^M F_i$），选取常数参数 $0 \lt \gamma \le 1$、$0 \lt p \le 1$、步长 $\alpha \gt 0$、batch size $b \in \{1, \dots, M\}$，初始化 $x_0 = x_{-1} = w_0 = w_{-1} \in K$，对 $s = 0, 1, 2, \dots, S-1$：

> 4: Fix distribution $Q_{x_s, w_{s-1}}$ and sample set $\{1, \dots, M\}$ according to it;
>
> 5: Draw samples $\xi_1^s, \dots, \xi_b^s$ independently and uniformly from $\{1, \dots, M\}$;
>
> 6: $B^s = \{\xi_1^s, \dots, \xi_b^s\}$;
>
> 7: $\bar{x}_s = \nabla f^{-1}(\gamma \nabla f(x_s) + (1 - \gamma)\nabla f(x_{s-1}))$;
>
> 8: $\Delta_s = \frac{1}{b}\sum_{\xi \in B^s} \left(F(w_s) + F_\xi(x_s) - F_\xi(w_{s-1})\right)$;
>
> 9: $x_{s+1} = P_{\bar{x}_s}(\Delta_s, \alpha) = \arg\min_{x \in K} \{\alpha g(x) + \langle \alpha \Delta_s, x \rangle + D(x, \bar{x}_s)\}$;
>
> 10: $w_{s+1} = x_{s+1}$ with probability $p$, else $w_{s+1} = x_s$ with probability $1-p$.

  （其中 $D(\cdot, \cdot)$ 为由 $1$-强凸 Legendre 函数 $f$ 诱导的 Bregman 距离；每步第 8 行包含精确有限和全算子求值 $F(w_s)$，当 $w_s$ 更新时需精确计算全和。）

#### 2. 对算子的假设

- **单调情形 `Assumptions (A1)–(A4)`（p. 6）**：
> "Assumption (A1) The set $S_1 \ne \emptyset$, where $S_1$ is the solution set of FSVI (1.1);
> Assumption (A2) The operator $F$ is monotone, that is, $\langle F(x) - F(y), x - y \rangle \ge 0, \ \forall x, y \in K$;
> Assumption (A3) The operator $F$ has a stochastic oracle $F_\xi$ that is variable $\bar{L}$-Lipschitz in mean;
> Assumption (A4) The operator $F$ is $L$-Lipschitz continuous, that is, $\|F(x) - F(y)\|_* \le L\|x - y\|, \ \forall x, y \in K$."

  注：`Remark 3.1`（p. 9）称在 `Theorem 3.1` 与 `Theorem 3.2` 中可将 `(A2)` 替换为 $g$-pseudomonotone（`Definition 2.2`, p. 5）。
- **非单调情形附加假设 `Assumptions (A5)–(A6)`（p. 13）**：
> "Assumption (A5) There exists $x^* \in K$ and some $\rho \gt 0$ such that
> $-\rho\|w\|^2 \le \langle w, x - x^* \rangle, \ \forall x \in K, \ \forall w \in F(x) + \partial(g + I_K)(x)$."（weak Minty VI）
> "Assumption (A6) The gradient of the Bregman distance generating function $f$ is siad to be Lipschitz continuous if for any $x, y \in K$ we have $\|\nabla f(x) - \nabla f(y)\|_* \le L_f \|x - y\|$ for some $L_f \gt 0$."
- **线性收敛情形附加假设 `Assumption (A7)`（p. 19）**：
> "Assumption (A7): For some $\beta \gt 0$, the operator $F$ satisfies
> $\langle F(x), y - x \rangle + g(y) - g(x) \ge 0 \Rightarrow \langle F(y), y - x \rangle + g(y) - g(x) \ge \beta D(x, y), \ \forall x \in \operatorname{dom} f, y \in \operatorname{dom}(\partial f)$."

#### 3. 对噪声和查询方式的假设

- **有限和精确全算子 + 平均变分布 Lipschitz 随机 oracle（`Definition 2.1`, p. 5；`Assumption (A3)`, p. 6）**：
> "Definition 2.1 [1] The operator $F$ has a stochastic oracle $F_\xi$ that is variable $\bar{L}$-Lipschitz in mean: for any $x, y \in \operatorname{dom} g$ there exists a distribution $Q_{x,y}$ such that
> (i) $F_\xi$ is unbiased: $F(z) = \mathbb{E}_{\xi \sim Q_{x,y}}[F_\xi(z)], \ \forall z \in \operatorname{dom} g$;
> (ii) $\mathbb{E}_{\xi \sim Q_{x,y}}[\|F_\xi(x) - F_\xi(y)\|_*^2] \le \bar{L}^2 \|x - y\|^2$." (p. 5)
  由此 `Lemma 3.1`（p. 6）得方差缩减上界 $\mathbb{E}[\|\Delta_s - \mathbb{E}_s[\Delta_s]\|_*^2] \le \frac{\bar{L}^2}{b}\mathbb{E}[\|x_s - w_{s-1}\|^2]$。无在线一般期望噪声方差 $\sigma^2$ 假设，而是有限和模型（$M$ 个分量，且第 8 行依赖精确全和算子 $F(w_s)$）。
- **Same-sample**：**是**。在 `Algorithm 1` 第 8 行（p. 5），对 batch $B^s$ 中每个样本 $\xi \in B^s$，均使用**同一个样本 $\xi$** 在两个不同迭代点 $x_s$ 与 $w_{s-1}$ 上求值并作差 $F_\xi(x_s) - F_\xi(w_{s-1})$（依赖 `Assumption (A3)` 的 mean-square Lipschitz 性）。
- **Batch size 增长**：**否**。Batch size $b \in \{1, \dots, M\}$ 为固定常数，不随迭代 $s$ 增长（`Algorithm 1`, p. 5；`Corollary 3.1`, p. 12 复杂度计算中固定常数 $b$ 与概率 $p = 1/M$）。

#### 4. 主定理的结论句

- **`Theorem 3.1`（p. 8，单调情形，$0 \lt p \lt 1$，几乎必然迭代点收敛）与 `Theorem 3.2`（p. 9，$p = 1$）**：
> "Theorem 3.1 Assume that Assumptions (A1)-(A4) hold, $\nabla f$ is continuous and $F_\xi$ is continuous for all $\xi$. If $0 \lt p \lt 1$, $p \lt \gamma \lt 1 - \bar{L}^2(1-p)$, $\alpha \le \min\{\frac{\gamma-p}{1-p}, \frac{1-\gamma}{L^2(1-p)}\}$ and $\alpha \lt \frac{1-\gamma}{\bar{L}^2(1-p)}$, then, the sequence $\{x_s\}$ generated by Algorithm 1 converges to $\tilde{x} \in S_1$ almost surely." (p. 8)
> "Theorem 3.2 Assume that Assumptions (A1)-(A4) hold, $F_\xi$ is continuous for all $\xi$ and the gradient $\nabla f$ of $f$ is continuous. If $p=1$, $\alpha \lt \frac{\gamma}{1+\bar{L}^2}$ and $\alpha \le \frac{\sqrt{1+8\gamma L^2}-1}{4L^2}$, then the sequence $\{x_s\}$ from Algorithm 1 converges to $\tilde{x} \in S_1$ almost surely." (p. 9)

- **`Theorem 3.3`（p. 10）与 `Corollary 3.1`（p. 12，单调情形，期望 ergodic gap 速率）**：
> "Theorem 3.3 Let Assumptions (A1)-(A4) hold, the sequence $\{x_s\}$ be from Algorithm 1, $p \in (0, 1)$, $\gamma \in (p, 1)$ and $\alpha \le \min\{\frac{\gamma-p}{2(1-p)}, \frac{(1-\gamma)b}{(1-p)(2\bar{L}^2 + bL^2)}\}$. Thus
> $\mathbb{E}[\operatorname{Gap}(z^S)] \le \frac{(2+\alpha-\gamma)}{\alpha S}\max_{u\in C} D(u, x_0)$,
> where $z^S = \frac{1}{S}\sum_{s=0}^{S-1} x_{s+1}$." (p. 10)
> "Corollary 3.1 Under the conditions of Theorem 3.3, choose $\alpha = \min\{\frac{\gamma-p}{2(1-p)}, \frac{(1-\gamma)b}{(1-p)(2\bar{L}^2+bL^2)}\}$, $p = \frac{1}{M}$, $\gamma = p + \frac{1}{\sqrt{M}}$. Thus $\mathbb{E}[\operatorname{Gap}(z^S)] \le O(\frac{\sqrt{M}}{S})$ and the total average complexity of Algorithm 1 to reach $\epsilon$-gap is $O(\frac{\sqrt{M}}{\epsilon})$, where $z^S = \frac{1}{S}\sum_{s=0}^{S-1} x_{s+1}$." (p. 12)

- **`Theorems 3.4–3.5`（p. 13, 17）与 `Corollary 3.2`（p. 18，非单调 weak Minty 情形，期望 best-iterate 残差速率）**：
> "Corollary 3.2 Under the conditions of Theorem 3.4 or Theorem 3.5, there is $s \in \{1, \cdots, S\}$ such that
> $\mathbb{E}[\operatorname{dist}(0, F(x_s) + \partial(g+I_K)(x_s))] \le \epsilon$,
> within $S = O(1/\epsilon^2)$ iterations, that is, to achieve an $\epsilon$-approximated solution, the total complexity in $S$ iterations is $O(1/\epsilon^2)$." (p. 18)

- **`Theorems 3.6–3.7`（p. 19, 21，强伪单调 `(A7)`，期望 last-iterate 线性收敛）**：
> "$\mathbb{E}[\|x' - x_s\|] \le \sqrt{\frac{4}{(1+\gamma-\alpha)\theta^s} D(x', x_0)}$" (`Theorem 3.6`, p. 19；`Theorem 3.7`, p. 21 类似，底数为 $\varsigma \gt 1$)

- **结果属性汇总**：
  - **概率模式**：迭代点渐近收敛为 **almost sure**（无 a.s. 速率）；所有收敛速率（单调 gap、非单调残差、强伪单调线性速率）均为 **expectation**（无 high-prob）。
  - **迭代类型**：单调情形为 **ergodic（平均迭代 $z^S$）**；非单调情形为 **best iterate**；强伪单调 `(A7)` 为 **last iterate**。
  - **迭代点收敛**：**是**（单调及 $g$-pseudomonotone 下 a.s. 收敛）。
  - **下界**：**否**。

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（无附录，含 `Remarks 2.1, 3.1–3.4`）检索未发现。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（无附录，含 `Remarks 2.1, 3.1–3.4`）检索未发现。

---

### [41] `2605.25837.txt` — An Anderson-accelerated stochastic extragradient method for stochastic variational inequalities

- **Title**: An Anderson-accelerated stochastic extragradient method for stochastic variational inequalities
- **Authors**: Xin Qu, Wei Bian, Xiaojun Chen
- **arXiv / DOI**: `arXiv:2605.25837v2 [math.OC]`（DOI：原文未见）
- **Version / Date**: v2, `26 May 2026`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C3`, `C4`

#### 1. 算法的迭代式

- **`Algorithm 1: Anderson(1)-SEG`**（p. 8）：给定初值 $x_0 \in X$、$\nu \ge 0$、$\gamma \in (0, 1]$、$\rho \in (0, 1)$、$\mu \in (0, \frac{\sqrt{3}}{3})$、$\tau \gt \frac{1}{2}$、$\theta_0 = 1$、样本率序列 $\{S_k\}$ 与足够大的 $M \gt 0$，对 $k = 0, 1, 2, \dots$：

> Step 1: Generate $\{\xi_j^k\}_{j=1}^{S_k}$ and $\{\eta_j^k\}_{j=1}^{S_k}$ of the random variable $\xi$. Let $t_k = \gamma$. Compute $F_{\gamma, \xi^k} = P_X(x_k - \gamma H_{\xi^k}(x_k)) - x_k$. If $F_{\gamma, \xi^k} = 0$, set $x_{k+1} = x_k$, $\theta_{k+1} = \theta_k$ (4). Otherwise, go to Step 2.
>
> Step 2: Compute $y_{k+0.5} = P_X(x_k - t_k H_{\xi^k}(x_k))$. If $t_k \|H_{\xi^k}(x_k) - H_{\xi^k}(y_{k+0.5})\| \le \mu \|x_k - y_{k+0.5}\|$ (5), go to Step 3. Otherwise, set $t_k = \rho t_k$ and repeat Step 2.
>
> Step 3: Compute $F_{t_k, \xi^k} = y_{k+0.5} - x_k$. Compute $y_{k+1} = P_X(x_k - t_k H_{\eta^k}(y_{k+0.5}))$ and $\tilde{F}_{t_k, \eta^k} = y_{k+1} - x_k$. If $\|\tilde{F}_{t_k, \eta^k}\| \lt \min\{\|F_{t_k, \xi^k}\|, \nu \theta_k^{-\tau}\}$, set
> $\alpha_k = \frac{\langle \tilde{F}_{t_k, \eta^k}, \tilde{F}_{t_k, \eta^k} - F_{t_k, \xi^k} \rangle}{\|\tilde{F}_{t_k, \eta^k} - F_{t_k, \xi^k}\|^2}$ (6). Otherwise, set $\alpha_k = M + 1$.
>
> Step 4: If $|\alpha_k| \le M$, set $x_{k+1} = \alpha_k x_k + (1 - \alpha_k) y_{k+1}$, $\theta_{k+1} = \theta_k + 1$ (7). Otherwise, set $x_{k+1} = y_{k+1}$, $\theta_{k+1} = \theta_k$ (8).

  其中经验估计器 $H_{\xi^k}(x) = \frac{1}{S_k}\sum_{j=1}^{S_k} T(\xi_j^k, x)$，$H_{\eta^k}(x) = \frac{1}{S_k}\sum_{j=1}^{S_k} T(\eta_j^k, x)$（p. 7）。

#### 2. 对算子的假设

- **`Assumption 1`（p. 7，期望算子伪单调性）**：
> "Assumption 1 The mean operator $H: \mathbb{R}^n \to \mathbb{R}^n$ is pseudomonotone on $X$."
  （`Remark 2.1`, p. 6 注：`monotone ⇒ pseudomonotone`；`Remark 3.1`, p. 7 说明不要求单样本算子 $T(\xi, \cdot)$ 伪单调。）
- **`Assumption 2`（p. 7，随机 Lipschitz 与高阶矩条件）**：
> "Assumption 2 (i) There exists a measurable function $L: \Xi \to \mathbb{R}^n$ [原文如此，标量函数 $L(\xi)$] such that $L(\xi) \ge 1$ holds with probability 1, and for any $x, y \in \mathbb{R}^n$,
> $\|T(\xi, x) - T(\xi, y)\| \le L(\xi)\|x - y\|$,
> and moreover, for $p \ge 2$, $\mathbb{E}[L(\xi)^{2p}] \lt \infty$.
> (ii) There exist a vector $\check{x} \in \mathbb{R}^n$ and a number $q \ge 2$ such that $\mathbb{E}[\|T(\xi, \check{x})\|^{2q}] \lt \infty$."

#### 3. 对噪声和查询方式的假设

- **误差定义（eq. `(3)`, p. 7）**：$\varepsilon(\xi, x) := T(\xi, x) - H(x)$（无偏均值算子 $H(x) := \mathbb{E}[T(\xi, x)]$，方差由 `Assumption 2` 的 $2p, 2q$ 阶矩控制，不要求全局一致有界方差）。
- **`Assumption 3`（p. 8，独立双 batch 与可和增长样本量）**：
> "Assumption 3 In Algorithm 1, $\{\xi_j^k\}_{j=1}^{S_k}$ and $\{\eta_j^k\}_{j=1}^{S_k}$ are two mutually independent sets of i.i.d. samples drawn from $\xi$. Moreover, $\sum_{k=0}^\infty \frac{1}{\sqrt{S_k}} \lt \infty$."
- **Same-sample**：**部分使用**。Extragradient 的预测步 $y_{k+0.5}$ 与校正步 $y_{k+1}$ 使用**两组相互独立的样本 batch** $\xi^k$ 与 $\eta^k$；然而在 Step 2 的随机回溯线搜索准则 eq. `(5)`（p. 8）中，使用**同一组样本 batch $\xi^k$** 同时在 $x_k$ 与 $y_{k+0.5}$ 两点求值作差：$t_k \|H_{\xi^k}(x_k) - H_{\xi^k}(y_{k+0.5})\| \le \mu \|x_k - y_{k+0.5}\|$（并依赖 `Assumption 2(i)` 的逐样本随机 Lipschitz 性）。
- **Batch size 增长**：**是**，要求 $\sum_{k=0}^\infty S_k^{-1/2} \lt \infty$（`Assumption 3`, p. 8）。在复杂度定理 `Theorem 3.4`（p. 24）中具体取为：
> "Set $S_k := \mathcal{N}\lceil (k+\lambda)^2 (\ln(k+\lambda))^{2+2b} \rceil$ for $\mathcal{N} = O(n^2)$, $b \gt 0$ and $\lambda \gt 2$."
  即 batch size 增长阶为 $S_k \asymp k^2 (\ln k)^{2+2b}$。

#### 4. 主定理的结论句

- **`Theorem 3.2`（p. 21，几乎必然迭代点与残差收敛；残差 $r_t(x) := \|P_X(x - tH(x)) - x\|$, eq. `(2)`, p. 6）**：
> "Theorem 3.2 Suppose that Assumptions 1, 2 and 3 hold. Let $\{x_k\}$ be the sequence generated by the Anderson(1)-SEG algorithm. Then, a.s. the sequence $\{x_k\}$ converges to a solution of $\operatorname{SVI}(X, H)$ and $r_\gamma(x_k)$ converges to $0$."
  （证明 p. 22 给出 $\sum_{k=0}^\infty r_\gamma(x_k)^2 \lt \infty$ a.s.，无显式 a.s. 收敛速率。）

- **`Theorem 3.3`（p. 23，期望 best-iterate 平方残差收敛速率）**：
> "Theorem 3.3 Suppose that Assumptions 1, 2 and 3 hold. Let $\{x_k\}$ be the sequence generated by the Anderson(1)-SEG algorithm. Then we have
> $\min_{0 \le k \le N} \mathbb{E}[r_\gamma(x_k)^2] = O\left(\frac{1}{N}\right)$."

- **`Theorem 3.4`（p. 24，迭代复杂度与概率 1 算子调用总复杂度）**：
> "Theorem 3.4 Suppose that Assumptions 1, 2 and 3 hold. Let $\{x_k\}$ be the sequence generated by the Anderson(1)-SEG algorithm. Set $S_k := \mathcal{N}\lceil (k+\lambda)^2 (\ln(k+\lambda))^{2+2b} \rceil$ for $\mathcal{N} = O(n^2)$, $b \gt 0$ and $\lambda \gt 2$. Given $\varsigma \gt 0$, the Anderson(1)-SEG algorithm achieves the tolerance $\min_{0 \le k \le N} \mathbb{E}[r_\gamma(x_k)^2] \le \varsigma$ after $N = O(b^{-1}\varsigma^{-1})$ iterations and the oracle complexity $\sum_{k=0}^N (1 + m_k) S_k$ is bounded above by
> $\frac{1}{b}\log_{1/\rho}\left(\frac{\gamma \tilde{L}_k}{\min\{\rho\mu, \gamma\}}\right) \ln(b^{-1}\varsigma^{-1})^{2+2b} O(n^2 \varsigma^{-3})$
> with probability 1, where $m_k$ is the number of oracle calls used in the line search scheme (5) at the $k$-iteration and $\tilde{L}_k$ is defined as in Lemma 3.2."

- **结果属性汇总**：
  - **概率模式**：迭代点渐近收敛为 **almost sure**（无 a.s. 速率）；收敛速率为 **expectation**（无 high-prob 残差界；`Theorem 3.4` 仅对随机线搜索带来的总 oracle 调用次数给概率 1 上界）。
  - **迭代类型**：**best iterate**（$\min_{0 \le k \le N} \mathbb{E}[r_\gamma(x_k)^2]$，无 last-iterate 速率）。
  - **迭代点收敛**：**是**（almost sure 迭代点收敛）。
  - **下界**：**否**。

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（无附录，含 `Remarks 2.1, 3.1–3.5`）检索未发现（`Theorem 3.2` 证明 p. 22 仅得 $\sum_{k=0}^\infty r_\gamma(x_k)^2 \lt \infty$ a.s. 与 $r_\gamma(x_k) \to 0$ a.s.）。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（无附录，含 `Remarks 2.1, 3.1–3.5`）检索未发现。

---

### [42] `2611.29407.txt` — Universal Extra-Gradient Method for Stochastic Variational Inequalities

- **Title**: Universal Extra-Gradient Method for Stochastic Variational Inequalities
- **Authors**: Abhishek Chakraborty, Anton Rodomanov, Sebastian U. Stich, and Angelia Nedić
- **arXiv / DOI**: `arXiv:2611.29407v1 [math.OC]`（标头："Preprint. Under review at ICLR 2027"；DOI：原文未见）
- **Version / Date**: v1, `22 Nov 2026`（p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C4`

#### 1. 算法的迭代式

（注：`.txt` 中 `Yhcmex` 宽帽记号 `“` 对应 $\widehat{\cdot}$，宽波浪号 `‹` 对应 $\widetilde{\cdot}$，`b` 对应 $\hat{\cdot}$。）

- **自适应无搜索随机 Extra-Gradient Method (EGM)**（eq. `(8)`, p. 5；完整伪代码见附录 `Algorithm 1` 与 `Algorithm 2`, p. 20）：从随机初值 $v_0 \in X$、$H_0 = 0$、任意直径估计 $\widehat{D} \gt 0$ 出发，对 $k \ge 0$：

> $x_{k+1} = \arg\min_{x \in X} \left\{\langle \widehat{F}(v_k, \omega_k), x - v_k \rangle + \frac{H_k}{2}\|x - v_k\|^2\right\},$
>
> $v_{k+1} = \arg\min_{x \in X} \left\{\langle \widehat{F}(x_{k+1}, \omega_{k+1}), x - x_{k+1} \rangle + \frac{H_k}{2}\|x - v_k\|^2\right\},$ (8)

  其中逆步长 $H_{k+1}$ 按三种平衡方程（balance equations）之一更新（eqs. `(11)–(13)`, p. 6；显式解见 eqs. `(32)–(34)` 与 `Algorithms 1–2`, p. 20），记 $r_k^2 = \|v_k - x_{k+1}\|^2 + \|v_{k+1} - x_{k+1}\|^2$，$R_k^2 = \widehat{D}^2 + r_k^2$：
  - **Rule 1**（eq. `(11)`, p. 6；eq. `(32)`, p. 20）：$\frac{H_{k+1} - H_k}{2}\widehat{D}^2 = [\Delta_k(H_{k+1})]_+$，显式为 $H_{k+1} = H_k + \frac{2[\langle \widehat{F}(x_{k+1},\omega_{k+1}), x_{k+1}-v_{k+1}\rangle - \frac{H_k}{2}\|v_k-v_{k+1}\|^2]_+}{R_k^2}$。
  - **Rule 2**（eq. `(12)`, p. 6；eq. `(34)`, p. 20）：$\frac{H_{k+1} - H_k}{2}\widehat{D}^2 = \left[\xi_k' - \frac{H_{k+1}}{2}r_k^2\right]_+$，其中 $\xi_k' := \langle \widehat{F}(x_{k+1},\omega_{k+1}) - \widehat{F}(v_k, \omega_k), x_{k+1}-v_{k+1}\rangle$，显式为 $H_{k+1} = H_k + \frac{2[\xi_k' - \frac{H_k}{2}r_k^2]_+}{R_k^2}$。
  - **Rule 3（AdaGrad-norm 风格）**（eq. `(13)`, p. 6；`Algorithm 2`, p. 20）：$(H_{k+1}^2 - H_k^2)\widehat{D}^2 = \|\widehat{F}(x_{k+1},\omega_{k+1}) - \widehat{F}(v_k,\omega_k)\|_*^2$，即 $H_{k+1} = \sqrt{H_k^2 + \frac{\|\widehat{F}(x_{k+1},\omega_{k+1}) - \widehat{F}(v_k,\omega_k)\|_*^2}{\widehat{D}^2}}$。

- **距离自适应变体 Distance-Adaptive EGM (`DA EGM`, `Algorithm 3`)**（eq. `(14)` 及 p. 7；eq. `(49)`, p. 25；`Algorithm 3`, p. 27）：初值 $D_0 = \widehat{D} \gt 0, H_0 = 0$，有效步长 $D_k / H_k$：

> $x_{k+1} = \arg\min_{x \in X} \left\{D_k \langle \widehat{F}(v_k, \omega_k), x - v_k \rangle + \frac{H_k}{2}\|x - v_k\|^2\right\},$
>
> $v_{k+1} = \arg\min_{x \in X} \left\{D_k \langle \widehat{F}(x_{k+1}, \omega_{k+1}), x - x_{k+1} \rangle + \frac{H_k}{2}\|x - v_k\|^2\right\},$ (49)
>
> $D_{k+1} = \max\{D_k, \|v_{k+1} - v_0\|, r_k\},$ (14)

  并按 **Method 1 / Method 2** 平衡方程（eqs. `(15)–(16)`, p. 7；显式更新 p. 26–27）更新 $H_{k+1}$。

#### 2. 对算子的假设

- **单调性与闭凸约束（Section 2, eqs. `(1)–(2)`, p. 3）**：
> "where $X \subseteq \mathbb{R}^n$ is a nonempty closed convex set, and $F: X \to \mathbb{R}^n$ is a monotone mapping, i.e., $\langle F(x) - F(y), x - y \rangle \ge 0 \ \forall x, y \in X$." (2)
- **`Assumption 2.1`（p. 3，约束集有界）**：
> "Assumption 2.1. The constraint set $X$ in problem (1) is bounded, i.e., there exists a constant $D \gt 0$ such that $\max_{x, y \in X} \|x - y\| \le D$."
- **`Assumption 2.2`（p. 4，$(\delta, L)$-连续性，含 Hölder 连续及其线性组合）**：
> "we ... say that $F$ is $(\delta, L)$-continuous on $X$ if, for every $\delta \gt 0$, there exists $L(\delta) \gt 0$ such that
> $\|F(x) - F(y)\|_*^2 \le L^2(\delta)\|x - y\|^2 + 4L(\delta)\delta \quad \forall x, y \in X.$ (5)
> Assumption 2.2. The mapping $F$ is $(\delta, L)$-continuous over the set $X$ (cf. relation (5))."
  （特例 `Lemma 2.3`, p. 4：$\nu$-Hölder 连续 $\|F(x)-F(y)\|_* \le H_\nu \|x-y\|^\nu$, $\nu \in [0, 1]$, eq. `(6)`。）

#### 3. 对噪声和查询方式的假设

- **`Assumption 3.1`（p. 5，无偏、一致有界方差）**：
> "Assumption 3.1. The mapping $\widehat{F}(x, \omega)$ is unbiased and, for some $\sigma \gt 0$, has a bounded variance
> $\mathbb{E}[\widehat{F}(x, \omega)] = F(x)$ and $\mathbb{E}[\|\widehat{F}(x, \omega) - F(x)\|_*^2] \le \sigma^2 \quad \forall x \in X$."
- **采样方式与 Same-sample**：**不使用 same-sample**（步内两个求值点使用不同样本索引 $\omega_k$ 与 $\omega_{k+1}$）。具体地，在 eq. `(8)`（p. 5）中 $x_{k+1}$ 调用 $\widehat{F}(v_k, \omega_k)$，$v_{k+1}$ 调用 $\widehat{F}(x_{k+1}, \omega_{k+1})$；过滤定义为 $\mathcal{F}_k = \{v_0\} \cup \{\omega_t \mid 0 \le t \le k\}$（eq. `(22)`, p. 17），分析中对 $Z_{k+1} = \widehat{F}(x_{k+1}, \omega_{k+1}) - F(x_{k+1})$ 使用 $\mathbb{E}[Z_{k+1} \mid \mathcal{F}_k] = 0$，对 $Y_k = \widehat{F}(v_k, \omega_k) - F(v_k)$ 仅用二阶矩界 $\mathbb{E}[\|Y_k\|_*^2] \le \sigma^2$（eq. `(43)`, p. 23）；在 `Rule 2`/`Rule 3`（p. 6）中作差为 $\widehat{F}(x_{k+1}, \omega_{k+1}) - \widehat{F}(v_k, \omega_k)$（不同样本）。
- **Batch size 增长**：**否**（理论分析无 mini-batch 增长；每次 oracle 调用为单样本，Section 6 p. 8 数值实验亦明确为 "batch size 1"）。

#### 4. 主定理的结论句

残差函数定义为加权平均准确性证书（accuracy certificate）上的遍历残差：$\epsilon_k := \max_{x \in X} \frac{1}{\Lambda_k}\sum_{t=1}^k \lambda_t \langle F(x_t), x_t - x \rangle$（eq. `(7)`, p. 4；p. 5 证明对单调 VI 有 dual gap $\bar{G}(\hat{x}_k) \le \epsilon_k$）。

- **`Theorem 4.1`（p. 6，EGM Rules 1–3，均匀权重 $\lambda_t = 1$，期望遍历残差）**：
> "Theorem 4.1. Let Assumptions 2.1, 2.2, and 3.1 hold. Let $\widehat{D} \gt 0$ and $\delta \gt 0$ be arbitrary, and consider update Rules 1–3 (balance equations (11)–(13)). Then, the following relation holds for the expected residual function value
> $\mathbb{E}[\epsilon_T] \le \frac{\bar{L}(\delta)\bar{D}_1^2}{\sqrt{2} T} + \frac{2\sqrt{2 L(\delta)\delta}\,\bar{D}_1 \bar{D}_2}{\widehat{D}\sqrt{T}} + \frac{\sigma}{\sqrt{T}}\left[\frac{2\bar{D}_1 \bar{D}_2}{\widehat{D}} + D\right] \quad \forall T \ge 1,$
> where $\epsilon_T$ is the residual function (cf. relation (7)), $D$ is the diameter of the set $X$, $L(\delta)$ is the constant characterizing $(\delta, L)$-continuity of $F$ (cf. (5)), $\bar{D}_1^2 = c_1 D^2 + c_2 \widehat{D}^2$ and $\bar{D}_2^2 = 3D^2 + \widehat{D}^2$."

- **`Corollary 4.2`（p. 7，Hölder 连续特例，EGM Rules 1–3）**：
> "$\mathbb{E}[\epsilon_T] \le \frac{2^{\frac{1}{2}-\nu} H_\nu}{(1-\nu)^{\frac{1-\nu}{2}} \nu^{\frac{\nu}{2}}} \left[\frac{\bar{D}_2}{\widehat{D}}\right]^{1+\nu(a-1)} \left[\frac{\bar{D}_1^2}{T}\right]^{\frac{1+\nu}{2}} + \frac{\sigma}{\sqrt{T}}\left[\frac{2\bar{D}_1 \bar{D}_2}{\widehat{D}} + D\right] \quad \forall T \ge 1$"（即 $O(T^{-(1+\nu)/2} + \sigma/\sqrt{T})$，对 $\nu=1$ 得 $O(1/T + \sigma/\sqrt{T})$）。

- **`Theorem F.3`（p. 8 & 附录 p. 28，`Algorithm 3` DA EGM Methods 1–2）与 `Corollary F.4`（p. 8 & 附录 p. 31）**：令 $\tau(T) := \arg\min_{1\le t\le T} \frac{D_t}{\sum_{k=0}^{t-1} D_k}$，$\rho = \max\{1, D/\widehat{D}\}$：
> "Theorem F.3. Let Assumptions 2.1, 2.2 and 3.1 hold, and let $\rho = \max\{1, D/\widehat{D}\}$. Then, for any $T \ge 1$, the iterates generated by Algorithm 3 converge as
> $\mathbb{E}[\epsilon_{\tau(T)}] \le \rho^{1/T} \log(e\rho) \left[\frac{3\sqrt{2} L(\delta) D^2}{T} + \frac{12 D\sqrt{L(\delta)\delta} + (6\sqrt{2}+5)\sigma D}{\sqrt{T}}\right]$." (p. 28)
> "Corollary F.4. ... $\mathbb{E}[\epsilon_{\tau(T)}] \le \rho^{1/T}\log(e\rho)\left[\frac{3 \times 2^{1-\nu/2} H_\nu D^{1+\nu}}{(1-\nu)^{(1-\nu)/2} T^{(1+\nu)/2}} + (6\sqrt{2}+5)\frac{\sigma D}{\sqrt{T}}\right]$." (p. 31)

- **结果属性汇总**：
  - **概率模式**：**expectation**（无 a.s. 或 high-prob 结果）
  - **迭代类型**：**ergodic（加权平均）iterate**（`Theorem 4.1` 为均匀平均 $\epsilon_T$；`Theorem F.3` 为在停时 $\tau(T)$ 处的 $D_t$-加权平均 $\epsilon_{\tau(T)}$；无 last-iterate 速率）
  - **迭代点收敛**：**否**
  - **下界**：**否**

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendices A–G` 与唯一 `Remark 2.4`, p. 4）检索未发现。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（含 `Appendices A–G` 与 `Remark 2.4`）检索未发现。相反，Section 2.1（p. 3–4）指出优化中的函数值近似光滑性不能直接照搬到 VI：
> "However for VIs, only mapping evaluations are available, and there is no corresponding notion of objective-function values. Therefore, the approximate-smoothness condition from optimization must be adapted to define approximate continuity for VI mappings." (p. 3–4)
  （Footnote 1 on p. 4 仅指出在凸优化特例 $F = \nabla f$ 下，优化的 $(\delta, L)$-光滑性 (4) 蕴含 VI 的 $(\delta, L)$-连续性 (5)。）

---

### [43] `2611.27771.txt` — Stochastic Extragradient Methods Beyond Lipschitz Continuity

- **Title**: Stochastic Extragradient Methods Beyond Lipschitz Continuity
- **Authors**: Konstantinos Oikonomidis, Jan Quan, Mathijs Schuurmans, Panagiotis Patrinos
- **arXiv / DOI**: `arXiv:2611.27771v1 [math.OC]`（DOI：原文未见）
- **Version / Date**: v1, `20 Nov 2026`（首页落款日期：`November 23, 2026`, p. 1）
- **Related claims tag (factual topic overlap only)**: `C1`, `C2`, `C3`, `C4`

#### 1. 算法的迭代式

- **`Algorithm 1: Stochastic Past Extra Preconditioned Gradient (SPEPG)`**（p. 6；亦见附录 B.1 eqs. `(11)–(13)`, p. 24）：输入随机 oracle $G$、初值 $x^0 \in C$、$L_0 \gt 0, L_1 \ge 0$、确定性参数 $0 \lt \alpha_k \le 1$（$\alpha_0 = 1$）、$\gamma, \omega_k \gt 0$；初始化 $m^{-1} \leftarrow 0, z^0 \leftarrow x^0$，抽取独立同分布 $\xi^0, \zeta^0$ 并计算 $\widehat{T}(z^0; \xi^0, \zeta^0) = \frac{G(z^0, \xi^0)}{L_0 + L_1 \|G(z^0, \zeta^0)\|}$；对 $k = 0, 1, \dots$：

> 4: $m^k \leftarrow (1 - \alpha_k) m^{k-1} + \alpha_k \widehat{T}(z^k; \xi^k, \zeta^k)$ (11)
>
> 5: $z^{k+1} \leftarrow P_C(x^k - \gamma m^k)$ (12)
>
> 6: Draw $\xi^{k+1}, \zeta^{k+1}$ i.i.d. and compute $\widehat{T}(z^{k+1}; \xi^{k+1}, \zeta^{k+1}) = \frac{G(z^{k+1}, \xi^{k+1})}{L_0 + L_1 \|G(z^{k+1}, \zeta^{k+1})\|}$
>
> 7: $x^{k+1} \leftarrow P_C(x^k - \omega_k \widehat{T}(z^{k+1}; \xi^{k+1}, \zeta^{k+1}))$ (13)

  其中 `Assumption 4.4`（p. 8）要求确定性参数满足：

> $0 \lt \gamma \le \frac{1}{4(1+\delta)}, \qquad 0 \lt \theta \le \frac{\gamma}{3(1+\delta)^2}, \qquad \omega_k = \theta \alpha_{k+1}, \qquad 0 \lt \alpha_{k+1} \le 1, \quad k \in \mathbb{N},$

  其中 $\delta = \frac{L_1 \sigma}{L_0}$。固定步数速率取常数 $\alpha_{k+1} = K^{-1/2}$（`Corollary 4.6`, `Theorems 4.9, 4.11`），几乎必然收敛取衰减 $\sum \alpha_{k+1} = +\infty, \sum \alpha_{k+1}^2 \lt +\infty$（`Theorem 4.8`）。

#### 2. 对算子的假设

- **`Assumption 4.2`（p. 7）**：
> "Assumption 4.2. $F$ is continuous and satisfies Definition 3.1 and Definition 3.4."
- **`Definition 3.1`（p. 4，$K$-Lipschitz / preconditioned Lipschitz 连续性）**：
> "Definition 3.1. We say that $F$ is $K$-Lipschitz continuous with $K(y) = \frac{y}{L_0 + L_1 \|y\|}$, $L_0 \gt 0, L_1 \ge 0$ if the following inequality holds for all $x, \bar{x} \in \mathbb{R}^n$:
> $\|K(F(x)) - K(F(\bar{x}))\| \le \|x - \bar{x}\|.$ (2)"
  （记 $T(x) := K(F(x))$，等价于 $T$ 为 $1$-Lipschitz；`Proposition A.3`, p. 18 证明其严格包含 $(L_0, L_1)$-Lipschitz 算子类。）
- **`Definition 3.4`（p. 6，Minty 变分不等式）**：
> "Definition 3.4. We say that $F$ satisfies the Minty variational inequality if for all $x^\star \in S$, the following inequality holds:
> $\langle y, x - x^\star \rangle \ge 0 \quad \forall (x, y) \in \operatorname{gph}(F + N_C).$ (5)"
  （涵盖所有单调算子；`Remark 3.5`, p. 6 注：仅 `Theorem 4.8` 的 a.s. 全序列收敛需要“对所有 $x^\star \in S$”，其余结果仅需存在单个 $x^\star \in S$。）

#### 3. 对噪声和查询方式的假设

- **`Assumption 4.1`（p. 7，无偏、一致有界方差）**：
> "Assumption 4.1. For every $x \in \mathbb{R}^n$, we have $F(x) = \mathbb{E}[G(x, \xi)]$ and
> $\mathbb{E}[\|G(x, \xi) - F(x)\|^2] \le \sigma^2$."
- **采样方式与 Same-sample**：**不使用 same-sample**。每步在 $z^{k+1}$ 处独立于历史 $\mathcal{F}_k$ 抽取**两个 i.i.d. 独立样本** $\xi^{k+1}, \zeta^{k+1}$（分别用于分子 $G(z^{k+1}, \xi^{k+1})$ 与分母归一化因子 $L_0 + L_1 \|G(z^{k+1}, \zeta^{k+1})\|$，eq. `(6)` p. 7 及 `Algorithm 1` p. 6），从而保持方向条件无偏性 $\mathbb{E}[\widehat{T}(x; \xi, \zeta)] = c(x) T(x)$（`Lemma 4.3`, p. 8）；跨步不在不同点复用同一样本。
- **Batch size 增长**：**否**（理论分析每步固定 2 次单样本 oracle 调用；p. 2 与 p. 3 明确指出本文避免增长 batch size："whereas the analysis in Quan et al. (2026) requires increasing batch sizes ... something that we avoid in our current work"）。

#### 4. 主定理的结论句

- **`Theorem 4.5` 与 `Corollary 4.6`（p. 8，期望平均迭代预处理残差）**：
> "Theorem 4.5. Let Assumptions 4.1, 4.2 and 4.4 hold true. Let, moreover, $(z^k)_{k\in\mathbb{N}}$ be generated by Algorithm 1. Then, for every $K \ge 1$ and every $x^\star \in S$,
> $\frac{1}{S_K}\sum_{k=0}^{K-1} \alpha_{k+1}\mathbb{E}[\operatorname{dist}^2(0, (T+N_C)(z^{k+1}))] \le \frac{18}{7}\frac{(1+\delta)^2}{\theta\gamma S_K} V_0(x^\star) + \frac{159}{14}(1+\delta)^4 \frac{2\sigma^2}{L_0^2}\frac{Q_K}{S_K}$,"
> "Corollary 4.6. Let Assumptions 4.1, 4.2 and 4.4 hold true. Let, moreover, $(z^k)_{k=1}^K$ be the sequence of iterates generated by running Algorithm 1 for $K \ge 1$ iterations with $\alpha_{k+1} = K^{-1/2}$ for all $k \in \{0, 1, \dots, K-1\}$. Then,
> $\frac{1}{K}\sum_{k=0}^{K-1} \mathbb{E}[\operatorname{dist}^2(0, (T + N_C)(z^{k+1}))] = O(K^{-1/2})$."
  （`Remark 4.7`, p. 8 说明该期望界一般无法转移到原算子 $F$，因 $F(x)=x^3, \xi\sim t_3$ 时 $\mathbb{E}[|F(z^1)|]=+\infty$。）

- **`Theorem 4.8`（p. 9，几乎必然全序列迭代点收敛）**：
> "Theorem 4.8. Let Assumptions 4.1, 4.2 and 4.4 hold true. Let, moreover, $(x^k)_{k\in\mathbb{N}}$ be the sequence of iterates generated by Algorithm 1 with
> $\sum_{k=0}^\infty \alpha_{k+1} = +\infty, \qquad \sum_{k=0}^\infty \alpha_{k+1}^2 \lt +\infty.$
> Then, the sequence $(x^k)_{k\in\mathbb{N}}$ converges almost surely to some possibly random $x^\star \in S$."

- **`Theorem 4.9`（p. 9，一般约束情形，随机抽样迭代 $z^{J+1}$ 依概率收敛速率）**：
> "Theorem 4.9. Let Assumptions 4.1, 4.2 and 4.4 hold true. Let, moreover, $(z^k)_{k=1}^K$ be the sequence of iterates generated by running Algorithm 1 for $K \ge 1$ iterations with $\alpha_{k+1} = K^{-1/2}$ for all $k \in \{0, 1, \dots, K-1\}$. Let $J$ be uniformly distributed on $\{0, \dots, K-1\}$ and independent of the iterates. Then, for every $\eta \in (0, 1)$, there exists a constant $C_\eta \gt 0$, independent of $K$, such that, for every $K \ge 1$,
> $\mathbb{P}\left\{\operatorname{dist}^2\left(0, (F + N_C)(z^{J+1})\right) \gt C_\eta K^{-1/2}\right\} \le \eta$."

- **`Theorem 4.11`（p. 9，无约束 $C = \mathbb{R}^n$ 情形，依概率收敛速率）**：
> "Theorem 4.11. Let the hypotheses of Theorem 4.9 hold true. If, additionally, $C = \mathbb{R}^n$, then, there exists a constant $C_T$, independent of $K$, such that for all $\varepsilon \gt 0$,
> $\mathbb{P}\{\|F(z^{J+1})\| \gt \varepsilon\} \le \frac{C_T (L_0 + L_1 \varepsilon)^2}{\sqrt{K}\varepsilon^2}$."

- **结果属性汇总**：
  - **概率模式**：迭代点渐近收敛为 **almost sure**（无 a.s. 速率）；定量速率为 **expectation**（对预处理残差 $T$）及 **in probability**（通过 Markov 不等式，对原算子残差 $F$，非指数尾高概率）。
  - **迭代类型**：定量速率均为 **average / uniformly random iterate $z^{J+1}$**（无 last-iterate 速率）。
  - **迭代点收敛**：**是**（almost sure 全序列收敛，`Theorem 4.8`）。
  - **下界**：**否**（无算子复杂度下界；仅 `Remark 4.10`, p. 9 给出反例说明在有限方差加超多项式算子下 $C_\eta$ 对 $\eta$ 无法存在 $F$-无关的统一多项式依赖）。

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（含 `Appendices A–C` 与 `Remarks 3.5–3.7, 4.7, 4.10, 4.12`）检索未发现。`Appendix B.8`（p. 35–36，`Theorem 4.8` 证明）eq. `(37)` 仅得可和性 $\sum_{k=0}^\infty \alpha_{k+1}(\|T(z^{k+1}) + n^k\|^2 + \|x^k - z^{k+1}\|^2) \lt +\infty$ a.s. 以及 $\liminf_{k\to\infty}(\|T(z^{k+1}) + n^k\|^2 + \|x^k - z^{k+1}\|^2) = 0$ a.s.，未给出任何 a.s. 速率。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（含 `Appendices A–C` 与全部 Remarks）检索未发现。

---

### [44] `2512.03023.txt` — Asymptotic Analysis of an Abstract Stochastic Scheme for Solving Monotone Inclusions

- **Title**: Asymptotic Analysis of an Abstract Stochastic Scheme for Solving Monotone Inclusions
- **Authors**: Patrick L. Combettes and Javier I. Madariaga
- **arXiv / DOI**: `arXiv:2512.03023v3 [math.OC]`（DOI：原文未见）
- **Version / Date**: v3, `1 Oct 2026`（p. 1）
- **页码说明**：以下 `p. X` 均严格采用 `.txt` 按 `\x0c` 切分的 PDF 绝对页码（由于 PDF 第 1 页为无页码标题摘要页，PDF 第 $X$ 页对应文内印刷页码 $X-1$，例如 PDF p. 2 底部印有页码 1）。
- **Related claims tag (factual topic overlap only)**: `C3`, `C4`

#### 1. 算法的迭代式

- **抽象随机投影分裂模板 `Algorithm 1.3`**（eq. `(1.3)`, p. 2）：针对 `Problem 1.1`（$0 \in Wx + Cx$），取 $\rho \in [2, +\infty[$、$x_0 \in L^2(\Omega, \mathcal{F}, P; \mathcal{H})$，对 $n = 0, 1, \dots$：

> $\mathcal{X}_n = \sigma(x_0, \dots, x_n)$
>
> let $\{w_n, w_n^*, e_n, e_n^*\} \subset L^2(\Omega, \mathcal{F}, P; \mathcal{H})$ be such that $(w_n + e_n, w_n^* + e_n^*) \in \operatorname{gra} W$ $P$-a.s.
>
> let $\{q_n, c_n^*, f_n^*\} \subset L^2(\Omega, \mathcal{F}, P; \mathcal{H})$ be such that $c_n^* + f_n^* = C q_n$ $P$-a.s.
>
> $t_n^* = w_n^* + c_n^*$
>
> $\Delta_n = \langle x_n - w_n \mid t_n^* \rangle - (4\alpha)^{-1}\|w_n - q_n\|^2$
>
> $\theta_n = \frac{\mathbf{1}_{[t_n^* \ne 0]} \mathbf{1}_{[\Delta_n \gt 0]} \Delta_n}{\|t_n^*\|^2 + \mathbf{1}_{[t_n^* = 0]}}$
>
> $d_n = \theta_n t_n^*, \qquad \lambda_n \in L^\infty(\Omega, \mathcal{F}, P; ]0, \rho]), \qquad x_{n+1} = x_n - \lambda_n d_n.$ (1.3)

- **三个实例化分裂算法**：
  1. **Stochastic Proximal Point Algorithm**（`Theorem 4.1`, eq. `(4.1)`, p. 9–10）：
     > "$x_{n+1} = x_n + \lambda_n(J_{\gamma_n A} x_n - e_n - x_n)$" (4.1)，其中 $\gamma_n \in ]0, +\infty[$，$e_n \in L^2(\Omega,\mathcal{F},P;\mathcal{H})$，$\lambda_n \in L^\infty(\Omega,\mathcal{F},P; ]0, 2[)$。
  2. **Randomized Block-Iterative Kuhn–Tucker Projective Splitting `Algorithm 5.5`**（eq. `(5.9)`, p. 15–16）：随机激活坐标块 $I_n \subset I$ 与算子块 $K_n \subset K$，带随机 resolvent 近似误差 $e_{i,n}, f_{k,n}$ 与随机超松弛参数 $\lambda_n \in L^\infty(\Omega, \mathcal{F}, P; [\varepsilon, \rho])$。
  3. **Randomized Block-Iterative Saddle Projective Splitting `Algorithm 6.5`**（eq. `(6.8)`, p. 23），及其在变分不等式与多元极小化中的特化 `Algorithm 6.9`（eq. `(6.45)`, p. 28）与 `Algorithm 6.13`（eq. `(6.55)`, p. 30–31）。

#### 2. 对算子的假设

- **`Problem 1.1`（p. 2，抽象两算子包含）**：
> "Problem 1.1. Let $\mathcal{H}$ be a separable real Hilbert space, let $W: \mathcal{H} \to 2^{\mathcal{H}}$ be maximally monotone, let $\alpha \in ]0, +\infty[$, and let $C: \mathcal{H} \to \mathcal{H}$ be $\alpha$-cocoercive and such that $Z = \operatorname{zer}(W + C) \ne \emptyset$. The task is to find $x \in \mathcal{H}$ such that $0 \in Wx + Cx$." (1.1)
- **`Theorem 4.1`（p. 9，随机 PPA）**：$A: \mathcal{H} \to 2^{\mathcal{H}}$ maximally monotone 且 $\operatorname{zer} A \ne \emptyset$。
- **`Problem 5.1`（p. 13，Kuhn–Tucker 分裂）**：有限族欧氏空间 $(\mathcal{H}_i)_{i\in I}, (\mathcal{G}_k)_{k\in K}$，$A_i, B_k$ maximally monotone，$L_{ki}$ 线性。
- **`Problem 6.1`（p. 21，Saddle 分裂）**：有限族欧氏空间；$A_i, B_k^m, D_k^m$ maximally monotone；$C_i, B_k^c, D_k^c$ cocoercive；$Q_i, B_k^l, D_k^l, R$ monotone 且 Lipschitzian；$L_{ki}$ 线性。
- **`Problem 6.8`（p. 28，Minkowski 和集合上的 VI）**：欧氏空间中 $C: \mathcal{G} \to \mathcal{G}$ 为 $\alpha$-cocoercive，解集 $V$ 非空。

#### 3. 对噪声和查询方式的假设

- **抽象误差与随机松弛条件（`Theorem 3.1`, eq. `(3.1)`, p. 6–7）**：定义
> "$\varepsilon_n(\cdot, z) = \max\left\{0,\; \mathbb{E}\left[\theta_n\left(\langle w_n - z \mid e_n^* + f_n^* \rangle + \langle e_n \mid w_n^* + Cz \rangle + \langle e_n \mid e_n^* \rangle\right) \;\middle|\; \mathcal{X}_n\right]\right\}$" (3.1)
  假设 $\lambda_n$ 独立于 $\sigma(\{x_0, \dots, x_n, d_n\})$，$\mathbb{E}(\lambda_n(2-\lambda_n)) \ge 0$（及 $\inf_n \mathbb{E}(\lambda_n(2-\lambda_n)) \gt 0$），且误差满足**可和性**：
> "Suppose that, for every $z \in Z$, $\sum_{n\in\mathbb{N}} \mathbb{E}\varepsilon_n(\cdot, z)\mathbb{E}\lambda_n \lt +\infty$." (`Theorem 3.1(iv)`, p. 7)
- **Stochastic PPA（`Theorem 4.1`, p. 9）**：要求 resolvent 误差 $e_n$ 的 **$L^2$ 范数可和**（即均方根误差随 $n$ 衰减至可和）：
> "(i) $\sum_{n\in\mathbb{N}} \mathbb{E}(\lambda_n(2-\lambda_n)) = +\infty$, $\sum_{n\in\mathbb{N}} \sqrt{\mathbb{E}|\lambda_n|^2 \mathbb{E}\|e_n\|^2} \lt +\infty$, $(\mathbb{E}\|e_n\|^2)_{n\in\mathbb{N}}$ is bounded, and $(\forall n\in\mathbb{N})\ \gamma_n = 1$.
> (ii) $\inf_{n\in\mathbb{N}} \mathbb{E}(\lambda_n(2-\lambda_n)) \gt 0$, $\inf_{n\in\mathbb{N}} \gamma_n \gt 0$, and $\sum_{n\in\mathbb{N}} \sqrt{\mathbb{E}\|e_n\|^2} \lt +\infty$.
> (iii) $\sum_{n\in\mathbb{N}} \gamma_n^2 = +\infty$, $\sum_{n\in\mathbb{N}} \sqrt{\mathbb{E}\|e_n\|^2} \lt +\infty$, and $(\forall n\in\mathbb{N})\ \lambda_n = 1$ $P$-a.s." (p. 9)
- **Kuhn–Tucker 分裂（`Assumption 5.2`, eq. `(5.4)`, p. 13；`Theorem 5.6`, eq. `(5.10)`, p. 16）**：独立随机块激活 $(I_n, K_n)$ 满足 $N$-步一致正概率覆盖（eq. `(5.4)`），且 resolvent 近似误差满足 $L^2$ 范数可和：
> "$(\forall (i, k) \in I \times K)\quad \sum_{n\in\mathbb{N}} \sqrt{\mathbb{E}\|e_{i,n}\|^2} \lt +\infty \quad \text{and} \quad \sum_{n\in\mathbb{N}} \sqrt{\mathbb{E}\|f_{k,n}\|^2} \lt +\infty$." (eq. `(5.10)`, p. 16)
- **Saddle 分裂（`Assumption 6.4`, p. 22；`Theorem 6.6`, p. 23–24）**：**无算子求值误差**（eq. `(6.13)` p. 24 取 $(e_n, e_n^*, f_n^*) = (0, 0, 0)$，随机性仅来自随机块激活 $(I_n, K_n)$ 与随机松弛 $\lambda_n$；`Remark 6.7(iii)`, p. 27 说明若加入算子/resolvent 随机误差，需满足与 eq. `(5.10)` 相同的可和条件）。
- **Same-sample / Batch size 增长**：**未找到**（全文不涉及随机数据抽样、same-sample 或 mini-batch 构造，采用的是抽象图点/resolvent 近似误差的 $L^2$ 范数可和假设或无噪随机块激活）。

#### 4. 主定理的结论句

- **`Theorem 3.1`（p. 6–7，抽象方案 `Algorithm 1.3`）**：
> "(iv) Suppose that, for every $z \in Z$, $\sum_{n\in\mathbb{N}} \mathbb{E}\varepsilon_n(\cdot, z)\mathbb{E}\lambda_n \lt +\infty$. Then the following are satisfied:
> (a) $(\|x_n\|)_{n\in\mathbb{N}}$ is bounded $P$-a.s. and $(\mathbb{E}\|x_n\|^2)_{n\in\mathbb{N}}$ is bounded.
> (b) $\sum_{n\in\mathbb{N}} \mathbb{E}(\lambda_n(2-\lambda_n))\mathbb{E}\|d_n\|^2 \lt +\infty$.
> (c) Suppose that $\inf_{n\in\mathbb{N}} \mathbb{E}(\lambda_n(2-\lambda_n)) \gt 0$. Then $\sum_{n\in\mathbb{N}} \mathbb{E}\|x_{n+1} - x_n\|^2 \lt +\infty$.
> (d) Suppose that $\inf_{n\in\mathbb{N}} \lambda_n \gt 0$ $P$-a.s. and that $(t_n^*)_{n\in\mathbb{N}}$ is bounded $P$-a.s. Then $\varlimsup \Delta_n \le 0$ $P$-a.s.
> (e) Suppose that $x_n - w_n - e_n \rightharpoonup 0$ $P$-a.s., $w_n + e_n - q_n \to 0$ $P$-a.s., and $w_n^* + e_n^* + C q_n \to 0$ $P$-a.s. Then $(x_n)_{n\in\mathbb{N}}$ converges weakly $P$-a.s. and weakly in $L^2(\Omega, \mathcal{F}, P; \mathcal{H})$ to a $Z$-valued random variable.
> (f) Suppose that $\dim \mathcal{H} \lt +\infty$, $x_n - w_n - e_n \xrightarrow{P} 0$, $w_n + e_n - q_n \xrightarrow{P} 0$, and $w_n^* + e_n^* + C q_n \xrightarrow{P} 0$. Then $(x_n)_{n\in\mathbb{N}}$ converges $P$-a.s. and in $L^1(\Omega, \mathcal{F}, P; \mathcal{H})$ to a $Z$-valued random variable." (p. 7)

- **`Theorem 4.1`（p. 9，Stochastic PPA）**：
> "Then $(x_n)_{n\in\mathbb{N}}$ converges weakly $P$-a.s. and weakly in $L^2(\Omega, \mathcal{F}, P; \mathcal{H})$ to a $(\operatorname{zer} A)$-valued random variable."

- **`Theorem 5.6`（p. 16，Kuhn–Tucker 分裂）、`Theorem 6.6`（p. 23，Saddle 分裂）、`Corollaries 6.10 & 6.14`（p. 29, 31）**：
> "(iv) There exist a $P$-valued random variable $\mathbf{x}$ and a $D$-valued random variable $\mathbf{v}^*$ such that, for every $i \in I$ and every $k \in K$, $x_{i,n} \to x_i$ $P$-a.s. and $v_{k,n}^* \to v_k^*$ $P$-a.s." (`Theorem 5.6`, p. 16；`Theorem 6.6`, p. 23 另有 $a_{i,n} \to x_i$ $P$-a.s.；`Corollary 6.10`, p. 29 得 $s_n \to s$ $P$-a.s.；`Corollary 6.14`, p. 31 得 $x_{i,n} \to x_i$ $P$-a.s.)

- **结果属性汇总**：
  - **概率模式**：纯渐近收敛（**almost sure + 弱 $L^2$ / $L^1$**），**无任何收敛速率**（既无 expectation 速率，也无 a.s. 或 high-prob 速率）。
  - **迭代类型**：全序列迭代点（无速率度量）。
  - **迭代点收敛**：**是**（弱/强 $P$-a.s. 与弱 $L^2$/$L^1$ 迭代点收敛）。
  - **下界**：**否**。

#### 危险情形核查

- **(a) 附录/Remark 中隐藏的单调算子 a.s. 速率**：全文（无附录，含 `Remarks 3.2, 3.3, 4.2, 5.7, 6.7`）检索未发现（全文仅研究渐近收敛，不涉及任何收敛速率或复杂度分析）。
- **(b) 声称凸优化/不动点结果直接推广到单调方程/包含的 Remark/陈述**：全文（无附录，含 `Remarks 3.2, 3.3, 4.2, 5.7, 6.7`）检索未发现。（`Remark 4.2(iii)`, p. 12 仅讨论从单调包含 PPA 派生其他确定性分裂法并经 `Theorem 4.1` 引入随机性，不涉及从凸优化/不动点向单调包含的推广声称。）

---

### [45] `Ito_ICML2026.txt` — Last-Iterate Convergence of Regularized Gradient Methods for Stochastic Monotone Variational Inequalities

- **Title**: Last-Iterate Convergence of Regularized Gradient Methods for Stochastic Monotone Variational Inequalities
- **Authors**: Shinji Ito, Taira Tsuchiya, Kaito Ariu, Kenshi Abe
- **arXiv / DOI / Venue**: Proceedings of the 43rd International Conference on Machine Learning (ICML 2026), Seoul, South Korea. PMLR 306, 2026（PDF p. 1）；arXiv / DOI：未找到
- **Version / Date**: 2026（PDF p. 1，全文共 25 页）
- **Related claims tag（仅事实主题重叠）**: C1（单循环随机正则化梯度 RG 与正则化乐观梯度 ROG）、C2（monotone 与 strongly monotone VI 的 last-iterate 期望收敛速率）、C5（在 Section 8 与 Remark G.1 讨论下界问题为 open problem，未证明下界）

#### 1. 算法的迭代式

1. **Regularized Gradient (RG) method**（Section 1 Eq. (1), p. 2；Section 3.1 Eq. (5), p. 4）：

> "We present the regularized gradient (RG) method. Initialize $x_1 = 0$ and update the iterate according to"（Section 3.1, p. 4）

$$
x_{t+1} = \Pi_{X}((1 - \gamma_t) x_t - \eta_t \hat{g}_t), \qquad \text{(Eq. (1), p. 2; Eq. (5), p. 4)}
$$

其中 $\Pi_X$ 为向 $X$ 的 Euclidean projection， $\gamma_t \ge 0$ 为正则化参数， $\eta_t \gt 0$ 为步长（p. 2, p. 4）。

2. **Regularized Optimistic Gradient (ROG) method**（Section 1 Eq. (2), p. 2；Section 3.2 Eqs. (6)–(7), p. 4）：

> "We present the regularized optimistic gradient (ROG) method. Initialize $x_1 = y_1 = 0$ and update the iterates according to"（Section 3.2, p. 4）

$$
y_{t+1} = \Pi_{X}((1 - \gamma_t) y_t - \eta_t \hat{g}_t), \qquad \text{(Eq. (2), p. 2; Eq. (6), p. 4)}
$$

$$
x_{t+1} = \Pi_{X}((1 - \gamma_{t+1}) y_{t+1} - \eta_{t+1} \hat{g}_t). \qquad \text{(Eq. (2), p. 2; Eq. (7), p. 4)}
$$

3. **Strongly monotone 情形简化版 ROG**（ $\gamma_t = 0$ ，Section 6.3 Eqs. (25)–(26), p. 7）：

$$
y_{t+1} = \Pi_{X}(y_t - \eta_t \hat{g}_t), \qquad x_{t+1} = \Pi_{X}(y_{t+1} - \eta_{t+1} \hat{g}_t). \qquad \text{(Eqs. (25)–(26), p. 7)}
$$

#### 2. 对算子的假设

Section 2（pp. 3–4）给出如下设定（无独立编号 Assumption 环境，公式编号为 Eq. (3) 与 Eq. (4)）：

> "Let $X \subseteq \mathbb{R}^d$ be compact and convex, and define its diameter as $D = \max_{x,y \in X} \lVert x - y \rVert$ . We assume $0 \in X$ without loss of generality. Let $V : X \to \mathbb{R}^d$ be a monotone and $L$-Lipschitz continuous operator, i.e., $\langle V(x) - V(y), x - y \rangle \ge 0$ (3) and $\lVert V(x) - V(y) \rVert \le L \lVert x - y \rVert$ for any $x, y \in X$ . We refer to such a VI as $L$-smooth. Since $X$ is compact and $V$ is continuous, the quantity $U := \max_{x \in X} \lVert V(x) \rVert$ is well-defined and finite by the extreme value theorem; in particular, $\lVert V(x) \rVert \le U$ for any $x \in X$ ."（Section 2, Eq. (3), p. 3；Remark 2.1, p. 4 说明 $0 \in X$ 不失一般性）

强单调部分（Sections 5.3, 6.3）额外使用 Eq. (4)（p. 4）：

> "We say that $V : X \to \mathbb{R}^d$ is $\lambda$-strongly monotone ($\lambda$-SM) for some $\lambda \gt 0$ if the following inequality holds for all $x, y \in X$ :"（Section 2, p. 4）

$$
\langle V(x) - V(y), x - y \rangle \ge \lambda \lVert x - y \rVert^2. \qquad \text{(Eq. (4), p. 4)}
$$

#### 3. 对噪声和查询方式的假设

Section 2（p. 3）逐字表述：

> "At round $t$, the decision is $x_t \in X$ and the algorithm receives a noisy feedback $\hat{g}_t \in \mathbb{R}^d$ with $\mathbb{E}[\hat{g}_t \mid x_t] = g_t := V(x_t)$ , $\mathbb{E}[\lVert \hat{g}_t \rVert^2 \mid x_t] \le G^2$ , and $\mathbb{E}[\lVert \hat{g}_t - g_t \rVert^2 \mid x_t] \le \sigma^2$ ."（Section 2, p. 3）

- **是否使用 same-sample**：**否**。全文采用单次查询（single-call）模型，每轮仅在当前决策点 $x_t$ 观测一次随机反馈 $\hat{g}_t$ （Section 1, p. 2: `"single-call methods that use only one gradient evaluation per iteration"`）；ROG 复用上一步 $\hat{g}_t$ ，不存在同一随机种子在两个不同点查询。
- **Batch 是否增长及精确增长速率**：**否 / 不增长**。每轮固定单次随机反馈查询，全文无 mini-batch 增长机制。

#### 4. 主定理的结论句

最优性度量定义为 $\mathrm{Gap}(\hat{x}) = \max_{x \in X} \langle V(\hat{x}), \hat{x} - x \rangle \ge 0$ （Section 2, p. 3）。

1. **Theorem 5.1（RG anytime, monotone，p. 5）**：

> "Let $\{x_t\}$ be the sequence generated by (5) with $\gamma_t = t^{-4/5}$ and $\eta_t = \frac{D}{G} t^{-3/5}$ . Then, it holds for any $t \ge 1$ that"（Theorem 5.1, p. 5）

$$
\mathbb{E}[\mathrm{Gap}(x_t)^2] = O(c_1^2 t^{-2/5}), \qquad c_1 = D(U + G + L D). \qquad \text{(Eq. (14), p. 5)}
$$

2. **Theorem 5.4（RG fixed-horizon, monotone，p. 5）**：

> "For some $T \ge 2$, suppose that $\{x_t\}_{t=1}^{T}$ is generated by (5) with $\gamma_t = \gamma = \frac{\log T}{T}$ and $\eta_t = \eta = \frac{D \gamma^{3/4}}{\sqrt{M G}}$ , where we denote $M = U + D L$ . We then have"（Theorem 5.4, p. 5）

$$
\mathbb{E}[\mathrm{Gap}(x_T)^2] = O\left(D^2 M \left(G \sqrt{\frac{\log T}{T}} + M \frac{\log T}{T}\right)\right). \qquad \text{(Theorem 5.4, p. 5)}
$$

3. **Theorem 5.6（RG $\lambda$-SM，p. 6）**：

> "Assume that $V$ is $\lambda$-strongly monotone for some $\lambda \gt 0$. Suppose that $\{x_t\}$ is generated by (5) with $\gamma_t = 0$ and $\eta_t = \frac{1}{\lambda t}$ . We then have for all $t \ge 1$,"（Theorem 5.6, p. 6）

$$
\mathbb{E}[\lVert x_t - x^* \rVert^2] = O\left(\frac{D^2 \lambda^2 + G^2}{\lambda^2 t}\right), \qquad \mathbb{E}[\mathrm{Gap}(x_t)^2] = O\left(\frac{(U + L D)^2 (D^2 \lambda^2 + G^2)}{\lambda^2 t}\right). \qquad \text{(Theorem 5.6, p. 6)}
$$

4. **Theorem 6.1（ROG anytime, monotone，p. 6）**：

> "Suppose that $\{x_t\}$ is given by (6) and (7) with $\gamma_t = \min\{t^{-1/2}, (D L / (\sigma t^2))^{2/5}\}$ and $\eta_t = \frac{1}{6} \min\{L^{-1}, (D^4 / (L \sigma^4 t^3))^{1/5}\}$ . We then have"（Theorem 6.1, p. 6）

$$
\mathbb{E}[\mathrm{Gap}(x_t)^2] = O\left(D^2 (U + L D)^2 \max\left\{t^{-1}, \left(\frac{\sigma}{L D}\right)^{4/5} t^{-2/5}\right\}\right) \qquad \forall t. \qquad \text{(Eq. (17), p. 6)}
$$

5. **Theorem 6.3（ROG fixed-horizon, monotone，p. 7）**：

> "For some $T \ge 30$, suppose that $\{x_t\}_{t=1}^{T}$ is generated by (6)–(7) with $\gamma_t = \gamma = \frac{4 \log T}{T}$ and $\eta_t = \eta = \min\{\frac{1}{6 L}, \frac{D \gamma^{3/4}}{\sqrt{M \sigma}}\}$ , where $M = U + D L$ . We then have"（Theorem 6.3, p. 7）

$$
\mathbb{E}[\mathrm{Gap}(x_T)^2] = O\left(D^2 M \sigma \sqrt{\frac{\log T}{T}} + \frac{D^2 (M \log T)^2}{T^2}\right). \qquad \text{(Eq. (24), p. 7)}
$$

6. **Theorem 6.5（ROG $\lambda$-SM，p. 8）**：

> "Assume that $V$ is $\lambda$-strongly monotone for some $\lambda \gt 0$. Let $c \ge 2$ be an arbitrary constant and let $t_0 = \lceil 6 c L / \lambda \rceil$ . Suppose that $\{x_t\}$ is generated by (25)–(26) with $\eta_t = \frac{c}{\lambda(t + t_0)}$ . We then have for all $t \ge 1$,"（Theorem 6.5, p. 8）

$$
\mathbb{E}[\lVert x_t - x^* \rVert^2] = O\left(\frac{c \sigma^2}{\lambda^2 (t_0 + t)} + \frac{D^2}{(1 + t / t_0)^c}\right), \qquad \mathbb{E}[\mathrm{Gap}(x_t)^2] = O\left((U + L D)^2 \left(\frac{c \sigma^2}{\lambda^2 (t_0 + t)} + \frac{D^2}{(1 + t / t_0)^c}\right)\right). \qquad \text{(Theorem 6.5, p. 8)}
$$

- **概率模式**：全部为 **期望（expectation）**，无 almost-sure 速率，无 high-probability 界。
- **迭代点类型**：全部为 **last iterate**（anytime 情形对任意 $t \ge 1$ 成立，fixed-horizon 情形对最终迭代 $x_T$ 成立；Remark 6.7, p. 8 说明辅助序列 $\{y_t\}$ 同享该界）。
- **迭代点收敛（iterate convergence）**：一般 monotone 情形 **否**（仅控制 $\mathbb{E}[\mathrm{Gap}(x_t)^2]$ ）； $\lambda$-strongly monotone 情形 **是**（期望平方距离 $\mathbb{E}[\lVert x_t - x^* \rVert^2] = O(1/t)$ ，Theorems 5.6 & 6.5）。
- **下界（lower bound）**：**否**。Section 8（p. 9）逐字说明：`"Establishing matching lower bounds for last-iterate convergence in stochastic monotone variational inequalities remains an open problem"`（详见 Remark G.1, p. 25）。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendices A–G 与所有 Remark）检索未发现**。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendices A–G 与所有 Remark）检索未发现**。

---

### [46] `Molodtsov_UAI2025.txt` — When Extragradient Meets PAGE: Bridging Two Giants to Boost Variational Inequalities

- **Title**: When Extragradient Meets PAGE: Bridging Two Giants to Boost Variational Inequalities
- **Authors**: Gleb Molodtsov, Valery Parfenov, Egor Petrov, Evseev Grigoriy, Daniil Medyakov, Aleksandr Beznosikov
- **arXiv / DOI / Venue**: Proceedings of the 41st Conference on Uncertainty in Artificial Intelligence (UAI 2025), PMLR 244:3093–3122（PDF p. 1 / proc. p. 3093）；arXiv / DOI：未找到
- **Version / Date**: UAI 2025（PDF 共 30 页，对应会议页码 pp. 3093–3122）
- **Related claims tag（仅事实主题重叠）**: C1（单循环概率方差缩减外梯度算法 ExtraPAGE）、C2（strongly monotone 情形期望线性收敛与 monotone 正则化情形复杂度）、C4（有限和 same-sample 差分与 mean-square Lipschitz 假设）

#### 1. 算法的迭代式

**Algorithm 1 ExtraPAGE**（Section 2, PDF p. 5 / proc. p. 3097，无约束空间 $\mathbb{R}^d$ ）：

> "Input: Initial points $z^{-1/2} = z^0 \in \mathbb{R}^d$ ; Initial gradient $G^{-1} = F(z^{-1/2})$ . Parameter: Stepsize $\gamma \gt 0$, probability $p \in (0, 1]$ . for $t = 0, 1, 2, \dots, T - 1$ do ... Output: $z^T$"（Algorithm 1, PDF p. 5 / proc. p. 3097）

$$
z^{t+1/2} = z^t - \gamma G^{t-1}
$$

$$
G^t = F(z^{t+1/2}) \quad \text{with probability } p, \qquad G^t = G^{t-1} + F_{i_t}(z^{t+1/2}) - F_{i_t}(z^{t-1/2}) \quad \text{with probability } 1 - p
$$

$$
z^{t+1} = z^t - \gamma G^t. \qquad \text{(Algorithm 1 Lines 4–6, PDF p. 5 / proc. p. 3097)}
$$

#### 2. 对算子的假设

问题设定为有限和变分不等式 Eq. (1)（PDF p. 1 / proc. p. 3093）与有限和形式 Eq. (6)（PDF p. 2 / proc. p. 3094）及 Setup（PDF p. 4 / proc. p. 3096）： $F(z) = \frac{1}{n} \sum_{i=1}^{n} F_i(z)$ 。

- **Assumption 1 (Lipschitzness.)**（Section 1 Setup, PDF p. 4 / proc. p. 3096）：

> "The operator $F$ has a stochastic oracle $F_i$ that is unbiased $F(z_1) = \mathbb{E}[F_i(z_1)]$ and is $L$-Lipschitz in mean:"

$$
\mathbb{E}_i \left[ \lVert F_i(z_1) - F_i(z_2) \rVert^2 \right] \le L^2 \lVert z_1 - z_2 \rVert^2 \qquad \text{for any } z_1, z_2 \in \mathcal{Z}. \qquad \text{(Assumption 1, PDF p. 4 / proc. p. 3096)}
$$

- **Assumption 2 (Monotonicity conditions.)**（Section 1 Setup, PDF p. 4 / proc. p. 3096）：

> "(a) Strong monotonicity: Operator $F$ is $\mu$-strongly monotone, i.e., $\langle F(z_1) - F(z_2), z_1 - z_2 \rangle \ge \mu \lVert z_1 - z_2 \rVert^2$ for any $z_1, z_2 \in \mathcal{Z}$ . (b) Monotonicity: Operator $F$ is monotone, i.e., $\langle F(z_1) - F(z_2), z_1 - z_2 \rangle \ge 0$ for any $z_1, z_2 \in \mathcal{Z}$ ."（Assumption 2, PDF p. 4 / proc. p. 3096）

#### 3. 对噪声和查询方式的假设

- **Oracle 模型**：有限和采样 $F_i$ ，满足 Assumption 1（无偏性 $F(z_1) = \mathbb{E}[F_i(z_1)]$ 与平均平方 $L$-Lipschitz 连续，PDF p. 4 / proc. p. 3096）；不假设有界方差 $\sigma^2$ ；以概率 $p = 1/n$ 计算完整算子 $F(z^{t+1/2})$ （Algorithm 1 Line 5, PDF p. 5）。
- **是否使用 same-sample**：**是**。Algorithm 1 Line 5（PDF p. 5 / proc. p. 3097）在概率 $1 - p$ 分支中以同一随机索引 $i_t$ 在 $z^{t+1/2}$ 与 $z^{t-1/2}$ 两点求值作差： $G^t = G^{t-1} + F_{i_t}(z^{t+1/2}) - F_{i_t}(z^{t-1/2})$ 。
- **Batch 是否增长及精确增长速率**：**否 / 不增长**。每步以概率 $1 - p$ 进行 1 个随机索引的 2 次分量查询，以概率 $p = 1/n$ 进行 1 次全量评估（ $n$ 次分量查询），期望每步 oracle 代价为常数 $2(1 - p) + p n = 3 - 2 p$ （Corollary 2 证明，PDF p. 30 / proc. p. 3122）。

#### 4. 主定理的结论句

1. **Theorem 1**（PDF p. 5 / proc. p. 3097；完整重述于 Appendix C, PDF p. 24 / proc. p. 3116）：

> "Theorem 1. Under Assumptions 1, 2(a), after $T$ iterations of Algorithm 1 with $\gamma \le \frac{1}{30 L n^{3/2}}$ , $p = \frac{1}{n}$ , the following holds:"

$$
V^T \le (1 - \gamma \mu)^T \lVert z^0 - z^* \rVert^2,
$$

其中 Lyapunov 函数定义为（PDF p. 5 / proc. p. 3097；注：Appendix C PDF p. 24 写作 $G^{T-1} - G^{T-2}$ ）：

$$
V^t = \mathbb{E}\left[ \lVert z^t - z^* \rVert^2 + \gamma^2 H \lVert F(z^{t-1/2}) - G^{t-1} \rVert^2 + 2 \gamma M \langle F(z^{t-1/2}) - G^{t-1}, z^{t-1/2} - z^* \rangle + \gamma^2 \lVert G^t - G^{t-1} \rVert^2 \right],
$$

且 $M = \frac{1 - p}{p - \gamma \mu}$ ， $H = 70 n^3$ 。

2. **Corollary 1**（PDF p. 6 / proc. p. 3098；Appendix C PDF p. 29 / proc. p. 3121）：

> "Corollary 1. In settings of Theorem 1, after $T$ iterations of Algorithm 1 with $\gamma \le \frac{1}{30 L n^{3/2}}$ and $p = \frac{1}{n}$ , the following holds:"

$$
\mathbb{E}\left[ \frac{1}{2} \lVert z^T - z^* \rVert^2 + \frac{\gamma^2 H}{2} \lVert F(z^{T-1/2}) - G^{T-1} \rVert^2 \right] \le (1 - \gamma \mu)^T \lVert z^0 - z^* \rVert^2. \qquad \text{(Corollary 1, PDF p. 6 / proc. p. 3098)}
$$

3. **Corollary 2**（PDF p. 6 / proc. p. 3098；Appendix C PDF p. 30 / proc. p. 3122）：

> "Corollary 2. Suppose Assumptions 1, 2(a) hold. Then Algorithm 1 with $\gamma = \frac{1}{30 L n^{3/2}}$ and $p = \frac{1}{n}$ , to reach $\varepsilon$-accuracy, where $\varepsilon \sim V^T$ , needs $\tilde{O}(\frac{L n^{3/2}}{\mu} \log \frac{1}{\varepsilon})$ iterations and oracle calls."（PDF p. 6 印刷为 $O$ ，PDF p. 30 印刷为 $\tilde{O}$ ）

4. **Remark 1（单调情形正则化，PDF p. 6 / proc. p. 3098）**：

> "Remark 1. We can transform the obtained estimation for the case of monotone stochastic operators 2(b) acting on a bounded domain of diameter $D$. To do this, we use a regularization trick with $\mu \sim \frac{\varepsilon}{D^2}$ . Thus, solving the problem with the operator $\hat{F}(z) = F(z) + \mu(z - z^0)$ with the accuracy $\frac{\varepsilon}{2}$ , we solve the problem (1) with the accuracy $\varepsilon$ and obtain $\tilde{O}(\frac{L n^{3/2}}{\varepsilon})$ iteration and oracle complexity. This is convergence in argument, it differs from the classical form."（Remark 1, PDF p. 6 / proc. p. 3098）

- **概率模式**：全部为 **期望（expectation）**，无 almost-sure，无 high-probability。
- **迭代点类型**：**last iterate**（输出 $z^T$ ，Theorem 1 与 Corollary 1 均作用于最终迭代 $z^T$ ）。
- **迭代点收敛（iterate convergence）**：强单调情形 **是**（期望平方距离 $\mathbb{E}[\lVert z^T - z^* \rVert^2]$ 线性收敛至 0）；无 almost-sure 迭代点收敛。
- **下界（lower bound）**：**否**。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendices A–C 与 Remark 1）检索未发现**（注：PDF p. 5 出现的是 `"with probability 1 - p"`，非 `"with probability 1"`）。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendices A–C 与 Remark 1）检索未发现**。

---

### [47] `Huang_Wang_Zhang_SIOPT2026.txt` — An Accelerated Variance Reduced Extra-Point Approach to Finite-Sum Hemivariational Inequality Problem

- **Title**: An Accelerated Variance Reduced Extra-Point Approach to Finite-Sum Hemivariational Inequality Problem
- **Authors**: Kevin Huang, Nuozhou Wang, Shuzhong Zhang
- **arXiv / DOI / Venue**: `arXiv:2211.03269v2 [math.OC] 11 Sep 2025`（PDF p. 1，注：文件名标注 SIOPT 2026，PDF 正文未印期刊卷号与 DOI）
- **Version / Date**: v2，dated September 12, 2025（PDF p. 1，全文共 51 页）
- **Related claims tag（仅事实主题重叠）**: C1（加速方差缩减额外点方法 SAVREP-m 与 SAVREP）、C2（有限和 monotone 与 strongly monotone HVI 的期望收敛速率）、C4（有限和 importance sampling、same-sample 方差缩减与分量 Lipschitz / mean-squared smoothness）

#### 1. 算法的迭代式

问题 (14)（Section 2, p. 9）：在闭凸集 $Z \subseteq \mathbb{R}^n$ 上寻找 $x^* \in Z$ 使得 $\langle H(x^*), x - x^* \rangle + g(x) - g(x^*) \ge 0$ 对所有 $x \in Z$ 成立，其中 $H(x) := \sum_{i=1}^{m_1} H_i(x)$ ， $g(x) := \sum_{i=1}^{m_2} g_i(x)$ 。

1. **SAVREP-m（monotone $H$ ，convex $g$ ；Section 2, Eqs. (15)–(17), p. 9）**（含双循环结构： $\bar{w}^{k+1}$ 每 $m_2$ 步更新一次平均）：

$$
\bar{x}^k = (1 - p_1) x^k + p_1 w^k, \qquad y^k = (1 - \alpha_k - \beta_k) v^k + \alpha_k x^k + \beta_k \bar{w}^k
$$

$$
x^{k+0.5} = \arg\min_{x \in Z} \left\{ \gamma_k \langle H(w^k) + \tilde{\nabla} g(y^k), x - \bar{x}^k \rangle + \frac{1}{2} \lVert x - \bar{x}^k \rVert^2 \right\}
$$

$$
x^{k+1} = \arg\min_{x \in Z} \left\{ \gamma_k \langle \hat{H}(x^{k+0.5}) + \tilde{\nabla} g(y^k), x - \bar{x}^k \rangle + \frac{1}{2} \lVert x - \bar{x}^k \rVert^2 \right\}
$$

$$
v^{k+1} = (1 - \alpha_k - \beta_k) v^k + \alpha_k x^{k+0.5} + \beta_k \bar{w}^k
$$

$$
w^{k+1} = x^{k+1} \text{ with prob. } p_1, \quad w^{k+1} = w^k \text{ with prob. } 1 - p_1
$$

$$
\bar{w}^{k+1} = \frac{1}{m_2} \sum_{i = k + 2 - m_2}^{k+1} v^i \text{ if } m_2 \mid (k + 1), \quad \bar{w}^{k+1} = \bar{w}^k \text{ otherwise.} \qquad \text{(Eq. (15), p. 9)}
$$

方差缩减估计量定义（Eqs. (16)–(17), p. 9）：

$$
\hat{H}(x^{k+0.5}) := H(w^k) + H_{\xi_k}(x^{k+0.5}) - H_{\xi_k}(w^k), \qquad \text{(Eq. (16), p. 9)}
$$

$$
\tilde{\nabla} g(y^k) := \nabla g(\bar{w}^k) + \nabla g_{\zeta_k}(y^k) - \nabla g_{\zeta_k}(\bar{w}^k). \qquad \text{(Eq. (17), p. 9)}
$$

2. **SAVREP（strongly monotone $H$ ，convex $g$ ；Section 3, Eq. (37), p. 19）**：采用常参数 $\alpha, \beta, \gamma$ 与无外循环（single-loop）概率快照更新：前 6 行与 (15) 相同（参数去掉下标 $k$ ），最后一行改为：

$$
\bar{w}^{k+1} = v^{k+1} \text{ with prob. } p_2, \qquad \bar{w}^{k+1} = \bar{w}^k \text{ with prob. } 1 - p_2. \qquad \text{(Eq. (37), p. 19)}
$$

#### 2. 对算子的假设

- **Assumption 2.1（Section 2.1, p. 10）**：

> "Assumption 2.1. For problem (14), we assume the following: (1) $H(\cdot)$ is monotone with each $H_i(\cdot)$ being Lipschitz continuous with constant $L_{h(i)}$ , and we define $L_h := \sum_{i=1}^{m_1} L_{h(i)}$ ; (2) Each $g_i(\cdot)$ is convex and Lipschitz smooth with constant $L_{g(i)}$ , and we define $L_g := \sum_{i=1}^{m_2} L_{g(i)}$ ."（Assumption 2.1, p. 10）

- **Assumption 2.2（Section 2.1, p. 10）**：

> "Assumption 2.2. The diameter of the constraint set $Z$ is $\Omega_Z$ , i.e., $\sup_{x,y \in Z} \lVert x - y \rVert = \Omega_Z$ ."（Assumption 2.2, p. 10；Remark 2.11, p. 18 注记可通过 restricted dual gap 放宽）

- **Assumption 3.1（Section 3.1, p. 20）**：

> "Assumption 3.1. For problem (14), we assume the following: (1) $H(\cdot)$ is strongly monotone with modulus $\mu$ and each $H_i(\cdot)$ is Lipschitz continuous with constant $L_{h(i)}$ , and we define $L_h := \sum_{i=1}^{m_1} L_{h(i)}$ ; (2) Each $g_i(\cdot)$ is convex and Lipschitz smooth with constant $L_{g(i)}$ , and we define $L_g := \sum_{i=1}^{m_2} L_{g(i)}$ ."（Assumption 3.1, p. 20；正文中将模记作 $\mu_h$ ）

#### 3. 对噪声和查询方式的假设

- **有限和重要性采样（Section 2, Eq. (18), p. 10）**：

> "the random variables $\xi$ ($\zeta$) take samples from the $m_1$ ($m_2$) individual operators $H_i(\cdot)$ ($\nabla g_i(\cdot)$) with probability distribution taking respective Lipschitz constants $L_{h(i)}$ ($L_{g(i)}$) into account. In particular, we have"

$$
\Pr\{\xi = i\} = \frac{L_{h(i)}}{L_h} := q_i, \quad i = 1, \dots, m_1, \qquad \Pr\{\zeta = i\} = \frac{L_{g(i)}}{L_g} := \pi_i, \quad i = 1, \dots, m_2. \qquad \text{(Eq. (18), p. 10)}
$$

> "The stochastic oracles are given by $H_\xi(\cdot) := \frac{1}{q_i} H_i(\cdot)$ and $\nabla g_\zeta(\cdot) = \frac{1}{\pi_i} \nabla g_i(\cdot)$ ."（p. 10）

Remark 2.12（p. 18）指出对分量 $H_i$ 的逐项 Lipschitz 假设可放宽为 mean-squared smoothness：

> "While we assume each mapping $H_i(\cdot)$ and $\nabla g_i(\cdot)$ are Lipschitz continuous, such assumption for $H_i(\cdot)$ can in fact be relaxed to become a 'mean-squared smoothness' (cf. Assumption 1-(iv) in [1]) in our analysis (see e.g. (64) and (66))."（Remark 2.12, p. 18）

算法同时要求在快照点计算精确全和 $H(w^k)$ 与 $\nabla g(\bar{w}^k)$ ；全文无有界方差 $\sigma^2$ 假设。

- **是否使用 same-sample**：**是**。Eq. (16) 用同一随机变量 $\xi_k$ 计算 $H_{\xi_k}(x^{k+0.5}) - H_{\xi_k}(w^k)$ ，Eq. (17) 用同一随机变量 $\zeta_k$ 计算 $\nabla g_{\zeta_k}(y^k) - \nabla g_{\zeta_k}(\bar{w}^k)$ （p. 9）。
- **Batch 是否增长及精确增长速率**：**否 / 不增长**。每步理论采样 1 个 $\xi_k$ 与 1 个 $\zeta_k$ ，并按概率 $p_1 = 1/m_1$ （及 $p_2 = 1/m_2$ 或每 $m_2$ 步）计算全和；Appendix A.10（p. 50）明确写明 `"where the expected per iteration gradient cost is O(p_1 m_1 + p_2 m_2 + 4) = O(1)"` 。

#### 4. 主定理的结论句

1. **Theorem 2.8 & Corollary 2.9（SAVREP-m，monotone $H$ ，convex $g$ ；pp. 16–17）**：

对偶间隙函数 $Q(x'; x) := \langle H(x), x' - x \rangle + g(x') - g(x)$ （Eq. (21)）。

> "Corollary 2.9. In view of Theorem 2.8, if we choose $p_1 = \frac{1}{m_1} \le \frac{1}{2}$ , $\alpha_k = \frac{2}{s+4}$ , $\beta_k = \frac{s+2}{s+4}$ , $\gamma_k = \frac{s+3}{24(L_g + (s+1) L_h \sqrt{m_1})}$ , where $s = \lfloor k / m_2 \rfloor$ , then when $m_2 \mid k$ ,"（Corollary 2.9, pp. 16–17）

$$
\mathbb{E}\left[ \max_{x \in Z} Q(\bar{w}^k, x) \right] \le \frac{6 m_2^2}{k^2} Q(w^0, x) + \frac{228 m_2}{k^2} L_g \Omega_Z^2 + \frac{216}{k} L_h \sqrt{m_1} \Omega_Z^2. \qquad \text{(Eq. (35), p. 16; 注：p. 18 证明中系数为 252 与 240)}
$$

> "The expected gradient complexity for reducing $\mathbb{E}[\max_{x \in Z} Q(\bar{w}^k, x)]$ to some $\epsilon \gt 0$ is given by"（Corollary 2.9, p. 17）

$$
O\left( m_2 \sqrt{\frac{Q(w^0, x)}{\epsilon}} + \sqrt{\frac{L_g m_2}{\epsilon}} \Omega_Z + \frac{L_h \sqrt{m_1} \Omega_Z^2}{\epsilon} + m_1 \right). \qquad \text{(Eq. (36), p. 17)}
$$

2. **Theorem 3.4 & Corollary 3.5（SAVREP，strongly monotone $H$ ，convex $g$ ；p. 21）**：

> "Corollary 3.5. In view of Theorem 3.4, by specifying the following parameters: ... and $p_1 = \frac{1}{m_1}$ , $p_2 = \frac{1}{m_2}$ , the expected gradient complexity for obtaining $\mathbb{E}[\lVert w^k - x^* \rVert^2] \le \epsilon$ is"（Corollary 3.5, p. 21）

$$
O\left( \left( m_1 + m_2 + \sqrt{\frac{L_g m_2}{\mu_h}} + \frac{L_h \sqrt{m_1}}{\mu_h} \right) \log \frac{d_0}{\epsilon} \right), \qquad \text{(Eq. (41), p. 21)}
$$

其中 $d_0 := \frac{\gamma}{\alpha \mu_h} \lVert H(x^0) + \nabla g(x^0) \rVert^2 + 2 \lVert x^0 - x^* \rVert^2$ （p. 21）。

- **概率模式**：全部为 **期望（expectation）**，无 almost-sure，无 high-probability。
- **迭代点类型**：monotone 情形为**周期平均迭代点 $\bar{w}^k$**（每 $m_2$ 步取 $v^i$ 均值，非 last iterate）；strongly monotone 情形为快照点 $w^k$ （Theorem 3.4 势函数同时包含 $(1 - p_1) \lVert x^k - x^* \rVert^2 + \lVert w^k - x^* \rVert^2$ ，p. 21 & p. 50）。
- **迭代点收敛（iterate convergence）**：monotone 情形 **否**；strongly monotone 情形 **是**（期望平方距离 $\mathbb{E}[\lVert w^k - x^* \rVert^2] \to 0$ ，线性速率）。
- **下界（lower bound）**：**否**（Section 1 Table 1 p. 7 仅引用文献中的下界，本文未证明下界）。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendices A–B 与 Remarks 2.10–2.12）检索未发现**。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendices A–B 与 Remarks 2.10–2.12）检索未发现**。

---

### [48] `Pischke_Powell_JOTA2026.txt` — Asymptotic Regularity of a Generalised Stochastic Halpern Scheme

- **Title**: Asymptotic Regularity of a Generalised Stochastic Halpern Scheme
- **Authors**: Nicholas Pischke and Thomas Powell
- **arXiv / DOI / Venue**: `arXiv:2411.04845v3 [math.OC] 18 Dec 2025`（PDF p. 1，注：文件名标注 JOTA 2026，PDF 正文未印期刊卷号与 DOI）
- **Version / Date**: v3，Date: December 19, 2025（PDF p. 1，全文共 33 页）
- **Related claims tag（仅事实主题重叠）**: C1（随机 Halpern-Mann 方案 (sHM) 及其特例 (sH) 与带 Tikhonov 正则的 (sKM-T)）、C2（非扩张不动点残差与离散速度的期望速率与尾概率定量 almost-sure 速率）、C4（抽象期望噪声衰减 $O(1/n^2)$ 及 minibatch 增长 $k_n = (n+1)^4$ ）

#### 1. 算法的迭代式

1. **Stochastic Halpern-Mann iteration `(sHM)`**（Section 1.1, p. 2）：

$$
y_n := (1 - \alpha_n)(T x_n + \xi_n) + \alpha_n u,
$$

$$
x_{n+1} := (1 - \beta_n)(U y_n + \delta_n) + \beta_n y_n, \qquad \text{((sHM), p. 2)}
$$

其中 $x_0, u$ 为 $X$-值随机变量（初始点与 anchor）， $(\xi_n), (\delta_n)$ 为 $X$-值噪声序列， $(\alpha_n), (\beta_n) \subseteq [0, 1]$ 为非随机参数序列（p. 2）。

2. **两个核心特例**：
   - **Stochastic Halpern `(sH)`**（令 $U := \mathrm{Id}$ ， $\delta_n := 0$ ；Section 1.1, p. 2）：

$$
x_{n+1} = (1 - \alpha_n)(T x_n + \xi_n) + \alpha_n u. \qquad \text{((sH), p. 2)}
$$

   - **Stochastic Krasnoselskii-Mann with Tikhonov regularization `(sKM-T)`**（令 $T := \mathrm{Id}$ ， $\xi_n := 0$ ， $u := 0$ ， $\gamma_n := 1 - \alpha_n$ ；Section 1.1, pp. 2–3）：

$$
x_{n+1} = (1 - \beta_n)(U(\gamma_n x_n) + \delta_n) + \beta_n (\gamma_n x_n). \qquad \text{((sKM-T), p. 3)}
$$

3. **Minibatch 具体实现 `(sHM-mini)` 与 `(sH-mini)`**（Section 5.1, pp. 26–27）：

$$
y_n := (1 - \alpha_n) \frac{1}{k_n} \sum_{j=1}^{k_n} \tilde{T}(x_n, \zeta_{n,j}) + \alpha_n u, \qquad x_{n+1} := (1 - \beta_n) \frac{1}{l_n} \sum_{j=1}^{l_n} \tilde{U}(y_n, \zeta'_{n,j}) + \beta_n y_n. \qquad \text{((sHM-mini), p. 26)}
$$

#### 2. 对算子的假设

- **空间与非扩张算子**（Section 1.1, p. 1；Section 2, p. 7）：

> "Let $(X, \lVert \cdot \rVert)$ be a separable real-valued normed space and $T, U : X \to X$ be two nonexpansive mappings on $X$, i.e. $\lVert T x - T y \rVert \le \lVert x - y \rVert$ and $\lVert U x - U y \rVert \le \lVert x - y \rVert$ for all $x, y \in X$ ."（Section 1.1, p. 1；Section 2 p. 7 注明通常设 $X$ 为 separable Banach space 或有限维空间；Theorems 3.12, 3.18 设 $X$ 一致凸；Theorem 4.12 p. 25 设 $X$ 为 inner product space）

- **迭代有界性假设 `(Hyp)` 与 `(Hyp')`**（Section 3, p. 10）：

> "(Hyp) There exists a $K_0 \in \mathbb{N}^*$ such that for all $n \in \mathbb{N}$ : $\mathbb{E}[\lVert T x_n - u \rVert], \mathbb{E}[\lVert U y_n - y_n \rVert], \mathbb{E}[\lVert U u - u \rVert], \mathbb{E}[\lVert U y_n - u \rVert] \le K_0 \lt \infty$ ."（p. 10）

> "(Hyp') There exists a nonnegative random variable $Y$ with $K_0 \ge \mathbb{E}[Y]$ for some $K_0 \in \mathbb{N}^*$ and for all $n \in \mathbb{N}$ : $\lVert T x_n - u \rVert, \lVert U y_n - y_n \rVert, \lVert U u - u \rVert, \lVert U y_n - u \rVert \le Y$ almost surely."（p. 10；Lemma 3.9, p. 14 证明当 $\mathrm{Fix} T \cap \mathrm{Fix} U \neq \emptyset$ 且 $\sum \mathbb{E}[\lVert \xi_n \rVert], \sum \mathbb{E}[\lVert \delta_n \rVert] \lt \infty$ 时两者自动成立）

#### 3. 对噪声和查询方式的假设

1. **抽象噪声控制（Sections 1.1, 3, 4）**：不要求无偏性或独立性，仅直接对期望范数施加衰减条件。线性速率定理（Theorems 4.4, 4.6, 4.8, 4.9, 4.12, pp. 22–25）均在参数 `(Par)` $\alpha_n = \frac{2}{n+2}$ ， $\beta_n = \beta \in (0, 1)$ 下假设：

> "Also, assume that $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n + 2)^2$ and $\mathbb{E}[\lVert \delta_n \rVert] \le K_2 / (n + 2)^2$ ."（Theorems 4.4, 4.6, 4.12, pp. 22, 23, 25；Theorem 4.8 仅需 $\xi_n$ ，Theorem 4.9 仅需 $\delta_n$ ）

2. **具体 minibatch oracle 假设（Section 5.1, p. 26）**：

> "where $(k_n)$ and $(l_n)$ are sequences of batchsizes, and for each $n \in \mathbb{N}$ , $\zeta_{n,1}, \dots, \zeta_{n,k_n}$ are independent samples drawn from some distribution $D_n$ over $\Theta$ ... (1) $\tilde{T}$ is unbiased, i.e. $\mathbb{E}[\tilde{T}(x_n, \zeta_{n,1})] = T x_n$ for all $n \in \mathbb{N}$ , (2) $\tilde{T}$ has controlled variance w.r.t. $x_n$ , i.e. $\mathbb{E}[\lVert \tilde{T}(x_n, \zeta_{n,1}) - T x_n \rVert^2] \le \sigma$ for all $n \in \mathbb{N}$ and some constant $\sigma$ ."（Section 5.1, p. 26；原文紧接着写 $\mathbb{E}[\lVert \xi_n \rVert]^2 \le \sigma^2 / k_n$ ，可见 (2) 中右侧 $\sigma$ 实为 $\sigma^2$ ）

- **是否使用 same-sample**：**否**。Section 5.1（pp. 26–27）每步抽取独立同分布样本求均值，全文未发现 same-sample 两点查询。
- **Batch 是否增长及精确增长速率**：**是**。Example 5.1（p. 27）为满足 $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n+2)^2$ 给出精确多项式增长速率：

> "Choosing $k_n = (n + 1)^4$ hence yields $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n + 2)^2$ for $K_1 := 4 c \sigma$ . ... For this choice of $(k_n)$, a bound on the oracle growth is given by $\psi(N) = N^5$ , and therefore we can compute an $x_N$ such that $\mathbb{E}[\lVert T x_N - x_N \rVert] \lt \varepsilon$ using at most $(\varepsilon / 2 L)^5$ queries to the stochastic oracles."（Example 5.1, p. 27；注：原文把 $2 L / \varepsilon$ 误印作 $\varepsilon / 2 L$ ）

#### 4. 主定理的结论句

Section 2（p. 7）对本文所称 `"rate of convergence for X_n -> 0 almost surely"` 的定量定义如下：

> "Now, given a nonnegative stochastic process $(X_n)$, a rate of convergence for $X_n \to 0$ almost surely is a function $\Phi : (0, \infty)^2 \to \mathbb{N}$ such that $\forall \lambda, \varepsilon \gt 0 \; (\mathbb{P}(\exists n \ge \Phi(\lambda, \varepsilon) \; (X_n \ge \varepsilon)) \lt \lambda)$ ."（Section 2, p. 7）

1. **Theorem 4.4（`(sHM)` 离散速度，p. 22）**：

> "Theorem 4.4. Let $(x_n), (y_n)$ be the sequences generated by (sHM) for the parameters as in (Par). Assume (Hyp) with constant $K_0$ . Also, assume that $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n+2)^2$ and $\mathbb{E}[\lVert \delta_n \rVert] \le K_2 / (n+2)^2$ . Then"

$$
\mathbb{E}[\lVert x_n - x_{n+1} \rVert] \le \frac{2 L}{n + 2} \qquad \text{and} \qquad \mathbb{P}(\exists i \ge n \; (\lVert x_i - x_{i+1} \rVert \ge \varepsilon)) \le \frac{1}{\varepsilon} \frac{4 L}{n + 2}
$$

> "for all $n \in \mathbb{N}$ and $\varepsilon \gt 0$, where $L = 2 K_0 + 2 K_1 + 2 K_2$ in both cases."（Theorem 4.4, p. 22）

2. **Theorem 4.8（`(sH)` 不动点残差，p. 23）**：

> "Theorem 4.8. Let $(x_n), (y_n)$ be the sequences generated by (sHM) for parameters as in (Par) and where $U := \mathrm{Id}$ and $\delta_n := 0$. Assume (Hyp) with constant $K_0$ . Also, assume that $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n+2)^2$ . Then"

$$
\mathbb{E}[\lVert T x_n - x_n \rVert] \le \frac{2 L}{n + 2}
$$

> "for all $n \in \mathbb{N}$ where $L$ can be given as an integer linear combination of $K_0$ and $K_1$ . If we assume (Hyp') with $K_0$ and $Y$, then"

$$
\mathbb{P}(\exists i \ge n \; (\lVert T x_i - x_i \rVert \ge \varepsilon)) \le \frac{1}{\varepsilon} \frac{4 L}{n + 2}
$$

> "for all $n \in \mathbb{N}$ and $\varepsilon \gt 0$, with a suitable $L$ constructed similarly."（Theorem 4.8, p. 23）

3. **Theorem 4.9（`(sKM-T)` 不动点残差，p. 23）**：

> "Theorem 4.9. Let $(x_n), (y_n)$ be the sequences generated by (sHM) for parameters as in (Par) and where $T := \mathrm{Id}$ and $\xi_n := 0$. Assume (Hyp) with constant $K_0$ . Also, assume that $\mathbb{E}[\lVert \delta_n \rVert] \le K_2 / (n+2)^2$ . Lastly, let $B \ge 1 / (1 - \beta)$ . Then"

$$
\mathbb{E}[\lVert U x_n - x_n \rVert] \le \frac{2 L}{n + 2}
$$

> "for all $n \in \mathbb{N}^*$ where $L$ can be constructed in terms of $K_0$ , $K_2$ and $B$. If we assume (Hyp') with $K_0$ and $Y$, then"

$$
\mathbb{P}(\exists i \ge n \; (\lVert U x_i - x_i \rVert \ge \varepsilon)) \le \frac{1}{\varepsilon} \frac{4 L}{n + 2}
$$

> "for all $n \in \mathbb{N}^*$ and $\varepsilon \gt 0$, with a suitable $L$ constructed similarly."（Theorem 4.9, p. 23）

4. **Theorem 4.12（一般 `(sHM)`，内积空间，p. 25）**：

> "Theorem 4.12. Let $X$ be an inner product space. Let $(x_n), (y_n)$ be the sequences generated by (sHM) for parameters as in (Par). Let $K$ and $Y$ be as in Lemma 3.9. Also, assume that $\mathbb{E}[\lVert \xi_n \rVert] \le K_1 / (n+2)^2$ and $\mathbb{E}[\lVert \delta_n \rVert] \le K_2 / (n+2)^2$ . Lastly, let $\Lambda \gt 0$ be such that $\Lambda \le \beta \le 1 - \Lambda$ . Then $\lVert U x_n - x_n \rVert \to 0$ and $\lVert T x_n - x_n \rVert \to 0$ almost surely with rates"

$$
\Phi_1(\lambda, \varepsilon) := \left\lceil \frac{24 K L}{\Lambda^2 \varepsilon^2 \lambda^2} \right\rceil, \qquad \Phi_2(\lambda, \varepsilon) := \left\lceil \frac{72 K L}{\Lambda^2 \varepsilon^2 \lambda^2} \right\rceil
$$

> "respectively, where $L$ is as in Lemma 4.11. Given a modulus $\mu$ of uniform integrability for $(\lVert U y_n - y_n \rVert)$, we further get $\mathbb{E}[\lVert U x_n - x_n \rVert] \to 0$ and $\mathbb{E}[\lVert T x_n - x_n \rVert] \to 0$ with respective rates"

$$
\varphi_1(\varepsilon) := \left\lceil \frac{96 K L}{\Lambda^2 \varepsilon^2 \mu(\varepsilon / 4)^2} \right\rceil, \qquad \varphi_2(\varepsilon) := \left\lceil \frac{288 K L}{\Lambda^2 \varepsilon^2 \mu(\varepsilon / 4)^2} \right\rceil. \qquad \text{(Theorem 4.12, p. 25)}
$$

- **概率模式**：**期望（expectation） + 定量 almost-sure（以尾事件概率上界 $\mathbb{P}(\exists i \ge n \; (X_i \ge \varepsilon)) \le \dots$ 表达，非逐样本路径 $O(n^{-\alpha})$ a.s. 速率）**。
- **迭代点类型**：全部为 **last iterate**（任意时刻 $n$ 的当前迭代 $x_n$ ）。
- **迭代点收敛（iterate convergence）**：**否**。Section 1.3（p. 6）明确写明：`"Another crucial property of Halpern-type iterations not addressed in the present paper is the fact that they remain strongly convergent also in infinite dimensional spaces. These strong convergence results extend to the stochastic setting, and will be similarly addressed in forthcoming work"` 。
- **下界（lower bound）**：**否**。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendix pp. 31–33 与所有 Remark）检索未发现针对单调算子的隐藏 a.s. 速率**（注：正文 Theorems 4.4–4.12 给出的定量尾概率 a.s. 速率对象为非扩张算子 $T, U$ ，附录仅含正文定理证明）。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**命中**。Section 5.2（p. 28）原文逐字如下：

> "5.2. Applications of (sHM). Our new stochastic iteration scheme (sHM) (along with the associated convergence results) immediately leads to new algorithms which solve problems that can be formulated in terms of fixed points of nonexpansive mappings. Two immediate examples here are monotone inclusion problems (where we could potentially generalise the results of [5] which are based on a stochastic Halpern scheme), and splitting methods, where this time our novel stochastic Krasnoselskii-Mann iteration with Tikhonov regularization terms is a direct generalisation of the nonstochastic method utilised for this purpose in [1], and so could be used to, for instance, compute zeroes of sums of maximally monotone operators that can only be accessed in a noisy way."（Section 5.2, p. 28）

事实注记：Section 5（p. 25）明确说明本节仅为 `"an extended sketch"` ，正文与附录未对 monotone inclusion 或 splitting methods 给出具体算子映射构造、噪声映射条件或定理证明。

---

### [49] `Cai_Sayed_TAC2026.txt` — Accelerated Stochastic Min-Max Optimization Based on Bias-corrected Momentum

- **Title**: Accelerated Stochastic Min-Max Optimization Based on Bias-corrected Momentum
- **Authors**: Haoyuan Cai, Sulaiman A. Alghunaim, and Ali H. Sayed
- **arXiv / DOI / Venue**: `arXiv:2406.13041v3 [cs.LG] 22 Jun 2026`（PDF p. 1，注：文件名标注 IEEE TAC 2026，PDF 正文未印期刊卷号与 DOI）
- **Version / Date**: v3，22 Jun 2026（PDF p. 1，全文共 23 页）
- **Related claims tag（仅事实主题重叠）**: C1（Hessian-vector product 偏差校正动量算法 HCMM-1 / HCMM-2，面向 nonconvex-SC / nonconvex-PL minimax）、C4（单样本同时查询随机梯度与随机 Hessian 乘积，$O(1)$ batch size，不依赖随机梯度 Lipschitz 与两点 same-sample 梯度差）

#### 1. 算法的迭代式

**Algorithm 1: Hessian Corrected Momentum Method（HCMM-1 与 HCMM-2）**（Section II-A Eqs. (17a)–(17b), p. 4；Section II-B Algorithm 1, p. 5；无约束 minimax 问题 $\min_{x \in \mathbb{R}^{M_1}} \max_{y \in \mathbb{R}^{M_2}} J(x, y)$ ， $J(x, y) = \mathbb{E}_\xi Q(x, y; \xi)$ ，Eqs. (2a)–(2b), p. 1）：

> "Initialize: $x_0, m_{x,0}^c \in \mathbb{R}^{M_1}$ , $y_0, m_{y,0}^c \in \mathbb{R}^{M_2}$ , step sizes $\mu_x, \mu_y$ , $x_1 = x_0 - \mu_x m_{x,0}^c$ , $y_1 = y_0 + \mu_y m_{y,0}^c$ [原文作 `xy`] for HCMM-1 or $x_1 = x_0 - \mu_x m_{x,0}^c / \lVert m_{x,0}^c \rVert$ , $y_1 = y_0 + \mu_y m_{y,0}^c / \lVert m_{y,0}^c \rVert$ [原文作 `xy`] for HCMM-2, smoothing factors $\beta_x, \beta_y$ , clipping threshold $N$ and clipping factor $N_1$ ."（Algorithm 1, p. 5）

对 $i = 1, \dots$ ：

Step 2（Momentum update using random sample $\xi_i$ ，Eqs. (17a)–(17b), p. 4 & Algorithm 1 Step 2, p. 5）：

$$
m_{x,i} = (1 - \beta_x)\left[ m_{x,i-1}^c + \nabla_{xx}^2 Q(x_i, y_i; \xi_i)(x_i - x_{i-1}) + \nabla_{xy}^2 Q(x_i, y_i; \xi_i)(y_i - y_{i-1}) \right] + \beta_x \nabla_x Q(x_i, y_i; \xi_i)
$$

$$
m_{y,i} = (1 - \beta_y)\left[ m_{y,i-1}^c + \nabla_{yy}^2 Q(x_i, y_i; \xi_i)(y_i - y_{i-1}) + \nabla_{yx}^2 Q(x_i, y_i; \xi_i)(x_i - x_{i-1}) \right] + \beta_y \nabla_y Q(x_i, y_i; \xi_i)
$$

Step 3（Algorithm 1, p. 5）：
- **Gradient Clipping (HCMM-1)**：若 $\lVert m_{x,i} \rVert \ge N$ 则 $m_{x,i}^c = N_1 m_{x,i} / \lVert m_{x,i} \rVert$ ，否则 $m_{x,i}^c = m_{x,i}$ （ $m_{y,i}^c$ 同理），并更新

$$
x_{i+1} = x_i - \mu_x m_{x,i}^c, \qquad y_{i+1} = y_i + \mu_y m_{y,i}^c.
$$

- **Normalization (HCMM-2)**： $m_{x,i}^c = m_{x,i}$ ， $m_{y,i}^c = m_{y,i}$ ，并更新

$$
x_{i+1} = x_i - \mu_x \frac{m_{x,i}}{\lVert m_{x,i} \rVert}, \qquad y_{i+1} = y_i + \mu_y \frac{m_{y,i}}{\lVert m_{y,i} \rVert}.
$$

#### 2. 对算子的假设

研究对象为非凸-强凹 / 非凸-PL 极小极大风险函数 $J(x, y)$ （非单调变分不等式），Section III-A（pp. 5–6）给出如下假设：

- **Assumption 2.1 (Nonconvex strongly-concave)**（p. 5）：

> "The risk function $J(x, y)$ is nonconvex in $x$ and $\nu$-strongly concave in $y$, where $\nu$ is a strictly positive constant."（p. 5）

- **Assumption 2.2 (Nonconvex-PL)**（Eq. (18), p. 5）：

> "The risk function $J(x, y)$ is nonconvex in $x$ while $-J(x, y)$ is $\nu$-PL in $y$, i.e., $\forall x \in \mathbb{R}^{M_1}, y \in \mathbb{R}^{M_2}$ , it holds that $\lVert \nabla_y J(x, y) \rVert^2 \ge 2 \nu (\max_y J(x, y) - J(x, y))$ (18) where $\nu$ is a strictly positive constant."（p. 5）

- **Assumption 3 (Lower-boundedness)**（p. 5）：记 $P(x) = \max_y J(x, y)$ （Eq. (19), p. 5），`"The objective P(x) is lower bounded, i.e., P^* = inf_x P(x) > -infinity."`
- **Assumption 4 (Lipschitz condition)**（Eqs. (20)–(21), p. 5）：

> "The gradient vector of the risk function is $L_f$-Lipschitz, i.e., $\lVert \nabla_z J(x_1, y_1) - \nabla_z J(x_2, y_2) \rVert \le L_f \lVert (x_1 - x_2; y_1 - y_2) \rVert$ (20) while the Hessian matrix is $L_h$-Lipschitz, i.e., $\lVert \nabla_z^2 J(x_1, y_1) - \nabla_z^2 J(x_2, y_2) \rVert \le L_h \lVert (x_1 - x_2; y_1 - y_2) \rVert$ (21)."（p. 5；原文 Eqs. (20)–(21) 下分量将 $y_1 - y_2$ 误印作 $y_2 - y_2$ ）

- **Assumption 5 (Bounded gradient norm)**（Eq. (22), p. 6，仅用于 HCMM-1；Remark 1 p. 6 说明 HCMM-2 无需此假设）：

> "The norm of the gradient vector is bounded, i.e., $\lVert \nabla_z J(x, y) \rVert \le G$ (22)."（p. 6）

#### 3. 对噪声和查询方式的假设

- **Assumption 1 (Unbiased and bounded-variance constructions)**（Section I-B, Eqs. (3)–(4), p. 3）：

> "We denote the $\sigma$-algebra generated by the random processes as $\mathcal{F}_i = \{z_j \mid j = 0, \dots, i\}$ . We assume the stochastic gradient evaluated at the block variable $z_i = \mathrm{cat}\{x_i, y_i\}$ is unbiased with bounded variance conditioned on $\mathcal{F}_i$ , i.e.,"

$$
\mathbb{E}\left[ \nabla_z Q(x_i, y_i; \xi_i) \mid \mathcal{F}_i \right] = \nabla_z J(x_i, y_i), \qquad \mathbb{E}\left[ \lVert \nabla_z Q(x_i, y_i; \xi_i) - \nabla_z J(x_i, y_i) \rVert^2 \mid \mathcal{F}_i \right] \le \sigma^2. \qquad \text{(Eq. (3), p. 3)}
$$

> "Likewise, the stochastic Hessian at location $z_i$ is unbiased with bounded variance conditioned on $\mathcal{F}_i$ , i.e.,"

$$
\mathbb{E}\left[ \nabla_{zz}^2 Q(x_i, y_i; \xi_i) \mid \mathcal{F}_i \right] = \nabla_{zz}^2 J(x_i, y_i), \qquad \mathbb{E}\left[ \lVert \nabla_{zz}^2 Q(x_i, y_i; \xi_i) - \nabla_{zz}^2 J(x_i, y_i) \rVert^2 \mid \mathcal{F}_i \right] \le \sigma_h^2. \qquad \text{(Eq. (4), p. 3)}
$$

> "Moreover, we assume the data samples $\xi_i$ are independent of each other for all $i$."（p. 3）

- **是否使用 same-sample**：**不使用两点 same-sample 梯度差**（Section I-A p. 2 与 Section II-A p. 5 明确说明不采用 STORM 的两点同一样本梯度差且不假设随机损失梯度 $\nabla Q(\cdot; \xi)$ 的 Lipschitz 连续性）；但在单点 $(x_i, y_i)$ 上使用同一随机样本 $\xi_i$ 同时查询随机梯度与随机 Hessian-vector product（Algorithm 1 Step 2, p. 5）。
- **Batch 是否增长及精确增长速率**：**否 / 不增长**。Section V（p. 10）明确声明 `"using O(1) batch size"` 。仅在 HCMM-1 证明（Appendix C, p. 20）中提及第 0 步初始化 $m_{x,0}^c$ 可使用 minibatch 使初始势能 $\Omega_0 = O(1)$ 。

#### 4. 主定理的结论句

收敛度量（Eq. (23), p. 6）：寻找 $\varepsilon$-stationary point $x^\star$ 使得 $\mathbb{E}\lVert \nabla P(x^\star) \rVert \le \varepsilon$ 。

1. **Theorem 1 (HCMM-1 convergence)**（Section III-C, Eq. (26), p. 6）：

> "Theorem 1 (HCMM-1 convergence). Let Assumptions 1, 2.1 and 3–5 hold. ... We choose the smoothing factors as $\beta_x = \beta_y = O(1 / T^{2/3})$ , and $\mu_x = c_1 \sqrt{\beta_x}$ , $\mu_y = c_2 \sqrt{\beta_y}$ for some small constants $c_1 \lt c_2$ . Then, for sufficiently large $T$, the convergence rate of HCMM-1 is given by"

$$
\frac{1}{T} \sum_{i=0}^{T-1} \mathbb{E}\lVert \nabla P(x_i) \rVert \le O\left( \frac{1}{T^{1/3}} \right). \qquad \text{(Eq. (26), p. 6)}
$$

> "That is, HCMM-1 outputs an $\varepsilon$-stationary point $x^\star$ after $T = O(\varepsilon^{-3})$ iterations and oracle complexity."（Theorem 1, p. 6）

2. **Corollary 1（HCMM-1, Nonconvex-PL，p. 6；证明在 Appendix D Eq. (131), p. 22）**：

> "Corollary 1. Let Assumptions 1, 2.2 and 3–5 hold. Choose $\beta_x = \beta_y = O(1 / T^{2/3})$ and $\mu_x = c_1 \sqrt{\beta_x}$ , $\mu_y = c_2 \sqrt{\beta_y}$ , for some small constant $c_1 \lt c_2$ . Then, the convergence rate of HCMM-1 is given by $O(1 / T^{1/3})$ ."（Corollary 1, p. 6）

3. **Theorem 2 (HCMM-2 convergence，Nonconvex-PL，无需 Assumption 5)**（Section III-C, Eq. (28), p. 6）：

> "Theorem 2 (HCMM-2 convergence). Let Assumptions 1, 2.2 and 3–4 hold. ... We choose the smoothing factors as $\beta_x = \beta_y = O(1 / T^{2/3})$ and $\mu_y = O(1 / T^{2/3})$ , $\mu_x = c_3 \mu_y$ for a small constant $c_3 \lt 1$ . Then, the convergence rate of HCMM-2 is given by"

$$
\frac{1}{T} \sum_{i=0}^{T-1} \mathbb{E}\lVert \nabla P(x_i) \rVert \le O\left( \frac{1}{T^{1/3}} \right) + O\left( \frac{1}{T} \right) + O\left( \frac{1}{T^{2/3}} \right). \qquad \text{(Eq. (28), p. 6)}
$$

> "That is, HCMM-2 outputs an $\varepsilon$-stationary point $x^\star$ after $T = O(\varepsilon^{-3})$ iterations and oracle complexity."（Theorem 2, p. 6）

- **概率模式**：全部为 **期望（expectation）**，无 almost-sure，无 high-probability。
- **迭代点类型**：**平均梯度范数 / best-iterate 型**（ $\frac{1}{T} \sum_{i=0}^{T-1} \mathbb{E}\lVert \nabla P(x_i) \rVert$ ），非 last iterate。
- **迭代点收敛（iterate convergence）**：**否**。
- **下界（lower bound）**：**否**（Abstract 与 Section I-A p. 1 仅引用文献 [19] 已有下界，本文未证明下界）。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendices A–E 与 Remark 1）检索未发现**。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendices A–E 与 Remark 1）检索未发现**。

---

### [50] `JNVA2027.txt` — A Unified Stochastic Approximation Framework for Mean-Square and Almost Sure Convergence with Rates in Multivalued Variational Inequalities

- **Title**: A Unified Stochastic Approximation Framework for Mean-Square and Almost Sure Convergence with Rates in Multivalued Variational Inequalities
- **Authors**: Sixuan Bai, Akhtar A. Khan, Christiane Tammer, Adrian Zălinescu
- **arXiv / DOI / Venue**: *Journal of Nonlinear and Variational Analysis* 11 (2027), No. 1, pp. 45–75；DOI: `https://doi.org/10.23952/jnva.11.2027.1.04`（PDF p. 1 / journal p. 45）
- **Version / Date**: Received 27 March 2026; Accepted 1 October 2026; Published online 10 November 2026（PDF p. 1 / journal p. 45，全文共 31 页，对应期刊页码 pp. 45–75）
- **Related claims tag（仅事实主题重叠）**: C1（投影 Robbins–Monro 型随机逼近迭代，无动量/外梯度/方差缩减）、C2（一致强单调情形的均方与 almost-sure 多项式收敛速率；消逝正则化单调情形无速率）、C3（均方与 almost-sure 迭代点强收敛）

#### 1. 算法的迭代式

在实可分 Hilbert 空间 $H$ 中求解多值变分不等式 (1.1)（PDF p. 2 / j. p. 46）：寻找 $u \in C$ 及 $\eta \in F(u)$ 使得 $\langle \eta, v - u \rangle \ge 0$ 对所有 $v \in C$ 成立；并通过递增子空间 $\{H_n\}$ 、约束集 $C_n \subset H_n$ 与多值映射 $F_n : H_n \Rightarrow H$ 构造离散问题 (1.2)（解记作 $w_n \in C_n$ ）。

**更新公式 Eq. (1.3)**（Section 1, PDF p. 2 / j. p. 46）：

> "Starting from an initial guess $u_1 \in L_H^2(\Omega, \mathcal{A}, \mathbb{P})$ with $u_1(\omega) \in C_1$ for almost every $\omega \in \Omega$ , the sequence $\{u_n\}$ is generated by the update rule"

$$
u_{n+1}(\omega) := Q_n(u_n(\omega) - t_n \eta_n(\omega)), \qquad \text{(Eq. (1.3), PDF p. 2 / j. p. 46)}
$$

其中 $Q_n := P_{C_n} P_{H_n} = P_{C_n}$ ， $\eta_n(\omega) := u_n^*(\omega) + \xi_n(\omega)$ ， $u_n^*(\omega) \in F_n(u_n(\omega))$ 为可测选择， $t_n \gt 0$ 为递减步长。在消逝正则化特例（Theorem 3.4, PDF p. 27 / j. p. 71）中取 $C_n = C$ ， $F_n = S + c_n T$ ， $t_n = t_0 n^{-p}$ ， $c_n = c_0 n^{-k}$ 。

#### 2. 对算子的假设

1. **基本假设 `(T1)`–`(T5)`（Theorem 2.1, PDF p. 8 / j. p. 52）**：

> "(T1) For every $n \in \mathbb{N}$ , the multivalued operator $F_n$ has non-empty, closed, and convex values on $C_n$ , is measurable, and is strongly monotone on $C_n$ . Specifically, there exists a sequence of constants $c_n \gt 0$ such that for all $u, v \in C_n$ and all $u^* \in F_n(u)$ , $v^* \in F_n(v)$ , $\langle u^* - v^*, u - v \rangle \ge c_n \lVert u - v \rVert^2$ ."

> "(T2) There exist constants $\kappa, \ell \ge 0$ such that, for all $n \in \mathbb{N}$ , $\lVert v^* \rVert \le \kappa \lVert v \rVert + \ell$ , for all $v \in C_n$ and $v^* \in F_n(v)$ ."

> "(T3) The sequence of feasible sets is nested, satisfying $C_n \subseteq C_{n+1}$ for all $n \ge 1$ ."

> "(T4) For every $n$, the discretized problem (1.2) admits a solution $w_n \in C_n$ . Furthermore, $\{w_n\}$ converges strongly to a limit $\bar{u} \in H$ : $\lim_{n \to \infty} \lVert w_n - \bar{u} \rVert = 0$ ."（PDF p. 8 / j. p. 52）

2. **收敛速率定理的额外假设（Theorem 2.2, PDF p. 15 / j. p. 59；Theorem 3.2, PDF p. 22 / j. p. 66）**：要求**一致强单调性（persistent strong monotonicity）**，即存在常数 $0 \lt c \le \bar{c}$ 使得对所有 $n \in \mathbb{N}$ 有 $c \le c_n \le \bar{c}$ 。

3. **消逝正则化（vanishing regularization）假设（Lemma 3.1 & Theorem 3.4, PDF pp. 26–27 / j. pp. 70–71）**： $c_n \to 0$ ；在 Theorem 3.4 中设 $C_n = C$ 且 $F_n = S + c_n T$ ，其中 $S : C \Rightarrow H$ 为单调多值算子， $T : C \to H$ 为单值 $\mu$-强单调算子，且 $\sup_n \lVert T(w_n) \rVert \lt +\infty$ 。

#### 3. 对噪声和查询方式的假设

- **假设 `(T6)`（Theorem 2.1, PDF p. 8 / j. p. 52）**：

> "(T6) The stochastic errors $\{\xi_n\}_{n \in \mathbb{N}}$ form a martingale difference sequence in $L_H^2(\Omega, \mathcal{A}, \mathbb{P})$ with respect to the filtration $\{\mathcal{F}_n\}_{n \ge 1}$ defined in Section 1. More precisely, there exists a finite constant $\sigma \gt 0$ such that $\mathbb{E}[\xi_n \mid \mathcal{F}_n] = 0$ and $\mathbb{E}[\lVert \xi_n \rVert^2 \mid \mathcal{F}_n] \le \sigma^2$ a.s."（PDF p. 8 / j. p. 52）

注：Remark 2.3（PDF p. 14 / j. p. 58）指出 Theorem 2.1 的均方收敛（不含速率）可推广到线性增长方差 $\mathbb{E}[\lVert \xi_n \rVert^2 \mid \mathcal{F}_n] \le \sigma_0^2 + \sigma_1^2 \lVert u_n \rVert^2$ 或确定性序列 $\sigma_n^2$ （要求 $t_n \sigma_n^2 / c_n \to 0$ 且 $\sigma_n \lVert w_n - \bar{u} \rVert / c_n \to 0$ ）。

- **是否使用 same-sample**：**否 / 未找到**。每步在 $u_n$ 处进行单次含噪观测 $\eta_n = u_n^* + \xi_n$ 。
- **Batch 是否增长及精确增长速率**：**否 / 未找到**。方差界为固定常数 $\sigma^2$ ，全文无 mini-batch 增长。

#### 4. 主定理的结论句

1. **Theorem 2.1（Mean-Square Convergence，PDF p. 8 / j. p. 52）**：

> "Then the sequence $\{u_n\}$ generated by the stochastic iteration (1.3) is well defined in $L_H^2(\Omega, \mathcal{A}, \mathbb{P})$ and converges in mean square to $\bar{u}$ : $\lim_{n \to \infty} \mathbb{E}[\lVert u_n - \bar{u} \rVert^2] = 0$ ."（PDF p. 8 / j. p. 52）

2. **Theorem 2.2（Mean-Square Rates，需一致强单调 $0 \lt c \le c_n \le \bar{c}$ ；PDF p. 15 / j. p. 59）**：取 $t_n = t_0 n^{-p}$ （ $0 \lt p \le 1$ ）， $\lVert w_n - \bar{u} \rVert \le \tilde{C} n^{-r}$ （ $r \gt 0$ ）：

> "(a) Let $q_a := \min(p, r)$ , and, in the case $p = 1$, assume that $2 c t_0 \gt q_a$ . Then $\limsup_{n \to \infty} n^{q_a} \mathbb{E}[\lVert u_n - \bar{u} \rVert^2] \lt +\infty$ , i.e., $\mathbb{E}[\lVert u_n - \bar{u} \rVert^2] = O(n^{-\min(p, r)})$ . (b) Assume, in addition, that (R3) $\lVert w_{n+1} - w_n \rVert \le \hat{C} n^{-(r+1)}$ for all $n \in \mathbb{N}$ . Let $q_b := \min(p, 2 r)$ , and, in the case $p = 1$, assume that $2 c t_0 \gt q_b$ . Then $\mathbb{E}[\lVert u_n - \bar{u} \rVert^2] = O(n^{-\min(p, 2 r)})$ ."（Theorem 2.2, PDF p. 15 / j. p. 59）

3. **Theorem 2.3（Vanishing Regularization Mean-Square，PDF p. 18 / j. p. 62）**：在 $c_n \to 0$ 与 $\sum t_n c_n = +\infty$ 、 $t_n / c_n \to 0$ 、 $\lVert w_{n-1} - w_n \rVert / (t_n c_n) \to 0$ 下， `"Then the iteration converges to \bar{u} in mean square: \lim_{n \to \infty} \mathbb{E}[\lVert u_n - \bar{u} \rVert^2] = 0."` **无收敛速率**（见 Remark 2.7, PDF p. 20 / j. p. 64）。

4. **Theorem 3.1（Almost Sure Convergence，PDF p. 20 / j. p. 64）**：在 `(T1)`–`(T4)`, `(T6)` 与 `(\tilde{T}_5)` （ $c_n \le \bar{c}$ ， $\sum t_n c_n = +\infty$ ， $\sum t_n^2 \lt +\infty$ ， $\sum t_n \lVert w_n - \bar{u} \rVert \lt +\infty$ ）下， `"Then the sequence {u_n} generated by the stochastic iteration (1.3) converges almost surely to \bar{u}: \mathbb{P}(\lim_{n \to \infty} \lVert u_n - \bar{u} \rVert = 0) = 1."`

5. **Theorem 3.2（Almost Sure Convergence Rates，需一致强单调 $0 \lt c \le c_n \le \bar{c}$ ；PDF p. 22 / j. p. 66）**：

> "Theorem 3.2 (Almost Sure Convergence Rates). Assume that conditions (T1)–(T4) and (T6) hold and that there exist constants $0 \lt c \le \bar{c}$ such that $c \le c_n \le \bar{c}$ for all $n \in \mathbb{N}$ . Let the step size be $t_n = t_0 n^{-p}$ with $t_0 \gt 0$ and $\frac{1}{2} \lt p \le 1$ . (a) Suppose that $\lVert w_n - \bar{u} \rVert \le \tilde{C} n^{-r}$ with $r \gt 1 - p$ , and let $q$ satisfy $0 \lt q \lt \min(2 p - 1, p + r - 1)$ . In the case $p = 1$, assume in addition that $2 c t_0 \gt q$ . Then $\lVert u_n - \bar{u} \rVert^2 = O(n^{-q})$ almost surely. (b) Suppose that $\lVert w_{n+1} - w_n \rVert \le \hat{C} n^{-(r+1)}$ for all $n \in \mathbb{N}$ , with $r \gt 0$, and let $q$ satisfy $0 \lt q \lt \min(2 p - 1, 2 r + 1 - p)$ . In the case $p = 1$, assume in addition that $2 c t_0 \gt q$ . Then $\lVert u_n - \bar{u} \rVert^2 = O(n^{-\min(q, 2 r)})$ almost surely."（Theorem 3.2, PDF p. 22 / j. p. 66）

6. **Theorem 3.3 & Theorem 3.4（Almost Sure Convergence with Vanishing Regularization，PDF p. 24 / j. p. 68 与 PDF p. 27 / j. p. 71）**：在 Theorem 3.4 中 $F_n = S + c_n T$ ， $t_n = t_0 n^{-p}$ ， $c_n = c_0 n^{-k}$ ， $\frac{1}{2} \lt p \lt 1$ ， $0 \lt k \lt 1 - p$ ：

> "then the sequence $\{u_n\}$ converges almost surely to $\bar{u}$ (in the Tikhonov setting, the minimum-norm solution): $\mathbb{P}(\lim_{n \to \infty} \lVert u_n - \bar{u} \rVert = 0) = 1$ (3.18)."（Theorem 3.4, PDF p. 27 / j. p. 71；**无收敛速率**）

- **概率模式**：**期望（mean-square） + almost-sure**（无 high-probability）。
- **迭代点类型**：全部为 **last iterate**（原序列 $u_n$ ）。
- **迭代点收敛（iterate convergence）**：**是**，在实可分 Hilbert 空间中建立均方与 almost-sure **强收敛**至 $\bar{u}$ （Theorems 2.1, 2.3, 3.1, 3.3, 3.4）。但 **almost-sure 速率（Theorem 3.2）仅在一致强单调 $c_n \ge c \gt 0$ 下成立**（且最高阶数满足 $q \lt 2 p - 1 \le 1$ ）；消逝正则化（仅单调 $S$ ）无速率。
- **下界（lower bound）**：**否**。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏非强单调/仅单调算子 a.s. 速率）：**全文（含 Appendix A 与所有 Remarks）检索未发现针对一般（非强）单调算子的 almost-sure 收敛速率**。Theorem 3.2（PDF p. 22 / j. p. 66）明确要求一致强单调 $c \le c_n \le \bar{c}$ 且 $c \gt 0$ ；对消逝正则化情形，Remark 2.7（PDF p. 20 / j. p. 64）逐字声明无速率：

> "Remark 2.7 (Absence of Convergence Rate). Unlike the strongly monotone case, where we derived rates of the form $O(n^{-q})$ in Theorem 2.2, this theorem only establishes asymptotic convergence ($\lim_{n \to \infty} \mathbb{E}[\lVert u_n - \bar{u} \rVert^2] = 0$). To derive a specific rate of convergence for the ill-posed case, one would require additional source conditions (smoothness assumptions on the solution $\bar{u}$) to quantify the behavior of the bias term $\lVert w_n - \bar{u} \rVert$ , which is beyond the scope of this general consistency result."（Remark 2.7, PDF p. 20 / j. p. 64）

- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendix A 与所有 Remarks）检索未发现**（本文本身直接以多值变分不等式为框架）。

---

### [51] `2604.06909.txt` — Mini-Batch Stochastic Krasnosel'skiĭ-Mann Algorithm for Nonexpansive Fixed Point Problems

- **Title**: Mini-Batch Stochastic Krasnosel'skiĭ-Mann Algorithm for Nonexpansive Fixed Point Problems
- **Authors**: Hideaki Iiduka
- **arXiv / DOI / Venue**: `arXiv:2604.06909v1 [math.OC] 8 Apr 2026`（PDF p. 1）
- **Version / Date**: v1，8 Apr 2026（PDF p. 1，全文共 21 页）
- **Related claims tag（仅事实主题重叠）**: C1（Mini-Batch Stochastic Krasnosel'skiĭ-Mann 算法，无动量、无 Halpern anchoring）、C2（期望 best-iterate 残差速率 $O(1/\sqrt{K})$ ）、C3（有限维 $\mathbb{R}^d$ 迭代点 almost-sure 收敛）、C4（增长 mini-batch 条件 $\sum 1/\sqrt{b_k} \lt +\infty$ ）

#### 1. 算法的迭代式

**Algorithm 1: Mini-Batch Stochastic Krasnosel'skiĭ-Mann Algorithm**（Section 1.3 Eq. (3), p. 4；Section 3 Eq. (17) & Algorithm 1, p. 12）：

$$
T_{\xi_k}(x_k) := \frac{1}{b_k} \sum_{i=1}^{b_k} T_{\xi_{k,i}}(x_k), \qquad \text{(Eq. (17), p. 12)}
$$

$$
x_{k+1} := x_k + \alpha_k (T_{\xi_k}(x_k) - x_k) = (1 - \alpha_k) x_k + \alpha_k T_{\xi_k}(x_k), \qquad \text{(Eq. (3), p. 4; Algorithm 1 Line 4, p. 12)}
$$

其中 $\alpha_k \in (0, 1)$ 为步长， $b_k \in \mathbb{N}$ 为第 $k$ 步 batch size， $\xi_k = (\xi_{k,1}, \dots, \xi_{k,b_k})^\top$ 。（Section 4, p. 20 明确将 Halpern 变体留作 future work。）

#### 2. 对算子的假设

- **Problem 2.1 & Assumption 2.1（Section 2.1, p. 6）**：

> "Problem 2.1 Let $n \in \mathbb{N}$ and $T_i : \mathbb{R}^d \to \mathbb{R}^d$ ($i \in [n]$). Furthermore, let $\xi$ be a random variable taking values in $[n]$. A stochastic mapping $T_\xi : \mathbb{R}^d \to \mathbb{R}^d$ is randomly chosen in $\{T_i\}_{i=1}^{n}$ and a mapping $T : \mathbb{R}^d \to \mathbb{R}^d$ is defined for all $x \in \mathbb{R}^d$ by $T(x) := \mathbb{E}_\xi[T_\xi(x)]$ (5), where $\xi$ is independent of $x$. Here, we would like to find a fixed point $x^\star$ of $T$, i.e., $x^\star = T(x^\star) = \mathbb{E}_\xi[T_\xi(x^\star)]$ ."（Problem 2.1, p. 6）

> "Assumption 2.1 Let $n$ and $T$ be as in Problem 2.1. (A1) [Nonexpansivity] $T_i$ ($i \in [n]$) is nonexpansive, i.e., $\lVert T_i(x) - T_i(y) \rVert \le \lVert x - y \rVert$ ($x, y \in \mathbb{R}^d$);"（Assumption 2.1(A1), p. 6；定理证明中隐含 $\mathrm{Fix}(T) \neq \emptyset$ ）

- **零点问题具体特例（Example 2.1(ii), pp. 6–7）**：仅针对 $\gamma_i$-inverse-strongly monotone（即 $\gamma_i$-cocoercive）算子族 $A_i : \mathbb{R}^d \to \mathbb{R}^d$ 且满足公共零点非空 $\bigcap_{i=1}^{n} A_i^{-1}(0) \neq \emptyset$ ，取 $\beta \in (0, 2 \gamma]$ （ $\gamma := \min_i \gamma_i$ ）， $T_i = \mathrm{Id} - \beta A_i$ （Eq. (7), p. 7）。

#### 3. 对噪声和查询方式的假设

- **Assumption 2.1(A2)（p. 6）**：

> "(A2) [Boundedness of variance of stochastic mapping] There exists $\sigma \ge 0$ such that, for all $x \in \mathbb{R}^d$ , $\mathbb{V}_\xi[T_\xi(x)] := \mathbb{E}_\xi[\lVert T_\xi(x) - \mathbb{E}_\xi[T_\xi(x)] \rVert^2] \le \sigma^2$ , where $\xi$ is independent of $x$."（Assumption 2.1(A2), p. 6）

- **抽样方式（Section 2.2, p. 9；Section 3, p. 12）**：每步有放回独立同分布抽取 $b_k$ 个样本 $\xi_{k,1}, \dots, \xi_{k,b_k}$ ，且 $\xi_k$ 与 $x_k$ 独立。
- **是否使用 same-sample**：**否**。每步在当前点 $x_k$ 对 $b_k$ 个 i.i.d. 样本求平均，全文未发现 same-sample 两点查询。
- **Batch 是否增长及精确增长速率**：**是**。Theorem 3.1 与 Theorem 3.2 均要求递增 batch size 条件（Eq. (4), p. 4；Eq. (20), p. 15）：

$$
\sum_{k=0}^{+\infty} \frac{1}{\sqrt{b_k}} \lt +\infty. \qquad \text{(Eq. (4), p. 4; Eq. (20), p. 15)}
$$

具体例子见 Eq. (25)（pp. 16–17）：

> "[Polynomial increasing batch size] $b_k = (a k + b_0)^c$ , or [Exponential increasing batch size] $b_k = b_0 \delta^k$ , (25) where $a \gt 0, c \gt 1$, and $\delta \gt 1$, satisfies $\sum_{k=0}^{+\infty} 1 / \sqrt{b_k} \lt +\infty$ "（pp. 16–17；事实注记：原文 p. 17 印刷条件为 $c \gt 1$ ，而级数 $\sum_{k=0}^{\infty} (a k + b_0)^{-c/2} \lt +\infty$ 实际需 $c \gt 2$ ）

#### 4. 主定理的结论句

1. **Theorem 3.1（Almost-Sure Iterate Convergence，p. 15）**：

> "Theorem 3.1 Under Assumption 2.1, the sequence $(x_k)$ generated by Algorithm 1 with $(\alpha_k)$ and $(b_k)$ satisfying $\sum_{k=0}^{+\infty} \alpha_k (1 - \alpha_k) = +\infty$ and $\sum_{k=0}^{+\infty} \frac{1}{\sqrt{b_k}} \lt +\infty$ (20) converges almost surely to a fixed point of $T$."（Theorem 3.1, p. 15）

2. **Theorem 3.2（Expectation Convergence Rate，p. 17）**：

> "Theorem 3.2 Under Assumption 2.1 and (20), the sequence $(x_k)$ generated by Algorithm 1 satisfies that, for all $K \in \mathbb{N}$ ,"

$$
\min_{k \in [0 : K-1]} \mathbb{E}[\lVert x_k - T(x_k) \rVert] = O\left( \frac{1}{\sqrt{\sum_{k=0}^{K-1} \alpha_k (1 - \alpha_k)}} \right) \le \frac{\sqrt{\lVert x_0 - x^\star \rVert^2 + \sigma^2 \sum_{k=0}^{+\infty} \frac{\alpha_k}{b_k}}}{\sqrt{\sum_{k=0}^{K-1} \alpha_k (1 - \alpha_k)}}. \qquad \text{(Theorem 3.2, p. 17)}
$$

取常步长 $\alpha_k = \alpha \in (0, 1)$ 与递增 batch (25) 得具体速率 Eq. (27)（Section 3.2.1, p. 18）：

$$
\min_{k \in [0 : K-1]} \mathbb{E}[\lVert x_k - T(x_k) \rVert] = O\left( \frac{1}{\sqrt{K}} \right) \le \sqrt{\frac{\lVert x_0 - x^\star \rVert^2 + \sigma^2 \alpha B}{\alpha(1 - \alpha) K}}. \qquad \text{(Eq. (27), p. 18)}
$$

- **概率模式**：收敛速率为 **期望（expectation）**（Theorem 3.2），无 almost-sure 速率，无 high-probability 界；迭代点收敛为 **almost-sure**（Theorem 3.1）。
- **迭代点类型**：速率结果为 **best iterate**（ $\min_{k \in [0 : K-1]} \mathbb{E}[\lVert x_k - T(x_k) \rVert]$ ），非 last iterate。
- **迭代点收敛（iterate convergence）**：**是**，在有限维空间 $\mathbb{R}^d$ 中证明 $(x_k)$ almost surely 收敛到 $T$ 的一个不动点（Theorem 3.1, pp. 15–16）。
- **下界（lower bound）**：**否**。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（本文无附录、无 Remark）检索未发现**。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**命中**。Section 1.1（p. 1）原文逐字如下：

> "In particular, the nonexpansive fixed point problem is generally one of finding the fixed points of a nonexpansive mapping, and it includes significant problems, such as convex feasibility problems, monotone variational inequality problems, and convex minimization problems."（Section 1.1, p. 1）

事实注记：正文的具体算子应用（Example 2.1(ii), p. 7 及 Section 3.3, p. 19）仅覆盖每个分量 $A_i$ 为 $\gamma_i$-inverse-strongly monotone（cocoercive）且公共零点 $\bigcap_{i=1}^{n} A_i^{-1}(0) \neq \emptyset$ 的零点问题（速率仍为 best-iterate 期望 $O(1/\sqrt{K})$ ），未对一般非 cocoercive 单调变分不等式给出随机实现或证明。

---

### [52] `2402.05071.txt` — Revisiting Inexact Fixed-Point Iterations for Min-Max Problems: Stochasticity and Structured Nonconvexity

- **Title**: Revisiting Inexact Fixed-Point Iterations for Min-Max Problems: Stochasticity and Structured Nonconvexity
- **Authors**: Ahmet Alacaoglu, Donghwan Kim, Stephen J. Wright
- **arXiv / DOI / Venue**: `arXiv:2402.05071v3 [math.OC] 26 Sep 2026`（PDF p. 1；初版发表于 ICML 2024, PMLR 235:840–878，见本文及 Ito 2026 参考文献）
- **Version / Date**: v3，26 Sep 2026（PDF p. 1，全文共 44 页）
- **Related claims tag（仅事实主题重叠）**: C1（双循环随机非精确 Halpern 迭代与 MLMC-FBF 非精确 KM 迭代）、C2（cohypomonotone / 含 monotone 特例 $\rho = 0$ 的 last-iterate 期望残差速率 $O(k^{-2})$ 与 $\tilde{O}(\varepsilon^{-4})$ SFO 复杂度；weak MVI 的随机均匀选取迭代期望复杂度 $\tilde{O}(\varepsilon^{-4})$ ）、C4（单点无偏有界方差 oracle，不使用 same-sample 与 MS-Lipschitz；内层随机 FBF 步数随外层 $k$ 增长）

#### 1. 算法的迭代式

问题 (1.2)（Section 1, p. 1）：寻找 $x^\star \in \mathbb{R}^d$ 使得 $0 \in F(x^\star) + G(x^\star)$ 。

1. **Stochastic Inexact Halpern Iteration（Cohypomonotone 情形，双循环：Algorithm 4 + 内层 Algorithm 5）**（Section 4.1 Eq. (4.1), p. 11；Appendix C.1 Algorithms 4–5, pp. 31–32）：

外层 Algorithm 4（p. 31），输入 $\beta_k = \frac{1}{k+2}$ ， $\alpha = 1 - \frac{\rho}{\eta}$ ：

$$
\tilde{J}_{\eta(F+G)}(x_k) = \mathrm{FBF}(x_k, N_k, \eta G, \mathrm{Id} + \eta \tilde{F}, 1 + \eta L), \qquad N_k = \left\lceil \frac{1734 (k + 2)^3 \log^2(k + 2)}{(1 - \eta L)^2} \right\rceil
$$

$$
x_{k+1} = \beta_k x_0 + (1 - \beta_k)((1 - \alpha) x_k + \alpha \tilde{J}_{\eta(F+G)}(x_k)). \qquad \text{(Algorithm 4, p. 31)}
$$

内层 Algorithm 5（Stochastic FBF，p. 32），输入 $\tau_t = \frac{2}{(t + 1) \mu + 6 L_B}$ ， $\tilde{B}(\cdot) = \tilde{B}_{\mathrm{in}}(\cdot) - z_0$ ：

$$
z_{t+1/2} = J_{\tau_t A}(z_t - \tau_t \tilde{B}(z_t)), \qquad z_{t+1} = z_{t+1/2} + \tau_t \tilde{B}(z_t) - \tau_t \tilde{B}(z_{t+1/2}). \qquad \text{(Algorithm 5, p. 32)}
$$

2. **Stochastic Inexact KM + MLMC-FBF（Weak MVI 情形，双循环：Algorithm 6 + Estimator 4.4 / Algorithm 7）**（Section 4.2, pp. 11–12；Appendix C.3 Algorithms 6–7, p. 36）：

外层 Algorithm 6（p. 36）， $\alpha = 1 - \frac{\rho}{\eta}$ ， $\alpha_k = \frac{\alpha}{\sqrt{k + 2} \log(k + 3)}$ ：对 $m = 1, \dots, M_k$ 独立调用 $\tilde{J}_{\eta(F+G)}^{(m)}(x_k) = \mathrm{MLMC\text{-}FBF}(x_k, N_k, \eta G, \mathrm{Id} + \eta \tilde{F}, 1 + \eta L)$ （其中抽取 $I \sim \mathrm{Geom}(1/2)$ ， $y^i = \mathrm{FBF}(x_k, 2^i, \dots)$ ，若 $2^I \le N_k$ 输出 $y^0 + 2^I (y^I - y^{I-1})$ 否则输出 $y^0$ ），取平均 $\tilde{J}_{\eta(F+G)}(x_k) = \frac{1}{M_k} \sum_{i=1}^{M_k} \tilde{J}_{\eta(F+G)}^{(i)}(x_k)$ ，并更新：

$$
x_{k+1} = (1 - \alpha_k) x_k + \alpha_k \tilde{J}_{\eta(F+G)}(x_k), \qquad \text{(Algorithm 6, p. 36)}
$$

其中（Corollary 4.5, p. 12；Algorithm 6, p. 36；Corollary C.10, p. 39）：

$$
N_k = \left\lceil \frac{96 (1 - \eta L)^{-2}}{\min\{\frac{\alpha_k}{120 \alpha (k + 1)}, \frac{1}{120}\}} \right\rceil, \qquad M_k = \left\lceil \frac{672 \times 120 (\log_2 N_k)}{(1 - \eta L)^2} \right\rceil.
$$

（另：Sections 2–3 pp. 5, 9 给出了确定性版本 Algorithms 1–3。）

#### 2. 对算子的假设

Section 1.1（p. 4）：

- **Assumption 1（p. 4）**：

> "Assumption 1. The operator $F : \mathbb{R}^d \to \mathbb{R}^d$ is $L$-Lipschitz and $G : \mathbb{R}^d \Rightarrow \mathbb{R}^d$ is maximally monotone. The solution set for the problem (1.2) is nonempty."（Assumption 1, p. 4）

- **Assumption 2（p. 4，用于 Sections 2 与 4.1）**：

> "Assumption 2. The operator $F + G$ is maximally $\rho$-cohypomonotone (see (1.3) for the definition)."（Assumption 2, p. 4；Eq. (1.3) p. 2： $\langle u - v, x - y \rangle \ge -\rho \lVert u - v \rVert^2$ 对所有 $(x, u), (y, v) \in \mathrm{gra}(F + G)$ ；要求 $\rho \lt \eta \lt 1 / L$ ，其中 $\rho = 0$ 覆盖标准单调 / 凸-凹情形，见 p. 2 与 Remark 4.2, p. 11）

- **Assumption 3（p. 4，用于 Sections 3 与 4.2）**：

> "Assumption 3. There exists a nonempty subset of solutions of (1.2) whose elements satisfy (1.4)."（Assumption 3, p. 4；Eq. (1.4) p. 2 为 $\rho$-weakly MVI： $\langle u, x - x^\star \rangle \ge -\rho \lVert u \rVert^2$ 对所有 $(x, u) \in \mathrm{gra}(F + G)$ ；要求 $\rho \lt \eta \lt 1 / L$ ）

#### 3. 对噪声和查询方式的假设

- **Assumption 4（Section 4, p. 10）**：

> "Assumption 4. The stochastic first-order oracle (SFO) $\tilde{F} : \mathbb{R}^d \to \mathbb{R}^d$ satisfies $F(x) = \mathbb{E}[\tilde{F}(x)]$ and $\mathbb{E}\lVert \tilde{F}(x) - F(x) \rVert^2 \le \sigma^2$ ."（Assumption 4, p. 10）

- **是否使用 same-sample**：**否**。Table 2（p. 31）明确标注本工作（Theorem C.11 与 Corollary C.5）的 Oracle access 为 `"Single"` ；Remark 4.3（p. 11）明确指出本文不使用 same-sample 两点查询（ $F_\xi(x_k), F_\xi(x_{k-1})$ ）且不假设 mean-square Lipschitz（MS-Lipschitz）条件：

> "This work also needs to query the operator for the same seed for two different points: $F_\xi(x_k), F_\xi(x_{k-1})$ . These two assumptions define a different template. ... compared to our standard stochastic approximation setting in Assumption 4"（Remark 4.3, p. 11）

- **Batch 是否增长及精确增长速率**：**无外层 mini-batch 增长，但为双循环算法，内层子问题调用次数随外层迭代 $k$ 增长**：
  - Cohypomonotone 情形（Algorithm 4, p. 31；Theorem C.4, p. 34）：第 $k$ 步外层调用 $N_k = \lceil \frac{1734 (k + 2)^3 \log^2(k + 2)}{(1 - \eta L)^2} \rceil = \tilde{O}(k^3)$ 步内层随机 FBF，每步内层消耗 2 次 SFO，因此第 $k$ 步外层消耗最多 $2 N_k = \tilde{O}(k^3)$ 次 SFO（Eq. (C.9), p. 34）。
  - Weak MVI 情形（Algorithm 6, p. 36；Theorem C.11, p. 40）：外层调用 $M_k = O(\log N_k) = O(\log k)$ 次独立 MLMC-FBF（截断水平 $N_k = \Theta(k^{3/2} \log k)$ ），单步外层的**期望** SFO 调用次数为 $O(\log^2(k + 2))$ （Theorem C.11, p. 40）。

#### 4. 主定理的结论句

（确定性主定理为 Theorem 2.1 / Corollary 2.2 p. 6 与 Theorem 3.1 / Corollary 3.2 p. 10；随机情形主定理如下。）

1. **Corollary 4.1（p. 11）与完整版 Theorem C.4 / Corollary C.5（pp. 34–35）（Cohypomonotone，Algorithm 4）**：

> "Corollary 4.1. Let Assumptions 1, 2 and 4 hold. Let $\eta \lt \frac{1}{L}$ in Alg. 1, $\rho \lt \eta$ and use (4.1) for computing $\tilde{J}_{\eta(F+G)}$ (see Alg. 4). Then we have for $k \ge 1$ that $\eta^{-2} \mathbb{E}\lVert x_k - J_{\eta(F+G)}(x_k) \rVert^2 = O(k^{-2})$ . For any $\varepsilon \gt 0$, we have $\eta^{-1} \mathbb{E}\lVert (\mathrm{Id} - J_{\eta(F+G)})(x_K) \rVert \le \varepsilon$ for the last iterate, with SFO complexity $\tilde{O}(\varepsilon^{-4})$ ."（Corollary 4.1, p. 11）

完整显式常数为 Theorem C.4（p. 34）与 Corollary C.5（p. 35）：

$$
\frac{1}{\eta^2} \mathbb{E}\lVert x_k - J_{\eta(F+G)}(x_k) \rVert^2 \le \frac{36(\lVert x_0 - x^\star \rVert^2 + \sigma^2)}{(\eta - \rho)^2 k^2} \qquad \forall k \ge 1, \qquad \text{(Theorem C.4, p. 34)}
$$

> "Corollary C.5. Let Assumptions 1 and 2 hold [及 Assumption 4]. Let $\eta \lt \frac{1}{L}$ in Algorithm 4 and $\rho \lt \eta$ . For any $\varepsilon \gt 0$, we have that $\mathbb{E}[\eta^{-1} \lVert x_k - J_{\eta(F+G)}(x_k) \rVert] \le \varepsilon$ with stochastic first-order oracle complexity $\tilde{O}\left(\frac{\lVert x_0 - x^\star \rVert^4 + \sigma^4}{(\eta - \rho)^4 (1 - \eta L)^2 \varepsilon^4}\right)$ ."（Corollary C.5, p. 35；Remark C.7 p. 35 指出若参数依赖 $\varepsilon$ 与 $\sigma^2$ 则复杂度为 $\tilde{O}\left(\frac{\lVert x_0 - x^\star \rVert^2 \sigma^2}{(\eta - \rho)^2 (1 - \eta L)^2 \varepsilon^4}\right)$ ）

2. **Corollary 4.5（p. 12）与完整版 Theorem C.11（p. 40）（Weak MVI，Algorithm 6）**：

> "Corollary 4.5. Let Assumptions 1, 3 and 4 hold. In Algorithm 3, set $\eta \lt \frac{1}{L}$ , $\alpha_k \equiv \frac{\alpha}{\sqrt{k + 2} \log(k + 3)}$ , suppose that $\rho \lt \eta$ and use Estimator 4.4 for computing $\tilde{J}_{\eta(F+G)}$ (see Algorithm 6) ... For any $\varepsilon \gt 0$, we have that $\eta^{-1} \mathbb{E}\lVert (\mathrm{Id} - J_{\eta(F+G)})(x^{\mathrm{out}}) \rVert \le \varepsilon$ , with expected SFO complexity $\tilde{O}(\varepsilon^{-4})$ where $x^{\mathrm{out}}$ is selected uniformly at random from $\{x_0, \dots, x_{K-1}\}$ ."（Corollary 4.5, p. 12）

完整显式界为 Theorem C.11（p. 40）：

$$
\mathbb{E}_{x^{\mathrm{out}} \sim \mathrm{Unif}\{x_0, \dots, x_{K-1}\}} \left[ \mathbb{E}\lVert (\mathrm{Id} - J_{\eta(F+G)})(x^{\mathrm{out}}) \rVert^2 \right] \le \frac{64(\lVert x_0 - x^\star \rVert^2 + \alpha^2 \sigma^2) \log(K + 3)}{\alpha^2 \sqrt{K}}. \qquad \text{(Theorem C.11, p. 40)}
$$

- **概率模式**：随机情形全部为 **期望（expectation）**，无 almost-sure 速率，无 high-probability 界。
- **迭代点类型**：Cohypomonotone（Algorithm 4）为 **last iterate**；Weak MVI（Algorithm 6）为 **均匀随机选取迭代点** $x^{\mathrm{out}} \sim \mathrm{Unif}\{x_0, \dots, x_{K-1}\}$ （确定性 Weak MVI 为 best iterate，Remark 3.3 p. 10）。
- **迭代点收敛（iterate convergence）**：**否**（仅控制 fixed-point / resolvent residual 期望，未证明序列 $(x_k)$ 收敛至某个解）。
- **下界（lower bound）**：**否**（正文仅引用文献下界，未证明下界）。

#### 危险情形核查

- **危险情形 (a)**（附录/Remark 隐藏单调算子 a.s. 速率）：**全文（含 Appendices A–D 与所有 Remark）检索未发现**。
- **危险情形 (b)**（声称凸优化/不动点结果直接推广到单调方程/包含）：**全文（含 Appendices A–D 与所有 Remark）检索未发现**（本文本身直接处理 $0 \in F(x^\star) + G(x^\star)$ ）。

---

## 三、推荐入库 Zotero 清单（未执行入库）

以下仅列出本轮新检索发现、经核对**尚未存在于 Zotero `1_BOT_accelerate_problem` 相关子集合**、且与项目主线（C1–C5）高度相关的高价值条目，供后续手工决定是否入库：

1. **Tran-Dinh & Nguyen-Trung (2026)** — *Unbiased and Biased Variance-Reduced Forward-Reflected-Backward Splitting Methods for Stochastic Composite Inclusions* (`arXiv:2603.15576v2`)：单调/weak-Minty 复合包含上的常步长 VR-FRBS（含 HSGD/STORM 变体），给出平均期望界与 a.s. 迭代点收敛。
2. **Ji, Lan & Zhu (2026)** — *Computation of Strong Solutions to Stochastic Variational Inequalities* (`arXiv:2609.04188v2`)：累积正则化 + SOE 求解约束 SVI 的期望与高概率强残差复杂度。
3. **Alacaoglu & Kim (ICML 2026)** — *Solving Stochastic Variational Inequalities without the Bounded Variance Assumption* (`arXiv:2602.05531v1`)：单循环 Halpern + FBF + STORM（Algorithm 4），BG 方差与 MSS 条件。
4. **Alacaoglu, Malitsky & Wright (SIMODS 2026)** — *Towards Weaker Variance Assumptions for Stochastic Optimization* (`arXiv:2504.09951v3`)：单循环 Halpern + EG + STORM（eq. (4.19)）及 Remark 4.7 的 VI 推广说明。
5. **Sohrabi et al. (ICML 2026)** — *Accelerated and Stable Convergence with Anchored Generalized Optimistic Method* (`arXiv:2606.21528v2`)：锚定广义乐观方法 GOMA 与单次调用随机 last-iterate $O(k^{-1/4})$。
6. **Zheng, Li & So (2026)** — *Last-Iterate Convergence of Single-Loop Stochastic Methods for Convex-Concave Minimax Optimization* (`arXiv:2607.11056v1`)：单循环扰动 PS-EG / PS-OGDA 的 fixed-horizon 与 anytime last-iterate 期望率。
7. **Ito et al. (ICML 2026)** — *Last-Iterate Convergence of Regularized Gradient Methods for Stochastic Monotone Variational Inequalities* (PMLR 306, 2026)：单次调用正则化 RG / ROG 的 anytime 与 fixed-horizon last-iterate 期望率。
8. **Yoon & Loizou (2026)** — *On Same-Sample and Independent-Sample Stochastic Extragradient for Monotone Variational Inequalities* (`arXiv:2608.06182v1`)：same-sample 与 independent-sample SEG 的 a.s. 收敛与发散分离定理。
9. **Alcala, Chow & Sunkula (2025)** — *Stochastic Moving Anchor Algorithms and a Popov's Scheme with Moving Anchor for Solving Variational Inequalities* (`arXiv:2506.07290v1`)：移动锚定随机 EAG-V（需 $O(k^{-4})$ 方差衰减）与移动锚定 Popov 讨论。
10. **Qihao Zhou (2026)** — *Optimal Oracle Complexity for Finite-Sum Monotone Inclusions* (`arXiv:2610.05038v1`)：有限和单调包含的匹配上下界 $\Theta(n + \sqrt{n}LR/\varepsilon)$。
11. **Jongmin Lee (2026)** — *Optimal Oracle Complexity of Dual Halpern Iteration in Normed Spaces* (`arXiv:2610.26484v1`)：赋范空间随机 Dual Halpern 与非均匀 mini-batch。
12. **Kaya, Fazla, Sahin & Hashemi (2026)** — *A Banach-Space Theory of Markovian Halpern Iteration for Non-Expansive Maps* (`arXiv:2608.15966v2`; ICLR 2027 `yDXgQtI0tf`)：Markovian PAGE-Halpern 的 Hilbert 与 Banach 空间复杂度。
13. **Diakonikolas, Guzmán & Martínez-Rubio (2026)** — *Oracle Complexity of Stochastic Fixed-Point Equations with Nonexpansive Maps* (`arXiv:2609.09524v1`)：高概率递归锚定与 $\ell_\infty$ 随机下界 $\Omega(D/\varepsilon + D\sigma_\infty^2/\varepsilon^3)$。
14. **Ou, Paudice & Wang (2026)** — *Nearly Tight Almost Sure Convergence Rates for the Last iterate of SGD* (`arXiv:2611.24151v1`)：投影 SGD 的 almost-sure last-iterate 下界方法论参考。
15. **Choudhary, Fadili & Kungurtsev (2026)** — *Inexact and Stochastic Gradient Optimization Algorithms with Inertia and Hessian Driven Damping* (`arXiv:2509.19561v2`)：Attouch–Fadili–Kungurtsev (JOTA 2026) 同组后续，惯性 + Hessian 阻尼的 a.s. $o(1/k^2)$ 与递增批次条件。
16. **Yu, Chen & Feng (2026)** — *Variance-Reduced Stochastic Hessian-Driven Nesterov Acceleration with Adam-Style Preconditioning* (`arXiv:2611.11277v1`)：STORM + Hessian-driven Nesterov（凸极小化，期望速率）。
17. **Tran-Dinh & Luo (2025)** — *Randomized Block-Coordinate Optimistic Gradient Algorithms for Root-Finding Problems* (`arXiv:2301.03113v5`, MOR)：块坐标 ARCOG / AcFedDR 的 a.s. $o(1/k^2)$ 速率与 Remark 5 / Theorem 4。
18. **Gibali, Ogwo & Shehu (2026)** — *Double Inertial Stochastic Relaxed Forward-Backward-Forward Algorithm* (`DOI:10.69829/oper-026-0303-ta04`)：双惯性随机 FBF 在可和惯性系数与增长批次下的 a.s. 弱收敛。
19. **Alacaoglu, Kim & Wright (2026)** — *Revisiting Inexact Fixed-Point Iterations for Min-Max Problems* (`arXiv:2402.05071v3`, ICML 2024)：双循环非精确 Halpern / MLMC-FBF 期望复杂度。
20. **Pischke & Powell (2026)** — *Asymptotic Regularity of a Generalised Stochastic Halpern Scheme* (`arXiv:2411.04845v3`, JOTA 2026)：非扩张算子随机 Halpern-Mann 尾概率定量 a.s. 速率及 Section 5.2 单调包含展望。
21. **Tyurin et al. (2026)** — *LongTails: Automated Research in Optimization* (`arXiv:2611.13872v1`)：Table 75 报告 batched inertial regularized extragradient 求解随机单调根问题的期望复杂度 $O(1 + LR/\varepsilon + \sigma^2 \ell^2/\varepsilon^2)$。
22. **Cortild, Cartis & Peypouquet (2026)** — *Stochastic Krasnoselskii-Mann Iterations: Convergence without Uniformly Bounded Variance* (`arXiv:2604.22581v3`)：无一致有界方差下 SKM 的期望 last-iterate 速率与 Hilbert 空间 a.s. 弱收敛。
23. **Tamizholi, Chandak & Singh (2026)** — *Optimal Last-Iterate Bounds for Nonexpansive Stochastic Approximation* (`arXiv:2611.13846v1`)：三种噪声条件下非扩张 SA 的最优期望 last-iterate 界与发散反例。
24. **Boţ & Schindler (2025)** — *On a Stochastic Differential Equation with Correction Term Governed by a Monotone and Lipschitz Continuous Operator* (`arXiv:2404.17986v1`, EECT 2025) 与 **Schindler (2026)** (`arXiv:2512.15392v2`)、**Boţ, Domínguez Corella & Lê (2026)** (`arXiv:2611.14078v1`)：Boţ 组近期连续时间与 Wasserstein 流对照文献。
25. **Chakraborty et al. (2026)** (`arXiv:2611.29407v1`, ICLR 2027 `jpvGkZB40s`)、**Oikonomidis et al. (2026)** (`arXiv:2611.27771v1`, ICLR 2027 `9euH4aDEsO`)、**Combettes & Madariaga (2026)** (`arXiv:2512.03023v3`)、**Vankov, Nedić & Sankar (2025)** (`arXiv:2410.12334v2`)：近期 SVI/MI 随机外梯度与抽象随机分裂算法补充。

---

## 四、三种危险情形检索结果

以下三条均基于本轮 52 篇全文（含全部正文、Remark 与附录）、13 篇已知种子文献版本/引用复核，以及 Boţ 组与 Tran-Dinh 组官方主页/arXiv/OpenAlex 检索结果，仅作客观事实陈述。

### 危险情形 1：附录或 Remark 里顺带给出 monotone 情形的 almost-sure 速率（标题和摘要未提）

- **检索结果**：在 52 篇本轮全文（含全部附录与 Remark）中，**未发现**在附录或 Remark 里针对「带加性随机噪声的单调方程/单调包含」隐含给出 almost-sure 收敛速率的条目。逐篇核查中需特别标注的边界客观事实如下：
  1. **`arXiv:2301.03113v5`（Tran-Dinh & Luo, MOR）**：无加性随机算子噪声（随机性仅来自块坐标抽样）。其 `Theorem 2(iii)`（p. 13）与附录 `Lemma 7`（eq. (71), pp. 32–33）在 $\bar{\beta}$-co-coercive `Assumption 2` 下给出 `ARCOG` 的 last-iterate $\lim_{k\to\infty} k^2 \lVert G x^k \rVert^2 = 0$ a.s.；`Remark 5`（p. 17）与 `Theorem 4` 证明（p. 21）将极大单调有限和包含 `(FNI)` 经精确 resolvent 构造为 $\beta$-co-coercive 的 DRS 算子 $V_\beta$ 并调用 `Theorem 2`（`Theorem 4` 正文仅显式印出期望 $o(1/k^2)$ 与 a.s. 迭代点收敛）。
  2. **`arXiv:2606.21528v2`（Sohrabi et al., GOMA, ICML 2026）**：正文 p. 2 与 p. 5 出现的 `"almost sure last-iterate convergence"` 均为引用 Hsieh et al. (2020) 双时间尺度 SEG 处理仿射问题的背景句，本文自身定理（Theorem 4, pp. 7, 29）仅为期望界。
  3. **`JNVA 2027`（Bai–Khan–Tammer–Zălinescu, `DOI:10.23952/jnva.11.2027.1.04`）**：正文 `Theorem 3.2`（PDF p. 22 / j. p. 66）给出的 a.s. 多项式速率严格要求一致强单调 $c_n \ge c \gt 0$ ；对消逝正则化单调情形，`Remark 2.7`（PDF p. 20 / j. p. 64）明确声明无收敛速率。
  4. **`arXiv:2411.04845v3`（Pischke & Powell, JOTA 2026）**：正文 `Theorems 4.4–4.12`（pp. 22–25）给出的定量尾概率型 a.s. 速率对象为非扩张算子（且 Example 5.1 需 $k_n = (n+1)^4$ ），附录仅含正文定理证明。
  5. **`arXiv:2404.17986v1`（Boţ & Schindler, EECT 2025）**：连续时间 `Theorem 2.4`（p. 8）与 `Remark 3.3`（p. 18）仅给渐近 $\lim_{t\to+\infty}\lVert M(X(t)) \rVert = 0$ a.s.（无 a.s. 速率），离散时间 Section 4 仅含期望遍历上界。
  6. **`arXiv:2611.13872v1`（Tyurin et al., LongTails）**：PDF 多处出现的 `almost surely` 均指确定性算法在 Lean 4 概率接口下的平凡路径成立（pp. 3–4, 32, 61, 98–99, 112）；其随机单调表格（Tables 20, 62, 63, 75）均为期望或高概率有限预算复杂度。
  7. 其余 46 篇全文的附录与 Remark 均未见针对单调情形的隐藏 a.s. 速率。

### 危险情形 2：凸极小化或 fixed-point 论文声称结果可直接推广到 monotone 方程/包含

- **检索结果**：在全部 52 篇全文（含全部 Remark 与附录）中，共检索到 **6 处**与该情形直接相关的原文陈述（均已逐字摘录如下，注明各自附带的前提条件或限制）：
  1. **`arXiv:2512.13547v1`（Nguyen-Trung & Tran-Dinh, AFP）`Remark 4`（p. 18）**：原文写明可将 `(AFP)` 推广至广义方程 $0 \in G x^\star + T x^\star$ （$T$ 为 $\rho$-co-hypomonotone），但明确限定 `"where G is defined as in (CE)"`（即满足 Assumption 1 的 co-coercive 算子，经 FBS/BFS 等价改写为不动点问题）。
  2. **`arXiv:2301.03113v5`（Tran-Dinh & Luo, MOR）`Section 2.3`（p. 6）、`Remark 4`（p. 16）与 `Remark 5`（p. 17）**：原文写明非扩张不动点 $x^\star = F x^\star$ 等价于 $1/2$-co-coercive 方程，且极大单调 `(FNI)` 经精确 resolvent DRS 算子 $V_\beta$ 等价化为 $\beta$-co-coercive 方程后套用 `ARCOG` 是 `"straightforward"`（无加性随机噪声）；同时 `Section 1`（p. 3）亦明确声明一般单调 Lipschitz 情形无法直接照搬优化的前向/不动点块坐标方法。
  3. **`arXiv:2504.09951v3`（Alacaoglu, Malitsky & Wright, SIMODS 2026）`Remark 4.7`（p. 16）**：针对凸-凹极小极大单循环 Halpern + EG + STORM 算法的随机迭代期望复杂度 $O(\varepsilon^{-4})$（Theorem 4.6），原文写明 `"Our results can also be extended in a straightforward way to solve variational inequalities."`（不涉及 a.s. 速率或 last iterate）。
  4. **`arXiv:2411.04845v3`（Pischke & Powell, JOTA 2026）`Section 5.2`（p. 28）**：原文写明非扩张算子随机 Halpern-Mann 方案 `(sHM)` `"immediately leads to new algorithms which solve problems that can be formulated in terms of fixed points of nonexpansive mappings. Two immediate examples here are monotone inclusion problems ... and splitting methods"`；同节 p. 25 标明该节仅为 `"an extended sketch"`，正文与附录未对单调包含给出具体算子/噪声构造或定理证明。
  5. **`arXiv:2604.06909v1`（Iiduka, Mini-Batch SKM）`Section 1.1`（p. 1）**：原文写明 `"the nonexpansive fixed point problem ... includes significant problems, such as convex feasibility problems, monotone variational inequality problems, and convex minimization problems"`；正文具体实现（Example 2.1(ii), p. 7；Section 3.3, p. 19）仅针对各分量 $\gamma_i$-inverse-strongly monotone（cocoercive）且具公共零点的算子族给出期望 best-iterate $O(1/\sqrt{K})$ 界。
  6. **`arXiv:2609.31303v1`（Wei Biao Wu, GMC for Stochastic Nesterov）`Section 2`（p. 8）**：原文写明其常步长常动量 Nesterov 的 GMC 论证仅依赖强单调性与随机 $L^p$ Lipschitz 性而不依赖梯度结构，`"therefore also apply to the same unconstrained extrapolated stochastic monotone-operator recursion"`（但严格限定在 **mean strong monotonicity $\mu \gt 0$** 且结论为收敛至非退化稳态分布，并明确不宣称适用于投影 VI 或近端加速）。
  - **其余凸优化 a.s. 加速文献核查**：`2509.19561v2`（Choudhary–Fadili–Kungurtsev）、`2611.11277v1`（Yu–Chen–Feng）、`2511.12665v4`（Salzo v4）、`2410.07870v3`（Hermant et al. v3）、`2406.06018v1`（Zhang）、`Lei_Shanbhag_MOR2024`（`2006.07769v3`）、`2611.24151v1`（Ou–Paudice–Wang）全文（含全部附录与 Remark）均**未发现**声称可直接推广至单调方程/包含的陈述。

### 危险情形 3：2026-10 以后出现的、来自 Boţ 组或 Tran-Dinh 组的预印本与新作

- **检索结果**（核查范围：arXiv、OpenAlex 及 Boţ 官方主页 `https://www.mat.univie.ac.at/~rabot/publications.html`，日期截至 `2026-12-01`）：共检索到以下条目（按研究组列出）：
  - **Boţ 研究组（R. I. Boţ, E. R. Csetnek, D.-K. Nguyen, C. Zong, E. Chenchene, C. Schindler, D. A. Hulett）**：
    1. **`arXiv:2611.14078v1`（2026-11-10，已读全文 #34）** — R. I. Boţ, A. Domínguez Corella, T. M. Lê，*Decay Rates for Monotone Operator Flows in the Space of Probability Measures*：纯确定性 Wasserstein 空间连续时间单调/余强制算子流、Tikhonov 流与确定性 Halpern 迭代，无随机算子噪声、无 a.s. 速率。
    2. **`arXiv:2512.15392v2`（2026-11-12 修订 v2，已读全文 #32）** — C. Schindler，*Asymptotic behaviour of stochastic inertial dynamics incorporating a Tikhonov regularization term*：连续时间凸优化二阶 Tikhonov 正则化 SDE，无离散算法，无单调算子扩展。
    3. **`arXiv:2611.18164`（2026-11-13，摘要排除）** — E. Chenchene 等，*Detection and Classification in Latent Spaces*：主题无关。
    - 2026-10 以后 **未发现** 来自 Boţ 组的离散时间随机 OGDA / Fast RFB / Fast KM 预印本。
  - **Tran-Dinh 研究组（Q. Tran-Dinh, N. Nguyen-Trung）**：
    1. **`arXiv:2611.00334v1`（2026-10-30，已知全文种子）** — N. Nguyen-Trung, I. Necoara, Q. Tran-Dinh，OMS 稿（randomized coordinate + VR，Assumption 4.1(i) 为 average co-coercivity）；截至 2026-12-01 仍为 v1，无更新版本。
    2. **`DOI:10.1287/moor.2025.1067`（2026-11-02 正式出版，已知全文种子）** — Q. Tran-Dinh，VR-FKM（`arXiv:2406.02413v4`）在 *Mathematics of Operations Research* 正式发表，arXiv 版本未变。
    3. **`DOI:10.1007/s10589-026-00851-8`（2026-11-14 正式出版，摘要核查）** — Q. Tran-Dinh, N. Nguyen-Trung，*Revisiting extragradient-type methods: part 2*（COAP，确定性方法）。
    4. **`arXiv:2608.09022`（2026-10-08 修订，摘要核查）** — Q. Tran-Dinh, P. N. Anh, H. M. Tien，*Provable Parameter-Free Fixed-Point Algorithms with Linear Convergence Rates*（确定性压缩不动点线性收敛算法）。
    - 2026-10 以后 **未发现** 来自 Tran-Dinh 组的其他随机加速单调方程/包含新预印本（2026-09 修订的 `arXiv:2603.15576v2` 与 `arXiv:2609.14953v1` 均已纳入本轮全文证据表 #4 与 #35）。

---

## 五、检索日志（可复查）

检索执行日期：`2026-12-01`。第一轮主检索共执行 **193** 条结构化查询（合并去重后共 **1438** 条记录），另加 3 位学者官方主页人工核查与 5 条 OpenReview/arXiv 补充全文查验。

### 1. 结构化数据库查询明细

| # | 数据库 | 检索日期 | 查询式 | 命中数（返回/总计） |
|---:|---|---|---|---|
| 1 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("optimistic gradient" OR "past extragradient" OR "Popov") AND (stochastic AND ("last iterate" OR "last-iterate" OR "almost sure" OR "almost-sure"))` | 0 |
| 2 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("optimistic gradient" OR "past extragradient" OR "Popov") AND (stochastic AND ("variance reduction" OR "variance-reduced" OR STORM OR "recursive momentum" OR "mini-batch" OR minibatch))` | 0 |
| 3 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("optimistic gradient" OR "past extragradient" OR "Popov") AND (stochastic AND (accelerated OR fast OR inertial OR momentum OR "vanishing damping" OR "Hessian-driven"))` | 0 |
| 4 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("reflected gradient" OR "forward-reflected-backward" OR "forward reflected backward") AND (stochastic OR "almost sure" OR "variance reduction" OR "last iterate" OR STORM OR "mini-batch")` | 3 |
| 5 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("extra anchored gradient" OR "anchored extragradient" OR "anchored Popov" OR "anchored optimistic") AND (stochastic OR "almost sure" OR "variance reduction" OR STORM OR "mini-batch" OR "last iterate")` | 5 |
| 6 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `(Halpern OR anchoring OR anchored) AND (stochastic AND monotone AND ("last iterate" OR "almost sure" OR "variance reduction" OR STORM OR "recursive momentum" OR "mini-batch"))` | 0 |
| 7 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `(Halpern OR "Krasnosel'skii-Mann" OR "Krasnoselskii-Mann") AND (stochastic AND ("almost sure" OR "variance reduction" OR STORM OR accelerated OR fast OR inertial))` | 0 |
| 8 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `((accelerated OR fast OR inertial OR momentum) AND ("monotone inclusion" OR "monotone equation" OR "monotone operator" OR "variational inequality" OR "root-finding")) AND (stochastic AND ("almost sure" OR "almost-sure" OR "last iterate" OR "last-iterate"))` | 0 |
| 9 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `((accelerated OR fast OR inertial OR momentum) AND ("monotone inclusion" OR "monotone equation" OR "monotone operator" OR "variational inequality" OR "root-finding")) AND (stochastic AND ("variance reduction" OR "variance-reduced" OR STORM OR "recursive momentum" OR "mini-batch" OR minibatch))` | 0 |
| 10 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `("vanishing damping" OR "Hessian-driven damping" OR "Hessian driven damping" OR "asymptotically vanishing") AND (stochastic OR "almost sure" OR "variance reduction" OR "mini-batch" OR "last iterate" OR STORM)` | 12 |
| 11 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `(STORM OR "recursive momentum" OR "stochastic recursive") AND ("monotone" OR "variational inequality" OR "minimax" OR "saddle" OR "fixed point" OR "fixed-point")` | 22 |
| 12 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `(STORM OR "recursive momentum" OR "stochastic recursive") AND (convex AND ("almost sure" OR accelerated OR Nesterov OR "mini-batch" OR "last iterate"))` | 0 |
| 13 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `((Nesterov OR FISTA OR inertial OR "vanishing damping" OR Ravine) AND stochastic) AND ("almost sure" AND ("mini-batch" OR minibatch OR "variance reduction" OR "o(1/k" OR "weak convergence"))` | 0 |
| 14 | arXiv (advanced search: math/cs/stat, 2024-01..2026-12-01) | 2026-12-01 | `(("lower bound" OR "oracle complexity" OR "information-theoretic") AND stochastic) AND (("monotone" OR "variational inequality" OR "root-finding" OR "fixed-point") AND ("last iterate" OR "last-iterate" OR "almost sure" OR "mini-batch" OR batch))` | 0 |
| 15 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic optimistic gradient almost sure monotone` | 40 |
| 16 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic fast optimistic gradient descent ascent monotone` | 40 |
| 17 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic forward reflected backward monotone inclusion` | 40 |
| 18 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic accelerated monotone inclusion variance reduction` | 40 |
| 19 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic extra anchored gradient Halpern monotone last iterate` | 40 |
| 20 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic inertial vanishing damping Hessian-driven damping almost sure` | 21 |
| 21 | OpenAlex (from 2024-01-01) | 2026-12-01 | `STORM recursive momentum monotone variational inequality` | 39 |
| 22 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic accelerated gradient almost sure mini-batch convex` | 40 |
| 23 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic Krasnoselskii-Mann fast inertial variance reduction` | 7 |
| 24 | OpenAlex (from 2024-01-01) | 2026-12-01 | `lower bound stochastic monotone variational inequality last iterate` | 40 |
| 25 | Optimization Online | 2026-12-01 | `optimistic gradient stochastic` | 2 |
| 26 | Optimization Online | 2026-12-01 | `monotone inclusion stochastic accelerated` | 2 |
| 27 | Optimization Online | 2026-12-01 | `forward-reflected-backward stochastic` | 0 |
| 28 | Optimization Online | 2026-12-01 | `vanishing damping stochastic` | 1 |
| 29 | Optimization Online | 2026-12-01 | `Halpern stochastic monotone` | 0 |
| 30 | Optimization Online | 2026-12-01 | `variance reduction monotone almost sure` | 1 |
| 31 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"optimistic gradient"] AND [all:stochastic]` | 8 |
| 32 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"optimistic gradient"] AND [all:"almost sure"]` | 3 |
| 33 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"optimistic gradient"] AND [all:"variance reduction"]` | 2 |
| 34 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"optimistic gradient"] AND [all:"last iterate"] AND [all:monotone]` | 3 |
| 35 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"past extragradient"] AND [all:stochastic]` | 2 |
| 36 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Popov] AND [all:stochastic] AND [all:monotone]` | 2 |
| 37 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Popov] AND [all:"almost sure"]` | 1 |
| 38 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"reflected gradient"] AND [all:stochastic]` | 1 |
| 39 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"forward-reflected-backward"] AND [all:stochastic]` | 2 |
| 40 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"forward-reflected-backward"] AND [all:"almost sure"]` | 1 |
| 41 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"reflected forward-backward"] AND [all:stochastic]` | 4 |
| 42 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"extra anchored gradient"] AND [all:stochastic]` | 1 |
| 43 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Halpern] AND [all:stochastic] AND [all:monotone]` | 4 |
| 44 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Halpern] AND [all:stochastic] AND [all:"almost sure"]` | 0 |
| 45 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Halpern] AND [all:stochastic] AND [all:"variance reduction"]` | 3 |
| 46 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:anchoring] AND [all:stochastic] AND [all:monotone]` | 11 |
| 47 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:anchored] AND [all:stochastic] AND [all:monotone]` | 11 |
| 48 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:accelerated] AND [all:stochastic] AND [all:"monotone inclusion"]` | 1 |
| 49 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:accelerated] AND [all:stochastic] AND [all:"monotone equation"]` | 0 |
| 50 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:accelerated] AND [all:stochastic] AND [all:"variational inequality"] AND [all:"last iterate"]` | 1 |
| 51 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:accelerated] AND [all:stochastic] AND [all:"variational inequality"] AND [all:"almost sure"]` | 2 |
| 52 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:accelerated] AND [all:stochastic] AND [all:"root-finding"]` | 4 |
| 53 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:fast] AND [all:stochastic] AND [all:"monotone inclusion"]` | 1 |
| 54 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:inertial] AND [all:stochastic] AND [all:"monotone inclusion"]` | 0 |
| 55 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:inertial] AND [all:stochastic] AND [all:"almost sure"] AND [all:monotone]` | 0 |
| 56 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:momentum] AND [all:stochastic] AND [all:"monotone inclusion"]` | 1 |
| 57 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:momentum] AND [all:stochastic] AND [all:monotone] AND [all:"almost sure"]` | 1 |
| 58 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"vanishing damping"] AND [all:stochastic]` | 1 |
| 59 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"Hessian-driven damping"] AND [all:stochastic]` | 5 |
| 60 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"vanishing damping"] AND [all:"almost sure"]` | 1 |
| 61 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"recursive momentum"] AND [all:monotone]` | 0 |
| 62 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"recursive momentum"] AND [all:"variational inequality"]` | 1 |
| 63 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:STORM] AND [all:monotone] AND [all:stochastic]` | 1 |
| 64 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:STORM] AND [all:"variational inequality"]` | 1 |
| 65 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:STORM] AND [all:accelerated] AND [all:convex]` | 3 |
| 66 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"mini-batch"] AND [all:"almost sure"] AND [all:monotone]` | 3 |
| 67 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"mini-batch"] AND [all:"almost sure"] AND [all:accelerated]` | 3 |
| 68 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Krasnosel] AND [all:stochastic] AND [all:accelerated]` | 0 |
| 69 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Krasnosel] AND [all:stochastic] AND [all:"almost sure"]` | 1 |
| 70 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"fixed-point"] AND [all:stochastic] AND [all:accelerated] AND [all:"almost sure"]` | 2 |
| 71 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"lower bound"] AND [all:stochastic] AND [all:monotone] AND [all:"last iterate"]` | 0 |
| 72 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:"lower bound"] AND [all:stochastic] AND [all:"almost sure"] AND [all:optimization]` | 25 |
| 73 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:Nesterov] AND [all:stochastic] AND [all:"almost sure"]` | 11 |
| 74 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [all:FISTA] AND [all:stochastic] AND [all:"almost sure"]` | 0 |
| 75 | arXiv (math/cs/stat, 2025-01-01..2026-12-01) | 2026-12-01 | `AND [author:Schindler, Chiara]` | 2 |
| 76 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [author:Schindler] AND [all:stochastic]` | 6 |
| 77 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [author:Zong, Chunxiang]` | 1 |
| 78 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [author:Hulett, David]` | 4 |
| 79 | arXiv (math/cs/stat, 2024-01-01..2026-12-01) | 2026-12-01 | `AND [author:Diakonikolas, Jelena]` | 26 |
| 80 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4415782027 [Fast RFB preprint (arXiv:2412.11505) \| Fast Reflected Forward-Backward algorithm: achieving fast co]` | 8 |
| 81 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4382541955 [Fast KM preprint (arXiv:2208.11579) \| Distribution of similar configurations in subsets of Fqd]` | 4 |
| 82 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4389120390 [Fast OGDA FoCM 2025 (DOI 10.1007/s10208-023-09636-5) \| Fast Optimistic Gradient Descent Ascent (OGDA) Method in Con]` | 66 |
| 83 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4382365563 [VFOSA JMLR 2025 (search) \| Variance-Reduced Splitting Schemes for Monotone Stochastic G]` | 9 |
| 84 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4205339158 [VFOSA JMLR 2025 (search) \| Operator Splitting Methods in Control]` | 13 |
| 85 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4399399877 [VFOSA JMLR 2025 (search) \| Stochastic Variance-Reduced Forward-Reflected-Backward Split]` | 0 |
| 86 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4390048660 [Fast FB preprint (arXiv:2405/search) \| Fast Forward–Backward splitting for monotone inclusions with]` | 7 |
| 87 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W3027891624 [Fast FB preprint (arXiv:2405/search) \| A Forward-Backward Splitting Method for Monotone Inclusions ]` | 100 |
| 88 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W2273889207 [Fast FB preprint (arXiv:2405/search) \| Stochastic Forward–Backward Splitting for Monotone Inclusion]` | 20 |
| 89 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4221149512 [AFK preprint (search) \| From the Ravine Method to the Nesterov Method and Vice Versa]` | 46 |
| 90 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4402954207 [AFK preprint (search) \| Generalized Continuous-Time Models for Nesterov's Accelerate]` | 1 |
| 91 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W3135447394 [AFK preprint (search) \| On the Generalization of Stochastic Gradient Descent with Mo]` | 12 |
| 92 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W7128297170 [Bot-Schindler preprint (search) \| Long-time analysis of stochastic heavy ball dynamics for con]` | 3 |
| 93 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W2520472982 [Bot-Schindler preprint (search) \| Stochastic heavy ball]` | 67 |
| 94 | OpenAlex (extra cites, year>2022) | 2026-12-01 | `cites:W4367189874 [Bot-Schindler preprint (search) \| Nonsmooth Nonconvex Stochastic Heavy Ball]` | 22 |
| 95 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4389120390 [Fast OGDA (arXiv:2203.10947 / FoCM 2025) \| Fast Optimistic Gradient Descent Ascent (OGDA) Method in Con]` | 66 |
| 96 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4280594168 [Fast OGDA (arXiv:2203.10947 / FoCM 2025) \| Tight Last-Iterate Convergence of the Extragradient and the ]` | 51 |
| 97 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4415782027 [Fast RFB (DOI 10.1007/s10915-025-03103-9) \| Fast Reflected Forward-Backward algorithm: achieving fast co]` | 8 |
| 98 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W2030254567 [Fast RFB (DOI 10.1007/s10915-025-03103-9) \| A Generalized Forward-Backward Splitting]` | 100 |
| 99 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4390048660 [Fast FB (DOI 10.1007/s00211-026-01564-0) \| Fast Forward–Backward splitting for monotone inclusions with]` | 7 |
| 100 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4416052252 [Fast FB (DOI 10.1007/s00211-026-01564-0) \| Splitting the Forward-Backward Algorithm: A Full Characteriz]` | 15 |
| 101 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4388865538 [Fast KM (DOI 10.1137/22M1504305) \| Fast Krasnosel’skiĭ–Mann Algorithm with a Convergence Rate o]` | 47 |
| 102 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4382541955 [Fast KM (DOI 10.1137/22M1504305) \| Distribution of similar configurations in subsets of Fqd]` | 4 |
| 103 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7077887458 [VAPEG (arXiv:2508.16791) \| New Accelerated Past-Extragradient Methods with Variance Red]` | 5 |
| 104 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W2939856750 [VAPEG (arXiv:2508.16791) \| Reducing Noise in GAN Training with Variance Reduced Extragr]` | 79 |
| 105 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W2593248927 [VAPEG (arXiv:2508.16791) \| Extragradient Method with Variance Reduction for Stochastic ]` | 105 |
| 106 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4382365563 [VFOSA (JMLR 2025) \| Variance-Reduced Splitting Schemes for Monotone Stochastic G]` | 9 |
| 107 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4399399877 [VFOSA (JMLR 2025) \| Stochastic Variance-Reduced Forward-Reflected-Backward Split]` | 0 |
| 108 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7124678751 [VFOSA (JMLR 2025) \| Rational points on Shimura varieties classifying abelian var]` | 0 |
| 109 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7220685081 [VFOSA (JMLR 2025) \| Optimal Oracle Complexity for Finite-Sum Monotone Inclusions]` | 1 |
| 110 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7201866615 [VFOSA (JMLR 2025) \| On Same-Sample and Independent-Sample Stochastic Extragradie]` | 2 |
| 111 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7214791645 [Lee-Kim (arXiv:2609.35631) \| Accelerated Algorithms for Stochastic Monotone Inclusions wi]` | 1 |
| 112 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7133194226 [Lee-Kim (arXiv:2609.35631) \| Stochastic Halpern Iteration with Variance Reduction for Sto]` | 44 |
| 113 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4387390333 [Lee-Kim (arXiv:2609.35631) \| Variance Reduced Halpern Iteration for Finite-Sum Monotone I]` | 21 |
| 114 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7202358158 [Yoon-Loizou 2608.12043 \| Direct Acceleration of Stochastic Root-Finding Without Varia]` | 6 |
| 115 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4387390333 [Yoon-Loizou 2608.12043 \| Variance Reduced Halpern Iteration for Finite-Sum Monotone I]` | 21 |
| 116 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4411204917 [Yoon-Loizou 2608.12043 \| An Inexact Halpern Iteration with Application to Distributio]` | 6 |
| 117 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7214905250 [Yoon-Loizou 2609.36033 \| Dual-Anchor Acceleration Is Near-Optimal for Stochastic Mono]` | 2 |
| 118 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7202358158 [Yoon-Loizou 2609.36033 \| Direct Acceleration of Stochastic Root-Finding Without Varia]` | 6 |
| 119 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4221149512 [Attouch-Fadili-Kungurtsev (JOTA 2026) \| From the Ravine Method to the Nesterov Method and Vice Versa]` | 46 |
| 120 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7135396436 [Attouch-Fadili-Kungurtsev (JOTA 2026) \| The Stochastic Ravine Accelerated Gradient Method with Gener]` | 2 |
| 121 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W4412669481 [Attouch-Fadili-Kungurtsev (JOTA 2026) \| Inertial Bregman proximal gradient under partial smoothness]` | 0 |
| 122 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W3048765741 [Attouch-Fadili-Kungurtsev (JOTA 2026) \| Finite Convergence of Proximal-Gradient Inertial Algorithms ]` | 28 |
| 123 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7128297170 [Bot-Schindler (DCDS 2026) \| Long-time analysis of stochastic heavy ball dynamics for con]` | 3 |
| 124 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7116067605 [Bot-Schindler (DCDS 2026) \| Asymptotic behaviour of stochastic inertial dynamics incorpo]` | 0 |
| 125 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7220795149 [Bot-Schindler (DCDS 2026) \| Build-Operate and Transfer (BOT) as a method of private prov]` | 0 |
| 126 | OpenAlex (cites, year>2022) | 2026-12-01 | `cites:W7224925351 [OMS (arXiv:2611.00334) \| Optimistic Gradient Algorithms with Randomized Coordinate an]` | 0 |
| 127 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Bot, Radu Ioan` | 14 |
| 128 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Csetnek, Erno Robert` | 1 |
| 129 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Nguyen, Dang-Khoa` | 6 |
| 130 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Zong, Chao` | 0 |
| 131 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Chenchene, Enis` | 7 |
| 132 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Schindler, David` | 0 |
| 133 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Tran-Dinh, Quoc` | 15 |
| 134 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Nguyen-Trung, Nghia` | 6 |
| 135 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Yoon, TaeHo` | 15 |
| 136 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Loizou, Nicolas` | 17 |
| 137 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Lee, Sucheol` | 1 |
| 138 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Kim, Donghwan` | 19 |
| 139 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Alacaoglu, Ahmet` | 9 |
| 140 | arXiv author | 2026-12-01 | `Diakonikolas, Jelena` | - |
| 141 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Fadili, Jalal` | 19 |
| 142 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Peypouquet, Juan` | 18 |
| 143 | arXiv (author, 2025-01..2026-12-01) | 2026-12-01 | `author:Cortild, Daniel` | 9 |
| 144 | arXiv (author alt, 2025-01..2026-12-01) | 2026-12-01 | `author:Boţ` | 26 |
| 145 | arXiv (author alt, 2025-01..2026-12-01) | 2026-12-01 | `author:Nguyen, Dang Khoa` | 3 |
| 146 | arXiv (author alt, 2025-01..2026-12-01) | 2026-12-01 | `author:Tran-Dinh` | 15 |
| 147 | arXiv (author alt, 2025-01..2026-12-01) | 2026-12-01 | `author:Nguyen-Trung` | 6 |
| 148 | arXiv (author alt, 2025-01..2026-12-01) | 2026-12-01 | `author:Bot, Radu` | 16 |
| 149 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Radu Ioan Bot -> Radu Ioan Boţ (A5011677215)` | 19 |
| 150 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Erno Robert Csetnek -> Ernö Robert Csetnek (A5103592476)` | 2 |
| 151 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Dang-Khoa Nguyen -> Dang Khoa Nguyen (A5101861941)` | 42 |
| 152 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Chao Zong -> Chaozong Liu (A5073315164)` | 50 |
| 153 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Enis Chenchene -> Enis Chenchene (A5057157597)` | 8 |
| 154 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:David Schindler -> David W. Schindler (A5107232749)` | 0 |
| 155 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Quoc Tran-Dinh -> Quoc Tran-Dinh (A5056282016)` | 10 |
| 156 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Nghia Nguyen-Trung -> Nam‐Trung Nguyen (A5012833011)` | 50 |
| 157 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:TaeHo Yoon -> Taeho Yoon (A5056789852)` | 10 |
| 158 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Nicolas Loizou -> Nicolas Loizou (A5075390126)` | 16 |
| 159 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Sucheol Lee -> Sucheol Lee (A5058944167)` | 1 |
| 160 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Donghwan Kim -> Dong‐Hwan Kim (A5100370734)` | 50 |
| 161 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Ahmet Alacaoglu -> Ahmet Alacaoglu (A5031238214)` | 9 |
| 162 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Jelena Diakonikolas -> Jelena Diakonikolas (A5076054793)` | 20 |
| 163 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Jalal Fadili -> Jalal M. Fadili (A5008136365)` | 25 |
| 164 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Juan Peypouquet -> Juan Peypouquet (A5053427654)` | 17 |
| 165 | OpenAlex (author works >= 2025-01-01) | 2026-12-01 | `author:Daniel Cortild -> Daniel Cortild (A5121363754)` | 8 |
| 166 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `monotone stochastic accelerated` | 50 |
| 167 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `monotone stochastic last-iterate` | 50 |
| 168 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `monotone stochastic almost sure` | 50 |
| 169 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `monotone stochastic variance reduction` | 50 |
| 170 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `monotone stochastic STORM` | 50 |
| 171 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `root-finding stochastic accelerated` | 50 |
| 172 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `root-finding stochastic last-iterate` | 50 |
| 173 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `variational inequality stochastic accelerated` | 50 |
| 174 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `variational inequality stochastic last-iterate` | 50 |
| 175 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `variational inequality stochastic almost sure` | 50 |
| 176 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `variational inequality stochastic variance reduction` | 50 |
| 177 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `optimistic gradient stochastic accelerated` | 50 |
| 178 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `Halpern stochastic monotone` | 50 |
| 179 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `fixed-point stochastic accelerated monotone` | 50 |
| 180 | OpenReview (ICLR.cc/2027/Conference) | 2026-12-01 | `extragradient stochastic accelerated` | 50 |
| 181 | OpenAlex (author >=2025-01-01) | 2026-12-01 | `author:Chiara Schindler->Chiara Schindler(A5101351931)` | 2 |
| 182 | OpenAlex (author >=2025-01-01) | 2026-12-01 | `author:Chunxiang Zong->Chunxiang Zong(A5041922179)` | 2 |
| 183 | OpenAlex (author >=2025-01-01) | 2026-12-01 | `author:David Alexander Hulett->David Alexander Hulett(A5003800949)` | 5 |
| 184 | OpenAlex (from 2024-01-01) | 2026-12-01 | `almost sure convergence rate o(1/k) stochastic monotone` | 35 |
| 185 | OpenAlex (from 2024-01-01) | 2026-12-01 | `almost sure convergence rate stochastic accelerated Nesterov mini-batch` | 35 |
| 186 | OpenAlex (from 2024-01-01) | 2026-12-01 | `almost sure convergence stochastic forward-reflected-backward` | 35 |
| 187 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic Popov optimistic gradient last iterate monotone` | 35 |
| 188 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic recursive momentum STORM monotone variational inequality` | 35 |
| 189 | OpenAlex (from 2024-01-01) | 2026-12-01 | `lower bound batch size stochastic variational inequality monotone` | 35 |
| 190 | OpenAlex (from 2024-01-01) | 2026-12-01 | `almost sure weak convergence stochastic monotone inclusion inertial` | 35 |
| 191 | OpenAlex (from 2024-01-01) | 2026-12-01 | `variance reduced accelerated monotone inclusion almost sure` | 35 |
| 192 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic fast Krasnoselskii-Mann almost sure` | 35 |
| 193 | OpenAlex (from 2024-01-01) | 2026-12-01 | `stochastic reflected gradient monotone inclusion inertial` | 35 |

### 2. 主页、种子版本与补充检索记录

| 类别 | 目标与网址/入口 | 检索日期 | 结果摘要 |
|---|---|---|---|
| 作者主页 | Radu Ioan Boţ (`https://www.mat.univie.ac.at/~rabot/publications.html`) | 2026-12-01 | 核对 2025–2026 预印本与已发表列表，确认最新条目为 `2611.14078`（2026-11-10） |
| 作者主页 | Nicolas Loizou (`https://nicolasloizou.github.io/publications.html`) | 2026-12-01 | 核对 2025–2026 列表，确认 `2608.06182`、`2608.12043`（NeurIPS 2026）、`2609.36033` |
| 作者主页 | Ahmet Alacaoglu (`https://ahmetalacaoglu.github.io/publications/`) | 2026-12-01 | 核对 2025–2026 列表，确认 `2504.09951`、`2602.05531`（ICML 2026）、`2609.08380`、`2609.15257` |
| 补充全文/元数据 | `arXiv:2608.15966`（映射自 OpenReview `yDXgQtI0tf`） | 2026-12-01 | 获取 v2（2026-09-25）36 页 PDF 并转存全文 |
| 补充 PDF 查验 | OpenReview API v2 `/pdf?id=`（`zwhzLa58ra`, `QDUaKjgjjm`, `Ia65FpEXaU`, `ewzYQinhGA`）及 arXiv 标题检索 | 2026-12-01 | 前 3 篇 OpenReview 返回 HTTP 403 且 arXiv 0 命中（记为摘要级）；`ewzYQinhGA` 对应 `arXiv:2604.16620v1`（非凸极小化） |
| 接口受限说明 | Semantic Scholar API、DBLP | 2026-12-01 | S2 未认证返回 HTTP 429、DBLP 返回 Anubis 校验页（未绕过）；引用图与期刊检索均改由 OpenAlex API、Crossref、arXiv、OpenReview API v2 与 Optimization Online 完成 |
| 补充种子引用校验 | OpenAlex API `filter=cites:<WID>,publication_year:>2022`（精确核对后 ID：`W4415782027` Fast RFB、`W4390048660` Fast FB、`W7077887458` VAPEG、`W7214791645` Lee–Kim、`W7202358158` Yoon–Loizou 2608.12043、`W7214905250` Yoon–Loizou 2609.36033、`W7135396436` Attouch–Fadili–Kungurtsev JOTA 2026、`W7128297170` Boţ–Schindler DCDS 2026、`W7224925351` OMS 2611.00334） | 2026-12-01 | 合计返回 8+7+5+1+6+2+2+3+0 = 34 条引用记录；新定位并纳入 `arXiv:2611.13872`（LongTails, 119 页全文）、`arXiv:2605.06129`、`arXiv:2611.36293`、`arXiv:2610.39133`、`arXiv:2512.12235` |
| 补充全文/摘要校验 | `arXiv:2611.13872`（下载 119 页 PDF 转存）、`arXiv:2609.32981`、`arXiv:2604.16620`、`arXiv:2512.12235` 摘要页 | 2026-12-01 | `2611.13872` 转存全文并摘录 Table 20/62/63/75；其余 3 篇核对摘要后记入表 1.3 |
