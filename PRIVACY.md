# Privacy and data boundaries

## The one-line principle

**Specs are for sharing; themes and data are not.** This repository contains build method only. Nobody's theme assets, personal data, reminder content, or account information is distributed with the spec.

## What never goes in the repository

Never commit the following to a public repository (including your own derivative):

- Theme wallpapers, icons, or other asset files (especially third-party copyrighted material such as game artwork or film stills)
- Real health data (sleep, heart rate, steps, workouts)
- Real reminder/notification content (schedules, account expirations, username-claim plans, etc.)
- Real market watchlists or holdings
- Real files from the file cabinet, or note contents
- Email addresses, domains, account names, credentials, keys, subscription links
- Screenshots revealing any of the above (redact first, or re-shoot with the neutral theme + example data)

## Example data

Everything in `examples/mock-data.json` is fictional and exists only to demonstrate interface shapes. When building your own desktop, replace it with your real data — but don't commit the replaced file back to a public repository.

## Where private themes belong

Keep private themes in your own space or a private repository. Don't put them in a public repository and rely on `.gitignore` to hide them — commit history, forks, and caches can all leak them. Rewriting a public spec from a blank repository is far safer than exporting a private space and deleting things.

## Before publishing

Before publishing a derivative repository, go through `docs/release-checklist.md` item by item: git history, image metadata (EXIF), hidden files, hard-coded URLs and credentials, and whether example data is truly fictional.
