# 06 · Fix One, Break One
> "Solve the problem someone left you. Then create a new problem for the next person."

**Tags:** puzzle generation · strategy · shared evolution · **Verdict: Merge into [01 Tiny Loopholes](../01-tiny-loopholes/)**

## The game
A pipe network that carries water. You inherit someone's machine with one broken pipe. You make exactly two changes:
**repair** the current fault, then **introduce** a new one that is still solvable. The next player inherits your version.

## Why merge rather than build
- Its best idea, **solve it, then author the next challenge**, is exactly Tiny Loopholes' amendment loop, and it plays better there.
- **Player-made breaks tend towards trivial or nasty ones.** Nobody is rewarded for an *interesting* break unless difficulty is scored, which needs data.
- **A linear chain is a bottleneck:** only one person can hold the machine at a time. Branching chains fix that but lose the single history.

## What's worth keeping
- **History playback:** "see what this machine became after 100 players". Good for any evolving shared artifact.
- **Automatic solvability checks:** pipe connectivity is trivial to verify, a nice property.

## If revisited as a standalone game
Branching chains, scoring each break by how long the next 5 players took (rewarding hard but solvable), and a time-lapse of each lineage.
