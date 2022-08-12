# mset

`mset(x, y, tile_id)`

## Parameters

* **x, y** : map coordinates.
* **tile_id** : tile index (0-255).

## Description

This function writes the specified background tile **tile_id** into the map at the given position. By default, changes to the map are lost when execution ends but they can be made permanent using [sync](sync).

### Related

* [map](map)
* [mget](mget)
* [sync](sync)
* [MAP](ram#map)