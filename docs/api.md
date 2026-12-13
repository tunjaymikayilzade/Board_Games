# API

Bodies and replies are JSON. A room code is 5 characters (no `I`, `O`, `0` or `1`). A request body may be at most 20,000 characters.

## Errors

```json
{ "error": "It is not your turn" }
```

`400` invalid request or move, `403` not allowed, `404` unknown room or path, `413` body too large, `503` no free room code, `500` server error.

## Authentication

`/api/create` and `/api/join` return a `token`. Send it with later calls; it identifies your seat. Anyone who has the token controls that seat.

## Endpoints

### POST /api/create

```json
{ "name": "Ali", "game": "chess", "base": 5, "inc": 3, "color": "w", "private": false, "local": false }
```

- `game`: `chess`, `checkers`, `nard` or `domino`
- `base`: minutes, 0–180 (0 = no clock); `inc`: seconds, 0–180
- `color`: `w` or `b`; anything else picks at random
- `private`: keep out of the public list
- `local`: both seats on one device

Reply: `{ "room": "K7QPD", "token": "…", "role": "w" }`

### POST /api/join
`{ "room", "name", "token"?, "spectate"? }` → `{ "room", "token", "role" }`. `role` is `w`, `b`, `wb` (shared device) or `s` (spectator). A free seat is taken unless `spectate` is true.

### POST /api/move
`{ "room", "token", "mv", "end"?, "over"?, "insuf"? }`

| Game | `mv` example |
|---|---|
| chess | `e2e4`, `e7e8q` |
| checkers | `c3-d4`, `c3xe5xg7` |
| nard | `24>21:3`, `6>o:6`, `pass` |

`end` is only used by Nərd: `false` keeps the turn for the next die. `over` is `{ "result": "1-0", "reason": "checkmate" }`. `insuf` is `{ "w": bool, "b": bool }`, marking a side that cannot mate (used when the other side runs out of time). Dominoes use `/api/domino`.

### POST /api/action
`{ "room", "token", "type" }` with `type` one of `roll` (Nərd), `resign`, `abort`, `draw_offer`, `draw_accept`, `draw_decline`, `claim_draw` (chess, with `reason`: `threefold` or `50move`), `rematch`. Spectators get `403`.

### POST /api/domino
`{ "room", "token", "op", "tile"?, "side"? }`: `op` is `play` (with `tile: [3, 4]` and `side: "L"` or `"R"`), `draw` or `pass`.

### POST /api/chat
`{ "room", "token", "text" }`, up to 300 characters.

### POST /api/voice
`{ "room", "token", "on" }`: join or leave the voice chat.

### POST /api/signal
`{ "room", "token", "to", "data" }`: passes a WebRTC signal to the participant with voice id `to`.

### POST /api/close
`{ "room" }` deletes the room and disconnects everyone.

> **No token is required.** Anyone who knows a room code, including codes shown in the public list, can delete that room.

### GET /api/state?room=CODE&token=TOKEN
The full snapshot for this viewer: status, turn, moves, clocks, players, spectators, chat, voice roster and, for dominoes, the visible hands.

### GET /api/room?room=CODE
Short description used by the invitation screen: game, time control, status and player names.

### GET /api/rooms
`{ "rooms": [ … ] }`: up to 50 public games, waiting ones first.

## WebSocket: /ws/CODE?token=TOKEN

Requires a token from `join` or `create`.

| Message from server | Meaning |
|---|---|
| `{ "t": "state", "s": {…} }` | new snapshot |
| `{ "t": "sig", "from": "…", "data": {…} }` | WebRTC signal |
| `{ "t": "closed" }` | the room was deleted |

Send the text `ping` to keep the connection alive; the reply is `pong`.

## Example

```bash
curl -X POST http://localhost:8787/api/create -H "content-type: application/json" -d '{"name":"Ali","game":"nard","base":10}'
```
