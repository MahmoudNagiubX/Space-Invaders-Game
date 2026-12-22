<div align="center">

<img src="docs/images/banner.webp" alt="Space Invaders: 75 aliens, four shields, three lives and one high score to beat" width="100%" />

**My version of the arcade classic, written in object-oriented C++ with raylib.**

<img src="https://img.shields.io/badge/C%2B%2B14-3B2F8F?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++14" />
<img src="https://img.shields.io/badge/raylib-3B2F8F?style=for-the-badge" alt="raylib" />
<img src="https://img.shields.io/badge/Object--oriented%20design-3B2F8F?style=for-the-badge" alt="Object-oriented design" />

[Gameplay](#gameplay) · [Controls](#controls) · [How it works](#how-it-works) · [Build it](#build-it) · [Limitations](#limitations)

</div>

## Gameplay

<img src="docs/images/gameplay.webp" alt="Five rows of aliens above four shields and the player's ship" width="100%" />

You start with three lives against five rows of fifteen aliens. They shoot back, your shields break piece by piece, and a mystery ship sometimes crosses the top of the screen. The best score is saved between games.

| Target | Points |
|---|---:|
| Alien, lower rows | 100 |
| Alien, middle rows | 200 |
| Alien, top row | 300 |
| Mystery ship | 500 |

## Controls

| Key | Action |
|---|---|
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

## Build it

You need a C++14 compiler and **raylib 5.5**. raylib 5.0 doesn't compile this code, because one drawing function changed.

```bash
git clone https://github.com/MahmoudNagiubX/Space-Invaders-Game.git
cd "Space-Invaders-Game/Space Invaders"
g++ -std=c++14 src/main.cpp src/Game.cpp src/SpaceShip.cpp src/Alien.cpp src/Laser.cpp src/Obastacle.cpp src/Shield.cpp src/MysteryShip.cpp -o SpaceInvaders.exe -lraylib -lopengl32 -lgdi32 -lwinmm
```

On Linux, link with `-lraylib -lGL -lm -lpthread -ldl -lrt -lX11` instead. Run it from the `Space Invaders` folder so that it finds its images, sounds and font.

## Limitations

- There is no packaged download. The project includes music tracks named after well-known films, and those need to be replaced with free music first.
- There is one level.
- There are no automated tests.

## Credits

Made with [raylib](https://www.raylib.com/). Inspired by the 1978 arcade game Space Invaders, and not connected to its owners.

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
