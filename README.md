# Space Platformer 🚀

A Python-based space shooter built with Pygame.

The browser-playable edition is in [`index.html`](index.html). It runs without installing Python or Pygame.

Pilot your spacecraft through an asteroid field, destroy incoming obstacles, fight increasingly powerful bosses, and compete for the highest score.

## Features

- Custom-designed spacecraft and animated asteroid field
- Asteroids that break into smaller fragments
- Higher scores for destroying smaller asteroids
- Progressive boss encounters with health bars
- Enemy projectiles and collision detection
- Particle explosion effects
- Synthesized sound effects and original looping space music
- Wider landscape playfield on PCs, with touch controls hidden
- Portrait playfield and four-way touch controls on phones
- Persistent top-five high-score leaderboard

## Requirements

- Python 3
- Pygame

Install Pygame:

```bash
pip install pygame
```

## How to Run

Download or clone this repository.

Run the game:

```bash
python space_platformer.py
```

## Controls

| Input | Action |
|---|---|
| Arrow keys or WASD | Move in four directions |
| Left Shift | Fire |
| Right Mouse Button | Fire |
| Four-way touch pad | Move on touch devices |
| Touch FIRE button | Fire on touch devices |
| Space after game over | Restart |

The PC layout shows a wider play area and hides the touch controls. Phones use the portrait layout and show the four-way pad and FIRE button. In the browser edition, click or tap after game over to restart. Press Escape to exit the Python game.

## Audio

The Python edition generates its own music and sound effects. The browser edition currently runs silently. Optional sound files can be placed beside the Python file:

- `explode.wav`
- `boss.wav`

The game can continue without these files.

## High Scores

The top five scores are saved locally in `highscores.txt` beside the game file.

## Technology

- Python
- Pygame
- Procedural audio generation
- Object-oriented game concepts and game-loop programming
- Collision detection and physics

---

**Project:** Space Platformer  
**Developer:** Brandon Taylor
