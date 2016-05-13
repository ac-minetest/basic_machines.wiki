##Mover

Mover is used to move stuff (nodes, players, objects) around.

###crafting

![mover](https://raw.githubusercontent.com/ac-minetest/media/master/basic_machines/mover/mover_craft.jpg)

###setup

1. **Setup by punching:**

Punch mover and follow instructions in **chat**:
1. Punch source1 (shows box 1 ingame)
2. Punch source2 (shows another box 1 ingame)
3. Punch target (shows box 2 ingame)

This will allow for simple harvesting or simple digging. For more advanced operation use

2. **Setup by right click**

![mover setup](https://raw.githubusercontent.com/ac-minetest/media/master/basic_machines/mover/mover_setup_1.jpg)

- source1,source2 : represent 2 opposing points in world defining rectangle source area. For explanation of coordinates see [keypad](https://github.com/ac-minetest/basic_machines/wiki/keypad) help (section "Setup by right click"). Mover will take stuff from source area.

- dropdown lists represent inventories of source/target nodes.

- reverse: reverses move direction if set to 1, default is 0. Instead of moving from source area to target point it will move from target point into source area.

- target: node in world where mover will place stuff.

- mode: how will mover operate, for details see below. Modes are : normal, dig, drop, object, inventory, transport

- filter: if set then only objects with name matching the filter will be moved. For nodes filter can be entered manually (example: "default:cobble" for cobble node) or set by dropping the node inside inventory right to "filter" field and exiting setup by pressing escape.

- upgrade: upgrade inventory can contain mese blocks or diamond blocks. Number of blocks defines level of upgrade. Upgrade increases range of operation and decreases operation costs. When admin places mover the upgrade level is set to -1, meaning operations will require no fuel.

###use