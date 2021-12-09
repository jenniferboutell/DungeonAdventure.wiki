# Requirement clarifications

## Alternate paths

The definition of a "standard" maze precludes loops/islands within the the graph.

Q: Is this restriction in effect for our assignment?

A: ([per Tom](https://uwtgc-sde2021-2022.slack.com/archives/C02FT10SA2Y/p1638806411138600)) "Loops or islands are fine.
I merely wanted you to work on something to generate some kind of a maze and
perhaps incorporate some of the things you learned in 501 as part of that process."

## Entrance position

Q: Okay for entrance to always be at (0,0) of dungeon's full grid?

A: ...?

- Adventurer has a map of visited rooms, which is a subset of dungeon's full grid.
- Assume adventurer does not know in advance:
  - Dimensions of dungeon's grid.
  - Location of entrance relative grid, other than being along a side.
- Map starts with visibility of only one room: The entrance.
  - Entrance is de facto the initial origin of the map.
- As more rooms visited/seen, map expands to encompass them.
- Simpler if origin can align coords exactly with dungeon's full grid.
  - Versus: map origin relative to map coord of maze entrance,
    such that necessary to translate between maze/map coords.
- Traversal path will always be within a single quadrant wrt entrance.
  - As map expands, its range of coords remain >= 0 in both axes.
  - Versus: map X or Y coord can go negative, which conflicts with syntactical
    requirement of 0-based indexing into arrays and (quasi-array) lists.

## Impassable rooms

- Space with no way to enter.
  - Standalone impassable room would thus have zero doors.
  - May span multiple rooms (grid cells), but door through collective perimeter.
- Contrast: dead-end room, which has single door.

# Maze generation

- Lots and lots of algorithms:
  https://en.wikipedia.org/wiki/Maze_generation_algorithm

## Recursive

- Looks simple to implement, has perfect efficiency.
- Produces a large proportion of rooms w/ 3 or 4 doors.
  - ...which is fine, from assignment perspective, but not aesthetically pleasing.
- May not support pre-seeded impassable areas w/o some additional logic.
  - Likely easier to instead convert dead-ends into impassable rooms,
    subsequent to maze generation.

## Golden Path

- Self-devised approach.
- Start by defining a successful path from entrance to exit.
- Early success/fail determination for whether solution is passable.
  - Either reaches exit, or paints itself into a corner.
- Multiple extension strategies after this step; see below.

### Pulse

- Iteratively extend into unvisited cells, to create dead-ends.
- Potential for islands/loops, even alternate successful paths.
- Each new cell gains _exactly 1 door_ to an _already active_ cell.
- Each new cell _may gain 0+ doors_ to other _inactive_ cells.
  - "Inactive" meaning not within current extension round;
    else increases likelihood of island/loop.
  - Might accelerate process by reducing number of iterations necessary.

### Tendril

- Recursively send tendrils from random points on parent path/tendril.
- Should give longer dead-end paths.

# Maze traversal

Q: What is optimal approach for finding path to entrance
A: Breadth-First Strategy (BFS)? (I think)

- Maintain a separate map of visited rooms.
  - Not a "visited" flag in Room itself, as Tom used in naive example.
- Also keep track of rooms not yet visited, but known to exist via:
  - Door from visited room.
  - Visibility potion radius from visited room.
  - A prior knowledge that maze is a rectangle.
