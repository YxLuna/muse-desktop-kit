# Daily Facts

One interesting fact a day, as an app inside the desktop. Daily-fact delivery only — no thought experiments or debate-style interactions.

## Content mechanism

- Generate one issue on a daily schedule (e.g. 07:30); if an issue is missing when opened, generate it on the spot (idempotent by date; never overwrite an existing issue).
- Rotate topics (e.g. biology / space / history / economics / psychology), never repeating yesterday's; use past titles as an avoid-list so facts don't repeat.
- Authenticity: search real sources at generation time and store only source links that match the search results verbatim; if no usable source exists, don't invent a link.
- Per-issue fields: date, topic, title, body, why it's worth knowing, source note and link.

## Interface and delivery (pick one)

- **Notification style**: on generation, a notification-center reminder + unread badge on the icon; tap to read the full issue. May keep a Sunday quiz (questions drawn from the week's facts).
- **Bookmark style**: no notifications. A "Today's page" bookmark in the status card turns over automatically — expanded while unread, collapsed once read. Past issues are a paged index you can jump through; the quiz can be dropped.

Visual style is up to you (e.g. a journal-card look: dashed stitched edges, washi tape, issue-number stamp). Scope its CSS so global variables don't pollute the desktop theme.

## Migration notes

Folding in an existing daily-facts space: migrate every past issue verbatim (date/topic/title/body/source), keep the rotation and avoid-list history in effect, and after switching the scheduled job verify that a new issue generates correctly and past issues are browsable before archiving the original space. If the user wrote anything in the old app, archive it and tell them before removing the feature.
