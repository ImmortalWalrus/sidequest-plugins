# SideQuest Events

Plan a night out, find a pickup game with enough open spots or compare reported ticket prices for a show. Search upcoming events and venue schedules across US cities. Results link back to [SideQuest](https://dosidequests.com) for the details.

**[Connect in Claude](https://claude.ai/directory/dosidequests)** · [Choose your assistant](https://dosidequests.com/mcp/connect) · [Example requests](plugins/sidequest-events/README.md) · [API guide](https://dosidequests.com/mcp/docs)

> “Find pickup soccer in San Diego this week for three people. We have $60 total. Which games have room for us?”

## Connect directly

In a client that supports remote MCP servers, add **SideQuest** with the URL `https://dosidequests.com/mcp`, Streamable HTTP and no authentication. The connector works without a SideQuest account. Use one installation method per client to avoid duplicate tools.

## Install the planning plugin

The plugin adds a planning skill to the same five read-only tools. In Claude, [add the planning plugin](https://claude.ai/customize/plugins/id/ba28714c-b9cf-45ce-a778-bebc00eae13a%40anthropic-plugin-directory) for Claude Code, Cowork and chat.

**Claude Code**

```sh
claude plugin install sidequest-events --marketplace ImmortalWalrus/sidequest-plugins
```

**Codex**

```sh
codex plugin marketplace add https://github.com/ImmortalWalrus/sidequest-plugins.git
codex plugin add sidequest-events@sidequest-tools
```

For other clients, use the [step-by-step guide](https://dosidequests.com/mcp/connect). The [Antigravity download](https://dosidequests.com/mcp/plugins/sidequest-antigravity-1.0.0.zip) contains the connector alone.

## OpenClaw

For direct access to all five tools, run this command.

```sh
openclaw mcp add sidequest --url https://dosidequests.com/mcp --transport streamable-http
```

Check the connection with `openclaw mcp probe sidequest`.

For the planning skill and the tools together, use the [plugin bundle](https://docs.openclaw.ai/plugins/bundles) on its own. Review the source and requested capabilities when OpenClaw asks. The bundle includes one skill and one public MCP server.

```sh
openclaw plugins install sidequest-events --marketplace ImmortalWalrus/sidequest-plugins
```

## What the tools do

| Tool | Use |
| --- | --- |
| `search_events` | Filter events by local dates, category or budget. |
| `find_pickup_games` | Find games by sport, skill level or reported openings. |
| `get_top_ten` | Read city charts with original rankings. |
| `find_venues` | Look up a venue and its SideQuest page. |
| `get_listing` | Check an event or venue, including prices and sellers when available. |

Prices and spots can change. Missing details are unknown. The connector cannot book or sell tickets, create events, save plans or read private accounts.

[Support](https://dosidequests.com/support) · [Privacy](https://dosidequests.com/privacy) · [Terms](https://dosidequests.com/terms) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.dosidequests%2Fsidequest/versions/latest)
