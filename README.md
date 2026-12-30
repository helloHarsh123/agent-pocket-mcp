# agent-pocket-mcp

MCP server component of **Agent Pocket** — a human-in-the-loop approval bridge for AI coding agents (Cursor, Windsurf, Claude Code, Copilot, Cline).

Allows an AI agent to pause and request human approval, answers, or manual steps before taking risky actions, routed through an Agent Pocket relay server and dashboard.

---

## How It Works

```text
AI Agent  ──(MCP tool call)──►  agent-pocket-mcp  ──(HTTP)──►  Agent Pocket Server
                                                                        │
                                                              Human approves / answers
                                                              via dashboard / mobile
```

1. The agent invokes a tool (e.g. `request_approval("Deploy to production?")`).
2. `agent-pocket-mcp` forwards the request to your configured Agent Pocket relay (`APPROVAL_SERVER_URL`).
3. You approve, answer, or reject from the connected dashboard or mobile client.
4. The agent receives the decision and continues or aborts.

> **Note:** This repository contains the standalone stdio MCP server (`src/index.ts`). Point `APPROVAL_SERVER_URL` to your self-hosted or managed Agent Pocket server instance.

---

## Prerequisites

- **Node.js** 18+
- A running **Agent Pocket** relay server instance
- An API key generated from your Agent Pocket server settings

---

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `APPROVAL_SERVER_URL` | Yes | `http://localhost:3847` | Base URL of your Agent Pocket server |
| `APPROVAL_API_KEY` | Yes* | — | API key from your Agent Pocket server (*required for polling tools) |
| `APPROVAL_TIMEOUT_SEC` | No | unlimited | Seconds before a pending request auto-times-out |

### `.env` example

```env
APPROVAL_SERVER_URL=https://your-agent-pocket-server.example.com
APPROVAL_API_KEY=<your-api-key>
APPROVAL_TIMEOUT_SEC=300
```

---

## Development & Build

```bash
npm install
npm run build
npm run dev
```

## IDE MCP Config Example (stdio)

```json
{
  "mcpServers": {
    "agent-pocket": {
      "command": "node",
      "args": ["/path/to/agent-pocket-mcp/dist/index.js"],
      "env": {
        "APPROVAL_SERVER_URL": "http://localhost:3847",
        "APPROVAL_API_KEY": "<your-api-key>"
      }
    }
  }
}
```
