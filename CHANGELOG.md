# Changelog

All notable changes to lightmount. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/) (before 1.0, a minor version may change the config or the commands).

The section of a version is used as the notes of its GitHub release.

## [Unreleased]

## [0.6.0] - 2026-12-09

### Added

- When the service stops (SIGHUP/SIGTERM/SIGINT — `systemctl --user stop lightmount`, or a shutdown/reboot since systemd stops the user service first), the daemon switches the keyboard back to the firmware profile (mode 0x01) before exiting, instead of leaving it in custom mode 0x03 (`Daemon.run()` in `lightmount/daemon.py`, `send_effects_mode()` in `lightmount/device.py`) (issue #4).

## [0.5.0] - 2026-11-27

### Added

- Optional install step `sudo install/install.sh --usbhid-bind`: installs a udev rule (`71-bequiet-light-mount-usbhid-bind.rules`) and a systemd template unit (`lightmount-usbhid-bind@.service`) that bind USB interface 03 of the keyboard (`373f:0002`) to `usbhid` when it appears — boot and replug. Needed on some systems (e.g. Bazzite) where the interface is not bound automatically. Opt-in only: the packages do not install these files; `uninstall.sh` reports them (issue #3, ADR-0010, R-060 to R-066).

## [0.4.0] - 2026-11-16

### Added

- The graphical editor has a layout selector (ISO French / ANSI US) in its header: the keyboard is redrawn for the chosen layout, the predefined zones follow it, custom zones lose the LEDs that do not exist in it, and Save writes `layout = "..."` in `[device]` (merged with the existing table: `usb_path`, `allow_unknown_firmware` and the comments are kept). The firmware reports no layout, so the choice stays manual.

## [0.3.1] - 2026-11-16

### Fixed

- ANSI US layout: the legends of LED `60`/`61` are `[ {` / `] }` (keycap order), and the layout is now marked verified: `lightmount calibrate --layout ansi-us` on an ANSI US keyboard ends with 0 mismatches, including LED `62` as the backslash key (issue #1).
- README: the Safety section states that lightmount never reads or writes keystrokes.

## [0.3.0] - 2026-11-14

### Added

- ANSI US key map (experimental), from the `calibrate` report of the first ANSI owner (issue #1): `[device] layout = "ansi-us"` in the config (default `iso-fr`) and `lightmount calibrate --layout ansi-us`. ANSI has the backslash key (LED `62`, awaiting a test on a keyboard) and no `77` and `7e`; the predefined `keys` zone follows the layout, and the editor draws the ANSI keyboard.

## [0.2.0] - 2026-10-28

### Added

- `lightmount reload`, also `systemctl --user reload lightmount` (`ExecReload`): the service rereads the config and reapplies the zones. The config is validated first, so errors show up in the terminal; an invalid config is refused and the service keeps the previous one. Without a running service, the zones are applied once.
- `lightmount calibrate [--start HEX]`: lights the keys one by one to check the key map. ISO French key map (`lightmount/keymap.py`), confirmed key by key (110 keys and the knob).
- The config can be written back (`lightmount/save.py`): only `[zones]` and `[alerts]` are replaced; the other tables, the comments above each table and the end-of-line comments of the keys still written are kept. Nothing is written unless the result is valid and leaves the rest of the file unchanged; the write is atomic and the previous file is kept as `config.toml.bak`.
- Preview of unsaved zones on the keyboard, without touching the file.
- Graphical editor (GTK4, preview): draws the keyboard, edits zones and alerts, live preview, save then reload. Run from a checkout with `python3 -m lightmount.gui`; not packaged yet.

### Changed

- The failed-command alert is amber (`e66100`) by default instead of blue: blue did not read as an error, and a redder orange was too close to the critical red on the LEDs.
- The service warns when `[daemon]` or `alerts.sources.notifications` change on reload: they are only read at startup and need `systemctl --user restart lightmount`.

## [0.1.1] - 2026-10-24

### Fixed

- The zones are reapplied on resume from suspend (logind `PrepareForSleep`): the USB controller is reset and the keyboard lost its colors while staying plugged in.

### Added

- Device report issue form.
- README: Arch install from the release, what to do after an IO Center session.

## [0.1.0] - 2026-10-15

First release.

- Fixed zones (top strip, knob, keys, side strips, or custom zones by LED index) in custom mode, applied by a systemd user service at startup and on replug.
- Short alerts on one zone: desktop notifications (green, red when critical) and failed shell commands (fish, bash, zsh hooks).
- Zones reapplied after the Fn+←/→ effect key.
- Commands: `check`, `apply`, `status`, `alert`, `watch`.
- Arch package and `.deb`, udev rule for access without root.

[Unreleased]: https://github.com/bbossa/keyboard_bequiet_lightmount_rgb/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/bbossa/keyboard_bequiet_lightmount_rgb/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/bbossa/keyboard_bequiet_lightmount_rgb/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/bbossa/keyboard_bequiet_lightmount_rgb/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/bbossa/keyboard_bequiet_lightmount_rgb/releases/tag/v0.1.0
