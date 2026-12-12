# Tower defense brief: what worked, what broke, and how we fixed it

Source: the history of Runestone Tower Defense in Type Warriors, versions 8.8 to 10.3 (`HANDOFF.md`) and the engine code (`95a_rp_data.js`, `95e_rp_game.js`, and the later overrides). It covers **how the game plays and flows**, every gameplay and engine fix, and what we learned about balance and testing. It leaves out art, map layouts, tower pad positions and screen design.

Numbers are the ones this game ended up with. Treat them as starting points, not rules.

---

## 1. The core loop (the part that worked from day one)

1. **Build phase.** A countdown (15 s) before each wave. The player spends **supply** on towers and upgrades.
2. **Wave runs.** The wave is a list of spawn orders: `{monster, start time, gap between monsters}`. Monsters walk the road toward the castle.
3. **Wave ends** when every monster of that wave is dead or has leaked. The player gets a **wave bonus** (supply) and **coins**.
4. **Repeat** until the last wave (win) or the castle's health hits 0 (loss). One map is endless: no win, you keep going until you fall.

Why it works: the player always has something to decide between waves (what to build, what to upgrade) and nothing to do that is fiddly during a wave except use abilities.

### Two currencies, on purpose

| | Supply | Coins |
|---|---|---|
| Used for | towers and upgrades during one battle | things between battles (potions, unlocks) and the player's wallet |
| Comes from | monster kills (bounty), wave bonus, calling a wave early | kills, cleared waves, a win bonus, a first-win-of-the-day bonus (x1.5) |
| Resets | every battle | kept |

Keeping them apart stops a rich player from buying their way through a battle with saved coins, and gives the rest of the game a reward that matters.

### Health, stars and losing

- The castle has **20 health** (plain health, not a "keep" meter; an earlier abstract meter confused players).
- Each monster that leaks costs its own damage value (1 for small ones, 3 for a golem, 10 for the boss).
- Stars: win = 1, finish with 10+ health = 2, 18+ = 3.
- A loss or leaving mid-run keeps the coins earned so far but gives no stars.

### Armor

`damage taken = max(30% of the hit, hit - (armor - armor piercing))`. Armor always lets 30% through, so nothing is ever immune, but armored monsters make weak towers useless. Towers have an "armor piercing" value to answer them.

---

## 2. Monsters, and the roles they teach

| Monster | Role |
|---|---|
| Fast runner (scamp) | punishes a late first tower |
| Shielded (bulwark, armor 4) | teaches that weak hits are wasted; splash helps |
| Heavy (golem, armor 9, 280 hp, 3 damage) | needs piercing damage |
| Flyer (gloomwing) | some towers cannot touch it; forces a mixed build |
| Splitter (ooze -> two oozelets) | rewards splash |
| Healer (shaman, heals nearby monsters) | forces focus fire (and caused the worst bugs, section 5) |
| Boss (behemoth, 2,600 hp, 10 damage) | a wave of its own; needs slows and focus |

Later worlds added **disruptors** that change how towers behave: hiding monsters (they dive, leap or shimmer and cannot be targeted), jammers that switch a tower off for a few seconds (ink, EMP, lightning), shield-givers, armor-shedders, monsters that speed up or vent steam. Rules we settled on for these:

- A tower that has just been jammed is **immune for 4 s**, so it cannot be chain-jammed into uselessness.
- At most **four disruptors and twelve armored monsters** per group, so waves stay readable.
- Waves 1-3 on any new map are lighter (x0.65, 0.8, 0.95), so a new player gets a few waves to place towers.
- Each group in a wave should be a different monster. We found a bug where the group index stepped through only two types, so waves felt the same.

---

## 3. Towers: what made a tower good to play

Every tower has up to five tiers (tiers 4-5 only on endless and late maps), sells for **70%** of what was spent, and has three target modes (First, Strong, Close).

**Design rules that held up:**

- **Each tower must answer a different question** (single target, splash, slow, chain, beam, artillery, support, whole-map...). Several towers were "supports, not carries" and that was fine: a support tower that loses alone but wins in a team is a good pick.
- **A tower that does nothing visible feels broken.** Every tower needs a clear wind-up, a shot, and an effect on the monster. Several "bugs" were really missing feedback (the Dragon, the Shellback).
- **Spend and reward must feel fair.** The most expensive tower should look and feel the strongest, and cheap towers must stay worth it (see balance, section 7).
- Towers that act on a place (artillery shells, puddles, push-back waves, craters) must **aim at where the monster will be**, not where it is. Every one of them missed until we added prediction (section 5).
- Towers need a **dead zone or a limit** if they are strong (the Mortar cannot hit anything within 95 px; the Tidecaller cannot hit flyers; the Still is ground only).

**Abilities (the player's active tools).** Three, each on a cooldown that ticks from wave 1:

| Ability | Effect | Cooldown |
|---|---|---|
| Overcharge | one tower fires 2.4x faster for 10 s | 45 s |
| Slow Field | a stretch of road at half speed for 7 s | 40 s |
| Repair | +4 health | 70 s |

Pressing the key a second time uses a sensible default (the busiest tower; a spot just ahead of the leading monster). This was an easy way to give an active decision without needing fast reactions.

**Potions (10.3)** were a later coin sink: brewed between battles, three carried in, one shared 20 s cooldown, none in the first 10 s of wave 1. Lessons: a first balance pass showed one potion (the supply-boosting one) was about four times as strong as the median, because supply snowballs into more towers. Anything that gives *income* during a battle must be weaker than anything that gives *damage*.

---

## 4. Pacing, speed and feedback features that worked

- **Game speed** 1x / 2x / 3x. Cooldowns and potions run on game time, so speeding up never breaks a timer.
- **Call the next wave early** for a bonus (3 supply per second left on the countdown at first; later also available while a wave is still spawning). Rules that kept it from being abused: bonus scales with the wave, **halved for each stacked wave, at most two stacked**, and each wave only pays out when *its own* monsters are gone. Defeat counts the waves held up to the oldest open one.
- **Auto-start next wave** as an option (off by default).
- **Next-wave preview**: up to three monster types with counts and badges (flying, armored, boss, ability). Players use this to decide what to build.
- **New-monster card** the first time each monster appears.
- **Damage meter**: damage actually dealt per tower (including towers that were sold, and map hazards listed separately), with an MVP card and damage bars on the results. This was both a balance tool for us and a favourite for players. Booking *health actually removed*, not damage dealt, kept it honest.
- **Tutorials** appear once, when they first apply (build, start wave, supply/coins, upgrade, abilities, map twist). Two of them pause the battle until "Got it".
- **Kill-streak callouts, wave-cleared ribbon, "flawless" and "new personal best"**: display only, no effect on the economy. Cheap and well liked.
- **Hold-to-skip** and click-to-skip on every wait that is not part of play.

**Typing.** Our game started with typing as the core (typing words charged "Command"). Owner feedback in 8.8b was that tower defense should be **pure strategy**, so typing was removed. In 9.9j it came back as an **optional** setting (type the word shown over an ability or potion to use it). If your new game has a typing or other skill hook, make it optional, not required.

---

## 5. The fixes: monsters that did not die, waves that never ended, and other bugs

This is the most useful section for a new project. Each entry says **what the player saw, the cause, the fix, and the rule to remember**.

### 5.1 Monsters that would not die

**The shaman pile (9.6).**
- *Seen:* a wave of only Hex Shamans and flyers on a hard map could not be cleared. The wave never ended; a test bot waited 600+ seconds.
- *Cause:* a push-back tower (the Tidecaller) carried **every** monster it touched to the same spot where its wave ended, so they collapsed into one pile. Each shaman healed 8% of max health every 2.4 s for every monster near it, **including the other shamans**. A pile of N shamans healed itself faster than the towers hurt it. The shrine also kept sweeping the pile out of other towers' range.
- *Fix:* each monster is knocked back by its **own** distance (a group keeps its spacing). Each sweep makes a monster "tired": the next push moves it half as far, recovering with an 8-second half-life. Near the start of the road, a push goes at most 60% of the way back. With two bosses on the road, the boss bar moves to the next one.
- *Rule:* **any effect that moves monsters must preserve spacing and must wear off.** Never let two effects combine into a trap that the player's damage cannot beat.

**Healers that could not be killed (9.9h).**
- *Seen:* even after the pile fix, packs of healers out-healed a full board of towers in the endless mode.
- *Cause:* heals stacked. Three shamans in reach gave 24% per pulse, and shamans healed other shamans.
- *Fix:* a monster can take **at most one heal per pulse window (2.3 s)** however many healers reach it. **Healers do not heal other healers.** Bosses take **half** the heal. In the endless mode the heal fades from 8% at wave 30 to 4.5% by wave 60. Story maps keep 8%.
- *Result:* the same bot builds went from reaching wave 71 to wave 100 in the endless mode.
- *Rule:* **any "heal" or "shield" effect must have a cap per monster per time window, and must not apply to its own kind.**

**Push-back that never ends (9.7b).**
- *Seen:* some monsters were held near one spot for a long time by two push-back towers plus a freezing tower.
- *Fix:* each monster tracks the push-back it has received (`tdP`), which fades with a 4-second half-life. Past **420 px** it still takes damage and gets soaked but is **no longer pushed**. The wave front is also swept (any monster between last frame's position and this frame's position is hit), so a long frame or 3x speed cannot skip a monster.
- *Rule:* always put a hard cap on the sum of any crowd-control effect, in addition to the per-hit tiredness.

**Hidden monsters (10.1).**
- *Seen:* monsters that dive underground, leap, or turn invisible were hit by area effects or targeted while hidden (and sometimes could not be hit when they should have been).
- *Fix:* **one rule everywhere:** a hidden monster is invisible to every tower, puddle, crater, star, flask and push-back wave. A "see hidden monsters" effect (the Seer's potion) switches this rule off for its duration.
- *Rule:* decide once whether hidden monsters are targetable and enforce it in one place, not in each tower.

**Armor changes lost (10.1).**
- *Seen:* a tower that melts armor stopped working against a couple of monsters.
- *Cause:* the world code rewrote armor values separately from the base code.
- *Fix:* one function reads a monster's armor, and every system calls it.
- *Rule:* **one source of truth for each stat.**

**Monsters that surface too fast or never (10.1, 10.1b).**
- A sea boss that dived could vanish for long stretches. Now it surfaces at least **1.2 s** between dives.
- A turtle that shelled up crept at 2% speed and looked frozen; the walk cycle also froze on monsters held in a well. The shelled turtle now creeps at **10%** speed. Monsters keep a minimum walk pace unless stunned, shelled, hidden, flying or dead.
- *Rule:* a monster that is "supposed to be slow" still has to *look* alive. Never let a defensive state read as a freeze.

**Other monster-flow bugs**
- **Splitters:** oozelets must never spawn inside the monsters' cave. Freeplay oozelets must keep the bonus hit points of the wave they came from (they used to reset).
- **Venting Steam Golem:** was slowed on its first venting frame (it is meant to be slow-immune while venting).
- **Effects tied to a monster that died:** EMP rings and ink blobs froze on screen when their monster died on a different map. Anything an enemy leaves behind must be cleaned up on death.
- **Phantoms and wisps after a wave or after the tower was sold:** they marched on an empty road for up to 8 s, or kept fighting for a sold tower. They now fade out, and haunts run out.
- **Boss bar:** moves to the next boss when two are on the road.
- **A monster pays once.** Our matrix test checks that every reachable monster dies and pays its bounty exactly once, with damage booked on the right tower.

### 5.2 Towers that missed, twitched or aimed badly

**Dragon Roost (9.1).**
- *Seen:* the tower twitched, missed, and breathed at nothing.
- *Cause:* the dragon's facing followed the sign of the fire angle. Every sweep that crossed straight down flipped it left and right (13-33 times a minute). The breath swept a fixed arc around where the target *started*, and the damage cone was a different shape from the drawn fire.
- *Fix:* a **state machine**: idle, wind-up (0.4 s), breath, rest. During the breath the stream **locks onto one target**, aims at where it will be 0.1 s later, and turns at most 6.5 rad/s. If the target dies it hands over to the nearest monster. If none is left, the breath ends and part of the cooldown is refunded. Facing only changes between breaths, and only if the target is more than 22 px to the other side. Hit tests use **the same curve the stream is drawn on**.
- *Result:* facing flips 13-33 per minute -> 1-3.5; time with a target inside the drawn fire 44-56% -> 94-99%.
- *Rule:* **what the player sees must be what the game tests.** Draw and hit-test from the same shape.

**Aim prediction (9.7b, 9.8).**
- Every "place an effect" tower now predicts where the monster will be when the effect lands (accounting for its remaining slide, stun, slow and ice) and aims a little ahead (30 px for the Tidecaller).
- A twin-jet tower with only one monster in range used to land its second jet 90 px behind it, rolling away empty. It now lands on the same monster. **Empty waves per 30 waves dropped from 16-24 to 4.**
- A tower that would hit a monster that another tower's shot will already finish skips it, so several of the same tower spread their shots (the whole-map Observatory).

**Smooth turning (9.2).**
- The Ballista turret used to snap to each new target. It now turns at most 9 rad/s and fires only when within 0.2 rad of the target. Recoil and flashes ease in and out.
- *Rule:* turn rate limits make a tower feel physical and also make it beatable (a fast target can outrun a turret).

**Range rings and hit areas match (8.8).**
- Ground effects were drawn on a squashed ellipse, but tested on a round area. We made targeting, splash, slow fields and burns all use **the same squashed distance** the range ring uses, so the ring shows exactly what gets hit.

### 5.3 Engine and interface bugs that hurt play

| Bug | Cause | Fix |
|---|---|---|
| Battle drew in the top-left corner on big or sharp screens (8.8c) | the canvas used scale 1 while the page used a higher render scale | draw with the same scale as every other canvas |
| "The screen readjusts and zooms" (8.9b) | a screen shake on every leak plus a full-screen red vignette read as the page re-fitting | removed both; the hit shows on the castle, the health chip and a floating "-N health" instead |
| Phones and tablets popping a keyboard or zooming (8.9b) | tapping the canvas focused a hidden typing box | never focus it during a run; buttons do not take focus; `touch-action: manipulation` |
| Towers vanished during tier 4-5 upgrade (8.9c) | two modules declared a function with the same name and the later one won | renamed; a scan for duplicate global names was added. **In a big codebase, scan for name clashes on every merge.** |
| Upgrade button greyed out for tiers 4-5 (8.9c) | the affordability check still capped at tier 3 | read the cap from one function (`RP_MAXT`) |
| Panel buttons flickered (8.8b) | the tower panel re-rendered its HTML on every kill | patch the existing panel in place |
| Click on a pad stole clicks from nearby towers (8.8b) | picking used big shapes | pick a tower by its body and an empty pad by its stone top only, nearest wins |
| Build ring buttons cut off at screen edges (9.9b) | no safe area | keep the ring inside a safe rectangle; check every build spot by `elementFromPoint` |
| A button's name label caught clicks meant for its neighbour (9.9b) | overlapping hit areas | labels do not take clicks |
| Sell button hidden under the tower bar (8.9) | panel positioned before it grew | measure after rendering and keep above the bar |
| Wrong star count on the menu ("26 / 9") (10.1c) | the "9" was hard-coded | compute the maximum from the data |
| Banner text overflowing (10.1d) | fixed box size | shrink the title to fit, wrap the subtitle, grow the box |
| Tower Skins screen lag (527 ms to open) (10.1d) | redrew everything on every click | build once in idle time, fill in cards one per frame |
| A cached sprite drawn wrong (9.9i) | warming one tower type baked sprites for another with the wrong layout | skip warming for types the code does not know |
| New world monsters pre-baked on every battle (10.0) | a filter only applied when no list was passed | filter every list |

**The big lesson from this table:** most of the "gameplay" bugs players noticed were really **consistency** bugs: two systems that disagreed (what is drawn vs what is tested, two modules both changing armor, two modules owning one name).

---

## 6. Economy and progression that held up

**Coins**
- Every kill pays `base coin x map coin multiplier`; every cleared wave pays a wave bonus; a win adds a bonus scaled by stars (0.6 + 0.2 x stars). **First win of the day per map: x1.5.**
- Harder maps pay a lower per-kill multiplier (1 / 0.55 / 0.45) but a higher win bonus (400 / 600 / 900), so a first-day 3-star win pays about the same on every map and farming the early map is never better.
- Endless and freeplay modes pay for every kill and wave with no ceiling, but the best way to earn is still the story maps.

**Difficulty curve**
- Per-map base multiplier on monster hit points (1 -> 1.45 -> 1.9), a **late ramp** from a given wave to the last, and extra monsters in late waves.
- Bosses get only a quarter to a half of any late boost, so bosses stay fair and the *crowds* get harder.
- **Endless curve.** Same as the hardest story map to wave 15, then hit points compound. The first compounding (5% a wave) was impossible (best waves ~40). We tuned it down in steps:
  - 5% -> 2% a wave (boss 1.2%) to wave 50, then 1.4%: best bot reached wave 70.
  - Past wave 50: 1% a wave (boss 0.6%): best bot reached wave 100.
  - We *tried and rejected* 3.4% (best wave 49) and 2.5% (best wave 64).
  - We kept some climb after wave 50. With no climb at all, bots sat at full health past wave 115.
  - At most two bosses per boss wave, 8 s apart (it had been 3 at wave 60 and 4 at wave 90).
- **Rule:** tune the endless curve with bots, not by feel, and check the curve with the best possible build, not the average one.

**Tower costs**
- Costs were adjusted from bot results and owner feedback several times: Tidecaller 150 -> 600 (same power, owner's request), Mortar 350 -> 550, Dragon Roost 300 -> 500 and much stronger, the Prism is checked to stay the priciest of the five base towers (the Dragon Roost, at 500, is the priciest tower overall).
- **A bot that saves up for an expensive tower first loses early on every map.** Cheap towers first, expensive ones when the economy has grown. If your new game has an expensive "win button" tower, test that a player who rushes it loses.

**Progression**
- Stars unlock towers and skins; **since 10.1 all towers are open from the start** (we removed unlock gates because players wanted to experiment).
- **Tower mastery:** XP per tower type (6 x tier per wave cleared, 1 per kill, 50 per type on a win) with five levels (300 / 1,200 / 3,200 / 7,000 / 14,000 XP). Rewards were cosmetic only, which kept balance clean.
- **Worlds:** each new world opens with a star on the last map of the previous one, and has its own monster abilities and tier cap.
- **Endless season leaderboard** with a prize: see section 9 for the validation rules.

---

## 7. How we balanced (the method matters more than the numbers)

1. **A bot plays the game.** It builds, upgrades, uses abilities, and reports health and stars. It is seeded, so a run can be repeated.
2. **Three builds** per map: **lazy** (one cheap tower type only, no abilities), **mixed** (a sensible five), **strong** (the expensive best-in-slot towers).
   - Healthy result: lazy loses almost everywhere, mixed wins with 1-3 stars, strong wins with 1-2 stars.
   - If *lazy* wins, the game is too easy. If *mixed* loses, it is too hard.
3. **Value per supply** for every tower: damage dealt (from the damage meter) divided by supply spent. Prism = 1.00 as the reference. In our last review: Dragon 1.32, Moonblade 1.21, Lantern 0.91, Hive 0.67, Still 0.64, Starfall 0.62. Support towers can score lower because they raise other towers' damage.
4. **A "slot test":** put each tower in the fifth slot of the same four-tower base build and compare results over several seeds. Single seeds flip either way; use at least 3.
5. **The endless mode as a ceiling:** run the best five-tower builds to wave 125. Adding a new tower must not break the best result (a new tower that lets every bot reach 125 is too strong).
6. **Always compare against the previous build.** Several times a regression looked like "the new tower is weak" and was really the map or the economy changing around it. Running the *old* build with the *new* data found the real cause.

Real examples of what the process caught:
- The Alchemist's Still: the first pass (a +10% damage bonus) was too weak on the story maps, and the second pass was too strong in the endless mode. Both ends needed testing.
- A new gold-making tower with a 35% slow and gold every third shot reached wave 80-90 in the endless mode; moving it to 18% and every fourth shot brought it level with the others.
- A tower that was weak (about 0.8x the Prism) got a 20% boost; a "slightly overpowered value pick" the owner wanted got +10%. Re-test after every nudge.

---

## 8. Performance rules that kept it smooth

- **Cache monster positions per step** (`rpPos`); many systems ask for them every frame.
- **Cap particles** (420 normal, 120 in lite mode).
- **Lite mode** switches on by itself when the average frame time goes over 30 ms, and in a Performance setting: fewer particles, no drifting extras.
- **Bake art once** (per tower, tier and skin). Warm sprites in idle time, not at battle start.
- **Budget:** about 1.5 ms of script per frame in a mid battle and 2.5 ms in a heavy one (14 tier-5 towers). Individual towers cost 0.03-1.6 ms each, and we measure each new tower.
- **No whole-screen effects** (shake, full-screen tint, `filter`, `backdrop-filter`). These were also the cause of the "zoom" complaint.
- Headless Chrome rasterises in software, so absolute frame rates there look worse than a real device. Compare like for like.

---

## 9. Save integrity and the leaderboard (only if your game has money or rankings)

- **Money only changes through the game's own functions** (`cTake` / `cPay`). Other code must not edit coins, XP or prestige directly.
- A watchdog undoes saves written behind the game's back, a device key signs the numbers, and exported saves carry a signature. We rewrote this three times (10.1e-h) as people found ways around it. Treat it as a long fight, not a feature.
- **Leaderboard entries are checked** before they count: right season and time window, **at least 8 game-seconds per wave**, enough kills for the waves claimed, the run must fit inside the season even at 3x speed, and no more runs than time allows. Forged entries are hidden.
- Tests never touch the public servers.

---

## 10. How we tested (and what you should copy)

| Test type | What it proves |
|---|---|
| Bot plays every map and the endless mode | balance and "can it be finished" |
| **Probe bots that log every monster every frame** | no NaN or over-max health, no monster stuck for 6 s, none untouched for 8 s while in range, no wave that never ends. This is how we proved the push-back and healer fixes. |
| **Tower x monster matrix** (14 towers x 24 monster types, every map) | damage lands, is booked on the right tower, every reachable monster dies and pays **once**, ground-only towers never touch flyers |
| **Soak and fuzz** (about 1,300 game-seconds of random actions) | sell, upgrade, pause, speed and leave at random moments do not break anything |
| Hit-vs-draw checks (Dragon accuracy over 40 s, facing flips) | the thing drawn is the thing tested |
| UI audit at three screen sizes | nothing overlaps, nothing falls off the screen, every button is clickable |
| Frame cost checks | no tower or effect exceeds its budget |
| Save and cheat tests | the guard works, and only game code moves money |

Two rules from the test work:
- **When you change a number on purpose, update the test with a backup.** Several tests had the old number written in.
- **Run timing tests alone.** Several failures were only machine load.

---

## 11. Checklist for a new tower defense game

**Build these first**
1. The loop in section 1 with two currencies, 20 health, stars, and armor with a 30% floor.
2. Five or six towers with different jobs, three tiers, 70% sell value, three target modes.
3. Eight monsters with different jobs, including one flyer, one healer, one splitter and one boss.
4. Three abilities on cooldowns, with a sensible default on a second press.
5. Game speed (1x/2x/3x), pause, call-next-wave-early with a bonus and a stacking cap, next-wave preview.
6. A damage meter from the first day. You need it to balance.

**Build in these rules from the start (they were all expensive to retrofit)**
1. **One place** decides: what armor a monster has, whether a monster is hidden, how healing works, how much a monster may be pushed.
2. **Every crowd-control effect has a cap and wears off.**
3. **Every heal and shield has a per-monster cooldown and does not work on its own kind.**
4. **Anything that is aimed at a place predicts where the monster will be.**
5. **Draw and hit-test from the same shape.**
6. **Anything an enemy leaves behind (rings, puddles, minions) is cleaned up when the enemy dies or the wave ends.**
7. **Bounty and coins are paid exactly once**, in one function.
8. **No whole-screen shake or flash for gameplay events.** Show the hit on the thing that was hit.
9. **A wave only ends when its own monsters are all gone**, and you test that it always can (a wave that cannot end is the worst bug in the genre).
10. **Effects keep time in game time**, so speed changes never break cooldowns.

**Test from the first week**
1. A lazy / mixed / strong bot on every map.
2. A probe that logs every monster every frame and looks for stuck, untouched, NaN, over-max health and waves that never end.
3. A tower-by-monster matrix.
4. A random-action soak test.
5. A UI overlap audit at three screen sizes.
6. A scan for duplicate global names on every merge (if you use many files).

**Do not repeat these**
- Typing or another skill hook as a **required** part of tower defense. Make it optional.
- A stacking heal. A push-back with no limit. A stun that can chain.
- An unlock gate on towers; players preferred trying everything.
- Tuning an endless curve by feel.
- A screen-wide shake.
- Fixing a balance problem by changing monster health first. Check the economy and the placement of costs before changing monster stats.
