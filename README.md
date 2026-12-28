# SnapAPI Anti-Fraud & Reputation MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-3b82f6)](https://snapapi.online/mcp)
[![Endpoint](https://img.shields.io/badge/Endpoint-snapapi.online%2Fmcp-22c55e)](https://snapapi.online/docs)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Real-time **email, IP, and domain anti-fraud & reputation** tools for AI assistants and autonomous agents over **Streamable HTTP JSON-RPC 2.0** (`https://snapapi.online/mcp`).

Screen emails, IPv4/IPv6 addresses, and domains in under 20ms against live-synced disposable email blocklists, Tor exit nodes, datacenter CIDRs, phishing/malware threat feeds, and cached live DNS/MX lookups—with **zero local installation**.

## Live Endpoint

```text
https://snapapi.online/mcp
```

- **Zero-config anonymous demo:** Works immediately with no API key (rate-limited to **20 calls/hour per IP**).
- **Free API key (1,000 calls/month):** Sign up in seconds at [https://snapapi.online/auth](https://snapapi.online/auth) and pass `X-API-Key: sk_live_YOUR_KEY` (or `Authorization: Bearer sk_live_YOUR_KEY`).
- **Protocol:** MCP Streamable HTTP (`2025-03-26`, JSON-RPC 2.0 over `POST /mcp`).

## Available Tools

| Tool | Required Args | Description |
|---|---|---|
| `check_email` | `email` | Score an email address for syntax validity, disposable inbox providers (`mailinator.com`, `yopmail.com`, etc.), role accounts (`admin@`, `support@`), free mail providers, threat domains, and live MX records. |
| `check_ip` | `ip` | Score an IPv4 or IPv6 address for Tor exit nodes, datacenter/cloud CIDRs, threat feeds, and private/loopback ranges. |
| `check_domain` | `domain` | Score a domain for phishing/malware threat listings, disposable email status, and live DNS `A`/`AAAA`/`MX` health. |
| `check_all` | at least one of `email`, `ip`, `domain` | Run combined email, IP, and domain anti-fraud checks in parallel and return a single `0-100` risk score, deterministic verdict (`allow` \| `review` \| `block`), and transparent reason codes. |

## Client Setup

### Claude Desktop

Add to `claude_desktop_config.json` (see [`examples/claude_desktop_config.json`](./examples/claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "snapapi": {
      "url": "https://snapapi.online/mcp",
      "headers": {
        "X-API-Key": "sk_live_YOUR_KEY"
      }
    }
  }
}
```

> Tip: To try the anonymous demo first (20 calls/hour), omit the `"headers"` object.

### Cursor

Add to `.cursor/mcp.json` or Cursor Settings &rarr; MCP (see [`examples/cursor_mcp.json`](./examples/cursor_mcp.json)):

```json
{
  "mcpServers": {
    "snapapi": {
      "url": "https://snapapi.online/mcp",
      "headers": {
        "X-API-Key": "sk_live_YOUR_KEY"
      }
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "snapapi": {
      "serverUrl": "https://snapapi.online/mcp",
      "headers": {
        "X-API-Key": "sk_live_YOUR_KEY"
      }
    }
  }
}
```

### VS Code (GitHub Copilot / MCP)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "snapapi": {
      "type": "http",
      "url": "https://snapapi.online/mcp",
      "headers": {
        "X-API-Key": "${input:snapapiKey}"
      }
    }
  },
  "inputs": [
    {
      "id": "snapapiKey",
      "type": "promptString",
      "description": "SnapAPI API key (optional — leave blank for anonymous 20/hr demo)",
      "password": true
    }
  ]
}
```

## Quick `curl` Test

List tools:

```bash
curl -s https://snapapi.online/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Call `check_email` (anonymous demo, no API key required):

```bash
curl -s https://snapapi.online/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "check_email",
      "arguments": {
        "email": "trial@mailinator.com"
      }
    }
  }'
```

Call `check_all` with an API key:

```bash
curl -s https://snapapi.online/mcp \
  -H "Content-Type: application/json" \
  -H "X-API-Key: sk_live_YOUR_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "check_all",
      "arguments": {
        "email": "signup@yopmail.com",
        "ip": "198.51.100.250",
        "domain": "yopmail.com"
      }
    }
  }'
```

## Links

- Website & Live Checker: [https://snapapi.online](https://snapapi.online)
- Free Bulk Disposable Email Checker: [https://snapapi.online/bulk-check](https://snapapi.online/bulk-check)
- REST & MCP Documentation: [https://snapapi.online/docs](https://snapapi.online/docs)
- Get a Free API Key: [https://snapapi.online/auth](https://snapapi.online/auth)

## License

MIT — see [LICENSE](./LICENSE).
