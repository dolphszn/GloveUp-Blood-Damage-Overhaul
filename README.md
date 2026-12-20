# Glove Up! Blood & Damage Overhaul

**v2.2 · Steam public build 27460393 · Windows**

Cuts, bruises, swelling, and blood build up as the fight goes on. Blood stains the fighters, their clothes, gloves, wraps, and the canvas. Both editions include Bare Knuckle and blood in saved replays.

## Downloads

Choose **one** combat edition from [Blood & Damage Overhaul v2.2](https://github.com/dolphszn/GloveUp-Blood-Damage-Overhaul/releases/tag/v2.2).

| Edition | What you get |
| --- | --- |
| **Modded Combat** | The visual overhaul plus hold-to-power punches, Quick Step and its HUD, punches from guard, same-hand combos, LT body jabs and straights, and the RT Feint toggle. |
| **Vanilla Combat** | The same blood, cuts, bruising, swelling, and match options with the game’s normal combat and movement. |

## Install v2.2

1. Close Glove Up! In Steam, right-click the game and choose **Manage → Browse local files**.
2. If you’re upgrading or switching editions, move the previous Overhaul packages out of the active mods folder. Keep each package’s `.pak`, `.ucas`, and `.utoc` together.
3. Extract the ZIP for your chosen edition into the folder Steam opened. The game packages should land in `GloveUp/Content/Paks/~mods`.
4. Launch the game and open **Settings → Gameplay**. Use **Match Settings** to switch between gloved and bare-knuckle bouts.

The main Overhaul installs game packages only. Use the [release history](https://github.com/dolphszn/GloveUp-Blood-Damage-Overhaul/releases) to find a release for a different Steam build.

## Gameplay settings

### Cuts, blood, and bruising

| Setting | What it changes |
| --- | --- |
| **Cut Chance** | How often eligible hits open cuts in gloved bouts. Choices run from **Never** to **Extreme**. |
| **Blood Level** | How much visible blood bleeding produces in gloved bouts. Choices run from **Never** to **Extreme**. |
| **BK Cut Chance** | Cut frequency for bare-knuckle bouts. Choices run from **Never** to **Extreme**. |
| **BK Blood Level** | Visible blood output for bare-knuckle bouts. Choices run from **Never** to **Extreme**. |
| **Bruise Chance** | How readily the overhaul’s bruising develops. Higher settings also make body bruises transition from the game’s initial shading to the overhaul’s darker red-purple bruising with fewer hits. Choices run from **Never** to **Extreme**. |
| **Bruise Severity** | How dark the bruise shading can look, from **Off** through **Very Soft**, **Soft**, **Normal**, **Dark**, **Very Dark**, and **Darkest**. |

### Swelling

Swelling builds in the hit region around the eyes, sides of the face, jaw, and forehead. Increasing the rate makes it build faster. Lowering the severity cap stops it at an earlier stage. Around the eyes, **Stage 5** partially closes the affected eye and **Stage 6** fully closes it.

| Setting | What it changes |
| --- | --- |
| **Swelling (Gloves)** | How quickly swelling builds in gloved bouts. Choose **Off**, **Slow**, **Normal**, **Fast**, or **Very Fast**. |
| **Severity (Gloves)** | Maximum swelling in gloved bouts. Choose **Off** or a cap from **Stage 1** to **Stage 6**. |
| **Swelling (Bare Knuckle)** | How quickly swelling builds in bare-knuckle bouts. It has the same rate choices and its own setting. |
| **Severity (Bare Knuckle)** | Maximum swelling in bare-knuckle bouts. Choose **Off** or a cap from **Stage 1** to **Stage 6**. |

### Mouthguards, teeth, and saliva

| Setting | What it changes |
| --- | --- |
| **Mouthguard %** | Chance an eligible hit knocks out the mouthguard after the damage and punch conditions below are met. **0–10%** in **0.25-point** steps. |
| **Min Damage** | Minimum head-damage state for a mouthguard ejection. **Any** allows the roll at any head-damage state, **Yellow** requires yellow or worse, and **Red** requires red. |
| **Trigger Punch** | **Any Power Shot** lets a qualifying power shot roll for the ejection. **Only When Rocked** restricts the roll to the rocked state. |
| **Tooth Knockout %** | Chance a qualifying knockdown or knockout ejects a tooth when the fighter’s mouthguard is already out. **0–100%** in **5-point** steps. |
| **Bloody Mouthpiece (Yellow)** | Chance of saliva mixed with blood when a mouthguard flies out and the fighter meets the yellow head-damage and moderate-bleeding requirements. **0–100%** in **10-point** steps. |
| **Bloody Mouthpiece (Red)** | Chance of the blood-colored saliva effect when a mouthguard flies out and the fighter meets the red head-damage and heavy-bleeding requirements. **0–100%** in **10-point** steps. |

Mouthguard ejections use clear saliva if the fighter falls below the applicable damage or bleeding requirements, or if the chance roll fails. Both bloody-mouthpiece sliders control the saliva effect after the guard comes out.

### Combat

| Setting | What it changes |
| --- | --- |
| **Charged Strikes** | Shares the base game’s **Charged Attacks** setting. Turning it off disables charged hooks in both editions and the overhaul’s hold-to-power punches in **Modded Combat**. |
| **RT Feint** | Toggles **Modded Combat**’s right-trigger tap feint during punch wind-up. The game’s double-tap feint works independently. |

## Local Versus Match Settings

Open the match summary or use **Y / Triangle** in Local Versus. **Bare Knuckle** removes boxing gloves and activates the bare-knuckle cut, blood, and swelling settings. The menu also includes **Realism / Enhanced**, round time, and an expanded round count. Bravo’s optional ring add-on adds **Ring Size**, **Glove Size**, and **Punch Damage**.

## Optional add-ons

- **Bravocontects Match Rules and Ring / Glove and Headgear Sweat.** Install the original Bravo add-ons separately. For v2.2, extract the **Bravo Compatibility Patch**, run `Apply-Bravo-Compatibility.cmd` last, and wait for **Bravo compatibility applied**. Run it again after reinstalling the Overhaul or either Bravo add-on. It combines the sweat changes with the Overhaul’s boxer and backs up the standalone Sweat Sync package outside the active mods folder. Canvas stains remain enabled on resized rings.
- **SweetSweatUp More 5.2.2.** Install the original mod separately.
- **ReplayCam.** The separate v1.5 download adds a free camera, pause, rewind, and fast-forward to in-match replays on build 27460393. Install the Overhaul first, close the game, and double-click `ReplayCam.cmd`. See the ReplayCam README for controls and restore instructions. [ReplayCam v1.5](https://github.com/dolphszn/GloveUp-Blood-Damage-Overhaul/releases/tag/replaycam-v1.5-public-27460393)

## Remove or restore

Close the game and move the Overhaul packages listed in your edition ZIP out of `GloveUp/Content/Paks/~mods`. Keep each package’s three files together. If you used the Bravo patch, the launcher reports the backup folder for the packages it replaced or moved.

## Credits

Blood & Damage Overhaul and ReplayCam by **dolphszn**. Optional Match Rules and Ring and Glove and Headgear Sweat add-ons by **Bravocontects**. SweetSweatUp by **Ollones741**.
