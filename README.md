# ♟️ Chess Board Analyzer

A free, lightweight, browser-based chess analyzer with **no daily limits, no paywalls, and no logins**. Runs directly in your browser on desktop, iPhone, and iPad—or offline as a single HTML file.

![Chess Board Analyzer Hero Banner](images/images/preview-1.jpeg)

## Live Demo
**[Open Chess Board Analyzer](https://zelroframes-maker.github.io/chess-board-analyzer/)**

*(Tip for iPhone/iPad: Open the link in Safari, tap **Share → Add to Home Screen** to install it as a full-screen web app.)*

---

## Key Features & Showcase

### 1. Real-Time Engine Analysis & Opening Strategy
Get instant feedback with a 1-line Coach box, vertical evaluation bar, and **3 numbered green arrows (`1`, `2`, `3`)** overlaid directly on the board. Expand **Moves, strategy & more** to view opening recognition (e.g., *London System*), strategic plans for both sides, move quality badges, and a PGN loader.

![Opening Recognition & Strategy Review](images/images/preview-3.jpeg)

### 2. Human Moves Mode (`≈1400 ELO`) & Dynamic Opponent Replies
Practice against realistic, club-level human moves instead of robotic computer lines. Toggle **Human moves** on to see practical candidate moves with explanations (e.g., *Developing*, *Center pawn*), or choose how the opponent responds:
* **Off — I play both sides** (free analysis mode)
* **Human-like moves** (natural practice partner)
* **Best engine moves** (maximum challenge)

![Human Moves Mode & Opponent Replies](images/images/preview-4.jpeg)

### 3. Checkmate Detection & Full Game Review
Automatically detects checkmate with a glowing red king highlight and game-over notification. Review the entire game from move 1 to mate with **per-move badges** (*book*, *best*, *excellent*, *inaccuracy*, *mistake*, *blunder*) and **overall accuracy percentages** for both White and Black.

![Checkmate Detection & Full Game Review](images/images/preview-2.jpeg)

---

## More Highlights
* **FEN & Board Editor:** Load any position instantly by pasting a FEN string or editing the board directly.
* **Offline Piece Sound FX:** Synthesized sounds via the Web Audio API for moves, captures, and checks—no external audio files needed.
* **Mobile Responsive:** Clean single-column vertical stacking for touchscreens and desktop browsers.

## How to Use
1. Open the **[live link](https://zelroframes-maker.github.io/chess-board-analyzer/)** or download `index.html` to run it offline.
2. Play moves directly on the board, paste a **FEN** string, or load a full **PGN** game.
3. Toggle **White top 3 / Black top 3** to inspect threats, flip **Human moves** on for club-level suggestions, or pick an **Opponent replies** mode to play against the board.

## Built With
* Single-file **HTML / CSS / JavaScript**
* **SVG** dynamic arrow overlay
* **Web Audio API** (offline synthesized sound effects)
* Hosted via **GitHub Pages**
