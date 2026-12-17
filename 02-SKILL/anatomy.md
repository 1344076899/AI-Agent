---
使用场景: 技术可视化
一句话作用: 通过真实机械/物理隐喻生成精细、可交互的等轴测技术原理图（支持 SVG、WebGL 与 3D）
仓库地址: https://github.com/wheresryan22/anatomy
适用工具: Claude Code / Antigravity / OpenCode / Codex / MiniMax Code
触发指令: 让 Agent 为某个技术概念画一张交互式等轴测原理图
状态: 待安装
---

## 安装指令

**方式一：skills CLI 安装（Claude Code 全局为例）**
```text
npx skills add wheresryan22/anatomy -g -a claude-code
```
（可将 `-a` 参数替换为 `antigravity`、`opencode`、`codex` 或 `minimax-code`。）

**方式二：Git 克隆安装**
```text
git clone https://github.com/wheresryan22/anatomy.git ~/.claude/skills/anatomy
```

## 日常调用

```text
用 anatomy 画一张交互式等轴测原理图，解释缓存命中与未命中的工作机制。
```
支持输出三种形态：纯 SVG（独立 HTML、单 `.svg` 或 React/Next.js 组件）、SVG + WebGL 着色器（适合火焰、水流、发光等效果），以及真 3D 动态旋转部件。

## 适用边界与避坑

- **环境要求**：使用 `skills` CLI 时需要较新版本的 Node.js（v1.7.1 要求 Node 22.20 或以上），完整克隆约 10 MB。
