# Data Persistence

## Storage adapter interface

Desktop code never couples directly to a specific platform's storage; it goes through one adapter layer:

```
files:         list / upload(chunked) / download / rename / move / trash / restore / purge
settings:      get / set (theme, wallpaper, window positions, Dock order, ...)
notifications: list / add / complete / markRead / remove
notes:         list / create / update(autosave) / remove
cache:         get / set with TTL (markets, etc.)
audit:         append / list recent (file writes and refusals; see specs/settings.md)
```

Verify platform capabilities at build time (disk size, per-file limit, chunked upload support, scheduled jobs) and display real numbers in the UI — never hard-code marketing figures.

## Real quota: measure the disk, don't invent a limit

Do **not** label the file cabinet with a round invented quota when the actual disk is far smaller — users will trust the label and hit a wall the UI never warned about. Instead:

- Measure the real disk (`statfs` on the workspace filesystem): total and currently available bytes.
- **File-cabinet limit = bytes already used by the cabinet + disk space currently available.** It moves as the disk fills or frees up; recompute it on every read and every upload validation, and label it honestly in the UI ("real limit", with the source noted).
- Enforce uploads (including wallpapers and smooth-playback copies), copies, and editor saves against the real remaining space; refusal messages state the actual remaining bytes.
- Use one consistent figure everywhere: status card, storage widget, file-cabinet capacity overview, system monitor quota line, terminal `df`, settings storage details.
- If an environment can't report disk space, say so plainly ("real limit unavailable in this environment") rather than falling back to an invented number.
- The per-file upload limit (e.g. 256 MiB) is separate and stays as measured from the platform.

## File storage essentials

- Upload in chunks with progress; state the per-file limit clearly in the UI and fail with an explicit error over the limit, never silently.
- Download through the browser's native download channel. Never fetch a whole file into memory and re-save it — on some hosting environments that route doesn't work at all (progress stuck at 0%, then failure), and large files blow up memory.
- Preview media with native `audio`/`video` elements loading the media URL. Preloading is only an aid; browser buffer limits mean whole-track pre-caching is unreliable.

## Smooth playback for large audio (important lesson)

High-bitrate lossless audio (e.g. a 41 MiB FLAC, 3:48, averaging ~1.5 Mbps) streamed progressively will inevitably stutter: platform media throughput can't keep up with the bitrate, and any network wobble drains the buffer. A "wait for the pre-cache progress bar to fill" approach doesn't fix it either — browsers won't pre-buffer the whole track.

The fix: a **low-bitrate playback copy**.

- When a large audio file is uploaded, transcode a ~160 kbps Opus copy locally in the browser (roughly 9× smaller) and store it alongside the original.
- Play the smooth copy by default, with one-click switching back to the original; downloads are always the original.
- For existing large files, offer "Generate smooth-playback copy": the user picks the local original once, it's transcoded locally, and only the copy is uploaded — the original is not re-uploaded.
- Reference transcode chain: `decodeAudioData` → WebCodecs Opus encode → mux into WebM. Self-check playback before saving; don't store a copy whose muxing is invalid.
- Also offer "Pick a local file to play directly" as an instant fallback (local file, zero network).

## Data isolation and backup

- User data lives only in the user's own space; the spec repository's example data (`examples/mock-data.json`) is never mixed with real data.
- Deletion goes through the trash (soft delete + restore + permanent delete), never direct physical deletion.
- Provide export (text/ZIP download) for important data such as notes and reminders.
