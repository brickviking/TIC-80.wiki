**TIC** is the main function. It's called at 60 fps (60 times every second).   
It has no parameters and is the core where all the magic happens.  

It's the only function that _must_ be present in the code:

``` lua
-- script: lua
function TIC()
  -- Put your stuff here
end
```

``` moonscript
-- script: moon
export TIC=->
  -- Put your stuff here
```

``` js
// script: js
function TIC() {
  // Put your stuff here
}
```

```js
// script: wren
class Game is TIC {
  construct new() {
  }
  TIC(){
    // Put your stuff here
  }
}
```

``` fennel
;; script: fennel
(global TIC
  (fn tic []
    ;; Put your stuff here
  )
)
```

``` squirrel
// script: squirrel
function TIC() {
  // Put your stuff here
}
```