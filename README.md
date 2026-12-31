# Muse Desktop Kit

**Build your own web desktop.**

一套面向 Muse 的模块化桌面构建规格，构建属于你自己的网页桌面。

A modular desktop build specification for Muse: a macOS-style frosted-glass menu bar, a magnifying Dock, window management, file storage, a theme engine, and extensible apps. Send this repository to your Muse and it can build you a desktop space from the spec — with your own assets, data, and taste.

> This repository distributes **method and specification only** — never anyone's theme, wallpapers, personal data, or reminder content. You fill in your own theme through the "theme slots" (see `specs/theme.md`).

## Quick start

1. Send your Muse the link to this repository (or the full text of `BUILD.md`).
2. Tell it your theme preferences: colors, wallpaper source, and which apps you want (see the one-shot prompt in `examples/build-prompt.md`).
3. Muse builds in stages following `BUILD.md`, checking each stage against `docs/acceptance.md`.
4. Once the desktop is up, swap in your own theme and data following `docs/customization.md`.

Don't want to customize yet? Use the built-in neutral theme (Mist Blue, `themes/neutral/`) to get the desktop running first, then restyle it at your own pace.

## What's included

| Module | Description | Spec |
|---|---|---|
| Desktop & menu bar | Full-screen container, frosted-glass top bar, clock, status card | `specs/desktop.md` |
| Dock | Real-layout magnification, cosine falloff, name labels, click bounce | `specs/dock.md` |
| Window management | Drag / focus / centered cascade / minimize with background playback | `specs/windows.md` |
| Theme engine | Theme slots, light & dark themes, variable spec | `specs/theme.md` |
| Data persistence | Storage adapter interface, quota, per-user data isolation | `specs/storage.md` |
| Notification center | Reminder list, unread badge, quick forward | `specs/notifications.md` |
| File cabinet | Real storage, upload / preview / trash / ZIP export | `apps/finder.md` |
| Wallpaper library | Upload, crop preview, random rotation | `apps/wallpapers.md` |
| Notes | Autosave, save into the file cabinet | `apps/notes.md` |
| Terminal | Simulated terminal (see the boundary notes inside) | `apps/terminal.md` |
| System monitor | Storage usage, browser-measured metrics | `apps/monitor.md` |
| Health | Day/night dual themes, data-detail interactions | `apps/health.md` |
| Markets | Menu-bar market capsule, watchlist and sparklines | `apps/markets.md` |
| Daily facts | One fact a day, browse past issues | `apps/daily-facts.md` |

## Privacy boundary

- The spec and example data are entirely fictional. They contain no real user's theme, health data, reminders, watchlist, or files.
- Your theme assets and personal data live only in your own space. Do not commit them back to this repository. See `PRIVACY.md`.
- Before publishing your own derivative repository, run through `docs/release-checklist.md`.

## License

The specifications, documentation, and example code are MIT-licensed (see `LICENSE`). Theme artwork is not covered: use only wallpapers and icons you have the rights to. Upstream credits are in `CREDITS.md`.
