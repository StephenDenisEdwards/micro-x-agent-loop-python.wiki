# Getting Started

Source docs:
- `README.md`
- `documentation/docs/operations/getting-started.md`

## Prerequisites

- Python 3.11+
- API key based on configured provider:
  - `ANTHROPIC_API_KEY` when `Provider=anthropic` (default)
  - `OPENAI_API_KEY` when `Provider=openai`
- Optional tool credentials:
  - `GOOGLE_CLIENT_ID` + `GOOGLE_CLIENT_SECRET` (Gmail/Calendar/Contacts)
  - `ANTHROPIC_ADMIN_API_KEY` (`anthropic_usage`)
  - `BRAVE_API_KEY` (`web_search`)
  - `GITHUB_TOKEN` (`github_*` tools)
  - `DEEPGRAM_API_KEY` (Interview Assist STT tools)

Optional infrastructure:
- .NET SDK (for `system-info` MCP server)
- Go + GCC (for WhatsApp bridge/server)
- Local `interview-assist-2` clone (for Interview Assist MCP tools)

## Install and Run

```bash
git clone https://github.com/StephenDenisEdwards/micro-x-agent-loop-python.git
cd micro-x-agent-loop-python
cp .env.example .env
```

Populate `.env`, then run:

- Windows: `run.bat`
- macOS/Linux: `./run.sh`

The startup script bootstraps `.venv`, installs dependencies, and launches the REPL.

## First Validation

At startup, confirm:
- Built-in tool list is printed
- MCP servers appear (if configured)
- Working directory, memory, and logging lines look correct

Try:

```text
What files are in the current directory?
```

## Optional MCP Setup

`config.json` has `McpServers` entries for stdio and/or HTTP transport.

Examples:
- `system-info` server from shared `mcp-servers` repo
- WhatsApp MCP server + Go bridge
- Local Interview Assist MCP wrapper (`mcp_servers/interview_assist_server.py`)

For Interview Assist MCP, set:
- `INTERVIEW_ASSIST_REPO` in MCP server `env` block (in `config.json`)
- `DEEPGRAM_API_KEY` in `.env` for transcription tools
