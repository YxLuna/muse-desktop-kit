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

## Desktop icons

- 56–64px, corner radius ~22% of the side length; 12px name labels in white/theme text color with a dark text shadow, readable over any wallpaper.
- Desktop: grid at top-left. Phone: home-screen style, 4 per row, wrapping automatically.
- Single tap (touch) / double-click or single click (desktop, configurable per macOS habit) opens the app; running apps get an indicator dot under the icon.

## Status card

- Contents: large clock, date, storage usage (used/quota + progress bar), file count.
- Draggable on desktop with persisted position; on phones, fixed as a full-width widget above the Dock, not draggable.
- Extensible slot: e.g. a "Today's page" bookmark (see `apps/daily-facts.md`) that expands while unread and collapses once read.

## Launcher

- Full-screen frosted-glass overlay, app grid + search box; Esc or clicking empty space closes it; arrow keys + Enter work.

## Phone adaptation essentials

- Slim top bar, full-width status card, Dock stretched to full width (icons scale down proportionally when there are many apps — about 34px with 10 apps).
- Windows open near-full-screen; traffic-light buttons get larger touch targets (≥40px).
- Every "appears on hover" button stays visible for touch.
