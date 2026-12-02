# 02 · Ghost Roads
> "The map is old. The city has changed. Find what changed."

**Tags:** deduction · geography · hidden infrastructure · **Verdict: Maybe → playable** · **Status: playable prototype →** open [index.html](index.html) in a browser

## The prototype (built 28 Nov 2026)

A single HTML file with no server and no install. Daily #1 is 28 Nov 2026, and the day changes at local midnight.

**The pitch in one line:** *Here's a city's old map. Since it was drawn, 2 streets have gone, 1 became one-way and someone dug a tunnel. Send couriers, see who arrives late or early, and mark what changed.*

### How a day plays
1. **The old map and the rumour.** You see a 6×6 grid of corners joined by streets, all two-way on the old map. The rumour gives exact counts: 👻 streets gone, ➡️ streets now one-way, 🚇 tunnels dug (0–1).
2. **📡 Send a courier** from any corner (6 at most). Every corner lights up with the minutes the courier took to reach it: 1 minute per block or tunnel, always by the fastest route in *today's* city.
3. **Surprises are coloured against your current theory.** Your theory starts as the old map.
   - 🔴 **Late** (+2): a street your theory relies on is gone or one-way.
   - 🔵 **Early** (−3): a shortcut you haven't found, either a tunnel or a street you wrongly marked gone.
   - A small dot means another courier saw a surprise at that corner.
4. **Mark changes** with the tools: 👻 Gone, ➡️ One-way (tap again to flip, then to clear) and 🚇 Tunnel (tap two corners). Each mark updates the theory, and the surprises it explains disappear. Marks are capped at the rumour's counts.
5. **Submit** when your theory explains every courier. Each change scores 🟩 (exact), 🟨 (right street but wrong kind or direction, or a tunnel with one right end) or ⬛ (missed). Your courier count is compared with **par**.

**The reveal** shows the real city:
- halos on every change (green, amber or red) and your wrong marks dashed;
- the **funnel** of possible cities, courier by courier, for example `532k → 175 → 1`;
- whether your evidence had pinned the city down ("pure deduction") or left several candidates ("part of this was a guess");
- the inspector's route.

**Share text** (no spoilers):
```
Ghost Roads #1 · Owlstead
🟩🟩🟩 3/3 changes found
📡📡 2 couriers (par 2)
🔎 532k → 175 → 1
```

**Other modes:**
- **Practice:** unlimited random cities in Easy (5×5, 2 changes), Normal (6×6, 4 changes) or Hard (6×6, 5 changes).
- **Make a city:** reshape an old map, hide changes, see what share of corners would notice each one, test it against the inspector, and get a `#city=…` link (about 20 characters, checksummed and scrambled). A friend opening the link plays your city with the same rumour and par.
- **Help:** a 4-step guide with a worked diagram, a coach line above the map that changes as you play, and a 💡 hint ladder (described below).

### What the solver changed: the smallest test failed, so the game pivoted
The README's smallest test was **draw the whole hidden network from travel times alone**. I built it first, with an exact solver: a probe's times are right iff (1) no road the city has would have been a shortcut and (2) every corner was reached from a neighbour one minute earlier.

It **doesn't work as a game**. To pin down every street, a perfect detective needs **6–9 probes on 6×6 and 3–5 even on 4×4**. Most cities can't be solved with any 2 probes. The cause is built into grids: from any source, most corners have *two* neighbours one minute closer, and the times can't tell you which way the courier came. With a budget of 5, most of the map would be a coin-flip.

**The pivot: an old map plus a few hidden changes.** The unknowns drop from about 60 streets to 3–5 changes. The evidence becomes *surprises against your theory*, which reads as detective work rather than arithmetic. It also matches the original "architects hide tunnels, one-way streets and shortcuts" idea, and the name: the gone streets are literally ghost roads.

**Second lesson: invisible changes make guessing games.** Early funnels sometimes crawled (`73 → 35 → 27 → 22 → 19 …`). A closed street in a dense block is just driven around, so almost nobody notices it, and each probe ruled out only a couple of candidates.
- Fix: the generator measures each change's **shadow** (the share of corners whose courier would prove it) and rejects any below 30%.
- At most 1 one-way per day, since one-ways are subtle.
- After both fixes a perfect detective needs **2–4 couriers**, and the funnels collapse sharply (`49M → 6,384 → 2 → 1`).

### Fairness, checked by the game itself
- **Exact knowledge.** For any set of couriers, the solver lists every city that fits the rumour and the evidence. Possible cities can run to tens of millions, so it searches with pruning, and the search is verified against brute force.
- **Par = the inspector.** The inspector never sees the answer. It opens from the city centre and then always sends the courier that best splits the cities still possible. Dailies are generated until par is 3–4 (2–3 on gentle days). An inspector can enumerate thousands of cities in its head, so humans will usually need one courier more.
- **Every daily is solvable.** The inspector's couriers always pin the city down to exactly one.
- **The hint ladder** never solves for you:
  1. It points at the biggest surprise and says what kind of change could cause it.
  2. If your theory fits but marks are missing, it says the rest hasn't cast a shadow yet and names the corner whose courier would narrow things most.
  3. If your theory fits completely, it says how many other cities also fit, or that yours is the only one.

### Testing done
- **Engine.** 69 brute-force comparisons: every candidate city was enumerated and BFS-checked on 5×5, and the solver's counts, possible states and tunnel sets matched exactly every time. 80 soundness checks on 6×6 (the truth is always possible). Link round-trips work and junk links are rejected.
- **199 automated checks pass** in headless Chrome, driving the real UI by clicking SVG streets, corners and buttons. They cover:
  - 28 days of dailies: rumour counts match, the city stays connected, every change casts a shadow, generation is deterministic, the inspector's path pins the city, par is in range, and the slowest day generated in under 200 ms;
  - couriers: arming, duplicates refused, the 6-courier budget, the corner card, switching couriers, and the funnel;
  - marking caps, one-way cycling, tunnel rules, undo, and the hint ladder;
  - solving the daily through the UI: progress surviving a reload, the submit confirmation, the verdict, share-text format with no spoilers, the reveal halos, and no edits after submitting;
  - partial-credit grading;
  - practice difficulties and reloads;
  - the architect: checks, the inspector test, links → friend game with the same rumour and par, and a disconnected map flagged;
  - day rollover, theme, and help.
- **Screenshots checked** in light ("old map" parchment) and dark ("blueprint") at desktop width and on a 390 px phone.
- **Not yet playtested with a person.**

## What to watch for in playtests
1. **The concept's question:** does it feel like detective work or arithmetic? Watch whether people read the late/early rings ("something blocks the way to E6") or start adding up minutes.
2. **Is "surprise against your theory" understood?** The colouring changes as you mark, which is the core feedback loop, and it could confuse people at first.
3. **Do people find tunnels?** An early glow with no nearby gap should say "tunnel". Watch whether they spot the far end or need the hint.
4. **One-ways** are the subtlest change: late from one side, on time from the other. Are they fun or frustrating?
5. **Courier strategy.** Do players learn to send couriers *near* a suspected change, or keep probing from the centre?
6. **Par.** Is matching the inspector satisfying or demoralising? Show "par + 1" as par if it's too strict.

## Known limits / next steps
- **6×6 only for dailies** (5×5 in Easy). The generator and solver work for any size, but 7×7 needs a solver budget check.
- **No crowd features yet:** "you used fewer couriers than 72% of players" and "how many detectives found my tunnel" need a small server. The friend link is the serverless version.
- **The share moment is better than feared** (the funnel plus tiles), but it still isn't an image. A tiny spoiler-free "courier map" picture could follow.
- **First-pass art:** inline SVG with simple block decorations and emoji glyphs.

---

## Original concept notes

### The game
A city with a hidden road network. You send a few test vehicles between buildings and watch what happens, then draw the roads you think exist. Architects (other players) hide tunnels, one-way streets and shortcuts in seeded maps for detectives to find.

### Core loop
Daily city → spend up to 5 probes → draw your network → score on accuracy against the probes used. *(Prototype: old map + hidden changes; 6 couriers; score = changes found + couriers vs par.)*

### Why it could hook
- GeoGuessr's pleasure of **inference from evidence**, without guessing locations.
- Mastermind and Battleship logic: easy to learn, deep to optimise.
- A continuous score ("94% reconstructed, 3 probes") suits a daily share. *(Prototype: tiles + couriers + funnel.)*

### 1 / 10 / 1,000
- **1:** a generated daily city. It works alone. ✅ *prototype*
- **10:** compare probe strategies. ✅ *share text + friend links*
- **1,000:** architect submissions become daily cities, and "how many detectives found my tunnel" makes a leaderboard. *(Make a city is the seed of this.)*

### Hard problems
- **Information tuning is everything.** If you see a vehicle's whole path, the roads are trivial. If you see too little, it's guesswork. ✅ *Measured: travel times to every corner are still too little for a whole network, but plenty for 3–5 hidden changes.*
- **Weak visual or share moment.** A road map isn't exciting to post. ⚠️ *Partly fixed with the funnel line.*
- The architect role contributes little at small scale. *(Make a city exists, and it shows how many corners would notice each change.)*
