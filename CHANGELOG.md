# Changelog

## [0.2.0] - 2026-12-01

### Added
- A "Serves with" dropdown on each volunteer lists everyone else alphabetically, so you can link people who always serve together (such as a husband and wife). Linked people appear as chips you can remove, and groups of three or more work too.
- Auto-fill now places linked volunteers together. They go on the same shift in roles they're trained for, or the whole group sits that shift out.
- The Schedule tab warns when a linked group is split, for example after placing one person by hand.
- Project cards on the home page show the event dates, how many positions are still open (or "Fully staffed"), and flags for shifts that can't be fully staffed or groups that are split.
- Projects can have optional event start and end dates, set from Edit on the home page or on the Setup tab. If you leave them blank, the dates are read from the shift titles.
- Finished events move into a collapsed "Past events" section, and upcoming events are listed soonest first.
- Each project card has Edit, Duplicate and Delete. Duplicate copies the shifts, positions and volunteers but clears availability and assignments, then opens the copy on the Setup tab.
- The home page reminds you to save a backup if you never have, or if you've made changes since a backup that's a day or more old. It also shows when you last backed up.

### Changed
- Callboard now opens on the projects page when you open it fresh. Refreshing the page keeps you on the same project and tab.
- The home page header has a larger logo and wordmark, a new tagline, and a divider line, and the New project button lines up with the logo.
- A project's progress bar is amber until every position is filled.

## [0.1.8] - 2026-11-19

### Added
- Callboard has a new logo, a board of schedule slots with one open slot, shown beside the name on the home screen.
- The logo appears on every project page as a button that takes youback to all projects.
- The browser tab now shows the new logo as its icon.

### Changed
- The colors are now a deeper blue with soft gray backgrounds in light mode and charcoal in dark mode.
- Dark mode uses al ighter blue for buttons and highlights so they stay readable.
- The "All Projects" link now shows the logo beside the text.
- Mobile browser bars now match the blue theme color.

## [0.1.6] - 2026-11-17

### Added
- Callboard now holds multiple projects, one per event, each with its own volunteers, shifts, positions and schedule.
- You can start a project from a Christmas Eve or VBS template, a blank project, or a copy of an earlier project.
- You can start a project from a form-export CSV, and its shifts, positions and volunteers are set up for you, with a preview before you create it.
- A Setup tab lets you edit each shift's title, details, time, chip label and form match text.
- The Setup tab also lets you edit each position's name, the role it needs, and which shifts it's needed on.
- You can import volunteer responses by dropping `.eml` files anywhere on a project page, choosing files, or pasting the email text.
- You can import volunteer responses from PDF files that contain selectable text.
- You can import volunteer responses from CSV form exports, one volunteer per row.
- A review screen after every import lets you fix names, availability, roles and preferences before adding anyone.
- Someone who is already on the list is updated by an import instead of being added twice.
- Clear messages explain scanned PDFs, unreadable files and CSV columns that don't match the form.
- Each volunteer now has 1st, 2nd and 3rd role choices, a max number of shifts, notes and partial availability.
- A "Fill empty positions" button balances shift counts, respects max shifts and favors preferred roles.
- Dropdowns list only volunteers who are trained and available, show "(1st choice)" style hints, and hide anyone already placed in that shift.
- Warnings appear for shifts that can't be fully staffed, volunteers booked past their max, and assignments that no longer match.
- A shifts-per-volunteer tally sits beside the schedule.
- You can save a schedule as CSV and print it.
- Undo is available after clearing, removing or importing.
- You can save a backup of all projects and restore it later.

### Changed
- Volunteer qualifications are now role groups (Stationary, Wireless, Dolly, Jib, Shading, Lyrics, PPT) instead of one box per camera.
- The color scheme changed from green to blue, with neutral grays in light and dark mode.
- The starter project now uses fictional volunteer names.
- The app is now named Callboard, and the backup file is now `callboard-backup.json`.
- Data from the earlier single-event version is converted automatically the first time you open Callboard.

### Fixed
- Saving a CSV or backup now works as a normal browser download when the page is hosted outside claude.ai.

### Removed
- The serif typeface is gone, and the whole interface now uses Instrument Sans.

---

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
