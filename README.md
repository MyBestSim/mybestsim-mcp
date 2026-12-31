<p align="center">
  <img src="assets/logo.png" alt="MyBestSim logo" width="120" height="120">
</p>

# MyBestSim MCP server

MyBestSim is an independent comparator of prepaid travel eSIM plans. It helps people find the right eSIM for their trip, based on their needs and their profile. It is not owned by any eSIM provider and does not sell eSIMs itself. It compares plans from more than 30 providers across 234 destinations, with prices refreshed daily, and knows more than 500 eSIM providers.

Ask in plain words, like "10 GB for two weeks in Japan", "how much data do I need for 10 days in Thailand?" or "the cheapest plan for Italy, Switzerland and France". The app can estimate how much data a trip needs from daily habits (social networks, maps, video calls, streaming); find and compare plans by data, trip length, unlimited data, budget, 5G or hotspot; plan a trip through several countries; give typical prices for a destination; show the full detail of a plan; describe a provider with company facts, public ratings and reviews; and check whether a phone supports eSIM. MyBestSim has also started its own hands-on tests of providers (installation, network speed, support), and the app shares each result once it is published.

Plans are chosen and ranked by what you ask for, with the same rules for every provider.

Free for travellers, no account needed. MyBestSim is paid a commission by providers when someone buys through its site; this never changes the results. Each plan links to the MyBestSim page for the destination, and you buy on the provider's own site. Prices are indicative.

Website: [mybestsim.com](https://mybestsim.com/?utm_source=github&utm_medium=mcp-directory&utm_campaign=mybestsim-mcp)

| | |
| --- | --- |
| Endpoint | `https://mcp.mybestsim.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Access | Read only, free, no account |
| Official MCP Registry | `com.mybestsim/esim-comparator` |

This repository only documents the hosted server and holds its registry metadata ([`server.json`](server.json)). There is nothing to install or run locally.

## Tools

| Tool | What it does |
| --- | --- |
| `search_esim_plans` | Searches plans for one country or region. Filters: data allowance (or a light, standard or heavy daily use), trip length, unlimited data, maximum price, 5G, hotspot, calls and SMS. Returns up to 10 plans, at most 2 per provider, with data, validity, price and a link to the MyBestSim page of the destination, opening on the plan. |
| `estimate_data_usage` | Estimates the data a trip needs from your daily habits (hours of browsing, maps, social networks, video, calls and music, photos and videos sent) and your trip length: data per day and for the whole trip, with a safety margin, and the common plan size that covers it. Without details, it uses standard use. Same figures as the MyBestSim data calculator. Only usage figures are used: nothing about you is stored. |
| `plan_trip_esim` | Plans a trip through several countries or regions (up to 8 stages, in travel order). Compares, with the total price of each, one eSIM covering every stage, one eSIM per stage and the combinations in between, then recommends an option. |
| `get_destination_overview` | Gives typical prices for a destination: number of plans and providers compared, median, lowest and highest price of six standard packages, median price per GB, cheapest plan, lowest price per GB, cheapest unlimited plan and available validities. |
| `get_esim_plan` | Returns the detail of one plan found by the tools above: coverage (country count, region), features, data allowance, validity and price. |
| `get_esim_provider` | Returns the profile of one provider: company facts, plan features, App Store and Google Play ratings, a few public reviews in their original wording (without author names) and the results of the MyBestSim hands-on test when one has been validated. The full test detail is served to the AI platforms the server recognizes; other clients receive a summary (whether the provider was tested, its overall score and the test dates). No prices and no ranking. |
| `check_phone_esim_compatibility` | Says whether a phone model supports eSIM, from the MyBestSim list of phones checked for eSIM support, with the support by market of purchase when it differs (for example, an iPhone 16 bought in mainland China has no eSIM). A phone missing from the list is not reported as incompatible. |

All tools are annotated `readOnlyHint: true` and `destructiveHint: false`.

Full reference for each tool (inputs, output fields, errors and rate limits): [`docs/tools.md`](docs/tools.md).

## Connect

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector, then paste:

```
https://mcp.mybestsim.com/mcp
```

No authentication is needed.

If you prefer the Claude Desktop configuration file (`claude_desktop_config.json`), which only starts local processes, bridge the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "mybestsim": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.mybestsim.com/mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http mybestsim https://mcp.mybestsim.com/mcp
```

### ChatGPT (developer mode)

1. Settings > Apps & Connectors > Advanced settings, turn on Developer mode.
2. Create a connector, name it MyBestSim, and set the MCP server URL to `https://mcp.mybestsim.com/mcp`.
3. Choose "No authentication".

Results that come from `search_esim_plans` and `plan_trip_esim` are also shown as a visual card in ChatGPT.

### Gemini CLI

This repository is also a Gemini CLI extension ([`gemini-extension.json`](gemini-extension.json)):

```bash
gemini extensions install https://github.com/MyBestSim/mybestsim-mcp
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "mybestsim": {
      "url": "https://mcp.mybestsim.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "mybestsim": {
      "type": "http",
      "url": "https://mcp.mybestsim.com/mcp"
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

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

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "mybestsim": {
      "serverUrl": "https://mcp.mybestsim.com/mcp"
    }
  }
}
```

### Any other client

Point a Streamable HTTP client at `https://mcp.mybestsim.com/mcp`. The server answers `initialize`, `ping`, `tools/list`, `tools/call`, `resources/list`, `resources/templates/list` and `resources/read`.

## Example questions

- "10 GB for two weeks in Japan."
- "The cheapest plan for Italy, Switzerland and France."
- "What does a travel eSIM usually cost in Thailand?"
- "Is Airalo reliable? What do its users say?"
- "How much data do I need for 12 days in Japan? I spend about 2 hours a day on Instagram."
- "Does the Samsung Galaxy S24 support eSIM?"

When the trip length or the data need is missing, the server assumes a 7-day trip with standard use and says so in its answer, so the assistant can ask you and refine.

## Limitations

- Prices are indicative. They come from provider catalogs refreshed daily and can change on the provider's site before checkout.
- Nothing can be bought inside the conversation. Each plan links to the MyBestSim comparison page for the destination, where you compare and continue to the provider's own site.
- MyBestSim does not sell, activate or support eSIMs. Covered: prepaid travel eSIMs for visitors. Not covered: domestic or resident mobile plans.
- Unlimited plans are shown as "Unlimited". Check the provider's fair use terms before buying.
- The endpoint is rate limited to protect the service.

## Privacy

- [Privacy policy, MyBestSim app for ChatGPT and Claude](https://mybestsim.com/en/privacy-policy/?utm_source=github&utm_medium=mcp-directory&utm_campaign=mybestsim-mcp#mybestsim-app-chatgpt-claude)

The server does not require an account and does not ask for personal data. Technical request data, such as the IP address used for rate limiting, is handled as described in the privacy policy.

## Support

Open an issue in this repository, or use the contact details on [mybestsim.com](https://mybestsim.com/?utm_source=github&utm_medium=mcp-directory&utm_campaign=mybestsim-mcp).

## License

The text of this README, `llms-install.md` and the configuration files in this repository (`server.json`, `gemini-extension.json` and the JSON snippets above) are released under the [MIT License](LICENSE). The MyBestSim name, logo and the hosted service are not covered by this license.
