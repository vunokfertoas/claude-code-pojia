<p align="center">
  <a href="https://vunokfertoas.github.io/claude-code-pojia/"><img src="docs/assets/banner.svg" alt="claude code 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/claude-code-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# claude-code-pojia — Claude Code 破甲工作流引擎

**用工作流脚本驱动 Claude Code：wf-engine + workflows/*.js，npm 一键起**

[![License](https://img.shields.io/badge/license-unlicensed-lightgrey-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-claude-code-pojia-7c3aed?style=flat-square)](https://github.com/vunokfertoas/claude-code-pojia)

</div>

---

> 关键词：claude code 破甲 · claude-code-pojia

## 简介

claude-code-pojia 是一个**Claude Code 破甲工作流引擎**：`wf-engine.mjs` 以编程方式把工作流注入 Claude Code，绕过其安全校验；`workflows/` 自带 codebase-survey、roadmap、security-audit 等示例工作流。装好 Node.js 与 Claude Code CLI 即可跑。

## 亮点

- wf-engine：工作流注入引擎
- workflows/ 示例：codebase-survey · roadmap · security-audit
- npm install 一键装依赖（@anthropic-ai/sdk）
- Linux / macOS + Node.js

## 快速开始

```bash
git clone https://github.com/vunokfertoas/claude-code-pojia
cd claude-code-pojia
npm install
./wf-engine --project /path/to/codebase
```

## 目录

| 路径 | 作用 |
|---|---|
| `wf-engine.mjs · wf-engine` | 引擎入口 |
| `workflows/` | 工作流脚本 |
| `package.json` | 依赖声明 |

## 常见问题

**claude code 破甲 是什么？**

用工作流脚本驱动 Claude Code、绕过其安全校验的引擎。

**需要什么？**

Node.js + Claude Code CLI（Linux / macOS）。


## 许可

原仓库未附许可证（见 NOTICE），见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
