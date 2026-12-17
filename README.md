# 🌀 Spinsanity

**Find the numbers in order while the rings spin against you.**

Spinsanity is a fast reflex-and-focus game you play in the browser. Numbers are scattered across spinning rings, and you have to tap them in order (1, 2, 3 …) before the clock runs out. Every ring spins on its own, and any ring can flip between clockwise and anticlockwise at any moment. Challenge your friends and see who finds the most.

▶️ **Play now:** `https://<your-username>.github.io/<repo-name>/`

---

## How to play

1. **Add a player.** Type your name when the game opens. Up to 10 players can share one device.
2. **Pick a timer.** Choose 30s, 60s, 90s or 120s, or tap **Custom** to set any time from 10 seconds to 10 minutes. The default is 90 seconds.
3. **Hit Start.** The board stays blurred through a 3-2-1 countdown, so nobody gets a head start.
4. **Tap the numbers in order.** Start at **1**, then **2**, then **3**, and keep going. The top-right corner always shows the number you need next.
   - ✅ A correct tap circles the number.
   - ❌ A wrong tap shakes the number and counts as a **miss**.
5. **Beat the clock.** The game ends when time runs out or when you've found every number. If time runs out, the number you were looking for lights up in green so you can see where it was hiding.

### Rules at a glance

| | |
|---|---|
| **Goal** | Find as many numbers as you can, in order, before time runs out |
| **Default target** | 1 → 40 |
| **Decoys** | Extra numbers above the target (e.g. 41–60) that only exist to distract you |
| **Misses** | Every wrong tap is logged and lowers your accuracy |
| **Ending early** | Tap **End run** twice. The run is still logged |

---

## Features

- **🎲 A fresh board every game.** Numbers are shuffled and the rings start at random angles every time you press Start.
- **🌀 Unpredictable rings.** Each ring spins on its own and randomly speeds up, slows down and switches direction.
- **⏱️ Countdown ring.** The glowing ring around the board shrinks as time runs out and turns red for the last 10 seconds.
- **📈 Live pace tracker.** While you play, it shows whether you're ahead of or behind your personal-best pace.
- **👥 Up to 10 players.** Each player has their own profile and their own logs.
- **📅 Logs by date.** See every run grouped by day, with score, misses, accuracy, a trend line, and a ★ on your personal bests.
- **😈 Brag button.** Share your score and the game link with a friend in one tap.
- **📱 Works on any device.** Phone, tablet or desktop, with sound and vibration feedback.

---

## Settings

| Setting | Options | What it does |
|---|---|---|
| **Find up to** | 20 / 30 / 40 / 50 | How many numbers you need to find |
| **Decoy numbers** | On / Off | Adds extra numbers past the target |
| **Chaos** | Chill / Normal / Insane | How fast the rings spin and how often they flip direction. Insane also tilts the numbers |
| **Sound** | On / Off | Tap, miss and countdown sounds |
| **Vibration** | On / Off | Buzz on wrong taps (phones only) |

> Personal bests are tracked **separately for each mode** (timer × target × decoys × chaos), so your scores are only compared with runs played under the same settings.

---

## Competing with friends

Scores are saved **in your own browser** (localStorage). Your friend's scores stay on their device and yours stay on yours. To compete:

1. Send your friend the game link.
2. Both of you play the **same mode** (same timer, target, decoys and chaos).
3. After a run, tap **Brag to a friend** to send your score, then wait for theirs.

⚠️ Clearing your browser data or playing in private/incognito mode will erase your logs.

---

## Run it yourself

Spinsanity is a single `index.html` file. It has no build step and no dependencies.

- **Locally:** download `index.html` and open it in any modern browser.
- **GitHub Pages:**
  1. Fork or upload this repo.
  2. Go to **Settings → Pages**.
  3. Set **Source** to *Deploy from a branch*, then choose branch `main` and folder `/ (root)`.
  4. Wait about a minute. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Built with

Plain **HTML, CSS and JavaScript**, with no frameworks. The [Poppins](https://fonts.google.com/specimen/Poppins) font is loaded from Google Fonts.

---

Made for friendly rivalry. May your focus outlast the spin. 🌀
