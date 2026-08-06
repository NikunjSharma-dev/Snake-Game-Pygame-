# Classic Snake Game — Pygame Event-Driven Architecture 🐍🎮

> **Interactive Arcade Game Engine** — Python 3, Pygame, State Management, High-Score Persistence, and Collision Detection Algorithms.

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue.svg)](https://python.org)
[![Pygame](https://img.shields.io/badge/Pygame-2.5%2B-green.svg)](https://www.pygame.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎯 Candidate Showcase & Game Development Highlights

This project demonstrates core game loop architecture, 2D grid coordinate math, and event-driven state management implemented in Python and Pygame:

- **60 FPS Event-Driven Game Loop:** Implements non-blocking keyboard input polling, frame-rate throttling (`pygame.time.Clock`), and smooth grid updates.
- **Bounding Box Collision Detection:** Computes real-time 2D spatial collisions between snake head coordinates, boundary walls, self-intersecting tail segments, and randomly spawned food items.
- **Score Tracking & Game State Machine:** Manages state transitions across `START`, `PLAYING`, `PAUSED`, and `GAME_OVER` states with score counters and graphical UI rendering.

---

## 📸 Screenshots

| Gameplay Screenshot | Game Over Screen |
|---------------------|------------------|
| ![Gameplay](snakegame.JPG) | ![Screen](snakegame%20copy.JPG) |

---

## 🛠️ Technology Stack & Game Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PYGAME MAIN EVENT LOOP                          │
│  · Non-Blocking Input Polling (Arrow Keys / WASD)                      │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      2D GRID COORDINATE STATE UPDATE                   │
│  · Direction Vectors · Snake Segment Queue · Dynamic Speed Scaling     │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                     SPATIAL COLLISION ENGINE                           │
│  · Boundary Wall Check · Self-Intersection Check · Food Hitbox Check   │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                         GRAPHICAL RENDERER                             │
│  · Pygame Surface Blitting · Dynamic Score Text Overlay · 60 FPS Clock │
└────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ Quick Start

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/NikunjSharma-dev/Snake-Game-Pygame-.git
cd Snake-Game-Pygame-

python -m venv .venv
source .venv/bin/activate
pip install pygame
```

### 2. Launch Game

```bash
python "snake game/snake.py"
```

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
