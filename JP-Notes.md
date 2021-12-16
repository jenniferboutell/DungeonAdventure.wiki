# Requirement clarifications

## Loops and islands

The definition of a "standard" maze precludes loops/islands within the the graph.

Q: Is this restriction in effect for our assignment?

A: ([per Tom](https://uwtgc-sde2021-2022.slack.com/archives/C02FT10SA2Y/p1638806411138600)):
  _"Loops or islands are fine. I merely wanted you to work on something to generate some kind of a maze
  and perhaps incorporate some of the things you learned in 501 as part of that process."_

If part of a loop overlaps with entrance-to-exit path, this creates effectively an alternate path.

Whereas a loop that is contained within a single offshoot from traversable path is more easily ignored.

## Entrance position

Q: Okay for entrance to always be at (0,0) of dungeon's full grid?

A: ...?

Consider the following _logical_ breakdown:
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

However... **see the K.I.S.S. portion of the hierarchy discussion below** which eliminates much of the structural complexity described above.

## Impassable rooms

- Space with no way to enter.
  - Standalone impassable room would thus have zero doors.
  - May span multiple rooms (grid cells), but door through collective perimeter.
- Contrast: dead-end room, which has single door.

# Room collection hierarchy

- As originally imagined, our set of classes consisted only of the following:
  - `Adventurer`
  - `Room`
  - `Dungeon` - collection of rooms, also describes the maze
  - `DungeonAdventure` - essentially, the game; glues together Adventurer and Dungeon

## More granular?

May benefit by additional classes, due to the following:
- Multiple views of rooms needed:
  1. full dungeon/maze, i.e. all rooms.
  2. only visited/seen subset of rooms.
- The collection of rooms is assumed to be a simple rectangle, i.e. a grid.
  - Not a stated requirement of assignment, but more difficult without it.
  - Operations against a grid of cells naturally forms a logical subset.
- Could make usable functionality available sooner, and thus better facilitate task delegation among team.
  - **Blocking is our enemy!**
- Proposal:
  - `Room`
  - `Grid` - rectangular collection of Rooms.
  - `Dungeon` - refers to full Grid, also defines maze.
    - Tracks items in rooms: pillars, pits, potions... (grues?)
  - `Map` - irregularly shaped contiguous subset of Grid.
    - Subset updates as Rooms visited and visibility potions used.
    - Rendering omits/obscures contents of Rooms seen via potion, but not yet visited.

## K.I.S.S. ("Keep It Simple, Stupid!")

- OTOH... we need to just **Get This Done.**
  - If a certain piece of state info resides in a class other than to which it logically belongs,
    but it more easily gets the job done there, then maybe just take the path of least resistance?
- For example:
  - `Dungeon` implements traversal itself, tracks position of `Adventurer`.
  - `Room` tracks whether `Adventurer` has visited and/or seen via potion.
- Minimize "cross-talk" among classes
  - If position and traversal are instead implemented in `Adventurer`,
    then `Adventurer` will need to query `Room` and/or `Dungeon`.

# Maze generation

Lots and lots of algorithms:

https://en.wikipedia.org/wiki/Maze_generation_algorithm

Many produce results that are not aesthetically pleasing.
But aesthetics are not a stated goal of the assignment.

## Randomized DFS

https://en.wikipedia.org/wiki/Maze_generation_algorithm#Iterative_implementation

- Looks simple to implement.
- Beyond certain grid size, must use iterative approach rather than recursive to avoid stack overflow.
- Result has low branching, long passages.

## Recursive Division

https://en.wikipedia.org/wiki/Maze_generation_algorithm#Recursive_division_method

- Looks simple to implement, has perfect efficiency.
- Result has very high branching, of which large proportion of rooms have 3 or 4 doors.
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
