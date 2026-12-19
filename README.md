# Youssef Games

A browser-based multiplayer game platform MVP. Includes a games library UI and a real-time Combat Arena prototype using Node.js and WebSockets.

## Run locally

1. Install Node.js 18 or later.
2. Run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000`.

## Multiplayer hosting

The Node.js server must run on a persistent host that supports WebSockets. GitHub Pages can host static files only and cannot run this multiplayer server. Configure `PORT` on your host; the app listens on that port.

## Current MVP limitations

- One shared arena, up to 16 players.
- No real accounts, friends, persistent profiles, private rooms, or moderation tools yet.
- Prototype game state is in memory and resets when the server restarts.
- Do not expose publicly without adding server-side movement validation, rate limits, authentication, and moderation.
