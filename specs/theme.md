# Theme Slot Specification

Theme and function are decoupled: desktop code references theme variables only and never hard-codes any specific work's colors, wallpapers, or icons. Changing themes = swapping one theme variable file plus assets.

## Theme variables (see themes/theme.schema.json)

| Variable | Purpose |
|---|---|
| `name` | Theme name (your own naming) |
| `wallpaper` | Default wallpaper (path/URL to your own asset) |
| `glass` | Frosted-glass background for menu bar / Dock / windows (with opacity) |
| `glassBorder` | Glass border color |
| `accent` | Accent color (selected states, links, progress bars) |
| `windowBg` | Window content background |
| `text` / `textMuted` | Primary / secondary text |
| `iconStyle` | Icon style description (corner radius, palette, visual language) to follow when generating/drawing icons |
| `dark` | A set of same-named variables for the dark variant (optional) |

## Light and dark themes

- Provide light and dark variable sets; switch manually and persist the choice. Optionally switch by time of day (06:00–18:00 light, dark otherwise), with manual selection taking precedence over automatic.
- Apps such as health may have their own day/night themes (see `apps/health.md`), switched independently of the desktop theme.

## Neutral placeholder theme

The repository ships `themes/neutral/` (Mist Blue): pale blue-grey glass, mist-blue accent, no wallpaper asset (pure gradient). Build with it first to get every feature working, then replace it with your theme — that way acceptance testing can tell feature problems apart from asset problems.

## Asset rights

Use wallpapers and icons you created yourself or are licensed to use. Third-party works (game artwork, film stills, etc.) are usually licensed for personal use only and must not be redistributed with a repository. Never commit your private theme to a public repository (see `PRIVACY.md`).
