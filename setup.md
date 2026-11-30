# Setting up mus.io in your agent

The server is `https://mus.io/mcp` (Streamable HTTP). The first time your agent connects, it opens the mus.io sign-in page. Sign in with your musio.com account and click Allow. You can see and disconnect your agents at https://mus.io/tokens.

These lines match the [agent guide](https://mus.io/agents.md), which is always the current version.

- **Claude Code:** `claude mcp add --transport http musio https://mus.io/mcp`, then run `/mcp` in Claude Code and choose musio to sign in.
- **Codex:** `codex mcp add musio --url https://mus.io/mcp`, then `codex mcp login musio`.
- **Cursor:** add to `~/.cursor/mcp.json`: `{"mcpServers": {"musio": {"url": "https://mus.io/mcp"}}}`, then sign in when Cursor asks.
- **claude.ai and other apps with custom connectors:** add a custom connector with the URL `https://mus.io/mcp`, sign in, then start a new chat.
- **ChatGPT (web):** Plugins, +, Add custom MCP server, URL `https://mus.io/mcp`, Authentication OAuth, then sign in and pick it with @ in a new chat. Pasting the URL or a key into a chat does not work.
- **ChatGPT plans:** Business, Enterprise and Edu can add it and render. Pro can search instruments but can't start a render. Plus, Go and Free can't add custom servers: use Codex, which comes with your ChatGPT plan.
- **VS Code (Copilot agent):** add to `mcp.json`: `{"servers": {"musio": {"type": "http", "url": "https://mus.io/mcp"}}}`, then sign in when VS Code asks.
- **Gemini app:** gemini.google.com, Settings, Connected Apps, Add a custom app, URL `https://mus.io/mcp` (personal Google accounts in the US for now).
- **Gemini CLI or Antigravity CLI:** in the MCP settings: `{"mcpServers": {"musio": {"httpUrl": "https://mus.io/mcp"}}}`.
- **Grok:** grok.com/connectors, New Connector, Custom, URL `https://mus.io/mcp`. Grok Bot: ask it to add a custom MCP server named mus.io at `https://mus.io/mcp`.
- **Windsurf:** `mcp_config.json`: `{"mcpServers": {"musio": {"serverUrl": "https://mus.io/mcp"}}}`.
- **Hermes Agent:** `~/.hermes/config.yaml`: `mcp_servers: {musio: {url: "https://mus.io/mcp", auth: oauth}}`.
- **OpenClaw:** `{"mcp": {"servers": {"musio": {"url": "https://mus.io/mcp", "transport": "streamable-http", "auth": "oauth"}}}}`, then `openclaw mcp login musio`.
- **Goose:** `extensions: {musio: {type: streamable_http, uri: "https://mus.io/mcp"}}`.
- **Zed:** `"context_servers": {"musio": {"url": "https://mus.io/mcp"}}`.
- **Cline:** `{"mcpServers": {"musio": {"type": "streamableHttp", "url": "https://mus.io/mcp"}}}`.
- **n8n:** MCP Client Tool, HTTP Streamable, `https://mus.io/mcp`, MCP OAuth2 with Dynamic Client Registration.
- **Zapier:** MCP Client, Server URL `https://mus.io/mcp`, Streamable HTTP, OAuth: Yes.
- **An MCP client with nobody at a browser** (a server, a nightly test): send an agent key as `Authorization: Bearer mk_...` to the same URL (see the [agent guide](https://mus.io/agents.md), section 4); any client above can send this header instead of signing in.

## Any other agent

Ask it to "Read mus.io/llms.txt and follow it." An agent with only a shell or an HTTP client can sign in with a device code. The steps are in section 3 of the [agent guide](https://mus.io/agents.md).
