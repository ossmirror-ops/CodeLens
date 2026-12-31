<div align="center">

# CodeLens

<p>面向 Claude Code 的智能代码库分析、任务规划与自动化文档协作 MCP 服务器。</p>

<p>
<img src="https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Protocol-MCP-0ea5e9?style=flat-square" alt="MCP">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

</div>

---

## 项目简介

CodeLens 通过 Model Context Protocol (MCP) 为 Claude Code 提供结构化代码库上下文，覆盖架构分析、多步任务规划、执行跟踪与自动化文档一致性校验。

## 核心特性

| 模块 / 能力 | 说明 |
|---|---|
| **代码库索引** | 自动分析仓库目录结构、模块边界与依赖关系，输出结构化上下文。 |
| **任务规划跟踪** | 将复杂开发需求拆解为可验证的执行步骤并持续跟踪进度。 |
| **文档自动校验** | 结合源码自动生成并核验项目文档完整性，防止文档失真。 |
| **原生 MCP 协议** | 轻量级本地 Python 服务，开箱适配 Claude Code 及标准 MCP 客户端。 |

## 快速开始

```bash
git clone https://github.com/ossmirror-ops/CodeLens.git
cd CodeLens
pip install -r requirements.txt
```

## 安全披露

如发现安全漏洞，请参阅 [SECURITY.md](SECURITY.md) 或发邮件至 `security@ossmirror.org`。

## 开源协议

本项目基于 [MIT 许可证](LICENSE) 发布。Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)。
