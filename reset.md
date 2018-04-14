# reset
reset
# Description:
Reset cartridge execution and retrieve to initial state. It is very similar to the [exit](https://github.com/nesbox/TIC-80/wiki/exit) function.
# Example:
![](https://www.dropbox.com/pri/get/Reset%20Demo.gif?_subject_uid=687124481&raw=1&size=1280x960&size_mode=3&w=AAAQb8pVVgOHaiwIb_YGm8HHAipy5oRd7mvc4bYA5w5J_g)
```
-- title:  reset API Command Demo (Lua)
-- author: StinkerB06
t=0
function TIC()
	if btn(4) then reset() end
	cls()
	print("Press Z to reset counter.",1,1)
	print(t,1,8)
	t=t+1
end
```