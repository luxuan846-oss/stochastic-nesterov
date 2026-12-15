# Stochastic Fast RFB 研究工作区

本仓库保存论文 *Stochastic Fast Reflected Forward--Backward Method for Monotone Inclusions* 的推导、审查、文献与讨论材料。论文研究随机 oracle 下求解 $0\in F(z)+A(z)$ 的 Stochastic Fast RFB，回答两个问题：有界样本数下能否保住 almost sure $o(1/k)$ last-iterate 速率（必要性，§3），以及最少多少样本增长能恢复它（充分性，§4）。

**当前状态：** 当前优先工作稿为 `stochastic_Fast_KM/main.tex`（Stochastic Fast KM）；Stochastic Fast RFB 主稿（`Stochastic_Fast_FBS/main.tex`）暂缓，Fast OGDA 旧稿在其中以 `\iffalse` 归档。进度以 [core/PROJECT_STATUS.md](core/PROJECT_STATUS.md) 为准，研究问题、故事线与表述口径以 [core/定位.md](core/定位.md) 为准。

## 从这里开始阅读

1. [项目状态](core/PROJECT_STATUS.md) 与 [研究定位](core/定位.md)。
2. 论文源文件：[Stochastic Fast KM](stochastic_Fast_KM/main.tex)、[Stochastic Fast RFB](Stochastic_Fast_FBS/main.tex) 与 [编译说明](memory/notes/paper-README.md)。
3. 推导与审查：[复合情形主定理](memory/notes/overnight-20261029/E-composite.md)、[推导总览](memory/notes/overnight-20261029/SUMMARY.md)（从「第二轮」读起）。
4. 文献：[核心写作范文清单](core/文献清单.md)、[查新证据表](memory/notes/novelty-evidence-20261201.md)、[文献种子清单](memory/notes/lit-seed-list-20261125.md)。
5. 写作：[固定表达](core/writing-phrasebook.md)、[写作参照](core/writing-sources.md)、[交接材料](core/handoff/)。

## 目录结构

- `core/`：项目状态、研究定位、文献清单、写作固定表达与交接材料。
- `stochastic_Fast_KM/`：Stochastic Fast KM 论文源文件（`main.tex`、`refs.bib`）及讨论讲稿（`discussion/`）。
- `Stochastic_Fast_FBS/`：Stochastic Fast RFB 论文源文件（`main.tex`、`references.bib`），是 Overleaf 项目的 git 克隆。
- `memory/`：研究资料区，含 `notes/`（推导与文献笔记）、`plan/`（工作计划）、`readings/`（精读与文献原文）、`literature/`（论文源码）、`meetings/`（组会与讨论材料）及 `dialogue/`（对话记录）。

## 使用说明

- `Stochastic_Fast_FBS/` 有独立的 git 历史：修改后在该目录提交并 `git push` 到 Overleaf；协作者在 Overleaf 上改过时先 `git pull`。外层仓库不跟踪 `Stochastic_Fast_FBS/`。
- `Stochastic_Fast_FBS/main.pdf` 是本地编译结果，不上传 Overleaf。
- 2026 年 10 月的 Fast KM 与 Fast OGDA 材料（`memory/meetings/261016-*`、`memory/readings/261014-*`）是历史记录，结论以 `core/` 为准。
