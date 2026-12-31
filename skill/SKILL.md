# Skill: Building a Muse Web Desktop

## When to use this

Use this skill when the user wants a macOS-style web desktop space (menu bar + Dock + window system + built-in apps), or wants to fold existing spaces (health, daily facts, etc.) into the desktop as app windows. The full spec is in this repository's `BUILD.md`, `specs/`, and `apps/`.

## Build process

1. **Detect platform capabilities first**: storage quota, per-file size limit, chunked upload, scheduled jobs, external data APIs. Verify by testing before promising; display real numbers in the UI.
2. **Build in stages** (order in BUILD.md §1): desktop skeleton → Dock → window system → theme engine → data layer → built-in apps → phone adaptation. Check each stage against `docs/acceptance.md`.
3. **Neutral theme first, personal theme second**: get everything working with `themes/neutral/`, then swap in the user's assets through the theme slots (`specs/theme.md`).
4. **Folding in existing spaces**: port interface, actions, and data wholesale. Repoint scheduled jobs and run old and new in parallel to verify (new sync/generation succeeds before stopping the old ones); keep the old space as a fallback. Archive the user's own writing and tell them before deleting anything.
5. **Design comparison first**: when the user is unsure about visuals, build two prototypes with identical content (optionally have another model design one independently), compare screenshots, then connect real data to the chosen or mixed design.

## Known pitfalls (avoid these)

- Dock magnification must never use `transform: scale`; it must magnify in real layout space with cosine falloff (`specs/dock.md`).
- Never animate minimize by cloning the window into slices (Genie-style) — frosted glass will band and tear. Shrink and fade the whole window (`specs/windows.md`).
- Minimize must hide without unmounting, or background playback stops.
- New windows open centered with a small cascade; never offset by app index with a large step (windows end up bottom-right).
- High-bitrate audio streamed progressively will stutter; make a low-bitrate playback copy (`specs/storage.md`). Never fetch a whole file as a "local cache".
- Chart click-selection must not lock out hover switching: `selected = hover ?? pinned` (`apps/health.md`).
- The terminal is simulated; state that boundary honestly and don't pretend it's a real shell (`apps/terminal.md`).
- Metrics you can't measure show "—". Never invent numbers. Same for quota: file-cabinet limit = used + real disk available (`statfs`), never an invented round number (`specs/storage.md`).
- Settings switches: a global `button { min-height }` rule silently stretches toggle tracks and decenters the knob. Layer the global rule and use exact switch geometry (`specs/settings.md`).
- Desktop widgets default to one right-aligned column; don't scatter them mid-screen (`specs/desktop.md`).

## Privacy red lines

- Never bring in a third party's theme assets, health data, reminders, watchlist, files, or credentials.
- Example data is fictional and labeled; real data lives only in the user's own space.
- Run `docs/release-checklist.md` before publishing a derivative repository; private themes never enter a public repository.
