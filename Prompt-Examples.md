# Prompt Examples

Source docs:
- `documentation/docs/examples/README.md`
- `documentation/docs/examples/agent-prompt-examples.md`

## General

```text
Summarize my unread recruiter emails from the last 3 days and propose 5 follow-up replies in draft form.
```

```text
Search my calendar for this week and create a 30-minute prep block before each interview event.
```

## Job Search Workflow

```text
Execute the job search prompt from documentation/docs/examples/job-search-prompt.txt.
```

```text
Run documentation/docs/examples/job-search-prompt.txt but only include roles scoring 7+/10 and paying 600+/day.
```

## Voice Mode

```text
/voice start microphone --mic-device-name "Headset (Jabra Evolve2 65)" --endpointing-ms 500 --utterance-end-ms 1500
```

```text
/voice status
/voice events 50
/voice stop
```

## Interview Assist MCP

```text
Run interview-assist__ia_healthcheck and tell me exactly what is missing if any checks fail.
```

```text
Start a continuous transcription session from microphone, poll updates, and show only finalized utterances.
```

## WhatsApp MCP

```text
Find my last chat with John, summarize the previous 20 messages, and draft a reply confirming availability tomorrow afternoon.
```

## GitHub Tools

```text
List my open PRs in StephenDenisEdwards/micro-x-agent-loop-python and flag any with merge conflicts or missing reviewers.
```
