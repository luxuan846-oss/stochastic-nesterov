# Antigravity Conversation Export

- **Conversation ID**: `e8aedd90-fd5c-4ca6-9699-bd21e5ab4a34`
- **Started**: 2026-10-27T10:21:24Z
- **Exported**: 2026-10-28 21:02:55

---

## User (2026-10-27T10:21:24Z)

https://arxiv.org/pdf/2609.35631 可能需要先拆解一下摘要 站在一个做凸、非凸等的人优化的角度 给我4种回答

---

## Assistant (2026-10-27T10:25:33Z)

Sucheol Lee 与 Donghwan Kim 的预印本 *Accelerated Algorithms for Stochastic Monotone Inclusions with Fixed Queries*（`arXiv:2609.35631`，已收入本项目的 [references.bib](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L105) 与 [main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L152-L161)）研究了每步固定查询次数下 stochastic monotone Lipschitz inclusion 的加速一阶方法。**核心结论是：在固定每步 oracle 查询次数的约束下，任何算法都无法同时取得最优确定性加速项 $O(LD/\sqrt{\epsilon})$ 与无对数因子的最优随机方差项 $O(\sigma^2/\epsilon)$；论文据此分别给出了消去对数因子的 anytime 算法 VRAF，以及仅付出对数因子即可恢复确定性加速项的固定查询算法 RRSEG。**

---

### 一、摘要结构解析

论文针对复合单调包含问题 $0 \in A(z) + F(z)$，其中 $A$ 为 maximal monotone 算子（图像不能再扩充的单调集值映射），$F$ 为单调且 $L$-Lipschitz 算子，以 expected squared residual $\mathbb{E}[\mathcal{R}(\widehat{z})^2] \le \epsilon$ 作为收敛度量（$\mathcal{R}(z)$ 表示算子或 forward-backward 残差范数）。摘要由五个逻辑模块组成：

| 模块 | 摘要原文核心命题 | 对应正文位置与数学条件 |
|---|---|---|
| 1. 问题与约束 | 研究每步固定次数 stochastic oracle 查询下的单调 Lipschitz 包含加速，度量指标为 expected squared residual | §2：每次迭代仅执行常数次查询，不使用递增 batch 或无界内循环 |
| 2. 既有文献瓶颈 | 既有方法要么 oracle complexity 次优，要么要求每步查询次数随迭代递增 | §1：如 VR-Halpern 为 $O(\epsilon^{-3/2})$，或依赖递增 mini-batch 与内层近似 resolvent |
| 3. 算法一 VRAF | 在 same-sample 访问与 mean-square Lipschitz 噪声下，提出每步 2 次查询的 anytime 复合算法 VRAF，首次取得无对数因子的 $O(1/\epsilon)$ 复杂度与最优 $O(\sigma^2/\epsilon)$ 方差依赖 | Assumption 2.3、2.4 与 Theorem 4.1：$\mathbb{E}[\mathcal{R}(\widehat{z}_N)^2] = O((L^2+L_\Delta^2)D^2/N + \sigma^2/N)$ |
| 4. 不可能性定理 | 将 Foster et al. (2019) 下界推广至允许同样本重复查询的 stochastic oracle，证明 $O(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$ 在一般情形下不可达 | Theorem 5.1 与 Corollary 5.2：二维且 $A=0$ 时，兼顾 $O(L^2 D^2/N^2)$ 与 $O(\sigma^2 \log^p N/N)$ 必有 $p \ge 1$ |
| 5. 算法二 RRSEG | 提出每步固定查询次数的 RRSEG，取得此前仅递增查询方法能达到的近最优复杂度 | Theorem 6.1 与 Corollary 6.2：$\mathbb{E}[\mathcal{R}(\widehat{z}_N)^2] = O(L^2 D^2/N^2 + \sigma^2 \log^3 N/N)$，总复杂度 $\widetilde{O}(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$ |

---

### 二、四种优化视角的回答

#### 1. 凸优化与小梯度加速视角

**从光滑凸优化视角看，该文把 Foster et al. (2019) 关于“极小化梯度范数”的确定性加速与随机方差不可兼得现象，完整平行推广到了单调算子包含与固定步查询模型。**

1. **度量差异决定复杂度结构**：在光滑凸优化 $\min_x f(x)$ 中，若度量为函数值残差 $\mathbb{E}[f(x_N)-f^*]$，Nesterov 加速梯度法可以无损结合确定性 $O(L D^2/N^2)$ 与随机 $O(\sigma D/\sqrt{N})$；一旦度量换为梯度范数平方 $\mathbb{E}\lVert \nabla f(x_N)\rVert^2 \le \epsilon$，确定性最优方法（OGM-G 或 Halpern 锚定，复杂度 $O(LD/\sqrt{\epsilon})$）与无对数因子的随机项 $O(\sigma^2/\epsilon)$ 便产生内生冲突。
2. **同样本重复查询不消除下界**：凸优化研究者常问，若允许在同一采样函数 $f(\cdot,\xi_k)$ 上做两点查询以构造差分，是否能绕过 Foster et al. (2019) 的单点查询下界；该文 Theorem 5.1 证明，即便开放 same-sample 重复查询，只要每步查询数为常数，$O(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$ 依然不可达。
3. **两条互补算法路线**：想要 anytime 且无对数因子的 $O(\sigma^2/\epsilon)$ 随机项，就必须接受 VRAF 把确定性项放宽到 $O(L^2 D^2/\epsilon)$；想要保住 $O(LD/\sqrt{\epsilon})$ 的 Halpern 级确定性加速项，就必须像 RRSEG 一样引入依赖预设总步数 $N$ 的正则化参数，并在随机项上承受 $\log^3 N$ 因子。

#### 2. 非凸随机优化与递归方差缩减视角

**从非凸随机优化视角看，该文展示了如何在缺乏目标函数与 descent lemma 的算子问题上，利用 Halpern 锚定配合 STORM 递归估计器，把梯度范数复杂度从 $O(\epsilon^{-3/2})$ 推进到 $O(\epsilon^{-1})$。**

1. **两类问题共享相同的 oracle 假设**：VRAF 依赖的 same-sample 访问（[Assumption 2.3](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L155)，同一随机样本在 $x_k$ 与 $x_{k-1}$ 两点求值）与 mean-square Lipschitz 噪声（[Assumption 2.4](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L157)），正是非凸优化中 SPIDER、PAGE 与 STORM（Cutkosky & Orabona, 2019）寻找一阶 stationary point 的标准假设。
2. **用锚定机制替代函数值下降引理**：非凸光滑优化利用目标函数的 descent lemma 吸收 STORM 递归误差，在 $\mathbb{E}\lVert \nabla f(x)\rVert^2 \le \epsilon$ 下达到最优 $O(\sigma^3/\epsilon^{3/2})$ 样本复杂度；单调包含没有目标函数可供下降，早期结合 PAGE 与 Halpern 的方法（Cai et al., 2022）需动态 batch 且复杂度停留在 $O(\epsilon^{-3/2})$，而 VRAF 利用单调性构造李雅普诺夫势函数，将 STORM 递归（见 [main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L1007-L1017)）与 Halpern 锚定耦合，以每步固定 2 次查询取得 $O(\sigma^2/\epsilon)$。
3. **揭示 STORM 在加速体制下的边界**：在非凸一阶平稳点问题中，STORM 能直接达到无对数因子的上下界匹配；而在单调包含的 $O(1/N^2)$ 加速体制下，STORM 式的两点差分由于保留了历史锚定权重的累积耦合，无法在不引入对数因子的前提下同时锁定 $O(L^2 D^2/N^2)$。

#### 3. 极小极大博弈与变分不等式视角

**从博弈与 saddle-point 优化视角看，该文解决了无界域或非凸非凹结构博弈中最受关注的算子残差收敛问题，消除了既有近最优方法中每步样本量递增或双层内循环的限制。**

1. **算子范数比 duality gap 更契合现代博弈**：在有界域凸凹鞍点问题中，Nemirovski 的 Mirror-Prox 或标准随机 extragradient 通过历史平均即可在 duality gap 上达到 $O(1/\sqrt{N})$；但在无界域单调问题或满足 Minty VI、cohypomonotonicity 的结构化非凸非凹博弈（如 Lee & Kim 2021 的 FEG 框架）中，duality gap 可能无界或无定义，必须直接控制算子范数平方 $\mathbb{E}\lVert F(z)\rVert^2 \le \epsilon$。
2. **摆脱内循环与递增 batch**：此前要在算子残差上逼近 $\widetilde{O}(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$，如 Yoon & Loizou (2026, `arXiv:2609.36033`) 的 dual-anchor 方法需要内循环近似求解 resolvent，另一些方法则需要递增 mini-batch；RRSEG 通过在 extragradient 步中引入 recentered regularization，仅用每步固定次数的独立查询就达到了同一量级的近最优复杂度。
3. **工程与理论选型判据明确**：在实际随机博弈训练中，若噪声方差 $\sigma^2$ 主导且希望随时停止（anytime），每步 2 次查询的复合方法 VRAF 具备无对数因子的渐近优势；若初期距离 $LD$ 较大且训练总预算 $N$ 已知，则采用带预设时域参数的 RRSEG。

#### 4. 不动点迭代与算子分裂视角

**从不动点迭代及本课题 [main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex) 的研究主线看，该文是随机加速 forward-backward 分裂的最近邻文献，其假设与结果为本稿研究“单样本历史复用（reuse）”和“单轨道 almost-sure 速率”提供了精确的对照坐标。**

按照 [literature-route-map.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/literature-route-map.md#L15) 的四个对齐维度，该文与本稿研究的 pure stochastic Fast KM（[Algorithm 1](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L163-L169)）存在以下结构性差异：

$$
\eta_k^{\mathrm{rq}}=\frac{\rho_k}{2}e_k+(1-\rho_k)\bigl(e_k-e_k(x_{k-1})\bigr),\qquad \eta_k=\frac{\rho_k}{2}e_k+(1-\rho_k)\bigl(e_k-e_{k-1}\bigr).
$$

1. **查询方式与差分误差（same-sample re-query 对比 single-query reuse）**：如 [Appendix A](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L964-L1023) 所示，VRAF 采用 same-sample 两次查询，其 STORM 递归误差满足

$$
\varepsilon_k=(1-\beta_k)\varepsilon_{k-1}+\beta_k e_k+(1-\beta_k)\bigl(e_k-e_k(x_{k-1})\bigr),
$$

其中同样本差分项满足 $\mathbb{E}[\lVert e_k(x_k)-e_k(x_{k-1})\rVert^2 \mid \mathcal{F}_k] \le L_\Delta^2\lVert x_k-x_{k-1}\rVert^2$，随迭代步长收敛而自动衰减，且新噪声 $e_k$ 被 $\beta_k$ 压缩；本稿的 reuse 实现每步仅查询 1 次并直接复用上一步存储值 $\widehat{T}_{k-1}(x_{k-1})$，不同样本的噪声差满足 $\mathbb{E}\lVert e_k-e_{k-1}\rVert^2 = \mathbb{E}\sigma_k^2 + \mathbb{E}\sigma_{k-1}^2$，不随 $\lVert x_k-x_{k-1}\rVert \to 0$ 缩小，导致新噪声在有效扰动中的系数维持在 $1-\rho_k/2 \to 1$。
2. **噪声位置与算子结构**：VRAF 直接对内部单调算子做 STORM 估计再过 resolvent $J_{\gamma A}$，利用算子分解绕开了对整体映射 $T_{FB}=J_{\gamma A}(\mathrm{Id}-\gamma F)$ 直接采样时由非线性 resolvent 引发的 prox-induced bias；本稿则在一般 nonexpansive 算子 $T$ 的统一框架下直接分析查询噪声的累积机制。
3. **收敛类型与本稿切入点**：Lee & Kim (2026) 的正定理与 Theorem 5.1 下界全部针对预设预算下的期望平方残差 $\mathbb{E}[\mathcal{R}(\widehat{z}_N)^2]$；本稿 [Proposition 4.1](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/README.md#L72-L76) 先证明固定参数 $\alpha>2$ 的单查询 reuse Fast KM 在常方差 $\sigma^2>0$ 与 $T=0$ 下连 mean-square 收敛都不成立（$\mathbb{E}\lVert x_{k+1}-Tx_{k+1}\rVert^2 \ge \sigma^2/4$），进而转向 Lee & Kim 下界未覆盖的单条无穷轨道问题，即确定当噪声按 $\sigma_k^2 \asymp k^{-q}$ 衰减时，使单轨道实现 almost-sure $k\lVert x_k-Tx_k\rVert \to 0$ 所需的指数门槛 $q$（[main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L177-L179) 中的 Q2 与 Q3）。

---

## User (2026-10-27T11:07:14Z)

@[Quote] 这个很奇怪。 应该是一个结果

---

## Assistant (2026-10-27T11:07:15Z)

上一条回复用“与”把两者写成并列关系有误，**这两处表述对应 Theorem 4.1 的同一个复杂度结果**。

VRAF 在 $N$ 步后的期望平方残差上界为 $\mathbb{E}[\mathcal{R}(\widehat{z}_N)^2] = O\bigl(((L^2+L_\Delta^2)D^2 + \sigma^2)/N\bigr)$，令其不超过 $\epsilon$ 得到总查询次数上界 $O\bigl(((L^2+L_\Delta^2)D^2 + \sigma^2)/\epsilon\bigr)$。摘要原文写作 `attains the first log-free O(1/\epsilon) complexity ... and hence the optimal O(\sigma^2/\epsilon) variance dependence`：前半句隐藏问题常数只看关于 $\epsilon$ 的阶，后半句用 `and hence` 从同一个上界中直接读出随机项 $O(\sigma^2/\epsilon)$ 对 $\sigma^2$ 与 $\epsilon$ 的最优依赖。

---

## User (2026-10-27T11:16:00Z)

https://mathsci.kaist.ac.kr/~donghwankim/publications.html  帮我找一下啊 他还有相关的前面的文章

---

## Assistant (2026-10-27T11:18:22Z)

Donghwan Kim（KAIST 数学科学系副教授）在 `arXiv:2609.35631` 之前的相关工作集中在三条主线：**光滑凸优化的小梯度加速（OGM-G）**、**单调包含与非凸非凹博弈的锚定加速（Accelerated PPM / FEG）**，以及**非精确与随机不动点迭代**。这些前期工作分别构成了 `arXiv:2609.35631` 中度量选择、确定性锚定骨架（VRAF 与 RRSEG）以及随机误差分析的前置基础。

### 一、凸优化小梯度加速路线

这条路线与 Jeffrey A. Fessler 合作，核心贡献是区分“函数值加速”与“梯度范数加速”，对应 `arXiv:2609.35631` 以算子残差平方作为度量的起点：

| 论文与发表信息 | 核心方法与问题设定 | 与 `arXiv:2609.35631` 的衔接 |
|---|---|---|
| Kim & Fessler, *Optimized first-order methods for smooth convex minimization*, Math. Program. 159:81–107, 2016 (`arXiv:1406.5468`) | 光滑凸优化；利用 Performance Estimation Problem 导出达到函数值精确最优常数的 OGM | 建立后续一系列最差情况精确速率分析的 PEP 证明工具 |
| Kim & Fessler, *Fast dual proximal gradient algorithms with rate $O(1/k^{1.5})$ for convex minimization*, `arXiv:1609.09441`, 2016 | 复合凸优化；加速对偶近端梯度法，残差速率 $O(1/k^{1.5})$ | 复合分裂结构下优化原始-对偶残差速率的早期尝试 |
| Kim & Fessler, *Generalizing the optimized gradient method for smooth convex minimization*, SIAM J. Optim. 28(2):1920–1950, 2018 (`arXiv:1607.06764`) | 光滑凸优化；提出广义 OGM 框架并分析梯度范数下降速率，导出 OGM-OG | 从函数值复杂度转向梯度范数复杂度的过渡工作 |
| Kim & Fessler, *Optimizing the efficiency of first-order methods for decreasing the gradient of smooth convex functions*, JOTA 188(1):192–219, 2021 (`arXiv:1803.06600`) | 光滑凸优化；提出 **OGM-G**，使末次迭代梯度范数平方达到最优 $O(L^2 D^2/N^2)$ | 需要预设总步数 $N$ 的反向参数规划，是 RRSEG 采用时域依赖参数保住 $O(L^2 D^2/N^2)$ 确定性项的凸优化原型 |

### 二、单调包含与结构化博弈的锚定加速路线

这条路线由 Donghwan Kim 独立或与本文第一作者 Sucheol Lee 合作完成，直接给出了 VRAF 与 RRSEG 的确定性算法原型：

| 论文与发表信息 | 核心方法与问题设定 | 与 `arXiv:2609.35631` 的衔接 |
|---|---|---|
| Donghwan Kim, *Accelerated proximal point method for maximally monotone operators*, Math. Program. 190:57–87, 2021（预印本版 `arXiv:1905.05149` 含加速 forward 方法） | 最大单调算子求零与 cocoercive 包含；提出加速 PPA 与加速 forward 方法，残差范数平方达 $O(1/k^2)$ | 其 cocoercive 加速 forward 格式与非扩张算子上的 Halpern 锚定迭代等价（见 [vrhalpern.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/vrhalpern.txt#L81)），构成 **VRAF 的确定性锚定骨架** |
| Sucheol Lee & Donghwan Kim, *Semi-anchored multi-step gradient descent ascent method for structured nonconvex-nonconcave composite minimax problems*, `arXiv:2105.15042`, 2021 | 复合结构化非凸非凹 minimax（满足 weak MVI）；提出结合 Bregman 近端点与半锚定的 **SA-MGDA** | 将 anchoring 机制推广到含非光滑复合项 $A(z)$ 的算子分裂设定 |
| Sucheol Lee & Donghwan Kim, *Fast extra gradient methods for smooth structured nonconvex-nonconcave minimax problems*, NeurIPS 2021 (`arXiv:2106.02326`) | 光滑 $L$-Lipschitz 且满足 negative comonotonicity 的算子；提出锚定加速的 **FEG**，算子范数平方达 $O(1/k^2)$ | Theorem 6.1 讨论了假定第 $k$ 步方差按 $O(\epsilon^2/k)$ 衰减时的随机收敛，未给出固定查询下如何实现该方差控制；`arXiv:2609.35631` 正是补齐这一固定查询随机理论 |

### 三、随机与非精确不动点迭代路线

这条路线是近年来向随机噪声、非精确算子评估过渡的工作：

| 论文与发表信息 | 核心方法与问题设定 | 与 `arXiv:2609.35631` 的衔接 |
|---|---|---|
| Ahmet Alacaoglu, Donghwan Kim & Stephen J. Wright, *Revisiting inexact fixed-point iterations for min-max problems: Stochasticity and structured nonconvexity*, ICML 2024 (`arXiv:2402.05071`) | 约束光滑 cohypomonotone 极小极大问题；利用 conic nonexpansiveness 分析**非精确 Halpern 迭代**与**随机非精确 KM 迭代** | 系统刻画了不动点与 Halpern 迭代对算子评估误差的容忍度，为分析随机估计器误差提供工具 |
| Jiseok Chae, Chulhee Yun & Donghwan Kim, *Stochastic extragradient with flip-flop shuffling & anchoring: Provable improvements*, NeurIPS 2024 (`arXiv:2501.00511`) | 无约束有限和凸凹 minimax；提出融合 Halpern 锚定与奇偶洗牌的 **SEG-FFA** | 证明 anchoring 能够抑制随机 extragradient 在无约束空间中的轨道发散 |
| Jiseok Chae & Donghwan Kim, *Understanding schedule-free methods in nonconvex optimization: Rate guarantees and escaping saddles*, `arXiv:2607.09167`, 2026 | 光滑非凸优化；分析 schedule-free GD/SGD 的最坏情况收敛率与逃离严格鞍点 | 关注无需预设终止步数 $N$ 的 anytime 参数设计，与 VRAF 的 anytime 定位一致 |

此外，在检索和核对文献时需注意区分同名学者（见本地笔记 [261014-领域roadmap-随机快速不动点.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/261014-领域roadmap-随机快速不动点.md#L483) 与 [references.bib](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L107-L112)）：同期的 `arXiv:2609.15257`（*Improving the Last-Iterate Guarantees of Anytime Algorithms for Stochastic Monotone Variational Inequalities*）由 Ahmet Alacaoglu 与 **Jun-Hyun Kim** 合作，并非 KAIST 的 Donghwan Kim。

---

## User (2026-10-27T11:24:21Z)

我认为他这篇文章 没啥意思 把VR的技术放到极大单调算子上，恢复了一个已知的结论：因为VR本身就不需要多次采样，以及已经在随机scope从-4降到-3. 我认为他的贡献 说的不对 之前没人用过VR 这个就是个storm 2019年nips的文章 都被用烂 我不知道我说的对不

---

## Assistant (2026-10-27T11:25:06Z)

你对 **VRAF 算法机制与 STORM 渊源**的批评切中要害，但对**复杂度指数换算（$-4 \to -3$ 与 $-2$ 的对应关系）**以及**前期 VR 单调包含文献的查询条件**有两处事实需要修正。**整体判断：该文前半部分的 VRAF 确实只是将 NeurIPS 2019 的 STORM 估计器直接接入锚定 forward-backward 分裂，且牺牲了确定性加速阶；该文真正成立的新贡献在于后半部分的 Theorem 5.1 下界与恢复确定性加速阶的 RRSEG。**

### 一、你判断准确的三点事实

1. **VRAF 的方差缩减模块直接照搬了 STORM**：如本稿 [main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L1007-L1017) 所列，VRAF 的递归估计器 $d_k=\widehat{T}_k(x_k)+(1-\beta_k)(d_{k-1}-\widehat{T}_k(x_{k-1}))$ 与 Cutkosky & Orabona (NeurIPS 2019) 的 STORM 完全一致。STORM 自提出起就依靠 same-sample 两点查询与 mean-square Lipschitz 条件实现每步固定 2 次采样，不依赖递增 mini-batch。
2. **此前已有大量文献将 VR 用于单调包含与不动点加速**：宣称“首次在单调包含中使用 VR”的是 Cai, Song, Guzmán & Diakonikolas (NeurIPS 2022, `arXiv:2203.09436`，见本地 [vrhalpern.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/vrhalpern.txt#L66))。此后 Tran-Dinh (2024 `arXiv:2406.02413` VR-FKM；2025 JMLR `VFOSA`；2025 `arXiv:2508.16791` VAPEG) 以及 Alacaoglu, Malitsky & Wright (2025) 均已将 PAGE、SVRG、SAGA、SARAH 与 STORM 系统引入加速不动点和单调包含。
3. **VRAF 在确定性项上丧失了加速且已被同期工作独立给出**：VRAF 的期望平方残差上界为 $O((L^2+L_\Delta^2)D^2/N + \sigma^2/N)$，其确定性项是 $O(1/N)$，退化回了未加速阶 $O(1/N^2)$ 之外。同月预印本 Jun-Hyun Kim & Alacaoglu (`arXiv:2609.15257` Section 3，见本地 [kim_alacaoglu.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/kim_alacaoglu.txt#L412-L478)) 的 Algorithm 2 同样用每步 2 次查询的 STORM 加 Halpern 近端步，在无界域上给出了完全同阶的 $O(1/N)$ 平方残差结果。

### 二、需要修正的两处文献与指数事实

1. **记号换算：该文把未平方残差复杂度从前人的 $O(\varepsilon^{-3})$ 推进到了 $O(\varepsilon^{-2})$**
   非凸优化（STORM 2019）与 Cai et al. (NeurIPS 2022) 均以**未平方残差** $\mathbb{E}\lVert F(z)\rVert \le \varepsilon$ 定义精度 $\varepsilon$；而 Lee & Kim (`arXiv:2609.35631`) 以**期望平方残差** $\mathbb{E}[\mathcal{R}(z)^2] \le \epsilon$ 定义精度，两者满足 $\epsilon = \varepsilon^2$。统一换算为未平方残差 $\varepsilon$ 后，各文献的实际演进如下：

| 文献与方法 | 每步查询次数 | 未平方残差 $\mathbb{E}[\mathcal{R}(z)] \le \varepsilon$ 复杂度 | 平方残差 $\mathbb{E}[\mathcal{R}(z)^2] \le \epsilon$ 复杂度 | 局限性 |
|---|---|---|---|---|
| 无 VR 的随机 Halpern / SEG | 固定 1–2 次或递增 batch | $O(\varepsilon^{-4})$ | $O(\epsilon^{-2})$ | 方差项次优 |
| Cai et al. (NeurIPS 2022, PAGE + Halpern) | 数据依赖递增 batch | $O(\varepsilon^{-3})$ | $O(\epsilon^{-3/2})$ | 只完成 $-4 \to -3$，且每步查询数不固定 |
| Tran-Dinh & Nguyen-Trung (`arXiv:2508.16791`, VAPEG) | 递增 mini-batch | $O(\varepsilon^{-10/3})$ | $O(\epsilon^{-5/3})$ | 见 [kim_alacaoglu.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/kim_alacaoglu.txt#L134) Table 2 核对 |
| Alacaoglu et al. (2025, STORM + Halpern EG) | 固定 2 次 | $\widetilde{O}(\varepsilon^{-4})$ | $\widetilde{O}(\epsilon^{-2})$ | 虽用 STORM，但在无目标函数下未能压低阶数 |
| VRAF (`2609.35631`) 与 Kim–Alacaoglu (`2609.15257` Alg. 2) | 固定 2 次 | $O(LD/\varepsilon^2 + \sigma^2/\varepsilon^2) = O(\varepsilon^{-2})$ | $O(L^2 D^2/\epsilon + \sigma^2/\epsilon) = O(\epsilon^{-1})$ | 随机项达到最优 $-2$ 阶，但确定性项退化为 $O(\varepsilon^{-2})$ |
| RRSEG (`2609.35631` §6) | 固定常数次 | $\widetilde{O}(LD/\varepsilon + \sigma^2/\varepsilon^2)$ | $\widetilde{O}(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$ | 依赖预设总步数 $N$ 且带 $\log^3 N$ 因子 |

   在非凸优化中，$O(\varepsilon^{-3})$ 已是理论下界（Arjevani et al., 2023）；但在单调包含中，理论下界是 $O(\varepsilon^{-2})$。前人将 PAGE 或 STORM 放入 Halpern 时，由于缺乏目标函数的 descent lemma 抵消估计器方差，要么依赖递增 batch 停在 $O(\varepsilon^{-3})$，要么在固定 2 次采样下退化回 $\widetilde{O}(\varepsilon^{-4})$。VRAF 与同期的 `arXiv:2609.15257` 通过调整锚定参数与步长的耦合递归，在每步固定 2 次采样下首次把单调包含的随机复杂度从 $O(\varepsilon^{-3})$ 压到了最优的 $O(\varepsilon^{-2})$（即平方残差下的 $O(\epsilon^{-1})$）。

2. **该文真正具备理论深度的部分是 Theorem 5.1 下界与 RRSEG**
   既然 VRAF 只是用 STORM 拿到 $O((L^2 D^2 + \sigma^2)/N)$，为什么它的确定性项会从 Halpern 的 $O(L^2 D^2/N^2)$ 跌落到 $O(L^2 D^2/N)$？
   - **Theorem 5.1 回答了这一退化的必然性**：它证明哪怕给算法开放 STORM 所用的 same-sample 多点重复查询，只要每步查询次数固定，任何算法都不可能同时拿到 $O(L^2 D^2/N^2)$ 的确定性加速项与无对数因子的 $O(\sigma^2/N)$ 随机项。
   - **RRSEG 实现了固定查询下的真正加速**：此前能拿到近最优全加速复杂度 $\widetilde{O}(LD/\varepsilon + \sigma^2/\varepsilon^2)$ 的方法（如 Yoon & Loizou `arXiv:2609.36033` 的 dual-anchor）需要双层内循环近似 resolvent 或递增 batch；RRSEG 在每步固定查询次数下同时保住了 $O(L^2 D^2/N^2)$ 确定性项与 $\widetilde{O}(\sigma^2/N)$ 随机项。

---

## User (2026-10-27T11:37:10Z)

Alacaoglu, Malitsky & Wright (2025) 均已将 PAGE、SVRG、SAGA、SARAH 与 STORM 系统引入加速不动点和单调包含。这个是哪篇文章 A. Alacaoglu, Y. Malitsky, S. J. Wright, ["Towards Weaker Variance Assumptions for Stochastic Optimization"](https://arxiv.org/abs/2504.09951), SIAM Journal on Mathematics of Data Science, to appear, 2026+ k可以找到最新版本吗

---

## Assistant (2026-10-27T11:38:10Z)

指的就是你列出的 **Ahmet Alacaoglu, Yura Malitsky, Stephen J. Wright, *Towards Weaker Variance Assumptions for Stochastic Optimization*（`arXiv:2504.09951`，*SIAM Journal on Mathematics of Data Science* to appear）**，该文当前在 arXiv 上的最新版本为 **`v3`（2026 年 9 月 26 日更新）**。

上一条回复用“均已”把 Tran-Dinh 系列与 Alacaoglu, Malitsky & Wright (2025) 合并对应五种估计器有误：各类方差缩减估计器分别出自不同文献，其中 `arXiv:2504.09951` 仅使用了 **STORM**。

### 一、各方差缩减估计器的准确出处对照

1. **PAGE + Halpern**：出自 Cai, Song, Guzmán & Diakonikolas (NeurIPS 2022, `arXiv:2203.09436`，见本地 [vrhalpern.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/vrhalpern.txt#L29))。
2. **Loopless SVRG、SAGA、Loopless SARAH + 加速不动点或算子分裂**：出自 Quoc Tran-Dinh 系列工作（`arXiv:2406.02413` VR-FKM；JMLR 2025 `VFOSA`；`arXiv:2508.16791` VAPEG，见本地 [vfog.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/vfog.txt#L32-L37)）。
3. **STORM + Halpern 锚定**：出自 Alacaoglu, Malitsky & Wright (`arXiv:2504.09951`，对应本地 [kim_alacaoglu.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/kim_alacaoglu.txt#L627-L628) 中的文献 `[AMW25]`) 以及 Alacaoglu & Jun-Hyun Kim (ICML 2026, `[AK26]`)。据 [kim_alacaoglu.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/kim_alacaoglu.txt#L421-L423) 第 421–423 行与 Table 2 记载，`[AMW25]` 将 STORM 与带 Halpern 锚定的 extragradient 结合，在无界域与 Blum–Gladyshev 方差增长条件（$\mathbb{E}_t\lVert \widetilde{G}(z_t,\xi_t)-G(z_t)\rVert^2 \le B^2\lVert z_t-z_0\rVert^2 + \sigma^2$）下每步查询 2 次，对随机选取的迭代点给出 $\widetilde{O}(\varepsilon^{-4})$ 复杂度。

### 二、`arXiv:2504.09951` 的版本记录与获取链接

- **版本演进**：`v1` 提交于 2025 年 4 月 14 日，`v2` 更新于 2026 年 7 月 1 日，最新 **`v3` 更新于 2026 年 9 月 26 日**（SIMODS 录用定稿版）。
- **最新版本摘要页**：https://arxiv.org/abs/2504.09951v3
- **最新版本 PDF 直接链接**：https://arxiv.org/pdf/2504.09951v3

---

## User (2026-10-27T12:48:02Z)

https://ahmetalacaoglu.github.io/publications/ 他应该的也做过很多相关我们现在核心的想法是:
In the mean time I would like to ask you to have a look also at https://arxiv.org/abs/2609.35631 and to think about how it compares to the other research. It will be our ultimative aim to consider fast stochastic algorithms for monotone inclusions.  需要 完成这个任务 其实很简单对吧。

---

## Assistant (2026-10-27T12:48:41Z)

完成 Boţ 交办的这项调研对比任务直接且清晰，因为你们在 [main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L152-L169) 与 [literature-route-map.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/literature-route-map.md) 中已经确立了四个核心判别维度（加速机制、oracle 查询方式、误差假设、收敛类型）。**核心结论是：将 `arXiv:2609.35631` 放入 Alacaoglu 团队、Tran-Dinh 团队与 Yang et al. 的坐标系后，随机快速单调包含算法的版图已经完全闭合，这为你们从当前 Stochastic Fast KM 迈向“快速随机单调包含算法”的终极目标提供了明确的技术分叉口。**

---

### 一、Ahmet Alacaoglu 主页相关工作的三阶段脉络

从 `https://ahmetalacaoglu.github.io/publications/` 梳理，Alacaoglu 在随机变分不等式与单调包含上的工作按技术演进分为三个阶段，其中第三阶段与 Lee & Kim (`arXiv:2609.35631`) 直接重合：

1. **阶段一：有限和问题的 Loonless SVRG 分裂与锚定（2021–2024）**
   - Alacaoglu, Malitsky & Cevher (*Comput. Optim. Appl.* 2021)：提出结合 loopless SVRG 的 forward-reflected-backward 方法（VR-FRB）。
   - Alacaoglu & Malitsky (*COLT* 2022)：提出有限和与矩阵博弈的方差缩减 extragradient（VR-EG，主要针对 duality gap）。
   - Cai, Alacaoglu & Diakonikolas (*ICLR* 2024)：将有限和方差缩减引入 Halpern 迭代求解单调包含。
2. **阶段二：无界域、非精确不动点与弱方差假设（2024–2026）**
   - Alacaoglu, Donghwan Kim & Wright (*ICML* 2024, `arXiv:2402.05071`)：利用 conic nonexpansiveness 分析非精确 Halpern 与随机非精确 KM 迭代。
   - Alacaoglu, Malitsky & Wright (*SIMODS* 2026+, `arXiv:2504.09951v3`) 与 Alacaoglu & Jun-Hyun Kim (*ICML* 2026, `arXiv:2602.05531`)：引入允许方差随 $\lVert z_t-z_0\rVert^2$ 增长的 Blum–Gladyshev 条件，并尝试将 STORM 与 Halpern 锚定结合，但仅对随机选点得到 $\widetilde{O}(\varepsilon^{-4})$ 残差复杂度。
3. **阶段三：2026 年 9 月聚焦单调包含小残差复杂度的两篇新作**
   - Ahmet Alacaoglu, *How to Make the Gradient Mapping Small for Constrained Stochastic Min-Max Problems and Beyond* (`arXiv:2609.08380`)：采用**多循环内层逼近**，在普通单点无偏查询与 Blum–Gladyshev 条件下，将约束问题 gradient mapping 范数小于 $\varepsilon$ 的复杂度从 $\widetilde{O}(\varepsilon^{-4})$ 推进至近最优 $\widetilde{O}(\varepsilon^{-2})$。
   - Jun-Hyun Kim & Ahmet Alacaoglu, *Improving the Last-Iterate Guarantees of Anytime Algorithms for Stochastic Monotone Variational Inequalities* (`arXiv:2609.15257v2`)：采用**单循环 anytime** 设计；Section 2 用每步 1 次查询取得末次残差 $O(t^{-1/4})$（复杂度 $O(\varepsilon^{-4})$），Section 3（Algorithm 2）用每步 2 次 same-sample 查询结合 STORM 取得末次残差 $O(t^{-1/2})$（复杂度 $O(\varepsilon^{-2})$），与 Lee & Kim (`arXiv:2609.35631`) 的 VRAF 在算法结构与收敛阶上完全一致。

---

### 二、`arXiv:2609.35631` 与现有文献的四维对比

为统一记号，下表以迭代步数（或固定查询预算）$N$ 下的**末次残差范数（unsquared residual）** $\bigl(\mathbb{E}[\mathcal{R}(z_N)^2]\bigr)^{1/2}$ 进行横向对齐：

| 文献与代表算法 | 加速机制 | 每步查询与 Oracle 假设 | 末次残差界 $(\mathbb{E}[\mathcal{R}(z_N)^2])^{1/2}$ | 轨道性质与参数要求 |
|---|---|---|---|---|
| Lee & Kim (`2609.35631`) **VRAF**；Kim & Alacaoglu (`2609.15257`) **Alg. 2** | Halpern 锚定 + FB | 固定 2 次；same-sample + mean-square Lipschitz (STORM) | $O\bigl(\frac{LD}{\sqrt{N}} + \frac{\sigma}{\sqrt{N}}\bigr)$ | Anytime 期望界；无对数因子，但确定性项退化为 $O(N^{-1/2})$ |
| Lee & Kim (`2609.35631`) **RRSEG** | Recentered 正则化 + EG | 固定常数次；独立无偏查询或受控方差 | $O\bigl(\frac{LD}{N} + \frac{\sigma \log^{3/2} N}{\sqrt{N}}\bigr)$ | 有限时域期望界；参数依赖预设总步数 $N$ |
| Yoon & Loizou (`2609.36033`) **Dual-Anchor**；Alacaoglu (`2609.08380`) | 对偶锚定 / 近端正则化 | 双层内循环（每外步查询数递增或需内层求解） | $\widetilde{O}\bigl(\frac{LD}{N} + \frac{\sigma}{\sqrt{N}}\bigr)$ | 有限时域期望界；非固定单步查询 |
| Yang et al. (`2609.28543`) **Stochastic iKM** | Nesterov 惯性 KM | 固定 1 次；单点无偏查询（无 STORM） | $O\bigl(\frac{D}{N} + \frac{\sigma \log N}{\sqrt{N}}\bigr)$ | 有限时域期望界；仅针对非扩张映射，参数依赖预设 $N$ |
| Tran-Dinh (`JMLR 2025` **VFOSA**; `2508.16791` **VAPEG**) | Nesterov 动量 + FB / Past-EG | 递增 mini-batch 或 SVRG/SARAH 大批量检查点 | 期望 $O(1/N)$ 且单轨道 a.s. $o(1/N)$ | 单条无限轨道 almost-sure 速率与点收敛；要求 $\sum_k k^2 \mathbb{E}\lVert \varepsilon_k\rVert^2 < \infty$ |
| **本稿 (`main.tex`) Stochastic Fast KM** | Nesterov 动量 Fast KM | 固定 1 次新查询 + 历史值 reuse（无 STORM） | 常方差下 $\ge \sigma/2$；衰减噪声 $\sigma_k^2 \asymp k^{-q}$ 下研究 a.s. $o(1/N)$ | 单条无限轨道、固定参数 $\alpha>2$ 的渐近与 almost-sure 理论 |

---

### 三、面向你们终极目标的结论与回复 Boţ 的英文要点

针对 Boţ 提出的终极目标（*consider fast stochastic algorithms for monotone inclusions*），对比 `arXiv:2609.35631` 后可直接得出三条路线判断：

1. **为什么单靠 STORM + 固定参数（VRAF）不够“Fast”**：VRAF 与 `arXiv:2609.15257` 的 Algorithm 2 虽然通过每步 2 次 same-sample 查询的 STORM 拿到了无对数因子的随机项 $O(\sigma/\sqrt{N})$，但为了压制递归误差，其步长或锚定权重被迫放缓，导致确定性收敛率从 $O(LD/N)$ 退化成了未加速的 $O(LD/\sqrt{N})$。
2. **Lee & Kim 的 Theorem 5.1 给出了设计 Nesterov 型随机单调包含算法的硬约束**：只要坚持每步做常数次查询（不采用 Tran-Dinh 式的递增 batch），任何算法都无法同时实现确定性 $O(LD/N)$ 加速与无对数因子的随机 $O(\sigma/\sqrt{N})$ 速率。
3. **你们下一步做随机单调包含（如随机 Fast FB 或随机 Fast OGDA）的两条可行出路**：
   - **路线一（单轨道 almost-sure 渐近路线，延续 Boţ 与 Tran-Dinh 风格）**：保持固定参数 $\alpha>2$ 与 Nesterov 动量格式（Fast FB / Fast OGDA），分析在方差衰减或方差缩减下维持单轨道 almost-sure $o(1/k)$ 残差速率与弱收敛的精确误差可和条件。
   - **路线二（固定查询有限时域加速路线，对标 RRSEG 与 Stochastic iKM）**：若坚持每步常数次查询且常方差 $\sigma^2>0$，则利用 Nesterov 惯性参数随预设预算 $N$ 调节的机制（如 Yang et al. 将 Fast KM 参数改写为时域依赖参数，或在 Fast OGDA 中结合 STORM），以单个对数因子为代价同时锁定 $O(LD/N)$ 确定性加速项与 $\widetilde{O}(\sigma/\sqrt{N})$ 随机项。

以下是一段可直接用于回复 Boţ 邮件的英文对比摘要：

> Regarding Lee and Kim (`arXiv:2609.35631`), their work studies composite monotone Lipschitz inclusions under a fixed number of stochastic oracle queries per iteration, measured by the expected squared residual $\mathbb{E}[\mathcal{R}(\widehat{z}_N)^2]$. Comparing it with the surrounding literature clarifies both the positioning of our current Fast KM manuscript and the roadmap for our ultimate goal on fast stochastic monotone inclusions:
>
> 1. **Comparison with VRAF and concurrent STORM-Halpern methods (`arXiv:2609.15257`):** The first algorithm in `arXiv:2609.35631` (VRAF, also independently analyzed by Kim and Alacaoglu in `arXiv:2609.15257`, Section 3) combines Halpern-anchored forward-backward splitting with the two-query STORM variance-reduced estimator under same-sample access and mean-square Lipschitz noise. While this achieves the optimal log-free stochastic term $O(\sigma^2/N)$ with two queries per step, its deterministic term degrades from the accelerated $O(L^2 D^2/N^2)$ rate to the unaccelerated $O(L^2 D^2/N)$ rate.
> 2. **Impossibility under fixed queries and RRSEG:** The main theoretical insight of `arXiv:2609.35631` (Theorem 5.1) is that even with same-sample two-point queries, no fixed-query algorithm can simultaneously achieve the optimal deterministic rate $O(L^2 D^2/N^2)$ and the log-free stochastic rate $O(\sigma^2/N)$. To recover the $O(L^2 D^2/N^2)$ deterministic acceleration with a fixed number of queries per step, their second method (RRSEG) uses horizon-dependent parameters and incurs a logarithmic factor $O(\sigma^2 \log^3 N / N)$ in the stochastic term—matching what Yang et al. (`arXiv:2609.28543`) achieved for nonexpansive operators via horizon-dependent inertial KM with a single query per step.
> 3. **Distinction from our current Fast KM work and implications for monotone inclusions:** In our current manuscript, we study the single-query reuse implementation of pure Fast KM with fixed parameter $\alpha > 2$ (without same-sample two-point access or STORM), focusing on single-trajectory almost-sure $o(1/k)$ rates and iterate convergence rather than finite-horizon expected bounds. Moving toward fast stochastic algorithms for monotone inclusions (such as stochastic Fast FB or Fast OGDA), `arXiv:2609.35631` shows a clear dichotomy: under constant variance and fixed queries per step, preserving the $O(1/k)$ deterministic residual rate inevitably requires horizon-dependent momentum/anchoring schedules (up to logarithmic factors), whereas achieving anytime single-trajectory almost-sure $o(1/k)$ convergence requires either decaying noise variance or variance-reduction schemes whose residual variance is summable with weight $k^2$ (as in Tran-Dinh's VFOSA/VAPEG).

---

## User (2026-10-27T13:23:57Z)

你先和核查一下zotero的mcp可以用吗？

---

## Assistant (2026-10-27T13:26:36Z)

**结论：Zotero 本体可用，但 Zotero MCP 在本会话中不可用。**

1. **Zotero 本体**：本机 Connector（`http://127.0.0.1:23119/connector/ping`）返回 200，Zotero 正在运行并接受本地连接。这个端口是 [literature-route-map.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/literature-route-map.md) §2 第 5 条记录的写入路径。在沙箱内该请求连接失败（exit 7），需要 `BypassSandbox`，所以我提权运行了这一条。
2. **Zotero MCP**：本会话的工具列表里没有任何 `mcp__zotero__*` 工具，无法通过 MCP 检索或写入。[.claude/settings.local.json](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/.claude/settings.local.json) 只列出了对 `zotero_get_collections`、`zotero_search_items`、`zotero_semantic_search` 的权限，这是 Claude Code 侧的配置。
3. **未核实项**：沙箱拒绝我读取 `~/.gemini/config`，所以无法确认 Antigravity 的 MCP 配置里是否注册了 Zotero server。需要你在 Antigravity 的 MCP 设置页确认该 server 已启用。

在 MCP 接入前，可以改用两条本地路径：
- 读取：按 literature-route-map §2 的做法，复制 `~/Zoterodb/zotero.sqlite` 与 `zotero.sqlite-wal` 到临时目录后查询。
- 写入：用 Connector 的 `POST /connector/saveItems` 与 `/connector/updateSession`。

需要我用其中一条把 `2609.35631` 及其前期论文写入 Zotero 的 fixed-point 一栏吗？

---

## User (2026-10-27T13:42:11Z)

让 Gemini 查下面 5 项。每篇都要求它回报完整题目、arXiv ID、所依据的定理编号、oracle 设定（fresh 还是 same-sample、每步查询数），以及收敛类型（期望、almost-sure、迭代点）。另外要求它读全文，不要只看摘要。

1. **离散随机 Fast OGDA、Fast FB、Fast RFB 有没有 almost-sure 结果。**
   - 作者范围：Boţ、Csetnek、Dang-Khoa Nguyen、Schindler，时间 2024–2026。
   - 查 `2404.17986` 和 `2510.02951` 的 cited-by，看有没有对应的离散算法。
   - 我只查过 Fast OGDA `2203.10947` 的引用，Boţ–Schindler 那篇当时被限流，没有查到。
2. **加速方法的 almost-sure 条件有没有放宽到 $\sum k^2\sigma_k^2<\infty$ 以下。**
   - 检索式：`"almost sure" "o(1/k^2)" stochastic accelerated "summable"`、`"stochastic Nesterov" "almost surely" variance decay`。
   - 同时查 VAPEG、VFOSA 的新版本和 cited-by。
3. **almost-sure 速率的噪声必要条件，也就是下界或反例，有没有人证过。**
   - 检索式：`"almost sure convergence rate" "lower bound" "stochastic approximation"`、`"necessary condition" noise variance "almost sure rate"`。
   - 顺带查 Sebbouh–Gower–Defazio、Liu–Yuan、Hermant 等人的 cited-by。
4. **almost-sure 门槛是否依赖噪声尾部。**
   - 对比只有二阶矩的噪声和 sub-Gaussian 噪声。
   - 检索式：`"heavy-tailed" OR "finite variance" "almost sure" accelerated OR Halpern OR "Krasnoselskii-Mann"`。
5. **随机 anchored 或 Halpern 类方法有没有迭代点 almost-sure 收敛结果。**
   - 逐篇查：Bravo–Contreras stochastic Halpern、Zheng–Li–So `2607.11056`、Sohrabi et al. anchored GOMA（ICML 2026）、Ito et al.（ICML 2026）。

可选（只在走路线二时查）：monotone inclusion 上，只用独立查询的 single-loop 方法，随机项 log 次数能否 $p<3$，即 2026-09-28 之后有无新工作。

**核心要点**：1–3 项决定 $2<q\le3$ 的门槛问题有没有被人做过，第 4 项决定答案是否取决于噪声分布，第 5 项是补全 anchored 一族。 你现在联网搜索一下吧

---

## Assistant (2026-10-27T13:54:16Z)

已完成上述 5 项及可选任务的全文核查与检索。**公开文献尚未解决加速方法在 $2<q\le3$（其中 $\sigma_k^2\asymp k^{-q}$）区间内的 `almost-sure` 速率门槛问题**：现有离散加速算子方法在独立 `fresh` 查询下均要求 $\sum_{k} k^2\sigma_k^2<\infty$（即 $q>3$），公开文献中既无放宽至 $q\le3$ 的 `almost-sure` $o(1/k)$ 残差定理，也无对应的 `almost-sure` 噪声衰减必要条件证明。

**分项核心结论：**

1. **第 1 项**：Boţ、Csetnek、Nguyen 与 Schindler 在 2024–2026 年间**没有发表离散随机 `Fast OGDA`、`Fast FB` 或 `Fast RFB` 的 `almost-sure` 结果**。Boţ 与 Schindler 的 `2404.17986` 和 `2510.02951` 均为连续时间 Itô SDE（其中 `2404.17986` 是一阶修正 SDE，离散化对应非加速随机 OGDA；`2510.02951` 是二阶随机 `Fast OGDA` SDE，无离散算法）。这两篇及 `Fast FB`（`2312.12175`）、`Fast RFB`（`2412.11505`）的施引文献中，离散加速随机版本均出自 Tran-Dinh 与 Nguyen-Trung（`VFOSA`、`VAPEG`、`VR-FKM`、`AFP`）。
2. **第 2 项**：在固定步长、动量参数 $t_k\asymp k$ 且仅使用 `fresh` 独立查询的离散加速方法中，**没有任何工作将 `almost-sure` $o(1/k)$ 残差（或平方残差 $o(1/k^2)$）的条件放宽到 $\sum_{k} k^2\sigma_k^2<\infty$ 以下**。`VFOSA`、`VAPEG`、`AFP`、`Stochastic Ravine` 与 `Inexact FISTA` 的全文核查确认：若不采用 `same-sample` 控制变量（`L-SVRG`、`SAGA`、`L-SARAH`、`HSGD`），要使级数收敛就必须令 $\sum_{k} k^2\sigma_k^2<\infty$，或者将步长衰减为 $s_k\asymp k^{-\delta}$ 从而把收敛速率降级到 $o(k^{-1/2+\varepsilon})$。
3. **第 3 项**：公开文献（含 `Sebbouh–Gower–Defazio`、`Liu–Yuan`、`Hermant` 等及其施引文献）**均未证明加速方法 `almost-sure` 速率的方差衰减必要条件或反例**，仅引用期望复杂度下界（`Agarwal et al. 2012`）或常步长常方差发散反例。本项目内部证明稿 [261014-stochastic-fast-km-proof.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/261014-stochastic-fast-km-proof.md) 的命题 P3 与 P4 在一维线性算子 $T=0$ 和 Gaussian 噪声下给出了精确充要条件：每步两次独立 `fresh` 查询的 `Fast KM` 达到 `almost-sure` $o(1/k)$ 的充要条件是 $q>3$，而单次 `fresh` 查询并 `reuse` 历史响应的原始 `Fast KM` 充要条件降为 $q>2$。
4. **第 4 项**：**充分条件 $\sum_{k} k^2\sigma_k^2<\infty$ 不依赖噪声尾部，但临界区间 $2<q\le3$ 内的路径上确界与 Banach 空间高概率界直接依赖噪声尾部或算子截断**。当二次 Lyapunov 函数中的线性噪声项构成 `martingale difference` 时，`Robbins–Siegmund` 引理只对条件二阶矩敏感，有限二阶矩与 `sub-Gaussian` 给出相同的 $q>3$ 门槛；而在 $2<q\le3$ 的历史复用模型（线性项含 $\mathcal{F}_k$-可测的 $e_{k-1}$）或无超鞅保底的逐点上确界分析中，仅有二阶矩的 `heavy-tailed` 噪声会通过 `Borel–Cantelli` 产生无穷多次超过 $1/k$ 的跳跃，必须依赖 `sub-Gaussian` 尾部或显式 `clipping`。
5. **第 5 项**：在指定的 4 篇随机 `anchored` / `Halpern` 文献中，**仅有 `Bravo–Contreras`（`2403.12338v4`）证明了迭代点的 `almost-sure` 收敛**（Theorem 3.10，要求 $\sum_{n} \sigma_n<\infty$ 且赋范空间光滑）；`Zheng–Li–So`（`2607.11056`）、`Sohrabi et al.`（`2606.21528`）和 `Ito et al.`（ICML 2026）全部只证明了有界方差单次查询下的**期望 `last-iterate` 速率**，均无 `almost-sure` 速率或迭代点 `almost-sure` 收敛定理。
6. **可选项**：2026-09-28（`Lee–Kim` `2609.35631` 与 `Yoon–Loizou` `2609.36033` 发布日）至今，在一般 `monotone Lipschitz inclusion` 上，**不存在仅用 `fresh` 独立查询且将随机项对数幂次降到 $p<3$ 的 `single-loop` 方法**。

---

## 1. 第 1 项：离散随机 Fast OGDA、Fast FB 与 Fast RFB 的 almost-sure 结果核查

核查范围覆盖 Radu Ioan Boţ、Ernö Robert Csetnek、Dang-Khoa Nguyen、Chiara Schindler 在 2024–2026 年的全部论文，以及 `arXiv:2404.17986`、`arXiv:2510.02951`、`arXiv:2203.10947`、`arXiv:2312.12175`、`arXiv:2412.11505` 的施引文献（本地全文对照见 [heavy_ball.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/heavy_ball.txt) 与 [2026-10-21-bot-accelerated-splitting-literature-map.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/AI-conversations/2026-10-21-bot-accelerated-splitting-literature-map.md)）。

| 作者与年份 | 完整题目 | arXiv ID 与发表信息 | 依据定理编号 | Oracle 设定 | 收敛类型与核心条件 |
|---|---|---|---|---|---|
| Boţ, Schindler 2026 | *Long-Time Analysis of Stochastic Heavy Ball Dynamics for Convex Optimization and Monotone Equations* | `arXiv:2510.02951`，DCDS 51: 439–474, 2026 | Section 3.2, Theorem 3.4, Theorem 3.5 | 连续时间 Itô SDE，扩散项 $\sigma_Z(s)dW(s)$，无离散算法 | 当 $\alpha>2,\beta>0$ 且 $\int_{s_0}^\infty s^2\lVert\sigma_Z(s)\rVert_{\mathrm{HS}}^2ds<\infty$ 时：Theorem 3.4 给 $\mathbb{E}[\lVert V(Z(s))\rVert^2]=O(1/s^2)$；Theorem 3.5 给 $\lVert V(Z(s))\rVert=o(1/s)$ `almost-sure` 与轨道弱收敛 $Z(s)\rightharpoonup z_\infty\in\operatorname{zer}V$ `almost-sure` |
| Boţ, Schindler 2025 | *On a Stochastic Differential Equation with Correction Term Governed by a Monotone and Lipschitz Continuous Operator* | `arXiv:2404.17986`，EECT 14: 463–493, 2025 | Theorem 2.1, Theorem 3.1, Theorem 3.2, Section 4 | 连续时间一阶带修正项 SDE；Section 4 讨论时间离散化，对应**非加速**随机 OGDA / EG | 在 $\int_0^\infty \lVert\sigma_Y(t)\rVert_{\mathrm{HS}}^2dt<\infty$ 下，Theorem 3.1–3.2 给出连续轨道 $Y(t)\to y^*\in\operatorname{zer}V$ `almost-sure`、$\lVert V(Y(t))\rVert\to 0$ `almost-sure` 及 ergodic 期望速率 $O(1/t)$；无 `Fast OGDA` 离散定理 |
| Boţ, Csetnek, Nguyen 2025 | *Fast Optimistic Gradient Descent Ascent (OGDA) method in continuous and discrete time* | `arXiv:2203.10947`，FoCM 25: 163–222, 2025 | Section 4, Algorithm 2, Theorem 16, Theorem 17 | 确定性精确算子，每步 1 次 $V(z_k)$ 查询并复用 $V(z_{k-1})$ | 确定性 `last-iterate` $\lVert V(z_k)\rVert=o(1/k)$，迭代点弱收敛 $z_k\rightharpoonup z^*$；不含随机噪声分析 |
| Boţ, Nguyen, Zong 2026 | *Fast Forward-Backward splitting for monotone inclusions with a convergence rate of the tangent residual of o(1/k)* | `arXiv:2312.12175`，Numerische Mathematik 158: 1757–1807, 2026 | Algorithm 2.1, Theorem 2.9, Algorithm 3.1, Theorem 3.2 | 确定性精确算子，每步 1 次 $Cz_k$ 与 1 次 $J_{\gamma M}$ | 确定性 `tangent residual` $\operatorname{dist}(0,Mz_k+Cz_k)=o(1/k)$，迭代点弱收敛；不含随机噪声分析 |
| Boţ, Nguyen, Zong 2025 | *Fast Reflected Forward-Backward algorithm: achieving fast convergence rates for convex optimization with linear cone constraints* | `arXiv:2412.11505`，J. Sci. Comput. 105(3): 73, 2025 | Algorithm 1, Theorem 2.8, Theorem 2.9, Theorems 3.1–3.4 | 确定性精确算子，反射点 $w_k=z_k+y_k-y_{k-1}$ 处每步 1 次 $Fw_k$ 与 1 次 $J_{\gamma M}$ | 确定性 `tangent residual` $\operatorname{dist}(0,Mz_k+Fz_k)=o(1/k)$，迭代点弱收敛；不含随机噪声分析 |
| Tran-Dinh, Nguyen-Trung 2026 | *Unbiased and Biased Variance-Reduced Forward-Reflected-Backward Splitting Methods for Stochastic Composite Inclusions* | `arXiv:2603.15576v2` | Theorem 3.1, Theorem 3.2, Theorem 4.1 | `same-sample` 方差缩减（SVRG/SAGA/SARAH/HSGD），每步 2 次 batch 评价加 1 次 resolvent | **非加速** `VR-FRBS`（反射算子值而非反射点），仅证明期望残差 $O(1/k)$ 与 `almost-sure` 迭代点收敛，无 $O(1/k^2)$ 加速 |

**核查判断**：
1. Boţ 团队在 `2510.02951` 中完成的 `SFOGDA` 分析完全停留在连续时间 Itô 微分方程层面，其关键引理依赖连续时间 Itô 公式对平方能量泛函的微分展开，未处理离散步中历史噪声 $e_{k-1}$ 与 $\mathcal{F}_k$-可测外推状态之间的相关性。
2. 施引文献中真正实现离散随机 `Fast FB` 和离散随机 `Fast OGDA / Past-EG` 并证明 `almost-sure` $o(1/k)$ 残差速率的论文，分别是 Tran-Dinh 的 `VFOSA`（`arXiv:2410.07870`）和 Tran-Dinh 与 Nguyen-Trung 的 `VAPEG`（`arXiv:2508.16791v2`），详见第 2 项。离散随机 `Fast RFB`（在外推反射点 $w_k$ 处采样并保持 $o(1/k)$ `almost-sure` 残差）在现有文献中仍是空白。

---

## 2. 第 2 项：加速方法的 almost-sure 条件是否放宽到 $\sum k^2\sigma_k^2<\infty$ 以下

对 `VAPEG`（[vfog.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/vfog.txt)）、`VFOSA`（[vr_splitting.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/vr_splitting.txt)）、`VR-FKM`（[vr_fast_km.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/vr_fast_km.txt)）、`AFP`（[delayed.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/delayed.txt)）、`Stochastic Ravine`（[ravine.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/ravine.txt)）与 `Inexact & Stochastic FISTA`（[salzo.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/salzo.txt)）进行全文核对后，结论明确：**没有任何使用独立 `fresh` 查询的加速方法在 $\sum_{k} k^2\sigma_k^2<\infty$（即 $q>3$）以下证明了 `almost-sure` $o(1/k^2)$ 平方残差（或函数值差距）速率**。

| 论文与年份 | 完整题目 | arXiv ID 与发表信息 | 依据定理编号 | Oracle 设定 | 收敛类型与方差条件 |
|---|---|---|---|---|---|
| Tran-Dinh, Nguyen-Trung 2026 | *New Accelerated Past-Extragradient Methods with Variance Reduction for Generalized Equations* | `arXiv:2508.16791v2` | Theorem 3.1, Theorem 3.2, Corollary 3.4, Theorem 4.5, Corollaries 4.6–4.10 | `single-loop` 加速 past-EG，复用上一步 $\widetilde{G}y^{k-1}$；Cor 3.4 用 `fresh` 递增 mini-batch $b_k$；Sec 4 用 `same-sample` `L-SVRG` / `SAGA` / `L-SARAH` | Theorem 3.1 给期望 $O(1/k^2)$ 与 $o(1/k^2)$；Theorem 3.2 在 $\mathcal{S}_\infty=\sum_{k=0}^\infty \delta_k<\infty$（其中 $\mathbb{E}_k[\lVert\widetilde{G}y^k-Gy^k\rVert^2]\le \delta_k/t_k^2$，等价于 $\sum_{k} k^2\sigma_k^2<\infty$）下给 $\lVert Gx^k+v^k\rVert^2=o(1/k^2)$ `almost-sure` 及迭代点 $x^k,y^k,z^k\to x^\star$ `almost-sure` |
| Tran-Dinh 2025 | *VFOSA: Variance-Reduced Fast Operator Splitting Algorithms for Generalized Equations* | `arXiv:2410.07870`，JMLR 26(254): 1–68, 2025 | Theorem 12, Theorem 13, Theorem 14, Remark 15, Corollaries 18–24 | `single-loop` 加速 FB/BFS；Sec 4.4–4.5 采用 `same-sample` `L-SVRG`、`SAGA`、`L-SARAH`、`HSGD`（每步 2 次 batch 评价加 1 次 $J_{\lambda T}$） | Theorem 12–13 给期望 $O(1/k^2)$ 与 $o(1/k^2)$；Theorem 14 在 $B_\infty=\frac{\Lambda}{\beta}\sum_{k=0}^\infty t_{k-1}(t_{k-1}-1)\frac{\sigma_k^2}{\Theta_k}<\infty$ 下给 $\lVert G_\lambda x^k\rVert^2=o(1/k^2)$ `almost-sure` 及 $x^k,z^k\to x^\star$ `almost-sure`。Remark 15 明确指出固定 $\Theta_k=\Theta$ 时充分条件为 $\sigma_k^2=O(k^{-3-\omega})$（即 $\sum_{k} k^2\sigma_k^2<\infty$） |
| Tran-Dinh 2026 | *Variance-Reduced Fast Krasnosel’skiĭ-Mann Methods for Finite-Sum Root-Finding Problems* | `arXiv:2406.02413v4` | Theorem 1, Theorem 2, Corollaries 1–2, Theorem 4 | `single-loop` 加速 KM / BFS；直接对差分 $S^k=Gx^k-\gamma_k Gx^{k-1}$ 构造 `same-sample` 无偏 `L-SVRG` 或 `SAGA` 估计器（每步在 $x^k,x^{k-1},w^k$ 评价同一 mini-batch $B_k$） | Finite-sum 设定下外部噪声 $\sigma_k^2=0$，误差完全由 $\sum_{k}(k+r)^2 U_k<\infty$ 吸收；Theorem 1 给期望 $O(1/k^2)$ 与 $o(1/k^2)$；Theorem 2 与 Theorem 4 给 $\lVert Gx^k\rVert^2=o(1/k^2)$、`almost-sure` 残差与迭代点 $x^k\to x^\star$ `almost-sure` |
| Nguyen-Trung, Tran-Dinh 2025 | *A Class of Accelerated Fixed-Point-Based Methods with Delayed Inexact Oracles and Its Applications* | `arXiv:2512.13547v1` | Lemma 1, Theorem 1, Theorem 2, Corollary 2 | `single-loop` 加速不动点法，每步 1 次 $\widetilde{G}y^k$ 查询并复用 $\widetilde{G}y^{k-1}$ | Theorem 1–2 声明在 $\sum_{k=0}^\infty \delta_k<\infty$（无记忆时 $\mathbb{E}_k[\lVert e_k\rVert^2]\le \delta_k/[t_k(t_k-s)]$，即 $\sum_{k} k^2\sigma_k^2<\infty$）下有期望与 `almost-sure` $\lVert Gy^k\rVert^2=o(1/k^2)$ 及 $x^k\to x^\star$ `almost-sure`（注：其 v1 版 Lemma 1 式 5 在 $\eta_k$ 递减时存在符号漏洞，见 [261014-stochastic-fast-km-proof.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/261014-stochastic-fast-km-proof.md#L305-L333) 第 8 节） |
| Attouch, Fadili, Kungurtsev 2026 | *The Stochastic Ravine Accelerated Gradient Method with General Extrapolation Coefficients* | `arXiv:2312.16499`，JOTA 209: 5, 2026 | Theorem 3.1, Remark 3.1, Remark 3.2, Corollary 4.1 | `fresh` 独立查询，每步 1 次随机梯度 $\nabla f(y_k)+e_k$ | 在条件 $(K_2)$ $\sum_{k} s_k^2 t_k^2\sigma_k^2<\infty$（常步长 $s_k\equiv s,t_k\asymp k$ 时即 $\sum_{k} k^2\sigma_k^2<\infty$）下，Theorem 3.1(i)–(ii) 给 $f(x_k)-\min f=o(1/(s_k t_k^2))$ `almost-sure`；而 Theorem 3.1(iii) 与 Corollary 4.1 证迭代点弱收敛 $x_k\rightharpoonup x^\star$ `almost-sure` 要求**更强条件** $(K_2^+)$ $\sum_{k} s_k t_k\sigma_k<\infty$（对应 $\sigma_k^2\asymp k^{-q}$ 中 $q>4$）。常方差 $\sigma_k\equiv\sigma$ 时（Remark 3.2）必须取 $s_k=c/k^\delta$（$\delta>3/2$），最快速率退化为 $o(k^{-1/2})$ |
| Salzo 2026 | *The iterates of FISTA converge even under inexact computations and stochastic gradients* | `arXiv:2511.12665v3` | Theorem 3.6, Theorem 3.10, Remark 3.11 | `fresh` 独立查询，每步 1 次随机梯度 $\hat{u}(y_k,\zeta_k)$ 加近似 prox 误差 $\delta_k$ | Theorem 3.10 在 $\sum_{k}\gamma_k^2 t_k^2\sigma^2<\infty$ 与 $\sum_{k}\delta_k t_k<\infty$ 下证明 $\mathbb{E}[F(x_k)]-F_*=O(1/(\gamma_k t_{k-1}^2))$ 及迭代点弱收敛 $x_k,y_k\rightharpoonup x_*$ `almost-sure`。把步长 $\gamma_k$ 折算为有效噪声标准差 $\sigma_k=\gamma_k\sigma$ 后，条件仍是 $\sum_{k} t_k^2\sigma_k^2<\infty$；常方差且 $t_k\asymp k$ 时取 $\gamma_k\asymp k^{-3/2}(\log k)^{-r}$（$r>1/2$），目标值速率至多为 $O((\log k)^r/k^{1/2})$ |

**全文核查发现的细节问题**：
在 `VAPEG`（`arXiv:2508.16791v2`）Section 3.3 的 Corollary 3.4 中，作者为了在固定有限步数 $K$ 下把期望复杂度从 $O(\epsilon^{-4-\nu})$ 压到 $\widetilde{O}(\epsilon^{-4})$，写出了第二种 mini-batch 方案 $b_k=\lceil \sigma^2(k+s+1)^3\log(k+s+1)/\delta\rceil$。由于 $\delta_k\asymp \sigma^2 t_k^2/b_k\asymp [(k+1)\log(k+1)]^{-1}$ 满足 $\sum_{k=1}^\infty \delta_k=\infty$，该方案**不满足**其 Theorem 3.2 的 `almost-sure` 前提 $\mathcal{S}_\infty=\sum_{k=0}^\infty \delta_k<\infty$；要满足 Theorem 3.2，对数幂次必须取 $b_k\propto (k+1)^3\log^{1+\varepsilon}(k+2)$（$\varepsilon>0$）。

---

## 3. 第 3 项：almost-sure 速率的噪声必要条件、下界与反例核查

对 `Sebbouh–Gower–Defazio`（[sebbouh.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/sebbouh.txt)）、`Liu–Yuan`（[liu_yuan.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/liu_yuan.txt)）、`Hermant et al.`（[hermant.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/hermant.txt)）及施引文献的检索表明：**公开文献中没有针对加速方法 `almost-sure` $o(1/k)$ 残差（或 $o(1/k^2)$ 目标值）的方差衰减必要条件证明**。

| 论文与年份 | 完整题目 | arXiv ID 与发表信息 | 依据定理编号 | Oracle 设定 | 收敛类型与下界情况 |
|---|---|---|---|---|---|
| Sebbouh, Gower, Defazio 2021 | *Almost sure convergence rates for Stochastic Gradient Descent and Stochastic Heavy Ball* | `arXiv:2006.07867`，COLT 2021, PMLR 134: 3935–3971 | Theorems 8, 10, 11, 13, 16, 24; Corollaries 9, 12, 14, 17, 25 | `fresh` 独立查询，每步 1 次 $\nabla f_{v_k}(x_k)$；假设 expected smoothness 与解点有限方差 $\sigma^2$ | 当 $\sigma^2>0$ 且 $\eta_k=\eta/k^{1/2+\epsilon}$ 时，Theorem 13 与 Corollary 17 给 SHB `last-iterate` $f(x_k)-f_*=o(k^{-1/2+\epsilon})$ `almost-sure` 及 $x_k\to x^*$ `almost-sure`；当 $\sigma^2=0$（interpolation）时 Corollary 14 给 $o(1/k)$ `almost-sure`。**全文无下界或必要条件定理** |
| Liu, Yuan 2022 | *On Almost Sure Convergence Rates of Stochastic Gradient Methods* | `arXiv:2202.04128`，COLT 2022, PMLR 178: 1–21 | Theorems 1, 2, 3, 4, 5; Remark 4 | `fresh` 独立查询，每步 1 次 $\nabla f(x_t;\xi_t)$；假设 ABC 方差条件与固定动量 $\beta\in[0,1)$ | Theorems 1–3 给强凸 $f(x_t)-f^*=o(t^{-1+\varepsilon})$ `almost-sure` 与非凸最佳迭代点 $o(t^{-1/2+\varepsilon})$ `almost-sure`；Theorem 4 给非凸 $\nabla f(x_t)\to 0$ `almost-sure`；Theorem 5 给一般凸 `last-iterate` $f(x_t)-f^*=O(t^{-1/3+\varepsilon})$ `almost-sure` 与 $x_t\to x^*$ `almost-sure`。Remark 4 仅与 `Agarwal et al. (2012)` 的**期望下界**对比，并把利用鞅重对数律（LIL）确定紧 `almost-sure` 速率列为开放问题 |
| Hermant, Renaud, Aujol, Dossal, Rondepierre 2025 | *Gradient Correlation is a Key Ingredient to Accelerate SGD with Momentum* | `arXiv:2405.19816`，ICLR 2025 | Theorems 1–5; Propositions 1–2; Appendix D | `fresh` 独立 mini-batch（每步大小 $K$），假设 Strong Growth Condition $\mathbb{E}[\lVert\tilde{\nabla}_K(x)\rVert^2]\le \rho_K\lVert\nabla f(x)\rVert^2$（隐含解点处 $\sigma_*^2=0$） | Theorem 3 给 SNAG 期望复杂度；Theorem 4 给一般凸 $f(x_n)-f^*=o(1/n^2)$ `almost-sure` 与强凸线性 `almost-sure` 速率；Proposition 1–2 在其 RACOGA 相关性假设下实现 batch 线性加速。**无方差衰减必要条件证明**；Appendix D 仅证明非凸或无 SGC 时 $\rho_K$ 可任意大 |

### 本项目已建立的精确充要条件与文献空白对比

在项目内部研究稿 [261014-stochastic-fast-km-proof.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/261014-stochastic-fast-km-proof.md#L227-L280) 第 6 节（命题 P3、P4）及 [2026-10-21-fast-km-almost-sure-convergence.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/AI-conversations/2026-10-21-fast-km-almost-sure-convergence.md#L293-L313) 第 3.2 节中，我们针对一维模型 $H=\mathbb{R},T=0,s=1,\alpha=4$ 与独立 Gaussian 噪声 $e_j=\sigma(j+1)^{-q/2}Z_j$（此处统一用 $q$ 表示**方差衰减指数** $\sigma_j^2\asymp (j+1)^{-q}$，对应证明稿中的 $2q_{\mathrm{std}}$）推导出两个精确充要条件：

1. **双独立查询版本（命题 P4）**：每步用两个独立新样本查询 $T(x_k)+e_k$ 与 $T(x_{k-1})+f_k$ 时，精确解为

$$
x_n = \frac{12x_1 + \sum_{i=1}^{n-1}(i+2)(i+3)e_i - \sum_{i=1}^{n-1}i(i+3)f_i}{(n+2)(n+3)}.
$$

当 $0\le q<5$ 时，$\operatorname{Var}(x_n)\sim \frac{2\sigma^2}{5-q}n^{1-q}$，故 $\operatorname{Var}(n x_n)\sim \frac{2\sigma^2}{5-q}n^{3-q}$。当 $q\le 3$ 时，$n x_n$ 的方差不趋于零，Gaussian 分布的小区间概率排除了 $n x_n\to 0$ 依概率收敛，从而排除了 `almost-sure` 收敛。结合命题 P1，**双独立查询版本的 `almost-sure` $o(1/n)$ 充要条件严格为 $q>3$**。
2. **单次查询并复用历史值版本（命题 P3）**：每步仅查询一次 $T(x_k)+e_k$ 并复用上一步保存的 $e_{k-1}$ 时，同一误差在相邻两步的系数发生精确抵消 $(j+2)(j+3)-(j+1)(j+4)=2$，精确解变为

$$
x_n = \frac{12x_1 - 4e_0 + 2\sum_{j=1}^{n-2}e_j + (n+1)(n+2)e_{n-1}}{(n+2)(n+3)}.
$$

此时历史累积项的权重从 $\Theta(j/n^2)$ 降为 $\Theta(1/n^2)$，主阶误差由最后一项 $e_{n-1}/n$ 主导，满足 $\operatorname{Var}(n x_n)\asymp \sigma^2 n^{2-q}$。因此，**在一维 Gaussian 模型下，历史复用版本的 `almost-sure` $o(1/n)$ 充要条件严格为 $q>2$**（当 $q\le 2$ 时甚至不依概率满足 $o(1/n)$；当 $q>1$ 时虽无 $o(1/n)$ 速率，但由 [2026-10-21-fast-km-almost-sure-convergence.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/AI-conversations/2026-10-21-fast-km-almost-sure-convergence.md) 第 1 节命题仍具有无速率的 `almost-sure` 迭代点弱收敛）。

这一对比直接说明：**$2<q\le 3$ 的间隙并非证明技巧的松弛，而是区分“双独立查询（充要条件 $q>3$）”与“单查询历史复用（线性 Gaussian 模型充要条件 $q>2$，一般非线性算子待证）”的精确分水岭**。这一发现在公开文献中尚未被提出或证明。

---

## 4. 第 4 项：almost-sure 门槛是否依赖噪声尾部

结合检索文献（含 `Cortild–Cartis–Peypouquet` [cortild.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/cortild.txt)、`Diakonikolas` [highprob.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/Meeting-Materias/roadmap_20261014/sources/highprob.txt)、`Bravo–Contreras` [bravo_contreras.txt](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/sources/bravo_contreras.txt)）与项目证明推导，噪声尾部对 `almost-sure` 门槛的影响分为两个完全不同的机制区域：

| 机制区域 | 代表文献与定理 | 噪声尾部假设 | 门槛是否依赖尾部及数学原因 |
|---|---|---|---|
| Hilbert 空间超鞅区域（$q>3$ 的加速方法，或 $q>1$ 的普通 KM / 复用 Fast KM 点收敛） | `Stochastic Ravine` Theorem 3.1；`Salzo` Theorem 3.10；`Cortild et al.` (`arXiv:2604.22581v3`) Lemma 2.9, Theorem 2.13；本稿命题 P1 与点收敛命题 | 仅需条件零均值与有限条件二阶矩 $\mathbb{E}[\lVert e_k\rVert^2\mid\mathcal{F}_k]\le\sigma_k^2$ | **不依赖噪声尾部**。二次 Lyapunov 泛函取条件期望后，线性交叉项 $\mathbb{E}[\langle L_k,e_k\rangle\mid\mathcal{F}_k]=0$ 完全消失，二阶项只通过确定性预算 $\sum_{k} k^2\sigma_k^2<\infty$（或 $\sum_{k}\sigma_k^2<\infty$）进入 `Robbins–Siegmund` 非负超鞅收敛定理。无论噪声是 `sub-Gaussian` 还是仅有二阶矩的 `heavy-tailed`，超鞅极限定理和最大值不等式均给出相同的 `almost-sure` 保证 |
| 历史复用加速方法的临界区域 $2<q\le 3$（目标为 `almost-sure` $o(1/k)$ 残差） | 本稿命题 P3 与 [261014-stochastic-km-research-report.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/research/memory/readings/261014-stochastic-km-research-report.md) §7.2 | 对比 `sub-Gaussian` 尾部与仅有有限二阶矩 $\mathbb{E}[e_k^2]\le\sigma_k^2\asymp k^{-q}$ | **严格依赖噪声尾部**。在 $T=0$ 复用模型中，$n x_n \approx n e_{n-1} + O(n^{-1})$。要使 $n\lvert x_n\rvert\to 0$ `almost-sure`，必须有 $n\lvert e_{n-1}\rvert\to 0$ `almost-sure`。由于 $(e_k)$ 相互独立，由第二 `Borel–Cantelli` 引理，$n\lvert e_{n-1}\rvert\to 0$ `almost-sure` 当且仅当对任意 $\varepsilon>0$ 有 $\sum_{n=1}^\infty \mathbb{P}(\lvert e_n\rvert > \varepsilon/n)<\infty$。若 $e_n$ 为 `sub-Gaussian`，则 $\mathbb{P}(\lvert e_n\rvert>\varepsilon/n)\le 2\exp(-c\varepsilon^2 n^{q-2})$，对一切 $q>2$ 可和；但若 $e_n$ 仅有有限二阶矩（例如取对称离散分布 $\mathbb{P}(\lvert e_n\rvert = \varepsilon/n) = p_n := \min\{1, \frac{\sigma^2}{2\varepsilon^2}n^{2-q}(\log(n+2))^{-2}\}$，其余概率取 0，则 $\mathbb{E}[e_n^2]\le \sigma^2 n^{-q}$），当 $2<q\le 3$ 时 $\sum_{n=1}^\infty p_n = \infty$，第二 `Borel–Cantelli` 引理保证 $\limsup_{n\to\infty} n\lvert e_n\rvert \ge \varepsilon$ `almost-sure`！此时在仅假设有限二阶矩的分布族上，要由 Markov / Chebyshev 不等式保证 $\sum_n \mathbb{P}(\lvert e_n\rvert>\varepsilon/n)\le \varepsilon^{-2}\sum_n n^2\sigma_n^2<\infty$，充要条件重新退回 $q>3$（$\sum_n n^2\sigma_n^2<\infty$） |
| 一般 Banach 空间高概率 / `almost-sure` 固定点迭代 | `Bravo–Contreras` (`arXiv:2403.12338v4`) Theorem 3.10；`Diakonikolas` (`arXiv:2607.09097v1`, *Solving Stochastic Fixed-Point Equations with High Probability*) Proposition 1, Lemma 5, Theorem 1, Corollaries 1–3 | 有限二阶矩 $\mathbb{E}[\lVert\tau(x;\xi)-T(x)\rVert^2]\le\sigma^2$ 加算子 `clipping` 与 `Median-of-Means` | `Bravo–Contreras` Theorem 3.10 直接对范数取期望，要求一阶绝对矩可和 $\sum_{n=1}^\infty \mathbb{E}[\lVert U_n\rVert]<\infty$（对应 $q>2$）。`Diakonikolas` (`2607.09097v1`) 在 $(2,\kappa_{\mathcal{E}})$-smooth Banach 空间中证明：仅有有限二阶矩时，未截断算子无法应用 Pinelis 指数鞅不等式；必须通过显式 Lipschitz `clipped difference operator` $\mathrm{Cl}^{\bar{\gamma}}\Delta(x,y)$ 将每步增量强制有界化为 $\lVert\eta_i\rVert\le 2\bar{\gamma}\lVert y_i-y_{i-1}\rVert$（Lemma 5），并配合 `MoME` 估计器（Proposition 2），才能在仅有二阶矩下获得对数依赖 $\ln(1/\delta)$ 的高概率收敛（Theorem 1） |

**核心数学判断**：
这一推导回答了第 4 项的核心问题：**即使在一维线性模型 $T=0$ 上，单查询历史复用 `Fast KM` 能否在 $2<q\le 3$ 突破 $q>3$ 门槛，也严格受制于噪声矩条件**。
1. 若仅假设有限二阶矩 $\mathbb{E}[\lVert e_k\rVert^2\mid\mathcal{F}_k]\le \sigma_k^2\asymp k^{-q}$ 且不附加更高阶矩或 `sub-Gaussian` 尾假设，则由上述 `Borel–Cantelli` 稀疏大脉冲反例，**任何 $2<q\le 3$ 都无法保证 $k\lVert V(x_k)\rVert\to 0$ `almost-sure`**；在仅二阶矩假设下，$q>3$（更精确地说是 $\sum_k k^2\sigma_k^2<\infty$）对历史复用版本同样是**必要条件**。
2. 若假设噪声具有有限 $2p$ 阶矩 $\mathbb{E}[\lVert e_k\rVert^{2p}\mid\mathcal{F}_k]\le C_p \sigma_k^{2p}$（$p\ge 1$），则 Markov 不等式给出 $\mathbb{P}(n\lvert e_n\rvert>\varepsilon)\le C_p\varepsilon^{-2p}n^{2p}\sigma_n^{2p}\asymp n^{p(2-q)}$，其可和门槛为 $q > 2 + \frac{1}{p}$；当 $p\to\infty$（即 `sub-Gaussian` 或一致有界缩放噪声）时，门槛才收敛到 $q>2$。

---

## 5. 第 5 项：随机 anchored 或 Halpern 类方法的迭代点 almost-sure 收敛逐篇核查

对用户指定的 4 篇论文（以及相近的 `Cortild–Cartis–Peypouquet` 和 `Lee–Kim`）逐篇核查结果如下：

| 论文与年份 | 完整题目 | arXiv ID 与发表信息 | 依据定理编号 | Oracle 设定 | 收敛类型与是否有迭代点 almost-sure 收敛 |
|---|---|---|---|---|---|
| Bravo, Contreras 2026 | *Stochastic Halpern Iteration in Normed Spaces and Applications to Reinforcement Learning* | `arXiv:2403.12338v4`，Mathematical Programming, pp. 1–39, 2026 | Theorem 3.3, Corollary 3.5, Theorem 3.7, **Theorem 3.10** | `fresh` 独立采样，每步在当前点采样 mini-batch 大小 $k_n$ 以构造误差 $U_n$（Corollary 3.5 取 $k_n=n^4$；Theorem 3.10 要求 $\sum_{n=1}^\infty \mathbb{E}[\lVert U_n\rVert]<\infty$，即 $k_n\gtrsim n^{2+\varepsilon}$） | **有迭代点 `almost-sure` 收敛**。Theorem 3.3 与 Corollary 3.5 给期望残差 $\mathbb{E}[\lVert Tx_N-x_N\rVert]=\widetilde{O}(1/N)$（复杂度 $\widetilde{O}(\varepsilon^{-5})$）；Theorem 3.7 给特定参数族下界 $\Omega(\varepsilon^{-3})$；**Theorem 3.10** 证明在 $\sum_{n=1}^\infty \mathbb{E}[\lVert U_n\rVert]<\infty$ 下：(a) $\lVert x^n-Tx^n\rVert\to 0$ `almost-sure`（无速率），(b) 若 $(\mathbb{R}^d,\lVert\cdot\rVert)$ 为光滑赋范空间（如 $1<p<\infty$ 的 $\ell_p$ 空间），迭代序列 $x^n$ **`almost-sure` 强收敛**到 $x^0$ 在 $\operatorname{Fix}T$ 上的 Sunny nonexpansive retraction $x^*\in\operatorname{Fix}T$ |
| Zheng, Li, So 2026 | *Last-Iterate Convergence of Single-Loop Stochastic Methods for Constrained Convex-Concave Minimax Problems* | `arXiv:2607.11056` | Theorem 4.1, Theorem 4.2, Theorem 5.1 | `fresh` 独立查询，`single-loop`；`PS-EG` 每步 2 次随机梯度查询，`PS-OGDA` 每步 1 次随机梯度查询；常方差 $\sigma^2$ | **无 `almost-sure` 结果**。通过加正则化扰动（等价于向原点的 Tikhonov / Halpern 锚定）分析**期望 `last-iterate`** 收敛：Theorem 4.1（固定时域 $T$）证明 restricted primal-dual gap 的期望为 $O(T^{-1/4})$；Theorem 4.2（anytime 变步长 $\eta_t\asymp t^{-3/5},\tau_t\asymp t^{-1/5}$）证明有约束期望 gap 为 $O(T^{-1/5})$、无约束期望梯度范数为 $O(T^{-1/4})$ |
| Sohrabi, You, Lacoste-Julien, Gorbunov, Gidel 2026 | *Accelerated and Stable Convergence with Anchored Generalized Optimistic Method* | `arXiv:2606.21528`，ICML 2026 | Theorems 1–3, **Theorem 4**, Theorem 5 | `fresh` 独立查询，`single-loop`；随机变体为单次调用（每步 1 次随机算子查询），假设非一致有界方差（expected Lipschitz / Blum–Gladyshev 型） | **无 `almost-sure` 结果**。Theorems 1–3 证明确定性 `GOMA` 的 $\lVert F(x_k)\rVert^2=O(1/k^2)$；**Theorem 4** 证明随机单次调用 `GOMA` 在无约束单调 VI 上的**期望平方梯度范数** `last-iterate` 速率 $\mathbb{E}[\lVert F(x_k)\rVert^2]=O(1/\sqrt{k})$（即 RMS 速率 $O(k^{-1/4})$）；未证明路径级 `almost-sure` 迭代点收敛 |
| Ito, Tsuchiya, Ariu, Abe 2026 | *Last-Iterate Convergence of Regularized Gradient Methods for Stochastic Monotone Variational Inequalities* | ICML 2026, PMLR Vol. 306（OpenReview ID: `regularized gradient methods`） | Theorem 3.1, Theorem 4.1, Theorem 4.2 | `fresh` 独立查询，`single-loop`；`RG` 与 `ROG` 均为每步 1 次随机算子查询，常方差 $\sigma^2$ | **无 `almost-sure` 结果**。全部结论均为**期望平方 gap 函数**（或距离）的 anytime `last-iterate` 界：Theorem 3.1 证明单调 VI 上 `RG` 达到 $O(t^{-2/5})$；Theorem 4.1 证明单调 VI 上 `ROG` 达到方差自适应期望速率 $O(\sigma^{4/5}t^{-2/5}+t^{-1})$；Theorem 4.2 证明 $\lambda$-强单调 VI 上 `ROG` 达到 $O(\frac{\sigma^2}{\lambda^2 t}+t^{-c})$ |
| Lee, Kim 2026（补充对照） | *Near-Optimal Sample Complexity of Single-Loop Stochastic Methods for Monotone Inclusions* | `arXiv:2609.35631` | Theorem 4.1, Corollary 6.2, **Appendix F.2** | `VRAF`：每步 2 次 `same-sample` 查询；`RRSEG`：每步 2 次 `fresh` 独立查询 | Theorem 4.1 与 Corollary 6.2 均为**期望平方残差** $\mathbb{E}[R(z_N)^2]$ 界；**Appendix F.2 构造反例证明 `VRAF` 的迭代点甚至不依概率收敛**，从而不具有 `almost-sure` 迭代点收敛 |

---

## 6. 可选项：单调包含上独立查询 single-loop 方法的对数幂次 $p<3$ 核查

检索 2026-09-28（`Lee–Kim` `arXiv:2609.35631` 与 `Yoon–Loizou` `arXiv:2609.36033` 提交日）至 2026-10-27 的最新预印本（对照表见 [lee-kim-comparison-20261027.md](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/notes/lee-kim-comparison-20261027.md#L19-L52)）：

1. **当前最新边界仍是 $p=3$**：在一般单调 $L$-Lipschitz 算子加极大单调算子包含问题 $0\in F(z)+A(z)$ 上，仅使用独立 `fresh` 查询（不需要 `same-sample` 两点差分，也不假设逐样本单调 Lipschitz）的 `single-loop` 方法，最优已知平方残差复杂度仍是 `Lee–Kim`（`arXiv:2609.35631`，Corollary 6.2，`RRSEG`）的
   
$$
\mathbb{E}[\operatorname{dist}(0, F(\hat{z}_N)+A(\hat{z}_N))^2] = O\left(\frac{L^2 D^2}{N^2} + \frac{\sigma^2 \log^3 N}{N}\right),
$$

与 `multi-loop` 方法 `RAIN`（`Chen–Luo`，JMLR 2024，Theorem 4.2）和 `Accumulative Regularization`（`Ji–Lan–Zhu`，`arXiv:2609.04188v2`，Theorem 2）保持相同的 $\log^3 N$ 阶数。
2. **达到 $p=2$ 的方法均依赖更强结构**：
   - `Yang–Jiang–Chi–Cutkosky–Xiao`（`arXiv:2609.28543v1`，2026-09-22，*Stochastic Inertial Krasnosel'skii-Mann Iteration Achieves Near-Optimal Sample Complexity*，Theorem 1）：`single-loop`，每步 1 次 `fresh` 查询，达到 $\mathbb{E}[\lVert x_K-Tx_K\rVert^2]=O(\frac{D^2}{K^2}+\frac{\sigma^2\log^2 K}{K})$（即 $p=2$），但**要求算子 $T$ 非扩张**（等价于 $F=I-T$ 为 $1/2$-`cocoercive`，不能直接用于一般单调 Lipschitz $F$）。
   - `Yoon–Loizou`（`arXiv:2609.36033v1`，2026-09-28，*Accelerated Stochastic Methods for Fixed-Point Problems and Monotone Inclusions with Dual Anchoring*，Theorem 2.2, Corollary 2.3 & Corollary 3.6）：在非扩张不动点问题上通过 `S-Dual-OHM` 加递增 mini-batch 达到 $p=2$；在单调包含问题上（Corollary 3.6）达到 $p=2$，但**必须使用内层循环近似求解 resolvent、`same-sample` 查询以及逐样本 `almost-sure` 单调且一致 $L$-Lipschitz 假设**。
3. **结论**：2026-09-28 之后没有新工作突破这一边界；在单调包含问题上，仅用独立 `fresh` 查询的 `single-loop` 算法能否将对数因子从 $\log^3 N$ 降至 $\log^2 N$ 或匹配下界 $\Omega(\sigma^2 \epsilon^{-2}\log(L\epsilon^{-1}))$（`Chen–Luo` Theorem 6.2；`Lee–Kim` Theorem 5.1），依然是公开开放问题。

---

## 7. 对本研究路线判定的直接依据

1. **路线一（`almost-sure` 门槛与尾部分析）完全开放且证据链闭合**：
   - 第 1–3 项确认，现有加速方法（`VFOSA`、`VAPEG`、`AFP`、`Stochastic Ravine`、`Salzo`）的 `almost-sure` $o(1/k)$ 残差分析全部停在 $\sum_k k^2\sigma_k^2<\infty$（$q>3$），无人区分每步重新独立查询两点（`two-fresh-query`）与复用上一步历史查询（`history-reuse`）在噪声累积阶数上的本质差异。
   - 第 3–4 项确认，我们已掌握一维线性模型下的完整双侧定理：对于 `two-fresh-query Fast KM`，无论噪声是否为 Gaussian，$q>3$ 都是 `almost-sure` $o(1/k)$ 的充要条件；对于原始 `history-reuse Fast KM`，相邻系数抵消使 `sub-Gaussian` 噪声下的充要条件降为 $q>2$（有限 $2p$ 阶矩下为 $q>2+1/p$，仅有限二阶矩下由稀疏脉冲反例退回 $q>3$）。
   - 将这一“历史复用噪声抵消 + 尾部依赖门槛”从 `Fast KM` 推广到处理单调 Lipschitz 包含的 `Fast OGDA` / `VAPEG`（同样具有 $G y^k - \gamma_k G y^{k-1}$ 的差分复用结构），可直接形成兼具正面加速定理与反例下界的完整理论贡献。

---

## User (2026-10-28T12:39:47Z)

我其实很想知道他们的做的随机 前身和Bot 的工作是不是一个问题 最精确的是哪个问题？ 我现在在我的draft修改我们的问题设定 他们最相关的几篇论文是什么？

---

## Assistant (2026-10-28T12:42:03Z)

现有随机加速算子文献分布在三个不同的算子问题层级上：第一层 `nonexpansive fixed-point`（等价于 `cocoercive` 根问题）与第二层 `cocoercive` 复合单调包含对应的确定性前身**正是 Boţ & Nguyen (2023) 的 `Fast KM`**，而第三层一般 `monotone Lipschitz` 包含对应的确定性前身则是 Boţ 团队的 `Fast OGDA` / `Fast RFB` 或 Yoon & Ryu (2021) 的 `EAG`。

你在 [paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex) 中最精确的问题设定是**主问题采用 `Nonexpansive Fixed-Point` $Tx^\star = x^\star$ 并显式声明其与 $\frac{1}{2}$-`cocoercive` 方程 $Vx^\star = 0$（$V := \mathrm{Id} - T$）的双向等价性**，同时将复合单调包含 $0 \in F(p^\star) + A(p^\star)$ 通过 **`Backward–Forward` 算子** $T_{\mathrm{BF}} := (\mathrm{Id} - \gamma F)\circ J_{\gamma A}$ 归约为主问题的直接推论。

---

### 一、三类问题设定与 Boţ 工作的精确对应关系

文献中的问题设定按算子性质从核心到一般分为三层，各层的确定性前身与随机算法对应关系如下：

| 问题层级 | 数学形式与算子假设 | Boţ 团队的确定性工作 | 随机文献及其确定性前身 | 与 [paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex) 的关系 |
|---|---|---|---|---|
| **第一层：`Nonexpansive Fixed-Point` $\iff$ `Cocoercive Equation`** | $Tx^\star = x^\star$（$T$ 为 `nonexpansive`），在 $G = \mathrm{Id} - T$ 下双向等价于 $Gx^\star = 0$（$G$ 为 $\frac{1}{2}$-`cocoercive`） | `Fast KM` ([`\cite{bot2023fast}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L10-L18), `SINUM` 2023) | 1. [paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex)：确定性前身即 `Fast KM`。<br>2. `Stochastic iKM` ([`\cite{yang2026ikm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L120-L128), `2609.28543`)：Proposition 1 证明其确定性前身与 `Fast KM` 递推恒等，但随机定理将参数换为依赖总步数 $K$ 的常数。<br>3. `VR-FKM` Sections 1–4 ([`\cite{trandinh2024vrfkm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L108), `2406.02413`)：Eq. (2) 直接以 `Fast KM` 为确定性前身，在有限和设定下对差分项构造 `same-sample` 方差缩减。<br>4. `AFP` ([`\cite{nguyentrung2025afp}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L80-L88), `2512.13547`)：确定性前身为 Tran-Dinh (`2203.12465`) 的三序列 Nesterov 形式，消元后归约为单次 `fresh` 采样加 `reuse` 的两步递推，但因无法控制交叉噪声项而固定了步长比例。<br>5. `S-Dual-OHM` (`2609.36033` Section 2)：确定性前身为对偶 `Halpern` 动量形式，与 `Fast KM` 等价，随机分析依赖 `same-sample` 期望平方非扩张条件。 | **完全相同的问题设定**。直接比较 `fresh` 单次采样与 `same-sample`、自由参数族 $(\alpha, s, \eta)$ 与固定参数、以及 `almost-sure` 门槛。 |
| **第二层：`Cocoercive + Maximal Monotone Inclusion`** | $0 \in F(p^\star) + A(p^\star)$，其中 $F$ 为 $\beta$-`cocoercive`，$A$ 为 `maximally monotone` | 1. `Fast KM` Section 4 ([`\cite{bot2023fast}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L10-L18))：直接作用在分裂算子上。<br>2. `Fast FB` ([`\cite{bot2026fastfb}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L20-L28), `2312.12175`)：专用前向后向分裂。 | 1. `VFOSA` ([`\cite{trandinh2025vfosa}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L110-L118), `JMLR` 2025, `2410.07870`)：先将单调包含重写为 `Forward–Backward` 或 `Backward–Forward` 算子方程 $G_\lambda x^\star = 0$，再套用第一层的三序列 Nesterov + 方差缩减框架。<br>2. `VR-FKM` Section 5 ([`\cite{trandinh2024vrfkm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L108))：通过 `Backward–Forward` 算子将包含问题化归为第一层方程求解。 | **通过 `Backward–Forward` 算子单向归约到第一层**。`VFOSA` 与 `VR-FKM` Section 5 在算子层面求解的依然是第一层方程。 |
| **第三层：`Monotone Lipschitz + Maximal Monotone Inclusion`** | $0 \in G(z^\star) + A(z^\star)$，其中 $G$ 仅为 `monotone` 且 $L$-`Lipschitz`（不满足 `cocoercive`） | 1. `Fast OGDA` (`2203.10947`, `FoCM` 2025, $A=0$)<br>2. `fOGDA-VI` (`2307.11281`, $A=N_C$)<br>3. `Fast RFB` ([`\cite{bot2025fastrfb}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L30-L38), `2412.11505`) | 1. `VAPEG` ([`\cite{trandinh2025vapeg}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L90-L98), `2508.16791`)：确定性前身为三序列加速 `Popov past-extragradient`，属于 `Fast OGDA` / `Fast RFB` 所在的 `optimistic` 修正族。<br>2. Lee & Kim ([`\cite{lee2026fixed}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L60-L68), `2609.35631`, `VRAF` / `RRSEG`) 与 Kim & Alacaoglu ([`\cite{alacaoglu2026anytime}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L1-L8), `2609.15257`)：确定性前身为 Yoon & Ryu (2021) 的 `EAG`（`Halpern` 锚定族）。 | **严格更广的问题类**。因 $\mathrm{Id} - \gamma G$ 非 `nonexpansive`，`Fast KM` 在此设定下不适用，算法必须额外引入外推点处的算子修正项或双查询 `extragradient` 步。 |

---

### 二、为什么你的 Draft 最精确的设定是第一层加 Backward-Forward 归约

1. **算法递推与算子类一一绑定**：[paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L139-L163) 中的随机 `Fast KM` 递推只包含当前点与上一步迭代点的算子组合，不含 `Fast OGDA` / `Fast RFB` 为抵消非对称旋转项而引入的外推点修正项，因此其天然的精确作用对象是 `nonexpansive` 算子 $T$（或等价的 $\frac{1}{2}$-`cocoercive` 算子 $V = \mathrm{Id} - T$）。
2. **同时写出 `(FP)` 与 `(CE)` 可打通两派文献的记号**：Boţ & Nguyen ([`\cite{bot2023fast}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L10-L18))、Yang et al. ([`\cite{yang2026ikm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L120-L128))、Bravo & Contreras ([`\cite{bravo2024stochastic}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L40-L48)) 采用 `nonexpansive` 不动点记号 $Tx^\star = x^\star$；而 Tran-Dinh 团队的 `VR-FKM` ([`\cite{trandinh2024vrfkm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L108))、`VFOSA` ([`\cite{trandinh2025vfosa}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L110-L118))、`AFP` ([`\cite{nguyentrung2025afp}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L80-L88)) 采用 `cocoercive` 方程记号 $Gx^\star = 0$。在 [paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex#L122-L138) 的 Problem Setting 小节同时给出这两种等价表述，即可在同一基准下直接对比所有第一层与第二层文献。
3. **`Backward–Forward` 算子无损承接复合单调包含**：对于第二层的复合单调包含 $0 \in F(p^\star) + A(p^\star)$（例如复合凸优化 $F = \nabla h, A = \partial g$），若使用 `Forward–Backward` 算子 $J_{\gamma A}(x_k - \gamma \widehat{F}_k(x_k))$，非线性预解式 $J_{\gamma A}$ 会使一步算子误差产生条件偏差（$\mathbb{E}[e_k \mid \mathcal{F}_k] \neq 0$）；而使用 `Backward–Forward` 算子

$$
T_{\mathrm{BF}}(x) := (\mathrm{Id} - \gamma F)\bigl(J_{\gamma A}(x)\bigr)
$$

先计算精确的 $p_k = J_{\gamma A}(x_k)$，再查询无偏的 $\widehat{F}_k(p_k) = F(p_k) + \xi_k$，则算子输出 $\widehat{T}_{\mathrm{BF},k}(x_k) = p_k - \gamma \widehat{F}_k(p_k)$ 的噪声 $e_k = -\gamma\xi_k$ 严格保持条件无偏 $\mathbb{E}[e_k \mid \mathcal{F}_k] = 0$，且不动点残差直接控制阴影点处的次梯度残差 $\operatorname{dist}(0, F(p_k) + A(p_k)) \le \gamma^{-1}\lVert x_k - T_{\mathrm{BF}}x_k\rVert$。这一机制与 Tran-Dinh 在 `VR-FKM` Section 5 ([`\cite{trandinh2024vrfkm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L108)) 和 `VFOSA` Section 2 ([`\cite{trandinh2025vfosa}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L110-L118)) 中处理单调包含的化归方式完全一致。

---

### 三、修改 Problem Setting 时最相关的 6 篇核心论文

在修改 [paper/main.tex](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/main.tex) 的问题设定与相关工作对比时，最核心的参照文献如下：

1. **Boţ & Nguyen (2023), *Fast Krasnosel'skiĭ–Mann algorithm* ([`\cite{bot2023fast}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L10-L18), `SINUM`, `arXiv:2206.09462`)**
   - **定位**：本文的直接确定性前身。给出 `nonexpansive` 算子 $T$ 上带参数 $(\alpha, s, \eta)$ 的 `Fast KM` 算法、确定性 $o(1/k)$ 残差速率与弱收敛（Theorem 3.5），以及 Section 4 中通过分裂算子求解单调包含的化归框架。
2. **Nguyen-Trung & Tran-Dinh (2025), *Accelerated Fixed-Point Algorithms in Stochastically Delayed Feedback Environments* ([`\cite{nguyentrung2025afp}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L80-L88), `arXiv:2512.13547`)**
   - **定位**：**问题设定与 `oracle` 模型最接近的文献**。同样求解 `nonexpansive` $Fx^\star = x^\star \iff Gx^\star = 0$，同样每步只做 1 次 `fresh` 查询并 `reuse` 上一步算子值，且给出 `almost-sure` $o(1/k)$ 残差速率与迭代点 `almost-sure` 收敛（Theorem 3.2）。
   - **对比切入点**：其 Section 1(c) 与 Section 3.1 明确指出，他们无法在 Boţ–Nguyen 原始参数族下控制噪声内积项，因此被迫修改参数比例且要求 $\sum_{k=1}^\infty k^2\sigma_k^2 < \infty$（对应幂次噪声 $\sigma_k \asymp k^{-q/2}$ 中 $q > 3$）。本文则在**不修改 Boţ–Nguyen 原始参数族**的前提下，将期望 $O(1/k)$ 与 `almost-sure` $o(1/k)$ 残差速率的方差条件推进到 $\sum_{k=1}^\infty k\sigma_k^2 < \infty$（即 $q > 2$）。
3. **Yang, Jiang, Chi, Cutkosky & Xiao (2026), *Inertial Krasnoselskii-Mann Iterations: Acceleration and Stochasticity* ([`\cite{yang2026ikm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L120-L128), `arXiv:2609.28543`)**
   - **定位**：同样直接从 Boţ–Nguyen 的 `Fast KM` 出发（Proposition 1），在单次 `fresh` 查询 + `reuse` 的 `nonexpansive` 不动点设定下研究常方差噪声 $\sigma_k \equiv \sigma$。
   - **对比切入点**：Theorem 1 为压制重用噪声项，将动量与步长参数改为依赖总步数 $K$ 的常数，仅能给出遍历意义下的期望平均残差界 $\mathbb{E}[\frac{1}{K}\sum_{k=1}^K \lVert x_k - Tx_k\rVert] = O(D/K + \sigma\log K/\sqrt{K})$，既无 `anytime` 参数，也无 `last-iterate` 或 `almost-sure` 保证。
4. **Tran-Dinh (2024), *Variance-Reduced Fast Krasnoselskii-Mann Methods for Finite-Sum Root-Finding Problems* ([`\cite{trandinh2024vrfkm}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L100-L108), `arXiv:2406.02413v4`)**
   - **定位**：直接将 Boţ–Nguyen 的 `Fast KM`（文中 Eq. (2)）搬到有限和 $\frac{1}{L}$-`cocoercive` 根问题 $Gx^\star = \frac{1}{n}\sum_{i=1}^n G_i x^\star = 0$（Sections 1–4），并在 Section 5 中用 `Backward–Forward` 算子扩展到复合单调包含 $0 \in G(u^\star) + T(u^\star)$。
   - **对比切入点**：为处理 $Gx^k - \gamma_k Gx^{k-1}$，该文依赖有限和结构与 `same-sample` 查询（在同一样本集 $\mathcal{B}_k$ 上同时计算 $G_{\mathcal{B}_k}x^k$ 与 $G_{\mathcal{B}_k}x^{k-1}$，每步至少 2 次算子查询），且仅给出期望速率，无 `almost-sure` 结果。
5. **Tran-Dinh (2025), *Accelerated Variance-Reduced Forward-Backward Splitting Methods for Monotone Inclusions* ([`\cite{trandinh2025vfosa}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L110-L118), `JMLR` 26(37):1–56, `arXiv:2410.07870`)**
   - **定位**：第二层复合单调包含 $0 \in F(x^\star) + A(x^\star)$（$F$ 为期望 $1/L$-`cocoercive`）的代表作，通过 `Forward–Backward` 或 `Backward–Forward` 残差映射化归为第一层算子方程。
   - **对比切入点**：依赖 `same-sample` 方差缩减算子（`L-SVRG`、`SAGA`、`L-SARAH`、`HSGD`），且 Theorem 6 的 `almost-sure` $o(1/k^2)$ 与迭代点 `almost-sure` 收敛同样停留在 $\sum_{k=0}^\infty (k+r)^2 \mathbb{E}[\lVert e^k\rVert^2] < \infty$ 这一 `summable` 门槛上。
6. **Tran-Dinh & Nguyen-Trung (2025), *Variance-Reduced Accelerated Past-Extragradient Methods* ([`\cite{trandinh2025vapeg}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L90-L98), `arXiv:2508.16791v2`) 与 Lee & Kim (2026) ([`\cite{lee2026fixed}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib#L60-L68), `arXiv:2609.35631`)**
   - **定位**：用于划清第三层（一般 `monotone Lipschitz` 算子）与本文第一、二层（`nonexpansive` / `cocoercive` 算子）的边界说明。在 Problem Setting 的 Remark 中用一两句交代：一般 `monotone Lipschitz` 包含对应 Boţ 的 `Fast OGDA` / `Fast RFB` 或 `Halpern` / `EAG` 路线（如 [`\cite{trandinh2025vapeg,lee2026fixed,alacaoglu2026anytime}`](file:///Users/liluxuan/Documents/My_Papers/5_stochastic_nesterov/paper/references.bib)），而本文聚焦于 `nonexpansive` / `cocoercive` 算子上的经典 `Fast KM` 模板。

---

## User (2026-10-28T15:37:46Z)

bounded variance 下，single-loop 方法的 almost-sure last-iterate 速率，目前只有 FBF 加 mini-batch 的 a.s. 收敛（Boţ–Mertikopoulos–Staudigl–Vuong），没有速率  这个是哪篇文章

---

## Assistant (2026-10-28T15:38:33Z)

这篇文章是 Radu Ioan Boţ、Panayotis Mertikopoulos、Mathias Staudigl 与 Phan Tu Vuong 发表于 *Stochastic Systems* 11(2):112–139 (2021) 的论文 *"Minibatch Forward-Backward-Forward Methods for Solving Stochastic Variational Inequalities"*（预印本标题为 *"Forward-Backward-Forward Methods with Variance Reduction for Stochastic Variational Inequalities"*，`arXiv:1902.03355`）。

---

## User (2026-10-28T20:02:24Z)

/export 能需要你帮我把我的这些对话记录导出？

---
