# Operator guide

This guide is for the people who use Prism Monitoring every day: dispatch
operators and commissioning engineers. It covers the window, the pages and the
actions that do not require editing TOML by hand.

![English presets dashboard](screenshot-en.png)

## Starting and stopping

- A delivery is started with `prism-monitoring.exe` (Windows) or
  `prism-monitoring` (Linux/macOS). It looks for `config/monitoring.toml` next
  to the binary and opens the **Presets** page when presets exist, otherwise
  **Trends**.
- Several deployments can run on one PC; each one is isolated by its executable
  directory.
- Closing the window **hides** the recorder: history keeps being written and the
  process stays alive. Use **Exit** in the header (or `--quit`) to stop it.
- `--show` brings a hidden window back; launching the binary again does the same
  when an instance is already running.

## Window overview

- **Header** — page tabs, pause, language (`RU`/`EN`), theme editor, config
  editor, fullscreen and exit. On narrow windows the page tabs collapse into a
  page picker and secondary buttons are hidden.
- **Left panel** — tag search, `Select visible` / `Reset`, and tag groups with
  live values. The check mark selects a tag for the charts; a muted
  `history off` marker means `record = false` for that tag.
- **Central area** — the active page.
- **Status bar** — source endpoint, recording state, link state, database size,
  point/alarm counts and the last poll time.

## Selecting tags

1. Type part of a tag name or id in the search field.
2. Tick the tags in the groups below.
3. **Select visible** adds every tag that matches the search; **Reset** clears
   the selection.

Trends, relationships and spectrum all use the same selection. Tags with
`record = false` stay visible but only their live values are shown; history
charts remain empty.

## Trends

![History period picker](screenshot-history-en.png)

- Pick a range: 5 minutes, 15 minutes, 1 hour, 6 hours, or open the history
  picker (`H`) for a day, a month or a year.
- **Space** pauses the sliding window; **Resume** continues live follow.
- **Normalize** maps different units to 0–100 % for comparison. A single tag is
  always shown with its real values.
- **Two Y axes** puts tags on separate scales. With more than one tag, every
  legend entry has **L** / **R** buttons: choose the scale for each tag
  independently. Clicking the tag name in the legend toggles the side. A side
  may contain any number of tags; its axis label and decimals are aggregated.
- Hover the chart to see a tooltip with every visible tag at the pointer time.
  Alarm markers show the time, priority, tag and message of a transition.
- Mouse wheel scrolls through time; `Alt` + wheel zooms time, `Shift` + wheel
  zooms values, dragging pans. **Reset zoom** (or double-click) restores the
  automatic view and live follow.
- The **Plot** legend below the chart shows the current value, min/max/average
  for the selected window, and the axis picker.

## Presets

**Presets** is the operator dashboard page. A preset is a named grid of one to
three columns with trend or X–Y charts. Presets live in
`config/presets.toml` (shipped) and `data/presets.toml` (user copy; created on
the first save).

- Switch presets with the **Preset** combo.
- The **Preset editor** changes the name, columns, chart titles, ranges,
  heights, normalization, dual axes, alarm markers, tag lists and line colors.
- A chart can be a **trend** (several tags on a time axis) or an **X–Y**
  relationship (joint distribution, optional regression line).
- If no presets exist, the utility generates an **Overview** automatically:
  one trend per tag group plus an X–Y chart.

## Alarms

The **Alarms** page combines the live state from the Control API with the
transition journal stored in the local database.

- The three cards show the number of active alarms, the number of journal
  entries in the selected range, and the last event time.
- Filter by search text, priority and **Active only**. The time chips select 1 h,
  24 h, 7 days or the whole journal.
- Click a row to open the detail panel with the full message and value.
- **Clear log** (right side of the filter row) deletes the **local** alarm
  history after confirmation. Active alarms from the SCADA stay visible, the
  Prism journal (`data/alarms.csv`) is never modified, and cleared transitions
  are not re-imported on the next start. Use this when handing the workstation
  to another shift; it does not acknowledge anything in the SCADA.

## Relationships and spectrum

- **Relationships** builds an X–Y plot of two tags, with Pearson correlation,
  slope and the mean Y/X ratio; points or a line can be selected.
- **Spectrum** computes an amplitude spectrum from history for the selected
  tags. The cards show the dominant frequency and amplitude; normalization helps
  compare signals with different units.

## Theme and language

- `RU` / `EN` in the header switches the interface language immediately and
  survives a config reload.
- **Theme** opens the palette editor: base dark/light scheme, background, panel,
  card, text, accent, alarm and chart colors. **Save** writes
  `data/theme.toml`; the file can be copied to another workstation.
- The light theme is an industrial gray scheme, not a white document theme.

## Fullscreen

- Press **F12** to toggle borderless fullscreen, or set `fullscreen = true` in
  `[app]` to start in it.
- In fullscreen the header shows **Windowed mode** next to **Exit**. Use it to
  leave fullscreen; **Exit** still closes the application.
- The same F12 handling is available in the reference AF-SCADA frontend; its
  **Exit** button remains the way to close the application in fullscreen.

## Small panels

Set the window size in `[app]`:

```toml
[app]
width      = 600
height     = 480
min_width  = 480
min_height = 360
fullscreen = true
```

The tag panel shrinks automatically, the page tabs become a page picker, and
the preset grid falls back to one column. For a 600×480 screen use 100 % Windows
display scaling; larger scaling leaves too few logical pixels.

## Hotkeys

| Action | Key |
|---|---|
| Trends / Relationships / Alarms / Presets | `1` / `2` / `3` / `4` |
| Spectrum | `F` |
| Pause / resume | `Space` |
| History period picker | `H` |
| Reload the config | `R` |
| Fullscreen | `F12` |
| Close a window or overlay | `Esc` |
| Scroll through time | mouse wheel |
| Zoom time / values | `Alt` / `Shift` + wheel |
| Reset zoom | **Reset zoom** or double-click |

## Background recorder

When the monitoring app is started by the SCADA with `--hidden`:

- no window is shown, but polling and history recording are already running;
- the SCADA "Graphs" button calls `--show` and brings the window up;
- closing the window hides it again and recording continues;
- `--quit` or **Exit** stops the process;
- closing the SCADA (in the reference integration where the frontend is the
  master application) stops the recorder together with the other managed
  applications.

The status bar in the window shows the source, the recording interval and the
link state, so the operator can see at a glance whether history is being
recorded.
