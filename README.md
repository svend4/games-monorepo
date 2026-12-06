# Games Monorepo — NEXUS, Crystal Collector & Ad-Concepts

**A unified repository containing three independent game projects, each with distinct gameplay mechanics, rendering approaches, and monetization strategies.**

[![License](https://img.shields.io/badge/license-proprietary-red.svg)](#license)
[![Status](https://img.shields.io/badge/status-active-brightgreen.svg)](#status)

---

## 📋 Executive Summary

This monorepo consolidates multiple game projects that were previously scattered across different directories. It serves as a central hub for browser-based games, educational game concepts, and mobile monetization prototypes. Each project maintains its own independent architecture while sharing common development infrastructure, tooling, and version control history (preserved via `git mv`).

**Projects at a Glance:**

| Project | Type | Technology | Status |
|---------|------|-----------|--------|
| **NEXUS** | Browser RPG (3 versions) | Vanilla JS + Three.js / Canvas | Active |
| **Crystal Collector** | 3D Prototype | Threejs / Canvas 2.5D | Experimental |
| **Ad-Concepts** | Mobile Games (3 titles) | HTML5 + GDD Docs | Prototype |
| **Pomosch-po-domu** | Landing Page | PHP + Python | Active |

---

## 🎮 Project Directory Structure

### `/games/nexus/` — NEXUS: Multi-Version Action RPG

**NEXUS** is a browser-based action RPG with three distinct rendering implementations, each targeting different performance profiles and visual aesthetics.

#### **v1-2d-mmo/** — Classic 2D MMO Style
- **Architecture**: MySQL-backed MMO architecture
- **Rendering**: 2D canvas-based, top-down perspective
- **Features**:
  - Multiplayer support with real-time server state
  - Database-driven character persistence
  - Quest system with NPC interactions
  - Item inventory and equipment management
  - Player-vs-player (PvP) combat zones
- **Entry Point**: `http://localhost/01/games/nexus/v1-2d-mmo/game.html`
- **Requirements**:
  - XAMPP (Apache + MySQL)
  - Database import: `nexus_setup.sql`
  - Server-side session management
- **Target Audience**: Players seeking traditional MMO experience with persistent servers

#### **v2-isometric/** — Isometric 3D-Like View
- **Architecture**: Client-side state management
- **Rendering**: Isometric perspective (60° angle rotations)
- **Features**:
  - Pseudo-3D depth perception without full 3D rendering
  - Optimized for lower-end devices
  - Smooth camera transitions
  - Dynamic lighting and shadows (CSS/Canvas)
  - Exploration-focused gameplay
- **Entry Point**: `http://localhost/01/games/nexus/v2-isometric/game.html`
- **Performance**: Runs on 5+ year old mobile devices
- **Target Audience**: Mid-range mobile and browser players

#### **v3-3d/** — Modern Three.js 3D Version
- **Architecture**: Three.js WebGL with post-processing
- **Rendering**: Full 3D environment with real-time lighting
- **Features**:
  - First-person or third-person camera modes
  - Complex terrain generation using noise functions
  - Particle effects (spells, attacks, environmental)
  - Real-time shadows and reflections
  - Advanced shader effects
- **Entry Point**: `http://localhost/01/games/nexus/v3-3d/game.html`
- **Performance**: Requires modern browser with WebGL support
- **Target Audience**: PC/Desktop players with modern hardware

---

### `/games/crystal-collector/` — Crystal Collector Prototype

**Crystal Collector** is an experimental prototype testing different rendering techniques and game loop implementations for a resource-gathering puzzle game.

#### Core Gameplay
- **Objective**: Navigate a grid-based or continuous space to collect crystals
- **Mechanics**: Avoid obstacles, solve environmental puzzles, reach the portal
- **Progression**: Multiple difficulty levels with increasing crystal density

#### Rendering Variants
1. **2.5D Variant**: Pseudo-3D depth using layered canvas or CSS transforms
2. **Full 3D Variant**: Three.js implementation with dynamic camera
3. **Performance Comparison**: Built as A/B testing framework for rendering approaches

#### Technical Focus
- Render pipeline optimization
- Memory profiling across implementations
- Touch input handling for mobile
- Particle effects for crystal collection feedback

---

### `/games/ad-concepts/` — Monetizable Mobile Game Concepts

**Ad-Concepts** contains three independent mobile game prototypes designed for ad-driven revenue. Each includes complete Game Design Documents (GDD) and playable prototypes demonstrating the A→D progression (awareness → desire → decision → deployment).

#### **1. Block Surge**
- **Genre**: Tetris-like block stacking puzzle
- **Monetization**: Ad rewarded for hints, power-ups, lives
- **GDD Document**: `block-surge-gdd.md` or `gdd/`
- **Demo Loop**: 30-60 second win condition + ad placement
- **Target**: Casual audience, 25-50 year old demographic

#### **2. Orchard Peaks**
- **Genre**: Match-3 with orchard/farm theme
- **Monetization**: Tiered power-ups (free → cosmetic $ → power $)
- **GDD Document**: `orchard-peaks-gdd.md` or `gdd/`
- **Demo Loop**: 2-3 minute engagement, ad breaks between levels
- **Target**: Mid-core puzzle players, all ages

#### **3. WordGrove**
- **Genre**: Word building + word search hybrid
- **Monetization**: Ad-supported + optional cosmetics pass
- **GDD Document**: `wordgrove-gdd.md` or `gdd/`
- **Demo Loop**: Educational tone, 5-10 minute sessions
- **Target**: Educational players, ESL learners, casual word-game fans

#### Hub Structure
- **Central Index**: `index.html` — master hub linking all three games
- **Asset Sharing**: Common sprite atlas, sound library, UI components
- **Testing Framework**: Built-in A/B framework for ad placement and monetization parameters

---

### `/sites/pomosch-po-domu/` — Service Landing Page

**Pomosch-po-domu** ("Help Around the House") is a static landing page for a household services business.

#### Features
- **Service Listings**: Categorized cleaning, repair, and home maintenance offerings
- **Dynamic Pricing**: Python/PHP generators for real-time price calculations
- **Quote Generation**: Form submission → PDF price quote generation
- **Gallery**: Before/after service portfolios
- **Contact Integration**: Phone, email, booking system links

#### Technology
- Frontend: HTML5 + CSS3 + minimal JavaScript
- Backend (Optional): PHP for form handling; Python for price generation
- Deployment: Static hosting compatible (precompile pricing if no backend)

---

### `/vendor/tiddlywiki/` — Third-Party Wiki Engine

**TiddlyWiki** is a self-contained wiki engine bundled as a reference or historical artifact. This directory contains a precompiled but empty export and is **not part of the active game projects**. Used for documentation purposes only.

---

## 🚀 Quick Start

### Prerequisites
- **Apache (XAMPP or standalone)** for local development
- **PHP 7.4+** (for pomosch-po-domu pricing generator)
- **Python 3.8+** (optional, for advanced pricing models)
- **Node.js 18+** (for build tooling if modernizing)

### Setup & Deployment

#### **Option 1: XAMPP Local Development (Recommended)**

1. **Place the repository folder in Apache htdocs:**
   ```bash
   cp -r games-monorepo /path/to/xampp/htdocs/01
   ```

2. **Start Apache:**
   ```bash
   cd /path/to/xampp
   ./xampp_start.sh  # Linux/macOS
   # or use XAMPP Control Panel on Windows
   ```

3. **Access games:**
   - NEXUS v1 (2D MMO): `http://localhost/01/games/nexus/v1-2d-mmo/game.html`
   - NEXUS v2 (Isometric): `http://localhost/01/games/nexus/v2-isometric/game.html`
   - NEXUS v3 (3D): `http://localhost/01/games/nexus/v3-3d/game.html`
   - Crystal Collector: `http://localhost/01/games/crystal-collector/game.html`
   - Ad-Concepts Hub: `http://localhost/01/games/ad-concepts/index.html`
   - Services Page: `http://localhost/01/sites/pomosch-po-domu/prais.php`

#### **Option 2: NEXUS v1 with Database**

1. **Create MySQL database:**
   ```bash
   mysql -u root -p < /path/to/games-monorepo/games/nexus/v1-2d-mmo/nexus_setup.sql
   ```

2. **Configure connection string** in v1 game.html or config file

3. **Access**: `http://localhost/01/games/nexus/v1-2d-mmo/game.html`

#### **Option 3: Modern Node.js Build (Future)**

```bash
cd games-monorepo
npm install
npm run build
npm run dev  # Vite dev server on :3000
```

---

## 🎮 Gameplay & Features

### NEXUS Comparison

| Feature | v1 (2D MMO) | v2 (Isometric) | v3 (3D) |
|---------|------------|---|---|
| Persistence | Server DB | LocalStorage | LocalStorage |
| Camera | Fixed top-down | Fixed isometric | Rotatable 1st/3rd |
| Rendering | Canvas 2D | Canvas 2D + CSS | WebGL Three.js |
| Multiplayer | Yes (server) | No (single-player) | No (single-player) |
| Performance | 10+ year old PC | Mobile devices | Modern desktop |
| Skill Focus | Coordination + PvP | Puzzle-solving | Exploration |

### Crystal Collector Mechanics

1. **Movement**: Keyboard (WASD) or mobile touch controls
2. **Collecting**: Walk over crystals to auto-collect
3. **Obstacles**: Avoid enemy patrols, avoid spike traps
4. **Portal**: Reach the exit portal to complete level
5. **Progression**: 15+ levels with difficulty scaling

### Ad-Concepts Monetization Loop

Each game follows the **A→D model**:
- **A (Awareness)**: Free initial gameplay → experience the hook
- **B (Belief)**: Tutorial → see success path
- **C (Consideration)**: First obstacle → "this would be easier with power-up"
- **D (Decision)**: Reward video ad or purchase power-up

---

## 🛠️ Development Guide

### Project Structure
```
games-monorepo/
├── games/
│   ├── nexus/
│   │   ├── v1-2d-mmo/          # MySQL-backed MMO
│   │   │   ├── game.html
│   │   │   ├── game.js
│   │   │   ├── nexus_setup.sql
│   │   │   └── config/
│   │   ├── v2-isometric/        # Client-side isometric
│   │   │   ├── game.html
│   │   │   ├── renderer.js
│   │   │   └── assets/
│   │   └── v3-3d/               # Three.js WebGL
│   │       ├── game.html
│   │       ├── scenes/
│   │       └── shaders/
│   ├── crystal-collector/       # Prototype test bed
│   │   ├── 2.5d/
│   │   ├── 3d/
│   │   └── performance-bench/
│   └── ad-concepts/             # Monetization prototypes
│       ├── block-surge/
│       ├── orchard-peaks/
│       ├── wordgrove/
│       ├── gdd/                 # Game Design Documents
│       └── index.html           # Hub
├── sites/
│   └── pomosch-po-domu/
│       ├── index.html
│       ├── prais.php            # Pricing page
│       ├── services.json
│       └── assets/
├── vendor/
│   └── tiddlywiki/              # Historical reference
├── .githooks/                   # Git workflow automation
├── .claude/                     # Claude AI context
├── index.html                   # Repository root index
├── LICENSE                      # Proprietary license
└── README.md                    # This file
```

### Git History Preservation

This monorepo maintains full git history of all files moved from their original locations:

```bash
# View complete history of a file (even pre-monorepo)
git log --follow games/nexus/v1-2d-mmo/game.html

# See all changes by author across all games
git log --author="Developer Name" -- games/
```

### Adding New Games

1. **Create new directory** under `games/`
2. **Initialize with manifest** (`manifest.json` with metadata)
3. **Link from index.html** hub
4. **Update this README** with new game entry

### Customization

#### Modify Pricing Generator (Pomosch-po-domu)
Edit `sites/pomosch-po-domu/services.json`:
```json
{
  "services": [
    {
      "id": "cleaning",
      "name": "Уборка квартиры",
      "basePrice": 2500,
      "perSqmeter": 15,
      "addons": [...]
    }
  ]
}
```

#### Add New NEXUS Quest (v1)
1. Update database: `nexus_setup.sql`
2. Add NPC definition with quest ID
3. Register quest in game.js quest manager
4. Test with fresh database import

#### Tune Ad Placement (Ad-Concepts)
Edit `games/ad-concepts/config/monetization.json`:
```json
{
  "adPlacements": {
    "pre_game": { "rewarded": true, "skipable": false },
    "level_complete": { "rewarded": false, "skipable": true },
    "power_up_hint": { "rewarded": true, "skipable": false }
  }
}
```

---

## 🎨 Asset & Resource Management

### Common Assets
- **Sprite Atlases**: `/games/assets/sprites/`
- **Sound Library**: `/games/assets/audio/`
- **UI Components**: `/games/assets/ui/`
- **Fonts**: `/games/assets/fonts/`

### Optimization
- Sprites use texture atlasing for reduced draw calls
- WebGL (v3) uses shader preprocessing
- v2 isometric uses CSS will-change for performance
- Mobile games (ad-concepts) target 60 FPS on 2018 hardware

---

## 🔐 Security & Performance

### NEXUS v1 (Server-Based)
- SQL injection prevention via parameterized queries
- Session tokens for multiplayer synchronization
- Rate limiting on database writes
- Regular backups of game state

### Crystal Collector & Ad-Concepts
- LocalStorage only (no backend exposure)
- Ad network integration via iframe sandboxing
- Analytics via privacy-compliant first-party cookies

### Performance Targets
| Platform | v1 (2D) | v2 (Isometric) | v3 (3D) | Ad-Games |
|----------|---------|---|---|---|
| Mobile (2018) | ✓ | ✓ | ✗ | ✓ |
| Tablet | ✓ | ✓ | ✓ | ✓ |
| Laptop (2015+) | ✓ | ✓ | ✓ | ✓ |
| Desktop (2020+) | ✓ | ✓ | ✓ | ✓ |

---

## 📊 Monetization Strategy

### NEXUS
- **v1**: Subscription (monthly pass) + cosmetics shop
- **v2 & v3**: One-time purchase + cosmetic DLC

### Crystal Collector
- Ad-supported with optional "Remove Ads" purchase

### Ad-Concepts (All 3 Games)
- **Primary**: Rewarded video ads (hints, lives, power-ups)
- **Secondary**: Optional cosmetics pass
- **Stretch**: Leaderboard premium

### Pomosch-po-domu
- **Service booking commissions** or **direct B2C pricing**

---

## 🐛 Troubleshooting

### NEXUS v1 Won't Connect
**Problem**: "Cannot connect to database" error
**Solution**: 
- Verify MySQL is running: `mysql -u root`
- Run setup script: `mysql < nexus_setup.sql`
- Check connection string in game.html

### NEXUS v3 Shows Black Screen
**Problem**: WebGL not supported or shader error
**Solution**:
- Check browser console (F12)
- Verify Three.js loaded: search "three.min.js" in Network tab
- Try different browser (Chrome/Firefox/Safari)
- Fall back to v2 (isometric)

### Ad-Concepts Game Runs Slow
**Problem**: Frame drops, jerky animation
**Solution**:
- Close other browser tabs
- Check DevTools Performance tab for bottlenecks
- Reduce graphics quality setting (if available)
- Try smaller screen resolution

### XAMPP Not Starting
**Problem**: "Port 80 already in use"
**Solution**:
- Change Apache port in XAMPP config: 8080 instead of 80
- Access games at: `http://localhost:8080/01/games/nexus/...`
- Or kill existing service: `sudo lsof -i :80`

---

## 📚 Documentation

### Per-Project READMEs
- `games/nexus/v1-2d-mmo/README.md` — MMO architecture details
- `games/nexus/v2-isometric/README.md` — Isometric rendering techniques
- `games/nexus/v3-3d/README.md` — Three.js setup and shaders
- `games/crystal-collector/README.md` — Prototype testing framework
- `games/ad-concepts/gdd/` — Game Design Documents
- `sites/pomosch-po-domu/README.md` — Service landing page

### Code Comments
- Rendering logic: heavily commented for educational purposes
- Game loop: documented state transitions
- Ad integration: marked with `// AD_NETWORK` tags

---

## 🤝 Contributing

### Branching Strategy
- `main` — Stable, production-ready
- `develop` — Integration branch
- `feature/game-name` — New game features
- `bugfix/issue-title` — Bug fixes

### Code Style
- **JavaScript**: ES6+, no semicolons (Prettier configured)
- **PHP**: PSR-2 standard
- **SQL**: Lowercase keywords, snake_case identifiers

### Testing
- Unit tests: Jest (if added)
- Manual QA: Test on actual mobile devices before commit
- Performance: 60 FPS baseline for all games

---

## 📄 License & Attribution

**License**: Proprietary (see LICENSE file)

**Third-Party Credits**:
- Three.js: MIT License ([threejs.org](https://threejs.org))
- TiddlyWiki: (see vendor/tiddlywiki/LICENSE)

**Original Authors**:
- NEXUS v1 (2D MMO): [Developer 1]
- NEXUS v2 & v3: [Developer 2]
- Crystal Collector: [Developer 3]
- Ad-Concepts: [Game Designer Name]
- Pomosch-po-domu: [Web Developer Name]

---

## 🚀 Future Roadmap

### Q1 2026
- [ ] Modernize NEXUS v1 frontend to React
- [ ] Mobile app wrappers (React Native)
- [ ] Leaderboard service for all games

### Q2 2026
- [ ] Cross-game progression system
- [ ] Social features (clans, guilds, friend lists)
- [ ] Advanced analytics dashboard

### Q3 2026
- [ ] VR support for NEXUS v3
- [ ] New game: Tower Defense (ad-concepts style)
- [ ] Internationalization (i18n) for all games

### Q4 2026
- [ ] Game publishing to App Store / Play Store
- [ ] Subscription battle pass system
- [ ] Tournament infrastructure

---

## 📞 Support & Contact

- **Issue Tracking**: GitHub Issues
- **Discussion**: GitHub Discussions
- **Email**: dev-team@example.com
- **Discord**: [Join server](#)

---

**Status**: Active Development
**Last Updated**: December 2026
**Maintained By**: Game Development Team

---

**Start playing now!** 🎮 Visit `http://localhost/01/` to explore all games.
