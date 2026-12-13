# Structure

```
.
├── README.md
├── docs/                 documentation
├── package.json          npm scripts; wrangler is the only dependency (dev)
├── package-lock.json
├── wrangler.jsonc        Worker name, assets, Durable Object bindings and migration
├── src/
│   ├── worker.js         request router
│   ├── room.js           Room Durable Object
│   ├── lobby.js          Lobby Durable Object
│   └── game.js           game state machine (no Cloudflare APIs)
├── public/
│   ├── index.html        all screens
│   ├── style.css         themes, layouts, phone portrait and landscape rules
│   ├── app.js            client core
│   ├── voice.js          voice chat
│   ├── grid.js           shared helpers for the 8×8 boards
│   ├── chess.js          chess rules engine
│   ├── chess-ui.js       chess adapter
│   ├── checkers.js       checkers engine and adapter
│   ├── nard.js           Nərd engine and adapter
│   ├── domino.js         dominoes table and adapter
│   └── sounds/           WAV samples and CREDITS.txt
├── test/
│   └── game.test.js      unit tests for src/game.js
└── scripts/
    └── e2e.mjs           end-to-end test against a running server
```

## Layer boundaries

- `public/` is sent to every visitor. Secrets and anything a player must not see (domino hands, the boneyard order) do not belong there.
- `src/game.js` stays free of Cloudflare APIs so `npm test` can run it in Node.
- `src/room.js` handles transport and storage; game rules belong in `src/game.js`.
- A new game needs at least:
  - in `src/game.js`: its id in `GAMES`, a move format in `MOVE_RE`, its end reasons in `OVER_REASONS`, and a branch in `category()` if it has no speed categories;
  - a client adapter registered in `window.Games`;
  - in `public/app.js`: entries in `GAMES`, `RULES`, `TIPS`, `REASONS` and `BANK`;
  - in `public/index.html`: a game card and a `<script>` tag;
  - in `public/style.css`: a `body[data-game=…]` theme.
