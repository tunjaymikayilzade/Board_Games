# Testing

## Unit tests

```bash
npm test
```

13 tests in `test/game.test.js` run `src/game.js` with Node's test runner, no server needed: input validation, time categories, seats and persistence, turns and results, clocks and timeouts, draws and rematch, server-side dice, domino secrecy and complete random domino games, voice roster, shared-device rooms and the lobby summary.

## End-to-end test

```bash
npm run dev      # in one terminal
npm run e2e      # in another
```

`scripts/e2e.mjs` calls the running server over HTTP and WebSocket: creation errors and static files, joining, moves, clocks, actions, the public list, chat, checkers and Nərd, presence and push updates, voice signalling, full domino games and closing a room.

It targets `http://127.0.0.1:8787` unless `BASE` is set:

```bash
BASE=https://board-games-club.<your-subdomain>.workers.dev npm run e2e
```

> **Running it against a deployed site creates many public test rooms** that stay in **Live games** until they are deleted or expire. Prefer the local server.

## Not covered

No automated tests run the browser code: the chess, checkers and Nərd engines in `public/`, the layouts and the sounds are checked by hand. No coverage tool is configured.
