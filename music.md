# music

`music [track=-1] [frame=-1] [row=-1] [loop=true] [sustain=false] [tempo=-1] [speed=-1]`

...or to stop the music:

`music`

## Parameters

* **track** : the id of the track to play from (0..7)
* **frame** : the index of the frame to play from (0..15)
* **row** : the index of the row to play from (0..63)
* **loop** : loop music (true) or play it once (false)
* **sustain** : sustain notes after the end of each frame or stop them (true/false)
* **tempo** : play track with the provided tempo, _added in version 0.90_
* **speed** : play track with the provided speed, _added in version 0.90_

## Description

This function starts playing a **track** created in the [Music Editor](Home#music-editor). 

The music function needs to be called outside of the ``tic()`` function. 
If you would like to call the music function inside of the tic function you can try the following.
```lua
music_started=false
function TIC()
    if not music_started then        
        music(0)
        music_started=true
    end
end
```
