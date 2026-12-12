# Plan: stochastic Fast OGDA / Fast RFB with plain mini-batch (2026-11-09)

## 0. 目标

把 SFKM 的结果（plain mini-batch，不用 VR，常数步长，last-iterate 期望界 $A+B$）平移到单调 inclusion
$$0\in F(z)+A(z),$$
$F$ monotone、$L$-Lipschitz，$A$ maximal monotone，resolvent $J_{\eta A}$ 精确可算。随机性只在 $F$：$F(z)=\mathbb E_\xi F_\xi(z)$，finite-sum $F=\frac1n\sum_iF_i$ 是均匀抽样的特例。$\delta_\xi(z):=F(z)-F_\xi(z)$ 依赖 $z$，加性噪声是特例。

目标形式（待证）：
$$\mathbb E\,\mathrm{Res}(z_K)^2\le\underbrace{\frac{C}{K^2}}_{A}+\underbrace{\frac{c}{K^2}\sum_{k\le K}\frac{\sigma^2}{b_k}}_{B}.$$

## 1. 模板（确定性势函数的来源）

| 情形 | 文献 | 本地全文 |
|---|---|---|
| $A=0$，$F$ monotone Lipschitz | Boţ–Csetnek–Nguyen, Fast OGDA, FoCM 25 (2025) 163–222 | `research/Meeting-Materias/roadmap_20261014/sources/fast_ogda.txt` |
| $A\neq0$ | Boţ–Nguyen–Zong, Fast RFB, arXiv 2412.11505v2（用户记为 JSC 2026，出版信息待核对） | `.../sources/fastfb/rfb/fastrfb.txt` |
| $F$ cocoercive，$A\neq0$（过渡） | Boţ–Nguyen–Zong, Fast FB, arXiv 2312.12175 | `.../sources/fastfb/fb/fastfb.txt` |

已有材料：`paper/stochastic-fast-ogda/`（Fast OGDA + STORM，MSS 下 $q>1$），`notes/overnight-20261029/`（composite 的 Fast RFB 模板 E-composite.md）。势函数和单步展开优先从这些已核对的推导中复用。

## 2. 随机设定（与 SFKM 一致）

- Oracle：$\mathbb E_\xi\delta_\xi(z)=0$，$\mathbb E_\xi\lVert\delta_\xi(z)\rVert^2\le\sigma^2$；mini-batch $\mathcal B_k$ 大小 $b_k$，与 $\mathcal F_k$ 独立。
- Estimator (a)：算法中出现 $F(z_k)$ 与 $F(z_{k-1})$ 的组合 $G_k$ 时，用同一批样本在两点求值，$\widehat G_k=G_k+e_k$，$e_k$ 由 $\delta_k(z_k)$、$\delta_k(z_{k-1})$ 组成。
- Error lemma：$e_k$ 拆成两点项 $\delta_k(z_k)-\delta_k(z_{k-1})$ 和加性项（系数为 Fast OGDA 中对应的 $1-\gamma_k$ 型系数）。

## 3. 步骤

**Step 1（只用基础假设：oracle + mini-batch）**
1. 写出确定性势函数 $\mathcal E_k$ 及其单步差分（引用原文，标出式号）。
2. 噪声分离：$A=0$ 时 $z_{k+1}=\bar z_{k+1}-\eta_ke_k$，线性项由 $\mathbb E_ke_k=0$ 消去，留下 $N_k\,\mathbb E_k\lVert e_k\rVert^2$，记下 $N_k$ 的阶。
3. 只用 oracle 假设界 $\mathbb E_k\lVert e_k\rVert^2$，写出不加新假设时的界，确认它在哪一项发散。

**Step 2（找卡住的地方）**
1. 加性项：确认它的系数是否像 Fast KM 一样被 $1-\gamma_k\sim1/k$ 抵掉 $k^2$ 权重。
2. 两点项：列出确定性单步差分中所有耗散项及权重，找 $k^2$ 权重的那一项（在使用 Lipschitz / monotonicity 之前停下）。
3. $A\neq0$（Fast RFB）：resolvent 非线性，$z_{k+1}\neq\bar z_{k+1}-\eta_ke_k$。改为在 resolvent 之前的点上分离噪声，或用 firm nonexpansiveness $\lVert z_{k+1}-\bar z_{k+1}\rVert\le\eta_k\lVert e_k\rVert$；检查线性项是否仍消失，或产生多少偏差。

**Step 3（按需加假设）**
- 原则：噪声两点项的上界必须与 Step 2 找到的 $k^2$ 耗散项同型。
- Ass 4.1（$\ell\langle\Delta F,\Delta z\rangle$）只适用于 cocoercive 情形（Fast FB 过渡）；对 monotone $F$ 过强：反对称线性 $F$ 时它迫使噪声为加性。
- 候选（待定）：$\mathbb E\lVert\delta_\xi(x)-\delta_\xi(y)\rVert^2\le\ell\lVert F(x)-F(y)\rVert^2$，若耗散项含 $k^2\lVert\Delta F\rVert^2$；退路为 MSS 加 $b_k\gtrsim k$。

**Step 4（读出）**
- 下界 $\mathcal E_k\ge c\,k^2\,\mathrm{Res}(z_k)^2$（原文已有的读出方式），代入求和得到 $A+B$；按 $b_k$ 列表。
- 之后再做 a.s.（Robbins–Siegmund，阈值 $\sum1/b_k<\infty$）。

## 4. 核对

每一步完成后写入 `notes/`，Opus（effort high）与 Codex gpt-6-astra（x1api，材料嵌入 prompt）各核对一次；只做解析核对，不做数值；不重试。

## 5. 暂不做

- VR（STORM 版本已在 `paper/stochastic-fast-ogda/`）。
- 新颖性检索（定稿前再做）。
