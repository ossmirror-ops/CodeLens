<div align="center">

# CodeLens

<p>Intelligent codebase analysis, task planning, and automated documentation MCP server for Claude Code.</p>

<p>
<img src="https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Protocol-MCP-0ea5e9?style=flat-square" alt="MCP">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

</div>

---

## Overview

CodeLens connects Claude Code to structured repository intelligence via the Model Context Protocol (MCP), automating architecture indexing, multi-step task tracking, and documentation integrity checks.

## Key Features

| Capability | Description |
|---|---|
| **Codebase Indexing** | Scans repository layout, module boundaries, and symbol dependencies automatically. |
| **Task Planning** | Breaks complex changes into tracked, verifiable engineering milestones. |
| **Doc Verification** | Generates and cross-checks technical documentation against live source code. |
| **MCP Native** | Runs as a lightweight local Python server compatible with Claude Code and standard MCP clients. |

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/CodeLens.git
cd CodeLens
pip install -r requirements.txt
```

## Security

Please review [SECURITY.md](SECURITY.md) or email `security@ossmirror.org` for responsible disclosure.

## License

Distributed under the [MIT License](LICENSE). Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org).
