# Developer Guide

**🧑‍💻 For Developers**

You don't need this page to **use** the app. It's for people who want to build or change it.

The full guide lives in the repository at [docs/DEVELOPMENT.md](https://github.com/TechDaddyKB/TechDaddys-Tic-Tac-Toe-with-Chat/blob/main/docs/DEVELOPMENT.md). It covers:

- requirements: Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- running from source: `uv sync --locked` then `uv run vtuber-tictactoe`
- checks: `make check`, `make format-check`, `make tests`
- native builds: `make build-linux`, `make build-windows`
- the browser and GUI self-tests
- how releases are published by CI

## How the pieces talk (quick picture)

```text
Twitch chat ──IRC (read-only)──▶ Controller (Qt desktop app)
                                   │ serves http://127.0.0.1:18765/overlay/<token>
                                   │ and  …/overlay/<token>/state  (JSON)
                                   ▼
                       Board HTML (VTube Studio Web Item / OBS)
                       polls /state every 250 ms and fades out
                       if the controller stops answering for ~2.5 s
```

- The board template is `src/vtuber_tictactoe/assets/overlay.html`. **Install HTML…** replaces `__STATE_URL__` in it with the controller's private state URL.
- The server only answers requests whose `Host` is `127.0.0.1:<port>`.
- Settings are stored as JSON. See [Settings and Saved Preferences](Settings-and-Saved-Preferences).
