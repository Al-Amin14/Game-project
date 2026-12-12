# ⚔️ Hills: 2D Action Fighting Game

A 2D side-scrolling **action fighting game** written in **C++** with the **iGraphics** library (OpenGL/GLUT). You play **Aric**, a hero who fights waves of enemies and a final Demon boss with 11 special powers. The game has animated sprites, a parallax scrolling background, sound effects, background music and a saved high-score table.

<p align="center">
  <img src="screenshots/main_menu.jpg" alt="Main menu" width="720">
</p>

## 📖 Story

> A foreign gang called the **Shadow Serpents** discovers mineral wealth in a village called **Arena** and tries to drive out the people living there. When the villagers protest, the gang tortures and kills many of them. A brave hero, **Aric**, steps forward to fight the Shadow Serpents.
>
> In **Level 2** the battle gets fiercer: Aric unleashes new powers, **Deathshade** joins the fight with his team, and the final goal is to defeat **the Demon** and restore peace to Arena.

## 🗺️ Levels

The game opens with a wave of **flying enemies**. After you destroy 5 of them, the three levels begin. The current level is shown at the top of the screen, next to your health bar and score.

### Level 1
A green winged enemy throws fireballs while flying enemies keep attacking. It has a **6-hit** health bar. *(Below: Aric answers with Spura Balls.)*

<p align="center"><img src="screenshots/level1_gameplay.jpg" alt="Level 1 gameplay" width="760"></p>

### Level 2
The fight gets fiercer: a powered-up enemy surrounded by a fire aura shoots fire orbs and needs **9 hits** to defeat. *(Below: Front Thunder against a fire orb.)*

<p align="center"><img src="screenshots/level2_gameplay.jpg" alt="Level 2 gameplay" width="760"></p>

### Level 3: The Demon
The final boss fires huge fire blasts. Land **9 hits** on the Demon to win the game and restore peace to Arena. *(Below: Hyper Power against the Demon's fire blast.)*

<p align="center"><img src="screenshots/level3_gameplay.jpg" alt="Level 3 gameplay: the Demon boss" width="760"></p>

> The gameplay and action images are built from the game's own sprites and backgrounds, placed at the positions `iDraw()` uses (hero, enemies, projectiles, health bars, level label and score). In the game, a power plays its casting animation first and then its projectile flies across the screen; each action image shows both moments together.

## ✨ Features

- **Main menu** with Play, Instruction, Score Table and Level Story screens
- **Side-scrolling parallax background:** the sky and ground layers move at different speeds
- **Animated hero** with sprite animations for running forward and back, standing and jumping
- **11 special powers and attacks**, each with its own animation and sound effect
- **Enemy progression:**
  1. Waves of flying enemies that spawn at random heights
  2. A second enemy with its own health bar
  3. A third, stronger enemy
  4. The final **Demon boss**
- **Collision detection** between your attacks, enemies and the player
- **Health bar** (28 stages) with a death animation
- **Scoring system:** stronger enemies are worth more points
- **Victory screen** when you defeat the boss; **Game Over** screen when your health runs out
- **High-score table:** after a Game Over you enter your name; the **top 7** scores are saved to `high_score.txt` and shown sorted
- **Audio:** looping menu music, button click sounds and a sound effect for each power

## 🦸 Main Character: Aric

Aric can run, jump and use **11 super powers**, each with its own animation and sound effect.

### ⚡ Super powers in action

<p align="center"><img src="screenshots/hero_super_powers.jpg" alt="Aric's 11 super powers in action" width="960"></p>

### All moves

<p align="center"><img src="screenshots/hero_moves.jpg" alt="Aric's moves and powers" width="900"></p>

## 🎮 Controls

| Key | Action |
|-----|--------|
| `→` Right arrow | Move forward |
| `←` Left arrow | Move back |
| `Space` | Jump |
| `P` | Stand still |
| `A` | Fire wave |
| `S` | Blade dance |
| `W` | Blade on ground |
| `F` | Blue fire |
| `V` | Spura balls |
| `E` | Front thunder |
| `D` | Thunder power |
| `B` | Power on ground |
| `G` | Power on blade |
| `R` | Over jump |
| `H` | Hyper power |

**Menus:** use the mouse to click buttons.
**Name entry (after Game Over):** type your name (up to 15 characters), press `Enter` to save your score, and use `Backspace` to delete.

> ⚠️ Pressing `p` on the name-entry screen quits the game, so names can't contain the letter "p".

<p align="center">
  <img src="screenshots/instruction.jpg" alt="Instruction screen" width="720">
</p>

## 👹 Enemies & the Demon

<p align="center"><img src="screenshots/enemies.jpg" alt="Enemies and the Demon boss" width="900"></p>

### 🔥 Enemy attacks

<p align="center"><img src="screenshots/enemy_attacks.jpg" alt="Enemy and Demon attacks" width="900"></p>

| Enemy | Appears in | Health | Attack | Damage to Aric | Points per hit |
|-------|-----------|--------|--------|----------------|----------------|
| Flying enemies | Throughout (waves) | 1 hit | Fly into you | Wears down health on contact | 4 |
| Level 1 enemy | Level 1 | 6 hits | Fireball | −1 health stage | 10 |
| Level 2 enemy | Level 2 | 9 hits | Fire orb | −2 health stages | 20 |
| **The Demon** | Level 3 (boss) | 9 hits | Fire blast | −3 health stages | 30 |

### Winning and losing

Defeat the Demon to see the victory screen. If enemies hit you too often, your health bar empties and the game ends with a Game Over screen. You then enter your name, and your score is saved to the score table.

### Level Story screen

<p align="center">
  <img src="screenshots/level1.jpg" alt="Level 1 story screen" width="720">
</p>

## 🛠️ Tech Stack

- **Language:** C++
- **Graphics:** iGraphics (OpenGL + GLUT wrapper), BMP sprites, JPG backgrounds
- **Audio:** Windows `PlaySound` and `mciSendString` (WinMM) for WAV/MP3
- **IDE:** Visual Studio (Windows)

## 📁 Project Structure

```
├── iMain.cpp            # All game code: drawing, input, enemies, collisions, scoring
├── bci/                 # Menus, backgrounds, enemies, life bars, music and click sounds
├── run/                 # Hero running and attack sprites (blade dance, blue fire, Spura balls, ...)
├── lgp/                 # Power sprites (thunder, fire wave, blade on ground, hyper power)
├── jump/                # Jump animation frames
├── image/               # Extra background image
├── screenshots/         # Screenshots used in this README
├── *.wav / *.mp3        # Sound effects for each power
└── high_score.txt       # Saved high scores ("name score" per line)
```

### How `iMain.cpp` is organized

| Function | Purpose |
|----------|---------|
| `iDraw()` | Renders the current screen: menu, instructions, score table, story, gameplay, win or game over |
| `iKeyboard()` / `iSpecialKeyboard()` | Handle power keys and arrow-key movement |
| `iMouse()` | Menu button clicks |
| `show_enemy()`, `show_third_en()`, `show_main_en()` | Draw each enemy stage and detect hits |
| `change()` | Main timer: advances animations, spawns enemies, moves between game stages |
| `dieing()` | Death animation and switch to the Game Over screen |
| `high_page_sorting()` / `showing_score_page()` | Save scores and show the sorted top 7 |

## 🚀 How to Run

> The game uses Windows-only audio APIs (`PlaySound`, `mciSendString`) and Windows-style asset paths, so it runs on **Windows**.

1. **Set up iGraphics.** This repo only contains the game code (`iMain.cpp`) and assets. You need an iGraphics project template that provides `iGraphics.h`, `bitmap_loader.h`, the GLUT/OpenGL headers and libraries, and `iLoadImage` / `iShowImage` support for JPG backgrounds.
2. **Clone this repository:**
   ```bash
   git clone https://github.com/Al-Amin14/Game-project.git
   ```
3. Copy `iMain.cpp`, the asset folders (`bci/`, `run/`, `lgp/`, `jump/`, `image/`), the sound files and `high_score.txt` into the iGraphics project folder.
4. Open the project in **Visual Studio**, make sure it links `winmm.lib` (needed for the sound functions), then build and run.

> Run the game with the project folder as the working directory, so it can find the `bci\...`, `run\...` and `lgp\...` asset paths.

## 🙏 Credits

Some character sprites, backgrounds and music in this project come from third-party sources and fan art. They're used here for a non-commercial, educational project, and all rights belong to their original owners.

## 👤 Author

**Al-Amin** ([@Al-Amin14](https://github.com/Al-Amin14))
