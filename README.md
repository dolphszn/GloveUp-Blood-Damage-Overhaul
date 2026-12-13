# Glove Up! – Blood & Damage Overhaul (v1.9.2)

Mods for **Glove Up!** (Steam, UE 5.5) that make fight damage build up and show over a fight: cuts, bleeding, bruising, painted blood on the body, clothes, gloves and canvas, plus a Bare Knuckle mode and a 12-round option.

> Made for the Glove Up! **test branch** (Steam → Glove Up! → Properties → Betas → `test`), build of **December 13, 2026**.
> On the regular branch use **v1.9**.
> **No exe patch any more** – v1.5 and later are just files you copy into `~mods`.

## Two downloads – pick one
- **GloveUp-BloodDamageOverhaul-v1.9.2-Modded** – everything below **plus** the modded punching & movement (punch from guard, same-hand combos, body jab/straight, stick-flick Quick Step with its HUD row).
- **GloveUp-BloodDamageOverhaul-v1.9.2-Vanilla** – all the blood, cuts, bruising and Bare Knuckle mode, with the game's **normal** punching, movement and HUD.

Both install the same way. Don't mix files from the two.

Optional: **GloveUp-ReplayCam-v1.3** (same release) adds a Replay button to the pause menu with a free camera for the last moments of the fight. It patches `GloveUp.exe` and only works with the December 13 test build.

## Features (both versions)

**Cuts & face blood**
- Where a punch lands picks the cut zone (brows, cheeks, centre). Each zone has several slightly different cut spots, so cuts look different every fight; a second cut in the same zone can happen but is rarer.
- Cuts follow the HUD head colour: nothing while green, stage 1 at yellow, growing as it heads to red. Two rare late stages (5 and 6) bring bigger cuts and thicker blood trails.
- Anime-style blood trails run from open cuts down the face; brow cuts sometimes run around the eye. Power hits smear the blood.
- Drips move like real runners: a drip sits and swells into a bead, breaks loose in a short run, leaves a small bead behind where it stops and thins out as it goes. Runs down the neck and chest move the same stop-and-go way.
- Hits on an open cut throw blood drops: fewer on small cuts, more on deep ones.

**Painted blood**
- Blood flies off the cut that was hit and lands on the fighter's body and arms, leaving painted stains; face blood runs down the neck and off the chin onto the chest.
- Clothes stain for real: blood landing on any garment leaves speckles where it hit, and drips running down the skin leave short streaks on the fabric they run under. A light spatter mist forms around landings on the front; at stages 5–6 a pink soak forms around the spatter.
- **Gloves and wraps:** each hand picks up blood from the part of the face it punches, so one hand can end up bloodier than the other. Six levels from a few smears to soaked; gloves get wiped smears, bare-knuckle wraps bloody up at the knuckles. The white wraps are whiter.
- Gloves stain like cloth: flying blood leaves soaked-in splats on the gloves (not shiny drops), forearm blood carries onto the glove cuff, and the glove's wrap stains too – mostly on the gloves doing the hitting.

**Canvas**
- Blood drops that miss the fighter land on the canvas and stain it where they hit; stains stay for the fight and are tinted to suit each arena's lighting.
- Canvas stains start with the first cuts (stage 1 bleeds onto the canvas now and then; deeper cuts much more).
- A badly cut fighter taking quick head shots while standing still leaves a pool under their feet (same colour as the spatter).

**Saved replays**
- Blood shows in saved fight replays again, without an exe patch: body, face and cut blood, clothes stains and the canvas blood build up over the replay as they did in the fight.
- While fighters bleed, the mod saves small blood pictures to `GloveUp\Saved\ReplayBlood` (about one every 1¼ seconds, taking turns between both faces, bodies, clothes and the canvas). You can empty that folder any time – replays you already saved just lose their blood.
- Glove and bare-knuckle wrap blood shows in replays too, and the canvas stains show in the knockout replay.
- Skipping and rewinding the replay updates the blood to match that moment: rewind to before the blood was spilled and it's gone, skip ahead and it's back. Clearing everything at the very start of the replay uses the game's sweat level, so it needs the game's Sweat option on.
- Replay blood is recorded through the corner coaches and played back through the arena crowd's animation.

**Bruising**
- Bruises build around each cut zone (with a filled-in, puffier black eye) and on the ribs/stomach from body shots. Late bruises take on a purple tint. They stay for the whole fight.

**Corner cleaning**
- At the end of the break the cuts are cleaned: running blood is wiped, cut marks and bruises stay. Cleaned cuts reopen after a few more hits.

**Bare Knuckle mode**
- **BARE KNUCKLE: OFF / ON** in the pre-match settings, and on the Local Versus page (see below). Wrapped fists, easier cuts, heavier bleeding (blood flies from stage 1), bare-knuckle punch sounds.
- The wraps are one piece with the forearm and take blood like the skin: streaks run across the wrist, blood soaks into the cloth, and knuckle splotches build from punching cuts (the puncher's wraps get bloodier than the bleeder's).

**Blood settings**
- New rows in Settings → Gameplay: **Cut Chance**, **Blood Amount**, **BK Cut Chance** and **BK Blood Amount** (Never, Very Low, Low, Normal, Often, Very Often, Extreme), plus **Bruising** (how dark/puffy bruises and black eyes get) and **Bruise Chance** (how quickly they build). Normal is the mod's standard. Blood Amount *Never* also means no glove/wrap blood. The settings list scrolls when it doesn't fit.

**Other**
- 12-round option in Max Rounds (pre-match) and on the Local Versus page.
- Mouthguard spit is the game's own spit again; a bleeding fighter's spit is mixed with blood, more of it the worse they bleed.
- Shorts fix: no skin showing through the boxing shorts.

## Modded version only – punching & movement
- Punch straight out of a held guard; the guard comes back up after.
- Same-hand combos: jab → lead hook, lead body hook → lead head hook.
- Body jab and body straight use the leaning-forward punch animations.
- The mod's own feints are gone – the game now has its own (tap the same punch button again). The game's double jab, charged hooks, moving while punching and parry all work with the mod.
- Quick Step: flick the left stick for a short step (side, back or forward) with a 1 s cooldown, shown as a **Step** row in the HUD (fades out between rounds).

## Local Versus page
The game's Local Versus page is now built into the game itself, so the mod adds a small **MOD SETTINGS** card at the top of the page:
- **View / Back** (Share on PlayStation) or **F5** – Bare Knuckle on/off
- **Right stick click (R3)** or **F6** – 12 rounds on/off (off = the Rounds you picked in Match Settings)

Both are remembered until you change them.

## Install
1. Close the game.
2. Delete any previous version's files from `~mods` (also when switching between Modded and Vanilla).
3. Copy everything in this download's `~mods` folder into
   `...\steamapps\common\GloveUp!\GloveUp\Content\Paks\~mods\` (create the folder if it isn't there).
4. Start the game.

Coming from v1.4 or older: the old exe patcher is no longer needed. If your `GloveUp.exe` is still patched, restore it (Steam → Verify integrity of game files).

**Optional pieces** – delete from `~mods` if you don't want them:
- `BloodSettings_P.*` – the Cut Chance / Blood Amount rows in Settings (without it everything runs at Normal)
- `BareKnuckle_P.*` – Bare Knuckle wraps and sounds
- `Rounds12_P.*` – 12-round option and the Bare Knuckle menu rows
- `ClothFix_P.*` – shorts fix
- `FaceBruise_P.*` / `BodyBruise_P.*` – face / body bruising
- `BloodPerf_P.*` – lighter canvas blood meshes
- `ReplayBlood_P.*` – blood in saved replays (remove it if you notice small hitches while fighters bleed)

## Uninstall
Delete the mod files from `~mods`.

## Notes
- The face cut layer now shows even if the game's own *Bruising* option is turned off.
- `Rounds12_P` still uses the older fight-setup (Matchup) screen so it can show the Bare Knuckle and 12-round rows; the game's new *Game Settings* button isn't on that screen while the mod is installed (it's on the Local Versus page and in the main menu).
- A game update can break parts of the mod. `BoxerTweaks_P` replaces the boxer blueprint, `QSHud_P` the HUD, `Rounds12_P` the fight-setup screens and `BloodSettings_P` the Settings screen – if the game crashes after an update, remove those first.

## Changes in v1.9.2
- Updated for the **December 13, 2026 test branch** (the game's own feints, double jab, charged hooks and parry all work with both versions).
- **Modded combat:** punch from guard, same-hand combos, body jab/straight and Quick Step carried over to the new boxer. The mod's own feints are gone (the game has its own).
- **Blood drips** now run in stop-and-go surges with beads, like real runners, on the face and down the neck and chest.
- **Saved replays:** canvas stains land where they actually fell (they were rotated before); skipping and rewinding update the blood, cuts and canvas to that moment, also while paused; the replay blood keeps up much better with the fight.
- **Local Versus:** the game's new Match Settings window can't hold the mod's rows, so Bare Knuckle and 12 rounds are set from a MOD SETTINGS card on that page.
- Mouthguard spit is the game's normal spit again, with some blood mixed in when the fighter is bleeding (`BloodSpit_P` is gone – delete it from `~mods`).
- Works alongside the **SweetSweatUp** sweat mod (test-branch build).

## Changes in v1.9.1
- Updated for the **December 10, 2026** game update (the update broke v1.9: the old boxer file hid the game's new feints, double jab, charged hooks and parry).
- The game's new combat features all work with both versions.
- **Modded combat:** punch from guard, same-hand combos, body jab/straight and Quick Step carried over to the new boxer. The mod's feints are removed (the game has its own now).
- **Local Versus:** the game's new Match Settings window can't hold the mod's rows, so Bare Knuckle and 12 rounds are set from a MOD SETTINGS card on that page.
- Mouthguard spit is the game's normal spit again, with some blood mixed in when the fighter is bleeding (`BloodSpit_P` is gone – delete it from `~mods`).

## Changes in v1.9
- **Gloves stain like the wraps:** soaked-in splats from flying blood, forearm blood running onto the cuff, a darker cloth look as they soak, glove wraps stain too, and the gloves landing on a bloody face collect the most.
- Glove/wrap blood drops are soaked into the cloth instead of shiny; big bare-knuckle stains toned down; seams fixed.
- Canvas stains start from stage 1 cuts (less often than late cuts).
- Fixed **Blood Amount: Never** still leaving blood on the canvas: the game's own spatter and pools no longer appear, so Never means no blood at all.
- **Replays:** glove and wrap blood now show; fixed the opponent's bare-knuckle wrap sometimes showing skin/black patches; canvas stains show in the knockout replay and are saved far more often, so the full-fight replay keeps them.
- **Modded combat:** the game now has body punches while leaning, so the mod's lean body-hook change is gone. Feints remade: a wider window, much less stamina, not counted as missed or thrown punches, little spam penalty.
- Removed the remaining debug logging.

## Changes in v1.8.1
- Fixed the Modded download crashing the game at launch ("Assertion failed: InPos <= FileSize") – a damaged `ClothFix_P` file.
- Bruises show up sooner and stronger at the default (Normal) settings: the first bruise on a spot after about 9 hits (was about 18). All Bruise Chance / Bruising levels moved up.

## Changes in v1.8
- **Saved replays:** both fighters' face cuts and blood trails now show (before, one face often stayed clean or stuck on its early cuts). Blood is saved more often and shared fairly between faces, bodies, clothes and the canvas.
- New **Bruising** and **Bruise Chance** settings; darker, puffier black eyes; purple tint on late bruises (muted on the two softest Bruising levels).
- **Bare Knuckle wraps remade:** one piece with the arm, tighter and seamless; blood streaks cross onto the hand, cloth soak look, knuckle splotches from punching cuts, and the puncher's wraps get bloodier.
- Late clothes soak now depends on how much blood the clothes have taken (not cut stage) and is toned down, so it shows in the late rounds instead of mid-fight.
- Settings list scrolls when it doesn't fit; alignment fixes.

## Changes in v1.7.1
- Fixed the blood soak on clothes (cut stages 5–6) turning purple/magenta and showing up as square patches: it is now a warm, round, diluted-blood stain.
- Removed debug logging from the face-cut system (smaller log file, a little less work per frame).

## Changes in v1.7
- New face cut system: punch location picks the cut zone, several cut spots per zone, anime-style blood trails (some brow cuts run around the eye), cuts deepen to stage 2 sooner.
- Settings rows for Cut Chance and Blood Amount, separate for gloves and Bare Knuckle.
- Glove and wrap blood remade: per hand, from the part of the face punched, 6 levels; glove smears, knuckle blood on wraps, whiter wraps.
- Blood drops: smaller and darker; small cuts throw fewer, deep cuts more. Drops that miss the body stain the canvas where they land.
- Body and clothes stains sharper and less bright; canvas blood tinted per arena so it isn't too bright on dark maps.

## Changes in v1.6
- Clothes take real blood: speckles and drip streaks painted where blood actually lands, on every garment (replaces the old preset stain textures).
- Blood in saved replays is back, now without the exe patch (new `ReplayBlood_P`).
- Fixed the right cheek cut almost never opening (jabs kept moving its damage to the left cheek).
- Big canvas pools now match the spatter colour.

## Changes in v1.5
- Updated for the November 29, 2026 game version.
- No exe patch: everything runs from the mod files.
- New painted blood system, cut stages 5 and 6, flowing/smearing cuts, cleaning at the end of the break, sharper cut textures, both cheeks cut evenly.
- Clothes spatter that dries darker, pink soak around spatter at stages 5–6, socks and shoes now take blood.
- Canvas spatter rebuilt (no exe), bloodier gloves/wraps at the late stages, Bare Knuckle blood flies from stage 1.
- Fixed a log flood from the clothes painter that cost frame rate.
- Fixed glove punch impact sounds going silent outside Bare Knuckle mode.
- Bare Knuckle cuts open a little slower (still faster than with gloves).
