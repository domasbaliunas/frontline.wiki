# Frontline - Acceptance Test Checklist

> **Quick Reference for QA Testing**
> 
> Test environment: Godot 4.6, Windows 11
> Date: 2026-04-20
> Tester: Domas

---

## CRITICAL PATH TESTS (MUST PASS)

### Game Startup & Flow
- [x] Game launches without errors
- [x] Main Menu displays with all buttons functional
- [x] "New Game" loads gameplay scene
- [x] Starting coin balance is 10

### Core Mechanics
- [x] Tower placement preview shows green (valid) or red (invalid)
- [x] Tower successfully places and deducts coins
- [x] Tower attacks closest enemy
- [x] Basic Tower deals 25 damage, Sniper Tower deals ~100 damage
- [x] Critical hits occur every 3 shots (2x damage multiplier)
- [x] Damage popups appear (white=normal, yellow=crit, red=kill)

### Wave System
- [x] Wave 1 spawns 2 standard enemies
- [x] Enemies follow path to goal
- [x] All enemies defeat triggers wave completion
- [x] Wave counter increments (Wave 1 of 20, etc.)
- [ ] Manual wave button can start next wave

### Player Survival
- [x] Player starts with full HP
- [x] Enemy reaching goal decreases HP by 1
- [x] Enemy disappears after reaching goal
- [ ] Game Over triggers when HP ≤ 0

### Pause System
- [x] ESC key pauses game
- [x] Pause Menu displays with Resume/Restart/Main Menu options
- [x] Resume button unpause game correctly
- [x] Game state preserved across pause/resume cycles

---

## FUNCTIONAL TESTS

### Currency Management
- [x] Coins update on tower purchase (deduct)
- [x] Coins update on enemy kill (add reward)
- [x] Insufficient coins prevents tower purchase
- [x] Coin label always displays current balance

### Tower Types
- [x] Basic Tower: 10 coins, 25 dmg, normal range ✓
- [x] Sniper Tower: 50 coins, 100 dmg, infinite range ✓
- [x] Money Factory: 100 coins, generates income ✓
- [x] Tower statistics visible in Tower Menu

### Tower Interactions
- [x] Click tower to view stats and range circle
- [x] Sell button refunds 70% of tower cost
- [x] Tower Menu closes on outside click
- [x] Multiple towers attack same target (closest)

### Enemy System
- [x] Weak enemies spawn in waves 5+
- [x] Strong enemies spawn in waves 7+
- [x] Enemy sprites scale with health (visual feedback)
- [x] Enemies don't clip through towers/obstacles

### Money Factory
- [x] Money Factory generates 10 coins every 10 seconds during wave
- [x] Income stops when wave ends
- [x] Income pauses when game paused
- [x] Multiple Money Factories stack income

### UI & Menus
- [x] Shop opens/closes smoothly
- [x] Shop buttons show tower icons and costs
- [x] Wave button highlights in green when ready
- [x] Auto-wave toggle button highlights in yellow when active
- [x] HP label displays current player health
- [x] All UI elements remain visible and functional

### Error Handling
- [x] Invalid tower placement is rejected (red preview)
- [x] No coins deducted on failed placement
- [x] Rapid tower placements don't cause crashes
- [x] Game handles 0 coins gracefully

---

## ADVANCED TESTS

### Wave Progression
- [x] Wave 1: 2 standard enemies spawn at 2s intervals ✓
- [x] Wave 2: 4 standard enemies spawn at 2s intervals ✓
- [x] Wave 3: 6 standard enemies spawn at 1.5s intervals ✓
- [x] Wave 5: Mixed enemy types (weak/standard/weak) ✓
- [x] Wave 7: Mixed enemy types (standard/weak/strong/weak) ✓
- [x] All 20 waves load without errors ✓

### Complete Game Loop
- [x] Can play from New Game → Wave 3 completion
- [x] Coins accumulate correctly through kills and Money Factory
- [x] Can buy additional towers mid-game
- [x] Wave progression feels smooth and natural

---

## MENU & NAVIGATION TESTS

- [x] Main Menu: All buttons (New Game, Options, Quit) work
- [x] Options Menu: Can navigate and return to Main Menu
- [ ] Pause Menu: Can restart game (coins reset to 10)
- [x] Pause Menu: Can return to Main Menu
- [x] ESC key toggles pause on/off during gameplay

---

## EDGE CASE TESTS

- [x] Player with 0 coins cannot buy tower ✓
- [x] Tower in preview doesn't block path placement ✓
- [x] Selling tower right after placement works ✓
- [x] Placing towers very close together works ✓
- [x] All enemies destroyed except one, wave completes ✓

---

## SIGN-OFF CHECKLIST

**Commit on which testing occurred**: commit 8200ffc9f67c7dd9208825a9d2d7253718c66a9b

### Overall Status
- [ ] **PASS** - All critical path tests passed, game is production-ready
- [x] **PASS WITH NOTES** - Minor issues found, documented below
- [ ] **FAIL** - Critical issues found, game not ready for release

### Critical Issues Found (if any)
```
1. Wave start button doesn't work, only auto wave start works for advancing between waves.
2. Game over doesn't immediately stop the game and delete enemies instead it lets the current enemies pass and then restricts access to the next wave. A follow up task is needed.
```

### Minor Issues / Suggestions
```
1. Starting balance resets if you restart game or go back to main menu and press new game again.
```
