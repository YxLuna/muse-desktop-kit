# One-Shot Build Prompt

Send the passage below to your Muse along with this repository, adjusting the bracketed parts as needed:

---

Please build me a macOS-style web desktop space following this repository's `BUILD.md` specification.

- Theme: get it working with the repository's neutral theme (Mist Blue) first; I'll give you my wallpaper and colors afterwards to swap in (theme slots in `specs/theme.md`).
- Apps: file cabinet, wallpaper library, settings, trash, notification center, notes, gallery, editor, terminal, system monitor (add or remove as needed, e.g. health, markets, daily facts).
- Build in stages per BUILD.md §1, checking each stage against `docs/acceptance.md` before continuing.
- Use real storage for data; example data is demo-only and labeled, and gets removed once built.
- Adapt for phones: home-screen layout, near-full-screen windows, always-visible touch buttons.
- Don't bring in any third party's theme assets or personal data.

When it's built, tell me: the measured real disk space and per-file limit (quota = cabinet used + disk available, never an invented figure), which features you've actually tested, and which remain unverified.
