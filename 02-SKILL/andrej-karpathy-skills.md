---
使用场景: 工程规范
一句话作用: 基于 Andrej Karpathy 总结的 LLM 编码常见陷阱，用四项原则约束编程助手行为
仓库地址: https://github.com/multica-ai/andrej-karpathy-skills
适用工具: Claude Code / Cursor
触发指令: 安装或写入 CLAUDE.md / .cursor/rules 后自动生效
状态: 待安装
---

## 安装指令

**方式一：Claude Code 插件安装（全局生效）**
```text
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

**方式二：单项目写入 `CLAUDE.md`**
```text
curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```
（若项目已有 `CLAUDE.md`，可改用 `>> CLAUDE.md` 追加。）

## 日常调用

安装后无需手动喊触发词，AI 在编码时会自动受四条核心原则约束：
1. **Think Before Coding**：编码前先暴露歧义并规划，不默默做错误假设。
2. **Simplicity First**：优先简单实现，避免过度设计抽象。
3. **Surgical Changes**：做外科手术式精确修改，不擅自改动无关代码。
4. **Goal-Driven Execution**：将指令转化为可验证的测试与成功标准，循环验证直到通过。

## 适用边界与避坑

- **Cursor 用法**：仓库内自带 `.cursor/rules/karpathy-guidelines.mdc`，可直接用于 Cursor 项目规则。
