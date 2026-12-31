# File Cabinet

A file manager backed by real storage — the desktop's data hub.

## Feature list

- Category sidebar: Home, My uploads, Images, Videos, Audio, Documents, Recent, Trash, each with a count; capacity overview (used/quota).
- Grid/list dual views, search, sort by date/name/size.
- Upload: drag onto the window or the left half of the desktop, or click the upload button; chunked upload with progress; per-file limit stated clearly (per measured platform limits).
- Preview: images, videos, audio, PDFs, and text inline; left/right arrows step through files of the same kind; download button (browser-native download).
- Operations: download, copy, rename, move to folder, new folder, delete (to trash), restore/permanently delete from trash, ZIP export (whole cabinet or selection).
- Dragging an image to the right half of the desktop sets it as the wallpaper directly.

## Audio playback (required reading)

High-bitrate lossless audio stutters when streamed progressively. Implement the "low-bitrate playback copy" approach from `specs/storage.md`: transcode a 160 kbps Opus smooth copy locally at upload, play the smooth copy by default with switching to the original, let existing files generate a smooth copy, and offer direct local-file playback as a fallback. Playback continues in the background when the window is minimized (see `specs/windows.md`).

## Phone adaptation

Categories wrap instead of horizontal scrolling; the toolbar collapses to two rows; the upload button sits top-right; rename/delete/select buttons stay visible for touch.
