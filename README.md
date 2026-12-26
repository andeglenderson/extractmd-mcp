# extractmd.io — Chat & Evidence Timeline MCP

[![extractmd.io — Chat & Evidence Timeline MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.extractmd/extractmdio-chat-and-evidence-timeline-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.extractmd/extractmdio-chat-and-evidence-timeline-mcp)

Remote Streamable HTTP MCP server for turning exported WhatsApp, Telegram, WeChat, Slack, and SMS chats (plus `.opus` voice notes and PDFs) into clean, chronological, citation-backed Markdown/JSON with deterministic SHA-256 checksums, RFC-6962 Merkle roots, and isolated Private Workspaces.

## Requirements
- No API key, account, or local setup required.
- Public handshake, `tools/list`, and core parsing/Private Workspaces (within 5 MiB MCP / 24 MiB API limits) are free.
- Optional metered x402 (USDC on Base) applies only to certified Court PDF docket/vault routes.

## Quick Install

### Claude Code
```bash
claude mcp add --transport http extractmd https://extractmd.io/api/v1/mcp
```

### MCP JSON Config (Streamable HTTP)
```json
{
  "mcpServers": {
    "extractmd": {
      "type": "http",
      "url": "https://extractmd.io/api/v1/mcp"
    }
  }
}
```

## Links
- **MCP Endpoint:** `https://extractmd.io/api/v1/mcp`
- **Docs:** https://extractmd.io/docs/protocol
- **Privacy:** https://extractmd.io/privacy
- **Terms:** https://extractmd.io/terms
- **Verifier:** https://extractmd.io/verify