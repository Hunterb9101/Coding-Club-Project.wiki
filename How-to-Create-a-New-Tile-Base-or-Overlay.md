1. Go to the `Registry` Class (Located in the main package)

2. Go to the `registerOverlays()` or `registerTileBases()` function, depending on what type of object you are registering. TileBases are the objects that define what the floor of the map looks like. These will probably be your grasses, dirts, and paths.

3. From there, add the following function: `registerTile()` or `registerOverlay()`. Both of the functions take the same arguments. The first is the name of the element. These are usually one word, and contain no underscores. Some examples are, "grass", "dirt", "beachocean", "desertrocks2", etc. The second is the `loadImage()` function, that takes the path as a string and turns it into an image. The final command should look something like this:

`registerTile("grass", loadImage("world/bases/grass.png"));`