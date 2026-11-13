# Download and Install

**🚀 Getting Started** · Step 2 of 4

The app comes in a **ZIP file**. A ZIP is like a packed lunchbox: you have to open it ("extract" it) before you can use what's inside.

## 🪟 Windows

1. Open the [latest release page](https://github.com/TechDaddyKB/TechDaddys-Tic-Tac-Toe-with-Chat/releases/latest).
2. Scroll down to **Assets**. If the list is folded up, click it.
3. Download **TechDaddyTicTacToe-v…-Windows-x64.zip**.
   Don't pick "Source code". That's for programmers.
4. Open your **Downloads** folder. Right-click the ZIP and choose **Extract All**.
5. Open the new folder. Double-click **TechDaddyTicTacToe.exe**.

> [!WARNING]
> Windows might say it doesn't recognize the app. That's because the app isn't "code-signed" (a paid stamp from Microsoft). Make sure you downloaded it from the GitHub link above. If you're unsure, it's okay to cancel.

## 🐧 Linux

1. Download **TechDaddyTicTacToe-v…-Linux-x64.zip** from the same [release page](https://github.com/TechDaddyKB/TechDaddys-Tic-Tac-Toe-with-Chat/releases/latest).
2. Right-click the ZIP and choose your file manager's **Extract** option.
3. Open the folder and find **TechDaddyTicTacToe**.
4. If double-clicking doesn't open it, right-click it → **Properties** → allow it to run as a program. Your desktop might call this **Executable** or **Allow executing file as program**.
5. Open it again.

Or, from a terminal opened inside the extracted folder:

```bash
chmod +x TechDaddyTicTacToe
./TechDaddyTicTacToe
```

The Linux build works on normal Intel/AMD PCs (x86_64) with a graphical desktop. It does **not** work on ARM computers like a Raspberry Pi.

## 📁 The one rule: keep `_internal` with the app

Inside the folder there's another folder named **`_internal`**. Think of it as the app's backpack: the app can't go anywhere without it.

- ✅ **Do** keep the app and `_internal` side by side in the same folder.
- ✅ **Do** make a desktop shortcut if you want one.
- ❌ **Don't** drag just the app file onto your desktop by itself.

## 🔄 Updating to a new version

1. Close the old app.
2. Extract the new ZIP into a **new folder**.
3. Open the new app.

Your channel, colors, vote time, board visibility, and linked board file all carry over automatically. You don't need to copy anything.

---

⬅️ **Back:** [What Is This?](What-Is-This) · ➡️ **Next:** [Practice Round](Practice-Round)
