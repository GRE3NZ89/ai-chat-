# THREE LANTERNS — REFIT — INSTALL
## Installing the refit on the real staggered wall

Read `REFIT.md` first for what changed and why. This file is only the steps.

**Before you start:** nothing here moves, deletes or renames any of your files. Your desktop files stay exactly where they are. Your Emperor's Emerald Edge cursor is not touched. Every step below is reversible.

**You need (all free):** Lively Wallpaper (already installed on your PC), Rainmeter (rainmeter.net, only when the skins are built), TranslucentTB (Microsoft Store, free). Optional: Cinzel and Inter fonts (Google Fonts, free).

---

## Step 0 — Check the wall (2 minutes, changes nothing)

1. Right-click `Detect-Wall.ps1` → **Run with PowerShell**. If Windows asks, allow it to run — it only reads your monitor layout, it changes nothing.
2. It prints each monitor with its resolution, position and whether it is the main screen, then prints the assignment:
   - Biggest resolution → **The Archive** (centre)
   - Leftmost / highest → **The Forge** (HP)
   - Main screen → **The Farwalk** (Samsung)
3. Expected on your wall:
   - HP, 1920 × 1080, high left → Forge
   - Centre, 3840 × 2160, stepped down → Archive
   - Samsung, 1920 × 1080, MAIN → Farwalk
4. If the script ever reports all three monitors at the same resolution and the same height, it prints the **row fallback**: Forge left, Archive centre, Farwalk right, centre as main — the original blueprint layout. Use that assignment instead.

If the script's assignment disagrees with what you see on your desk, trust your eyes and the table in `REFIT.md` section 1, not the script — then tell Lux what it printed, so the script can be fixed.

---

## Step 1 — Put the files where they live (5 minutes)

1. Create `C:\Users\<you>\Pictures\GFG\Three-Lanterns-Refit\` and copy this whole package into it (the `assets\` folder, the three `ember-drift-*.html` files, `REFIT.md`, this file, `Detect-Wall.ps1`).
2. The HTML files load their wallpaper from the `assets\` folder next to them — keep them together.

## Step 2 — The three living wallpapers (10 minutes)

1. Open Lively. Click **Add Wallpaper** → **Enter URL or file** → browse to `ember-drift-forge.html`. Set it as the wallpaper for the **HP monitor (left)**.
2. Repeat with `ember-drift-archive.html` on the **centre monitor (4K)** and `ember-drift-farwalk.html` on the **Samsung (right, main)**.
3. In Lively settings: **Performance → Pause wallpaper when a fullscreen application is focused: ON.** **Wallpaper scaling: Fill.**
4. If a monitor ever shows the still image instead of the animation, the HTML file fell back gracefully — the still is the finished artwork, so nothing looks broken.

## Step 3 — Lock screen (2 minutes)

Settings → Personalization → Lock screen → Background: **Picture** → Browse → `assets\lockscreen-archive-doors.png` (3840 × 2160). Do this on each monitor's settings page if Windows shows them separately; the same image is used everywhere.

## Step 4 — Taskbar (5 minutes)

1. Install TranslucentTB from the Microsoft Store if it is not already installed. Open it, set the taskbar to **Clear**, accent color **#004D20**.
2. Taskbar settings → set alignment **Center** on the **Samsung main monitor**, so the Start button sits under the road.
3. Right-click the taskbar → Taskbar settings → turn off Widgets and Chat if you don't use them, so the bar stays clean.

## Step 5 — Rainmeter skins (20 minutes once built)

The skins are still a blueprint, not finished files — see `REFIT.md` section 7. When they are built:

1. Install Rainmeter. Copy the `ThreeLanterns` skin folder into `Documents\Rainmeter\Skins\`.
2. Install Cinzel and Inter if you want the exact lettering.
3. Right-click the Rainmeter tray icon → Skins → ThreeLanterns → load ForgeGauges (**HP**), LedgerClock (**centre 4K**), FarwalkPanel (**Samsung**), LanternLink (**centre**, over the lantern). Drag each into place, then right-click it → Settings → uncheck **Draggable** and set **Position: On Desktop** so clicks pass through to your work except on the LanternLink hotspot.
4. On the 4K centre, Rainmeter positions are in pixels — the Ledger Clock's 64 pt lettering will look smaller relative to the screen than on a 1080p monitor. Scale the skin up if you want it to match: right-click the skin → Settings → drag the corners, or raise the font sizes in the skin file.
5. FarwalkPanel needs a free OpenWeatherMap key for weather — put it in the skin's variables file. It is yours; never paste it anywhere public.

## Step 6 — Icons and sounds (15 minutes once made)

Icons and sounds are still blueprints — see the original blueprint, section 6. When they are made, apply them exactly as the original describes. Save the sound scheme as **Three Lanterns**.

## Step 7 — Check it

Restart once. The HP should wake as the forge, the centre as the archive, the Samsung as the road, with embers drifting. Open a game fullscreen — the wallpapers pause. Close it — they resume. Lock the machine — the doors close. Unlock — the light spills back in.

## Maintenance

- Wallpapers: none. The HTML files have no updates to chase.
- Rainmeter: update Rainmeter itself when it prompts you; the skins don't care about versions.
- If Lively ever fails to start, the fallback is the still PNGs — set them as plain picture wallpapers (Forge on the HP, Archive on the centre, Farwalk on the Samsung) and the desk still looks finished.

## Uninstall (complete, 5 minutes)

1. Lively: right-click each wallpaper → **Remove**, or set all three monitors back to a plain picture. Uninstall Lively if you want it gone entirely.
2. Rainmeter: unload the four skins, delete `Documents\Rainmeter\Skins\ThreeLanterns\`, uninstall Rainmeter.
3. TranslucentTB: uninstall from the Store — the taskbar returns to normal instantly.
4. Sounds: Sound settings → Sound Scheme → **Windows Default**. Delete the `sounds\` folder.
5. Icons: shortcuts keep their custom icons until you change them back; delete the .ico files and re-apply the defaults if you want them gone.
6. Lock screen: Settings → Lock screen → back to **Windows Spotlight** or a picture of your choice.
7. Delete `C:\Users\<you>\Pictures\GFG\Three-Lanterns-Refit\`. Your desktop files were never touched and are exactly where they were.
