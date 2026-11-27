<div align="center">

# Arc Raiders Weapon Recoil Spread Compensation Dararen — Config

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://paul235323-dotcom.github.io/arc-raiders-weapon-recoil-spread-compensation-dararen/)

[![ps](https://img.shields.io/badge/Ps-5.1%2B_%2F_7%2B-2ea44f?style=social&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/Lang-Python-34b759?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Production-2ea44f?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x911cD2eB0932976e71c187D14d08EA6a93996Fa1</code> | <strong>BTC</strong>:&nbsp;<code>1Fjy9YotApmU3PUZ9XX9D1MMa7dCeKmXM7</code> | <strong>TRON</strong>:&nbsp;<code>TWqAi62CsMPgaop4iLmarvafkYRGpkej8m</code></p>
</div>

</div>

---

Arc Raiders weapon recoil and spread follow patterns most players never bother to learn, and this config encodes those patterns so your aim stays where you put it. It is a compensation setup tuned for the Dararen build, not a magic fix and not a crutch for bad crosshair placement. Drop it in, read the notes, and stop blaming the spread.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Recoil compensation for every weapon class** — deterministic pattern resets, not guesswork.
- **Spread-aware aiming** — adjusts for bloom and first-shot inaccuracy instead of pretending it doesn't exist.
- **Per-weapon profiles** — tuning stays scoped to the gun you're holding. No global fudging.
- **Dararen control layer** — single source of truth for sensitivity and compensation curves, applied consistently.
- **Keybind-driven toggles** — switch modes mid-fight without touching configs.
- **Config-first design** — plain, readable files. Edit, diff, version, revert.
- **No runtime dependencies** — drop the files in, point the tool at them, done.
- **Predictable behavior** — same inputs, same output. If it feels off, the config is wrong, not the math.

## How It Works

The compensation layer reads the same weapon and attachment stats the game exposes to the client, then models recoil as a per-shot impulse sequence rather than a single constant. Each weapon gets a recoil profile: vertical climb, horizontal drift, first-shot multiplier, and recovery rate. Spread is handled separately as a cone that widens per shot and decays with time since the last shot.

At runtime the tool tracks your fire state: which weapon is equipped, how many rounds are in the current burst, and how long since the last shot. That state feeds the compensation model, which produces a correction vector for the next shot. The correction is applied as input deltas, not as a memory write, so the game still sees ordinary mouse movement.

Burst detection matters more than raw sensitivity. The model assumes a burst ends when the fire interval exceeds the weapon's cycle time by a margin, which resets the spread cone and the first-shot multiplier. Tapping and spraying therefore get different corrections from the same profile.

Settings are plain config values, not hidden magic. Recoil strength, spread compensation, and smoothing are exposed per profile so you can flatten a weapon completely or leave headroom for manual control. Profiles are data, so adding a weapon means adding an entry, not editing logic.

The tool does not inject into the game process or modify game files. It reads config, computes, and emits input. If the model and the game disagree, the config wins: tune the profile rather than trusting a default.

## Modules and Settings

### Recoil Compensation Curve
Defines how vertical and horizontal recoil offset builds over the course of a burst so sustained fire feels controllable without changing the opening shots.
- Intensity control sets the overall amount of recoil offset applied across the burst.
- Slope control determines how quickly compensation ramps up as the burst continues.
- Vertical and horizontal channels can be tuned separately to match a weapon's dominant recoil direction.
- A preview of the resulting firing pattern helps compare the tuned curve against the uncompensated feel.

### Spread Compensation Strength
Adjusts how much weapon spread is offset across different movement states and weapon classes so the on-screen pattern matches the configured profile.
- Separate strength values for standing, moving, and continuous fire states.
- Per-weapon-class strength scaling lets weapons where spread is intentional stay closer to their original behavior.
- A reduction factor dials the overall effect back without disabling it entirely.

### Per-Weapon Profiles
Keeps recoil and spread behavior distinct for each firearm so switching weapons applies the matching tuning automatically.
- Create, duplicate, and rename individual weapon profiles.
- Independent compensation values per entry, isolated from global settings.
- A profile selector shows which weapon profile is currently active.

### Movement and Stance Modifiers
Attaches compensation behavior to specific movement or stance conditions so correction only applies when relevant.
- Enable or disable modifiers for walking, sprinting, crouching, and aiming.
- Each modifier carries its own multiplier to scale compensation for that condition.
- Modifiers stack with the active weapon profile rather than replacing it, keeping per-weapon tuning intact.

### Input Smoothing and Response
Controls how quickly compensation follows changes in aim direction and fire state, shaping whether the response feels snappy or gradual.
- Responsiveness setting favors immediate correction versus a gentler offset.
- Smoothing strength softens abrupt transitions when aim direction or fire state changes.
- Separate handling for fire-start and fire-stop transitions keeps the response consistent at burst boundaries.

### Profile Import, Export, and Presets
Makes tuned setups portable and quick to switch between, since the project is distributed as config/dotfiles.
- Export the current profile to a portable file and import it on another machine using the same config format.
- A preset library offers labeled compensation styles selectable from the profile selector.
- Save personal tweaks as new presets and mark favorites for quick access.
- The interface shows the active preset label, with recoil and spread behavior updating immediately after selection.

### Additional Settings
Optional controls that round out day-to-day tuning of the profile.
- Live parameter tuning applies changes while the profile is active, without a restart.
- Reset options restore a single parameter or the entire profile to saved defaults.
- Per-parameter lock prevents accidental edits to values already dialed in.
- Profile notes let you record the intent behind a tuning setup for later reference.

## Usage Scenarios

### Tuning a Single Weapon for Controlled Sustained Fire
**Goal:** Reduce the climb and drift of a favorite automatic weapon during long bursts while keeping the first shots close to their original feel.
**Steps:**
1. Open the Recoil Compensation Curve and raise the Intensity control modestly so early shots are barely affected.
2. Increase the Slope so compensation ramps up progressively as the burst continues, then fine-tune the vertical and horizontal channels separately to match the weapon's dominant recoil direction.
3. Use the pattern preview to compare the tuned curve against the uncompensated pattern and adjust until the difference looks right.
4. Move to Spread Compensation Strength and set separate values for standing, moving, and continuous fire to keep the on-screen pattern readable.
5. Lock the parameters that feel dialed in using the per-parameter lock, and save the setup in the weapon's own profile.

**Expected result:** The weapon keeps its original opening-shot character while longer bursts track noticeably straighter, and the locked values stay protected against accidental edits.

### Building a Per-Weapon Loadout Without Reconfiguring Globals
**Goal:** Keep distinct recoil and spread behavior for several weapons so switching firearms automatically applies the right tuning.
**Steps:**
1. Create a new profile for the first weapon, adjust its Recoil Compensation Curve and Spread Compensation Strength, and give it a descriptive name.
2. Duplicate that profile as a starting point for the next weapon, then adjust its compensation values independently.
3. For weapons where spread is part of the intended balance, lower the per-weapon-class strength scaling or apply the reduction factor instead of disabling the effect.
4. Attach Movement and Stance Modifiers to each profile as needed, enabling only the conditions relevant to that weapon and tuning each multiplier.
5. Switch between entries in the profile selector to confirm each weapon shows its matching active profile.

**Expected result:** Each weapon carries its own tuning, and swapping weapons applies the correct profile automatically without touching global settings.

### Sharing and Restoring a Tuned Preset
**Goal:** Move a carefully tuned configuration to another machine and share it with another user of the same config format.
**Steps:**
1. Finish tuning the active profile using live parameter tuning, adjusting values while the profile is active and using reset options to recover from dead ends.
2. Add profile notes recording the intent behind the setup, then save personal tweaks as a new preset and mark it as a favorite.
3. Export the current profile to a portable file.
4. On the other machine, import the file, which applies the profile values directly.
5. Confirm the active preset label in the interface and verify recoil and spread behavior update immediately after selection.

**Expected result:** The exact tuning setup appears on the second machine with the preset label shown and behavior matching the original, ready to be switched alongside other presets in the library.

## Keybinds

All bindings live in `dararen.toml` and are reloaded with `dararen reload` — no restart, ever.

- **Primary fire / hold** — `Mouse1`, compensated while the toggle is active.
- **Toggle compensation** — `F8` by default. On, off, nothing else. No modifier gymnastics.
- **Pattern cycle** — `F9` steps forward through the weapon profile list, `Shift+F9` steps back. Bind these only if you actually swap weapons mid-fight.
- **Spread mode** — `F10` toggles between full spread compensation and recoil-only. Recoil-only is the honest mode; leave it there unless you know why you changed it.
- **Sensitivity selector** — `F11` cycles the active sensitivity profile so compensation matches your in-game value instead of being wrong by a comfortable margin.
- **Pause** — `F12` disables everything instantly. This is the kill switch. Learn it before you learn the rest.
- **HUD readout** — `Ctrl+F12` toggles the on-screen indicator so you always know whether you're compensating or not.

Rules of thumb: one binding per action, no chords beyond the two above, and every key is remappable in `dararen.toml` under `[keybinds]`. If you're reaching for a third hand, your config is wrong — change it.

## FAQ

**Does this modify game files?**
No. It reads screen data and adjusts input. Nothing is injected, patched, or written to the game.

**Will I get banned?**
Use at your own risk. Any external input assistance carries risk. Don't blame the project if you catch a ban.

**Why is compensation inconsistent?**
Recoil and spread are random per shot. Dararen compensates the pattern, not the outliers. Expect reduced drift, not a laser.

**Does it work with every weapon?**
No. Profiles are tuned per weapon. Off-profile guns will feel wrong. Add your own or don't use them.

**Why does it feel bad at high sensitivity?**
Compensation is applied in input space. High sens amplifies overcorrection. Lower your in-game sens or tune the profile.

**Does it stay on when I alt-tab?**
No. Toggle it. Don't run it in menus or you'll fight your own cursor.

**Can I tune it?**
Yes. That's the point. Defaults are a starting point, not gospel. If you don't want to tune, don't use it.

**Why no automatic weapon detection?**
Reliability. Manual profile switching is boring but predictable. Automatic detection is neither.

**Does it support controllers?**
No. Mouse input only.

**Is this cheating?**
It's input assistance. Whether that's cheating is between you, the game, and your conscience. The project takes no position.

**Why is the config so sparse?**
Every option is one more thing to get wrong. Fewer knobs, fewer excuses.

**Does it phone home?**
No. No telemetry, no network calls, no accounts.

**Something broke. What do I do?**
Check your profile first. Then your keybinds. Then your sensitivity. It's almost always one of those three.

## License

Do whatever you want with it. Fork it, strip it, ship it. No warranty, no support, no permission needed. If it breaks your game or your machine, that is your problem. Attribution is appreciated, not required. Redistributing this as a paid product is lame, don't do it.