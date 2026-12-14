# Verification

## Automated (`npm test`)

**Engine tests** (`test/game.test.js`): same-tick Smite races from either seat, nonlethal first
casts, deadline precedence, spell/arena/attack ordering, single-point scoring, energy reservation
and overspending, capped regeneration, Smite growth, overlapping spells, stun timing and
expiry, committed casts landing through stun, simultaneous Disrupts, skipped attack cadence,
pause and reconnect, post-kill fizzles, duplicate/stale/malformed actions, forfeits, seven-round
draws, rematch resets, monster rotation and bounded live history.

**Network tests** (`test/network.test.js`): create a room, join with a second WebSocket
client, reject a third, check reserved spending, reject a duplicate action, and restore a
disconnected seat.

## Manual browser check (deployed build, two tabs)

Checked on the deployed version 2 build:

- Create/join and ready countdown; both players' auto attacks.
- Disrupt + Burst spent energy from 3 to 1; the recap recorded the 600 ms stun.
- An auto-attack kill awarded exactly one point.
- Round 2 regenerated energy to 2, switched to Thorn Regent, and raised Smite to 700;
  an arena kill awarded no points.
- Round 3 regenerated energy again and showed Astral Manta with 800 Smite.
- No browser console errors.

## Not yet verified

- Two physical devices on different networks (real latency).
- Phone touch controls and narrow viewports.
- Full seven-round progression and rematch in a browser (covered by automated tests only).
- Game balance. These checks confirm the rules work as written, not that the game is fair.
