### RandomTexture
`RandomTexture` is used to randomly select one texture from a list to be rendered. The texture is first randomised on creation, and it can then be configured to randomise when receiving an event from a list of `RenderEvent`. It can also be configured to randomise the rotation of the texture using a `RotationType` at the same time that the texture itself is randomised. Currently, two rotation types are available:

* `random_90`, picks a random multiple of 90 degrees to rotate by.

* `random_180`, picks a random multiple of 180 degrees to rotate by.

When randomly rotating, there must be a pivot point to rotate around. It has a default value of `[8, 8]`, which are the coordinates of the pivot. This corresponds to the center of a standard 16x16 block. Custom pivot point coordinates can be specified, using the `xPivot` and `yPivot` properties. 

There is also a `guaranteeUnique` option, which has a default value of `false`. When set to `true`, it will make sure that each time the texture is randomised, a new texture and / or rotation is picked. Without this option, it could pick the same texture and rotation again. This means that when `guaranteeUnique` is enabled, the `RandomTexture` must contain at least 2 textures, or it must have random rotation enabled, because it would otherwise not be possible to pick a new and different texture. 

As mentioned previously, the texture is randomised on creation, and on receiving a `RenderEvent`, if specified. This is done in the `randomiseEvents` array. This array contains a list of strings of the names of the events that should cause a randomisation. If it is listed, a new texture will be picked, and the `RenderEvent` that caused the randomisation will be passed to the newly picked texture, not the old one.

***

### Structure

* Root (object)
     - array `renderables`, the list of renderables to stack (required)

       - objects containing the `Renderable` elements

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

     - array `randomiseEvents`, the list of `RenderEvent` that should cause a new texture randomisation (optional, by default is empty)

       - strings containing the name of the `RenderEvent` that triggers the randomisation

     - object `rotation`, contains the data regarding random rotation (optional, excluding this will disable rotation)

       - string `type`, the `RotationType` used to pick new rotations (required, see above for accepted values)

       - float `xPivot`, the `x`-coordinate of the rotation pivot (optional, default value: 8)

       - float `yPivot`, the `y`-coordinate of the rotation pivot (optional, default value: 8)

     - boolean `guaranteeUnique`, whether or not the `RandomTexture` is forced to pick a new and different texture than the last when randomising (optional, default value: `false`)

***

### Example Files

Simple `RandomTexture` with two textures:
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "example_texture_1.json"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json"
    }
  ]
}
```

Randomly pick between two textures, and rotate with a random multiple of 90 degrees:
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "example_texture_1.json"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json"
    }
  ],
  "rotation": {
    "type": "random_90"
  }
}
```

Two textures with `guaranteeUnique` enabled. This forces this forces the texture to alternate between the two each time it is randomised. Randomisation is triggered when the block it's attached to hits the ground, by making use of the `onBlockLand` event.
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "example_texture_1.json"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json"
    }
  ],
  "randomiseEvents": [
    "onBlockLand"
  ],
  "guaranteeUnique": true
}
```

***

### Class Hierarchy

```mermaid
graph TD;
    Renderable("Renderable"):::interfaceObj-->LayeredTexture("LayeredTexture"):::classObj;
    Tickable("Tickable"):::interfaceObj-->LayeredTexture;
    RenderEventListener("RenderEventListener"):::interfaceObj-->LayeredTexture;

    classDef classObj color:#FFFFFF, fill:#25324C, stroke:#5184EB
    classDef abstractClassObj color:#FFFFFF, fill:#25324C, stroke:#5184EB,stroke-dasharray: 5 5
    classDef interfaceObj color:#FFFFFF, fill:#253627, stroke:#548F58
```