# What Is This?

**🚀 Getting Started** · Step 1 of 4

## The short version

You play tic-tac-toe. **You are X.** Your **whole chat together is O.** When it's chat's turn, everyone types a number, and the most popular number wins.

## The two pieces (explained with toys)

Think of a remote-control car.

- 🎮 **The controller** is the remote. It's a window on your computer. You use it to play, log in to Twitch, and change colors. **Only you see it.**
- 🚗 **The board** is the car. It's what your **audience** sees on stream. It's a tiny web page (an "HTML file") that you put into VTube Studio or OBS.

The remote has to be switched on for the car to move. **If you close the controller, the board disappears** after a few seconds.

```
 ┌──────────────────────┐   talks to   ┌────────────────────────────┐
 │  🎮 Controller        │ ───────────▶ │  🚗 Board                   │
 │  (only you see this)  │              │  (in VTube Studio or OBS,   │
 │  you click moves here │              │   your viewers see this)    │
 └──────────────────────┘              └────────────────────────────┘
          ▲
          │ listens to
 ┌──────────────────────┐
 │  💬 Your Twitch chat  │
 └──────────────────────┘
```

> [!IMPORTANT]
> The controller and the board must be on the **same computer**. The board finds the controller by looking at your own computer, so it can't reach a controller running somewhere else.

## What the controller looks like

![The Game tab: board on the left, play buttons and settings on the right](images/game.png)

The controller has tabs along the top, like folders in a drawer:

| Tab | What's inside |
| --- | --- |
| **Game** | The board, your move buttons, the vote timer, and concede phrases |
| **Practice** | A pretend chat so you can test without Twitch |
| **Twitch** | Logging in and choosing which channel's chat to listen to |
| **Appearance** | Colors |
| **Overlay Setup** | Making the board file for VTube Studio or OBS |

## Good to know

- It's **free**.
- You **don't** need to install Python, write code, or make a Twitch developer app.
- There are downloads for **Windows** and **Linux**. There is no Mac download.
- The app can **only read** your chat. It can never post in it.

---

➡️ **Next:** [Download and Install](Download-and-Install)
