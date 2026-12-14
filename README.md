# Smite Showdown

A real-time, two-player browser duel about timing and commitment. Both players attack the
same monster across seven rounds. Only the player who lands the killing blow scores, and
spells can't be cancelled once cast.

**[Play it live](https://smiteshowdown.onrender.com)**. Create a room, send the link to a
friend, and both ready up. A solo practice mode is included. The free host sleeps when idle,
so the first load can take a minute.

## Why I built it

I wanted to see what it takes to make a fair real-time game when two players are on
different connections. That meant one authoritative server, deterministic tick ordering, and
reconnecting without letting anyone steal a seat.

## How it plays

Each round a monster starts at 10,000 HP and takes 200 damage per second from the arena. You
decide when to spend your once-per-round abilities to secure the kill:

| Action      | Key | Effect                                                   | Cost     | Cast time |
| ----------- | --- | -------------------------------------------------------- | -------- | --------- |
| Auto attack | A   | Toggle 100 damage every 500 ms                           | Free     | none      |
| Smite       | S   | 600 damage in round 1, +100 per round (1,200 in round 7) | Free     | 200 ms    |
| Burst       | B   | 250 damage                                               | 1 energy | 400 ms    |
| Disrupt     | D   | Stun your rival for 600 ms                               | 1 energy | 300 ms    |

Players start with 3 energy, regain 1 at the start of each later round, and cap at 6. Arena
kills award no points. After seven rounds the higher score wins; a tie is a draw. All tuning
values live in `RULES` in [`game.js`](game.js).

## Architecture

```mermaid
sequenceDiagram
    participant A as Player A (browser)
    participant S as Server (Node.js)
    participant B as Player B (browser)
    A->>S: action {seq, "smite"}
    B->>S: action {seq, "burst"}
    Note over S: queue inputs → next 50 ms tick<br/>validate phase, energy, cooldown<br/>resolve by impact tick, then arrival order
    S-->>A: state snapshot (own energy visible)
    S-->>B: state snapshot (rival's cost hidden until impact)
```

- **The server owns all game state.** Clients send intents ("cast Smite"), never damage
  numbers. The server tracks HP, energy, phases, deadlines and scoring.
- **Fixed 50 ms simulation tick.** Inside a tick, spells resolve first, then arena damage,
  then auto attacks. Spells that land on the same tick resolve in the order the server
  accepted them, never by client timestamp. If the first Smite kills, only its caster scores.
- **Hidden information.** Energy is reserved immediately but revealed to the opponent only
  when the spell lands.
- **Reconnects.** Each seat gets a random 256-bit token stored in that tab's
  `sessionStorage`, not in the room link. Refreshing the tab resumes the match, and a third
  visitor can't take an occupied seat. A disconnect pauses the match; after 30 seconds the
  remaining player may claim a forfeit.
- **Abuse limits.** Per-connection action sequences reject duplicates, plus action
  whitelists, origin checks, message-size and rate limits, and a cap on room creation.

| File        | Responsibility                                                    |
| ----------- | ----------------------------------------------------------------- |
| `game.js`   | Pure game engine: rules, tick simulation, scoring, per-seat views |
| `server.js` | HTTP static files, WebSocket rooms, validation, heartbeat, expiry |
| `public/`   | Browser client, styles and three original SVG monsters            |
| `test/`     | Engine rules tests and WebSocket integration tests                |

## Run locally

Requires **Node.js 22+**.

```sh
npm ci
npm test
npm start
```

Open <http://localhost:3000>. Set `PORT` to change the port. Testing on one machine does not
exercise real network latency between two devices.

## Deployment

Deployed on Render's free tier as a Node web service (see [`render.yaml`](render.yaml)):
build `npm ci --omit=dev`, start `npm start`, health check `/health`. Rooms live in memory
and expire after two hours, so a restart or redeploy clears them. Running several instances
would need shared room state and routing first.

## Testing

`npm test` runs the engine and networking tests with Node's built-in test runner. The engine
tests cover same-tick Smite races, energy reservation, stun timing, reconnects, forfeits,
draws and rematches. The networking tests use real WebSocket clients. See
[VERIFICATION.md](VERIFICATION.md) for the manual browser checks and what has not been tested.

## Known limitations

- Two-device play over real networks and phone touch controls have not been formally tested.
- Balance comes from reasoning and short playtests. No dominant strategy has been ruled out.
- The host seat gets auto-attack tie priority in four of the seven rounds. This is a fixed,
  disclosed rule; spell timing can work around it.
- Rooms are ephemeral; there are no accounts, history or matchmaking.

## License

[MIT](LICENSE). The monster artwork in `public/` is original and covered by the same license.
