# Pendrive Racing

A turn-based car race for 1 to 6 players, drawn in blue pen on notebook paper.
The paper can be squared, hexagonal, or tiled with Penrose tiles or "hats",
patterns that never repeat. The name is a pun on Penrose and driving (and, in
Spanish, a USB stick). It is the classic school game (also known as Racetrack or
Vector Rally) for the browser, with bots and a course editor.

**Play it here: <https://emgilfuster.github.io/pendrive-racing/>**

The whole game is one file, `index.html`. It has no build step and works
offline. Only online play needs the internet: it then loads a small MQTT
library from a CDN.

## Play

Play online at <https://emgilfuster.github.io/pendrive-racing/>, on a computer
or a phone.

To play from your own copy, open `index.html` in a browser. That is all.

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
- **Real time** (online games only): everyone gets their options at the same
  moment, and each car moves the moment its driver picks. Quick drivers move
  first; the others see it and can react. Picks are ordered by how long each
  driver took, timed on their own device, so a slow connection is no
  disadvantage. Bots think for 2 to 6 seconds, and hurry once every human has
  picked.
- The order in which drivers pick is shuffled every round.
- A race is 1, 2 or 3 laps. You must cross the finish line on a clean move.
  If several cars cross in the same turn, the one that crossed earliest within
  the move wins.

### Crashing

- **Wall:** if your move leaves the road you stop on the last road square
  before the edge. You lose all momentum and sit in the pits for half your
  impact speed (rounded up) in turns.
- **A car standing still** (in the pits, or one that did not move this turn)
  counts as a wall for whoever drives into it. The standing car is not
  moved or penalised.
- **Two moving cars:** if cars end a move on the same square, they crash and
  bounce. Each one stops on the last free square before the crash, and their
  momentum is shared like in a real (dissipative) collision: with u the
  average velocity of the cars in the crash, each car's momentum for the next
  turn becomes u − ½ (v − u), where v is the move it was making. Head-on at
  equal speed, both roll back at half speed; in a rear-end crash the car in
  front gets shoved forward and the one behind slows down. Nobody goes to the
  pits. Paths that only cross do not count.
- **Bumpy cars** (a setup option, off by default): after a crash between
  moving cars, the cars settle on the squares around the crash square
  instead, each nudged the way its new momentum points, never through a wall,
  and preferring squares from which it can still steer clear of the wall. A
  car that lands on another moving car's square shoves it: the two share
  momentum the same way, and the shoved car settles around its own square,
  possibly shoving the next one. However long the chain, each car takes at
  most one damage point per turn. Cars standing still are never shoved.
- **3 hits = death** (a setup option, off by default): a car's third crash
  puts it out of the race. Its wreck fades away and no longer blocks anyone.
  If every car is out, nobody wins.

When two or more people race (on one device or online, whatever the number
of bots), the last one still racing is asked whether they would still like
to finish. If not, a bot drives their car home, so the others are not kept
waiting; online, they get their car back for the next race.
- Every crash into a wall or a standing car costs one damage point. A crash
  between moving cars costs one unless both cars were crawling: if a car's
  speed plus the fastest other car's in the crash adds up to less than 2.5
  tiles a turn, they bump off each other unharmed. On the page a crash that
  cost top speed leaves a big star, a harmless bump a few small rings, in the
  colours of all the cars involved.
  Each damage point
  lowers your top speed by 1 for the rest of the race, down to a minimum of
  2, and counts as a hit in 3 hits = death.

### Papers and tiles

The game runs on five kinds of paper: squares, hexagons, Penrose rhombs,
Penrose kites & darts, and the "hat" (the 2023 aperiodic monotile, or
"einstein"). The last three never repeat. The same rule works on all of them:

- Your car sits in a tile (on squared paper, on a line crossing).
- Your **velocity** is the arrow from the tile you came from to the tile you
  are on.
- Each turn you aim at the tile under the tip of that arrow (on the tiling
  papers it is outlined). Your options are every tile touching it, along an
  edge or only at a corner.

On squares and hexagons this is exactly the classic rule. On the tiling papers
velocity is no longer a whole number of steps, so the speed shown can be
something like 2.4.

**Speed** is the length of the velocity arrow, measured in tile spacings
(squares: one square; tiling papers: scaled so the average tile is as big as
one square). Top speed and crash penalties use this length. On squared paper
a diagonal step therefore counts as about 1.4.

## Setup options

| Option | What it does |
|---|---|
| Course | Four built-in courses, plus any you have drawn |
| Drivers | 1–6 cars; each can be a human or a bot. Tap a car to pick its colour from nine (red, orange, sky, green, magenta, black, brown, teal, plum); a colour another driver has is greyed out, so no two cars share one. Online guests pick theirs in the lobby |
| Laps | 1, 2 or 3 |
| Top speed | 6, 7 or 8 steps per turn |
| Paper | Squares, hexagons, Penrose rhombs, kites & darts, or hats. Every course works on all of them. A close-up next to the options shows the paper at the chosen tile size, with a car and its options. Each race slides the paper by a random amount (within one cell on squares and hexagons, up to a tile's width on the tilings), so the best lines round the curves change from race to race |
| Tile size | 1× or 2×. Bigger tiles make every step longer on the same course, so races are shorter. Top speed counts tiles |
| Turns | All at once (secret picks), one by one (in a random order each round), or real time (online only) |
| Bumpy cars | Crashed cars settle around the crash and shove the cars next to them, in a chain (see Crashing). Off by default |
| 3 hits = death | A car that crashes 3 times is out of the race. Off by default |
| Touch controls | Big buttons for touch screens (on by default on phones and tablets) |

Moves that would hit a wall are always marked with a red cross.

## Controls

The **how to play** button on the setup screen, or **?** during a race, opens
a page with the rules and diagrams. It does not pause the race, so it is safe
to open during an online game.

- **Mouse:** click one of the circles around your car. Each circle shows its
  key. The dashed line shows where you would end up with no change. A red
  cross marks a move that would hit a wall.
- **Touch:** tap a circle to select it (the line to it lights up), then tap it
  again to go. Or use the **touch controls** in the corner: its buttons are laid out
  like the circles around your car, each with an arrow pointing the way that
  move goes. Tap one to select, tap it again or press "go" to drive.
- **Keyboard:** each circle shows its key. Keys follow the direction of the
  option: `Q W E / A D / Z X C` like a compass. The numpad works
  too. On the tiling papers some options get extra letters (`R`, `F`, ...)
  when there are more than eight.
- **Zoom and look around:** pinch or drag with your fingers, or on a laptop
  use trackpad pinch / ctrl+scroll to zoom and scroll or drag to move. The
  `−` `+` buttons zoom, `map` shows the whole page, and `⌖` goes back to
  following the driver. Each new turn follows the driver again.
- **Small screens:** the view zooms in on the driver's options, but never
  closer than about 11 tiles across on a phone (8 on a laptop), so slow cars
  still see the road ahead. While zoomed in, a small **minimap** in the
  corner shows the whole course with a dot for each car; tap it to fold it
  away, and tap "map ▸" to bring it back.
- **Esc** or the **☰** button opens the pause menu: resume, redo this round's
  picks, restart, or exit to setup.
- **Fast replay:** when the race is over, **▶ fast replay** in the results
  plays the whole race again at about 0.4 seconds a round, crashes included.
  The cars drive smoothly and all at once, whatever the turn mode was.
  Pause it, or stop it with **✕ stop** or **Esc**. Online guests can watch it
  too, each on their own screen.

## Drawing a course

1. On the setup screen choose "draw a new course".
2. Drag one closed loop on the page. The start line goes where you began,
   facing the way you drew.
3. Adjust the road width, reverse the direction, or click the road to move
   the start line.
4. Name it and save.

Saved courses are kept in the browser's local storage, so they stay on the
device and browser where you drew them. When you host an online game, guests
get your course automatically.

### Crossings and progress

There are no hidden checkpoints. The game measures your progress along the
line you drew, in the direction you drew it, and a lap counts when you have
gone the full length of that line. Bots aim for the same thing: ground gained
along the line, not distance travelled.

To work this out, the game follows each move along the road in small steps,
staying on the stretch of line you were on. So at a crossing you stay on your
own stretch, and cutting across, or reversing out of, a loop does not count as
driving it. If you turn onto another stretch, your progress stops counting
until you are back where you left the line. A loop may cross itself, but:

- **Do** cross at a clear angle, close to a right angle.
- **Do** leave a gap between parts of the road that pass close to each other.
  Where two stretches touch or run side by side, a car can hop from one to the
  other.
- **Don't** let a crossing be a tempting shortcut. Crossings are open
  junctions, so a car can turn there, but it gains nothing until it comes
  back to where it left the line. A tempting wrong turn just costs time.
- **Don't** put a crossing right next to the start line.

## Bots

A bot looks five turns ahead at how much ground each of its moves could gain,
and only accepts positions it could still brake to a stop from. It does not
always take the best move: it picks at random, weighted towards the better
ones (a move worth one tile less is about e to the power 1/temper times less
likely). Each bot gets its own temper at the start of a race, between 0.4
(sharp) and 1.2 (loose), so bots drive different lines instead of queueing on
the same one. A bot that ends up off
its stretch of the line (after a crash or a bump at a crossing) drives back to
where it left it, then carries on. Bots follow the same
top speed and damage rules as humans.

Bots never see anyone's secret pick, a bot's or a human's. Instead a bot
guesses where each car that has not moved yet is likely to go (from what
everyone can see: where it is and how fast it is going), and steers away from
tiles another car is likely to take, so it is as likely to crash into a bot
as into a human.

## Play online

1. One player taps **host a game** at the bottom of the setup screen and gets a
   4-letter code.
2. The others open the same page, tap **join a game**, type the code and their
   name. Each of them gets a car on the host's setup screen.
3. The host picks the course and options, adds bots or local players if they
   like, and starts the race.

The host's device runs the race. Everyone else picks on their own screen.
With "all at once" turns everyone picks at the same time and picks stay
secret. If a guest loses connection, a bot drives their car until they are
back. Their phone reconnects by itself and they get the car back. The same
happens if a guest reloads the page: that browser tab remembers the game and
rejoins on its own.

Behind the scenes, messages go through a free public MQTT relay over a secure
websocket (`test.mosquitto.org`, with `broker.hivemq.com` and `broker.emqx.io`
as fallbacks). Nobody has to accept a connection from another device, so it
works on any network, including mobile data, and there is no server to set
up. Keep in mind:

- The host has to keep the page open, with the screen on.
- Guests cannot join once a race has started; the host goes back to setup to
  let more people in.
- These relays are free public test services with no guarantees. If none of
  them answers, the game says so.
- Anyone who knew the 4-letter code could read the game's messages (names and
  moves). Don't type anything private into the name field.

## Credits

The hat tiling is built with the metatile substitution from Smith, Myers,
Kaplan and Goodman-Strauss, "An aperiodic monotile" (2023). The code is ported
from Craig S. Kaplan's [hatviz](https://github.com/isohedral/hatviz)
(BSD 3-Clause licence, Copyright (c) 2023 Craig S. Kaplan).

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The short
version: keep it one file with no build step, and format it with Prettier.

## Licence

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Elies Gil-Fuster. The hat
tiling code keeps its own BSD 3-Clause notice (see Credits).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game: markup, styles and code. The comment at the top of the script explains how it is organised |
| `README.md` | This file |
| `CONTRIBUTING.md` | How to help |
| `CHANGELOG.md` | What changed in each version |
| `LICENSE` | MIT licence |
| `.prettierrc.json`, `.editorconfig` | Code style settings |
| `.claude/launch.json` | Optional: local preview server config for Claude Code |
