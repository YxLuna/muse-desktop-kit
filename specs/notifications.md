# Notification Center

## Interface

- Menu-bar bell icon + unread badge (red dot or count).
- Clicking slides a panel in from the right (~360px wide, full width on phones); items sorted by time, unread marked with a dot.
- Each item: title, body, time / relative time ("tomorrow 07:50", "in 2 days"), category tag; actions: complete, mark read, delete.
- Users can add their own reminders in the panel (title + time + body).

## Data model

```
{ id, title, body, dueAt, category, read, done, createdAt }
```

Reminders can come from: the user, real reminders written by the assistant (expirations / renewals / watch hits), or app events (e.g. daily content generated). Examples and demos must use fictional content, labeled as such.

## "Send to assistant" shortcut

Each notification can carry a shortcut action: open it, optionally add a line of your own, and hand the notification to the assistant as a background task; on success it's marked read automatically.

Present platform limits honestly: if the platform has no channel that turns a message into a bubble in the main conversation, the UI copy should say "This will be handed to the assistant as a background task; it won't appear in the conversation automatically", and also offer a "Copy text" button (the exact same text that would be sent) so the user can paste it into the conversation. Don't pretend it reaches the main conversation directly.

## Restraint

- The notification center is an in-desktop reminder surface, not a system push channel; don't spam it.
- Daily-content apps (e.g. daily facts) may opt for just an icon badge / status-card bookmark instead of entering the notification center (see `apps/daily-facts.md`).
