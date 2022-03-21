# BDR

_This was added to the API in version 0.90._

The **BDR** callback allows you to execute code _between_ the rendering of each scan line. The primary reason to do this is to manipulate the [palette](palette).  Doing so makes it possible to use a different palette for each scan line, and therefore [more than 16 colors at a time](Palette#more-than-16-colors).

## Usage

``` lua
function BDR(scanline)
  -- your code here
end
```

## Parameters

* **scanline** : The scan line about to be drawn (0..143)


## Details

```
+-----------+-----------------
| scanline  | display        |
+-----------+----------------+
| 0 - 3     | TOP BORDER     |
| 4         | ROW 0          |  equiv SCN(0)
| ...       | ...            |  equiv SCN(n - 4)
| 139       | ROW 135        |  equiv SCN(135)
| 140 - 143 | BOTTOM BORDER  |
+-----------+----------------+
```

## Example

TODO: Port example from `SCN` page to use BDR callback.