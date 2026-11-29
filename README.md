# gt3d-ps1-pygame

PS1-style 3D arcade racer running in Python and Pygame. Repaired conversion, with a fixed texture loader.

![Gameplay](<img width="960" height="720" alt="gameplay_verification_frames" src="https://github.com/user-attachments/assets/e65365b8-d750-4b44-94d5-877d3cfef331" />)

## Features
- Textured 3D racing rendered entirely in software
- PS1-style boot intro, menus and starting grid
- Car selection (Racing or Drift setup) and paint colours
- Lap timer, race position and speedometer

## Requirements
- Python 3.8 or newer (tested with 3.12)
- Pygame 2: `pip install pygame`

## Run

```bash
git clone https://github.com/<your-username>/gt3d-ps1-pygame.git
cd gt3d-ps1-pygame
pip install pygame
python project.py
```

Don't have git? Click **Code → Download ZIP** on this page, unzip it, open a terminal in the folder, and run the last two commands.

On macOS or Linux you may need `python3` instead of `python`, and `pip3` instead of `pip`. On Windows, `py project.py` also works.

Run it from inside the project folder, because the game loads its `assets/` folder from there.

Run it from the repository folder, because assets are loaded from the `assets/` folder next to `project.py`.

If a "turbowarp is very recommended" screen appears, press **Space**, then **E**. That is the original author's low-FPS notice. Loading then decodes 75 textures, which can take a minute or more.

## Controls
| Action | Key |
|---|---|
| Menu move / select | Up / Down arrows, Space |
| Accelerate | W |
| Brake / reverse | S |
| Steer | A / D |
| Quit | Esc |
| Fullscreen | F11 |

## What was repaired
The converted project loaded without errors but decoded no textures. Four bugs were fixed:

1. **Costume numbers** (`engine/types/costumes.py`): switching to costume 0 now wraps to The loader previously computed -104 textures instead of 75.
2. **Hex strings** (`engine/operators.py`): `tonum()` now parses `0x`, `0b` and `0o` strings like JavaScript. Before, every decoded value became 0.
3. **`touching_color`** (`engine/types/target.py`): testing the stage under the sprite with a masked colour compare.
4. **Scan loop** (`project.py`): restored the dropped `touching color #000000` end-marker check.

A small version counter was also added to `engine/types/pen.py` so colour checks can be cached. See `REPAIR_NOTES.txt` for details.

## Testing and known limitations
- The game was played from launch through loading, menus and a driving race on a headless stand-in for Pygame, not on real Pygame. Run it on your machine and report any problems.
- Audio, window behaviour, the colour effect, and lap completion are untested.
- This is a software 3D renderer in Python, so the frame rate during races is low.

## Credits
- Texture loader (MOHA-DATALOADER): @canpj
- Python conversion and repair: @canpj
- Converted with sb3topy.

## Legal
This is a non-commercial fan project. Gran Turismo, PlayStation and related names, logos and artwork belong to their respective owners. No license is granted for the original project's content or third-party assets.
