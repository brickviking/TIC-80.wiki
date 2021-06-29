```lua
-- title: sinple input
-- author: SONENEIS

txt=''
function input()
 a='abcdefghijklmnopqrstuvwxyz0123456789-=[]\\;\'`,./'
 A='ABCDEFGHIJKLMNOPQRSTUVWXYZ)!@#$%^&*(_+{}|:\"~<>?'
 keys=peek(0x0ff88)
 print(txt,0,0,12)
 if key(64)then
  return A:sub(keys,keys)
 else
  return a:sub(keys,keys)
 end
end

function TIC()
cls(15)
 
 txt=txt..input()
end
```