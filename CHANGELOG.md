# Changelog

## v1.0.1 (December 31, 2026)
- **Light / Dark / Auto Appearance Switcher:** Hover `[ ⚙ ]` on the dock for a quick vertical Sun / Moon / Auto selector (click `[ ⚙ ]` for full Preferences)
- **Tuned ANSI Color Palettes:** Replaced default indigo-blue and harsh neon-yellow ANSI colors with readable sky blue & warm gold in Dark mode, plus crisp high-contrast inks for Light mode
- **Subtle Terminal Glass & Custom Canvas Backdrop:** Added airy 90% default terminal translucency (70%–100% slider in Preferences) and optional custom Canvas Backdrop color or wallpaper image
- **Stronger Offline Trial Protection:** Added macOS Keychain trial-start anchoring, sealed clock-rollback detection, and automatic `refreshTrialClock()` updates on app activation and system wake (still 100% offline with zero telemetry)

## v1.0.0 (December 5, 2026)
Initial public commercial release (Apple Silicon + Intel Universal, Developer ID signed & Apple notarized):
- Infinite spatial canvas with draggable, edge-snapping, freeform-resizable workspace windows
- Isolated per-tab `.zsh_history` with smart live `cwd` & history branching on new tabs
- Dynamic auto-tiling (`Cubed Grid`, `Horizontal Rows`, `Vertical Columns`), full-scene Saved Layouts, and proportional `[ ⊡ Fit ]`
- Live foreground process tracking (`zsh`, `python3`, `node`, `vi`, `top`) & active-task pulsing (`*`) + quit guard
- Built-in offline `zsh-syntax-highlighting` and `zsh-autosuggestions`, Cyber Canvas & Classic themes, JSON backup export/import
- 14-day unrestricted evaluation trial + `$9.99` single-purchase v1.x license (up to 3 personal Macs)
