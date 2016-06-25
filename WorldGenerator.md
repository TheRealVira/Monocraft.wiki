#WorldGenerator

Without WorldGenerators, Monocraft wouldn't have any WorldTile loaded! So every WorldTile generates its terrain, by a world generator. There are different types of WorldGenerators (you'll find their documentation [here](https://github.com/TheRealVira/Monocraft/wiki/WorldGeneratorTyp)).

> NOTE: All generators are defined equally, but just for showing purposes, I'll write down one WorldGenerator as a flat, and one as a noisy one!

An example for a noisy one:

`{"MaxHeight":10,"MinHeight":5,"TGType":1,"ColumnData":[{"Height":1,"Frame":"Brick"},{"Height":0,"Frame":"Dirt"},{"Height":1,"Frame":"Wood"},{"Height":1,"Frame":"Gras"}]}`

The "MaxHeight" represents the maximum height of blocks on the y axes and MinHeight the minimum. TGType is the type of generator it should be (look above for more information). The ColumnData defines how many blocks should be together in a row. In this example we would get "Brick" as the last layer of frames. The top one is "Gras" and the second one (from top) is "Wood". All other blocks are getting filled up by "Dirt", because we declared the height of it by zero, which means, it will fill out the space between the above and below layers.