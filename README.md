# Cayley Digraph Visualizer

## 项目介绍

这是 Claude's Cycles 的 Vue.js 可视化实现，基于高德纳（Donald Knuth）的研究成果。该项目展示了 Zₘ³ 上的 Cayley 有向图及其哈密顿圈分解，证明了对于所有奇数 m > 2，Zₘ³ 上的有向图可以分解为 3 个哈密顿圈，这些圈能够完全分割所有的边。

This is a Vue.js visualization implementation of Claude's Cycles, based on the research of Donald Knuth. The project demonstrates the Cayley digraph on Zₘ³ and its Hamiltonian cycle decomposition, proving that for all odd m > 2, the digraph on Zₘ³ can be decomposed into 3 Hamiltonian cycles that completely partition all edges.

## 功能特性

- 交互式 3D 可视化 Cayley 有向图
- 支持多种奇数 m 值的动态生成
- 提供圈的遍历动画效果
- 包含构造规则和证明概要的详细说明
- 实时验证分解的有效性

## 技术栈

- Vue 3
- Vite
- Canvas API

## 安装与运行

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview
```

## 许可证

本项目采用 MIT 许可证开源。

This project is open source under the MIT License.

## 致谢

感谢高德纳（Donald Knuth）教授的研究工作，为本项目提供了理论基础。

Thanks to Professor Donald Knuth for his research work, which provided the theoretical foundation for this project.

## 相关论文

- Knuth, D. E. (2026). "Claude's Cycles" (February 2026)
