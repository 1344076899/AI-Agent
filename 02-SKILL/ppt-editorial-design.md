---
使用场景: 办公演示
一句话作用: 用编辑式排版生成或重排 PPT，通过留白、基线对齐和字号对比突出每页重点，避免重复卡片与无意义装饰
仓库地址: https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/ppt-editorial-design
适用工具: Claude Code / Codex / 支持 Agent Skills 的工具 / 聊天窗口（复制正文）
触发指令: 用编辑式设计生成 PPT / 按杂志风格重排这份 PPT
状态: 待安装
---

## 安装指令

本仓库自建技能。将下列指令发给能访问 GitHub 和本地文件的 Agent。

```text
请从 https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/ppt-editorial-design
安装 ppt-editorial-design 到当前工具的个人技能目录，保留文件夹名与 SKILL.md。
```

手动安装时，将 [ppt-editorial-design 文件夹](./ppt-editorial-design/) 复制到 `~/.agents/skills/`（Codex）或 `~/.claude/skills/`（Claude Code）。普通聊天窗口可直接复制 [SKILL.md](./ppt-editorial-design/SKILL.md) 中的正文，附在制作需求后。

## 日常调用

**从材料生成**

```text
用编辑式设计生成 PPT。根据附件做一份给商家的春夏童装开款提案。
用主图展示款式，用局部图解释工艺，用对照表呈现不同方案的取舍。交付可编辑的 PPTX。
```

**重排现有页面**

```text
按杂志风格重排这份 PPT，保留原始数据、图片和结论。
把连续三页的三栏卡片改为适合各页内容的版式，检查缩略图中的阅读节奏。
```

## 适用边界与避坑

- 本技能负责视觉设计与审稿。导出 PPTX 需要当前环境具备制稿能力，也可搭配 [[ppt-master]] 使用。
- 仅需大纲或文字校对时，无需启用。必须原样保留的母版若与设计规则冲突，先标明冲突位置并确认可修改范围。
- 收录笔记用于检索。安装时请使用同名目录中的 `SKILL.md`。
