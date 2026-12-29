# Daily Routine (Grow X) — your day as a boss fight

A gamified daily routine tracker for your phone. Every day spawns a monster. Finish your Top 3, deep work, workout and learning blocks to hit it. Earn XP, climb ranks, keep your streak alive, and get nudged by **Bolt**, a tiny robot coach.

**[▶ Try it live](https://ajayramxai.github.io/daily-routine/)** — no sign-up, no install, works offline in your browser.

> This is the **web version of Grow X**. The app has since grown into a native iPhone app with widgets, a Dynamic Island focus timer and Face ID: **[Grow X for iPhone →](https://github.com/ajayramxai/grow-x-app)**

<p>
  <img src="screenshots/play.jpg" width="260" alt="Play tab: daily monster battle, XP and focus mode">
  <img src="screenshots/journey.jpg" width="260" alt="Journey tab: monthly stats and day map">
</p>

## Watch the 4-minute walkthrough

<a href="https://ajayramxai.github.io/daily-routine/demo/daily-routine-demo.mp4"><img src="demo/poster.jpg" width="260" alt="Play the Daily Routine walkthrough video"></a>

**[▶ Watch the walkthrough](https://ajayramxai.github.io/daily-routine/demo/daily-routine-demo.mp4)**: a tour of every screen, recorded on my own phone with my real goals and numbers.

## What's inside

- **Daily battle**: each finished block deals damage. Beat the monster's productive line to win the day.
- **XP, levels and ranks**: from Rookie upward, with S/A/B/C/D day grades.
- **Top 3 priorities**: write your three before opening anything else. P1 is worth half.
- **Focus mode**: a full-screen timer for deep work blocks.
- **"Urge to scroll?" button**: catch yourself before you lose an hour.
- **Journey map**: every day plotted, colour-coded from Hyper to Wasted.
- **Goals**: money, audience and fitness goals over a 6-month window.
- **Stats and weekly review**: charts, heatmaps and month-over-month trends.
- **Bolt the coach**: do and don't tips that change with the time of day and your numbers.
- **Backup and restore**: export your data as a JSON file at any time.

## Put it on your iPhone

1. Open the live link in **Safari**
2. Tap **Share → Add to Home Screen**
3. It opens full screen like an app

Your data stays on your device (browser local storage). Nothing is sent anywhere.

## Run it yourself

It's a single HTML file with no build step and no dependencies:

```bash
git clone https://github.com/ajayramxai/daily-routine.git
cd daily-routine
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Why I built it

I kept making routines and dropping them after a few days. Turning the day into a game, with a monster to beat and a streak to protect, is what finally made it stick. This is the public version of the app I use every day.

Built by [Ajay Ram](https://github.com/ajayramxai) · [Instagram](https://instagram.com/ajayram.xai) · [YouTube](https://www.youtube.com/@AjayRamXAI)

## License

© 2026 Ajay Ram / AchieverCoach Media. Free for non-commercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE).

- **You can** use, share and change it for free, as long as you keep the `Required Notice` credit line from [LICENSE](LICENSE).
- **You can't** sell it or use it commercially without my written permission: ajay@achievercoachmedia.com
