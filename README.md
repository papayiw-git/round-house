# RoundHouse

[English](README.md) | [Thai](README.th.md)

RoundHouse is a mobile first housework prototype for organizing chores room by room. Each chore has a daily, weekly, or seasonal cycle, and the app shows which rooms are fresh, due now, or overdue.

Repository: https://github.com/papayiw-git/round-house  
Release: https://github.com/papayiw-git/round-house/releases/tag/v0.1.0

> Status: functional browser prototype plus overview board. `RoundHouse.dc.html` is the working app. `RoundHouse Overview.dc.html` embeds the same app across multiple states for design review.

## Screenshots

![RoundHouse design overview](screenshots/round-house-design-overview.png)

| Home | Room tasks | History |
| --- | --- | --- |
| ![RoundHouse home](screenshots/round-house-home.png) | ![RoundHouse room tasks](screenshots/round-house-room-tasks.png) | ![RoundHouse history](screenshots/round-house-history.png) |

## Deliverables

| File | Purpose | Required to run |
| --- | --- | --- |
| `RoundHouse.dc.html` | Working single app prototype with room list, task cycles, check in flow, history, empty state, and error state. | Yes |
| `RoundHouse Overview.dc.html` | Design overview that imports the working app into several screen states. | Optional |
| `support.js` | Design Component runtime required by the `.dc.html` files. | Yes |
| `README.md` / `README.th.md` | English and Thai documentation. | No |

## Core Features

- Organize chores by room across kitchen, living room, bedroom, bathroom, balcony, and storage room.
- Track daily, weekly, and seasonal cleaning cycles.
- Compute Fresh, Due now, and Overdue states from the last check in timestamp.
- Check a chore in as done, confirm the timestamp, show a success toast, and undo the last check in.
- Keep a history log with task, room, cycle, time, and `CHK` reference id.
- Switch between Thai and English, with the language saved in `localStorage`.
- Demo empty and error states from the menu.

## How To Run

1. Keep `RoundHouse.dc.html`, `RoundHouse Overview.dc.html`, and `support.js` in the same folder.
2. Open `RoundHouse.dc.html` in a modern browser.
3. For the most reliable font and runtime loading, serve the folder with a static server.

## Data And Mock Contract

The prototype runs fully in the browser and stores state in localStorage:

| Key | Purpose |
| --- | --- |
| `rh_lang` | Selected language |
| `rh_done` | Last check in timestamp by task id |
| `rh_hist` | Check in history entries |
| `rh_rec` | Running reference id counter |

The prototype ships with sample rooms and chores. Adding custom rooms and chores is not wired yet. There is no account system, sync, live notification service, or service worker in this version.

## License

MIT License. See [LICENSE](LICENSE).
