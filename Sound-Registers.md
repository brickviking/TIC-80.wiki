```
SOUND REGISTERS LAYOUT (72 bytes)

0xFF80...
+----------------------------------+
|             CHANNEL #0           |
+----------------------+-----------+
|       12 bit         | frequency |
|       4 bit          | volume    |
| 32 * 4 bit = 128 bit | waveform  |
+----------------------+-----------+

+----------------------------------+
|             CHANNEL #1           |
+----------------------+-----------+
|       12 bit         | frequency |
|       4 bit          | volume    |
| 32 * 4 bit = 128 bit | waveform  |
+----------------------+-----------+

+----------------------------------+
|             CHANNEL #2           |
+----------------------+-----------+
|       12 bit         | frequency |
|       4 bit          | volume    |
| 32 * 4 bit = 128 bit | waveform  |
+----------------------+-----------+

+----------------------------------+
|             CHANNEL #3           |
+----------------------+-----------+
|       12 bit         | frequency |
|       4 bit          | volume    |
| 32 * 4 bit = 128 bit | waveform  |
+----------------------+-----------+

and empty waveform generates noise by default
you can update Sound Registers every tick (60 times per second)
```