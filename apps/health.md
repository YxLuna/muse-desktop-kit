# Health App

Health data as an app window inside the desktop: last night's sleep, today's activity, trend charts, periodic analysis.

## Day/night dual themes

- Two complete visuals: a day version (light morning look: pale background, solid cards, morning-briefing layout) and a night version (dark night-sky look: deep background, glass cards, sleep as the visual lead).
- Switch automatically by time of day by default (06:00–18:00 day), with manual switching persisted and taking precedence.
- Identical content and data in both; only the presentation changes. The icon switches with the theme.
- Design method: prototype both versions with identical content first, compare, then connect real data to the chosen or mixed design.

## Content structure

- Last night's sleep card: total duration, sleep score (below), stage bar (deep/core/REM/awake minutes).
- Today's activity card: steps, resting heart rate, HRV, active energy.
- Latest analysis summary + expandable analysis history.
- Last 7/30 days toggle with averages; trend charts (steps / resting heart rate / HRV / sleep composition / active energy).
- Recent workouts and recent nights lists.

## Data-detail interactions (key)

- Chart data points: hovering shows date + value + comparison against the average/baseline. **After clicking to select, moving the mouse must still switch data points** — the selection must not lock out hover: `selected = hover ?? pinned`, updated together on pointer movement. Leaving the chart keeps the last day viewed. Touch taps switch points; arrow keys work too.
- Clicking the sleep score expands its components: each component's score, weight, and raw value (efficiency, deep+REM share, duration, schedule regularity).
- Activity metrics open to last-7/30-day details with per-day values; workout and night entries open to single-record details.

## Sleep score methodology

Use a public formula and label it; never use a synced score field of unknown provenance. For example: "Efficiency 30% + restorative sleep (deep+REM share, full marks at 40%) 30% + duration adequacy (total sleep / 8 hours) 25% + schedule regularity (standard deviation of bedtime over the last 7 nights) 15%", with expandable components. A high score only means deep sleep, not enough sleep — call out any duration shortfall separately.

## Data ingestion and migration

- The data source is the user's own health data (pulled via the platform sync interface, last ~35 days, stored locally), synced daily on a schedule with periodic analysis generation.
- Folding in an existing standalone health space: port interface, actions, and data tables wholesale. Repoint scheduled jobs to the desktop and **verify with parallel running** (one successful new sync, one new analysis generated) before stopping the old jobs; keep the old space as a fallback so data never gaps.
- De-duplicate same-night records in display (by date + start/end time); keep the raw rows, don't delete them.
- Health data is highly private: examples are always fictional, and real data never enters a public repository.
