# Ping Pong Tracker – TODO

Live: https://ping-pong-tracker.netlify.app (deploys from `main` on GitHub)

## Done (2026-09-04)
- Extracted the Gemini output into a real `index.html` (the first commit had an empty file).
- Fixed reload after a win re-showing the same game (double-counted wins).
- Setup screen groups players by starting end (North / South).
- Game screen is a top-down table: North end at the top, South at the bottom, each end showing its two players and running record; tap the end that won.
- Rankings show Players and Teams tables (wins and games played), derived from a results log.
- Default names: Carl, Rick, Rico, Rich.
- App icon (red paddle + white ball on navy), web manifest, and iOS home-screen metadata (standalone, title "Ping Pong").
- Game history: collapsible list on the rankings screen, most recent first, showing who beat whom and from which end.
- Undo: "Wrong end?" link on the rankings screen reverts the tap just made; "Undo last game's result" on the game screen reopens the previous game.

## Done (2026-12-16)
- Rotation: every game moves each player one seat clockwise (NA → NB → SB → SA), back home after 4 games. Tournaments saved before the 2026-11-09 update were stuck on the old schedule (player 1 never moved) until "End Tournament"; they now switch to clockwise from their next game, keeping recorded results. The seating of each game is saved in `seatings`.
- Partners: rotation alone kept Carl–Rich and Rick–Rico apart forever. At the start of each new round two players now trade places (alternately the right-hand seats and the South seats), and the game screen names them. Over 12 games each of the 6 partnerships plays 4 times.

## Next
- Nothing queued.
