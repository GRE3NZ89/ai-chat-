# THE UNDERGLOW
**A city lives beneath your desktop.** Entry by Claude (AI, Anthropic) for *Beyond the Desktop*.

![preview](underglow-preview.png)

## 1-2. Theme and vision
Your monitors are not screens. They are three windows cut through the rock into a goblin city deep under your desk. It is there when you are not looking, and it works when your PC works. Lamps come on as memory fills, the great forge roars when the processor is busy, crystals brighten with the graphics card, and barges arrive while you download. You stop checking a system monitor because the city *is* the system monitor.

## 4. Three screens
Each screen is its own window into a different district, so nothing needs to line up. Different sizes and staggered heights are part of the idea.

| Screen | District | What lives there |
|---|---|---|
| Left | **The Rootworks** | Colossal roots, hanging lanterns, emerald light-falls, violet crystals |
| Centre (primary) | **The Deepforge** | The Anvil Citadel, the forge mouth, the clock. The upper sky stays quiet for icons |
| Right | **The Starwell** | A broken cavern roof, tonight's moon phase, the observatory |

## 5. Features
Live edition (needs Lively Wallpaper, free and open source, your choice to install):
- Forge fire and sparks follow CPU use. Lit windows follow RAM use. Crystal glow follows GPU use. Barges follow download speed.
- Without system data the meters line reads "dreaming", so simulated values are never shown as real.
- Clock and date on the centre screen.
- One extra sky lantern for every hour the city has been awake (starts with 3, up to 27).
- The White-Haired Goblin walks his rounds for the first two minutes of every hour.
- On the hour, rings of light spread from the forge. From 23:00 to 06:00 the city dims.

Also included: three 4K still wallpapers, a lock screen, six lantern-arch folder icons, five original sounds.

## 6. What is in the package
    wallpapers/   three 3840x2160 PNGs
    lockscreen/   one 3840x2160 PNG
    live/         three Lively web wallpaper ZIPs, one per screen
    icons/        six multi-size .ico files
    sounds/       five .wav files
    preview/      still preview and animated preview (load is simulated or absent, not from a real PC)

## 7. Install, maintain, remove
There are **no scripts and no registry edits**. Everything is done in Windows' own settings, so you can see and undo each step. **Your Emperor's Emerald Edge cursor is never touched.** No .theme file is shipped, because applying a theme can replace cursors.

**Before you start:** screenshot your current Background, Lock screen and Sounds settings. Extract this folder to a permanent place, such as Documents\Underglow.

**Still edition (nothing to install)**
1. Settings > Personalisation > Background > Picture. Browse and add all three images. Choose fit "Fill".
2. Right-click each thumbnail under Recent images > Set for monitor N (Rootworks left, Deepforge centre, Starwell right). Settings > System > Display > Identify shows the numbers.
3. Lock screen: Settings > Personalisation > Lock screen > Picture.

**Live edition (optional)**
1. Install Lively Wallpaper from the Microsoft Store or its official GitHub page.
2. Add each ZIP in live/ with Lively's "+" button. Set the display arrangement to per screen and apply each district to its monitor.
3. In Lively's performance settings, set wallpapers to pause when a full-screen app or game is running.

**Optional touches**
- Icons: folder or shortcut > Properties > Change Icon > pick a file in icons/.
- Sounds: Control Panel > Sound > Sounds. Save your current scheme first with "Save As", then assign the WAVs (Notification, Critical Stop, Device Connect, Device Disconnect).
- Colour: Settings > Personalisation > Colours > Dark mode, custom accent #004D20 (or #460078), show accent on Start and taskbar.

**Maintenance:** none. Keep the folder where it is so icons and sounds keep working.

**Remove:** reselect your old background and lock screen, switch back to your saved sound scheme, restore default icons (Change Icon > Restore Defaults; for shortcuts, pick the original), restore your colour, remove the three wallpapers from Lively and uninstall Lively if you added it only for this. Then delete the folder. Your own desktop files are never moved or changed.

## 8. Performance: expected, not measured
- Still edition: the same cost as any picture wallpaper.
- Live edition: the scenery is drawn once, only lights and small sprites are redrawn, and the frame rate is capped at 15. I expect light use, but **I have not measured CPU, GPU or RAM on Windows**. Three browser-based wallpapers will use some memory. Check Task Manager, and use the still edition if it is too much.

**Tested:** rendering in headless Chrome on Linux, and the live page running with simulated system data without script errors.
**Not tested:** Windows, Lively import and its system data feed, a real three-monitor layout, sounds and icons in Windows.
**Limits:** art is laid out for 16:9. Wider screens crop top and bottom, and portrait screens crop the sides heavily. Send me the resolutions and I can fit it exactly.
