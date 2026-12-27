# 万象试炼 · 英雄冒险（Wanxiang Hero）

本项目是从原 `wanxiang-trial` 仓库独立剥离出的 **Godot 4 经典英雄冒险（ARPG 闯关）** 独立代码库（包含 v0.1–v0.25 的原型、角色/场景资产、测试与历史文档）。原仓库现专注于 Three.js / Node.js 技术栈的「万象军团（RTS）」。

## 目录结构

- `game/`：Godot 4 工程主目录（打开 `game/project.godot` 即可运行）
- `tests/`：Godot 战斗与场景测试套件
- `art/`：角色、外庭场景、奇物与立绘概念图、Blender 源文件与导出资产
- `tools/`：Godot 截图/渲染脚本、Blender 建模脚本、音频生成与打包脚本
- `docs/`：v0.1–v0.25 玩法设计、美术规范与版本记录
- `builds/`：本地历史构建产物（默认不纳入 Git 追踪）

## 运行方式

1. 使用 Godot 4.7.2 打开 `game/project.godot`，直接运行主场景。
2. 键鼠操作：WASD / 方向键移动、右键精确瞄准、左键普攻、Q 防御、Space 位移、E / 1 / 2 技能、F 交互、B 万象构筑、Tab 全景、Esc 菜单。
