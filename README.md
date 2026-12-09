# Call Bridge Tracker

A score and card tracker for **Call Bridge**, the four-player trick-taking card game popular in Bangladesh.

**Live:** https://callbridge-kohl.vercel.app

![Call Bridge Tracker estimating a call from a hand](docs/screenshot.png)

## What it does
- **Suggests your call.** Pick the 13 cards in your hand, and it estimates how many tricks you can win, with a confidence level and the reasoning (aces, supported kings, long suits, short suits for trumping).
- **Tracks every card played**, so you know what is still out.
- **Marks when an opponent runs out of a suit**, and estimates their calls too.
- **Keeps the match score** across rounds. State is saved in your browser.

## Run locally
```bash
npm install
npm run dev
```

Built with React, TypeScript and Vite.
