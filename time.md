## time
time    -> milliseconds elapsed since game start

## Output:
* **ticks** : returns the number of _milliseconds_ elapsed from the beginning of the application. 

## Description:
The function returns the  elapsed time from the start of the cartridge expressed in _milliseconds_. Useful to keep track of time, animate items and trigger events.

## Example

![Example](https://imgur.com/A6apDDY.gif)

``` lua
-- time demo

function TIC()
 cls()
 --Show rising time
 print('Seconds elapsed: '..time()/1000)  
 
 --Blink warning
 if(time()%500>250) then
  print('Warning!',0,30)
 end
 
 --After 2 seconds show this message
 if(time()>2000)then
  print('Fugit inreparabile tempus',0,60)
 end 
end
```