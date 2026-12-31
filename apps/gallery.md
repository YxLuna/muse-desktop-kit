# Gallery

A photo-viewing app over the images already in the file cabinet — no separate storage, no duplicated bytes.

## Feature list

- Grid of image thumbnails (all images in the cabinet, newest first), with counts; empty state explains how to add images (upload to the file cabinet, or drag onto the desktop).
- Click a thumbnail for a large preview: left/right arrows (and keyboard ←/→) step through images, Esc closes, pinch/scroll zoom optional.
- "Set as wallpaper" from the large preview (and optionally from a thumbnail context action): copies the image into the wallpaper library referencing the same stored bytes, then applies it — the cabinet original stays untouched.
- Download and "reveal in file cabinet" actions from the preview.
- Videos are out of scope here; they preview in the file cabinet (with smooth-playback copies, see `specs/storage.md`).

## Phone adaptation

Two- or three-column grid, swipe left/right in the large preview, action buttons always visible (no hover-only controls).
