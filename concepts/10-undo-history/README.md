# 10 · Undo History
> "You know what happened. Figure out which tiny decision caused it."

**Tags:** deduction · counterfactual reasoning · mystery · **Verdict: Pursue (#2)** · **Status: playable prototype →** open [index.html](index.html) in a browser

## The prototype (built 2026-11-27)

A single HTML file with no server and no install. One town, **Tinkerton**, over one morning (6:00–8:00, in 5-minute steps).
Each day a different single change has been made to the town's settings. Case #1 is 27 Nov 2026, and the day changes at local midnight.

**The pitch in one line:** *Before dawn someone changed one setting (a timer moved by 15 minutes, a switch, or a valve) and changed it back after 8:00. Here's what went wrong. Find it.*

### How a case plays
1. **The headline** is the only free information. It says *what* went wrong, never *when* (for example "The bakery had no bread to sell").
2. **Spend clues** (6 at most):
   - 🔍 **Logbook:** one place's whole morning, everything that happened there. Anything unusual is flagged, as is anything usual that didn't happen.
   - 📷 **Rewind:** a photo of the whole town at one moment. It shows only what you could see from the street: lit windows, chimney smoke, the tram, the bridge, the barge, and people. Fuses, water level, bread and room temperature are only in logbooks.
3. **Name the change** from the 30 suspects. You get 3 tries. A wrong guess says *why* it's wrong: "wouldn't cause the headline", "doesn't fit the Bakery logbook", or "nothing you've seen rules it out".
4. **Score** = clues used, compared with **par**. Par is the fewest clues a perfect detective needs *without knowing the answer* (minimax). The reveal shows the whole causal chain and how the suspects narrowed (30 → 8 → 2 → 1).

**Usual morning** is a free toggle that shows a normal morning. Scrub it or press Play to learn how the town works.

### The town: 11 places, 3 linked systems, cascades across them
- ⚡ **Power:** two lines with fuses that each carry 2 running machines. A 3rd blows the fuse, and that line is dead for the rest of the morning.
  - **Red line:** street lamps, oven, traffic signal, school heater (through a junction box).
  - **Blue line:** pump, coffee machine, drawbridge.
- 💧 **Water:** the pump fills the tower. Showers and sprinklers drain it. Overflow floods the square, and a dry tank wilts the greenhouse.
- 🚋 **People and transport:**
  - The milkman needs the lamps.
  - The bakery needs his milk.
  - The tram driver needs coffee.
  - The tram waits at a dark signal or a flooded square, and can't cross a raised bridge.
  - Kids walk if the tram is late. Commuters miss the 7:50 train.
- **Butterfly chains the solver found** (the moments we want):
  - Lamps switched off early → the milkman trips in the dark → no milk → **flat bread**. (Case #1.)
  - Lamps left on 15 minutes longer → Red fuse blows when the oven starts → signal dark → tram delayed, *and* a **freezing classroom**.
  - The school switched to the Blue line at the junction → Blue blows at 7:10 while the bridge is up → the bridge is **stuck up** → **kids never reach school**.
  - Pump started early → tower overflows → flooded square slows the tram → **kids late**.

### Fairness, checked by the game itself
For every possible change, the game simulates the whole morning in advance (30 simulations, done in a few milliseconds at load). A (change, headline) pair only becomes a case if:
- no other change leaves *exactly* the same evidence everywhere, so the case can be solved;
- at least 2 changes could cause the headline, so the headline doesn't give it away;
- a perfect detective can solve it in 1–3 clues.

That gives **43 cases**: par 1 for 25 of them, par 2 for 18. The first 18 days are a hand-picked order, and the rest follow a seeded shuffle.

### What the solver changed in the design
I used it the way I used the royal lawyers in Tiny Loopholes, as the level-design tool:
- **First version: every case had par 1.** The headline's exact time ("plants wilted at 7:20") often identified the change by itself, and a whole-town snapshot revealed too much.
  - Fix: headlines say *what*, not *when*.
  - Fix: snapshots became photos that show only the outside.
- **A free 8:00 "aftermath" photo** would have been a nice opening screen. But it identified the change outright in most cases, so the game starts with the map greyed out.
- **Some headlines were one-to-one with a place** (no bread → read the bakery logbook → done). Two links across systems fixed that:
  - The bakery needs the milkman's delivery.
  - A flooded square slows the tram.
  
  "No bread" and "kids late" now take a perfect detective two clues.

### Make a case: the 1,000-player idea without a server
The **Make a case** tab lets you be the saboteur:
1. Pick a change and watch its story play out on the map.
2. Choose which of its incidents your friend gets as the headline. The game refuses unfair or give-away choices and explains why.
3. Get a link like `index.html#c=3NN` and send it to a friend.

The code is a scrambled index, so it doesn't spoil the answer at a glance.

### Share text
```
Undo History · Case #1 🍞 No Bread Today
🔍🔍⚖️ solved with 2 clues (par 2)
🔎 30 → 8 → 2 → 1
```

### Testing done
- **40 automated checks pass** in headless Chrome, driving the real UI. They cover:
  - fairness, par and the story containing the headline, for all 43 cases;
  - clue budget, logbook flags, and photos;
  - all three kinds of wrong-guess feedback;
  - solving, and failing after 3 tries;
  - progress surviving a mode switch;
  - friend-code round trips and junk codes being rejected;
  - make-a-case refusing an unnoticeable change and a give-away headline.
- **Screenshots checked** in light and dark mode at 1440 px and 390 px (phone). On phones the map scrolls sideways, and picking a place from the chip row scrolls to it.
- I haven't playtested it with a person yet.

## What to watch for in playtests
1. **The core question from the concept:** does finding the cause feel like an *"aha!"* or like brute force? Watch whether people reason from the headline or just open logbooks in order.
2. **Do people use the Usual morning toggle**, or do they rely on the "unusual" flags in logbooks?
3. **Photo vs logbook:** do players understand that a photo is broad but shallow and a logbook is deep but narrow?
4. **Is the town manual too much?** There are about 10 rules. Watch whether people read it or learn by watching the usual morning.
5. **Par 1 cases:** too easy, or satisfying because the one clue still needs reasoning (for example "Red fuse blew at 6:20 → what else was on?")?

## Known limits / next steps
- **One town and 43 cases** (about six weeks of dailies). More variety needs:
  - more towns or seasonal variants, where the generator and fairness checker already work for any town data;
  - or ±30-minute changes.
- **No crowd features yet.** Stats like "you solved it in fewer clues than 80% of players" and "your sabotage fooled 81% of detectives" need a small server.
- **The logbooks flag anything unusual automatically.** That makes it easier to get into, but it may be too generous for hard-mode days.
- **First-pass art:** inline SVG with a storybook look. The bridge and barge in particular could be more expressive.

---

## Original concept notes

### The game
The aftermath of an incident in a tiny simulated city: a bridge closed, a train late, a greenhouse flooded. Ten minutes ago everything worked.
**Someone made exactly one change.** Find it. You can inspect evidence, rewind parts of the simulation, or test a hypothesis by changing one variable.

### Core loop
Daily case → spend limited investigations (inspect, rewind, test) → name the cause → score by **investigations used** (like Wordle guesses).

### Why it could hook
- **GeoGuessr's inference from evidence**, but causal ("what happened?") instead of spatial ("where am I?").
- **Every case is a little detective story** generated by the simulation, with no writing needed.
- **Player-made cases later:** yesterday's players choose an intervention, and the engine produces today's evidence. *(Prototype: the Make a case links.)*

### 1 / 10 / 1,000
- **1:** generated daily cases. It works fully alone and needs no server. ✅ *prototype*
- **10:** compare investigation paths ("solved in 2"). ✅ *share text + friend links*
- **1,000:** player-made cases, and "your sabotage fooled 81% of detectives".

### Hard problems
- **Uniqueness.** Every possible intervention must leave distinct evidence, or cases become guesswork. ✅ *checked for every case*
- **Don't let it become a quiz.** The candidate set is all 30 possible changes, not 3 options. ✅
- **The simulation must be simple enough to reason about**, but rich enough to produce cascades. ✅ *3 systems, about 10 rules*
