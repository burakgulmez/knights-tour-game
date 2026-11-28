# ♞ Knight's Tour

Move a chess knight so that it visits every square of the board exactly once.

**Play:** https://burakgulmez.github.io/knights-tour-game/

## How to play

- Pick a board size (5×5 to 8×8) and click any square to place the knight.
- Click a green dot to jump there; visited squares are numbered.
- If the knight gets stuck, the game tells you which squares it could have reached and why they are blocked.
- Squares that can no longer be reached are outlined in red as an early warning.

## Hints, solvers and algorithms

- **Hint** uses Warnsdorff's rule (go where the fewest onward moves remain).
- **Solve from here** finishes the tour with an iterative backtracking search and animates it.

## Running locally

A single `index.html` with no dependencies — open it in any modern browser.
