---
使用场景: 逆向工程
一句话作用: 将 AI 编程助手连接至 Ghidra、IDA、Hopper 等逆向工具，从应用行为到原生二进制进行逆向与重构
仓库地址: https://github.com/morluto/rea
适用工具: Claude Code / 支持配置的编程 Agent
触发指令: 安装配置后在逆向调查任务中调用
状态: 待安装
---

## 安装指令

在确保已安装 Node.js 的前提下，在**待分析项目之外**的可信目录运行：
```text
npx rea-agents setup
```
按提示选择目标 Agent、确认安装计划后重启 Agent（安装程序会先备份原有配置）。

## 日常调用

可参考官方指引 `https://rea.tools/first-investigation/` 开始首次逆向分析；若涉及原生二进制分析，可配合本机已安装的 Hopper、Ghidra、IDA 或 Kuna（setup 过程也可询问并协助安装 Hopper）。

## 适用边界与避坑

- **合规边界**：仅限用于合法研究与经过授权的分析场景。
