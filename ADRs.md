# ADRs

Source docs:
- `documentation/docs/architecture/decisions/README.md`

## Current ADR Index

| ADR | Title | Status |
|---|---|---|
| ADR-001 | python-dotenv for secrets management | Accepted |
| ADR-002 | tenacity for API retry resilience | Accepted |
| ADR-003 | Streaming responses via SSE | Accepted |
| ADR-004 | Raw HTML for Gmail email content | Accepted |
| ADR-005 | MCP for external tool integration | Accepted |
| ADR-006 | Separate repos for third-party MCP servers | Accepted |
| ADR-007 | Google Contacts as built-in tools | Accepted |
| ADR-008 | GitHub as built-in tools via raw httpx | Accepted |
| ADR-009 | SQLite memory for sessions, events, and file checkpoints | Accepted |
| ADR-010 | Multi-provider LLM support (provider abstraction) | Accepted |
| ADR-011 | Continuous voice mode via STT MCP sessions | Accepted |

## ADR Highlights

- ADR-005 established MCP as the extension mechanism for external tools.
- ADR-009 introduced persistent sessions + checkpoint/rewind semantics.
- ADR-010 added provider abstraction while keeping a canonical internal message format.
- ADR-011 established session-based voice/STT integration and `/voice` command workflow.

For full records, see:
- `documentation/docs/architecture/decisions/README.md`
