# Architecture

## Overview

```
Browser ──HTTP /api/*──▶ Worker ──▶ Room (one Durable Object per room code)
   ▲                       │            │
   └──WebSocket /ws/CODE───┘            └──▶ Lobby (one Durable Object: public games)
Browser ◀──────── WebRTC audio, peer to peer ────────▶ Browser
```

Static files in `public/` are served by Cloudflare's asset handling. Only `/api/*` and `/ws/*` run the Worker first (`run_worker_first` in `wrangler.jsonc`).

## Components

| Component | File | Responsibility |
|---|---|---|
| Router | `src/worker.js` | Picks the Durable Object by room code, generates codes for new rooms, limits request size |
| Room | `src/room.js` | Persistence, presence, broadcasting, clock and idle alarms, closing a room |
| Game | `src/game.js` | Seats, turns, clocks, results, dice, domino deal and rules, chat, voice roster |
| Lobby | `src/lobby.js` | List of public rooms that are waiting or being played |
| Client core | `public/app.js` | Screens, connection, clocks, chat, controls, sounds |
| Game adapters | `public/chess-ui.js`, `public/checkers.js`, `public/nard.js`, `public/domino.js` | Replaying the move log, drawing the board, input |
| Voice | `public/voice.js` | WebRTC connections and per-person hear/talk switches |

`Room` owns everything Cloudflare-specific. `Game` uses no Cloudflare API.

## Flow of one move

1. The browser applies the move locally and sends `POST /api/move` with the room code, its token and the move.
2. The Worker forwards it to the room's Durable Object.
3. `Game.doMove` checks that the game is running, that the token owns the side to move and that the move has a valid format, then updates the clock.
4. `Room.commit` saves the state, sends each socket its own snapshot, updates the lobby if the public summary changed and sets the next alarm.
5. Every browser rebuilds the board by replaying the move log.

If the server rejects a move, the client removes it and fetches the state again.

## Patterns

- **Event log as the board state.** The room stores a list of move strings. Positions are derived from it, which also gives spectators and late joiners the full history.
- **Game adapters.** Each game registers itself in `window.Games[id]`; the client core does not know any game's rules.
- **Per-viewer snapshots.** `Game.snapshot(token)` includes only the domino hands that viewer may see.

## Storage

There is no external database. Each room writes its state under the key `g` in its Durable Object storage after every change. The lobby stores its list under `rooms`.

## Lifecycle

- **Clock:** the room sets an alarm for the moment the running clock reaches zero, so a timeout is detected with nobody sending anything.
- **Idle cleanup:** a room with no open connection and no change for 3 hours is deleted.
- **Manual close:** `/api/close` drops all connections, deletes storage and removes the lobby entry.
