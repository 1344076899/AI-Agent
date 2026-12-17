---
使用场景: 提示词构建
一句话作用: 将零散想法、口语草稿或待改进提示词转化为结构化的复制即用提示词
仓库地址: https://github.com/krunalkanojiya22/prompt-enhancer
适用工具: Claude Code
触发指令: make my prompt better / improve this prompt / help me write a prompt for...
状态: 待安装
---

## 安装指令

**方式一：Claude Code CLI 安装**
```text
claude skill install krunalkanojiya22/prompt-enhancer
```

**方式二：手动安装**
- 下载仓库中的 `SKILL.md` 并放入 `~/.claude/skills/` 目录。

## 日常调用

支持三种模式（可直接用自然语言触发）：
```text
improve this prompt: 【粘贴你的原始提示词】
```
```text
help me write a prompt for 【描述你的想法】
```
```text
give me 3 prompts for 【描述多个场景】
```
输出会固定包含 `[ROLE]`、`[TASK]`、`[CONTEXT]`、`[OUTPUT REQUIREMENTS]`、`[QUALITY CRITERIA]`、`[CONSTRAINTS]` 等结构模块，并列出假设条件邀请继续微调。

## 适用边界与避坑

- **功能定位**：专注将模糊意图转译为结构化提示词，支持创作、分析、技术、教学、对话、运营等六类场景及混合类型。
