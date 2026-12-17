---
使用场景: 效率与研发合集
一句话作用: 数字生命卡兹克开源的 7 合 1 AI Skills 合集（含多模型协作、洁癖整理、横纵分析等）
仓库地址: https://github.com/KKKKhazix/khazix-skills
适用工具: Claude Code / Codex / Cursor 等 40+ 支持 Agent Skills 标准的工具
触发指令: /neat / 研究一下... / 帮我做个竞品分析（按子技能不同）
状态: 待安装
---

## 安装指令

**方式一：按需安装单个 Skill（将 `<skill-name>` 替换为 `agent-cast`、`leader`、`storage-analyzer`、`aihot`、`neat-freak`、`hv-analysis` 或 `khazix-writer`）**
```text
帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>
```

**方式二：Claude Code 整套插件安装**
```text
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

**方式三：Codex 整套插件安装**
```text
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
```

## 日常调用

**内置 7 个核心子技能速查：**
- `agent-cast`：多模型协作，让当前 AI 叫电脑上其他 AI 过来一起出方案、干活、审改动。
- `leader`：把模糊想法定义成清晰目标，让 AI 自己跑几个小时到完成。
- `storage-analyzer`：扫描 Mac/Windows/Linux 整机磁盘，三色分级清理决策。
- `aihot`：无需 API Key 一句话获取 `aihot.news` 每日 AI 日报与动态。
- `neat-freak`（触发词 `/neat`、`跑一下洁癖`）：任务收尾时自动对齐项目文档、`CLAUDE.md`/`AGENTS.md` 与 Agent 记忆。
- `hv-analysis`（触发词 `研究一下...`、`帮我做个 deep research`）：自动联网考证并输出万字横纵分析 PDF/Markdown 报告。
- `khazix-writer`：按卡兹克公众号口吻和节奏写长文。

## 适用边界与避坑

- **权限要求**：扫硬盘、联网调研、生成文件等能力需要 Agent 具备读写文件和上网权限，纯网页聊天框无法使用。
- **安装注意**：插件安装与手动复制选一种即可，不要两边都装，避免列表出现重复项。
- **子技能边界**：`neat-freak` 仅管项目知识收尾，纯代码或整理周报不会触发；`khazix-writer` 拒绝“赋能、抓手、闭环”等套话，不适合偏爱官样文章的场景。
