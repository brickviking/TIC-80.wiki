**TIC** is the 'main' function which must be present in every program. It takes no parameters and is called sixty times per second (60fps).  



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