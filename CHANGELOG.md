# Changelog

## 0.6 — 2026-08-30

**Visual identity**
- The whole shell is rebuilt from the game's own materials: walnut ground,
  carved-stone panels with skull corners, brass lettering, parchment for
  anything you read.
- Type is now Cinzel for display and Alegreya for body — the voice of the
  painted name banners. No sans anywhere.
- Title screen: the mountain map blurred back into atmosphere, the carved
  logo plate with a slow brass shimmer, and a stone-plate menu.
- Deck picker, match HUD, results, coach and toasts all re-skinned; the
  results screen gained a portrait, brass rules and a stat grid.
- Roster slots show each unit's painting in a stone frame.

**Fixed**
- `border-image` on live panels hung Chrome's compositor during screen
  capture. Replaced with a stone fill plus corner ornaments — same look, a
  fraction of the cost.
- `background-attachment: fixed` forced a full-page repaint on every board
  update; removed.
- Secondary text lightened to pass 4.5:1 on stone (was 4.39:1).

## 0.5 — 2026-08-29

**Rules**
- Shield is capped at 10. Leader abilities still fire; overflow is wasted.
- `range` is a real attack ray again. Inside move distance you **lunge** (a kill
  takes the square); beyond it you **volley** — damage only, the attacker never
  moves. Volleys deal ATK − 1, because risking nothing should cost something.
- **Lob It** now arcs over a blocker of either side, as its card always claimed.
- WAAAGH! triggers at 3 units instead of 4, and buffs every unit, not just Smalls.
- Board returned to 4×16 to match the new painting.

**Content**
- 12 designs per army, up from 8 — every army now owns both reach and speed.
- Two tank designs per army, so no card appears more than 3 times in a deck.
- Army win rates measured at 46 / 47 / 48 / 50% across 240 games.

**New**
- Guided tutorial — a real match with a coach and an allowed-action leash.
- How to Play reference, built from the actual card and Leader art.
- Sound and an ambient bed, with volume settings that persist.
- Save and resume; the title screen offers Continue.
- Settings: volumes, reduce motion, abandon match, reset save data.
- Record screen: per-army stats, streaks, 12 achievements, army unlock ladder.
- Deck editor with engine-enforced legality; the AI always plays the stock list.
- Eight puzzles, each teaching one idea. All verified solvable by brute force.
- A daily challenge: one seeded matchup per UTC day.
- Damage numbers, screen shake, death bursts, and a proper results screen.

**Fixed**
- Clicking your Leader on the board did nothing — leaders are not in `state.units`.
- Only half of each 2-wide Leader destination lit up.
- `MAX_UNITS` was a dead constant; the real cap was a hardcoded array.
- The AI's turn could stall with no way to recover.
- Leaving a match left stale click handlers attached to the shell.
