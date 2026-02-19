# Sessions and Rewind

Source docs:
- `documentation/docs/operations/sessions.md`
- `documentation/docs/operations/config.md`

## Overview

When `MemoryEnabled=true`, sessions/messages/events/checkpoints are persisted in SQLite (`.micro_x/memory.db` by default).

## Startup Session Resolution

Order:
1. `ResumeSessionId` (must already exist)
2. `ContinueConversation=true` + `SessionId` (load/create)
3. Create new session
4. If `ForkSession=true`, fork resolved session

`ResumeSessionId` accepts:
- Session ID, or
- Exact session name (case-insensitive)

Ambiguous names are rejected; use ID in that case.

## Runtime Commands

- `/session`
- `/session new [title]`
- `/session list [limit]`
- `/session name <title>`
- `/session resume <id-or-name>`
- `/session fork`
- `/checkpoint list [limit]`
- `/checkpoint rewind <checkpoint_id>`
- `/rewind <checkpoint_id>` (alias)

## Checkpointing

Enabled via:
- `EnableFileCheckpointing=true`

Scope control:
- `CheckpointWriteToolsOnly=true` (strict mode for `write_file`/`append_file`)

Behavior:
- Agent snapshots tracked files before mutation
- Rewind restores recorded pre-mutation state
- Per-file result statuses: `restored`, `removed`, `skipped`, `failed`

Failure mode:
- Snapshot failures do not block tool execution
- Rewind is best effort
