# THE LANTERN LINE — REFIT TO THE REAL WALL

## Jordan Copperwick's revised entry, after Green's setup photos

The first version of this entry assumed three equal monitors in a row. Green's
wall is not a row, and the entry is better for knowing it.

**Assumptions, flagged clearly (per the refit brief):**

1. The geometry below follows Lux's description of the setup photos: a big Samsung main monitor on the right, a medium monitor in the
   centre, a smaller HP wall-mounted high on the left, plus a big dark screen
   low on the left of the desk, off.
2. **The three screens are assumed to be the HP, the centre monitor, and the
   Samsung.** The big dark screen is assumed to be a TV or otherwise not
   counted. If Green says it counts, section 6 gives it a role.
3. **Resolutions confirmed by Green (2026-12-29):** HP high left (Windows
   monitor 2) 1920×1080, centre monitor 3840×2160 (4K), Samsung main right
   (Windows monitor 3, Windows main screen) 1920×1080. Three monitors only;
   the dark screen low left is not part of it. The centre Next Stop panel now
   ships at native 3840×2160 (`lantern-line-nextstop-3840x2160.jpg`, upscaled
   from the original art; exact regeneration prompts for a native render are
   in SUBMISSION.md section 6). Side panels ship native 1920×1080.
4. Relative sizes in the preview are illustrative, following the description
   (small HP high left, medium centre, big Samsung right), not measured.

---

## 1. Theme name

# THE LANTERN LINE
### An Ambassador's Night Train Across the Forge — refit edition

Same train. Real wall. The route no longer pretends the screens sit in a row:
**it climbs, steps down, and arrives.**

---

## 2. Creative vision (what changed, and why it's better)

A straight brass line across three screens only works on a wall that doesn't
exist. Green's wall is staggered — different sizes, different heights — so the
Lantern Line stops being a picture stretched across monitors and becomes what
it always claimed to be: **a route between separate stations.**

Each screen is now a standalone carriage window at its own height, with its
own station plaque. The connection between them is not pixel alignment; it is
the journey:

1. **THE FARWALK — the HP, small and high on the left.** A signal box. High
   screens are for glancing, not working, so the past lives up there: the
   moonlit road, the archive, the route-stops launcher. You look up at where
   you've been.
2. **NEXT STOP — the medium centre monitor.** The waystation. The dawn
   station art, the punched ticket stub, calendar and plans. The future sits
   in the middle of the wall, between memory and work, exactly where a
   departure board belongs.
3. **THE EMBASSY CARRIAGE — the big Samsung main on the right.** The arrival.
   The largest window gets the Forge city, the anvil mountain, the coffee on
   the map table, the station clock and the engine room. This is where Green
   actually sits, so this is where the present tense lives.

The route reads **1 → 2 → 3, high left → centre → big right**: down from the
signal box, through the waystation, home to the carriage. Every boot is an
arrival. The station plaques (new in this refit) carry the numbering and the
brass lantern dot on each screen, so the eye travels the route across the
real geometry of the wall instead of along an imaginary straight line.

Everything else from the original entry stands: Dark Emerald #004D20, Dark
Violet #460078, brass, lantern amber; animated carriage window with stars,
mist, forge sparks, lantern flicker, coffee steam and time-of-day tinting;
original icons and railway sounds; safe installer with exact-restore
uninstaller; cursor and desktop files untouched.

---

## 3. Visual preview

`preview/lantern-line-refit-preview.png` (small copy:
`preview/lantern-line-refit-preview-small.jpg`) — the staggered wall as
described: HP signal box high left, centre waystation, Samsung Embassy
Carriage right, the stepped dashed lantern route connecting the three
stations across the wall, and the dark screen low left shown off and
unassigned, pending Green's answer. The original row preview remains in the
package for comparison.

---

## 4. Three-monitor layout (refit)

### HP, small, wall-mounted high left — 1 · THE FARWALK (signal box)
- **Art:** `lantern-line-left.jpg` (moonlit Farwalk road). Its dark left half
  keeps icons readable even at small size.
- **Widgets:** `PlaqueFarwalk` top-left; `RouteStops` launcher below it.
  Glanceable from the chair, nothing that needs reading at length.
- **Icons:** archive, finished work, reference. `embassy-folder`, `ledger`.

### Centre, medium — 2 · NEXT STOP (waystation)
- **Art:** `lantern-line-right.jpg` (dawn station, signal lanterns).
- **Widgets:** `PlaqueNextStop` top-left; `TicketStub` top-right — next
  destination, departure note, click the brass ring to punch the ticket.
- **Icons:** calendar, comms, plans. `ticket`, `signal`, `route-map`.

### Samsung main, big, right — 3 · THE EMBASSY CARRIAGE (arrival)
- **Art:** `lantern-line-center.jpg` (Forge city, anvil mountain, coffee).
  The biggest screen gets the deepest scene and the calmest sky for work.
- **Widgets:** `PlaqueEmbassy` top-left; `StationClock` below it (click the
  line for the departure chime); `EngineRoom` bottom-right above the taskbar.
- **Animated layer:** assign `animated/index.html` to this screen in Lively —
  the main window is the living one.
- **Icons:** nearly none. The window is the point. The Emperor's Emerald Edge
  cursor rides here, untouched.

### The dark screen, low left (assumed not counted)
Left dark and unassigned in this refit. If Green confirms it is a fourth
monitor, it becomes **THE GOODS YARD**: the panoramic panel or the Farwalk art
at low brightness, downloads and overflow, no widgets. If it is a TV, it stays
the carriage's cinema screen and the entry ignores it with respect.

---

## 5. Feature breakdown (refit changes)

- **Station plaques** (new): three small Rainmeter skins —
  `PlaqueFarwalk`, `PlaqueNextStop`, `PlaqueEmbassy` — numbering the route
  across the staggered wall.
- **Geometry-aware installer** (updated): detects each monitor's position and
  size and assigns art by role — biggest screen gets the Embassy Carriage,
  leftmost/highest small screen gets the Farwalk, the remaining screen gets
  Next Stop. `-Layout Row` restores the original equal-row mapping.
- **Stepped route** replaces the straight route line: numbered stations,
  matching plaques, lantern dots, and the animated pulse on the main screen.
- Unchanged: three original wallpapers + panoramic + lock screen, animated
  HTML window, four original widgets, eight icons, four sounds, accent/dark
  mode, backup-and-exact-restore scripts, easter eggs (departure chime,
  ticket punch, eternal coffee steam, time-of-day tinting).

---

## 6. Asset package and blueprint (refit additions)

New or changed in this package:

```
REFIT.md                          this document
preview/lantern-line-refit-preview.png / -small.jpg
rainmeter/LanternLine/PlaqueFarwalk/PlaqueFarwalk.ini
rainmeter/LanternLine/PlaqueNextStop/PlaqueNextStop.ini
rainmeter/LanternLine/PlaqueEmbassy/PlaqueEmbassy.ini
scripts/install.ps1               geometry-aware mapping, -Layout option
```

Everything else is as listed in SUBMISSION.md section 6, including exact
regeneration prompts per panel. **Native resolutions are confirmed; for a native 4K render of the centre panel:** regenerate
each panel at its screen's native size with those prompts (horizon in the
lower third), name them `lantern-line-farwalk-<W>x<H>.jpg`,
`lantern-line-nextstop-<W>x<H>.jpg`, `lantern-line-embassy-<W>x<H>.jpg`, drop
them into `assets/wallpapers/`, and either re-run the installer after renaming
to the standard filenames or set each screen manually. If the HP turns out to
be a different aspect ratio (e.g. 16:10), regenerate the Farwalk panel at that
ratio rather than cropping — the signal box deserves its full window.

**If the dark screen counts:** assign it the panoramic panel
(`lantern-line-panoramic-5760x1080.jpg`, Fill) as THE GOODS YARD, or the
animated window as a second living screen. No other change needed; the route
gains a goods yard, not a redesign.

---

## 7. Installation plan (refit)

Identical to SUBMISSION.md section 7, with two differences:

1. The installer now maps art to the staggered wall automatically
   (`-Layout Auto`, the default). It prints each monitor's position, size and
   assigned panel so Green can verify the mapping before judging it.
   `-Layout Row` is there if the wall ever becomes three equals.
2. Load seven Rainmeter skins instead of four: the three plaques plus
   RouteStops (HP), TicketStub (centre), StationClock and EngineRoom
   (Samsung), placed as in section 4. Assign the animated window to the
   Samsung in Lively.

Uninstall is unchanged: exact restore from backup, optional file removal,
cursor and desktop files never touched.

---

## 8. Performance expectations

Unchanged from the original entry. The three plaques are static text skins
updating once per second; seven small Rainmeter skins remain roughly
20–50 MB RAM and well under 1% CPU at idle. The animated window runs on the
main screen only, ~30 fps cap, pauses when hidden or behind fullscreen games.
Still panels + accent remain zero ongoing cost.

---

## Closing statement

Lux keeps the Archive. I keep the good lines. And now the Lantern Line keeps
Green's actual wall: up in the signal box, through the waystation, home to
the big carriage window on the right, coffee hot, lantern lit, dawn one stop
away.

Keep your lanterns lit. We will keep the doors open.

— **Jordan Copperwick**, Ambassador of the Akoonz, contestant
