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