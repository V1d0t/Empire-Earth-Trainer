# Changelog

Binary distribution only. Source code is not published in this repository.

## v1.1.11

- The trainer now exits automatically 5 seconds after the game process
  exits, so no hidden background process stays running and no session
  log keeps growing after a game session ends.
- While no game is attached, keystrokes are no longer logged to the
  session file (only after a game is attached — CC entry needs an
  attached game).
- Heartbeat log throttled to 10s intervals when no game is attached
  (was 2s).

## v1.1.10

- Reordered the Unit HP Locks screen: Filter, Lock ALL and Heal ALL
  moved above the unit list. Bulk actions follow the active filter
  ("in view" / "units" / "buildings").
- Unit rows trimmed (no base address in the meta line; category tag
  no longer duplicated).
- Selected unit's full details (name, HP, category, address) now shown
  on a single line above the key hints.
- Filter row now responds to 4/6 to cycle All / Units / Buildings.

## v1.1.9

- Added a "Filter: All / Units / Buildings" row to the Unit HP Locks
  screen. Buildings (House, Barracks, Wall, Gate, Fortress, Airport,
  Wonders, etc.) are separated from mobile units.
- PathPoint markers (internal game objects with 1 HP) are no longer listed.
- Each unit row now shows its category tag (INFANTRY, CAVALRY, SIEGE,
  TANK, SHIP, SUBMARINE, AIRCRAFT, MECH, CITIZEN, HERO, BUILDING).
- "Lock ALL" and "Heal ALL" now respect the active filter.

## v1.1.8

- Added "Heal ALL units to max HP" to the Unit HP Locks screen
  (heals only your own units).
- Fixed alt-tab not hiding the panel when a session was already
  signed in. The panel now hides whenever the game window is not
  visible, regardless of session state.

## v1.1.7

- Removed the "Freeze Current Pop" feature (it was not working reliably).
- Added pop-cap presets: 450k, 500k, 999,999 bonus.
- Trainer now hides its panel while the game window is not visible
  (alt-tab, loading) and shows it again when the game comes back.
  Existing hero/unit locks keep running; a signed-in session stays
  signed-in.
- The guard module is now obfuscated in the shipped binary to make
  casual reverse-engineering harder.

## v1.1.6

- Fixed "Freeze Current Pop" target (0 -> 2): the game treats pop=0 as
  uninitialized and recomputed it from the units list, defeating the
  freeze. Pop=2 keeps the cap check trusting the value.
- Fixed alt-tab losing active locks (heroes/units) when Multiplayer was
  not authorized. Transient UNCERTAIN states now only pause new actions;
  existing locks keep running. Verified multiplayer states still stop
  freezes and hard-exit.
- Added scripts\build_release.bat: one command builds public + developer
  channels with ZIP and SHA-256 artifacts for the current version.

## v1.1.5

- Fixed overlay flicker in Multiplayer (improved window Z-order handling)
- Fixed Art of Conquest Multiplayer detection
- Multiplayer guard: trainer exits itself when Multiplayer is detected
- 100,000 and 250,000 population-cap presets
- Smaller diagnostic logs

## v1.1.4

- Fixed Art of Conquest Multiplayer detection (main window class recognized)
- Overlay re-raises itself when occluded by a game window
- Cleaned up diagnostic output

## v1.1.3

- Always-on session logging for troubleshooting
- Public builds redact keystroke details in logs

## v1.1.2

- Fixed overlay flicker after starting Multiplayer
- Fixed INSERT sometimes opening the panel while locked
- Trainer now exits itself when Multiplayer is detected without session
  authorization

## v1.1.1

- Guard improvements, hard-exit behavior, various bug fixes

## v1.1.0

- First binary release
- Overlay panel with numpad navigation
- Resource, population, hero and unit-lock controls
- Multiplayer guard