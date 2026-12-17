---
使用场景: 内容创作
一句话作用: 消除 AI 腔、报告腔和翻案腔，让生成的中文和改稿读起来像一个具体的人在说话
仓库地址: https://github.com/KKKKhazix/human-writing
适用工具: Claude Code / Codex / 支持 Agent Skills 的工具 / 聊天窗口(蒸馏版)
触发指令: 用活人感写作
状态: 待安装
---

## 安装指令

**方式一：直接让 Agent 安装（最省事）**
```text
帮我安装这个 skill：https://github.com/KKKKhazix/human-writing
```

**方式二：Claude Code 插件市场**
```text
/plugin marketplace add KKKKhazix/human-writing
/plugin install human-writing@human-writing
```

**方式三：手动安装**
- 从 GitHub Releases 下载最新压缩包，解压后将整个 `human-writing` 文件夹放进对应目录（文件夹名别改）：
  - Claude Code：`~/.claude/skills/human-writing/`
  - Codex：`~/.agents/skills/human-writing/`

## 日常调用

**Agent 内点名调用：**
```text
用活人感写作，把下面这些材料写成一篇知乎回答。
```

**聊天窗口兜底用法：**
- 若使用的工具无法安装 Skill，可复制仓库中的 `human-writing/dist/human-writing-lite.md`（蒸馏版），直接贴在写作需求后面。

## 适用边界与避坑

- **不适用场景**：公文、合同、技术文档、代码和翻译不要使用它。
- **安装注意**：手动安装时必须把整个文件夹（含 `references/` 和 `scripts/check_prose.py`）一起放进去，不能只复制单个 `SKILL.md`。
