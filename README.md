# Omnicrafter

**A live generative-AI crafting game: combine ideas, discover new items and build a shared world.**

[Play Omnicrafter](https://omnicrafter.io) · [Luca Wheeler](https://github.com/lucatwheeler)

**Role:** Founder & CEO; co-founded and engineered the product · **Status:** live · **Source:** proprietary

![Omnicrafter gameplay](assets/gameplay.png)

## Product scale

Project administration figures supplied as of December 3, 2026:

- **11,100+ player accounts**, including guest accounts; this is not a count of verified unique people.
- **5,200+ hours of gameplay.**
- **120,000+ unique AI-generated items.**
- **1.58 million distinct combinations.**

## What the product does

Players combine cards to discover new concepts. New combinations can generate names, lore and pixel art; discoveries enter a persistent shared graph. Collectible serial numbers, personal collections and real-time multiplayer give the generated content a lasting place in the game.

## Engineering

- **React / Vite** client; **Node.js / Express** server; **SQLite** persistence.
- **WebSocket multiplayer** with server-side ownership validation.
- Multi-provider language and image generation, with globally persistent combination caching.
- Passkey authentication and persistent account sessions.
- Automated build, integration-test and browser checks in GitHub Actions; CI-gated deployment.
- Cross-platform application tooling with Capacitor.

```mermaid
flowchart LR
    P[Player] --> C[React game client]
    C <--> S[Game API & WebSocket server]
    S <--> D[Persistent world & combination cache]
    S -->|New combinations| G[Generation providers]
    G --> D
```

## A product decision that shapes the architecture

Generation is shared across players: a previously resolved combination can be served from the global cache instead of requesting it again. This links discovery mechanics to operating costs. Cost still depends on new combinations, model pricing and operating behavior; cached generation does not make the whole service free.

## About this repository

This public showcase contains a gameplay image already used on the portfolio and a high-level technical overview. Commercial source, deployment configuration, private telemetry and player data remain private. This is not a source distribution or a claim that the game is open source.
