# Terminal (Simulated)

## What it is, and what it isn't

The in-desktop terminal is a **simulated terminal built with web code**: it looks like the macOS terminal, its commands are hard-coded simulations, and it queries real data inside the desktop (file cabinet, notes, markets, capacity). It is not a real shell — no zsh/bash, no .zshrc, no processes — and the desktop space itself has no SSH entrance to log into.

Put this boundary in the app's `help` output so users don't assume they can run real commands.

## Simulated command set (reference)

```
help              command list and boundary notes
ls [-l] [path]    list files; -l for long format (size, date, type)
cd <folder>       change directory inside the file cabinet (cd .. / cd ~)
cat <file>        print a text file / note
grep <pat> <file> search lines in a text file
tree              folder tree of the file cabinet
df -h             storage usage, human-readable (real numbers, real limit)
free -h           memory total / available (real sampled numbers)
status            system snapshot (CPU, memory, disk, uptime)
edit <file>       open a file in the editor app
open <app>        open a desktop app
notes             list notes
quotes            market snapshot
neofetch          desktop info (theme, app count, storage)
clear / history / Tab completion / up-down history
```

Implementation rules:

- **Allowlist parser only**: commands are parsed and mapped to pre-implemented safe operations over desktop data. Nothing reaches a real shell; uploaded files are never executed; writes stay confined to the virtual workspace.
- GNU-style output and error messages (`ls: cannot access 'x': No such file or directory`), so muscle memory transfers.
- Numbers are real: `df` uses the real-quota rule (`specs/storage.md`), `free`/`status` use the same sampling as the system monitor (`apps/monitor.md`), and unmeasurable values say so.
- Terminal options (font size, cursor, history size) live in Settings (`specs/settings.md`).

## Want a real terminal?

A web space has no shell execution permission, so a real terminal can't be built inside it. The option: embed a web SSH client in the desktop, connected to a real machine of the user's own (cloud server / practice box) — that's where the real shell lives. Safety requirements:

- Only connect a practice machine you wouldn't mind losing, never a primary machine.
- Use a dedicated private key for that practice machine only; never reuse primary keys. Connection details never enter a public repository.
- Enabling this is the user's explicit decision; off by default.
