# The Crooked Cue: gameplay systems brief

This brief covers how the pool mode in Type Warriors plays: the physics, the shot controls, the rules, the opponents' AI, matches and money, the saved match, the rolling-ball look, and every gameplay fix made so far. It is written from the code as it stands after update 10.7. Each section explains how the system works, names the file and numbers that control it, and says what to check after changing it.

Code prefix `pz`; the save is `P.pz`, read only through `PZS()`. Source modules are in `type-warriors-source/` (the `96*_pz_*`, `97b*` files). The original design is in `POOL_PLAN.md`; the round-by-round history is in the 9.4-9.7, 9.9g, 10.1, 10.2b, 10.6 and 10.7 sections of `HANDOFF.md`.

---

## 1. Where everything lives

| What | Module | Main names |
|---|---|---|
| Players, cues, felts, ball sets, save, pay multipliers | `96a_pz_data.js` | `PZ_REG`, `PZ_ORDER`, `PZ_CUES`, `PZ_FELT`, `PZ_BALLS`, `PZS()`, `pzMult`, `pzMultS`, `PZ_CAP` |
| Physics (pure, no screen code) | `96b_pz_phys.js` | `PZ_PHY`, `PZ_TBL`, `pzpStrike`, `pzpStep`, `pzpRun`, `pzpRack`, `pzpCanPlace`, `pzRng` |
| 8-ball rules (pure) | `96c_pz_rules.js` | `pzrNew`, `pzrJudge`, `pzrTargets`, `pzrOn8`, `pzrSpot8`, `pzMatchNew`, `pzMatchRack` |
| Opponent AI (pure) | `96d_pz_ai.js` | `pzaThink`, `pzaCands`, `pzaKicks`, `pzaPlace`, `pzaBreak`, `pzaNoise` |
| Rolling-ball painter | `96e_pz_balls.js` (+ `96zb`, `97b5`-`97b9`, `97bf`) | `pzbRoll`, `pzbPaint`, `pzbSync`, `pzb3Reg` |
| Match flow (turns, shot, judging, money) | `96i_pz_game.js` | `pzStart`, `pzBeginTurn`, `pzStartStroke`, `pzContact`, `pzRollStep`, `pzJudgeShot`, `pzMatchEnd` |
| Drawing, stroke animation, lite mode | `96i2_pz_draw.js` | `pzFrame`, `pzStrokeStep` |
| Controls, HUD, taunts | `96i3_pz_input.js` | `pzBindMatch`, `pzFireHuman`, `pzSpinDraw` |
| Feel fixes from the playtest | `96x_pz_feel.js` | aim dead zone, real-pull check, run counter |
| Ball speed and the aim guide | `96ze_pz_feel96.js` | `pzFF`, `PZ_GUIDE`, `pzDrawGuide` |
| 8-ball fix, guide on wrong balls, group rings | `97b_pz_fix99.js` | wraps `pzrJudge`, `pzDrawGuide` |
| Orbit 8 venue | `97b1`-`97b4` (prefix `pzn`) | |
| The Gilded Hoard venue | `97bb`-`97be` (prefix `pzd`) | `PZD_CAP`, per-room stakes |
| Cue mastery | `96zj_pz_rack97.js` | `PZ_MAST`, `P.pz.mast` |

Later modules change earlier ones by wrapping them (`{const f0=fn;fn=function(){...}}`). When you read a function, check whether a later module wraps it.

---

## 2. The table

All physics uses **table pixels and seconds**. The playing area is **880 × 440 px**, measured from the cushion noses, with (0,0) at the top-left nose. That is a 2:1 table.

| Constant (`PZ_PHY`) | Value | Meaning |
|---|---|---|
| `W`, `H` | 880, 440 | playing area |
| `R` | 12 | ball radius (24 px balls) |
| `G` | 3390 | gravity in px/s² (9.81 m/s² at 346 px per metre). All friction is a fraction of this. |
| `CM` | 31 | corner pocket mouth: the cushion stops 31 px from each corner |
| `SM` | 27 | side pocket mouth half-width (54 px opening) |
| `STOP` | 3 | a ball slower than 3 px/s (and not spinning faster) stops |
| `MAXV` | 3200 | cue-ball speed at 100% power |

**Cushions** (`PZ_TBL.S`) are straight line segments: six rails, plus short 45° jaw segments that angle back into each corner pocket (17 px long), and slightly narrowing side-pocket jaws (16 px deep). A ball's centre is kept `R` away from every segment.

**Pockets** (`PZ_TBL.P`) are capture circles. A ball drops the moment its centre enters one:

| Pocket | Number shown to players | Centre | Capture radius |
|---|---|---|---|
| top-left | 1 | (-9, -9) | 19 |
| top-middle | 2 | (440, -17) | 17 |
| top-right | 3 | (889, -9) | 19 |
| bottom-left | 4 | (-9, 449) | 19 |
| bottom-middle | 5 | (440, 457) | 17 |
| bottom-right | 6 | (889, 449) | 19 |

A ball that ever leaves the table by more than 40 px (it should never happen) is treated as pocketed, so a match can never get stuck.

**The rack** (`pzpRack`): the apex ball sits on the foot spot (75% of the length, centre line), the 8 sits in the middle of the third row, and the two back corners hold one solid and one stripe (which side gets which is random). The rest are shuffled. Balls sit 3% further apart than touching, plus a random nudge of under 0.3 px, so no two breaks play out the same. The cue ball starts at 25% of the length. The **kitchen** (where ball in hand goes after a break foul) is the first quarter of the table (`x < W/4`). Every random choice uses the seeded generator `pzRng(seed)` (mulberry32), so a match replays identically from its seed. That is what makes saving and tests reliable.

---

## 3. The physics of a shot

### 3.1 The strike (`pzpStrike(c, ang, pow, a, b)`)

Inputs: aim angle in radians, power 0-1, side spin `a` (-1 left to +1 right), top/back spin `b` (-1 draw to +1 follow).

- **Speed:** `v = 60 + pow × (3200 − 60)` px/s. So 0% power is still a 60 px/s nudge, 50% is 1,630 px/s, 100% is 3,200 px/s (about 9 m/s, a hard break).
- **Top / back spin:** each ball stores a centre velocity (`vx, vy`) and a separate **roll velocity** (`ux, uy`): how fast the ball's surface is turning where it touches the cloth.
  - `ux, uy = vx, vy` means the ball is rolling naturally.
  - `0` means it is **stunned** (sliding without turning).
  - Opposite to the travel direction means **draw** (back spin).
  - The strike sets `u = v × 1.25 × b`. So `b = 0` gives a stun shot, `b ≈ 0.8` a natural roll, `b = +1` extra follow (25% more than rolling), and `b = −1` full draw.
- **Side spin (english):** `es = v × 0.6 × a`, a surface speed at the ball's equator. In this game side spin **only changes cushion rebounds**. It does not curve the ball (no swerve or massé) and it does not throw the object ball.

### 3.2 Each time step (`pzpStep(B, dt, ev)`)

The table advances in fixed steps of **1/120 s**. Each step is cut into sub-steps so the fastest ball never moves more than **4 px** per sub-step: `n = ceil(maxSpeed × dt / 4)`. At full power that is about 7 sub-steps. This is what stops a fast ball from passing through another ball or a cushion.

Per sub-step, for each moving ball:

1. **Sliding friction**, while the surface speed differs from the centre speed (a stunned, drawn or over-followed ball):
   - Friction `MUS = 0.2 g` pushes the centre velocity toward the roll velocity, and the roll velocity toward the centre velocity 2.5 times as fast (the solid-sphere ratio).
   - When they meet, the ball rolls at `(5v + 2u) / 7`, the textbook answer for a solid ball.
   - **This is what makes draw and follow work.** After hitting an object ball, the cue ball loses most of its centre speed but keeps its spin. A drawn ball's spin then pulls it backwards; a followed ball's spin pushes it on.
2. **Rolling friction**, once the ball rolls naturally:
   - It slows by `MUR = 0.035 g`.
   - Below `VL = 320` px/s it also gets up to `MURL = 0.06 g` of extra drag, fading in as it slows (added in 9.6). This ends the long crawl at the end of a shot smoothly, so the game never has to speed the picture up.
3. **Side spin decay:** english fades at `0.9 × 0.15 g`, about 458 px/s per second.
4. The ball moves `v × h`.

Then, in this order:

- **Ball-to-ball contact (swept).** When two balls overlap, the code steps back to the exact instant they first touched and takes the line between their centres at that instant. The object ball therefore leaves exactly along the ghost-ball line, however fast the cue ball was going. This fixed a 9.4 bug where cut angles were off by up to 7°.
  - The impulse follows that line with **restitution `EB = 0.95`**, equal masses, and no friction between the balls (so no throw).
  - Spin is not transferred: each ball keeps its own roll velocity, which is why the cue ball draws or follows afterwards.
  - Balls that are already separating are only pushed apart; no impulse is applied.
  - Each contact records an event `{t:'bb', a, b, s: speed}`.
- **Cushions and jaws.** Only balls within 40 px of an edge are checked. A ball that touches a segment is pushed back out, then:
  - the speed into the cushion is reversed and multiplied by **`EC = 0.78`**;
  - the speed along the cushion is multiplied by **`CF = 0.97`**, plus `english × ENG (0.35) × min(1, speed into cushion / 600)`. This is how side spin opens or narrows a rebound angle, and why soft hits feel less of it;
  - english drops to 55% after each cushion;
  - the roll velocity into the cushion is reversed at 40%, so a ball leaves a rail partly sliding.
  - Each touch records `{t:'cu', a, s, j}`; `j` is true for a jaw rather than a rail.
- **Pockets.** A ball whose centre enters a capture circle is taken off (`on = false`, `pk = pocket index`) and records `{t:'pk', a, p}`.
- **Settle.** A ball below `STOP` in both centre and roll speed is stopped dead and its english cleared. The function returns whether anything is still moving.

### 3.3 Running a whole shot

- `pzpRun(B, maxT)` runs a shot to the end without drawing anything, for the AI and tests (12 s limit by default).
- `pzpRunG` does the same as a generator that pauses every 60 steps, so the AI can think across several frames without freezing a slow computer.
- In a live match, `pzRollStep` runs at most 28 physics steps per screen frame and feeds every event to `pzOnEvent`, which drives the sounds, sparks, rings, screen shake and pocket drops. A shot is forced to stop after 16 s of simulated time.

### 3.4 Time effects (the physics itself never changes)

| Effect | When | How |
|---|---|---|
| Fast-forward ×3 | holding Space, Enter, the mouse, or the "Hold to speed up" button while balls roll, the monster thinks, or the rack is set | `pzFF()` (96ze). It only runs more physics steps per frame; each step is the same. |
| Slow motion ×0.3 and a letterbox | the deciding 8 is within 135 px of a pocket, heading at it (direction cos > 0.8), moving faster than 70 px/s, toward the called pocket | `pzSlowMoCheck`. Held 0.7 s after the drop, then eased out. Off with reduced motion. |
| Hit-stop 0.06 s | the cue ball strikes the rack at more than 900 px/s on the break | a short freeze with a flash and a shake |
| Old automatic ×2 at the end of a shot | removed in 9.6 | replaced by the crawl drag in 3.2 |

### 3.5 How the balls look like they roll (`pzbRoll`, 96e)

Each ball keeps a 3×3 orientation matrix `M`. Every frame:

- **Rolling** turns the ball about the horizontal axis at right angles to its **roll velocity** (`(−uy, ux, 0)/|u|`), by `|u| × dt / R` radians. Because this uses the roll velocity rather than the travel speed, a stunned ball slides without turning, and a drawn ball visibly spins backwards while it moves forward, just as it would on a real table.
- **Side spin** turns the ball about the vertical axis, at `es × dt / R × 0.45`, capped at 0.25 rad per frame so it never strobes.
- Every 48 updates the matrix is re-straightened (Gram-Schmidt), so thousands of small rotations never warp the ball.

The painter works pixel by pixel. For each pixel of the visible half of the ball it turns the surface direction into the ball's own frame. That decides whether the pixel is stripe, number disc (both poles carry a number) or numeral. The light (diffuse, a sharp highlight, a window reflection and green bounce light from the felt) is fixed on the screen, so the highlight stays put while the stripe and numbers roll underneath it.

Only balls that moved are repainted. Repaints share a **2.2 ms budget per frame** in turn (at least 4 balls a frame); a ball may wait one frame. Finished balls are copied from an atlas, which costs almost nothing. New ball sets register with `pzb3Reg` (header of `97b6`) and must pass the owner's readability rule (`t_pzb102.py`): solids coloured all over, stripes clearly lighter above and below the band, the 8 the darkest ball with a high-contrast disc, a white cue ball, readable numbers.

---

## 4. Shooting: the player's controls

### 4.1 Aim

- **Mouse:** the cue points from the cue ball toward the pointer (once the pointer is more than 26 px from the ball).
- **Aim dead zone (9.5):** the aim holds still while the pointer is over the HUD (outside x 118-1482, y 126-742 on the 1600×900 stage). Reaching for SHOOT, the power bar or the spin ball never swings the cue.
- **Fine aim:**

| Input | Step |
|---|---|
| Shift held, or right mouse button held | the pointer steers at 15% speed |
| Mouse wheel | 0.0044 rad (about 0.25°); with Shift 0.00087 rad (0.05°) |
| ← / → | 0.00175 rad (0.1°) per press; with Shift 0.00035 rad (0.02°) |
| Touch ◀ ▶ buttons | 0.0017 rad per tap; holding repeats every 60 ms |

- **Default aim** at the start of a turn: toward the nearest ball you may legally hit (straight down the table on the break).

### 4.2 Power

- **Pull back:** press on the table, then drag straight back from the cue ball. Power = distance pulled along the aim line ÷ 230 px (full power at 230 px). Let go to shoot.
- **Real-pull check (9.5):** a release fires only with at least 7% power and with the drag mostly straight back (the pull must be at least 55% of the total drag). Otherwise the game explains how instead of firing a weak shot. A plain click (under 10 px) shows a hint. A very long pull used to be refused; that was fixed.
- **Power bar:** click or drag on it; the SHOOT button then fires with that power.
- **Space / Enter** fire the shot only after you have moved the aim. This stops an accidental shot before you have aimed.
- On the break the default power is 80%; on other turns 55%. After a cancelled pull, the power goes back to your last shot's power.
- **Stroke animation:** the cue pulls back and drives through in `(0.15 − 0.075 × power)` seconds (10% slower for the AI). The physics starts at the moment of contact (`pzContact`), which also writes the shot into the save (see 7.2).

### 4.3 Spin

- **Spin ball** in the bottom bar: click or drag where the cue tip should hit. The value is rounded to 0.05 and kept inside the circle. A double-click resets it.
- **Keys:** W / S add follow / draw in steps of 0.15; A / D left / right; R resets.
- Spin goes **back to centre after every shot**.
- Effects: follow and draw change the cue ball's path after contact (3.2); side spin changes cushion angles (3.2). The label under the ball reads "centre", "follow + left" and so on.

### 4.4 The aim guide (`pzDrawGuide`, 96ze + 97b)

The guide shows geometry; it **does not simulate** the shot (since 9.6; the 9.4 guide ran the whole shot, which made it too easy).

| Mode | What it shows |
|---|---|
| Full | aim line, ghost ball, the object ball's heading up to the first ball or cushion (at most 230 px, fading), and the cue ball's first 80 px after contact, bent forward or back by follow or draw. If a cushion comes first: the start of the rebound (90 px). |
| Short | the same lines cut to 80 px for the object ball and 36 px for the cue ball |
| Pro | the aim line only |

- G or the Guide button cycles the modes; the choice is saved (`P.pz.guide`).
- Some house rules force Short or Pro (section 6).
- Since 9.9g, aiming first at a ball you may not hit (the opponent's group, or the 8 too early) draws **no guide**, only a red ring and slash on that ball.
- While you aim, your own balls wear a soft pulsing gold ring.
- At cue mastery level 6 the aim line takes the cue's colour.

### 4.5 Ball in hand and the break

- **Ball in hand:** move the pointer to place the cue ball (it snaps to the nearest legal spot, never touching another ball) and click. Arrow keys move it 6 px, or 24 px with Shift; Space places it.
- After a break foul, the cue ball must go in the kitchen.
- On the break you may pick the cue ball up and drag it along the kitchen; it drops where you let go.

### 4.6 Calling the 8

- When you are on the 8, your aim calls a pocket automatically: the pocket the 8 heads toward, or the nearest one.
- Click a pocket, or press 1-6, to call a different one.
- The AI calls the pocket it aimed for.

---

## 5. The rules (8-ball, `pzrJudge`)

Each shot is judged once the balls stop, from the physics events and the table as it was **before** the shot.

**The break**
- A break is legal if a ball is pocketed or at least 4 object balls reach a cushion.
- An illegal break, or a scratch, is a foul: the opponent gets ball in hand in the kitchen.
- The 8 down on the break without a scratch is a **golden break**: the breaker wins the rack.
- The 8 down with a scratch: the 8 goes back on the table (see the respot rule below).
- The table is open after the break. Pocketing a ball on the break lets the breaker shoot again.

**Open table**
- You may hit any ball first except the 8.
- The first ball legally pocketed after the break decides the groups (solids 1-7, stripes 9-15).

**After the groups are set**
- The first ball you hit must be one of yours, or the 8 once yours are all down.

**Fouls**
- The cue ball is pocketed (scratch).
- No ball is hit.
- The wrong ball is hit first.
- Nothing is pocketed and no ball touches a cushion after the first contact.
- The shot clock runs out (`pzTimeFoul`).
- After a foul, the opponent gets ball in hand anywhere. Balls pocketed on a foul stay down.

**Turns**
- You keep shooting while you legally pocket one of your balls (any ball on an open table).

**The 8**
- The 8 in the called pocket, with your group cleared and no foul, wins the rack.
- You lose the rack if the 8 goes down early, in the wrong pocket, or on a foul.

**Respotting the 8** (`pzrSpot8`)
- The 8 goes back on the foot spot. If that spot is taken, it goes on the nearest free spot nearby, never on top of a ball (a 9.4 bug).

**Counted for stats and floating labels**
- **Banks:** a pocketed ball that touched a rail. Jaw touches do not count, and nothing on the break counts.
- **Combos:** a pocketed ball that was hit by another object ball, not by the cue ball.
- **Break and run:** the breaker wins the rack without the opponent ever getting a turn.

**Matches**
- A match is a race to N racks.
- The break alternates between players. Under the "winner breaks" house rule, the rack winner breaks next.

**Retired rule:** Cap'n Barnacle's "bank the 8" rule (the 8 had to touch a cushion first, or it was a foul) read as a bug to players. It was retired in 9.9g. The judge strips it even from old saved matches. The code is still in `96c` but unused.

---

## 6. The opponents

### 6.1 Venues and players

All three rooms use the same rules and AI. Players differ in their AI settings, house rules, stakes and pay.

**The tavern** (`96a`). Each player opens when you beat the one before; Gloop is always open.

| Player | Race to | Aim error `sig` (degrees) | Typical player wins a rack | Pays (lowest after wins) | Stakes | House rule |
|---|---|---|---|---|---|---|
| Gloop | 1 | 2.6 | ~80% | ×1.35 (1.15) | 50-200 | none (and never a shot clock) |
| Granny Moldwick | 1 | 2.9 | ~73% | ×1.45 (1.25) | 100-500 | spore cloud (looks only) |
| Grizzle | 2 | 1.96 | ~63% | ×1.5 (1.3) | 200-1,000 | winner breaks |
| Vesper Nightwing | 2 | 1.73 | ~57% | ×1.75 (1.4) | 300-2,000 | lights low (darker edges) |
| Cap'n Barnacle | 2 | 1.52 | ~48% | ×2.2 (1.6) | 500-3,000 | none (bank-the-8 retired) |
| Prof. Hootsworth | 3 | 1.15 | ~38% | ×3.0 (1.8) | 1,000-4,000 | short guide |
| Mortimer Bonechalk | 3 | 0.95 | ~30% | ×3.5 (2.2) | 2,000-5,000 | 25 s shot clock |
| Slick Shade (hustler) | 2 | 1.52 | | ×2.2 (×2.8 if you let it ride) | | plays rack 1 badly on purpose |

**Orbit 8** (`97b1`-`97b4`, opens after beating Grizzle). Stakes 300-5,000; a typical player's rack win rate runs from 58% down to 20%.

| Player | Race to | sig | Pays (lowest) | House rule |
|---|---|---|---|---|
| Bleep | 2 | 1.8 | ×1.75 (1.35) | none |
| Octavia Inkwell | 2 | 1.45 | ×2.3 (1.6) | winner breaks |
| Facet | 3 | 1.0 | ×3.0 (1.8) | short guide |
| Rex Nova | 3 | 0.72 | ×3.4 (2.1) | 30 s shot clock |
| Empress Vantara | 3 | 0.5 | ×3.8 (2.4) | aim line only |

**The Gilded Hoard** (`97bb`-`97be`, opens after beating Mortimer or Vantara). Stakes go up to 10,000 in this room only; the top payout is 50,000. A typical player wins the match against each one about 30 / 20 / 14 / 8 / 3% of the time (`node tools/pz/pzd_bal.js`).

| Player | Race to | sig | Pays (lowest) | Stakes | House rule |
|---|---|---|---|---|---|
| Clasp | 2 | 1.05 | ×2.0 (1.6) | 2,500-5,000 | none |
| Zephyra | 2 | 0.92 | ×2.6 (1.9) | 2,500-7,500 | winner breaks |
| Sir Brassknuckle | 3 | 0.84 | ×3.3 (2.3) | 5,000-7,500 | short guide |
| Baron Hornsby | 3 | 0.74 | ×4.0 (2.7) | 5,000-10,000 | 30 s shot clock |
| Aurelion the Hoardwing | 3 | 0.6 | ×5.0 (3.2) | 5,000-10,000 | aim line only |

### 6.2 How the AI chooses a shot (`pzaThink`, 96d)

1. **Candidate shots.** Every ball it may legally hit is paired with every pocket.
   - **Direct pots:** aim for the ghost ball (one ball-width behind the object ball, on the line to the pocket's aim point `PZ_AIM`). Both paths must be clear, and the cut must be under about 80° (cos ≥ 0.17). Side pockets refuse very shallow angles.
   - **One-rail banks:** mirror the pocket across each rail and aim the object ball at the mirror image.
2. **Pot chance.** For each candidate the AI works out how far the aim can be off and still pot the ball: the pocket's slack (9 px corner, 7 px side), the distances, the cut. It turns that into a probability with the error function, against the player's own aim error `sig`.
   - Thin cuts and long shots therefore score lower, exactly as they are harder for a person.
   - Banks get half the slack. `bank` (Barnacle) multiplies bank scores.
3. **Look-ahead.** The best `look` candidates (3-8 depending on the player) are actually played out with the real physics, without any aim error. Each is tried with draw, stun and follow (`b` = −0.7, 0, +0.7) at two power levels, and with side spin for players who use it (`spin`). At most 30 simulations per decision.
   - A try is thrown out if it scratches, misses, sinks the 8 early, or puts the 8 in a pocket other than the one called.
   - The rest are scored as pot chance + `pos` × (the pot chance of the best next shot from where the cue ball ends up). Higher `pos` means better position play.
4. **Safety.** If the best pot chance is under `safe`, the AI tries `sTry` random soft shots that hit a legal ball and reach a cushion. It picks the one that leaves the opponent the worst next shot, and plays it if that shot is under 50%. Vesper (the "Queen of Safeties") has the highest `safe`.
5. **Nothing pots:** a kick off a rail at a legal ball, or failing that, a firm hit at the nearest legal ball.
6. **Power** (`pzaPow`) is just enough to send the object ball home and leave the cue ball moving a little. `over` (Gloop hits too hard) and `soft` (Granny hits gently) scale it.
7. **Aim error at the moment of striking** (`pzaNoise`):
   - aim angle off by a bell curve of width `sig` degrees (the break uses `brk` instead);
   - power off by `psig`;
   - spin off by ±0.12.
   - **Rattled** (after you complete a taunt) multiplies the aim error by 1.6 and the power error by 1.5 for one shot.
   - **Slick Shade** multiplies his aim error by 1.5 in the first rack (the hustle).
8. **Ball in hand** (`pzaPlace`): tries a 40 px grid of spots and places the cue ball where its best next shot is easiest.
9. **Break** (`pzaBreak`): the cue ball goes on the break line with a little random sideways offset. It aims at the head ball at 93-100% power (players with `brk ≤ 0.9` always hit at 100%).

**Thinking without lag.** The AI runs as a generator. The game gives it at most 5 ms of each frame (`pzAiStep`) while the monster acts out its routine:
- a sweep of the cue across the table;
- chalk (`PZ_THINK[id].chalk`);
- 0-2 practice strokes;
- a total of about 0.7-1.35 s (`PZ_THINK[id].dur`).

Clicking or holding Space skips the routine.

**Calibration.** Each player's `sig` was tuned so that a typical player (simulated as an AI with a 1.5° aim error) wins the target share of racks:

```
node tools/pz/calib.js <player> <target win rate> 1.5 60 5
```

Re-run it whenever the physics or the AI changes. The results vary by about ±6%. Player-versus-player checks: `node tools/pz/ladder.js a:b`.

### 6.3 Taunts

- After a monster misses, there is a 45% chance that a taunt line appears at the start of your next turn. At most one per rack, and never when the monster needs only one more rack to win.
- Type it before the bar empties: 3 s plus 0.12 s per letter. Letters are captured while it is up, and Esc cancels.
- Success **rattles** the monster for its next shot (6.2, step 7) and counts towards a trophy.
- Taunts can be switched off in Settings.

### 6.4 Shot clock

- The default is 45 s. Mortimer has 25 s; Rex Nova and Baron Hornsby have 30 s.
- It only runs on your turns, and only when the stake is above 0 or the clock setting is on.
- There is never a shot clock against Gloop or in your very first match (9.5).
- The clock pauses while a tutorial card is open. Running out is a foul: the opponent gets ball in hand.

---

## 7. Matches, money and the save

### 7.1 Starting and paying

1. You pick a stake from the player's chips.
   - Every room has its own limit: up to 5,000 in the tavern and Orbit 8, up to 10,000 in the Gilded Hoard.
   - You can play at most **20 paid matches a day** (`PZ_DAILY`); after that, matches are free practice.
   - Without enough gold, or at the Practice Table, the match pays nothing.
2. The stake is taken through the game's own `cTake` the moment the match starts. At the same instant a saved match is written (`pre:1`), so a reload during the intro resumes the match instead of losing the stake.
3. **Pay on a win** = stake × multiplier.
   - **"Wise to you":** every win against the same player on the same day lowers their multiplier by 0.1, down to their floor. It resets the next day.
   - **Bonuses:** break and run pays `min(500 × count, 10% of the stake × count)`; a golden break pays `min(1000, 25% of the stake)`.
   - **Cap:** the total, bonuses included, never exceeds **15,000** in the tavern and Orbit 8 (`PZ_CAP`), or **50,000** in the Gilded Hoard (`PZD_CAP`). The multiplier shrinks to fit a large stake (for example Mortimer at 5,000 pays ×3.0 rather than ×3.5).
4. **Paid exactly once.** The saved match is cleared and saved first, and only then is the payout made, through `ecSrc('pool', () => cPay(...))`. A crash can never pay twice.
   - Money only ever moves through `cTake` / `cPay`, so the save-integrity guard (`00a`, `98t`, `98v`) keeps working.
5. **Losing or forfeiting** (leaving mid-match) loses the stake.
6. **Other rewards:**
   - a one-time first-win bonus per regular (100 gold × their level);
   - cues for 3 wins against their owner, felts and ball sets for 1 win;
   - trophies;
   - cue mastery XP (7.3).
7. **Slick Shade** offers to "let it ride" after you win rack 1: the match becomes a race to 3, paying ×2.8 (capped).

### 7.2 The saved match (`P.pz.live`) and resuming

- At the start of every turn the game saves the score, the rules state (groups, open table, ball in hand, whose turn, fouls, called pocket) and every ball's position.
- At the moment of contact it also saves the shot being played (`pend`: angle, power, spin). If the page reloads mid-roll, the shot is replayed silently from the same position (`pzApplySilent`), so **reloading can never undo a bad shot**.
- `pzLiveOk` checks every number in the saved match before it is trusted. A damaged save is dropped, never crashed on.
- `PZS()` repairs the whole `P.pz` save on every read: missing or wrong-typed fields get defaults, unknown equipped items fall back to the free ones, and the daily counters reset on a new day.

### 7.3 Cue mastery (`96zj`)

The equipped cue earns XP in paid matches:

| Event | XP |
|---|---|
| each ball you pot | 8 |
| each rack you win | 40 |
| a match won | 120 |
| a match lost | 30 |
| each break and run or golden break | 30 |
| each new Trick Shot star | 25 |

Practice and forfeits earn nothing.

There are ten levels, at 0 / 100 / 250 / 450 / 700 / 1,000 / 1,400 / 1,900 / 2,500 / 3,200 XP. The rewards:
- coloured chalk;
- 150 / 300 / 500 / 800 gold;
- a gold ring on the cue;
- an aim line in the cue's colour;
- strike sparks;
- the Mastered gold butt cap.

Mastery is **cosmetic and gold only**. No cue, felt or ball set changes how the physics plays.

### 7.4 Trick Shots (`96n`)

Ten one-shot puzzles:
1. Straight In
2. The Cut
3. Draw Back
4. Follow Through
5. One-Rail Bank
6. Kick Around
7. Combination
8. Carom Off the 8
9. Side Pocket
10. The Bonechalk

Stars:
- 3 stars for solving a puzzle in up to 3 tries;
- 2 stars in up to 8 tries;
- 200 gold, once per puzzle, the first time you get 3 stars.

Hints stay hidden until you have tried the puzzle. `node tools/pz/trick.js` checks that every puzzle can be solved and that the lazy shot fails.

---

## 8. Feel, pacing and performance

- **Feedback from the physics events:**
  - clicks and sparks scale with impact speed;
  - the break crack (flash, ring, dust, shake, hit-stop);
  - rail dust;
  - pocket rings and a coin sparkle;
  - "BANK!", "COMBO!", "N down!" and "RUN ×N" floats (with a rising chime);
  - "So close!" / "Rattled out!" when a ball touches a jaw and stays up.
  - Floats stack instead of overlapping.
- **Pacing:**
  - pauses of 0.45 s after a pot, 0.55 s after a miss, 1.0 s after a foul;
  - a click skips the re-rack, the AI's routine and the end-of-rack pause;
  - the "Hold to speed up" button appears only while something is playing out.
- **Lite mode:** if frames average more than 30 ms for about 3 s, the game drops the string lights, dust and ball streaks and uses smaller ball images. Reduced motion and Performance mode also turn off the shake, slow motion and hit-stop.
- **Costs:**
  - room and table art is baked once;
  - ball repaints have a 2.2 ms budget per frame;
  - the AI thinks for at most 5 ms per frame;
  - the hub animation is about 0.5 ms per frame.
- The game's general rules apply: animate only transform and opacity; no `shadowBlur` or `ctx.filter`.

---

## 9. Fix history (gameplay)

| Version | Problem | Fix |
|---|---|---|
| 9.4 (reviews) | Object balls left up to 7° off the ghost-ball line | Swept contact (3.2) |
| 9.4 | Jaw rattles counted as banks | Cushion events mark jaws (`j`); banks ignore them |
| 9.4 | The 8 could be respotted on top of another ball | `pzrSpot8` searches for a free spot |
| 9.4 | A reload in the first 4 s lost the stake | Saved match written the instant the stake is taken (`pre:1`) |
| 9.4 | Practice paid trophy gold; touch drag did not aim | Fixed |
| 9.4 (final pass) | A held Enter on the results could start a new paid match | Key repeats and the first 0.7 s ignored |
| 9.4 (final pass) | Bonuses could push a payout over 15,000 | The cap is a hard total |
| 9.4 (final pass) | Dropping a practice match from the resume prompt counted as a loss | Fixed |
| 9.4 (final pass) | Right-button fine aim could stick | Released on blur and pointer-up |
| 9.5 (playtest) | Reaching for HUD buttons swung the aim | Aim dead zone over the HUD |
| 9.5 | Sideways flicks and clicks fired feeble shots | Real-pull check (at least 7%, mostly straight back) |
| 9.5 | A very long pull was refused | Fixed |
| 9.5 | The break pick-up did not drop where you let go | Fixed |
| 9.5 | Shot clock against Gloop and in the very first match | Removed there |
| 9.5 | Taunts never appeared at the race-to-1 tables | Match-point check fixed |
| 9.5 | Monsters crowed over their own fouls | Fixed |
| 9.5 | A forfeit counted the loss twice; the results counter left out the first-win bonus | Fixed |
| 9.6 | Balls sped up on screen just before stopping (automatic ×2) | Removed; extra crawl drag (`MURL`, `VL`) ends shots smoothly |
| 9.6 | The guide simulated the whole shot (too easy) | Geometry-only guide (Full / Short / Pro) |
| 9.6 | Richer ball sets cost 3-6.5 ms to repaint | Repaints take turns inside a 2.2 ms budget |
| 9.9g | Potting the 8 against Barnacle gave a foul ("8 without a bank"): read as a glitch | House rule retired for all saves |
| 9.9g | The guide drew on balls you may not hit | No guide there; a red ring instead |
| 9.9g | Groups were hard to tell apart | Gold ring on your own balls |
| 10.2b | Some ball sets made solids and stripes hard to tell apart | New painter; readability test `t_pzb102.py` |
| 10.7 | Stakes and payouts were capped at 5,000 / 15,000 everywhere | Per-room limits: the Hoard goes to 10,000 / 50,000; the other rooms are unchanged |

---

## 10. Changing things safely

| To change | Edit | Then run |
|---|---|---|
| Ball speed, friction, bounce, spin strength | `PZ_PHY` in `96b` (or a later override) | `node tools/pz/phys.test.js` (28 checks), `python3 t_pool.py`, `node tools/pz/trick.js`, then **recalibrate every player** with `tools/pz/calib.js` |
| Pocket size or cushion shape | `CM`, `SM`, `pzpTable` in `96b` | the same as above. Pocket size changes difficulty more than anything else. |
| A player's difficulty | `ai.sig` first (aim error); `pos`, `safe`, `look`, `spin` for style | `calib.js`, `ladder.js`; for the Hoard, `pzd_bal.js` |
| Pay, stakes, caps | `PZ_REG` / venue data; `PZ_CAP`, `PZD_CAP` | `python3 t_pool.py`, `t_pzn101.py`, `t_pzd107.py`, `t_cas93.py` (the money and guard checks) |
| Rules | wrap `pzrJudge` in a new module | `python3 t_pool.py`, `t_pz99.py`, `python3 tools/pz/flow.py` |
| Controls or guide | wrap `pzBindMatch` / `pzDrawGuide` | `python3 t_pool.py`, `t_pool96.py`, `t_pz97b.py` (checks every key binding in a real match) |
| A new ball set | register with `pzb3Reg` | `python3 t_pzb102.py` (the owner's rule), `t_pzb105.py`, `t_pzb107.py` |

General rules for this codebase:
- Add new modules with `tools/addmod.sh`; never edit `out.html` by hand.
- Back up a file before editing it (`name.vNbak`, using the next free number).
- Keep the physics, rules and AI free of screen code and `Math.random` (use the seeded generator), so tests and saved matches stay repeatable.
- Before delivering, run the full regression (`tools/regress.sh`, 109 tests).
