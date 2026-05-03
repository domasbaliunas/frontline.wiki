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
> Status: WIP

- [ ] Music starts playing upon opening the game
- [ ] `New game` button opens the game map
- [ ] `Options` button opens the options menu
- [ ] `Exit game` button closes the game window
- [ ] Background photo is displayed with the game title  

## Options menu

> Tester: 
>
> Status: WIP

- [ ] Pressing `Mute` turns off all audible sound for the game
- [ ] Pressing `Unmute` causes game sounds to be audible
- [ ] Moving the volume slider changes the audible game volume accordingly
- [ ] Disabling `Screen animations` causes game map objects to be unanimated
- [ ] Disabling `Entities animations` stops tower projectiles from being rendered on the screen
- [ ] Disabling `Damage popup` stops rendering damage done to enemies popups
- [ ] Disabling `Wave complete popup` stops the "Wave complete" text from appearing after a wave is defeated during 1x speed



## Shop System

> Tester:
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

> Tester:
>
> Status: WIP

### Selecting a Tower
- [ ] Left mouse button click on a tower, selects it

### Popup Window
- [ ] A square UI window appears when a tower is selected
- [ ] The window displays the tower information
- [ ] A button that sells the selected tower for 70% of its value

### Tower Information Display

#### Tower and Sniper Tower
- [ ] Displays:
  - ``Tower: (name)``
  - ``Damage: (damage)``
  - ``Range: (range)``

#### Money Factory
- [ ] Displays:
  - ``Tower: (name)``
  - ``Money/Minute: (money per minute)``

## Hit Point counter

> Tester:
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

## Currency System

> Tester:
>
> Status: WIP

### Currency Display
- [ ] Current currency is displayed at the top-left corner of the screen
- [ ] A coin icon is shown next to the currency amount
- [ ] The starting currency is ``10 coins``

### Earning Currency
- [ ] The player earns coins by defeating enemies

#### Enemy Rewards
- [ ] ``Normal (Villager)`` gives 5 coins
- [ ] ``Weak (Pig) `` gives 10 coins
- [ ] ``Strong (Tractor)`` gives 15 coins
- [ ] ``Boss (Tractor)`` gives 2500 coins

### Selling Towers
- [ ] Selling a tower refunds 70% of its original cost
- Refund values:
  - [ ] ``Tower`` → 7 coins (70% of 10)
  - [ ] ``Money Factory`` → 70 coins (70% of 100)
  - [ ] ``Sniper Tower`` → 35 coins (70% of 50)

## Pause Menu

> Tester:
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

> Tester:
>
> Status: WIP

### Spawn Conditions
- [ ] The boss appears after all 20 waves are successfully completed

### Boss Stats and Behavior
- [ ] The boss has ``50,000`` health points
- [ ] The boss moves slowly across the map
- [ ] The boss completes the entire path in ``3 minutes``
- [ ] When the boss health reaches ``0``, it dies and is removed from the map

### Rewards
- [ ] Defeating the boss grants the player ``2500 coins``

### Boss Health UI
- [ ] A ``progress bar`` style health bar is displayed
- [ ] The health bar is positioned at the top of the screen
- [ ] The remaining health is shown as a percentage
- [ ] The remaining health is also displayed as a numeric value
- [ ] The health bar color is red
- [ ] The health bar disappears when the boss is defeated

### Boss Death Conditions
- [ ] The boss is considered defeated when its health reaches ``0``

### Death Animation
- [ ] A skull animation appears at the boss death location
- [ ] The animation appears within ``70 ms`` after the boss dies
- [ ] The skull animation is visible for ``2.5 seconds``
- [ ] After the duration, the animation disappears within ``50 ms``
- [ ] The skull sprite is ``25% larger`` than the boss sprite (width and height)
- [ ] The animation only appears at the exact boss death location
- [ ] The animation is triggered only when the boss is defeated

## Victory Screen

> Tester:
>
> Status: WIP

### Win and Lose Conditions
- [ ] The player wins the game when the boss is defeated
- [ ] The player loses the game when their lives reach ``0``

### Game State on Victory
- [ ] All projectiles are removed from the scene
- [ ] The following UI elements are removed:
  - [ ] ``Game Start`` / ``Auto Start`` buttons and their labels
  - [ ] ``Settings Menu`` button
  - [ ] ``Shop`` button
- [ ] If the tower menu is open, it is closed

### Victory Screen Appearance
- [ ] The victory screen appears in the center of the screen
- [ ] The text ``Victory!`` is displayed
- [ ] Font style is ``medieval``
- [ ] Font color is ``yellow`` with a ``black outline``

### Visual Effects
- [ ] Confetti is emitted from both the left and right sides of the screen
- [ ] Confetti falls downward
- [ ] Confetti is removed from the scene when it leaves the visible screen area

### Menu Navigation
- [ ] The victory screen contains a ``Menu`` button
- [ ] Clicking ``Menu`` returns the player to the main menu

## Game Over Screen

> Tester:
>
> Status: WIP

### Lose Condition
- [ ] The game is lost when player lives reach ``0``
- [ ] The game does not continue after losing

### Pre-Game Over Behavior
- [ ] All enemies are stopped
- [ ] All projectiles are removed from the scene
- The following UI elements are hidden:
  - [ ] ``Shop``
  - [ ] ``Tower Menu``
  - [ ] ``Start`` button
  - [ ] ``Auto Start`` button
  - [ ] ``Speed Control`` button
  - [ ] ``Settings`` button
- Screen effects:
  - [ ] Screen becomes ``50% transparent red`` within ``100 ms``
  - [ ] Screen returns to normal within ``200 ms``

### Game Over Dialog Appearance
- [ ] A ``500x300 px`` dialog appears on the screen
- [ ] The dialog is centered on the screen
- [ ] The dialog displays the text ``Game Over``
- [ ] Font style is ``medieval``
- [ ] Font color is ``red``
- [ ] Text outline is ``black`` with ``4 px`` thickness

### Game Over Dialog Buttons
- The dialog contains the following buttons:
- [ ] ``Restart`` starts the game from the initial state (wave 1)
- [ ] ``Menu`` returns the player to the main menu