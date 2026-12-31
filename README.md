# ♟️ Quoridor

A game of passage and obstruction.

> **▶️ Play it live:** click the **Pages** link in this repo's description — no install, no build, works in any modern browser.

A digital implementation of the classic abstract strategy board game. Two players race their pawns across a 9×9 board. On each turn you either **move your pawn** one square (or jump over your opponent) or **place a wall** to obstruct the path. First to reach the opposite side wins.

## How to play

1. **Player I** (golden pawn) starts at the bottom of the board and aims for the top row.
2. **Player II** (azure pawn) starts at the top and aims for the bottom row.
3. **On your turn**, either:
   - **Move your pawn** — click a highlighted square to move one step (or jump over your opponent if adjacent).
   - **Place a wall** — tap *⊞ Place Wall* to switch to wall mode, then click a wall slot. Walls span two cells and block passage between them.
4. **Walls cannot completely block** a player from reaching their goal — the game checks for a valid path before allowing a placement.
5. **First to reach the opposite side wins.**

## Features

- **Full Quoridor rules** — pawn movement, jumping over an adjacent opponent, side-jumps when a straight jump is blocked
- **Wall placement** — horizontal and vertical walls spanning two cells, with overlap and cross checks
- **Path validation** — the game runs a BFS to confirm both players still have a path to their goal before allowing a wall placement
- **10 walls per player** — shown as pips on each player's card; used walls are dimmed
- **Move highlighting** — valid moves are highlighted on the board for the current player
- **Mode toggle** — switch between Move mode and Wall mode; the button text changes and the status bar updates
- **Turn indicator** — the active player's card is highlighted and the status bar shows whose turn it is and what they can do
- **Goal row highlights** — subtle top/bottom row tints show each player's target
- **Column labels** — A–I along the top of the board
- **Win overlay** — announces the winner with a flavor line and a *Play Again* button
- **New Game** — reset button below the board
- **Fully offline** — no network, no accounts, no dependencies; everything is client-side

## Playing the hosted app

The app is deployed via **GitHub Pages**. The **Pages** link in the repo description opens the live version directly — nothing to download, nothing to configure.

- **Works fully offline** once loaded — it's a single self-contained HTML file. Fonts (Cinzel, Crimson Pro) load from Google Fonts on first load and are cached by the browser afterward. No server, no accounts, no data leaves the device.
- **Two players, one device** — the game is hot-seat: players take turns on the same phone or computer.
- **No state to lose** — each game is self-contained; closing the tab just means starting a new game.

### Files in this repo

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles, game engine, and rendering (this is what GitHub Pages serves) |

That's it — a single file. No build step, no libraries, no assets.

## How it works

- **Board** is a 9×9 grid (`CELLS = 9`), rendered as absolutely-positioned cells with a gap between them. The gap is where walls live.
- **Pawns** are stored as `[row, col]` pairs in `state.pawns`. Player 0 starts at `[8, 4]` (bottom center), player 1 at `[0, 4]` (top center).
- **Walls** are stored in two maps: `state.hWalls` (horizontal) and `state.vWalls` (vertical), keyed by `h_r_c` / `v_r_c`.
- **`wallBlocks(r1, c1, r2, c2)`** checks whether a move between two adjacent cells is blocked by a wall. A horizontal wall at `(r, c)` blocks passage between rows `r` and `r+1` at columns `c` and `c+1`; a vertical wall at `(r, c)` blocks passage between columns `c` and `c+1` at rows `r` and `r+1`.
- **`getValidMoves(player)`** returns all legal moves for a pawn: one step in each direction (if not blocked), plus jump-over logic when the opponent is adjacent.
- **`pathExists(player, hWalls, vWalls)`** runs a BFS from the pawn's current position to the goal row, respecting walls. It's used by `canPlaceWall()` to reject walls that would completely trap a player.
- **`canPlaceWall(type, r, c)`** checks bounds, overlap with existing walls (same type and cross type), and path validity for both players.
- **`placeWall(type, r, c)`** places the wall, decrements the current player's wall count, and advances the turn.
- **`movePawn(player, r, c)`** moves the pawn, checks for a win, and advances the turn.
- **`renderBoard()`** clears and redraws cells, highlights valid moves, and positions pawns absolutely.
- **`renderWalls()`** draws wall slots (8×8 horizontal and 8×8 vertical) and wires up click handlers in wall mode.
- **`renderPips()`** updates the wall-remaining pips for each player.
- **`updateCards()`** highlights the active player's card.
- **`updateStatus()`** updates the status bar text based on the current player and mode.

## Notes

- **Hot-seat play** — both players share one device and take turns. There's no AI opponent and no online multiplayer.
- **Wall placement validation** — the game rejects walls that would leave either player with no path to their goal. It also rejects walls that overlap existing walls (same type at the same position, or a horizontal wall crossing a vertical wall).
- **Jumping** — if the opponent is directly adjacent and the square beyond is free (and not blocked by a wall), the pawn jumps over. If the square beyond is blocked, the pawn can side-jump to either side of the opponent (if those squares are free and not wall-blocked).
- **Wall rendering** — the wall layer is inset 14px to match the board padding; walls are positioned in the gaps between cells and span two cells.
- **Win condition** — player 0 wins by reaching row 0; player 1 wins by reaching row 8.
- **Column labels** (A–I) are decorative, not interactive.
- Styling lives in the `<style>` block in `<head>` (omitted from the redacted copy shared in chat, but present in the real file).
- **Deployment:** nothing to configure. Push to the default branch and GitHub Pages serves `index.html` from the repo root. The **Pages** link in the repo description is the canonical way to play.
