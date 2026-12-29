# Changelog

Binary distribution only. Source code is not published in this repository.

## v1.1.5 (current)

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