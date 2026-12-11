# Memwyre Universal MCP Server

Remote Streamable HTTP Model Context Protocol server for **Memwyre** (`https://api.memwyre.tech/mcp`), supporting OAuth 2.1 (PKCE S256 / CIMD) and persistent API keys (`bv_sk_` / `mw_sk_`).

## Endpoints & Metadata
- **MCP Endpoint:** `https://api.memwyre.tech/mcp`
- **MCP Discovery Card:** `https://api.memwyre.tech/.well-known/mcp/server-card.json`
- **OAuth 2.1 Protected Resource Metadata:** `https://api.memwyre.tech/.well-known/oauth-protected-resource/mcp`
- **Registry Manifest:** [`server.json`](./server.json) (`io.github.memwyre-labs/memwyre` v2.0.0)
