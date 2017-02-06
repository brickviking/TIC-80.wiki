##spr
**id** **x** **y** [**colorkey** [**scale** [**flip**:0..3 [**rotate**:0..3] ] ] ]

##Parameters:
* **id** : index of the [sprite](sprite)   
* **x** : x [coordinate](coordinate) where the [sprite](sprite) will be draw, starting from top left corner.    
* **y** : y [coordinate](coordinate) where the [sprite](sprite) will be draw, starting from top left corner.       
* **colorkey** : index of the color in the [sprite](sprite) that will be used as transparent color.  Use -1 if you want a opaque sprite.
* **scale** : scale factor applied  to [sprite](sprite).  
* **flip** : flip the [sprite](sprite) vertically or horizontally or both.   
* **rotate** : rotate the [sprite](sprite) by 0, 90, 180 or 270 degrees.

##Description:
It will put the [sprite](sprite) number **index** in the **x** and **y** [coordinate](coordinate).  
You can specify a **colorkey** in the [palette](palette) that will be used as transparent color.  
The sprite can be **scaled** up by a desired factor or **flipped** and **rotated**

##Example
```lua
-- spr demo

```