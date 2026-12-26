# Installing the CareJobs.Now Healthcare Jobs MCP server

This is a hosted (remote) MCP server. There is nothing to download, build, or run locally, and it needs no API key.

- Endpoint: `https://carejobs.now/api/mcp`
- Transport: Streamable HTTP (JSON-RPC 2.0)
- Authentication: none (public, read-only, free)
- Tools: 14 read-only tools for US healthcare jobs, posted clinical pay, shift differentials, FY2027 GSA travel stipends, licensure compacts, visa sponsorship records, and Q1 2027 hiring hubs

## Claude (claude.ai & Claude Desktop)

Settings -> Connectors -> Add custom connector -> `https://carejobs.now/api/mcp`

## Claude Code

```bash
claude mcp add --transport http carejobs https://carejobs.now/api/mcp
```

## Perplexity (Pro & Max)

Sidebar -> Plugins -> Add custom -> `https://carejobs.now/api/mcp`

## Gemini CLI

```bash
gemini extensions install https://github.com/founden-bot/carejobs-mcp
```

## Cline

Add this to `cline_mcp_settings.json` and save:

```json
{
  "mcpServers": {
    "carejobs": {
      "type": "streamableHttp",
      "url": "https://carejobs.now/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Check it works

Ask: "Find night shift ICU nurse jobs in Texas with posted pay and compare hospital shift differentials." Your AI assistant should call `search_healthcare_jobs` and `get_shift_differentials` and return live postings and benchmarks with direct `carejobs.now` links.

All 14 live tools are documented in [README.md](README.md#available-tools-14-read-only-tools).
