# System Design

## Runtime

```text
Messaging app / WhatsApp
        ↓
Hermes Agent gateway profile
        ↓
LLM + tool loop
        ↓
Markdown/YAML personal knowledge base
        ↓
Automations: reminders, calendar/email with confirmation
```

## Design choices

- **Messaging-first UX**: no dashboard required.
- **File-native memory**: Markdown/YAML is auditable, portable and reviewable.
- **Layered memory**: context, semantic memory, episodic journal, procedural rules.
- **Safety gates**: explicit confirmation before email/calendar/third-party actions.
- **Progressive automation**: start manual, add cron and Google Workspace later.

## Memory layers

| Layer | Purpose | Example files |
|---|---|---|
| Context | Stable profile/preferences | `context/*.md` |
| Semantic | Durable facts | `memory/semantic.md` |
| Episodic | Daily/weekly history | `journal/daily/*.md` |
| Procedural | How the assistant behaves | `prompts/*.md`, `memory/procedural.md` |
| Tasks | Action state | `tasks/*.md` |
