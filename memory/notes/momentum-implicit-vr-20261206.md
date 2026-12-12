# Momentum「隐式方差缩减」文献核查结论（2026-12-06）

问题：机器学习文献中「momentum / Nesterov 具有隐式方差缩减」的结论，是否与 `prop:sfrfb-floor`（$\gamma_k\equiv1$、$A=0$、常步长 $s$，每步 $\mathbb{E}\lVert F(z_{k+1})+\zeta_{k+1}\rVert^2\ge s^2L^2\sigma^2/b_k$ ）冲突。

来源：两份 GPT 检索报告（`reviews/momentum-implicit-vr-gptpro-20261206.md`、`reviews/momentum-implicit-vr-deepresearch-20261206.md`），其中 Arnold 等、Can 等、Mohammadi 等三篇已读全文核对，见 `core/文献清单.md` 第六节。其余条目只来自报告，标「未核对」。

## 结论

两份报告结论一致：「momentum 隐式方差缩减」不推翻 `prop:sfrfb-floor`；在常步长、固定 batch、持续加性噪声下，已有文献给出同方向的噪声下底。

## 所谓「隐式方差缩减」来自别的机制

1. **单步方向平滑**：Liu–Gao–Yin（NeurIPS 2020）Lemma 1 控制历史噪声加权和的二阶矩；Wang 等（ICLR 2024）Thm 3.5 说明单步方差变小不等于 last iterate 累计噪声变小。（未核对）
2. **改变估计量**：Arnold 等（NeurIPS 2019）的 IGT 在外推点 $\theta_t+t(\theta_t-\theta_{t-1})$ 查询，只适用于共同 Hessian 的二次问题，新噪声的直接系数为 $\alpha/(t+1)$ （已核对）；STORM（Cutkosky–Orabona，NeurIPS 2019）用 same-sample 修正。
3. **迭代平均**：Jain 等（COLT 2018）Thm 1、Cor 2 的结论针对 tail average，不是 last iterate。（未核对）
4. **噪声在解处消失**：Vaswani–Bach–Schmidt（AISTATS 2019，strong growth condition）、Liu–Belkin（ICLR 2020，interpolation）、AGNES（Gupta–Siegel–Wojtowytsch，NeurIPS 2024，乘性噪声 $\mathbb{E}\lVert g-\nabla f\rVert^2\le\sigma^2\lVert\nabla f\rVert^2$ ）。（未核对）

## 与 `prop:sfrfb-floor` 同方向的已有结果

- **Arnold 等**（已核对）：§2 对 Figure 1 的讨论原句 “increasing momentum does not lead to a convergent algorithm in the presence of noise when using a constant stepsize”；属于图示讨论，不是定理；momentum 为 EMA 型 $\gamma_t=1-1/t$ 。
- **Can–Gürbüzbalaban–Zhu**（ICML 2019，已核对）：Thm 4/7 固定参数随机 Nesterov 在强凸二次函数上收敛到唯一平稳分布；Thm 8 是含稳态项 $\frac{L}{2}\mathrm{Tr}(X^\star_{AG})$ 的上界，原文未写成下界。
- **Mohammadi–Razaviyayn–Jovanović**（IEEE TAC 2025，已核对）：Thm 5 对 “any stabilizing parameters” 给出稳态方差 $J$ 的显式公式，噪声非零时 $J\gt0$ ；可作正文主证据。
- **Ganesh 等**（UAI 2023）Thm 2.5：持续噪声下 SHB/ASG 的样本复杂度下界；GPT Pro 报告指出定理陈述遗漏了 Lemma 3.3 所需的初值条件。（未核对）

## 对论文的影响

1. 第 3.1 小节开头不写「Nesterov 有隐式方差缩减」；写成与凸二次问题中固定参数 momentum 的稳态噪声下底一致，主引 `mohammadi2025tradeoffs`。
2. 上述下底结果都针对固定 momentum 参数和梯度算子；`prop:sfrfb-floor` 的增量只在 vanishing damping、单调算子与 OGDA-type 递推，新意有限。§3 的新结果在 §3.2 的 a.s. 下界。
3. 均方下底推不出 a.s. 不收敛；a.s. 结论由 §3.2 承担。
