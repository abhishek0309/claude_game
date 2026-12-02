# 01 · Tiny Loopholes
> "The rules are clear. Your job is to find a way around them."

**Tags:** logic · creativity · adversarial strategy · **Verdict: Pursue (#1)** · **Status: playable prototype →** open [index.html](index.html) in a browser

## The prototype (built 2026-11-27)

A single HTML file with no server and no install. Three hand-made kingdoms rotate daily (Day 1 = 27 Nov 2026, changing at local midnight). All three can be opened from the tabs.

| Day | Kingdom | Mission | Laws | Loopholes (par) |
|---|---|---|---|---|
| 1 · Easy | The Apple Embargo | Apple → Castle | 3 | 3: Ferry (4), Basket (5), Blue paint (5) |
| 2 · Medium | Bijou's Birthday | Goat → Castle | 5 | 4: Cake + Moat (4), Cloak (5), Cake (6), Crate + Moat (6) |
| 3 · Hard | The Blue Court | Red apple → Castle | 4 | 4: Tunnel + Jar (5), Basket + Jar (7), Basket + Paint + Tunnel (8), Jar (8) |

**How a turn works:** tap a thing → choose an action (move, put/give/load/dress, take, paint, launch). Each action costs one pip.
After every action the guards check every law against what they can **see**. Break one and you're BUSTED (undo or start over).
Finish the mission legally and the game names the loophole you found and adds it to your collection for that kingdom.

### Mechanics in one paragraph
Places are joined by routes (bridge, ferry, gate, moat, tunnel), and each route allows certain movers: walkers, wheels or boats.
Things have a colour and tags (animal, food, container, person…). Holders carry things, and some holders **hide** what's inside them.
Laws come from 5 templates: *No X may cross the R* · *No X allowed in P* (or *Only colour things…*) · *Every cart must carry a passenger* · *R may be crossed only N times* · *No painting / launching in P*.
Guards only see visible things, and they judge by looks: a cloak looks like a person, and a cake is "dessert", not a container.

### What makes it more than a puzzle
- **The royal lawyers (solver).** A breadth-first search over every plan within the action budget, about 40k–110k states in under 0.2 s.
  It groups winning plans into **loophole families** by which tricks they use. A trick is an object or route that dodges a law (basket, cloak, ferry, tunnel…).
  A trick set counts as a separate loophole only if no smaller set wins in as few actions. The game uses this to show "2 / 4 found" with locked slots, par and hints.
- **Padding doesn't fool it.** Your winning plan is stripped of unnecessary actions before it's classified, so painting the goat for fun doesn't create a "new" loophole.
- **Amendments.** After finding a loophole, write a new law from the templates. The lawyers re-check every plan and rule:
  *Accepted* (closes some, leaves some open), *Pointless* (closes nothing), or *Rejected* (impossible, or already broken at dawn).
  Then **enact it and play the amended kingdom**. This is the "constitution grows" loop from the pitch, playable solo.
- **Guard's-eye view** toggle: shows the kingdom as the guards see it (hidden things disappear).
- **Share text:** `Tiny Loopholes · Day 2 "Bijou's Birthday" / ⚖️ 2/4 loopholes 🟩⬜🟩⬜ / 🎯 best 5 actions (par 4) · 🚨 1 busted`.

### Surprises the solver found (the emergent moments we want)
- A **cloaked goat counts as the cart's passenger**, because the cloak "looks like a person". But the same cloak gets you **busted on the Moat** ("No people may cross the Moat").
- **Painting is banned in the Village, but the paint isn't.** Carry the bucket out and paint in the Orchard.
- You can **catapult Mira**, the person, into the castle. It's legal.
- In early drafts the solver catapulted a whole **cart**, and loaded a cart onto a boat. Fixed by making carts too big to lift, but this is exactly the kind of thing the solver catches before players do.

### Testing done
- **27 automated checks pass** in headless Chrome, driving the real UI by clicking tokens and buttons:
  - getting busted (bridge, animal law, moat) and undoing
  - winning, and how the win is classified
  - padded plans still counting as the right loophole
  - amendments being accepted, rejected or enacted, and repeal
  - all kingdoms loading, with every loophole named
- **Screenshots checked** at 1440×900 and at phone width (390 px).
- I haven't playtested it with a person yet. That's the next step.

## What to watch for in playtests
1. **Do people find loopholes we didn't name?** Each family has a hand-written name. Unnamed ones show their trick list.
2. **Is "BUSTED" fun or frustrating?** It should feel like "ooh, nearly". Watch whether people undo and keep trying, or quit.
3. **Do people come back for the 2nd, 3rd and 4th loophole** once they've beaten the mission? That's the replay hook.
4. **Is the amendment workshop understood?** Does anyone try to write a law that closes everything except their favourite loophole?
5. **Readability:** do people read the laws before acting, or learn by getting busted? Either is fine, but it changes how the intro should work.

## Known limits / next steps
- **Only 3 kingdoms.** A real daily needs a content pipeline: hand-made kingdoms plus generated ones that the solver vets.
- **The Krillion-style rarity score** ("only 4% found this loophole") needs a small server to count everyone's finds. Not built.
- **Player amendments are per-browser.** Making them the community's next-day law needs a server and voting.
- **The art is a first pass:** inline SVG with a storybook look.
- **Possible mechanics:** escorts ("food must travel with a knight"), one-way routes, time of day, guards who patrol.

---

## Original concept notes

### The game
A tiny grid kingdom has a few laws ("No red objects may cross the bridge", "Every vehicle must carry a passenger",
"Animals may not enter buildings"). The mission seems to break them, such as "deliver a red apple to the castle". You have
a handful of actions and objects with properties. Put the apple in a blue box? Paint it? Use a conveyor instead of a vehicle?

### Core loop
1. Read today's laws and the mission (the same for everyone).
2. Plan within an action budget and run it. A deterministic rule engine says LEGAL or BUSTED.
3. Score: fewest actions, plus a **rarity bonus**.
4. Top solvers propose one **amendment** that closes a loophole. The kingdom's constitution grows absurd over a season.

### Why it could hook
- **The Password Game's escalation**, but the rules are written by players and keep changing.
- **Krillion's rarity scoring:** "Only 4% of players found your loophole" is a share line.
- **Wordle's rhythm:** one kingdom a day, with a spoiler-free share.
- Players feel clever. That's the strongest hook a puzzle can have.

### 1 / 10 / 1,000
- **1:** hand-authored kingdoms, each with several valid solutions. ✅ *prototype*
- **10:** compare solutions and discover loopholes you never saw.
- **1,000:** rarity scoring becomes meaningful, and amendments are voted in. The constitution is a community artifact.

### Notes
- This absorbs concept [06 Fix One, Break One](../06-fix-one-break-one/): the "solve it, then set the next challenge" loop is the amendment step.
