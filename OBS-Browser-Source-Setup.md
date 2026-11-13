# OBS Browser Source Setup

**📺 Show the Board on Stream** · OBS

In OBS, the board is a **Browser source**: a little window that shows a web page on your stream. The controller gives you the web page's address (its **URL**), and OBS shows it. It's like telling a friend your home address so they can visit.

## Steps

1. Open the controller and keep it open.
2. Go to the **Overlay Setup** tab and click **Copy browser-source URL**.
   You've copied an address like `http://127.0.0.1:18765/overlay/…`.
3. In OBS, find the **Sources** box. Click **+** → **Browser**.
4. Name it something like `Tic-Tac-Toe` and click **OK**.
5. In the settings window:

   | Setting | Set it to |
   | --- | --- |
   | **Local file** | ❌ unticked |
   | **URL** | paste the address you copied |
   | **Width** | `900` |
   | **Height** | `1024` |
   | **Custom CSS** | leave as it is |

6. Click **OK**.
7. Drag and resize the board in the OBS preview to where you want it.

## Check that it works

Click **Randomize who starts** on the controller's **Game** tab. The board in OBS should appear and change right away.

> [!TIP]
> Want to see a full board while you place it? Start a [Practice Round](Practice-Round).

## ⚠️ Rules for the address

- **Paste it exactly as copied.** Don't change `127.0.0.1` to `localhost`. The controller only answers to `127.0.0.1`, so `localhost` gives a blank board.
- **OBS must be on the same computer as the controller.** `127.0.0.1` means "this computer". A streaming PC can't reach a controller running on a gaming PC.
- **The address stays the same between launches.** You only set this up once.

## Good to know

- The board is see-through. Only the grid, marks, and text show up.
- If you close the controller, the board fades out by itself after a few seconds. Open the controller again and the board comes back. You don't need to refresh OBS.
- **Hide board** on the controller hides it in OBS too. Hiding it doesn't pause the game.

---

⬅️ **Back:** [Choose VTube Studio or OBS](Choose-VTube-Studio-or-OBS) · ➡️ **Next:** [How a Round Works](How-a-Round-Works)
