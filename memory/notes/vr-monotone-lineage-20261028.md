# 单调包含问题上方差缩减的脉络（2026-10-28，原文核对）

度量约定：$\mathbb{E}\lVert F\rVert\le\epsilon$ 的复杂度换成 $\mathbb{E}R^2\le\epsilon$ 时把 $\epsilon$ 换成 $\sqrt{\epsilon}$。

| 阶段 | 文献 | 问题类与 oracle | 机制 | 加速了什么 / 没加速什么 |
|---|---|---|---|---|
| 1. finite-sum，强单调 | Palaniappan–Bach, NeurIPS 2016, arXiv:1605.06398 | $F=\sum_i F_i$，强单调 saddle；同一下标 $i$ 在两点求值 | SVRG/SAGA 套在 FB 上，线性收敛 | 加速 $n$ 与条件数的耦合（Table 1：$nd+\max\{n,d\}\lVert K\rVert_F^2/(\lambda\gamma)$ 对 batch 的 $nd\lVert K\rVert_{op}^2/(\lambda\gamma)$）；只处理强单调；无期望型结果 |
| 2. finite-sum，仅单调 | Alacaoglu–Malitsky, COLT 2022, arXiv:2102.08352 | $F=\sum_{i=1}^N F_i$ 仅单调，mean-Lipschitz $L$ | loopless SVRG 套在 EG/FBF/FoRB 上 | gap 复杂度 $O(N+\sqrt N L/\epsilon)$ 对确定性 $O(NL_F/\epsilon)$：加速的是 $N$ 的依赖；度量是 gap；不涉及 bounded-variance 的期望型 oracle。前作 Carmon et al. 2019 需额外假设、三层循环、多一个 log；AMC21 (FoRB+VR) 首个仅单调收敛但无复杂度改进 |
| 3. 期望型，首个 VR | Cai–Song–Guzmán–Diakonikolas, NeurIPS 2022, arXiv:2203.09436 | 期望型；Assumption 1 无偏有界方差，2 multi-point（同一样本多点求值），3 Lipschitz in expectation —— 与 Lee–Kim 2.2/2.3/2.4 相同 | Halpern（anchoring）加 PAGE；batch $S_1\gtrsim\sigma^2/(p_k\epsilon)$、$S_2\gtrsim L^2\lVert u_k-u_{k-1}\rVert^2/(p_k^2\epsilon)$ 递增，非 fixed-query；Lipschitz 单调情形用 Tran-Dinh–Luo 的两步外推 Halpern | 随机项从 $\epsilon^{-4}$（mini-batch Halpern，Diakonikolas et al. 2021）降到 $\epsilon^{-3}$（$\mathbb{E}\lVert F\rVert$ 度量，Cor 3.4）；确定项 $L^3D^3/\epsilon^3$ 未加速；§7 由强凸下界得 $\Omega(\sigma^2/\epsilon^2)$，只在 sharp 类上近最优；§8 列开放问题：不用 regularization 的直接方法能否近最优 |
| 4. 期望型，近最优 | Chen–Luo, JMLR 2024, arXiv:2208.05925 (RAIN) | fresh 样本；仅单调 | recursive regularization（Allen-Zhu 2018）：$S=\lfloor\log_2(L/\lambda)\rfloor$ 个外层阶段，每阶段 Epoch-SEG（$N$ 个定步长 epoch 加 $K$ 个减半 epoch），SEG 返回均匀随机迭代点 | Thm 4.2：$O(LD/\epsilon+(LD/\epsilon)\log\log+(\sigma^2/\epsilon^2)\log^3(LD/\epsilon))$；$\log^3$ 来自阶段数 $S$ 的三次方；Thm 6.2 下界 $\Omega(\sigma^2\epsilon^{-2}\log(L/\epsilon)+LD/\epsilon)$，难例为 Foster 2019 的 noisy binary search；"Randomized" 标签来自 SEG 子程序的随机输出，与 log 无关 |
| 5. 2026 年 9 月：fixed-query | Kim–Alacaoglu v2 Alg. 2（9/24）；Lee–Kim VRAF、RRSEG（9/28） | 小类（same-sample 加 $L_\Delta$）/ 大类（bounded variance，fresh） | VRAF：anchoring-only FB，$\alpha_k\asymp1/\sqrt k$，STORM 权重 $\asymp1/k$，每步同一样本两次查询；RRSEG：单循环 recentered regularization，每步两次独立查询 | VRAF：随机项精确 $\sigma^2/\epsilon$，确定项 $\bar L^2D^2/\epsilon$（对该 schedule 紧，App B.4）；RRSEG：$\widetilde O(LD/\sqrt\epsilon+\sigma^2/\epsilon)$，$\log^3$ 与 RAIN 相同，terminal 且 fixed-query |

## Lee–Kim Table 1 按年份与机制重排（$\mathbb{E}[\mathcal{R}(z)^2]\le\epsilon$）

原表按方法类别混排且用 $\widetilde O$ 隐藏了对数幂次。下表按发表年份排序，将复杂度显式分为**确定性项**与**随机项**，并补入早四天公开的 Kim–Alacaoglu v2 Alg. 2 与开放端点 $(2,0)$：

| 年份与方法 | Oracle 与假设 | Fixed-query / 步长机制 | 确定性项复杂度 | 随机项复杂度 | 按 $N$ 计速率 $(a,b)$ | Composite / Output |
|---|---|---|---|---|---|---|
| **2021** S-FEG (Lee–Kim) | Fresh（递增 batch） | 否 / Extragradient + Halpern，非衰减步长 | $O\bigl(\frac{LD}{\sqrt{\epsilon}}\bigr)$ | $O\bigl(\frac{\sigma^2 L^2 D^2}{\epsilon^2}\bigr)$ | $O\bigl(\frac{L^2D^2}{N^2}\bigr)$ + 次优随机项 | $A=0$ / Terminal |
| **2022** E-Halpern (Cai et al.) | Same-sample + $L_\Delta$（递增 batch） | 否 / Halpern + PAGE，小步长抑方差 | $O\bigl(\frac{\bar L^3 D^3}{\epsilon^{3/2}}\bigr)$ | $O\bigl(\frac{\sigma^2 \bar L D}{\epsilon^{3/2}}\bigr)$ | 未加速 + 次优随机项 | Constrained / Terminal |
| **2023** BC-(P)SEG+ (Pethick et al.) | Fresh | 是 / Extragradient，衰减步长 | $\widetilde O\bigl(\frac{\bar L^4 D^4}{\epsilon^2}\bigr)$ | $\widetilde O\bigl(\frac{\sigma^4}{\epsilon^2}\bigr)$ | $O(N^{-1/2})$ 量级 | $A\neq 0$ / Randomized |
| **2024** RAIN (Chen–Luo) | Fresh（多阶段） | 否 / Recursive regularization + SEG，非衰减步长 | $O\bigl(\frac{LD}{\sqrt{\epsilon}}\log\log\frac{1}{\epsilon}\bigr)$ | $O\bigl(\frac{\sigma^2}{\epsilon}\log^3\frac{1}{\epsilon}\bigr)$ | $(0,3)$（非 single-loop） | $A=0$ / Randomized |
| **2025** Moving-anchor EAG-V (Alcala et al.) | Fresh（递增 batch） | 否 / Moving-anchor EAG，非衰减步长 | $O\bigl(\frac{LD}{\sqrt{\epsilon}}\bigr)$ | $O\bigl(\frac{\sigma^2 L^3 D^3}{\epsilon^{5/2}}\bigr)$ | $O\bigl(\frac{L^2D^2}{N^2}\bigr)$ + 次优随机项 | $A=0$ / Terminal |
| **2026.06** Stochastic GOMA (Sohrabi et al.) | Fresh | 是 / Optimistic + anchoring，衰减步长 | $O\bigl(\frac{L^4 D^4}{\epsilon^2}\bigr)$ | $O\bigl(\frac{\sigma^4}{\epsilon^2}\bigr)$ | $O(N^{-1/2})$ 量级 | $A=0$ / Terminal |
| **2026.09** KA Alg. 2 (9/24) & VRAF (9/28) | Same-sample + $L_\Delta$ | 是（每步 2 次）/ Anchoring FB + STORM，**衰减步长 $\alpha_k\asymp 1/\sqrt{k}$** | $O\bigl(\frac{\bar L^2 D^2}{\epsilon}\bigr)$（**未加速**） | $O\bigl(\frac{\sigma^2}{\epsilon}\bigr)$（**无 log**） | $\frac{\bar L^2 D^2}{N} + \frac{\sigma^2}{N}$（不在网格上，$b=0$） | $A\neq 0$ / Terminal |
| **2026.09** RRSEG (Lee–Kim, 9/28) | Fresh | 是（每步 2 次）/ Single-loop regularization，**非衰减步长** | $O\bigl(\frac{LD}{\sqrt{\epsilon}}\bigr)$（**加速**） | $O\bigl(\frac{\sigma^2}{\epsilon}\log^3\frac{1}{\epsilon}\bigr)$（**付 $\log^3$**） | $\frac{L^2 D^2}{N^2} + \frac{\sigma^2\log^3 N}{N}$，即 **$(0,3)$** | $A\neq 0$ / Terminal |
| **Open Target** 端点 $(2,0)$ | Same-sample + $L_\Delta$ | 是 / Fast OGDA + STORM，**非衰减步长** | $O\bigl(\frac{\bar L D}{\sqrt{\epsilon}}\log\frac{1}{\epsilon}\bigr)$（**加速**） | $O\bigl(\frac{\sigma^2}{\epsilon}\bigr)$（**无 log**） | $\frac{\bar L^2 D^2\log^2 N}{N^2} + \frac{\sigma^2}{N}$，即 **$(2,0)$** | Terminal |

### Table 1 的读法与演进规律

- **2021–2025 年（非 fixed-query 阶段）**：S-FEG 与 EAG-V 保住非衰减步长与确定性加速 $LD/\sqrt{\epsilon}$，但随机项需要极强的方差衰减（折算成递增 batch 后为 $\epsilon^{-2}$ 与 $\epsilon^{-5/2}$）；E-Halpern 首次引入同一样本 VR（PAGE），将随机项推进到 $\epsilon^{-3/2}$，但为压制估计误差放弃了确定性加速；RAIN 借助三层循环 recursive regularization 同时拿到加速确定性项与 $\epsilon^{-1}\log^3(1/\epsilon)$ 随机项。
- **2026 年 9 月（fixed-query single-loop 阶段）**：Lee–Kim 把两条路线各自做成 fixed-query，但依然处于**二选一**状态——VRAF（及早四天的 KA Alg. 2）选 STORM 加衰减步长，拿到无 log 的 $\sigma^2/\epsilon$，牺牲确定性加速；RRSEG 选 single-loop regularization 加非衰减步长，拿到确定性加速 $LD/\sqrt{\epsilon}$，但随机项保留了与 RAIN 相同的 $\log^3(1/\epsilon)$。
- **空白位置 $(2,0)$**：在 same-sample 加 $L_\Delta$ 类上，用直接分裂格式（不用 regularization）同时保持非衰减步长与无 log 随机项 $\sigma^2/\epsilon$，仅在确定性项付最小对数代价，是整条演进脉络留下的唯一缺口。

## VRAF 与 E-Halpern 的本质差别

同一假设类。差别只有两处：估计器从带递增 batch 的 PAGE 换成 fixed 两次查询的 STORM（权重 $1/k$ 相当于隐式平均约 $k$ 个样本，方差 $\sigma^2/k$）；为了不让 STORM 的 $L_\Delta^2\lVert z_{k+1}-z_k\rVert^2$ 项累积，去掉外推修正，改用衰减步长，于是失去确定项加速（§4 原文："To avoid this additional source of error, VRAF instead uses an anchoring-only forward-backward update with a diminishing stepsize ... at the cost of an $O(1/N)$ deterministic term"）。

## 仍开放

- Cai et al. §8 的问题"不用 regularization 的直接方法能否近最优"仍未解决：RRSEG 是单循环，但机制仍是 recentered regularization。
- 小类上的端点 $(2,0)$：保住精确 $\sigma^2/N$ 并把确定项推到 $\log^2N/N^2$。

## 来源

- Lee–Kim arXiv:2609.35631 HTML（§1、§3、Table 1、§4、§8、App A、A.1）
- Palaniappan–Bach arXiv:1605.06398；Alacaoglu–Malitsky arXiv:2102.08352；Cai et al. arXiv:2203.09436；Chen–Luo arXiv:2208.05925（JMLR 25, 2024）
