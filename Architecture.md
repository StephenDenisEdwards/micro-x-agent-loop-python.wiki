# Architecture

Source docs:
- `documentation/docs/architecture/SAD.md`
- `documentation/docs/design/DESIGN-agent-loop.md`
- `documentation/docs/design/DESIGN-tool-system.md`
- `documentation/docs/design/DESIGN-compaction.md`

## System Summary

`micro-x-agent-loop-python` is a REPL agent with:
- Provider abstraction (`anthropic` / `openai`)
- Streaming responses
- Parallel tool execution
- Built-in + MCP tool model
- Optional persistent memory/checkpointing

## Main Components

- `__main__.py`: config/env loading, tool assembly, MCP connections, REPL
- `agent.py`: turn loop, streaming orchestration, tool dispatch
- `provider/*`: provider-specific API adapters
- `tool_registry.py`: built-in tool construction and conditional registration
- `mcp/mcp_manager.py`: MCP server lifecycle and discovery
- `mcp/mcp_tool_proxy.py`: MCP tool adapter
- `memory/*`: sessions, events, checkpoints, rewind
- `voice_runtime.py`: voice session orchestration and command handling

## Runtime Flow

1. User submits a typed prompt (or voice-finalized utterance)
2. Agent streams model output
3. Model emits tool calls
4. Tools execute in parallel
5. Tool results feed back into model
6. Loop repeats until completion

## MCP Architecture

- MCP server connections happen at startup
- Tools discovered dynamically
- Tool names are namespaced: `{server}__{tool}`
- Per-server failure isolation: startup continues if one server fails

## Context Management

- Hard message-cap trimming via `MaxConversationMessages`
- Optional summarization compaction for long conversations
- Tail messages protected from compaction

## Memory and Rewind

When enabled:
- Session history persisted in SQLite
- File mutation checkpoints captured
- `/checkpoint rewind` restores tracked files

## Voice Integration

Voice mode is implemented as local runtime control + Interview Assist STT MCP session tools.

Spoken finalized utterances are injected into the same turn execution path as typed input.
