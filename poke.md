##poke
 poke    addr val

##Parameters:
* **addr** : any address of the 64k [RAM](RAM) byte you want to write
* **val** : value you want write

##Description:
This function allow to write the [RAM](RAM) memory of TIC
Address are in hexadecimal format, values are decimal.

##Example poke
```lua
-- demo poke
function TIC()

--psico screen
for i=0,(240*136)/2-1,1 do
 poke(0x0000+i,(i*i*time())/5000000000%2+1)
end

--sound screen
poke(0xFF80+0,peek(0x0000+2800)*30)
poke(0xFF80+2,peek(0x0000+3800)*40)

poke(0xFF80+4,peek(0x0000+8220)*30)
poke(0xFF80+6,peek(0x0000+8210)*60)

end
```