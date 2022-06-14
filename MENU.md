You can define Game Menu items using `-- menu: ITEM1 ITEM2 ITEM3` metatag.
And handle them in the `MENU(index)` callback.

```
-- menu: ITEM1 ITEM2 ITEM3

function ITEM1()trace("1")end
function ITEM2()trace("2")end
function ITEM3()trace("3")end

GameMenu={ITEM1,ITEM2,ITEM3}

function MENU(i)
  GameMenu[i+1]()
end
```