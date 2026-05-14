# Serge Assistant

> A messaging-first personal AI assistant architecture built around local files, explicit memory layers, safe tool use, and progressive automation.

Serge is a showcase project for designing a **practical personal AI assistant** that is useful in daily life without requiring a heavy dashboard or a complex product stack.

The core idea: use a messaging app as the interface, an agent runtime for tool use, and a local Markdown/YAML workspace as the assistant’s source of truth.

---

## Why this project exists

Most AI assistants are either:

- chatbots that do not persist useful context;
- automation scripts without natural language UX;
- dashboards that require the user to adapt to the tool;
- over-engineered agent stacks before the actual workflow is validated.

Serge explores a different path:

- **messaging-first**: the user talks to the assistant where they already are;
- **file-native**: memory, tasks and prompts remain inspectable local files;
- **privacy-aware**: personal data stays in the private runtime, not in this public repo;
- **action-oriented**: every message can become a task, reminder, event, idea, decision or project update;
- **safe by design**: external side effects require explicit confirmation.

---

## Product goals

Serge is designed to help a user:

1. Capture thoughts, tasks, reminders, decisions and ideas instantly.
2. Convert messy natural language into structured actions.
3. Maintain a lightweight personal operating system.
4. Prepare daily and weekly planning summaries.
5. Use calendar/email integrations safely, with confirmation gates.
6. Reduce cognitive load without becoming a notification spammer.

---

## High-level architecture

```text
Messaging app / WhatsApp
        ↓
Hermes Agent gateway profile
        ↓
LLM + tool-calling loop
        ↓
Prompts + context + memory files
        ↓
Local Markdown/YAML workspace
        ↓
Routines, reminders, Google Workspace integrations
```

The private deployment uses Hermes Agent profiles to isolate runtime config, credentials, messaging sessions and memory. This public repository contains the **sanitized architecture, prompts and templates** only.

---

## Key design choices

### 1. Messaging-first UX

The assistant should be usable from a messaging app, not a dashboard. This makes capture fast and natural: a user can send a text or voice note and let the assistant structure it.

### 2. File-native memory

The source of truth is a workspace of Markdown/YAML files:

```text
assistant/
├── prompts/
├── context/
├── memory/
├── inbox/
├── tasks/
├── projects/
├── routines/
├── integrations/
└── docs/
```

This makes the system:

- easy to review;
- easy to version;
- easy to edit manually;
- portable;
- transparent.

### 3. Layered memory

Serge separates memory types instead of dumping everything into one file.

| Layer | Purpose | Example |
|---|---|---|
| Working memory | Current conversation | active chat context |
| Context memory | Stable user profile/preferences | `context/*.md` |
| Semantic memory | Durable facts | `memory/semantic.md` |
| Episodic memory | Past days/events | `journal/daily/*.md` |
| Procedural memory | How the assistant behaves | `prompts/*.md` |
| Project memory | Project-specific notes/tasks | `projects/*` |

### 4. Safety gates for external actions

The assistant can prepare actions, but must ask for explicit confirmation before side effects such as:

- sending or replying to email;
- creating/modifying/deleting calendar events;
- messaging a third party;
- sharing documents;
- deleting/archive actions;
- purchases or bookings.

See [`prompts/07-calendar-email-safety.md`](prompts/07-calendar-email-safety.md).

### 5. Progressive automation

The project starts with simple, inspectable workflows and only automates once the manual process is validated.

```text
Manual capture → structured files → daily/weekly routines → reminders → Google Workspace
```

---

## Repository tour

### Prompts

The prompts define the assistant’s behavior.

- [`prompts/00-system-serge.md`](prompts/00-system-serge.md) — core identity and mission.
- [`prompts/01-operating-principles.md`](prompts/01-operating-principles.md) — operating rules.
- [`prompts/02-routing.md`](prompts/02-routing.md) — intent routing.
- [`prompts/03-memory-extraction.md`](prompts/03-memory-extraction.md) — what should become memory.
- [`prompts/04-task-capture.md`](prompts/04-task-capture.md) — task formatting rules.
- [`prompts/09-capture-protocol.md`](prompts/09-capture-protocol.md) — messaging capture protocol.

### Architecture docs

- [`docs/system-design.md`](docs/system-design.md) — concise system design.
- [`docs/architecture-v1-public.md`](docs/architecture-v1-public.md) — longer V1 architecture proposal.
- [`docs/privacy-model.md`](docs/privacy-model.md) — what is public vs private.
- [`docs/security.md`](docs/security.md) — security and side-effect policies.
- [`docs/roadmap.md`](docs/roadmap.md) — implementation roadmap.

### Templates and examples

- [`context/user-profile.template.md`](context/user-profile.template.md)
- [`context/preferences.template.md`](context/preferences.template.md)
- [`examples/capture-examples.md`](examples/capture-examples.md)
- [`routines/daily-morning.template.md`](routines/daily-morning.template.md)
- [`routines/weekly-review.template.md`](routines/weekly-review.template.md)

---

## Example capture flow

User message:

> Remind me tomorrow morning to send the contract.

Assistant classification:

```text
CAPTURE_TASK + CAPTURE_REMINDER
```

Structured task:

```markdown
- [ ] Send the contract — context: admin — due: tomorrow morning — source: WhatsApp
```

Assistant reply:

> Noted. I’ll remind you tomorrow morning.

If an external action is requested:

> Send Alex the contract tomorrow.

The assistant must clarify and confirm before contacting Alex.

---

## What is intentionally not in this public repo

This public repository is a **showcase/sanitized version**.

It does not include:

- real personal context;
- private tasks or journals;
- phone numbers;
- OAuth tokens;
- WhatsApp session files;
- email/calendar exports;
- runtime logs.

The private version contains operational data and is not public.

---

## Tech stack

The architecture is intentionally lightweight:

- **Hermes Agent** for the agent loop, tools, profiles, gateway and cron jobs.
- **WhatsApp / messaging app** as the main UX layer.
- **Markdown/YAML** for memory, tasks, context and prompts.
- **Git** for review/versioning of prompts and architecture.
- **Google Workspace APIs** planned for Calendar/Gmail integrations.

---

## Recruiter / reviewer notes

This project demonstrates:

- product thinking around AI assistants;
- agent architecture and context engineering;
- privacy-aware design;
- LLM prompt system design;
- pragmatic engineering trade-offs;
- user-centered automation;
- safety gating for real-world tool use;
- progressive delivery from V1 to integrations.

The interesting part is not “a chatbot”, but the design of a practical assistant operating system: memory, routing, capture, routines, safety and interface choices.

---

## Roadmap

See [`docs/roadmap.md`](docs/roadmap.md).

Near-term priorities:

1. Validate capture flows over messaging.
2. Add daily/weekly routines.
3. Integrate reminders.
4. Add Google Calendar read support.
5. Add Gmail search and draft preparation with explicit confirmation.

---

## License

MIT — see `LICENSE` if added later.
