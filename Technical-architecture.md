# Frontline - Technical Architecture Wiki

## Overview
**Frontline** is a 2D tower defense game built with Godot 4.6 and scripted in GDScript. Players place towers, stop enemy waves, and manage coins between waves.

## Engine & Configuration
- **Engine**: Godot 4.6 (features set to 4.6)
- **Rendering**: GL Compatibility (`gl_compatibility`, Windows driver `d3d12`)
- **Physics**: Jolt Physics
- **Main scene**: `Game.tscn`
- **Resolution**: 1920x1080 window override, `canvas_items` stretch mode

## Project Layout (Simplified)
```
scenes/   # Playable scenes (gameplay, towers, enemies, UI, audio)
scripts/  # Gameplay logic grouped by feature
assets/   # Art, audio, fonts, shaders, and waves.json
```

## Core Systems

### Towers
- **Base**: `tower.gd`
- **Types**: basic (balanced), sniper (high damage, slower fire), money factory (passive income)
- **Placement**: preview with range ring and collision checks to prevent overlap
- **Combat**: timer-driven attacks and projectile spawning

### Enemies
- **Base**: `enemy.gd` (CharacterBody2D)
- **Movement**: PathFollow2D along a Path2D
- **Combat**: HP, resistances, hit feedback, and coin rewards on death

### Waves
- **Manager**: `game_map.gd`
- **Data**: `assets/data/waves.json` defines enemy groups and spawn delays
- **Flow**: spawns until wave is cleared, then advances to the next

### Currency
- **Manager**: `currency.gd`
- **Features**: global coin total, add/spend operations, UI updates via signal

### Player/Base
- **Manager**: `player.gd`
- **Behavior**: tracks base HP, loses HP when enemies reach the end

### Projectiles
- **Manager**: `projectile.gd`
- **Behavior**: collision-based damage, supports crits and tower damage type

### UI
- **Scenes**: main menu, pause menu, options, tower shop, in-game HUD
- **Bindings**: coins, HP, wave progress, and damage popups

## Assets & Data
- **Sprites**: PNGs for towers, enemies, tiles, and UI
- **Audio**: MP3 background tracks in `assets/audio/music`
- **Font**: Enchanted Land for UI styling
- **Wave config**: JSON in `assets/data/waves.json`