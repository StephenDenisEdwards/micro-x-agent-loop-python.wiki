# Voice Mode and STT

Source docs:
- `documentation/docs/architecture/decisions/ADR-011-continuous-voice-mode-via-stt-mcp-sessions.md`
- `README.md`
- `documentation/docs/operations/troubleshooting.md`

## Overview

Voice mode uses Interview Assist STT MCP sessions to convert microphone/loopback audio into utterance events. The agent executes spoken turns when finalized utterances arrive.

Key point:
- The STT backend is stream-driven, while agent consumption uses MCP update retrieval.

## Commands

- `/voice start [microphone|loopback] [--mic-device-id <id>] [--mic-device-name <name>] [--chunk-seconds <n>] [--endpointing-ms <n>] [--utterance-end-ms <n>]`
- `/voice status`
- `/voice events [limit]`
- `/voice stop`

Recommended discovery step:
- Use device listing (`interview-assist__stt_list_devices`) and start with explicit mic name/id when needed.

## Finalization Behavior

Final turn execution is based on finalized utterance events from STT.

Deepgram timing knobs:
- `endpointing_ms`: silence threshold for endpointing
- `utterance_end_ms`: additional silence before finalization

Practical presets:
- Balanced: `--endpointing-ms 500 --utterance-end-ms 1500`
- Faster: `--endpointing-ms 300 --utterance-end-ms 1000`
- Conservative: `--endpointing-ms 700 --utterance-end-ms 2200`

## Troubleshooting Voice

If no transcription appears:
1. Check `/voice status`
2. Inspect `/voice events 50`
3. Select explicit mic endpoint
4. Test `loopback` to isolate device routing problems

If turn is cut off too early:
- Increase `utterance_end_ms`
- Increase `endpointing_ms`
- Verify mic input level and environment noise

## Architecture Notes

ADR-011 records:
- Session-based STT MCP tooling
- Local `/voice` orchestration commands
- Background voice runtime feeding normal agent turn execution
