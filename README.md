<div align="center">

<img src="screenshots/logo.png" width="96" alt="Saturn logo">

# Saturn

#### Your day and your web, in one window.

Productivity app with a browser built into it. Tasks, calendar, workspaces and web pages, in the same place.

[![Latest release](https://img.shields.io/github/v/release/38x83/Saturn-Releases?label=release&color=a970ff)](https://github.com/38x83/Saturn-Releases/releases/latest)
![Windows](https://img.shields.io/badge/platform-Windows-4c8bf5)
![Early version](https://img.shields.io/badge/status-early%20version-e0a03f)

[**Download**](https://github.com/38x83/Saturn-Releases/releases/latest) - [Features](#features) - [Install](#install) - [Shortcuts](#keyboard-shortcuts) - [Roadmap](#roadmap)

<img src="screenshots/dashboard.png" width="900" alt="The Dashboard: a greeting, the day in one sentence, open pages, today's tasks and events, and shortcuts">

</div>

## Why Saturn?
A day at the computer is spread over multiple pages, a calendar and a to-do list. Saturn puts them in the same window, with the same look. Open it and you see what is planned today and the pages you left opened from yesterday.

## Features

### Dashboard

- **Your day in one sentence**: the tasks due, the late ones and your next event
- The pages you left open, recent pages and bookmarks
- Shortcuts to the sites you open every day
- Today's tasks, checked off on the spot

### Browser

<p><img src="screenshots/browser.png" width="900" alt="The browser: tabs, bookmarks and the current workspace in the sidebar"></p>

- Tabs in the sidebar, bookmarks in groups, history and downlaods
- **Workspaces**: a name and its pages. Switch from *Studies* to *Personal* and the right tabs come back
- Your choice of search engine: Google, Ecosia, DuckDuckGo, Brave, Bing, Startpage or Qwant
- Runs on Chromium, through QtWebEngine

### Tasks and Calendar

<table>
<tr>
<td width="50%"><img src="screenshots/tasks.png" alt="Tasks: the late ones first, then today's, with their list and priority"></td>
<td width="50%"><img src="screenshots/calendar.png" alt="Calendar: a week of events, with the tasks of each day above"></td>
</tr>
</table>

- Tasks with a date, a priority, a note and lists
- Month, week and day views, with event reminders
- They work together: your tasks show up in the calendar, at their date

### Make it yours

<p><img src="screenshots/themes.png" width="900" alt="The Dashboard in four of the themes: Nord, Catppuccin Latte, Forest and Rosé Pine"></p>

- 20 dark and light themes, any accent color, and a mode that follows Windows
- Optional touches for the title bar: a gradient, a pattern, small hanging charms

<p><img src="screenshots/personalization.png" width="900" alt="Settings, Personalization: a starry title bar with a moon and a rocket hanging from it"></p>

### And Titan

<img src="screenshots/titan.png" width="130" align="right" alt="Titan, a small smiling planet with a ring">

A small planet that walks around Saturn's own pages, warns you when an event is close and cheers when you finish a task. It never covers a website, and it only comes if you invite it.

<br clear="right">

## Install

1. Download `Saturn-<version>-windows.zip` from the [latest release](https://github.com/38x83/Saturn-Releases/releases/latest).
2. Extract it where you want to keep it, but not in `%LOCALAPPDATA%\Saturn`: Saturn keeps its data there.
3. Run `Saturn.exe`.

Saturn then checks for new versions by itself. When it can, an update downloads only the files that changed.

> [!NOTE]
> Saturn is an early version, so expect a few rough edges. The app is not signed, so Windows may show a warning at the first launch. Each release comes with a `.sha256` file to check your download.

## Your data

There is no Saturn account. Your tasks, events, bookmarks, history and settings are files on your computer, in `%LOCALAPPDATA%\Saturn`. Saturn contacts GitHub to look for updates. Search suggestions, which send what you type to your search engine, are off by default.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+1` to `Ctrl+5` | Dashboard, Browser, Tasks, Calendar, Settings |
| `Ctrl+²` | Next module (the key above `Tab`), with `Shift` for the previous one |
| `Ctrl+B` | Shrink or expand the sidebar |
| `Ctrl+T` / `Ctrl+W` | New tab / close tab |
| `Ctrl+Tab` | Next tab |
| `Ctrl+L` | Address bar |
| `Ctrl+R` | Reload |
| `Ctrl+H` / `Ctrl+J` | History / downloads |

## Roadmap

- [-] Dashboard, Browser
- [-] Tasks, Calendar
- [-] Workspaces
- [ ] Interface in French
- [ ] Notes
- [ ] Repeated tasks and events, calendar import

## Credits

Built with [PySide6](https://doc.qt.io/qtforpython-6/) and QtWebEngine. Icons by [Lucide](https://lucide.dev).

## License

Saturn is free to use, but it is not open source. See [LICENSE](LICENSE).