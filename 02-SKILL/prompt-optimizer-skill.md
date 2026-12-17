---
使用场景: 提示词构建
一句话作用: 中英双语提示词优化器，严格保留用户原话不编造细节，仅输出可复制提示词而不代为执行
仓库地址: https://github.com/Samuel-Shek/prompt-optimizer-skill
适用工具: Claude Code / Codex / 支持 Agent Skills 的工具 / 聊天窗口(自定义指令)
触发指令: optimize this prompt / $prompt-optimizer / /prompt-optimizer
状态: 待安装
---

## 安装指令

**方式一：Claude Code 插件市场**
```text
/plugin marketplace add Samuel-Shek/prompt-optimizer-skill
/plugin install prompt-optimizer@prompt-optimizer
```

**方式二：手动克隆指定版本**
```text
git clone --branch v4.1.3 --depth 1 https://github.com/Samuel-Shek/prompt-optimizer-skill.git prompt-optimizer
```
将完整文件夹（保留 `references/` 与 `agents/`）放入 `~/.claude/skills/` 或 `~/.agents/skills/`。

## 日常调用

**仅优化提示词（附带关键改动说明或双版本）：**
```text
Use $prompt-optimizer: 帮我写一个对比三款笔记软件的调研提示词 +讲解
```
```text
Review it, don't rewrite:
（粘贴待检查的提示词）
```
常用快捷参数：`+explain` / `+讲解`（输出最多 5 条关键修改说明）、`+two` / `+双版`（给出两种不同用途的版本）。

## 适用边界与避坑

- **防冲突检查**：安装前需先检查是否已装有 `prompt-enhancer` 等同类提示词优化技能，避免静默覆盖或同时触发冲突。
- **聊天框兜底**：不支持安装 Skill 的工具，可直接将 `SKILL.md` 粘贴进自定义指令（Custom Instructions）。
