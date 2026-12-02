# Qandar MCP Bridge (`@qandar/mcp-bridge`)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.svg" />
    <img alt="Qandar MCP Bridge" src="./assets/logo-dark.svg" height="56" />
  </picture>
</p>

<p align="center">
  <strong>Zero-dependency, high-speed Model Context Protocol (MCP) runner for ground-truth technical documentation.</strong>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@qandar/mcp-bridge"><img src="https://img.shields.io/npm/v/@qandar/mcp-bridge.svg?color=00DC82" alt="npm version" /></a>
  <a href="https://qandar.com/mcp-bridge/"><img src="https://img.shields.io/badge/MCP%20Spec-2025--03--26-00C16A.svg" alt="MCP Spec" /></a>
  <a href="https://qandar.com/mcp-bridge/"><img src="https://img.shields.io/badge/Dependencies-0%20deps-06B6D4.svg" alt="Zero Dependencies" /></a>
  <a href="https://github.com/qandar/mcp-bridge/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License" /></a>
</p>

---

## Features
- **MCP 2025-03-26 & 2025-06-18 Ready**: Automatic protocol negotiation and instantaneous ping health responses.
- **Zero External Dependencies**: Pure Node.js built-ins (`node:readline`, `node:fs`, `node:https`). 100% auditable.
- **1ms Local Disk Cache**: Catalogs are cached in `~/.cache/qandar-mcp-bridge/` for zero network lag on subsequent runs.
- **Dynamic Cross-OSS URL Resolution**: Reverse lookup official documentation URLs in 0.1ms via `get_docs`.

## Quick Start

### Claude Code CLI
```bash
claude mcp add hono-docs -- npx -y @qandar/mcp-bridge https://assets.qandar.com/hono-docs/catalog.json
```

### Cursor / Windsurf / Zed / Cline (`mcp.json`)
```json
{
  "mcpServers": {
    "hono-docs": {
      "command": "npx",
      "args": ["-y", "@qandar/mcp-bridge", "https://assets.qandar.com/hono-docs/catalog.json"]
    }
  }
}
```

Visit [Qandar MCP Bridge Official Page](https://qandar.com/mcp-bridge/) for full setup guides for all 11+ supported AI editors and agents.
