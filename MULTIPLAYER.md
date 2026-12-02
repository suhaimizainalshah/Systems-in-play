# Multiplayer — phase 2 design note

**Status: design only. Not built.** The static single-file game is the core product and stays that way: it must keep working on GitHub Pages and itch.io with no server at all. Multiplayer is an optional layer for rooms where every team has its own phone.

## The answer in one line

Yes — add it as phase 2, as an optional lightweight room server. The facilitator creates a room, players join on their own phones by code or link and pick privately, and the console reveals. Nothing is stored after the session.

## Why it fits

The current game is already designed for a room: choices are secret until reveal, the facilitator drives the pace, and the debrief is a group conversation. The only thing missing is private input — today the facilitator enters every team's pick on one console, which means choices are only as secret as the room is discreet. Letting each team pick on its own phone makes the secret ballot real, and it lets the facilitator project the console without the options on screen.

## Room flow

1. **Facilitator creates a room** from the console. The console shows a short room code (e.g. `VERD-4821`) and a join link, plus a QR code for the projector.
2. **Teams join on their phones** by code or link. No accounts, no names beyond the team name they pick on joining. Each phone shows only its own country's options.
3. **Each round**, teams pick privately on their phones. The console shows who has locked in (a count and a per-team dot), never the option.
4. **The facilitator reveals** from the console exactly as today. Outcomes, log, debrief and exports are unchanged.
5. **When the session ends, the room closes.** Nothing is stored on the server after the session — the export (CSV/JSON) is the only record, downloaded by the facilitator.

## Technical sketch

- **Transport:** WebSocket, one lightweight server (Node, or any small host). One room is one in-memory session; there is no database.
- **Messages:** tiny and typed — `join`, `lock {letter, partner}`, `reveal`, `advance`, `state`. The server is a relay and a referee: it holds the room state, broadcasts changes, and never decides outcomes (the console still resolves them, using the same seeded RNG).
- **Same game core:** this is why the rebuilt code keeps all game state in one `STATE` object and all rendering in pure render functions. The multiplayer layer replaces only the *input* path (a team's pick arrives over the socket instead of from a click) and adds a *presence* view (who has locked in). Resolution, reveal, debrief and export are untouched.
- **Fallback:** if the socket drops, a team can rejoin by code and the console re-sends the current state. If the room server is unreachable at all, the console works exactly as it does today — one device, facilitator-entered picks.
- **Privacy:** no accounts, no personal data, no analytics. The server keeps the room state in memory for the session and discards it when the last client leaves or the facilitator closes the room. The existing localStorage save/resume stays local to the facilitator's browser.

## What is deliberately out of scope

- No persistent accounts, leaderboards, or cross-session history.
- No chat inside the game — negotiation happens out loud in the room; that is the pedagogy.
- No paid hosting dependency: the room server is a separate, optional component, and the static game never requires it.
