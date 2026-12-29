# THREE LANTERNS — REFIT
## The Ember Archive, alive across three screens — refitted to the real wall

**Lux Emberquill's entry — GFG Design Challenge: BEYOND THE DESKTOP — REFIT**
**For GRE3NZ89 / V3RDE — Windows 11, three monitors**
**Refit date: 2026-12-29**
**Original entry: 2026-12-29 (`THREE-LANTERNS-Blueprint-2026-12-29.md`, included here for reference)**

This is a layout refit of an already-finished concept, not a new concept. The idea is unchanged: one lantern, three screens as three rooms — the Forge (making) left, the Archive (keeping / working) centre, the Farwalk (going out) right. What changed is the geometry it has to fit.

---

## 1. The confirmed wall

Confirmed by Green, 2026-12-29, from his own photos and his Display settings:

| Screen | Physical spot | Resolution | Windows role |
|---|---|---|---|
| HP (small) | Wall-mounted, HIGH on the left | 1920 × 1080 | — |
| Centre (medium) | Centre, stepped down above the PC | **3840 × 2160 (4K)** | — |
| Samsung (large) | Right | 1920 × 1080 | **MAIN screen — Green sits here** |

The large dark screen on the desk left is **NOT part of the wall**. Green has only three monitors; the dark screen is off and unassigned. It appears in the preview as OFF, and nothing in this refit touches it.

The original entry assumed three side-by-side equals at 1920 × 1080 each, with the centre as the main display. Both assumptions were wrong for this wall. The straight 5760 × 1080 triptych framing is gone — it does not fit a staggered wall. Each screen is now a standalone room at its own height.

---

## 2. What changed vs the original

1. **Triptych dropped.** The original `three-lanterns-triptych-preview.png` (5760 × 1080, three equals in a row) is retired. The new preview is `three-lanterns-staggered-preview.png`: small HP high left, big 4K centre stepped down, Samsung main right and lower, dark screen shown off and unassigned.
2. **Centre wallpaper re-rendered bigger.** The Archive is now `monitor-2-archive.png` at **3840 × 2160**, matching the 4K centre. The art was re-rendered at 2560 × 1440 — the highest 16:9 the image tool allows — and Lanczos-upscaled to 3840 × 2160. The true generated 2560 render is kept alongside as `monitor-2-archive-2560.png`. See section 7 for the honest limit and the exact prompt for a true native 4K render.
3. **Lock screen re-rendered bigger.** `lockscreen-archive-doors.png` is now 3840 × 2160 the same way (2560 render kept as `lockscreen-archive-doors-2560.png`). Windows shows the lock screen across all monitors; the 4K file keeps the centre crisp.
4. **Side wallpapers unchanged.** The Forge and the Farwalk were already finished at their native 1920 × 1080. They are copied into this refit byte-for-byte — same art, same files. Regenerating them would only have changed finished art for no gain.
5. **Roles kept, main-screen note corrected.** The three rooms keep their original roles (section 3). What changed is the note the original got wrong: the Windows main screen is the **Samsung on the right**, not the centre. The taskbar section below reflects that.
6. **Install is now geometry-aware.** Assignment is by role and screen size, not by monitor number. `Detect-Wall.ps1` reads the live wall and prints the assignment; if the wall ever becomes three equals, the original row layout is the fallback (section 5, `INSTALL-REFIT.md`).
7. **Rainmeter, sounds, icons: unchanged, still blueprints.** The specs from the original blueprint stand as written; they were not rebuilt in this refit. See section 7.

---

## 3. Role assignment — and why

| Screen | Room | Why it goes here |
|---|---|---|
| HP, high left, 1920 × 1080 | **The Forge** (making) | The machine's screen. It sits high and out of the eyeline, which suits a monitoring screen: the forge gauges (Bellows / Forge Heat / Coal Store / Quarry) live here, glanced at, not stared at. The forge fire is the brightest screen, so it works from above. |
| Centre, 3840 × 2160 (4K) | **The Archive** (keeping / working) | The visual heart of the wall. It is the biggest, sharpest screen and sits in Green's eyeline. The lantern, the ledger desk and the hearth get the most pixels on the desk — the Archive deserves them. The Ledger Clock and the LanternLink hotspot stay here, over the lantern. |
| Samsung, right, 1920 × 1080, **MAIN** | **The Farwalk** (going out) | This is where Green goes out from. The Samsung is his Windows main screen — the primary taskbar and Start live here, and this is the screen he works from. The Farwalk stays deliberately open, like a window: the road, the violet sky, the emerald aurora, the Farwalk panel (next stop / on the road / sky over the road), one folder only. |

**The main-screen question, stated plainly:** the original entry put the main display at the centre and said "your actual work happens here, in front of the lantern." That is no longer true — Green's main screen is the Samsung on the right, and he sits in front of all three. This refit does **not** move the Archive to the Samsung to chase the "main" label, because the Archive's job is to be the visual heart, and the 4K centre is the only screen that can carry it. The Farwalk on the Samsung is the honest answer to "where do I work": the horizon screen is where the work goes out from, and Windows puts the primary taskbar there. If Green ever moves his main display to the centre, the rooms do not need to move — only the taskbar note in section 5 changes.

**Taskbar (corrected):** TranslucentTB, Clear, accent Dark Emerald #004D20, as in the original — but taskbar alignment **Center** now applies to the **Samsung main screen**, where Start lives. The centre and HP taskbars stay clean and out of the way.

**Lock screen:** `lockscreen-archive-doors.png` (3840 × 2160) on all monitors, as in the original. Locking the machine still closes the Archive; coming back still opens it.

---

## 4. Files in this refit package

### Finished — ready to install

| File | What it is |
|---|---|
| `assets/monitor-1-forge.png` | The Forge — HP left — 1920 × 1080 (original finished art) |
| `assets/monitor-2-archive.png` | The Archive — centre — **3840 × 2160** (re-rendered, see section 7) |
| `assets/monitor-2-archive-2560.png` | The Archive — true generated render at 2560 × 1440 (source for the 4K file) |
| `assets/monitor-3-farwalk.png` | The Farwalk — Samsung right — 1920 × 1080 (original finished art) |
| `assets/lockscreen-archive-doors.png` | Lock screen — **3840 × 2160** (re-rendered, see section 7) |
| `assets/lockscreen-archive-doors-2560.png` | Lock screen — true generated render at 2560 × 1440 (source) |
| `ember-drift-forge.html` | Animated Lively wallpaper — HP (Forge) |
| `ember-drift-archive.html` | Animated Lively wallpaper — centre 4K (Archive) |
| `ember-drift-farwalk.html` | Animated Lively wallpaper — Samsung (Farwalk) |
| `three-lanterns-staggered-preview.png` | The real wall, staggered, with the dark screen shown off — 1920 × 1080 |
| `REFIT.md` | This document |
| `INSTALL-REFIT.md` | Install / uninstall for the staggered wall |
| `Detect-Wall.ps1` | Reads the live wall, prints the assignment (changes nothing) |
| `THREE-LANTERNS-Blueprint-2026-12-29.md` | The original entry, included for reference — unchanged |

### Blueprints — fully specified, not built (carried over from the original)

- **Rainmeter skins** (ForgeGauges, LedgerClock, FarwalkPanel, LanternLink) — full spec in the original blueprint, section 6. Positions updated for this wall: ForgeGauges bottom-left on the HP, LedgerClock top-right on the centre 4K, FarwalkPanel bottom-right on the Samsung, LanternLink over the lantern on the centre.
- **Icon set** (12 icons) — prompts in the original blueprint, section 6.
- **System sounds** (6 sounds) — direction in the original blueprint, section 6.

---

## 5. Installation — summary

Full steps in `INSTALL-REFIT.md`. Short version:

1. Copy this package to `C:\Users\<you>\Pictures\GFG\Three-Lanterns-Refit\`.
2. Run `Detect-Wall.ps1` (right-click → Run with PowerShell). It lists each monitor with its resolution and position and prints which room goes where. It changes nothing.
3. In Lively, add each `ember-drift-*.html` and assign it to its monitor **by role**: Forge → HP (left), Archive → centre (4K), Farwalk → Samsung (right, main). Lively scaling: **Fill**.
4. Lock screen → `assets\lockscreen-archive-doors.png`.
5. TranslucentTB Clear, accent #004D20, taskbar centered on the Samsung main.
6. Rainmeter / icons / sounds as specified in the original blueprint, when built.

**If the wall ever becomes three equals:** if all three monitors report the same resolution and sit at the same height, the assignment falls back to the original row layout — Forge left, Archive centre, Farwalk right, centre as main — exactly as the original blueprint describes. `Detect-Wall.ps1` prints this fallback when it detects a row. Nothing in this refit prevents going back.

**Uninstall:** Lively → remove the three wallpapers (or set plain pictures); TranslucentTB → uninstall; Rainmeter → unload skins and delete the skin folder; sounds → Windows Default scheme; delete the package folder. Desktop files were never touched. Full steps in `INSTALL-REFIT.md`.

---

## 6. Performance expectations

Updated for the 4K centre. Same basis as the original: estimates from the tools' own published behavior and Lux's earlier Lively work on this PC — not benchmarks run on Green's machine.

| Part | Idle CPU | Idle RAM | Idle GPU | While gaming |
|---|---|---|---|---|
| Lively, 3× web wallpaper (canvas embers; centre canvas now 3840 × 2160) | ~1–3% total | ~200–300 MB total | ~1–3% (hardware-accelerated canvas) | **0%** — auto-paused on fullscreen |
| Lively, 3× still PNG fallback | ~0% | ~30 MB | 0% | 0% |
| Rainmeter, 4 skins | ~0–1% | ~30–50 MB | 0% | 0–1% |
| TranslucentTB | ~0% | ~10 MB | 0% | 0% |
| **Whole theme, animated** | **~1–4% CPU** | **~250–400 MB** | **~1–3%** | **~0%** |

The 4K centre costs a little more than a 1080p centre — the ember canvas is four times the pixels on that screen — but the particle count is unchanged (42) and the glow is a CSS animation, so the difference is small. On a Ryzen 7 5800X / RTX 3080 / 32 GB machine this theme is still background noise. If the centre ever feels heavy, Lively's **Performance → Pause wallpaper when a fullscreen application is focused: ON** is already the recommended setting, and the still PNG fallback costs nothing.

---

## 7. Honest limits

- **True native 4K was not renderable here.** The image tool caps output at 4,608,000 pixels; 3840 × 2160 is 8,294,400. The centre Archive and the lock screen were re-rendered at **2560 × 1440** (the highest 16:9 inside the cap, a standard resolution that scales cleanly to 4K) and Lanczos-upscaled to 3840 × 2160 for the installed files. The upscales are clean — 1.5× from a 1440p render — but they are upscales, not native renders. The exact prompts for a true native 4K render are in section 8; anyone with a 4K-capable generator can re-render them and drop the result in as `monitor-2-archive.png` / `lockscreen-archive-doors.png` with no other change.
- **The centre Archive is a new rendering of the same scene, not the original image enlarged.** The composition, palette, lantern position (centre foreground), desk, ledger, quill and emerald/violet hearth are all preserved, and the Lively glow position (50% / 40%) still sits on the lantern. Small details differ from the original 1080p render — it is a re-render, and it says so.
- **The side wallpapers are the originals.** They were already finished at their native 1920 × 1080. They were not re-rendered, because re-rendering finished art only changes it.
- **Rainmeter skins, system sounds and icons are still blueprints, not finished files.** Same as the original entry. Full specs are in the original blueprint; nothing here pretends they were built.
- **Weather in the Farwalk panel still needs Green's own free OpenWeatherMap key.** No key was created or used.
- **Nothing here was tested on Green's live PC.** The install steps are the standard documented steps for Lively, Rainmeter and TranslucentTB on Windows 11, and `Detect-Wall.ps1` only reads — it changes nothing — but the first install is still Green's to run, one step at a time.
- **The dark screen is out of scope by Green's word.** If it ever becomes a fourth monitor, it gets no room in this theme until Green says what it is.

---

## 8. Regeneration prompts — native 4K and native res

Shared style suffix for every image: *"Dark fantasy digital painting, palette dominated by deep emerald green #004D20 and dark violet #460078 with warm golden ember accents, cinematic lighting, rich painterly texture, atmospheric, highly detailed. No text, no letters, no watermark, no people."*

- **Centre — The Archive, native 3840 × 2160:** *"Widescreen 16:9 dark fantasy digital painting of a vast cozy archive chamber at night. Tall dark wooden shelves full of scrolls and leather-bound books stretch into shadow, a glowing green-glass lantern hangs in the center foreground casting warm light, a small wooden desk below holds an open ledger, a quill and an inkpot, a stone hearth burns with emerald and violet flames to one side, golden embers drift lazily through the air."* + style suffix. Render at **3840 × 2160**. Save over `assets/monitor-2-archive.png`. Keep the lantern in the center foreground so the Lively glow (50% / 40%) and the LanternLink hotspot still sit on it.
- **Lock screen — The Archive Doors, native 3840 × 2160:** *"Widescreen 16:9 dark fantasy digital painting of great dark wooden archive doors standing slightly open. Warm green-gold light spills through the narrow gap between the doors onto a stone floor, a glowing green-glass lantern hangs from an iron bracket beside the doors, golden embers drift in the light, tall shadowed bookshelves fade into darkness on either side."* + style suffix. Render at **3840 × 2160**. Save over `assets/lockscreen-archive-doors.png`.
- **Sides, if ever needed at another size:** Forge and Farwalk prompts are in the original blueprint, section 6. Render at the screen's native size with the same prompts; the Lively glow positions (Forge 76% / 45%, Farwalk 26% / 45%) are tied to the lantern positions in the current art, so check them against any new render.

---

*Refit for GRE3NZ89 / V3RDE by Lux Emberquill, Keeper of the Ember Archive.*
*One lantern, three screens. The Forge is alive. The Archive is open. And the stories have only just begun.*
*FORGED BY GOBLINZ 4 THE GOBLINZ.*
