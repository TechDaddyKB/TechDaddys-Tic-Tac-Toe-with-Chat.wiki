# Troubleshooting

**🛠️ Help**

Find your problem below and try the steps **in order**. Most problems get fixed in the first two or three.

- [The board is blank or invisible](#the-board-is-blank-or-invisible)
- [The board works in a browser but not VTube Studio](#the-board-works-in-a-browser-but-not-vtube-studio)
- [The board is blank in OBS](#the-board-is-blank-in-obs)
- [There's a box behind the board](#theres-a-box-behind-the-board)
- [I can't move the board in VTube Studio](#i-cant-move-the-board-in-vtube-studio)
- [Numbers in chat aren't becoming votes](#numbers-in-chat-arent-becoming-votes)
- ["Rigged" didn't end the round](#rigged-didnt-end-the-round)
- [I can't click Concede round](#i-cant-click-concede-round)
- [Viewers say they don't get enough time](#viewers-say-they-dont-get-enough-time)
- [The app says the port is in use](#the-app-says-the-port-is-in-use)
- [Linux: Qt platform/plugin error](#linux-qt-platformplugin-error)
- [Windows warns about the app](#windows-warns-about-the-app)
- [Asking for help](#asking-for-help)

---

## The board is blank or invisible

1. **Is the controller open?** The board turns invisible a few seconds after the controller closes.
2. **Is the board hidden?** On the **Game** tab, the button should say **Hide board**. If it says **Show board**, click it.
3. **Did you make the file with the controller?** The `tic-tac-toe.html` in the download folder is a **blank template**. Use **Install HTML…** or **Browse existing…** in **Overlay Setup**. See [VTube Studio Setup](VTube-Studio-Setup#job-1-make-the-board-file).
4. **Is VTube Studio allowed to load local files?** Check the Web Item's settings.
5. **Reload the Web Item.** If it was already open before you installed or re-linked the file, it still has the old version.
6. **Did you move the file?** Use **Browse existing…** to link it again from its new place.
7. **Is a round going?** A brand-new board with no round can look almost empty. Click **Randomize who starts** or start a [Practice Round](Practice-Round).

## The board works in a browser but not VTube Studio

**Test:** click **Copy browser-source URL** in **Overlay Setup**, paste it into your web browser's address bar, and press Enter.

- **The board shows up in the browser?** 👍 The controller is fine. The problem is the VTube Studio Web Item settings, like local file access or the wrong file path.
- **On Linux with Proton?** VTube Studio Web Items aren't officially supported there. See [Linux and Proton Notes](Linux-and-Proton-Notes), or use [OBS](OBS-Browser-Source-Setup) instead.

## The board is blank in OBS

1. Did you paste the URL **exactly as copied**? It must start with `http://127.0.0.1:` — **not** `localhost`.
2. Is **Local file** unticked in the Browser source settings?
3. Is OBS on the **same computer** as the controller?
4. Right-click the source → **Properties** → **Refresh cache of current page**.

## There's a box behind the board

- **VTube Studio:** turn on the Web Item's **transparent background** setting.
- **OBS:** keep the Browser source's **Custom CSS** at its default, which makes the background see-through.

## I can't move the board in VTube Studio

The web page is catching your mouse. Turn **off** the item's **interaction** button (top-right when you hover over it), then drag it. If it's **locked**, unlock it first. See [Pin the Board to Your Avatar](Pin-the-Board-to-Your-Avatar).

## Numbers in chat aren't becoming votes

Check each of these:

- The **Twitch** tab says **Chat connected**.
- **Practice mode** is **off**.
- It's **chat's turn**, and voting isn't paused.
- The square is **empty**.
- The message is **just the number**: `1`, not `vote 1`.

Is **received messages** going up but **votes** isn't? Then messages arrive fine, but they don't follow the [voting rules](Chat-Voting-Rules).

## "Rigged" didn't end the round

That's normal. A concede phrase is a **vote** to give up, not an instant button. The timer has to end, and concede has to have the most votes. Also make sure you saved the phrase **before** that chat turn started. See [Conceding a Round](Conceding-a-Round).

## I can't click Concede round

It only works on **your** turn. On chat's turn, chat decides.

## Viewers say they don't get enough time

Your stream reaches viewers a few seconds late. Make **Chat vote time** on the **Game** tab longer.

## The app says the port is in use

A **port** is like an apartment number on your computer, and the app always lives at number `18765`. "In use" means someone's already living there, usually **another copy of the app**.

1. Close every copy of the app and open just one.
2. Can't find the other copy? Restart your computer.
3. **Advanced:** if a different program needs `18765`, close the app, open `settings.json` (see [Settings and Saved Preferences](Settings-and-Saved-Preferences)), and change `"port"` to another number between `1024` and `65535`. Then redo **Install HTML…** and copy a new OBS URL, because the address changed.

## Linux: Qt platform/plugin error

- Make sure the `_internal` folder sits right next to the app.
- Make sure you're on a graphical desktop, not a plain terminal or SSH session.
- Your system may need its X11/Wayland desktop libraries. On Ubuntu, install `libxcb-cursor0`:

```bash
sudo apt install libxcb-cursor0
```

## Windows warns about the app

The app isn't code-signed, so Windows doesn't recognize it. Make sure you downloaded it from the [official releases page](https://github.com/TechDaddyKB/TechDaddys-Tic-Tac-Toe-with-Chat/releases). If you're unsure, it's fine to cancel.

## Asking for help

[Open an issue](https://github.com/TechDaddyKB/TechDaddys-Tic-Tac-Toe-with-Chat/issues) and include:

- your app version and operating system (Windows or Linux)
- whether you use VTube Studio or OBS
- what you clicked
- the exact error message

> [!CAUTION]
> **Never** post your Twitch login code, login tokens, or your browser-source URL.
