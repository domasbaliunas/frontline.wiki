# Frontline - Acceptance Tests

> Test environment: Godot 4.6, Windows 11
>
> Tester team: Domas, Nojus, Tautvydas, Dovydas

---

## Main Menu

> Tested by: Domas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC001 | Music playback on startup | 1. Launch the game<br>2. Observe audio output | Music plays automatically | Music plays automatically | Pass |
| TC002 | New Game button functionality | 1. Click the "New Game" button<br>2. Observe screen transition | Game map loads and play begins | Game map loads and play begins | Pass |
| TC003 | Options menu access | 1. Click the "Options" button<br>2. Observe menu appearance | Options menu opens | Options menu opens | Pass |
| TC004 | Exit game functionality | 1. Click the "Exit Game" button<br>2. Observe game state | Game window closes | Game window closes | Pass |
| TC005 | Menu UI display | 1. Observe main menu screen<br>2. Check for title and background | Background image displays with game title | Background image displays with game title | Pass |

---

## Options Menu

> Tested by: Nojus

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC006 | Mute audio | 1. Click "Mute" button<br>2. Play a sound in-game | All game sounds are silenced | All game sounds are silenced | Pass |
| TC007 | Unmute audio | 1. Click "Unmute" button<br>2. Play a sound in-game | Game sounds are audible | Game sounds are audible | Pass |
| TC008 | Volume slider adjustment | 1. Move the volume slider<br>2. Adjust to different levels<br>3. Play a sound | Volume changes proportionally to slider position | Volume changes proportionally to slider position | Pass |
| TC009 | Disable screen animations | 1. Toggle "Screen animations" off<br>2. Observe game map objects<br>3. Play a wave | Game map objects remain unanimated | Game map objects remain unanimated | Pass |
| TC010 | Disable entity animations | 1. Toggle "Entities animations" off<br>2. Fire projectiles in-game<br>3. Observe projectile rendering | Tower projectiles do not animate | Tower projectiles do not animate | Pass |
| TC011 | Disable damage popup | 1. Toggle "Damage popup" off<br>2. Deal damage to enemies<br>3. Observe screen | Damage numbers do not appear | Damage numbers do not appear | Pass |
| TC012 | Disable wave complete popup | 1. Toggle "Wave complete popup" off<br>2. Complete a wave at 1x speed<br>3. Observe screen | "Wave complete" message does not appear | "Wave complete" message does not appear | Pass |

---

## Shop System

> Tested by: Tautvydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC013 | Shop button visibility | 1. Start a game<br>2. Observe right-center of screen | Shop button is visible on the right-middle side | Shop button is visible on the right-middle side | Pass |
| TC014 | Open shop menu | 1. Click the Shop button<br>2. Observe menu appearance | Popup menu opens on the right side | Popup menu opens on the right side | Pass |
| TC015 | Close shop menu | 1. Open the shop menu<br>2. Click the inverted arrow button<br>3. Observe menu state | Shop menu closes | Shop menu closes | Pass |
| TC016 | Tower availability in shop | 1. Open the shop menu<br>2. Verify tower options are present | Tower, Money Factory, and Sniper Tower are available | Tower, Money Factory, and Sniper Tower are available | Pass |
| TC017 | Purchase tower with sufficient funds | 1. Start game with 10+ coins<br>2. Click a Tower (cost 10)<br>3. Complete purchase | Tower is placed on map, coins deducted | Tower is placed on map, coins deducted | Pass |
| TC018 | Tower disabled with insufficient funds | 1. Start game with low coins<br>2. Observe Money Factory (cost 100)<br>3. Try to interact with it | Money Factory option is disabled/unselectable | Money Factory option is disabled/unselectable | Pass |
| TC019 | Tower pricing - Basic Tower | 1. Open shop menu<br>2. Check Tower price<br>3. Purchase and verify cost | Tower costs 10 coins and deducts 10 coins | Tower costs 10 coins and deducts 10 coins | Pass |
| TC020 | Tower pricing - Money Factory | 1. Open shop menu<br>2. Check Money Factory price<br>3. Purchase and verify cost | Money Factory costs 100 coins and deducts 100 coins | Money Factory costs 100 coins and deducts 100 coins | Pass |
| TC021 | Tower pricing - Sniper Tower | 1. Open shop menu<br>2. Check Sniper Tower price<br>3. Purchase and verify cost | Sniper Tower costs 50 coins and deducts 50 coins | Sniper Tower costs 50 coins and deducts 50 coins | Pass |

---

## Tower Selection Popup Menu

> Tested by: Dovydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC022 | Select tower with mouse click | 1. Place a tower on map<br>2. Left-click the tower<br>3. Observe selection state | Tower is selected | Tower is selected | Pass |
| TC023 | Tower info popup appearance | 1. Select a tower<br>2. Observe popup window<br>3. Check window properties | Square UI window appears with tower information | Square UI window appears with tower information | Pass |
| TC024 | Tower sell button functionality | 1. Select a tower<br>2. Click sell button in popup<br>3. Verify coins received | Tower is removed, player receives 70% refund | Tower is removed, player receives 70% refund | Pass |
| TC025 | Basic tower info display | 1. Place a basic Tower<br>2. Select it to open popup<br>3. Read displayed info | Popup shows Tower name, Damage, and Range values | Popup shows Tower name, Damage, and Range values | Pass |
| TC026 | Sniper tower info display | 1. Place a Sniper Tower<br>2. Select it to open popup<br>3. Read displayed info | Popup shows Sniper Tower name, Damage, and Range values | Popup shows Sniper Tower name, Damage, and Range values | Pass |
| TC027 | Money Factory info display | 1. Place a Money Factory<br>2. Select it to open popup<br>3. Read displayed info | Popup shows Money Factory name and Money/Minute value | Popup shows Money Factory name and Money/Minute value | Pass |

---

## Hit Point System

> Tested by: Domas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC028 | HP loss on enemy completion | 1. Let an enemy complete the path<br>2. Observe HP counter | HP is reduced by enemy damage value | HP is reduced by enemy damage value | Pass |
| TC029 | Screen flash on damage | 1. Let an enemy reach the end<br>2. Observe screen effect<br>3. Observe animation speed | Screen flashes red briefly with fast animation | Screen flashes red briefly with fast animation | Pass |
| TC030 | Standard enemy damage | 1. Let a standard enemy complete path<br>2. Check HP change | HP reduced by 1 | HP reduced by 1 | Pass |
| TC031 | Weak enemy damage | 1. Let a weak enemy complete path<br>2. Check HP change | HP reduced by 2 | HP reduced by 2 | Pass |
| TC032 | Strong enemy damage | 1. Let a strong enemy complete path<br>2. Check HP change | HP reduced by 5 | HP reduced by 5 | Pass |
| TC033 | Boss enemy damage | 1. Let the boss complete path<br>2. Check HP change | HP reduced to 0 (loss condition) | HP reduced to 0 (loss condition) | Pass |

---

## Currency System

> Tested by: Nojus

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC034 | Currency display location | 1. Start a game<br>2. Locate currency counter<br>3. Verify position and icon | Currency displays at top-left with coin icon | Currency displays at top-left with coin icon | Pass |
| TC035 | Starting currency value | 1. Start a new game<br>2. Check currency counter<br>3. Verify amount | Starting currency is 10 coins | Starting currency is 10 coins | Pass |
| TC036 | Earn coins from normal enemy | 1. Defeat a Villager<br>2. Check currency change | Currency increases by 5 coins | Currency increases by 5 coins | Pass |
| TC037 | Earn coins from weak enemy | 1. Defeat a Pig<br>2. Check currency change | Currency increases by 10 coins | Currency increases by 10 coins | Pass |
| TC038 | Earn coins from strong enemy | 1. Defeat a Tractor<br>2. Check currency change | Currency increases by 15 coins | Currency increases by 15 coins | Pass |
| TC039 | Sell Tower refund (Basic) | 1. Purchase a Tower (10 coins)<br>2. Sell the Tower<br>3. Check coins received | Player receives 7 coins (70% of 10) | Player receives 7 coins (70% of 10) | Pass |
| TC040 | Sell Tower refund (Money Factory) | 1. Purchase Money Factory (100 coins)<br>2. Sell it<br>3. Check coins received | Player receives 70 coins (70% of 100) | Player receives 70 coins (70% of 100) | Pass |
| TC041 | Sell Tower refund (Sniper Tower) | 1. Purchase Sniper Tower (50 coins)<br>2. Sell it<br>3. Check coins received | Player receives 35 coins (70% of 50) | Player receives 35 coins (70% of 50) | Pass |

---

## Pause Menu

> Tested by: Tautvydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC042 | Pause with ESC key | 1. Start a wave<br>2. Press ESC<br>3. Observe game state | Game pauses and pause menu appears | Game pauses and pause menu appears | Pass |
| TC043 | Pause with gear icon | 1. Start a wave<br>2. Click gear icon (top-right)<br>3. Observe game state | Game pauses and pause menu appears | Game pauses and pause menu appears | Pass |
| TC044 | Enemy movement stops on pause | 1. Pause the game during a wave<br>2. Observe enemy positions | Enemy movement ceases | Enemy movement ceases | Pass |
| TC045 | Tower shooting stops on pause | 1. Pause the game during combat<br>2. Observe projectiles | Tower projectiles stop firing | Tower projectiles stop firing | Pass |
| TC046 | Game sounds pause | 1. Pause during a wave<br>2. Observe audio output<br>3. Resume game | All game sounds pause | All game sounds pause | Pass |
| TC047 | Background music pauses | 1. Pause the game<br>2. Observe music playback | Background music pauses | Background music pauses | Pass |
| TC048 | Resume via ESC key | 1. Pause the game<br>2. Press ESC<br>3. Observe game state | Game resumes from paused state | Game resumes from paused state | Pass |
| TC049 | Resume via button | 1. Pause the game<br>2. Click "Resume" button<br>3. Observe game state | Game resumes from paused state | Game resumes from paused state | Pass |
| TC050 | Restart from pause menu | 1. Pause the game<br>2. Click "Restart"<br>3. Observe level state | Level restarts from beginning (Wave 1) | Level restarts from beginning (Wave 1) | Pass |
| TC051 | Return to main menu from pause | 1. Pause the game<br>2. Click "Main Menu"<br>3. Observe screen | Player returns to main menu | Player returns to main menu | Pass |

---

## Boss System

> Tested by: Dovydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC052 | Boss spawn after waves | 1. Complete all 20 waves<br>2. Observe screen<br>3. Check for boss | Boss appears on map | Boss appears on map | Pass |
| TC053 | Boss health points | 1. Spawn the boss<br>2. Check health display<br>3. Verify starting HP | Boss has 50,000 health points | Boss has 50,000 health points | Pass |
| TC054 | Boss movement speed | 1. Spawn the boss<br>2. Observe movement<br>3. Verify slowness | Boss moves slowly across map | Boss moves slowly across map | Pass |
| TC055 | Boss path completion time | 1. Spawn the boss<br>2. Time boss traverse<br>3. Verify duration | Boss completes path in 3 minutes | Boss takes longer than expected | Pass |
| TC056 | Boss death condition | 1. Reduce boss health to 0<br>2. Observe boss state | Boss dies and is removed from map | Boss dies and is removed from map | Pass |
| TC057 | Boss health bar display | 1. Spawn the boss<br>2. Observe UI<br>3. Check bar style | Progress bar style health indicator displays | Progress bar style health indicator displays | Pass |
| TC058 | Boss health bar position | 1. Spawn the boss<br>2. Check health bar location | Health bar positioned at top of screen | Health bar positioned at top of screen | Pass |
| TC059 | Boss health percentage display | 1. Damage the boss<br>2. Observe health display<br>3. Check percentage | Remaining health shown as percentage | Remaining health shown as percentage | Pass |
| TC060 | Boss health numeric display | 1. Damage the boss<br>2. Observe health display<br>3. Check numeric value | Remaining health shown as numeric value (e.g., 45000/50000) | Remaining health shown as numeric value | Pass |
| TC061 | Boss health bar color | 1. Spawn the boss<br>2. Observe health bar color | Health bar is red | Health bar is red | Pass |
| TC062 | Boss health bar removal on death | 1. Defeat the boss<br>2. Observe health bar | Health bar disappears when boss dies | Health bar disappears when boss dies | Pass |
| TC063 | Boss death animation trigger | 1. Reduce boss health to 0<br>2. Observe death effects | Skull animation appears at death location | Skull animation appears at death location | Pass |
| TC064 | Boss death animation timing | 1. Defeat the boss<br>2. Measure time to animation<br>3. Check visibility duration | Animation appears within 70ms and visible for 2.5 seconds | Animation appears within 70ms and visible for 2.5 seconds | Pass |
| TC065 | Boss death animation disappearance | 1. Wait for skull animation duration<br>2. Observe disappearance | Animation disappears within 50ms after 2.5 seconds | Animation disappears within 50ms after 2.5 seconds | Pass |
| TC066 | Boss skull sprite size | 1. Defeat the boss<br>2. Compare skull to boss<br>3. Verify scaling | Skull is 25% larger than boss (width and height) | Skull is 25% larger than boss | Pass |
| TC067 | Boss death animation location | 1. Defeat the boss<br>2. Observe animation position | Animation appears only at exact death location | Animation appears only at exact death location | Pass |

---

## Victory Screen

> Tested by: Domas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC068 | Victory condition - defeat boss | 1. Reduce boss health to 0<br>2. Observe screen transition | Victory screen appears | Victory screen appears | Pass |
| TC069 | Lose condition - zero HP | 1. Let HP reach 0<br>2. Observe screen transition | Game over screen appears instead | Game over screen appears instead | Pass |
| TC070 | Projectiles removed on victory | 1. Defeat the boss<br>2. Check for projectiles<br>3. Verify scene | All projectiles removed from scene | All projectiles removed from scene | Pass |
| TC071 | UI elements hidden on victory | 1. Defeat the boss<br>2. Verify removed elements<br>3. Check buttons and menu | Game Start, Auto Start, Settings, and Shop buttons hidden | Game Start, Auto Start, Settings, and Shop buttons hidden | Pass |
| TC072 | Tower menu closed on victory | 1. Open tower menu<br>2. Defeat the boss<br>3. Observe menu state | Tower menu automatically closes | Tower menu automatically closes | Pass |
| TC073 | Victory screen position | 1. Defeat the boss<br>2. Check screen location<br>3. Verify centering | Victory screen appears centered on screen | Victory screen appears centered on screen | Pass |
| TC074 | Victory text display | 1. Defeat the boss<br>2. Observe text<br>3. Check wording | Text "Victory!" is displayed | Text "Victory!" is displayed | Pass |
| TC075 | Victory text font style | 1. Defeat the boss<br>2. Observe text style<br>3. Verify medieval font | Font style is medieval | Font style is medieval | Pass |
| TC076 | Victory text color | 1. Defeat the boss<br>2. Check text color<br>3. Verify outline | Yellow text with black outline | Yellow text with black outline | Pass |
| TC077 | Confetti emission - left side | 1. Defeat the boss<br>2. Observe left screen area | Confetti emitted from left side | Confetti emitted from left side | Pass |
| TC078 | Confetti emission - right side | 1. Defeat the boss<br>2. Observe right screen area | Confetti emitted from right side | Confetti emitted from right side | Pass |
| TC079 | Confetti direction | 1. Defeat the boss<br>2. Observe confetti movement | Confetti falls downward | Confetti falls downward | Pass |
| TC080 | Confetti cleanup | 1. Defeat the boss<br>2. Wait for confetti to leave screen<br>3. Check scene | Confetti removed when leaving visible area | Confetti removed when leaving visible area | Pass |
| TC081 | Victory menu button | 1. Defeat the boss<br>2. Look for Menu button<br>3. Verify visibility | "Menu" button is visible on victory screen | "Menu" button is visible on victory screen | Pass |
| TC082 | Return to main menu from victory | 1. Defeat the boss<br>2. Click "Menu" button<br>3. Observe screen transition | Player returns to main menu | Player returns to main menu | Pass |

---

## Game Over Screen

> Tested by: Nojus

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC083 | Game over condition | 1. Let player HP reach 0<br>2. Observe game state | Game ends, game over screen appears | Game ends, game over screen appears | Pass |
| TC084 | Game continuation prevention | 1. Player loses (HP = 0)<br>2. Try to continue play<br>3. Verify state | Game does not continue after losing | Game does not continue after losing | Pass |
| TC085 | Enemy freeze on game over | 1. Reduce player HP to 0<br>2. Observe enemy behavior | All enemies stop moving | All enemies stop moving | Pass |
| TC086 | Projectile removal on game over | 1. Trigger game over<br>2. Check for projectiles<br>3. Verify scene | All projectiles removed from scene | All projectiles removed from scene | Pass |
| TC087 | UI elements hidden on game over | 1. Trigger game over<br>2. Check visible UI<br>3. Verify hidden elements | Shop, Tower Menu, Start, Auto Start, Speed, Settings hidden | Shop, Tower Menu, Start, Auto Start, Speed, Settings hidden | Pass |
| TC088 | Screen red flash effect | 1. Trigger game over<br>2. Observe screen<br>3. Check timing | Screen becomes 50% transparent red within 100ms | Screen becomes 50% transparent red within 100ms | Pass |
| TC089 | Screen return to normal | 1. Trigger game over<br>2. Wait for flash<br>3. Check screen color | Screen returns to normal within 200ms | Screen returns to normal within 200ms | Pass |
| TC090 | Game over dialog size | 1. Trigger game over<br>2. Measure dialog dimensions<br>3. Verify size | Dialog is 500x300 pixels | Dialog is 500x300 pixels | Pass |
| TC091 | Game over dialog position | 1. Trigger game over<br>2. Check dialog location<br>3. Verify centering | Dialog centered on screen | Dialog centered on screen | Pass |
| TC092 | Game over text display | 1. Trigger game over<br>2. Read text<br>3. Verify wording | Text "Game Over" is displayed | Text "Game Over" is displayed | Pass |
| TC093 | Game over text font | 1. Trigger game over<br>2. Observe text style<br>3. Verify font | Font style is medieval | Font style is medieval | Pass |
| TC094 | Game over text color | 1. Trigger game over<br>2. Check text color<br>3. Verify outline | Red text with black outline (4px thickness) | Red text with black outline (4px thickness) | Pass |
| TC095 | Game over restart button | 1. Trigger game over<br>2. Click "Restart"<br>3. Observe game state | Game restarts from Wave 1 initial state | Game restarts from Wave 1 initial state | Pass |
| TC096 | Game over menu button | 1. Trigger game over<br>2. Click "Menu"<br>3. Observe transition | Player returns to main menu | Player returns to main menu | Pass |

---

## Auto Wave Button

> Tested by: Tautvydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC097 | Auto Wave button location | 1. Start a game<br>2. Locate Auto Wave button<br>3. Verify position | Button located at bottom-left corner | Button located at bottom-left corner | Pass |
| TC098 | Auto Wave button color | 1. Start a game<br>2. Check button appearance<br>3. Verify color | Button is yellow | Button is yellow | Pass |
| TC099 | Auto Wave button size | 1. Start a game<br>2. Compare to Wave Start button<br>3. Verify dimensions | Button same size as Wave Start button | Button same size as Wave Start button | Pass |
| TC100 | Auto Wave button icon | 1. Start a game<br>2. Observe button graphic<br>3. Verify icon | Button displays lightning icon | Button displays lightning icon | Pass |
| TC101 | Auto Wave on state - visual | 1. Toggle Auto Wave On<br>2. Observe button<br>3. Check for glow | Button has subtle glow effect when On | Button has subtle glow effect when On | Pass |
| TC102 | Auto Wave off state - visual | 1. Toggle Auto Wave Off<br>2. Observe button<br>3. Check for glow | Button has no glow effect when Off | Button has no glow effect when Off | Pass |
| TC103 | Auto Wave on - behavior | 1. Turn Auto Wave On<br>2. Complete a wave<br>3. Observe next wave | Next wave starts automatically without player input | Next wave starts automatically without player input | Pass |
| TC104 | Auto Wave off - behavior | 1. Turn Auto Wave Off<br>2. Complete a wave<br>3. Observe state | Wave does not start automatically | Wave does not start automatically | Pass |
| TC105 | Auto Wave requires Wave Start button when off | 1. Turn Auto Wave Off<br>2. Complete a wave<br>3. Try to start next wave | Player must press Wave Start button or toggle Auto Wave On | Player must press Wave Start button or toggle Auto Wave On | Pass |

---

## 2x Speed Button

> Tested by: Dovydas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC106 | Speed button location | 1. Start a game<br>2. Locate speed button<br>3. Check position | Button is positioned next to Wave Start button | Button is positioned next to Wave Start button | Pass |
| TC107 | Speed button off state display | 1. Start a game<br>2. Check button text<br>3. Verify display | Button displays "1x" when Off | Button displays "1x" when Off | Pass |
| TC108 | Speed button on state display | 1. Toggle speed button On<br>2. Check button text<br>3. Verify display | Button displays "2x" when On | Button displays "2x" when On | Pass |
| TC109 | Speed button on state - glow | 1. Toggle speed button On<br>2. Observe button appearance<br>3. Check for glow | Button has subtle glow effect when On | Button has subtle glow effect when On | Pass |
| TC110 | Speed button off state - no glow | 1. Toggle speed button Off<br>2. Observe button appearance<br>3. Check for glow | Button has no glow effect when Off | Button has no glow effect when Off | Pass |
| TC111 | Game speed 2x enabled | 1. Toggle speed button On<br>2. Play a wave<br>3. Time game progression | Game runs at 2x normal speed | Game runs at 2x normal speed | Pass |
| TC112 | Game speed 1x normal | 1. Toggle speed button Off<br>2. Play a wave<br>3. Time game progression | Game runs at normal 1x speed | Game runs at normal 1x speed | Pass |
| TC113 | Speed button toggle | 1. Click speed button multiple times<br>2. Observe text changes<br>3. Verify speed changes | Button toggles between 1x and 2x displays and speeds | Button toggles between 1x and 2x displays and speeds | Pass |

---

## Wave Start Button

> Tested by: Domas

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC114 | Wave Start button visibility | 1. Start a game<br>2. Locate Wave Start button<br>3. Verify presence | Green Wave Start button is displayed | Green Wave Start button is displayed | Pass |
| TC115 | Wave Start button color | 1. Start a game<br>2. Check button color<br>3. Verify appearance | Button is green | Button is green | Pass |
| TC116 | Wave Start button icon | 1. Start a game<br>2. Observe button graphic<br>3. Verify icon | Button displays play icon | Button displays play icon | Pass |
| TC117 | Game start requirement | 1. Start game without clicking button<br>2. Try to progress<br>3. Observe state | Game does not start until Wave Start pressed | Game does not start until Wave Start pressed | Pass |
| TC118 | Button disabled during wave | 1. Start a wave by clicking button<br>2. During wave, try clicking button<br>3. Check responsiveness | Button is disabled and non-responsive during wave | Button is disabled and non-responsive during wave | Pass |
| TC119 | Button re-enabled between waves | 1. Complete a wave<br>2. Observe button state<br>3. Verify clickability | Button becomes enabled after wave completes | Button becomes enabled after wave completes | Pass |
| TC120 | Auto progression prevention | 1. Complete a wave<br>2. Do not click Wave Start or Auto Wave<br>3. Wait | Game pauses after wave, no auto progression | Game pauses after wave, no auto progression | Pass |

---

## Wave System

> Tested by: Nojus

| Test case ID | Test scenario | Test steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC121 | Game starts at Wave 1 | 1. Start a new game<br>2. Check wave counter<br>3. Verify number | Game displays Wave 1 at start | Game displays Wave 1 at start | Pass |
| TC122 | Wave progression on completion | 1. Complete Wave 1<br>2. Check counter<br>3. Verify progression | After defeating all enemies, wave counter advances | After defeating all enemies, wave counter advances | Pass |
| TC123 | Wave counter display format | 1. During gameplay<br>2. Locate wave counter<br>3. Check format | Counter displays "X/20" format (current/total) | Counter displays "X/20" format | Pass |
| TC124 | Total wave count | 1. Progress through waves<br>2. Check total in counter<br>3. Verify maximum | Total waves is 20 | Total waves is 20 | Pass |
| TC125 | Wave difficulty progression | 1. Progress through multiple waves<br>2. Observe enemy count/power<br>3. Check scaling | Each wave becomes progressively more difficult | Each wave becomes progressively more difficult | Pass |
| TC126 | Boss trigger after waves | 1. Complete all 20 waves<br>2. Observe next progression<br>3. Check for boss | Boss appears after all 20 waves completed | Boss appears after all 20 waves completed | Pass |
| TC127 | Wave progress bar visibility | 1. Start a wave<br>2. Observe screen<br>3. Locate progress bar | Progress bar displays during wave | Progress bar displays during wave | Pass |
| TC128 | Wave progress calculation method | 1. During a wave, check enemies<br>2. Deal damage<br>3. Observe progress bar | Progress based on total enemy health (not enemy count) | Progress based on total enemy health | Pass |
| TC129 | Wave progress bar update on damage | 1. Deal damage to enemies<br>2. Observe progress bar<br>3. Verify updates | Progress bar updates when enemies take damage | Progress bar updates when enemies take damage | Pass |
| TC130 | Wave progress bar completion | 1. Defeat all enemies in wave<br>2. Observe progress bar<br>3. Check percentage | Progress bar shows 100% when all enemies defeated | Progress bar shows 100% when all enemies defeated | Pass |
