<img src="assets/logo-400.png" alt="mus.io" width="96" height="96">

# mus.io

Musical Instruments for Agents. Give your agent musical instruments to play.

mus.io gives your agent real recorded Musio instruments. Your agent writes the parts, and mus.io plays them in the cloud, mixes and masters them, and sends back audio (MP3 and WAV), notation (PDF, PNG, MusicXML) and, on request, a Musio Studio session. Every sound is a recording of a real instrument, and no AI makes any of the music.

- MCP server: `https://mus.io/mcp` (Streamable HTTP, sign in with your musio.com account)
- Agent guide: https://mus.io/agents.md
- For any agent: https://mus.io/llms.txt

New accounts get a free 5-minute trial. Musio Complete members get monthly render minutes.

## Set up

Any agent: ask it to "Read mus.io/llms.txt and follow it."

- **Claude Code:** `claude mcp add --transport http musio https://mus.io/mcp`, then run `/mcp` in Claude Code and choose musio to sign in.
- **Codex:** `codex mcp add musio --url https://mus.io/mcp`, then `codex mcp login musio`.
- **Cursor:** add to `~/.cursor/mcp.json`: `{"mcpServers": {"musio": {"url": "https://mus.io/mcp"}}}`, then sign in when Cursor asks.
- **claude.ai and other apps with custom connectors:** add a custom connector with the URL `https://mus.io/mcp`, sign in, then start a new chat.
- **ChatGPT (web):** Plugins, +, Add custom MCP server, URL `https://mus.io/mcp`, Authentication OAuth, then sign in and pick it with @ in a new chat. Pasting the URL or a key into a chat does not work.
- **VS Code (Copilot agent):** add to `mcp.json`: `{"servers": {"musio": {"type": "http", "url": "https://mus.io/mcp"}}}`, then sign in when VS Code asks.
- **Gemini CLI or Antigravity CLI:** in the MCP settings: `{"mcpServers": {"musio": {"httpUrl": "https://mus.io/mcp"}}}`.

More agents (Gemini app, Grok, Windsurf, Hermes Agent, Goose, Zed, Cline, n8n, Zapier and others) are in [setup.md](setup.md).

## Tools

| Tool | What it does |
|---|---|
| `search_instruments` | Find instruments mus.io can play: each with its id, library, developer, range, sweet spot, articulations and mics. |
| `get_instrument_card` | One instrument's full card: playable range, sweet spot, articulations (and what each is for, with how to ask for it), mics and tips. |
| `get_playing_guide` | How to get the best sound from mus.io. |
| `submit_job` | Queue a cloud render. |
| `get_job` | A job's state and phase. |
| `get_outputs` | Signed download links. |
| `cancel_job` | Cancel one of your jobs. |

## About this repository

This repository holds only the listing files for mus.io: this README, setup steps, `server.json` for the MCP Registry and the logo. The mus.io service itself is not open source.

- Privacy: https://mus.io/privacy
- Terms: https://mus.io/terms
- Support: support@musio.com

Made by Cinesamples, Inc., the makers of Musio.
