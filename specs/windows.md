# Window Management

## Window state machine

Each app window is in exactly one state:

- `closed`: not open; DOM doesn't exist (or has been unmounted).
- `open`: visible; can be dragged, focused, and resized (optional).
- `minimized`: hidden but **not unmounted**; DOM retained, media keeps playing.
- Focus: exactly one `open` window is active (highlighted title bar, highest z-index).

Transitions: `closed --open--> open --minimize--> minimized --Dock/icon click--> open`; `open|minimized --close--> closed` (unmount, stop media).

## Initial position: centered + small cascade

- New windows open **centered** in the work area (between the menu bar's bottom edge and the Dock's top edge).
- When several windows are open, cascade them by a small offset: ~24px per window, cycling by open count modulo (e.g. 0/24/48/0…), clamped inside the viewport.
- Never position by app index with a large step (index × 28px and the like pushes later apps' windows into the bottom-right corner).
- Remember positions the user dragged windows to (persisted per app); centering applies only on first open or when a saved position is no longer valid.
- Default window size is defined per app and clamped to the work area; near-full-screen on phones.

## Minimize and background playback

- Minimize only hides: `visibility: hidden` + `inert`. The window and any player inside stay mounted, and audio keeps playing in the background (like a real computer).
- The corresponding Dock icon shows a now-playing marker (small music-note badge); clicking the icon restores the window so playback can be controlled.
- Closing the window or the preview is what stops playback.
- Minimize animation: shrink and fade the real window as a whole, flying toward its Dock icon, ~350ms.
  - **Never clone-slice animations**: cloning the window into horizontal strips for a Genie effect makes frosted-glass (`backdrop-filter`) content get sliced, rearranged, and stacked — producing banding artifacts with offset horizontal strips. Transforming the whole window has no such problem.

## Dragging and focus

- Drag by the title bar, clamped to the work area (at least 40px of title bar always grabbable).
- Clicking anywhere on a window focuses and raises it; the app name at the left of the menu bar follows the active window.
- Traffic lights: red = close, yellow = minimize, green = maximize/restore; symbols appear on hover; larger touch targets on touch devices.

## Layout restore

Persist the set of open windows (app, position, size, minimized state, focus order) and restore it on refresh, so the desktop comes back the way the user left it. Media players restore paused at most — never auto-play audio after a reload. A saved position that no longer fits the viewport is clamped back into the work area.

## Acceptance

Open three apps in a row: the first centered, the next two slightly offset, none pushed bottom-right or off-screen. Play audio, minimize: sound continues, Dock shows the marker, clicking the icon restores. Minimize animation shows no banding. Drag a window, close and reopen it: position is kept. Refresh the page: open windows and layout are restored.
