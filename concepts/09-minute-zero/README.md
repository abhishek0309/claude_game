# 09 · Minute Zero
> "Everyone controls three seconds of the same event."

**Tags:** timing · coordination · collective chaos · **Verdict: Pursue (#4), second wave because it needs a server**

## The game
A 60-second simulation (a train station, a delivery that must reach platform 3). Each player chooses **one 3-second slot**
and **one action**: switch a track, open a gate, change a signal, start a conveyor. At a fixed time each day,
every submission is merged into one timeline and the event plays out as a **single shared replay**.

## The missing rule: slot conflicts
Many players will choose the same slot. The fix is a crowd vote:
- **The most-chosen action in each slot wins.** That's coordination without communication.
- **Krillion-style twist:** the players who picked the *winning* action score, and so does whoever predicted the outcome.
- Optional **private objectives** ("make the cheese train arrive first") create sabotage and comedy.

## Why it could hook
- **Appointment viewing:** the replay runs at 9 pm and everyone watches the same disaster.
- **One replay clip is the share artifact.**
- **Every player can say "my switch did that".**

## 1 / 10 / 1,000
- **1:** practice mode where you control all 12 slots. It's a timing puzzle on its own, but a different game.
- **10:** thin slots can be filled with default or bot actions.
- **1,000:** voting per slot becomes a real collective decision.

## Hard problems
- **It needs a server from day one**, because the collective is the point.
- **The simulation must be deterministic and the replay readable** (people need to see what caused what).
- **Low-traffic days** must still be fun.

## Smallest playable test
The solo practice mode: a tiny rail network, 12 slots, 5 actions and a replay.
**Question to answer:** is the replay fun to watch? If not, the collective version won't save it.
