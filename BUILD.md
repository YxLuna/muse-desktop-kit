# Muse Desktop Kit — Build Specification

This is the core build specification. Send this repository to your Muse and it will build a macOS-style web desktop in stages, following this document. Module details live in `specs/` and `apps/`; this file gives the assembly order and the constraints you must not skip.

Spec version 1.1 · Updated 2026-12-31

## 0. Goals and constraints

- Form: a single-page web app presenting a full-screen desktop (menu bar + desktop icons + Dock + window system), with separate desktop and phone layouts.
- Theme and function are decoupled: every color, wallpaper, and icon is injected through theme slots (`specs/theme.md`). Default to the neutral theme (`themes/neutral/theme.json`).
- Real data: the file cabinet, notifications, notes, and so on use the platform's real storage — never pass off fake data as real. Example data is for interface demos only and must be clearly labeled.
- Privacy: never bring in a third party's theme assets or personal data during the build (see `PRIVACY.md`).

## 1. Build order

Build in the following stages, and pass acceptance for each stage before moving to the next (checklist in `docs/acceptance.md`):

1. **Desktop skeleton**: full-screen container, wallpaper layer, frosted-glass menu bar, desktop icon grid, status card (`specs/desktop.md`).
2. **Dock**: icon layout + magnification interaction (`specs/dock.md`).
3. **Window system**: open / close / focus / drag / minimize / centered cascade (`specs/windows.md`).
4. **Theme engine**: theme variable injection, light/dark switching, wallpaper changes (`specs/theme.md`).
5. **Data layer**: storage adapter, quota readout, settings persistence (`specs/storage.md`).
6. **Built-in apps**: file cabinet, wallpaper library, settings, trash (first batch); notification center, markets, notes, gallery, editor, terminal, monitor, health, daily facts (second batch, as needed).
7. **Phone adaptation**: home-screen layout, near-full-screen windows, always-visible touch buttons.

Detect platform capabilities before promising anything: storage quota, per-file size limit, scheduled jobs, external data APIs — go by what the actual environment supports, surface the real numbers in the settings page, and never hard-code marketing figures into the UI.

## 2. Desktop layout

- Menu bar: 28–32px tall, translucent frosted glass (`backdrop-filter: blur(20px)` + theme color at ~55% opacity). Left: app name and common entries. Right: status capsules (markets / notification bell) and the date and time.
- Desktop icons: arranged vertically or in a grid at top-left, 56–64px icons + name labels (with text shadow so they stay readable over any wallpaper).
- Menu bar is customizable: each item (launcher, change-wallpaper, market capsule, bell, clock) toggles in Settings, plus a user-filled custom status text + countdown slot (e.g. an AI quota-reset reminder; never fabricate the underlying data).
- Desktop widgets — status card (clock/date/storage), storage ring, analog clock — default to one right-aligned column at the far right edge, same width, even gaps; draggable with persisted positions, one-click reset back to the column; on phones they collapse into a full-width widget above the Dock.
- Wallpaper layer: `background-size: cover`, with adjustable focal point and zoom (see `apps/wallpapers.md`).

## 3. Dock magnification (key interaction)

Full parameters in `specs/dock.md`. The essentials:

- Icons magnify by occupying **real layout space** (change width/height, not `transform: scale`), so neighbors are naturally pushed aside and the Dock shelf widens in sync. Never use transform scaling — the magnified icon would overlap its neighbors and look like the other icons are floating up for no reason.
- Falloff is a cosine bell: `t = cos(d / R · π/2)`, where `d` is the horizontal distance from the pointer to the icon's center (measured at the un-magnified layout position) and `R` is the influence radius (~105px, about two icon widths). Magnification is `1 + 0.6·t` (54px → ~86px).
- Smooth spring-like following via lerp (~0.2 per frame), not a linear CSS transition chasing the pointer.
- Show a name label above the icon on hover; bounce on click; keyboard Tab focus magnifies too.
- No magnification on touch devices or with `prefers-reduced-motion`.

## 4. Window management

Full state machine in `specs/windows.md`. The essentials:

- New windows open **centered** in the work area between the menu bar and the Dock. Multiple windows cascade by a small offset (~24px each, cycling with modulo). Never offset by app index with a large step — later apps would land in the bottom-right corner. Keep windows inside the viewport.
- Minimize = hide, don't unmount: the window DOM stays, with only `visibility: hidden` + `inert`, so audio/video inside keeps playing in the background. The Dock icon gets a now-playing marker; clicking it restores the window. Only closing (red light) unmounts and stops playback.
- Animate minimize by shrinking and fading the real window as a whole toward the Dock. **Never clone the window into slices for a Genie effect** — frosted-glass content sliced and rearranged produces banding artifacts (horizontal strips offset and stacked).
- Remember positions the user dragged windows to; centering applies only to newly opened windows.
- Persist the open-window layout and restore it on refresh (media never auto-plays after reload).

## 5. Theme slots

See `specs/theme.md` and `themes/theme.schema.json`. A theme is a set of variables: wallpaper, menu bar / Dock glass colors, accent color, window background, text colors, icon style description, and light/dark variants. Build with the neutral theme first, then swap in the user's assets. Never bake any specific work's colors or wallpapers into the spec code.

## 6. Data persistence

See `specs/storage.md`. The essentials:

- Wrap storage in one adapter interface: files, settings, notifications, notes, cache, and an audit log (file writes and refusals) each get a table/collection.
- **Quota must be real**: measure the disk (`statfs`); file-cabinet limit = cabinet bytes used + disk space currently available, recomputed on read and on upload validation, one consistent figure everywhere (status card, widget, cabinet, monitor, terminal `df`). Never label an invented round-number quota the disk can't honor; refusals state the real remaining bytes. Upload in chunks (per-file limit per the platform, stated clearly in the UI).
- Smooth playback for large audio: high-bitrate lossless files (e.g. a 41 MiB FLAC at ~1.5 Mbps) will inevitably stutter when streamed — platform media throughput can't keep up and browsers won't pre-buffer the whole track. The fix is to transcode a low-bitrate copy locally in the browser at upload time (~160 kbps Opus, roughly 9× smaller) and store it alongside the original. Play the smooth copy by default, allow switching back to the original, and always download the original. For existing files, offer a "generate smooth-playback copy" action (the user picks the local original once for transcoding; the original is not re-uploaded).
- Never fetch a whole file into memory as a "local cache" — on some hosting environments that route doesn't work at all (progress stuck at 0%, then failure). Load media through native elements; download through the browser's native download.

## 7. Notification center

See `specs/notifications.md`. Menu-bar bell + unread badge, panel sliding in from the right. Items can be completed / marked read / deleted / added by the user. You may offer a "send to assistant" shortcut (handing the item to the assistant as a background task), but state platform limits honestly: if there's no channel that turns a message into a bubble in the main conversation, also provide "copy text" so the user can paste it in. Don't pretend it goes straight to the conversation.

## 8. Built-in apps

One spec per app in `apps/`; pick what you need at build time. Shared constraints:

- Consistent icon style (rounded tile + theme palette + simple glyphs); desktop icons and Dock icons come from the same source.
- On phones: near-full-screen windows, categories wrap instead of horizontal scrolling, and buttons that only appear on hover stay visible for touch.
- The terminal is a simulated Linux-style terminal (allowlist parser: `ls -l`/`cd`/`cat`/`grep`/`tree`/`df -h`/`free -h`/`status`, GNU-style errors; it queries real data inside the desktop), not a real shell. Boundaries and the optional connect-to-a-real-machine path are in `apps/terminal.md`.
- The editor opens cabinet text files with tabs, syntax highlighting, optional Vim mode (`:w`/`:q`/`:wq`), dirty markers, and conflict-safe saving (`apps/editor.md`); notes share its core via a code-mode toggle.
- The gallery browses cabinet images and can set one as wallpaper without duplicating bytes (`apps/gallery.md`).
- The system monitor samples the host for real where the platform allows (kernel counters + `statfs`): CPU/memory/disk ring gauges, a 3-second CPU trend chart, disk segmentation, storage-by-type breakdown; sampling pauses when minimized/hidden, and anything unmeasurable shows "—" (`apps/monitor.md`).
- The market capsule watchlist includes cryptocurrencies (BTC/ETH/SOL) alongside stocks; validate returned symbols, show "no data" instead of inventing prices (`apps/markets.md`).
- Settings cover appearance, font size, animations toggle, menu-bar visibility, widget toggles, editor/terminal options, storage details, and the audit log (`specs/settings.md`) — mind the switch-geometry pitfall documented there.
- The health app has day/night dual themes plus data-detail interactions (hover follows, click doesn't lock), see `apps/health.md`.
- Chart interaction rule: after clicking to select, moving the mouse must still switch data points — the pinned selection must not override hover. `selected = hover ?? pinned`, and pointer movement updates both.

## 9. Personalization flow

1. The user provides theme assets (wallpaper, preferred colors) and the list of apps they want.
2. Muse generates a theme variable file (against `themes/theme.schema.json`) and replaces the neutral theme.
3. Connect the user's own data sources (health, market watchlist, reminders); remove all example data or label it clearly.
4. Run the full `docs/acceptance.md` checklist, once on desktop and once on phone.

## 10. Privacy constraints

Follow `PRIVACY.md` throughout the build and delivery: no third-party themes or data, example data fictional and labeled, credentials never in code or chat.

## 11. Acceptance

See `docs/acceptance.md`. Minimum bar: Dock magnification doesn't overlap neighbors, windows open centered, background playback survives minimize, no horizontal overflow on phones, file upload/download genuinely work, theme switching takes effect immediately.
