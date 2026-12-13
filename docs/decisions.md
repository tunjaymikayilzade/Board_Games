# Technical decisions

## One Durable Object per room
A room needs a single place that orders moves and owns the clock. A Durable Object gives that, together with storage and timers, without a separate server or database.

## Where the rules are checked

| Game | Move legality | Server checks |
|---|---|---|
| Chess, checkers, Nərd | browser | turn, seat token, move format, clock |
| Dominoes | server | everything above plus tile ownership and fit |

Dominoes have hidden information, so the server must deal and validate. For the other games the engines exist only in the browser, which keeps the server small. **The trade-off:** a modified client could send an illegal move or claim a win it did not earn. The server only refuses results that declare the sender's own loss, and accepts a result only with a known reason. This suits games between friends, not ranked play.

## Randomness on the server
Dice and the domino deal use `crypto.getRandomValues` with rejection sampling, so neither player can influence or predict them.

## HTTP for actions, WebSocket for updates
Every action is a `POST` with a clear success or error reply. The WebSocket only pushes state and voice signalling. The hibernation API with an automatic `ping`/`pong` reply lets an idle room sleep while connections stay open.

## Alarms instead of polling
Timeouts and idle cleanup are driven by one alarm per room, set to whichever comes first.

## A separate lobby object
Rooms report to it when their public summary changes, so listing games does not require visiting rooms. It returns at most 50 entries, waiting games first, and drops entries not refreshed for 4 hours. The list is best-effort: a failed update does not fail the move.

## No accounts
A seat is a random token kept in the browser's `localStorage`. Clearing site data loses the seat. Deleting a game has no authorisation at all (see [api.md](api.md#post-apiclose)).

## Voice over a WebRTC mesh
Audio goes directly between browsers, so the server carries only signalling. Each person can choose whom to hear and who hears them. Limits: connections grow with the square of the participants, and only a STUN server is configured (no TURN), so voice can fail behind strict networks.

## No framework or build step
The client is a handful of scripts that Cloudflare serves as they are.

## Pure game class
`Game` uses no Cloudflare API and has a replaceable clock, so turns, timeouts and domino games are unit-tested in Node.
