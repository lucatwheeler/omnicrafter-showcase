# Omnicrafter

**A live browser game where players use generative AI to discover, collect, and trade cards in a shared crafting world.**

[Play Omnicrafter](https://omnicrafter.io/) · [Browse recent discoveries](https://omnicrafter.io/discoveries)

Co-founder, CEO, and engineer · [Luca Wheeler](https://github.com/lucatwheeler)

![Omnicrafter’s crafting interface](assets/gameplay.png)

## The game

Drag two cards together to discover what they make. A new pairing can produce a card with an AI-generated name, lore, and pixel art. The game credits first discoveries to the players who made them and lets other players craft their own serial-numbered copies to collect or trade. Players can experiment solo, race to a target in a 1v1 duel, or craft together on a live shared canvas.

## Engineering the shared world

**Share recipes across the game.** The first successful result for a new pair becomes a recipe in the shared crafting graph. Everyone who tries that pair later gets the same result. Concurrent attempts can share the same generation work, and resolved pairs skip model calls when replayed. New recipes can also lead to existing cards, so the recipe graph can grow independently of the card catalog.

**Keep crafting responsive as the catalog grows.** The React and Vite client uses a Node.js and Express server with SQLite persistence and WebSocket multiplayer. Image processing and expensive leaderboard queries run in worker threads to keep that work off the server’s main event loop. Collection artwork loads separately from account data so opening the game doesn’t have to ship every image in a player’s collection.

## Product scale

Project analytics as of December 3, 2026.

- **11,100+ player accounts**, including guests
- **5,200+ hours** of gameplay
- **120,000+ items** in the shared crafting catalog
- **1.58 million distinct combinations**

This repository is a public showcase. The game’s source code is proprietary.
