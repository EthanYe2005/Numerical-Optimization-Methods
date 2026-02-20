# 最优化方法学习笔记 (Optimization Methods Lecture Notes)

![LaTeX](https://img.shields.io/badge/LaTeX-Compiled-008080?logo=latex)
![Course](https://img.shields.io/badge/Course-Optimization_Methods-blue)
![University](https://img.shields.io/badge/University-RUC-red)

## 📝 简介 (Introduction in Chinese)

本仓库包含《最优化方法》课程的完整 LaTeX 复习笔记。内容主要参考了中国人民大学《数据科学优化方法》以及北京大学高立教授的《数值最优化方法》。

本笔记从无约束优化的经典算法（梯度下降、牛顿法）出发，一路深入到现代机器学习和数据科学中极其重要的复合优化前沿算法（近端算子、ADMM）。笔记中不仅包含了严谨的最优性条件推导，还高度凝练了各个算法的迭代公式与核心思想，是期末备考以及科研查阅算法细节的绝佳速查手册。

## 📖 About This Repository (Introduction in English)

This repository contains comprehensive LaTeX lecture notes and review materials for the **Optimization Methods** (or Optimization for Data Science) course. 

The notes bridge the gap between classical numerical optimization and modern machine learning algorithms. They cover the theoretical foundations of optimality conditions, classical methods for unconstrained optimization (e.g., Newton's method, Conjugate Gradient), and advanced techniques for non-smooth/composite optimization problems, such as Proximal Gradient Descent and the Alternating Direction Method of Multipliers (ADMM). Designed with custom LaTeX macros for clean mathematical typesetting.

## 📚 核心内容结构 (Table of Contents)

笔记主要包含以下几个核心模块：

1. **无约束最优化基础 (Unconstrained Optimization)**
   * 局部/全局最优解的定义
   * 一阶/二阶最优性条件（必要条件与充分条件）
   * 经典迭代算法框架
2. **经典优化算法 (Classical Algorithms)**
   * 最速下降法 (Steepest Descent / Gradient Descent)
   * 牛顿法与拟牛顿法 (Newton & Quasi-Newton Methods)
   * 共轭梯度法 (Conjugate Gradient Method)
3. **复合优化与前沿算法 (Composite Optimization & Advanced Methods)**
   * 近端算子 (Proximal Operator) 的定义与推导
   * 近端梯度下降法 (Proximal Gradient Method)
   * 增广拉格朗日函数 (Augmented Lagrangian)
   * 交替方向乘子法 (ADMM - Alternating Direction Method of Multipliers)

## 🛠️ 如何编译 (How to Compile)

本笔记使用 LaTeX 编写，调用了 `ctexart` 文类，并使用了 `tcolorbox` 进行重点框排版。为了方便数学公式的书写，导言区自定义了大量粗体向量快捷命令（如 `\vx`, `\vy`, `\vtheta` 等）。

强烈建议使用 **XeLaTeX** 进行编译，以确保中文与复杂数学宏包（`bm`, `amsmath`, `amssymb`）的完美兼容：

1. 克隆本仓库到本地：
   `git clone https://github.com/YourUsername/YourOptimizationRepo.git`

2. 使用你偏好的 LaTeX 编辑器（如 TeXstudio, VS Code + LaTeX Workshop, 或 Overleaf）。

3. 选择 **XeLaTeX** 作为编译引擎编译主文件（如 `最优化方法.tex`）。

## 🤝 贡献与反馈 (Feedback & Contributions)

优化算法的推导中往往包含了大量的矩阵求导和角标变换，如果你在阅读笔记的过程中发现了任何笔误（Typo）或者公式推导错误，非常欢迎提交 **Issue** 讨论，或者直接发起 **Pull Request** 帮我修正！