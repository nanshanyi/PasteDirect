# Changelog

[简体中文](CHANGELOG.md) | English

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [4.1.0] - 2026-12-10

Pinned items move out of the list and into a bar on the left of the panel: frequently used clips no longer take up the first screen of the list, which now always starts with your latest copy. Please report any problems at https://github.com/nanshanyi/PasteDirect/issues

### Pinned bar
- Pinned items are tucked into a bar on the left, showing a pin, a vertical "Pinned" label, the count, source app icons and a disclosure arrow. Hover it to list every pinned item immediately; click to expand them into cards and click again to collapse; the cards and the orange background animate together.
- Hold ⌥: when collapsed a popover lists the pinned items as ⌥1–⌥9, and when expanded the numbers appear directly on the cards — press a number to paste. ⌘1–⌘9 now numbers only visible items that aren't pinned, so the two sets never overlap.
- New setting "Show pinned items when opening the panel": when on, pinned items are expanded every time the panel opens; when off (default) they stay in the bar until you click it.
- When every item is pinned and the bar is collapsed, the list stays empty but the bar is still shown, so the "No history yet" empty state no longer appears by mistake.

### Changed
- The panel and its first page of data are prepared at launch, so opening the panel for the first time no longer queries the database and builds cards inside the slide-in animation — the animation no longer stutters at the start.
- Panel corner radius is now 26 (matching macOS 26 windows) instead of 32; the pinned group background is concentric with the cards (18 + 8 = 26), uses a light fill when collapsed, and deepens when you hover the bar.
- Card numbers now update while you scroll with ⌘ / ⌥ held, so cards that scroll into view carry their number right away.
- The settings window now moves to the active Space before it appears; previously, opening it from another desktop left it hidden on the old one.
- `Tab` / `⇧Tab` now switch focus between the search field and the card list, keeping your search. Clicking a blank part of the panel ends search editing and returns focus to the list, so the arrow keys and Delete reach the cards again.
- Short text is now enlarged by how many lines it takes to lay out (20 pt for a single line, 16 pt for up to two, 13 pt otherwise) instead of by character count, so a long Chinese sentence no longer fills a card with oversized text; the measuring width is fixed, so resizing the panel doesn't change the size.
- The path below a link card's domain is now split on `/`, decoded into readable text, with the last segment emphasised and the query and fragment shown in a lighter colour.

### Fixed
- Fixed the whole card turning transparent when a rich-text item had a fully transparent background.
- Fixed the longest line in the preview being wrapped early by accounting for the line fragment padding.
- Fixed the delete animation being interrupted when more items were loaded to fill the list.

## [4.0.0] - 2026-11-27

PasteDirect 4.0: the interface has been rebuilt from the ground up and updates now happen inside the app. Everything from both betas (beta1 / beta2) is included in this release. Please report any problems at https://github.com/nanshanyi/PasteDirect/issues

### A brand-new UI
- The main panel is completely redesigned: card headers take their colour from the source app, hover lift and selection outlines are clearer, and pinned items get their own group apart from regular history, with a stronger fill and outline.
- The search field, preview popover and settings page now share one visual language; dark and light appearances are tuned separately, so switching themes no longer causes colour jumps.
- The panel's corner shadow is no longer cut off by the window edge, and no hard right-angle edges appear outside the rounded corners.

### In-app automatic updates
- Powered by [Sparkle](https://sparkle-project.org/): when a new version is available you can download, install and relaunch right inside the app — no more downloading the dmg and dragging it into Applications.
- New "Automatically download updates": updates download silently in the background and install when you quit the app. You can still skip a version.
- The v3.5 "check on launch" and "ignored version" settings migrate automatically — nothing to reconfigure.

### Smoother everyday use
- Filter the list by type from the toolbar (All / Text / Link / Image / Colour), with counts for each type. Links and colours are tagged when an item is saved, so filtering and counts are answered directly by the database and stay fast with large histories (existing history is tagged automatically on first launch after updating).
- Open links straight from a card: choose "Open in Browser" in the right-click menu, or hold ⌘ and click the card (the pointer turns into a hand while ⌘ is held).
- Colour detection supports hex values starting with `#` or `0x` (3, 6 or 8 digits) as well as `rgb()` / `rgba()` / `hsl()` / `hsla()`; ordinary text such as `123456` or `deadbeef` is not mistaken for a colour. "Paste as Plain Text" only normalises hex values to `#RRGGBB`; rgb / hsl values are pasted as written.
- Pin or delete straight from a hovered card; pinning and unpinning now animate the card into its new position.

### List and performance
- The list now resumes from your position when scrolling: clips copied while paging through no longer cause entries to be skipped or shown twice.
- List queries use cursor pagination, duplicate handling uses a unique index, the UI uses a diffable data source, and ordering uses an index covering the sort columns — the longer your history, the bigger the difference when opening and scrolling.

### Fixed
- Fixed new clips not being saved after "Clear All Data"; the database is checked and repaired on launch, so no need to delete data or reinstall after updating (cleared history does not come back).

## [3.5.0] - 2026-07-31

### Added
- Pin clipboard items: pin frequently used items from the right-click menu. Pinned items always stay at the top of the list and are exempt from history expiration cleanup.
- The "Always paste as plain text" toggle now works: when enabled, pasted text has its formatting stripped.

### Changed
- Tidied up storage locations: the database, images, and ignore list have moved from the sandbox Documents folder to the more semantically correct Application Support (migrated automatically in-app, no manual steps needed).
- Smoother image preview loading: decoding of large originals moved to a background thread.
- The right-click menu is now rebuilt each time it opens, so "Paste to X" always shows the correct target after switching the frontmost app.

### Fixed
- Fixed identical content being recorded again after a restart, with old entries that couldn't be deleted (now uses a stable content hash for deduplication).
- Fixed built-in password apps (e.g. Passwords, Keychain Access) losing their ignore protection after the second launch.
- Fixed search keywords containing `%` or `_` being treated as wildcards and matching unrelated content.
- Fixed image text recognition (OCR) not retrying within the same session after an occasional failure.

## [3.4.0] - 2026-06-22

### Added
- Live Text support in image preview: select and copy text directly from images while previewing, just like the system "Live Text" in Photos; phone numbers, URLs, and more are tappable. Complements image OCR — OCR makes in-image text searchable, while Live Text lets you grab text on the fly while viewing.

### Changed
- Much smaller image storage: copied images (especially screenshots, Preview, Finder, and other sources that only offer uncompressed TIFF) are now losslessly re-encoded to PNG before being saved, typically shrinking disk usage by an order of magnitude.
- Image preview now scales to the original aspect ratio exactly, matching the system preview — no more stretching or letterboxing; preview images also get rounded corners.
- Increased the preview panel's maximum size, while it now shrinks automatically to fit the current screen's visible area and the main panel height, so large images are clearer without going off-screen.
- The storage size shown in Settings now includes the externally stored original image files, reflecting actual disk usage.
- Reworked image storage to slim down the database: original images are now stored as standalone files while the database keeps only thumbnails, loading originals on demand. Database size, memory usage, and list load times all improved, and copying large images no longer slows down the history list. Deleting an image also removes its original file, and disk space is reclaimed automatically after expired-item cleanup.
- Tuned the preview panel height and the minimum display size for small images, so small images are no longer shrunk too much and the overall panel is more compact.

## [3.3.0] - 2026-06-05

### Added
- Image OCR text recognition and search:
  - Text in copied images is recognized automatically (on-device via Vision, Chinese + English, offline).
  - Search matches text inside images, so image content is searchable too.
  - New "Copy Text" and "Paste Text to Frontmost App" entries in the image context menu.
  - New "Automatically recognize text in images" toggle in Settings (on by default).

### Changed
- Showing the panel no longer interrupts your current work: it no longer steals focus from the frontmost app, in-progress inline editing is preserved, and you can paste directly.
- Smoother paste experience: on double-click/Enter paste, the close animation now plays fully before writing to the clipboard, removing the abrupt "no animation, list jumps instantly" feel.

## [3.2.0] - 2026-05-19

### Added
- Panel height is now resizable by dragging the top edge, with elastic bounce-back when released out of range.
- Panel height is saved automatically and restored on next launch.
- New "Panel" section in Settings with an option to reset the panel height.

### Changed
- Panel content scales dynamically with height; compact layout kicks in automatically for small panels.
- Improved tag alignment in normal mode.

## [3.1.3] - 2026-05-10

### Added
- In-app update check, with automatic update checks and the option to skip the current version.

### Fixed
- Fixed the Settings window not being centered on first open.

### Changed
- Improved permission configuration.

## [3.1.2] - 2026-05-08

### Added
- Brand-new custom search bar with inline filter tags.
- Guidance prompt shown when there is no history or no search results.

### Changed
- Dark mode support.
- When the search bar is focused, Esc now closes the filter popover first.
- Refined top padding on the Settings page.

## [3.1.0-beta] - 2026-04-29

### Fixed
- Swift 6 concurrency compatibility fixes.
- Fixed known issues.

### Changed
- Code quality improvements.
- Documentation updates.

## [3.0.0] - 2026-04-20

### Added
- Clipboard content preview.
- Multi-language localization support.

### Changed
- Rewrote the popup logic for smoother interaction.
- Refactored the code architecture for better overall performance.

## [2.4.0] - 2026-04-09

### Added
- New multi-dimensional filter panel: filter by type (text/image/color), source app, and time range in combination.
- The search bar shows the active filters as tags.

### Changed
- Database queries now support predicate pushdown, filtering at the SQL layer to reduce memory overhead.
- Color extraction results are cached to avoid repeated parsing.
- Reworked pagination; state management consolidated into a single source of truth in DataStore.

### Fixed
- Fixed records being skipped due to pagination offset drift after deleting data.
- Fixed redundant database scans caused by in-memory filtering during color-filter pagination.
- Fixed pagination requests potentially interrupting search before first-screen data returned.
- Fixed the inability to continue loading after a load failure.

## [2.3.1] - 2026-02-03

### Added
- Quick paste.

## [2.3.0] - 2026-01-29

### Added
- Hex color support.

### Changed
- Added self-signing to avoid re-granting Accessibility permission after every update.

## [2.1.1] - 2025-12-11

### Fixed
- Scroll back to the start position when new clipboard content is added.

### Changed
- Unified the status bar icon with the app icon; added a list selection animation.

## [2.1.0] - 2025-10-09

### Changed
- Maintenance and improvements.

## [2.0.1] - 2025-09-29

### Added
- Brand-new app icon.

### Changed
- Full adaptation to the new macOS 26 UI.

## [2.0.0] - 2025-09-28

### Changed
- Full adaptation to the new macOS 26 UI.

## [1.5.0] - 2024-12-27

### Added
- TIFF format support.

> ⚠️ This release changed the database schema. Users on older versions should uninstall and reinstall, or clear data before installing over the top.

## [1.4.6] - 2024-10-31

### Added
- Quickly delete a selected item with the Backspace key.

## [1.4.5] - 2024-08-30

### Fixed
- Fixed an HTML type display issue.
- Fixed the launch-at-login toggle being inverted.

### Changed
- Added do-catch error handling; code cleanup.

## [1.4.3] - 2024-08-22

### Fixed
- Various bug fixes.

## [1.4.2] - 2024-08-09

### Fixed
- Fixed an error when pasting directly with Enter.

## [1.4.1] - 2024-07-30

### Fixed
- Filter out whitespace characters.

## [1.4.0] - 2024-07-24

### Changed
- Maintenance and version updates.

## [1.3.1] - 2024-07-15

### Changed
- Code cleanup.

[4.1.0]: https://github.com/nanshanyi/PasteDirect/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/nanshanyi/PasteDirect/compare/v3.5.0...v4.0.0
[3.5.0]: https://github.com/nanshanyi/PasteDirect/compare/v3.4.0...v3.5.0
[3.4.0]: https://github.com/nanshanyi/PasteDirect/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/nanshanyi/PasteDirect/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/nanshanyi/PasteDirect/compare/v3.1.3...v3.2.0
[3.1.3]: https://github.com/nanshanyi/PasteDirect/compare/v3.1.2...v3.1.3
[3.1.2]: https://github.com/nanshanyi/PasteDirect/compare/v3.1.0-beta...v3.1.2
[3.1.0-beta]: https://github.com/nanshanyi/PasteDirect/compare/v3.0.0...v3.1.0-beta
[3.0.0]: https://github.com/nanshanyi/PasteDirect/compare/v2.4.0...v3.0.0
[2.4.0]: https://github.com/nanshanyi/PasteDirect/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/nanshanyi/PasteDirect/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/nanshanyi/PasteDirect/compare/v2.1.1...v2.3.0
[2.1.1]: https://github.com/nanshanyi/PasteDirect/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/nanshanyi/PasteDirect/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/nanshanyi/PasteDirect/compare/v2.0...v2.0.1
[2.0.0]: https://github.com/nanshanyi/PasteDirect/compare/v1.5.0...v2.0
[1.5.0]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.6...v1.5.0
[1.4.6]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.5...v1.4.6
[1.4.5]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.3...v1.4.5
[1.4.3]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/nanshanyi/PasteDirect/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/nanshanyi/PasteDirect/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/nanshanyi/PasteDirect/compare/v1.3...v1.3.1
