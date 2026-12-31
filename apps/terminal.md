# Terminal (Simulated)

## What it is, and what it isn't

The in-desktop terminal is a **simulated terminal built with web code**: it looks like the macOS terminal, its commands are hard-coded simulations, and it queries real data inside the desktop (file cabinet, notes, markets, capacity). It is not a real shell — no zsh/bash, no .zshrc, no processes — and the desktop space itself has no SSH entrance to log into.

Put this boundary in the app's `help` output so users don't assume they can run real commands.

## Simulated command set (reference)

```
help            command list and boundary notes
ls [category]   list files in the file cabinet
df              storage usage (real numbers)
open <app>      open a desktop app
notes           list notes; cat <title> reads a note
quotes          market snapshot
neofetch        desktop info (theme, app count, storage)
clear / history / Tab completion / up-down history
```

## Want a real terminal?

A web space has no shell execution permission, so a real terminal can't be built inside it. The option: embed a web SSH client in the desktop, connected to a real machine of the user's own (cloud server / practice box) — that's where the real shell lives. Safety requirements:

- Only connect a practice machine you wouldn't mind losing, never a primary machine.
- Use a dedicated private key for that practice machine only; never reuse primary keys. Connection details never enter a public repository.
- Enabling this is the user's explicit decision; off by default.
