PolarisCode is a native code and text editor for Windows and Linux, written in Rust with GPUI and Ely components. It is built for long editing sessions: a fixed activity rail, a file explorer and Git panel, a row of editor tabs, and a single large editor area, without accounts, telemetry or a browser runtime.

The editor covers the work around the text as well as the text itself. The explorer opens files and folders, remembers recent projects and restores a session; tabs can be reordered, pinned, previewed and closed with an unsaved-changes prompt. Git status appears beside the tree, with staging, commits, diffs and recent history. A separate remote workspace connects over SSH and SFTP, with a remote file tree, editor tabs, an SSH terminal and a performance panel for CPU, memory, disk and network. The database workbench spans SQLite, PostgreSQL, MySQL and ODBC: schema browsing, editable tables, query results and a SQL console.

The interface is theme-driven. Fourteen built-in themes and custom themes set the editor, syntax colours, backgrounds and glass; UI and code fonts have independent families and size presets. The glass treatment carries across the main window, settings, syntax plugins, remote workspaces and the database view. Language support includes syntax plugins, diagnostics, completion, hover and go-to-definition through a local LSP client, plus workspace search, symbol outlines and multi-cursor editing.

PolarisCode is open source under the MIT licence at [GitHub](https://github.com/WeiyangPro/PolarisCode).

![PolarisCode editor](editor.png)

![Database workbench and SQL console](database.png)

![Appearance settings and themes](themes.png)
