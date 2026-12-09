# Changelog

All notable changes to MitiBar are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and MitiBar follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.2] - 2026-12-09

### Fixed

- The Linux AppImage builds again. The packaging tool now refuses an AppRun that other users
  cannot run, so the release build sets its mode to 0755 first.

1.1.2 ships the 1.1.1 changes below; 1.1.1 was tagged but not released because the Linux
package did not build.

## [1.1.1] - 2026-12-09

### Changed

- MitiBar now uses jiff 1.0 for the clock and time zones. Nothing changes on screen.
- nepdate and nepdate-patro 1.0.0, the first stable release of the date and calendar
  libraries.

### Security

- serde_json 1.0.157 and url 2.5.9, which fix published advisories in JSON parsing and URL
  handling.

## [1.1.0] - 2026-11-10

### Added

- Settings, About can download and install a newer version in one click on Windows, macOS and
  Linux. The download is checked against a minisign signature made by the release workflow, and
  the running copy is replaced only after the signature matches. Without the signing key, or for
  a `.deb` install, About keeps the release page as before.
- Settings, About has a Check for updates button. Only that button connects to the internet: it
  asks GitHub for the latest version number and, when a newer one exists, a Download button
  opens its release page.
- Settings, About has an optional Check for updates automatically switch, off by default. When it
  is on, MitiBar checks when Settings opens, at most once a day, and stays silent when offline.

### Fixed

- Starting a newer MitiBar while an older one runs now ends the older one and keeps the newer,
  instead of leaving the older one running.
- Launch at login no longer keeps starting an older copy left on disk. At start, a login entry
  that points at an older version of MitiBar is moved to the running copy.
- The tray icon comes back after Explorer restarts, which can happen after sleep, hibernation or
  a display change. Before, the icon was gone or stuck on an old day until MitiBar restarted.
- The date in the tray and the bar updates as soon as the PC wakes or the screen turns back on,
  and after the system time changes, instead of up to a minute later.
- In the month grid, the AD day in today's tile no longer touches the tile's border.

## [1.0.0] - 2026-10-30

The first stable release. Settings files from the betas carry over, and untouched default lines
move to the new ones. The Windows and macOS builds are not code-signed yet; every download has a
SHA-256 sum in `SHA256SUMS` and a build attestation that `gh attestation verify` checks.

### Added

- The converter has a Copy button next to each result. It reads Copied for a moment, and Ctrl+C
  (Cmd+C on macOS) copies the result whose button has the focus.
- Settings has a swap button between the Top line and Bottom line cards. It exchanges the two
  lines together with their Bold setting.

### Changed

- The bundled fonts are subsets, which makes the app about 0.6 MB smaller (the binary 5.1 % and
  the installer 3.9 % below 0.2.0-beta.3). Nothing drawn changes. A new string with a character
  outside the kept ranges needs the subset widened (see `ui/fonts/README.md`).
- Today in the month grid is a tile inset from the cell's edges, with a soft vermillion fill, a
  vermillion border and a bold vermillion numeral, instead of a disc touching the next cell. The
  year and decade views use the same tile for this month and this year.
- The bar's default lines are the weekday and AD date on top, regular, and the BS date below,
  bold. A settings file that still holds the old defaults exactly moves to the new ones; a file
  with lines you chose keeps them.
- The presets are Default, Date and time, Minimal and All. A preset sets both lines and both Bold
  settings. Minimal is one bold line, and All shows every field once.

### Fixed

- The bar hides when the app in front goes full screen in place, such as F11 in a browser or a
  video's full-screen button, and comes back when it leaves full screen. Before, it only hid when
  a window that was already full screen came to the front. Switching "Hide over full-screen apps"
  on takes effect at once.
- Switching the theme from Light or Dark back to System follows Windows again, and keeps
  following it when Windows changes between light and dark mode.
- The Settings window shows the app icon in its title bar and on the taskbar.
- Settings opens fully inside the screen's work area when the popup is low on the screen, instead
  of partly under the taskbar.
- Reset to default restores both Bold settings as well as the two lines.
- In Nepali, the number of days to the next holiday uses Devanagari digits, in the popup's footer
  and in the upcoming holidays list.

## [0.2.0-beta.3] - 2026-10-30

A second beta with the new app icon and a tidier Settings window, converter and menus. Still
unsigned on Windows and macOS, and the idle memory, CPU and cold-start targets are not confirmed on
a quiet machine yet.

### Added

- The app icon is the chosen today-ring patro in the light colourway. The tray shows the same
  drawing for each day in the light or dark colourway, with Devanagari digits in Nepali.

### Changed

- Settings shows the bar's top and bottom lines as two cards, each with its own Add field, chips
  and Bold switch.
- The Settings entry uses a gear icon in the popup, the tray menu and the bar's menu.
- The converter has one selector for BS to AD, AD to BS and Days, with its fields in two aligned
  columns and the result in its own box.
- The bar's menu and the tray menu share one grouping, with rules between groups and Quit on its
  own.

## [0.2.0-beta.2] - 2026-10-30

The first release from this repository, unsigned on Windows and macOS. Settings and behaviour may
still change before 0.2.0. The idle memory, CPU and cold-start targets are not confirmed on a quiet
machine yet. The `v0.2.0-beta.1` tag has no release: its release workflow stopped at the SBOM
step, and this version carries the same app.

### Added

- Bar lines are built from a chosen set of tokens: weekday in long or short form, BS day,
  month and year, the BS and AD dates, tithi, the time and its zone. Settings shows a live
  preview.
- Each bar line has its own bold switch.
- The time zone is shown in short form by default, such as `SGT 10:11 AM`, with a long-form
  option. Zones the time zone database names only by offset get their common name when there is
  one, such as SGT, NPT, MYT, GST and AST.
- The bar hides while a full-screen app is in front, and returns when it ends. A switch in
  Settings turns that off.

### Changed

- MitiBar has its own repository and version line. It depends on the published `nepdate` and
  `nepdate-patro` crates.
- A new install shows the weekday and BS date on the top line, the AD date on the bottom line,
  and no time. An existing settings file keeps its choices.
- macOS shows the bar's top line as the menu-bar title.
- The converter inserts the date separators as digits are typed, and accepts typed or pasted
  separators.

### Fixed

- The bar no longer stops responding after the settings window has been open while other apps
  were used. A state borrow was held while the popup hid, so the next borrow panicked.
- Settings is modal for the bar: a click on the bar or the tray brings the settings window
  forward instead of acting behind it.
- The popup opens on the monitor with the bar, not always on the primary monitor.
- The bar's right-click menu opens above the bar and flips inside the work area.
- The bar width follows its content when a token is removed.
- Switching the theme with the popup open repaints the whole window.
- The bar no longer raises itself over its own right-click menu.
- A global shortcut the system refuses is logged once, with the key combination.

## [0.1.0-beta.1] - 2026-10-23

First public pre-release, unsigned on Windows and macOS. Behaviour and settings may still change
before 0.1.0. The idle memory, CPU and cold-start targets are not confirmed yet: the last
measurements ran on a loaded machine ([benchmarks](https://github.com/sanamhub/nepdate-rust/blob/main/docs/benchmarks-widget.md)).

### Added

- Tray icon and menu: Open, Copy today (BS), Copy today (AD), Show bar (Windows), Settings and
  Quit, translated into Nepali.
- Floating bar on Windows: a small rounded pill with two lines you choose, such as the weekday,
  time, an extra clock, the BS date and the AD date. Drag it anywhere, lock it, or snap it to the
  taskbar's centre line. A click toggles the popup; right-click opens its menu.
- Popup with rounded corners on Windows 11: today's BS long date, weekday, AD date and clocks for
  the local zone and one extra IANA zone. It hides when it loses focus and on Escape, unless it is
  pinned.
- Month grid with AD days, tithi, event dots and holiday colours. Click the month title to zoom
  out to the year and decade views. A day tooltip, Go to date (Ctrl+G, BS or AD) and the next five
  holidays.
- Day detail with tithi, holiday, events and Copy BS / Copy AD.
- Converter for BS to AD and AD to BS, plus the number of days between two dates.
- Settings window: language, theme, launch at login, clock format, seconds, extra time zone, the
  bar and its line editor, and the global shortcut. Changes apply at once and are saved
  atomically, with a Saved note.
- Global shortcut to toggle the popup: Win+Shift+N on Windows, Cmd+Shift+N on macOS,
  Super+Shift+N on Linux X11. Not available on Wayland.
- Keyboard use: Tab and Shift+Tab follow the visual order, arrows move around the grid, and every
  focusable control shows a focus ring.
- Nepali digits in the year box and Copy AD when the language is Nepali, like Copy BS.
- Single instance: a second launch opens the running instance's popup and exits.
- Software rendering only, so no OpenGL or GPU driver is loaded.
- App icon: a calendar page with "सं".

