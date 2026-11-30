# tictactoe

A tictactoe game written and proven in SPARK. You play against the computer in the terminal.

## Play

```sh
cd solution
gprbuild -P tictactoe.gpr
./obj/game
```

When it is your turn, type a digit from `1` to `9` to place your mark (`X`) and press Enter. The digits follow a number pad: `1`, `2` and `3` are the bottom row from left to right, `4` to `6` the middle row, and `7` to `9` the top row. Type `u` to undo. The computer plays `O`.

## Layout

- `src/tictactoe.ads`, `src/tictactoe.adb`: the board and the moves, with `SPARK_Mode => On` and contracts (for example, every move removes exactly one free slot).
- `src/stack.ads`, `src/stack.adb`: the board history used for undo.
- `src/game.adb`: the game loop.

The same sources are in `problem/` and `solution/`.

## License

See `LICENSE`.
