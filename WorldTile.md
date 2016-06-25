#WorldTile

A WorldTile is a class which manly holds an 'WORLD_TILE_WIDTH'x'WORLD_TILE_WIDTH'x'WORLD_TILE_HEIGHT' array (which saves all frames as references, so we don't need to load redundant frames) and an second array, which holds four neighbours. The neighbour array is filled as followed:

* [0] = front (North)
* [1] = right (East)
* [2] = back  (South)
* [3] = left  (West)

The constants are defined:

`
        public const int WORLD_TILE_WIDTH = 16;
        public const int WORLD_TILE_HEIGHT = 256;`