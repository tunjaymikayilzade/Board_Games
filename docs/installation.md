# Installation

## Requirements

- Node.js 22.12 or newer (required by the installed Wrangler 4; `scripts/e2e.mjs` also uses Node's built-in `WebSocket`)
- A Cloudflare account, only for deploying

There are no environment variables and no database to set up.

## Run locally

```bash
git clone https://github.com/tunjaymikayilzade/Board_Games.git
cd Board_Games
npm install
npm run dev
```

Open http://localhost:8787. To check that it works, create a room, open the room link in a private window and join as the second player: both boards should update together.

The microphone needs `https` or `localhost`, so voice chat does not work when another device opens your computer by its LAN address.

## Deploy

```bash
npx wrangler login     # once, approve in the browser
npm run deploy
```

Wrangler prints the address, `https://board-games-club.<your-subdomain>.workers.dev`. The address stays the same across later deployments. The Durable Object classes are created by the migration in `wrangler.jsonc`.

After a deploy, a browser may still show cached files; reload with Ctrl+F5.
