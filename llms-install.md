# Installing the MyBestSim MCP server

MyBestSim is a hosted, remote MCP server. There is nothing to clone, build or install, and no API key.

- URL: `https://mcp.mybestsim.com/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

Add this entry to `cline_mcp_settings.json`, keeping any servers already there:

```json
{
  "mcpServers": {
    "mybestsim": {
      "type": "streamableHttp",
      "url": "https://mcp.mybestsim.com/mcp",
      "disabled": false
    }
  }
}
```

## Check that it works

After saving, the server should list seven tools: `search_esim_plans`, `plan_trip_esim`, `get_destination_overview`, `get_esim_plan`, `get_esim_provider`, `estimate_data_usage` and `check_phone_esim_compatibility`. Try: "I need an eSIM for 10 days in Japan with at least 5 GB of data."
