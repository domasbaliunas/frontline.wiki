# Frontline - Technical Architecture Wiki

## Overview
**Frontline** is a 2D tower defense game built with Godot 4.6. Players strategically place towers to defend against waves of enemies while managing resources and upgrading defenses.

---

## Engine & Tools

### Game Engine
- **Godot 4.6** - Modern, open-source game engine with full 2D/3D support
- **Rendering**: GL Compatibility backend (cross-platform support)
- **Physics**: Jolt Physics engine (Windows D3D12 driver)

### Project Configuration
- **Main Scene**: `Game.tscn` (entry point)
- **Game Name**: Frontline
- **Icon**: SVG-based UI icon
- **Features**: 4.6, GL Compatibility

### Input System
**Custom Input Map** (project.godot):
- `esc` - Pause/menu toggle
- `spawn_basic_tower` (B) - Quick tower placement
- `spawn_sniper_tower` (S) - Sniper tower placement
- `money_factory` (M) - Money generator placement

---

## Project Structure

### scenes - Scene Hierarchy
```
scenes/
├── core/              # Core gameplay scenes
│   ├── Game.tscn          # Main game controller
│   ├── game_map.tscn      # Map/tilemap and wave manager
│   ├── player.tscn        # Player HP/base
│   └── Projectile.tscn    # Tower projectile
├── towers/            # Tower definitions
│   ├── Tower.tscn         # Basic tower
│   ├── SniperTower.tscn   # Long-range tower
│   └── money_factory.tscn # Currency generator
├── enemies/           # Enemy types
│   ├── enemy.tscn         # Standard enemy
│   ├── enemy_weak.tscn    # Low-health variant
│   └── enemy_strong.tscn  # High-health variant
├── ui/                # User interface
│   ├── main_menu.tscn     # Start/title screen
│   ├── pause_menu.tscn    # In-game pause overlay
│   ├── OptionsMenu.tscn   # Settings
│   └── TowerMenu.tscn     # Tower shop/selection
└── audio/             # Music and sound
    ├── Game_music.tscn    # Gameplay background music
    └── MeniuMusic.tscn    # Menu background music
```

### scripts - GDScript Organization
```
scripts/
├── core/
│   ├── game.gd            # Main game controller (pause menu)
│   ├── game_map.gd        # Game loop, tower placement, wave management
│   ├── player.gd          # Player HP tracking and collision detection
│   ├── currency.gd        # Global coin system (autoload singleton)
│   ├── projectile.gd      # Projectile behavior and collision
│   ├── TowerPlacer.gd     # Tower placement/preview logic (autoload)
│   └── MusicController.gd # Audio management
├── towers/
│   ├── tower.gd           # Base tower class (attack, range, targeting)
│   ├── sniper_tower.gd    # Long-range tower variant
│   └── money_factory.gd   # Passive currency generation
├── enemies/
│   └── enemy.gd           # Enemy AI (pathfinding, health, damage popups)
└── ui/
    ├── main_menu.gd       # Menu navigation
    ├── pause_menu.gd      # Game pause control
    ├── optionsMenu.gd     # Settings management
    ├── coins_label.gd     # Currency display binding
    ├── hp.gd              # Player HP display binding
    ├── damage_popup.gd    # Floating damage numbers
    ├── shop_canvas.gd     # Tower shop UI
    └── tower_menu.gd      # Tower selection menu
```

### assets - Game Resources
```
assets/
├── images/
│   ├── towers/         # Tower sprites (basic, sniper, money factory)
│   ├── enemies/        # Enemy sprites (standard, weak, strong, bosses)
│   ├── props/          # Environmental objects (structures, animals)
│   ├── tiles/          # Tileset graphics
│   ├── projectiles/    # Projectile sprites
│   └── ui/             # UI icons and buttons
├── audio/
│   └── music/          # Background tracks
├── data/
│   └── waves.json      # Wave configuration (enemies, counts, timing)
├── fonts/
│   └── Enchanted Land.otf  # Custom UI font
└── shaders/
    └── new_shader.gdshader # Post-processing effects
```

---

## Core Systems

### 1. **Tower System**
**Base Class**: tower.gd

**Tower Types**:
- **Basic Tower** - Balanced damage and attack speed
  - Cost: 100 coins
  - Damage: 25 (base)
  - Attack Speed: 0.75 attacks/second
  
- **Sniper Tower** - High damage, slower fire rate
  - Extended range capability
  - Critical shot mechanics (every 3rd shot = 2x damage)
  
- **Money Factory** - Passive income generator
  - No combat capabilities
  - Generates coins during active wave

**Tower Mechanics**:
- Range visualization (polygon circle)
- Attack timer-based firing system
- Collision detection for placement validation
- Preview mode with green/red range indicators
- Tower footprint detection to prevent overlapping placement

**Tower Data**:
```gdscript
@export var attack_speed: float = 0.75
@export var base_damage: float = 25.0
@export var critical_shot_interval: int = 3
@export var critical_damage_multiplier: float = 2.0
@export var cost: int = 100
```

---

### 2. **Enemy System**
**Base Class**: enemy.gd (extends CharacterBody2D)

**Enemy Types**:
| Type | Health | Speed | Reward | Usage |
|------|--------|-------|--------|-------|
| Standard | 100 | 75 px/s | 10 coins | Early/mid waves |
| Weak | Low | Fast | Low | High-volume waves |
| Strong | High | Slow | High | Late-game waves |

**Enemy Features**:
- **Pathfinding**: PathFollow2D system (follows predefined Path2D)
- **Health System**: Dynamic scale visualization based on HP percentage
- **Damage Mechanics**: Type-based resistances (normal, sniper)
- **Damage Popups**: Floating numbers on hit (configurable colors)
- **Coin Rewards**: Awarded on death
- **Auto-removal**: Disappears when reaching path end

---

### 3. **Wave System**
**Manager**: game_map.gd

**Wave Data Format** (waves.json):
```json
{
  "_wave": 1,
  "enemies": [
    { "type": "standard", "count": 2, "delay": 2.0 }
  ]
}
```

**Wave Flow**:
1. Player clicks "Start Wave" or enables auto-wave
2. Enemies spawn per group with configurable delays
3. All enemies must be defeated before next wave
4. Wave label updates current/total progress
5. Game ends if player HP reaches 0

**Wave Progression**:
- Max 20 waves configurable
- Difficulty scaling through enemy type/count
- Minimum delay between spawns: 0.7 seconds

---

### 4. **Currency System**
**Manager**: currency.gd (Autoload/Singleton)

**Features**:
- Global coin tracking
- Signal system for UI updates (`coins_changed`)
- Add/spend operations
- Starting amount: 10 coins

**Usage**:
```gdscript
Currency.add_coins(50)      # Add coins
Currency.spend_coins(100)   # Deduct coins (if sufficient)
Currency.coins_changed.connect(update_ui)  # Listen for changes
```

---

### 5. **Player/Base System**
**Manager**: player.gd (extends Area2D)

**Mechanics**:
- HP tracking (default: 10)
- Collision detection for enemy reach
- Enemies reaching base inflict 1 HP damage
- Game over when HP ≤ 0
- Visual HP display in UI

---

### 6. **Projectile System**
**Manager**: `projectile.gd`

**Features**:
- Spawned by towers during attack
- Collision-based damage application
- Supports critical hits
- Tower-type tracking (for resistances)
- Visual representation

---

### 7. **UI System**

**Main Menu** (`main_menu.gd`):
- Game start trigger
- Title/splash screen

**Pause Menu** (`pause_menu.gd`):
- In-game pause overlay
- Resume/quit options
- `get_tree().paused` integration

**Shop Canvas** (`shop_canvas.gd`):
- Tower selection display
- Price calculation and visual feedback
- Selected tower type management

**Dynamic UI Bindings**:
- **Coins Label** - Bound to `Currency.coins_changed` signal
- **HP Label** - Bound to `player.hp` changes
- **Wave Label** - Updated via `game_map._update_wave_label()`
- **Damage Popups** - Instantiated on enemy hit with custom styling

---

## Autoload Managers (Singletons)

These systems are globally accessible across all scenes:

| Manager | File | Purpose |
|---------|------|---------|
| `Currency` | currency.gd | Global coin management |
| `MeniuMusic` | MeniuMusic.tscn | Menu background track |
| `GameMusic` | Game_music.tscn | Gameplay background track |
| `TowerPlacer` | TowerPlacer.gd | Tower placement/preview system |

---

## Asset Pipeline

### Sprite Resources
- **Format**: PNG with `.import` metadata
- **Animations**: ChickenAnimation.png, MillAnimation.png (frame-based)
- **Scaling**: Dynamic based on game state

### Audio
- **Format**: MP3 with import metadata
- **BGM Tracks**: Medieval-themed music
- **Playback**: Via MusicController autoload

### Data
- **Wave Configuration**: JSON-based (waves.json)
- **Dynamic Loading**: Runtime parsing in game_map.gd

### UI Assets
- **Icons**: SVG and PNG formats
- **Buttons**: play-button-round-icon.svg, icon.svg
- **Custom Font**: "Enchanted Land.otf" for medieval aesthetic

---

## Game Loop

```
1. _ready() → Load wave data, start music, initialize UI
2. _unhandled_input() → Listen for tower placement clicks
3. place_tower() / place_money_factory() → Validate & spawn
4. Wave start → Spawn enemies per wave.json configuration
5. game_map._process() → Update wave progress, spawn next group
6. Enemy movement → PathFollow2D progress updates
7. Tower attack → Timer-based firing, projectile spawning
8. Collision detection → Enemy/player base, tower/enemy
9. Damage resolution → Health updates, coin rewards
10. Wave completion → Check all mobs eliminated
11. Game over → Player HP ≤ 0
```

---

## Technical Highlights

### Performance Considerations
- **Tower Range**: Collision shapes reused and updated (not recreated)
- **Enemy Pathfinding**: Efficient PathFollow2D system
- **Tower Placement**: Footprint polygon detection prevents CPU-heavy queries
- **Money Factory**: Conditional generation only during active waves

### Best Practices Implemented
- **Autoload Pattern**: Global systems (Currency, Music, TowerPlacer)
- **Signals**: Loose coupling via signal system (coins_changed)
- **Groups**: Organized node management (towers, mobs)
- **Node Organization**: Scene/script structure mirrors logical hierarchy
- **Configuration**: Exportable parameters for balance tuning
- **Type Safety**: GDScript type hints for tower variants

### Extensibility
- **Enemy Types**: Add new variants by duplicating enemy.tscn and modifying exports
- **Tower Types**: Extend tower.gd base class for unique mechanics
- **Wave Scaling**: Modify waves.json to adjust difficulty curve
- **UI Theming**: Custom font and color system for visual customization

---

## Development Notes

### Known Constraints
- Single logical partition for all towers/enemies (no spatial optimization)
- Tower range limited by CircleShape2D precision (64 segments)
- Wave data manually maintained in JSON (no in-game editor)

### Future Optimization Opportunities
- Quadtree spatial partitioning for large tower/enemy counts
- Object pooling for projectiles and damage popups
- Wave data editor UI for non-technical balance changes
- Procedural animation system for tower attacks