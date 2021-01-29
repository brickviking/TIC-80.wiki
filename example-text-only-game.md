# Text Only Game

A simple text only game. Similar to those early 80's basic games for Atari or Commondore 64. This is a simple `key` and `keyp` demostration.

```lua
-- title:  console.tic
-- author: clsource
-- desc:   simple game with text input
-- script: lua


input = {
	buffer = "",
	rows = {},
	codes = {
		a = 1,
		b = 2,
		c = 3,
		d = 4,
		e = 5,
		f = 6,
		g = 7,
		h = 8,
		i = 9,
		j = 10,
		k = 11,
		l = 12,
		m = 13,
		n = 14,
		o = 15,
		p = 16,
		q = 17,
		r = 18,
		s = 19,
		t = 20,
		u = 21,
		v = 22,
		w = 23,
		x = 24,
		y = 25,
		z = 26,
		[0] = 27,
		[1] = 28,
		[2] = 29,
		[3] = 30,
		[4] = 31,
		[5] = 32,
		[6] = 33,
		[7] = 34,
		[8] = 35,
		[9] = 36,
		enter = 50,
		backspace = 51,
		shift = 64,
		capslock = 62,
		lbracket = 39,
		rbracket = 40,
		comma = 45,
		period = 46,
		space = 48,
		tab = 49,
		equals = 38,
		ctrl = 63
	}
}

keys = input.codes

function input:bufferReset()
		input.buffer = ""
end

function input:rowsReset()
		input.rows = {}
end

function input:reset()
  trace("console: buffer reset")
		input.bufferReset()
		input.rowsReset()
end

function input:lowercase()

	local letter = nil

	if not letter then
		if(keyp(keys.a)) then
			letter = "a"
		elseif(keyp(keys.b)) then
			letter = "b"
		elseif(keyp(keys.c)) then
			letter = "c"
		elseif(keyp(keys.d)) then
			letter = "d"
		elseif(keyp(keys.e)) then
			letter = "e"
		elseif(keyp(keys.f)) then
			letter = "f"
		elseif(keyp(keys.g)) then
			letter = "g"
		elseif(keyp(keys.h)) then
			letter = "h"
		elseif(keyp(keys.i)) then
			letter = "i"
		elseif(keyp(keys.j)) then
			letter = "j"
		elseif(keyp(keys.k)) then
			letter = "k"
		elseif(keyp(keys.l)) then
			letter = "l"
		elseif(keyp(keys.m)) then
			letter = "m"
		elseif(keyp(keys.n)) then
			letter = "n"
		elseif(keyp(keys.o)) then
			letter = "o"
		elseif(keyp(keys.p)) then
			letter = "p"
		elseif(keyp(keys.q)) then
			letter = "q"
		elseif(keyp(keys.r)) then
			letter = "r"
		elseif(keyp(keys.s)) then
			letter = "s"
		elseif(keyp(keys.t)) then
			letter = "t"
		elseif(keyp(keys.u)) then
			letter = "u"
		elseif(keyp(keys.v)) then
			letter = "v"
		elseif(keyp(keys.w)) then
			letter = "w"
		elseif(keyp(keys.x)) then
			letter = "x"
		elseif(keyp(keys.y)) then
			letter = "y"
		elseif(keyp(keys.z)) then
			letter = "z"
		elseif(keyp(keys[0])) then
			letter = 0
		elseif(keyp(keys[1])) then
			letter = 1
		elseif(keyp(keys[2])) then
			letter = 2
		elseif(keyp(keys[3])) then
			letter = 3
		elseif(keyp(keys[4])) then
			letter = 4
		elseif(keyp(keys[5])) then
			letter = 5
		elseif(keyp(keys[6])) then
			letter = 6
		elseif(keyp(keys[7])) then
			letter = 7
		elseif(keyp(keys[8])) then
			letter = 8
		elseif(keyp(keys[9])) then
			letter = 9
		elseif(keyp(keys.space)) then
			letter = " "
		elseif(keyp(keys.tab)) then
			letter = "	"
		elseif(keyp(keys.comma)) then
			letter = ","
		elseif(keyp(keys.period)) then
			letter = "."
		elseif(keyp(keys.lbracket)) then
			letter = "["
		elseif(keyp(keys.rbracket)) then
			letter = "]"
		elseif(keyp(keys.equals)) then
			letter = "="
		end
	end

	if(letter) then
		input.buffer = input.buffer ..letter
	end

	return input.buffer
end


function input:uppercase()

	local letter = nil

	if not letter then
		if(keyp(keys.a)) then
			letter = "A"
		elseif(keyp(keys.b)) then
			letter = "B"
		elseif(keyp(keys.c)) then
			letter = "C"
		elseif(keyp(keys.d)) then
			letter = "D"
		elseif(keyp(keys.e)) then
			letter = "E"
		elseif(keyp(keys.f)) then
			letter = "F"
		elseif(keyp(keys.g)) then
			letter = "G"
		elseif(keyp(keys.h)) then
			letter = "H"
		elseif(keyp(keys.i)) then
			letter = "I"
		elseif(keyp(keys.j)) then
			letter = "J"
		elseif(keyp(keys.k)) then
			letter = "K"
		elseif(keyp(keys.l)) then
			letter = "L"
		elseif(keyp(keys.m)) then
			letter = "M"
		elseif(keyp(keys.n)) then
			letter = "N"
		elseif(keyp(keys.o)) then
			letter = "O"
		elseif(keyp(keys.p)) then
			letter = "P"
		elseif(keyp(keys.q)) then
			letter = "Q"
		elseif(keyp(keys.r)) then
			letter = "R"
		elseif(keyp(keys.s)) then
			letter = "S"
		elseif(keyp(keys.t)) then
			letter = "T"
		elseif(keyp(keys.u)) then
			letter = "U"
		elseif(keyp(keys.v)) then
			letter = "V"
		elseif(keyp(keys.w)) then
			letter = "W"
		elseif(keyp(keys.x)) then
			letter = "X"
		elseif(keyp(keys.y)) then
			letter = "Y"
		elseif(keyp(keys.z)) then
			letter = "Z"
		elseif(keyp(keys[0])) then
			letter = 0
		elseif(keyp(keys[1])) then
			letter = 1
		elseif(keyp(keys[2])) then
			letter = 2
		elseif(keyp(keys[3])) then
			letter = 3
		elseif(keyp(keys[4])) then
			letter = 4
		elseif(keyp(keys[5])) then
			letter = 5
		elseif(keyp(keys[6])) then
			letter = 6
		elseif(keyp(keys[7])) then
			letter = 7
		elseif(keyp(keys[8])) then
			letter = 8
		elseif(keyp(keys[9])) then
			letter = 9
		elseif(keyp(keys.space)) then
			letter = " "
		elseif(keyp(keys.tab)) then
			letter = "	"
		elseif(keyp(keys.comma)) then
			letter = ","
		elseif(keyp(keys.period)) then
			letter = "."
		elseif(keyp(keys.lbracket)) then
			letter = "["
		elseif(keyp(keys.rbracket)) then
			letter = "]"
		elseif(keyp(keys.equals)) then
			letter = "="
		end
	end

	if(letter) then
		input.buffer = input.buffer ..letter
	end

	return input.buffer
end

function input:read()
	-- shift or capslock
	if(key(keys.shift) or key(keys.capslock)) then
		input:uppercase()
	else
		input:lowercase()
	end

	-- enter
	if(keyp(keys.enter)) then
		if(#input.rows > 100) then
			input:reset()
		end
		if(#input.buffer > 0) then
		 trace("console: " ..input.buffer)
			table.insert(input.rows,input.buffer)
			input:bufferReset()
		end
	end

	-- backspace
	if(keyp(keys.backspace)) then
		input.buffer = input.buffer:sub(1,-2)
	end

	if(key(keys.ctrl)) then
		if(key(keys.backspace)) then
			input:reset()
		end
	end

end

function input:history(reverse)
	local out = ""
	local value = ""
	local index = 1

	-- most recent first
	if(reverse) then
		for index = #input.rows, 1, -1 do
			value = input.rows[index]
			out = out .." " ..index .." " ..value .."\n"
		end

		return out
	end

	for index = 1, #input.rows do
		value = input.rows[index]
		out = out  .." " ..value .."\n"
	end

	return out
end

function input:log(reverse)
	return input:history(reverse)
end

function input:last()
	local rows = input.rows
	return rows[#rows] or ""
end

function input:draw(params)
	params = params or {}
	local x = params.x or 4
	local y = params.y or 120
	local color = params.color or 11
	
	print(input.buffer, x, y)
	if(time() % 500 > 250) then
		-- draw the cursor blink
		local length = #input.buffer * 8
		
		local cursor = #input.buffer * 2
		
		local delta = x + length - cursor
		
		rect(
					delta
			, y
			, 7
			, 6 
			, color
		)
	end
end

function input:text(params)
	input:read()
	local draw = true
	if(params) then
	 draw = params.draw 
	end
	
	if(draw) then
		input:draw(params)
	end
	return input:last()
end


function TIC()
	cls(0)

	print("Hello What's your name?", 4, 8, 11)

	name = input:text()
	if not (name == "") then
		print("Hello " ..name, 4, 24, 11)
	end
	
	rectb(0, 0, 240, 100, 8)
	rectb(0, 110, 240, 25, 8)
end
```
