# Glove Up! – Blood & Damage Overhaul

A set of mods for **Glove Up!** (Steam, UE 5.5) that make fight damage build up and show over a fight, plus punching, movement and match-length changes.

> Made for the Steam version of Glove Up! released **November 21, 2026**. Game updates can break parts of it (see *Game updates* below).

## Features

**Cuts & face blood**
- Cuts open on the left side, right side and centre of the face depending on where punches land (hooks → their side, straights/uppercuts → centre; jabs and straights also add half a hit to the side they land on).
- The first cut takes real work to open; after that each zone worsens faster through four stages, plus a final heavy-bleeding stage.
- Layered on top of the game's normal bruising.

**Body blood**
- First cut: a light sprinkle on chest and arms. Any cut at stage 2: fuller spatter.
- Body blood stages: two face zones at stage 2 → L, whole face at stage 2 → M, whole face at stage 3 → N, 10 more head shots → X (heaviest).

**Clothes & gloves**
- Every top (shirts, crop tops, sports bras, bikini tops) and bottom (shorts, trunks, skirts, long pants) gets matching spatter, then soaks through.
- Gloves pick up blood on the knuckles from landing on a cut face.

**Canvas**
- Once cut, head shots throw blood drops that land as splatters on the canvas.
- A fighter who stands still taking 4 clean head shots in a row leaves a blood puddle under their feet.
- Spat mouthguard comes out as blood.

**Punching & movement**
- Body hooks and uppercuts while leaning (LB).
- Punch straight out of a held guard; the guard comes back up after.
- Same-hand combos: jab → lead hook, lead body hook → lead head hook.
- Body jab/straight use the lean-forward animations.
- **Feints:** press block (RT) during a punch's wind-up to pull it back into your guard.
- **Quick step:** flick the left stick sideways for a short step that curves around the opponent; flick back for a back step. 3 s cooldown, small stamina cost.

**Knockdowns**
- Rocked fighters take extra damage from head shots and go down more easily when stunned; body shots stun a little more often.

**Other**
- 12-round option in Max Rounds (fight setup) and Local Versus settings.
- Shorts fix: no skin showing through the boxing shorts.

## Install

Download `GloveUp-BloodDamageOverhaul-v1.0.zip` from the **Releases** page and unzip it.

1. Close the game.
2. Copy everything in `~mods` into
   `...\steamapps\common\GloveUp!\GloveUp\Content\Paks\~mods\`
   (create the `~mods` folder if it doesn't exist).
3. Run `exe-patch\Patch-GloveUp.bat` once. It finds your game, backs up `GloveUp.exe` to `GloveUp.exe.orig` and patches it.
   The exe patch is what lets face cuts and body blood show; everything else works without it.
4. Start the game.

**Optional pieces** – delete these from `~mods` if you don't want them:
- `Rounds12_P.*` – 12-round option
- `ClothFix_P.*` – shorts fix

## Uninstall
- Delete the mod files from `~mods`.
- Run `exe-patch\Restore-GloveUp.bat` (or let Steam "Verify integrity of game files").

## Game updates
- A Steam update (or "verify files") replaces `GloveUp.exe`, which turns the cuts off. Re-run the patcher; if it reports a different game version, wait for an updated patch.
- `BoxerTweaks_P` replaces the boxer blueprint, and `Rounds12_P` replaces two menu screens. If an update changes those, the game may act oddly until the mod is rebuilt – remove those files to fall back to vanilla behaviour.

## Notes
- Replays: canvas blood should show during the instant knockout replay; saved match replays don't record it.
- Tested on PC with a controller.
