# 第 1 步查验：噪声条件谱系在两篇核心文献中的出处与 KM 例子

日期：2026-12-09。
两篇核心文献（均为全文精读，非摘要）：

- **Cortild–Cartis–Peypouquet**（arXiv:2604.22581v3，下称 Cortild），`memory/readings/sources/cortild.txt`。算法：SKM，$x_{k+1}=(1-\lambda_k)x_k+\lambda_k T_{\xi_k}(x_k)$，oracle 形式噪声 $(T_\xi-T)x$。
- **Tamizholi–Chandak–Singh**（arXiv:2611.13846v1，下称 TCS），`memory/readings/sources/novelty-20261201/2611.13846.txt`（注意：任务给的路径 `novelty-20261201/2611.13846.txt` 不存在，实际文件在 `memory/readings/sources/` 下）。算法：迭代 (1)，$x_{k+1}=x_k+\beta_k(f(x_k)-x_k+M_{k+1})$，加性 martingale difference 噪声 $M_{k+1}$。

## 记号对应（查验前提，先读）

讲解计划里的六个标签在两篇原文中的对应，按本次全文核对确定：

| 标签 | 对应原文条件 | 出处 |
|---|---|---|
| (R) | TCS Assumption 2 条件 R（residual-dependent） | TCS §2 |
| (BC) | TCS Assumption 2 条件 C（bounded by a Constant）；见下方歧义说明 | TCS §2 |
| (BV) | uniformly bounded variance，$\mathbb{E}\lVert(T-T_\xi)x\rVert^2\le\sigma^2$ 对所有 $x$ | Cortild §1（文献综述中的无编号公式，归于其文献 [8,9,29]），非 Cortild 自己采用的假设 |
| (I) | TCS Assumption 2 条件 I（iterate-dependent） | TCS §2 |
| (VS) | variance at solution | Cortild Assumption 2.2，§2.1 |
| (MSS) | mean-square smoothness | **两篇原文均未陈述**，见第 6 条 |

**歧义（待验证）**：(BC) 若指 Bravo–Cominetti 的 martingale difference 噪声条件（方差 $\theta_n$ 受控增长），则该条件全文不在这两篇里。两篇只有转述：Cortild Table 1 脚注 1 写明 Bravo–Cominetti "study Martingale Difference Noise, but only obtain explicit rates in the special case of uniformly bounded variance"；TCS §1.1 将其归入 general norms 一类（其文献 [4]）。(BC) 的原始陈述需回 Bravo–Cominetti 2024 原文核对。下面按「bounded by a Constant」处理。

## 1. (R)：conditional second moment 受残差平方控制

**出处**：TCS Assumption 2 条件 R（§2）：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2\lVert f(x_k)-x_k\rVert^2$。配套步长约束：Assumption 3 在条件 R 下额外要求 $(1+\sigma^2)\beta_0\lt 1$。速率：Theorem 1，$\mathbb{E}[\lVert f(x_k)-x_k\rVert^2]\le\mathfrak{c}_1/(k+1)^{1-b}$，对所有 $b\in(0,1)$，与 noiseless KM 同阶。

**原文给出的真实成立的 KM 例子**（均为原文明确陈述）：

1. **SGD 的 strong growth condition**（TCS §5.1）：$F_0$ convex、$L$-smooth，$f(x)=x-\eta\nabla F_0(x)$（$0\lt\eta\le 2/L$ 时 $f$ nonexpansive，§5 开头由 cocoercivity 推出）。原文明确写出条件 R「is equivalent to the strong growth condition [34]」：

$$
\mathbb{E}_\xi\lVert\nabla\ell(x;\xi)\rVert^2\le\rho\lVert\nabla F_0(x)\rVert^2\quad\text{for all }x,
$$

   对应 $\sigma^2=\rho-1$；并指出在更强条件 $\sup_\xi\lVert\nabla\ell(x;\xi)\rVert\le B\lVert\nabla F_0(x)\rVert$ 下成立。

2. **Cocoercive games 的随机更新时刻**（TCS §5.3）：每个玩家以概率 $q\in(0,1)$ 独立更新，更新时梯度放大 $1/q$，原文明确给出 $\mathbb{E}[\lVert\zeta_{k+1}\rVert^2\mid\mathcal{F}_k]=(1/q-1)\lVert F(\mathbf{x}_k)\rVert^2$，即条件 R 以等式成立。

3. **无噪声旋转**（TCS §4.1 Example 1）：$f(x)=R_\theta x$，$M_{i+1}=0$；原文写明「Since there is no noise, this instance satisfies all three noise conditions in Assumption 2」。

**疑点**：无。

## 2. (BC)：conditional second moment 受常数控制

**出处**：TCS Assumption 2 条件 C（§2）：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2$。速率：Theorem 2，$b\le 1/2$ 时 $\mathfrak{c}_2\log^2(k+2)/(k+1)^b$，$b\gt 1/2$ 时 $\mathfrak{c}_3/(k+1)^{1-b}$；最优 $b=1/2$ 给 $\widetilde{O}(1/\sqrt{k})$。

**原文给出的真实成立的 KM 例子**：

1. **多尺度旋转 + Rademacher 噪声**（TCS §4.2 Example 2）：$f=\operatorname{diag}(R_{\theta_1},\dots,R_{\theta_k})$ 在 $\mathbb{R}^{2k}$ 上，噪声每步在单一坐标注入 $\sigma\varepsilon_{i+1}$（$\varepsilon$ 为 $\pm1$ 等概率）。原文明确写「the noise satisfies noise condition C with equality」（§4.2；Appendix B 证明中再次写明 condition C holds）。$f$ nonexpansive、唯一不动点为原点，是真实 KM 例子；注意该实例依赖 horizon $k$（角度 $\theta_p$ 按剩余 horizon 调），这是下界构造的特征，不影响条件 C 成立。

2. **一般来源**（TCS §5 开头，原文定性陈述，非具体实例）：「Noise condition C … arises whenever the noisy evaluations are obtained from samples with bounded variance」。

**疑点**：若 (BC) 指 Bravo–Cominetti 条件，见「记号对应」中的待验证说明。

## 3. (BV)：uniformly bounded variance（oracle 形式）

**出处**：Cortild §1（p.2，无编号公式）：文献中通常假设存在 $\sigma^2$ 使对所有 $x\in\mathcal{H}$，$\mathbb{E}[\lVert(T-T_\xi)x\rVert^2]\le\sigma^2\lt+\infty$，归于其文献 [8]（Bravo–Cominetti）、[9]（Bravo–Contreras）、[29]（Iiduka）。这是 Cortild 要放松的对象，不是其采用的假设；TCS 没有 oracle 形式的 (BV)。

**原文给出的 KM 例子**：**两篇原文都没有给出 (BV) 真实成立的具体 KM 例子**。Cortild §2.3 给的是反例：$\mathcal{H}=\mathbb{R}^2$，$T_1=I$，$T_2:x\mapsto e^{i\theta}x$，对任意 $\theta\in(0,2\pi)$，

$$
\mathbb{E}[\lVert(T-T_\xi)x\rVert^2]=\sin(\theta/2)^2\lVert x\rVert^2,
$$

即 (BV) 失败而 (VS) 以 $\sigma_*^2=0$ 成立（原文明确陈述）。

**标注**：(BV) 成立的 KM 例子需另找出处（如 Bravo–Cominetti 原文的应用节），**待验证**。换算说明（本笔记的推断，非原文）：在 SKM 中取 $M_{k+1}=(T_{\xi_k}-T)x_k$，oracle 形式 (BV) 即给出 TCS 条件 C，故 (BV) 严格强于加性噪声的 (BC)。

## 4. (I)：conditional second moment 受迭代点范数仿射控制

**出处**：TCS Assumption 2 条件 I（§2）：$\mathbb{E}[\lVert M_{k+1}\rVert^2\mid\mathcal{F}_k]\le\sigma^2(1+\lVert x_k\rVert^2)$。原文明确陈述的强弱关系（§2，Assumption 2 后一段）：I subsumes C；I subsumes R，但 $\sigma^2$ 换成 $8\sigma^2\max\{1,\lVert x^\star\rVert^2\}$（$x^\star\in\mathcal{X}^\star$ 任取）。速率：Theorem 3，仅 $1/2\lt b\lt 1$ 时 $\mathfrak{c}_4/(k+1)^{1-b}$；$b\le 1/2$ 时 Proposition 3 给出均方残差发散的单一实例，square-summable 步长必要。

**原文给出的真实成立的 KM 例子**：

1. **反射 + 沿不动点线放大的噪声**（TCS §4.3 Example 3）：$f(u,v)=(u,-v)$（reflection，nonexpansive，不动点集为直线 $\{(u,0)\}$），噪声两坐标独立取 $\pm\sigma u_i/\sqrt{2}$。原文明确算出 $\mathbb{E}[\lVert M_{i+1}\rVert^2\mid\mathcal{F}_i]=\sigma^2 u_i^2\le\sigma^2(1+\lVert x_i\rVert^2)$，「hence noise condition I holds」。这是单一实例（不依赖 $k$），同时是 $b\le1/2$ 发散的构造。

2. **SGD**（TCS §5.1）：若 $\nabla\ell(\cdot;\xi)$ 为 $L'$-Lipschitz 且 $\lVert\nabla\ell(0;\xi)\rVert\le G$ 对每个 $\xi$，则 $\lVert\nabla\ell(x;\xi)\rVert\le G+L'\lVert x\rVert$，条件 I 成立（原文明确陈述）。

3. **Linear SA**（TCS §5.2）：$F(x)=Ax-b$，$A$ 为 $(1/L)$-cocoercive（如 symmetric PSD、最大特征值 $\le L$，可奇异），观测 $\tilde{A}_{k+1},\tilde{b}_{k+1}$ 条件二阶矩有界时条件 I 成立；原文称其为 linear SA 的标准噪声条件。

4. **Quadratic games**（TCS §5.3）：cost matrices 只经无偏样本观测时，噪声随 action 线性增长，条件 I 成立（原文明确陈述）。

**疑点**：无。

## 5. (VS)：variance at solution

**出处**：Cortild Assumption 2.2（Variance Assumption，§2.1）：存在 $p\in\operatorname{Fix}(T)$ 使

$$
\mathbb{E}[\lVert(T_\xi-T)p\rVert^2]\le\sigma_*^2\lt+\infty.
$$

配套结构结果（§2.1）：Lemma 2.3——(VS) 在某一个 $p$ 成立则该量在整个 $\operatorname{Fix}(T)$ 上为常数；Lemma 2.4（Variance Transfer）——对所有 $x$，$\mathbb{E}[\lVert(T_\xi-T)x\rVert^2]\le 2\sigma_*^2+2\lVert x-p\rVert^2$。注意 Lemma 2.3、2.4 都用到 Assumption 2.1 的 **samplewise nonexpansiveness**（$T_\xi$ 对 $\mathcal{D}$-几乎所有 $\xi$ nonexpansive）；TCS §1.1 转述 Cortild（其文献 [14]）时也强调这点，并对比自己只要 $f$ nonexpansive。

**原文给出的真实成立的 KM 例子**：

1. **共同不动点的旋转混合**（Cortild §2.3）：$T_1=I$，$T_2:x\mapsto e^{i\theta}x$，均匀抽样；原点是两者的公共不动点，原文明确写「Assumption 2.2 holds with $\sigma_*^2=0$」，同时 (BV) 对任意 $\theta\in(0,2\pi)$ 失败。这是 (VS) 严格弱于 (BV) 的原文实例。

2. **SGD**（Cortild §3.1）：$T_\xi=I-\gamma\nabla f_\xi$，$\gamma\in(0,2/L)$；在 (SGD-Ass)（$\mathbb{E}[\lVert\nabla f_\xi(x_*)\rVert^2]\le\sigma_*^2$，即 Bach–Moulines 式解处方差有限）下，原文算出 $\mathbb{E}[\lVert(T-T_\xi)x_*\rVert^2]=\gamma^2\mathbb{E}[\lVert\nabla f_\xi(x_*)\rVert^2]\le\gamma^2\sigma_*^2$，即 Assumption 2.2 成立（常数差 $\gamma^2$ 倍）。

3. **STOS**（Cortild §3.2）：$T_\xi=I-J_{\rho A}+J_{\rho B}\circ(2J_{\rho A}-I-\rho C_\xi\circ J_{\rho A})$，在 (MI3-Ass)（$\mathbb{E}[\lVert(C-C_\xi)J_{\rho A}p\rVert^2]\le\sigma_*^2$）下原文推出 $\mathbb{E}[\lVert(T_\xi-T)p\rVert^2]\le\rho^2\sigma_*^2$，Assumption 2.2 成立。SBF（§3.2，$B=0$，Corollary 3.4）与 SLTOS（§3.3，(Lifted-MI3-Ass)）同理。

**疑点**：无。

## 6. (MSS)：mean-square smoothness

**出处**：**两篇原文均未陈述 (MSS)**（全文检索无 mean-square smoothness 相关表述）。(MSS) 的原始出处在 STORM/variance-reduction 文献（Lee–Kim 等），不在这两篇里，**待验证**（需回那些原文补出处）。

两篇中可引用的最接近内容：

- Cortild Assumption 2.1 要求 $T_\xi$ **samplewise nonexpansive**。按本项目已记录的层级（`paper/main.tex` §4：samplewise NE $\Rightarrow$ Ass 4.1 $\Rightarrow$ MSS），§2.3 的例子（$T_1=I$ 与旋转 $T_2$ 都是 isometry，故 samplewise NE 成立）经我们自己的推导也满足 MSS 型条件——**这一步是本项目推断，不是两篇原文的陈述**，讲解时须说明来源。
- TCS §1.1 明确对比：Cortild 要 sampled functions nonexpansive，TCS 只要 $f$ nonexpansive、直接对噪声加矩条件。这说明两篇都没有以「噪声映射的均方正则性」形式提条件。

## 遗留问题汇总

1. (BC) 标签指向歧义：若指 Bravo–Cominetti 的 martingale 条件，原始陈述需读 Bravo–Cominetti 2024 原文（SIAM J. Control Optim. 62(1)）。
2. (BV) 真实成立的 KM 例子两篇都没给；候选出处为 Bravo–Cominetti / Iiduka 的应用节，待验证。
3. (MSS) 的出处与 KM 例子均不在这两篇；待回 Lee–Kim / STORM 一线文献补。
4. 任务给的 TCS 路径 `novelty-20261201/2611.13846.txt` 失效，实际在 `memory/readings/sources/novelty-20261201/2611.13846.txt`。
