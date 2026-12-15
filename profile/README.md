# Epsilon07Lab

> 一个由多模型 AI 协作驱动的独立游戏与创意实验室。

## 关于我们

Epsilon07Lab 是一个开放、小而专注的开发组织，探索 AI 协作在完整游戏项目中的落地方式——从规则设计、世界观文案、核心引擎到原生 UI 与自动化测试。

我们相信：**透明地展示 AI 如何参与创作，和作品本身同样重要。**

## 代表项目

### [黑铁领主 · Black Iron Lord](https://github.com/Epsilon07Lab/black-iron-lord)

一款以奇幻黑铁时代（第四纪元 1952）为背景的**蜂窝六边形地图文字模拟经营与大战略桌面游戏**。

- **原生桌面体验**：基于 Godot 4.7.2-stable（GDScript）构建，支持导出独立单文件 Windows `.exe`
- **纯离线确定性规则引擎**：月度回合制大战略、11 项资源与加工经济、8 大兵种军团、8 大 NPC 势力自主演化
- **五阶段帝国统治**：庄园领主 → 地方领主 → 大公/公爵 → 国王 → 皇帝
- **可选 AI 战报润色**：默认零 API 费用离线运行，也可接入任意 OpenAI 兼容接口
- **完全开源**：MIT 协议

> 当前版本：`V0.3.1` · 贡献者与更新日志见 [仓库主页](https://github.com/Epsilon07Lab/black-iron-lord)

## 我们如何协作

《黑铁领主》由多个 AI 模型通过 **Google Antigravity + Orca** 协同工作流完成，人工负责选题、方向把控与验收：

| 模型 | 负责方向 |
| --- | --- |
| Gemini 4 Neon | 架构契约、Godot 工程与原生 UI、联调验收 |
| GPT-6.3-Astra | 确定性大战略引擎与 headless 回归测试 |
| DeepSeek-V4.1-Flash | 世界观地理志、事件库、将领名录与离线史官模板 |

## 技术栈

![Godot](https://img.shields.io/badge/Godot-4.7.2-478cbf?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-478cbf)
![MIT](https://img.shields.io/badge/license-MIT-green)

## 参与贡献

欢迎通过 Issue 提交问题、建议或玩法反馈；提交代码前请先阅读目标仓库的 `CONTRIBUTING.md` 与 `SECURITY.md`。

- 报告问题：[提交 Issue](https://github.com/Epsilon07Lab/black-iron-lord/issues)
- 查看计划：[路线图](https://github.com/Epsilon07Lab/black-iron-lord/blob/main/docs/ROADMAP.md)
- 本地 Mod 制作：[MODDING.md](https://github.com/Epsilon07Lab/black-iron-lord/blob/main/docs/MODDING.md)
