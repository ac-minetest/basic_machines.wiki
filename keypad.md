##Keypad

Keypad is basic way to activate other nodes ( machines ). It can also be used for writing on other nodes or changing filter settings in mover/detector.

***

###crafting

![keypad](https://raw.githubusercontent.com/ac-minetest/media/master/basic_machines/keypad/keypad_craft.jpg)

***

###setup

Uses setup by punch or right click and enter coordinates/advanced settings.

**Setup by punch**:

1. punch keypad
2. punch target

**Setup by right click**:

![keypad setup](https://raw.githubusercontent.com/ac-minetest/media/master/basic_machines/keypad/keypad_setup_1.jpg)

- target : represents coordinates ( x, y, z ) relative to keypad. (0,0,0) is keypad itself, (0,1,0) is one node above, (0,-1,0) one node below
- Password: enter password and press OK. Password will be encrypted. Next time you use keypad you will need to enter correct password to gain access.
- repeat: number to control how many times activation is repeated after initial punch
- text: if set then text on target node will be changed. In case target is detector/mover, filter settings will be changed. Can be used for special operations.

- 1=OFF/2=ON/3=TOGGLE control the way how target node is activated

***

###use

Just punch ( left click ) keypad, then the target block will be activated.

**keyboard** : to use keypad as keyboard for text input write "@" in "text" field and set any password. Next time keypad is used it will work as text input device.