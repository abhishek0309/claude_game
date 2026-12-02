# 07 · Hand-Me-Down
> "You inherit someone else's invention, and you can change only one thing."

**Tags:** creative engineering · remixing · improvisation · **Verdict: Park (or rebuild without physics)**

## The game
A Rube Goldberg machine built to make toast. Your task is to rescue a cat with it, and you may add, remove or rewire **one** component.
The next player has to launch a watermelon with the same machine. Every machine carries its whole history.

## Why it could hook
- The **time-lapse of a machine's evolution** is an amazing share artifact.
- Comedy is built in: toast to cat to watermelon.

## Why I'd park it
- **It's the most expensive concept.** It needs a 2D physics engine, a machine editor and automatic goal checks.
- **Physics checks are flaky.** Tiny differences change the outcome, so "did it rescue the cat?" isn't always reliable.
- **One change is often not enough.** Many inherited machines can't reach the next goal, so a solver is needed, and solving physics is hard.
- **The solo stage is weak.** It needs a chain of earlier players.

## The rebuild that could work
Replace physics with a **deterministic grid machine** (conveyors, switches, pushers, like a tiny factory game).
Goals become checkable, a solver becomes possible, and the time-lapse survives. At that point it's close to
[06](../06-fix-one-break-one/) and [01](../01-tiny-loopholes/), so decide after those are prototyped.
