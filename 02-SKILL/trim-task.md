---
使用场景: 提示词构建
一句话作用: 精简指令与减少返工，保留业务口径、验收条件和发布权限
仓库地址: https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/trim-task
适用工具: Claude Code / Codex / 支持 Agent Skills 的工具
触发指令: 精简这条指令 / 精简后直接执行
状态: 已安装
---

## 安装指令

本仓库自建技能。在新环境中可将以下指令发给 Agent。

```text
请从 https://github.com/1344076899/AI-Agent/tree/main/02-SKILL/trim-task
安装 trim-task 到当前工具的个人技能目录，保留整个文件夹及其子目录。
```

手动安装时，将 [trim-task 文件夹](./trim-task/) 复制到 `~/.agents/skills/`（Codex）或 `~/.claude/skills/`（Claude Code）。[查看技能正文](./trim-task/SKILL.md)

## 日常调用

```text
$trim-task 只改写，不执行。仅筛未报名商品，按支付 GMV 取店铺前 50 的全部明细和单品前 50 的并集，按商品 ID 去重，输出一个工作表。
```

```text
$trim-task 精简后直接执行。调整公告排序，保留置顶和手动顺序，给我离线预览，先不发布。
```

## 适用边界与避坑

- 只点名时默认给一条可复制指令。需要执行时请写明“直接做”。
- 跨会话分析重复读取和冗余输出时，使用 [[token-review]]。
