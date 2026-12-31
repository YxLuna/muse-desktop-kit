# Acceptance Checklist

Check item by item at each build stage and before delivery (once on desktop, once on phone):

## Desktop and Dock

- [ ] Menu-bar frosted glass, clock refreshing every minute, bell badge correct
- [ ] Dock pointer parked on the middle icon: that icon ≈86px, immediate neighbors ≈66px, the rest 54px; shelf widened, baselines aligned, no overlap
- [ ] Dock hill follows horizontal movement smoothly without jitter and restores on leave; name labels, click bounce, Tab-focus magnification all work
- [ ] No Dock magnification on touch / reduced motion

## Windows

- [ ] New windows open centered, multiple windows cascade slightly, none pushed bottom-right or off-screen
- [ ] Dragging clamped, focus raises, menu-bar app name follows
- [ ] Minimize animation shows no banding; audio keeps playing in the background after minimize, Dock shows the marker, clicking the icon restores
- [ ] Closing a window stops playback; dragged positions are remembered

## Data and apps

- [ ] File upload (chunked progress), download, preview, rename, move, trash, ZIP export genuinely work
- [ ] Large audio plays the smooth copy without stutter by default, can switch to the original, downloads the original
- [ ] Notifications: complete / mark read / delete / add your own all work; "send to assistant" copy states platform limits honestly
- [ ] Notes autosave (code mode toggles); terminal `help` explains the simulation boundary; `ls -l`/`cd`/`grep`/`tree`/`df -h`/`free -h`/`status` work with GNU-style errors; monitor invents no numbers
- [ ] Monitor: ring gauges and CPU trend use real sampled values (3s points), sampling pauses when minimized/hidden, unmeasurable items show "—"
- [ ] Quota is real everywhere (status card, widget, cabinet, monitor, `df`): limit = cabinet used + disk available, no invented round-number quota; over-limit upload refusal states real remaining bytes
- [ ] Menu-bar items toggle in Settings; custom status text + countdown slot appears only when filled
- [ ] Widgets default to one right-aligned column; "back to right-hand column" resets positions immediately
- [ ] Markets: crypto symbols (BTC/ETH/SOL) can be added; missing quotes show "no data", never invented prices
- [ ] Gallery: grid, large preview with ←/→, set-as-wallpaper keeps the cabinet original
- [ ] Editor: tabs, dirty dots, highlighting, Vim `:w`/`:q`/`:wq`, conflict-safe save refuses silent overwrite
- [ ] Finder: Recent view, multi-select batch move/delete/ZIP, Markdown rendered preview, ZIP contents preview
- [ ] Settings: font size, animations toggle, editor/terminal options apply immediately; audit log lists writes and refusals
- [ ] Switches: knob centered with uniform 2px inset (watch the global `button { min-height }` trap, see `specs/settings.md`); accent swatches are perfect circles
- [ ] Refresh restores open windows and layout; no audio auto-plays after reload
- [ ] Health dual-theme switching and persistence; chart hover follows and sliding still switches points after a click; sleep-score components expand
- [ ] Daily facts: new issue generates on schedule, past issues browsable, source links real

## Phone

- [ ] Home-screen layout with no horizontal overflow, full-width status card, Dock stretched full width
- [ ] Near-full-screen windows, traffic-light touch targets large enough, hover buttons always visible
- [ ] Categories wrap instead of horizontal scrolling

## Privacy

- [ ] Example data removed or clearly labeled fictional
- [ ] No third-party theme assets or personal data
