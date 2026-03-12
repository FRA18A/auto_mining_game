# 🇨🇳 终极智能扫雷 (Ultimate AI Minesweeper)

## 📖 简介

这是一个基于原生 HTML/JavaScript/CSS 构建的现代网页版扫雷游戏。它不仅复刻了经典扫雷的核心玩法，还加入了**无限拖拽缩放的画布**、**智能防猜生成算法**以及**高性能 AI 推理辅助引擎**。无需任何后端或框架支持，开箱即玩！

## ✨ 核心特性

* **无限视界 (Infinite Canvas)**：抛弃传统固定窗口，支持使用鼠标滚轮无极缩放，左键按住平移拖拽，轻松驾驭超大规模（如 100x100）的宏大雷区。
* **智能防猜生成 (Smart Map Generation)**：
* **边缘无雷**：地图最外围一圈强制设定为安全区。
* **首击安全**：第一次点击绝对不会踩雷，且仅保护该点击位置。
* **虚拟预演机制**：在后台进行多次地图生成模拟，挑选出逻辑最顺畅、纯靠基础推理能解开最多格子的布局，极大地减少了“必须靠50/50盲猜”的恶心死局。


* **AI 辅助求解器 (AI Solver Assistant)**：
* **自动基础推理**：后台按设定间隔（如 0.1 秒）自动执行排雷和揭开安全格的操作，解放双手。
* **复杂推理引擎**：遇到卡壳时，支持一键执行高级“减法/子集逻辑”，通过对比相邻数字格的未知区域关系来强行破局。


* **极致性能优化 ($O(K)$)**：引入 `Active Frontier`（活跃边界集）算法。推理引擎不再遍历全局，只计算那些周边仍有未知区域的活跃数字格，即使在超大地图下也能保证丝般顺滑的运算。

## 🎮 玩法与操作

1. **左键单击**：翻开格子。
2. **右键单击**：标记 / 取消标记地雷（🚩）。
3. **鼠标滚轮**：放大 / 缩小地图。
4. **按住左键拖动**：平移地图视角。
5. **顶部控制栏**：可自定义行数、列数、地雷密度，以及控制 AI 推理的间隔速度。

## 🚀 运行方法

极其简单：只需将代码保存为 `minesweeper.html`，然后双击使用任何现代浏览器（Chrome, Edge, Safari 等）打开即可开始游戏。

---

# 🇺🇸 Ultimate AI Minesweeper

## 📖 Introduction

A modern, browser-based Minesweeper game built with vanilla HTML, JavaScript, and CSS. Beyond the classic gameplay, it features an **infinitely draggable and zoomable canvas**, a **smart anti-guess map generation algorithm**, and a **high-performance AI reasoning assistant**. No installation, backend, or frameworks required—just open and play!

## ✨ Key Features

* **Infinite Canvas**: Say goodbye to fixed windows. Use your mouse wheel to zoom in/out and left-click to drag and pan across massive minefields (e.g., 100x100 grids) with ease.
* **Smart Map Generation**:
* **Mine-Free Edges**: The outermost perimeter of the map is strictly guaranteed to be a safe zone.
* **First Click Safe**: Your very first click is guaranteed to be safe, with strict precision targeting only the clicked cell.
* **Virtual Simulation**: Generates multiple boards in the background and selects the one that can be solved the furthest using pure logic, drastically minimizing unwinnable "50/50 guess" situations.


* **AI Solver Assistant**:
* **Auto Simple Reasoning**: Automatically flags mines and reveals safe cells at your preferred interval (e.g., 0.1s), saving you from tedious clicks.
* **Complex Reasoning**: When stuck, trigger advanced subset/subtraction logic with one click to analyze neighboring patterns and break the deadlock.


* **Extreme Performance ($O(K)$)**: Powered by an `Active Frontier` algorithm. The AI only evaluates active number cells bordering unrevealed squares, completely ignoring resolved areas. This guarantees silky-smooth reasoning loops even on gigantic maps.

## 🎮 Controls

1. **Left Click**: Reveal a cell.
2. **Right Click**: Flag / unflag a mine (🚩).
3. **Mouse Wheel**: Zoom in / out.
4. **Click & Drag (Left Button)**: Pan the camera across the map.
5. **Control Panel**: Customize rows, columns, mine density, and AI reasoning speed at the top of the screen.

## 🚀 How to Run

It's simple: Save the code as a `minesweeper.html` file and open it in any modern web browser (Chrome, Edge, Safari, etc.) to start playing immediately.


由Gemini辅助创作
Created by Gemini
