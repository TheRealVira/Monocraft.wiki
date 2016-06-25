#Frame

The hole Monocraft universe is about those frames. Almost all Frames do have a model and a texture. (Air, as the only frame, doesn't!) Frames by them own, don't have any coordinates, because the WorldTiles do have their own three dimensional Frame array, where the coordinates of the frame in the array plus the position of the Worldtile itself, equals the frameposition in the Monocraft world.

You could specifie a frame as follows:

`{"Model":"Frame","Texture":"Dirt":false}`

After saving this text in the directory "Content/Frames/" as a "*.json" file ("Dirty.json" as an example) you could use it in a WorldGenerator!