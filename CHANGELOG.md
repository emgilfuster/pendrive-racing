# Changelog

All notable changes to Pendrive Racing are listed here, newest first.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and version numbers follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.0] - 2026-12-26

### Added
- Drivers pick their colour: tap a car on the setup screen (or, online, in the
  lobby) and choose from nine colours. Three new ones join the six: brown,
  teal and plum. A colour another driver has is greyed out, and online the
  host settles who gets a colour, so no two cars ever share one.
- Each race slides the paper by a random amount, so the tiles sit differently
  against the course and the best lines round each curve change from race to
  race. On squares and hexagons the slide is a random point in one cell of
  the lattice; the tilings, which have no cells, slide by up to a tile's
  width either way. Online, every player gets the same slide.
- A minimap: while the view is zoomed in, a small sketch of the course in the
  corner shows the race line and a dot for each car. A tap folds it away (and
  back); the choice is remembered on that device.

### Changed
- Phones zoom in less: the view always shows at least about 11 tiles across
  (8 on a laptop), so slow cars still see the road ahead.
- On the tiling papers the touch-control buttons show arrows pointing the
  way each move goes, instead of keyboard letters.
- New car colours: red, orange, sky blue, green, magenta and black. Each
  stands out against the paper (the old yellow barely did), against the blue
  ink of the road and doodles, and against the other cars.
- Lakes and tree tops are drawn along the paper's own tiles: squares on
  squared paper, hexagons on hexagon paper, rhombs, kites and darts, or hats.
  Where the tiles are too big for a tree (2× tiles), trees stay doodles.

### Fixed
- Pinching over the touch controls zoomed the whole page, pushing the buttons
  off screen with no clear way back. A pinch there now zooms the track, as it
  would anywhere else, and the buttons keep their place and size.
- On phones held upright the touch controls showed at the bottom right on a
  race's first turn and jumped to the middle at the first tap; they now start
  in the middle.
- In fast replay a car that came to a stop, or stood still, overshot and
  swung back round; it now slows to a halt facing the way it was going.

## [0.4.0] - 2026-12-21

### Added
- Bumpy cars, a setup option (off by default): after a crash between moving
  cars, the cars settle on the tiles around the crash, each nudged the way
  its new momentum points, and shove any moving car they land on, which can
  shove the next one in turn. Each car takes at most one damage point per
  turn, however long the chain.
- 3 hits = death, a setup option (off by default): a car's third crash puts
  it out of the race.
- When two or more people race, the last one still racing is asked whether
  they would still like to finish; if not, a bot drives their car home.

### Fixed
- Taking the inside of a sharp corner (say 90°) or a tight hairpin could stop
  a car's progress from counting, so a human could cross the finish line
  without finishing. On the inside of such a corner the nearest point of the
  centreline jumps from one side of the corner to the other in one small
  step, which progress took for a short cut. Progress now follows the car
  through these corners; cutting across a real loop still does not count.

### Changed
- Bots no longer see other bots' secret picks in all-at-once and real-time
  turns, so they are as likely to crash into a bot as into a human. Instead
  each bot guesses where every car that has not moved yet is likely to go,
  and steers clear of tiles another car will probably take.
- Cars that nudge each other at a crawl (speeds adding up to less than 2.5
  tiles a turn) bump off unharmed; any faster crash between cars still costs
  top speed and a hit. On the page a crash that cost top speed leaves a big
  star, a harmless bump a few small rings, in the colours of all the cars
  involved.
- Bots no longer all take the single best move: each picks at random,
  weighted towards better moves, with its own temper (how loosely it chooses),
  so bots drive different lines instead of queueing one behind the other. In
  6-bot test races they sat on another bot's tile at the same speed less than
  half as often and hit each other about half as often, for about 1–2% more
  turns.
- The race header is simpler and keeps its size: it shows the message, the
  car driven on this device (on a shared device, whoever is picking), and a
  "drivers" button that drops down the full list, one driver per line with
  their full name. Each car shows its speed and top speed, its crashes (three
  hearts in 3 hits = death, turning black as it is hit), lap and status. When several drivers are being waited for, the message gives
  their number instead of their names.

## [0.3.0] - 2026-12-16

### Added
- Fast replay: when a race is over, the results offer a quick replay of the
  whole race, about 0.4 seconds a round. All cars drive at once in one smooth
  motion, even after one-by-one or real-time races, with the whole page in
  view. It works for online guests too.

### Fixed
- Progress is now measured by following each move along the road, so at a
  crossing a car stays on its own stretch. Before, on courses with tight
  loops, cutting across or reversing out of a loop could count as driving
  it, and bots used that trick.
- A bot that ends up on the wrong stretch of road drives back to where it
  left the line, instead of wandering forever.
- After a crash between moving cars, each car now stops on the last free
  tile before the crash. Before, cars that met while following one line both
  backed off together, sometimes all the way to where they started, and
  their momentum was shared again at every step back.

## [0.2.0] - 2026-12-13

### Added
- Real-time turns for online games: everyone picks at once, and each car
  moves the moment its driver picks. Picks are ordered by how long each
  driver took, so a slow connection is no disadvantage. Bots think for 2 to
  6 seconds, and hurry once every human has picked.
- A "how to play" page with diagrams of momentum and braking. It opens from
  the setup screen, the race bar (?) and the pause menu, and never pauses
  the race.
- A hand-drawn logo with a Penrose chequered flag.
- A close-up of the chosen paper and tile size next to those options, with
  a car and its options.

### Changed
- Two moving cars that collide now bounce: they share their momentum, lose
  half of their closing speed, and each takes 1 damage point, but nobody
  goes to the pits. Hitting a car that is standing still counts as hitting
  a wall.
- Car colours were chosen to stay distinct for colour-blind players too.
- Setup screen: laps, top speed and turns sit side by side; on phones the
  course picture sits beside the course list and "how to play" top right.
- "Cell size" is now "tile size", and "move pad" is now "touch controls".

### Removed
- The coasting option.
- Top speeds 4 and 5, and the 1.5× tile size.

### Fixed
- Online guests no longer see cars jump back and forth after each move.
- Guests find a game on any of the relays, even ones that no longer keep
  the host's announcement.

## [0.1.0] - 2026-11-30

First numbered release.

- Squares, hexagons, Penrose rhombs, kites & darts and hat papers.
- Bots, a course editor, and a choice of tile size, laps and top speed.
- Turns all at once or one by one.
- Online play with 4-letter game codes; guests rejoin after a refresh.
- Touch controls and pinch zoom for phones.
- MIT licence.

[Unreleased]: https://github.com/emgilfuster/pendrive-racing/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/emgilfuster/pendrive-racing/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/emgilfuster/pendrive-racing/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/emgilfuster/pendrive-racing/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/emgilfuster/pendrive-racing/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/emgilfuster/pendrive-racing/releases/tag/v0.1.0
