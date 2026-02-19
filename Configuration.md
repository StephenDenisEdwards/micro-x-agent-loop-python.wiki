# Configuration

Source docs:
- `README.md`
- `documentation/docs/operations/config.md`

## Configuration Layers

- `.env`: secrets and external credentials
- `config.json`: runtime behavior and app settings

## Environment Variables

| Key | Required | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes when `Provider=anthropic` | Anthropic model access |
| `OPENAI_API_KEY` | Yes when `Provider=openai` | OpenAI model access |
| `GOOGLE_CLIENT_ID` | Optional | Gmail/Calendar/Contacts |
| `GOOGLE_CLIENT_SECRET` | Optional | Gmail/Calendar/Contacts |
| `ANTHROPIC_ADMIN_API_KEY` | Optional | `anthropic_usage` |
| `BRAVE_API_KEY` | Optional | `web_search` |
| `GITHUB_TOKEN` | Optional | `github_*` tools |
| `DEEPGRAM_API_KEY` | Optional | Interview Assist STT tools |

Notes:
- Required provider key depends on `Provider`.
- Missing optional keys only disable related tools.

## Core `config.json` Settings

Most-used:
- `Provider`: `"anthropic"` or `"openai"`
- `Model`
- `MaxTokens`
- `Temperature`
- `WorkingDirectory`
- `MaxToolResultChars`
- `MaxConversationMessages`

Compaction:
- `CompactionStrategy`: `"none"` or `"summarize"`
- `CompactionThresholdTokens`
- `ProtectedTailMessages`

Memory/session:
- `MemoryEnabled`
- `MemoryDbPath`
- `ContinueConversation`
- `SessionId`
- `ResumeSessionId`
- `ForkSession`

Checkpointing:
- `EnableFileCheckpointing`
- `CheckpointWriteToolsOnly`

Retention:
- `MemoryMaxSessions`
- `MemoryMaxMessagesPerSession`
- `MemoryRetentionDays`

MCP:
- `McpServers` (stdio or HTTP)

## MCP Server Config Pattern

### stdio transport

```json
{
  "McpServers": {
    "system-info": {
      "transport": "stdio",
      "command": "dotnet",
      "args": ["run", "--no-build", "--project", "C:\\path\\to\\system-info\\src"]
    }
  }
}
```

### HTTP transport

```json
{
  "McpServers": {
    "remote-tools": {
      "transport": "http",
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

## Operational Guidance

- Use absolute paths for MCP server project dirs
- Use `--no-build` for .NET stdio servers to keep stdout clean for JSON-RPC
- Keep secrets out of `config.json`; place them in `.env`
