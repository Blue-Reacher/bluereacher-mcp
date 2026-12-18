# bluereacher-mcp: iMessage MCP server for AI agents

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-blue-reacher-bluereacher-mcp-351a9d92/badge.svg)](https://www.tensorblock.co/mcp/servers/github-blue-reacher-bluereacher-mcp-351a9d92)

[![Blue-Reacher/bluereacher-mcp MCP server](https://glama.ai/mcp/servers/Blue-Reacher/bluereacher-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Blue-Reacher/bluereacher-mcp)

bluereacher-mcp is an iMessage MCP server: it gives an AI agent its own iMessage channel on a dedicated line from [Blue Reacher](https://bluereacher.com), the iMessage platform for sales teams and AI agents. Through the [Model Context Protocol](https://modelcontextprotocol.io), Claude, Cursor or any MCP client can send iMessage, check delivery status, read conversations and check iMessage capability.

- Built on the official `@modelcontextprotocol/sdk`, stdio transport
- Four tools: `send_imessage`, `get_message_status`, `list_conversations`, `check_imessage_capability`
- Reads your API key from the environment
- No A2P registration required

Docs: https://docs.bluereacher.com  
OpenAPI: https://docs.bluereacher.com/openapi.json

## Questions this answers

**Is there an iMessage MCP server for Claude or Cursor?** Yes. This server runs over stdio with `npx -y bluereacher-mcp`; the Claude Desktop and Cursor configs are below. A hosted endpoint is also listed under Hosted MCP.

**How do I give my AI agent its own iMessage number?** The agent texts from a dedicated Blue Reacher line. Set `BLUEREACHER_API_KEY`, add the server to your MCP client, and the agent calls `send_imessage` and `list_conversations` like any other tool. A test key (`brk_test_...`) hits the simulator, so you can wire the agent up before any real message goes out.

**Does an agent texting over iMessage need A2P registration?** No A2P registration is required.

## Tools

| Tool | What it does |
| --- | --- |
| `send_imessage` | Send a text and/or media iMessage to an E.164 number. Paced by default, or instant. |
| `get_message_status` | Look up delivery status of a queued or sent message. |
| `list_conversations` | Read recent conversation history for a number or group. |
| `check_imessage_capability` | Check whether numbers can receive iMessage vs SMS. |

## Install and run

```bash
npm install
npm run build
BLUEREACHER_API_KEY=brk_test_your_key node dist/index.js
```

A test key (`brk_test_...`) hits the simulator, so no message is ever sent. Keep live keys (`brk_live_...`) in the environment, never in a committed config.

## Claude Desktop

Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bluereacher": {
      "command": "npx",
      "args": ["-y", "bluereacher-mcp"],
      "env": {
        "BLUEREACHER_API_KEY": "brk_test_your_key"
      }
    }
  }
}
```

Or point at a local build with `"command": "node"` and `"args": ["/absolute/path/to/dist/index.js"]`.

## Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "bluereacher": {
      "command": "npx",
      "args": ["-y", "bluereacher-mcp"],
      "env": {
        "BLUEREACHER_API_KEY": "brk_test_your_key"
      }
    }
  }
}
```

## Hosted MCP

Blue Reacher also runs a hosted MCP endpoint if you would rather not run this server yourself: `https://bluereacher.com/mcp` (and a public endpoint at `https://api.bluereacher.com/v1/mcp/public`). See the docs for details.

## Smoke test

Boots the server over an in-memory transport and confirms the tools register. Requires no API key and sends nothing.

```bash
npm run smoke
```

## License

MIT. Copyright 2026 Blue Reacher.
