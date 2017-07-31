```
+-----------------------------------+
|           80K RAM LAYOUT          |
+-------+-------------------+-------+
| ADDR  | INFO              | SIZE  |
+-------+-------------------+-------+
| 00000 | SCREEN            | 16320 |
| 03FC0 | PALETTE           | 48    |
| 03FF0 | PALETTE MAP       | 8     |
| 03FF8 | BORDER COLOR      | 1     |
| 03FF9 | SCREEN OFFSET     | 2     |
| 03FFB | GAMEPAD MASK      | 1     |
| 03FFC | GAMEPAD           | 2     |
| 03FFE | ...               | 2     |
| 04000 | SPRITES           | 16384 |
| 08000 | MAP               | 32640 |
| 0FF80 | PERSISTENT MEMORY | 28    |
| 0FF9C | SOUND REGISTERS   | 72    |
| 0FFE4 | WAVEFORMS         | 256   |
| 100E4 | SFX               | 4224  |
| 11164 | MUSIC PATTERNS    | 11520 |
| 13E64 | MUSIC TRACKS      | 408   |
| 13FFC | MUSIC POS         | 4     |
| 14000 | ...               | 0     |
+-------+-------------------+-------+
```

```
SOUND REGISTERS LAYOUT (72 bytes)

0xFF9C...
+-------------------------------------+
|               CHANNEL #0            |
+----------------------+--------------+
|       8 bit          | frequency-lo |
|       4 bit          | volume       |
|       4 bit          | frequency-hi |
| 32 * 4 bit = 128 bit | waveform     |
+----------------------+--------------+

+-------------------------------------+
|               CHANNEL #1            |
+----------------------+--------------+
|       8 bit          | frequency-lo |
|       4 bit          | volume       |
|       4 bit          | frequency-hi |
| 32 * 4 bit = 128 bit | waveform     |
+----------------------+--------------+

+-------------------------------------+
|               CHANNEL #2            |
+----------------------+--------------+
|       8 bit          | frequency-lo |
|       4 bit          | volume       |
|       4 bit          | frequency-hi |
| 32 * 4 bit = 128 bit | waveform     |
+----------------------+--------------+

+-------------------------------------+
|               CHANNEL #3            |
+----------------------+--------------+
|       8 bit          | frequency-lo |
|       4 bit          | volume       |
|       4 bit          | frequency-hi |
| 32 * 4 bit = 128 bit | waveform     |
+----------------------+--------------+

and empty waveform generates noise by default
you can update Sound Registers every tick (60 times per second)
```