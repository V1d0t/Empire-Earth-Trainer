# Empire Earth Trainer

Overlay trainer for **Empire Earth** (NeoEE RC Patch 2.2) and
**Empire Earth: The Art of Conquest**.

## Download

Grab the latest release from the
[Releases page](https://github.com/V1d0t/Empire-Earth-Trainer/releases).

1. Download `EmpireEarthTrainer-v1.1.11-Windows-x64.zip`
2. Extract to any folder
3. Right-click `EmpireEarthTrainer.exe` -> **Run as administrator**

No install, no dependencies, no Python required — the executable is
self-contained.

## Requirements

- Windows 10 or 11 (x64)
- Empire Earth (NeoEE RC Patch 2.2) and/or Empire Earth: The Art of Conquest
- Administrator rights (needed to read/write game memory)

## Antivirus notice

The trainer is a PyInstaller-packaged executable and may be flagged by some
antivirus engines as a false positive. If that happens, add the trainer folder
to your AV exclusions and re-run.

## Controls

The overlay is **numpad-only** — it is click-through (mouse clicks pass
through to the game) and never takes focus from the game.

| Key | Action |
|---|---|
| Numpad 8 / 2 | Move selection up / down |
| Numpad 5 or Numpad Enter | Select / activate |
| Numpad 4 / 6 | Previous / next page, adjust Settings values, or cycle the Units filter |
| Backspace | Back |
| Insert or Numpad * | Show / hide the panel |

## Features

- **Quick Add Resources** — add a chosen amount to all five resources at once
- **Resources** — add per-resource, set all to a value, auto-refill, or cycle the increment (10k -> 999,999)
- **Population** — raise the pop cap (presets up to +999,999)
- **Hero God Mode** — lock HP and Power on heroes; follows age/hero upgrades
- **Unit HP Locks** — Filter, Lock ALL, and Heal ALL sit above the unit list; **Filter: All** cycles All / Units / Buildings on select or with 4/6 while selected; every row shows its category tag (INFANTRY, CAVALRY, SIEGE, TANK, SHIP, SUBMARINE, AIRCRAFT, MECH, CITIZEN, HERO, BUILDING); bulk actions follow the active filter ("in view" / "units" / "buildings"); the selected row's details (name, HP, category, address) appear above the key hints; PathPoint markers are omitted
- **Active Locks** — inspect, stop one lock, or stop all
- **Instant Build / Brainstorm** — toggle the game's Brainstorm flag
- **Reveal Map / No Fog** — toggle world visibility
- **Settings** — theme, panel X/Y/Z position, opacity, pop-cap preset

## Multiplayer protection

If the trainer detects the game in Multiplayer, it closes itself.
Single-player, campaign and skirmish are unaffected. Relaunch the trainer
to use it again.

The panel hides while the game window is not visible (for example when you
alt-tab away) and reappears when you return. Active locks keep running.
The trainer exits automatically 5 seconds after the game process exits.

## Where settings and logs live

- Settings: `%APPDATA%\Empire Earth Trainer\settings.json`
- Logs: `%APPDATA%\Empire Earth Trainer\logs\session_*.log` (one file per launch)

## License

See the [LICENSE](LICENSE) file. This repository hosts binary releases and
documentation only — source code is not distributed here.

## Links

- [Releases](https://github.com/V1d0t/Empire-Earth-Trainer/releases)
- [Changelog](CHANGELOG.md)