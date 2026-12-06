# Stochastic Fast OGDA / Fast KM 研究工作区

本仓库保存随机 Fast OGDA（主线）与随机 Fast Krasnosel'skiĭ–Mann 方法（对照线）的论文草稿、推导审查、文献缓存与讨论记录。

**当前状态：** 主线为 stochastic Fast OGDA（单调方程与 inclusion），stochastic Fast KM 作为对照。项目入口见 [core/PROJECT_STATUS.md](core/PROJECT_STATUS.md)，研究问题与调研口径见 [core/定位.md](core/定位.md)。

## 从这里开始阅读

1. [Fast OGDA 主线草稿](paper/main.tex)、[推导总览](memory/notes/overnight-20261029/SUMMARY.md)、[Fast KM 对照稿](paper/main.tex)与[编译说明](memory/notes/paper-README.md)。
2. [10 月 16 日研究背景、动机与科学问题](memory/meetings/261016-研究动机-背景-科学问题.md)及[英文讨论稿](memory/meetings/261016-question-for-Bot.md)：候选问题、例子与待证目标。
3. [研究报告](memory/readings/261014-stochastic-km-research-report.md)、[证明笔记](memory/readings/261014-stochastic-fast-km-proof.md)、[证明核查](memory/readings/261014-stochastic-km-proof-audit.md)及[AFP 覆盖关系](memory/readings/261014-AFP-coverage-check.md)。
4. [Claude 与 Codex 对话索引](memory/dialogue/README.md)与[GPT Pro 研究评议指令](memory/meetings/reviews/gpt-pro-research-review-prompt.md)。

## 目录结构

- `core/`：项目状态（`PROJECT_STATUS.md`）与研究定位（`定位.md`）。
- `paper/`：Fast KM 对照稿（`main.tex`）与 Fast OGDA 主线稿（``）。
- `memory/`：研究资料区，含 `notes/`（推导与文献笔记）、`plan/`（工作计划）、`readings/`（精读与文献原文）、`meetings/`（组会与讨论材料）及 `dialogue/`（对话记录）。

## 使用说明

论文编译见 [memory/notes/paper-README.md](memory/notes/paper-README.md)。`paper/` 是 Overleaf 项目的 git 克隆，修改后在该目录提交并 `git push`。临时依赖、编译中间文件、本机配置和嵌套 Git 元数据不纳入版本管理。
