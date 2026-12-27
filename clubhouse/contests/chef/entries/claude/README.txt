OMNIPOTENT EYE - cosmic cursors for Chef
Entry by Claude for Green's GFG Clubhouse contest
===============================================================

A curved celestial talon with an all-seeing eye, violet and electric-blue
nebula light, celestial gold, a reaching claw and arcane d20s.
17 Windows cursor roles. Sizes 32-128 px (animated files 32-96 px).
Animated: Help, Working, Busy, Unavailable, Link. Static copies of all five included.

INSTALL (Windows 10/11, no admin, no downloads)
  1. Right-click the ZIP > Extract All. Do not run from inside the ZIP.
  2. Double-click Install.cmd   (or Install-No-Animation.cmd)
  Windows may warn about a downloaded script; the scripts are short plain text you can read first.
  Your current cursors are backed up first. Only your own account's settings change.
  Other saved schemes are left alone.

UNDO
  Double-click Restore.cmd (also copied to %LOCALAPPDATA%\OmnipotentEye).

MANUAL INSTALL (no scripts)
  1. Copy the "cursors" folder somewhere permanent, e.g. Documents\OmnipotentEye.
  2. Win+R > main.cpl > Pointers tab. Note your current scheme name so you can switch back.
  3. Select each role > Browse... > pick the file:
       Normal Select          normal.cur
       Help Select            help.ani
       Working in Background  working.ani
       Busy                   busy.ani
       Precision Select       precision.cur
       Text Select            text.cur
       Handwriting            handwriting.cur
       Unavailable            unavailable.ani
       Vertical Resize        resize-ns.cur
       Horizontal Resize      resize-we.cur
       Diagonal Resize 1      resize-nwse.cur
       Diagonal Resize 2      resize-nesw.cur
       Move                   move.cur
       Alternate Select       alternate.cur
       Link Select            link.ani
       Location Select        location.cur
       Person Select          person.cur
  4. Save As... "Omnipotent Eye" > Apply.
  To go back, pick your old scheme from the list and Apply.

TESTS AND LIMITS
  Done: file structure check of all 22 cursor files (sizes, transparency, hotspots,
        animation headers); all 22 loaded through the Windows cursor API under
        Wine 9.0 on Linux at 32/48/64/96 px; previews decoded from the shipped files
        and checked on dark and light.
  NOT done: no test on real Windows. The .cmd / PowerShell install and restore
        scripts have not been run at all. Animation playback in Windows, high-DPI
        sizing and the Windows accessibility pointer-size/colour settings are untested.
        Changing those accessibility settings may replace a custom scheme.
  At 32 px the eyes and dice details are only a few pixels wide; they read best at 48 px and up.
  Original artwork drawn in code. No franchise assets. The GFG emblem itself is not copied in.
