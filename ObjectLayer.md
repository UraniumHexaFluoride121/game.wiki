### ObjectLayer

Whenever a block is created, it must be placed on an `ObjectLayer` for the game to keep track of it. Blocks with a `BlockType` of `staticBlock` are placed on a grid, where there can only exist one block in each `ObjectLayer`. For multiple `staticBlock` to exist at the same coordinate, they must be on different object layers, as they will otherwise overwrite each other. 

The `ObjectLayer` a block is on is only to separate the blocks internally, and does not affect rendering order. Connected textures target blocks based on object layers, so it's good practice for blocks that need textures that connect each other to be placed on the same `ObjectLayer`. 

Blocks that aren't `staticBlock` types get automatically placed in a special `dynamic` layer, which tracks the blocks differently than the other layers. Blocks in this layer aren't locked to the coordinate grid, allowing them to move around freely, but they lose the ability to access connected textures. Blocks that _are_ `staticBlock` types that do need to be kept on the coordinate grid are not allowed to be placed on the `dynamic` layer. Since placement on this layer for blocks that need it happens automatically, you should never have to specify a block as being on the `dynamic` layer.

Here's the current list of all `ObjectLayer`:

* `dynamic` (do not use)

* `grass_front`

* `grass_back`

* `background`

* `foreground`