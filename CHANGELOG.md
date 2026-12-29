# Changelog

## [4.2.0](https://github.com/tmux-revamped/tmux-pomodoro-revamped/compare/v4.1.1...v4.2.0) (2026-12-29)

### Bug Fixes

* **ci:** keep node_modules out of coverage gate ([770a047](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/770a04706e02ae5cf6aa764d649964c93244a585))
* offer no file after a fish option's value ([deac56c](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/deac56c204d9de1a14b456f7b117a43c21de9e48))

### Features

* draw a shorter timer on narrow clients ([eebc983](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/eebc9838a52cf91cda547a798f160ba3d037a0f5))
* let narrow clients drop the pomodoro timer ([8229001](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/82290014fe22636a85e340322f139fe59e0aea71))

## [4.1.1](https://github.com/tmux-revamped/tmux-pomodoro-revamped/compare/v4.1.0...v4.1.1) (2026-12-01)

### Bug Fixes

* meet the family's lint and test rules ([3f58818](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/3f5881805dc1c7bd98bc03246ccb14df1c059c74))

## [4.1.0](https://github.com/tmux-revamped/tmux-pomodoro-revamped/compare/v4.0.0...v4.1.0) (2026-11-19)

### Bug Fixes

* double the percent sign in a status job ([8d1b365](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/8d1b365a601796beb1857a385d3cca196ab74224))
* fold a table wider than the terminal ([51b6df8](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/51b6df8a035586e2eff56fb2ea403903f539a7eb))
* read the grep of macOS as bsd in doctor ([1093aaa](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/1093aaac999274ee6ebcedb3d6940e7693ce0c6c))
* stop a recording that hangs ([d254780](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/d25478094ae8a4deb660ce289440ab678bbf4573))

### Features

* name unknown setting values in doctor ([dbe0abd](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/dbe0abd5801204cb382d52b354992b0cc5776a68))

## [4.0.0](https://github.com/tmux-revamped/tmux-pomodoro-revamped/compare/v3.0.1...v4.0.0) (2026-11-18)

* feat!: rewrite the plugin in POSIX sh ([75b1c88](https://github.com/tmux-revamped/tmux-pomodoro-revamped/commit/75b1c882b0301f19f8cdaf86117e399feb6c44bd))

### BREAKING CHANGES

* the script moved from src/pomodoro.sh to
bin/pomodoro-revamped. The published options @pomodoro_status,
@pomodoro_phase, @pomodoro_remaining, @pomodoro_fraction, @pomodoro_week
and @pomodoro_today are now @pomodoro_revamped_status, _phase,
_remaining, _fraction,_week and _today.
@pomodoro_revamped_notifications is no longer read; set
@pomodoro_revamped_notify. The menu and help commands are gone: the menu
key opens the menu, and help prints the help page. bash is no longer
required. A tmux option set to nothing now means its default, where it
used to stay empty.

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.1] - 2026-11-16

### Fixed

* The help popup listed the status tokens as `##{@pomodoro_status}` and
  `##{@pomodoro_week}`, since tmux 3.6 and 3.8 expand no format in a popup's
  command. The popup now prints each hash from an octal escape, so the tokens
  read `#{@pomodoro_status}` on every tmux version.
* The help popup ended with a bare `read -r`, which dash rejects with
  "read: arg count", so where tmux runs the popup through dash it closed
  at once. It now reads into a named variable, as POSIX requires.

## [3.0.0] - 2026-11-15

### Changed

* **Breaking:** desktop notifications are off by default. Set
  `@pomodoro_revamped_notify` to `1` to turn them on. The older
  `@pomodoro_revamped_notifications` still works while the new option is
  unset.

### Fixed

* A desktop notification whose title or message held a double quote or a
  backslash broke the AppleScript that showed it, and text after the quote ran
  as AppleScript. Notifications now go through the family's shared notifier,
  which hands the title and message to `osascript` and `notify-send` as
  arguments.

## [2.0.0] - 2026-10-17

### Changed

* **Breaking:** start and pause moves from `prefix + p` to `prefix + M-s`, the
  key the family allocates to this plugin, and `off` unbinds it. Every other
  action is unbound by default: cancel `P`, skip `_`, restart `R`, menu `o`
  and help `?`. Set `@pomodoro_revamped_<action>_key` to bring a key back,
  for example `@pomodoro_revamped_menu_key 'o'`, and
  `@pomodoro_revamped_toggle_key 'p'` to keep the toggle where it was.

### Fixed

* The plugin path is quoted in every key binding, status job and menu item,
  so an install directory containing a space or a quote works.
* The phase-change bell rings on the tty of every attached client. It wrote
  to `/dev/tty`, which a status job does not have, so it never rang.
* A phase change is claimed with one conditional tmux command, so with
  several attached clients the work period is counted, and the hooks and
  alerts fire, exactly once.
* The help popup shows the `#{@pomodoro_status}` and `#{@pomodoro_week}`
  token names instead of their expanded values.
* The README states the real tmux floor, 3.2, which the help popup needs.

## [1.2.0] - 2026-06-30

### Added

* Finish-time in the segment: `@pomodoro_revamped_show_finish` appends `ends HH:MM`
  so a meeting can be planned without mental math.
* Inline progress bar: `@pomodoro_revamped_show_progress` prepends an ASCII bar,
  width and glyphs configurable via `@pomodoro_revamped_progress_width`,
  `@pomodoro_revamped_bar_filled`, and `@pomodoro_revamped_bar_empty`.
* Weekly focus tally exported to `@pomodoro_week` as a glyph-free sparkline and
  `@pomodoro_today` as the count for the current day. The data is a bounded
  7-slot ring kept in tmux options, with no temp file.
* Daily completed count and session goal: `@pomodoro_revamped_show_goal` appends
  `done/goal` using `@pomodoro_revamped_goal`.
* Restart the current phase with `prefix + R` or `pomodoro.sh restart`, rewinding
  the running phase to its full duration.
* End-of-phase warning: `@pomodoro_revamped_warn_seconds` fires one alert and the
  optional `@pomodoro_revamped_on_warn` hook shortly before a phase ends.
* Quiet-hours window `@pomodoro_revamped_quiet_hours` keeps the timer running but
  suppresses notifications and the bell during the window.
* Cycle-complete hook `@pomodoro_revamped_on_cycle` runs when a long break begins.
* Bell fallback `@pomodoro_revamped_bell` rings the terminal bell on a phase
  change, an SSH-friendly path when no desktop notifier is present.
* Control menu (`prefix + o`) and help popup (`prefix + ?`), both routed through a
  single tmux seam.
* Machine-readable sibling tokens `@pomodoro_phase`, `@pomodoro_remaining`, and
  `@pomodoro_fraction` exported on every render.

## [1.1.0] - 2026-06-23

### Added

* Transition command hooks: `@pomodoro_revamped_on_work`,
  `@pomodoro_revamped_on_break`, and `@pomodoro_revamped_on_long_break` run a
  shell command when each phase begins. The hook fires whether or not desktop
  notifications are enabled (upstream tmux-pomodoro-plus #38, PR #52).
* Each status render exports the rendered segment to the `@pomodoro_status` tmux
  option for theme integration via `#{@pomodoro_status}` (upstream PR #55).

### Changed

* Reviewed upstream tmux-pomodoro-plus #46. The number of work periods before a
  long break is already configurable through `@pomodoro_revamped_intervals`.

## [1.0.0] - 2026-06-22

### Added

* A Pomodoro timer in the status bar via #{pomodoro_status}: work, short breaks,
  and a long break after every N intervals, with phase color and a MM:SS
  countdown.
* Temp-file-free: the whole timeline is computed from a single start epoch, with
  all state in tmux server options. No /tmp files, nothing to clean up.
* Pause and resume with exact paused-time accounting; toggle, cancel, and skip
  bindings, all configurable.
* Desktop notifications on phase changes via osascript (macOS) or notify-send
  (Linux), and configurable per-phase colors and icons.
