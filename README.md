# Galaxy Defender - Space Shooter

Galaxy Defender is a complete Python 3 arcade space shooter built with Pygame Community Edition. It is designed as a polished semester project: modular, object-oriented, beginner-friendly, and resilient when external images, sounds, or fonts are missing.

## Features

- Animated main menu with moving star background
- Smooth spaceship movement with Arrow Keys or WASD
- Laser weapons: normal, double, triple, and rapid fire
- Three enemy classes with distinct speed, health, movement, and attacks
- Boss battles every 5 levels with multiple attack patterns
- Temporary power-ups: Shield, Health Pack, Double Damage, Triple Shot, Speed Boost, and Coin Magnet
- Coins, upgrades, and between-level shop
- Score, high score, level, lives, health, coins, timers, and run statistics
- JSON high-score storage in `data/highscores.json`
- Particle effects for explosions, impacts, engine flames, and coin collection
- Pause menu, high-score screen, controls screen, about screen, and game-over screen
- Graceful fallbacks for missing assets using generated shape graphics and silent sound placeholders

## Installation

1. Install Python 3.10 or newer.
2. Open a terminal in the `GalaxyDefender` folder.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the game:

```bash
python main.py
```

## Controls

- Move: Arrow Keys or WASD
- Shoot: Space
- Pause: ESC
- Menu selection: Mouse click
- Power-ups: fly into falling icons to activate temporary abilities

## Screenshots

Add screenshots here after running the game:

- `assets/images/screenshot-menu.png`
- `assets/images/screenshot-gameplay.png`
- `assets/images/screenshot-boss.png`
- `assets/images/screenshot-shop.png`

## Folder Structure

```text
GalaxyDefender/
|
├── main.py
├── settings.py
├── game.py
├── player.py
├── enemy.py
├── boss.py
├── bullet.py
├── powerups.py
├── particles.py
├── ui.py
├── assets.py
├── save.py
├── utils.py
├── requirements.txt
├── README.md
|
├── assets/
|   ├── images/
|   ├── sounds/
|   ├── fonts/
|
├── data/
|   └── highscores.json
```

## Project Notes

The game does not require any external media files. You can add optional `.wav` sound effects or `.ogg` music to `assets/sounds/` using these filenames:

- `shoot.wav`
- `explosion.wav`
- `click.wav`
- `powerup.wav`
- `coin.wav`
- `background.ogg`
- `boss.ogg`

If these files are absent, the game still runs normally.

## Future Improvements

- Add hand-drawn sprite sheets and themed audio
- Add named player profiles
- Add difficulty selection
- Add more boss attack patterns
- Add persistent upgrade progression
- Add controller support
