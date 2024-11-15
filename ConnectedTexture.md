### ConnectedTexture
`ConnectedTexture` works similarly to `LayeredTexture`, in that it stacks a series of textures on top of each other. The difference is that each texture can be configured with a condition in the form of a `CTExpression` that has to be satisfied for it to appear. This could be, for example, a texture only appearing if there exists a block above, on the same `ObjectLayer`. Any `RenderEvent` received as well as game ticks are passed on to all the textures active at that time. Just like with `LayeredTexture`, the elements listed higher up will be rendered first, meaning that later textures will render over the top of the earlier ones. 

***

### Structure

* Root (object)
     - array `renderables`, the list of renderables to stack (required)

       - objects containing the `Renderable` elements

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

         - string `condition`, the condition that must be `true` in order for this texture to be rendered (optional, textures with no condition are always rendered)

***

### Example Files

Two images, where the first one only appears if there exists a block above and below this one
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "example_texture_1.json",
      "condition": "exsistsBlock[u] and existsBlock[d]"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json"
    }
  ]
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