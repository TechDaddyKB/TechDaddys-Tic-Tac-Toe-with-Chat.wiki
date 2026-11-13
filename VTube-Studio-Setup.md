# VTube Studio Setup

**📺 Show the Board on Stream** · VTube Studio, part 1 of 2

There are **three** jobs here:

1. **Make** the board file.
2. **Load** it into VTube Studio.
3. **Pin** it to your avatar. That's on the [next page](Pin-the-Board-to-Your-Avatar).

![Overlay Setup tab showing the install and browse buttons](images/overlay.png)

## Job 1: Make the board file

> [!IMPORTANT]
> **Don't use the `tic-tac-toe.html` from the download folder as-is.** That copy is a blank template, like an envelope with no address on it. It doesn't know how to find your controller, so it stays empty. You have to let the controller "write the address on it" first. The steps below do that.

1. Open the controller and go to the **Overlay Setup** tab.
2. Click **Install HTML…**.
3. In the save window, go to VTube Studio's **Items** folder. Save the file as **`tic-tac-toe.html`**.
4. The path box at the top of the tab now shows where the file went. The controller remembers it from now on.

### Where is VTube Studio's Items folder?

VTube Studio keeps its items in **`VTube Studio_Data/StreamingAssets/Items`**, inside the folder where VTube Studio is installed.

The easy way to find it: in **Steam**, right-click **VTube Studio** → **Manage** → **Browse local files**. Then open `VTube Studio_Data` → `StreamingAssets` → `Items`.

Usual locations:

| System | Usual path |
| --- | --- |
| Windows | `C:\Program Files (x86)\Steam\steamapps\common\VTube Studio\VTube Studio_Data\StreamingAssets\Items` |
| Linux (Steam/Proton) | `~/.local/share/Steam/steamapps/common/VTube Studio/VTube Studio_Data/StreamingAssets/Items` |

If you put games on another drive, swap the first part for your Steam library location (for example `D:\SteamLibrary\…` or `/mnt/games/SteamLibrary/…`).

### Already copied the file there yourself?

Click **Browse existing…** and pick that copy instead. The controller writes the "address" into it.

> [!NOTE]
> **Browse existing…** only accepts a board file that came from this app. Any other `.html` file gets refused, so you can't overwrite the wrong file by accident.

## Job 2: Load it into VTube Studio

Pick **one** of these:

### Way A: drag and drop (easiest)

1. Open the folder where you saved `tic-tac-toe.html`.
2. Drag the file into the VTube Studio window.

VTube Studio makes a **Web Item** from it and switches on local-file access for you. Drag-and-drop works on Windows and macOS. On Linux/Proton it might not, so use Way B there.

### Way B: add a Web Item and paste the path

1. In the controller's **Overlay Setup** tab, click **Copy file path**.
2. In VTube Studio, add a **Web Item** from the items menu.
3. Open the Web Item's settings and allow it to **load local files**.
4. Paste the file path as the Web Item's address.

## Make it look right

Open the Web Item's settings (the **gear/settings button** that shows when you hover over the item) and:

- ✅ turn **on** **transparent background**, so there's no ugly box behind the board
- 📐 start with a size of about **900 × 1024**

Then **reload** the item once. That makes it pick up the newest version of the file.

## Check that it works

1. Look under the buttons on the controller's **Overlay Setup** tab:
   - **HTML item responding** ✅ means a board is talking to the controller.
   - **HTML item offline · load it in VTube Studio** ❌ means no board is talking to it yet.

   (An OBS source or browser tab showing the board also counts as "responding", so this doesn't prove the board you see is the one in VTube Studio.)
2. Click **Randomize who starts** on the **Game** tab. The board in VTube Studio should change right away.

> [!TIP]
> Nothing happening? Go to [Troubleshooting → The board is blank](Troubleshooting#the-board-is-blank-or-invisible).

VTube Studio's own [Web Items guide](https://github.com/DenchiSoft/VTubeStudio/wiki/Web-Items) has pictures of its settings screens. Button names can vary a little between VTube Studio versions.

---

⬅️ **Back:** [Choose VTube Studio or OBS](Choose-VTube-Studio-or-OBS) · ➡️ **Next:** [Pin the Board to Your Avatar](Pin-the-Board-to-Your-Avatar)
