### Defining Blocks
All blocks are defined using json, including the player block. All attributes of the blocks can be customised, from hit box size to mass. There must always be exactly one block with the name `player`, which will automatically be given the `BlockType` of `player`, and no other blocks may use this `BlockType`.

The hit box optionally defined in the block file has its origin in the bottom left corner of the block, and the four parameters for the hit box (Y+ `up`, Y- `down`, X- `left`, X+ `right`) are how far the hit box extends from the origin. These values are given in texture pixels (one block is 16 texture pixels) and can be negative. The only restriction is that the hit box may never be flipped in any direction by defining the left side to be to the right of the right side, or the equivalent on the Y-axis. This could, for example, be achieved if `left` is set -10 and `right` is set to 5. Very small hit boxes may exhibit unpredictable and unexpected physics behaviour.

The mass parameter is only applicable for blocks with a `BlockType` that creates a `PhysicsObject` block. It is expected that the player have the default mass of 1, although this is not a requirement. Changing the mass will affect the jump height, but not the player speed as the acceleration applied ignores mass.

> [!IMPORTANT]
> Block names may only contain alphabetical characters (upper and lower case) as well as underscores `_` and hyphens `-`.

***

### Structure

* Root (object)

     - string `name`, the name used to refer to this block in other json files (required, there must always be exactly one block named "player")

       - string `type`, the `BlockType` that this block have (optional, default value: "static_block")

       - string `layer`, the `ObjectLayer` that the block will be placed on (optional, default value: "foreground")

       - boolean `hasCollision`, whether the block has collision (optional, default value: true)

       - float `mass`, the mass of the block (optional, default value: 1)

       - object `texture`, the object containing the `Renderable` for this block

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

         - string `order`, the `RenderOrder` this `Renderable` is placed on

       - object `hitBox`, the size of the hit box this block will have (optional)

         - float `right` (optional, default value: 16)

         - float `up` (optional, default value: 16)

         - float `left` (optional, default value: 0)

         - float `down` (optional, default value: 0)

> [!NOTE]
> Any non-static block will automatically have `layer` set to `dynamic` and `hasCollision` set to `true`, even if another value is specified

***

### Example Files

A simple player block:
```json
{
  "name": "player",
  "texture": {
    "path": "example_texture.json",
    "type": "EventSwitcherTexture",
    "order": "player"
  }
}
```

A physics block with and 8x8 hit box:
```json
{
  "name": "example_physics_block",
  "texture": {
    "path": "example_texture.json",
    "type": "LayeredTexture",
    "order": "block"
  },
  "hitBox": {
    "up": 8,
    "right": 8
  },
  "type": "physicsBlock",
  "mass": 0.25
}
```

A simple static block:
```json
{
  "name": "example_static_block",
  "texture": {
    "path": "example_texture.json",
    "type": "TextureAsset",
    "order": "block"
  }
}
```


A background block:
```json
{
  "name": "example_background_block",
  "layer": "background",
  "texture": {
    "path": "example_texture.json",
    "type": "TextureAsset",
    "order": "background"
  },
  "hasCollision": false
}
```