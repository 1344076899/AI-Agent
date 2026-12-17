---
使用场景: 办公演示
一句话作用: 将文档或主题本地生成原生可编辑的 .pptx 演示文稿，支持图表、动画、演讲稿配音与自定义母版
仓库地址: https://github.com/hugohe3/ppt-master
适用工具: Claude Code / Cursor / Codex 等支持 Agent Skills 的工具
触发指令: make a deck from this PDF / 根据这份文档做一份 PPT
状态: 待安装
---

## 安装指令

**方式一：跨 Agent CLI 安装**
```text
npx skills add hugohe3/ppt-master
```

**方式二：Claude Code 插件市场**
```text
/plugin marketplace add hugohe3/ppt-master
/plugin install ppt-master@ppt-master
```

## 日常调用

```text
根据这份 PDF 文档，帮我生成一份原生可编辑的 PPT。
```
也可用于：从参考 PPT 中提取品牌样式与版式模板、保留原有设计填充新内容，或为成品添加原生转场动画与旁白。

## 适用边界与避坑

- **环境依赖**：通过插件市场安装仅拉取技能文件，还必须在安装目录下执行 `pip install -r requirements.txt` 才能运行后处理脚本。
