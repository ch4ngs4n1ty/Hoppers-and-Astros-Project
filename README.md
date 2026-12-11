# Hoppers & Astros
**Java · JavaFX · Breadth-first search · Puzzle interfaces**

Two grid puzzles sharing one configuration-based BFS solver, with command-line solvers, interactive text interfaces, and JavaFX GUIs.

- **Hoppers:** hop over frogs and remove them to reach the target configuration.
- **Astros:** move pieces across the grid to bring the astronaut home.

[Shared solver](src/puzzles/common/solver/Solver.java) · [Hoppers model](src/puzzles/hoppers/model/) · [Astro model](src/puzzles/astro/model/)

## Run without a GUI

Use **JDK 21 or newer**: the solver calls `List.addFirst`. From the repository root on macOS/Linux:

```bash
mkdir -p build/classes
find src/puzzles -name '*.java' ! -path '*/gui/*' > sources.txt
javac -d build/classes @sources.txt
java -cp build/classes puzzles.hoppers.solver.Hoppers data/hoppers/hoppers-0.txt
java -cp build/classes puzzles.astro.solver.Astro data/astro/astro-0.txt
```

This compiles the non-GUI packages on the classpath, excluding the JavaFX-dependent module descriptor and GUI classes.

For interactive text play:

```bash
java -cp build/classes puzzles.hoppers.ptui.HoppersPTUI data/hoppers/hoppers-4.txt
java -cp build/classes puzzles.astro.ptui.AstroPTUI data/astro/astro-4.txt
```

Follow the commands printed by each interface.

## JavaFX interface

Install a JavaFX SDK compatible with your JDK and platform. Configure `src/` as the source root and JavaFX on the module path in your IDE. The module is `BFSPuzzleSolver` and requires `javafx.controls`.

Launch `puzzles.hoppers.gui.HoppersGUI` or `puzzles.astro.gui.AstroGUI`, passing the corresponding board path as a program argument. Include the GUI `resources/` folders in the runtime output so the piece images load. Existing IDE run configurations are examples, not a bundled JavaFX installation.

## Architecture

```mermaid
flowchart LR
    UI["JavaFX / text interface"] --> Model["Puzzle model"]
    Model --> Config["Configuration + legal neighbors"]
    Config --> BFS["Shared BFS solver"]
    BFS --> Path["Predecessor path"]
```

Each configuration supplies its neighbors and solution check. The solver tracks visited configurations and predecessor links to reconstruct a solution. Large state spaces can consume substantial memory.

## Examples and checks

[Board files](data/) and [reference outputs](output/) cover Astros, Hoppers, Clock, and Dice. The [input](input/) directory includes scripted PTUI sessions. The non-GUI source compiles with a recent JDK; reference outputs are fixtures rather than a configured unit-test framework.

This is a collaborative RIT Computer Science II project. Source authorship comments and original course artifacts are retained; the shared solver credits Ashwin Jagadeesh.
