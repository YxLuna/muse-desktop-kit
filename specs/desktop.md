# Desktop and Menu Bar

## Layer order (z-index, low to high)

1. Wallpaper layer (full-screen, `cover`, adjustable focal point and zoom)
2. Desktop icons, status card
3. Window layer (windows stacked by focus order)
4. Menu bar, Dock
5. Overlays: notification panel, launcher, context menus

## Menu bar

- Height 28–32px; frosted glass: `backdrop-filter: blur(20px) saturate(1.4)`, background in the theme glass color at ~55% opacity, 1px bottom divider in the theme border color.
- Left: desktop name, current app name, launcher entry, change-wallpaper entry.
- Right: market capsule (optional, see `apps/markets.md`), notification bell with unread badge, date and time (e.g. `MMM d, EEE HH:mm`, refreshed every minute).
- Narrow phone screens: icons and time only; the market capsule collapses (tap the app icon for details).

## Menu-bar customization

Every menu-bar item can be shown or hidden from Settings (launcher, change-wallpaper, market capsule, notification bell, clock — see `specs/settings.md`). Two additions earn their place:

- **Custom status slot**: a user-filled text plus an optional countdown target, shown in the menu bar — the classic use is an AI usage-quota reset reminder ("quota resets in 2h 14m") or a work-status line, so limits don't sneak up unnoticed. The user fills in the text and target time themselves; the desktop never fabricates quota data. Empty fields keep the slot hidden.
- Persist visibility and slot contents in settings; changes apply immediately.

## Desktop icons

- 56–64px, corner radius ~22% of the side length; 12px name labels in white/theme text color with a dark text shadow, readable over any wallpaper.
- Desktop: grid at top-left. Phone: home-screen style, 4 per row, wrapping automatically.
- Single tap (touch) / double-click or single click (desktop, configurable per macOS habit) opens the app; running apps get an indicator dot under the icon.

## Desktop widgets

- **Status card**: large clock, date, storage usage (used / real limit + progress bar, see `specs/storage.md`), file count. Extensible slot: e.g. a "Today's page" bookmark (see `apps/daily-facts.md`) that expands while unread and collapses once read.
- **Storage ring widget**: ring gauge of cabinet usage percent, used / real limit, file count, and a shortcut into storage details (system monitor).
- **Analog clock widget**: pointer clock face plus digital time with seconds and date.
- All widgets are draggable on desktop with persisted positions, and individually toggleable in Settings.
- **Default layout: one right-hand column.** Widgets default to the far right edge, same width, right edges aligned, even vertical gaps, clear of the menu bar, Dock, and desktop icon column. If only some widgets are enabled, the visible ones take the top slots in order — no overlaps, no floating mid-screen. A "back to right-hand column" button in Settings resets saved positions to this layout in one click (apply immediately, no refresh needed). Saved user positions are otherwise never reset silently.
- On phones, widgets collapse into the full-width status card above the Dock, not draggable.

## Launcher

- Full-screen frosted-glass overlay, app grid + search box; Esc or clicking empty space closes it; arrow keys + Enter work.

## Phone adaptation essentials

- Slim top bar, full-width status card, Dock stretched to full width (icons scale down proportionally when there are many apps — about 34px with 10 apps).
- Windows open near-full-screen; traffic-light buttons get larger touch targets (≥40px).
- Every "appears on hover" button stays visible for touch.
