# TypeRush ⚡ - Typing Speed Game

**Play now: https://typingspeed-game.pages.dev/**

A free, fast typing game that runs in any browser. No installs, no server, no libraries. Everything lives in a single file: `typing-game.html`.

## Features

### ⌨ Classic Mode
A Monkeytype-style typing test.
- Timers: **15 sec, 30 sec, 1 min, 2 min, 3 min, 5 min**
- Per-letter feedback (correct, wrong, extra characters) with a live caret
- Live WPM while you type
- Result screen: WPM, accuracy, raw speed, words typed, WPM-over-time graph
- Separate top-5 scores for each timer length
- Press `Tab` to restart instantly

### ☄ Word Rain (Arcade Mode)
Words fall from the sky. Type them to blast them before they hit the ground.

| Difficulty | Lives | Speed | Words | XP bonus |
|------------|-------|-------|-------|----------|
| Easy       | 5     | Slow  | Short | x0.7     |
| Medium     | 3     | Normal| Mixed | x1       |
| Hard       | 2     | Fast  | Long  | x1.6     |

- Combo multiplier: every 5 correct words in a row raises your score multiplier
- A mistake resets your combo; a missed word costs a life
- Level up every 8 words, and the game gets faster
- Particle effects, score popups, separate high scores per difficulty

### Extras
- XP and level system (shown in the header)
- Sound effects with a mute toggle
- Scores saved in your browser (`localStorage`)
- Works offline and on mobile

## How to Run

**Online:** just open https://typingspeed-game.pages.dev/

**Offline:**

1. Download `typing-game.html`.
2. Double-click it to open it in Chrome, Edge, Firefox or Safari.

That's it.

## How to Play

**Classic:** pick a timer, click the text, and start typing. The timer begins with your first key. Press `Space` to move to the next word.

**Word Rain:** pick a difficulty and press **Start** (or `Enter`). Type a falling word exactly to destroy it. The word you are currently typing is highlighted.

## Host It Free (Share with Others)

Because it is one static file, you can publish it for free:

- **Netlify Drop:** go to app.netlify.com/drop and drag the file in. Rename it to `index.html` first.
- **GitHub Pages:** create a repo, upload the file as `index.html`, then go to Settings → Pages → deploy from the `main` branch.
- **Cloudflare Pages:** also free. The live game is hosted this way at https://typingspeed-game.pages.dev/
- **Vercel:** also free for static sites.

## Customize

Open the file in any text editor.

| What | Where |
|------|-------|
| Word list | `const WORDS = (...)` near the top of the `<script>` |
| Classic timers | the `data-t="..."` buttons in the HTML (value is in seconds) |
| Difficulty settings | the `DIFF` object (lives, speed, spawn rate, word length) |
| Colors | the `:root { --bg, --main, ... }` variables in the CSS |

## Tech

Plain HTML, CSS and JavaScript. Uses the Canvas API for Word Rain and the Web Audio API for sounds. No dependencies.

## Ideas for the Future

- Global leaderboard (e.g. Firebase free tier)
- Multiplayer races
- Punctuation and numbers option
- Code-typing and sentence modes
- Custom timer and custom word lists

## License

Released under the [MIT License](LICENSE).

MIT License
