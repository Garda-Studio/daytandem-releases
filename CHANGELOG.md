# DayTandem releases

## DayTandem 0.4.15

The time zone and desktop feature tips now correctly list Windows and Linux. The Linux package description has also been corrected.

## DayTandem 0.4.14

- Error messages say, in the interface language, what failed and what to do next, with a hint to send a problem report when the cause is unknown. Raw technical error text is no longer shown.
- If the data file cannot be read, DayTandem keeps it aside as `planner.sqlite3.broken-*` in the data folder, starts with an empty planner and shows a notice that offers to restore the latest backup. The notice stays until it is closed.
- Startup no longer fails on stale temporary files or unreadable recovery archives.
- Clear, Reset and Import keep a protected recovery copy that routine snapshots never replace.
- Google Calendar: a calendar that is no longer shared no longer breaks every sync, and a selected calendar that is hidden in Google keeps syncing.
- Right-click in text fields shows the usual copy and paste menu; dropping a task into a list places it after the last visible task.
- Right-to-left languages: dividers, panel resizing and arrow keys follow the screen direction. Undo after a layout change restores only the layout.
- Ticking a task updates it in place instead of redrawing the whole window.
- Linux (for the coming Linux builds): Google tokens are kept in the Secret Service keyring, a locked keyring no longer disconnects Google Calendar, autostart entries use the current executable path, and the Wayland always-on-top limit is explained.

The Microsoft Store edition receives updates through Microsoft Store. Direct Windows installations use the signed GitHub update channel. This release contains Windows x64 packages; Linux packages will follow.

## DayTandem 0.4.13

- Microsoft Store edition: when an update is available, "Open Microsoft Store" now asks in an in-app dialog before DayTandem saves and closes, instead of closing right away.
- Direct installations: the update dialog shows download progress as percent and megabytes ("44% · 2 MB / 4.6 MB").

The Microsoft Store edition receives updates through Microsoft Store. Direct Windows installations use the signed GitHub update channel. This release contains Windows x64 packages.
