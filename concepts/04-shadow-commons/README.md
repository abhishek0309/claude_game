# 04 · Shadow Commons
> "Create a picture without being allowed to draw."

**Tags:** collaborative art · geometry · experimentation · **Verdict: Pursue (#3), daily silhouette first** · **Status: playable prototype (v5: hidden shadow with one look, fixed lamp, cut-outs slide only across and front to back) →** open [index.html](index.html) in a browser

## The prototype (built 2026-11-27, 3D since 2026-11-28, v4 and v5 on 2026-11-29)

A single HTML file with no server and no install. It loads Three.js (r128) from a CDN for the 3D stage. **It now needs WebGL.** The old flat, straight-on wall view gave the game away, so without 3D the page says so instead of falling back.

It builds the solo **Daily Silhouette**. The multiplayer Commons needs a server, so it waits. Day 1 is 27 Nov 2026, the day changes at local midnight, and there are five targets.

**The pitch in one line:** *A lamp hangs in front of a paper screen. Arrange cardboard cut-outs between them so their shadows make today's silhouette, without seeing those shadows.*

### How it plays (v5)
1. Tap a cut-out in **your kit**. It hangs on stage from a thread, a little in front of the screen.
   - **Threads never stretch.** Every cut-out hangs at a fixed height, the designer's height for that piece; spares hang a little below the lamp.
   - Cut-outs come in **three sizes**: Little (0.6×), regular and Big (1.5×).
2. **Drag the cut-out** to slide it across the stage: side to side, and toward or away from the wall. It stays under your finger, like moving a piece on a board. It never goes up or down.
   - Scrolling on it, pinching, the **Toward lamp / Toward wall** buttons and ↑/↓ (or W/S) also slide it front to back; ←/→ slide it across.
   - Because the height is fixed, sliding toward the lamp makes the shadow bigger and blurrier *and* moves it away from the lamp's level. Size and position have to be judged together.
   - The toolbar says only where it hangs ("hangs 60 cm from the wall"; the lamp is 3 m out).
3. **The ⟳ knob** above the selected cut-out turns it; ⟲ ⟳ ⇋ turn in 15° steps and flip.
4. **The lamp is fixed** for each target. Dragging the bulb just looks around.
5. **Your shadow is hidden.** The screen shows only the target's dashed outline. There's no live score, no snapping, no hints and no "show gaps": each of those told you how close you were.
6. **👁 Show shadow: one look, once.** It lights the shadow for 5 seconds (fade up, hold, fade down) with a countdown in the stage badge. You can't touch the cut-outs while it shows, but you can walk the camera around. It can't be used again on that target, even after a reload or Reset.
7. **The curtain call ends the show.** It takes two taps ("Sure? Tap again"). It reveals your shadow and your score, shows it next to the target, notes any "creative choice ✨" and gives a share text with a 9×9 mosaic and 🙈 no look / 👁 one look. After that the stage is locked with your shadow on the wall.
   - **Today's shadow** is final: a new one tomorrow.
   - **Practice** targets and friends' challenges have **↺ Try again**, which clears the stage and gives the look back.
8. **Camera.** Drag empty space to walk around, scroll there to zoom, and **⌖ Reset view** puts you back. The camera never comes within **20° of square-on** to the screen, sideways or vertically. Dragging across the middle swings you to the other side. A straight-on view lines the cut-outs up against the outline almost like the lamp does.

**Why (v5 feedback).** The playtester felt a fixed lamp, no near-front camera angles and a hidden shadow would stop it from feeling like easy mode. v4 had already removed the on-stage guides (arrows, light ray, cone, beam, floor ruler, lamp label) and Lamp's view.

**First play.** The help screen (shown once to everyone, including v4 players) keeps the side-view diagram: near the wall casts small and sharp, near the lamp casts big and blurry. That's the rule, not a hint. A 3-step coach then covers place, drag across the stage, and "your shadow is hidden; one 5-second look; a curtain call reveals all".

The scoring model (only seen at the curtain call):
- **Stars:** ★ 70% · ★★ 85% · ★★★ 93%.
- **Score:** a soft pixel overlap (intersection over union), so a blurry edge counts partially.
- **Calibration:** every piece 5 units off (0.5% of the wall) scores about 85–91%; one piece missing about 80–86%. Without snapping or a live score, ★★★ now needs real precision. Watch whether that's too harsh (see playtests).

### The look
- **One warm lamp in a dark theatre**, lit in linear space with filmic (ACES) tone mapping; a dim, cool house light keeps the darks from going pure black.
- **Kraft cardboard cut-outs** with pale cut edges, each on a thread up into the flies. Cut-outs nearer the lamp are lit brighter, which is a natural depth cue.
- **A folded velvet back curtain**, a walnut frame with a gilt bead, glossy stage boards and a soft contact shadow under the screen.
- **A bare bulb** in a brass socket on a fabric cord, with a halo and haze.
- **The paper screen** dims as cos θ / r² away from the lamp. Shadows are a cool, deep ink.
- **The page** uses a velvet, brass and kraft palette with Fraunces headings, in light and dark mode. The stage badge reads "Shadow hidden · 1 look left", then counts down during the look, then shows the score after the curtain call.

### The five targets
Each target is built from that day's kit, at that target's fixed lamp and with every piece at its thread height, so 100% is always reachable. A test checks all five.

| Day | Target | Level | Kit | What it teaches |
|---|---|---|---|---|
| 1 | ⛵ Sailboat | Easy | Big Hull, Stick, Big Sail, Sail, Little Ball | **Two sails, two sizes.** The sun is only a Little Ball, so it must hang near the lamp, and it comes out fuzzy |
| 2 | 🫖 Teapot | Medium | Big Egg, Dome, Pebble, Spike, Crescent, Plank, Little Ball | A **Big Egg makes a crisp body**; a Little Ball near the lamp is a **fuzzy puff of steam** |
| 3 | 🐈‍⬛ Cat & Moon | Medium | Big Plank, Big Dome, Ball, 2 Little Triangles, Crescent, Pebble | A pebble close to the lamp makes a **glowing, blurry moon** |
| 4 | 🚀 Rocket | Easy | Big Plank, Spike, 2 Sails, Tooth | An upside-down tooth near the lamp makes a **fuzzy flame** |
| 5 | 🕌 Taj Mahal | Hard | Big Plank, Big Block, Dome, Little Tooth, 2 Sticks, plus spares: Spike and **Little Block** | The Little Block is a **size decoy** |

### Studio: the 10-player seed without a server
**Studio** gives you all 13 shapes in all three sizes (up to 10 pieces), no target, and your **shadow stays visible** while you design. You also set each thread's length with **⤒ ⤓** (or Page Up / Page Down). Name it and press **Challenge a friend** for a link like `index.html#s=…`. Your friend gets your pieces on your thread lengths, with your lamp position, and their shadow hidden. **Save image** downloads a PNG of your shadow.

### Engine notes
- **The 3D scene is the real geometry.** The wall is the plane z = 0 and the lamp hangs 900 units in front of it. A cut-out at depth *d* (0–64 on a 100 scale) floats at z = 9·d. Projecting from the bulb through it lands exactly on the engine's shadow, *k = 100 / (100 − d)*. The screen texture is drawn with the shadows scaled by a visibility factor: 0 while hidden, 1 during the look and after the curtain call.
- **Fixed heights.** `kitOf()` gives each kit piece `hy`, the solution piece's height in wall units (spares: lamp height + 120). On load every piece's `y` is forced to its `hy` and the lamp to the target's, so old saves or edits can't break the rules.
- **Sliding.** A drag solves the pointer's screen movement against how one unit of x and one unit of depth look on screen at the cut-out (a 2×2 solve each move), so the cut-out tracks the pointer within a pixel or so.
- **Switches** in the code: `PEEK_MS = 5000`, `HINTS_ON = false`, `SNAP_ON = false`, `LAMPVIEW = false`, `SHADOW_DRAG = false`. The hint, snapping and Lamp's view code is still there behind them.
- **Locking.** While the look is showing or after the curtain call, every editing path (drag, wheel, pinch, keys, toolbar, kit, undo/redo, Reset) refuses with a short message; the camera still moves. Tapping the wall no longer finds hidden shadows.
- **Camera limits.** Yaw 20°–60° either side of straight-on and pitch 20°–54°. A square (phone) stage pulls the camera back up to 25% so the lamp stays in frame.
- **Saves.** Stored under `st5:`, `fin5:` and `peek5:`, plus `coach5` and `seenHelp5`. v4 progress is ignored.

### Testing done
- **80 automated checks pass** in headless Chrome (WebGL via the software renderer), at desktop size and again at 390 px phone width, driving the real UI with pointer, wheel and key events. They cover:
  - every target reaching 100% with the lamp fixed and every piece at its own height;
  - **nothing gives away how close you are**: no %, stars, hint, gaps or best buttons while playing; a fully solved shadow leaves the screen lit; no snapping;
  - **sliding**: a drag moves the cut-out across or front to back, keeps its height, and keeps it under the pointer; scroll, buttons and keys move only front to back or across; Page Up does nothing in a show;
  - **the lamp can't be dragged**; the camera never gets within 20° of square-on (yaw or pitch) and swings sides instead;
  - tapping the wall where a hidden shadow falls doesn't find its cut-out;
  - **the one look**: disabled until a piece is on stage, shows the shadow, blocks every kind of edit, ends after 5 s, stays spent after leaving, reloading or Reset;
  - **the curtain call**: two taps, the reveal, share text (with 🙈/👁), the locked stage, the final result surviving a reload, no Try again on the daily, and Try again on practice;
  - sizes, the 3-step coach, and studio (live shadow, thread length, sizes, limits, challenge codes).
- **Separately checked:**
  - the **no-WebGL page** shows its message with no errors;
  - a **challenge link** end to end (fixed heights, hidden shadow, solves to 100%);
  - a **first visit**: help, coach, the curtain call's two taps (and the "Sure?" timing out), and the curtains closing and reopening.
- **Screenshots checked:** 1280 px desktop (dark and light mode, during the look, the locked stage, the result, the coach, the studio, both camera extremes) and 390 px phone.
- I haven't playtested it with a person yet.

## What to watch for in playtests
1. **Is it fun blind?** Can people place cut-outs from the 3D view alone, or does it become guessing? Is one 5-second look the right amount (try 3 s, or two looks)?
2. **Fixed heights:** do people understand that sliding toward the lamp also moves the shadow away from the lamp's level? Does it feel like a puzzle or a fight?
3. **Scores without feedback:** are typical first-try scores in a satisfying range, or does everyone land under ★? If too harsh, consider a gentler star scale for blind play.
4. **The 20° camera limit:** does anyone feel boxed in, or notice the swing across the middle?
5. **Do sizes add choices?** Does the Taj's Little Block decoy catch anyone?
6. **Studio:** do people make things and send them? That's the hook for the 10-player stage.

## Known limits / next steps
- **No Commons yet.** The shared multiplayer stage needs a real-time server, cooldowns and some protection against griefing.
- **Rarity** ("your arrangement was unlike 97% of solutions") needs a server.
- **Five targets.** "All shadows" shows all five, including future days, so they can be playtested now.
- **Needs internet the first time** to load Three.js, and now needs WebGL to play at all. Bundling the library would make it fully offline.
- **Clearing site data refills the look** (it's stored in the browser). Fine for a solo daily; a shared leaderboard would need a server-side record.
- **On phones the 3D view is small** (about 370 px square). The toolbar buttons are the comfortable controls there.
- **Two lamps** would make a good hard-day twist: the darkest shadow is where *both* lamps are blocked.

---


## Original concept notes

### The game
You can't paint. You place shapes and move lights, and the canvas shows only the **shadows**. A triangle near a lamp makes a
mountain, and a circle far away makes a moon. The game has two modes:
- **Daily Silhouette (solo):** everyone gets the same target shadow (a tiger, a teapot, the Taj Mahal) and the same set of pieces. ✅ *prototype*
- **The Commons (multiplayer):** a persistent shared stage where everyone nudges lights and objects into one huge shadow artwork.

### Why it could hook
- **Wplace's collective canvas**, but indirect: one light moved by a stranger can transform a masterpiece. That's drama.
- **The daily target** is Wordle-shaped: score by overlap %, fewest pieces and fewest moves.
- **The result is an image.** It shares itself. ✅ *emoji mosaic and Save image*
- **Rarity:** "Your arrangement was unlike 97% of solutions" (rare approaches score more, as in Krillion).

### 1 / 10 / 1,000
- **1:** the daily silhouette puzzle. ✅ *prototype*
- **10:** a gallery of other people's solutions to the same target. *(Prototype: Studio challenge links.)*
- **1,000:** the Commons, with factions, a cooldown on moves (as in Wplace) and timelapses.

### Hard problems
- Shadow projection is cheap, and matching a target needs a pixel-overlap score, which is also cheap. ✅
- **The Commons needs a real-time server** and protection against griefing. Options: zones, light ownership, cooldowns.
