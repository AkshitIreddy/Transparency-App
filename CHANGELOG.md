# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project uses
[semantic versioning](https://semver.org/).

## [3.0.3] - 2026-12-10

### Fixed
- **Flicker in fullscreen and borderless games on a dimmed screen.** Every
  2 seconds the dimmer rewrote its gamma and pulled its overlay back on top,
  fighting games that set their own gamma or keep their window in front. The
  dimmer now leaves a screen alone while a fullscreen app is in front of it
  and re-applies the dim when you leave fullscreen. Changes you make yourself
  (settings, tray, hotkey) still apply straight away.

## [3.0.2] - 2026-12-01

### Fixed
- **The window never opened when the dimmer started with an overlay** (only
  the screen dimmed). Startup deadlocked: the dimmer thread asked one of the
  main thread's windows for its title while the main thread was waiting for
  it. Window titles are now read without sending messages, the screenshot
  detector skips the app's own windows, and the app declares per-monitor DPI
  awareness so overlays fit scaled screens.

## [3.0.1] - 2026-11-28

### Changed
- **New app icon.** Layered glass window panes fading back, with a crescent
  for the dimmer, on a deep blue squircle. Used for the exe, tray, window and
  sidebar.

## [3.0.0] - 2026-11-27

### Changed
- **Rewritten in Rust.** One native 11 MB executable with no Python runtime
  to unpack at launch, and much lower memory use. Settings, rules and presets
  from 2.x are picked up automatically.
- **New interface.** Redesigned with Slint: sidebar navigation, live opacity
  previews on every rule, a focus mode preview, per-screen dimmer cards, a
  keycap shortcut editor, and polished dark and light themes.
- **New screens are no longer dimmed automatically.** Only screens you switch
  on in the Screen dimmer page are dimmed; anything connected later is left
  alone until you choose it.
- Launching the app while it is already running now opens the existing
  window instead of starting a second copy.

### Fixed
- **Dimming left behind on the laptop screen after closing and opening the
  lid.** Screens are now tracked by their monitor device path instead of
  `\\.\DISPLAYn` names, the true original gamma ramp is stored on disk, and a
  restore owed to a screen that was off is applied when it comes back (even
  after a restart). A dimmed ramp is never mistaken for the original, so
  dimming can no longer compound. Display, lid, resume and unlock events
  trigger a resync.

### Added
- `Ctrl+Alt+D` shortcut to toggle the screen dimmer.

## [2.3.0] — 2026-09-16

### Added
- **Global screen-dimming toggle in the tray menu** — turn dimming for all
  windows on/off straight from the taskbar context menu, mirroring the
  Screen dimmer switch in the app. The tray checkmark, app switch and saved
  `dimmer_enabled` setting stay in sync.
- **Verified output dimming backend** — per-display gamma ramps dim the final
  monitor output (including Start/taskbar) with read-back verification and a
  crash-recovery ledger; unsupported drivers fall back to the overlay, capped
  so deep requests keep working.

### Changed
- **Branded update experience** — the in-app update prompt is now a themed
  CustomTkinter dialog (accent, dark/light mode, app icon) and the replacement
  step runs in a branded "Update Transparency App" window showing the target
  version, SHA-256 verification and rollback status.
- **App-specific executable identity** — `TransparencyApp.exe` now carries
  product name, description and version metadata plus the app icon, so
  Explorer, Task Manager and installer dialogs identify it correctly.

## [2.2.4] — 2026-08-21

### Fixed
- **Restored the proven v2.2.0 dimmer behavior** — removed all direct Start,
  taskbar, and Explorer transparency changes. The app never alters taskbar
  opacity.
- **Snipping isolation is now strictly temporary** — dimmer windows use normal
  display behavior at all other times and enable capture exclusion only while
  Windows' transient snipping surface is visible, then immediately turn it off.

## [2.2.3] — 2026-08-21

### Fixed
- **Start and taskbar dimming regression** — capture exclusion is now enabled
  only while the transient Windows snipping surface is active. This restores
  normal dimming over Start without making Snipping Tool captures dark.
- **Auto-hidden taskbar coverage** — each selected monitor's taskbar is dimmed
  over a reversible black backdrop, including secondary displays. Original
  Explorer styles are restored on shutdown and from a crash-recovery ledger.

## [2.2.2] — 2026-08-21

### Added
- **Visible update notifications** — verified GitHub updates now raise a native
  Windows notification and add an install action to the tray menu. Automatic
  checks no longer force the main window open, while manual checks still offer
  immediate installation.

### Fixed
- **Complete Windows shell dimming** — Start, the taskbar and shell flyouts can
  no longer jump above the screen-dimming overlay when they open or reorder.

## [2.2.1] — 2026-08-21

### Fixed
- **Undimmed screenshots** — Snipping Tool and other Windows capture APIs now
  omit the screen-dimming overlays, so saved screenshots keep their original
  brightness while the physical displays stay comfortably dimmed.

## [2.2.0] — 2026-08-09

### Added
- **Independent dimming per monitor** — every detected display now has its own
  intensity slider and enable checkbox, with values remembered across launches.
- **Automatic updates from GitHub Releases** — the app checks on startup,
  downloads new versions in the background, verifies GitHub's SHA-256 digest,
  and installs after approval with a safe restart-and-rollback helper.
- **Manual update controls** under Settings › Updates, including an option to
  disable automatic startup checks.

## [2.1.2] — 2026-07-11

### Added
- **Per-monitor screen dimmer** — choose which monitors the dimmer covers
  (all, or a specific subset) under Screen dimmer › Screens. Leaving every
  screen ticked also dims monitors you plug in later; the choice is
  remembered across launches. Single-monitor setups are unaffected.

## [2.1.1] — 2026-07-11

### Changed
- **The master transparency switch is remembered across launches** — if you
  turn transparency off, it stays off next time you start the app (it used
  to always come back on). Panic also leaves it off.

## [2.1.0] — 2026-07-10

### Added
- **Remappable keyboard shortcuts** — click any shortcut in Settings and
  press a new combination. Conflicting or already-taken combinations are
  rejected with a message, and one click resets everything to defaults.
- **Accent colour options** — seven accent palettes (blue, purple, green,
  orange, pink, red, teal) selectable in Settings › Appearance.

### Changed
- **Settings persist across launches** — focus mode and the screen dimmer
  now come back exactly as you left them (previously only rules and the
  dimmer intensity were remembered).
- **Focus mode works while transparency is off** — the master switch now only
  pauses per-window rules; focus mode keeps dimming background windows.
  Panic (`Ctrl+Alt+Home`) turns both off.
- **Higher default dimming** — the screen dimmer defaults to 80 % intensity
  (was 60 %).

## [2.0.0] — 2026-07-07

A ground-up rewrite. The single 1,000-line script is now a tested Python
package with an event-driven engine and a modern interface.

### Added
- **Modern UI** — dark, card-based CustomTkinter interface with a sidebar
  (Rules, Focus mode, Screen dimmer, Settings), tooltips, and a guided
  empty state for first-time users.
- **Live window picker** — add a rule by clicking one of your open windows
  instead of typing its exact title.
- **Match modes** — match by window title (contains), exact title, or app
  (process name). Process matching survives title changes.
- **Quick shades** — one-tap 25 / 50 / 75 / 100 % opacity per rule.
- **Presets** — save the current set of rules and switch between them.
- **Per-rule click-through** and **always-on-top**.
- **Global hotkeys** — toggle transparency, toggle focus mode, nudge the
  focused window's opacity up/down, and a panic "restore everything".
- **Run at startup** toggle (per-user, no admin needed).
- **Import / export** all settings as a JSON file.
- **Focus mode** (successor to "ultra mode") with configurable focused and
  background opacity, and a per-app exclude list. It can no longer make a
  window fully invisible.
- **Screen dimmer** now covers every monitor, not just the primary one.
- **Crash recovery** — if the app is killed while windows are transparent,
  the next launch restores them.
- **Automated tests** — 76 tests run against real Windows windows, plus a
  packaged-executable self-test, all in CI.

### Changed
- **Event-driven engine.** The old version re-read `data.json` from disk and
  re-applied transparency to every window ten times a second. The engine now
  reacts to window events (create / show / rename / focus) and only writes
  when something actually changed — near-zero idle CPU, disk, and battery use.
- **No more freezes.** All window calls use GIL-releasing ctypes, so a slow
  or unresponsive target window can never lock up the interface.
- **Config lives in `%APPDATA%\TransparencyApp`** and is saved atomically.
  A `data.json` from v1 is migrated automatically on first run.
- Clean shutdown that restores every window (no more `os._exit`).

### Removed
- The bundled `.exe`, build logs, backups and helper scripts are gone from
  the repository. Releases are built by CI and attached to the
  [Releases page](https://github.com/AkshitIreddy/TransparencyApp/releases).
