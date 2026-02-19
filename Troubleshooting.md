# Troubleshooting

Source doc:
- `documentation/docs/operations/troubleshooting.md`

## Startup and Credentials

### Missing provider key

If startup reports missing API key:
- Set `ANTHROPIC_API_KEY` for `Provider=anthropic`
- Set `OPENAI_API_KEY` for `Provider=openai`

Ensure `.env` is in the project root.

### Optional tools not showing

Expected when credentials are absent:
- Gmail/Calendar/Contacts need `GOOGLE_CLIENT_ID` + `GOOGLE_CLIENT_SECRET`
- `anthropic_usage` needs `ANTHROPIC_ADMIN_API_KEY`
- `web_search` needs `BRAVE_API_KEY`
- `github_*` needs `GITHUB_TOKEN`

## MCP Issues

### JSON-RPC parse errors

Cause:
- MCP server writes non-JSON text to stdout

Fix:
- Build separately
- Use `--no-build` for dotnet run
- Route logs to stderr

### Server-specific setup

- WhatsApp requires Go bridge running and authenticated
- Interview Assist requires valid `INTERVIEW_ASSIST_REPO` path

## Voice Issues

### Voice starts but no text

- Check `/voice events 50`
- Verify mic endpoint selection
- Try explicit `--mic-device-name` or `--mic-device-id`
- Test loopback path

### Voice cuts off too early

- Increase `--utterance-end-ms`
- Increase `--endpointing-ms`
- Use balanced or conservative preset

## Limits and Truncation

### Tool output truncated

- Increase `MaxToolResultChars` or read narrower sections

### History trimmed

- Increase `MaxConversationMessages`
- Use compaction (`CompactionStrategy="summarize"`)

## Environment and Dependencies

- Confirm Python 3.11+
- Recreate `.venv` if environment is broken
- Ensure external runtime dependencies are installed (.NET, Go, GCC, uv where applicable)
