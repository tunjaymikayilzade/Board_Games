# Board Games Club

<p align="center">
  <a href="https://board-games-club.mikayilzade.workers.dev/">
    <img alt="Play now in your browser" src="https://img.shields.io/badge/%E2%96%B6%20%20PLAY%20NOW-IN%20YOUR%20BROWSER-5ba35b?style=for-the-badge&labelColor=555555">
  </a>
</p>

<p align="center">
  <a href="https://board-games-club.mikayilzade.workers.dev/"><b>https://board-games-club.mikayilzade.workers.dev</b></a><br>
  Chess &middot; Checkers &middot; Nərd &middot; Dominoes<br>
  No download, no sign-up.
</p>

## 📚 Documentation
| | |
|---|---|
| [⚙️ Architecture](docs/architecture.md) | System design, components and flow |
| [📁 Structure](docs/structure.md) | Project organization and responsibilities |
| [🚀 Installation](docs/installation.md) | Requirements and steps to run the project |
| [🧠 Technical decisions](docs/decisions.md) | Trade-offs and design justifications |
| [📖 Usage guide](docs/usage.md) | Creating rooms, playing, watching, voice chat |
| [🔌 API](docs/api.md) | HTTP endpoints and WebSocket messages |
| [🧪 Testing](docs/testing.md) | Unit and end-to-end tests |

---

## Description

Online board games for a group of friends: chess, checkers (Russian draughts), Nərd (long nardy) and block dominoes. One person creates a room and sends the link; the second player joins, and anyone else can watch, chat and talk.

- Real rules, with official time controls for chess (FIDE categories) and checkers (IDF draughts-64 list).
- The server runs the clocks, rolls the dice and keeps domino hands secret.
- Works on phones, in portrait and landscape.
- Nobody has to keep a computer switched on: it runs on Cloudflare.

## Quick start

1. Open https://board-games-club.mikayilzade.workers.dev
2. Pick a game, type your name, choose a time control, press **Play a friend (share link)**.
3. Send the room link to your friend.

## Technologies used

- **Server:** Cloudflare Workers, Durable Objects (SQLite-backed), WebSocket Hibernation API, alarms
- **Client:** plain HTML, CSS and JavaScript, with no framework and no build step
- **Voice:** WebRTC mesh between players and spectators
- **Audio:** Web Audio API with recorded CC0 samples ([credits](public/sounds/CREDITS.txt))
- **Tooling:** Wrangler, Node's built-in test runner

## Quick installation

```bash
git clone https://github.com/tunjaymikayilzade/Board_Games.git
cd Board_Games
npm install
npm run dev        # http://localhost:8787
```

Deploying and requirements: [docs/installation.md](docs/installation.md).

## Architecture (summary)

A Worker serves the static site and routes `/api/*` and `/ws/*` to a Durable Object. Each room is one Durable Object that stores the game and pushes every connected person their own view after each change; a second one keeps the list of public games. Details: [docs/architecture.md](docs/architecture.md).

## Project structure

```
public/    the site: UI, game engines, sounds
src/       Worker, Room and Lobby Durable Objects, game state machine
test/      unit tests
scripts/   end-to-end test
docs/      documentation
```

Details: [docs/structure.md](docs/structure.md).
