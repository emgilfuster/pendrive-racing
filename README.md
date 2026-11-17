# Notebook Racing

A turn-based car race for 1 to 6 players, drawn in blue pen on a sheet of squared
notebook paper. It is the classic school game (also known as Racetrack or
Vector Rally) for the browser, with bots and a course editor.

The whole game is one file, `index.html`. It has no dependencies and no build
step, and it works offline.

## Play

Open `index.html` in a browser. That is all.

If you prefer a local server (some browsers restrict saved courses for files
opened straight from disk):

```bash
python3 -m http.server 8765
```

Then visit <http://localhost:8765>.

## Rules

- Every car has a position on the grid and a **momentum**: the move it made on
  its last turn.
- On your turn you change your momentum by one step: any of the 8
  directions on squared paper, or any of the 6 on hexagon paper. Your car then moves by the new momentum. Speed builds up slowly
  and takes just as long to shed, so brake before the corner, not in it.
- **Turns are simultaneous** by default. Each player picks in secret, then all
  cars move at once. With **one by one** turns, each car moves as soon as its
  driver picks, so later drivers see where the earlier ones went.
- The order in which drivers pick is shuffled every round.
- A race is 1, 2 or 3 laps. You must cross the finish line on a clean move.
  If several cars cross in the same turn, the one that crossed earliest within
  the move wins.

### Crashing

- **Wall:** if your move leaves the road you stop on the last road square
  before the edge.
- **Another car:** if two cars end on the same square, every car that drove
  there bounces back to where it started the turn. A parked car that gets hit
  is not penalised. Paths that only cross do not count.
- Either way you lose all momentum, sit in the pits for half your impact
  speed (rounded up) in turns, and take one damage point.
- Each damage point lowers your top speed by 1 for the rest of the race, down
  to a minimum of 2.

### Hexagon paper

On hexagon paper cars sit in the middle of the hexagons. Speed is counted in
hexagon steps, so all six directions cost the same; on squared paper a
diagonal step covers more ground than a straight one for the same speed.

## Setup options

| Option | What it does |
|---|---|
| Course | Four built-in courses, plus any you have drawn |
| Drivers | 1–6 cars; each can be a human or a bot |
| Laps | 1, 2 or 3 |
| Top speed | 4–8 steps per turn. 6 is standard, lower is easier, higher is harder |
| Paper | Squares (8 directions) or hexagons (6 directions). Every course works on both |
| Cell size | 1×, 1.5× or 2×. Bigger cells make every step longer on the same course, so races are shorter. Top speed counts cells |
| Turns | All at once (secret picks) or one by one (in a random order each round) |
| Allow coasting | Adds a ninth option: keep your momentum unchanged |
| Training wheels | Marks the moves that would hit a wall with a red cross |

## Controls

- **Mouse or touch:** click or tap one of the circles around your car. The
  dashed line shows where you would end up with no change.
- **Keyboard:** `Q W E / A D / Z X C`, or the numpad, laid out like the
  circles. `S` or `5` coasts when coasting is allowed. On hexagon paper the
  six directions are `Q E / A D / Z C` (numpad `7 9 / 4 6 / 1 3`).
- **Esc** or the **☰** button opens the pause menu: resume, redo this round's
  picks, restart, or exit to setup.
- **Small screens:** the view zooms in on the car whose turn it is. Use
  "whole map" to see the full course, and tap the map to zoom back in.
  Landscape works better than portrait.

## Drawing a course

1. On the setup screen choose "draw a new course".
2. Drag one closed loop on the page. The start line goes where you began,
   facing the way you drew.
3. Adjust the road width, reverse the direction, or click the road to move
   the start line.
4. Name it and save.

Saved courses are kept in the browser's local storage, so they stay on the
device and browser where you drew them. Loops may cross themselves.

## Bots

A bot looks five turns ahead for the line that gains the most ground, and only
accepts positions it could still brake to a stop from. Bots follow the same
top speed, damage and coasting rules as humans and never see a human's hidden
pick.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game: markup, styles and code |
| `README.md` | This file |
| `.claude/launch.json` | Optional: local preview server config for Claude Code |
