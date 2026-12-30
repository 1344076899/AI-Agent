---
使用场景: 提示词构建
一句话作用: Token 用量复盘，从会话和项目日志中找出重复读取、冗余输出及高频指令
仓库地址: https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/token-review
适用工具: Claude Code / Codex / 支持 Agent Skills 的工具
触发指令: 复盘最近 30 天的 Token 用量 / 审计项目日志
状态: 已安装
---

## 安装指令

本仓库自建技能。在新环境中可将以下指令发给 Agent。

```text
请从 https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/token-review
安装 token-review 到当前工具的个人技能目录，保留整个文件夹及其子目录。
```

手动安装时，将 [token-review 文件夹](./token-review/) 复制到 `~/.agents/skills/`（Codex）或 `~/.claude/skills/`（Claude Code）。[查看技能正文](./token-review/SKILL.md)

## 日常调用

```text
$token-review 审计最近 30 天可访问的 AI 会话和项目日志，列出重复上下文、冗余输出、工具浪费和高频指令缩写。
```

```text
$token-review 只审计最近 7 天的编程任务，检查是否重复读取构建产物，列出依据和改法。
```

## 适用边界与避坑

- 只能分析当前环境可访问的记录。缺少计量时用次数或字符数说明，不估算节省比例。
- 缩写只作为建议。日常精简一条需求时使用 [[trim-task]]。
