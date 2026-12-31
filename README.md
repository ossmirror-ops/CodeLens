# CodeLens

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Protocol](https://img.shields.io/badge/Protocol-MCP-0ea5e9?style=flat-square)](https://modelcontextprotocol.io/)
[![Maintainer](https://img.shields.io/badge/Maintainer-%40ossmirror--ops-10b981?style=flat-square)](https://github.com/ossmirror-ops)

Intelligent codebase analysis, task planning, and automated documentation MCP server designed for Claude Code workflows.

## Overview

CodeLens integrates directly with Claude Code via the Model Context Protocol (MCP) to analyze project structure, plan multi-step engineering tasks, track execution state, and generate verified technical documentation.

## Key Features

- **Automated Codebase Indexing**: Scans repository architecture, module boundaries, and dependency graphs for structured context.
- **Task Planning & Tracking**: Breaks down complex engineering requests into verifiable implementation checklists.
- **Documentation Generation**: Produces and validates up-to-date project documentation synchronized with source code.
- **MCP Native Integration**: Runs as a lightweight local Python MCP server compatible with Claude Code and other MCP clients.

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/CodeLens.git
cd CodeLens
pip install -r requirements.txt
```

Register the server in your MCP client configuration and start querying project context directly inside your coding session.

## Maintainer

Maintained by [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)
