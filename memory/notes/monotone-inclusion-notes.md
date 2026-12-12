# 单调包含、不动点与分裂算法笔记

## 1. 单调包含问题

找 $z^\star$ 使得 $0 \in T(z^\star)$，其中 $T$ 是极大单调算子。

**极大单调的作用**：保证 resolvent $J_{\gamma T} = (I + \gamma T)^{-1}$ 在全空间有定义且单值（Minty 定理）。没有极大性，resolvent 可能定义域不全，backward 步无法执行。

## 2. 与不动点的等价关系

$$0 \in T(x) \iff x = J_{\gamma T}(x)$$

$T$ 的零点集 $=$ $J_{\gamma T}$ 的不动点集。$J_{\gamma T}$ 是 firmly nonexpansive 的，所以不动点理论直接适用。

反方向：$x = F(x)$（$F$ 非扩张）$\Rightarrow$ $0 \in (I - F)(x)$，而 $I - F$ 在 $F$ firmly nonexpansive 时是 $\frac{1}{2}$-cocoercive 的单调算子。

**两种视角的分工**：单调性分析解的存在性和算子结构，不动点理论分析迭代收敛性。

## 3. 从优化问题到算子——对应表

| 优化问题 | $F$ | $A$ | 最优性条件 |
|---------|-----|-----|-----------|
| $\min f(x)$，$f$ 光滑凸 | $\nabla f$ | $0$ | $\nabla f(x^\star) = 0$ |
| $\min f(x) + g(x)$，$f$ 光滑，$g$ 非光滑凸 | $\nabla f$ | $\partial g$ | $0 \in \nabla f(x^\star) + \partial g(x^\star)$ |
| $\min_C f(x)$，约束优化 | $\nabla f$ | $N_C$（法锥） | $0 \in \nabla f(x^\star) + N_C(x^\star)$ |
| $\min_x \max_y \Psi(x,y) + g(x) - h(y)$ | $(\nabla_x \Psi, -\nabla_y \Psi)$ | $(\partial g, \partial h)$ | $0 \in F(z^\star) + A(z^\star)$ |
| 变分不等式 VI$(C, F)$ | $F$ | $N_C$ | $0 \in F(x^\star) + N_C(x^\star)$ |

**关键区别**：前三行的 $F$ 是某个标量函数的梯度（Jacobian 对称），后两行不是。没有原函数 $\Rightarrow$ 没有目标函数值可监控，只能用 residual $\|F(z) + A(z)\|$ 度量收敛。

### 各算子的 resolvent 是什么

- $A = \partial g$ $\Rightarrow$ $J_{\gamma A} = \mathrm{prox}_{\gamma g}$（proximal operator）
- $A = N_C$ $\Rightarrow$ $J_{\gamma A} = \mathrm{proj}_C$（投影）
- 一般极大单调 $A$ $\Rightarrow$ $J_{\gamma A}$ 存在且单值，但不一定有闭式

### $\partial g$ 与极大单调的关系

$g$ proper closed convex $\Rightarrow$ $\partial g$ 自动极大单调。反之不成立：不是每个极大单调算子都是某个凸函数的次梯度。

## 4. 随机 oracle 的对应

随机 oracle $\hat{F}_\xi(z) = F(z) + \delta_\xi(z)$，$\mathbb{E}[\delta_\xi] = 0$，$\mathbb{E}\|\delta_\xi\|^2 \leq \sigma^2$。

| 算子语言 | 优化语言 |
|---------|---------|
| $F(x) = \mathbb{E}_\xi[\hat{F}_\xi(x)]$ | $\nabla f(x) = \mathbb{E}_\xi[\nabla \ell(x;\xi)]$，$f$ 是期望损失 |
| 随机 oracle $\hat{F}_\xi(x)$ | 单样本梯度 $\nabla \ell(x;\xi)$（SGD 用的） |
| 方差 $\sigma^2$ | SGD 梯度噪声方差 |
| resolvent 精确计算 | prox 有闭式解（如 soft thresholding） |
| 噪声衰减 $\sigma_k^2 \asymp k^{-q}$ | mini-batch 大小 $\asymp k^q$，或采样精度在提高 |

## 5. 五种分裂套路

你在优化里已经认识这些算法，单调包含里的"套路"就是同一批算法的算子版本：

| 你熟悉的优化算法 | 算子版本 |
|----------------|---------|
| Gradient descent | Proximal point（$F$ 整体做 resolvent） |
| Proximal gradient (ISTA/FISTA) | Forward-backward |
| ADMM | Douglas-Rachford 的对偶形式 |
| Extragradient / Mirror-prox | Forward-backward-forward (Tseng) |
| Chambolle-Pock / PDHG | Primal-dual 分裂 |

区别只在于：优化里 $F = \nabla f$ 有原函数，可以用函数值下降分析；算子版本去掉这个假设，用 resolvent 和不动点分析。算法迭代形式完全一样。

### 套路一：Proximal Point（不分裂）

$T = F + A$ 整体处理，$x_{k+1} = J_{\gamma T}(x_k)$。概念原型，实用性有限。

### 套路二：Forward-Backward

**条件**：$F$ cocoercive（$\Rightarrow$ 单值，可直接求值），$A$ 极大单调。

$$x_{k+1} = J_{\gamma A}(x_k - \gamma F(x_k))$$

优化语言：proximal gradient。收敛要求 $\gamma < 2\beta$（$\beta$ 是 cocoercivity 常数）。

### 套路三：Douglas-Rachford

**条件**：$F$、$A$ 都是极大单调，都不能直接求值，只能分别算 resolvent。

辅助变量 $w$ 上迭代：$T_{DR} = \frac{1}{2}(I + R_A R_B)$，$R_T = 2J_T - I$。收敛后 $x^\star = J_B(w^\star)$。ADMM 是其对偶形式。

### 套路四：Forward-Backward-Forward（Tseng）

**条件**：$F$ 单调 + Lipschitz（不需要 cocoercive），$A$ 极大单调。

$$y_k = J_{\gamma A}(x_k - \gamma F(x_k)), \quad x_{k+1} = y_k + \gamma(F(x_k) - F(y_k))$$

比套路二多一次 forward 求值，矫正 cocoercivity 缺失。Extragradient 是 $A = N_C$ 的特例。

### 套路五：Primal-Dual 分裂

**条件**：$0 \in A(x) + L^* B(Lx)$，$L$ 是线性算子。$B$ 的 resolvent 和 $L$ 耦合，前四种做不了。引入对偶变量 $(x, u)$。Chambolle-Pock / Condat-Vu 属此类。

### 选择逻辑

$F$ 能直接求值的部分越多 $\Rightarrow$ 每步越便宜，但对 $F$ 的性质要求越强。只能算 resolvent 的部分越多 $\Rightarrow$ 每步越贵，适用范围越广。

## 6. 这篇论文（Lee & Kim 2026）的定位

问题：$0 \in F(z^\star) + A(z^\star)$，$F$ 单调 Lipschitz，随机 oracle 访问；$A$ 极大单调，resolvent 精确。

**VRAF 用套路二**（anchored forward-backward + STORM 方差缩减）：

- 每步 2 次 oracle 查询，方差项 $O(\sigma^2/N)$ 最优
- 确定性项 $O(\bar{L}^2 D^2/N)$，不是最优（没加 extragradient 矫正）
- 需要 same-sample access + Lipschitz noise

**RRSEG 用套路四**（forward-backward-forward + 递归正则化）：

- 每步 2 次独立 oracle 查询
- 确定性项 $O(L^2 D^2/N^2)$ 最优，方差项 $O(\sigma^2 \log^3 N / N)$ 近最优
- 不需要 same-sample access，不需要 Lipschitz noise

**不可能性结果**（Theorem 5.1）：$O(LD/\sqrt{\epsilon} + \sigma^2/\epsilon)$ oracle 复杂度不可达，确定性最优和方差最优不能同时实现。
