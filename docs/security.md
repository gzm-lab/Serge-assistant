# Security Notes

This repository is public-safe by design.

Never commit:

- `.env`;
- OAuth tokens;
- WhatsApp/Baileys session files;
- real phone numbers;
- private journal/tasks;
- email/calendar exports;
- API keys.

Actions requiring explicit user confirmation:

- sending or replying to email;
- creating/modifying/deleting calendar events;
- messaging a third party;
- sharing documents;
- deleting or archiving data in bulk;
- purchases/bookings.
