### ObjectLayer

Whenever a block is created, it must be placed on an `ObjectLayer` for the game to keep track of it. Blocks with a `BlockType` of `staticBlock` are placed on a grid, where there can only exist one block in each `ObjectLayer`. For multiple `staticBlock` to exist at the same coordinate, they must be on different object layers. The `ObjectLayer` a block is on is only to separate the blocks internally, and does not affect rendering order. Connected textures target blocks based on object layers, so it's good practice for blocks that need textures that connect each other to be placed on the same `ObjectLayer`. Blocks that aren't `staticBlock` types get automatically placed in a special `dynamic` layer, which `staticBlock` types aren't allowed to be placed on.

Here's the current list of all `ObjectLayer`:

* `dynamic` (do not use)

* `background`

* `foreground`