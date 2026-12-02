# Game Concepts — Exploration

Ten experimental browser-game concepts (from a ChatGPT brainstorm, 2026-11-27), each in its own folder.
Goal: find the ones that are **viable** and **strategic/creative enough to hook people** the way these do:
[Krillion](https://krillion.io/) · [Wplace](https://wplace.live/) · [GeoGuessr](https://www.geoguessr.com/) · Wordle · The Password Game.

## What actually hooks people in those games

| Ingredient | Who does it | What it means for us |
|---|---|---|
| **Understood in 10 seconds** | Wordle, GeoGuessr ("where is this?") | If the pitch needs a paragraph, it fails. |
| **Same challenge for everyone, once a day** | Wordle, Krillion, GeoGuessr Daily | Creates conversation and scarcity. |
| **A score that measures *how well*, not just win/lose** | GeoGuessr (distance), Wordle (guesses), Krillion (rarity) | Players can improve and compare. |
| **The crowd is part of the game** | Krillion (rarer answers score more), Wplace (shared canvas) | Other players change your score or your world. |
| **A spoiler-free thing to share** | Wordle grid, Wplace screenshots | Free distribution. |
| **Surprise and escalation** | Password Game | The rules themselves become the joke. |
| **Scarcity** | Wordle (1/day), Wplace (pixel cooldown) | Leaves people wanting more. |

**The 1 / 10 / 1,000 test** (kept from the brainstorm): every concept must be fun for **1 player** alone,
get richer with **10**, and transform at **1,000**. Stage 1 is the real test, because the first visitors arrive to an empty game.

## First-pass verdicts

**Independent?** means the game can be built and played with **no other players and no server**. Daily puzzles that are generated or hand-made qualify.
Games that need strangers, inherited content or a live crowd don't, so they wait until there's an audience.

| # | Concept | Independent? | Clear in 10s | Fun solo | Share moment | Build effort | Verdict |
|---|---|---|---|---|---|---|---|
| 01 | [Tiny Loopholes](01-tiny-loopholes/) | ✅ **Yes**: hand-made kingdoms. Player amendments come later | ✅ | ✅ | ✅ rare loophole | Medium-high | **Pursue — #1** · 🎮 [prototype](01-tiny-loopholes/index.html) |
| 02 | [Ghost Roads](02-ghost-roads/) | ✅ **Yes**: generated daily city, plus friend links from "Make a city" | ⚠️ → ✅ (pivoted: old map + hidden changes) | ✅ | ⚠️ funnel line | Low → Medium | Maybe — 🎮 [prototype](02-ghost-roads/index.html) |
| 03 | [Forecast Fever](03-forecast-fever/) | ❌ No: needs a crowd. The solo "steer the economy" variant would be independent | ❌ | ❌ | ⚠️ | High | Park (salvage ideas inside) |
| 04 | [Shadow Commons](04-shadow-commons/) | ✅ **Yes** for the daily silhouette. ❌ No for the shared Commons | ✅ | ✅ daily silhouette | ✅ image | Medium | **Pursue — #3** · 🎮 [prototype](04-shadow-commons/index.html) |
| 05 | [One-Bit Rescue](05-one-bit-rescue/) | ❌ No: needs a partner or a library of earlier signals | ✅ | ❌ needs a partner | ✅ failed rescues | Low-medium | Maybe — async twist |
| 06 | [Fix One, Break One](06-fix-one-break-one/) | ❌ No: inherits another player's machine | ⚠️ | ⚠️ | ⚠️ | Medium | Merge into #01 |
| 07 | [Hand-Me-Down](07-hand-me-down/) | ❌ No: inherits another player's machine | ✅ | ⚠️ | ✅ time-lapse | Very high | Park (or rebuild without physics) |
| 08 | [Word Migration](08-word-migration/) | ❌ No: every link is a stranger | ✅ | ❌ | ✅ meaning tree | Low + moderation | Maybe |
| 09 | [Minute Zero](09-minute-zero/) | ❌ No: the crowd and a server are the point. Practice mode is a different game | ✅ | ⚠️ practice mode | ✅ replay clip | Medium-high + server | **Pursue — #4** (second wave) |
| 10 | [Undo History](10-undo-history/) | ✅ **Yes**: generated daily cases. Player-made cases come later | ✅ | ✅ | ✅ clue path + funnel | Medium-high | **Pursue — #2** · 🎮 [prototype](10-undo-history/index.html) |

These are judgment calls made before any playtesting. A prototype outranks this table.

## Build order: independent concepts first

Four concepts are independent: **01, 10, 04 (daily silhouette) and 02.** They need only a browser, a date-seeded generator and a solver, so each can be built, played and judged alone.

| Order | Concept | Why this position |
|---|---|---|
| 1 | 01 Tiny Loopholes ✅ prototype built | Strongest hook (feeling clever), and the rule engine is reusable for 06 later |
| 2 | 10 Undo History ✅ prototype built | Same engine style (deterministic simulation plus a solver), and it can't be copied from other daily games |
| 3 | 04 Shadow Commons (daily silhouette) ✅ prototype built | Different feel (visual, not logic), and the result is an image that shares itself |
| 4 | 02 Ghost Roads ✅ prototype built | The solver showed that drawing a whole hidden network from travel times is guesswork (6–9 probes needed), so it pivoted to "old map + 3–5 hidden changes" |

The dependent concepts (03, 05, 06, 07, 08, 09) wait until one independent game has players. Several of them become add-ons to an independent game once it does:
06 becomes the amendment step in 01, 09's replay idea needs an audience, and 05's async signals need a library.

## Next step

Don't brainstorm more themes. Build **tiny single-file HTML prototypes of the solo core**, with no server, in the order above.
Play each one, then keep or kill it. Each folder's "Smallest playable test" section says what to build and which question it must answer.
