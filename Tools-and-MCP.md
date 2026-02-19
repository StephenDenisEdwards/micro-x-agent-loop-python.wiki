# Tools and MCP

Source docs:
- `documentation/docs/design/DESIGN-tool-system.md`
- `README.md`

## Tool Model

The agent uses a common tool contract:
- `name`
- `description`
- `input_schema`
- `execute(tool_input) -> str`

Built-in tools and MCP tools are treated uniformly at dispatch time.

## Built-in Tool Areas

- Files: `read_file`, `write_file`, `append_file`
- Shell: `bash`
- Web: `web_fetch`, `web_search` (with `BRAVE_API_KEY`)
- LinkedIn: `linkedin_jobs`, `linkedin_job_detail`
- Gmail: `gmail_search`, `gmail_read`, `gmail_send` (with Google creds)
- Calendar: `calendar_list_events`, `calendar_create_event`, `calendar_get_event` (with Google creds)
- Contacts: `contacts_*` (with Google creds)
- Anthropic admin: `anthropic_usage` (with `ANTHROPIC_ADMIN_API_KEY`)
- GitHub: `github_*` (with `GITHUB_TOKEN`)

## MCP Integration

Configured through `config.json` -> `McpServers`.

Lifecycle:
1. Agent connects to each configured server
2. Calls `list_tools()`
3. Wraps each tool in `McpToolProxy`
4. Registers tool as `{server_name}__{tool_name}`

Connection failures are logged per server; startup continues with remaining tools.

## Common MCP Servers

### `system-info`
- `system-info__system_info`
- `system-info__disk_info`
- `system-info__network_info`

### `whatsapp`
- Contact lookup, chat/message browsing, send message/file/audio, download media

### `interview-assist`
- Session analysis/evaluation tools (`ia_*`)
- STT tools (`stt_list_devices`, `stt_start_session`, `stt_get_updates`, `stt_get_session`, `stt_stop_session`)

## Practical Notes

- Keep MCP server stdout JSON-RPC clean
- Route logs to stderr
- Build server projects before launching agent when needed
