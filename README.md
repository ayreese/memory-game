# Memory Game

A card-matching game for one to four players, built with Next.js and TypeScript.

**Play it:** https://memory-game-khaki-seven.vercel.app

## Features

- 1 to 4 players taking turns, with a score for each
- 4x4 or 6x6 grid
- Icon or number themes
- Game state saved in the browser with a custom `useLocalStorage` hook
- Results screen that ranks players and handles ties

## How to play

1. Pick a theme, the number of players and a grid size, then start the game.
2. Flip two cards. A match scores a point; a miss ends your turn.
3. The game ends when every pair is found. The most pairs wins.

## Built with

- Next.js, React and TypeScript
- SCSS modules

## Run locally

```bash
git clone https://github.com/ayreese/memory-game.git
cd memory-game
npm install
npm run dev
```

Then open http://localhost:3000.

## License

MIT
