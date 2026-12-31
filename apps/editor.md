# Editor

A text/code editor that opens files from the file cabinet and saves back in place.

## Feature list

- **Tabs**: open several files at once; each tab shows the file name and a dirty dot when there are unsaved changes.
- **Syntax highlighting** for common languages (JS/TS, Python, Markdown, JSON, HTML/CSS, shell) with line numbers and a monospace font.
- **Vim mode** (toggleable, off by default): normal/insert modes, `:w` save, `:q` close tab, `:wq` save and close; mode indicator in the status bar.
- **Conflict-safe saving**: remember the file version/timestamp at open; if the stored file changed since (edited elsewhere), refuse to overwrite and offer reload or save-as-copy instead.
- Open from the file cabinet (double-click a text file, or "Open in editor"), from the terminal (`edit <file>`), or create a new file into the cabinet.
- Settings: font size, Vim mode on/off, line wrap (see `specs/settings.md`).

## Implementation note

A full Monaco editor is heavy (workers, bundle size) and may not fit a sandboxed iframe runtime. A lightweight equivalent — textarea or contenteditable with an overlaid highlight layer, line-number gutter, and a small Vim keybinding layer — covers the feature list above at a fraction of the cost. Choose based on what the runtime actually supports, and say which one you shipped.

## Notes code mode

The notes app (see `apps/notes.md`) shares this editor core: a "code mode" toggle switches a note to monospace + line numbers + highlighting, without leaving the notes window.
