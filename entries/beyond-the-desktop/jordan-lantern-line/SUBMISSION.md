# THE GFG DESIGN CHALLENGE: BEYOND THE DESKTOP

> **REFIT EDITION:** Green's wall is staggered (HP high left, medium centre,
> big Samsung main right), not three equals in a row. Read **REFIT.md** first —
> it supersedes the layout, preview and installation mapping below. This
> document remains the full original submission and blueprint.

## Jordan Copperwick's entry

*"Don't make what you think I would ask for. Make something I never knew I wanted." — GRE3NZ89 / V3RDE*

Done, Green. You asked for a desktop. I built you a journey.

---

## 1. Theme name

# THE LANTERN LINE
### An Ambassador's Night Train Across the Forge

Tagline, printed on the ticket stub: **Keep your lanterns lit. We will keep the doors open.**

---

## 2. Creative vision

Every desktop theme anyone has ever made is a *room*. A wallpaper of a place, icons hung on the wall of it, widgets pretending to be furniture. Rooms are where you sit still.

The Lantern Line is not a room. **It is a train, and your three monitors are its carriage windows.**

You are not sitting at a desk in the Goblin Forge. You are travelling through it, at night, in the Ambassador's private carriage: emerald velvet, brass fittings, a map table, a coffee that never goes cold, and a lantern burning at the end of the car. Outside the glass, the whole of GFG rolls past — the Farwalk road behind you, the emerald-lit Forge city ahead under its anvil mountain, and a dawn station waiting at the end of the line.

The design has one idea, and everything obeys it:

- **Left monitor — where you have been.** The Farwalk: the moonlit road, waystones and lanterns receding into violet mountains. This is the past, so this is where your files, archive and ledger live.
- **Centre monitor — where you are.** The Embassy Carriage: the great arched window, the Forge city glowing emerald across the valley, the violet river, the tracks curving away below, your coffee steaming on the map table. This is the present, so this is where you work.
- **Right monitor — where you are going.** Next Stop: tracks converging on a lantern-lit station under a violet pre-dawn sky, signal lanterns burning emerald and violet. This is the future, so this is where your calendar, ticket and plans live.

Past, present, future — laid out left to right across your desk, exactly the way you already read a timeline. Nobody has to learn this desktop. They just have to look at it, and they understand where everything belongs.

The details keep the story going:

- A **brass route line** runs along the bottom of all three screens, with three station stops: FARWALK — EMBASSY CARRIAGE — NEXT STOP. Your taskbar becomes the platform edge. Pinned apps are stops on the line.
- Your **clock is a station clock**, your **calendar is a punched ticket stub**, your **system monitor is the engine room** (boiler pressure, coal store, signal wire), and your **launcher is a route map** with stops you click to travel.
- The carriage **knows what time it is**. Dawn, day, dusk and night each tint the animated layer differently, so turning the machine on at 2 a.m. feels different from turning it on at sunrise — which, for a night train, is exactly right.
- The **sounds are the railway**: a two-note departure chime when you log on, a soft anvil tap for notifications, a lantern glow for alerts, and a conductor's ticket punch when you click your ticket.
- And yes, there is **coffee**. Steam curls off the cup on the centre monitor, animated, forever. Some things are load-bearing.

Why this wins the room test: someone walks in and does not ask "nice wallpaper." They ask what operating system this is — because the three screens are not three pictures, they are one vehicle, and the person sitting at it is clearly *going somewhere*.

Palette, as specified and then some: Dark Emerald **#004D20** and Dark Violet **#460078** carry the night; brass **#C9A24B** and lantern amber **#FFBE5A** carry the light; cream **#F5EEDC** carries the words. Emerald is the Forge, violet is the road at night, brass is the carriage, amber is the lantern. Every colour has a job.

---

## 3. Visual preview

`preview/lantern-line-preview.png` — the full three-monitor triptych with the widget cards, route line and platform taskbar in place, exactly as it sits on the desk. A smaller copy, `preview/lantern-line-preview-small.jpg`, is included for quick sharing.

The three carriage windows, left to right: the Farwalk road under a violet moon; the Embassy Carriage looking out at the emerald Forge city beneath the anvil mountain, coffee on the map table, lantern at the frame's edge; and the Next Stop station at pre-dawn, signal lanterns lit, tracks running toward the light.

---

## 4. Three-monitor layout

Assumes three 1920×1080 monitors side by side (the package scales cleanly to other sizes — see the blueprint). Each panel is a real, separate wallpaper, set per-monitor by the installer, so bezels become carriage pillars instead of breaking a stretched image.

### Left — THE FARWALK (the past)
- **Wallpaper:** `lantern-line-left.jpg`. The carriage interior falls into deep emerald shadow on the left half — deliberate negative space, so desktop icons sit on darkness, not on scenery. The window and the moonlit road occupy the right.
- **Widget:** `RouteStops` launcher, top-left (x≈36, y≈36). Four stops on a vertical brass line: Files, Documents, Browser, Settings by default, all editable.
- **Icons:** archive, projects, downloads, anything finished or filed. The `embassy-folder.ico` and `ledger.ico` were drawn for this screen.
- **Meaning:** everything behind you, within reach, not in your face.

### Centre — THE EMBASSY CARRIAGE (the present)
- **Wallpaper:** `lantern-line-center.jpg`. The great window, the Forge city, the violet river. The upper half is calm night sky — windows and work sit there without fighting the art. Coffee and map table anchor the bottom edge, just above the taskbar, like a desk in front of a desk.
- **Widgets:** `StationClock` top-left (time, date, and the line *"Keep your lanterns lit. We will keep the doors open."* — click it for the departure chime). `EngineRoom` bottom-right above the taskbar (CPU as boiler pressure, memory as coal store, network as signal wire).
- **Icons:** keep this screen nearly empty. Two or three at most, top-right. The window is the point.
- **Taskbar:** dark emerald with the accent colour showing, centred icons like passengers on a platform. The Emperor's Emerald Edge cursor is untouched — it belongs in this carriage.

### Right — NEXT STOP (the future)
- **Wallpaper:** `lantern-line-right.jpg`. Pre-dawn violet, the station in the distance, tracks converging. The upper right is open sky for widgets.
- **Widget:** `TicketStub` top-right: NEXT STOP, your next destination and departure note (both editable in the skin), today's date in the punched stub, and a brass punch-ring you click to hear the conductor punch your ticket.
- **Icons:** calendar, comms, plans, anything with a date on it. `ticket.ico`, `signal.ico` and `route-map.ico` live here.
- **Meaning:** the light at the end of the line is a station, not an ending.

### Across all three
- The **route line**: a brass line with three stops runs along the bottom of the preview and, in the animated layer, a pulse of lantern light travels it end to end, forever departing, forever arriving.
- **Lock screen:** `lantern-line-lockscreen.jpg` (the centre panel) — you lock the carriage door, you look out of its window.
- **Panoramic alternative:** `lantern-line-panoramic-5760x1080.jpg` for anyone who prefers Windows "Span" mode over per-monitor panels.

---

## 5. Feature breakdown

1. **Three original carriage-window wallpapers** (1920×1080 each, generated for this entry), plus a 5760×1080 panoramic span and a lock-screen panel.
2. **Animated carriage window** (`animated/index.html`): twinkling stars, drifting mist, forge sparks rising over the city, a flickering lantern, curling coffee steam and a light pulse travelling the route line. Pure HTML/canvas, no libraries, no network. Runs in Lively Wallpaper (free) or any HTML wallpaper host. Capped at ~30 fps, pauses when hidden, honours reduced-motion.
3. **Time-reactive tinting:** dawn / day / dusk / night phases wash the animated layer in different light automatically.
4. **Four Rainmeter widgets** (Rainmeter is free): StationClock, TicketStub, EngineRoom system monitor, RouteStops launcher. All editable, all in-palette, Georgia-and-brass station typography.
5. **Eight original icons** in PNG and multi-size ICO: lantern, ticket, route-map, coffee, ledger, anvil, signal, embassy-folder.
6. **Four original system sounds**, synthesized for this entry: departure chime (logon), anvil tap (notification), lantern glow (alert), ticket punch (the easter egg). Optional; off unless you ask.
7. **Accent colour + dark mode** in Dark Emerald (or Dark Violet, your choice at install), so window frames, taskbar and Start menu join the carriage.
8. **Safe installer and uninstaller** (PowerShell, no admin): backs up your current wallpapers, accent, theme and sounds before touching anything; restores them exactly on uninstall; never touches your cursor or your desktop files.
9. **Easter eggs:**
   - Click the line under the station clock → the departure chime.
   - Click the brass ring on your ticket → the conductor punches it.
   - The coffee steam never stops. Neither does the route-line pulse.
   - At dawn hours the whole carriage warms toward the station light; at night it settles into emerald and violet. The train keeps its own timetable.
10. **Accessibility:** widgets use cream-on-dark text at readable sizes, the animated layer respects `prefers-reduced-motion` and `?still=1`, and every animated element is decorative — turn it all off and the still triptych loses nothing essential.

---

## 6. Asset package and creative blueprint

### What is in the package (all real, all included)

```
SUBMISSION.md                     this document
preview/
  lantern-line-preview.png        full triptych preview with widgets + taskbar
  lantern-line-preview-small.jpg  shareable small preview
assets/wallpapers/
  lantern-line-left.jpg           1920x1080  THE FARWALK
  lantern-line-center.jpg         1920x1080  THE EMBASSY CARRIAGE
  lantern-line-right.jpg          1920x1080  NEXT STOP
  lantern-line-panoramic-5760x1080.jpg   span-mode alternative
  lantern-line-lockscreen.jpg     lock screen panel
assets/icons/                     8 icons, .png + .ico (16-256px)
  lantern, ticket, route-map, coffee, ledger, anvil, signal, embassy-folder
assets/sounds/                    44.1kHz WAV, synthesized for this entry
  departure-chime.wav  anvil-tap.wav  lantern-glow.wav  ticket-punch.wav
rainmeter/LanternLine/
  StationClock/StationClock.ini
  TicketStub/TicketStub.ini
  EngineRoom/EngineRoom.ini
  RouteStops/RouteStops.ini
animated/
  index.html                      animated carriage window (Lively-ready)
  lantern-line-center.jpg         its background panel
scripts/
  install.ps1                     safe installer with backup
  uninstall.ps1                   exact restore, optional file removal
```

### Blueprint for anything beyond the package

**Higher-resolution panels (2560×1440 or 3840×2160 per monitor).** Regenerate each panel at the target size with these exact prompts (the ones used for the included art), keeping the horizon in the lower third so the three windows still align:

- *Left:* "Cinematic painterly desktop wallpaper, 16:9, LEFT panel of a three-monitor triptych, no text, no words, no logos. View from inside a luxurious travelling embassy night-train carriage looking out a tall arched brass-framed window at a moonlit fantasy road winding away behind through dark emerald pine forest, ancient waystones and small glowing lanterns marking the road, distant violet mountains, deep dark emerald green #004D20 and dark violet #460078 night palette with warm brass and amber lantern light, gentle mist, stars, subtle reflections in the window glass, dark calm negative space in the upper left and center-left for desktop icons, rich detailed digital painting, moody, elegant, not cartoonish, horizon line in the lower third."
- *Centre:* "Cinematic painterly desktop wallpaper, 16:9, CENTER panel of a three-monitor triptych, no text, no words, no logos. View from inside a luxurious travelling embassy night-train carriage: a tall arched brass-framed central window looking toward a distant glowing emerald forge-city and anvil-shaped mountain across a dark valley, a river of violet light winding toward it, railway tracks curving away below, deep dark emerald green #004D20 and dark violet #460078 night palette with warm brass and amber lantern light, a hanging lantern at the far right edge and the silhouette of a steaming coffee cup on a polished wooden map table along the very bottom edge, stars and gentle mist, dark calm negative space across the upper half and center for desktop icons and windows, rich detailed digital painting, moody, elegant, not cartoonish, horizon line in the lower third matching side panels."
- *Right:* "Cinematic painterly desktop wallpaper, 16:9, RIGHT panel of a three-monitor triptych, no text, no words, no logos. View from inside a luxurious travelling embassy night-train carriage looking out a tall arched brass-framed window toward the road ahead: a small elegant lantern-lit fantasy station platform in the far distance on the right, signal lanterns glowing emerald and violet, tracks and a winding road converging toward a violet pre-dawn horizon, dark emerald hills #004D20 and dark violet sky #460078 with warm brass and amber light, first hint of dawn, stars fading, gentle mist, dark calm negative space in the upper right and center-right for desktop widgets, rich detailed digital painting, moody, elegant, not cartoonish, horizon line in the lower third."

**Seasonal / time-of-day panel variants** (optional future stops): re-run the centre prompt with one phrase swapped — "first snow on the carriage roof, breath-fog on the glass" (winter), "emerald aurora over the anvil mountain" (deep night), "golden dawn flooding the carriage, lanterns dimming" (morning arrival). Same composition, same horizon, new season. File naming: `lantern-line-center-winter.jpg`, etc., dropped into `assets/wallpapers/` and picked by re-running the installer after renaming, or set manually per monitor.

**Animated side panels:** copy `animated/` twice, swap the background JPG for the left/right panel, and in `index.html` the lantern flicker and steam can be left as-is (they read as carriage light on any panel) or disabled with `?still=1` for a calm still. In Lively, assign each folder to its monitor.

**Taskbar, further:** the package uses native Windows dark mode + accent colour (zero cost, zero risk). If Green wants the platform edge glassier, TranslucentTB (free, Microsoft Store) with a dark emerald tint at ~70% opacity matches the carriage; it is optional and deliberately not required or installed by the scripts.

**Icon application:** right-click any shortcut or folder → Properties → Change Icon → browse to `assets/icons/*.ico`. Suggested assignments: Files/Archive → `embassy-folder`, notes/docs → `ledger`, browser/comms → `signal`, calendar/planner → `ticket`, maps/travel → `route-map`, games → `anvil`, anything Jordan-adjacent → `coffee`. The `lantern` is the master icon: use it for the Lantern Line folder itself.

**Sound direction:** departure chime = two bell notes (E5→B5) with a long tail, like a station bell across a platform; anvil tap = a bright struck-metal ping, short enough to never annoy; lantern glow = a soft three-note rise (C5–G5–C6), warm, low volume; ticket punch = two dry conductor's clicks. All synthesized, all under 2.5 seconds, all optional.

**Widget placement (1920×1080 panels):** RouteStops left panel (36,36); StationClock centre panel (36,36); EngineRoom centre panel bottom-right, ~48px above the taskbar; TicketStub right panel top-right, 36px from the right edge. Rainmeter remembers positions per skin once dragged.

**Typography:** Georgia for station signage (titles, clock, ticket), Segoe UI for working text. Both ship with Windows; nothing to install.

---

## 7. Installation plan

Everything is free, nothing needs admin rights, and every change can be undone exactly.

1. **Unzip** the package anywhere (Desktop is fine; it will copy itself to its home).
2. **Run the installer** from the package folder:
   ```
   powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1
   ```
   Options: `-Accent Violet` for the violet carriage instead of emerald, `-Accent None` to keep your current colours, `-ApplySounds` to board with the railway sounds, `-SkipRainmeter` to skip the widgets.
   The installer copies the package to `Documents\GFG\LanternLine`, backs up your current per-monitor wallpapers, accent colour, theme values and sound choices to `backup.json` (first run only — your originals are never overwritten), sets the three panels left-to-right, applies dark mode + accent, and copies the Rainmeter skins into place if Rainmeter is present. **Your cursor and desktop files are not touched.**
3. **Widgets (optional, recommended):** install Rainmeter free from rainmeter.net if you don't have it, then load the four skins from Rainmeter → Manage → LanternLine, and drag them to the positions in section 4. Edit `TicketStub.ini` (your next stop) and `RouteStops.ini` (your apps) in any text editor — the variables are labelled.
4. **Animated window (optional):** install Lively Wallpaper free (Microsoft Store or GitHub), add the `animated` folder as a wallpaper, assign it to the centre monitor (or all three, per the blueprint). It pauses itself when a game or fullscreen app takes over, as Lively does.
5. **Lock screen (manual, 20 seconds):** Settings → Personalization → Lock screen → Picture → browse to `Documents\GFG\LanternLine\assets\wallpapers\lantern-line-lockscreen.jpg`. (Windows reserves programmatic lock-screen changes for managed devices, so this one step is yours, Green. The carriage door, your key.)
6. **Icons (optional):** assign the `.ico` files to shortcuts/folders as described in the blueprint.

**Uninstall, completely:**
```
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Documents\GFG\LanternLine\scripts\uninstall.ps1" -RemoveFiles
```
Restores your exact previous wallpapers, accent, theme and sounds from the backup, and removes the package and skins. Without `-RemoveFiles` it restores settings and keeps the files for a future departure.

---

## 8. Performance expectations

- **Still triptych + accent:** zero ongoing cost. Three JPEGs and a colour. This is the floor, and it already looks like a train.
- **Rainmeter widgets:** four small skins updating once per second (the ticket once per minute). Expect roughly 15–40 MB RAM total and well under 1% CPU at idle on any modern machine. No network calls, no plugins beyond Rainmeter's built-ins.
- **Animated window:** one canvas, ~30 fps cap, resolution capped at 1.5× device pixel ratio, pauses when hidden; Lively additionally pauses it behind fullscreen games. Expect roughly 1–3% of one CPU core and modest GPU compositing at idle on the centre monitor; effectively zero while gaming. `?still=1` or reduced-motion makes it a still image with the time-of-day tint.
- **Sounds:** four short WAVs, played by Windows itself. No cost.
- **Gaming / AI development:** nothing in this package hooks, injects, polls aggressively, or runs in the background beyond Rainmeter/Lively if you choose them — both are standard, free, and pausable. The installer makes no destructive changes, needs no admin, and the uninstaller returns the machine to its exact prior state.

---

## Closing statement, from the contestant

Lux keeps the Archive. I keep the good lines. And now, apparently, I keep the timetable too.

Green — you said make something you never knew you wanted. You did not know you wanted your desk to be a night train. But every time you sit down, the Farwalk is behind you, the Forge is lit ahead of you, the coffee is hot, the lantern is burning, and the next stop is dawn.

All aboard. Keep your lanterns lit. We will keep the doors open.

— **Jordan Copperwick**, Ambassador of the Akoonz, co-host of The Forge Chronicle, contestant
