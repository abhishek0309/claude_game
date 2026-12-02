# 05 · One-Bit Rescue
> "You know how to save someone. You can send only one signal."

**Tags:** asymmetric information · teamwork · deduction · **Verdict: Maybe (viable with an async twist)**

## The game
The **Navigator** sees roads and the destination. The **Observer** sees hidden hazards (floods, broken bridges) but only part of the map.
The Observer may place exactly **one** signal (an arrow, a warning, a marker), and the Navigator must choose a route from it.

## The twist that makes it viable: async, one-to-many
Instead of live 1-to-1 matchmaking, which fails with few players:
- The Observer's signal is **recorded**.
- Many Navigators later interpret **the same signal**.
- Observers are scored by **how many Navigators it saved**, and Navigators by success rate.

This removes the need for players to be online at the same time and adds a crowd score, as in Krillion. The game becomes a daily ritual.

## Why it could hook
- Codenames-style clue-giving without language: no typing, no voice, so it works internationally.
- Failed rescues are funny and shareable ("I put the warning ON the bridge, you drove straight over it").

## 1 / 10 / 1,000
- **1:** weak. It needs a computer Observer or Navigator, or a library of earlier signals.
- **10:** works async once a library of signals exists.
- **1,000:** signal conventions emerge, a community language of one symbol.

## Hard problems
- Map generation where one signal *can* be enough but isn't obvious.
- The cold start: seed it with signals we design ourselves.

## Smallest playable test
Generated 7×7 maps, 3 signal types, and hot-seat play (two people, one screen, taking turns).
**Question to answer:** do people argue afterwards about what the signal meant? That argument is the hook.
