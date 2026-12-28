# Chronoboard Changelog

## 0.8.8

### Added

- Added Linkbar buttons that create notes from templates.
- Added Linkbar buttons that copy reusable text to the clipboard.
- Added note, template, and destination folder selectors to the Linkbar button editor.
- Added a Linkbar template folder setting with automatic Templater and Obsidian Templates folder detection.
- Added an option to match each Linkbar button border to its icon color.

### Changed

- Linkbar button fields now use a wider, consistent layout.
- Selector results now give clear hover, selection, and click feedback.
- The board now keeps its scroll position when it refreshes.
- Only the newest requested board refresh is drawn.
- Held resize handles can now move short time blocks.

### Fixed

- Linkbar note buttons now open the requested note instead of activating the file sidebar.
- Time-block drag feedback now stays visible during a move.
- Moving and resizing time blocks now use the correct draft position.

## 0.8.7

### Added

- Added a command that converts a Markdown task into a linked Chronoboard task note.
- Added a note choice when another note has the same name.

### Changed

- Changed the Chronoboard ribbon icon to a timer.

### Fixed

- Task conversion now keeps Tasks fields, tags, and block IDs.
- Task conversion now stops if Chronoboard cannot update the note frontmatter.
- New task notes now use vault-wide duplicate numbering.

## 0.8.6

### Added

- Added a configurable Linkbar for note and web link buttons.
- Added text, icon, and text-with-icon button displays.
- Added note search, an icon picker, icon colors, and automatic Iconic note icons.
- Added Linkbar button reordering by hold and drag.
- Added Linkbar context actions to copy, edit, insert, and remove buttons.
- Added task and time-block actions that add a task to the Linkbar.
- Added settings for scrolling, curved button corners, and Linkbar padding.

### Changed

- Linkbar note buttons now use an open note tab when one is available.
- The date control now has a fixed width and reduces long text to fit.
- Linkbar padding now controls equal outer spacing and button spacing without changing the Linkbar height.

### Fixed

- Active buttons now use readable text with light custom highlight colors.
- Highest-hour task labels now keep each task color.
- Note search results now support pointer and keyboard selection above the button manager.
- Removed duplicate Linkbar hover labels.
- Removed unsupported scrollbar properties and unnecessary `!important` style overrides.

## 0.8.5

### Fixed

- Restored the stylesheet in the Community Plugins release package.

## 0.8.4

### Fixed

- Chronoboard now keeps time-entry operations in a recovery journal until the next launch.
- Chronoboard now restores an add, update, or removal if shutdown interrupts or overwrites the frontmatter write.
- The `Saved` notice now waits for settings and task frontmatter writes to finish.

## 0.8.3

### Added

- Added a per-task time log grouped by week and day from Philip's contribution.
- Added a newest-first option to the time log.
- Added time-range tooltips for short or crowded time blocks from Philip's contribution.

### Fixed

- Time logs now ignore invalid and reversed time entries.
- Multiline time-block notes no longer break time-log tables.
- Large blocks with subtitles can show their time range when space is available.

## 0.8.2

### Added

- Added fuzzy search and week-view right-click task selection from the contributor pull request.
- Added a setting to order the task picker by status or alphabetically.
- Added monthly task, time block, active day, weekday, and duration statistics.
- Added day, week, month, year, and all-time statistics ranges.
- Added a task-share chart to the Stats dashboard.
- Added low and high color settings for activity heatmaps.
- Added daily heatmaps to the Week and Year statistics ranges.
- Added an option to color zero-hour heatmap days.

### Changed

- Reduced the task picker width and added clearer search guidance and spacing.
- The task picker now uses the same close button style and spacing as the Help modal.
- Replaced the mixed-period Stats view with a monthly activity dashboard.
- Statistics navigation and charts now adapt to the selected range.
- Monthly statistics now use a calendar heatmap instead of weekday bars.

### Fixed

- The totals rail now uses the selected Stats range in its title and task captions.
- Totals cards no longer shrink when the rail contains many tasks.
- Daily time-of-day bars now split blocks across each time range that they overlap.

## 0.8.1

### Added

- Added a green save confirmation three seconds after the last Chronoboard edit.

### Fixed

- Chronoboard now updates stored task paths when a task note or its folder moves.
- Chronoboard can recover a uniquely named task note that moved while Obsidian was closed.
- Path recovery no longer starts a second render while the board is rendering.
- Task path repair now removes duplicate stored paths and keeps the selected task active.
- Chronoboard now saves settings and task frontmatter edits in order when changes happen quickly.

## 0.8.0

### Added

- Added a CSV export modal with a date range, task selection, per-task totals, a saved vault folder, and duplicate-file validation.
- Added an `Export tracked time as CSV` command.
- Added compressed CSV output with tasks in columns, dates in rows, and totals in the second row.

### Changed

- The question mark and the `Open Chronoboard guide` command now show help in a modal.
- The `Stats`, `Task`, and `Totals` controls now use the accent color only when they are active.
- The Stats control now returns to the week view when it is selected again.
- Export tasks are now sorted from most tracked time to least tracked time.

### Fixed

- Chronoboard no longer creates a getting started note or a changelog note in the vault.
- Chronoboard no longer opens a guide or changelog during startup.
- The export task list now updates only after the user selects a date.
- Removed divider lines from the CSV export modal.

## 0.7.0

### Added

- Managed vault notes for:
  - `Getting Started With Chronoboard`
  - `Chronoboard - Changelog`
- Command palette actions for opening the guide and changelog
- Toolbar help button for opening the Chronoboard guide
- Time entry note template support
- Better onboarding guidance around status frontmatter and task setup

### Improved

- Time entry notes can be renamed safely and reopened through Chronoboard entry IDs and aliases
- Totals sorting control now supports multiple sort modes through a compact icon trigger
- Documentation and onboarding flow for first install and plugin updates
- Header totals presentation in Chronoboard summary and week views

### Fixed

- Time entry note creation no longer duplicates conflicting frontmatter keys from templates
- Deleted time entry notes now correctly show `Create time entry note` instead of `Open time entry note`
- Template note resolution now supports normal Obsidian-style paths with or without `.md`

### Clarified Interactions

- Double click a time block to remove it
- Hold and drag a time block to move it
- Use `Ctrl+Z` or `Cmd+Z` to undo block creation or removal
- Removing a task from the left rail does not remove existing tracked time from the board

### Release visuals

![Daily totals sort header](assets/releases/0.7.0/daily-total-sort-header.png)

![Week day totals header](assets/releases/0.7.0/week-day-totals-header.png)

![Command palette actions](assets/releases/0.7.0/command-palette-actions.png)

## 0.6.2

### Added

- Managed vault notes for:
  - `Getting Started With Chronoboard`
  - `Chronoboard - Changelog`
- Command palette actions for opening the guide and changelog
- Toolbar help button for opening the Chronoboard guide
- Time entry note template support

### Improved

- Time entry notes can be renamed safely and reopened through Chronoboard entry IDs and aliases
- Totals sorting control now supports multiple sort modes through a compact icon trigger
- Documentation and onboarding flow for first install and plugin updates

### Fixed

- Time entry note creation no longer duplicates conflicting frontmatter keys from templates
- Deleted time entry notes now correctly show `Create time entry note` instead of `Open time entry note`
- Template note resolution now supports normal Obsidian-style paths with or without `.md`

### Clarified Interactions

- Double click a time block to remove it
- Hold and drag a time block to move it
- Use `Ctrl+Z` or `Cmd+Z` to undo block creation or removal
- Removing a task from the left rail does not remove existing tracked time from the board
