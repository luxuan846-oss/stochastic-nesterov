# Monotone inclusion 基础：从 min 到 $0\in M(z)+F(z)$（2026-11-10）

整理自 2026-11-10 的问答。用途：回答 Boţ 的问题“Fast OGDA 做的问题和 fixed point 有什么不同”，以及“为什么考虑 monotone”。

主线：**所有性质都是对内积 $\langle F(x)-F(y),x-y\rangle$ 的下界要求；下界越弱，问题类越大，算法需要的修正越多。**

## 1. 为什么看内积

取最简单的迭代 $x_{k+1}=x_k-\eta F(x_k)$，$x^\star$ 满足 $F(x^\star)=0$。展开到解的距离：

$$
\lVert x_{k+1}-x^\star\rVert^2=\lVert x_k-x^\star\rVert^2-2\eta\langle F(x_k)-F(x^\star),x_k-x^\star\rangle+\eta^2\lVert F(x_k)\rVert^2 .
$$

- 第二项是内积。它为正，距离才缩小。
- 第三项总为正，会把距离增大。要抵消它，内积至少要和 $\lVert F(x_k)\rVert^2$ 同阶。
- 范数只衡量输出变化的大小；内积衡量输出变化和输入变化是否同向，也就是沿 $-F$ 走是否朝向解。

空间是 Hilbert space，距离和内积都有。看内积的原因是它就是展开式里的交叉项。

## 2. 四个性质

记 $\Delta F=F(x)-F(y)$，$\Delta x=x-y$。

| 性质 | 定义 | 理解 | 例子 |
|---|---|---|---|
| cocoercive，参数 $\frac1L$ | $\langle\Delta F,\Delta x\rangle\ge\frac1L\lVert\Delta F\rVert^2$ | 输出只要变了，就有一部分沿输入变化的方向；排除纯旋转 | $\nabla f$（$f$ 凸、$L$-smooth），$\mathrm{Id}-T$（$T$ nonexpansive，参数 $\frac12$） |
| monotone | $\langle\Delta F,\Delta x\rangle\ge0$ | 输出不往反方向动；允许垂直 | 旋转 $(y,-x)$，KKT 算子 |
| $\rho$-co-hypomonotone | $\langle\Delta F,\Delta x\rangle\ge-\rho\lVert\Delta F\rVert^2$ | 允许内积为负，负的程度受 $\lVert\Delta F\rVert^2$ 控制 | 部分 nonconvex-nonconcave minimax |
| $L$-Lipschitz | $\lVert\Delta F\rVert\le L\lVert\Delta x\rVert$ | 只限制大小，决定步长 | 以上都假设它 |

关系：cocoercive 推出 monotone 和 $L$-Lipschitz；monotone 推出 co-hypomonotone。

对照第 1 节的展开式：

- cocoercive：第二项能抵消第三项，梯度下降和 KM 收敛。
- 只有 monotone：第二项可以为 0，第三项抵消不掉，简单迭代发散，需要修正步。

## 3. 从 min 出发的四个例子

| 问题 | 算子 | 性质 | 算法 |
|---|---|---|---|
| $\min f(x)$，$f$ 凸、$L$-smooth | $F=\nabla f$ | cocoercive | 梯度下降，Nesterov |
| $\min_x\max_y xy$ | $F(x,y)=(y,-x)$ | monotone，Lipschitz，没有 cocoercivity | GDA 发散；extragradient，OGDA |
| $\min f(x)$ s.t. $Bx=b$ | Lagrangian $f(x)+\langle\lambda,Bx-b\rangle$ 给出 $F=(\nabla f(x)+B^\top\lambda,\ b-Bx)$ | monotone，Lipschitz | Fast OGDA |
| $\min f(x)$ s.t. $x\in C$ 或 $Bx-b\in-K$ | 同上的 $F$，约束进 $M=N_C$ | $M$ maximally monotone | Fast RFB |

- $f$ 凸等价于 $\nabla f$ monotone。凸优化是 monotone 问题里最好的一类。
- $F(x,y)=(y,-x)$ 是 skew-symmetric 线性算子，满足 $\langle F(z),z\rangle=0$，不是任何函数的梯度。
- 线性情形的精确表述：$F(z)=Az$ 是 monotone，当且仅当对称部分 $\frac12(A+A^\top)$ 半正定。对称部分是某个凸二次函数的梯度；skew-symmetric 部分 $\frac12(A-A^\top)$ 对内积的贡献为 0，对它没有任何限制。**所以 monotone 算子类包含凸函数的梯度，也包含 skew-symmetric 线性算子，后者是凸优化里没有的。**
- 约束一出现，凸优化变成 Lagrangian 的 saddle point，线性耦合项就是反对称算子。所以带约束的 min 本身是 monotone inclusion。

## 4. 问题 $0\in M(z)+F(z)$

Fast RFB 的设定（Boţ–Nguyen–Zong）：求 $z$ 使 $0\in M(z)+F(z)$。

**$M:\mathcal H\to2^{\mathcal H}$，maximally monotone**

- 集值：$M(z)$ 是 $\mathcal H$ 的子集，可以含多个点，也可以为空。
- monotone：任意 $u\in M(x)$、$v\in M(y)$，有 $\langle u-v,x-y\rangle\ge0$。
- maximal：图不能再加入新点而保持 monotone。
- Minty 定理：$M$ maximally monotone，当且仅当 resolvent $J_{\eta M}=(\mathrm{Id}+\eta M)^{-1}$ 在全空间有定义，且是单值的 firmly nonexpansive 映射。“极大”保证 resolvent 这一步总能算出唯一的点。
- 例子：normal cone $N_C$（$J_{\eta M}$ 是投影），凸函数的 $\partial g$（$J_{\eta M}$ 是 prox）。

**$F:\mathcal H\to\mathcal H$，单值，monotone，$L$-Lipschitz**

- 例子：$\nabla f$，KKT 算子。

**和一般 monotone inclusion $0\in A(z)$ 的关系**

- 作为问题：$M+F$ 本身是 maximally monotone，所以它是一般 monotone inclusion 的特例。
- 区别在访问方式：一般问题只能用 proximal point，要算整个算子的 resolvent。拆开后每步只需一次 $F$ 的求值和一次 $J_{\eta M}$。
- $M$ 的作用：装集值、非光滑的部分，让问题能带约束。Fast OGDA 是 $M=0$ 的情形，即 $F(z)=0$。

## 5. 层次和算法

$$
\text{convex min}\subset\text{cocoercive}\subset\text{monotone Lipschitz}\subset\text{co-hypomonotone}\subset\text{一般 non-monotone}
$$

| 类 | 问题 | 确定性加速算法 |
|---|---|---|
| convex min | $\min f$ | Nesterov |
| cocoercive / fixed point | $x=Tx$，$T$ nonexpansive | Fast KM |
| monotone Lipschitz | $F(z)=0$ | Fast OGDA |
| monotone Lipschitz 加 maximally monotone | $0\in M(z)+F(z)$ | Fast RFB |
| co-hypomonotone | 同上，$F$ 或 $M$ 放宽 | VAPEG 一类 |

**Fast OGDA 和 fixed point 的区别**：fixed point 问题里 $V=\mathrm{Id}-T$ 自带 cocoercivity，Fast KM 的证明用它。Fast OGDA 的 $F$ 只有 monotone 加 Lipschitz，允许 skew-symmetric 部分，所以需要 optimistic 修正步。包含方向：fixed point 类 $\subset$ monotone Lipschitz 类。

## 6. Non-monotone

- 对应 nonconvex-nonconcave minimax，例子是 GAN 和 adversarial training。地位和 nonconvex 相同：应用多，性质差。
- 比 nonconvex min 更难：nonconvex min 有函数值可下降，梯度下降能让 $\lVert\nabla f\rVert\to0$。non-monotone 算子没有可下降的函数值，迭代可以一直转圈，$\lVert F(z_k)\rVert\to0$ 没有保证。
- 文献只做带结构的子类：weak Minty 条件，co-hypomonotone。

## 7. 要记住的三句话

1. 凸函数的梯度是 monotone 算子；skew-symmetric 线性算子也是 monotone，但不是梯度。带约束的凸优化和 convex-concave minimax 的最优性条件都是 monotone inclusion。
2. cocoercive 能抵消展开式里的 $\eta^2\lVert F\rVert^2$，monotone 不能，所以从 Fast KM 到 Fast OGDA 要加修正步。
3. $M$ 用 resolvent 访问，$F$ 用求值访问；maximal monotonicity 保证 resolvent 处处有定义。
