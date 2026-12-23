<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Space Invaders: 75 aliens, four shields, three lives and one high score to beat" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-C%2B%2B14-3B2F8F?style=flat-square&logo=cplusplus&logoColor=white" alt="language: C++14" />
  <img src="https://img.shields.io/badge/graphics-raylib%205.5-3B2F8F?style=flat-square" alt="graphics: raylib 5.5" />
  <img src="https://img.shields.io/badge/design-object--oriented-3B2F8F?style=flat-square" alt="design: object-oriented" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#features"><b>Features</b></a> &nbsp;•&nbsp; <a href="#controls"><b>Controls</b></a> &nbsp;•&nbsp; <a href="#how-it-works"><b>How it works</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a>
</p>

<p align="center">
  <img src="docs/images/gameplay.webp" alt="Five rows of aliens above four shields and the player's ship" width="85%" />
</p>

## Overview

This is my version of the arcade classic, written in object-oriented C++ with raylib. Three lives, five rows of fifteen aliens, and they shoot back.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/battle-dark.svg" />
    <img src="docs/animated/battle-light.svg" alt="A ship shoots three aliens while one shield loses blocks and the mystery ship flies past." width="100%" />
  </picture>
</p>

## Features

| Feature | What it does |
| :--- | :--- |
| **Alien formation** | 75 aliens in three types that move together and fire |
| **Breaking shields** | Four shields that lose a small block with every hit |
| **Mystery ship** | A bonus target that sometimes crosses the top of the screen |
| **High score** | Saved between games |

### Scoring

| Target | Points |
| :--- | ---: |
| Alien, lower rows | 100 |
| Alien, middle rows | 200 |
| Alien, top row | 300 |
| Mystery ship | 500 |

## Controls

| Key | Action |
| :--- | :--- |
| Arrow keys | Move in four directions |
| `Space` | Fire |
| `Enter` | Play again after winning or losing |
| `Esc` | Close the game |

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#E7E4FA','primaryTextColor':'#1b1f24','primaryBorderColor':'#3B2F8F','lineColor':'#3B2F8F','edgeLabelBackground':'#ffffff'}}}%%
flowchart LR
    main[main loop] --> Game
    Game --> SpaceShip --> Laser
    Game --> Alien --> Laser
    Game --> MysteryShip
    Game --> Obstacle --> Shield[Shield blocks]
```

Each part of the game is its own class in [`Space Invaders/src`](Space%20Invaders/src). `Game` owns the others, reads the keyboard, checks collisions and keeps the score. Each shield is drawn from a 13 × 23 grid, which is why it breaks bit by bit.

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B14-3B2F8F?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++14" />
  <img src="https://img.shields.io/badge/raylib%205.5-3B2F8F?style=for-the-badge" alt="raylib 5.5" />
</p>

## Getting started

### Play on Windows

1. Download the ZIP from the [latest release](https://github.com/MahmoudNagiubX/Space-Invaders-Game/releases/latest).
2. Extract the whole ZIP.
3. Run `SpaceInvaders.exe`. Keep it next to the other files in the folder.

### Build from source

You need a C++14 compiler and **raylib 5.5**. raylib 5.0 doesn't compile this code, because one drawing function changed.

```bash
git clone https://github.com/MahmoudNagiubX/Space-Invaders-Game.git
cd "Space-Invaders-Game/Space Invaders"
g++ -std=c++14 src/main.cpp src/Game.cpp src/SpaceShip.cpp src/Alien.cpp src/Laser.cpp src/Obastacle.cpp src/Shield.cpp src/MysteryShip.cpp -o SpaceInvaders.exe -lraylib -lopengl32 -lgdi32 -lwinmm
```

On Linux, link with `-lraylib -lGL -lm -lpthread -ldl -lrt -lX11` instead. Run it from the `Space Invaders` folder so that it finds its images, sounds and font.

## Limitations

- The download has no background music. The two tracks in this repository are named after well-known films, so they need to be replaced with free music first.
- There is one level.
- There are no automated tests.

## Credits

Made with [raylib](https://www.raylib.com/). Inspired by the 1978 arcade game Space Invaders, and not connected to its owners.

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
