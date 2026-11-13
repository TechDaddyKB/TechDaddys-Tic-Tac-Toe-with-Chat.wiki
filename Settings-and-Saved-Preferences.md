# Settings and Saved Preferences

**🎨 Make It Yours**

The app has a small notebook where it writes down your choices, so it remembers them next time.

## What it remembers ✅

- your Twitch channel name
- your colors
- whether the board is shown or hidden
- your chat vote time
- your concede phrases
- where your linked board file is
- the board's private web address (used by OBS)

## What it forgets on purpose ❌

- **Your Twitch login.** You log in again each time you open the app. That's safer: your login never sits in a file.
- **Scores.** They reset when you close the app.

## Where the notebook lives

You usually never need to open this file.

| System | Location |
| --- | --- |
| Windows | `%LOCALAPPDATA%\techdaddy-tictactoe\settings.json` |
| Linux | `~/.config/techdaddy-tictactoe/settings.json` (or inside `$XDG_CONFIG_HOME` if you set it) |

> [!TIP]
> **Starting over:** close the app and delete `settings.json`. The app makes a fresh one next time. You'll need to redo **Install HTML…** and update your OBS URL, because the board's private address changes.

## Updating keeps everything

When you update to a new version, extract it into a new folder and open it. Everything above carries over. See [Download and Install → Updating](Download-and-Install#-updating-to-a-new-version).

---

⬅️ **Back:** [Colors](Colors)
