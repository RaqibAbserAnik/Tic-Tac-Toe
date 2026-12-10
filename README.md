# Tic Tac Toe

A browser-based Tic Tac Toe game with a few twists. Built as a single HTML file — no build step, no dependencies, just open it and play.

## What it does

- **Three board sizes** — 3×3, 4×4, and 5×5 grids.
- **Two game modes** — Play against a friend or vs AI.
- **Three AI difficulties** — Easy (random), Medium (blocks and attacks), Hard (minimax with alpha-beta pruning)
- **Custom names and colors** — Pick your custom name and color.
- **Undo button** — Takes back your last move (or the last round in AI mode)
- **Win animations** — winning line draws across the board, confetti falls.
- **Fully responsive** — works on mobile and desktop.

## Quick start

bash
# Just open index.html in a browser
# Or serve it locally if you prefer:
npx serve .
# python3 -m http.server
# php -S localhost:8000


That's it. No npm install, no webpack, no config files.

## How the AI works

**Easy**- Picks a random empty cell.

**Medium**- Looks one move ahead:
1. Can I win right now? Take it.
2. Will I lose next turn if I don't block? Block it.
3. Otherwise prefer center, then corners, then random.

**Hard**- Runs minimax with alpha-beta pruning. On 3×3 it's genuinely unbeatable. On 4×4 and 5×5 it uses a depth limit (4 and 3 plies respectively) with a heuristic evaluation function that counts potential winning lines for each player — still very strong, but not mathematically perfect.

## Project structure

index.html   # Everything — HTML, CSS, and vanilla JS in one file

That's the whole repo. I kept it intentionally simple so you can drop it anywhere.

## Customizing

Want different colors? Edit the `colorPalette` array at the top of the script section. Want to tweak the AI? The `findMediumMove` and `minimax` functions are right there. Everything is in one file on purpose.

## Browser support

Anything modern — Chrome, Firefox, Safari, Edge from the last few years. Uses CSS Grid, custom properties, and `classList` which are all widely supported.

## Author

Developed by Raqib Abser Anik.
