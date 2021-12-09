# Requirement clarifications

## Alternate paths

- definition of a "standard" maze precludes loops/islands within the the graph,
? is this restriction in effect for our assignment?

## Entrance position

- okay for entrance to always be 0,0? if yes, makes some things easier
- adventurer's map of visited-rooms can align coordinates exactly with maze
  - versus: map origin relative to map coord of maze entrance,
    must translate between maze/map coords
- adventurer's traversal path will always be in single quadrant wrt entrance
  - map only adds coords in a positive direction from 0,0
  - versus: map X or Y coord can go negative, which clashes with 0-based indexing

## Impassable rooms

- no way to enter
- contrast: dead-end, which has single door

# Maze generation

- lots and lots of algorithms
  https://en.wikipedia.org/wiki/Maze_generation_algorithm

## Recursive

- looks simple to implement, perfect efficiency
- produces a lot proportion of rooms w/ 3 or 4 doors
- ! may not support impassable areas w/o some tricks

## Golden Path

- self-devised approach
- start by defining a successful path from entrance to exit
- early success/fail determination for whether solution is passable
  - either reaches exit, or paints itself into a corner
- multiple extension strategies after this step

### Pulse

- iteratively extend into unvisited cells, to create dead-ends
- ? perhaps could lead to alternate successful paths
- new cell gains exactly 1 door to an already active cell
- new cell MAY gain 0+ doors to other inactive cells
  - NOT within current extension round, else alternate path possible/likely
  - might accelerate process by reducing number of iterations necessary

### Tendril

- recursively send tendrils from random points on parent path/tendril
- should give longer dead-end paths

# Maze traversal

- ? optimal approach is... Bread-First (BFS)?
- maintain a separate map of visited rooms, not a flag in Room itself
- also keep track of rooms not yet visited, but known to exist via:
  - door from visited room
  - visibility potion radius from visited room
  - a prior knowledge that maze is a rectangle
