# Bankswitching

Bankswitching is the ability to increase memory capacity, however, not accessible memory.

- See [RAM](ram)

In the case of TIC-80, it has 8 accessible memory banks and can individually bankswitch each of the different areas of RAM:

- tiles
- sprites
- map
- sfx
- music
- palette
- flags
- screen

To switch banks:

- See [sync](sync).

---

Useful tip:

`sync` is also accessible for users who do not have the PRO version of TIC-80, so it is possible to save and edit these memory banks by switching between bank 0 and banks 1 to 7 with toCart parameter set to true.