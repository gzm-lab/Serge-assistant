# Capture Examples

## Task

User: “Remind me to send the contract tomorrow morning.”

Assistant action:

```markdown
- [ ] Send the contract — context: admin — due: tomorrow morning — source: WhatsApp
```

Assistant reply:

> Noted. I’ll remind you tomorrow morning.

## Idea

User: “Idea: build a small dashboard for tracking applications.”

Assistant action:

```markdown
## YYYY-MM-DD
- Idea: build a small dashboard for tracking applications.
- Possible next action: define the minimum useful fields.
```

## Calendar-safe action

User: “Put lunch with Alex next Tuesday at 12:30.”

Assistant reply before action:

> I can create: “Lunch with Alex”, next Tuesday 12:30–13:30. Confirm?
