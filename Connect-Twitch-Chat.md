# Connect Twitch Chat

**🚀 Getting Started** · Step 4 of 4

To count votes, the app needs to **listen** to your chat. It's like giving a friend permission to read your class's notes. They can read them, but they can't write in them.

![Twitch tab before login](images/twitch.png)

## Steps

1. Click the **Twitch** tab.
2. Tell the app which chat to listen to. Pick **one**:
   - type your channel name, like `your_channel`
   - paste your channel link, like `https://twitch.tv/your_channel`
   - leave it **empty** to use the channel of whoever logs in
3. Click **Log in with Twitch**.
4. Your web browser opens a Twitch page. The app also shows a **code**. If Twitch asks for the code, type it in.
5. Approve the request to **read chat**.
6. Go back to the controller. Wait until it says **Chat connected**. 🎉

> [!TIP]
> **Your stream doesn't need to be live.** Twitch chat works while you're offline, so you can open your own chat, start a round, and vote with your own account to test.

## Things to know

- **You log in again each time you open the app.** Your login is kept in the app's memory, like writing on a whiteboard that gets wiped when you leave. It's never saved to a file.
- The app asks for **read chat** permission only. It can't post, ban, or change anything.
- Don't share your Twitch code or login tokens with anyone, including in bug reports.

## Watching a different channel

1. Log in first.
2. Type a name and click **Search channels**.
3. Click a result, then click **Watch selected channel**.

You can also paste a channel link and click **Watch selected channel**. If a channel doesn't show up in search, try its direct link.

> [!NOTE]
> Finish or reset the current round before switching channels. That way two different chats can't vote in the same game.

## Two numbers that look alike

| Number | What it means |
| --- | --- |
| **Received messages** | Chat messages are arriving. Any message counts here. |
| **Votes** | How many viewers have a valid vote **right now**, for this turn. |

---

⬅️ **Back:** [Practice Round](Practice-Round) · ➡️ **Next:** [Choose VTube Studio or OBS](Choose-VTube-Studio-or-OBS)
