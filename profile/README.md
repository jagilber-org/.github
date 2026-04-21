# jagilber-org



> All repositories (1 public, 5 private) · Generated 2026-04-21 by [Update-OrgProfileReadme.ps1](../scripts/Update-OrgProfileReadme.ps1)

---

## Repositories
### [agent-manager](https://github.com/jagilber-org/agent-manager) `private`

MCP Agent Manager - Model Context Protocol server for multi-agent orchestration

**Language:** TypeScript · **License:** MIT

**Install / Quick Start:**

```bash
npm install
npm run build
```

```json
{
  "mcpServers": {
    "agent-manager": {
      "command": "node",
      "args": ["C:/github/jagilber-org/agent-manager/dist/server/agent-manager.js"],
      "env": {
        "ANTHROPIC_API_KEY": "sk-ant-...",  // pragma: allowlist secret
        "MANAGER_LOG_LEVEL": "info",
        "MANAGER_DASHBOARD_PORT": "3900",
        "MANAGER_DASHBOARD_TLS": "1",
        "MANAGER_DASHBOARD_TLS_CERT": ".certs/localhost.crt",
        "MANAGER_DASHBOARD_TLS_KEY": ".certs/localhost.key"
      }
    }
  }
}
```

---

### [index-server](https://github.com/jagilber-org/index-server)

Index Server is a central knowledge base that AI agents connect to via the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Agents search, read, and contribute knowledge that persists across sessions and repositories — building a governed catalog with versioning, audit trails, and approval workflows. An optional admin dashboard provides real-time monitoring of catalog health, usage analytics, and drift detection.

**Language:** TypeScript · **License:** MIT

**Install / Quick Start:**

```bash
npx @jagilber-org/index-server --dashboard
```

```bash
docker compose up        # HTTP on :8787
docker compose up tls    # HTTPS on :8787 with self-signed certs
```

```bash
git clone https://github.com/jagilber-org/index-server.git
cd index-server
npm install
npm run build
```

**Usage:**

```jsonc
{
  "servers": {
    "index-server": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "@jagilber-org/index-server",
        "--dashboard"
      ]
    }
  }
}
```

```json
{
  "mcpServers": {
    "index-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["@jagilber-org/index-server", "--dashboard"],
      "tools": ["*"]
    }
  }
}
```

---

### [obfuscate-mcp-server](https://github.com/jagilber-org/obfuscate-mcp-server) `private`

A secure Model Context Protocol (MCP) server for **cross-file PII consistency and obfuscation** with enterprise-grade security features. **Primary capability: Multi-file obfuscation with consistent tokenization** across related datasets and Azure Kusto queries. Also includes MCP Proxy Gateway functionality for secure forwarding to downstream MCP servers.

**Language:** TypeScript · **Topics:** ccpa, gdpr, hipaa, mcp, model-context-protocol, pii-detection, portfolio-project, privacy, typescript, zero-knowledge

---

### [powershell-mcp-server](https://github.com/jagilber-org/powershell-mcp-server) `private`

- Hierarchical security levels: SAFE -> RISKY -> DANGEROUS (reserved) -> CRITICAL -> BLOCKED -> UNKNOWN (learning path)
- Command safety classification + confirmation gating (`confirmed: true`)
- PowerShell syntax parsing + optional PSScriptAnalyzer integration (cached)
- Adaptive execution timeouts, output chunking & overflow safeguards
- Structured audit logging (text + NDJSON) & pattern learning pipeline
- Unified configuration layering (defaults -> config file -> env -> CLI)
- Deployment script with backups & manifest (`scripts/deploy-prod.ps1`)
- TypeScript codebase with Jest test suite

**Language:** JavaScript · **License:** MIT · **Topics:** audit-logging, enterprise, mcp, model-context-protocol, portfolio-project, powershell, security, typescript, windows

**Usage:**

```bash
npm install
npm run build
npm start            # Starts MCP server
```

```bash
set MCP_AUTH_KEY="your-strong-key"   # Windows (PowerShell: $env:MCP_AUTH_KEY="your-strong-key")
npm start
```

```bash
node dist/cli.js --dump-config
node dist/cli.js --no-metrics --dry-run
```

---

### [scripts](https://github.com/jagilber-org/scripts) `private`

PowerShell script collection

**Language:** PowerShell · **License:** MIT

---

### [sf-otel-dtr-collector](https://github.com/jagilber-org/sf-otel-dtr-collector) `private`

App Insights provides extra features like App Map, Live Metrics, and smart detection. Use `--connection-string` on the CLI or the environment variable.

**Language:** C#

**Install / Quick Start:**

```powershell
dotnet publish src/SfOtelDtrCollector -c Release -o publish
```
---

## Point of Contact

**POC:** [@jagilber](https://github.com/jagilber)

## Contributing

See individual repository CONTRIBUTING.md files for guidelines. All projects use pre-commit hooks for security scanning and linting.
