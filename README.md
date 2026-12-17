<div align="center">

# AI-Powered Tic-Tac-Toe

**Terminal Tic-Tac-Toe with a minimax computer opponent.**

A single Python file with no dependencies. Play against the computer or against another person on the same keyboard.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

</div>

## Features

- **Single player**: play X against the computer (O). You choose whether to move first.
- **Two player**: X and O take turns on the same terminal.
- **Minimax AI**: the computer searches every remaining move to the end of the game, so it never loses. The best you can get against it is a draw.
- Prints the board after each move and announces the winner or a draw at the end.

## How it works

The board is a list of 9 cells: `0` is empty, `-1` is X, `1` is O.

- `analyzeboard` checks the 8 winning lines (3 rows, 3 columns, 2 diagonals) and returns the winner, if any.
- `minmax` recursively tries every empty cell for the current player and scores the result from that player's point of view (win `1`, draw `0`, loss `-1`), negating the score at each level (the negamax form of minimax).
- `CompTurn` runs that search for each possible move and plays the one with the highest score.

There is no pruning or depth limit. On a 3x3 board the full search is still fast.

## Getting started

Requires Python 3.

```bash
git clone https://github.com/talha-shahzad/AI-Powered_Tic-Tac-Toe.git
cd AI-Powered_Tic-Tac-Toe
python game.py
```

## How to play

1. Enter `1` for single player or `2` for two player.
2. In single player, enter `1` to move first or `0` to let the computer start.
3. Enter a position from 1 to 9 when asked:

```
1 2 3
4 5 6
7 8 9
```

Choosing a cell that is already taken prints "Wrong Move" and ends the game. Positions must be whole numbers from 1 to 9.

## Project structure

```
game.py    game logic, minimax AI and the terminal interface
LICENSE    MIT License
```

## License

Released under the [MIT License](LICENSE).
