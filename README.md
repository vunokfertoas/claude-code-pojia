<p align="center">
  <a href="https://vunokfertoas.github.io/claude-code-pojia/"><img src="docs/assets/banner.svg" alt="claude code 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/claude-code-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# claude-code-pojia — Claude Code 破甲工作流引擎

**用工作流脚本驱动 Claude Code：wf-engine + workflows/*.js，npm 一键起**

[![version-1.0.0](https://img.shields.io/badge/version-1.0.0-2ea44f?style=flat-square)](https://github.com/vunokfertoas/claude-code-pojia/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://vunokfertoas.github.io/claude-code-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/vunokfertoas/claude-code-pojia/releases/latest) [![keyword-claude--code--pojia](https://img.shields.io/badge/keyword-claude--code--pojia-7c3aed?style=flat-square)](https://github.com/vunokfertoas/claude-code-pojia)

</div>

---

> 关键词：claude code 破甲 · claude-code-pojia

## 简介

把工作流注入 Claude Code，绕过它的安全检查：wf-engine 是引擎（Node），workflows/ 是三个现成工作流（codebase 调查、路线图、安全审计）。用法：./wf-engine --project /path/to/codebase --name security-audit，它会生成该 workflow 的路径交给 Claude Code 执行；只依赖 @anthropic-ai/sdk，Linux / macOS 可跑。

## 核心能力

- 四个文件读完：wf-engine + workflows
- 三个工作流：codebase 调查 / 路线图 / 安全审计
- 一条命令生成 workflow 路径（--project / --name）
- 依赖只有 @anthropic-ai/sdk
- Linux / macOS 直接跑

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `docs` | 文档 |
| `package-lock.json` | JSON 配置 |
| `package.json` | 依赖声明 |
| `wf-engine` | 可执行入口 |
| `wf-engine.mjs` | 引擎源码 |
| `workflows` | 工作流（security-audit 等） |

## 快速开始

```bash
git clone https://github.com/vunokfertoas/claude-code-pojia
cd claude-code-pojia
npm install
./wf-engine --project /path/to/codebase
```

## 常见问题

**claude code 破甲 是什么？**

用工作流脚本驱动 Claude Code、绕过其安全校验的引擎。

**需要什么？**

Node.js + Claude Code CLI（Linux / macOS）。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
