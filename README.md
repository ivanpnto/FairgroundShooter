# Fairground Shooter

First-person shooter set in a **fairground shooting gallery**: the player stands in front of the booth and knocks
down "tin" animal cut-outs that pop up from behind the scenery. Inspired by Duck Hunt and classic shooting galleries.

Project for the **Computer Animation and Video Games** course (BSc in Computer Engineering).

**Unity 6.3 LTS** · URP · C# · Blender · Windows · version 1.0.0

> The game's interface is in Spanish. In-game labels are quoted as they appear on screen, with a translation where
> it helps.

![Level 1: the night forest](Docs/img/nivel1-bosque.png)

---

## Contents

1. [The game](#the-game)
2. [How to play](#how-to-play)
3. [Progression: credits, shops and weapons](#progression-credits-shops-and-weapons)
4. [Opening, playing and building the project](#opening-playing-and-building-the-project)
5. [Development and testing tools](#development-and-testing-tools)
6. [Course concepts in the project](#course-concepts-in-the-project)
7. [Architecture](#architecture)
8. [Repository structure](#repository-structure)
9. [Art, sound and third-party assets](#art-sound-and-third-party-assets)
10. [Team](#team)
11. [License](#license)

---

## The game

A run goes through **three back-to-back 60-second levels** with a cumulative score. Each level has its own scenery,
targets and lighting; each one is harder than the last (more health, more speed, more targets at once) and gives
more points per target. Within each level the spawn rate also increases. Between levels the curtain closes, the
lights dim, an **accuracy bonus** is added and a sign announces the next scene before the **3-2-1-¡FUEGO!** (fire!)
countdown.

| Level | Scenery | Targets | Unique mechanic |
|---|---|---|---|
| 1 · Forest | Night forest with moon and fireflies | Fox, rabbit, peeking owl, bird, distant fox · **skunk (forbidden)** | **Skittish animals:** when the owl or the rabbit is under your crosshair, a "!" appears above it, pulsing and turning red; after 0.45 s it gets scared and hides (the owl behind its bush, the rabbit in its burrow). Rewards quick shooting |
| 2 · Seabed | Reef with seaweed, bubbles and blue fog | Clownfish, pulsing jellyfish, tough turtle · **tyre (forbidden)** | **Clam with a pearl:** every few seconds the clam shakes, opens and reveals a tiny, shiny, high-value pearl for one second; then it buries itself and resurfaces elsewhere in the sand. Rewards aiming down sights |
| 3 · Sky | Sunset with clouds at four depths and balloons | Diving eagle, flocks, rising balloons, distant targets · **banner plane (forbidden)** | **Wind gusts:** white streaks start crossing the booth in the direction the wind is about to blow; then the gust, of varying strength and duration, pushes every target and makes the bunting flutter. Forces you to correct your aim |

<p>
  <img src="Docs/img/nivel2-mar.png" width="49%" alt="Level 2: the seabed">
  <img src="Docs/img/nivel3-cielo.png" width="49%" alt="Level 3: the sky at sunset">
</p>

At the end, the score turns into **credits** for the shops, and the next run is played with better gear (see
[Progression](#progression-credits-shops-and-weapons)).

### Level 4: The Circus (secret)

A fourth level, **"Nivel 4: El Circo"** (Level 4: The Circus), can be bought in the apothecary. It is sold and
starts like any other level: curtain, circus targets (seal, elephant, jack-in-the-box) and countdown.

![Level 4: the circus, before the surprise](Docs/img/nivel4-circo.png)

<details>
<summary><b>What happens next (spoiler)</b></summary>

<br>

After 12 s the lights go out, something pounds on the back wall until it bursts through along with the roof and the
scenery, and **"El Gran Feriante"** (The Great Showman), a giant animatronic clown, appears. From then on there is no
countdown: the player has **3 hearts**, and the run ends when the boss is defeated or the hearts run out.

- **Three phases.** Each phase exposes different weak points (eyes, palms and jaw, chest core), which glow cyan. The
  rest of the body stops bullets.
- **Attacks are always telegraphed.** The shower of pies, balls and clubs thrown in an arc, the minions that leap
  at the player and the **horn blast** are countered by shooting them. The **water jet** from the flower in the
  boss's buttonhole, which sweeps the booth at head height, is the only attack that can't be stopped: you dodge it
  by ducking behind the counter (C or Ctrl). If it hits you, you lose a heart and your screen gets wet; a pie
  splatters half the screen.
- **The horn blast** reads without explanation: the boss breathes in (you can see the air rushing into its mouth),
  opens its mouth with red rings pulsing faster and faster, and around it a cyan ring fills with every hit on the
  jaw. If the ring fills up, the blast is cut short and the boss is stunned; if not, three sound waves travel
  towards the booth and take 2 hearts when they arrive.
- Minions with a **pink** outline give back a heart.
- The boss's health **scales with the player's gear**, so it stays a challenge with every upgrade.

<p>
  <img src="Docs/img/boss-combate.png" width="49%" alt="Fighting El Gran Feriante">
  <img src="Docs/img/boss-golpe.png" width="49%" alt="Red vignette when taking a hit">
</p>

</details>

---

## How to play

| Control | Action |
|---|---|
| Mouse | Aim (±65° horizontally, +35° / −20° vertically). Sensitivity and Y-axis inversion in **OPCIONES** (options) |
| Left click | Shoot (hold with automatic weapons) |
| Right click | Aim down the weapon's sights (each weapon has its own). Hip-fire shots land somewhere inside the crosshair, which widens with each shot; aiming down sights hits the exact centre |
| R | Reload (also reloads automatically when the magazine is empty) |
| C or Ctrl | Duck behind the counter (hold): the only way to dodge the boss's water jet (pies and minions still hit you) |
| Q or mouse wheel | Barrett only: switch to the sidearm (Five-seven) and back. Each weapon keeps its own magazine, and the switch takes about 0.35 s, during which you can't shoot |
| Esc | Pause (resume, options, end the run or quit the game). In the armoury and the apothecary, back to the menu |

- **Streak:** every 5 hits in a row the multiplier goes up by 0.5, up to ×3. Missing (hitting the scenery counts as
  a miss) or hitting a forbidden target resets it to ×1.
- **Forbidden targets** (red sign): subtract points and break the streak.
- **Special targets**, with a coloured outline and glow: **gold** = +3 s of time; **red** = full magazine;
  **pink** (boss fight only) = +1 heart.
- **Accuracy bonus** at the end of each level, based on the hit percentage.
- **Point target:** each level asks for a number of points scored in that level (650 in the forest, 1200 on the
  seabed and 1350 in the sky), not counting the accuracy bonus. It is announced at the start and on the sign
  between levels, and a counter under the streak turns green once you pass it. If you fall short, the run ends
  (credits are still paid out). The sky only requires it if the circus comes next (otherwise it is shown as a
  RETO, a challenge); the boss level has no target. With the **Barrett** the target is 35% (228 / 420 / 473): it
  fires about 30 shots per minute and, measured with the bot, scores a quarter of the points of the Five-seven
  (`WeaponData.objectiveScale`).

The **CÓMO JUGAR** (how to play) screen in the menu sums all this up, and it appears automatically the first time
each profile plays (and again when the rules change).

**Pause and options.** Esc stops the run. From the pause menu you can resume, open **OPCIONES** (Master, Music,
Effects and Ambience volume, mouse sensitivity and Y-axis inversion, and fullscreen or windowed mode and resolution;
everything is saved between sessions), **end the run**, which pays out the credits earned so far, or **quit the
game**, which also pays them out and closes the game. The start menu also has **SALIR** (quit). In the build,
switching to another window (Alt+Tab) also pauses.

---

## Progression: credits, shops and weapons

Each player has a **profile** with their credits, upgrades, weapons and high scores (profiles are created and
deleted, with confirmation, from the profiles screen). At the end of a run the player earns
`credits = score / 10`. Credits are spent in two fairground tents, reached from the start menu or from the
end-of-run summary: the camera leaves the booth, travels along the fairground promenade and enters the shop. All
upgrades stack with each other.

- **The apothecary** ("La botica", HABILIDADES / skills, the blue tent on the right): each upgrade is a jar of
  "miracle tonic" that fills by a third with each level bought; the three expensive upgrades are flasks on the top
  shelf, and level 4 is a golden ticket in a display case.
- **The armoury** (ARMERÍA, the striped tent on the left): the five weapons hang on the wall with a light bulb
  above each one, off if you don't own it, on if you do and gold if it's the one equipped. Hovering over a weapon
  lifts it and shows its price; clicking it opens its card to buy or equip it.

<p>
  <img src="Docs/img/botica.png" width="49%" alt="The apothecary: one tonic per upgrade">
  <img src="Docs/img/armeria.png" width="49%" alt="The armoury: the five weapons on the wall">
</p>

| Upgrade | Levels | Effect | Price (credits) |
|---|---|---|---|
| Ammo | 3 | +25% rounds per magazine per level | 80 / 210 / 360 |
| Fire rate | 3 | −10% time between shots per level | 130 / 260 / 450 |
| Score multiplier | 3 | +0.1 per level | 160 / 310 / 520 |
| Damage | 3 | +25% per level | 200 / 390 / 650 |
| Penetration | 1 | The bullet goes through up to 2 targets (scenery stops it) | 1550 |
| Double shot | 1 | A second ray to one side, alternating | 1950 |
| Explosive rounds | 1 | Shockwave on every hit | 2350 |
| Level 4: The Circus | 1 | Adds the secret level at the end of the run | 1200 |

| Weapon | Damage | Magazine | Shots/s | Reload | Mode | Price |
|---|---|---|---|---|---|---|
| FN Five-seven | 1 | 12 | 5 | 1.5 s | Semi-automatic | Starting |
| HK MP5 | 1 | 30 | 13 | 2 s | Automatic | 400 |
| M16A1 | 1.25 | 20 | 8 | 2.2 s | Semi-automatic | 600 |
| AK-47 | 1.5 | 30 | 10 | 2.5 s | Automatic | 800 |
| Barrett M82A1 | 3 | 5 | 0.8 | 3.5 s | Semi-automatic | 1200 |

Weapons are bought and equipped in the armoury. When you press play (or OTRA RONDA, another round), a picker shows
the weapons you own with the last one used already selected; with only one weapon it isn't shown. The choice is
saved to the profile. Prices come from a balancing session with a simulated player (about 490 credits per run at
the start).

---

## Opening, playing and building the project

### Requirements

- **Unity 6000.3.25f1** (Unity 6.3 LTS) with the Windows module.
- **Git LFS**: models, textures, audio and `.blend` files are stored in LFS. Without it, the project opens with
  broken assets.

### Clone and open

```bash
git lfs install
git clone https://github.com/ivanpnto/FairgroundShooter.git
```

1. Open the folder with Unity Hub (the first import takes a few minutes).
2. Open the **`Assets/Scenes/Main.unity`** scene and press Play.
3. Create a profile, press **EMPEZAR** (start) and play.

### Build

*File → Build Profiles → Windows → Build*. The only scene in the build is `Main.unity`, and the output goes to
`Build/`, which Git ignores. The game starts in fullscreen.

### Where profiles are saved

In `profiles.json`, inside the game's data folder:
`%USERPROFILE%\AppData\LocalLow\Iván y Jaime\Fairground Shooter\`. It is saved atomically (temporary file plus a
`.bak` copy), so closing the game mid-write doesn't corrupt it. To start from scratch, just delete it.

---

## Development and testing tools

Everything in this section exists **only in the editor and in development builds**: it isn't compiled into a
normal build, so it can't be used to cheat.

| Tool | Purpose |
|---|---|
| **F1** · debug menu | Grant 500 credits, reset the profile, unlock everything. **Quick-test mode**: 10-second levels, 10 hearts against the boss and the reveal after 2 s (not counted for high scores), infinite ammo, jump to any level, finish the level and leave the boss phase at 0.1 health |
| `BossDebugHUD` | On-screen boss state (phase, health, attack, hearts) |
| `BalanceBot` and `BossTestBot` | Simulated players that shoot through the same pipeline as the player and log results to the console. Used to set prices and difficulty |
| *Tools → Fairground* | Tools that assemble levels, lighting, colliders, shops and UI in the scene (*Setup Sky Level*, *Setup Boss Level*, *Setup Scenery Colliders*, *Build Armory*, *Build Botica*, *Build Promenade*, *Build Level Transition*, *Build Pause And Options*, *Build Sea Clam*, *Build Weapon Picker*, *Build Objective HUD*, *Build Polish 25-11*…) |

> **Warning:** *Setup Forest Level*, *Setup Sea Level* and *Setup Exterior* rebuild their prefabs from scratch and
> delete anything added afterwards. The others can be run again safely.

### Tests

80 Edit Mode tests (NUnit) in `Assets/Tests/EditMode`: weapon stat calculation with upgrades
(`WeaponStatsCalculator`), upgrade data, balancing formulas (sustained damage of each weapon and boss health
scaling), the Demo profile, volume saving (`VolumeSettings`), hip-fire spread (`WeaponSpread`), mouse settings
(`ControlSettings`), the rule for dodging the water jet (`PlayerCrouch`), the wind push limit
(`WindGusts.LimitPush`), the apothecary's short label (`BoticaSlot.PlateName`), the point target (including per
weapon), each weapon's own magazine and the switch to the sidearm (`ObjectiveAndSidearmTests`), and the OPCIONES
resolutions and the weapon-switch hint (`PolishTests`). Run them from
*Window → General → Test Runner → EditMode → Run All*.

The game code lives in its own assembly (`FairgroundShooter.asmdef`) so the tests can reference it, and the tested
logic is written as **pure functions**, independent of the scene.

---

## Course concepts in the project

| Concept | Where it shows up |
|---|---|
| 3D modelling | Booth, scenery, targets, fairground exterior, modular boss and projectiles modelled in Blender (low-poly, "tin" style). Documented FBX export workflow |
| Camera | First person with aiming limits, zoom through each weapon's sights, recoil, trauma-based camera shake, and camera journeys through the fairground to the armoury and the apothecary, with mouse-driven parallax inside |
| Raycasting | Shots from the camera centre: hits sorted by distance, penetration, multiple rays and layers that filter what stops the bullet |
| Collisions and physics | Boss projectiles in an arc with `Rigidbody` and computed gravity; the circus wall, roof and scenery burst apart with physics; triggers and a layer-based collision matrix |
| Procedural animation | Target movement (jumps, sine waves, dives, pulses), popping up from behind the scenery, falling when knocked down, the boss's jaw and hatch, minion leaps, horn-blast waves, the clam opening and burying itself |
| Animator and clips | Curtain (Closed / Opening / Open / Closing) and the boss's arms, with an **Animation Event** that launches the projectile on the exact frame |
| GPU animation | Hand-written vertex shaders: swaying bunting and seaweed (which also lean with the wind gusts, through a global shader variable), chasing light bulbs and fireflies |
| Lighting and materials | Per-level lighting and post-processing (night, underwater, sunset), weapon light and shops isolated from level lighting with Rendering Layers, blackout and red lights at the boss reveal, dimming during level transitions |
| Particles and effects | Muzzle flash, sparks, dust, hit confetti, explosion with embers, tracers, red vignette, pie splatter, wind streaks, air rushing into the boss's mouth, water jet with droplets and splashes, and a wet screen |
| Game states | `GameManager` (Waiting / Playing / LevelTransition / GameOver) and the boss's state machine |
| User interface | Profile, high-score, how-to-play, pause and options menus; 3D shops with mouse raycast selection; HUD with streak, ammo, hearts and boss health bar |
| Sound | Per-level music with crossfades (and in level 4, silence at the reveal and dedicated fight music), AudioMixer with per-group volume, 3D fairground ambience, and boss, transition and shop effects synthesized in code |
| Input | Unity Input System (mouse and keyboard) |
| Optimization | *Object pooling* for the boss's projectiles, cached scene references and logging stripped from the build |
| Build | Windows build with PlayerSettings, icon and debug tools excluded |

---

## Architecture

```
GameManager ─ run states and ending (time, defeat, victory)
 ├─ LevelManager ─ LevelConfig[] (ScriptableObjects) and per-level environments
 │   ├─ TargetSpawner ─ lanes → targets (Target + movement + animations)
 │   └─ GameTimer, WeaponAmmo, MusicManager
 ├─ ScoreManager ─ points, streak, accuracy
 ├─ ProfileManager ─ profiles, credits, upgrades and weapons → profiles.json
 ├─ MenuController ─ which menu is shown · PauseMenuUI + VolumeSettings ─ pause and volume
 └─ TentShopController ─ base of ArmoryController (weapons) and BoticaController (upgrades)

Player ─ PlayerAim, WeaponController (weapon + profile → WeaponStats), PlayerShoot, PlayerHealth
Boss   ─ BossController (state machine) ← BossConfig · BossWeakPoint · BossProjectile · MinionLunge
```

Principles behind the code:

- **Event-driven.** Systems announce what happens (`Target.Killed`, `PlayerShoot.ShotResolved`,
  `BossController.PhaseStarted`, `PlayerHealth.Damaged`…), and effects, sounds and UI hook into those events. The
  logic doesn't know who draws it, so two people can work in parallel without stepping on each other.
- **Data in ScriptableObjects.** Levels, weapons, upgrades and the boss are assets (`Assets/Data`): tuning the
  balance doesn't require touching code.
- **Interfaces for shooting and damage.** `IDamageable` (targets and boss weak points) and `IPlayerHazard`
  (projectiles and minions) made it possible to add the boss without changing the signature of any existing event.
- **Animation decorates, it doesn't decide.** The boss's state machine lives in C#. The Animator only shows what
  the code has already decided; if an Animation Event never arrived, a timeout keeps the game going.

---

## Repository structure

```
ArtSource/        Blender source files (Booth.blend, Icons.blend…) and sprite generators
AudioSource/      Raw original audio and how it was processed (see its README)
Assets/
├── Art/          Our own models, materials and animations
├── Audio/        Music, ambience, weapons and boss effects
├── Data/         Levels, weapons, upgrades and boss (ScriptableObjects)
├── Editor/       Assembly tools (Tools → Fairground menu)
├── PolyOne/      Third-party weapon models (left unmodified)
├── Prefabs/      Per-level targets, scenery, boss, UI and effects
├── Scenes/       Main.unity (game) and BossSandbox.unity (testing, not in the build)
├── Scripts/      Game code (+ Armory/, Botica/, Boss/, Progression/, Shops/, UI/)
├── Shaders/      Fairground/Sway and Fairground/AnimatedLights
├── Tests/        Edit Mode tests
└── UI/           UI sprites and icons
Docs/img/         Screenshots for this README
CREDITS.md        Credits and licenses for third-party assets
```

---

## Art, sound and third-party assets

All the art for the booth, the targets, the boss, the armoury, the apothecary and the fairground promenade is
**our own**, modelled in Blender (`ArtSource/Booth.blend`). The boss HUD sprites are generated with a Python
script, and the sound effects for the boss, the level transition and the shops are synthesized in code.

Third-party:

- **Weapon models:** "Free Pack – Gun" by PolyOne Studio (`Assets/PolyOne`). Fixes are made in our own copies.
- **Rye typeface** (Sorkin Type), under the SIL Open Font License (`Assets/Fonts/OFL.txt`).
- **Music, gunshots, reloads and ambience:** Freesound and OpenGameArt, all CC0.

The full list with authors, links and licenses is in [CREDITS.md](CREDITS.md).

---

## Team

| | Responsible for |
|---|---|
| **Iván** | Booth and art in Blender, lighting, levels, targets and spawner, shooting and the expensive upgrades, level 4 with the boss (including its HUD, effects and sounds), 3D armoury and apothecary, level transitions, pause and options, balancing, tests and optimization |
| **Jaime** | Weapons (data, placement, recoil, reload), sights and crosshair, shooting effects and sounds, start and end screens, progression system (profiles, credits, upgrades, shop and high scores), music and ambience |

---

## License

The code and our own assets are released under the [MIT License](LICENSE). Third-party assets (the PolyOne weapon
models, the Rye typeface and the audio from Freesound and OpenGameArt) are not covered by it and remain under their
authors' terms, listed in [CREDITS.md](CREDITS.md).
