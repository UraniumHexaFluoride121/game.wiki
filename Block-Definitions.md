### Defining Blocks
All blocks are defined using json, including the player block. All attributes of the blocks can be customised, from hit box size to mass. There must always be exactly one block with the name `player`, which will automatically be given the `BlockType` of `player`, and no other blocks may use this `BlockType`.

The hit box optionally defined in the block file has its origin in the bottom left corner of the block, and the four parameters for the hit box (Y+ `up`, Y- `down`, X- `left`, X+ `right`) are how far the hit box extends from the origin. These values are given in texture pixels (one block is 16 texture pixels) and can be negative. The only restriction is that the hit box may never be flipped in any direction by defining the left side to be to the right of the right side, or the equivalent on the Y-axis. This could, for example, be achieved if `left` is set -10 and `right` is set to 5. Very small hit boxes may exhibit unpredictable and unexpected physics behaviour.

The mass parameter is only applicable for blocks with a `BlockType` that creates a `PhysicsObject` block. It is expected that the player have the default mass of 1, although this is not a requirement. Changing the mass will affect the jump height, but not the player speed as the acceleration applied ignores mass.

There are also friction and bounciness options. By default these are set to 1 and 0 respectively. The friction is applied on the X-axis when one block slides over another. The friction is calculated by multiplying the friction values of the two interacting blocks, so if we for example have a block with 0.8 friction and a block with 0.5 friction sliding against each other, the final friction will be 0.4. By default, blocks will have a friction of 1. It is not recommended to set the friction for a block to be close to 0, as this will allow for near-infinite acceleration. Negative friction is allowed, and will accelerate the blocks forward instead of backward. 

As for bounciness, this only affects interactions with `physics_block` and non-`physics_block` objects due to technical limitations. On collision, bounciness will reflect the velocity with a multiplier. This multiplier is equal to sum the bounciness of the two interacting blocks. This means if a block with a bounciness of 0.5 hits a block with no bounciness, the final value is 0.5. This means that half of the velocity that went into that collision will be reflected backwards. A bounciness of 1 will be bounce the full velocity, although actually bouncing on such a block would not result in infinite bouncing due to air friction slowing the block down between bounces. The sum of the block's bounciness is clamped to a range of between 0 and 1, meaning that any values outside of that range will be snapped to the nearest value that is inside of the range. Values of <0 are treated as 0 and values >1 are treated as 1.

Note that both friction and bounciness are averaged from the blocks below (in the case if friction) or in the direction of collision (in the case of bounciness). This means that if a block is for example 40% on a block with 0 friction and 60% on a block with 1 friction, the friction of the blocks below will be roughly 0.6. This isn't exact, as the game samples just 5 points on the relevant side of the block to determine friction and bounciness. This is, however, almost always good enough.

> [!IMPORTANT]
> Block names may only contain alphanumeric characters (upper and lower case) as well as underscores `_` and hyphens `-`.

***

### Structure

* Root (object)

     - string `name`, the name used to refer to this block in other json files (required, there must always be exactly one block named "player")

     - string `type`, the `BlockType` that this block have (optional, default value: "static_block")

     - string `layer`, the `ObjectLayer` that the block will be placed on (optional, default value: "foreground")

     - boolean `hasCollision`, whether the block has collision (optional, default value: true)

     - float `mass`, the mass of the block (optional, default value: 1)

     - float `friction`, the friction coefficient of the block (optional, default value: 1)

     - float `bounciness`, the bounciness of this block (optional, default value: 0)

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

A simple static block with increased friction:
```json
{
  "name": "example_static_block",
  "friction": 1.5,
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