# Toaster Tanks — backup notes and remake plan

- **Live URL:** https://www.therapytoaster.com/toaster-tanks
- **ARTcade cabinet:** https://www.therapytoaster.com/arcade (iframe of the page above)
- **Backup path:** `/workspace/game-backups/toaster-tanks/`
- **Captured:** Saturday, Nov 14, 2026, 11:37 PM America/New_York
- **How to play locally:** from this folder, run `python3 -m http.server` and open `http://127.0.0.1:8000/`.

## Where it lives

The game is **not** a Grok App Builder / grok.me app. It is a first-party game hosted on Coty's Squarespace site.

- Canonical page: https://www.therapytoaster.com/toaster-tanks
- Host: Squarespace (page source includes `<!-- This is Squarespace. -->` and site id `echidna-plums-mc8k`).
- Implementation: one Squarespace **Code Block** (`#block-yui_3_17_2_1_1792208928048_441`) with inline CSS, HTML, and a single IIFE script. There is no iframe to another game host, and no separate `.js` / `.css` file on the live site.
- The only baked-in asset is a JPEG battlefield backdrop, inlined as a CSS `data:` URI. Comment in the CSS: *“v3 (brighter): @FatCoty battlefield backdrop — glitched gold/red duotone collage built from Coty's own X posts (@FatCoty). Background only; game code unchanged.”*
- ARTcade at https://www.therapytoaster.com/arcade treats it as an owned cabinet: `data-k="tanks"` `data-src="/toaster-tanks"` `data-own="1"`. Picking the machine loads `/toaster-tanks` in the cabinet iframe. Blurb: “2-player artillery. Toasty vs Crusty.”

**GitHub (TherapyToaster):** the game is **not** in `tt-live` (the `arcade/` folder only has ARTcade intro video, CSS, and play-counter scripts) and is not in the other repos checked (`toaster-site-template`, `feed-fat-coty`, `fat-coty-final-bite`, `cybertruck-then-mars`, `X-Unfollow-Watch`). There is no `toaster-tanks` repo yet.

**X (@TherapyToaster):** read-only `x` namespace searches of the full archive, including `from:TherapyToaster` queries for “Toaster Tanks”, toaster-tanks, artillery, Pocket Tanks, and Crusty, plus a `from:FatCoty` tanks/artillery search, returned **no posts about this game**. A global “Toaster Tanks” search only hit unrelated tweets.

**Grok Library:** no public grok.me / grok.com App Builder URL turned up in web search, and the live build has none of the Grok app shell used by Feed Fat Coty, Final Bite, or Cybertruck then Mars. This run did not re-open a signed-in Grok Library session. The editable original we could find is the Squarespace code block itself.

## Capture status

- Split, playable copy: `index.html`, `css/game.css`, `js/game.js`, `assets/battlefield-backdrop.jpg` (1600×900 JPEG, extracted from the data URI).
- Exact live paste: `original/squarespace-code-block.html`.
- Beautified script for reading only: `js/game.pretty.js`. Gameplay uses the original `js/game.js`.
- **No source maps.** The live game is one inline script with no `sourceMappingURL` and no external bundles.
- **No audio files** and no Web Audio / `Audio` usage in the script. The game is silent.
- **Local test:** served with `python3 -m http.server` on port 18901. `index.html`, CSS, JS, and the backdrop all returned HTTP 200. Headless Chrome loaded the page, set `data-ready="1"`, painted the canvas (tanks, terrain, wind, HUD), and showed “Toasty's turn” with both HP at 100. Screenshot: `original/local-test-1280.png`. No game console/page errors (only Chrome DBus noise from the headless environment).

## File list

| File | Size | Bytes |
|---|---:|---:|
| `README.md` | 457 B | 457 |
| `assets/battlefield-backdrop.jpg` | 132.4 KiB | 135,592 |
| `css/game.css` | 4.6 KiB | 4,691 |
| `index.html` | 2.6 KiB | 2,682 |
| `js/game.js` | 9.7 KiB | 9,950 |
| `js/game.pretty.js` | 16.9 KiB | 17,274 |
| `original/SOURCE.txt` | 1.8 KiB | 1,836 |
| `original/local-test-1280.png` | 556.7 KiB | 570,111 |
| `original/squarespace-code-block.html` | 192.4 KiB | 197,058 |
| **Total (9 files)** | **0.92 MiB** | **939,651** |

## Code read

**Engine / tech.** Vanilla JavaScript and Canvas 2D. No library, no framework, no sprites. One IIFE attaches to `#toaster-tanks`. The loop is `requestAnimationFrame(tick)`: optional hold-to-move, step projectiles while `mode === 'fly'`, settle tanks, fade explosions, end the turn when shots and blasts are done, then `draw()`. Logical field is 960×540, scaled to the canvas with `devicePixelRatio`.

**Controls.** Hot-seat, two players on one keyboard/screen. Names default to Toasty and Crusty and are editable. During `aim`:

- ← / → change angle (0° is right, 180° is left)
- ↑ / ↓ change power (5–100)
- A / D move (fuel starts at 60 per turn; each step costs 2 and cannot climb more than 8 px)
- Space fires
- 1–6 select weapons
- On-screen sliders, Move buttons (pointer hold), FIRE, and New Game
- The root must be focused first (“Click the game first to use keys”), which is easy to miss inside the ARTcade iframe

There is no drag-to-aim on the canvas, no virtual joystick, and no gamepad support. Touch can use the sliders and buttons.

**Mechanics.** Pocket Tanks–style **turn-based artillery**, 10 rounds (20 shots) or until someone reaches 0 HP. Wind is rolled each turn from −10 to +10 and pushes projectiles (`vx += wind * 0.002`). Gravity is `0.15`. Winner is first to KO, else higher score (damage dealt), else remaining HP; mutual KO or a true tie is a draw.

Destructible 1D height-field terrain is generated from four random sine waves, drawn as a brown gradient with a gold ridgeline. Craters remove dirt; Dirt Loaf *adds* a mound. Tanks fall when the ground is dug out from under them and take fall damage if the drop is more than 30 px. Trails of the current and previous shot stay on screen.

**Weapons** (radius `r`, damage `d`):

1. **Toast** — basic shell, r 28 / d 35
2. **Burnt Toast** — bigger blast, r 55 / d 50
3. **Crumbs** — three-way spread (±6°), r 20 / d 20
4. **Butter Roller** — lands, then rolls along the surface up to 220 px and explodes on a tank, a steep face, or end of roll
5. **Jam Bomb** — explodes, then pops six smaller red submunitions (r 16 / d 9)
6. **Dirt Loaf** — builds terrain, d 0 (no HP damage)

There are **no enemy units** besides the other tank, and **no CPU opponent**. No distinct named levels — each New Game rolls a new random hill.

**Art style.** Toasty gold `#c5a834` vs Crusty red `#b00000`, dark `#05070d` chrome, scanline overlay, and the glitched FatCoty collage around the frame. Tanks are simple canvas shapes (barrel, cap, rectangle, HP pip), not toaster sprites. The collage is CSS around the UI only; the playfield sky is a plain dark blue-black gradient, so the “battlefield” art never appears behind the tanks.

**Sound.** None.

**Broken or unfinished.**

- Silent. No hits, no fire, no toaster ding.
- Tanks do not look like toasters, despite the title.
- Backdrop art is unused in the playfield.
- No single-player / CPU, so you need a second person at the same keyboard.
- Butter Roller that rolls off the left or right edge dies with **no explosion**.
- Projectiles that leave the sides are “Out of bounds!” and also leave no crater.
- Keyboard focus is easy to lose in the ARTcade iframe.
- On shorter viewports the weapon row and help text sit below the fold (the 1280×900 test shot needed a scroll to see all six weapons).
- `root.dataset` is written every sync (`terrain`, `hp1`, `hp2`, `mode`, …) — leftover debug hooks, not a bug.
- Self-hits deal damage but do not add score (reasonable); there is no friendly-fire toggle or undo.
- The page credits [Pocket Tanks](https://www.blitwise.com/pocket-tanks). That homage should stay; the remake should keep being an original toaster-themed tribute, not a copy of Blitwise assets.

The current build is complete enough to play a full 10-round duel and already has a distinct Toasty-vs-Crusty identity. It reads like a tight v1, not an abandoned prototype.

## Remake plan

**Keep** the original vision: a short, spicy, two-player artillery duel — Toasty (gold) vs Crusty (red), toast-themed weapons, wind and fuel, destructible (and buildable) dirt, fall damage, a 10-round match, and the yellow/red glitch look plus the FatCoty collage energy. Keep the Pocket Tanks credit. Keep hot-seat names. Do not turn it into a different genre.

**Top three upgrades**

1. **Art and sound pass.** Draw the tanks as toasters (or Coty-made sprites) in the gold/red palette. Put a version of the battlefield collage (or a painted bakery/toaster-lot sky) *inside* the playfield, not only around the frame. Add a small Web Audio kit: fire, travel, impact, dirt thud, and a toaster ding on KO / game over. This is the change that makes “Toaster Tanks” look and sound like the name.
2. **Solo play and cabinet controls.** Add a CPU opponent with at least two difficulties (and maybe a “Crusty plays dirty” personality). Let players drag on the canvas to set angle and power, and fix focus so keys work inside the ARTcade iframe. Make the HUD and weapon row fit a phone and a 16:9 cabinet without scrolling.
3. **More toaster toys, same tight duel.** A few more weapons in the same joke family, two or three named maps (for example Bakery, Toaster Lot, Crumb Street) instead of only random hills, and a short best-of series with one-line Toasty/Crusty banter. Optional local score / win streak in `localStorage`. Do not bloat it into a campaign unless Coty asks for that later.

**Rough scope.** Treat this backup as the frozen original. Rewrite in readable vanilla canvas (same 960×540 model, same weapon feel) rather than patching the 10 KB IIFE in place. Leave the live Squarespace page untouched until Coty wants the remake swapped in.

- Milestone 1 — playable remake that matches current rules, plus readable source in a private repo: a couple of focused days.
- Milestone 2 — art/sound pass + CPU + drag-to-aim / mobile HUD: the main remake slice, about a week of focused work if art is drawn or generated up front.
- Milestone 3 — named maps, a few new weapons, best-of flavor: a shorter follow-on.

Nothing in this backup was pushed to GitHub, and the live Squarespace site was not modified.
