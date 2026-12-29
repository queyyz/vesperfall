# VESPERFALL

[ภาษาไทย](README.th.md) | [日本語](README.ja.md)

A dark-fantasy souls-like for Windows, made in Unity 6 (URP). Put the cartridge in the old TV and wake up as a monkey with one plain katana. Walk the path of a thousand torii gates under the cherry trees, light the shrine and face Shiraha, the swordswoman who keeps the root of the great cherry tree.

**Download for Windows: [queyyz.github.io/vesperfall](https://queyyz.github.io/vesperfall/?lang=en)**<br>Unzip, then run `VESPERFALL.exe`. Nothing to install.

![Shiraha among the red spider lilies](docs/boss.jpg)

| | |
|---|---|
| ![Title screen: a TV and one cartridge](docs/title.jpg) | ![The torii path under the cherry trees](docs/walk.jpg) |
| ![The shrine before the cave](docs/shrine.jpg) | ![The hollow under the cherry root](docs/hollow.jpg) |

## What is in it

- One boss, done properly: a long walk in, one save point, and one duel that can last around 30 minutes
- Shiraha fights with a single sword. She holds her cuts back to catch early dodges and waits in a stance that answers your blow. In phase 2 her blade burns white: cuts hang in the air and open again, lines cross the whole hollow, and she vanishes and steps out of a swirl of petals
- In phase 2 she can also heal herself, up to five times. Land a fully charged heavy attack while she does it and she gets back far less
- Single-katana combat: light chains, charged heavies, dodges, critical hits and two skills, one on the ground and one in the air. There is no blocking, only a parry timed to the blow and the counter after it
- Sword movements based on motion capture
- Shiraha speaks Japanese. Text and subtitles are in Thai, English and Japanese (Settings > Gameplay)
- Cutscenes for the meeting, the second phase and the ending. All can be skipped
- An original soundtrack in the style of old Japanese music
- Low, Medium, High and fully custom graphics settings
- Keyboard and mouse, or gamepad

![Shiraha in phase 2](docs/boss2.jpg)

| Charged heavy attack | Parry |
|---|---|
| ![Charged heavy attack](docs/heavy.jpg) | ![Parry](docs/parry.jpg) |
| **Moon Splitter, the skill in the air** | **Shiraha healing in phase 2** |
| ![Moon Splitter](docs/moons.jpg) | ![Shiraha healing](docs/heal.jpg) |

Low on the left, High on the right:

![The torii path on Low and High](docs/quality.jpg)

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Move / camera | WASD / mouse | Left / right stick |
| Dodge | Tap Space | Tap B |
| Sprint | Hold Space | Hold B |
| Jump | F | A |
| Light attack | Left click | RB |
| Heavy attack (hold to charge) | Shift + left click | RT |
| Parry, right as the blow lands | Right click | LB |
| Skill (Plucked Lily / Moon Splitter in the air) | Shift + right click | LT |
| Lock on | Q | R3 |
| Heal / interact | R / E | X / Y |
| Menu | Esc | Start |

A second keyboard layout is under Settings > Controls.

## Before you play

- 64-bit Windows with a DirectX 11 or 12 graphics card. It has only been tested on one laptop so far (RTX 4050, i5-13420H).
- On the first run the game follows the language of Windows: Thai, Japanese, or English for everything else. You can change it under Settings > Gameplay.
- On a laptop or older card, choose **Low** in the same Settings screen before you start.
- Windows may show a SmartScreen warning because the game is not code-signed.

Found a bug? [Open an issue](https://github.com/queyyz/vesperfall/issues) and say where you were, what happened and which graphics setting you used.

## How it is built

- **C#**, with no third-party gameplay framework. The game advances through one `Step(dt)` call, so whole fights can be simulated without rendering.
- **Combat**: attacks are data (clip, timing, damage, poise, events). Weapon hits sweep between the poses of successive frames, so fast swings do not skip targets.
- **Rendering**: custom HLSL shaders for surfaces, grass, sky, volumetric light, weapon trails and the CRT screen.
- **UI**: UI Toolkit, built in code, in three languages, with Thai text shaping. Japanese is drawn with Yu Gothic from Windows.
- **Saves**: validated on load, written through a temporary file, with a backup used if the main file is damaged.
- **Testing**: an in-game bot fights the boss, walks the full route, damages save files and drives virtual keyboard, mouse and gamepad devices. It is not part of the released game.

The source code is private. This repository holds the download page, pictures and credits; the game itself is under [Releases](https://github.com/queyyz/vesperfall/releases/latest).

## Credits

Made by [queyyz](https://github.com/queyyz).

**My Role:** Creative Direction, Scene Design, Playtesting, Bug Identification, and Gameplay Feedback.

**AI-Assisted Development:** Code written by Claude Code and reviewed by OpenAI Codex.

The boss model is based on ["SHIROVANA // The Pale Ronin"](https://sketchfab.com/3d-models/shirovana-the-pale-ronin-666bc975a87644fab6e2feb9b2d5cc88) by [6](https://sketchfab.com/Atahan3D), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). The sword motions in the released game are based on Adobe Mixamo. Shiraha's Japanese voice is COEIROINK:アンジーさん. The fox-mask picture was AI-generated to my design. Other third-party models, textures and animations are CC0, and the fonts are under the SIL Open Font License. See [CREDITS.md](CREDITS.md).

VESPERFALL is an original game inspired by the souls-like genre.
