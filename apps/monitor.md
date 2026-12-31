# System Monitor

A live sampling panel for the machine the desktop actually runs on — real numbers, labeled by source, never invented.

## Server-side real sampling

Where the platform allows a privileged/server action, sample the host directly:

- **CPU**: read kernel counters (e.g. `/proc/stat`) twice and diff them for a true usage percentage; also report core count and load average.
- **Memory**: total and available from `/proc/meminfo` (or equivalent).
- **Disk**: `statfs` on the workspace filesystem — total, used, available.
- **Uptime**: host uptime where exposed.

Keep sampling lightweight: a small dedicated contract (separate from heavier actions) so opening the desktop or validating an upload never waits on CPU sampling. Cache briefly server-side if needed.

## Interface

- Header: live-sampling indicator dot, last-updated time, sampling interval note, and a "Sample now" button.
- Three ring gauges: **CPU** (usage %, with "N cores · load X" underneath), **Memory available** (%, with "X available / Y total"), **Disk** (used %, with "X / Y").
- **CPU trend chart**: one sample every ~3 seconds while the window is open; peak and average for the sampling window, sample count, time axis, hover to read individual values. Chart interaction rule applies: click-select must not lock out hover (`selected = hover ?? pinned`).
- **Disk breakdown bar**: segmented bar of file-cabinet files / other disk usage / available, each with size and percentage; plus the file-cabinet quota line (used / real limit, file count, trash count — see `specs/storage.md` for the real-quota rule).
- **Storage by type**: distribution bar and counts for images / videos / audio / documents / other inside the file cabinet.
- Browser-measured extras, labeled as such: render frame rate (requestAnimationFrame), JS heap (`performance.memory`), battery (`navigator.getBattery`), network type (`navigator.connection`), monitor-open duration, open-window count, background playback status.

## Sampling discipline

- Sample only while the monitor window is open and visible. Pause automatically when the window is minimized or the tab is hidden; resume on restore. Closed, the desktop costs no CPU.
- A desktop storage widget (see `specs/desktop.md`) shows the headline number without opening the monitor.

## Principle: never invent numbers

Anything the environment can't measure shows "—" with a plain note ("not provided by this environment"), never a random number, estimate, or marketing figure dressed up as system data. Every figure should be traceable to its source: host kernel counters, `statfs`, or a named browser API.
