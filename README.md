# Glove Up! – Blood & Damage Overhaul

Mods for **Glove Up!** (Steam, UE 5.5) that make fight damage build up and show over a fight: cuts, bleeding, bruising, and blood on the body, clothes, gloves and canvas – plus a Bare Knuckle mode, a 12-round option and (optionally) reworked punching and movement.

> **Latest: [v1.4](../../releases/latest)** – made for the Steam version of Glove Up! updated **November 24, 2026**. Game updates can break parts of it (see *Game updates*).

## Download – pick one
Grab one zip from the **[latest release](../../releases/latest)**:

| Download | What you get |
|---|---|
| **GloveUp-BloodDamageOverhaul-v1.4-Modded.zip** | Everything below **plus** the modded punching & movement |
| **GloveUp-BloodDamageOverhaul-v1.4-Vanilla.zip** | All the blood, cuts and bruising with the game's **normal** punching, movement and HUD |

Both include Bare Knuckle mode, the 12-round option and the shorts fix. Install only one – don't mix files from the two.

## Features

### Cuts & face blood
- Cuts open on the left, right and centre of the face depending on where punches land (hooks → their side, straights/uppercuts → centre; jabs and straights also add half a hit to the side they land on). Power punches count triple.
- Cuts follow the HUD head colour: nothing while the head is green, stage 1 at yellow, stages 2–4 as it heads to red. The full-face and max-face cuts only come at red.
- With gloves, each stage has to win a roll to open (35% at stage 1 down to 25% at stage 4, +10% for power punches), so every fight plays out a little differently.
- From stage 2, blood sprays off the cut on head shots.

### Bruising
- Bruises build up around each cut zone on their own, starting around 15 hits to a spot and darkening in five steps up to a full black eye.
- Body bruising: hooks mark the ribs on that side, other body shots mark the stomach – fainter and slower to build than the face.
- Bruises stay for the whole fight.

### Corner cleaning
- Between rounds the cuts are cleaned: the running blood is wiped off, the cut marks and bruises stay.
- A cleaned cut reopens and bleeds again after 3 more hits to that zone.

### Body, clothes & gloves
- Body blood builds from a few drops on the chest up to pooled blood at the full and max-face cuts. Face and body blood are the same colour.
- Tops: light droplets from stage 2, then a small soak from the neckline at the full-face cut.
- Shorts, trunks, skirts and long pants: light spatter at stage 2, medium at stage 3+, heavy at the full-face cut.
- Gloves pick up blood on the knuckles from landing on a cut face.

### Canvas
- Blood thrown from cuts lands on the canvas and stays for the fight.
- A badly cut fighter who stands still taking quick head shots leaves a soaked-in stain under their feet.
- A knocked-out mouthguard's blood stays on the canvas.
- Lightweight canvas blood meshes keep long, bloody fights smooth on lower-end PCs.

### Replays
- Cuts, blood and stains show in saved fight replays.

### Bare Knuckle mode
- **BARE KNUCKLE: OFF / ON** row in the pre-match and Local Versus settings (the choice is remembered).
- Gloves are replaced by wrapped fists (also in replays). The wraps take the colour of the glove's tape; the fingers match the boxer's skin.
- No padding: cuts open much sooner, no random cut roll, heavier bleeding.
- Bare-knuckle punch sounds (knuckle crack, thud, bone-on-bone on power shots).

### Punching & movement (Modded download only)
- Body hooks and uppercuts while leaning (LB).
- Punch straight out of a held guard; the guard comes back up after.
- Same-hand combos: jab → lead hook, lead body hook → lead head hook.
- Feints: press block (RT) any time before a punch lands to pull it back.
- Quick Step: flick the left stick for a short step – sideways, back or forward – with its own 1 s cooldown, shown as a **Step** row with a **FLICK** tag in the HUD.

### Other
- 12-round option in Max Rounds (fight setup) and Local Versus settings.
- Shorts fix: no skin showing through the boxing shorts.

## Install
1. Close the game.
2. If you have an older version (or the other download) installed, delete its files from `~mods` first.
3. Copy everything in the zip's `~mods` folder into `...\steamapps\common\GloveUp!\GloveUp\Content\Paks\~mods\` (create the folder if needed).
4. Run `exe-patch\Patch-GloveUp.bat`. It finds your game, backs up `GloveUp.exe` to `GloveUp.exe.orig` and patches it – this is what makes face cuts, body blood and the blood spray work.
5. Start the game.

**Switching between Modded and Vanilla:** delete the mod files from `~mods`, copy in the other download's files, and run the patcher again.

**Optional pieces** – delete these from `~mods` if you don't want them:
- `BareKnuckle_P.*` – Bare Knuckle wraps and sounds
- `Rounds12_P.*` – 12-round option and the Bare Knuckle menu rows
- `ClothFix_P.*` – shorts fix
- `FaceBruise_P.*` / `BodyBruise_P.*` – face / body bruising

## Uninstall
- Delete the mod files from `~mods`.
- Run `exe-patch\Restore-GloveUp.bat` (or Steam → *Verify integrity of game files*).

## Game updates
- A Steam update (or "verify files") replaces `GloveUp.exe`, which turns the cuts off. Run the patcher again; if it says the game version is different, wait for an updated release.
- `BoxerTweaks_P` replaces the boxer blueprint, `QSHud_P` the HUD cooldown row and `Rounds12_P` the fight-setup screens. If an update changes those, the game may act oddly until the mod is rebuilt – remove those files to fall back to vanilla behaviour.

Tested on PC with a controller. See the [releases page](../../releases) for the changelog.
