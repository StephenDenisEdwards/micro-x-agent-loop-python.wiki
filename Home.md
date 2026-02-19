Welcome to the micro-x-agent-loop-python wiki!
# micro-x-agent-loop-python Wiki

This wiki is a practical mirror of the in-repo documentation, organized for quick onboarding and operations.

Primary source docs live in:
- `documentation/docs/index.md`
- `README.md`

## Start Here

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Tools and MCP](Tools-and-MCP)
- [Voice Mode and STT](Voice-Mode-and-STT)
- [Sessions and Rewind](Sessions-and-Rewind)
- [Troubleshooting](Troubleshooting)
- [Architecture](Architecture)
- [ADRs](ADRs)
- [Prompt Examples](Prompt-Examples)

## What This Project Is

`micro-x-agent-loop-python` is a Python REPL agent loop that:
- Uses Anthropic or OpenAI as the model backend
- Streams responses in real time
- Calls built-in and MCP tools
- Supports persistent sessions and checkpoint rewind
- Supports continuous voice input via Interview Assist STT MCP tools

## Core Capabilities

- Tool orchestration with parallel execution
- Built-in tools for shell, file IO, LinkedIn, Gmail, Calendar, Contacts, GitHub, web fetch/search
- Dynamic MCP integration (`system-info`, WhatsApp, Interview Assist, and others)
- Memory/session persistence in SQLite
- Checkpoint and rewind for file mutations
- Voice command surface with STT-backed turn injection

## Source of Truth

Detailed technical references:
- Software architecture: `documentation/docs/architecture/SAD.md`
- Tool design: `documentation/docs/design/DESIGN-tool-system.md`
- Config reference: `documentation/docs/operations/config.md`
- Voice ADR: `documentation/docs/architecture/decisions/ADR-011-continuous-voice-mode-via-stt-mcp-sessions.md`
- Full ADR index: `documentation/docs/architecture/decisions/README.md`
