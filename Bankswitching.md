# Bankswitching

Bankswitching is the ability to increase memory capacity, however, not accessible memory.

- See [RAM](ram)

In the case of TIC-80, it has 8 accessible memory banks of each area in RAM and VRAM:
tiles, sprites, map, sfx, music, palette, flags and screen.
Respectively and in that order.

To access these banks:
- See [sync](sync).

Useful tip:
Sync() is also accessible for users who do not have the PRO version of TIC-80, so it is possible to save and edit these memory banks by switching between bank 0 and banks 1 to 7 with toCart parameter set to true.