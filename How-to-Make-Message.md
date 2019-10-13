I uploaded new cartridge

[MESSAGE DEMO](https://tic.computer/play?cart=968)

# Note
## How to Make Message

![](https://i.ibb.co/mFD7Y0r/recordmessage.gif)

I show you, can make message in the code!. How to learn make message using **lua** language script code.



# Lesson 1
## Adding message variables

First, add variables in the code

Like this:

```lua
-- Message variables
message={
show=true, -- enable message
text=1, -- text states
}
```

### Adding Message
Message can see appear screen inside the `gui()`. Now add text code 

Example

```lua
variables_put_here.option_put_here
```

Like this:

```lua
-- Enable message
if message.show then
rect(10,10,220,116,6)end
```

![](https://i.ibb.co/q5FgR23/message1.gif)


```lua
show=true -- enable message
```

### Adding text in the message variables

Message can see appear text inside the `message_text()`. Now add text code 


Like this:

```lua
-- 1
if message.text==1 then
print("Text",14,14)end
```

![](https://i.ibb.co/q14JwQG/message2.gif)

Complete your text states a few work in progress...

# Lesson 2
## Adding GUI message variables

Message GUI can see appear screen inside the `gui()`. Now add text code 

Like this:

```lua
-- Message GUI variables
gui_message={
--background=6, -- select a background
--width=60, -- <-->
--height=60,--  /\
textbutton="A/z", -- button text
button=4 -- A/z
}
```


### Adding text button


Message can see appear text button inside the `gui()`. Now add text code 

Like this:

```lua
if gui_message.textbutton then
-- Draw line
rect(10,116,220,1,1)
-- Draw text button A (Keyboard) / Z (Mobile)
print(gui_message.textbutton,208,119)end
```

![](https://i.ibb.co/Xsg85Nj/message3.gif)


### Adding **gamepad** button

This gamepad button inside the Message GUI variables. Easy to next state.


Like this:

```lua
-- A/z - send
if btnp(gui_message.button) then message.text=message.text+1 end
```


### Adding **gamepad** restart button

This gamepad button inside the Message GUI variables. Easy to Restart.

![](https://i.ibb.co/d01kPLb/message4.gif)

Like this:

```lua
-- B/x - restart
if btnp(5) then reset()end
```

# Congratulations!

![](https://i.ibb.co/nC910wW/message.gif)

I maked **The send message**. So learned code can make
 _window computer message, chat message, note message, story message, funny message, comic message, etc_.
