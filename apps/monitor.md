# System Monitor

## What it shows

- File cabinet usage: total quota, used, and a distribution bar by type (images/videos/audio/documents/other).
- Browser-measured metrics: frame rate (measured via requestAnimationFrame), JS heap (`performance.memory`; show "—" if unsupported), battery (`navigator.getBattery`; "—" if unsupported), network type (`navigator.connection`).
- App state: number of open windows, background playback status.

## Principle: never invent numbers

Metrics you can't measure show "—". Don't pass off random numbers or estimates as system data. A web environment can't read true CPU/memory usage, so label these honestly as browser-side metrics.
