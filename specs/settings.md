# Settings

One settings window, grouped cards, every change applied immediately and persisted through the storage adapter (see `specs/storage.md`).

## Appearance

- Theme: follow system / light / dark (theme slots in `specs/theme.md`).
- Accent color swatches (perfect circles — see the switch-geometry pitfall below).
- Wallpaper: current name + "open wallpaper library".
- **Font size**: UI scale steps (e.g. small / default / large), applied via a root variable.
- **Animations toggle**: turns off Dock magnification, window animations, and transitions (also honor `prefers-reduced-motion` by default).

## Menu bar

- One toggle per menu-bar item: launcher, change-wallpaper, market capsule, notification bell, clock, custom status slot (see `specs/desktop.md` for the slot itself).
- Custom status text and countdown target fields (user-filled; empty means the slot stays hidden).

## Desktop widgets

- Toggles for the storage ring, analog clock, and status card; a "back to right-hand column" button that resets widget positions to the default right-aligned column (see `specs/desktop.md`).

## Editor and terminal options

- Editor: font size, Vim mode, line wrap (see `apps/editor.md`).
- Terminal: font size, cursor style, command-history size (see `apps/terminal.md`).

## Storage and audit log

- Storage details: real disk total/available, file-cabinet used and real limit (quota rule in `specs/storage.md`), per-file upload limit.
- **Audit log viewer**: recent file write operations and refused operations (upload, rename, move, delete, purge, quota refusals) with time, action, target, and result. Writes and rejections are recorded server-side; the viewer is read-only.

## Switch component geometry (known pitfall)

Settings toggles must look machined, not approximate:

- Track 46×28px, knob 24px (= track height − 4), uniform 2px inset on all sides, on-state travel exactly 18px (46 − 2 − 24 − 2), 200ms transition, soft theme accent when on, neutral gray when off, visible focus ring. All switches right-aligned in one column.
- **The trap**: a global `button { min-height: 2rem }` (32px) rule silently overrides the track's explicit 28px height, stretching the track so the knob sits 2px from the top and 7px from the bottom — visibly off-center no matter how you tune the knob. Fix at the root: put the global minimum in a base layer (`@layer base`) so explicit component heights win, and give round controls (accent swatches, icon buttons) `min-height: 0; aspect-ratio: 1; flex-shrink: 0` so they stay perfect circles instead of ellipses.
