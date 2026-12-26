# Pygame Platformer

A side-scrolling 2D platformer in Python and Pygame. All files are in the root.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install | `python -m pip install -r requirements.txt` | See the Python 3.14 note below |
| Run | `python main.py` |  |

## Where things are

| Path | What it is |
|---|---|
| `main.py` | Game loop, input, drawing and game state. Keep it a coordinator |
| `player.py` | Movement, physics, collision, health and abilities |
| `gamevalues.py` | Every tunable number. Put new ones here, not in the logic |
| `level.py`, `enemy.py`, `weapon.py`, `powerup.py`, `ui.py` | One subject each |
| `.github/agents/` | Longer design rules for gameplay work. Read them before adding a feature |

## Rules

- On Python 3.14 the `pygame` install fails because it has no ready-made build there. `pip install pygame-ce` works instead with the same `import pygame`. Don't install both.
- There are no automated tests. After a change, run it and try the part you changed.
- To check that it starts without a window, set `SDL_VIDEODRIVER=dummy` and `SDL_AUDIODRIVER=dummy`. It should keep running with no error.
- Read `main.py`, `player.py` and `gamevalues.py` before the first gameplay edit.
- Handle horizontal and vertical collision separately.
- The version is in `VERSION`, and the README links to that release. Change both together, and only for a release.
