# Chat Voting Rules

**🎮 Playing the Game**

Think of it like a class vote with **one hand per kid**. Each kid can switch which thing their hand is up for, but they only ever get one hand.

## ✅ What counts

- A message that's **just one number** from `1` to `9`, for an **empty** square.
- Sent **during chat's turn**, while voting isn't paused.
- A saved **concede phrase**, like `rigged`. See [Conceding a Round](Conceding-a-Round).

## ❌ What doesn't count

| Message | Why not |
| --- | --- |
| `vote 5` | It has extra words |
| `!5` | It has an extra symbol |
| `1 2` | It's two numbers |
| `10` | There's no square 10 |
| a number for a square that already has an X or O | That square is taken |
| anything sent during **your** turn | Chat isn't voting then |

## One viewer, one vote

- Each viewer has **one current vote**.
- If they send a **new** valid vote, it **replaces** their old one.
- Sending `5` ten times still counts as **one** vote for 5.
- Your **own** account's messages count too. That's handy for testing.

## Who wins

When the timer ends:

1. Count the votes for each choice. "Concede" counts as one choice, just like a square.
2. The choice with the **most** votes wins. It doesn't need more than half of all votes.
3. If there's a tie, the app picks one of the tied choices at random.

## Example

| Chat says | How many viewers |
| --- | --- |
| `5` | 4 |
| `1` | 3 |
| `rigged` | 2 |

**Square 5 wins** with 4 votes. Chat's O goes on square 5.

---

⬅️ **Back:** [How a Round Works](How-a-Round-Works) · ➡️ **Next:** [Conceding a Round](Conceding-a-Round)
