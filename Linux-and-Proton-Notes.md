# Linux and Proton Notes

**📺 Show the Board on Stream** · Linux

VTube Studio is made for Windows and Mac. On Linux, Steam runs it through **Proton**, a translator that helps Windows programs run on Linux. Most things work, but some may get "lost in translation".

## What works

- ✅ The **controller** runs natively on Linux.
- ✅ **OBS Browser Source** works normally. If VTube Studio gives you trouble, use this. See [OBS Browser Source Setup](OBS-Browser-Source-Setup).
- ✅ The controller can save the board file straight into VTube Studio's **Items** folder, even when VTube Studio runs through Proton.

## What's iffy

- ⚠️ VTube Studio officially supports Web Items on **Windows/macOS only**. Under Proton they may work, may load slowly, or may stay blank. It depends on your setup.
- ⚠️ Dragging files from your Linux file manager into VTube Studio may not work. Use **Way B** on the [VTube Studio Setup](VTube-Studio-Setup#way-b-add-a-web-item-and-paste-the-path) page instead.

## Finding the Items folder on Linux

Use Steam → right-click **VTube Studio** → **Manage** → **Browse local files**, then open `VTube Studio_Data/StreamingAssets/Items`.

Common spots:

```text
~/.local/share/Steam/steamapps/common/VTube Studio/VTube Studio_Data/StreamingAssets/Items
<your other Steam library>/steamapps/common/VTube Studio/VTube Studio_Data/StreamingAssets/Items
```

## Pasting the file path inside Proton

VTube Studio under Proton sees your files the way Windows would. A plain Linux path like `/home/you/...` might not work inside it. If pasting the path fails:

1. Try the Linux path first, exactly as **Copy file path** gives it.
2. If that fails, try Wine's `Z:` drive, which points at your Linux root folder:
   `Z:\home\you\.local\share\Steam\steamapps\common\VTube Studio\VTube Studio_Data\StreamingAssets\Items\tic-tac-toe.html`
3. Still blank? Use [OBS](OBS-Browser-Source-Setup). It works reliably on Linux.

> [!NOTE]
> The board talks to the controller through `127.0.0.1` (your own computer). Programs under Proton share your computer's network, so that part works the same as on Windows.

VTube Studio has its own page about [running VTS on Linux](https://github.com/DenchiSoft/VTubeStudio/wiki/Running-VTS-on-Linux).

## Controller won't open on Linux?

See [Troubleshooting → Linux: Qt platform/plugin error](Troubleshooting#linux-qt-platformplugin-error).

---

⬅️ **Back:** [VTube Studio Setup](VTube-Studio-Setup)
