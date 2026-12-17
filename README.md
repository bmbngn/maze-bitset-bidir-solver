# maze-bitset-bidir-solver

[![make.fun · u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/bmbngn/maze-bitset-bidir-solver/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/bmbngn/maze-bitset-bidir-solver/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)

Fastest Python maze shortest-path solver: for every maze in the input
file, the number of moves in a shortest path from `S` to `E`, or `-1`
when `E` cannot be reached. One answer line per maze, in file order.

## How it works

The hidden mazes mix open grids, random walls, perfect/looped mazes,
long serpentine corridors and no-path mazes, and no single search is
fastest on all of them, so `main.py` adapts:

- **Bit-set bidirectional BFS first.** Each frontier and visited set is
  one Python big integer (one bit per cell, one extra wall column per
  row so horizontal shifts cannot wrap around a row edge). A whole BFS
  level is a few C-speed shifts/ands, which beats a per-cell Python
  loop whenever the frontier is wide. The bit order is oriented so
  `S` sits in the low digits, where big-int operations are cheaper
  while the frontier covers only part of the grid. Frontier widths are
  measured only every 16 levels — `int.bit_count()` over a 320k-bit
  integer costs as much as half a level.
- **Per-cell finish on corridors.** A bit-set level costs O(cells)
  however narrow the frontier is, so on long corridors and perfect
  mazes (paths of many thousands, frontier of a few cells) the search
  watches for a narrow, plateaued frontier, converts the visited bit
  sets to a byte grid, and finishes with a per-cell bidirectional BFS
  over a padded `bytearray`.
- **No-wall shortcut.** A maze with no `#` at all is answered by
  Manhattan distance after one C-speed scan.

Parsing is bytes-only (`translate` tables, `int(bits, 2)` for the open
mask); the standard library is the only dependency.

## Run

The program reads the only file in `$MAKEFUN_INPUT_DIR` (default
`/input`) and writes the matching `.out` file in `$MAKEFUN_OUTPUT_DIR`
(default `/output`):

```sh
python3 -P -s main.py
```

## Verified

- All 3 public examples (`ex1-brief`, `ex2-edges`, `p1-practice`)
  byte-exact; the practice test (6 mazes, ~273k cells) runs in
  ~70 ms wall including interpreter start on the build machine
  (~44 ms net of a do-nothing program).
- 3,000 random small mazes checked against an independent
  brute-force BFS oracle: no mismatches.
- A synthetic suite of 41 large mazes (~320k cells each: open grids,
  1–37% random walls, lattices, rooms with doors, perfect and looped
  mazes with paths up to ~37k moves, serpentines up to ~107k moves,
  wall-line/diagonal/dense no-path mazes) all match the oracle;
  the slowest single maze took ~0.11 s locally, far inside the
  1.9 s per-test cap.

## License

MIT — see [LICENSE](LICENSE).
