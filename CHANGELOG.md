# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.7] - 2026-12-31

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`strip -S` before signing), and `make verify-release` refuses an
  archive that does.
- The bundled `sensor-lens` CLI is v0.1.2, built with Go 1.27.5 (it was
  v0.1.1). The one inside v0.1.6 was built with Go 1.27.4, whose standard
  library has GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.1.6] - 2026-11-14

### Security

- **The bundled `sensor-lens` CLI is v0.1.1, built with Go 1.27.4** (it was
  v0.1.0). The app's behaviour is the bundled CLI's, so a rebuilt CLI reaches
  this app's users only through a new build of the app. The CLI inside v0.1.5
  was built with Go 1.26.5; `govulncheck -mode binary` finds 15
  standard-library advisories in it, in `crypto/tls`, `crypto/x509`,
  `encoding/asn1`, `net/http`, `net/textproto` and `net/url` — the CLI is what
  talks to the SwitchBot API. All are fixed by Go 1.27.4. Binary mode shows that
  an affected function is linked into the binary, not that the CLI calls it.
  Nothing else in the CLI changed, and nothing in the app's own code.

### Fixed

- The release zip no longer carries AppleDouble (`._*`) entries: the app is
  zipped with `ditto --norsrc --noextattr`, so its signature survives unpacking
  with `unzip`. `make verify-release` refuses a zip that carries them.
- **`make verify-release` now checks the CLI bundled into the app.** It had no
  check on it at all, so an app built with no CLI inside, a development build of
  the CLI, or an older one would have been notarized and uploaded. The app's
  behaviour is the bundled CLI's, and a release build resolves that copy first, so
  this is the one thing that decides what the app does. The gate now requires the
  CLI to be present, `CLI_VERSION` to be a release tag, and the bundled binary to
  report exactly that tag. `CLI_BIN` also finds the CLI's release binary
  (`dist/<cli>-darwin-arm64`, which is what its `make package` leaves) before the
  development one, so building right after a CLI release no longer comes up empty.

## [0.1.5] - 2026-08-25

### Fixed

- Clicking a notification banner could start a second instance (two menu
  bar items, double polling): notificationd opens the app via
  LaunchServices by bundle identifier, and with more than one registered
  copy of the .app (dev build in `dist/`, `/Applications`) it may launch
  a different copy than the running one. The app is now single-instance
  at two layers: `LSMultipleInstancesProhibited` in Info.plist stops
  LaunchServices launches, and a startup guard exits with a stderr note
  when another instance is already running (covers direct binary exec
  and `open -n`)

## [0.1.4] - 2026-08-06

### Fixed

- Notifications reached Notification Center but showed no banner, unless the
  user changed the style to "Alerts" in System Settings. Without a
  `UNUserNotificationCenterDelegate` answering `willPresent`, macOS files a
  foreground notification silently — and a menu-bar app is frontmost more often
  than it seems, including at the exact moment "Send a test" is pressed. The
  app now asks for the banner explicitly, and for the entry in Notification
  Center too, so a warning missed while away from the desk does not vanish.

## [0.1.3] - 2026-08-03

### Added

- "Send a test" beside the notification switch. "No room has crossed the
  threshold yet" and "notifications are broken" look identical from the
  outside, and a warning nobody can test is a promise nobody can rely on.
- Settings says when the current configuration cannot fire at all — when the
  highest reading among the watched sensors sits below the threshold, that is
  worth stating rather than looking like a warning system that never warns.

## [0.1.2] - 2026-08-03

### Fixed

- Notifications could never arrive, and SensorLens did not appear in System
  Settings → Notifications at all. Permission was asked for at the moment an
  alert fired, so until a room had actually filled up nothing had been
  requested — leaving a switch that promised something the user could neither
  verify nor configure. Permission is now requested when the switch is turned
  on, which is also what puts the app in System Settings, and a switch left on
  from before is healed at launch.
- When macOS is refusing notifications, Settings says so and offers a way to
  the pane that undoes it, instead of showing a switch that is on and silent.

## [0.1.1] - 2026-08-02

### Fixed

- "Open SensorLens at login" could not be switched on. macOS reports
  `.notFound` for an app that has simply never been registered — which is every
  app, the first time — and the switch was disabled on the strength of it. The
  one attempt that would have settled the question was the one the interface
  refused to allow. A status that cannot tell "no" from "don't know" must not
  remove the control that would resolve it, so the switch is always live now and
  reports what actually happened.
- Failures from actions taken in Settings were only ever shown in the popover,
  so a switch that would not move explained itself somewhere the user was not
  looking. Settings shows them, with the underlying error verbatim.

## [0.1.0] - 2026-08-02

First release.

### Added

- Menu-bar readout of up to three chosen readings, selected per *device ×
  metric*, so one sensor can contribute only its CO2 while another contributes
  only its temperature. Kept deliberately separate from what the CLI collects:
  collect a whole house, show two numbers. The order is yours to set — the
  leftmost is the one seen without looking.
- Clicking the bar opens those same readings with the last six hours behind
  each, a trend arrow, and the window's min and max named beneath.
- Collection while the app runs, by ticking the CLI's `now --if-stale`. It polls
  only when the stored readings have aged past the interval, so the app collects
  when it is open — roughly halving the API spend against a round-the-clock
  daemon — and costs nothing when a daemon is collecting too. No coordination
  between the two, and nothing to keep in sync.
- "Open SensorLens at login" and "Keep collecting when this app is closed",
  which together decide how much of the day is recorded. The login switch reads
  the system's own state rather than remembering its own, and says so when macOS
  is waiting for approval.
- History window: Swift Charts time series per device × metric, with gaps drawn
  as gaps rather than smoothed over, and the export→import route named as the
  only way to fill them.
- CO2 threshold tinting (elevated / high, configurable) and an optional
  notification, sent once per room per crossing rather than on every reading.
  The alert covers every collected sensor, not just the ones on the bar, and
  names the room — with several meters, "CO2 is high" is not actionable on its
  own. Which sensors may warn is a setting: a bedroom filling up matters, a
  server rack may not.
- Settings showing today's API usage against the budget and what the current
  schedule projects, since exceeding the account limit surfaces as an
  authentication failure rather than a quota error.
- The bundled, Developer ID signed CLI is the trust anchor for binary
  resolution; the environment override is DEBUG-only. Installing the app is
  enough — there is no separate CLI to install.

[0.1.5]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.5
[0.1.4]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.4
[0.1.3]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.3
[0.1.2]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.2
[0.1.1]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.1
[0.1.0]: https://github.com/nlink-jp/sensor-lens-gui/releases/tag/v0.1.0
