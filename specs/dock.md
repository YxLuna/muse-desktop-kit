# Dock Magnification Interaction

Target feel: identical to the macOS Dock — the icon under the pointer is largest, immediate neighbors grow modestly and get pushed aside, anything farther doesn't move, and the whole row forms a smooth "hill".

## Core principle: magnify in real layout space

When an icon magnifies, change its actual width and height (layout size). Neighbors are naturally pushed aside and the Dock shelf widens in sync while staying centered.

Never use `transform: scale` for this: transforms don't occupy layout space, so the magnified icon overlaps its neighbors and the shelf doesn't grow — visually it looks like "the other icons are floating up for no reason".

## Falloff formula

For each icon, let `x` be the pointer's horizontal position and `c` the icon's center (**measured at its un-magnified layout position**, so centers don't drift as icons grow and cause jitter):

```
d = |x - c|
R = influence radius ≈ 105px (about 2 icon widths + gaps)
t = d >= R ? 0 : cos(d / R * π/2)        // cosine bell, 0..1
size = base * (1 + 0.6 * t)              // base=54px → peak ≈ 86px
```

- The influence radius sets the hill's width: too wide and distant icons grow even when the pointer is clearly parked on one icon; too narrow and the hill gets steep. Around 105px, only immediate neighbors respond noticeably.
- A peak factor around 1.6 is restrained but clear. For more drama you can go to 1.8, but the shelf widens proportionally — make sure it doesn't overflow the screen.

## Smooth following

Don't write target sizes straight into styles with a CSS transition chasing them. Use requestAnimationFrame + linear interpolation (lerp):

```
current += (target - current) * 0.2   // per frame
```

When the pointer leaves the Dock, every target returns to base and lerps back the same way. Align icon bottoms (`align-items: flex-end`) so icons grow upward and the baseline stays stable.

## Supporting behaviors

- **Name label**: on hover/focus, a small frosted-glass tag with the app name floats above the icon, follows its position, and doesn't cover the pointer.
- **Click bounce**: on click the icon hops up and lands (translateY keyframes, ~600ms), stopping when the app finishes launching or its window appears. Clicking an already-open app focuses/restores its window instead of bouncing again.
- **Running indicator**: a small dot under open apps; apps playing in the background get a music-note marker (see `specs/windows.md`).
- **Keyboard**: Tab-focusing an icon magnifies it at `t=1` and shows its label; Enter opens it.
- **Touch and reduced motion**: with `(hover: none)` or `prefers-reduced-motion: reduce`, no magnification; icons stay fixed size.
- **Phones**: the Dock stretches full width, icons scale down proportionally to fit all apps, no magnification.

## Acceptance

Pointer parked on the middle icon: that icon ≈86px, immediate neighbors ≈66px, the rest 54px; shelf widened, baselines aligned, no overlap. Moving the pointer sideways, the hill follows smoothly without jitter; leaving restores everything.
