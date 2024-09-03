### BlockType
`BlockType` is used in block definitions to specify the class of block to be created. 

Here are all the current block types:

* `staticBlock`, creates a `StaticBlock` with collision

* `movableBlock`, creates a `StaticBlock` that isn't physics-enabled, but can be moved (like a moving platform)

* `physicsBlock`, used to create a `PhysicsBlock` object with full physics calculations

* `player`, used exclusively for the player. Creates block class `Player`

