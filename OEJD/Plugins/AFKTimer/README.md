# CockpitTimer

A lightweight EuroScope plugin for VATSIM controllers that floats **on top of TopSky** to track pilots who request time away from the cockpit.

No more sticky notes, phone timers, or losing track of who stepped away during busy traffic—select an aircraft, pick a time (or type `AFK` in its scratchpad), and get a clear alert the moment time is up.

## Features

* **Floats on top of TopSky:** Compact dark ATC overlay positioned above TopSky radar views, tags, and lists without modifying your sector file.

* **5-option `Set Time v` dropdown:** Four customizable presets (`1 min`, `2 mins`, `5 mins`, `10 mins` by default) plus **Manual input...** (accepts minutes like `7` or `2.5` up to 180 minutes, or `CALLSIGN MINUTES` like `BAW123 7`).

* **Automatic aircraft targeting:** Automatically reads your currently selected aircraft (ASEL), or assigns `PILOT 1`, `PILOT 2`, etc. when none is selected.

* **Scratchpad and tag watch:** Typing `AFK`, `BRB`, or `OFF` on a tag automatically queues that aircraft on the panel with a `SET v` button—or starts the timer immediately if you include minutes (such as `AFK5` or `AFK 5`).

* **Soonest-first priority sorting:** Unacknowledged expired timers stay pinned at the top, followed by acknowledged expired rows, waiting (`SET v`) entries, and active countdowns ordered by shortest time remaining.

* **Color-coded live countdowns:** Green while comfortably active, amber during the final 60 seconds, blue (`SET v`) while awaiting a duration, and flashing red (`+MM:SS` counting overdue time upward) once expired.

* **Three-way expiration alert:**

  * Flashing red `! COCKPIT TIME EXPIRED !` banner, border, and row.

  * Custom `chime.wav` alert sound (falls back to the default Windows alert beep if removed), with an optional repeat reminder every 30 seconds until acknowledged.

  * Urgent flashing EuroScope message alert displaying the UTC expiry time (`HHMMZ`).

* **One-click `.wallop` summary copy:** Press `CPY` on any expired row to copy a ready-to-use timestamped note (e.g., `BAW123 AFK 5m, expired 1325Z, overdue +02:15`) straight to your clipboard.

* **Collapsible and auto-showing:** Fold the window into a slim header bar with `-`, hide it completely with `.afk hide`, and let it pop back up automatically whenever a timer expires.

* **Auto-clear on disconnect:** Removes a pilot's timer automatically if they disconnect from VATSIM, notifying you in EuroScope if their timer was already expired.

* **Per-ASR saved layout:** Drag the panel anywhere on your scope; its position, collapsed/hidden state, and mute preference save per ASR file.

* **Optional radar tag and list integration:** Includes both a color-coded tag item and a popup menu function if you prefer controlling timers straight from your radar tags.

## Installation

1. Go to the **Releases** page and download the latest `CockpitTimer-v2.0.0-Win32.zip`.

2. Extract all files into your EuroScope plugins folder—keep `CockpitTimer.dll`, `chime.wav`, and `CockpitTimer.ini` in the **same folder**.

3. Open EuroScope and go to **OTHER SET → Plug-ins...**

4. Click **Load** and select `CockpitTimer.dll`.

5. Click **CockpitTimer** in the plugins list and move **`Standard ES radar screen`** into **Allowed to draw on types**.

6. Make sure **CockpitTimer** is loaded **after `TopSky.dll`** so it renders above TopSky windows.

7. Save your profile via **OTHER SET → Save profile**.

## How to Use

* **Start a timer from the panel:** Select an aircraft on radar (ASEL), click **Set Time v**, and pick `1 min`, `2 mins`, `5 mins`, `10 mins`, or **Manual input...**

* **Move the panel:** Drag the `COCKPIT OFF TIMER` header bar anywhere on the screen.

* **Mute or unmute audio:** Click **`SND`** / **`MUTE`** in the header bar.

* **Collapse or expand:** Click **`-`** / **`+`** in the top-right corner of the header bar. When collapsed, the title bar shows the active timer count and flashes red if any timer expires.

| Row interaction | What it does | 
| ----- | ----- | 
| Left-click a **running** row (or `X`) | Removes the timer immediately | 
| Left-click a **waiting (`SET v`)** row | Opens manual time input for that callsign | 
| Left-click an **expired** row (1st click) | Acknowledges the alert (stops flashing and repeat chime) | 
| Left-click an **expired** row (2nd click) | Removes the row | 
| Click **`CPY`** on an expired row | Copies the callsign, duration, UTC expiry, and overdue time | 
| Right-click **any** row | Opens quick menu: `+1 min`, `+2 mins`, `+5 mins`, `Manual input...`, `Copy .wallop note`, `Remove` | 

## Tag / Scratchpad Watch

CockpitTimer monitors EuroScope's scratchpad (`OP-TEXT2` in TopSky) automatically:

| What you type on the tag | Result in CockpitTimer | 
| ----- | ----- | 
| `AFK` | Adds the callsign with a blue **`SET v`** button so you can set the time manually | 
| `AFK5` or `AFK 5` | Starts a 5-minute countdown immediately | 
| `AFK FOOD` or `AFK 5 WC` | Shows the short note in brackets next to the callsign | 
| Clear the scratchpad | Automatically removes the tag-added entry (configurable) | 

Default trigger keywords are `AFK`, `BRB`, and `OFF` (case-insensitive).

## Commands

Type these directly in EuroScope's command line:

| Command | Action | 
| ----- | ----- | 
| `.afk <minutes>` | Start a timer for the currently selected aircraft (ASEL); decimals like `2.5` are supported | 
| `.afk <CALLSIGN> <minutes>` | Start or replace a timer for a specific callsign (e.g., `.afk BAW123 7`) | 
| `.afk clear <CALLSIGN>` | Remove a specific aircraft's timer | 
| `.afk clearall` | Remove all active, waiting, and expired timers | 
| `.afk hide` | Hide the floating overlay (it reappears automatically if a timer expires) | 
| `.afk show` | Show the floating overlay | 
| `.afk reload` | Reload changes from `CockpitTimer.ini` without restarting EuroScope | 

## Customization

### Settings (`CockpitTimer.ini`)

Open `CockpitTimer.ini` in Notepad (keep it in the same folder as `CockpitTimer.dll`), edit any value, save, and run `.afk reload` inside EuroScope:

| Setting | Default | Description | 
| ----- | ----- | ----- | 
| `Preset1` – `Preset4` | `1`, `2`, `5`, `10` | Dropdown menu preset durations in minutes (`1`–`180`) | 
| `AmberWarningSeconds` | `60` | Seconds remaining when timer text turns amber (`5`–`600`) | 
| `AutoClearOnDisconnect` | `1` | Remove timer automatically when a pilot disconnects (`1` = on, `0` = off) | 
| `RepeatChimeSeconds` | `30` | Repeat alert sound every N seconds until acknowledged (`0` = play once) | 
| `WatchScratchpad` | `1` | Watch the EuroScope scratchpad / TopSky `OP-TEXT2` (`1` = on, `0` = off) | 
| `WatchAnnotationIndex` | `-1` | Optional flight strip annotation box to watch (`0`–`8`, or `-1` to disable) | 
| `WatchAnyText` | `0` | Set to `1` to queue **any** text entered in the watched field with a `SET v` button | 
| `Keywords` | `AFK,BRB,OFF` | Comma-separated trigger keywords (used when `WatchAnyText=0`) | 
| `AutoClearOnScratchpadClear` | `1` | Remove tag-queued rows when the scratchpad is cleared (`1` = on, `0` = off) | 

### Custom Alert Sound

Replace **`chime.wav`** in the same folder as `CockpitTimer.dll` with any uncompressed **PCM `.wav`** file (renamed `.mp3` files will not play). Delete `chime.wav` to use Windows' default exclamation chime instead.

## Optional Radar Tag Integration

In EuroScope's **Tag Editor**, you can optionally add:

* **Tag item:** `Cockpit Off Timer` — shows `AFK MM:SS`, `AFK SET`, or overdue `AFK +MM:SS` in matching colors.

* **Tag function:** `Set Cockpit Off Timer` — opens a popup menu with your four presets, **Manual input...**, and **Clear timer**.

## Troubleshooting

* **Panel isn't visible:** Open **OTHER SET → Plug-ins...**, verify `CockpitTimer` has `Standard ES radar screen` under **Allowed to draw on types**, ensure it sits below `TopSky.dll`, and try typing `.afk show`.

* **No sound when a timer expires:** Check that the header toggle shows **`SND`** (not `MUTE`) and verify `chime.wav` is an uncompressed PCM `.wav` file placed in the same folder as `CockpitTimer.dll`.

* **Typing `AFK` on a tag doesn't appear in the panel:** Make sure you are editing EuroScope's standard scratchpad (`OP-TEXT2` in TopSky) rather than a TopSky-only local label field, and check that `WatchScratchpad=1` is set in `CockpitTimer.ini`.

## Credits & License

* Created by **Agamjeet Gulati** for the VATSIM ATC community.

* Released under the **MIT License**.

* Designed for EuroScope (by Gergely Csernák).