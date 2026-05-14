# Privacy Model

The private implementation contains personal context, memories and operational data.

This public repository only includes:

- architecture;
- generic prompts;
- templates;
- sanitized examples;
- setup notes.

It intentionally excludes:

- real personal data;
- phone numbers;
- WhatsApp sessions;
- OAuth tokens;
- email/calendar data;
- private journals and tasks.

## Key design principle

The assistant is **file-native**: users own the data as local Markdown/YAML files. Sensitive runtime files stay outside the public repo.
