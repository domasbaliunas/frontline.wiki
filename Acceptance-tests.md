# Frontline - Acceptance Tests

> Test environment: Godot 4.6, Windows 11

Below are categories of each major feature.

Each category:
- contains small test cases that are to be verified.
- will be tested by one person from the team and indicated by the Tester field.
    - Passing test cases are indicated by a checkmark in the checkbox.
    - Failing test cases have an empty checkbox.
- has a field Status which indicates the status of testing
    - WIP means work in progress
    - PASS means all the cases passed
    - FAIL means some of the cases failed

## Main menu

> Tester: Domas
>
> Status: PASS

- [x] Music starts playing upon opening the game
- [x] `New game` button opens the game map
- [x] `Options` button opens the options menu
- [x] `Exit game` button closes the game window
- [x] Background photo is displayed with the game title  

## Options menu

> Tester: Nojus
>
> Status: PASS

- [x] Pressing `Mute` turns off all audible sound for the game
- [x] Pressing `Unmute` causes game sounds to be audible
- [x] Moving the volume slider changes the audible game volume accordingly
- [x] Disabling `Screen animations` causes game map objects to be unanimated
- [x] Disabling `Entities animations` stops tower projectiles from being rendered on the screen
- [x] Disabling `Damage popup` stops rendering damage done to enemies popups
- [x] Disabling `Wave complete popup` stops the "Wave complete" text from appearing after a wave is defeated during 1x speed

## Shop System

> Tester: Tautvydas
>
> Status: WIP

### Opening and Closing the Shop
- [ ] A Shop button is displayed on the right middle side of the screen
- [ ] Clicking the button opens a popup menu on the right side
- [ ] When the Shop is open, it can be closed using the inverted arrow button

### Available Towers
The Shop contains the following towers:
- [ ] ``Tower``
- [ ] ``Money Factory``
- [ ] ``Sniper Tower``

### Purchasing Rules
- [ ] A tower can only be purchased if the player has enough money
- If the player has sufficient funds:
  - [ ] The tower is selectable
  - [ ] The purchase can be completed
- If the player does not have enough money:
  - [ ] The tower option is disabled (unselectable)
  - [ ] The player cannot purchase it

### Economy Behavior
- Purchasing a tower ``reduces the player’s money`` by the tower’s price

### Tower Pricing
- [ ] The ``Tower`` costs 10 coins
- [ ] The ``Money Factory`` costs 100 coins
- [ ] The ``Sniper Tower`` costs 50 coins

## Tower Selection Popup Menu

> Tester: Dovydas
>
> Status: PASS

### Selecting a Tower
- [x] Left mouse button click on a tower, selects it

### Popup Window
- [x] A square UI window appears when a tower is selected
- [x] The window displays the tower information
- [x] A button that sells the selected tower for 70% of its value

### Tower Information Display

#### Tower and Sniper Tower
- [x] Displays:
  - ``Tower: (name)``
  - ``Damage: (damage)``
  - ``Range: (range)``

#### Money Factory
- [x] Displays:
  - ``Tower: (name)``
  - ``Money/Minute: (money per minute)``

## Hit Point counter

> Tester: Domas
>
> Status: WIP

### Trigger Condition
- [ ] Hit point loss counter is triggered each time an enemy reaches the end of the path
- [ ] The player loses life when this happens

### Visual Feedback
- [ ] The screen flashes red when life is lost
- [ ] The effect is clearly visible to indicate damage taken

### Animation
- [ ] A fast appearing and disappearing animation is used
- [ ] Total animation duration is ``500 ms``

### Damage by enemy type
- [ ] Standard enemy takes away 1 HP when the enemy reaches the end of the path
- [ ] Weak enemy takes away 2 HP when the enemy reaches the end of the path
- [ ] Strong enemy takes away 5 HP when the enemy reaches the end of the path
- [ ] Boss enemy takes away all HP when the enemy reaches the end of the path

## Currency System

> Tester: Nojus
>
> Status: PASS

### Currency Display
- [x] Current currency is displayed at the top-left corner of the screen
- [x] A coin icon is shown next to the currency amount
- [x] The starting currency is ``10 coins``

### Earning Currency
- [x] The player earns coins by defeating enemies

### Enemy Rewards
- [x] ``Normal (Villager)`` gives 5 coins
- [x] ``Weak (Pig) `` gives 10 coins
- [x] ``Strong (Tractor)`` gives 15 coins

### Selling Towers
- [x] Selling a tower refunds 70% of its original cost
- Refund values:
  - [x] ``Tower`` → 7 coins (70% of 10)
  - [x] ``Money Factory`` → 70 coins (70% of 100)
  - [x] ``Sniper Tower`` → 35 coins (70% of 50)

## Pause Menu

> Tester: Tautvydas
>
> Status: WIP

### Activation
- [ ] Pressing ``Esc`` pauses the game
- [ ] Clicking the gear icon in the top-right corner pauses the game

### Pause Behavior
- [ ] Enemy movement is stopped
- [ ] Tower shooting is stopped
- [ ] All game sounds are paused
- [ ] Background music is paused

### Closing the Pause Menu
- [ ] Pressing ``Esc`` closes the pause menu
- [ ] Clicking ``Resume`` closes the pause menu

### Menu Options
- The pause menu contains the following buttons:
- [ ] ``Resume`` continues the game from the paused state
- [ ] ``Restart`` restarts the level from the beginning
- [ ] ``Main Menu`` returns the player to the main menu

## Boss System

> Tester: Dovydas
>
> Status: FAIL

### Spawn Conditions
- [x] The boss appears after all 20 waves are successfully completed

### Boss Stats and Behavior
- [x] The boss has ``50,000`` health points
- [x] The boss moves slowly across the map
- [ ] The boss completes the entire path in ``3 minutes``
- [x] When the boss health reaches ``0``, it dies and is removed from the map

### Boss Health UI
- [x] A ``progress bar`` style health bar is displayed
- [x] The health bar is positioned at the top of the screen
- [x] The remaining health is shown as a percentage
- [x] The remaining health is also displayed as a numeric value
- [x] The health bar color is red
- [x] The health bar disappears when the boss is defeated

### Boss Death Conditions
- [x] The boss is considered defeated when its health reaches ``0``

### Death Animation
- [x] A skull animation appears at the boss death location
- [x] The animation appears within ``70 ms`` after the boss dies
- [x] The skull animation is visible for ``2.5 seconds``
- [x] After the duration, the animation disappears within ``50 ms``
- [x] The skull sprite is ``25% larger`` than the boss sprite (width and height)
- [x] The animation only appears at the exact boss death location
- [x] The animation is triggered only when the boss is defeated

## Victory Screen

> Tester: Domas
>
> Status: PASS

### Win and Lose Conditions
- [x] The player wins the game when the boss is defeated
- [x] The player loses the game when their lives reach ``0``

### Game State on Victory
- [x] All projectiles are removed from the scene
- [x] The following UI elements are removed:
  - [x] ``Game Start`` / ``Auto Start`` buttons and their labels
  - [x] ``Settings Menu`` button
  - [x] ``Shop`` button
- [x] If the tower menu is open, it is closed

### Victory Screen Appearance
- [x] The victory screen appears in the center of the screen
- [x] The text ``Victory!`` is displayed
- [x] Font style is ``medieval``
- [x] Font color is ``yellow`` with a ``black outline``

### Visual Effects
- [x] Confetti is emitted from both the left and right sides of the screen
- [x] Confetti falls downward
- [x] Confetti is removed from the scene when it leaves the visible screen area

### Menu Navigation
- [x] The victory screen contains a ``Menu`` button
- [x] Clicking ``Menu`` returns the player to the main menu

## Game Over Screen

> Tester: Nojus
>
> Status: PASS

### Lose Condition
- [x] The game is lost when player lives reach ``0``
- [x] The game does not continue after losing

### Pre-Game Over Behavior
- [x] All enemies are stopped
- [x] All projectiles are removed from the scene
- The following UI elements are hidden:
  - [x] ``Shop``
  - [x] ``Tower Menu``
  - [x] ``Start`` button
  - [x] ``Auto Start`` button
  - [x] ``Speed Control`` button
  - [x] ``Settings`` button
- Screen effects:
  - [x] Screen becomes ``50% transparent red`` within ``100 ms``
  - [x] Screen returns to normal within ``200 ms``

### Game Over Dialog Appearance
- [x] A ``500x300 px`` dialog appears on the screen
- [x] The dialog is centered on the screen
- [x] The dialog displays the text ``Game Over``
- [x] Font style is ``medieval``
- [x] Font color is ``red``
- [x] Text outline is ``black`` with ``4 px`` thickness

### Game Over Dialog Buttons
- The dialog contains the following buttons:
- [x] ``Restart`` starts the game from the initial state (wave 1)
- [x] ``Menu`` returns the player to the main menu

## Auto Wave Button

> Tester: Tautvydas
>
> Status: WIP

### Button Appearance
- [ ] The ``Auto Wave`` button is located at the bottom-left corner of the screen
- [ ] The button is ``yellow``
- [ ] The button is the same size as the ``Wave Start`` button
- [ ] The button contains a ``lightning icon``

### Button States
- [ ] The button has ``On/Off`` states
- On State:
- [ ] The button has a subtle ``glow effect``
- [ ] The glow visually distinguishes it from the Off state
- Off State:
- [ ] The button has no glow effect

### Functionality
- [ ] When ``On``, enemy waves start automatically without player input
- [ ] The player does not need to press the ``Wave Start`` button

## 2x Speed Button

> Tester: Dovydas
>
> Status: PASS

### Button Placement
- [x] The button is placed next to the ``Wave Start`` button

### Button Appearance
- [x] The button displays ``1x`` when in Off state
- [x] The button displays ``2x`` when in On state

### Button States
- [x] The button has ``On/Off`` states
- On State
- [x] The game speed is increased to ``2x``
- [x] The button has a subtle ``glow effect``
- Off State
- [x] The game runs at normal speed (``1x``)
- [x] The button has no glow effect

### Functionality
- [x] Pressing the button toggles between ``1x`` and ``2x`` game speed

## Wave Start Button

> Tester: Domas
>
> Status: PASS

### Button Appearance
- [x] A ``green`` ``Wave Start`` button is displayed on the screen
- [x] The button contains a ``play icon``

### Game Start Behavior
- [x] The game does not start until the player presses the ``Wave Start`` button

### During Wave
- [x] Once a wave has started, the button cannot be pressed again during the wave
- [x] The button is disabled while a wave is active

### Between Waves
- [x] After a wave is completed, the game does not continue automatically
- [x] The player must press the ``Wave Start`` button again, or the ``Auto Wave`` button to begin the next wave

## Wave System

> Tester: Nojus
>
> Status: PASS

### Wave Progression
- [x] The game starts at ``Wave 1``
- [x] The player progresses to the next wave after defeating all enemies in the current wave

### Wave Counter UI
- [x] A wave counter is displayed on the screen
- [x] The format is: ``current wave / total waves`` (e.g., ``1/20``)

### Total Waves
- [x] There are ``20 waves`` in total
- [x] Each wave becomes progressively more difficult

### Boss Trigger
- [x] After completing all ``20 waves``, a boss appears

## Wave System

> Tester: Tautvydas
>
> Status: WIP

### Wave Progression
- [ ] The game starts at ``Wave 1``
- [ ] The player progresses to the next wave after defeating all enemies in the current wave

### Wave Counter UI
- [ ] A wave counter is displayed on the screen
- [ ] The format is: ``current wave / total waves`` (e.g., ``1/20``)

### Total Waves
- [ ] There are ``20 waves`` in total
- [ ] Each wave becomes progressively more difficult

### Boss Trigger
- [ ] After completing all ``20 waves``, a boss appears

### Wave Progress Bar
- [ ] A progress bar is displayed during the entire wave

### Progress Calculation
- [ ] Progress is calculated based on the total health of all enemies in the wave (not enemy count)
- [ ] The progress bar updates when enemies take damage
- [ ] When all enemies reach ``0`` health, the progress bar shows ``100%``

### Behavior Between Waves
- After a wave ends, if the next wave is not started immediately:
  - [ ] The progress bar remains visible for ``2 seconds``
  - [ ] After that, it is hidden
- [ ] When a new wave starts, the progress bar is recalculated from the beginning

### Constraints
- [ ] The progress bar never exceeds ``100%``
- [ ] The progress bar never goes below ``0%``

### Visuals
- [ ] The progress bar background color is ``green``
