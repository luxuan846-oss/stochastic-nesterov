【任务】
请做一次严格的查新（novelty check）。判断下面 5 个结果是否已有论文证明过。目标是找反例：优先找能推翻新颖性的论文。

【问题】
实 Hilbert 空间 H，求 x = T(x)，T(x) = E[T(x;ξ)]，Fix T 非空。
残差 r_k = ||x_k − T(x_k)||。

【假设】
A1 (samplewise NE)：对几乎每个 ξ，||T(x;ξ) − T(y;ξ)|| ≤ ||x − y||，对所有 x, y 成立。
A2 (variance at a solution)：存在 x* ∈ Fix T，E||T(x*;ξ) − x*||² ≤ σ*²。
不假设方差在全空间一致有界。

【等价说法，必须一并检索】
令 F(x;ξ) = x − T(x;ξ)，则 A1 等价于每个 F(·;ξ) 是 1/2-cocoercive，问题等价于求 F(x) = 0。
所以还要查 stochastic cocoercive equations、monotone inclusions、variational inequalities、root-finding。
相近假设：cocoercive in expectation、expected cocoercivity、mean-squared smoothness (MSS)、E||F(x;ξ)−F(y;ξ)||² ≤ ℓ<F(x)−F(y), x−y>。

【要查的结果】全部针对 last iterate，每步只抽 1 个新样本，不用增长的 batch。
R1. 在 A1 + A2 下，带 momentum 或 inertia 的方法达到 (E r_K²)^{1/2} = Õ(K^{-1/2})，总步数 K 可以预先给定。
R2. 同 R1，但参数不依赖 K，同一条轨道上对每个 k 成立，单循环，不重启。
R3. 在 A1 + A2 下，last iterate 的 almost-sure 速率，例如 r_k = O(k^{-1/2} polylog k) a.s.。
R4. Stochastic Fast KM（Boţ–Nguyen 的 Fast Krasnosel'skii–Mann 算法的随机版），尤其是用同一个样本 ξ_k 同时计算 T(x_k;ξ_k) 和 T(x_{k−1};ξ_k) 的版本：
x_{k+1} = (1−λ_k)x_k + λ_k T(x_k;ξ_k) + (1−s)k/(k+α)·(x_k−x_{k−1}) + sk/(k+α)·(T(x_k;ξ_k)−T(x_{k−1};ξ_k))，
λ_k = sα/(2(k+α))，α > 2，s 为常数。
R5. 把上述算法改写成 STORM 型递推，或指出两者的关系。

【必读论文，先读全文，再查它们引用的和引用它们的论文】
1. Cortild, Cartis, Peypouquet, arXiv:2604.22581（stochastic KM，提出 A1 + A2）
2. Tamizholi, Chandak, Singh, arXiv:2611.13846（stochastic KM 的 last-iterate 速率）
3. Yang, Jiang, Chi, Cutkosky, Xiao, arXiv:2609.28543（stochastic inertial KM）
4. Jiang 等, arXiv:2612.29715（inertial KM 用于 optimizer）
5. Lee, arXiv:2611.41468（SDAKM）
6. Lee, Kim, arXiv:2609.35631（VRAF / RRSEG）
7. Tran-Dinh, Nguyen-Trung, arXiv:2508.16791（VAPEG）
8. Chen, Luo, arXiv:2208.05925（RAIN）
9. Boţ, Nguyen, Fast Krasnosel'skii–Mann algorithm（确定性原文）
另查：stochastic Halpern iteration 加 variance reduction（Cai 等）、Bravo–Cominetti 的 stochastic KM、STORM（Cutkosky–Orabona）、stochastic OGDA / extragradient、stochastic Nesterov 在 cocoercive 或 interpolation 条件下的结果。

【检索范围】
arXiv（math.OC, cs.LG, stat.ML）、Google Scholar、Semantic Scholar、OpenReview、Optimization Online。
期刊重点：Math. Program., SIOPT, MOR, FoCM, JOTA, JMLR。会议重点：COLT, NeurIPS, ICML, ICLR, AISTATS。
不限年份，重点查 2022 年至今，特别是最近 6 个月。

【判断规则】
1. 必须读全文中的定理，不能只看摘要。
2. 对每篇相关论文核对：噪声假设、每步样本数、每步算子计算次数、batch 是否增长、参数是否依赖 K、输出是 last iterate 还是平均点或随机点、指标是 r_k 还是 r_k²、结果是期望还是 a.s.。
3. 如果某个结果能由已有定理直接推出，写出推导，并标明“推论，原文未写”，与“原文已证”分开。
4. 查不到或读不到全文时，写“未核实”，不要猜。不要编造论文、编号或定理号。

【输出】
1. 结论表：R1–R5 各一行，判定为“已有 / 可由已有结果直接推出 / 部分重合 / 未找到”，并给出最接近的论文和定理编号。
2. 对比表：最接近的 10 篇以内，按判断规则第 2 条的各项列出。
3. 每个“已有”或“部分重合”的判定，写出原定理的假设和结论、页码、链接，并说明与 R 的差别。
4. 检索记录：用过的关键词、数据库、检索日期，以及没能覆盖的部分。
5. 用中文回答，术语保留英文。
