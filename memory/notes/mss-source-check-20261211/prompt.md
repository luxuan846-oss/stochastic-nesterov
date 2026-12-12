任务：文献核查（只读，不改任何文件，不调用 MCP 工具）。用中文回答，术语保留英文。

背景：我们的稿件研究 stochastic Krasnoselskii–Mann (KM) 迭代求 nonexpansive 算子 T 的不动点，随机 oracle 为 T(x;ξ)，E_ξ[T(x;ξ)]=T(x)。稿件写了如下假设并配引用句：
(MSS)  E_ξ ||T(x;ξ) − T(y;ξ)||^2 ≤ ||x − y||^2  for all x,y  （mean-square nonexpansive）
引用句原文："The following assumption is widely used in variance-reduction methods \citep{cortild2026stochastic,trandinh2024vrfkm}."
其中 cortild2026stochastic = Cortild, Cartis, Peypouquet, arXiv:2604.22581（stochastic KM）；trandinh2024vrfkm = Tran-Dinh 等关于 variance-reduced Fast KM 的论文。

请在算子领域（fixed-point iteration、monotone inclusion、variational inequality、co-coercive / Lipschitz 算子的随机与 variance-reduced 方法）查：
1. Cortild–Cartis–Peypouquet 与 Tran-Dinh VFKM 各自对采样算子做的是什么假设（逐样本 nonexpansive？mean-square？average co-coercivity？），给出假设编号与原文逐字短引。
2. 算子领域里明确使用 (MSS) 或其等价形式（mean-square Lipschitz / mean-squared Lipschitz with constant L 的特例 L=1、average Lipschitz、expected co-coercivity）的论文，按年份列出，每条写：作者、标题、arXiv 号或期刊、假设编号、原文写法、是否用于 variance reduction。尽量找到最早出处（例如 Palaniappan–Bach 2016、Alacaoglu–Malitsky 2022、Cai et al.、Loizou et al. 的 expected co-coercivity 等，需核实）。
3. 结论：原引用句是否成立；给出建议改写的一句英文与应引用的 2–4 篇文献（只选你读到全文、能给出假设编号的）。
要求：只写原文明确陈述的内容；无法核实的条目标「未核实」。不编造编号或引句。
